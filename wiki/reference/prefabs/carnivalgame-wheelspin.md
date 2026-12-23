---
title: "布谷鸟转盘（carnivalgame_wheelspin_station）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版嘉年华小游戏部署包：投 carnival_gametoken 启动双指针转盘，双层指针减速落格按 8 格奖值抽分，结束按分逐张发 carnival_prizeticket。"
aliases: ["carnivalgame_wheelspin_station", "carnivalgame_wheelspin_hand_inner", "carnivalgame_wheelspin_hand_outer", "carnivalgame_wheelspin_kit", "carnivalgame_wheelspin_kit_placer", "布谷鸟转盘", "转盘小游戏"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_wheelspin.lua", "prefabs/carnivalgame_common.lua", "brains/carnival_crowkidbrain.lua", "recipes.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 布谷鸟转盘（carnivalgame_wheelspin_station）

## 快速判断

- 职责与适用：由 `carnivalgame_common.lua` 的 `CarnivalStationFn` 构建的转盘中奖小游戏主机（`structure`／`carnivalgame_part`）；转盘不是独立刷出的实体，而是站台动画 + 两个独立 Prefab 指针（非专用端 `SpawnPrefab`，经 `SetParent` 挂成台体的本地非联网子实体，`FollowSymbol("spinner_root")` 跟骨骼）+ netvar 驱动的客户端缓动。[carnivalgame_wheelspin.lua:373-375](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L373-L375) [carnivalgame_wheelspin.lua:316-334](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L316-L334)
- 优先使用：抽取与奖励见[转盘抽取与结算](#转盘抽取与结算)；部署包、门禁与返还复用 [[reference/prefabs/carnivalgame-puckdrop#部署包共同口径]]，本页差异见[注册与构造](#注册与构造)。
- 重要副作用：双层指针各自按随机 `end_angle` 累加抽分值到 `_minigame_score`，开奖逐张发 `carnival_prizeticket` 并随机开炮；首格为 14 分大奖格。[carnivalgame_wheelspin.lua:24](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L24) [carnivalgame_wheelspin.lua:130-150](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L130-L150)
- 修改边界：抽分值由 `prizes` 表与 `calc_score` 的分格算法决定；台体不可燃、套装不堆叠（[共同口径](carnivalgame-puckdrop.md#部署包共同口径)）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_wheelspin_station` | `station_fn` → `CarnivalStationFn(station_common_postinit, station_master_postinit)` | 小游戏主机；无 `SetStateGraph`，动画由站台自身播放并由 netvar 驱动客户端；`_camerafocus_dist_min/max=nil` 不启用相机聚焦。[carnivalgame_wheelspin.lua:441](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L441) [carnivalgame_wheelspin.lua:297-338](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L297-L338) |
| `carnivalgame_wheelspin_hand_inner` | `hand_inner_fn`：`spin` 动画、`SetFinalOffset(1)`、`DeltaTimeMultiplier=MAX_SPIN_SPEED(10)`，初始 `Pause()`，`persists=false` | 内圈指针，非专用服端由站台生成并 `FollowSymbol("spinner_root")`；随 `_hand_inner_state.end_angle` 缓动。[carnivalgame_wheelspin.lua:442](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L442) [carnivalgame_wheelspin.lua:387-413](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L387-L413) |
| `carnivalgame_wheelspin_hand_outer` | `hand_outer_fn`：`spin2` 动画，其余同内指针 | 外圈指针，独立随机延迟与 `end_angle`。[carnivalgame_wheelspin.lua:443](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L443) [carnivalgame_wheelspin.lua:415-439](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L415-L439) |
| `carnivalgame_wheelspin_kit` | `MakeDeployableKitItem` | 套装，`fuelvalue=TUNING.MED_FUEL`，不堆叠（[共同口径](carnivalgame-puckdrop.md#部署包共同口径)）；部署同落球走 CUSTOM 回调，地图可部署＋地面检查后要求 4.25 内无 `carnivalgame_part`。[carnivalgame_wheelspin.lua:444](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L444) [carnivalgame_wheelspin.lua:377-385](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L377-L385) |
| `carnivalgame_wheelspin_kit_placer` | `MakePlacer`，动画 `placer`，旋转 90 | 预览含地板子实体 `CreateFlooring`。[carnivalgame_wheelspin.lua:445](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L445) |

`station_common_postinit` 建两个 `net_float end_angle` 与一个 `net_bool _game_playing`；非专用服端生成两指针并跟随 `spinner_root` 骨骼，监听三个 dirty 事件驱动客户端表现。[carnivalgame_wheelspin.lua:311-334](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L311-L334)

`TUNING.CARNIVALGAME_WHEELSPIN_ARENA_RADIUS = 6`，围观／参与／观战半径按此 +6／+6／+0／+1／+3 设定；`_turnon_time=0.75`。本页在 `station_master_postinit` 写 `inst.components.minigame._spectator_rewards_score = 15`，这是写在 minigame **组件**上的设置值：当前消费者小乌鸦脑 `OnEndOfGame` 拿到的是**站体实体**，读的是实体字段 `minigame._spectator_rewards_score`（该字段缺失时取 16），并在命中后排 0.5–1 秒延时抛奖票。scripts 下该字段仅三处匹配（本页写入、落球写入、消费者读取），故 15 未被当前消费者读取，原版生效阈值仍是 16；此外还有 `score > 5` 且随机命中参与者幸运概率的独立抛票路径。消费者经实体读 `_minigame_score` 与 `minigame.components.minigame.participator_dist`，可确认其手中的 `minigame` 是站体实体而非组件。[carnivalgame_wheelspin.lua:346-359](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L346-L359) [carnival_crowkidbrain.lua:182-213](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L213) [tuning.lua:5986-5987](../../../raw/current/scripts/tuning.lua#L5986-L5987)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：minigame` | 同另两款由 `SetUpMinigameComponent` 装配；`_game_duration=TUNING.CARNIVALGAME_DURATION` | 主模拟 | [[reference/components/minigame]] [carnivalgame_common.lua:222-238](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L222-L238) |
| `Replica／同步：net_float／net_bool` | `_hand_*_state.end_angle`、`_game_playing` 由服务端写、客户端读并缓动指针 | netvar 挂在台体上；指针实体本身非联网，非专用端本地生成并 `SetParent` 为台体子实体 | [carnivalgame_wheelspin.lua:311-314](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L311-L314) [carnivalgame_wheelspin.lua:316-334](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L316-L334) [carnivalgame_wheelspin.lua:285-295](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L285-L295) |
| `API：ScorePoints／ActivateRandomCannon` | 抽分直接写 `_minigame_score`，不走 `ScorePoints`；开炮只在 `spawnticket` | 主模拟 | [carnivalgame_common.lua:185-198](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L198) |
| `关联 Prefab：carnival_prizeticket／carnivalcannon` | 开奖逐张发票并随机点礼炮 | 开奖时序内 | [[reference/prefabs/carnival-tokens]] |
| `资源：carnivalgame_wheelspin_station／_floor` | bank/build 与地板子实体 anim；指针实体复用同一 bank 的 `spin`／`spin2` | 客户端表现 | [carnivalgame_wheelspin.lua:5-20](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L5-L20) |

## 转盘抽取与结算

> 与另两款共用 `carnivalgame_common.lua` 生命周期（`Activate` → `OnActivateGame` → `_turnon_time` 后 `OnStartPlaying` → `UpdateGameFn` → `FlagGameComplete` → `SpawnRewards` → `Deactivate`），详见 [[reference/prefabs/carnivalgame-puckdrop#得分判定与结算]]。本页 `OnUpdateGame` 仅 `RecordExcitement()`。[carnivalgame_wheelspin.lua:168-170](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L168-L170)

1. **启动与超时停转**：`OnStartPlaying` 设 `_game_playing=true`、播双圈旋转循环音，并设 `_inactive_timeout = CARNIVALGAME_WHEELSPIN_INACTIVE_TIMEOUT`(4 秒) 后 `StartSlowdown`。玩家按站台（`station_OnPress`）也调 `StartSlowdown`。[carnivalgame_wheelspin.lua:158-166](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L158-L166) [carnivalgame_wheelspin.lua:242-248](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L242-L248) [tuning.lua:5987](../../../raw/current/scripts/tuning.lua#L5987)
2. **双层抽取**（`StartSlowdown`）：仅当 `_inactive_timeout` 存在时执行；取消该任务后，内外指针各自延迟 `0.75 + random()×1.5` 秒，服务器定时回调里先 `end_angle:set(3 + random())`（即 3~4 圈后停的目标角）再立即把 `calc_score(end_angle)` 累加到 `_minigame_score`，播放减速音、停循环音——**加分发生在写角的同一回调，早于端上动画停格**。随后重算 `minigame_endtime = GetTime() + SLOWDOWN_TIME(3.2) + max(两延迟) + 0.5`。[carnivalgame_wheelspin.lua:122-156](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L122-L156)
3. **分格算法**：`prizes = {14, 1, 4, 2, 6, 2, 4, 1}` 共 8 格。`calc_score` 先取 `angle - floor(angle)` 的小数部分（因 `end_angle = 3+random()`，等价于 `random()`），再按 `cell = floor((angle + 0.5/8) × 8) + 1`，越界回第 1 格。故落在首格（angle ≈ 0 或 ≈ 1）得 14，其余按表取值。[carnivalgame_wheelspin.lua:24-25](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L24-L25) [carnivalgame_wheelspin.lua:108-120](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L108-L120)
4. **客户端缓动**：`end_angle` dirty 时 `client_update_hand` 暂停指针动画，用 `easing.outQuad` 在 `SLOWDOWN_TIME` 内把动画时间从当前推进到 `end_angle × 动画长度`；`_game_playing` 增减则 `Resume`／`Pause` 双指针。[carnivalgame_wheelspin.lua:268-295](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L268-L295)
5. **发奖**：`OnStopPlaying` 返回 0.5 秒延时；`SpawnRewards` 从 0.25 秒起按分每张隔 0.25 秒生成 `carnival_prizeticket`，返回 `0.25 + 0.25×score`；随后 `OnDeactivateGame` 停音、清 `end_angle`、播关台动画。[carnivalgame_wheelspin.lua:172-201](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L172-L201) [carnivalgame_wheelspin.lua:203-232](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L203-L232)

抽分只在 `StartSlowdown` 的两个服务器定时回调里发生，写 `end_angle` 与加 `_minigame_score` 是同一回调的连续两步；「已记分」只说明客户端停格前，某个回调已在服务器把该指针的分累加进 `_minigame_score`。关台走公共 `OnDeactivateMinigame`：它先把 `_minigame_score` 清零、取消 `_minigametask`，再调用子类 `OnDeactivateGame`；子类只取消**尚未执行**的 `slowdown_task` 并把 `end_angle` 归零，并不碰分数。因此目标角回调尚未执行时关台，该指针本轮不计分；即便回调已执行、端上 3.2 秒缓动仍在转，提前关台时分数也已由公共逻辑清零，不能据「已记分」推出票已发或分保持——是否发票仍取决于是否进入开奖 `SpawnRewards`。[carnivalgame_common.lua:122-144](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L122-L144) [carnivalgame_wheelspin.lua:122-156](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L122-L156) [carnivalgame_wheelspin.lua:206-216](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L206-L216) [carnivalgame_wheelspin.lua:189-200](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L189-L200)

## 常见陷阱与限制

- **文件名≠注册名**：文件 `carnivalgame_wheelspin.lua` 不注册 `carnivalgame_wheelspin`；含 station／hand_inner／hand_outer／kit 等注册。[carnivalgame_wheelspin.lua:441-445](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L441-L445)
- **抽分不走 `ScorePoints`**：与落球台相同，`_minigame_score` 由 `calc_score` 直接累加，不触发 `ScorePoints` 内的随机开炮；开炮仅在 `spawnticket`。改计分入口需同步。[carnivalgame_wheelspin.lua:135-149](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L135-L149) [carnivalgame_common.lua:194-198](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L194-L198)
- **激活动词复用遗留**：`GetActivateVerb` 返回 `"WHEELSPIN_STOP"`（同落球台），po 中该键译文为「按」。[carnivalgame_wheelspin.lua:250-252](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L250-L252)
- **双层独立抽取**：内外指针各自 `random()` 延迟与 `end_angle`，一轮最多可累加两次抽分值（含两个 14），`max(两延迟)` 决定重算后的结束时间。[carnivalgame_wheelspin.lua:127-154](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L127-L154)
- **指针是独立 Prefab、台体的本地子实体**：两指针由非专用端 `SpawnPrefab` 生成、`SetParent` 挂到台体并经 `FollowSymbol` 跟随骨骼，`persists=false`，不是联网实体；加分在服务器回调里、早于客户端 3.2 秒缓动，勿按台体自身动画或联网实体处理。[carnivalgame_wheelspin.lua:316-334](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L316-L334) [carnivalgame_wheelspin.lua:387-439](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L387-L439) [carnivalgame_wheelspin.lua:130-150](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L130-L150)

## 验证记录

- 源码审阅：2026-11-18，`steam-buildid:26474873`：核验五注册、共享工厂装配、双层指针同步与缓动、8 格分格算法、抽分与奖励时序、拆除返还与燃烧分族引用主章节。
- 未覆盖项：`easing.outQuad` 曲线与动画帧对应、小乌鸦幸运聚合公式未实测、实际游玩停格分布未逐帧复现；观众奖励字段读写位置已按源码核对（见[注册与构造](#注册与构造)末段）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
