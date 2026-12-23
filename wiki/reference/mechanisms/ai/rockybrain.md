---
title: 石虾与岩石大师行为树（rockybrain、rocky_bossbrain）
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查石虾与岩石大师的地震与受击护壳差异、普通石虾跟随或围观，以及岩石大师追击和冲刺请求。
aliases: [rockybrain, rocky_bossbrain, 石虾行为树, 岩石大师行为树, 石虾跟随, 石虾地震缩壳, 岩石大师何时冲刺]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/rocky.lua, prefabs/rocky_boss.lua, brains/rockybrain.lua, brains/rocky_bossbrain.lua, behaviours/useshield.lua, behaviours/chaseandattack.lua, behaviours/follow.lua, behaviours/wander.lua, behaviourtree.lua, components/herd.lua, components/timer.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 石虾与岩石大师行为树（rockybrain、rocky_bossbrain）

## 快速判断

- [[reference/prefabs/rocky|石虾与岩石大师]]分别用 `rockybrain` 和 `rocky_bossbrain`，普通形态的根节点重评周期均 0.25 秒。破壳、护壳和惊慌优先于战斗，两个 Brain 分别处理随从与冲刺，结算帧看[[reference/stategraphs/SGrocky|共享状态图]]。[石虾挂载](../../../../raw/current/scripts/prefabs/rocky.lua#L567-L579) [大师挂载](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L573-L583) [石虾根](../../../../raw/current/scripts/brains/rockybrain.lua#L165-L192) [大师根](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L80-L102)

## 护壳与破壳

| 门禁 | 石虾 `rockybrain` | 岩石大师 `rocky_bossbrain` |
|---|---|---|
| 自定义入壳 | 地震直接请求 15 至不足 20 秒。否则须没有 `bouldercd`、战斗目标和领袖，才请求自然缩壳 | 自然缩壳只查 `bouldercd` 和战斗目标，地震没有单独分支 |
| 通用入壳 | 自定义分支无请求时，累计伤害严格超过 200、火伤、提前躲投射物或 `epicscare` 均可触发 | 累计伤害严格超过 400 或火伤可触发。关闭提前躲投射物和受惊缩壳 |
| 出壳 | 地震期间直接禁止。过了末次受击严格 5 秒、受惊到期且无持续火伤时，有领袖或敌人可提前结束自定义时段 | 仍须等末次受击严格超过 5 秒并无持续火伤。有敌人可提前结束自定义时段 |

自然缩壳时段都是 60 至不足 75 秒。非冻结时，通用受击、火伤或投射物监听可刷新末次受击时间、清原有的自定义结束时刻。两种宿主新得目标都会请求暂停 `bouldercd`，清目标时在未处模拟休眠时尝试恢复。两处清敌回调的 `SetTimeLeft` 调用缺计时器名，实际的最低余时由状态图 `DoBoulderCD` 设定。[石虾门禁](../../../../raw/current/scripts/brains/rockybrain.lua#L23-L57) [大师门禁](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L12-L32) [自然时段](../../../../raw/current/scripts/tuning.lua#L9636-L9640) [通用监听](../../../../raw/current/scripts/behaviours/useshield.lua#L22-L40) [通用门禁与接管](../../../../raw/current/scripts/behaviours/useshield.lua#L54-L167) [石虾时钟](../../../../raw/current/scripts/prefabs/rocky.lua#L413-L430) [大师时钟](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L432-L456) [计时接口](../../../../raw/current/scripts/components/timer.lua#L104-L114)

## 石虾的随从、围观与觅食

- `epicscare` 另开忠诚惊慌计时。在受惊窗口内每隔至少 3 秒可判一次，仍有领袖且忠诚为正时，以基础 20% 概率经运气判定尝试脱离领袖，同时清战斗目标。若自己的敌人正在打岩石大师，则先尝试跟随这个敌人，距离参数 8／12／16，或站住面对它。敌人没有当前目标时，还可查它上一个仍活着的大师，距上次开打不足 6 秒或大师仍锁定它都可延续围观。[忠诚与顺序](../../../../raw/current/scripts/brains/rockybrain.lua#L111-L130) [监听和围观分支](../../../../raw/current/scripts/brains/rockybrain.lua#L156-L189) [实际战斗关系](../../../../raw/current/scripts/prefabs/rocky.lua#L379-L401)
- 通常追击参数 20 秒／16 距离，进树时可受春季战斗倍率修饰。吃食先找库存内能吃的对象，只有地面取食额外要求不在 `doing`，半径 15、`edible_ELEMENTAL` 加库存物品标签、物品可拾且存在至少 8 秒，并在有效地面上。走近先 `PICKUP`，库存后续再执行 `EAT`。让位时跟随领袖 4／6／10，只走不跑；再后备尝试面向玩家，最后围 `herd` 坐标游荡。[追击及跟随](../../../../raw/current/scripts/brains/rockybrain.lua#L9-L21) [刷食](../../../../raw/current/scripts/brains/rockybrain.lua#L77-L109) [树顺序](../../../../raw/current/scripts/brains/rockybrain.lua#L178-L189) [春季规则](../../../../raw/current/scripts/simutil.lua#L560-L562) [跟随距离行为](../../../../raw/current/scripts/behaviours/follow.lua#L90-L177)

## 岩石大师的追击与冲刺请求

- 岩石大师并行尝试追击和额外 `doattack`。普通型的追击参数以 20 秒／20 距离为基准，建树时两项都经 `SpringCombatMod`，当时是春季则乘春季倍率，并给追击传 `walk=true`。追击是先访问的子节点，失败时本轮并行节点提早退出。额外请求要求无攻击冷却、无 `busy`、无 `dashcd`，且敌人严格小于「当前冲刺基准 × 1.4 ＋敌人物理半径」的距离。能否剪击或冲刺仍由状态图决定。枯萎变体强制应用春季倍率，树内只有战斗与游荡。[普通根](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L80-L102) [追击基准](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L7-L15) [春季规则](../../../../raw/current/scripts/simutil.lua#L560-L562) [追击入参](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) [并行失败](../../../../raw/current/scripts/behaviourtree.lua#L661-L675) [冲刺基准](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L425-L430) [枯萎树](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L62-L79)
- 大师在不忙且不在 `doing` 时直接搜地面食物，半径 15，物品存在至少 8 秒、位于有效地面并可吃，派距离参数 1 的 `EAT`。两种 Brain 都把群组件写的 `knownlocations.herd` 作为游荡锚，距锚严格超过 16 时回去，没有有效坐标时从当前位置择向。[大师吃食](../../../../raw/current/scripts/brains/rocky_bossbrain.lua#L34-L56) [石虾游荡](../../../../raw/current/scripts/brains/rockybrain.lua#L9-L13) [石虾群坐标](../../../../raw/current/scripts/brains/rockybrain.lua#L132-L142) [群刷新](../../../../raw/current/scripts/components/herd.lua#L230-L240) [游荡执行](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- 源码审阅：Steam build 26474873 的两个根、`UseShield` 消费、普通随从陪战、追击和冲刺请求。
- 未覆盖：地形对实机 AI 的影响、枯萎连冲的所有战斗情形。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
