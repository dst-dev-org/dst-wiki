---
title: "姜饼猪与爬行演出（gingerbreadpig、gingerdeadpig）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查冬季盛宴的姜饼猪怎样接近玩家、留下碎屑并把追踪引向猪屋或座狼，以及锤屋后出现的爬行演出。"
aliases: [gingerbreadpig, gingerdeadpig, 姜饼猪, 姜饼猪引路, 姜饼猪逃跑, 姜饼猪锤屋演出, 姜饼猪怎么消失]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gingerbreadpig.lua, prefabs/gingerbreadhouse.lua, prefabs/forest.lua, components/gingerbreadhunter.lua, components/playerprox.lua, stategraphs/SGgingerbreadpig.lua, stategraphs/SGgingerdeadpig.lua, entityscript.lua, simutil.lua, mainfunctions.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 姜饼猪与爬行演出（gingerbreadpig、gingerdeadpig）

## 快速判断

- 冬季盛宴的地表 [[reference/components/gingerbreadhunter|姜饼猎手]]会生成活体 `gingerbreadpig`。受惊并远离合格玩家后，可把一次追踪推到下一只猪、[[reference/prefabs/gingerbreadhouse|姜饼猪屋]]或 [[reference/prefabs/warg#姜饼猪追踪生成姜饼座狼|姜饼座狼]]。[世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)、[初次生成](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L130)、[远离推进](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L71)、[终点分流](../../../raw/current/scripts/components/gingerbreadhunter.lua#L184-L218)
- 锤拆未烧成焦炭的猪屋可能出现同名的 `gingerdeadpig`。这是单独注册的爬行演出，只接状态图。两者动画见 [[reference/stategraphs/SGgingerbreadpig|姜饼猪状态图]]，活体跑动见 [[reference/mechanisms/ai/gingerbreadpigbrain|姜饼猪行为树]]。[锤屋生成](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L70)、[爬行工厂](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L175-L225)

## 注册与构造

| 注册与显示 | 工厂分端 | 主模拟职责 |
|---|---|---|
| `gingerbreadpig` 姜饼猪 | `fn` 建实体、网络与角色物理，带 `character`、`electricdamageimmune`。客户端在 pristine 后返回。[工厂分端](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L99-L123)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L346025-L346027) | `SGgingerbreadpig`、`gingerbreadpigbrain`、玩家近距、生命、战斗、掉落和睡眠等组件。跑速 10，掉落表一份节日欢愉及三份饼干屑，本体睡眠测试固定拒绝入睡。[装配](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L125-L154)、[跑速](../../../raw/current/scripts/tuning.lua#L5185)、[掉落表](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L13-L19)、[睡眠测试](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L73-L79) |
| `gingerdeadpig` 姜饼猪 | `dead_fn` 共用动画资源，物理切到世界碰撞组，带 `DECOR`、`NOCLICK`。[构造与标签](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L175-L211)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L346035-L346037) | 主模拟仅装 locomotor 与 `SGgingerdeadpig`，以零延时任务进爬行起手，实体不保存。[主模拟](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L213-L221)、[双注册](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L224-L225) |

## 追逐与路线推进

1. 地表猎手每累计三次 `cycles` 更新，抽取从零到不足半个游戏日的开猎延时。任务从 `availableplayers` 的副本随机抽引路玩家，此步不检查存活或可见性。以该玩家为起点，水平距离 45 处尝试找落点，再用落点的 `(x, 0, z)` 检查不足 40 距内是否有可见玩家，检查不限生死。落点通过后，首只猪记录该玩家为 `leash_target`，并安排 1.5 个游戏日后的死亡任务。路线末点补出的下一只猪只标记 `chased`，沿用剩余死亡时限，未绑定原来的引路领袖。[周期常量](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L11)、[开猎计时](../../../raw/current/scripts/components/gingerbreadhunter.lua#L27-L45)、[候选入表](../../../raw/current/scripts/components/gingerbreadhunter.lua#L47-L55)、[落点计算](../../../raw/current/scripts/components/gingerbreadhunter.lua#L75-L95)、[首只猪](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L130)、[落点玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[后续猪](../../../raw/current/scripts/components/gingerbreadhunter.lua#L208-L212)
2. 活体的近距与远距感应只查可见存活玩家。找到距猪不足 15 的合格玩家才触发靠近。进入近距后，找不到任何距猪不足 45 的合格玩家才触发远离。近距回调发送 `onplayernear`，设置 `chased` 并记触发者。离开 `scared` 才写 `chased_by_player`。受惊第 10 帧尝试掉一份屑并安排每 3 秒再尝试，空闲、睡眠或 5 距内已有屑时跳过。屑用途见 [[reference/prefabs/crumbs|饼干屑]]。[近距装配](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L125-L136)、[距离门禁](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[近距玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L81)、[远距玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[近距身份](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L59)、[受惊标记和掉屑帧](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L90-L120)、[屑任务](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L21-L53)
3. 远离回调触发后若有追逐标记，就先清标记，再尝试找齐五点。首点距原猪 15，余下各点距前一点 15，逐点用 `(x, 0, z)` 复查不足 40 距内没有可见玩家，仍不限生死。失败会保留原猪，不加猎次。成功加一、摆放路线并将原猪替换为一份屑。结算用此前记录且仍有效的玩家做幸运检定，距原猪最近的人可以是另一人。回调末尾清掉原引用。[近远判断](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[远离回调](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L61-L71)、[步距常量](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L2)、[取点及计数](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L171)、[落点玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[原位替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)
4. 五点中前四点摆屑。猎次不超过 3 时末点生成下一只猪。猎次超过 3 后，用基础 20% 的幸运检定决定是否跳过造屋。没跳过时尝试 2～5 个猪屋位置，只有满足地表判定的点才造屋。没有实际造出屋就摆座狼，终局后清零。组件开新猎也会重置计数。[阈值和参数](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L11)、[开猎清零](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L102)、[末点与重置](../../../raw/current/scripts/components/gingerbreadhunter.lua#L173-L218)

## 退场、存读和锤屋演出

- 活体死亡入态时，已被追且仍有追逐标记，或不足 30 距内有可见玩家，方调用掉落表。计时死亡走同一门禁，远离推进成功则用整只实体换屑。活体实际移除时取消剩余的碎屑和死亡任务。存档只写自有死亡任务的剩余时间，加载结束时恢复该时间，缺失时用 1.5 个游戏日。[掉落门禁](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L68-L88)、[玩家距离](../../../raw/current/scripts/entityscript.lua#L1452-L1455)、[默认不限生死](../../../raw/current/scripts/simutil.lua#L159-L172)、[替换](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L61-L71)、[移除清任务](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L156-L170)、[活体存读](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L81-L97)
- 锤完未挂 `burnt` 的猪屋后，基础 30% 的幸运检定可同时带来一只 `gingerdeadpig` 和额外一份节日欢愉。爬行演出由自己的状态图播放并侵蚀移除。屋本身的拆除和掉落见 [[reference/prefabs/gingerbreadhouse|姜饼猪屋]]。[生成条件和额外掉落](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L70)、[概率常量](../../../raw/current/scripts/tuning.lua#L9405)、[爬行超时转退场](../../../raw/current/scripts/stategraphs/SGgingerdeadpig.lua#L81-L99)、[演出回收](../../../raw/current/scripts/stategraphs/SGgingerdeadpig.lua#L35-L56)

## 常见陷阱与限制

- 最初的追赶者离开时，若远距内还有任意合格玩家，远离回调不会触发。[近远判断](../../../raw/current/scripts/components/playerprox.lua#L44-L60)

## 验证记录

- Steam build 26474873 静态核对活体与同厂演出、追踪推进、敌对遭遇分流和退场。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
