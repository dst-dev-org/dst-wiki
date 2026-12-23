---
title: "眼球草状态图（SGeyeplant）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查眼球草补生出土、咬击与采集的第 14 帧、入库宰杀和死亡动画。"
aliases: ["SGeyeplant", "眼球草状态图", "眼球草咬击帧", "眼球草收取帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/eyeplant.lua", "stategraphs/SGeyeplant.lua", "stategraphs/commonstates.lua", "components/minionspawner.lua", "components/combat.lua", "components/health.lua", "components/inventory.lua", "behaviours/controlminions.lua", "actions.lua", "bufferedaction.lua", "entityscript.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 眼球草状态图（SGeyeplant）

## 快速判断

[[reference/prefabs/eyeplant|眼球草]]主模拟挂 `SGeyeplant`，图内名 `eyeplant`，初态 `idle`。食人花生成器另送新仆从进忙碌的 `spawn`，出土动画完再回空闲。 [挂载](../../../raw/current/scripts/prefabs/eyeplant.lua#L133-L140) · [图定义](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L243) · [生成器切态](../../../raw/current/scripts/components/minionspawner.lua#L309-L323) · [出土](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L33-L49)

## 自主咬击与中断

- `newcombattarget` 可直接切 `attack`，只查活体、非 `attack`、非 `hit`，其他忙碌态也可能被切出。外来 `doattack` 走共用攻击事件，另有忙碌门禁，受击态且未电击时可例外。 [新目标门禁](../../../raw/current/scripts/prefabs/eyeplant.lua#L45-L49) · [通用攻击入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363)
- `attack` 入态按当前目标转向，不缓存目标，也没有 `StartAttack` 调用。第 14 帧无参 `DoAttack()`，使用执行时的战斗目标，命中门禁仍可使这次咬击落空。动画队列结束时若有目标且距离平方不超过 `CalcAttackRangeSq`（含目标碰撞半径），直接重复 `attack`；否则转 `alert`，在该警戒态收到失敌事件才回空闲。 [咬击与续接](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L108-L138) · [警戒](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L75-L91) · [范围计算](../../../raw/current/scripts/components/combat.lua#L1014-L1035) · [目标与尝试命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- 活体受击先试电击，未切出且不带攻击标签时转 `hit`。受击动画结束直接切咬击，包括届时没有目标的情况。死亡态播缩回、卸碰撞，不在图内主动发放战利品。普通死亡清理由生命组件排侵蚀任务。 [受击门禁](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L18-L28) · [受击与死亡态](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L93-L106) · [缩回](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L140-L150) · [生命清理](../../../raw/current/scripts/components/health.lua#L584-L610)

## 受命采集与入库宰杀

| 入口 | 状态与实际执行 |
|---|---|
| `HARVEST`、`PICK`、`PICKUP` | 花的 `ControlMinions` 交缓冲动作，映射到 `eat_enter`。咬击态无 `busy`，也可接收。入态停步并播咬击，第 14 帧直接读取 `GetBufferedAction().target`。实体和移动组件的动作缓冲都为空时，这处会先因访问 `nil` 报错。动作还在且有目标时，先发 `ontrapped`，再尝试结算。动作执行仍要验证目标和物件原主人，发事件不保证收取成功。切出状态也可能错过该帧。 [花端派发](../../../raw/current/scripts/behaviours/controlminions.lua#L84-L112) · [动作映射](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L3-L9) · [咬击状态标签](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L108-L110) · [采集帧](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L152-L176) · [缓冲清理](../../../raw/current/scripts/entityscript.lua#L1596-L1603) · [取两处缓冲](../../../raw/current/scripts/entityscript.lua#L1722-L1724) · [缓冲校验](../../../raw/current/scripts/bufferedaction.lua#L22-L46) |
| `MURDER` | 收到带生命组件的库存对象就排零延时动作。换持有者会挡下缓冲动作；通过启动检查则转 `action`，入态执行。通用 `MURDER` 尝试从原持有者取出对象，依次推宰杀和击杀事件。有战利品组件时，按对象堆叠数逐次生成战利品并调用 `GiveItem`，最后移除对象。`GiveItem` 未必进普通库存槽，物品也可进活动手持槽或掉在地上。 [收到库存](../../../raw/current/scripts/prefabs/eyeplant.lua#L51-L57) · [动作映射](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L3-L9) · [立即执行态](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L62-L73) · [启动与持有者校验](../../../raw/current/scripts/bufferedaction.lua#L22-L50) · [启动路径](../../../raw/current/scripts/entityscript.lua#L1652-L1685) · [入态分派](../../../raw/current/scripts/stategraph.lua#L430-L458) · [宰杀结算](../../../raw/current/scripts/actions.lua#L3167-L3207) · [装不下时](../../../raw/current/scripts/components/inventory.lua#L1171-L1216) |

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
