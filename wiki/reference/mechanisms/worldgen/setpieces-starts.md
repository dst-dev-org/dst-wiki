---
title: 全黑开局、冬季起点与遗留测试布局
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 追踪 LIGHTS_OUT 的起点和箱子，区分冬季、冒险与测试布局的登记、房间引用和实际选用条件。
aliases: [全黑开局布局, DarknessStart, 冬季起点, WinterStartMedium, ThisMeansWarStart, TeleportatoCrankLayout, SaneWormhole, SymmetryTest, TEST_ROOM]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/levels/forest.lua
  - map/startlocations.lua
  - map/storygen.lua
  - map/locations.lua
  - map/layouts.lua
  - map/forest_map.lua
  - map/static_layouts/total_darkness_start.lua
  - scenarios/chest_totaldarkness_start.lua
  - map/static_layout.lua
  - map/static_layouts/thismeanswar_start.lua
  - map/static_layouts/winter_start_easy.lua
  - map/static_layouts/winter_start_medium.lua
  - map/static_layouts/winter_start_hard.lua
  - map/static_layouts/winter_start_vhard.lua
  - scenarios/packloot_winter_start_medium.lua
  - map/static_layouts/teleportato_crank_layout.lua
  - map/static_layouts/sanity_wormhole_1.lua
  - map/static_layouts/test.lua
  - map/static_layouts/symmetry_test.lua
  - map/static_layouts/symmetry_test2.lua
  - map/rooms.lua
  - map/rooms/test.lua
  - map/tasks.lua
  - map/object_layout.lua
  - map/rooms/forest/blockers.lua
  - map/network.lua
  - map/maze_layouts.lua
reliability: verified
validation: source-reviewed
status: active
---

# 全黑开局、冬季起点与遗留测试布局

## 快速判断

- **优先使用**　排查全黑开局的道具来源，沿 `LIGHTS_OUT` → `darkness` → `DarknessStart` → 箱子查找。`day = "onlynight"` 由设置预设给出，起点选项与昼夜选项分开。[生成与设置](../../../../raw/current/scripts/map/levels/forest.lua#L451-L470) [起点](../../../../raw/current/scripts/map/startlocations.lua#L108-L112)
- **重要副作用**　起点布局生效时 `AddStartingSetPiece` 重建静态布局计数表，指定布局计一次，若有普通对象计数表还清除其中的 `spawnpoint`。[覆盖行为](../../../../raw/current/scripts/map/storygen.lua#L653-L659)
- **修改边界**　`season_start` 与 `start_location` 是不同配置。`WinterStartEasy`、`WinterStartMedium`、`WinterStartHard` 已登记，但本版起点表未指定它们。选冬季不能据此推断有冬季背包。[地表默认值](../../../../raw/current/scripts/map/locations.lua#L2-L11) [布局登记](../../../../raw/current/scripts/map/layouts.lua#L402-L407) [原版起点](../../../../raw/current/scripts/map/startlocations.lua#L94-L144)

## 关键流程

1. `GetStartLocation` 按起点 ID 返回副本。生成器未指定起点时回退到 `default`，表型 `start_setpeice` 和 `start_node` 分别随机取一项。`darkness` 的布局固定，节点从 `DeepForest`、`Forest` 中取。[查起点](../../../../raw/current/scripts/map/startlocations.lua#L33-L39) [读取参数](../../../../raw/current/scripts/map/forest_map.lua#L412-L421)
2. `START` 节点使用该布局。`DarknessStart` 的 `treasurechest` 带 `chest_totaldarkness_start`，实体成功写出并加载后，场景的 `OnCreate` 把包含草、燧石、树枝、原木、金块和斧头的表交给 `AddChestItems`。[起点节点](../../../../raw/current/scripts/map/storygen.lua#L967-L973) [箱子属性](../../../../raw/current/scripts/map/static_layouts/total_darkness_start.lua#L76-L84) [发放请求](../../../../raw/current/scripts/scenarios/chest_totaldarkness_start.lua#L4-L33)
3. 查旧存档预设时，`COMPLETE_DARKNESS` 的世界生成和设置各复制对应 `LIGHTS_OUT` 数据，且各自隐藏前端入口。新建起点的公开接口见 [[reference/api/worldgen/add-start-location|AddStartLocation]]。[旧 ID](../../../../raw/current/scripts/map/levels/forest.lua#L473-L481)

## 关键接口

表中 16 像素正方形布局按原边长 → 采样后边长表示。地皮取 `BG_TILES` 采样值，0 表示未指定，数量是源文件对象数。只有列出脚本的对象显式挂了 `scenario`。见[[reference/mechanisms/worldgen/setpieces-skeletons#从布局到实体记录|采样、区域和脚本传递]]。[地皮索引](../../../../raw/current/scripts/map/static_layout.lua#L31-L32) [采样](../../../../raw/current/scripts/map/static_layout.lua#L55-L75)

### 开局布局

| 文件 | 登记与使用状态 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [total_darkness_start](../../../../raw/current/scripts/map/static_layouts/total_darkness_start.lua#L5-L111) | `DarknessStart`，全黑起点 | 16→4，GRASS、FOREST | `multiplayer_portal`、`spawnpoint_master`、营火、骷髅和带 `chest_totaldarkness_start` 的箱子 |
| [thismeanswar_start](../../../../raw/current/scripts/map/static_layouts/thismeanswar_start.lua#L5-L156) | `ThisMeansWarStart`，仅查到登记 | 24→6，0、IMPASSABLE、FOREST | `spawnpoint`、带烧焦属性的沼泽树、恶魔之花与 `diviningrodstart` |
| [winter_start_easy](../../../../raw/current/scripts/map/static_layouts/winter_start_easy.lua#L5-L268) | `WinterStartEasy`，仅查到登记 | 32→8，0、GRASS、FOREST | `spawnpoint`、营火、斧、常青树、`perma_grass` 和 `diviningrodstart` |
| [winter_start_medium](../../../../raw/current/scripts/map/static_layouts/winter_start_medium.lua#L5-L459) | `WinterStartMedium`，仅查到登记 | 32→8，0、GRASS、FOREST | `spawnpoint`、`houndfire`、骷髅、带 `packloot_winter_start_medium` 的背包以及指定 `earmuffshat` 的蓝图 |
| [winter_start_hard](../../../../raw/current/scripts/map/static_layouts/winter_start_hard.lua#L5-L296) | `WinterStartHard`，仅查到登记 | 32→8，MARSH | `spawnpoint`、沼泽树、`perma_grass`、树苗与树枝类对象 |
| [winter_start_vhard](../../../../raw/current/scripts/map/static_layouts/winter_start_vhard.lua#L5-L584) | 未见有效登记 | 32→8，MARSH、IMPASSABLE | `spawnpoint`、25 个墓碑、4 把铲、树桩属性、芦苇 |

`WinterStartMedium` 的[背包属性](../../../../raw/current/scripts/map/static_layouts/winter_start_medium.lua#L301-L309)指向独立脚本，`OnCreate` 分别传入基础表和随机一组附加表。它与[[reference/mechanisms/worldgen/setpieces-skeletons#不限定背景的骷髅与未导出项|冬季骷髅]]的 `container_giveloot` 背包来自两套数据。[两张表](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L3-L21) [调用](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L129-L135)

### 冒险物件与测试房间

| 文件 | 登记与使用状态 | 边长与地皮 | 核心对象 |
|---|---|---|---|
| [teleportato_crank_layout](../../../../raw/current/scripts/map/static_layouts/teleportato_crank_layout.lua#L5-L265) | [TeleportatoCrankLayout](../../../../raw/current/scripts/map/layouts.lua#L692)，仅查到登记 | 28→7，0、SAVANNA | `teleportato_crank`、猪屋、沼泽树、斧与 12 朵恶魔之花 |
| [sanity_wormhole_1](../../../../raw/current/scripts/map/static_layouts/sanity_wormhole_1.lua#L5-L241) | [SaneWormhole](../../../../raw/current/scripts/map/layouts.lua#L648)，仅查到登记 | 16→4，0、MARSH | 16 个 `sanityrock` 和一个 `wormhole` |
| [test](../../../../raw/current/scripts/map/static_layouts/test.lua#L5-L169) | [test](../../../../raw/current/scripts/map/layouts.lua#L702-L705)，`TEST_ROOM` 请求一次 | 32→8，0、ROCKY、DIRT、CARPET、CHECKER | 6 个 `firepit`、`spawnpoint` 以及 `area_1`、`area_2` |
| [symmetry_test](../../../../raw/current/scripts/map/static_layouts/symmetry_test.lua#L5-L290) | `SymmetryTest` 登记被注释 | 20→5，0、ROCKY、SAVANNA、GRASS、FOREST、MARSH | 草墙、草、石头、原木、眼骨与草叉 |
| [symmetry_test2](../../../../raw/current/scripts/map/static_layouts/symmetry_test2.lua#L5-L294) | `SymmetryTest2` 登记被注释 | 24→6，0、ROCKY、SAVANNA、GRASS、FOREST、MARSH | 同类对象，网格更大 |

## 典型接入

### 房间有布局键，查名却失败

- `rooms.lua` 加载测试房间，`TEST_ROOM` 能查到 `test`，两块区域分别展开为 `rocks` 与 `log`、`grass` 与 `berrybush`。`SymmetryRoom` 仍请求两种对称布局各两次，对应注册行却都已注释。两个房间在本版任务列表中均未找到选用点，连 `TEST_TASK` 指向的也是 `BGCaveRoom`。[加载](../../../../raw/current/scripts/map/rooms.lua#L40) [房间请求](../../../../raw/current/scripts/map/rooms/test.lua#L58-L73) [注释与区域](../../../../raw/current/scripts/map/layouts.lua#L700-L705) [测试任务](../../../../raw/current/scripts/map/tasks.lua#L142-L169)
- 自行启用时要同时检查房间、布局键和加载表。找不到键，`LayoutForDefinition` 打印提示并返回空，`ConvertLayoutToEntitylist` 随即对空布局断言。[查无定义](../../../../raw/current/scripts/map/object_layout.lua#L154-L158) [断言](../../../../raw/current/scripts/map/object_layout.lua#L184-L185) [调用顺序](../../../../raw/current/scripts/map/object_layout.lua#L509-L513)

## 常见陷阱与限制

- `SanityWormholeBlocker` 是带 `OneshotWormhole` 标签的空节点。图处理函数查的是 `WormholeOneShot`。`SaneWormhole` 的直接对象也不同于[[reference/mechanisms/worldgen/setpieces-landmarks#虫洞配对与中庭外圈|配对用的标记]]。[节点](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L280-L285) [识别标签](../../../../raw/current/scripts/map/network.lua#L814-L817) [实际查名](../../../../raw/current/scripts/map/network.lua#L850-L858)
- 排查未挂载文件时还需检查动态路径。迷宫拼接的是子目录中的方向模块和特殊房间，不能因文件名含 `test` 或 `start` 就视作该通路加载的顶层文件。[方向模块](../../../../raw/current/scripts/map/maze_layouts.lua#L54-L58) [特殊房间](../../../../raw/current/scripts/map/maze_layouts.lua#L130-L137)

## 验证记录

- 源码审阅覆盖 2026-12-12 的 Steam buildid 26797476，核对布局字段、预设、起点、房间与场景绑定。
- “仅查到登记”和“未见有效登记”限于本版 Lua 的模块路径、动态加载、注册键、起点、房间、任务集、预设和图生成引用，未覆盖外部模组与未挂载对象的可实例化性。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
