---
title: "蘑菇地精状态图（SGmushgnome）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查蘑菇地精出土保护、攻击喷孢帧、中断和死亡停喷。"
aliases: [SGmushgnome, 蘑菇地精状态图, 蘑菇地精喷孢帧, 蘑菇地精出土]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mushgnome.lua, prefabs/mushgnome_spawner.lua, stategraphs/SGmushgnome.lua, stategraphs/commonstates.lua, components/combat.lua, fx.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇地精状态图（SGmushgnome）

## 快速判断

[[reference/prefabs/mushgnome|蘑菇地精]]挂 `SGmushgnome`，图内名 `mushgnome`，初态为 `idle`。生成器另发 `spawn`，第 24 帧撤 `noattack`、`noelectrocute`，动画结束回空闲。[驱动](../../../raw/current/scripts/prefabs/mushgnome.lua#L138-L145)、[图定义](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L383)、[生成器通知](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L15-L17)、[出土](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L297-L320)

## 攻击喷发与退场

- `doattack` 与 `spawn` 都须存活，非忙碌或处于未电击的受击态。攻击先去 `attack_pre`，传入的目标未用来决定喷发中心。前摇播完进 `attack`，此时才 `StartAttack` 重开冷却，并保存地精的位置和打乱后的十二个方向。[事件门禁](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L41-L53)、[方向组](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L3-L17)、[前摇和攻击入态](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L159-L196)、[重开冷却](../../../raw/current/scripts/components/combat.lua#L763-L768)
- 攻击第 23 帧在记录点造一份 `spore_moon_coughout` 表现。第 25 至 36 帧逐帧造实际 `spore_moon`，以记录点为中心，各在一个方向上取 1 至不足 2 的半径，直接放置。这段时间线不调用 `DoAttack` 直接结算伤害。孢子自身的接近和爆裂见[[reference/prefabs/mushtree-spores|月亮孢子]]。攻击态自身的超时是 2 至不足 2.5 秒，之后转收尾，任何离态都会停旋转声。[表现注册](../../../raw/current/scripts/fx.lua#L1943)、[放置方法](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L79-L85)、[超时与记录点](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L186-L196)、[逐帧和退出](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L199-L248)、[收尾](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L253-L269)
- 活体受击先试电击。普通受击要无 `attack`、`waking`、`sleeping`，通过受击恢复检查，且不忙或当前为冻结态，才切 `hit`。`hit` 入态刷新受击恢复起点。死亡入态播死亡、停物理和卸碰撞，原地放掉落表，随后停止周期喷孢。[受击条件](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L28-L39)、[恢复计时](../../../raw/current/scripts/stategraphs/commonstates.lua#L93-L139)、[受击入态](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L274-L281)、[死亡](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L89-L108)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
