# 11. Python 后端、并发、FastAPI 与 SQLite 工程（可直接背诵版）

> 适用对象：2027-01-23 投递字节/阿里/美团/腾讯【后端日常实习】  
> 关联项目：`paperpilot/`（Python 3 + `asyncio` + FastAPI + LangGraph `AsyncSqliteSaver` + SQLite WAL + 单写者 Vault Writer）  
> 口径提醒：遵循实事求是的工程边界，**避免任何绝对化承诺表述**；谈到项目时先说业务边界与设计取舍，再落到具体实现与残留窗口。

---

## 专题知识框架

```mermaid
flowchart TD
    Root["Python 后端、并发、FastAPI 与 SQLite 工程"]

    Root --> C1["并发模型与 asyncio 核心"]
    Root --> C2["Python 运行时与语言底层"]
    Root --> C3["FastAPI 工程与流式推送"]
    Root --> C4["SQLite 并发与崩溃一致落盘"]

    C1 --> C1a["Q1 GIL 机制与影响 / Q2 多线程多进程协程选型"]
    C1 --> C1b["Q3 EventLoop / Coroutine / Task / Future"]
    C1 --> C1c["Q4 阻塞 IO 危害与 to_thread / run_in_executor"]
    C1 --> C1d["Q5 并发原语 / Q6 gather vs TaskGroup 与取消传播"]

    C2 --> C2a["Q12 内存管理与三代 GC / Q13 list 与 dict 底层"]
    C2 --> C2b["Q15 生成器迭代器协程 / Q16 装饰器与 wraps"]
    C2 --> C2c["Q17 with 与 async with / Q18 is 与 == / 小整数池"]
    C2 --> C2d["Q19 深浅拷贝 / Q20 可变默认参数 / Q22 闭包 / Q24 dataclass"]

    C3 --> C3a["Q7 ASGI / Starlette / Pydantic / Depends"]
    C3 --> C3b["Q8 async def vs def 路由调度差异"]
    C3 --> C3c["Q9 SSE 流式推送与断线重连快照"]
    C3 --> C3d["Q21 lifespan 生命周期与后台 Task 防 GC"]

    C4 --> C4a["Q10 SQLite 锁模型 / BEGIN IMMEDIATE / busy_timeout"]
    C4 --> C4b["Q11 WAL 写前日志原理与单写者约束"]
    C4 --> C4c["Q14 原子文件写入与多文件崩溃恢复边界"]
    C4 --> C4d["Q23 单写者跨进程 Lease 与 Fencing Token"]
```

---

## 项目高频联动 Top 5

1. **公平协程调度器防父节点饥饿 + `Future` 解耦唤醒**：`paperpilot` 的递归多智能体在 `FairAgentScheduler` 中用 `asyncio.Lock` 保护轮转队列、用 `loop.create_future()` 解耦任务排队与结果回传，父协程在 `run_children()` 中先释放活跃槽位再 `gather` 等待子任务，最后重新排队拿槽位做合并，避免递归展开把并发槽位全占死；详见 [agent_scheduler.py:FairAgentScheduler.run_children()](../../paperpilot/src/research/agent_scheduler.py#L247-L308) 与 [_execute()](../../paperpilot/src/research/agent_scheduler.py#L226-L245)。
2. **`lifespan` + `@asynccontextmanager` + `CancelledError` 租约熔断**：Web 服务通过 `lifespan` 管控 `AsyncSqliteSaver`、启动恢复和后台 sweeper 退出顺序，保证先停后台任务再关 saver；执行中通过 `_workflow_lease` 启动心跳协程，租约失效时主动 `owner.cancel()` 并在 `except asyncio.CancelledError` 区分租约丢失与外部取消；详见 [web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L114) 与 [_workflow_lease()](../../paperpilot/web/server.py#L755-L788)。
3. **FastAPI SSE 断线重连“权威快照 + Outbox 回放 + 临时流”**：`task_events` 接口读取 `Last-Event-ID` 和 `cursor`，建连首包先从 LangGraph checkpoint 构造权威 `snapshot` 下发，再按序号回放 SQLite `runtime_outbox` 中的持久化终态事件，同时每 30 秒发 `: keep-alive` 保活；详见 [web/server.py:task_events()](../../paperpilot/web/server.py#L1829-L1898) 与 [S1_PERSISTENT_WORKFLOW_STATE.md](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L40-L49)。
4. **SQLite WAL + `BEGIN IMMEDIATE` + Generation Fencing 单写者队列**：`VaultWriteQueue` 在 `_connect()` 配置 `PRAGMA busy_timeout = 5000` 和 `PRAGMA foreign_keys = ON`，在 `_ensure_tables()` 启用 `PRAGMA journal_mode = WAL`，写事务显式 `BEGIN IMMEDIATE` 避免读写升级直接 `SQLITE_BUSY`，并用单调递增的 `lease_generation` 在 `run_fenced()` 内护航文件系统关键步；详见 [vault_write_queue.py:VaultWriteQueue._connect()](../../paperpilot/src/research/vault_write_queue.py#L189-L198)、[_ensure_tables()](../../paperpilot/src/research/vault_write_queue.py#L200-L288) 与 [run_fenced()](../../paperpilot/src/research/vault_write_queue.py#L951-L976)。
5. **同卷临时文件 + `fsync` + `os.replace` 原子写与 Anchor 崩溃收敛**：`VaultWriter` 单文件落盘通过同目录 `NamedTemporaryFile -> write -> flush -> os.fsync -> os.replace -> 父目录 fsync` 保障单文件不出现半截内容，多文件 bundle 以 Home/report 为最后发布的 anchor 线性化点，崩溃重启按 manifest 和 SHA-256 哈希回滚或前推，同时诚实界定 anchor 发布前外部搜索的短暂可见窗口；详见 [vault_writer.py:_write_durable()](../../paperpilot/src/research/vault_writer.py#L609-L628)、[VaultWriter.execute()](../../paperpilot/src/research/vault_writer.py#L2206-L2262) 与 [S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70)。

---

## 高频面试题（按面试频率排序）

### Q1. Python 的 GIL（全局解释器锁）是什么？对多线程和多核并发有什么影响？（★★★）

- **【直接背诵版】**：
  GIL 是 CPython 解释器层的一把全局互斥锁，它规定**同一时刻同一个进程内只能有一个线程执行 Python 字节码**，目的是保护 CPython 引用计数和内部对象内存管理的线程安全。它的影响要分场景看：
  1. **对 CPU 密集型任务**：多线程无法利用多核并行，反而因为线程频繁争抢 GIL 和上下文切换导致性能持平甚至变慢；必须靠多进程（`multiprocessing`）或把计算下沉到释放 GIL 的 C/Rust 扩展（如 NumPy、PyTorch）。
  2. **对 I/O 密集型任务**：线程在执行网络请求、磁盘读写、`time.sleep` 或 C 扩展耗时调用时会主动释放 GIL，其他线程可以立刻接管运行，所以多线程在 I/O 场景依然有效。
  3. **需要避开的误区**：GIL 保护的是解释器数据结构，**不保证业务代码线程安全**。像 `x += 1` 编译成多条字节码，切换发生在字节码之间依然会丢更新，共享状态仍需加锁。

- **【面试官追问与深挖】**：
  1. **追问**：CPython 什么时候会触发线程释放和切换 GIL？
     **回答**：Python 3.2 之后改成基于时间片（默认 `5ms`，可用 `sys.getswitchinterval()` 查看/修改）加主动让出机制：遇到阻塞 I/O 或 C 扩展主动释放 GIL 会立即切换；纯计算线程运行满 5ms 后，等待线程会置位 `gil_drop_request`，当前线程在下一条字节码检查点释放 GIL。
  2. **追问**：为什么 `x += 1` 有 GIL 还是线程不安全，而 `list.append()` 通常不会把列表搞崩？
     **回答**：`x += 1` 在字节码层面分为 `LOAD_GLOBAL`、`LOAD_CONST`、`BINARY_OP`、`STORE_GLOBAL` 多步，GIL 可能在中间切换导致竞态；而单个 C 函数实现的内置操作（如 `list.append`）在单条字节码内完成，不易破坏内部结构，但复合逻辑（如先检查长度再写入）依然不是原子的。
  3. **追问**：Python 3.13 的 Free-Threaded（无 GIL / PEP 703）是怎么做的？有什么代价？
     **回答**：通过引入偏置引用计数（biased reference counting）、对象细粒度锁、延迟回收和不可变对象永生化来去掉全局锁；但单线程执行有额外同步开销，且第三方 C 扩展需显式声明兼容，目前生产仍以标准带 GIL 版本为主。

- **【如何引到项目上】**：
  我在 `paperpilot` 里主要是 LLM API 和检索等网络 I/O 密集型链路，选了 `asyncio` 协程而不是盲目开多线程；同步 SQLite 写入和文件哈希这类会短暂占用 CPU/阻塞磁盘的动作，通过 `asyncio.to_thread` 交给线程池，并在 [vault_write_queue.py:VaultWriteQueue.__init__()](../../paperpilot/src/research/vault_write_queue.py#L164-L188) 中额外用 `threading.RLock` 保护进程内并发状态，不依赖 GIL 兜底。

---

### Q2. 多线程、多进程和 `asyncio` 协程分别怎么选型？为什么 Python 后端常用多进程 + `asyncio`？（★★★）

- **【直接背诵版】**：
  三者本质是按**任务类型（CPU 密集 vs I/O 密集）和并发规模**来选型：
  1. **多进程（`multiprocessing` / 多 Worker）**：每个进程有独立内存空间和独立 GIL，能真正吃满多核 CPU，适合 CPU 密集型计算（如图像处理、模型推理）或隔离故障；缺点是进程创建和 IPC 序列化通信开销大、内存占用高。
  2. **多线程（`threading`）**：共享进程内存、通信方便，但受 GIL 限制无法多核并行计算，且每个 OS 线程默认占用数 MB 栈空间、高并发下上下文切换开销明显，适合兼容同步阻塞库（如 `sqlite3`、旧版 SDK）的中小并发 I/O。
  3. **`asyncio` 协程**：单线程用户态协作式调度，切换不进内核态，单协程内存仅几 KB，轻松支撑成千上万并发网络 I/O（HTTP、SSE、WebSocket）；缺点是生态需全链路异步，且单个阻塞调用会卡住整条事件循环。
  所以 Python 后端线上经典架构是 **多进程（如 Uvicorn/Gunicorn 按核数拉多 Worker）+ 单进程内 `asyncio` 协程**，既吃满多核又撑住高并发连接。

- **【面试官追问与深挖】**：
  1. **追问**：多进程模式下，进程间共享数据有什么坑？为什么不能直接把内存字典当任务状态机？
     **回答**：各 Worker 内存隔离，写入内存 `dict` 只在当前进程可见，负载均衡切到另一个 Worker 就会 404 或状态错乱。跨 Worker 必须把权威状态外置到 Redis、PostgreSQL 或共享 SQLite + 租约表，本进程内存只能做可丢弃的本地缓存。
  2. **追问**：`multiprocessing` 在 Linux 默认的 `fork` 模式和 `spawn` 模式有什么区别？和多线程混用为什么危险？
     **回答**：`fork` 通过写时复制（COW）克隆父进程内存，启动快但如果父进程已创建线程或持有锁，子进程只继承调用 `fork` 的那一条线程，其它线程持有的锁永远没人释放极易死锁；`spawn` 启动全新解释器进程，安全但启动慢且传参需 `pickle` 序列化。
  3. **追问**：如果任务既有高并发网络请求，又偶尔要跑重 CPU 解析（如解析大 PDF），怎么组合？
     **回答**：事件循环负责网络并发，零星同步 I/O 用 `asyncio.to_thread` 扔进线程池，重 CPU 计算用 `loop.run_in_executor(ProcessPoolExecutor, ...)` 卸载到进程池，防止既卡事件循环又被 GIL 拖慢。

- **【如何引到项目上】**：
  `paperpilot` 的 Web 层就按这个原则分层：长连接 SSE 与并发 LLM 调用跑在 `asyncio` 事件循环，后台持久化文件写心跳在同步 I/O 期间用独立守护线程 [vault_write_service.py:_WriterHeartbeat](../../paperpilot/src/research/vault_write_service.py#L53-L115) 续租，跨 Worker 的工作流定位和恢复全部落到共享 SQLite 的 `RuntimeRegistry` 与 `AsyncSqliteSaver`，内存 `_TASKS` 只是可按需重建的本地适配器，见 [web/server.py:_get_task()](../../paperpilot/web/server.py#L380-L403)。

---

### Q3. `asyncio` 事件循环的底层运行机制是什么？Coroutine、Task、Future 三者有什么区别与联系？（★★★）

- **【直接背诵版】**：
  `asyncio` 的核心是**单线程事件循环（Event Loop）+ 操作系统 I/O 多路复用（Linux `epoll` / macOS `kqueue`）+ 协作式状态机**。事件循环每轮先执行就绪回调队列（`ready`），再通过 `selector.select()` 等待就绪的 socket/定时器事件，把对应回调重新放回就绪队列，循环往复。
  三者的关系可以一句话理清：
  1. **Coroutine（协程对象）**：调用 `async def` 函数返回的对象，它本身只是一段可暂停/恢复的状态机，**不会自动执行**，必须被 `await` 或包装成 `Task` 才会调度。
  2. **Future（未来结果容器）**：底层低级 `Awaitable` 对象，代表一个尚未完成的异步结果（类似 Java 的 `CompletableFuture`），提供 `set_result()`、`set_exception()`、`add_done_callback()`；当协程 `await future` 时，会把自己注册为回调并挂起。
  3. **Task（任务）**：**`Task` 是 `Future` 的子类**，它把一个 `Coroutine` 包装进事件循环里自动驱动——事件循环不断调用 `Task._step()` 推进协程到下一个 `await`，遇到未完成的 `Future` 就挂载回调让出控制权，等 `Future` 完成时再把 `_step()` 重新排进就绪队列。

- **【面试官追问与深挖】**：
  1. **追问**：调用 `asyncio.create_task(coro())` 后，协程是立刻执行还是稍后执行？
     **回答**：不是立刻同步执行，而是把 `task._step` 排进事件循环的就绪队列，等到当前协程遇到 `await` 让出控制权、事件循环转到下一轮时才开始跑。如果只想把当前控制权立刻让给同轮就绪任务，可以 `await asyncio.sleep(0)`。
  2. **追问**：如果只调用 `asyncio.create_task(bg())` 却不保存返回的 `Task` 对象引用，会发生什么？
     **回答**：事件循环只持有 `Task` 的弱引用（WeakSet），如果用户代码没保存强引用，任务挂起等待 I/O 期间随时可能被垃圾回收器中途销毁，导致任务静默消失。标准做法是放进全局 `set`/`dict` 并注册 `task.add_done_callback(tasks.discard)`。
  3. **追问**：业务代码中什么时候需要直接用 `loop.create_future()` 而不是直接 `create_task()`？
     **回答**：当你需要在“外部调度器/回调/队列消费端”和“等待结果的协程”之间解耦时。比如请求先入队排队，先返回一个 `Future` 给调用方 `await`，真正轮到它执行完毕后再由调度器 `future.set_result(res)` 唤醒调用方。

- **【如何引到项目上】**：
  我在 `paperpilot` 的公平调度器里就是典型把 `Future` 和 `Task` 分开的用法：子任务先封装成带 `loop.create_future()` 的 `_Ticket` 入队，调用方只 `await` 这些 `Future`；真正拿到并发槽位后才 `create_task(self._execute(ticket))` 并把 `Task` 放进 `self._tasks` 集合搭配 `add_done_callback(self._tasks.discard)` 防止被 GC 误杀，见 [agent_scheduler.py:_pump_locked()](../../paperpilot/src/research/agent_scheduler.py#L221-L224) 与 [run_children()](../../paperpilot/src/research/agent_scheduler.py#L276-L293)。

---

### Q4. 在 `async def` 协程中误用同步阻塞 I/O（如 `requests`、`time.sleep`、同步 SQLite）会有什么后果？如何用 `run_in_executor` / `asyncio.to_thread` 解决？（★★★）

- **【直接背诵版】**：
  在 `async def` 协程里直接调用同步阻塞 I/O，**会直接冻住整个事件循环线程**。因为 `asyncio` 是单线程协作式调度，只有执行到 `await` 且底层非阻塞挂起时才会让出 CPU；同步 `time.sleep`、`requests.get`、大文件同步读写或慢 SQL 会占着事件循环线程不放，导致同一进程内所有其他 HTTP 请求排队超时、SSE 心跳断发、后台续租心跳停摆甚至触发分布式租约误过期。
  解决办法按优先级分两类：
  1. **优先替换为原生异步驱动**：网络请求换 `httpx.AsyncClient`/`aiohttp`，SQLite 换 `aiosqlite`（如 LangGraph 的 `AsyncSqliteSaver`），等待换 `asyncio.sleep`。
  2. **无法替换的同步代码卸载到线程池/进程池**：Python 3.9+ 直接用 `await asyncio.to_thread(sync_fn, *args)`（底层就是 `loop.run_in_executor(None, ...)`），把阻塞调用丢给默认 `ThreadPoolExecutor` 执行，事件循环立刻切去处理其他协程，同时 `to_thread` 还会自动拷贝当前的 `contextvars.Context`。

- **【面试官追问与深挖】**：
  1. **追问**：`asyncio.to_thread` 和 `loop.run_in_executor` 有什么区别？
     **回答**：`asyncio.to_thread` 是 Python 3.9 提供的更高层封装：一它固定使用默认线程池且自动 `contextvars.copy_context().run(...)` 透传上下文（如链路追踪 ID），二它支持直接传关键字参数 `**kwargs`；而 `loop.run_in_executor` 支持自定义 `ThreadPoolExecutor` 或 `ProcessPoolExecutor`，适合需要独立线程池隔离或 CPU 密集型计算卸载的场景。
  2. **追问**：如果 `await asyncio.wait_for(asyncio.to_thread(sync_fn), timeout=5)` 超时了，线程池里的同步函数会立刻停掉吗？
     **回答**：**不会！** Python 无法从外部强杀一个 OS 线程。`wait_for` 超时只是取消了外层等待的协程，线程里的 `sync_fn` 依然会继续跑到结束，持续占用线程池槽位；高并发下如果大量超时会把默认线程池打满。所以同步函数内部要设自己的 I/O 超时或配合 `threading.Event` 检查退出信号。
  3. **追问**：怎么在开发/压测时尽早发现事件循环被同步阻塞了？
     **回答**：开启 `asyncio` 调试模式（`PYTHONASYNCIODEBUG=1` 或 `loop.set_debug(True)`），默认回调耗时超过 `100ms` 就会打印警告日志；线上还可以通过定时测量事件循环调度延迟（Event Loop Lag）的监控指标及时告警。

- **【如何引到项目上】**：
  在 `paperpilot` 里，写 Markdown Vault、启动恢复和沙箱执行都是同步阻塞操作：Web 路由中调用同步写入和列表扫描时用 `await asyncio.to_thread(...)` 卸载，见 [web/server.py:create_memory()](../../paperpilot/web/server.py#L2024-L2026)、[save_memory_wiki()](../../paperpilot/web/server.py#L2453-L2455) 与 [runtime.py:open_research_runtime()](../../paperpilot/src/research/runtime.py#L1654)；沙箱则用 `loop.run_in_executor(None, _run)` 配合 `asyncio.wait_for` 做超时隔离，见 [code_sandbox.py:_safe_execute()](../../paperpilot/src/tools/code_sandbox.py#L174-L186)。同时我也复盘过，像 [web/server.py:list_sessions()](../../paperpilot/web/server.py#L2001-L2003) 这类轻量 SQLite 读接口目前直接调了同步 `ChatStore`，单机低并发够用，后续放大并发时应改成 `def` 路由或异步化。

---

### Q5. `asyncio` 常用并发原语（`Lock`、`Semaphore`、`Condition`、`Event`、`Queue`）怎么用？和 `threading` 锁有什么本质区别？（★★★）

- **【直接背诵版】**：
  `asyncio` 提供了五种核心协程同步原语，全部通过 `await` 挂起协程而非阻塞 OS 线程：
  1. **`asyncio.Lock`**：互斥锁，保护**跨 `await` 临界区**的共享状态（如果临界区内完全没有 `await`，单线程下天然不会切换，通常不需要加锁）。
  2. **`asyncio.Semaphore` / `BoundedSemaphore`**：计数信号量，限制同时进入的协程数，常用于控制上游 API 或重任务并发度。
  3. **`asyncio.Event`**：一对多状态广播信号（`set()`/`clear()`/`wait()`），适合优雅停机通知。
  4. **`asyncio.Condition`**：条件变量（组合锁 + 等待唤醒），适合“状态变化后唤醒多个等待者”的发布-订阅场景。
  5. **`asyncio.Queue`**：协程安全的生产者-消费者队列，配合 `maxsize` 做背压限流。
  它和 `threading.Lock` 的**本质区别**在于：`threading.Lock` 抢不到锁会阻塞整个 OS 线程，若在协程里误用会冻住事件循环甚至自死锁；而 `asyncio` 原语只挂起当前协程并交回事件循环，且**不是线程安全的，不能跨线程、跨事件循环共享**。

- **【面试官追问与深挖】**：
  1. **追问**：`asyncio.Lock` 是可重入的吗？同一协程连续两次 `async with lock` 会怎样？
     **回答**：不是可重入锁（不像 `threading.RLock`）。同一个协程在持有 `asyncio.Lock` 时再次 `await lock.acquire()` 会把自己挂起等待自己释放，直接永久卡死。所以要把内部辅助方法拆成 `_xxx_locked()`（假定调用方已持锁），避免重入。
  2. **追问**：为什么单线程的 `asyncio` 还需要 `asyncio.Lock`？没有 `await` 的操作还需要锁吗？
     **回答**：如果一段代码中间没有 `await`，它在一个事件循环 tick 内连续执行完，不会被其他协程插队，一般不需要 `asyncio.Lock`；但只要“先读状态 -> `await` 异步操作 -> 再写状态”跨越了 `await` 点，另一个协程就会在 `await` 期间切入改写共享状态，这时必须用 `asyncio.Lock` 串行化。
  3. **追问**：`asyncio.Queue` 和 `queue.Queue` 能混用吗？跨线程怎么把消息送进事件循环？
     **回答**：不能直接混用。如果后台工作线程要向 `asyncio` 事件循环发消息，必须调用 `loop.call_soon_threadsafe(async_queue.put_nowait, item)` 或 `asyncio.run_coroutine_threadsafe(async_queue.put(item), loop)`。

- **【如何引到项目上】**：
  这几个原语在 `paperpilot` 里各司其职：全局重研究任务用 `_RUN_SEMAPHORE = asyncio.Semaphore(1)` 限制单机重任务并发（[web/server.py](../../paperpilot/web/server.py#L201) 与 [#L1219](../../paperpilot/web/server.py#L1219)）；后台清理任务用 `asyncio.Event` 做可中断停机信号（[web/server.py:_workflow_sweeper()](../../paperpilot/web/server.py#L1463-L1473)）；事件广播用 `asyncio.Condition` 实现等待超时唤醒（[web/server.py:ResearchTask](../../paperpilot/web/server.py#L169-L196)）；调度器用 `asyncio.Lock` 保护队列并刻意拆出无锁内部函数 `_pump_locked()` 防止不可重入死锁（[agent_scheduler.py:_pump_locked()](../../paperpilot/src/research/agent_scheduler.py#L171-L225)）。

---

### Q6. `asyncio.gather`、`asyncio.wait` 与 Python 3.11 `TaskGroup` 有什么区别？如何正确处理超时与 `CancelledError` 取消传播？（★★★）

- **【直接背诵版】**：
  三者都用于并发编排多个协程，核心差异在**结果顺序、异常处理与结构化取消**上：
  1. **`asyncio.gather(*aws, return_exceptions=False)`**：按传入顺序返回结果列表。默认任一任务抛异常会立即向上抛出，但**不会自动取消其他仍在运行的兄弟任务**（容易泄漏后台任务）；设 `return_exceptions=True` 则把异常当结果收集，适合批量允许部分失败的场景。
  2. **`asyncio.wait(tasks, return_when=...)`**：接收 `Task` 集合，返回 `(done, pending)` 两个集合，支持 `FIRST_COMPLETED`、`FIRST_EXCEPTION`、`ALL_COMPLETED`，灵活度最高但需手动遍历取消 `pending`。
  3. **`asyncio.TaskGroup`（Python 3.11+，结构化并发）**：通过 `async with asyncio.TaskGroup() as tg:` 管理子任务生命周期，退出上下文前必定等待全部子任务结束；**一旦任一子任务异常，会自动取消其余兄弟任务**，并把多个异常聚合为 `ExceptionGroup` 抛出。
  至于取消机制：**`CancelledError` 在 Python 3.8+ 继承自 `BaseException` 而非 `Exception`**，所以普通 `except Exception` 不会误吞它；若显式捕获做清理，清理完后必须重新 `raise`（除非明确有终止取消边界），否则上层超时或停机逻辑会失灵。

- **【面试官追问与深挖】**：
  1. **追问**：`asyncio.wait_for(coro, timeout)` 和 Python 3.11 的 `asyncio.timeout(delay)` 有什么区别？
     **回答**：`wait_for` 针对单个 awaitable，超时后会向内部任务发 `cancel()` 并等它取消完成再抛 `TimeoutError`（Python 3.11+ `asyncio.TimeoutError` 已是内置 `TimeoutError` 别名）；`async with asyncio.timeout(5):` 是一段代码块级的结构化超时上下文，可覆盖多次连续 `await`，还能用 `cm.reschedule()` 动态顺延截止时间。
  2. **追问**：为什么说在 `try ... except asyncio.CancelledError:` 里做完清理必须 `raise`？有没有例外？
     **回答**：事件循环依赖 `CancelledError` 一路冒泡到 `Task` 顶层来把任务状态标记为 `cancelled`。如果吞掉它，父级 `TaskGroup` 或 `wait_for` 会以为任务正常返回，导致取消链路断裂。极少数例外是在明确的取消边界，把由自身心跳主动触发的取消转换成业务异常（如“租约丢失异常”）再抛出。
  3. **追问**：怎么防止某个关键提交步骤被外部 `cancel()` 一半打断？
     **回答**：可用 `asyncio.shield(coro)` 保护内层任务不直接收到外层取消信号，但要注意 `shield` 只让外层立刻抛 `CancelledError`，内层任务仍在后台继续跑，必须保留它的引用或确保收尾幂等。

- **【如何引到项目上】**：
  `paperpilot` 里这两块设计非常典型：一是调度器子批执行允许个别子 Agent 失败而不拖垮整批，所以用 `asyncio.gather(..., return_exceptions=True)`，同时 `_execute()` 捕获 `CancelledError` 时先取消对应 `Future` 再原样 `raise`，见 [agent_scheduler.py:_execute()](../../paperpilot/src/research/agent_scheduler.py#L233-L236) 与 [run_children()](../../paperpilot/src/research/agent_scheduler.py#L290-L293)；二是租约上下文 `_workflow_lease` 在心跳失联时主动 `owner.cancel()`，在 `except asyncio.CancelledError` 里判断 `lost.is_set()` 才转为 `WorkflowLeaseLostError`，否则原样 `raise` 保持外部取消传播，见 [web/server.py:_workflow_lease()](../../paperpilot/web/server.py#L775-L787)。

---

### Q7. FastAPI 的核心架构与运行原理是什么（ASGI / Starlette / Uvicorn / Pydantic / `Depends` 依赖注入）？（★★★）

- **【直接背诵版】**：
  FastAPI 本身不是从零造轮子，而是站在 **Uvicorn（ASGI 服务器）+ Starlette（异步 Web 框架）+ Pydantic（数据校验与序列化）** 三大基石之上的高层框架：
  1. **ASGI 协议与 Uvicorn**：相比传统同步阻塞的 WSGI（一次请求独占一个线程），ASGI 基于 `async def app(scope, receive, send)` 异步三元组接口，原生支持 HTTP/1.1、HTTP/2、WebSocket 和 SSE 长连接，Uvicorn 底层基于 `uvloop`（libuv）+ `httptools` 驱动事件循环。
  2. **Starlette 承担 Web 底座**：路由匹配、请求/响应封装、中间件栈、异常处理、WebSocket、SSE `StreamingResponse` 和 `lifespan` 生命周期全部由 Starlette 提供。
  3. **Pydantic + 类型注解驱动校验与文档**：FastAPI 在应用启动注册路由时，通过 `inspect.signature` 解析端点函数的类型注解，自动生成 Pydantic 校验模型与 OpenAPI Schema；请求进入时自动完成参数解析、类型校验（失败直接回 422）和响应序列化。
  4. **`Depends` 依赖注入树**：按声明解析依赖 DAG，单次请求内对相同依赖默认开启结果缓存（`use_cache=True`），支持 `yield` 依赖在响应返回后自动执行资源回收（类似上下文管理器）。

- **【面试官追问与深挖】**：
  1. **追问**：Pydantic v2 比 v1 快很多的原因是什么？工程上怎么防止前端多传未定义字段？
     **回答**：Pydantic v2 把核心校验和序列化引擎（`pydantic-core`）用 Rust 重写，性能提升通常在 5~50 倍。工程上可以在模型中配置 `model_config = ConfigDict(extra="forbid")`，拒绝请求体里的未知字段，避免静默忽略拼错的参数。
  2. **追问**：`Depends` 里用 `yield` 释放数据库连接时，清理代码是在响应发送前还是发送后执行？如果用 `StreamingResponse` 呢？
     **回答**：FastAPI 0.106+ 调整了行为：对于普通响应，`yield` 之后的清理在路由函数返回后、响应序列化完成前或退出上下文时执行；而对于 `StreamingResponse` 这类流式响应，生成器主体是在路由返回之后才逐步迭代的，因此**绝不能在路由级 `yield` 依赖里持有并在路由结束时关闭流内部还要用的连接**，流内资源应在生成器自身的 `try/finally` 中管理。
  3. **追问**：FastAPI 的中间件（`BaseHTTPMiddleware`）有什么性能或流式推送上的坑？
     **回答**：`BaseHTTPMiddleware` 会把请求体和响应体包在额外的内存流/Task 中转发，不仅增加延迟，还会影响 `StreamingResponse` 断开检测和异常栈可读性；高吞吐或重流式场景建议直接写纯 ASGI 中间件（实现 `__call__(self, scope, receive, send)`）。

- **【如何引到项目上】**：
  在 `paperpilot` 中，Web 层请求契约全部用 Pydantic v2 模型定义，关键写接口显式开启 `ConfigDict(extra="forbid")` 防止脏字段穿透，例如 [web/server.py:ConversationRouteRequest](../../paperpilot/web/server.py#L235-L241) 与 [WikiSaveRequest](../../paperpilot/web/server.py#L310-L326)；同时针对流式响应和状态恢复，依赖 `lifespan` 统一持有持久化 runtime 与 registry，见 [web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L116)。

---

### Q8. FastAPI 中 `async def` 和普通 `def` 路由的执行机制有什么区别？什么时候该用哪个？（★★★）

- **【直接背诵版】**：
  这是 FastAPI 面试最容易踩坑的高频题，核心区别在于**请求到底运行在事件循环主线程，还是运行在 AnyIO 外部工作线程池**：
  1. **`async def` 路由**：FastAPI 直接在主事件循环线程上 `await` 它。优点是零线程切换开销、高并发极省资源；但要求函数体内**不能有耗时的同步阻塞调用**，否则会直接卡死同一 Worker 下的所有并发请求。
  2. **普通 `def` 路由**：FastAPI（底层 Starlette）会自动通过 `anyio.to_thread.run_sync()` 把它丢进默认容量为 **40 个线程**的线程池中并发执行，不阻塞事件循环。优点是能安全兼容同步驱动（如同步 SQLAlchemy、`sqlite3`、`requests`）；缺点是超过 40 并发会排队，且存在线程切换和 GIL 竞争开销。
  3. **选型口诀**：全链路用异步驱动（`httpx`、`asyncpg`、`aiosqlite`）或需要 `await` 其他协程 -> 用 `async def`；调用同步阻塞库且不想手动 `to_thread` -> 用普通 `def`；如果混合场景（主体异步 + 少量同步重操作）-> 用 `async def`，但把同步阻塞点显式包在 `await asyncio.to_thread(...)` 里。

- **【面试官追问与深挖】**：
  1. **追问**：如果把一个调用 `time.sleep(5)` 的接口写成 `async def`，并发来 10 个请求总耗时多久？改成 `def` 又耗时多久？
     **回答**：写成 `async def` 时，事件循环被串行卡死，10 个请求排队依次执行，总耗时约 `50 秒`；改成 `def` 后，FastAPI 把 10 个请求并行分给 40 线程的线程池，`time.sleep` 会释放 GIL，总耗时约 `5 秒`。
  2. **追问**：默认 40 个工作线程不够用怎么办？能在运行时调整吗？
     **回答**：可以通过 AnyIO 的 `anyio.to_thread.current_default_thread_limiter().total_tokens = N` 在 `lifespan` 启动时调大上限；但线程开得过大反而加剧内存占用和 GIL 切换，根本解法还是把高频 I/O 迁移到原生异步或横向扩展 Uvicorn Worker 进程数。
  3. **追问**：`Depends` 依赖函数也分 `async def` 和 `def` 吗？
     **回答**：是的，规则完全一致！在 `async def` 路由中注入一个同步 `def` 依赖，FastAPI 同样会自动把该 `def` 依赖放进线程池执行，避免阻塞事件循环。

- **【如何引到项目上】**：
  `paperpilot` 的后端路由主体都是 `async def`（因为要 `await` LangGraph 异步图与 `AsyncSqliteSaver`），遇到同步落盘的 Vault 写操作（如创建 Memory、保存 Wiki、遍历 Wiki 文件）时，显式使用 `await asyncio.to_thread(...)` 避免卡主事件循环，详见 [web/server.py:create_memory()](../../paperpilot/web/server.py#L2017-L2030)、[list_memory_wiki_pages()](../../paperpilot/web/server.py#L2396-L2402) 和 [save_memory_wiki()](../../paperpilot/web/server.py#L2427-L2459)。

---

### Q9. FastAPI 如何实现 SSE（Server-Sent Events）流式推送？客户端断线重连后怎么保证不丢不重且拿到最新状态？（★★★）

- **【直接背诵版】**：
  SSE 是基于普通 HTTP 长连接的**服务端单向文本推送协议**（`Content-Type: text/event-stream`），相比 WebSocket 更轻量、天然穿透代理且浏览器原生 `EventSource` 支持自动重连和断点续传。
  1. **FastAPI 实现方式**：路由返回 `StreamingResponse(async_gen(), media_type="text/event-stream")`，异步生成器按协议格式 `id: <seq>\nevent: <type>\ndata: <json>\n\n` 逐条 `yield`；每隔 15~30 秒发送一条注释行 `: keep-alive\n\n` 防止 Nginx/网关空闲断连，同时建议设置 `Cache-Control: no-cache` 和 `X-Accel-Buffering: no` 禁用反向代理缓冲。
  2. **断线重连不丢不重（状态快照 + 持久化增量）**：仅靠进程内内存列表推事件，一旦服务重启或切 Worker 就会丢状态。工程标准做法是**权威状态快照 + 持久化有序 Outbox**：客户端重连时自动带 `Last-Event-ID`（或 query 参数 `cursor`），服务端先读取持久化状态发一帧 `snapshot` 对齐最新阶段，再查询 `sequence > cursor` 的持久化事件补发增量，前端按单调递增 `sequence` 去重。
  3. **终态收口与连接释放**：检测到完成/失败/取消/过期等终态后主动 `return` 结束生成器释放连接；外层可检测 `await request.is_disconnected()` 或捕获 `CancelledError` 清理订阅。

- **【面试官追问与深挖】**：
  1. **追问**：SSE 和 WebSocket 怎么选型？为什么 AI 对话/Agent 任务进度推送大多选 SSE？
     **回答**：WebSocket 是全双工二进制/文本帧协议，适合聊天室、弹幕、协同编辑等高频双向实时交互；而 LLM 流式输出和后台任务进度是典型的“客户端发一次请求、服务端持续单向推送”，SSE 复用标准 HTTP 鉴权、负载均衡和重连机制，开发和运维成本低得多。
  2. **追问**：为什么给 Nginx 反代部署 SSE 时经常出现“卡半天然后一次性吐出来”？
     **回答**：因为 Nginx 默认开启 `proxy_buffering on`，会攒满缓冲区才发给浏览器。需要响应头加 `X-Accel-Buffering: no` 或在 Nginx location 关闭 `proxy_buffering` 与 `gzip`，并调大 `proxy_read_timeout`。
  3. **追问**：如果任务在客户端断线期间已经跑完了，重连上来还能收到结果吗？
     **回答**：只要状态和终态事件持久化在存储层（而不是只存在内存队列），重连时就能从 checkpoint 读到终态并从 outbox 补发 `completed`/`failed` 事件，再由客户端拉取完整结果接口。

- **【如何引到项目上】**：
  这正是 `paperpilot` 的核心工程实践之一：在 [web/server.py:task_events()](../../paperpilot/web/server.py#L1829-L1898) 中，服务端同时兼容 `Last-Event-ID` 请求头和 `cursor` 参数，建连后先从 LangGraph `AsyncSqliteSaver` checkpoint 推一帧 `snapshot` 事件，再按 `sequence` 增量回放 SQLite `runtime_outbox` 的持久事件（带 `id: {current}`），同时补发进程内实时进度并每 30 秒发 `: keep-alive\n\n`；设计依据见 [S1_PERSISTENT_WORKFLOW_STATE.md](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L40-L49)。

---

### Q10. SQLite 的并发模型和锁机制是什么？为什么容易报 `database is locked`？`BEGIN IMMEDIATE` 和 `busy_timeout` 如何配合？（★★★）

- **【直接背诵版】**：
  SQLite 是嵌入式单文件数据库，**写锁粒度是库级（整个数据库文件同一时刻只能有一个写事务）**，没有 MySQL InnoDB 那种行级锁。
  1. **为什么容易报 `database is locked`（`SQLITE_BUSY`）**：一是在默认 Rollback Journal 模式下读写互斥；二是更隐蔽的**锁升级死锁**——SQLite 默认是 `BEGIN DEFERRED`（延迟事务），两个连接 A 和 B 先各自 `SELECT` 拿到共享读锁，随后 A 和 B 都要 `UPDATE` 尝试升级为写锁，双方互相等待对方释放读锁形成死锁。SQLite 检测到这种读写升级冲突时**不会等 `busy_timeout`，而是立刻抛 `SQLITE_BUSY`**！
  2. **`BEGIN IMMEDIATE` 的作用**：写事务开头显式执行 `BEGIN IMMEDIATE`，在事务第一行就直接申请预留写锁（`RESERVED`），避免了“先持读锁再升级写锁”的死锁路径；如果此时别人正在写，SQLite 会老实触发 `busy_timeout` 等待重试。
  3. **`PRAGMA busy_timeout` 的配合**：在**每个连接建立后**设置 `PRAGMA busy_timeout = 5000`（毫秒），遇到库锁竞争时自动退避等待，而不是立即报错；再配合缩短写事务持有时间（绝不在写事务内调外部网络请求），能大幅降低并发写冲突失败率。

- **【面试官追问与深挖】**：
  1. **追问**：Python `sqlite3` 模块的默认事务管理有什么坑？为什么很多工程会配 `isolation_level=None`？
     **回答**：Python `sqlite3` 默认（legacy 事务模式）只会在 DML 语句（`INSERT`/`UPDATE`/`DELETE`）前隐式发 `BEGIN`（默认 `DEFERRED`），容易踩锁升级坑且对 DDL 行为不直观。设置 `isolation_level=None` 进入 autocommit 模式后，业务代码可以显式写 `BEGIN IMMEDIATE`、`COMMIT`、`ROLLBACK`，精准控制写锁时机。
  2. **追问**：`sqlite3.connect(..., timeout=5.0)` 和 `PRAGMA busy_timeout = 5000` 有什么区别？
     **回答**：两者底层都配置 SQLite 的 busy handler 等待时长，但 `timeout` 是连接建立时传给驱动的秒数，显式再执行一次 `PRAGMA busy_timeout` 可确保底层参数生效且与异步驱动/多组件统一；注意它只是**单次语句拿锁的等待上限**，若写事务持有时间超过超时值仍会抛 `OperationalError: database is locked`。
  3. **追问**：`check_same_thread=False` 是干嘛的？开了之后是不是就线程安全了？
     **回答**：它只是关闭 Python `sqlite3` 包装层“禁止跨线程复用同一连接对象”的检查，**并不是线程安全的保障**！多线程共享同一连接依然会搞乱游标和事务状态；正确做法要么每操作建短连接/线程局部连接，要么在外层配进程内锁（如 `threading.RLock`）加短事务。

- **【如何引到项目上】**：
  在 `paperpilot` 里，SQLite 承担了任务队列、预算账本和注册表控制面：比如 [vault_write_queue.py:VaultWriteQueue._connect()](../../paperpilot/src/research/vault_write_queue.py#L189-L198) 统一配置 `busy_timeout = 5000` 和 `foreign_keys = ON`，入队和抢租约全部用 `BEGIN IMMEDIATE`（如 [enqueue()](../../paperpilot/src/research/vault_write_queue.py#L663-L666)）；而黑板预算分配因为要防并发子 Agent 超发，在 [research_blackboard.py:_connect()](../../paperpilot/src/research/research_blackboard.py#L82-L91) 使用 `isolation_level=None` + `busy_timeout = 30000`，在 [grant_budget_lease()](../../paperpilot/src/research/research_blackboard.py#L353-L355) 中显式 `BEGIN IMMEDIATE` 串行扣减预算池。

---

### Q11. SQLite 的 WAL（Write-Ahead Logging）模式原理是什么？它能解决多写并发吗？有什么工程注意事项？（★★★）

- **【直接背诵版】**：
  WAL 是 SQLite 推荐的并发日志模式，核心原理是**写操作不再直接覆盖主数据库文件（`.db`），而是把修改后的整页顺序追加写到独立的 `-wal` 文件中**，同时用共享内存索引文件（`-shm`）记录最新页映射。
  1. **核心收益（读写并发 + 写入更快）**：读事务开始时记下当前 WAL 末尾位置（end mark），之后读取数据页时先查 `-shm` 索引，若该页在 end mark 之前有新版本就读 `-wal`，否则读主 `.db`——这就实现了**快照隔离（Snapshot Isolation），读不阻塞写、写不阻塞读**；且写 `-wal` 是顺序追加 I/O，比传统 Rollback Journal 少一次随机写和 `fsync`。
  2. **它能解决多写并发吗？不能！** WAL 依然严格遵守**单写者约束（Single Writer）**，同一时刻全库仍只允许一个写事务，多个并发写必须串行排队（配合 `BEGIN IMMEDIATE` 和 `busy_timeout`）。
  3. **工程注意事项**：需要 Checkpoint 定期把 `-wal` 合并回主 `.db`（默认满 **1000 页**自动触发被动 checkpoint）；如果存在一个长时间不关闭的读事务，会卡住 checkpoint 进度导致 `-wal` 文件无限膨胀、读性能退化；此外 WAL 依赖 `-shm` 共享内存文件，**不能把数据库放在 NFS/SMB 网络文件系统上给多台机器共享**。

- **【面试官追问与深挖】**：
  1. **追问**：WAL 模式下 `PRAGMA synchronous` 选 `NORMAL` 和 `FULL` 有什么区别？
     **回答**：WAL 下 `FULL` 每次事务提交都 `fsync` WAL 文件，系统异常掉电时已提交事务的持久性更有保障；`NORMAL` 只在 checkpoint 时 `fsync`，普通提交只写进 OS 页缓存，进程崩溃通常靠 OS 刷盘留存，但极端机器断电可能回滚最近几笔事务，换来大幅写入提速。
  2. **追问**：为什么说 WAL 模式下如果开启长读事务会引发“Checkpoint 饥饿”？
     **回答**：被动 checkpoint 不能覆盖任何活跃读事务快照仍依赖的旧页。如果一个读连接长期开着不结束，或者持续有重叠的长查询，`-wal` 无法截断重用，文件持续增长且哈希查找链变长；因此所有读查询必须尽快结束并归还/关闭连接。
  3. **追问**：WAL 文件里的内容和主 `.db` 文件在进程强杀重启后怎么恢复？
     **回答**：WAL 每帧带校验和（checksum），并且只有带 `commit` 标记的帧才算已提交事务；重启后首个打开数据库的连接会扫描 `-wal`，重放有效已提交帧重建 `-shm` 索引，未提交的残缺帧直接忽略，保障事务原子性与持久性。

- **【如何引到项目上】**：
  `paperpilot` 的 `ChatStore`、`RuntimeRegistry`、`AsyncSqliteSaver` 和 `VaultWriteQueue` 共享本地 SQLite 存储控制面，在初始化建表阶段显式开启 `PRAGMA journal_mode = WAL`，让 Web 查询、SSE 轮询出站表与后台状态写入能够读写并发、减少锁阻塞，见 [vault_write_queue.py:_ensure_tables()](../../paperpilot/src/research/vault_write_queue.py#L200-L205) 与 [runtime_registry.py:_ensure_tables()](../../paperpilot/src/research/runtime_registry.py#L135-L140)；同时通过短连接 `try/finally: connection.close()` 避免长读事务卡住 WAL checkpoint。

---

### Q12. Python 内存管理与垃圾回收（GC）机制是什么（引用计数 + 标记清除 + 分代回收）？怎么排查内存泄漏？（★★★）

- **【直接背诵版】**：
  CPython 的内存管理分为**对象内存分配层（pymalloc）**和**垃圾回收层（引用计数为主，标记-清除 + 分代回收为辅）**：
  1. **引用计数（主机制）**：每个 `PyObject` 头部都有 `ob_refcnt` 字段。被引用时 +1，离开作用域、`del`、重新赋值或容器移除时 -1；**归零立刻原地释放内存**，实时性好、摊平停顿，但致命缺陷是**无法回收循环引用**（如 `a.ref = b; b.ref = a`）。
  2. **标记-清除（解决循环引用）**：只针对可能产生循环引用的**容器对象**（`list`、`dict`、`set`、类实例、函数闭包等），把所有容器挂在双向链表上；复制一份临时引用计数 `gc_refs`，扣除容器内部互相引用后，计数仍 >0 的视为根可达对象并沿引用图递归标记，未被标记的孤岛循环引用就被回收。
  3. **分代回收（减少全量扫描开销）**：基于“弱代假说”（新对象死得快、老对象活得久），将容器分为 0/1/2 三代，默认触发阈值 **`(700, 10, 10)`**——0 代净增对象超过 700 触发 0 代回收，0 代回收满 10 次触发 1 代，1 代满 10 次触发 2 代全量回收，存活对象晋升下一代。

- **【面试官追问与深挖】**：
  1. **追问**：CPython 的小对象内存池（`pymalloc`）是怎么工作的？为什么释放大量小对象后进程 RSS 内存看起来没降？
     **回答**：对于 `<= 512 字节` 的小对象，CPython 不直接频繁调系统 `malloc/free`，而是向 OS 申请 `256KB` 的 Arena，切成 `4KB` 的 Pool，再按 8 字节对齐切成不同大小档位的 Block。对象释放后 Block 先归还给 Pool 复用，只有整块 `256KB` Arena 全空时才会归还 OS，所以内存碎片会导致 RSS 短期不降。
  2. **追问**：Python 线上服务常见的内存泄漏原因有哪些？怎么排查？
     **回答**：常见原因包括：全局 `dict`/`list` 缓存只增不减、未清理的回调函数/事件监听、`lru_cache` 挂在实例方法上导致 `self` 永不释放、C 扩展内存未释放。排查常用内置 `tracemalloc` 对比两个时间点的内存快照 diff，配合 `gc.get_referrers()` 和 `objgraph` 追踪强引用链。
  3. **追问**：循环引用里如果对象定义了 `__del__` 析构方法，Python 3 还能回收吗？
     **回答**：Python 3.4 实现了 PEP 442（安全对象终结），只要 `__del__` 里不把对象重新复活（绑定到全局变量），绝大多数带 `__del__` 的循环引用都能被正常回收，不再像 Python 2 那样全部丢进 `gc.garbage` 导致泄漏。

- **【如何引到项目上】**：
  在 `paperpilot` 里我们特别注意避免进程内缓存和后台任务引发内存膨胀：一方面 `_BACKGROUND_TASKS` 用 `done_callback` 在任务结束后立即 `pop` 释放引用（[web/server.py:_spawn_background()](../../paperpilot/web/server.py#L207-L215)），另一方面后台 `_workflow_sweeper` 会按 `terminal_retention_seconds` 定期清理过期终态工作流并从 `_TASKS` 字典中移除，防止长期运行内存无限增长（[web/server.py:_workflow_sweeper()](../../paperpilot/web/server.py#L1519-L1530)）。

---

### Q13. Python 中 `list` 和 `dict` 的底层数据结构与扩容/哈希冲突机制是什么？（★★★）

- **【直接背诵版】**：
  `list` 和 `dict` 是 Python 最核心的两个动态容器，理解它们的底层结构才能准确判断时间复杂度和内存开销：
  1. **`list` 底层是动态指针数组（`PyObject**`）**：数组里存的不是元素值本身，而是指向各个对象的指针，所以支持异构类型和 O(1) 随机索引。追加元素空间不足时会按超额分配策略扩容，增长公式大致为 **`new_allocated = newsize + (newsize >> 3) + (3 if newsize < 9 else 6)`**（约增长 12.5%），使 `append` 均摊 O(1)；但头部 `insert(0)`/`pop(0)` 需要搬移整个指针数组，是 O(n)，队列场景应换用 `collections.deque`（底层分块双向链表，两端操作均 O(1)）。
  2. **`dict` 底层是 Compact Hash Table（Python 3.6+ 紧凑哈希表）**：拆成两张表——一张稀疏的**索引数组（`dk_indices`）**按哈希槽位只存条目下标（1/2/4/8 字节整型），另一张紧凑的**条目数组（`dk_entries`）**按插入顺序连续存放 `(hash, key, value)`。这样不仅节省约 20%~25% 内存，还天然保持了插入顺序（Python 3.7 起成为语言规范）。
  3. **哈希冲突与扩容**：`dict` 采用**开放寻址法 + 伪随机探测**（`j = (5*j + 1 + perturb) & mask`，`perturb >>= 5`，把高位哈希也混进来避免聚集），装载因子超过 **2/3** 时触发重建扩容（一般翻倍或按有效键数计算）。

- **【面试官追问与深挖】**：
  1. **追问**：为什么 `dict` 删除键时不能直接把槽位设为空，而要放一个 `DUMMY`（墓碑）标记？
     **回答**：因为开放寻址探测链依赖“遇到空槽才停止查找”。如果删掉探测链中间的键直接置空，后续查找排在后面的冲突键时会被提前截断误判为不存在；放 `DUMMY` 标记表示“查找时继续向后探测，插入时可复用该槽位”，直到扩容重建时统一清理。
  2. **追问**：什么对象能当 `dict` 的 key？重写 `__eq__` 时为什么必须小心 `__hash__`？
     **回答**：必须是可哈希（hashable）的不可变对象（实现了 `__hash__` 且生命周期内哈希值不变，如 `int`、`str`、`tuple`、`frozenset`）。Python 要求 `a == b` 必须推出 `hash(a) == hash(b)`；一旦类重写了 `__eq__` 却没定义 `__hash__`，Python 会把 `__hash__` 自动设为 `None`（变成不可哈希），防止查找错乱。
  3. **追问**：`dict` 频繁大量插入再清空，或者 `list` `pop()` 很多元素后，内存会自动缩容吗？
     **回答**：`list` 在 `pop` 导致有效长度小于已分配容量的一半时会触发缩容；`dict` 删除元素不会主动缩容，只有后续再插入触发扩容重建或调用 `clear()` 时才会释放旧表空间。

- **【如何引到项目上】**：
  在 `paperpilot` 的公平调度器中，每个父节点下排队的子任务需要频繁在头部出队、尾部入队、以及对父节点队列顺序做循环旋转（`rotate`），因此刻意选用 `collections.deque` 而不是 `list`，避免头部弹出 O(n) 拷贝，见 [agent_scheduler.py:FairAgentScheduler](../../paperpilot/src/research/agent_scheduler.py#L69-L70) 与 [_next_ticket()](../../paperpilot/src/research/agent_scheduler.py#L157-L165)。

---

### Q14. 什么是原子文件写入？为什么直接 `open(..., 'w')` 写文件会损坏数据？`临时文件 + flush/fsync + os.replace + 目录 fsync` 为什么能保证单文件崩溃一致？（★★）

- **【直接背诵版】**：
  直接 `open(path, "w")` 会先截断原文件（truncate 为 0 字节）再分块写入缓冲，如果进程写到一半崩溃或机器掉电，磁盘上就会留下**空文件或写了一半的损坏文件**，而且并发读者还会读到撕裂数据。
  单文件崩溃一致写入的标准四步法是：
  1. **同目录（同文件系统卷）创建临时文件**：保证临时文件和目标文件在同一个分区/挂载点，否则后续重命名无法走原子指针替换（跨卷会报 `EXDEV`）。
  2. **写入内容并强刷落盘**：依次调用 `handle.write()`、`handle.flush()`（刷出 Python 用户态缓冲区到 OS 页缓存）、**`os.fsync(handle.fileno())`**（刷出 OS 页缓存到物理磁盘介质），确保内容落盘早于文件名切换。
  3. **原子替换目标路径**：调用 **`os.replace(tmp_path, target_path)`**（POSIX 底层是原子 `rename` 系统调用，跨平台覆盖目标），让读者要么看到完整旧文件、要么看到完整新文件，不会看到半截文件。
  4. **对父目录执行 `fsync`**：刷新目录项（dentry）元数据到磁盘，避免掉电后文件数据虽落盘但新目录项丢失；同时在 `finally` 块清理失败残留的临时文件。

- **【面试官追问与深挖】**：
  1. **追问**：为什么临时文件必须建在“同目录/同卷”而不是系统 `/tmp`？
     **回答**：`os.replace` 底层 `rename(2)` 只在同一文件系统内是原子的元数据指针改写；如果 `/tmp` 和目标目录在不同磁盘分区或挂载卷（`st_dev` 不同），`rename` 会直接失败抛出 `OSError(EXDEV)`，而退化为复制+删除就彻底丧失了原子性。
  2. **追问**：`os.replace` 和 `os.rename` 在 Python 里有什么区别？
     **回答**：在 POSIX（Linux/macOS）上两者都覆盖已有目标，但在 Windows 上如果目标文件已存在，`os.rename` 会直接抛 `FileExistsError`，而 `os.replace` 在各平台都统一提供覆盖语义。另外若需要“仅当目标不存在时原子移入（防覆盖并发外部文件）”，Linux 可调 `renameat2(..., RENAME_NOREPLACE)`。
  3. **追问**：单文件原子写了，那一次业务要同时写 4 个相关文件（比如报告 + 证据 + 索引 Home.md），怎么保证崩溃一致？
     **回答**：通用文件系统没有跨多文件的原子事务。工程上采用**“预备暂存 + 写意图日志/Marker + 最后发布入口锚点文件（Anchor）+ 启动哈希复核恢复”**：先把叶文件逐个原子落盘，最后才原子更新入口文件 `Home.md`（线性化点）；重启恢复时对比锚点状态、marker 与各文件 SHA-256 哈希，未过锚点就回滚，过了锚点就校验完整性并收口。要注意这无法消除锚点发布前外部全局搜索短暂看到未引用叶文件的窗口，这是保留直观 Markdown 目录结构的架构取舍。

- **【如何引到项目上】**：
  这是 `paperpilot` 存储一致性的核心亮点：单文件落盘封装在 [vault_writer.py:_write_durable()](../../paperpilot/src/research/vault_writer.py#L609-L628) 和 [_fsync_directory()](../../paperpilot/src/research/vault_writer.py#L594-L606)，并显式校验同卷 [_assert_same_volume()](../../paperpilot/src/research/vault_writer.py#L853-L862)；多文件发布在 [_publish_file_bundle()](../../paperpilot/src/research/vault_writer.py#L1658-L1686) 以 anchor 作为最后线性化点，崩溃恢复在 [VaultWriter.execute()](../../paperpilot/src/research/vault_writer.py#L2206-L2262) 结合 marker 和真实文件哈希收敛，边界说明见 [S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70)。

---

### Q15. 生成器（Generator）、迭代器（Iterator）和协程（Coroutine）有什么区别与演进关系？`yield` 和 `yield from` 底层怎么工作？（★★）

- **【直接背诵版】**：
  三者是一脉相承的“惰性求值与栈帧挂起”体系：
  1. **迭代器（Iterator）**：实现了 `__iter__()`（返回自身）和 `__next__()`（返回下一个值，耗尽抛 `StopIteration`）协议的对象，特点是**惰性按需产数、只能单向遍历一次**。可迭代对象（Iterable，如 `list`）只实现 `__iter__()` 返回新迭代器。
  2. **生成器（Generator）**：包含 `yield` 的函数调用后返回的特殊迭代器，无需手写 `__iter__`/`__next__`。执行到 `yield` 时**保存当前函数栈帧（局部变量与指令指针）并交出值**，下次 `next()` 从断点精确恢复，极大节省内存（常用于流式读大文件）。
  3. **协程（Coroutine）**：由生成器演进而来——早期通过 `gen.send(val)` 双向传值实现增强型生成器，Python 3.5 引入原生 `async def`/`await` 将“产数据的生成器”与“做并发调度的协程”彻底解耦；同时还有**异步生成器**（`async def` + `yield`），用 `async for` 驱动，广泛用于 SSE/LLM 流式输出。
  而 **`yield from sub_gen`** 不只是省了一个 `for` 循环，它会在外层调用方和最内层子生成器之间建立**双向透明通道**，自动转发 `send()`、`throw()`、`close()` 并捕获子生成器的 `return` 值。

- **【面试官追问与深挖】**：
  1. **追问**：生成器函数里写 `return value` 会发生什么？
     **回答**：不会直接像普通函数那样返回，而是触发 `StopIteration(value)`，把返回值藏在异常对象的 `.value` 属性里；当外层用 `res = yield from gen()` 调用时，Python 会自动解包该 `.value` 赋给 `res`。
  2. **追问**：为什么给未启动的生成器直接调用 `g.send(10)` 会报 `TypeError`？
     **回答**：刚创建的生成器停在函数体第一行之前，还没走到任何 `yield` 接收点，所以第一次必须用 `next(g)` 或 `g.send(None)` 做“预激（prime）”，让它停在第一个 `yield` 处才能接收外部传入值。
  3. **追问**：异步生成器（`async def` + `yield`）如果提前 `break` 退出 `async for`，资源一定会立刻释放吗？
     **回答**：不一定立刻释放！如果不在结束时显式 `await agen.aclose()`（或配合 `contextlib.aclosing`），生成器内部 `finally` 块可能要等到 GC 回收或事件循环关闭 `shutdown_asyncgens()` 时才运行，可能导致连接泄漏。

- **【如何引到项目上】**：
  `paperpilot` 里同时用到了同步递归生成器和异步流式生成器：递归提取嵌套事件流时用 `yield` + `yield from` 零拷贝平铺输出，见 [web/server.py:_event_lists()](../../paperpilot/web/server.py#L1117-L1126)；SSE 推送端点和 LangGraph 流式事件消费则使用 `async def stream(): ... yield ...` 异步生成器配合 `async for` 实时推送，见 [web/server.py:_stream_confirm()](../../paperpilot/web/server.py#L1129-L1154) 与 [task_events()](../../paperpilot/web/server.py#L1841-L1898)。

---

### Q16. Python 装饰器的原理是什么？为什么必须写 `@functools.wraps`？如何写一个同时兼容同步和异步函数的装饰器？（★★）

- **【直接背诵版】**：
  Python 装饰器本质是**高阶函数 + 闭包的语法糖**，利用“函数是一等公民”的特性，在**模块加载/函数定义阶段**（而非调用阶段）把原函数作为参数传给装饰器，用返回的包装函数替换原函数名（`@dec` 等价于 `func = dec(func)`）。如果要给装饰器传参（如 `@retry(times=3)`），就再多套一层工厂函数返回真正的装饰器。
  1. **为什么必须写 `@functools.wraps(func)`**：如果不加，被装饰后的函数其 `__name__`、`__doc__`、`__annotations__`、`__module__` 全部会变成内部 `wrapper` 的信息，且丢失 `__wrapped__` 属性。这不仅让日志/链路追踪全是 `"wrapper"`，更会直接破坏 **FastAPI 的签名解析（`inspect.signature`）** 和序列化/依赖注入！
  2. **同时兼容同步与异步函数的做法**：在 `decorator(func)` 内部用 **`inspect.iscoroutinefunction(func)`** 判断原函数是否为协程函数——如果是，返回带 `@functools.wraps(func)` 的 `async def async_wrapper(*args, **kwargs): return await func(*args, **kwargs)`；否则返回同步 `def sync_wrapper`。

- **【面试官追问与深挖】**：
  1. **追问**：多个装饰器叠在一起（`@A` 在上、`@B` 在下）时，装饰顺序和执行顺序分别是什么？
     **回答**：装饰（包裹）顺序是**从下往上**，即 `func = A(B(func))`；而实际调用时的执行顺序是**从外往里（洋葱模型）**，先跑 A 的前置逻辑 -> B 的前置逻辑 -> 原函数 -> B 的后置逻辑 -> A 的后置逻辑。
  2. **追问**：`@functools.wraps` 底层干了什么？它是怎么让 `inspect.signature` 还原原函数签名的？
     **回答**：它底层调用 `functools.update_wrapper`，把原函数的 `__module__`、`__name__`、`__qualname__`、`__doc__`、`__annotations__` 复制到 wrapper 上，合并 `__dict__`，最关键的是设置 **`wrapper.__wrapped__ = func`**；`inspect.signature()` 默认会沿 `__wrapped__` 链一路解包拿到原始参数签名。
  3. **追问**：用类实现装饰器时，装饰类的方法（method）会遇到什么 `self` 坑？
     **回答**：类装饰器实例如果没有实现描述符协议 `__get__`，被挂载到类上后调用时不会自动把宿主对象作为 `self` 传入，导致少传参数报错；因此装饰方法时通常优先用函数闭包装饰器，或在类装饰器中实现 `__get__` 返回绑定方法。

- **【如何引到项目上】**：
  在 `paperpilot` 的可观测性适配层中，我们封装了通用的 `@traceable(...)` 带参装饰器来统一接入 Langfuse 追踪：它在定义期先检查开关（关闭时零开销直接返回原 `func`），开启时用 `inspect.iscoroutinefunction(func)` 自动分流同步/异步包装器，并严格标注 `@functools.wraps(func)` 保留原函数名和签名，见 [utils/tracing.py:traceable()](../../paperpilot/src/utils/tracing.py#L164-L227)。

---

### Q17. 上下文管理器 `with` 和 `async with` 的底层协议是什么？`__exit__` 返回 `True`/`False` 的区别以及 `AsyncExitStack` 有什么用？（★★）

- **【直接背诵版】**：
  上下文管理器用于保证资源（文件、锁、数据库连接、租约心跳）在代码块退出时**无论正常返回还是抛异常都能确定性清理**。
  1. **底层协议**：同步 `with` 依赖 `__enter__()`（返回值赋给 `as` 变量）和 `__exit__(exc_type, exc_val, exc_tb)`；异步 `async with` 依赖 `__aenter__()` 和 `__aexit__(exc_type, exc_val, exc_tb)`（两者均为协程，可 `await` 异步释放连接或取消后台心跳任务）。
  2. **`__exit__` 返回值的区别**：当 `with` 代码块内部抛异常时，异常信息会传给 `__exit__`。若 `__exit__` 返回真值（`True`），表示**吞掉该异常**，程序继续往下执行；若返回 `False` 或 `None`（默认），异常会继续向外传播。绝大多数资源管理/追踪场景都应返回 `False`，避免掩盖业务故障。
  3. **简洁写法与动态组合**：用 `contextlib.contextmanager` / `asynccontextmanager` 配合 `try ... yield ... finally` 可快速把生成器变成上下文管理器；当需要在运行时**动态进入不确定数量的上下文管理器**（例如给一个列表里的 N 个工作流同时上租约锁）时，用 **`AsyncExitStack` / `ExitStack`**，它按 LIFO（后进先出）顺序保证全部退出，且中途任一失败也能安全回滚已进入的前置资源。

- **【面试官追问与深挖】**：
  1. **追问**：用 `@contextmanager` 写上下文管理器时，为什么 `yield` 必须包在 `try ... finally` 里？
     **回答**：当 `with` 块内部抛出异常时，`@contextmanager` 会把异常 `throw()` 回生成器暂停的 `yield` 处。如果没写 `try ... finally`，生成器直接异常退出，`yield` 后面的清理代码根本不会执行，造成锁或连接泄漏！
  2. **追问**：如果 `__enter__()` 自身就抛出了异常，`__exit__()` 会被调用吗？
     **回答**：**不会！** Python 规定只有 `__enter__()` 成功返回后，对应的 `__exit__()` 才会被调用。所以在 `__enter__` 中如果已经申请了部分资源后半段失败，必须在 `__enter__` 内部做好 `try/except` 自行回滚。
  3. **追问**：`async with` 里面出现 `CancelledError` 时，`__aexit__` 会被调用吗？
     **回答**：会的。`CancelledError` 也是 `BaseException`，离开 `async with` 时会触发 `__aexit__`，让我们可以及时取消伴随启动的心跳任务并释放租约。

- **【如何引到项目上】**：
  `paperpilot` 中四种上下文管理器模式全部用上了：同步 `@contextmanager` 见 [runtime.py:_memory_trace()](../../paperpilot/src/research/runtime.py#L112-L120)；手写 `__enter__`/`__exit__` 且明确返回 `False` 防吞业务异常见 [utils/tracing.py:_BestEffortContext](../../paperpilot/src/utils/tracing.py#L107-L146)；异步 `@asynccontextmanager` 管理运行时和租约心跳见 [runtime.py:open_research_runtime()](../../paperpilot/src/research/runtime.py#L1628-L1657) 和 [web/server.py:_workflow_lease()](../../paperpilot/web/server.py#L755-L788)；删除会话时给动态数量的关联工作流统一加租约保护就用了 `AsyncExitStack`，见 [web/server.py:session_delete()](../../paperpilot/web/server.py#L2804-L2815)。

---

### Q18. `is` 和 `==` 的区别是什么？Python 的小整数池和字符串驻留（Interning）机制是怎么回事？（★★）

- **【直接背诵版】**：
  一句话区分：**`is` 比较的是对象身份（内存地址 `id(a) == id(b)`，判断是不是同一个对象），`==` 比较的是对象的值（调用 `__eq__` 方法）**。
  1. **工程编码规范**：判断 `None`、布尔单例或哨兵对象（sentinel）必须用 **`is None` / `is not None`**，因为 `is` 只需一次指针比较且不会被自定义类的 `__eq__` 干扰；比较数字、字符串、容器内容必须用 **`==`**，绝对不要用 `is` 比较值。
  2. **小整数池（Small Integer Cache）**：CPython 启动时会预先创建并缓存 **`[-5, 256]`** 范围内的整数对象，代码里用到这个区间内的整数都会复用同一个单例对象，所以 `a = 256; b = 256; a is b` 为 `True`，而跨代码块/运行期动态生成的 `257` 则通常 `is` 为 `False`（注意同一代码对象内的常量折叠可能让 `257 is 257` 看起来也为 `True`，面试别被 REPL 和脚本差异坑到）。
  3. **字符串驻留（Interning）**：CPython 会自动驻留仅包含字母、数字、下划线的短标识符风格字符串（及编译期常量），节省内存并加速字典键比较（地址相等直接短路跳过逐字节比对）；含空格或运行期拼接的大字符串一般不驻留，也可显式调 `sys.intern()`。

- **【面试官追问与深挖】**：
  1. **追问**：为什么同一个 `.py` 脚本里写 `a = 1000; b = 1000; print(a is b)` 结果往往是 `True`，但在交互式终端逐行敲却是 `False`？
     **回答**：这叫**编译期常量折叠（Code Object Constant Pool）**。同一个函数或模块在编译成字节码时，编译器会把相同不可变字面量合并到同一个 `co_consts` 槽位里；而在 REPL 里每行单独编译成一个 code object，跨行超出 `[-5, 256]` 就不会复用，因此 `1000 is 1000` 为 `False`。
  2. **追问**：为什么 `True == 1` 和 `hash(True) == hash(1)` 都是 `True`？这在代码里会引发什么 Bug？
     **回答**：因为 Python 中 `bool` 是 `int` 的子类（`isinstance(True, int)` 为 `True`）！在字典中 `{True: "a", 1: "b"}` 只会留下一个键；在做参数类型校验时，写 `isinstance(val, (int, float))` 会把 `True`/`False` 误当合法数字/时间戳放行，必须显式排除 `not isinstance(val, bool)`。

- **【如何引到项目上】**：
  刚才追问的 `bool` 是 `int` 子类这个坑在 `paperpilot` 里我们专门防住了：在 [vault_write_queue.py:_finite_time()](../../paperpilot/src/research/vault_write_queue.py#L110-L119) 和 [VaultWriteQueue.__init__()](../../paperpilot/src/research/vault_write_queue.py#L172-L173) 校验时间戳和 `busy_timeout_ms` 时，都会先判断 `if isinstance(value, bool): raise ValueError(...)`，防止布尔值混入数值配置或 SQLite 租约时间；对象身份比对也统一用 `is None` 或 `is completed`（如 [web/server.py:_spawn_background()](../../paperpilot/web/server.py#L212)）。

---

### Q19. 深拷贝（`deepcopy`）和浅拷贝（`copy`）的区别是什么？赋值、切片属于哪种？`deepcopy` 如何避免循环引用导致的无限递归？（★★）

- **【直接背诵版】**：
  核心区别在于**遇到嵌套的可变容器时，是否递归克隆内部子对象**：
  1. **直接赋值（`b = a`）**：根本不是拷贝，只是给同一个对象多贴一个变量名标签，引用计数 +1，改 `b` 就是改 `a`。
  2. **浅拷贝（`copy.copy(a)`、切片 `a[:]`、`list(a)`、`dict(a)`、`a.copy()`）**：会创建一个新的顶层容器对象，但**内部元素依然只是复制引用（指向同一批子对象）**。如果顶层里嵌了 `list` 或 `dict`，修改内层可变元素会两边同时受影响。
  3. **深拷贝（`copy.deepcopy(a)`）**：递归复制顶层以及所有嵌套层级的子对象，得到完全独立的新对象树，修改任意层级都不会互相干扰；但性能开销比浅拷贝高得多，且对锁、文件句柄、协程等不可拷贝对象会报错。
  4. **`deepcopy` 如何防循环引用死递归**：`deepcopy(x, memo)` 内部维护一个 `memo` 字典（`key = id(原对象)`，`value = 新克隆对象`）。每递归到一个对象先查 `memo`，命中就直接返回已创建的新对象引用，从而打破环路且保持原有的共享拓扑结构。

- **【面试官追问与深挖】**：
  1. **追问**：对纯不可变对象（如 `str`、`int`、`tuple` 里全装 `int`）做 `copy` 或 `deepcopy`，会创建新对象吗？
     **回答**：通常不会，为了节省内存会直接返回原对象引用；但如果一个 `tuple` 里面嵌套了可变对象（如 `([1, 2], 3)`），`copy.copy` 仍返回原元组，而 `copy.deepcopy` 会递归拷贝内部列表并生成一个新元组。
  2. **追问**：自定义类怎么控制自己的深浅拷贝行为？
     **回答**：可以实现 `__copy__(self)` 和 `__deepcopy__(self, memo)` 魔术方法；特别在实现 `__deepcopy__` 时，创建新实例后要立刻把 `memo[id(self)] = new_obj` 登记进去，再递归拷贝属性，防止自身循环引用时栈溢出。
  3. **追问**：后端接口组装响应 dict 时，直接把缓存里的 dict 返回给序列化层或做原地修改有什么风险？
     **回答**：如果在内存中持有事件或快照对象，直接原地 `pop()` 字段会污染原缓存导致后续读者（比如重连的 SSE 客户端）缺字段；此时需要做拷贝隔离（浅拷贝顶层或构造新字典）。

- **【如何引到项目上】**：
  在 `paperpilot` 的 SSE 实时流转发中，进程内 `task.events` 列表会被多个并发连接的浏览器共同读取，推送临时事件时需要去掉内部的 `sequence` 字段，因此先用 `tuple(task.events)` 快照迭代再用 `transient = dict(event)` 做浅拷贝后才 `pop("sequence", None)`，避免修改原事件字典影响其他订阅端，见 [web/server.py:task_events()](../../paperpilot/web/server.py#L1878-L1885)。

---

### Q20. Python 的可变默认参数陷阱是什么？为什么会出现？标准写法是什么？（★★）

- **【直接背诵版】**：
  可变默认参数陷阱是指把 `list`、`dict`、`set` 等可变对象直接写在函数默认参数里（如 `def add(item, bucket=[]):`），结果**多次调用函数而不传该参数时，所有调用共享并持续污染同一个默认对象**。
  1. **底层原因**：Python 中 `def` 是一条可执行语句。**默认参数表达式只在函数定义期（模块导入执行 `def` 时）求值一次**，结果被静态保存在函数对象的 **`func.__defaults__`**（位置参数）或 **`func.__kwdefaults__`**（仅关键字参数）元组里。之后每次调用函数并不会重新创建新列表，而是直接取出上次存着的那个对象引用。
  2. **标准写法**：默认参数一律设为不可变的哨兵值 **`None`**，在函数体内部运行时再按需初始化：`def add(item, bucket=None): bucket = [] if bucket is None else bucket`；如果是 `@dataclass`，可变字段必须用 **`field(default_factory=list)`**，否则类定义阶段就会直接抛 `ValueError` 拦截。

- **【面试官追问与深挖】**：
  1. **追问**：把 `time.time()` 或 `datetime.now()` 写成默认参数（如 `def log(msg, ts=time.time()):`）会出什么问题？
     **回答**：同样的原理！`ts` 会被永久冻死在模块导入、函数定义那一刻的时间戳，后面跑一整天记录的全是服务启动时间。正确写法是 `ts: float | None = None`，在函数体内写 `current = time.time() if ts is None else ts`。
  2. **追问**：既然默认参数只求值一次，这个特性有没有正向用途？
     **回答**：有两个常见正向用法：一是用于循环中捕获闭包变量的当前值（如 `lambda x=x: ...`）；二是极少数底层性能敏感场景做局部静态缓存（如 `def f(x, _cache={}):`），但工程可读性差，通常还是优先用 `functools.lru_cache`。

- **【如何引到项目上】**：
  在 `paperpilot` 中我们把这条规范贯彻得很严：时间参数全部用 `now: float | None = None` 在函数体运行时求值（如 [vault_write_queue.py:claim_writer()](../../paperpilot/src/research/vault_write_queue.py#L781-L784)）；可变配置或映射默认参数也全部用 `None` 并在函数体内新建空字典，如 [vault_writer.py:_input_hashes()](../../paperpilot/src/research/vault_writer.py#L142-L144) 与 [build_file_bundle_command()](../../paperpilot/src/research/vault_writer.py#L295-L296)。

---

### Q21. FastAPI 的 `lifespan` 生命周期管理、后台任务（`BackgroundTasks` vs `asyncio.create_task`）有什么坑？（★★）

- **【直接背诵版】**：
  FastAPI 现代版本统一推荐用 **`lifespan` 异步上下文管理器**取代已废弃的 `@app.on_event("startup"/"shutdown")`，并用它精准编排启动恢复与优雅停机顺序：
  1. **`lifespan` 的核心优势**：`yield` 之前做初始化（建连接池、开 `AsyncSqliteSaver`、执行崩溃恢复、拉起后台清道夫协程），`yield` 之后放进 `finally` 做清理；由于共享同一个作用域，资源对象无需全塞进全局变量，且天然保证**启动失败或关闭异常时按逆序释放资源**。
  2. **优雅停机顺序坑**：绝对不能先关数据库/checkpointer 再停后台任务，否则正在收尾的后台协程会集中抛 `ConnectionClosed` 写坏半途状态；必须先发停机信号 -> `cancel()` 所有后台 Task -> `await asyncio.gather(*tasks, return_exceptions=True)` 等它们退出 -> 最后才关闭数据库与 HTTP 连接池。
  3. **`BackgroundTasks` vs `asyncio.create_task`**：FastAPI 内置的 `BackgroundTasks` 是在**当前 HTTP 响应发送完毕后**才顺序执行，适合发邮件、写审计日志等轻短收尾；而长耗时研究任务若放进 `BackgroundTasks` 会把工作流耦合到请求生命周期里、且不易做全局追踪和取消，更适合通过 `asyncio.create_task` 托管进全局强引用注册表，配合持久化状态支持服务重启恢复。

- **【面试官追问与深挖】**：
  1. **追问**：为什么不能只靠 `asyncio.create_task` 跑核心业务任务而不落库？
     **回答**：进程一旦 OOM、被 `kill -9` 或发布滚动重启，内存里所有未跑完的 `Task` 会直接蒸发。只要业务要求“重启不丢任务”，就必须在派发 `create_task` 前先持久化任务记录/checkpoint，并在新进程 `lifespan` 启动时扫描未终态任务重新抢租约续跑。
  2. **追问**：如果 `BackgroundTasks` 里加了一个同步 `def` 函数，会不会阻塞响应或事件循环？
     **回答**：不会阻塞事件循环，Starlette 会把同步的后台任务放进线程池执行；但如果响应已经发完而后台任务跑得极慢，在高并发下依然会占满线程池或拖慢优雅停机等待时间。

- **【如何引到项目上】**：
  `paperpilot` 的 `web/server.py` 完整示范了优雅生命周期编排：[web/server.py:_lifespan()](../../paperpilot/web/server.py#L79-L114) 启动时先初始化 `ChatStore` 和 `RuntimeRegistry`，再进入 `open_research_runtime` 打开 `AsyncSqliteSaver`、恢复未完成工作流并拉起 `_workflow_sweeper`；停机 `finally` 里先发 `stop_sweeper.set()`、取消 sweeper、调用 [_stop_background_tasks()](../../paperpilot/web/server.py#L218-L225) 等待全部后台任务结束，最后退出 `async with` 关闭 saver，对应不变量写明在 [S1_PERSISTENT_WORKFLOW_STATE.md](../../paperpilot/docs/S1_PERSISTENT_WORKFLOW_STATE.md#L69)。

---

### Q22. Python 的闭包与 LEGB 作用域查找规则是什么？循环中创建闭包/`lambda` 为什么会有变量延迟绑定坑？（★）

- **【直接背诵版】**：
  Python 查找变量名遵循 **LEGB** 四层就近原则：**L（Local 局部） -> E（Enclosing 外层嵌套函数闭包） -> G（Global 模块全局） -> B（Built-in 内置）**。闭包是指内层函数引用了外层函数的自由变量（存在 `func.__closure__` 的 `cell` 对象里），即使外层函数执行结束，这些变量依然存活。
  1. **修改外层变量的坑**：如果在内层函数里直接给外层变量赋值（如 `count += 1`），Python 编译期会把它当成本地变量，导致读之前未绑定抛 **`UnboundLocalError`**；修改外层闭包变量需声明 **`nonlocal`**，修改模块全局变量需声明 **`global`**。
  2. **循环延迟绑定（Late Binding）陷阱**：在 `for i in range(3): funcs.append(lambda: i)` 里，闭包捕获的是变量 `i` 的**引用（cell）**而不是循环当时的值！循环结束后 `i` 变成了 `2`，所以 3 个 lambda 调用时全都返回 `2`。
  3. **解决办法**：用默认参数在定义期捕获当前值（`lambda i=i: i`），或用 `functools.partial(fn, i)` 提前固化参数。

- **【面试官追问与深挖】**：
  1. **追问**：`__closure__` 里的 `cell` 对象底层是怎么做到外层函数栈帧销毁后变量还不丢的？
     **回答**：编译器在编译外层函数时一旦发现某局部变量被内层函数引用，就不会把它放进普通局部槽位，而是包装成一个堆上的 `PyCellObject`；外层函数和内层函数共同持有这个 `cell` 的引用，外层栈帧弹出后，内层函数对象的 `__closure__` 依然指向该 `cell`，直到内层函数也消亡才释放。
  2. **追问**：列表推导式 `[x for x in range(5)]` 在 Python 3 里会泄漏循环变量 `x` 到外层作用域吗？
     **回答**：不会。Python 3 给列表/字典/集合推导式和生成器表达式都建立了独立的隐式局部作用域，循环变量 `x` 不会污染外部同名变量；但普通 `for` 循环没有块级作用域，循环结束后变量 `x` 仍留在当前函数/模块作用域中。

- **【如何引到项目上】**：
  在 `paperpilot` 恢复文件替换意图和删除意图时，需要在 `for intent_path in sorted(...)` 循环里把具体恢复动作打包成无参回调传给 `self._fenced(...)` 执行，这里专门写了 `lambda intent_path=intent_path: self._settle_replace_intent(...)` 来提前绑定每次迭代的 `intent_path`，规避循环闭包延迟绑定坑，见 [vault_writer.py:_recover_replace_intents()](../../paperpilot/src/research/vault_writer.py#L1389-L1398) 与 [_recover_remove_intents()](../../paperpilot/src/research/vault_writer.py#L1548-L1557)。

---

### Q23. 单写者（Single Writer）架构下如何用 SQLite 实现跨进程租约（Lease）与 Fencing Token 防脑裂？（★）

- **【直接背诵版】**：
  在多 Worker 或重启切换场景下，单靠进程内 `threading.Lock` 或 `asyncio.Lock` 锁不住另一个进程；如果仅靠“带过期时间的锁”，还存在**旧进程 GC/卡顿超时后租约被新进程抢走，旧进程醒来继续写文件造成双写覆盖（脑裂）**的风险。
  工程上用 SQLite 实现跨进程单写者互斥的标准套路是 **Lease + 单调递增 Fencing Token + 心跳续租**：
  1. **带过期时间的原子抢锁与递增代次**：在 SQLite 里建租约表，用 `BEGIN IMMEDIATE` 事务执行条件更新 `WHERE lease_owner IS NULL OR lease_until <= now`，同时执行 **`lease_generation = lease_generation + 1`**，把 `(owner, generation, lease_until)` 作为不可变租约凭证返回。
  2. **后台心跳续租**：执行长操作时后台定时按 `lease_seconds / 3` 续租，续租条件严格校验 `owner`、`generation` 且未过期；一旦续租返回失败（`rowcount != 1`），说明租约已丢失，必须立刻中止当前本地执行器。
  3. **关键写入前 Fencing 校验**：在每个文件系统线性化关键步外包一层 `BEGIN IMMEDIATE` 写事务，先校验当前 `generation` 和 `owner` 仍是库里最新有效租约，**在持有 SQLite 写锁期间执行关键文件操作**；这能阻断过期旧 Writer 写穿新 Writer（注意若旧进程在 OS 内核态挂起极久，Fencing 依赖存储层/SQLite 写锁串行化边界）。

- **【面试官追问与深挖】**：
  1. **追问**：为什么一定要有单调递增的 `lease_generation`，只比对 `lease_owner` 不行吗？
     **回答**：因为同一个进程/owner 可能在租约过期后重新申请到新租约，或者旧协程还拿着上一次执行期的租约标识；加上只增不减的 `lease_generation` 后，每次租约易主代次必定严格递增，旧代次凭证永久失效，不会误认。
  2. **追问**：如果心跳续租线程和主执行线程同时操作 SQLite，怎么保证心跳不会自己锁死主线程？
     **回答**：WAL 模式 + 极短 `BEGIN IMMEDIATE` 事务（每次续租只更新一行元数据并立刻 `commit` 和关闭连接），且在主流程每一步文件操作前后主动调用 `heartbeat.verify()` 检查 `lost` 标志，一旦失联尽早快速失败。

- **【如何引到项目上】**：
  `paperpilot` 的单写者 Vault 写入控制面就完整落地了这套机制：[vault_write_queue.py:claim_writer()](../../paperpilot/src/research/vault_write_queue.py#L776-L816) 在 `BEGIN IMMEDIATE` 里原子递增 `lease_generation`；[run_fenced()](../../paperpilot/src/research/vault_write_queue.py#L951-L976) 在持有 SQLite 写事务期间校验 writer 与 job 双重租约并执行文件系统关键步；同步执行期由后台守护线程 [vault_write_service.py:_WriterHeartbeat](../../paperpilot/src/research/vault_write_service.py#L53-L115) 持续续租并暴露 `verify()` 拦截失联。

---

### Q24. `@dataclass(frozen=True)`、`__slots__` 和普通类的内存与行为差异是什么？`__new__` 和 `__init__` 的区别？（★）

- **【直接背诵版】**：
  这两块经常在后端代码质量和内存优化追问中一起出现：
  1. **普通类 vs `__slots__` vs `@dataclass(frozen=True)`**：普通类每个实例都会分配一个动态属性字典 `__dict__`（在 64 位 Python 下单个空字典也要占用上百字节），灵活但大批量实例化很吃内存；定义 `__slots__ = ("a", "b")` 后，类改为在实例对象内存块里用**固定偏移量描述符槽位**存属性、不再创建 `__dict__`，能节省 40%~60% 内存且属性访问更快（Python 3.10+ 可直接写 `@dataclass(frozen=True, slots=True)`）；而 `@dataclass(frozen=True)` 自动生成 `__init__`/`__repr__`/`__eq__` 并通过拦截 `__setattr__` 实现**浅不可变（防意外篡改）且自动可哈希**，非常适合当值对象（DTO/租约凭证/任务记录）。
  2. **`__new__` 与 `__init__` 的区别**：**`__new__(cls, *args, **kwargs)` 是静态方法，负责“分配内存并创建返回新实例”**；**`__init__(self, *args, **kwargs)` 是实例方法，负责“对已创建好的实例做属性初始化”且必须返回 `None`**。`__new__` 先执行，若它不返回当前类的实例，`__init__` 甚至不会被调用；继承 `int`/`str`/`tuple` 等不可变内置类型或实现单例模式时必须重写 `__new__`。

- **【面试官追问与深挖】**：
  1. **追问**：`@dataclass(frozen=True)` 是真正的深度不可变吗？
     **回答**：不是，只是浅不可变（禁止给字段重新赋值）。如果某个字段存的是可变 `list` 或 `dict`，依然可以原地修改该列表内容；所以需要真不可变值对象时，集合字段应改用 `tuple` 或 `frozenset`。
  2. **追问**：定义 `__slots__` 有什么限制？如果子类继承了一个带 `__slots__` 的父类却没写 `__slots__` 会怎样？
     **回答**：限制是不能动态挂载未声明的新属性，且默认不支持弱引用（除非把 `"__weakref__"` 放进 `__slots__`）。如果子类不声明自己的 `__slots__`，Python 会给子类实例重新加上 `__dict__`，父类的省内存效果就会大打折扣。
  3. **追问**：`frozen=True` 的 dataclass 在 `__post_init__` 里如果想做派生字段归一化赋值怎么办？
     **回答**：因为直接 `self.x = ...` 会触发 `FrozenInstanceError`，标准做法是调用 `object.__setattr__(self, "x", value)` 绕过冻结拦截器完成初始化期赋值。

- **【如何引到项目上】**：
  在 `paperpilot` 里，跨模块传递的租约凭证、队列作业行、控制面 locator 全部定义为 `@dataclass(frozen=True)` 值对象，并配合 `tuple` 存集合，防止业务层拿到快照后不小心原地篡改状态，例如 [vault_write_queue.py:VaultWriteJob & VaultWriterLease](../../paperpilot/src/research/vault_write_queue.py#L57-L95) 与 [runtime_registry.py:WorkflowRecord & OutboxEvent](../../paperpilot/src/research/runtime_registry.py#L39-L65)。

---

## 一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| Q1 | GIL 是什么与影响 | CPython 单进程字节码互斥锁（默认 5ms 切）；CPU 密集吃不满多核，I/O 密集会释放，但不保业务原子性 |
| Q2 | 多线程/多进程/asyncio 选型 | CPU 密集多进程、同步旧库多线程、高并发网络用 asyncio；线上标配“多 Worker 进程 + 单进程 asyncio” |
| Q3 | asyncio 事件循环与三对象 | 单线程 epoll/kqueue + 回调队列；Coroutine 是状态机、Future 是结果容器、Task 是 Future 子类负责驱动 |
| Q4 | 阻塞 IO 后果与 to_thread | 阻塞 I/O 会冻住整条事件循环；换原生异步驱动，或用 `asyncio.to_thread` / `run_in_executor` 卸载（超时不杀线程） |
| Q5 | asyncio 并发原语 vs 线程锁 | Lock/Semaphore/Condition/Event/Queue 挂起协程不阻塞线程；`asyncio.Lock` 不可重入且非线程安全 |
| Q6 | gather vs TaskGroup 与取消 | `gather` 异常不自动取消兄弟，`TaskGroup` 结构化自动取消并聚合成 `ExceptionGroup`；`CancelledError` 属 `BaseException` 清理后须 `raise` |
| Q7 | FastAPI 核心原理 | Uvicorn(ASGI) + Starlette(Web 底座) + Pydantic v2(Rust 校验) + `Depends`(DAG 缓存与 `yield` 回收) |
| Q8 | `async def` vs `def` 路由 | `async def` 跑事件循环主线程防阻塞；`def` 进 AnyIO 默认 40 线程池防卡循环 |
| Q9 | FastAPI SSE 与断线重连 | `StreamingResponse(text/event-stream)` + 30s `: keep-alive`；重连凭 `Last-Event-ID` 先推权威快照再回放持久化 outbox |
| Q10 | SQLite 锁模型与防 busy | 库级写锁；默认 `DEFERRED` 读写升级直接死锁报 busy；写事务用 `BEGIN IMMEDIATE` + `PRAGMA busy_timeout` + 短事务 |
| Q11 | SQLite WAL 原理与约束 | 写追加 `-wal` + `-shm` 索引实现读写快照隔离不互堵，但仍严格单写者；防长读事务卡住 1000 页 checkpoint，禁跨机 NFS |
| Q12 | Python 内存管理与 GC | 小对象 `<=512B` 走 pymalloc 池；引用计数为主实时释放，标记-清除破循环引用，分代回收 `(700, 10, 10)` 降扫描开销 |
| Q13 | `list` 与 `dict` 底层实现 | `list` 是动态 `PyObject**` 指针数组（约 12.5% 扩容）；`dict` 是 3.6+ 紧凑哈希表（稀疏索引+有序条目，开放寻址 2/3 扩容） |
| Q14 | 原子文件写入与崩溃一致 | 同卷 `NamedTemporaryFile -> write -> flush -> os.fsync -> os.replace -> 目录 fsync`；多文件靠最后发布 anchor + 哈希恢复收敛 |
| Q15 | 生成器/迭代器/协程 | 迭代器实现 `__iter__`/`__next__`；生成器用 `yield` 挂起栈帧；`yield from` 建双向通道；`async def` 解耦并发协程 |
| Q16 | 装饰器与 `functools.wraps` | 定义期闭包替换函数；`@wraps` 复制元信息并设 `__wrapped__` 保 FastAPI 签名；`iscoroutinefunction` 分流同步异步 |
| Q17 | `with`/`async with` 与退出栈 | `__enter__`/`__exit__`（异步加 `a`）；`__exit__` 返 `False` 不吞业务异常；`@contextmanager` 须 `try/finally`；动态多资源用 `AsyncExitStack` |
| Q18 | `is` vs `==` 与小整数池 | `is` 比内存地址、`==` 比值；判空用 `is None`；小整数池 `[-5, 256]` + 标识符驻留 + `bool` 是 `int` 子类要防误判 |
| Q19 | 深浅拷贝与循环引用 | 赋值贴标签、浅拷贝只复制顶层容器、深拷贝递归全克隆；`deepcopy` 靠 `memo[id(obj)]` 字典防环路死递归 |
| Q20 | 可变默认参数陷阱 | 默认参数在 `def` 定义期只求值一次存于 `__defaults__`；可变/时间参数一律默认 `None` 在函数体内初始化 |
| Q21 | `lifespan` 与后台任务坑 | `lifespan` 管控启停顺序（先停后台 Task 再关 DB/saver）；`create_task` 须存强引用+`done_callback` 防 GC 误杀 |
| Q22 | 闭包 LEGB 与循环延迟绑定 | 查找按 Local-Enclosing-Global-Builtin；改外层用 `nonlocal`；循环闭包捕获 cell 引用，需 `lambda x=x` 固化当前值 |
| Q23 | SQLite 跨进程 Lease 与 Fencing | `BEGIN IMMEDIATE` 原子抢租约并递增 `lease_generation`；后台心跳续租，关键写入前在 SQLite 写锁内复验 generation 防旧主脑裂 |
| Q24 | `dataclass`/`__slots__`/`__new__` | `__slots__` 去 `__dict__` 省内存；`frozen=True` 浅不可变值对象；`__new__` 创建返回实例、`__init__` 初始化属性 |
