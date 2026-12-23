---
title: "阿比盖尔行为树（abigailbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查阿比盖尔何时优先撤离、作祟、防御或主动追击，以及月灵战斗冷却期间的退避和闲置分支。"
aliases: ["abigailbrain", "阿比盖尔行为树", "阿比盖尔索敌", "阿比盖尔作祟"]
tags: [mechanism, ai, creature]
dst_build: "steam-buildid:27519578"
sources: ["brains/abigailbrain.lua", "prefabs/abigail.lua", "stategraphs/SGabigail.lua", "tuning.lua", "behaviours/doaction.lua", "actions.lua", "components/combat.lua", "prefabs/wendy.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔行为树（abigailbrain）

## 快速判断

[[reference/prefabs/abigail|阿比盖尔]]主模拟挂载该行为树。根优先检查俯冲保护、跳舞、观战、透明撤离、待作祟，再分到防御和主动模式。攻击帧和动作提交见[[reference/stategraphs/SGabigail|状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/abigail.lua#L952-L959) · [根优先级](../../../../raw/current/scripts/brains/abigailbrain.lua#L252-L269)

## 撤离与作祟

- 透明期间优先接近温蒂，已经足够接近则站立，普通追击在该分支之后。撤离清战斗目标，计时到期直接调用局部函数 `UndoTransparency`。温蒂召回时若仍有任务句柄，会先调 `abigail:UndoTransparency(true)`，再取消任务并清空句柄。两条路径都撤掉加速、`notarget` 和透明标记。只有存活且非召回时才进 `escape_end`，其中非月灵形态才重开光环。 [透明分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L258-L263) · [撤离与还原](../../../../raw/current/scripts/prefabs/abigail.lua#L468-L486) · [计时还原](../../../../raw/current/scripts/prefabs/abigail.lua#L41-L59) · [温蒂召回](../../../../raw/current/scripts/prefabs/wendy.lua#L216-L233)
- 主模拟写 `fade_toggle`，非专服端监听 `fade_toggledirty` 处理淡化。远端在安装行为树和 `UndoTransparency` 方法前返回。 [分端](../../../../raw/current/scripts/prefabs/abigail.lua#L826-L837) · [淡化回调](../../../../raw/current/scripts/prefabs/abigail.lua#L738-L745)
- 有待作祟目标时构造 `HAUNT` 缓冲动作，其有效性检查要求目标引用存在且未处于 limbo。`haunt_pre` 第 15 帧提交时才查目标有无 `hauntable` 等。通过动作门禁后，先给操作者发 `haunt`，再调目标的 `DoHaunt`，动作返回成功不取决于目标反应。动作的成功或失败回调和目标移除都能清目标。等待动作的行为节点超时只将节点置为失败，未调用这组清理回调。 [候选和回调](../../../../raw/current/scripts/brains/abigailbrain.lua#L29-L38) · [行动节点](../../../../raw/current/scripts/brains/abigailbrain.lua#L193-L195) · [节点超时](../../../../raw/current/scripts/behaviours/doaction.lua#L45-L56) · [实体清理](../../../../raw/current/scripts/prefabs/abigail.lua#L849-L854) · [提交帧](../../../../raw/current/scripts/stategraphs/SGabigail.lua#L1135-L1157) · [动作门禁](../../../../raw/current/scripts/actions.lua#L3154-L3165)

## 防御与主动模式

| 分支 | 继续战斗的条件与闲置行为 |
|---|---|
| 防御 | 有当前目标且光环筛选失败时放弃目标。通过这关但超出防御范围时，只有仍有温蒂链接和当前目标才调用放弃。 [战斗条件](../../../../raw/current/scripts/brains/abigailbrain.lua#L124-L138) · [防御范围](../../../../raw/current/scripts/prefabs/abigail.lua#L101-L107) · [距离参数](../../../../raw/current/scripts/tuning.lua#L4839-L4847) · [防御分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L209-L228) |
| 主动 | 当前目标仍需过光环目标筛选，并受与温蒂最大距离约束。追击之后才处理看向交易者、受照护闲逛、与玩伴互动和跟随。 [战斗条件](../../../../raw/current/scripts/brains/abigailbrain.lua#L140-L158) · [主动分支](../../../../raw/current/scripts/brains/abigailbrain.lua#L232-L249) |

两种模式都把退避放在追击之前。进入退避分支需处于月灵形态、已有战斗目标、且阿比盖尔自身的 `combat:InCooldown()` 为真。温蒂的月灵冲锋指令有自己的 `do_ghost_attackat` 冷却。 [防御退避](../../../../raw/current/scripts/brains/abigailbrain.lua#L209-L216) · [主动退避](../../../../raw/current/scripts/brains/abigailbrain.lua#L231-L236) · [战斗冷却](../../../../raw/current/scripts/components/combat.lua#L126-L128) · [主人指令冷却](../../../../raw/current/scripts/prefabs/abigail.lua#L552-L557)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。撤离计时直调局部函数，温蒂召回有任务时先经实例方法退透明再取消。死亡或召回都跳过收尾态与光环恢复，作祟提交仍与目标反应分开。仅静态核对，未实机测试。
- 静态核对主模拟的行为优先级、两种模式的退避条件、作祟回调与撤离计时。另核对温蒂召回和非专服端的淡化监听。
- 未运行游戏，未测撤离中召回的画面、联机延迟或不同目标的作祟效果。

## 导航

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
