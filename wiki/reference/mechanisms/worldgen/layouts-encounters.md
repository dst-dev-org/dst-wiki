---
title: 资源守卫、墓地与地表聚落
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按 Sandbox 背景筛选和任务入口追查守卫资源、开发者墓地、猪人聚落及未见选用的奇遇。
aliases: ["pigguard_berries","hound_rocks","lures_and_worms","Dev Graveyard","PigTown","InsaneWormhole","资源奇遇","pigguard_berries_easy","pigguard_grass","pigguard_grass_easy","leif_forest","grass_spots","eyebone_grave","PigGuardsEasy","PigGuardsB","MacTuskCity","MacTuskTown","MaxMermShrine","InsaneEyebone","InsaneFlint","InsaneEnclosedWormhole","insane_rabbit_king"]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layouts/pigguard_berries.lua
  - map/protected_resources.lua
  - map/static_layouts/pigguard_berries_easy.lua
  - map/static_layouts/pigguard_grass.lua
  - map/static_layouts/pigguard_grass_easy.lua
  - map/static_layouts/leif_forest.lua
  - map/static_layouts/hound_rocks.lua
  - map/static_layouts/lures_and_worms.lua
  - map/static_layouts/grass_spots.lua
  - map/pointsofinterest.lua
  - map/static_layouts/dev_graveyard.lua
  - map/traps.lua
  - map/static_layouts/eyebone_grave.lua
  - map/static_layouts/pigtown.lua
  - map/layouts.lua
  - map/static_layouts/pigguards_easy.lua
  - map/static_layouts/pigguards_b.lua
  - map/static_layouts/mactusk_city.lua
  - map/static_layouts/mactusk_village.lua
  - map/static_layouts/maxwell_merm_shrine.lua
  - map/static_layouts/insane_eyebone.lua
  - map/static_layouts/insane_flint.lua
  - map/static_layouts/insane_wormhole.lua
  - map/static_layouts/insanity_wormhole_1.lua
  - map/static_layouts/insane_rabbit_king.lua
  - worldgen_main.lua
  - map/rooms/forest/pigs.lua
  - map/static_layout.lua
  - prefabswaps.lua
  - map/level.lua
  - map/storygen.lua
  - map/object_layout.lua
  - map/tasksets/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/tasksets/caves.lua
  - map/tasks/caves.lua
  - scenarios/graveyard_ghosts.lua
  - scenarios/eyebone_ghost.lua
  - map/graphnode.lua
  - map/tasks/forest.lua
  - map/blockersets.lua
  - map/rooms/forest/blockers.lua
reliability: verified
validation: source-reviewed
status: active
---

# 资源守卫、墓地与地表聚落

## 快速判断

- **职责与适用**　资源守卫、地皮斑块与开发者墓地可由 `Sandbox` 分区抽取。猪人入口与聚落另走任务和房间。[抽取入口](../../../../raw/current/scripts/worldgen_main.lua#L348-L355) [猪人房间](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L5-L15)
- **优先使用**　判断资源布局能否分到任务，先排除已选任务中禁止关卡布景的项，再按地皮分区核对任务的 `room_bg`。[筛任务](../../../../raw/current/scripts/map/level.lua#L152-L159) 例如 `hound_rocks` 在 `DIRT` 分区，铺的是 `ROCKY`。[分区](../../../../raw/current/scripts/map/protected_resources.lua#L19-L20) [分区映射](../../../../raw/current/scripts/map/protected_resources.lua#L73-L78) [匹配](../../../../raw/current/scripts/worldgen_main.lua#L285-L297)
- **重要副作用**　资源布局能留下哪些植株还受预制物替换影响。`perma_grass` 经代理解析为 `grass`，两套浆果丛也不宜直接相加。[过滤](../../../../raw/current/scripts/map/static_layout.lua#L75-L80) [浆果](../../../../raw/current/scripts/prefabswaps.lua#L66-L78) [代理](../../../../raw/current/scripts/prefabswaps.lua#L91-L96)
- **修改边界**　以下均为 16 像素网格。仅墓地与眼骨墓两张文件显式绑定 `scenario`。编号及登记状态参照 [[reference/mechanisms/worldgen/layouts-starts#从网格到生成记录|网格与对象]] 和 [[reference/mechanisms/worldgen/layouts-starts#判读引用|检索边界]]。

## 关键流程

### 追查抽中的布局为什么没有出现

1. 选任务后，`AddSetPeices` 在 `traps`、`poi`、`protected` 各自未设 `never` 时分别尝试对应池一次，随后才分配布景。资源池同时导出按背景分组的 `Sandbox` 和按键查找的 `Layouts`。[顺序](../../../../raw/current/scripts/worldgen_main.lua#L402-L404) [选项](../../../../raw/current/scripts/worldgen_main.lua#L337-L355) [资源导出](../../../../raw/current/scripts/map/protected_resources.lua#L89-L98)
2. 首抽按分区键选取。若是 `Rare` 且随机数小于 0.98，或抽到空分区，就去掉该键再抽一次。重抽后若分区为空才放弃，否则直接在分区内取键，即使抽到 `Rare` 也不再做稀有判断。因此不能把 `Dev Graveyard` 的出现率写成 2%。[取键](../../../../raw/current/scripts/worldgen_main.lua#L263-L282)
3. 所有分区都先从已选任务中排除 `level_set_piece_blocker` 为真的任务。`Any` 和 `Rare` 接受剩余任务，其他分区还要求按任务 ID 查到的 `room_bg` 与分区键匹配。没有合适的任务时，`level.set_pieces` 可能已初始化，但不会写入本次抽中的布局项。进入分配后还要找到符合限制的节点和足够的放置空间。[筛任务](../../../../raw/current/scripts/map/level.lua#L152-L159) [写入](../../../../raw/current/scripts/worldgen_main.lua#L285-L315) [筛节点](../../../../raw/current/scripts/map/storygen.lua#L228-L260) [落位失败](../../../../raw/current/scripts/map/object_layout.lua#L481-L484)

### 资源守卫与地皮斑块

以下资源按 [分区映射](../../../../raw/current/scripts/map/protected_resources.lua#L69-L85) 关联任务，`grass_spots` 单独走 [兴趣点分区](../../../../raw/current/scripts/map/pointsofinterest.lua#L111-L119)。默认地表列表里 `Make a pick`、`Great Plains`、`Forest hunters`、`Badlands` 的背景依次为 `GRASS`、`SAVANNA`、`FOREST`、`DIRT`。洞穴的 `MudWorld` 提供 `MUD` 背景。[地表列表](../../../../raw/current/scripts/map/tasksets/forest.lua#L5-L15) [草地](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L8-L17) [草原](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L37-L46) [林地](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L93-L105) [荒地](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L125-L135) [洞穴列表](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L9) [泥地](../../../../raw/current/scripts/map/tasks/caves.lua#L97-L109)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [pigguard_berries](../../../../raw/current/scripts/map/static_layouts/pigguard_berries.lua#L5-L8) | 16×16 · [6](../../../../raw/current/scripts/map/static_layouts/pigguard_berries.lua#L37-L53) | [pigguard_berries](../../../../raw/current/scripts/map/protected_resources.lua#L14) | `GRASS`。8 处 `pigtorch`，另有 `berrybush` 与 `berrybush_juicy`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguard_berries.lua#L65-L153) [另见](../../../../raw/current/scripts/map/static_layouts/pigguard_berries.lua#L373) |
| [pigguard_berries_easy](../../../../raw/current/scripts/map/static_layouts/pigguard_berries_easy.lua#L5-L8) | 16×16 · [6](../../../../raw/current/scripts/map/static_layouts/pigguard_berries_easy.lua#L37-L53) | [pigguard_berries_easy](../../../../raw/current/scripts/map/protected_resources.lua#L15) | `GRASS`。1 处 `pigtorch`，另有两种浆果丛。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguard_berries_easy.lua#L65-L76) [另见](../../../../raw/current/scripts/map/static_layouts/pigguard_berries_easy.lua#L318) |
| [pigguard_grass](../../../../raw/current/scripts/map/static_layouts/pigguard_grass.lua#L5-L8) | 16×16 · [5](../../../../raw/current/scripts/map/static_layouts/pigguard_grass.lua#L37-L53) | [pigguard_grass](../../../../raw/current/scripts/map/protected_resources.lua#L32) | `SAVANNA`。`perma_grass` 配 8 处 `pigtorch`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguard_grass.lua#L65-L252) |
| [pigguard_grass_easy](../../../../raw/current/scripts/map/static_layouts/pigguard_grass_easy.lua#L5-L8) | 16×16 · [5](../../../../raw/current/scripts/map/static_layouts/pigguard_grass_easy.lua#L37-L53) | [pigguard_grass_easy](../../../../raw/current/scripts/map/protected_resources.lua#L33) | `SAVANNA`。`perma_grass` 配 4 处 `pigtorch`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguard_grass_easy.lua#L65-L175) |
| [leif_forest](../../../../raw/current/scripts/map/static_layouts/leif_forest.lua#L5-L8) | 32×32 · [7](../../../../raw/current/scripts/map/static_layouts/leif_forest.lua#L37-L69) | [leif_forest](../../../../raw/current/scripts/map/protected_resources.lua#L9) | `FOREST`。`evergreen` 与 `leif`，后者有 `data.hibernate`、`data.sleeping`。 [对象](../../../../raw/current/scripts/map/static_layouts/leif_forest.lua#L81) [另见](../../../../raw/current/scripts/map/static_layouts/leif_forest.lua#L532-L541) |
| [hound_rocks](../../../../raw/current/scripts/map/static_layouts/hound_rocks.lua#L5-L8) | 32×32 · [3](../../../../raw/current/scripts/map/static_layouts/hound_rocks.lua#L37-L69) | [hound_rocks](../../../../raw/current/scripts/map/protected_resources.lua#L20) | `DIRT`。`rock_flintless`、`rock1`、`rock2` 和 `houndmound`。采样编号 3 对应 `ROCKY`。[映射](../../../../raw/current/scripts/map/static_layout.lua#L31) [对象](../../../../raw/current/scripts/map/static_layouts/hound_rocks.lua#L81-L136) |
| [lures_and_worms](../../../../raw/current/scripts/map/static_layouts/lures_and_worms.lua#L5-L8) | 12×12 · [0](../../../../raw/current/scripts/map/static_layouts/lures_and_worms.lua#L37-L49) | [lures_and_worms](../../../../raw/current/scripts/map/protected_resources.lua#L52) | `MUD`。只有 `lures` 区域，函数合并 10 项 `wormlight_plant` 与 3 项 `worm_spawner`。[展开](../../../../raw/current/scripts/map/protected_resources.lua#L51-L55) [对象](../../../../raw/current/scripts/map/static_layouts/lures_and_worms.lua#L61) |
| [grass_spots](../../../../raw/current/scripts/map/static_layouts/grass_spots.lua#L5-L8) | 24×24 · [5、6](../../../../raw/current/scripts/map/static_layouts/grass_spots.lua#L37-L61) | [grass_spots](../../../../raw/current/scripts/map/pointsofinterest.lua#L26) | `GRASS`。`FG_OBJECTS` 为空，地皮取 5、6。不能用它增加可采集的 `grass`。 [对象](../../../../raw/current/scripts/map/static_layouts/grass_spots.lua#L65-L70) |

`_easy` 在这两个资源分区里是并列键，同一次抽取从选中分区取一个随机键。若对象数对不上，查 `PrefabSwaps` 标记停用项的过程；转换器先按原类型过滤，才解析代理。[并列登记](../../../../raw/current/scripts/map/protected_resources.lua#L13-L16) [草原](../../../../raw/current/scripts/map/protected_resources.lua#L31-L33) [选键](../../../../raw/current/scripts/worldgen_main.lua#L276-L280) [停用表](../../../../raw/current/scripts/prefabswaps.lua#L225-L236)

## 典型接入

### 区分墓地触发物和眼骨触发物

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [dev_graveyard](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L5-L8) | 32×32 · [0、7、10](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L37-L69) | [Dev Graveyard](../../../../raw/current/scripts/map/traps.lua#L5) | `traps` 池的 `Rare`。墓碑有 `data.setepitaph`，其中 Kevin 这块 `gravestone` 绑定 `graveyard_ghosts`。另有 `statuemaxwell`、`marblepillar`、`shovel` 等。 [对象](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L81-L89) [另见](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L185-L194) [后段](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L303-L325) [补充](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L424-L446) |
| [eyebone_grave](../../../../raw/current/scripts/map/static_layouts/eyebone_grave.lua#L5-L8) | 8×8 · [0](../../../../raw/current/scripts/map/static_layouts/eyebone_grave.lua#L37-L45) | 未见挂载 | `gravestone` 写墓志铭，`chester_eyebone` 绑定 `eyebone_ghost`。 [对象](../../../../raw/current/scripts/map/static_layouts/eyebone_grave.lua#L57-L78) |

开发者墓地通过 `Rare` 进入陷阱导出表。另一张图虽有可加载的脚本，仍需单独找到布局入口。验证时先看记录的宿主和顶层 `scenario` 字段，再检查对应的 `OnLoad`。[陷阱表](../../../../raw/current/scripts/map/traps.lua#L40-L48) [按键导出](../../../../raw/current/scripts/map/traps.lua#L51-L60) [墓地脚本](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L69-L70) [眼骨脚本](../../../../raw/current/scripts/scenarios/eyebone_ghost.lua#L48) [记录](../../../../raw/current/scripts/map/graphnode.lua#L218-L228)

### 从猪人任务追到聚落和入口

`PigTown` 房间请求一块同名布局，`PigCity` 则请求 `1 + math.random(2)` 块。`Land of Plenty` 同时使用这两种房间。`Pigs in the city` 请求一间 `PigCity`，`The Pigs are back in town` 请求一间 `PigTown`。[猪镇](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L5-L15) [城市](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L76-L85) [两类聚落](../../../../raw/current/scripts/map/tasks/forest.lua#L645-L651) [城市任务](../../../../raw/current/scripts/map/tasks/forest.lua#L199-L203) [猪镇任务](../../../../raw/current/scripts/map/tasks/forest.lua#L212-L216)

`Guarded Speak to the king` 通过 `all_pigs` 选择入口，其中 `PigGuardpostEasy` 和 `PigGuardpostB` 各用一张下表布局。前者在 `pigs_easy`，后者在 `pigs_hard`。这两个集合还会并入其他入口列表。若任务设置了 `entrance_room_chance`，随机数须小于该值才从列表抽取房间。[守卫任务](../../../../raw/current/scripts/map/tasks/forest.lua#L240-L245) [入口池](../../../../raw/current/scripts/map/blockersets.lua#L27-L29) [阻挡房](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L225-L227) [抽取顺序](../../../../raw/current/scripts/map/storygen.lua#L1238-L1246)

- `Guarded Walrus Desolate` 经 `rocky_hard` 可选 B 型。`Easy Blocked Dig that rock` 经 `all_easy` 可选 Easy 型，入口门槛为 0.5。[地形集合](../../../../raw/current/scripts/map/blockersets.lua#L49-L50) [难度集合](../../../../raw/current/scripts/map/blockersets.lua#L66-L71) [海象任务](../../../../raw/current/scripts/map/tasks/forest.lua#L77-L80) [采石任务](../../../../raw/current/scripts/map/tasks/forest.lua#L130-L134)
- `Guarded For a nice walk` 的入口列表含 `forest_easy` 和 `all_grass`，入口门槛为 0.3。`Guarded Forest hunters` 使用 `all_forest`。两个任务都能抽到 Easy 型或 B 型。[森林集合](../../../../raw/current/scripts/map/blockersets.lua#L45-L47) [草地集合](../../../../raw/current/scripts/map/blockersets.lua#L53-L55) [散步任务](../../../../raw/current/scripts/map/tasks/forest.lua#L515-L519) [狩猎任务](../../../../raw/current/scripts/map/tasks/forest.lua#L559-L562)

在原版 `map/tasksets` 和 `map/levels` 中未见按名选入上述三项聚落任务与五项守卫入口任务，不能把任务定义直接当作默认地图的保证。同类工厂见 [[reference/mechanisms/worldgen/layouts-chess#由房间请求装饰和阻挡|入口阻挡房]]。

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [pigtown](../../../../raw/current/scripts/map/static_layouts/pigtown.lua#L5-L8) | 36×36 · [0、2、3、6](../../../../raw/current/scripts/map/static_layouts/pigtown.lua#L37-L73) | [PigTown](../../../../raw/current/scripts/map/layouts.lua#L310) | 聚落房间。8 处 `pighouse`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigtown.lua#L85-L162) |
| [pigguards_easy](../../../../raw/current/scripts/map/static_layouts/pigguards_easy.lua#L5-L8) | 24×24 · [0、2、6](../../../../raw/current/scripts/map/static_layouts/pigguards_easy.lua#L37-L61) | [PigGuardsEasy](../../../../raw/current/scripts/map/layouts.lua#L533) | 入口房。4 处 `pigtorch` 与 `wall_wood`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguards_easy.lua#L73-L117) |
| [pigguards_b](../../../../raw/current/scripts/map/static_layouts/pigguards_b.lua#L5-L8) | 40×40 · [0、6](../../../../raw/current/scripts/map/static_layouts/pigguards_b.lua#L37-L77) | [PigGuardsB](../../../../raw/current/scripts/map/layouts.lua#L543) | 入口房。7 处 `pigtorch` 与 `wall_wood`。 [对象](../../../../raw/current/scripts/map/static_layouts/pigguards_b.lua#L89-L243) |

### 判断其他地表奇遇的可用范围

下列已登记的项来自普通布局表。按文件名、键及家族前缀回查未见这些键进入上述抽取池或找到其他原版选用处。不能据同类地貌、物件名或文件名推断实际选图。

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [mactusk_city](../../../../raw/current/scripts/map/static_layouts/mactusk_city.lua#L5-L8) | 64×64 · [0、2](../../../../raw/current/scripts/map/static_layouts/mactusk_city.lua#L37-L101) | [MacTuskCity](../../../../raw/current/scripts/map/layouts.lua#L289) | 仅登记。19 处 `walrus_camp`，配置居中。[配置](../../../../raw/current/scripts/map/layouts.lua#L289-L292) [对象](../../../../raw/current/scripts/map/static_layouts/mactusk_city.lua#L113-L311) |
| [mactusk_village](../../../../raw/current/scripts/map/static_layouts/mactusk_village.lua#L5-L8) | 32×32 · [0](../../../../raw/current/scripts/map/static_layouts/mactusk_village.lua#L37-L69) | [MacTuskTown](../../../../raw/current/scripts/map/layouts.lua#L288) | 仅登记。3 处 `walrus_camp` 和 `evergreen_tall`。 [对象](../../../../raw/current/scripts/map/static_layouts/mactusk_village.lua#L81-L499) |
| [maxwell_merm_shrine](../../../../raw/current/scripts/map/static_layouts/maxwell_merm_shrine.lua#L5-L8) | 32×32 · [0、2、3、8](../../../../raw/current/scripts/map/static_layouts/maxwell_merm_shrine.lua#L37-L69) | [MaxMermShrine](../../../../raw/current/scripts/map/layouts.lua#L298) | 仅登记。`tentacle`、`mermhouse`、`statuemaxwell` 与 `flower_evil`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_merm_shrine.lua#L81) [另见](../../../../raw/current/scripts/map/static_layouts/maxwell_merm_shrine.lua#L334-L411) |
| [insane_eyebone](../../../../raw/current/scripts/map/static_layouts/insane_eyebone.lua#L5-L8) | 16×16 · [8](../../../../raw/current/scripts/map/static_layouts/insane_eyebone.lua#L37-L53) | [InsaneEyebone](../../../../raw/current/scripts/map/layouts.lua#L662) | 仅登记。`chester_eyebone`、`sanityrock` 和 `basalt`，未绑定墓地表中的眼骨脚本。 [对象](../../../../raw/current/scripts/map/static_layouts/insane_eyebone.lua#L65-L109) |
| [insane_flint](../../../../raw/current/scripts/map/static_layouts/insane_flint.lua#L5-L8) | 16×16 · [8](../../../../raw/current/scripts/map/static_layouts/insane_flint.lua#L37-L53) | [InsaneFlint](../../../../raw/current/scripts/map/layouts.lua#L532) | 仅登记。`flint`、`sanityrock` 和 `basalt`。 [对象](../../../../raw/current/scripts/map/static_layouts/insane_flint.lua#L65-L109) |
| [insane_wormhole](../../../../raw/current/scripts/map/static_layouts/insane_wormhole.lua#L5-L8) | 16×16 · [8](../../../../raw/current/scripts/map/static_layouts/insane_wormhole.lua#L37-L53) | [InsaneEnclosedWormhole](../../../../raw/current/scripts/map/layouts.lua#L646) | 仅登记。`insanityrock`、`basalt` 和 `wormhole`。 [对象](../../../../raw/current/scripts/map/static_layouts/insane_wormhole.lua#L65-L98) [另见](../../../../raw/current/scripts/map/static_layouts/insane_wormhole.lua#L219) |
| [insanity_wormhole_1](../../../../raw/current/scripts/map/static_layouts/insanity_wormhole_1.lua#L5-L8) | 16×16 · [0、8](../../../../raw/current/scripts/map/static_layouts/insanity_wormhole_1.lua#L39-L55) | [InsaneWormhole](../../../../raw/current/scripts/map/layouts.lua#L647) | 仅登记。`insanityrock` 与 `wormhole`。[顶层属性](../../../../raw/current/scripts/map/static_layouts/insanity_wormhole_1.lua#L9-L10) 不在虫洞对象的 `properties` 内。 [对象](../../../../raw/current/scripts/map/static_layouts/insanity_wormhole_1.lua#L67) [另见](../../../../raw/current/scripts/map/static_layouts/insanity_wormhole_1.lua#L243-L250) |
| [insane_rabbit_king](../../../../raw/current/scripts/map/static_layouts/insane_rabbit_king.lua#L5-L8) | 32×32 · [9、16、24](../../../../raw/current/scripts/map/static_layouts/insane_rabbit_king.lua#L37-L69) | 未见挂载 | `sanityrock` 与 `monkeybarrel`。不要从文件名推断有兔王实体。 [对象](../../../../raw/current/scripts/map/static_layouts/insane_rabbit_king.lua#L81-L125) |

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对分区抽取、背景匹配、资源代理、对象属性、墓地脚本及聚落入口。
- 未覆盖　具体种子的落位、实际触发与战利品、模组新增的任务和布局引用。
- 游戏运行　未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
