---
title: "传送机零件族（teleportato_ring／box／crank／potato）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "四个传送机零件由同一 makefn／TeleportatoPart 工厂产出，注册名是 teleportato_ring／box／crank／potato（teleportato_parts 只是文件名，非注册名）。四件共享资源与构造，带 irreplaceable＋teleportato_part 标签，被传送机按标签接受、按四个精确 prefab 名计件。齐套禁交易后按找到的首个 rodbase 的锁状态决定等待或延时通电，通电设置确认回调，切关函数为空实现。"
aliases: ["teleportato_parts", "teleportato_ring", "teleportato_box", "teleportato_crank", "teleportato_potato", "环状装置", "盒状装置", "曲柄装置", "金属土豆状装置", "传送机零件", "传送机部件", "Ring Thing", "Box Thing", "Crank Thing"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/teleportato_parts.lua", "prefabs/teleportato.lua", "prefabs/diviningrod.lua", "actions.lua", "prefablist.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 传送机零件族（teleportato_ring／box／crank／potato）

## 快速判断

- 四件任务物品共用 `makefn(name, frame)` 与 `TeleportatoPart(name, frame)` 工厂，使用不同动画帧与图标。交给传送机计件，齐套时若找到的首个 `rodbase` 带锁且仍锁着，则等待 `powerup`，其余情况延时 0.5 秒通电。通电会设置旧确认回调，切关函数为空实现。[工厂](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L12-L52)、[齐套分支](../../../raw/current/scripts/prefabs/teleportato.lua#L163-L172)、[切关函数](../../../raw/current/scripts/prefabs/teleportato.lua#L16-L45)
- 优先使用：查通电门禁与件数读 `teleportato.lua` 的 `ItemTradeTest`／`TestForPowerUp`；查探矿杖追踪读 `diviningrod.lua`；本页只写零件侧。[装配消费](../../../raw/current/scripts/prefabs/teleportato.lua#L130-L165)
- 重要副作用：四件带 `irreplaceable`＋`teleportato_part` 标签；`SetSinks(true)` 落水沉没；作祟只弹飞。[构造 L20-L44](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L20-L44)
- 修改边界：本页只覆盖这四个零件；传送机本体／关卡传送流程、`teleportato_adventure_parts_build` 与冒险版图标的实际使用点未在本文件出现（见[常见陷阱](#常见陷阱与限制)）。[资源声明 L1-L10](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L1-L10)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `teleportato_ring` | `TeleportatoPart("teleportato_ring","ring")` → `Prefab(name, makefn(name,frame), assets)`；`makefn` 网络段（Transform／AnimState／Network；`MakeInventoryPhysics`；bank `parts`、播 `frame`；`scrapbook_anim=frame`；加 `irreplaceable`／`teleportato_part`）→ `SetPristine` → 客户端返回 → master（inspectable、inventoryitem＋`SetSinks(true)`、`AnimState:SetBuild("teleportato_parts_build")`、`tradable`、`MakeHauntableLaunch`） | 动画帧 `ring`；简中名“环状装置”。[L54](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L54)、[po L353110-L353112](../../../raw/current/scripts/languages/chinese_s.po#L353110-L353112) |
| `teleportato_box` | 同上，frame `lever` | 简中名“盒状装置”。[L55](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L55)、[po L353090-L353092](../../../raw/current/scripts/languages/chinese_s.po#L353090-L353092) |
| `teleportato_crank` | 同上，frame `support` | 简中名“曲柄装置”。[L56](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L56)、[po L353100-L353102](../../../raw/current/scripts/languages/chinese_s.po#L353100-L353102) |
| `teleportato_potato` | 同上，frame `potato` | 简中名“金属土豆状装置”。[L57](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L57)、[po L353105-L353107](../../../raw/current/scripts/languages/chinese_s.po#L353105-L353107) |

- **实际返回逐字核实**：文件返回 `TeleportatoPart("teleportato_ring","ring"), TeleportatoPart("teleportato_box","lever"), TeleportatoPart("teleportato_crank","support"), TeleportatoPart("teleportato_potato","potato")`。`teleportato_parts` 是文件名与 `prefablist` 中的族条目（L1272），**不是任何一件物品的注册名**；静态索引按 `Prefab("teleportato_parts",...)` 查不到属预期。[L50-L57](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L50-L57)、[prefablist L1272](../../../raw/current/scripts/prefablist.lua#L1272)
- 四件共享同一 `assets`（`teleportato_parts.zip`／`teleportato_parts_build.zip`／`teleportato_adventure_parts_build.zip`＋四张 adv 图标）与同一 `makefn`，差异只有传入的 `frame`；bank 恒为 `parts`，build 恒为 `teleportato_parts_build`（在 master 段设置）。[L1-L10](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L1-L10)、[L40](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L40)

## 关键流程：多件共享工厂与装配

- 共享工厂：`TeleportatoPart(name, frame)` 中 `name` 只作 `Prefab` 注册名；`frame` 同时用于 `PlayAnimation(frame, false)` 与 `inst.scrapbook_anim = frame`，是四件唯一的差异来源（L23–L24）。四件走同一初始化链，无各自专属组件或变体分支。[L12-L52](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L12-L52)
- 标签用途与计件分离：`irreplaceable` 标记任务物品。`ItemTradeTest` 只按 `teleportato_part` 标签决定是否接受交易（不校验名称），但真正计件由 `ItemGet` 完成：`collectedParts[item.prefab] ~= nil` 才置 true，而 `collectedParts` 初始键只有 `teleportato_ring`／`teleportato_crank`／`teleportato_box`／`teleportato_potato` 四个精确 prefab 名——别家带同标签的物品能被接受却不会计入进度。[零件标签 L26-L27](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L26-L27)、[ItemTradeTest L130-L135](../../../raw/current/scripts/prefabs/teleportato.lua#L130-L135)、[ItemGet L176-L182](../../../raw/current/scripts/prefabs/teleportato.lua#L176-L182)、[collectedParts 初值 L280](../../../raw/current/scripts/prefabs/teleportato.lua#L280)
- `partSymbols` 把四件映射到 `RING`／`CRANK`／`BOX`／`POTATO`。`TestForPowerUp` 按 `collectedParts` 显示已收件的符号，缺任何一件就设 `allParts=false` 并跳过通电分支。齐套先停交易，再用 `FindFirstEntityWithTag("rodbase")` 取首个底座。它带锁且仍锁着时，装置向它发 `ready`，并监听 `powerup`。找不到、首个无锁组件或已解锁时，装置排 0.5 秒后通电，即使另一个底座还上锁。`PowerUp` 播 `power_on`→`idle_on`、置 `activatable.inactive=true`，并将 `travel_action_fn` 设为确认回调。底座解锁后发送事件的目标见 [[reference/prefabs/teleportato#交件与通电]]。[齐套与通电时序](../../../raw/current/scripts/prefabs/teleportato.lua#L151-L174)、[通电回调](../../../raw/current/scripts/prefabs/teleportato.lua#L137-L149)
- `travel_action_fn` 指向旧确认函数 `CheckNextLevelSure`，`ACTIONS.TRAVEL.fn` 可转调它。旧确认请求暂停，两个选项都会恢复。如果手动触发旧确认并成功执行「是」，会把 `GetPlayer().is_teleporting` 置为 true，1 秒后调用的空切关函数没有清除该字段。Build 26797476 的生命、饥饿、理智与体温组件仍会读取此标记，具体分支和适用范围见 [[reference/prefabs/teleportato#激活确认与读档]]。[确认函数](../../../raw/current/scripts/prefabs/teleportato.lua#L51-L76)、[切关函数](../../../raw/current/scripts/prefabs/teleportato.lua#L16-L45)、[TRAVEL](../../../raw/current/scripts/actions.lua#L3719-L3724)
- 探矿杖：`diviningrod` 首次使用时缓存追踪列表，候选三类——带 `teleportato` 标签、带 `teleportato_part` 标签，或 `v.prefab == "adventure_portal"`（第三项按 prefab 名判断，不是标签）；遍历时再过滤 `v:IsValid() and not v:IsInLimbo()`，无效或 limbo 对象不参与最近距离比较。[FindClosestPart L24-L46](../../../raw/current/scripts/prefabs/diviningrod.lua#L24-L46)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| [[reference/prefabs/teleportato#交件与通电|木制装置（teleportato_base）]] | trader 按 `teleportato_part` 标签接受、按四个精确 prefab 名计件。齐套禁交易，首个 `rodbase` 有锁且仍锁着时等 `powerup`，否则 0.5 秒后通电 | 消费四件。通电设置旧确认回调，切关函数为空实现 | [ItemTradeTest L130-L135](../../../raw/current/scripts/prefabs/teleportato.lua#L130-L135)、[ItemGet L176-L182](../../../raw/current/scripts/prefabs/teleportato.lua#L176-L182)、[TestForPowerUp L153-L174](../../../raw/current/scripts/prefabs/teleportato.lua#L153-L174)、[主机注册](../../../raw/current/scripts/prefabs/teleportato.lua#L288) |
| `API／数据：partSymbols` | 四件 → 显示符号映射，供集齐显示 Hide／Show | 传送机内部 | [符号映射](../../../raw/current/scripts/prefabs/teleportato.lua#L151) |
| `Prefab：diviningrod` | 探矿杖把带 `teleportato_part` 的实体作追踪目标 | 读取标签，首次使用时缓存 | [L29-L33](../../../raw/current/scripts/prefabs/diviningrod.lua#L29-L33) |
| `helper：MakeHauntableLaunch` | 作祟只弹飞，不点燃 | 四件共用 | [L44](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L44)、[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |
| `资源：teleportato_adventure_parts_build`／adv 图标 | 在 `assets` 声明，但本工厂未 `SetBuild` 到它 | 使用点未在本文件出现，见陷阱 | [声明 L5-L9](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L5-L9)、[实际 build L40](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L40) |

## 常见陷阱与限制

- **族名不是注册名**：`teleportato_parts` 只出现在文件名与 `prefablist`；四件的注册名是 `teleportato_ring`／`box`／`crank`／`potato`。排查生成／掉落按这四个字面名或 `teleportato_part` 标签，别搜 `teleportato_parts` 当注册名。[L54-L57](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L54-L57)
- **冒险版资源是声明缺口**：`assets` 列了 `teleportato_adventure_parts_build` 与四张 adv 图标，但 `makefn` 始终 `SetBuild("teleportato_parts_build")`；冒险版 build／图标的实际使用点不在本文件，未核实（不推断皮肤／模式逻辑）。[L5-L9](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L5-L9)、[L40](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L40)
- **作祟只弹飞**：`MakeHauntableLaunch` 直接注册抛飞回调，不点燃；四件无腐坏／无堆叠（完整工厂未挂 `perishable`／`stackable`）。[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[工厂 L12-L47](../../../raw/current/scripts/prefabs/teleportato_parts.lua#L12-L47)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本物品使用 MakeHauntableLaunch，直接抛飞、不点燃，未调用点燃组合。仅静态核对，未实机测试。
- 源码审阅 2026-11-17，build 26474873。覆盖四件注册、共享工厂、译名、按标签接受与按精确名计件、通电和旧确认接线、探测杖追踪与冒险资源声明。
- 2026-11-28 对照 Steam build 26797476 核对首个底座的选择、旧确认玩家标记及注册表所引四处简中名称。`TELEPORTATO_BOX`、`TELEPORTATO_CRANK`、`TELEPORTATO_POTATO`、`TELEPORTATO_RING` 的 PO 键、译文和锚点行号与 26474873 一致。
- 未覆盖项：未运行游戏；`teleportato` 本体生成、`teleportato_adventure_parts_build` 实际使用点、四件具体掉落来源未展开。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
