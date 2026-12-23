---
title: "天体英雄第一阶段与天体仇灵状态图（SGalterguardian_phase1）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "普通首阶段和天体仇灵共享翻滚、震地、护盾执行。普通死亡按计时换相，仇灵在最低生命时崩解并按捕获结果走结算或重组。"
aliases: ["SGalterguardian_phase1", "天体英雄一阶段状态图", "天体英雄翻滚", "天体英雄护盾", "天体仇灵崩解帧", "天体仇灵捕获窗口"]
tags: [state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGalterguardian_phase1.lua", "prefabs/alterguardian_phase1.lua", "prefabs/moon_device.lua", "stategraphs/commonstates.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第一阶段与天体仇灵状态图（SGalterguardian_phase1）

## 快速判断

- [[reference/prefabs/alterguardian_phase1|普通一阶段和天体仇灵]]在同一个共厂装入 `SGalterguardian_phase1`，分别由 `prespawn_idle` 和 `spawn_lunar` 入场。战斗请求由[[reference/mechanisms/ai/alterguardian_phase1brain|第一阶段行为树]]及战斗组件驱动，护盾和攻击时间轴由 SG 执行。[共厂](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L414-L433) [普通入口](../../../raw/current/scripts/prefabs/moon_device.lua#L311-L318) [裂隙出场态](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L966-L1016)
- `doattack` 只在生命高于最低值，且未标 `busy` 或带 `hit` 时执行。普通行走态也可走此门禁。选招读取当时的 `combat.target`，之后再按各招式的规则检查范围及目标。[事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L89-L122) [行走态装配](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L1027-L1052) [走路状态属性](../../../raw/current/scripts/stategraphs/commonstates.lua#L678-L735)

## 关键流程

| 入口／条件 | 当前步骤与结果 | 后续／中断／清理及证据 |
|---|---|---|
| 普通 `prespawn_idle` 或仇灵 `spawn_lunar` | 普通坠落等待时无敌、关闭乐章，没有 `gotospawn` 计时器便起 6 秒计时。计时器到点推 `startspawnanim`，转 `spawn`。仇灵出场时开启无敌和镜头关注，第 6 帧通知场内瓦格斯塔夫，第 10 帧播冲击效果并安排附近玩家发言。 | 普通等待退出恢复无敌开关与乐章，仇灵出场退出取消无敌和镜头关注。[普通等待与起身](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L242-L295) [计时器](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L359-L367) [仇灵出场](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L966-L1016) |
| `doattack` 选震地 | `roll_cooldown` 存在、当前战斗目标不存在／无效，或到目标的**距离平方**严格小于 `ALTERGUARDIAN_PHASE1_AOERANGE / 2` 时，走 `tantrum_pre → tantrum`。默认比较值为 2。从新抽取的次数走完整套时有 3–5 轮循环，每轮第 8 帧按范围筛目标并调用战斗组件。 | 每轮第 8 帧扣剩余次数，动画结束时次数用完则转 `tantrum_pst`，该态第 8 帧还会再判一次范围伤害。[选招](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L5-L17) [调值](../../../raw/current/scripts/tuning.lua#L6175-L6180) [范围判断](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L152-L175) [震地循环](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L539-L599) [收尾震地](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L602-L627) |
| `doattack` 选翻滚 | 其余情况走 `roll_start → roll`。`roll` 更新按前方偏置点筛伤害对象，单轮按实体去重。发现符合判定且带 `player` 标签的对象时先置 `hitplayer`，再调用 `DoAttack`。 | 每轮超时后只在未置 `hitplayer` 且剩余次数大于零时重新定向续滚，否则进入 `roll_stop`。`roll` 的退出清理会关滚动碰撞、恢复地速倍率、清速度覆盖，`roll_stop` 进态又开碰撞、以速度 10 续滚并用新的命中表判伤。收尾第 18 帧另判一次范围伤害，第 22 帧降速至 3 并清命中表，结束逐次滚撞判伤。第 35 帧停止并关闭滚动碰撞，提前离态也会清理。[前摇与循环](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L325-L449) [按轮判定](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L177-L211) [收尾续滚与清理](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L451-L536) |
| `entershield` 或 `attacked` | `entershield` 在仍高于最低生命时走 `shield_pre → shield`。实际进入 `shield` 后设吸收 0.8，无召唤冷却时召唤。护盾中受击走 `shield_hit`，再回护盾环。 | 退出护盾态将吸收清零，`exitshield` 在存活时转 `shield_end`。仇灵共用此接线。[事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L124-L149) [护盾状态](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L645-L749) [吸收和召唤](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L292-L306) [调值](../../../raw/current/scripts/tuning.lua#L6182-L6183) |
| 普通 `death` | 进态停音乐、移除碰撞，第 26 帧检查 `_loot_dropped` 后掉落。 | 进态起 7 秒后发 `phasetransition`，Prefab 取坐标、朝向和旧目标，再移除当前宿主并生成二阶段。[时间轴](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L751-L791) [换相回调](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L164-L177) |
| 仇灵 `minhealth` | 最低门槛为正且 SG 未标死才进 `death_lunar`，立即父挂虚影。崩解第 38 帧分离并恢复点击，第 42 帧启用捕获。`death_lunar_loop` 第 1 帧通知竞技场。 | 捕获改入 `captured`，禁存档、掉落并淡出。超时将虚影重新父挂，转 `regenerate_lunar` 后复活并清虚影。读档可从最低生命直接重建等待态并重新计时，捕获与清理细节见[[reference/prefabs/alterguardian-rift-gestalt|纯粹虚影]]。[崩解](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L793-L850) [等待、重组、捕获](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L853-L963) [读取及移除](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L596-L613) |

## 验证记录

- Steam build 26474873 静态核对两种宿主、共享招式入口、普通换相和仇灵捕获择路。滚动碰撞破坏对象与镜头细节仅作入口定位，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
