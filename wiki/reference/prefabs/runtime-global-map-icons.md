---
title: "联网地图图标与目标坐标代理"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "选择雾上、雾下与具名的地图图标，区分坐标跟踪、网络定向、绘制参数和地图动作门禁，并核对 WX-78 成对追踪工厂。"
aliases: ["globalmapicon", "globalmapiconnamed", "globalmapiconnoproxy", "globalmapiconseeable", "globalmapiconunderfog", "MakeGlobalTrackingIcons", "地图坐标代理", "全图追踪", "迷雾图标", "WX 地图标记"]
tags: [prefab, network, ui, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/globalmapicon.lua", "simutil.lua", "components/maprevealable.lua", "components/globaltrackingicon.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "prefabs/wormhole.lua", "prefabs/oceanwhirlbigportal.lua", "components/vaultorbteleportdestination.lua", "prefabs/wx78_backupbody.lua", "prefabs/wx78_drone_scout.lua", "screens/mapscreen.lua", "actions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 联网地图图标与目标坐标代理

## 快速判断

- 五个基础注册都是带 `Transform`、`MiniMapEntity` 和 `Network` 的地图代理。主模拟创建并绑定目标；基础工厂和共同跟踪函数均未设置网络接收者，私人揭示另由调用方定向。客户端收到代理后可供地图读取坐标和图标；部分地图动作还会在主模拟查实际目标和玩法条件。 [构造与跟踪](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L53) [私人揭示](../../../raw/current/scripts/components/maprevealable.lua#L158-L174) [换身动作门禁](../../../raw/current/scripts/actions.lua#L6937-L6947)
- 需要兼顾某位所有者的全图标记与其他玩家的近处或揭示标记时，参见[成对追踪图标工厂](#成对追踪图标工厂)。这套工厂用联网坐标实体承载地图查询，再生成本地图标子实体显示。远侧揭示图标沿用宿主 `maprevealable` 的实际配置。 [本地图标](../../../raw/current/scripts/prefabs/globalmapicon.lua#L136-L152) [联网实体](../../../raw/current/scripts/prefabs/globalmapicon.lua#L324-L360) [远侧配置分支](../../../raw/current/scripts/components/globaltrackingicon.lua#L42-L49)
- 查询某人能否看到或选中图标时，分别看 `Network` 定向、各工厂的 `MiniMapEntity` 绘制参数，以及地图动作的标签和 VRS 检查。见[注册与构造](#注册与构造)与[基础图标绑定与查询](#基础图标绑定与查询)。

## 注册与构造

五个注册工厂先构造基础网络实体，加 `CLASSIFIED`、`globalmapicon`，禁用图标缓存和休眠，默认设置 `SetIsProxy(true)`。各工厂在 `SetPristine` 之前配置绘制参数并登记坐标查询桶；主模拟分支附加 `TrackEntity`，设 `persists=false`。下表的「工厂未设」表示 Lua 构造流程未调用 `SetClassifiedTarget`；此时的默认复制范围由引擎决定，当前 `scripts/` 无法确认是否下发给所有客户端。 [共同构造](../../../raw/current/scripts/prefabs/globalmapicon.lua#L32-L53) [实际注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L424-L428)

| 注册名 | 工厂与绘制设置 | 网络接收者与可见门禁 | 查询桶及已核验入口 |
|---|---|---|---|
| `globalmapicon` | `overfog_fn`，`SetDrawOverFogOfWar(true)`，保留 proxy 标志。 [工厂](../../../raw/current/scripts/prefabs/globalmapicon.lua#L56-L68) | 工厂未设。作为 `maprevealable` 的默认 Prefab，公开揭示路径可传图标 restriction，私人揭示路径另设网络目标。 [默认选择](../../../raw/current/scripts/components/maprevealable.lua#L1-L15) [公开创建](../../../raw/current/scripts/components/maprevealable.lua#L133-L145) [私人创建](../../../raw/current/scripts/components/maprevealable.lua#L158-L174) | `globalmapicon` 桶。 |
| `globalmapiconnamed` | `overfog_named_fn`，雾上、保留 proxy 标志，加 `net_string` `_target_displayname`。 [工厂](../../../raw/current/scripts/prefabs/globalmapicon.lua#L87-L99) | 工厂未设。采用该 Prefab 的玩家 `maprevealable` 走私人揭示时，网络目标为揭示来源玩家 `k`，可与图标跟踪的宿主不同。 [玩家设置](../../../raw/current/scripts/prefabs/player_common.lua#L2673-L2677) [私人目标](../../../raw/current/scripts/components/maprevealable.lua#L158-L174) | 独立 `globalmapiconnamed` 桶。玩家建图标时标 `globalmapicon_player` 并写 `GetDisplayName()`，地图发货动作读非空名称作提示。 [标签设置](../../../raw/current/scripts/prefabs/player_common.lua#L2673-L2677) [写入](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1143-L1146) [提示消费](../../../raw/current/scripts/actions.lua#L3524-L3537) |
| `globalmapiconnoproxy` | `overfog_noproxy_fn`，雾上且显式 `SetIsProxy(false)`。 [工厂](../../../raw/current/scripts/prefabs/globalmapicon.lua#L71-L83) | 工厂未设。球体传送目标为这个近处图标和跟踪图标设相同的 restriction。 [接线](../../../raw/current/scripts/components/vaultorbteleportdestination.lua#L9-L20) | 归 `globalmapicon` 桶。球体传送目标将这个近处图标父接到追踪坐标的 `globalmapicon`。 [父接](../../../raw/current/scripts/components/vaultorbteleportdestination.lua#L9-L16) |
| `globalmapiconseeable` | `overfog_seeable_fn`，`SetDrawOverFogOfWar(true, true)`，保留 proxy 标志；第二个实参的引擎语义在本版 Lua 脚本内未能确认。 [工厂](../../../raw/current/scripts/prefabs/globalmapicon.lua#L117-L128) | 工厂未设。普通虫洞给图标设 `wormholetracker` restriction；对应地图装饰另查 `wormholetrackericon` 标签。 [创建](../../../raw/current/scripts/prefabs/wormhole.lua#L107-L112) [地图过滤](../../../raw/current/scripts/screens/mapscreen.lua#L241-L255) | 独立 `globalmapiconseeable` 桶。普通虫洞在主模拟排零延迟创建任务。 [排任务](../../../raw/current/scripts/prefabs/wormhole.lua#L181-L186) |
| `globalmapiconunderfog` | `underfog_fn`，沿用 MiniMapEntity 的雾层默认设置并保留 proxy 标志。 [工厂](../../../raw/current/scripts/prefabs/globalmapicon.lua#L103-L113) | 工厂未设。大型海洋漩涡入口按开关创建或移除图标，绑定时传 nil restriction。 [启闭](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L28-L39) | 独立 `globalmapiconunderfog` 桶。漩涡传 `noupdate=true` 固定跟踪坐标。 [固定坐标](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L31-L35) |

Lua 可核对 `SetRestriction`、`SetIsProxy` 和雾层参数的写入，以及启用操作者检查的地图查找器如何调用 `EntityHasRestriction` 和 VRS helper。最终哪些代理会参与客户端绘制属于引擎实现。 [绘制设置](../../../raw/current/scripts/prefabs/globalmapicon.lua#L32-L45) [非 proxy 设置](../../../raw/current/scripts/prefabs/globalmapicon.lua#L71-L76) [地图查找门禁](../../../raw/current/scripts/simutil.lua#L896-L925)

## 基础图标绑定与查询

1. **绑定和定位。** 主模拟调用 `TrackEntity(target, restriction, icon, noupdate)`。Lua 保存 `_target`，`restriction` 非 nil 才写到 `MiniMapEntity`。贴图依次取显式 `icon`、复制目标 `MiniMapEntity` 图标、使用 `target.prefab..".png"`。立即将坐标放到目标的 `(x, 0, z)`；通常挂 `updatelooper`，后续仅在目标 x 或 z 变化时更新。`noupdate` 跳过循环，保留初次定位与目标移除监听。 [位置更新与绑定](../../../raw/current/scripts/prefabs/globalmapicon.lua#L1-L29)
2. **查找和权限。** `RegisterGlobalMapIcon` 按传入名称建立 `GlobalMapIconsDB.prefabs[name]`，代理 `onremove` 时注销。`FindClosestMapIconInRangeSq` 在桶内比较平面平方距离，以严格小于 `rangesq` 为界。传 `restricted_doer` 时，基础图标查 `MiniMapEntity:EntityHasRestriction(doer.GUID)`，成对工厂的全图坐标代理在主模拟查 `owner`；两条路径接着按 `alwaysoutsidevrs` 做 VRS 可见性判断。地图动作若另检查标签、技能、屏障或实体组件，仍需走自己的分支。 [登记与注销](../../../raw/current/scripts/simutil.lua#L862-L893) [过滤与距离](../../../raw/current/scripts/simutil.lua#L896-L940) [换身动作门禁](../../../raw/current/scripts/actions.lua#L6902-L6947)
3. **撤销。** `TrackEntity` 监听目标 `onremove`，回调移除代理；上层也可主动移除，如漩涡入口关闭自己的标记。此跟踪链依靠 `_target` 与事件监听。球体例的近处图标另外调用引擎 `SetParent`。 [目标监听](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29) [漩涡关闭](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L37-L39) [球体父接](../../../raw/current/scripts/components/vaultorbteleportdestination.lua#L9-L16)

## 成对追踪图标工厂

`MakeGlobalTrackingIcons(name, data)` 在 Prefab 文件加载阶段返回 `<name>_globalicon`、`<name>_revealableicon` 两份注册，由调用方纳入自己的 `return`。`data` 传表，`data.icondata` 可省略。全图贴图按 `globalicon → icon → name`，可揭示贴图按 `revealableicon → icon → name`，资源声明用不带 `.png` 的贴图名，显示时由工厂补后缀。可选 `global_common_postinit`／`revealable_common_postinit` 在 `SetPristine` 前执行，`global_master_postinit`／`revealable_master_postinit` 在主模拟接口安装后执行。 [贴图与资源](../../../raw/current/scripts/prefabs/globalmapicon.lua#L282-L320) [全图初始化](../../../raw/current/scripts/prefabs/globalmapicon.lua#L341-L364) [可揭示初始化与返回](../../../raw/current/scripts/prefabs/globalmapicon.lua#L380-L419)

| 对象 | 接收与显示条件 | 跟踪与清理 |
|---|---|---|
| `<name>_globalicon` | 联网坐标代理登记在 `name` 桶；主模拟初始网络目标为自己，`SetClassifiedOwner(owner)` 设为 `owner or inst`。收到该代理的客户端立即创建两个雾上本地子图标；主模拟这边按 `owner.HUD` 建立或显式移除两个图标。近侧为非 proxy，远侧为 proxy；`fogrevealer` 只加给远侧，`alwaysoutsidevrs` 传给两侧。 [构造与目标](../../../raw/current/scripts/prefabs/globalmapicon.lua#L323-L364) [本地图标参数与移除](../../../raw/current/scripts/prefabs/globalmapicon.lua#L198-L224) | 主模拟 `TrackEntity(target, restriction)` 移动联网坐标并监听目标销毁；所有者变更走 `SetClassifiedOwner`。`selectedicon` 有效时才监听 `mapselected`／`cancelmaptarget`，切换两侧图标与优先级；与普通贴图同名的设定会被清掉。 [跟踪](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [贴图刷新](../../../raw/current/scripts/prefabs/globalmapicon.lua#L157-L175) [去重](../../../raw/current/scripts/prefabs/globalmapicon.lua#L294-L304) [事件注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L334-L339) |
| `<name>_revealableicon` | 联网实体复制 `owner` 与 `isproxy`，客户端靠 `dirty` 或首次睡眠／唤醒尝试初始化。只有 `owner:value()` 无 HUD 或为空，且限定标签条件成立时才创建雾下本地子图标；不满足时删除已有图标。主模拟只在非专用服运行本地图标初始化。 [显示门](../../../raw/current/scripts/prefabs/globalmapicon.lua#L228-L266) [同步字段与任务](../../../raw/current/scripts/prefabs/globalmapicon.lua#L380-L409) | 近侧由追踪组件父接宿主并调用 `SetAsNonProxyExcludingOwner`。远侧由 `maprevealable` 按揭示源及其配置生成，配对图标的创建条件见下文。私人远侧实例通过 `SetClassifiedTarget` 定向给揭示玩家。 [近侧绑定](../../../raw/current/scripts/components/globaltrackingicon.lua#L34-L40) [远侧创建](../../../raw/current/scripts/components/maprevealable.lua#L133-L174) |

成对工厂共用的主模拟 `TrackEntity` 收到 `restriction` 标签时会保存它。若已经创建本地图标 `inst.icon`，而本机 `ThePlayer` 缺失或不带该标签，立即移除并清空这个子图标。私人远侧创建路径先调用 `TrackEntity` 传 `player_<userid>`，再设置网络目标。即时移除分支用于未分片主机的本地显示，远端接收走网络 target。 [绑定时检查](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [本地初始化门](../../../raw/current/scripts/prefabs/globalmapicon.lua#L236-L247) [私人创建顺序](../../../raw/current/scripts/components/maprevealable.lua#L168-L175)

主模拟的 `globaltrackingicon:StartTracking(owner, name)` 在全图和近侧网络代理各自尚未存在时按配对名称生成它们，禁用宿主原有的 `MiniMapEntity`，并更新两者的所有者设置。 [启动](../../../raw/current/scripts/components/globaltrackingicon.lua#L17-L40)

- 宿主缺 `maprevealable` 时，追踪组件才挂上它、设置 `<name>_revealableicon` 并安装 `OnFarRevealableIconCreated`。随后 `maprevealable` 命中公开或私人揭示源且需要新图标时，创建回调先调用 `SetAsProxyExcludingOwner`，再由组件调用 `TrackEntity`。 [安装条件](../../../raw/current/scripts/components/globaltrackingicon.lua#L42-L49) [创建回调](../../../raw/current/scripts/components/globaltrackingicon.lua#L13-L14) [公开路径](../../../raw/current/scripts/components/maprevealable.lua#L133-L145) [私人路径](../../../raw/current/scripts/components/maprevealable.lua#L158-L174)
- 宿主已有 `maprevealable` 时，保留其现有图标 Prefab 和回调。远侧已生成图标的所有者更新限于 `maprevealable.icon` 中 Prefab 名匹配的公开实例，现有私人实例保留各自设置。之后缺图标时可按该组件当前配置生成，未改过的默认 Prefab 为 `globalmapicon`。 [已有组件分支](../../../raw/current/scripts/components/globaltrackingicon.lua#L42-L49) [默认 Prefab](../../../raw/current/scripts/components/maprevealable.lua#L4-L11) [生成使用组件配置](../../../raw/current/scripts/components/maprevealable.lua#L133-L145) [私人实例路径](../../../raw/current/scripts/components/maprevealable.lua#L158-L174)
- `StopTracking()` 显式移除自己保存的全图、近侧代理并恢复宿主图标。它也卸下宿主的 `maprevealable`，包括追踪前已有的组件；组件的停止与移除路径清理自己生成的公开和私人图标。 [停止](../../../raw/current/scripts/components/globaltrackingicon.lua#L52-L71) [组件清理](../../../raw/current/scripts/components/maprevealable.lua#L253-L271) [公开实例移除](../../../raw/current/scripts/components/maprevealable.lua#L151-L155) [私人实例移除](../../../raw/current/scripts/components/maprevealable.lua#L98-L106)

| WX-78 接入 | 注册参数与实际消费 |
|---|---|
| 备用躯壳 | 用 `wx78_backupbody` 派生一对注册，所有者贴图 `wx78_backupbody_global`，其余使用基础 `wx78_backupbody`；地图远程换身查 `wx78_backupbody` 桶，真正在主模拟确认 `_target` 有效并校验 `activatable`。 [注册](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L1130-L1144) [动作](../../../raw/current/scripts/actions.lua#L6902-L6947) |
| 旋翼测绘机 | 用 `wx78_drone_scout` 派生一对注册，自己一侧有单独的全图与选中贴图，开启 `fogrevealer`、`alwaysoutsidevrs`。共用 hook 在全图坐标代理上安装 `GetDroneRange` 给后续侦察指令使用；选择动作先找图标，再通过地图界面事件切换选中态。 [注册与 hook](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L353-L373) [选择与后续动作入口](../../../raw/current/scripts/actions.lua#L6755-L6802) [选中事件](../../../raw/current/scripts/screens/mapscreen.lua#L581-L590) |

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `updatelooper` | 由跟踪函数在主模拟给坐标代理挂更新回调；基础图标可选择只定位一次，成对工厂的跟踪固定挂循环。 [[reference/components/updatelooper#关键接口]]。[基础](../../../raw/current/scripts/prefabs/globalmapicon.lua#L23-L29) [成对](../../../raw/current/scripts/prefabs/globalmapicon.lua#L191-L195) |
| `maprevealable`／`globaltrackingicon` | 前者按配置与揭示源创建及销毁图标，后者绑定全图与近侧图标，并在宿主原先缺组件时安装远侧配对。 [[reference/components/maprevealable#关键接口]]、[[reference/components/globaltrackingicon#关键接口]]。[揭示接线](../../../raw/current/scripts/components/maprevealable.lua#L110-L147) [追踪接线](../../../raw/current/scripts/components/globaltrackingicon.lua#L17-L49) |
| 球体传送目标、虫洞、测绘机 | 球体动作另读标签和坐标；虫洞与测绘机的地图装饰在 `MapScreen` 里按自己的桶查询。 [[reference/prefabs/wormholes#关联机制导航]]、[[reference/prefabs/wx78-scout-and-shadow-drones#旋翼测绘机]]。[球体装饰](../../../raw/current/scripts/screens/mapscreen.lua#L375-L389) [虫洞装饰](../../../raw/current/scripts/screens/mapscreen.lua#L241-L255) [测绘机装饰](../../../raw/current/scripts/screens/mapscreen.lua#L493-L501) |

## 常见陷阱与限制

- 同一个基础图标应只调用一次 `TrackEntity`。实现直接覆盖 `_target`、增加目标移除监听，且可挂更新组件；要换跟踪宿主，重建图标。成对工厂已有图标改所有者用对应 setter。 [基础跟踪](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29) [改所有者路径](../../../raw/current/scripts/components/globaltrackingicon.lua#L17-L40)
- 基础 `TrackEntity` 的 `icon` 与 `noupdate` 参数只适用于基础工厂。成对工厂的 `.MiniMapEntity` 在本地图标子实体上；图标资源和优先级在 `icondata` 中配置。`MakeGlobalTrackingIcons(name)` 即使能返回注册，构造实例时仍会直接索引 `data`；无自定义选项时传 `{}`。 [基础接口](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29) [成对接口](../../../raw/current/scripts/prefabs/globalmapicon.lua#L178-L195) [全图构造](../../../raw/current/scripts/prefabs/globalmapicon.lua#L334-L364) [可揭示构造](../../../raw/current/scripts/prefabs/globalmapicon.lua#L380-L412)

## 验证记录

- 源码审阅 2026-11-29，Steam build `26797476`。核对五个基础注册、跟踪和注销、原版代表性生成点、WX 成对工厂与地图消费链，以及宿主已有或缺少 `maprevealable` 时的创建和清理。五个内部注册的 `STRINGS.NAMES` 精确简中键无匹配，页面用职责描述。引擎的默认复制范围、雾层及 proxy 标志的内部绘制、VRS 原生实现和跨分片显示时序待核。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
