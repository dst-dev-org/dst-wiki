---
title: "大霜鲨状态图（SGsharkboi）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查大霜鲨近战三段、双列冰刺、鱼雷冲锋、潜钻和地面失效后的下沉回场，以及生命降到 1 时投降、换靴与发帽的执行时点。"
aliases: ["SGsharkboi", "大霜鲨状态图", "大霜鲨普攻帧", "大霜鲨召冰刺", "大霜鲨鱼雷冲锋", "大霜鲨潜钻", "大霜鲨投降帧", "大霜鲨发礼帧"]
tags: [state-machine, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGsharkboi.lua", "prefabs/sharkboi.lua", "prefabs/sharkboi_icespike.lua", "components/combat.lua", "tuning.lua", "prefabs/sharkboi_fx.lua", "components/sharkboimanager.lua", "stategraphs/commonstates.lua", "strings.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大霜鲨状态图（SGsharkboi）

## 快速判断

- [[reference/prefabs/sharkboi|大霜鲨]]在主模拟安装 `SGsharkboi`，图内名 `sharkboi`，初态 `idle`。状态图收到 `doattack` 后，按当前状态和招式冷却决定能否入招。见[选招与近战三连](#选招与近战三连)。[宿主](../../../raw/current/scripts/prefabs/sharkboi.lua#L867-L877)、[图定义](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2765)、[事件](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L152-L156)
- 查出刺范围、冲锋判伤与中断见[召冰刺与鱼雷冲锋](#召冰刺与鱼雷冲锋)，查鳍态出地、下沉回场与打断见[潜钻、鳍态与再跳](#潜钻鳍态与再跳)。帧数以各状态的 `FrameEvent` 为准，秒数单独注明。[召刺执行](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1258-L1298)、[潜钻落地](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1844-L1915)
- 查低生命转移与交易实际执行时点见[投降与发礼](#投降与发礼)。行为树负责提交追击与攻击尝试，场地进度由世界管理器接管。[投降事件](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L144-L156)、[发礼执行](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L724-L740)、[[reference/mechanisms/ai/sharkboibrain|行为树]]、[[reference/prefabs/sharkboi#生成与缩冰|场地进度]]

## 关键流程

### 选招与近战三连

- 全图 `doattack` 要求不 `busy` 且生命高于下限，传事件目标给 `ChooseAttack`，缺目标时回取战斗组件的目标，并丢弃无效目标。鳍态先查 `IsIceAtXZ`。海洋或无效地皮上又缺可见地面时返回假，放弃本次选招。其余地面包括陆地可通过，移动中先过 `fin_stop` 再跃出。站立态看 `torpedo_cd`，无计时转 `ice_summon`，否则无 `standing_dive_cd` 时转站姿跳钻。两个计时都在且有目标位于 4.5 加目标碰撞半径以内，才转 `attack1`。[事件与选招](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L69)、[全图门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L152-L156)、[鳍态停步](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2262-L2311)、[范围配置](../../../raw/current/scripts/tuning.lua#L7000-L7004)
- `hit` 有自己的 `doattack`。仍忙且没有排好的恢复态时可存事件目标，第 11 帧先判断投降，再续预定恢复态，再尝试用暂存目标选招。最后一支若选招失败且站姿跳钻计时尚在，缩短该计时，减量默认是 24 秒的五分之一，剩余不足则清掉。[受击状态事件与第 11 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L905-L955)、[计时配置](../../../raw/current/scripts/tuning.lua#L7003-L7004)

| 状态 | 本态执行 | 后续门禁与证据 |
|---|---|---|
| `attack1` | 进态用有效目标定朝向。第 12 帧 `StartAttack` 并落挥击表现，第 16 帧扫描范围尝试命中。 | 动画结束先试下沉，未转场再查有效的暂存目标，再查不同于暂存目标的当前战斗目标。选中条件是大霜鲨朝向与目标方位的夹角严格小于 120°。选中转 `attack2`，否则收招。[角差判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L472-L479)、[第一段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L965-L1009) |
| `attack2` | 进态 `StartAttack` 并落反手表现，第 4 帧扫描范围尝试命中。 | 动画结束先试下沉，未转场再按相同顺序检查有效目标，夹角门槛收窄为严格小于 60°。选中转 `attack2_delay`，否则收招。[第二段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1038-L1078)、[角差判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L472-L479) |
| `attack2_delay` → `attack3` | 延迟态向有效暂存目标小幅修正朝向。第三段开头 `StartAttack` 并前冲，第 12 帧扫描范围，向通过战斗筛选的对象尝试命中并附击退请求。 | 第 19 帧先试下沉，未转场才加 `caninterrupt`，第 24 帧解除 `busy`，退出清理冲刺速度。[转向与第三段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1107-L1218) |

每段在执行帧按当前位置与朝向重扫候选，先处理作业对象，再处理战斗对象。战斗扫描中心在大霜鲨身前 2 个单位，候选到中心的平面距离须小于 `3.5 + 目标碰撞半径`。`SWIPE_ARC = 240` 用于计算弦线阈值，候选相对扫描中心的前向投影须大于 `3.5 × cos(240° / 2)`，约为 −1.75。处在扫描中心正后 1 个单位的候选也能通过这两项几何筛选。战斗对象还要满足 `_combat`、有效性和 `combat:CanTarget` 等门禁，随后才尝试 `DoAttack`。实际伤害见 [[reference/components/combat#伤害与事件顺序|战斗结算]]。[参数](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L398-L400)、[作业与战斗分工](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L375-L378)、[候选筛选与攻击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L185-L242)

主模拟在装图前为每只大霜鲨准备六个实体池。五种 [[reference/prefabs/sharkboi_swipe_fx|攻击特效]] 与双列出刺排程按名称取用，旧实体重用时执行 `RestartFx()`。前两击退出时可提前回收仍有效的池化挥击。第三击退出只清速度，挥击可由自身的 `animover` 回收。[建池](../../../raw/current/scripts/prefabs/sharkboi.lua#L665-L707) [取用与回收](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L404-L468) [第一段退出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1008) [第二段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1077) [第三段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1214-L1217) [动画回收](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L18-L24) [挥击接线](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L70-L74)

### 召冰刺与鱼雷冲锋

1. `ice_summon` 为 `busy`，带 `candefeat`、`torpedoready`。进入时记有效目标和位置，前摇向仍有效的目标位置有限度转向。第 35 帧清空暂存目标，按大霜鲨此时的位置与朝向将池中取出的 `sharkboi_icetunnel_fx` 放在前方 1 个单位。第 42 帧解除 `noelectrocute`，第 58 帧加 `caninterrupt`。正常动画结束转 `torpedo_pre`，不传目标，沿现有朝向准备。[前摇、布点与转态](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1221-L1288)
2. 排程实体推进两列 [[reference/prefabs/sharkboi-icespike#双列出刺排程|地面冰刺]]，每根冰刺自己的零延时回调处理出地目标。玩家分支发 `knockback`，直接战斗伤害另在宿主招式结算。正常交接时两列继续。异常离态时回收仍有效且有池的排程，回调 `StopFx()` 取消左右任务。已生成的冰刺不随排程回收。[退出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1290-L1298)、[实际生成](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L391-L398)、[排程与去重](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L464-L493)、[出地回调](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L104-L156)、[工厂排程](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L341-L357)
3. `torpedo_jump` 进态才调用 `StartAttack`、开启默认 20 秒 `torpedo_cd`、关角色碰撞并创建已处理集合。起跳每次更新尝试扫范围及作业，动画完成先试下沉，未转场才把集合交给 `torpedo`。冲锋环每次更新用带掘地分支的范围扫描，仍在冲锋态才推进 `sinkdelay`，每 5 次更新试一次下沉，未转场再处理冰犁与拖尾。掘地支路可以破坏合格工作物、采收及抛散物，战斗支路还会对符合条件且没有 `locomotor` 的对象走 `Kill`。同一集合跨两段共享，已登记对象跳过后续战斗／作业扫描，散物另扫。[起跳与交接](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1379-L1426)、[冲锋更新](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1429-L1483)、[掘地分工](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L364-L383)、[战斗登记](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L216-L238)、[作业登记](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L281-L313)、[冷却](../../../raw/current/scripts/tuning.lua#L7003-L7004)
4. 冲锋环 1 秒超时先试下沉，未转场才转 `torpedo_climb`，退出恢复四面向、速度、角色碰撞并停钻声。爬出第 36 帧通过睡眠检查后复判投降，否则开放常规打断窗口，正常结束进入晕眩。`attacked` 在允许打断且带 `dizzy` 时累加记数，超过 2 次走 `torpedo_pst`，否则可回晕眩状态。[退出与爬出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1485-L1532)、[晕眩](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1535-L1563)、[受击分流](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L123-L142)、[受击恢复处理](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L920-L945)

### 潜钻、鳍态与再跳

- 站姿 `standing_dive_jump_pre` 带 `fastdig`，正常结束直接转 `dive_jump`，用此前追踪的位置估算落点。鳍态攻击先走 `dive_jump_delay`，隐藏约 0.5 秒，之后到 `dive_jump_pre`。后者第 3 帧换可见、启动攻击冷却并初始化范围扫描集合，其后在更新中尝试出地判伤。两路都把选定位置交给 `dive_jump`。[站姿前摇](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1635-L1684)、[鳍态延迟](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1689-L1749)、[出地前摇](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1753-L1839)
- `dive_jump` 进态重启站姿跳钻计时，前态带 `fastdig` 时为默认 24 秒的一半，否则用完整计时。跳距按目标位置在当前朝向的投影绝对值取 2～8，无目标位置时从 6 起算。落点缺可见地面便以 0.5 为步长缩短跳距，最短减到 1。第 20 帧建一份新的候选记号并扫范围，动画结束先试下沉，正常交接才由 `dive_dig_pre` 沿用这份记号执行落地挖掘。[跳距、计时与第 20 帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1844-L1915)、[落地](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1918-L1933)、[冷却数值](../../../raw/current/scripts/tuning.lua#L7003-L7004)
- 钻地受击走 `dive_dig_hit`，第 3 帧在累计至少 3 次、已挂睡眠等待或生命在下限时转 `dive_dig_stun`，否则动画完成可带记数回钻地循环。`dive_dig_stun` 第 12 帧先试下沉，未转场才设速度 2 并震动。[晕眩分支](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2065-L2093) 正常钻地结束进 `fin_idle`，0.6 秒后重置攻击冷却，非敌对且地面可用时转 `spawn_from_ice`。Prefab 跟随 `fin` 状态标签改无敌与物理。鳍态移动期间 `DoFinWork` 走掘地作业及抛散物，伤害型出地扫描在前述跃出状态。[钻地受击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1946-L2006)、[正常离钻](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2011-L2061)、[鳍态待机](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2133-L2162)、[本体鳍态接线](../../../raw/current/scripts/prefabs/sharkboi.lua#L105-L131)、[鳍态作业](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L393-L396)

### 下沉与回场

- `TrySinking` 主动检查地面。`idle` 入态且存活时间大于 0 时，先试下沉，再依次检查睡眠、待发奖励、敌对投降。普通走跑的起步、循环和停步均在第 0 帧检查。地面失效时，鳍态经 `fin_stop` 转 `sink`，其他状态在海上生成水花与涟漪，在其他无效地面生成坠落特效，随后直进 `sink`。[地面与转场](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L488-L508) [待机顺序](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L554-L574) [走跑时间线](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2551-L2616)
- `sink` 带 `fin`，唤醒、停步、隐藏并关闭物体碰撞。前态带鳍时等待 `0.7 + 0.3 × math.random()` 秒，其他情况等 `1.5 + 0.5 × math.random()` 秒。超时重启攻击冷却。有追踪冰洞时传回洞口进 `spawn(true)`，只跳过闲聊，仍有声音、水花和临时禁言。正常召出时管理器不传该参数。`spawn` 第 16 帧先试下沉，未转场才恢复碰撞并执行落地作业。[下沉入口](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2471-L2492) [洞口引用](../../../raw/current/scripts/prefabs/sharkboi.lua#L709-L720) [管理器召出](../../../raw/current/scripts/components/sharkboimanager.lua#L576-L581) [出场](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L761-L830)
- 无洞时按距离 4、8、12、16、20 依次向多个方向探测。存在管理器就只用 `IsPointInArena`，即使没有场地也不会回退。缺管理器才用 `IsIceAtXZ`。找到后沿来向最多回试 3 个单位再传送。全失败再查原位，仍失败则移除本体。成功走 `fin_idle(true)`，只重启冷却，不排普通的 0.6 秒超时。`sink` 退出时显示本体，异常退出还恢复碰撞。[探测与离态](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2493-L2543) [场内门禁](../../../raw/current/scripts/components/sharkboimanager.lua#L184-L193) [鳍态待机](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2133-L2162)
- 移动鳍态 `fin` 超时先试下沉。地面可用时，敌对者继续循环，非敌对者经 `fin_stop` 进 `spawn_from_ice`。收鳍去下沉或出冰时加 `busy`，去下沉还立即停循环音并跳过拖尾。其他显式目标加 `jumping`，无参数正常结束回 `fin_idle`。[鳍态交接](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2242-L2311)
- `spawn_from_ice` 第 3 帧撤隐形和临时无敌标签并掘地。半径 2、击退倍率 0.75、`forcelanded=true`。`nodmg=true` 只跳过 `DoAttack`，合格且没有 `locomotor` 的战斗目标仍走 `health:Kill()`，另一支仍可击退，作业与抛物照常。第 19 帧先试下沉，才恢复碰撞和落地作业，第 27 帧通过睡眠检查后解忙。起手播 `spawn_ice`，结束时仅当前动画为 `spawn_ice_pre` 才续播 `spawn` 第 2 帧，否则回待机。[出冰](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L833-L899) [战斗分流](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L185-L242) [掘地封装](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L369-L373) [睡眠检查](../../../raw/current/scripts/stategraphs/commonstates.lua#L1692-L1704)

### 投降与发礼

1. `minhealth` 到来时，尚未成为商人、未带 `defeated`，且当前不忙或有 `caninterrupt`、`candefeat`、`frozen` 之一，才切 `hit` 或钻地的 `dive_dig_hit`。`hit` 第 11 帧先复判生命再转 `defeat`；钻地的受击可先转晕眩，晕眩第 59 帧有复判。回 `idle` 时若仍敌对且生命达下限也可进 `defeat`。[门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L144-L156)、[普通受击复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L920-L945)、[钻地复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1991-L2006)、[晕眩复判](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2101-L2111)、[待机入口](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L554-L570)
2. `defeat` 停敌意，正常经历 `defeat_loop` 后到 `defeat_pst`，可打断的投降段受击会进 `defeat_hit` 再返回循环。收尾进态看生命加 `notarget`，第 14 帧再次检查生命，满足才 `MakeTrader`。投降诸态的异常退出也有基于生命下限的补挂分支。原版生命与休眠边界见 [[reference/prefabs/sharkboi#投降换鱼与结算|投降结算]]。[受击分流](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L123-L142)、[投降与循环](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2317-L2382)、[被打断与收尾](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2386-L2467)
3. `trade` 到达且有待发奖励时，空闲则切 `give`，忙碌时记给鱼者，返回 `idle` 时可补进 `give`。入态按 `pendingreward` 类型选对白。数值按是否大于 1 分流，字符串 `SPECIALREWARDS.SKATERHAT` 尝试 `SHARKBOI_GIVE_ICESKATERHAT`，不在高优先级表。未知非数值真值回退大鱼对白，结算仍扣库存却没有对应物品。第 12 帧若仍有待发值就调用 `GiveReward`，随后清给鱼者缓存。帽子也扣 1 次库存并置 `skaterhatgiven`。[对白优先级](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L512-L546) [宿主枚举](../../../raw/current/scripts/prefabs/sharkboi.lua#L50-L52) [帽子对白](../../../raw/current/scripts/strings.lua#L7011)第 23 帧如又有一笔待发则续 `give`，否则解除 `busy`。无效给鱼者会在更新中清掉，待发奖励仍能结算。[事件与缓存](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L164-L174)、[待机补发](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L557-L566)、[执行帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L693-L740)、[发奖函数](../../../raw/current/scripts/prefabs/sharkboi.lua#L378-L407)

## 常见陷阱与限制

- `combat:TryAttack` 返回真可以表示已带攻击状态标签，或新事件已提交。选招还取决于状态图接受事件时的门禁，伤害从对应执行帧或更新回调提交。[攻击尝试实现](../../../raw/current/scripts/components/combat.lua#L829-L843)、[选招](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L65)、[事件门禁](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L152-L156)
- 在 `fin_stop` 中再次选招时，`ChooseAttack` 写的是 `inst.sg.nextstateparams`。收鳍入态保存、动画结束解包的却是 `inst.sg.statemem.nextstateparams`。不能从选招返回真推断已经改写下一状态。[写入](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L37-L53) [入态与交接](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2262-L2305)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对 SG 装配、攻击分支和执行、冰刺及冲锋分工、潜钻门禁、投降与发礼状态。
- 未穷举受击、冰冻和触电的所有组合，未复核动画包的实际播放长度。未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。

- 2026-12-20 按 Steam buildid 27519578 核对。鳍态选招、连击续段及入场先查地面。无洞回场只在缺管理器时回退普通地面。出冰 nodmg 仍可能 Kill。give 第 12 帧按数值或帽子标记结算。仅静态核对，未实机测试。
