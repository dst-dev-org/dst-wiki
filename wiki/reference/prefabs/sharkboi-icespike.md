---
title: "鲨鱼冰刺与出刺排程"
created: "2026-11-21"
updated: "2026-11-22"
type: prefab
summary: "大霜鲨召唤两列冰刺，出刺会击退玩家、清理部分地面目标和抛散物。冰刺出现后可采矿，末击来源决定掉冰表。"
aliases: ["sharkboi_icespike", "sharkboi_icetunnel_fx", "鲨鱼冰刺", "大霜鲨冰刺", "鲨鱼冰刺掉冰", "鲨鱼冰刺怎么挖", "鲨鱼冰刺生成", "双列出刺"]
tags: [prefab, mechanism, loot]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/sharkboi_icespike.lua", "stategraphs/SGsharkboi.lua", "components/workable.lua", "components/lootdropper.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 鲨鱼冰刺与出刺排程

## 快速判断

- 冰刺会在出地时击退玩家，普通与大型都能采矿，末击来源决定掉落表。见[出刺击退与挖掘](#出刺击退与挖掘)。
- 查询大霜鲨召唤的两列、提前终止与大型末刺见[双列出刺排程](#双列出刺排程)。

## 鲨鱼冰刺

`sharkboi_icespike` 的简中实显是「冰」。这里指 [[reference/prefabs/sharkboi#冰刺冲锋与冰场装饰|大霜鲨召出的地面障碍]]。小型三种造型碰撞半径都是 0.8，大型为 1.4。生成时排一次零延时范围处理，并有短命的推挤碰撞体。3 帧后才添加采矿组件。[注册](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L491)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L349400-L349402)、[大霜鲨简中名](../../../raw/current/scripts/languages/chinese_s.po#L349395-L349397)、[大小](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L28-L40)、[临时碰撞体](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L210-L235)、[大号碰撞](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L238-L257)、[零延时和采矿](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L320-L350)

### 出刺击退与挖掘

- 范围处理在对应半径加 0.5 内搜合格对象。玩家触发击退，强度倍率 0.3，小刺强制使用落地参数。此回调没有直接扣玩家生命。实物冰会被删，其余场地物可依 `workable` 或 `pickable` 的条件触发破坏、采收，尝试破坏的合法动作包括砍、挖、锤、采矿。两列共用的记号表使前一根已处理的对象不再受这一路处理。另一次散物扫描可反复抛同一物，并移除实物冰。[候选与去重](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L89-L142)、[散物分支](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L144-L156)、[共享记号](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L468-L484)、[工作组件执行](../../../raw/current/scripts/components/workable.lua#L73-L77)
- 小刺采矿工作量为 4/3，大刺为 8/3，剩余工作量改变破损外观。普通挖尽固定给 1 个[[reference/prefabs/ice|冰块]]，另有 75% 基础机会多一个。末击作业者带 `groundspike` 或 `shark` 时，改为只掷一次 25% 基础概率。不到 100% 的几率可受适用作业者运气影响。挖尽关碰撞、退出持久化，借用[[reference/prefabs/sharkboi_swipe_fx|鲨鱼破冰的动画资源]]，在动画队列结束时移除。[掉落表](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L17-L24)、[破损与终结](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L158-L208)、[采矿数值](../../../raw/current/scripts/tuning.lua#L6995-L6996)、[运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[分条结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)
- 存档记造型。出刺扫描仍未执行时，记待处理标志，读档保留构造排程。扫描已执行的冰刺读档跳过重复扫描并即时开采矿，符合范围的既有挖掘进度会恢复。[保存与读回](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L273-L307)

## 双列出刺排程

`sharkboi_icetunnel_fx` 是同厂的隐形排程实体，无独立简中名。大霜鲨的 `ice_summon` 第 35 帧在身前生成该实体并给定朝向，招式被打断且排程仍有效时移除它。它分别推进左右两列，每列最多 20 根。先校验下一个地皮位置，遇到不可通行地皮或达到数量上限时，若已有排到的冰刺便把末根设为大型。两列排完后移除排程实体。先前已经生成的冰刺由各自工厂继续处理。[宿主第 35 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1120-L1132)、[正常结束和打断](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1143-L1157)、[上限与双列结束](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L363-L381)、[生成和下一步](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L386-L429)、[地皮检查与末根](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L432-L457)、[两列任务](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L459-L487)、[注册](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L492)

## 验证记录

- 2026-11-21 源码审阅（Steam build 26474873）。核对冰刺和出刺排程的注册、简中名、战斗出刺、范围处理、采矿、掉落和读档。
- 未穷举其他对象对击退或采收的响应。未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
