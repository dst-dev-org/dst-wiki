---
title: "入侵型虚影状态图（SGlunarthrall_plant_gestalt）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查入侵型虚影出场、捕获开关、寄生第 25 帧和备用机体第 19 帧，并辨别共享图的遗骸附身。"
aliases: ["SGlunarthrall_plant_gestalt", "入侵型虚影状态图", "入侵型虚影附身帧", "入侵型虚影捕获时机"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunarthrall_plant_gestalt.lua", "prefabs/corpse_gestalt.lua", "stategraphs/SGlunarthrall_plant_gestalt.lua", "stategraphs/commonstates.lua", "brains/corpse_gestalt_brain.lua", "components/lunarthrall_plantspawner.lua", "components/gestaltcapturable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 入侵型虚影状态图（SGlunarthrall_plant_gestalt）

## 快速判断

[[reference/prefabs/lunarthrall-plant|入侵型虚影]]实际装配 `SGlunarthrall_plant_gestalt`，图内名 `lunarthrall_plant_gestalt`，初态 `idle`，缓冲动作表空。普通寄生由[[reference/mechanisms/ai/lunarthrall_plant_gestalt_brain|找宿主行为树]]靠近后直进 `infest`。另一个实体 `corpse_gestalt` 共用此图，自己的行为树会进 `infest_corpse`。 [植物路装配](../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L85-L92) · [遗骸路装配](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L127-L128) · [动作表](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L23-L35) · [图定义](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L234) · [遗骸路入口](../../../raw/current/scripts/brains/corpse_gestalt_brain.lua#L24-L34)

## 出场、行进与捕获

- 裂隙的 `Spawn` 进入 `spawn`，当场停步、以覆盖速度 4 冲出并关捕获。离态重新开捕获、撤覆盖速度并停物理。屏外造虚影的路径省略 `Spawn`，由初态启动。走路入口开声音，走路循环第 0 帧在未设 `_notrail` 时造[[reference/prefabs/gestalt_trail|虚影拖尾]]。首次成为捕获机目标会发事件，移动中才切 `walk_stop`。组件开关控制标签，瞄准事件本身只负责停止移动中的图状态。 [裂隙与屏外入口](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L284-L316) · [出场状态](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L53-L72) · [步态和拖尾](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L205-L223) · [瞄准事件](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L25-L35) · [组件标签与首次瞄准](../../../raw/current/scripts/components/gestaltcapturable.lua#L1-L4) [事件](../../../raw/current/scripts/components/gestaltcapturable.lua#L67-L79)

## 造亮茄与其他附身分支

- `infest` 入态停步，播附身动画，并缓存实体追踪中的遗骸（有组件时）。无缓存遗骸即把虚影设为不持久化，捕获开关仍沿用入态前的值。第 25 帧关捕获并设不持久化，若实时的 `plant_target` 仍有效，直接交给调度器 `SpawnPlant`；这里不复查该植株占用，`SpawnPlant` 也无占用门。同一状态的遗骸后备仅在没有有效植株目标且缓存遗骸有效时走，帧 30 也只对仍有效的缓存遗骸提前移除。普通植物路等 `animover` 移除，即使第 25 帧没生成本体也一样。 [入态和两阶段](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L74-L119) · [造亮茄](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L319-L323)
- `corpse_gestalt` 通常进 `infest_corpse`，按遗骸战斗特效尺寸决定是否播放小体型动画。第 19 帧先关捕获并设不持久化，再检查目标。若另行预置且当时有效的 `plant_target` 存在，优先造亮茄；通常遗骸工厂只登记遗骸，因此缓存遗骸仍有效时才尝试 `StartLunarRiftMutation`，播完移除。装在同图的备用机体附身是第三种状态 `possess_chassis`。非忙时才接受主动附机事件，第 19 帧向入态缓存机体调用 `TryToSpawnPossessedBody`，成功才把自己设为不持久化；动画完成按持久化字段回待机或移除。独立月灵、附尸虚影均有各自调用链。 [遗骸工厂设目标](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L47-L62) · [遗骸附身](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L121-L164) · [备用机体的帧设定](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L225-L230) · [共用附机执行](../../../raw/current/scripts/stategraphs/commonstates.lua#L2958-L3009)

## 验证记录

Steam 26474873 静态回源。此处只核共享图的植物、遗骸和备用机体派发。致命亮茄的战斗见[[reference/stategraphs/SGlunarthrall_plant|本体与藤蔓状态图]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/lunar-creatures-index|月灵与裂隙生物状态图]]。
