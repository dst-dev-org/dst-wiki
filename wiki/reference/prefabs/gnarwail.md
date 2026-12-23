---
title: "一角鲸（gnarwail）"
created: "2026-11-22"
updated: "2026-12-20"
type: "prefab"
summary: "查一角鲸随鱼群出现、收礼认主，刺船伤害、船袭角退场和水下影子的分工，以及掉落和重新出水。"
aliases: ["gnarwail", "gnarwail_attack_horn", "gnarwail_water_shadow", "一角鲸", "Gnarwail", "一角鲸驯服", "一角鲸刺船", "一角鲸断角"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gnarwail.lua, components/schoolspawner.lua, components/oceantrawler.lua, components/combat.lua, components/trader.lua, components/follower.lua, components/health.lua, prefabs/boat.lua, stategraphs/SGgnarwail.lua, simutil.lua, entityscript.lua, util.lua, tuning.lua, languages/chinese_s.po]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 一角鲸（gnarwail）

## 快速判断

`gnarwail` 是海洋活体一角鲸，主模拟挂[[reference/stategraphs/SGgnarwail|一角鲸状态图]]与[[reference/mechanisms/ai/gnarwailbrain|一角鲸行为树]]。刺船时另造可被击杀的船袭角，鲸角掉落物与吹奏施法归[[reference/prefabs/gnarwail_horn|一角鲸的角]]。 [译名](../../../raw/current/scripts/languages/chinese_s.po#L346085-L346087) [安装](../../../raw/current/scripts/prefabs/gnarwail.lua#L560-L579) [注册](../../../raw/current/scripts/prefabs/gnarwail.lua#L626-L628)

## 生成、仇恨与认主

- 鱼群生成器计到至少一条鱼、生成点在涌浪或粗糙海域时，才连带试一角鲸。半径 100 内带 `gnarwail` 的对象须少于 2，船袭角也带这个标签。以 10% 为概率基准，可受附近[[reference/prefabs/ocean-trawler|拖网]]返回的倍率及这次目标玩家的运气修正。先在半径参数 10 找可游偏移，再排 8 至不足 10 秒，执行时只重查落点无平台，生成后进 `emerge`。同一轮鱼群也会按自身的概率和数量条件单独尝试[[reference/prefabs/shark#出现登船与回水|岩石大白鲨]]。 [海域与入口](../../../raw/current/scripts/components/schoolspawner.lua#L243-L253) [调值](../../../raw/current/scripts/tuning.lua#L6109-L6113) [倍率](../../../raw/current/scripts/components/schoolspawner.lua#L27-L36) [拖网实参](../../../raw/current/scripts/components/oceantrawler.lua#L128-L134) [时间抽样](../../../raw/current/scripts/util.lua#L551-L553) [生成门禁](../../../raw/current/scripts/components/schoolspawner.lua#L38-L60) [角标签](../../../raw/current/scripts/prefabs/gnarwail.lua#L150-L154)
- 本体生命 1000、基础伤害 50、尝试攻击距离 9、区域伤害半径 3、攻击周期 14 秒。受击尝试设攻击者。重选周期间隔设为 2 秒，离场时回空，找半径 9.5 同时带 `_combat` 和 `monster` 的对象，排除 `epic` 与 `playermonster`。通用战斗组件另决定重选能否写入目标。 [装配](../../../raw/current/scripts/prefabs/gnarwail.lua#L500-L517) [调值](../../../raw/current/scripts/tuning.lua#L5114-L5137) [重选](../../../raw/current/scripts/prefabs/gnarwail.lua#L188-L195) [受击](../../../raw/current/scripts/prefabs/gnarwail.lua#L238-L240) [重选消费](../../../raw/current/scripts/components/combat.lua#L248-L271)
- 交易先过通用可交易门和肉食性检查。无领袖可接，已有领袖则忠诚不高于 90% 才愿接。如果给礼者正是战斗目标，收礼先清敌，跳过认主；其余给礼者有 `leader` 才登记为领袖。忠诚按食物对它的饥饿值乘每天时长的 1/25 加，组件再按领袖倍率调整并以 2.5 天封顶。交付回调已尝试吃下并派 `onfedbyplayer`，状态图接的是后续演出。 [接礼和拒绝](../../../raw/current/scripts/prefabs/gnarwail.lua#L206-L236) [装配](../../../raw/current/scripts/prefabs/gnarwail.lua#L534-L549) [交易通用门](../../../raw/current/scripts/components/trader.lua#L104-L162) [忠诚](../../../raw/current/scripts/components/follower.lua#L365-L388) [调值](../../../raw/current/scripts/tuning.lua#L5124-L5126) [演出](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L20-L22)

## 刺船角如何退场

### gnarwail_attack_horn

- `gnarwail_attack_horn` 是可击杀的船袭角，显示名覆盖为「一角鲸」，复用本体 `GNARWAIL` 译名。刺船前摇结束时，原目标与原船须仍有效且原船未死，按船心位移修正出角点。状态在该点造角，对距该点严格小于 1.5 且仍有效的原目标以角为攻击者请求 50 伤害；记录中的船只仍有效且同时有 `hullhealth`、`health` 时，另请求扣该船 20 生命。结算后将本体存档记录交给角并移除旧本体。原目标仍有效但原船已失效或死亡时，如缓存点是海洋地皮且没有视觉地面覆盖，本体会挪到该点出水；其余攻击分流见[[reference/stategraphs/SGgnarwail#刺船挑衅与撞击|一角鲸状态图的攻击分流]]。 [刺船前摇](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L228-L283) [出角结算与换体](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L311-L340) [角装配与名覆盖](../../../raw/current/scripts/prefabs/gnarwail.lua#L137-L183) [译名](../../../raw/current/scripts/languages/chinese_s.po#L346085-L346087) [攻击参数](../../../raw/current/scripts/tuning.lua#L5114-L5137) [注册](../../../raw/current/scripts/prefabs/gnarwail.lua#L627)
- 角有 130 生命，靠事件和 3 秒计时运行。存活到第二段且播完队列时请求中漏；在进入第二段前击杀则请求小漏，进入后击杀仍请求中漏。退场时向**角此时所在的平台**发漏水事件，前一段的直接船伤使用的是刺船状态记录的船。普通木船根据事件位置和大小创建动态漏点，草船按小漏 15／中漏 30 扣船体生命。没有当前平台就跳过事件。船体接线见[[reference/prefabs/boat#漏水生成与修补接入|漏水生成与修补接入]]。 [计时](../../../raw/current/scripts/prefabs/gnarwail.lua#L178-L183) [正常结束](../../../raw/current/scripts/prefabs/gnarwail.lua#L75-L96) [两种打断](../../../raw/current/scripts/prefabs/gnarwail.lua#L98-L125) [漏船事件](../../../raw/current/scripts/prefabs/gnarwail.lua#L46-L52) [木船与草船消费](../../../raw/current/scripts/prefabs/boat.lua#L188-L233) [伤害表](../../../raw/current/scripts/tuning.lua#L4205-L4208)
- 船袭角死亡即掉一枚可拾鲸角。角退场有本体记录时，按记录注册名造新活体并恢复数据；角被杀的路径给新体置断角。在场景外排 3 秒尝试出水，以旧船袭角位置为中心找无平台的可游海点，失败每隔 1 秒再试。无记录的角只走漏点与自身移除。角只另存本体记录，未保存退场任务余时和攻击阶段。活角读档后使用工厂新排的 3 秒计时。若载入的生命值为零，恢复生命组件时会触发死亡回调，取消新排的计时并走断角退场。 [战利品](../../../raw/current/scripts/prefabs/gnarwail.lua#L29-L31) [掉落调用](../../../raw/current/scripts/prefabs/gnarwail.lua#L106-L125) [重造与重试](../../../raw/current/scripts/prefabs/gnarwail.lua#L34-L67) [角记录存读](../../../raw/current/scripts/prefabs/gnarwail.lua#L127-L135) [组件先读档](../../../raw/current/scripts/entityscript.lua#L2000-L2022) [生命恢复](../../../raw/current/scripts/components/health.lua#L155-L187) [死亡事件](../../../raw/current/scripts/components/health.lua#L584-L592) [退场计时](../../../raw/current/scripts/prefabs/gnarwail.lua#L178-L183) [找海点](../../../raw/current/scripts/simutil.lua#L350-L365)

## 本体掉落与清理

- 完整角本体有生鱼肉四份与鲸角一枚，断角后只保留鱼肉。断角、抛物就绪与编队角字段可随本体保存，实际掉落在死亡态入场请求，能成尸则存入尸体。模拟休眠时，非世界填充且当时无领袖才排 3 秒移除，唤醒取消。 [两表](../../../raw/current/scripts/prefabs/gnarwail.lua#L29-L31) [断角](../../../raw/current/scripts/prefabs/gnarwail.lua#L383-L397) [存读与休眠](../../../raw/current/scripts/prefabs/gnarwail.lua#L248-L289) [死亡时点](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L196-L215) [存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

### gnarwail_water_shadow

- `gnarwail_water_shadow` 是水下层的联网动画，主模拟构造本体时生成并父挂本体，自身设为不存档。由本体的播放／排队函数和部分状态同步表现。死亡时本体按生命组件的 `destroytime`（缺省取 2 秒）给影子安排淡出。刺中目标、直接扣船血和退场漏水各由上节的状态与船袭角结算。 [构造与注册](../../../raw/current/scripts/prefabs/gnarwail.lua#L596-L628) [生成与父挂](../../../raw/current/scripts/prefabs/gnarwail.lua#L560-L562) [动画与淡出](../../../raw/current/scripts/prefabs/gnarwail.lua#L445-L463) [死亡态接线](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L196-L215) [冻住与睡眠表现](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L830-L873)

## 验证记录

- Steam build 26797476 静态核对刺船结算、船袭角接管和恢复、与船体的漏水接线及影子生命周期。其余已核验 Lua 来源与 26474873 一致，译名引用逐条复核。
- 未运行游戏。未检查所有海域布局、可游点的引擎取样、鲸角物品的施法和完整尸体交互。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
