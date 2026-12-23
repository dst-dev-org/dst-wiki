---
title: 入口房间与随机布景分配
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 分清入口房间集合与陷阱、保护资源候选池，追查 Rare 重抽、任务背景过滤、节点分配和重试范围。
aliases: [入口房间, 随机布景分配, 保护资源, 陷阱候选池, blockersets, protected_resources, traps, AddSetPeices, level_set_piece_blocker, ChooseSetPieces]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/blockersets.lua
  - map/traps.lua
  - map/protected_resources.lua
  - map/task.lua
  - map/tasks.lua
  - map/tasks/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/tasks/caves.lua
  - map/tasksets/forest.lua
  - map/tasksets/caves.lua
  - map/rooms/forest/blockers.lua
  - map/level.lua
  - map/levels/lavaarena.lua
  - map/storygen.lua
  - map/network.lua
  - map/graphnode.lua
  - map/object_layout.lua
  - map/forest_map.lua
  - worldgen_main.lua
  - util.lua
  - constants.lua
reliability: verified
validation: source-reviewed
status: active
---

# 入口房间与随机布景分配

## 快速判断

- **职责与适用**　任务入口从 `entrance_room` 取房间名。随机陷阱和保护资源先从 `Sandbox` 取布局键，再找任务和节点。两条路径可以出现在同一任务中。[入口选择](../../../../raw/current/scripts/map/storygen.lua#L1238-L1256) [布景候选](../../../../raw/current/scripts/worldgen_main.lua#L300-L315)
- **优先使用**　改入口候选查 `blockersets` 及任务实际引用。改某类布景的抽取范围查分区键、任务定义的 `room_bg` 和任务副本的 `level_set_piece_blocker`。[任务字段](../../../../raw/current/scripts/map/task.lua#L18-L35) [过滤](../../../../raw/current/scripts/map/level.lua#L152-L159) [背景匹配](../../../../raw/current/scripts/worldgen_main.lua#L285-L297)
- **重要副作用**　分区可能为空，重抽也可能落空。已选中布局还会遇到无匹配任务、无可用节点、预留不到空间等情况。[分区](../../../../raw/current/scripts/worldgen_main.lua#L263-L282) [节点](../../../../raw/current/scripts/map/storygen.lua#L240-L251) [预留失败](../../../../raw/current/scripts/map/object_layout.lua#L481-L484)
- **修改边界**　`traps` 或 `protected` 为 `never` 时跳过对应随机抽取。按名转换仍会加载相应的 `Layouts`，已有房间或任务显式请求的同名布局需另查。[开关](../../../../raw/current/scripts/worldgen_main.lua#L337-L355) [按名解析](../../../../raw/current/scripts/map/object_layout.lua#L142-L175)

## 关键接口

### 入口集合怎样组合

`map/tasks` 载入 `forest`，后者先载入 `dst_tasks_forestworld` 再取 `blockersets`。集合按房间名组成，`ArrayUnion` 构造去重后的新数组。改一个基础数组时，先前合成的集合不会跟着重算。[加载任务](../../../../raw/current/scripts/map/tasks.lua#L127-L132) [引入集合](../../../../raw/current/scripts/map/tasks/forest.lua#L2-L4) [集合并集](../../../../raw/current/scripts/util.lua#L359-L368)

| 开发问题 | 源码边界 |
|---|---|
| `all_easy` 为何能选到 `SanityWall` | `walls_easy` 放的是 `DenseRocks` 和 `InsanityWall`，`walls_hard` 放 `SanityWall`。`all_easy` 和 `all_hard` 都合入后者。`all` 再合并这两组，另有 `all_hard_winter` 追加冬季项。[墙集合](../../../../raw/current/scripts/map/blockersets.lua#L5-L7) [总集合](../../../../raw/current/scripts/map/blockersets.lua#L63-L85) |
| `forest_easy` 是否随地皮自动使用 | 森林、岩石地、草地、沼泽等键各自组合不同房间数组。任务可显式引用一组或混合多组。`Easy Blocked Dig that rock` 指定的就是 `all_easy`，入口概率字段为 0.5。[地形组](../../../../raw/current/scripts/map/blockersets.lua#L45-L59) [混合引用](../../../../raw/current/scripts/map/tasks/forest.lua#L519) [任务定义](../../../../raw/current/scripts/map/tasks/forest.lua#L130-L135) |
| 修改 `all_bees` 后为何仍见 `Waspnests` | `Killer bees!` 是默认地表的可选任务，直接用字符串指定入口，普通 `room_choices` 也会请求同名房间。该房间有自己的地皮和分布表。[蜜蜂组](../../../../raw/current/scripts/map/blockersets.lua#L23-L25) [任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L24-L29) [双入口](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L189-L199) [房间](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L244-L255) |

任务已选入且指定 `entrance_room` 时，概率字段为空或严格大于本次随机值才继续。若入口是表，`GetRandomItem` 取一个值并回写该任务的 `entrance_room`。房间被标记为入口，建节点时类型改为 `NODE_TYPE.Blocker`，图保留入口引用。[入口门槛](../../../../raw/current/scripts/map/storygen.lua#L1238-L1256) [取值](../../../../raw/current/scripts/util.lua#L259-L277) [节点类型](../../../../raw/current/scripts/map/storygen.lua#L1318-L1331) [入口登记](../../../../raw/current/scripts/map/network.lua#L430-L434)

主区域 `mainland` 建图后，`AddBGNodes` 为它处理的入口另接两个辅助节点，缺省模板取 `Blank` 和不可通行地皮。稍后的 `AddRegionsToMainland` 跳过 `mainland`、`ruins_island` 和 `vault_island`，为其余区域建图，对新任务图调用 `AddCoveNodes` 和 `InsertAdditionalSetPieces` 后连接两端，未再调用 `AddBGNodes`。例如默认地表的 `MoonIsland_Beach` 属于 `island1`，虽指定 `MoonIsland_Blank` 为入口，也不会由这一步补两个辅助节点。[主区域](../../../../raw/current/scripts/map/storygen.lua#L849-L851) [背景阶段](../../../../raw/current/scripts/map/storygen.lua#L86-L95) [缺省模板](../../../../raw/current/scripts/map/storygen.lua#L981-L996) [入口分支](../../../../raw/current/scripts/map/storygen.lua#L1007-L1009) [辅助节点](../../../../raw/current/scripts/map/storygen.lua#L1057-L1082) [追加时点](../../../../raw/current/scripts/map/forest_map.lua#L503-L516) [后加区域](../../../../raw/current/scripts/map/storygen.lua#L799-L816) [任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L18-L22) [岛屿入口](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L324-L333)

### 布景的两份查找表

`traps` 和 `protected_resources` 都按分区返回 `Sandbox`，同时遍历非空分区，将布局按名字汇总成 `Layouts`。前者决定能抽到什么，后者给布局转换器查定义。运行中仅向分区加新键不会重跑汇总循环。若与 `map/layouts` 的键同名，转换器先取后者，其次才是陷阱、保护资源。[陷阱导出](../../../../raw/current/scripts/map/traps.lua#L40-L60) [资源导出](../../../../raw/current/scripts/map/protected_resources.lua#L69-L98) [查找顺序](../../../../raw/current/scripts/map/object_layout.lua#L154-L175)

- 陷阱的 `Rare` 含 `Dev Graveyard`，`Any` 含 `Ice Hounds`、`Fire Hounds`。`ROCKY`、`GRASS` 和 `DIRT` 虽然对应空表，仍是分区键。被注释掉的季节布局不会由这段初始化写入查找表。[定义](../../../../raw/current/scripts/map/traps.lua#L4-L37) [映射](../../../../raw/current/scripts/map/traps.lua#L40-L48)
- 保护资源中 `Rare`、`Any` 均为空。`MUD` 有 `lures_and_worms`，`CAVE` 和三种菌类地皮对应的组为空。默认洞穴主任务 `MudWorld` 提供 `MUD` 背景，因此这个键有匹配任务。[Rare 定义](../../../../raw/current/scripts/map/protected_resources.lua#L5-L6) [分区内容](../../../../raw/current/scripts/map/protected_resources.lua#L36-L63) [映射](../../../../raw/current/scripts/map/protected_resources.lua#L69-L85) [任务集](../../../../raw/current/scripts/map/tasksets/caves.lua#L5-L9) [任务背景](../../../../raw/current/scripts/map/tasks/caves.lua#L97-L109)

## 关键流程

### 从随机抽取到写入房间

1. `GenerateNew` 先 `ChooseTasks`，再 `AddSetPeices`，随后 `ChooseSetPieces`。`traps`、`poi`、`protected` 各自未设为 `never` 时分别调用一次 `AddSingleSetPeice`，具体模块由参数 `choicefile` 动态加载。例如 `LAVAARENA` 的世界生成预设显式关闭这三项。[顺序](../../../../raw/current/scripts/worldgen_main.lua#L402-L406) [三次判断](../../../../raw/current/scripts/worldgen_main.lua#L348-L355) [动态加载](../../../../raw/current/scripts/worldgen_main.lua#L300-L303) [关闭示例](../../../../raw/current/scripts/map/levels/lavaarena.lua#L19-L30)
2. 先在全部分区键中随机取一个。首抽为 `Rare` 且另一随机值小于 0.98，或首抽组为空时，删去该候选键，再抽一次。第二次只检查是否为空，**不会再次过滤 Rare**。因此空组重抽可以直接进入 `Rare`，不能把 2% 解读为开发者墓地的生成概率。非空时再从组内取随机键。[重抽](../../../../raw/current/scripts/worldgen_main.lua#L263-L282) [取键](../../../../raw/current/scripts/util.lua#L532-L544)
3. `GetTasksForLevelSetPieces` 剔除带 `level_set_piece_blocker` 的已选任务。`Any` 和 `Rare` 跨背景，其余用任务 ID 回查注册定义，比较 `room_bg`。若只在任务副本改了 `room_bg`，这里仍读注册表。无匹配任务便不追加。匹配成功时写入 `level.set_pieces[name]`，若已有同名项则取原 `count + 1`，用新任务列表重建该项，旧 `restrict_to` 不会被复制。[任务副本](../../../../raw/current/scripts/map/level.lua#L219-L225) [剔除](../../../../raw/current/scripts/map/level.lua#L152-L159) [按名回查](../../../../raw/current/scripts/map/tasks.lua#L28-L42) [匹配与写入](../../../../raw/current/scripts/worldgen_main.lua#L285-L315)
4. 每个布局键单独将候选任务名与全部已选任务名取交集。交集为空会触发断言。每次抽中后写入任务的 `set_pieces`，从该键的可选列表移除所选项，数量满足或列表耗尽即停。不同布局键可选到同一任务。显式配置的 `set_pieces` 也走此分支，这一步不会再按 `level_set_piece_blocker` 排除任务。[交集](../../../../raw/current/scripts/util.lua#L372-L385) [任务分配](../../../../raw/current/scripts/map/level.lua#L187-L214) [任务图接收](../../../../raw/current/scripts/map/storygen.lua#L1285) [图字段](../../../../raw/current/scripts/map/network.lua#L45-L47)
5. `InsertAdditionalSetPieces` 打乱节点键，跳过入口、类型字符串为 `"blank"` 或地皮不可通行的节点，另检查背景限制。命中时将 `countstaticlayouts[name]` **赋为 1**。找不到时 `break`，该任务当前 `set_pieces` 列表余下条目也跳过。后续 `ConvertGround` 才尝试转换布局。[执行阶段](../../../../raw/current/scripts/map/storygen.lua#L86-L95) [插入与中止](../../../../raw/current/scripts/map/storygen.lua#L222-L260) [地图调用](../../../../raw/current/scripts/map/forest_map.lua#L852-L854) [按键转换](../../../../raw/current/scripts/map/graphnode.lua#L247-L268)

## 常见陷阱与限制

- **背景限制的类型差异**　当 `restrict_to == "background"` 时，这里要求 `room.data.type == "background"`。普通背景节点的 `name` 才是该字符串，`type` 通常是数值 `NODE_TYPE.Background` 或 `BackgroundRoom`，不能据名字判断匹配成功。另一路 `random_set_pieces` 检查的是数值 `NODE_TYPE.Blank` 与入口标记。[限制条件](../../../../raw/current/scripts/map/storygen.lua#L228-L243) [背景构造](../../../../raw/current/scripts/map/storygen.lua#L1025-L1037) [枚举](../../../../raw/current/scripts/constants.lua#L1346-L1355) [另一分支](../../../../raw/current/scripts/map/storygen.lua#L263-L277)
- **重试范围**　新图中 `forest_map.Generate` 返回 `nil` 时，外层循环最多尝试 5 次，重试前重置 `WorldSim`。选任务、从分区抽取和向任务分配布景在循环外。重建任务图时仍会重新选择布景所用的节点。`Story` 按 ID 保存任务引用，入口列表一旦改写成字符串，后续使用同一任务对象时，即使再做概率判断也不会从原列表重新抽房间。断言抛错不属于这条 `nil` 重试路径。[重建任务图](../../../../raw/current/scripts/map/storygen.lua#L1395-L1400) [重试循环](../../../../raw/current/scripts/worldgen_main.lua#L402-L435) [返回任务表](../../../../raw/current/scripts/map/level.lua#L85-L86) [传递任务](../../../../raw/current/scripts/map/forest_map.lua#L503-L505) [保存引用](../../../../raw/current/scripts/map/storygen.lua#L56-L68) [改写](../../../../raw/current/scripts/map/storygen.lua#L1238-L1245)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的入口组合、布景分区导出、任务和节点分配、重试边界。
- 全量 Lua 中按模块路径、集合字段、任务名和动态加载入口检索，未见原版任务集按名选入 `Easy Blocked Dig that rock`。未核验外部模组重组、各布局实体明细或最终频率。
- 未运行游戏。

相关机制见 [[reference/mechanisms/worldgen/generation-graph-placement|任务图连边与布局坐标]]、[[reference/mechanisms/worldgen/generation-terrain|房间地皮回调与海面生成]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
