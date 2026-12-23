---
title: "企鸥行为树（penguinbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查企鸥和永冻企鸥如何回巢、追击、取食，以及何时护蛋、放蛋或下蛋。"
aliases: [penguinbrain, 企鸥行为树, 企鸥下蛋, 企鸥护蛋, 永冻企鸥下腐烂鸟蛋]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/penguinbrain.lua, prefabs/penguin.lua, stategraphs/SGpenguin.lua, components/penguinspawner.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 企鸥行为树（penguinbrain）

## 快速判断

- [[reference/prefabs/penguin|企鸥和永冻企鸥]]共用 `penguinbrain`。变异型跳过常规避开吓人目标的节点，其他候选仍可能调用 `FindScaryPredator`，该搜索为永冻型单独排除同变体。[两工厂挂载](../../../../raw/current/scripts/prefabs/penguin.lua#L253-L262)、[永冻挂载](../../../../raw/current/scripts/prefabs/penguin.lua#L390-L403)、[避开对象](../../../../raw/current/scripts/brains/penguinbrain.lua#L33-L51)、[根分支](../../../../raw/current/scripts/brains/penguinbrain.lua#L358-L379)
- 冬季刷群和移除是宿主与世界层逻辑。下蛋出现在特定条件下的延时任务中，拾取和进食候选则由 [[reference/stategraphs/SGpenguin|企鸥状态图]] 延时提交。[下蛋任务](../../../../raw/current/scripts/brains/penguinbrain.lua#L198-L275)、[图结算](../../../../raw/current/scripts/stategraphs/SGpenguin.lua#L256-L312)

## 优先级和迁移

根按 0.25 秒重评，先处理飞行标志与惊慌、护蛋、普通型逃离，再追击、处理 `gohome`、觅食和打墙。其后才是回巢、安排放蛋或下蛋、低温与夜间收蛋、巢区徘徊和通用跟随。追击要求当前战斗目标在 15 以内，交给追击节点的时间上限是 10 秒，回巢的 `Leash` 有战斗目标或临时队长时不给位置，平常先读 `rookery`，再用 `home`。[追击与回巢参数](../../../../raw/current/scripts/brains/penguinbrain.lua#L19-L31)、[根前段](../../../../raw/current/scripts/brains/penguinbrain.lua#L358-L391)、[根后段](../../../../raw/current/scripts/brains/penguinbrain.lua#L393-L440)、[回巢位置](../../../../raw/current/scripts/brains/penguinbrain.lua#L157-L165)、[追击门禁](../../../../raw/current/scripts/brains/penguinbrain.lua#L337-L340)

觅食要求不忙且没有队长。候选需已存在至少 8 秒、在有效地面、可吃，排除带 `penguin_egg` 的物品和腐烂鸟蛋。列表超过一项才随机取食物，单一候选不会生成 `EAT` 动作。[取食候选](../../../../raw/current/scripts/brains/penguinbrain.lua#L167-L196)

## 护蛋、放蛋和下蛋

`AtRookery` 在实体存在且没有 `rookery` 记录时放行。有记录时，距离平方不大于 100 才放行。放下库存、新下蛋和低温或入夜收蛋都用这条判断。两种工厂初始将 `rookery` 记为原点，世界群登记时用巢坐标覆写。活体月变只复制 `colonyNum`，新个体尚未重挂群时仍用工厂给的 `rookery` 初值。[共用门禁](../../../../raw/current/scripts/brains/penguinbrain.lua#L53-L65)、[普通初值](../../../../raw/current/scripts/prefabs/penguin.lua#L279-L284)、[永冻初值](../../../../raw/current/scripts/prefabs/penguin.lua#L421-L426)、[世界群重设](../../../../raw/current/scripts/components/penguinspawner.lua#L475-L494)、[活体月变回调](../../../../raw/current/scripts/prefabs/penguin.lua#L197-L199)

| 分支 | 候选与门禁 |
|---|---|
| 紧急护蛋 | 优先看 `myEgg`，没有时在约 15 范围搜地面、能拾取且无人持有的同种或带 `penguin_egg` 的蛋。单一候选即可。吓人对象需在本体搜索半径 9 内且距目标也小于 9。提出拾取动作前先清巢蛋坐标并推迟下次放蛋时间。[过滤](../../../../raw/current/scripts/brains/penguinbrain.lua#L106-L121)、[护蛋](../../../../raw/current/scripts/brains/penguinbrain.lua#L123-L154) |
| 放下库存 | 根要求巢区门禁通过、未到夜晚且无队长，候选还查下一次放蛋时间及附近吓人对象。有满格库存时安排延时放下。只有与本形态 `eggprefab` 相符的物品才恢复 `penguin_egg` 标记和 `myEgg`。任务执行时重新查备夜、巢区门禁和附近威胁，再掉出库存。[根门禁](../../../../raw/current/scripts/brains/penguinbrain.lua#L393-L401)、[安排与执行](../../../../raw/current/scripts/brains/penguinbrain.lua#L198-L241) |
| 新下蛋 | 走同一个根分支。没有可用旧蛋时需要 `nesting`。本版拒绝条件是 `eggsLayed > 2`，当次实体的计数从 0 开始，等于 2 时仍可安排第 3 枚。延时落地任务拒绝备夜或巢区门禁失败，也拒绝冬季温度不高于 −15 且附近有吓人对象的组合。成功生成才计数并设标记，普通型产 `bird_egg`，永冻型产 `rottenegg`。[产蛋阈值](../../../../raw/current/scripts/brains/penguinbrain.lua#L14)、[新蛋延时与计数](../../../../raw/current/scripts/brains/penguinbrain.lua#L242-L275)、[普通产物](../../../../raw/current/scripts/prefabs/penguin.lua#L325-L333)、[永冻产物](../../../../raw/current/scripts/prefabs/penguin.lua#L463-L470) |
| 低温或入夜收蛋 | 巢区门禁通过、未占库存且无队长时，冬季 ≤ −10 或进入备夜可到此分支。备夜包含夜晚、黄昏相位超过 0.8 或已睡着。备夜可忽略拾蛋等待，仍优先找 `myEgg`。普通后备搜索只在近于 2 的候选超过一项时取一个，和紧急护蛋的阈值有区别。[备夜](../../../../raw/current/scripts/brains/penguinbrain.lua#L102-L104)、[拾蛋](../../../../raw/current/scripts/brains/penguinbrain.lua#L278-L310)、[根门禁](../../../../raw/current/scripts/brains/penguinbrain.lua#L404-L413) |

`CheckMyEgg` 会保留自己正持有的有效蛋。被别的实体持有、已无效、落在无效地面或变质的引用会清除。没有对应蛋的记录时才回退到各找蛋分支的场上搜索。[旧蛋检查](../../../../raw/current/scripts/brains/penguinbrain.lua#L67-L100)、[紧急护蛋回退](../../../../raw/current/scripts/brains/penguinbrain.lua#L123-L154)、[低温收蛋回退](../../../../raw/current/scripts/brains/penguinbrain.lua#L278-L310)

## 验证记录

- Steam build 26474873 静态核对根顺序、两个拾蛋分支、下蛋数量和延时复核。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
