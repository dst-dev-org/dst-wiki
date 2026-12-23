---
title: 暴食林木、斑点香料与蕨类
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 核对暴食的臃肿常青树、糖木树、斑点香料和蕨类植物的变体、起始布局、接桶动作与香料配方。
aliases: [quagmire_evergreen, quagmire_evergreen_normal, quagmire_evergreen_small, quagmire_evergreen_stump, quagmire_evergreen_tall, quagmire_sugarwoodtree, quagmire_sugarwoodtree_normal, quagmire_sugarwoodtree_small, quagmire_sugarwoodtree_tall, quagmire_spotspice_shrub, quagmire_spotspice_sprig, quagmire_spotspice_ground, quagmire_fern, 臃肿常青树, 糖木树, 带斑点的小灌木, 带斑点的小枝, 斑点香料, 蕨类植物, 暴食接桶, 暴食林木, 暴食起始布局]
tags: [prefab, item, food, actions, worldgen]
dst_build: "steam-buildid:27519578"
sources: [prefabs/quagmire_evergreen.lua, prefabs/quagmire_sugarwoodtree.lua, prefabs/quagmire_spiceshrub.lua, prefabs/quagmire_fern.lua, prefabs/evergreens.lua, prefabs/cave_fern.lua, prefabs/quagmire_sapbucket.lua, prefabs/quagmire_mealingstone.lua, prefabs/quagmire.lua, prefablist.lua, entityscript.lua, standardcomponents.lua, components/sheltered.lua, components/inventory_replica.lua, components/inventory.lua, componentactions.lua, actions.lua, map/locations.lua, map/startlocations.lua, map/forest_map.lua, map/storygen.lua, map/layouts.lua, map/static_layout.lua, map/object_layout.lua, map/graphnode.lua, map/static_layouts/events/quagmire_kitchen.lua, gamelogic.lua, mainfunctions.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食林木、斑点香料与蕨类

## 快速判断

- 臃肿常青树、糖木树、带斑点的小灌木和蕨类植物都有暴食起始布局条目。固定树型与通用入口可共用工厂，默认动画和实际主模拟选型应分别阅读。[注册表](#注册与构造)及[起始布局](#起始布局与生成)。
- 糖木树的共用构造拦截右键 `CHOP`。装取汁器、卸下和收取由公共动作候选与主模拟组件条件决定，见[砍伐与接桶动作](#砍伐与接桶动作)。[树的动作覆写](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L44-L46) [候选分流](../../../raw/current/scripts/componentactions.lua#L714-L722)
- 碾磨石配方明确消费 3 个带斑点的小枝换 1 份斑点香料。枝条、蕨叶以及木材和树液的实际采集由事件服务端结算。旧模式入口见[[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L188) [事件加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

四个加载文件列于 `PREFABFILES`。共同构造先联网、设置动画和通用表现，以 `SetPristine` 后的主模拟分支接入 `event_server_data`。[常青树与蕨](../../../raw/current/scripts/prefablist.lua#L981-L982) [糖木和香料](../../../raw/current/scripts/prefablist.lua#L1018-L1019) [加载分支](../../../raw/current/scripts/gamelogic.lua#L257-L262)

| 注册名 | 共同构造与形态差异 | 主模拟后置 |
|---|---|---|
| `quagmire_evergreen` | `MakeTree(nil, ...)`，初始动画使用 `_normal` 后缀。共用小地图 `evergreen_lumpy.png`、半径 .25 的障碍物和 `evergreen_sparse` 名称覆写，简中为臃肿常青树。 | 先 `master_postinit(inst, nil)`，再 `master_postinit_tree(inst)`。[共用构造](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L32-L68) [包装工厂](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L73-L86) [通用注册](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L114) [译名](../../../raw/current/scripts/languages/chinese_s.po#L345245-L345247) |
| `quagmire_evergreen_small`、`quagmire_evergreen_normal`、`quagmire_evergreen_tall` | `TREE_DEFS` 行决定固定编号及 `_short`、`_normal`、`_tall` 初始动画后缀。 | 同为 `MakeTree`，共同后置得到编号，再执行树形态后置。[定义](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L16-L29) [注册循环](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L105-L108) |
| `quagmire_evergreen_stump` | `MakeStump` 先调用 `fn(nil)`，共用初始动画与标签来自该函数。 | 先 `master_postinit(inst, nil)`，然后执行 `master_postinit_stump(inst)`，不同于树形态的第二段。[树桩包装](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L89-L102) [注册](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L111) |
| 糖木树 `quagmire_sugarwoodtree` | `MakeTree(nil, ...)` 共用构造以 `DEFAULT_TREE_DEF = 2` 选普通动画 bank，加 `sugarwoodtree`、`tappable` 并隐藏初始取汁器与伤口符号。 | 后置仍接收原始的 `nil` 及 `TREE_DEFS`。包装返回前将主模拟实体 Prefab 名设为通用名。[默认定义](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L23-L38) [动画与标签](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L65-L89) [包装](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L94-L104) [通用注册](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L113) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351135-L351137) |
| `quagmire_sugarwoodtree_small`、`quagmire_sugarwoodtree_normal`、`quagmire_sugarwoodtree_tall` | 三个注册名由 `TREE_DEFS` 与索引循环构造，按编号指向小、普通、大动画 bank。 | 事件后置收到指定编号，随后共用包装仍设主模拟实体名为 `quagmire_sugarwoodtree`。Lua 生成入口保留工厂已设的实体名。[定义](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L24-L38) [后置](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L85-L104) [注册循环](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L107-L110) [生成入口](../../../raw/current/scripts/mainfunctions.lua#L387-L405) |
| 带斑点的小灌木 `quagmire_spotspice_shrub` | 联网场景植株，碰撞半径 .3，设置小地图，使用 `quagmire_spiceshrub` 动画，预加 `plant`、`quagmire_wildplant`。 | `master_postinit_shrub`，声明小枝为依赖。[构造](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L18-L47) [小枝依赖](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L8-L11) [注册](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L100) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351125-L351127) |
| 带斑点的小枝 `quagmire_spotspice_sprig` | 联网物品，用小枝动画。`MakeInventoryPhysics` 配置物品物理。 | `master_postinit_sprig`。[构造](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L50-L71) [注册](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L101) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351130-L351132) |
| 斑点香料 `quagmire_spotspice_ground` | 联网食材，使用成品动画，预加 `quagmire_stewable`。 | `master_postinit_ground`，声明 `quagmire_burnt_ingredients` 为依赖。[构造](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L74-L97) [依赖](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L13-L16) [注册](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L102) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351120-L351122) |
| 蕨类植物 `quagmire_fern` | 联网场景植株，共用 `ferns` bank、`cave_ferns` build、半径覆写 .4，预加 `quagmire_wildplant`。 | `master_postinit`，声明 `foliage` 为依赖。[依赖与构造](../../../raw/current/scripts/prefabs/quagmire_fern.lua#L6-L33) [注册](../../../raw/current/scripts/prefabs/quagmire_fern.lua#L38) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350305-L350307) |

普通模式的臃肿常青树 `evergreen_sparse` 独立注册，暴食常青树族借用它的显示名键。暴食蕨 `quagmire_fern` 与普通洞穴蕨 `cave_fern` 各自注册，两者的简中译名同为「蕨类植物」。[普通常青树工厂](../../../raw/current/scripts/prefabs/evergreens.lua#L987-L989) [普通常青树注册](../../../raw/current/scripts/prefabs/evergreens.lua#L996) [暴食树名覆写](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L58) [洞穴蕨注册](../../../raw/current/scripts/prefabs/cave_fern.lua#L69) [洞穴蕨译名](../../../raw/current/scripts/languages/chinese_s.po#L343490-L343492)

## 起始布局与生成

`quagmire` 地点选择 `quagmire_startlocation`，以 `Quagmire_Kitchen` 为起始静态布局。世界生成从起始位置读 `start_setpeice`，故事生成在起始节点登记一次该布局。静态布局转换读取前景对象的 `type` 并建立布局条目。[地点](../../../raw/current/scripts/map/locations.lua#L60-L65) [起始位置](../../../raw/current/scripts/map/startlocations.lua#L140-L144) [读取起始位置](../../../raw/current/scripts/map/forest_map.lua#L412-L418) [起始节点登记](../../../raw/current/scripts/map/storygen.lua#L653-L659) [布局路径](../../../raw/current/scripts/map/layouts.lua#L992-L997) [静态对象](../../../raw/current/scripts/map/static_layout.lua#L75-L81)

节点消费该布局时先尝试预留空间，取得预留位置才会逐项放置，放置点通过陆地检查才登记实体记录及配置数据。后续清理会移除被判为不可通行图块上的记录，适用的数量覆写还能减少对应 Prefab 的记录，剩余实体表写进 `save.ents`。主模拟装载时从 `savedata.ents` 补齐记录的 Prefab 名并调用 `SpawnSaveRecord`。生成成功、定位后仍有效的实体会收到记录的 `saved.data`，由 `SetPersistData` 继续处理。[节点消费布局](../../../raw/current/scripts/map/graphnode.lua#L257-L269) [预留](../../../raw/current/scripts/map/object_layout.lua#L415-L416) [放置门禁](../../../raw/current/scripts/map/object_layout.lua#L445) [放置回调](../../../raw/current/scripts/map/object_layout.lua#L479-L484) [陆地判断](../../../raw/current/scripts/map/graphnode.lua#L238-L244) [记录写入](../../../raw/current/scripts/map/graphnode.lua#L212-L228) [清理和减量](../../../raw/current/scripts/map/forest_map.lua#L899-L929) [保存实体表](../../../raw/current/scripts/map/forest_map.lua#L986) [世界装载](../../../raw/current/scripts/gamelogic.lua#L615-L619) [生成及有效性](../../../raw/current/scripts/mainfunctions.lua#L464-L477) [传入配置数据](../../../raw/current/scripts/mainfunctions.lua#L503)

| 布局中可直接定位的对象 | 布局证据 |
|---|---|
| `quagmire_evergreen`、`quagmire_evergreen_small`、`quagmire_evergreen_stump` | [通用树](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2495) [小树](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L5816) [树桩](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4908) |
| `quagmire_sugarwoodtree`、`quagmire_sugarwoodtree_normal`、`quagmire_spotspice_shrub`、`quagmire_fern` | [通用糖木](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1163) [普通型糖木](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1515) [灌木](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1064) [蕨类](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1372) |
| `quagmire_hoe`、`quagmire_potato_planted` | [[reference/prefabs/quagmire-planting-tools#关联机制导航|锄头获取]]、[[reference/prefabs/quagmire-crops-and-seeds#关联机制导航|预置土豆植株]] |

常青树的 `_normal`、`_tall` 和糖木的 `_small`、`_tall` 由工厂明确注册，起始布局的前景对象类型未直接指定这四名。通用工厂的初始动画只说明构造时状态，运行期最终树型取决于事件服务端后置。[常青树后置](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L54-L68) [糖木后置](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L71-L89)

## 砍伐与接桶动作

- 糖木把 `IsActionValid` 覆写为先过滤右键 `CHOP`，余下再走 `EntityScript.IsActionValid`。工具动作候选会调用这个校验，左键仍由常规动作校验决定。这个控制点为右键留出采集与接桶交互。[覆写与末端调用](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L44-L46) [挂接](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L79-L83) [工具候选](../../../raw/current/scripts/componentactions.lua#L1854-L1863) [通用校验](../../../raw/current/scripts/componentactions.lua#L3274-L3282)
- 使用已登记 `quagmire_tapper` 组件动作的物品时，目标须有 `tappable`，工具须无 `fire`、`burnt`，才加入 `TAPTREE`。树侧 `quagmire_tappable` 的场景动作要求树自身无 `tappable`、无 `fire`。右键默认给 `TAPTREE`，若树有 `tapped_harvestable`，且角色任一装备槽的物品带 `CHOP_tool`，则给 `HARVEST`。左键在树有 `tapped_harvestable` 时给 `HARVEST`。[物品候选](../../../raw/current/scripts/componentactions.lua#L1667-L1670) [树侧候选](../../../raw/current/scripts/componentactions.lua#L714-L722) [装备查询与客户端分支](../../../raw/current/scripts/components/inventory_replica.lua#L248-L257) [主模拟装备槽](../../../raw/current/scripts/components/inventory.lua#L384-L390)
- 糖木的共用工厂预加 `tappable`。该标签存在时，树侧场景分支会跳过，符合条件的取汁器仍能从物品侧提供 `TAPTREE` 候选。主模拟后置何时或是否改变该标签待核验。[初始标签](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L65-L69) [后置入口](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L83-L89)
- 执行 `TAPTREE` 先查目标 `quagmire_tappable`。已接桶走 `UninstallTap(doer)`，否则在物品持有 `quagmire_tapper` 时调用 `InstallTap(doer, item)`。两条代码在调用之后直接成功返回，安装和卸桶的副作用留给组件。公共 `HARVEST` 落到 `quagmire_tappable` 分支时返回该组件的 `Harvest(doer)` 结果。[接卸执行](../../../raw/current/scripts/actions.lua#L4776-L4784) [采收分流](../../../raw/current/scripts/actions.lua#L2652-L2659) [树液分支](../../../raw/current/scripts/actions.lua#L2670-L2678)

## 关联机制导航

| 对象 | 接线与边界 | 入口 |
|---|---|---|
| 碰撞、庇护与积雪 | 两个树工厂的 `MakeObstaclePhysics` 加 `blocker` 与物理对象，`MakeSnowCoveredPristine` 覆写并隐藏雪符号，二者预加 `shelter`。玩家 `sheltered` 在非树冠路径以半径 2 查询该标签，排除包括 `stump`、`burnt` 在内的类型。树桩后置是否及何时改标签待核验。 | [常青树](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L43-L60) [糖木](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L58-L79) [障碍 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L665) [雪符号](../../../raw/current/scripts/standardcomponents.lua#L843-L848) [庇护消费者](../../../raw/current/scripts/components/sheltered.lua#L63-L81) |
| 树液桶及掉落声明 | 糖木动画覆写包含取汁器资源，`quagmire_sapbucket` 工厂的主模拟配置也交给事件模块。糖木列树液、变质树液、木材和枝条为依赖。常青树列 `log` 与松针。实际掉落、树液产量和正常／变质分支留给事件模块。 | [桶装配](../../../raw/current/scripts/prefabs/quagmire_sapbucket.lua#L15-L25) [糖木依赖](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L11-L20) [常青树依赖](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L10-L13) [[reference/prefabs/quagmire-sap-and-syrup#交易与在树上采集|树液桶交易与采集]]、[[reference/prefabs/sugarwood_leaf_fx#关联机制导航]] |
| 碾磨石与炖煮候选 | 暴食世界共用初始化建立 `QUAGMIRE_MEALINGSTONE` 页签配方，消耗 3 个 `quagmire_spotspice_sprig`，默认产出 1 份 `quagmire_spotspice_ground`。碾磨石工厂把香料列入 `WARES` 交事件后置。成品的 `quagmire_stewable` 标签供容器互动的活动分支读取。 | [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188) [磨石货品](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L11-L20) [磨石后置](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L47-L55) [[reference/prefabs/quagmire-crops-and-seeds#关联机制导航|配方执行与炖煮候选]] |
| 蕨类与灌木采集 | 工厂分别声明 `foliage` 与带斑点的小枝。公共 `PICK` 可调用真正挂载在目标上的 `pickable:Pick`，两个暴食宿主的采摘配置、再生与统计标签消费者需追事件包。 | [采摘执行](../../../raw/current/scripts/actions.lua#L1934-L1945) [蕨后置](../../../raw/current/scripts/prefabs/quagmire_fern.lua#L24-L33) [灌木后置](../../../raw/current/scripts/prefabs/quagmire_spiceshrub.lua#L34-L45) [[reference/prefabs/lichen-foliage#关联机制导航]] |

## 常见陷阱与限制

- 糖木有树桩小地图资源，同文件的工厂只闭合通用入口与三种固定树型。常青树则有独立的树桩注册和第二段后置。糖木的树桩形态如何进入与恢复、两个树族如何从树变成树桩，需要事件服务端代码补证。[糖木资源](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L1-L8) [糖木返回集](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L107-L115) [常青树桩配置](../../../raw/current/scripts/prefabs/quagmire_evergreen.lua#L89-L114)
- 本版快照缺少 `quagmire_event_server` 目录。树液、松针及糖木叶特效的依赖声明和公共动作候选可以分别定位，但采集后的具体物品、计时、数量和 FX 生成尚待核对主模拟组件与回调。[加载器](../../../raw/current/scripts/entityscript.lua#L77-L86) [糖木后置](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L85-L89)

## 验证记录

- 源码审阅（Steam buildid 26797476）覆盖 13 个注册、简中名字路径、起始布局、接桶动作分流及斑点香料配方。
- 未覆盖事件服务端的内部树型变化、采集和再生、树液产量与结算、FX 生成及存读档。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
