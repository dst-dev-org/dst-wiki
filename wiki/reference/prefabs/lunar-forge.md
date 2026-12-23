---
title: "辉煌铁匠铺（lunar_forge）"
created: 2026-11-19
updated: 2026-12-20
type: prefab
summary: "辉煌铁匠铺套装以天体科技 3 级制作，部署后的设施提供月亮锻造科技 2 级，并按站点标签筛选制作栏。说明与暗影术基座共用的部署、制作表现及锤毁返料路径。"
aliases: ["lunar_forge", "lunar_forge_kit", "lunar_forge_kit_placer", "辉煌铁匠铺", "辉煌铁匠铺套装", "月亮锻造台"]
tags: [prefab, building, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunar_forge.lua", "prefabs/shadow_forge.lua", "prefabutil.lua", "recipes.lua", "recipe.lua", "constants.lua", "tuning.lua", "prefabs/moonrockseed.lua", "prefabs/moon_altar.lua", "components/builder.lua", "components/prototyper.lua", "components/deployable.lua", "components/inventoryitem_replica.lua", "components/lootdropper.lua", "widgets/redux/craftingmenu_widget.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 辉煌铁匠铺（lunar_forge）

## 快速判断

- 职责与适用：`lunar_forge_kit` 是物品栏套装，部署生成 `lunar_forge`。本体提供 `LUNARFORGING = 2`，例如用于制作 [[reference/prefabs/deerclops-sentryward|冰眼结晶器套装]]。制造铁匠铺套装本身需要 `CELESTIAL = 3`。[本体接线](../../../raw/current/scripts/prefabs/lunar_forge.lua#L147-L152)、[两类配方](../../../raw/current/scripts/recipes.lua#L840-L858)
- 优先使用：[两座锻造设施的共用流程](#两座锻造设施的共用流程)可定位物品包转建筑、技术树与制作栏过滤、制作动画和锤毁返料。另一技术树见 [[reference/prefabs/shadow-forge|暗影术基座]]。
- 重要副作用：部署成功生成建筑后消耗套装。原版未烧焦设施在锤毁结算时返月岩 3、月亮碎片 3、纯粹辉煌 1。[部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[锤毁回调](../../../raw/current/scripts/prefabs/lunar_forge.lua#L20-L26)、[返料配方](../../../raw/current/scripts/recipes.lua#L1672)
- 修改边界：`prototyper.trees` 决定设施提供的技术；制作站页签按建筑标签匹配 `station_tag`。前者由主模拟技术评估读取，后者由制作界面读取。[技术评估](../../../raw/current/scripts/components/builder.lua#L265-L274)、[制作栏过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L204)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `lunar_forge` | `Prefab` → 网络实体、障碍物物理、地图标记、`structure`／`lunar_forge`／`prototyper` 标签、积雪外观 → 主模拟接原型机、锤击及作祟等组件 | 辉煌铁匠铺。`fx_puff2` 从 `lunarthrall_plant_front` 覆盖符号，另设三个符号的发光表现。[工厂](../../../raw/current/scripts/prefabs/lunar_forge.lua#L102-L152) |
| `lunar_forge_kit` | `MakeDeployableKitItem` → 物品物理、`kit` 动画、`deploykititem` → 主模拟接库存和部署组件 | 辉煌铁匠铺套装。工厂只传至第 6 个参数 `assets`，余参数用默认值。[返回注册](../../../raw/current/scripts/prefabs/lunar_forge.lua#L171-L173)、[包工厂](../../../raw/current/scripts/prefabutil.lua#L76-L101) |
| `lunar_forge_kit_placer` | `MakePlacer` → `idle` 动画与 `placer` 组件 | 非联网、非存档的放置预览注册。[注册](../../../raw/current/scripts/prefabs/lunar_forge.lua#L173)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L31) |

简中名称取 `STRINGS.NAMES.LUNAR_FORGE`／`LUNAR_FORGE_KIT` 的实译，制作站页签亦使用「辉煌铁匠铺」。[实体名称键](../../../raw/current/scripts/languages/chinese_s.po#L347685-L347692)、[页签定义](../../../raw/current/scripts/recipes.lua#L27)、[页签名称键](../../../raw/current/scripts/languages/chinese_s.po#L431180-L431182)

## 两座锻造设施的共用流程

### 套装制作与部署

铁匠铺套装消耗月岩 5、月亮碎片 5、纯粹辉煌 1。`TECH.CELESTIAL_THREE` 即 `CELESTIAL = 3`，升级后的天体宝球与完整天体祭坛均接入含该数值的技术树。`nounlock = true` 使常规 `UnlockRecipe` 不把套装配方加入已学习列表。[套装配方](../../../raw/current/scripts/recipes.lua#L840)、[科技级别](../../../raw/current/scripts/constants.lua#L1254-L1257)、[技术树](../../../raw/current/scripts/tuning.lua#L1302-L1308)、[宝球](../../../raw/current/scripts/prefabs/moonrockseed.lua#L225-L226)、[祭坛](../../../raw/current/scripts/prefabs/moon_altar.lua#L159-L160)、[学习门禁](../../../raw/current/scripts/components/builder.lua#L463-L472)

两台套装均沿用 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]] 的默认工厂。只传前六参，包下水沉底，未加堆叠及燃烧组件。套装沿 `DEPLOYMODE.DEFAULT` 和 `DEPLOYSPACING.DEFAULT`，地图判定走 `CanDeployAtPoint`。主模拟生成成功后将建筑放到 `pt`、推 `onbuilt`、移除套装。`rot` 传给 `onbuilt` 的事件数据，默认回调本身只设位置。放置动画由各建筑的 `onbuilt` 回调处理。[两页工厂传参](../../../raw/current/scripts/prefabs/lunar_forge.lua#L171-L173)、[基座工厂传参](../../../raw/current/scripts/prefabs/shadow_forge.lua#L177-L179)、[包接线](../../../raw/current/scripts/prefabutil.lua#L120-L148)、[部署默认值](../../../raw/current/scripts/components/deployable.lua#L31-L45)、[地图分支](../../../raw/current/scripts/components/deployable.lua#L104-L117)、[默认部署](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[本体放置动画](../../../raw/current/scripts/prefabs/lunar_forge.lua#L96-L100)、[基座放置动画](../../../raw/current/scripts/prefabs/shadow_forge.lua#L98-L102)

### 原型机与制作栏

常规技术扫描中，Builder 取第一个符合限制的原型机，启用它并复制其技术树，随后用配方 `level` 判断原型制作资格。`station_tag` 消费点是 `CRAFTING_STATION` 标签页的过滤函数，有当前站点才比较标签。配方另设 `builder_skill` 时，制作资格受技能约束，例如沃尔特两条月亮弹药还需要 `walter_ammo_lunar`。[技术扫描](../../../raw/current/scripts/components/builder.lua#L234-L274)、[制作分支](../../../raw/current/scripts/components/builder.lua#L1053-L1088)、[界面过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L204)、[弹药配方](../../../raw/current/scripts/recipes.lua#L228-L229)、[技能校验](../../../raw/current/scripts/components/builder.lua#L869-L880)

原型机组件维护使用者集合。组件在首位使用者加入、末位使用者离开时分别调用宿主的开启、关闭回调并更新 `prototyper.on`。宿主在 `_activetask` 存在时跳过接近过渡动画和关闭过渡音效，仍可按回调启停循环音 `loopsound`。`Activate` 触发 `use`，按当前动画长度重排制作收尾任务。任务到期清除 `_activetask`，根据当时的 `prototyper.on` 重调用宿主回调，即使使用者集合未变。每次制作另有独立的 1.5 秒任务递减 `_activecount`。[组件启停](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[激活回调](../../../raw/current/scripts/components/prototyper.lua#L80-L86)、[铁匠铺回调](../../../raw/current/scripts/prefabs/lunar_forge.lua#L38-L94)、[基座回调](../../../raw/current/scripts/prefabs/shadow_forge.lua#L42-L95)

### 锤击返料

两台本体均设 `ACTIONS.HAMMER`、初始 `WorkLeft = 4`，完工时 `DropLoot` → 生成石质 `collapse_small` → 移除本体。`lootdropper` 默认从 `AllRecipes[本体注册名]` 找返料条目。普通未烧焦、无耐久折算时按 `ceil(配料数量 × 0.5)` 逐项结算；两台都为本体登记了原始材料的 `DeconstructRecipe`。[铁匠铺工作量](../../../raw/current/scripts/prefabs/lunar_forge.lua#L156-L161)、[铁匠铺锤毁](../../../raw/current/scripts/prefabs/lunar_forge.lua#L20-L26)、[基座工作量](../../../raw/current/scripts/prefabs/shadow_forge.lua#L154-L162)、[基座锤毁](../../../raw/current/scripts/prefabs/shadow_forge.lua#L20-L29)、[默认返料](../../../raw/current/scripts/components/lootdropper.lua#L13-L14)、[按本体查配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[逐项取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[返还比例](../../../raw/current/scripts/tuning.lua#L155)、[两台返料表](../../../raw/current/scripts/recipes.lua#L1672-L1673)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 证据与入口 |
| --- | --- | --- |
| `prototyper`、`inspectable` | 主模拟设置回调与 `PROTOTYPER_TREES.LUNAR_FORGE`，其树值为 `LUNARFORGING = 2`。 | [[reference/components/prototyper#关键接口]]；[厂内接线](../../../raw/current/scripts/prefabs/lunar_forge.lua#L147-L152)、[技术树定义](../../../raw/current/scripts/tuning.lua#L1458-L1460) |
| `workable`、`lootdropper` | 主模拟连接锤击与按本体配方返料；普通击打按原型机开关选择开／合的受击表现。 | [[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/lunar_forge.lua#L156-L161)、[受击](../../../raw/current/scripts/prefabs/lunar_forge.lua#L28-L35) |
| `lunarhailbuildup`、`hauntable` | 网络建筑由 `MakeSnowCovered` 在主模拟间接挂载积雹；本体另设 `HAUNT_TINY`。 | [[reference/components/lunarhailbuildup]]、[[reference/components/hauntable]]；[本体调用](../../../raw/current/scripts/prefabs/lunar_forge.lua#L163-L166)、[积雪接线](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[挂载](../../../raw/current/scripts/standardcomponents.lua#L895-L898) |
| `inspectable`、`inventoryitem`、`deployable`、`hauntable` | 套装由工厂在主模拟挂载，使用 `MakeHauntableLaunch` 设置抛飞回调。部署模式与间距通过 `inventoryitem` replica 同步，客户端按模式做摆放检查。 | [[reference/components/deployable#关键接口]]、[[reference/components/inventoryitem]]；[工厂接线](../../../raw/current/scripts/prefabutil.lua#L125-L163)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[部署同步](../../../raw/current/scripts/components/deployable.lua#L3-L15)、[预判](../../../raw/current/scripts/components/inventoryitem_replica.lua#L327-L354) |
| `placer`、动画及地图图标 | 放置预览用 `lunar_forge` bank/build；建筑地图图标 `lunar_forge.png`，锤毁时另生成 `collapse_small`。 | [[reference/components/placer]]；[预览](../../../raw/current/scripts/prefabs/lunar_forge.lua#L173)、[地图与动画](../../../raw/current/scripts/prefabs/lunar_forge.lua#L114-L126)、[折毁特效](../../../raw/current/scripts/prefabs/lunar_forge.lua#L20-L26) |

## 常见陷阱与限制

- 改制作页签和改制作科技各有入口。例如冰眼结晶器套装要求 `TECH.LUNARFORGING_TWO`，`station_tag = "lunar_forge"` 让它通过对应制作站页签的站点标签检查。制作栏可见、角色符合额外门禁和材料充足应分别核对。[对应配方](../../../raw/current/scripts/recipes.lua#L857-L859)、[制作资格](../../../raw/current/scripts/components/builder.lua#L1053-L1088)
- 锤毁回收的数量以本体返料配方为准。月岩与月亮碎片各从 5 向上取整为 3，纯粹辉煌从 1 向上取整为 1。重新部署要重新做成套装。[返料](#锤击返料)

## 验证记录

- 2026-11-19，Steam buildid 26474873。核验三个注册、简中名称、配方及技术条件、放置回调、科技和制作菜单入口、锤毁返料，以及与基座共用的表现与默认部署链。
- 未覆盖：游戏内视觉与声音、模组改变技术树或配方后的行为、各成品的个别机制。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
