---
title: "寄生暗影（shadow_leech）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查梦魇疯猪破链放出的寄生暗影如何登记、跳附、被甩开、读档和掉噩梦燃料。"
aliases: ["shadow_leech", "寄生暗影", "Parasitic Shadeling", "梦魇疯猪寄生暗影", "寄生暗影怎么甩掉", "寄生暗影掉落"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadow_leech.lua", "prefabs/daywalker.lua", "stategraphs/SGdaywalker_imprisoned.lua", "stategraphs/SGdaywalker.lua", "stategraphs/SGshadow_leech.lua", "components/entitytracker.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 寄生暗影（shadow_leech）

## 快速判断

`shadow_leech` 的正式简中名是「寄生暗影」。梦魇疯猪 `daywalker` 在破链第 23 帧放出 3 只。宿主须等破链动画结束清除锁链状态后才接受附着；被甩出仍可回来，死亡时掉 1 个[[reference/prefabs/nightmare-fuel|噩梦燃料]]。主模拟装配[[reference/stategraphs/SGshadow_leech|寄生暗影状态图]]与[[reference/mechanisms/ai/shadow_leechbrain|寄生暗影行为树]]。 [注册](../../../raw/current/scripts/prefabs/shadow_leech.lua#L121-L132) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352074-L352077) [宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L344729-L344732) · [破链入口](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L395-L413) [清锁链状态](../../../raw/current/scripts/prefabs/daywalker.lua#L898-L921) [放出数量](../../../raw/current/scripts/prefabs/daywalker.lua#L375-L393) · [掉落表](../../../raw/current/scripts/prefabs/shadow_leech.lua#L13) [死亡结算](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L156-L178)

## 放出与宿主名册

- 梦魇疯猪的 `chain_break` 第 23 帧先发 `daywalkerchainbreak` 消息，再生成寄生暗影。此时仍带锁链状态，待该动画完成才由 `MakeUnchained` 清 `chained`，换至获释状态图。以随机首方向按三等分尝试落点，每只按 4、3、2 加不足 0.5 的距离依次试可走偏移，找不到就留在疯猪坐标；各只延迟 `0.4 + 0.3×序号 + random×0.2` 秒显形。寄生暗影追踪疯猪，疯猪另登记在册个体并监听其移除。这是[[reference/prefabs/daywalker-pillar|囚禁柱共振及断链]]后的宿主流程。 [断链时间线](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L373-L413) [解链实现](../../../raw/current/scripts/prefabs/daywalker.lua#L898-L921) · [落点与延时](../../../raw/current/scripts/prefabs/daywalker.lua#L375-L393) · [双向登记](../../../raw/current/scripts/prefabs/shadow_leech.lua#L25-L36) [宿主名册](../../../raw/current/scripts/prefabs/daywalker.lua#L246-L259) [确实移除才注销](../../../raw/current/scripts/prefabs/daywalker.lua#L1240-L1245)
- 挂点是左、右、上。第 11／12 帧跳到有效宿主严格 1.8 内时，才请求附着。这次请求可能早于宿主清除 `chained`，锁链状态或已败的疯猪会拒收，已占挂点的同一寄生暗影也拒收。请求正常从空挂点随机选、先登记再挂到动画符号和切 `attached`。代码未显式处理空挂点列表；通常 3 只对应 3 个位置。活着附着时临时无敌、不可索敌、停物理、卸脑并播放吸附循环，吸附状态没有周期扣血或条目掉落。宿主本身另消费 `leechattached` 事件，是否切挣扎演出有自己的可打断门。 [附着调用](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L21-L25) [两帧](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L249-L256) · [挂点与接收](../../../raw/current/scripts/prefabs/daywalker.lua#L230-L243) [设置挂点](../../../raw/current/scripts/prefabs/daywalker.lua#L261-L292) · [附着态](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L314-L338) · [宿主反应](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L110-L116)

## 脱离、读档和结算

- 宿主挣扎、甩落的图帧会尝试拆下指定挂点。该入口要求没有挂起的来跳登记，并且当前时间严格超过上一次甩落门槛；成功后推进 2 秒。宿主先注销挂点，再让寄生暗影取消跟随、移到疯猪周围并倒飞。被用过的挂点有独立的 2 秒标记，供后续拆除检查；附着选空位时没查这个标记。飞离和脱附都保留对宿主的追踪，仍可重新附着。 [来跳登记](../../../raw/current/scripts/prefabs/daywalker.lua#L368-L373) · [甩落总门](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L200-L209) · [代表性甩落帧](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L746-L757) · [挂点清理](../../../raw/current/scripts/prefabs/daywalker.lua#L298-L355) · [新的附着候选](../../../raw/current/scripts/prefabs/daywalker.lua#L267-L291) · [飞离处理](../../../raw/current/scripts/prefabs/shadow_leech.lua#L38-L48)
- 两侧用实体追踪保存引用。读档时，寄生暗影在能恢复到疯猪引用时把自己重新挂入宿主名册；疯猪按已恢复的挂点重挂寄生暗影，正常未锁链时会进入挣扎。宿主在非敌对、未击败的疲惫分支里，名册非空便停回血、继续疲惫。仅甩开不清名册，寄生暗影死亡后也要等实际移除才注销。 [保存引用](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [寄生暗影读档](../../../raw/current/scripts/prefabs/shadow_leech.lua#L50-L55) · [宿主读档](../../../raw/current/scripts/prefabs/daywalker.lua#L1017-L1035) · [在册判定](../../../raw/current/scripts/prefabs/daywalker.lua#L246-L259) · [疲惫分流](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L479-L535)
- 寄生暗影 100 生命，跑速 6，理智光环只对已疯狂的观察者为负。一般受击演出可以让它重新出现；死亡才用掉落组件给噩梦燃料、撤持久化并等动画移除。它是带战斗和生命组件的实体，透明度随理智显示的组件只负责表现。 [主模拟构造](../../../raw/current/scripts/prefabs/shadow_leech.lua#L98-L127) · [生命／跑速](../../../raw/current/scripts/tuning.lua#L6992-L6993) · [理智门](../../../raw/current/scripts/prefabs/shadow_leech.lua#L15-L19) · [透明度](../../../raw/current/scripts/prefabs/shadow_leech.lua#L83-L94) · [死亡](../../../raw/current/scripts/stategraphs/SGshadow_leech.lua#L156-L184)

## 验证记录

Steam 26474873 静态核对实际放出、附着、甩落、存读入口与死亡。本页覆盖寄生暗影的实体和宿主接口，未扩梦魇疯猪完整战斗。未运行游戏，未试异常宿主删除时引擎跟随表现。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
