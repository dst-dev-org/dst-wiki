---
title: AddTask 注册并修改世界生成任务
created: "2026-12-03"
updated: "2026-12-20"
type: api
summary: 在 modworldgenmain.lua 注册命名任务，由任务集选入，并用 AddTaskPreInit 修改主列表任务副本或用 AddRoomPreInit 修改取用的房间副本。
aliases: [AddTask, AddTaskPreInit, AddRoomPreInit, 添加世界生成任务, 修改任务房间, 可选任务回调不触发]
tags: [modding, worldgen]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - util.lua
  - worldgen_main.lua
  - map/task.lua
  - map/tasks.lua
  - map/level.lua
  - map/locations.lua
  - map/lockandkey.lua
  - map/rooms.lua
  - map/storygen.lua
  - map/forest_map.lua
  - map/tasksets/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/rooms/forest/terrain_grass.lua
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddTask 注册并修改世界生成任务

## 快速判断

- **优先使用**　用 `AddTask` 登记任务，再把名称加入本轮使用的[[reference/api/worldgen/add-task-set|任务集]]。修改主列表中已有任务的房间配方时，用 `AddTaskPreInit`。修改某个名字被取用时得到的房间副本，用 `AddRoomPreInit`。[登记任务](../../../../raw/current/scripts/modutil.lua#L266-L281) [模组包装器](../../../../raw/current/scripts/modutil.lua#L298-L301) [选入任务](../../../../raw/current/scripts/map/level.lua#L123-L149) [按名取房间](../../../../raw/current/scripts/map/storygen.lua#L98-L116)
- **重要副作用**　每次入列都会深复制 `Task` 对象。任务回调在主列表入列完毕后执行，可选任务随后入列。同名房间按每次实际取用重新复制，房间回调可能横跨任务。[任务入列与回调](../../../../raw/current/scripts/map/level.lua#L123-L149) [复制任务](../../../../raw/current/scripts/map/level.lua#L219-L227) [取房间和其他房间用途](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [入口和房间配方](../../../../raw/current/scripts/map/storygen.lua#L1238-L1282)
- **修改边界**　在 `modworldgenmain.lua` 安装定义和回调，随本轮生成所加载的模组执行。脚本环境、前端部分加载与已有存档边界见 [[reference/api/worldgen/add-room#关键流程|AddRoom 的环境与加载路径]]。[接口注入](../../../../raw/current/scripts/modutil.lua#L266-L281) [生成加载](../../../../raw/current/scripts/worldgen_main.lua#L136-L148) [脚本顺序](../../../../raw/current/scripts/mods.lua#L539-L545)

## 关键接口

| 接口或字段 | 用法与生效条件 |
|---|---|
| `AddTask(name, data)` | 用唯一的字符串名登记任务，无返回值。模组包装器调用 `AddModTask`，按原版及模组定义查重，重名走 `moderror` 并拒绝写入。查找任务逐项比较 `task.id == name`，大小写和空格须与登记时一致。登记表存放 `Task(name, data)`，由构造器逐字段取值，例如 `room_choices` 直接引用传入的子表。选入任务时才深复制该对象及嵌套数据。[公开包装器](../../../../raw/current/scripts/modutil.lua#L298-L301) [查名与登记](../../../../raw/current/scripts/map/tasks.lua#L28-L43) [重名分支](../../../../raw/current/scripts/map/tasks.lua#L62-L70) [构造字段](../../../../raw/current/scripts/map/task.lua#L1-L36) [入列复制](../../../../raw/current/scripts/map/level.lua#L219-L227) [深复制](../../../../raw/current/scripts/util.lua#L906-L922) |
| `AddTaskPreInit(taskname, fn)` | 按名追加 `fn(task)`。登记无返回值，实际执行时传入主列表里已经复制的任务对象。修改对象字段可传给后续消费者，回调返回值不参与生成。[登记](../../../../raw/current/scripts/modutil.lua#L266-L273) [执行](../../../../raw/current/scripts/map/level.lua#L43-L53) [入列顺序](../../../../raw/current/scripts/map/level.lua#L123-L149) |
| `AddRoomPreInit(roomname, fn)` | 按名追加 `fn(room)`。登记无返回值。`Story:GetRoom` 查到模板后先复制、写入 `room.name`、补默认 `type`，然后执行回调并返回修改过的副本。查不到时直接返回 `nil`。回调返回值不参与生成。`START` 节点按名取房间也走此方法，参见[[reference/api/worldgen/add-start-location#关键流程|起点房间的生成流程]]。[登记](../../../../raw/current/scripts/modutil.lua#L274-L281) [查名](../../../../raw/current/scripts/map/rooms.lua#L8-L16) [取房间及回调](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [起点房间](../../../../raw/current/scripts/map/storygen.lua#L942-L947) |
| `data.locks`、`data.keys_given`、`data.room_bg`、`data.colour` | 构造器保留作为表传入的锁和钥匙，标量包成表。地表默认布局按任务的锁与可用钥匙尝试连接。`room_bg` 给任务图的默认地块，`colour` 为任务图和引擎子图提供 `r`、`g`、`b`、`a`。[任务构造](../../../../raw/current/scripts/map/task.lua#L4-L27) [地表布局](../../../../raw/current/scripts/map/locations.lua#L2-L16) [按钥匙判断](../../../../raw/current/scripts/map/storygen.lua#L493-L542) [子图数据](../../../../raw/current/scripts/map/storygen.lua#L1285-L1289) |
| `data.room_choices` | 房间名对应请求数量，也可填返回数量的无参函数。正整数会逐份读取房间副本。房间回调可以修改进入节点的地块或内容，例如 `value` 和 `contents`。设置 `value` 时参阅[[reference/api/worldgen/add-room#关键接口|房间地块 ID 与实体落点条件]]。[配方消费](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [节点字段](../../../../raw/current/scripts/map/storygen.lua#L1318-L1337) |

## 关键流程

1. `Level:ChooseTasks` 应用任务集和关卡回调后，按 `tasks` 顺序查名并复制任务，找不到名称就断言。`ApplyModsToTasks` 此时对已经入列的副本执行 `TaskPreInit`。随后选入 `optionaltasks` 并给合并后的列表处理资源替换。仅从 `optionaltasks` 入列的那份任务副本会跳过这轮 `TaskPreInit`。[任务集与关卡回调](../../../../raw/current/scripts/map/level.lua#L89-L127) [可选任务与后续处理](../../../../raw/current/scripts/map/level.lua#L129-L149) [查找失败](../../../../raw/current/scripts/map/level.lua#L219-L227)
2. 普通世界生成把选出的任务列表交给 `forest_map.Generate`。`Story` 按任务 ID 归组，未设置 `region_id` 的任务进入 `mainland`，实际生成地形时逐个调用 `GenerateNodesFromTask`。其中 `entrance_room` 和 `room_choices` 都通过 `Story:GetRoom`，房间回调先于本次 `contents.fn` 与节点创建。其他同名取用也可触发回调，例如作为背景读取的房间。[传入生成](../../../../raw/current/scripts/worldgen_main.lua#L402-L422) [构造生成图](../../../../raw/current/scripts/map/forest_map.lua#L503-L509) [任务归组](../../../../raw/current/scripts/map/storygen.lua#L54-L69) [地形生成](../../../../raw/current/scripts/map/storygen.lua#L849-L875) [背景取用](../../../../raw/current/scripts/map/storygen.lua#L984-L993) [入口和房间配方](../../../../raw/current/scripts/map/storygen.lua#L1238-L1282) [建节点](../../../../raw/current/scripts/map/storygen.lua#L1347-L1350)
3. 两种回调都在消费时由 `ModManager:GetPostInitFns` 收集，按当前 `enabledmods` 顺序、再按各模组的登记顺序执行。登记只追加回调，多个回调依次看到此前对同一副本的修改。[收集顺序](../../../../raw/current/scripts/mods.lua#L818-L838) [登记列表](../../../../raw/current/scripts/modutil.lua#L266-L281) [执行任务回调](../../../../raw/current/scripts/map/level.lua#L43-L53) [执行房间回调](../../../../raw/current/scripts/map/storygen.lua#L98-L116)

   **回调出错。** 任务、任务集、关卡和房间的 PreInit 都经 `GetPostInitFns` 包装。`runmodfn` 用 `xpcall` 捕获回调错误，打印 `error calling`、回调类型和模组名以及堆栈。按名回调的类型后还带本次查找键，例如 `TaskPreInit: <任务名>`。随后记录失败模组，实际生成中 `DisplayBadMods` 从失败记录抛出错误，立即中断当前生成。抛错前已写入副本的字段和已打印的日志不会由包装器撤销。任务、任务集和关卡回调在地图尝试循环前执行。房间回调虽在地图尝试中，错误会直接向外抛出，地图重试分支只处理 `forest_map.Generate` 正常返回 `nil` 的情况。[回调包装与日志](../../../../raw/current/scripts/mods.lua#L153-L166) [包装时加入类型和键](../../../../raw/current/scripts/mods.lua#L818-L838) [记录失败与生成端抛错](../../../../raw/current/scripts/mods.lua#L584-L598) [选择任务及回调](../../../../raw/current/scripts/map/level.lua#L89-L127) [房间取用](../../../../raw/current/scripts/map/storygen.lua#L98-L116) [生成图](../../../../raw/current/scripts/map/forest_map.lua#L503-L509) [地图尝试循环](../../../../raw/current/scripts/worldgen_main.lua#L402-L435)

## 典型接入

### 给默认地表主列表增加任务并修改其房间

在已启用的测试模组根目录放入下面的 `modworldgenmain.lua`。`modinfo.lua` 可沿用[[cookbook/mod-starter#最小-demo|模组起步文件]]。使用地表 `task_set = "default"` 新建世界。任务和房间名取自 `modname`，示例使用原版森林地块和 `BGGrass` 背景，无新增 Prefab 或美术资源。锁 `ONLYTIER1` 可用原版 `Make a pick` 提供的 `TIER1` 钥匙。新任务加入 `tasks`，然后其任务副本上的房间请求数由一间改为两间。[模组环境](../../../../raw/current/scripts/mods.lua#L263-L291) [默认任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L11) [原版任务与钥匙](../../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L8-L20) [锁与钥匙映射](../../../../raw/current/scripts/map/lockandkey.lua#L259-L262) [原版背景](../../../../raw/current/scripts/map/rooms/forest/terrain_grass.lua#L28-L36)

```lua
local task_name = modname .. "_ForestTask"
local room_name = modname .. "_ForestTaskRoom"

AddRoom(room_name, {
    colour = { r = 0.25, g = 0.55, b = 0.30, a = 0.50 },
    value = WORLD_TILES.FOREST,
    contents = {},
})

AddTask(task_name, {
    locks = { LOCKS.ONLYTIER1 },
    keys_given = {},
    room_choices = { [room_name] = 1 },
    room_bg = WORLD_TILES.GRASS,
    background_room = "BGGrass",
    colour = { r = 0.25, g = 0.55, b = 0.30, a = 1 },
})

AddTaskSetPreInit("default", function(taskset)
    table.insert(taskset.tasks, task_name)
end)

AddTaskPreInit(task_name, function(task)
    task.room_choices[room_name] = 2
    print("[Task demo] Selected " .. task.id)
end)

AddRoomPreInit(room_name, function(room)
    room.contents.fn = function(copy)
        print("[Task demo] Preparing " .. copy.name)
    end
end)
```

在单模组测试中，先在生成日志核对 `[Task demo] Selected ` 加任务名，再核对每次走到该任务的房间配方时两条 `[Task demo] Preparing ` 加房间名。预期日志缺失时先查 `error calling` 及堆栈，再核对本轮 `task_set`、主任务名、`room_choices` 的正数量引用及生成推进到的步骤。房间日志发生在节点创建和地图提交前，地图生成重试可能重复打印。撤销时移除这段代码，再新建测试世界。[任务集回调](../../../../raw/current/scripts/map/level.lua#L89-L104) [任务回调](../../../../raw/current/scripts/map/level.lua#L43-L53) [房间处理与建图](../../../../raw/current/scripts/map/storygen.lua#L1262-L1282) [地图提交](../../../../raw/current/scripts/map/forest_map.lua#L530-L537) [生成重试](../../../../raw/current/scripts/worldgen_main.lua#L402-L435)

## 常见陷阱与限制

- **可选任务选中了却没有任务回调**　`optionaltasks` 只负责随后入列。可以在定义任务时提供房间配方，或用任务集／关卡回调在入列前把需要任务回调的名称放入主列表，并从可选列表移除该名称，避免重复选入。需要改单个房间模板的取用效果时，房间回调仍随实际取用执行。[入列与回调顺序](../../../../raw/current/scripts/map/level.lua#L112-L149) [按 ID 归组](../../../../raw/current/scripts/map/storygen.lua#L54-L69) [房间回调](../../../../raw/current/scripts/map/storygen.lua#L98-L116)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖任务登记、主列表与可选入列、房间副本回调和示例的日志接线。
- 未覆盖种子差异、引擎地形布点及最终地图落点。
- 未运行游戏。日志次数按示例保留的房间配方和 Lua 消费分支推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/worldgen/index|世界生成 API]]。
