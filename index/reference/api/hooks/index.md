---
title: Hook API 索引
created: 2026-12-02
updated: 2026-12-03
type: index
tags: [overview]
---

# Hook API 索引

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/hooks/add-prefab-post-init|AddPrefabPostInit]] | 在 `modmain.lua` 为指定注册名追加实例回调，按工厂返回时机与主模拟门禁修改组件，核对登记键、缓存刷新时机和两种名字的命中条件。 | 指定预制物生成后执行、修改原版实体初始化、Prefab 实例后初始化 / active |
| [[reference/api/hooks/add-prefab-player-post-init|AddPrefabPostInitAny 与 AddPlayerPostInit]] | 在 `modmain.lua` 按实例特征接入多种 Prefab，或按 `player` 标签接入玩家，判断筛选开销、晚登记时机和所在分片的生效范围。 | 批量修改多种预制物、修改所有玩家初始化、玩家生成后执行、Any Hook 晚登记 / active |
| [[reference/api/hooks/add-component-post-init|AddComponentPostInit]] | 在 `modmain.lua` 按组件名修改各宿主新挂载的实例，判断组件与宿主参数、Prefab 后续配置和动作登记的先后。 | 修改已有组件的实例、组件后初始化、组件挂载后执行 / active |
| [[reference/api/hooks/add-brain-post-init|AddBrainPostInit]] | 在 `modmain.lua` 按 Brain 模块名向类登记回调，在实例启动后调整行为树，区分休眠重建、停止重启与解除暂停。 | 扩展原版生物的决策逻辑、修改原版生物行为树、Brain 实例启动后接入 / active |

启动检查与世界加载阶段的回调见 [[reference/api/loading/add-game-sim-post-init|AddGamePostInit 与 AddSimPostInit]]。

返回 [[index/reference/api/index|API]]。
