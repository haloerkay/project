# 专题 03：JVM 内存、类加载、GC 与排错（可直接背诵版）

> **适用口径**：默认基于 **JDK 17**（EchoFrame 业务服务运行基线），涉及 JDK 8 / 11 / 14 / 15 / 21 的关键行为差异均在文中显式标注。  
> **使用建议**：先背熟 `★★★`（Q1–Q13）的【直接背诵版】并练熟【如何引到项目上】的衔接话术，再攻克 `★★`（Q14–Q22）与 `★`（Q23–Q26）。文中所涉项目引用均严格区分**源码事实**、**工程推断**与**改进建议**。

---

## 一、专题知识框架

```mermaid
flowchart LR
    JVM["JVM 核心知识体系 (JDK 17)"]

    JVM --> MEM["1. 运行时内存与对象"]
    JVM --> CL["2. 类加载与执行引擎"]
    JVM --> GC["3. 垃圾回收体系"]
    JVM --> OPS["4. 线上排错与调优"]

    MEM --> MEM1["运行时数据区\n栈/PC/本地栈 + 堆/元空间"]
    MEM --> MEM2["对象创建与内存布局\nMarkWord/Klass/实例/对齐"]
    MEM --> MEM3["内存分配策略\nTLAB/逃逸分析/大对象"]
    MEM --> MEM4["堆外内存 DirectMemory\nCleaner 与 Netty ByteBuf"]

    CL --> CL1["类加载 5 阶段\n加载/验证/准备/解析/初始化"]
    CL --> CL2["双亲委派与打破\nSPI/Tomcat/FatJar"]
    CL --> CL3["类卸载与 Metaspace 治理"]
    CL --> CL4["JIT 分层编译与方法内联"]

    GC --> GC1["存活判定与四种引用\n可达性分析/GC Roots/ThreadLocal"]
    GC --> GC2["GC 算法与分代假说\n清除/复制/整理/RSet"]
    GC --> GC3["三色标记与并发读写屏障\nCMS 增量更新 vs G1 SATB"]
    GC --> GC4["回收器与停顿机制\nParallel/CMS/G1/ZGC + STW/SafePoint"]

    OPS --> OPS1["OOM 类型与保现场排查\nHeap/Metaspace/Direct/Thread"]
    OPS --> OPS2["CPU 飙高定位\ntop -Hp + jstack + jstat"]
    OPS --> OPS3["排查工具箱\njps/jstat/jmap/jstack/jcmd/Arthas"]
    OPS --> OPS4["容器化 JVM 参数规划\nHeap/Metaspace/Direct/CPU 核数"]
```

---

## 二、项目高频联动 Top 5

1. **问堆外内存 / Netty 泄漏 → 引到弹幕广播与入站拒绝释放**：广播帧在 [RoomBatchBroadcaster.Shard.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L94-L109) 用 `retainedDuplicate()` 共享底层缓冲并在 `finally` 中 `release()`；入站池化帧在 [TimedDanmakuFrame.Stamp.channelRead()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L21-L33) 遇到队列拒绝时显式 `timed.release()`，降低引用计数泄漏风险。
2. **问运行时内存 / 容器化 JVM 参数 → 引到 640MB 容器的内存配额**：业务容器 `mem_limit: 640m`（[compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L70-L73)），启动脚本配 `-Xms64m -Xmx256m -XX:MaxMetaspaceSize=160m -XX:ActiveProcessorCount=2 -XX:+ExitOnOutOfMemoryError`（[business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7)），预留原生内存防 cgroup OOM Kill，并可补充指出补齐 `MaxDirectMemorySize` 与 HeapDump 的改进建议。
3. **问 OOM 与大对象治理 → 引到有界缓存、流式转发与分片直传**：在 256MB 小堆下通过 [MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L18-L53) 16MiB 字节上限 LRU、[MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L169-L177) 流式转发与 [UploadPolicy.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L10-L12) 5MiB 分片直传 MinIO，缓解堆溢出与 G1 Humongous 大对象冲击。
4. **问四种引用与 `ThreadLocal` 泄漏 → 引到请求态鉴权上下文**：鉴权未在业务层手写 `ThreadLocal` 存用户 ID，而是由 [JWTInterceptor.preHandle()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L69) 先清空再写入 `HttpServletRequest` 属性、由 [CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L10-L20) 读取，依托框架请求生命周期清理，减少漏 `remove()` 隐患。
5. **问双亲委派如何打破 → 引到 JDBC SPI 与 Spring Boot Fat Jar**：项目依赖 `mysql-connector-java`（[pom.xml](../../EchoFrame/pom.xml#L58-L60)、[application.yml](../../EchoFrame/src/main/resources/application.yml#L6)）走 JDBC SPI + TCCL 加载驱动；[TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L14) 打包为 Spring Boot 3.5.4 Fat Jar，由 `LaunchedClassLoader` 加载嵌套 JAR。

---

## 三、高频面试题精讲（按面试频率从高到低）

### Q1. 说一下 JVM 的运行时数据区，哪些是线程私有的，哪些是线程共享的？（★★★）

- **【直接背诵版】**：按《Java 虚拟机规范》，JVM 运行时数据区按归属分为**线程私有**和**线程共享**两类，共 5 个区域。线程私有区随线程创建与销毁，不参与 GC，包括：**1）程序计数器**，记录当前线程执行的字节码行号，是唯一不会抛 OOM 的区域；**2）虚拟机栈**，每次方法调用压入一个栈帧，存局部变量表、操作数栈、动态链接和返回地址；**3）本地方法栈**，服务 `native` 方法（HotSpot 将其与虚拟机栈合一）。线程共享区随进程创建，是 GC 主战场，包括：**4）堆**，存放对象实例与数组（JDK 7+ 字符串常量池和静态变量也迁入堆）；**5）方法区**，存类元数据与运行时常量池，JDK 8+ HotSpot 用本地内存的**元空间**取代永久代。另外 NIO/Netty 使用的**直接内存**虽不在规范内，但也占进程内存且会 OOM。
- **【面试官追问与深挖】**：
  - **追问 1：执行 `native` 方法时程序计数器存什么？为什么它是线程私有的？** 线程上下文切换后需靠它恢复各自执行位置；执行 Java 方法时记录字节码指令地址，执行 `native` 方法时值为 `Undefined`（空）。
  - **追问 2：Class 常量池、运行时常量池和 StringTable 有何区别？** Class 常量池在磁盘 `.class` 中存字面量与符号引用；类加载后进入方法区成为运行时常量池；StringTable 是全局字符串驻留表，JDK 7+ 位于堆中以便随 GC 回收。
  - **追问 3：堆中所有对象都是线程共享分配的吗？** 逻辑上共享，但为减少分配竞争，每个线程在 Eden 区有私有的 **TLAB**（分配时私有，分配后共享）；经逃逸分析标量替换的对象甚至不会在堆上分配。
- **【如何引到项目上】**：EchoFrame 业务容器 `mem_limit: 640m`（[compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L73)），启动配 `-Xmx256m -XX:MaxMetaspaceSize=160m`（[business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7)），余量留给线程栈、CodeCache 和 Netty 直接内存，降低触发 cgroup OOM Killer 的风险。

---

### Q2. JVM 如何判断一个对象是垃圾？可达性分析的 GC Roots 有哪些？（★★★）

- **【直接背诵版】**：HotSpot 采用**可达性分析算法**而非引用计数法。引用计数虽然判定及时，但每次赋值都要维护计数且无法解决**循环引用**问题（A、B 互指但外部不可达，计数永不为 0）。可达性分析从一组 **GC Roots** 根对象出发沿引用链遍历，不可达的对象即被标记为可回收。常见 GC Roots 有 5 类：**1）虚拟机栈帧局部变量表**引用的对象；**2）方法区类静态属性**（`static` 字段）引用的对象；**3）方法区常量**（如字符串常量池）引用的对象；**4）本地方法栈 JNI** 引用的对象；**5）JVM 内部常驻对象**，如 `synchronized` 持有的锁对象、活跃线程对象和系统类加载器。分代局部回收时还会将跨代记忆集（RSet）临时并入根集。
- **【面试官追问与深挖】**：
  - **追问 1：不可达对象会立刻被回收吗？`finalize()` 还能用吗？** 不会，至少经历两次标记：覆写了 `finalize()` 且未执行过时会被放入 `F-Queue` 尝试一次“自救”；但 `finalize()` 耗时不可控，JDK 9 起已 `@Deprecated`、JDK 18 标记待移除，生产应改用 `try-with-resources` 或 `Cleaner`。
  - **追问 2：Python 为何仍采用引用计数？** CPython（如 PaperPilot 运行时）以引用计数为主实现即时释放，同时叠加**分代标记-清除（`gc` 模块）**专门回收容器对象的循环引用，用双机制兜底。
  - **追问 3：枚举 GC Roots 要扫整个栈和堆吗？** HotSpot 是准确式 GC，利用 **OopMap** 直接记录栈帧和对象里哪些偏移存的是引用，安全点暂停后查 OopMap 即可快速枚举。
- **【如何引到项目上】**：EchoFrame 中 [BitMapBloomUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11) 的 `static final` 布隆过滤器属于静态属性 GC Root，会常驻老年代；[RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L32) 的 `rooms` 表则在连接关闭时通过 [leave()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L183-L201) 清理空房间断开引用链。

---

### Q3. 常见的垃圾回收算法有哪些？为什么现代 JVM 普遍采用分代收集？（★★★）

- **【直接背诵版】**：经典 GC 算法有 3 种：**1）标记-清除**先标记再清除，速度快、不移动对象，但会产生**内存碎片**，容易让大对象提前触发 Full GC；**2）标记-复制**只把存活对象紧凑复制到空闲区后清空原区，无碎片、效率高，但需要预留空闲空间，存活率高时复制成本剧增；**3）标记-整理**标记后把存活对象向一端压缩再清理边界外空间，无碎片且无需半区浪费，但移动对象并更新引用导致 STW 较长。现代 JVM 普遍采用**分代收集**，核心依据是三条假说：**弱分代假说**（绝大多数对象朝生夕死）、**强分代假说**（熬过越多次 GC 越难消亡）和**跨代引用假说**（跨代引用极少）。因此新生代用**复制算法**（Eden:S0:S1 默认 8:1:1，仅空置 10%），老年代存活率高，改用**标记-清除或标记-整理**。
- **【面试官追问与深挖】**：
  - **追问 1：Survivor 只有 10%，一次 Minor GC 存活对象装不下怎么办？** 触发**空间分配担保机制**，直接将装不下的存活对象晋升老年代；因此新生代复制算法依赖老年代兜底。
  - **追问 2：老年代对象引用新生代对象时，Young GC 要扫全老年代吗？** 不需要。JVM 通过**记忆集（RSet）+ 卡表（Card Table，每卡页 512B）**，用写屏障把存在跨代引用的老年代卡页标脏，Young GC 只扫脏卡页即可。
  - **追问 3：为什么 ZGC 在 JDK 17 不分代，JDK 21 又加回分代？** 单代 ZGC 实现简单但高分配速率下需频繁扫全堆，CPU 与内存开销偏高；JDK 21 引入**分代 ZGC**（`-XX:+ZGenerational`）重新利用弱分代假说，显著降低停顿风险与内存开销。
- **【如何引到项目上】**：EchoFrame 弹幕路径在 [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L60) 与 [RoomBatchBroadcaster.flush()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L247-L265) 持续产生短命 JSON 字符串和临时 `byte[]`，通过 100ms / 50 条的窗口尽快刷出释放，让它们大多在新生代复制回收，减轻老年代压力。

---

### Q4. 讲一下常见的垃圾回收器，重点对比 CMS 和 G1 的原理与区别？（★★★）

- **【直接背诵版】**：HotSpot 垃圾回收器大致分四类：单线程的 **Serial**、吞吐优先的 **Parallel**（JDK 8 默认）、低停顿并发老年代收集器 **CMS**（JDK 14 移除）、兼顾吞吐与可控停顿的 **G1**（JDK 9–17 默认），以及超大堆亚毫秒停顿的 **ZGC**。**CMS 与 G1 的 4 个核心区别**：**1）范围**：CMS 只收老年代（配 ParNew），G1 整堆管理，物理切分为等大 **Region**、逻辑保留分代；**2）算法**：CMS 是**标记-清除**，易产生内存碎片；G1 整体**标记-整理**、Region 间**复制**，基本无碎片；**3）停顿目标**：CMS 停顿不可预测，G1 建立**停顿预测模型**（`-XX:MaxGCPauseMillis` 默认 200ms），Mixed GC 优先回收垃圾最多、性价比最高的 Region；**4）并发防漏标**：CMS 用增量更新（写后屏障），G1 用 SATB 原始快照（写前屏障），最终重标 STW 更短。
- **【面试官追问与深挖】**：
  - **追问 1：CMS 的 4 个阶段和三大硬伤是什么？** 初始标记（STW）→ 并发标记 → 重新标记（STW）→ 并发清除。三大硬伤：① 抢占业务 CPU；② 无法回收**浮动垃圾**，老年代满时触发 `Concurrent Mode Failure` 退化为单线程 Serial Old 导致长 STW；③ 标记-清除产生碎片。
  - **追问 2：什么场景下 G1 表现反而不如 Parallel GC？** G1 的 RSet 内存开销约占堆的 10%–20% 且读写屏障有吞吐损耗；在**小堆（< 2GB）或纯吞吐批处理**任务中 Parallel GC 往往吞吐更高，G1 在 4GB–64GB 堆时优势更明显。
  - **追问 3：JDK 8 到 JDK 17 的默认 GC 有何变化？** JDK 8 默认 Parallel；JDK 9 起默认切换为 **G1**；JDK 10 将 G1 退化 Full GC 升级为多线程并行；JDK 14 正式移除 CMS。
- **【如何引到项目上】**：EchoFrame 运行于 JDK 17（[Dockerfile.business](../../EchoFrame/deploy/Dockerfile.business#L2)），默认 G1 GC。在 `-Xmx256m`（[business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7)）下单个 Region 为 1MB，源码通过 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L40-L48) 将批次限制在 16KB–64KB、[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L88) 限制缓存缩略图 ≤ 1MB，减少大数组冲入 G1 Humongous 区。

---

### Q5. 类加载的全过程是怎样的？双亲委派模型的工作流程和作用是什么？（★★★）

- **【直接背诵版】**：类加载分为 **5 个阶段**（验证、准备、解析统称“连接”）：**1）加载**：按全限定名读取 `.class` 字节流，在方法区生成类元数据、在堆生成 `Class` 对象；**2）验证**：校验魔数 `0xCAFEBABE` 与字节码安全性；**3）准备**：为 `static` 变量分配内存并赋**零值**（`static final` 编译期常量在此阶段直接赋终值）；**4）解析**：将常量池符号引用替换为直接引用；**5）初始化**：执行 `<clinit>()` 完成静态变量真正赋值与静态块执行。**双亲委派模型**指类加载器收到请求后先逐层向上委派给父加载器（App → Platform/Ext → Bootstrap），只有父加载器在其路径找不到时，子加载器才尝试加载。它有两大作用：**避免同一个类被重复加载**，以及**防止核心类（如 `java.lang.String`）被恶意替换篡改**。
- **【面试官追问与深挖】**：
  - **追问 1：JDK 9 之后三层类加载器有什么变化？** JDK 9 引入 JPMS 模块化后，**PlatformClassLoader** 替代了 ExtensionClassLoader；且类加载器之间的父子关系是通过 `parent` 属性组合实现的，不是类继承关系。
  - **追问 2：哪些访问属于“被动引用”，不会触发类初始化 `<clinit>()`？** ① 通过子类引用父类静态字段（只初始化父类）；② 创建类数组 `new User[10]`；③ 引用 `static final` 基本类型或字面量字符串常量（已在编译期存入调用方常量池）。
  - **追问 3：JVM 怎么判断两个类是否相等？** 必须**全限定类名相同**且**由同一个类加载器实例加载**；同一 `.class` 文件被两个不同加载器加载，在 JVM 里互不兼容。
- **【如何引到项目上】**：EchoFrame 中 [BitMapBloomUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11) 的 `bloomFilter` 和 [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L36-L39) 的静态 `ObjectMapper`、`AttributeKey` 均在各自类初始化阶段由 JVM 线程安全地一次性完成构建。

---

### Q6. 什么情况下需要打破双亲委派模型？举几个典型例子。（★★★）

- **【直接背诵版】**：双亲委派只是推荐约束而非强制规范。当**顶层核心库需要加载底层业务实现**，或**同一 JVM 需要隔离多个独立应用的依赖版本**时，就需要打破双亲委派。最经典有 3 类案例：**1）JDBC 与 SPI 机制**：`DriverManager` 在核心库由顶层加载器加载，看不到 Classpath 下的 MySQL 驱动；JDK 通过**线程上下文类加载器（TCCL）**让 `ServiceLoader` 逆向委托 `Thread.currentThread().getContextClassLoader()`（通常为 AppClassLoader）加载实现类。**2）Tomcat 多应用隔离**：每个应用独享一个 `WebAppClassLoader`，重写 `loadClass()` 优先加载自身 `/WEB-INF/classes` 与 `/WEB-INF/lib`（核心 `java.*` 仍向上委派），隔离不同 WAR 包的依赖冲突。**3）热部署与诊断框架（OSGi / Spring Boot DevTools / Arthas）**：通过网状委托或新建替换类加载器实现热更新与类隔离。
- **【面试官追问与深挖】**：
  - **追问 1：写自定义类加载器时，重写 `findClass()` 还是 `loadClass()`？** 想**遵守**双亲委派只重写 `findClass()`（父类 `loadClass()` 已封装委派逻辑）；只有刻意**打破**双亲委派时才重写 `loadClass()`。
  - **追问 2：Tomcat 如何在多应用隔离的同时共享公共库？** 采用层级结构：`CommonClassLoader` → `CatalinaClassLoader`（Tomcat 私有）与 `SharedClassLoader`（应用共享）→ 各应用独立的 `WebAppClassLoader` 及支持热编译的 `JspClassLoader`。
  - **追问 3：Spring Boot Fat Jar 怎么加载嵌套在 `BOOT-INF/lib/` 下的依赖？** 标准 AppClassLoader 无法读取嵌套 JAR，Spring Boot 启动器用自定义类加载器（Spring Boot 3.2+ 为 `LaunchedClassLoader`，旧版为 `LaunchedURLClassLoader`）接管加载并设为 TCCL。
- **【如何引到项目上】**：EchoFrame 引入 `mysql-connector-java` 8.0.33（[pom.xml](../../EchoFrame/pom.xml#L58-L60)）配置 `com.mysql.cj.jdbc.Driver`（[application.yml](../../EchoFrame/src/main/resources/application.yml#L6)），驱动加载走 SPI + TCCL；同时 [TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L14) 打成 Spring Boot 3.5.4 Fat Jar（[pom.xml](../../EchoFrame/pom.xml#L166-L174)），运行时由 `LaunchedClassLoader` 加载嵌套依赖。

---

### Q7. Java 的四种引用类型是什么？结合 `ThreadLocal` 说说弱引用与内存泄漏。（★★★）

- **【直接背诵版】**：Java 把对象引用分为强、软、弱、虚四级，按回收紧迫度递增：**1）强引用**（普通 `=` 赋值）：只要可达，宁可 OOM 也不回收；**2）软引用（`SoftReference`）**：内存充足时保留，即将 OOM 前回收，适合内存敏感缓存；**3）弱引用（`WeakReference`）**：只要发生 GC 就回收，常用于 `WeakHashMap` 和 `ThreadLocalMap`；**4）虚引用（`PhantomReference`）**：`get()` 永远返回 `null`，必须配 `ReferenceQueue` 在对象回收前收通知，主要用于释放**堆外内存**（如 `Cleaner`）。在 `ThreadLocal` 中，每个 `Thread` 持有一个 `ThreadLocalMap`，其 Entry 的 **Key 是弱引用，Value 是强引用**。当外部 `ThreadLocal` 引用置空，GC 会回收 Key 留下 `key == null` 的脏 Entry；若线程来自**线程池长期存活**且未调 `remove()`，线程仍强引用 Map → Entry → Value，就会造成 **Value 内存泄漏**甚至业务串号。
- **【面试官追问与深挖】**：
  - **追问 1：既然还会泄漏 Value，为什么 Key 要设计成弱引用？** 相比强引用 Key 多了一层兜底：`ThreadLocalMap` 在后续 `get()/set()/remove()` 遇到 `key == null` 槽位时会触发 `expungeStaleEntry` 顺带清理；但根本解法依然是在 `try-finally` 中显式 `remove()`。
  - **追问 2：为什么不把 Value 也做成弱引用？** 业务往往只有 `ThreadLocalMap` 持有该 Value（如登录上下文），若 Value 也是弱引用，一次 Minor GC 就会让正在执行的线程突然读到 `null`。
  - **追问 3：线程池场景怎么跨线程传递上下文？** `InheritableThreadLocal` 仅在新建子线程时拷贝，无法适配线程池复用；需用阿里 `TransmittableThreadLocal`（TTL）或在任务提交包装器中显式传递与 `finally` 清理。
- **【如何引到项目上】**：EchoFrame 鉴权刻意未在业务层手写 `ThreadLocal` 存用户 ID，而是在 [JWTInterceptor.preHandle()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L69) 先移除旧属性、鉴权通过再写入 `HttpServletRequest`，由 [CurrentUser.requireUserId()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L16-L20) 读取（框架层 `RequestContextHolder` 在请求结束后统一 `reset`），降低线程池串号与泄漏风险。

---

### Q8. 线上发生 OOM（OutOfMemoryError）有哪些常见类型？完整的排查流程是什么？（★★★）

- **【直接背诵版】**：线上常见 OOM 有 5 类：**1）`Java heap space`**（堆溢出，多因泄漏或大对象/全表查询超 `-Xmx`）；**2）`GC overhead limit exceeded`**（超 98% 时间做 GC 却回收不足 2% 堆，是堆满前兆）；**3）`Metaspace`**（动态类持续生成或上限过小）；**4）`Direct buffer memory`**（NIO/Netty 堆外泄漏或超上限）；**5）`unable to create native thread`**（线程过多或触达系统限额）。标准排查遵循**“保现场 → 止损 → 定位 → 修复”**：先靠启动参数 `-XX:+HeapDumpOnOutOfMemoryError` 自动导 `.hprof`（未配则摘流量后 `jmap -dump`）；再配 `-XX:+ExitOnOutOfMemoryError` 触发容器重启恢复业务；随后用 **MAT** 看 Dominator Tree 与 Histogram 找到占比最高对象，顺着 **Path to GC Roots（排除软/弱/虚引用）** 锁定强引用源头；最后区分内存泄漏还是容量不足，针对性修代码、限流或扩容并压测回归。
- **【面试官追问与深挖】**：
  - **追问 1：容器里的 Java 没打印 OOM 就被杀了（Exit Code 137）是怎么回事？** 进程总 RSS（堆 + 元空间 + 堆外 + 线程栈 + Native 内存）超过了容器 `mem_limit`，触发 **Linux cgroup OOM Killer**（`128 + 9 = 137`），可用宿主机 `dmesg -T | grep -i oom` 核实。
  - **追问 2：几 GB 的 HeapDump 本机 MAT 打不开怎么办？** 先用 `jmap -histo:live <pid> | head -n 30` 看存活对象大类，或在大内存诊断机用 MAT 命令行无头模式生成 HTML 泄漏报告再下载查看。
  - **追问 3：Metaspace OOM 和 Direct Memory OOM 能靠 HeapDump 直接定位吗？** 看不到原生内存实体本身；Metaspace 需配 `-Xlog:class+load` 或 Arthas `classloader` 查产类源头，Direct Memory 需靠 Netty 泄漏检测和 `jcmd VM.native_memory` 排查。
- **【如何引到项目上】**：EchoFrame 在 [business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7) 配了 `-XX:+ExitOnOutOfMemoryError` 配合 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L71) 自动重启；业务层用 [MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L19-L49) 16MiB 字节上限 LRU、[MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L169-L177) 流式转发和 [UploadPolicy.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadPolicy.java#L10-L12) 分片直传降低堆 OOM 风险。*改进建议*：启动脚本可补齐 `-XX:+HeapDumpOnOutOfMemoryError` 挂载卷保留现场。

---

### Q9. 线上 Java 服务 CPU 飙高（接近 100%）怎么一步步排查定位？（★★★）

- **【直接背诵版】**：线上 CPU 飙高通常只有两大元凶：**业务线程忙等/死循环**（正则回溯、无休眠轮询、高并发 CAS 自旋）或 **GC 线程疯狂 Full GC**。标准 6 步定位法：**1）`top`** 锁定高 CPU Java 进程 PID；**2）`top -Hp <pid>`** 按 `P` 排序找到最耗 CPU 的线程 TID；**3）`printf "%x\n" <tid>`** 把十进制线程号转为十六进制 `nid`；**4）`jstack <pid> | grep -A 30 "nid=0x<hex>"`** 间隔 2–3 秒**连抓 3 次**，确认是否长期卡在同一处 `RUNNABLE` 代码行；**5）判别 GC**：若热点是 `GC Thread` / `G1 Main Marker`，立刻用 `jstat -gcutil <pid> 1000 5` 核实老年代打满与 Full GC 频率，转入内存排查；**6）现代提速**：装了 Arthas 可直接 `thread -n 5` 看最忙线程栈，或用 `profiler` 生成 **CPU 火焰图**直观锁定宽平顶热点方法。
- **【面试官追问与深挖】**：
  - **追问 1：为什么 `jstack` 要连打 3 次而不是只打 1 次？** 单次快照可能偶发撞上正常代码行；连打 3 次仍停在同一循环或正则栈帧，才能确认是死循环或高频自旋。
  - **追问 2：如果 `top` 里 `sy`（内核态 CPU）飙高而 `us`（用户态）不高，排查方向有何不同？** `sy` 高往往说明存在大量**线程上下文切换、锁竞争或频繁系统调用**，应结合 `vmstat 1`（看 `cs`）和 `jstack` 查 `BLOCKED` 锁热点与线程总数是否远超 CPU 核数。
  - **追问 3：哪些隐蔽 Bug 容易导致 CPU 突然打满？** 复杂正则灾难性回溯（ReDoS）、`while(true)` 消费队列空转未休眠、旧版 JDK 7 `HashMap` 并发扩容成环，以及 NIO Selector 空轮询（Netty 内部靠计数重建规避）。
- **【如何引到项目上】**：EchoFrame 在 [CanalClient.process()](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L92-L96) 拉不到 Binlog 时休眠 5 秒防止空转，[BulletWriteScheduler.take()](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L84-L106) 用 `wait()/timedWait()` 阻塞等待；且 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L87) 与 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L51-L55) 均赋予业务线程清晰前缀，便于 `jstack` 快速定位热点模块。

---

### Q10. 什么是堆外内存（Direct Memory）？Netty 堆外内存泄漏怎么产生、怎么排查？（★★★）

- **【直接背诵版】**：堆外内存是 JVM 通过 `Unsafe.allocateMemory()` 直接向操作系统申请的**本地内存**，不受 `-Xmx` 限制，由 `-XX:MaxDirectMemorySize` 控制（默认约等于 `-Xmx`）。在网络与文件 I/O 中，`DirectByteBuffer` 允许内核直接读写，**减少一次数据在堆与临时堆外缓冲间的拷贝**并减轻堆 GC 压力。JDK 堆外内存依赖壳对象关联的 **`Cleaner`（虚引用）** 在 GC 时异步释放（超额时会调 `System.gc()`，所以配 `-XX:+DisableExplicitGC` 容易踩坑）。**Netty** 默认用 `PooledByteBufAllocator` 分配池化堆外 `ByteBuf`，靠显式**引用计数（`retain()` +1 / `release()` -1，归 0 归还池）**管理；一旦异常分支漏 `release()` 或 `retain()` 未配对释放就会泄漏。排查时用 `-Dio.netty.leakDetection.level=PARANOID` 抓泄漏堆栈，并配合 `-XX:NativeMemoryTracking=detail` + `jcmd VM.native_memory` 对比基线增长。
- **【面试官追问与深挖】**：
  - **追问 1：Netty `duplicate()`、`retainedDuplicate()` 和 `slice()` 有何区别？** `duplicate()` 和 `slice()` 是零拷贝视图，共享底层内存但**不增加引用计数**；`retainedDuplicate()` 等价于 `duplicate().retain()`，会先将计数 +1，适合把同一份广播帧发给多个 `Channel`，每个连接写完自动扣减各自的 1 次计数。
  - **追问 2：Netty 泄漏检测 4 个级别分别是什么？线上能常开 `PARANOID` 吗？** `DISABLED`、`SIMPLE`（默认，约 1% 采样只报有无泄漏）、`ADVANCED`（采样并打访问栈）、`PARANOID`（对每次分配均采样记录堆栈）。`PARANOID` 开销极大，只能用于测试、预发或单台灰度排障。
  - **追问 3：除了 `DirectByteBuffer`，还有哪些区域消耗进程堆外/原生内存？** Metaspace、JIT CodeCache、线程栈、GC 辅助结构（如 G1 RSet）、`MappedByteBuffer`、JNI/压缩流（`Inflater` 未 `end()`）以及外部子进程。
- **【如何引到项目上】**：EchoFrame 有两处关键防护：**1）出站广播**：[RoomBatchBroadcaster.Shard.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L94-L109) 与 [ShardWrite.write()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L125-L129) 包装堆内 `byte[]` 后（后续 Netty NIO 出站再转 Direct 缓冲）对每连接调 `frame.retainedDuplicate()` 并在 `finally` 中 `frame.release()`；**2）入站兜底**：[TimedDanmakuFrame.Stamp.channelRead()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L21-L33) 在业务线程池拒绝抛 `RejectedExecutionException` 时显式 `timed.release()`，降低入站池化 `ByteBuf` 泄漏风险。

---

### Q11. 详细说说 Minor GC、Major GC、Mixed GC 和 Full GC 的触发条件与区别？（★★★）

- **【直接背诵版】**：这四类 GC 按**回收范围**划分：**1）Minor GC（Young GC）**：只收新生代，**Eden 区满**时触发，频繁且停顿极短（毫秒级）。**2）Major GC**：严格指只收老年代（如 CMS 收集老年代），但不少资料常与 Full GC 混称，面试时主动区口径更严谨。**3）Mixed GC**：**G1 独有**，回收整个新生代加部分高垃圾比例老年代 Region，当老年代占用超 **IHOP 阈值**（默认 45%，JDK 9+ 支持动态自适应）并完成并发标记后触发。**4）Full GC**：清理**整个堆 + 元空间**，STW 最长，常见 5 个触发条件：① 老年代空间不足（大对象直入或晋升失败）；② 空间分配担保失败；③ 元空间达到扩容阈值或满；④ 显式调 `System.gc()`；⑤ G1 并发标记期间转移失败（Evacuation Failure）退化触发 Full GC。
- **【面试官追问与深挖】**：
  - **追问 1：为什么频繁 YGC 常常会进一步演变为 Full GC？** 新生代偏小或请求峰值堆积时，半长命对象很快触发**动态年龄判定**（Survivor 同龄及更小年龄对象占超 50%）提前涌入老年代，迅速填满老年代进而引发 Full GC。
  - **追问 2：什么是空间分配担保？** Minor GC 前若老年代最大连续空闲小于新生代总大小，会退而检查是否大于**历次晋升平均大小**，大于则冒险执行 Minor GC（失败再 Full GC），否则直接提前做 Full GC。
  - **追问 3：G1 退化 Full GC 在 JDK 8 和 JDK 17 表现有何不同？** JDK 8 是单线程 Serial Old，停顿极长；JDK 10+（含 JDK 17）改为**多线程并行**标记整理，停顿显著缩短，但线上仍应尽量避免触发。
- **【如何引到项目上】**：EchoFrame 业务堆仅 `-Xmx256m`（[business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7)），一旦峰值弹幕无限滞留极易晋升老年代诱发频繁 Mixed/Full GC；因此 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L38-L39)、[DanmakuSendQueue.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L40-L46) 与 [BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L28-L30) 均设了有界准入上限控制滞留对象规模。

---

### Q12. Java 对象在 JVM 中是如何创建的？对象的内存布局是怎样的？（★★★）

- **【直接背诵版】**：`new` 创建一个普通对象包含 **5 步**：**1）类加载检查**：查常量池符号引用，未加载则先走类加载；**2）内存分配**：堆规整用**指针碰撞**、不规整用**空闲列表**，并发分配优先走 **TLAB**，否则靠 **CAS + 失败重试**；**3）初始化零值**：把实例字段清零（不含对象头），确保未显式赋值也可用零值；**4）设置对象头**：写入类元数据指针、哈希码、GC 年龄和锁标志；**5）执行 `<init>()`**：完成字段赋值与构造逻辑。对象在堆中的内存布局分 **3 部分**：① **对象头**，64 位下含 8 字节 **Mark Word** + **Klass Pointer**（开启指针压缩占 4 字节，否则 8 字节；数组另加 4 字节长度）；② **实例数据**，存父类和自身字段（HotSpot 按宽度重排减少空洞）；③ **对齐填充**，HotSpot 要求对象大小为 **8 字节整数倍**，不足自动补齐。
- **【面试官追问与深挖】**：
  - **追问 1：64 位 JVM 中 `new Object()` 占多少字节？** 默认开启指针压缩时：Mark Word 8B + Klass 4B + 4B 对齐填充 = **16 字节**；关闭指针压缩时：8B + 8B = **16 字节**。
  - **追问 2：为什么堆超过 32GB 后指针压缩（`-XX:+UseCompressedOops`）就失效了？** 32 位原本只寻址 4GB，利用对象 8 字节对齐（末 3 位恒为 0）左移 3 位可扩展到 $4\text{GB} \times 8 = 32\text{GB}$；超 32GB 后 32 位寻址不下只能退回 64 位指针，因此线上常见 31GB 而非 32GB 配置。
  - **追问 3：DCL 单例为何必须加 `volatile`？** 创建对象可拆为“分配内存 → 初始化 `<init>` → 赋值给引用”，不加 `volatile` 可能指令重排，导致另一线程拿到只完成零值初始化的半成品对象。
- **【如何引到项目上】**：EchoFrame 的 [DanmakuMetrics.workerId()](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L46-L48) 调用 `System.identityHashCode(executor)` 标识工作线程，该方法会把 31 位身份哈希延迟写入对象头 Mark Word（JDK 17 默认已关闭偏向锁，无额外偏向撤销成本）。

---

### Q13. 说一下 `jps`、`jstat`、`jmap`、`jstack` 和 Arthas 等常用 JVM 排错工具的实战用法？（★★★）

- **【直接背诵版】**：线上排错核心是**“JDK 原生命令 + Arthas 在线诊断 + MAT 离线分析”**：**1）`jps -lvm`** 查看本机 Java 进程 PID、主类及启动参数；**2）`jstat -gcutil <pid> 1000 10`** 每秒看各代占用率与 YGC/FGC 次数耗时，最快识别 GC 异常与泄漏趋势；**3）`jstack -l <pid>`** 导出线程快照，查死锁、CPU 热点与锁阻塞；**4）`jmap`** 用 `-histo:live` 看类直方图或 `-dump` 导堆快照，但**生产必须慎用**，会触发 Full GC 与长 STW，通常先摘流量；**5）`jcmd`** 是 JDK 官方全能替代工具（支持 `Thread.print`、`GC.heap_dump`、`VM.native_memory`）；**6）Arthas** 擅长不重启排查，高频命令有 `dashboard`、`thread -n 3 / -b`、`watch`/`trace`（看入参耗时）、`jad`（反编译核代码）和 `profiler`（火焰图）。
- **【面试官追问与深挖】**：
  - **追问 1：为什么生产直接执行 `jmap -dump:live` 很危险？** `live` 会先触发 Full GC，大堆 dump 过程全程 STW 并占满磁盘 I/O，容易把服务打超时；规范做法是预配 `-XX:+HeapDumpOnOutOfMemoryError`，或先从网关摘除流量再 dump。
  - **追问 2：Arthas 的 `watch`/`trace` 底层原理是什么？** 基于 **Java Instrumentation API + ASM 字节码增强**，Attach 目标进程后调用 `retransformClasses()` 动态织入统计逻辑，退出时还原字节码。
  - **追问 3：`jstat -gcutil` 出现什么曲线说明可能内存泄漏？** 每次 Full GC 结束后，**老年代使用率（O 列）居高不下且锯齿状单调爬升**，同时 FGC 间隔越来越短。
- **【如何引到项目上】**：EchoFrame 内置了 [NettyService.sampleQueue()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L54-L62) 队列采样和 [DanmakuMetrics.report()](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L87-L97) 30 秒分阶段 P95/P99 日志；当多个阶段同时出现延迟毛刺时，可用 `jstat -gcutil` 交叉核实是否发生了长 STW GC。

---

### Q14. JVM 的内存分配策略有哪些？什么是 TLAB、逃逸分析和栈上分配？（★★）

- **【直接背诵版】**：JVM 对象分配有 5 条主要策略：**1）优先在 Eden 分配**，且默认优先走线程私有的 **TLAB**（占 Eden 约 1%），免去多线程指针碰撞时的 CAS 锁竞争；**2）大对象直接进老年代**（Serial/ParNew 看 `-XX:PretenureSizeThreshold`，G1 超过半个 Region 进 Humongous 区），避免在年轻代来回拷贝；**3）长期存活对象晋升老年代**，年龄达阈值（默认 15）即晋升；**4）动态年龄判定**：Survivor 中年龄 1 到 $n$ 的对象总大小超 Survivor 50% 时，年龄 $\ge n$ 的对象直接晋升；**5）空间分配担保**兜底年轻代存活溢出。此外，C2 JIT 通过**逃逸分析**判定对象不会逃出方法或线程后，会启用**标量替换**（把对象拆成基本类型局部变量直接放栈帧/寄存器，实现等价“栈上分配”）和**同步消除**，直接减少堆分配与 GC 负担。
- **【面试官追问与深挖】**：
  - **追问 1：对象太大放不进当前 TLAB 时 JVM 怎么处理？** 比较剩余空间与最大浪费阈值（`refill_waste`）：剩余多则直接回 Eden 公共区 CAS 分配；剩余少则废弃旧 TLAB 并向 Eden 申请新 TLAB。
  - **追问 2：HotSpot 真的实现了把完整对象压入栈帧吗？** 严格说 HotSpot 并未做完整对象栈上分配，而是靠**逃逸分析 + 标量替换（`-XX:+EliminateAllocations`）**把聚合对象拆散成标量放栈/寄存器，达到不占堆内存的同等效果。
  - **追问 3：哪些情况会判定对象发生逃逸？** 作为方法返回值返回、赋值给静态字段或外部堆对象字段、传入无法内联的方法（方法逃逸），或被其他线程访问（线程逃逸）。
- **【如何引到项目上】**：EchoFrame 弹幕路径使用 Java 17 `record`（如 [DanmakuSendQueue.Frame](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/DanmakuSendQueue.java#L14) 和 [RoomBatchBroadcaster.SendTiming](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L65-L68)）封装轻量短命数据，在各业务线程 TLAB 快速分配并在年轻代回收，降低 Eden 公共区分配竞争。

---

### Q15. 深入讲一下 G1 垃圾回收器的底层原理（Region、RSet、Card Table、SATB、Mixed GC）？（★★）

- **【直接背诵版】**：G1（Garbage-First，JDK 9–17 默认）核心思路是**“物理分区、按回收收益排序、将停顿压在目标时间内”**，靠 4 个核心组件运转：**1）Region 分区**：将堆拆为约 2048 个 1MB–32MB 等大 Region，动态扮演 Eden、Survivor、Old 或存超大对象（超半个 Region）的 **Humongous 区**；**2）RSet 与 Card Table**：每个 Region 维护一个 Remembered Set，通过写后屏障记录“外部哪些 512B 卡页引用了我”，让局部回收无需扫全堆；**3）并发标记与 SATB**：老年代超 IHOP（默认 45%）时触发并发标记，并发阶段用**原始快照 SATB（写前屏障）**防漏标；**4）Mixed GC 与停顿预测**：结合历史停顿耗时模型，在 `-XX:MaxGCPauseMillis`（默认 200ms）预算内优先挑选垃圾最多、性价比最高的若干老年代 Region 连同新生代一起复制回收。
- **【面试官追问与深挖】**：
  - **追问 1：G1 的 Humongous（巨型对象）有什么风险？怎么治理？** 巨型对象跨连续多个 Region 存放，分配频繁会迅速触发并发标记甚至 Full GC；治理上应避免高频分配大数组，必要时手动调大 `-XX:G1HeapRegionSize`（最大 32MB）。
  - **追问 2：`-XX:MaxGCPauseMillis` 设得越小（如 10ms）越好吗？** 相反，过小会让 G1 每次只敢收极少数 Region，跟不上分配速度，最终触发转移失败（Evacuation Failure）退化为全堆 Full GC，常规建议 100–200ms。
  - **追问 3：G1 RSet 为什么可能吃掉较多内存？** RSet 分 Sparse/Fine/Coarse 三级存储；若存在被全堆大量 Region 引用的超级热点对象，RSet 膨胀会占用堆的 10%–20% 并拖慢写屏障。
- **【如何引到项目上】**：EchoFrame 在 JDK 17（[pom.xml](../../EchoFrame/pom.xml#L28)）配 `-Xmx256m`（[business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7)），G1 推算 Region 为 1MB（> 512KB 即进 Humongous 区）；源码通过 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L40-L48) 控制单批 ≤ 64KB 和 [MediaController.video()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L169-L177) 流式转发减少巨型数组分配。

---

### Q16. 什么是 STW（Stop-The-World）？安全点（SafePoint）和安全区域（Safe Region）是如何工作的？（★★）

- **【直接背诵版】**：**STW** 是指 GC 在枚举 GC Roots、最终重标或移动对象时暂停所有 Java 应用线程，保证对象引用快照的一致性。为了让线程既能可靠暂停又不至于每条字节码都存 OopMap，JVM 规定线程只能在特定**安全点（SafePoint）**停顿，通常插在**方法调用、循环跳转、异常跳转**等长执行节点。中断采用**主动式中断**：JVM 把全局轮询页（Polling Page）设为不可读，线程跑到安全点访问该页触发异常便主动挂起。对于正处于 `Sleep` 或 `Blocked` 状态、无法走到安全点的线程，则用**安全区域（Safe Region）**处理：线程进入引用关系不变的代码段时自我标记，GC 期间直接忽略它；线程醒来要离开安全区域前，必须检查 GC 是否结束，未结束就原地等待。
- **【面试官追问与深挖】**：
  - **追问 1：为什么有时 GC 本身只花 5ms，应用总停顿（TTSP）却长达几百毫秒？** 典型原因是某条线程卡在没有插入安全点的超长 **`int` 计数循环（Counted Loop）** 或耗时的 JNI/缺页中断里，拖着其他早已停住的线程干等；改用 `long` 循环或依靠 JDK 10+ 循环剥离（Strip Mining）优化可缓解。
  - **追问 2：JDK 10 的线程局部握手（Thread-Local Handshakes）有什么价值？** 让只需操作单个线程的 JVM 内部任务（如查单线程栈、撤单对象偏向锁）只暂停目标线程，不再动辄触发全局 STW。
  - **追问 3：除了 GC，还有哪些场景会触发 STW？** `jmap -dump`、`jstack` 导出全量线程栈、JIT 反优化（Deoptimization）以及 Arthas 动态重定义类。
- **【如何引到项目上】**：EchoFrame 在 [RoomBatchBroadcaster.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L236) 埋点了 `FLUSH_TIMER_LAG`（定时刷盘延迟）；若监控发现所有无关房间同时出现百毫秒级毛刺，除业务锁竞争外，应重点用 `-Xlog:safepoint` 排查 GC STW 或长 TTSP。

---

### Q17. 什么是三色标记算法？并发标记中“多标”和“漏标”分别怎么解决？（★★）

- **【直接背诵版】**：三色标记是 CMS、G1 并发标记阶段的抽象模型：**白色**表示未访问（标记结束仍白即垃圾），**灰色**表示自身已访问但子引用未全扫，**黑色**表示自身和直接子引用均已扫完。并发标记时用户线程改动引用关系会引发两类问题：**1）多标（浮动垃圾）**：已标黑/灰的对象断开引用后本轮不回收，留待下次 GC，**不破坏正确性**；**2）漏标（致命错误，误杀存活对象）**，必须同时满足两个充要条件：① **黑色对象新增指向白色对象的引用**；② **灰色对象删除了指向该白色对象的全部直接或间接引用**。破坏其一即可防漏标：**CMS 用增量更新**，靠**写后屏障**拦截条件 ①，把新增引用的黑对象记下，重标时当灰对象重新扫描；**G1 用原始快照（SATB）**，靠**写前屏障**拦截条件 ②，把断开前的旧白对象压入队列，最终标记直接以它们为根扫描。
- **【面试官追问与深挖】**：
  - **追问 1：为什么 G1 选择 SATB 而不用 CMS 的增量更新？** 增量更新在 STW 重标阶段要重新深度遍历被记录的黑对象，大堆下耗时偏长；SATB 只需扫描写前屏障记下的有限旧引用队列，重标 STW 更短，代价仅是略多一点浮动垃圾。
  - **追问 2：GC 写屏障和并发编程里的 CPU 内存屏障一样吗？** 不一样。CPU 内存屏障是硬件指令用于禁重排和可见性；GC 写屏障类似 **AOP 切面**，是 JVM 在每次引用字段赋值前后自动织入的一小段维护代码（如写卡表脏位或记录 SATB）。
  - **追问 3：并发标记期间新分配的对象会漏标吗？** G1 用 **TAMS** 指针把并发标记启动后新分配的区域直接视为隐式黑色存活，避免误杀。

---

### Q18. 方法区、永久代（PermGen）和元空间（Metaspace）有什么区别？为什么 JDK 8 要移除永久代？（★★）

- **【直接背诵版】**：**方法区**是 JVM 规范中的逻辑区域，存放类元信息与运行时常量池；**永久代**和**元空间**是 HotSpot 对方法区的两代具体实现。JDK 7 及以前用永久代，占堆内固定连续空间；**JDK 8 起彻底移除永久代，改用本地内存（Native Memory）实现的元空间**，且字符串常量池和静态变量早在 JDK 7 已迁入堆中。移除永久代主要有 3 点原因：**1）容量难估算**：永久代大小必须靠 `-XX:MaxPermSize` 写死，类稍多就 `PermGen space` OOM，而元空间用本地内存弹性大得多；**2）降低 GC 复杂度**：永久代和老年代耦合，元数据回收依赖昂贵的 Full GC，元空间则可随类加载器粒度独立回收；**3）产品融合**：Oracle 合并 JRockit（无永久代）与 HotSpot 的架构统一。
- **【面试官追问与深挖】**：
  - **追问 1：生产上不配 `-XX:MaxMetaspaceSize` 会怎样？`-XX:MetaspaceSize` 又起什么作用？** 不设上限一旦类泄漏会吃光宿主机/容器物理内存引发 OOM Killer；`-XX:MetaspaceSize` 不是初始内存大小，而是**首次触发元空间 Full GC 的阈值**（默认约 21MB），生产常调大到 128MB–256MB 以减少启动期频繁扩容 GC。
  - **追问 2：元空间内部包含哪两部分？** 包括存 `Klass` 结构的 **Klass Metaspace**（压缩类空间，默认 1GB 虚拟内存按需提交）和存方法字节码、注解、常量池的 **NoKlass Metaspace**。
  - **追问 3：JDK 17 启动命令里还写 `-XX:PermSize` 会报错吗？** 不会阻断启动，但 JVM 会打印 Warning 忽略该参数。
- **【如何引到项目上】**：EchoFrame 集成 Spring Boot 3.5.4、MyBatis-Plus、Netty 与 Redisson 等框架，类与代理元数据较多，因此在 [business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7) 和 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L102) 均显式配置了 `-XX:MaxMetaspaceSize=160m`，给 640MB 容器划清元空间天花板。

---

### Q19. 生产环境常用的 JVM 启动参数有哪些？容器化部署（Docker/K8s）有什么坑？（★★）

- **【直接背诵版】**：生产 JVM 参数通常按 5 块配置：**1）堆大小**：物理机设 `-Xms=-Xmx` 防扩缩容抖动，容器下优先用 `-XX:MaxRAMPercentage`（如 50%–65%）随 Pod 配额弹性缩放；**2）非堆上限**：必配 `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` 与 `-XX:MaxDirectMemorySize` 封死原生内存边界；**3）GC 与日志**：JDK 17 默认 G1，配 `-XX:MaxGCPauseMillis=200`，日志用统一语法 `-Xlog:gc*:file=...`（替代 JDK 8 的 `-XX:+PrintGCDetails`）；**4）OOM 保命三件套**：`-XX:+HeapDumpOnOutOfMemoryError`、`-XX:HeapDumpPath` 与 `-XX:+ExitOnOutOfMemoryError`（快速失败交容器重启）；**5）CPU 与编码**：按需设 `-XX:ActiveProcessorCount` 与 UTF-8。**容器化三大坑**：① 早期 JDK 8（< 8u191）不感知 cgroup（JDK 11+/17 默认开 `-XX:+UseContainerSupport`）；② 切忌把堆设满容器上限，需留 25%–40% 给元空间、堆外、栈与 CodeCache；③ 1C/2C 小容器需核对 `availableProcessors()` 对并行线程池与 GC 的影响。
- **【面试官追问与深挖】**：
  - **追问 1：为什么容器环境下 `-XX:MaxRAMPercentage` 比写死 `-Xmx` 更安全？** 调整 Pod `limits.memory` 时无需改镜像脚本，堆内存自动按比例调整，减少“缩容 Pod 却忘改 `-Xmx` 导致直接 OOM Kill”的配置漂移。
  - **追问 2：`-XX:+ExitOnOutOfMemoryError` 和 `-XX:+CrashOnOutOfMemoryError` 有何区别？** 两者都在 OOM 时立即终止进程防僵尸节点；前者正常返回非 0 码退出，后者还会输出 `hs_err_pid.log` 与 core dump。
  - **追问 3：高并发服务为什么常加 `-XX:+AlwaysPreTouch`？** 启动时预先申请并清零全部堆内存页，用略微拉长启动时间的代价换取上线接流量时不触发密集缺页中断毛刺。
- **【如何引到项目上】**：EchoFrame 在 [business-entrypoint.sh](../../EchoFrame/deploy/site/business-entrypoint.sh#L7) 配 `-Xms64m -Xmx256m -XX:MaxMetaspaceSize=160m -XX:ActiveProcessorCount=2 -XX:+ExitOnOutOfMemoryError`（直接决定 [NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L46) `workerGroup` 线程数），另一入口 [entrypoint.sh](../../EchoFrame/deploy/entrypoint.sh#L20) 用 `-XX:MaxRAMPercentage=60.0`，RocketMQ 在 [compose.yaml](../../EchoFrame/deploy/site/compose.yaml#L42) 与 [L57](../../EchoFrame/deploy/site/compose.yaml#L57) 限制了 `MaxDirectMemorySize`。*改进建议*：业务容器可补齐 `-XX:MaxDirectMemorySize`、GC 日志与 HeapDump。

---

### Q20. ZGC 为什么能做到亚毫秒级低停顿？讲一下染色指针（Colored Pointers）和读屏障（Load Barrier）？（★★）

- **【直接背诵版】**：ZGC（JDK 15 生产就绪，JDK 21 引入分代 ZGC）能把 STW 停顿压到亚毫秒级且与堆大小解耦，关键在于它把 G1 中仍需 STW 的**对象转移（Evacuation）阶段也做到了完全并发**。它依靠两大核心技术：**1）染色指针**：在 64 位对象指针的高位借用 4 bit 直接存储 GC 标记状态（`Marked0`、`Marked1`、`Remapped`、`Finalizable`），不再把标记塞在对象头；并借助 OS **多重内存映射**让不同颜色虚拟地址指向同一物理内存页；**2）读屏障与指针自愈**：业务线程每次从堆读取对象引用时，读屏障快速检查指针颜色，若发现对象已被并发搬家，便立刻查**转发表**拿到新地址并顺手改写原字段（**自愈 Self-Healing**），后续访问零额外开销。
- **【面试官追问与深挖】**：
  - **追问 1：为什么 ZGC 用读屏障而 G1 用写屏障？吞吐损耗大吗？** ZGC 允许业务在对象并发转移途中直接读取，必须在“读引用”时拦截重定向；读屏障只作用于堆引用读取指令，经 JIT 优化后平均吞吐损耗通常控制在 5% 左右。
  - **追问 2：为什么 JDK 17 的 ZGC 不支持指针压缩（CompressedOops）？** 染色指针依赖 64 位指针高位编码颜色信息，无法压缩到 32 位，因此同等对象数下 ZGC 堆内存占用通常略高于开启指针压缩的 G1。
  - **追问 3：为什么几百 MB 的小堆服务（如 EchoFrame）一般不急着切 JDK 17 ZGC？** JDK 17 ZGC 仍为单代模式，在小堆高分配速率下易出现分配停顿（Allocation Stall）且吞吐不如 G1；ZGC 更适合 16GB+ 大堆低尾延迟场景，或升级 JDK 21 启用分代 ZGC（`-XX:+ZGenerational`）。

---

### Q21. 什么是内存泄漏（Memory Leak）？Java 有垃圾回收为什么还会发生内存泄漏？列举典型场景。（★★）

- **【直接背诵版】**：**内存泄漏**指对象在业务上已不再需要，但仍被 GC Roots 直接或间接强引用，导致 GC 判定其存活而无法回收；日积月累便会塞满老年代、引发频繁 Full GC 直至 **OOM**。Java 中最典型的 **6 大泄漏场景**：**1）静态集合或无界本地缓存**，往 `static Map/List` 里只增不删且无 LRU/TTL 淘汰；**2）`ThreadLocal` 忘 `remove()`**，在线程池复用下导致 Value 长期滞留；**3）外部资源未关闭**，如 IO 流、连接、Netty `ByteBuf` 或压缩流漏 `close()`/`release()`；**4）监听者/回调注册后未注销**；**5）非静态内部类隐式持有外部类引用**并交给长命线程；**6）自定义对象作 `HashMap` Key 后篡改 `hashCode` 相关字段**，导致后续 `remove()` 算错桶位删不掉。
- **【面试官追问与深挖】**：
  - **追问 1：内存泄漏和内存溢出（OOM）有什么因果关系？** 泄漏是“该释放的没释放”（常见病因），溢出是“内存不够分配”（结果）；泄漏积累终会引发 OOM，但 OOM 也可能只是正常活跃对象峰值超过了 `-Xmx`。
  - **追问 2：压测期怎么尽早发现缓慢的内存泄漏？** 做数小时稳态压测（Soak Test），观察多次 Full GC 后老年代基线是否走平；若持续爬坡，隔一段时间抓两份 HeapDump 用 MAT 做 Diff 即可揪出只增不减的对象类。
- **【如何引到项目上】**：EchoFrame 在三个典型泄漏面都做了回收约束：断连时通过 [RoomBatchBroadcaster.leave()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L183-L196) 与 [WebSocketHandler.handlerRemoved()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L292-L297) 清理空房间；[MediaThumbnails.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/MediaThumbnails.java#L45-L53) 按 16MiB 字节上限 LRU 淘汰并清理 `pending`；[TimedDanmakuFrame.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/TimedDanmakuFrame.java#L29-L31) 在异常拒绝时显式释放帧。

---

### Q22. 虚拟机栈和栈帧里存了什么？`StackOverflowError` 和 `OutOfMemoryError` 在栈上有什么区别？（★★）

- **【直接背诵版】**：虚拟机栈是线程私有的栈结构，每次方法调用压入一个**栈帧**，返回时出栈。每个栈帧包含 **4 个部分**：**1）局部变量表**：存方法参数与局部变量，以 32 位 **Slot** 为单位（`long`/`double` 占 2 Slot），离开作用域的 Slot 可复用；**2）操作数栈**：执行字节码算术运算与方法传参的临时工作栈；**3）动态链接**：指向运行时常量池中该方法引用，支持运行期多态分派；**4）方法返回地址**：记录正常返回点或异常表跳转位置。栈上两类错误很好区分：**`StackOverflowError`** 是单线程调用深度超过了 `-Xss` 上限（典型如无终止条件的递归）；而 **`OutOfMemoryError: unable to create native thread`** 是创建过多线程导致操作系统剩余内存或线程数限额耗尽。
- **【面试官追问与深挖】**：
  - **追问 1：`-Xss` 默认多大？调大好还是调小好？** Linux 64 位 HotSpot 默认通常为 **1MB**。设太小容易在深递归或深框架调用链下 `StackOverflowError`；设太大则每条线程占用更多原生内存，减少进程可承载的总线程数（微服务常见调为 `256k`–`512k`）。
  - **追问 2：`unable to create native thread` 除了物理内存不足，还受哪些 OS 参数限制？** 主要受 `ulimit -u`（用户最大线程数）、`kernel.pid_max`、`kernel.threads-max` 与 `vm.max_map_count` 共同制约。
  - **追问 3：局部变量表 Slot 复用和 GC 有什么微妙联系？** 若大对象局部变量走出块作用域后没有任何新变量复用它的 Slot，栈帧仍保留该强引用，GC 无法提前回收它。
- **【如何引到项目上】**：EchoFrame 避免按请求裸建线程：Netty 侧固定 `bossGroup`/`workerGroup`/`messageGroup`/`preparationPool`（[NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L44-L48) 与 [L81-L87](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L81-L87)），落库固定 4 条写线程（[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L51-L55)），Canal 仅启 1 条消费线程（[CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L58-L61)），把线程栈总内存压在可控区间。

---

### Q23. 讲一下 JVM 的即时编译器（JIT）和热点代码探测，什么是分层编译与方法内联？（★）

- **【直接背诵版】**：HotSpot 采用**解释执行 + JIT 编译混合模式**：启动先解释执行保速度，运行期通过**热点探测**发现高频方法或热点循环，编译为本地机器码存入 **CodeCache** 提速。JVM 内置两套编译器：**C1** 编译快、做基础优化；**C2** 编译慢但做激进优化（逃逸分析、标量替换、锁消除、循环展开）。JDK 8+ 默认开启**分层编译（0–4 级）**：0 级纯解释 → 1–3 级 C1 编译并采集剖析数据 → 4 级交 C2 深度优化，兼顾启动与峰值吞吐。最关键的优化之一是**方法内联**：把高频短方法体直接嵌入调用处，既消除了压栈调用开销，又扩大了分析上下文，为后续逃逸分析和死代码消除创造条件。
- **【面试官追问与深挖】**：
  - **追问 1：热点代码是怎么探测出来的？** 基于**方法调用计数器**和**循环回边计数器**（长循环甚至支持中途直接替换栈帧切入编译码，即 **OSR 栈上替换**）。
  - **追问 2：为什么常建议业务代码写“小方法”？内联阈值是多少？** HotSpot 默认小方法阈值 `-XX:MaxInlineSize=35` 字节码字节、热点方法阈值 `-XX:FreqInlineSize=325` 字节码字节；方法过长超阈值就无法内联，会连锁错失逃逸分析等优化。
  - **追问 3：CodeCache 满了会有什么现象？** JIT 会关闭编译（`CodeCache is full. Compiler has been disabled`），新热点代码退回纯解释执行导致服务 RT 骤升；JDK 17 默认约 240MB，可通过 `-XX:ReservedCodeCacheSize` 扩容。

---

### Q24. 字符串常量池（StringTable）在哪里？`String.intern()` 在 JDK 7+ 是怎么工作的？（★）

- **【直接背诵版】**：字符串常量池（底层叫 **StringTable**）是一个固定桶数的哈希表（JDK 8 默认 60013 桶，JDK 11+ 默认 65536 桶），用来对字符串去重省内存。位置上，JDK 6 及以前位于**永久代**，**JDK 7 起迁入 Java 堆中**，使废弃字符串能随普通 GC 回收，降低永久代 OOM 风险。`str.intern()` 的语义是“池里有相等字符串就返回池中引用，否则加入池并返回”，但 JDK 6 与 JDK 7+ 机制不同：JDK 6 会把堆上对象**完整复制一份**放进永久代；**JDK 7+ 不复制对象，若池中不存在，只把堆中已有对象实例的引用直接登记到 StringTable 并返回该引用**。
- **【面试官追问与深挖】**：
  - **追问 1：`String s = new String("a") + new String("b"); s.intern(); String s2 = "ab"; s == s2` 在 JDK 17 中返回什么？** 返回 **`true`**。拼接后堆上有 `"ab"` 但池里还没有，`s.intern()` 把堆上引用登记进 StringTable，随后的 `"ab"` 字面量直接命中同一引用（若池里原本已有，如 `"java"`，则返回 `false`）。
  - **追问 2：字符串 `+` 拼接在 JDK 8 和 JDK 17 有何区别？** JDK 8 编译为 `StringBuilder.append()`；JDK 9+（含 JDK 17）改为 `invokedynamic` 调用 `StringConcatFactory`，运行期生成更省临时数组的拼接代码。
  - **追问 3：线上对海量随机字符串调 `intern()` 有什么隐患？** 会把 StringTable 哈希桶拉出很长链表，既拖慢查找，更会显著拉长 **Young GC 扫描 StringTable** 的停顿时间。

---

### Q25. 什么情况下一个类会被卸载（Class Unloading）？动态代理过多为什么会导致 Metaspace OOM？（★）

- **【直接背诵版】**：JVM 对类元数据的卸载条件非常严苛，必须**同时满足 3 个条件**才允许被卸载：**1）该类所有实例已被回收**（堆中无该类及子类存活对象）；**2）加载该类的 `ClassLoader` 实例本身已被回收**；**3）该类对应的 `java.lang.Class` 对象没有任何地方被引用**。由于 Bootstrap/Platform/AppClassLoader 通常伴随整个 JVM 生命周期，普通业务类一般不会卸载，只有自定义加载器加载的类（如 Tomcat 卸载应用、动态脚本、反射或代理类）才可能被卸载。如果代码在高频路径反复用 CGLIB（如每次 `new Enhancer()` 未缓存）或脚本引擎生成新类，且其类加载器被静态缓存持有无法释放，元空间就会不断扩张，触发频繁 Full GC 仍回收不掉，最终抛出 `OutOfMemoryError: Metaspace`。
- **【面试官追问与深挖】**：
  - **追问 1：JDK 动态代理和 CGLIB 代理谁更耗 Metaspace？** JDK 动态代理按接口生成单个 `$ProxyN` 且有 `WeakCache` 缓存；CGLIB 通过 ASM 生成目标类的子类及可能的 `FastClass`，每次生成的类和字节码更大，若未复用代理工厂极易撑爆元空间。
  - **追问 2：线上 Metaspace 持续增长怎么定位？** 开启 `-Xlog:class+load,class+unload` 看哪些类在不断加载；配合 Arthas `classloader -l` 查加载器数量与已加载类总数，锁定异常代理前缀或自定义加载器。

---

### Q26. 对象头里的 Mark Word 在 `synchronized` 锁升级和 GC 中起什么作用？（★）

- **【直接背诵版】**：64 位 HotSpot 下，对象头里的 **Mark Word 占 8 字节（64 bit）**，通过末尾 2–3 bit 标志位复用存储多种运行态元数据，同时支撑 **GC** 和 **`synchronized` 锁升级**：**1）无锁（`001`）**：存 31 bit 延迟计算的 `identityHashCode` 和 **4 bit GC 分代年龄**（上限 $2^4 - 1 = 15$，这就是 `-XX:MaxTenuringThreshold` 最大 15 的物理原因）；**2）偏向锁（`101`）**：存偏向线程 ID、Epoch 和分代年龄，**注意 JDK 15 起默认已禁用偏向锁**（`-XX:-UseBiasedLocking`）；**3）轻量级锁（`00`）**：前 62 bit 指向线程栈帧的 **Lock Record**（原 Mark Word 备份其中）；**4）重量级锁（`10`）**：前 62 bit 指向堆外 **`ObjectMonitor`**；**5）GC 标记（`11`）**：供垃圾回收器标记阶段使用。
- **【面试官追问与深挖】**：
  - **追问 1：为什么调用 `System.identityHashCode()` 会破坏偏向锁？** 偏向锁状态下 Mark Word 被线程 ID 占满，存不下 31 bit 哈希码：无锁态算过哈希码后加锁会直接跳过偏向进轻量级锁；偏向锁态下调哈希码会直接撤销偏向并膨胀为重量级锁。
  - **追问 2：JDK 15+ 默认关闭偏向锁，面试该怎么回答锁升级？** 先把经典四态（无锁 → 偏向 → 轻量级 → 重量级）讲透，再主动补充 **JDK 15（JEP 374）起默认禁用偏向锁**（高并发下撤销 STW 得不偿失），JDK 17 默认直接无锁 → 轻量级 → 重量级，展现版本跟进意识。
- **【如何引到项目上】**：EchoFrame 在 [RoomBatchBroadcaster.join()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L144) 与 [append()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/RoomBatchBroadcaster.java#L216) 按房间粒度加 `synchronized (room)` 缩小锁范围；在 JDK 17 默认禁用偏向锁环境下，低竞争小房间靠 Mark Word CAS 切换轻量级锁，仅高并发大房间竞争时才膨胀为 `ObjectMonitor`。

---

## 四、一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| Q1 | JVM 运行时数据区与线程共享/私有 | 私有 3 区（PC/虚拟机栈/本地栈）不参与 GC；共享 2 区（堆/元空间）+ 堆外直接内存是排错主战场 |
| Q2 | 垃圾判定与 GC Roots | 摒弃循环引用失效的引用计数，用可达性分析 + OopMap 加速枚举（栈变量/静态字段/常量/JNI/锁线程） |
| Q3 | GC 算法与分代假说 | 清除有碎片、复制省时费空间、整理省空间费 STW；弱分代假说决定新生代复制（8:1:1）、老年代清除/整理 |
| Q4 | 常见回收器与 CMS vs G1 | JDK 8 默认 Parallel，JDK 9–17 默认 G1（JDK 14 删 CMS）；G1 靠 Region+RSet+SATB+停顿预测消除碎片 |
| Q5 | 类加载 5 阶段与双亲委派 | 加载→验证→准备（零值/`static final` 常量）→解析→初始化（`<clinit>`）；双亲委派防重防篡改 |
| Q6 | 如何打破双亲委派 | 重写 `loadClass()` 或借 TCCL；三大经典案例：JDBC SPI、Tomcat `WebAppClassLoader`、Spring Boot Fat Jar |
| Q7 | 四种引用与 `ThreadLocal` 泄漏 | 强永不收、软 OOM 前收、弱 GC 就收、虚配队列收堆外；`ThreadLocalMap` Key 弱 Value 强，线程池必 `finally remove()` |
| Q8 | OOM 类型与排查流程 | 五大 OOM（Heap/GC Overhead/Metaspace/Direct/Native Thread）；保现场（HeapDump）→ 止损重启 → MAT 查 Dominator Tree & GC Roots |
| Q9 | CPU 飙高排查流程 | `top` → `top -Hp` → `printf %x` → 连续 3 次 `jstack` 判业务死循环还是 GC 线程（配 `jstat`），或 Arthas `thread -n` + 火焰图 |
| Q10 | 堆外内存与 Netty 泄漏排查 | `DirectByteBuffer` 少一次拷贝靠 `Cleaner` 释放；Netty 靠引用计数 `retainedDuplicate/release`，用 `PARANOID` + NMT 定位 |
| Q11 | Minor/Major/Mixed/Full GC 触发 | Eden 满 YGC；G1 超 IHOP(45%) Mixed GC；老年代/元空间满、晋升/担保失败、G1 转移失败或 `System.gc()` 触发 Full GC |
| Q12 | 对象创建 5 步与内存布局 | 类检查→分配(TLAB/CAS)→零值→对象头→`<init>`；布局=MarkWord(8B)+Klass(4B 压缩)+实例+8B 对齐，空对象 16B |
| Q13 | 常用排查工具实战 | `jps` 查进程、`jstat -gcutil` 看 GC 趋势、`jstack` 查栈死锁、`jmap` 慎用（STW）、`jcmd` 全能、Arthas 在线 `trace/watch/profiler` |
| Q14 | 内存分配策略与 TLAB/逃逸分析 | Eden/TLAB 优先、大对象直入老年代/Humongous、年龄 15/动态年龄 50%、逃逸分析靠标量替换替代堆分配与锁消除 |
| Q15 | G1 底层原理（Region/RSet/SATB） | 2048 等大 Region（1–32MB）+ RSet 卡表免全堆扫 + SATB 写前屏障防漏标 + 收益优先 Mixed GC 控停顿 |
| Q16 | STW、安全点与安全区域 | STW 保引用快照一致；主动轮询安全点防长循环拖累 TTSP；阻塞线程靠安全区域兜底；JDK 10+ 局部握手减全局 STW |
| Q17 | 三色标记与多标/漏标解法 | 多标=浮动垃圾可容忍；漏标=黑指白+灰断白，CMS 增量更新（写后）破前者，G1 SATB（写前）破后者 |
| Q18 | 方法区、永久代与元空间 | 方法区是规范，JDK 8 元空间（本地内存）取代永久代解决大小难估与 GC 耦合；线上必须设 `-XX:MaxMetaspaceSize` |
| Q19 | JVM 常用参数与容器化避坑 | 容器用 `MaxRAMPercentage` 留足 25%–40% 非堆余量防 cgroup 137 强杀；必配 `MaxMetaspaceSize`、`MaxDirectMemorySize`、OOM 退出与 GC 日志 |
| Q20 | ZGC 染色指针与读屏障 | 64 位指针高位编码颜色 + 多重映射 + 读屏障“自愈”实现并发转移，停顿亚毫秒级与堆大小解耦（JDK 21 支持分代） |
| Q21 | 内存泄漏典型场景 | 无界静态集合、`ThreadLocal` 未删、流/ByteBuf 未关、监听未注销、内部类隐式引用、改 `HashMap` Key 哈希字段 |
| Q22 | 虚拟机栈帧与栈异常区别 | 栈帧含局部变量表（Slot 复用）/操作数栈/动态链接/返回地址；过深递归抛 `StackOverflowError`，线程过多抛 native thread OOM |
| Q23 | JIT 分层编译与方法内联 | 解释+C1/C2 分层编译兼顾启动与峰值；方法调用/回边计数器探热点；短方法内联消栈开销并解锁逃逸分析，防 CodeCache 满 |
| Q24 | StringTable 与 `intern()` | JDK 7+ 迁入堆中，`intern()` 首次仅登记堆对象引用不复制；禁止对海量不重复字符串滥用 `intern()` 拖慢 YGC |
| Q25 | 类卸载与 Metaspace OOM | 实例全收 + ClassLoader 回收 + `Class` 无引用才可卸载；动态代理/脚本不缓存且加载器泄漏会撑爆 Metaspace |
| Q26 | Mark Word 与锁升级/GC 年龄 | 8B Mark Word 复用锁标志+4bit 年龄(上限 15)+31bit 哈希；算 `identityHashCode` 破偏向锁，JDK 15+ 默认已禁用偏向锁 |
