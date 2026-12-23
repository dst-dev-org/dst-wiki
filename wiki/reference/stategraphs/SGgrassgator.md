---
title: "草鳄鱼状态图（SGgrassgator）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查草鳄鱼从树上落下、潜水搜浅水点、攻击和抖落树枝的帧与条件。"
aliases: [SGgrassgator, 草鳄鱼状态图, 草鳄鱼落水, 草鳄鱼出水, 草鳄鱼抖树枝]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/grassgator.lua, prefabs/watertree_pillar.lua, stategraphs/SGgrassgator.lua, stategraphs/commonstates.lua, components/combat.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 草鳄鱼状态图（SGgrassgator）

## 快速判断

[[reference/prefabs/grassgator|草鳄鱼]]挂 `SGgrassgator`，图内名 `grassgator`，通常由 `init` 进 `idle`。树上放出的 `startfalling` 和深水检查的 `diveandrelocate` 是不同入口。[挂载](../../../raw/current/scripts/prefabs/grassgator.lua#L222-L239)、[图定义](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L602-L613)、[入态事件](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L48-L68)

## 出生落下和下潜换点

| 环节 | 门禁与结算 |
|---|---|
| 树上落下 | 大树干把子代传到高 35 后发 `startfalling`。`fall_pre` 隐藏约 2 秒，离态复显。`fall` 生成地面预警影，高度至 0.1 或以下时传至平面，用当时两栖组件的 `in_water` 选水中或陆地收尾。任意离开 `fall` 都将高度归零并移除预警影。[树干回调](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L88-L99)、[下降与清理](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L242-L296)、[水陆收尾](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L300-L340) |
| 下潜 | 本体只在非可视地面、自身有效、睡眠组件未睡着、图未在下潜且当前瓦片并非 `SHALLOW` 时推事件。图还拦死亡及 `busy` 或 `attack`。入 `dive` 后，第 21 帧加 `noelectrocute`，第 28 帧加 `noattack` 和 `nointerrupt`，第 31 帧加 `invisible`，播完转 `dive_loop`。[本体深度检查](../../../raw/current/scripts/prefabs/grassgator.lua#L86-L112)、[进潜水](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L64-L68)、[潜水帧](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L344-L384) |
| 换点和出水 | `dive_loop` 隐藏实体，2 秒加零到不足 2 秒后允许找点。首次用半径 15 加零到不足 5，随后每次尝试加 8，围绕朝向反向扇搜。候选要求非可视地面且深度查表不深过 `SHALLOW`。找不到便继续扩大，找到才将位置移到目标点进入 `surface`。离开 `dive_loop` 恢复显示，出水态的 `invisible`、`noattack/nointerrupt`、`noelectrocute` 则分在第 5、7、9 帧清除，动画结束回空闲。[潜水搜索与复显](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L388-L432)、[候选过滤](../../../raw/current/scripts/prefabs/grassgator.lua#L115-L140)、[深度表](../../../raw/current/scripts/tuning.lua#L4617-L4622)、[出水帧](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L435-L464) |

## 攻击、抖落和死亡

- `doattack` 要求存活且无 `nointerrupt` 或 `electrocute`。入态开始攻击并播前摇，第 15 帧无参 `DoAttack()` 读取当前战斗目标，动画队列结束再回空闲。[事件](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L32-L36)、[攻击帧](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L161-L181)、[当前目标](../../../raw/current/scripts/components/combat.lua#L1120-L1132)
- 计时所置 `shed_ready` 由 `idle` 超时消费。单独的 `shed` 事件才查半径 30 内带 `cattoy`、且注册为 `twigs` 的对象少于 3，并拦死亡、忙碌和攻击。两路进入同一状态，第 8 帧清就绪、重排计时并掉一根树枝。[两入口](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L21-L21)、[事件门禁](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L50-L61)、[空闲消费](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L77-L92)、[就绪设置](../../../raw/current/scripts/prefabs/grassgator.lua#L55-L59)、[第 8 帧](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L210-L238)
- 死亡入态在水中追加 `death_idle` 动画，停步后调用 `DropDeathLoot` 并卸碰撞。可留尸时掉落先储存，公共动画回调在完成且仍标为留尸时转 `corpse`。[死亡状态](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L186-L205)、[掉出或储存](../../../raw/current/scripts/entityscript.lua#L2189-L2199)、[尸体分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
