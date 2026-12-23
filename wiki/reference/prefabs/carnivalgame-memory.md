---
title: "篮中蛋（记忆翻牌）小游戏（carnivalgame_memory_station／_card）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华记忆翻牌小游戏站台部署包，含 4 个注册（站体／卡牌／套装／预览）；投 1 枚 carnival_gametoken 启动 30 秒，9 张卡按轮次逐卡播放 hint_good／hint_bad 作记忆提示，玩家用 ACTIVATE 动作（显示键 PICK）翻牌，每张好牌 +1 分并从待翻表移除、本轮全部好牌翻完后延迟 0.5 秒才进下一轮（好牌数 min(5, ceil(轮次/2))，翻错无惩罚）；结束时每分抛 1 张 carnival_prizeticket；站台 HAMMER 3 下或拆解杖按 DeconstructRecipe 返还 1 个同款套装，站体无可燃接线；卡牌 SG 内部注册名误写为 carnivalgame_feedchicks_nest（源码缺陷）。"
aliases: ["carnivalgame_memory_station", "carnivalgame_memory_card", "carnivalgame_memory_kit", "carnivalgame_memory_kit_placer", "篮中蛋", "篮中蛋套装", "蛋篮", "记忆翻牌", "翻牌配对", "嘉年华记忆小游戏"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_memory.lua", "prefabs/carnivalgame_common.lua", "prefabutil.lua", "recipes.lua", "recipe.lua", "prefabs/staff_common.lua", "prefabs/carnival_host.lua", "components/lootdropper.lua", "components/minigame.lua", "components/activatable.lua", "actions.lua", "entityscript.lua", "stategraph.lua", "stategraphs/SGcarnivalgame_memory_card.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 篮中蛋（记忆翻牌）小游戏（carnivalgame_memory_station／_card）

## 快速判断

- 职责与适用：一个文件出 4 个注册——站体（`carnivalgame_memory_station`，`building`）、卡牌（`_card`）、部署包（`_kit`）、放置预览（`_kit_placer`）。站体由 `carnivalgame_common.CarnivalStationFn` 站体工厂装配（六种站体共用此工厂；球场另建实体、只取公共辅助函数）；共用接线见[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|小游戏站体共同口径（喂食小鸡页主章节）]]，本页只记卡牌布局、翻牌配对判定与专属结算。[注册链](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L421-L424)
- 优先使用：查 9 张卡布局、轮次与好牌标记、翻牌判定看[游戏流程](#游戏流程)；查卡牌状态机与 activatable 接线看[关联机制导航](#关联机制导航)；代币与奖票链路读 [[reference/prefabs/carnival-tokens]]。
- 重要副作用：`OnBuilt` 用 `objectspawner` 一次生成 **9 张卡**（CARD_POINTS）；每轮 `shuffleArray` 后按好牌数给前 N 卡打 `isgood` 并推 `carnivalgame_memory_cardstartround`，卡牌 SG 播 `hint_good`／`hint_bad` 作提示。玩家用 **ACTIVATE 动作**（`GetActivateVerb` 提供显示键 **PICK**）翻牌：`ACTIONS.ACTIVATE.fn` 先 `CanActivate` 再 `DoActivate`→`card_OnPick` 推 `carnivalgame_memory_revealcard`，SG 在 10／20 帧通知结算。每张好牌 +1 分并从 `_picked_cards` 移除，**本轮全部好牌翻完（表空）后**才由 `DoEndOfRound` 延迟 0.5 秒进下一轮；坏牌可翻一次、消耗该卡当轮激活机会，分数与是否提前结束不变（`FlagGameComplete()` 被注释）。每轮好牌数 `min(5, ceil(_round_num/2))` 随轮次增长。[卡牌布局](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L23-L37)、[轮次](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L134-L156)、[翻牌](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L236-L253)、[ACTIVATE 执行](../../../raw/current/scripts/actions.lua#L3096-L3114)
- 修改边界：站体共用工厂的 30 秒时长、代币门禁、拆除返还与套装可燃口径同[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|喂食小游戏页]]；**开台 `_turnon_time` 本机覆写为 1 秒**（工厂默认 1.5 秒，见共同口径）。本页专属观战半径 `CARNIVALGAME_MEMORY_ARENA_RADIUS`＝6、套装燃料 `TUNING.LARGE_FUEL`＝**180 秒**（seg_time 30 × 6）、翻牌关台发奖延时 1 秒。卡牌 SG 文件末行把内部注册名误写成 `carnivalgame_feedchicks_nest`，影响模组的 SG PostInit 钩子与调试显示，但不影响卡牌按文件名装载。[开台覆写](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L285)、[半径](../../../raw/current/scripts/tuning.lua#L5977)、[燃料](../../../raw/current/scripts/tuning.lua#L1687)、[SG 缺陷](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L199)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_memory_station`（站体，`building`） | `station_fn` → `CARNIVALGAME_COMMON.CarnivalStationFn(station_common_postinit, station_master_postinit)`；专属 common 侧设 bank/build、`idle_off`、非专用端建地面件；专属 master 侧设 minigame 距离、`_turnon_time=1`、`objectspawner`（`onnewobjectfn = NewObject`）、挂 8 个游戏回调、听 `onbuilt` | 类别 `building`；`_turnon_time` 覆写为 **1 秒**（工厂默认 1.5 秒，喂食／赶鸡沿用该默认值），即开台到可玩更快；`OnBuilt` 按 rot 旋转生成 9 卡、播 `place→idle_off`。[构造](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L261-L299)、[覆写](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L285)、[建成](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L93-L112) |
| `carnivalgame_memory_card`（卡牌） | `cardfn`：memory_card bank/build、`off` 起播、`MakeSnowCoveredPristine`、`SetPhysicsRadiusOverride(0.5)`、tag `birdblocker`／`scarytoprey`／`carnivalgame_part`、`GetActivateVerb="PICK"`（ACTIVATE 的显示键）、`displaynamefn` 按动画在 `CARNIVALGAME_MEMORY_CARD_OFF`（活板门）／`_CARD`（蛋篮）间切换；主模拟 `_shouldturnoff=true`＋`inspectable`（getstatus `PLAYING`）＋`activatable`（`OnActivate=card_OnPick`、`quickaction=true`、`inactive=false`）＋`MakeSnowCovered`＋`SetStateGraph("SGcarnivalgame_memory_card")` | 卡牌可翻由 `activatable` 控制，实际动作是 ACTIVATE（`PICK` 只是显示键）；`card_OnPick` 只推 `carnivalgame_memory_revealcard` 并返回 true。[构造](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L373-L418)、[显示键](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L365-L367)、[翻牌回调](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L356-L359) |
| `carnivalgame_memory_kit`（套装，`item`） | `MakeDeployableKitItem(..., "carnivalgame_memory_station", ..., "kit_item", kit_assets, {size="med", scale=0.77}, nil, {fuelvalue=TUNING.LARGE_FUEL}, deployable_data)` | 部署目标为站体；落水漂浮；`fuel`＝180 秒；`stack_size` 未传→不堆叠；`DEPLOYMODE.CUSTOM` 门禁对 9 个卡位逐点检查地面＋4 格内无 `carnivalgame_part`，中心亦须 4 格净空。[注册](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L423)、[门禁](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L305-L322) |
| `carnivalgame_memory_kit_placer`（预览） | `MakePlacer(..., "idle_off", nil,nil,nil,nil, 90, nil, placerdecor, 2)` | `fixedcameraoffset=90`、`offset=2`；`placerdecor` 在 9 个 `CARD_POINTS` 上各挂一个非联网 `off` 卡预览＋地面预览，均 `LinkEntity`。[预览](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L324-L353)、[注册](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L424) |

**注册名核验**：文件名 `carnivalgame_memory.lua` 没有 `carnivalgame_memory` 注册；首个 `Prefab(...)` 实参为 `carnivalgame_memory_card`，其后 `_station`，再由工厂追加 `_kit`／`_kit_placer`。[逐字注册](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L421-L424)

简中名经 `.po` 精确键核验：`CARNIVALGAME_MEMORY_STATION`＝篮中蛋、`_CARD`＝蛋篮、`_CARD_OFF`＝活板门、`_KIT`＝篮中蛋套装。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343220-L343237)

## 游戏流程

### 卡牌生成与轮次

- 建成：`OnBuilt` 按 `data.rot` 设朝向，在 9 个 `CARD_POINTS` 上用 `objectspawner:SpawnObject("carnivalgame_memory_card")` 生成卡（(0,5)、(±3,1.5)、(±3,4.5)、(±1.5,3)、(±4.5,3)），每卡 `sg:GoToState("place")`；站体播 `place→idle_off` 并同步地面动画。[布局](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L23-L37)、[建成](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L93-L112)
- 开台：`OnActivateGame` 清掉上一局的 `carnivalgame_ms_number` 符号覆盖、26 帧后开 `loop` 音、`_picked_cards={}`，每卡延迟 0–0.5 秒推 `carnivalgame_turnon`、`_shouldturnoff=false`、`activatable.inactive=false`。[开台](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L118-L132)
- 轮次：`OnStartPlaying` 置 `_round_num=0`、`DoNextRound`。每轮 `_round_num+1`→`shuffleArray` 所有卡→`num_cards_to_pick = min(5, ceil(_round_num/2))`；大于 1 时播 `on_beginround→idle_on`、用 `OverrideSymbol("carnivalgame_ms_number", ..., "carnivalgame_ms_number"..num)` 显示本轮好牌数、播 `begin_round` 音；前 N 张登记进 `_picked_cards`，逐卡推 `carnivalgame_memory_cardstartround {isgood = i<=N}`，并把该卡 `activatable.inactive=true`（允许翻牌）。[轮次](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L134-L156)、[开局](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L170-L175)

### 翻牌配对判定与结算

- 提示：卡牌 SG 收 `carnivalgame_memory_cardstartround`，若 `_shouldturnoff` 为假则把 `isgood` 存入 `sg.mem.isgood`，转 `hint_good`／`hint_bad`（各播对应动画与音效，`animover`→`idle_on`）。[SG 提示](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L6-L11)、[状态](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L90-L122)
- 翻牌：玩家用 **ACTIVATE** 动作（UI 显示键 `PICK`）→ `ACTIONS.ACTIVATE.fn` 对目标先 `CanActivate`（`inactive=true` 才允许）再 `DoActivate`（先把 `inactive` 写回 `false`，再调 `card_OnPick`），推 `carnivalgame_memory_revealcard`；SG 据 `sg.mem.isgood` 转 `reveal_good`／`reveal_bad`，分别在 **10 帧／20 帧**推 `carnivalgame_memory_cardrevealed` 通知站体结算。[ACTIVATE 执行](../../../raw/current/scripts/actions.lua#L3096-L3114)、[组件](../../../raw/current/scripts/components/activatable.lua#L48-L68)、[显示键](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L365-L367)、[揭牌帧](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L125-L182)
- 判定：站体 `NewObject` 的 `on_card_picked`——该卡在 `_picked_cards` 中则删除、调 `ScorePoints`（**每张好牌 +1 分**并联动礼炮）并调 `DoEndOfRound`；**不在则无惩罚**（`FlagGameComplete()` 与 `-- game over` 均被注释，翻错只走 reveal_bad 动画，不扣分也不提前结束）。[判定](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L236-L253)
- 进轮：`DoEndOfRound` **先检查 `_picked_cards` 是否为空**，非空就直接返回——所以达到两张好牌的轮次只翻一张不会推进；表空后才对全卡推 `carnivalgame_endofround`（SG 转 `reveal_*_pst`→`idle_on`），并设 0.5 秒 `_round_delay` 再 `DoNextRound`。[进轮门槛](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L158-L168)、[SG 收尾](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L140-L141)
- 收尾与发奖：30 秒到点 `OnStopPlaying` 播 `spawn_rewards`、停 `loop`、清 `_picked_cards`、全卡 `_shouldturnoff=true` 且 `activatable.inactive=false`、0–0.25 秒推 turnoff，返回 **1 秒**延时；`SpawnRewards` 按分每 0.25 秒抛 1 张 `carnival_prizeticket`、播 `spawn_rewards` 与 `rewards_loop`，返回 `0.25×score`；`OnDeactivateGame` 播 `turn_off`、停 `rewards_loop`、播 endbell、全卡 `sg:GoToState("idle_off")`。[收尾](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L200-L218)、[发奖](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L189-L198)、[关台](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L220-L234)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 共享工厂：`carnivalgame_common.CarnivalStationFn` | 站体构造、计时／发奖／关台／拆除全走工厂；`_turnon_time` 覆写 1 秒 | 六种站体、主模拟；球场不用本工厂 | [[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径]]；[工厂](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L251-L313) |
| 组件：`objectspawner` | `OnBuilt` 生成 9 卡、`NewObject` 注册翻牌监听 | 主模拟 | [注册](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L280-L281)、[生成](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L98-L103) |
| 组件：`activatable` | 卡牌挂，`OnActivate=card_OnPick`、`quickaction=true`；ACTIVATE 动作先 CanActivate 再 DoActivate（写回 `inactive=false`），`inactive` 语义反直觉（见陷阱） | 卡牌、主模拟 | [挂接](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L407-L411)、[组件](../../../raw/current/scripts/components/activatable.lua#L48-L68)、[ACTIVATE](../../../raw/current/scripts/actions.lua#L3096-L3114) |
| SG：`SGcarnivalgame_memory_card` | `place／idle_off／turn_on／idle_on／hint_good／hint_bad／reveal_good(10 帧)／reveal_bad(20 帧)／reveal_*_pst／turn_off`；内部注册名误写（见陷阱） | 卡牌、主模拟；默认 `idle_off` | [SG 定义](../../../raw/current/scripts/stategraphs/SGcarnivalgame_memory_card.lua#L1-L199)、[安装](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L415) |
| API：`OverrideSymbol("carnivalgame_ms_number", ...)` | 好牌数 >1 时站体在动画上覆盖数字，显示本轮要记的牌数 | 站体动画、主模拟 | [覆盖](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L144)、[清除](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L120) |
| 关联 Prefab：`carnival_prizeticket`／`carnivalcannon` | 每分抛 1 张奖票；每次得分随机联动 12 格内一门待发礼炮 | 发奖／计分、主模拟 | [奖票](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L184-L187) |
| 资源：`anim/carnivalgame_memory_{card,station,floor}.zip` | bank/build 同名；卡／站体／地面各一份 | 原版资源 | [assets](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L4-L9) |

## 常见陷阱与限制

- **误区：文件名即注册名**——`carnivalgame_memory.lua` 首参是 `_card`，无 `carnivalgame_memory`（[注册](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L421-L424)）。
- **边界：`activatable.inactive` 语义反直觉**——`CanActivate` 直接把 `inactive` 当 success 返回，故 `inactive=true` 才**允许**翻牌、`false` 禁止；`DoActivate` 在回调前把它写回 `false`，所以每张卡每轮只翻一次，直到 `DoNextRound` 重新置 `true`。开台／关台阶段置 `false` 正是为了锁住翻牌（[组件](../../../raw/current/scripts/components/activatable.lua#L48-L68)、[轮次置位](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L154)、[关台锁](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L213)）。
- **边界：翻错牌无惩罚但会消耗机会**——`on_card_picked` 的 else 分支（非好牌）里 `FlagGameComplete()` 与结束逻辑均被注释，翻错只播 `reveal_bad` 动画，不扣分也不提前结束；但 `ACTIONS.ACTIVATE.fn` 的 `DoActivate` 已把该卡 `inactive` 写回 `false`，故坏牌同样消耗该卡当轮的激活机会，不能据此提前进轮（[判定](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L245-L246)、[ACTIVATE](../../../raw/current/scripts/actions.lua#L3096-L3114)、[组件](../../../raw/current/scripts/components/activatable.lua#L58-L68)）。
- **边界：进轮要求本轮好牌全部翻完**——每张好牌 +1 并从 `_picked_cards` 删除，`DoEndOfRound` 见表非空即返回，所以两张好牌的轮次只翻一张不会推进，必须等全部好牌揭完才延迟 0.5 秒进下一轮（[判定](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L236-L253)、[进轮门槛](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L158-L168)）。
- **源码缺陷：卡牌 SG 内部注册名误写**——`SGcarnivalgame_memory_card.lua` 末行返回 `StateGraph("carnivalgame_feedchicks_nest", states, events, "idle_off")`，与文件名不符。按 `SetStateGraph("SGcarnivalgame_memory_card"` 的装载以文件名为键（[entityscript.lua#L62-L73](../../../raw/current/scripts/entityscript.lua#L62-L73)），卡牌行为正常；但 `StateGraph.name` 用于 `AddStategraphPostInit` 钩子与调试显示，按 `carnivalgame_memory_card` 写的 SG PostInit 不会命中（[StateGraph 构造](../../../raw/current/scripts/stategraph.lua#L274-L278)）。本页保持原样并标注，模组若需挂钩须按误写的 `carnivalgame_feedchicks_nest` 名。
- **边界：站体逻辑本身无活动期判断，但可获得性有门禁**——`carnivalgame_common.lua` 与本文件均未读 `IsSpecialEventActive`；套装配方段自身也未带 `require_special_event`，但配方用 `nounlock=true`／`TECH.CARNIVAL_HOSTSHOP_THREE`，plaza 商店树由宿主切换，原版良羽鸦主模拟在非鸦年华活动时排零延时移除。已持有套装的部署另走 `DEPLOYMODE.CUSTOM` 门禁；站体不可燃，返还只有锤击（3 下、0.5 折扣向上取整）与拆解杖（1.0 全额）两链（详见[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|共同口径]]）。[配方](../../../raw/current/scripts/recipes.lua#L1224-L1233)、[配方校验](../../../raw/current/scripts/recipe.lua#L211-L217)、[宿主切换](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L21)、[宿主活动门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)、[部署门禁](../../../raw/current/scripts/prefabs/carnivalgame_memory.lua#L305-L322)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivalgame_memory.lua`（424 行）与 `SGcarnivalgame_memory_card.lua`（199 行）全文，核对 4 个注册逐字实参、9 卡布局、`_turnon_time` 覆写、轮次好牌数公式、hint／reveal 帧数、ACTIVATE 的 CanActivate/DoActivate 与翻对／翻错分支、每张好牌 +1 与 `DoEndOfRound` 的表空门槛、`activatable.inactive` 语义、两条拆除返还链、SG 内部注册名缺陷、简中名 4 条 `.po` 精确键、TUNING 半径／燃料。未覆盖：动画提示的实际可读性、翻牌数值体感、游戏运行。
- 复用核验：共用工厂与拆除链逐行回源到本 build；SG 装载键机制经 `entityscript.lua`／`stategraph.lua` 核实。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]、[[reference/prefabs/carnivalgame-feedchicks|喂食小鸡小游戏（共同口径主章节）]]、[[reference/prefabs/carnivalgame-herding|赶鸡小游戏]]、[[reference/prefabs/carnival-tokens|鸦年华代币与奖票]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
