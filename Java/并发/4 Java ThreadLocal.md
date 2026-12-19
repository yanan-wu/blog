# Java ThreadLocal：它不是“线程安全的共享变量”，而是“每人一份的私房钱”

`ThreadLocal` 大概是 Java 并发包里被误解最深的一个类。名字里带 Local，很多人就以为它是“线程安全的共享容器”——不是的。它压根不共享，它的设计是**给每个线程发一份独立副本**，彼此看不见对方的。

用对了是解耦利器，用错了是内存泄漏 + 数据串号的双料杀手。今天把它从官方定义讲到线程池里的翻车现场，中间把“弱引用到底是不是泄漏元凶”这个争了十几年的老问题一次性厘清。

## 一、官方定义：每人一份独立副本

Oracle 的 JavaDoc 说得非常直白：

> This class provides thread-local variables. These variables differ from their normal counterparts in that each thread that accesses one (via its `get` or `set` method) has its own, **independently initialized copy** of the variable. ThreadLocal instances are typically private static fields in classes that wish to associate state with a thread (e.g., a user ID or Transaction ID).

三个关键词拎出来：

- **independently initialized copy**：每个线程一份独立副本，不是共享
- **private static fields**：典型用法是私有静态字段
- **associate state with a thread**：它的语义是“把状态和线程绑定”，不是“把状态在多线程序间共享”

再看几个核心方法的官方语义：

- **`get()`**：返回**当前线程**的副本；如果当前线程还没有值，就调用 `initialValue()` 初始化后再返回
- **`set(T value)`**：设置**当前线程**的副本
- **`remove()`**：删除**当前线程**的值；之后如果再 `get()`，会重新触发 `initialValue()`
- **`withInitial(Supplier)`**（Java 8+）：用一个 Supplier 决定初始值，省得匿名内部类重写 `initialValue()`

注意所有方法的主语都是“**当前线程**”。这就是 ThreadLocal 的全部魔法——**它自己不存值，值存在线程身上**。

## 二、底层：值挂在 Thread 上，不在 ThreadLocal 上

这是理解 ThreadLocal 的分水岭。很多人画内存图画反了，以为结构是“ThreadLocal → Map → 值”，实际是反过来的：

```
Thread (当前线程)
  └── threadLocals: ThreadLocalMap
        └── Entry[] 
              ├── Entry(key=WeakRef<ThreadLocal#1>, value=值#1)
              └── Entry(key=WeakRef<ThreadLocal#2>, value=值#2)
```

**ThreadLocalMap 是 Thread 的字段，不是 ThreadLocal 的字段**。ThreadLocal 本身只是一个“钥匙”，真正的存储挂在线程对象上。

这个设计带来两个直接后果：

1. **无锁隔离**：因为每个线程只碰自己的 map，压根没有竞争，不需要 synchronized
2. **线程活着，map 就活着**：线程不死，map 里的 Entry 就不会自动消失——这是后面所有泄漏问题的源头

Entry 的结构也很关键：

```java
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;   // 强引用
    Entry(ThreadLocal<?> k, Object v) {
        super(k);   // key 是弱引用
        value = v;  // value 是强引用
    }
}
```

**key 弱引用、value 强引用**——这一行代码是后面所有争论的核心。

## 三、内存泄漏：元凶不是弱引用，是线程不死

关于 ThreadLocal 泄漏，坊间流传最广的说法是“因为 key 是弱引用所以泄漏”。**这个说法是错的**，方向搞反了。

先看引用链：

```
Thread(存活) → ThreadLocalMap → Entry[] → Entry 
                                    ├─ key: WeakReference → null（已被 GC）
                                    └─ value: 强引用 → 业务对象（回收不掉）
```

当外部不再持有某个 ThreadLocal 的强引用时，GC 会把 key 清成 null。但 **Entry 对象还在数组里，value 还被强引用着**。只要线程活着，这条链就断不了，value 就回收不掉。这种条目叫 **stale entry（陈旧条目）**。

那弱引用是干嘛的？**它是保护，不是祸根**：

- 如果 key 用强引用：ThreadLocal 对象本身永远回收不掉，泄漏得更彻底
- 用弱引用：至少 ThreadLocal 这个“钥匙”能被回收，把问题收窄成“value 暂时滞留”

**所以泄漏的真正原因是：线程长期存活 + 没调用 remove()**。跟 key 是强是弱关系不大。

那 JDK 不管吗？管，但是**机会式清理**：

- `get()` 探测路径上碰到 stale entry 会顺手清
- `set()` 命中 stale 或扩容时触发 `cleanSomeSlots` 启发式清理
- `remove()` 显式清掉指定 key

问题是——**这些清理都依附于你对同一个 ThreadLocal 的后续操作**。如果一个池化线程处理完请求 A 之后再也不碰这个 ThreadLocal，那些 stale entry 就会一直挂着，直到线程死亡或下次碰巧触发清理。

## 四、线程池：泄漏和串号的双重现场

普通线程用完就结束，map 跟着线程一起回收，问题不大。**线程池才是重灾区**——核心线程跟 JVM 一样长命。

看这段典型翻车代码：

```java
private static final ThreadLocal<User> CURRENT_USER = new ThreadLocal<>();

public void handle(Request req) {
    CURRENT_USER.set(req.getUser());
    doBusiness();
    // 忘了 remove
}
```

两个后果同时发生：

**① 内存泄漏**：`worker-1` 处理完请求 A，value（User 对象）还挂在它的 map 里。池子不销毁线程，这个 User 就一直被引用着。请求越多，堆积越多。

**② 数据串号（更致命）**：请求 B 恰好也分配到 `worker-1`，如果 B 的处理链路上某个环节忘了 set 就直接 `get()`，读到的会是**请求 A 的 User**。用户 A 的操作被记到用户 B 名下——这种 bug 排查起来能要命。

**正确写法只有一个**：

```java
public void handle(Request req) {
    CURRENT_USER.set(req.getUser());
    try {
        doBusiness();
    } finally {
        CURRENT_USER.remove();   // 必须 finally
    }
}
```

为什么必须 `finally`？因为异常、提前 return、下游超时都会跳过普通清理语句，只有 finally 兜得住。

**一个常见误区**：`set(null)` 不能替代 `remove()`。`set(null)` 只是把 value 改成 null，Entry 还在数组里；“当前没有值”和“Entry 已删除”是两回事，后者语义更干净，也能让 stale entry 有机会被清理。

**另一个误区**：`static final` 不能替代 `remove()`。static final 保证的是“钥匙”（ThreadLocal 实例）长期可达、不会变成 null key，但 value 该留还是留。两件事，别混。

## 五、父子线程传值：InheritableThreadLocal 的边界

普通 ThreadLocal 在子线程里读是 null。想让子线程继承父线程的值，用 `InheritableThreadLocal`：

```java
private static final ThreadLocal<String> CTX = new InheritableThreadLocal<>();

CTX.set("trace-123");
new Thread(() -> System.out.println(CTX.get())).start();   // 输出 trace-123
```

原理是**子线程 `Thread` 构造时，会把父线程的 `inheritableThreadLocals` 拷一份给自己**。

**但只在“创建线程”那一刻拷贝一次**。放进线程池就废了——池里的线程早就被创建好了，任务提交时父线程的新值根本传不进去。

## 六、线程池上下文传递：TTL 出场

阿里开源的 **TransmittableThreadLocal（TTL）** 就是专门补这个洞的：

> TransmittableThreadLocal 继承并加强 InheritableThreadLocal 类，解决“任务提交给线程池时的 ThreadLocal 值传递到任务执行时”的问题。

核心机制三步走：

1. **捕获（capture）**：任务提交那一刻，拍下父线程所有 TTL 的快照
2. **重放（replay）**：工作线程执行任务前，把快照灌进工作线程的 map
3. **恢复（restore）**：任务执行完，把工作线程 map 还原成任务提交前的样子

第三步“恢复”是关键——**不恢复的话，下一个复用这个线程的任务会读到上一个任务的值，串号又回来了**。

典型场景：分布式链路追踪、日志 MDC、Request 级 Cache、灰度标透传。接入方式是包一下 Runnable 或包一下线程池：

```java
ExecutorService pool = TtlExecutors.getTtlExecutorService(originalPool);
pool.submit(TtlRunnable.get(task));
```

> ⚠️ 一个容易忽略的点：TTL 默认传递的是**引用**，不是深拷贝。如果传递对象是可变的，跨线程之后就不再是“线程封闭”了，业务代码自己要保证线程安全。

## 七、什么时候该用，什么时候别用

| 场景 | 建议 |
|---|---|
| 用户上下文、traceId、租户 ID 这类“请求级只读上下文” | ✅ 用，配 try/finally remove |
| Spring 事务、MyBatis 会话、日志 MDC | ✅ 框架已经在用，跟着用就行 |
| 想拿 ThreadLocal 当“线程安全的共享缓存” | ❌ 别用，语义完全不对 |
| 线程池里跨任务传值 | ❌ 原生 ThreadLocal 不行，上 TTL |
| 父子线程一次性传值 | ✅ InheritableThreadLocal 够用 |
| 大对象、连接、Session | ❌ 别塞，泄漏代价太高 |

一个补充趋势：**JDK 25 引入的 ScopedValue（JEP 506）** 是 ThreadLocal 的补充方案——值的作用域和代码块结构绑定，出作用域自动消失，从设计上消灭“忘记 remove”这类问题。但官方明确它是**补充不是替代**，ThreadLocal 没有被废弃。老代码继续用没问题，新代码里“写一次读多次的只读上下文”可以优先考虑 ScopedValue。

## 八、收个尾

把 ThreadLocal 的认知压成四句：

1. **值挂在线程上，ThreadLocal 只是钥匙**——不是共享容器，是每人一份
2. **泄漏的元凶是“线程不死 + 没 remove”，不是弱引用**——弱引用反而是保护机制
3. **线程池里必须 `try/finally remove()`**——`set(null)` 和 `static final` 都替代不了
4. **跨线程池传上下文用 TTL，别硬扛 InheritableThreadLocal**——后者只在建线程时拷一次

ThreadLocal 本身不难，难的是**它把“清理责任”完全甩给了使用者**。JVM 只做机会式清理，不承诺及时回收。用它的正确姿势不是“会不会用”，而是“**有没有想清楚谁来收尾**”。

