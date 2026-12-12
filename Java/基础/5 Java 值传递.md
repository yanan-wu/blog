# Java 只有值传递，没有引用传递——彻底讲透参数传递的本质

"Java 到底是值传递还是引用传递？"这道题在技术论坛上吵了二十年，至今还有人坚信"对象是引用传递"。我见过面试官自己都说不清，也见过工作五年的人画错内存图。今天咱们就把这件事彻底掰扯清楚——**Java 只有值传递，没有引用传递**。这是 Java 语言规范白纸黑字写死的，不是观点，是事实。

## 一、先统一定义：什么才算"值传递"和"引用传递"

很多争论之所以打起来，是因为双方对术语的定义就没对齐。我们先按计算机科学界的通用定义来：

- **值传递（pass by value）**：调用方法时，把实参的**副本**传递给形参。方法内部对形参的任何修改，都不会影响实参本身。
- **引用传递（pass by reference）**：调用方法时，把实参的**内存地址（引用）本身**传递给形参。形参和实参指向同一块内存，方法内部对形参的修改（包括改变形参指向的对象）会直接影响实参。

关键区别在于：**值传递下，形参是实参的拷贝，改形参不影响实参；引用传递下，形参就是实参的别名，改形参就是改实参**。

这个定义来自《The Art of Computer Programming》和《Programming Language Pragmatics》等经典教材，也被 Java 语言规范采纳。

## 二、Java 的基本类型：毫无争议的值传递

先看最简单的例子：

```java
public static void change(int x) {
    x = 20;
}

public static void main(String[] args) {
    int a = 10;
    change(a);
    System.out.println(a);  // 输出 10
}
```

`change` 方法内部把形参 `x` 改成 20，但 `main` 里的 `a` 依然是 10。这是因为 `a` 的值（10）被复制了一份给了 `x`，`x` 再怎么改也影响不到 `a`。**这就是标准的值传递**，没人有异议。

## 三、Java 的引用类型：争议的核心在这里

现在看引用类型的例子：

```java
public static void swap(Person p1, Person p2) {
    Person temp = p1;
    p1 = p2;
    p2 = temp;
}

public static void main(String[] args) {
    Person alice = new Person("Alice");
    Person bob = new Person("Bob");
    swap(alice, bob);
    System.out.println(alice.getName());  // 输出 Alice，不是 Bob
    System.out.println(bob.getName());    // 输出 Bob，不是 Alice
}
```

`swap` 方法试图交换两个对象的引用，但失败了。`main` 中的 `alice` 和 `bob` 依然指向原来的对象。这说明：**方法内部对形参引用本身的修改（即让形参指向另一个对象）不会影响实参**。这和基本类型的行为完全一致——形参是实参的副本。

那为什么很多人会觉得 Java 是引用传递呢？因为他们看到了另一种操作：

```java
public static void rename(Person person) {
    person.setName("New Name");
}

public static void main(String[] args) {
    Person alice = new Person("Alice");
    rename(alice);
    System.out.println(alice.getName());  // 输出 New Name
}
```

这里 `rename` 方法修改了 `person` 所指向对象的内部状态，并且这个修改在 `main` 中可见。有人就据此认为"Java 是引用传递"。

**但这是个误解。** 让我们画一下内存图：

1. `main` 中 `alice` 是一个引用（可以理解为指针），它保存了 `Person` 对象的内存地址，假设是 `0x100`。
2. 调用 `rename(alice)` 时，Java 把 `alice` 的值（即地址 `0x100`）复制一份传给形参 `person`。此时 `person` 也指向 `0x100`。
3. `person.setName(...)` 是通过 `person` 持有的地址找到对象，修改了对象内部的 `name` 字段。
4. 由于 `alice` 和 `person` 指向的是**同一个对象**，所以 `alice` 也能看到这个修改。

**关键在于：`person` 本身是 `alice` 的副本，但两者指向同一个对象。通过副本修改对象内部状态是可以的，但改变副本的指向（让 `person` 指向别的对象）不会影响 `alice`。** 这正是值传递的特征——形参是实参的副本，形参可以改变它所指向对象的内容，但不能改变实参本身的值（即地址）。

## 四、Java 语言规范的铁证

Java 语言规范（Java Language Specification，JLS）第 8.4.1 节"Formal Parameters"中写道：

> When the method or constructor is invoked (§15.12), the values of the actual argument expressions initialize newly created parameter variables, each of the declared type, before execution of the body of the method or constructor.

翻译：当方法或构造函数被调用时，实参表达式的值会初始化新创建的参数变量。

注意这里的措辞——**"values of the actual argument expressions"**。也就是说，传递给方法的是实参的**值**。对于引用类型，这个值就是对象的引用（地址）。这个引用本身是按值传递的。

此外，JLS 第 4.3.1 节"Objects"也指出：

> An object is a class instance or an array. The reference values (often just references) are pointers to these objects, and a special null reference, which refers to no object.

对象引用本质上是一个指针值，而这个值是按值传递的。

Oracle 官方 Java 教程中也有明确的说法：

> Primitive arguments, such as an int or a double, are passed into methods by value. This means that any changes to the values of the parameters exist only within the scope of the method. When the method returns, the parameters are gone and any changes to them are lost.
>
> Reference data type parameters, such as objects, are also passed into methods by value. This means that when the method returns, the passed-in reference still references the same object as before. However, the values of the object's fields can be changed in the method, if they have the proper access level.

（出自 Oracle 官方教程《Passing Information to a Method or a Constructor》）

官方清清楚楚写着：**引用数据类型参数也是按值传递的**。

## 五、为什么这个误解如此顽固？

原因有三：

1. **中文语境下的"引用"一词有歧义**。Java 里说的"引用"（reference）是指向对象的指针。而"引用传递"（pass by reference）是另一种参数传递机制。很多人把"传递引用"等同于"引用传递"，其实前者说的是传递的内容是引用（值），后者说的是传递的方式是引用（别名）。
2. **其他语言的干扰**。C++ 中有真正的引用传递（使用 `&`），而 Java 没有对应的语法。习惯了 C++ 的人容易把 Java 的引用类型误认为是引用传递。
3. **可以通过引用修改对象状态**。如上所述，这种能力让人误以为整个引用本身也被传递了，但其实只是传递了引用的副本。

## 六、如何证明 Java 只有值传递？

除了上面的 `swap` 失败案例，还有一个更直接的证据：**Java 没有提供任何语法来获取变量的地址或创建变量的别名**。在 C/C++ 中，你可以用 `&` 取地址，用 `*` 解引用，实现真正的引用传递。但在 Java 中，你无法做到"让形参成为实参的别名"——形参始终是独立的局部变量，初始化为实参值的副本。

## 七、总结与实践建议

- **Java 只有值传递**。基本类型传递的是值的副本，引用类型传递的是引用（地址）的副本。
- 方法内修改形参本身（如重新赋值）不会影响实参。
- 方法内通过形参修改对象内部状态会影响实参指向的对象，因为两者指向同一对象。
- 不要再说"对象是引用传递"了，那是错误的。正确的说法是：**对象引用是按值传递的**。

理解这一点，对于编写正确的方法、避免副作用、理解不可变对象的重要性都有帮助。比如在设计 API 时，如果你不希望方法修改传入的对象，就应该传入不可变对象（如 `String`、`Integer`）或者显式复制对象后再传入。

