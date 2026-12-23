---
title: 植物登记表的作物、杂草和肥料页面
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查耕作先驱帽打开的登记表怎样恢复标签、选择详情页、解锁摘要，以及为何模组条目缺失。
aliases: [农作物登记, 植物登记表, 杂草详情, 肥料箭头, 未知植物, PlantRegistryWidget, PlantsPage]
tags: [mechanism, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - screens/plantregistrypopupscreen.lua
  - screens/redux/panels/plantregistrypanel.lua
  - widgets/redux/plantregistrywidget.lua
  - plantregistrydata.lua
  - widgets/redux/weedspage.lua
  - prefabs/hats.lua
  - popupmanager.lua
  - screens/playerhud.lua
  - stategraphs/SGwilson.lua
  - widgets/redux/plantspage.lua
  - widgets/redux/unknownplantpage.lua
  - prefabs/farm_plant_defs.lua
  - widgets/redux/farmplantpage.lua
  - widgets/redux/farmplantsummarywidget.lua
  - prefabs/weed_defs.lua
  - widgets/redux/weedplantpage.lua
  - widgets/redux/fertilizerspage.lua
  - widgets/redux/plantpagewidget.lua
  - components/plantregistryupdater.lua
  - networkclientrpc.lua
  - main.lua
reliability: verified
validation: source-reviewed
status: active
---

# 植物登记表的作物、杂草和肥料页面

## 快速判断

- **优先使用**　游戏中从耕作先驱帽进入 `PlantRegistryPopupScreen`，主菜单「资料」从 `PlantRegistryPanel` 进入。两处挂同一个 `PlantRegistryWidget` 类，前者把玩家传入，后者先清筛选再传自身。[chinese_s.po:349785](../../../../raw/current/scripts/languages/chinese_s.po#L349785-L349787) [plantregistrypopupscreen.lua:7](../../../../raw/current/scripts/screens/plantregistrypopupscreen.lua#L7-L32) [plantregistrypanel.lua:5](../../../../raw/current/scripts/screens/redux/panels/plantregistrypanel.lua#L5-L17)
- **重要副作用**　点击标签会杀掉当前内容页并重建。登记表控件自身 `Kill` 时调用 `ThePlantRegistry:Save()`，此次无强制参数，需要开启保存且已标脏才写。[plantregistrywidget.lua:76](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L76-L91) [plantregistrywidget.lua:117](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L117-L121) [plantregistrydata.lua:101](../../../../raw/current/scripts/plantregistrydata.lua#L101-L107)
- **修改边界**　「植物」网格同时接作物与杂草，「肥料」单独走排序表。`WeedsPage` 的定义只做基类初始化，当前标签构造表没有为它配入口。[chinese_s.po:441745](../../../../raw/current/scripts/languages/chinese_s.po#L441745-L441747) [chinese_s.po:441730](../../../../raw/current/scripts/languages/chinese_s.po#L441730-L441732) [plantregistrywidget.lua:49](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L49-L61) [weedspage.lua:5](../../../../raw/current/scripts/widgets/redux/weedspage.lua#L5-L12)

## 关键流程

### 从使用帽子到关闭屏幕

1. `MakeHat("plantregistry")` 在主模拟接使用与穿脱回调。装备时帽子监听持有者的 `newstate`，离开登记状态时回调查头部装备并停止使用，卸下移除监听。使用回调有持有者且能看见目标时转入 `plantregistry_open` 并发出显示请求。[hats.lua:16](../../../../raw/current/scripts/prefabs/hats.lua#L16-L20) [hats.lua:8340](../../../../raw/current/scripts/prefabs/hats.lua#L8340) [hats.lua:3065](../../../../raw/current/scripts/prefabs/hats.lua#L3065-L3089) [hats.lua:3101](../../../../raw/current/scripts/prefabs/hats.lua#L3101-L3113)
2. `POPUPS.PLANTREGISTRY.fn` 以 HUD 存在为前提。打开先收掉旧实例，创建新屏并走 `OpenScreenUnderPause`。背景点击可直接弹屏，焦点默认交给登记表。构造调用 `SetAutopaused(true)`，销毁时传 `false`、通知 `POPUPS.PLANTREGISTRY:Close`，再走基类销毁。[popupmanager.lua:159](../../../../raw/current/scripts/popupmanager.lua#L159-L167) [playerhud.lua:705](../../../../raw/current/scripts/screens/playerhud.lua#L705-L719) [plantregistrypopupscreen.lua:11](../../../../raw/current/scripts/screens/plantregistrypopupscreen.lua#L11-L40)
3. 角色状态收到匹配的 `ms_closepopup`，或更新时可见性检查失败，都会转入关闭状态。退出打开状态时通知隐藏，HUD 检查实例有效性后弹出并清引用。栈位置与消息收发见 [[reference/mechanisms/ui/dialogs-and-subscreens|弹窗与子面板切换]]。[SGwilson.lua:7109](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L7109-L7143) [playerhud.lua:712](../../../../raw/current/scripts/screens/playerhud.lua#L712-L719)

### 标签、卡片、详情是三层状态

- **标签**　定义里有 `modded` 作物或杂草才插入模组植物页，有模组肥料才追加相应页。启动读取 `GetFilter("tab")`，下标无效回到第一项。点击存数字下标，手柄 L2/R2 松开循环选页。模组组合改变后原下标即使有效也可能改指别页。[plantregistrywidget.lua:11](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L11-L29) [plantregistrywidget.lua:49](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L49-L61) [plantregistrywidget.lua:86](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L86-L115) [plantregistrywidget.lua:131](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L131-L154)
- **卡片**　`PlantsPage` 依次读 `PLANT_DEFS` 和 `WEED_DEFS`，有 `plantregistryinfo` 且模组标记与页别匹配才进网格。优先用每种植物上次的卡，缺省才考虑完整摘要、已知阶段和兜底阶段 1。`ClearFilters` 清理的是筛选表，`last_selected_card` 独立。[plantspage.lua:23](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L23-L47) [plantregistrydata.lua:181](../../../../raw/current/scripts/plantregistrydata.lua#L181-L204)
- **详情**　点击时查是否有任一已知阶段。已有记录取 `plantregistrywidget`，无路径就不打开。尚无阶段记录则取 `unknownwidget` 或回退 `UnknownPlantPage`，显示未知名和研究提示。网格标签调用 `KnowsPlantName(plant, info)` 时不传当前阶段，任一已知阶段带 `revealplantname` 即可显示名称。单张阶段卡的动画和锁图另查该阶段本身。以默认作物为例，只认识 `seed` 已可进入详情，网格仍不显示名称。认识 `grown` 后再选种子卡，网格也能显示名称。[plantspage.lua:127](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L127-L139) [farm_plant_defs.lua:280](../../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L280-L320) [plantspage.lua:180](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L180-L191) [plantspage.lua:208](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L208-L213) [unknownplantpage.lua:6](../../../../raw/current/scripts/widgets/redux/unknownplantpage.lua#L6-L18) [plantregistrydata.lua:28](../../../../raw/current/scripts/plantregistrydata.lua#L28-L40) [plantregistrydata.lua:51](../../../../raw/current/scripts/plantregistrydata.lua#L51-L62)

## 关键接口

| 症状 | 先查哪一步 |
|---|---|
| 完整度已满却仍有隐藏阶段 | `GetPlantPercent` 分别计入每个 `growing` 阶段，走 `elseif fullgrown` 的成熟阶段合计一个名额，认识其中一种就记入。比例达到 1 且有摘要组件才有摘要选项，隐藏阶段另查自身是否已知。[plantregistrydata.lua:76](../../../../raw/current/scripts/plantregistrydata.lua#L76-L99) [plantspage.lua:219](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L219-L238) |
| 详情和卡片摘要显示不一致 | 农作物定义中默认详情指向 `FarmPlantPage`，摘要指向 `FarmPlantSummaryWidget`。卡片切阶段先清旧摘要，选 `summary` 并满足条件才动态加载，读取种子、产物和适宜季节等字段。[farm_plant_defs.lua:340](../../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L340-L346) [farmplantpage.lua:77](../../../../raw/current/scripts/widgets/redux/farmplantpage.lua#L77-L82) [plantspage.lua:109](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L109-L138) [farmplantsummarywidget.lua:30](../../../../raw/current/scripts/widgets/redux/farmplantsummarywidget.lua#L30-L68) |
| 杂草详情漏阶段 | 默认详情是 `WeedPlantPage`，隐藏且未知的阶段跳过，其余再按是否认识分配动画或锁定样式。[weed_defs.lua:323](../../../../raw/current/scripts/prefabs/weed_defs.lua#L323-L326) [weedplantpage.lua:55](../../../../raw/current/scripts/widgets/redux/weedplantpage.lua#L55-L68) [weedplantpage.lua:377](../../../../raw/current/scripts/widgets/redux/weedplantpage.lua#L377-L399) [weedplantpage.lua:415](../../../../raw/current/scripts/widgets/redux/weedplantpage.lua#L415-L437) |
| 有模组肥料页却看不到条目 | 建标签扫描定义，填格还需命中 `SORTED_FERTILIZERS`、有定义且页别相符。未知肥料隐藏图标和养分箭头。已知时 0 用中性图，正值以 `min(4, ceil(养分值 / 8))` 选上箭头档位，这是显示分档。[fertilizerspage.lua:8](../../../../raw/current/scripts/widgets/redux/fertilizerspage.lua#L8-L31) [fertilizerspage.lua:123](../../../../raw/current/scripts/widgets/redux/fertilizerspage.lua#L123-L166) [plantregistrydata.lua:64](../../../../raw/current/scripts/plantregistrydata.lua#L64-L66) |

## 典型接入

### 自定义详情页按返回却关掉整屏

沿 `OpenPageWidget` 检查动态加载的构造器是否接收 `(plantspage, data)`，以及是否支持 `HideBackdrop`。宿主保存原格子，隐藏网格和标签，把默认焦点交给详情。详情存在时 `PlantsPage:OnControl` 转发后消费操作。[plantspage.lua:281](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L281-L295) [plantspage.lua:317](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L317-L323)

对照 `PlantPageWidget`，基类放行后松开取消应调 `ClosePageWidget`。它移除并销毁详情，恢复网格、标签、背景，优先把焦点交回原格。外屏兜底的返回或取消才是 `PopScreen`。[plantpagewidget.lua:6](../../../../raw/current/scripts/widgets/redux/plantpagewidget.lua#L6-L34) [plantpagewidget.lua:49](../../../../raw/current/scripts/widgets/redux/plantpagewidget.lua#L49-L52) [plantspage.lua:297](../../../../raw/current/scripts/widgets/redux/plantspage.lua#L297-L315) [plantregistrypopupscreen.lua:50](../../../../raw/current/scripts/screens/plantregistrypopupscreen.lua#L50-L59)

## 常见陷阱与限制

- 主程序加载全局登记表并开启保存。[main.lua:421](../../../../raw/current/scripts/main.lua#L421-L423) 构造时 `ApplyOnlineProfileData` 尝试合并已下载的数据。未同步时要满足离线皮肤支持或在线条件，并已下载库存。返回假会显示同步提示，构造仍继续。[plantregistrywidget.lua:39](../../../../raw/current/scripts/widgets/redux/plantregistrywidget.lua#L39-L51) [plantregistrydata.lua:156](../../../../raw/current/scripts/plantregistrydata.lua#L156-L179)
- 非专服的本地玩家触发 `playeractivated` 后，更新组件改用全局登记表并启用保存。远端学习阶段和肥料通过对应客户端消息进入更新组件。数据层在记录新增且允许保存时另行强制保存。排查时分开看数据是否已学会和网格是否重新填充。[plantregistryupdater.lua:1](../../../../raw/current/scripts/components/plantregistryupdater.lua#L1-L48) [networkclientrpc.lua:1471](../../../../raw/current/scripts/networkclientrpc.lua#L1471-L1483) [plantregistrydata.lua:213](../../../../raw/current/scripts/plantregistrydata.lua#L213-L265)

## 验证记录

- 源码审阅覆盖使用与退出、数据更新、两种宿主、标签重建、卡片与详情分流。
- 未覆盖外部模组实际定义、云端回写结果、贴图和动画资源。
- 未运行游戏。

前端入口和构造时机见 [[reference/mechanisms/ui/compendium-panels|主菜单资料面板]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
