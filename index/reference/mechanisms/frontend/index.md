---
title: 前端界面
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 前端界面

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/frontend/mods-browser|模组浏览、排序与启停]] | 区分主菜单与开服入口的列表筛选、服务器行只读样式、启停和槽位保存。 | ModsScreen、ModsTab、ModFilterBar、TopModsPanel、客户端模组、服务器模组、获取模组 / active |
| [[reference/mechanisms/frontend/mod-configuration-warnings|模组配置保存、依赖与警告]] | 按宿主查配置写入，区分依赖确认、兼容性提示、开服阻断与启动警告。 | ModConfigurationScreen、ModsListPopup、ModWarningScreen、配置模组、依赖其他模组、所有模组已禁用 / active |
| [[reference/mechanisms/frontend/server-browser-connection|浏览游戏、快速加入与联机等待弹窗]] | 查普通浏览的筛选和加入提示、节日快速匹配的重试，以及登录与连接等待窗如何取消。 | 浏览游戏、快速加入、ServerListingScreen、QuickJoinScreen、JoinServer、NetworkLoginPopup、ConnectingToGamePopup / active |
| [[reference/mechanisms/frontend/world-creation|创建游戏、世界定制标签页与开服等待]] | 查风格与洞穴选择、世界标签实际挂载、创建检查，以及何时等待多层子进程。 | 创建游戏、世界定制、ServerCreationScreen、WorldSettingsTab、WorldCustomizationTab、CaveSelectScreen、LaunchingServerPopup / active |
| [[reference/mechanisms/frontend/server-slot-management|存档槽、世界预设、回档与封禁管理]] | 查存档筛选、克隆与云端转换、预设保存、快照截断和封禁名单，区分活动云服和云存档。 | 存档管理、回档、查看封禁玩家、云服、ServerSlotScreen、ManageServerSlotScreen、SnapshotTab、BanTab、CustomPresetManager、ServerPreferences / active |
| [[reference/mechanisms/frontend/lobby-character-selection|联机大厅选人、就绪倒计时与角色资料]] | 查恢复失败后如何选人，等待模式何时发生成请求，以及图鉴传记、收藏进度和好友控件各由谁挂载。 | 选择冒险家、大厅选人、LobbyScreen、CharacterSelect、CharacterBioScreen、CharacterProgress、FriendsManager、lobbyplayerspawndelay / active |
| [[reference/mechanisms/frontend/main-menu-options|主菜单入口、公告刷新与系统选项]] | 查非 PS4 客户端的 Redux 菜单、Steam 或 Rail 公告与其他平台统计面板的分流，以及普通设置和显示模式的确认与撤销。 | MainScreen、MultiplayerMainScreen、MotdManager、主菜单公告、MOTD 图片不刷新、OptionsScreen、显示模式回退 / active |
| [[reference/mechanisms/frontend/morgue-and-player-summary|登录弹窗、讣告与玩家总览「物品收藏」]] | 核对旧登录窗参数错位，从当前「资料」定位讣告，查物品收藏的离线条件、库存刷新与重试。 | 旧登录弹窗、讣告、历史、MorgueScreen、PlayerSummaryScreen、物品收藏、库存下载失败 / active |
| [[reference/mechanisms/frontend/dressup-and-skin-presets|角色与皮弗娄牛装扮、服装预设和起始物品珍宝]] | 区分衣柜、大厅和牛收藏面板的试穿、预设与当前搭配，查起始物品皮肤的选择和发放条件、角色亲和与交易筛选。 | 服装预设、起始物品珍宝、皮弗娄牛装扮、DressupPanel、SkinPresetsPopup、BeefaloSkinPresetsPopup、DefaultSkinSelectionPopup、皮肤亲和筛选 / active |

界面构造与焦点接口见 [[index/reference/api/ui/index|界面 API]]，游戏内控件见 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。

返回 [[index/reference/mechanisms/index|内部机制]]。
