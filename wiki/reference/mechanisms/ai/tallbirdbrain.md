---
title: 高脚鸟成长家族行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查小鸟和小高脚鸟何时觅食、追击与跟随，以及成年高脚鸟如何在追击、护巢、夜间回巢、产蛋和建巢间选择。
aliases: [smallbirdbrain, tallbirdbrain, 高脚鸟行为树, 小鸟怎么跟随, 小高脚鸟为什么啄主人, 高脚鸟怎么回巢, 高脚鸟产蛋]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/smallbirdbrain.lua, brains/tallbirdbrain.lua, prefabs/smallbird.lua, prefabs/tallbird.lua, components/childspawner.lua, components/homeseeker.lua, components/knownlocations.lua, stategraphs/SGsmallbird.lua, stategraphs/SGtallbird.lua, behaviours/chaseandattack.lua, behaviours/standstill.lua, behaviours/follow.lua, behaviourtree.lua, entityscript.lua, brain.lua, simutil.lua, actions.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 高脚鸟成长家族行为树

## 快速判断

- `smallbirdbrain` 同管小鸟和小高脚鸟，先处理危险、交易面向及饥荒觅食，再考虑战斗和一般觅食。领袖选择由小鸟的空闲状态起任务，选到后行为树才消费跟随关系。 [挂载](../../../../raw/current/scripts/prefabs/smallbird.lua#L308-L340)、[领袖读取与优先级](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L25-L40)、[优先树](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L94-L140)、[认领袖入口](../../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L36-L89)
- `tallbirdbrain` 只管成年高脚鸟。威胁靠近巢和天黑分别进护巢步行和回巢动作，补蛋和筑巢各有独立选项。[挂载](../../../../raw/current/scripts/prefabs/tallbird.lua#L240-L252)、[优先树](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L62-L88)
- 成长、喂食与解除跟随的条件见[[reference/prefabs/tallbird|高脚鸟成长家族]]。看提议的动作何时真正执行见[[reference/stategraphs/SGtallbird|状态图]]。

## 关键流程

### 幼年与青年阶段

根优先节点以 0.25 秒为重评周期。惊慌与电围栏惊慌在前，之后可面向正在尝试交易的领袖，找面向目标时要求 `companion`。后续按下表顺序访问。 [根优先级](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L94-L140)、[交易对象](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L65-L76)、[优先节点重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L636)

| 优先分支 | 条件与候选 |
|---|---|
| 饥荒觅食 | 饥饿见底且能看到食物时，并行评估等待与站定／跟随，等待参数在 0 至不足 0.5 秒之间。并行节点成功才会重新找食并尝试提 `EAT`。站定和跟随都失败时，并行节点立即失败，本轮跳过重新找食。找食范围 15，跳过 `INLIMBO`、`outofreach`，要该实体能吃且目标在有效地面。 [饥荒与觅食](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L16-L17)、[食品谓词](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L29-L63)、[觅食支路](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L100-L111)、[并行门禁](../../../../raw/current/scripts/behaviourtree.lua#L661-L695)、[串行推进](../../../../raw/current/scripts/behaviourtree.lua#L319-L336)、[可见判定](../../../../raw/current/scripts/simutil.lua#L31-L42) |
| 战斗、避人 | 已有战斗目标时先短等，再用时限参数 `SpringCombatMod(10)` 追击。节点的攻击或未命中事件会重置内部追击计时。其后只让无领袖且无 `companion` 标签的个体执行避人，进入与退出的距离参数为 4 和 6。 [根分支](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L112-L117)、[参数](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L12-L23)、[避人条件](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L78-L80)、[计时重置](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) |
| 普通觅食、跟随 | 饥饿比例严格低于 75% 且见到食物时考虑一般觅食。并行等待参数为 1 至不足 3 秒，仍须并行成功才重新找食。兜底先按 `ShouldStandStill` 判断站定，再跟随或散步。因饥荒站定仅小鸟可用，且要求无领袖或领袖无 `tallbird` 标签。跟随参数为 2、5.5、9；无领袖或启动检查中领袖距鸟在 2 至 9 之间且未被跟随助手判为异平台时，跟随节点会失败。兜底游荡以领袖位置为可用中心。 [饥饿与站定门禁](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L8-L40)、[根分支](../../../../raw/current/scripts/brains/smallbirdbrain.lua#L118-L140)、[站定返回](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L19)、[跟随返回](../../../../raw/current/scripts/behaviours/follow.lua#L75-L117) |

小鸟工厂只装保留目标回调，受击可建议目标，并把攻击者分享给附近最多 5 只有 `smallbird` 标签且活着的个体。小高脚鸟额外每 3 秒尝试索敌，要求候选有 `player` 或 `monster` 标签、`CanTarget` 成立且候选不在光中。有领袖时怪物或饥荒状态下的自己领袖可被挑中；无领袖分支虽判 `tallbird`，也仍须先过外层的 `player`／`monster`。保留目标的回调反而要求目标在光中。青年新目标是自己的领袖时进入弱啄击，其他新目标恢复默认，受到领袖或玩家攻击也会切回默认参数。 [回调挂载](../../../../raw/current/scripts/prefabs/smallbird.lua#L413-L418)、[青年挂载](../../../../raw/current/scripts/prefabs/smallbird.lua#L480-L486)、[索敌与还击](../../../../raw/current/scripts/prefabs/smallbird.lua#L134-L203)

### 成年阶段

根优先节点周期 1 秒，先两类惊慌，再 `ChaseAndAttack`（时限参数 `SpringCombatMod(20)`）。选不到更高分支时按护巢步行、非白天回巢、补蛋、建巢、游荡顺序访问。可用家巢是 `homeseeker:HasHome()` 认可的巢，燃烧中的巢不满足这项判据。 [根](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L62-L88)、[追击时限](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L6-L11)、[家巢有效性](../../../../raw/current/scripts/components/homeseeker.lua#L14-L16)、[春季倍率](../../../../raw/current/scripts/simutil.lua#L560-L562)

| 分支 | 具体判断 |
|---|---|
| 护巢／回巢 | 有有效家巢，找到巢周 6 单位内的可见 `character` 或 `animal` 且无 `tallbird`、`notarget` 标签时，提 `WALKTO` 靠近巢。若非白天且有家巢，提 `GOHOME`；含黄昏，因此早于成鸟自主睡眠所查的夜晚。两种动作都把巢传作目标，默认归巢入态会请求就地睡。 [动作与威胁筛选](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L8-L51)、[根分支](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L67-L76)、[自主睡眠](../../../../raw/current/scripts/prefabs/tallbird.lua#L74-L80)、[到巢执行](../../../../raw/current/scripts/stategraphs/SGtallbird.lua#L329-L344) |
| 产蛋 | 有有效家巢及 `readytolay` 时才提 `LAYEGG`，巢是否仍空留给动作提交时重查。脚本的 `IsNestEmpty` 和 `KeepFaceTargetFn` 未接到当前根。 [候选及未用的两个判断](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L28-L52)、[根接线](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L62-L80)、[动作门禁](../../../../raw/current/scripts/actions.lua#L2904-L2908) |
| 筑巢／游荡 | 没有 `homeseeker`、工厂允许筑巢且非忙才推 `makenewnest`，提交时重查地形、周边和 combat。兜底游荡半径为 16，读取当前 `knownlocations.home`。行为树启动的初始化写入鸟当时的坐标，巢的 `childspawner:TakeOwnership` 会写入巢坐标并绑定 `homeseeker.home` 巢实体，两处坐标写入都允许覆盖。护巢与产蛋读巢实体。 [建巢候选](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L54-L56)、[发布、游荡及初始化](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L76-L88)、[半径](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L6-L8)、[设置与启用行为树](../../../../raw/current/scripts/entityscript.lua#L1129-L1142)、[唤醒启用](../../../../raw/current/scripts/entityscript.lua#L1160-L1172)、[启动初始化回调](../../../../raw/current/scripts/brain.lua#L206-L218)、[筑巢实现](../../../../raw/current/scripts/prefabs/tallbird.lua#L124-L144)、[巢接管](../../../../raw/current/scripts/components/childspawner.lua#L457-L475)、[刷鸟后接管](../../../../raw/current/scripts/components/childspawner.lua#L623-L627)、[位置覆盖规则](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) |

成人的主动索敌在 combat 里每 3 秒提议，通常先搜巢边 12、再搜身边 8 的猪人、最后在相同 8 内查角色与怪物，随春季放大。巢周分支同时接受动物。成鸟持有巢引用时按成鸟至巢的距离保留目标；无巢引用时这个自定义回调不设离巢半径。护巢步行节点的 6 单位威胁检测另有独立筛选。 [回调接线](../../../../raw/current/scripts/prefabs/tallbird.lua#L207-L215)、[目标与保留](../../../../raw/current/scripts/prefabs/tallbird.lua#L19-L72)、[半径数值](../../../../raw/current/scripts/tuning.lua#L1215-L1221)、[近巢威胁](../../../../raw/current/scripts/brains/tallbirdbrain.lua#L42-L46)

## 验证记录

- 源码审阅：Steam build 26474873 的两棵树接线、幼年觅食与跟随、青年索敌、成年护巢、回巢与产蛋候选。
- 未覆盖：寻路在船、洞穴照明及世界生成地形中的实测表现、所有公用节点的细节。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
