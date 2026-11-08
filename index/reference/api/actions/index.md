---
title: 交互动作 API 索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# 交互动作 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/actions/add-component-action|AddComponentAction 组件动作候选收集]] | 在 `modmain.lua` 按交互场景和宿主组件登记动作候选，核对回调参数、客户端可见性和主模拟执行条件。 | AddComponentAction、给对象提供新的交互动作、给对象添加交互动作候选、自定义右键动作不出现、客户端与主机动作候选不同 / active |
| [[reference/api/actions/add-action|AddAction 自定义动作定义]] | 在 `modmain.lua` 定义自定义交互动作，核对登记编号、主模拟执行与客户端预测，排查有提示却不执行的动作。 | AddAction、定义自定义动作、自定义动作不执行、自定义动作有提示却没反应、自定义动作编号、动作被原版抢先 / active |
| [[reference/api/actions/add-stategraph-action-handler|AddStategraphActionHandler 把动作接入状态图]] | 在 `modmain.lua` 按图名登记动作处理器，核对玩家主模拟的状态执行和远程客户端的动作预测。 | AddStategraphActionHandler、把自定义动作接入玩家状态图、SGwilson、SGwilson_client、自定义动作没有预测动画、自定义动作出现但不执行 / active |
| [[reference/api/actions/add-stategraph-definition-hooks|状态图定义 Hook 与状态、事件扩展]] | 在 `modmain.lua` 改写已有状态图定义、接入新状态与图级事件，核对覆盖、派发顺序和实际生效端。 | AddStategraphPostInit、AddStategraphState、AddStategraphEvent、给已有状态图加状态、修改共享状态图定义、状态图事件没触发、状态进不去 / active |

返回 [[index/reference/api/index|API]]。
