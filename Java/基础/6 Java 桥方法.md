# Java 桥方法：源码里没写，字节码里却多出来的那个方法

有经验的 Java 程序员迟早会撞见一个诡异现象：明明自己的类只写了一个方法，用 `getDeclaredMethods()` 一打印，居然冒出来两个同名方法；用 `javap -v` 看字节码，还多了个带 `ACC_BRIDGE`、`ACC_SYNTHETIC` 标记的"幽灵方法"。

这不是编译器抽风，是 **桥方法（Bridge Method）**——javac 从 JDK 5 起为了救泛型擦除和协变返回，自动织进字节码的一层"翻译垫片"。搞懂它，反射框架的很多坑、泛型继承的很多"灵异现象"就都能解释清楚了。

## 一、为什么必须有桥方法：擦除把重写关系擦断了

先从一个最经典的例子入手。假设有这样一个泛型父类和子类：

```java
public class Node<T> {
    public T data;
    public void setData(T data) { this.data = data; }
}

public class MyNode extends Node<Integer> {
    @Override
    public void setData(Integer data) { super.setData(data); }
}
```

源码层面看，`MyNode.setData(Integer)` 妥妥地重写了 `Node.setData(T)`，加了 `@Override` 编译器也认。

但编译期一过类型擦除，`Node<T>` 变成 `Node`，`setData(T)` 变成 `setData(Object)`；而 `MyNode.setData(Integer)` 的参数类型不会被擦（因为它已经具体化了）。**于是字节码里出现了两个签名不同的方法：`setData(Object)V` 和 `setData(Integer)V`**。

JVM 判定"是否重写"看的是**方法名 + 参数描述符 + 返回描述符**，不看泛型。签名对不上，重写关系在二进制层面就断了。

后果是什么？看这段代码：

```java
Node n = new MyNode(5);   // 原始类型，编译器给 unchecked 警告
n.setData("Hello");       // 静态分派到 Node.setData(Object)
```

如果没有桥方法，`invokevirtual Node.setData(Object)V` 在 `MyNode` 里找不到对应的重写版本，动态分派就会落回父类实现——**多态直接失效**。

OpenJDK 的 Valhalla 专家组在官方文档里说得很直白：

> Java 5 通过擦除保持了翻译的稳定与透明，但有一处错位：协变重写（covariant overrides）和实例化泛型父类型（instantiated generic supertypes）会让**两个 JVM 视为不同方法描述符的方法，在语言层面却被当作同一个方法**。为了"骗过 VM"，编译器会发出桥方法，把调用从一个签名转发到另一个签名。

## 二、桥方法长什么样：一个强转 + 一次转发

编译器给 `MyNode` 补出来的桥方法，等价于下面这段伪代码（源码里是没有的）：

```java
public class MyNode extends Node {
    // ↓ 编译器生成，源码里不存在
    public void setData(Object data) {
        setData((Integer) data);   // 强转 + 转发到真实方法
    }

    public void setData(Integer data) { ... }   // 你写的那个
}
```

用 `javap -v -p MyNode.class` 能看到它的真实面貌：

```
public void setData(java.lang.Object);
  descriptor: (Ljava/lang/Object;)V
  flags: (0x1041) ACC_PUBLIC, ACC_BRIDGE, ACC_SYNTHETRIC
  Code:
    0: aload_0
    1: aload_1
    2: checkcast     #class java/lang/Integer
    5: invokevirtual #Method setData:(Ljava/lang/Integer;)V
    8: return
```

几个关键点：

- **签名完全对齐父类擦除后的样子**（`(Object)V`），这样 JVM 的动态分派才能命中
- **方法体极简**：栈上压参数 → `checkcast` 转型 → `invokevirtual` 调真实方法 → return
- **两个标志位**：`ACC_BRIDGE`（0x0040）告诉 JVM 校验器和反射工具"这是桥"；`ACC_SYNTHETIC`（0x1000）表示"源码里不存在"
- **桥方法用 `invokevirtual` 转发**，所以只需要生成一次，子类继承后依然能正确分派

顺带解释开头那个诡异现象——`getDeclaredMethods()` 会把桥方法一并返回，用 `Method.isBridge()` 就能筛出来。

## 三、桥方法的两大生成场景

OpenJDK 的《Featherweight Bridges》技术文档把桥方法归为两类：

### 场景一：实例化桥（Instantiation Bridge）——泛型参数具体化

就是上面 `Node/MyNode` 那种。父类型的方法签名含类型变量，子类把它实例化成具体类型，擦除后签名对不上。

最常见的三个真实案例：

```java
// Comparable<T> 擦除后是 compareTo(Object)
class MyInt implements Comparable<MyInt> {
    public int compareTo(MyInt o) { ... }
    // 编译器补：public int compareTo(Object o) { return compareTo((MyInt) o); }
}

// Iterator<T>、Function<A,R>、Consumer<T> 等所有泛型函数式接口匿名实现
Function<String, String> f = new Function<String, String>() {
    public String apply(String s) { return s.toLowerCase(); }
    // 编译器补：public Object apply(Object o) { return apply((String) o); }
};

// 自定义泛型接口同理
interface Animal<T> { void eat(T t); }
class Cat implements Animal<String> {
    public void eat(String s) { ... }
    // 编译器补：public void eat(Object o) { eat((String) o); }
}
```

### 场景二：协变桥（Covariant Bridge）——返回类型收窄

Java 5 起允许重写方法时把返回类型改成**子类型**。但 JVM 描述符里返回类型是签名的一部分，`()Object` 和 `()String` 是两个不同方法，又对不上了：

```java
class Parent {
    Object m() { return null; }
}
class Child extends Parent {
    @Override
    String m() { return "hi"; }
    // 编译器补：public Object m() { return m(); }  ← 桥
}
```

`Object clone()` 被重写成 `MyObject clone()` 是最典型的例子——`java.lang.Object` 自带的 `clone()` 返回 `Object`，任何子类想返回具体类型，都会触发协变桥。

> 💡 顺带说个冷知识：正因为桥方法把 `m(Object)V` 和 `m(String)V` "合并"了，编译器会**禁止子类再去重写桥签名**，否则桥环就断了。第一次遇到"illegal override"报错时一脸懵，就是这个原因。

## 四、桥方法在框架里惹的祸

桥方法平时隐身，一到反射场景就现形。Spring、MyBatis、Jackson、Hibernate 这些靠反射扫方法的框架，都得专门处理它。

**坑一：一次方法被处理两遍**

```java
for (Method m : Cat.class.getDeclaredMethods()) {
    System.out.println(m.getName() + " " + m.getParameterTypes()[0]);
}
// 输出：
// eat class java.lang.String
// eat class java.lang.Object   ← 桥方法，同名同参数个数
```

不区分的话，同一个业务方法会被注册两次。MyBatis 的 `Reflector.addUniqueMethods()` 里第一句就是 `if (currentMethod.isBridge())` 特殊处理；Spring 的 `BridgeMethodResolver.findBridgedMethod()` 专门负责把桥方法还原成原始方法。

**坑二：注解丢失**

你在源码的 `eat(String)` 上打了 `@Transactional`、`@Cacheable`、`@Valid`，编译器**只把注解挂在原始方法上**，桥方法 `eat(Object)` 一个注解都没有。

如果框架恰好通过桥方法入口进来进行代理（比如用父类型引用调用），注解就扫不到，事务/缓存/校验**静默失效**。这是很多"注解莫名其妙不生效"疑难杂症的真正根因。

**坑三：独立编译下的桥环**

OpenJDK 文档里专门提醒：桥方法在分离编译（separate compilation）场景下很脆——父类和子类分别编译、版本不一致时，桥可能被放到"已经编译好的代码预期之外"的位置，轻则调错方法体，重则形成 **bridge loop 直接 StackOverflowError**。整个继承链一起重编译就没事。

## 五、怎么自己验证一遍

三步就能看到桥方法：

**① 反射法**（最快）

```java
Arrays.stream(Cat.class.getDeclaredMethods())
      .filter(Method::isBridge)
      .forEach(System.out::println);
```

**② javap 法**（看字节码）

```bash
javap -v -p YourClass.class | grep -A3 ACC_BRIDGE
```

**③ jclasslib / IDEA 插件**（可视化看 flags 位 `0x1041`）

三个里任选一个，都能印证前面讲的结构。

## 六、一句话记住

> 桥方法 = **编译器为了弥合"语言级重写"和"字节码级描述符"之间的裂缝，自动织入的转发垫片**。泛型擦除和协变返回各制造一半裂缝，桥方法补另一半。它不在源码里，但在反射里看得见、在框架里绕不开。

下次再看到 `isBridge() == true` 的方法，别慌——那是编译器在替你兜底多态，不是 bug。

