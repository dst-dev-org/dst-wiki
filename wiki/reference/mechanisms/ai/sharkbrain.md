---
title: "岩石大白鲨行为树（sharkbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: "mechanism"
summary: "查岩石大白鲨在船面与海面分别请求什么动作、何时拉开距离，以及两路食物候选如何接到潜食。"
aliases: ["sharkbrain", "岩石大白鲨行为树", "岩石大白鲨抢鱼", "岩石大白鲨追船"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shark.lua, brains/sharkbrain.lua, stategraphs/SGshark.lua, behaviours/runaway.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, entityscript.lua, actions.lua, stategraph.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 岩石大白鲨行为树（sharkbrain）

## 快速判断

[[reference/prefabs/shark|岩石大白鲨]]实装 `sharkbrain`，根的重评参数为 0.25 秒。处于 `jumping` 时整组让位。脚下有平台或有视觉地面，并且无 `getdistance` 时，脑请求 `dobite`。额外的跳船请求来自实体更新，实际攻击和落点见[[reference/stategraphs/SGshark|岩石大白鲨状态图]]。 [水陆门](../../../../raw/current/scripts/brains/sharkbrain.lua#L41-L63) [根优先级](../../../../raw/current/scripts/brains/sharkbrain.lua#L193-L223) [实体接管](../../../../raw/current/scripts/prefabs/shark.lua#L307-L326)

## 海面优先级

- 无当前平台且脚下无视觉地面时，先通用惊慌与电围栏避险，再查 `getdistance` 是否仍在。计时在时把当前战斗目标给撤离节点，选中须有效且严格近于 10，逃离成功条件是距离严格超过 20。然后尝试追敌，传入追击时间 100 秒，没有在该调用传固定放弃距离。 [执行顺序](../../../../raw/current/scripts/brains/sharkbrain.lua#L187-L221) [取目标和撤离](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L179) [追击入参](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) [放弃条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)
- 海面最后围最近的活玩家位置游荡，半径参数 40。朝当前方向 6 处若是视觉地面，就把随机选向再反转 180°。文件保留搜船和编队函数，但原根里的船锚牵引被注释，实际不执行。 [中心和方向](../../../../raw/current/scripts/brains/sharkbrain.lua#L36-L59) [搜船与编队函数](../../../../raw/current/scripts/brains/sharkbrain.lua#L126-L185) [实际根](../../../../raw/current/scripts/brains/sharkbrain.lua#L203-L215) [无锚游荡](../../../../raw/current/scripts/behaviours/wander.lua#L86-L103)

## 两路取食候选

- 先找 30 内可吃、无平台且不在视觉地面的对象，排除 `INLIMBO` 与 `outofreach`。找到的对象若已严格近于 6，这次直接不排走近。目标变化且有新对象时才写 `foodtoeat`，排 `EAT` 缓冲，并监视拾起、移除。换目标时传给清理函数的旧食物源为空，注销默认查鲨鱼自己，旧监听可以残留并在触发时清掉届时的食物缓存。 [候选及监听](../../../../raw/current/scripts/brains/sharkbrain.lua#L65-L102) [监听来源](../../../../raw/current/scripts/entityscript.lua#L1214-L1228) [注销来源](../../../../raw/current/scripts/entityscript.lua#L1249-L1264)
- 前项让位且没有 `gobble_cooldown` 时，第二路从 15 内找 `oceanfish`。该筛选回调查的是**鲨鱼自己的坐标**是否海面，动作校验再排已被持有的鱼。走、跑更新都会调本体的 `testfooddist`：缺 `foodtoeat` 时，从有效缓冲目标为海鱼的动作补缓存并尝试起 2 至不足 17 秒冷却；缓存有效且严格近于 6 才即时派 `dive_eat`。图没有普通 `EAT` 动作映射，未被捕获的普通缓冲到结算不会自行变成潜食。 [另一路](../../../../raw/current/scripts/brains/sharkbrain.lua#L104-L124) [走跑检查](../../../../raw/current/scripts/stategraphs/SGshark.lua#L582-L617) [缓存门禁](../../../../raw/current/scripts/prefabs/shark.lua#L121-L142) [EAT 类型](../../../../raw/current/scripts/actions.lua#L365) [图返回](../../../../raw/current/scripts/stategraphs/SGshark.lua#L672-L680) [动作缺口处理](../../../../raw/current/scripts/entityscript.lua#L1657-L1683) [图分派](../../../../raw/current/scripts/stategraph.lua#L430-L460)

## 验证记录

- Steam build 26474873 静态核对水陆分支、拉距、追击、游荡和取食实际派发。未运行游戏，未回放拾起与潜食同时发生的情况。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物 AI 与行为树]]。
