---
title: "熔炉远古大门、看台与场地设施"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位熔炉远古大门、场心、看台、格栅和掉落标记的布局、端分工与公共效果。"
aliases: ["lavaarena_portal", "lavaarena_keyhole", "lavaarena_portal_activefx", "lavaarena_center", "lavaarena_crowdstand", "lavaarena_groundtargetblocker", "lavaarena_spectator", "lavaarena_teambanner", "lavaarena_floorgrate", "lavaarena_lootbeacon", "远古大门", "远古锚", "熔炉场心", "熔炉看台", "熔炉格栅", "熔炉战利品光标"]
tags: [prefab, fx, worldgen, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_portal.lua", "prefabs/lavaarena_center.lua", "prefabs/lavaarena_crowdstand.lua", "prefabs/lavaarena_floorgrate.lua", "prefabs/lavaarena_lootbeacon.lua", "prefabs/lavaarena.lua", "prefabs/player_common_extensions.lua", "map/static_layouts/events/lava_arena.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "components/map.lua", "components/inspectable.lua", "components/spellcaster.lua", "fx.lua", "prefabs/fx.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉远古大门、看台与场地设施

## 快速判断

- 职责与适用。远古大门 `lavaarena_portal` 是固定场地使用的入口实体，远古锚 `lavaarena_keyhole`、门激活 FX 属同一注册族。场心、看台、施法点阻挡、格栅及掉落标记分别提供场地注册、边界或表现入口。[门族注册](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L143-L145) [布局中的门与场心](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L250-L287) [看台族注册](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L255-L258)
- 优先使用。查固定布局与玩家出生，见 [[reference/prefabs/lavaarena-world#固定布局与出生坐标|固定布局与出生坐标]]。刷怪点和波次归 [[reference/prefabs/lavaarena-wave-stages|熔炉波次阶段与熔炉传送门]]。
- 重要副作用。看台在本地父挂阻挡实体，静态布局另有联网阻挡 Prefab。两者都把半径登记到地图的地面目标判定，点施法等消费者会读取。[本地阻挡](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L64-L75) [联网阻挡](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L235-L246) [地面目标判定](../../../raw/current/scripts/components/map.lua#L227-L236) [点施法检查](../../../raw/current/scripts/components/spellcaster.lua#L166-L175)
- 修改边界。门的主端激活、场心登记的监听、观众编排与掉落标记的激活需查活动装配链。公共构造可核对注册、同步及明确的调用。[门接线](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L74-L78) [场心事件](../../../raw/current/scripts/prefabs/lavaarena_center.lua#L13-L17) [看台接线](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L173-L177) [标记接线](../../../raw/current/scripts/prefabs/lavaarena_lootbeacon.lua#L26-L30)

## 注册与构造

| 注册名与类别 | 构造与端分界 | 生成入口及证据 |
|---|---|---|
| `lavaarena_portal`（远古大门） | 联网布景实体。非专服先创建本地落地影子，主模拟在 `SetPristine` 后交活动模块。 | 静态布局直接放置，和主出生标记同坐标。[注册](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L143) [构造](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L49-L78) [布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L239-L259) |
| `lavaarena_keyhole`（远古锚） | 联网实体，构造时隐藏 `key` 图层；主模拟加 `inspectable` 并禁持久化。 | 大门依赖项，活动端生成及挂接待核。[注册](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L144) [构造](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L83-L109) [依赖](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L8-L10) |
| `lavaarena_portal_activefx` | 联网动画，公共段播 `portal_pre`，主模拟追加 `portal_loop` 并禁持久化。 | 大门依赖项；公开工厂没有放置或启停调用。[注册](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L145) [构造](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L114-L138) [依赖](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L8-L10) |
| `lavaarena_center` | 隐藏的联网 `CLASSIFIED` 标记，主模拟向世界推送 `ms_register_lavaarenacenter`，负载是自身。 | 静态布局放置；看台会从世界事件组件查询场心坐标，公共树未命中登记监听。[工厂与注册](../../../raw/current/scripts/prefabs/lavaarena_center.lua#L1-L22) [布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L276-L283) [场心读取](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L91-L99) |
| `lavaarena_crowdstand` | 联网 `CLASSIFIED` 看台宿主，有宽高 netvar 与附属本地阻挡。非专服延迟到零时任务生成装饰；主模拟调用 `stand_postinit`。 | 固定布局给出看台与 `data.stand_width`、`data.stand_height`。[注册](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L255) [构造](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L151-L177) [布局实例](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L1485-L1494) |
| `lavaarena_groundtargetblocker` | 独立的联网点阻挡实体，不休眠，设 `FX` 标签及阻挡半径 8。 | 世界依赖与布局都有该注册；看台构造另行创建不联网的阻挡子实体。[注册](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L258) [构造](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L235-L246) [看台附属形态](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L64-L75) [布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L1521) |
| `lavaarena_spectator` | 联网观众布景，公共段设 `DECOR`、`NOCLICK` 并循环待机；主模拟交 `spectator_postinit`。 | 看台依赖项。公共快照未命中固定布局条目或字面生成调用。[注册](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L257) [构造](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L208-L230) [依赖](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L11-L16) |
| `lavaarena_teambanner` | 联网队旗，播放 `lavaarena_banner` 的 `idle`，带 `DECOR`、`NOCLICK`。 | 看台依赖且固定布局有旗帜记录。看台角上的本地旗帜由另一工厂直接建实体。[注册](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L256) [队旗](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L182-L199) [布局](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L1499-L1517) [本地旗](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L18-L34) |
| `lavaarena_floorgrate` | 联网格栅装饰。非专服额外创建本地岩浆动画子实体，主模拟写速度并驱动余烬任务。 | 固定布局直接放置，另依赖 `ember_short_fx`。[注册](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L96) [端分工](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L73-L91) [布局实例](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L517) [依赖](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L8) |
| `lavaarena_lootbeacon` | 联网且默认隐藏、不可点击的掉落标记，动画使用 `lavaarena_item_pickup_fx`。主模拟交活动模块。 | 世界声明依赖，公开布局未列该对象。触发与物品关联待活动实现。[注册](../../../raw/current/scripts/prefabs/lavaarena_lootbeacon.lua#L35) [构造](../../../raw/current/scripts/prefabs/lavaarena_lootbeacon.lua#L6-L30) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L38) |

简中游戏名按 `STRINGS.NAMES.LAVAARENA_PORTAL` 和 `STRINGS.NAMES.LAVAARENA_KEYHOLE` 分别取「远古大门」和「远古锚」。其余本页对象的精确 `NAMES` 键未匹配简中译文，使用注册名或职责描述。[远古大门](../../../raw/current/scripts/languages/chinese_s.po#L347365-L347367) [远古锚](../../../raw/current/scripts/languages/chinese_s.po#L347345-L347347)

简中「远古大门」也用于中庭的 `atrium_gate` 和暴食的 `quagmire_portal`。按场景与注册名区分三个对象。[[reference/prefabs/atrium-landmarks#远古大门|中庭远古大门]] [[reference/prefabs/quagmire-portal-and-keys#注册与构造|暴食远古大门]] [中庭译名](../../../raw/current/scripts/languages/chinese_s.po#L341655-L341657) [暴食译名](../../../raw/current/scripts/languages/chinese_s.po#L350870-L350872)

## 关联机制导航

### 远古大门与场心

- 远古锚的 `inspectable` 为主端直接组件；检查描述可由组件按宿主和当前观察者取值。大门依赖列表另含玩家登场 FX `lavaarena_portal_player_fx`，其表现见 [[reference/prefabs/lavaarena_portal_player_fx|熔炉登场、复活与场景余烬特效]]。本地影子 `CreateDropShadow` 通过 `entity:SetParent` 关联大门，初始化时禁持久化。[检查组件安装](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L101-L109) [检查组件入口](../../../raw/current/scripts/components/inspectable.lua#L53-L74) [依赖声明](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L8-L10) [影子父挂](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L23-L44)
- 场心在工厂内发事件。用 `SpawnSaveRecord` 载入时，先调用 `SpawnPrefab`，再设置位置，之后才恢复持久化数据。同步事件监听者若当场读位置需注意这一时序。看台在非专服的延后任务里计算装饰朝向，同时是主模拟时读取 `TheWorld.components.lavaarenaevent:GetArenaCenterPoint()` 并按 90° 档计算，纯客户端用 `inst.Transform:GetRotation()` 取任务执行时的值。宿主朝向写入和客户端何时读到该值仍待核验。[登记时序](../../../raw/current/scripts/prefabs/lavaarena_center.lua#L9-L19) [场地记录载入链见熔炉世界](../../../raw/current/scripts/gamelogic.lua#L613-L619) [记录实例化及落位](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [看台排任务与主端接线](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L160-L177) [装饰旋转计算](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L91-L111) [装饰实体旋转写入](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L80-L84)
- `DoActualRezFromCorpse` 清除玩家的尸体状态后也读取世界的 `lavaarenaevent`。组件存在且 `IsIntermission()` 返回假值时，给复活的玩家加 `NOCLICK`，随后发出 `ms_respawnedfromghost`。该组件的安装处和间歇期判定待活动实现核验。[尸体复活入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L433-L438) [组件条件与标签](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L474-L479)

### 看台尺寸与地面目标

- 看台宽高是初值均为 1 的 `net_tinybyte`。本地装饰任务按 `stand_height * 4 + 1`、`stand_width * 4 + 1` 计算两个轴的尺寸，再布置旗、护栏和装饰图层。布局数据给出尺寸，应用布局字段及生成联网观众的行为须追活动端 `stand_postinit`。[初始化](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L160-L177) [尺寸换算](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L99-L111) [布局属性](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L1485-L1494)
- 两种阻挡实体都调 `SetGroundTargetBlockerRadius(8)`。该接口写入半径并加 `groundtargetblocker` 标签，同时登记地图查询所需最大半径。普通 `Map:IsGroundTargetBlocked(pt)` 检查半径会再加默认间隙 0.5，比较平方距离时用严格小于；点施法可据此拒绝落点。这条链描述地面目标校验，场地地块碰撞另见 [[reference/prefabs/lavaarena-world#注册与构造|世界碰撞回调]]。[两工厂](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L64-L75) [独立阻挡](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L235-L246) [登记接口](../../../raw/current/scripts/entityscript.lua#L884-L892) [最大半径](../../../raw/current/scripts/components/map.lua#L32-L34) [查询与间隙](../../../raw/current/scripts/components/map.lua#L227-L236) [点施法消费者](../../../raw/current/scripts/components/spellcaster.lua#L166-L175)

### 格栅的岩浆与余烬

- 格栅隐藏主动画的岩浆层，非专服用本地岩浆子实体播放该层。主模拟给 `_lavaspeed` 写入 0–7 的随机整数后立即应用，纯客户端监听 `lavaspeeddirty`。当子实体存在时，消费值为 `_lavaspeed * 0.4 / 7 + 0.8`，作用于岩浆子动画的播放倍速。[本地岩浆工厂](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L11-L35) [公式](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L44-L46) [网络值与端分界](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L69-L89)
- 主模拟以 `21.1 + math.random() * 9` 秒为余烬周期，首延迟取 `math.random() * 30` 秒。每次取用 `ember_short_fx` 的联网代理并父挂格栅，主模拟安排代理在 1 秒后回池。非专服延后从本地池取动画实体，有代理父实体时挂到同一父实体，动画队列播完由 `animqueueover` 触发本地表现回池。[回收分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9) 格栅经过 `EntityScript:Remove()` 时会取消自己的周期任务，原生父挂提前级联移除仍待实测。[任务与生成](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L88-L91) [代理父挂](../../../raw/current/scripts/prefabs/lavaarena_floorgrate.lua#L40-L41) [余烬注册数据](../../../raw/current/scripts/fx.lua#L877-L887) [联网代理与本地排程](../../../raw/current/scripts/prefabs/fx.lua#L178-L187) [主端代理回收](../../../raw/current/scripts/prefabs/fx.lua#L201-L203) [本地动画与同父挂接](../../../raw/current/scripts/prefabs/fx.lua#L90-L110) [动画回收](../../../raw/current/scripts/prefabs/fx.lua#L159) [格栅任务清理](../../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 常见陷阱与限制

- 按加载器的实际命名，快照缺少 `lavaarena_event_server/prefabs/lavaarena_portal.lua`、`lavaarena_event_server/prefabs/lavaarena_crowdstand.lua`、`lavaarena_event_server/prefabs/lavaarena_lootbeacon.lua`。因此可确认门、看台、观众和掉落标记会从各主端工厂请求活动初始化；远古锚与门 FX 的生成条件、进场传送、场心事件监听、观众编排、标记显示与掉落顺序仍需活动实现核实。相关生成入口在公共 Lua、布局、公共 FX 表按精确名及注册族检索。[加载命名](../../../raw/current/scripts/entityscript.lua#L77-L86) [门请求](../../../raw/current/scripts/prefabs/lavaarena_portal.lua#L78) [看台请求](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L177) [观众请求](../../../raw/current/scripts/prefabs/lavaarena_crowdstand.lua#L230) [标记请求](../../../raw/current/scripts/prefabs/lavaarena_lootbeacon.lua#L30)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。短余烬联网代理在主模拟约 1 秒后回池，本地表现在动画队列结束后回池。仅静态核对，未实机测试。
- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 10 项注册、固定布局消费者、看台的两个点阻挡入口、格栅同步、余烬任务和清理，以及尸体复活流程对 `lavaarenaevent:IsIntermission()` 的条件读取和 `NOCLICK` 标签分支。
- 快照缺少活动包，`lavaarenaevent` 的安装处、间歇期判定及动态活动消费者未核验。实体原生父挂销毁行为和资源实物亦未核验。
- 未运行游戏。远古大门进场、看台朝向、格栅表现和掉落标记均无本页运行记录。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
