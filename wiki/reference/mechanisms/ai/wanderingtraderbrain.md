---
title: "流浪商人行为树（wanderingtraderbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查流浪商人何时面向附近玩家、缺货说话，及路线牵引和原地游荡的优先级。"
aliases: ["wanderingtraderbrain", "流浪商人行为树", "商人为什么停走", "商人缺货说话", "商人路线牵引"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wanderingtrader.lua, brains/wanderingtraderbrain.lua, behaviours/faceentity.lua, behaviours/leash.lua, behaviours/wander.lua, components/worldroutefollower.lua, simutil.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 流浪商人行为树（wanderingtraderbrain）

## 快速判断

[[reference/prefabs/wanderingtrader|商人]]主模拟实装 `wanderingtraderbrain`。行为树依次尝试面向、缺货台词、向路线点牵引和局部游荡。[[reference/stategraphs/SGwanderingtrader|商人的露出与收摊]]由状态图切换，世界路线跟随器另负责路点推进。 [实装](../../../../raw/current/scripts/prefabs/wanderingtrader.lua#L563-L578) · [优先顺序](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L28-L48) · [路线更新](../../../../raw/current/scripts/components/worldroutefollower.lua#L287-L309)

## 面向和缺货台词

- `sg.mem.trading` 为真或还有货时，第一组尝试取严格 4 内最近的可见活玩家。找到才停移动并开始面向，继续要目标引用有效且仍严格小于 4。面向本身也要 `canrotate`，取目标之后的延续判定没有重复筛选可见与存活。无可用目标时可继续评路点。 [装配与两套过滤](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L12-L18) · [优先级](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L28-L44) · [玩家查找](../../../../raw/current/scripts/simutil.lua#L64-L90) · [距离](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [半径](../../../../raw/current/scripts/tuning.lua#L344) · [FaceEntity 消费](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55)
- 没货且达到说话条件时，第二组先随机说一条缺货台词并设 15 秒时间戳，之后才尝试带 2 秒超时的 `FaceEntity`。因此台词不以找获附近玩家为前置。说话条件是没有时间戳，或当前时间严格晚于它。短面向若运行到严格超过 2 秒，先成功退出，再也不会在该次访问复查旧目标。 [缺货顺序](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L33-L40) · [说话时间戳](../../../../raw/current/scripts/prefabs/wanderingtrader.lua#L90-L101) · [面向超时](../../../../raw/current/scripts/behaviours/faceentity.lua#L33-L55)

## 沿路线牵引和游荡

- 牵引读取 `worldroutefollower:GetRouteDestination()`。有任一暂停原因时 `ShouldIterate()` 拦这一路点，缺路线时也得不到目标。距点至少 2 时牵引可接管，运行时距点小于等于 2 即成功。路线组件用自己的到点阈值推进索引，读取的目的地可以随之改变。 [取路点](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L20-L26) · [牵引配置](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L41-L44) · [暂停和推进](../../../../raw/current/scripts/components/worldroutefollower.lua#L175-L205) · [牵引门禁](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L39-L61)
- 前序均未接管时，游荡以取值时商人所在位置为中心，范围参数 4。路线暂停会拦向路线点走，但游荡节点本身不读取暂停原因。是否能执行移动仍受状态图与移动组件当前状态影响。 [牵引与后备](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L29-L44) · [范围](../../../../raw/current/scripts/brains/wanderingtraderbrain.lua#L5) · [游荡候选](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- Steam build 26474873 静态核对面向、缺货、暂停和路线目标取值。未运行游戏，未采样寻路和多人靠近的实际时序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|AI 行为树]]。
