---
title: 骷髅奇遇、补给点与静态布局解析
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 从 poi 与 boons 的抽取追到任务筛选、地皮采样和区域展开，排查冬季骷髅缺席、同名覆盖及物品损耗。
aliases: [骷髅奇遇, 骨架奇遇, 静态布局地皮, skeleton_mushjack, small_boon, pointsofinterest, AddSingleSetPeice]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - worldgen_main.lua
  - map/pointsofinterest.lua
  - map/object_layout.lua
  - map/boons.lua
  - map/level.lua
  - map/tasks.lua
  - map/storygen.lua
  - map/static_layout.lua
  - map/graphnode.lua
  - mainfunctions.lua
  - components/scenariorunner.lua
  - gamelogic.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/tasks/caves.lua
  - map/static_layouts/skeleton_lumberjack.lua
  - map/static_layouts/skeleton_farmer.lua
  - map/static_layouts/skeleton_miner.lua
  - map/static_layouts/skeleton_miner_dirt.lua
  - map/static_layouts/skeleton_camper.lua
  - map/static_layouts/skeleton_lightfarmer.lua
  - map/static_layouts/skeleton_mushjack.lua
  - map/static_layouts/skeleton_dapper.lua
  - map/static_layouts/skeleton_researchlab1.lua
  - map/static_layouts/skeleton_researchlab2.lua
  - map/static_layouts/skeleton_researchlab3.lua
  - map/static_layouts/skeleton_construction.lua
  - map/static_layouts/skeleton_fisher.lua
  - map/static_layouts/skeleton_graverobber.lua
  - map/static_layouts/skeleton_night_hunter.lua
  - map/static_layouts/skeleton_rain_coat.lua
  - map/static_layouts/skeleton_summer.lua
  - map/static_layouts/skeleton_wizard_fire.lua
  - map/static_layouts/skeleton_wizard_ice.lua
  - map/static_layouts/skeleton_winter_easy.lua
  - map/static_layouts/skeleton_winter_medium.lua
  - map/static_layouts/skeleton_winter_hard.lua
  - map/static_layouts/small_boon.lua
  - scenarios/random_damage.lua
reliability: verified
validation: source-reviewed
status: active
---

# 骷髅奇遇、补给点与静态布局解析

## 快速判断

- **优先使用**　带职业道具或预建基地的骷髅查 `map/pointsofinterest`，共用小块地、按区域填补给的查 `map/boons`。新世界生成先选任务，再抽奇遇，最后分给任务。[顺序](../../../../raw/current/scripts/worldgen_main.lua#L402-L406) [独立抽取](../../../../raw/current/scripts/worldgen_main.lua#L348-L355) [补给循环](../../../../raw/current/scripts/worldgen_main.lua#L368-L372)
- **重要副作用**　候选用地形分表，落地时只用名称查副本。三种蘑菇林共享 `skeleton_mushjack` 键，不能按林色推断最终树桩。[三份定义](../../../../raw/current/scripts/map/pointsofinterest.lua#L46-L65) [按名汇总](../../../../raw/current/scripts/map/pointsofinterest.lua#L131-L140) [按名取用](../../../../raw/current/scripts/map/object_layout.lua#L154-L178)
- **修改边界**　`skeleton_winter_*` 有局部表，未入导出的候选和查找表。调高 `boons` 也不会开启这三项。区分[[reference/mechanisms/worldgen/setpieces-starts|冬季起点]]和[[reference/prefabs/world-skeletons|实体自身行为]]。[Winter 与出口](../../../../raw/current/scripts/map/pointsofinterest.lua#L105-L115) [补给出口](../../../../raw/current/scripts/map/boons.lua#L171-L185)

## 关键流程

### 从候选到节点

1. `GenerateNew` 中 `poi`、`traps`、`protected` 各在值不为 `never` 时尝试一次。`boons` 单独服从 `never`，开放时以 `MULTIPLY[boons_override]` 为 m，调用次数在 ⌊3m⌋ 至 ⌈8m⌉ 间随机。`forest_map.Generate` 返回空时的重试循环至多执行五次，抽候选与分任务都在循环之前。[开关](../../../../raw/current/scripts/worldgen_main.lua#L320-L355) [次数](../../../../raw/current/scripts/worldgen_main.lua#L368-L372) [重试位置](../../../../raw/current/scripts/worldgen_main.lua#L402-L435)
2. `GetRandomFromLayouts` 先随机选 `Sandbox` 的组键。首抽为空组或首抽 `Rare` 且随机数小于 0.98，就移除首选键再抽一次；次选为空则放弃，次选为 `Rare` 不重做稀有判定。随后在组内取键，不能将 2% 当成某个布局的出现率。[抽组与取键](../../../../raw/current/scripts/worldgen_main.lua#L263-L282)
3. `level_set_piece_blocker` 先排除任务。`Any`、`Rare` 接受余下任务，地皮组则用任务 ID 回查注册定义的 `room_bg`，不逐格找同类地皮。没有匹配时不加项。同名再次命中时增加 `count` 并重新写入任务列表。[可用任务](../../../../raw/current/scripts/map/level.lua#L152-L159) [按名回查](../../../../raw/current/scripts/map/tasks.lua#L28-L42) [匹配与写入](../../../../raw/current/scripts/worldgen_main.lua#L285-L315)
4. `ChooseSetPieces` 对每个名称从指定与已选任务的交集逐个抽取并移除，交集起初为空会断言，抽完也可能没用完次数。`Story:InsertAdditionalSetPieces` 从打乱的节点中排除入口、类型为 `"blank"` 或地皮不可通行者，并检查背景限制。找不到就中止该任务这段循环，找到则写 `countstaticlayouts[name] = 1`。关卡的 `random_set_pieces` 走另一分支，见[[reference/mechanisms/worldgen/setpieces-landmarks|地标与海域]]。[分任务](../../../../raw/current/scripts/map/level.lua#L187-L214) [分节点](../../../../raw/current/scripts/map/storygen.lua#L222-L260)

### 从布局到实体记录

- `StaticLayout.Get` 加载 Tiled 表。以一为起点，`BG_TILES` 每隔 `ceil(64/tilewidth)` 格采样，首行是步长对应行，首列是第 1 列。16 像素网格取第 4、8…行和第 1、5…列，64 像素网格逐格取。非零索引查 `GROUND_TYPES`，零在定点放置时跳过写地皮，在预留路径保留为零。下表及关联布局表用“原网格边长 → 采样后边长”表示正方形，地皮只列采样所见。[索引表](../../../../raw/current/scripts/map/static_layout.lua#L27-L37) [采样](../../../../raw/current/scripts/map/static_layout.lua#L40-L75) [零值与写入](../../../../raw/current/scripts/map/object_layout.lua#L371-L400)
- 名称含 `FG_OBJECTS` 的对象层按 `type` 检查停用与代理替换。坐标取对象中心除以 64，再减去对应轴的布局网格边长除以步长后的一半；宽高除以 64。属性按点拆成嵌套表，字符串布尔值、可转数字的值会转换。表中对象数量都按源数据计。[对象与属性](../../../../raw/current/scripts/map/static_layout.lua#L75-L115)
- `LayoutForDefinition` 依次优先检查普通布局、陷阱、保护资源、补给、迷宫，最后取 POI。`areas` 遇到同名对象就展开，函数收到面积与该对象数据。返回字符串数组时每项取区域内随机位置并继承属性，返回空值则不补对象。最后删除区域占位键。[查找](../../../../raw/current/scripts/map/object_layout.lua#L142-L178) [区域求值](../../../../raw/current/scripts/map/object_layout.lua#L184-L223) [写入与清除](../../../../raw/current/scripts/map/object_layout.lua#L230-L241)
- 普通陆地节点由 `Node:ConvertGround` 遍历次数，函数型次数先求值。`Convert` 查名、展开并尝试预留，预留失败只在该处报找不到位置。成功后逐个回调，`Node:AddEntity` 仍会跳过非陆地点。[陆地与计数](../../../../raw/current/scripts/map/graphnode.lua#L238-L268) [转换](../../../../raw/current/scripts/map/object_layout.lua#L509-L513) [预留](../../../../raw/current/scripts/map/object_layout.lua#L408-L416) [回调与失败](../../../../raw/current/scripts/map/object_layout.lua#L445-L484)
- `scenario` 随属性写入实体存档，实体载入后由 `SetScript` 加载对应模块，世界载入再调用 `Run`。故有场景字段也要先确认布局被选中且宿主实际写出。[写记录](../../../../raw/current/scripts/map/graphnode.lua#L208-L228) [挂载](../../../../raw/current/scripts/mainfunctions.lua#L495-L500) [脚本入口](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L44) [执行](../../../../raw/current/scripts/gamelogic.lua#L632-L634)

## 关键接口

### 按任务背景筛选的骷髅

以下每个 `skeleton_*` 文件含一具 `skeleton`。背景组是抽取条件，地皮列才是布局带入的数据。地表可对照 `Dig that rock`、`Badlands`，洞穴可对照 `RedForest`、`CaveExitTask` 系列。[分组](../../../../raw/current/scripts/map/pointsofinterest.lua#L111-L127) [岩地](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L22-L32) [泥地](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L125-L135) [红蘑菇林](../../../../raw/current/scripts/map/tasks/caves.lua#L270-L282) [洞口](../../../../raw/current/scripts/map/tasks/caves.lua#L556-L565)

| 布局文件与同名键 | 组 | 边长与地皮 | 识别对象 |
|---|---|---|---|
| [skeleton_lumberjack](../../../../raw/current/scripts/map/static_layouts/skeleton_lumberjack.lua#L5-L160) | FOREST、SINKHOLE | 12→3，0 | 草帽、斧头、原木、草与树枝 |
| [skeleton_farmer](../../../../raw/current/scripts/map/static_layouts/skeleton_farmer.lua#L5-L171) | GRASS、SINKHOLE | 12→3，0 | 草帽、草叉、种子和粪肥 |
| [skeleton_miner](../../../../raw/current/scripts/map/static_layouts/skeleton_miner.lua#L5-L171) | ROCKY、UNDERROCK、CAVE | 12→3，0 | 矿帽、镐、石头和金块 |
| [skeleton_miner_dirt](../../../../raw/current/scripts/map/static_layouts/skeleton_miner_dirt.lua#L5-L219) | DIRT | 16→4，DIRT | 另有 4 个 `leif` |
| [skeleton_camper](../../../../raw/current/scripts/map/static_layouts/skeleton_camper.lua#L5-L138) | SAVANNA | 12→3，0 | 草帽、背包、草席卷、绳和腐烂食物 |
| [skeleton_lightfarmer](../../../../raw/current/scripts/map/static_layouts/skeleton_lightfarmer.lua#L5-L149) | MUD | 12→3，0 | 提灯、草叉和三种 `flower_cave` 系对象 |
| [skeleton_mushjack](../../../../raw/current/scripts/map/static_layouts/skeleton_mushjack.lua#L5-L171) | FUNGUS、FUNGUSRED、FUNGUSGREEN | 12→3，0 | 斧头、原木和 `stumps` 区域 |

注册依据为[地表组](../../../../raw/current/scripts/map/pointsofinterest.lua#L16-L43)和[洞穴组](../../../../raw/current/scripts/map/pointsofinterest.lua#L46-L86)。`stumps` 在蓝、红、绿三份定义中分别返回三个 `mushtree_tall_stump`、三个 `mushtree_medium_stump`、三个 `mushtree_small_stump`。`pairs` 遍历中后写覆盖先写，若要保证对应关系，应给三份布局分配不同查找键。

### 不限定背景的骷髅与未导出项

| 布局文件 | 组 | 边长与地皮 | 识别对象或属性 |
|---|---|---|---|
| [skeleton_dapper](../../../../raw/current/scripts/map/static_layouts/skeleton_dapper.lua#L5-L149) | Rare | 12→3，0 | 高礼帽、背心、红蓝宝石和护符 |
| [skeleton_researchlab1](../../../../raw/current/scripts/map/static_layouts/skeleton_researchlab1.lua#L5-L202) | Rare | 32→8，0 | `researchlab`、箱子与两架 `meatrack` |
| [skeleton_researchlab2](../../../../raw/current/scripts/map/static_layouts/skeleton_researchlab2.lua#L5-L488) | Rare | 32→8，0 | `researchlab2`、帐篷、温度计、25 段木墙 |
| [skeleton_researchlab3](../../../../raw/current/scripts/map/static_layouts/skeleton_researchlab3.lua#L5-L873) | Rare | 32→8，0、WOODFLOOR | `researchlab3`、锅、蜂箱、40 段石墙和多种植物候选 |
| [skeleton_construction](../../../../raw/current/scripts/map/static_layouts/skeleton_construction.lua#L5-L179) | Any | 12→3，0 | 锤、木板、石砖和指定 `birdcage` 的蓝图 |
| [skeleton_fisher](../../../../raw/current/scripts/map/static_layouts/skeleton_fisher.lua#L5-L138) | Any | 12→3，0 | 鱼竿、羽毛帽、绳和腐烂食物 |
| [skeleton_graverobber](../../../../raw/current/scripts/map/static_layouts/skeleton_graverobber.lua#L5-L123) | Any | 8→2，0 | 背包、铲、护符、墓碑与玩具 |
| [skeleton_night_hunter](../../../../raw/current/scripts/map/static_layouts/skeleton_night_hunter.lua#L5-L94) | Any | 12→3，0 | `nightstick`、`molehat`、`armorwood` |
| [skeleton_rain_coat](../../../../raw/current/scripts/map/static_layouts/skeleton_rain_coat.lua#L5-L105) | Any | 12→3，0 | 雨衣、雨帽、猪皮 |
| [skeleton_summer](../../../../raw/current/scripts/map/static_layouts/skeleton_summer.lua#L5-L94) | Any | 12→3，0 | `reflectivevest`、`molehat`、镐 |
| [skeleton_wizard_fire](../../../../raw/current/scripts/map/static_layouts/skeleton_wizard_fire.lua#L5-L353) | Any | 32→8，0 | 火杖、灰烬和带 `data.burnt` 的树 |
| [skeleton_wizard_ice](../../../../raw/current/scripts/map/static_layouts/skeleton_wizard_ice.lua#L5-L230) | Any | 16→4，0 | 冰杖、犬骨、胡须和冬季背心 |
| [skeleton_winter_easy](../../../../raw/current/scripts/map/static_layouts/skeleton_winter_easy.lua#L5-L107) | Winter，未导出 | 12→3，0 | 背包带 `container_giveloot`，另有冬帽、冬季背心和斧 |
| [skeleton_winter_medium](../../../../raw/current/scripts/map/static_layouts/skeleton_winter_medium.lua#L5-L94) | Winter，未导出 | 12→3，0 | 冬帽、`trunkvest_summer` 和斧 |
| [skeleton_winter_hard](../../../../raw/current/scripts/map/static_layouts/skeleton_winter_hard.lua#L5-L87) | Winter，未导出 | 8→2，0 | 冬季背心和指定 `earmuffshat` 的蓝图 |

[Rare](../../../../raw/current/scripts/map/pointsofinterest.lua#L5-L13) [Any 与 Winter](../../../../raw/current/scripts/map/pointsofinterest.lua#L89-L108)。本页骷髅布局只有 `skeleton_winter_easy` 的背包显式绑定场景。`skeleton_summer` 在 `Any` 组，抽取不要求夏季。盗墓者路径写成 `map.static_layouts/skeleton_graverobber`，生成器加载器会将点号转为斜线。[路径规范化](../../../../raw/current/scripts/worldgen_main.lua#L29-L43)

## 典型接入

### 追查补给点上哪些物品会损耗

[small_boon](../../../../raw/current/scripts/map/static_layouts/small_boon.lua#L5-L81) 是 8→2、全零地皮的布局，固定一具骷髅，`item_area` 绑 `random_damage`，`resource_area` 无此属性。查补给名称下的两个回调，就能区分道具来源。

- `WoodBoon` 常态下在道具区从铲与斧中挑一件，资源区取 3–5 根原木；万圣夜分支两区都会换表。`TwigsBoon` 常态道具区直接返回空值。[木材](../../../../raw/current/scripts/map/boons.lua#L8-L21) [树枝](../../../../raw/current/scripts/map/boons.lua#L62-L75)
- `CookingBoon` 把锅放在资源区，`FishingBoon` 和 `FarmingBoon` 可只填道具区。`Level2WoodBoon` 等仍属 `Any`，`Level4Boon` 属 `Rare`。[生产补给](../../../../raw/current/scripts/map/boons.lua#L80-L112) [高阶补给](../../../../raw/current/scripts/map/boons.lua#L120-L166)
- 继承场景的对象仍需匹配组件。`OnCreate` 按 `health`、`finiteuses`、`condition`、`armor`、`fueled` 顺序择一处理，没有匹配就不会在这里扣减。[损耗条件](../../../../raw/current/scripts/scenarios/random_damage.lua#L2-L13)

## 常见陷阱与限制

- 骷髅旁的冰杖、火杖没有直接标注猎犬场景。要找拾取触发点，查[[reference/mechanisms/worldgen/setpieces-blockers|法杖陷阱与守卫布局]]。地图中的预留失败、非陆地过滤与脚本没有匹配组件要分别检查。
- 为 `countstaticlayouts` 提供自定义宿主时，先确认[[reference/api/worldgen/add-room|房间及任务引用]]。只添加数据文件不会让 `LayoutForDefinition` 自动按文件名搜索。

## 验证记录

- 源码审阅覆盖 2026-12-12 的 Steam buildid 26797476，逐表核对网格、对象、场景属性、抽取与普通陆地节点消费。
- 未覆盖每个种子的落点、代理替换后的数量及模组追加的候选。冬季骷髅只核到本版 Lua 定义和导出边界。
- 未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 mainfunctions.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 1 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
