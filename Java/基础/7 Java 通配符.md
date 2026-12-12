# Java 通配符：那个问号，到底在替我们挡什么？

第一次写 `List<? extends Number>` 的人，多半是抄来的——照着 IDE 提示补全，编译过了就走人。等哪天手痒往里 `add` 一个 `Integer`，红波浪线立刻糊脸：**"required: capture#1 of ? extends Number"**。

这一刻才是真正理解通配符的入口。它不是"随便装什么类型"的意思，恰恰相反，**它是在编译期给你系安全带**：告诉你这个容器"我知道它是某种 List，但我不告诉你具体是哪种"，于是读写权限就被锁死了。今天就把这个问号从语法讲到设计意图，再落到 PECS 这个绕不开的口诀上。

## 一、先搞清楚：为什么需要通配符

Java 泛型是**不变（invariant）** 的。这句话是理解通配符的地基。

`Integer` 是 `Number` 的子类，但 `List<Integer>` **不是** `List<Number>` 的子类。Oracle 官方教程原话：

> Although `Integer` is a subtype of `Number`, `List<Integer>` is not a subtype of `List<Number>` and, in fact, these two types are not related. The common parent of `List<Integer>` and `List<Number>` is `List<?>`.

为什么设计成不变？因为如果允许 `List<Integer>` 赋值给 `List<Number>`，你就能往里塞一个 `Double`，然后原来那个 `List<Integer>` 取元素时就会在运行时炸 ClassCastException。**泛型的核心承诺是"编译期保证类型安全"，不变性是这个承诺的代价**。

但不变性太紧了——写一个求和方法，难道要为 `List<Integer>`、`List<Double>`、`List<Float>` 各写一份？通配符就是来松这个绑的：**它让你在不放弃类型安全的前提下，表达"某一族 List"**。

## 二、三种通配符，各管一摊

### ① 无界通配符 `?`：只读，且只能读成 Object

`List<?>` 读作"某种未知元素类型的 List"。它可能是 `List<String>`，也可能是 `List<Integer>`，编译器不知道，也不打算猜。

能做什么：
```java
public static void printAll(List<?> list) {
    for (Object o : list) {        // 只能当 Object 读
        System.out.println(o);
    }
}
```

不能做什么：
```java
list.add("hello");   // ❌ 编译不过
list.add(new Object()); // ❌ 也不行
list.add(null);      // ✅ 唯一允许的"元素"
```

报错信息长这样：`method add in interface List<capture#1 of ?> cannot be applied to given types`。**唯一例外是 null**，因为 null 是所有引用类型的合法值，塞进去不会破坏任何具体 List 的类型契约。

> 💡 一个常见误会：`List<?>` 和 `List<Object>` 不是一回事。`List<Object>` 是"元素类型确定就是 Object 的 List"，可以 add 任何东西；`List<?>` 是"元素类型是某个我不知道的类型"，什么都 add 不了（除 null）。前者确定，后者不确定。

### ② 上界通配符 `? extends T`：能读，不能写

`? extends T` 表示"T 或 T 的某个子类型"。注意 Oracle 文档特意强调：这里的 `extends` 同时覆盖"类继承"和"接口实现"两种关系。

```java
public static double sumOfList(List<? extends Number> list) {
    double s = 0.0;
    for (Number n : list) {     // 读出来当 Number 用，安全
        s += n.doubleValue();
    }
    return s;
}

sumOfList(Arrays.asList(1, 2, 3));       // List<Integer> ✅
sumOfList(Arrays.asList(1.2, 2.3));      // List<Double>  ✅
sumOfList(Arrays.asList(1L, 2L));        // List<Long>    ✅
```

为什么能读？因为不管实际是 `List<Integer>` 还是 `List<Double>`，取出来的元素**至少是个 Number**，向上转型到 Number 一定安全。

为什么不能写？
```java
list.add(1);        // ❌
list.add(null);     // ✅ 仍然只有 null 行
```

因为编译器只知道"上界是 Number"，不知道**具体**是哪个子类型。假如这个 `List<? extends Number>` 实际指向一个 `List<Double>`，你 add 一个 Integer 进去，类型安全就崩了。编译器宁可一刀切拒绝所有 add。

### ③ 下界通配符 `? super T`：能写，读只能读成 Object

`? super T` 表示"T 或 T 的某个父类型"。

```java
public static void addNumbers(List<? super Integer> list) {
    list.add(1);              // ✅ 安全：Integer 一定能塞进 Integer/Number/Object 的 List
    list.add(2);
}

addNumbers(new ArrayList<Integer>());  // ✅
addNumbers(new ArrayList<Number>());   // ✅
addNumbers(new ArrayList<Object>());   // ✅
```

为什么能写？因为元素类型的**下界**是 Integer，意味着实际 List 的元素类型至少是 Integer 的父类型，往里放 Integer 一定兼容。

为什么读不爽？
```java
Object o = list.get(0);   // ✅ 只能读成 Object
Integer i = list.get(0);  // ❌ 编译不过
```

因为这个 List 实际可能是 `List<Object>`，里面装的是 String，你当 Integer 读就炸了。所以读出来最保险的类型只能是 Object。

**一个硬规则**：一个通配符**要么有上界、要么有下界，不能同时有**。OpenJDK 的 `WildcardType` 接口注释写得很清楚："A wildcard may have its upper bound explicitly set by an extends clause, its lower bound explicitly set by a super clause, or neither (but not both)."

## 三、PECS：把上面三条拧成一句口诀

Joshua Bloch 在《Effective Java》里给了个记忆口诀——**PECS = Producer Extends, Consumer Super**：

- **生产者（只从里往外读）→ 用 `? extends T`**
- **消费者（只从外往里写）→ 用 `? super T`**
- **又读又写 → 别用通配符，直接用 `T`**

标准库里最经典的示范是 `Collections.copy`：

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (T item : src) {   // src 是生产者
        dest.add(item);    // dest 是消费者
    }
}
```

`src` 只读，所以 `? extends T`；`dest` 只写，所以 `? super T`。这样调用方可以 `copy(List<Number>, List<Integer>)`，也可以 `copy(List<Object>, List<String>)`，灵活性拉满且类型安全。

`Stream.map` 的签名也是同一套路：
```java
<R> Stream<R> map(Function<? super T, ? extends R> mapper);
```
输入侧 `? super T`（消费 T），输出侧 `? extends R`（生产 R）。看到这种"一边 super 一边 extends"的签名，基本就是 PECS 在起作用。

## 四、通配符捕获：那个 `capture#1` 到底是什么

回到开头的报错 `capture#1 of ? extends Number`。这是 javac 内部的一个机制叫**通配符捕获（wildcard capture）**——编译器在求值表达式时，会给每个 `?` 临时绑定一个"新鲜的类型变量"，记作 `CAP#1`、`CAP#2`……

Oracle 官方教程举的例子最能说明问题：

```java
void swapFirst(List<? extends Number> l1, List<? extends Number> l2) {
    Number temp = l1.get(0);
    l1.set(0, l2.get(0));   // ❌ expected CAP#1, got CAP#2
    l2.set(0, temp);        // ❌ expected CAP#2, got Number
}
```

两个 `? extends Number` 看起来一样，但捕获后是**两个不同的类型变量**——`l1` 可能是 `List<Integer>`，`l2` 可能是 `List<Double>`，互相塞元素当然不行。

破解办法是加一个私有辅助方法，让编译器做类型推断：

```java
void foo(List<?> i) {
    fooHelper(i);           // 通过辅助方法捕获通配符
}
private <T> void fooHelper(List<T> l) {
    l.set(0, l.get(0));     // 现在 T 被推断为 CAP#1，编译通过
}
```

这是官方推荐的写法，约定俗成把辅助方法命名为 `原方法名Helper`。以后看到框架源码里一堆 `xxxHelper` 私有方法，八成就是在处理通配符捕获。

## 五、实战里最容易踩的三个坑

**坑一：通配符别用在返回值上**

```java
// ❌ 反模式
public List<? extends User> getActiveUsers() { ... }

// 调用方被迫一路传染通配符
List<? extends User> users = service.getActiveUsers();
users.add(new User());   // 编译不过
```

Joshua Bloch 的原话："Do not use wildcard types as return types. Rather than providing additional flexibility for your users, it forces them to use wildcard types in client code." 入参宽松（用通配符），出参严格（返回具体类型）——这是 Postel 定律在泛型上的映射。

**坑二：`? extends` 不等于"只读集合"，只是编译器不让你写**

通过原始类型引用、或者先转成 `List` 再操作，运行时照样能改。通配符是**编译期约束**，不是运行时不可变。真要不可变用 `List.copyOf` 或 `Collections.unmodifiableList`。

**坑三：泛型方法能不用通配符就不用**

如果一个类型参数在签名里出现两次（比如 `<T> void copy(List<T> src, List<T> dst)`），用 `T` 比用通配符更合适——通配符是给"只用一次、不需要名字"的场景准备的。类型参数能表达"这两个位置是同一个类型"，通配符表达不了。

## 六、一张表收尾

| 写法 | 含义 | 能读 | 能写 |
|---|---|---|---|
| `List<T>` | 元素类型确定是 T | T | T |
| `List<?>` | 某个未知类型 | Object | 仅 null |
| `List<? extends T>` | T 或其子类型 | T | 仅 null |
| `List<? super T>` | T 或其父类型 | Object | T 及其子类型 |

记住这张表，PECS 就不用背了——**你想读就用 extends，你想写就用 super，两头都要就用 T**。

