---
title: "寄生暗影状态图（SGshadow_leech）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查寄生暗影出场、跳附第 11／12 帧、附着或甩飞、受击重现与死亡的实际状态。"
aliases: ["SGshadow_leech", "寄生暗影状态图", "寄生暗影附着帧", "寄生暗影受击重现"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadow_leech.lua", "prefabs/daywalker.lua", "stategraphs/SGshadow_leech.lua", "stategraphs/commonstates.lua", "entityscript.lua", "components/combat.lua", "components/health.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 寄生暗影状态图（SGshadow_leech）

## 快速判断

[[reference/prefabs/shadow_leech|寄生暗影]]实装 `SGshadow_leech`，图内名 `shadow_leech`，初态 `idle`。全局跳跃事件在非忙时进入前摇，不用缓冲攻击动作。宿主调用入场和甩飞，[[reference/mechanisms/ai/shadow_leechbrain|行为树]]负责近身跳跃请求。 [装配和入场](../../../raw/current/scripts/prefabs/shadow_leech.lua#L32-L48) [实际图](../../../raw/current/scripts/prefabs/shadow_leech.lua#L121-L127) · [全局事件](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L3-L25) · [图定义](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L400)

## 出场、跳跃和附着

- 先在 `spawn_delay` 隐藏、临时无敌，到期重新面向记录的宿主再进出场。出场第 35 帧撤临时无敌和不可攻击，播完回待机。移动用共用奔跑状态，起跑第 6 帧才调用 `RunForward`。 [延时和出场](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L39-L86) · [移动派发](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L3-L10) [跑步](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L381-L398) · [共用分派](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405)
- 前摇更新有效宿主的最后位置并转向，跳跃入态对有效实体缓存引用，按距离除以 11 帧时长、上限 16.5 设置前冲速度；无参数才按朝向默认跳 6。若宿主在前摇失效，传入的最后坐标仍非空，但跳跃代码只为无参数或有效实体初始化距离，因此这个坐标后备可在计算速度时报空值。 [前摇和参数](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L187-L221) · [跳跃速度](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L223-L247)
- 第 11 和 12 帧用入态缓存的实体查有效、是否提供 `AttachLeech` 及当时距离严格小于 1.8。宿主接收后立即切 `attached`，后续原跳跃帧不会再执行；否则第 15 帧撤不可攻击、恢复理智碰撞并把覆盖速度乘 0.35，播完进甩动收尾。跳跃中途离态也清覆盖速度并恢复碰撞。 [附着门](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L21-L25) [距离定义](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [时间线与离态](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L249-L278) · [接收后切态](../../../raw/current/scripts/prefabs/daywalker.lua#L261-L291)
- 附着关物理、卸脑、加 `notarget` 并保持循环声。离态停止跟随、还物理和脑、清标签和循环声，通知仍追踪的宿主忘记这个挂点。被宿主甩出走 `flung`，初速度覆盖参数 −10 乘力度，第 18 帧撤保护并恢复碰撞、降至 35%。未附上或甩出后的 `flail` 等三倍循环动画时长，再播尾段后回待机。 [附着与离态](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L314-L338) · [宿主清槽](../../../raw/current/scripts/prefabs/daywalker.lua#L358-L366) · [飞离](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L340-L378) · [回待机](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L281-L312)

## 受击、重现与死亡

- 通用战斗链先对本次伤害执行生命结算和死亡判定，其后才可能派 `attacked`。收到事件时仍活着、无不可攻击标志和临时无敌就转 `hit`，未另查忙碌。入态新增的临时无敌从这时起保护后续伤害，第 12 帧另加不可攻击。播完最多试四个位置，首个可通行点才用来传送。有宿主时按从宿主朝自身的方向左右各 45° 取角；没找到仍进入 `appear`，其第 17 帧解除临时无敌。死亡另进专用态，当场以自身坐标高度 1 掉物，再待动画移除。 [先扣血](../../../raw/current/scripts/components/combat.lua#L652-L686) [后发受击事件](../../../raw/current/scripts/components/combat.lua#L715-L719) · [无敌判断](../../../raw/current/scripts/components/health.lua#L486-L489) · [全局受击门](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L11-L19) · [受击位移与重现](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L89-L153) · [死亡结算](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L156-L184)

## 验证记录

Steam 26474873 静态核对附着实际门、脱离帧、受击与死亡。前摇失效反例来自该分支的 Lua 变量流，未触发游戏运行。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
