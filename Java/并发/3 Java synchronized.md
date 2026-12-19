# Java synchronized：锁的到底是谁，很多人第一步就搞错了

面试里问 `synchronized`，十个候选人里八个能背出"保证原子性、可见性、有序性"，但你追问一句"`synchronized` 修饰静态方法和修饰实例方法，锁的是同一个东西吗"，能答利索的不到一半。

这不是背得不熟，是**从来没搞清楚锁的对象是谁**。而这恰恰是 `synchronized` 所有行为的起点——锁错了对象，代码写得再工整也白搭。

今天从"锁谁"讲起，一路讲到 JVM 底层怎么实现，中间把那些流传很广但已经不成立的旧知识顺手纠正掉。

## 一、先回答那个问题：锁的到底是谁

`synchronized` 有三种写法，锁的对象各不相同：

```java
// ① 修饰实例方法 —— 锁的是 this
public synchronized void a() { }

// ② 修饰静态方法 —— 锁的是 Class 对象
public static synchronized void b() { }

// ③ 修饰代码块 —— 锁的是括号里那个对象
public void c() {
    synchronized (lock) { }
}
```

JLS §8.4.3.6 和 §17.1 把这事写得很死：

> A synchronized method acquires a monitor before it executes. For a class (static) method, the monitor associated with the `Class` object for the method's class is used. For an instance method, the monitor associated with `this` is used.

翻译过来：**静态方法锁的是 `Xxx.class`，实例方法锁的是 `this`**。这两把锁毫无关系——一个线程进了静态同步方法，另一个线程照样能进同一个类的实例同步方法，因为它们抢的不是同一把锁。

这就解释了一个经典翻车现场：

```java
public class Counter {
    private static int total;
    public synchronized void add() { total++; }   // 锁的是 this
}
```

`total` 是静态字段，被所有实例共享，但 `add()` 锁的是 `this`——**每个实例一把锁**。两个不同的 `Counter` 对象并发调 `add()`，互不阻塞，`total++` 照样丢数据。

修法只有一个：要么把方法改成 `static synchronized`，要么显式 `synchronized (Counter.class)`。**锁的对象必须和被保护的数据在同一层级上**。

## 二、JLS 里的两条硬规则

除了"锁谁"，JLS 还定了两件事，都很关键。

**规则一：monitor 是可重入的**

JLS §17.1 提到 monitor 有一个**进入计数（entry count）**。同一线程重复获取同一把锁，计数加一；退出时减一，减到零才真正释放。

所以下面这段不会死锁：

```java
public synchronized void outer() {
    inner();   // 同一线程再次进入，正常
}
public synchronized void inner() { }
```

这个设计不是锦上添花，是必需品。没有可重入，任何"同步方法调同步方法"的写法都会自我死锁，继承体系里的 `super.xxx()` 调用更是寸步难行。

**规则二：异常也会释放锁**

JLS 明确：同步方法或同步块无论正常结束还是异常抛出，monitor 都会被释放。

这条和 `ReentrantLock` 形成了鲜明对比——`ReentrantLock` 必须写在 `try/finally` 里手动 `unlock()`，忘了就永久泄漏；`synchronized` 由 JVM 兜底，抛异常也不会把锁带走。**这是它相对手写锁最大的省心之处**。

## 三、三性保证，出处是 happens-before

"原子性、可见性、有序性"这个说法没错，但要知道它从哪来。

**可见性和有序性**来自 JLS §17.4.5 的 happens-before 规则第五条：

> An unlock on a monitor **happens-before** every subsequent lock on that monitor.

一个线程解锁前的所有写操作，对下一个抢到同一把锁的线程**一定可见**。这条规则同时约束了重排序——解锁之前的写不能被重排到解锁之后，加锁之后的读不能被提到加锁之前。

**原子性**则来自互斥本身：同一时刻只有一个线程能持有 monitor，临界区内的代码天然串行。

但这里有个必须说清的边界——**`synchronized` 保证的是"临界区整体的原子性"，不是"某条语句的原子性"**。你把 `i++` 放进同步块，整个"读-加-写"三步被保护了，这才安全；如果只把 `i++` 拆开、一部分在锁内一部分在锁外，照样出事。

## 四、底层：对象头和锁升级（注意版本）

`synchronized` 在 JVM 里靠 **monitor** 实现，而 monitor 的状态挂在**对象头（Object Header）的 Mark Word** 上。

Mark Word 是 HotSpot 的实现细节，不是 JLS 规定。在 64 位 JVM 上它占 8 字节，里面塞了 hashcode、GC 分代年龄、锁标志位等信息。不同锁状态下，这 8 个字节的解读方式完全不同。

围绕它，HotSpot 演化出了一套"锁升级"路径：

**无锁 → 偏向锁 → 轻量级锁 → 重量级锁**

- **偏向锁**：假设锁总是被同一个线程获取，就在 Mark Word 里记下线程 ID，下次这个线程再来，连 CAS 都省了
- **轻量级锁**：出现第二个线程竞争，升级为轻量级锁，靠 CAS 自旋尝试获取
- **重量级锁**：自旋失败或竞争激烈，膨胀为重量级锁，线程真正挂起，走操作系统互斥量

**但这里必须纠正一个已经过时的知识点**：偏向锁在 **JDK 15 被默认禁用**（JEP 374），**JDK 18 起相关代码被彻底移除**。也就是说，如果你现在用的是 JDK 17 及以上，**偏向锁根本不存在**，锁升级路径实际是"无锁 → 轻量级锁 → 重量级锁"。

网上大量文章还在讲"偏向锁默认开启、延迟 4 秒生效、`-XX:BiasedLockingStartupDelay`"，这些在 JDK 15+ 上要么无效、要么参数已被废弃。**看这类资料先确认 JDK 版本**，不然学的是十年前的知识。

至于为什么移除，JEP 374 给的理由是：偏向锁带来的复杂度（尤其在撤销路径上）和维护成本，已经超过了它在现代应用里的收益——受益的主要是老式集合类，而这些类早就换成了 `ConcurrentHashMap` 之类的并发容器。

## 五、四个高频误用

**误用一：锁 String 常量或包装类**

```java
private static final String LOCK = "lock";
synchronized (LOCK) { }
```

字符串常量存在常量池里，**全局唯一**。你项目里任何一个地方写了同样的字面量 `"lock"`，拿到的就是同一个对象——两个毫无关系的模块可能莫名其妙互相阻塞。

包装类同理。`Integer.valueOf(100)` 走缓存池，`synchronized (Integer.valueOf(100))` 锁的是缓存里那个共享对象。

**正确做法：`private static final Object LOCK = new Object();`**，专锁专用，绝不外泄。

**误用二：锁对象中途被换掉**

```java
private Object lock = new Object();

public void reset() {
    lock = new Object();   // ❌ 换锁等于没锁
}
```

线程 A 拿着旧锁进了临界区，线程 B 拿到新锁也进去了——两个线程同时在临界区里。**锁对象必须是 `final`**。

**误用三：锁粒度过粗**

整个方法加 `synchronized`，里面却只有两三行需要保护，剩下全是 IO 或计算。结果是所有线程排成一队等 IO。正确做法是把 `synchronized` 收缩到最小临界区。

**误用四：嵌套锁顺序不一致**

```java
// 线程1
synchronized (a) { synchronized (b) { } }
// 线程2
synchronized (b) { synchronized (a) { } }
```

经典的死锁配方。多个锁的获取顺序必须全局统一。

## 六、和 ReentrantLock 的边界

`synchronized` 不是万能的，`ReentrantLock` 也不是升级版。两者能力对比：

| 能力 | `synchronized` | `ReentrantLock` |
|---|---|---|
| 自动释放 | ✅ 异常也释放 | ❌ 必须 finally unlock |
| 可重入 | ✅ | ✅ |
| 公平锁 | ❌ 非公平 | ✅ 可选 |
| 可中断等待 | ❌ | ✅ `lockInterruptibly` |
| 超时获取 | ❌ | ✅ `tryLock(timeout)` |
| 多条件队列 | ❌ 一个 wait set | ✅ 多个 `Condition` |
| 实现层 | JVM 内置 | JDK 层 AQS |

选择原则很清楚：

- **绝大多数场景用 `synchronized`**——代码短、不会漏 unlock、JIT 能做锁消除和锁粗化
- **需要超时、可中断、公平性、多条件变量时用 `ReentrantLock`**——这些是 `synchronized` 语法上给不了的

Doug Lea 在 `ReentrantLock` 的 JavaDoc 里自己就写了：`synchronized` 能满足的场景优先用它，`ReentrantLock` 是为那些"必须要有额外能力"的场景准备的。**别因为"听说 ReentrantLock 性能更好"就无脑替换**——Java 6 之后两者的吞吐差距已经很小，而 `ReentrantLock` 漏写 `finally` 的风险是实打实的。

## 七、收个尾

把 `synchronized` 的关键认知压成四句：

1. **锁的对象决定一切**——静态方法锁 Class，实例方法锁 this，两者互不相干
2. **锁的层级必须匹配数据的层级**——静态数据用类锁，实例数据用实例锁
3. **可重入和异常自动释放是它的两大红利**，也是它比手写锁省心的根本原因
4. **锁升级路径要看 JDK 版本**——JDK 18 起没有偏向锁，别再照搬老文章

`volatile` 管"看得见"，`synchronized` 管"排好队"。搞清这两者的分工，Java 并发的地基就算打牢了。

