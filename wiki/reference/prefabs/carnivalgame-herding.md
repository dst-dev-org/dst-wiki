---
title: "追蛋小游戏（carnivalgame_herding_station／_chick）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华赶鸡（追蛋）小游戏站台部署包，含 4 个注册（站体／追蛋小鸡／套装／预览）；投 1 枚 carnival_gametoken 启动 30 秒，按 1/12 秒间隔抛出共 12 只小鸡（可循环补生成），小鸡落地后由 Brain 躲玩家／躲站台并游荡，玩家把它们赶回站台 2 格内即 +1 分、每次得分补 1 只，结束时每分抛 1 张 carnival_prizeticket；站台 HAMMER 3 下或拆解杖按 DeconstructRecipe 返还 1 个同款套装，站体无可燃接线。"
aliases: ["carnivalgame_herding_station", "carnivalgame_herding_chick", "carnivalgame_herding_kit", "carnivalgame_herding_kit_placer", "追蛋", "追蛋套装", "赶鸡", "赶鸡小游戏", "小鸡赛跑", "嘉年华赶鸡小游戏"]
tags: [prefab, building, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_herding.lua", "prefabs/carnivalgame_common.lua", "prefabs/carnivalgame_placementblocker.lua", "prefabs/carnivalgame_golfgame.lua", "prefabutil.lua", "recipes.lua", "recipe.lua", "prefabs/staff_common.lua", "prefabs/carnival_host.lua", "components/lootdropper.lua", "components/minigame.lua", "components/knownlocations.lua", "stategraphs/SGcarnivalgame_herding_chick.lua", "brains/carnivalgame_herding_chick_brain.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 追蛋小游戏（carnivalgame_herding_station／_chick）

## 快速判断

- 职责与适用：一个文件出 4 个注册——站体（`carnivalgame_herding_station`，`building`）、追蛋小鸡（`_chick`，`creature`）、部署包（`_kit`）、放置预览（`_kit_placer`）。站体由 `carnivalgame_common.CarnivalStationFn` 站体工厂装配（六种站体共用此工厂；球场另建实体、只取公共辅助函数）；共用接线见[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|小游戏站体共同口径（喂食小鸡页主章节）]]，本页只记小鸡生成／Brain／赶拢判定与专属结算。[注册链](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L367-L370)
- 优先使用：查小鸡抛物线发射／落地换物理／Brain 躲避与游荡／赶回判定看[小鸡生成与行为](#小鸡生成与行为)；查 12 只生成与补位、得分、结算看[游戏流程](#游戏流程)；代币与奖票链路读 [[reference/prefabs/carnival-tokens]]。
- 重要副作用：站体在**主模拟构造**（`station_master_postinit`）时调用 `CreateGameBlocker` 在半径 6.5 的 8 个方向生成 8 个 `carnivalgame_placementblocker`，`OnBuilt` 只播建成动画／音效（不建 blocker）；六种站体中**仅赶鸡**用该基础 blocker，球场另用 `carnivalgame_placementblocker_golfgame` 变体。开局按 `1/12` 秒间隔抛 12 只小鸡；小鸡出生即装 SG／Brain 再进 `launched`，离开该状态的回调才在落地时装 `locomotor`（walk 4／run 7），随后 Brain 的躲避／游荡才实际运行，`persists=false` 不存档；小鸡落水 `SinkEntity`、关台未归栏 `turn_off→ErodeAway`，两种都不计分。[blocker 构造](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L266-L269)、[OnBuilt](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L104-L111)、[球场变体](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L873-L879)、[发射与落地](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L113-L144)、[出生安装](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L358-L361)
- 修改边界：站体共用工厂的 30 秒时长／工厂默认 1.5 秒开台（本页未覆写）、代币门禁、拆除返还与套装可燃口径同[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|喂食小游戏页]]；本页专属 `NUM_CHICKS=12`（局部常量，非 TUNING）、观战半径 `CARNIVALGAME_HERDING_ARENA_RADIUS`＝10、套装燃料 `TUNING.MED_FUEL`＝**45 秒**（seg_time 30 × 1.5）。[小鸡数](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L33)、[半径](../../../raw/current/scripts/tuning.lua#L5975)、[燃料](../../../raw/current/scripts/tuning.lua#L1685)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_herding_station`（站体，`building`） | `station_fn` → `CARNIVALGAME_COMMON.CarnivalStationFn(station_common_postinit, station_master_postinit)`；专属 common 侧设 bank/build、`idle_off`、tag `carnivalgame_herding_station`、清空相机聚焦距离、非专用端建 1 中心＋8 环向地面件；专属 master 侧设 minigame 距离、`_spawn_rewards_delay=1`、`chicks={}`、挂 8 个游戏回调、生成 8 个 blocker、听 `onbuilt` | 类别 `building`；**无 `objectspawner`**，小鸡由 `SpawnPrefab` 动态生成并记在 `inst.chicks`；tag 供小鸡 Brain 的 `AVOID_HOME_TAG` 用。blocker 在 master 构造时生成，`OnBuilt` 不参与。[构造](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L224-L272)、[blocker 构造](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L266-L269)、[地面](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L93-L102) |
| `carnivalgame_herding_chick`（追蛋小鸡，`creature`） | `chick_fn`：`MakeProjectilePhysics(1,0.5)`＋六面、bird bank/build、`idle` 循环、DynamicShadow；主模拟 `persists=false`＋`inspectable`＋`knownlocations`＋`MakeHauntable`＋`active_loop` 音效，出生就 `SetStateGraph("SGcarnivalgame_herding_chick")`＋`SetBrain(chick_brain)`、再 0.1 秒 `update_chick`、`OnLaunchLanded` 回调 | 类别 `creature`；出生先装 SG／Brain 并进入 `launched` 抛物线，落地离开该状态时才换角色物理并装 locomotor；名字固定"追蛋"，无 off 变体。[构造](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L323-L365) |
| `carnivalgame_herding_kit`（套装，`item`） | `MakeDeployableKitItem(..., "carnivalgame_herding_station", ..., "kit_item", kit_assets, {size="med", scale=0.77}, nil, {fuelvalue=TUNING.MED_FUEL}, deployable_data)` | 部署目标为站体；落水漂浮；`fuel` 组件＝45 秒；`stack_size` 未传→不堆叠；`DEPLOYMODE.CUSTOM` 门禁 8 点半径 7 全在地面且 10 格内无 `carnivalgame_part`。[注册](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L369)、[门禁](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L278-L293) |
| `carnivalgame_herding_kit_placer`（预览） | `MakePlacer(..., "idle_off", nil,nil,nil,nil, 90, nil, CreateFlooring)` | `fixedcameraoffset=90`；`CreateFlooring` 直接在预览上建 1 中心＋8 环向地面件（`carnivalgame_part` 标签），无独立巢预览。[预览](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L370)、[地面件](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L35-L102) |

**注册名核验**：文件名 `carnivalgame_herding.lua` 没有 `carnivalgame_herding` 注册；首个 `Prefab(...)` 实参为 `carnivalgame_herding_station`，其后 `_chick`，再由工厂追加 `_kit`／`_kit_placer`。[逐字注册](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L367-L370)

简中名经 `.po` 精确键核验：`CARNIVALGAME_HERDING_STATION`＝追蛋、`_CHICK`＝追蛋（同名单复数共用）、`_KIT`＝追蛋套装。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343205-L343217)

## 小鸡生成与行为

### 发射与落地

- 生成：`SpawnNewChick` 先查 `minigame:GetIsOutro()`，为真则不再生成（关台途中停止补鸡）；以站体位置为 `home`，`SpawnPrefab("carnivalgame_herding_chick")` → `knownlocations:RememberLocation("home", home_pt)` → `sg:GoToState("launched")` → `Launch2(chick, inst, 4, 5, 2, 1, 15+math.random(), launch_angle)` 抛射，设旋转、登记 `inst.chicks[chick]=true`，监听该鸡的 `carnivalgame_herding_gothome`（计分＋延时 0.5–1 秒补 1 只）与 `onremove`（从表移除）。[生成](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L113-L144)
- 落地：`launched` 状态每帧查 y<0.1 则停物理转 `idle`，`onexit` 调 `OnLaunchLanded`——落点非可视地面则 `SinkEntity`（落水消失、不计分），否则 `ChangeToCharacterPhysics`、位置归 y=0，并装 `locomotor`（禁用地面速度倍率、禁用 creep 触发、walk 4／run 7）。**SG 与 Brain 在 `chick_fn` 出生时就已安装（`SetStateGraph`／`SetBrain`），早于落地**；`locomotor` 是离开 `launched` 时才补装，SG 的 `OnLocomote`／`arived_home` 与 Brain 的躲游荡都依赖它，落地装好才实际可运行。[SG launched](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L33-L52)、[落地](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L304-L321)、[出生安装](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L358-L361)

### Brain 与赶拢判定

- Brain：以 `locomotor` 存在为"已落地"门槛，优先级 `RunAway` 玩家／观众（带 `minigame_participator`／`minigame_spectator` 标签，见 2 躲、4 停）→ `RunAway` 站体（tag `carnivalgame_herding_station`，见 4 躲、6 停）→ `Wander` 以 home 为中心、最大游荡 12（走 1.5–2.5 秒、停 0.5–2 秒）。即小鸡天然躲开站台，玩家把它们赶近站台才能归栏；Brain 只有落地装好 locomotor 后才能驱动移动。[Brain](../../../raw/current/scripts/brains/carnivalgame_herding_chick_brain.lua#L4-L34)
- 归栏：**每只小鸡**在 `chick_fn` 自建 0.1 秒 `DoPeriodicTask`（`update_chick`），检查自身 `locomotor` 存在且到已记录 `home` 的距离平方 < 2²（2 格），推 `carnivalgame_herding_arivedhome`；SG 在非 busy 时转 `arived_home`（tags `busy`/`death`）——停移动、移除物理碰撞、播 `win`、推 `carnivalgame_herding_gothome`（站体计分）、28 帧出 `carnival_confetti_fx`、`active_loop` 停、`animover` 时 `ErodeAway`。[轮询](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L298-L302)、[任务创建](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L361)、[SG 事件](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L5-L9)、[SG arived_home](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L54-L79)

## 游戏流程

- 开台动画：`OnActivateGame` 播 `turn_on→on`、18 帧后开 `on_loop`。[开台](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L146-L151)
- 开局生成：`OnStartPlaying` 按 `i/NUM_CHICKS`（i=1..12）秒间隔调用 `SpawnNewChick`，即 1/12 到 1 秒内陆续抛完 12 只；`OnUpdateGame` 为空（无周期补位，补位只由归栏回调驱动）。[开局](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L153-L162)
- 收尾（延时发 turnoff 事件）：30 秒到点 `OnStopPlaying` 播 `spawn_rewards_pre/loop`、停 `on_loop`、开 `rewards_LP`，给全部小鸡 `_shouldturnoff=true` 并 0–1 秒随机推 `carnivalgame_turnoff`，返回 **2 秒**发奖延时；`RemoveGameItems` 仅取消 `_round_delay`（本游戏未设置该字段，属共用模板残留）。[收尾](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L164-L181)、[清场](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L213-L218)
- 关台（直接切状态）：发奖后 `OnDeactivateGame` 播 `spawn_rewards_pst→turn_off→idle_off`、停 `rewards_loop`、播 endbell，对不在 `death` 状态的小鸡**直接** `sg:GoToState("turn_off")`，最后清空 `chicks` 表。SG 收到早先那个 `carnivalgame_turnoff` 事件时若不在 busy 也会转 `turn_off`——这是另一条入口，与直接 GoToState 不是同一步。[直接关台](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L196-L211)、[SG 事件入口](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L11-L15)
- 发奖：`SpawnRewards` 按 `_minigame_score` 每分延迟 `0.25*i` 秒抛 1 张 `carnival_prizeticket`（同时 `ActivateRandomCannon`），返回 `0.25×score` 秒后关台。[发奖](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L183-L194)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 共享工厂：`carnivalgame_common.CarnivalStationFn` | 站体构造、计时／发奖／关台／拆除全走工厂 | 六种站体、主模拟；球场不用本工厂 | [[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径]]；[工厂](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L251-L313) |
| SG：`SGcarnivalgame_herding_chick` | `launched`（抛物线）→`idle`；`arived_home`（归栏胜出，tags busy/death）→`ErodeAway`；`turn_off`（关台，tags busy/death）→`ErodeAway` | 小鸡出生即安装、早于落地；主模拟 | [SG 定义](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L1-L128)、[安装](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L358) |
| Brain：`carnivalgame_herding_chick_brain` | `SetBrain` 出生即安装；落地装好 locomotor 后才启用躲避／游荡 | 小鸡、主模拟 | [Brain](../../../raw/current/scripts/brains/carnivalgame_herding_chick_brain.lua#L12-L36)、[安装](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L359) |
| 组件：`knownlocations` | 站体 `RememberLocation("home")`，Brain 与 `update_chick` 读取 | 小鸡、主模拟 | [记忆](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L132)、[读](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L298-L302) |
| 组件：`locomotor` | 离开 `launched` 落地时由 `OnLaunchLanded` 动态添加（SG／Brain 早已安装），walk 4／run 7 | 小鸡落地后、主模拟 | [落地](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L316-L320)、[出生安装](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L358-L359) |
| 关联 Prefab：`carnivalgame_placementblocker` | 六种站体中仅赶鸡站体在 master 构造时于 r=6.5 的 8 方向生成，作为 `carnivalgame_part` 阻挡部署；球场另有 `carnivalgame_placementblocker_golfgame` 变体，`OnBuilt` 不建 blocker | 构造阶段、主模拟 | [构造](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L266-L269)、[OnBuilt](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L104-L111)、[blocker 定义](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L1-L20)、[球场变体](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L873-L879) |
| 关联 Prefab：`carnival_confetti_fx` | 归栏胜出 SG 第 28 帧在小鸡位置生成；小鸡 `chick_prefabs` 仅作依赖声明 | 归栏表现、主模拟 | [生成帧](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L72)、[声明](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L28-L31) |
| 关联 Prefab：`carnival_prizeticket`／`carnivalcannon` | 每分抛 1 张奖票；每次得分随机联动 12 格内一门待发礼炮 | 发奖／计分、主模拟 | [奖票](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L183-L186) |
| 资源：`anim/carnivalgame_herding_{station,floor,chick}.zip` | bank/build 同名，站体／地面／小鸡各一份 | 原版资源 | [assets](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L4-L19) |

## 常见陷阱与限制

- **误区：文件名即注册名**——`carnivalgame_herding.lua` 首参是 `_station`，无 `carnivalgame_herding`（[注册](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L367-L370)）。
- **边界：小鸡不存档、靠动态生成与补位**——`chick_fn.persists=false`，小鸡不在存档中；12 只是开局按 1/12 秒逐只生成，归栏后由回调延时 0.5–1 秒补 1 只，关台途中 `GetIsOutro()` 为真则停止补生成（[生成](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L113-L144)）。
- **误区：落水小鸡也算分／会被补回**——落水走 `SinkEntity`、不计分也不触发 `gothome`（不会补鸡）；关台走 `turn_off→ErodeAway`，同样不计分。关台有两条入口：`OnStopPlaying` 的延迟 turnoff 事件、以及 `OnDeactivateGame` 的直接 `GoToState("turn_off")`，都最终消散（[落地](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L304-L310)、[SG](../../../raw/current/scripts/stategraphs/SGcarnivalgame_herding_chick.lua#L81-L103)、[直接关台](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L196-L211)）。
- **边界：赶回判定是 2 格距离平方，Brain 却主动躲站台**——站体自身 tag 被小鸡 `RunAway`（见 4 停），玩家必须克服躲避把鸡赶进 2 格才触发归栏；轮询由每只小鸡自己按 0.1 秒执行、且在落地装好 locomotor 后才可能成立（[Brain](../../../raw/current/scripts/brains/carnivalgame_herding_chick_brain.lua#L17-L29)、[判定](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L298-L302)、[任务创建](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L361)）。
- **边界：站体逻辑本身无活动期判断，但可获得性有门禁**——`carnivalgame_common.lua` 与本文件均未读 `IsSpecialEventActive`；套装配方段自身也未带 `require_special_event`，但配方用 `nounlock=true`／`TECH.CARNIVAL_HOSTSHOP_THREE`，plaza 商店树由宿主切换，原版良羽鸦主模拟在非鸦年华活动时排零延时移除。已持有套装的部署另走 `DEPLOYMODE.CUSTOM` 门禁；站体不可燃，返还只有锤击（3 下、0.5 折扣向上取整）与拆解杖（1.0 全额）两链（详见[[reference/prefabs/carnivalgame-feedchicks#小游戏站体共同口径|共同口径]]）。[配方](../../../raw/current/scripts/recipes.lua#L1224-L1233)、[配方校验](../../../raw/current/scripts/recipe.lua#L211-L217)、[宿主切换](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L21)、[宿主活动门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)、[部署门禁](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L278-L293)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivalgame_herding.lua`（370 行）全文，核对 4 个注册逐字实参、`NUM_CHICKS=12` 局部常量、8 个 blocker 的构造阶段、小鸡抛物线／落地换物理／动态 locomotor、SG／Brain 出生安装与落地补装、Brain 三层优先级与 2 格归栏判定、SG 胜出／关台两条入口、30 秒与 2 秒发奖延时、两条拆除返还链、简中名 3 条 `.po` 精确键、TUNING 半径／燃料。未覆盖：Launch2 抛物线实际落点、Brain 数值体感、动画观感、游戏运行。
- 复用核验：共用工厂与拆除链逐行回源到本 build；喂食小鸡页的共同口径主章节为本页依据，未另作旁证推断。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]、[[reference/prefabs/carnivalgame-feedchicks|喂食小鸡小游戏（共同口径主章节）]]、[[reference/prefabs/carnivalgame-memory|记忆翻牌小游戏]]、[[reference/prefabs/carnival-tokens|鸦年华代币与奖票]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
