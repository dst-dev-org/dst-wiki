---
title: 界面 API 索引
created: 2026-12-03
updated: 2026-12-12
type: index
tags: [overview]
---

# 界面 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/ui/add-class-post-construct|AddClassPostConstruct 修改新建的界面实例]] | 在会新建目标界面的本地游戏进程登记构造 Hook，在原构造完成后修改实例，例如给暂停菜单的选项按钮加标记。 | AddClassPostConstruct、修改已有界面类、界面构造后修改实例、修改暂停菜单选项按钮、界面构造 Hook 没触发 / active |
| [[reference/api/ui/add-global-class-post-construct|AddGlobalClassPostConstruct 修改全局类的新实例]] | 加载模块后优先按游戏全局表中的精确键取值，只有读到 `nil` 才回退到模块返回值，在所选类的原构造结束后修改新实例。 | AddGlobalClassPostConstruct、修改全局界面类、全局类构造 Hook、修改暂停界面遮罩、全局类 Hook 没触发 / active |
| [[reference/api/ui/set-mod-hud-focus|SetModHUDFocus 为模组 HUD 控件申请玩法输入焦点]] | 在本地玩家 HUD 按模组及焦点 ID 申请和释放登记，让玩家控制器按 HUD 门禁处理玩法输入。 | SetModHUDFocus、HUD 焦点、模组面板阻止角色移动、HUD 控件关闭后无法移动 / active |

原版界面的调用与挂载见 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]] 和 [[index/reference/mechanisms/frontend/index|前端界面]]。

返回 [[index/reference/api/index|API]]。
