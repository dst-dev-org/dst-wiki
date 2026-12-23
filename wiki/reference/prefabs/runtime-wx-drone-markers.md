---
title: "旋翼测绘机的全图与可揭示图标"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查旋翼测绘机的成对地图代理怎样随追踪者改目标，区分机主全图选中、其他玩家的近侧与远侧标记，以及实际揭图。"
aliases: ["wx78_drone_scout_globalicon", "wx78_drone_scout_revealableicon", "旋翼测绘机地图图标", "测绘机全图标记", "测绘机地图选中", "测绘机私有揭图"]
tags: [prefab, network, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_drone_scout.lua", "prefabs/globalmapicon.lua", "prefabs/wx78.lua", "components/globaltrackingicon.lua", "components/maprevealable.lua", "components/maprevealer.lua", "components/wx78_dronescouttracker.lua", "actions.lua", "simutil.lua", "screens/mapscreen.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 旋翼测绘机的全图与可揭示图标

## 快速判断

- 全图代理由测绘机的追踪组件指向机主，供小地图显示、地图选中和取飞行范围。可揭示代理有近侧父接实例及按揭示源生成的远侧实例，用于雾下显示。 [宿主接线](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L316-L327) [追踪启动](../../../raw/current/scripts/components/globaltrackingicon.lua#L17-L49) [地图选中](../../../raw/current/scripts/actions.lua#L6755-L6789)
- 测绘机通过私有 `maprevealer` 周期揭图，飞行回调满足条件时也可直接为机主揭图。`maprevealable` 处理测绘机自身如何被别的揭示源发现。 [定时揭图](../../../raw/current/scripts/components/maprevealer.lua#L79-L87) [沿途揭图](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L176-L195) [远侧揭示源](../../../raw/current/scripts/components/maprevealable.lua#L189-L232)

## 注册与构造

`wx78_drone_scout.lua` 在加载阶段以 `name = "wx78_drone_scout"` 调用 `MakeGlobalTrackingIcons`，随旋翼测绘机本体返回以下两份注册。双端初始化、网络代理与本地图标子实体的通用分工见 [[reference/prefabs/runtime-global-map-icons#成对追踪图标工厂]]。 [宿主工厂调用与返回](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L353-L373) [派生注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L418-L419)

| 注册名 | 载体、贴图与宿主专属配置 |
|---|---|
| `wx78_drone_scout_globalicon` | 联网坐标代理按 `wx78_drone_scout` 登记地图查询，通用初始化挂 `GetDroneRange`、设置 `SetPrefabNameOverride("wx78_drone_scout")`。普通贴图为 `wx78_drone_scout_global`，优先级 21，选中贴图为 `wx78_drone_scout_selected`，选中时用 `MINIMAP_DECORATION_PRIORITY`。`fogrevealer` 与 `alwaysoutsidevrs` 为真，前者设在全图的远侧本地显示子实体上。 [宿主配置](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L353-L369) [通用构造](../../../raw/current/scripts/prefabs/globalmapicon.lua#L323-L360) [本地对图](../../../raw/current/scripts/prefabs/globalmapicon.lua#L198-L210) |
| `wx78_drone_scout_revealableicon` | 联网坐标代理复制 `owner` 与 `isproxy`。宿主没有专用 `revealableicon` 覆盖，工厂取 `icon = "wx78_drone_scout"` 与优先级 21，显示子实体使用雾下配置。 [配图分支](../../../raw/current/scripts/prefabs/globalmapicon.lua#L307-L321) [复制和初始化](../../../raw/current/scripts/prefabs/globalmapicon.lua#L369-L409) [雾下显示条件](../../../raw/current/scripts/prefabs/globalmapicon.lua#L228-L249) |

简中名称「旋翼测绘机」取自本体 `STRINGS.NAMES.WX78_DRONE_SCOUT`，也是全图代理的名称覆盖目标。两份派生注册的独立 `STRINGS.NAMES` 精确键未命中。 [本体译名](../../../raw/current/scripts/languages/chinese_s.po#L355520-L355522) [名称覆盖](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L365-L368)

## 宿主启动、改机主与远侧揭示

1. 主模拟构造时添加 `globaltrackingicon`，立即 `StartTracking(nil, "wx78_drone_scout")`。全图实例用 `TrackEntity` 保存本体 `_target`、挂 `updatelooper` 跟位置，并监听本体移除自删。没有机主时，全图 `SetClassifiedOwner` 的网络 target 为图标自己。近侧实例父接本体，设置 `isproxy = false`，`owner` 起初为空。 [主模拟启动](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L299-L320) [成对生成与父接](../../../raw/current/scripts/components/globaltrackingicon.lua#L17-L40) [追踪与定向写入](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [全图接收者](../../../raw/current/scripts/prefabs/globalmapicon.lua#L212-L226) [近侧写入](../../../raw/current/scripts/prefabs/globalmapicon.lua#L260-L267)
2. 测绘机工厂在首次 `StartTracking` 前尚未挂 `maprevealable`。追踪组件由此补挂，指定 `wx78_drone_scout_revealableicon` 与远侧创建回调。`maprevealable:Refresh` 寻找范围内其他带 `maprevealer` 的实体，剔除本体自身。公开揭示源走公开实例，有效的私人揭示者归到其玩家；当前有公开源时，公开实例优先于私人实例。远侧实例在创建回调置 `isproxy = true` 并写当时的机主排除值，随后跟本体坐标；私人远侧实例另外定向给揭示玩家。 [工厂顺序](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L275-L320) [补挂与回调](../../../raw/current/scripts/components/globaltrackingicon.lua#L13-L14) [接线分支](../../../raw/current/scripts/components/globaltrackingicon.lua#L42-L49) [揭示源扫描](../../../raw/current/scripts/components/maprevealable.lua#L189-L232) [公开／私人实例选择](../../../raw/current/scripts/components/maprevealable.lua#L110-L130) [远侧公开生成](../../../raw/current/scripts/components/maprevealable.lua#L133-L145) [远侧私人生成](../../../raw/current/scripts/components/maprevealable.lua#L158-L175)
3. 建造者有 `wx78_dronescouttracker` 时接管，新机主由追踪事件传给 `StartTracking(tracker)` 和 `maprevealer:SetPrivateOwner(tracker)`。解除追踪时又以 `nil` 启动图标追踪，将揭图组件的私有对象设回测绘机自己。已有全图、近侧及同注册的公开远侧实例更新机主，现成的私人远侧实例沿用先前设置。`revealable_Init` 在当前 `owner:value()` 带 HUD 或私人限制标签不满足时撤去本地显示。 [建造与跟踪回调](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L217-L241) [追踪事件](../../../raw/current/scripts/components/wx78_dronescouttracker.lua#L23-L43) [已有公开远侧分支](../../../raw/current/scripts/components/globaltrackingicon.lua#L27-L49) [本地显示门](../../../raw/current/scripts/prefabs/globalmapicon.lua#L228-L249)
4. 显式 `StopTracking()` 删除其保存的全图和近侧实例，卸掉 `maprevealable`。测绘机退场回调等淡出事件后删本体。跟坐标的全图与远侧实例监听本体 `onremove` 自删，`maprevealable` 的宿主移除回调也清理揭示源和所管实例。近侧实例在原版接线中以引擎父接绑定本体。 [显式停止](../../../raw/current/scripts/components/globaltrackingicon.lua#L52-L71) [宿主退场](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L243-L246) [坐标追踪清理](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [近侧父接](../../../raw/current/scripts/components/globaltrackingicon.lua#L34-L40) [远侧组件清理](../../../raw/current/scripts/components/maprevealable.lua#L253-L271)

## 关联机制导航

| 对象 | 本组用法与读取端 | Wiki／源码入口及证据 |
|---|---|---|
| 全图索引、地图动作与 `MapScreen` | `MAPSCOUTSELECT_MAP` 按本体名查全图代理，并把它交给地图界面。主模拟查询时用 `ent.owner` 校验操作人，客户端依赖网络定向。地图界面发选中和取消事件，调用代理的 `GetDroneRange`；发送时将范围限制后的目标交给本体的 `mapdeliverable`，由联网代理的 `_target` 找回本体。 | [[reference/prefabs/wx78-scout-and-shadow-drones#旋翼测绘机]]。 [点击筛选](../../../raw/current/scripts/actions.lua#L6755-L6789) [查询过滤](../../../raw/current/scripts/simutil.lua#L882-L941) [地图事件](../../../raw/current/scripts/screens/mapscreen.lua#L581-L591) [范围读端](../../../raw/current/scripts/screens/mapscreen.lua#L722-L726) [贴图事件](../../../raw/current/scripts/prefabs/globalmapicon.lua#L157-L176) [发送动作](../../../raw/current/scripts/actions.lua#L6796-L6845) |
| `maprevealable`／`globaltrackingicon`／`updatelooper` | 追踪组件生成一对代理，可揭示组件按源增删远侧实例，全图和远侧的坐标更新挂 `updatelooper`。 | [[reference/components/globaltrackingicon]]、[[reference/components/maprevealable]]、[[reference/components/updatelooper]]。 [坐标跟踪](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [源移除](../../../raw/current/scripts/components/maprevealable.lua#L98-L119) |
| `maprevealer`／`player_classified.MapExplorer` | 周期任务为当前有效的私有玩家揭图，要求握手就绪且有 `player_classified`。飞行回调以起飞位置为初始基准，此后以上次飞行揭图位置为准。在可飞点、机主满足上述握手和 `player_classified` 条件且距基准至少 4 单位时，直接调用机主的 `RevealArea`。随后的 `RestartPrivateRevealCooldown()` 仅在 `self.task` 存在时将等待重排为一个揭图周期。 | [[reference/components/maprevealer]]。 [私有人选](../../../raw/current/scripts/components/maprevealer.lua#L40-L55) [定时揭图](../../../raw/current/scripts/components/maprevealer.lua#L79-L87) [起飞位置](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L117-L126) [飞行揭图](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L176-L195) [重排门禁](../../../raw/current/scripts/components/maprevealer.lua#L104-L115) |

## 常见陷阱与限制

- 解除机主时 `OnUntracked` 仍会调用 `StartTracking(nil)`，保留图标追踪组件及近侧标记。私有揭图对象改为测绘机，而定时揭图只接受有效的玩家对象。 [解除追踪](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L237-L241) [无主全图目标](../../../raw/current/scripts/prefabs/globalmapicon.lua#L212-L225) [私有对象门禁](../../../raw/current/scripts/components/maprevealer.lua#L40-L50)
- 私有对象不符合玩家及有效性条件时，周期任务会停止并清空 `self.task`。此后重新设置私有玩家只写入新值。飞行回调仍可在条件满足时直接揭图，随后调用的重排方法也依赖现有任务，无法恢复已停止的周期。 [定时停止分支](../../../raw/current/scripts/components/maprevealer.lua#L40-L50) [清空任务](../../../raw/current/scripts/components/maprevealer.lua#L67-L77) [改私有对象](../../../raw/current/scripts/components/maprevealer.lua#L89-L98) [飞行调用](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L185-L195) [重排门禁](../../../raw/current/scripts/components/maprevealer.lua#L104-L115)

## 验证记录

- 源码审阅覆盖成对注册、测绘机启动及机主变更、地图选中与派送读端、公开／私人揭示源及清理，核对本体简中键与派生注册的独立名称键。
- 待核范围包括宿主直接删除时近侧实体的引擎退役行为、虚拟房间内的实显，以及完整跨片恢复和角色技能树／预测控制。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
