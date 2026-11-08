---
title: 模组加载与初始化索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# 模组加载与初始化

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/loading/modimport|modimport 拆分模组入口脚本]] | 按模组根路径在当前模组环境中执行子文件。对照普通 `require` 的搜索路径与执行环境，区分 modmain、实际世界生成和前端的加载边界。 | 拆分 modmain、导入文件路径、导入子脚本读取局部变量、前端部分加载、MODROOT、env、GLOBAL / active |
| [[reference/api/loading/add-game-sim-post-init|AddGamePostInit 与 AddSimPostInit 初始化时机]] | 区分通过启用检查后的无参启动回调，以及世界填充后、`TheWorld:PostInit()` 前的回调。后者在错误界面检查通过时按启用列表派发，涵盖进入 `DoInitGame` 的客户端地图加载路径。 | AddGamePostInit、AddSimPostInit、GamePostInit、SimPostInit、模组初始化时机、开服初始化、读档后访问世界 / active |

返回 [[index/reference/api/index|API]]。
