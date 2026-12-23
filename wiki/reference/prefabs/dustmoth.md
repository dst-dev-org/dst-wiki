---
title: "尘蛾（dustmoth）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查尘蛾从整洁洞穴放出、吃琥珀美食蓄能、修巢和喷嚏掉蓝图的条件。"
aliases: [dustmoth, 尘蛾, 喂尘蛾, 尘蛾喷嚏, 尘蛾蓝图, 尘蛾为什么不修巢]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/dustmoth.lua, prefabs/dustmothden.lua, prefabs/dustmeringue.lua, prefabs/blueprint.lua, components/trader.lua, components/childspawner.lua, entityscript.lua, simutil.lua, stategraphs/SGdustmoth.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 尘蛾（dustmoth）

## 快速判断

- [[reference/prefabs/dustmothden|整洁洞穴]]放出并登记尘蛾。吃下[[reference/prefabs/dustmeringue|琥珀美食]]会蓄能，并另记一次喷嚏掉蓝图的尝试。修巢须找到自己的待修巢，喷嚏则在回到空闲时触发。[巢体接线](../../../raw/current/scripts/prefabs/dustmothden.lua#L128-L142)、[进食蓄能](../../../raw/current/scripts/prefabs/dustmoth.lua#L41-L66)、[空闲分派](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L64-L79)

## 注册与生成

`dustmoth` 简中名为尘蛾。工厂先建网络与外观，加 `animal`、`cavedweller`，客户端在 `SetPristine` 后返回。主模拟的默认生命为 200，每秒恢复 4，走速 2.6。它使用[[reference/stategraphs/SGdustmoth|尘蛾状态图]]和[[reference/mechanisms/ai/dustmothbrain|尘蛾行为树]]，装一格库存及元素食性。基础死亡战利品表一份小肉。[注册与名称](../../../raw/current/scripts/prefabs/dustmoth.lua#L292)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L345175-L345177)、[分端](../../../raw/current/scripts/prefabs/dustmoth.lua#L189-L217)、[组件装配](../../../raw/current/scripts/prefabs/dustmoth.lua#L235-L270)、[默认数值](../../../raw/current/scripts/tuning.lua#L5741-L5751)、[死亡表](../../../raw/current/scripts/prefabs/dustmoth.lua#L13-L16)

整洁洞穴的子代生成器放出 `dustmoth`，默认巢内外总容量 1。关闭该项世界设置时，巢的初始库存清零，生成和再生计时接同一开关。成功放出子代后会绑定 `homeseeker.home` 与记录 `knownlocations.home`。[生成器和开关](../../../raw/current/scripts/prefabs/dustmothden.lua#L131-L142)、[默认容量](../../../raw/current/scripts/tuning.lua#L5753-L5758)、[内外合计](../../../raw/current/scripts/components/childspawner.lua#L169-L175)、[放出及登记](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[两个家园字段](../../../raw/current/scripts/components/childspawner.lua#L457-L465)

## 从喂食到修巢与喷嚏

- 交付须先过 `trader` 的可接收门禁，存活、醒着且未忙碌的尘蛾还须未蓄能、第一格为空，物品带 `dustmothfood`。接收会交给库存。受击回调掉出库存，只有实际进食事件带 `dustmeringue` 时才首次置 `_charged` 和 `_giveblueprint`。进食也可从地面寻找食物。[接收条件](../../../raw/current/scripts/prefabs/dustmoth.lua#L41-L71)、[食物标签](../../../raw/current/scripts/prefabs/dustmeringue.lua#L28-L29)、[交易与库存](../../../raw/current/scripts/prefabs/dustmoth.lua#L251-L277)、[通用门禁](../../../raw/current/scripts/components/trader.lua#L104-L126)、[交付](../../../raw/current/scripts/components/trader.lua#L129-L162)
- 巢修完后，从巢的修复者记录通知仍有效的尘蛾，收到通知才清蓄能。尘蛾自己的存档只写蓄能标志，读档不会从这个标志重建蓝图请求。巢的计时、矿工量和复位见[[reference/prefabs/dustmothden|整洁洞穴]]。[巢完成通知](../../../raw/current/scripts/prefabs/dustmothden.lua#L51-L72)、[清蓄能](../../../raw/current/scripts/prefabs/dustmoth.lua#L58-L60)、[蓄能存读](../../../raw/current/scripts/prefabs/dustmoth.lua#L177-L187)
- 进 `idle` 时消费蓝图请求，喷嚏第 36 帧才尝试发放。查全图最近的可见活玩家，玩家须有 `builder`。若它未学会配方，且尘蛾周围 16 内没有对应蓝图，选初次掉落分支。已有蓝图或已学会时，另有 25% 的重复机会。候选目前只有[[reference/prefabs/living-tools|铥矿捕虫网]]，配方蓝图运行时使用 `blueprint` 名称和 `recipetouse` 字段供搜索。[喷嚏入口](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L64-L72)、[发放帧](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L109-L124)、[候选](../../../raw/current/scripts/prefabs/dustmoth.lua#L18-L20)、[掉落条件](../../../raw/current/scripts/prefabs/dustmoth.lua#L117-L171)、[最近玩家](../../../raw/current/scripts/entityscript.lua#L1457-L1460)、[玩家距离及可见性](../../../raw/current/scripts/simutil.lua#L64-L85)、[重复概率](../../../raw/current/scripts/tuning.lua#L5751)、[蓝图实体名](../../../raw/current/scripts/prefabs/blueprint.lua#L113-L124)、[配方字段](../../../raw/current/scripts/prefabs/blueprint.lua#L219-L233)

## 验证记录

- Steam build 26474873 静态核对放出、交易与进食、蓄能存读、修巢通知和蓝图门禁。未运行游戏，未验证多只尘蛾共修同巢的表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
