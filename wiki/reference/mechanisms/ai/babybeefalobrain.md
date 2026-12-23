---
title: "小皮弗娄牛行为树（babybeefalobrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查小皮弗娄牛如何避开角色、何时跟随成牛，以及异平台或无领袖时怎样回退到游荡。"
aliases: ["babybeefalobrain", "小皮弗娄牛行为树", "幼牛跟随", "幼牛避人"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/babybeefalobrain.lua", "prefabs/babybeefalo.lua", "behaviours/follow.lua", "behaviours/wander.lua", "components/herd.lua", "components/knownlocations.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小皮弗娄牛行为树（babybeefalobrain）

## 快速判断

[[reference/prefabs/babybeefalo|小皮弗娄牛]]使用独立 `babybeefalobrain`，根每 0.25 秒重评，从普通惊慌、电围栏惊慌、躲避角色、跟随、群边游荡按序选择。受击设目标的实体回调和[[reference/stategraphs/SGBeefalo|共享状态图]]独立工作。 [挂载与受击](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L187-L195) · [根](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L25-L41)

## 躲避与跟随

- 躲避匹配 `character`，半径参数 5/10。条件名写成 `NonMountedPlayer`，实际条件会接受没有骑手组件、没有坐骑，或坐骑无 `beefalo` 标签的角色。骑在牛上的角色自然被这条筛选排除，无牛坐骑的非玩家角色也可以被选中。 [避敌参数与筛选](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L12-L19) · [节点](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L29-L36)
- 先前由实体延时认领的领袖，只有与幼牛的平台引用相同才会传给 `Follow`。两者都没有平台时也相等。跟随距离参数 2/3/8，初次判断站在最小和最大距离之间时节点也可能失败。无候选或跟随未接管时，幼牛转入游荡。出生时位置表为空，入群登记会写 `herd`。记录存在时，游荡用该点判断是否超过 8 单位并需要往回走。缺少该记录时，从当前位置选方向，照常游荡。 [认领函数](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L42-L55) · [候选平台与游荡](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L31-L37) · [距离参数](../../../../raw/current/scripts/brains/babybeefalobrain.lua#L7-L10) · [跟随行为](../../../../raw/current/scripts/behaviours/follow.lua#L82-L117) · [位置组件](../../../../raw/current/scripts/prefabs/babybeefalo.lua#L160-L162) · [空位置表](../../../../raw/current/scripts/components/knownlocations.lua#L1-L4) · [读取位置](../../../../raw/current/scripts/components/knownlocations.lua#L71-L73) · [入群写位置](../../../../raw/current/scripts/components/herd.lua#L101-L116) · [游荡半径](../../../../raw/current/scripts/behaviours/wander.lua#L86-L102) · [游荡选方向](../../../../raw/current/scripts/behaviours/wander.lua#L110-L129)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
