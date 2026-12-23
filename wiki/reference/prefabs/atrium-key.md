---
title: "远古钥匙（atrium_key）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "远古大门的任务钥匙：带 irreplaceable（使已核过的偷窃／砸碎／销毁消费端跳过）与 nonpotatable（使传送机容器 teleportato_base 拒收；普通锅按食材注册判定，不烧钥匙）标签；随钥匙生成非持久小地图图标，入包／入容器时改挂当前外层实体并停周期探测、受 nightmaretracker 可见性限制，落地时挂回本体并重开；嵌门、失稳补发与查理之手基石都用到它。"
aliases: ["atrium_key", "远古钥匙", "ancient key", "atrium_key_icon", "远古大门钥匙", "中庭钥匙"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/atrium_key.lua", "prefabs/atrium_gate.lua", "prefabs/charlie_hand.lua", "components/maprevealable.lua", "components/inventory.lua", "components/inventoryitem.lua", "containers.lua", "recipes.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 远古钥匙（atrium_key）

## 快速判断

- 职责与适用：远古大门（Atrium Gate）的**任务钥匙物品**（`atrium_key` 是此钥匙的唯一注册名，检索可按此精确键）。`fn` 生成可持有本体，本体构造时再 `SpawnPrefab("atrium_key_icon")` 生成一个**非持久**、随钥匙重建的小地图图标实体；本体只挂 `inventoryitem`／`inspectable`／`tradable`，无战斗/生长逻辑（[本体工厂](../../../raw/current/scripts/prefabs/atrium_key.lua#L65-L119)、[注册](../../../raw/current/scripts/prefabs/atrium_key.lua#L150-L151)）。
- 优先使用：查“钥匙为何进不了传送机容器/被猴子偷走”→ `nonpotatable`（[teleportato 容器拒收](../../../raw/current/scripts/containers.lua#L1133-L1135)）与 `irreplaceable` 标签消费端；查“小地图图标为何入包后不亮/跟随谁”→ `topocket`／`toground` 的父节点切换与 `maprevealable:Stop()`／`Start()`；查“钥匙怎么补发”→ 大门 `Destabilize`／`LaunchKey` 的 `SpawnPrefab("atrium_key")`。
- 重要副作用：本体构造即 `WORLDSTATETAGS.SetTagEnabled("ATRIUM_KEY_FOUND", true)`，大门收到钥匙时也置同一标记；图标实体 `persists = false`，随本体删除而 `Remove()`（[L90](../../../raw/current/scripts/prefabs/atrium_key.lua#L90)、[L111-L116](../../../raw/current/scripts/prefabs/atrium_key.lua#L111-L116)、[大门](../../../raw/current/scripts/prefabs/atrium_gate.lua#L189)）。
- 修改边界：本页覆盖 `atrium_key.lua` 的两注册及其持有的图标实体；大门状态机、仪式阶段、过场动画与查理之手完整链只在接入处展开，归 [[reference/components/atriumritualorgantracker]] 等页。客户端早退，玩法组件只在主模拟（[L84-L88](../../../raw/current/scripts/prefabs/atrium_key.lua#L84-L88)）。
- 名称：简中 `STRINGS.NAMES.ATRIUM_KEY`＝“远古钥匙”（[po](../../../raw/current/scripts/languages/chinese_s.po#L341660-L341662)）。`atrium_key_icon` 无 NAMES 键。候选名“atrium_key”是注册名，简中名以 `.po` 实显为准。

## 注册与构造

`atrium_key.lua` 一次返回 2 注册，首个实参 `atrium_key` 为本页主注册：[注册区](../../../raw/current/scripts/prefabs/atrium_key.lua#L150-L151)。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `atrium_key`（主） | `fn`：`MakeInventoryPhysics` → bank/build `atrium_key`、`idle` → 标签 `irreplaceable`＋`nonpotatable` → `MakeInventoryFloatable` → `SetPristine` → 客户端早退 → 主模拟置世界状态标签 → `inventoryitem`／`inspectable`／`tradable`／`MakeHauntableLaunch` → 生成 `atrium_key_icon` 子实体、接 `onputininventory`／`ondropped` → `OnRemoveEntity` 删图标。 | 钥匙本体：无耐久、无腐坏、无堆叠组件；持有状态由事件驱动切图标行为（[工厂](../../../raw/current/scripts/prefabs/atrium_key.lua#L65-L119)）。 |
| `atrium_key_icon` | `iconfn`：Transform／MiniMapEntity（图标 `atrium_key.png`、优先级 15、`SetCanUseCache(false)`、`SetDrawOverFogOfWar(true)`）／Network → 标签 `CLASSIFIED` → `SetPristine` → 客户端早退 → 主模拟 `maprevealable`：`AddRevealSource(inst, "nightmaretracker")`＋`SetIconPriority(15)`，`persists = false`。 | 小地图跟随图标：由本体在 `fn` 内 `SpawnPrefab`，`entity:SetParent(inst.entity)`；本体删除时随删（[图标工厂](../../../raw/current/scripts/prefabs/atrium_key.lua#L121-L148)、[生成与父子](../../../raw/current/scripts/prefabs/atrium_key.lua#L111-L112)）。 |

## 关联机制导航

### 持有状态 → 图标行为切换

本体通过图标转发的 `onputininventory`→`topocket`、`ondropped`→`toground` 切换（[L113-L114](../../../raw/current/scripts/prefabs/atrium_key.lua#L113-L114)）。图标始终跟随**当前外层实体**：在背包/箱子里跟持有者，落地跟本体。

- `topocket(inst, owner)`：`owner` 是 `onputininventory` 事件的第二参数，可为背包或箱子（不一定是直接玩家）。若它不是当前 `_container`，先 `unstore` 再 `storeincontainer`（监听该容器的 `onputininventory`／`ondropped`／`onremove`）。再把 `GrandOwner`（递归取最外层持有者）记入 `_owner`，图标 `entity:SetParent(owner.entity)`、`MiniMapEntity:SetRestriction("nightmaretracker")`、`maprevealable:Stop()`（[L21-L28](../../../raw/current/scripts/prefabs/atrium_key.lua#L21-L28)、[L39-L51](../../../raw/current/scripts/prefabs/atrium_key.lua#L39-L51)、[GrandOwner](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)）。
- `toground(inst)`：`unstore`、`_owner = nil`，图标 `SetParent(inst.entity)`、限制清空、`maprevealable:Start()`（[L30-L37](../../../raw/current/scripts/prefabs/atrium_key.lua#L30-L37)、[L53-L59](../../../raw/current/scripts/prefabs/atrium_key.lua#L53-L59)）。
- `maprevealable:Stop()` 只移除该组件的揭示来源并取消其周期刷新 task，不等于关闭 MiniMapEntity 图标本身（`iconfn` 仍设 `atrium_key.png` 且 `SetDrawOverFogOfWar(true)`）；可见性另受 `SetRestriction("nightmaretracker")` 限制。`Start`／`Stop` 行为归组件页（[组件定义](../../../raw/current/scripts/components/maprevealable.lua#L247-L261)）。

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `标签：irreplaceable` | 本体构造 `AddTag("irreplaceable")`。 | 作用范围仅限已核验消费端：多类生物 brain 不偷/不拾、quake 不砸、死亡/容器逻辑不销毁、虚拟房间跟随、容器不可捆；不覆盖未列出标签判断的新消费端，也不阻止玩家主动再造一把。 | [加标签](../../../raw/current/scripts/prefabs/atrium_key.lua#L79)、[容器不可捆](../../../raw/current/scripts/containers.lua#L475)、[死亡保留](../../../raw/current/scripts/prefabs/player_common.lua#L1463)、[落水重生](../../../raw/current/scripts/ocean_util.lua#L236-L237) |
| `标签：nonpotatable` | 本体构造 `AddTag("nonpotatable")`。实际生效的消费是 `params.teleportato_base.itemtestfn`——带此标签的物品被传送机容器拒收。 | `Inventory:BurnNonpotatableInContainer`（把容器内带标签物体烧成灰）虽有定义，但全 `scripts` 内无其他 Lua 调用方，不能当作运行时“入锅烧毁”路径。普通/档案/便携锅的 `itemtestfn` 走 `cooking.IsCookingIngredient(prefab)`＋`not HasTag("burnt")`，不看 `nonpotatable`。 | [加标签](../../../raw/current/scripts/prefabs/atrium_key.lua#L80)、[传送机拒收](../../../raw/current/scripts/containers.lua#L1133-L1135)、[烧毁方法无调用](../../../raw/current/scripts/components/inventory.lua#L1968-L1978)、[锅的食材门](../../../raw/current/scripts/containers.lua#L373-L390) |
| `API／事件：ATRIUM_KEY_FOUND` | 本体构造与大门 `OnKeyGiven` 都置该世界状态标签。 | 主模拟；用于全局标记钥匙已出现/已嵌门。 | [本体](../../../raw/current/scripts/prefabs/atrium_key.lua#L90)、[大门](../../../raw/current/scripts/prefabs/atrium_gate.lua#L189) |
| `关联 Prefab：atrium_gate` | 大门 `ItemTradeTest` 只接受 `atrium_key`（`vault_key`→`CANTSOCKETVAULTKEY`、其它→`NOTATRIUMKEY`）；`OnKeyGiven` 停交易、开 `pickable:SetUp("atrium_key", 1000000)`，推 `atriumpowered` 等事件；`Destabilize`／`LaunchKey` 用 `LaunchAt` 补发钥匙。 | 大门端逻辑；补发走生成新钥匙，不是复用旧实体。 | [交易校验](../../../raw/current/scripts/prefabs/atrium_gate.lua#L177-L186)、[嵌门](../../../raw/current/scripts/prefabs/atrium_gate.lua#L188-L209)、[补发](../../../raw/current/scripts/prefabs/atrium_gate.lua#L373-L395) |
| `API／数据：charlie_hand_keystone 配方` | 钥匙是查理之手基石配方的材料之一。查理之手按 `atriumpowered` 状态**替换 `CONSTRUCTION_PLANS["charlie_hand_keystone"]` 的表项**：未通电指向 `NO_POWER_CONSTRUCTION_PLAN = {atrium_key, vault_key}`，通电后指向 `ATRIUM_POWERED_CONSTRUCTION_PLAN = {vault_key}`（去掉 `atrium_key`）。 | 按 `atriumpowered` 状态切换的是全局表项引用，不是原地改配料表；配方名固定 `charlie_hand_keystone`。 | [表项替换](../../../raw/current/scripts/prefabs/charlie_hand.lua#L301-L306)、[配方](../../../raw/current/scripts/recipes.lua#L1562) |
| `作祟：MakeHauntableLaunch` | 本体调用一次。 | **只弹飞**，回调返回 true，不点燃也不砸碎。 | [调用](../../../raw/current/scripts/prefabs/atrium_key.lua#L98)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[组合工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131) |

## 典型接入

### 给玩家一个拾取提示

- 前提与选择：本体已挂 `inventoryitem`，`onputininventory` 时给**玩家**播一句台词；不改本体结构，只在服务端 `AddPrefabPostInit` 里追加监听。事件的第二参数 `owner` 是**直接放入者**，可能是背包或箱子而非玩家（[事件参数](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360)），因此不能直接假定它有 `talker`。
- 生效与撤销：拾取即触发；钥匙被删时随实体清理，无额外注销。
- 原版依据：本体 `inventoryitem` 与图标同监听 `onputininventory`（[L92](../../../raw/current/scripts/prefabs/atrium_key.lua#L92)、[L113](../../../raw/current/scripts/prefabs/atrium_key.lua#L113)）。

```lua
-- modmain.lua 服务端：玩家拿到远古钥匙时给一句提示
AddPrefabPostInit("atrium_key", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    inst:ListenForEvent("onputininventory", function(inst, owner)
        -- owner 可能是背包/箱子；沿 inventoryitem 链取最外层玩家再播报
        local item = owner and owner.components.inventoryitem
        local player = item and item:GetGrandOwner() or owner
        if player and player.components.talker then
            player.components.talker:Say("拿到了远古钥匙。")
        end
    end)
end)
```

- 调整与验证：若只判断直接 `owner.components.talker`，钥匙被放进背包/箱子时不会播报；上面的 `GetGrandOwner`（[递归](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)）取最外层玩家。台词的 .po 键需自备，`Say` 直接传字符串不进本地化表；若不要播报、只要逻辑通知，可改为给服务器推自定义事件，不依赖 talker。

## 常见陷阱与限制

- **“挂在身上图标就该亮/停了就没图标”均有误区。** 入包/入容器走 `topocket`，图标改挂当前外层实体并 `maprevealable:Stop()`；`Stop` 只取消周期揭示 task 与揭示来源，不等于删掉 MiniMapEntity 图标（图标仍在，但受 `nightmaretracker` 限制）。落地 `toground` 才 `Start()` 恢复周期探测（[L39-L59](../../../raw/current/scripts/prefabs/atrium_key.lua#L39-L59)、[Stop 实现](../../../raw/current/scripts/components/maprevealable.lua#L253-L261)）。
- **`nonpotatable` 的实际作用是传送机容器拒收，不是“入锅烧毁”。** 真实消费是 `teleportato_base.itemtestfn` 返回 `not HasTag("nonpotatable")`；`BurnNonpotatableInContainer` 在源码内无调用方。普通/档案/便携锅按 `cooking.IsCookingIngredient` 与 `burnt` 门判定，不看该标签（[拒收](../../../raw/current/scripts/containers.lua#L1133-L1135)、[烧毁方法](../../../raw/current/scripts/components/inventory.lua#L1968-L1978)、[锅门](../../../raw/current/scripts/containers.lua#L373-L390)）。
- **`irreplaceable` 只覆盖已核验消费端。** 它让列明的偷窃/拾取/砸碎/销毁端跳过钥匙，但不阻止玩家主动 `SpawnPrefab` 再造一把，也不覆盖未列出标签判断的新消费端（已核验端见上表）。
- **图标非持久、随钥匙重建。** `iconfn` 明确 `persists = false`，本体 `OnRemoveEntity` 主动删图标；读档时图标由本体构造重新 `SpawnPrefab`，不是旧图标续存，且始终跟随当前外层实体（背包/箱子→持有者，落地→本体）（[L145](../../../raw/current/scripts/prefabs/atrium_key.lua#L145)、[生成与父子](../../../raw/current/scripts/prefabs/atrium_key.lua#L111-L114)）。
- **作祟只有弹飞。** `MakeHauntableLaunch` 和 `MakeHauntableLaunchAndIgnite`、`MakeHauntableLaunchAndSmash` 共用抛飞回调，名字里的点燃或砸碎都不执行（[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[组合工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本体物品使用普通抛飞回调。点燃和砸碎组合也使用同一回调，不点燃或砸碎。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，build 26474873；核验 2 注册、图标非持久随钥匙重建与跟随当前外层实体、`topocket`/`toground` 父节点切换、`maprevealable:Stop` 的实际作用与 `nightmaretracker` 限制、`irreplaceable` 已核消费端与 `nonpotatable` 的 teleportato 容器拒收（烧毁方法无调用、锅走食材门）、世界状态标签两处置位、大门嵌门与补发、基石配方的 CONSTRUCTION_PLANS 表项替换、作祟注释段、简中名称 `.po` 实显。未覆盖：大门状态机全流程、查理之手过场、游戏运行。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
