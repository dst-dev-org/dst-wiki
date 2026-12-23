---
title: "地热螨状态图（SGcaveventmite）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查地热螨扑咬、吹气、缩壳与死亡时的生效帧和瘴气触发。"
aliases: [SGcaveventmite, 地热螨状态图, 地热螨吹气帧, 地热螨瘴气, 地热螨出壳]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/cave_vent_mite.lua, stategraphs/SGcaveventmite.lua, components/combat.lua, tuning.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 地热螨状态图（SGcaveventmite）

## 快速判断

[[reference/prefabs/cave_vent_mite|地热螨]]用 `SGcaveventmite`，图内名 `caveventmite`，初态 `idle`。生成器另发 `spawn`，该状态第 25 帧撤 `noattack`，最终播完回空闲。缩壳由[[reference/mechanisms/ai/caveventmitebrain|行为树]]的节点发事件驱动。[驱动](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L176-L187)、[图定义](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L572)、[事件](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L118-L134)、[出场帧](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L525-L547)

## 咬击、喷气和死亡

- `doattack` 只在存活且非忙碌时接收。第一次或距上次写 `blowtime` 至少 8 秒时进 `blow_attack`，否则入咬击并缓存事件目标。咬击第 20 帧启热风并尝试命中，缓存为空时才读当时战斗目标。第 27 帧停热风。[分派](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L94-L102)、[咬击帧](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L294-L321)、[空目标回退](../../../raw/current/scripts/components/combat.lua#L1120-L1132)、[冷却](../../../raw/current/scripts/tuning.lua#L9025)
- `blow_attack` 到第 29 帧才写 `blowtime`、尝试生瘴气并开热风。此前中断不会写这次冷却。第 49 帧加 `caninterrupt`，70 帧关热风。死亡入态先掉战利品，第 1 帧尝试生瘴气并开热风，第 24 帧关热风。造瘴气只查自身是否有平面组件，以及 2 内是否已有可见的 `miasma_cloud`。[喷气](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L325-L355)、[死亡](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L139-L158)、[生雾检查](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L57-L67)、[可见筛选](../../../raw/current/scripts/simutil.lua#L31-L42)
- `blowing` 标志开启时，每次更新对半径参数 4 内通过标签过滤的有效未死对象做热处理。基率按环境和自身冷冻累积取 5、25 或 40，另乘湿度和目标距离因子。过程可解冻、减少寒冷、延长满足条件的燃烧并调整温度。[标签和基率](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L9-L24)、[热风执行](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L26-L54)、[暖风常量](../../../raw/current/scripts/tuning.lua#L9026-L9033)

## 缩壳、出壳与进食

- 进壳前摇第 22 帧才开防护并切障碍物理。前摇、壳内静候、喷气和壳内受击状态均在离态时撤壳并恢复角色物理，进入后续状态才装该状态需要的配置。壳内喷气入态尝试造瘴气并加热，第 44 帧停热风，第 77 帧撤 `vent`。受击会先判电击，带 `shield` 且未出壳时只有不带 `vent` 才切壳内受击。[受击](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L79-L93)、[前摇到通风](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L383-L467)、[壳内受击](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L470-L489)、[物理和壳](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L38-L87)
- 出壳入态重新开壳。第 17 帧撤壳、恢复角色物理、清 `shield` 与 `noelectrocute`，然后把缩壳冷却设为 30 至不足 50 秒。出壳状态无离态清理，第 17 帧前被死亡打断时，死亡入态仍用带壳的掉落表。`EAT` 与 `GOHOME` 均映射进食前摇，播完才提交缓冲动作。实际成功或状态被标为强制时进入进食循环，否则回空闲。[出壳全态](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L492-L522)、[切换掉落表](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L59-L87)、[死亡落物](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L140-L150)、[缩壳冷却](../../../raw/current/scripts/tuning.lua#L9036-L9037)、[动作映射](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L3-L7)、[提交](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L230-L252)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
