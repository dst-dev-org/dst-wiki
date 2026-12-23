---
title: "虚空面具与巨荒蜈状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查游离虚空面具的步态和受击，巨荒蜈的起停、碰撞、第 30 帧进食、翻身受伤窗口与全链死亡。"
aliases: [SGshadowthrall_parasite, SGshadowthrall_centipede, 虚空面具状态图, 巨荒蜈状态图, 巨荒蜈翻身, 巨荒蜈进食帧]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGshadowthrall_parasite.lua, stategraphs/SGshadowthrall_centipede.lua, stategraphs/commonstates.lua, prefabs/shadowthrall_parasite.lua, prefabs/shadowthrall_centipede.lua, components/centipedebody.lua, components/combat.lua, components/health.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚空面具与巨荒蜈状态图

## 快速判断

[[reference/prefabs/shadowthrall-parasite-centipede|游离虚空面具]]和巨荒蜈各实装一张图，初态都是 `idle`。蜈蚣头、躯干共用图，控制器装自己的脑，没有状态图。[[reference/mechanisms/ai/shadowthrall-parasite-centipede-brains|行为树]]给出逃离、选头和觅食请求。 [面具接入](../../../raw/current/scripts/prefabs/shadowthrall_parasite.lua#L129-L138) [面具图](../../../raw/current/scripts/stategraphs/SGshadowthrall_parasite.lua#L54-L57) · [蜈蚣接入](../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L275-L292) [控制器](../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L365-L412) [蜈蚣图](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L382)

## 游离虚空面具的状态

游离体接共用行走、跑动和受击。跑动复用造型的 `walk_pre`、`walk_loop`、`walk_pst`；受击通过共用事件门进入 `hit`，停步并在动画结束且播完时回空闲。工厂把生命设为无敌，图也没有攻击或附身动作。宿主帽接管和尸体复活来自另一个实体或宿主图。 [事件与空闲](../../../raw/current/scripts/stategraphs/SGshadowthrall_parasite.lua#L3-L31) [受击和步态](../../../raw/current/scripts/stategraphs/SGshadowthrall_parasite.lua#L33-L57) · [受击共用门](../../../raw/current/scripts/stategraphs/commonstates.lua#L313-L332) [工厂无敌配置](../../../raw/current/scripts/prefabs/shadowthrall_parasite.lua#L119-L136) [复活演出](../../../raw/current/scripts/prefabs/shadowthrall_parasite.lua#L141-L170)

## 巨荒蜈的体节状态

| 状态或事件 | 实际执行 |
|---|---|
| 移动启停 | `locomote` 需非忙。移动态不再想前进时进相符的停步态，空闲开始前进或移动中跑／走意图变更则进入相符的起步态。控制头转态还会给其余节各排 0 至不足 12 帧的起／停任务，并取消它们上一次尚存的此类任务。各节按换头设定选正走或倒走动画。 [起停任务](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L7-L42) · [事件门](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L54-L82) · [方向动画](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L114-L116) [共用步态](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L331-L380) |
| 攻击与撞击 | 图没有 `doattack` 转态，物理回调承担撞击。先排除暗影等标签，运动满 10 帧且三维速度平方 `≥4` 才排 2 帧后的处理。结算重查目标有效与共用撞击标记。可直接杀带 `smashable` 且有生命的目标，或破坏可工作且工作动作非捕虫网的对象；否则对活体尝试普攻并发击退，发送击退不等同于普攻成功。仍可工作的物件及活体分支会记 15 帧共享标记，活体有坐骑时也标记坐骑。 [状态图事件](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L44-L98) · [碰撞筛选和结算](../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L39-L90) [碰撞安装](../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L239-L252) |
| 进食与增节 | `ACTIONS.EAT → eat` 在第 30 帧尝试执行该体节的缓冲动作。控制头进食时给其余节排不足 10 帧的同态演出，另一头用 `eat_neutral`；同步未替其它节建立吃食动作。增节由组件创建新躯干再派 `grow_segment`，图非忙才播新节形成。 [动作注册](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L3-L5) · [状态同步](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L118-L140) · [吃食状态](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L191-L225) [结算](../../../raw/current/scripts/actions.lua#L799-L810) · [增节请求](../../../raw/current/scripts/components/centipedebody.lua#L173-L184) [增节态](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L315-L328) |
| 翻身与恢复 | `start_struggle` 排已在挣扎者。控制头进入 `struggle_pre` 时先排其余节的同步任务，并在本次入态撤控制器无敌和硬甲。各节进入前摇时撤各自保护、停步并清缓冲。前摇后播四段 `struggle_loop`，队列结束进入 `struggle_pst` 时恢复各自的保护，控制头也再次保护控制器。保护恢复发生在起身动画开始。 [事件](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L84-L98) · [翻身三态](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L246-L313) |
| 死亡 | 控制器死亡先要求各节 `ForceKill`。节的死亡事件只有控制头可直接入 `death`。该头入态排其余各节同步，进入 `death` 的节随即掉落。此态未挂动画结束自删；各节生命组件负责普通淡出，任何一节被移除都可带走控制器和余节。 [强杀](../../../raw/current/scripts/prefabs/shadowthrall_centipede.lua#L358-L363) · [直接入态门](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L44-L52) · [同步与掉落](../../../raw/current/scripts/stategraphs/SGshadowthrall_centipede.lua#L227-L242) · [生命淡出](../../../raw/current/scripts/components/health.lua#L584-L612) [移除入口](../../../raw/current/scripts/components/centipedebody.lua#L27-L32) [解约束与移除](../../../raw/current/scripts/components/centipedebody.lua#L298-L307) |

## 验证记录

- Steam build 26474873 同版静态核对两张图、共用门、体节事件与碰撞结算。未运行游戏，未实测碰撞密度、延时同步中断、动画资源长度或网络。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
