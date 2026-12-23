---
title: "告密的心（reviver）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "原版可制作复活道具：带 reviver 标签，幽灵玩家收下即复活；落地／换皮生成随心跳的 Bloodpump 节拍，被拿起即停；与沃拓克斯双尾心共用复活标签但两者不是同一物品。"
aliases: ["reviver", "告密的心", "Telltale Heart", "复活心", "血泵", "bloodpump", "心脏复活", "reviver_cupid", "reviver_cupid_2", "reviver_cupid_2alt", "reviver_cupid_3", "reviver_cupid_3alt", "reviver_cupid_4", "reviver_cupid_4alt", "reviver_cupid_alt", "reviver_lifecrystal"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/reviver.lua", "prefabs/player_common.lua", "componentactions.lua", "recipes.lua", "prefabs/reviver_cupid_beat_fx.lua", "prefabs/ghost.lua", "prefabs/abigail.lua", "prefabs/smallghost.lua", "prefabs/wortox_reviver.lua", "components/health.lua", "standardcomponents.lua", "languages/chinese_s.po", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 告密的心（reviver）

## 快速判断

- 职责与适用：一件可制作复活物品。核心是 `reviver` 标签驱动的复活流程（幽灵收下 → 复活），以及落地后的心跳节拍动画／音效与换皮支持。[工厂](../../../raw/current/scripts/prefabs/reviver.lua#L48-L87)
- 优先使用：复活门禁与结算读 `player_common.lua` 的 `ShouldAcceptItem`／`OnGetItem`；角色动作候选读 `componentactions.lua`。[复活消费](../../../raw/current/scripts/prefabs/player_common.lua#L333-L365)
- 重要副作用：落地启动周期心跳任务，可能生成随皮肤的 beat FX 并跟随 `bloodpump01` 符号；进背包停表并移除 FX；被玩家幽灵使用后消耗自身并触发 `respawnfromghost`，默认对复活者加生命上限惩罚（`DeltaPenalty`）、给施救者理智奖励——这两项结算都在玩家复活分支，不对 NPC 发生。[节拍](../../../raw/current/scripts/prefabs/reviver.lua#L6-L46)、[复活结算](../../../raw/current/scripts/prefabs/player_common.lua#L341-L360)
- 修改边界：单注册、无变体；`reviver` 标签为多物品共用（含沃拓克斯双尾心），本页只写本物品的挂接与复活接入，`wortox_reviver` 的绑定／施法归 [[reference/prefabs/wortox-reviver]]。[标签挂接](../../../raw/current/scripts/prefabs/reviver.lua#L62)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `reviver` | `fn` 单工厂：网络段（Transform／AnimState／SoundEmitter／Network；`MakeInventoryPhysics`；bank／build `bloodpump`、播 `idle`；`AddTag("reviver")`）→ `SetPristine` → 客户端返回 → master 段（inventoryitem：落地／入包回调＋`SetSinks(true)`；inspectable；tradable；`MakeHauntableLaunch`；`beattask=nil`、`skin_switched=ondropped`、立即 `ondropped`；保存 `DefaultPlayBeatAnimation`／`PlayBeatAnimation` 供换皮重置） | 无变体。换皮通过 `skin_switched` 重跑落地逻辑，不新建注册。[工厂 L48-L87](../../../raw/current/scripts/prefabs/reviver.lua#L48-L87)、[注册 L89](../../../raw/current/scripts/prefabs/reviver.lua#L89) |

- 名称：`STRINGS.NAMES.REVIVER`＝“告密的心”（英文 Telltale Heart），与 `STRINGS.NAMES.WORTOX_REVIVER`＝“双尾心”不同。[po L351425-L351427](../../../raw/current/scripts/languages/chinese_s.po#L351425-L351427)
- `bloodpump` 是 bank／build 与动画文件名。心跳和高亮 FX 有自己的 Prefab，皮肤登记在 `reviver` 名下。见 [基础动画](../../../raw/current/scripts/prefabs/reviver.lua#L58-L60)、[两种 FX 注册](../../../raw/current/scripts/prefabs/reviver_cupid_beat_fx.lua#L159-L160)。

## 关键流程：落地心跳与复活结算

- 落地心跳：`ondropped` 取消旧 `beattask` 后以 0 延迟进 `startbeat`；`startbeat` 先移除旧 FX，若 `inst.reviver_beat_fx` 非空则 `SpawnPrefab` 并 `entity:SetParent(inst.entity)`＋`AddFollower`＋`FollowSymbol(inst.GUID, "bloodpump01", -5, -30, 0)`，再以 `.75 + random()*.75` 秒周期进 `beat`；`beat` 播 `idle` 与 `dontstarve/ghost/bloodpump` 后自我续表。`reviver_beat_fx` 由皮肤预设，缺省（无皮肤）时不生成 FX，仍播动画与音效。[L6-L28](../../../raw/current/scripts/prefabs/reviver.lua#L6-L28)
- 拿起停表：`onpickup` 取消并清空 `beattask`、移除 FX；`SetSinks(true)` 使其落水后下沉。[L30-L46](../../../raw/current/scripts/prefabs/reviver.lua#L30-L46)、[L72](../../../raw/current/scripts/prefabs/reviver.lua#L72)
- 复活门禁（仅玩家幽灵）：`ShouldAcceptItem` 只在实体带 `playerghost` 且 `IsOnPassablePoint()` 时接受带 `reviver` 标签的物品；判定与结算都在 `player_common.lua`。`componentactions` 的动作候选里，玩家幽灵目标给 `GIVETOPLAYER`、带 `ghost` 标签目标给 `GIVE`——但动作候选出现不等于会接收，见下条 NPC 分支。[player_common L333-L342](../../../raw/current/scripts/prefabs/player_common.lua#L333-L342)、[componentactions L1413](../../../raw/current/scripts/componentactions.lua#L1413)、[L1448](../../../raw/current/scripts/componentactions.lua#L1448)
- 复活结算：`OnGetItem` 播 `skin_sound`（若有）；`dohealthpenalty` 默认真，除非带 `noreviverhealthpenalty` 或（双尾心且激活 `wortox_lifebringer_2`）；推 `usereviver`、置 `hasRevivedPlayer`、发成就、`item:Remove()` 消耗物品，再推 `respawnfromghost`。惩罚语义：默认执行 `health:DeltaPenalty(REVIVE_HEALTH_PENALTY)`，这是增加生命上限惩罚比例（上限按 `maxhealth - maxhealth*penalty` 计，并刷新 HUD 把当前血截到新上限），不是直接扣当前血量；施救者另得 `REVIVE_OTHER_SANITY_BONUS` 理智。制作的 40 HP 是配方阶段消耗的 `CHARACTER_INGREDIENT.HEALTH`，与这里的复活上限惩罚是两回事。[结算 L341-L360](../../../raw/current/scripts/prefabs/player_common.lua#L341-L360)、[DeltaPenalty](../../../raw/current/scripts/components/health.lua#L469-L472)、[上限公式](../../../raw/current/scripts/components/health.lua#L525-L527)、[配方 L420](../../../raw/current/scripts/recipes.lua#L420)
- NPC 不接收（拒绝理由，不是接受者）：普通幽灵 `ghost` 与小幽灵 `smallghost` 的 `AbleToAcceptTest` 固定 `return false,"GHOSTHEART"`，阿比盖尔 `abigail` 返回 `false,"ABIGAILHEART"`——首值 `false` 是「不接受」，第二值只是给玩家的提示文本键，不是会收下复活。因此即便 `GIVE` 动作候选出现，这三类 NPC 也不会走玩家复活结算；其中 `ghost`／`smallghost` 同用 `GHOSTHEART` 键，阿比盖尔单独用 `ABIGAILHEART`。[ghost L10-L12](../../../raw/current/scripts/prefabs/ghost.lua#L10-L12)、[smallghost L42-L44](../../../raw/current/scripts/prefabs/smallghost.lua#L42-L44)、[abigail L330-L332](../../../raw/current/scripts/prefabs/abigail.lua#L330-L332)

### 告密的心皮肤

以下为 Steam build `26797476` 的 `reviver` 皮肤，名称取 `STRINGS.SKIN_NAMES.<注册>`。见 [清单](../../../raw/current/scripts/prefabskins.lua#L1675-L1683)、[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10948-L11060)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L410450-L410492)。

| 皮肤 | 简中名 | 动画 build |
|---|---|---|
| `reviver_cupid`、`reviver_cupid_alt` | 天使之心 | `reviver_cupid` |
| `reviver_cupid_2`、`reviver_cupid_2alt` | 利刃穿心 | `reviver_cupid_2` |
| `reviver_cupid_3`、`reviver_cupid_3alt` | 木桩扎心 | `reviver_cupid_3` |
| `reviver_cupid_4`、`reviver_cupid_4alt` | 被偷去的心 | `reviver_cupid_4` |
| `reviver_lifecrystal` | 生命水晶 | `reviver_lifecrystal` |

四对丘比特皮肤在每对内共用 build 和心跳预设，图标按实际皮肤名选。第一格 `fx_prefab` 供落地 `startbeat` 生成跟随粒子，第二格由换肤初始化生成高亮子体并同步 `idle` 拍点。生命水晶的第一格为空，第二格仍有高亮子体；它另有 `genericuse` 音效，由玩家幽灵收下告密的心时播放。见 [换肤初始化](../../../raw/current/scripts/prefabskin.lua#L3109-L3137)、[音效写入](../../../raw/current/scripts/prefabskin.lua#L20-L43)、[落地心跳](../../../raw/current/scripts/prefabs/reviver.lua#L6-L28)、[生命水晶定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11048-L11060)、[复活动作的音效](../../../raw/current/scripts/prefabs/player_common.lua#L341-L345)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `API／数据：reviver 标签` | 挂在本物品与沃拓克斯双尾心上，作幽灵收取门禁 | 宿主实体标签 | [挂接 L62](../../../raw/current/scripts/prefabs/reviver.lua#L62)、[双尾心 L214](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L214) |
| `Prefab：wortox_reviver` | 同带 `reviver` 标签、走同一复活结算，但另有绑定／施法用途；不是同一物品 | 不同注册、不同工厂 | [[reference/prefabs/wortox-reviver]]、[辨析见上](#快速判断) |
| `配方：reviver` | 割草 ×3＋蜘蛛腺体 ×1＋`CHARACTER_INGREDIENT.HEALTH` 40，`TECH.NONE` | 制作阶段消耗 40 点当前生命，独立于复活时施加的生命上限惩罚 | [recipes L420](../../../raw/current/scripts/recipes.lua#L420) |
| `Prefab：ghostlyelixir_fastregen` | 以本物品 ×1 为幽灵药剂（快速再生）的原料 | 配方引用，不生成本物品 | [recipes L152](../../../raw/current/scripts/recipes.lua#L152) |
| `helper：MakeHauntableLaunch` | 作祟只弹飞（共享 `OnHauntLaunch`，无点燃分支） | 本版只 Launch | [L77](../../../raw/current/scripts/prefabs/reviver.lua#L77)、[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |

## 常见陷阱与限制

- **与双尾心混同**：两者都带 `reviver`，复活流程共用；`wortox_reviver` 额外有 `linkeditem` 按 userid 绑主人、`spellcaster` 传送／返魂，本物品没有。`OnGetItem` 的免罚特例只判 `item.prefab == "wortox_reviver"`。[L343-L345](../../../raw/current/scripts/prefabs/player_common.lua#L343-L345)
- **作祟只弹飞**：`MakeHauntableLaunch` 本版不点燃；落地后心跳靠 `ondropped` 重启，不是作祟直接触发。[L77](../../../raw/current/scripts/prefabs/reviver.lua#L77)、[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)
- **无腐坏／无堆叠**：完整工厂未挂 `perishable`／`stackable`；与双尾心 10 天腐坏不同，本物品不腐坏、不可堆叠。[工厂 L48-L87](../../../raw/current/scripts/prefabs/reviver.lua#L48-L87)

## 验证记录

- 整页基线为 Steam build `26474873`。本次用 `26797476` 定向核验「告密的心皮肤」的九个注册、简中名、共用 build、心跳 FX 与复活音效。

- 源码审阅：2026-11-17，build 26474873；核实单注册、简中名、落地心跳／换皮／清标、复活门禁与结算（`DeltaPenalty` 上限惩罚与施救者理智）、制作 40 HP 与惩罚区分、三类 NPC 的 `false, reason` 拒绝、`reviver` 标签在 `player_common`／`componentactions` 的消费，以及 `wortox_reviver` 的标签共用与特例。
- 未覆盖项：皮肤 FX 的游戏内观感、全部换肤时序。旧版审阅对 `reviver_cupid_beat_fx` 的覆盖为宿主关系，局部核验补充了预设、生成入口和消费。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 `MakeHauntableLaunch` 改动定向复核，删去已不存在的「点燃段已注释」表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
