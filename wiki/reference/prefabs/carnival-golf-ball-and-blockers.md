---
title: "嘉年华高尔夫球与放置阻挡器"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "从落球器生成、挥杆与机关施力追到滚动、进洞和越界回位，并按布置判定区分两种嘉年华放置阻挡器。"
aliases: ["carnivalgame_golfball", "carnivalgame_placementblocker", "carnivalgame_placementblocker_golfgame", "高尔夫球", "高尔夫球越界回位", "嘉年华放置阻挡器", "球场占地"]
tags: [prefab, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/carnivalgame_golfball.lua", "prefabs/carnivalgame_placementblocker.lua", "prefabs/carnivalgame_golf_tee.lua", "prefabs/carnivalgame_golf_hole.lua", "prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_common.lua", "prefabs/carnival_plaza.lua", "prefabs/carnivalgame_herding.lua", "standardcomponents.lua", "components/golfable.lua", "components/golfpropitem.lua", "components/map.lua", "components/birdspawner.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 嘉年华高尔夫球与放置阻挡器

## 快速判断

- **职责与适用**：高尔夫球是落球器抛出的可击打世界实体。两种放置阻挡器是带网络的占位实体，供各自的放置查询消费。球的简中键是 `STRINGS.NAMES.CARNIVALGAME_GOLFBALL`。[球名](../../../raw/current/scripts/languages/chinese_s.po#L343030-L343032) [落球](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L113-L133) [占位工厂](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L1-L48)
- **优先使用**：敲击球用 `golfable:OnHit` 的持杆路径。机关先改物理速度，再通知 `golfable:OnExternalPhysics`。[两种回调](../../../raw/current/scripts/components/golfable.lua#L65-L79)
- **重要副作用**：实杆击球会记下当前位置作为越界回位点，停球时才检查越界。球在近地面且满足水平距离、速度阈值后，向旗洞派发得分事件或向虫洞派发入洞事件。旗洞的胜局确认还取决于 7 帧后的球场任务状态。[挥杆](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L121-L145) [滚动](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L53-L104) [入洞事件](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L37-L49) [胜局确认](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L91)
- **修改边界**：占地要检查实际放置筛选和实体标签。球的客户端遮挡排序属于表现，滚动物理、洞口及回位由主模拟处理。[放置清点](../../../raw/current/scripts/components/map.lua#L263-L278) [球构造](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L253-L304)

## 注册与构造

`prefablist.lua` 分别列有球场墙、高尔夫球、障碍与放置阻挡器这四个加载条目。活动商店和球区配方的启用链见 [[reference/prefabs/carnival-golf-course-shapes#自定义球场与落点|自定义球场与落点]]。[球场墙](../../../raw/current/scripts/prefablist.lua#L228) [球](../../../raw/current/scripts/prefablist.lua#L230) [障碍](../../../raw/current/scripts/prefablist.lua#L232) [阻挡器](../../../raw/current/scripts/prefablist.lua#L235)

| 注册名 | 工厂与组件 | 专属配置 |
|---|---|---|
| `carnivalgame_golfball` | `fn` 共用 Transform、AnimState、SoundEmitter、Network、`golfable` 标签及 `updatelooper`。主模拟装 `inspectable`、`golfable`，由 `MakeHauntable` 装 `hauntable` | 球体半径 `0.2`，`MakeGolfBallPhysics` 配质量 `1`、摩擦 `0.06`、阻尼 `0` 和弹性 `0.9`，碰撞组 `ITEMS`、掩码 `WORLD`。动画 bank/build 同注册名，叠加 `carnival_streamer`。[注册](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L309) [构造](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L253-L304) [物理](../../../raw/current/scripts/standardcomponents.lua#L759-L767) [作祟](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090) |
| `carnivalgame_placementblocker` | `fn` 共用 Transform、Network，主模拟设 `persists=false` | 标签为 `NOCLICK`、`DECOR`、`carnivalgame_part`。广场和赶鸡站体通过公共工厂生成，设为各自的子实体并赋局部坐标。[构造](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L1-L19) [注册](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L47-L48) [公共生成](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L315-L319) [广场](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L444-L446) [赶鸡](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L266-L268) |
| `carnivalgame_placementblocker_golfgame` | `fn_golfgame` 同样以 Transform、Network 为共用构造，主模拟设 `persists=false` | 标签为 `NOCLICK`、`carnivalgame_part`、`birdblocker`、`childdeployblocker`。主端球场对局部整数网格逐点生成，挂到球场并设置 `proxy_destroy_entity`。网格 X 为 `-8..8`、Z 为 `-6..6`，两个端点均包含，共 `221` 个点。[构造](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L22-L43) [注册](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L47-L48) [网格](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L39-L49) [生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L873-L879) |

## 入洞与回位

1. **开球与挥杆**。`SetupGolfBall` 生成球后设 `golfgame`、`persists=false` 与 `irreplaceable`，动态加 `golfpropitem`，填写球场世界坐标 XZ 边界和发球方向前方一单位的回位点，随即关掉组件的周期更新，再设初始位置与速度并通知球。`golfable:OnHit` 以占用球的球杆为条件写水平速度，继而回调 `OnHit`；球在有 `club` 参数时才覆盖回位点。机关通过 `OnExternalPhysics` 传 `club=nil`。球更新期间有 `NOCLICK`；转盘推球触发暂时零摩擦并把 `frictiondelay` 设为 `FRAMES`，进入近地面分支后才推进这段延时。[发球初始化](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L113-L133) [击打组件](../../../raw/current/scripts/components/golfable.lua#L65-L79) [球侧回调](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L121-L145) [延时恢复](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L107-L118)
2. **近地面找洞**。若 `y + vy * dt * 1.5 >= 0.05` 或 `vy > 0.1`，只隐藏地面符号，跳过找洞分支。近地面时在 `0.24` 半径搜带 `golfhole` 的实体，水平距离严格小于 `0.05` 且水平速度严格小于 `0.75` 时停球、移到洞心、取消滚动回调。检测到洞但未达入洞阈值时，先减小原水平速度，再加入朝洞心的速度项。[搜索半径](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L19-L21) [滚动分支](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L53-L96) [阈值](../../../raw/current/scripts/tuning.lua#L9606-L9609)
3. **旗洞得分事件与胜局确认**。达到近地面、距离和速度条件后，`OnEnterHole` 设 `_inhole=true`。旗洞 `carnivalgame_golf_hole` 分支显示球的 `FX`、派发 `ms_ongolfscored`，球的 `ball_in` 播完后移除球。旗洞接到事件立即播放 `hole_hit` 与音效，并安排 `7 * FRAMES` 后调用 `FinishGame`。届时旗洞仍关联球场且其 `_minigametask` 仍存在，才设胜局并调用 `FlagGameComplete`；该流程调用 `OnStopPlaying` 计算结算分。自定义球场、缺少球座或尚未设胜局时结算分为 `0`。旗洞的完整计分入口见 [[reference/prefabs/carnivalgame-golf-hole#进洞判定|进洞判定]]。[球的入洞分支](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L37-L49) [旗洞监听](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L216-L218) [旗洞表现与延时](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L74-L91) [结束流程](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L59-L68) [结算调用](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L315-L323) [分数门禁](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L241-L261)
4. **虫洞暂存与吐球**。两种虫洞分支隐藏球的 `FX`、向洞口派发 `ms_golfballentered`，`ball_in` 播完隐藏球。虫洞随后调用 `SpitOutAt`，显示球并取消旧结束回调，传送到洞口上方 `0.1`，赋随机方向速度并恢复滚动。球座清理在 `_inhole` 时保留球实体并清掉自己的引用。洞口找出口和关闭规则见 [[reference/prefabs/carnival-golf-obstacles#虫洞与弹板|虫洞与弹板]]。[吞球](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L45-L49) [出洞重置](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L29-L34) [吐球](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L149-L170) [球座清理](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L153-L168)
5. **无洞时停球并检查越界**。当近地面、无附近洞、水平速度平方 `< 0.01` 且 `frictiondelay == nil`，先停物理、暂停动画、清 `NOCLICK` 和滚动回调，再由已配置的 `golfpropitem:CheckTeleport()` 检查矩形 XZ 边界。越界时生成 `carnival_confetti_fx`，把球移动到记录的 XZ 和 `y=0`，未设回位坐标的一轴使用该轴的区间中点。落球器停掉了周期更新，球飞行中越界与停球后回位是两个时点。[停球](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L13-L16) [消费](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L97-L104) [组件](../../../raw/current/scripts/components/golfpropitem.lua#L28-L76) [初始化停更新](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L127-L133)

## 放置阻挡器的消费条件

| 消费路径 | 实际判定 |
|---|---|
| 广场和赶鸡站套装 | 两种套装各有一个 `CountEntities(..., {"carnivalgame_part"}) == 0` 门禁，查询半径分别为 `8`、`10`。普通占位实体带 `DECOR`，仍进入这条显式标签计数。[广场](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L452-L465) [赶鸡](../../../raw/current/scripts/prefabs/carnivalgame_herding.lua#L278-L291) |
| 通用 `Map:IsDeployPointClear` | 默认标签列表排除 `DECOR`。高尔夫占位实体保留在默认搜索中，`childdeployblocker` 允许已挂父实体的占位对象参与可见性、间距等后续判断。[默认过滤](../../../raw/current/scripts/components/map.lua#L189-L192) [逐项判断](../../../raw/current/scripts/components/map.lua#L263-L278) |
| 球区配方与球场套装 | 球场墙和场内障碍配方传自定义忽略列表，含 `carnivalgame_part`，所以能在占位网格上评估布置。新球场套装先在半径 `10.2` 的查询结果中检查矩形有无未被过滤的实体，普通占位实体因 `DECOR` 被跳过，高尔夫占位实体保留在候选中。接着对旋转后的 `221` 个网格点逐点调用 `IsAboveGroundAtPoint`，最后调用通用 `Map:CanDeployAtPoint`。[场内过滤](../../../raw/current/scripts/recipes.lua#L1269-L1298) [障碍落点](../../../raw/current/scripts/recipes.lua#L1381-L1382) [套装矩形检查](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L898-L917) [网格与通用部署](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L921-L930) [通用入口](../../../raw/current/scripts/components/map.lua#L316-L320) |
| 鸟生成落点 | `birdspawner:GetSpawnPoint` 拒绝 `4` 半径内存在 `birdblocker` 的候选点。此标签在两种占位实体中由高尔夫版本设置。[鸟落点](../../../raw/current/scripts/components/birdspawner.lua#L461-L475) [标签](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L28-L33) |

## 关联机制导航

| 对象 | 接线与范围 |
|---|---|
| 落球器、旗洞与推杆 | 球座生成及清理球，旗洞订阅得分，推杆经 `golfclub` 进入 `golfable` 的占用与挥杆接口。见 [[reference/prefabs/carnivalgame-golf-tee#击球入口与记分|开球和挥杆]]、[[reference/prefabs/carnivalgame-golf-hole#进洞判定|进洞判定]]、[[reference/prefabs/event-and-carnival-gear#推杆golfclubreticule-与-tee-生成|推杆]]。[击打组件](../../../raw/current/scripts/components/golfable.lua#L37-L79) |
| 球场墙与遮挡排序 | `updatelooper` 的 `PostUpdateSorter` 只装在非专用服进程。主模拟还要求本地玩家距球小于 `30`。在 `0.9` 范围查 `golfshape` 并消费其 `golfsortfn` 和 `sortoffs`，设置动画排序偏移。见 [[reference/prefabs/carnival-golf-course-shapes#关联机制导航|球场墙分片]]。[排序](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L186-L237) [安装](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L277-L280) |
| 碰撞音效 | 主模拟的物理回调在球滚动、两实体有效、同一对端尚未处于冷却的情况下播放 `obstacle_hit`，同一对端的标记 `0.2` 秒后清理。[消费](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L241-L249) [安装](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L291-L292) |

## 验证记录

- 源码审阅：Steam buildid 26797476 的三个注册、构造、球状态及回位链，普通占位与球场网格的生成和主要消费者。
- 未覆盖：引擎碰撞掩码组合的实际弹道，以及其他自定义放置过滤器的占位结果。
- 游戏运行：未运行，未实测击球、越界、洞口和占地检查。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-golf-index|嘉年华迷你高尔夫]]。
