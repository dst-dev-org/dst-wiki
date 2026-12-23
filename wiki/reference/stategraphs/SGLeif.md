---
title: "树精守卫状态图（SGLeif）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
size_class: simple
summary: "查树精守卫入场、睡醒和受击的状态门禁，以及攻击请求何时结算、死亡何时放掉落。"
aliases: [SGLeif, 树精守卫状态图, 树精攻击帧, 树精出场, 树精受击硬直]
tags: [state-machine, lifecycle, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGLeif.lua, stategraphs/commonstates.lua, stategraph.lua, prefabs/leif.lua, prefabs/evergreens.lua, prefabs/winter_tree.lua, components/combat.lua, components/sleeper.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 树精守卫状态图（SGLeif）

## 快速判断

- 职责与适用：`leif` 与 `leif_sparse` 在同一主模拟工厂先建 `locomotor`，再用 `SetStateGraph("SGLeif")` 装图。模块返回的图名是 `leif`，默认状态 `idle`。[工厂装配](../../../raw/current/scripts/prefabs/leif.lua#L121-L146)、[两个注册](../../../raw/current/scripts/prefabs/leif.lua#L208-L217)、[按模块名加载](../../../raw/current/scripts/entityscript.lua#L62-L72)、[进入默认态](../../../raw/current/scripts/entityscript.lua#L1174-L1185)、[图定义](../../../raw/current/scripts/stategraphs/SGLeif.lua#L294-L299)
- 优先使用：查砍墙或追击的决策见 [[reference/mechanisms/ai/leifbrain#关键流程|leifbrain]]。定位动作结果时，从 `combat:TryAttack` 发出的 `doattack` 追到 `attack` 的时间轴。[请求](../../../raw/current/scripts/components/combat.lua#L829-L842)、[图接收](../../../raw/current/scripts/stategraphs/SGLeif.lua#L25-L31)
- 重要副作用：`attack` 进场启动冷却，第 25 帧才尝试命中，第 26 帧只移除 `attack` 标签。`death` 进场就停止运动、移除碰撞并结算掉落。[攻击时间轴](../../../raw/current/scripts/stategraphs/SGLeif.lua#L77-L101)、[冷却](../../../raw/current/scripts/components/combat.lua#L763-L768)、[死亡](../../../raw/current/scripts/stategraphs/SGLeif.lua#L39-L49)
- 修改边界：`spawn`、`spawn_from_wintertree` 是各自生成方在设置尺寸和位置后直接切入的状态。睡醒依赖 `sleeper`，组件先写状态并停启 Brain，再向图发事件。[常青树生成](../../../raw/current/scripts/prefabs/evergreens.lua#L442-L456)、[惊喜树生成](../../../raw/current/scripts/prefabs/winter_tree.lua#L621-L626)、[入睡](../../../raw/current/scripts/components/sleeper.lua#L279-L306)、[唤醒](../../../raw/current/scripts/components/sleeper.lua#L323-L334)

## 关键流程

### 攻击命中与受击

| 入口／条件 | 状态与执行 | 结果／中断与证据 |
|---|---|---|
| `combat:TryAttack(target)` | 已有 `attack` 状态标签时直接返回真。否则先检查 `CanAttack`，通过后发 `doattack`，携带当时的目标。图消费事件时，活体且非忙，或活体处于非电击的 `hit`，才转 `attack`。 | `TryAttack` 返回真可表示已经攻击中，也可表示发出了请求。常规实体 `PushEvent` 先跑实体监听，再缓冲 SG 事件，图消费时重查自身状态。[战斗检查](../../../raw/current/scripts/components/combat.lua#L780-L794)、[发请求](../../../raw/current/scripts/components/combat.lua#L829-L842)、[事件路由](../../../raw/current/scripts/entityscript.lua#L1312-L1335)、[消费门禁](../../../raw/current/scripts/stategraphs/SGLeif.lua#L25-L31) |
| 进入 `attack` | 带 `attack`、`busy`。停物理，`StartAttack()` 写攻击冷却，播放 `atk` 并把事件目标存于 `statemem.target`。从进场计第 25 帧（`25 * FRAMES`）以该值调用 `DoAttack`；第 26 帧去 `attack`，动画结束回 `idle`。 | `DoAttack` 传入非空目标时以该目标为本次尝试对象，传空时回读当前战斗目标。结算重新检查目标有效性和当前命中距离等条件，可落空；`busy` 保持至离开状态。提前离开会重置状态数据与时间轴。[状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L77-L101)、[备选目标](../../../raw/current/scripts/components/combat.lua#L1120-L1129)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1098)、[落空](../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[换态重置](../../../raw/current/scripts/stategraph.lua#L529-L554)、[时间轴起点](../../../raw/current/scripts/stategraph.lua#L579-L599) |
| `attacked` 或 `electrocute` | 活体收到一般 `attacked` 时优先试电击。普通硬直由 `HitRecoveryDelay` 门禁控制，基础 1.5 秒，普通投射物可用组件公用倍率；`attack`、`waking`、`sleeping` 排除，其他 `busy` 除 `frozen` 也排除。进 `hit` 时停物理并记硬直时间，动画结束回 `idle`。 | 睡眠态自带 `attacked` 处理，活体直接去 `wake`；状态自身事件先于全图定义处理。图实例 `burn_on_electrocute = true`，公共电击逻辑进入电击时可按 `noburn` 和当前可燃状态尝试点燃。[受击](../../../raw/current/scripts/stategraphs/SGLeif.lua#L11-L20)、[hit 状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L105-L118)、[常量](../../../raw/current/scripts/tuning.lua#L1060)、[硬直计算](../../../raw/current/scripts/stategraphs/commonstates.lua#L93-L111)、[睡眠态处理](../../../raw/current/scripts/stategraphs/SGLeif.lua#L128-L139)、[状态事件优先](../../../raw/current/scripts/stategraph.lua#L463-L470)、[宿主开关](../../../raw/current/scripts/prefabs/leif.lua#L145-L146)、[电击与点燃条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L261-L291) |

### 出场、睡醒与离场

| 入口 | 状态效果与交接 |
|---|---|
| 常青树转换后调用 `spawn` | `waking`、`busy`，停物理，播 `transform_ent`，动画结束回 `idle`。[调用](../../../raw/current/scripts/prefabs/evergreens.lua#L442-L456)、[状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L221-L240) |
| 冬日惊喜树转换后调用 `spawn_from_wintertree` | `waking`、`busy`，改无朝向，覆盖 `planter`，先禁用影子。第 14 帧启用影子并开始恢复尺寸。动画完成正常进入 `idle_nofaced`；退出转换态时清覆盖、按树精体型恢复影子；若转换被中断，当场恢复四向，否则离开 `idle_nofaced` 才恢复四向。[调用](../../../raw/current/scripts/prefabs/winter_tree.lua#L621-L626)、[入场与影子](../../../raw/current/scripts/stategraphs/SGLeif.lua#L150-L181)、[动画结束与清理](../../../raw/current/scripts/stategraphs/SGLeif.lua#L186-L218) |
| `gotosleep`、`onwakeup` | `sleeping` 停物理，播 `transform_tree` 并保持睡眠态；收到 `onwakeup` 走 `wake`，播 `transform_ent_mad`，动画结束回 `idle`。正常睡醒同时依赖 `sleeper` 自身的标记与 Brain 管理。[全图事件](../../../raw/current/scripts/stategraphs/SGLeif.lua#L33-L34)、[睡姿](../../../raw/current/scripts/stategraphs/SGLeif.lua#L128-L139)、[醒来](../../../raw/current/scripts/stategraphs/SGLeif.lua#L245-L257)、[组件睡醒](../../../raw/current/scripts/components/sleeper.lua#L279-L306)、[组件唤醒](../../../raw/current/scripts/components/sleeper.lua#L323-L334) |
| `death` | 图进入 `death` 时播倒地，停物理、移除碰撞，在当时世界坐标调用 `DropLoot`。固定表与烧中改写见 [[reference/prefabs/leif#死亡掉落|宿主死亡掉落]]。[事件](../../../raw/current/scripts/stategraphs/SGLeif.lua#L23-L32)、[状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L39-L49) |

`locomote` 用 `OnLocomote(false, true)` 接走路；`AddWalkStates` 创建 `walk_start`、`walk`、`walk_stop`，树精自己的起步时间轴在第 0 帧停物理、第 11 帧向前走、第 17 帧又停物理。落水状态通过公共 helper 生成，`washed_ashore` 用 `transform_ent_mad` 并调用组件溺水伤害。[走路事件与参数](../../../raw/current/scripts/stategraphs/SGLeif.lua#L5-L10)、[走路状态切换](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407)、[状态定义](../../../raw/current/scripts/stategraphs/commonstates.lua#L678-L759)、[起步时间轴](../../../raw/current/scripts/stategraphs/SGLeif.lua#L270-L278)、[上岸配置](../../../raw/current/scripts/stategraphs/SGLeif.lua#L294-L299)、[上岸状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2228-L2252)

## 常见陷阱与限制

- **攻击朝向与结算目标可分开。** `combat` 默认启用 `forcefacing`，`StartAttack` 会面向当时有效的 `combat.target`，而砍墙请求显式传墙，图保存请求目标供第 25 帧使用。应分别核对动作朝向和命中对象。[砍墙请求](../../../raw/current/scripts/components/combat.lua#L829-L839)、[面向开关](../../../raw/current/scripts/components/combat.lua#L81)、[面向时机](../../../raw/current/scripts/components/combat.lua#L763-L768)、[命中时机](../../../raw/current/scripts/stategraphs/SGLeif.lua#L81-L91)、[[reference/mechanisms/ai/leifbrain#关键流程|砍墙候选]]
- **`tree` 是单独的 SG 状态名。** 原版睡眠事件使用 `sleeping`，该态播放变树动画。实体的 `tree` 标签已在公共工厂安装，不能据此判断它已睡。要程序性睡醒，应走 `sleeper`，使组件标记、Brain 与 SG 事件一道交接。[独立状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L53-L57)、[图事件](../../../raw/current/scripts/stategraphs/SGLeif.lua#L33-L34)、[实体标签](../../../raw/current/scripts/prefabs/leif.lua#L106-L114)、[组件入睡](../../../raw/current/scripts/components/sleeper.lua#L279-L306)、[组件醒来](../../../raw/current/scripts/components/sleeper.lua#L323-L334)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验宿主、攻击请求与命中帧、受击门禁、两种出场、睡醒、主要走路与死亡时序。
- 未覆盖：图中所有通用状态的内部路径、资源画面与运行时动作中断复现。
- 游戏运行：未运行。

另见 [[reference/prefabs/leif|树精守卫 Prefab]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
