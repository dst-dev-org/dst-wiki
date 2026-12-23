---
title: 任务图连边与布局坐标
created: "2026-12-12"
updated: "2026-12-20"
type: mechanism
summary: 从房间栈和图边追到 WorldSim 定位，按布局类型检查圆形坐标、空间预留和实体落点。
aliases: [任务图连边, 房间栈, 布局坐标, 圆形布局, Graph, Edge, Stack, placement, RunForceDirected, ResetextentsForPoly]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/stack.lua
  - map/graphedge.lua
  - map/extents.lua
  - map/placement.lua
  - map/layout.lua
  - map/storygen.lua
  - map/network.lua
  - map/forest_map.lua
  - map/graphnode.lua
  - map/object_layout.lua
  - map/layouts.lua
  - map/tasksets/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/rooms/forest/pigs.lua
  - map/locations.lua
  - gamelogic.lua
reliability: verified
validation: source-reviewed
status: active
---

# 任务图连边与布局坐标

## 快速判断

- **职责与适用**　新图上两个房间是否相连，先追 `Story` 和 `Graph`。同一房间内一圈对象如何排列，查 `object_layout` 对布局类型的分派。[建图入口](../../../../raw/current/scripts/map/forest_map.lua#L503-L516) [布局分派](../../../../raw/current/scripts/map/object_layout.lua#L109-L115)
- **优先使用**　调整任务内连线看 `hub_room`、`make_loop` 和 `crosslink_factor`。调整一组对象的相对距离看布局的 `scale` 与点集。[任务参数](../../../../raw/current/scripts/map/storygen.lua#L870-L875) [连线分支](../../../../raw/current/scripts/map/storygen.lua#L1352-L1386) [落点缩放](../../../../raw/current/scripts/map/object_layout.lua#L476-L481)
- **重要副作用**　构造 `Edge` 就会改两端的 `edges`。图方法还要登记边并通知 `WorldSim`，自行向节点列表塞一条记录会漏掉后两步。[构造](../../../../raw/current/scripts/map/graphedge.lua#L4-L13) [登记与提交](../../../../raw/current/scripts/map/network.lua#L331-L346)
- **修改边界**　地表和洞穴的位置定义给出不同的 `layout_mode`，这里选择任务连接算法。建图之后由 `WorldSim` 初始化点并执行 Voronoi 分区。[位置默认值](../../../../raw/current/scripts/map/locations.lua#L2-L33) [分支](../../../../raw/current/scripts/map/storygen.lua#L885-L889) [初始化](../../../../raw/current/scripts/map/forest_map.lua#L507-L516)

## 关键流程

### 房间怎样进入任务图

1. `BuildStory` 构造 `Story` 并进入生成流程。大陆和后加区域按任务组建子图，每个任务单建房间栈。[栈与网络模块](../../../../raw/current/scripts/map/storygen.lua#L1-L6) [边与边界函数](../../../../raw/current/scripts/map/network.lua#L1-L4) [入口](../../../../raw/current/scripts/map/storygen.lua#L1395-L1400) [大陆](../../../../raw/current/scripts/map/storygen.lua#L849-L851) [后加区域](../../../../raw/current/scripts/map/storygen.lua#L799-L810) [按任务生成](../../../../raw/current/scripts/map/storygen.lua#L864-L877) [建栈](../../../../raw/current/scripts/map/storygen.lua#L1233-L1236)
2. 入口通过条件时先压栈。随后用 `pairs` 遍历 `room_choices`，函数计数先求值，每份房间取副本、执行存在的 `contents.fn` 后单独压栈。`pop()` 取尾项，所以入口在普通房间之后出栈，普通房间的顺序也不能按配置表的书写次序推算。[取副本](../../../../raw/current/scripts/map/storygen.lua#L107-L115) [压栈](../../../../raw/current/scripts/map/storygen.lua#L1238-L1280) [栈顶和长度](../../../../raw/current/scripts/map/stack.lua#L14-L50) [出栈](../../../../raw/current/scripts/map/storygen.lua#L1298-L1308)
3. 出栈创建节点。没有指定中心房，或要求成环时，非中心节点依次连接上一个非中心节点。循环后再按条件调用 `MakeLoop`、`MakeHub`、`CrosslinkRandom`。指定了中心房却没有抽到它时，`hub_node` 仍为空，不能指望 `MakeHub` 补线。[节点及后处理](../../../../raw/current/scripts/map/storygen.lua#L1347-L1386)
4. 节点加入图时，入口另记为 `entrancenode`。例如 `LinkNodesByKeys` 连接任务时优先取该入口，缺省走随机入口选择。若命中按岛屿比例分隔的分支，还要求 `currentNodeEntrance.data.entrance == false`，这里不能把 `nil` 当作相等。[节点登记](../../../../raw/current/scripts/map/network.lua#L425-L446) [跨任务分支](../../../../raw/current/scripts/map/storygen.lua#L604-L613)

### 边在生成和存档中的形态

| 位置 | 需要核对的结果 |
|---|---|
| 图内 `AddEdge` | 按 ID 调用时先断言两端已在图中，再转交 `AddEdgeByNode`。后者可以接收节点对象、补登缺少的节点，把边放入 `edges` 并调用 `AddLink`。[按 ID 查找](../../../../raw/current/scripts/map/network.lua#L349-L366) [对象路径](../../../../raw/current/scripts/map/network.lua#L310-L346) |
| 跨图 `LockGraph` | 要求 `lock` 为真值、出口边 ID 未占用。新边放入 `exit_edges`，调用 `AddExternalLink`。边保存 `locked` 和颜色，未传颜色时用默认红色。[出口边](../../../../raw/current/scripts/map/network.lua#L257-L276) [边数据](../../../../raw/current/scripts/map/graphedge.lua#L21-L33) |
| 地图定型 | 主分区调用 `WorldGen_VoronoiPass(100)`，添加区域的回调会补点并调用 `WorldGen_VoronoiPass(50)`。`WorldGen_Commit` 失败返回 `nil`，成功后转换地皮图。[分区](../../../../raw/current/scripts/map/forest_map.lua#L507-L516) [提交](../../../../raw/current/scripts/map/forest_map.lua#L530-L541) |
| `save.map.topology` | `Edge:SaveEncode` 仅给两端 ID 和颜色。`Graph:SaveEncode` 汇集两类边，将颜色转成色表索引，写入节点时把匹配的端点 ID 改成节点序号，再递归子图。追锁条件应看建图时的任务和边。[边编码](../../../../raw/current/scripts/map/graphedge.lua#L61-L65) [颜色和边表](../../../../raw/current/scripts/map/network.lua#L101-L148) [端点替换](../../../../raw/current/scripts/map/network.lua#L151-L193) [地图入口](../../../../raw/current/scripts/map/forest_map.lua#L591-L598) |

## 典型接入

### 房间声明了圆形布局，如何核对点数和落点

默认地表主任务 `Speak to the king` 请求一间 `PigKingdom`。这间房的 `CropCircle` 计数函数返回 0 或 1，返回 0 就没有这次转换。返回 1 时，定义里的 `unknown_plant` 数量为 15、`scale` 为 1.5，`defs` 先为这个计数键选一个实际类型，整组数量随键替换。[任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L12) [任务](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L80-L89) [房间](../../../../raw/current/scripts/map/rooms/forest/pigs.lua#L52-L68) [布局](../../../../raw/current/scripts/map/layouts.lua#L179-L190) [替换](../../../../raw/current/scripts/map/object_layout.lua#L260-L266)

- `countstaticlayouts` 中的函数收到站点面积、布局键和本轮共享的临时表。每次请求都走 `Convert`，其中 `layout.layout` 提供静态点，非 `STATIC` 类型还按 `layout.count` 追加形状点。[房间转换](../../../../raw/current/scripts/map/graphnode.lua#L247-L269) [调用顺序](../../../../raw/current/scripts/map/object_layout.lua#L509-L513) [合并](../../../../raw/current/scripts/map/object_layout.lua#L272-L291)
- `TranslateFunction` 汇总数量，再依次分配点。`CIRCLE_EDGE` 用 `posfnCircEdge` 在单位圆等角取点。`CropCircle` 的 `CIRCLE_RANDOM` 用 `posfnCirc`，第 `i` 点半径为 `sqrt(i/32)`，角度为 `sqrt(512*i/32)`，最后打乱点序。增减数量也会改变外圈半径。两个函数都断言总数大于零。[加载点集](../../../../raw/current/scripts/map/object_layout.lua#L2) [点分配](../../../../raw/current/scripts/map/object_layout.lua#L18-L45) [公式](../../../../raw/current/scripts/map/placement.lua#L22-L42)
- 无地皮矩阵时，预留尺寸参数取对象包围盒较长边的一半乘 `scale`。有 `ground` 时改用矩阵行数的一半。普通节点经 `ReserveSpace` 取位置，传入明确位置的 `Place` 另走指定坐标路径。预留失败、`rcx` 为空时只打印警告。[包围盒](../../../../raw/current/scripts/map/object_layout.lua#L302-L319) [地皮矩阵](../../../../raw/current/scripts/map/object_layout.lua#L349-L356) [预留](../../../../raw/current/scripts/map/object_layout.lua#L404-L416) [坐标分支](../../../../raw/current/scripts/map/object_layout.lua#L433-L448) [指定位置](../../../../raw/current/scripts/map/object_layout.lua#L516-L520) [警告](../../../../raw/current/scripts/map/object_layout.lua#L481-L484)
- 对象按选定的翻转、换轴和缩放参数变换后交给回调。普通节点的 `AddEntity` 会拒绝非陆地落点。通过后才把地皮坐标换算为世界坐标并追加实体记录，因此图形有 15 个点也不能预报最终实体数。[变换](../../../../raw/current/scripts/map/object_layout.lua#L450-L456) [回调](../../../../raw/current/scripts/map/object_layout.lua#L476-L481) [落点门槛](../../../../raw/current/scripts/map/graphnode.lua#L238-L244) [记录](../../../../raw/current/scripts/map/graphnode.lua#L188-L228)

## 常见陷阱与限制

### 识别旧定位函数与实际消费者

- `placement` 还暴露 `mode0`、`random` 和拼写为 `randpositon` 的定位函数。`mode0` 从起点零坐标出发，按边栈尝试相对地图中心的偏移。`random` 给节点写入打乱的圆形点，并将未访问的边压栈。`object_layout` 实际取的是前述两个点集函数。[导出](../../../../raw/current/scripts/map/placement.lua#L200-L202) [起点](../../../../raw/current/scripts/map/placement.lua#L107-L126) [偏移](../../../../raw/current/scripts/map/placement.lua#L147-L163) [随机节点](../../../../raw/current/scripts/map/placement.lua#L60-L76) [实际消费者](../../../../raw/current/scripts/map/object_layout.lua#L40-L45)
- 单数 `map/layout.lua` 给全局 `layout` 赋值。`run` 用局部变量遮蔽传入的 `layoutFn`，清零速度后至多迭代 100 次。力计算按连接与否分支，移动时调用 `UpdateMovePositionWithConstraint`。当前对象布局按名字加载的是复数 `map/layouts`。[旧入口](../../../../raw/current/scripts/map/layout.lua#L144-L175) [导出](../../../../raw/current/scripts/map/layout.lua#L182) [力与移动](../../../../raw/current/scripts/map/layout.lua#L15-L53) [按名加载](../../../../raw/current/scripts/map/object_layout.lua#L142-L150)
- `ResetextentsForPoly` 接收由坐标对组成的多边形，`radius` 取包围盒较长边的**全长**。加载拓扑时，带 `Mist` 标签且缺少 `area_emitter` 的节点在非专服路径用它设置雾的 `SetAABB`。对象布局另算包围盒。[多边形](../../../../raw/current/scripts/map/extents.lua#L51-L80) [雾](../../../../raw/current/scripts/gamelogic.lua#L551-L572)
- `ResetextentsForNodes` 内写的是 `Updateextents`，同文件定义的是 `UpdateextentsForNode`。另一路 `GetMinimumRadiusForNodes` 把中心及沿两轴偏移整个 `size` 的点交给 `getminimumradius`，`Graph:UpdateMinimumRadius` 按 `x,y,r` 接收。[命名差异](../../../../raw/current/scripts/map/extents.lua#L2-L23) [采样](../../../../raw/current/scripts/map/extents.lua#L27-L48) [返回值使用](../../../../raw/current/scripts/map/network.lua#L667-L676)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的建图、编码、房间布局转换和雾的边界计算。
- 检索全量 Lua 的模块路径、函数名与导出键，并检查布局分派。未见单数布局模块、三种旧节点定位入口或 `UpdateMinimumRadius` 在当前建图流程中被调用。未核验引擎内部或外部模组的动态调用。
- 未运行游戏，未测具体种子下的连通性与落点。

相关机制见 [[reference/mechanisms/worldgen/generation-terrain|房间地皮回调与海面生成]]、[[reference/mechanisms/worldgen/generation-selection|入口房间与随机布景分配]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
