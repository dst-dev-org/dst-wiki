---
title: "月眼守卫（sentryward）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "核对月眼守卫为本分片玩家持续揭图的启动、坐标、跟踪图标和烧拆清理。"
aliases: ["sentryward", "sentryward_placer", "月眼守卫", "月眼守卫揭图", "月眼守卫烧毁", "Ocuvigil"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["prefabs/sentryward.lua", "prefabs/globalmapicon.lua", "components/maprevealer.lua", "components/maprevealable.lua", "components/lootdropper.lua", "prefabutil.lua", "standardcomponents.lua", "entityscript.lua", "actions.lua", "constants.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月眼守卫（sentryward）

## 快速判断

- 职责与适用：主模拟构造时自动开始公共揭图，以设施当前位置为中心向本分片玩家轮流调用地图揭示。建成时的事件负责摆放动画与声音。[宿主挂载](../../../raw/current/scripts/prefabs/sentryward.lua#L117-L125)、[建成回调](../../../raw/current/scripts/prefabs/sentryward.lua#L29-L33)、[公共轮询](../../../raw/current/scripts/components/maprevealer.lua#L40-L65)
- 优先使用：持续揭图看 `maprevealer`，迷雾中的跟踪图标看 `globalmapicon`，两者有独立入口。[跟踪图标](../../../raw/current/scripts/prefabs/sentryward.lua#L55-L62)、[揭示调用](../../../raw/current/scripts/components/maprevealer.lua#L79-L87)
- 重要副作用：烧焦停止后续揭示，移除跟踪图标并关闭自身地图图标。正在燃烧的宿主也以焦化标志保存。正常拆除则通过跟踪目标的移除事件清掉代理。[火态与存档](../../../raw/current/scripts/prefabs/sentryward.lua#L35-L53)、[焦化和图标](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[跟踪清理](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29)
- 修改边界：这个设施的主构造直接启动公共揭图。装取眼球启停的逻辑另见 [[reference/prefabs/deerclops-sentryward|冰眼结晶器]]。[月眼守卫挂载](../../../raw/current/scripts/prefabs/sentryward.lua#L117-L125)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sentryward` | `fn` 双端建网络、图标及动画并预置 `maprevealer` 标签。主模拟挂燃烧、热传播、`MakeHauntableWork`（空回调，不推进工作）、锤拆、掉落、检视和地图揭示 | 月眼守卫。魔法二级配方用 [[reference/prefabs/mooneye#兑换与配方|紫色月眼]] 1、罗盘 1、木板 2，配方最小间距 1.2、宿主智能布置半径 0.6。[双端构造](../../../raw/current/scripts/prefabs/sentryward.lua#L64-L96)、[主模拟构造](../../../raw/current/scripts/prefabs/sentryward.lua#L98-L127)、[配方](../../../raw/current/scripts/recipes.lua#L408)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L351890-L351892)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |
| `sentryward_placer` | 用 `MakePlacer` 注册的本地放置预览 | 使用 `sentryward` 动画资源和 `idle_full`。[返回注册](../../../raw/current/scripts/prefabs/sentryward.lua#L130-L131)、[本地预览生成](../../../raw/current/scripts/prefabutil.lua#L1-L19) |

## 关联机制导航

| 类型／对象 | 场景与接入 | 证据 |
|---|---|---|
| `maprevealer`、`maprevealable` | 设施自动成为公共揭示源。有接入的对象另按 `maprevealer` 标签查找附近的公共源 | [[reference/components/maprevealer#关键接口]]、[[reference/components/maprevealable#关键接口]]、[公开源消费者](../../../raw/current/scripts/components/maprevealable.lua#L189-L213) |
| `globalmapicon`、`fogrevealer` | 另厂通用图标代理，生成时启用雾中揭示标志，跟踪宿主地图图标与坐标 | [宿主生成](../../../raw/current/scripts/prefabs/sentryward.lua#L55-L62)、[代理构造与跟踪](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L69)、[另厂注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L424) |
| `burnable`、`propagator`、`workable`、`lootdropper`、`inspectable` | 小型可燃结构，主模拟负责燃烧停图、`MakeHauntableWork`（空回调，不推进工作）、检视及拆除 | [挂载](../../../raw/current/scripts/prefabs/sentryward.lua#L100-L123)、[默认燃烧](../../../raw/current/scripts/standardcomponents.lua#L166-L175)、[热传播](../../../raw/current/scripts/standardcomponents.lua#L202-L214)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |

## 揭图和图标的时序

- 新建即由组件开启，首轮随机等待不足 0.5 秒。每轮复制当时 `AllPlayers`，按 5 秒除以该轮人数轮流处理，有无效实体时跳过。最终要求玩家激活握手完成且有 `player_classified`，随后把守卫坐标传给引擎 `MapExplorer:RevealArea`；无玩家则等 5 秒重试。没有按守卫与玩家的距离筛选。[构造自启](../../../raw/current/scripts/components/maprevealer.lua#L1-L14)、[轮换和重排](../../../raw/current/scripts/components/maprevealer.lua#L16-L65)、[玩家侧门](../../../raw/current/scripts/components/maprevealer.lua#L79-L87)
- 地图边界要区分两个消费者。Lua 的 `RevealArea` 调用只传坐标，未在该调用提供半径。另一个 `maprevealable` 机制以目标附近的 `PLAYER_REVEAL_RADIUS`（30 单位）搜索公共揭示源，用于对象图标，不能拿作引擎实际揭图边缘。[揭图参数](../../../raw/current/scripts/components/maprevealer.lua#L79-L87)、[图标源搜索](../../../raw/current/scripts/components/maprevealable.lua#L189-L213)、[范围常量](../../../raw/current/scripts/constants.lua#L24)
- 主模拟另排零延时任务，未焦且无代理时生成 `globalmapicon`。代理复制守卫图标、跟踪其坐标，并监听宿主被移除；代理自己不保存。在无可步行地形的地图点上，灵魂跳跃可把迷雾代理用于定位，服务器仍要求被跟踪宿主有平台并把动作点调到平台中心，动作的灵魂条件照常检查。[调度](../../../raw/current/scripts/prefabs/sentryward.lua#L119-L125)、[代理设置](../../../raw/current/scripts/prefabs/sentryward.lua#L55-L62)、[代理跟踪与保存性质](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L69)、[地图点修正](../../../raw/current/scripts/actions.lua#L3623-L3659)、[动作门槛](../../../raw/current/scripts/actions.lua#L3602-L3615)

## 烧毁、拆除和读档

- 完全烧尽时结构默认流程打焦化标记，触发 `burntup` 后让宿主 `Stop()` 并删除代理，随后关闭自身图标、把工作量改为 1。保存正在燃烧或已焦都记焦化标志，读档重跑可燃组件的焦化回调，延时创建图标时也检查焦化。[宿主清理和保存](../../../raw/current/scripts/prefabs/sentryward.lua#L35-L62)、[焦化顺序](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[停止揭图](../../../raw/current/scripts/components/maprevealer.lua#L67-L77)
- 未焦时普通锤拆初始 4 工作量，完成后按配方逐项半数向上取整，常规返紫色月眼、罗盘和木板各 1，木质小型倒塌后移除。焦化时按四分之一逐项向上取整，本配方三种材料结果相同，另有 40% 抛木炭的分支。移除宿主会取消其未执行的刷新任务；代理按跟踪移除事件清掉。[锤拆](../../../raw/current/scripts/prefabs/sentryward.lua#L14-L27)、[工作量](../../../raw/current/scripts/prefabs/sentryward.lua#L108-L113)、[配方](../../../raw/current/scripts/recipes.lua#L408)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[返料和木炭](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[掉落入口](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[取消任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754)、[代理移除](../../../raw/current/scripts/prefabs/globalmapicon.lua#L23)

## 验证记录

- 源码审阅于 2026-11-21，Steam build `26474873`。核验主体、放置预览、建造材料、主模拟公共揭图、地图图标链与烧拆存读。
- 游戏未运行。未测引擎揭图图形边缘、跨分片表现、地图界面视觉与玩家登出重入的实机时点。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents hunk 复核，改正两处 `MakeHauntableWork` 可推进工作的表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
