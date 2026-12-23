---
title: "破碎蜘蛛洞（moonspiderden）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "破碎蜘蛛洞在月岛生成，也可由符合条件的蜘蛛女王尸体变异生成。挖掘会压低外观和巢容量，未挖尽时会回长，挖尽后掉落并移除。"
aliases: ["moonspiderden", "破碎蜘蛛洞", "月岛蜘蛛巢", "破碎蜘蛛洞怎么挖", "破碎蜘蛛洞回长"]
tags: [prefab, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonspiderden.lua", "prefabs/corpses_defs.lua", "prefabs/corpses.lua", "prefabs/spider_whistle.lua", "components/childspawner.lua", "components/lootdropper.lua", "componentutil.lua", "entityscript.lua", "mainfunctions.lua", "map/rooms/forest/terrain_moonisland.lua", "stategraphs/commonstates.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 破碎蜘蛛洞（moonspiderden）

## 快速判断

- 月岛上的破碎蜘蛛洞用 `MINE` 挖。未挖尽的巢会随时间回长，挖尽会掉石头、月亮碎片、蜘蛛丝和月岩，并移除原巢。[动作和工作量](../../../raw/current/scripts/prefabs/moonspiderden.lua#L395-L401) [回长](../../../raw/current/scripts/prefabs/moonspiderden.lua#L84-L107) [产物](../../../raw/current/scripts/prefabs/moonspiderden.lua#L25-L34) [移除](../../../raw/current/scripts/prefabs/moonspiderden.lua#L214-L230)

## 注册与生成

`moonspiderden` 的简中名为「破碎蜘蛛洞」，月岛的地面房间配表直接包含此注册。[[reference/prefabs/spiderqueen#死亡留尸与月亮变异|蜘蛛女王尸体]]的裂隙前变异也将它用作生成目标。该路线有独立的世界设置键 `SPAWN_MUTATED_SPIDERQUEEN`。仍可留存的尸体启动复苏时，若实体休眠，直接在原位置生成巢并移除尸体，跳过巢的变异入场回调。若实体此时处于唤醒状态，则进入状态图。变异状态持续到生成时点时，状态图生成巢并调用巢的入场回调。[注册](../../../raw/current/scripts/prefabs/moonspiderden.lua#L451) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348475-L348477) [月岛房间](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L31-L38) [女王尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L493-L510) [装配门禁](../../../raw/current/scripts/prefabs/corpses.lua#L687-L691) [变异检查](../../../raw/current/scripts/componentutil.lua#L1505-L1522) [变异分流](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279) [直接替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448) [状态图生成](../../../raw/current/scripts/stategraphs/commonstates.lua#L2662-L2685)

## 采掘分档与回长

- 默认有 8 点采掘工作量。剩余不超过 2 点为小档，大于 2 至 4 点为中档，大于 4 点为大档。三档的普通巢容量依次为 2、3、4，蛛网激活时放出的调查者上限依次为 1、2、2。三档的紧急出巢上限均为 0。外观随剩余工作变化，只有恰好回长一档时才沿用重设的巢内数量，回长跳档会保留原巢内数量。[分档与调整](../../../raw/current/scripts/prefabs/moonspiderden.lua#L40-L78) [默认档位](../../../raw/current/scripts/tuning.lua#L3894-L3903) [调查者放出](../../../raw/current/scripts/prefabs/moonspiderden.lua#L162-L176) [蛛网激活监听](../../../raw/current/scripts/prefabs/moonspiderden.lua#L423)
- 未挖尽会安排回长。在唤醒状态每 120 秒补回 1 点，补满即停。进入休眠时暂停逐次任务，醒来时按经过时间除以 120 秒再四舍五入补点，补点不超过上限。存档和读档也按该规则合并经过时间。[唤醒时的回长](../../../raw/current/scripts/prefabs/moonspiderden.lua#L84-L107) [休眠与存读档](../../../raw/current/scripts/prefabs/moonspiderden.lua#L232-L301) [回长基准](../../../raw/current/scripts/tuning.lua#L3894-L3903)
- 敲击后仍保有工作量时，回调会尝试让巢内蜘蛛出来应战。挖尽时先结算掉落、再移除巢，后续若尝试放出蜘蛛，已无法通过巢实体有效性检查。固定掉 1 石头、1 月亮碎片、1 蜘蛛丝及 1 月岩。额外蜘蛛丝和月岩各有 50% 基础概率，蜘蛛腺为 25%，后者的道具用法见[[reference/prefabs/spider-remedies|蜘蛛腺与治疗]]。[受击分支](../../../raw/current/scripts/prefabs/moonspiderden.lua#L214-L230) [放出许可](../../../raw/current/scripts/components/childspawner.lua#L721-L737) [实体移除](../../../raw/current/scripts/entityscript.lua#L1800-L1809) [掉落表](../../../raw/current/scripts/prefabs/moonspiderden.lua#L25-L34) [几率结算](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)

## 放出蜘蛛

居民是 `spider_moon`「破碎蜘蛛」。蛛网激活时尝试放出调查者，实际目标数量取本档调查上限与巢内数量的较小值，再扣已在外的调查者。白天分支用 `iscaveday` 停止定时出巢，仍可经独立条件触发调查或[[reference/prefabs/spider-items|蜘蛛口哨]]。世界设置关闭破碎蜘蛛洞出怪时，普通出巢和补员计时被关闭，构造时从空巢开始，紧急出巢许可亦关闭。[居民与设置](../../../raw/current/scripts/prefabs/moonspiderden.lua#L403-L418) [居民译名](../../../raw/current/scripts/languages/chinese_s.po#L352685-L352687) [调查数量](../../../raw/current/scripts/prefabs/moonspiderden.lua#L158-L176) [定时出巢](../../../raw/current/scripts/prefabs/moonspiderden.lua#L335-L358) [召集回调](../../../raw/current/scripts/prefabs/moonspiderden.lua#L179-L189) [口哨条件](../../../raw/current/scripts/prefabs/spider_whistle.lua#L23-L32)

## 验证记录

- 已按 Steam build 26474873 核对注册、实显、两条生成路径、采掘档位、回长、放出条件和最终掉落。
- 未逐项核验居民出巢后的仇恨与回巢。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
