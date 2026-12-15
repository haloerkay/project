# 04. Spring / Spring Boot / MyBatis(-Plus) / 鉴权（可直接背诵版）

> **适用版本口径**：JDK 17、Spring Framework 6.x、Spring Boot 3.5.x（`jakarta.*` 包路径、自动配置改用 `AutoConfiguration.imports`）、MyBatis 3.5.x / MyBatis-Plus 3.5.12、MySQL 8.0 InnoDB、Redis 7。文中凡引用 EchoFrame（tree `694bf26`）与 PaperPilot（commit `dcfb236`）均基于静态源码核验，严格区分**源码事实**、**工程推断**与**改进建议**。

---

## 一、专题知识框架

```mermaid
flowchart LR
    ROOT["Spring / MyBatis / 鉴权体系"] --> CORE["Spring Core 容器与代理"]
    ROOT --> TX["Spring 事务管理"]
    ROOT --> WEB["Spring MVC 与 Spring Boot"]
    ROOT --> ORM["MyBatis 与 MyBatis-Plus"]
    ROOT --> AUTH["认证鉴权与密码安全"]

    CORE --> C1["IOC / DI 与构造器注入"]
    CORE --> C2["Bean 生命周期与钩子"]
    CORE --> C3["作用域与线程安全"]
    CORE --> C4["三级缓存解决循环依赖"]
    CORE --> C5["AOP: JDK 动态代理 vs CGLIB"]

    TX --> T1["@Transactional vs TransactionTemplate"]
    TX --> T2["7 种传播行为与隔离级别"]
    TX --> T3["事务失效 8 大场景"]
    TX --> T4["afterCommit 提交后回调"]

    WEB --> W1["DispatcherServlet 请求全流程"]
    WEB --> W2["Filter / Interceptor / AOP 顺序"]
    WEB --> W3["自动配置与 Starter 机制"]
    WEB --> W4["全局异常处理与 @Scheduled"]

    ORM --> O1["Mapper 代理与执行流程"]
    ORM --> O2["#{} vs ${} 防 SQL 注入"]
    ORM --> O3["一二级缓存与脏读"]
    ORM --> O4["MyBatis-Plus 增强与避坑"]

    AUTH --> A1["JWT 结构与 Redis 在线态踢人"]
    AUTH --> A2["PBKDF2 / bcrypt 与防时序攻击"]
    AUTH --> A3["SSO / OAuth 2.0 / 双 Token"]
```

---

## 二、项目高频联动 Top 5

1. **从事务隔离级别 / 锁竞争问到弹幕落库**：面试官问“Spring 默认隔离级别与 MySQL RR 的区别”时，直接引出 EchoFrame 的 `BulletIngestionService` 显式声明 `Isolation.READ_COMMITTED` 并按 `videoId` 升序加 `FOR UPDATE` 行锁，降低间隙锁与死锁概率。
2. **从 `@Transactional` 原理 / 长事务问到分片合并**：面试官问“声明式事务和编程式事务怎么选”时，引出 EchoFrame 的 `UploadSessions.merge()` 用 `TransactionTemplate`（超时 5 秒）把耗时的 MinIO 对象合并剥离到两个短事务之间，靠租约和递增围栏号防止并发覆盖。
3. **从缓存一致性 / 事务回调问到创作者改删稿件**：面试官问“更新 DB 后怎么删缓存避免脏数据”时，引出 EchoFrame 的 `CreatorWorkspace.invalidate()` 注册 `TransactionSynchronizationManager.afterCommit()` 在提交后删 Redis，并联动 `VideoServiceImpl.videoDetail()` 的 `sourceVersion` 读侧兜底。
4. **从 Interceptor 执行顺序 / JWT 主动失效问到双入口统一鉴权**：面试官问“JWT 怎么踢人、鉴权放 Filter 还是 Interceptor”时，引出 EchoFrame 的 `JWTInterceptor` + `SessionAuthentication`（HTTP 与 Netty WebSocket 复用同一套「HS256 验签 + Redis 单端在线态比对」）。
5. **从密码加密 / 安全编码问到平滑升级**：面试官问“数据库密码怎么存、如何防时序攻击”时，引出 EchoFrame 的 `PasswordHashes`（`PBKDF2WithHmacSHA256` 60 万次迭代 + 16 字节随机盐 + `MessageDigest.isEqual`）以及登录时通过 SQL 条件更新把旧 MD5 密文无感升级为 PBKDF2。

---

## 三、高频面试题精讲（按面试频率排序）

### Q1. 什么是 Spring IOC 和 DI？底层是怎么实现的？（★★★）

- **【直接背诵版】**：IOC（控制反转）是把对象的创建、组装和生命周期管理权从业务代码交给 Spring 容器；DI（依赖注入）是 IOC 最核心的实现方式，容器在创建对象时自动把它依赖的组件注入进来。底层实现分三步：1）**资源定位与解析**：`BeanDefinitionReader` 扫描 `@Component`、`@Bean` 或配置类，把元数据封装成 `BeanDefinition`，注册到 `DefaultListableBeanFactory` 的 `beanDefinitionMap`（`ConcurrentHashMap`）；2）**反射实例化**：容器根据 `BeanDefinition` 通过反射（或 CGLIB）创建对象，默认单例 Bean 缓存在 `singletonObjects` 中；3）**依赖注入与装配**：通过 `AutowiredAnnotationBeanPostProcessor` 等后置处理器解析构造器、字段或 Setter 依赖，递归查找或创建目标 Bean 完成注入，从而实现组件解耦与面向接口编程。
- **【面试官追问与深挖】**：
  1. **IOC 和 DI 是等价的吗？** 不是。IOC 是设计思想，除了依赖注入（DI），还有依赖查找（DL，如 `ApplicationContext.getBean()`、`ObjectProvider.getIfAvailable()`）；DI 是目前最主流的落地方式。
  2. **`BeanFactory` 启动时就会创建所有 Bean 吗？** 单纯的 `BeanFactory` 是懒加载，调用 `getBean()` 才创建；Spring Boot 使用的 `ApplicationContext` 在 `refresh()` 阶段的 `finishBeanFactoryInitialization()` 会提前实例化所有非懒加载的单例 Bean，便于启动期尽早暴露配置错误。
  3. **容器中同一接口有多个实现类怎么避免 `NoUniqueBeanDefinitionException`？** 可以通过 `@Primary` 指定默认实现、`@Qualifier("beanName")` 指定名称、`@Resource` 按名称匹配，或直接注入 `List<Interface>` / `Map<String, Interface>` 收集全部实现做策略模式。
- **【如何引到项目上】**：在 EchoFrame 里，新写的业务应用层如 [CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L18-L20) 全部用构造器注入管理依赖；针对可选的 Agent 桥接组件（默认关闭），[CanalClient.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L42-L43) 和 [AgentBridgeConfiguration.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeConfiguration.java#L25-L29) 用 `ObjectProvider` 延迟按需查找（`getIfAvailable()`），避免缺少可选 Bean 导致主服务启动失败。

---

### Q2. Spring Bean 的完整生命周期是怎样的？（★★★）

- **【直接背诵版】**：Spring 单例 Bean 的生命周期核心可以记成“**实例化 → 属性填充 → 初始化 → 使用 → 销毁**”五大阶段，中间穿插 `Aware` 回调和 `BeanPostProcessor` 扩展点：1）**实例化**：容器根据 `BeanDefinition` 调用构造器（或工厂方法）在堆上创建原始对象，未赋值属性；2）**属性填充（Populate）**：递归注入 `@Autowired`、`@Resource`、`@Value` 依赖；3）**初始化**：依次执行 `Aware` 接口回调（`BeanNameAware` → `BeanFactoryAware` → `ApplicationContextAware`）、`BeanPostProcessor.postProcessBeforeInitialization`（`@PostConstruct` 在此触发）、`InitializingBean.afterPropertiesSet()`、自定义 `initMethod`，最后执行 `BeanPostProcessor.postProcessAfterInitialization`（**AOP 动态代理通常在这里生成**）；4）**使用**：放入一级缓存 `singletonObjects` 供业务调用；5）**销毁**：容器关闭时依次触发 `@PreDestroy`、`DisposableBean.destroy()` 和自定义 `destroyMethod`。

```mermaid
flowchart LR
    A["1. 实例化\n构造器创建原始对象"] --> B["2. 属性填充\nDI 注入依赖"]
    B --> C["3. Aware 回调\nBeanName / Context"]
    C --> D["4. 前置处理\n@PostConstruct"]
    D --> E["5. 初始化方法\nafterPropertiesSet / initMethod"]
    E --> F["6. 后置处理\n生成 AOP 动态代理"]
    F --> G["7. 放入一级缓存\n正常业务使用"]
    G --> H["8. 容器关闭销毁\n@PreDestroy / destroyMethod"]
```

- **【面试官追问与深挖】**：
  1. **`BeanPostProcessor` 和 `BeanFactoryPostProcessor` 的区别？** `BeanFactoryPostProcessor` 作用在 Bean 实例化**之前**，用于修改 `BeanDefinition`（如 `ConfigurationClassPostProcessor` 解析 `@Configuration`、占位符 `${}` 替换）；`BeanPostProcessor` 作用在每个 Bean 实例化**之后**的初始化前后（如 AOP 代理 `AnnotationAwareAspectJAutoProxyCreator`）。
  2. **`@PostConstruct`、`InitializingBean`、`initMethod` 的执行顺序？** 依次是 `@PostConstruct`（由 `InitDestroyAnnotationBeanPostProcessor` 在前置处理触发）→ `InitializingBean.afterPropertiesSet()` → `@Bean(initMethod = ...)`；销毁顺序同样是 `@PreDestroy` → `DisposableBean.destroy()` → `destroyMethod`。
  3. **`@PostConstruct` 和 `CommandLineRunner` / `ApplicationReadyEvent` 有什么区别？** `@PostConstruct` 在单个 Bean 初始化时执行，此时其他 Bean 可能还没初始化完，且阻塞启动流程；`CommandLineRunner` 和 `ApplicationReadyEvent` 在整个 Spring 上下文刷新完成、所有 Bean 就绪后才触发，更适合缓存预热和拉起后台消费者线程。
- **【如何引到项目上】**：EchoFrame 严格按生命周期阶段拆分启停动作：[NettyService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L90-L101) 用 `@PostConstruct` 另起线程绑定端口避免卡死启动，用 [`@PreDestroy`](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L146-L166) 优雅关闭连接池；[FullSyncVideoToBloom.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/job/FullSyncVideoToBloom.java#L16-L34) 用 `CommandLineRunner` 启动后预热布隆过滤器；[CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L32-L36) 监听 `ApplicationReadyEvent` 才开启后台轮询；[AgentBridgeConfiguration.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeConfiguration.java#L16-L20) 通过 `@Bean(destroyMethod = "close")` 关闭数据源。类似思想在 PaperPilot 的 FastAPI [`_lifespan`](../../paperpilot/web/server.py#L79-L116) 中也用于启动恢复工作流和停机清理后台任务。

---

### Q3. Spring 如何解决循环依赖？为什么需要三级缓存而不是二级？构造器注入为什么解决不了？（★★★）

- **【直接背诵版】**：Spring 默认只解决**单例 Bean + 属性/Setter 注入**的循环依赖，核心靠 `DefaultSingletonBeanRegistry` 中的**三级缓存**提前暴露尚未初始化完成的半成品引用。三级缓存分别是：1）一级缓存 `singletonObjects`：存完全初始化好的成品单例；2）二级缓存 `earlySingletonObjects`：存已提前暴露、但未走完属性填充和初始化的早期对象（或早期代理）；3）三级缓存 `singletonFactories`：存 `ObjectFactory` 工厂函数，用于按需生成早期对象或 AOP 代理。流程上，A 实例化后先把自己的 `ObjectFactory` 放进三级缓存，填充属性时发现依赖 B；B 创建时依赖 A，从三级缓存调工厂拿到 A 的早期引用（若 A 需 AOP 则提前生成代理）并升入二级缓存；B 创建完进一级缓存返回给 A，A 完成初始化后也迁入一级缓存并清掉二三级缓存。
- **【面试官追问与深挖】**：
  1. **为什么一定要三级缓存，二级缓存不行吗？** 如果没有 AOP，两级缓存就能解决；但有了 AOP 后，若只用二级缓存，要么必须在每个 Bean 刚实例化时就提前创建代理（违背 Spring“在初始化后 `postProcessAfterInitialization` 才做代理”的生命周期设计，且无循环依赖也提前代理），要么暴露原始对象导致 B 注入的是原对象而一级缓存存的是代理对象（身份不一致）。三级缓存存 `ObjectFactory` 是一种**延迟决策**：没循环依赖就正常走完生命周期再代理；一旦发生循环依赖才回调 `getEarlyBeanReference()` 提前生成代理并缓存到二级缓存，保证多次被依赖拿到同一个代理实例。
  2. **为什么构造器注入解决不了循环依赖？** 因为放入三级缓存的时机在**实例化完成之后、属性填充之前**（`addSingletonFactory`）。构造器注入在实例化阶段就需要入参 B，此时 A 连 `new` 都没完成，还没法把自己的 `ObjectFactory` 放进三级缓存，只能直接抛 `BeanCurrentlyInCreationException`。
  3. **还有哪些循环依赖 Spring 解决不了？怎么破？** 原型（`prototype`）作用域 Bean（不缓存）、以及带 `@Async` 的循环依赖（`AsyncAnnotationBeanPostProcessor` 不支持提前暴露代理，最终会校验原始对象与代理对象不一致报错）。另外 **Spring Boot 2.6+（含 3.x）默认禁止循环依赖**（`spring.main.allow-circular-references=false`）。最佳实践是**重构抽离公共下层 Service**，实在临时绕过可用 `@Lazy` 或 `ObjectProvider` 延迟注入。
- **【如何引到项目上】**：EchoFrame 在 Spring Boot 3.5.4 默认关闭循环依赖的前提下，按分层边界避免环状依赖（如 `Controller → Service/Application → Mapper/JdbcTemplate` 单向依赖），例如 [CommentServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L40-L49) 与 [BulletServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L21-L25) 均单向委托给 `CreatorWorkspace` 处理删除逻辑，不反向依赖各业务 Service。

---

### Q4. Spring AOP 的底层原理是什么？JDK 动态代理和 CGLIB 有什么区别？Spring Boot 默认用哪种？（★★★）

- **【直接背诵版】**：Spring AOP 的核心是**运行时动态代理 + 拦截器责任链**。容器在 Bean 初始化后置处理器 `AnnotationAwareAspectJAutoProxyCreator` 中判断目标 Bean 是否匹配切点（如 `@Transactional`、`@Aspect`），若匹配就为其生成代理对象放入容器。调用代理方法时，会先串联起所有匹配的 `MethodInterceptor`（`ReflectiveMethodInvocation` 责任链），在目标方法前后织入增强逻辑。底层有两种代理实现：1）**JDK 动态代理**：基于接口生成实现类（`Proxy.newProxyInstance` + `InvocationHandler`），JDK 原生支持、生成快，但要求目标类必须实现接口，且只能代理接口方法；2）**CGLIB 动态代理**：基于 ASM 字节码框架生成目标类的子类并重写非 `final` 方法，不要求实现接口，但无法代理 `final` 类和 `final`/`private`/`static` 方法。**版本注意**：Spring Framework 默认有接口走 JDK、无接口走 CGLIB；但 **Spring Boot 2.x 及 3.x 默认将 `spring.aop.proxy-target-class` 设为 `true`，统一优先使用 CGLIB**（避免按具体实现类注入时因 JDK 代理报错）。
- **【面试官追问与深挖】**：
  1. **JDK 动态代理和 CGLIB 性能谁更快？** 早期 JDK 6/7 时期 CGLIB 的 `FastClass` 索引调用比反射略快，但 JDK 8+（尤其是 JDK 17）对反射做了深度 JIT 优化和 `MethodHandles` 改造，两者运行期调用开销差距极小；CGLIB 首次生成字节码略慢且占用一定 Metaspace，选型主要看是否需要代理类本身而非性能。
  2. **Spring AOP 和 AspectJ 有什么区别？** Spring AOP 是**运行时动态代理**，只支持 Spring Bean 的**方法级别**切入；AspectJ 是**编译期/类加载期静态织入**（直接改字节码），支持字段、构造器、非 Spring 对象甚至私有方法切入。Spring 只是借用了 AspectJ 的切点表达式语法和注解（`@Aspect`、`@Pointcut`），底层代理机制仍是 Spring 自己实现的。
  3. **同一个目标方法命中多个切面时，执行顺序怎么控制？** 通过 `@Order(值越小优先级越高)` 或实现 `Ordered` 接口控制；外层切面的前置先执行、后置最后执行（类似洋葱模型）。例如自定义日志/分布式锁切面配合 `@Transactional` 时，**分布式锁切面的优先级必须高于事务切面**（即 `@Order` 更小），确保锁在事务提交后再释放。
- **【如何引到项目上】**：EchoFrame 基于 Spring Boot 3.5.4，默认走 CGLIB 代理，因此像 [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L17-L36) 和 [CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L13-L41) 都没有定义接口，依然可以直接通过 `@Transactional` 被 CGLIB 增强（前提是类和方法不能声明为 `final` 或 `private`）。

---

### Q5. Spring 事务管理与 `@Transactional` 的底层原理是什么？声明式事务和编程式事务怎么选？（★★★）

- **【直接背诵版】**：Spring 本身不直接实现事务，而是对底层 JDBC/MyBatis 的事务做了一层抽象（核心接口 `PlatformTransactionManager`，JDBC 下是 `DataSourceTransactionManager`）。声明式 `@Transactional` 底层基于 **AOP 动态代理 + `ThreadLocal`**：1）代理对象拦截方法调用，进入 `TransactionInterceptor.invoke()`；2）根据注解属性获取或新建连接，调用 `conn.setAutoCommit(false)` 开启事务，并通过 `TransactionSynchronizationManager` 把数据库连接绑定到当前线程的 `ThreadLocal`（`resources` Map）中，确保同一线程内多次 Dao/JdbcTemplate 操作复用同一个连接；3）业务正常返回则提交事务并解绑归还连接；抛出符合回滚规则的异常（默认仅 `RuntimeException` 和 `Error`）则触发回滚。选型上，**常规 CRUD 写操作用声明式 `@Transactional` 代码简洁；涉及远程 RPC/对象存储慢 I/O 或需要精确控制细粒度事务边界时，必须改用编程式 `TransactionTemplate`**，避免长事务拖垮数据库连接池。
- **【面试官追问与深挖】**：
  1. **为什么强烈不建议在 `@Transactional` 方法里做 HTTP/MQ/OSS 远程调用？** 开启事务后数据库连接会被当前线程一直持有直到方法结束；如果外部 I/O 耗时 3 秒或超时，会长时间占用 HikariCP 连接池（默认仅 10 条连接）和 InnoDB 行锁，并发一高就会瞬间打满连接池引发雪崩。
  2. **`@Transactional(readOnly = true)` 有什么实际优化作用？** 并非只读检查摆设：对于 MySQL InnoDB，标记只读事务后可免去分配事务 ID（TRX_ID）与部分锁管理开销，且在读写分离架构中框架可据此把请求路由到从库；另外在 Hibernate/JPA 下会跳过脏检查（Flush）。
  3. **`@Transactional(timeout = ...)` 是怎么生效的？** Spring 会在开启事务时记录截止时间戳，在通过 `JdbcTemplate`/MyBatis 执行每条 SQL 前把剩余时间设置到 JDBC `Statement.setQueryTimeout()`；注意它只约束 SQL 执行，不会直接中断纯 Java 死循环或外部 HTTP 调用。
- **【如何引到项目上】**：EchoFrame 中声明式与编程式事务分工很清晰：三连互动 [VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L346-L433) 全是本地短 SQL，直接用 `@Transactional(rollbackFor = Exception.class)`；而大文件分片合并 [UploadSessions.merge()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L16-L20) 专门改用编程式 `TransactionTemplate`（显式 `tx.setTimeout(5)`），在 [`merge()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L56-L84) 中先用短事务抢占租约与递增围栏号 `fence`，把耗时的 MinIO `objects.compose()` 放到事务外执行，成功后再起第二个短事务校对 `fence` 并落库 `COMPLETE`，避免长事务占满连接池。

---

### Q6. `@Transactional` 失效的 8 大常见场景有哪些？如何排查和规避？（★★★）

- **【直接背诵版】**：`@Transactional` 失效本质上逃不出两大根因：**要么没走代理，要么异常/引擎不触发回滚**，常见 8 大场景可以直接按组记忆：1）**同类自调用**：`this.methodB()` 直接调本类方法，绕过了代理对象；2）**方法访问权限非 `public`**：Spring 事务切面默认只拦截 `public` 方法（`private`/`protected`/包级均静默忽略，且不报错）；3）**异常被 `try-catch` 吞掉**：代理捕获不到异常就会正常提交；4）**抛出受检异常（Checked Exception）未配 `rollbackFor`**：默认只对 `RuntimeException` 和 `Error` 回滚，像 `IOException`、`Exception` 不会回滚，规范写法一律加 `rollbackFor = Exception.class`；5）**数据库存储引擎不支持事务**：如 MySQL 的 MyISAM；6）**类未被 Spring 托管**（自己 `new` 的对象或没加 `@Service`/`@Component`）；7）**方法内新开子线程写库**：数据库连接绑定在当前线程 `ThreadLocal`，子线程拿不到父事务上下文；8）**传播行为配置不当**：如误配为 `NOT_SUPPORTED` 或 `NEVER`。
- **【面试官追问与深挖】**：
  1. **同类自调用怎么解决？** 最推荐**拆分到另一个 Service Bean**；其次可通过注入自身代理（构造器/延迟注入 `@Lazy` 自身或 `ObjectProvider`），或者使用 `AopContext.currentProxy()`（需配 `@EnableAspectJAutoProxy(exposeProxy = true)`，侵入性强不首选）。
  2. **如果 `final` 方法上加 `@Transactional` 会怎样？** CGLIB 无法重写 `final` 方法，代理拦截不到调用，事务同样静默失效；如果类是 `final` 的，Spring 启动生成 CGLIB 代理时会直接报错。
  3. **加了 `synchronized` 又加 `@Transactional` 会有什么隐蔽并发坑？** 如果 `synchronized` 写在 `@Transactional` 方法**内部**，同步锁会在方法返回前释放，但此时事务代理还没来得及 `commit`！其他线程抢到锁进入后（在 RC 或 RR 下）读不到上一事务未提交的数据，极易出现并发重复插入或超卖。正确做法是**把锁放在事务外层**（Controller/外层无事务方法加锁，或使用更高优先级的锁切面），并配合数据库唯一索引兜底。
- **【如何引到项目上】**：读 EchoFrame 源码时我特意核查了事务边界：一是所有核心写接口（如 [VideoServiceImpl.submit()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L93-L101)）都显式写了 `rollbackFor = Exception.class` 覆盖受检异常；二是发现两处值得留意的工程边界——[CommentServiceImpl.createCommentVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L53-L67) 内部直接自调用 `createAuthorComment()`（当前因外层已有事务而共用，若外层取消事务就会失效）；三是 [UserServiceImpl.register()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L135-L151) 在 `@Transactional` 内部调用含 `synchronized (account.intern())` 的 [`saveUserAndGenerateToken()`](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L415-L445)，且 [`user`](../../EchoFrame/deploy/site/business-schema.sql#L74-L88) 表 `email` 尚未建唯一索引（**改进建议**：给 `email` 加唯一索引并把锁外移或直接依赖唯一索引防重）。

---

### Q7. Spring 事务的 7 种传播行为是什么？重点讲 `REQUIRED`、`REQUIRES_NEW` 和 `NESTED` 的区别。（★★★）

- **【直接背诵版】**：事务传播行为定义的是**“当一个事务方法调用另一个事务方法时，事务该如何传递”**。Spring 定义了 7 种，可按“当前有事务时怎么处理”记成三组：1）**支持当前事务**：`REQUIRED`（默认：有就加入，没有就新建）、`SUPPORTS`（有就加入，没有就非事务执行）、`MANDATORY`（有就加入，没有直接抛异常）；2）**不支持当前事务**：`REQUIRES_NEW`（挂起当前事务，总是另开全新独立事务）、`NOT_SUPPORTED`（挂起当前事务，非事务执行）、`NEVER`（当前有事务就抛异常）；3）**嵌套事务**：`NESTED`（有事务则在当前事务内建数据库 `SAVEPOINT` 保存点，没有则同 `REQUIRED`）。面试最核心的是三者区别：`REQUIRED` 父子同生共死；`REQUIRES_NEW` 完全独立两个连接，子提交不受父回滚影响；`NESTED` 共享同一连接，子回滚只回滚到保存点不影响父，但父回滚会连带回滚子。
- **【面试官追问与深挖】**：
  1. **`REQUIRED` 模式下，外层把内层抛出的异常 `try-catch` 住了，外层能正常提交吗？** **不能！** 因为两者共用同一物理事务，内层抛异常退出代理时，Spring 会把该事务状态打上 `rollbackOnly = true` 标记；外层哪怕 `catch` 住异常继续往下走，最后提交时也会抛出 `UnexpectedRollbackException` 并整体回滚。如果需要“内层失败不影响外层”，必须改用 `REQUIRES_NEW` 或 `NESTED`。
  2. **`REQUIRES_NEW` 在高并发下有什么隐蔽的死锁风险？** **数据库连接池饥饿死锁**！外层方法已占着连接 1 且未归还，调内层 `REQUIRES_NEW` 时需要申请连接 2；如果并发线程数 ≥ 连接池最大连接数（如 HikariCP 默认 10），所有线程都拿着外层连接等内层连接，谁也拿不到，直接卡死直到连接超时。
  3. **`REQUIRES_NEW` 和 `NESTED` 各自适合什么业务场景？** `REQUIRES_NEW` 适合**审计日志/扣费流水记录**（即使主业务回滚，操作日志也必须保留）；`NESTED` 适合**批量导入/主流程中的可选子步骤**（单条子记录失败回滚到保存点、不影响其他条，但如果整单主流程失败则全部一起回滚，且只占 1 条连接不会饿死连接池）。
- **【如何引到项目上】**：EchoFrame 删除评论和弹幕时，[CommentServiceImpl.deleteCommentVideo()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CommentServiceImpl.java#L122-L128) 和 [BulletServiceImpl.deleteVideoBullet()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L27-L33) 开启外层 `@Transactional`，内部调用 [CreatorWorkspace.deleteFeedback()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L79-L119)（默认 `REQUIRED`），两者共享同一事务边界，确保删除记录、写弹幕墓碑、重算计数与提交后删缓存处于同一原子提交点。

---

### Q8. Spring 事务隔离级别有哪些？为什么在项目里显式用 `READ_COMMITTED` 而不用默认 `REPEATABLE_READ`？（★★★）

- **【直接背诵版】**：Spring 定义了 5 种隔离级别枚举：`ISOLATION_DEFAULT`（默认，沿用底层数据库自身配置，MySQL InnoDB 为 RR、Oracle/PostgreSQL 为 RC）、`READ_UNCOMMITTED`（读未提交，存在脏读）、`READ_COMMITTED`（读已提交，解决脏读，存在不可重复读与幻读）、`REPEATABLE_READ`（可重复读，InnoDB 通过 MVCC 快照读 + Next-Key Lock 当前读在很大程度上抑制幻读）和 `SERIALIZABLE`（串行化，吞吐最低）。在大厂高并发业务中，很多核心写入场景会显式降级为 `READ_COMMITTED`：1）**显著减少锁竞争与死锁概率**：RC 下 InnoDB 仅对记录加行锁（Record Lock），不加间隙锁（Gap Lock，外键与唯一键冲突检查除外），并发插入与更新吞吐更高；2）**每次读取拿最新快照**：适合幂等去重、状态机校验场景，能第一时间看到其他事务刚提交的记录；3）**历史前提已满足**：MySQL 8 默认 `binlog_format = ROW`，早已不再要求 RR 保证主从复制一致性。
- **【面试官追问与深挖】**：
  1. **RC 下为什么更容易读到最新提交？MVCC 的 ReadView 创建时机有什么区别？** 在 `REPEATABLE_READ` 下，事务中**第一次执行普通 `SELECT` 快照读**时生成 `ReadView` 并复用至事务结束；而在 `READ_COMMITTED` 下，**每一条普通 `SELECT` 语句**都会重新生成一个新的 `ReadView`，因此能看到其他并发事务刚刚提交的数据。
  2. **RC 下不加间隙锁，那 `SELECT ... FOR UPDATE` 怎么保证并发安全？** `SELECT ... FOR UPDATE` 属于当前读，依然会对命中的索引记录加排他行锁（X 锁）；在 `WHERE` 条件走主键或唯一索引等值命中时，能够精确锁住目标父行，将同一实体的并发写串行化。如果出现多行加锁，必须按统一主键顺序加锁以降低死锁概率（但工程上不能据此承诺无死锁，仍需结合重试兜底）。
  3. **Spring 里设置的 `isolation` 底层是怎么生效的？** `DataSourceTransactionManager.doBegin()` 会调用 `DataSourceUtils.prepareConnectionForTransaction()` 执行 `conn.setTransactionIsolation(...)`，并在事务结束归还连接前把连接的原始隔离级别恢复回去，防止污染连接池中的其他事务。
- **【如何引到项目上】**：EchoFrame 的批量弹幕幂等落库 [BulletIngestionService.persistBatch()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L28-L56) 显式标注了 `@Transactional(isolation = Isolation.READ_COMMITTED, rollbackFor = Exception.class)`：落库前先用 `TreeSet` 按 `videoId` 升序执行 `SELECT video_id FROM video WHERE video_id=? AND is_delete=0 FOR UPDATE` 协调写入与审核删除，再在 RC 级别下查询最新的 `deleted_bullet` 墓碑与已存弹幕完成幂等判定——既减少 RR 间隙锁冲突，又通过有序加锁降低死锁概率（不承诺无死锁，异常交由 RocketMQ 消费重试兜底）。

---

### Q9. Spring MVC 处理一个 HTTP 请求的完整流程是什么？（★★★）

- **【直接背诵版】**：Spring MVC 的核心前端控制器是 `DispatcherServlet`，所有 HTTP 请求都会先进入它的 `doDispatch()` 方法，按 7 步完成处理：1）**路由匹配**：调用 `HandlerMapping`（最常用 `RequestMappingHandlerMapping`）根据 URL、HTTP Method 找到对应的处理方法，并包装成包含目标 Handler 和拦截器链的 `HandlerExecutionChain`；2）**获取适配器**：遍历 `HandlerAdapter` 找到匹配的执行器（`RequestMappingHandlerAdapter`）；3）**执行前置拦截器**：顺序执行拦截器链的 `preHandle()`，任一返回 `false` 即中断；4）**参数解析与业务执行**：由 `HandlerAdapter` 调用 `HandlerMethodArgumentResolver` 解析 `@RequestParam`/`@PathVariable`/`@RequestBody`（底层走 `HttpMessageConverter` 如 Jackson 反序列化）并做 `@Valid` 校验，再反射调用 Controller 方法；5）**返回值处理**：前后端分离下 `@RestController`（`@ResponseBody`）直接由 `HttpMessageConverter` 序列化为 JSON 写入响应体，不走视图解析器；6）**后置拦截与异常处理**：正常则逆序执行 `postHandle()`，若前面抛出异常则交给 `HandlerExceptionResolver`（如 `@RestControllerAdvice`）；7）**收尾回调**：无论成功或异常，最终在 `finally` 中逆序执行已通过 `preHandle` 拦截器的 `afterCompletion()` 做资源清理。

```mermaid
sequenceDiagram
    participant C as "客户端"
    participant DS as "DispatcherServlet"
    participant HM as "HandlerMapping"
    participant INT as "HandlerInterceptor"
    participant HA as "HandlerAdapter"
    participant CTL as "Controller"
    participant EX as "ExceptionResolver"

    C->>DS: HTTP 请求
    DS->>HM: 查找路由与拦截器链
    HM-->>DS: HandlerExecutionChain
    DS->>INT: 顺序执行 preHandle()
    INT-->>DS: true 放行
    DS->>HA: 执行适配器(参数绑定/Jackson/@Valid)
    HA->>CTL: 调用业务方法
    CTL-->>HA: 返回 BaseResponse(Jackson 序列化)
    HA-->>DS: 写响应体完成
    DS->>INT: 逆序执行 postHandle()
    Note over DS,EX: 若发生异常则交由 @RestControllerAdvice 处理
    DS->>INT: 逆序执行 afterCompletion()
    DS-->>C: 返回 HTTP JSON 响应
```

- **【面试官追问与深挖】**：
  1. **为什么还需要 `HandlerAdapter` 这一层适配器，直接反射调 Controller 不行吗？** Spring MVC 支持多种形态的 Handler（注解 `@RequestMapping` 方法、实现 `Controller` 接口、静态资源 `HttpRequestHandler`、函数式路由 `RouterFunction`），通过适配器模式把差异屏蔽在 `HandlerAdapter` 内部，`DispatcherServlet` 主流程无需写一堆 `if-else`。
  2. **前后端分离项目里 `Long` 类型雪花 ID 传给前端为什么会丢精度，在 MVC 哪一环解决？** JavaScript `Number` 基于 IEEE 754 双精度浮点，最大安全整数为 $2^{53}-1$（16 位），而 64 位雪花 ID 有 18~19 位，直接按数字序列化会导致末尾几位变 `0`。通常在 `HttpMessageConverter` 使用的 Jackson `ObjectMapper` 中把 `Long` 统一序列化为 `String`。
  3. **`@RequestBody` 和 `@RequestParam` 能混用吗？一个方法可以写两个 `@RequestBody` 吗？** 可以混用（`@RequestParam` 读 Query/Form，`@RequestBody` 读 Body 流）；但不能写两个 `@RequestBody`，因为 `HttpServletRequest.getInputStream()` 只能读取一次，第二个会读到空流报错。
- **【如何引到项目上】**：EchoFrame 的接口层走标准 `@RestController` + Jackson JSON 链路，其中 [JsonConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/JsonConfig.java#L11-L26) 通过 `@JsonComponent` 自定义 `ObjectMapper`，将 `Long.class` 和 `Long.TYPE` 绑定 `ToStringSerializer`，统一在 `HttpMessageConverter` 输出阶段解决雪花 ID（如 `videoId`/`bulletId`/`userId`）的前端精度丢失问题；异常则由 [GlobalExceptionHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/exception/GlobalExceptionHandler.java#L21-L54) 统一兜底返回 `BaseResponse`。

---

### Q10. Spring Boot 自动配置的底层原理是什么？Starter 机制是怎么工作的？（★★★）

- **【直接背诵版】**：Spring Boot 自动配置的本质是**“约定优于配置 + SPI 机制 + 条件装配”**。入口是主启动类上的 `@SpringBootApplication`，它组合了三个核心注解：`@SpringBootConfiguration`（标记配置类）、`@ComponentScan`（扫描当前包及子包业务 Bean）和 `@EnableAutoConfiguration`（开启自动配置）。底层链路分三步：1）`@EnableAutoConfiguration` 通过 `@Import(AutoConfigurationImportSelector.class)` 触发自动配置导入；2）**加载候选配置类**：在 **Spring Boot 3.x** 中，通过 `ImportCandidates.load()` 扫描所有依赖 JAR 包下的 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件（替代了 2.x 的 `META-INF/spring.factories`）；3）**按条件过滤生效**：利用 `@ConditionalOnClass`（类路径有该类）、`@ConditionalOnMissingBean`（用户没自定义才用默认）、`@ConditionalOnProperty`（配置项匹配）筛掉不满足条件的配置类，只把真正需要的 Bean 注册进容器。Starter 就是把某中间件的**依赖坐标 + 自动配置类 + `@ConfigurationProperties` 属性类**打包在一起，实现“引包即用”。
- **【面试官追问与深挖】**：
  1. **Spring Boot 2.7 和 3.0 在自动配置加载文件上有什么重要变化？** 2.7 开始引入 `AutoConfiguration.imports` 并标记 `spring.factories` 中的 `EnableAutoConfiguration` 为废弃；**Spring Boot 3.0 彻底移除了从 `spring.factories` 加载自动配置的支持**，这也是为什么 Spring Boot 3 必须升级对应版本的 Starter（如 `mybatis-plus-spring-boot3-starter`）。
  2. **如果我想自定义一个 `ObjectMapper` 或 `RedisTemplate` 覆盖默认配置，为什么不会冲突？** 因为官方自动配置类上普遍标注了 `@ConditionalOnMissingBean`，且自动配置类在所有业务 `@Configuration` 解析**之后**才处理；只要检测到用户自己声明了同类型 Bean，官方默认 Bean 就会自动让步不创建。
  3. **如果要手写一个业务 Starter，命名规范和核心步骤是什么？** 命名上官方用 `spring-boot-starter-xxx`，第三方/自研规范用 `xxx-spring-boot-starter`；步骤是：建 `Properties` 配置类（`@ConfigurationProperties`）→ 建 `AutoConfiguration` 类（标注 `@AutoConfiguration` + 条件注解 + `@EnableConfigurationProperties`）→ 在 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 注册全类名。
- **【如何引到项目上】**：EchoFrame 基于 Spring Boot 3.5.4，[pom.xml](../../EchoFrame/pom.xml#L50-L54) 特意选用了适配 SB3 `AutoConfiguration.imports` 规范的 `mybatis-plus-spring-boot3-starter:3.5.12`；主类 [TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L7-L10) 启动自动配置，而模块按需装配则直接复用了 Spring Boot 条件装配思想——如 [AgentBridgeConfiguration.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeConfiguration.java#L11-L14) 用 `@ConditionalOnProperty(name = "agent.bridge.enabled", havingValue = "true")` + `@EnableConfigurationProperties(BridgeProperties.class)` 控制整套桥接 Bean 是否加载。

---

### Q11. Filter、Interceptor 和 AOP 的区别及完整执行顺序是什么？鉴权逻辑应该放哪一层？（★★★）

- **【直接背诵版】**：三者都是做横切拦截的机制，但归属层次与粒度逐层收缩：1）**Filter（过滤器）**属于 Servlet 规范（Tomcat 容器层），在请求进入 `DispatcherServlet` 之前执行，只能拿到 `ServletRequest`/`ServletResponse`，适合编码设置、全链路 TraceId、防 XSS、跨域等协议级通用处理；2）**Interceptor（拦截器）**属于 Spring MVC 层，依托 Spring 容器可以方便注入 Service/Redis Bean，能拿到目标 `HandlerMethod` 注解，最适合**接口级鉴权、登录态解析、接口限流**；3）**AOP（切面）**属于 Spring Core 层，不限于 Web 请求，可精细到任意 Service 方法的入参、返回值与异常，最适合**事务、操作审计日志、分布式锁、业务埋点**。完整执行顺序像剥洋葱：`Filter(前) → DispatcherServlet → Interceptor.preHandle → 参数解析 → AOP(@Before/@Around 前) → Controller → AOP(后) → Interceptor.postHandle → 异常处理 → Interceptor.afterCompletion → Filter(后)`。

```mermaid
flowchart LR
    REQ["HTTP 请求"] --> F1["Filter 前置"]
    F1 --> DS["DispatcherServlet"]
    DS --> I1["Interceptor.preHandle"]
    I1 --> A1["AOP 前置增强"]
    A1 --> CTL["Controller / Service"]
    CTL --> A2["AOP 后置增强"]
    A2 --> I2["Interceptor.postHandle"]
    I2 --> I3["Interceptor.afterCompletion"]
    I3 --> F2["Filter 后置"]
    F2 --> RESP["HTTP 响应"]
```

- **【面试官追问与深挖】**：
  1. **Filter 里能注入 Spring Bean 吗？为什么？** 在 Spring Boot 环境下是可以的（通过 `@Component` 或 `FilterRegistrationBean` 注册由 Spring 托管，或者用 `DelegatingFilterProxy` 委托，Spring Security 的 `SecurityFilterChain` 就是这么做的）；但如果按传统纯 Servlet 方式在容器外直接初始化则拿不到 Spring Bean。
  2. **拦截器 `preHandle` 返回 `false` 或抛异常时，`postHandle` 和 `afterCompletion` 还会执行吗？** 如果拦截器链 `[A, B]` 中 B 的 `preHandle` 返回 `false`：`postHandle` 全部不执行；但已经返回 `true` 的 **A 的 `afterCompletion` 仍会逆序执行**，B 自己的 `afterCompletion` 不执行。因此 `ThreadLocal` 清理放在 `afterCompletion` 中是安全的。
  3. **鉴权拦截器遇到浏览器 CORS 预检请求（`OPTIONS`）被拦了怎么办？** 如果用 `CorsFilter`（Servlet Filter 层）处理跨域，预检在到达拦截器前就已返回；如果用 `WebMvcConfigurer.addCorsMappings()`，Spring MVC 会在 `HandlerMapping` 阶段将预检请求路由到内置 `PreFlightHandler`，此时自定义拦截器若不注意拦截范围需确认放行策略，或优先使用 `CorsFilter` 提升执行优先级。
- **【如何引到项目上】**：EchoFrame 将 HTTP 接口鉴权放在 MVC 拦截器层 [JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L16-L81)，通过 [WebConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/WebConfig.java#L8-L19) 注册到 `/**`：拦截器直接注入 `SessionAuthentication` 校验 JWT 与 Redis 在线态，白名单放行公开接口，校验通过后把 `userId` 写入请求属性供 `CurrentUser` 读取，避免了把鉴权耦合进每个 Controller 方法；而跨域通过 [CorsConfig.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/config/CorsConfig.java#L8-L22) 统一配置。

---

### Q12. MyBatis 中 `#{}` 和 `${}` 的本质区别是什么？如何防范 SQL 注入？（★★★）

- **【直接背诵版】**：`#{}` 和 `${}` 的核心区别在于**是否走 JDBC 预编译参数绑定**：1）**`#{}` 是预编译占位符**：MyBatis 在解析 SQL 时把 `#{xxx}` 替换成 `?`，交给 JDBC 的 `PreparedStatement` 执行参数绑定，驱动程序会自动对字符串做转义并加上引号；SQL 语法树在编译阶段就已固定，用户输入永远只能作为“数据值”而非“SQL 语法”，从而有效防范 SQL 注入，同时还能复用数据库执行计划缓存；2）**`${}` 是纯字符串直接拼接**：MyBatis 在解析阶段直接把变量原样替换进 SQL 文本，如果直接拼接外部输入（如 `1 OR 1=1`），就会篡改 SQL 结构导致注入攻击。工程上防范 SQL 注入的原则是：**绝大多数业务值一律用 `#{}`；对于表名、列名、`ORDER BY` 排序字段等 JDBC 不支持 `?` 占位的结构位置，严禁直接用用户输入拼 `${}`，必须先做严格的白名单枚举映射再拼接**。
- **【面试官追问与深挖】**：
  1. **`LIKE` 模糊查询怎么安全写，避免用 `${}`？** 不要写 `LIKE '%${keyword}%'`！正确做法是用数据库字符串拼接函数配合 `#{}`：`LIKE CONCAT('%', #{keyword}, '%')`，或者在 Java 业务层先对 `%`/`_` 做转义并拼好 `%keyword%` 后再用 `LIKE #{pattern}` 传入。
  2. **`IN` 查询传集合时怎么避免 `${}`？** 使用 MyBatis 的 `<foreach collection="ids" item="id" open="(" separator="," close=")">#{id}</foreach>`，底层依然展开为 `(?, ?, ?)` 的预编译参数绑定（注意控制单次 `IN` 列表大小，一般不超过 500~1000 个元素）。
  3. **MyBatis-Plus 里也有 SQL 注入风险点吗？** 有！使用 `QueryWrapper`/`UpdateWrapper` 的 `.apply(...)`、`.last(...)` 或 `.orderBy(true, true, userInputColumn)` 时，如果直接把前端传来的列名或条件片段拼进去，等同于 `${}`，同样会被注入；应优先使用 `LambdaQueryWrapper` 和后端字段白名单映射。
- **【如何引到项目上】**：核查 EchoFrame 全部 XML（如 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L33-L145)）和注解 SQL（如 [UserMapper.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/mapper/UserMapper.java#L12-L15)），全部采用 `#{}` 占位符，没有一处 `${}`；而在创作者中心需要按 `COMMENT`/`DANMAKU` 动态切换 `comment`/`bullet` 表与主键列时，[CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L70-L78) 和 [FeedbackReactions.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/FeedbackReactions.java#L16-L18) 都是先用 `switch`/白名单把参数映射成受控字面量再拼 SQL，值参数仍全部走 `?` 绑定。

---

### Q13. JWT 的结构、签名校验原理与优缺点是什么？如何实现主动失效、登出与单端踢人？（★★★）

- **【直接背诵版】**：JWT（JSON Web Token）由 `.` 分隔的三段 Base64URL 字符串组成：**Header**（签名算法如 `HS256`/`RS256` 与类型）、**Payload**（存放 `sub`、`iat`、`exp` 及少量非敏感声明）和 **Signature**（用服务端密钥对 `Base64Url(Header).Base64Url(Payload)` 做 HMAC 或非对称签名，防止内容被篡改；注意 **Payload 只是编码不是加密，绝不能放密码等敏感信息**）。它的优点是**无状态、易水平扩展、天然适合跨域和微服务**；致命缺点是**签发后在过期前默认无法主动吊销**（登出、改密、封号或踢人无法立即失效）且 Token 体积比 SessionId 大。大厂落地实现主动失效主要有三种方案：1）**Redis 在线态白名单**：登录时把 `userId -> token`（或 `jti`）存入 Redis，鉴权时“先验签、再比对 Redis”，登出删 Key、重复登录覆盖旧值即可实现单端踢人；2）**短 Access Token + 长 Refresh Token + 黑名单**：Access Token 设 15~30 分钟并本地无状态验签，登出/封号仅把 `jti` 写入 Redis 黑名单直到其自然过期；3）**用户版本号 `tokenVersion`**：改密或封号时递增版本号，鉴权比对缓存版本。
- **【面试官追问与深挖】**：
  1. **`HS256` 和 `RS256` 怎么选？** `HS256` 是对称签名（签发与验签共用一把密钥，性能高、适合单体或内部可信服务）；`RS256` 是非对称签名（认证中心私钥签发、各业务网关只持公钥验签，私钥不外泄，适合开放平台和大型微服务体系）。
  2. **存了 Redis 在线态，JWT 是不是退化成有状态 Session 了？还有必要用 JWT 吗？** 确实引入了一次 Redis 读开销（本质是“有状态增强的 Token”），但相比传统服务端 Session 仍保留了优势：一是**验签前置挡掉非法/过期伪造请求**，不给 Redis 造成无效穿透压力；二是 Token 自带 `userId` 等基础声明，Redis 里只需存轻量凭证或会话列表即可，且能跨 HTTP 与 WebSocket 统一复用。
  3. **如果业务要支持“多端同时在线（手机+PC）但能单独踢某一台设备”怎么改？** 把单值 String `userId -> token` 改为 Hash 或独立 Key（如 `session:{userId}:{deviceId/jti} -> meta`），签发 JWT 时在 Payload 写入 `jti` 和 `deviceId`；登出单端只删对应 `jti`，改密全端踢人则删除整个 Hash 或递增用户的 `tokenVersion`。
- **【如何引到项目上】**：EchoFrame 采用“JWT 验签 + Redis 在线态”方案：[JwtUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L26-L69) 用 `HS256` 签发并从环境变量读取私钥；登录时 [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L197-L198) 把 `userId -> token` 写入 Redis，登出直接删 Key，新登录覆盖旧值自然实现单端互踢；[SessionAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L9-L23) 被 HTTP 的 `JWTInterceptor` 与 Netty [WebSocketHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/WebSocketHandler.java#L140-L148) 复用（浏览器 WS 无法设 Header，改为在私有发弹幕帧 JSON 内传凭证）。同时复盘源码也发现三处可改进边界：① [JWTConstant.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/JWTConstant.java#L3-L4) 的 `500000L` 在 `JwtUtil` 按小时、`UserServiceImpl` 按天使用，生产应统一缩短并改双 Token；② [UserController.logout()](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/UserController.java#L98-L101) 接收前端 `userId` 未经 `CurrentUser.requireUserId()` 校验，存在越权登出他人风险，应改为从认证上下文取 ID；③ 可参考 [BusinessAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/BusinessAuthentication.java#L27) 将比对升级为 `MessageDigest.isEqual` 常量时间比较。

---

### Q14. Spring 事务提交后回调 `TransactionSynchronizationManager.afterCommit` 的原理是什么？为什么删缓存/发 MQ 不能直接写在事务方法里？（★★★）

- **【直接背诵版】**：如果把删缓存、发 MQ 或通知外部系统直接写在 `@Transactional` 方法体内部，会面临两个严重问题：1）**事务回滚引发脏副作用**：缓存已删、MQ 消息已发出，但后续步骤抛异常导致数据库回滚，外部系统收到了一条数据库里根本不存在的“幽灵事件”；2）**未提交前被并发读打回旧值**：你在事务内提前删了 Redis，还没来得及 `commit`，另一条读请求落库读到提交前的旧值又塞回 Redis，造成持久脏缓存。`TransactionSynchronizationManager.registerSynchronization()` 的原理是将回调对象注册到当前线程 `ThreadLocal` 维护的同步器集合中；当 `AbstractPlatformTransactionManager` 真正执行完底层 `doCommit()` 后，才会触发 `triggerAfterCommit()` 回调，从而保证**只在数据库确认提交成功后才执行删缓存/发消息等非事务副作用**。
- **【面试官追问与深挖】**：
  1. **`afterCommit()` 回调里如果抛出异常，之前已经提交的数据库事务会回滚吗？** **不会！** 此时数据库物理事务已经提交完毕，无法回滚。因此 `afterCommit()` 内部必须做好异常捕获和日志告警（必要时配合 Canal Binlog、版本号校验或异步补偿），切忌假设回调必定成功。
  2. **在 `afterCommit()` 里如果还想操作数据库（如写一张审计表），为什么常常发现写不进去？** 因为触发 `afterCommit()` 时，原事务的同步资源还没完全解绑但事务状态已提交，如果再调一个默认 `REQUIRED` 的 `@Transactional` 方法，可能会错误复用已提交的旧事务导致不提交！此时必须给新方法显式配 `Propagation.REQUIRES_NEW` 开启全新事务。
  3. **如果在非事务方法里调用 `registerSynchronization()` 会发生什么？** 直接抛 `IllegalStateException("Transaction synchronization is not active")`！安全封装时应先判断 `TransactionSynchronizationManager.isActualTransactionActive()`，在事务内走 `afterCommit`，不在事务内则直接执行。
- **【如何引到项目上】**：EchoFrame 在创作者修改、上下架、删除稿件或删除评论/弹幕时，并不是在 `VideoServiceImpl` 里直接删缓存，而是在 [CreatorWorkspace.invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127) 中通过 `TransactionSynchronizationManager.registerSynchronization` 注册 `afterCommit()` 删除 Redis `videoDetails:<videoId>` 并 `try-catch` 降级打日志；即便删缓存偶发失败，读路径 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L213-L217) 还会比对数据库 `video.update_time` 与缓存 `sourceVersion` 时间戳，避免读取到旧缓存（注：源码中实际触发 `afterCommit` 删缓存的是 `CreatorWorkspace`，`VideoServiceImpl` 负责读侧版本校验）。

---

### Q15. Spring Bean 有哪些作用域？单例 Bean 一定线程安全吗？为什么单例 Controller 里可以直接注入 `HttpServletRequest`？（★★）

- **【直接背诵版】**：Spring 定义了 6 种作用域：基础的 `singleton`（默认，每个容器唯一实例）和 `prototype`（每次获取新建实例，容器不负责其销毁），以及 Web 环境专用的 `request`（每次 HTTP 请求一个）、`session`（每个会话一个）、`application`（全局 `ServletContext` 级别）和 `websocket`。**单例 Bean 并不天然线程安全**：无状态的 Controller/Service（只包含不可变配置和其他无状态 Bean 引用）是线程安全的；但一旦在单例 Bean 中定义了**可变的共享成员变量**（如普通 `int` 计数器、`HashMap`、`SimpleDateFormat`），多线程并发访问就会产生竞态条件，必须改成局部变量、`ThreadLocal`、原子类或加锁保护。至于单例 Controller/Component 能安全注入 `HttpServletRequest`，是因为 Spring 注入的并非某次请求的真实对象，而是一个 **JDK 动态代理**（底层 `WebApplicationContextUtils.RequestObjectFactory`）：每次调用其方法时，代理会从 `RequestContextHolder` 的 `ThreadLocal` 中取出当前线程绑定的真实请求对象再委托执行。
- **【面试官追问与深挖】**：
  1. **把一个 `prototype` 原型 Bean 直接 `@Autowired` 注入到 `singleton` 单例 Bean 里，每次调用都是新实例吗？** **不是！** 依赖注入只在单例 Bean 创建时发生一次，原型 Bean 会被一直复用从而“退化”成单例。正确解法是注入 `ObjectProvider<MyPrototype>` 调用 `getObject()`、注入 `ApplicationContext` 按需 `getBean()`、或使用 `@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)` / `@Lookup`。
  2. **如果在 Controller 里新开一个异步子线程，子线程里能读到 `HttpServletRequest` 或 `RequestContextHolder` 吗？** 默认不能！`RequestContextHolder` 底层是普通 `ThreadLocal`，不跨线程传递，而且主请求返回后 Tomcat 会回收复用 `Request` 对象导致子线程读到错乱或空数据。应在主线程提前提取出 `userId` 等纯数据值对象（POJO/Record）再传给子线程。
- **【如何引到项目上】**：EchoFrame 的 [CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L9-L20) 就是一个典型单例 `@Component`，通过构造器直接注入 `HttpServletRequest` 并读取拦截器写入的 `userId` 属性，正是依托 Spring 的请求代理 + `ThreadLocal` 实现线程隔离；而对于确实带有可变状态的单例 Bean，[BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L22) 对懒加载的 `timestampType` 使用 `volatile` + 双重检查锁（[`#L115-L126`](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L115-L126)），[BulletWriteScheduler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/consumer/BulletWriteScheduler.java#L60-L82) 则用 `synchronized` 保护共享的 `LinkedHashMap` 视频队列。

---

### Q16. `@Autowired`、`@Resource` 和构造器注入有什么区别？为什么 Spring 官方强烈推荐构造器注入？（★★）

- **【直接背诵版】**：`@Autowired` 是 Spring 原生注解，默认按**类型（byType）**装配，同类型有多个候选时再按变量名或 `@Qualifier` 兜底，支持 `required = false`；`@Resource` 属于 Jakarta EE 标准（Spring Boot 3 已由 `javax.annotation` 迁移到 `jakarta.annotation.Resource`），默认按**名称（byName）**装配，找不到同名 Bean 再回退按类型匹配。在注入位置上，Spring 官方从 4.x 起强烈推荐**构造器注入**替代字段注入：1）**不可变性**：依赖字段可声明为 `final`，杜绝运行期被意外篡改；2）**避免空指针与半初始化对象**：必须传齐所有必需依赖才能构造完成；3）**更易单元测试**：不启动 Spring 容器就能直接 `new Service(mockDao)`；4）**尽早暴露循环依赖与职责过重**：如果构造器参数膨胀到七八个，本身就是类违反单一职责、需要拆分的强烈信号。
- **【面试官追问与深挖】**：
  1. **一个类只有一个构造器时还需要写 `@Autowired` 吗？如果有两个重载构造器呢？** 只有一个构造器时，Spring 4.3+ 会自动用它注入，无需写 `@Autowired`；但如果像测试友好设计那样写了多个重载构造器，**必须**在希望 Spring 使用的那个构造器上显式标注 `@Autowired`，否则容器不知道选哪个而报错（或回退到无参构造器导致字段全为 `null`）。
  2. **字段注入为什么在旧代码里很常见，它的隐蔽弊端是什么？** 写起来省事，但它把依赖关系隐藏在类内部，强绑定反射注入机制，容易让人不知不觉把一个 Service 塞进十几个依赖（高耦合），还掩盖了循环依赖问题。
- **【如何引到项目上】**：EchoFrame 代码库能清晰看到两种风格对比：早期 CRUD 实现如 [VideoServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L43-L90) 用了十多个 `@Resource` 字段注入；而后期重构的高并发核心模块如 [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L23-L27)（双构造器，显式 `@Autowired` 指定生产构造器、单参构造器方便单测）、[UploadSessions.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L18-L20) 与 [CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L18-L20) 已统一改用 `final` 字段 + 构造器注入。

---

### Q17. 密码存储为什么不能用 MD5/SHA-256？PBKDF2、bcrypt、Argon2 怎么选？什么是时序攻击，怎么防？（★★）

- **【直接背诵版】**：MD5 和 SHA-256 是面向完整性校验的**快速哈希**，现代 GPU 每秒可算百亿次，拖库后极易被彩虹表或暴力破解。密码存储必须满足三点：**每用户独立随机盐 + 自适应慢哈希 + 常量时间比对**。主流算法选型：1）**PBKDF2-HMAC-SHA256**：JDK 原生支持无第三方依赖，靠高迭代次数（OWASP 推荐 60 万次）抬高 CPU 成本；2）**bcrypt**：自带随机盐与 cost 因子，抗 GPU 并行更强（注意有 72 字节截断限制）；3）**Argon2id**：兼顾时间与**内存硬成本**，抗 GPU/ASIC 最强，新项目首选。**时序攻击**指普通 `equals` 遇到首字节不同就短路返回，攻击者可统计微秒级耗时差异逐字节猜出摘要或 Token；防范必须使用**常量时间比较**（Java 的 `MessageDigest.isEqual()`），始终遍历完所有字节再返回。
- **【面试官追问与深挖】**：
  1. **系统历史上已经用 MD5 存了老用户密码，如何平滑升级而不强制所有用户重置密码？** 采用**版本化密文格式 + 登录态懒升级**：新注册直接存 `算法$参数$盐$哈希`；老用户登录时识别出旧格式先按旧规则校验，校验通过后立刻用新算法重新哈希，并用**带旧密文条件的 CAS `UPDATE`** 写回数据库（防止并发改密把新密码覆盖掉）。
  2. **为什么要给每个用户单独生成随机盐，且盐可以直接明文存数据库吗？** 独立随机盐让相同密码生成不同哈希值，使预计算彩虹表失效并迫使攻击者逐个用户暴力破解；盐的目的是保证唯一性而非保密性，因此可直接和迭代次数一起拼在密文字段里明文存储。
  3. **密码对象在 Java 内存里用 `char[]` 比 `String` 好在哪？** `String` 不可变且可能驻留在常量池/堆中直到 GC 才回收，内存转储（Heap Dump）可能泄露明文；`char[]` 或 `PBEKeySpec` 用完后可以显式在 `finally` 里清零（`spec.clearPassword()`），缩小明文驻留窗口。
- **【如何引到项目上】**：EchoFrame 的 [PasswordHashes.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java#L15-L62) 采用版本前缀 `pbkdf2-sha256$600000$` + 16 字节 `SecureRandom` 随机盐 + `PBKDF2WithHmacSHA256`（600,000 次迭代），在 `finally` 中调用 `spec.clearPassword()` 擦除口令，并用 `MessageDigest.isEqual()` 防时序攻击；兼容旧加盐 MD5 时，[UserServiceImpl.loginPassword()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L179-L188) 触发 [UserMapper.upgradePassword()](../../EchoFrame/src/main/java/com/orangecode/tianmu/mapper/UserMapper.java#L12-L15) 的 CAS 条件更新（`WHERE user_id=#{id} AND CAST(password AS BINARY)=CAST(#{expected} AS BINARY)`）实现并发安全的无感升级。

---

### Q18. MyBatis 的一级缓存和二级缓存原理是什么？为什么生产环境几乎都关闭二级缓存？（★★）

- **【直接背诵版】**：MyBatis 提供两级基于内存 `PerpetualCache`（底层 `HashMap`）的查询缓存：1）**一级缓存（`SqlSession` 级别，默认开启）**：生命周期与单个 `SqlSession` 绑定，同一会话内执行完全相同的 SQL 与参数直接命中缓存；一旦执行 `insert`/`update`/`delete` 或关闭会话就会清空整份缓存。注意在 Spring 整合 MyBatis 下，**未开启 `@Transactional` 时每次查询都会新建并关闭 `SqlSession`，因此一级缓存实际不生效**；只有在同一个 `@Transactional` 事务内复用同一 `SqlSession` 时才会生效。2）**二级缓存（`Mapper/Namespace` 级别，默认关闭）**：跨 `SqlSession` 共享，需要在 Mapper XML 中配 `<cache/>` 且仅在会话 `commit/close` 后才写入。**生产环境几乎都关闭二级缓存**，原因有二：一是按单个 Namespace 隔离，一旦涉及多表 `JOIN` 查询，B 表更新只会清 B 的缓存，A Mapper 里的联表缓存依然返回旧数据，**极易产生跨表脏读**；二是默认存在单机 JVM 堆内存中，微服务多实例部署下各节点数据严重不一致，生产一律改用 Redis 等分布式缓存。
- **【面试官追问与深挖】**：
  1. **一级缓存也会导致脏读吗？什么场景会出现？** 会！如果在一个较长的 `@Transactional` 方法里先用 MyBatis 查了一次记录（进入一级缓存），随后通过 **`JdbcTemplate`、原生 SQL 或另一个远程服务/线程**修改了这行数据，同一事务里再用 MyBatis 查同一 SQL 就会直接命中一级缓存读到旧值！解决方式是在敏感语句加 `flushCache="true"` 或把全局 `local-cache-scope` 设为 `STATEMENT`。
  2. **一级缓存和二级缓存同时开启时，查询顺序是怎样的？** `CachingExecutor` 会**先查二级缓存**，未命中再去查一级缓存，仍未命中才访问数据库。
- **【如何引到项目上】**：EchoFrame 所有 Mapper XML 均未开启 MyBatis 二级缓存，热点视频和弹幕读缓存统一收敛到 Redis，并靠版本校验防脏读——如 [VideoServiceImpl.videoDetail()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L213-L217) 校验 `sourceVersion`、[BulletServiceImpl.getBulletList()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/BulletServiceImpl.java#L38-L63) 校验 `bullet_revision`；另外因为项目里部分链路在同一个 `@Transactional` 中混用了 MyBatis-Plus 与 `JdbcTemplate`（如 `CommentServiceImpl` 调 `CreatorWorkspace`），排查事务内可见性时必须留意一级缓存范围。

---

### Q19. MyBatis 的核心执行流程与底层原理是什么？Mapper 接口没有实现类为什么能被 Spring 注入并执行 SQL？（★★）

- **【直接背诵版】**：Mapper 接口没有实现类也能被 Spring 注入，核心靠 **`@MapperScan` + `MapperFactoryBean` + JDK 动态代理**。1）**注册与代理生成**：Spring 启动时，`@MapperScan` 导入 `MapperScannerRegistrar`，扫描包下的 Mapper 接口，把它们的 `BeanDefinition` 的 `beanClass` 替换成 `MapperFactoryBean`；当业务层注入某个 Mapper 时，`MapperFactoryBean.getObject()` 调用 `SqlSession.getMapper()`，通过 `MapperProxyFactory` 生成实现该接口的 JDK 动态代理对象 `MapperProxy`。2）**SQL 执行四大核心组件**：调用代理方法时，`MapperProxy.invoke()` 按 `接口全类名.方法名` 找到对应的 `MappedStatement`，交给 `SqlSession` → `Executor`（负责查缓存、调度执行）→ `StatementHandler`（创建 JDBC `PreparedStatement`）→ `ParameterHandler`（把 Java 参数绑定到 `?` 占位符）→ 执行 SQL → `ResultSetHandler`（按 `resultMap` 或驼峰映射把 `ResultSet` 反射封装成实体/VO 返回）。
- **【面试官追问与深挖】**：
  1. **MyBatis 的插件（Interceptor，如分页插件、SQL 耗时监控）是怎么实现的？能拦截哪些对象？** 底层也是动态代理（`Plugin.wrap()` 对目标对象层层包装形成责任链），且**只能拦截四大核心对象**：`Executor`、`StatementHandler`、`ParameterHandler` 和 `ResultSetHandler`；比如 MyBatis-Plus 的分页插件就是拦截 `Executor.query` 改写分页 SQL 和统计总数。
  2. **MyBatis 的 `Executor` 有哪三种执行器类型？** `SimpleExecutor`（默认，每次执行创建新 `Statement`）、`ReuseExecutor`（复用同 SQL 的 `Statement`）和 `BatchExecutor`（批量攒齐多个更新一次提交 JDBC `executeBatch`，配合 MySQL 连接参数 `rewriteBatchedStatements=true` 可大幅提升批写吞吐）。
- **【如何引到项目上】**：EchoFrame 在主启动类 [TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L9) 通过 `@MapperScan("com.orangecode.tianmu.mapper")` 将全部 Mapper 托管给 Spring；而在批量写弹幕场景，[application.yml](../../EchoFrame/src/main/resources/application.yml#L7) 特意在 JDBC URL 上开启了 `rewriteBatchedStatements=true`，配合 [BulletIngestionService.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/BulletIngestionService.java#L100) 的 `JdbcTemplate.batchUpdate` 将多条 `INSERT` 合并为单次网络往返。

---

### Q20. MyBatis-Plus 相比原生 MyBatis 做了哪些增强？有哪些高频特性和常见坑？（★★）

- **【直接背诵版】**：MyBatis-Plus（MP）秉承“只做增强不做改变”原则，在启动注入 `MappedStatement` 阶段为继承 `BaseMapper<T>` 的接口自动生成单表 CRUD SQL，并在 Service 层封装 `IService`/`ServiceImpl`。高频特性有 5 个：1）**`LambdaQueryWrapper` / `LambdaUpdateWrapper`**：基于方法引用（如 `Video::getVideoId`）拼条件，编译期防列名拼错；2）**逻辑删除**：配全局 `logic-delete-field` 或 `@TableLogic`，内置查询自动追 `is_delete = 0`，删除自动改 `UPDATE`；3）**分页插件 `PaginationInnerInterceptor`**；4）**字段自动填充 `MetaObjectHandler`**（统一填 `createTime`/`updateTime`）；5）**乐观锁插件 `@Version`**。常见 4 大坑：**① 逻辑删除只对 MP 内置方法生效，手写 XML SQL 和 `JdbcTemplate` 必须自己补 `is_delete = 0`**；② `updateById` 默认忽略 `null` 字段，无法把某列改回 `null`（需用 `LambdaUpdateWrapper.set(Entity::getX, null)`）；③ `getOne(wrapper)` 查出多条会抛 `TooManyResultsException`（可加 `last("LIMIT 1")` 或 `getOne(wrapper, false)`）；④ 并发扣减不要“先查后 `updateById`”，要用 `lambdaUpdate().setSql(...).gt(...)` 下推到 SQL 原子更新。
- **【面试官追问与深挖】**：
  1. **逻辑删除和数据库唯一索引冲突怎么解决？** 如果 `email` 或 `(user_id, video_id)` 建了唯一索引，逻辑删除把 `is_delete` 改成 `1` 后再次插入同值会报唯一键冲突！常见解法有三种：把逻辑删除字段改成 `deleted_at`（未删存 `0`，已删存删除时间戳或主键 ID）并纳入联合唯一索引；或者互动取消这类轻量表直接物理删除；或者独立归档表。
  2. **MP 的 `saveBatch()` 真的走真批量 SQL 吗？** 默认底层走 `SqlSession` 批处理提交，但如果 MySQL JDBC URL 没开 `rewriteBatchedStatements=true`，MySQL 驱动仍是一条条发网络包，性能提升非常有限；开参数后驱动才会把多条 `INSERT` 重写成一条多值 `VALUES (...),(...)`。
- **【如何引到项目上】**：EchoFrame 在 [application.yml](../../EchoFrame/src/main/resources/application.yml#L29-L36) 全局开启了驼峰映射与逻辑删除（`logic-delete-field: isDelete`），所以 [VideoMapper.xml](../../EchoFrame/src/main/resources/mapper/VideoMapper.xml#L40) 等手写联表 SQL 全部显式补上了 `v.is_delete = 0`；扣减用户硬币时，[CoinServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/CoinServiceImpl.java#L89-L91) 和 [VideoServiceImpl.tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L417-L419) 没有查出来内存减 1 再写回，而是用 `lambdaUpdate().setSql("coin_count = coin_count - 1").eq(...).gt(UserStats::getCoinCount, 0).update()` 靠数据库行锁与条件校验避免超扣。

---

### Q21. Spring `@Scheduled` 定时任务的底层原理是什么？生产使用有哪些常见坑？（★★）

- **【直接背诵版】**：`@EnableScheduling` 会注册 `ScheduledAnnotationBeanPostProcessor`，在 Bean 初始化后扫描带有 `@Scheduled` 注解的方法，将触发规则封装注册到 `ScheduledTaskRegistrar`，底层默认委托给 JDK 的 `ScheduledThreadPoolExecutor`（包装为 `ThreadPoolTaskScheduler`）执行。三种触发模式区别：`fixedRate` 按上一次**开始时间**算间隔（任务超时会紧接着补跑）；`fixedDelay` 按上一次**结束时间**算间隔（不会重叠）；`cron` 按日历表达式触发。生产有 4 大经典坑：1）**默认单线程串行执行**：Spring Boot 默认调度线程池 `pool.size = 1`，只要有一个定时任务卡在慢 I/O 上，**全局所有其他 `@Scheduled` 都会被饿死延期**；2）**异常未捕获风险**：虽然 Spring `ErrorHandler` 默认会记录日志不终止周期，但若业务自身无兜底或手写 `ScheduledExecutorService` 抛未捕获异常就会静默停止后续调度；3）**集群多节点重复跑**：微服务部署 3 台机器就会同时跑 3 遍，必须加分布式锁（如 Redisson/ShedLock）或迁到 XXL-JOB；4）**缺乏停机等待与分片能力**。
- **【面试官追问与深挖】**：
  1. **如何在 Spring Boot 中修复默认单线程问题？** 简单做法是在 `application.yml` 配置 `spring.task.scheduling.pool.size: 4`（按业务隔离）；更彻底的做法是实现 `SchedulingConfigurer` 注册自定义命名的 `ThreadPoolTaskScheduler`（设置 `waitForTasksToCompleteOnShutdown = true` 优雅停机），或为重 I/O 后台任务独立建线程池隔离。
  2. **手写 `ScheduledExecutorService` 为什么一定要在任务体最外层包 `try-catch(Throwable)`？** JDK `ScheduledThreadPoolExecutor` 规定：如果周期性任务（`scheduleAtFixedRate` / `scheduleWithFixedDelay`）抛出未捕获异常，**该任务会被自动取消且永不再触发**，往往在线上表现为“任务悄无声息停了”。
- **【如何引到项目上】**：EchoFrame 在 [TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L8) 启用 `@EnableScheduling`，共有 3 处 `@Scheduled`：[NettyService.sampleQueue()](../../EchoFrame/src/main/java/com/orangecode/tianmu/websocket/NettyService.java#L54-L62)（1 秒采样）、[DanmakuMetrics.report()](../../EchoFrame/src/main/java/com/orangecode/tianmu/common/DanmakuMetrics.java#L87-L97)（30 秒输出）和 [UploadSessions.clean()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L89-L98)（60 秒清理过期 MinIO 分片）。**复盘源码发现**：[application.yml](../../EchoFrame/src/main/resources/application.yml#L1-L89) 未配置 `spring.task.scheduling.pool.size`，三者共用默认单线程，一旦 MinIO 清理慢就会卡住每秒指标采样（**改进建议**：调大调度池或将 `clean()` 独立线程池；而项目里新增的 [CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L21-L36) 已经主动避坑，独立建了 2 线程 `ScheduledExecutorService` 并对每个循环包了 `try-catch`）。

---

### Q22. Spring / Spring Boot 的统一异常处理（`@RestControllerAdvice` + `@ExceptionHandler`）原理是什么？哪些异常它捕获不到？（★★）

- **【直接背诵版】**：`@RestControllerAdvice` 是 `@ControllerAdvice` 和 `@ResponseBody` 的组合注解。Spring MVC 启动时，核心异常解析器 `ExceptionHandlerExceptionResolver` 会扫描所有 `@ControllerAdvice` Bean 里的 `@ExceptionHandler` 方法并缓存到异常映射表。当 Controller（或 Interceptor `preHandle` 之后）抛出异常，进入 `DispatcherServlet.processHandlerException()` 时，系统按**“当前 Controller 局部 `@ExceptionHandler` 优先 → 全局精确异常类型优先 → 父类异常兜底”**的顺序匹配处理器，把异常转成统一 JSON 错误结构返回前端，避免堆栈泄露。但它**并非万能，有 4 类异常捕获不到**：1）**Servlet Filter 层抛出的异常**（还没进入 `DispatcherServlet`，会被 Tomcat 转发给 `/error` 的 `BasicErrorController`）；2）**404 Not Found**（Spring Boot 默认不抛 `NoHandlerFoundException`，同样直接进 `/error`）；3）**`@Async`/独立线程池/Netty 线程中的异常**（脱离了 HTTP 请求线程）；4）**拦截器中已手动写完响应流并返回 `false` 的情况**。
- **【面试官追问与深挖】**：
  1. **如何防止全局兜底 `Exception`/`RuntimeException` 把数据库 SQL、类名等敏感信息直接返回给前端？** 服务端用 `log.error` 打印完整堆栈与请求 TraceId 便于排查，给前端统一只返回脱敏后的通用错误码和文案（如“系统繁忙，请稍后再试”），绝不直接 `return e.getMessage()`。
  2. **参数校验（`@Valid` / `@Validated`）失败分别抛什么异常？** `@RequestBody` 对象校验失败抛 `MethodArgumentNotValidException`；`@RequestParam`/`@PathVariable` 单个参数校验失败（类上加 `@Validated`）抛 `ConstraintViolationException`；缺少必填参数抛 `MissingServletRequestParameterException`，全局处理器应分别映射成 400 参数错误而非 500。
- **【如何引到项目上】**：EchoFrame 的 [GlobalExceptionHandler.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/exception/GlobalExceptionHandler.java#L21-L54) 用 `@RestControllerAdvice` 统一处理 `BusinessException`、`MethodArgumentNotValidException`、`MissingServletRequestParameterException` 和 `RuntimeException` 脱敏兜底；而媒体流接口 [MediaController.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/controller/MediaController.java#L42-L49) 和内部桥接接口则利用“局部 `@ExceptionHandler` 优先级高于全局”的特性，针对 `ResponseStatusException`/`BridgeException` 精确返回 HTTP 401/404/416 状态码。

---

### Q23. Spring 中的 `BeanFactory`、`FactoryBean` 和 `ApplicationContext` 有什么区别？（★★）

- **【直接背诵版】**：这三个名字很像，但定位完全不同：1）**`BeanFactory`** 是 Spring 最底层的 IOC 容器顶层接口，定义了 `getBean()`、`containsBean()` 等最基础的 Bean 管理能力，默认采用**延迟加载**（调用 `getBean()` 时才实例化）；2）**`ApplicationContext`** 是 `BeanFactory` 的子接口，也是实际开发使用的“全功能容器”，在 `BeanFactory` 基础上扩展了国际化（`MessageSource`）、事件发布（`ApplicationEventPublisher`）、资源加载（`ResourceLoader`）、环境变量管理以及自动注册 `BeanPostProcessor` 等能力，且启动 `refresh()` 时就会**预实例化所有非懒加载单例 Bean**；3）**`FactoryBean<T>`** 则不是容器，而是一个**特殊的工厂 Bean 接口**，专门用来封装创建过程非常复杂的对象（典型代表是 MyBatis 的 `MapperFactoryBean`、Redis 的连接工厂）。把 `FactoryBean` 注册进容器后，按名称 `getBean("myBean")` 拿到的是它 `getObject()` 生产出来的**产品对象**；只有加前缀 `getBean("&myBean")` 才拿到工厂对象本身。
- **【面试官追问与深挖】**：
  1. **`FactoryBean` 生产出来的对象，还会走完整 Spring Bean 生命周期吗？** 工厂本身（`&myBean`）会走完整生命周期；但 `getObject()` 返回的产品对象**不会走实例化和属性填充**，仅在首次获取后触发 `BeanPostProcessor.postProcessAfterInitialization()`（因此产品对象仍可能被 AOP 代理），且默认 `isSingleton() = true` 时结果会缓存在 `factoryBeanObjectCache` 中。
  2. **Spring 容器启动最核心的方法 `AbstractApplicationContext.refresh()` 大致做哪些事？** 重点记住 5 个关键节点：`prepareRefresh`（初始化环境）→ `obtainFreshBeanFactory`（加载 `BeanDefinition`）→ `invokeBeanFactoryPostProcessors`（解析 `@Configuration`/自动配置类）→ `registerBeanPostProcessors`（注册 AOP 等后置处理器）→ `finishBeanFactoryInitialization`（实例化所有非懒加载单例）→ `finishRefresh`（发布 `ContextRefreshedEvent`）。
- **【如何引到项目上】**：EchoFrame 启动时，[TianmuApplication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/TianmuApplication.java#L9) 的 `@MapperScan` 底层正是把每个 Mapper 接口包装成 `MapperFactoryBean`；而 [CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L32-L36) 则直接利用 `ApplicationContext` 的事件体系监听 `ApplicationReadyEvent` 启动后台任务。

---

### Q24. `@Configuration(proxyBeanMethods = true vs false)`（Full 模式 vs Lite 模式）有什么区别？底层怎么实现？（★）

- **【直接背诵版】**：这是 Spring 5.2 / Spring Boot 2.2 引入的重要启动性能优化开关，用来控制 `@Configuration` 配置类是否生成 CGLIB 增强代理：1）**`proxyBeanMethods = true`（默认，Full 模式）**：Spring 会用 CGLIB 为配置类生成子类代理；当配置类里一个 `@Bean` 方法直接调用本类另一个 `@Bean` 方法时，代理会拦截该调用并转去容器里查找，**确保返回的是容器管理的同一个单例 Bean**，而不会重复 `new`；2）**`proxyBeanMethods = false`（Lite 模式）**：**不生成 CGLIB 代理**，启动更快、减少代理类和 Metaspace 占用，但方法之间如果互相直接调用就只是普通 Java 方法调用，每次都会 `new` 出新对象，因此组件间依赖必须通过**`@Bean` 方法入参注入**而不是直接调方法。Spring Boot 3 内部绝大多数官方自动配置类都已改为 `proxyBeanMethods = false`。
- **【面试官追问与深挖】**：
  1. **如果在普通 `@Component` 类里写 `@Bean` 方法，属于哪种模式？** 默认就是 **Lite 模式**（无 CGLIB 拦截），所以把 `@Bean` 写在 `@Component` 里互相直接调用方法时，拿到的不是容器单例！这是很隐蔽的多实例 Bug 来源。
  2. **项目里应该怎么选？** 如果配置类里的 `@Bean` 方法彼此没有直接互相调用（依赖都走方法参数注入），明确标 `@Configuration(proxyBeanMethods = false)` 性能最好、意图最清晰；若确有方法内互调需求则保留默认 `true`。
- **【如何引到项目上】**：EchoFrame 的 [AgentBridgeConfiguration.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/agentbridge/AgentBridgeConfiguration.java#L11-L30) 就显式声明了 `@Configuration(proxyBeanMethods = false)`：6 个 `@Bean` 工厂方法全部通过方法入参接收 `BusinessReadDatabase`、`BridgeProperties` 和 `ObjectProvider<MinioClient>`，没有任何方法间直接互调，省去了额外的 CGLIB 代理生成成本。

---

### Q25. Spring 事件监听机制（`ApplicationEvent` / `@EventListener` / `@TransactionalEventListener`）原理是什么？有什么适用场景？（★）

- **【直接背诵版】**：Spring 事件机制基于**观察者模式**实现进程内解耦，包含三个角色：事件（`ApplicationEvent` 或任意 POJO）、发布者（`ApplicationEventPublisher.publishEvent()`）和监听器（`@EventListener` 或实现 `ApplicationListener`）。底层由 `SimpleApplicationEventMulticaster` 维护监听器集合，**默认采用同步阻塞调用**（在发布者当前线程依次执行所有监听方法，若监听器抛异常会直接中断主流程并触发主事务回滚）；如需异步解耦，必须在监听器上叠加 `@Async` 并配置自定义异步线程池。特别高频的是 **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`**，它的底层原理就是把监听逻辑包装进 `TransactionSynchronizationManager.registerSynchronization()`，确保只有发布事件所在事务真正提交后才触发。
- **【面试官追问与深挖】**：
  1. **Spring Event 和 RocketMQ/Kafka 怎么选？能互相替代吗？** 不能替代。Spring Event 是**JVM 进程内内存调用**，延迟极低、零运维成本，但**不持久化、应用宕机即丢消息、无法跨服务消费**，只适合进程内模块解耦（如本地缓存失效、指标打点、非关键异步通知）；只要涉及跨服务通信、削峰填谷或强可靠送达（如弹幕落库、订单支付通知），必须用 MQ。
  2. **`@TransactionalEventListener` 如果在无事务上下文中发布事件会执行吗？** **默认不执行！** 因为 `fallbackExecution` 默认为 `false`，没有活跃事务时会直接丢弃事件；如果希望无事务时也兜底执行，需显式配置 `fallbackExecution = true`。
- **【如何引到项目上】**：EchoFrame 在两个地方体现了同源思想：启动阶段 [CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L32-L36) 用 `@EventListener(ApplicationReadyEvent.class)` 响应容器就绪事件；事务提交后删缓存 [CreatorWorkspace.invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127) 直接使用 `TransactionSynchronizationManager.registerSynchronization` 的 `afterCommit()`，而 `@TransactionalEventListener(AFTER_COMMIT)` 正是对这一机制的声明式封装。

---

### Q26. Spring 框架中大量使用了哪些经典设计模式？（★）

- **【直接背诵版】**：回答这道总结题最忌干背模式名，要按**“模式 + Spring 核心类 + 解决什么问题”**挑最硬核的 6 个讲透：1）**工厂模式**：`BeanFactory` 与 `FactoryBean`，屏蔽复杂对象的创建与依赖装配；2）**单例模式**：`DefaultSingletonBeanRegistry` 通过 `ConcurrentHashMap`（`singletonObjects`）实现注册表式单例，降低对象创建与 GC 压力；3）**代理模式**：AOP 与 `@Transactional` 借助 JDK 动态代理/CGLIB 无侵入织入横切逻辑；4）**模板方法模式**：`JdbcTemplate`、`TransactionTemplate` 以及 `AbstractApplicationContext.refresh()`，把连接获取、异常转换、资源释放等骨架固化在父类/模板里，业务只填核心回调；5）**责任链模式**：Spring MVC 的 `HandlerInterceptor` 链、AOP 的 `MethodInterceptor` 调用链，让多个横切逻辑有序串行执行；6）**适配器与观察者模式**：`HandlerAdapter` 屏蔽多样化 Controller 形态，`ApplicationEvent` + `ApplicationEventMulticaster` 实现模块间事件解耦。
- **【面试官追问与深挖】**：
  1. **Spring 的单例模式和 GoF 传统单例（私有构造器 + 静态实例）有什么区别？** GoF 单例是 **JVM ClassLoader 级别**唯一；Spring 单例是**每个 `ApplicationContext` 容器（按 beanName）级别**唯一，通过容器缓存 Map 统一托管，同一个类在容器里仍可通过不同配置注册出多个命名实例，灵活性更高。
  2. **能不能举一个你在业务代码里自己用上上述设计模式的例子？** 不要只说框架，要落到自己的工程设计：例如模板方法抽离重复事务骨架、策略模式替代 `if-else`、责任链拆解多级校验。
- **【如何引到项目上】**：EchoFrame 直接复用并落地了其中多种模式：如 [UploadSessions.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/UploadSessions.java#L16-L84) 借助 `TransactionTemplate` + `JdbcTemplate` 模板方法管理细粒度事务与 SQL；[JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L16-L81) 接入 MVC 责任链做鉴权；[CommentWatchWorker.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CommentWatchWorker.java#L32) 利用观察者模式响应启动事件。

---

### Q27. 单点登录（SSO）、OAuth 2.0（授权码模式）与双 Token（Access Token + Refresh Token）无感刷新怎么设计？（★）

- **【直接背诵版】**：这三个概念面试常一起考，核心先分清边界：**SSO 解决“一次登录、多系统通行”**（同顶级域名可共享加密 Cookie + Redis Session；跨域多系统靠独立认证中心 CAS 签发一次性 `Ticket` 换取各子系统局部会话）；**OAuth 2.0 是第三方授权协议**（核心是授权码模式：前端跳转认证页 → 用户同意后回调带回一次性短效 `code` → **业务后端用 `code + client_secret` 服务端直连换取 `access_token`**，避免 Token 暴露在浏览器地址栏；移动端/SPA 可加 PKCE 防止授权码被劫持；如果需要获取标准用户身份，则叠加 OIDC 签发 `id_token`）。**双 Token 无感刷新**是为了兼顾安全性与体验：登录签发短期 **Access Token**（15~30 分钟，用于高频接口鉴权，泄露风险窗口短）和长期 **Refresh Token**（7~30 天，存 HttpOnly Cookie 或安全存储，服务端落 Redis 可随时吊销）；当接口返回 401 时，前端拦截器挂起并发请求、单次调用刷新接口换发新双 Token 并重放原请求，同时实施 **Refresh Token Rotation（每次刷新轮换并作废旧 Refresh Token）**，一旦旧票据被重用即可告警并踢出全会话。
- **【面试官追问与深挖】**：
  1. **前端同时发出 5 个接口都收到 401，怎么避免同时发起 5 次刷新导致 Refresh Rotation 误判重放？** 前端在 Axios/Fetch 拦截器维护一个 `isRefreshing` 锁标记和一个待重放请求队列：第一个 401 发起刷新，其余 4 个 401 进队列等待 Promise，刷新拿到新 Access Token 后统一替换 Header 重放队列请求。
  2. **Refresh Token 放在 `localStorage` 和 `HttpOnly Cookie` 哪个更安全？** `HttpOnly + Secure + SameSite=Lax/Strict` Cookie 更防 XSS 窃取（JS 读不到 Cookie），但要防范 CSRF（配合 `SameSite` 或 CSRF Token）；`localStorage` 免疫 CSRF，但一旦页面出现 XSS 漏洞就会被脚本直接偷走，高安全系统通常选 `HttpOnly Cookie` 存 Refresh Token、内存存 Access Token。
- **【如何引到项目上】**：EchoFrame 当前（[JwtUtil.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L19-L35) 与 [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L197-L198)）是单 Token + Redis 在线态设计，且 `JWTConstant.JWT_TIME_OUT` 处于开发期长效配置。在面试被问到“如果要上线生产怎么演进”时，可以顺势提出**改进建议**：拆分为 30 分钟 Access Token + 7 天 Redis 托管可吊销 Refresh Token（支持 Rotation），并将单键 `userId -> token` 演进为按设备隔离的会话 Hash，兼顾安全过期窗口与多端精准踢人。

---

## 四、一页纸考前速记表

| 题号 | 问题 | 一句话记忆锚点 |
| :--- | :--- | :--- |
| **Q1** | IOC 与 DI 原理 | `BeanDefinition` 注册进 `beanDefinitionMap` → 反射实例化 → `BeanPostProcessor` 解析依赖装配解耦 |
| **Q2** | Bean 完整生命周期 | 实例化 → 属性填充 → `Aware` → `@PostConstruct` → `afterPropertiesSet`/`initMethod` → 后置处理(AOP) → 使用 → `@PreDestroy`/`destroy` |
| **Q3** | 循环依赖与三级缓存 | 一级成品、二级早期对象、三级 `ObjectFactory` 延迟决定是否提前代理；构造器在实例化前故无解，SB 2.6+ 默认关闭 |
| **Q4** | AOP 原理与 JDK vs CGLIB | 后置处理器造代理 + `MethodInterceptor` 责任链；JDK 靠接口、CGLIB 靠子类(怕 `final`)；SB 2/3 默认 CGLIB |
| **Q5** | `@Transactional` 与编程式选型 | AOP + `ThreadLocal` 绑连接；纯短 SQL 用声明式，含外部慢 I/O 用 `TransactionTemplate`（如 `UploadSessions`） |
| **Q6** | `@Transactional` 失效 8 场景 | 自调用、非 `public`、吞异常、受检异常未配 `rollbackFor`、MyISAM、未托管、新线程脱离 `ThreadLocal`、错误传播行为 |
| **Q7** | 7 种传播行为与核心三者对比 | `REQUIRED` 共生共死(内层异常标 `rollbackOnly`)；`REQUIRES_NEW` 独立连接(防连接池死锁)；`NESTED` 同连接 `SAVEPOINT` |
| **Q8** | 事务隔离级别与显式 RC | 默认沿用 DB(MySQL RR)；`BulletIngestionService` 显式 RC 减间隙锁冲突 + 每句拿最新 `ReadView` 读墓碑 |
| **Q9** | Spring MVC 请求全流程 | `DispatcherServlet` → `HandlerMapping` → `Interceptor` → `HandlerAdapter`(参数/Jackson/`@Valid`) → Controller → 异常处理 → `afterCompletion` |
| **Q10** | Spring Boot 自动配置与 Starter | `@EnableAutoConfiguration` → `ImportSelector` → SB3 读 `AutoConfiguration.imports` + `@Conditional*` 按条件装配 |
| **Q11** | Filter / Interceptor / AOP 顺序 | 洋葱模型：Filter(容器层) → Interceptor(MVC 鉴权，如 `JWTInterceptor`) → AOP(方法细粒度) |
| **Q12** | MyBatis `#{}` vs `${}` 防注入 | `#{}` 走 `PreparedStatement` `?` 预编译防注入；`${}` 直接拼接，动态表名/列名必须先走白名单枚举映射 |
| **Q13** | JWT 原理与主动失效/踢人 | `Header.Payload.Signature` 防篡改不加密；`SessionAuthentication` 用 JWT 验签 + Redis `userId -> token` 实现登出与单端互踢 |
| **Q14** | 事务提交后 `afterCommit` 回调 | 避免未提交并发读脏回写与回滚误删；`CreatorWorkspace` 注册 `afterCommit` 删缓存 + `VideoServiceImpl` 校验 `sourceVersion` 兜底 |
| **Q15** | Bean 作用域与线程安全 | 单例无状态才安全，有可变成员需加锁/DCL；单例注入 `HttpServletRequest` 靠动态代理路由到 `RequestContextHolder` `ThreadLocal` |
| **Q16** | `@Autowired` / `@Resource` / 构造器 | `@Autowired` byType、`@Resource` byName(`jakarta`)；官方推构造器注入保证 `final` 不可变、防 NPE、易单测、暴露环依赖 |
| **Q17** | PBKDF2/bcrypt 与防时序攻击 | 慢哈希 + 每用户独立随机盐抗 GPU/彩虹表；`MessageDigest.isEqual` 常量时间比对防时序攻击；登录 CAS 条件升级旧 MD5 |
| **Q18** | MyBatis 一二级缓存与脏读 | 一级 `SqlSession` 级(仅同事务生效)；二级 Namespace 级联表必脏读且多节点不一致，生产全关改用 Redis |
| **Q19** | MyBatis 执行流程与 Mapper 代理 | `@MapperScan` 注册 `MapperFactoryBean` → `MapperProxy` JDK 动态代理 → `Executor`/`Statement`/`Parameter`/`ResultSetHandler` |
| **Q20** | MyBatis-Plus 特性与避坑 | `LambdaWrapper` 防拼错、原子条件更新防超扣；逻辑删除**不作用于手写 XML 和 `JdbcTemplate`**、`updateById` 忽略 `null` |
| **Q21** | `@Scheduled` 原理与避坑 | 默认**单线程**调度池，慢 I/O 会饿死所有定时任务；集群重复跑需分布式锁/XXL-JOB；周期任务必抓异常防静默停止 |
| **Q22** | `@RestControllerAdvice` 边界 | 局部 `@ExceptionHandler` > 全局精确 > 父类；捕不到 Filter 异常、默认 404 与异步/Netty 线程异常 |
| **Q23** | `BeanFactory` / `FactoryBean` / `Context` | `BeanFactory` 懒加载基础容器、`ApplicationContext` 预加载全功能容器、`FactoryBean` 造复杂对象(`&` 取工厂自身) |
| **Q24** | `@Configuration` Full vs Lite | `proxyBeanMethods=true` 用 CGLIB 保互调单例；`false` 省代理开销提速，依赖改走方法参数注入 |
| **Q25** | Spring 事件监听与 `@TransactionalEventListener` | 观察者模式默认同步、进程内不持久化；`AFTER_COMMIT` 底层即 `TransactionSynchronizationManager` |
| **Q26** | Spring 经典设计模式 | 工厂、容器注册单例、动态代理、模板方法(`Jdbc/TransactionTemplate`)、责任链、适配器、观察者 |
| **Q27** | SSO / OAuth 2.0 / 双 Token | SSO 统登录、OAuth 2.0 授权码服务端换 Token、短 Access + Redis 托管可吊销 Refresh Rotation 兼顾安全与无感刷新 |
