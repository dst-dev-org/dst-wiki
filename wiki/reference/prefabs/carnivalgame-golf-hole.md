---
title: "迷你高尔夫旗洞（carnivalgame_golf_hole）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "迷你高尔夫球洞及其部署包、放置预览共 3 个注册：球洞由套装在现有球场内部署、经 OnBuilt 登记为球场的球道部件，带 golfhole 标签供球做进洞判定；球在洞心距离平方严格小于 0.05²、水平速度平方严格小于 0.75²（等于阈值不算进洞）时由球侧推 ms_ongolfscored，普通旗洞显示 FX、球播 ball_in 后自删，虫洞另走入场事件，球洞据此 SetGameWon(true) 并结束小游戏。锤击默认零掉落，只有自定义球场才返旗洞套装。"
aliases: ["carnivalgame_golf_hole", "carnivalgame_golf_hole_kit", "carnivalgame_golf_hole_kit_placer", "迷你高尔夫旗洞", "迷你高尔夫旗洞套装", "高尔夫球洞", "进洞判定", "旗洞"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_golf_hole.lua", "prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_golfball.lua", "prefabs/carnivalgame_common.lua", "prefabs/carnivalgame_golf_tee.lua", "prefabs/staff_common.lua", "components/builder.lua", "components/lootdropper.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 迷你高尔夫旗洞（carnivalgame_golf_hole）

## 快速判断

- 职责与适用：一个文件返回 3 个注册——球洞本体、旗洞套装、放置预览。球洞是**球场的球道部件**，不是独立小游戏：必须先有 [[reference/prefabs/carnivalgame-golfgame|迷你高尔夫球场]]，套装才能在球区内放下本体，`OnBuilt` 把它交给球场 `AddGolfProp`（[注册](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L267-L269)、[挂接](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L55-L62)）。适用需求：查"球洞怎么判定进洞""旗洞套件怎么放""球洞锤了掉什么"。
- 优先使用：进洞判定与计分结算属于 **[[reference/prefabs/carnivalgame-golfgame#玩法主流程与计分|高尔夫玩法主章节]]**，本页只写"球洞这一端接了什么"；玩法顺序（激活→挥杆→进洞→结算→退币）看主章节[状态机](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L50-L89)，本页[进洞判定](#进洞判定)即其中第 4 步的触发点。球洞与球座共同遵守的部署门禁在本页[部署与返还](#部署与返还)。
- 重要副作用：球进洞时**球洞自己不判距离**，判定在球那一侧做（[`OnUpdateRolling`](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L53-L119)）；球洞收到 `ms_ongolfscored` 后才 `SetGameWon(true)`＋`FlagGameComplete`——这是"赢"的唯一落点（[回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L92)）。
- 修改边界：球洞无燃烧逻辑（未调任何 `Make*Burnable`）；锤击链与 B31 装饰**相反**——构造时 `droprecipeloot=false`，普通球场锤击零掉落（见[常见陷阱](#常见陷阱与限制)）。球区物理网格与动画观感未核验。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_golf_hole`（球洞，结构） | `holefn` → Transform／AnimState／SoundEmitter／MiniMap／Light／Network → `SetDeploySmartRadius(MEDIUM/2)` → bank/build 同名 → 打 `structure`／`birdblocker`／`golfhole` 标签、`no_golfgame_rotation_inherit=true` → SetPristine → 主模拟：inspectable／lootdropper(`droprecipeloot=false`)／workable(HAMMER 1 下)／`MakeHauntable`／监听 `onbuilt`／`ms_ongolfscored`／`loot_prefab_spawned` | 类别 `building`；非专用端（`not TheNet:IsDedicated()`）另建 3 个非联网 decal 子实体，主实体构造时隐藏 `light_on` 与这几层贴花、改由独立贴花呈现；挂 `updatelooper` 的 `hole_PostUpdate` 只在当次仍处于 `hole_place` 时同步一次时间轴，随后即卸载该组件。[构造](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L146-L221)、[贴花构造](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L108-L144)、[同步与卸载](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L94-L104)、[标签](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L172-L175) |
| `carnivalgame_golf_hole_kit`（旗洞套装，物品） | `MakeDeployableKitItem(..., "carnivalgame_golf_hole", …, "hole_kit", assets, {size="med",scale=0.77}, {"irreplaceable"}, nil, deployable_data)`：传了 `deployable_data`（自定义部署回调＋加 `golfpropitem`），未传 `stack_size` | 类别 `item`；`deploymode=CUSTOM`、`deployspacing=MEDIUM`；`master_postinit` 给包本体加 `golfpropitem`（[工厂调用](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L268)、[deployable_data](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L231-L247)）。包工厂通用行为见 [[reference/prefabs/carnival-decor#部署包共同口径]] |
| `carnivalgame_golf_hole_kit_placer`（放置预览） | `MakePlacer(..., "hole_idle", …, placer_postinit_fn)` | `placer_postinit_fn` 隐藏 `light_on` 与 decal 层，另建 3 个 decal 作为 placer 子实体 `LinkEntity`（[注册](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L249-L269)） |

名称经简中 `.po` 精确键核验：`STRINGS.NAMES.CARNIVALGAME_GOLF_HOLE`＝迷你高尔夫旗洞、`CARNIVALGAME_GOLF_HOLE_KIT`＝迷你高尔夫旗洞套装（[译名](../../../raw/current/scripts/languages/chinese_s.po#L343180-L343187)）。结构端没有 `SetPrefabNameOverride`。

### 构成

- **三层贴花**：`star_decal`（OnGround，LAYER_BACKGROUND，排序 3）、`hole_decal`（OnGroundFixed，LAYER_BACKGROUND，排序 3，finalOffset 1）、`hole_decal_front`（OnGroundFixed，finalOffset 1）。主实体构造时把这三层和 `light_on` 一并 `Hide`、实际画面改由 3 个独立 decal 子实体呈现（每个 decal 也只显示自己那一层）；这些 decal 只在非专用端生成、`persists=false`。挂载的 `hole_PostUpdate` 在首次执行时若主实体**当时仍处于 `hole_place`**，才把 `hole_place`＋`hole_idle` 时间轴同步给三贴花；无论当时是不是 `hole_place`，这次 PostUpdate 结束都会 `RemoveComponent("updatelooper")`——即只给一次同步机会、随即卸载，与动画是否播完无关（[层定义](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L106-L144)、[同步与卸载在 if 外](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L94-L104)）。
- **光源**：实体自带 `Light`（半径 2、强度 0.55、暖色 `251,240,218`），`OnActivateGame`/`OnDeactivateGame` 被球场调用时经 `DoTaskInTime` 延时开关；`enable_light` 先判 `IsValid()` 以容忍游戏被销毁（[灯参数](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L166-L170)、[开关](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L15-L35)）。
- **连锁礼炮**：自带 `ActivateRandomCannon`——在 12 格内找带 `carnivalcannon`＋`inactive` 标签的礼炮随机一尊 `FireCannon()`（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L6-L13)；礼炮见 [[reference/prefabs/carnival-cannons]]）。

## 进洞判定

判定分两侧，球洞只负责"收到事件后宣布胜利"：

| 环节 | 执行方与事实 | 证据 |
|---|---|---|
| 搜索洞 | 球在地面滚动时 `FindEntity(inst, 0.24, nil, {"golfhole"})`；洞半径常量 `GOLFHOLE_RADIUS=0.24` | [球侧](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L19-L21)、[搜索](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L64-L65) |
| 入洞条件 | 距洞心 `dsq < GOLFHOLE_SCORE_RANGE_SQ`（`0.05²`）且水平速度平方 `< GOLFHOLE_MAX_SCORE_SPEED_SQ`（`0.75²`）时停球、吸到洞心、`OnEnterHole` | [条件](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L66-L82)、[常量](../../../raw/current/scripts/tuning.lua#L9606-L9609) |
| 洞外引导 | 未达入洞条件但仍在 0.24 内时用 `Remap(dsq/GOLFHOLE_RSQ, 0,1, 0.7, 0.4)` 把球速向洞心方向收敛（吸力随距离减弱），这不是入洞、只是辅助 | [引导](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L84-L96) |
| 事件 | `OnEnterHole` 先把球标 `_inhole=true`，再按 prefab 分支：**普通旗洞** `carnivalgame_golf_hole`——球 `Show("FX")`、播 `ball_in`、`persists=false`、监听 `animover` 执行 `inst.Remove`（球最终由自身动画结束回调移除），并向洞推 `ms_ongolfscored`；**虫洞** `carnivalgame_golfprop_wormhole(_limited)`——球 `Hide("FX")`、播 `ball_in`、`animover` 只执行 `inst.Hide`（不删除、也不设 `persists=false`），推 `ms_golfballentered`（**不算进洞、不触发得分**）。两分支 FX 一显一隐，不可混写 | [OnEnterHole 两分支](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L37-L51) |
| 宣布胜利 | 球洞 `OnScored` 播 `hole_hit`→`hole_idle`、放 `hole_score` 音效；若所属 `golfgame._minigametask` 仍在，把 `minigame_endtime` 兜底设为 `GetTime()+1`，再延时 7 帧 `FinishGame` → `SetGameWon(true)`＋`FlagGameComplete()` | [回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L82-L92)、[FinishGame](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L80) |

> 时序要点：`FlagGameComplete` 在主章节的 common 流程里先 `SetIsOutro`、`RemoveGameItems`；球座的 `ClearGolfBall` 对带 `_inhole` 的入洞球**不调用 `Remove`、也不掉 `dirt_puff`**，只清掉未入洞的球（[清理](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L153-L170)）。放过之后球的最终去向按进洞分支不同，不能笼统归为播完自删：**普通旗洞**的球 `ball_in` 播完由自身 `animover` 回调 `Remove`（[两分支](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L37-L51)）；**虫洞**的球 `animover` 只执行 `Hide`、不删除，另由传送口约 2–3 秒后（`2 + math.random()`）尝试 `SpitOutAt` 吐出（[球侧](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L37-L51)、[吐出](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1164-L1193)）。球洞的 `inst.golfgame` 引用仍有效；`SetGameWon(true)` 是 `CalculateMinigameScore` 不返回 0 的前提（[[reference/prefabs/carnivalgame-golfgame#计分与结算]]）。`OnScored` 和延时 `FinishGame` 都检查所属球场与 `_minigametask` 是否仍存在。超时进入 outro 时，`FlagGameComplete` 把计时任务换成发奖任务，发奖后又换成关台任务。实际关台才取消任务并把字段置 `nil`，此后 `FinishGame` 的守卫失败，不宣布胜利。这个守卫也可以在 outro 阶段成立。[进洞回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L92)、[超时与任务换接](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L54-L78)、[实际关台](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L122-L144)。

## 部署与返还

- **部署门禁（部件套装）**：`custom_candeploy_fn` 在部署端从 `deployer.replica.builder:GetCurrentPrototyper()` 取当前 prototyper，要求其 `prefab=="carnivalgame_golfgame"`，再调球场的对外 API `golfgame:IsInGolfArea(x,z)` 判落点、用 `IsDeployPointClear`（忽略 `GOLFGAME_DEPLOY_IGNORE_TAGS`）判空位（[判定](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L227-L247)）。`IsInGolfArea` 挂在球场实体上、接**世界坐标**：`inst.IsInGolfArea=IsWorldCoordsInGolfArea`，内部先减球场原点再按旋转矩形边界判定（[API 赋值](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L798)、[坐标转换](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L137-L145)）。该 prototyper 只在**自定义球场**由 `SetIsCustomizable` 装上 prototyper＋playerprox，玩家进区域时 `UsePrototyper` 指向球场、经 `OverrideCanUsePrototyper` 做区域资格校验，builder 再核其有效且 `CanUsePrototyper` 才认作当前制作站（[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L431-L451)、[区域资格](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L415-L420)、[builder 判定](../../../raw/current/scripts/components/builder.lua#L239-L251)）；预设球场无此套、部件仍由球场自带。这与**球场本体套装**的部署净空不同：后者用半径 10.2 的旋转矩形过滤＋逐格 `IsAboveGroundAtPoint`＋`CanDeployAtPoint`（[球场套装门禁](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L898-L931)），别把两套门禁混写。球座用与球洞同一套部件门禁与忽略标签表（源码注释要求与 `recipes.lua` 同步，[注释](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L225-L226)）。
- **挂接**：`OnBuilt` 从 `data.deployable.golfgame` 取所属球场并 `AddGolfProp`；此后 `PREFABS_TO_TRACK` 把 `carnivalgame_golf_hole` 记为 `golf_hole`，球场据此判断 `CanStartGame`（必须球座与球洞都在，[门槛](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L371-L374)）。
- **锤击／返还链（本页关键反例）：两条路径判定不同**：
  - **锤击（`workable`）**：`OnHammered` → `lootdropper:DropLoot()` → `collapse_small`（wood）→ `Remove()`；`OnHit` 播 `hole_hit`→`hole_idle`（[锤击](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L37-L48)）。`DropLoot` 的掉落表来自 `GenerateLoot`，**受 `droprecipeloot` 约束**：构造时 `droprecipeloot=false` 且从未 `SetLoot`，默认读不到 `AllRecipes["carnivalgame_golf_hole"]`、掉落表为空 → **普通球场锤击零掉落**（只有 collapse 特效）；只有 `SetIsCustomizable()` 置 `true`（[设置](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L50-L53)）才按 `DeconstructRecipe("carnivalgame_golf_hole",{kit×1})` 结算，`ceil(1×HAMMER_LOOT_PERCENT 0.5)=1` 个套装（[配方](../../../raw/current/scripts/recipes.lua#L1609)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L161)）。
  - **拆解杖（`staff_common.destroystructure`）**：门禁是 `AllRecipes[target.prefab]` 存在且未 `no_deconstruction`（[调用](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673)），**不读 `droprecipeloot`**，故**普通球场也能用拆解杖拆出 1 个 kit**——与锤击"普通球场零掉落"是两套独立判定，不可互推；数量取配方 `ingredients` 的 `kit×1`。它走 staff_common 自己的 `SpawnLootPrefab`，只推 `on_loot_dropped`、**不推 `loot_prefab_spawned`**（[生成](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)）。
  - **球场回挂触发条件**：只有上面**锤击自定义球场**那条经 `lootdropper:SpawnLootPrefab` 推 `loot_prefab_spawned`（[事件](../../../raw/current/scripts/components/lootdropper.lua#L382-L402)），球洞的 `OnLootPrefabSpawned` 才把 kit 重新 `AddGolfProp` 回球场（[监听](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L64-L72)）；拆解杖走 `on_loot_dropped`、不触发本页监听，掉出的 kit 不会自动回挂。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `golfhole` 标签 | 加入 pristine 标签，供球 `FindEntity` 搜索进洞目标 | 构造期、两端可见 | [标签](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L174)、[球侧搜索](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L19) |
| 组件：`lootdropper` | `droprecipeloot` 在 `false`／customizable 时 `true` 间切换，决定锤击是否掉套装 | 主模拟 | [默认](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L199-L200)、[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L50-L53) |
| 组件：`workable` | HAMMER、1 下、`SetOnFinishCallback(OnHammered)`／`SetOnWorkCallback(OnHit)` | 主模拟 | [工作](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L202-L206) |
| 组件：`golfpropitem` | 套装 `master_postinit` 加；用于出界回弹（由球场设 XZ 边界） | 部署包本体、主模拟 | [配置](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L235-L237)、[组件](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L108-L119) |
| 关联 Prefab：`carnivalgame_golfgame` | 部署时作为 `prototyper` 门禁，`OnBuilt` 时 `AddGolfProp`；进洞回调调它的 `SetGameWon`／`FlagGameComplete` | 主模拟 | [[reference/prefabs/carnivalgame-golfgame]]；[门禁](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L240-L243) |
| 关联 Prefab：`carnivalgame_golfball` | 收到球的 `ms_ongolfscored`；不直接读球的位置 | 主模拟，事件跨实体 | [[reference/prefabs/carnivalgame-golfgame#玩法主流程与计分]]；[事件](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L217) |
| 资源：`anim/carnivalgame_golf_tee.zip`、bank/build `carnivalgame_golf_hole` | 文件 `assets` 声明的 ANIM 是 **tee** 包，而 bank/build 用 **hole** 名——按源码原样记录，未验证资源是否另有拆包 | 两端可见 | [assets](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L1-L4)、[bank](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L158-L159) |

## 常见陷阱与限制

- **误区：球洞自己判定"进洞没有"**——判定（距离＋速度）在球一侧 `OnUpdateRolling` 完成，球洞只收 `ms_ongolfscored`；把判定逻辑搬进球洞会丢失虫洞分支与球速门槛。[球侧](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L64-L82)
- **边界：锤击零掉落是默认、返套装是自定义**——与 B31 装饰件"构造即 `droprecipeloot=true`、锤 1 下返 1 个套装"不同，本页构造时显式 `false`，普通难度球场锤球洞**什么也不掉**；只有 customizable 球场返 1 个旗洞套装。照抄 B31 口径会写反。[默认](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L199-L200)、[设置](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L50-L53)
- **误区：拆解杖返还与锤击不是一回事**——拆解杖走 `staff_common.destroystructure`，只查 `AllRecipes["carnivalgame_golf_hole"]` 的 `DeconstructRecipe`、看配方 `no_deconstruction`，**不读 `droprecipeloot`**：普通球场锤击零掉落，但拆解杖照样拆出 1 个 kit；它用独立 `SpawnLootPrefab` 推 `on_loot_dropped`，不推 `loot_prefab_spawned`，所以也不触发本页 `OnLootPrefabSpawned` 的球场回挂。二者门禁、生成函数、回挂触发都不同，不能说"与 customizable 锤击同源"（[拆解调用](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673)、[事件差异](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)、[配方](../../../raw/current/scripts/recipes.lua#L1609)）。燃烧方面：球洞族没有任何 `Make*Burnable`，整条烧毁路径都不存在、也不产生 `burnt` 标签；对照 B31 装饰四族虽调 `MakeMediumBurnable`，但同样没传 `structure=true`，烧尽走 `DefaultBurntFn`（地面掉 1 ash、海面不掉）后即 `Remove`、不加 `burnt`，故 lootdropper 的 `BURNT_HAMMER_LOOT_PERCENT 0.25` 与『`burnt` 且随机 <.4 投 charcoal』两段在 B31 四族里同样是死代码（见 [[reference/prefabs/carnival-decor#部署包共同口径]]），不是可达的『装饰页燃烧分族』，不要套到球洞。
- **边界：文件名与资源名不一致**——源码 `assets` 用的是 `anim/carnivalgame_golf_tee.zip`，bank/build 却是 `carnivalgame_golf_hole`；`carnivalgame_golf_tee.lua` 也反向引用了 `golf_hole.zip`。这是同厂两文件互引资源，未验证包名是否对应，不能据文件名推断资源归属。[assets](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L1-L4)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivalgame_golf_hole.lua`（268 行）全文，并读球（309 行）的进洞判定、`carnivalgame_golfgame.lua` 的 `AddGolfProp`／`CanStartGame`／部署门禁、`carnivalgame_common.lua` 的结算链、`lootdropper` 的 `GenerateLoot`／`DropLoot`／`SpawnLootPrefab`、`recipes.lua` 的旗洞拆解配方、`tuning.lua` 的 `GOLFHOLE_*` 常量、`.po` 两条名称键；另对照 `carnival-decor` 页烧毁结论，核对 `standardcomponents.lua` 的 `DefaultBurntFn`（L18–L44）与 `lootdropper.lua` 的 `burnt` 分支（L145–L147／L252–L253）。未覆盖：动画实际观感、资源包归属、游戏运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnivalgame-golfgame|迷你高尔夫球场（玩法主章节）]]、[[reference/prefabs/carnivalgame-golf-tee|迷你高尔夫球座]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]。
