---
title: "蛛网岩的巢穴与裸岩（spiderhole、spiderhole_rock）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "活蛛网岩有巢居蜘蛛，踩网、采掘及口哨分别走放出流程。活巢采尽换成同显示名的裸岩，裸岩再挖尽才结算石头、蜘蛛丝与化石等奖励。"
aliases: ["spiderhole", "spiderhole_rock", "蛛网岩", "蛛网岩裸岩", "洞穴蛛网岩", "蛛网岩挖掘", "蛛网岩蜘蛛口哨", "蛛网岩化石"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spiderhole.lua", "prefabs/spider_whistle.lua", "components/childspawner.lua", "components/workable.lua", "components/lootdropper.lua", "components/spooked.lua", "map/rooms/cave/spillagmites.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛛网岩的巢穴与裸岩（spiderhole、spiderhole_rock）

## 快速判断

- 洞穴里的活蛛网岩带地面蛛网并养蜘蛛，采完转成裸岩。两态实显都叫「蛛网岩」。裸岩共享掉落表含化石碎片，口哨的巢穴放出流程发生在活态。[活巢构造](../../../raw/current/scripts/prefabs/spiderhole.lua#L207-L249) [阶段替换](../../../raw/current/scripts/prefabs/spiderhole.lua#L77-L87) [裸岩](../../../raw/current/scripts/prefabs/spiderhole.lua#L254-L278) [口哨门禁](../../../raw/current/scripts/prefabs/spider_whistle.lua#L23-L32)

## 蛛网岩裸岩

`spiderhole_rock` 为裸岩形态，没有独立的 `STRINGS.NAMES.SPIDERHOLE_ROCK` 简中条目。工厂在公共段显式设置 `SetPrefabNameOverride("spiderhole")`，显示时读取 `NAMES.SPIDERHOLE`，实显仍为「蛛网岩」。它沿用共同物理和外观厂，以 `med` 起始。主模拟挂 4 点 `MINE`，余量不高于 2 点切 `low`。裸岩没有活巢才加的 `spiderden` 标签、蜘蛛库存与生成组件。[注册](../../../raw/current/scripts/prefabs/spiderhole.lua#L278) [覆盖赋值](../../../raw/current/scripts/prefabs/spiderhole.lua#L254-L270) [名称消费](../../../raw/current/scripts/entityscript.lua#L687-L692) [实显条目](../../../raw/current/scripts/languages/chinese_s.po#L352655-L352657) [共用工厂](../../../raw/current/scripts/prefabs/spiderhole.lua#L137-L177) [采掘配置](../../../raw/current/scripts/tuning.lua#L859-L860) [损伤回调](../../../raw/current/scripts/prefabs/spiderhole.lua#L57-L75)

- 挖尽时先生成碎岩效果，掉物后删实体。固定掉石头 2、蜘蛛丝 1、化石碎片 1。额外化石碎片与蜘蛛丝各有 0.5 基础概率，蜘蛛腺体有 0.25，受掉落运气修正。工作量采用默认不存档的组件配置，读档时工厂重新置为起始工作量。[矿表](../../../raw/current/scripts/prefabs/spiderhole.lua#L27-L36) [采尽回调](../../../raw/current/scripts/prefabs/spiderhole.lua#L57-L75) [共享掉表](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [工作组件默认](../../../raw/current/scripts/components/workable.lua#L27-L35) [工作量存读](../../../raw/current/scripts/components/workable.lua#L106-L119)
- 有 `spooked` 的工作者在未完成且动画换档时可累加低档惊吓值。触发特效还要通过组件的惊吓判断。裸岩挖尽直接结算，不进入该换档分支。活巢挖尽用独立的高档尝试。表现见 [[reference/prefabs/spooked_spider_rock_fx|蛛网岩惊吓效果]]。[工作分支](../../../raw/current/scripts/prefabs/spiderhole.lua#L57-L87) [惊吓组件](../../../raw/current/scripts/components/spooked.lua#L102-L117) [累积倍率](../../../raw/current/scripts/tuning.lua#L9070-L9071)

## 活蛛网岩

`spiderhole` 是洞穴房间可布置的活态，简中为「蛛网岩」。公共端建半径 5 的地面蛛网和 `spiderden` 标签。主模拟挂 `childspawner`，默认普通池容量随机 2–3，主产洞穴蜘蛛 `spider_hider`，可按调值抽 `spider_spitter`。它以 2 点 `MINE` 接工作回调，每次尝试对工作者释放巢内子体；采尽在自身位置换成新的裸岩，之后移除原巢。[活态注册](../../../raw/current/scripts/prefabs/spiderhole.lua#L277) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352655-L352657) [房间](../../../raw/current/scripts/map/rooms/cave/spillagmites.lua#L13-L25) [蛛网与标签](../../../raw/current/scripts/prefabs/spiderhole.lua#L137-L164) [工作与巢池](../../../raw/current/scripts/prefabs/spiderhole.lua#L207-L249) [巢池默认](../../../raw/current/scripts/tuning.lua#L6139-L6144) [工作与采尽](../../../raw/current/scripts/prefabs/spiderhole.lua#L77-L87) [工作时放出](../../../raw/current/scripts/prefabs/spiderhole.lua#L121-L125)

| 互动 | 实际效果 |
|---|---|
| 蛛网激活 | 活巢查在巢数量，以至多 2 减去已有的外出调查者来尝试放出。事件有目标时才记录其位置供调查，实际放出仍看组件门禁。[调查回调](../../../raw/current/scripts/prefabs/spiderhole.lua#L89-L107) [生成门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L633) |
| 蜘蛛口哨 | [[reference/prefabs/spider-items|口哨]]先查巢标签、在巢数和实例方法。活巢执行成功放出后给实际放出的子体挂召唤增益。裸岩的共厂虽赋同名方法，但不符合口哨的巢标签与组件要求。[入口](../../../raw/current/scripts/prefabs/spider_whistle.lua#L23-L32) [增益](../../../raw/current/scripts/prefabs/spiderhole.lua#L109-L119) [共厂方法](../../../raw/current/scripts/prefabs/spiderhole.lua#L161-L177) [两形态接线](../../../raw/current/scripts/prefabs/spiderhole.lua#L207-L249) |
| 地震 | 活巢给已在外的子体写地震标志并叫醒睡眠组件，结束时清标；这两个回调不直接放出在巢蜘蛛。[地震回调](../../../raw/current/scripts/prefabs/spiderhole.lua#L38-L55) [事件监听](../../../raw/current/scripts/prefabs/spiderhole.lua#L242-L244) |

## 验证记录

- Steam build 26474873 源码核对两个注册、裸岩覆盖名称、采掘两阶段、矿表、活巢的调查和召唤入口。
- 未穷举洞穴生成房间和蜘蛛 AI、惊吓特效播放细节。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
