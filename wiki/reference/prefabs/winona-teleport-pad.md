---
title: "传送运输站（winona_teleport_pad）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇诺娜工程传送垫：本体自报到世界注册表供传送伞选点，物品态部署成型，收传送事件时按距离扣供电电池。"
aliases: ["winona_teleport_pad", "winona_teleport_pad_item", "winona_teleport_pad_item_placer", "薇诺娜传送台", "传送运输站", "Teletransport Station"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_teleport_pad.lua", "components/winonateleportpadmanager.lua", "components/remoteteleporter.lua", "prefabs/winona_telebrella.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 传送运输站（winona_teleport_pad）

## 快速判断

- 职责与适用：三注册名一组——`winona_teleport_pad` 是建成后的世界设施，`winona_teleport_pad_item` 是可携带物品，`winona_teleport_pad_item_placer` 是部署预览。本体不是虫洞配对出口，而是向世界注册表自报的传送落点。官方简中名「传送运输站」取自物品名键 `STRINGS.NAMES.WINONA_TELEPORT_PAD_ITEM`＝「Teletransport Station」的简中译文。[注册](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L904-L906)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L354915-L354917)
- 优先使用：要复用「传送伞／技能从已建垫子中挑落点」时用本工厂；配对、物品转移与落点选择的完整语义见 [[reference/components/remoteteleporter]]，注册表见 [[reference/components/winonateleportpadmanager]]。虫洞配对见 [[reference/components/teleporter]]，本垫子**没有** `teleporter` 组件。[自报](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L810)
- 重要副作用：本体在工厂末尾推 `ms_registerwinonateleportpad`，但注册表要等该实体的 `onbuilt`／`entitywake`／`entitysleep` 之一触发才真正入表——「已入表」不等于「落点可用」：传送伞侧还要求目标是有效落点且 `IsPowered()` 为真（原型垫的 `IsPowered` 返回 `_powertask`）。收到 `remoteteleportreceived` 时按起点距离在相连电池间分摊燃料／碎片消耗；拆除或烧毁会退回物品或碎裂。[入表](../../../raw/current/scripts/components/winonateleportpadmanager.lua#L28-L48)、[伞端校验](../../../raw/current/scripts/prefabs/winona_telebrella.lua#L281-L283)、[耗能](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L656-L683)
- 修改边界：信标、红蓝接线与火花是 `CreateBeacon`／`CreateWire`／`DoWireSparks` 创建的未注册内部表现，不写成注册 FX；客户端只监听 `_wired`／`_syncanims`／`_led` 的 dirty 事件，专用服不挂 `deployhelper` 与本地表现。[表现](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L572-L652)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_teleport_pad` | `fn`：公共端建实体、`SetDeploySmartRadius`、`engineering`／`engineeringbatterypowered`／`structure` 标签、八面 anim、netvar `_wired`／`_syncanims`／`_led`、`updatelooper`／`colouraddersync`，非专用服再挂 `deployhelper` 与信标／红蓝线 → `SetPrefabNameOverride("winona_teleport_pad_item")` → `SetPristine` → 主模拟挂 `portablestructure`／`inspectable`／`workable`／`savedrotation`／`circuitnode`／`powerload`，监听电路／传送／动画事件，`DoTaskInTime(0, OnInit)` 并推 `ms_registerwinonateleportpad` | 世界设施；`workable` 锤击 4 下，`burnable` 20 秒；无 SG／Brain。[构造](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L687-L813) |
| `winona_teleport_pad_item` | `itemfn`：`portableitem` 标签、物品物理与浮水 → `SetPristine` → 主模拟挂 `inspectable`／`inventoryitem`／`deployable`（`restrictedtag = "handyperson"`、`SetDeploySpacing(DEPLOYSPACING.LARGE)`、`ondeploy = OnDeploy`）／`hauntable`／燃烧 | 可携带物品；`OnDeploy` 生成本体、`DoBuiltOrDeployed` 后移除自身。[物品](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L849-L906) |
| `winona_teleport_pad_item_placer` | `MakePlacer(..., "pad_idle", true, nil, nil, nil, 45, "eight", placer_postinit_fn)` | 仅部署预览；`placer_postinit_fn` 再挂信标、红蓝线与电池范围圈，`deployhelper_key = "winona_battery_engineering"`。[预览](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L817-L845) |

注册名逐字取 `return` 语句首个实参／工厂名；`_item_placer` 由 `MakePlacer` 生成，不是 `Prefab(...)` 调用。[注册](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L904-L906)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 事件／组件：`ms_registerwinonateleportpad` → `winonateleportpadmanager` | 本体 `fn` 末尾 `TheWorld:PushEvent("ms_registerwinonateleportpad", inst)`；组件在 TheWorld 上收到后挂 `onbuilt`／`entitywake`／`entitysleep` 任一一次性监听，三者中任一触发即入表，`onremove` 出表 | 仅主机端；三个触发含 `entitysleep`，故从未唤醒就睡眠的垫子也能入表——「入表」只表示进了 `GetAllWinonaTeleportPads()`，不等于已供电或可被选为落点 | [[reference/components/winonateleportpadmanager]]；[推送](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L810)、[组件](../../../raw/current/scripts/components/winonateleportpadmanager.lua#L28-L48) |
| 事件／组件：`remoteteleportreceived` → `remoteteleporter` | 本体监听该事件，在 `circuitnode` 上统计有燃料且未过载的节点数 `share`；`share > 0` 时按 `from_x`／`from_z` 与自身水平距离算 `fuelscale`／`shardscale`，对每个节点 `ConsumeBatteryAmount(cost, share, doer)` | 仅主模拟；`data.from_x` 缺省时 `fuelscale`／`shardscale` 都保持初值 1，`Lerp(a, b, t) = a + (b - a) * t` 在 t=1 时取第二端点，故 fuel 与 shard 两项结果都是最大档 `WINONA_TELEPORT_PAD_POWER_COST_MAX`，既不是 MIN 档也不在两者间按距离插值 | [[reference/components/remoteteleporter]]；[耗能](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L656-L683)、[Lerp](../../../raw/current/scripts/mathutil.lua#L14-L16) |
| 组件：`circuitnode`／`powerload` | `circuitnode` 范围 `WINONA_BATTERY_RANGE - WINONA_TELEPORT_PAD_FOOTPRINT + WINONA_ENGINEERING_FOOTPRINT`、`footprint = WINONA_TELEPORT_PAD_FOOTPRINT`、`rangeincludesfootprint = true`；`powerload` 闲置负载 `WINONA_TELEPORT_PAD_POWER_LOAD_IDLE` | 仅主模拟；`AddBatteryPower`／`SetPowered` 用 `_powertask` 计时，`IsPowered` 返回该任务（非布尔） | [接线](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L783-L792)、[供电](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L146-L170) |
| 部署／拆除：`deployable`／`portablestructure`／`workable` | 物品态 `OnDeploy` 生成本体并 `DoBuiltOrDeployed`（播 `pad_deploy`、8 帧后 `OnBuilt2` 去 `NOCLICK` 并接电路）；本体锤毁 `OnWorkFinished`／烧毁 `OnBurnt` 转物品或碎裂，`OnDismantle` 经 `ChangeToItem` 回物品 | `DoBuiltOrDeployed` 先断开电路、加 `NOCLICK`、`SetPowered(false)`；8 帧后才由 `OnBuilt2` 移除 `NOCLICK` 并接电路。原版传送伞选点并不直接查 `NOCLICK`——它走地图许可 `IsTeleportingPermittedFromPointToPoint` 与伞端 `CheckDestination`（要求 `IsPowered()` 真），部署期不可用作落点靠的是切断供电／未接电路，而非 `NOCLICK` 标签 | [部署](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L267-L294)、[伞端选点](../../../raw/current/scripts/components/remoteteleporter.lua#L101-L105)、[拆除](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L408-L441) |
| 表现：`CreateBeacon`／`CreateWire`／`DoWireSparks` | 信标与红蓝线是带 `FX` 标签、`persists = false` 的未注册子实体；火花 `CreateEntity` 后跟随 `wire_<colour>` 符号，`animover` 自删 | 非专用服创建；`highlightchildren` 把三者高亮，`colouraddersync` 把颜色同步到它们；不是已注册 Prefab，不能当独立 FX 生成 | [信标](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L572-L591)、[线](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L627-L652)、[火花](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L602-L625) |
| 网络：`_wired`／`_syncanims`／`_led` | 客户端分别听 `wireddirty`／`syncanimsdirty`／`leddirty` 刷新接线符号、同步动画与信标灯；服务端通过 netvar set 驱动 | 客户端只读 dirty，不在客户端跑 `SetPowered` | [netvar](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L713-L715)、[客户端](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L758-L764) |
| 存读档 | `OnSave` 写燃烧态或剩余供电毫秒 `data.power`；`OnLoad` 取消初始化任务、按 burnt 还原或 `AddBatteryPower`，最后 `ConnectTo(nil)` 由电池 `OnPostLoad` 建链 | 仅主模拟 | [存读](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L535-L557) |

## 典型接入

### 登记一个自定义落点（传入已接好线／供电的实体）

- 前提与选择：注册表语义在 [[reference/components/winonateleportpadmanager]]；组件只认 `ms_registerwinonateleportpad` 这个事件名，不要直接改注册表。**只推事件只完成「登记」**——要让原版伞真正选中它，`custom_pad` 必须是一个已经具备下列条件的实体，本片段假定这些接线在实体自己的工厂／主模拟初始化中已完成，不是本段代码赋予的：
  1. 由模块的 Prefab 工厂生成（工程实体写在 `prefabs/` 下、经 `Prefab(...)` 注册），且在主模拟端持有世界坐标；
  2. 实现 `IsPowered` 方法并在供电时返回真——原版伞 `CheckDestination` 直接要求 `dest.IsPowered ~= nil and dest:IsPowered()`，原型垫的 `IsPowered` 返回其 `_powertask`，没有该方法或返回假一律排除；[伞端校验](../../../raw/current/scripts/prefabs/winona_telebrella.lua#L281-L283)、[原型实现](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L146-L148)
  3. 是合法传送目的地——`remoteteleporter` 先过 `IsTeleportingPermittedFromPointToPoint` 地图许可，再调伞端 `checkdestinationfn`，两项都通过才进入候选；[选点](../../../raw/current/scripts/components/remoteteleporter.lua#L101-L105)
  4. 自身会触发 `onbuilt`／`entitywake`／`entitysleep` 之一才真正入表，销毁时由 `onremove` 清理；[入表](../../../raw/current/scripts/components/winonateleportpadmanager.lua#L28-L48)
- 生效与撤销：服务端向世界推同名事件；完成上述接线的实体经三事件之一入表，销毁时 `onremove` 出表。

```lua
-- 主模拟：登记一个已完成供电与生命周期接线的自定义落点实体 custom_pad
-- custom_pad 由模块自己的 Prefab 工厂生成，已挂 IsPowered 并会在 built/wake/sleep 时触发事件
if TheWorld.ismastersim and TheWorld.components.winonateleportpadmanager ~= nil then
    TheWorld:PushEvent("ms_registerwinonateleportpad", custom_pad)
end
```

- 调整与验证：推事件不会让实体立即出现在 `GetAllWinonaTeleportPads()`，要等三事件之一；即便入表，落点能否被选中仍由 [[reference/components/remoteteleporter]] 的地图许可与伞端 `IsPowered` 回调决定。验收从入表一路追到伞选中并向该实体投递 `remoteteleportreceived`。

## 常见陷阱与限制

- **信标／红蓝线／火花当注册 FX**：它们是 `CreateEntity` 的未注册内部表现（`persists = false`），不属于本页三个注册名，也不是可 `SpawnPrefab` 的 FX。[表现](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L572-L652)
- **把本垫子当虫洞配对出口**：本体没有 `teleporter` 组件，也不与另一块垫子互为 `Target`；它只进入世界落点表，选择由传送伞侧的 `remoteteleporter` 完成。[自报](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L810)、[消费](../../../raw/current/scripts/components/remoteteleporter.lua#L90-L137)
- **刚建好就能当落点**：注册表要等 `onbuilt`／`entitywake`／`entitysleep` 之一才入表（含从未唤醒就睡眠的路径）；且入表不等于可用——部署动画期间先切断供电、`8 * FRAMES` 后才由 `OnBuilt2` 去 `NOCLICK` 并接电路，原版伞要求 `IsPowered()` 真才选中。选点走地图许可与伞端回调，不直接读 `NOCLICK` 标签。[组件](../../../raw/current/scripts/components/winonateleportpadmanager.lua#L28-L48)、[部署](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L267-L294)、[选点](../../../raw/current/scripts/components/remoteteleporter.lua#L101-L105)
- **把电路范围当固定 finder 半径**：`circuitnode` 的范围是 `WINONA_BATTERY_RANGE - WINONA_TELEPORT_PAD_FOOTPRINT + WINONA_ENGINEERING_FOOTPRINT` 且 `rangeincludesfootprint = true`，不能把某个电池 `finder` 半径或对端满额标签当所有入口的硬约束。[接线](../../../raw/current/scripts/prefabs/winona_teleport_pad.lua#L783-L789)

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873；覆盖三注册名工厂与分端、自报与注册表三触发（含 `entitysleep`）、入表与可用落点的区别、传送伞 `CheckDestination` 的 `IsPowered` 门禁、地图许可选点、耗能公式与供电、部署／拆除、内部表现与存读档。注册表与选台语义复用同版组件页，并补核宿主与伞端衔接；未审校传送伞技能门禁、SG 全链与客户端动画帧同步。
- 游戏运行：未运行；落点登记、耗能、拆除与客户端表现待实测。

相关：[[reference/components/winonateleportpadmanager]]、[[reference/components/remoteteleporter]]、[[reference/components/teleporter]]

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
