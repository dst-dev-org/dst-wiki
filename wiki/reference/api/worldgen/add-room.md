---
title: AddRoom 注册世界生成房间
created: "2026-12-03"
updated: "2026-12-20"
type: api
summary: 在 modworldgenmain.lua 注册命名房间模板，由本轮选中的任务按名称引用后参与新世界的节点生成。
aliases: [AddRoom, 添加世界生成房间, 自定义地皮房间, 房间注册了不生成, room_choices, modworldgenmain]
tags: [modding, worldgen]
dst_build: "steam-buildid:27519578"
sources:
  - modutil.lua
  - mods.lua
  - main.lua
  - worldgen_main.lua
  - screens/worldgenscreen.lua
  - gamelogic.lua
  - constants.lua
  - tiledefs.lua
  - tilemanager.lua
  - tilegroups.lua
  - map/rooms.lua
  - map/level.lua
  - map/forest_map.lua
  - map/graphnode.lua
  - map/storygen.lua
  - map/rooms/forest/terrain_forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/tasksets/forest.lua
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddRoom 注册世界生成房间

## 快速判断

- **优先使用**　在 `modworldgenmain.lua` 用 `AddRoom` 登记地形房间模板，再让本轮生成所用任务的 `room_choices` 引用该名称。房间是生成图的地形节点模板。[模组入口](../../../../raw/current/scripts/modutil.lua#L302-L305) [任务读取](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282)
- **重要副作用**　登记会在传入的表上加 `__tostring` 字段，并按房间名存入模组房间表。按名查询覆盖所有已登记的模组房间和原版房间，因此房间名宜带模组前缀。重名时先调用 `moderror`，本次房间不会写入。[查名与登记](../../../../raw/current/scripts/map/rooms.lua#L5-L37) [报错分支](../../../../raw/current/scripts/modutil.lua#L105-L117)
- **修改边界**　实际生成世界会执行 `modworldgenmain.lua` 并跳过 `modmain.lua`。读已有世界时从存档初始化，登记用于下一次生成新世界。[生成载入](../../../../raw/current/scripts/worldgen_main.lua#L136-L148) [入口顺序](../../../../raw/current/scripts/mods.lua#L539-L545) [存档读取](../../../../raw/current/scripts/gamelogic.lua#L1047-L1056) [存档与生成分支](../../../../raw/current/scripts/gamelogic.lua#L1103-L1114)

## 关键接口

| 接口或字段 | 用法与生效条件 |
|---|---|
| `AddRoom(name, data)` | 模组环境的函数把当前模组名与参数交给 `AddModRoom`，无返回值。使用唯一字符串名和房间定义表。按表键精确查名，引用时大小写和空格都要一致。[公开包装器](../../../../raw/current/scripts/modutil.lua#L302-L305) [按名查找](../../../../raw/current/scripts/map/rooms.lua#L8-L16) [注册实现](../../../../raw/current/scripts/map/rooms.lua#L27-L37) |
| `data.value`、`data.colour` | 普通陆地房间的 `value` 使用 `WORLD_TILES` 中已经登记的陆地地块 ID，例如 `WORLD_TILES.FOREST`。`colour` 给出 `r`、`g`、`b`、`a`。两者进入生成图的房间节点数据。[环境地块表](../../../../raw/current/scripts/mods.lua#L280-L285) [原版 Clearing](../../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L309-L314) [节点数据](../../../../raw/current/scripts/map/storygen.lua#L1318-L1337) |
| `task.room_choices[room_name]` | 任务用房间名映射到数量，或映射到一个返回数量的无参函数。对每个键先求数量，再按该数量循环取房间。填正整数可请求对应数量的房间节点，填 `0` 会跳过该项。[数量与读取](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [入图](../../../../raw/current/scripts/map/storygen.lua#L1347-L1350) |

## 关键流程

1. **加载模组入口。** `AddRoom` 由 `CreateEnvironment` 注入，位于 `isworldgen` 提前返回之前。普通加载也有该接口，并先执行 `modworldgenmain.lua` 再执行 `modmain.lua`。前端部分加载用两份独立的临时脚本环境，依次执行 `modservercreationmain.lua` 和 `modworldgenmain.lua`。两个入口调用 `AddRoom` 都写入同一 Lua 状态的 `map/rooms` 注册表。一个入口登记成功后，另一个入口的同名登记会被拒绝。发起实际生成时传入模组索引，生成脚本恢复索引并用 `LoadMods(true)` 重新执行 `modworldgenmain.lua`。加载细节见 [[reference/api/loading/modimport#关键流程|三个入口的加载路径]]。[注入调用](../../../../raw/current/scripts/mods.lua#L298-L319) [注入门禁](../../../../raw/current/scripts/modutil.lua#L430-L438) [普通加载](../../../../raw/current/scripts/main.lua#L374-L399) [前端环境与入口](../../../../raw/current/scripts/mods.lua#L384-L406) [登记包装器](../../../../raw/current/scripts/modutil.lua#L302-L305) [注册表与重名检查](../../../../raw/current/scripts/map/rooms.lua#L5-L37) [生成参数](../../../../raw/current/scripts/screens/worldgenscreen.lua#L105-L115) [生成加载](../../../../raw/current/scripts/worldgen_main.lua#L136-L148) [入口顺序](../../../../raw/current/scripts/mods.lua#L539-L545)
2. **选任务再取房间。** `Level:ChooseTasks` 按本轮 `task_set` 取任务集并选任务，把结果交给生成图。对任务的 `room_choices`，`Story:GenerateNodesFromTask` 按名取房间。房间读取先找模组定义，再找原版定义，取到后复制模板、写入 `name`、补默认 `type` 并应用该名称的房间修改回调。随后处理房间内容，构造节点。[选任务](../../../../raw/current/scripts/map/level.lua#L89-L109) [任务入列](../../../../raw/current/scripts/map/level.lua#L123-L149) [传入生成](../../../../raw/current/scripts/worldgen_main.lua#L402-L422) [构造生成图](../../../../raw/current/scripts/map/forest_map.lua#L503-L509) [查名](../../../../raw/current/scripts/map/rooms.lua#L8-L16) [复制与修改](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [按数量取房间](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [节点创建](../../../../raw/current/scripts/map/storygen.lua#L1339-L1350)

## 典型接入

### 给地表任务增加一个自定义房间

在已启用的模组根目录新建或增补 `modworldgenmain.lua`。从 [[cookbook/mod-starter#最小-demo|模组起步文件]] 准备 `modinfo.lua` 即可。本例使用原版森林地块，无新增 Prefab 或美术资源。用地表 `task_set = "default"` 新建测试世界。该任务集的 `tasks` 包含 `Make a pick`，原版任务通过 `room_choices` 引用 `Clearing` 等房间。示例通过 [[reference/api/worldgen/add-task#关键流程|AddTaskPreInit]] 给主列表中的任务副本加一项引用。这轮回调执行在 `optionaltasks` 入列之前，替换目标任务时应确认它位于 `tasks` 主列表。拆文件时可从同一入口调用 [[reference/api/loading/modimport|modimport]]。[地表任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L11) [任务声明](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L8-L20) [登记任务回调](../../../../raw/current/scripts/modutil.lua#L266-L273) [复制任务](../../../../raw/current/scripts/map/level.lua#L219-L227) [执行任务回调](../../../../raw/current/scripts/map/level.lua#L43-L53) [入列顺序](../../../../raw/current/scripts/map/level.lua#L123-L145)

```lua
local room_name = modname .. "_ForestRoom"

AddRoom(room_name, {
    colour = { r = 0.25, g = 0.55, b = 0.30, a = 0.50 },
    value = WORLD_TILES.FOREST,
    contents = {
        fn = function(room)
            print("[AddRoom demo] Preparing room " .. room.name)
        end,
    },
})

AddTaskPreInit("Make a pick", function(task)
    task.room_choices[room_name] = 1
end)
```

- **核对生成日志**　若本轮 `Make a pick` 保留该引用，预期在生成日志中看到 `[AddRoom demo] Preparing room ` 加实际房间名。这条日志只确认生成流程已取到房间并执行了 `contents.fn` 中的打印。后续仍需创建节点并通过地图提交，才能继续转换成地块地图。如果 `forest_map.Generate` 返回 `nil`，外层生成循环可能重试并再次打印。需要撤销时移除这两处登记，再用新测试世界验证。[生成日志入口](../../../../raw/current/scripts/worldgen_main.lua#L111-L112) [房间处理](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [节点创建](../../../../raw/current/scripts/map/storygen.lua#L1318-L1350) [生成图](../../../../raw/current/scripts/map/forest_map.lua#L503-L509) [地图提交与转换](../../../../raw/current/scripts/map/forest_map.lua#L530-L537) [生成重试](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)

## 常见陷阱与限制

- **已登记但没有节点**　先核对实际生成有无加载模组、本轮任务集是否选入目标任务，以及该任务是否保留同名的正数量引用。把示例数量改为 `0`，本项不会查询房间或打印示例日志。若正数量引用拼错名称且没有同名定义，取房间处会触发 `Couldn't find room with name` 断言。[已选任务](../../../../raw/current/scripts/map/level.lua#L123-L149) [按名查找与断言](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282)
- **旧教程里的 `GROUND`**　新写房间优先用 `WORLD_TILES`。本版内置 `WORLD_TILES.FOREST` 注册时沿用旧静态编号，和 `GROUND.FOREST` 同为 `7`。没有旧静态编号的普通陆地地块在从 `256` 开始的登记区间分配。生成脚本里的 `IsLandTile` 接受旧陆地与现行陆地编号区间。[旧森林编号](../../../../raw/current/scripts/constants.lua#L685-L695) [陆地编号范围](../../../../raw/current/scripts/constants.lua#L809-L824) [地块区间登记](../../../../raw/current/scripts/tiledefs.lua#L88-L91) [森林地块声明](../../../../raw/current/scripts/tiledefs.lua#L597-L600) [选择编号并登记](../../../../raw/current/scripts/tilemanager.lua#L128-L158) [陆地判定](../../../../raw/current/scripts/tilegroups.lua#L3-L13)
- **节点存在，但地皮或内容与预期不同**　生成器向 `WorldSim` 注册 `ValidateGroundTile`。引擎调用该回调时，噪声地块返回 `WORLD_TILES.DIRT`，其余判为非陆地的地块返回 `WORLD_TILES.ROCKY`，剩余地块保留传入值。放置实体时，`Node:AddEntity` 另读候选落点的实际地块，判为非陆地便跳过该次放置。[地块校验函数与注册](../../../../raw/current/scripts/map/forest_map.lua#L381-L394) [读取并检查实际落点](../../../../raw/current/scripts/map/graphnode.lua#L238-L245)
- **取房间时回调报错**　生成日志出现 `error calling RoomPreInit: <房间名> in mod ...` 时，沿堆栈查该模组的房间回调。回调在取房间时执行，先于 `contents.fn`。生成端会记录错误并抛出异常，中止当前生成。地图尝试循环的重试分支在 `forest_map.Generate` 正常返回 `nil` 时才进入。通用处理见 [[reference/api/worldgen/add-task#关键流程|PreInit 回调的错误处理]]。[取用房间与回调](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [房间内容处理](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [包装时加入类型与键](../../../../raw/current/scripts/mods.lua#L818-L838) [错误日志](../../../../raw/current/scripts/mods.lua#L153-L166) [记录并抛错](../../../../raw/current/scripts/mods.lua#L584-L598) [生成重试](../../../../raw/current/scripts/worldgen_main.lua#L418-L435)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖加载、查名与登记、地表任务及房间消费、地块校验和落点过滤的 Lua 分支，以及回调抛错与生成重试。
- 未覆盖引擎调用地块校验的具体时机、地形布点、实际地图落点与种子差异。
- 未运行游戏。示例日志为按 Lua 源码推导的预期，核对范围止于房间内容回调中的打印。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/api/worldgen/index|世界生成 API]]。
