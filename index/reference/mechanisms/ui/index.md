---
title: 玩家 HUD 与界面交互
created: 2026-12-07
updated: 2026-12-12
type: index
tags: [overview]
---

# 玩家 HUD 与界面交互

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]] | 查制作栏、角色与宠物仪表、通知、全屏遮罩及装备显示的挂载与更新。 | 制作菜单、状态提示、HUD 遮罩 / index |
| [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]] | 查通用控件与输入、聊天与投票、玩家列表、图鉴、种植登记和换装等交互界面。 | 滚动列表、聊天队列、图鉴、衣柜 / index |
| [[reference/mechanisms/ui/health-badge-refresh|远端玩家自己的生命徽章怎样建立和刷新]] | 查远端威尔逊自己的生命徽章如何创建、首次读值和受伤刷新，何时显示数字或红闪，以及右上角布局与 HUD 缩放怎样作用到徽章。 | 生命徽章、扣血后 HUD 没更新、生命徽章不显示数字、HealthBadge、生命徽章位置、HUD 缩放、tr_scale_root / active |
| [[reference/mechanisms/ui/pause-options-button-input|游戏内暂停菜单的按钮输入与弹窗焦点归还]] | 查「设置」按钮如何经鼠标悬停或手柄导航获焦，何时执行回调，以及远端客户端取消断开联线后怎样恢复活动界面与按钮焦点。 | 暂停菜单设置按钮、暂停菜单选项按钮、鼠标能点击但手柄选不到、手柄选中按钮却无法确认、ImageButton、断开联线确认框、取消弹窗后焦点回到哪个按钮 / active |
| [[reference/mechanisms/ui/ghost-status-displays|玩家变鬼再复活时，状态面板怎样接续]] | 查非分屏威尔逊变鬼和复活时，状态控件怎样显隐、哪些玩家事件继续监听，以及原徽章怎样重读当前值。 | 变鬼后状态栏、复活后状态栏、复活后徽章刷新、StatusDisplays:SetGhostMode、isghostmodedirty / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
