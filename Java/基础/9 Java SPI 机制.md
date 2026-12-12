# Java SPI：接口我定，实现你塞，运行时我自己找

写框架的人迟早会遇到同一个问题：**我不知道用户会塞什么实现进来，但我得在运行时把它找到并调起来**。

最典型的例子就是 JDBC。JDK 只定义了 `java.sql.Driver` 这个接口，MySQL、Oracle、PostgreSQL 各自实现各自的驱动。JDK 源码里压根没 import 过任何一个厂商的驱动类，可你只要把 `mysql-connector-java.jar` 丢进 classpath，`DriverManager.getConnection(...)` 就能连上库——中间没有一行硬编码。

背后撑起这套"**接口归调用方、实现归第三方、装配靠配置**"的机制，就是 SPI（Service Provider Interface）。今天把它从用法讲到坑，再顺带说说 Spring、Dubbo 为什么都嫌 JDK 原生 SPI 不够用、自己另起炉灶。

## 一、SPI 到底是什么：一个约定 + 一个类

Oracle 对 `ServiceLoader` 的官方定义很精炼：

> A facility to load implementations of a service. A service is a well-known interface or class for which zero, one, or many service providers exist... Application code refers only to the service, not to service providers .

翻译成人话：**调用方只认接口，不认实现类；实现类藏在各家 jar 包里，运行时被自动发现**。

落地靠两个东西：

**① 一个目录约定**
服务提供方的 jar 包里，必须在 `META-INF/services/` 下放一个**以接口全限定名命名**的文件，文件内容是具体实现类的全限定名，一行一个。

比如你实现了 `com.example.Search` 接口，jar 包里就要有：

```
META-INF/services/com.example.Search
```

文件内容：

```
com.mycompany.LuceneSearch
com.mycompany.ElasticSearch
```

**② 一个加载类：`java.util.ServiceLoader`**
调用方这么用就行：

```java
ServiceLoader<Search> loader = ServiceLoader.load(Search.class);
for (Search s : loader) {
    s.search("hello");
}
```

就这样。**没有 new、没有 import 实现类、没有工厂注册**。加一个实现就是加一行配置文件，删一个实现就是删一行——调用方代码一个字都不用改。

> 💡 顺带厘清一个常被混的概念：**API 是"我写好你调用"，SPI 是"我定接口你实现，我运行时来找你"**。API 面向应用开发者，SPI 面向框架扩展者。方向正好反过来。

## 二、ServiceLoader 内部是怎么转的

搞懂这四个细节，比背 API 有用得多。

**① 懒加载**
`ServiceLoader.load()` 调用完**什么都不做**——既不读配置文件，也不加载类，只是把接口类型、类加载器包了一下，初始化一个 `LazyIterator` 。真正读文件、反射实例化，都推迟到你 `hasNext()`/`next()` 那一刻 。

**② 缓存 + 实例化顺序**
内部持有一个 `LinkedHashMap<String, S> providers`，key 是实现类全限定名，value 是实例 。已经加载过的实现会进缓存，同一个 ServiceLoader 实例内**不会重复实例化**；迭代器先吐缓存里的，再懒加载剩下的 。想清空重来就调 `reload()`。

**③ 类加载器用的是 TCCL**
`ServiceLoader.load(Class)` 不带 loader 参数时，默认取 `Thread.currentThread().getContextClassLoader()` 。

这一步是关键设计。像 `DriverManager` 这种核心库类是被启动类加载器（Bootstrap）加载的，按双亲委派它**根本看不见**应用 classpath 上的第三方驱动类。用线程上下文类加载器（TCCL）就相当于在委派链上开了条旁路，让核心库能反向加载应用层的实现 。这也是为什么很多框架在 SPI 加载前会显式 `setContextClassLoader`。

**④ 出错抛的是 Error 不是 Exception**
配置文件格式错、类找不到、实例化失败、类型对不上——迭代器统统抛 **`ServiceConfigurationError`**（注意是 Error 不是 Exception）。

Oracle 文档把理由讲得很直白：错误的 provider 配置意味着"JVM 被配置和使用的方式出了严重问题"，与其默默恢复不如直接炸 。所以健壮的调用代码要主动 catch 这个 Error：

```java
Iterator<Search> it = loader.iterator();
while (true) {
    try {
        if (!it.hasNext()) break;
        it.next().search("hello");
    } catch (ServiceConfigurationError e) {
        // 记录并跳过坏实现，继续下一个
    }
}
```

## 三、最经典的落地：JDBC 驱动自动注册

Java 4 之前的写法你肯定见过：

```java
Class.forName("com.mysql.jdbc.Driver");   // 手动加载驱动
Connection conn = DriverManager.getConnection(url, user, pwd);
```

JDBC 4.0 之后这行**不再必须**了。原因就在 `DriverManager` 的静态初始化块里：

```java
static {
    loadInitialDrivers();
}
```

`loadInitialDrivers()` 里干了这么一件事 ：

```java
ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class);
Iterator<Driver> driversIterator = loadedDrivers.iterator();
while (driversIterator.hasNext()) {
    driversIterator.next();   // 触发实例化，实例化的 Driver 构造里调 registerDriver
}
```

而 MySQL 的驱动 jar 里恰好躺着这么个文件 ：

```
mysql-connector-java-8.x.jar
└── META-INF/services/java.sql.Driver
    内容：com.mysql.cj.jdbc.Driver
```

Oracle 官方 API 也印证了这个链路：`DriverManager.getConnection` 会从"**已注册的 JDBC 驱动集合**"里挑一个能处理该 URL 的 。而注册动作就是上面那段 SPI 加载触发的。

**结果就是**：jar 往 classpath 一丢，驱动自动注册，业务代码里再也不出现厂商类名。这就是 SPI 最漂亮的落地。

## 四、Java 9 之后：模块化给 SPI 加了层语法糖

JDK 9 引入 JPMS（模块系统）后，SPI 多了一套**模块描述符**写法，不必再只依赖 `META-INF/services` 。

消费方模块声明：

```java
module com.example.app {
    requires com.example.codec.core;
    uses com.example.CodecFactory;      // 声明"我会用这个服务"
}
```

提供方模块声明：

```java
module com.example.pngcodec {
    requires com.example.codec.core;
    provides com.example.CodecFactory
        with com.example.png.PngCodecFactory;   // 声明"我提供这个实现"
}
```

好处很明显——**依赖从"约定文件的隐形契约"变成了"模块描述符里的显式声明"**，编译期就能检查，运行期能精确控制可见性。老 jar（未模块化）放在模块路径上会被当成"自动模块"，仍然走 `META-INF/services` 老路，兼容性没断 。

另外 Java 9 起 `ServiceLoader` 多了个 `stream()` 方法，返回 `Provider<S>` 流，可以先看类型/注解再决定要不要 `get()` 实例化 ——算是补上了"想挑着加载"这个老短板的一半。

## 五、JDK 原生 SPI 的四个短板

用到真实项目里，你会很快撞上这几堵墙：

**① 只能全量遍历，不能按名取**
`ServiceLoader` 只给 `Iterator`，没有 `getByName("mysql")` 这种 API 。想拿特定实现只能全遍历、自己比对类型。

**② 遍历即实例化，浪费**
只要 `hasNext()` 走到某个实现，它就被 new 出来了——**哪怕你根本不用它** 。实现多的场景下，构造耗时的类会拖慢启动。

**③ 没有优先级、没有默认实现、没有依赖注入**
配置里没有 order、没有 @Primary，多个实现同时存在时调用方得自己写代码挑 。也没有 Spring 那种构造器注入能力。

**④ 非线程安全**
官方文档明确说多个并发线程共用同一个 ServiceLoader 实例是不安全的 。要么加锁，要么每次重新 `load()`。

## 六、Spring 和 Dubbo 为什么都自己造轮子

正是上面这些短板，催生了两个"仿 SPI"的增强版。要分清——**它们不是 JDK 原生 SPI，只是借了同一套"配置文件驱动扩展"的思路**。

**Spring SPI：`META-INF/spring.factories`**

配置文件路径换成 `META-INF/spring.factories`，格式从"一行一个类名"变成 **key=value 的 properties**：

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
org.mybatis.spring.boot.autoconfigure.MybatisAutoConfiguration,\
com.alibaba.dubbo.spring.boot.DubboAutoConfiguration
```

一个文件装所有扩展点，key 是接口全限定名，value 是逗号分隔的实现类列表 。SpringBoot 的自动装配就是靠 `SpringFactoriesLoader.loadFactoryNames()` 扫这个文件实现的——你引个 starter jar，自动配置类就生效了，不用写任何 @Import。

**Dubbo SPI：`META-INF/dubbo/*` + `@SPI` 注解**

Dubbo 走得最远，几乎是重写了一套 `ExtensionLoader` ：

- 配置文件改成**键值对** `短名=实现类全限定名`，可以按名取
- 扩展接口必须打 `@SPI` 注解，否则加载时直接报错
- 支持 `@Adaptive` 自适应扩展——**运行时根据 URL 参数动态决定用哪个实现**
- 支持 Wrapper 类做 AOP 包装
- setter 自动注入依赖，补齐了 IOC
- 从 `META-INF/dubbo/internal/`、`META-INF/dubbo/`、`META-INF/services/`、`META-INF/dubbo/external/` 四个目录加载，支持覆盖

一句话对比：

| 能力 | JDK SPI | Spring SPI | Dubbo SPI |
|---|---|---|---|
| 配置文件 | META-INF/services/接口名 | spring.factories（单文件 K-V） | META-INF/dubbo/*（K-V） |
| 按名获取 | ❌ | ❌ | ✅ |
| 懒加载 | ✅（但遍历即实例化） | 部分 | ✅ 真按需 |
| IOC / AOP | ❌ | ✅（借 Spring 容器） | ✅（自带） |
| 默认实现 / 优先级 | ❌ | ❌ | ✅ |

## 七、什么时候该用原生 SPI

给你一张判断表：

- **写 JDK 扩展、数据库驱动、日志门面、编解码器这类"标准服务点"** → 用原生 SPI，跨框架通用
- **写 Spring Boot Starter、做自动装配** → 用 `spring.factories`（新版 Spring Boot 已迁到 `AutoConfiguration.imports`）
- **写 RPC 框架、需要按名取实现 + 自适应选择** → 参考 Dubbo 的 ExtensionLoader 思路
- **业务代码里想做个简单插件点** → 原生 SPI 完全够用，别一上来就引框架

有个原则值得记：**SPI 是给"库作者"的装配机制，不是给"业务代码"的依赖注入**。业务里要注入对象，用 Spring 的 `@Autowired`；只有当你在写"别人会往里塞实现"的扩展点时，才轮到 SPI 上场。

