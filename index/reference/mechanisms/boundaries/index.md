---
title: 非玩法与源码边界
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 非玩法与源码边界

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/boundaries/platform-feedback|平台专用界面、试玩与反馈入口]] | 按平台和调用方区分 PS4 主屏、Rail 提示、试玩计时与促销，定位片尾字幕、邮件订阅及新旧反馈界面的实际入口。 | PS4 主菜单、PC 分屏、健康警告、试玩到期、DemoTimer、片尾字幕、邮件订阅、FeedbackScreen、BugReportScreen / active |
| [[reference/mechanisms/boundaries/account-items|账号物品、商城、交易小店与开箱]] | 查珍宝柜、商城、交易小店与宝库的实际入口，区分本地预览、拆散请求与账号拥有权。 | 珍宝柜、交易小店、宝库、皮肤拆散、皮肤拆解、账号物品、MTX、ItemExplorer、BarterQueue、TradeScreen、Klump / active |
| [[reference/mechanisms/boundaries/festivals-minigames|熔炉、暴食活动界面与交易小店小游戏]] | 区分节日历史查询、活动模式 HUD 与大厅 WXP 结算，定位交易小店的五个小游戏屏及上报条件。 | 熔炉成就、暴食食谱书、WXP、EventAchievements、交易小店小游戏、CrowGameScreen、CrowKidGameScreen、RedbirdGameScreen、SnowbirdGameScreen、KitcoonGameScreen / active |
| [[reference/mechanisms/boundaries/build-overrides|构建工具、全局覆盖、主题乐谱与编译字节码]] | 查翻译模板与台词检查工具的输出、启动加载的覆盖文件、控制台乐谱的使用条件及 Lua 字节码的取证范围。 | POT 生成、台词缺项、generate_worldgenoverride、globalvariableoverrides、c_guitartab、c_shellsfromtable、xbnyn / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
