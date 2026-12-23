---
title: "火花柜（security_pulse_cage 族）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/security_pulse_cage.lua 双注册的安保脉冲捕捉笼：空柜有 security_powerpoint 标签供档案馆电脉冲附体、附体即换成满柜；满柜是对宝库钥匙激活器放电、激活休眠柱卫的定靶物品，也是三件月之锻造装备的核心材料。"
aliases: ["security_pulse_cage", "security_pulse_cage_full", "火花柜", "Spark Ark", "安保脉冲笼", "安保脉冲笼（空柜／满柜）"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/security_pulse_cage.lua", "prefabs/archive_props.lua", "prefabs/vault_key_activator.lua", "prefabs/vault_pillar_guard.lua", "prefabs/wagstaff_npc.lua", "components/useabletargeteditem.lua", "components/wagpunk_arena_manager.lua", "componentactions.lua", "actions.lua", "recipes.lua", "prefabs/staff_common.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 火花柜（security_pulse_cage 族）

## 快速判断

- 职责与适用：`prefabs/security_pulse_cage.lua` 注册两件 item：空柜 `security_pulse_cage` 与满柜 `security_pulse_cage_full`（官方简中同显"火花柜"，[po L351865-L351867](../../../raw/current/scripts/languages/chinese_s.po#L351865-L351867)、[L351870-L351872](../../../raw/current/scripts/languages/chinese_s.po#L351870-L351872)）。空柜用来捕捉档案馆电脉冲（archive_security_pulse），满柜用来给宝库钥匙激活器放电或唤醒休眠柱卫，并作为三件月之锻造装备的必需材料。
- 优先使用：想复现"实体被某类使者附体后变体"的机制，看"空柜：附体换柜"；要做"选中物品→点目标"的定靶道具，看"满柜：定靶使用"。
- 重要副作用：空柜附体时**脉冲实体被移除**；满柜使用后回吐一枚空柜并消耗自身。
- 修改边界：电脉冲的 AI/Brain、宝库 trial 流程、月之锻造装备本体不展开；`archive_security_pulse` 只写到附体与 Despawn 所需。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `security_pulse_cage`（空柜） | `EmptyCageFn` → `CommonFn(EmptyCageCommonFn, "idle_empty")`：Transform＋AnimState＋Network → `MakeInventoryPhysics` → bank/build `security_pulse_cage` 播循环 `idle_empty` → `MakeInventoryFloatable("med", 0.35, 0.7)` → 公共段（标签 `security_powerpoint`）→ SetPristine → 非 master 返回 → master：scrapbook_anim、inspectable、inventoryitem、MakeHauntableLaunch、`OnPossess` + 监听 `possess`。 | item；资源与满柜同 bank/build；`prefabs` 表声明满柜（[L6-L9](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L6-L9)）。[公共工厂 L87-L120](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L87-L120)、[标签 L122-L124](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L122-L124)、[工厂 L153-L164](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L153-L164) |
| `security_pulse_cage_full`（满柜） | `FullCageFn` → `CommonFn(FullCageCommonFn, "idle_full2")` → SetPristine → 非 master 返回 → master：随机帧、`useabletargeteditem` 接 onusefn、OnEntityWake/Sleep 接声效与搞笑待机任务。 | item；公共段加 SoundEmitter＋Light（半径 0.5／intensity 0.5／色 (237,237,209)/255／常开）与 4 个档案馆符号的 LightOverride，两端的定靶有效性测试 `UseableTargetedItem_ValidTarget` 在 SetPristine 前赋值（客户端可用）。[满柜公共段 L135-L151](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L135-L151)、[工厂 L196-L214](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L196-L214) |

## 空柜：附体换柜

- **附体来源**：档案馆电脉冲 `archive_security_pulse`（带 `power_point` 标签）每 0.25 秒找 0.2 距离内带 `security_powerpoint` 标签的实体并 `PushEvent("possess", {possesser})`（[archive_props.lua L424](../../../raw/current/scripts/prefabs/archive_props.lua#L424)、[L499-L514](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L514)、[轮询 L629](../../../raw/current/scripts/prefabs/archive_props.lua#L629)）；同标签实体还有宝库钥匙激活器、休眠柱卫、档案蜈蚣（各自页/源码）。带 health 的目标在其生命低于 `MED_THRESHOLD_DOWN` 时免于附体（[L506-L509](../../../raw/current/scripts/prefabs/archive_props.lua#L506-L509)）；空柜无 health 不受此过滤。
- **换柜**：空柜 `OnPossess` 校验脉冲带 `power_point` 后移除脉冲，`ReplacePrefab` 成满柜并播 `trap`→`idle_full2`（[L68-L83](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L68-L83)、[接线 L160-L161](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L160-L161)）；`OnPossess` 同时暴露为 `inst.OnPossess` 供模组直接调用（代码注释 `-- Mods`）。
- **满柜待机表现**：wake（含 exitlimbo）播 `leave_LP` 环绕声并排 7–12 秒的搞笑待机任务（`idle_full`→`idle_full2`），sleep/enterlimbo 取消（[L29-L64](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L29-L64)、[L208-L211](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L208-L211)）。

## 满柜：定靶使用

施工完成的塔、试炼守卫与两条唤醒路径见 [[reference/prefabs/vault-pillar-guard#唤醒与活动态|戍卫塔的唤醒与活动态]]。

- **动作候选**（收集阶段）：componentactions 的 `useabletargeteditem` 分支按满柜两端的 `FullCage_UseableTargetedItem_ValidTarget`（[L126-L133](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L126-L133)，SetPristine 前赋值、客户端可用）或 `<prefab>_targeter` 标签在目标上收 `USEITEMON`，要求满柜未带 `inuse_targeted` 标签且不骑乘（[componentactions.lua L1909-L1914](../../../raw/current/scripts/componentactions.lua#L1909-L1914)）；目标资格为 [[reference/prefabs/vault_refiner_pedestal#脉冲基座与杠杆|脉冲基座]] `vault_key_activator`（须 `IsEmpty`，即处于 `activator_off_idle` 态，[vault_key_activator.lua L54-L56](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L54-L56)）或 `vault_pillar_guard_dormant`（须 `IsCrafted`）。
- **执行门禁**：`USEITEMON.fn` 在服务器只复查满柜仍有 useabletargeteditem 组件且 `CanInteract()`（不在占用态），随后 `StartUsingItem`——不重跑目标资格测试（[actions.lua L3352-L3364](../../../raw/current/scripts/actions.lua#L3352-L3364)）。
- **目标回调的二次状态检查**（[FullCage_OnUsedOnTargetedItem L166-L177](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L166-L177)）：回调按 `target.prefab` 分流，不重新校验候选阶段的资格测试。激活器分支直接 `PushEvent("ms_depositspark", inst)`——激活器是否真放电由其 `OnDepositSpark` 再查一次当前动画是否仍是 `activator_off_idle`（[vault_key_activator.lua L33-L44](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L33-L44)、放电效果 [L592-L605](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L592-L605)、等同脉冲附体 [L46-L52](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L46-L52)）：候选之后激活器状态已变（如已被放电）时不再放电，但回调照常走完消费。柱卫分支在宝库房间内拒绝（`PILLARGUARD_INVAULT`，`TheWorld.Map:IsPointInVaultRoom`）；否则生成一枚 `archive_security_pulse` 并立即 `Despawn(target)`（在目标处播放电阻散动画，[archive_props.lua L549-L566](../../../raw/current/scripts/prefabs/archive_props.lua#L549-L566)），再 `target:ActivatePillarGuard()`——休眠体 `ReplacePrefab` 成活动柱卫并进 `activate` 态（[vault_pillar_guard.lua L705-L710](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L705-L710)、[L669-L688](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L669-L688)）。
- **消费结果**：两个成功分支最后都生成一枚新空柜、继承 `prevcontainer`/`prevslot`，交给使用者背包或落地物理，满柜 `Remove`（[L179-L193](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L179-L193)）；`StartUsingItem` 只在 onusefn 成功**且实例仍有效**时置占用态（[useabletargeteditem.lua L113-L129](../../../raw/current/scripts/components/useabletargeteditem.lua#L113-L129)）——成功路径满柜已删除，没有存活满柜可供置占用。

## 获得路径与配方

- **空柜**：瓦格斯塔夫变异任务奖励（`Mutations_GiveSecurityPulseCage` 用 `LaunchGameItem` 抛向最近玩家；任务完成且 NPC 睡眠／读档时直接 `ReplacePrefab` 成空柜，[wagstaff_npc.lua L873-L891](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L873-L891)、[L968-L987](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L968-L987)）；瓦格斯工作台配方 `wagpunk_workstation_security_pulse_cage`（铥矿 2＋约束静电 1＋核化液 1，`product="security_pulse_cage"`，[recipes.lua L1025](../../../raw/current/scripts/recipes.lua#L1025)），该配方在击败竞技场瓦格boss后由工作台学习（[wagpunk_arena_manager.lua L1086-L1092](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1086-L1092)）。
- **满柜**：只能由空柜附体而来（见上节）；无配方生产。
- **满柜配方消耗**（月之锻造 `TECH.LUNARFORGING_TWO`、`lunar_forge`，[recipes.lua L857-L859](../../../raw/current/scripts/recipes.lua#L857-L859)）：极地熊獾桶（[[reference/prefabs/beargerfur-sack]]）、冰眼结晶器套装（`deerclopseyeball_sentryward_kit`）、嚎弹炮（`houndstooth_blowpipe`）。
- **拆解**：满柜有 `DeconstructRecipe("security_pulse_cage_full", {security_pulse_cage 1}, {no_deconstruction=true})`，注释明示"不拆时按空柜掉落"（[recipes.lua L1579-L1580](../../../raw/current/scripts/recipes.lua#L1579-L1580)）；`no_deconstruction=true` 会被拆解法杖的 `destroystructure` 直接拒绝（[staff_common.lua L638-L641](../../../raw/current/scripts/prefabs/staff_common.lua#L638-L641)），即满柜不能用拆解法杖处理；哨戒炮台拆解时其满柜配料按 `deconstruct` 标记递归成一枚空柜（[recipes.lua L1674](../../../raw/current/scripts/recipes.lua#L1674)、[lootdropper 递归 L120/L149](../../../raw/current/scripts/components/lootdropper.lua#L120)）。

## 常见陷阱与限制

- **边界：附体窗口极窄**：脉冲的附体搜索半径是 0.2（贴脸），脉冲脑负责把脉冲走到目标上；把空柜放在地上等脉冲路过即可，但"隔空吸脉冲"不成立（[archive_props.lua L424](../../../raw/current/scripts/prefabs/archive_props.lua#L424)、[L501](../../../raw/current/scripts/prefabs/archive_props.lua#L501)）。
- **边界：空柜不只是容器**：空柜无 container 组件，"柜"里不会存东西；它只承担 `security_powerpoint` 标签与附体监听。
- **边界：满柜有效期不限但不可逆**：满柜可以无限期放在背包/箱子里（有环绕声与搞笑待机，仅 wake 时播放）；除"使用"与"配方"外没有把满柜变回空柜的常规玩法入口（拆解法杖被 no_deconstruction 拒绝，锤击不可用——两形态都无 workable）。
- **边界：`PILLARGUARD_INVAULT` 门禁**：对宝库房间内的休眠柱卫使用满柜被显式拒绝，只能在房间外激活（[L170-L172](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L170-L172)）；激活器分支无此门禁。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/security_pulse_cage.lua` 全文（217 行：双注册、CommonFn 分界、附体与定靶使用两段流程）；USEITEMON 的动作候选收集（componentactions）与执行门禁（actions）到回调分流、激活器二次状态检查、占用态置位条件的全链；archive_props 的脉冲附体搜索/possess 事件/Despawn；vault_key_activator 的 ms_depositspark 与 IsEmpty；vault_pillar_guard 的 dormant 附体与 ActivatePillarGuard；wagstaff_npc 三处空柜来源；useabletargeteditem 组件全文；recipes 消耗/工作台/拆解三段；lootdropper 的 deconstruct 递归；po 名称键。未核验：`archive_securitypulsebrain` 完整决策树、宝库 trial 全流程、竞技场 manager 状态机、月之锻造装备本体。
- 名称核验：`SECURITY_PULSE_CAGE`／`SECURITY_PULSE_CAGE_FULL` 简中同显"火花柜"（msgctxt 精确命中）；派发工作名"安保脉冲笼"与实显不符，已进 aliases。
- 定向源码审阅（2026-11-21，Steam build `26474873`）。核对满柜以待机脉冲基座为目标的条件及送电入口。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/wagstaff-items|瓦格斯塔夫物品]]、[[reference/prefabs/beargerfur-sack|熊皮背包]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
