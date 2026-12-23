---
title: "旧式农场（基础农场、改良农场与放置预览）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对旧档名称迁移、预览接线、基础和改良农场的单株种植与肥力轮次，以及烧毁、锤拆和拆解魔杖各自的结算。"
aliases: ["slow_farmplot", "fast_farmplot", "slow_farmplot_placer", "fast_farmplot_placer", "基础农场", "改良农场", "旧农场", "旧农场放置预览", "旧农场拆解", "旧农场读档", "farmplot", "farmplot2", "farmplot3"]
tags: [prefab, building, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/farmplot.lua", "prefabutil.lua", "components/placer.lua", "components/playercontroller.lua", "prefabs/world.lua", "gamelogic.lua", "mainfunctions.lua", "debugkeys.lua", "map/layouts.lua", "map/rooms/forest/pigs.lua", "map/static_layout.lua", "map/static_layouts/teleportato_potato_layout.lua", "recipes.lua", "recipe.lua", "components/grower.lua", "components/inspectable.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabs/staff_common.lua", "componentactions.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 旧式农场（基础农场、改良农场与放置预览）

## 快速判断

- 职责与适用：基础农场和改良农场是旧式种植设施，世界依赖表保留两个本体给旧世界和模组。每座有一个种植点；现代[[reference/prefabs/farm-soil#生成栽种与破土|农田土堆]]走自己的播种链。[世界依赖](../../../raw/current/scripts/prefabs/world.lua#L249-L251) · [种植点](../../../raw/current/scripts/prefabs/farmplot.lua#L64-L76) · [两类播种动作入口](../../../raw/current/scripts/componentactions.lua#L1244-L1248)
- 优先使用：查旧名转换见[实际入口](#实际入口)，查旧农场产物和成长任务见[[reference/prefabs/legacy-farm-plants#播种与保存|农作物的生成与保存]]。`grower:RemoveCrop` 移除最后一株时扣一轮肥力，作祟另有扣减入口。[播种](../../../raw/current/scripts/components/grower.lua#L117-L146) · [移除时扣轮次](../../../raw/current/scripts/components/grower.lua#L149-L166) · [作祟](../../../raw/current/scripts/prefabs/farmplot.lua#L262-L272)
- 重要副作用：两件原版配方记录用于拆解。锤拆与拆解魔杖读取同一材料表，采用各自的返料计算。见[肥力与拆除](#肥力与拆除)。
- 修改边界：两个本体有联网壳，农场行为由主模拟组件处理；两个放置器是本地地面预览。农场附属装饰见[[reference/prefabs/farm-decor#生成与切换|农场装饰的生成与切换]]。[本体端分界](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L325) · [放置器工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| 基础农场 `slow_farmplot` | `plot(2)`，主模拟初始化 `grower` 等组件 | 地图图标 `farm2.png`，初始肥力 20 轮，基准成长时长乘 `0.6667`。[注册](../../../raw/current/scripts/prefabs/farmplot.lua#L376) · [配置](../../../raw/current/scripts/prefabs/farmplot.lua#L327-L336) · [时间倍率](../../../raw/current/scripts/tuning.lua#L1624-L1627) |
| 改良农场 `fast_farmplot` | `plot(3)`，同厂 | 图标 `farm3.png`，初始肥力 30 轮，基准成长时长乘 `0.333`。[注册](../../../raw/current/scripts/prefabs/farmplot.lua#L377) · [图标](../../../raw/current/scripts/prefabs/farmplot.lua#L284-L298) · [配置](../../../raw/current/scripts/prefabs/farmplot.lua#L327-L336) · [时间倍率](../../../raw/current/scripts/tuning.lua#L1624-L1627) |
| `slow_farmplot_placer` | `MakePlacer`，地面朝向；装饰后置函数为 `placerdecor(2)` | 本地、禁止睡眠、不入档，使用 `farmplot` bank／build 的循环 `full` 动画，镜头相对旋转偏移 90°。[注册](../../../raw/current/scripts/prefabs/farmplot.lua#L378) · [构造](../../../raw/current/scripts/prefabutil.lua#L1-L18) · [朝向与后置](../../../raw/current/scripts/prefabutil.lua#L31-L64) · [旋转消费](../../../raw/current/scripts/components/placer.lua#L508-L515) |
| `fast_farmplot_placer` | 同厂，装饰后置函数改为 `placerdecor(3)` | 对应改良农场布局；同样通过 `placer` 组件处理预览。[注册](../../../raw/current/scripts/prefabs/farmplot.lua#L379) · [装饰接线](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L368) |

本体共同初始化 Transform、AnimState、SoundEmitter、MiniMapEntity 和 Network，加 `structure`，以 `farmplot` bank／build 播放地面背景层的 `full`。烧毁同步布尔值在 `SetPristine` 前创建，远端客户端接 `burntdirty` 后提前返回。级别 1 的 `farmplot` 工厂调用留在返回语句的注释中。[公共壳](../../../raw/current/scripts/prefabs/farmplot.lua#L274-L311) · [返回](../../../raw/current/scripts/prefabs/farmplot.lua#L375-L379)

简中名称按 `STRINGS.NAMES.SLOW_FARMPLOT` 和 `FAST_FARMPLOT`。检查语句另复用 `inspectable.nameoverride = "FARMPLOT"`。本版简中名称表未检到两个放置器的同名 `NAMES` 键。[基础农场](../../../raw/current/scripts/languages/chinese_s.po#L352430-L352432) · [改良农场](../../../raw/current/scripts/languages/chinese_s.po#L345400-L345402) · [检查接线](../../../raw/current/scripts/prefabs/farmplot.lua#L314-L316) · [组件字段说明](../../../raw/current/scripts/components/inspectable.lua#L1-L8)

## 实际入口

| 场景 | 生效条件与消费者 |
|---|---|
| 世界载入的名称迁移 | `PopulateWorld` 遍历 `savedata.ents`，把组键 `farmplot` 映射为 `slow_farmplot`，把 `farmplot2` 或 `farmplot3` 映射为 `fast_farmplot`。组内单条记录原有 `prefab` 优先，没有时才补映射后的组键。随后 `SpawnSaveRecord` 用记录的名称实例化；直接生成旧名不会经过该表。[名称表](../../../raw/current/scripts/gamelogic.lua#L348-L356) · [读档循环](../../../raw/current/scripts/gamelogic.lua#L613-L620) · [实例化](../../../raw/current/scripts/mainfunctions.lua#L464-L474) |
| 旧传送零件布局 | `TeleportatoPotatoLayout` 的静态表含三个小写 `farmplot` 对象。静态布局转换按对象类型执行 prefab 代理解析、归入布局对象表。对同版 Lua 定向查 `TeleportatoPotatoLayout` 和 `teleportato_potato_layout`，命中布局定义，默认生成选择条件仍待核。[布局表](../../../raw/current/scripts/map/layouts.lua#L689-L695) · [三处对象](../../../raw/current/scripts/map/static_layouts/teleportato_potato_layout.lua#L81-L100)、[末处对象](../../../raw/current/scripts/map/static_layouts/teleportato_potato_layout.lua#L268-L275) · [转换](../../../raw/current/scripts/map/static_layout.lua#L75-L82) |
| 猪村的 `Farmplot` 布局 | `PigVillage` 的摆放数据有首字母大写的 `Farmplot`，该布局从胡萝卜、花、草、浆果丛四种对象填植物阵列。[猪村消费者](../../../raw/current/scripts/map/rooms/forest/pigs.lua#L25-L37) · [布局替代表](../../../raw/current/scripts/map/layouts.lua#L136-L158) |
| 调试基地 | `KEY_F4` 调试回调拒绝远端客户端。在成功执行实体循环时，从列表生成两种本体各三座。[注册与端检查](../../../raw/current/scripts/debugkeys.lua#L525-L530) · [清单与实际生成](../../../raw/current/scripts/debugkeys.lua#L552-L581) |
| 放置预览 | `StartBuildPlacementMode` 按传入配方的 `recipe.placer` 生成预览并接上建造者与落点测试。原版两条 `DeconstructRecipe` 没有提供 `placer`，且 `GetValidRecipe` 排除拆解记录；注册预览器本身不会接通原版建造菜单。用 Lua 查两个放置器完整注册名，命中本文件的注册，未找到原版建造配方消费者。[预览消费](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1567) · [拆解记录](../../../raw/current/scripts/recipes.lua#L1715-L1718) · [配方读取](../../../raw/current/scripts/recipe.lua#L211-L216) · [拆解注册](../../../raw/current/scripts/recipe.lua#L239-L243) |

## 肥力与拆除

- 播种候选要求空地具 `fertile` 或 `fullfertile` 标签。主模拟 `PLANT` 先从道具栏拆出种子再交 `grower:PlantItem`，方法本身只检查种子的 `plantable` 组件，并先重置旧作物。直接调用 `PlantItem` 时自行把关空地和肥力。`RemoveCrop` 移除后若作物表已空，就恢复交互并从肥力扣 1 轮，最低减到 0；尚有其他株时直接返回。锤拆和结构烧毁用 `Reset` 直接清株，作祟有独立的扣轮次分支。空农场的施肥动作调用 `grower:Fertilize`，直接累加 `soil_cycles`，组件没有按 `max_cycles_left` 截断。农场按剩余比例 `<=0`、`<=0.33`、`<=0.66` 和其余切换 `empty`、`med2`、`med1` 和 `full`。[空地标签](../../../raw/current/scripts/components/grower.lua#L1-L14) · [候选](../../../raw/current/scripts/componentactions.lua#L1551-L1555) · [执行](../../../raw/current/scripts/actions.lua#L2633-L2649) · [种植与扣费](../../../raw/current/scripts/components/grower.lua#L110-L166) · [Reset 清株](../../../raw/current/scripts/components/grower.lua#L173-L201) · [作祟扣轮次](../../../raw/current/scripts/prefabs/farmplot.lua#L262-L272) · [施肥分派](../../../raw/current/scripts/actions.lua#L1813-L1823) · [增加轮次](../../../raw/current/scripts/components/grower.lua#L68-L84) · [动画](../../../raw/current/scripts/prefabs/farmplot.lua#L54-L62)
- 点燃中的农场也保存 `burnt=true`。读到该字段时直接执行 `burnable.onburnt`，与烧尽走同一结构回调。回调标记烧毁、发 `burntup` 以切换装饰、禁用小地图图标、将锤拆剩余工作量设为 1，并以 `Reset("fire")` 处理作物后移除 `grower`，末尾卸除 `burnable`。火灾清作物时，成熟且有产物的按产物 `cookable.product` 生成，缺熟制产物给灰烬；其余给烤种子。烧焦状态由本体保留，作物档案原由 `grower` 保存。[烧毁与存读档](../../../raw/current/scripts/prefabs/farmplot.lua#L224-L252) · [结构回调的安装](../../../raw/current/scripts/standardcomponents.lua#L190-L197) · [烧毁状态](../../../raw/current/scripts/standardcomponents.lua#L52-L70) · [卸组件](../../../raw/current/scripts/standardcomponents.lua#L97-L103)、[末尾](../../../raw/current/scripts/standardcomponents.lua#L124-L130) · [烧毁掉落](../../../raw/current/scripts/components/grower.lua#L173-L201) · [子株档案](../../../raw/current/scripts/components/grower.lua#L57-L65)
- 正常农场的锤拆工作量为 4。敲完时先扑灭仍在燃烧的本体，普通 `Reset()` 清作物，再掉落、放木质倒塌效果并移除。下表是原版返料数。两本体的 `lootdropper` 未设显式名单，默认开启配方掉落，从 `AllRecipes[inst.prefab]` 读材料，逐种乘 0.5 或烧焦时乘 0.25 并向上取整。烧焦锤拆还有 40% 概率额外掉 1 木炭。[锤拆接线](../../../raw/current/scripts/prefabs/farmplot.lua#L338-L344) · [敲完回调](../../../raw/current/scripts/prefabs/farmplot.lua#L38-L52) · [普通 Reset](../../../raw/current/scripts/components/grower.lua#L197-L201) · [缺省掉落](../../../raw/current/scripts/components/lootdropper.lua#L1-L19) · [取配方与木炭](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) · [取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) · [比例](../../../raw/current/scripts/tuning.lua#L153-L156)
- [[reference/prefabs/staffs#拆解链greenstaff|拆解魔杖]]的施法回调读取 `AllRecipes[target.prefab]`，再按目标耐久／`numtogive` 与材料规则计算。两个农场原厂没有参与耐久折算的组件，且拆解记录的 `numtogive` 默认为 1，所以各返材料表的全额。之后发 `ondeconstructstructure` 并直接移除目标，走的是法术回调。[法术安装](../../../raw/current/scripts/prefabs/staff_common.lua#L786-L794) · [材料计算](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L674) · [拆解末尾](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745) · [配方默认数量](../../../raw/current/scripts/recipe.lua#L133) · [农场主模拟构造](../../../raw/current/scripts/prefabs/farmplot.lua#L314-L348)

| 本体 | 拆解记录／魔杖返料 | 普通锤拆 | 烧焦锤拆（另单掷木炭） |
|---|---|---|---|
| 基础 | 草 8、粪肥 4、木头 4 | 草 4、粪肥 2、木头 2 | 草 2、粪肥 1、木头 1 |
| 改良 | 草 10、粪肥 6、石头 4 | 草 5、粪肥 3、石头 2 | 草 3、粪肥 2、石头 1 |

材料表见[原版拆解记录](../../../raw/current/scripts/recipes.lua#L1715-L1718)，锤拆数采用[逐种取整规则](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)。

## 关联机制导航

| 类型／对象 | 宿主接线与适用条件 | Wiki／源码入口 |
|---|---|---|
| 组件：`grower` | 主模拟设级别、种植点、时长倍率和肥力回调，播种时播放音效；保存肥力和子株，烧毁时卸除 | [[reference/components/grower#关键接口]] · [配置](../../../raw/current/scripts/prefabs/farmplot.lua#L327-L336) · [卸除](../../../raw/current/scripts/standardcomponents.lua#L100-L103) |
| 组件：`inspectable`、`savedrotation` | 检查状态顺序为烧毁、缺肥、种植中；挂 `savedrotation` | [[reference/components/inspectable]]、[[reference/components/savedrotation]] · [状态](../../../raw/current/scripts/prefabs/farmplot.lua#L255-L260) · [挂载](../../../raw/current/scripts/prefabs/farmplot.lua#L314-L316)、[旋转](../../../raw/current/scripts/prefabs/farmplot.lua#L338-L348) |
| 组件：`burnable`、`propagator` | 采用大型建筑燃烧与中型热传播；本体烧尽时走标准建筑回调 | [[reference/components/burnable]]、[[reference/components/propagator]] · [安装](../../../raw/current/scripts/prefabs/farmplot.lua#L318-L325) |
| 组件：`workable`、`lootdropper`、`hauntable` | 主模拟装锤拆及返料；作祟在 `grower` 存在且轮次为正、随机门限通过时减一轮、重画肥力 | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/hauntable]] · [挂载](../../../raw/current/scripts/prefabs/farmplot.lua#L338-L348) · [作祟](../../../raw/current/scripts/prefabs/farmplot.lua#L262-L272) |
| 组件：`placer` | 两个本地放置器通用；装饰由其后置回调挂入预览 | [[reference/components/placer#本地判断与执行分工]] · [工厂](../../../raw/current/scripts/prefabutil.lua#L31-L59) · [预览装饰接线](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L368) |
| 同步与关联 Prefab：普通、烧毁和预览装饰 | 本体非专服侧初建普通装饰，烧毁后由 `burntup`／`burntdirty` 切换；预览沿对应等级的 `placerdecor` 接线 | [[reference/prefabs/farm-decor#生成与切换]] · [切换](../../../raw/current/scripts/prefabs/farmplot.lua#L224-L233) · [初始化与同步](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L311) |
| 关联 Prefab：`plant_normal`、`collapse_small` | 子株由 `grower` 生成；倒塌效果由锤拆回调创建 | [[reference/prefabs/legacy-farm-plants#播种与保存]] · [种植](../../../raw/current/scripts/components/grower.lua#L124-L135) · [倒塌效果](../../../raw/current/scripts/prefabs/farmplot.lua#L48-L51) |
| 资源：`farmplot`、`farm2.png`、`farm3.png` | 地面动画、地图标识；建成事件按等级选两种建造音效 | [声明](../../../raw/current/scripts/prefabs/farmplot.lua#L4-L10) · [本体使用](../../../raw/current/scripts/prefabs/farmplot.lua#L284-L293) · [建成回调](../../../raw/current/scripts/prefabs/farmplot.lua#L235-L241)、[注册事件](../../../raw/current/scripts/prefabs/farmplot.lua#L321-L325) |

## 常见陷阱与限制

- 旧农场的肥力是轮次，基准成长时间由种子的 `plantable.growtime` 乘等级倍率。完整成长还要经过旧作物的温度、光照等门禁；需要现代农田格的养分时看[[reference/prefabs/nutrients-overlay|农田养分覆盖层]]及[[reference/components/farming-manager]]。[播种消费](../../../raw/current/scripts/components/grower.lua#L124-L135)
- 旧名转换的适用范围是世界实体分组载入。若存档记录已有显式旧名，该行保留显式值；若模组依赖放置器，则需要给实际建造配方指定该注册名。[载入补名](../../../raw/current/scripts/gamelogic.lua#L615-L620) · [预览消费者](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1567)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对四个注册、名称、存档分组补名、调试生成、两种不同布局数据、预览接线、肥力、烧毁存读档、锤拆和拆解魔杖的材料读取与计算。
- 待核验：`TeleportatoPotatoLayout` 默认选用条件，外部模组的布局与配方接线，以及使用拆解魔杖移除带作物本体后子株的运行结果。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
