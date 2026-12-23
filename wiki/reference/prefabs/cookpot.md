---
title: "烹饪锅与远古窑（cookpot、archive_cookpot）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "烹饪锅与档案馆远古窑共用四格投料、选菜计时、成品取出与燃烧结算，分别使用自己的配方表键。远古窑有随布局预装尘土块的入口。"
aliases: [cookpot, archive_cookpot, cookpot_placer, 烹饪锅, 远古窑, 固定锅投料, 档案馆尘土块, cookpot_candy, cookpot_cauldron, cookpot_cauldronp, cookpot_clay, cookpot_kitchen, cookpot_planet, cookpot_survival, cookpot_tureen]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: [prefabs/cookpot.lua, prefablist.lua, prefabutil.lua, recipes.lua, constants.lua, containers.lua, components/container.lua, components/container_replica.lua, entityreplica.lua, componentactions.lua, actions.lua, components/stewer.lua, cooking.lua, preparedfoods.lua, preparednonfoods.lua, tuning.lua, standardcomponents.lua, components/lootdropper.lua, prefabs/structure_collapse_fx.lua, entityscript.lua, mainfunctions.lua, gamelogic.lua, map/maze_layouts.lua, map/static_layouts/rooms/archive_start/archive_start.lua, map/static_layouts/rooms/archive_hallway/two.lua, scenarios/archive_cookpot.lua, scenarios/chestfunctions.lua, components/scenariorunner.lua, prefabskins.lua, prefabs/skinprefabs.lua, prefabskin.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 烹饪锅与远古窑（cookpot、archive_cookpot）

## 快速判断

- 烹饪锅（`cookpot`）和档案馆远古窑（`archive_cookpot`）是两种固定烹饪设施，共用四格单件投料、计时与取出逻辑。两者的布局参数相同，原版共用料理分别登记在各自的锅名下。[工厂返回](../../../raw/current/scripts/prefabs/cookpot.lua#L357-L362)、[布局](../../../raw/current/scripts/containers.lua#L348-L390)、[配方登记](../../../raw/current/scripts/cooking.lua#L189-L215)
- 改进锅资格查容器过滤和 `cooking.IsCookingIngredient`。改成品候选查对应锅名下的 `test`、`priority` 与 `weight`。时长及收取机制见 [[reference/components/stewer#关键接口|stewer 关键接口]]，实际菜谱见 [[index/reference/prefabs/crockpot-foods-index|锅料理索引]]。
- 开煮时就选定成品、清掉投料并锁住容器。取出做好的成品后才重新开放；烧毁会按另一条路径倒出投料或直接生成已选定的产物。[开始](../../../raw/current/scripts/components/stewer.lua#L130-L177)、[取出](../../../raw/current/scripts/components/stewer.lua#L276-L329)、[烧毁](../../../raw/current/scripts/standardcomponents.lua#L80-L92)、[火灾结算](../../../raw/current/scripts/components/stewer.lua#L184-L200)
- 建筑的玩法组件在主模拟安装，客户端通过容器 Replica 和动作标签参与交互。`cookpot_placer` 是普通锅的放置预览。可收起的 [[reference/prefabs/portable-cookpot|便携烹饪锅]] 另有自己的实体与沃利专属配方表项。[端分界](../../../raw/current/scripts/prefabs/cookpot.lua#L288-L323)、[Replica](../../../raw/current/scripts/components/container_replica.lua#L22-L53)、[沃利配方](../../../raw/current/scripts/cooking.lua#L200-L203)

## 注册与构造

`prefablist.lua` 加载 `cookpot` 文件。两个 `MakeCookPot` 调用先构造 Transform、AnimState、SoundEmitter、MiniMapEntity、Light 和 Network，添加 `structure`、`stewer` 标签并执行各自的外观初始化。主模拟在 `SetPristine` 后挂组件、接事件，再调用变体的布局初始化。两种设施都以 `cook_pot` 为动画 bank，初始动画为 `idle_empty`。[加载](../../../raw/current/scripts/prefablist.lua#L316)、[变体初始化](../../../raw/current/scripts/prefabs/cookpot.lua#L243-L265)、[共用工厂](../../../raw/current/scripts/prefabs/cookpot.lua#L267-L357)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cookpot` 烹饪锅 | `MakeCookPot` 使用 `cookpot_common`，主模拟 `WidgetSetup("cookpot")` | build `cook_pot`，地图图标 `cookpot.png`。制作配方需科学科技一级，石砖 3、木炭 6、树枝 6，指定普通锅预览以及 `min_spacing = 2`。[注册](../../../raw/current/scripts/prefabs/cookpot.lua#L360)、[初始化](../../../raw/current/scripts/prefabs/cookpot.lua#L243-L253)、[配方](../../../raw/current/scripts/recipes.lua#L475)、[科技等级](../../../raw/current/scripts/constants.lua#L1245)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L344425-L344427) |
| `archive_cookpot` 远古窑 | `MakeCookPot` 使用 `cookpot_archive`，主模拟 `WidgetSetup("archive_cookpot")` | build `cookpot_archive`，地图图标 `cookpot_archive.png`，由档案馆布局放置。工厂的窑专属回调负责外观与布局键，远古窑沿用共用烧毁及锤击回调。[注册](../../../raw/current/scripts/prefabs/cookpot.lua#L362)、[初始化](../../../raw/current/scripts/prefabs/cookpot.lua#L255-L265)、[主模拟接线](../../../raw/current/scripts/prefabs/cookpot.lua#L310-L352)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L341450-L341452) |
| `cookpot_placer` | `MakePlacer` 创建本地预览实体，禁点击、无联网组件，且 `persists = false` | 使用普通锅的 bank、build 与 `idle_empty` 动画，供 `cookpot` 配方放置时使用。[注册](../../../raw/current/scripts/prefabs/cookpot.lua#L361)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[配方](../../../raw/current/scripts/recipes.lua#L475) |

### 远古窑如何预装尘土块

- **档案馆起始房。** 布局直接放置远古窑并指定 `archive_cookpot` 场景脚本。载入世界时按记录安装 `scenariorunner`，世界完成载入后运行场景。脚本的 `OnCreate` 将 1 个尘土块交给容器，执行后清掉该场景组件。[起始布局](../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L114-L123)、[载入接线](../../../raw/current/scripts/mainfunctions.lua#L494-L503)、[执行时机](../../../raw/current/scripts/gamelogic.lua#L613-L635)、[场景脚本](../../../raw/current/scripts/scenarios/archive_cookpot.lua#L4-L19)、[物品投放](../../../raw/current/scripts/scenarios/chestfunctions.lua#L20-L42)、[场景清理](../../../raw/current/scripts/components/scenariorunner.lua#L35-L52)
- **带 `archive_cookpot_area` 的布局区域。** 区域函数每次调用在随机数小于 0.2 时给出远古窑放置记录，并附 `data.additems = {"refined_dust"}`。锅的 `OnLoadPostPass` 在有这份数据且容器仍在时生成并放入物品。20% 是区域函数内的抽取条件，实际走廊须含相应区域。[走廊区域示例](../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/two.lua#L432-L437)、[区域函数与接线](../../../raw/current/scripts/map/maze_layouts.lua#L26-L34)、[档案馆布局表](../../../raw/current/scripts/map/maze_layouts.lua#L180-L184)、[锅内放物](../../../raw/current/scripts/prefabs/cookpot.lua#L203-L209)
- 尘土块是已登记的投料，有 `decoration = 2`。琥珀美食的候选条件检查锅内是否有尘土块，其配方与去向另见 [[reference/prefabs/refined-dust#用途与消费端|尘土块的用途]]。[食材表](../../../raw/current/scripts/cooking.lua#L159)、[候选条件](../../../raw/current/scripts/preparednonfoods.lua#L29-L36)

### 固定烹饪锅皮肤

Steam build `26797476` 的 8 条注册全部以 `cookpot` 为基底，placer 或主模拟走 `cook_pot` 的换皮回调。两条恐怖大锅注册 `cookpot_cauldron`、`cookpot_cauldronp` 共用 `cookpot_cauldron` build。档案馆远古窑以自己的 `cookpot_archive` build 构造。[清单](../../../raw/current/scripts/prefabskins.lua#L491-L501) [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3454-L3539) [换皮](../../../raw/current/scripts/prefabskin.lua#L2321-L2329) [远古窑构造](../../../raw/current/scripts/prefabs/cookpot.lua#L255-L265)

其余为 `cookpot_candy` 糖果烹饪锅、`cookpot_clay` 陶锅、`cookpot_kitchen` 村舍烹饪锅、`cookpot_planet` 天体瓮烹饪锅、`cookpot_survival` 野营烹饪锅、`cookpot_tureen` 带盖汤碗。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L398455-L398492)

## 从投料到取出

1. **投料与动作。** 两种锅共用 `params.cookpot`，配置四格、格内不接堆叠。过滤要求物品 prefab 经烹饪别名归一后存在于食材表，且锅未烧焦。界面按钮根据 Replica 满格判定启用。场景动作在未烧焦、玩家未骑乘时先列出已熟成品的 `HARVEST`，否则可在右键条件成立时列出 `COOK`。普通锅和远古窑靠关盖且四格满时的 `readytocook`，或玩家本人正打开的满锅，进入场景开煮候选。[过滤与按钮](../../../raw/current/scripts/containers.lua#L348-L389)、[食材别名与表查询](../../../raw/current/scripts/cooking.lua#L177-L187)、[就绪标签](../../../raw/current/scripts/components/stewer.lua#L11-L21)、[场景动作](../../../raw/current/scripts/componentactions.lua#L846-L862)
2. **服务端开始。** `ACTIONS.COOK` 发现正在煮便直接返回成功，已有锅次继续。其他情况拒绝由别人打开的锅（`INUSE`），并要求 `CanCook()` 检查容器满格。直接调用 `StartCooking(doer)` 时它自身只要求无 `targettime` 且存在容器，模组调用需要自行保留交互层的门禁。[动作](../../../raw/current/scripts/actions.lua#L2042-L2054)、[组件入口](../../../raw/current/scripts/components/stewer.lua#L122-L147)
3. **选菜与扣料。** 烹饪经投料计数和属性值汇总后，以 `inst.prefab` 为锅键选表。先以 `test(cooker, names, tags)` 判候选，保留最高优先级的一组，再按权重择一。原版两锅均装载 `preparedfoods` 和 `preparednonfoods`，其中 `wetgoop`（失败料理）有恒真的兜底测试和优先级 −10。`preparedfoods_warly` 登记于便携锅，调味表登记于便携香料站。新菜可按目标锅名分别登记并核对对应的 `test`。固定锅沿用时长乘数 1，时长为 `TUNING.BASE_COOK_TIME × cooktime × cooktimemult`，原版基础值为 `60 × 0.3333` 秒。开始时安排计时，关盖并销毁投入的物品，随后禁止打开。[登记入口](../../../raw/current/scripts/cooking.lua#L9-L20)、[原版分表](../../../raw/current/scripts/cooking.lua#L189-L215)、[选菜](../../../raw/current/scripts/cooking.lua#L218-L287)、[兜底](../../../raw/current/scripts/preparedfoods.lua#L352-L362)、[默认乘数](../../../raw/current/scripts/components/stewer.lua#L23-L34)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L29)、[烹饪基础值](../../../raw/current/scripts/tuning.lua#L2106)、[选菜到清料](../../../raw/current/scripts/components/stewer.lua#L138-L176)
4. **锅内成品与取出。** 宿主开煮开启暖色灯和烹饪循环，完成时播放完成动画、展示成品并关灯。成品的 `potlevel` 决定展示高度，符号和 build 可由配方指定。带正数锅内保质时长的成品会开始锅内腐坏计时，到期后宿主把 `stewer.product` 改成腐烂食物。取出动作进入 `Harvest`，在 `done` 为真时实际生成物品并按配方堆叠和锅内剩余保质结算。有带库存的取出者就尝试交给库存，否则弹到锅边，随后清状态、恢复开锅。符合类别登记等条件且取出者即原烹饪者时触发烹饪指南记录。[动画和灯光](../../../raw/current/scripts/prefabs/cookpot.lua#L77-L84)、[展示与腐坏回调](../../../raw/current/scripts/prefabs/cookpot.lua#L105-L174)、[完成计时](../../../raw/current/scripts/components/stewer.lua#L65-L100)、[动作](../../../raw/current/scripts/actions.lua#L2658-L2659)、[取出与记录](../../../raw/current/scripts/components/stewer.lua#L276-L329)

## 烧毁、锤击与存读档

| 情况 | 行为与边界 |
|---|---|
| 普通或仍在燃烧时锤毁 | 两锅初始为 4 点锤击工作量。锤毁回调先灭火，再对已完成且有产物的锅调用无取出者的 `Harvest()`，之后倒出余料、结算建筑掉落、生成金属材质的 `collapse_small` 并移除锅。仍在计时的产物不走已完成的取出分支。[工厂](../../../raw/current/scripts/prefabs/cookpot.lua#L328-L343)、[拆除](../../../raw/current/scripts/prefabs/cookpot.lua#L36-L51)、[无人员取出落点](../../../raw/current/scripts/components/stewer.lua#L296-L309) |
| 烧成焦架 | 工厂接标准可燃建筑回调。烧毁先倒出余料、关闭并移除容器，再调用 `StopCooking("fire")` 清理 `stewer`。该路径有已选产物就直接尝试生成，制作中也能触发；产物的生成和落点直接由回调处理。焦架的小地图图标关闭，剩余锤击工作量设为 1。[可燃组件](../../../raw/current/scripts/standardcomponents.lua#L178-L187)、[烧毁回调](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[清理](../../../raw/current/scripts/standardcomponents.lua#L80-L92)、[火灾产物](../../../raw/current/scripts/components/stewer.lua#L184-L200) |
| 锤击建筑材料结算 | 两锅都依赖 `lootdropper` 默认按 `AllRecipes[inst.prefab]` 补入返料。普通锅的返料是石砖 2、木炭 3、树枝 3，焦架按比例算为石砖 1、木炭 2、树枝 2。远古窑使用自己的 prefab 键，原版制作表无该键，因而无这项配方返料；锅内投料与成品仍按上面的回调处理。[工厂](../../../raw/current/scripts/prefabs/cookpot.lua#L328-L333)、[普通锅配方](../../../raw/current/scripts/recipes.lua#L475)、[按配方取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L156)、[按 prefab 查配方](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)、[常数](../../../raw/current/scripts/tuning.lua#L155-L156) |
| 常规载入 | `stewer` 保存产物、完成标记、剩余秒数、锅内腐坏数据及烹饪者与食材记录。仍有剩余时间时按完成标记接续腐坏或烹饪，并调用对应展示回调；无剩余时间字段、非腐烂食物且有 `product_spoilage` 时排入零延时完成回调。其余分支恢复完成展示。载入含产物的锅会再次锁住容器。[组件存读档](../../../raw/current/scripts/components/stewer.lua#L203-L260)、[恢复展示](../../../raw/current/scripts/prefabs/cookpot.lua#L153-L167) |
| 在燃烧中保存，或载入已烧毁的锅 | 锅把这两种保存状态都记为 `burnt = true`。载入时先恢复组件数据，再由锅的 `OnLoad` 调烧毁回调并关掉烹饪灯，恢复成焦架。[保存与载入](../../../raw/current/scripts/prefabs/cookpot.lua#L190-L200)、[组件与宿主载入顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `stewer` | 接开煮、续煮、续成品展示、完成、取出、腐坏回调 | 两锅主模拟，烧毁时停止并移除 | [[reference/components/stewer#关键接口|组件接口]] · [挂载](../../../raw/current/scripts/prefabs/cookpot.lua#L310-L316)、[移除](../../../raw/current/scripts/standardcomponents.lua#L89-L92) |
| 组件与 Replica `container`、关联 Prefab `container_classified` | 开关盖回调接动画与音效，跳过容器默认开合声。服务端按变体配置布局，Replica 提供客户端槽位与锁定状态，主模拟建 classified 承载同步 | 两锅均使用列式四格 cooker 布局。烧毁时容器被移除 | [[reference/components/container#关键接口|容器接口]] · [组件与回调](../../../raw/current/scripts/prefabs/cookpot.lua#L318-L323)、[布局接线](../../../raw/current/scripts/prefabs/cookpot.lua#L243-L265)、[Replica 注册](../../../raw/current/scripts/entityreplica.lua#L5-L12)、[同步初始化](../../../raw/current/scripts/components/container_replica.lua#L22-L53)、[开锅状态同步](../../../raw/current/scripts/components/container.lua#L1-L5)、[Replica 锁定状态](../../../raw/current/scripts/components/container_replica.lua#L277-L283)、[移除](../../../raw/current/scripts/standardcomponents.lua#L80-L84) |
| 组件 `inspectable`、`hauntable` | 检查分为已烧毁、已完成、空锅与烹饪长短两档，长档门槛是剩余时间大于 15 秒。`hauntable` 设 `HAUNT_TINY`，换成失败料理的旧回调代码在注释中 | 两锅主模拟 | [[reference/components/inspectable]]、[[reference/components/hauntable]] · [检查分支](../../../raw/current/scripts/prefabs/cookpot.lua#L176-L182)、[组件接线](../../../raw/current/scripts/prefabs/cookpot.lua#L325-L337)、[旧回调注释](../../../raw/current/scripts/prefabs/cookpot.lua#L212-L240) |
| 组件 `workable`、`lootdropper` 与 FX `collapse_small` | 锤击回调按锅的状态反馈。锤毁时调用 `DropLoot`，按当前 prefab 键查询配方，有对应配方才加入返料。两锅都生成 `collapse_small` 并设置 `metal` | 两锅主模拟。原版制作表有普通锅配方，远古窑无该项配方返料 | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/prefabs/collapse_big#注册与构造|建筑倒塌特效]] · [挂载](../../../raw/current/scripts/prefabs/cookpot.lua#L328-L333)、[锤击反应](../../../raw/current/scripts/prefabs/cookpot.lua#L53-L73)、[拆除](../../../raw/current/scripts/prefabs/cookpot.lua#L36-L51)、[配方返料条件](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[FX 注册](../../../raw/current/scripts/prefabs/structure_collapse_fx.lua#L94-L95) |
| 组件 `burnable`、`propagator` | 标准中型可燃建筑及小型热传播组件，默认燃烧时长 20 秒 | 两锅主模拟，着火、灭火与烧毁由标准回调承接 | [[reference/components/burnable]]、[[reference/components/propagator]] · [挂载](../../../raw/current/scripts/prefabs/cookpot.lua#L343-L344)、[燃烧设置](../../../raw/current/scripts/standardcomponents.lua#L178-L187)、[热传播设置](../../../raw/current/scripts/standardcomponents.lua#L202-L214) |
| 组件 `lunarhailbuildup` 与积雪 helper | 公共端铺设积雪符号，主模拟调用 `MakeSnowCovered` 并使用小档积冰工作量和月亮碎片量 | 两锅，主模拟联网实体经积雪 helper 挂积冰组件 | [[reference/components/lunarhailbuildup]] · [挂载入口](../../../raw/current/scripts/prefabs/cookpot.lua#L288-L299)、[主模拟设置](../../../raw/current/scripts/prefabs/cookpot.lua#L335-L341)、[helper](../../../raw/current/scripts/standardcomponents.lua#L843-L863)、[积冰接线](../../../raw/current/scripts/standardcomponents.lua#L895-L913) |
| 资源 | 两锅声明共用锅、成品及四格界面动画包，并为普通锅配方引用的 `overridebuild` 加载资源 | [固定烹饪锅皮肤](#固定烹饪锅皮肤) | [资源声明与依赖](../../../raw/current/scripts/prefabs/cookpot.lua#L5-L34) |

## 常见陷阱与限制

- **食材能放进锅，并不足以命中目标配方。** 容器依据食材表收料，实际选菜还使用当前锅的配方表及优先级。给便携锅添加的配方需另行登记，才会参与固定锅的计算。[投料门禁](../../../raw/current/scripts/containers.lua#L373-L375)、[登记入口](../../../raw/current/scripts/cooking.lua#L9-L20)、[候选计算](../../../raw/current/scripts/cooking.lua#L238-L270)
- **烧焦结算会略过常规取出。** `StopCooking("fire")` 直接尝试生成已选产物；普通 `Harvest` 才按配方处理堆叠、保质和玩家烹饪指南。修改回调时要分别覆盖锤毁未熟和烧毁未熟两种情况。[火灾生成](../../../raw/current/scripts/components/stewer.lua#L184-L200)、[常规取出](../../../raw/current/scripts/components/stewer.lua#L276-L310)、[锤毁分支](../../../raw/current/scripts/prefabs/cookpot.lua#L36-L51)

## 验证记录

- 2026-11-21 按 Steam buildid 26474873 核验三项注册及简中名称路径、两锅工厂和主要组件、档案馆两种预装入口、原版投料至取出、火灾和锤毁结算、载入与皮肤入口。
- Steam build `26797476` 定向核对八个普通固定锅皮肤的注册、简中键、共用 build 及放置预览。
- 未逐道验证配方、逐款检查皮肤表现或解包资源。未在游戏内运行，联机传输、地图随机布局与载入时的游戏表现未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
