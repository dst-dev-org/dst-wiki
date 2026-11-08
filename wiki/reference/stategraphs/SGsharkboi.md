---
title: "大霜鲨状态图（SGsharkboi）"
created: "2026-11-22"
updated: "2026-11-22"
type: stategraph
summary: "查大霜鲨近战三段判伤、召冰刺第 35 帧、鱼雷冲锋与潜钻的状态分工，以及 1 点生命时投降和发礼的执行时机。"
aliases: ["SGsharkboi", "大霜鲨状态图", "大霜鲨普攻帧", "大霜鲨召冰刺", "大霜鲨鱼雷冲锋", "大霜鲨潜钻", "大霜鲨投降帧", "大霜鲨发礼帧"]
tags: [state-machine, creature, lifecycle]
dst_build: "steam-buildid:26474873"
sources: ["stategraphs/SGsharkboi.lua", "prefabs/sharkboi.lua", "prefabs/sharkboi_icespike.lua", "components/combat.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大霜鲨状态图（SGsharkboi）

## 快速判断

- [[reference/prefabs/sharkboi|大霜鲨]]在主模拟安装 `SGsharkboi`，图内名 `sharkboi`，初态 `idle`。状态图收到 `doattack` 后，按当前状态和招式冷却决定能否入招。见[选招与近战三连](#选招与近战三连)。[宿主](../../../raw/current/scripts/prefabs/sharkboi.lua#L778-L787)、[图定义](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2486)、[事件](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L139-L143)
- 查出刺范围、冲锋判伤与中断见[召冰刺与鱼雷冲锋](#召冰刺与鱼雷冲锋)，查鳍态出地、落点与打断见[潜钻、鳍态与再跳](#潜钻鳍态与再跳)。帧数以各状态的 `FrameEvent` 为准，秒数单独注明。[召刺执行](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1120-L1156)、[潜钻落地](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1689-L1756)
- 查低生命转移与交易实际执行时点见[投降与发礼](#投降与发礼)。行为树负责提交追击与攻击尝试，场地进度由世界管理器接管。[投降事件](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L131-L143)、[发礼执行](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L667-L683)、[[reference/mechanisms/ai/sharkboibrain|行为树]]、[[reference/prefabs/sharkboi#生成与缩冰|场地进度]]

## 关键流程

### 选招与近战三连

- 全图 `doattack` 要求不 `busy` 且生命高于下限，传事件目标给 `ChooseAttack`，缺目标时回取战斗组件的目标，并丢弃无效目标。鳍态优先转入跃出链，移动中先过 `fin_stop`。站立态看 `torpedo_cd`，无计时转 `ice_summon`，否则无 `standing_dive_cd` 时转站姿跳钻。两个计时都在且有目标位于 4.5 加目标碰撞半径以内，才转 `attack1`。[事件与选招](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L55)、[全图门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L139-L143)、[鳍态停步](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2082-L2117)、[范围配置](../../../raw/current/scripts/tuning.lua#L6982-L6986)
- `hit` 有自己的 `doattack`。仍忙且没有排好的恢复态时可存事件目标，第 11 帧先判断投降，再续预定恢复态，再尝试用暂存目标选招。最后一支若选招失败且站姿跳钻计时尚在，缩短该计时，减量默认是 24 秒的五分之一，剩余不足则清掉。[受击状态事件与第 11 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L774-L824)、[计时配置](../../../raw/current/scripts/tuning.lua#L6985-L6986)

| 状态 | 本态执行 | 后续门禁与证据 |
|---|---|---|
| `attack1` | 进态用有效目标定朝向。第 12 帧 `StartAttack` 并落挥击表现，第 16 帧扫描范围尝试命中。 | 动画结束时先查有效的暂存目标，再查不同于暂存目标的当前战斗目标。选中条件是大霜鲨朝向与目标方位的夹角严格小于 120°。选中转 `attack2`，否则收招。[角差判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L447-L454)、[第一段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L834-L876) |
| `attack2` | 进态 `StartAttack` 并落反手表现，第 4 帧扫描范围尝试命中。 | 动画结束时按相同顺序检查有效目标，夹角门槛收窄为严格小于 60°。选中转 `attack2_delay`，否则收招。[第二段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L905-L943)、[角差判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L447-L454) |
| `attack2_delay` → `attack3` | 延迟态向有效暂存目标小幅修正朝向。第三段开头 `StartAttack` 并前冲，第 12 帧扫描范围，向通过战斗筛选的对象尝试命中并附击退请求。 | 第 19 帧加 `caninterrupt`，第 24 帧解除 `busy`，退出清理冲刺速度。[转向与第三段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L972-L1079) |

每段在执行帧按当前位置与朝向重扫候选，先处理作业对象，再处理战斗对象。战斗扫描中心在大霜鲨身前 2 个单位，候选到中心的平面距离须小于 `3.5 + 目标碰撞半径`。`SWIPE_ARC = 240` 用于计算弦线阈值，候选相对扫描中心的前向投影须大于 `3.5 × cos(240° / 2)`，约为 −1.75。处在扫描中心正后 1 个单位的候选也能通过这两项几何筛选。战斗对象还要满足 `_combat`、有效性和 `combat:CanTarget` 等门禁，随后才尝试 `DoAttack`。实际伤害见 [[reference/components/combat#伤害与事件顺序|战斗结算]]。[参数](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L383-L385)、[作业与战斗分工](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L360-L363)、[候选筛选与攻击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L172-L225)

### 召冰刺与鱼雷冲锋

1. `ice_summon` 为 `busy`，带 `candefeat`、`torpedoready`。进入时记有效目标和位置，前摇向仍有效的目标位置有限度转向。第 35 帧清空暂存目标，按大霜鲨此时的位置与朝向在前方 1 个单位生成 `sharkboi_icetunnel_fx`。第 42 帧解除 `noelectrocute`，第 58 帧加 `caninterrupt`。正常动画结束转 `torpedo_pre`，不传目标，沿现有朝向准备。[前摇、布点与转态](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1083-L1149)
2. 排程实体推进两列 [[reference/prefabs/sharkboi-icespike#双列出刺排程|地面冰刺]]，每根冰刺自己的零延时回调处理出地目标。玩家分支发 `knockback`，直接战斗伤害另在宿主招式结算。召唤状态异常退出时若排程仍有效则移除；已生成的冰刺有各自的工厂流程。[退出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1152-L1157)、[实际生成](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L386-L393)、[排程与去重](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L459-L484)、[出地回调](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L104-L156)、[工厂排程](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L340-L356)
3. `torpedo_jump` 进态才调用 `StartAttack`、开启默认 20 秒 `torpedo_cd`、关角色碰撞并创建已处理集合。起跳每次更新尝试扫范围及作业，正常过渡把集合交给 `torpedo`。冲锋环每次更新用带掘地分支的范围扫描，沿路另放冰犁和拖尾。掘地支路可以破坏合格工作物、采收及抛散物，战斗支路还会对符合条件且没有 `locomotor` 的对象走 `Kill`。同一集合跨两段共享，已登记对象跳过后续战斗／作业扫描，散物另扫。[起跳与交接](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1238-L1281)、[冲锋更新](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1285-L1329)、[掘地分工](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L349-L368)、[战斗登记](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L203-L224)、[作业登记](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L266-L298)、[冷却](../../../raw/current/scripts/tuning.lua#L6985-L6986)
4. 冲锋环 1 秒到时转 `torpedo_climb`，退出恢复四面向、速度、角色碰撞并停钻声。爬出第 36 帧复判投降，否则开放常规打断窗口，正常结束进入晕眩。`attacked` 在允许打断且带 `dizzy` 时累加记数，超过 2 次走 `torpedo_pst`，否则可回晕眩状态。[退出与爬出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1329-L1375)、[晕眩](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1380-L1408)、[受击分流](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L110-L129)、[受击恢复处理](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L789-L814)

### 潜钻、鳍态与再跳

- 站姿 `standing_dive_jump_pre` 带 `fastdig`，正常结束直接转 `dive_jump`，用此前追踪的位置估算落点。鳍态攻击先走 `dive_jump_delay`，隐藏约 0.5 秒，之后到 `dive_jump_pre`。后者第 3 帧换可见、启动攻击冷却并初始化范围扫描集合，其后在更新中尝试出地判伤。两路都把选定位置交给 `dive_jump`。[站姿前摇](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1480-L1529)、[鳍态延迟](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1534-L1594)、[出地前摇](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1598-L1684)
- `dive_jump` 进态重启站姿跳钻计时，前态带 `fastdig` 时为默认 24 秒的一半，否则用完整计时。跳距按目标位置在当前朝向的投影绝对值取 2～8，无目标位置时从 6 起算。落点缺可见地面便以 0.5 为步长缩短跳距，最短减到 1。第 20 帧建一份新的候选记号并扫范围，随后 `dive_dig_pre` 沿用这份记号执行落地挖掘。[跳距、计时与第 20 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1689-L1756)、[落地](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1760-L1775)、[冷却数值](../../../raw/current/scripts/tuning.lua#L6985-L6986)
- 钻地受击走 `dive_dig_hit`，第 3 帧在累计至少 3 次、已挂睡眠等待或生命在下限时转 `dive_dig_stun`，否则动画完成可带记数回钻地循环。正常钻地结束可进 `fin_idle`，该态 0.6 秒后重置攻击冷却。Prefab 跟随 `fin` 状态标签改无敌与物理。鳍态移动期间 `DoFinWork` 走掘地作业及抛散物，伤害型出地扫描在前述跃出状态。[钻地受击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1788-L1848)、[正常离钻](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1853-L1903)、[鳍态待机](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1970-L1988)、[本体鳍态接线](../../../raw/current/scripts/prefabs/sharkboi.lua#L99-L125)、[鳍态作业](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L378-L381)

### 投降与发礼

1. `minhealth` 到来时，尚未成为商人、未带 `defeated`，且当前不忙或有 `caninterrupt`、`candefeat`、`frozen` 之一，才切 `hit` 或钻地的 `dive_dig_hit`。`hit` 第 11 帧先复判生命再转 `defeat`；钻地的受击可先转晕眩，晕眩第 59 帧有复判。回 `idle` 时若仍敌对且生命达下限也可进 `defeat`。[门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L131-L143)、[普通受击复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L789-L814)、[钻地复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1833-L1848)、[晕眩复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1938-L1948)、[待机入口](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L507-L520)
2. `defeat` 停敌意，正常经历 `defeat_loop` 后到 `defeat_pst`，可打断的投降段受击会进 `defeat_hit` 再返回循环。收尾进态看生命加 `notarget`，第 14 帧再次检查生命，满足才 `MakeTrader`。投降诸态的异常退出也有基于生命下限的补挂分支。原版生命与休眠边界见 [[reference/prefabs/sharkboi#投降换鱼与结算|投降结算]]。[受击分流](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L110-L129)、[投降与循环](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2129-L2194)、[被打断与收尾](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2198-L2279)
3. `trade` 到达且有待发奖励时，空闲则切 `give`，忙碌时记给鱼者，返回 `idle` 时可补进 `give`。第 12 帧再次确认待发奖励才发放并清给鱼者缓存。第 23 帧如又有一笔待发则续 `give`，否则解除 `busy`。无效给鱼者会在更新中清掉，待发奖励仍能结算。[事件与缓存](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L151-L161)、[待机补发](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L510-L516)、[执行帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L644-L683)、[发奖函数](../../../raw/current/scripts/prefabs/sharkboi.lua#L352-L371)

## 常见陷阱与限制

- `combat:TryAttack` 返回真可以表示已带攻击状态标签，或新事件已提交。选招还取决于状态图接受事件时的门禁，伤害从对应执行帧或更新回调提交。[攻击尝试实现](../../../raw/current/scripts/components/combat.lua#L829-L843)、[选招](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L51)、[事件门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L139-L143)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对 SG 装配、攻击分支和执行、冰刺及冲锋分工、潜钻门禁、投降与发礼状态。
- 未穷举受击、冰冻和触电的所有组合，未复核动画包的实际播放长度。未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
