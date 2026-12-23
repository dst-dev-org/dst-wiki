---
title: "姜饼猪行为树（gingerbreadpigbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查活体姜饼猪何时接近引路玩家、逃离威胁、停下或面向目标。"
aliases: [gingerbreadpigbrain, 姜饼猪行为树, 姜饼猪为什么不跑, 姜饼猪引路靠近]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/gingerbreadpigbrain.lua, prefabs/gingerbreadpig.lua, stategraphs/SGgingerbreadpig.lua, components/gingerbreadhunter.lua, behaviours/runaway.lua, behaviours/leash.lua, behaviours/faceentity.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 姜饼猪行为树（gingerbreadpigbrain）

## 快速判断

- [[reference/prefabs/gingerbreadpig|活体姜饼猪]]安装 `gingerbreadpigbrain`。出场引路、受惊后的逃离和远离时铺路线分别读取 `leash_target`、`chased_by_player` 与实体近远回调，锤屋的爬行演出只装状态图。[活体接线](../../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L125-L139)、[演出接线](../../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L213-L221)、[行为根](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L46-L60)、[远离回调](../../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L61-L71)

## 从接近到逃离

根优先节点周期设为 0.01 秒，顺序是惊慌、逃离、接近引路对象、面向引路对象。接近和逃离的实际触发发生在各自节点，受惊表演与写追逐标记则见 [[reference/stategraphs/SGgingerbreadpig|姜饼猪状态图]]。[根顺序](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L46-L60)、[受惊态的标记](../../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L90-L120)

| 行为 | 判据 |
|---|---|
| 初次接近 | 新猎的首只猪有 `leash_target`。有该对象且尚未进过近距追逐，才进入接近牵引。距对象达到 20 时可开始，进入 18 或更近时返回成功。所用目标点随 `leash_target` 取当前位置，牵引以跑动执行。[首只猪装配](../../../../raw/current/scripts/components/gingerbreadhunter.lua#L118-L122)、[目标和阈值](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L8-L27)、[本树门禁](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L53-L54)、[通用牵引](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)、[距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60) |
| 逃离 | 候选是搜索半径 15 内可见的 `scarytoprey`，字符串形式的默认筛选排除 `NOCLICK`。开始逃离须已置 `chased_by_player`。该谓词读取姜饼猪的状态而不绑定候选身份，被躲避的对象可以不是最先触发受惊的玩家。保持逃离时当前威胁失效会停，距离严格超过 50 时结束，另开地边修正。[门禁与参数](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L8-L15)、[接线](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L46-L54)、[默认筛选](../../../../raw/current/scripts/behaviours/runaway.lua#L4-L26)、[候选和退出](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179)、[地边修正](../../../../raw/current/scripts/behaviours/runaway.lua#L65-L85) |
| 面向 | 根实际将 `GetTarget` 交给面向节点，只返回 `leash_target`。维持面向仍查双方有效、目标非 `notarget` 且非鬼魂。通过后还要有 `canrotate` 标签才转身。接续生成的猪只有 `chased` 和死亡任务，找不到引路对象时这条选择不提供附近玩家的后备。[取向函数](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L21-L41)、[实际根调用](../../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L53-L57)、[转身门禁](../../../../raw/current/scripts/behaviours/faceentity.lua#L48-L52)、[后续猪字段](../../../../raw/current/scripts/components/gingerbreadhunter.lua#L208-L212) |

玩家远离时，由实体的近距组件回调判断是否可以铺路线。逃离节点成功停步与远离回调是独立的环节。铺出下一段后也可能出现屋或座狼，终点门禁见 [[reference/components/gingerbreadhunter|姜饼猎手]]。[逃离停止](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L184)、[实体远离和替换](../../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L61-L71)、[终点结算](../../../../raw/current/scripts/components/gingerbreadhunter.lua#L184-L218)

## 验证记录

- Steam build 26474873 静态核对活体行为树、候选与距限、首只和后续猪的绑定差异。未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：runaway.lua 只把第 5 形参 fn 改名 shouldrunfn（仍存同名字段），默认筛选和阈值未变；faceentity.lua 只改 alert 状态判定，引用的转身门禁 48-52 未动。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|行为树索引]]。
