---
title: "土地夯实器（turfcraftingstation）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "土地夯实器同时提供环境和沼泽地皮的二级科技。配方在普通制作栏原型，档案馆和圣殿的图纸各有发放入口。"
aliases: ["turfcraftingstation", "turfcraftingstation_placer", "土地夯实器", "地皮工作台", "土地夯实器图纸", "制作地皮", "制作沼泽地皮"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/turfcraftingstation.lua", "prefabs/archive_lockbox.lua", "prefabs/vaultroom_defs.lua", "map/archive_worldgen.lua", "map/forest_map.lua", "components/prototyper.lua", "components/craftingstation.lua", "components/builder.lua", "components/lootdropper.lua", "prefabutil.lua", "recipes.lua", "recipes_filter.lua", "constants.lua", "tuning.lua", "standardcomponents.lua", "widgets/widgetutil.lua", "widgets/redux/craftingmenu_widget.lua", "simutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 土地夯实器（turfcraftingstation）

## 快速判断

- **职责与适用。** 土地夯实器同一棵原型树给出 `TURFCRAFTING=2`、`MASHTURFCRAFTING=2`。前者对应森林、草地、洞穴等环境地皮，后者对应沼泽地皮。这两组配方每次做 4 张。[设施接线](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L125-L135) [科技树](../../../raw/current/scripts/tuning.lua#L1439-L1442) [地皮配方](../../../raw/current/scripts/recipes.lua#L707-L733)
- **优先使用。** 在已选中该站取得科技时，从普通制作菜单的装饰分类原型。常规地皮原型成功便可学会。站体虽挂有 `craftingstation` 组件，原版菜单配置 `is_crafting_station=false`，专属站点栏不会因这座站开启。[菜单配置](../../../raw/current/scripts/recipes.lua#L15-L15) [装饰条目](../../../raw/current/scripts/recipes_filter.lua#L1653-L1675) [菜单栏](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L285) [学习](../../../raw/current/scripts/components/builder.lua#L1079-L1087)
- **重要副作用。** 建造配方属 `TECH.LOST`。档案馆或圣殿设施的锁箱可以发土地夯实器图纸。档案馆地皮和圣殿地皮各属其他 `TECH.LOST` 配方，随锁箱分支组合发图纸，夯实器提供的两路科技不会直接解锁这两种地皮。[建造](../../../raw/current/scripts/recipes.lua#L390-L390) [锁箱映射](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L47-L85) [地皮配方](../../../raw/current/scripts/recipes.lua#L723-L724)
- **修改边界。** 本页覆盖站体建造、科技、配方来源和拆除。实际地皮部署、挖起、回收由各地皮物品和地图接口处理，见[[reference/prefabs/turfs|地皮物品]]。[建筑构造](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L93-L150)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `turfcraftingstation` 土地夯实器 | `fn` 创建联网站体，预置 `structure`、`prototyper` 标签和积雪 symbol。主模拟设原型站科技、配方表组件、锤击与月雹堆积 | 建造用铥矿 ×1、切石 ×3、潮湿黏糊 ×1，`min_spacing=2`，部署智能半径 1。[分界与构造](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L93-L150) [建造配方](../../../raw/current/scripts/recipes.lua#L390-L390) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L353670-L353672) |
| `turfcraftingstation_placer` | 同厂 `MakePlacer`，复用站体 bank／build 和 `idle` | 本地、无网络的建造预览，随主体归属。[同厂返回](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L155-L156) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 阶段与条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `prototyper` 与玩家 `builder` | 复制 `TUNING.PROTOTYPER_TREES.TURFCRAFTING` 给当前使用者，选站变化前后管理开关动作 | 首名使用者开站，最后一名离开关站，制作触发回调后播放 `use` | [[reference/components/prototyper]]、[[reference/components/builder]] [挂载](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L129-L135) [开关与制作表现](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L41-L45) [开站和使用](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L60-L85) [使用者集合](../../../raw/current/scripts/components/prototyper.lua#L36-L65) [取树](../../../raw/current/scripts/components/builder.lua#L254-L274) |
| 组件 `craftingstation` | 配方表初始化为空，站体工厂没有 `LearnItem` 配表。学习的条目可随组件存读档 | 玩家仅从已选中站的有效 `nounlock` 条目取组件临时配方。原版该站地皮按树级判定和人物原型学习 | [[reference/components/craftingstation]] [构造](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L125-L135) [空表及接口](../../../raw/current/scripts/components/craftingstation.lua#L1-L30) [组件存读档](../../../raw/current/scripts/components/craftingstation.lua#L86-L98) [临时条目消费](../../../raw/current/scripts/components/builder.lua#L276-L299) |
| 组件 `workable`、`lootdropper`、`inspectable`、`hauntable` | 可检视及接受小值作祟设置，锤击工作量 4。末次调用默认配方返料，再生成木质 `collapse_small` | 主模拟，仅未烧焦的站播放受击动画 | [[reference/components/workable]]、[[reference/prefabs/collapse_big#注册与构造]] [挂载](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L125-L150) [锤击回调](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L14-L39) |
| 组件 `lunarhailbuildup` 与积雪显示 | `MakeSnowCovered` 在联网主模拟挂月雹堆积，后设小型堆积的工作量与月光玻璃数量 | 积雪与可敲除的月雹堆积共用 symbol 更新 | [[reference/components/lunarhailbuildup]] [宿主调用](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L137-L144) [雪层与月雹](../../../raw/current/scripts/standardcomponents.lua#L843-L898) [小型配置](../../../raw/current/scripts/standardcomponents.lua#L909-L914) |
| 资源 `turfcraftingstation` | 同名动画 bank／build 与图标，播放开关、操作、落成和锤击表现 | 受击时按当前开站状态继续循环或回到待机 | [资源表](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L3-L7) [受击](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L25-L39) [落成](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L87-L91) |

## 图纸与配方来源

- **档案馆与圣殿。** 洞穴地图处理器按档案馆产品列表轮转，可分配 `turfcraftingstation` 给饮水机。圣殿 `fountain1` 布局另造 `turf_vault` 产品的饮水机。放出的锁箱携带产品键。收到 `onteach` 并开始启动动画后，锁箱延迟 `174/30` 秒（5.8 秒）结算。按结算时的箱体位置，找距离严格小于 20、可见、存活且有 `builder` 的玩家。开箱后离开且结算时仍在范围外的玩家不在发放名单，后来到场并满足条件的玩家可进入名单。对每条配方单独检查 `KnowsRecipe`，未学的对应图纸生成成功后才交给玩家的 `inventory:GiveItem`。产品为 `turfcraftingstation` 时组合是土地夯实器与档案馆地皮，为 `turf_vault` 时是圣殿地皮与土地夯实器。启动和完整奖励流程见[[reference/prefabs/archive-lockbox|档案馆锁箱与饮水机]]，学习接口见[[reference/prefabs/blueprints|蓝图]]。[档案馆调用](../../../raw/current/scripts/map/forest_map.lua#L934) [轮转产品](../../../raw/current/scripts/map/archive_worldgen.lua#L19-L28) [圣殿造站](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L929-L935) [产品配置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L981-L985) [传给锁箱](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L332-L340) [启动事件](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L153-L159) [启动与授予](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L47-L107) [范围判定](../../../raw/current/scripts/simutil.lua#L143-L156)
- **两路科技与原型。** 15 个 `TECH.TURFCRAFTING_TWO` 条目包括森林、草地、洞穴各色菌地皮及排气孔地皮。`TECH.MASHTURFCRAFTING_TWO` 对应 `turf_marsh`，用芦苇 ×1、腐烂物 ×2 得 4 张。两路均按配方的科技轴比较，选择该站能同时满足。制作从常规装饰列表发起，首做成功回调可以把配方写给人物，后来用已学配方制作不必继续选中这座站。[等级](../../../raw/current/scripts/constants.lua#L1306-L1307) [普通列表](../../../raw/current/scripts/recipes_filter.lua#L1653-L1675) [配方](../../../raw/current/scripts/recipes.lua#L707-L721) [排气孔](../../../raw/current/scripts/recipes.lua#L733-L733) [科技判断](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L23) [已学查询](../../../raw/current/scripts/components/builder.lua#L883-L888) [菜单制作与学习](../../../raw/current/scripts/components/builder.lua#L1041-L1089) [写入配方表](../../../raw/current/scripts/components/builder.lua#L451-L472)

## 锤拆与存档边界

- 原版工厂及其辅助函数未挂可燃／传播组件。锤拆的熄火检查只在已有 `burnable` 且正燃烧时执行。正常锤拆走默认配方返料，比例 0.5、逐项向上取整，因此为铥矿 ×1、切石 ×2、潮湿黏糊 ×1，另生成木质小倒塌效果。[构造](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L125-L150) [回调](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L14-L23) [比例](../../../raw/current/scripts/tuning.lua#L155-L156) [取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [配方返料入口](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)
- 存档回调保留 `data.burnt` 的保存处理，加载这个标记时直接调用当前 `burnable.onburnt`。如果外部代码引入了焦标记，读回这条路径也需要实际提供 `burnable` 及其 `onburnt` 回调。[宿主保存和恢复](../../../raw/current/scripts/prefabs/turfcraftingstation.lua#L48-L58)

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核对注册、图纸分配和发放、两路科技、常规菜单学习与锤拆存档。
- 未覆盖：旧档特殊焦标记、改装可燃组件、月雹动画及地图实际生成位置的实机复现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
