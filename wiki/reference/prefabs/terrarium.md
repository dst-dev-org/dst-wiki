---
title: "盒中泰拉（terrarium）"
created: 2026-11-17
updated: "2026-12-20"
type: prefab
summary: "盒中泰拉受世界选项 SPAWN_EYEOFTERROR 控制，白天激活后等入夜召唤，喂梦魇燃料可切到双子战。天亮常规退场进 limbo 待返场，盒子仍持有首领或协调器引用并收到监听的结束或移除事件时进冷却，双子跨天重置也可触发。"
aliases: ["terrarium", "盒中泰拉", "泰拉盒", "眼魔盒", "恐怖之眼盒", "双子盒", "crimson terrarium"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/terrarium.lua", "prefabs/eyeofterror.lua", "tuning.lua", "worldsettings_overrides.lua", "entityreplica.lua", "components/worldsettingstimer.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 盒中泰拉（terrarium）

> 本页是原版实现入口，只覆盖宿主 `terrarium` 的工厂、状态机与门禁。召唤光柱 `terrarium_fx` 见 [[reference/prefabs/terrarium_fx]]；显眼箱子宿主 `terrariumchest` 的沙棺 FX 见 [[reference/prefabs/terrariumchest_fx]]，两者是不同注册、不同宿主，别混淆。

## 快速判断

- 职责与适用：盒中泰拉是"以眼还眼"（Eye For An Eye）世界事件的可交互物品：可被触摸激活／关闭（`activatable`）、可被喂梦魇燃料（`trader`）、带 `worldsettingstimer` 的 cooldown 计时。它负责**状态机与门禁**，Boss（`eyeofterror`／`twinmanager`）与光柱（`terrarium_fx`）由它按条件生成。工厂在 [L520-L619](../../../raw/current/scripts/prefabs/terrarium.lua#L520-L619)、注册在 [L646](../../../raw/current/scripts/prefabs/terrarium.lua#L646)。
- 优先使用：查"盒中泰拉怎么召唤眼魔／为什么白天不出／红盒有什么不同／cooldown 怎么算"到本页；光柱动画与清理读 [[reference/prefabs/terrarium_fx]]，首领和掉落读 [[reference/prefabs/eyeofterror|恐怖之眼与双子魔眼]]。
- 重要副作用：进入召唤会切 `is_on`、把自身设成不可拾取／不可激活／不可交易并生成光柱（[StartSummoning](../../../raw/current/scripts/prefabs/terrarium.lua#L203-L243)）；按 `TUNING.SPAWN_EYEOFTERROR` 决定能否激活与过 cooldown；喂梦魇燃料转 crimson 并生成 `shadow_despawn`（[ItemGet](../../../raw/current/scripts/prefabs/terrarium.lua#L407-L411)）。
- 修改边界：只覆盖 `terrarium` 注册的组件装配、三计时、昼夜／交易／作祟分支与存读档三段；`terrarium_fx` 工厂、`eyeofterror`／`twinmanager` 战斗、`scenarios/chest_terrarium`、世界生成布点与 FX 内容不展开。本页需整体保留激活→召唤→Boss→冷却的门禁链、昼夜双向分支与 `is_loading` 读档旁路，拆开会丢失状态与时序约束。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `terrarium` | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Light／DynamicShadow／Network、Light 初值 `radius=0`／`EnableClientModulation`、DynamicShadow 初始禁用 → MakeInventoryPhysics、tag `irreplaceable`／`trader`／`alltrader`、`GetActivateVerb`、三个 netvar（`_lightframe`／`_iscrimson`／`_islighton`）→ `SetPristine`；非主模拟监听 `lightdirty` 早退；主模拟挂 7 组件、3 计时桥接、世界监听与存读档 | 单一注册，运行时三形态：normal／crimson／cooldown（图标与动画切换）；[L520-L619](../../../raw/current/scripts/prefabs/terrarium.lua#L520-L619)、[注册](../../../raw/current/scripts/prefabs/terrarium.lua#L646) |
| `terrarium_fx` | 同文件末尾另一工厂，另有专页 | 召唤光柱，本页只在导航列出，不展开；[工厂](../../../raw/current/scripts/prefabs/terrarium.lua#L621-L644)、[注册](../../../raw/current/scripts/prefabs/terrarium.lua#L647) |

**名称**：`STRINGS.NAMES.TERRARIUM`＝"盒中泰拉"（msgid "Terrarium"，[po](../../../raw/current/scripts/languages/chinese_s.po#L353164-L353167)）。注册名逐字取自首个实参，与文件名一致；`terrarium_fx` 无官方 `NAMES` 键，其"召唤光柱"是已核验效果描述（见专页）。

**生成入口**：本页未逐文件统计世界生成布点；`terrarium` 的世界投放由地图／场景侧处理（相关亮点箱场景见 [[reference/prefabs/terrariumchest_fx]]），本页只核验运行时工厂与消费链，不把依赖声明当生成点。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：activatable` | `OnActivate` 切 `TurnOn`／`TurnOff`；`quickaction=true`；`inactive = TUNING.SPAWN_EYEOFTERROR` | 主模拟；世界选项关闭时不可激活 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L602-L605)、[回调](../../../raw/current/scripts/prefabs/terrarium.lua#L415-L421) |
| `组件：trader` | `SetAbleToAcceptTest`／`onaccept = ItemGet`／`acceptnontradable=true`；只接受 `nightmarefuel`，cooldown 中或已 crimson 则拒 | 主模拟；交易在激活／召唤期被禁用 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L607-L610)、[门禁](../../../raw/current/scripts/prefabs/terrarium.lua#L395-L411) |
| `组件：timer` | `summon_delay`／`warning` 两枚，`timerdone → TimerDone` 分发 | 主模拟；`summon_delay` 夜间开启时起，`warning` 召唤前 10 秒 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L591-L592)、[分发](../../../raw/current/scripts/prefabs/terrarium.lua#L443-L452) |
| `组件：worldsettingstimer` | `AddTimer("cooldown", EYEOFTERROR_SPAWNDELAY, SPAWN_EYEOFTERROR)`；`getstatus` 与恢复分支读 `ActiveTimerExists("cooldown")` | 主模拟；第三参数决定计时是否启用 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L588-L589)、[读取](../../../raw/current/scripts/prefabs/terrarium.lua#L156)、[结束](../../../raw/current/scripts/prefabs/terrarium.lua#L372-L376) |
| `组件：inventoryitem` | `SetOnPutInInventory`→`TurnOff`，`SetOnDroppedFn`→禁动态阴影，`SetSinks(true)` | 主模拟；入包即关闭 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L594-L597) |
| `组件：hauntable` | 仅 `SetHauntValue(TUNING.HAUNT_TINY)`，未另设作祟回调 | 主模拟；只设惊吓值，不弹飞／点燃 | [挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L599-L600) |
| `Replica／同步：netvar` | `_lightframe`(smallbyte)／`_iscrimson`／`_islighton`(bool) 共用一个 `lightdirty` 事件；主模拟赋值，非主模拟在 `OnLightDirty` 里驱动亮度／颜色 | 端界：`SetPristine` 前声明，非专用端才跑颜色 tween | [声明](../../../raw/current/scripts/prefabs/terrarium.lua#L559-L562)、[客户端监听](../../../raw/current/scripts/prefabs/terrarium.lua#L568-L571)、[dirty](../../../raw/current/scripts/prefabs/terrarium.lua#L68-L85) |
| `世界监听：isnight` | `WatchWorldState("isnight", on_night)`；入夜起 `summon_delay`，天亮取消警告或通知首领离场，两支均不直接开启冷却 | 主模拟；布尔状态两个方向都会触发回调 | [注册](../../../raw/current/scripts/prefabs/terrarium.lua#L616)、[回调](../../../raw/current/scripts/prefabs/terrarium.lua#L378-L391)、[结束监听](../../../raw/current/scripts/prefabs/terrarium.lua#L574-L579) |
| `Prefab：terrarium_fx` | `StartSummoning` 生成并父挂，`TurnOff` 播退场后定时删 | 主模拟；光柱自身无玩法逻辑，见专页 | [生成](../../../raw/current/scripts/prefabs/terrarium.lua#L216-L221)、[关闭](../../../raw/current/scripts/prefabs/terrarium.lua#L271-L277) |
| `Prefab：eyeofterror`／`twinmanager` | `spawn_eye_prefab` 按 crimson 选一，随机挑一名玩家旁落点，安排 `arrive`／`flyback` 并发 `set_spawn_target` | 主模拟。普通盒直接安排单眼，红盒向协调器发事件，由它安排双子 | [[reference/prefabs/eyeofterror#召唤退场与变身|首领和协调器]]。[选工厂](../../../raw/current/scripts/prefabs/terrarium.lua#L327-L333)、[生成](../../../raw/current/scripts/prefabs/terrarium.lua#L336-L370) |
| `Prefab：shadow_despawn` | `ItemGet` 转 crimson 与 `OnBossFightOver` 收尾各生成一次 | 主模拟；纯表现 | [交易](../../../raw/current/scripts/prefabs/terrarium.lua#L407-L411)、[结束](../../../raw/current/scripts/prefabs/terrarium.lua#L295-L315) |
| `API／数据：SPAWN_EYEOFTERROR` | 世界选项决定 `activatable.inactive`、cooldown 计时启用、读档是否 `TurnOn`；世界设置 `eyeofterror=never` 时置 false | 服务端；默认 true | [tuning](../../../raw/current/scripts/tuning.lua#L6387)、[overrides](../../../raw/current/scripts/worldsettings_overrides.lua#L451-L455) |

## 关键流程

### 激活到召唤的门禁链

1. `OnActivate` 切 `is_on`：`TurnOn` 只对未开启者生效，置 `inactive=true`（便于关闭）、`trader.enabled=false`，播放 `activate`／`activated_idle` 与 `shimmer` 声；**若当时是夜晚**，起或校正 `summon_delay`（`TUNING.TERRARIUM_SUMMON_DELAY`＝5 秒，剩余不足 1 秒则设为 1 秒）；白天只置 `is_on`，不启动计时（[L161-L195](../../../raw/current/scripts/prefabs/terrarium.lua#L161-L195)、[数值](../../../raw/current/scripts/tuning.lua#L6390-L6391)）。
2. `summon_delay` 到期 → `StartSummoning`：仅当 `is_on`＋夜晚＋无光柱＋无 `summon_delay` 计时（或读档旁路）才进入；把自身切成不可拾取／不可激活／不可交易，生成 `terrarium_fx` 父挂，延迟 7 帧开灯，播 `beam_loop`，非读档时公告 `EYEOFTERROR_COMING`／`TWINS_COMING` 并起 `warning`（`TERRARIUM_WARNING_TIME`＝10 秒）与 `beam_shoot` 声（[L203-L243](../../../raw/current/scripts/prefabs/terrarium.lua#L203-L243)）。
3. `warning` 到期 → `SpawnEyeOfTerror`：有玩家时随机选目标，公告 `*_TARGET`；落点用 `FindWalkableOffset(player_pt, angle, SPAWN_OFFSET=10, …)` 在半径 10 上找可行走点，**失败时回退到未验证可行走性的纯径向 offset** `Vector3(10·cos(angle),0,10·sin(angle))`（不是"保证可行走"）；随后生成或 `ReturnToScene` 召回 Boss、接 `arrive`／`flyback` 状态与监听（[L335-L370](../../../raw/current/scripts/prefabs/terrarium.lua#L335-L370)）。
4. **收到 `onremove` 或 `turnoff_terrarium` 后结算冷却**。盒子监听当前单眼或双子协调器的这两个事件。回调在仍持有首领引用时执行 `OnBossFightOver`，随后清引用。处理会关闭盒子、清 crimson 状态、换冷却图标、发 `leave`，并在计时尚未激活时起 `cooldown`（默认 15 天，`rare` 改为 25 天）。[监听](../../../raw/current/scripts/prefabs/terrarium.lua#L127-L133)、[结束回调](../../../raw/current/scripts/prefabs/terrarium.lua#L574-L579)、[冷却](../../../raw/current/scripts/prefabs/terrarium.lua#L295-L315)、[世界选项](../../../raw/current/scripts/worldsettings_overrides.lua#L451-L458)
   - **天亮退场不是结算、不进冷却**：天亮且有 `warning` 只公告取消＋`TurnOff`；天亮且 Boss 已在场走 `OnDay_SendBossAway`——`TurnOff` 并推 Boss `leave`，**不起 cooldown**（[L317-L325](../../../raw/current/scripts/prefabs/terrarium.lua#L317-L325)、[on_night](../../../raw/current/scripts/prefabs/terrarium.lua#L378-L391)）。
   - **正常离场进待命而非冷却**：Boss 收到 `leave` 完成离场时 `finished_leaving` → `OnEyeLeft` 把 Boss `RemoveFromScene()` 留在 limbo，供下次激活时 `ReturnToScene()`／`flyback` 回归；这条路径同样不进冷却（[L423-L433](../../../raw/current/scripts/prefabs/terrarium.lua#L423-L433)、[回归](../../../raw/current/scripts/prefabs/terrarium.lua#L349-L356)）。
   - **双子跨天重置也可进冷却**。协调器的 `cycles` 计数耗尽时直接移除仍在追踪的双子。双子引用都空后，协调器移除并触发盒子监听的 `onremove`。这条路径不走双子死亡帧的战利品结算。见 [[reference/prefabs/eyeofterror#死亡清场与掉落|双子清场]]。[超时移除](../../../raw/current/scripts/prefabs/eyeofterror.lua#L896-L910)、[协调器移除](../../../raw/current/scripts/prefabs/eyeofterror.lua#L689-L695)

### 交易转 crimson

`AbleToAcceptTest` 依次拒：cooldown 中（`TERRARIUM_COOLDOWN`）、非梦魇燃料（`TERRARIUM_REFUSE`）、已 crimson（`SLOTFULL`）；接受后 `ItemGet` 调 `become_crimson`（换图标、切树的表现并置 `_iscrimson=true`），并生成 `shadow_despawn`。激活或光束期间已禁用交易。[交易](../../../raw/current/scripts/prefabs/terrarium.lua#L395-L411) · [激活期门禁](../../../raw/current/scripts/prefabs/terrarium.lua#L99-L109)

若普通恐怖之眼在 limbo 等待返场，转红盒时先解绑该眼的 `onremove` 结束回调，再移除该眼并清空引用。若交易发生在该眼飞离期间，`OnEyeLeft` 会在它完成退场后走同一个解绑和移除方法。两条移除路径均不会经这个监听启动冷却。[转红盒时处理](../../../raw/current/scripts/prefabs/terrarium.lua#L88-L111) · [飞离后处理](../../../raw/current/scripts/prefabs/terrarium.lua#L423-L433)

## 常见陷阱与限制

- **误区：白天激活就会召唤。** 不会。`TurnOn` 白天只置 `is_on` 与表现，召唤计时只在 `isnight` 为真或 `on_night` 入夜时才起；白天激活后须等到入夜。[TurnOn](../../../raw/current/scripts/prefabs/terrarium.lua#L183-L190)、[on_night](../../../raw/current/scripts/prefabs/terrarium.lua#L378-L391)、专页同结论见 [[reference/prefabs/terrarium_fx]]。
- **昼夜变化及结束事件分开监听。** `isnight` 两向触发，天亮时取消警告或关闭召唤并请求退场。周期间隔重置由双子协调器另外监听 `cycles`，耗尽时的移除可经协调器 `onremove` 进入结束回调。[昼夜回调](../../../raw/current/scripts/prefabs/terrarium.lua#L378-L391)、[退场](../../../raw/current/scripts/prefabs/terrarium.lua#L317-L325)、[双子周期监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L968-L979)、[结束处理](../../../raw/current/scripts/prefabs/terrarium.lua#L574-L579)
- **读档先恢复首领引用，再决定是否恢复光束。** `OnLoadPostPass` 先查 `boss_guid` 能否找到已加载的实体，恢复引用并重接监听。这一步独立于保存的 `is_on`。当时若是非夜晚，立刻走 `OnEyeLeft` 把仍在场的首领收进 limbo。若盒子已转红且刚收回的是普通恐怖之眼，换盒分支会先解绑监听，再移除该眼。[恢复引用](../../../raw/current/scripts/prefabs/terrarium.lua#L486-L498) · [收回与换盒](../../../raw/current/scripts/prefabs/terrarium.lua#L423-L433)
- **恢复光束所用的是上一步处理后的状态。** 保存为 `is_on` 的盒子，遇到首领仍在场或已恢复的 `warning` 仍存在时，调用 `TurnOn(inst, true)` 和 `StartSummoning(inst, true)` 重建召唤表现。白天的 `warning` 也能命中这条分支。两次调用均不新开计时，现有计时由存档接续。两项都不满足时先判 `boss_dead`，为真走 `OnBossFightOver`，否则在 `SPAWN_EYEOFTERROR` 启用时仅恢复开启。保存时未开启但已恢复冷却计时的盒子也走 `OnBossFightOver`。[分支顺序](../../../raw/current/scripts/prefabs/terrarium.lua#L500-L514) · [开盒旁路](../../../raw/current/scripts/prefabs/terrarium.lua#L161-L195) · [光束旁路](../../../raw/current/scripts/prefabs/terrarium.lua#L203-L243)
- **白天读档后何时返场。** 如果保存时盒子已开启，首领恢复后留在 limbo，且没有恢复 `warning`、也未记录 `boss_dead`，世界设置允许召唤时读档只执行 `TurnOn(inst, true)`。入夜时由世界监听尝试启动召唤准备，随后按是否还有待命引用决定召回。已有引用的首领经 `ReturnToScene` 及 `flyback` 回场。[读档回退](../../../raw/current/scripts/prefabs/terrarium.lua#L500-L511) · [入夜启动](../../../raw/current/scripts/prefabs/terrarium.lua#L378-L382) · [召回](../../../raw/current/scripts/prefabs/terrarium.lua#L349-L356)
- **边界：客户端同步靠 netvar，不在 replica 白名单。** 亮度／crimson／开关三个 netvar 共用 `lightdirty`；`inventoryitem` 虽在白名单，但本页的同步结论以这三个显式 netvar 为准，不从同名组件猜 Replica。[声明](../../../raw/current/scripts/prefabs/terrarium.lua#L559-L562)、[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)
- **边界：作祟不点燃也不弹飞。** `hauntable` 只设 `HAUNT_TINY`，没有 `SetOnHauntFn`，也没有调用 `MakeHauntableLaunchAndIgnite`。[挂载](../../../raw/current/scripts/prefabs/terrarium.lua#L599-L600)
- **边界：禁用世界计时定义会让计时暂停，不是照常倒数。** `cooldown` 用 `AddTimer("cooldown", EYEOFTERROR_SPAWNDELAY, SPAWN_EYEOFTERROR)` 加入，第三参数 `SPAWN_EYEOFTERROR` 即启用标志；`worldsettingstimer` 的 `IsPaused` 在 `not TimerEnabled(name)` 或计时被 `PauseTimer` 时判真，`StartTimer` 只在不暂停时挂实际任务（`SPAWN_EYEOFTERROR=false` 时 cooldown 不推进）。[AddTimer](../../../raw/current/scripts/prefabs/terrarium.lua#L588-L589)、[IsPaused／StartTimer](../../../raw/current/scripts/components/worldsettingstimer.lua#L49-L99)
- **边界：无 callback 的冷却到期也走 `timerdone` 同一分发。** `cooldown` 注册时未给回调，`worldsettingstimer` 的 `OnTimerDone` 在无 callback 时 `PushEvent("timerdone", {name=name})`；宿主 `TimerDone` 对 `name == "cooldown"` 调 `OnCooldownOver`（恢复可激活、show 树、清图标）。`summon_delay`／`warning` 同理走 `timer.lua` 的 timerdone 分发，两类计时进项不混。[OnTimerDone](../../../raw/current/scripts/components/worldsettingstimer.lua#L49-L57)、[TimerDone](../../../raw/current/scripts/prefabs/terrarium.lua#L443-L452)
- **时序：`is_on` 与 `cooldown` 分写。** `getstatus` 优先级为 Boss 在场→光柱在场→`is_on` 等夜→crimson→cooldown→`SPAWN_EYEOFTERROR` 关闭；一个状态成立不代表其他状态互斥，读状态须按此顺序。[getstatus](../../../raw/current/scripts/prefabs/terrarium.lua#L151-L159)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本体只设置作祟值，未改写作祟回调，不经过抛飞或点燃工厂。仅静态核对，未实机测试。
- Steam buildid 26474873 静态核对盒中泰拉工厂、昼夜与计时、交易及结束回调、首领移除与冷却归属。读档核对引用恢复、非夜晚先收起首领、已有警告时恢复光束及无警告时等待入夜的条件。另核数值、名称、落点回退及计时暂停和到期分发。
- 未覆盖：`terrarium_fx` 工厂内部（另有专页）、`eyeofterror`／`twinmanager` 战斗与掉落内部、`scenarios/chest_terrarium`、世界生成布点、动画音帧长。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
