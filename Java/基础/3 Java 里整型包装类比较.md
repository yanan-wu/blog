# 为什么 Java 里整型包装类比较值，规约要求"全部用 equals"

`Integer a = 100; Integer b = 100; a == b;` —— 输出 `true`。
`Integer c = 1000; Integer d = 1000; c == d;` —— 输出 `false`。

同样两行代码，换个数字结果就翻转。这不是玄学，是 Java 自动装箱 + 缓存池一起干的好事。**也正是因为这个"看数值大小决定结果"的诡异行为，《阿里巴巴 Java 开发手册》里把这条写成了【强制】：所有相同类型的包装类对象之间值的比较，全部使用 equals 方法比较**。

今天就把这条规约背后的原理讲透，顺便说清楚什么时候 `==` 会"看起来能用"、什么时候一定会翻车。

## 一、根子上的问题：== 比的是地址，不是值

Java 里 `==` 对引用类型永远是**比较对象引用**（也就是内存地址），对基本类型才是**比较数值**。这一条 Oracle 官方在自动装箱教程里说得很直白：

> The `==` operator performs reference identity comparisons on `Integer` expressions and value equality comparisons on `int` expressions.

`Integer` 是引用类型，`int` 是基本类型。所以两个 `Integer` 变量用 `==` 比，比的是"是不是同一个对象"，压根没在比数值。

那为什么 100 会返回 `true`？因为 Java 给小整数开了缓存。

## 二、缓存池：让 == "偶尔正确"的元凶

打开 OpenJDK 里 `Integer` 的源码，能看到一个内部类 `IntegerCache`：

```java
private static class IntegerCache {
    static final int low = -128;
    static final int high;          // 默认 127
    static final Integer cache[];
    static {
        int h = 127;
        String prop = sun.misc.VM.getSavedProperty(
                "java.lang.Integer.IntegerCache.high");
        // ... 允许通过系统属性调高上限，但下限 -128 写死
        high = h;
        cache = new Integer[(high - low) + 1];
        int j = low;
        for (int k = 0; k < cache.length; k++)
            cache[k] = new Integer(j++);
    }
}
```

关键点有三个：

- **下限 `-128` 硬编码**，来自 JLS（Java 语言规范）强制要求
- **上限默认 `127`**，可以通过 `-XX:AutoBoxCacheMax=` 或系统属性 `java.lang.Integer.IntegerCache.high` 调大
- 缓存数组在**首次使用时初始化**，之后长期驻留

而当你写 `Integer a = 100;` 时，编译器会自动翻译成 `Integer.valueOf(100)`，不是 `new Integer(100)`。`valueOf` 的逻辑就是：**值在缓存区间内就返回缓存里的老对象，不在就 new 一个新的**。

于是就有了那个著名的分裂现象：

| 写法 | 是否走缓存 | `==` 结果 |
|---|---|---|
| `Integer a=100; Integer b=100;` | 走 | `true`（同一对象） |
| `Integer c=1000; Integer d=1000;` | 不走 | `false`（两个新对象） |
| `Integer e=new Integer(100); Integer f=100;` | e 绕过缓存 | `false` |

**注意第三行**：只要用了 `new`，哪怕值在缓存区间内，也会强制新建对象，`==` 立刻变 `false`。

SEI CERT 的编码规范 EXP03-J 把这事儿说得更狠：

> The values of boxed primitives cannot be directly compared using the `==` and `!=` operators because these operators compare object references rather than object values... Code that depends on implementation-defined behavior is nonportable.

翻译过来就是：**依赖缓存范围写 `==` 的代码是不可移植的**。你本地 JDK 默认缓存到 127 没事，换个 JVM 实现、或者运维给加了 `-XX:AutoBoxCacheMax=1024`，行为就变了。今天测试全绿，明天上线就炸。

## 三、生产环境里这种 bug 长什么样

最常见的翻车场景，是**业务 ID 或金额用了包装类**：

```java
// 用户中心返回的 userId 是 Long，订单里存的也是 Long
Long userIdFromToken = 1000000L;   // 超出缓存
Long userIdFromDB   = 1000000L;

if (userIdFromToken == userIdFromDB) {
    // 鉴权通过
}
```

测试环境用 `userId = 1`、`userId = 100` 这种小 ID，全在缓存里，`==` 一直返回 `true`，测试全过。一上生产，用户 ID 都是七位数起步，`==` 全部返回 `false`，**鉴权大面积失效**。

这类 bug 的可怕之处在于——**它不会报错，只会静默地给出错误答案**。编译器不警告，IDE 默认也不标红（除非开了 Alibaba 或 SonarQube 规则），Code Review 不盯细节很容易漏过去。

## 四、equals 为什么就稳了

`Integer.equals()` 的实现逻辑是这样的：

```java
public boolean equals(Object obj) {
    if (obj instanceof Integer) {
        return value == ((Integer)obj).intValue();
    }
    return false;
}
```

两步：**先判类型、再拆成基本类型比值**。所以它跟缓不缓存、对不对象引用完全没关系，只看数值。

SEI CERT 给的合规写法就是这个：

```java
Integer i1 = 100,  i2 = 100;
Integer i3 = 1000, i4 = 1000;
System.out.println(i1.equals(i2));   // true
System.out.println(i3.equals(i4));   // true  ← == 这里是 false
```

不管数值多大、走没走缓存、是不是 `new` 出来的，只要类型一致、数值相等，`equals` 恒返回 `true`。这才是"值比较"该有的语义。

## 五、三个必须知道的边界

讲完原理，把实战里最容易踩的三个坑补上：

**① `==` 一边是基本类型时会拆箱，变成值比较**

```java
Integer a = 1000;
int b = 1000;
System.out.println(a == b);   // true —— b 是 int，a 自动拆箱
```

这时候 `==` 确实是比值，因为只要有一边是基本类型，另一边的包装类就会被自动拆箱。**但这不代表可以偷懒**——一旦 `a` 是 `null`，拆箱瞬间抛 `NullPointerException`。Oracle 官方文档原话："If your program tries to autounbox null, it will throw a NullPointerException."

**② `equals` 左边不能是 null**

```java
Integer a = null;
a.equals(100);        // NPE
Integer.valueOf(100).equals(a);   // 安全，返回 false
Objects.equals(a, 100);          // 更安全，推荐
```

工程上更稳的写法是 `Objects.equals(a, b)`，两边都容忍 null。

**③ 不同类型的包装类 equals 恒为 false**

```java
Integer a = 100;
Long b = 100L;
a.equals(b);   // false —— 类型不同直接 false，不比值
```

这是 `equals` 契约里"不同类型不相等"的必然结果。跨类型比较要先统一类型，或者用 `longValue()`/`intValue()` 拆了再比。

## 六、所以规约为什么要写"全部"

回到《阿里巴巴 Java 开发手册》那条【强制】的原文：

> 对于 `Integer var = ?` 在 -128 至 127 范围内的赋值，Integer 对象是在 IntegerCache.cache 产生，会复用已有对象，这个区间内的 Integer 值可以直接使用 == 进行判断，但是这个区间之外的所有数据，都会在堆上产生，并不会复用已有对象，这是一个大坑，推荐使用 equals 方法进行判断。

**规约的措辞很讲究**——它没说"`==` 是错的"，而是说"小范围能用但别依赖"。为什么不全盘禁止 `==`？因为技术上一边是基本类型时 `==` 确实安全。但工程上，**让开发者去记忆"这个变量当前是不是基本类型、值在不在缓存区间"本身就是反人性的**。

所以规约选了最保守也最省心的一条路：**同类型包装类之间比值，无脑 `equals`**。牺牲一点点代码啰嗦，换掉一整类静默 bug。这就是"强制"两个字的分量。

