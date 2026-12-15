# 第 2 篇（EF-5 · P0）：统一会话鉴权、视频详情热点缓存与高并发一键三连

> **对应简历靶子**：EF-5 —— 统一鉴权与互动防重（P0 级，目标等级 **L4**）  
> **源码基线**：`EchoFrame` 远程基线 `c278e7e`（代码树 `694bf26`）  
> **必看核心源码（共 6 个文件，务必逐行核对）**：  
> - [PasswordHashes.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java#L15-L62)  
> - [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L134-L202) & [saveUserAndGenerateToken()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L415-L445)  
> - [JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L22-L80) & [SessionAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L9-L24) & [CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L10-L28)  
> - [VideoServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198-L306) & [tripleAction()](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L346-L433)  
> - [CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L40-L69) & [invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127)

---

## 2.1 本篇三大核心战场与设计对比

初学后端很容易把“登录鉴权、查详情、点赞投币”当成简单 CRUD，但放到高并发社区里，每一步都暗藏安全漏洞或并发事故。先看**朴素写法 vs EchoFrame 真实写法**的差异：

| 业务场景 | 朴素写法（会出什么故障） | EchoFrame 工程实现 | 重点星级 |
| :--- | :--- | :--- | :---: |
| **登录与密码存储** | 明文或固定盐 MD5；纯 JWT 验签不查在线态（封号/改密码/异地登录踢不掉旧 Token） | 随机 16 字节盐 + **60 万次迭代 PBKDF2-SHA256** + 常量时间比对；老 MD5 密码登录时 **CAS 无感升级**；**JWT 验签 + Redis 单点精确比对**，HTTP 与 WS 复用同一组件 | `★★★` |
| **防水平越权** | 直接信前端请求体传的 `userId` 去扣币/删稿 | 拦截器校验后将可信 `userId` 写入 `request.attribute`，业务层用 `CurrentUser.requireMatchingUser()` 强制核对 | `★★` |
| **视频详情读** | 直接查 DB 或裸缓存（随机 ID 穿透打爆 DB；改标题后缓存长期脏读；冷门视频占满 Redis） | **本地布隆过滤器防穿透** + **播放量 ≥ 100 晋升热点 Hash** + **`sourceVersion`（单调递增 `update_time`）校验防脏读** + **`afterCommit` 事务提交后删缓存** | `★★★` |
| **一键三连并发写** | 先查 `exists()` 再 `insert`，Java 里算 `coin - 1` 再 `updateById`（并发易现重复点赞 & 硬币扣成负数） | `@Transactional(rollbackFor=Exception.class)` + 三表 **`UNIQUE KEY (user_id, video_id)` 捕获 `DuplicateKeyException`** + **SQL 原子条件扣币 `WHERE coin_count > 0`** | `★★★` |

---

## 2.2 战场一：密码安全、CAS 无感升级与统一会话鉴权 `★★★`

### 2.2.1 密码存储：60 万次 PBKDF2 与防时序攻击（[PasswordHashes.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java#L15-L62)）

很多同学只知道“密码不能明文存，要加盐 MD5”，但面试安全追问会直接打穿：*“MD5 就算加盐，GPU 一秒也能跑数十亿次暴力破解，生产应该用什么？怎么从旧的 MD5 平滑迁移？”*

EchoFrame 在 `PasswordHashes.java` 给出了标准工业答案：
```java
// PasswordHashes.java:16-27
private static final String PREFIX = "pbkdf2-sha256$600000$";
private static final int ITERATIONS = 600_000; // OWASP 推荐迭代次数
private static final SecureRandom RANDOM = new SecureRandom();

public static String encode(String password) {
    byte[] salt = new byte[16];
    RANDOM.nextBytes(salt); // 每个用户独立随机 16 字节盐，有效抵御预计算彩虹表攻击
    return PREFIX + Base64.getEncoder().encodeToString(salt) + "$"
            + Base64.getEncoder().encodeToString(derive(password, salt));
}
```
请特别留意 3 个极老道的细节：
1. **带版本前缀的自描述格式**：`pbkdf2-sha256$600000$<salt>$<hash>`。未来如果要升级算法或迭代次数，只需换前缀，老哈希无需停机重算。
2. **防时序侧信道攻击（L38, L47）**：核对摘要不使用 `Arrays.equals()`（遇到第一个不相等字节就提前返回，攻击者可测响应耗时差逐字节试探），而是用 **`MessageDigest.isEqual(expected, actual)`** 做常量时间比较。
3. **清理堆内存明文（L60）**：`derive()` 在 `finally` 中调用 `spec.clearPassword()`，把 `char[]` 里的密码明文擦零，缩小内存 Dump 泄漏窗口。

**平滑升级旧 MD5 哈希（[UserServiceImpl.java:L179-188](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L179-L188)）**：
```java
String stored = user.getPassword();
ThrowUtils.throwIf(!PasswordHashes.matches(password, stored), ErrorCode.LOGIN_ERROR);
if (PasswordHashes.legacy(stored)) { // 32位小写十六进制即历史 MD5
    String replacement = PasswordHashes.encode(password);
    // CAS 条件更新：SQL 隐含 WHERE user_id = ? AND password = #{stored}
    if (baseMapper.upgradePassword(user.getUserId(), stored, replacement) == 0) {
        // 说明就在刚刚几毫秒内，并发请求已经修改或升级了密码；不盲目放行，重新查库二次校验
        User current = getById(user.getUserId());
        ThrowUtils.throwIf(current == null || !PasswordHashes.matches(password, current.getPassword()), ErrorCode.LOGIN_ERROR);
        user = current;
    }
}
```
> **为什么要做 CAS 条件更新？** 因为旧系统不可能知道用户明文密码，只能在用户登录输入正确明文的那一刻顺手升级为 PBKDF2；加上 `WHERE password = #{stored}` 可以防止“登录线程 A 拿着旧哈希升级时，把用户并发刚改掉的新密码覆盖回去”。

---

### 2.2.2 HTTP 与 WebSocket 复用的统一鉴权链路 `★★★`

登录成功后，[UserServiceImpl.java:L197-198](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L197-L198) 生成 HS256 JWT（`subject = userId`），同时以 **`userId` 为 Key、JWT 字符串为 Value** 写入 Redis——**后登录直接覆写前一次的 Value，实现单点登录（后登踢前登）**。

后续每次 HTTP 请求进来，先过全局拦截器 [JWTInterceptor.java:L45-72](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L72)，再调用公共组件 [SessionAuthentication.java:L13-23](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)：

```java
// SessionAuthentication.java:13-23 (HTTP 拦截器与 Netty 弹幕准备池共用)
public Long authenticate(String authorization) {
    String token = authorization != null && authorization.startsWith("Bearer ")
            ? authorization.substring(7) : authorization;
    if (token == null || token.isBlank() || token.length() > 8192) return null; // 防超大头 DoS
    try {
        var claims = JwtUtil.parse(token); // 1. HS256 验签 + 校验过期时间
        if (claims == null || claims.getSubject() == null
                || !claims.getSubject().matches("[1-9][0-9]{0,18}")) return null;
        long userId = Long.parseLong(claims.getSubject());
        // 2. 查 Redis 比对是否与当前在线令牌完全一致（被踢/登出立即失效）
        return token.equals(redis.opsForValue().get(claims.getSubject())) ? userId : null;
    } catch (IllegalArgumentException invalidTokenOrSubject) { return null; }
}
```

**完整分支梳理（`JWTInterceptor.preHandle`）**：
1. **L46 `request.removeAttribute(CurrentUser.ATTRIBUTE)`**：入口第一件事清空旧属性，防 Servlet 转发/容器复用污染身份。
2. **三类显式放行路径（L51-62）**：
   - `/api/media/**`：由 `MediaController` 核对数据库已注册公开媒体；
   - `/api/internal/agent/vector-work/*` 等 8 个内部接口：由对应 Controller 校验独立服务间 Token；
   - `excludePaths`（19 个公开只读/登录注册接口，如 `/api/video/detail`、`/api/search/video`）。
3. **其余受保护路径（L65-71）**：调 `sessionAuthentication.authenticate(token)`；返回非空 `userId` 时写入 `request.setAttribute(CurrentUser.ATTRIBUTE, userId)` 并放行；返回 `null` 则直接写 HTTP `401` JSON（L74-80）并拦截。
4. **业务层防水平越权（[CurrentUser.java:L23-27](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L23-L27)）**：写接口（投稿、三连、删弹幕、发评论）调用 `currentUser.requireMatchingUser(request.getUserId())`——以拦截器注入的 `ATTRIBUTE` 为可信身份，若前端传的 `userId` 不一致直接抛 `NO_AUTH_ERROR`。

---

## 2.3 战场二：视频详情热点缓存、`sourceVersion` 与 `afterCommit` 删缓存 `★★★`

打开 [VideoServiceImpl.java:L198-306](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L198-L306)，把一次点开视频详情页的完整路径拆解到底：

```mermaid
flowchart TD
    In["videoDetail(videoActionRequest) (L198)"] --> B1{"L201: BitMapBloomUtil.contains(videoId)?"}
    B1 -- "false" --> E1["直接抛 VIDEO_NOT_FOUND_ERROR\n(拦截缓存穿透，不碰 MySQL/Redis)"]
    B1 -- "true (可能存在)" --> Q1["L204-207: 查 MySQL video 表\n确认存在 && isDelete==0 && status==2(已发布)"]
    Q1 --> U1["L210: UPDATE video_stats SET view_count = view_count + 1"]
    U1 --> C1{"L213-214: Redis 有 videoDetails:{id}\n且 Hash.sourceVersion == video.updateTime?"}
    C1 -- "命中且版本一致" --> H1["L215: expire(key, 3天) 热度续期\nL216: 走 hotVideoDetail() (L270)"]
    H1 --> H2["L273-294: 一次 HGETALL 还原 VideoDetailsResponse\n(省去多表 JOIN 查询)"]
    C1 -- "未命中 或 版本不一致" --> P1["L219: 走 publicVideoDetail() (L223)\nL226: videoMapper.getVideoDetails() 查库"]
    P1 --> P2{"L242: videoStats.viewCount >= 100?"}
    P2 -- "是 (晋升为热点视频)" --> P3["L243-263: 打包18字段(含 sourceVersion)\nputAll(HMSET) + EXPIRE 3天 写入 Redis"]
    P2 -- "否 (冷视频)" --> Merge["组装千人千面动态字段：\n三连状态 + 弹幕列表 + 推荐视频 + 关注状态"]
    H2 --> Merge
    P3 --> Merge
```

### 必须吃透的 3 个关键协同细节

1. **为什么存 Hash 而不是 String JSON？**  
   因为第 5 篇的 `CanalClient`（[CanalClient.java:L361-377](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L361-L377)）只更新 6 个统计字段（`viewCount/bulletCount/likeCount/coinCount/favoriteCount/commentCount`），用 Hash 存放各个独立属性，按字段覆盖更清晰直观（同时注意下文第 5 篇对其非原子 `hasKey+entries+putAll` 的审计）。
2. **创作者改标题后，如何大幅降低热点缓存返回旧标题的风险？（双保险机制）**  
   打开 [CreatorWorkspace.java:L40-50](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L40-L50) 与 [invalidate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L120-L127)：
   ```java
   // 保险 1：强制 update_time 单调递增至少 1ms（防止同毫秒内改两次导致 sourceVersion 相同）
   db.update("UPDATE video SET title=?,description=?,status=CASE WHEN status=2 THEN 1 ELSE status END, "
           + "update_time=GREATEST(CURRENT_TIMESTAMP(3), TIMESTAMPADD(MICROSECOND, 1000, update_time)) "
           + "WHERE video_id=?", ...);
   invalidate(video);

   // 保险 2：只注册事务提交后回调删缓存，避免在事务提交前直接 redis.delete()
   private void invalidate(long video) {
       TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
           @Override public void afterCommit() {
               try { redis.delete("videoDetails:" + video); }
               catch (RuntimeException failure) { log.warn("creator_cache_invalidation_failed video={}", video); }
           }
       });
   }
   ```
   - **为什么必须在 `afterCommit()` 删缓存？** 如果在 `@Transactional` 事务还没提交前就 `redis.delete()`，并发读请求看到缓存空了会立刻去查 MySQL，读到的仍是**未提交前的旧标题**并重新写回 Redis。
   - **就算 `afterCommit()` 删缓存时 Redis 网络抖动失败了怎么办？** 下一次 `videoDetail()` 在 L214 会比对 `video.updateTime.getTime()` 与 Redis 里的 `sourceVersion`——因为 `GREATEST(..., +1ms)` 让 `update_time` 必然变大，版本号对不上，**自动穿透回源查库并覆盖旧缓存**。（另外注意 `edit()` L47 还会将 `status=2` 的公开视频改为 `status=1` 待审核态，下一次 `videoDetail()` 在 L207 也会直接拦住未公开稿件。）
3. **公私数据分离**：Redis Hash 只缓“所有人看到都一样”的视频静态信息和计数（18 个字段，L244-261）；当前登录用户是否点过赞/投过币/关注过 UP 主（`getTripleActionResponse`、`followService.getFollowType`）不放进公共缓存，始终按请求用户动态查询。

---

## 2.4 战场三：一键三连高并发事务防重与原子扣币 `★★★`

打开 [VideoServiceImpl.java:L346-433](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L346-L433)，先看核心代码骨架：

```java
@Override
@Transactional(rollbackFor = Exception.class) // 任何异常（含受检异常）整单回滚
public TripleActionResponse tripleAction(VideoActionRequest req) {
    Long vid = req.getVideoId();
    Long uid = currentUser.requireMatchingUser(req.getUserId()); // 1. 防越权

    // 2. 校验视频、用户存在；分别检查已有互动（支持补齐式三连）
    boolean hasLiked    = likeService.lambdaQuery().eq(Like::getVideoId, vid).eq(Like::getUserId, uid).exists();
    boolean hasFavorite = favoriteService.lambdaQuery().eq(Favorite::getVideoId, vid).eq(Favorite::getUserId, uid).exists();
    boolean hasCoined   = coinService.lambdaQuery().eq(Coin::getVideoId, vid).eq(Coin::getUserId, uid).exists();
    // 只有本次需要新投币时，才预检余额 >= 1
    ThrowUtils.throwIf(!hasCoined && (userStats == null || userStats.getCoinCount() < 1), ErrorCode.USER_COIN_ERROR);

    LambdaUpdateWrapper<VideoStats> statsUpdate = new LambdaUpdateWrapper<VideoStats>().eq(VideoStats::getVideoId, vid);
    if (!hasLiked) {
        try { likeService.save(like); } // 依赖 UNIQUE KEY uq_like_user_video(user_id, video_id)
        catch (DuplicateKeyException e) { throw new BusinessException(OPERATION_ERROR, "互动状态已变化，请刷新后重试"); }
        statsUpdate.setSql("like_count = like_count + 1");
    }
    if (!hasFavorite) { /* 同理插入 favorite + 捕获 DuplicateKeyException + favorite_count + 1 */ }
    if (!hasCoined) {
        try { coinService.save(coin); } // 依赖 UNIQUE KEY uq_coin_user_video(user_id, video_id)
        catch (DuplicateKeyException e) { throw new BusinessException(OPERATION_ERROR, "互动状态已变化，请刷新后重试"); }
        // 3. 核心防超扣：原子条件更新 + InnoDB 行锁排队
        boolean coinDeducted = userStatsService.lambdaUpdate()
                .setSql("coin_count = coin_count - 1")
                .eq(UserStats::getUserId, uid)
                .gt(UserStats::getCoinCount, 0)
                .update();
        ThrowUtils.throwIf(!coinDeducted, ErrorCode.USER_COIN_ERROR, "投币失败，硬币不足");
        statsUpdate.setSql("coin_count = coin_count + 1");
    }
    if (hasLiked && hasFavorite && hasCoined) throw new BusinessException(OPERATION_ERROR, "您已经三连过了");
    videoStatsService.update(statsUpdate); // 4. 单条 SQL 合并更新三项计数
    return response;
}
```

### 毫秒级并发推演（把这两张表看透，才能稳拿 L4）

#### 场景 A：同一用户手抖连点 2 次，对**同一个视频 V1** 并发三连
| 时间点 | 线程 T1（对 V1 三连） | 线程 T2（对 V1 三连） | InnoDB 底层状态 |
| :---: | :--- | :--- | :--- |
| `t1` | 开启事务 1；`exists()` 查 `like/fav/coin` 全为 `false` | 开启事务 2；`exists()` 查 `like/fav/coin` 全为 `false` | 均未写入，普通快照读互相不可见 |
| `t2` | `INSERT INTO like (uid, V1)` **率先拿到唯一索引锁**，插入成功 | `INSERT INTO like (uid, V1)` **阻塞等待** T1 释放唯一索引锁 | `uq_like_user_video` 上发生唯一键锁等待 |
| `t3` | 插入 `favorite`、`coin`，扣币成功，更新 `video_stats`，**事务 1 COMMIT** | 被唤醒，发现 `(uid, V1)` 已存在，MySQL 报 `1062 Duplicate entry` | T1 落盘成功；T2 抛出 `DuplicateKeyException` |
| `t4` | 返回三连成功 | `catch` 转抛 `BusinessException("互动状态已变化，请刷新后重试")` → **事务 2 ROLLBACK** | 避免重复记录，硬币只扣 1 次，统计只加 1 次 |

#### 场景 B：用户只剩 **1 枚硬币**，同时打开两个标签页对 **视频 V1 和视频 V2** 并发三连
| 时间点 | 线程 T1（对 V1 三连） | 线程 T2（对 V2 三连） | InnoDB 底层状态 |
| :---: | :--- | :--- | :--- |
| `t1` | 查 `user_stats.coin_count = 1`（预检通过） | 查 `user_stats.coin_count = 1`（预检通过） | 两边不同视频，唯一索引不冲突 |
| `t2` | 成功插入 `like(V1)`、`favorite(V1)`、`coin(V1)` | 成功插入 `like(V2)`、`favorite(V2)`、`coin(V2)` | 两条事务各自持有自己视频的插入锁 |
| `t3` | 执行 `UPDATE user_stats SET coin_count=coin_count-1 WHERE user_id=U AND coin_count>0` → **先抢到 U 的行 X 锁**，扣成 `0`（影响行数 = 1） | 执行同一条 `UPDATE user_stats ...` → **阻塞等待 U 的行排他锁（X 锁）** | `user_stats` 主键 `user_id=U` 上串行排队 |
| `t4` | 更新 `video_stats(V1)`，**事务 1 COMMIT** 释放 X 锁 | 拿到 X 锁，**当前读**看到 `coin_count` 已是 `0`，不满足 `> 0`，更新影响行数 = **0** | `coinDeducted == false` |
| `t5` | 返回成功（V1 三连成功，余额 0） | L419 抛 `USER_COIN_ERROR` → **事务 2 整单 ROLLBACK**，前面插入的 `like(V2)`、`favorite(V2)`、`coin(V2)` **全部撤销** | 余额不会被扣成负数，且 V2 不会残留“没扣币却已点赞收藏”的半成品状态 |

> [!TIP]
> **面试追问：既然有 `DuplicateKeyException` 兜底，前面 L364-366 的 `exists()` 能删吗？**  
> **不能删。** 两个原因：① 业务上要支持**“补齐式三连”**（已点过赞的用户再三连，要跳过点赞只补收藏和投币；如果删掉 `exists()` 直接插入 `like`，会直接报 `DuplicateKeyException` 导致整个三连失败回滚）；② 在正常重复请求下，`exists()` 是只读快速过滤，能避免频繁触发数据库唯一键冲突异常与事务回滚。

---

## 2.5 真实源码深度审计：4 处隐藏缺陷与生产改进方案 `★★★`

> [!WARNING]
> **面试官看重的“工程批判力”**：以下 4 点均基于逐行核对最新源码发现的**真实边界/隐患**（严格区分源码事实与改进建议）：

1. **隐患 1：`videoDetail()` 热路径在 Redis 版本判断前已读写 MySQL（[VideoServiceImpl.java:L204-217](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L204-L217)）**
   - **源码事实**：即使热点视频命中 Redis，入口仍先查一次 `video` 表（校验发布状态并取 `updateTime` 核对 `sourceVersion`），再同步执行 `UPDATE video_stats SET view_count = view_count + 1`。
   - **并发推演与风险**：爆款视频高 QPS 访问时，所有请求都会争抢 `video_stats` 同一行的行排他锁，导致数据库连接池迅速积压。
   - **生产改进与代价**：播放量改为 Redis `INCR video:view:{id}` 内存聚合 + 定时批量刷回 MySQL（**权衡代价**：引入秒级统计展示延迟，且 Redis 异常重启可能丢失未刷盘窗口内的播放计数，需结合 AOF/快照或业务容忍度评估）；静态元数据可逐步减少热路径回查，改由 `afterCommit` + Canal + 短 TTL 兜底。
2. **隐患 2：单机 `BitMapBloomUtil` 集群失效与并发无锁读（[BitMapBloomUtil.java:L11-25](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11-L25)）**
   - **源码事实**：布隆过滤器是 JVM 静态内存对象，且 `add()` 有 `synchronized` 而 `contains()` 无锁。
   - **风险**：多机集群部署时，节点 A 投稿仅更新 A 的本地位图，请求落到节点 B 会将合法新视频误判为不存在；且标准布隆过滤器不支持删除，已删视频仍会穿过布隆。
   - **生产改进**：改用 **Redisson 分布式布隆过滤器（`RBloomFilter`）** 或 RedisBloom 共享位图，并配合低峰期定时重建清理已删 ID。
3. **隐患 3：`UserServiceImpl.register()` 里 `@Transactional` 包裹 `synchronized` 且检查在锁外（[UserServiceImpl.java:L135, L144, L415-445](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L135)）**
   - **源码事实**：外层 `register()` 标了 `@Transactional`，`checkUserExistence()`（L144）甚至在锁外执行；直到内层 `saveUserAndGenerateToken()`（L417）才加 `synchronized (account.intern())`，且 `business-schema.sql` 中 `user.email` 没有 `UNIQUE KEY`。
   - **风险**：① **存在经典“先释放锁、后提交事务”漏洞**，线程 A 退出 `synchronized` 但未 `COMMIT` 时，线程 B 仍看不到新行；② 集群部署下 JVM 本地锁失效；③ 恶意高频随机邮箱可能导致字符串常量池 `intern()` 膨胀。
   - **生产改进**：给 `user.email` 加数据库 **`UNIQUE KEY`** 兜底；分布式锁移至事务边界外（加锁 → 编程式事务提交 → 解锁）。
4. **隐患 4：JWT 与 Redis 过期时间单位错配且数值极大（[JWTConstant.java:L4](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/JWTConstant.java#L4)、[JwtUtil.java:L19](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L19)、[UserServiceImpl.java:L198](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L198)）**
   - **源码事实**：`JWT_TIME_OUT = 500000L`，`JwtUtil` 使用 `Duration.ofHours(500000)`（约 57 年），而 `UserServiceImpl` 写 Redis 使用 `TimeUnit.DAYS`（约 1,369 年）。
   - **生产改进**：改为短效 Access Token（15~30 分钟）+ 长效 Refresh Token（7~30 天，存 Redis 支持滑动续期与主动吊销）。

---

## 2.6 面试 60 秒口述稿

> **场景：面试官问“说说你们项目里的鉴权、视频详情缓存以及一键三连高并发怎么防重和防超扣的？”**
>
> “这一块分三个核心点。第一，鉴权采用 JWT 验签加 Redis 单点在线态校验，HTTP 拦截器和 Netty 弹幕准备池复用同一个 `SessionAuthentication` 组件，后登录覆盖 Redis 旧值实现踢下线，业务层通过 `CurrentUser.requireMatchingUser` 防水平越权；密码侧用 60 万次 PBKDF2-SHA256、常量时间比对，并对历史 MD5 做带原哈希条件的 CAS 无感升级。  
> 第二，视频详情用布隆过滤器拦不存在 ID，播放量达到 100 晋升 Redis Hash 热点缓存并续期 3 天；创作者改稿时强制递增 `update_time` 并注册 `TransactionSynchronization.afterCommit` 删缓存，即使删缓存偶发失败，读路径核对 `sourceVersion` 不一致也会自动回源覆盖。  
> 第三，一键三连放在 `@Transactional(rollbackFor=Exception.class)` 里，先 `exists` 支持补齐式三连，再用三张表的联合唯一索引捕获 `DuplicateKeyException` 防重复，投币则用 `UPDATE user_stats SET coin_count = coin_count - 1 WHERE user_id = ? AND coin_count > 0` 借助 InnoDB 当前读行锁防超扣，余额不足整单回滚。同时我也复盘过源码边界：当前 `videoDetail` 在查 Redis 前就同步查库并 `view_count + 1`，高并发爆款下会产生热点行竞争，生产上应演进为 Redis 聚合加异步批量刷盘。”

---

## 2.7 不能过度承诺的边界

1. **不要宣称“热点视频详情完全不走 MySQL”**：对照 [notes/engineering-review.md](../engineering-review.md#L10)，`videoDetail()`（L204-217）在判断 Redis 缓存前已查一次 `video` 表并执行一次 `UPDATE video_stats SET view_count = view_count + 1`。它的收益是命中热点 Hash 后省去了多表 JOIN（`videoMapper.getVideoDetails()`），但**尚未解决爆款视频单行 `view_count` 行锁竞争**。
2. **不要宣称“注册接口并发安全”**：`UserServiceImpl.register()` 存在 `@Transactional` 包裹 `synchronized`、`checkUserExistence` 在锁外、`user.email` 缺少唯一键三处真实缺陷，面试时主动指出反而体现源码深读能力。
3. **不要宣称“布隆过滤器天然支持集群与删除”**：当前 `BitMapBloomUtil` 是单机内存实现且不支持删除。

---

## 2.8 EF-5 分层验收题（先脱稿作答，再展开核对）

1. **[L2 基础追踪]**：JWT 仍在有效期内，但用户在新设备重新登录刷新了 Redis 里的 Token。旧设备发来请求时，代码精确执行到哪个文件的哪一行停止？客户端收到什么状态码与响应？
2. **[L3 并发与事务]**：结合场景 A 和场景 B，脱稿讲清“同一视频并发三连”和“跨视频抢最后 1 枚硬币”分别靠什么机制兜底，以及为什么 `@Transactional` 要显式写 `rollbackFor = Exception.class`？
3. **[L4 故障与扩展]**：
   - 追问 1：如果在同类里 `publicVideoDetail()` 通过 `this.tripleAction()` 调用，事务还生效吗？底层 Spring AOP 代理原理是什么？
   - 追问 2：如果产品要求支持“手机 + 网页 + iPad 同时在线，最多 3 台设备，改密码时全部踢下线”，你会如何改造 `SessionAuthentication` 的 Redis 数据结构？
   - 追问 3：创作者刚改完视频标题，`CreatorWorkspace` 的 `afterCommit` 删 Redis 缓存恰好因为网络闪断失败了，接下来用户访问 `videoDetail()` 会看到旧标题吗？为什么？

<details>
<summary>点击展开参考答案</summary>

1. **L2 参考要点**：
   - 请求先进入 [JWTInterceptor.preHandle()](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L72)，在 L65 调用 [SessionAuthentication.authenticate()](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)。
   - `JwtUtil.parse(token)` 验签通过，但在 **L21** 执行 `token.equals(redis.opsForValue().get(claims.getSubject()))` 时，因 Redis 已被新设备覆盖而返回 `false`，方法返回 `null`。
   - 回到 `JWTInterceptor` L71 执行 `unauthorized(response)`（L74-80），返回 **HTTP 401** 与 JSON `{"code": 401, "message": "未授权的访问，请提供有效的Token"}`，拦截器返回 `false` 终止后续 Controller 执行。
2. **L3 参考要点**：
   - **同视频并发三连**：靠 `like`/`favorite`/`coin` 三张表的联合唯一索引 `UNIQUE KEY (user_id, video_id)` 触发唯一键锁竞争，后提交事务抛出 `DuplicateKeyException`，被业务捕获并转为 `BusinessException` 触发事务整单回滚。
   - **跨视频抢最后 1 枚硬币**：唯一索引互不冲突，竞争焦点转移到 `user_stats` 同一 `user_id` 行；`UPDATE user_stats SET coin_count = coin_count - 1 WHERE user_id = ? AND coin_count > 0` 通过 InnoDB 排他行锁串行执行并触发**当前读**，后拿到锁的事务看到 `coin_count = 0` 导致影响行数为 0，抛 `USER_COIN_ERROR` 整单回滚，撤销此前插入的点赞/收藏/投币记录。
   - **`rollbackFor = Exception.class`**：Spring 默认只在抛出 `RuntimeException` 和 `Error` 时回滚，遇到受检异常（Checked Exception，如 `IOException`）不会自动回滚；显式声明确保任意异常均触发回滚。
3. **L4 参考要点**：
   - **追问 1（同类自调用）**：不生效。Spring 声明式事务基于动态代理（JDK Proxy / CGLIB）拦截外部对代理对象的方法调用；`this.tripleAction()` 直接调用目标对象自身，绕过了代理层的 `TransactionInterceptor`。
   - **追问 2（多端登录上限 3 台）**：将 Redis 的 `String(userId -> token)` 改为按用户存储的 **`ZSet`**（Key 如 `auth:sessions:{userId}`，Member 为 `tokenId/jti` 或 token 摘要，Score 为签发时间戳）。登录时 `ZADD` 写入，并用 `ZREMRANGEBYRANK key 0 -4` 仅保留最近 3 台设备；验权时查 `ZSCORE` 是否存在；改密码/封号时直接 `DEL auth:sessions:{userId}` 一键踢掉全部设备。
   - **追问 3（`afterCommit` 删缓存失败）**：不会看到旧标题，两层原因：① `CreatorWorkspace.edit()`（L47）把已发布稿件（`status=2`）改为待审（`status=1`），`videoDetail()` L207 会直接拒绝未公开视频；② 即便视频处于公开态，`edit()` 通过 `GREATEST(CURRENT_TIMESTAMP(3), TIMESTAMPADD(MICROSECOND, 1000, update_time))` 强制推进了 `update_time`，下一次 `videoDetail()` 在 L214 发现 Redis Hash 中的 `sourceVersion` 与数据库 `video.updateTime` 不相等，会自动穿透走 `publicVideoDetail()` 回源并覆写新缓存。

</details>
