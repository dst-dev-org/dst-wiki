---
title: "鱿鱼（squid）"
created: "2026-11-22"
updated: "2026-12-20"
type: "prefab"
summary: "查鱿鱼与群体的生成、航点分派和清理，区分墨弹、附身墨汁效果和近身攻击，并追踪抢鱼转竿。"
aliases: ["squid", "squidherd", "squid_ink_player_fx", "鱿鱼", "乌贼", "Skittersquid", "鱿鱼喷墨", "鱿鱼刷出", "鱿鱼抢鱼"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/squid.lua, prefabs/squidherd.lua, prefabs/waterprojectiles.lua, components/squidspawner.lua, components/herd.lua, components/herdmember.lua, components/combat.lua, components/inkable.lua, components/amphibiouscreature.lua, components/oceanfishable.lua, components/oceanfishingrod.lua, stategraphs/SGsquid.lua, brains/squidbrain.lua, entityscript.lua, simutil.lua, util.lua, tuning.lua, languages/chinese_s.po]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 鱿鱼（squid）

## 快速判断

海洋活体 `squid` 的简中名是鱿鱼，主模拟挂[[reference/stategraphs/SGsquid|鱿鱼状态图]]和[[reference/mechanisms/ai/squidbrain|鱿鱼行为树]]。海面与岸船之间使用水陆组件和平台跳跃。主模拟造联网眼光，父挂自身并追随 `glow` 符号，光源条目见[[reference/prefabs/wormlight|生物光源与附属表现]]。 [译名](../../../raw/current/scripts/languages/chinese_s.po#L352755-L352757) [移动及派发器](../../../raw/current/scripts/prefabs/squid.lua#L180-L211) [眼光接线](../../../raw/current/scripts/prefabs/squid.lua#L288-L294) [注册](../../../raw/current/scripts/prefabs/squid.lua#L377-L379)

## 成群出现与移除

- [[reference/components/squidspawner|鱿鱼生成器]]在黄昏和夜晚检查玩家附近。先读月相，再统计半径 80 内鱿鱼和可钓海鱼，以鱼数上限 10 缩放概率并计入拖网倍率与玩家运气。夜晚把概率乘二；盈月再除以三，附近已有鱿鱼须少于两只，单群尝试上限仍取当时月相表。 [周期](../../../raw/current/scripts/components/squidspawner.lua#L149-L165) [读取与判定](../../../raw/current/scripts/components/squidspawner.lua#L53-L95) [拖网](../../../raw/current/scripts/components/squidspawner.lua#L33-L42) [默认表](../../../raw/current/scripts/tuning.lua#L6115-L6131)

### squidherd

- `squidherd` 是非联网群体，挂 `herd` 和 `knownlocations`。生成概率通过后，世界生成器先造群。每次投放从附近鱼列表随机取锚，无鱼则用玩家位置。以半径参数 6 找到可游偏移才排入 5 至不足 7 秒后的群任务。执行直接生成、定位、派 `spawn` 并登记成员，沿用排程时找出的落点。个体也装有 `herdmember`，组件在启用、无有效群且个体未死时可另造群来召集附近成员。 [群体工厂与注册](../../../raw/current/scripts/prefabs/squidherd.lua#L138-L176) [排程](../../../raw/current/scripts/components/squidspawner.lua#L93-L110) [执行](../../../raw/current/scripts/components/squidspawner.lua#L44-L49) [偏移门禁](../../../raw/current/scripts/simutil.lua#L350-L365) [抽样](../../../raw/current/scripts/util.lua#L551-L553) [个体装配](../../../raw/current/scripts/prefabs/squid.lua#L266-L268) [独立建群门禁](../../../raw/current/scripts/components/herdmember.lua#L43-L61)
- 群更新时，所有成员距群都不超过 20 才推进到下一航点，缺对应航点便回到 `nav1`。每个成员在当前航点半径 4 内各取随机偏移，记作 `herd_offset`；个体行为树游荡时优先读取它。群监听成员的模拟休眠事件。有成员仍醒或有效成员已离开海面时保留，否则把成员和群一起移除；群变空也会移除自己。 [航点与偏移](../../../raw/current/scripts/prefabs/squidherd.lua#L22-L54) [调用者](../../../raw/current/scripts/components/herd.lua#L195-L228) [游荡消费](../../../raw/current/scripts/brains/squidbrain.lua#L219-L232) [休眠监听](../../../raw/current/scripts/prefabs/squidherd.lua#L6-L16) [清理](../../../raw/current/scripts/prefabs/squidherd.lua#L107-L122) [空群回调](../../../raw/current/scripts/prefabs/squidherd.lua#L149-L160)

## 跳船、仇恨与墨汁

- 走速 3、跑速 6，能寻路过海。水陆切入时记录旧跳距、把跳距设为 4 并关影子，离水恢复并开影子。生命 170、基础伤害 20/3、尝试攻击距离 2、命中和范围参数 1.5、攻击周期 4 秒。无主动重选候选，留敌回调要求严格近于 20，外层仍校验有效和可受击。受击设敌，`onattackother` 和受击都以基准半径 30 向同类分享，至多计 5 次返回成功的目标建议，跳过以该敌人为领袖的同类。 [移动](../../../raw/current/scripts/prefabs/squid.lua#L180-L208) [水陆门](../../../raw/current/scripts/components/amphibiouscreature.lua#L55-L107) [调值](../../../raw/current/scripts/tuning.lua#L5144-L5153) [战斗装配](../../../raw/current/scripts/prefabs/squid.lua#L216-L244) [留敌与分享](../../../raw/current/scripts/prefabs/squid.lua#L90-L117) [建议门](../../../raw/current/scripts/components/combat.lua#L188-L217) [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 进入 `run` 时带 `swimming` 才安排[[reference/prefabs/wake_small#移动状态的调用|游水尾迹]]。 [状态图](../../../raw/current/scripts/stategraphs/SGsquid.lua#L937-L961)
- 近身攻击在第 10、18、26 帧分别尝试 `combat:DoAttack`。范围伤害过滤器遇其余类型回真；遇仍有效的同类时向外转身并请求 `fling`，排除其本次范围伤害。 [命中帧](../../../raw/current/scripts/stategraphs/SGsquid.lua#L282-L302) [同类打飞](../../../raw/current/scripts/prefabs/squid.lua#L228-L242) [范围消费](../../../raw/current/scripts/components/combat.lua#L1312-L1355)

### squid_ink_player_fx

- `squid_ink_player_fx` 是由 [[reference/components/inkable|上墨组件]]请求的联网头部附着效果。喷墨在状态图的发射帧确认目标仍有效后，按水平距离平方调速，把 `inksplat` 发向目标当时的位置。弹体落地生成溅墨和水面或地面[[reference/prefabs/ink_puddle_land|墨洼]]，为半径 1 内有 `inkable` 的对象请求上墨后移除。此处结算上墨，近身伤害由上一节的战斗时序结算。 [喷墨入态与发射帧](../../../raw/current/scripts/stategraphs/SGsquid.lua#L318-L347) [弹速](../../../raw/current/scripts/prefabs/squid.lua#L52-L70) [弹体落点](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L77-L93)
- 上墨把剩余时间重设为 2 秒，再请求添加同名 debuff。实际附着时效果父挂目标并跟随 `headbase`。组件到期清上墨状态并移除 debuff；效果收到脱离回调后播放 `ink_pst`，等动画结束自删。若对象禁用 debuff、死亡或为鬼魂，添加有额外门禁，组件仍会设置上墨计时。 [计时与请求](../../../raw/current/scripts/components/inkable.lua#L7-L26) [添加门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2161) [效果工厂、回调与注册](../../../raw/current/scripts/prefabs/squid.lua#L330-L378)

## 海钓与掉落

- 本体可被钓线追踪，读到收线回调时若有 `partiallyhooked` 便清它，同时写 `queue_struggling` 和 `struggling`。抢鱼时可以从被吞的鱼取得钓竿，转竿会把杆的当前目标设为鱿鱼。可收杆距离参数设为 −1，通用组件再加持竿者半径与 0.25 后作近距计算。 [收线回调](../../../raw/current/scripts/prefabs/squid.lua#L119-L126) [装配](../../../raw/current/scripts/prefabs/squid.lua#L266-L274) [转竿](../../../raw/current/scripts/components/oceanfishable.lua#L67-L95) [鱼竿换目标](../../../raw/current/scripts/components/oceanfishingrod.lua#L260-L286) [抢鱼结算](../../../raw/current/scripts/stategraphs/SGsquid.lua#L402-L425) [可收竿距离](../../../raw/current/scripts/components/oceanfishable.lua#L125-L132)
- 死亡固定怪物肉与荧光果各一份，状态入场结算，能成尸则存进尸体，并关闭眼光。 [掉落表](../../../raw/current/scripts/prefabs/squid.lua#L42-L46) [荧光果译名](../../../raw/current/scripts/languages/chinese_s.po#L347480-L347482) [装备掉落表](../../../raw/current/scripts/prefabs/squid.lua#L244-L247) [入态](../../../raw/current/scripts/stategraphs/SGsquid.lua#L703-L722) [存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 验证记录

- Steam build 26797476 静态核对群任务、航点分派与休眠清理、喷墨附着与攻击结算。其余已核验 Lua 来源与 26474873 一致，译名引用逐条复核。
- 未运行游戏，未遍历海域、钓竿界面和成尸玩法。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
