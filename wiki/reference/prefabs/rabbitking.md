---
title: "兔王族四注册（rabbitking_passive、rabbitking_aggressive、rabbitking_lucky、rabbitkingminion_bunnyman）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "rabbitking.lua 的四个注册：和善兔王、暴戾兔王、机缘兔子与皇家兔子警卫；喂胡萝卜／杀兔孽值两条生成阈值（13–16 根、21–30 点）、三形态的单向转换与幸运形态入口、警卫 3 只上限与 60 秒召唤冷却、固定名单与加权抽取两套掉落，以及 canbetrapped／trappable 分离的捕捉例外。"
aliases: ["rabbitking_passive", "rabbitking_aggressive", "rabbitking_lucky", "rabbitkingminion_bunnyman", "和善兔王", "暴戾兔王", "机缘兔子", "皇家兔子警卫", "兔王", "幸运兔王"]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbitking.lua", "prefabs/meats.lua", "components/rabbitkingmanager.lua", "components/combat.lua", "components/kramped.lua", "prefabs/rabbithole.lua", "components/quaker.lua", "brains/rabbitkingbrain.lua", "brains/rabbitking_bunnymanbrain.lua", "stategraphs/SGrabbitking.lua", "components/lootdropper.lua", "components/trap.lua", "components/health.lua", "components/deathloothandler.lua", "componentutil.lua", "stategraphs/commonstates.lua", "prefabs/corpses_defs.lua", "constants.lua", "prefabs/forest.lua", "prefabs/cave.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔王族四注册（rabbitking_passive、rabbitking_aggressive、rabbitking_lucky、rabbitkingminion_bunnyman）

## 快速判断

- 职责与适用：`prefabs/rabbitking.lua` 一个文件出 4 个注册——三个共用 `fn_common` 的兔王形态（和善／暴戾／机缘）与一个独立工厂的随从小兵「皇家兔子警卫」。[注册](../../../raw/current/scripts/prefabs/rabbitking.lua#L609-L612)、[共用工厂](../../../raw/current/scripts/prefabs/rabbitking.lua#L18-L18)
- 优先使用：要改生成条件先看 `rabbitkingmanager` 的阈值与两条计数入口（本页只记与本族的关系）；要改行为看三套 brain 分支；警卫的数量、血量、伤害全部走 `TUNING.RABBITKING_ABILITY_*`。[阈值](../../../raw/current/scripts/components/rabbitkingmanager.lua#L30-L36)、[常量](../../../raw/current/scripts/tuning.lua#L8504-L8535)
- 重要副作用：世界组件只跟踪一只兔王（同一 shard），非暴戾形态一旦休眠即 `Remove`；击杀兔子类生物会累积孽值并可能直接刷出暴戾形态——但只在「无受管兔王、无等待载入、不在冷却」的空窗期才真的累加。[聚焦与睡觉即移除](../../../raw/current/scripts/components/rabbitkingmanager.lua#L162-L175)、[孽值入口](../../../raw/current/scripts/components/rabbitkingmanager.lua#L441-L451)、[空窗门禁](../../../raw/current/scripts/components/rabbitkingmanager.lua#L247-L249)
- 修改边界：本页不展开 `SGrabbitking` 的 22 个状态逐帧、不展开兔王棍装备侧（见 [[reference/prefabs/event-weapons]]），也不接管 `rabbitkingmanager` 的存档重连细节（见 [[reference/components/rabbitkingmanager]]）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rabbitking_passive` | `fn_passive()` → `fn_common("passive", "rabbitking_passive_build")`；pristine 段加 `companion`／`prototyper` 标签与 1.4 倍缩放，端分界后挂 `sanityaura`（+`SANITYAURA_TINY`）、`SetLoot`、`prototyper`（`PROTOTYPER_TREES.RABBITKINGSHOP`，激活推 `dotrade`） | 和善兔王／Benevolent Rabbit King；`prototyper` 让它成为**可交易的工坊**（三张 RABBITKINGSHOP 配方：`armor_carrotlure` 胡萝卜外套、`rabbitkinghorn` 挖洞兔号角、`rabbithat` 洞穴花环）。[工厂](../../../raw/current/scripts/prefabs/rabbitking.lua#L115-L142)、[配方](../../../raw/current/scripts/recipes.lua#L992-L994) |
| `rabbitking_aggressive` | `fn_aggressive()` → `fn_common("aggressive", "rabbitking_aggressive_build")`；加 `scarytoprey`，端分界后挂 `leader`（`onremovefollower` 重置 `dropkick_cd`）、`timer`（`summon_cd` 3 秒、`dropkick_cd` 10 秒起步）、`sanityaura`（−`SANITYAURA_MED`）、固定掉落名单、`combat` 默认伤害 75，并把 `CanSummonMinions`／`SummonMinions`／`FindMinionSpawnPos`／`BringMinions`／`CanDropkick` 挂到实例上 | 暴戾兔王／Wrathful Rabbit King；唯一会持续追踪玩家（拴绳、钻地接近、召唤警卫、飞踢）的形态。[工厂](../../../raw/current/scripts/prefabs/rabbitking.lua#L259-L295) |
| `rabbitkingminion_bunnyman` | 独立 `fn_bunnyman()`，不经 `fn_common`：`character`／`pig`／`manrabbit`／`scarytoprey`／`rabbitking_manrabbit`／`canwearhat` 标签，`talker`（`MakeChatter`）、`locomotor`、`combat`（伤害 40、攻击间隔 3）、`follower.neverexpire`、`health` 400、加权掉落、`sanityaura`（−MED）、`sleeper` 抗性 2、`acidinfusible` 等级 2；`OnEntitySleep=ForceTeleport` 与 `OnSave`／`OnLoad` 保存排队中的 `burrowto` 目标点 | 皇家兔子警卫／Royal Rabbit Enforcer；兔人外观的召唤兵，靠 `rabbitking_manrabbit` 标签被 `leader:CountFollowers` 计数。[工厂](../../../raw/current/scripts/prefabs/rabbitking.lua#L370-L494)、[存读钩子](../../../raw/current/scripts/prefabs/rabbitking.lua#L489-L491) |
| `rabbitking_lucky` | `fn_lucky()` → `fn_common("lucky", "rabbitking_lucky_build")`；加 `prey`／`smallcreature`／`canbetrapped`，端分界后挂 `sanityaura`（+`SANITYAURA_SMALL`）、跑速 ×0.75、`SetLoot` 后**显式把 `lootdropper.trappable` 置 false**，再挂 `inventoryitem`（`canbepickedup=false`、`canbepickedupalive=false`、`trappable=false`、下沉），监听 `onputininventory`／`ondropped`／`onwenthome`／`safelydisarmedtrap` | 机缘兔子／Fortuitous Rabbit；本族唯一带 `inventoryitem` 的形态，唯一把 `trappable` 关掉的形态。[工厂](../../../raw/current/scripts/prefabs/rabbitking.lua#L567-L606) |

### 名称核验

四个注册的简中名都与 `STRINGS.NAMES.<注册名>` 同名键（全大写）：`RABBITKING_PASSIVE`＝和善兔王、`RABBITKING_AGGRESSIVE`＝暴戾兔王、`RABBITKING_LUCKY`＝机缘兔子、`RABBITKINGMINION_BUNNYMAN`＝皇家兔子警卫。[PASSIVE](../../../raw/current/scripts/languages/chinese_s.po#L351255-L351257)、[AGGRESSIVE](../../../raw/current/scripts/languages/chinese_s.po#L351245-L351247)、[LUCKY](../../../raw/current/scripts/languages/chinese_s.po#L351250-L351252)、[BUNNYMAN](../../../raw/current/scripts/languages/chinese_s.po#L351235-L351237)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`rabbitkingmanager`（世界级） | 生成／追踪唯一兔王、拴绳与钻地、计数阈值、冷却与存档重连；兔王 `DoTaskInTime(0, CheckRabbitKingManager)` 自检，无管理器就 `burrowaway` | 仅服务端；地表与洞穴各自装配一份，故每个 shard 各一只 | [[reference/components/rabbitkingmanager]]；[自检](../../../raw/current/scripts/prefabs/rabbitking.lua#L7-L17)、[地表装配](../../../raw/current/scripts/prefabs/forest.lua#L682)、[洞穴装配](../../../raw/current/scripts/prefabs/cave.lua#L526-L526) |
| 组件：`health`／`lootdropper`／`combat`／`sleeper`／`sanityaura`／`colouradder`／`knownlocations`／`drownable`／`eater`（VEGGIE） | `fn_common` 三形态共用（血量 2000、跑速 7）；警卫另挂自己的 `health`／`combat`／`sleeper` | 组件在 `SetPristine()` 之后挂，全部只在主模拟 | [共用段](../../../raw/current/scripts/prefabs/rabbitking.lua#L44-L77)、[常量](../../../raw/current/scripts/tuning.lua#L8516-L8528) |
| 组件：`prototyper`＋`leader`＋`timer` | 分别只给和善（工坊）与暴戾（警卫计数、两套技能冷却） | 和善：`onturnon`／`onturnoff`／`onactivate`；暴戾：`leader.onremovefollower` | [和善](../../../raw/current/scripts/prefabs/rabbitking.lua#L130-L139)、[暴戾](../../../raw/current/scripts/prefabs/rabbitking.lua#L271-L292) |
| SG：`SGrabbitking`（三形态共用）／`SGrabbitking_bunnyman`（警卫） | 状态按 `rabbitking_kind` 与事件分派：`burrowaway`／`burrowto`／`burrowarrive`／`dropkickarrive`／`ability_summon`／`ability_dropkick`／`becameaggressive`／`dotrade`／`trapped`／`stunned` | `burrowaway` 里把 `canbepickedup(alive)` 置 false 并 `persists=false`，动画结束 `Remove` | [状态表](../../../raw/current/scripts/stategraphs/SGrabbitking.lua#L124-L748)、[钻地消失](../../../raw/current/scripts/stategraphs/SGrabbitking.lua#L324-L356) |
| Brain：`rabbitkingbrain`（按 kind 分支）／`rabbitking_bunnymanbrain` | 和善：`trading` 时面朝玩家、吃地上饵、游走；暴戾：技能→避开「盯着自己但自己没盯着」的目标→拴在理想距离 8→面朝→游走；机缘：怕 `scarytoprey`、夜或春季回家 | 三形态共用 `SetBrain(brain)`，靠 `inst.rabbitking_kind` 选根节点 | [分支](../../../raw/current/scripts/brains/rabbitkingbrain.lua#L58-L70)、[暴戾根](../../../raw/current/scripts/brains/rabbitkingbrain.lua#L145-L170)、[机缘根](../../../raw/current/scripts/brains/rabbitkingbrain.lua#L179-L196)、[警卫](../../../raw/current/scripts/brains/rabbitking_bunnymanbrain.lua#L39-L64) |
| API／数据：`TUNING.RABBITKING_*` | 血量／伤害／速度／阈值／技能冷却／召唤上限全部读常量表 | 求值时机分两类：构造时读一次（跑速、血量、默认伤害、开场技能冷却），调用时现读（`RABBITKING_ABILITY_SUMMON_COUNT`、`SUMMON_CD`）——改表对场上实例的下一次召唤立即生效；`rabbitkingbrain` 的 `DROPKICKDIST`（`SPEED × MAXAIRTIME`）在 require 时一次性求值，改表对已加载的 brain 无效 | [常量块](../../../raw/current/scripts/tuning.lua#L8504-L8535)、[现读召唤数](../../../raw/current/scripts/prefabs/rabbitking.lua#L190-L196)、[现读冷却](../../../raw/current/scripts/prefabs/rabbitking.lua#L219-L236)、[brain 预计算](../../../raw/current/scripts/brains/rabbitkingbrain.lua#L113-L114) |
| 关联 Prefab：`rabbitkingspear` | 暴戾形态固定掉落名单里的一项；武器本体与装备侧归事件武器族页 | 掉落由 `SetLoot` 决定，与配方无关 | [[reference/prefabs/event-weapons]]；[掉落名单](../../../raw/current/scripts/prefabs/rabbitking.lua#L161-L166) |
| 关联 Prefab：`rabbitkingcorpse`／`rabbitkingminion_bunnymancorpse` | 成尸时承载已生成的战利品名单（`corpse_loot`）；两具尸体在 `corpses_defs.lua` 注册 | 只在成尸判定通过时出现 | [尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L678-L688)、[名单交接](../../../raw/current/scripts/componentutil.lua#L1563-L1588) |
| 关联 Prefab：`rabbithole` | 喂胡萝卜的交互宿主（`trader`），也是机缘形态的 `home` 与幸运判定点。巢侧门禁见 [[reference/prefabs/ground-burrows#兔洞|兔洞]] | 仅未塌陷（非春季）的兔洞收胡萝卜 | [接收条件](../../../raw/current/scripts/prefabs/rabbithole.lua#L190-L206) |
| 关联 Prefab：`rabbitkinghorn` | 和善形态工坊的三张配方之一，与本族无运行时绑定 | 需 `RABBITKINGSHOP_TWO` 科技，即站在和善兔王旁 | [[reference/prefabs/rabbitkinghorn]]；[配方](../../../raw/current/scripts/recipes.lua#L993) |
| 资源：`anim/rabbitking_passive_build.zip`／`_aggressive_build.zip`／`_lucky_build.zip`、`anim/ds_rabbit_basic.zip`、`anim/rabbitking_action.zip`、`anim/manrabbit_*` | 三形态共用 `rabbit` bank，只换 build 并叠 `rabbitking_action` 覆盖；警卫用 `manrabbit` bank | 原版资源，不随页分发 | [和善资产（另两形态同构，仅换 build）](../../../raw/current/scripts/prefabs/rabbitking.lua#L87-L93)、[警卫资产](../../../raw/current/scripts/prefabs/rabbitking.lua#L300-L315) |

## 关键流程

```text
生成 A（喂食）  兔洞 trader:AbleToAcceptTest（未塌陷／item==carrot／giver 是 player／manager:CanFeedCarrot）
                 → OnItemAccepted → AddCarrotFromPlayer：carrots_fed+1
                 → 达 carrots_fed_max＝12+math.random(4)（13–16）→ CreateRabbitKingForPlayer(喂食者)
生成 B（孽值）  player 的 killed 事件 → OnPlayerKilledOther：受害者带 rabbit 或 manrabbit 且非暗影寄生
                 → AddNaughtinessFromPlayer 先查 ShouldStopActions()：已有受管兔王／等待载入／冷却中就把这次击杀吞掉
                 → 门禁放行才 naughtiness += NAUGHTY_VALUE[prefab] or 1
                 → 达 naughtiness_max＝20+math.random(10)（21–30）→ CreateRabbitKingForPlayer(player, nil, "aggressive")
选形态          forcedstate 优先，否则 GetStateByItemCountsForPlayer：玩家身上有肉 → AGGRESSIVE，否则 PASSIVE
                （LUCKY 只能由 forcedstate 指定，正常来自兔洞／地震的幸运判定）
转换            passive 被玩家攻击 → BecomeAggressive：ReplacePrefab 成 rabbitking_aggressive 并重新 Track
                passive 每 1 秒 housecleaning：12 格内有玩家带肉 → 同上强制转换
                aggressive 不再回退；被移除后冷却 300 秒（lucky 不设冷却）
追踪            非 aggressive：TrackRabbitKingForPlayer 把 OnEntitySleep 设为 Remove（离屏即消失）
                aggressive：每秒清扫，与拴绳玩家距离²>900（30 格）→ burrowto 到玩家附近（含警卫带迁）
```

- **形态与生成的口径**：`GetStateByItemCountsForPlayer` 只看「带肉／不带肉」，与喂食来源无关，所以同一玩家一边喂胡萝卜一边背包放肉，会在生成瞬间出暴戾形态。[选形态](../../../raw/current/scripts/components/rabbitkingmanager.lua#L432-L438)
- **幸运形态有两个生成点，都先过一次幸运判定**：兔洞放出一只兔子时（`spawner` 的 `onvacate`）按 `RABBITKING_LUCKY_ODDS`＝0.01 过一次 `TryLuckRoll`，命中则 `stopspawning` 后以 `{home=兔洞}` 生成机缘兔子并移除那只普通兔子；地震碎屑本要生成 `rabbit` 时按 `RABBITKING_LUCKY_ODDS_QUAKER`＝0.1 同样过判定（`{nopresentation=true}`）。两处都要求 `not ShouldStopActions()`，已有兔王或冷却中直接放弃。[兔洞](../../../raw/current/scripts/prefabs/rabbithole.lua#L220-L232)、[地震](../../../raw/current/scripts/components/quaker.lua#L336-L347)、[概率](../../../raw/current/scripts/tuning.lua#L8511-L8512)
- **警卫上限是「计时器 + 存活数」双门禁**：`CanSummonMinions` 先看 `summon_cd` 是否存在，再要求当前 `rabbitking_manrabbit` 跟随者少于 3；召唤时按差值补齐、每人 `SetLeader` 后先 `RemoveFromScene()`，0.5–1 秒后 `burrowarrive` 现身并 `SuggestTarget`。开场计时 3 秒，之后每轮 60 秒。[门禁](../../../raw/current/scripts/prefabs/rabbitking.lua#L190-L196)、[召唤](../../../raw/current/scripts/prefabs/rabbitking.lua#L219-L236)
- **警卫没有回血**：`health` 只设 `SetMaxHealth(400)`，注释写明「死了就重新召唤替补」，因此不要按「召唤兵会自愈」写消费端逻辑。[血量](../../../raw/current/scripts/prefabs/rabbitking.lua#L458-L460)
- **技能触发在 brain 侧**：`ShouldUseAbility_Aggressive` 要求 `ability_cd` 不存在、目标有效，且 15 格内优先召唤、12 格内（`DROPKICK_SPEED×MAXAIRTIME`）才能飞踢；两个能力都靠 `timer`，飞踢命中最多击退 4 格半径。[能力判定](../../../raw/current/scripts/brains/rabbitkingbrain.lua#L113-L144)

### 掉落与成尸（口径见 [[reference/components/lootdropper]]）

| 注册 | 掉落表构成 | 判据 |
|---|---|---|
| `rabbitking_passive`／`rabbitking_lucky` | `SetLoot{"smallmeat"}`：固定一项、必掉 | [和善](../../../raw/current/scripts/prefabs/rabbitking.lua#L102-L104)、[机缘](../../../raw/current/scripts/prefabs/rabbitking.lua#L511-L513) |
| `rabbitking_aggressive` | `SetLoot{"monstermeat","beardhair","beardhair","rabbitkingspear"}`：四项逐项必掉（`beardhair` 两份） | [名单](../../../raw/current/scripts/prefabs/rabbitking.lua#L161-L166)、[赋值](../../../raw/current/scripts/prefabs/rabbitking.lua#L281-L281) |
| `rabbitkingminion_bunnyman` | `AddRandomLoot` 权重 `beardhair`3／`monstermeat`3／`carrot`3／`meat`3／`manrabbit_tail`4，`numrandomloot=1`：权重和 16，抽一件，兔尾 25%、其余各 18.75% | [加权](../../../raw/current/scripts/prefabs/rabbitking.lua#L462-L468) |

- 死亡状态统一走 `DropDeathLoot()`：不成尸时立刻 `DropLoot`；成尸时名单先存进 `deathloothandler`，再由 `rabbitkingcorpse` 携带（`corpse_loot`），尸体被啃食／破坏时才按剩余肉量结算。[死亡入口](../../../raw/current/scripts/stategraphs/SGrabbitking.lua#L667-L690)、[分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200)
- **边界：睡死换尸失败不补发已存名单。** 死亡时已休眠的成尸走 `OnCorpsingEntitySleep`：直接进 `corpse` 状态并推 `forcecorpsereplace`；若 `TryEntityToCorpse` 返回 nil，`TryReplaceWithCorpsePrefab` 只做 `ErodeAway`／移除，`deathloothandler` 里已存的列表不会再落一次。不要写「死亡必掉光」这类穷尽承诺。[睡死捷径](../../../raw/current/scripts/components/health.lua#L561-L564)、[失败分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2550)
- **边界：烧焦转换逐项生效。** 死亡时带 `burnt` 或仍在燃烧，`DropLoot` 先查 `BURNED_LOOT_OVERRIDES`，再查 `<prefab>_cooked`／`cooked<prefab>`，再让受控燃烧保留原物，最后退 `ash`。对本页：`monstermeat` 走 `cooked<prefab>` 一级，变成注册名 `cookedmonstermeat`（不是 `monstermeat_cooked`）；`beardhair` 与 `rabbitkingspear` 没有烤制对应物，普通燃烧落 `ash`、薇洛受控燃烧（`GetControlledBurn()`）才保留原物。[注册名](../../../raw/current/scripts/prefabs/meats.lua#L906-L907)、[转换顺序](../../../raw/current/scripts/components/lootdropper.lua#L414-L441)

### 捕捉（两判据口径见 [[reference/prefabs/traps]]）

- 只有 `rabbitking_lucky` 带 `canbetrapped`（`fn_common` 的 `animal`／`rabbit` 标签之外单独加的），另两个形态没有该标签，陷阱不会选中它们。[标签](../../../raw/current/scripts/prefabs/rabbitking.lua#L569-L571)
- 它同时把 `lootdropper.trappable` 与 `inventoryitem.trappable` 都置 false，所以陷阱「响」但不收货：`trap:DoTriggerOn` 判 `CanTargetBeTrapped` 为假，改推 `safelydisarmedtrap`。[陷阱门禁](../../../raw/current/scripts/components/trap.lua#L184-L201)、[取值](../../../raw/current/scripts/prefabs/rabbitking.lua#L586-L593)
- 该事件接到 `ConvertLuckyToRabbitKing`，owner 的确定分两条互斥门禁：**被持有**时（`GetGrandOwner` 找到持有者库存）先 `inventory:DropItem` 掉回地面，持有者直接充当 owner，**不看距离**；**未被持有时**才取最近玩家并要求距离² < `RABBITKING_TELEPORT_DISTANCE_SQ`（900＝30²），超出即放弃。被持有不是只靠调试生成才出现：`OnLoad_lucky` 在读档时把 `canbepickedup`／`canbepickedupalive` 置真，玩家可以先捡起存档里的机缘兔，放进背包时再由 `onputininventory` 触发同一个函数。
- 通过 `rabbitkingmanager:GetRabbitKing() == inst` 只是**发起替换**：代码先 `inst:Remove()`——`onremove` 当场走到 `UnTrackRabbitKing`，清空当前追踪，而 `rabbitking` 的 kind 是 `lucky` 时**不设冷却**——再把原位置交给 `CreateRabbitKingForPlayer(owner, pt, nil, {jumpfrominventory=true, jumpfrom=陷阱})`。生成调用正常返回后，调用方直接播 `ANNOUNCE_RABBITKING_LUCKYCAUGHT`，不读取返回值。原位置若不在可视地面（例如兔子在船上或水面被捕获），生成调用会返回 `NO_VALID_SPAWNPOINT`：旧兔已删除，兔王不会出现，台词照播。`ON_COOLDOWN` 与 `ALREADY_EXISTS` 是该接口的通用返回码，但这里刚清空追踪、`lucky` 又不起冷却，正常走不到。
- 成功生成时形态仍由「该 owner 是否带肉」决定，所以准确口径是**捕获机缘兔子＝发起一次和善／暴戾兔王的重新生成**，不是把兔子放进背包。[转换](../../../raw/current/scripts/prefabs/rabbitking.lua#L520-L545)、[读档置可拾取](../../../raw/current/scripts/prefabs/rabbitking.lua#L561-L566)、[入包回调](../../../raw/current/scripts/prefabs/rabbitking.lua#L595-L596)、[失败原因](../../../raw/current/scripts/components/rabbitkingmanager.lua#L256-L269)、[有效点判定](../../../raw/current/scripts/components/rabbitkingmanager.lua#L100-L103)、[30 格常量](../../../raw/current/scripts/tuning.lua#L8506)

## 典型接入

### 让普通兔子不再累积孽值

- 前提与选择：`modmain.lua`（只改常量表，不重建 prefab）；`rabbitkingmanager` 在 `killed` 事件里按 `NAUGHTY_VALUE[victim.prefab] or 1` 现读该表，所以改表对之后每次击杀立即生效，已累积值不回收。
- 生效条件：这条链只在「场上没有受管兔王、没有等待载入、也不在冷却中」时才会累加——`AddNaughtinessFromPlayer` 一进门就查 `ShouldStopActions()`，为真直接吞掉本次击杀；而 `killed` 事件是伤害结算、目标死亡之后才推的。因此要演示差别，必须在门禁可达的空窗期（无兔王且不在 300 秒冷却内）打兔子。
- 生效与撤销：把 `rabbit` 显式写成 `0` 后，兔王管理器这一侧的增量变成 0；撤销＝恢复原值或重启进程；不改变阈值 `naughtiness_max`。
- 副作用：同一张表有两套消费者。`NAUGHTY_VALUE` 同时也是**坎普斯孽值**的来源，`kramped` 只在取值 `> 0` 时才计入，所以置 0 会让兔子从坎普斯的计数里一并消失。
- 零增量仍会检查既有阈值：`AddNaughtinessFromPlayer` 是「先加、再比阈值」，加 0 之后照样执行 `naughtiness >= naughtiness_max` 的判断——若计数此前已停在阈值上（例如上一次到阈值但 `CreateRabbitKingForPlayer` 因无有效落点失败），之后每次兔子死亡都会再触发一次生成尝试。只想影响兔王一侧、不动坎普斯时，可在服务端覆盖 `rabbitkingmanager:AddNaughtinessFromPlayer`（本页未展开该写法）。
- 原版依据：读取点 [OnPlayerKilledOther](../../../raw/current/scripts/components/rabbitkingmanager.lua#L441-L451)、[门禁](../../../raw/current/scripts/components/rabbitkingmanager.lua#L247-L249)、[累加与阈值检查](../../../raw/current/scripts/components/rabbitkingmanager.lua#L389-L401)、表定义 [NAUGHTY_VALUE](../../../raw/current/scripts/constants.lua#L2270-L2295)、[击杀事件在伤害结算后](../../../raw/current/scripts/components/combat.lua#L678-L683)、[坎普斯消费端](../../../raw/current/scripts/components/kramped.lua#L87-L98)。

```lua
-- modmain.lua：普通兔子不再累积孽值（表内默认为 1）
local NAUGHTY_VALUE = GLOBAL.NAUGHTY_VALUE
if NAUGHTY_VALUE ~= nil then
    NAUGHTY_VALUE["rabbit"] = 0
end
```

- 调整与验证：兔王三形态也带 `rabbit` 标签、同样会查这张表，但击杀兔王只可能发生在「已经有受管兔王」期间，那时 `AddNaughtinessFromPlayer` 早已早退——所以本示例改用普通兔（门禁可达）而不是兔王三形态。`NAUGHTY_VALUE` 不是公开 API 文档中的表，取值缺失时保持 `nil` 分支（示例已判空）；本页只做源码核对，未在游戏内验证该改动的实际表现。

## 常见陷阱与限制

- **误区：喂胡萝卜是喂给兔王。** 兔王还没出场；玩家是把胡萝卜交给**兔洞**的 `trader`，只有未塌陷、且管理器允许计数时才接收，春季塌陷的洞直接拒收。[接收](../../../raw/current/scripts/prefabs/rabbithole.lua#L190-L206)
- **边界：和善／机缘形态不跨屏存活。** `TrackRabbitKingForPlayer` 对非暴戾形态把 `OnEntitySleep` 设成 `Remove`，玩家走远导致实体休眠就永久消失（且不走 `burrowaway` 表现）；只有暴戾形态会被 `burrowto` 带到玩家身边。[设置](../../../raw/current/scripts/components/rabbitkingmanager.lua#L162-L175)、[移除分支](../../../raw/current/scripts/components/rabbitkingmanager.lua#L288-L304)
- **边界：形态转换会换实体。** `BecomeAggressive` 用 `ReplacePrefab` 生成新实例并重新 `TrackRabbitKingForPlayer`，旧实例上的临时字段、技能计时器与已召唤警卫的归属都要按新实体重算；`summon_cd` 在新实体上从 3 秒重新起算。[转换](../../../raw/current/scripts/components/rabbitkingmanager.lua#L135-L140)
- **误区：警卫走通用 `minionspawner`。** 本族没有挂该组件：召唤由 `leader`＋`timer`＋`TUNING.RABBITKING_ABILITY_SUMMON_COUNT` 直接 `SpawnPrefab` 完成。检索范围：在 `raw/current/scripts` 全量检索 `minionspawner`，引用者只有 `prefabs/lureplant.lua` 与 `behaviours/controlminions.lua`，`prefabs/rabbitking.lua` 零命中；未检查引擎侧。对照通用接口见 [[reference/components/minionspawner]]。[召唤实现](../../../raw/current/scripts/prefabs/rabbitking.lua#L219-L236)
- **边界：警卫的数量上限含存活者，且不会因为玩家「拉走」而释放名额。** 计数只查 `leader:CountFollowers("rabbitking_manrabbit")`，被 `bunnyman` 一侧的偷取逻辑改忠诚属于另一个 prefab 的行为，本页未核验。[计数](../../../raw/current/scripts/prefabs/rabbitking.lua#L182-L196)
- **边界：兔王尸体的战利品不是「死亡瞬间掉落」。** 成尸时名单挂在尸体上，尸体被啃食／破坏才结算；这与「睡死换尸失败」是两个分支，不能互相补发（见上节）。[交接](../../../raw/current/scripts/componentutil.lua#L1563-L1588)

## 验证记录

- 2026-11-21，Steam build 26474873。定向核对兔洞的收胡萝卜与机缘生成接线，补兔洞主体导航。

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/rabbitking.lua`（612 行）与 `components/rabbitkingmanager.lua`（603 行），按需读取 `brains/rabbitkingbrain.lua`、`brains/rabbitking_bunnymanbrain.lua`、`stategraphs/SGrabbitking.lua` 的状态表与钻地／死亡段、`prefabs/rabbithole.lua` 的 `trader` 接线段、`components/quaker.lua` 的幸运生成段、`components/trap.lua` 的触发门禁、`components/lootdropper.lua` 的生成与烧焦顺序、`entityscript.lua`／`components/health.lua`／`components/deathloothandler.lua`／`stategraphs/commonstates.lua`／`componentutil.lua` 的成尸链、`prefabs/corpses_defs.lua`、`constants.lua` 的 `NAUGHTY_VALUE`、`tuning.lua` 的 `RABBITKING_*` 块与 `languages/chinese_s.po` 名称键。
- 未覆盖：`SGrabbitking` 22 个状态的逐帧时间轴、`rabbitkingspear` 的装备侧、`bunnyman` 侧改忠诚的偷取逻辑（`RABBITKING_STOLEN_MANRABBIT_LOYALTY_TIME` 的消费端）、`TryLuckRoll`／`LuckFormulas` 的幸运公式实现、成尸判定的月化概率细节。
- 游戏运行：未运行；以上均为该快照的源码静态审阅，阈值与形态转换未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/components/rabbitkingmanager]]、[[reference/components/lootdropper]]、[[reference/prefabs/traps]]、[[reference/prefabs/event-weapons]]、[[reference/prefabs/rabbit]]、[[reference/prefabs/rabbitkinghorn]]、[[reference/components/health]]、[[reference/components/minionspawner]]、[[reference/prefabs/beef-bell]]（S1「物品↔生物绑定」主章节；本页的警卫是「生物 leader＋生物 follower」的召唤关系，不属该口径）。
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
