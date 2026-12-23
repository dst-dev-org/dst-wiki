---
title: "阿比盖尔状态图（SGabigail）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查阿比盖尔何时完成召唤和收回、冲锋判伤与中断清理，以及恐吓和作祟在何帧尝试执行。"
aliases: ["SGabigail", "阿比盖尔状态图", "阿比盖尔冲锋帧", "阿比盖尔恐吓帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGabigail.lua", "prefabs/abigail.lua", "components/ghostlybond.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔状态图（SGabigail）

## 快速判断

[[reference/prefabs/abigail|阿比盖尔]]在主模拟挂载 `SGabigail`，给图的 `OnStart` 接上 `DoAppear`。追随和接近目标由[[reference/mechanisms/ai/abigailbrain|行为树]]选择。 [安装](../../../raw/current/scripts/prefabs/abigail.lua#L952-L959) · [启动处理](../../../raw/current/scripts/prefabs/abigail.lua#L326-L328)

## 召唤与消散

| 状态 | 完成点与退出效果 |
|---|---|
| `appear` | 入态播放出现动画，有生命组件时设无敌，并刷新治疗药剂状态。动画完成转空闲。离态撤无敌、必要时恢复普通形态光环，仍有温蒂链接时通知纽带 `SummonComplete`。 [出现](../../../raw/current/scripts/stategraphs/SGabigail.lua#L320-L347) · [治疗药剂刷新](../../../raw/current/scripts/prefabs/abigail.lua#L747-L781) |
| `dissipate` → `dissipated` | 消散入态停止物理运动、停光环并设无敌。动画结束，有链接且主人有纽带时进 `dissipated`，否则移除自身。`dissipated` 入态完成收回，死幽灵随后设当前生命为 1。 [消散及收回](../../../raw/current/scripts/stategraphs/SGabigail.lua#L380-L424) · [纽带收回完成](../../../raw/current/scripts/components/ghostlybond.lua#L214-L226) |

## 普通冲锋与月灵分流

- 普通冲锋入 `abigail_attack_start`，按入态点的距离算冲刺时间。第 10 帧建立受击时间表和冲锋效果。更新期在光环半径内检查目标有效、阿比盖尔与温蒂的盟友及光环硬门禁。冲锋用 `auratest(target, true)`，放开普通防御的护主距离和通常依靠交战关系或怪物、猎物标签的门禁。每次尝试伤害前把该目标的再命中计时设为 0.5 秒。还需等待时，只给本次扫描仍合格的目标扣 `dt`。目标离开扫描范围或暂时不合格时，原计时保留。 [起步](../../../raw/current/scripts/stategraphs/SGabigail.lua#L615-L681) · [逐目标结算](../../../raw/current/scripts/stategraphs/SGabigail.lua#L76-L116) · [普通与主动伤害门禁](../../../raw/current/scripts/prefabs/abigail.lua#L240-L281) · [工厂接线](../../../raw/current/scripts/prefabs/abigail.lua#L857-L870) · [再命中间隔](../../../raw/current/scripts/tuning.lua#L8636)
- 顺利进入 `abigail_attack_loop` 后，由超时转入 `abigail_attack_end`。起步提前退出、循环退出，以及收尾退出各有清理。循环离态撤冲刺物理和效果，未进入收尾时还恢复普通光环。 [起步离态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L666-L681) · [循环与收尾](../../../raw/current/scripts/stategraphs/SGabigail.lua#L685-L763)
- 月灵的战斗事件在存活且不忙时转入 `gestalt_attack`；冲锋指令也可直接下发月灵攻击并更新对应技能冷却。 [战斗事件](../../../raw/current/scripts/stategraphs/SGabigail.lua#L64-L72) · [形态分派](../../../raw/current/scripts/prefabs/abigail.lua#L529-L560)

## 恐吓和作祟

| 状态 | 执行点 |
|---|---|
| `scare` | 第 15 帧发送 `do_ghost_scare` 并生成特效。在此前离态时，恐吓判定帧没有执行。 [状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L809-L835) · [目标检查](../../../raw/current/scripts/prefabs/abigail.lua#L506-L527) |
| `haunt_pre` → `haunt` | `haunt_pre` 第 15 帧提交缓冲动作，动作层仍会查目标有效、场景、可作祟组件、持有状态与标签。前摇动画结束进入 `haunt`，其动画完成才回空闲。 [动作入图](../../../raw/current/scripts/stategraphs/SGabigail.lua#L1135-L1173) · [作祟动作](../../../raw/current/scripts/actions.lua#L3154-L3165) |

## 导航

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
