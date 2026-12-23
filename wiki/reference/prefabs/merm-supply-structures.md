---
title: "鱼人军械库与工具棚（merm_armory、merm_toolshed）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "在沼泽建造两档鱼人军械库和工具棚，按物料库存给鱼人守卫发头盔、给普通鱼人发工具。可按建筑、行为树和取用状态定位缺料、未领取或未装备的原因。"
aliases: ["merm_armory", "鱼人军械库", "merm_armory_upgraded", "高级鱼人军械库", "merm_toolshed", "劣质工具棚", "merm_toolshed_upgraded", "不那么劣质的工具棚", "merm_armory_placer", "merm_armory_upgraded_placer", "merm_toolshed_placer", "merm_toolshed_upgraded_placer", "鱼人装备补给", "鱼人领头盔", "鱼人取工具", "军械库放什么", "工具棚放什么"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/merm_supply_structures.lua", "languages/chinese_s.po", "prefabutil.lua", "recipes.lua", "recipe.lua", "prefabs/skilltree_wurt.lua", "components/builder.lua", "entityscript.lua", "containers.lua", "components/container.lua", "components/stackable.lua", "prefabs/log.lua", "prefabs/cutgrass.lua", "prefabs/twigs.lua", "prefabs/inv_rocks.lua", "actions.lua", "components/deployhelper.lua", "components/placer.lua", "standardcomponents.lua", "components/lootdropper.lua", "brains/mermbrain.lua", "brains/mermguardbrain.lua", "brains/braincommon.lua", "stategraphs/SGmerm.lua", "prefabs/merm.lua", "prefabs/wurt.lua", "prefabs/hats.lua", "prefabs/merm_tool.lua", "components/equippable.lua", "components/inventory.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人军械库与工具棚（merm_armory、merm_toolshed）

## 快速判断

- 职责与适用：鱼人守卫从军械库领头盔，每件耗 1 木头、1 草。普通鱼人从工具棚领多用工具，每件耗 1 树枝、1 石头。升级设施使用相同的单件供给成本，发对应的升级装备。 [产物配置](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L467-L513)、[产物耗料来源](../../../raw/current/scripts/recipes.lua#L1709-L1713)
- 优先使用：排查有料却未领取时，先看鱼人对应装备槽及随身备用装备，再看地面装备、建筑搜索距离和取用动画。预览圆环服务于摆放鱼人屋或鱼人堡垒，实际寻货从鱼人当前位置开始。 [普通鱼人找工具](../../../raw/current/scripts/brains/mermbrain.lua#L189-L290)、[守卫找头盔](../../../raw/current/scripts/brains/mermguardbrain.lua#L46-L147)、[预览过滤配置](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L467-L513)
- 重要副作用：建筑有两格分料库存。按正常建造流程完工时，每格先装 5 份材料，够发 5 件。鱼人实际领用时才生成一件并扣料。 [建造回调](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L231-L250)、[发放与扣料](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L280-L324)
- 修改边界：四个主体共用联网工厂，供给和扣料由主模拟端处理，摆放圆环是本地辅助。[共同工厂](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L353-L457)

## 注册与构造

四种建筑共用 `CreateMermSupplyStructure`。它建立联网实体、半径 0.5 的障碍物以及 `structure`、`mermonly` 和变体标签，设置动画和地图图标。非专用服务器可启用预览辅助，`SetPristine()` 后由主模拟端安装库存、锤拆、燃烧、供给与存读档逻辑。 [共同工厂](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L353-L457)

| 注册名／变体 | 建造材料和技能 | 供给和证据 |
|---|---|---|
| `merm_armory` 鱼人军械库 | 2 木板、5 木头、5 草。`wurt_civ_3`（一级硬脑袋） | `mermarmorhat` 沼泽斗士头盔，隐藏 `UPGRADED`。 [注册](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L467-L477)、[建筑译名](../../../raw/current/scripts/languages/chinese_s.po#L348155-L348157) |
| `merm_armory_upgraded` 高级鱼人军械库 | 4 木板、1 触手皮、5 木头、5 草。`wurt_civ_3_2`（二级硬脑袋） | `mermarmorupgradedhat` 沼泽战士头盔，隐藏 `NOUPGRADED`。 [注册](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L479-L489)、[建筑译名](../../../raw/current/scripts/languages/chinese_s.po#L348160-L348162) |
| `merm_toolshed` 劣质工具棚 | 2 木板、5 树枝、5 石头。`wurt_civ_2`（一级勤奋鱼人） | `merm_tool` 劣质工具，隐藏 `UPGRADED`。 [注册](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L491-L501)、[建筑译名](../../../raw/current/scripts/languages/chinese_s.po#L348185-L348187) |
| `merm_toolshed_upgraded` 不那么劣质的工具棚 | 4 木板、1 触手皮、5 树枝、5 石头。`wurt_civ_2_2`（二级勤奋鱼人） | `merm_tool_upgraded` 不那么劣质的工具，隐藏 `NOUPGRADED`。 [注册](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L503-L513)、[建筑译名](../../../raw/current/scripts/languages/chinese_s.po#L348190-L348192) |

四种都是独立建造配方，科技为 `TECH.NONE`，各需激活表中沃特技能。四条配方的地皮检测都要求 `WORLD_TILES.MARSH`。 [建造配方](../../../raw/current/scripts/recipes.lua#L120-L123)、[沼泽判定](../../../raw/current/scripts/recipes.lua#L61-L64)、[技能树](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L234-L266)、[技能译名](../../../raw/current/scripts/languages/chinese_s.po#L372349-L372382)

同厂返回 `merm_armory_placer`、`merm_armory_upgraded_placer`、`merm_toolshed_placer`、`merm_toolshed_upgraded_placer`。四个建造预览各与本体共用相应 bank、build 和隐藏符号，经 `MakePlacer` 播放 `placer` 动画；独立于工厂内部临时创建的本地圆环。 [同厂预览注册](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L460-L541)、[摆放 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[圆环构造和清理](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L140-L189)

## 供给库存与领取

### 入库和扣料

- 两档军械库第 1 格收 `log`、第 2 格收 `cutgrass`；两档工具棚第 1 格收 `twigs`、第 2 格收 `rocks`。各格限对应 Prefab 的一叠，原版木头叠上限 20，其余三项各 40。两格都装满时，军械库能按现有材料发 20 件，工具棚能发 40 件。 [槽位规则](../../../raw/current/scripts/containers.lua#L907-L967)、[默认可叠放](../../../raw/current/scripts/components/container.lua#L27-L38)、[叠量默认值](../../../raw/current/scripts/components/stackable.lua#L24-L30)、[叠量常量](../../../raw/current/scripts/tuning.lua#L81-L85)、[木头](../../../raw/current/scripts/prefabs/log.lua#L50-L51)、[草](../../../raw/current/scripts/prefabs/cutgrass.lua#L35-L36)、[树枝](../../../raw/current/scripts/prefabs/twigs.lua#L41-L45)、[石头](../../../raw/current/scripts/prefabs/inv_rocks.lua#L54-L55)
- 打开和普通库存投放会检查 `mermonly`，无 `merm` 标签会被拒绝。沃特带 `merm` 标签，可管理材料库存。建筑供给和行为树选中设施均未按建造者、住处、领队或鱼人王筛选。 [角色容器门禁](../../../raw/current/scripts/actions.lua#L1024-L1030)、[打开](../../../raw/current/scripts/actions.lua#L1090-L1103)、[投放](../../../raw/current/scripts/actions.lua#L2512-L2521)、[沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L403-L407)、[供给条件](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L280-L307)、[找棚](../../../raw/current/scripts/brains/mermbrain.lua#L210-L235)、[找军械库](../../../raw/current/scripts/brains/mermguardbrain.lua#L67-L92)
- `CanSupply()` 检查容器仍存在、建筑没有在燃烧、成本表存在，且每项库存数量都够。成本按**发放装备的** `AllRecipes` 配方条目缓存，原版用 `DeconstructRecipe` 声明四套成本。建造发料走 `OnBuiltFn`，逐种材料创建一叠并将原版可堆叠材料设成 5，直接 `SpawnPrefab` 后不会自动走该回调。 [配方类型](../../../raw/current/scripts/recipe.lua#L239-L243)、[四套成本](../../../raw/current/scripts/recipes.lua#L1709-L1713)、[缓存读取](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L53-L70)、[缓存安装](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L443-L449)、[建造调用](../../../raw/current/scripts/components/builder.lua#L825-L833)、[实体回调](../../../raw/current/scripts/entityscript.lua#L1726-L1736)、[初装材料](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L231-L250)
- `OnSupply` 复核 `CanSupply()` 后生成一件装备，尝试放入鱼人的 `inventory`，随后按物料名扣除成本。宿主不以 `GiveItem` 返回值决定扣料，库存满时组件默认可把剩余物品落地。发放后仍可继续供给会播 `use` 和声音，否则转入 `idle_empty`。库存增减和初始化同样会检查余料，`place` 动画中跳过库存状态动画切换。 [发放、扣料与动画](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L298-L349)、[状态刷新回调](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L425-L436)、[库存满的默认分支](../../../raw/current/scripts/components/inventory.lua#L1204-L1216)

### 鱼人何时领取和使用

1. 普通鱼人 `mermbrain` 查手部槽和随身可装备到手部的物品，守卫 `mermguardbrain` 查头部槽和随身头部装备。已有相应装备时不会为升级品重新取货；空缺时行为树先尝试捡地面的对应装备，捡取路径优先升级品，之后才尝试从设施领用。 [普通鱼人装备检查](../../../raw/current/scripts/brains/mermbrain.lua#L189-L208)、[拾取与行为顺序](../../../raw/current/scripts/brains/mermbrain.lua#L267-L291)、[普通鱼人行为树](../../../raw/current/scripts/brains/mermbrain.lua#L440-L449)、[守卫装备检查](../../../raw/current/scripts/brains/mermguardbrain.lua#L46-L65)、[守卫拾取](../../../raw/current/scripts/brains/mermguardbrain.lua#L124-L149)、[守卫行为树](../../../raw/current/scripts/brains/mermguardbrain.lua#L336-L346)
2. 两条行为从鱼人当前位置搜索半径 15 内的设施，过滤掉 `CanSupply()` 失败的候选。有升级设施可供给就优先采用，否则用枚举所得首座可供给的普通设施。靠近后，用半径 2.5 再查一次并发 `merm_use_building`。`SGmerm` 只在鱼人非忙碌、存活时进入 `use_building`，至第 13 帧确认目标仍有效才调用 `OnSupply`。 [工具棚半径](../../../raw/current/scripts/brains/mermbrain.lua#L25)、[找棚与靠近](../../../raw/current/scripts/brains/mermbrain.lua#L210-L265)、[军械库半径](../../../raw/current/scripts/brains/mermguardbrain.lua#L25)、[找库与靠近](../../../raw/current/scripts/brains/mermguardbrain.lua#L67-L122)、[SG 接收事件](../../../raw/current/scripts/stategraphs/SGmerm.lua#L182-L186)、[SG 取用时间线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L620-L645)
3. 物品实际进库存会触发 `itemget`。普通鱼人空手时装备带 `merm_tool` 或升级工具标签的物品，守卫空头时装备对应头盔。头盔装备后使用自身的 `armor` 耐久和吸收参数；工具支持砍伐、采矿、挖掘和耕地。普通鱼人的协作 Brain 还要匹配具体工作条件，比如领队开始采矿且后续仍在附近。对可继续工作的目标，SG 工作动画会按工具效率调用 `WorkedBy` 并记录一次物品使用。 [自动装备](../../../raw/current/scripts/prefabs/merm.lua#L765-L779)、[库存事件](../../../raw/current/scripts/components/inventory.lua#L1149-L1151)、[头盔一档](../../../raw/current/scripts/prefabs/hats.lua#L5490-L5507)、[头盔二档](../../../raw/current/scripts/prefabs/hats.lua#L5528-L5543)、[工具动作与耐久](../../../raw/current/scripts/prefabs/merm_tool.lua#L95-L118)、[普通鱼人协作任务](../../../raw/current/scripts/brains/mermbrain.lua#L469-L489)、[采矿协作条件](../../../raw/current/scripts/brains/braincommon.lua#L288-L312)、[SG 工作回调](../../../raw/current/scripts/stategraphs/SGmerm.lua#L575-L611)

## 烧毁、存读档与拆除

- 着火期间暂停供给。烧尽时 `OnBurnt` 走 `DefaultBurntStructureFn`，丢出库存、关闭并移除容器，剩余锤拆工作量设为 1，并取消设施的闲置动画任务。保存时，烧焦或正在燃烧都记为 `burnt`。读档先用 `container:OnLoad` 恢复各格存物，再由设施 `OnLoad` 对 `burnt` 执行烧毁回调。未烧焦的普通读档恢复存料，不再发建造初装材料。 [宿主烧毁与存档](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L252-L296)、[通用烧毁处理](../../../raw/current/scripts/standardcomponents.lua#L52-L84)、[容器存取档](../../../raw/current/scripts/components/container.lua#L979-L1005)、[读档顺序](../../../raw/current/scripts/entityscript.lua#L1987-L2022)
- 完好建筑锤拆工作量为 4。完成时先扑灭仍在烧的火，再从配方锤拆返料中剔除供给材料种类，单独掉落实际剩余库存，生成木质 `collapse_small` 后移除建筑。当前库存以外的木头和草、树枝和石头不会作为建筑配方返料重复掉落。 [工作量和回调](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L413-L420)、[锤拆处理](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L193-L228)、[返料计算](../../../raw/current/scripts/components/lootdropper.lua#L134-L161)

## 关联机制导航

| 类型／对象 | 本设施如何使用 | Wiki／源码入口及证据 |
|---|---|---|
| `container`、`container` Replica | 主模拟端按变体名 `WidgetSetup`，固定两格并同步可打开状态。库存为供货依据 | [[reference/components/container]]；[构造与物品事件](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L422-L436)、[可打开状态同步](../../../raw/current/scripts/components/container.lua#L1-L5) |
| `inventory`、`equippable` | 发放后靠鱼人装备逻辑把产物穿上。产物的 `restrictedtag = "merm_npc"` 给装备检查使用，检查限玩家或附身身体，区分于设施的 `mermonly` 开箱门禁 | [[reference/components/inventory]]、[[reference/prefabs/hats-armor|头盔吸收率与耐久]]、[[reference/prefabs/role-tools|工具效率与耐久]]；[限制判定](../../../raw/current/scripts/components/equippable.lua#L147-L162)、[头盔限制](../../../raw/current/scripts/prefabs/hats.lua#L5500-L5505)、[升级头盔限制](../../../raw/current/scripts/prefabs/hats.lua#L5538-L5543)、[工具限制](../../../raw/current/scripts/prefabs/merm_tool.lua#L106-L118) |
| `workable`、`lootdropper`、`burnable`、`propagator`、`hauntable` | 安装锤拆、燃烧传播 helper；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作；供给脚本自管结束掉落 | [[reference/components/workable]]、[[reference/components/burnable]]；[设施组件与 helper](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L411-L443)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `mermbrain`、`mermguardbrain`、`SGmerm` | 由普通鱼人和守卫安装，各自选择所需设施，复用取用 SG | [守卫安装](../../../raw/current/scripts/prefabs/merm.lua#L1303-L1304)、[普通鱼人安装](../../../raw/current/scripts/prefabs/merm.lua#L1461-L1470)、[取用状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L620-L645) |
| `deployhelper`、建造预览 | 按放置中的配方过滤，放 `mermwatchtower` 时由军械库显示圆环，放 `mermhouse_crafted` 时由工具棚显示圆环。预览体到设施的判色距离为 7，由 `WURT_OFFERING_POT_RANGE` 配置 | [预览调用](../../../raw/current/scripts/components/placer.lua#L534-L535)、[按配方触发](../../../raw/current/scripts/components/deployhelper.lua#L1-L13)、[距离判色](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L125-L138)、[变体配方过滤](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L467-L513)、[预览范围](../../../raw/current/scripts/tuning.lua#L8309) |

## 常见陷阱与限制

- 改供给成本数值时，同步考虑建造初始库存与原版堆叠上限。换成本品种时还须调整 `containers.lua` 的入格规则和槽背景，单改 `DeconstructRecipe` 可能让材料无法装入。普通、升级两种工具棚复用同一槽定义，军械库亦然。 [成本表说明](../../../raw/current/scripts/recipes.lua#L1709-L1713)、[初装材料](../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L237-L249)、[专槽规则](../../../raw/current/scripts/containers.lua#L907-L967)

## 验证记录

- 源码审阅（2026-11-21，Steam build `26474873`）：核对四个设施、四个同厂 placer、官方简中译名、配方和容器，追踪两条鱼人领取路径到 SG、装备及协作使用，再核对烧毁、读档与锤拆。
- 游戏运行：未运行。预览、寻路和多人交互表现以实际运行待验。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
