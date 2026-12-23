---
title: 主菜单「资料」的七个面板与刷新时机
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查 CompendiumScreen 的实际菜单、旅行历史与遭遇记录的差异，以及人物、书页和技能树的挂载边界。
aliases: [资料面板, 图鉴面板, 旅行历史, 遭遇记录, 讣告列表, CompendiumScreen, SkillTreePanel]
tags: [mechanism, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - screens/redux/multiplayermainscreen.lua
  - frontend.lua
  - screens/redux/pausescreen.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/panels/cookbookpanel.lua
  - screens/redux/panels/plantregistrypanel.lua
  - screens/redux/panels/skilltreepanel.lua
  - screens/redux/panels/historyoftravelspanel.lua
  - screens/redux/panels/characterdetailspanel.lua
  - widgets/redux/characterselect.lua
  - plantregistrydata.lua
  - cookbookdata.lua
  - screens/redux/panels/encounterspanel.lua
  - screens/redux/panels/obituariespanel.lua
  - screens/redux/panels/cinematicspanel.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - gamelogic.lua
  - playerdeaths.lua
  - playerhistory.lua
  - screens/redux/subscreener.lua
  - main.lua
reliability: verified
validation: source-reviewed
status: active
---

# 主菜单「资料」的七个面板与刷新时机

## 快速判断

- **优先使用**　从多人主菜单「资料」进入的屏幕是 `CompendiumScreen`。`OnCompendiumButton` 经淡出回调创建并压入新屏，隐藏原菜单。游戏内暂停菜单的 `SCRAPBOOK` 另开 `ScrapbookScreen`。[chinese_s.po:436755](../../../../raw/current/scripts/languages/chinese_s.po#L436755-L436757) [multiplayermainscreen.lua:961](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L961-L974) [multiplayermainscreen.lua:877](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L877-L879) [multiplayermainscreen.lua:721](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L721-L727) [frontend.lua:1065](../../../../raw/current/scripts/frontend.lua#L1065-L1078) [pausescreen.lua:119](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L119-L126)
- **重要副作用**　主程序创建并加载两份数据对象。[main.lua:419](../../../../raw/current/scripts/main.lua#L419-L423) 构造时就在 `panel_root` 下建齐七个 Widget，首选「旅行历史」。即使没点开两本书，烹饪指南和植物登记表的构造器也已调用清筛选。[compendiumscreen.lua:54](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L54-L82) [cookbookpanel.lua:5](../../../../raw/current/scripts/screens/redux/panels/cookbookpanel.lua#L5-L17) [plantregistrypanel.lua:5](../../../../raw/current/scripts/screens/redux/panels/plantregistrypanel.lua#L5-L17)
- **修改边界**　`panels/skilltreepanel` 定义了把焦点转给 `SkillTreeWidget` 的包装类，但本屏的加载表、子控件表、按钮表均不含它。按目录统计会多算一项。[skilltreepanel.lua:5](../../../../raw/current/scripts/screens/redux/panels/skilltreepanel.lua#L5-L19) [compendiumscreen.lua:19](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L19-L25) [compendiumscreen.lua:59](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L67) [compendiumscreen.lua:84](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L84-L98)

## 关键流程

### 先按菜单键找数据源

下表键名取自 `_BuildMenu`，简中名见 [chinese_s.po:428145](../../../../raw/current/scripts/languages/chinese_s.po#L428145-L428177)。

| 键与界面 | 读取、交互和更新边界 |
|---|---|
| `historyoftravels` 旅行历史 | 构造时分别生成常见死因、常玩伙伴和节日记录。死亡行需有角色、生存天数、地点、死因，并有世界或服务器，才按处理后的死因计数。伙伴取 `GetRowsMostTime` 的前至多四人，节日按 `PREVIOUS_FESTIVAL_EVENTS_ORDER` 建按钮。[historyoftravelspanel.lua:16](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L16-L35) [historyoftravelspanel.lua:58](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L58-L86) [historyoftravelspanel.lua:139](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L139-L149) [historyoftravelspanel.lua:209](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L209-L215) |
| `characterdetails` 冒险家 | 焦点转给 `CharacterSelect`，点击时读当前选中肖像的 `currentcharacter` 转入 `CharacterBioScreen`。`Refresh` 调选择器的 `RefreshInventory`，遍历有刷新方法的格子头像。[characterdetailspanel.lua:28](../../../../raw/current/scripts/screens/redux/panels/characterdetailspanel.lua#L28-L49) [characterselect.lua:130](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L130-L140) |
| `plantregistrypanel` 植物登记表 | 清 `ThePlantRegistry` 的过滤状态，挂 `PlantRegistryWidget(self)` 并转交焦点。清理函数重置 `filters` 并置 `dirty`。[plantregistrypanel.lua:12](../../../../raw/current/scripts/screens/redux/panels/plantregistrypanel.lua#L12-L16) [plantregistrydata.lua:181](../../../../raw/current/scripts/plantregistrydata.lua#L181-L184) |
| `cookbookpanel` 烹饪指南 | 同样在挂 `CookbookWidget(self)` 前清 `TheCookbook` 的过滤表、标脏，然后把焦点转给书。该调用没有清除菜谱记录。[cookbookpanel.lua:12](../../../../raw/current/scripts/screens/redux/panels/cookbookpanel.lua#L12-L16) [cookbookdata.lua:111](../../../../raw/current/scripts/cookbookdata.lua#L111-L114) |
| `encounters` 遭遇 | 构造时读 `PlayerHistory:GetRows()`，用单列滚动网格。行复用时给删除按钮写入用户 ID。手柄查看资料还要求非 PS4、行上有网络 ID。[encounterspanel.lua:18](../../../../raw/current/scripts/screens/redux/panels/encounterspanel.lua#L18-L34) [encounterspanel.lua:153](../../../../raw/current/scripts/screens/redux/panels/encounterspanel.lua#L153-L172) [encounterspanel.lua:253](../../../../raw/current/scripts/screens/redux/panels/encounterspanel.lua#L253-L276) |
| `obituaries` 讣告 | 取 `Morgue:GetRows()` 交给滚动网格。更新空行隐藏内容，有记录再显示，填天数、角色、死因和经过显示限制处理的名称。[obituariespanel.lua:39](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L39-L57) [obituariespanel.lua:222](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L222-L265) |
| `cinematics` 过场动画 | 焦点转给按钮网格。片头和制作人员按钮先停前端音乐再转屏，片头回调恢复音乐与父屏显示。视频频道按钮受 `IsSteam()` 限制。[cinematicspanel.lua:44](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L44-L78) |

### 区分切标签、返回本屏和退出

`Subscreener` 的选后回调写 `selected_tab`，默认焦点在菜单。切换只改变选中项与子页显隐、标题和方向连接，详见 [[reference/mechanisms/ui/dialogs-and-subscreens|弹窗与子面板切换]]。重新成为活动屏幕时则显式刷新冒险家面板并启用小猫控件，失活时禁用小猫。该激活方法没有遍历其余面板。[compendiumscreen.lua:69](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L69-L82) [compendiumscreen.lua:116](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L116-L132)

手柄接入时隐藏返回按钮。若基类未消费取消松开，`Close` 调 `FadeBack`，淡出后弹屏并显示恢复的屏幕。沿默认销毁路径，前端调用 `OnDestroy`，`Screen` 转 `Kill`，停止控件更新并递归清理子控件。[compendiumscreen.lua:49](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L49-L52) [compendiumscreen.lua:100](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L100-L114) [frontend.lua:1081](../../../../raw/current/scripts/frontend.lua#L1081-L1095) [frontend.lua:1121](../../../../raw/current/scripts/frontend.lua#L1121-L1135) [screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) [widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L334)

## 典型接入

### 删了遭遇行，为什么旅行历史仍有该玩家

1. 启动时分别载入 `Morgue` 与 `PlayerHistory`。前者的 `GetRows` 返回持久数据表，后者的两个排序方法各自复制玩家记录。遭遇优先按最近见面，常玩伙伴优先按共同游玩时长。[gamelogic.lua:1263](../../../../raw/current/scripts/gamelogic.lua#L1263-L1275) [playerdeaths.lua:35](../../../../raw/current/scripts/playerdeaths.lua#L35-L37) [playerhistory.lua:98](../../../../raw/current/scripts/playerhistory.lua#L98-L143)
2. 删除按钮或手柄对应操作会重取遭遇列表并 `SetItemsData`。有有效用户 ID 时，`RemoveUser` 删除该玩家、标脏并发起保存。这个按钮操作会影响本地历史数据。[encounterspanel.lua:113](../../../../raw/current/scripts/screens/redux/panels/encounterspanel.lua#L113-L121) [encounterspanel.lua:163](../../../../raw/current/scripts/screens/redux/panels/encounterspanel.lua#L163-L170) [playerhistory.lua:145](../../../../raw/current/scripts/playerhistory.lua#L145-L164)
3. 旅行历史在构造时已把玩家名写成文本。若想两处立即一致，需要在删除后另行刷新这部分文字，不能只重填遭遇列表。排查时比较同屏切页和退出后重建两条路径。[historyoftravelspanel.lua:139](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L139-L149) [compendiumscreen.lua:59](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L81)

## 常见陷阱与限制

`HistoryOfTravelsPanel` 传给 `Widget._ctor` 的名称也是 `CinematicsPanel`。按控件名筛日志会混入动画面板，用 `sub_screens.historyoftravels` 与 `sub_screens.cinematics` 区分。[historyoftravelspanel.lua:16](../../../../raw/current/scripts/screens/redux/panels/historyoftravelspanel.lua#L16-L17) [cinematicspanel.lua:16](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L16-L19) [compendiumscreen.lua:59](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L59-L71) [subscreener.lua:5](../../../../raw/current/scripts/screens/redux/subscreener.lua#L5-L11)

## 验证记录

- 源码审阅覆盖菜单入口、七个子页构造、技能树包装类、数据重读与退出。
- 未覆盖电影资源、远端节日记录、存盘结果和技能树在其他宿主上的加载。
- 未运行游戏。

植物卡片与游戏内入口见 [[reference/mechanisms/ui/plant-registry|植物登记表]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
