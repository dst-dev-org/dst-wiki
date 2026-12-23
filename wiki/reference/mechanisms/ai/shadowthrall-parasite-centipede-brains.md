---
title: "虚空面具与巨荒蜈行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查游离面具的离屏门、宿主的队形与追击，以及巨荒蜈如何选控制头、取食和增节。"
aliases: [shadowthrall_parasite_brain, hostedbrain, shadowthrall_centipede_brain, shadowthrall_centipede_controller_brain, 虚空面具行为树, 寄生宿主队形, 巨荒蜈换头, 巨荒蜈吃瘴气]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/shadowthrall_parasite_brain.lua, brains/hostedbrain.lua, brains/braincommon.lua, brains/shadowthrall_centipede_brain.lua, brains/shadowthrall_centipede_controller_brain.lua, behaviours/doaction.lua, behaviours/runaway.lua, behaviours/leash.lua, prefabs/shadowthrall_parasite.lua, prefabs/hats.lua, prefabs/shadowthrall_centipede.lua, prefabs/miasma_cloud_fx.lua, components/centipedebody.lua, components/combat.lua, components/timer.lua, simutil.lua, util.lua, constants.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚空面具与巨荒蜈行为树

## 快速判断

[[reference/prefabs/shadowthrall-parasite-centipede|游离的虚空面具和附身后的宿主]]用不同的脑。巨荒蜈的控制器选择驱动头，头部脑才决定吃瘴气或游荡，躯干无独立脑。执行时点见[[reference/stategraphs/SGshadowthrall-parasite-centipede|状态图]]。 [游离体](../../../../raw/current/scripts/prefabs/shadowthrall_parasite.lua#L129-L138) [宿主](../../../../raw/current/scripts/prefabs/hats.lua#L5672-L5682) · [头与躯干](../../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L308-L343) [控制脑](../../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L395-L406)

## 游离面具与附身宿主

- 游离体以 0.25 秒参数择优先节点。先运行距离检查，周围水平距严格小于 40 内无可见玩家时移除，检查未指定必须是活玩家。检查不返回缓冲动作，实体保留时继续评估后面的 `RunAway`。逃离对象优先取该距离内最近可见活玩家，找不到才取附近搜索到的首个暗影裂隙。逃离节点还要求候选有效且水平距严格小于 15 才开始，远离到超过 30 才按距离结束。 [脑的移除、选对象和顺序](../../../../raw/current/scripts/brains/shadowthrall_parasite_brain.lua#L14-L48) · [可见与存活选项](../../../../raw/current/scripts/simutil.lua#L64-L90) [移除查距](../../../../raw/current/scripts/simutil.lua#L159-L172) [视距](../../../../raw/current/scripts/constants.lua#L26-L27) · [空动作的结果](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42) [逃离门](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L179)
- 附身后，帽具让宿主的战斗组件每 3 秒重选，搜索半径 10。重选排暗影阵营及已被寄生或戴豁免面具的候选；保敌另重查 `CanTarget`、目标未被寄生且目标身旁无女王火炬光域。非玩家的 `hostedbrain` 被击中时会尝试提议并分享施害者，走另外的战斗门。 [重选、保敌与安装](../../../../raw/current/scripts/prefabs/hats.lua#L5550-L5567) [安装](../../../../raw/current/scripts/prefabs/hats.lua#L5640-L5643) [搜索距离](../../../../raw/current/scripts/tuning.lua#L8574-L8576) · [受击与分享](../../../../raw/current/scripts/brains/hostedbrain.lua#L97-L118) [战斗提议门](../../../../raw/current/scripts/components/combat.lua#L232-L238)
- 宿主先避火，再争取攻击名额。没有战斗目标或攻击冷却中不申请。已预约当前目标可继续；新申请按距自身水平严格小于 20 的在册宿主计算，已有两份同目标预约就拒绝，否则基础 70% 机会记预约。随后追打参数 100 秒／30 距离。后备沿目标到宿主的方向在目标外 8 处站队，牵引参数 4／2，牵引不占优先级时尝试清预约，再面向目标、游荡或站定。 [名额和站位](../../../../raw/current/scripts/brains/hostedbrain.lua#L12-L61) [检查与预约](../../../../raw/current/scripts/brains/hostedbrain.lua#L63-L95) · [优先级](../../../../raw/current/scripts/brains/hostedbrain.lua#L120-L146) [火炬](../../../../raw/current/scripts/brains/braincommon.lua#L663-L674) [牵引](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)

## 巨荒蜈选头与吃瘴气

- 控制器优先级参数 3 秒。当前控制头在挣扎时不评估换头。否则按头列表取分值最高且严格大于游荡优先级 0 的头，同分保留先遇到的一个。要进食时头可报 1，未找到食物的请求分支报游荡。选出的头若不同于当前控制头便直接切换，并重置概率阶。只有此次未直接切换且两头同分，才提高概率阶后掷骰，首次为 2%，后续最高 25%，掷中换另一头。换头使各节停步，躯干朝向转半圈，并按控制头与另一头的翻转标志设倒行倍率。 [换头分支和概率](../../../../raw/current/scripts/brains/shadowthrall_centipede_controller_brain.lua#L5-L72) · [头的优先级](../../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L178-L187) [申请控制](../../../../raw/current/scripts/brains/shadowthrall_centipede_brain.lua#L95-L130) · [切换消费者](../../../../raw/current/scripts/components/centipedebody.lua#L196-L231)
- 头部树每 0.5 秒按是否控制分路。非控制头只报告取食／闲逛优先级，控制头在没有 `not_hungry` 时先试 `EAT`，失败才游荡。取食搜索要求非忙、距参数 10、可见、瘴气可吃、形成满 1 秒，且在当前面向的 180° 扇区；排离场、装饰和够不着标签。瘴气是可食的 `MIASMA` 实体。游荡以当时自身位置为中心，范围参数 6，查落点附近 2 无同类节、不近洞且周围为陆地。 [取食条件与动作](../../../../raw/current/scripts/brains/shadowthrall_centipede_brain.lua#L34-L81) [游荡检查和优先级](../../../../raw/current/scripts/brains/shadowthrall_centipede_brain.lua#L84-L156) · [扇区计算](../../../../raw/current/scripts/util.lua#L1456-L1471) [可见性](../../../../raw/current/scripts/simutil.lua#L31-L42) [瘴气标签](../../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L631-L635) [参数](../../../../raw/current/scripts/tuning.lua#L8920-L8929)
- 每个头独立按成功的进食回调计数。累计 5 次就尝试在内部邻接处加一节，启动两时间段的禁食计时并归零。体节组件以整条链的长度判上限 20，包括两头，满长时仍开计时并清头的计数。头的计数由工厂初始化，没写进其存档；计时器可存读。 [成功回调](../../../../raw/current/scripts/brains/shadowthrall_centipede_brain.lua#L63-L81) · [加节门](../../../../raw/current/scripts/components/centipedebody.lua#L173-L184) · [初始化](../../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L321-L328) [工厂存档](../../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L158-L170) [计时存读](../../../../raw/current/scripts/components/timer.lua#L122-L142) [上限与间隔](../../../../raw/current/scripts/tuning.lua#L8917-L8929)

## 验证记录

- Steam build 26474873 静态核对实际加载的游离体、宿主、蜈蚣头和控制器脑，以及觅食与增节调用。未运行游戏，未实测低帧率、跨平台、两头同帧请求或撞击与逃逸重排。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
