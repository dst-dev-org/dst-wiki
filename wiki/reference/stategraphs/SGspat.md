---
title: 钢羊状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查钢羊从假尸显形的保护帧、近战第 5 帧和喷吐第 27 帧的出手目标，以及死亡掉落的分流。
aliases: [SGspat, 钢羊状态图, 钢羊喷吐帧, 钢羊伏击显形]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/spat.lua, stategraphs/SGspat.lua, stategraphs/commonstates.lua, behaviours/faceentity.lua, components/prophider.lua, components/combat.lua, components/health.lua, components/weapon.lua, components/complexprojectile.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 钢羊状态图

## 快速判断

- [[reference/prefabs/spat|钢羊]]主模拟使用 `SGspat`，图名 `spat`，活体从 `init` 进空闲。战斗由[[reference/mechanisms/ai/spatbrain|行为树]]选武器，状态图再按手中武器决定动画。 [主模拟挂载](../../../raw/current/scripts/prefabs/spat.lua#L271-L288)、[初态](../../../raw/current/scripts/stategraphs/SGspat.lua#L273-L288)、[通用初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)、[动作入口](../../../raw/current/scripts/stategraphs/SGspat.lua#L12-L23)

## 关键流程

| 入口 | 执行与退出 |
|---|---|
| 伏击显形 | `ShowFromProp` 先让实体回场，再调用 `OnVisibleFn` 切 `spawn_shake`。入态停移动，带 `busy`、`invisible`、`noattack`、`temp_invincible` 与 `noelectrocute`。第 3 帧只撤三项显形保护 `invisible`、`noattack`、`temp_invincible`。动画确认完成后转 `bellow(count=2)`，两次叫完回空闲。 [回场](../../../raw/current/scripts/components/prophider.lua#L114-L132)、[回场回调](../../../raw/current/scripts/prefabs/spat.lua#L140-L142)、[显形帧](../../../raw/current/scripts/stategraphs/SGspat.lua#L69-L96)、[两次叫唤](../../../raw/current/scripts/stategraphs/SGspat.lua#L113-L134)、[暂时无敌](../../../raw/current/scripts/components/health.lua#L486-L490) |
| 近战 | `doattack` 先查活体、非触电和持有武器，检查武器带不带 `snotbomb`，并把事件 `data.target` 交动作态。近战入态保存该目标并 `StartAttack`，第 5 帧停移动并尝试命中，动画队列播完回空闲。 [分派](../../../raw/current/scripts/stategraphs/SGspat.lua#L12-L23)、[近战时序](../../../raw/current/scripts/stategraphs/SGspat.lua#L178-L203) |
| 喷吐 | 武器带 `snotbomb` 时进入 `launchprojectile`，入态保存事件目标、停移动并 `StartAttack`。第 19 帧播音，第 27 帧 `DoAttack` 通过战斗门禁才按当时武器尝试发射，动画队列播完回空闲。 [分派](../../../raw/current/scripts/stategraphs/SGspat.lua#L12-L23)、[喷吐时序](../../../raw/current/scripts/stategraphs/SGspat.lua#L205-L233)、[战斗门禁和发射](../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[远程武器分支](../../../raw/current/scripts/components/combat.lua#L1185-L1189) |
| 受击与退场 | 受击调共用处理，可能触电或进 `hit`；后者遵守忙态及中断标签，并安装投射物受击恢复。听号时若传吹奏实体且活着、非攻非触电，就朝其位置叫唤，掉忠诚事件在相同状态门禁下抖身。死亡停物理、卸碰撞并调用 `DropDeathLoot`，动画结束后共用成尸处理看 `is_corpsing`。 [事件](../../../raw/current/scripts/stategraphs/SGspat.lua#L5-L43)、[受击分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L299-L321)、[受击态](../../../raw/current/scripts/stategraphs/SGspat.lua#L273-L278)、[死亡态](../../../raw/current/scripts/stategraphs/SGspat.lua#L235-L251)、[成尸条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)、[掉落分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200) |

注意区分攻击事件目标、发射位置与命中兜底对象。两态结算传保存的目标，保存非空但失效时，命中检查用该失效引用；保存为空才回退当前战斗目标。发射时读取命中候选的位置来定弹道。弹体落点没有指定对象时，又独立读取攻击者当时的当前目标，只检查这一个兜底对象是否仍有效且在溅射半径内。 [取目标和武器](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[发射位置](../../../raw/current/scripts/components/weapon.lua#L146-L149)、[落点兜底](../../../raw/current/scripts/prefabs/spat.lua#L295-L328)

## 验证记录

- 源码审阅：Steam build 26474873 的伏击显形与叫唤、持武器分派、攻击帧及目标、受击与死亡。
- 未覆盖：全部音画参数、通用异常状态的组合、尸体系统后续采肉。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
