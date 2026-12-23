---
title: "灵魂容器（graveurn）"
created: 2026-11-17
updated: "2026-12-20"
type: prefab
summary: "原版灵魂容器（graveurn）是温蒂技能线上制造与使用的挖墓工具：需 wendy_makegravemounds 制作、wendy_gravestone_1 赋予使用动作；GRAVEDIG 先让它存档降阶掉花瓣、再让目标销毁本体，两步都不产出 dug_gravestone；收坟后转为可部署物，落点不能有平台，部署按记录还原或降级新建墓碑、自身移除。"
aliases: ["graveurn", "灵魂容器", "graveurn_placer", "挖墓容器", "墓碑容器", "回收墓碑容器", "灵瓮"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/graveurn.lua", "prefabs/gravestone.lua", "actions.lua", "componentactions.lua", "prefabs/skilltree_wendy.lua", "components/inventoryitem_replica.lua", "entityscript.lua", "mainfunctions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 灵魂容器（graveurn）

> 本页是原版实现入口。被收纳的墓碑本体见 [[reference/prefabs/gravestone]]；掉回的花瓣见 [[reference/prefabs/petals]]；灰烬端见 [[reference/prefabs/ashes-and-charcoal]]、贝壳端见 [[reference/prefabs/shell-materials]]。

## 快速判断

- 职责与适用：`graveurn` 是温蒂技能线的**可拾取挖墓工具**（tag `graveplanter`），空态用 `gravedigger` 挖走墓碑，把整座坟（含皮肤、墓石编号、土堆已挖状态）的存档记录收进自身；收坟后变成 `deployable`，可把墓碑还原到地面。它**不是**挖墓动作产出的库存墓碑（`dug_gravestone` 是另一注册、其获得入口本版未核实）。做"收墓／迁坟／带墓碑回基地"时读本页，工厂在 [L172-L216](../../../raw/current/scripts/prefabs/graveurn.lua#L172-L216)。
- 优先使用：查"灵魂容器怎么用／收坟掉什么／怎么还原墓碑"到本页；墓碑生成小幽灵、装饰计时等本体行为读 [[reference/prefabs/gravestone]]。
- 重要副作用：收坟时把已装饰墓碑的 `upgradeable` 阶段退回 1 并按 `WENDYSKILL_GRAVESTONE_DECORATECOUNT`×50% 掉回 `petals`（[OnGraveDiggerUsed](../../../raw/current/scripts/prefabs/graveurn.lua#L120-L141)）；部署时按存档 `SpawnSaveRecord` 还原，记录缺失或返回 nil 时降级 `SpawnPrefab("gravestone")` 新建，并播放置音效（[OnDeployed](../../../raw/current/scripts/prefabs/graveurn.lua#L60-L72)）。
- 修改边界：只覆盖 `graveurn`／`graveurn_placer` 两注册的工厂、gravedigger↔deployable 转换、placer 的 netvar 同步与存读档；墓碑本体、`mound`、小幽灵、温蒂技能树内部不展开。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `graveurn` | `fn`：Transform／AnimState／Network → MakeInventoryPhysics／Floatable、bank／build `graveurn`、`idle_empty`、tag `graveplanter`、三个 placer netvar（`graveskin`／`graveid`／`ismounddug`）→ `SetPristine` → 非主模拟早退；主模拟挂 `gravedigger`(`onused`)、`inspectable`(`getstatus`)、`inventoryitem`（图标 `graveurn_empty`）、`OnSave`／`OnLoad` | 空态容器；[L172-L216](../../../raw/current/scripts/prefabs/graveurn.lua#L172-L216)、[注册](../../../raw/current/scripts/prefabs/graveurn.lua#L291) |
| `graveurn_placer` | `MakePlacer("graveurn_placer", "gravestone", "gravestones", "grave1", ..., PlacerPostinit)`；`PlacerPostinit` 造一个非联网 `mound` 子实体并 `LinkEntity`，`Placer_OnSetBuilder` 按 netvar 设皮肤／墓石动画／土堆 dug 态 | 放置预览，含土堆预览；[L220-L286](../../../raw/current/scripts/prefabs/graveurn.lua#L220-L286)、[注册](../../../raw/current/scripts/prefabs/graveurn.lua#L292) |

**名称**：`STRINGS.NAMES.GRAVEURN` 的 msgid 为 "Spirit Vessel"，简中实显"灵魂容器"（[po](../../../raw/current/scripts/languages/chinese_s.po#L346169-L346172)）。按 B12 命名裁决采用简中实显"灵魂容器"作主名，旧称作检索别名保留；不是"墓碑"——后者是 `gravestone`（[[reference/prefabs/gravestone]]）。两注册名逐字取自实参／`MakePlacer` 首参，与文件名一致。

**制作与使用入口（三项技能/推导分别核过）**：
- **制作**：`recipes.lua` 的 `Recipe2("graveurn", {ash×1, slurtle_shellpieces×1}, TECH.NONE, {builder_skill="wendy_makegravemounds"})` 只有 `builder_skill="wendy_makegravemounds"` 一项门槛，无科技要求（[配方](../../../raw/current/scripts/recipes.lua#L160)）；同技能的 `wendy_gravestone` 配方产物是 `wendy_recipe_gravestone`、其 `image` 借用了 `dug_gravestone.tex`，不是本注册（[L161](../../../raw/current/scripts/recipes.lua#L161)）。
- **使用动作**：`ACTIONS.GRAVEDIG` 的候选由 `componentactions.lua` 给出——目标带 `gravediggable` 且**操作者带 `gravedigger_user` tag**才列出（[componentactions.lua L1343-L1347](../../../raw/current/scripts/componentactions.lua#L1343-L1347)）；该 tag 由温蒂技能 `wendy_gravestone_1` 的 `onactivate` 添加、`ondeactivate` 移除（[skilltree_wendy.lua L210-L227](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L210-L227)），与制作的 `wendy_makegravemounds` 不是同一项。
- **placer 名称**：`graveurn_placer` 并非配方字段指定，而是 `InventoryItem:GetDeployPlacerName()` 在物品带 `deployable` 且无 override 时按 `prefab.."_placer"` 后缀推导出的名字（[inventoryitem_replica.lua L360-L369](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369)），对应本文件 `MakePlacer` 的动态库存物品预览。

未检索到世界生成布点或掉落表直接产出本注册。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：gravedigger` | 空态挂 `gravedigger`，`onused = OnGraveDiggerUsed`（降阶＋掉花瓣＋存档），由 `ACTIONS.GRAVEDIG.fn` 先调用，再让目标 `DigUp` 销毁；收坟后 `RemoveComponent("gravedigger")` | 主模拟；仅空容器持有，收坟后移除；本步不产出 `dug_gravestone` | [挂载](../../../raw/current/scripts/prefabs/graveurn.lua#L203-L204)、[移除](../../../raw/current/scripts/prefabs/graveurn.lua#L103)、[顺序](../../../raw/current/scripts/actions.lua#L6239-L6253) |
| `组件：deployable` | 收坟或读回墓碑记录后动态添加，设 `DEPLOYMODE.CUSTOM`，`ondeploy = OnDeployed` | 主模拟；空态没有此组件 | [添加](../../../raw/current/scripts/prefabs/graveurn.lua#L105-L107) |
| `组件：inspectable` | `getstatus = GetStatus`，持有记录时返回 `HAS_SPIRIT` | 主模拟；空态返回 nil | [挂载](../../../raw/current/scripts/prefabs/graveurn.lua#L206-L207)、[状态](../../../raw/current/scripts/prefabs/graveurn.lua#L145-L147) |
| `组件：inventoryitem` | 图标随状态切换：空态 `graveurn_empty`，收坟后 `graveurn` | 主模拟；`ChangeImageName` 在两个阶段各调用一次 | [空态](../../../raw/current/scripts/prefabs/graveurn.lua#L209-L210)、[收坟后](../../../raw/current/scripts/prefabs/graveurn.lua#L101) |
| `Replica／同步：placer netvar` | `graveskin`(net_hash)／`graveid`(net_tinybyte)／`ismounddug`(net_bool) 由容器写入，placer 侧 `Placer_OnSetBuilder` 读取 | 端界：netvar 在 `SetPristine` 前声明、主模拟赋值；`inventoryitem` 在 replica 白名单，本组件本身不在 | [声明](../../../raw/current/scripts/prefabs/graveurn.lua#L188-L193)、[写入](../../../raw/current/scripts/prefabs/graveurn.lua#L76-L96)、[读取](../../../raw/current/scripts/prefabs/graveurn.lua#L220-L246) |
| `Prefab：gravestone` | 部署时 `SpawnSaveRecord(_grave_record)` 优先还原；记录缺失或返回 nil 时降级 `SpawnPrefab("gravestone")` 新建 | 主模拟；还原保留皮肤／墓石编号／墓志铭／土堆已挖态；幽灵的外部引用不由容器独立保存／重链 | [部署](../../../raw/current/scripts/prefabs/graveurn.lua#L60-L72) |
| `Prefab：petals` | 收走已装饰（stage>1）墓碑时按 3 次 ×50% 掉回花瓣 | 主模拟；用 `TryLuckRoll`／幸运公式 | [掉花瓣](../../../raw/current/scripts/prefabs/graveurn.lua#L126-L136) |
| `API：SpawnSaveRecord／GetSaveRecord` | `target:GetSaveRecord()` 收坟时存下；`SpawnSaveRecord(inst._grave_record)` 部署时还原 | 主模拟；存档记录存于 `inst._grave_record`，随容器 `OnSave`／`OnLoad` 走 | [收](../../../raw/current/scripts/prefabs/graveurn.lua#L140)、[还原](../../../raw/current/scripts/prefabs/graveurn.lua#L61)、[存读档](../../../raw/current/scripts/prefabs/graveurn.lua#L151-L161) |
| `资源：`anim/gravestone*.zip` 相关、INV_IMAGE `graveurn`/`graveurn_empty` | 库存图标两态、placer 用 `gravestones` build | 原版资源；placer 的土堆用 gravestone bank | [assets](../../../raw/current/scripts/prefabs/graveurn.lua#L1-L7) |

## 关键流程

### 收坟 → 转为可部署

1. 空容器被当挖墓工具用在墓碑上：`ACTIONS.GRAVEDIG.fn` 先调 `tool.components.gravedigger:OnUsed`（即 `OnGraveDiggerUsed`）——读目标 `upgradeable`，若 `GetStage() > 1`（已装饰）则 `SetStage(1)` 退回未装饰，并按 `TUNING.WENDYSKILL_GRAVESTONE_DECORATECOUNT`(3) 次、每次 50% 幸运判定掉 `petals`；随后动作才调目标的 `DigUp` 播放墓石滑落、土堆侵蚀并延时删本体（[actions.lua L6239-L6253](../../../raw/current/scripts/actions.lua#L6239-L6253)、[L120-L136](../../../raw/current/scripts/prefabs/graveurn.lua#L120-L136)、[掉数](../../../raw/current/scripts/tuning.lua#L8639)）。存档降阶与销毁是同一动作的先后两步，都不产出 `dug_gravestone`。
2. 调用 `SetGraveSaveData(inst, target:GetSaveRecord())` 存下整座墓碑的存档记录（[L140](../../../raw/current/scripts/prefabs/graveurn.lua#L140)）。这一步刻意放在 graveurn 而非 gravestone，以免把 `upgradeable` 的升级数据一起存进去（源码注释见 [L123](../../../raw/current/scripts/prefabs/graveurn.lua#L123)）。
3. `SetGraveSaveData` 换图标为 `graveurn`、移除 `gravedigger`、加 `deployable` 并设自定义模式和 `ondeploy`、`SetPlacerNetVars` 写入预览 netvar，并挂 `OnEntityWake`／`OnEntitySleep` 与 `exitlimbo`／`enterlimbo` 监听管理闲时动画（[L98-L118](../../../raw/current/scripts/prefabs/graveurn.lua#L98-L118)）。

### 部署还原

- 收坟和[读回墓碑记录](../../../raw/current/scripts/prefabs/graveurn.lua#L151-L161)都用自定义落点检查。两端在 `SetPristine` 前[挂接](../../../raw/current/scripts/prefabs/graveurn.lua#L195-L201) `_custom_candeploy_fn`。落点有平台就拒绝，否则返回 `Map:CanDeployAtPoint(pt, inst, mouseover)` 的结果（[检查](../../../raw/current/scripts/prefabs/graveurn.lua#L165-L170)）。通过部署检查后，`OnDeployed` 先取 `inst._grave_record ~= nil and SpawnSaveRecord(inst._grave_record) or SpawnPrefab("gravestone")`：记录缺失（`nil`）**或 `SpawnSaveRecord` 返回 nil** 都走 `or` 的降级分支新建一座墓碑；再设置落点、播 `grave<id>_place`→`grave<id>` 动画、按部署者是否有 `SoundEmitter` 播 `meta5/wendy/place_gravestone`，最后 `inst:Remove()`（[L60-L72](../../../raw/current/scripts/prefabs/graveurn.lua#L60-L72)）。降级新建的墓碑不保留原墓志铭／皮肤，还原分支才保留。

## 常见陷阱与限制

- **边界：组件是"转换"不是"常驻"。** `gravedigger` 只在空态存在，`deployable` 只在收坟或读回墓碑记录后添加；不要把两者当作同时挂载，也不要因为看到 `gravedigger` 就认为它能一直挖坟（收坟后已被移除）。[挂载](../../../raw/current/scripts/prefabs/graveurn.lua#L203-L204)、[移除](../../../raw/current/scripts/prefabs/graveurn.lua#L103)、[添加](../../../raw/current/scripts/prefabs/graveurn.lua#L105-L107)
- **时序：netvar 只在有记录时写入。** `SetPlacerNetVars` 开头 `if record == nil then return end`，`skinname`／`stone_index`／土堆 dug 各有独立非空判断；空容器不会给 placer 预览写入任何形态数据。[实现](../../../raw/current/scripts/prefabs/graveurn.lua#L76-L96)
- **误区：收坟与 `dug_gravestone` 无关。** `dug_gravestone` 是另一注册，本版**常规获得入口未核实**——`GRAVEDIG` 的工具存档降阶与目标挖除两步都不产出它（[actions.lua L6239-L6253](../../../raw/current/scripts/actions.lua#L6239-L6253)）。本流程只把墓碑存档记录存进容器，部署时还原／降级新建地面墓碑；见 [[reference/prefabs/gravestone]] 的获得入口缺口。[OnDeployed](../../../raw/current/scripts/prefabs/graveurn.lua#L60-L72)
- **边界：墓碑记录与幽灵外部引用分别保存。** 原墓碑有持久小幽灵时，`onsave` 会把 GUID 写进 `data.ghost_id`，并通过 refs 返回该 GUID；`GetSaveRecord()` 分别返回 record 与 references。`graveurn` 的 `SetGraveSaveData(inst, target:GetSaveRecord())` 只接收 record，故容器记录可以保留 `ghost_id` 字段，但容器保存时未继续返回对应 refs。部署调用 `SpawnSaveRecord` 后，容器也没有通过自身 postpass 重建幽灵的 `LinkToHome` 关系。[墓碑存读档](../../../raw/current/scripts/prefabs/gravestone.lua#L182-L209)、[双返回值](../../../raw/current/scripts/entityscript.lua#L308-L315)、[容器取值与保存](../../../raw/current/scripts/prefabs/graveurn.lua#L140-L160)、[部署](../../../raw/current/scripts/prefabs/graveurn.lua#L60-L72)
- **边界：闲置动画自行管理。** `OnEntityWake`／`OnEntitySleep` 用 `funnyidletask` 定时随机播待机动画，进 limbo 时取消并回 `idle_empty`；这是纯表现调度，与收坟／部署状态无关。[L11-L56](../../../raw/current/scripts/prefabs/graveurn.lua#L11-L56)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。灵魂容器收坟或读回记录后转入自定义部署，拒绝平台上的落点，再按地图判断能否放置。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，steam-buildid 26474873。`prefabs/graveurn.lua` 全文逐行核对（两注册、fn、收坟／部署／placer 三流程、`OnSave`／`OnLoad`）；`gravestone.lua` 只核回收对照；`recipes.lua` 配方与 `tuning.lua` 掉花瓣次数、`.po` 名称键按精确键命中。外检 R21/R22 轮补核 `actions.lua` GRAVEDIG 两步顺序、`componentactions.lua` 动作候选与 `skilltree_wendy.lua` 的 `gravedigger_user` 来源、`inventoryitem_replica.lua` 的 placer 后缀推导。
- 未覆盖：`gravedigger` 组件内部、动画帧长、placer 与引擎父子清理细节、其他技能分支、幽灵迁移的实机行为。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
