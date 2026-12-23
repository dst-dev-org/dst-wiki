---
title: "企鸥状态图（SGpenguin）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查企鸥两种攻击的结算帧与目标、拾取进食、飞离中断，以及清醒尸体变异时序。"
aliases: [SGpenguin, 企鸥状态图, 企鸥滑行攻击, 永冻企鸥变异帧]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGpenguin.lua, stategraphs/commonstates.lua, prefabs/penguin.lua, prefabs/corpses.lua, components/penguinspawner.lua, components/combat.lua, components/inventory.lua, components/inventoryitem.lua, brains/penguinbrain.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 企鸥状态图（SGpenguin）

## 快速判断

- [[reference/prefabs/penguin|企鸥和永冻企鸥]]共用 `SGpenguin`，内部名 `penguin`，从 `init` 进入活体空闲或尸体空闲。寻找敌人与蛋、何时发迁移信号见 [[reference/mechanisms/ai/penguinbrain|企鸥行为树]]。[两工厂挂载](../../../raw/current/scripts/prefabs/penguin.lua#L249-L255)、[永冻挂载](../../../raw/current/scripts/prefabs/penguin.lua#L386-L394)、[图入口](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L637-L639)、[初始状态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- 站定攻击于第 15 帧尝试，滑行攻击于第 1 帧尝试，两者读取目标的时机不同。[站定攻击](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L432-L461)、[滑行攻击](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L514-L536)

## 攻击、拾取与进食

| 动作 | 入态及结算 |
|---|---|
| `doattack` | 活体且非忙才接收，另允许带 `hit` 且未电击的状态。处于 `running` 时选择 `runningattack`，其他用 `attack`。普通攻击入态保存事件给出的目标，第 15 帧用该引用；滑行攻击第 1 帧调用 `DoAttack()`，使用那一刻的 combat 目标。普通攻击缓存为空也会回读当前目标，非空但已失效则过不了 combat 的实际命中检查。[事件门禁](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L30-L47)、[普通帧与引用](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L432-L461)、[滑行帧](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L514-L536)、[默认目标](../../../raw/current/scripts/components/combat.lua#L1120-L1131)、[命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1070) |
| `PICKUP`、`EAT` | 前者进 `pickup`，等待 0.2 秒。后者直接进 `eat_loop`，等待 `0.8 + math.random()` 秒。超时更新 `lastmeal`，再执行缓冲动作。等待时受击，状态读取当前缓冲目标，将有效可见的目标交给企鸥的 `inventory:DropItem`，随后提前退回空闲。接口通过物品的实际持有者尝试取出物品，未取出时用原物。符合接口门禁的地上物品也可能被移到企鸥脚下，例如正要拾取的蛋。[动作映射与掉物前置](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L3-L16)、[吃与拾取](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L256-L312)、[掉出与落点](../../../raw/current/scripts/components/inventory.lua#L721-L752)、[按持有者取出](../../../raw/current/scripts/components/inventoryitem.lua#L475-L483) |
| `GOHOME`、`WALKTO` | 两个动作都进 `migrate`，入态提交缓冲动作并开始走。行为树接到 `gohome` 事件另发 `flyaway` 信号。[动作映射](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L3-L9)、[移动态](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L336-L354)、[发出飞离信号](../../../raw/current/scripts/brains/penguinbrain.lua#L353-L356)、[事件节点](../../../raw/current/scripts/brains/penguinbrain.lua#L381-L382) |

## 上岸与飞离

世界生成器把新实体放到坐标和朝向后直接进 `appear`，播下水声和起滑，随后进 `landing` 向前滑。收到 `flyaway` 时，已死或已经在飞行的个体不响应。忙碌并被电击或击退会标记待飞离，正常恢复可消耗标记，相关中断会清除标记。进入 `flyaway` 后关碰撞、清影子并向上移动，在状态的 2 秒时间线上移除。[上岸调用](../../../raw/current/scripts/components/penguinspawner.lua#L167-L180)、[上岸动画](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L378-L409)、[事件门禁](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L77-L85)、[飞离态](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L463-L512)、[中断及恢复](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L552-L598)

## 死亡和尸体变异

死亡入态调用 `DropDeathLoot` 并移除碰撞。死亡动画结束时若 health 标记正在生成尸体，共用处理转入尸体态。永冻工厂已设置 `nocorpse` 和 `nolunarmutate`。[死亡](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L356-L375)、[尸体门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)、[变体禁用](../../../raw/current/scripts/prefabs/penguin.lua#L390-L394)

清醒尸体走 `corpse_prerift_mutate`，企鸥图设超时为 97 帧。超时时在原位置按原朝向生成变异体，先把新实体转入变异后摇，再调用 `LoadCorpseData`。此时去除旧尸体交互标签和组件，抛出尸体战利品并停止持久化，旧尸体动画结束或休眠时移除。新实体播完后摇进 `taunt`。休眠尸体可走直接替换入口，跳过这套图时序。[尸体入口](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279)、[本图配置](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L606-L632)、[通用变异与清理](../../../raw/current/scripts/stategraphs/commonstates.lua#L2657-L2715)、[变异后摇](../../../raw/current/scripts/stategraphs/commonstates.lua#L2717-L2742)

## 验证记录

- Steam build 26474873 静态核对两型挂载、两套攻击读取、离场与尸体变异时序。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
