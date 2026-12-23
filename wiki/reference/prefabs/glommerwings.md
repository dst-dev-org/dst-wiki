---
title: "格罗姆翅膀（glommerwings）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "格罗姆死亡掉落的单注册物品：死亡掉落通常含 1 个，成尸时先存尸体再按条件释放；基础 90 燃料值，投料时按湿标记、倍率与接收方容量结算；点燃后 7.5 秒成灰；落海增湿、作祟只弹飞；无配方、烤制或锅料入口。"
aliases: ["glommerwings", "格罗姆翅膀", "格罗姆的翅膀", "格罗姆掉落", "翅膀燃料"]
tags: [prefab, item, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/glommerwings.lua", "prefabs/glommer.lua", "prefabs/corpses.lua", "prefabs/firepit.lua", "stategraphs/SGglommer.lua", "brains/glommerbrain.lua", "stategraphs/commonstates.lua", "stategraph.lua", "components/lootdropper.lua", "components/fuel.lua", "components/fueled.lua", "components/floater.lua", "components/inventoryitem.lua", "components/inventoryitemmoisture.lua", "components/burnable.lua", "components/propagator.lua", "components/hauntable.lua", "components/cooker.lua", "containers.lua", "components/corpsepersistmanager.lua", "components/mutatedbuzzardmanager.lua", "components/health.lua", "components/map.lua", "entityscript.lua", "componentutil.lua", "standardcomponents.lua", "physics.lua", "simutil.lua", "mainfunctions.lua", "actions.lua", "class.lua", "cooking.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 格罗姆翅膀（glommerwings）

## 快速判断

- 职责与适用：`prefabs/glommerwings.lua` 的唯一注册，可拾取物品；只在格罗姆死亡时产出，用途是燃料与可燃物；没有制作配方、烤制或锅料入口，烧尽产灰是唯一转换。[注册](../../../raw/current/scripts/prefabs/glommerwings.lua#L6-L40)
- 优先使用：查掉落与成尸看[获得与落地](#获得与落地)；查燃料、湿度、上限与燃烧看[数值与燃烧](#数值与燃烧)；查作祟与漂浮看[关联机制导航](#关联机制导航)。
- 重要副作用：作燃料会整件消耗，基础 90 固定；投料时按湿标记、倍率与接收方容量结算；点燃后 7.5 秒烧尽（地面 1 份灰、海面不产）；未持有落海会增湿到至少 75，投料时仍湿则贡献乘 0.75，干燥到阈值以下恢复干口径。[取用](../../../raw/current/scripts/components/fueled.lua#L197-L230)、[烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[增湿](../../../raw/current/scripts/components/floater.lua#L167-L197)、[干燥](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L150-L159)
- 修改边界：只覆盖物品本体。格罗姆本体、花与雕像见 [[reference/prefabs/glommer-flower]]，黏液物品侧见 [[reference/prefabs/glommer-were-ember]]；尸体不展开。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `glommerwings` | `fn()`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank／build `glommer_wings`、播 `idle` → `MakeInventoryFloatable(inst, "small", nil, 0.8)` → `SetPristine()` → 端分界；主模拟依次挂 `inspectable`／`inventoryitem`（默认启用湿度）→ `fuel`（90）＋`MakeSmallBurnable`（7.5 秒）＋`MakeSmallPropagator` → `MakeHauntableLaunch`。尾部 `Prefab("glommerwings", fn, assets)` 省略第四个参数，没有预载表。[工厂](../../../raw/current/scripts/prefabs/glommerwings.lua#L6-L40)、[端分界](../../../raw/current/scripts/prefabs/glommerwings.lua#L23-L25) | 单注册、无变体、无皮肤；工厂自身无 `AddTag`，标签由组件构造当刻附带（如 `fuel` 加 `BURNABLE_fuel`，仅主模拟）。组件集合中没有 `stackable`／`perishable`／`edible`／`tradable`／`cookable`／`equippable`：一格一件、不腐坏、不能吃、无金值、不能装备；也未登记为 `cooking` 原料。资源只有 `anim/glommer_wings.zip`，动画 `idle`。[资源](../../../raw/current/scripts/prefabs/glommerwings.lua#L1-L4)、[fuel 标签](../../../raw/current/scripts/components/fuel.lua#L1-L19)、[setter](../../../raw/current/scripts/class.lua#L36-L44)、[构造期赋值](../../../raw/current/scripts/class.lua#L181-L194) |

- 名称核验：`STRINGS.NAMES.GLOMMERWINGS` 为 **格罗姆翅膀**（Glommer's Wings），键名与注册名同名，`NAMES` 键在 po 中只有这一处；另有角色 `DESCRIBE.GLOMMERWINGS` 键，不参与物品名。[po](../../../raw/current/scripts/languages/chinese_s.po#L346074-L346077)

## 获得与落地

预载声明只保证随格罗姆加载，掉落表只是数据，真正结算发生在死亡状态里，三段要分开看。

| 环节 | 实际内容 | 证据 |
|---|---|---|
| 预载声明 | `glommer.lua` 顶部 `prefabs` 表列 `glommerfuel`、`glommerwings`、`monstermeat`、`glommercorpse`、`globalmapiconunderfog`，作为 `Prefab("glommer", ...)` 的第四个参数；声明不等于生成。 | [表](../../../raw/current/scripts/prefabs/glommer.lua#L7-L15) |
| 掉落表 | `SetSharedLootTable('glommer', {...})`：3×`monstermeat`、1×`glommerwings`、2×`glommerfuel`，六条概率全为 1.00。 | [表](../../../raw/current/scripts/prefabs/glommer.lua#L19-L27) |
| 接线 | `inst.components.lootdropper:SetChanceLootTable('glommer')` 只记录表名，不复制表内容。 | [接线](../../../raw/current/scripts/prefabs/glommer.lua#L122-L123) |
| 实际结算 | `SGglommer` 注册 `CommonHandlers.OnDeath()` 与 `has_corpse_handler = true`；通用 `death` 状态的 `onenter` 调 `inst:DropDeathLoot()`。 | [SG](../../../raw/current/scripts/stategraphs/SGglommer.lua#L16-L16)、[corpse 标记](../../../raw/current/scripts/stategraphs/SGglommer.lua#L214-L238)、[death](../../../raw/current/scripts/stategraphs/commonstates.lua#L1447-L1466) |

- 数量：`1.00` 在 `LootDropper:GenerateLoot` 里走 `chance >= 1.0` 分支直接插入，不掷骰、不过 `TryLuckRoll`，所以正常走 `death` 状态时，正常生成的掉落列表固定含 1 个翅膀，幸运值不改变数量；成尸时 `ProcessCorpseLoot` 对每个 prefab 至少保留 1 个（`math.max(1, ...)`），`corpse_loot` 也随存档保留。[结算](../../../raw/current/scripts/components/lootdropper.lua#L214-L226)、[折算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L487)、[存档](../../../raw/current/scripts/prefabs/corpses.lua#L96-L96)、[读档](../../../raw/current/scripts/prefabs/corpses.lua#L135-L137)
- 落点：`EntityScript:DropDeathLoot()` 在 `health.is_corpsing` 为真时把战利品 `StoreLoot` 进实体的 `deathloothandler`（成尸后再转成 `corpse.corpse_loot`），否则 `lootdropper:DropLoot` 直接落地。`is_corpsing` 取自死亡瞬间的 `CanEntityBecomeCorpse`：需 SG 有 `corpse` 且未标 `nocorpse`、死亡时不在燃烧，并命中 `corpsepersistmanager:ShouldRetainCreatureAsCorpse` 的持久化源（含 `MAX_CORPSES` 门）——原版对格罗姆只有变种秃鹫的 `CorpsePersistFn`：`IsOnOcean(true)` 判不过（船面同样按海洋地块），且非「`insect`＋小型标签」、非秃鹫，并满足该点变种秃鹫种群 > 0 **或** 附近 25 内有管理器追踪的变种秃鹫／盘旋影子；普通秃鹫不触发。月变异两分支需 SG 有 `corpse_lunarrift_mutate`／`corpse_prerift_mutate`（`SGglommer` 未添加），`forcecorpse` 原版无设置点。[取值](../../../raw/current/scripts/components/health.lua#L589-L592)、[分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[转移](../../../raw/current/scripts/componentutil.lua#L1579-L1579)、[判定](../../../raw/current/scripts/componentutil.lua#L1546-L1561)、[状态门](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[持久化源](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L393)、[距离](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L183-L197)、[范围常量](../../../raw/current/scripts/tuning.lua#L9093-L9095)、[船面](../../../raw/current/scripts/components/map.lua#L105-L109)、[容量](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L96)、[注册](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L406-L409)
- 不掉的路径：`flyaway` 在第 5 秒 `inst:Remove()`（脑发 `GOHOME` 后走这条），决定离场（`ShouldLeaveWorld`）后，离屏休眠的 `OnEntitySleep` 直接 `Remove()`；两者都不进死亡状态，不调 `DropDeathLoot`。[flyaway](../../../raw/current/scripts/stategraphs/SGglommer.lua#L193-L210)、[离屏](../../../raw/current/scripts/prefabs/glommer.lua#L43-L47)、[脑](../../../raw/current/scripts/brains/glommerbrain.lua#L32-L32)

## 数值与燃烧

时间基准：`seg_time`＝30 秒。[基准](../../../raw/current/scripts/tuning.lua#L19-L20)

| 项目 | 定义 | 结算与条件 |
|---|---|---|
| 燃料值 | `fuel.fuelvalue = TUNING.MED_LARGE_FUEL`＝`seg_time×3`＝90；类型默认 `FUELTYPE.BURNABLE`。[常量](../../../raw/current/scripts/tuning.lua#L1686)、[类型](../../../raw/current/scripts/components/fuel.lua#L10-L14) | 90 是基础贡献值；实际结果还受燃料类型门、`bonusmult`、湿倍率、技能倍率与接收方容量影响（见下行）。 |
| 取用与上限 | `fueled:TakeFuelItem` 先要求接收方接受该燃料类型并通过自定义门；计算 `fuelvalue × bonusmult × mult × 湿倍率 × 技能倍率` 后 `DoDelta` 把余量夹到 `maxfuel`，成功仍整件 `Remove()`。[接收门](../../../raw/current/scripts/components/fueled.lua#L169-L175)、[取用](../../../raw/current/scripts/components/fueled.lua#L197-L230)、[上限](../../../raw/current/scripts/components/fueled.lua#L305-L328) | `rate` 默认 1/秒；**90／67.5** 是未截断的基准燃料单位（非湿 90、湿 90×0.75），仅在 `bonusmult`、`mult`、`masterymult` 均为 1 时成立；只有有效消耗率（`rate × rate_modifiers`）为 1 时，才分别折算为约 90／67.5 秒。石头火坑 `bonusmult=2` 且有 `FIREPIT_FUEL_MAX`，雨中 `rate` 提高；只剩 30 容量且通过取用门时，实际至多加 30，翅膀仍消耗。[速率](../../../raw/current/scripts/components/fueled.lua#L89-L89)、[湿惩罚](../../../raw/current/scripts/tuning.lua#L1681)、[火坑](../../../raw/current/scripts/prefabs/firepit.lua#L210-L222)、[雨中](../../../raw/current/scripts/prefabs/firepit.lua#L41-L43)、[倍数](../../../raw/current/scripts/tuning.lua#L1707-L1710) |
| 自燃时长 | `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`＝`seg_time×0.25`＝7.5 秒，是正常连续燃烧的配置时长。[常量](../../../raw/current/scripts/tuning.lua#L1691)、[工厂](../../../raw/current/scripts/standardcomponents.lua#L166-L176) | 邻火越过闪点（5–10）先经 `DefaultIgniteFn`→`StartWildfire` 进入闷烧：闷烧计时受附近热量加速、雨可延长或终止，到期 `Ignite` 才点燃，点燃后按 7.5 秒排 `DoneBurning`；受控燃烧热源越过闪点时不触发该传播回调。烧尽走 `DefaultBurntFn`：非海面生成 1 份 `ash` 后 `inst:Remove()`；燃烧期间 `persists` 置假，扑灭恢复。[闪点](../../../raw/current/scripts/components/propagator.lua#L137-L164)、[回调](../../../raw/current/scripts/standardcomponents.lua#L6-L9)、[闷烧](../../../raw/current/scripts/components/burnable.lua#L212-L287)、[点燃](../../../raw/current/scripts/components/burnable.lua#L352-L414)、[烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[点燃持久](../../../raw/current/scripts/standardcomponents.lua#L12-L16) |
| 传热与灼伤 | `MakeSmallPropagator`：`flashpoint` 5–10、`heatoutput` 3–5、`propagaterange` 3–5、`damagerange` 2、`damages = true`。[工厂](../../../raw/current/scripts/standardcomponents.lua#L202-L215) | 自身燃烧时，传播与灼伤半径春季乘 `SPRING_FIRE_RANGE_MOD=0.67`（灼伤 1.34），距离比较为严格 `<`；只对同时带 `propagator`、有 `health`、`vulnerabletoheatdamage ~= false` 的对象在有效半径内调用 `DoFireDamage`。距火源 1.5 的对象常态进距离门、春季越界；无敌、火伤倍率 ≤0、持续火伤启动延迟都影响实际扣血。[传播](../../../raw/current/scripts/components/propagator.lua#L183-L233)、[春季](../../../raw/current/scripts/tuning.lua#L2344-L2346)、[扣血](../../../raw/current/scripts/components/health.lua#L195-L235) |
| 漂浮与湿度 | `MakeInventoryFloatable(inst, "small", nil, 0.8)`；`floater` 在端分界前挂载。[工厂](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584)、[挂载](../../../raw/current/scripts/prefabs/glommerwings.lua#L19-L19) | **主模拟**：未被持有且落在触发漂浮的海面时，`OnLandedServer` 调 `MakeMoistureAtLeast(OCEAN_WETNESS=75)` 并压低温度上限；翅膀没有 `likewateroffducksback` 免湿标签，75 > 干燥阈值 15 即 `iswet`，取用时乘 `WET_FUEL_PENALTY=0.75`。**客户端**只按同步的落海标记播漂浮动画，不跑湿度结算；splash 由主模拟生成。[海面](../../../raw/current/scripts/components/floater.lua#L129-L132)、[增湿](../../../raw/current/scripts/components/floater.lua#L167-L197)、[客户端](../../../raw/current/scripts/components/floater.lua#L201-L217)、[湿标记](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L133-L143)、[海水](../../../raw/current/scripts/tuning.lua#L85-L88)、[阈值](../../../raw/current/scripts/tuning.lua#L2940-L2942)、[燃料](../../../raw/current/scripts/components/fueled.lua#L209-L212) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inspectable` | 提供检查名与描述，名称由 `SetPrefabName` 取 `STRINGS.NAMES.GLOMMERWINGS` | 仅主模拟；没有自定义 `getstatus`，不显示鲜度等状态 | [接线](../../../raw/current/scripts/prefabs/glommerwings.lua#L27-L27)、[取名](../../../raw/current/scripts/entityscript.lua#L840-L844)；[[reference/components/inspectable]] |
| 组件：`inventoryitem` | 可拾取、进背包；默认启用湿度（`EnableMoisture(true)`），未挂 `stackable` | 仅主模拟；湿度由 `inventoryitemmoisture` 结算 | [接线](../../../raw/current/scripts/prefabs/glommerwings.lua#L28-L28)、[默认湿度](../../../raw/current/scripts/components/inventoryitem.lua#L87-L89)；[[reference/components/inventoryitem]] |
| 组件：`floater` | 主模拟落海增湿／降温并生成 splash；客户端播漂浮动画 | 仅未持有且宿主未休眠时生成 splash；增湿后影响燃料贡献 | [接线](../../../raw/current/scripts/prefabs/glommerwings.lua#L19-L19)、[落海](../../../raw/current/scripts/components/floater.lua#L167-L197)、[客户端](../../../raw/current/scripts/components/floater.lua#L201-L217)；[[reference/components/floater]] |
| 组件：`fuel` | 基础 90；受类型门、倍率、湿倍率与接收方容量影响 | 仅主模拟；取用后整件 `Remove()` | [[reference/components/fuel#关键接口]]；[取用](../../../raw/current/scripts/components/fueled.lua#L197-L230) |
| 组件：`burnable` | `MakeSmallBurnable`：邻火先闷烧，点燃后 7.5 秒烧尽成灰 | 仅主模拟；海面上不产灰 | [[reference/components/burnable#关键接口]]；[闷烧](../../../raw/current/scripts/components/burnable.lua#L212-L287)、[烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44) |
| 组件：`propagator` | `MakeSmallPropagator`：接受热量，闪点后进入闷烧／点燃并传热；春季半径 0.67 | 仅主模拟；闪点与热输出带随机量 | [[reference/components/propagator]]；[工厂](../../../raw/current/scripts/standardcomponents.lua#L202-L215)、[闪点](../../../raw/current/scripts/components/propagator.lua#L137-L164) |
| 组件：`hauntable` | `MakeHauntableLaunch`：共享回调不再抽概率，直接调用 `Launch`；`Launch` 还要求活动物理与非空作祟者，成功才抛出（水平 3＋0–2、垂直 10）并清落地标记 | 仅主模拟；未弹飞也返回真、冷却 3 秒；不点燃、不换名、不损毁 | [[reference/components/hauntable#按效果选工厂]]；[工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[Launch](../../../raw/current/scripts/physics.lua#L64-L80)、[常量](../../../raw/current/scripts/tuning.lua#L3054-L3075) |
| 关联 Prefab：`glommer` | 唯一产出宿主：预载声明＋掉落表＋死亡结算 | 掉落只在死亡路径；飞走／离屏自删不掉 | [表](../../../raw/current/scripts/prefabs/glommer.lua#L19-L27)；[[reference/prefabs/glommer-flower]] |
| 关联 Prefab：`glommerfuel` | 同表同批产物，基础列表每次 2 个（尸体按余肉折算可少于 2，至少 1） | 同为格罗姆死亡掉落，物品侧数值见黏液页 | [折算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)；[[reference/prefabs/glommer-were-ember]] |
| 关联 Prefab：`glommercorpse` | 成尸时承载战利品；持久化条件解除后由检查任务触发 `DoErode` 释放，或被啃空释放；复查每轮至多 200，超额撤源 | 成尸条件与丢失入口见[获得与落地](#获得与落地)；尸体本体不在本页 | [判定](../../../raw/current/scripts/componentutil.lua#L1546-L1561)、[检查](../../../raw/current/scripts/components/corpsepersistmanager.lua#L103-L126)、[释放](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172) |
| 资源：`anim/glommer_wings.zip` | bank／build 均为 `glommer_wings`，动画 `idle` | 原版资源，不随页分发 | [资源](../../../raw/current/scripts/prefabs/glommerwings.lua#L1-L4) |

## 常见陷阱与限制

- **误区：有掉落表，任何移除都会掉翅膀。** 掉落只在死亡状态里结算；`flyaway` 与 `ShouldLeaveWorld` 为真时的离屏自删都是 `Remove()`，不产生战利品。[flyaway](../../../raw/current/scripts/stategraphs/SGglommer.lua#L193-L210)、[离屏](../../../raw/current/scripts/prefabs/glommer.lua#L43-L47)
- **误区：格罗姆被烧死时翅膀会转成灰。** `glommer.lua` 全文没有 `burnable`，`DropLoot` 的烧毁改写要求「带 `burnt` 标签」或「正在燃烧且 `fueled == nil` 或 `burnable.ignorefuel`」，格罗姆两条都不满足，掉落保持表内原名。[全文](../../../raw/current/scripts/prefabs/glommer.lua#L1-L160)、[改写条件](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- **误区：落海漂浮只影响外观。** 未被持有且落在海面时，主模拟把湿度抬到至少 75 并压低温度上限，`iswet` 使后续燃料贡献乘 0.75；客户端漂浮动画只是表现层。[增湿](../../../raw/current/scripts/components/floater.lua#L167-L197)、[湿标记](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L133-L143)、[燃料](../../../raw/current/scripts/components/fueled.lua#L209-L212)
- **边界：90／67.5 是未截断的基准燃料单位，7.5 秒是点燃后的连续燃烧。** 90 还要乘 `bonusmult`、`mult`、`masterymult`、湿倍率并夹到 `maxfuel`；容量不足时超出部分丢弃，物品仍消耗。只有有效消耗率（`rate × rate_modifiers`）为 1 时，90／67.5 才对应约 90／67.5 秒；7.5 秒从 `Ignite` 起算，之前的闷烧不计入。[燃料](../../../raw/current/scripts/tuning.lua#L1686)、[上限](../../../raw/current/scripts/components/fueled.lua#L305-L328)、[有效速率](../../../raw/current/scripts/components/fueled.lua#L325-L328)、[燃烧](../../../raw/current/scripts/tuning.lua#L1691)
- **边界：掉落数量不是概率。** 表内六条全是 1.00，`chance >= 1.0` 直接插入，不走幸运判定；正常走 `death` 状态时，正常生成的掉落列表固定为 3 怪物肉＋1 翅膀＋2 黏液，成尸折算至少保 1。[结算](../../../raw/current/scripts/components/lootdropper.lua#L214-L226)、[折算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L487)
- **边界：成尸时先存后落地，落地不是「打开」，也不是计时风化。** 战利品存进 `glommercorpse` 后，释放有两条：被啃空（`chomped` → 肉量到 0 → `DoErode`），或持久化条件解除——`corpsepersistmanager` 每 `10 + math.random()*5` 秒遍历尸体（每轮至多 200 个，超额撤源），持久化判定（`CorpsePersistFn`）为真则 `SetPersistSource` 续命，为假则 `RemovePersistSource` → `CheckPersist` → `CanErode` → `DoErode` → `DropCorpseLoot`；条件持续成立且未触发 `MAX_CORPSES` 上限时尸体长期保留。`glommercorpse` 不调 `StartFadeTimer`，不是计时风化。`REVIVE_CORPSE` 只对 `revivablecorpse` 生效，普通尸体没有开启动作。[检查周期](../../../raw/current/scripts/components/corpsepersistmanager.lua#L103-L126)、[判定](../../../raw/current/scripts/components/corpsepersistmanager.lua#L109-L109)、[常量](../../../raw/current/scripts/components/corpsepersistmanager.lua#L13-L14)、[容量](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L96)、[撤源](../../../raw/current/scripts/prefabs/corpses.lua#L431-L435)、[检查](../../../raw/current/scripts/prefabs/corpses.lua#L411-L415)、[风化](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172)、[啃食](../../../raw/current/scripts/prefabs/corpses.lua#L212-L216)、[计时器入口](../../../raw/current/scripts/prefabs/corpses.lua#L281-L284)、[复活](../../../raw/current/scripts/actions.lua#L4132-L4140)
- **边界：已存战利品的丢失入口有常规第 1 帧与休眠立即替换。** 死亡瞬间判不过（燃烧、`MAX_CORPSES` 已满、持久化源不成立）时 `health.is_corpsing` 为假，`DropDeathLoot` 走 `lootdropper:DropLoot` 直接落地，不丢；首次判真、战利品已 `StoreLoot` 后，常规在进入 `corpse` 第 1 帧重判，失败则 `corpse == nil` → `DoCorpseErode` → `ErodeAway` 只 `Remove()`，已存列表不补发；若 `StoreLoot` 后才休眠，`entitysleep` 监听会立即 `GoToState("corpse")` 并 `forcecorpsereplace`，同样重判，失败同样不补发。[判定](../../../raw/current/scripts/components/health.lua#L589-L592)、[直接落地](../../../raw/current/scripts/entityscript.lua#L2194-L2198)、[休眠监听](../../../raw/current/scripts/mainfunctions.lua#L696-L703)、[立即替换](../../../raw/current/scripts/components/health.lua#L561-L564)、[二次判定](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2553)、[第 1 帧](../../../raw/current/scripts/stategraphs/commonstates.lua#L2582)、[移除](../../../raw/current/scripts/simutil.lua#L575-L597)
- **边界：死亡时已休眠的快捷分支可能连 `DropDeathLoot` 都不执行。** `death` 事件先被 SG [缓冲](../../../raw/current/scripts/stategraph.lua#L392-L398)，`health` 随后才置 `is_corpsing`；**只有首次 `CanEntityBecomeCorpse` 判真（`is_corpsing`）才会进入该分支**：若 `IsAsleep()` 为真，`OnCorpsingEntitySleep` 直接 `GoToState("corpse")` 并 `forcecorpsereplace`，跳过 `DropDeathLoot`，`GetDeathLoot()` 因 `deathloothandler` 尚未建立而返回 nil，战利品不会生成；`StoreLoot` 未运行，成功换尸也无列表可转移。成功时旧实体已被 `Remove()`、新尸体进入 `corpse_idle`；失败时旧实体仍在 `corpse` 状态并带 `dead` 标签，缓冲的 `death` 也不会补跑。该链按源码成立，未实机验证。[首次判定](../../../raw/current/scripts/components/health.lua#L584-L609)、[休眠分支](../../../raw/current/scripts/components/health.lua#L561-L564)、[取战利品](../../../raw/current/scripts/entityscript.lua#L2202-L2204)、[换尸](../../../raw/current/scripts/componentutil.lua#L1579-L1601)、[尸体状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2552-L2594)、[init](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919)、[缓冲门](../../../raw/current/scripts/stategraph.lua#L473-L488)、[dead 门](../../../raw/current/scripts/stategraphs/commonstates.lua#L372-L380)
- **边界：作祟回调成功不等于一定弹飞。** `MakeHauntableLaunch` 的共享回调直接调用 `Launch` 并返回真；`Launch` 还要求活动物理与非空作祟者，未执行时回调仍返回真，外层 `DoHaunt` 照常发 `haunted`、处理冷却与特效。[工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[弹飞前提](../../../raw/current/scripts/physics.lua#L64-L80)、[消费端](../../../raw/current/scripts/components/hauntable.lua#L82-L114)
- **边界：没有堆叠、新鲜度与食用入口。** 工厂没有 `stackable`／`perishable`／`edible`／`cookable`：一格一件、不腐坏、不能吃。[工厂](../../../raw/current/scripts/prefabs/glommerwings.lua#L27-L35)
- **边界：烤制与锅料是两条门。** `cooker:CanCook` 要求 `cookable`（另有火力、燃烧等门），所以营火／火坑不能直接烤；普通锅／便携锅／档案馆锅用 `cooking.IsCookingIngredient` 查已登记原料，本注册不在原料、别名与配方表中，也不收（反例：`twigs` 是原料但未开烤制）。[烤制](../../../raw/current/scripts/components/cooker.lua#L12-L18)、[锅继承](../../../raw/current/scripts/containers.lua#L373-L390)、[原料](../../../raw/current/scripts/cooking.lua#L46-L74)、[查表](../../../raw/current/scripts/cooking.lua#L177-L187)、[树枝](../../../raw/current/scripts/cooking.lua#L131-L135)

## 验证记录

- 源码审阅：2026-11-17，Steam buildid 26474873。核验注册／工厂、掉落表与成尸分支、燃料取用与容量／湿度、闷烧与点燃、灼伤半径、烤制与锅料判据、作祟回调；全 `scripts/` 检索确认无配方与锅料登记，并核对 po 名称键。
- 未覆盖：落海增湿与燃料上限的实机数值、闷烧／点燃时序、春季灼伤边界的战斗实测、休眠／换尸触发率。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 `MakeHauntableLaunch` 改动定向复核，修正「默认概率 1」的旧表述（见上）；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 格罗姆本体、花与雕像：[[reference/prefabs/glommer-flower]]
- 格罗姆黏液（物品侧）：[[reference/prefabs/glommer-were-ember]]
- 掉落结算：[[reference/components/lootdropper]]
- 燃料、燃烧与传播：[[reference/components/fuel]]、[[reference/components/burnable]]、[[reference/components/propagator]]
- 作祟弹飞：[[reference/components/hauntable#按效果选工厂]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品]]、[[index/reference/prefabs/index|Prefab 索引]]。
