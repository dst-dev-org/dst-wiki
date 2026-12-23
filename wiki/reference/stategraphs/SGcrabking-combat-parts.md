---
title: "加农炮塔、巨钳与蟹兵状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查加农炮塔破船第 8／16 帧与普通死亡分流，巨钳第 21–24 帧挥击，以及蟹卫、蟹骑士攻击和落水退场。"
aliases: [SGcrabking_cannontower, SGcrabkingclaw, SGcrabking_mob, 加农炮塔状态图, 巨钳状态图, 蟹卫状态图, 蟹骑士状态图, 炮塔破船时机, 巨钳挥击帧, 蟹骑士旋转攻击]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGcrabking_cannontower.lua, stategraphs/SGcrabkingclaw.lua, stategraphs/SGcrabking_mob.lua, stategraphs/commonstates.lua, prefabs/crabking_cannontower.lua, prefabs/crabking_claw.lua, prefabs/crabking_mob.lua, prefabs/boat.lua, components/combat.lua, entityscript.lua, tuning.lua, fx.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 加农炮塔、巨钳与蟹兵状态图

## 快速判断

- [[reference/prefabs/crabking-combat-parts|帝王蟹战斗部件]]在主模拟装配三个状态图。炮塔的射击由 Prefab 先抛弹再通知状态图，巨钳每次挥击扫四段，蟹卫与蟹骑士共用状态图并由型别、当时目标决定攻型。[炮塔装配](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L302-L324) [巨钳装配](../../../raw/current/scripts/prefabs/crabking_claw.lua#L145-L166) [蟹兵装配](../../../raw/current/scripts/prefabs/crabking_mob.lua#L145-L169)

## 炮塔破船、退场与掉落

- `SGcrabking_cannontower` 初始为 `breach_spawn`，浮起动画超时后进空膛 idle。宿主可另发 `ck_spawn` 或 `ck_breach`，后者进 `breach_pre` 后进入破船循环。载入和装填分支走状态超时衔接：`load` 超时到有弹 idle，`shoot` 超时到空膛 idle。受击通常保留 loaded/empty 进 `hit`，所以有弹射击尝试也可发生在带 loaded 的受击状态。若装填中断或其他切态使已登记的射击任务到期时没有 loaded，任务字段不会自动清掉，后续装填可能被该字段挡住。弹体实际离炮发生在 `DoShootCannon`，位于发 `ck_shootcannon` 之前。[事件与装填](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L10-L149) [初始态和浮起](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L265-L320) [射击调度与派发](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L128-L199) [任务完结](../../../raw/current/scripts/entityscript.lua#L1511-L1518)
- `breach` 每 2 至不足 3 秒进一次 `breach_thrust`。冲撞第 8 帧查当时仍相交且有生命、未死的船，扣 40 并放[[reference/prefabs/fx_boat_crackle#码头crackle-预警--延迟拆除--pop|码头裂痕效果]]（`fx_dock_crackle`）。循环、冲撞中查不到相交船就转 `breach_spawn`，随后回空膛可开炮。[前摇、循环、冲撞](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L151-L230) [FX 注册](../../../raw/current/scripts/fx.lua#L2507-L2538) [船伤常量](../../../raw/current/scripts/tuning.lua#L5430-L5432) [浮起](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L265-L281)
- 活塔在带 `breach` 且可被受击打断时转 `breach_pst`；死亡在任一 `breach` 标记态也转这里。入态即取消持久化，第 16 帧若当时仍有相交船，请求该船处理 `med_leak`，动画超时或离态移除。普通 `death` 才掉共享池、撤碰撞并放出一只进入 `break` 的蟹卫。动态漏点和草材质船伤以[[reference/prefabs/boat|船的事件处理]]为准。[受击和死亡](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L36-L52) [退场与普通破碎](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L234-L316) [两种船端事件实现](../../../raw/current/scripts/prefabs/boat.lua#L188-L233)

## 巨钳出水、扫击与下潜

- `SGcrabkingclaw` 仅在活且无 `nointerrupt` 时接受 `emerge`，出水第 14 帧撤 `invisible`、第 16 帧撤 `noattack` 和 `temp_invincible`、第 32 帧撤 `nointerrupt`。活钳若空闲或冻住可立即下潜，其他忙态先记请求，回 idle 才消费。下潜入态解冻并取消持久化，第 31 帧加不可攻击和临时无敌，第 33 帧加隐形，超时移除。[事件、idle 与出水](../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L93-L174) [下潜](../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L177-L206)
- 攻击进态停步、切八向并启动攻击冷却，第 18 帧挂挥击 FX，第 21–24 帧在半径 4 的分段弧内尝试攻击。实际筛选排阵营盟友和无效敌人，并结合目标物理半径与角度；本次扫击对每个通过门检的目标只尝试一次。离态清缓冲动作；FX 实际缓存字段为 `fx`，离态检查的字段是 `swipefx`，挥击 FX 由自己动画结束清掉。[扇形门检](../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L5-L53) [出手与离态](../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L209-L268) [FX 自清](../../../raw/current/scripts/prefabs/crabking_claw.lua#L246-L282)

## 蟹卫与蟹骑士出手、弃船及入场

- `SGcrabking_mob` 只在活且非忙时接收 `doattack`。普通蟹卫转平砍。带 `largecreature` 的骑士收到有目标引用的事件时，引用有效且水平距离 ≥3 才转旋转前摇，引用已失效或不足 3 会转平砍。无目标字段时骑士调用 `data.target:IsValid()` 会出错，`ForceAttack` 有可能发出这样的事件。平砍第 18 帧优先传入入态保存的引用，保存值为空才取此时的战斗目标，再走通用命中检查。旋转前摇对准入态目标，之后以向前马达速度 8 旋转 0.7 秒，每次更新在身后 0.4、基础半径 2.5 的区域挑选目标，每只只尝试一次，清马达和循环音后进入后摇及嘲讽。[选攻](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L82-L97) [距离定义](../../../raw/current/scripts/entityscript.lua#L1436-L1441) [攻击常量](../../../raw/current/scripts/tuning.lua#L5412-L5423) [平砍和旋转](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L239-L347) [区域门检](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L5-L46) [普通与强制发起](../../../raw/current/scripts/components/combat.lua#L829-L851) [目标回退与出手](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [实际命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1098)
- 行为树的 `ABANDON` 缓冲动作进入 `dive`。仍在船上时按船心朝当前位置定向，第 10 帧切地面碰撞掩码和前冲，第 30 帧停下并起水花，离态恢复原掩码。动画结束时查视觉地面或当前平台，有则落在陆地分支，无则入水；溺水事件满足 `ShouldDrown` 也会转入水。入水取消持久化、第 3 帧隐形、动画完移除；正常死亡才由死亡态掉蟹兵战利品。[动作、溺水入口](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L50-L70) [跳船和离态](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L446-L555) [死亡](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L124-L139)
- 首领投出的蟹兵在 `flying` 收到 `hit_ground` 后按实际落点是否可通行分陆地与水中；炮塔释放的蟹卫从 `break` 开始，动画结束改按 `IsOceanAtPoint` 分流。落地收尾动画完成时，若有待睡标记则进睡眠，否则回 idle；两条落水路径都在相应动画后直接移除。[飞行入场](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L565-L606) [破塔入场](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L369-L443) [收尾门](../../../raw/current/scripts/stategraphs/commonstates.lua#L1664-L1675)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核实际装配、主要事件分流、计时与攻击筛选、装填和两类入场及移除。未展开继承的睡眠、冻结、击退通用模板及动画资源内部时长。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/boss-minions-index|首领随从状态图]]。
