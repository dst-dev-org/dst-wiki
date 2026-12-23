---
title: "龙蝇状态图（SGdragonfly）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查龙蝇普攻、吐虫、变形和三段震地的执行帧，以及倒地、离场与死亡结算的状态门。"
aliases: ["SGdragonfly", "龙蝇状态图", "龙蝇攻击帧", "龙蝇吐虫帧", "龙蝇三连震地", "龙蝇飞走"]
tags: [state-machine, lifecycle, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGdragonfly.lua", "stategraphs/commonstates.lua", "stategraph.lua", "prefabs/dragonfly.lua", "prefabs/dragonfly_spawner.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "brains/dragonflybrain.lua", "components/combat.lua", "components/health.lua", "components/timer.lua", "components/groundpounder.lua", "components/damagetracker.lua", "components/rampingspawner.lua", "componentutil.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙蝇状态图（SGdragonfly）

## 快速判断

- [[reference/prefabs/dragonfly#注册与构造|龙蝇活体和尸体]]的主模拟工厂使用加载名 `SGdragonfly`。图内名 `dragonfly`，默认进 `init`，再按 `is_corpse` 进 `corpse_idle` 或 `idle`。[活体安装](../../../raw/current/scripts/prefabs/dragonfly.lua#L490-L521) [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1081-L1089) [尸体标记](../../../raw/current/scripts/prefabs/corpses.lua#L679-L685) [尸体安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) [返回图](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L989-L992) [初始状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919)
- 普攻在入状态时读取战斗目标，第 15 帧尝试命中。吐虫请求可等空闲，第 59 帧且 Brain 仍在时才调用生成器。发怒请求能否进入变形，与第 7 帧是否实际切换分开判断。[普攻](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L457-L481) [吐虫请求](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L59-L66) [吐虫执行](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L675-L687) [变形门](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L68-L72) [变形帧](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L518-L527)
- 图的帧数从进入各自状态起算。血量波次门、受潮恢复和死亡战利品表由宿主维护，择点、追击和主动退场优先级由 [[reference/mechanisms/ai/dragonflybrain#关键流程|行为树]] 控制。[宿主装配](../../../raw/current/scripts/prefabs/dragonfly.lua#L552-L571) [受潮恢复](../../../raw/current/scripts/prefabs/dragonfly.lua#L368-L375) [行为树](../../../raw/current/scripts/brains/dragonflybrain.lua#L62-L94)

## 关键流程

### 普攻与吐虫

| 事件与门禁 | 执行与结果 |
|---|---|
| 图级 `doattack` 要求活体、无 `busy` 和 `grounded`。`hit` 有独立的本态事件，会登记待攻击，并在第 9 帧或动画结束尝试交给 `ChooseAttack`。 | 拥有 `enraged` 和 `can_ground_pound` 同时进 `pound_pre`，否则进 `attack`。本态 handler 有先于全图 handler 的机会。[图级决策](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L24-L33) [受击态登记与重试](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L237-L275) [事件分派](../../../raw/current/scripts/stategraph.lua#L463-L470) |
| `attack` 入场开启攻击，暂存当时的 `combat.target`。 | 第 15 帧尝试 `DoAttack`，暂存对象为空时 Combat 才回退到当前目标。该调用仍查实际命中条件。此帧若仍为火形态，且暂存对象仍有效、带生命且未死，额外调用一次 `DoFireDamage(5, inst, true)`。火伤分支直接检查暂存对象，独立于普攻是否命中，仍受目标的无敌、火伤倍率和每秒上限影响。[入场与第 15 帧](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L457-L481) [实际命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1113) [目标回退与失败](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [火伤结算](../../../raw/current/scripts/components/health.lua#L195-L234) |
| 图级 `spawnlavae` 首次把 `wantstospawn` 置真。活着且无 `busy` 时当场进 `lavae`，否则 `idle` 入场先处理睡眠，再看待吐虫标记。 | 第 59 帧清标记，若当时有 Brain 才调用 `OnSpawnLavae()`，该回调清选池位置并向生成器提交。状态离开会恢复六面朝向，移除 `vomitfire_fx` 代理、停预备音。若在第 59 帧前被打断，离态清理保留标记，后续空闲可以重新进入。第 59 帧执行点自身没有重查波次预算。[请求](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L59-L66) [空闲消费](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L120-L132) [落帧与离态](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L662-L706) [Brain 提交](../../../raw/current/scripts/brains/dragonflybrain.lua#L57-L60) [组件提交](../../../raw/current/scripts/components/rampingspawner.lua#L93-L109) |

### 变形、震地与控制

- `transform` 处理时要求活着，且没有 `frozen`、`grounded`、`sleeping`、`flight` 或 `electrocute` 状态标签。请求通过时直接切对应状态，判定无 `busy` 限制。目标形态已经生效则回 `idle`，否则 `transform_fire` 第 7 帧调用 `TransformFire()`，`transform_normal` 第 17 帧调用 `TransformNormal()`。这两条事件被挡或变形帧被打断时，当次事件不负责补做变形。[变形事件](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L68-L72) [变火与退出](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L495-L528) [恢复与退出](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L532-L565)
- `pound_pre` 等前摇动画结束切 `pound`。`pound` 入场清 `can_ground_pound`，请求启动 20 秒 `groundpound_cd`，第 2、9、20 帧各调用一次 `GroundPound()`，动画结束再进后摇。环模式每次调用各排三环，前两环以 0.5 的本次普通伤害倍率尝试攻击，同次调用共用攻击去重表。三次调用各自初始化去重表。三个环境处理圈可尝试点燃无燃料组件且符合条件的对象。锤击类工作另有开关，原版龙蝇未开启 `destroyer`、未设 `workefficiency`。计时结束恢复 `can_ground_pound`，重新变火也可置真，已存在的同名计时器不会被 `StartTimer` 重启。[前摇和重击](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L569-L635) [后摇](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L639-L658) [宿主环参数](../../../raw/current/scripts/prefabs/dragonfly.lua#L537-L550) [逐环排程](../../../raw/current/scripts/components/groundpounder.lua#L324-L358) [组件默认值](../../../raw/current/scripts/components/groundpounder.lua#L15-L22) [环境与攻击门禁](../../../raw/current/scripts/components/groundpounder.lua#L193-L235) [倍率结算](../../../raw/current/scripts/components/combat.lua#L1212-L1214) [计时长度](../../../raw/current/scripts/tuning.lua#L2640) [重复计时门](../../../raw/current/scripts/components/timer.lua#L27-L49) [重新允许震地](../../../raw/current/scripts/prefabs/dragonfly.lua#L161-L164) [到期回调](../../../raw/current/scripts/prefabs/dragonfly.lua#L410-L414)
- `stunned` 对活体切 `knockdown`，入场开启补鳞计数器。倒地第 22 帧若仍为火形态直接恢复普通。进入倒地循环也会在离开 `knockdown` 的正常分支补做该恢复。倒地结束时，活体须带 `grounded`，普通去 `knockdown_pst`，睡眠标记在则转 `sleeping`，电击中则记录 `_stun_finished`，由电击收尾决定去向。退出倒地链的分支负责停计数。冻结由公共状态的覆盖回调恢复普通，睡眠则在 `sleep` 第 16 帧对仍发怒的龙蝇直接恢复普通。[事件门与结束分流](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L35-L53) [倒地进与出](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L280-L326) [倒地回环与收尾](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L330-L395) [电击收尾](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L924-L987) [冻结恢复](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L911-L922) [睡眠恢复](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L710-L741)

### 入场、飞离与死亡

- 场地生成器从高度 20 切入 `land`。状态在高度低于 2 或实体休眠时清电机速度覆盖、停运动、贴地转 `idle`，退场也清电机覆盖。Brain 的无目标 `GOHOME` 由图映射到 `flyaway`，入场停移动、关影、设无敌，第 75 帧给飞离速度，第 6 秒从场地回收或直接移除。若中途离开该状态，清无敌、缓冲动作并恢复影子。[生成回调](../../../raw/current/scripts/prefabs/dragonfly_spawner.lua#L25-L32) [落地态](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L881-L907) [动作映射](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L91-L94) [飞离态](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L419-L453) [宿主回收](../../../raw/current/scripts/prefabs/dragonfly.lua#L269-L279)
- `death` 入场停移动、关灯、停传播。第 29 帧检查持久化标记，清 `persists` 后调用 `DropDeathLoot()`，其普通分支落地、留尸分支生成并存清单。留尸时动画完毕可转 `corpse`，公共态在替换时复判留尸资格，通过才转交清单，失败进入淡出且不把已存清单补掉到地面。已判定留尸且实体先休眠时会直接尝试替换。若早于第 29 帧，就跳过这一帧的清单生成。未替换且留在 `death` 时第 5 秒排入蚀去逻辑。[死亡状态](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L839-L872) [动画转尸体](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2889) [公共替换](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2546) [复判与转交](../../../raw/current/scripts/componentutil.lua#L1546-L1579) [休眠直切](../../../raw/current/scripts/components/health.lua#L561-L564) [休眠接线](../../../raw/current/scripts/components/health.lua#L584-L609) [掉落保存](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 验证记录

- 2026-11-22，Steam build `26474873`。源码审阅核对活体与尸体接入、关键状态的事件门、运行帧、目标读取、退场与结算调用。
- 未覆盖全部通用状态、资源动画长度、火伤抗性供给和其他宿主复用图的情形，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
