---
title: 暴食的盐池、盐架与蘑菇
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 查盐架交易和盐池安装条件、碾磨石把 1 份盐晶磨成 3 份盐的配方，以及野生蘑菇、生熟形态与采摘烹饪入口。
aliases: [quagmire_pond_salt, quagmire_salt_rack, quagmire_salt_rack_item, quagmire_saltrock, quagmire_salt, quagmire_mushroomstump, quagmire_mushrooms, quagmire_mushrooms_cooked, 盐池, 盐架, 盐晶, 盐, 蘑菇, 熟蘑菇, 暴食取盐, 暴食撒盐, 暴食采蘑菇]
tags: [prefab, building, item, recipe]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/container.lua
  - components/cooker.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/quagmire_recipebook.lua
  - containers.lua
  - entityscript.lua
  - languages/chinese_s.po
  - map/layouts.lua
  - map/startlocations.lua
  - map/static_layouts/events/quagmire_kitchen.lua
  - prefablist.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_mealingstone.lua
  - prefabs/quagmire_mushrooms.lua
  - prefabs/quagmire_mushroomstump.lua
  - prefabs/quagmire_pond.lua
  - prefabs/quagmire_salt_rack.lua
  - prefabs/quagmire_salts.lua
  - recipe.lua
  - standardcomponents.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的盐池、盐架与蘑菇

## 快速判断

- **盐池和盐架。** 盐池、场上盐架、物品盐架有各自的注册。比利交易的是物品形态。安装动作先按 `saltpond` 给候选，实际要通过活动组件的安装方法才会移除手中的物品。[盐架配方](../../../raw/current/scripts/prefabs/quagmire.lua#L209-L218) [安装候选](../../../raw/current/scripts/componentactions.lua#L1643-L1647) [安装结算](../../../raw/current/scripts/actions.lua#L4755-L4773)
- **磨盐和撒盐。** 暴食碾磨石配方将 1 份盐晶换为 3 份盐。盐可用于长老的钥匙配方，公共 `SALT` 动作另有对菜品消耗一份盐、重建或就地更新的分支。[磨盐配方](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L188) [钥匙配方](../../../raw/current/scripts/prefabs/quagmire.lua#L250-L255) [撒盐结算](../../../raw/current/scripts/actions.lua#L5349-L5382)
- **蘑菇。** 布局物 `quagmire_mushroomstump` 与物品 `quagmire_mushrooms` 共用中文名「蘑菇」，熟形态另有独立注册。公开工厂在主模拟请求对应的活动模块。实际采摘组件、烹饪接线和产物仍待核。开局世界条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[布局物](../../../raw/current/scripts/prefabs/quagmire_mushroomstump.lua#L31-L45) [生熟工厂](../../../raw/current/scripts/prefabs/quagmire_mushrooms.lua#L25-L72) [译文](../../../raw/current/scripts/languages/chinese_s.po#L350775-L350787)

## 注册与构造

注册文件列在 `PREFABFILES`。工厂调用 `SetPristine` 后，非主模拟返回，主模拟再经 `event_server_data` 请求活动模块。注册、布景放置与活动组件生效属于不同阶段。下表简中名来自 `STRINGS.NAMES`，默认命名按大写注册名查该表。[加载项一](../../../raw/current/scripts/prefablist.lua#L994-L1004) [加载项二](../../../raw/current/scripts/prefablist.lua#L1010-L1011) [活动模块加载](../../../raw/current/scripts/entityscript.lua#L77-L87) [命名入口](../../../raw/current/scripts/entityscript.lua#L840-L844)

| 注册名／简中名 | 工厂、差异与证据 |
|---|---|
| `quagmire_pond_salt` 盐池 | 世界中的池，`fn` 用 `quagmire_salt_pond` 动画贴地展示，设障碍物理、智能部署间距参数 2、`watersource`、`saltpond`、`antlion_sinkhole_blocker`、`birdblocker`。公开设置 `no_wet_prefix = true`，显示名跳过潮湿前缀分支。主模拟走 `quagmire_pond` 的 `master_postinit`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_pond.lua#L12-L49) [显示名的潮湿前缀条件](../../../raw/current/scripts/entityscript.lua#L711-L715) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350865-L350867) |
| `quagmire_salt_rack` 盐架 | 场上设施，`fn` 用 `quagmire_salt_rack` 动画、障碍物理，初始隐藏 `salt`，`MakeSnowCoveredPristine` 预置并隐藏雪图层。主模拟走 `master_postinit`。[工厂](../../../raw/current/scripts/prefabs/quagmire_salt_rack.lua#L19-L45) [助手](../../../raw/current/scripts/standardcomponents.lua#L843-L848) [注册](../../../raw/current/scripts/prefabs/quagmire_salt_rack.lua#L71-L72) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351010-L351012) |
| `quagmire_salt_rack_item` 盐架 | 物品形态，`itemfn` 用库存物理和 `quagmire_pot_hanger` 的 `item` 动画，声明场上盐架依赖，主模拟走 `master_postinit_item`。[依赖和工厂](../../../raw/current/scripts/prefabs/quagmire_salt_rack.lua#L14-L17) [工厂与注册](../../../raw/current/scripts/prefabs/quagmire_salt_rack.lua#L47-L72) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351015-L351017) |
| `quagmire_saltrock` 盐晶、`quagmire_salt` 盐 | 物品形态均设自身动画和库存物理，分别由 `rock_fn`、`ground_fn` 构造，主模拟分别走 `master_postinit_rock`、`master_postinit_ground`。[两工厂和注册](../../../raw/current/scripts/prefabs/quagmire_salts.lua#L7-L56) [盐晶](../../../raw/current/scripts/languages/chinese_s.po#L351000-L351002) [盐](../../../raw/current/scripts/languages/chinese_s.po#L350990-L350992) |
| `quagmire_mushroomstump` 蘑菇 | 布景中的野生蘑菇，`fn` 用小障碍物理、地图图标和 `quagmire_wildplant` 标签，依赖生蘑菇物品，主模拟走 `master_postinit`。[依赖、工厂与注册](../../../raw/current/scripts/prefabs/quagmire_mushroomstump.lua#L6-L45) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350780-L350782) |
| `quagmire_mushrooms` 蘑菇、`quagmire_mushrooms_cooked` 熟蘑菇 | 物品共用 `quagmire_mushrooms` 动画 build 与 `quagmire_stewable` 标签。生形态 `fn` 多 `cookable` 标签、播 `raw` 并声明熟形态依赖，熟形态 `cookedfn` 播 `cooked` 并声明烧焦食材依赖。主模拟分别走 `master_postinit`、`master_postinit_cooked`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_mushrooms.lua#L6-L72) [生名](../../../raw/current/scripts/languages/chinese_s.po#L350775-L350777) [熟名](../../../raw/current/scripts/languages/chinese_s.po#L350785-L350787) |

## 盐池与盐架

- **盐池来源。** 暴食起点指向 `Quagmire_Kitchen`，布局中有 `quagmire_pond_salt`。盐池本体声明 `quagmire_salmon` 依赖，钓竿和实际钓鱼入口见 [[reference/prefabs/quagmire-crab-fishing#捕蟹与钓鱼|捕蟹与钓鱼]]。[暴食起点](../../../raw/current/scripts/map/startlocations.lua#L140-L145) [布局注册](../../../raw/current/scripts/map/layouts.lua#L992-L997) [盐池布局](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4084-L4118) [三文鱼依赖](../../../raw/current/scripts/prefabs/quagmire_pond.lua#L7-L10)
- **交易与安装。** 比利栏两条配方的成本分别为 8 或 7 个 `quagmire_coin1`，对应建造者标签 `quagmire_shopper`、`quagmire_cheapskate`，产物均指向 `quagmire_salt_rack_item`。走盐架对应的 `INSTALL` 分支时，候选由物品 `quagmire_saltextractor` 的动作收集器匹配目标 `saltpond` 标签提供。执行再检查物品组件、目标 `quagmire_saltpond` 组件及 `DoInstall(act.target)` 的返回值，成功之后才移除物品。场上盐架列出盐晶、可携形态、坍塌和水花依赖，生成、收取或回收的具体调用留在活动数据中。[两条配方](../../../raw/current/scripts/prefabs/quagmire.lua#L209-L218) [配方产物字段](../../../raw/current/scripts/recipe.lua#L98-L99) [动作候选](../../../raw/current/scripts/componentactions.lua#L1643-L1647) [动作执行](../../../raw/current/scripts/actions.lua#L4755-L4773) [两形态依赖](../../../raw/current/scripts/prefabs/quagmire_salt_rack.lua#L6-L17)
- **碾磨。** 碾磨石的 `WARES` 包含 `quagmire_salt`，世界的同标签页配方消耗 1 个 `quagmire_saltrock`，`numtogive` 为 3。交易与其它碾磨配方见 [[reference/prefabs/quagmire-livestock-and-milling#羊奶交易与碾磨|羊奶交易与碾磨]]。[货品表](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L11-L20) [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188) [配方数量语义](../../../raw/current/scripts/recipe.lua#L131-L136)
- **撒盐。** 候选由 `quagmire_salter` 收集器检查目标 `quagmire_saltable` 标签。执行看到目标的 `quagmire_saltable` 组件就先扣一份施用物。动作接着用 `GetGrandOwner()` 取最外层所有者。如果找到所有者，就在其库存或容器直接查槽，再用同 Prefab 重建菜品。如果保存了原鲜度百分比，就用 `SetPercent` 写回。如果保存了原餐具材质 `quagmire_replatable.dishtype`，就把该值传给 `Replate`。公开撒盐动作没有显式读写盘／碗基型 `basedish`，活动数据是否另行恢复原基型仍待核验。之后调用 `Salt(1, true)`，把查得的槽位交给 `GiveItem` 尝试放回。若菜品在嵌套容器中，直接查询可能找不到原槽位。角色库存也可在建议槽不可用时另选位置。地上的菜品直接调用 `Salt(1)`。盐的活动组件挂载与 `Salt` 内部实际收益仍待核。换盘时保留盐渍态的调用与表现关联见 [[reference/prefabs/quagmire_portal_player_fx#关联机制导航|撒盐特效与换盘]]。[候选](../../../raw/current/scripts/componentactions.lua#L1637-L1641) [动作执行](../../../raw/current/scripts/actions.lua#L5349-L5382) [换盘区分基型与材质](../../../raw/current/scripts/actions.lua#L5285-L5291) [最外层所有者](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506) [库存直接查槽](../../../raw/current/scripts/components/inventory.lua#L592-L598) [容器直接查槽](../../../raw/current/scripts/components/container.lua#L598-L604) [库存选槽](../../../raw/current/scripts/components/inventory.lua#L1086-L1096) [盐的回调](../../../raw/current/scripts/prefabs/quagmire_salts.lua#L44-L50)

## 蘑菇的采摘与加工

- **世界物到食材。** 野生蘑菇出现在同一暴食布景，厂内声明生蘑菇物品依赖。通用 `pickable` 候选要求其标签存在且目标既未着火也无 `intense` 标签，公共 `PICK` 执行见到组件才进入采摘分支，卡住时返回 `STUCK`。此布景物的活动回调内是否装配该组件、采摘产量和再生时序尚待核。[布景条目](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2354-L2379) [野生体回调](../../../raw/current/scripts/prefabs/quagmire_mushroomstump.lua#L31-L45) [候选](../../../raw/current/scripts/componentactions.lua#L665-L669) [公共执行](../../../raw/current/scripts/actions.lua#L1934-L1946)
- **加热与入锅。** 生蘑菇有 `cookable` 标签和熟蘑菇依赖。公开 `cooker` 烹饪实际检查 `cookable` 组件后调用其 `Cook`，此处的产品配置需查活动回调。生熟都带 `quagmire_stewable`，供通用暴食锅的物品测试进一步检查，配方本给熟蘑菇食材 ID。[生熟工厂](../../../raw/current/scripts/prefabs/quagmire_mushrooms.lua#L6-L72) [烹饪组件](../../../raw/current/scripts/components/cooker.lua#L12-L31) [暴食锅物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [配方本食材](../../../raw/current/scripts/components/quagmire_recipebook.lua#L23-L39) [配方本消费](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L171)

## 关联机制导航

| 对象 | 已核验的关系与范围 |
|---|---|
| `quagmire_saltextractor`、`quagmire_saltpond`、`quagmire_salter`、`quagmire_saltable` | 公开候选收集器及执行条件见[盐池与盐架](#盐池与盐架)。组件实现及场上盐架的收获、计时和回收接线需活动数据，Wiki 待建。[候选](../../../raw/current/scripts/componentactions.lua#L1637-L1647) [安装](../../../raw/current/scripts/actions.lua#L4767-L4772) [撒盐](../../../raw/current/scripts/actions.lua#L5349-L5382) |
| `pickable`、`cookable`、`cooker` | 野生蘑菇与生食材可追[蘑菇的采摘与加工](#蘑菇的采摘与加工)中的公共接口。既有通用机制见 [[reference/components/pickable]]、[[reference/components/cookable]]、[[reference/components/cooker]]。[采收](../../../raw/current/scripts/actions.lua#L1934-L1946) [烹饪](../../../raw/current/scripts/components/cooker.lua#L12-L31) |

## 待核验问题

- 当前源码快照缺少相应 `quagmire_event_server/prefabs/` 模块。未核盐池是否已有架的拒绝规则、盐架生长计时及盐晶产量、拆除返物、野生蘑菇采收与再生、烹饪回调、各物品食用或鲜度组件，以及实际状态复制。[活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 验证记录

- 源码审阅为 Steam buildid 26797476，核对 8 个注册和简中名称、公开构造、布局、安装与撒盐的公共动作、配方及食材消费者。活动数据和运行缺口见上节。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
