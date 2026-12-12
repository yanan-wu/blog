# Java 反射机制：编译期不知道的事，运行时补上

第一次接触反射的人，多半是在读 Spring 源码的时候——`@Autowired` 一个注解就把依赖注进来了，`@Transactional` 一个注解就包上了事务，明明没写一行 `new`，对象自己就出来了。追进去一看，全是 `getDeclaredFields()`、`setAccessible(true)`、`method.invoke(...)`。

那一刻的感受通常是"这玩意儿怎么这么绕"，但绕归绕，**没有反射就没有现代 Java 框架生态**。今天就把反射这件事从"是什么"讲到"什么时候别用"，中间把那些容易被误传的性能数字也顺手澄清一下。

## 一、反射到底是什么：把 class 文件当数据读

Java 源码被 javac 编译成 `.class` 文件，JVM 加载后会在堆里生成一个 `java.lang.Class` 对象，作为这个类的"运行时代言人"。**反射就是通过这个 Class 对象，反过来读写类自身的元信息**——有哪些字段、哪些方法、哪些构造器、打了哪些注解，甚至能在运行时调用它们。

Oracle 官方对 `java.lang.reflect` 包的定义很克制：

> Provides classes and interfaces for obtaining reflective information about classes and objects. Reflection allows programmatic access to information about the fields, methods, and constructors of loaded classes, and the use of reflected fields, methods, and constructors to operate on their underlying counterparts, **within encapsulation and security restrictions**.

注意最后那半句——"在封装和安全限制的范围内"。这句话是理解反射边界的钥匙，后面会展开。

包里最核心的几个类，背下来就够用了：

- **`Class`**：一切反射的入口，代表一个已加载的类/接口/数组/基本类型
- **`Field`**：一个字段的镜像，能 `get(obj)` / `set(obj, value)`
- **`Method`**：一个方法的镜像，能 `invoke(obj, args...)`
- **`Constructor`**：一个构造器的镜像，能 `newInstance(args...)`
- **`AccessibleObject`**：上面三者的公共父类，提供 `setAccessible(boolean)` 开关
- **`Array`**：动态创建和访问数组的静态工具
- **`InaccessibleObjectException`**：Java 9 之后新加的异常，深反射被模块系统拒绝时抛的就是它

拿 Class 对象有三条路：`Person.class`、`obj.getClass()`、`Class.forName("com.xxx.Person")`。第三条最"反射"——**类名可以是运行时拼出来的字符串**，这是前两条做不到的。

## 二、反射能干什么：四个典型场景

Oracle 官方教程把反射的用途归为四类：

**① 扩展性机制**
应用可以通过全限定类名，在运行期加载外部用户定义的类并实例化。SPI、插件体系、配置驱动的对象工厂，底层都是这套。

**② 类浏览器与可视化开发环境**
IDE 的代码提示、类结构树、Javadoc 生成，本质是枚举类的成员并读注解。

**③ 调试器与测试工具**
"调试器需要能检查类的私有成员"——这句话直接点出了 `setAccessible(true)` 存在的正当性。JUnit、Mockito 能注入私有字段，靠的就是它。

**④ 通用框架**
JSON 序列化（Jackson/Fastjson）、ORM 映射（MyBatis/Hibernate）、依赖注入（Spring）——**这些框架的共同点是"编译期不知道用户会传什么类"**，只能等到运行时再看结构。没有反射，这类库根本写不出来。

## 三、反射的代价：官方原话比网上传的准

网上流传一堆"反射比直接调用慢 10 倍 / 100 倍 / 1100%"的数字，来源大多是个人 benchmark，条件五花八门，**没有一个能当权威结论用**。Oracle 官方的说法其实很朴素：

> Reflective operations have slower performance than their non-reflective counterparts, and should be avoided in sections of code which are called frequently in performance-sensitive applications.

翻译过来就是——**反射比非反射慢，性能敏感的高频代码路径别用**。没给倍数，因为倍数取决于调用频率、是否缓存 Method 对象、JIT 有没有预热、参数要不要装箱，硬给一个数反而误导。

慢在哪？Oracle Java Magazine 那篇讲 HotSpot 反射实现的文章拆得很细：

1. `Method.invoke()` 先进 `quickCheckMemberAccess` 做访问检查
2. 取 `MethodAccessor` 委派对象
3. **前几次调用走 `NativeMethodAccessorImpl`，直接下沉到 native 的 `invoke0()`**
4. 调用次数超过 `inflationThreshold` 后，才用 `MethodAccessorGenerator` 生成一份 Java 层的字节码 stub 替换掉 native 实现

也就是说，**反射的热路径本身是"解释调用 + 委派 + 可能的装箱/拆箱 + 异常包装"**，JIT 很难像普通虚方法那样做内联优化。这就是慢的根本原因，不是"反射两个字天生慢"。

> 💡 实操层面的共识：Method / Field / Constructor 对象**一定要缓存**，别在循环里反复 `getDeclaredMethod`。缓存之后单次调用的开销会显著下降，多数业务场景已经够用。

## 四、三个必须知道的坑

**坑一：`setAccessible(true)` 在 Java 9 之后不再是万能钥匙**

Java 8 及以前，只要拿到 Field/Method，一句 `setAccessible(true)` 基本能捅穿任何访问修饰符。Java 9 引入模块系统后规则变了——**只有被显式 `exports` 的包才允许反射访问公共成员，只有被 `opens` 的包才允许深反射访问非公共成员**。

跨模块去 `setAccessible` 一个没 open 的包里的私有字段，直接抛 `InaccessibleObjectException`。这也是为什么很多人升级到 JDK 17 之后，老框架突然报一堆 illegal reflective access 警告甚至异常——不是代码写错了，是模块墙立起来了。

**坑二：反射破坏封装，副作用不可控**

官方教程原话：

> Since reflection allows code to perform operations that would be illegal in non-reflective code, such as accessing private fields and methods, the use of reflection can result in unexpected side-effects, which may render code dysfunctional and may destroy portability. Reflective code breaks abstractions and therefore may change behavior with upgrades of the platform.

重点在最后一句——**反射代码会随平台升级而改变行为**。你今天靠反射摸了 JDK 内部某个私有字段，明天一个小版本升级字段改名了，代码静默失效。这是反射最大的隐性成本，比性能问题还难排查。

**坑三：编译期检查全部失效**

方法名写错、参数类型传反、字段不存在——这些错误编译器一概不管，全部推迟到运行时抛 `NoSuchMethodException` / `IllegalArgumentException` / `InvocationTargetException`。**反射代码的可测性和可维护性天然比静态代码差一个档次**，能不用字符串硬编码的地方尽量别用。

## 五、什么时候该用，什么时候别用

给你一张判断表：

| 场景 | 用不用反射 |
|---|---|
| 框架/库内部（Spring、MyBatis 那种"不知道用户类"的场合） | ✅ 必须用，没替代品 |
| 配置驱动的对象工厂、SPI 插件加载 | ✅ 用，且只加载一次 |
| 测试代码里注入私有字段做 mock | ✅ 用，测试路径不在乎性能 |
| 业务代码里高频循环调用某个方法 | ❌ 别用，直接调用或缓存 Method 后调 |
| 单纯想绕开 private 拿个字段 | ❌ 别用，重构 API 比反射干净 |
| 访问 JDK 内部 API（如 `sun.misc.*`） | ❌ 别用，模块系统下早晚炸 |

一句话原则：**反射是给"框架作者"的工具，不是给"业务开发者"的日常武器**。你在写业务代码时若发现自己需要反射，先问一句"是不是设计有问题"。

## 六、顺带提一句 MethodHandle 和 VarHandle

JDK 7 引入了 `java.lang.invoke.MethodHandle`，JDK 9 引入了 `VarHandle`，官方定位是**比反射更低层、更贴近 JVM 的动态调用机制**。MethodHandle 是强类型的可执行引用，配合 `invokedynamic` 能被 JIT 更好地内联；VarHandle 则是字段访问的内存语义化句柄，替代 `Unsafe` 做原子操作。

但要注意——**MethodHandle 不是"反射的快速版"**，它的 API 更复杂、类型必须严格匹配、用错了反而比反射还慢。日常业务代码里，缓存好的反射通常就够了；只有在写高性能框架、并发原语、语言运行时（比如 Kotlin/Groovy 编译到 JVM）时，才需要往下挖到 MethodHandle 这一层。

## 七、收个尾

反射的本质是**把"编译期确定的结构"挪到"运行期再决定"**。这份灵活性的代价是：慢、不安全、破坏封装、编译期检查失效、模块系统下还多了一道墙。

所以用反射的正确姿势不是"会不会用"，而是"**该不该用**"——框架层放心用、缓存好、异常兜住；业务层能不用就不用，用了就想办法把它关在一个小小的工具类里，别让它污染整个调用链。
