---
title: "可疑窥视者状态图（SGeyeofterror_mini）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查可疑窥视者的孵出、扑击、吞食、飞行标签和成尸的时序。"
aliases: ["SGeyeofterror_mini", "可疑窥视者状态图", "小眼球扑击帧", "可疑窥视者吃食帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/eyeofterror_mini.lua", "prefabs/eyeofterror_mini_projectile.lua", "stategraphs/SGeyeofterror_mini.lua", "stategraphs/commonstates.lua", "components/combat.lua", "actions.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 可疑窥视者状态图（SGeyeofterror_mini）

## 快速判断

[[reference/prefabs/eyeofterror_mini|可疑窥视者]]实装 `SGeyeofterror_mini`，内部图名 `eyeofterror_mini`，初态为通往空闲的 `init`。`EAT` 是本图唯一的缓冲映射；扑击通过通用 `doattack` 事件，[[reference/mechanisms/ai/eyeofterror_minibrain|行为树]]在图带 `charge` 时暂停前述选行动。 [装配](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L164-L168) · [动作与事件](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L3-L24) · [初态](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L279-L284) · [[reference/mechanisms/ai/eyeofterror_minibrain#优先级与食物条件|充能门]]

## 孵出、动作与落点

| 入口 | 时点和执行门 |
|---|---|
| `appear` | 地面蛋生成幼体后直接切该态，并另发落地信号。态的第 19 帧加飞行标签及发离地信号，第 43 帧播声，第 93 帧去 `busy`，正常动画结束回空闲。 [孵出](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L119-L127) · [飞行信号](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L30-L38) · [出场态](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L268-L281) |
| `doattack` | 通用事件通过活体与忙碌门后，进 `attack` 时**不传事件目标**。第 5 帧给前向速度 4，第 14 帧尝试攻击。普通事件路径读取此时的战斗目标；直接进态并传入有效目标时，该目标优先，入态缓存无效才回落当前敌。第 22 帧清电机覆盖，若提前离态也清理仍生效的覆盖。 [事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [扑击](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L120-L175) · [实际命中门](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `EAT` | 入态停步。第 22 帧提交缓冲并记录返回值，随后无论成败都发落地并撤飞行标签。第 84 帧恢复飞行，离态还会尝试清动作并恢复飞行。动画队列结束时才凭提交的成功值决定是否撤专注并挑衅。 [进食态](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L178-L226) · [通用吃食](../../../raw/current/scripts/actions.lua#L799-L810) |

- 扑击动画队列结束时，随机值严格小于 0.333 便和吃食成功的收尾一样调用 `FocusTarget(nil)` 并挑衅。该调用清专注引用并尝试清 Combat 目标，但实现仍加 `notaunt`，所以不能用是否存在该标签反推仍有锁定对象。 [攻击收尾](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L159-L168) · [进食收尾](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L209-L218) · [专注实现](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L22-L48) · [目标清除](../../../raw/current/scripts/components/combat.lua#L471-L480)

## 飞行状态和死后分支

- 睡眠前摇第 36 帧落地，醒来第 22 帧和离开醒态均恢复飞行。冻结用共用状态并接入降落、升起函数；击退第 14 帧降落、第 28 帧升起，离态也恢复飞行。 [睡醒、冻住与击退](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L230-L264) · [标签及信号](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L30-L38)
- 死亡入态撤碰撞并调 `DropDeathLoot`，第 31 帧降落。动画完且生命组件将其标为成尸时，才由共用处理器进入 `corpse`。 [死亡态](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L97-L117) · [存尸或落地](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [成尸转场](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)

## 验证记录

- Steam build 26474873 静态核对出场、扑击、进食与死亡的图态事件及关键帧。未运行游戏核对水面飞行和打断效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/boss-minions-index|首领随从状态图]]。
