---
title: "铥矿徽章（nightmare_timepiece）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "原版远古饰品：外观与图标随洞穴梦魇阶段（calm/warn/wild/dawn）切换，被持有时给主人打 nightmaretracker 标签以揭示地图上的远古钥匙与守卫；作祟只弹飞。"
aliases: ["nightmare_timepiece", "铥矿徽章", "噩梦怀表", "Thulecite Medallion", "噩梦怀表饰品", "噩梦计时器"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightmare_timepiece.lua", "prefabs/atrium_key.lua", "prefabs/vault_key.lua", "prefabs/minotaur.lua", "entityscript.lua", "components/inventory.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 铥矿徽章（nightmare_timepiece）

## 快速判断

- 职责与适用：一件可拾取饰品，本体动画与库存图标按 `TheWorld.state.nightmarephase` 的四态切换；主要可借鉴的是「世界状态 → 外观／图标」的跟随写法，以及「持有物品 → 给主人打揭示标签」的间接联动。[工厂](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L72-L113)
- 优先使用：世界状态跟随读 `WatchWorldState` 用法；`nightmaretracker` 标签的实际消费者见[关联机制导航](#关联机制导航)。[状态切换](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L44-L48)
- 重要副作用：进背包给主人加 `nightmaretracker`；换 owner、落地或徽章自身删除时按「背包是否仍留有同 prefab」决定是否清标，不是一失去就移除；该标签被地图揭示系统消费。作祟只弹飞、不点燃。[打标与清标](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L50-L70)
- 修改边界：单注册、无变体、无形态预制切换；未挂 `perishable`（不腐坏）、未挂 `stackable`（不可堆叠）；四态由世界状态驱动，模组若改阶段名须同步 `STATES`。[状态表](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L12-L26)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `nightmare_timepiece` | `fn` 单工厂：网络段（Transform／AnimState／Network；`MakeInventoryPhysics`；bank `nightmare_watch`、build `nightmare_timepiece`、播 `idle_1`；`scrapbook_anim="idle_1"`、`scrapbook_specialinfo="NIGHTMARETIMEPIECE"`；`MakeInventoryFloatable)；SetPristine → 客户端返回 → master 段（inspectable.getstatus=GetStatus、inventoryitem、`MakeHauntableLaunch`、`WatchWorldState("nightmarephase", …)` 并主动调用一次、接 `onputininventory`／`ondropped`） | 无变体。四态在运行时按世界状态切动画／图标，不是不同注册。[工厂 L72-L113](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L72-L113)、[注册 L115](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L115) |

- 名称：`STRINGS.NAMES.NIGHTMARE_TIMEPIECE`＝“铥矿徽章”（英文 Thulecite Medallion）。工作名「噩梦怀表」在简中实显中不存在，仅作旧称／检索别名收录。[po L348960-L348962](../../../raw/current/scripts/languages/chinese_s.po#L348960-L348962)
- 资源：`anim/nightmare_timepiece.zip`；非默认图标只有两张——`nightmare_timepiece_warn`（warn 态）与 `nightmare_timepiece_nightmare`（wild 态），由遍历 `STATES` 动态加入 `assets`，条件 `v.inventory ~= "nightmare_timepiece"`；calm 与 dawn 都用 `DEFAULT_STATE` 的默认图标，不额外入列。[L12-L32](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L12-L32)

## 关键流程：四态切换与揭示标签

- 状态表四态：`calm`→`idle_1`／默认图标；`warn`→`idle_2`／`nightmare_timepiece_warn`；`wild`→`idle_3`／`nightmare_timepiece_nightmare`；`dawn`→`idle_1`／默认图标（与 calm 共用）。[STATES L12-L26](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L12-L26)
- 切换：`OnNightmarePhaseChanged` 取 `STATES[phase] or DEFAULT`，播 `state.anim` 并 `inventoryitem:ChangeImageName(state.inventory)`；未列出的阶段回退默认态，不会报错。初始化时除注册监听外还主动调用一次，避免读档后停留在初始动画。[L44-L48](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L44-L48)、[L105-L106](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L105-L106)
- 检视文本：`GetStatus` 按优先级返回 `WARN`／`CALM`／`DAWN`／`NOMAGIC`（非 wild），其余按 `nightmaretimeinphase` 分 `WAXING`（<.33）／`STEADY`（<.66）／`WANING`；`scrapbook_speechstatus` 固定写死 `WARN`，只在图鉴预览取词，不等于实时状态。[L34-L42](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L34-L42)、[L96](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L96)
- 揭示标签：`topocket`（`onputininventory`）取 `GetGrandOwner`；若新 owner 与旧 `_owner` 不同，先 `toground` 再给新主人 `AddTag("nightmaretracker")`，并 `owner:ListenForEvent("onremove", toground, inst)`——第三参数 `inst` 是事件源，所以是**主人监听徽章自身的删除**，徽章被删才回调，不是徽章监听主人。[L62-L70](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L62-L70)、[监听参数 L1214-L1229](../../../raw/current/scripts/entityscript.lua#L1214-L1229)
- 清标条件：`toground` 由换 owner、`ondropped` 落地或徽章自身 `onremove` 触发，先 `RemoveEventCallback` 解绑，再仅当 `owner.components.inventory` 不存在或 `Has(inst.prefab, 1)` 为假（背包已无同 prefab）才 `RemoveTag`；之后 `_owner=nil`。所以「失去一件」不都清标——背包还留有另一枚同名徽章时不移除标签。主人原地删除并非此 `onremove` 的事件源；物品直接删除且仍被旧库存计数时，`onremove` 先于组件移除触发，标签可能保留。[L50-L60](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L50-L60)、[移除顺序 L1747-L1760](../../../raw/current/scripts/entityscript.lua#L1747-L1760)、[Has L1507-L1534](../../../raw/current/scripts/components/inventory.lua#L1507-L1534)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `API／数据：nightmarephase` | `WatchWorldState` 监听世界梦魇阶段并驱动动画／图标 | 服务端注册，构造时主动调用一次 | [L105-L106](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L105-L106) |
| `API／数据：nightmaretracker` | 持有者被打标签；换 owner／落地／徽章自身删除时触发清标，按背包是否仍留有同 prefab 决定，非一律移除 | 宿主实体标签，非物品自身；主人监听徽章删除 | [打标 L62-L70](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L62-L70)、[清标 L50-L60](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L50-L60) |
| `关联 Prefab：atrium_key` | 以 `nightmaretracker` 作 `MiniMapEntity:SetRestriction` 与 `maprevealable:AddRevealSource` 的限制条件 | 只消费标签，不生成本物品 | [L48](../../../raw/current/scripts/prefabs/atrium_key.lua#L48)、[L142](../../../raw/current/scripts/prefabs/atrium_key.lua#L142) |
| `关联 Prefab：vault_key` | 同上，以 `nightmaretracker` 限制小地图揭示 | 消费标签 | [L48](../../../raw/current/scripts/prefabs/vault_key.lua#L48)、[L143](../../../raw/current/scripts/prefabs/vault_key.lua#L143) |
| `关联 Prefab：minotaur` | 同上，以 `nightmaretracker` 限制小地图揭示 | 消费标签 | [L502](../../../raw/current/scripts/prefabs/minotaur.lua#L502)、[L579](../../../raw/current/scripts/prefabs/minotaur.lua#L579) |
| `组件：inventoryitem` | 提供 `ChangeImageName` 换图标、`GetGrandOwner`，接落下／入包回调 | 仅 master 段挂载 | [L101](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L101)、[L109-L110](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L109-L110) |
| `helper：MakeHauntableLaunch` | 作祟时弹飞本物品 | 回调返回 true，不点燃也不砸碎（见常见陷阱） | [L103](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L103)、[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |

## 常见陷阱与限制

- **误区：作祟会点燃。** `MakeHauntableLaunch` 与 `MakeHauntableLaunchAndIgnite`、`MakeHauntableLaunchAndSmash` 共用抛飞回调，都不点火也不砸碎。[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[组合工厂 L1064-L1131](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)
- **误区：物品自身带揭示标签／一失去就清标。** `nightmaretracker` 加在持有者上，`owner:ListenForEvent("onremove", …, inst)` 是主人监听徽章删除；`toground` 清标前查 `inventory:Has(inst.prefab, 1)`，背包仍有同名徽章就不移除，多人中转需按 `GetGrandOwner` 追踪真正 owner。原地删主人不触发该事件，物品直删且仍被旧库存计数时标签可能留存。[L50-L70](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L50-L70)、[监听参数 L1214-L1229](../../../raw/current/scripts/entityscript.lua#L1214-L1229)
- **边界：无腐坏与堆叠。** 工厂未挂 `perishable`／`stackable`，本版不腐坏、不可堆叠；别据「饰品」直觉补挂。[工厂 L72-L113](../../../raw/current/scripts/prefabs/nightmare_timepiece.lua#L72-L113)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本体物品使用普通抛飞回调。点燃和砸碎组合也使用同一回调，不点燃或砸碎。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，build 26474873；核实单注册、简中名、四态表与切换（非默认图标两张）、揭示标签挂宿主、`ListenForEvent` 的 source 参数与 `inventory:Has` 清标门禁、作祟只弹飞、检索 `nightmaretracker`（全 scripts 命中 8 行，见导航）与四态无其他注册。
- 未覆盖项：未运行游戏；`nightmarephase` 各阶段的取值来源与世界状态机未展开；地图揭示系统的完整流程未核验，仅确认标签消费点。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
