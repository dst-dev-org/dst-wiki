---
title: "水獭掠夺者行为树（otterbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查水獭逃险、偷食、回窝储物和捕鱼的优先级，以及不同候选和提交冷却的门禁。"
aliases: ["otterbrain", "水獭行为树", "水獭偷食", "水獭偷箱子", "水獭为什么不回窝"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/otter.lua", "brains/otterbrain.lua", "components/inventory.lua", "components/thief.lua", "components/timer.lua", "bufferedaction.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 水獭掠夺者行为树（otterbrain）

## 快速判断

[[reference/prefabs/otter|水獭掠夺者]]的根重评参数是 0.25 秒。跳跃时首先拦后续行为，然后按惊慌、电围栏、追击、饥饿找吃食、夜冬回家、储物回家、拾物及劫掠、捕鱼、采海带、游荡的顺序尝试。追击参数 4 秒／45 距离，常规找动作超时 10 秒，偷角色用 4 秒。动作帧见[[reference/stategraphs/SGotter|水獭状态图]]。 [装配](../../../../raw/current/scripts/prefabs/otter.lua#L263-L267) · [范围](../../../../raw/current/scripts/brains/otterbrain.lua#L6-L15) · [根顺序](../../../../raw/current/scripts/brains/otterbrain.lua#L282-L336)

## 食物、偷窃与冷却

- 没有 `ate_recently` 时先尝试吃地面肉，其次放下库存里可吃的食物，再找容器或角色库存。地面进食及普通拾取都在 20 内找存在至少 1 秒、非曼德拉草且有 `edible` 和库存件组件的物品。有家坐标时要求离家严格大于 3，执行时还要求物品未被持有。直接吃另要求是可吃的肉类，成功后设 60 秒饱食计时。普通拾取的食性检查只需要 `edible`，因此也可为储物拾起自己吃不了的食物。拾取、进食、把食物放下和采海带都在动作成功回调启动共用 3 至不足 7 秒的互动冷却。 [放食](../../../../raw/current/scripts/brains/otterbrain.lua#L28-L48) · [家坐标](../../../../raw/current/scripts/brains/otterbrain.lua#L12-L15) · [地面候选](../../../../raw/current/scripts/brains/otterbrain.lua#L50-L82) · [地面进食](../../../../raw/current/scripts/brains/otterbrain.lua#L84-L117) · [海带采摘](../../../../raw/current/scripts/brains/otterbrain.lua#L223-L243) · [草筏半径参数](../../../../raw/current/scripts/tuning.lua#L4187-L4189) · [饱食计时](../../../../raw/current/scripts/tuning.lua#L8260-L8264) · [段长](../../../../raw/current/scripts/tuning.lua#L19-L20)
- 两条偷窃候选都检查非 busy 及各自共用的偷窃冷却。容器分支查 20 内可开且未开的容器，合并可吃的槽位物品随机取一，累计超过 20 时在查完整个当前容器后才停止遍历。执行还查当前持有者没有被拿起或燃烧，容器仍可开且未开。角色分支查 10 内可通行点上的角色，从首个找到可吃物的角色库存中随机取一；自定义执行门要求目标仍被持有。两路缓冲都会复核原持有者，通用动作还要求距目标物严格小于 4。 [箱候选](../../../../raw/current/scripts/brains/otterbrain.lua#L119-L172) · [角色候选](../../../../raw/current/scripts/brains/otterbrain.lua#L175-L221) · [原持有者](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [执行距离](../../../../raw/current/scripts/actions.lua#L812-L829)
- 偷窃缓冲的成功和失败回调都尝试开 3 至不足 7 秒的同名计时。候选动作没有设置 `attack`，过通用防偷门才尝试从持有者放落选中的物品。找到候选、动作返回成功与物品真正离开容器是分开的阶段。 [两条冷却接线](../../../../raw/current/scripts/brains/otterbrain.lua#L155-L172) · [角色成功或失败](../../../../raw/current/scripts/brains/otterbrain.lua#L204-L216) · [通用动作](../../../../raw/current/scripts/actions.lua#L812-L829) · [防偷和结果](../../../../raw/current/scripts/components/thief.lua#L15-L58)

## 回窝、捕鱼与游荡

- 冬天，或夜晚且同时为洞穴夜晚或自身未在光中，可向家实体请求回窝。储物回家要求 `dump_loot_at_home` 已过，收到有物品对象的 `gotnewitem` 时会开或重设 10 秒。持有件数按主槽堆叠总数计算，严格超过 3 才算足量。缺家实体也算足量，因而跳过较低优先级的捡食材、偷窃、捕鱼和采海带，但此时仍有高优先级饥饿分支，也没有可执行的回窝目标。游荡以家实体或已知家坐标为中心，范围参数 30。 [家点和库存门](../../../../raw/current/scripts/brains/otterbrain.lua#L6-L26) · [库存计数](../../../../raw/current/scripts/components/inventory.lua#L108-L115) · [计时事件](../../../../raw/current/scripts/prefabs/otter.lua#L124-L134) · [回家目标](../../../../raw/current/scripts/brains/otterbrain.lua#L245-L251) · [季节与优先级](../../../../raw/current/scripts/brains/otterbrain.lua#L298-L334)
- 捕鱼候选需没有 `fished_recently`，找 20 内仍在海上的鱼标签对象并向它移动。到达事件只查事件目标、鱼标签和海面，已有冷却也可进甩鱼态。第 6 帧还会复核入态对象，符合甩鱼条件就仍可抛出产物并移除原鱼，已有同名计时的剩余时间保持不变。 [查找和移向鱼](../../../../raw/current/scripts/brains/otterbrain.lua#L261-L280) · [到达门](../../../../raw/current/scripts/brains/otterbrain.lua#L253-L259) · [事件挂接](../../../../raw/current/scripts/brains/otterbrain.lua#L285-L290) · [[reference/stategraphs/SGotter|状态图执行]] · [移鱼后尝试开计时](../../../../raw/current/scripts/prefabs/otter.lua#L24-L46) · [同名计时门](../../../../raw/current/scripts/components/timer.lua#L36-L49)

## 验证记录

- Steam build 26474873 静态核对行为树优先级、饥饿和储物门、两条偷窃执行链及捕鱼接入。未运行跨平台追击、背包组合和容器实机测试。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物行为树]]。
