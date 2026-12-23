---
title: 裸鼹蝠状态图（SGmolebat）
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查裸鼹蝠出手、进食、召盟友、坠地恢复及挖丘和清理的执行帧。
aliases: [SGmolebat, 裸鼹蝠状态图, 裸鼹蝠召唤帧, 裸鼹蝠攻击帧]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/molebat.lua, prefabs/cavelightmoon.lua, prefabs/molebathill.lua, stategraphs/SGmolebat.lua, stategraphs/commonstates.lua, components/combat.lua, components/timer.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 裸鼹蝠状态图（SGmolebat）

## 快速判断

- [[reference/prefabs/molebat|裸鼹蝠]]主模拟装 `SGmolebat`。内部名 `molebat`，初态 `init`，初始化后进 `idle`。吃食、筑丘、到丘打盹和清丘由[[reference/mechanisms/ai/molebatbrain|行为树]]提供动作，本图负责执行其中的帧或动画事件。[安装](../../../raw/current/scripts/prefabs/molebat.lua#L282-L291) [动作接线](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L3-L9) [初始化](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L387-L397)

## 关键流程

| 情况 | 执行时点及中断 |
|---|---|
| 普通攻击与吃食 | 攻击进共用 `attack` 时 `StartAttack()`，第 10 帧的无参 `DoAttack()` 读取当时 `combat.target`。`EAT` 切 `eat_start`，第 4 帧尝试执行缓冲动作，实际食用仍由 `ACTIONS.EAT` 和 `eater` 判定。两种动画结束后各自回空闲。[共用攻击](../../../raw/current/scripts/stategraphs/commonstates.lua#L1421-L1443) [出手](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L352-L362) [当时目标](../../../raw/current/scripts/components/combat.lua#L1120-L1132) [进食态](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L203-L230) [吃动作](../../../raw/current/scripts/actions.lua#L799-L810) |
| 召唤与落地 | 宿主收到 `summon` 便清资格并尝试开始冷却，已存在的同名计时会保留。状态事件另要求活着，且不能同时忙碌并带电击或击退标签。进 `summon_ally` 后第 55 帧才尝试生成，该帧走落点检查。新个体 `fall` 入态停用物理、关阴影，并带 `noattack`、`noelectrocute`、`noknockback`。第 38 帧恢复物理、阴影并去三个标签。提前退出只在离态处恢复尚被禁用的物理，那里没有另开阴影。[事件冷却](../../../raw/current/scripts/prefabs/molebat.lua#L174-L177) [同名计时](../../../raw/current/scripts/components/timer.lua#L36-L49) [召唤切态门禁](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L24-L30) [召唤帧](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L129-L160) [生成检查](../../../raw/current/scripts/prefabs/molebat.lua#L39-L67) [坠地](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L163-L200) |
| 建丘与打盹 | `MAKEMOLEHILL` 入态排 32 帧超时，第 22 帧尝试执行动作。动作在裸鼹蝠实际位置建丘并领养，离态清缓冲。`TRAVEL` 对应 `startnap`，动画结束时才尝试动作，由目标丘的回调叫 `Nap()`，离态也清缓冲。[建丘帧](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L233-L261) [建丘结果](../../../raw/current/scripts/actions.lua#L3741-L3756) [睡前态](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L85-L106) [行程动作](../../../raw/current/scripts/actions.lua#L3719-L3724) [丘回调](../../../raw/current/scripts/prefabs/molebathill.lua#L69-L73) |
| 清丘与死亡 | `BREAK` 进入 `break_molehill`。到第 12 帧立即清住客的待清标志；当时缓冲目标仍有效才向它发 `suckedup`。丘收到后停止存档、关闭点击和挖掘，吸入动画完删除。裸鼹蝠的普通死亡使用共用 `death`，入态去碰撞并调用 `DropDeathLoot()`，成尸由共用回调处理。[清丘态](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L263-L298) [丘端](../../../raw/current/scripts/prefabs/molebathill.lua#L48-L56) [死亡装配](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L365-L395) [共用死亡态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471) |

## 验证记录

- 源码审阅：Steam build 26474873 的动作入口、结算帧与离态，及关键动作消费者。
- 未覆盖：通用电击、冻结或成尸的完整交互，以及动画资源时长。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
