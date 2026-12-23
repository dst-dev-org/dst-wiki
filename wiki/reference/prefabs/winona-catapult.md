---
title: "薇诺娜的投石机（winona_catapult，俗称薇诺娜炮台）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇诺娜工程投石机的本体／物品／placer、目标选择与发射，以及作为用电设备的供电、待机与元素对齐边界。"
aliases: ["winona_catapult", "winona_catapult_item", "winona_catapult_item_placer", "winona_catapult_projectile", "薇诺娜的投石机", "薇诺娜炮台", "薇诺娜投石机", "winona_catapult_fancy", "winona_catapult_item_fancy", "winona_catapult_item_spike", "winona_catapult_spike"]
tags: [prefab, building, item, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_catapult.lua", "prefabs/winona_catapult_projectile.lua", "stategraphs/SGwinona_catapult.lua", "components/circuitnode.lua", "components/powerload.lua", "tuning.lua", "languages/chinese_s.po", "components/combat.lua", "prefabs/winona_battery_low.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "recipes.lua", "widgets/redux/craftingmenu_skinselector.lua", "item_blacklist.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 薇诺娜的投石机（winona_catapult，俗称薇诺娜炮台）

## 快速判断

- 职责与适用：可部署的工程攻击设施，占 `engineering`／`engineeringbatterypowered` 标签，靠外部电源经电路送入有时限的电力才能激活；未接电时是静止的可锤拆结构。官方名 `WINONA_CATAPULT`＝「薇诺娜的投石机」（[po L354865-L354867](../../../raw/current/scripts/languages/chinese_s.po#L354865-L354867)），「炮台」是需求俗称。[构造 L1010-L1036](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1010-L1036)
- 优先使用：查「电路怎么接／读档谁扫谁／负载怎么回算」一律读 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]；本页只写投石机侧如何接入与例外。查目标选择读下文「目标与发射」。
- 重要副作用：供电到时 `PowerOff` 会移除 `activatable` 并退出主动模式；主动／睡眠两态都通过 `powerload:SetLoad(...,true)` 报告 idle，不能据 `IsIdle` 判断实体已关闭。[L752-L797](../../../raw/current/scripts/prefabs/winona_catapult.lua#L752-L797)、[L848-L873](../../../raw/current/scripts/prefabs/winona_catapult.lua#L848-L873)
- 修改边界：覆盖本体／物品／placer、目标与发射、供电与消耗；投射物 `winona_catapult_projectile` 是已注册实体，但其表现用未注册内部工厂生成，FX 台账已排除，本页只记注册归属与生成链，不把内部工厂写成注册 FX。未做游戏运行验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_catapult` | `fn` 建实体；主模拟端加 `portablestructure`／`health`／`combat`／`workable`／`circuitnode`／`powerload`／`timer`，挂 `SGwinona_catapult`，零秒 `OnInit` 连电 | 无 `fueled`：自身不烧燃料，耗电由连接电源的 `fueled.rate` 体现。注册 [L1286](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1286)，工厂 [L1010-L1179](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1010-L1179) |
| `winona_catapult_item` | `itemfn` 主模拟装 `inventoryitem`／`deployable`／`hauntable`；`OnDeploy` 生成结构后移除自身 | `restrictedtag="handyperson"`，`SetPrefabNameOverride("winona_catapult")`；本版 `MakeInventoryFloatable` 带 `swap_data={bank,anim}`（表现修复，不改机制）。注册 [L1288](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1288)，部署 [L1227-L1237](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1227-L1237) |
| `winona_catapult_item_placer` | `MakePlacer`＋`placer_postinit_fn`，叠接电池范围环与炮台预览 | `deployhelper_key="winona_battery_engineering"`；由 `MakePlacer` 注册，不是 `Prefab(…)`。[L1287](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1287) |
| `winona_catapult_projectile` | 独立文件 `fn` 注册：带 `complexprojectile`（重力／抛射初速／`OnHit`）与 `combat`／`planardamage`，`persists=false` | 注册名在 [winona_catapult_projectile.lua:565](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L565)。实体由状态机**第 21 帧先 `combat:StartAttack()`、再 `SpawnPrefab`** 并 `SetElementalRock`／`SetAoeRadius`／`Launch`（[SG L447-L510](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L510)）；命中（落点爆炸／伤害）是飞行结束后由投射物自己的 `complexprojectile:SetOnHit(OnHit)` 回调处理（[projectile L547](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L547)、[OnHit L363](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L363)），与生成时刻分离。其视觉层来自**未注册内部工厂** `CreateAOEBase`／`CreateProjectileAnim`／`CreateElementalRock`（[projectile L312/L419](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L312)、[catapult L952](../../../raw/current/scripts/prefabs/winona_catapult.lua#L952)），FX 台账已判 excluded，不写成注册 FX。 |

### 投石机皮肤

| 简中名 | 结构皮肤（`winona_catapult`） | 物品皮肤（`winona_catapult_item`） |
|---|---|---|
| 奢华投石机 | `winona_catapult_fancy` | `winona_catapult_item_fancy` |
| 野蛮投石机 | `winona_catapult_spike` | `winona_catapult_item_spike` |

结构皮肤在 `granted_items` 中列出配对物品皮肤，物品皮肤复用对应结构 build。配方按有无 `portableengineer` 分别产出物品或直接建造结构，皮肤选择按产物查询 `PREFAB_SKINS` 及拥有状态。两项物品皮肤在藏品显示黑名单上，且各有 `AddSkinLinkInput` 指回结构皮肤。[逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18611-L18657) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2681-L2690) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L413810-L413827) · [配方](../../../raw/current/scripts/recipes.lua#L304-L313) · [选择器](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) · [配对输入](../../../raw/current/scripts/skins_defs_data.lua#L5099-L5100) · [藏品条目](../../../raw/current/scripts/item_blacklist.lua#L360-L361) · [显示判定](../../../raw/current/scripts/skinsutils.lua#L1453-L1460)

部署与包装换回物品都把当前 `GetSkinBuild()` 和 `skin_id` 交给目标 `SpawnPrefab`。物品回调以对应结构 build 换外观，库存图归一到 `winona_catapult_item_*`。结构回调覆写底座、铲斗等符号，placer 也覆写已链接部分。主模拟未接线时以 `dummy` 藏线，连入电路再取皮肤 build 恢复 `wire`。[部署](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1227-L1236) · [回收生成](../../../raw/current/scripts/prefabs/winona_catapult.lua#L199-L206) · [符号及物品钩子](../../../raw/current/scripts/prefabskin.lua#L544-L596) · [接线恢复](../../../raw/current/scripts/prefabs/winona_catapult.lua#L918-L925)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：circuitnode` | `SetRange(WINONA_BATTERY_RANGE)`／footprint／`rangeincludesfootprint=true`／`connectsacrossplatforms=false`；设备侧 `ConnectTo("engineeringbattery")` 找电源 | 主模拟端；读档 `OnLoad` 只 `ConnectTo(nil)` | [[reference/components/circuitnode]]；[L1114-L1120](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1114-L1120)、[L370-L373](../../../raw/current/scripts/prefabs/winona_catapult.lua#L370-L373)、[L358](../../../raw/current/scripts/prefabs/winona_catapult.lua#L358) |
| `组件：powerload` | 装组件并随主动／睡眠状态 `SetLoad`：睡眠 `WINONA_CATAPULT_POWER_LOAD_SLEEP_MODE=0.05`、主动 `..._IDLE=0.1`，两处都传 idle=true | 状态切换处赋值，**不通知电源**；靠 `OnCircuitChanged` 广播 | [[reference/components/powerload]]；[L752-L796](../../../raw/current/scripts/prefabs/winona_catapult.lua#L752-L796)、[tuning L3702-L3703](../../../raw/current/scripts/tuning.lua#L3702-L3703) |
| `组件：combat／brain` | `SetRetargetFunction(1,RetargetFn)`、`SetKeepTargetFunction`、`ShouldAggro`；主动态装 `brain`，睡眠态撤掉并清目标 | 仅 `_powertask` 存在且主动时索敌 | [L1096-L1101](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1096-L1101)、[L752-L796](../../../raw/current/scripts/prefabs/winona_catapult.lua#L752-L796) |
| `SG／Brain：SGwinona_catapult` | 进入 `attack` 状态时先重查邻接电源决定当前弹种与消耗，再把元素传给宿主 `OnStartAttack`（写 `_element` netvar、续 `active_time`）；第 21 帧才先 `combat:StartAttack()` 再生成并发射投射物 | 两个时刻不同：前者在状态 `onenter`，后者在 21 帧时间轴；客户端按 netvar 同步元素表现 | [SG onenter 重查 L337-L428](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L337-L428)、[SG 21 帧 L447-L510](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L510)、[OnStartAttack L996-L1008](../../../raw/current/scripts/prefabs/winona_catapult.lua#L996-L1008) |
| `API／数据：元素对齐` | `OnCircuitChanged` 查邻居 `CheckElementalBattery()` 的 `horror`／`brilliance`（且非空、未超载）写 `_poweralignment=shadow/lunar/hybrid`／0 | `HasPowerAlignment` 读取该净变量供元素齐射预览与客户端校验；当前弹种与消耗**另在攻击状态入场时重查**邻接电源决定，不由该变量驱动 | [L723-L750](../../../raw/current/scripts/prefabs/winona_catapult.lua#L723-L750)、[HasPowerAlignment L723-L730](../../../raw/current/scripts/prefabs/winona_catapult.lua#L723-L730)、[SG 入场重查 L337-L428](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L337-L428)、[remote 客户端校验 L112-L132](../../../raw/current/scripts/prefabs/winona_remote.lua#L112-L132) |
| `关联 Prefab：winona_battery_sparks` | 连线／断线时 `DoWireSparks` 生成火花跟随 `wire` 符号 | 非 `POPULATING` 才播；注册与清理归 FX 页 | [[reference/prefabs/winona_battery_high_shatterfx]]；[L906-L950](../../../raw/current/scripts/prefabs/winona_catapult.lua#L906-L950) |
| `资源：动画 bank` | 本体／物品用 `winona_catapult`；投射物与炮口石层用 `winona_catapult_projectile` | 皮肤走 `OverrideItemSkinSymbol("wire",...)`；不分发游戏资源 | [L1034-L1038](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1034-L1038)、[L922-L925](../../../raw/current/scripts/prefabs/winona_catapult.lua#L922-L925) |

## 典型接入

### 目标选择与发射

- 自动换靶（`RetargetFn`）：`SetActiveMode(true)` 装回 `combat` 的 retarget 任务（`period=1` 秒）；该周期任务只在**主动模式且实体未睡**时存在——睡眠时 `combat:OnEntitySleep` 取消、唤醒时 `OnEntityWake` 按 `retargetperiod` 重建（[SetActiveMode L785](../../../raw/current/scripts/prefabs/winona_catapult.lua#L785)、[combat L273-L302](../../../raw/current/scripts/components/combat.lua#L273-L302)）。候选须带 `_combat`、不带 `INLIMBO/player/engineering/eyeturret`、可见、`CanTarget` 通过，且必须是「已被某玩家锁定／正锁定本炮台／正在锁定某玩家」三者之一，避免炮台抢走无关仇恨；太近目标只留作回退候选。[L102-L147](../../../raw/current/scripts/prefabs/winona_catapult.lua#L102-L147)
- 继续持有目标（`ShouldKeepTarget`）：只有三条——处于主动模式、`combat:CanTarget(target)` 通过、目标在 `MAX_RANGE + KEEP_TARGET_BUFFER + 目标物理半径` 内；**不含元素对齐条件，也不含玩家 PVP 门禁**。自动换靶另用 `MAX_RANGE + 物理半径` 上限与 `TARGETING_MIN_RANGE - 物理半径` 下限，太近目标只作回退候选。[IsTargetTooFarOrTooClose L80-L100](../../../raw/current/scripts/prefabs/winona_catapult.lua#L80-L100)、[ShouldKeepTarget L149-L153](../../../raw/current/scripts/prefabs/winona_catapult.lua#L149-L153)、[ShouldAggro 玩家 PVP L159-L164](../../../raw/current/scripts/prefabs/winona_catapult.lua#L159-L164)
- 发射链（区分对象与先后）：①进入 `attack` 状态时，SG 调宿主 `OnStartAttack`，把本帧算出的元素写入 `_element` netvar 并把 `active_time` 续到下一次睡眠延迟（[SG L428](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L428)、[宿主 L996-L1008](../../../raw/current/scripts/prefabs/winona_catapult.lua#L996-L1008)）；②到时间轴第 21 帧，先 `combat:StartAttack()`，再 `SpawnPrefab("winona_catapult_projectile")`，按技能／齐射等级 `SetElementalRock`／`SetAoeRadius` 并 `Launch` 发射（[SG L447-L510](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L510)）；③命中不在 SG 里处理，而是投射物飞行落地后走自身 `complexprojectile` 的 `OnHit` 回调（[projectile L363/L547](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L363)）。对玩家的索敌还受 PVP 开关门控（[L159-L164](../../../raw/current/scripts/prefabs/winona_catapult.lua#L159-L164)）。
- 受击换靶（`OnAttacked`）要求主动模式且有攻击者，`PreventTargetingOnAttacked` 会排除玩家攻击者，也会先将有效飓风归到施法者再检查。距离合格时调用 `SetTarget`，过近或过远时调用 `SuggestTarget`。共享仇恨时传范围参数 15（由 `SpringCombatMod` 调整）和接受上限 10。`ShareTarget` 先对共享目标执行 `ShouldAggro`，再排除自身和已死亡的**接收方邻台**。`ShareTargetFn` 要求接收方带 `catapult` 标签且未睡，有 `IsActiveMode` 方法时还须处于主动模式。满足条件的邻台经自己的 `SuggestTarget` 接受。部署后可自动激活，玩家也可手动激活。[受击](../../../raw/current/scripts/prefabs/winona_catapult.lua#L181-L197)、[邻台筛选](../../../raw/current/scripts/prefabs/winona_catapult.lua#L155-L156)、[共享与接受](../../../raw/current/scripts/components/combat.lua#L188-L217)、[攻击者门禁](../../../raw/current/scripts/standardcomponents.lua#L1540-L1550)、[激活](../../../raw/current/scripts/prefabs/winona_catapult.lua#L803-L846)
- 生效与撤销：目标丢失时 `active_time` 计时恢复；到点 `SetActiveMode(false)` 撤 brain、清目标、装回睡眠负载，若仍有电则 LED 闪烁提示可唤醒。[L172-L197](../../../raw/current/scripts/prefabs/winona_catapult.lua#L172-L197)、[L699-L707](../../../raw/current/scripts/prefabs/winona_catapult.lua#L699-L707)

### 供电与消耗（接入主章节的例外）

- 本设备带 `engineeringbatterypowered`，`OnInit` 用 `ConnectTo("engineeringbattery")`，与电源方向相反；读档 `OnLoad` 取消 `_inittask` 后只 `ConnectTo(nil)`，初始拓扑交由电源 postpass 发现。完整时序与门禁见 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]。[L357-L373](../../../raw/current/scripts/prefabs/winona_catapult.lua#L357-L373)
- 例外：本设备**没有 `fueled`**，食物／燃料消耗完全在电源侧；`AddBatteryPower` 只维护自身 `_powertask`，到时 `PowerOff` 移除 `activatable`，所以「断电」与「睡眠」是两个不同层。[L848-L873](../../../raw/current/scripts/prefabs/winona_catapult.lua#L848-L873)
- 技能加成（速度／AOE／元素）由 `ConfigureSkillTreeUpgrades` 与 `winona_catapultskillchanged` 事件驱动，需工程师本人在线；它们不修改电路连接。[L54-L76](../../../raw/current/scripts/prefabs/winona_catapult.lua#L54-L76)、[L1134-L1140](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1134-L1140)
- 调整与验证：改负载值或半径应接入真实状态切换处，别只给工厂字段一次赋值（本设备的 sleep/idle 负载经 `SetLoad` 赋值、靠 `OnCircuitChanged` 广播触发电源重算，见主章节第 3 节）。电源侧的 0.1 下限只在电源未开 `_noidledrain` 且正在 consuming 时兜底，开了 `_noidledrain` 则按实际负载（可为 0）。未做游戏运行验证。

## 常见陷阱与限制

- **「连上电」不等于「正在攻击」，「主动」也不等于「每秒换靶」。** 有 `_powertask` 只够装回 `activatable` 供工程遥控唤醒；进入主动模式才装 brain 与 retarget 任务，而 retarget 的每秒周期还要求实体未睡（睡眠时 combat 取消该任务）。睡眠态仍有电力、仍向电源报负载。[L752-L797](../../../raw/current/scripts/prefabs/winona_catapult.lua#L752-L797)、[combat L273-L302](../../../raw/current/scripts/components/combat.lua#L273-L302)
- **投射物表现不是注册 FX。** `winona_catapult_projectile` 是注册实体，但 `CreateAOEBase`／`CreateProjectileAnim`／`CreateElementalRock` 都是未注册内部工厂，随实体生成／移除；不要按其 bank 名去查一个不存在的 FX 注册。[projectile L312/L419](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L312)、[catapult L952-L972](../../../raw/current/scripts/prefabs/winona_catapult.lua#L952-L972)
- **对齐净变量用于预览，弹种与扣费在攻击入场时确定。** `OnCircuitChanged` 只统计非空、未过载电源报告的 `horror` 和 `brilliance`，两种都没有时 `_poweralignment` 为 0。低档发电机的 `_horror_level > 0` 也可提供暗影对齐。攻击入场时 SG 独立重查邻接电源。仍有合格电源但两种元素都缺席时，走普通弹及其耗能分支。没有任何可耗用的电源时，跳过本次电源扣费。[对齐与读取](../../../raw/current/scripts/prefabs/winona_catapult.lua#L723-L750)、[低档发电机](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L334-L337)、[SG 入场](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L337-L428)
- **别把 idle 当关机、别把 SetLoad 当重算。** 两态都报 idle=true；`SetLoad` 只赋值，重算靠广播 `engineeringcircuitchanged`。[[reference/components/powerload#常见陷阱与限制]]

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验投石机结构与物品皮肤的配对注册、简中名、部署回收和供电线符号。
- 源码审阅：2026-11-16，Steam buildid 26474873；核验三项注册及投射物注册归属、目标／距离门禁、SG 发射链、元素对齐、供电／睡眠状态与读档连接；复用同版 [[reference/components/circuitnode]]／[[reference/components/powerload]] 及 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]] 主章节。本版本文件与聚光灯文件仅有 `MakeInventoryFloatable` 的 `swap_data` 表现修补（见 build-26474873 更新说明 P-1），不触及机制结论。
- 未覆盖：完整技能数值与齐射／元素伤害公式、SG 各状态帧与动画资源、跨分片与平台场景、其他模组对目标／供电回调的组合。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]（供电主章节，本页引用）
- [[reference/prefabs/winona-spotlight]]（同族用电设备，共享供电链）
- [[reference/prefabs/winona_battery_high_shatterfx]]（电线火花 FX 主归属）
- [[reference/components/circuitnode]]、[[reference/components/powerload]]
返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
