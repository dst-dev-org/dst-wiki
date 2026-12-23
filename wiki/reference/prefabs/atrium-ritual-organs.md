---
title: "枯萎器官族（atrium_ritual_organ_*）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "枯萎钳爪、喉头和内脏是远古仪式器官，分别来自对应枯萎首领的掉落结算，其中猎犬蝙蝠须走完整死亡表。器官掉落时登记，地面标记按落地、占座和大门条件选物，入仪式后可被消耗。仅原版蠕虫器官在已启用且仍缺时触发重新排波。"
aliases: ["atrium_ritual_organs", "atrium_ritual_organ_rocky", "atrium_ritual_organ_bat", "atrium_ritual_organ_worm", "枯萎钳爪", "枯萎喉头", "枯萎内脏", "仪式器官", "枯萎器官"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/atrium_ritual_organs.lua", "prefabs/atrium_ritual_marking.lua", "components/atriumritualorgantracker.lua", "prefabs/cave.lua", "components/hounded.lua", "prefabs/rocky_boss.lua", "prefabs/bat_boss.lua", "prefabs/worm_boss.lua", "stategraphs/SGbat.lua", "stategraphs/commonstates.lua", "standardcomponents.lua", "physics.lua", "components/groundpounder.lua", "components/aoeweapon_base.lua", "componentutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 枯萎器官族（atrium_ritual_organ_*）

## 快速判断

- 职责与适用：远古大门仪式的**三件任务器官**。`MakeRitualOrgan(name)` 工厂产出 `atrium_ritual_organ_rocky`／`_bat`／`_worm`，三件都是可持有物品，带 `ritualitem` 标签（[工厂](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L64-L116)、[注册](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L118)）。工厂内部带动画名随 `name` 变化。
- 优先使用：查器官来源时先看下表的结算条件。猎犬蝙蝠若在生成掉落时仍有分身标志，会走燃料表。入仪式后由 `SetInRitual`／`SetItem`／`Consume` 管理，蠕虫器官掉落后的重新排波见 `OnDroppedAsLoot` 与 `atriumritualorgantracker`。
- 重要副作用：掉落瞬间（非拾取/非入仪式）以 prefab 名登记进 tracker；若掉的正是当前仍缺的蠕虫器官，再推一次 `hounded_forceplannewattack`（`choosemintime=true`）；被 `Consume` 的器官 `persists=false`、`canbepickedup=false` 并自删（[L36-L58](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L36-L58)）。
- 修改边界：本页覆盖三件器官的工厂、动画切换与登记回调；地面标记 `atrium_ritual_marking` 只展开“选中/消耗”接入点，完整状态机与大门仪式阶段见 [[reference/prefabs/atrium-landmarks#仪式标记|中庭仪式标记]]。客户端早退，玩法组件只在主模拟（[L83-L87](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L83-L87)）。
- 名称：简中 NAMES 键分别是 `ATRIUM_RITUAL_ORGAN_ROCKY`＝“枯萎钳爪”、`_BAT`＝“枯萎喉头”、`_WORM`＝“枯萎内脏”（[po 岩石](../../../raw/current/scripts/languages/chinese_s.po#L341680-L341682)、[po 蝙蝠](../../../raw/current/scripts/languages/chinese_s.po#L341675-L341677)、[po 蠕虫](../../../raw/current/scripts/languages/chinese_s.po#L341685-L341687)）。候选名“atrium_ritual_organs”只是源码文件名，**不是实际注册名**；实际三注册以工厂实参为准，详下。

## 注册与构造

源码末尾 `return MakeRitualOrgan("rocky"), MakeRitualOrgan("bat"), MakeRitualOrgan("worm")`：每个工厂调用返回 `Prefab("atrium_ritual_organ_"..name, fn, assets)`，首个实参是 `atrium_ritual_organ_rocky`，为本页主注册（[工厂返回](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L115-L118)）。源码末尾注释里列出三个注册名供检索（[L119-L122](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L119-L122)）。`source_index` 对字面 `atrium_ritual_organs` 查询为 0 命中——该名是拼接片段，不是可注册实体。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `atrium_ritual_organ_rocky`（主） | `MakeRitualOrgan("rocky")` → 内 `fn`：`MakeInventoryPhysics` → bank/build `atrium_ritual_organs`、`rocky_idle`、`SetSymbolLightOverride("red_rocky", 1)` → `MakeInventoryFloatable(small, 0.12, 1.1)` → 标签 `ritualitem` → `SetPristine` → 客户端早退 → 主模拟 `inspectable`（`GetStatus`）＋`inventoryitem`，暴露 `SetItem`／`SetInRitual`／`Consume`，接 `on_loot_dropped`／`teleported`／`onputininventory`／`ondropped`／`onremove`，设 `inventoryitem_DeactivateBeforeLaunch`，`MakeHauntableLaunch`。 | 枯萎钳爪由 `rocky_boss_shadow` 固定掉落。普通 `rocky_boss` 的嶙峋甲壳见 [[reference/prefabs/rocky#护壳硝石与死亡|岩石大师]]。[枯萎掉落](../../../raw/current/scripts/prefabs/rocky_boss.lua#L48-L60) |
| `atrium_ritual_organ_bat` | 同上工厂，动画／符号名用 `bat`，`inst.organname = "bat"`。 | 枯萎猎犬蝙蝠 `bat_boss_shadow` 在 `death` 进态生成掉落时，若自身没有 `cloneloot`，完整表固定给一件喉头。通常单只结算走完整表，成对依次击败时先死的一只只抽燃料。详情见 [[reference/prefabs/bat_boss_shadow#死亡与掉落|枯萎猎犬蝙蝠死亡与掉落]]。[死亡分流](../../../raw/current/scripts/stategraphs/SGbat.lua#L151-L162) [进态结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L1599-L1615) [切表与解绑](../../../raw/current/scripts/prefabs/bat_boss.lua#L673-L712) [完整表](../../../raw/current/scripts/prefabs/bat_boss.lua#L56-L64) |
| `atrium_ritual_organ_worm` | 同上工厂，动画／符号名用 `worm`。 | [[reference/prefabs/worm_boss#死亡清场与存读档|枯萎洞穴巨虫]] `worm_boss_shadow` 主体的战利品表固定给一件枯萎内脏，死亡收尾调用 `DropLoot`。读档若有 `headlootdropped` 记录，则在该位置补走主体掉落。普通巨虫表给的是怪物肉、发光浆果（`wormlight`）和草图。枯萎内脏是掉落后重新排波的指定器官。[两型表](../../../raw/current/scripts/prefabs/worm_boss.lua#L57-L81) [浆果简中名](../../../raw/current/scripts/languages/chinese_s.po#L355285-L355287) [枯萎装配](../../../raw/current/scripts/prefabs/worm_boss.lua#L1639-L1647) [死亡结算](../../../raw/current/scripts/prefabs/worm_boss.lua#L336-L343) [读档结算](../../../raw/current/scripts/prefabs/worm_boss.lua#L472-L494) [排波条件](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L49-L52) |

## 关联机制导航

### 器官生命周期：掉落 → 入仪式 → 消耗

三方法都由工厂暴露给地面标记 `atrium_ritual_marking` 调用（[暴露](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L96-L98)）：

- `SetInRitual(marking)`：存 `inst.marking`、监听该 marking 的 `onremove`；若 `POPULATING` 或实体 asleep，播 `<name>_rise_idle` 循环并随机定帧；否则播 `<name>_rise` 再 `PushAnimation("<name>_rise_idle", true)`（[L21-L34](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L21-L34)）。
- `SetItem()`：若 `inst.marking` 仍有效且有 `RitualItemDetached`，先回调它并摘 `onremove` 监听、`marking = nil`；然后按当前动画决定——处于 `<name>_rise_idle` 且未被持有且未睡，播 `<name>_fall` 再推 `<name>_idle`；否则直接 `<name>_idle`（[L6-L19](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L6-L19)）。`teleported`／`onputininventory`／`ondropped`／`onremove` 都接 `SetItem`，`inventoryitem_DeactivateBeforeLaunch` 也指向它（[L102-L108](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L102-L108)）。
- `Consume()`：先 `marking:RitualItemDetached()`、`marking = nil`，再 `persists = false`、`inventoryitem.canbepickedup = false`，播 `<name>_consume`，监听 `animover`／`entitysleep` 自删（[L36-L44](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L36-L44)）。

地面标记侧：`atrium_ritual_marking` 的检索 task 由 `Enable(true)` 启动，`Enable(true)` 有两条入口——大门启用仪式时为缺失位置新建标记并直接调用（[新建启用](../../../raw/current/scripts/prefabs/atrium_gate.lua#L865-L877)），以及世界 `atriumpowered` 为真时的供电启用（[供电启用](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L130-L135)）；`atriumpowered` 为假时在 `Enable(false)` 里停扫并解除已绑物品（[停扫](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L120-L124)）。两条入口都只是开始检索的前提，不是选中物品的充分条件。启用后按 15 帧周期 `TestForRitualItem` 选物，要同时过两道门（[检索](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L63-L87)）：
- **物品自身门**：`FindEntity(inst, 1.7, IsValidRitualItem, {"ritualitem"}, {"INLIMBO"})`——带 `ritualitem`、不带 `INLIMBO`，且 `IsValidRitualItem` 要求 `y < .1`（已落地）并 `not guy.marking`（未被别的标记占用）。
- **大门门（有 gate 时）**：宝库钥匙已镶 `IsVaultKeySocketed()`、没有跟踪中的 `stalker`、无活跃的 `destabilizedelay`；任一不满足则本轮返回 false、不选物。

命中后 `SelectRitualItem` 调 `item:SetInRitual(inst)` 并 `LaunchToInst`；`ConsumeRitualItem` 调 `item:Consume()`（[选中](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L39-L61)、[消耗](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L99-L104)）。**选物与 tracker 账本互不依赖**：标记只看上述门，不查 `atriumritualorgantracker` 是否登记过该 prefab——未记账但合条件的原版器官照样能被选中（[账本组件](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L42-L48)）。

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：inventoryitem` | 三件都挂；`Consume` 时关 `canbepickedup`；`inventoryitem_DeactivateBeforeLaunch` 指向 `SetItem`，但**只在 `LaunchArea` 这类显式调用 `DeactivateInventoryItemBeforeLaunch` 的击飞里**才触发脱钩，直接作祟 `Launch` 不经过它。 | 可持有、可掉落；仪式占用期间仍为物品实体。 | [组件挂载](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L94-L94)、[消耗禁拾](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L40-L40)、[赋值](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L108-L108)、[显式调用方](../../../raw/current/scripts/physics.lua#L224-L232) |
| `标签：ritualitem` | 三件都加；地面标记以此标签检索。 | 另有 `INLIMBO` 排除；`IsValidRitualItem` 还要求 `y < .1`（落地）与 `not guy.marking`（避免被推到别的标记）；有 gate 时另过宝库钥匙已镶／无 stalker／无 destabilizedelay。带标签本身不等于会被选中。 | [加标签](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L81-L81)、[检索条件](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L63-L81) |
| `API／数据：atriumritualorgantracker` | `on_loot_dropped` 回调（仅原版蠕虫器官 prefab 触发保底分支）：先查 `NeedsRitualOrgan("atrium_ritual_organ_worm")`，再 `SetRitualOrgan(inst.prefab)`；若查得“已启用且此前仍缺”则推 `hounded_forceplannewattack{choosemintime=true}`。注意 `NeedsRitualOrgan` 在 `SetRitualOrgan` **之前**求值——登记后该固定缺失条件即刻变假。 | 洞穴世界主端组件；只在掉落瞬间登记，拾取/入仪式/消耗都不回滚。这是**重新排波**而非“保证出 Boss”：新波是否升级为 worm_boss 仍由 `hounded` 的 `specialupgradecheck` 按概率／设置／`wave_upgraded_record` 判定；自定义 prefab 名登记进表不能替代洞穴固定键 `atrium_ritual_organ_worm`。 | [回调](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L46-L58)、[组件](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L42-L48)、[洞穴固定键](../../../raw/current/scripts/prefabs/cave.lua#L265-L285)、[[reference/components/atriumritualorgantracker]] |
| `关联 Prefab：atrium_ritual_marking` | 器官通过 `SetInRitual`／`SetItem`／`Consume` 接入标记；标记反向提供 `RitualItemDetached`。 | 标记的检索 task 由 `Enable(true)` 启动，入口是新建启用（`atrium_gate.lua:865-877`）与 `atriumpowered` 供电启用（`atrium_ritual_marking.lua:130-135`）；断电停扫并解除已绑物品（`:120-124`）。选物另需物品门＋大门门（见上节）；选物不看 tracker 是否记账。 | [[reference/prefabs/atrium-landmarks#仪式标记|中庭仪式标记]]、[暴露接口](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L96-L98)、[标记启用](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L107-L135)、[新建启用](../../../raw/current/scripts/prefabs/atrium_gate.lua#L865-L877) |
| `事件：hounded_forceplannewattack` | 仅原版蠕虫器官掉落、且查得“已启用且此前仍缺”时推一次，效果是把下一次波提前（取最小间隔）。**这不保证 Boss**：`hounded` 收到后只是重新排波（`PlanNextAttack(true)`），worm_boss 是否出现仍走 `specialupgradecheck` 的概率／设置分支。 | 首次激活仪式也会由 tracker 推一次（带 `multtimetoattack` 系数）；这里推的那次不带系数。自定义器官名不触发本分支。 | [器官侧](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L53-L56)、[tracker 侧](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L1-L2)、[hounded 消费](../../../raw/current/scripts/components/hounded.lua#L700-L726) |
| `作祟：MakeHauntableLaunch` | 三件都调用一次：`MakeHauntableLaunch` 注册 `OnHauntLaunch`，作祟时直接 `Launch(inst, ...)`，**只弹飞**；新版注释说明这些是旧机制遗留（`MakeHauntableLaunchAndSmash` 并不砸碎，保留给模组挂钩），旧 `AndIgnite`／`AndSmash` 注释段已删除，本版没有点燃或砸碎段。 | 直接作祟这条路径**不**解绑定 marking——`Launch` 只把实体弹起并 `SetLanded(false)`，不调用 `inventoryitem_DeactivateBeforeLaunch`。 | [调用](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L108-L110)、[MakeHauntableLaunch](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[Launch](../../../raw/current/scripts/physics.lua#L64-L81)、[旧机制注释](../../../raw/current/scripts/standardcomponents.lua#L1055-L1058) |
| `横向范围击飞：LaunchArea` | 另一类击飞（如爆炸）走 `LaunchArea`，对每个候选**显式**调 `DeactivateInventoryItemBeforeLaunch(v)`，才会触发 `inst.inventoryitem_DeactivateBeforeLaunch = SetItem` 脱离 marking。 | 消费端显式调用解绑定 helper 后，会先通知标记。groundpounder 与 AOEWeapon_Base:OnToss 也有该调用。 | [LaunchArea](../../../raw/current/scripts/physics.lua#L224-L232)、[解绑定 helper](../../../raw/current/scripts/componentutil.lua#L2384-L2392)、[SetItem 赋值](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L108-L108) |

## 典型接入

### 给掉落物登记进器官账本（仅记账）

- 前提与选择：下面的示例只做**账本登记**（`tracker:SetRitualOrgan`），前提是自定义 prefab 已注册、由能推 `on_loot_dropped` 的掉落链触发、且世界有 `atriumritualorgantracker` 组件。**记账不等于接入仪式选物**：地面标记只按物品门＋大门门挑 `ritualitem`，不查账本；要被选中/消耗，自定义物还需带 `ritualitem` 标签并在自身 prefab 实现 `SetInRitual`／`SetItem`／`Consume` 三接口供标记调用，否则标记选中时会调用失败。这些接口依赖需自行声明，示例不提供。
- 生效与撤销：登记本轮有效，shrouden 被击败后 tracker 整表清空；器官被消耗不回滚登记。自定义名记账不能替代洞穴固定键 `atrium_ritual_organ_worm` 的保底判定。
- 原版依据：器官三方法与回调（[L96-L106](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L96-L106)）、标记选物门（[L63-L81](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L63-L81)）；tracker 接口见 [[reference/components/atriumritualorgantracker]]。

```lua
-- modmain.lua 服务端：让自定义器官在掉落时登记进仪式器官表
AddPrefabPostInit("my_ritual_organ", function(inst)
    if GLOBAL.TheWorld.ismastersim then
        inst:ListenForEvent("on_loot_dropped", function(inst)
            local tracker = GLOBAL.TheWorld.components.atriumritualorgantracker
            if tracker ~= nil then
                tracker:SetRitualOrgan(inst.prefab)
            end
        end)
    end
end)
```

- 调整与验证：登记本身不触发排波。若要让自定义掉落也触发“重新排波”，需在自身回调里仿 `OnDroppedAsLoot` 对**固定键** `atrium_ritual_organ_worm` 先查 `NeedsRitualOrgan` 再 `SetRitualOrgan` 再推 `hounded_forceplannewattack`；且这只是提前排波，不保证 worm_boss（还过 `specialupgradecheck`）。tracker 只按 prefab 名记账，不知器官职责。

## 常见陷阱与限制

- **“atrium_ritual_organs 是一个注册名”是误区。** 它是文件名；实际三注册由工厂拼接 `atrium_ritual_organ_`..name 得到，逐个为 rocky/bat/worm（[返回](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L118)）。按字面名检索会 0 命中。
- **登记以掉落为准，不追踪后续。** 器官被拾起、入仪式、消耗都不从 tracker 表中移除；`NeedsRitualOrgan` 又编码“已激活且仍缺”，disabled 时恒 false，不能当“是否已掉落”探测用（[回调](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L46-L58)、[组件查询](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L42-L44)）。
- **只有原版蠕虫器官、且“已启用并此前仍缺”才触发重新排波。** 岩石/喉头掉落只登记不催波；蠕虫器官若已登记（`NeedsRitualOrgan` 在登记前求值，登记后固定条件即刻变假）则不再催。即便触发也只是 `hounded` 重新排波，**不保证出 worm_boss**——是否升级仍按 `specialupgradecheck` 的概率／设置／记录判定；自定义 prefab 名登记进表不能替代洞穴固定键 `atrium_ritual_organ_worm`（[L49-L56](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L49-L56)、[洞穴门](../../../raw/current/scripts/prefabs/cave.lua#L265-L285)）。
- **作祟弹飞不会先通知标记脱钩。** `MakeHauntableLaunch` 的 `OnHauntFn` 直接 `Launch`，只弹飞并 `SetLanded(false)`，不调 `inventoryitem_DeactivateBeforeLaunch`；所以器官可能带着 `marking` 被作祟弹走。消费端在弹飞前显式调用 `DeactivateInventoryItemBeforeLaunch` 时，才会经该字段触发 `SetItem` 脱离 marking。已核实例包括 `LaunchArea`、[groundpounder](../../../raw/current/scripts/components/groundpounder.lua#L129-L135) 和 [AOEWeapon_Base:OnToss](../../../raw/current/scripts/components/aoeweapon_base.lua#L141-L145)（[作祟](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[Launch](../../../raw/current/scripts/physics.lua#L64-L81)、[LaunchArea](../../../raw/current/scripts/physics.lua#L224-L232)）。
- **消耗后不可再拾、不存档。** `Consume` 同时置 `persists=false` 与 `canbepickedup=false`，靠 `animover`／`entitysleep` 删除；读档不会把已消耗器官带回来（[L36-L44](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L36-L44)）。

## 验证记录

- 源码审阅：Steam build 26474873。核验注册与译名、仪式的选物和消耗、掉落记账与蠕虫重新排波、作祟与范围击飞的解绑定差异，以及喉头切表和内脏的主体结算。
- 未覆盖：大门仪式阶段与标记状态机全流程、过场动画和多人同帧击杀的实机结果。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
