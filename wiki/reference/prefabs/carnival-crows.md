---
title: "良羽鸦与小乌鸦（carnival_host／carnival_crowkid）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "鸦年华的良羽鸦由地表活动组件生成。该个体首次售出树苗、首次收到广场登记通知或成功响应鸣铃时，开放摊位套装、代币和小游戏套装。小乌鸦由活动广场生成，可收爆米花（corn_cooked）或玉米泥（carnivalfood_corntea）并投出奖票和代币，两种居民另有观赛投奖票路径。"
aliases: ["carnival_host", "carnival_crowkid", "良羽鸦", "小乌鸦", "鸦年华居民", "良羽鸦商店", "鸣响召唤良羽鸦", "小乌鸦投喂", "小乌鸦观赛奖励"]
tags: [prefab, creature, ai, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_host.lua", "prefabs/carnival_crowkid.lua", "prefabs/forest.lua", "prefabs/world.lua", "gamelogic.lua", "components/carnivalevent.lua", "prefabs/carnival_plaza.lua", "components/childspawner.lua", "components/knownlocations.lua", "components/prototyper.lua", "components/builder.lua", "components/named.lua", "entityscript.lua", "components/trader.lua", "components/timer.lua", "components/minigame.lua", "components/minigame_spectator.lua", "brains/carnival_hostbrain.lua", "brains/carnival_crowkidbrain.lua", "stategraphs/SGcarnival_host.lua", "stategraphs/SGcarnival_crowkid.lua", "standardcomponents.lua", "recipes.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "components/playerspawner.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 良羽鸦与小乌鸦（carnival_host／carnival_crowkid）

## 快速判断

- 良羽鸦经营鸦年华商店，初始卖鸦年华树苗，扩货后供应代币和设施套装。奖票兑换由 [[reference/prefabs/carnival-prizebooth|奖品摊位]] 提供。小乌鸦住在 [[reference/prefabs/carnival-plaza|鸦年华广场]]，可收爆米花（`corn_cooked`）或玉米泥（`carnivalfood_corntea`）并投出奖票和代币。[爆米花简中名](../../../raw/current/scripts/languages/chinese_s.po#L344445-L344447) [玉米泥简中名](../../../raw/current/scripts/languages/chinese_s.po#L343000-L343002) [商店配方](../../../raw/current/scripts/recipes.lua#L1197-L1233) [投喂](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L23-L40)
- 查居民何时出现，先看 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]，再看[活动启用与生成](#活动启用与生成)。查树苗售出、良羽鸦首次收到广场登记通知和鸣铃的差异，见[良羽鸦开店与鸣铃](#良羽鸦开店与鸣铃)。
- 投喂会消耗食物并启动各个体的收礼冷却。观赛奖票另由小游戏结束阶段触发，结算点和条件见[观赛投奖票](#观赛投奖票)。[投喂回调](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L29-L40) [小乌鸦观赛](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L212)
- 生成、交易、Brain 与 SG 都在主模拟端接线。两个客户端副本均保留角色表现和 `talker`。[良羽鸦构造](../../../raw/current/scripts/prefabs/carnival_host.lua#L142-L214) [小乌鸦构造](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L68-L151)

## 注册与构造

| 注册名／变体 | 工厂与端分界 | 差异与证据 |
|---|---|---|
| `carnival_host`（良羽鸦） | `Prefab("carnival_host", fn, assets, prefabs)`。公共端创建联机角色实体，配置 `talker`、`character`、`prototyper` 与小地图图标。主模拟挂商店、已知地点、掉落、检视、闹鬼反应、Brain 与 SG | 动画 bank／build 为 `carnival_host`。[注册](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L219) [角色初始化](../../../raw/current/scripts/prefabs/carnival_host.lua#L142-L210) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L343310-L343312) |
| `carnival_crowkid`（小乌鸦） | `Prefab("carnival_crowkid", fn, assets, prefabs)`。公共端创建联机角色实体，配置 `talker`、`character`、`_named`、`NOBLOCK` 与 `trader`。主模拟挂个体命名、投喂、定时器、移动、食性、助燃、检视、闹鬼反应、Brain 与 SG | `crow_kids` 动画加 `crow_kids2` override build，主模拟抽 1～3 的围巾造型。简中 prefab 名为「小乌鸦」，实例由 `named` 从 `STRINGS.CROWNAMES` 随机取名并同步个体名，显示路径可读该名字。[注册](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L142-L156) [构造](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L77-L138) [围巾](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L15-L21) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L343295-L343297) [命名](../../../raw/current/scripts/components/named.lua#L9-L20) [显示名](../../../raw/current/scripts/entityscript.lua#L687-L692) |

## 活动启用与生成

1. **良羽鸦。** 地表世界的 `master_postinit` 挂 `carnivalevent`。世界装配结束后，`TheWorld:PostInit()` 调到组件 `OnPostInit`，当前没有登记宿主时尝试 `SpawnCarnivalHost(nil, true)`。该函数先判 `IsSpecialEventActive(SPECIAL_EVENTS.CARNIVAL)`。新生成的良羽鸦若没有 `home`，以 `playerspawner:GetAnySpawnPoint()` 的结果为基准。没有可选的玩家出生点时，选择器返回世界坐标 `(0, 0, 0)`。组件依次试找距基准 12、6 格的可通行偏移，两次都失败才直接用基准，最终点记为 `home`。旧档按 GUID 找到旧宿主后，经同一个活动门禁接回。宿主移除后清引用并经同一门禁尝试补生。装配时创建的新宿主从地面开始，移除后补生走 `glide`。[地表主模拟初始化](../../../raw/current/scripts/prefabs/forest.lua#L642) [组件挂载](../../../raw/current/scripts/prefabs/forest.lua#L696) [世界装配](../../../raw/current/scripts/gamelogic.lua#L958-L959) [组件回调](../../../raw/current/scripts/prefabs/world.lua#L335-L345) [出生点入口](../../../raw/current/scripts/components/playerspawner.lua#L302) [出生点回退](../../../raw/current/scripts/components/playerspawner.lua#L44-L48) [距离参数](../../../raw/current/scripts/components/carnivalevent.lua#L16-L17) [生成与补生](../../../raw/current/scripts/components/carnivalevent.lua#L38-L75) [装配与存档接回](../../../raw/current/scripts/components/carnivalevent.lua#L114-L145)
2. **小乌鸦。** 广场在活动已开启且世界已有 `carnivalevent` 时挂 `childspawner`。本体设 `childname = "carnival_crowkid"`，出生点选可通行落点、禁船，出生高度 30，回调令其 `glide`。生成前 `IsSafeToSpawnCrowKid` 拒绝月雹及 10 格内符合标签筛选的敌对实体。组件成功 `SpawnPrefab` 后先调用出生回调，再由 `TakeOwnership` 给个体挂 `homeseeker` 并指向广场。广场装饰等级对应上限 1／2／4，缩额可标记个体飞离并派发 `detachchild`。[广场接线](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L428) [出生守卫和滑行](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L19-L29) [生成门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L727) [生成](../../../raw/current/scripts/components/childspawner.lua#L532-L575) [收养](../../../raw/current/scripts/components/childspawner.lua#L457-L474) [扣容量和登记](../../../raw/current/scripts/components/childspawner.lua#L615-L630) [缩额](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L138-L165)
3. **活动外构造。** 良羽鸦安排 0 延时移除。小乌鸦在构造时置 `ShouldFlyAway`，之后由 Brain 在可选行动的阶段走 `GOHOME` → `flyaway`，该状态进入即设 `persists = false`，第 2 秒移除。缺失 `homeseeker`、月雹及满足 Brain 条件的近处敌人也可置飞离标记。已有个体的活动检查发生在构造阶段，投喂回调自身按收礼条件处理。[良羽鸦端](../../../raw/current/scripts/prefabs/carnival_host.lua#L200-L214) [小乌鸦端](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L103-L115) [离开选择](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L38-L58) [行动优先级](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L261-L273) [飞离状态](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L245-L270)

## 良羽鸦开店与鸣铃

- **货架。** `prototyper` 初始用 `CARNIVAL_HOSTSHOP_WANDER`（科技值 1），可用 1 金块＋3 种子购买树苗。切换 `CARNIVAL_HOSTSHOP_PLAZA` 后科技值为 3，新增奖品摊位套装与小游戏套装（各 1 金块＋3 种子）、单枚代币（1 种子）、三枚代币（1 金块，产品仍是 `carnival_gametoken`）。配方以 `nounlock` 走当前制作站获取路径，货架随良羽鸦自己的状态切换，广场装饰等级负责场地效果及小乌鸦上限。[店铺初始化](../../../raw/current/scripts/prefabs/carnival_host.lua#L181-L192) [科技树](../../../raw/current/scripts/tuning.lua#L1387-L1393) [科技需求](../../../raw/current/scripts/constants.lua#L1286-L1287) [配方](../../../raw/current/scripts/recipes.lua#L1220-L1233) [广场等级消费](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L138-L166)
- **售出树苗。** 材料等条件通过后，菜单购买的制作完成回调激活当前有效制作站，良羽鸦的 `onactivate` 见到 `carnival_plaza_kit` 就在第一次置 `hassold_plaza`，换成科技值 3 并切换台词。购买奖品摊位套装则记录 `hassold_prizebooth`。[菜单制作](../../../raw/current/scripts/components/builder.lua#L1041-L1088) [激活当前站](../../../raw/current/scripts/components/builder.lua#L68-L74) [转给站回调](../../../raw/current/scripts/components/prototyper.lua#L80-L87) [良羽鸦回调](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L34) [配方分支](../../../raw/current/scripts/prefabs/carnival_host.lua#L54-L66)
- **良羽鸦首次收到广场登记。** 每次 `RegisterPlaza` 都推 `ms_carnivalplazabuilt`，满足登记条件的广场在读档重建时也会安排登记。仍在监听的良羽鸦首次收到通知时，先置 `hassold_plaza`／`hasbeento_plaza` 并扩货，再撤掉监听，最后尝试召唤。即使召唤因 `HOSTBUSY` 被拒，标记、货架和监听状态仍保留已写入的结果。三项标记随 prefab 存档，`hassold_plaza` 恢复货架、`hasbeento_plaza` 恢复监听注销，已知地点由 `knownlocations` 另存。[广场构造登记](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L412) [登记事件](../../../raw/current/scripts/components/carnivalevent.lua#L87-L90) [召唤门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L74-L106) [监听、标记与读写](../../../raw/current/scripts/prefabs/carnival_host.lua#L108-L133) [已知地点存取](../../../raw/current/scripts/components/knownlocations.lua#L49-L58)
- **广场鸣铃。** 广场 `OnActivate` 先挡下已砍倒的状态，通过后播铃，再经活动组件转给当前良羽鸦。目标须有 `carnival_plaza` 标签，良羽鸦有冷却、`busy` 标签或处于 SG `flight` 时给出 `HOSTBUSY`。通过时扩货、更新 `home` 并起 15 秒冷却。`inst:IsAsleep()` 取引擎 `inst.entity:IsAwake()` 的反值，实体休眠时直接进 `glide`，实体活动时先 `flyaway`，1 秒后接 `glide`。良羽鸦进 `glide` 会移到 `home` 附近高度 30 再降落。下次召唤同一个广场也按上述门禁判断。[铃声入口](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L271-L285) [组件转接](../../../raw/current/scripts/components/carnivalevent.lua#L106-L112) [召唤门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L68-L106) [实体休眠](../../../raw/current/scripts/entityscript.lua#L1498-L1500) [滑行与降落](../../../raw/current/scripts/stategraphs/SGcarnival_host.lua#L44-L110)

## 小乌鸦投喂与观赛

### 投喂与回礼

`trader` 先过 `AbleToAccept`（如 SG `busy` 会拦），再查 `has_snack == nil` 且物品为 `corn_cooked`（爆米花）或 `carnivalfood_corntea`（[[reference/prefabs/carnival-food|玉米泥]]）。小乌鸦把 `deleteitemonaccept` 设为 `false`，由回调记下食物 prefab、按当前剩余保鲜时间的一半启动 `has_snack` 定时器（无 `perishable` 组件时回落一个标准日），切入 `give_reward` 后删除食物。定时器到期清掉 `has_snack`，组件自行保存剩余时间，prefab 另存食物名和围巾造型。[交易先后](../../../raw/current/scripts/components/trader.lua#L103-L153) [收礼及存取](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L23-L64) [设置](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L126-L151) [定时器存取](../../../raw/current/scripts/components/timer.lua#L122-L142)

`give_reward` 进入后设 0.4 秒超时，超时和退出都调用 `DropRewards`，以这一次状态的 `rewards_given` 防止重复。奖励在小乌鸦处生成，是一叠 `3 + ceil(5 × math.random())` 张奖票和 1 枚代币，再调用 `LaunchAt` 抛出。[回礼状态](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L297-L330) [生成与抛出](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L16-L38)

### 观赛投奖票

小游戏脉冲会把范围内合格的 `character` 挂成 `minigame_spectator`，小游戏移除或发出 `ms_minigamedeactivated` 时清理。两个 Brain 都在 `gametype == "carnivalgame"` 且进入 Outro 时尝试投奖票，延时真正执行时再取当前观赛游戏，仍存在才生成和抛出。[招募](../../../raw/current/scripts/components/minigame.lua#L74-L101) [观赛绑定和清理](../../../raw/current/scripts/components/minigame_spectator.lua#L8-L32) [良羽鸦观赛入口](../../../raw/current/scripts/brains/carnival_hostbrain.lua#L100-L118) [小乌鸦观赛入口](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L221-L240)

| 居民 | 观赛奖票安排 |
|---|---|
| 良羽鸦 | 按 `ceil(_minigame_score / 5)` 排多次投票，每次生成 1 张；非正分数没有投奖票任务。[结算](../../../raw/current/scripts/brains/carnival_hostbrain.lua#L66-L83) |
| 小乌鸦 | 分数达到游戏指定的 `_spectator_rewards_score`（默认 16）时安排投 1 张。低于门槛且分数大于 5 时走受参赛范围内玩家幸运影响的概率判定，基础值 0.25。Outro 的输赢表现另读 `_good_score_value`（默认 6）。[结算和幸运取值](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L213) [基础概率](../../../raw/current/scripts/tuning.lua#L9375) |

## 关联机制导航

| 类型／对象 | 本页居民如何使用 | 生效条件及入口 |
|---|---|---|
| `talker`、`inspectable`、`locomotor`、`hauntable` | 两者用 [[reference/components/talker|talker]] 报台词，[[reference/components/inspectable|inspectable]] 提供检视，[[reference/components/locomotor|locomotor]] 接 SG／Brain 移动，并经 `MakeHauntablePanic` 挂闹鬼反应 | `talker` 在端分界前，其余在主模拟。良羽鸦受制作站开关驱动，小乌鸦会按广场等级和零食状态选台词。[良羽鸦组件](../../../raw/current/scripts/prefabs/carnival_host.lua#L160-L206) [小乌鸦组件](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L89-L148) [闹鬼 helper](../../../raw/current/scripts/standardcomponents.lua#L1237-L1253) [小乌鸦台词](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L60-L78) |
| `knownlocations`、`carnivalevent`、`childspawner`、`homeseeker` | [[reference/components/knownlocations|knownlocations]] 保存地点。地表由 [[reference/components/carnivalevent|carnivalevent]] 登记良羽鸦与广场，广场用 [[reference/components/childspawner|childspawner]] 创建小乌鸦并给它挂 `homeseeker` | 主模拟，见[活动启用与生成](#活动启用与生成)。[良羽鸦出生点](../../../raw/current/scripts/components/carnivalevent.lua#L55-L74) [孩子归属](../../../raw/current/scripts/components/childspawner.lua#L457-L474) |
| `prototyper`、`lootdropper` | 良羽鸦挂 [[reference/components/prototyper|prototyper]] 下单、切货架和台词，另挂 [[reference/components/lootdropper|lootdropper]] | 主模拟，商店开关由 `onturnon`／`onturnoff` 接线。已核验的观赛奖励由 Brain 直接生成。[站回调](../../../raw/current/scripts/prefabs/carnival_host.lua#L37-L66) [构造](../../../raw/current/scripts/prefabs/carnival_host.lua#L183-L198) [观赛奖励](../../../raw/current/scripts/brains/carnival_hostbrain.lua#L66-L83) |
| `named`、`eater`、`trader`、`fueler`、`timer` | 小乌鸦用 [[reference/components/named|named]] 和同名 replica 设置随机实例名，[[reference/components/eater|eater]] 设置 `VEGGIE`／`RAW` 食性，[[reference/components/trader|trader]] 和 [[reference/components/timer|timer]] 管收礼和冷却，[[reference/components/fueler|fueler]] 设置 `SMALL_FUEL` | 主模拟。Brain 非观赛时可选择用 `ADDFUEL` 添营火，或用 `ACTIVATE` 操作带 `inactive`／`carnivaldecor` 标签的装饰，例如 [[reference/prefabs/carnival-cannons|鸦年华礼炮]]。[组件](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L109-L148) [行为选择](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L82-L119) |
| Brain／StateGraph 与 `minigame_spectator` | 良羽鸦的 Brain 安排商店、漫游与观赛。小乌鸦的 Brain 安排离开、观赛、装饰互动与漫游。动态组件 [[reference/components/minigame_spectator|minigame_spectator]] 提供观看目标 | 主模拟。良羽鸦 `flyaway` 之后接滑翔，小乌鸦 `flyaway` 之后移除。[良羽鸦 Brain](../../../raw/current/scripts/brains/carnival_hostbrain.lua#L139-L153) [良羽鸦 SG](../../../raw/current/scripts/stategraphs/SGcarnival_host.lua#L44-L98) [小乌鸦 Brain](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L261-L294) [小乌鸦 SG](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L245-L270) |

## 验证记录

- 源码审阅覆盖两个居民的注册、简中名称和实例名、主模拟接线、活动生成与出生点回退、旧宿主接回、广场登记与商店扩货、鸣铃后的实体休眠分支、飞离、投喂冷却及两条观赛投奖票回调。版本为 Steam buildid 26797476。
- 核验止于上述调用与门禁，未覆盖联机运行时的补生与读档时序、行为树每轮的奖励任务次数、外观和奖励落点。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与小游戏]]。
