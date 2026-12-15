# 第 4 篇（PP-3 · ★★★ P0 王牌）：SQLite 持久写队列 + Single Vault Writer 租约围栏与崩溃一致落盘

> **对应简历靶子**：PP-3 —— 崩溃一致存储引擎（P0 核心王牌，目标验收等级 **L4**）  
> **为什么是 PaperPilot 后端硬核担当？** EchoFrame 讲 Java 高并发中间件（Netty / RocketMQ / MySQL / Canal），PaperPilot 的 **Single Vault Writer** 则是大厂面试官极爱深挖的「**本地持久化存储引擎一致性**」题：没有分布式协调服务（无 ZooKeeper / etcd / 分布式事务），仅靠 **SQLite WAL + 租约与单调递增围栏号 + 同卷 Staging/Journal + 反 TOCTOU 原子交换 + 文件哈希乐观锁**，把多进程并发、进程强杀恢复和外部编辑器（Obsidian）协同编辑收敛到明确契约内。  
> **源码基线**：`paperpilot/`（commit `dcfb236`），静态阅读与设计文档交叉核验（免本地跑测模式）。  
> **必看源码清单（7 处核心行号区间，建议按顺序精读）**：
> 1. 设计契约与外部可见性边界：[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L1-L70)（重点精读 [L58-L70](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70)）
> 2. SQLite WAL 表约束与幂等入队：[vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L189-L262)、[enqueue()](../../paperpilot/src/research/vault_write_queue.py#L634-L726)
> 3. 租约抢占、递增围栏号与 `run_fenced` 写事务门禁：[vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L776-L976)
> 4. 心跳双续租、按需自驱动与写前规划串行化：[vault_write_service.py](../../paperpilot/src/research/vault_write_service.py#L53-L115)、[L395-L565](../../paperpilot/src/research/vault_write_service.py#L395-L565)、[L846-L929](../../paperpilot/src/research/vault_write_service.py#L846-L929)
> 5. 落盘原语与反 TOCTOU 原子交换/隔离回滚：[vault_writer.py](../../paperpilot/src/research/vault_writer.py#L594-L685)、[L1255-L1584](../../paperpilot/src/research/vault_writer.py#L1255-L1584)、[memory.py](../../paperpilot/src/research/memory.py#L150-L215)
> 6. 多文件分阶段发布与核心状态收敛判决：[vault_writer.py](../../paperpilot/src/research/vault_writer.py#L1658-L1686)、[execute()](../../paperpilot/src/research/vault_writer.py#L2206-L2263)（核心 [L2237-L2262](../../paperpilot/src/research/vault_writer.py#L2237-L2262)）
> 7. 冲突回滚、隔离保留与启动有限快照恢复：[vault_writer.py](../../paperpilot/src/research/vault_writer.py#L2264-L2360)、[recover()](../../paperpilot/src/research/vault_writer.py#L2401-L2488)
>
> **学完本篇你能脱稿回答的核心问题**：
> - 多进程并发写本地 Markdown 知识库为什么只加进程内 `threading.RLock` 必然出事故？
> - 为什么有了租约 TTL 还必须加单调递增 `lease_generation`（Fencing Token），且释放租约时不归零？
> - 为什么修改 `Home.md` / 报告不用简单的「检查哈希 + `os.replace`」，而要引入 `_atomic_exchange` / `ReplaceFileW` 与 `replace intent`？
> - **单文件原子操作**、**多文件发布恢复**、**外部读者（Obsidian 搜索）可见性**三者边界到底如何区分？

---

## 第 1 节 业务痛点与演进对比

PaperPilot 将本地 Markdown Vault 视为长期知识的唯一真实来源（`Memories/M-.../` 下的 `Home.md`、`reports/`、`evidence/`、`sources/`、`notes/`、`imports/`、`attachments/`、`wiki/`），且允许用户直接用 **Obsidian** 打开、搜索并手动编辑这些文件。一次研究发布（`research_bundle`）或资料导入（`memory_import`）往往要同时落盘 **数个甚至数十个相互引用的文件**，并同步更新索引页 `Home.md`。

如果不构建持久队列与单写者存储引擎，直接用朴素文件 I/O 写入，会触发 **4 类典型工程故障**：

1. **半写撕裂（Torn Multi-File Bundle）**：写完 5 个 `evidence/*.md` 和更新完 `Home.md` 后进程被强杀（OOM / 断电 / `SIGKILL`），最终 `reports/*.md` 未落盘。重启后知识库留下大量孤儿文件与死链，且没有记录指示哪些文件属于半途事务。
2. **多进程并发覆盖（Lost Update）**：Web API 进程与 Research Worker 进程（或 CLI）各自持有进程内 `threading.RLock`（见 [memory.py](../../paperpilot/src/research/memory.py#L128-L129) 的 `_VAULT_LOCKS`），进程间互斥失效。两个进程同时读取旧 `Home.md`、各自追加一条 WikiLink 再写回，后者直接覆盖前者改动。
3. **TOCTOU 静默抹杀用户编辑**：即便在应用层先校验 `sha256(Home.md) == expected_hash` 再调用 `os.replace()`，检查与替换之间仍存在并发窗口——用户在 Obsidian 恰巧按下 `Ctrl+S`，`os.replace()` 会静默销毁用户刚写好的笔记；同理，回滚时“先验哈希再 `os.unlink()`”也会误删用户刚修改的叶文件。
4. **重复提交与僵尸进程脑裂**：网络超时或工作流重启重放写入动作，如果没有幂等键，会重复写入或重复追加 `Home.md` 列表；若某个持锁进程因长 GC / 磁盘卡顿暂停后苏醒，没有围栏号拦截就会覆写新接管者的成果。

| 对比维度 | 朴素写法（进程内锁 + 直接写文件） | 当前设计（SQLite 队列 + Single Vault Writer） | 解决的工程痛点 |
| :--- | :--- | :--- | :--- |
| **并发协调范围** | 仅 `threading.RLock`，无法跨进程互斥 | 按规范 Vault 根哈希隔离 `vault_scope`，SQLite `BEGIN IMMEDIATE` 跨进程竞选单写者 | 避免多 Web/Worker 进程同时修改同一 Vault |
| **防脑裂机制** | 无租约或仅靠锁文件，进程僵死易死锁或重叠写 | **Lease TTL + 单调递增 `lease_generation` + `run_fenced` SQLite 写锁门禁** | 进程宕机可自动过期接管；旧僵死进程苏醒时被围栏拦截 |
| **多文件崩溃恢复** | 写到一半崩溃留半成品，重启不知回滚还是补写 | 同卷私有目录 `.paperpilot-writer/jobs/<job_id>/` 保存 `stage/backup/manifest` 与阶段 Marker | 重启后依据 `anchor` 真实哈希与 Marker 确定性收敛到旧态、新态或明确 `conflict` |
| **防静默覆盖外部编辑** | `check hash` + `os.replace`/`unlink` 存在 TOCTOU 窗口 | 替换走 `_atomic_exchange`/`ReplaceFileW` 保留旧字节复验；新增回滚走 `quarantine` 移入复验 | 检测到并发外部修改时反向交换/恢复，保留用户内容而非静默抹除 |
| **重复请求与重试** | 重复执行或重跑上游昂贵 LLM 流程 | `UNIQUE(vault_scope, idempotency_key)` + `command_hash` / `request_hash` 两级幂等 | 相同重试直接复用 receipt；重启只重放物理 apply，不重跑模型调用 |

---

## 第 2 节 整体架构与流程

### 2.1 控制面与数据面分层架构

[S2_SINGLE_VAULT_WRITER.md](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L9-L21) 明确划清了职责边界：**SQLite 队列仅是物理写入控制面**，不存储知识库正文（终态立刻清空 `command_blob`），也不复制 LangGraph 状态；**Markdown Vault 是唯一数据面真源**。

```mermaid
flowchart TB
    subgraph Callers["多进程调用方 (Web API / Research Worker / CLI)"]
        P1["Planner (memory_write_plans.py)\n只读抓取旧哈希并组装 canonical JSON"]
        S1["VaultWriteService\n入队 + 按需抢租自驱动 + 心跳线程"]
    end

    subgraph ControlPlane["SQLite 控制面 (WAL 模式 + BEGIN IMMEDIATE)"]
        QJobs[("vault_write_jobs\nPRIMARY KEY(vault_scope, job_id)\nUNIQUE(vault_scope, idempotency_key)")]
        QLease[("vault_writer_lease\nvault_scope / lease_owner\nlease_generation++ / lease_until")]
    end

    subgraph WriterEngine["Single Vault Writer (仅当前 generation 持租者可执行)"]
        Fence["run_fenced() 写事务门禁\n持有 SQLite 写锁校验双租约"]
        Stage["同卷私有 Staging + Journal\nMemories/.paperpilot-writer/jobs/job_id/\nstage / backup / publish / replace / remove / Markers"]
        Exec["execute() 物理发布与恢复状态机\nfile_bundle 或 directory_create"]
    end

    subgraph DataPlane["数据面 (同卷文件系统)"]
        Vault[("Markdown Vault\nMemories/M-.../ (Home/reports/evidence/sources/wiki)")]
        Obs["外部读者与编辑器 (Obsidian)\n可见性边界: anchor 发布前搜索可能见部分叶文件"]
    end

    P1 --> S1
    S1 -->|"1. enqueue() 幂等入队"| QJobs
    S1 -->|"2. claim_writer() / renew_writer()"| QLease
    S1 -->|"3. 驱动 recover() / execute()"| Exec
    Exec -->|"每步写盘前加围栏"| Fence
    Fence -->|"校验 Writer+Job 双租约"| QLease
    Fence -->|"校验 running 状态"| QJobs
    Fence -->|"写入 stage/backup/intent/Markers"| Stage
    Stage -->|"os.link / _atomic_exchange / _rename_no_replace"| Vault
    Vault <-->|"实时读取/全局搜索/手动编辑"| Obs
```

### 2.2 多进程竞争租约、心跳续租与落盘时序

PaperPilot **没有**单独部署常驻后台 Writer 守护进程，而是采用 **按需抢租自驱动（Opportunistic Single-Leader）** 模式：任何进程调用 `VaultWriteService._submit()` 后，先入队再尝试抢占全局 Writer 租约，抢到的充当本轮单写者，没抢到的在 `_await_terminal()` 中短周期轮询等待，一旦当前持租者崩溃或租约到期便自动接管。

```mermaid
sequenceDiagram
    participant WA as Worker-A
    participant WB as Worker-B
    participant DB as SQLite WAL Queue
    participant HB as _WriterHeartbeat
    participant FS as Same-Volume Vault FS

    WA->>DB: enqueue(job_A, idempotency_key, command_blob)
    WB->>DB: enqueue(job_B, idempotency_key, command_blob)
    WA->>DB: claim_writer() 返回 generation=1, lease_until=t+60s
    WB->>DB: claim_writer() 返回 None (租约已被持有)
    WB->>DB: wait(job_B, timeout=0.1s) 循环等待

    WA->>HB: 启动守护线程 (每 5s 同步续租 writer 与 running job)
    WA->>DB: claim_next(gen=1) 优先接管 running 或取 job_A
    WA->>FS: _prepare() 写 stage 与 backup 后落盘 manifest.json 与 PREPARED
    WA->>FS: _publish_file_bundle() 逐个发布叶文件 (os.link 或原子交换)
    WA->>FS: 复核叶文件哈希后发布 anchor (线性化点)
    WA->>FS: _verify_file_bundle_new() 写 LINEARIZED 后再次复核
    WA->>FS: 写 COMPLETED marker
    WA->>DB: complete(job_A, gen=1) 置 succeeded 并清空 command_blob
    WA->>FS: _cleanup_terminal() 删除私有 job_root 目录
    WA->>HB: 停止心跳线程
    WA->>DB: release_writer(gen=1) 清空 owner (generation 保持为 1)

    WB->>DB: 下一轮 _try_drive() 抢占租约获得 generation=2
    WB->>FS: 推进 job_B 落盘并完成
```

### 2.3 Job 队列状态与磁盘 Journal 阶段流转

```mermaid
stateDiagram-v2
    [*] --> queued: enqueue() 持久化 command_blob
    queued --> running: claim_next() 绑定 owner 与 generation

    state running {
        [*] --> Staging: 创建 stage 与 backup
        Staging --> Prepared: 写 manifest.json 与 PREPARED
        Prepared --> PublishingLeaves: 发布非 anchor 叶文件或构建 tree
        PublishingLeaves --> AnchorPublished: 发布 anchor (线性化点)
        AnchorPublished --> Linearized: 全量复核通过并写 LINEARIZED
        Linearized --> CompletedMarker: 再次复核通过并写 COMPLETED
    }

    running --> succeeded: queue.complete() 清空 command_blob 并清理 job_root
    running --> conflict: VaultWriteConflict 标 vault_conflict 或 quarantined
    running --> failed: VaultWriteCommandError 标 invalid_command
    running --> running: 进程崩溃/失租/未知 I/O 异常保留日志待恢复
    succeeded --> [*]
    conflict --> [*]
    failed --> [*]
```

---

## 第 3 节 核心源码逐段精读

### 3.1 SQLite 持久队列：WAL 模式、数据库级不变量与幂等入队

**源码位置**：[vault_write_queue.py:L189-L262](../../paperpilot/src/research/vault_write_queue.py#L189-L262)（建表与约束）、[vault_write_queue.py:L634-L726](../../paperpilot/src/research/vault_write_queue.py#L634-L726)（`enqueue()`）

**核心骨架**：
```python
# vault_write_queue.py:L196-L246 WAL 与核心约束
connection.execute("PRAGMA foreign_keys = ON")
connection.execute(f"PRAGMA busy_timeout = {self.busy_timeout_ms}")  # 默认 5000ms
connection.execute("PRAGMA journal_mode = WAL")
# vault_write_jobs: PRIMARY KEY(vault_scope, job_id), UNIQUE(vault_scope, idempotency_key)
#   CHECK ((status IN ('queued','running') AND command_blob IS NOT NULL)
#       OR (status IN ('succeeded','conflict','failed') AND command_blob IS NULL))
#   CHECK ((lease_owner IS NULL AND lease_generation IS NULL AND lease_until IS NULL)
#       OR (lease_owner IS NOT NULL AND lease_generation IS NOT NULL AND lease_until IS NOT NULL))

# vault_write_queue.py:L654-L684 enqueue() 幂等校验核心
if hashlib.sha256(blob).hexdigest() != digest:
    raise ValueError("command_hash does not match command_blob")
connection.execute("BEGIN IMMEDIATE")
existing = connection.execute(
    "SELECT * FROM vault_write_jobs WHERE vault_scope = ? AND idempotency_key = ?",
    (self.vault_scope, key),
).fetchone()
if existing is not None:
    job = self._job(existing)
    if (job.job_id, job.operation_type, job.memory_id, job.origin_thread_id, job.command_hash) != (
        identity, operation, memory, origin, digest
    ):
        raise ValueError("Vault write idempotency key collision")
    connection.commit()
    return job
```

**逐行拆解**：
1. **`vault_scope` 隔离**：由 [runtime.py:L556-L559](../../paperpilot/src/research/runtime.py#L556-L559) 对 `os.path.normcase(str(root.resolve()))` 做 SHA-256 生成 `vault-<hex>`，使多个 Vault 共用同一 SQLite 文件时互不干扰。
2. **双 `CHECK` 约束兜底**：在 SQLite 引擎层强制「非终态必带 `command_blob`，终态必清空 `command_blob`」，且租约三元组要么全空要么全满。哪怕上层代码出错试图给终态保留大体积正文，数据库也会直接拒绝提交。
3. **`BEGIN IMMEDIATE` 抢写锁**：`enqueue()` 先读再插，如果用默认的 `DEFERRED` 事务，两个并发进程同时读到 `existing is None` 再同时尝试升级写锁会直接触发 `SQLITE_BUSY` 死锁（不等待 `busy_timeout`）。`BEGIN IMMEDIATE` 在事务开头直接申请 RESERVED 锁，配合 5000ms `busy_timeout` 串行化入队检查。
4. **五元组精确碰撞检测**：命中已有 `idempotency_key` 时，核对 `(job_id, operation_type, memory_id, origin_thread_id, command_hash)`。完全一致则直接返回原行（包括终态 receipt），任何字段不同则显式抛 `ValueError("Vault write idempotency key collision")` 防止静默错复用。

**设计意图与边界**：
- **源码事实**：`command_blob` 上限 64 MiB，终态 `result_json` 上限 64 KiB（[L52-L53](../../paperpilot/src/research/vault_write_queue.py#L52-L53)）；队列层把 `command_blob` 视为不透明字节，只校验其 SHA-256。
- **边界**：当同一业务请求在重放时包含不同时间戳导致 `command_hash` 变化时，`enqueue()` 会报 collision，由上层 [VaultWriteService._existing_for_plan()](../../paperpilot/src/research/vault_write_service.py#L459-L489) 再按不含时间戳的 `request_hash` 做二级幂等比对；且已进入 `conflict` / `failed` 终态的记录会被原样返回报错，不会误判为成功复用。

---

### 3.2 租约抢占、单调递增围栏号与 `run_fenced` 写事务门禁

**源码位置**：[vault_write_queue.py:L776-L883](../../paperpilot/src/research/vault_write_queue.py#L776-L883)（租约生命周期）、[vault_write_queue.py:L891-L976](../../paperpilot/src/research/vault_write_queue.py#L891-L976)（双租约围栏校验与 `run_fenced()`）

**核心骨架**：
```python
# vault_write_queue.py:L789-L803 claim_writer() 原子递增 generation
connection.execute("BEGIN IMMEDIATE")
cursor = connection.execute(
    """
    UPDATE vault_writer_lease
    SET lease_owner = ?, lease_generation = lease_generation + 1, lease_until = ?
    WHERE vault_scope = ? AND (lease_owner IS NULL OR lease_until <= ?)
    """,
    (writer, current + duration, self.vault_scope, current),
)
if cursor.rowcount != 1:
    connection.commit()
    return None

# vault_write_queue.py:L868-L878 release_writer() 释放时保留 generation 不归零
UPDATE vault_writer_lease
SET lease_owner = NULL, lease_until = NULL
WHERE vault_scope = ? AND lease_owner = ? AND lease_generation = ?

# vault_write_queue.py:L951-L976 run_fenced() 持有 SQLite 写锁执行单步 FS 操作
def run_fenced(self, job_id: str, lease: VaultWriterLease, action: Callable[[], _T], *, now: float | None = None) -> _T:
    with self._lock:
        connection = self._connect()
        try:
            connection.execute("BEGIN IMMEDIATE")
            self._assert_fence_connection(connection, lease, job_id=identity, now=current)
            result = action()
            connection.commit()
            return result
        except Exception:
            connection.rollback()
            raise
```

**逐行拆解**：
1. **单调递增围栏号**：每次 `claim_writer()` 成功抢占（无论原租约为空还是已过期 `lease_until <= current`），都在 SQLite 原地执行 `lease_generation = lease_generation + 1`。而在 `release_writer()` 时只清空 `lease_owner` 和 `lease_until`，**绝不重置 `lease_generation`**，确保历史任期号永不复用。
2. **双租约围栏 `_assert_fence_connection()`（[L891-L928](../../paperpilot/src/research/vault_write_queue.py#L891-L928)）**：既验全局 `vault_writer_lease` 的 `(owner, generation, lease_until >= now)`，又验当前 `job_id` 行处于 `status == 'running'` 且绑定了相同的 `(owner, generation)` 且未过期。
3. **`run_fenced()` 序列化 FS 关键步**：[VaultWriter._fenced()](../../paperpilot/src/research/vault_writer.py#L777-L792) 每次落盘前先 `renew_job()`，再调用 `run_fenced()`。由于 `run_fenced()` 在 `BEGIN IMMEDIATE` 事务内校验围栏并直接执行 `action()`，**在 `action()` 执行期间，SQLite 的 RESERVED 写锁会挡住其他进程执行 `claim_writer()`**——即使墙钟在 `action()` 内部走过 `lease_until`，其他进程也必须等当前单步文件系统调用结束提交（或进程崩溃释放文件锁）后才能篡位！

**设计意图与边界**：
- **源码事实**：`claim_next()`（[L994-L1007](../../paperpilot/src/research/vault_write_queue.py#L994-L1007)）强制单 `vault_scope` 至多允许 **1 条** `status = 'running'` 的 job；若检测到 `> 1` 条直接抛出异常停止推进；若有遗留 `running` job，必须优先接管它并覆盖写入新任 `lease_generation`，然后才允许按 `(created_at, job_id)` FIFO 取 `queued` 任务。
- **工程推断与边界**：租约过期判断基于跨进程共享的墙钟 `time.time()`（[L784](../../paperpilot/src/research/vault_write_queue.py#L784)），不具备单调时钟抗跳变能力——若宿主机 NTP 大幅向前校时，健康租约可能提前看似过期，需要依赖下一轮 `run_fenced` 的 `generation` 围栏报错退出；且 `action()` 若因慢磁盘阻塞超过其他进程的 `busy_timeout`（5s），等待方会遇到 `sqlite3.OperationalError: database is locked` 并走重试或报错路径。

---

### 3.3 心跳双续租、按需自驱动与研究发布写前串行化

**源码位置**：[vault_write_service.py:L53-L115](../../paperpilot/src/research/vault_write_service.py#L53-L115)（`_WriterHeartbeat`）、[L395-L431](../../paperpilot/src/research/vault_write_service.py#L395-L431)（`_await_terminal()`）、[L505-L565](../../paperpilot/src/research/vault_write_service.py#L505-L565)（`_submit_research_plan()`）

**核心骨架**：
```python
# vault_write_service.py:L73-L101 _WriterHeartbeat._run()
def _run(self) -> None:
    interval = max(0.01, min(5.0, self.lease_seconds / 3.0))  # 默认 60s -> 每 5s 续一次
    while not self.stop.wait(interval):
        try:
            if self.queue.renew_writer(self.lease, lease_seconds=self.lease_seconds) is None:
                self.lost.set(); return
            running = self.queue.list(status="running")
            if len(running) > 1:
                self.lost.set(); return
            if len(running) == 1 and self.queue.renew_job(
                running[0].job_id, self.lease, lease_seconds=self.lease_seconds
            ) is None:
                current = self.queue.get(running[0].job_id)
                if current is None or not current.terminal:
                    self.lost.set(); return
        except Exception:
            self.lost.set(); return

# vault_write_service.py:L519-L565 _submit_research_plan() 先持租排空再规划 Home.md
while True:
    lease = self._claim_writer()
    if lease is None:
        if time.monotonic() >= deadline: raise TimeoutError("Vault Writer planning lease timed out")
        time.sleep(self.coordination_interval_seconds); continue
    try:
        pending = tuple(job.job_id for job in self.queue.list() if not job.terminal)
        if pending: self._drive_as_writer(lease, job_ids=pending, deadline=deadline)
        plan = plan_factory()  # 读取的 Home.md 反映所有先前已入队变更
        lease = self.queue.renew_writer(lease, lease_seconds=self.lease_seconds)
        job = self.queue.enqueue(**plan.enqueue_kwargs())
        if not job.terminal: self._drive_as_writer(lease, job_ids=(job.job_id,), deadline=deadline)
        return self._successful_result(self.queue.get(job.job_id))
    finally:
        self.queue.release_writer(lease)
```

**逐行拆解**：
1. **后台守护心跳线程**：大文件（如 PDF 附件导入）同步刷盘期间主线程阻塞在 I/O 上，`_WriterHeartbeat` 每 `min(5.0, lease_seconds / 3)` 秒同时为全局 Writer 租约和唯一 `running` job 续期。一旦续期返回 `None`（且 job 并非已正常进入终态）或抛出异常，立即置位 `self.lost`；主线程在每个 job 前后调 `heartbeat.verify()`（[L330, L337](../../paperpilot/src/research/vault_write_service.py#L330-L337)）主动中止。
2. **有限前缀快照防饿死**：`_await_terminal()` 在驱动前先调 [_target_prefix_snapshot()](../../paperpilot/src/research/vault_write_service.py#L368-L393)，把「唯一的遗留 `running` 任务 + 排在自己之前的 `queued` 任务 + 自己」冻结为有限集合 `job_ids`，屏蔽随后并发涌入的新请求，防止单个调用者替整个系统打工到超时。
3. **`_submit_research_plan()` 化解 `Home.md` 伪冲突**：如果进程 A、B 同时完成不同主题的深度研究，各自先读取同一份旧 `Home.md` 构造 `expected_home_hash` 再入队，后执行者必然触发 `VaultWriteConflict`。`_submit_research_plan()` 改用「先抢全局租约 → 排空历史非终态队列 → 再读取最新 `Home.md` 调 `plan_factory()` → 入队并原地提交」，显著降低内部多进程间的乐观锁假冲突率。

**设计意图与边界**：
- **源码事实**：`persist_tool_artifact()`（[L651-L692](../../paperpilot/src/research/vault_write_service.py#L651-L692)）和 `replace_report()`（[L694-L755](../../paperpilot/src/research/vault_write_service.py#L694-L755)）在 Writer 返回成功后还会执行 **post-write 读回字节校验**，确保落盘文件在返回给上游（如裁剪 Working Context）前未被外部篡改或删除。
- **边界**：`_submit_research_plan()` 只串行化 PaperPilot 内部进程；若 Obsidian 外部用户在 `plan_factory()` 到 `_publish_file_bundle()` 之间修改了 `Home.md`，仍会由下层哈希乐观锁和原子交换正确捕获为 `MemoryWriteConflictError`。

---

### 3.4 同卷落盘原语与反 TOCTOU 原子交换 / 隔离回滚

**源码位置**：[vault_writer.py:L594-L685](../../paperpilot/src/research/vault_writer.py#L594-L685)（`_write_durable` / `_rename_no_replace`）、[vault_writer.py:L1318-L1375](../../paperpilot/src/research/vault_writer.py#L1318-L1375)（`_settle_replace_intent`）、[vault_writer.py:L1467-L1534](../../paperpilot/src/research/vault_writer.py#L1467-L1534)（`_settle_remove_intent`）、[memory.py:L150-L215](../../paperpilot/src/research/memory.py#L150-L215)（`_atomic_exchange` / `_windows_replace_file`）

**核心骨架**：
```python
# vault_writer.py:L609-L628 单文件持久写入原语
def _write_durable(path: Path, content: bytes) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with tempfile.NamedTemporaryFile(mode="wb", delete=False, dir=path.parent, ...) as h:
        h.write(content); h.flush(); os.fsync(h.fileno()); temporary = h.name
    os.replace(temporary, path)       # 同目录原子替换目录项
    _fsync_directory(path.parent)     # POSIX 刷父目录元数据

# vault_writer.py:L1338-L1375 反 TOCTOU 替换（先持久化 replace/<idx>.json intent）
if canonical_hash == expected_hash and publish_hash == new_hash and (displaced == publish or displaced_hash is None):
    if os.name == "nt":
        _windows_replace_file(target, publish, displaced)  # kernel32.ReplaceFileW
    else:
        _atomic_exchange(target, publish)                  # Linux renameat2(EXCHANGE) / macOS renamex_np(SWAP)
    canonical_hash, displaced_hash = _read_hash(target), _read_hash(displaced)
if displaced_hash == expected_hash:                        # 实证交换瞬间无外部编辑
    self._remove_replace_artifact(displaced); self._remove_replace_artifact(intent_path)
    _fsync_directory(target.parent); return
# 交换瞬间被外部修改：用户字节保全在 displaced 中，写 phase="restore" intent 原子换回
restoring = {**intent, "attempt": 0, "desired": ..., "desired_hash": displaced_hash, "phase": "restore"}
self._write_replace_intent(intent_path, restoring)
self._restore_displaced_from_intent(job_root, intent_path, restoring, target)

# vault_writer.py:L1479-L1513 新增文件回滚（先 quarantine 移出再验哈希，拒绝直接 unlink）
if intent["phase"] == "move":
    _rename_no_replace(target, artifact)                   # 移入 remove/<idx>.moved
    if _read_hash(artifact) == new_hash:
        self._remove_replace_artifact(artifact); self._remove_replace_artifact(intent_path)
        if _read_hash(target) is not None:
            raise VaultWriteConflict("external content appeared after atomic rollback removal")
        return
    # 若已被用户改写，写入 phase="restore" intent 并用 _rename_no_replace 移回原路径
```

**逐行拆解**：
1. **三类目标发布原语精准匹配场景**：
   - **新增文件（`observed_hash is None`）**：[_publish_addition()](../../paperpilot/src/research/vault_writer.py#L1143-L1165) 用 `os.link(stage, target)` 创建同卷硬链接——目标一旦已存在即抛 `FileExistsError`，天然 no-clobber，绝不覆盖外部同时新建的文件。
   - **修改已有文件（`expected_mode == "hash"`）**：[_publish_replace()](../../paperpilot/src/research/vault_writer.py#L1586-L1628) 不用会销毁旧内容的 `os.replace`，而是先持久化 `replace/<idx>.json` 意图日志，再调用 `_atomic_exchange`（Linux `renameat2(..., RENAME_EXCHANGE=2)` / macOS `renamex_np(..., RENAME_SWAP=2)`）或 Windows `ReplaceFileW`。这样被换出的原文件内容完整落入 `displaced` 路径；随后对 `displaced` 算 SHA-256——**若不等于 `expected_hash`，说明交换瞬间存在并发外部编辑**，立即写 `phase="restore"` 日志把 `displaced` 原子换回 `target`（最多重试 `_MAX_RESTORE_EXCHANGES = 16` 轮，超限则保全在 `job_root/publish` 并报冲突）。
   - **回滚新增叶文件**：先持久化 `remove/<idx>.json` 意图，再用 `_rename_no_replace` 把 canonical 文件移入私有隔离区 `remove/<idx>.moved` 后才验哈希——匹配己方 `new_hash` 才删除，不匹配则通过 `phase="restore"` 移回原位，消除「检查哈希后直接 `unlink` 误删用户编辑」的 TOCTOU 漏洞。
2. **同卷与路径逃逸防护**：[_assert_same_volume()](../../paperpilot/src/research/vault_writer.py#L853-L862) 校验 `st_dev` 与 Windows 盘符一致（确保 `os.link` / `rename` 是同文件系统原子元数据操作）；[_assert_private_path()](../../paperpilot/src/research/vault_writer.py#L801-L824) 与 [_canonical()](../../paperpilot/src/research/vault_writer.py#L864-L875) 逐段 `lstat()` 拒绝符号链接及 Windows junction/reparse point（`st_file_attributes & 0x400`）。

**设计意图与边界（重要源码发现！）**：
- **源码事实（平台边界）**：检查 [vault_writer.py:L656-L685](../../paperpilot/src/research/vault_writer.py#L656-L685) 可见，`_rename_no_replace()` 目前仅实现了 Windows（`os.rename`）和 Linux（`ctypes` 调 `renameat2(..., RENAME_NOREPLACE=1)`），在 **macOS (`darwin`) 上会直接抛出 `OSError(errno.ENOTSUP, "atomic directory no-replace is unavailable")`**（尽管 [memory.py:L203-L214](../../paperpilot/src/research/memory.py#L203-L214) 为 macOS 实现了 `renamex_np(..., RENAME_SWAP=2)`，但 `_rename_no_replace` 尚未适配 macOS `renamex_np(..., RENAME_EXCL=4)`）。因此 `directory_create` 和新增叶文件回滚在当前源码中主要针对 Linux 与 Windows。
- **源码事实（Windows 目录 fsync）**：[_fsync_directory()](../../paperpilot/src/research/vault_writer.py#L594-L606) 注释说明 Windows 无便携目录 `fsync`，捕获 `OSError` 跳过；文件本身已 `fsync` 且恢复仍依赖磁盘 Marker 与哈希。

---

### 3.5 多文件分阶段发布与 `execute()` 核心状态收敛判决

**源码位置**：[vault_writer.py:L1658-L1686](../../paperpilot/src/research/vault_writer.py#L1658-L1686)（`_publish_file_bundle()`）、[vault_writer.py:L2206-L2263](../../paperpilot/src/research/vault_writer.py#L2206-L2263)（`execute()`，重点 **[L2237-L2262](../../paperpilot/src/research/vault_writer.py#L2237-L2262)**）

**核心骨架**：
```python
# vault_writer.py:L1669-L1686 _publish_file_bundle() 先叶后锚 + 前后复核
for index, target in [(i, t) for i, t in enumerate(targets) if t["path"] != anchor]:
    self._publish_file_target(job, lease, job_root, target, index)
for target in targets:
    if target["path"] != anchor and _read_hash(self._canonical(str(target["path"]))) != target["content_hash"]:
        raise VaultWriteConflict("non-anchor target changed before linearization")
self._publish_file_target(job, lease, job_root, anchor_item[1], anchor_item[0])  # 线性化点
self._verify_file_bundle_new(manifest)
self._write_marker(lease, job.job_id, job_root, "LINEARIZED", manifest_hash)
self._verify_file_bundle_new(manifest)

# vault_writer.py:L2218-L2262 execute() 崩溃恢复与冲突/完成总控判决
job_root, manifest, manifest_hash = self._prepare(job, lease, command)
self._recover_remove_intents(job, lease, job_root, manifest)
self._recover_replace_intents(job, lease, job_root, manifest)
state = self._anchor_state(manifest)                                       # L2237: 'old' | 'new' | 'foreign'
linearized = self._validate_marker(job_root, "LINEARIZED", manifest_hash)  # L2238
if state == "foreign":
    if command.publish == "file_bundle" and not linearized:
        self._rollback_file_bundle(job, lease, job_root, manifest)
    raise VaultWriteConflict("writer anchor contains third-party bytes")
if state == "old" and linearized:
    raise VaultWriteConflict("linearized marker exists but anchor is old")
if state == "old":
    if command.publish == "file_bundle":
        self._rollback_file_bundle(job, lease, job_root, manifest)         # 先净场再重发
        self._publish_file_bundle(job, lease, job_root, manifest, manifest_hash)
    else:
        self._publish_directory(job, lease, job_root, manifest, manifest_hash)
else:                                                                      # state == "new" (已过线性化点)
    if command.publish == "file_bundle": self._verify_file_bundle_new(manifest)  # 不自动补回外部删除
    if not linearized: self._write_marker(lease, job.job_id, job_root, "LINEARIZED", manifest_hash)
    if command.publish == "file_bundle": self._verify_file_bundle_new(manifest)
(self._verify_file_bundle_new if command.publish == "file_bundle" else self._verify_directory_new)(manifest)
return self._complete(job, lease, command, job_root, manifest_hash)
```

**逐行拆解**：
1. **先结算底层单步 Intent（L2219-L2220）**：在判断整体 bundle 状态前，先执行 `_recover_remove_intents` 和 `_recover_replace_intents`，确保上次崩溃卡在单文件 swap 或 quarantine move 半途的状态先落定。
2. **以 `anchor` 磁盘实态 + `LINEARIZED` Marker 构成 2×3 判决矩阵（L2237-L2257）**：
   - `state == "foreign"`：anchor 被外部第三方篡改。未过线性化点则回滚己方叶文件后报冲突；已过线性化点则禁止回滚、直接报冲突，防止覆盖用户提交后的新编辑。
   - `state == "old" and linearized`：曾标记已线性化但 anchor 退回旧值（说明外部回退了文件），拒绝重覆盖，报冲突。
   - `state == "old" and not linearized`：上次未发布 anchor（或全新执行）。对 `file_bundle` 先调用 `_rollback_file_bundle` 清理可能残留的部分叶文件（若有外部改动则立刻抛冲突停手），再从干净旧态执行 `_publish_file_bundle`。
   - `state == "new"`：上次已发布 anchor，但在写 `LINEARIZED` 或写 DB `succeeded` 前崩溃。进入 **前推收尾（Roll-Forward Verification）**，补写缺失的 `LINEARIZED` marker。
3. **成功前强制全量复核（L2253, L2257, L2259）**：[_verify_file_bundle_new()](../../paperpilot/src/research/vault_writer.py#L1893-L1901) 逐个计算 manifest 中**所有目标文件**的真实磁盘哈希。哪怕 anchor 已是最新，只要任意一个叶文件在崩溃窗口被外部删除或修改，函数直接抛 `VaultWriteConflict`，**绝不自动补回、不覆盖、不误报成功**（对应 [engineering-review.md](../engineering-review.md#L15) 重点核查项）。
4. **不同操作类型的 Anchor 契约（[vault_writer.py:L213-L228](../../paperpilot/src/research/vault_writer.py#L213-L228)、[memory_write_plans.py:L542, L647, L696](../../paperpilot/src/research/memory_write_plans.py#L542)）**：
   - `memory_note` / `memory_import`：anchor 是 `Home.md`；
   - `research_bundle` / `report_review`：anchor 是 `reports/<report_id>.md`（注意：`research_bundle` 中 `Home.md` 是作为非 anchor 目标与 `sources/`、`evidence/` 一起先发布的，崩溃回滚时靠 `backup/` 恢复 `Home.md`）；
   - `wiki_page`：anchor 是 `wiki/Index.md`；
   - `create_memory` / `legacy_copy`：走 `directory_create`，先在私有 `tree/` 装配完整目录树并写 `TREE_READY`，最后用一次 `_rename_no_replace(tree, anchor)` 原子发布整个目录。

---

### 3.6 冲突隔离收敛与启动有限快照恢复

**源码位置**：[vault_write_service.py:L875-L929](../../paperpilot/src/research/vault_write_service.py#L875-L929)（`startup_recover_and_drain()`）、[vault_writer.py:L2264-L2360](../../paperpilot/src/research/vault_writer.py#L2264-L2360)（冲突回滚与隔离）、[vault_writer.py:L2401-L2488](../../paperpilot/src/research/vault_writer.py#L2401-L2488)（`recover()`）

**核心骨架**：
```python
# vault_write_service.py:L889-L923 启动阻塞恢复：冻结入场有限集合
initial_ids = tuple(job.job_id for job in self.queue.list() if not job.terminal)
while True:
    lease = self._claim_writer()
    if lease is None:
        time.sleep(...); continue
    try:
        completed.extend(self._drive_as_writer(lease, job_ids=initial_ids, deadline=deadline))
        if any(not self.queue.get(jid).terminal for jid in initial_ids):
            raise RuntimeError("startup Vault write jobs did not reach terminal state")
        return tuple(completed)
    finally:
        self.queue.release_writer(lease)

# vault_writer.py:L2264-L2277 _finish_conflict() 决定清理还是 quarantine 保留
def _finish_conflict(self, job: VaultWriteJob, lease: VaultWriterLease) -> VaultWriteJob:
    discard_private = self._rollback_before_terminal_conflict(job, lease)
    error_code = "vault_conflict" if discard_private else "vault_conflict_quarantined"
    terminal = self.queue.conflict(job.job_id, lease, error_code=error_code)
    if discard_private: self._cleanup_terminal_private(self._job_root(job.job_id), lease)
    return terminal

# vault_writer.py:L2427-L2459 recover() 扫描私有日志目录与异常分类
for job_root in job_roots:
    job = self.queue.get(job_root.name)
    if job is None and self._orphan_has_published_anchor(job_root) is False:
        self.queue.assert_fence(lease); self._remove_private_tree(job_root); continue
    if job is not None and job.status == "succeeded":
        self._cleanup_terminal(job_root, job, lease); continue
    # claim_next -> execute(): VaultWriteConflict / VaultWriteCommandError 转终态；
    # 未知 OSError/RuntimeError 不吞掉：保留 running 与完整 command_blob/journal 待后续租约恢复！
```

**逐行拆解**：
1. **启动收敛防无限阻塞**：[runtime.py:L1654](../../paperpilot/src/research/runtime.py#L1654) 在服务启动打开前调用 `await asyncio.to_thread(runtime.vault_write_service.startup_recover)`。它只冻结启动瞬间的 `initial_ids`，不被新涌入的在线写请求无限拖延启动。
2. **严格区分确定性冲突 vs 瞬时基础设施故障**：
   - `VaultWriteConflict`（外部编辑碰撞）与 `VaultWriteCommandError`（非法命令）属于确定性终态错误，推进到 `conflict`/`failed` 并清空 `command_blob`；若 `_rollback_before_terminal_conflict()` 发现仍有未解 `remove`/`replace` 隔离工件或已过 `LINEARIZED` 无法安全清理，则标记 `vault_conflict_quarantined` 并保留私有目录供人工核查。
   - 未知 `OSError`（如磁盘满、临时权限错误、失租 `RuntimeError`）**故意不写入终态**，保留 `running`、`command_blob` 和私有 journal，等待磁盘恢复后由下一代租约接续恢复。

---

## 第 4 节 关联底层原理与组件从 0 讲起

这一节把源码背后的 6 个底层机制抽丝剥茧，直接衔接大厂后端面试高频八股：

### 4.1 SQLite WAL 模式、`BEGIN IMMEDIATE` 与进程级写锁
- **传统 Rollback Journal vs WAL（Write-Ahead Logging）**：传统模式下写事务需先把旧页拷贝进 rollback journal，再直接改主库文件，导致「读会阻塞写、写会阻塞读」。开启 `PRAGMA journal_mode = WAL` 后，修改先追加写入 `-wal` 日志文件，读者只需读取主库 + 截至其读快照位置的 `-wal` 帧，实现 **读写并发不互相阻塞**（类似 MySQL InnoDB 的 Redo Log + MVCC 快照思想）。
- **单写者约束与 `BEGIN IMMEDIATE`**：SQLite 即便在 WAL 模式下，**同一时刻全库仍只允许一个写事务**。默认 `BEGIN DEFERRED` 在执行 `SELECT` 时只拿读锁，后续执行 `INSERT/UPDATE` 才尝试升级写锁；若两个进程同时持有读锁并试图升级，SQLite 为破除死锁会立刻让其中一方失败返回 `SQLITE_BUSY`（且忽略 `busy_timeout`）。PaperPilot 在所有写路径统一显式 `BEGIN IMMEDIATE`，事务伊始便排队拿写锁，规避锁升级冲突。

### 4.2 租约（Lease）+ 单调递增围栏号（Fencing Token）
这是 Martin Kleppmann 在《DDIA》中剖析分布式锁经典脑裂问题的标准解法（也是 EchoFrame EF-4 分片合并租约的同类架构模式）：
1. **仅有 TTL 租约为何不够？** 设想 Writer-1 拿到租约（60s）准备落盘，此时发生操作系统调度饿死或长 GC 暂停 70 秒；第 60 秒时 Writer-2 见租约过期合法接管并开始写盘；第 70 秒 Writer-1 苏醒，它仍以为自己持有有效锁，于是继续把旧数据覆盖写进 Vault！
2. **Fencing Token 如何破局？** 协调者（SQLite `vault_writer_lease`）在每次发租时原子递增 `lease_generation`（1 → 2 → 3……且释放不归零）。存储/执行门禁（`run_fenced()`）在真正落盘前必须在写事务里核对请求携带的 `generation` 是否等于当前最新代际。Writer-1 苏醒后携带 `gen=1` 进入 `run_fenced()` 时，看到表内已是 `gen=2`，立即被拦截退出。

### 4.3 文件系统持久化三板斧：临时文件 + `fsync` + `os.replace`
直接 `open(path, "w").write(data)` 存在两大致命缺陷：写入中途断电会留下截断的半成品文件；进程可见数据还停留在操作系统 Page Cache 里并未落到磁盘介质。
- **标准单文件原子写链路**（即 `_write_durable()`）：
  1. 在**同目录（同文件系统）**创建隐藏临时文件 `.foo.tmp` 并写入完整字节；
  2. `flush()`（刷 Python 用户态缓冲到内核 Page Cache）+ `os.fsync(fd)`（强制将文件数据块与 inode 元数据落盘）；
  3. `os.replace(tmp, target)`（POSIX `rename(2)` 系统调用在同文件系统内原子切换目录项指针，读者要么看到完整旧文件，要么看到完整新文件，不会看到半写内容）；
  4. `_fsync_directory(parent)`（POSIX 规范要求对父目录 `fsync`，否则断电后新目录项的元数据可能丢失导致文件回滚到旧链接或消失）。
- **同卷约束的原因**：跨挂载点/分区（`st_dev` 不同）的 `rename` 或 `os.link` 无法通过修改目录项完成，操作系统会直接报 `EXDEV (Invalid cross-device link)`。这就是私有目录 `.paperpilot-writer` 建在 Vault 内部 `Memories/` 下并显式做 `_assert_same_volume()` 检查的根本原因。

### 4.4 文件哈希乐观锁与反 TOCTOU 原子交换
数据库里有 `UPDATE t SET v = new WHERE id = 1 AND v = old`（CAS 乐观锁），但普通 POSIX/NTFS 文件系统**没有**「仅当文件内容哈希等于 H 时才覆盖」的内核系统调用。
- **Check-Then-Act 的 TOCTOU 漏洞**：应用层 `if sha256(f) == H: os.replace(new, f)` 在两步之间会被外部编辑器插入写入，导致覆盖丢失。
- **PaperPilot 的系统级解法**：利用内核原生**双路径原子交换**（Linux `renameat2(RENAME_EXCHANGE)`、macOS `renamex_np(RENAME_SWAP)`、Windows `ReplaceFileW`）。替换动作不是销毁旧文件，而是把「旧目标文件」与「待发布文件」原子对调；对调后旧文件的真实字节落入私有路径 `displaced`，再用 SHA-256 事后审计 `displaced` 是否等于预期旧哈希。若不等，就说明有人在窗口内改过文件——立刻把 `displaced` 原子换回并上抛冲突！这相当于用「**原子交换 + 事后校验 + 可恢复补偿**」在普通文件系统上模拟出了无损 CAS。

### 4.5 两级幂等键与 Staging/Journal 状态机
- **第一级（队列物理幂等）**：`UNIQUE(vault_scope, idempotency_key)` + `command_hash`。如 `research-bundle:{memory_id}:{root_thread_id}` 或 `tool-artifact:{thread_scope}:{artifact_id}`，重复投递相同命令直接复用队列记录，不重复落盘。
- **第二级（服务语义幂等）**：像 `create_memory`、`research_bundle` 这类操作若重试时带有新的 `created_at` 时间戳，会导致 `command_blob` 字节不同、`command_hash` 变化。`VaultWriteService` 计算剥离时间戳的 `request_hash`（存入 `result_json` 与 `input_hashes["request"]`），在 `_existing_for_plan()` 中辨别是「同语义重试（安全复用）」还是「恶意/错误复用同 Key 写不同内容（拒绝报错）」。

### 4.6 必考辨析：三层一致性边界（严禁混为一谈！）

依据 [S2_SINGLE_VAULT_WRITER.md:L58-L70](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L70) 与 [engineering-review.md](../engineering-review.md#L15)，面试时必须主动把以下三层概念清晰切分：

| 层次 | 保障机制 | 实际能保证什么 | 不能保证什么（真实边界） |
| :--- | :--- | :--- | :--- |
| **1. 单文件原子操作** | `_write_durable` (`fsync` + `os.replace`)、`os.link` no-clobber、`_atomic_exchange` / `ReplaceFileW` | 单个文件要么是完整旧字节、要么是完整新字节；不出现半截损坏文件；同卷原子交换可捕获 TOCTOU 外部编辑 | 无法把多个分散路径的更新合并成一次内核原子操作 |
| **2. 多文件发布与崩溃恢复** | SQLite 队列 + `stage/backup/manifest` + `PREPARED / LINEARIZED / COMPLETED` Marker + `execute()` 收敛 | 进程崩溃后，启动恢复（或后续 Writer）能按 `anchor` 与全量哈希复核，把整个 bundle 收敛到完整旧态、完整新态、保留外部编辑的 `conflict` 或待重试非终态 | 仅限于同卷文件系统；若底层 I/O 持续损坏或 `quarantine` 存在未决外部文件，需人工核对；`directory_create` 的 `_rename_no_replace` 当前仅支持 Linux/Windows |
| **3. 外部读者可见性** | `file_bundle` 以 `Home.md` / `report` / `wiki/Index.md` 为最后发布的线性化点（anchor） | 在 anchor 发布前，通过入口文件（`Home.md` / `Index.md`）导航的读者看不到新条目；崩溃后启动恢复会清理/回滚未发布叶文件 | **在叶文件已发布、anchor 尚未发布的窗口内被强杀（或正在执行时），Obsidian 全局全文搜索或直接目录扫描可能短暂看到尚未被 anchor 引用的部分叶文件**（`research_bundle` 的非 anchor 目标还包括 `Home.md`） |

---

## 第 5 节 设计取舍与故障推演矩阵

### 5.1 核心设计取舍（Trade-off）

1. **为什么不用「目录级间接指针（如版本目录 + 切换符号链接）」来消除外部搜索的叶文件窗口？**
   - **源码依据**：[S2_SINGLE_VAULT_WRITER.md:L60](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L60)。
   - **取舍**：PaperPilot 的核心产品定位是与 Obsidian 零适配兼容的直观 Markdown 目录结构（`Memories/M-.../reports/...`）。引入版本子目录或 symlink 切换会破坏 Obsidian 直观路径、WikiLink 稳定性以及跨平台链接安全策略，因此团队有意接受「恢复前短暂搜索可见叶文件」的窗口，换取直观目录与简单可靠的启动回滚。
2. **为什么不独立部署常驻 Writer 后台进程，而是让 Worker 按需抢租自驱动？**
   - **取舍**：本地个人研究工具需控制运维复杂度（免独立守护进程保活、免额外 IPC 协议）。按需抢租让 CLI、Web 服务、测试进程共享同一套基于 SQLite 的轻量协调机制；代价是高并发下未抢到租约的进程需做 `0.1s` 级别短轮询等待（而非事件唤醒推送）。
3. **为什么终态清空 `command_blob` 且不建 Dead-Letter 运维平台？**
   - **源码依据**：[S2_SINGLE_VAULT_WRITER.md:L21, L62](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L21)。
   - **取舍**：单条命令可能携带数十 MB 的 PDF/附件字节，终态及时清空可防止 SQLite 控制面无限膨胀，避免把控制面异化成第二份知识库；无法安全自动删除的外部冲突文件留在 `.paperpilot-writer/jobs/<job_id>/` 下由用户人工核对即可，避免过度工程化。

### 5.2 5 场景宕机推演矩阵（L4 面试核心）

| 故障时点 | 用户可见结果（含 Obsidian / API） | 持久化状态（SQLite + 磁盘） | 恢复 / 重试动作 | 残留风险与边界 |
| :--- | :--- | :--- | :--- | :--- |
| **场景 1：`PREPARED` Marker 写入前强杀**（写完部分 `stage/` 或 `backup/` 时 `SIGKILL`） | API 断连/报错；Vault 正式目录尚未改动，Obsidian 看到完整旧状态 | SQLite 中 job 仍为 `running`（`command_blob` 完整）；私有目录 `job_root` 缺 `PREPARED` | 重启调用 `startup_recover`（或租约过期后其他 Worker 接管）→ `claim_next` 优先接管该 `running` job → `_prepare()` 见无 `PREPARED`，删掉残缺 `job_root` 重新 stage 并正常推进 | 若 `SIGKILL` 发生在 `job_root` 已建但尚未提交 `enqueue`（仅极端手工/孤儿场景），由 `recover()` 核对 `_orphan_has_published_anchor` 为 `False` 后清理 |
| **场景 2：叶文件已发布部分、Anchor 发布前强杀**（`before_anchor` 宕机） | API 断连；**恢复前窗口内，Obsidian 全局搜索可能短暂看到尚未被 anchor 引用的新叶文件**（`research_bundle` 甚至可能看到已改写的 `Home.md` 指向尚未生成的报告） | SQLite 中 job 为 `running`；磁盘有 `PREPARED` 无 `LINEARIZED`；部分叶文件已写入 Vault，anchor 仍为旧值 | 恢复时 `execute()` 见 `state == "old"` 且无 `LINEARIZED` → 先调 `_rollback_file_bundle()`：新增叶文件先移入 `remove/*.moved` quarantine 验哈希后删除，被改文件从 `backup/` 原子换回旧值 → 回到干净旧态后重新执行 `_publish_file_bundle()` | 恢复前存在短暂的外部搜索可见窗口；若恢复前用户在 Obsidian 修改了已暴露的叶文件，quarantine 验哈希不符会将用户改动移回原位并转 `conflict` / `vault_conflict_quarantined` |
| **场景 3：Replace 原子交换后、Intent 清理前强杀，且交换瞬间恰遇 Obsidian 外部编辑**（`after_replace_exchange` 宕机） | 崩溃瞬间磁盘上 `target` 短暂显示 Writer 写入的新内容，但用户刚保存的字节安全留在私有 `displaced` 路径中未丢失 | SQLite 中 job 为 `running`；私有 `replace/<idx>.json` 仍在（`phase="exchange"`），`displaced` 存有被换出的用户编辑字节 | 恢复启动进入 `execute()` 时优先调 `_recover_replace_intents()` → 发现 `displaced_hash != expected_hash` → 持久化 `phase="restore"` intent → 调 `_restore_displaced_from_intent()` 把用户字节原子换回 `target` 并抛 `VaultWriteConflict` → 其余己方叶文件回滚，队列记 `conflict` | 若外部进程持续高频改写 `target` 超过 `_MAX_RESTORE_EXCHANGES`（16 次），停止交换并把最新内容保全在 `job_root/publish` 中报 `vault_conflict_quarantined`，需人工合并 |
| **场景 4：Anchor 已发布、SQLite `complete()` 前强杀**（`after_anchor` / `after_linearized` 宕机，分两种子情况） | ① **无外部干预**：Vault 已是完整新内容，API 需等待或重试查收据；② **恢复前用户外部删除/修改了某个叶文件**：Vault 保留用户的删除/修改，不自动补回 | SQLite 中 job 仍为 `running`；磁盘 anchor 为 `new`，`LINEARIZED` 可能已写或未写 | 恢复时 `execute()` 见 `state == "new"` → 进入前推分支调用 `_verify_file_bundle_new()` 逐一复核所有目标文件哈希：① 全部匹配则补写 `LINEARIZED`/`COMPLETED` 并提交 `queue.complete()` 返回成功；② 任一叶文件被外部修改或删除则立刻抛 `VaultWriteConflict`（因已过线性化点不回滚，标 `vault_conflict_quarantined`） | 场景 ② 中系统优先尊重外部用户删除/修改，不会自动补回缺失叶文件，也不误报成功；客户端需感知 `MemoryWriteConflictError` 并按业务重新确认 |
| **场景 5：SQLite `complete()` 已提交、私有 `job_root` 清理前强杀**（`after_db_success` 宕机） | Vault 与数据库均已是完整新状态；客户端重发同一 `idempotency_key` 可直接复用已保存的 `result_json` 收据 | SQLite 中 job 为 `succeeded` 且 `command_blob = NULL`；磁盘 `Memories/.paperpilot-writer/jobs/<job_id>/` 仍残留 `COMPLETED` marker 与 stage/backup | 下次启动或任意 Writer 执行 `recover()` 扫描 `private_root/jobs/` → 发现对应 job 已为 `succeeded` 且 `COMPLETED` marker 匹配 `manifest.json` → 校验当前 Writer 围栏后安全删除该私有目录 | 残留目录位于隐藏目录 `.paperpilot-writer` 内且在安全边界校验中对模型不可见，仅短暂占用磁盘空间直至下一次 `recover()` 清理 |

> [!WARNING]
> **补充并发场景（僵尸 Writer 失租脑裂）**：若 Writer-1 持有 `gen=1` 租约期间因宿主机卡顿暂停超过 `lease_seconds`（默认 60s），Writer-2 抢占租约使 `generation` 递增至 `2` 并推进写盘。Writer-1 苏醒后：
> 1. 若尚未进入下一次 `_fenced()` / `run_fenced()`，调用时在 `BEGIN IMMEDIATE` 内校验 `lease_generation == 1 != 2` 立刻抛 `RuntimeError("Vault Writer lease was lost")` 终止；
> 2. 若在进入 `run_fenced()` **内部**恰好跨越租约时间点，因 SQLite 写锁被 Writer-1 持有，Writer-2 的 `claim_writer()` 会阻塞等待（最多 `busy_timeout=5s`），直到该单步 FS 操作完成释放写锁，从而防止两个 Writer 同时执行单步文件系统变更。

---

## 第 6 节 面试表达指南

### 6.1 60 秒高质量口述稿

> “在 PaperPilot 里，知识库是以 Obsidian 可直接读写的本地 Markdown 文件作为唯一真源，一次深度研究落盘要同时写报告、证据、来源并更新 `Home.md`。早期单靠进程内锁既挡不住多进程并发覆盖，也解决不了多文件写到一半崩溃残留半成品的问题。  
> 为此，系统引入了 **SQLite WAL 持久写队列 + Single Vault Writer**。所有写操作先经 Planner 抓取预期旧哈希组装规范命令，带幂等键通过 `BEGIN IMMEDIATE` 入队；各进程按需竞争全局 Writer 租约，每次抢占原子递增 `lease_generation` 作为围栏号，后台心跳线程同步为全局租约和当前 `running` 任务续租，且每个关键落盘步骤都包在持有 SQLite 写锁的 `run_fenced` 里校验双租约。  
> 物理落盘时，Writer 先在同卷私有目录完成 staging、旧文件备份和 `manifest.json`，再分阶段发布：新增用同卷 `os.link` 保证不覆盖，更新用内核原子交换（Linux `renameat2(RENAME_EXCHANGE)` / macOS `renamex_np` / Windows `ReplaceFileW`）把旧字节无损换出并校验哈希，一旦发现交换瞬间有 Obsidian 外部编辑就按持久化的 restore intent 原子换回，防止静默覆盖。多文件 bundle 先写叶文件、最后写 anchor，崩溃重启后根据 anchor 真实哈希、`LINEARIZED` marker 和全量 manifest 复核，确定性收敛到完整旧态、完整新态或保留外部编辑的冲突态。”

### 6.2 简历一句话参考（严守个人贡献核实原则）

参考 [RESUME_TARGETS.md](../../RESUME_TARGETS.md#L34)（仅在完成 L4 验收并确认个人参与程度后选用）：
- **机制描述版**：`崩溃一致存储引擎：使用 SQLite 持久队列、单写者租约与递增围栏号协调多进程写入；多文件经同卷 Staging 与阶段 Journal 分步发布，结合文件哈希乐观锁与原子交换/隔离回滚，在崩溃恢复时收敛至完整旧态、新态或保留外部编辑的明确冲突。`

### 6.3 面试红线：绝不能过度承诺的 4 个边界

1. **禁止说「外部读者永远看不到半成品」**：必须坦承 `file_bundle` 模式下，在叶文件已发布、anchor 未发布的短暂窗口内崩溃时，Obsidian 全局搜索可能暂时看到未引用叶文件，恢复时再回滚（[S2:L58-L60](../../paperpilot/docs/S2_SINGLE_VAULT_WRITER.md#L58-L60)）。
2. **禁止做过度绝对化承诺（如“永不冲突/无死锁/永不丢数”）**：应表述为“通过 `BEGIN IMMEDIATE` 避免锁升级冲突、通过双租约与单调围栏降低脑裂覆盖风险；若底层磁盘持续故障或连续 16 次并发改写，会保留 quarantine 工件交人工核对”。
3. **禁止混淆单文件原子性与多文件事务**：文件系统不支持跨多路径 ACID 事务，PaperPilot 实现的是**基于线性化点与幂等恢复日志的崩溃收敛（Crash Consistency）**，而非关系型数据库的快照隔离。
4. **禁止忽略平台与时钟细节**：如实知晓 Windows 无便携目录 `fsync`、`_rename_no_replace` 当前源码只实现 Linux/Windows（macOS 抛 `ENOTSUP`）、以及租约过期依赖墙钟 `time.time()` 的边界。

---

## 第 7 节 分层验收自测题

### L2：源码定位与分支解释（读完代码能脱稿指认）

1. 打开 [vault_write_queue.py](../../paperpilot/src/research/vault_write_queue.py#L206-L247)，`vault_write_jobs` 表上的两条 `CHECK` 约束分别强制了什么数据库级不变量？`release_writer()`（[L862-L883](../../paperpilot/src/research/vault_write_queue.py#L862-L883)）为什么只清空 `lease_owner` 与 `lease_until` 而不清零 `lease_generation`？
2. 在 [vault_write_service.py](../../paperpilot/src/research/vault_write_service.py#L505-L565) 中，为什么 `persist_research()` 要走 `_submit_research_plan()`（先拿 Writer lease 并 drain 队列再生成 plan），而 `create_memory()` 直接走 `_submit()`？
3. 在 [vault_writer.py](../../paperpilot/src/research/vault_writer.py#L1070-L1079) 中，目标文件的三种 `expected_mode`（`absent`、`hash`、`reuse`）分别适用于哪些业务文件？分别在什么情况下触发 `VaultWriteConflict`？
4. 定位 [vault_writer.py:L2237-L2262](../../paperpilot/src/research/vault_writer.py#L2237-L2262)，逐分支解释 `state`（`old`/`new`/`foreign`）与 `linearized`（`True`/`False`）组合后各自走回滚、前推还是直接报冲突。
5. 定位 [vault_writer.py:L2452-L2459](../../paperpilot/src/research/vault_writer.py#L2452-L2459)，为什么 `recover()` 只捕获 `VaultWriteConflict` 和 `VaultWriteCommandError` 转终态，却故意放过普通 `OSError` / `RuntimeError`？

<details>
<summary>L2 参考答案要点</summary>

1. 两条 `CHECK` 约束：① 非终态（`queued`/`running`）必须有 `command_blob`，终态（`succeeded`/`conflict`/`failed`）必须清空 `command_blob`；② `lease_owner / lease_generation / lease_until` 要么全 NULL，要么全非 NULL。`release_writer()` 保留 `lease_generation` 递增不归零，防止历史任期的僵尸 Writer 拿着旧 `generation` 号撞上归零后的新租约绕过围栏。
2. `research_bundle` 需要修改共享的 `Home.md`（带 `expected_hash` 乐观锁），若两个进程并发读取同一份旧 `Home.md` 生成 plan 再入队，后者必然冲突；先拿租约并 drain 队列确保读到最新 `Home.md`。而 `create_memory` 创建的是全新隔离目录，不存在共享 `Home.md` 竞争。
3. `absent`：必须不存在，如新建笔记、首次生成的 source/evidence；存在即冲突。`hash`：必须存在且 SHA-256 严格等于 `expected_hash`，如修改 `Home.md`、替换报告；缺失或哈希不符即冲突。`reuse`：允许不存在或已存在且字节哈希与本次待写内容完全一致，如附件去重、`tool_artifact`、已存在的不可变 source/evidence；存在但内容不同则冲突。
4. `foreign`：未 `linearized` 则对 `file_bundle` 先回滚己方叶文件再报冲突，已 `linearized` 不回滚直接报冲突；`old + linearized`：外部倒退异常，直接报冲突；`old + not linearized`：对 `file_bundle` 先回滚残留叶文件再重新发布，对 `directory_create` 走目录发布；`new`：进入前推收尾，先全量 `_verify_file_bundle_new()`，缺 `LINEARIZED` 则补写并再次复核，最终全部匹配才调用 `_complete()`。
5. 前两者是确定性业务/契约错误，重试多少次都不会成功；普通 `OSError`（磁盘临时满、权限抖动）或失租 `RuntimeError` 属于瞬时/可恢复故障，保留 `running`、`command_blob` 与私有 journal 才能让后续新 generation 租约接管继续收敛。

</details>

### L3：3 组三层连环追问（模拟一面/二面深挖）

- **追问组 A（SQLite 锁与围栏）**：
  - A1：`VaultWriteQueue` 开启 WAL 模式后读不阻塞写，那写和写之间怎么协调？为什么每个写事务开头都写 `BEGIN IMMEDIATE` 而不是默认事务？
  - A2：如果 Writer-1 在执行某步 `_publish_replace` 时发生长停顿导致租约到期，Writer-2 接管后，Writer-1 苏醒会不会破坏磁盘数据？`run_fenced()` 具体是怎么保护的？
  - A3：如果宿主机系统时间（NTP）突然向前跳变 120 秒，这套基于 `time.time()` 的租约机制会发生什么？是否会出现两个进程同时进入文件修改临界区？

- **追问组 B（TOCTOU 与外部编辑器冲突）**：
  - B1：更新 `Home.md` 时，为什么不能先算 `sha256(Home.md)` 确认等于 `expected_hash`，再直接 `os.replace(tmp, Home.md)`？
  - B2：PaperPilot 用 `_atomic_exchange` / `ReplaceFileW` 把旧文件换出后，如果恰好在交换后、删除 `displaced` 前进程崩溃了，重启后怎么知道这次替换是成功了还是撞上了外部编辑？
  - B3：回滚已新增的叶文件时，为什么不直接比较哈希再 `os.unlink()`，而是先写 `remove intent` 再 `_rename_no_replace` 移进私有 quarantine？万一用户不仅改了叶文件，还在 quarantine 移走后又在原路径新建了同名文件怎么办？

- **追问组 C（多文件发布与外部可见性）**：
  - C1：一次 `research_bundle` 写多个文件，为什么先写叶文件最后写 anchor？如果在 anchor 之前崩溃，Obsidian 用户会看到什么？
  - C2：假设进程在 anchor 发布之后、SQLite 标 `succeeded` 之前崩溃，崩溃后重启前，用户打开 Obsidian 手动把这次新建的一篇 `evidence/*.md` 删掉了。重启恢复时 `execute()` 应该把证据补回来、标成功，还是怎么处理？
  - C3：既然恢复前 Obsidian 搜索可能短暂看到未引用叶文件，为什么不改成“所有文件写进版本子目录，最后原子切换一个 `current` 符号链接”来消除恢复前可见窗口？

<details>
<summary>L3 参考答案要点</summary>

- **追问组 A**：
  - A1：WAL 模式下写写依然全局串行。默认 `DEFERRED` 事务先 `SELECT` 拿读锁、再 `UPDATE` 升级写锁，并发升级会立即触发死锁报 `SQLITE_BUSY` 且不等 `busy_timeout`；`BEGIN IMMEDIATE` 开头直接拿 RESERVED 写锁并尊重 `busy_timeout=5000ms` 排队。
  - A2：若 Writer-1 停顿在两次 `_fenced()` 之间，苏醒后进下一次 `run_fenced()` 会因 `lease_generation` 不匹配被直接拦截；若停顿发生在 `run_fenced()` **内部**，此时 Writer-1 正持有 SQLite 写锁，Writer-2 的 `claim_writer()` 会阻塞等待直到该单步结束或 Writer-1 进程死亡释放文件锁。
  - A3：因为租约用墙钟 `time.time()`，NTP 前跳会导致健康租约在逻辑上提前过期。如果此时 Writer-1 恰处于两次 `run_fenced()` 间隙，Writer-2 会抢走租约并递增 `generation`，Writer-1 下一步即被围栏拦住（不会双写，但 Writer-1 此次执行会因失租报错交由 Writer-2 接管收敛）。
- **追问组 B**：
  - B1：存在 TOCTOU 竞态窗口：验完哈希到 `os.replace` 之间用户保存了新编辑，`os.replace` 会直接销毁用户的新文件内容。
  - B2：交换前已持久化 `replace/<idx>.json`（含 `expected_hash`、`new_hash`、`displaced` 路径）。重启后 `_recover_replace_intents()` 读取该 intent 并检查 `displaced` 字节哈希：等于 `expected_hash` 说明无并发编辑，删 `displaced` 与 intent 收尾；不等于 `expected_hash` 说明换出了用户新编辑，立刻写 `phase="restore"` 意图把 `displaced` 原子换回 `target` 并报冲突。
  - B3：“验哈希后 `unlink`”同样存在 TOCTOU 误删用户编辑风险。移进私有 `remove/<idx>.moved` 后原路径已脱离外部写入，再对隔离文件验哈希可规避“先验后删”误删外部编辑；若发现不是己方字节且原路径又被外部新建了文件（[L1518-L1519](../../paperpilot/src/research/vault_writer.py#L1518-L1519)），绝不覆盖原路径，而是同时保留 canonical 文件与私有 quarantine 文件并报 `vault_conflict_quarantined`。
- **追问组 C**：
  - C1：anchor 是逻辑入口（线性化点），未发布前从入口无法导航到半成品。若在 anchor 前崩溃，重启恢复前 Obsidian 全局搜索可能短暂搜到已写出的叶文件（`research_bundle` 中非 anchor 含 `Home.md`）；重启后 `startup_recover` 会回滚清理。
  - C2：见 [vault_writer.py:L2252-L2260](../../paperpilot/src/research/vault_writer.py#L2252-L2260) 与 `_verify_file_bundle_new()`：anchor 是 `new` 并不直接标成功，必须全量复核 manifest 所有目标文件哈希；发现叶文件被外部删除后，**不自动补回、不误报成功**，而是抛 `VaultWriteConflict` 保留用户删除操作，队列收敛为 `conflict`（`vault_conflict_quarantined`）。
  - C3：目录间接层 + symlink 切换会破坏 Obsidian 用户依赖的直观 Markdown 文件路径与相对 WikiLink，且 PaperPilot 安全边界明确逐段拒绝 symlink/junction 防路径逃逸，因此以“短暂恢复前搜索可见窗口”换取直观目录与简单可靠的恢复契约。

</details>

### L4：故障推演与架构演进题

1. **故障推演**：某用户在 macOS 上部署 PaperPilot（或后续需要完整支持 macOS 原生运行），发起 `create_memory` 创建新知识库，或在 `file_bundle` 回滚阶段触发新增叶文件删除。结合 [vault_writer.py:L656-L685](../../paperpilot/src/research/vault_writer.py#L656-L685) 与 [memory.py:L203-L214](../../paperpilot/src/research/memory.py#L203-L214)，推演当前代码会发生什么？如果要补齐 macOS 支持，应该选用什么系统调用、修改哪里、并如何处理旧文件系统不支持的情况？
2. **架构演进**：如果未来 PaperPilot 从「单机本地 Vault」演进为「多机器 Web 集群共享同一网络存储（如 NFS）或对象存储（如 S3/MinIO）」支持多用户协作，当前 Single Vault Writer 架构的哪些底层假设会立刻失效（至少指出 3 处）？你会如何重构控制面与数据面？

<details>
<summary>L4 参考答案要点</summary>

1. **源码定位与影响**：`vault_writer.py:L656-L685` 的 `_rename_no_replace()` 只处理了 `os.name == "nt"` 和 `sys.platform.startswith("linux")`，在 macOS (`sys.platform == "darwin"`) 下会直接抛出 `OSError(errno.ENOTSUP, "atomic directory no-replace is unavailable")`；在 `recover()` 中因为不是 `VaultWriteConflict`/`VaultWriteCommandError`，该 job 会一直停留在 `running` 无法收敛。  
   **改进方案（建议，非当前已实现）**：参考 `memory.py:L203-L214` 对 `libc.renamex_np` 的调用，在 `sys.platform == "darwin"` 分支调用 `renamex_np(src, dst, RENAME_EXCL)`，并对返回的 `EEXIST` 统一映射为 `FileExistsError` 供上层识别并发冲突；若宿主机挂载了不支持 `renamex_np` 的文件系统返回 `ENOTSUP`，明确上报平台不支持错误而非静默降级为会覆盖目标的 `os.replace`。
2. **在多机 + NFS / 对象存储下立刻失效的 4 个假设**：
   - ① **SQLite 文件锁失效**：SQLite WAL 依赖本机共享内存（`-shm` mmap）与 POSIX 文件锁，跨多机 NFS 极易导致数据库损坏，必须把控制面替换为独立数据库（MySQL / PostgreSQL）或 etcd/Redis 分布式锁 + 租约。
   - ② **内核原子交换与同卷硬链接失效**：S3/MinIO 对象存储没有 `os.link`、`renameat2(RENAME_EXCHANGE)` 或目录原子 rename，且 NFS 上的重命名/锁一致性弱。
   - ③ **墙钟 `time.time()` 跨机漂移**：多台机器时钟偏差会破坏基于各节点本地 `time.time()` 的租约判定，租约时间必须统一由数据库服务端 `NOW()` 生成。
   - ④ **重构思路**：控制面改用 MySQL/PostgreSQL（表级条件更新发递增 `generation` 围栏 + 唯一幂等键）；数据面若迁移至对象存储，可采用**内容寻址不可变对象（Content-Addressed Blobs）+ 数据库存储当前逻辑 Manifest 版本指针（CAS 更新版本号 + 围栏校验）**，实现真正的逻辑快照原子切换，连“外部读者看到部分叶文件”的窗口也可在版本化查询层消除；若仍需兼容本地 Obsidian，则改由客户端同步守护进程拉取已提交的完整版本快照。

</details>
