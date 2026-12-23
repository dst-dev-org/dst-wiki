---
title: "世界出生点（spawnpoint_master、spawnpoint_multiplayer）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪非联网出生点从世界布局、读档实例化到 ms_registerspawnpoint 登记，核对固定与分散出场、资源再生和流浪商人如何读取点位。"
aliases: ["spawnpoint_master", "spawnpoint_multiplayer", "世界出生点", "固定出生点", "分散出生点", "ms_registerspawnpoint"]
tags: [prefab, worldgen, event, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spawnpoint_multiplayer.lua", "prefabs/world.lua", "prefabs/forest.lua", "prefabs/cave.lua", "components/playerspawner.lua", "components/forestresourcespawner.lua", "components/wanderingtraderspawner.lua", "map/startlocations.lua", "map/storygen.lua", "map/layouts.lua", "map/static_layouts/default_start.lua", "map/static_layouts/cave_exit.lua", "map/forest_map.lua", "gamelogic.lua", "mainfunctions.lua", "networking.lua", "worldsettings_overrides.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 世界出生点（spawnpoint_master、spawnpoint_multiplayer）

## 快速判断

- 职责与适用：两个内部点位标记共用工厂，携带 `Transform` 并在构造阶段将自身发送给 `TheWorld` 的 `ms_registerspawnpoint`。两者均属非联网实体，名称按注册名检索。`spawnpoint_master` 的 `master` 是固定出生模式的候选首选标志。[构造与注册](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L1-L27) [固定出生选点](../../../raw/current/scripts/components/playerspawner.lua#L44-L78)
- 优先入口：查布点看静态布局与世界实体记录，查新角色的出生位置看[[reference/components/playerspawner#关键接口|playerspawner]]。出生点实体在 `SpawnSaveRecord` 设置 `Transform` 坐标之前已发出登记事件，原版消费者先保存实体引用，实际使用时读取位置。[布局点](../../../raw/current/scripts/map/static_layouts/default_start.lua#L109) [读记录顺序](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [保存引用](../../../raw/current/scripts/components/playerspawner.lua#L178-L188) [实际读取](../../../raw/current/scripts/components/playerspawner.lua#L71-L78)
- 重要副作用：同一事件还可登记基础资源再生或流浪商人的锚点。已挂对应组件的世界会收到原版工厂发出的事件，目标世界上的消费者决定用途。[再生监听](../../../raw/current/scripts/components/forestresourcespawner.lua#L169-L170) [商人监听](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L79-L95)

## 注册与构造

| 注册名 | 工厂与用途 | 示例布点与证据 |
|---|---|---|
| `spawnpoint_master` | `master_fn` → `common_fn(true)`，设置 `inst.master = true` 后登记。第一个被 `playerspawner` 接受的显式主点可成为固定出生用的 `_masterpt`。 | `DefaultStart` 布局写入此注册名。[工厂与注册](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L9-L27) [布局记录](../../../raw/current/scripts/map/static_layouts/default_start.lua#L109-L115) [主点选择](../../../raw/current/scripts/components/playerspawner.lua#L178-L188) |
| `spawnpoint_multiplayer` | `multiplayer_fn` → `common_fn(false)`，`inst.master` 取 `nil`，以同样事件登记为普通点。 | `cave_exit` 静态布局含这种标记。[工厂与注册](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L9-L26) [布局记录](../../../raw/current/scripts/map/static_layouts/cave_exit.lua#L73-L79) |

## 布点、载入与出场

1. 原版起始位置配置指定 `start_setpeice`，故事生成器将其写进起始节点的 `countstaticlayouts`。例如地表默认起点引用 `DefaultStart`，其静态布局含 `spawnpoint_master`。地图生成将实体记录赋给 `save.ents`，运行时 `PopulateWorld` 恢复每条记录的 Prefab 名并调用 `SpawnSaveRecord`。世界工厂已在主模拟初始化阶段安装 `playerspawner`。[起点定义](../../../raw/current/scripts/map/startlocations.lua#L95-L98) [故事写入](../../../raw/current/scripts/map/storygen.lua#L654-L656) [布局解析](../../../raw/current/scripts/map/layouts.lua#L381-L388) [地图记录](../../../raw/current/scripts/map/forest_map.lua#L986) [主模拟分界](../../../raw/current/scripts/prefabs/world.lua#L568-L574) [挂载](../../../raw/current/scripts/prefabs/world.lua#L589) [实体批次](../../../raw/current/scripts/gamelogic.lua#L613-L620)
2. 工厂加 `Transform` 和 `CLASSIFIED` 标签，写 `master` 后将实体作为事件数据提交。`playerspawner` 去重后将点放入 `_openpts`，并监听该点的 `onremove`。实体移除时回调以该点为来源执行，清空相同的主点引用并从开用两表移除。点在构造及恢复时重新登记，`master` 由注册工厂恢复。[构造](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L1-L27) [登记和反登记](../../../raw/current/scripts/components/playerspawner.lua#L168-L188) [事件来源](../../../raw/current/scripts/entityscript.lua#L1214-L1228) [回调签名](../../../raw/current/scripts/entityscript.lua#L1324-L1326) [移除事件](../../../raw/current/scripts/entityscript.lua#L1738-L1753)
3. 世界设置 `spawnmode` 将 `default` 处理为 `fixed`，再发出 `ms_setspawnmode`，由组件监听并写入模式。`fixed` 复用 `_masterpt`，没有主点时取当前第一可用点并将其记为主点。`scatter` 从 `_openpts` 按原版随机索引抽取，移入 `_usedpts`，耗尽再交换两表，主点也可以参与。无开放点时返回 `(0, 0, 0)`，选到点则读取其世界 `x, z` 并返回 `y = 0`。[事件推送](../../../raw/current/scripts/worldsettings_overrides.lua#L4199-L4203) [组件监听](../../../raw/current/scripts/components/playerspawner.lua#L214) [模式写入](../../../raw/current/scripts/components/playerspawner.lua#L159-L165) [选点与回退](../../../raw/current/scripts/components/playerspawner.lua#L44-L78) [变动登记](../../../raw/current/scripts/components/playerspawner.lua#L178-L188)
4. 服务端新角色回调有玩家实体时进入 `SpawnAtNextLocation`，后者把所选坐标交给 `SpawnAtLocation` 处理。现有玩家的会话恢复从存档位置取得坐标后直接调 `SpawnAtLocation`；其迁移逻辑另见组件页。[新角色入口](../../../raw/current/scripts/networking.lua#L249-L252) [选点调用](../../../raw/current/scripts/networking.lua#L269-L270) [落点交接](../../../raw/current/scripts/components/playerspawner.lua#L232-L245) [恢复入口](../../../raw/current/scripts/mainfunctions.lua#L2128-L2141)

## 关联机制导航

| 消费者 | 从出生点读取什么 | 证据 |
|---|---|---|
| [[reference/components/playerspawner]] | 主模拟的世界组件，读 `master` 决定固定点候选，实际生成时读 `Transform`。组件另用独立的 `ms_registermigrationportal` 事件建迁移门户表。 | [主模拟限制](../../../raw/current/scripts/components/playerspawner.lua#L5-L7) [出生点与迁移门户](../../../raw/current/scripts/components/playerspawner.lua#L178-L216) |
| [[reference/components/forestresourcespawner]] | 地表与洞穴该组件将两个变体放进同一登记表，定期读取点位作为再生锚点，移除时注销。 | [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L668) [洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L537) [读坐标](../../../raw/current/scripts/components/forestresourcespawner.lua#L110-L115) [登记与清理](../../../raw/current/scripts/components/forestresourcespawner.lua#L138-L151) |
| [[reference/components/wanderingtraderspawner]] | 地表该组件按 `master` 分两组，尝试生成商人时优先从普通点随机取一个，无普通点时才从主点组取。两组均作移除注销。 | [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L740) [取点顺序](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L26-L43) [登记与清理](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L72-L95) |

## 常见陷阱与限制

- 手工生成点位时，工厂的事件早于调用方设置坐标。原版监听器保存实体，依赖准确坐标的同步监听器应安排在坐标设置之后读取。`playerspawner` 对实体引用去重，重复发送同一引用不会重新判定主点。[工厂发事件](../../../raw/current/scripts/prefabs/spawnpoint_multiplayer.lua#L9-L15) [赋坐标的时序](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [去重与点位读取](../../../raw/current/scripts/components/playerspawner.lua#L77-L78) [登记规则](../../../raw/current/scripts/components/playerspawner.lua#L178-L188)
- 地图生成尾部起点检查另有判据，当前列了 `spawnpoint_multiplayer`、`multiplayer_portal`、`quagmire_portal` 和 `lavaarena_portal`。只写 `spawnpoint_master` 不满足该检查。[世界生成检查](../../../raw/current/scripts/map/forest_map.lua#L1017-L1026)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核对两注册、布点示例、载入先后、主点选择和三类消费者。
- 未覆盖：全部地表与洞穴布点、事件活动的全部布局、角色公共控制／预测／技能树与跨分片恢复细节。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
