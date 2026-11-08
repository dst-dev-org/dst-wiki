---
title: 界面控件、聊天与弹窗
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 界面控件、聊天与弹窗

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/ui/selection-controls|按钮、旋转器、单选组与标签页的选择回调]] | 查按钮何时响应、动画旋转器为何可能重复回调，以及服务器列表的标签与行光标如何接线。 | AnimButton、UIAnimButton、UIAnim、AnimSpinner、NumericSpinner、RadioButtons、DropDown、TabGroup、HeaderTabs、ListCursor、WheelItem / active |
| [[reference/mechanisms/ui/text-input-prediction|文本框编辑、Steam Deck 键盘与词预测候选栏]] | 查虚拟键盘和编辑状态的退出条件、兑换码怎样跨格，以及候选栏的重排与按键处理。 | TextEditLinked、textedit_steamdeck、WordPredictionWidget、输入兑换码、候选栏消失、虚拟键盘关不掉 / active |
| [[reference/mechanisms/ui/layout-and-scrolling|网格布局、分页列表与裁剪滚动]] | 查网格怎样换项、服务器滚动行如何复用、图鉴怎样移动整页，以及背景尺寸变化时哪些子项会销毁。 | Grid、PagedList、ScrollableList、TrueScrollList、TrueScrollArea、ScrollingGrid、NineSlice、ThreeSlice、Panel、TileBG / active |
| [[reference/mechanisms/ui/templates-and-media|两套界面模板、物品图标与加载和媒体控件]] | 区分玩家总览和换装网格的同名图标，查交易选择和过滤刷新、加载提示、脚本错误与影片退出。 | TEMPLATES.old、ItemImageText、ItemImage、ItemSelector、FilterBar、ShadowedText、LoadingWidget、CancelTipWidget、ScriptErrorWidget、MouseTracker、Countdown、Video / active |
| [[reference/mechanisms/ui/chat-input-and-queues|HUD 与大厅的聊天输入、历史和消息队列]] | 查游戏内斜线分流、HUD 消息淡出、输入屏回看和 Redux 大厅多行滚动，区分隐藏与移除历史监听。 | 聊天记录消失、悄悄话、大厅聊天、ChatHistory、ChatInputScreen、ChatQueue、ScrollableChatQueue、ChatSidebar、LobbyChatQueue / active |
| [[reference/mechanisms/ui/commands-and-voting|用户指令的权限、节流与投票结算]] | 查菜单和斜线指令何时直接执行或发起投票，定位回调限额、掷骰冷却、手柄提交与主分片结算。 | 用户指令、斜线命令、投票踢人、投票回档、掷骰子冷却、UserCommandPickerScreen、ControllerVoteScreen、worldvoter、playervoter / active |
| [[reference/mechanisms/ui/player-list-and-console|玩家列表、头像弹窗与控制台历史]] | 区分服务器浏览快照、大厅名单与游戏内状态屏，查头像换页、控制台上下键回看及开发分支的历史列表。 | 玩家列表、大厅静音、查看玩家资料、PlayerList、ViewPlayersModalScreen、PlayerAvatarPopup、PlayerAvatarPortrait、控制台历史、ConsoleHistoryWidget、远程执行 / active |
| [[reference/mechanisms/ui/dialogs-and-subscreens|暂停确认、输入弹窗与子面板切换]] | 核对暂停与交易使用的弹窗版本、输入回调的取值和 Subscreener 切页后的焦点。 | 弹窗取消键无效、暂停确认框、密码输入框、套装详情、PopupDialogScreen、InputDialogScreen、Subscreener / active |
| [[reference/mechanisms/ui/compendium-panels|主菜单「资料」的七个面板与刷新时机]] | 查 CompendiumScreen 的实际菜单、旅行历史与遭遇记录的差异，以及人物、书页和技能树的挂载边界。 | 资料面板、图鉴面板、旅行历史、遭遇记录、讣告列表、CompendiumScreen、SkillTreePanel / active |
| [[reference/mechanisms/ui/plant-registry|植物登记表的作物、杂草和肥料页面]] | 查耕作先驱帽打开的登记表怎样恢复标签、选择详情页、解锁摘要，以及为何模组条目缺失。 | 农作物登记、植物登记表、杂草详情、肥料箭头、未知植物、PlantRegistryWidget、PlantsPage / active |
| [[reference/mechanisms/ui/wardrobe-loadouts|衣柜与目标换装的网格、预览和提交]] | 按玩家、稻草人、皮弗娄牛和寄居蟹隐士区分游戏内提交与取消，另查前端衣柜保存。 | 衣柜换装、稻草人换装、皮弗娄牛装扮、寄居蟹隐士换装、WardrobeScreen、GridGroomerPopupScreen、LoadoutSelect_hermitcrab / active |
| [[reference/mechanisms/ui/special-interactions|小丑牌局、检查专用镜、裂隙确认与交易小店弹窗]] | 区分 HUD 小游戏、建造容器确认和交易小店菜单，查关闭时上报什么、何时等待回包。 | 小丑牌局、检查专用镜谜题、野心的代价、奇妙的东西、木牌弹窗、BalatroWidget、InspectaclesScreen、RiftConfirmScreen、BirdInteractScreen、WoodenSignPopup / active |

返回 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。
