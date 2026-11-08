---
title: 棋盘布景与入口阻挡房
created: 2026-12-12
updated: 2026-12-12
type: mechanism
summary: 从森林预设的随机布景和任务房间两条路径，判断棋盘、雕像与入口阻挡物何时参与生成。
aliases: ["Chessy_2","Maxwell1","ChessSpot1","ChessBlocker","棋盘布局","Chessy_5","Chessy_6","Maxwell2","Maxwell3","Maxwell4","Maxwell6","Maxwell7","ChessSpot2","ChessSpot3","ChessBlockerB","ChessBlockerC"]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:26797476"
sources:
  - map/static_layouts/chessy_2.lua
  - map/layouts.lua
  - map/static_layouts/chessy_5.lua
  - map/static_layouts/chessy_6.lua
  - map/static_layouts/maxwell_1.lua
  - map/static_layouts/maxwell_2.lua
  - map/static_layouts/maxwell_3.lua
  - map/static_layouts/maxwell_4.lua
  - map/static_layouts/maxwell_6.lua
  - map/static_layouts/maxwell_7.lua
  - map/static_layouts/chess_spot.lua
  - map/static_layouts/chess_spot2.lua
  - map/static_layouts/chess_spot3.lua
  - map/static_layouts/chess_blocker.lua
  - map/static_layouts/chess_blocker_b.lua
  - map/static_layouts/chess_blocker_c.lua
  - map/levels/forest.lua
  - map/rooms/forest/chess.lua
  - map/rooms/forest/blockers.lua
  - map/object_layout.lua
  - map/static_layout.lua
  - map/level.lua
  - map/storygen.lua
  - map/tasks/forest.lua
  - map/tasksets/forest.lua
  - map/rooms/forest/terrain_rocky.lua
  - map/blockersets.lua
  - map/room_functions.lua
  - util.lua
reliability: verified
validation: source-reviewed
status: active
---

# 棋盘布景与入口阻挡房

## 快速判断

- **职责与适用**　地表棋盘有两种来源。预设可直接抽取整块布景；任务也可通过房间指定小块装饰或入口。[森林预设](../../../../raw/current/scripts/map/levels/forest.lua#L255-L289) [棋盘房间](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L5-L18)
- **优先使用**　要改普通联机地表的随机棋盘，先检查 `SURVIVAL_TOGETHER` 的 `random_set_pieces`。要做通道阻挡，查 `ChessfieldA/B/C` 各自传入的键。[预设登记](../../../../raw/current/scripts/map/levels/forest.lua#L292) [阻挡房](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L78-L80)
- **重要副作用**　`ChessSpot1` 的两处 `evil_thing` 共用一次选择；替换到已有键会覆盖旧位置表。[替换分支](../../../../raw/current/scripts/map/object_layout.lua#L249-L255)
- **修改边界**　以下均为 16 像素网格，10 对应 `CARPET`、11 对应 `CHECKER`、1 对应 `IMPASSABLE`，未见对象绑定 `scenario`。[地皮表](../../../../raw/current/scripts/map/static_layout.lua#L31-L32) 表格读法及落位条件见 [[reference/mechanisms/worldgen/layouts-starts#从网格到生成记录|从网格到生成记录]]。

## 关键流程

### 由预设抽取大块棋盘

`SURVIVAL_TOGETHER` 的 `required_setpieces` 写的是 `Sculptures_1` 与 `Maxwell5`。下表九项在随机池里；`ChessSpot1/2/3` 在该处被注释掉。[必选与随机池](../../../../raw/current/scripts/map/levels/forest.lua#L261-L289)

`Level:ChooseSetPieces` 先过滤带 `level_set_piece_blocker` 的任务。可用任务非空且 `required_setpieces` 不为 `nil` 时才进入复制和加抽分支。这里从整个池按下标抽四次，不移除已抽条目，再将各项分给随机任务。`Story` 避开入口和 `NODE_TYPE.Blank` 节点；找不到位置会告警并中断该任务这段循环。选中时按键赋 1，同名布景落到同一节点不会累加。[分配任务](../../../../raw/current/scripts/map/level.lua#L152-L184) [调用](../../../../raw/current/scripts/map/storygen.lua#L91-L95) [选择节点](../../../../raw/current/scripts/map/storygen.lua#L263-L293)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [chessy_2](../../../../raw/current/scripts/map/static_layouts/chessy_2.lua#L5-L8) | 16×16 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/chessy_2.lua#L37-L53) | [Chessy_2](../../../../raw/current/scripts/map/layouts.lua#L853) | `bishop`、`gears` 和 `statuemaxwell`。 [对象](../../../../raw/current/scripts/map/static_layouts/chessy_2.lua#L65-L109) |
| [chessy_5](../../../../raw/current/scripts/map/static_layouts/chessy_5.lua#L5-L8) | 16×16 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/chessy_5.lua#L37-L53) | [Chessy_5](../../../../raw/current/scripts/map/layouts.lua#L856) | `statueharp` 和花，配 `knight`、`bishop`。 [对象](../../../../raw/current/scripts/map/static_layouts/chessy_5.lua#L65-L76) [另见](../../../../raw/current/scripts/map/static_layouts/chessy_5.lua#L175-L186) |
| [chessy_6](../../../../raw/current/scripts/map/static_layouts/chessy_6.lua#L5-L8) | 16×16 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/chessy_6.lua#L37-L53) | [Chessy_6](../../../../raw/current/scripts/map/layouts.lua#L857) | `knight` 与 `bishop`，对象层更精简。 [对象](../../../../raw/current/scripts/map/static_layouts/chessy_6.lua#L65-L76) |
| [maxwell_1](../../../../raw/current/scripts/map/static_layouts/maxwell_1.lua#L5-L8) | 32×32 · [7、10、11](../../../../raw/current/scripts/map/static_layouts/maxwell_1.lua#L37-L69) | [Maxwell1](../../../../raw/current/scripts/map/layouts.lua#L428) | `marblepillar`、`marbletree`、`flower_evil`，配 `knight`、`rook`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_1.lua#L81-L125) [另见](../../../../raw/current/scripts/map/static_layouts/maxwell_1.lua#L224) [后段](../../../../raw/current/scripts/map/static_layouts/maxwell_1.lua#L488-L521) |
| [maxwell_2](../../../../raw/current/scripts/map/static_layouts/maxwell_2.lua#L5-L8) | 36×36 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/maxwell_2.lua#L37-L73) | [Maxwell2](../../../../raw/current/scripts/map/layouts.lua#L429) | `statuemaxwell`、`knight`、`marbletree` 和 `rook`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_2.lua#L85-L129) [另见](../../../../raw/current/scripts/map/static_layouts/maxwell_2.lua#L228) |
| [maxwell_3](../../../../raw/current/scripts/map/static_layouts/maxwell_3.lua#L5-L8) | 36×36 · [10、11](../../../../raw/current/scripts/map/static_layouts/maxwell_3.lua#L37-L73) | [Maxwell3](../../../../raw/current/scripts/map/layouts.lua#L430) | `statuemaxwell`、`knight`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_3.lua#L85-L96) |
| [maxwell_4](../../../../raw/current/scripts/map/static_layouts/maxwell_4.lua#L5-L8) | 20×20 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/maxwell_4.lua#L37-L57) | [Maxwell4](../../../../raw/current/scripts/map/layouts.lua#L431) | `statuemaxwell` 与 `marbletree`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_4.lua#L69-L80) |
| [maxwell_6](../../../../raw/current/scripts/map/static_layouts/maxwell_6.lua#L5-L8) | 36×36 · [0、6、10](../../../../raw/current/scripts/map/static_layouts/maxwell_6.lua#L37-L73) | [Maxwell6](../../../../raw/current/scripts/map/layouts.lua#L433) | 只有 `marbletree` 标记。这里还采到 6，即 `GRASS`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_6.lua#L85-L129) |
| [maxwell_7](../../../../raw/current/scripts/map/static_layouts/maxwell_7.lua#L5-L8) | 28×28 · [6、10、11](../../../../raw/current/scripts/map/static_layouts/maxwell_7.lua#L37-L65) | [Maxwell7](../../../../raw/current/scripts/map/layouts.lua#L434) | `marbletree`、`flower_evil`、`statuemaxwell` 和 `knight`。 [对象](../../../../raw/current/scripts/map/static_layouts/maxwell_7.lua#L77-L88) [另见](../../../../raw/current/scripts/map/static_layouts/maxwell_7.lua#L143-L154) |

### 由房间请求装饰和阻挡

`Chessworld` 任务指定 `ChessArea`、`MarbleForest`、`ChessBarrens`。`Lots-o-Chessmonsters` 指定 `ChessForest`、`ChessBarrens`、`ChessMarsh`。二者入口都使用 `all_chess`。`The other side` 也请求 `ChessArea` 和 `ChessMarsh`，入口则是 `SanityWormholeBlocker`。这三项任务有定义，但在 `map/tasksets` 与 `map/levels` 未见按名选入，不能据此推断普通预设会选入口阻挡。[任务一](../../../../raw/current/scripts/map/tasks/forest.lua#L686-L696) [任务二](../../../../raw/current/scripts/map/tasks/forest.lua#L450-L460) [任务三](../../../../raw/current/scripts/map/tasks/forest.lua#L664-L679) [默认任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L36)

- `ChessArea` 和 `MarbleForest` 都列出 `Maxwell1/2/3/4/6/7`。`ChessMarsh` 只列 `Maxwell1/2/3`，`ChessForest` 列 `Maxwell2/3/5`，`ChessBarrens` 列 `Maxwell1/3/5`。五间房对各自列出的每个键分别以 `math.random(0,3) < 1` 决定请求 1 或 0 次，对 `ChessSpot1/2/3` 则各请求 0–3 次。[ChessArea](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L5-L18) [MarbleForest](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L31-L44) [ChessMarsh](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L58-L68) [ChessForest](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L79-L89) [ChessBarrens](../../../../raw/current/scripts/map/rooms/forest/chess.lua#L113-L124)
- `BGChessRocky` 也对这三个 `ChessSpot` 各请求 0–3 次。`Chessfield` 则只对前两项各请求 2–3 次。[背景定义](../../../../raw/current/scripts/map/rooms/forest/terrain_rocky.lua#L1-L9) [普通入口](../../../../raw/current/scripts/map/rooms/forest/blockers.lua#L58-L65)
- 通过入口概率判断后，列表型 `entrance_room` 随机取一间。`all_chess` 包括 `Chessfield` 及其 A、B、C 三间；后三间由工厂把各自指定的一个布局写入 `countstaticlayouts`。[候选](../../../../raw/current/scripts/map/blockersets.lua#L11-L13) [取入口](../../../../raw/current/scripts/map/storygen.lua#L1238-L1246) [工厂](../../../../raw/current/scripts/map/room_functions.lua#L86-L93)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [chess_spot](../../../../raw/current/scripts/map/static_layouts/chess_spot.lua#L5-L8) | 12×12 · [0、10、11](../../../../raw/current/scripts/map/static_layouts/chess_spot.lua#L38-L50) | [ChessSpot1](../../../../raw/current/scripts/map/layouts.lua#L413) | `evil_thing` 两处，另有 `flower_evil`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_spot.lua#L62-L84) |
| [chess_spot2](../../../../raw/current/scripts/map/static_layouts/chess_spot2.lua#L5-L8) | 12×12 · [0、10](../../../../raw/current/scripts/map/static_layouts/chess_spot2.lua#L38-L50) | [ChessSpot2](../../../../raw/current/scripts/map/layouts.lua#L418) | `flower_evil` 与一处 `evil_thing`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_spot2.lua#L62) [另见](../../../../raw/current/scripts/map/static_layouts/chess_spot2.lua#L117) |
| [chess_spot3](../../../../raw/current/scripts/map/static_layouts/chess_spot3.lua#L5-L8) | 16×16 · [0、11](../../../../raw/current/scripts/map/static_layouts/chess_spot3.lua#L38-L54) | [ChessSpot3](../../../../raw/current/scripts/map/layouts.lua#L423) | `flower_evil`、`marbletree` 与一处 `evil_thing`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_spot3.lua#L66-L121) |
| [chess_blocker](../../../../raw/current/scripts/map/static_layouts/chess_blocker.lua#L5-L8) | 40×40 · [0、1、10、11](../../../../raw/current/scripts/map/static_layouts/chess_blocker.lua#L38-L78) | [ChessBlocker](../../../../raw/current/scripts/map/layouts.lua#L598) | `ChessfieldA`。`marblepillar`、`flower_evil` 和 `knight`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_blocker.lua#L90) [另见](../../../../raw/current/scripts/map/static_layouts/chess_blocker.lua#L222) [后段](../../../../raw/current/scripts/map/static_layouts/chess_blocker.lua#L453) |
| [chess_blocker_b](../../../../raw/current/scripts/map/static_layouts/chess_blocker_b.lua#L5-L8) | 40×40 · [0、1、10、11](../../../../raw/current/scripts/map/static_layouts/chess_blocker_b.lua#L38-L78) | [ChessBlockerB](../../../../raw/current/scripts/map/layouts.lua#L603) | `ChessfieldB`。`marblepillar`、`marbletree`、`bishop`、`knight`、`rook` 与 `flower_area`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_blocker_b.lua#L90) [另见](../../../../raw/current/scripts/map/static_layouts/chess_blocker_b.lua#L178-L233) [后段](../../../../raw/current/scripts/map/static_layouts/chess_blocker_b.lua#L288-L310) |
| [chess_blocker_c](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L5-L8) | 52×52 · [0、1、11](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L38-L90) | [ChessBlockerC](../../../../raw/current/scripts/map/layouts.lua#L611) | `ChessfieldC`。柱、树、三种棋子外，直接布 `flower_evil` 与 `statuemaxwell`。 [对象](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L102) [另见](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L190-L278) [后段](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L322) [补充](../../../../raw/current/scripts/map/static_layouts/chess_blocker_c.lua#L542) |

## 典型接入

### 想保留固定花丛，又增加随机装饰

三个 `ChessSpot` 都在 `defs.evil_thing` 中提供 `marblepillar`、`flower_evil`、`marbletree`。若抽到 `flower_evil`，原花丛会被占位组替换。需要叠加时可参照 `ChessBlockerB`，用独立区域名 `flower_area`，由 `ExtendedArray` 填入 15 项 `flower_evil`。区域展开把结果追加到同名列表，随后删掉区域键。验证时先查转换后的列表，再核对落点。[替换配置](../../../../raw/current/scripts/map/layouts.lua#L413-L425) [区域配置](../../../../raw/current/scripts/map/layouts.lua#L603-L608) [数组扩展](../../../../raw/current/scripts/util.lua#L504-L513) [追加与覆盖](../../../../raw/current/scripts/map/object_layout.lua#L230-L255)

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对棋盘网格、随机池、房间和入口链、区域展开与整组替换。
- 未覆盖　模组另选任务、引擎预留结果与具体种子的分布。
- 游戏运行　未运行。

入口房的另一组用法见 [[reference/mechanisms/worldgen/layouts-encounters|资源守卫与地表聚落]]。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
