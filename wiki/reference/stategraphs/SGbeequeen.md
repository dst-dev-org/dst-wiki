---
title: "蜂王状态图（SGbeequeen）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查蜂王第 14 帧普攻、第 16 帧召卫、第 18 帧分配号令，以及死亡结算和飞离的执行条件。"
aliases: [SGbeequeen, 蜂王状态图, 蜂王攻击帧, 蜂王召卫帧, 蜂王号令, 蜂王清焦, 蜂王死亡结算]
tags: [state-machine, event, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGbeequeen.lua, stategraphs/commonstates.lua, prefabs/beequeen.lua, prefabs/beequeenhive.lua, prefabs/beeguard.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, brains/beequeenbrain.lua, components/health.lua, components/combat.lua, components/timer.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蜂王状态图（SGbeequeen）

## 快速判断

- [[reference/prefabs/beequeen|蜂王]]主模拟加载 `SGbeequeen`，图内名 `beequeen`。`init` 按 `is_corpse` 分去 `idle` 或 `corpse_idle`。巨大蜂窝生成活体时另切 `emerge`。 [活体挂载](../../../raw/current/scripts/prefabs/beequeen.lua#L462-L473) · [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1093-L1103) · [尸体挂载](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [注册](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L884-L887) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) · [蜂窝切态](../../../raw/current/scripts/prefabs/beequeenhive.lua#L134-L157)
- 行为选择见 [[reference/mechanisms/ai/beequeenbrain|行为树]]。本图接受事件或先记入 `sg.mem`，到动画执行帧才落地。取目标、扣冷却、生成及清理的时点以下均从对应入态起算。 [全局事件门槛](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L77-L128) · [待办优先级](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L137-L156)

## 出场、攻击与抢占

| 入口 | 执行 | 中断与退出 |
|---|---|---|
| 蜂窝切 `emerge` | 入态设置无敌并播放出场，31 帧尖叫、32 帧广播恐吓与队伍警戒。 | 54 帧尝试解除 `busy`、`nosleep`、`nofreeze`、`noattack` 与 `noelectrocute`，无敌在离态清除。普通动画结束进 `screech`，公共回调会优先处理待睡眠。 [出场](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L241-L278) · [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1676) · [执行帧睡眠分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L1692-L1700) |
| `doattack` → `attack` | 全局入口要求非 `busy` 且存活。入态运行 `combat:StartAttack()` 开冷却、缓存当时的 `combat.target`。第 14 帧把缓存传给 `DoAttack`，缓存为 `nil` 时战斗组件回退到当时的当前目标。 | 提交时再过命中检查，包括目标有效性、可被攻击与含目标物理半径的命中距离。落空也会发事件，由蜂王接线尝试落蜜。23 帧解除普通忙碌／睡冻门槛，动画结束通常回 `idle`。 [事件](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L85-L89) · [起手至退出](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L463-L492) · [开启冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [命中门槛](../../../raw/current/scripts/components/combat.lua#L1059-L1097) · [目标回退](../../../raw/current/scripts/components/combat.lua#L1120-L1132) · [命中／落空事件](../../../raw/current/scripts/components/combat.lua#L1147-L1166) · [落蜜接线](../../../raw/current/scripts/prefabs/beequeen.lua#L496-L498) |
| `attacked` → `hit` | 存活时先试电击打断。普通受击要求当前非 `busy` 或带 `caninterrupt`，再过公共硬直门槛。 | `hit` 态接到 `doattack` 会置位，在第 10 帧或动画结束分支处理；第 10 帧分支在实际攻击判定前再查是否死亡。 [全局受击](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L70-L100) · [硬直与排攻击](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L330-L365) |
| 尖叫／召卫／号令／飞离请求遇到忙碌 | 保存待办标记，尖叫、召卫与号令遇到自身对应状态标签时不会重复留同类标记。 | `idle` 入态依次处理待尖叫、飞离、睡眠、继续号令、待召卫与待号令。`screech` 在 9、34 帧广播恐吓与警戒，57 帧解除普通忙碌／睡冻门槛。 [待办写入](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L101-L128) · [闲置分流](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L137-L156) · [尖叫](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L433-L459) |

## 召卫与号令的执行

### 第 16 帧召卫

`spawnguards` 第 16 帧先清待办，连召计数低于本阶段上限则加一，否则归零并启动召卫冷却。随后重读在册数，从 4～5 取新兵数。两数合计若超过 8，新兵数改成 `max(4, 8 - 旧数)`。例如此时有 7 只会再召 4 只；8 是上游选择门槛，执行帧仍可超出。每只生成后按环形摆位并调用 `OnSpawnedGuard` 进破土态及登记，已有旧兵时还重排全队站位。第 32 帧解除普通忙碌／睡冻门槛。 [召卫状态](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L496-L569) · [数量配置](../../../raw/current/scripts/tuning.lua#L2572-L2574) · [行为门槛](../../../raw/current/scripts/brains/beequeenbrain.lua#L55-L60) · [随从入队](../../../raw/current/scripts/prefabs/beeguard.lua#L339-L344)

### 第 18 帧分配目标

`focustarget` 入态写负理智光环；第 18 帧无条件请求启动该冷却，再按执行时在册数选目标。场上有卫蜂时，目标上限为 `max(1, floor(兵数 / 3))`，依次从蜂王附近 20 单位的玩家池随机不重复抽取，抽空时尝试加入当前非玩家战斗目标，仍有空额再找 20 单位内符合标签筛选且活着、以蜂王为目标的实体。当前非玩家目标取自战斗引用，该补位条件没有单独的 20 单位距离复查。 [目标排除标签](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L4-L5) · [入态与选人](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L573-L626) · [距离与小队配置](../../../raw/current/scripts/tuning.lua#L2593-L2594) · [小队尺度](../../../raw/current/scripts/tuning.lua#L2606) · [同名计时处理](../../../raw/current/scripts/components/timer.lua#L36-L49)

只有一个目标时全部 `FocusTarget` 同一对象。多目标时按每只蜂分配给该目标的相对分数排序：到当前目标的距离平方除以其到全部候选的距离平方之和，再分配小队。分配成功把名册追踪距离提至 80，并记录焦点列表。执行帧无兵或未选到目标时，第 18 帧仍已走冷却处理。具体疾驰和清焦后的属性归 [[reference/prefabs/beeguard#号令还原和清理|嗡嗡蜜蜂]]。 [分队与提升](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L627-L658) · [追踪范围](../../../raw/current/scripts/prefabs/beequeen.lua#L230-L257) · [随从属性赋值](../../../raw/current/scripts/prefabs/beeguard.lua#L348-L378)

### 循环与清焦

第 25 帧开放普通受击打断，保留 `busy`。完成起手后，循环最多推进三次，焦点列表耗尽或无兵也转收尾。其面对焦点时会剔除失效、死亡、鬼魂等不再适用的实体。收尾入态先清图内焦点记忆。无兵时立刻清零理智光环、取消范围提升并回 `idle`。有兵时在收尾第 23 帧清焦、清零光环并取消提升，尚未清理就提前退出时由离态补做。取消提升后，若追踪距离高于 40、蜂王清醒且尚无回落任务，才排任务每秒缩回 4 单位，直到默认 40。实体休眠会取消任务，唤醒后按当时的提升标志重新处理。 [朝向与剔除](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L42-L65) · [开放打断](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L660-L675) · [循环](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L680-L699) · [收尾](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L756-L808) · [范围回落](../../../raw/current/scripts/prefabs/beequeen.lua#L230-L257) · [休眠与唤醒](../../../raw/current/scripts/prefabs/beequeen.lua#L323-L342)

## 离场与死亡

| 入口 | 结果与时点 |
|---|---|
| `flee` → `flyaway` | 入态停蜜迹、关影子并设无敌。0.3 秒时若仍在号令则清焦，随后无论有无号令都向在册卫蜂派发 `flee`。3.5 秒移除活体。 [事件](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L122-L128) · [飞离](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L282-L325) |
| 常规 `death` | 入态停蜜迹，28 帧落地并在 `persists` 仍为真时置假、调用 `DropDeathLoot()`、标记关联巢基座。3 秒清仍存的号令焦点，不在此处派卫蜂飞离。仍停留在死亡态时，5 秒发起渐隐。 [死亡图](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L370-L417) · [掉落接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200) |
| 符合留尸条件 | 死亡动画走完且 `health.is_corpsing` 为真时由公共事件转 `corpse`，尸体态第 1 帧尝试替换。已休眠或此时进入实体休眠会立即切入 `corpse` 并派 `forcecorpsereplace` 复判，可早于死亡第 28 帧，从而跳过该帧的掉落结算与基座标记。见 [[reference/prefabs/beequeen#死亡结算与蜂窝再生|蜂王死亡结算]]。 [死亡动画回调](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899) · [尸体态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2583) · [休眠强制入口](../../../raw/current/scripts/components/health.lua#L561-L564) · [休眠监听](../../../raw/current/scripts/components/health.lua#L598-L609) |

## 验证记录

- 2026-11-22，Steam build `26474873`。静态核验活体／尸体用图、出场、普攻、召卫、号令、受击排队、飞离和死亡状态的派发、执行与清理。
- 未逐条展开公共冻结、睡眠、电击状态和伤害抗性，未测动画长度或游戏中的事件竞争。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
