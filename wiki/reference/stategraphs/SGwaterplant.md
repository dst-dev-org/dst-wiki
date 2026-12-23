---
title: "海草状态图（SGwaterplant）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查海草的开合、种壳出手、喷粉与退场掉落在哪一帧，以及受击和休眠的打断。"
aliases: ["SGwaterplant", "海草状态图", "海草开花收苞", "海草喷粉帧", "海草死亡掉落帧"]
tags: [mechanism, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/waterplant.lua, stategraphs/SGwaterplant.lua, stategraphs/commonstates.lua, components/combat.lua, components/health.lua, components/timer.lua, components/lootdropper.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 海草状态图（SGwaterplant）

## 快速判断

[[reference/prefabs/waterplant|海草]]主模拟实装 `SGwaterplant`，初态 `idle`，实体阶段默认 2。图负责收苞、开花、出手、喷粉与死亡表现，主体会把动画同时送到联网底座。 [图接线](../../../raw/current/scripts/prefabs/waterplant.lua#L500-L510) · [动画转发](../../../raw/current/scripts/prefabs/waterplant.lua#L68-L76) · [图定义](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L447-L449)

## 开花、收苞与出手

| 状态／入口 | 实际时点与门禁 |
|---|---|
| `newcombattarget` → `switch_to_flower` | 活着、阶段 2 且未忙碌才立即切开花。第 9 帧写阶段 3，第 13 帧撤 `noelectrocute`。失敌回调可请求收苞，条件是活着、阶段 3 且未冻结。`switch_to_bud` 第 6 帧写阶段 2，第 10 帧撤 `noelectrocute`。 [开花门](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L16-L22) · [开合时间线](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L163-L211) · [失敌](../../../raw/current/scripts/prefabs/waterplant.lua#L296-L301) |
| `doattack` → `attack` | 图用共用攻击事件，活体未忙碌才接，普通受击态有非电击例外。入态 `StartAttack`，第 10 帧无参 `DoAttack()`，执行时读取当前 Combat 目标和武器，仍过命中门。动画播完回空闲。 [图接入](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L40-L46) · [共用事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [攻击时间线](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L139-L161) · [取目标和武器](../../../raw/current/scripts/components/combat.lua#L1120-L1153) |
| `barnacle_grown` | 活着且未忙碌才播底座长藤壶动画，进态会排 12 帧后回空闲。藤壶数和图层在宿主回调已更新，动画能否播放不决定产量。 [接收门](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L33-L38) · [底座动画](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L84-L95) · [长成回调](../../../raw/current/scripts/prefabs/waterplant.lua#L151-L163) |

- 活体受击先尝试电击。普通受击在既不忙碌也不攻击时可切，带 `caninterrupt` 或 `frozen` 标签也可例外。`hit` 播完，若阶段仍为 2 且有目标则再开花，其余回空闲。 [受击分流](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L5-L15) · [受击收尾](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L213-L231)
- 睡眠前摇按图级标志转入持续睡眠或醒来。没有睡眠交接标志而提前离态时会调用 `WakeUp`。醒来播完重查睡眠标志、阶段和当前目标，决定再入睡、开花、收苞或待机。冻结记录当时有无目标，解冻的状态分流也读当前目标和阶段。 [睡眠和醒来](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L234-L321) · [冻结记录](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L342-L376) · [解冻分流](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L52-L61)

## 喷粉与死亡

- `spray_cloud` 到达时查睡眠组件、活体、`busy` 与 `spraying`。喷粉许可 `_can_cloud` 由行为树消费，图入口自身没有复查。入 `cloud` 若原本开花就暂收为阶段 2，第 15 帧才调用 `SpawnCloud`；提前离态可错过发粉。离态时，入态前开花且当前仍是阶段 2 才复开。生成函数另清资格并尝试启动恢复定时，已有同名定时器会让该次启动跳过。 [事件](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L24-L31) · [喷粉态](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L413-L443) · [资格与启动](../../../raw/current/scripts/prefabs/waterplant.lua#L303-L313) · [已存在的定时器](../../../raw/current/scripts/components/timer.lua#L36-L49)
- `death` 入态先保证开花，再播死亡。第 17 帧把当前掉落表交给 `DropLoot`，此刻若已燃烧并进入通用烧灼掉落分支，抽到的种壳可变成灰。`animover` 再读取剩余藤壶数、此刻是否燃烧，逐枚放普通或熟藤壶，再放海芽插穗并换成水草岩。生命组件的 `nofadeout` 配置让常规死亡由主体逻辑清理，烧尽直接移除是另一条链。 [死亡时点](../../../raw/current/scripts/stategraphs/SGwaterplant.lua#L97-L137) · [烧灼掉落](../../../raw/current/scripts/components/lootdropper.lua#L414-L445) · [主体标签](../../../raw/current/scripts/prefabs/waterplant.lua#L381-L385) · [生命装配](../../../raw/current/scripts/prefabs/waterplant.lua#L456-L461) · [淡出门](../../../raw/current/scripts/components/health.lua#L556-L559) · [主体变岩](../../../raw/current/scripts/prefabs/waterplant.lua#L128-L134) · [烧尽](../../../raw/current/scripts/prefabs/waterplant.lua#L248-L259)

## 验证记录

- Steam build 26474873 静态核对形态转换、两种战斗入口、喷粉和两段死亡掉落。未运行游戏或测事件竞争下的实机帧。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
