---
title: "虚影、大虚影与敌意虚影行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查虚影月狂档位、大虚影避敌与追击、两者找机体，以及敌意虚影闪现和近中远攻击优先级。"
aliases: [brightmare_gestaltbrain, brightmare_gestaltguardbrain, gestalt_guard_evolvedbrain, 虚影怎么索敌, 大虚影追击, 虚影找机体, 敌意虚影闪现]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/brightmare_gestaltbrain.lua, brains/brightmare_gestaltguardbrain.lua, brains/gestalt_guard_evolvedbrain.lua, brains/braincommon.lua, prefabs/gestalt.lua, prefabs/gestalt_guard.lua, prefabs/gestalt_guard_evolved.lua, prefabs/hats.lua, stategraphs/SGgestalt_guard_evolved.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚影、大虚影与敌意虚影行为树

## 快速判断

- [[reference/prefabs/gestalts|三种虚影]]分别装载 `brightmare_gestaltbrain`、`brightmare_gestaltguardbrain` 和 `gestalt_guard_evolvedbrain`。前两种行为树读各自的档位与目标，敌意虚影用自己的战斗目标、距离和闪现／攻击计时分支。找扑击出手和机体附身的帧见[[reference/stategraphs/SGgestalts|虚影状态图]]。[虚影加载](../../../../raw/current/scripts/prefabs/gestalt.lua#L19) [大虚影加载](../../../../raw/current/scripts/prefabs/gestalt_guard.lua#L14) [敌意虚影加载](../../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L23) [三树分支](../../../../raw/current/scripts/brains/brightmare_gestaltbrain.lua#L60-L103) [大虚影树](../../../../raw/current/scripts/brains/brightmare_gestaltguardbrain.lua#L51-L81) [敌意虚影树](../../../../raw/current/scripts/brains/gestalt_guard_evolvedbrain.lua#L20-L72)

## 虚影与大虚影的优先级

| 行为树 | 优先顺序 |
|---|---|
| `brightmare_gestaltbrain` | 不在跳跃态才跑选择。先迁移：允许迁移、不忙，且没有跟踪者或附近 18 内无合格玩家。其次从 5 范围避开暗影标签，逃避成功启动时清战斗目标。第 1 档近 3 避人；第 2 档先找机体，已有战斗目标时原地尝试出手至多 5 秒；第 3 档先找机体，再尝试追打（5 秒、基准最大追距 9）。第 2／3 档若前项落空且攻击冷却，从 6.1 开始躲玩家，停距 8；最后避开 `brightmare`（2／4）或游荡。[门禁、距离与顺序](../../../../raw/current/scripts/brains/brightmare_gestaltbrain.lua#L7-L103) [迁移距离](../../../../raw/current/scripts/tuning.lua#L3971) |
| `brightmare_gestaltguardbrain` | 不在跳跃态才跑选择。先从 10／12 距离避开织影者并清战斗目标，第 3 档可优先追敌 5 秒；再检测 3 范围的活玩家来迁移，这道迁移检测无需先过无 `busy` 门。其后找机体；第 2 档只面向可用且水平距离 `≤6` 的当前敌人；末位游荡。初始化只在缺少 `spawnpoint` 时记录自身位置，迁移点随后从当前点或相距至少 36 的出生点附近寻找。[查找范围与优先级](../../../../raw/current/scripts/brains/brightmare_gestaltguardbrain.lua#L8-L81) [迁移取点](../../../../raw/current/scripts/prefabs/gestalt_guard.lua#L28-L42) [面向距离](../../../../raw/current/scripts/tuning.lua#L4049-L4050) |

两者共享找机体子树。它在 10 范围选可见、带 `possessable_chassis` 且无 `NOCLICK` 的目标；若带 `linkeditem` 还须有有效主人对象。以 0.5／0.4 为靠近参数，等靠近行为让出优先级后再核缓存实体有效性和标签，同步派发 `possess_chassis`。状态图另有非忙门，附身请求可因此未入态。[共用选择和靠近](../../../../raw/current/scripts/brains/braincommon.lua#L620-L656)

## 敌意虚影的闪现与分距

1. **只在非忙时行动**。0.5 秒优先级树先读取有效战斗目标的距离并面向它，无目标就站定。戴冠播种任务在两只在册宠物均无标记且彼此水平距离严格小于 1.5 时，给先枚举的一只标记 `_should_teleport`。当前战斗目标有效且本体已标记时，先尝试贴近闪现，找不到点该函数也返回真，本轮无需再走规避分支。没标记才评估规避闪现：自上次成功找闪现点以来累计至少 3 次受击通知，且 10 秒规避计时空闲。[非忙与闪现优先级](../../../../raw/current/scripts/brains/gestalt_guard_evolvedbrain.lua#L20-L66) [拥挤标记](../../../../raw/current/scripts/prefabs/hats.lua#L3286-L3300) [命中计数与规避门](../../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L183-L245) [计时常数](../../../../raw/current/scripts/tuning.lua#L8809-L8811)
2. **分距可向下回退**。以前置判断得到的距离依次尝试 `<4` 近击、`<12` 中击、`<20` 远击。先过距离但动作失败（例如尚在冷却），同次评估可再试后项，三击均不能发起时还可尝试贴近闪现。各击具体对象和出手帧由状态图重读。[逐项尝试](../../../../raw/current/scripts/brains/gestalt_guard_evolvedbrain.lua#L48-L72) [攻击距离](../../../../raw/current/scripts/tuning.lua#L8813-L8828)
3. **闪现接受与真正入态**。在目标周围随机选半径 `4` 到不足 `12`，最多十轮找可走且无洞的点；找到就清受击计数并马上送闪现事件。这段函数即使没有找到点也返回真，所以本次会挡下后续攻击，若由规避分支发起仍开启冷却。完全没找到点会保留受击计数和强制标记；强制标记由离开隐藏态时清理。[探点、返回与计时](../../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L195-L250) [闪现标志清理](../../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L330-L353)

## 验证记录

- Steam build 26474873 同版核对三树的优先级、机体标签和定时门；未运行游戏实测附近实体、平台移动或网络下的行为重排。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/lunar-creatures-index|月灵与裂隙生物行为树]]。
