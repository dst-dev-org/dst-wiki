---
title: "火鸡行为树（perdbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查火鸡何时优先回丛、找神龛、吃地上或包内的食物、避开威胁及偷采浆果。"
aliases: ["perdbrain", "火鸡行为树", "火鸡吃什么", "火鸡偷浆果", "火鸡找神龛"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/perdbrain.lua", "prefabs/perd.lua", "components/pickable.lua", "actions.lua", "simutil.lua", "bufferedaction.lua", "behaviours/leash.lua", "behaviours/wander.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火鸡行为树（perdbrain）

## 快速判断

[[reference/prefabs/perd|火鸡]]用 `perdbrain`。根优先恐慌与电网恐慌，其次非白天归巢，然后寻神龛、安全进食、逃离 `scarytoprey`、采浆果和游荡。根无主动攻击节点。动作候选之后的执行点见[[reference/stategraphs/SGperd|火鸡状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/perd.lua#L131-L141) · [根优先级](../../../../raw/current/scripts/brains/perdbrain.lua#L154-L176)

## 回丛、觅食和采摘

- `not TheWorld.state.isday` 时尝试归巢。扫描半径 40 内可见且有 `pickable` 的 `bush`，优先取得搜索顺序中首个可采的丛，其次首个空丛，再兜底原家园。找到目标才生成 `GOHOME`，即使找到了也可在执行前失败。普通游荡也用这套选丛位置。 [距离参数](../../../../raw/current/scripts/brains/perdbrain.lua#L8-L17) · [选丛与缓冲动作](../../../../raw/current/scripts/brains/perdbrain.lua#L23-L51) · [优先级](../../../../raw/current/scripts/brains/perdbrain.lua#L154-L174)
- 进食先在自身物品栏找能吃的食物，包内候选直接提议 `EAT`，不查地面或附近威胁。包内无候选才搜半径 20 内首个符合标签和可见条件的蔬菜。对该候选检查可用地面，常态安全进食还查食物附近 5 距内是否有 `scarytoprey`，任一门禁失败就结束本次搜索。寻神龛分支的地面食物不做这项威胁检查。执行时缓冲动作还查目标的持有者是否与入队时一致，专用校验只接受无持有者或由火鸡持有的物品。 [进食候选](../../../../raw/current/scripts/brains/perdbrain.lua#L53-L90) · [首个可见候选](../../../../raw/current/scripts/simutil.lua#L31-L42) · [执行前归属检查](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [根分支](../../../../raw/current/scripts/brains/perdbrain.lua#L161-L172)
- 逃离 `scarytoprey` 的参数是 5 距内开始、10 距目标。之后才看采摘，半径 20 找产物是浆果或多汁浆果的 `pickable`，丛旁 5 距内无威胁才提出 `PICK`。动作执行时再查可采性，产物由 `pickable` 走物品栏或掉到地上的分支。 [距离](../../../../raw/current/scripts/brains/perdbrain.lua#L8-L17) · [采摘候选](../../../../raw/current/scripts/brains/perdbrain.lua#L92-L104) · [逃离与采摘顺序](../../../../raw/current/scripts/brains/perdbrain.lua#L170-L174) · [采摘检查](../../../../raw/current/scripts/actions.lua#L1934-L1954) · [产物](../../../../raw/current/scripts/components/pickable.lua#L450-L517)

## 寻神龛

只有 `seekshrine` 才进入。神龛引用为空、失效、超出 30 距或已经燃烧、烧毁时重查，搜索排除 `fire` 和 `burnt`。找到后先尝试进食，再看是否停留。距离至少 6 且有上次徘徊取中心的时间时，经过不超过 4 秒就可以停留。之后每次检查都重新取 0 至不足 3 秒的随机余量。停留分支让出后，`Leash` 在距离达到 6 时启动，靠到 4 或更近时成功。兜底 `Wander` 把神龛沿火鸡所在方向外移 4 的点作为中心，以 2 为游荡距离参数。每次求该中心也会更新时间。 [选神龛](../../../../raw/current/scripts/brains/perdbrain.lua#L109-L125) · [徘徊与停留判定](../../../../raw/current/scripts/brains/perdbrain.lua#L127-L150) · [神龛分支](../../../../raw/current/scripts/brains/perdbrain.lua#L161-L169) · [牵引行为](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) · [阈值比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L61) · [游荡半径](../../../../raw/current/scripts/behaviours/wander.lua#L90-L102) · [游荡用中心](../../../../raw/current/scripts/behaviours/wander.lua#L110-L120)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
