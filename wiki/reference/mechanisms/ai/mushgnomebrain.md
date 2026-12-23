---
title: "蘑菇地精行为树（mushgnomebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查蘑菇地精何时原地喷发、何时逃离交战目标，以及普通游荡。"
aliases: [mushgnomebrain, 蘑菇地精行为树, 蘑菇地精逃跑, 蘑菇地精反击]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mushgnome.lua, brains/mushgnomebrain.lua, behaviours/standandattack.lua, behaviours/runaway.lua, behaviours/wander.lua, components/combat.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇地精行为树（mushgnomebrain）

## 快速判断

[[reference/prefabs/mushgnome|蘑菇地精]]的根重评参数为 1 秒。有战斗目标且不在攻击冷却时，先尝试立定攻击，再试普通与电围栏惊慌、逃离交战目标和普通游荡。喷发帧见[[reference/stategraphs/SGmushgnome|蘑菇地精状态图]]。[实际挂载](../../../../raw/current/scripts/prefabs/mushgnome.lua#L203-L205)、[优先顺序](../../../../raw/current/scripts/brains/mushgnomebrain.lua#L29-L41)

## 反击、逃离和游荡

- 受击回调尝试把攻击者设为战斗目标。立定攻击节点没有重新选目标的回调，先验证现有目标，再停步、在可转向时面向目标并调用 `TryAttack`。普通攻击请求还受目标有效性、冷却、状态和距离约束，攻击距离字段为 15，范围计算含目标物理半径。若仍在节点内而耗时严格超过 7 秒，会清战斗目标并失败。[受击](../../../../raw/current/scripts/prefabs/mushgnome.lua#L82-L84)、[设置目标门禁](../../../../raw/current/scripts/components/combat.lua#L471-L494)、[攻击距离](../../../../raw/current/scripts/prefabs/mushgnome.lua#L167-L174)、[无重选和期限](../../../../raw/current/scripts/brains/mushgnomebrain.lua#L29-L39)、[立定结算](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L76)、[请求与距离](../../../../raw/current/scripts/components/combat.lua#L780-L794)、[含目标半径](../../../../raw/current/scripts/components/combat.lua#L1014-L1025)
- 逃离节点搜索半径参数是 5。候选须可见、带战斗标签、未被排除，并且是地精的现有目标或正在以地精为战斗目标。距威胁严格超过 10 时结束。其后是未绑定家点的 `Wander`，从当前位置择方向。[交战关系和标签](../../../../raw/current/scripts/brains/mushgnomebrain.lua#L10-L26)、[逃离顺序和距离](../../../../raw/current/scripts/brains/mushgnomebrain.lua#L33-L39)、[可见筛选](../../../../raw/current/scripts/simutil.lua#L31-L42)、[逃离执行](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179)、[普通游荡](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
