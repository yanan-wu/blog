# Java CompletableFuture：Future 欠的那句“然后呢”，它补上了

`Future` 有个天生短板——**只能拿结果，不能接下一步**。

你 submit 一个任务，拿到一个 `Future`，想干的事只有两件：`get()` 阻塞等结果，或者 `isDone()` 轮询。要是“查完用户再去查订单，查完订单再算总额”这种链式逻辑，用 `Future` 写出来就是一串 `get()`，线程全程阻塞，异步的意义没了大半。

Java 8 引入的 `CompletableFuture` 就是来补这一课的。它不是关键字，是一个类，但用起来的感觉更像**给异步任务装上了管道**——上一段完成，自动触发下一段，中间不用阻塞任何人。

今天把它从官方定义讲到生产环境最容易踩的三个坑。

## 一、官方定位：一个可被组合的计算阶段

Oracle 对 `CompletionStage`（`CompletableFuture` 实现的接口）的定义很精准：

> A stage of a possibly asynchronous computation, that performs an action or computes a value when another CompletionStage completes. A stage completes upon termination of its computation, but this may in turn trigger other dependent stages. 

关键词是 **stage（阶段）** 和 **trigger（触发）**。每个 `CompletableFuture` 不是一个“结果占位符”，而是一个**计算阶段**；阶段完成时，会自动触发挂在它后面的依赖阶段。

JavaDoc 还给出了方法命名的规律，记住这个规律，40 多个方法就不用死背了 ：

- **apply 前缀/后缀** → 参数是 `Function`，**有入参有出参**
- **accept** → 参数是 `Consumer`，**有入参无出参**
- **run** → 参数是 `Runnable`，**无入参无出参**
- **compose** → 参数是“返回 CompletionStage 的函数”，用来**扁平化嵌套**
- **then 前缀** → 依赖**单个**阶段完成
- **Both / Combine** → 依赖**两个阶段都**完成
- **Either** → 依赖**任一**阶段完成
- **Async 后缀** → 异步执行，默认走 commonPool，可传 Executor

看明白这套命名规则，`thenCombineAsync(f, fn, executor)` 这种长名字就能一眼拆开：等两个阶段都完成 → 合并 → 异步 → 用指定线程池。

## 二、最容易用错的一组：thenApply vs thenCompose

这对兄弟是 `CompletableFuture` 里的 `map` 和 `flatMap`。

**`thenApply`**：函数返回**普通值**

```java
CompletableFuture<Integer> len =
    loadUserAsync(id).thenApply(user -> user.getName().length());
```

**`thenCompose`**：函数返回**另一个 CompletableFuture**

```java
CompletableFuture<Order> order =
    loadUserAsync(id).thenCompose(user -> loadOrderAsync(user.getId()));
```

用错会发生什么？把 `thenCompose` 的位置写成 `thenApply`：

```java
CompletableFuture<CompletableFuture<Order>> nested =
    loadUserAsync(id).thenApply(user -> loadOrderAsync(user.getId()));  // ❌
```

类型变成了 **future 套 future**。编译能过，但后续所有 `thenXxx` 操作的都是外层那个壳，业务逻辑全跑偏。

**判断口诀**：下一阶段的返回值已经是 `CompletableFuture` 了，就用 `thenCompose`；否则用 `thenApply`。

## 三、默认线程池：生产环境第一个坑

看这两行代码的区别：

```java
CompletableFuture.supplyAsync(() -> callRemoteApi());              // ①
CompletableFuture.supplyAsync(() -> callRemoteApi(), ioExecutor);  // ②
```

第 ① 行**没传 Executor**。官方 JavaDoc 的原话是：

> All async methods without an explicit Executor argument are performed using the `ForkJoinPool.commonPool()` (unless it does not support a parallelism level of at least two, in which case, a new Thread is created to run each task) 

也就是说，**整个 JVM 里所有没显式指定 Executor 的 `supplyAsync` / `runAsync` / `xxxAsync`，全都挤在同一个 commonPool 里**。这个池本来是给 CPU 密集的并行流设计的，线程数有限。

一旦你在里面跑阻塞型 IO——HTTP 调用、JDBC 查询、Redis 往返——池子里的线程会被一个个占住。占满之后：

- 其他 `CompletableFuture` 的异步阶段排不上队
- 同一 JVM 里的 `parallelStream()` 也一起饿死
- 表现就是“莫名其妙全线变慢”，且很难定位到根因

**生产环境的铁律**：**任何可能阻塞的异步任务，必须传自己的 Executor**。

```java
@Bean("ioExecutor")
public ExecutorService ioExecutor() {
    return new ThreadPoolExecutor(32, 64, 60L, TimeUnit.SECONDS,
                                  new LinkedBlockingQueue<>(1000));
}
```

CPU 密集的转换逻辑用 commonPool 没问题，IO 密集的一律隔离。JDK 21+ 之后，阻塞场景可以直接上 `Executors.newVirtualThreadPerTaskExecutor()`，虚拟线程不怕阻塞，这个坑自然消失。

> 💡 一个补充提醒：OpenJDK 有个已知文档 issue（JDK-8213114）指出，即便你**显式**把 `ForkJoinPool.commonPool()` 当 Executor 传进去，实现上也可能替换成“每任务一线程”的兜底行为 。所以别以为“显式传 commonPool”就等于“可控”，该自建池还是自建。

## 四、异常处理：三个算子，行为完全不同

`CompletableFuture` 的异常**不会抛到调用线程**，而是把当前阶段标记为“异常完成”，然后沿依赖链往后传。后续的 `thenApply` / `thenAccept` / `thenCompose` 会被**整体跳过**，直到碰上异常处理算子。

三个算子，能力边界不一样 ：

| 算子 | 何时触发 | 能否改变结果 |
|---|---|---|
| `exceptionally(fn)` | 仅异常完成时 | ✅ 可返回兜底值 |
| `handle((v, ex) -> ...)` | 正常 + 异常都触发 | ✅ 可替换结果 |
| `whenComplete((v, ex) -> ...)` | 正常 + 异常都触发 | ❌ **只观察，不改结果** |

`whenComplete` 的官方描述特别强调“preserving the outcome in its completion”——它就像 `finally`，适合打日志、埋点，但**吞不掉异常**，下游拿到的还是那个异常态的 future 。

想真正兜底，只能用 `exceptionally` 或 `handle`：

```java
loadUserAsync(id)
    .thenApply(this::enrich)
    .handle((user, ex) -> ex != null ? User.fallback(id) : user);  // ✅ 异常转正常
```

**两个高频坑**：

**坑一：异常被静默吞掉**。如果你既没挂异常处理算子，又没调 `get()`/`join()` 去观察结果，那个异常就永远没人看见——没有堆栈，没有日志。fire-and-forget 的 `runAsync` 尤其容易中招。**每条链末尾至少挂一个 `whenComplete` 打日志**。

**坑二：拿到的 Throwable 是包装过的**。下游收到的往往不是原始异常，而是 `CompletionException`，真实异常在 `getCause()` 里 。判断异常类型前记得先拆一层：

```java
.handle((v, ex) -> {
    Throwable real = (ex instanceof CompletionException) ? ex.getCause() : ex;
    if (real instanceof BizException) { /* ... */ }
})
```

`CompletionStage` 的 JavaDoc 明确写了：阶段内抛出未检查异常时，所有依赖阶段会以 `CompletionException` 异常完成，原异常作为 cause 。

## 五、组合多个 Future：allOf 和 anyOf 的反直觉之处

批量并发场景必用这两个静态方法，但它们的语义经常让人栽跟头。

**`allOf`** 的官方描述 ：

> Returns a new CompletableFuture that is completed when all of the given CompletableFutures complete. If any of the given CompletableFutures complete exceptionally, then the returned CompletableFuture also does so... **Otherwise, the results, if any, of the given CompletableFutures are not reflected in the returned CompletableFuture**, but may be obtained by inspecting them individually.

三层意思：

1. `allOf` 返回的是 `CompletableFuture<Void>`——**它只 signaling “都完成了”，不给你任何结果**
2. 任一子任务异常，屏障本身也异常完成，包成 `CompletionException`
3. 想拿结果，得**回到原来的 future 数组里逐个 join**

标准写法：

```java
List<CompletableFuture<Item>> futures = ids.stream()
    .map(id -> loadItemAsync(id, ioExecutor))
    .toList();

CompletableFuture.allOf(futures.toArray(CompletableFuture[]::new))
    .thenApply(v -> futures.stream().map(CompletableFuture::join).toList());
```

`allOf(...).join()` 返回后，再 `join()` 每个子 future **不会再阻塞**——因为它们确实都完成了，这一步只是取结果。这个惯用法值得背下来。

**`anyOf`** 的语义 ：任一完成即完成，**包括异常完成**。也就是说，如果最快的那个子任务失败了，`anyOf` 整体就失败，哪怕后面有个慢一点但会成功的。**“第一个成功” ≠ “第一个完成”**，想要前者得自己加逻辑。

补一个边界：空数组传进 `allOf` 会立刻返回一个值为 null 的已完成 future；传进 `anyOf` 则返回一个**永不完成**的 future 。批量任务列表可能为空的场景要提前判空。

## 六、收个尾

把 `CompletableFuture` 的关键认知压成五句：

1. **它是“阶段”不是“结果”**——完成会自动触发下游，这才是它相对 `Future` 的本质区别
2. **返回 CF 就用 `thenCompose`，返回普通值用 `thenApply`**——用错会得到嵌套 future
3. **默认线程池是 commonPool，IO 任务必须传自己的 Executor**——否则整个 JVM 的异步一起饿死
4. **`whenComplete` 只观察不改结果，想兜底得用 `handle`/`exceptionally`**——异常是 `CompletionException` 包装过的
5. **`allOf` 只 signaling 完成不给结果，`anyOf` 认“第一个完成”不认“第一个成功”**——批量场景的两个反直觉点

`CompletableFuture` 的 API 面很宽，但真正决定代码质量的就这几条边界。搞清它们，剩下的 40 多个方法不过是同一套命名规则的组合。

