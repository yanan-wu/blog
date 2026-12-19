# Java volatile：它管可见性和有序性，唯独不管原子性

先看一段几乎每个人都写过、也都踩过的代码：

```java
public class Worker {
    private boolean running = true;

    public void shutdown() { running = false; }

    public void run() {
        while (running) {
            // 干活
        }
    }
}
```

一个线程跑 `run()`，主线程调 `shutdown()`。逻辑上看天衣无缝——`running` 改成 false，循环就该退出。但实际跑起来，工作线程可能**永远停不下来**。

原因不是 `running` 没被改，而是工作线程**根本没看见**这次修改。给它加上 `volatile`，问题消失。

这就是 `volatile` 最朴素的出场方式。但它到底保证了什么、没保证什么，边界在哪儿，很多人是模糊的。今天把这块讲透。

## 一、JLS 里的两句话，定义了 volatile 的全部

Java 语言规范对 `volatile` 的定义集中在两处，加起来就两句话。

**第一句在 JLS §8.3.1.4**：一个字段可以声明为 volatile，此时 JLS 对其读写施加特殊约束。

**第二句在 JLS §17.4.5**，也就是 happens-before 规则里的第四条：

> A write to a volatile field (§8.3.1.4) **happens-before** every subsequent read of that field.

翻译：**对 volatile 字段的写，happens-before 后续每一次对该字段的读**。

这一条同时给了你两样东西：

- **可见性**：写完之后，后续读一定能看到最新值，不会被 CPU 缓存或寄存器里的旧副本挡住
- **有序性**：volatile 写之前的操作，不会被重排到写之后；volatile 读之后的操作，不会被重排到读之前

注意措辞——**"后续的读"**。happens-before 是有方向的，它保证的是"写在前、读在后"这个顺序下的可见性，不是"任何时候读都能看到最新值"。这点后面会展开。

## 二、它不保证什么：i++ 依然会丢

这是 `volatile` 最大的误解来源。看这段：

```java
private volatile int count = 0;

public void increment() {
    count++;   // ❌ 依然线程不安全
}
```

`count++` 在字节码层面是三步：**读 count → 加 1 → 写回 count**。`volatile` 只保证每一步的读和写各自是原子的、可见的，但**这三步整体不是原子的**。

两个线程同时执行，完全可能出现：A 读到 0，B 读到 0，A 写回 1，B 写回 1。两次自增，结果还是 1。

《Java Concurrency in Practice》第 3 章对此的表述很直接：volatile 变量提供的可见性保证，**不等于**原子性保证；`count++` 这种"读-改-写"复合操作，必须用锁或 `AtomicInteger`。

所以判断一个变量能不能只用 `volatile`，标准是：**写入的新值是否独立于当前值**。

- `flag = true` ✅ 新值和旧值无关，volatile 够用
- `count++` ❌ 新值依赖旧值，volatile 不够
- `if (x == null) x = new Obj()` ❌ 判断和赋值之间有间隙，volatile 不够

## 三、底层靠什么实现：内存屏障

规范只说了"要有这个效果"，没说怎么做。HotSpot 的做法是插**内存屏障（Memory Barrier）**。

Doug Lea 在《JSR-133 Cookbook for Compiler Writers》里定义了四种屏障，HotSpot 按这个规范落地：

| 屏障 | 作用 |
|---|---|
| LoadLoad | 保证前面的读先于后面的读 |
| StoreStore | 保证前面的写先于后面的写 |
| LoadStore | 保证前面的读先于后面的写 |
| StoreLoad | 保证前面的写先于后面的读（最重） |

对 `volatile` 写，HotSpot 在**写之前插 StoreStore**（防止前面的普通写被重排到 volatile 写之后），**写之后插 StoreLoad**（防止 volatile 写和后面的读乱序）。

对 `volatile` 读，在**读之后插 LoadLoad 和 LoadStore**（防止后面的读写被提到 volatile 读之前）。

有意思的是，**在 x86 上这些屏障大部分是空操作**。x86 用的是 TSO（Total Store Order）内存模型，硬件本身就保证了 LoadLoad、StoreStore、LoadStore 的顺序，只有 StoreLoad 需要软件介入。所以 HotSpot 的 `orderAccess_linux_x86.inline.hpp` 里，`fence()` 的实现是一条带 `lock` 前缀的空操作指令，靠它充当全屏障。

这也解释了一个常见说法：**x86 上 volatile 读的开销几乎为零，volatile 写的开销主要来自那条 lock 指令**。但这个结论不能推广到 ARM——ARM 是弱内存模型，volatile 读写都需要真实的屏障指令，开销明显更高。

## 四、一个必须知道的历史：Java 5 之前 volatile 是残废的

很多人不知道，`volatile` 的语义在 **Java 5 被重写过一次**。

Java 5 之前，JMM 存在严重缺陷——**volatile 写可以被重排到它前面的普通写之前**。这意味着即使你给字段加了 `volatile`，也无法保证"volatile 写之前的那些普通写"对其他线程可见。

这个缺陷最著名的受害者就是**双重检查锁定（DCL）单例**：

```java
public class Singleton {
    private static Singleton instance;   // Java 5 前加 volatile 也救不了

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();   // 三步操作可能重排
                }
            }
        }
        return instance;
    }
}
```

`instance = new Singleton()` 拆开是：**分配内存 → 调用构造器初始化 → 把引用赋给 instance**。旧 JMM 允许第 2 步和第 3 步重排，于是别的线程可能拿到一个"引用非 null、但字段全是默认值"的半成品对象。

2001 年，David Bacon 等人发表了著名的《The Double-Checked Locking is Broken》声明，明确指出在当时的 Java 内存模型下，DCL **无论怎么加 volatile 都无法修复**。

转机出现在 **JSR-133**——Java 5 随 JSR-133 发布了全新的内存模型，把 volatile 的语义补完整了。从此 DCL 加上 volatile 才真正可用。这也是为什么老代码里 DCL 是反面教材，新代码里它却是合法写法——**分界线就在 Java 5**。

## 五、三个正确的使用姿势

**① 状态标志位**

```java
private volatile boolean stopped = false;

public void stop() { stopped = true; }

public void loop() {
    while (!stopped) { /* 干活 */ }
}
```

新值独立于旧值，写一次读多次，volatile 是最合适的工具。这是官方教程里给的第一个例子。

**② 双重检查锁定（Java 5+）**

```java
private static volatile Singleton instance;
```

`volatile` 在这里的作用是**禁止"初始化"和"赋值引用"重排**，保证别的线程要么看到 null，要么看到一个完全初始化好的对象，不会看到半成品。

**③ 一次性安全发布**

```java
private volatile Config config;

public void reload() {
    Config newConfig = loadFromDisk();   // 耗时构建
    this.config = newConfig;             // volatile 写，一次性发布
}
```

构建过程在普通变量里完成，最后一步用 volatile 写"交棒"。读线程要么看到旧配置，要么看到完整的新配置，不会看到"构建到一半"的状态。

## 六、三个常见的误用

**误用一：volatile 数组**

```java
private volatile int[] arr = new int[10];
arr[0] = 1;   // ❌ 这个写不受 volatile 保护
```

`volatile` 修饰的是**数组引用**，不是数组元素。`arr[0] = 1` 是对元素的普通写，没有任何可见性保证。要保证元素级别的可见性，得用 `AtomicIntegerArray`。

**误用二：指望 volatile 保护多个变量的一致性**

```java
private volatile int x;
private volatile int y;

public void update() {
    x = 1;
    y = 2;   // ❌ 读线程可能看到 x=1 但 y 还是旧值
}
```

两个 volatile 写之间没有原子性。要保证"x 和 y 同时更新"，必须用锁把它们包在一起。

**误用三：把 volatile 当轻量级锁用**

`volatile` 不阻塞、不加锁、不保证互斥。它解决的是"**看见**"的问题，不是"**排队**"的问题。需要互斥的场景，老老实实上锁。

## 七、和 synchronized 的边界

一张表划清界限：

| 能力 | `volatile` | `synchronized` |
|---|---|---|
| 可见性 | ✅ | ✅ |
| 有序性 | ✅（单向） | ✅（双向） |
| 原子性 | ❌（仅单次读写） | ✅ |
| 互斥 | ❌ | ✅ |
| 阻塞线程 | ❌ | ✅ |
| 能否修饰局部变量 | ❌ | — |

一个补充：**`volatile` 还能保证 long 和 double 单次读写的原子性**。JLS §17.7 规定，非 volatile 的 long/double 读写在某些平台上可能被拆成两次 32 位操作，中间可能被插队；加上 volatile 之后就保证原子了。虽然现代 64 位 JVM 上这个差异基本观察不到，但规范层面它确实存在。

## 八、收个尾

把 `volatile` 的定位浓缩成一句话：

> **它保证的是"一个线程写了，别的线程能看见，而且看到的顺序是对的"；它不保证"多个线程同时写不会打架"。**

所以判断要不要用 volatile，就问两个问题：

1. 这个变量的写入是否**独立于当前值**？（是 → 可以考虑）
2. 这个变量是否需要**和其他变量保持一致性**？（否 → 可以考虑）

两个都过关，volatile 就是对的；任何一个不过关，请上锁。
