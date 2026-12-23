---
title: "猎犬状态图（SGhound）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "按状态组定位猎犬的追跑与两栖跳跃、攻击、进食、受控、死亡留尸和特殊变体动作，核对进入条件、执行帧、打断与清理。"
aliases: ["SGhound", "猎犬状态图", "猎犬攻击帧", "猎犬啃尸状态", "猎犬跳船"]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGhound.lua", "stategraphs/SGmerm.lua", "stategraphs/commonstates.lua", "stategraph.lua", "prefabs/hound.lua", "prefabs/warglet.lua", "prefabs/corpses_defs.lua", "prefabs/houndwhistle.lua", "prefabs/giftsurprise.lua", "scenarios/staff_hounds.lua", "brains/wargbrain.lua", "brains/houndbrain.lua", "components/combat.lua", "prefabs/corpses.lua", "entityscript.lua", "componentutil.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬状态图（SGhound）

## 快速判断

- [[reference/prefabs/hound|猎犬家族]]五个生物注册的主模拟工厂都在挂好 `locomotor` 后安装 `SGhound`。同厂 `clayhound`、`moonhound`、另一工厂的 [[reference/prefabs/warglet|青年座狼]] 以及 `houndcorpse` 也复用此图。文件加载名为 `SGhound`，图的内部名为 `hound`，起始状态为 `init`。[猎犬挂载](../../../raw/current/scripts/prefabs/hound.lua#L508-L542)、[青年座狼挂载](../../../raw/current/scripts/prefabs/warglet.lua#L272-L280)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L328-L335)、[图定义](../../../raw/current/scripts/stategraphs/SGhound.lua#L1121-L1123)
- 要查「为什么选这个动作」，看 [[reference/mechanisms/ai/houndbrain|猎犬行为树]]。普通攻击从进入 `attack` 起计，第 16 帧用缓存目标尝试命中。吃食和啃尸从动画第 6 帧切入各自的执行状态，该状态经过 10 帧才结算（对应动画第 16 帧）。猎犬的寻路、冷却和最终伤害仍由组件参与结算。[战斗启动](../../../raw/current/scripts/components/combat.lua#L763-L795)、[攻击时间线](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L249)、[进食](../../../raw/current/scripts/stategraphs/SGhound.lua#L296-L308)、[啃尸](../../../raw/current/scripts/stategraphs/SGhound.lua#L459-L473)
- 同一张图上的事件各有门禁。`busy`、`caninterrupt`、`chewing` 等是 SG 状态标签。`swimming`、`clay` 是实体标签。事件先交给当前状态处理，再回退到全图事件。切换状态会执行旧态 `onexit`，清空 `statemem` 并装入新状态的标签。[事件顺序](../../../raw/current/scripts/stategraph.lua#L463-L470)、[切态](../../../raw/current/scripts/stategraph.lua#L529-L565)、[跳跃实体标签](../../../raw/current/scripts/stategraphs/SGhound.lua#L1009-L1037)

## 关键接口

| 入口 | 数据、效果与门禁 |
|---|---|
| `doattack` | `data.target` 传给 `attack`。要求存活，且满足 `hit` 且无 `electrocute`、无 `busy` 或有 `caninterrupt` 三支之一。普通 AI 先走 `TryAttack`，该方法另有自己的试攻门禁。[事件](../../../raw/current/scripts/stategraphs/SGhound.lua#L41-L47)、[组件试攻](../../../raw/current/scripts/components/combat.lua#L780-L795)、[派发](../../../raw/current/scripts/components/combat.lua#L829-L843) |
| `ACTIONS.EAT`／`chomp` | EAT 有 `chewing` 时走 `eat_from_loop`，否则 `eat`，依赖已缓冲动作。`chomp` 带 `target`，猎犬须存活，有 `chewing` 时接受续咬，否则须无 `busy`，入口分别为 `chomp_pre_from_loop` 和 `chomp_pre`。[动作表](../../../raw/current/scripts/stategraphs/SGhound.lua#L8-L13)、[啃尸事件](../../../raw/current/scripts/stategraphs/SGhound.lua#L98-L106)、[食物缓冲读取](../../../raw/current/scripts/stategraphs/SGhound.lua#L253-L293) |
| `startle`／`heardwhistle` | 惊吓排除已惊吓、雕像、死亡和冻结，唤醒并清目标后进入 `startle`，约 0.8–1.1 秒后转 `idle` 播收尾。口哨带 `musician`，排除雕像、死亡和冻结。睡着时只唤醒并清目标，清醒时清对吹哨者的目标，并在未嚎叫时用 `{count = 2}` 进入 `howl`。已处于 `howl` 时由状态内事件处理，重设剩余重复计数。[事件门禁](../../../raw/current/scripts/stategraphs/SGhound.lua#L67-L96)、[惊吓状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L586-L600)、[嚎叫状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L682) |
| `dohowl` | 青年座狼的 [[reference/mechanisms/ai/wargbrain|座狼 Brain]] 用 `HandleEvent` 触发。活体在符合试攻的 SG 门禁时直接嚎叫，例如 `chomp_loop` 同时带 `busy` 与 `caninterrupt`，可直接转入嚎叫。活体未过该门禁时记 `sg.mem.dohowl`，下次 `idle` 或进食／啃尸收尾可消费。`TryHowl` 按宿主是否提供 `NumHoundsToSpawn` 构造召唤参数，从进入 `howl` 起计时，`FrameEvent(10)` 检查召唤标记。[Brain](../../../raw/current/scripts/brains/wargbrain.lua#L76-L86)、[事件](../../../raw/current/scripts/stategraphs/SGhound.lua#L15-L19)、[可打断的啃尸循环](../../../raw/current/scripts/stategraphs/SGhound.lua#L494-L498)、[排队标记](../../../raw/current/scripts/stategraphs/SGhound.lua#L49-L58)、[消费](../../../raw/current/scripts/stategraphs/SGhound.lua#L202-L208)、[召唤时间线](../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L681)、[帧事件换算](../../../raw/current/scripts/stategraph.lua#L183-L195) |

## 关键流程

### 状态组速查

| 状态组 | 典型路径及边界 |
|---|---|
| 初始与移动 | `init` 默认进 `taunt`，`is_corpse` 则进 `corpse_idle`。`locomote` 由 `OnLocomote(true, false)` 结合移动或空闲标签与 locomotor 意图选 `run_start`／`run`／`run_stop`。游泳使用水声音效，普通陆地与陶土脚步不同。[初始配置](../../../raw/current/scripts/stategraphs/SGhound.lua#L1121-L1123)、[初始分派](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)、[移动消费](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407)、[跑步状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L580-L657)、[声效](../../../raw/current/scripts/stategraphs/SGhound.lua#L1047-L1075) |
| 两栖跳跃 | `onhop` 要求活体（或没有生命组件）处于 `moving`／`idle` 且未在跳跃。游泳且 `embarker.antic` 时先 `hop_antic`（30 帧），随后 `hop_pre` 和 `hop_pst`，否则直接 `hop_pre`。从水里起跳第 9 帧暂清 `LIMITS` 碰撞，离开 `hop_pre` 恢复碰撞并取消残余登船动作。`hop_pst` 依落点入海／离海，播完回 `idle`。在本图配置中，入水收尾第 4 帧停下并生成 `splash_green`，陆地第 6 帧停止移动。[跳跃入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L768-L781)、[两栖状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1021-L1181)、[本图配置](../../../raw/current/scripts/stategraphs/SGhound.lua#L1009-L1037) |
| 睡眠与冻结 | `gotosleep` 进入 `sleep`／`sleeping`，`onwakeup` 进 `wake`，再回 `idle`。本图还保留场景脚本直接置入的 `forcesleep`。活体 `freeze` 走 `frozen`，`onthaw`／`unfreeze` 再处理解冻。[入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L29-L59)、[睡醒状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1184-L1268)、[场景用强制睡眠](../../../raw/current/scripts/scenarios/staff_hounds.lua#L2-L15)、[强制状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L740-L748)、[冻结状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1345-L1385) |
| 受击与控制 | `attacked` 对存活且有 `health` 的实体先尝试触电。若没有接管，当状态不含 `attack`／`electrocute`／`knockback` 或含 `caninterrupt` 时进 `hit`，播完回 `idle`。另接 `electrocute` 和 `knockback` 公共事件。变体可通过 `sg.mem` 改变控制结果，例如蔷薇狼触电走引燃配置，青年座狼禁止击退。[本图入口](../../../raw/current/scripts/stategraphs/SGhound.lua#L23-L32)、[受击收尾](../../../raw/current/scripts/stategraphs/SGhound.lua#L571-L584)、[触电检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L259-L291)、[击退检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L3124-L3162)、[蔷薇狼配置](../../../raw/current/scripts/prefabs/hound.lua#L915-L922)、[青年座狼配置](../../../raw/current/scripts/prefabs/warglet.lua#L275-L280) |
| 死亡、尸体与变异 | `death` 负责动画和死亡掉落，公共辅助生成 `corpse`／`corpse_idle`／`corpse_hit` 和 `corpse_prerift_mutate`／`corpse_prerift_mutate_pst`。门禁、替换与产物交接见下文。另有独立 `mutated_spawn` 和礼物惊喜生成用 `surprise_spawn`，两者收尾转 `taunt`。[接线与命名](../../../raw/current/scripts/stategraphs/SGhound.lua#L958-L1006)、[公共状态接入](../../../raw/current/scripts/stategraphs/SGhound.lua#L1080-L1120)、[礼物触发](../../../raw/current/scripts/prefabs/giftsurprise.lua#L17-L25) |
| 月亮与陶土变体 | `workmoonbase` 接收 `{moonbase = 实体}`，活着且不忙才入状态，第 16 帧检查 `workable:CanBeWorked()` 后工作 1 点。月亮复苏 `reanimate` 状态接受动画名和帧／时间，用延迟恢复动画。陶土雕像活化则使用 `statue` 状态内同名事件，进入 `reanimatestatue`。`becomestatue` 要求活着且不忙，经过 `transformstatue` 回 `statue`。[事件接线](../../../raw/current/scripts/stategraphs/SGhound.lua#L108-L121)、[工作与月亮复苏](../../../raw/current/scripts/stategraphs/SGhound.lua#L750-L828)、[雕像三态](../../../raw/current/scripts/stategraphs/SGhound.lua#L830-L956) |

### 攻击从尝试到结算

1. `combat:TryAttack` 在已有 `attack` 标签时直接返回真。新的尝试通过 `CanAttack` 后，方法调用 `PushEvent` 排入带目标的 `doattack`，也返回真。SG 消费排队事件时按届时的生命和状态标签检查，仍可能拒绝。接受后进带 `attack` 和 `busy` 的 `attack`，缓存事件目标、停下，由 `StartAttack` 重启冷却并播攻击动画。[试攻](../../../raw/current/scripts/components/combat.lua#L763-L795)、[派发](../../../raw/current/scripts/components/combat.lua#L829-L843)、[排队](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[消费](../../../raw/current/scripts/stategraph.lua#L473-L479)、[入状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L41-L47)、[攻击状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L231)
2. 从 `attack` 入态起算，第 14 帧播放攻击音，第 16 帧以缓存目标调用 `DoAttack`。有缓存时，前摇中重设 `combat.target` 不影响本次出手对象。传入 `nil` 时组件才取出手当下的 `combat.target`。执行帧还会检查有效性、是否在场、可受击性、命中距离等，落空发 `onmissother`，命中路径计算伤害并交给目标的战斗组件。若该次 `attack` 在到达第 16 帧前被切走，本次时间线上的出手随之取消。[时间线](../../../raw/current/scripts/stategraphs/SGhound.lua#L233-L238)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1098)、[目标回落](../../../raw/current/scripts/components/combat.lua#L1120-L1130)、[落空](../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[结算](../../../raw/current/scripts/components/combat.lua#L1212-L1218)、[切换时间线](../../../raw/current/scripts/stategraph.lua#L579-L591)、[时间线更新](../../../raw/current/scripts/stategraph.lua#L661-L699)
3. `animqueueover` 时以 `math.random() < .333` 进入清目标并 `taunt` 的分支，否则转 `idle` 并先播 `atk_pst`。普通受击在这段 `attack` 状态被挡，满足触电条件时通用触电可优先接管。冻结事件与死亡事件也有各自入口。[收尾](../../../raw/current/scripts/stategraphs/SGhound.lua#L240-L249)、[受击与死亡入口](../../../raw/current/scripts/stategraphs/SGhound.lua#L23-L39)、[冻结门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L51-L59)

普通鱼人在第 13 帧调用无目标参数的 `DoAttack()`，取出手时的 `combat.target`。参见 [[reference/stategraphs/SGmerm#普通攻击从追击到命中]]。[鱼人事件](../../../raw/current/scripts/stategraphs/SGmerm.lua#L75-L83)、[鱼人攻击帧](../../../raw/current/scripts/stategraphs/SGmerm.lua#L993-L1024)、[组件取目标](../../../raw/current/scripts/components/combat.lua#L1127-L1129)

### 吃地面食物、啃尸与续咬

食物从 `eat` 播 `eat_pre`，第 6 帧切换到 `eat_timeline_from_frame6`。若当前带 `chewing`，`eat_from_loop` 将动画直接定位到第 6 帧。进入执行状态后再过 10 帧（对应动画第 16 帧）调用 `PerformBufferedAction()`，EAT 在食物与食者条件满足时调用 `eater:Eat`。成功后加 `chewing` 并启咀嚼声，动画完成进 `eat_chewing`。该状态第 7 帧起加 `caninterrupt` 与 `wantstoeat`，后者允许 Brain 在忙碌时继续找食。收尾 `eat_pst` 第 6 帧优先处理待办嚎叫，成功进食可清目标并 `taunt`，失败则解除 `busy` 并恢复 `idle`／`canrotate`。中断时由退出回调清理循环声，正常衔接时依状态内标记延续声音。[前摇](../../../raw/current/scripts/stategraphs/SGhound.lua#L253-L294)、[执行与咀嚼](../../../raw/current/scripts/stategraphs/SGhound.lua#L296-L363)、[收尾](../../../raw/current/scripts/stategraphs/SGhound.lua#L365-L407)、[EAT](../../../raw/current/scripts/actions.lua#L799-L809)

Brain 在派发 `chomp` 前检查攻击冷却。SG 收到事件时检查目标参数、存活和状态标签。进 `chomp_pre`／`chomp_pre_from_loop` 时目标有效便调用 `StartAttack()` 重启冷却，并面向目标。普通前摇到动画第 6 帧切入执行状态，续咬直接定位到第 6 帧再切入。执行状态经过 10 帧（对应动画第 16 帧）时，检查缓存目标仍有效且距离小于 `GetHitRange() + 目标物理半径`，随后发送 `chomped`，参数为 `{eater = inst, amount = inst.chomp_power or 1}`。执行帧无论咬到与否都清缓冲动作。尸体 Prefab 扣减肉量，扣空便进入腐朽并释放尸体掉落。尸体 SG 还可播放受击表现。普通啃尸动作最多循环咀嚼四轮，每轮是当前动画长度，中途可因待办嚎叫、随机收尾或其他状态事件提前离开。`chomp_loop` 从入口就有 `chewing`／`caninterrupt`，因此可接收新一轮 `chomp`，也可在 SG 收到 `doattack` 时切入攻击。参见 [[reference/mechanisms/ai/houndbrain#两条觅食路径如何执行]]。[派发条件](../../../raw/current/scripts/brains/houndbrain.lua#L222-L226)、[啃尸前摇](../../../raw/current/scripts/stategraphs/SGhound.lua#L410-L448)、[啃咬判定](../../../raw/current/scripts/stategraphs/SGhound.lua#L451-L489)、[距离比较](../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[循环和收尾](../../../raw/current/scripts/stategraphs/SGhound.lua#L493-L569)、[尸体扣肉及腐朽](../../../raw/current/scripts/prefabs/corpses.lua#L158-L216)、[尸体受击事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2901-L2909)

### 死亡、留尸与特殊恢复

- `death` 入口在「读档死因、有尸体状态且已有死亡掉落级别」时直进 `corpse`。常规死亡进 `death`，停下并移除碰撞，按宿主使用破碎、普通或水中收尾动画，然后 `DropDeathLoot()`。组件已标记 `is_corpsing` 时生成的物品表被存入死亡掉落处理器，否则直接掉落。死亡动画结束且 `is_corpsing` 时进入 `corpse`，其第 1 帧或 `forcecorpsereplace` 尝试替换；公共逻辑会重新检查留尸条件。[读档分支](../../../raw/current/scripts/stategraphs/SGhound.lua#L33-L39)、[读档条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L370)、[死亡](../../../raw/current/scripts/stategraphs/SGhound.lua#L685-L738)、[掉落接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[替换时点](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585)、[动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)、[留尸判断](../../../raw/current/scripts/componentutil.lua#L1546-L1564)
- 走清醒尸体的前裂隙变异状态路径时，猎犬尸体用 `corpse_prerift_mutate` 播 `mutated_hound_reviving`，超时为 `104 * FRAMES`，此时生成变体、交接 `LoadCorpseData` 并放出尸体掉落。新宿主由 `corpse_prerift_mutate_pst` 播出生动画和第 18 帧嚎叫音，结束后转 `taunt`。变异资格与领袖／巢穴交接见 [[reference/prefabs/hound#普通猎犬的留尸与变异|猎犬 Prefab 页]]。[本图配置](../../../raw/current/scripts/stategraphs/SGhound.lua#L1090-L1120)、[生成与移交](../../../raw/current/scripts/stategraphs/commonstates.lua#L2657-L2714)、[出生后摇](../../../raw/current/scripts/stategraphs/commonstates.lua#L2721-L2744)
- 陶土 `statue` 使实体换障碍碰撞、带 `notarget` 并无敌，隐藏眼焰且关掉理智光环。复苏事件进 `reanimatestatue`，眼焰和光环先开，退出时恢复角色碰撞与可受伤，并尝试将事件目标设为对手。`transformstatue` 若中断会恢复角色碰撞、眼焰、光环与朝向模式，正常结束则留在雕像链。[雕像物理](../../../raw/current/scripts/stategraphs/SGhound.lua#L173-L198)、[雕像及恢复](../../../raw/current/scripts/stategraphs/SGhound.lua#L830-L956)

## 常见陷阱与限制

- `caninterrupt` 只在实际读取它的入口生效。以普通攻击为例，SG 允许有此标签的状态接进 `doattack`，但 `Combat:CanAttack` 仍要求当前不忙或带 `hit`。因此从常规 AI 发起时还要过组件试攻门槛。[SG 条件](../../../raw/current/scripts/stategraphs/SGhound.lua#L41-L47)、[组件条件](../../../raw/current/scripts/components/combat.lua#L780-L795)
- 普通猎犬响应口哨时进入计数嚎叫。召唤要求嚎叫的 `FrameEvent(10)` 执行时保有 `spawnhounds` 标记，且世界有 `hounded`，当前核验到提供 `NumHoundsToSpawn` 的共享宿主为青年座狼。若青年座狼已进入 AI 召唤态，召唤事件执行前收到口哨只会将 `count` 设为 2。原有 `spawnhounds` 保留，召唤事件仍会尝试生成，动画结束优先按该标记回到 `idle`。成年座狼的口哨分支见 [[reference/stategraphs/SGwarg|座狼状态图]]。[执行与结束顺序](../../../raw/current/scripts/stategraphs/SGhound.lua#L640-L679)。具体招募门禁在 [[reference/prefabs/horns-and-whistles|幸运哨子]]。[口哨来源](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L35)、[召唤参数](../../../raw/current/scripts/stategraphs/SGhound.lua#L15-L19)、[召唤过程](../../../raw/current/scripts/stategraphs/SGhound.lua#L127-L143)、[青年座狼接线](../../../raw/current/scripts/prefabs/warglet.lua#L344-L347)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码核对了宿主和状态组、攻击、两条进食链、两栖移动、死亡与变异，以及特殊变体状态的主要事件和清理点。
- 未覆盖通用触电、击退算法的全部分支和其他宿主的完整 AI。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
