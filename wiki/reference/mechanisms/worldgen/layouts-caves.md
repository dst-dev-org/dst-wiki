---
title: 洞穴聚落、天坑与遗迹布景
created: 2026-12-12
updated: 2026-12-12
type: mechanism
summary: 按洞穴任务、房间和标签定位兔人聚落、天坑、遗迹营房与蝙蝠洞，区分仅登记的补给基地。
aliases: ["RabbitTown","Mudlights","EvergreenSinkhole","Barracks2","bat_boss_cave2","洞穴布局","RabbitHermit","RabbitCity","GrassySinkhole","PondSinkhole","MushBase","SinkBase"]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:26797476"
sources:
  - map/static_layouts/rabbithermit.lua
  - map/layouts.lua
  - map/static_layouts/rabbittown.lua
  - map/static_layouts/rabbitcity.lua
  - map/static_layouts/evergreensinkhole.lua
  - map/static_layouts/grasssinkhole.lua
  - map/static_layouts/pondsinkhole.lua
  - map/static_layouts/mudlights.lua
  - map/static_layouts/barracks_two.lua
  - map/static_layouts/batbosscave2.lua
  - map/static_layouts/cave_base_2.lua
  - map/static_layouts/cave_base_3.lua
  - map/tasks/caves.lua
  - map/rooms/cave/rabbits.lua
  - map/maptags.lua
  - map/tasksets/caves.lua
  - map/rooms/cave/mud.lua
  - map/rooms/cave/greenmush.lua
  - map/rooms/cave/sinkhole.lua
  - map/rooms/cave/swamp.lua
  - map/rooms/cave/ruins.lua
  - map/tasks/ruins.lua
  - map/rooms/cave/bats.lua
  - map/storygen.lua
  - map/graphnode.lua
  - scenarios/chest_cavesupplies.lua
  - scenarios/chest_cavefood.lua
  - map/static_layout.lua
  - map/object_layout.lua
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴聚落、天坑与遗迹布景

## 快速判断

- **职责与适用**　洞穴布局有房间直接计数与标签追加两条路径。要找 `RabbitTown` 先分清任务、房间和布局三个同名键；找 `bat_boss_cave2` 则要查标签。[任务](../../../../raw/current/scripts/map/tasks/caves.lua#L472-L477) [房间](../../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L36-L41) [标签](../../../../raw/current/scripts/map/maptags.lua#L162-L172)
- **优先使用**　调聚落出现的位置查 `room_choices`，调每间的请求次数查 `countstaticlayouts`，调单块布景内的植被查 `areas`。[房间组合](../../../../raw/current/scripts/map/tasks/caves.lua#L487-L493) [天坑区域](../../../../raw/current/scripts/map/layouts.lua#L733-L749)
- **重要副作用**　洞口任务还会按序号带入不同的地表光照房间。只改可选兔人任务仍可能留下同款聚落。[洞口序列](../../../../raw/current/scripts/map/tasks/caves.lua#L544-L562)
- **修改边界**　以下是 16 像素网格，只有两张补给基地写入 `scenario`。地皮编号与对象属性见 [[reference/mechanisms/worldgen/layouts-starts#从网格到生成记录|从网格到生成记录]]，仅登记的范围见 [[reference/mechanisms/worldgen/layouts-starts#判读引用|判读引用]]。

## 关键流程

### 从洞穴任务找房间

`cave_default` 主列表含 `MudWorld`、`BigBatCave`、`GreenForest`、十个洞口任务和 `Sacred`。`RabbitTown`、`RabbitCity`、`SwampySinkhole`、`CaveSwamp`、`PleasantSinkhole`、`MuddySacred` 则处于可选池。[主列表](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L45) [可选池](../../../../raw/current/scripts/map/tasksets/caves.lua#L47-L68) [登记](../../../../raw/current/scripts/map/tasksets/caves.lua#L101)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [rabbithermit](../../../../raw/current/scripts/map/static_layouts/rabbithermit.lua#L5-L8) | 16×16 · [14、22](../../../../raw/current/scripts/map/static_layouts/rabbithermit.lua#L37-L53) | [RabbitHermit](../../../../raw/current/scripts/map/layouts.lua#L728) | `rabbithouse` 一处、`carrot_planted`、`pitchfork`、`cavelight_tiny`。`MudWorld` 选 `MudWithRabbit`，该房间请求一块。[任务](../../../../raw/current/scripts/map/tasks/caves.lua#L97-L105) [宿主](../../../../raw/current/scripts/map/rooms/cave/mud.lua#L124-L131) [对象](../../../../raw/current/scripts/map/static_layouts/rabbithermit.lua#L65-L109) [另见](../../../../raw/current/scripts/map/static_layouts/rabbithermit.lua#L175-L186) |
| [rabbittown](../../../../raw/current/scripts/map/static_layouts/rabbittown.lua#L5-L8) | 32×32 · [4、6、14](../../../../raw/current/scripts/map/static_layouts/rabbittown.lua#L37-L69) | [RabbitTown](../../../../raw/current/scripts/map/layouts.lua#L727) | `rabbithouse` 八处、`carrot_planted`、`cavelight` 与 `pitchfork`。同名房间和 `GreenMushRabbits` 各请求一块。[兔镇](../../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L36-L41) [绿蘑菇区](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L118-L124) [对象](../../../../raw/current/scripts/map/static_layouts/rabbittown.lua#L81) [另见](../../../../raw/current/scripts/map/static_layouts/rabbittown.lua#L169-L257) [后段](../../../../raw/current/scripts/map/static_layouts/rabbittown.lua#L268) |
| [rabbitcity](../../../../raw/current/scripts/map/static_layouts/rabbitcity.lua#L5-L8) | 32×32 · [2、4、6、14](../../../../raw/current/scripts/map/static_layouts/rabbitcity.lua#L37-L69) | [RabbitCity](../../../../raw/current/scripts/map/layouts.lua#L731) | `rabbithouse` 九处、`carrot_planted`、`cavelight` 与 `grass`。同名房间请求一块；同名任务还附两间 `RabbitTown`。[房间](../../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L59-L64) [任务](../../../../raw/current/scripts/map/tasks/caves.lua#L487-L493) [对象](../../../../raw/current/scripts/map/static_layouts/rabbitcity.lua#L81-L224) [另见](../../../../raw/current/scripts/map/static_layouts/rabbitcity.lua#L290) |
| [evergreensinkhole](../../../../raw/current/scripts/map/static_layouts/evergreensinkhole.lua#L5-L8) | 32×32 · [0、7](../../../../raw/current/scripts/map/static_layouts/evergreensinkhole.lua#L37-L69) | [EvergreenSinkhole](../../../../raw/current/scripts/map/layouts.lua#L733) | `outertrees`、`lights`、`innertrees`。`SinkholeCopses` 与 `TentaclesAndTrees` 各请求三块，`GreenMushSinkhole` 一块。[林地](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L30-L36) [沼泽](../../../../raw/current/scripts/map/rooms/cave/swamp.lua#L76-L83) [绿蘑菇区](../../../../raw/current/scripts/map/rooms/cave/greenmush.lua#L59-L65) [对象](../../../../raw/current/scripts/map/static_layouts/evergreensinkhole.lua#L81-L103) |
| [grasssinkhole](../../../../raw/current/scripts/map/static_layouts/grasssinkhole.lua#L5-L8) | 32×32 · [5、14](../../../../raw/current/scripts/map/static_layouts/grasssinkhole.lua#L37-L69) | [GrassySinkhole](../../../../raw/current/scripts/map/layouts.lua#L740) | `lights` 与 `grassarea`，`GrasslandSinkhole` 请求一块。[房间](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L112-L118) [对象](../../../../raw/current/scripts/map/static_layouts/grasssinkhole.lua#L81-L92) |
| [pondsinkhole](../../../../raw/current/scripts/map/static_layouts/pondsinkhole.lua#L5-L8) | 32×32 · [6、14](../../../../raw/current/scripts/map/static_layouts/pondsinkhole.lua#L37-L69) | [PondSinkhole](../../../../raw/current/scripts/map/layouts.lua#L746) | `lights` 与 `pondarea`，`SinkholeOasis` 请求一块。[房间](../../../../raw/current/scripts/map/rooms/cave/sinkhole.lua#L81-L87) [对象](../../../../raw/current/scripts/map/static_layouts/pondsinkhole.lua#L81-L92) |
| [mudlights](../../../../raw/current/scripts/map/static_layouts/mudlights.lua#L5-L8) | 16×16 · [0、22](../../../../raw/current/scripts/map/static_layouts/mudlights.lua#L37-L53) | [Mudlights](../../../../raw/current/scripts/map/layouts.lua#L730) | `flower_cave`，`TentacleMud` 请求六块。注意拼写 `Mudlights`，`MudLights` 是另一个任务名。[房间](../../../../raw/current/scripts/map/rooms/cave/swamp.lua#L51-L58) [任务对照](../../../../raw/current/scripts/map/tasks/caves.lua#L127-L136) [对象](../../../../raw/current/scripts/map/static_layouts/mudlights.lua#L65) |

`CaveExitTask2` 和 `CaveExitTask10` 分别通过 `startrooms` 取 `RabbitTown`、`GreenMushRabbits`；第 6 至 9 项还依次选 `SinkholeCopses`、`SinkholeOasis`、`GrasslandSinkhole`、`GreenMushSinkhole`。`GreenForest` 本身也列了后者和 `GreenMushRabbits`。`TentacleMud` 在两项沼泽任务里，天坑房间还可来自 `PleasantSinkhole`。[拼名与按序取房](../../../../raw/current/scripts/map/tasks/caves.lua#L544-L565) [绿蘑菇任务](../../../../raw/current/scripts/map/tasks/caves.lua#L287-L295) [沼泽](../../../../raw/current/scripts/map/tasks/caves.lua#L354-L374) [天坑](../../../../raw/current/scripts/map/tasks/caves.lua#L398-L404)

### 从特殊房间和标签找布景

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [barracks_two](../../../../raw/current/scripts/map/static_layouts/barracks_two.lua#L5-L8) | 40×40 · [27、29](../../../../raw/current/scripts/map/static_layouts/barracks_two.lua#L37-L77) | [Barracks2](../../../../raw/current/scripts/map/layouts.lua#L823) | `wall_ruins` 带 `data.health.percent`，另有 `brokenwall_ruins`、`chessjunk_spawner`、`bishop_nightmare_spawner` 与两类雕像生成器。`Bishops` 请求一块。[房间](../../../../raw/current/scripts/map/rooms/cave/ruins.lua#L330-L338) [对象](../../../../raw/current/scripts/map/static_layouts/barracks_two.lua#L89-L128) [另见](../../../../raw/current/scripts/map/static_layouts/barracks_two.lua#L200-L224) [后段](../../../../raw/current/scripts/map/static_layouts/barracks_two.lua#L471-L493) |
| [batbosscave2](../../../../raw/current/scripts/map/static_layouts/batbosscave2.lua#L5-L8) | 20×20 · [12](../../../../raw/current/scripts/map/static_layouts/batbosscave2.lua#L37-L57) | [bat_boss_cave2](../../../../raw/current/scripts/map/layouts.lua#L1388) | `houndbone`、`batcave` 与 `batbosscave`。标签从三张中选取的候选之一。[列表](../../../../raw/current/scripts/map/maptags.lua#L23-L27) [对象](../../../../raw/current/scripts/map/static_layouts/batbosscave2.lua#L69) [另见](../../../../raw/current/scripts/map/static_layouts/batbosscave2.lua#L124-L157) |
| [cave_base_2](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L5-L8) | 24×24 · [0、13](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L37-L61) | [MushBase](../../../../raw/current/scripts/map/layouts.lua#L725) | 仅登记。`treasurechest` 绑定 `chest_cavesupplies`，`icebox` 绑定 `chest_cavefood`，另有 `flower_cave`、`researchlab` 与 `lantern`。 [对象](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L73-L81) [另见](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L97-L171) [后段](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L176-L198) |
| [cave_base_3](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L5-L8) | 24×24 · [0、6、7、14](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L37-L61) | [SinkBase](../../../../raw/current/scripts/map/layouts.lua#L726) | 仅登记。宝箱和冰箱的脚本同上，另有 `cavelight`、`meatrack`、`tent` 与 `pond`。 [对象](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L73-L81) [另见](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L97-L105) [后段](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L110-L165) |

- `Sacred` 请求 1–2 间 `Bishops`，`MuddySacred` 请求 0–1 间。`Barracks2` 的起始与填充掩码均为 `IGNORE_IMPASSABLE_BARREN_RESERVED`，指定居中。要调整这张布景，按房间实际键查，避免误改名为 `Barracks` 的房间。[主任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L90-L98) [可选任务](../../../../raw/current/scripts/map/tasks/ruins.lua#L170-L177) [配置](../../../../raw/current/scripts/map/layouts.lua#L823-L826)
- `BigBatCave` 请求两间 `FernyBatCave`。`BatBossCave_Spawner` 在同一份 `tagdata` 中已为 `false` 就返回；否则先置 `false`，再检查 `batbosscave == "never"`，允许时才随机返回 `STATIC` 布局键。`Story` 将其写入额外布局，节点逐项转换。两间房不会按该标签各抽一次。[任务](../../../../raw/current/scripts/map/tasks/caves.lua#L238-L244) [挂标](../../../../raw/current/scripts/map/rooms/cave/bats.lua#L53-L57) [判断顺序](../../../../raw/current/scripts/map/maptags.lua#L162-L172) [共享标签表](../../../../raw/current/scripts/map/storygen.lua#L83) [接收](../../../../raw/current/scripts/map/storygen.lua#L1175-L1185) [执行](../../../../raw/current/scripts/map/graphnode.lua#L273-L275)
- 补给基地中的两个脚本都有 `OnCreate` 导出。只更改其内容不会选入 `MushBase` 或 `SinkBase`。[宝箱](../../../../raw/current/scripts/scenarios/chest_cavesupplies.lua#L86) [冰箱](../../../../raw/current/scripts/scenarios/chest_cavefood.lua#L56)

## 典型接入

### 改变天坑内的植被密度

三种天坑的 `lights` 都展开为两项 `cavelight`。树林内外区分别以面积乘 0.5、0.2 传给 `PickSomeWithDups`，外区可选 `sapling`。草区系数为 0.4，池塘区使用固定列表。面积是标记宽高各除 64 后的乘积。先看矩形尺寸，再看区域回调，最后看房间请求次数；不要用整张网格面积估算植物数。[区域定义](../../../../raw/current/scripts/map/layouts.lua#L733-L749) [尺寸](../../../../raw/current/scripts/map/static_layout.lua#L85-L91) [传参](../../../../raw/current/scripts/map/object_layout.lua#L189-L198)

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对洞穴网格、对象属性、任务与标签引用、区域回调及补给脚本导出。
- 未覆盖　引擎落位、生成器后续实体、墙体状态恢复及补给实际内容。
- 游戏运行　未运行。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
