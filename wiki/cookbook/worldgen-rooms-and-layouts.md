---
title: 世界生成房间、静态布局与预设修改
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 给默认地表主任务加一间草地房，在房间副本请求一组方形燧石布局，并按需调整本轮开局预设。
aliases: [世界生成房间, 静态布局注入, 修改开局预设, 任务集兼容, 房间有日志却没有物品, worldgen-rooms-and-layouts]
tags: [cookbook, worldgen, modding, data]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - strict.lua
  - worldgen_main.lua
  - gamelogic.lua
  - prefabs/world.lua
  - prefabs/flint.lua
  - languages/chinese_s.po
  - tiledefs.lua
  - prefabswaps.lua
  - map/locations.lua
  - map/startlocations.lua
  - map/level.lua
  - map/tasksets.lua
  - map/tasksets/forest.lua
  - map/tasks/dst_tasks_forestworld.lua
  - map/rooms.lua
  - map/storygen.lua
  - map/network.lua
  - map/graphnode.lua
  - map/layouts.lua
  - map/static_layout.lua
  - map/object_layout.lua
  - map/forest_map.lua
reliability: verified
validation: source-reviewed
status: active
---

# 世界生成房间、静态布局与预设修改

## 适用条件

想在新地图的一片草地上放四枚排成正方形的燧石，先决定区域归哪个任务，再给任务加房间，最后让房间请求布局。本例只接默认地表任务集的主任务 `Make a pick`。它也是原版默认有效起点任务，但玩家的 `START` 节点另建，不能据此承诺燧石就在出生点旁。[任务集与起点候选](../../raw/current/scripts/map/tasksets/forest.lua#L2-L39) [起点选取](../../raw/current/scripts/map/storygen.lua#L922-L947)

在世界启用的测试模组里操作，沿用 [[cookbook/mod-starter#最小-demo|起步页的模组元信息]]。新建测试世界时保留默认地表、默认起点和默认燧石数量。已有世界文件走加载分支，单靠这些登记不会给旧地图补房间。[加载与生成分支](../../raw/current/scripts/gamelogic.lua#L1103-L1114) [地表与洞穴默认项](../../raw/current/scripts/map/locations.lua#L2-L33)

## 最小 demo

### 写一个只有四个物件的布局

保存为 `scripts/map/static_layouts/my_mod_flint_square.lua`。这是供生成器读取的精简 Lua 数据，直接用原版 [燧石](../../raw/current/scripts/languages/chinese_s.po#L345640-L345642)（[flint](../../raw/current/scripts/prefabs/flint.lua#L66)），无需新增图集、动画或运行时 Prefab。替换 `my_mod_` 时同步改文件名、下文的模块路径、房间名和布局键。

```lua
return {
    width = 4, height = 4, tilewidth = 64, tileheight = 64,
    layers = {
        {
            type = "tilelayer", name = "BG_TILES", width = 4, height = 4,
            data = {
                0, 0, 0, 0,
                0, 0, 0, 0,
                0, 0, 0, 0,
                0, 0, 0, 0,
            },
        },
        {
            type = "objectgroup", name = "FG_OBJECTS",
            objects = {
                { type = "flint", x =  56, y =  56, width = 16, height = 16 },
                { type = "flint", x = 184, y =  56, width = 16, height = 16 },
                { type = "flint", x =  56, y = 184, width = 16, height = 16 },
                { type = "flint", x = 184, y = 184, width = 16, height = 16 },
            },
        },
    },
}
```

`StaticLayout.Get` 以 `ceil(64 / tilewidth)` 为采样步长。这里步长为 1，背景提供 4×4 的预留范围，全零表示不指定替换地皮。对象取矩形中心，第一枚横向偏移为 `(56 + 16 / 2) / 64 - 4 / 2 = -1`，第二枚为 `+1`。纵向同理。用这个差值检查间距，比按原图左上角找第一枚可靠。默认还可能交换轴、翻转方向。[网格与对象转换](../../raw/current/scripts/map/static_layout.lua#L40-L91) [变换与方阵](../../raw/current/scripts/map/object_layout.lua#L324-L371) [零值与预留](../../raw/current/scripts/map/object_layout.lua#L397-L416)

### 把布局接入本轮地表

以下全部放在模组根目录的 `modworldgenmain.lua`。前端也可能加载这个文件。此例不新增菜单选项，用 `GLOBAL.WORLDGEN_MAIN` 限定实际生成。生成入口置该标记为 1 并用 `LoadMods(true)` 加载，跳过 `modmain.lua`。模组环境已提供 `require`、`type`、`print`、`WORLD_TILES` 和以下登记函数，无需等待运行时的全局读取代理。[入口标记与加载器](../../raw/current/scripts/worldgen_main.lua#L24-L51) [生成加载](../../raw/current/scripts/worldgen_main.lua#L136-L148) [全局声明](../../raw/current/scripts/strict.lua#L21-L32) [模组环境](../../raw/current/scripts/mods.lua#L263-L292) [前端加载](../../raw/current/scripts/mods.lua#L397-L406) [搜索路径与入口顺序](../../raw/current/scripts/mods.lua#L526-L545)

```lua
if GLOBAL.WORLDGEN_MAIN ~= 1 then
    return
end

local room_name = "my_mod_flint_meadow"
local layout_name = "my_mod_flint_square"
local use_plus = false -- 需要同时试验开局变化时改成 true
local enabled = false
local own_layout

if require("map/rooms").GetRoomByName(room_name) ~= nil then
    print("[my_mod_flint] room name conflict")
    return
end

AddRoom(room_name, {
    colour = { r = 0.4, g = 0.8, b = 0.4, a = 0.5 },
    value = WORLD_TILES.GRASS,
    contents = {},
})

AddLevelPreInitAny(function(level)
    local opts = level.overrides
    enabled = level.location == "forest" and opts.task_set == "default"
    if not enabled then
        return
    end
    local layouts = require("map/layouts").Layouts
    if layouts[layout_name] ~= nil and layouts[layout_name] ~= own_layout then
        enabled = false
        print("[my_mod_flint] layout name conflict")
        return
    end
    local StaticLayout = require("map/static_layout")
    own_layout = StaticLayout.Get("map/static_layouts/my_mod_flint_square")
    layouts[layout_name] = own_layout
    if use_plus and opts.start_location == "default" then
        opts.start_location = "plus"
    end
    print("[my_mod_flint] level", level.id, opts.start_location)
end)

AddTaskPreInit("Make a pick", function(task)
    local choices = task.room_choices
    if enabled and type(choices) == "table" and choices[room_name] == nil then
        choices[room_name] = 1
        print("[my_mod_flint] task", task.id)
    end
end)

AddRoomPreInit(room_name, function(room)
    if not enabled or room.value ~= WORLD_TILES.GRASS
        or require("map/layouts").Layouts[layout_name] ~= own_layout then
        return
    end
    local contents = room.contents
    if type(contents) ~= "table" then
        return
    end
    if contents.countstaticlayouts == nil then
        contents.countstaticlayouts = {}
    end
    local counts = contents.countstaticlayouts
    if type(counts) == "table" and counts[layout_name] == nil then
        counts[layout_name] = 1
        print("[my_mod_flint] room", room.name)
    end
end)
```

### 沿生成日志追到落点

1. **看 `level`**。先按 `overrides.task_set` 取任务集副本，执行任务集回调，将字段写入关卡，再执行指定 ID 和通用关卡回调。此时已经选过资源替换，`StaticLayout.Get` 解析对象时会过滤未启用的类型并解析代理名。[未启用类型](../../raw/current/scripts/prefabswaps.lua#L223-L237) [代理名解析](../../raw/current/scripts/prefabswaps.lua#L91-L93) 房间名和布局键分别登记，`countstaticlayouts` 要填布局键，不能填模块路径。[关卡回调登记](../../raw/current/scripts/modutil.lua#L237-L249) [生成顺序](../../raw/current/scripts/worldgen_main.lua#L386-L406) [任务集副本](../../raw/current/scripts/map/tasksets.lua#L9-L16) [关卡消费](../../raw/current/scripts/map/level.lua#L89-L127) [解析入口](../../raw/current/scripts/map/static_layout.lua#L120-L126) [布局表](../../raw/current/scripts/map/layouts.lua#L1395)
2. **看 `task`**。主列表按名称查任务并深复制，回调拿到这份副本。给 `room_choices` 增一个键，可以保留原版按函数决定数量的其他房间。可选列表随后才入列，只从该列表选中的任务副本不会走这轮任务回调。[登记任务与房间回调](../../raw/current/scripts/modutil.lua#L266-L281) [原配方](../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L8-L20) [复制](../../raw/current/scripts/map/level.lua#L219-L227) [传参](../../raw/current/scripts/map/level.lua#L43-L53) [主列表与可选列表](../../raw/current/scripts/map/level.lua#L123-L149)
3. **看 `room`**。房间先按名登记。每次取用都复制模板、补名字和默认类型，再执行回调。此时只有房间副本，任务名稍后才写入房间。若改用原版公共房间名，其他任务取同名房间也可能受影响。这里用独立房间控制范围。[登记入口](../../raw/current/scripts/modutil.lua#L302-L305) [查名与去重](../../raw/current/scripts/map/rooms.lua#L8-L37) [复制与传参](../../raw/current/scripts/map/storygen.lua#L98-L116) [房间数量](../../raw/current/scripts/map/storygen.lua#L1262-L1282) [任务名与节点内容](../../raw/current/scripts/map/storygen.lua#L1311-L1330)
4. **查实际地图**。地图提交后，生成器逐节点处理布局。这里的两个 1 分别请求一间房和该房一次布局转换。转换按键复制定义，经 `ReserveSpace` 找位置。若横坐标为 `nil`，查 `Could not find a spot for` 和布局键。即使找到位置，落到非陆地的单个物件也会被跳过。[地图提交](../../raw/current/scripts/map/forest_map.lua#L530-L537) [转换入口](../../raw/current/scripts/map/forest_map.lua#L850-L854) [遍历节点](../../raw/current/scripts/map/network.lua#L681-L686) [按量转换与陆地检查](../../raw/current/scripts/map/graphnode.lua#L238-L271) [查表](../../raw/current/scripts/map/object_layout.lua#L142-L162) [放置与失败日志](../../raw/current/scripts/map/object_layout.lua#L445-L485)

## 按需求扩展

- **同时换开局**。把 `use_plus` 改为 `true`，只将当前显式为 `default` 的起点改成 `plus`。生成器随后读取 `start_location`，使用 `DefaultPlusStart` 并从候选起点房间中抽选。改这个字段影响本轮生成。若想在菜单提供新预设，另按 [[reference/api/worldgen/add-level#选择地表预设并核对两个关卡回调|预设登记与选择]] 在前端也能执行的位置登记。[起点定义](../../raw/current/scripts/map/startlocations.lua#L94-L106) [生成读取](../../raw/current/scripts/map/forest_map.lua#L402-L423)
- **换任务集或分片**。通用关卡回调里改 `task_set` 已赶不上本轮查表。先在生成输入中选好任务集，再核对主列表的精确任务名。洞穴默认是 `cave_default`，不能只去掉 `forest` 判断。核对 [[reference/api/worldgen/add-task-set#关键流程|任务集选择]] 和 [[reference/mechanisms/worldgen/terrain-presets#哪些任务进入原版地图|原版任务入选范围]]。生成器先打印 `level_data` 并把初始位置存入 `prefab`，关卡回调收到的 `level.location` 则可能已被任务集同名字段覆盖。排查时在给 `enabled` 赋值前临时加上 `print(level.location, opts.task_set)`，对照生成输入，查完删除。示例原有的 `level` 日志在筛选后才打印关卡 ID 和起点。[输入与位置缓存](../../raw/current/scripts/worldgen_main.lua#L381-L394) [任务集字段覆盖与回调](../../raw/current/scripts/map/level.lua#L108-L121)
- **换地形或物件**。房间的 `value` 传给地形节点，示例使用陆地 `WORLD_TILES.GRASS`。改地皮时同步修改房间回调里的条件。背景层的非零数字索引 `ground_types`，不能直接拿房间地皮 ID 填。改物件时替换对象的 `type`，检查 [[reference/mechanisms/worldgen/layouts-starts#从网格到生成记录|布局采样与对象属性]]。[草地登记](../../raw/current/scripts/tiledefs.lua#L619-L625) [地形节点](../../raw/current/scripts/map/network.lua#L441-L446) [布局地皮表](../../raw/current/scripts/map/static_layout.lua#L27-L38)

## 边界与验证

- **环境与撤销**。实际生成沙箱没有可用的运行时 `TheWorld`。运行时世界实体在世界 Prefab 构造时才赋给该全局。这里写入的是地图生成数据，不挂玩家监听或周期任务。撤销时移除本例入口和布局文件，重启并另建测试世界。删除布局键无法撤回已经写入存档的实体。[运行时世界构造](../../raw/current/scripts/prefabs/world.lua#L418-L431) [生成记录](../../raw/current/scripts/map/graphnode.lua#L188-L233) [写入地图](../../raw/current/scripts/map/forest_map.lua#L986-L991)
- **多模组与重试**。同类回调按启用模组及各自登记顺序收集。入口查重只覆盖当时的房间和主布局表，后续同名写入、其他布局表及同路径模块仍需排查。单次生成中选任务在地图尝试循环前，地图返回 `nil` 后重试可能重复打印 `room`。回调报错时先查 `error calling` 和堆栈，生成端会抛错。[回调顺序](../../raw/current/scripts/mods.lua#L818-L837) [错误包装](../../raw/current/scripts/mods.lua#L153-L166) [生成端报错](../../raw/current/scripts/mods.lua#L590-L598) [尝试循环](../../raw/current/scripts/worldgen_main.lua#L402-L435)
- **待执行验收**。用默认地表新档依次核对三类日志与四枚燧石的相对位置，再用洞穴或其他任务集确认无本例的三类日志。另测 `use_plus` 与非默认起点，确认没有覆盖已选的其他起点。最后用 `flint = "never"` 做反例，布局请求仍可出现，燧石在后续总量过滤时会被清掉。[数量倍率](../../raw/current/scripts/map/forest_map.lua#L86-L93) [燧石映射](../../raw/current/scripts/map/forest_map.lua#L208) [选项转换](../../raw/current/scripts/map/forest_map.lua#L297-L304) [总量过滤](../../raw/current/scripts/map/forest_map.lua#L914-L929)

已按 Steam buildid 26797476 核验加载、关卡与任务选择、房间副本、静态布局转换和生成记录过滤。未覆盖引擎预留算法、种子差异和实际多模组组合，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
