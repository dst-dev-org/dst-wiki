---
title: "穴居猴普通与梦魇行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: "mechanism"
summary: "查普通穴居猴回家、避玩家与投掷优先级、跟随时如何抢物和偷窃，以及梦魇穴居猴的近战追击。"
aliases: ["monkeybrain", "nightmaremonkeybrain", "穴居猴行为树", "梦魇穴居猴AI", "穴居猴偷东西", "穴居猴偷箱子"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/monkey.lua, prefabs/monkeybarrel.lua, brains/monkeybrain.lua, brains/nightmaremonkeybrain.lua, brains/braincommon.lua, behaviours/chaseandattack.lua, behaviours/runaway.lua, behaviours/leash.lua, bufferedaction.lua, actions.lua, components/thief.lua, components/container.lua, components/homeseeker.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 穴居猴普通与梦魇行为树

## 快速判断

[[reference/prefabs/monkey|穴居猴]]初建装 `monkeybrain`，变梦魇时换成 `nightmaremonkeybrain`。两根的重评参数均为 0.25 秒，提交帧看[[reference/stategraphs/SGmonkey|穴居猴状态图]]。 [初始装配](../../../../raw/current/scripts/prefabs/monkey.lua#L492-L493) [换脑](../../../../raw/current/scripts/prefabs/monkey.lua#L264-L303) [普通根](../../../../raw/current/scripts/brains/monkeybrain.lua#L284-L363) [梦魇根](../../../../raw/current/scripts/brains/nightmaremonkeybrain.lua#L21-L35)

## 普通：回巢、避敌与找食

- 通用惊慌和电围栏避险在最前，随后处理 `gohome` 事件及酸雨返家。Brain 的返家动作要求 `homeseeker.home` 有效且未正在燃烧，排 `GOHOME`。再后检查附近玩家，已有任意战斗目标时都可避开符合条件的玩家，撤离和停止距离参数是 7／15。当前目标是玩家且有粪便时，尝试装发射器并按 60 秒／40 距离追击。无粪便时先在半径 10 的候选内找有效地面、距当前目标至少 7 的粪便。 [门禁和常量](../../../../raw/current/scripts/brains/monkeybrain.lua#L8-L58) [返家条件](../../../../raw/current/scripts/brains/monkeybrain.lua#L269-L282) [顺序及武器](../../../../raw/current/scripts/brains/monkeybrain.lua#L284-L315) [撤离检查](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179) [追击边界](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)
- 无敌或敌人是玩家才走一般觅食。每次调用先有 75% 概率让位，忙碌、上次进食不足 30 秒或库存满也让位。否则先找库存可吃项，再在半径 10 内按空头位找帽子、地面食物、采摘、收成的顺序找候选。地面食物须存在严格超过 8 秒。采摘限指定产物和 `worm`，所以伪装可摘的[[reference/prefabs/worm|洞穴蠕虫]]也可入选。拾帽后只有物品仍归猴、符合头位并经过最初的空位门，才由零延时回调尝试装备。食后检查库存中找到的粪便栈，小于 3 或缺栈才尝试放入一份。 [找食及采摘](../../../../raw/current/scripts/brains/monkeybrain.lua#L61-L148) [拾帽回调](../../../../raw/current/scripts/prefabs/monkey.lua#L202-L219) [食性](../../../../raw/current/scripts/prefabs/monkey.lua#L473-L478) [食后增弹](../../../../raw/current/scripts/prefabs/monkey.lua#L51-L64)
- 觅食最后才在好奇且无战斗目标时尝试拾任意合格落物，派动作时把好奇关闭 10 秒。梦魇切换会关闭当时的好奇，但未取消此前排下的恢复任务，因此该标志仍可能由旧任务重新开启。对玩家无弹时后备是以当前目标位置牵引 20／15 或面对它。遇非玩家战斗目标则另尝试装近战武器追击。 [好奇任务](../../../../raw/current/scripts/brains/monkeybrain.lua#L79-L82) [普通后备和追击](../../../../raw/current/scripts/brains/monkeybrain.lua#L150-L167) [门禁顺序](../../../../raw/current/scripts/brains/monkeybrain.lua#L317-L344) [牵引边界](../../../../raw/current/scripts/behaviours/leash.lua#L35-L50) [梦魇切换](../../../../raw/current/scripts/prefabs/monkey.lua#L283-L303)

## 跟随与捣乱

- 对已选纠缠玩家先尝试捣乱，再按 5／7／10 参数跟随，之后可围玩家 10 内游荡。无纠缠和战斗目标时按桶登记的家点游荡，范围参数 20。捣乱先查自身半径 30 内可拾、非容器且出现不足 5 秒的东西，再看玩家当前缓冲的拾取。目标须有效、未被持有且通过物品过滤，只在猴的水平平方距离更短时抢拾。若玩家物品通过过滤而猴不更近，这次直接返回，容器分支不执行。 [跟随和游荡](../../../../raw/current/scripts/brains/monkeybrain.lua#L347-L363) [调值](../../../../raw/current/scripts/brains/monkeybrain.lua#L8-L25) [捣乱与抢拾](../../../../raw/current/scripts/brains/monkeybrain.lua#L174-L218)
- 容器分支沿用自身半径 30 的候选，并限定容器距纠缠玩家严格小于 15、未打开且可开。先合并各容器非空槽，随机选一件并立即起 15–30 秒容器冷却。执行时，缓冲动作复核物品的原持有者，额外要求当前持有者可开且未开、未被拿起也未在燃烧，并在 `STEAL` 再查严格小于 4 的距离。该脑未设 `attack`，通用 `thief` 过防偷检查才尝试丢出并发偷窃事件，动作成功也不保证物品实际掉出。 [选择与自定义门](../../../../raw/current/scripts/brains/monkeybrain.lua#L220-L257) [动作保存和校验](../../../../raw/current/scripts/bufferedaction.lua#L2-L6) [持有者复核](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) [偷窃执行](../../../../raw/current/scripts/actions.lua#L812-L828) [防偷与丢出](../../../../raw/current/scripts/components/thief.lua#L15-L58) [容器掉物](../../../../raw/current/scripts/components/container.lua#L221-L226) [锁槽](../../../../raw/current/scripts/components/container.lua#L247-L265)

## 梦魇：避火炬、近战与游荡

梦魇先查惊慌、电围栏和女王火炬，避火炬的距离参数是 10／15。随后尝试装近战武器并按 60 秒／40 距离追敌，再以家点为锚用范围参数 10 游荡。普通脑的归巢、丢粪便远程、找食和捣乱节点不会随换脑迁入。桶直接经 `homeseeker` 推入的回家动作属于外部请求。 [梦魇次序](../../../../raw/current/scripts/brains/nightmaremonkeybrain.lua#L5-L35) [女王火炬](../../../../raw/current/scripts/brains/braincommon.lua#L663-L674) [普通树对照](../../../../raw/current/scripts/brains/monkeybrain.lua#L284-L363) [桶端外部请求](../../../../raw/current/scripts/prefabs/monkeybarrel.lua#L71-L81) [回家派发](../../../../raw/current/scripts/components/homeseeker.lua#L40-L50)

## 验证记录

- 源码审阅为 Steam build 26474873，覆盖两个实际装配的根、拿取和偷窃候选、武器选择、退让和回家请求。
- 游戏未运行。未穷举外部容器、防偷组合和火炬的全部光照来源。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 behaviours/chaseandattack.lua、behaviours/runaway.lua、actions.lua、components/container.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 5 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
