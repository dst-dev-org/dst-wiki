---
title: "鲨鱼冰刺与出刺排程"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "大霜鲨从池中取双列冰刺排程。查中断回收、出刺击退、采矿与末击标签决定的掉冰概率。"
aliases: ["sharkboi_icespike", "sharkboi_icetunnel_fx", "鲨鱼冰刺", "大霜鲨冰刺", "鲨鱼冰刺掉冰", "鲨鱼冰刺怎么挖", "鲨鱼冰刺生成", "双列出刺"]
tags: [prefab, mechanism, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sharkboi_icespike.lua", "stategraphs/SGsharkboi.lua", "components/workable.lua", "components/lootdropper.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/sharkboi.lua", "util/pool.lua", "prefabs/sharkboi_arena_shadow.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鲨鱼冰刺与出刺排程

## 快速判断

- 冰刺会在出地时击退玩家，普通与大型都能采矿，末击来源决定掉落表。见[出刺击退与挖掘](#出刺击退与挖掘)。
- 查询大霜鲨召唤的两列、提前终止与大型末刺见[双列出刺排程](#双列出刺排程)。

## 鲨鱼冰刺

`sharkboi_icespike` 的简中实显是「冰」。这里指 [[reference/prefabs/sharkboi#冰刺冲锋与冰场装饰|大霜鲨召出的地面障碍]]。小型三种造型碰撞半径都是 0.8，大型为 1.4。生成时排一次零延时范围处理，并有短命的推挤碰撞体。3 帧后才添加采矿组件。[注册](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L514)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L352105-L352107)、[大霜鲨简中名](../../../raw/current/scripts/languages/chinese_s.po#L352100-L352102)、[大小](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L28-L40)、[临时碰撞体](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L211-L236)、[大号碰撞](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L239-L258)、[零延时和采矿](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L321-L351)

### 出刺击退与挖掘

- 范围处理在对应半径加 0.5 内搜合格对象。玩家触发击退，强度倍率 0.3，小刺强制使用落地参数。此回调没有直接扣玩家生命。实物冰会被删，其余场地物可依 `workable` 或 `pickable` 的条件触发破坏、采收，尝试破坏的合法动作包括砍、挖、锤、采矿。两列共用的记号表使前一根已处理的对象不再受这一路处理。另一次散物扫描可反复抛同一物，并移除实物冰。[候选与去重](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L89-L142)、[散物分支](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L144-L156)、[共享记号](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L465-L481)、[工作组件执行](../../../raw/current/scripts/components/workable.lua#L73-L77) [额外半径](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L64) 出刺扫描排除 `NOCLICK`，因此不会挖出带该标签的竞技场暗影。大霜鲨自身的 [范围掘地](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L256-L301) 可选中这类暗影，仍受[作业倍率](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L110-L121)限制。[暗影标签](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L188-L189)
- 小刺采矿工作量为 4/3，大刺为 8/3，剩余工作量改变破损外观。普通挖尽固定给 1 个[[reference/prefabs/ice|冰块]]，另有 75% 基础机会多一个。末击作业者带 `groundspike` 或 `shark` 时，改为只掷一次 15% 基础概率。不到 100% 的几率可受适用作业者运气影响。挖尽关碰撞、退出持久化，借用[[reference/prefabs/sharkboi_swipe_fx|鲨鱼破冰的动画资源]]，休眠或收到 `animqueueover` 时移除。[掉落表](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L17-L24)、[破损与终结](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L158-L209)、[采矿数值](../../../raw/current/scripts/tuning.lua#L7013-L7014)、[运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[分条结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)
- 存档记造型。出刺扫描仍未执行时，记待处理标志，读档保留构造排程。扫描已执行的冰刺读档跳过重复扫描并即时开采矿，符合范围的既有挖掘进度会恢复。[保存与读回](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L274-L308)

## 双列出刺排程

`sharkboi_icetunnel_fx` 是同厂的非联网隐形排程实体，本版简中名称表未检出对应键。主模拟每只大霜鲨各有一个排程池。`ice_summon` 第 35 帧取用排程，在身前 1 单位设位置与朝向。正常播完转 `torpedo_pre`，左右任务继续。提前离态时，只把仍有效且带池的排程交回，回收回调清掉匹配的状态引用并调用 `StopFx()` 取消剩余任务。已经生成的冰刺各自留在场中。[宿主建池与回收](../../../raw/current/scripts/prefabs/sharkboi.lua#L671-L696) [从池取用](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L404-L406) [第 35 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1258-L1270) [正常结束和打断](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1281-L1298) [任务取消](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L484-L493)

初建和复用都经 `RestartFx()` 建立两列周期任务，共用这一轮的目标表。每列先排下个可通行位置，下一次推进时生成实物，最多 20 根。遇不可通行地皮或达到上限时，把本次已生成的末根设为大型。两列都结束后，有池的排程回收，无池独立生成的才移除。自行重启前要先停止旧任务。[上限与双列结束](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L364-L386) [生成和下一步](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L391-L434) [地皮检查与末根](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L437-L462) [任务与构造](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L464-L510) [复用回调](../../../raw/current/scripts/util/pool.lua#L86-L101) [注册](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L515)

## 验证记录

- 2026-11-21 源码审阅（Steam build 26474873）。核对冰刺和出刺排程的注册、简中名、战斗出刺、范围处理、采矿、掉落和读档。
- 未穷举其他对象对击退或采收的响应。未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。

- 2026-12-20 按 Steam buildid 27519578 核对。排程中断归池会停双列任务，不清已生成的冰刺。groundspike 或 shark 末击改掷一次 15% 基础概率，挖尽后休眠也可移除。冰刺出地排除带 NOCLICK 的暗影。仅静态核对，未实机测试。
