# Object.wait()：为什么必须写在 while 里，为什么必须包在 synchronized 里

`wait()` 是 Java 1.0 就存在的原语，二十多年过去，它依然是面试题里的常客，也依然是生产事故的高发区。原因不在于它难，而在于它的规则全是"隐式"的——编译器不拦你，IDE 不标红，代码看着挺顺，一跑起来就卡死或者莫名唤醒。

今天把 `wait()` 的几条硬规矩从 JavaDoc 和 JLS 里抠出来讲清楚。看完你会发现，那些"必须"不是风格建议，是语义前提。

## 一、wait() 到底做了什么：JavaDoc 里的三步

`Object.wait()` 的官方注释写得极其精确，拆开就是三个动作：

> The current thread must own this object's monitor. The thread releases ownership of this monitor and waits until another thread notifies threads waiting on this object's monitor to wake up either through a call to the `notify` method or the `notifyAll` method. The thread then waits until it can re-obtain ownership of the monitor and resumes execution.

翻译成流程：

1. **前提**：当前线程必须持有这个对象的 monitor
2. **动作**：释放 monitor，把自己挂到这个对象的 **wait set** 上
3. **恢复**：被唤醒后，**重新竞争 monitor**，抢到了才继续往下走

第三步最容易被忽略。很多人以为 `notify()` 一喊，等待线程立刻就跑了——**不是的**。被唤醒的线程只是从 wait set 挪到了"等锁队列"，还得跟其他线程一起抢 monitor。抢不到就继续阻塞。所以从 `notify()` 返回到等待线程真正恢复执行，中间隔着一次完整的锁竞争。

JLS §17.2 对 wait set 有正式定义：

> Every object, in addition to having an associated monitor, has an associated wait set. A wait set is a set of threads.

每个对象都有一个 monitor，外加一个 wait set。这两样东西是绑定的，这也是为什么 `wait()` 定义在 `Object` 上而不是 `Thread` 上——**它操作的是"某个对象的等待队列"，不是"线程自己"**。

## 二、为什么必须写在 synchronized 里

`wait()` 的第一条规矩：不在 `synchronized` 块里调用，直接抛 `IllegalMonitorStateException`。

```java
Object lock = new Object();
lock.wait();   // ❌ IllegalMonitorStateException: current thread is not owner
```

为什么这么严？因为 `wait()` 的核心动作是"**释放 monitor**"。你没持有，释放什么？

更深一层的原因是**竞态**。考虑这段代码：

```java
if (!condition) {
    lock.wait();   // 假设这里不要求持锁
}
```

从"判断 condition 为假"到"调用 wait 挂起"，中间是有时间窗口的。如果另一个线程恰好在这个窗口里把 condition 改成真、并调了 `notify()`，那么这次通知就**丢了**——等待线程还没进 wait set，通知已经发完了。等它真的挂上去，就再也没人来叫醒它。

`synchronized` 把"判断条件"和"进入等待"包成了一个原子操作，堵住了这个窗口。这就是所谓的 **lost wakeup problem**，也是 `wait()` 强制要求持锁的根本理由。

## 三、为什么必须写在 while 里，不能写 if

这是 `wait()` 最著名的一条规矩。JavaDoc 的原话毫不含糊：

> A thread can also wake up without being notified, interrupted, or timing out, a so-called **spurious wakeup**. While this will rarely occur in practice, applications must guard against it by testing for the condition that should have caused the thread to be awakened, and continuing to wait if the condition is not satisfied. In other words, **waits should always occur in loops**.

虚假唤醒（spurious wakeup）是操作系统层面的现象——线程可能在没有任何通知的情况下自己醒过来。它罕见，但**规范允许它发生**，所以代码必须防。

用 `if` 的写法：

```java
synchronized (lock) {
    if (!ready) {
        lock.wait();     // ❌ 醒来后不再检查条件
    }
    doSomething();       // 条件可能还是不满足
}
```

用 `while` 的写法：

```java
synchronized (lock) {
    while (!ready) {
        lock.wait();     // ✅ 醒来后重新检查，不满足继续等
    }
    doSomething();
}
```

`while` 的作用不只是防虚假唤醒，它还顺手解决了另外两个问题：

- **被 notify 了但条件仍不成立**：多个线程等同一个条件，`notify()` 随机叫醒一个，被叫醒的那个未必是"条件对它成立"的那个
- **抢锁期间条件又变了**：从被唤醒到真正拿到锁之间，别的线程可能已经把条件改回去了

这三种情况都指向同一个结论——**`wait()` 返回不代表条件成立，只代表"值得再看一眼"**。所以必须循环。

## 四、notify 和 notifyAll 的选择

`notify()` 的 JavaDoc 写得很坦白：

> If any threads are waiting on this object, one of them is chosen to be awakened. The choice is arbitrary and occurs at the discretion of the implementation.

**"任意挑选，由实现自行决定"**——HotSpot 的具体策略是实现细节，你不能依赖它。

这就带来一个经典陷阱：如果 wait set 里有多种条件的等待者（比如生产者等"队列不满"、消费者等"队列不空"），`notify()` 万一叫醒了"条件不成立"的那一类，它检查完发现还得等，又睡回去，而真正该醒的那个还在睡——**信号就这么被吞了**。

`notifyAll()` 把所有等待者都叫醒，让它们各自检查条件，不满足的自己回去睡。代价是一次"惊群"（thundering herd），但换来的是正确性。

所以业界的默认建议是：**除非你能严格证明 wait set 里只有一种条件的等待者，否则一律用 `notifyAll()`**。《Java Concurrency in Practice》里对此的表述是，使用 `notify` 而非 `notifyAll` 属于需要仔细论证的优化，不是默认选项。

## 五、wait 和 sleep 的区别：一张表说清

这两个方法经常被拿来对比，因为它们都"让线程停下来"，但机制完全不同：

| 维度 | `Object.wait()` | `Thread.sleep()` |
|---|---|---|
| 所属 | `Object` 的实例方法 | `Thread` 的静态方法 |
| 是否释放锁 | **释放** monitor | **不释放**任何锁 |
| 是否要求持锁 | 必须，否则抛 IMSE | 不要求 |
| 唤醒方式 | notify/notifyAll/interrupt/超时 | 只能等超时或被 interrupt |
| 线程状态 | WAITING / TIMED_WAITING | TIMED_WAITING |
| 典型用途 | 线程间协作 | 单纯延时 |

最关键的一行是第二行。`sleep()` 抱着锁睡觉——你 `synchronized` 块里调 `sleep(10_000)`，这十秒里谁都进不来。这是很多"莫名其妙卡住"的真凶。

另外注意 `wait()` 的线程状态：不带超时的 `wait()` 进 `WAITING`，带超时的进 `TIMED_WAITING`。`Thread.State` 的 JavaDoc 对 `WAITING` 的描述就是"a thread that has called `Object.wait()` on an object is waiting for another thread to call `Object.notify()` or `Object.notifyAll()` on that object"。

## 六、三个重载的细节

`Object` 上有三个 `wait` 方法：

```java
public final void wait() throws InterruptedException
public final native void wait(long timeoutMillis) throws InterruptedException
public final void wait(long timeoutMillis, int nanos) throws InterruptedException
```

几个要点：

- **都是 `final`**，谁都不能重写。这是刻意的——`wait` 的语义由 JVM 保证，不允许被子类篡改
- **`wait()` 等价于 `wait(0)`**，0 表示无限等待，不是"等 0 毫秒立刻返回"
- **超时不保证精确**。JavaDoc 用的是 "The specified amount of real time has elapsed, **more or less**"——"大致上"。调度延迟、时钟精度都会让它偏晚，别拿它当时钟用
- **被中断会抛 `InterruptedException`，并且清除中断标志**。捕获后要么往上抛，要么 `Thread.currentThread().interrupt()` 把标志补回来，别默默吞掉

## 七、现代替代：Condition

Java 5 引入 `java.util.concurrent` 之后，`Object.wait/notify` 有了正式的替代品——`Lock` 接口配套的 `Condition`：

```java
Lock lock = new ReentrantLock();
Condition notFull  = lock.newCondition();
Condition notEmpty = lock.newCondition();

// 生产者
lock.lock();
try {
    while (queue.isFull()) notFull.await();
    queue.put(x);
    notEmpty.signal();
} finally {
    lock.unlock();
}
```

相比 `wait/notify`，`Condition` 解决了两个痛点：

1. **一个锁可以挂多个 Condition**，生产者等 `notFull`、消费者等 `notEmpty`，`signal()` 精确唤醒对应那一组，不用 `notifyAll()` 惊群
2. **支持超时、可中断、公平锁等更细的控制**

但底层语义是一脉相承的：`await()` 同样必须持锁、同样必须写在 `while` 里、同样有虚假唤醒。**换了 API，规矩没变**。

那还用不用 `wait()`？用。JDK 内部大量代码仍在用它（比如 `Thread.join()` 的底层就是 `wait()` 循环），老代码里更是遍地都是。读懂它是维护存量系统的必备技能。

## 八、收个尾

把 `wait()` 的规矩浓缩成四句话：

1. **必须在 `synchronized` 里调**——因为要释放 monitor，也因为要堵住 lost wakeup 的窗口
2. **必须写在 `while` 循环里**——虚假唤醒、错误唤醒、条件回退，三种情况都要求重检
3. **优先 `notifyAll()`**——`notify()` 挑谁是实现自由，赌不起
4. **醒来不等于条件成立**——它只意味着"该看一眼了"

这四条没有一条是风格偏好，全部是 JavaDoc 和 JLS 明文规定的语义前提。违反了不一定立刻报错，但一定会在某个深夜的线上环境里还债。

