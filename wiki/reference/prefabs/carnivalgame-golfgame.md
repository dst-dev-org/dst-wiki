---
title: "迷你高尔夫球场（carnivalgame_golfgame）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版迷你高尔夫玩法主体与部署包：四种球场套装（初学／标准／专家／自定义）部署出同一球场实体，开局由球座弹出球与球杆，玩家挥杆按次记分，球进洞后按难度与标准杆结算奖票；本页为高尔夫玩法共享主章节，球洞与球座的构成和判定见各自页。"
aliases: ["carnivalgame_golfgame", "carnivalgame_golfgame_kit_easy", "carnivalgame_golfgame_kit_medium", "carnivalgame_golfgame_kit_hard", "carnivalgame_golfgame_kit_diy", "carnivalgame_golfgame_kit_easy_placer", "carnivalgame_golfgame_kit_medium_placer", "carnivalgame_golfgame_kit_hard_placer", "carnivalgame_golfgame_kit_diy_placer", "迷你高尔夫球场", "迷你高尔夫套装", "初学者迷你高尔夫套装", "标准迷你高尔夫套装", "专家迷你高尔夫套装", "自定义迷你高尔夫套装", "高尔夫玩法"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_common.lua", "prefabs/carnivalgame_golf_tee.lua", "prefabs/carnivalgame_golf_hole.lua", "prefabs/carnivalgame_golfball.lua", "prefabs/carnival_golfclub.lua", "prefabs/carnivalgame_placementblocker.lua", "components/golfable.lua", "components/golfclub.lua", "components/golfpropitem.lua", "components/builder.lua", "components/prototyper.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 迷你高尔夫球场（carnivalgame_golfgame）

## 快速判断

- 职责与适用：一个 `carnivalgame_golfgame` 实体就是一块 16×12 的可旋转球区（边界 x∈[-8,8]、z∈[-6,6]，[边界常量](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L39-L49)），它本身是草地表现＋小地图图标＋`minigame` 状态机＋球区物理，不含球洞与球座——后两者作为 `courseparts` 由套装或玩家在球区内逐个部署，再 `AddGolfProp` 挂到本场（[注册](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L1026-L1035)、[挂接](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L99-L135)）。适用需求：查"迷你高尔夫球场怎么搭""挥杆次数怎么变成奖票""预设球场和自定义球场差在哪"。
- 优先使用：查玩法全流程（激活→挥杆→进洞→结算→退币）与计分公式看[玩法主流程与计分](#玩法主流程与计分)与[计分与结算](#计分与结算)——球洞页 [[reference/prefabs/carnivalgame-golf-hole]] 与球座页 [[reference/prefabs/carnivalgame-golf-tee]] 的判定都接入这两节；查各类球场套装如何部署看[注册与构造](#注册与构造)。部署包的堆叠／燃料／漂浮等工厂共性沿用 [[reference/prefabs/carnival-decor#部署包共同口径]]，本页只记高尔夫自己的传参差异。
- 重要副作用：球场靠 `carnivalgame_placementblocker_golfgame` 铺满整片网格来阻挡外部部署（[生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L873-L879)）；自定义球场才装 `playerprox` 跟踪玩家（11／11.25 距离、0.5 秒回查），玩家在球区内时用 `builder:UsePrototyper(inst, true)` 把本场当作临时制作站。球场回查发现玩家出界或收到 `OnPlayerFar` 时，会清除仍指向本场的 `override_current_prototyper`。builder 每次更新也会检查制作站标签和当前位置的使用资格，出界时可先于球场回查清除该引用（[球场追踪](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L376-L418)、[制作站资格](../../../raw/current/scripts/components/prototyper.lua#L68-L74)、[builder 更新](../../../raw/current/scripts/components/builder.lua#L132-L134)、[独立校验](../../../raw/current/scripts/components/builder.lua#L234-L252)）；活动期代币与奖票的来源／兑换见 [[reference/prefabs/carnival-tokens]]。
- 修改边界：主体实体无 `workable`、无 `lootdropper`，不靠锤击拆除，而是加 `terraformerremoveable` 走铲除返还套装（[拆除](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L619-L658)）；球洞／球座各自的锤击返还规则在各自页，不在本页重复。球区物理与动画外观的实际观感未核验。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_golfgame`（球场本体） | `fn` → Transform／AnimState／MiniMap／Network → `SetUpCameraFocus`＋`SetUpGameMusic(inst, true)` → `IsInGolfArea` → SetPristine → 主模拟：`savedrotation`＋`terraformerremoveable`＋`SetUpMinigameComponent`＋`courseparts` 表＋球区物理＋网格阻挡器＋存读钩子 | 类别 `building`；`inst.name = " "`（控制器动作提示留空），`isgolf=true` 使音乐走 GOLF 分支。[构造](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L765-L889)、[音乐分支](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L146-L154) |
| `carnivalgame_golfgame_kit_easy`／`_medium`／`_hard`／`_diy`（球场套装，物品） | `MakeGolfCourseKit(name, courses)` → `MakeDeployableKitItem("carnivalgame_golfgame_kit_"..name, "carnivalgame_golfgame", …, {"usedeploystring"}, {fuelvalue=TUNING.MED_FUEL}, deployable_data_custom)`；`ondeploy` 覆盖为[部署回调](#部署与返还) | 四款同结构、仅自带球道码表不同；`courses` 为 `"CUSTOMIZABLE"` 时走 `SetIsCustomizable`，否则按随机码 `LoadCourseData`＋`SetDifficulty(name)`。译名：初学者／标准／专家／自定义迷你高尔夫套装。[工厂](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L943-L980)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L343040-L343057) |
| `carnivalgame_golfgame_kit_{easy,medium,hard,diy}_placer`（放置预览） | `MakePlacer(..., "turf", true, nil, true, nil, PLACER_FIXEDCAMERAOFFSET, nil, placer_postinit)` | 相机锁定偏移 90°、最近角 90°；`placer_postinit` 把层／排序设为 -3。[注册](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L1025-L1035) |

本宿主 `carnivalgame_golfgame.lua` 一次返回 **9 个注册**：球场本体 1、四款 kit 套装 4、四款各自的 `_placer` 预览 4（[返回段](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L1026-L1035)）。四个 placer 是独立注册、与四款套装一一对应，只是上表为排版合并书写，按精确注册名对账须全部计入；预览本身由 `MakePlacer` 产出（[工厂](../../../raw/current/scripts/prefabutil.lua#L14-L64)）。B32 九个宿主合计 **42 个本批注册**只数各宿主的这类返回条目；投射物附属 FX（如射击弹丸 `carnivalgame_shooting_projectile_fx`）在 `fx.lua` 的独立 FX 表中注册（[FX 表](../../../raw/current/scripts/fx.lua#L2027-L2032)），属关联实体，不并入这 42。

球场本体没有官方 `NAMES` 键（`inst.name=" "`）；四款 kit 经简中 `.po` 精确键核验：`CARNIVALGAME_GOLFGAME_KIT_DIY`＝自定义迷你高尔夫套装、`_EASY`＝初学者迷你高尔夫套装、`_MEDIUM`＝标准迷你高尔夫套装、`_HARD`＝专家迷你高尔夫套装，均属 `STRINGS.NAMES`（[译名段](../../../raw/current/scripts/languages/chinese_s.po#L343040-L343057)）。名称按注册名写入 aliases，不在本页另造官方名。

### 部署与返还

- **放置**：`custom_candeploy_fn` 把落点取整后按旋转展开球区矩形：先以净空查询半径 `GOLFGAME_DIAGONAL_LENGTH=10.2` 取候选实体（[半径](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L899)），按本体旋转把 [−8−1,8+1]×[−6−1,6+1]（外扩 `DEPLOY_GAP=1`）的**一对对角点**分别旋转，再按分量 min/max 取外接矩形过滤，落在矩形内的候选即判阻挡；再对 `BLOCKER_POINTS` 每个网格点旋转后逐格查 `IsAboveGroundAtPoint`，最后走地图 `CanDeployAtPoint`（[判定](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L901-L931)）。不是"8 格半径"：10.2 是候选查询半径，真正净空是外扩 1 的旋转矩形判阻挡＋逐格地面＋地图判定三层。球场本体的忽略标签表 `DEPLOY_IGNORE_TAGS` **不含** `carnivalgame_part`（[标签](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L898)）；含 `carnivalgame_part` 的是另一张 `GOLFGAME_DEPLOY_IGNORE_TAGS`，由 recipes／hole／tee 三处共用且注释互相呼应（[recipes](../../../raw/current/scripts/recipes.lua#L1270)、[hole](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L225-L230)、[tee](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L466-L471)），二者表名与内容都不同，不能称「两表同步」。
- **生成**：`OnDeploy` 把旋转取到 90° 整数倍、落点取格心 `floor(pt)+0.5`，`SpawnPrefab` 出球场后推 `onbuilt`（载荷含 `builder,pos,rot,deployable`），套装备注音效 `place_golfkit` 后自删（[回调](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L944-L967)）。
- **拆除**：球场本体只由 `terraformerremoveable` 处理——`OnTerraformerRemoved` 按当前状态取 `GetKitPrefab`（自定义→diy、有难度→对应难度 kit），若有可用球道码则写回 kit 并把刚用的码从可用表移除，`Launch2` 弹出套装后 `Remove()`；球场 `onremove` 再统一移除所有 `courseparts` 与围栏视觉（[取套装](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L610-L649)、[清理](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L364-L369)）。四款 kit 配方为 `no_deconstruction=true`，且拆解配方只登记在球洞／球座本体上，球场本体不在 `AllRecipes` 拆解表内（[配方](../../../raw/current/scripts/recipes.lua#L1230-L1233)）。

## 玩法主流程与计分

### 状态机（carnivalgame_common 提供）

`SetUpMinigameComponent` 挂 `minigame`（`gametype="carnivalgame"`）并绑定 `OnActivateMinigame`／`OnDeactivateMinigame`（[安装](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L222-L238)）。本场不同于六种站体——不走 `CarnivalStationFn` 站体工厂，只从 `carnivalgame_common` 取 `SetUpCameraFocus`＋`SetUpGameMusic`＋`SetUpMinigameComponent` 三个辅助函数（[接线](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L791-L831)），站体工厂装配的 `trader`／`workable` 在本场缺席，投币入口在球座。开台延时本场覆写 `_turnon_time=3` 秒（站体工厂默认 1.5 秒，[本场](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L832)、[默认](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L222-L238)）；周期任务统一每 0.1 秒（`UPDATE_GAME_TIME`，[更新](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L71-L79)）；时间窗取 `CARNIVALGAME_GOLFGAME_DURATION`＝45 秒（[常量](../../../raw/current/scripts/tuning.lua#L9587-L9588)）。本场无 `trader`，激活走 `AddTag("carnivalgameinplay")`，由**球座的代币交易**调 `golfgame.components.minigame:Activate()` 触发（[[reference/prefabs/carnivalgame-golf-tee#击球入口与记分]]、[激活分支](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L97-L120)）。完整时序：

1. `OnActivateGame`：`SetGameWon(false)`＋`ResetGolfScore()`，移除 `prototyper` 标签禁止建造，给所有 `courseparts` 加 `NOCLICK`，调各自的 `OnActivateGame`（球座据此弹出球杆与球），相机焦点先指球座（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L282-L300)）。
2. `_turnon_time=3` 秒后 `StartPlayingGame`：记 `minigame_endtime=GetTime()+_game_duration`（`CARNIVALGAME_GOLFGAME_DURATION = seg_time×1.5`＝45 秒）、`SetIsPlaying`、起 0.1 秒周期任务 `UpdateGameFn`，并 `OnStartPlaying`——此时先 `RemoveTerraformerRemoveable()` 摘掉可铲组件，正式击球期禁铲（[实现](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L81-L89)、[摘铲](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L302-L308)、[时长](../../../raw/current/scripts/tuning.lua#L9587-L9588)）。
3. 每次挥杆命中由球座的 `GolfClub_OnSwingHit` 把 `minigame_endtime` 续到 `GetTime()+DURATION`（"正在玩就不超时"）并 `AddGolfScore()`（球座 L92–99，见球座页）。`UpdateGameFn` 在 `GetTime()>endtime` 时 `FlagGameComplete`（[更新](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L71-L79)）。
4. 球进洞时球洞 `OnScored` 把 `endtime` 兜底设为 `GetTime()+1`，7 帧后 `FinishGame` → `SetGameWon(true)`＋`FlagGameComplete`（[[reference/prefabs/carnivalgame-golf-hole#进洞判定]]、[球洞回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L92)）。
5. `FlagGameComplete`：`SetIsOutro` → `RemoveGameItems` → `OnStopPlaying`（首句 `AddTerraformerRemoveable()` 重新挂回可铲组件，开奖前已恢复；再算 `_minigame_score`、要球座播结算动画）→ 延迟 `DoSpawnRewards` → `SpawnRewards`（奖票）→ 延迟 `ShutdownGame` 令 `minigame:Deactivate` → `OnDeactivateGame`（[链](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L50-L69)、[本场结算](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L315-L332)）。
6. 自定义球场 `OnDeactivateGame` 时球座 `spawntoken` 退回 1 枚代币并触发随机礼炮（[球座退币](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L228-L243)）。

> 撤销边界：实体睡眠或移除都 `ShutdownGame`，`OnDeactivateMinigame` 清任务、重置 `_minigame_score=0`、恢复 `trader`（本场无 trader 则删 `carnivalgameinplay`）并调用 `OnDeactivateGame`（[关闭](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L122-L144)）。注意正式击球期若因实体睡眠触发公共 `ShutdownGame`，路径不经过 `OnStopPlaying`，本场 `OnDeactivateGame` 也没有重新挂回 `terraformerremoveable`；故"铲除可用"只对开局过场（构造已挂）与正常计分结束（`OnStopPlaying` 重装）两个阶段成立，这条睡眠中止路径下不复原。

### 计分与结算

`golf_score` 就是**挥杆命中次数**（`AddGolfScore` 每次 +1，`GetGolfScore` 读出，[计数](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L473-L483)）。这里有三条彼此不同的数值路径，不能混为一谈：**击球显示**用实际击球数（球座结算动画的 `number_score_%02d`，获胜时 `math.min(10, score)` 至多显示 10，否则显示 `number_score_x`，[球座显示](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L202-L211)）；**结算分**由本场 `CalculateMinigameScore` 算出，可含小数（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L241-L262)）；**可生成票张数**由球座 `SpawnRewards` 以 Lua 数值循环 `for i=1,score` 决定，只发到不超过结算分的整数张（分数为 12.5 只循环 12 次），而抛票持续时间仍用小数 `0.25*score`（[球座发奖](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L216-L221)）。`CalculateMinigameScore` 只在"胜利且难度球场"时进入下面的倍率式；自定义／无球座／未获胜一律提前返回 0。`CalculateMinigameScore` 的结算分规则：

| 条件 | 结算分 | 依据 |
|---|---|---|
| 自定义球场／无球座／未获胜（`IsGameWon()` 为假） | **0**（不发票） | 函数首行早退（[早退](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L243-L245)） |
| 一杆进洞（击球数=1，分支早于"=par"） | 难度基础分 × `SCORE_MULT_HOLE_IN_ONE`＝**×2.5**（见下方三反例） | [倍率](../../../raw/current/scripts/tuning.lua#L9599) |
| 击球数=标准杆 `par` | 难度基础分 | `tee:GetPar()` |
| 击球数 > par | `floor(基础分 ^ (0.80 ^ (击球数-par)))`，越低越陡 | 超杆惩罚 |
| 击球数 < par | `floor(基础分 × mult)`，`mult` 由 `Remap(击球数, par, 2, 1, 1.75)` 得到 | 低于标准杆加成 1～1.75 倍 |

难度基础分 `easy=5`、`medium=10`、`hard=15`（[常量](../../../raw/current/scripts/tuning.lua#L9590-L9595)）。一杆进洞三反例：easy＝5×2.5＝**12.5 分／12 张**、medium＝10×2.5＝**25 分／25 张**、hard＝15×2.5＝**37.5 分／37 张**——结算分与可发票张数并不相同，且击球显示始终是 1。`par` 由球座的 `cyclable` 步数决定，范围 1–10（[[reference/prefabs/carnivalgame-golf-tee#标准杆与-cyclic-调节]]）；自定义球场可调 par 只影响设置与界面显示，`CalculateMinigameScore` 已提前返回 0，打赢也不发票座奖票。奖票去向与兑换见 [[reference/prefabs/carnival-tokens]]。

### 球区边界与球道数据

- **边界随旋转**：`GetGolfBoundaries` 按本体旋转把 [-8,8]×[-6,6] 的**一对对角点**（min,min 与 max,max）分别旋转，再按分量 min/max 取外接矩形并缓存，`IsInGolfArea` 用它判定部署／球位（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L51-L61)、[判定](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L137-L145)）。
- **球道码**：`SaveCourseData` 写 `{版本号=1, par, [prefab, rot, x-ox, z-oz]…}` 后 `ZipAndEncodeString`；`OnLoadPostPass` 解码并 `LoadCourseData(..., true)` 重建 `courseparts`，再恢复 `customizable`／`difficulty`（[存](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L224-L239)、[读](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L742-L763)）。加载时旋转直接用存档值，运行时放置才减去球场朝向（[差异](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L147-L186)）。
- **球区物理**：`CreateGolfGamePhysics` 用 `carnivalgame_golf_meshdata` 的 `COURSE_MESHES.GOLFGAME` 三角形网格（碰撞组 `BOAT_LIMITS`、掩码 `ITEMS|WORLD`），只在实体唤醒时建、睡眠／移除时删，用来挡住球不出场（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L686-L740)）。
- **球道装饰与障碍**：围栏／墙角由 `CreateUnparentedVisuals` 沿边界按 3 格步长生成（注释明确它们"不是 golf prop"，不受球道代码管理），球道形状、弹簧、传送门等 `carnivalgame_golf_shape_*`／`carnivalgame_golfprop_*` 由 `recipes.lua` 在 `TECH.CARNIVAL_GOLFPROPS_ONE` 下登记，须在球区内才允许放置（[围栏](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L528-L598)、[配方门禁](../../../raw/current/scripts/recipes.lua#L1235-L1244)）。这些附属族是表驱动／拼接注册名（`Prefab(name, …)`），字面搜索会漏，本页不逐项登记。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`minigame` | `SetUpMinigameComponent` 安装，绑定激活／关闭回调，球座交易调 `Activate` | 仅主模拟；本场无 trader | [[reference/components/carnivalevent]]；[安装](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L222-L238)。"无事件门禁"**仅限配方段**：四款球场 kit 及六站体套装配方在 `TECH.CARNIVAL_HOSTSHOP_THREE` 下 `nounlock=true`、自身未带 `require_special_event`（[配方](../../../raw/current/scripts/recipes.lua#L1224-L1233)、[门禁判据](../../../raw/current/scripts/recipe.lua#L211-L217)）；但**商店可获得性**由宿主决定——原版良羽鸦在非鸦年华活动时排零延时移除，plaza 商店树由宿主切换（[自毁](../../../raw/current/scripts/prefabs/carnival_host.lua#L208-L214)、[商店树](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L21)）；**已持有套装的使用**另走各自部署门禁，与配方门禁不是一回事 |
| 组件：`terraformerremoveable` | 铲除回调返还对应套装并移除球场 | 主模拟；构造即在 pristine 加 `terraformerremoveable` 标签，主模拟 `AddTerraformerRemoveable` 装组件（开局过场可铲）→`OnStartPlaying` 移除禁铲→`OnStopPlaying` 首句重新添加（正常计分结束、开奖前已恢复） | [构造](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L782-L785)、[增删](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L651-L658)、[开局](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L302-L308)、[收尾](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L315-L326) |
| 组件：`savedrotation`／`playerprox` | 前者存旋转；自定义球场才加 `playerprox`，跟踪玩家是否仍在球区，在区内用 `builder:UsePrototyper(inst,true)` 把本场设为临时 prototyper，出界回查或远离回调会清除仍指向本场的 `override_current_prototyper` | 主模拟；`playerprox` 仅 customizable；距离 `max(8,6)+3`＝11／11.25，每 0.5 秒回查；builder 的 `EvaluateTechTrees` 独立检查标签和区域资格，出界可在下一次 builder 更新时清除引用 | [保存](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L825)、[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L431-L462)、[追踪](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L376-L400)、[球区资格](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L415-L420)、[builder 校验](../../../raw/current/scripts/components/builder.lua#L234-L252) |
| API：`AddGolfProp`／`IsInGolfArea`／`GetWorldCoordBoundaries` | `AddGolfProp` 登记球道部件、`IsInGolfArea` 判定球区、`GetWorldCoordBoundaries` 给球／球道具设 XZ 边界 | `IsInGolfArea` 在 pristine 前赋给实体、接世界坐标减中心，两端可调用；`AddGolfProp`／`GetWorldCoordBoundaries` 在主模拟段赋值 | [对外判定](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L137-L145)、[赋值](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L798-L859)、[登记](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L99-L135) |
| 关联 Prefab：`carnivalgame_golf_tee`／`_hole` | 由套装／玩家部署后 `AddGolfProp` 登记；开局调各自 `OnActivateGame`，结算调 `OnStopPlaying`／`SpawnRewards` | 主模拟；`CanStartGame` 要求两者都在 | [[reference/prefabs/carnivalgame-golf-tee]]、[[reference/prefabs/carnivalgame-golf-hole]]；[门槛](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L371-L374) |
| 关联 Prefab：`carnivalgame_golfball`／`_golfclub` | 球座在开局分别延时 1.2／0.5 秒生成，球杆装备后挥击 | 主模拟；球与球杆 `persists=false`、`irreplaceable` | [球座生成](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L92-L134) |
| 关联 Prefab：`carnivalgame_placementblocker_golfgame` | 整片网格生成、父节点为本场，阻挡外部部署 | 主模拟；`persists=false`、`childdeployblocker` | [生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L873-L879)、[定义](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L22-L48) |
| 关联 Prefab：`carnival_prizeticket`／`carnival_gametoken` | 按分发票、自定义球场退币 | 主模拟；经球座 `lootdropper` 抛出 | [[reference/prefabs/carnival-tokens]]；[球座发奖](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L186-L221) |
| 资源：`anim/carnivalgame_golfgame_turf.zip`、`anim/carnivalgame_golfgame_kits.zip`、脚本 `carnivalgame_golf_meshdata.lua` | bank/build 同名 turf，套装用 kits bank，物理网格取 `COURSE_MESHES` | 原版复用；`Asset("SCRIPT")` 声明网格数据 | [资源声明](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L3-L7)、[网格引入](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L32) |

## 常见陷阱与限制

- **边界：球场本体与球洞／球座的拆除规则不同**——本体无 `workable`／`lootdropper`，走铲除返 kit；球洞／球座构造时 `droprecipeloot=false`，普通状态锤击不返套装，只有设 `customizable` 时才置 true。**锤击与拆解杖返还条件不同**：锤击经 `lootdropper`、受 `droprecipeloot` 约束，且只有锤击自定义球场时，`loot_prefab_spawned` 回调才把生成的 kit 重新 `AddGolfProp` 登记回球场；拆解杖直接查球洞／球座本体的 `DeconstructRecipe`（配方各返 1 个 kit），不读 `droprecipeloot`、走独立生成函数并推 `on_loot_dropped`，不经上述回挂回调（[球洞](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L37-L72)、[球座](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L267-L274)、[拆解杖](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L673)、[掉落](../../../raw/current/scripts/components/lootdropper.lua#L382-L402)）。不要把 B31 装饰的"锤击返套装"照搬到本族。
- **边界：预设球场自带球洞／球座，但玩家并非完全改不动**——预设部件的球洞／球座由球道码生成；`customizable` 球场才由 `SetIsCustomizable` 补默认球洞／球座套装并开放 `prototyper` 树 `CARNIVALGAME_GOLFGAME`（[补件](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L451-L462)）；有难度球场移除任一已登记 `coursepart` 时会把 `difficulty` 清空并转自定义，此后不再发票（[移除](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L77-L97)、[转换](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L90-L94)）。
- **边界：退出不计分**——`CalculateMinigameScore` 要求 `IsGameWon()` 为真；靠 `minigame_endtime` 到时自然结束但球未进洞时得 0 分，球座不发票（[早退](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L243)）。
- **误区：相机焦点不是摆设**——`_camerafocus_custom_handling=true` 时由本场自行 `EnableCameraFocus`，激活／结算分别把焦点指向球座，非本场通用逻辑（[焦点](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L273-L280)、[共同实现](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L15-L31)）。

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivalgame_golfgame.lua`（1035 行）、`carnivalgame_common.lua`（337 行），并读球洞（268 行）、球座（495 行）、球（309 行）、球杆 prefab（80 行）、放置阻挡器（48 行）全文，`golfable`／`golfclub`／`golfpropitem` 组件全文；`lootdropper` 结算段、`tuning` 计分与球洞常量、`recipes` 的球场 kit 与球洞／球座拆解配方、`.po` 四条 kit 名称键；另核对四款球场 kit 及六站体套装配方在 `TECH.CARNIVAL_HOSTSHOP_THREE` 下 `nounlock=true`、自身未带 `require_special_event`（`recipes.lua#L1220-L1229`、`recipe.lua#L211-L217`），并确认球场／球洞／球座构造源码未见 `IsSpecialEventActive`；"无事件门禁"仅指这一配方段，活动商店能否买到套装仍看良羽鸦宿主是否在场（`carnival_host.lua#L208-L214`）。未覆盖：`golfprops`／`golf_shape` 表驱动注册逐项清单与球道码内容、动画实际观感、游戏运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]、[[reference/prefabs/carnivalgame-golf-hole|迷你高尔夫球洞]]、[[reference/prefabs/carnivalgame-golf-tee|迷你高尔夫球座]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
