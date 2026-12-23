---
title: "墨荒巨口与双翼状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查巨口跳咬、潜伏咬与双翼第 23 帧齐射，以及暗影憎恶召唤体的攻击与退场。"
aliases: ["SGshadowthrall_mouth", "SGshadowthrall_wings", "墨荒巨口状态图", "墨荒双翼状态图", "墨荒巨口潜伏咬", "墨荒双翼齐射帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowthrall_mouth.lua", "prefabs/shadowthrall_wings.lua", "prefabs/shadowthrall_projectile_fx.lua", "stategraphs/SGshadowthrall_mouth.lua", "stategraphs/SGshadowthrall_wings.lua", "components/combat.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒巨口与双翼状态图

## 快速判断

[[reference/prefabs/shadowthrall-mouth-wings|巨口和双翼墨荒]]各装一张图，内部名为 `shadowthrall_mouth`、`shadowthrall_wings`，初态均为 `idle`。两者都从 `doattack` 事件派发普通攻击。裂缝调度使巨口进入隐藏待机，双翼进入出场展开；暗影憎恶召唤体则直进专用咬击或飞行状态。 [两图装配](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L319-L320) [双翼装配](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L341-L342) · [巨口图与事件](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L3-L25) [图名](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1346) · [双翼图与事件](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L3-L30) [图名](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L584) · [巨口延时](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1082-L1104) [双翼展开](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L106-L144)

## 巨口跳跃、咬击和潜伏

- 非忙时的攻击请求须先拿到咬击预约，潜伏进 `stealth_smile`，显形且无 `leap_cd` 进 `leap_pre`，否则进普通咬前摇。显形待机收到移动意图走另一条跳跃入口，有战斗目标时查战斗冷却，没有战斗目标时用有效的移动目的点 `dest`；该入口不先预约，也不查 `leap_cd`。普通受击可以缓存攻击请求，第 9 帧重试，失败分支实际清的是拼错的 `dotattack` 字段并撤忙碌。潜伏受击转显形受击串。 [分派及受击门](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L3-L69) · [受击时序](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L335-L370) [退潜受击](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1289-L1342)
- 前摇第 12 帧关对象碰撞。正常播完后，仍有效的目标可以让落点尝试延至目标背后，落点须为陆地且与目标间可走；目标失效则沿用旧坐标。入 `leap` 重排 14 秒跃击冷却，本体隐藏、替身进场。有非零水平偏移时，计划距离截到至多 8，再除以替身动画时长设置前向电机速度。替身动画完成后切落地，离跃态收起替身并让本体在替身实际停点恢复可见与碰撞。 `land` 入态以 15 普通和 10 位面作基准值尝试范围伤害并击退，然后恢复咬击的 35／20。第 9 帧只有自身不冷却、朝向和距离均通过且拿到预约才追咬；目标已进落地处理表转尾咬。第 11 帧可打断，第 13 帧撤忙碌。 [前摇及落点](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L452-L542) · [跃起和替身离场](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L545-L609) · [落地执行](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L613-L669) · [参数](../../../raw/current/scripts/tuning.lua#L7744-L7756)
- 普通 `bite_loop` 和 `bite_final` 都在第 6 帧从身前 0.75 的位置以半径 1 加目标物理半径判定范围，仍过目标有效、阵营等过滤。本次通过范围和索敌门的对象写入下一张表，若已在前表就追加击退；落地入态也可写前表，所以首次普通咬已可追加击退。对符合击退条件的骑手，其坐骑只额外写入下一张表，这一步无需复查坐骑范围或结算坐骑伤害。普通伤害仍过战斗结算门。目标可继续追咬且未出现在上次范围表时，最多四轮循环后再尾咬一次；单次尾咬也可直接开始。普通尾咬离开清预约并挂 3 秒共享门。 [范围及条件](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L72-L125) · [落地写表](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L127-L168) · [落地调用](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L616-L629) · [战斗命中门](../../../raw/current/scripts/components/combat.lua#L1120-L1154) · [前摇与循环](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L673-L765) · [尾咬和清理](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L769-L809) · [共享门](../../../raw/current/scripts/tuning.lua#L7748-L7751)
- 潜伏攻击入微笑态会传到有效目标的位置并跟随。微笑结束目标有效且严格小于 8 才进潜伏咬；第 14 帧停止追踪，第 22 帧扫自身半径基准 1.5，并派 `bit_by_shadowthrall_stealth`，将预约换成 4 秒共享计时。中断、失败或收尾会清仍握有的预约。 [追踪](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L281-L305) · [微笑到咬](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1139-L1185) · [潜伏出手](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1187-L1265) · [范围和独有事件](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L127-L169) · [共享门](../../../raw/current/scripts/tuning.lua#L7748)
- 暗影憎恶召出的巨口走专用链。首咬第 8 帧，续咬和尾咬第 6 帧，范围函数有合格对象即给宿主发咬到通知，不等待实际扣血结果。首咬和续咬结束检查宿主存活及前方瓦片／竞技场边界。续咬的次数参数在有过咬到或记到正前钻刺碰撞时为 3，否则场内 7、场外 5；这里只计循环状态参数，尾咬仍另执行。尾咬播完移除。 [首咬与结束门](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L832-L914) · [续咬计数](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L918-L1007) · [钻刺回调](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L172-L185) · [尾咬](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1022-L1078)

## 双翼出场、齐射和飞行散弹

- 展开第 45 帧撤出现、不可攻击和临时无敌，恢复人物碰撞；第 48 帧才开放打断。普通攻击拒绝手或角正在攻击的情况，还须有效事件目标。双翼受击第 11 帧仅在未排攻击时开放打断，第 12 帧消费缓存并走同一攻击门。 [展开时间线](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L134-L188) · [普通攻击门](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L3-L30) · [受击缓存](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L231-L272)
- 普通 `cast` 持续更新缓存目标坐标，目标失效仍用最后坐标。第 23 帧才开启自己的攻击冷却，更新队伍轮次，至少给同伴留 1.5 秒冷却；用此时战斗目标尝试整队设敌和站位。弹幕的中心仍读缓存，若尚有有效缓存引用便再取实时坐标；没有坐标时取面向前方 8。一个中心、五个半径 2 的环点发射，各发共享命中表和声音表。实际弹体在落点先验证范围和标签，同一轮已结算该目标就跳过；有效发射者作施害者，失效则用弹体，输入 25 普通加弹体的 30 位面。 [开冷却和分队站位](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L40-L89) · [缓存及六发](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L276-L346) · [落点结算](../../../raw/current/scripts/prefabs/shadowthrall_projectile_fx.lua#L18-L60) [位面装配](../../../raw/current/scripts/prefabs/shadowthrall_projectile_fx.lua#L105-L117) · [弹伤常量](../../../raw/current/scripts/tuning.lua#L7737-L7742)
- 召唤双翼的 `shrouden_flyby` 用 0.24 秒间隔参数逐次发单弹，发射点抬高，并为各弹单独加 5 点位面与宿主重置监听。代码的散点角条件实际比较 `(theta + math.random()) < 0.5` 再选 `offs` 或 `-offs`。散点严格 2.4 内会先找有效活队列目标吸附，无命中才试近期非玩家施害者。跨出入场地边界、在场内过 8 秒后遇无效瓦片或宿主死亡会转收尾。场外到 8 秒也收尾，场内到时只开始减转向。收尾第 17 帧关阴影，动画完移除。 [飞行和分弹](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L360-L466) · [飞行后半](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L468-L523) [收尾](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L527-L550) · [位面调值](../../../raw/current/scripts/tuning.lua#L9763)

## 验证记录

Steam 26474873 静态核对实际事件、状态帧、范围接入与施害者，未运行游戏。未实测动画更新与碰撞同拍，以及首领最近施害者名册和多枚弹的实际落点。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
