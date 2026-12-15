# 09. 计算机网络高频八股：可直接背诵版（TCP/IP、HTTP/HTTPS、WebSocket 与 SSE）

> **适用目标**：字节 / 阿里 / 美团 / 腾讯【后端日常实习】一面 & 二面  
> **配套项目**：`EchoFrame`（Java 17 / Spring Boot 3.5.4 / Netty 实时弹幕与视频社区，包名 `com.orangecode.tianmu`）& `PaperPilot`（Python FastAPI 递归多智能体与 SSE 事件流）  
> **使用说明**：全篇按面试频率从高到低编排 27 题。每道题先背熟**【直接背诵版】**（约 180~280 字，先定性再分点，45~60 秒可直接脱口复述），再用**【面试官追问与深挖】**应对二连/三连拷打，最后借**【如何引到项目上】**切回核验过的源码。全文严格区分**源码事实**与**工程审计/优化建议**，不作绝对化承诺。

---

## 一、专题知识框架

```mermaid
flowchart TD
    Root["计算机网络高频八股全景 (后端实习核心)"]

    Root --> Arch["分层模型与链路全景"]
    Root --> TCP["传输层核心 (TCP 与 UDP)"]
    Root --> HTTP["应用层协议 (HTTP / HTTPS / 认证 / CORS)"]
    Root --> Push["实时通信与网关运维 (WS / SSE / 排查)"]

    Arch --> A1["输入 URL 全过程与分层映射 (Q1, Q14)"]
    Arch --> A2["DNS 解析流程与 UDP/TCP 切换 (Q15)"]
    Arch --> A3["ARP / ICMP / NAT 基础网络 (Q26)"]

    TCP --> T1["三次握手与 SYN Flood · 双队列 (Q2, Q21)"]
    TCP --> T2["四次挥手 · TIME_WAIT 与 CLOSE_WAIT (Q3, Q4)"]
    TCP --> T3["可靠传输 · 流量控制与拥塞控制 (Q5, Q6)"]
    TCP --> T4["粘包拆包 · Nagle 与 40ms 延迟 (Q7, Q22)"]
    TCP --> T5["TCP vs UDP 与 KeepAlive 保活 (Q16, Q24)"]

    HTTP --> H1["HTTP 1.0/1.1/2.0/3.0 QUIC 演进 (Q9)"]
    HTTP --> H2["HTTPS 与 TLS 1.2/1.3 握手验签 (Q8)"]
    HTTP --> H3["GET/POST 幂等 · 状态码 · 缓存 · Range (Q10, Q17, Q19, Q20)"]
    HTTP --> H4["Cookie/Session/Token/JWT 与 CORS (Q11, Q18)"]

    Push --> P1["WebSocket 升级握手 · 帧格式 · 心跳 (Q12)"]
    Push --> P2["SSE vs WebSocket vs 长短轮询 (Q13)"]
    Push --> P3["L4/L7 负载均衡 · Keep-Alive 502 · 排障 (Q23, Q25, Q27)"]
```

---

## 二、项目高频联动 Top 5

1. **WebSocket vs SSE 协议选型 → 双项目差异化对照**：面试官问实时推送怎么选，直接对比 **EchoFrame**（高频双向弹幕 + 单房扇出，选 Netty WebSocket + `RoomBatchBroadcaster` 合并帧）与 **PaperPilot**（请求触发 + 服务端单向流式推演，选 FastAPI SSE `text/event-stream` + `Last-Event-ID` 断点续传 + 30s `: keep-alive`）。
2. **WebSocket 握手、帧边界、鉴权与心跳 → EchoFrame Netty Pipeline**：讲清 `HttpServerCodec` + `HttpObjectAggregator(65536)` + `WebSocketServerProtocolHandler` 如何完成 HTTP 升级与拆帧、`IdleStateHandler(60s)` 触发 `PingWebSocketFrame` 对齐 Nginx `proxy_read_timeout 75s`，以及浏览器 WS 无法自定 Header 时将令牌放私有发送帧而非 URL 的安全设计。
3. **HTTP 状态码、Range 206/416 与缓存控制 → EchoFrame `MediaController` + `nginx.conf`**：结合视频拖拽播放落地 `Range`、`206 Partial Content`、`416 Range Not Satisfiable`、`Accept-Ranges: bytes`、`Content-Range`，以及静态资源 `immutable` 强缓存、`index.html` `no-cache` 协商缓存与错误响应 `no-store`。
4. **JWT + Redis 在线态双协议鉴权 → EchoFrame `SessionAuthentication`**：面试官问 JWT 怎么支持登出和踢人，切到 HTTP（`JWTInterceptor` 返回 `401`）与 Netty WebSocket（`WebSocketHandler`）共用 `SessionAuthentication.authenticate()` 做 HS256 验签 + Redis 活跃令牌比对，并客观说明审计出的 TTL 单位混用改进项。
5. **TCP 内核参数调优与 Nagle 40ms 治理 → EchoFrame `NettyService`**：聊到三次握手队列、`TIME_WAIT` 与小包延迟，直接切到 `SO_BACKLOG = 1024`、`SO_REUSEADDR = true`、`TCP_NODELAY = true`（关闭内核 Nagle，改由应用层 `RoomBatchBroadcaster` 按 `100ms / 50条 / 16KB` 可控合批）及 `SO_KEEPALIVE` 与应用层心跳的职责边界。

---

## 三、高频面试题精讲（按面试频率从高到低）

### Q1. 在浏览器输入 URL 到页面渲染完成，全过程发生了什么？（★★★）

- **【直接背诵版】**：这是一次跨越应用层到物理层再回到浏览器渲染引擎的完整闭环，可按 6 步口述。第一，**URL 解析与强缓存检查**，浏览器拆分协议、域名、路径，若命中有效强缓存直接返回。第二，**DNS 域名解析**，按浏览器缓存、系统缓存、`hosts`、本地 DNS 递归/迭代查到目标 IP。第三，**建立连接**，通过 TCP 三次握手建立可靠字节流连接；若是 HTTPS，再完成 TLS 握手协商会话密钥并校验证书。第四，**HTTP 请求与网关转发**，封装请求头与报文经由 L4/L7 负载均衡（如 Nginx）反向代理到后端服务处理。第五，**服务端响应与解析渲染**，后端返回状态码与 HTML/JSON，浏览器构建 DOM 树与 CSSOM 树、合成渲染树并完成布局绘制。第六，**连接复用或四次挥手**，HTTP/1.1+ 默认保活复用，空闲超时或关闭后四次挥手释放。
- **【面试官追问与深挖】**：
  1. **封装数据包时，在局域网里目标 IP 已知但目标 MAC 未知怎么办？**
     - 主机先查路由表与本机 ARP 缓存；若目标在同一子网则广播 ARP 请求目标 IP 的 MAC，若跨网段则 ARP 解析**默认网关（路由器）**的 MAC，经路由器逐跳转发。
  2. **若首次输入的是 HTTP 网址，站点强制 HTTPS 会多出什么步骤？**
     - 80 端口服务端先返回 `301` 或 `308` 重定向到 `https://`（若已命中浏览器 HSTS 列表则在本地直接内部升级为 HTTPS，省去一次明文 RTT）。
  3. **浏览器解析 HTML 时遇到 `<script>` 标签为什么会阻塞渲染？**
     - JavaScript 可能修改 DOM 或 CSSOM，因此普通 `<script>` 会阻塞 HTML 解析；工程上用 `defer`（异步下载、DOM 解析后按序执行）或 `async`（下载完立刻执行）缓解阻塞。
- **【如何引到项目上】**：EchoFrame 的生产入口正是这套链路：80 端口统一返回 `308` 跳 HTTPS，443 端口开启 TLS 1.2/1.3 与 HTTP/2，经 Docker 内置 DNS `resolver 127.0.0.11 valid=30s` 动态解析上游，再按路径分流到业务后端、Agent 与 Netty WebSocket。见 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L1-L55)。

---

### Q2. TCP 为什么需要三次握手？两次或四次行不行？SYN Flood 攻击如何防护？（★★★）

- **【直接背诵版】**：TCP 三次握手的本质，是在不可靠的 IP 网络上完成**“双工收发能力确认 + 初始序列号（ISN）同步 + 阻断历史旧连接”**。客户端先发 `SYN(seq=x)`；服务端回 `SYN+ACK(seq=y, ack=x+1)`；客户端再回 `ACK(ack=y+1)` 后双方进入 `ESTABLISHED`。第一，**不能两次**：若只需两次，服务端收到一个因网络拥堵滞留的旧 `SYN` 就会直接分配资源建连，而客户端已放弃该请求不会理会，导致服务端空耗大量无效连接；同时服务端也无法确认自己的 `seq=y` 已被对方收到。第二，**不必四次**：服务端可以把对客户端的 `ACK` 和自己的 `SYN` 合并在一个报文里发回，节省 1 个 RTT。
- **【面试官追问与深挖】**：
  1. **为什么初始序列号（ISN）不能固定从 0 开始，而要随时间动态随机生成？**
     - 一是防止四元组复用后，上一个连接的延迟旧报文落入新连接窗口造成数据串包；二是防止攻击者预测序列号伪造报文实施 TCP 会话劫持（RFC 6528 采用哈希 + 时钟递增算法）。
  2. **什么是 SYN Flood 攻击？Linux 服务端如何缓解？**
     - 攻击者伪造源 IP 发送海量 `SYN` 且不回第三次 `ACK`，把服务端**半连接队列（SYN Queue）**打满导致正常用户连不上。缓解手段：开启 `tcp_syncookies = 1`（队列满时通过加密哈希生成 Cookie 作为序列号，不占队列内存，收到合法 `ACK` 再校验重建连接）、调大 `tcp_max_syn_backlog`、调小 `tcp_synack_retries` 缩短半连接占用，并在入口配合限速/高防清洗。
  3. **第三次握手的 `ACK` 可以携带应用层数据吗？第一、二次呢？**
     - 第三次可以，因为客户端此时已进入 `ESTABLISHED` 且确认了服务端接收能力；第一次和第二次不能（常规 TCP 下防 SYN 放大攻击，只有开启实验性 TCP Fast Open 时才允许首包带数据）。
- **【如何引到项目上】**：EchoFrame 的弹幕网关在 Netty 启动时显式配置了 `SO_BACKLOG = 1024` 扩大握手全连接队列，并采用 Boss/Worker 主从 Reactor 分离 `accept()` 与读写 I/O，缓解热门视频开播瞬间的建连排队。见 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L104-L122)。

---

### Q3. TCP 为什么需要四次挥手？三次挥手可以吗？（★★★）

- **【直接背诵版】**：TCP 需要四次挥手，根本原因在于 **TCP 是全双工协议，两个方向的数据通道必须各自独立关闭**。第一，主动关闭方发 `FIN`（进入 `FIN_WAIT_1`），仅代表“我不再发数据了，但还能继续收”。第二，被动关闭方收到后内核先立即回 `ACK`（进入 `CLOSE_WAIT`），此时其应用层可能还有未发完的响应数据。第三，等被动方把剩余数据全部发完并调用 `close()` 后，才发自己的 `FIN`（进入 `LAST_ACK`）。第四，主动方收到 `FIN` 回最后一次 `ACK`（进入 `TIME_WAIT`），被动方收到后立刻 `CLOSED`。因此 `ACK` 与 `FIN` 通常不能合并，需要四次。
- **【面试官追问与深挖】**：
  1. **什么情况下四次挥手会变成“三次挥手”？**
     - 当被动关闭方收到 `FIN` 时**没有待发数据**，且开启了 TCP 延迟确认（Delayed ACK），在延迟窗口内应用层刚好触发了 `close()`，内核就会把 `ACK` 和 `FIN` 合并成一个报文发出，抓包表现为三次挥手。
  2. **主动关闭方停在 `FIN_WAIT_2` 收不到对方 `FIN` 会一直死等吗？**
     - 若是调用 `close()` 关闭的孤儿连接，Linux 受 `tcp_fin_timeout`（默认 60 秒）约束，超时自动销毁释放；但若是调用 `shutdown(SHUT_WR)` 半关闭，连接不算孤儿连接，会依赖应用超时或保活机制清理。
  3. **挥手过程中某次 `FIN` 或最后一次 `ACK` 丢了怎么办？**
     - `FIN` 丢了会由发送方按 RTO 超时重传（受 `tcp_orphan_retries` 限制）；最后一次 `ACK` 丢了，被动方停在 `LAST_ACK` 超时重传 `FIN`，此时主动方仍在 `TIME_WAIT` 状态，收到重传 `FIN` 后会补发 `ACK` 并重置 `2MSL` 计时器。

---

### Q4. 什么是 `TIME_WAIT` 和 `CLOSE_WAIT`？为什么 `TIME_WAIT` 要等 2MSL？线上大量出现怎么治理？（★★★）

- **【直接背诵版】**：这两个状态是线上排查连接泄漏与端口耗尽的最高频考点，必须先分清归属：**`TIME_WAIT` 只出现在主动关闭方，`CLOSE_WAIT` 只出现在被动关闭方**。`TIME_WAIT` 等待 **2MSL**（Linux 固定 60 秒，1 个 MSL 为报文最大生存时间 30 秒）有两个原因：第一，**兜底最后一次 `ACK` 丢失**，若对方重传 `FIN`，1 个 MSL 去 + 1 个 MSL 回刚好足够收到并重发 `ACK`；第二，**让本连接在网络中残留的旧报文自然消亡**，防止相同四元组快速复用时发生数据错乱。而 **`CLOSE_WAIT`** 堆积，几乎一定是服务端业务代码在收到对方 `FIN` 后**迟迟没调用 `close()`**。
- **【面试官追问与深挖】**：
  1. **线上出现大量 `TIME_WAIT` 有什么危害？怎么治理？**
     - 危害是占用本地临时端口（作为客户端发起短连接时尤其容易耗尽 `ip_local_port_range`）及内核连接表内存。治理顺序：① 根治靠改**长连接复用**（如 HTTP 连接池、Nginx `upstream keepalive`）；② 服务端重启绑定端口开 `SO_REUSEADDR`；③ 作为客户端高并发短连可谨慎开启 `tcp_tw_reuse = 1`（需配合 `tcp_timestamps = 1`）；**严禁盲目开启 `tcp_tw_recycle`**（NAT 环境下会误丢包，Linux 4.12 已移除）。
  2. **线上突发大量 `CLOSE_WAIT` 怎么快速定位根因？**
     - 先用 `ss -antp | grep CLOSE-WAIT` 锁定是哪个进程和对端（常见如 HTTPClient 未关闭响应体、DB/MinIO 流未关闭、下游慢调用导致线程阻塞来不及 `close()`），再用 `jstack` 查线程阻塞点，代码侧补齐 `try-with-resources`、合理读写超时和连接池空闲回收。
- **【如何引到项目上】**：EchoFrame 在服务端重启时于 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L109) 开启 `SO_REUSEADDR = true` 避免 `TIME_WAIT` 阻塞端口重绑；而在流式下载 MinIO 对象时，[MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L169-L177) 严格用 `try-with-resources` 释放 `GetObjectResponse`，[WebSocketHandler.exceptionCaught()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L298-L302) 捕获异常立即 `ctx.close()`，避免被动关闭后残留 `CLOSE_WAIT`。

---

### Q5. TCP 如何保证可靠传输？（序列号、确认应答、重传机制与 SACK）（★★★）

- **【直接背诵版】**：IP 层是不可靠的尽力而为交付，TCP 通过六大机制协同，在不可靠网络上提供**按序、无差错、不重复**的可靠字节流传输（极端断网超过重传上限仍会断连报错）。第一，**校验和**，收发两端校验首部与载荷，损坏直接丢弃。第二，**序列号与累计确认（Seq/ACK）**，按字节编号，接收方重排乱序包、丢弃重复包，并返回期望的下一个字节号。第三，**超时重传与快速重传**，发出后超过动态估算的 RTO 未收到 ACK 就重传；若连续收到 **3 个重复 ACK**，不等超时立即触发快速重传。第四，**SACK（选择性确认）**，在 TCP 选项中告知已收到的非连续区间，只重传缺失空洞。第五，**滑动窗口与流量控制**。第六，**拥塞控制**。
- **【面试官追问与深挖】**：
  1. **超时重传时间 RTO 怎么算的？为什么不能设固定值？**
     - 网络抖动随时变化，RTO 过短会引发大量伪重传加剧拥塞，过长则恢复太慢。TCP 持续采样 `RTT`，维护加权平滑往返时间 `SRTT` 和偏差 `RTTVAR`，令 `RTO = SRTT + 4 * RTTVAR`；若发生连续超时，RTO 按**指数退避**翻倍（1s、2s、4s...），达到 `tcp_retries2` 上限后断开连接。
  2. **没有 SACK 时，快速重传面临什么痛点？**
     - 累计 ACK 只能告诉发送方“最小缺失位置”，无法区分后面的包有没有到。发送方要么只重传那一个包（若连丢多个要等好几个 RTT），要么把该位置之后所有已发包全重传（浪费带宽）；SACK 通过选项块精确报告最多 3~4 个已收区间，精准补洞。
  3. **滑动窗口在发送端被划分为哪四个区域？**
     - ① 已发送且已确认；② 已发送但未确认（在途数据）；③ 允许发送但尚未发送（可用窗口）；④ 暂不允许发送。窗口大小由 `min(rwnd, cwnd)` 决定。

---

### Q6. TCP 的流量控制与拥塞控制分别是什么？两者有何区别？（★★★）

- **【直接背诵版】**：两者都通过限制发送速率避免丢包，但**视角完全不同**：流量控制是**端到端视角**，防止发送方太快把接收方缓冲区打爆；拥塞控制是**全局网络视角**，防止发送方把中间链路和路由器压垮。具体来说，流量控制依赖接收方在 TCP 首部通告剩余接收窗口 `rwnd`；拥塞控制由发送方根据网络反馈动态维护拥塞窗口 `cwnd`，实际有效发送窗口取 `min(rwnd, cwnd)`。经典拥塞控制分四阶段：**慢启动**（每 RTT `cwnd` 指数翻倍至 `ssthresh`）、**拥塞避免**（过阈值后每 RTT 线性 `+1 MSS`）、**快速重传**（3 次重复 ACK 立刻补发）、**快速恢复**（`ssthresh = cwnd/2`，不跌回 1，线性恢复；若是 RTO 超时则更激进，直接重置 `cwnd = 1`）。
- **【面试官追问与深挖】**：
  1. **流量控制中如果接收方通告了零窗口（`rwnd = 0`），后来窗口恢复的 ACK 丢了会死锁吗？**
     - 不会无限卡死。发送方收到 `rwnd = 0` 后会启动**持续计时器（Persist Timer）**，超时定期发送 1 字节的**窗口探测报文（Zero Window Probe）**，主动向接收方询问最新窗口大小。
  2. **现代 Linux 默认拥塞控制算法是什么？Google BBR 相比 CUBIC 有何本质突破？**
     - Linux 默认多为 **CUBIC**，仍属于**基于丢包（Loss-based）**的算法，存在两大短板：高带宽高延迟链路遇浅丢包降速过猛、大缓冲路由器易引发 Bufferbloat（缓冲区膨胀导致高延迟）。**BBR** 改为**基于模型测量**，实时估算链路瓶颈带宽（`BtlBw`）与最小传播延迟（`RTprop`），将发送节奏控制在 `BDP = BtlBw * RTprop` 附近，不把路由器缓冲填满就测出极限吞吐，显著降低尾延迟。
  3. **内核有流控，为什么高并发 Java/Netty 服务还要自己做背压（Backpressure）？**
     - TCP 流控只反压到内核 Socket 缓冲；如果应用层持续无节制往 `Channel` 写数据，Netty 写缓冲队列 `ChannelOutboundBuffer` 会在用户态堆/直接内存中无限堆积导致 OOM，因此必须监控水位线主动限流或丢弃。
- **【如何引到项目上】**：EchoFrame 在传输层与用户态协同控流：[NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L112-L113) 设置 1MB Socket 缓冲并在 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L140) 接入 `ChannelTrafficShapingHandler(1MB/s)`；广播层 [RoomBatchBroadcaster.ShardWrite.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L125-L129) 持续统计 `!channel.isWritable()` 水位阻塞指标，避免慢消费者拖垮全房。

---

### Q7. 什么是 TCP 粘包和拆包？为什么会发生？工程上有哪些解法？（★★★）

- **【直接背诵版】**：首先要纠正一个常见概念：所谓“TCP 粘包/拆包”**不是 TCP 的 Bug，而是应用层消息边界划分问题**。因为 TCP 是面向**无边界字节流**的协议，它只管按序把字节送达，并不关心应用层每次 `write` 写了几个业务对象。发生原因有三：一是发送方为提效触发 Nagle 算法或写合并把多条小消息塞进同一个 TCP 段；二是单条业务消息超过 MSS 或发送缓冲区被拆成多段；三是接收方 `read` 速度与内核缓冲区到达节奏不一致。工程上有四种标准解法：1. **定长协议**（不足补齐，浪费带宽）；2. **分隔符协议**（如 `\r\n` 或 `\n\n`，载荷需转义）；3. **消息头带长度字段**（最主流，如 RPC、WebSocket 帧长）；4. **应用层自描述格式**（如 HTTP `Content-Length` / `chunked`）。
- **【面试官追问与深挖】**：
  1. **为什么 UDP 没有粘包问题？**
     - UDP 是面向**数据报（Datagram）**的协议，首部自带 16 位长度字段，内核按报文为单位交付，每次 `recvfrom` 恰好读出一条完整消息，天然保留边界（但超大报文在 IP 层仍会分片，分片丢一片整包作废）。
  2. **Netty 中处理自定义 RPC 私有协议最常用哪个解码器？核心参数怎么配？**
     - 用 **`LengthFieldBasedFrameDecoder`**，核心配五个参数：`maxFrameLength`（防超大恶意包 OOM）、`lengthFieldOffset`（长度字段偏移）、`lengthFieldLength`（长度字段字节数）、`lengthAdjustment`（长度修正值）、`initialBytesToStrip`（跳过头部字节数）。
  3. **只靠关闭 Nagle 算法（`TCP_NODELAY`）能解决粘包拆包吗？**
     - 不能！`TCP_NODELAY` 只控制发送端不攒小包，但链路 MSS 切分、网络重传合并以及接收端缓冲区一次 `read` 读到多包依然存在，必须靠应用层协议明确边界。
- **【如何引到项目上】**：双项目各自用了典型边界方案：EchoFrame 的 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L137-L139) 串接 `HttpServerCodec` + `HttpObjectAggregator(65536)` + `WebSocketServerProtocolHandler(..., 65536)` 依 HTTP 头与 WebSocket 帧长切帧，并在 [WebSocketHandler.channelRead0()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L58) 限制单帧 `<= 16384` 字节；PaperPilot 的 SSE 流则在 [server.py `task_events()`](../../paperpilot/web/server.py#L1867-L1870) 用 `\n\n` 分隔符标识每条事件结束。

---

### Q8. HTTPS 的加密原理与 TLS 1.2 / TLS 1.3 握手过程是什么？证书如何防中间人攻击？（★★★）

- **【直接背诵版】**：HTTPS 本质是 **HTTP over TLS**，用**混合加密 + 数字证书**同时解决窃听、篡改和冒充三大风险：握手阶段用**非对称加密（现主流为 ECDHE）**安全协商出临时会话密钥，传输阶段用高性能**对称加密（如 AES-GCM / ChaCha20-Poly1305）**加密并做完整性校验（AEAD）。TLS 1.2 完整握手需要 **2-RTT**：① 客户端发 `ClientHello`（版本、随机数、密码套件）；② 服务端回 `ServerHello` + CA 证书 + `ServerKeyExchange`（ECDHE 公钥参数）+ `ServerHelloDone`；③ 客户端验签证书，发 `ClientKeyExchange`（自身公钥）、算出会话密钥并发 `ChangeCipherSpec` + `Finished`；④ 服务端回 `Finished` 建连完成。TLS 1.3 砍掉静态 RSA、强制前向安全，并在首个 `ClientHello` 里直接猜测带 `key_share`，把握手压到 **1-RTT**。
- **【面试官追问与深挖】**：
  1. **为什么不能全程用非对称加密？数字证书怎么防止中间人替换公钥？**
     - 非对称加解密计算开销比对称加密高 2~3 个数量级，扛不住高并发吞吐。防冒充靠 **CA 信任链**：证书包含域名、服务端公钥及 CA 用自己私钥对证书摘要签的**数字签名**；客户端用操作系统/浏览器内置的**根 CA 公钥**逐级验签，并核对域名、有效期与吊销状态（OCSP/CRL），中间人没有 CA 私钥，一旦调包公钥验签必败。
  2. **什么是前向安全（PFS）？为什么 TLS 1.3 废弃了 RSA 密钥交换？**
     - RSA 密钥交换直接用证书公钥加密预主密钥，万一服务端私钥日后泄露，攻击者就能解密历史上抓包录下的所有流量。**ECDHE** 每次握手动态生成临时椭圆曲线密钥对，会话结束即销毁，即使长期私钥泄露也解不开历史密文。
  3. **TLS 1.3 的 0-RTT 会话复用有什么风险？后端怎么防？**
     - 0-RTT 允许在首包提前带上加密应用数据，但缺乏服务端新鲜随机数保护，存在**重放攻击**风险；因此网关与后端通常只允许幂等的 `GET` 请求走 0-RTT，禁止非幂等写操作（如下单、转账）使用。
- **【如何引到项目上】**：EchoFrame 在生产网关 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L8-L13) 仅启用 `TLSv1.2` 与 `TLSv1.3`（禁掉不安全的 TLS 1.0/1.1），80 端口用 `308` 强制升级 HTTPS，并通过 [renew-tls.sh](../../EchoFrame/deploy/site/renew-tls.sh#L4-L15) 跑 Certbot ACME 自动续期与原子替换证书、热加载 Nginx。

---

### Q9. HTTP/1.0、HTTP/1.1、HTTP/2.0、HTTP/3.0（QUIC）各有什么核心演进与区别？（★★★）

- **【直接背诵版】**：HTTP 四代演进的核心主线是**持续压低建连开销、消灭队头阻塞与头部冗余**：
  1. **HTTP/1.0**：默认短连接，每次请求都要重新 TCP 握手，且无强制 `Host` 头。
  2. **HTTP/1.1**：默认开启 `Connection: keep-alive` 长连接复用，新增 `Host` 头、分块传输 `chunked`、`Range` 断点续传与完善缓存控制；但串行收发存在**应用层队头阻塞**，文本头部每次重复发送开销大。
  3. **HTTP/2.0**：引入**二进制分帧与多路复用**，单条 TCP 连接上多个 Stream 乱序交错收发，解决了 HTTP 层队头阻塞，并用 **HPACK** 静态/动态表压缩头部；但底层仍共用一条 TCP，一旦丢一个包会触发**传输层队头阻塞**。
  4. **HTTP/3.0（QUIC）**：改用 **UDP** 在用户态重建可靠传输，每个 Stream 独立丢包重传消除了传输层队头阻塞；内置 TLS 1.3 实现 **1-RTT / 0-RTT** 建连，并用 **Connection ID** 支持 Wi-Fi/5G 切换连接迁移不断流。
- **【面试官追问与深挖】**：
  1. **为什么 HTTP/1.1 的管道化（Pipelining）没有真正解决队头阻塞，且浏览器默认关闭？**
     - 管道化虽然允许连续发多个请求，但服务端必须**严格按请求顺序依次返回响应**；只要第一个慢请求卡住，后面所有响应都要排队干等，且部分老旧代理处理管道化存在兼容 Bug。
  2. **HTTP/2.0 多路复用时，接收端怎么把交错的二进制帧还原成各自的请求/响应？**
     - 每个 Frame 头部都带有唯一的 **Stream ID**（客户端发起用奇数、服务端推送用偶数）及 `END_STREAM` 标志，接收端按 `Stream ID` 归类重组即可。
  3. **HTTP/3.0 这么好，为什么很多内网微服务或部分外网场景还没全面替代 HTTP/2？**
     - 一是部分企业防火墙/运营商对 UDP 限速或拦截，浏览器往往需要 Alt-Svc 探测并准备回退到 HTTP/2；二是 UDP 在部分老内核缺乏像 TCP 那样成熟的网卡硬件卸载（GSO/GRO）支持，用户态加解密与协议栈 CPU 开销相对偏高。
- **【如何引到项目上】**：EchoFrame 在公网入口 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L8-L9) 对客户端启用 `http2 on` 以减少静态与 API 并发加载延迟；但代理到内网 Netty WebSocket（[nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L48-L55)）与流式 Agent（[nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L37-L46)）时显式声明 `proxy_http_version 1.1`，以支持 `Upgrade` 协议升级和流式长连接。

---

### Q10. HTTP 常用状态码有哪些？重点区分 206/416、301/302/307/308、304、401/403、429 与 502/503/504。（★★★）

- **【直接背诵版】**：HTTP 状态码按首位分五大类（1xx 信息、2xx 成功、3xx 重定向、4xx 客户端错误、5xx 服务端错误），面试高频易混点集中在五组：
  1. **200 vs 206 vs 416**：`200` 全量成功；`206 Partial Content` 用于 `Range` 分片或视频拖拽；请求范围越界返 `416`。
  2. **301/302 vs 307/308 与 304**：`301` 永久、`302` 临时重定向，但客户端常把 `POST` 改 `GET`；`308`（永久）和 `307`（临时）强制保留原方法和请求体；`304` 表示协商缓存命中、无响应体。
  3. **400 vs 401 vs 403 vs 404 vs 429**：`400` 参错、`401` 未认证或凭证失效、`403` 已认证但无权限、`404` 资源不存在、`429` 触发限流。
  4. **500 vs 502 vs 503 vs 504**：`500` 应用自身代码报错；`502 Bad Gateway` 网关收到了上游无效响应或进程断连；`503` 服务过载熔断/不可用；`504 Gateway Timeout` 网关等上游响应超时。
- **【面试官追问与深挖】**：
  1. **`301` 和 `302` 对浏览器缓存和 SEO 有什么不同？**
     - `301` 浏览器会默认长期缓存新地址，搜索引擎也会把旧 URL 权重迁移到新地址（适合换域名、HTTP 迁 HTTPS）；`302` 默认不缓存，权重保留在旧 URL（适合临时活动页、未登录跳登录页）。
  2. **限流返回 `429` 时，服务端通常还会配合返回什么响应头？**
     - 配合返回 `Retry-After`（告知客户端多少秒或具体时间点后再重试），客户端再结合退避抖动（Exponential Backoff + Jitter）避免雪崩重试。
  3. **RESTful 场景里，异步任务刚提交未完成、资源状态冲突、负载过大分别适合什么状态码？**
     - 异步已受理未完成用 `202 Accepted`；乐观锁/状态机/绑定冲突用 `409 Conflict`；过期已不可恢复用 `410 Gone`；上传体超限用 `413 Payload Too Large`。
- **【如何引到项目上】**：两个项目对语义状态码用得非常扎实：EchoFrame 的 [MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L42-L49) 专门用局部 `@ExceptionHandler` 保留原始 `400`/`404`/`416` 状态码而非全包成 HTTP 200 JSON，视频流精准返 `206` 与 `416`（[MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L185-L191)），[JWTInterceptor.unauthorized()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L74-L80) 返回 `401`；PaperPilot 的 [server.py](../../paperpilot/web/server.py#L1610-L1628) 与 [task_result()](../../paperpilot/web/server.py#L1901-L1909) 清晰区分 `202`、`400`、`409`、`502`、`503`（其余路由还细分 `404`/`410`/`413`）。

---

### Q11. Cookie、Session、Token 和 JWT 有什么区别？JWT 的优缺点及如何解决主动失效/踢人问题？（★★★）

- **【直接背诵版】**：这四个词常混用，先定性分层：**Cookie 是浏览器端的存储与自动携带载体**，**Session 是服务端的有状态会话**，**Token 是广义访问令牌**，**JWT 是自包含签名的特定 Token 格式**。
  1. **Cookie + Session**：登录态存在服务端（集群通常放 Redis），浏览器通过 Cookie 自动带 `SessionId`；优点是服务端随时能踢人、注销，缺点是依赖中心存储，且 Cookie 自动携带易受 CSRF 攻击。
  2. **JWT（`Header.Payload.Signature`）**：把 `userId`、过期时间放进 Payload 并用私钥或对称密钥签名，服务端本地验签即可认人、无状态易扩展；但缺点也突出：**Payload 仅 Base64URL 编码并不加密**（禁止存敏感信息），且签发后在到期前**无法单靠无状态机制主动吊销或强制下线**。
  3. **生产折中方案**：短有效期 Access JWT + 长有效期 Refresh Token，或 **JWT 本地验签 + Redis 在线态白/黑名单**，兼顾防伪造与即时登出/踢人。
- **【面试官追问与深挖】**：
  1. **Cookie 的 `HttpOnly`、`Secure`、`SameSite` 三个属性分别防什么攻击？**
     - `HttpOnly` 禁止前端 JS（`document.cookie`）读取，防 XSS 窃取凭证；`Secure` 强制仅 HTTPS 传输防明文嗅探；`SameSite=Strict/Lax` 限制跨站请求自动带 Cookie，有效缓解 CSRF 攻击。
  2. **JWT 用 HS256（对称签名）和 RS256（非对称签名）如何选型？**
     - 单体或完全互信的内部服务可用 HS256（性能高，但所有验签方都持有同一密钥）；跨团队微服务或对外开放网关推荐 RS256/ES256，鉴权中心独持私钥签发，各业务节点只拿公钥验签，私钥泄露面更小。
  3. **既然 JWT 还要查一次 Redis 做在线态，为什么不直接用随机 UUID Token？**
     - 先在网关/入口本地验签并校验格式与过期时间，能直接把大量伪造、过期或畸形 Token 挡在 Redis 之外，保护 Redis 不被无效流量穿透。
- **【如何引到项目上】**：EchoFrame 正是“JWT 本地验签 + Redis 活跃会话比对”的双重方案：HTTP 入口 [JWTInterceptor.preHandle()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L48-L71) 与 Netty 弹幕入口 [WebSocketHandler.prepareSend()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L140-L148) 复用同一个 [SessionAuthentication.authenticate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)（先 [JwtUtil.parse()](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L50-L69) HS256 验签，再比对 Redis 活跃令牌），天然支持重登顶号与主动下线。源码审计中也发现一个小瑕疵：[JWTConstant.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/JWTConstant.java#L3-L4) 值为 `500000L`，但 [JwtUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L19) 按小时算、[UserServiceImpl.loginPassword()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L198) 写 Redis 按天算，生产化需统一单位并给 Redis Key 加命名空间前缀。

---

### Q12. WebSocket 协议底层原理是什么？HTTP 如何升级为 WebSocket？帧格式和心跳保活怎么设计？（★★★）

- **【直接背诵版】**：WebSocket 是构建在 TCP 之上的**独立全双工应用层协议**，让服务端能以极低帧开销主动向客户端推送消息，其生命周期分三段：
  1. **HTTP 升级握手**：复用 80/443 端口穿透防火墙。客户端发 HTTP/1.1 `GET`，带 `Upgrade: websocket`、`Connection: Upgrade`、`Sec-WebSocket-Key`（16 字节随机数 Base64）与 `Sec-WebSocket-Version: 13`；服务端把 Key 拼接固定 GUID 做 SHA-1 + Base64 算出 `Sec-WebSocket-Accept`，返回 **`101 Switching Protocols`**，此后同一条 TCP 脱离 HTTP 切换为二进制帧通信。
  2. **二进制帧格式**：最小仅 2 字节帧头，含 `FIN`（是否末片）、`Opcode`（`0x1` 文本、`0x2` 二进制、`0x8` 关闭、`0x9` Ping、`0xA` Pong）、`MASK`（客户端发往服务端必掩码防代理缓存投毒）与变长 `Payload Length`。
  3. **应用层心跳**：因 NAT/Nginx 会静默断掉空闲长连，需定时互发 Ping/Pong（或业务心跳），超时主动摘除半开连接并由客户端指数退避重连。
- **【面试官追问与深挖】**：
  1. **为什么浏览器 WebSocket 客户端一般不能把 JWT 放在 `Authorization` 请求头里？放 URL 参数又有什么坑？**
     - 浏览器标准 `new WebSocket(url)` API 不支持自定义 HTTP 请求头；若把 Token 塞进 URL 查询串，极易泄漏到 Nginx 访问日志、浏览器历史和代理日志中。更稳妥的做法是建连后在首条私有帧或发送帧载荷里带凭证，或借同源 `HttpOnly` Cookie 握手鉴权。
  2. **Nginx 反向代理 WebSocket 必须配哪几项，否则握手直接失败或 60 秒就断？**
     - 必配 `proxy_http_version 1.1`、`proxy_set_header Upgrade $http_upgrade`、`proxy_set_header Connection "upgrade"`（因 `Upgrade/Connection` 属于逐跳头，Nginx 默认不透传），同时调大 `proxy_read_timeout` 使其大于心跳间隔。
  3. **WebSocket 服务端水平扩容多节点时，怎么给连在另一台机器上的同房间用户广播？**
     - 单机 `ChannelGroup` 只覆盖本机连接；集群化通常引入 **Redis Pub/Sub 或 MQ 广播路由**（如按房间哈希路由到固定网关组，或由路由表定位节点再跨机转发）。
- **【如何引到项目上】**：EchoFrame 的弹幕系统完整覆盖了这些工程细节：[NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L136-L143) 串联 `IdleStateHandler(60s)`、`HttpServerCodec`、`HttpObjectAggregator(65536)` 与 `WebSocketServerProtocolHandler`；[WebSocketHandler.userEventTriggered()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L274-L289) 在握手完成事件里校验房间路径（非法发 `1008` 关闭帧），读空闲 60s 发 `PingWebSocketFrame` 对齐 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L48-L55) 的 `proxy_read_timeout 75s`；且 [WebSocketHandler.prepareSend()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L138-L169) 明确注释将凭证放在私有发送帧而非 URL，并投影剥离后再投递 MQ 与广播。

---

### Q13. SSE、WebSocket、短轮询与长轮询有什么区别？各自适合什么业务场景？（★★★）

- **【直接背诵版】**：这四种方案本质是在**实时性、双向能力、连接成本和工程复杂度**之间做权衡：
  1. **短轮询**：客户端定时发 HTTP 请求，实现最简单，但无更新时产生大量无效连接与带宽浪费，实时性受轮询间隔限制。
  2. **长轮询（Long Polling）**：服务端收到请求后不立刻返回，挂起直到有新数据或超时（如 Nacos 配置监听、RocketMQ 拉消息），大幅减少空请求，但每次收到后仍要重发带完整 HTTP 头的请求。
  3. **SSE（Server-Sent Events）**：基于标准 HTTP 长连接（`Content-Type: text/event-stream`），**仅支持服务端到客户端单向流式推送**，轻量、对代理友好，且浏览器 `EventSource` 原生支持自动重连与 **`Last-Event-ID` 断点续传**，非常适合 AI 流式生成、长任务进度推送。
  4. **WebSocket**：独立全双工协议，双向高频低延迟且支持二进制帧，但需自行维护心跳、重连、鉴权与有状态连接路由，适合聊天室、实时弹幕与协同编辑。
- **【面试官追问与深挖】**：
  1. **SSE 在 HTTP/1.1 下有什么浏览器并发限制？怎么规避？**
     - HTTP/1.1 下浏览器对**同一域名通常最多 6 个并发 TCP 连接**，开多个 Tab 页的 SSE 极易把连接池占满导致普通接口卡死；升级到 **HTTP/2**（多路复用，默认单连并发 100+ Stream）即可显著缓解。
  2. **经过 Nginx 代理 SSE 时，为什么前端常常半天收不到流，最后一次性全吐出来？**
     - Nginx 默认开启 `proxy_buffering on`，会攒够缓冲区才发给客户端；必须关闭 `proxy_buffering off`、`proxy_cache off` 并加 `X-Accel-Buffering: no`，同时保持心跳防 `proxy_read_timeout` 掐断。
  3. **SSE 的文本协议格式长什么样？注释行有什么用？**
     - 每条消息由 `id:`、`event:`、`data:`、`retry:` 等字段组成，以空行 **`\n\n`** 结束；以冒号开头的行（如 `: keep-alive\n\n`）会被客户端忽略，专门用来发应用层心跳保活。
- **【如何引到项目上】**：我的两个项目恰好按业务特征做了精准选型——**EchoFrame 弹幕**属于高并发双向通信与全房扇出，选 Netty WebSocket 配合 [RoomBatchBroadcaster.flush()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L247-L274) 合并帧降扇出；**PaperPilot 深度研究**是用户发起任务后服务端单向流式汇报步骤，选 FastAPI SSE（[server.py `task_events()`](../../paperpilot/web/server.py#L1829-L1898)），利用 `id: {seq}` + `Last-Event-ID` 实现断线精准补推，每 30 秒发 `: keep-alive\n\n` 保活；同时 EchoFrame 代理流式 Agent 也在 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L37-L46) 显式关掉了 `proxy_buffering`。

---

### Q14. OSI 七层模型与 TCP/IP 四层（五层）模型怎么对应？各层典型协议与硬件设备是什么？（★★）

- **【直接背诵版】**：网络分层的核心价值是**解耦与屏蔽下层复杂度**，每层只通过固定接口向相邻层提供服务。OSI 理论七层自上而下为：应用层、表示层、会话层、传输层、网络层、数据链路层、物理层；工程落地的 **TCP/IP 四层**把前三层合为**应用层**、后两层合为**网络接口层**（教材常把后两层拆开叫五层模型）。各层核心协议与设备如下：
  1. **应用层**（报文）：HTTP、HTTPS、DNS、WebSocket、SMTP；设备为七层网关（Nginx/Envoy）。
  2. **传输层**（段 Segment / 数据报）：TCP、UDP，提供端到端进程通信（端口）；设备为四层负载均衡（LVS）。
  3. **网络层**（包 Packet）：IP、ICMP、ARP（偏跨层）、OSPF，负责跨网段寻址与路由；设备为**路由器**。
  4. **数据链路层与物理层**（帧 Frame / 比特流）：Ethernet、PPP，负责相邻节点 MAC 寻址与物理介质传输；设备为**交换机**、网卡、网线/集线器。
- **【面试官追问与深挖】**：
  1. **数据从发送方应用层往下封装到物理层，各层首部长度典型值是多少？MTU 1500 怎么算出 TCP MSS？**
     - 以太网帧载荷上限 **MTU = 1500 字节**；减去无选项 IPv4 头部 **20 字节** 和无选项 TCP 头部 **20 字节**，得到经典 **MSS = 1460 字节**（若带 TCP 时间戳选项 12 字节则常为 1448 字节），避免在 IP 层分片。
  2. **为什么通常把 TLS 放在传输层之上、应用层协议（HTTP）之下？**
     - TLS 需要依托 TCP 提供的可靠有序字节流（QUIC 除外），但又要对上层各种应用协议透明（HTTP、SMTP、MQTT 等都能复用 TLS 加密通道），因此位于 OSI 表示/会话层语义位置，在 TCP/IP 四层归属应用层安全子层。

---

### Q15. DNS 解析的完整流程是什么？为什么 DNS 默认用 UDP，什么情况下会切换成 TCP？（★★）

- **【直接背诵版】**：DNS 负责把域名映射为 IP 地址，解析过程遵循**“就近查缓存、未命中逐级回源”**：第一，依次查浏览器 DNS 缓存、操作系统缓存和本地 `hosts` 文件。第二，未命中则向**本地 DNS 服务器（Local DNS）**发起**递归查询**（客户端只发一次请求等最终结果）。第三，Local DNS 若无缓存，便代表客户端依次向**根域名服务器** → **顶级域服务器（如 `.com`）** → **权威域名服务器**发起**迭代查询**（每次对方只告诉下一跳该问谁），拿到最终 IP 后缓存（按 TTL 过期）并返回客户端。DNS 默认走 **UDP 53 端口**，因为查询包极短、免去 TCP 三次握手延迟低、服务器并发承载力强。
- **【面试官追问与深挖】**：
  1. **DNS 什么情况下会从 UDP 切换为 TCP？**
     - 两个典型场景：① 响应内容超过 **512 字节**（传统 DNS UDP 报文上限；启用 EDNS0 后可达 1232~4096 字节，超出仍截断），权威端把响应头 **`TC`（Truncated）标志置 1**，客户端立刻改用 TCP 53 重发获取完整记录；② 主从 DNS 服务器之间做**区域传送（AXFR/IXFR）**同步大批量解析数据时，需强可靠与无长度限制，固定走 TCP。
  2. **什么是 DNS 劫持与 DNS 污染？移动端/大厂如何解决 Local DNS 不准或被劫持？**
     - DNS 劫持常见于运营商篡改或缓存在本地返回错误 IP，DNS 污染是在链路上伪造抢答 UDP 响应；现代解法一是使用加密 DNS（**DoH / DoT**），二是 App 端接入 **HTTPDNS**（直接走 HTTPS 请求自有 IP 调度接口绕过运营商 Local DNS，同时提升就近调度准确度）。
  3. **A 记录、AAAA 记录、CNAME 记录各代表什么？**
     - `A` 映射 IPv4、`AAAA` 映射 IPv6、`CNAME` 是域名别名（CDN 与云负载均衡广泛用 CNAME 实现灵活切换接入点，但会多一次解析跳转）。
- **【如何引到项目上】**：在容器化部署里，Nginx 如果把上游域名写死在 `proxy_pass`，只会在启动时解析一次 DNS，容器重建换 IP 后就会 502。EchoFrame 的 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L23-L27) 专门配置 `resolver 127.0.0.11 valid=30s;` 并配合变量 `set $business_origin http://business:8101;`，强制 Nginx 每 30 秒重新向 Docker 内置 DNS 刷新上游 IP。

---

### Q16. TCP 和 UDP 的核心区别是什么？各自适用什么场景？如何基于 UDP 实现可靠传输？（★★）

- **【直接背诵版】**：TCP 和 UDP 同属传输层，核心差异在于**“强可靠开销”与“低延迟灵活”的取舍**：
  1. **连接与形态**：TCP 面向连接（三次握手/四次挥手）、面向**字节流**（无边界）；UDP 无连接、面向**数据报**（保留消息边界）。
  2. **可靠性与控制**：TCP 内置校验和、序列号、确认重传、滑动窗口、流量控制与拥塞控制，保障有序不重；UDP 仅做基础校验和，尽最大努力交付、不重传也不拥塞控制。
  3. **开销与拓扑**：TCP 首部至少 **20 字节**，仅支持一对一；UDP 首部固定 **8 字节**，支持单播、多播与广播。
  4. **典型场景**：TCP 用于网页 HTTP/1/2、RPC、数据库、文件传输与实时弹幕核心链路；UDP 用于 DNS、实时音视频 RTC、游戏帧同步、日志上报以及 HTTP/3（QUIC）。
- **【面试官追问与深挖】**：
  1. **如果业务既想要低延迟又要可靠性，如何基于 UDP 实现可靠传输（如 QUIC / KCP）？**
     - 核心是在**用户态应用层**把 TCP 的可靠机制按需搬过来并优化：加包序号与 `ACK`/选择性确认 `SACK`、引入更激进的重传策略（如 KCP 的非退避 1.5x RTO 与快速重传）、增加多路复用 Stream 避免队头阻塞，再叠加用户态流控与 BBR/CUBIC 拥塞控制。
  2. **为什么实时音视频通话和竞技网游宁愿用 UDP 也不愿直接用 TCP？**
     - 它们容忍少量瞬时丢帧（花屏一瞬间或靠下一关键帧/状态快照覆盖），但极度痛恨高延迟；TCP 一旦丢包就会严格按序等待重传并触发拥塞降窗，把早已过期的老画面死死卡在队列头，造成整段音画卡顿。

---

### Q17. GET 和 POST 有什么区别？HTTP 方法的“安全性”与“幂等性”怎么理解？（★★）

- **【直接背诵版】**：面试答 GET 和 POST，**千万不要停留在“GET 放 URL、POST 放 Body”的表面背诵**，要从协议语义与工程实践两层作答。第一，**底层传输一致**：两者都走 TCP，RFC 规范并没有硬性规定 URL 长度上限或禁止 GET 带 Body，那些差异（可收藏、浏览器回退不重提交、默认可缓存、URL 长度约 2KB~8KB 限制）主要是**浏览器和 Web 服务器的约定**。第二，**核心语义差异在安全性与幂等性**：HTTP 定义**安全（Safe）**指不改变服务端资源状态，**幂等（Idempotent）**指同一请求执行 1 次和执行 N 次对服务端资源的最终状态一致——`GET` 要求既安全又幂等，`PUT`/`DELETE` 语义幂等但不安全，而 `POST` 用于创建或触发带副作用操作，**既不安全也不幂等**。
- **【面试官追问与深挖】**：
  1. **网上常说“GET 发 1 个 TCP 包，POST 发 2 个 TCP 包（先发 Header 再发 Body）”，这是真的吗？**
     - **不准确，这是高频误区！** HTTP 规范从未要求 POST 分两次发。真实情况是，绝大多数场景下现代浏览器与 HTTP 客户端都会把 POST Header 和小 Body 合并发；只有在部分客户端开启 `Expect: 100-continue`（常用于大文件上传前先探服务端是否接受）或特定浏览器老版本实现里，才会先发 Header 等 `100 Continue` 再发 Body。
  2. **既然 `GET` 语义是只读幂等，如果把删除或扣款写成 `GET` 会有什么事故？**
     - 浏览器预加载、搜索引擎爬虫、CDN 缓存甚至用户刷新/转发链接都可能无意间触发该 URL，造成误删或重复扣费；因此写操作必须用 `POST`/`PUT`/`DELETE` 并在服务端配合幂等键或状态机兜底。
  3. **实际项目里 `POST` 接口网络超时重试会导致重复下单，怎么改造成幂等？**
     - 常见三板斧：① 客户端先领或自生成全局唯一 **Idempotency-Key（幂等令牌）**，服务端以 DB 唯一约束或 Redis+DB 状态表去重；② 利用业务天然唯一键（如 `(user_id, file_hash)`）；③ 更新/合并场景叠加**状态机条件更新（CAS）与单调围栏号**。
- **【如何引到项目上】**：EchoFrame 对分片上传的写接口主动做了幂等封装：[FileController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/FileController.java#L14-L25) 虽走 `POST /file/uploads` 与 `POST /{id}/merge`，但 [UploadSessions.start()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L35-L36) 会按 `(owner_id, file_hash, size_bytes, file_type)` 复用未过期上传会话，[UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L59-L64) 在已 `COMPLETE` 时直接幂等返回 `file_url` 并以 `fence` 围栏防并发重复合并。另在审计中也注意到 [VideoController.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/VideoController.java#L58-L61) 用了 `POST`（因内部夹带播放量自增写副作用），如做读写分离改造时应把只读查询拆回 `GET`。

---

### Q18. 什么是跨域（CORS）？简单请求与非简单请求（预检 OPTIONS）怎么区分？后端怎么安全配置？（★★）

- **【直接背诵版】**：跨域源于浏览器的**同源策略（SOP）**——只有**协议、域名、端口**三者完全一致才算同源，否则浏览器默认拦截前端 JS 读取跨站响应（注意：拦截发生在浏览器，请求本身可能已到达后端，所以 CORS 不是防 CSRF 的替代品）。**CORS（跨源资源共享）**是 W3C 标准，由服务端返回 `Access-Control-Allow-Origin` 等响应头授权放行。浏览器按风险把请求分为两类：第一，**简单请求**（`GET`/`HEAD`/`POST` + 仅常规头 + `Content-Type` 仅限 `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded`），直接发送并带 `Origin` 头。第二，**非简单请求**（如 `PUT`/`DELETE`、带 `Authorization` 头或 `application/json`），浏览器必须先发一次 **`OPTIONS` 预检请求**，服务端允许后才发正式请求。
- **【面试官追问与深挖】**：
  1. **每次非简单请求都要多一次 `OPTIONS` 预检，会多耗 1 个 RTT，怎么优化？**
     - 服务端在预检响应中设置 **`Access-Control-Max-Age`**（如 `3600` 秒），浏览器会按“源 + 方法 + 头”维度缓存预检结果，有效期内同类型请求不再发 `OPTIONS`；更彻底的架构解法是用 Nginx 同源反向代理把前后端收拢到同一域名端口下，根本不触发跨域。
  2. **开启 `Access-Control-Allow-Credentials: true` 允许携带 Cookie 时，配置有什么红线？**
     - 浏览器规范**严禁**同时返回 `Access-Control-Allow-Origin: *`，必须返回精确的单个可信域名（且不可无条件把任意请求头 `Origin` 原样反射回来，否则任意恶意站点都能借用户 Cookie 跨站读敏感接口）。
  3. **自定义响应头（如 `X-Trace-Id` 或 `Content-Disposition`）前端 JS 读不到怎么办？**
     - 浏览器默认只暴露 7 个安全基础响应头，服务端必须显式配置 **`Access-Control-Expose-Headers`** 把自定义头放行给前端。
- **【如何引到项目上】**：EchoFrame 的 [CorsConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CorsConfig.java#L11-L21) 在开发联调期用 `allowCredentials(true)` 搭配 `allowedOriginPatterns("*")` 规避了 Spring 禁止 `*` 的启动报错；但站在安全审计视角，这种通配反射任意 `Origin` 的写法不应直接暴露到公网——EchoFrame 生产实际通过 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L47-L63) 将前端静态页与 `/api/`、`/ws/` 统一在同源 443 端口反代，若对外开放独立跨域域名，需将 `allowedOriginPatterns` 收敛为显式域名白名单。

---

### Q19. HTTP 缓存机制是什么？强缓存与协商缓存的优先级与请求头怎么配合？（★★）

- **【直接背诵版】**：HTTP 缓存是降低带宽成本、压低首屏延迟和减轻源站压力的第一道防线，按是否需要向服务端发起请求分为**强缓存**和**协商缓存**两级，**强缓存优先级高于协商缓存**：
  1. **强缓存**：命中时浏览器直接从内存或磁盘读（`200 from memory/disk cache`），**不发网络请求**。核心响应头是 `Cache-Control`（优先级高于 HTTP/1.0 依赖本地时钟的 `Expires`），常用指令有 `max-age=秒`、`public/private`、`immutable`（强刷也不验证）、`no-cache`（跳过强缓存但走协商缓存）和 `no-store`（完全禁止缓存）。
  2. **协商缓存**：强缓存过期或配了 `no-cache` 时发请求向服务端核对；若资源未变，服务端返 **`304 Not Modified`**（无响应体），否则返 `200` + 新内容。校验有两组头：`ETag` / `If-None-Match`（内容指纹，精度高、优先级更高）和 `Last-Modified` / `If-Modified-Since`（秒级时间戳）。
- **【面试官追问与深挖】**：
  1. **为什么 `ETag` 优先级高于 `Last-Modified`？`Last-Modified` 有哪些局限？**
     - `Last-Modified` 精度只到秒（1 秒内多次修改感知不到），且某些场景文件被重新生成但内容没变也会刷新修改时间导致缓存白失效；`ETag` 基于内容摘要或版本指纹，判变更更精确（分布式集群需注意关闭依赖单机 inode 的默认 ETag 算法，防不同机器算出不同 ETag）。
  2. **`Cache-Control: no-cache` 和 `no-store` 面试最爱挖的坑是什么？**
     - 很多人望文生义以为 `no-cache` 是“不缓存”，其实 **`no-cache` 允许缓存副本，只是每次用前必须向服务端发协商请求校验新鲜度**；真正“彻底不存任何副本（适用于银行账单、敏感错误响应）”的是 **`no-store`**。
  3. **现代前后端分离 SPA 项目经典的静态资源缓存策略怎么配？**
     - 带内容哈希指纹的 JS/CSS/图片配超长强缓存（如 `max-age=31536000, immutable`）；而入口 `index.html` 配 `no-cache`，既保证发版立即生效，又让海量静态资源零回源。
- **【如何引到项目上】**：这套最佳实践在 EchoFrame 中完整落地：[nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L56-L63) 给 `/static/` 设 `public, max-age=31536000, immutable`，给入口 `/` 设 `no-cache`；业务媒体接口 [MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L42-L49) 与 [image()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L117-L122) 则对正常图片/视频设 `public, max-age=300`，而对 `400`/`404` 异常响应强制打 `CacheControl.noStore()`，防止 CDN 或浏览器把瞬时失败缓存下来。

---

### Q20. HTTP 分片传输（`Range` / `206`）与断点续传/视频拖拽播放是如何实现的？（★★）

- **【直接背诵版】**：HTTP/1.1 的范围请求（Range Requests）是视频进度条拖拽（Seek）、大文件多线程下载和断点续传的底层协议基础，核心依赖四个头和两个状态码：
  1. **服务端宣告能力**：在响应头返回 **`Accept-Ranges: bytes`**，告诉播放器或下载器支持按字节切片读取。
  2. **客户端发起分片请求**：请求头携带 **`Range: bytes=start-end`**（也支持 `bytes=500-` 读到末尾、或 `bytes=-500` 读最后 500 字节）。
  3. **服务端精准响应**：若范围合法，只从存储偏移处读取目标长度字节流式返回，状态码给 **`206 Partial Content`**，并带 `Content-Range: bytes start-end/total` 与分片长度 `Content-Length`；若范围非法或越界（如 `start >= total`），返回 **`416 Range Not Satisfiable`** 并附 `Content-Range: bytes */total`。
- **【面试官追问与深挖】**：
  1. **大文件断点续传到一半，如果源站文件被覆盖更新了，续传拼出来不就损坏了吗？怎么防？**
     - 客户端续传时可携带 **`If-Range`** 头（填首次下载拿到的 `ETag` 或 `Last-Modified`）。服务端对比一致才返回 `206` 分片；若文件已变动，则直接忽略 `Range` 返回 **`200 OK`** 重传完整新文件。
  2. **视频播放返回大文件流时，后端为什么不能把整个文件 `byte[]` 读进 JVM 堆再返回？**
     - 并发几十个高清视频请求就会迅速打爆堆内存引发 Full GC 甚至 OOM；工程上应使用流式边读边写（如 Spring `StreamingResponseBody` 配合对象存储 `offset/length` 流式拷贝），或生产高流量场景下签发短时预签名 URL 交由 CDN/对象存储直出。
- **【如何引到项目上】**：EchoFrame 的 [MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L126-L191) 完整手写了标准 HTTP Byte-Range 播放网关：先校验已发布视频引用并 `statObject` 获取总大小，再用正则解析 `bytes=(\d*)-(\d*)`（兼容后缀长度），越界直接调 `rangeNotSatisfiable()` 返 `416` + `bytes */size`，合法则用 MinIO `offset(start).length(contentLength)` 配合 `StreamingResponseBody` 流式写出，返回 `206`、`Accept-Ranges: bytes` 和 `Content-Range`。

---

### Q21. 什么是 TCP 的半连接队列（SYN Queue）和全连接队列（Accept Queue）？队列满了会怎样？（★★）

- **【直接背诵版】**：TCP 服务端在三次握手期间，内核会为每个监听端口维护**半连接队列**和**全连接队列**两个缓冲队列：
  1. **半连接队列（SYN Queue）**：存放收到第一次 `SYN`、已回 `SYN+ACK` 但尚未收到第三次 `ACK` 的连接（`SYN_RECV` 状态）。上限受 `tcp_max_syn_backlog`、`somaxconn` 和应用 `backlog` 共同影响。队列满时若开启 `tcp_syncookies` 会走无状态 Cookie 兜底，否则直接丢弃新 `SYN`。
  2. **全连接队列（Accept Queue）**：存放已完成三次握手（`ESTABLISHED`）、正等待应用程序调用 `accept()` 取走的连接。上限固定为 **`min(net.core.somaxconn, listen(fd, backlog))`**。队列满时的行为由 `tcp_abort_on_overflow` 决定：默认 `0` 会静默丢弃第三次 `ACK`，服务端按退避重传 `SYN+ACK`（易现偶发 1s/3s 建连毛刺）；设为 `1` 则直接回 `RST` 让客户端快速失败重试。
- **【面试官追问与深挖】**：
  1. **线上怎么一眼看出全连接队列有没有溢出？**
     - 执行 `ss -lnt` 看 `LISTEN` 套接字：`Send-Q` 是当前全连接队列最大容量，`Recv-Q` 是当前排队数，若 `Recv-Q` 持续逼近 `Send-Q` 说明应用 `accept()` 跟不上；再用 `netstat -s | grep -i listen` 看 `times the listen queue of a socket overflowed` 计数是否在持续增长。
  2. **明明在 Netty 里配了 `SO_BACKLOG = 2048`，为什么压测时全连接上限还是只有 128？**
     - 因为最终上限取 `min(somaxconn, backlog)`！老版本 Linux 内核 `net.core.somaxconn` 默认仅 128（Linux 5.4+ 才默认升到 4096），只改代码不调系统 `sysctl` 参数不会生效。
  3. **应用进程 `accept()` 变慢的常见根因是什么？**
     - 单线程同步做耗时业务阻塞了 `accept()` 循环、JVM 长时间 STW Full GC 暂停了所有线程，或 Boss 线程被错误复用去执行重计算任务。
- **【如何引到项目上】**：EchoFrame 的弹幕网关在 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L106-L108) 中把 Boss 线程与 Worker I/O 线程解耦，显式设置 `SO_BACKLOG = 1024`，并进一步把鉴权、Redis、MQ 投递移出 Worker 线程交给独立的 `messageGroup` 与 `preparationPool`（[NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L73-L88)），避免耗时操作拖慢连接受理与帧读取。

---

### Q22. TCP 的 Nagle 算法和延迟确认（Delayed ACK）叠加为什么会导致 40ms 延迟毛刺？怎么解决？（★★）

- **【直接背诵版】**：这是一个经典的网络性能“好心办坏事”案例。**Nagle 算法**为了减少小包首部占比（如 1 字节数据配 40 字节 TCP/IP 头），规定同一连接上最多只能有一个未被确认的小包在途，后续小包必须在发送缓冲里攒着，直到收到前一个包的 ACK 或攒够 1 个 MSS 才发。而**延迟确认（Delayed ACK）**为了减少纯 ACK 包数量，让接收方收到数据后默认**暂缓约 40ms**，盼着应用层刚好有响应数据可以顺路捎带回 ACK。当交互式写操作连续发出两个小包（Write-Write-Read 模式）时，发送端攒着包 2 死等包 1 的 ACK，接收端收到包 1 没攒够完整请求又在死等包 2，双方陷入僵持，白白卡死 **40ms** 直到延迟确认超时！解决方式就是在低延迟服务上显式开启 **`TCP_NODELAY = true`** 禁掉 Nagle，或合并为单次写入。
- **【面试官追问与深挖】**：
  1. **为什么平时发普通大包很少遇到这 40ms 延迟？**
     - 只要每次发送数据达到 MSS，或者应用层一次 `write` 把完整请求（Header + Body）合并写入 Socket，就不会触发 Nagle 的“小包等待”；典型踩坑点正是把 HTTP 头部和载荷分两次 `write` 发、且未关 Nagle。
  2. **既然关了 Nagle，高频小消息（如弹幕、监控打点）会不会引发大量小包导致 PPS（每秒包数）飙升？**
     - 会！所以工程上的标准答案不是“无脑放任小包”，而是**内核层关 Nagle（消除不可控 40ms 毛刺），应用层自己做可控的批量聚合发送**（按时间窗或字节阈值合并，延迟完全在业务可控预算内）。
- **【如何引到项目上】**：EchoFrame 的弹幕系统就是按这个思路设计的：[NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L110) 显式打开 `ChannelOption.TCP_NODELAY = true` 禁掉内核 Nagle 避免单条回执卡顿；同时在广播层通过 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L46-L49) 在用户态按 `100ms / 50条 / 16KB` 把房间弹幕合批成单帧扇出，既可控延迟又压低了内核系统调用与网络 PPS。

---

### Q23. 什么是四层负载均衡与七层负载均衡？Nginx 反向代理与 LVS 各适用于什么场景？（★★）

- **【直接背诵版】**：四层与七层负载均衡的核心分水岭在于**“是否终结传输层连接并解析应用层报文”**：
  1. **四层负载均衡（传输层，如 LVS、Nginx Stream）**：只看 `IP + 端口` 做转发决策，不解析 HTTP 内容。尤其是 **LVS DR（直接路由）模式**，只改目标 MAC 地址将请求送给后端，响应直接由后端回给客户端，吞吐极高（单机百万级并发）、资源消耗极低，但无法按 URL、Header 或 Cookie 路由。
  2. **七层负载均衡（应用层，如 Nginx HTTP、Envoy）**：代理先与客户端完成 TCP/TLS 握手，解出完整 HTTP 报文后再按路径、域名、Cookie 路由到后端，支持 HTTPS 卸载、灰度发布、限流防刷与静态压缩，但需维护前后两段连接，CPU/内存消耗更高。
  3. **大厂标准分层**：外网入口采用 **DNS → LVS/DPDK 四层集群抗海量流量 → Nginx/Envoy 七层集群做精细路由与安全卸载 → 业务服务**。
- **【面试官追问与深挖】**：
  1. **LVS 的 NAT、DR、FullNAT 三种模式核心区别是什么？**
     - **NAT**：改写目标 IP，请求和响应都经 LVS，回程带宽成瓶颈；**DR**：改写目标 MAC，要求 RS 与 LVS 同二层子网且 RS 在 `lo` 口配 VIP 并抑 ARP，回程直出客户端吞吐最高；**FullNAT**：同时改源 IP 和目标 IP，突破跨网段限制（阿里/字节大规模集群常用，需借助 TOA 内核模块把真实客户端 IP 塞进 TCP Option 透传给后端）。
  2. **经过多层 Nginx 反向代理后，后端怎么安全获取客户端真实 IP？`X-Forwarded-For` 能直接信任吗？**
     - 不能无条件信任客户端自带的 `X-Forwarded-For`（极易伪造绕过限流）；必须由最外层可信网关覆盖写入 `X-Real-IP` 或从右往左剥离可信代理网段，只信任最后一个不可信跳的 IP。
- **【如何引到项目上】**：EchoFrame 的 [nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L8-L63) 发挥了七层网关的全部优势：统一终结 TLS 1.2/1.3 与 HTTP/2、屏蔽 `/api/internal/` 内部接口（直接返回 `404`）、按前缀分流 `/api/` 与 `/ws/bulletScreen/`，并在 `/upload-storage/tianmu-upload` 入口（[nginx.conf](../../EchoFrame/deploy/site/nginx.conf#L29-L35)）主动清空 `Authorization` 和 `Cookie` 头，防止用户凭证透传泄漏给对象存储 MinIO。

---

### Q24. TCP KeepAlive 和应用层心跳有什么区别？为什么长连接系统不能只靠 TCP KeepAlive？（★）

- **【直接背诵版】**：TCP KeepAlive 和应用层心跳虽然都叫“保活”，但工作层级与探测能力完全不同，**长连接系统绝不能只依赖 TCP KeepAlive**。第一，**默认周期太长**：Linux 内核默认连接空闲 **7200 秒（2 小时）** 才发首次探测包，每 75 秒重试一次、共 9 次，发现一条死链要 2 小时以上，对即时通讯和弹幕完全不可接受。第二，**无法感知应用层假死**：TCP KeepAlive 由操作系统内核代答，哪怕 Java 进程已经 Full GC 卡死、业务线程池耗尽、或者用户登录态早已失效，内核照样正常回复 ACK。第三，**易被中间设备干扰**：不少公网 NAT 网关或代理在几分钟无流量后就会回收映射表。因此工程上必须用**短周期应用层心跳**（WebSocket Ping/Pong 或业务心跳包），内核 `SO_KEEPALIVE` 仅作底层兜底。
- **【面试官追问与深挖】**：
  1. **长连接应用层心跳间隔一般怎么定？为什么不能设 1 秒一次？**
     - 通常定在 **30~60 秒**，核心约束是**严格小于链路中最短的 NAT / Nginx 代理空闲超时**（如 Nginx 默认 60s 或自定义 75s）；设得太密（如 1 秒）在百万连接下会产生每秒百万级心跳包，白白烧光服务端 CPU 和移动终端电量。
  2. **心跳应该由客户端发还是服务端发？**
     - 常见是客户端定时发 Ping、服务端监控读空闲（`READER_IDLE`）超时主动踢人，减轻服务端维护海量定时器的压力；或像 EchoFrame 这样在读空闲触发时由服务端发 `PingWebSocketFrame` 探测对端，连续无响应即回收资源。
- **【如何引到项目上】**：两个项目都有清晰的应用层保活机制：EchoFrame 在 [NettyService.run()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L111) 开启 `SO_KEEPALIVE` 兜底，但核心靠 [NettyService.configurePipeline()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L136) 的 `IdleStateHandler(60s)` 配合 [WebSocketHandler.userEventTriggered()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L286-L287) 发送 `PingWebSocketFrame`（严卡在 Nginx `proxy_read_timeout 75s` 以内）；PaperPilot 的 SSE 流则在 [server.py `task_events()`](../../paperpilot/web/server.py#L1886-L1888) 每 30 秒推 `: keep-alive\n\n` 保活。

---

### Q25. 什么是 HTTP 长连接（Keep-Alive）和 TCP KeepAlive？Nginx 到后端为什么容易连接数暴涨或偶发 `502`？（★）

- **【直接背诵版】**：这两个名字极像的概念千万别混：第一，**HTTP `Keep-Alive`** 是应用层的**连接复用机制**，让同一条 TCP 连接连续处理多个 HTTP 请求/响应，大幅减少三次握手和 `TIME_WAIT`；第二，**TCP `KeepAlive`** 是传输层的**保活探测机制**，用来检测空闲对端是否还活着。线上 Nginx 反向代理最常踩两个坑：一是 Nginx 对上游默认走 **HTTP/1.0 短连接**，高并发下会在 Nginx 与后端之间瞬间堆满数万 `TIME_WAIT` 导致端口耗尽；二是开启上游长连接池（`upstream keepalive`）后，若 **Nginx 空闲超时大于后端服务（如 Tomcat）超时**，就会出现后端刚发 `FIN` 关闭连接、Nginx 恰好拿这条连接发新请求的竞态，直接触发偶发 **`502 Bad Gateway`**。
- **【面试官追问与深挖】**：
  1. **在 Nginx 里正确开启上游长连接复用，需要配哪三句？**
     - ① 在 `upstream` 块里配 `keepalive <数量>` 和 `keepalive_timeout`；② 在 `location` 中设 **`proxy_http_version 1.1`**；③ 设 **`proxy_set_header Connection ""`**（清空浏览器发来的 `close` 头，避免破坏长连接复用）。
  2. **怎么规避上游长连接半关闭竞态引发的偶发 `502`？**
     - 黄金法则是让**上游代理的 `keepalive_timeout` 略小于后端服务器的 `keepAliveTimeout`**（例如 Nginx 设 55s、Tomcat 设 60s），确保永远由代理侧先优雅淘汰空闲连接；同时对幂等请求可谨慎配 `proxy_next_upstream` 摘除重试。

---

### Q26. ARP、ICMP 和 NAT 协议分别解决什么问题？`ping` 和 `traceroute` 底层原理是什么？（★）

- **【直接背诵版】**：这三个基础协议支撑了 IP 网络的寻址、诊断与地址复用：
  1. **ARP（地址解析协议）**：工作在网络层与数据链路层之间，解决“已知目标 IP、求局域网内 MAC 地址”的问题——先查本机 ARP 缓存，未命中则局域网广播 ARP Request，目标机单播回 ARP Reply 告知 MAC。
  2. **ICMP（网际控制报文协议）**：依附于 IP 层，传递网络差错与诊断控制信息（如目标不可达、超时）。**`ping`** 发送 `ICMP Echo Request` 等对端回 `Echo Reply` 测连通与 RTT；**`traceroute`** 利用 IP 首部的 **`TTL`（生存时间）**，依次发 `TTL = 1, 2, 3...` 的探测包，每到一跳路由器 `TTL` 减为 0 就会丢包并回 **`ICMP Time Exceeded`**，从而勾勒出整条路由路径。
  3. **NAT / NAPT（网络地址端口转换）**：在出口网关维护 `(内网 IP:Port) <-> (公网 IP:Port)` 映射表，让海量内网设备共享少量 IPv4 公网地址并隐藏内网拓扑。
- **【面试官追问与深挖】**：
  1. **为什么跨网段访问百度时，抓包看到的以太网目标 MAC 不是百度服务器的 MAC？**
     - MAC 地址只在**当前二层局域网广播域内**有效。每一跳转发时，**源/目标 IP 地址全程不变（无 NAT 时）**，但**源/目标 MAC 地址每经过一个路由器都会重新封装为下一跳的 MAC**。
  2. **为什么有时目标服务器明明能正常访问网页，但 `ping` 却不通？**
     - 出于防扫描和防 ICMP Flood 考量，云厂商安全组或宿主机防火墙常默认禁掉了 ICMP Echo 请求；此时应改用 `tcping`、`nc -zv` 或 `curl` 直接探测业务端口连通性。

---

### Q27. 线上出现接口超时、连接重置（`RST`）或大面积 `502`/`504`，如何按网络分层快速排查？（★）

- **【直接背诵版】**：线上网络故障切忌盲猜，应按**“先定现象归因 → 再分层抓证据”**四步定位：
  1. **看错误类型缩小范围**：`504` 是网关等上游响应超时（查上游慢 SQL/锁/线程池打满）；`502` 多是上游进程崩溃、端口未起或长连接复用撞上对端关闭收 `RST`；`Connection reset by peer` 说明收到了对方发来的 TCP **`RST`** 复位包（如向已关 Socket 写、全连接溢出且 `tcp_abort_on_overflow=1`、或 NAT/防火墙强制掐断）。
  2. **查主机连接与队列状态**：用 `ss -antp` 看 `TIME_WAIT` / `CLOSE_WAIT` / `SYN-RECV` 分布，用 `ss -lnt` 和 `netstat -s` 看全连接队列溢出与 TCP 重传率。
  3. **做分段耗时测量**：用 `curl -w` 拆出 DNS、TCP 建连、TLS 握手、TTFB（首字节等待）各自耗时，迅速区分是“网络慢”还是“服务端算得慢”。
  4. **抓包与代码联动**：极端疑难用 `tcpdump` 导出并用 Wireshark 看重传、`ZeroWindow` 和 `RST` 发出方，同步对照应用线程栈与分段埋点日志锁定根因。
- **【面试官追问与深挖】**：
  1. **什么情况下内核或设备会发出 TCP `RST` 包？（说出至少 4 种）**
     - ① 连接目标端口未监听；② 向已经关闭的对端连接继续写入数据；③ 全连接队列溢出且开启 `tcp_abort_on_overflow=1`；④ 服务端设置 `SO_LINGER(on, 0)` 强制丢缓冲发 `RST` 关闭；⑤ 中间防火墙/NAT 映射超时淘汰连接后收到旧流报文直接回 `RST`。
  2. **如何区分一个慢接口到底是网络 RTT 抖动，还是后端业务队列排队？**
     - 看 `curl` 的 `time_connect`（纯 TCP 握手，反映网络 RTT）对比 `time_starttransfer - time_pretransfer`（纯服务端处理 + 排队耗时）；同时结合服务端全链路分段监控即可一锤定音。
- **【如何引到项目上】**：EchoFrame 在弹幕高并发扇出排障中，没有靠盲猜网络，而是在 [RoomBatchBroadcaster.Broadcast.complete()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L306-L329) 记录了结构化慢日志 `danmaku_slow`，把每条慢弹幕精确拆解为 `ws_queue_ms`、`auth_ms`、`mq_ms`、`batch_wait_ms`、`broadcast_write_ms` 以及 `non_writable`（发送水位阻塞数）和 `failed_writes`，能直接区分是鉴权/MQ 抖动还是下游慢连接反压。

---

## 四、一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | 输入 URL 全过程 | URL 解析/强缓存 → DNS 递归迭代 → TCP 三次握手 → TLS 握手 → HTTP 网关代理处理 → 浏览器渲染 → 连接复用/四次挥手。 |
| **Q2** | TCP 三次握手与 SYN Flood | 确双工、同步 ISN、挡滞留旧 SYN（两次会建无效连接，四次没必要因 SYN+ACK 合并）；SYN Flood 靠 `tcp_syncookies` + 扩队列缓解。 |
| **Q3** | TCP 四次挥手与为何可三次 | 全双工双向独立关闭，被动方先回 ACK 发完余数再发 FIN；无待发数据 + Delayed ACK 可合并成三次；`FIN_WAIT_2` 孤儿连接受 `tcp_fin_timeout` 兜底。 |
| **Q4** | `TIME_WAIT` 与 `CLOSE_WAIT` | 主动关进 `TIME_WAIT` 等 2MSL（兜底末 ACK + 消旧包），治理靠长连接复用/`SO_REUSEADDR`；被动关堆 `CLOSE_WAIT` 是业务未 `close()` 泄漏。 |
| **Q5** | TCP 可靠传输机制 | 校验和 + 字节序号 Seq/累计 ACK + 动态 RTO 超时重传（指数退避）+ 3 次 dup ACK 快重传 + SACK 精准补洞 + 滑窗/流控/拥塞控制。 |
| **Q6** | 流量控制 vs 拥塞控制 | 流控端到端靠接收端 `rwnd`（零窗口探测防死等）；拥塞控制全局视角靠 `cwnd`（慢启动→拥塞避免→快重传→快恢复；BBR 测带宽 RTT 非丢包驱动）。 |
| **Q7** | TCP 粘包拆包与解法 | TCP 面向无边界字节流，属应用层边界划分问题；4 解法：定长、分隔符（SSE `\n\n`）、长度前缀（主流/WS 帧长）、自描述协议（HTTP）。 |
| **Q8** | HTTPS 与 TLS 1.2/1.3 握手 | ECDHE 非对称协密钥 + 对称 AEAD 传数据 + CA 信任链防中间人；TLS 1.2 需 2-RTT，TLS 1.3 首包带 `key_share` 缩至 1-RTT 且强制 PFS。 |
| **Q9** | HTTP 1.0/1.1/2.0/3.0(QUIC) | 1.0 短连；1.1 长连但有应用层队头阻塞；2.0 二进制多路复用+HPACK 但有 TCP 队头阻塞；3.0 QUIC 基于 UDP 独立流重传+1/0-RTT+连接迁移。 |
| **Q10** | HTTP 核心状态码辨析 | `206/416` Range 分片与越界；`301/302` 可改方法而 `308/307` 保留；`304` 协商缓存；`401` 未认证/`403` 无权限/`429` 限流；`502` 坏网关/`503` 不可用/`504` 超时。 |
| **Q11** | Cookie/Session/Token/JWT | Cookie 客户端载体（`HttpOnly/Secure/SameSite`）；Session 服务端状态；JWT 自包含签发易扩但难主动吊销，生产用 JWT 验签 + Redis 在线态（EchoFrame）。 |
| **Q12** | WebSocket 原理、帧与心跳 | HTTP/1.1 `Upgrade` + `Sec-WebSocket-Key` 返回 `101` 切帧；帧头含 FIN/Opcode/MASK/长度；60s `PingWebSocketFrame` 配合 Nginx `75s` 超时，凭证放私有帧。 |
| **Q13** | SSE vs WS vs 长短轮询 | 短轮询耗空转、长轮询降空转仍带头；SSE 基于 HTTP 单向流式+原生 `Last-Event-ID` 续传（PaperPilot）；WS 全双工高频双向推送（EchoFrame）。 |
| **Q14** | OSI 七层与 TCP/IP 四层 | 应表会→应用(Nginx)、传(TCP/UDP, LVS)、网(IP/ICMP, 路由器)、链物(Ethernet/MAC, 交换机)；`MSS = MTU(1500) - 20 - 20 = 1460`。 |
| **Q15** | DNS 解析与 UDP/TCP 切换 | 浏览器→OS/`hosts`→Local DNS(递归)→根/TLD/权威(迭代)；默认 UDP 53 低延迟，超 512B(`TC=1`) 或主从区域传送切 TCP；Nginx 用 `resolver` 动态刷新。 |
| **Q16** | TCP vs UDP 与可靠 UDP | TCP 面向连接字节流强可靠 20B 头一对一；UDP 无连接数据报 8B 头支持多播；可靠 UDP(QUIC/KCP) 在应用层自建序号/ACK/SACK/重传与拥塞控制。 |
| **Q17** | GET vs POST 与幂等性 | 底层同为 TCP，核心差在安全与幂等语义（GET 安全幂等，POST 非幂等）；破除“POST 必发两包”误区；EchoFrame 用业务键/状态机把上传 POST 做成幂等。 |
| **Q18** | 跨域 CORS 与安全配置 | 浏览器同源策略拦截；非简单请求（如带 `Authorization`/JSON）先发 `OPTIONS` 预检，用 `Max-Age` 缓存；带凭证严禁 `*`，生产宜用白名单或 Nginx 同源反代。 |
| **Q19** | HTTP 强缓存与协商缓存 | 强缓存优先（`Cache-Control: max-age/immutable` 不回源）；失效或 `no-cache` 走协商缓存（`ETag` 优先于 `Last-Modified`，未变返 `304`）；`no-store` 才禁止存储。 |
| **Q20** | HTTP Range 206 分片传输 | `Accept-Ranges: bytes` + `Range: bytes=start-end` → 合法返 `206` + `Content-Range`，越界返 `416`，`If-Range` 防文件变更错拼（EchoFrame `MediaController`）。 |
| **Q21** | 半连接与全连接队列 | 半连接队列存 `SYN_RECV`（满走 syncookies）；全连接队列存待 `accept` 的 `ESTABLISHED`，上限 `min(somaxconn, backlog)`，满按 `tcp_abort_on_overflow` 丢 ACK 或回 RST。 |
| **Q22** | Nagle + 延迟确认 40ms 毛刺 | Write-Write-Read 小包触发 Nagle 攒包等 ACK、对端 Delayed ACK 40ms 攒包等响应形成僵持；开 `TCP_NODELAY` 禁内核 Nagle，应用层自主合批（`RoomBatchBroadcaster`）。 |
| **Q23** | 四层 vs 七层负载均衡 | 四层(LVS DR/NAT/FullNAT) 看 IP+端口高吞吐；七层(Nginx/Envoy) 终结 TLS 解 HTTP 做路径路由与安全卸载；架构为 DNS → L4 → L7 → 业务。 |
| **Q24** | TCP KeepAlive vs 应用层心跳 | 内核 KeepAlive 默认 2 小时且测不出进程假死/鉴权过期；必须用短周期应用层心跳（EchoFrame 60s Ping、PaperPilot 30s `: keep-alive`），内核仅兜底。 |
| **Q25** | HTTP Keep-Alive 与 502 竞态 | HTTP Keep-Alive 复用 TCP 减 `TIME_WAIT`；Nginx 代理上游需配 HTTP/1.1 + `Connection ""` + 上游保活超时略小于后端，避免半关闭竞态偶发 `502`。 |
| **Q26** | ARP / ICMP / NAT 与排障工具 | ARP 局域网 IP 查 MAC（跨网段查网关 MAC）；ICMP 支撑 `ping`(Echo) 与 `traceroute`(递增 TTL)；NAT 端口映射解 IPv4 枯竭并决定长连需短心跳保映射。 |
| **Q27** | 线上 RST / 502 / 504 排查 | 分清 `504`(超时) / `502`(坏上游/断连) / `RST`(端口未启、写已关连、队列满、NAT 掐断)；`ss` + `curl -w` + `tcpdump` + 服务端分段慢日志（`danmaku_slow`）定位。 |
