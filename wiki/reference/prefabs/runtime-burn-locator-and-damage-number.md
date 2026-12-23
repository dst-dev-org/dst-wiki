---
title: "船体燃点与熔炉伤害数字"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "查船体燃点如何随船挂载并结算火伤，以及熔炉伤害数字实体如何将同步字段交给玩家 HUD。"
aliases: [burnable_locator_medium, damagenumber, 船体燃点定位器, 船火伤, 熔炉伤害数字, 伤害跳字]
tags: [prefab, fx, network, server-client, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/burnable_locator_medium.lua, prefabs/damagenumber.lua, prefabs/boat.lua, prefabs/yotd_boats.lua, prefabs/lavaarena.lua, components/hull.lua, components/burnable.lua, components/health.lua, standardcomponents.lua, tuning.lua, entityscript.lua, screens/playerhud.lua, widgets/popupnumber.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 船体燃点与熔炉伤害数字

## 快速判断

- **职责与适用**：`burnable_locator_medium` 给可燃船体提供一个燃点并周期调用船的火伤结算。`damagenumber` 是熔炉 HUD 的网络代理，由客户端把收到的字段传给 HUD 新建数字控件。[燃点回调](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L1-L35) [数字代理](../../../raw/current/scripts/prefabs/damagenumber.lua#L3-L36)
- **优先使用**：改船体火伤查船型的创建和火点回调，查数字颜色、位置或显示门禁从 `OnDamageDirty` 开始。[普通船工厂](../../../raw/current/scripts/prefabs/boat.lua#L547-L569) [数字消费](../../../raw/current/scripts/prefabs/damagenumber.lua#L3-L13)
- **重要副作用**：每个已点燃的燃点会增加 `boat.activefires` 并各开一个伤害任务。船沉没时的一些掉落分支会读取失火计数。[燃点点燃与灭火](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L13-L35) [木船沉没消费](../../../raw/current/scripts/prefabs/boat.lua#L784-L793)
- **修改边界**：燃点的船体移除监听由 `hull` 接线，熔炉代理的主模拟扩展委托活动服务端模块。当前快照核实了委托位置和客户端读侧。[船体移除](../../../raw/current/scripts/components/hull.lua#L6-L26) [活动委托](../../../raw/current/scripts/prefabs/damagenumber.lua#L29-L41)

## 注册与构造

| 注册名 | 两端共同构造 | 主模拟分支 |
|---|---|---|
| `burnable_locator_medium` | `fn` 装 `Transform`、`SoundEmitter`、`Network`，加 `NOBLOCK`、`NOCLICK`、`ignorewalkableplatforms`，再 `SetPristine`。 | 设 `persists = false`，通过 `MakeLargeBurnable` 和 `MakeLargePropagator` 装配可燃及火焰传播，设置燃点回调。用的是大型 helper。[工厂与注册](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L38-L69) [可燃 helper](../../../raw/current/scripts/standardcomponents.lua#L190-L199) [传播 helper](../../../raw/current/scripts/standardcomponents.lua#L232-L244) |
| `damagenumber` | `fn` 装 `Network` 与 `CLASSIFIED`，建 `target`（`net_entity`）、`damage`（`net_shortint`）、`large`（`net_bool`），只在 `large` 声明 `damagedirty`。非主模拟监听该事件。 | 暴露 `inst.PushDamageNumber = PushDamageNumber`，再调 `event_server_data("lavaarena", "prefabs/damagenumber").master_postinit(inst)`。[工厂与注册](../../../raw/current/scripts/prefabs/damagenumber.lua#L16-L41) |

燃点的默认名称键 `STRINGS.NAMES.BURNABLE_LOCATOR_MEDIUM` 译为“船”。本页用“船体燃点”区分配套实体与船体本身。[实体默认名称](../../../raw/current/scripts/entityscript.lua#L840-L844) [燃点译名](../../../raw/current/scripts/languages/chinese_s.po#L342740-L342742)

## 船体燃点

1. 普通船族和龙蝇船族的主模拟工厂在船型没有 `fireproof` 的条件下将 `activefires` 置 `0`，分别生成中心与四个相距中心 `2.5` 的轴向点，共五个燃点。每个先写 `burnable_locator.boat = inst`，再传 `true` 给 `hull:AttachEntityToBoat`，设置引擎父实体和局部坐标。`boat_ice` 的 `fireproof = true` 使共享工厂跳过这批燃点。[普通船主模拟入口](../../../raw/current/scripts/prefabs/boat.lua#L772-L777) [普通船挂载](../../../raw/current/scripts/prefabs/boat.lua#L547-L569) [冰船配置](../../../raw/current/scripts/prefabs/boat.lua#L1311-L1318) [龙蝇船主模拟入口](../../../raw/current/scripts/prefabs/yotd_boats.lua#L545-L552) [龙蝇船挂载](../../../raw/current/scripts/prefabs/yotd_boats.lua#L423-L445) [实际父接线](../../../raw/current/scripts/components/hull.lua#L17-L26)
2. 闷烧或着火时燃点去掉 `NOCLICK`，止闷烧或灭火时加回。只有点燃回调在已有 `inst.boat` 时增加 `activefires`，并启动间隔 1 秒的周期伤害任务。船有 `health` 才提交 `DoFireDamage(damage, nil, true)`。默认基础值 `5`，`boat_ancient` 的 `_fire_damage` 覆盖为 `3`。`health` 仍按火伤倍率、无敌和每秒伤害上限结算，基础值与实际扣血应分别核对。[燃点四回调](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L1-L35) [古董船覆盖](../../../raw/current/scripts/prefabs/boat.lua#L984-L995) [普通基础值](../../../raw/current/scripts/tuning.lua#L4180-L4182) [覆盖调值](../../../raw/current/scripts/tuning.lua#L4196-L4203) [火伤门禁](../../../raw/current/scripts/components/health.lua#L189-L231)
3. 正常灭火会减回船的 `activefires` 并取消该燃点的周期任务。船移除时，`hull` 给每个燃点装的 `onremove` 监听显式执行 `FinishRemovingEntity`，对仍有效的燃点调用 `Remove`。这是单独的清理链，实体的 `Remove` 自身也会取消待执行任务。[灭火](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L26-L35) [组件灭火分支](../../../raw/current/scripts/components/burnable.lua#L465-L493) [船移除监听](../../../raw/current/scripts/components/hull.lua#L6-L26) [任务清理](../../../raw/current/scripts/entityscript.lua#L1747-L1759)

## 熔炉伤害数字

熔炉世界在依赖数组中列出 `damagenumber`。代理工厂显式委托 `lavaarena_event_server/prefabs/damagenumber`，通用 `event_server_data` 拼接路径并调用 `requireeventfile`。同版 `scripts` 可见的 `damagenumber` 文件只有代理工厂，活动模块的写字段顺序、生成／父实体设置、`CLASSIFIED` 定向对象以及代理复用或移除入口暂缺证据。[熔炉依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L39) [代理委托](../../../raw/current/scripts/prefabs/damagenumber.lua#L29-L41) [活动模块加载](../../../raw/current/scripts/entityscript.lua#L75-L87)

`OnDamageDirty` 要求同步的受击 `target` 存在，再从引擎 `GetParent()` 取玩家，还要求该玩家已有 `HUD`。通过后读 `damage` 与 `large`，取受击目标的当前位置，传给玩家的 `HUD:ShowPopupNumber`。字号由 `large` 在 `48` 与 `32` 间选择，同时用作 `burst` 参数。HUD 把本地 `PopupNumber` 挂到 `popupstats_root`，控件按创建时收到的位置显示并在自身更新结束时 `Kill()`。控件寿命和网络代理寿命各走各的入口。[客户端消费和字号](../../../raw/current/scripts/prefabs/damagenumber.lua#L1-L13) [HUD 工厂](../../../raw/current/scripts/screens/playerhud.lua#L1767-L1769) [控件创建](../../../raw/current/scripts/widgets/popupnumber.lua#L4-L24) [控件更新及清理](../../../raw/current/scripts/widgets/popupnumber.lua#L45-L60)

## 关联机制导航

| 对象 | 宿主使用 | Wiki 与证据 |
|---|---|---|
| 组件 `burnable`／`propagator` | 主模拟燃点用大型火焰效果和可燃蔓延。点燃启动蔓延，主动灭火处理传播状态和 FX。 | [[reference/components/burnable]] · [[reference/components/propagator]] · [工厂装配](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L55-L64) [点燃与传播](../../../raw/current/scripts/components/burnable.lua#L369-L388) [灭火与传播](../../../raw/current/scripts/components/burnable.lua#L465-L493) |
| 宿主组件 `hull`／`health` | `hull` 挂载并负责移除燃点，`health` 收到每点定期请求后执行船体火伤。 | [[reference/components/hull]] · [[reference/components/health]] · [挂载清理](../../../raw/current/scripts/components/hull.lua#L6-L26) [火伤](../../../raw/current/scripts/components/health.lua#L195-L231) |
| 船体与熔炉宿主 | 普通船与龙蝇船的工厂有实际创建点。熔炉世界列出 `damagenumber` 依赖，客户端 HUD 接收数字。 | [[reference/prefabs/boat]] · [[reference/prefabs/yotd-boats]] · [[reference/prefabs/lavaarena-world]] · [HUD 构造](../../../raw/current/scripts/screens/playerhud.lua#L1767-L1769) |
| 受击测试假人 | 假人靠自身 `healthdelta` 更新实体标签，熔炉模式附带统计登记。 | [[reference/prefabs/runtime-dummy-targets#关联机制导航|假人的标签与统计入口]] |

## 常见陷阱与限制

- 燃点把 `burntime` 设为 `nil`，`Burnable:ExtendBurning` 因此不排定默认烧光任务。直接 `Remove` 与 `Extinguish` 有不同的回调边界。独立撤掉仍在着火的原版船体燃点时，船的 `activefires` 递减发生在灭火回调，常规实体 `Remove` 的任务清理无法代替它。[燃点配置](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L55-L64) [烧尽定时条件](../../../raw/current/scripts/components/burnable.lua#L399-L404) [递减与取消](../../../raw/current/scripts/prefabs/burnable_locator_medium.lua#L26-L35) [通用移除入口](../../../raw/current/scripts/entityscript.lua#L1747-L1759)
- `damagenumber.target` 提供显示位置，`entity:GetParent()` 返回 HUD 所属实体。受击目标、父实体和 HUD 均存在时，当前 dirty 回调才显示数字。[客户端门禁](../../../raw/current/scripts/prefabs/damagenumber.lua#L7-L13)

## 验证记录

- 2026-11-29，`steam-buildid:26797476`。核验两个字面注册、船体挂载与火伤消费者、灭火和移除、熔炉活动委托及客户端 HUD 数字的生成／清理。`damagenumber` 的简中 `STRINGS.NAMES`、`SKIN_NAMES` 精确键无命中，采用效果描述。
- 未运行游戏。未核验活动服务端写端与统计消费、数字代理的引擎复制时序，以及船型受火后实测伤害和多人 HUD 表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
