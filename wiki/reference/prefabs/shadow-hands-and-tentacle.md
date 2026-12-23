---
title: "暗影之手、恐惧之手与暗影触手"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查两种手的生成、灯火预约与驱散，以及普通暗影触手与守护者暗影触手各自的生成、攻击和退场。"
aliases: ["shadowhand", "shadowhand_shrouded", "shadowtentacle", "bigshadowtentacle", "暗影之手", "恐惧之手", "暗影触手", "守护者暗影触手", "影子手怎么赶走", "暗影触手怎么召唤"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowhand.lua", "prefabs/shadowtentacle.lua", "prefabs/bigshadowtentacle.lua", "prefabs/minotaur.lua", "components/shadowhandspawner.lua", "prefabs/charlie_boss_trial.lua", "prefabs/lightsout_trial.lua", "components/playerprox.lua", "components/combat.lua", "simutil.lua", "components/locomotor.lua", "entityscript.lua", "actions.lua", "prefabs/queen_torch.lua", "prefabs/ruins_bat.lua", "prefabs/slingshotammo.lua", "prefabs/merm.lua", "prefabs/wurt.lua", "stategraphs/SGshadowtentacle.lua", "stategraphs/SGbigshadowtentacle.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影之手、恐惧之手与暗影触手

## 快速判断

暗影之手 `shadowhand` 和恐惧之手 `shadowhand_shrouded` 都用 Prefab 的动作回调和任务驱动，各自带一条[[reference/prefabs/shadowhand_arm|伸缩手臂]]。暗影触手 `shadowtentacle` 是另一工厂的短命战斗实体，由武器、弹药和沼泽技能召出，靠[[reference/stategraphs/SGshadowtentacle|状态图]]完成攻击。 [手的装配与注册](../../../raw/current/scripts/prefabs/shadowhand.lua#L306-L349) · [触手构造与注册](../../../raw/current/scripts/prefabs/shadowtentacle.lua#L44-L73) · [两种手的译名](../../../raw/current/scripts/languages/chinese_s.po#L351929-L351937) [触手译名](../../../raw/current/scripts/languages/chinese_s.po#L351969-L351972)

守护者暗影触手 `bigshadowtentacle` 是远古守护者大血滴生出的独立战斗实体，由 `combat` 主动索敌，`SGbigshadowtentacle` 负责出手。普通触手的 `owner` 返还仇恨逻辑属于普通触手状态图。[守护者触手构造与注册](../../../raw/current/scripts/prefabs/bigshadowtentacle.lua#L80-L102) · [正式译名](../../../raw/current/scripts/languages/chinese_s.po#L342180-L342182) · [普通触手的仇恨回调](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L13-L25)

## 两种手的生成与预约

- 夜间[[reference/components/shadowhandspawner|世界调度器]]按人启停。已有在册实体、角色年龄不足 4 天，或身在自带手控制器的指定宝库／中庭房间时顺延。随后仅理智模式的比例 `≤0.75` 过门，若玩家所在平台带 `boat`，以船体半径围绕船心从修补片或结构候选中检查，至少要找到修补片、带桅杆组件、带锚组件或可特殊熄灭的燃具之一，才按船 GUID 查 `_boats`。已有登记便顺延，本轮不退回火路；未登记才放海上 marker。普通火路在 60 内找有对应燃料标签的火，排除可装备与暗影火。每个火源最多记 2 只，落点取火的最大光照半径，取不到时用半径 8。每次扇搜最多试 12 个方向，要求照度 `≤0.1`、可通行且离洞。生成后把手登记到玩家和火焰，手实际移除才注销；`_boattargets` 另外按 Wavey Jones 的动作对象 GUID 预约，生成 marker 时不读该表。 [上限和玩家门](../../../raw/current/scripts/components/shadowhandspawner.lua#L13-L18) [船上候选](../../../raw/current/scripts/components/shadowhandspawner.lua#L80-L101) · [筛选](../../../raw/current/scripts/components/shadowhandspawner.lua#L103-L161) · [找火与落点](../../../raw/current/scripts/components/shadowhandspawner.lua#L164-L205) · [扇搜实现](../../../raw/current/scripts/simutil.lua#L294-L325) · [注销](../../../raw/current/scripts/components/shadowhandspawner.lua#L38-L72) · [昼夜启停](../../../raw/current/scripts/components/shadowhandspawner.lua#L209-L255) · [动作对象预约](../../../raw/current/scripts/components/shadowhandspawner.lua#L288-L302) · [光照门](../../../raw/current/scripts/tuning.lua#L106)
- 宝库熄灯试炼也会生成普通手。辅助尚未用过、附近有通过筛选的玩家，且破损火炬的机器仍开着时，会尝试落点，再用 `TURNOFF` 指向它。查理试炼每秒遍历中庭房间玩家尝试生成恐惧之手，控制器总计至多 3 只。它在每位玩家 16 内找未预约的目标，接受仍燃烧且有燃料组件的火把、带燃料标签的火、已打开的灯和剩余的星体候选。手落在竞技场边缘，目标有机器组件才覆盖为 `TURNOFF`。登记与对象预约等手实际移除才释放，停用控制器时先停调度，再调用消散。 [宝库触发](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L242-L301) · [竞技场边缘](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L250-L289) · [灯火筛选](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L292-L329) · [登记与启停](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L331-L383) · [实际释放](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1106-L1118) · [限制](../../../raw/current/scripts/tuning.lua#L9738-L9741)

## 追火、赶走与熄灯

- `SetTargetFire` 只在未绑定、目标非空且尚未消散时接纳。手臂留在出生点，朝火并拉向移动的手。近远组件用默认任意玩家模式。任一可见玩家距手严格小于 2 时触发 `Retreat`，以速度参数 −8 倒退向手臂缓冲 `GOHOME`，到达并收到 `startaction` 就消散；在这之前若严格小于 6 的范围内已无可见玩家，清退路并等 2 到不足 5 秒再爬。两个距离检查默认不筛生死。恐惧之手出生调值步速 3，但真正爬行动作将两型步速都写成 2；恐惧之手本体负理智光环使用较大档。 [绑定与近远回调](../../../raw/current/scripts/prefabs/shadowhand.lua#L159-L201) · [爬、退和重来](../../../raw/current/scripts/prefabs/shadowhand.lua#L99-L143) · [距离切换](../../../raw/current/scripts/components/playerprox.lua#L44-L60) [默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143) [玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L81) [远距检查](../../../raw/current/scripts/simutil.lua#L159-L172) · [无状态图的动作派发](../../../raw/current/scripts/entityscript.lua#L1674-L1683) · [两型构造](../../../raw/current/scripts/prefabs/shadowhand.lua#L314-L344) [步速调值](../../../raw/current/scripts/tuning.lua#L9738-L9739)
- 到目标开始动作才播放抓取，先撤近远组件、距离任务和火源相关事件监听，再等 17 帧执行缓冲动作。普通燃烧目标有剩余燃料时减一档，否则尝试真正熄灭。未燃烧但其燃料组件允许特殊熄灭且非空时，也减一档，该分支未返回真。机器仍开才关。星体分支先对当时有效的缓冲目标调用 `ForceExtinguish`，再尝试通用动作。无论通用动作成功与否，执行回调会倒退并在动画事件移除。抓取等待仍保留手臂入光与天亮的消散入口。 [抓取与结算](../../../raw/current/scripts/prefabs/shadowhand.lua#L50-L96) · [火源动作](../../../raw/current/scripts/actions.lua#L2880-L2891) · [关机动作](../../../raw/current/scripts/actions.lua#L3299-L3305) · [执行缓冲](../../../raw/current/scripts/entityscript.lua#L1687-L1718)
- 尚在追火时，火源熄灭、关机、星体被杀、拿进库存或移除可按其监听消散。每 0.5 秒另查火离固定起点的水平平方距离严格 `>2000`，也以手的当前位置查[[reference/prefabs/queen-torch|女王火炬]]光域。手臂入光和天亮可消散。消散先停移动并取消任务、播放两段受惊动画，手的 `animover` 才移除；最终清声音和手臂。两型都不存档。 [事件接线及距离](../../../raw/current/scripts/prefabs/shadowhand.lua#L145-L201) · [火炬查找](../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) · [消散](../../../raw/current/scripts/prefabs/shadowhand.lua#L22-L48) · [移除清理](../../../raw/current/scripts/prefabs/shadowhand.lua#L203-L209) · [手臂光阈](../../../raw/current/scripts/prefabs/shadowhand.lua#L225-L231) · [天亮和存档](../../../raw/current/scripts/prefabs/shadowhand.lua#L314-L330)

## 暗影触手的召唤和退出

- [[reference/prefabs/ruins-bat|铥矿棒]]攻击回调按基础 20% 走幸运掷点；[[reference/prefabs/slingshot-ammo|铥矿弹药]]通常按基础 50% 掷点，魔法增幅命中附近还有合格敌人时对主目标直接尝试，另可给附近目标加触手。沃特及使用沃特技能的鱼人守卫攻击时，须有暗影阵营技能、通过基础 50% 的幸运掷点，且攻击者脚下是暗影沼泽，才尝试生成。四路都先找避洞落点，再写 `owner` 和尝试设目标；守卫分支由领袖掷点，触手的 `owner` 是守卫。 [武器](../../../raw/current/scripts/prefabs/ruins_bat.lua#L33-L57) · [弹药](../../../raw/current/scripts/prefabs/slingshotammo.lua#L111-L186) · [沃特](../../../raw/current/scripts/prefabs/wurt.lua#L451-L475) · [守卫](../../../raw/current/scripts/prefabs/merm.lua#L1261-L1288) · [掷点参数](../../../raw/current/scripts/tuning.lua#L9366-L9368) [沼泽参数](../../../raw/current/scripts/tuning.lua#L8317)
- 实体有 500 生命、34 基础伤害、攻击距离参数 2 和 2 秒攻击周期，带负理智光环。图按外部设置的敌人出土，击打时尝试把受击者对触手的仇恨返给可被其锁定的 `owner`。正常收招可以提前离场，构造则总排 9 秒移除，不存档；内置掉落表为空。 [本体配置](../../../raw/current/scripts/prefabs/shadowtentacle.lua#L44-L68) · [战斗调值](../../../raw/current/scripts/tuning.lua#L1186-L1190) · [返还仇恨](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L13-L25) · [收招](../../../raw/current/scripts/stategraphs/SGshadowtentacle.lua#L98-L107)

## 守护者暗影触手的血滴生成与攻击

- [[reference/prefabs/minotaur|远古守护者]]在生命低于 60% 时可由 `OnAttacked` 启动每 0.2 秒的检查，工厂初始任务也调用该回调。大血滴仍须命中概率且生成中心 5 范围内已有触手少于 5，然后在半径 4 的位置落下。大血滴在第 21 帧于原位生成触手并推 `arrive`，触手独立选敌。附近数量门只数现存触手，已经落下的血滴可继续出触手，实际数量可超过 5。小血滴走单独的特效分支。[血量阈值](../../../raw/current/scripts/prefabs/minotaur.lua#L78) · [周期与掷点](../../../raw/current/scripts/prefabs/minotaur.lua#L166-L196) · [初始任务](../../../raw/current/scripts/prefabs/minotaur.lua#L582-L584) · [生成与计数](../../../raw/current/scripts/prefabs/minotaur.lua#L298-L339) · [大血滴任务](../../../raw/current/scripts/prefabs/minotaur.lua#L716-L733)
- 主模拟构造挂 `combat`、冻结、理智光环和检查组件，装实际 `SGbigshadowtentacle`，由组件每 0.5 秒在距离参数 4 内找候选。候选须可见、活着、有 `_combat` 与 `_health`，排除 `minotaur` 和同注册，接受以该触手为目标或带 `animal`、`character`、`monster` 之一的实体，并排除处于 `hiding` 态的非玩家。留敌另用距离 6，要求目标有效、可见且活着。基础伤害 60、攻击／命中距离参数 4，配置攻击周期 2 秒。[索敌与留敌](../../../raw/current/scripts/prefabs/bigshadowtentacle.lua#L8-L37) · [选首个可见候选](../../../raw/current/scripts/simutil.lua#L31-L42) · [构造](../../../raw/current/scripts/prefabs/bigshadowtentacle.lua#L66-L102) · [调值](../../../raw/current/scripts/tuning.lua#L1187-L1202) · [距离装配](../../../raw/current/scripts/components/combat.lua#L146-L149)
- 空闲态通过 `TryAttack` 才进前摇，前摇调用 `StartAttack`。随后每轮攻击动画的第 7、17 帧各尝试一次 `DoAttack()`，读取当时的战斗目标并另判可命中与命中距离。动画队列结束时若仍有目标便直接重入攻击态，所以配置的 2 秒门用于起手，循环并未逐击再过这道门。[状态图](../../../raw/current/scripts/stategraphs/SGbigshadowtentacle.lua#L47-L105) · [起手门](../../../raw/current/scripts/components/combat.lua#L780-L795) · [命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1096) · [实际目标](../../../raw/current/scripts/components/combat.lua#L1120-L1149)
- 出生排 30 秒检查，当时为 `idle` 才推 `leave`，动画结束移除，否则再等 30 秒检查。攻击轮末失去目标会改走 `attack_post`，收招动画结束也移除。构造没有生命、掉落组件或行为树，两个退场路径都直接移除。[检查与构造](../../../raw/current/scripts/prefabs/bigshadowtentacle.lua#L39-L45) · [主模拟组件](../../../raw/current/scripts/prefabs/bigshadowtentacle.lua#L73-L100) · [空闲撤离](../../../raw/current/scripts/stategraphs/SGbigshadowtentacle.lua#L32-L45) · [收招](../../../raw/current/scripts/stategraphs/SGbigshadowtentacle.lua#L98-L119)

## 验证记录

- Steam build 26797476 静态核验守护者触手注册、血滴门、索敌、命中与两条退场路径，普通触手及两种手的既有来源按双版本比对复用。
- 未运行游戏，未核黑暗取样、网络动画、即时动作竞争或守护者触手的跨存档恢复。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
