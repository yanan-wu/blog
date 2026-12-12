# 为什么 BigDecimal 能解决浮点数精度丢失？从 0.1 + 0.2 ≠ 0.3 说起

你在控制台敲一句 `System.out.println(0.1 + 0.2);`，得到的不是 `0.3`，而是 `0.30000000000000004`。这不是 Java 的 bug，是 IEEE 754 二进制浮点数本身的宿命。银行账户、电商订单、财务报表里，0.00000000000000004 的误差累积起来就是天文数字。于是 Java 给出了 `BigDecimal`——一个专门为**精确十进制运算**设计的类。

今天就把 `BigDecimal` 为什么能解决精度丢失这件事从头到尾拆一遍，顺便把那些"用了 BigDecimal 依然出 bug"的坑也填上。

## 一、精度丢失的根源：二进制容不下十进制

计算机底层用二进制存储数字。对于整数，二进制可以精确表示。但对于小数，情况就不同了。

十进制的 0.1，用二进制表示是无限循环小数：

```
0.1 (十进制) = 0.0001100110011001100110011... (二进制)
```

因为 IEEE 754 双精度浮点数（`double`）只有 52 位尾数，存不下无限循环，只能截断近似。这就好比用有限位数的十进制去表示 1/3，永远只能得到 0.33333...，不可能精确。

Oracle 官方文档《What Every Computer Scientist Should Know About Floating-Point Arithmetic》（David Goldberg 著）里明确指出：

> Floating-point arithmetic is not exact. It is designed to perform approximate arithmetic efficiently.

**`float` 有效精度约 6-7 位十进制数字，`double` 约 15-16 位**。超出这个范围的运算结果必然有舍入误差。这就是精度丢失的根源。

## 二、BigDecimal 的设计哲学：十进制整数 + 小数点位置

`BigDecimal` 的思路很简单：**既然二进制没法精确表示十进制小数，那我干脆就不转二进制了，全程用十进制算。**

它的内部存储结构是两个核心字段：

- `intVal`（`BigInteger`）：**未经缩放的整数值**
- `scale`（`int`）：**小数点右移的位数**

比如 `BigDecimal("123.45")`，内部存的就是 `intVal = 12345`，`scale = 2`。任何运算都在整数层面完成，最后根据 scale 确定小数点的位置。

这样做的最大好处是：**只要你能用十进制字符串精确写出这个数，`BigDecimal` 就能精确表示它**。0.1 不再是无限循环二进制，而是 `intVal = 1, scale = 1`，完美精确。

`BigDecimal` 的加减乘除全部基于 `BigInteger` 的整数运算，配合 `scale` 的算术规则，保证了结果的**十进制精确性**。加法 `add` 的源码逻辑大致是：对齐两个数的 scale，然后对整数部分做 BigInteger 加法，最后设置新的 scale。

## 三、BigDecimal 凭什么"精准"——不可变、可控精度、舍入模式

### 1. 不可变性（Immutable）

`BigDecimal` 的对象一旦创建，其数值和精度就固定了。每次运算（如 `add`、`multiply`）都返回一个新对象，不会修改原对象。这避免了并发环境下因共享对象被意外修改导致的精度问题。

### 2. 精度可控（MathContext）

`BigDecimal` 允许通过 `MathContext` 指定运算的精度（总有效位数）和舍入模式。比如：

```java
BigDecimal a = new BigDecimal("1.23456789");
BigDecimal b = new BigDecimal("9.87654321");
MathContext mc = new MathContext(5, RoundingMode.HALF_UP);
BigDecimal result = a.add(b, mc); // 保留5位有效数字，四舍五入
```

如果不指定 `MathContext`，默认使用 `UNLIMITED` 精度，即尽可能保留所有位数，直到遇到除不尽的情况才抛出 `ArithmeticException`（要求指定舍入模式）。

### 3. 丰富的舍入模式

`RoundingMode` 枚举提供了 8 种舍入策略（HALF_UP、HALF_EVEN、DOWN、UP 等）。这在金融计算中至关重要——比如银行计息常用 `HALF_EVEN`（银行家舍入）来减小统计偏差。IEEE 754 标准中也规定了类似的舍入方向，但 `BigDecimal` 将其明确化、可编程化。

## 四、用了 BigDecimal 依然踩坑的三种姿势

`BigDecimal` 本身没问题，但用错方式会导致精度丢失。下面三个坑是最常见的：

### 坑一：用 `new BigDecimal(double)` 而不是 `new BigDecimal(String)`

```java
double d = 0.1;
BigDecimal bd1 = new BigDecimal(d);       // 0.100000000000000005551115...
BigDecimal bd2 = new BigDecimal("0.1");   // 0.1 精确
```

`new BigDecimal(0.1)` 实际上是把 `0.1` 的 `double` 近似值（已经是二进制近似了）传给构造函数，然后把这个近似值精确地转换为 `BigDecimal`。结果是"精确地表示了一个不精确的数"。

Oracle 官方文档《BigDecimal JavaDoc》明确警告：

> The results of this constructor can be somewhat unpredictable... use `BigDecimal(String)` in preference.

**正确的做法**：要么用字符串构造，要么用 `BigDecimal.valueOf(double)`——后者内部会用 `Double.toString()` 转换，相当于走了字符串路径。

### 坑二：用 `equals` 比较而不用 `compareTo`

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");
System.out.println(a.equals(b));      // false —— scale 不同
System.out.println(a.compareTo(b));   // 0 —— 数值相等
```

`equals` 比较的是**数值和 scale 都相等**，而 `compareTo` 只比较数值。业务中判断两个金额是否相等，应该用 `compareTo` 或 `signum() == 0`。

### 坑三：除法不指定舍入模式

```java
BigDecimal a = new BigDecimal("1");
BigDecimal b = new BigDecimal("3");
a.divide(b);  // 抛出 ArithmeticException: Non-terminating decimal expansion
```

1 ÷ 3 是无限循环小数，如果不限制精度和舍入模式，`BigDecimal` 不知道该怎么处理，只能抛异常。正确的做法是指定 `scale` 和 `RoundingMode`：

```java
a.divide(b, 2, RoundingMode.HALF_UP);  // 0.33
```

## 五、BigDecimal 的代价与取舍

精度不是免费的。`BigDecimal` 相比 `double` 有几个明显劣势：

- **性能差**：基于 `BigInteger` 的大整数运算，远慢于硬件原生支持的浮点运算。基准测试显示，`BigDecimal` 加法大约是 `double` 加法的几十到几百倍（取决于数值大小）。
- **内存占用大**：每个 `BigDecimal` 对象包含 `BigInteger` 数组，对象头开销也大。
- **代码冗长**：不能直接用运算符，必须调用方法。

因此业界约定俗成的原则是：**科学计算、图形渲染、机器学习用 `double`；货币、财务、税务、合同金额用 `BigDecimal`**。

《Effective Java》第 60 条也说得很清楚：

> If you need precise answers, use `BigDecimal`, `int`, or `long` for monetary calculations.

## 六、总结

`BigDecimal` 能解决精度丢失问题的根本原因在于：

1. **放弃了二进制浮点数表示法**，改用十进制整数 + 小数点位置的存储方式，从根本上避免了二进制无法精确表示十进制小数的缺陷。
2. **提供了可控的精度和舍入模式**，让程序员能明确告诉系统"我要保留几位、怎么舍入"，而不是依赖硬件和编译器的隐式行为。
3. **不可变性**保证了运算过程中数值和精度不会被意外篡改。

但它不是银弹——用错构造方法、误用 `equals`、忘记指定舍入模式，照样会产生精度问题。理解其内部机制，才能用好这把手术刀。

