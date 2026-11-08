---
title: 世界生成 API 索引
created: 2026-12-03
updated: 2026-12-12
type: index
tags: [overview]
---

# 世界生成 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/worldgen/add-room|AddRoom 注册世界生成房间]] | 在 `modworldgenmain.lua` 注册命名房间模板，由本轮选中的任务按名称引用后参与新世界的节点生成。 | AddRoom、添加世界生成房间、自定义地皮房间、房间注册了不生成、room_choices / active |
| [[reference/api/worldgen/add-task|AddTask 注册并修改世界生成任务]] | 在 `modworldgenmain.lua` 注册命名任务，由任务集选入，并用 `AddTaskPreInit` 修改主列表任务副本或用 `AddRoomPreInit` 修改取用的房间副本。 | AddTask、AddTaskPreInit、AddRoomPreInit、添加世界生成任务、修改任务房间、可选任务回调不触发 / active |
| [[reference/api/worldgen/add-task-set|AddTaskSet 注册并修改世界生成任务集]] | 在 `modworldgenmain.lua` 注册任务集，由本轮 `overrides.task_set` 选择，并在任务入列前按 ID 或对当前任务集修改副本。 | AddTaskSet、AddTaskSetPreInit、AddTaskSetPreInitAny、task_set、添加生物群落选项、修改世界生成任务集 / active |
| [[reference/api/worldgen/add-level|AddLevel 注册世界预设与生成回调]] | 在 `modworldgenmain.lua` 注册前端可选的世界预设，并在实际生成的任务入列前按关卡 ID 或通用回调修改 `Level`。 | AddLevel、AddLevelPreInit、AddLevelPreInitAny、自定义世界预设、世界预设不显示、修改关卡生成 / active |
| [[reference/api/worldgen/add-start-location|AddStartLocation 注册世界生成起点]] | 在 `modworldgenmain.lua` 注册并选择世界生成起点，为新世界的 `START` 节点指定房间和静态布局。 | AddStartLocation、添加世界起点、自定义出生点选项、start_location、start_setpeice、start_node / active |

查原版任务与房间如何选用、静态布局如何放置及场景脚本何时触发，见 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。

返回 [[index/reference/api/index|API]]。
