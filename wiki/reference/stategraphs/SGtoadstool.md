---
title: "毒菌蟾蜍状态图（SGtoadstool）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "两种毒菌蟾蜍共用的状态图。孢子炸弹第 22 帧重筛，炸弹蘑菇第 14 帧选点。原版洞穴正常击杀走第 35 帧清云与条件掉落，额外启用留尸时实体休眠可提前切换。"
aliases: ["SGtoadstool", "毒菌蟾蜍攻击帧", "毒菌蟾蜍震地", "毒菌蟾蜍引导中断", "毒菌蟾蜍死亡帧"]
tags: [state-machine, callback, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGtoadstool.lua", "stategraphs/commonstates.lua", "prefabs/toadstool.lua", "prefabs/toadstool_cap.lua", "prefabs/sporecloud.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "brains/toadstoolbrain.lua", "components/timer.lua", "components/combat.lua", "components/groundpounder.lua", "components/health.lua", "entityscript.lua", "componentutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 毒菌蟾蜍状态图（SGtoadstool）

## 快速判断

- [[reference/prefabs/toadstool|毒菌蟾蜍与悲惨的毒菌蟾蜍]]共用 `SGtoadstool`。返回的图名为 `toadstool`，入口 `init` 根据 `is_corpse` 进入活体 `idle` 或尸体 `corpse_idle`。蘑菇帽生成的活体随后被推入 `surface`。[活体装配](../../../raw/current/scripts/prefabs/toadstool.lua#L939-L947)、[尸体装配](../../../raw/current/scripts/prefabs/corpses.lua#L685)、[尸体图接线](../../../raw/current/scripts/prefabs/corpses.lua#L768)、[尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1107-L1117)、[图定义](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L1007-L1010)、[初始态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)、[出场接线](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L126-L132)
- `doattack` 只提出攻击请求，技能选择与生效各有门槛。调整命中或落点查[攻击选择与结算](#攻击选择与结算)，调整引导和打断查[引导、受击与离场](#引导受击与离场)。[事件与选招](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L97-L112)、[攻击事件](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L164-L176)
- 原版洞穴正常击杀走死亡第 35 帧的清云，`persists` 仍为真时战利品直接落地。额外启用留尸时，实体休眠可提前离开死亡态并跳过该帧。条件见[死亡与尸体替换](#死亡与尸体替换)。[第 35 帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L458-L467)、[结算分流](../../../raw/current/scripts/entityscript.lua#L2189-L2205)、[休眠分支](../../../raw/current/scripts/components/health.lua#L598-L609)

## 攻击选择与结算

[[reference/mechanisms/ai/toadstoolbrain|行为树]]的追击节点调用战斗组件，`TryAttack` 在可攻击且未处于攻击态时推 `doattack`。图的全局事件要求活着且未带 `busy`，然后用 `ChooseAttack` 按震地、孢子炸弹、炸弹蘑菇的顺序筛选。冷却用 `TimerExists` 判定，暂停仍占用。孢子炸弹还需找到候选，找不到就继续查炸弹蘑菇。若三项均未选中，本次不新开攻击状态。各帧从所列状态起算。[战斗事件](../../../raw/current/scripts/components/combat.lua#L829-L842)、[选招](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L97-L112)、[全局事件](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L164-L176)、[计时存在与暂停](../../../raw/current/scripts/components/timer.lua#L27-L29)、[暂停实现](../../../raw/current/scripts/components/timer.lua#L72-L82)

| 状态 | 生效点与目标 | 中断与后续 |
|---|---|---|
| `sporebomb` | 入态保存候选并朝首名候选转向。第 22 帧重新筛选并挂 `sporebomb`，同时启动本次冷却。优先保留 14 世界单位内仍合格的旧候选，缺额从 10 世界单位内的玩家筛补，再调用 `AddDebuff`。补选表没有排除已保留的实体，目标配置上限不能当成保证命中的不同人数 | 第 15 帧加 `nosleep`、`nofreeze`。第 43 帧若存活且有待睡标记，直接进 `sleep`，否则移除这两项标签及 `busy`。动画完成时按待睡标记转 `sleep` 或按常规转 `idle`，离态停引导音。附着与孢子云见[[reference/prefabs/toadstool#两种炸弹|两种炸弹]]。[入态与生效帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L774-L821)、[待睡检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L1692-L1699)、[完成动画](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1676)、[目标重筛](../../../raw/current/scripts/prefabs/toadstool.lua#L197-L242)、[距离](../../../raw/current/scripts/tuning.lua#L2515-L2517) |
| `mushroombomb` | 第 14 帧按当前属性和现场重新求落点，为可用位置排程投射。相邻投射隔 1 帧，同型投射物落地后再长成炸弹 | 第 12 帧加 `nosleep`／`nofreeze`。第 14 帧推进连发计数，即使本轮无可用落点也累加。到当前等级规定的连发次数才清零并开冷却。[状态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L825-L861)、[落点与投射排程](../../../raw/current/scripts/prefabs/toadstool.lua#L251-L319)、[连发次数表](../../../raw/current/scripts/tuning.lua#L2507-L2513) |
| `pound_pre` → `pound` → `pound_pst` | 前摇入态就更新速度计数和冷却，冷却由基础 20 秒渐缩至一半。悲惨型第 4 阶段再乘随机缩短因子。前摇第 36 帧震地一次，循环态第 7 帧再震地一次并推 `ms_miniquake` | 两次调用各自排 3 圈伤害与破坏。每次震地共享该次各圈的已打目标表，两次之间各自记账。后摇第 5 帧若存活且有待睡标记，直接进 `sleep`，否则释放 `busy`、`nosleep`、`nofreeze`、`noelectrocute`。动画完成时再次按待睡标记选择 `sleep` 或 `idle`。[前摇至后摇](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L864-L951)、[公共待睡检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L1692-L1699)、[完成动画](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1676)、[第四阶段](../../../raw/current/scripts/prefabs/toadstool.lua#L680-L692)、[基础冷却](../../../raw/current/scripts/tuning.lua#L2545)、[圈配置](../../../raw/current/scripts/prefabs/toadstool.lua#L924-L931)、[逐圈去重及判伤](../../../raw/current/scripts/components/groundpounder.lua#L221-L234)、[每次排圈](../../../raw/current/scripts/components/groundpounder.lua#L324-L357) |

## 引导、受击与离场

| 入口 | 状态与执行 | 中断与收尾 |
|---|---|---|
| 蘑菇帽召唤后推 `surface` | 入态停走并无敌，记下待吼叫。第 12 帧恢复正常出场光影。动画完成时有待睡标记就进 `sleep`，否则进 `roar` | 两条路径离态均清无敌、恢复光影。阶段也可推 `roar`，忙时未在吼叫则挂待办。`roar` 第 9 和 22 帧调用威吓。[出场](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L294-L338)、[完成动画](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1676)、[吼叫请求](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L180-L185)、[吼叫执行](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L489-L517) |
| Brain 发 `startchanneling` | 活着且无 `busy` 时立即进 `channel_pre`。其余分支查 `channeling`，已有该标签时忽略，否则记 `wantstochannel`，这一步没有另查存活。`idle` 按待吼叫、待钻地、待睡、待引导顺序取首个命中。轮到待引导就按该标记直接进前摇，消费时不重新检查 Brain 的交战、等级和冷却。进前摇才清该待办 | 正常死亡态后续走移除或尸体态。活体新引导进 `channel` 时建 15 秒总计时、立即尝试生成一次，此后每 2 秒一轮。已存在的总计时则恢复总计时和节拍。前摇的受击或吼叫可先切子状态。有效落点及强化见[[reference/prefabs/mushroom-sprouts#生成与强化阶段|孢子帽]]。[请求与空闲](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L187-L225)、[死亡去路](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L431-L478)、[前摇](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L520-L552)、[计时和光环](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L115-L151)、[计时值](../../../raw/current/scripts/tuning.lua#L2537-L2543) |
| `channel` 内受击或收吼叫 | 受击需通过存活和硬直门禁才能进 `channel_hit`。存活时收吼叫进 `channel_roar`。这两种切换保留引导，两种子状态仍可接活体节拍 | `channel_hit` 可在第 12 帧处理暂存攻击请求，`channel_roar` 第 40 帧可接回循环或进入后摇。真正退出引导时，未到总时限则暂停总计时和节拍，已经到限则停止节拍并开孢子帽冷却。清理同时停音效、镜头任务和精神光环。[主循环](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L577-L606)、[受击子态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L609-L679)、[吼叫子态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L682-L745)、[清理](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L136-L151) |
| 全局 `attacked` | 活着时先尝试电击处理。其余情况须能中断且通过硬直间隔，才进 `hit` | `hit` 暂存 `doattack`，第 12 帧重试选招，未选中松开 `busy`，动画结束再按待办重试或回空闲。进入睡眠、冰冻和解冻态会暂停孢子帽的技能冷却，离开时恢复。解除冰冻外观后排延迟 0 的强化重算，重算时再查冻结标签。[受击事件](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L169-L178)、[受击态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L391-L428)、[冷却控制](../../../raw/current/scripts/prefabs/toadstool.lua#L575-L581)、[冰冻回调](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L955-L977)、[等级门禁](../../../raw/current/scripts/prefabs/toadstool.lua#L433-L459) |
| `flee` | 活着且未带 `busy` 时入 `burrow`，否则挂 `wantstoburrow`。钻地入态无敌，第 48 帧开始淡灯 | 动画播完执行 `OnEscaped`，通知符合条件的玩家并移除活体，帽在仍追踪时接局部回长。若离开钻地态，清无敌并复位光影。[请求](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L194-L225)、[钻地](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L342-L387)、[逃脱](../../../raw/current/scripts/prefabs/toadstool.lua#L634-L646)、[帽监听](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L104-L117) |

## 死亡与尸体替换

1. 生命第一次归零时决定 `is_corpsing` 并发死亡事件。通常走 `death`，此时停止移动、播死亡动画、加 `NOCLICK`。读档的死亡事件若原实体有尸体态且已有大于 0 的掉落结算等级，公共入口直接进 `corpse`。[生命事件](../../../raw/current/scripts/components/health.lua#L584-L609)、[公共死亡入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385)、[死亡入态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L431-L445)
2. 死亡第 35 帧在首领 8 世界单位内按 `sporecloud` 标签搜索，对每个目标调用 `FinishImmediately`。有 `disperse` 计时的云会停止计时并立即进入消散。该帧另在 `persists` 仍真时清除它，再调用 `DropDeathLoot`。原版洞穴正常击杀在此直接落地，初判留尸的扩展接线则缓存名单。原版两型的留尸门禁见[[reference/prefabs/toadstool#死亡清单与留尸|主体的死亡结算]]。[帧与筛选](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L458-L467)、[标签](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L6)、[结束云](../../../raw/current/scripts/prefabs/sporecloud.lua#L217-L222)、[掉落分流](../../../raw/current/scripts/entityscript.lua#L2189-L2205)
3. 若 `health.is_corpsing` 为真，公共 `animover` 在动画完成时进 `corpse`，尸体态第 1 帧尝试替换。已实体休眠，或在死亡过程进入实体休眠时，生命组件立即切 `corpse` 并发 `forcecorpsereplace`，可在第 35 帧前跳过清云与缓存。此处使用实体休眠事件，与 `sleeper` 催眠属于不同入口。[动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)、[尸体态替换入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L2574-L2585)、[休眠早切](../../../raw/current/scripts/components/health.lua#L561-L564)、[休眠分支](../../../raw/current/scripts/components/health.lua#L598-L609)
4. 替换从内部图名拼出 `toadstoolcorpse`，重新检查留尸资格。成功才把原实体已有的 `GetDeathLoot()` 缓存交给尸体，早切时该值可以为空。失败则清旧实体的保存资格与碰撞，按剩余时间消蚀。若未进入尸体态，死亡时间到 5 秒走原图 `ErodeAway`。世界再生和阶段抛皮见[[reference/prefabs/toadstool#死亡清单与留尸|主体的死亡结算]]。[候选名字和失败路径](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2549)、[复判和转移](../../../raw/current/scripts/componentutil.lua#L1546-L1579)、[死亡消蚀](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L475-L478)

## 验证记录

- 2026-11-22，Steam buildid 26474873。核对活体和尸体的图装配、选招与生效帧、引导中断、离场、清云和死亡结算分支。
- 未展开全部共同状态、动画包帧长和尸体被啃或自然衰败后的处理。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
