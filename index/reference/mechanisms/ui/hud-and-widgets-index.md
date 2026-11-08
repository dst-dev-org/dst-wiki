---
title: 制作、状态与画面叠层
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 制作、状态与画面叠层

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/ui/crafting-menu-pins|制作菜单的固定栏、材料面板与本地保存]] | 查 Redux 制作菜单怎样按键鼠或手柄操作固定配方、刷新材料与子配方，以及换页或关闭菜单时何时保存。 | 固定配方、快捷制作栏、固定栏翻页、材料数量不刷新、子配方、CraftingMenuHUD、CraftingMenuPinBar、PinSlot、CraftingMenuIngredients、TheCraftingMenuProfile / active |
| [[reference/mechanisms/ui/crafting-and-equipment-slots|旧制作槽、共用配方控件与物品栏装备槽]] | 区分旧版键鼠和手柄制作槽、Redux 仍复用的图标与材料按钮，追查独立装备槽的高亮、换装请求和重建。 | 旧版制作栏、手柄制作槽、装备槽高亮、CraftTabs、MouseCrafting、ControllerCrafting、controllercrafting_singletab、CraftSlots、RecipeTile、IngredientUI、RecipeList、EquipSlot / active |
| [[reference/mechanisms/ui/character-and-pet-meters|角色与宠物徽章怎样刷新，动作进度环何时消失]] | 查普通生存 HUD 如何按角色选择理智、湿度、力量和灵感仪表，变鬼时宠物与复仇提示怎样切换，以及长动作进度环的结束信号。 | 理智徽章、潮湿度仪表、WX78MoistureMeter、MightyBadge、InspirationBadge、BeaverBadge、AvengingGhostBadge、PetHealthBadge、PetHungerBadge、沃比饥饿值、RingMeter、动作进度环 / active |
| [[reference/mechanisms/ui/hud-notifications|HUD 通知、网络指示器与地图按钮怎样响应]] | 查图鉴、洞察和牛装扮提示的展开与清除，区分保存动画、网络图标、地图和暂停文字的宿主，辨别公告与气泡类是否接入 HUD。 | 图鉴更新提示、获得洞察、YotbToast、SkillTreeToast、ScrapbookToast、ManageToast、Desync、Ping、SavingIndicator、MapControls、ServerPauseWidget、AnnouncementWidget、SpeechBubble / active |
| [[reference/mechanisms/ui/environment-overlays|环境、伤害与状态遮罩的挂载和清理]] | 查树冠、尘层与闪电怎样随环境切换，冷热、火焰、月灼和坐骑受伤如何刷新，以及寄生和传送动画如何收尾。 | 全屏遮罩残留、风暴尘层、月亮风暴闪电、树冠遮挡、坐骑受伤红闪、寄生遮罩、传送触手、CreateOverlays、MoonstormDustOver、LunarBurnOver、ShroudenOver / active |
| [[reference/mechanisms/ui/vision-and-character-overlays|视镜、夜莓与角色专属遮罩的切换]] | 查护目镜如何移动风暴组、检查专用镜为何有镜框却无方向提示，以及夜莓、温蒂花朵和 WX-78 关机画面的触发与撤销。 | 护目镜风暴层、视界扩展器遮罩、检查专用镜方向提示、玫瑰色眼镜遮罩、夜莓遮罩、温蒂花朵动画、WX-78 关机画面、scrapmonolevision、inspectaclesping、WendyFlowerOver、WxPowerOver / active |
| [[reference/mechanisms/ui/wagpunk-hud|W.A.R.B.I.S.头戴齿轮的目标与距离显示]] | 查瓦器头盔 HUD 有边框却没目标时如何核对佩戴者与追踪通知、距离环由谁刷新，以及卸帽与停止玩家更新的区别。 | 瓦器头盔 HUD、头戴齿轮距离环、卸帽后仍在更新、WagpunkUI、wagpunkui_targetupdate、wagpunk_changelevel、crosshairDist / active |

返回 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。
