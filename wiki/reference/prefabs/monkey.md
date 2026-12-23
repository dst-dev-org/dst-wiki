---
title: "穴居猴（monkey）"
created: "2026-11-22"
updated: "2026-12-20"
type: "prefab"
summary: "查穴居猴怎样从桶放出与回巢、何时进入或退出梦魇形态，以及它如何跟人、协同索敌和按形态结算掉落。"
aliases: ["monkey", "穴居猴", "Splumonkey", "梦魇穴居猴", "暗影穴居猴", "穴居猴变身", "穴居猴回桶"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/monkey.lua, prefabs/cave.lua, prefabs/monkeybarrel.lua, prefabs/shadow_trap.lua, prefabs/corpses_defs.lua, prefabs/monkeyqueen.lua, components/childspawner.lua, components/homeseeker.lua, components/health.lua, components/inventory.lua, components/lootdropper.lua, components/periodicspawner.lua, components/timer.lua, components/combat.lua, stategraphs/commonstates.lua, entityscript.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 穴居猴（monkey）

## 快速判断

洞穴活体 `monkey` 的简中名是穴居猴。普通形态和梦魇形态切换的是同一个实体，共用[[reference/stategraphs/SGmonkey|穴居猴状态图]]，分别装配[[reference/mechanisms/ai/monkeybrain|普通与梦魇行为树]]。月亮码头的火药猴注册为 `powder_monkey`，[[reference/prefabs/monkeyqueen|月亮码头女王]]注册为 `monkeyqueen`。 [穴居猴注册](../../../raw/current/scripts/prefabs/monkey.lua#L529) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348325-L348327) [图与脑挂载](../../../raw/current/scripts/prefabs/monkey.lua#L492-L493) [火药猴译名](../../../raw/current/scripts/languages/chinese_s.po#L350065-L350067) [女王注册](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L199)

## 出桶、回巢与警戒

- 洞穴依赖列包含穴居猴和穴居猴桶，[[reference/prefabs/monkey-island-landmarks#穴居猴桶|穴居猴桶]]用 `childspawner` 放出 `monkey`，成功才从内池扣一并登记出巢。登记时写家坐标 `knownlocations.home`，另外用 `homeseeker.home` 指向桶实体。锤击桶会把工人传给放出流程，成功生成的猴尝试设其为敌。地震预警或桶收到危险时停日常出巢，向在外的猴分别请求回家动作并派 `gohome`。实际被桶接纳时尝试丢出库存与装备、移除活体并加一名内池住客。 [洞穴依赖](../../../raw/current/scripts/prefabs/cave.lua#L31-L35) [桶的住客接线](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L180-L199) [出生记账](../../../raw/current/scripts/components/childspawner.lua#L615-L632) [受击放出](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L56-L64) [出生设敌](../../../raw/current/scripts/components/childspawner.lua#L554-L573) [家归属](../../../raw/current/scripts/components/childspawner.lua#L457-L475) [回家请求](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L71-L81) [危险监听](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L210-L228) [直接请求](../../../raw/current/scripts/components/homeseeker.lua#L40-L50) [归巢丢物](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L97-L101) [入池结算](../../../raw/current/scripts/components/childspawner.lua#L668-L715)
- 从梦魇切回普通时才注册世界 `entity_death` 监听，工厂初建普通猴时未接这条监听，再变梦魇会移除。收到由带 `player` 标签的施害者杀死带 `monkey` 标签实体的事件时，监听者各自延迟不足 1 秒尝试丢库存，保留装备；若还有桶引用便向桶派危险事件。监听按事件标签判定，无同桶或距离过滤。 [丢物与危险](../../../raw/current/scripts/prefabs/monkey.lua#L185-L200) [形态注册与移除](../../../raw/current/scripts/prefabs/monkey.lua#L264-L303) [工厂接线](../../../raw/current/scripts/prefabs/monkey.lua#L492-L524) [世界死亡数据](../../../raw/current/scripts/components/health.lua#L584-L592) [保留装备参数](../../../raw/current/scripts/components/inventory.lua#L1873-L1916)
- 每 10 秒检查好奇跟随。好奇开启、无纠缠对象且无战斗目标时，随机顺序检查严格 25 距离内的可见玩家，基础概率 15%，背包有生或熟[[reference/prefabs/cave-banana-living-marsh-trees|洞穴香蕉]]时是 60%，并经该玩家的运气判定。对象移除或 120 秒到期会清引用。受击尝试设敌，清纠缠，并向半径 30 内其它有战斗组件的 `monkey` 标签对象建议目标。自己与被通知者各自重排 55–65 秒清敌任务，即使建议未采纳也重排。 [纠缠维护](../../../raw/current/scripts/prefabs/monkey.lua#L33-L49) [跟随抽样](../../../raw/current/scripts/prefabs/monkey.lua#L138-L166) [玩家距离](../../../raw/current/scripts/simutil.lua#L143-L156) [概率](../../../raw/current/scripts/tuning.lua#L9437-L9438) [受击与分享](../../../raw/current/scripts/prefabs/monkey.lua#L111-L136) [定时接线](../../../raw/current/scripts/prefabs/monkey.lua#L492-L508)

- 活体另用自身的周期生成组件尝试产粪。通常以 200 至不足 600 秒排下一次生成，完成仍查附近地上的同类物品：半径 20 内已有 2 份，或有一份严格小于 15，都可拒绝生成。作祟反应也调用尝试生成接口。 [猴体装配](../../../raw/current/scripts/prefabs/monkey.lua#L466-L471) [排程](../../../raw/current/scripts/components/periodicspawner.lua#L85-L102) [密度与间距](../../../raw/current/scripts/components/periodicspawner.lua#L126-L180) [作祟回调](../../../raw/current/scripts/prefabs/monkey.lua#L385-L388) [作祟接线](../../../raw/current/scripts/prefabs/monkey.lua#L517-L518)

## 梦魇转换与掉落

| 入口 | 实际效果 |
|---|---|
| 洞穴梦魇周期 | 在未强制变身时，世界 `nightmarephase` 或区域变化触发检查。阶段为 `wild` 或 `dawn` 且当前区域有 `Nightmare` 标签才可进入梦魇。已变身时，阶段仍在这两者中，单纯离开区域不会恢复。阶段转出时恢复普通。 [阶段判定](../../../raw/current/scripts/prefabs/monkey.lua#L314-L320) [阶段与区域](../../../raw/current/scripts/prefabs/monkey.lua#L366-L383) [接线](../../../raw/current/scripts/prefabs/monkey.lua#L510-L511) |
| 暗影陷阱 | [[reference/prefabs/shadow_trap|暗影陷阱]]会给合格目标派 `ms_forcenightmarestate`。活体收到持续时间才处理。已有 `forcenightmare` 只可能延长至来值，新计时才设置强制战利品并在需要时切形态。到期时若仍在 `wild` 或 `dawn` 且自身带梦魇标签，保留形态并撤去强制额外掉落，这一步不查区域。其它情况下，在场且未模拟休眠的忙碌猴若无 `sleeping` 会延后 1 秒，否则恢复普通。计时器及形态标志均可存读，读档先判强制定时器。 [陷阱派发](../../../raw/current/scripts/prefabs/shadow_trap.lua#L140-L164) [接收与到期](../../../raw/current/scripts/prefabs/monkey.lua#L322-L364) [恢复](../../../raw/current/scripts/prefabs/monkey.lua#L390-L403) [计时器存读](../../../raw/current/scripts/components/timer.lua#L122-L142) |
| 形态与阵营 | 梦魇加 `nightmare`、`shadow_aligned`，换梦魇脑、动画与酸浸倍率，清战斗目标、纠缠和受击清敌任务，关闭当时的好奇。普通形态恢复正常动画、倍率和好奇，清战斗目标。主动重选每秒调用，只有梦魇搜索 20 内可成为战斗目标的角色或怪物，排除玩家鬼魂与 `npcstalker`。留敌回调本身恒真，战斗组件仍做通用检查。 [两态切换](../../../raw/current/scripts/prefabs/monkey.lua#L264-L303) [重选及保留](../../../raw/current/scripts/prefabs/monkey.lua#L168-L183) [战斗装配](../../../raw/current/scripts/prefabs/monkey.lua#L456-L464) [通用留敌](../../../raw/current/scripts/components/combat.lua#L309-L343) |
| 死亡战利品 | 普通固定小肉、洞穴香蕉各一。梦魇保留这两项并加一胡须，另以 50% 基础概率掉噩梦燃料，有效死亡施害者的运气可修正此概率。强制梦魇使用同一概率表，再额外固定一噩梦燃料。死亡态入场调用通用结算，能成尸时把这张表的结果存入尸体，否则现场掉出。 [掉落表](../../../raw/current/scripts/prefabs/monkey.lua#L23-L31) [普通表与梦魇选表](../../../raw/current/scripts/prefabs/monkey.lua#L264-L311) [运气修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [概率抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) [入态调用](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1466) [掉落或存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200) [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1224-L1233) |

## 验证记录

- 源码审阅为 Steam build 26474873，覆盖 `monkey` 装配、猴桶所有权与回收、好奇和协同、梦魇转换和战利品。
- 游戏未运行。未走查各洞穴布局、通用成尸设定全表和月亮码头海盗。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
