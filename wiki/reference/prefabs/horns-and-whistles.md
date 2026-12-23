---
title: "牛角与幸运哨子（horn／houndwhistle）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "两件经 instrument 组件演奏、按 Hear 回调广播的群体道具：牛角对半径内成年皮弗娄牛逐只（含其同群成员）尝试加入跟随并加忠诚时间，受 HORN_MAX_FOLLOWERS=5 与各牛 maxfollowtime 双重截断（另有照料农作物的副作用）；幸运哨子对通过门禁的猎犬／座狼（带 hound 或 warg、非 lunar_aligned／statue）清战斗目标、尝试加跟随；排 heardwhistle 还要有 SG，跟随另需 follower 组件、非 moonbeast 且已有跟随或未达上限，是否真进 howl 由 SG 再判；含本批共用的演奏广播、跟随者上限与忠诚时间主章节。"
aliases: ["horn", "houndwhistle", "牛角", "幸运哨子", "Beefalo Horn", "Lucky Whistle", "吹牛角", "吹哨子", "狗哨", "Hear 回调", "演奏广播"]
tags: [prefab, item, callback, tuning]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/horn.lua", "prefabs/houndwhistle.lua", "components/instrument.lua", "components/leader.lua", "components/follower.lua", "components/tool.lua", "components/finiteuses.lua", "components/farmplanttendable.lua", "prefabs/beefalo.lua", "prefabs/hound.lua", "prefabs/warg.lua", "prefabs/warglet.lua", "prefabs/wargshrine.lua", "components/herd.lua", "components/herdmember.lua", "components/lootdropper.lua", "components/prototyper.lua", "components/builder.lua", "entityscript.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "stategraphs/SGBeefalo.lua", "stategraphs/SGhound.lua", "stategraphs/SGwarg.lua", "stategraphs/SGspat.lua", "actions.lua", "componentactions.lua", "bufferedaction.lua", "constants.lua", "tuning.lua", "recipes.lua", "prefablist.lua", "haptics.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 牛角与幸运哨子（horn／houndwhistle）

## 快速判断

- 职责与适用：两件可拾取的库存工具（`inventoryitem` ＋ `tool` 的 PLAY 动作物品，不是装备槽物品），都挂 `instrument` 组件并由 PLAY 动作触发；演奏时组件按半径找听众，逐个回调各自的 `SetOnHeardFn`。牛角（`horn`）对半径内每头成年皮弗娄牛逐个尝试加入演奏者跟随，并顺势扩散到它所在的牛群，总数到 `HORN_MAX_FOLLOWERS = 5` 即停；幸运哨子（`houndwhistle`）只在听众过了首层准入（演奏者有 `leader`、听众带 `hound`／`warg`、非 `lunar_aligned`、非 `statue`）时才清其战斗目标，加忠诚只对其中带 `follower` 组件、非 `moonbeast` 且「已跟随或未达上限」的那部分；`heardwhistle` 则对有 SG 的听众都排（不要求 `follower`），是否进 `howl` 由 SG 再判。适合查"按范围广播一个效果、并对不同物种写不同筛选"的组装方式。[牛角接线](../../../raw/current/scripts/prefabs/horn.lua#L90-L93)、[哨子接线](../../../raw/current/scripts/prefabs/houndwhistle.lua#L64-L67)
- 优先使用：需要"照抄范围广播"时读本篇[演奏与 Hear 广播](#演奏与-hear-广播本批主章节)；组件语义读 [[reference/components/instrument]]；跟随登记与忠诚读 [[reference/components/leader]]、[[reference/components/follower]]（`followerherder` 只属蜘蛛口哨，见 [[reference/prefabs/spider-items]]），两件都不挂它；耐久消耗读 [[reference/components/finiteuses]]。
- 重要副作用：牛角除了加跟随，还对**每个**带 `farmplanttendable` 的听众调 `TendTo`——即演奏同时照料半径内可照料的农作物；幸运哨子会清掉通过首层准入的听众当前的战斗目标（含正在打演奏者的那只），并向其中有 SG 的推 `heardwhistle`；SG 再按死亡／冻结／雕像／睡眠决定唤醒还是进 `howl`；这两件事与"能否加跟随"不共用门禁。[照料分支](../../../raw/current/scripts/prefabs/horn.lua#L46-L48)、[嚎叫状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L80-L96)
- 修改边界：本页只写两件物品的工厂、演奏广播、跟随上限与忠诚时间；猎犬群、皮弗娄牛本体行为归各自页（[[reference/prefabs/beefalo]]），排箫／铃铛／兔王号角等其它 `instrument` 宿主只在对比处点到。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `horn` | `fn`：公共段 Transform／AnimState／Network→`MakeInventoryPhysics`→标签→bank `horn`、build `horn`、`idle`→`MakeInventoryFloatable("med", 0.25)`→`SetPristine`；非主模拟返回，主模拟挂 inspectable／inventoryitem／instrument／tool／finiteuses。注册即 `Prefab("horn", fn, assets)`，无变体。 | 本批两件中唯一带 `SetOnPlayedFn` 的一件（全库另有 `panflute`／`rabbitkinghorn`／`hermitcrab_shell`／`wolfgang_whistle` 也设置该回调）：`OnPlayHorn` 要四项同时成立才上报：演奏者非 nil、带 `battlesinger`、有 `skilltreeupdater` 组件、且技能 `wathgrithr_songs_revivewarrior` 未激活；上报走 `CLIENT_RPC.UpdateAccomplishment` 与进度键 `wathgrithr_horn_played`。[标签](../../../raw/current/scripts/prefabs/horn.lua#L70-L77)、[组件](../../../raw/current/scripts/prefabs/horn.lua#L87-L104)、[上报条件](../../../raw/current/scripts/prefabs/horn.lua#L51-L59)、[注册](../../../raw/current/scripts/prefabs/horn.lua#L109-L109) |
| `houndwhistle` | `fn`：公共段同上→bank `hound_whistle`、build `houndwhistle`、`idle`→`MakeInventoryFloatable("small", 0.025, {1.1, 0.7, 1.1})`→`SetPristine`；主模拟挂 inspectable／instrument／tool／finiteuses／inventoryitem（`inventoryitem` 在本文件里排在 finiteuses 之后）。注册 `Prefab("houndwhistle", fn, assets)`，无变体。 | 没有 `SetOnPlayedFn`；另有两条 `floater_startfloating`／`floater_stopfloating` 监听切 `float`／`idle` 动画。assets 只声明 `anim/houndwhistle.zip`。[动画包](../../../raw/current/scripts/prefabs/houndwhistle.lua#L1-L4)、[动画与漂浮](../../../raw/current/scripts/prefabs/houndwhistle.lua#L52-L56)、[漂浮事件](../../../raw/current/scripts/prefabs/houndwhistle.lua#L82-L83)、[注册](../../../raw/current/scripts/prefabs/houndwhistle.lua#L88) |

- **名称核验**：`STRINGS.NAMES.HORN` = **牛角**（msgid `Beefalo Horn`）[po L346715-L346717](../../../raw/current/scripts/languages/chinese_s.po#L346715-L346717)；`STRINGS.NAMES.HOUNDWHISTLE` = **幸运哨子**（msgid `Lucky Whistle`）[po L346775-L346777](../../../raw/current/scripts/languages/chinese_s.po#L346775-L346777)。两个 prefab 都没有 `SetPrefabNameOverride`／`SetPrefabName`，注册名与显示名一一对应。
- **tags 口径**：牛角带 `horn` 与 `tool`；哨子带 `whistle` 与 `tool`。两个 `tool` 标签都是源码注释所称的"从 tool 组件提前到 pristine 状态"的优化写法，`tool` 组件在 `SetAction` 时才补 `<action.id>_tool` 标签——`action.id` 是 ACTIONS 表的键名，PLAY 对应 **`PLAY_tool`（全大写）**，按 `play_tool` 检索不到任何命中；消费端同样按 `action.id.."_tool"` 拼名。[牛角标签](../../../raw/current/scripts/prefabs/horn.lua#L70-L73)、[哨子标签](../../../raw/current/scripts/prefabs/houndwhistle.lua#L47-L50)、[组件补标签](../../../raw/current/scripts/components/tool.lua#L41-L45)
- **没有的东西**（逐文件核对两个工厂：没有 `stackable`／`edible`／`equippable`／`perishable` 组件，也没有 `Make*Burnable` 调用）：两件都**不可堆叠、不可燃、不可食用、不可装备**；也不带 `perishable`。牛角在 `assets` 里只声明 `anim/horn.zip`，哨子只声明两个 anim 包。[牛角组件表](../../../raw/current/scripts/prefabs/horn.lua#L61-L107)、[哨子组件表](../../../raw/current/scripts/prefabs/houndwhistle.lua#L38-L86)

## 演奏与 Hear 广播（本批主章节）

本节是本批"演奏／群体效应"类页面的共用规则：[[reference/prefabs/spider-items|蜘蛛道具]] 等页引用这里，不再各自展开组件层。

### instrument → Hear 广播链

1. **发起**：`ACTIONS.PLAY.fn` 只在物品有 `instrument` 组件时调 `instrument:Play(act.doer)` 并原样返回其结果；`componentactions` 对任何带 `instrument` 的物品无条件投放 PLAY 候选（不筛角色、不筛目标）。[动作执行](../../../raw/current/scripts/actions.lua#L2858-L2862)、[候选](../../../raw/current/scripts/componentactions.lua#L2764-L2766)
2. **广播**：`Play(musician)` 先调 `onplayed(物品, 演奏者)`，再以**演奏者坐标**为圆心、`self.range` 为半径做一次 `TheSim:FindEntities`，排除 `FX`／`DECOR`／`INLIMBO` 三类并跳过物品自己，对每个候选调 `onheard(听众, 演奏者, 物品)`；最后调 `onfinishedplaying`。[广播实现](../../../raw/current/scripts/components/instrument.lua#L33-L51)
3. **筛选在宿主**：组件没有 must-tag、没有阵营／视线／敌我判断，候选是半径内全部合格实体；哪类听众响应完全由各 prefab 的 Hear 回调自己决定。组件默认 `range = 15`，两件原版都在构造时覆写为 25。[默认半径](../../../raw/current/scripts/components/instrument.lua#L1-L6)、[setter](../../../raw/current/scripts/components/instrument.lua#L20-L22)、[牛角半径](../../../raw/current/scripts/prefabs/horn.lua#L91-L91)、[哨子半径](../../../raw/current/scripts/prefabs/houndwhistle.lua#L66)
4. **动作状态**：PLAY 在主模拟和客户端按物品标签分流——`flute`→`play_flute`、`horn`→`play_horn`、`bell2`→`use_beef_bell`、`bell`→`play_bell`、`whistle`→`play_whistle`，五种标签都没有时 ActionHandler 返回 nil（无对应状态）。本页牛角与幸运哨子的客户端状态用 `server_states` 转发到 `action_uniqueitem_busy`。[分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1289-L1299)、[客户端分流](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L570-L580)、[客户端转发](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L6654-L6673)
5. **扣次时点**：两者都是 `finiteuses:SetConsumption(ACTIONS.PLAY, 1)`，真正的扣次发生在 `BufferedAction:Do` 里动作成功之后调 `invobject:OnUsedAsItem`，不是 Play 内部。[耗尽链](../../../raw/current/scripts/components/finiteuses.lua#L101-L114)、[动作成功后](../../../raw/current/scripts/bufferedaction.lua#L22-L37)

```text
Play(musician)
  ├─ onplayed(item, musician)                 -- 牛角：battlesinger＋skilltreeupdater＋技能未激活才上报；哨子：无
  ├─ FindEntities(musician.pos, range, nil, {FX,DECOR,INLIMBO})
  │    └─ 每个 listener（≠ item）：onheard(listener, musician, item)
  │         ├─ 牛角 HearHorn  → 自身与同群成员逐只尝试加跟随（≤5）/ 作物 TendTo
  │         └─ 哨子 HearHoundWhistle → 清目标；有 follower 才加跟随；事件另发、进不进 howl 由 SG 判
  └─ onfinishedplaying(item, musician)        -- 两者都未设置
```

### 跟随者上限与忠诚时间

| 机制 | 牛角 `horn` | 幸运哨子 `houndwhistle` | 证据 |
|---|---|---|---|
| 半径 | `HORN_RANGE = 25` | `HOUNDWHISTLE_RANGE = 25` | [tuning](../../../raw/current/scripts/tuning.lua#L1935-L1943) |
| 次数 | `HORN_USES = 10`，每次 PLAY 扣 1，耗尽 `inst.Remove` | `HOUNDWHISTLE_USES = 10`，同左 | [牛角耐久](../../../raw/current/scripts/prefabs/horn.lua#L98-L102)、[哨子耐久](../../../raw/current/scripts/prefabs/houndwhistle.lua#L72-L76) |
| 计数键 | `CountFollowers("beefalo")` | `CountFollowers("hound")` | [计数实现](../../../raw/current/scripts/components/leader.lua#L69-L86) |
| 上限 | `HORN_MAX_FOLLOWERS = 5` | `HOUNDWHISTLE_MAX_FOLLOWERS = 5` | [tuning](../../../raw/current/scripts/tuning.lua#L1935-L1943) |
| 忠诚时间 | `HORN_EFFECTIVE_TIME + math.random()` = 20＋(0,1) 秒 | `HOUNDWHISTLE_EFFECTIVE_TIME + math.random()` = 40＋(0,1) 秒 | [牛角加忠诚](../../../raw/current/scripts/prefabs/horn.lua#L17-L18)、[哨子加忠诚](../../../raw/current/scripts/prefabs/houndwhistle.lua#L14-L17) |
| 本次结算 | 剩余 = `clamp(已有剩余 + (20+r)×倍率, 0, maxfollowtime)`；净增 = 剩余 − 已有剩余（25 秒 + 20 秒、上限 30 → 剩余 30、净增 5） | 同样式：剩余 = `clamp(已有剩余 + (40+r)×倍率, 0, maxfollowtime)`，猎犬玩家 leader 上限 60 | [截断](../../../raw/current/scripts/components/follower.lua#L365-L389) |

- `CountFollowers(tag)` 统计的是 `followers` **和** `itemfollowers` 两张表里带该标签的实体，所以"已到上限"包含物品型跟随者；传 `nil` 走兼容分支，只返回 `numfollowers`（普通随从数，不含 `itemfollowers`），新代码用 `GetNumFollowers()` 取同一个值。[计数](../../../raw/current/scripts/components/leader.lua#L65-L86)
- `AddLoyaltyTime(time)` 先乘 leader 的 `loyaltyeffectiveness`（未设置则用原值），再把"已有剩余＋本次增量"整体夹到 `[now, now + (maxfollowtime or 0)]`；`maxfollowtime` 为 nil 时上限按 0 处理，`neverexpire` 的随从直接跳过。所以它不是"给多少得多少"：已有剩余 25 秒的牛再吃一次 20 秒（`HORN_EFFECTIVE_TIME + math.random()`），`maxfollowtime = 30` 时只增加 5 秒。[截断](../../../raw/current/scripts/components/follower.lua#L365-L389)
- 皮弗娄牛在构造时把 `maxfollowtime` 设为 `BEEFALO_FOLLOW_TIME = 30`，`canaccepttarget = false`，所以单次牛角最多把它推到 30 秒：首次加入时约 20 秒，已有剩余越接近 30，这次吃到的增量越少；跟随期间也不会替演奏者接战。[牛设置](../../../raw/current/scripts/prefabs/beefalo.lua#L1179-L1182)、[常量](../../../raw/current/scripts/tuning.lua#L893)
- 猎犬在 `startfollowing` 事件里按 leader 类型改 `maxfollowtime`：leader 是玩家则设为 `HOUNDWHISTLE_EFFECTIVE_TIME * 1.5 = 60`，否则置 nil。该事件只在 `Leader:AddFollower` 真正新增跟随者时推送，已跟随同一演奏者的猎犬再吹哨不会重取上限——改常量只影响此后新加入的个体，旧的保留原值。[猎犬跟随上限](../../../raw/current/scripts/prefabs/hound.lua#L386-L401)、[只在新增时推送](../../../raw/current/scripts/components/leader.lua#L189-L195)
- 上限检查在 `TryAddFollower` 最外层：`CountFollowers("beefalo") >= 5` 时整段跳过，**连已有跟随者的续时和清目标都不做**；未到上限时 `AddFollower` 对已在册的牛是空操作（不会再推 `startfollowing`），但后面的 `AddLoyaltyTime` 照常执行。又因为 `HearHorn` 先处理听众本身、再遍历它所在的群，同一只牛在一次演奏里可能被加两次，每次各自截断——所以"一吹到 30 秒"和"一吹只多 20 秒"都属正常结果。[牛角筛选](../../../raw/current/scripts/prefabs/horn.lua#L10-L24)

### 两件乐器的接线差异

| 环节 | 牛角 `horn` | 幸运哨子 `houndwhistle` |
|---|---|---|
| 听众准入 | `musician.components.leader` 存在 且 听众有 `herdmember` 组件 且 带 `beefalo` 且 **不带 `baby`** | `musician.components.leader` 存在 且 听众带 `hound` **或** `warg` 且 **不带 `lunar_aligned`** 且不在 `statue` 状态；准入之后先 `GiveUp()` |
| 先手清理 | 听众 `HasTarget()` 就 `combat:GiveUp()`（只对听众本身）；`TryAddFollower` 内再对"目标正是演奏者"的个体 `SetTarget(nil)` | 同左 |
| 跟随写入 | 先 `leader:AddFollower`（已在册时空操作）；`CountFollowers("beefalo") >= 5` 时整段跳过，续时也没有；随后 `AddLoyaltyTime(20+r)`；再 `DoTaskInTime(math.random(), FollowLeader)` 推 `heardhorn` | 已跟随演奏者则只续忠诚；否则未满 5 只才 `AddFollower`；内层另要求有 `follower` 组件且不带 `moonbeast`；随后 `AddLoyaltyTime(40+r)`；同样清"正在打演奏者"的目标 |
| 群体扩散 | **有**：取 `herdmember:GetHerd()` 的 `herd.members` 再逐个 `TryAddFollower`；成员表无序，达到 5 只后剩下的成员不再处理，同一次演奏可能只拉走牛群的一部分 | **无**：只处理被听到的那一只 |
| 附带效果 | 对每个带 `farmplanttendable` 的听众 `TendTo(musician)` | 无（但已清战斗目标） |
| 事件广播 | `heardhorn`，延迟 `math.random()` 秒，只在成功进入加入／续时分支后排队 | `heardwhistle`，延迟 `(iswarg and 0.1 or 0.5) * math.random()` 秒；**在首层准入（演奏者有 `leader`、`hound`／`warg`、非 `lunar_aligned`／`statue`）之后**，排事件还要求有 SG，与 `follower`、`moonbeast`、跟随上限都无关；推事件不等于进 `howl`，状态由 SG 判 |

- 牛角主体：[HearHorn](../../../raw/current/scripts/prefabs/horn.lua#L26-L49)、[TryAddFollower](../../../raw/current/scripts/prefabs/horn.lua#L10-L24)、[FollowLeader](../../../raw/current/scripts/prefabs/horn.lua#L6-L8)；哨子主体：[HearHoundWhistle](../../../raw/current/scripts/prefabs/houndwhistle.lua#L26-L36)、[TryAddFollower](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L24)。
- 听众侧的消费端：`SGBeefalo` 收到 `heardhorn` 时在未死亡、非 `attack` 状态下面向演奏者进 `bellow`；`SGhound`／`SGwarg` 收到 `heardwhistle` 时先按 `statue`／死亡／冻结（`SGwarg` 另加 `lunar_aligned`）拒绝，睡着的只唤醒并清目标、不进 `howl`，醒着且未在 `howling` 才 `GoToState("howl", {count = 2})`。[牛](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L67-L74)、[猎犬](../../../raw/current/scripts/stategraphs/SGhound.lua#L80-L96)、[座狼](../../../raw/current/scripts/stategraphs/SGwarg.lua#L175-L192)
- `SGspat` 也注册了 `heardhorn`（面向演奏者进 `bellow`），但本版 scripts 里推 `heardhorn` 的只有 horn.lua 的 `FollowLeader`，而它只对已加入跟随的皮弗娄牛调用——该处理器在正常链路上不会被牛角触发，属于未接线的同位事件。[处理器](../../../raw/current/scripts/stategraphs/SGspat.lua#L25-L34)、[唯一推送点](../../../raw/current/scripts/prefabs/horn.lua#L6-L8)

## 典型接入

### 改原版哨子的跟随上限与忠诚时长

- 前提与选择：目标模组 `modmain.lua`，沿用原版物品、动画与音频。只改 `TUNING` 常量与物品侧 `SetRange`，不动 Hear 回调，避免复制一份筛选逻辑后与原版分叉。
- 生效与撤销：`TUNING` 是运行时全局表，被 `SetMaxUses`／`SetUses`／`AddLoyaltyTime` 在**构造与演奏当时**读取，改动对之后新建的物品与之后的演奏生效；已存在的物品保留旧的 `finiteuses.total/current`。停用后新实例回原值，已建立跟随的个体不自动回滚。
- 原版依据：哨子构造依次读 `HOUNDWHISTLE_RANGE`、`HOUNDWHISTLE_USES`，Hear 回调演奏时读 `HOUNDWHISTLE_MAX_FOLLOWERS`／`HOUNDWHISTLE_EFFECTIVE_TIME`。[构造](../../../raw/current/scripts/prefabs/houndwhistle.lua#L64-L76)、[演奏期读取](../../../raw/current/scripts/prefabs/houndwhistle.lua#L11-L17)

```lua
-- modmain.lua
local TUNING = GLOBAL.TUNING

TUNING.HOUNDWHISTLE_USES = 20          -- 每次 PLAY 扣 1，20 次后物品移除
TUNING.HOUNDWHISTLE_MAX_FOLLOWERS = 8  -- CountFollowers("hound") 的上限
TUNING.HOUNDWHISTLE_EFFECTIVE_TIME = 90 -- 加忠诚的基数，实际再 + math.random()

AddPrefabPostInit("houndwhistle", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local instrument = inst.components.instrument
    if instrument ~= nil then
        instrument:SetRange(35) -- 只改广播半径，不换 Hear 回调
    end
end)
```

- 调整与验证：忠诚时间的实际上限仍受听众 `maxfollowtime` 截断——猎犬跟随玩家时是 `HOUNDWHISTLE_EFFECTIVE_TIME * 1.5`，改大基数会同时抬高这个上限（比例关系，不是固定 60 秒）；跟随非玩家 leader 时 `maxfollowtime` 为 nil，加忠诚会被压到 0。`SetRange` 只放大 FindEntities 半径，能否跟随仍取决于标签与 `statue`／`lunar_aligned` 排除。[截断](../../../raw/current/scripts/components/follower.lua#L365-L389)、[猎犬上限](../../../raw/current/scripts/prefabs/hound.lua#L386-L401)

### 只让牛角的跟随分支生效、不要照料农作物

- 前提与选择：牛角的 `HearHorn` 里"牛"分支与 `farmplanttendable` 分支是两个并列的 if，后者对所有听众无条件执行，原回调没有只关掉照料的开关。可行做法只有**整段替换** `SetOnHeardFn`：把筛选、`CountFollowers` 上限、`AddFollower`／`AddLoyaltyTime` 与 `herdmember` 群循环照抄，删掉照料那段。不要走"临时把 `listener.components.farmplanttendable` 置 nil、结束后恢复"的捷径——那不调 `OnRemoveFromEntity`、也不清 `lower_components_shadow`，之后 `AddComponent` 会命中"already exists"分支返回 nil，组件再也装不回；而原回调中途会**同步**推 `startfollowing`／`gainloyalty`，其它监听者在窗口期看到的正是缺失槽。[组件增删](../../../raw/current/scripts/entityscript.lua#L632-L685)、[同步派发](../../../raw/current/scripts/entityscript.lua#L1312-L1328)
- 生效与撤销：`SetOnHeardFn` 是单槽赋值，再次赋值会静默替换原回调；停用（移除模组）后新造的牛角恢复原回调，已存在的物品保持替换后的回调直到被移除。
- 原版依据：`HearHorn` 的照料分支读 `inst.components.farmplanttendable`，而该组件只由 `farm_plants.lua`／`weed_plants.lua` 挂载，`TendTo` 内部还要 `tendable` 为真并让 `ontendtofn` 返回真才会置回 false。[回调](../../../raw/current/scripts/prefabs/horn.lua#L26-L49)、[TendTo](../../../raw/current/scripts/components/farmplanttendable.lua#L17-L26)

```lua
-- modmain.lua：只保留牛角的群体跟随，不再照料农作物
local TUNING = GLOBAL.TUNING

AddPrefabPostInit("horn", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local instrument = inst.components.instrument
    if instrument == nil then
        return
    end

    -- 照抄 horn.lua 的 TryAddFollower：筛选、上限、忠诚、清目标、延时推事件
    local function TryAddFollower(leader, follower)
        local leadercomp = leader.components.leader
        if leadercomp == nil or
            follower.components.follower == nil or
            not follower:HasTag("beefalo") or
            follower:HasTag("baby") or
            leadercomp:CountFollowers("beefalo") >= TUNING.HORN_MAX_FOLLOWERS
        then
            return
        end

        leadercomp:AddFollower(follower)
        follower.components.follower:AddLoyaltyTime(TUNING.HORN_EFFECTIVE_TIME + math.random())
        if follower.components.combat ~= nil and follower.components.combat:TargetIs(leader) then
            follower.components.combat:SetTarget(nil)
        end
        follower:DoTaskInTime(math.random(), function(f)
            if f.sg ~= nil then
                f.sg:PushEvent("heardhorn", { musician = leader })
            end
        end)
    end

    instrument:SetOnHeardFn(function(listener, musician, item)
        if musician.components.leader == nil or
            listener.components.herdmember == nil or
            not listener:HasTag("beefalo") or
            listener:HasTag("baby")
        then
            return
        end

        if listener.components.combat ~= nil and listener.components.combat:HasTarget() then
            listener.components.combat:GiveUp()
        end

        TryAddFollower(musician, listener)

        local herd = listener.components.herdmember:GetHerd()
        if herd ~= nil and herd.components.herd ~= nil then
            for member in pairs(herd.components.herd.members) do
                TryAddFollower(musician, member)
            end
        end
    end)
end)
```

- 调整与验证：上例只换回调，不读写任何 `components` 槽位，正常路径和异常路径都保持组件生命周期原样；代价是复制了原版 `TryAddFollower` 与群循环，游戏更新 `horn.lua` 时要逐行回读这两段，否则筛选或上限会与原版分叉。想保留的若是"只照料某一类作物"，应在替换版里按 `listener:HasTag(...)` 自己判，不要回到临时摘组件的写法。[原回调](../../../raw/current/scripts/prefabs/horn.lua#L10-L49)、[AddFollower](../../../raw/current/scripts/components/leader.lua#L189-L205)

## 常见陷阱与限制

- **误区：牛角一吹整群都会跟随、而且每只都加满 20 秒。** 实际是"逐只尝试"：`HearHorn` 先 `TryAddFollower(演奏者, 听众)`，再遍历该听众 `herdmember:GetHerd()` 的 `herd.components.herd.members` 逐个 `TryAddFollower`；每次调用都重新查 `CountFollowers("beefalo") < 5`，到 5 就整段跳过（连续时也停），而 `members` 是无序表，所以同一群可能只进去一部分。忠诚增量还要过 `maxfollowtime` 截断，见上一节。[群体循环](../../../raw/current/scripts/prefabs/horn.lua#L38-L43)、[上限检查](../../../raw/current/scripts/prefabs/horn.lua#L10-L24)、[成员表](../../../raw/current/scripts/components/herd.lua#L101-L125)
- **边界：牛角对幼牛无效。** 两处都检查 `not inst:HasTag("baby")`，幼牛的 `baby` 标签在 `babybeefalo.lua` 的 pristine 段添加。[牛侧判断](../../../raw/current/scripts/prefabs/horn.lua#L13-L15)、[幼牛标签](../../../raw/current/scripts/prefabs/babybeefalo.lua#L130-L130)
- **误区：幸运哨子能召来所有猎犬变体。** 两道门禁位置不同：`lunar_aligned` 在 `HearHoundWhistle` 首层，连清目标与 `heardwhistle` 都不发生（`mutatedhound` 由 `fnmutated` 传该标签）；`moonbeast` 在 `TryAddFollower` 内层，只挡跟随与忠诚，事件照推（`moonhound` 由 `fnmoon` 传该标签）。`clayhound` 走 `statue` 状态被排除；`hedgehound` 带 `hound` 标签、无上述排除，可以跟随。[准入](../../../raw/current/scripts/prefabs/houndwhistle.lua#L26-L36)、[内层排除](../../../raw/current/scripts/prefabs/houndwhistle.lua#L11-L13)、[变体标签](../../../raw/current/scripts/prefabs/hound.lua#L736)、[变异猎犬](../../../raw/current/scripts/prefabs/hound.lua#L813)、[注册表](../../../raw/current/scripts/prefabs/hound.lua#L926-L932)
- **边界：成年座狼跟随加不上，嚎叫也要 `SGwarg` 放行。** `TryAddFollower` 要求 `follower.components.follower ~= nil`，而 `warg.lua` 的工厂不挂 `follower` 组件（只挂 `leader` 管自己的猎犬群）；`heardwhistle` 的 `PushEvent` 写在跟随判断之外，所以座狼仍会清目标并收到事件，但是否进 `howl` 由 `SGwarg` 再判：雕像／`lunar_aligned`／死亡／冻结拒绝，睡着只唤醒并清目标，醒着且未在 `howling` 才进。[内层条件](../../../raw/current/scripts/prefabs/houndwhistle.lua#L10-L13)、[座狼组件](../../../raw/current/scripts/prefabs/warg.lua#L926-L926)、[座狼标签](../../../raw/current/scripts/prefabs/warg.lua#L829-L829)
- **边界：座狼幼崽（`warglet`）是"座狼"里真能进跟随的那一个。** 它带 `hound` 标签、有 `follower`、用 `SGhound`，并照抄了猎犬的 `OnStartFollowing`（玩家 leader → `maxfollowtime = HOUNDWHISTLE_EFFECTIVE_TIME * 1.5`），所以过得了听众准入与内层条件，会真的加入跟随并拿到同样的 60 秒上限；`CountFollowers("hound")` 也把它算进 5 只上限。谈"座狼"时不要用成年座狼的行为概括幼崽。[标签与状态图](../../../raw/current/scripts/prefabs/warglet.lua#L252-L278)、[组件](../../../raw/current/scripts/prefabs/warglet.lua#L311-L313)、[跟随上限](../../../raw/current/scripts/prefabs/warglet.lua#L171-L186)、[订阅](../../../raw/current/scripts/prefabs/warglet.lua#L360-L360)
- **边界：`instrument` 不筛敌我，两个回调都自己判。** 半径内任何实体都会进 Hear 回调；牛角靠 `beefalo`＋`herdmember` 收窄，哨子靠 `hound`／`warg` 收窄。若照抄组件而不写 must 条件，会得到"范围内所有东西都被调用"的效果。[广播](../../../raw/current/scripts/components/instrument.lua#L38-L46)
- **边界：Hear 回调的第三个参数才是物品。** 签名是 `onheard(listener, musician, instrument_item)`，第一个参数是听众，容易与 `onplayed(item, musician)` 的顺序混淆。[两个回调](../../../raw/current/scripts/components/instrument.lua#L34-L46)
- **边界：牛角只有掉落一条入口，哨子只有配方一条入口。** 牛角在本版 `recipes.lua` 里只作为 `beefalohat` 的**材料**出现，没有自己的配方；世界掉落只有皮弗娄牛死亡表的 0.33 一行（幸运修正前的基值，燃烧死亡转灰，保尸／读档不结算）。哨子的唯一入口是站在**插着火把**的座狼神龛旁制作，两条入口不能混着概括。[配方表](../../../raw/current/scripts/recipes.lua#L534-L534)、[掉落表](../../../raw/current/scripts/prefabs/beefalo.lua#L49-L59)、[幸运与燃烧](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)
- **边界：喇叭状的"牛角"不是本页的 `horn`。** `gnarwail_horn`、`lightninggoathorn`、`saddlehorn`、`minotaurhorn`、`rabbitkinghorn` 都是独立注册，只有 `rabbitkinghorn` 与本页同属 PLAY 演奏族（有 `instrument`），其余是材料／食物／武器。[图鉴类型表](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L716)

## 获得与入口

| 物品 | 入口 | 条件与边界 | 证据 |
|---|---|---|---|
| `horn`（牛角） | 皮弗娄牛死亡掉落表的一行 `{'horn', 0.33}` | 表项逐条独立判定；0.33 是**幸运修正前**的基值：`lootdropper:GetChance` 取 `health.causeofdeath` 作幸运主体，正幸运按 `LuckFormulas.LootDropperChance`（`CommonChanceLuckHyperbolic(3, 6, 3)`，上限约 3 倍）上调，负幸运或无有效击杀者时取基值；燃烧死亡时 `horn` 没有熟制变体，落到 `ash`；保尸／读档死亡不执行该表。另作为 `beefalohat` 的材料（配方 8 牛毛＋1 牛角，`TECH.SCIENCE_ONE`），那是用途不是入口。 | [表](../../../raw/current/scripts/prefabs/beefalo.lua#L49-L59)、[应用](../../../raw/current/scripts/prefabs/beefalo.lua#L1169-L1170)、[幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[逐项判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[燃烧转换](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)、[牛角帽配方](../../../raw/current/scripts/recipes.lua#L534-L534) |
| `houndwhistle`（幸运哨子） | `Recipe2("houndwhistle", {Ingredient("lucky_goldnugget", 3)}, TECH.WARGOFFERING_THREE, {nounlock=true, actionstr="PERDOFFERING"})` | 材料 3 幸运金块，科技 `WARGOFFERING` 3 级；本版只有座狼神龛的原型树（`PROTOTYPER_TREES.WARGSHRINE`）提供这 3 级，而它必须**插着火把**才挂 `prototyper`，`nounlock` 又堵住 `UnlockRecipe` 永久解锁，所以只能站在神龛旁制作。 | [配方](../../../raw/current/scripts/recipes.lua#L1181)、[科技常量](../../../raw/current/scripts/constants.lua#L1274-L1274) |

- 座狼神龛自身是特殊事件 `year_of_the_varg` 的建筑（配方 `TECH.YOTV`），它的原型树就是上一条用到的 `PROTOTYPER_TREES.WARGSHRINE = { WARGOFFERING = 3, PERDOFFERING = 1 }`。[神龛科技树](../../../raw/current/scripts/tuning.lua#L1334-L1337)、[神龛配方](../../../raw/current/scripts/recipes.lua#L1461)
- 神龛的 `prototyper` 只在**插着火把**期间存在：`MakePrototyper` 装上组件并把 `trees` 设为 `PROTOTYPER_TREES.WARGSHRINE`，`SetTorch`（`trader` 的 `abletoaccepttest` 只认 `item.prefab == "torch"`）调它；`MakeEmpty` 用 `RemoveComponent("prototyper")` 卸掉，组件构造时加、移除时卸 `prototyper` 标签，而 `builder` 正是按 `PROTOTYPER_TAGS` 找站。`onbuilt`、被敲（`onhit`）、点着（`OnIgnite`）与读档为空都会走 `MakeEmpty`，所以刚建好、燃烧中或被敲过的神龛都不是制作站。[装上](../../../raw/current/scripts/prefabs/wargshrine.lua#L96-L105)、[插火把](../../../raw/current/scripts/prefabs/wargshrine.lua#L126-L171)、[卸掉](../../../raw/current/scripts/prefabs/wargshrine.lua#L173-L201)、[标签](../../../raw/current/scripts/components/prototyper.lua#L7-L7)、[找站](../../../raw/current/scripts/components/builder.lua#L254-L268)
- `nounlock = true` 的语义是"只能靠**附近制作站的原型**解锁，不能靠 `UnlockRecipe` 永久学会"：`Builder:UnlockRecipe` 对 nounlock 配方直接跳过，制作站路径则专门只收 nounlock 配方。[解锁](../../../raw/current/scripts/components/builder.lua#L463-L473)、[制作站](../../../raw/current/scripts/components/builder.lua#L276-L281)
- `actionstr = "PERDOFFERING"` 只影响制作界面的动作动词显示（`STRINGS.UI.CRAFTING.RECIPEACTION[...]`），不改变动作本身。[UI 消费](../../../raw/current/scripts/widgets/recipepopup.lua#L417-L421)、[动作串来源](../../../raw/current/scripts/recipe.lua#L153-L153)
- **未找到的入口**（检索范围与模式见"验证记录"）：`map/layouts.lua`、`map/rooms/**`、`map/boons.lua`、`map/static_layouts/**` 内均无 `horn`／`houndwhistle` 字样，本文不声称布景或宝箱会直接给出这两件。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。幸运哨子只声明主动画包。两端 PLAY 都先判 horn，再判 bell2、bell 和 whistle。仅静态核对，未实机测试。
- 源码审阅：2026-11-16（首轮 2026-11-14），Steam buildid 26474873。逐行通读 `prefabs/horn.lua`（109 行）与 `prefabs/houndwhistle.lua`（89 行）全文，核验两个注册名、公共／主模拟分界、标签集合、`instrument`／`tool`／`finiteuses` 配置与两个 Hear 回调全部分支；通读 `components/instrument.lua`（53 行）、`components/herd.lua`、`components/herdmember.lua`、`components/prototyper.lua`。支撑文件按需读段：`components/leader.lua`（`CountFollowers`／`AddFollower`）、`components/follower.lua`（`AddLoyaltyTime`／`SetLeader`）、`components/tool.lua`、`components/finiteuses.lua`、`components/farmplanttendable.lua`、`components/lootdropper.lua`（`GetChance`／`DropLoot`）、`components/builder.lua`（`PROTOTYPER_TAGS` 找站）、`entityscript.lua`（`AddComponent`／`RemoveComponent` 与 `PushEvent_Internal`）、`bufferedaction.lua`；`prefabs/beefalo.lua` 的掉落表与 follower 段、`prefabs/hound.lua` 的 `fncommon` 标签段与 `OnStartFollowing`、`prefabs/warg.lua` 的标签与组件段、`prefabs/warglet.lua` 的标签／组件／`OnStartFollowing`、`prefabs/wargshrine.lua` 的 `MakePrototyper`／`SetTorch`／`MakeEmpty`；`stategraphs/SGwilson.lua` 的 PLAY 分流、`HandleInstrumentAssets`、`play_horn`、`play_whistle`，`SGwilson_client.lua` 的转发状态，`SGBeefalo.lua`／`SGhound.lua`／`SGwarg.lua`／`SGspat.lua` 的 `heardhorn`／`heardwhistle` 处理器；`actions.lua`、`componentactions.lua`、`constants.lua`、`tuning.lua`、`recipes.lua`、`prefablist.lua`、`haptics.lua`、`screens/redux/scrapbookdata.lua`。名称按 `STRINGS.NAMES.HORN`／`STRINGS.NAMES.HOUNDWHISTLE` 在 `languages/chinese_s.po` 逐键检索。
- 否定断言检索范围：`HasTag("horn")`／`HasTag("whistle")` 全库命中仅 `SGwilson.lua` 与 `SGwilson_client.lua` 的分流两处；`"houndwhistle"` 全库命中 12 处：`prefablist.lua` L577、`recipes.lua` L1177、`recipes_filter.lua` L773、`haptics.lua` L246、`debugcommands.lua` L843、`SGwilson.lua` L9436／L9444、`prefabs/houndwhistle.lua` 自身 4 处；`scrapbook_prefabs.lua` 的唯一命中 L410 是注释行 `--["houndwhistle"] = true,`，`screens/redux/scrapbookdata.lua` 与 `tuning.lua` 零命中——与「图鉴条目里没有独立 `houndwhistle` 行」的结论一致；`heardhorn` 只有 horn.lua 一处 PushEvent。世界生成四类路径（`map/layouts.lua`、`map/rooms/**`、`map/boons.lua`、`map/static_layouts/**`）以 `horn|whistle|bedazzler|repellent` 检索零命中，同范围以 `spiderden` 检索有命中，说明检索本身有效。
- 未覆盖：`houndwhistle_water` 动画包在 scripts 内的消费点未定位（`MakeInventoryFloatable` 与 `components/floater.lua` 均无 `_water` 拼名，按 build 名搜索也没有第二个引用点），因此只记"已声明"不写"已使用"；`instrument` 的 `SetAssetOverrides` 两件都未调用，SG 走默认 build／symbol；瓦丝格雷 `wathgrithr_horn_played` 经 `CLIENT_RPC.UpdateAccomplishment` 上报后的实际解锁表现未实测；牛角一次演奏在多人并发下实际拉走几头（`herd.members` 无序、上限在循环中途触发）只按源码推导，未做游戏内计数。
- 游戏运行：未运行。所有秒数为源码常量推导（`HORN_EFFECTIVE_TIME + math.random()`、`HOUNDWHISTLE_EFFECTIVE_TIME * 1.5`），未做实际计时。

## 相关链接

- 演奏组件：[[reference/components/instrument]]
- 跟随关系：[[reference/components/leader]]、[[reference/components/follower]]
- 耐久与耗尽：[[reference/components/finiteuses]]
- 同批共用规则：[[reference/prefabs/spider-items]]（蜘蛛道具引用本页"演奏与 Hear 广播"）
- 牛宿主：[[reference/prefabs/beefalo]]、[[reference/prefabs/beefalowool]]
- 同类演奏宿主对比：[[reference/prefabs/panflute]]
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
