---
title: "月亮码头海盗旗（pirate_flag_pole）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月亮码头与海盗船上的装饰旗杆，袭击和宝藏投递共用生成入口。锤拆未烧焦的旗杆返 1 黑旗、1 木头，烧焦后仍返这两件。宝藏中的专属蓝图可教授建造。"
aliases: ["pirate_flag_pole", "pirate_flag_pole_placer", "月亮码头海盗旗", "海盗旗杆", "锤海盗旗", "怎么获得黑旗", "海盗旗蓝图"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pirate_flag_pole.lua", "prefabutil.lua", "prefabs/blueprint.lua", "prefabs/pirate_stash.lua", "map/layouts.lua", "map/static_layouts/monkeyisland_01.lua", "map/monkeyisland_worldgen.lua", "components/piratespawner.lua", "components/lootdropper.lua", "components/workable.lua", "components/map.lua", "components/builder.lua", "recipe.lua", "recipes.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 月亮码头海盗旗（pirate_flag_pole）

## 快速判断

- 职责与适用。装饰旗杆兼障碍物。月亮码头的固定布局和延伸码头生成可放旗，海盗船的共用工厂也在生成点另放一根，玩家定向刷船之后才判定是否改作宝藏投递。旗杆自身提供小地图图标、装饰动画及锤拆，船员和船的行为由世界海盗组件另行接线。[固定布局](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L785-L790)、[码头生成](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L114-L133)、[海盗船生成](../../../raw/current/scripts/components/piratespawner.lua#L283-L299)、[投递分支](../../../raw/current/scripts/components/piratespawner.lua#L396-L424)
- 优先使用。找[[reference/prefabs/blackflag|黑旗]]可拆已经生成的旗杆。要自行造旗杆，先看[世界生成与学习建造](#世界生成与学习建造)中的蓝图和放置条件。[返料接线](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L14-L20)、[配方](../../../raw/current/scripts/recipes.lua#L639)
- 重要副作用。正常旗杆有 3 点锤拆工作量，完全烧焦后只剩 1 点。完成时按配方返黑旗、木头各 1 件，烧焦另有 40% 几率多掉 1 木炭。[工作量](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L128-L140)、[烧焦回调](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[通用掉落](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[木炭判定](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)
- 修改边界。网络实体、`structure` 标签、障碍物与地图图标在共同构造段，拆除、燃烧、编号和读存档逻辑在主模拟。[构造](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L102-L157)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pirate_flag_pole` | `fn` 设半径 0.2 的障碍物碰撞、智能间距半径 0.75、地图图标与初始 `idle1` 动画；`SetPristine` 后主模拟挂检查、锤拆、燃烧和传播。 | 简中 NAMES 是“月亮码头海盗旗”。[注册](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L162)、[构造](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L102-L157)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L349760-L349762) |
| `pirate_flag_pole_placer` | `MakePlacer` 创建不联网、不存档的放置预览，挂 `placer` 组件。 | 旗杆配方引用此注册，动画为 `placer`。[注册](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L163)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L32)、[配方](../../../raw/current/scripts/recipes.lua#L639) |

## 世界生成与学习建造

1. 月亮码头可从 `MonkeyIsland` 固定布局放旗。延伸码头成功铺设新的猴岛码头格后，按表抽一种附加实体。旗杆占该次抽取的 0.03，生成位置在该格中心附近随机偏移。这个概率针对成功铺设且执行抽取的码头格。[布局入口](../../../raw/current/scripts/map/layouts.lua#L1123-L1124)、[布局点](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L785-L790)、[码头格抽取](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L95-L133)、[概率表](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L356-L371)
2. 海盗船的共用工厂先生成并初始化 `boat_pirate`，再把独立旗杆放到同一世界坐标。玩家定向刷船还要求玩家在平台上并找到合格的海面生成点。船与旗杆已生成后，受强制投递参数或允许投递时的随机判定影响，船员状态可改为宝藏投递，并另生成宝藏和加农炮。因此普通袭击船和这一路的宝藏投递船都带旗杆。生成片段登记船与船员，没有将旗杆登记到船员数据中。船的 `boatcrew`、休眠消失及炮击监听由海盗组件设在船上。船消失时，属于船平台实体集合且符合清理条件的结构按通用分支移除。[刷船与旗杆](../../../raw/current/scripts/components/piratespawner.lua#L283-L299)、[平台与生成点](../../../raw/current/scripts/components/piratespawner.lua#L376-L406)、[投递判定与加装](../../../raw/current/scripts/components/piratespawner.lua#L406-L424)、[船员入表](../../../raw/current/scripts/components/piratespawner.lua#L337-L367)、[船体初始化与消失](../../../raw/current/scripts/components/piratespawner.lua#L93-L122)
3. 新建 [[reference/prefabs/pirate_stash#藏宝点的生成与位置|海盗宝藏]] `pirate_stash` 时，随机表有 50% 几率将旗杆专属蓝图放入宝藏，挖开后可取得剩存物品。学过蓝图后，黑旗 1、木头 2 制作旗杆，配方为 `TECH.LOST`。配方经通用的 `BUILDMODE.LAND` 地表／船平台可通行性与净空检查，最小间距 1.5，没有自定义码头绑定。专属蓝图由蓝图工厂注册，详见[[reference/prefabs/blueprints|蓝图]]。[宝藏生成与抽取](../../../raw/current/scripts/components/piratespawner.lua#L606-L629)、[挖宝](../../../raw/current/scripts/prefabs/pirate_stash.lua#L21-L62)、[专属登记](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)、[配方](../../../raw/current/scripts/recipes.lua#L639)、[放置默认](../../../raw/current/scripts/recipe.lua#L117-L121)、[LAND 默认](../../../raw/current/scripts/recipe.lua#L143-L148)、[放置入口](../../../raw/current/scripts/components/builder.lua#L1118-L1122)、[地图检查](../../../raw/current/scripts/components/map.lua#L624-L642)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inspectable`、`workable`、`lootdropper` | 可检查；锤击时未烧焦才播受击动画，完成时结算掉落、生成木质坍塌特效并移除。 | 主模拟。原版未设置专用固定掉落表，`lootdropper` 默认按配方生成。工作量耗尽落到完成回调。 | [[reference/components/lootdropper|lootdropper]]；[回调](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L14-L27)、[挂载](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L128-L135)、[工作量执行](../../../raw/current/scripts/components/workable.lua#L148-L164)、[掉落默认](../../../raw/current/scripts/components/lootdropper.lua#L1-L19)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) |
| 组件：`burnable`、`propagator` | 由中型结构燃烧及传播 helper 挂载。烧焦取消当时的旗帜定时任务，走结构烧焦逻辑，换烧焦动画、关闭小地图图标并将剩余工作改为 1。 | 主模拟。点燃回调走通用燃烧逻辑，存档时正在燃烧的旗也记 `burnt`，加载触发烧焦回调。 | [挂载](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L137-L140)、[自定义回调](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L35-L45)、[通用烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[存读](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L71-L87) |
| 资源与状态：`flag_number` | 主模拟用 `01` 至 `04` 覆盖旗面 symbol；工作与建好动画各接回 `idle1`。空闲任务在随机延时后、当前动画恰为 `idle1` 时插播 `idle2` 或 `idle3`。 | 非 `POPULATING` 时工厂调用选色，未烧焦且带记录时加载选号；休眠取消任务，唤醒重新调度。 | [工作与建造](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L22-L33)、[空闲与选色](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L47-L65)、[存读与休眠](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L71-L98)、[构造接线](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L142-L157) |
| 关联 Prefab：`blackflag`、`collapse_big` | 黑旗作为配方材料和通用锤拆返料。拆完旗杆另生成木质坍塌特效。返出的黑旗也可用来制作[[reference/prefabs/polly_rogers#放出收回与替补|波莉·罗杰的帽子]]。[帽子配方](../../../raw/current/scripts/recipes.lua#L558) | 装饰图案来自旗杆自己的动画资源，实物在掉落组件生成。 | [[reference/prefabs/blackflag|黑旗]]；[资源与依赖](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L3-L19)、[旗面](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L59-L65)、[掉落实物](../../../raw/current/scripts/components/lootdropper.lua#L382-L391) |

## 常见陷阱与限制

- **锤拆按配方返料。** 普通工作完成逐项向上取整应用 50%，烧焦用 25%，对黑旗 1＋木头 2 均为各 1 件。烧焦另判木炭。燃烧中的结构走通用烧损检查，该结构的返回材料也没有对应的烧毁替换表条目。[配方](../../../raw/current/scripts/recipes.lua#L639)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[按项取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[烧损处理](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)、[替换表](../../../raw/current/scripts/tuning.lua#L4529-L4548)
- **旗杆只接本身的装饰与拆除行为。** 主模拟工厂没有船锚、船帆或船员接线。若要改袭击或泊船逻辑，分别查世界的[[reference/components/piratespawner|海盗生成器]]和[[reference/prefabs/boat|船体]]，地图图标仅表明旗杆位置。[旗杆组件](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L111-L157)、[刷船](../../../raw/current/scripts/components/piratespawner.lua#L283-L299)

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对旗杆蓝图抽取对应的海盗宝藏生成入口。

- 源码审阅。2026-11-21，Steam build 26474873。核本体与预览、固定布局、码头随机点、海盗船生成、专属蓝图、放置判定、存读、锤拆和烧焦返料。
- 未覆盖。逐布局实际可达点、平台运行与离线回收的边界、动画素材内容。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
