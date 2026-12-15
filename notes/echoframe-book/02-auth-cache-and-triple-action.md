# 第 2 篇（EF-5 · P0）：统一会话鉴权、视频详情热点缓存与高并发一键三连

> **对应简历靶子**：EF-5 —— 统一鉴权与互动防重（P0 级，目标等级 **L4**）  
> **必看核心源码（共 6 个文件，务必逐行核对）**：  
> - [PasswordHashes.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java)（L15–62）  
> - [UserServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java)（L134–202, L415–445）  
> - [JWTInterceptor.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java)（L22–80） & [SessionAuthentication.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java)（L9–24） & [CurrentUser.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java)（L10–28）  
> - [VideoServiceImpl.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java)（L198–306, L346–433）  
> - [CreatorWorkspace.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java)（L40–69, L120–127）

---

## 2.1 本篇三大核心战场与设计对比

初学后端很容易把“登录鉴权、查详情、点赞投币”当成简单 CRUD，但放到高并发社区里，每一步都暗藏安全漏洞或并发事故。先看**朴素写法 vs EchoFrame 真实写法**的差异：

| 业务场景 | 朴素写法（会出什么故障） | EchoFrame 工程实现 | 重点星级 |
| :--- | :--- | :--- | :---: |
| **登录与密码存储** | 明文或固定盐 MD5；纯 JWT 验签不查在线态（封号/改密码/异地登录踢不掉旧 Token） | 随机 16 字节盐 + **60 万次迭代 PBKDF2-SHA256** + 常量时间比对；老 MD5 密码登录时 **CAS 无感升级**；**JWT 验签 + Redis 单点精确比对**，HTTP 与 WS 复用同一组件 | `★★★` |
| **防水平越权** | 直接信前端请求体传的 `userId` 去扣币/删稿 | 拦截器校验后将可信 `userId` 写入 `request.attribute`，业务层用 `CurrentUser.requireMatchingUser()` 强制核对 | `★★` |
| **视频详情读** | 直接查 DB 或裸缓存（随机 ID 穿透打爆 DB；改标题后缓存长期脏读；冷门视频占满 Redis） | **本地布隆过滤器防穿透** + **播放量 ≥ 100 晋升热点 Hash** + **`sourceVersion`（单调递增 `update_time`）校验防脏读** + **`afterCommit` 事务提交后删缓存** | `★★★` |
| **一键三连并发写** | 先查 `exists()` 再 `insert`，Java 里算 `coin - 1` 再 `updateById`（并发必现重复点赞 & 硬币扣成负数） | `@Transactional(rollbackFor=Exception.class)` + 三表 **`UNIQUE KEY (user_id, video_id)` 捕获 `DuplicateKeyException`** + **SQL 原子条件扣币 `WHERE coin_count > 0`** | `★★★` |

---

## 2.2 战场一：密码安全、CAS 无感升级与统一会话鉴权 `★★★`

### 2.2.1 密码存储：60 万次 PBKDF2 与防时序攻击（[PasswordHashes.java](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/PasswordHashes.java#L15-L62)）

很多同学只知道“密码不能明文存，要加盐 MD5”，但面试安全追问会直接打穿：*“MD5 就算加盐，GPU 一秒也能跑几十亿次暴力破解，生产应该用什么？怎么从旧的 MD5 平滑迁移？”*

EchoFrame 在 `PasswordHashes.java` 给出了标准工业答案：
```java
// PasswordHashes.java:16-27
private static final String PREFIX = "pbkdf2-sha256$600000$";
private static final int ITERATIONS = 600_000; // OWASP 2023+ 推荐迭代次数
private static final SecureRandom RANDOM = new SecureRandom();

public static String encode(String password) {
    byte[] salt = new byte[16];
    RANDOM.nextBytes(salt); // 每个用户独立随机 16 字节盐，杜绝彩虹表
    return PREFIX + Base64.getEncoder().encodeToString(salt) + "$"
            + Base64.getEncoder().encodeToString(derive(password, salt));
}
```
请特别留意 3 个极老道的细节：
1. **带版本前缀的自描述格式**：`pbkdf2-sha256$600000$<salt>$<hash>`。未来如果要升级算法或迭代次数，只需换前缀，老哈希无需停机重算。
2. **防时序侧信道攻击（L38, L47）**：核对摘要绝不用 `Arrays.equals()`（遇到第一个不相等字节就提前返回，攻击者可测响应纳秒差猜字节），而是用 **`MessageDigest.isEqual(expected, actual)`** 做常量时间比较！
3. **清理堆内存明文（L60）**：`derive()` 在 `finally` 中调用 `spec.clearPassword()`，把 `char[]` 里的密码明文擦零，减少内存 Dump 泄漏窗口。

**平滑升级旧 MD5 哈希（[UserServiceImpl.java:L179-188](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L179-L188)）**：
```java
String stored = user.getPassword();
ThrowUtils.throwIf(!PasswordHashes.matches(password, stored), ErrorCode.LOGIN_ERROR);
if (PasswordHashes.legacy(stored)) { // 32位小写十六进制即历史 MD5
    String replacement = PasswordHashes.encode(password);
    // CAS 条件更新：SQL 隐含 WHERE user_id = ? AND password = #{stored}
    if (baseMapper.upgradePassword(user.getUserId(), stored, replacement) == 0) {
        // 说明就在刚刚几毫秒内，并发请求已经修改或升级了密码！绝不盲目放行，重新查库二次校验
        User current = getById(user.getUserId());
        ThrowUtils.throwIf(current == null || !PasswordHashes.matches(password, current.getPassword()), ErrorCode.LOGIN_ERROR);
        user = current;
    }
}
```
> **为什么要做 CAS 条件更新？** 因为旧系统不可能知道用户明文密码，只能在用户登录输入正确明文的那一刻顺手升级为 PBKDF2；加上 `WHERE password = #{stored}` 可以防止“登录线程 A 拿着旧哈希升级时，把用户并发刚刚改掉的新密码覆盖回去”！

---

### 2.2.2 HTTP 与 WebSocket 复用的统一鉴权链路 `★★★`

登录成功后，[UserServiceImpl.java:L197-198](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L197-L198) 生成 HS256 JWT（`subject = userId`），同时以 **`userId` 为 Key、JWT 字符串为 Value** 写入 Redis——**后登录直接覆写前一次的 Value，天然实现单点登录（后登踢前登）**。

后续每次 HTTP 请求进来，先过全局拦截器 [JWTInterceptor.java:L45-72](../../EchoFrame/src/main/java/com/orangecode/tianmu/interceptor/JWTInterceptor.java#L45-L72)，再调用公共组件 [SessionAuthentication.java:L13-23](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/SessionAuthentication.java#L13-L23)：

```java
// SessionAuthentication.java:13-23 (HTTP 拦截器与 Netty 弹幕准备池共用!)
public Long authenticate(String authorization) {
    String token = authorization != null && authorization.startsWith("Bearer ")
            ? authorization.substring(7) : authorization;
    if (token == null || token.isBlank() || token.length() > 8192) return null; // 防超大头 DoS
    try {
        var claims = JwtUtil.parse(token); // 1. HS256 验签 + 校验过期时间
        if (claims == null || claims.getSubject() == null
                || !claims.getSubject().matches("[1-9][0-9]{0,18}")) return null;
        long userId = Long.parseLong(claims.getSubject());
        // 2. 查 Redis 比对是否与当前在线令牌完全一致（被踢/登出/封号立即可失效！）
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
3. **其余受保护路径（L65-71）**：调 `sessionAuthentication.authenticate(token)`；返回非空 `userId` 时写入 `request.setAttribute(CurrentUser.ATTRIBUTE, userId)` 并放行；返回 `null` 则直接写 HTTP `401` JSON 并拦截。
4. **业务层防水平越权（[CurrentUser.java:L23-27](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CurrentUser.java#L23-L27)）**：所有写接口（投稿、三连、删弹幕、发评论）都调用 `currentUser.requireMatchingUser(request.getUserId())`——以拦截器注入的 `ATTRIBUTE` 为唯一可信身份，如果前端传的 `userId` 不一致直接抛 `NO_AUTH_ERROR`。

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
    P2 -- "是 (晋升为热点视频)" --> P3["L243-264: 打包19字段(含 sourceVersion)\nHMSET + EXPIRE 3天 写入 Redis"]
    P2 -- "否 (冷视频)" --> Merge["组装千人千面动态字段:\n三连状态 + 弹幕列表 + 推荐视频 + 关注状态"]
    H2 --> Merge
    P3 --> Merge
```

### 必须吃透的 3 个关键协同细节

1. **为什么存 Hash 而不是 String JSON？**  
   因为后面第 5 篇的 `CanalClient`（[CanalClient.java:L361-377](../../EchoFrame/src/main/java/com/orangecode/tianmu/client/CanalClient.java#L361-L377)）只更新 6 个统计字段（`viewCount/bulletCount/likeCount/coinCount/favoriteCount/commentCount`），用 Hash 存放各个独立属性，按字段覆盖清晰直观。
2. **创作者改标题后，怎么保证热点缓存绝对不返回旧标题？（双重保险！）**  
   打开 [CreatorWorkspace.java:L40-50, L120-127](../../EchoFrame/src/main/java/com/orangecode/tianmu/application/CreatorWorkspace.java#L40-L50)，你会看到两个极其精妙的配合：
   ```java
   // 保险 1：强制 update_time 单调递增至少 1ms（防止同毫秒内改两次导致 sourceVersion 相同！）
   db.update("UPDATE video SET title=?,description=?,..., "
           + "update_time=GREATEST(CURRENT_TIMESTAMP(3), TIMESTAMPADD(MICROSECOND, 1000, update_time)) "
           + "WHERE video_id=?", ...);
   invalidate(video);

   // 保险 2：只注册事务提交后回调删缓存！绝不在事务内直接 redis.delete()！
   private void invalidate(long video) {
       TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
           @Override public void afterCommit() {
               try { redis.delete("videoDetails:" + video); }
               catch (RuntimeException failure) { log.warn("creator_cache_invalidation_failed video={}", video); }
           }
       });
   }
   ```
   - **为什么必须在 `afterCommit()` 删缓存？** 如果在 `@Transactional` 事务还没提交前就 `redis.delete()`，并发读请求看到缓存空了会立刻去查 MySQL，读到的仍是**未提交前的旧标题**并重新写回 Redis！
   - **就算 `afterCommit()` 删缓存时 Redis 网络抖动失败了怎么办？** 别慌！下一次 `videoDetail()` 在 L214 会比对 `video.updateTime.getTime()` 与 Redis 里的 `sourceVersion`——因为 `GREATEST(..., +1ms)` 保证了 `update_time` 必然变大，版本号一定对不上，**自动穿透回源查库并覆盖旧缓存**！这就是双保险设计的精髓。
3. **公私数据分离**：Redis Hash 只缓“所有人看到都一样”的视频静态信息和计数；而当前登录用户是否点过赞/投过币/关注过 UP 主（`getTripleActionResponse`、`followService.getFollowType`）绝不放进公共缓存，始终按请求用户动态查询。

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
        // 3. 核心防超扣：原子条件更新 + InnoDB 行锁排队！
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

### 毫秒级并发推演（把这两张表彻底看透，你就达到 L4！）

#### 场景 A：同一用户手抖连点 2 次，对**同一个视频 V1** 并发三连
| 时间点 | 线程 T1（对 V1 三连） | 线程 T2（对 V1 三连） | InnoDB 底层状态 |
| :---: | :--- | :--- | :--- |
| `t1` | 开启事务 1；`exists()` 查 `like/fav/coin` 全为 `false` | 开启事务 2；`exists()` 查 `like/fav/coin` 全为 `false` | 均未写入，普通快照读互相不可见 |
| `t2` | `INSERT INTO like (uid, V1)` **率先拿到唯一索引锁**，插入成功 | `INSERT INTO like (uid, V1)` **阻塞等待** T1 释放唯一索引锁 | `uq_like_user_video` 上发生唯一键锁等待 |
| `t3` | 插入 `favorite`、`coin`，扣币成功，更新 `video_stats`，**事务 1 COMMIT** | 被唤醒，发现 `(uid, V1)` 已存在，MySQL 报 `1062 Duplicate entry` | T1 落盘成功；T2 抛出 `DuplicateKeyException` |
| `t4` | 返回三连成功 | `catch` 转抛 `BusinessException("互动状态已变化，请刷新后重试")` → **事务 2 ROLLBACK** | 零重复记录，硬币只扣 1 次，统计只加 1 次！ |

#### 场景 B：用户只剩 **1 枚硬币**，同时打开两个标签页对 **视频 V1 和视频 V2** 并发三连
| 时间点 | 线程 T1（对 V1 三连） | 线程 T2（对 V2 三连） | InnoDB 底层状态 |
| :---: | :--- | :--- | :--- |
| `t1` | 查 `user_stats.coin_count = 1`（预检通过） | 查 `user_stats.coin_count = 1`（预检通过） | 两边不同视频，唯一索引完全不冲突！ |
| `t2` | 成功插入 `like(V1)`、`favorite(V1)`、`coin(V1)` | 成功插入 `like(V2)`、`favorite(V2)`、`coin(V2)` | 两条事务各自持有自己视频的插入锁 |
| `t3` | 执行 `UPDATE user_stats SET coin_count=coin_count-1 WHERE user_id=U AND coin_count>0` → **先抢到 U 的行 X 锁**，扣成 `0`（影响行数 = 1） | 执行同一条 `UPDATE user_stats ...` → **阻塞等待 U 的行排他锁（X 锁）** | `user_stats` 主键 `user_id=U` 上串行排队 |
| `t4` | 更新 `video_stats(V1)`，**事务 1 COMMIT** 释放 X 锁 | 拿到 X 锁，**当前读**看到 `coin_count` 已是 `0`，不满足 `> 0`，更新影响行数 = **0**！ | `coinDeducted == false` |
| `t5` | 返回成功（V1 三连成功，余额 0） | L419 抛 `USER_COIN_ERROR` → **事务 2 整单 ROLLBACK**！前面插入的 `like(V2)`、`favorite(V2)`、`coin(V2)` **全部撤销** | 余额绝不为负，且 V2 不会出现“没扣币却白嫖了点赞收藏”的半成品状态！ |

> [!TIP]
> **面试追问：既然有 `DuplicateKeyException` 兜底，前面 L364-366 的 `exists()` 能删吗？**  
> **不能删！** 两个原因：① 业务上要支持**“补齐式三连”**（已点过赞的用户再三连，要跳过点赞只补收藏和投币；如果删掉 `exists()` 直接插入 `like`，必然报 `DuplicateKeyException` 导致整个三连失败回滚！）；② 在正常高比例重复请求下，`exists()` 是只读快速过滤，能避免频繁触发数据库唯一键冲突异常与事务回滚（InnoDB 抛异常回滚成本远高于一次主键/索引只读查询）。

---

## 2.5 真实源码深度审计：4 处隐藏缺陷与生产改进方案 `★★★`

> [!WARNING]
> **面试官最看重的“工程批判力”**：下面 4 个点都是我逐行核对最新源码发现的**真实边界/隐患**。面试时既能讲清原实现，又能主动指出这 4 处局限和演进方案，立刻拉开和“背文档选手”的代差！

1. **隐患 1：`videoDetail()` 热路径仍每次查/写 MySQL（[VideoServiceImpl.java:L204-217](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/VideoServiceImpl.java#L204-L217)）**
   - **现象**：哪怕热点视频命中 Redis，前面仍先查 `video`（拿 `updateTime` 核对 `sourceVersion`）再 `UPDATE video_stats SET view_count = view_count + 1`。
   - **风险**：爆款视频 10 万 QPS 时，`video_stats` 这一行会发生剧烈行锁排队，拖垮整个连接池。
   - **生产改进**：播放量改为 Redis `INCR video:view:{id}` 内存缓冲 + 定时任务（如每 10 秒）批量刷回 MySQL（权衡：Redis 宕机可能丢几秒播放计数，视频播放量业务可容忍）；`video` 静态信息完全依赖 `afterCommit` + Canal 失效，不再在热路径回查 MySQL。
2. **隐患 2：单机 `BitMapBloomUtil` 集群失效 + 并发无锁读（[BitMapBloomUtil.java:L11-25](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/BitMapBloomUtil.java#L11-L25)）**
   - **现象**：布隆过滤器是 JVM 静态内存对象，且 `add()` 有 `synchronized` 但 `contains()` 无锁。
   - **风险**：多机集群部署时，机器 A 投稿只写了 A 的本地内存，请求路由到机器 B 会把合法新视频误判为“不存在”；此外布隆过滤器**不支持删除**，已删除的视频仍会穿过布隆。
   - **生产改进**：改为 **Redisson 分布式布隆过滤器（`RBloomFilter`）** 或 RedisBloom，所有实例共享同一份位图；配合定时重建过滤已删数据。
3. **隐患 3：`UserServiceImpl.register()` 里 `@Transactional` 包裹 `synchronized`（[UserServiceImpl.java:L135, L415-445](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L135)）**
   - **现象**：外层方法标了 `@Transactional`，内层 `saveUserAndGenerateToken()` 才加 `synchronized (account.intern())`，且 `business-schema.sql` 中 `user.email` 没有 `UNIQUE KEY`。
   - **风险**：① **锁在事务提交前就释放了**！线程 A 退出 `synchronized` 但还没 `COMMIT` 时，线程 B 进来查库仍看不到 A 插入的行，造成重复注册；② 集群部署下本地 JVM 锁完全失效；③ 字符串常量池 `intern()` 在恶意随机海量邮箱攻击下有常量池膨胀风险。
   - **生产改进**：给 `user.email` 建数据库 **`UNIQUE KEY`** 做最终兜底；并发锁改为 **Redisson 分布式锁并提到 `@Transactional` 事务之外**（先加锁 → 开启编程式事务提交 → 释放锁）。
4. **隐患 4：JWT 与 Redis 过期时间单位错配且数值极大（[JWTConstant.java:L4](../../EchoFrame/src/main/java/com/orangecode/tianmu/constants/JWTConstant.java#L4)、[JwtUtil.java:L19](../../EchoFrame/src/main/java/com/orangecode/tianmu/utils/JwtUtil.java#L19)、[UserServiceImpl.java:L198](../../EchoFrame/src/main/java/com/orangecode/tianmu/service/impl/UserServiceImpl.java#L198)）**
   - **现象**：`JWT_TIME_OUT = 500000L`，但 `JwtUtil` 用的是 `Duration.ofHours(500000)`（~57 年），而 `UserServiceImpl` 存 Redis 用的是 `TimeUnit.DAYS`（~1,369 年）！
   - **生产改进**：改为双令牌方案——短效 Access Token（15~30 分钟）+ 长效 Refresh Token（7~30 天，存 Redis 支持滑动续期与主动吊销）。

---

## 2.6 EF-5 验收自测题（L2 → L4 必过关）

1. **[L2 基础追踪]**：JWT 仍在有效期内，但用户在新设备重新登录刷新了 Redis 里的 Token。旧设备发来请求时，代码精确执行到哪个文件的哪一行停止？客户端收到什么状态码与响应？
2. **[L3 并发与事务]**：结合场景 A 和场景 B，脱稿讲清“同一视频并发三连”和“跨视频抢最后 1 枚硬币”分别靠什么机制兜底，以及为什么 `@Transactional` 要显式写 `rollbackFor = Exception.class`？
3. **[L4 故障与扩展]**：
   - 追问 1：如果在同类里 `publicVideoDetail()` 通过 `this.tripleAction()` 调用，事务还生效吗？底层 Spring AOP 代理原理是什么？
   - 追问 2：如果产品要求支持“手机 + 网页 + iPad 同时在线，最多 3 台设备，改密码时全部踢下线”，你会如何改造 `SessionAuthentication` 的 Redis 数据结构？
   - 追问 3：创作者刚改完视频标题，`CreatorWorkspace` 的 `afterCommit` 删 Redis 缓存恰好因为网络闪断失败了，接下来用户访问 `videoDetail()` 会看到旧标题吗？为什么？
