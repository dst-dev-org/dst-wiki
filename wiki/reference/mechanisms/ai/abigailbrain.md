---
title: "阿比盖尔行为树（abigailbrain）"
created: "2026-11-22"
updated: "2026-11-22"
type: mechanism
summary: "查阿比盖尔何时优先撤离、作祟、防御或主动追击，以及月灵战斗冷却期间的退避和闲置分支。"
aliases: ["abigailbrain", "阿比盖尔行为树", "阿比盖尔索敌", "阿比盖尔作祟"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:26474873"
sources: ["brains/abigailbrain.lua", "prefabs/abigail.lua", "stategraphs/SGabigail.lua", "tuning.lua", "behaviours/doaction.lua", "actions.lua", "components/combat.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔行为树（abigailbrain）

## 快速判断

[[reference/prefabs/abigail|阿比盖尔]]主模拟挂载该行为树。根优先检查俯冲保护、跳舞、观战、透明撤离、待作祟，再分到防御和主动模式。攻击帧和动作提交见[[reference/stategraphs/SGabigail|状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/abigail.lua#L950-L956) · [根优先级](../../../../raw/current/scripts/brains/abigailbrain.lua#L252-L269)

## 撤离与作祟

- 透明期间优先接近温蒂，已经足够接近则站立，普通追击在该分支之后。撤离事件清战斗目标，透明标记到期后才撤。 [透明分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L258-L263) · [撤离与还原](../../../../raw/current/scripts/prefabs/abigail.lua#L466-L484) · [计时还原](../../../../raw/current/scripts/prefabs/abigail.lua#L41-L57)
- 有待作祟目标时构造 `HAUNT` 缓冲动作，其有效性检查要求目标引用存在且未处于 limbo。`haunt_pre` 第 15 帧提交时才查目标有无 `hauntable` 等。成功或失败回调和目标移除都能清目标。等待动作的行为节点超时只将节点置为失败，未调用这组清理回调。 [候选和回调](../../../../raw/current/scripts/brains/abigailbrain.lua#L29-L38) · [行动节点](../../../../raw/current/scripts/brains/abigailbrain.lua#L193-L195) · [节点超时](../../../../raw/current/scripts/behaviours/doaction.lua#L45-L56) · [实体清理](../../../../raw/current/scripts/prefabs/abigail.lua#L847-L852) · [提交帧](../../../../raw/current/scripts/stategraphs/SGabigail.lua#L1135-L1157) · [动作门禁](../../../../raw/current/scripts/actions.lua#L3153-L3164)

## 防御与主动模式

| 分支 | 继续战斗的条件与闲置行为 |
|---|---|
| 防御 | 有当前目标且光环筛选失败时放弃目标。通过这关但超出防御范围时，只有仍有温蒂链接和当前目标才调用放弃。 [战斗条件](../../../../raw/current/scripts/brains/abigailbrain.lua#L124-L138) · [防御范围](../../../../raw/current/scripts/prefabs/abigail.lua#L99-L105) · [距离参数](../../../../raw/current/scripts/tuning.lua#L4821-L4829) · [防御分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L209-L228) |
| 主动 | 当前目标仍需过光环目标筛选，并受与温蒂最大距离约束。追击之后才处理看向交易者、受照护闲逛、与玩伴互动和跟随。 [战斗条件](../../../../raw/current/scripts/brains/abigailbrain.lua#L140-L158) · [主动分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L232-L249) |

两种模式都把退避放在追击之前。进入退避分支需处于月灵形态、已有战斗目标、且阿比盖尔自身的 `combat:InCooldown()` 为真。温蒂的月灵冲锋指令有自己的 `do_ghost_attackat` 冷却。 [防御退避](../../../../raw/current/scripts/brains/abigailbrain.lua#L209-L216) · [主动退避](../../../../raw/current/scripts/brains/abigailbrain.lua#L231-L236) · [战斗冷却](../../../../raw/current/scripts/components/combat.lua#L128-L130) · [主人指令冷却](../../../../raw/current/scripts/prefabs/abigail.lua#L550-L555)

## 导航

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
