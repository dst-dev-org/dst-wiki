---
title: "虚影、大虚影与敌意虚影状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查虚影和大虚影的扑击、迁移与附身帧，以及敌意虚影近中远攻击、闪现和死亡结算。"
aliases: [SGbrightmare_gestalt, SGgestalt_guard_evolved, gestalt_guard_evolved 状态图, 虚影攻击帧, 大虚影攻击帧, 敌意虚影攻击帧, 虚影附身帧]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGbrightmare_gestalt.lua, stategraphs/SGgestalt_guard_evolved.lua, stategraphs/commonstates.lua, prefabs/gestalt.lua, prefabs/gestalt_guard.lua, prefabs/gestalt_guard_evolved.lua, prefabs/gestalt_alterguardian_projectile.lua, components/projectile.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚影、大虚影与敌意虚影状态图

## 快速判断

- [[reference/prefabs/gestalts|虚影和大虚影]]加载 `SGbrightmare_gestalt`，图名 `gestalt`，同一个攻击事件按 `isguard` 分发。敌意虚影加载 `SGgestalt_guard_evolved`，图名 `gestalt_guard_evolved`，按不同事件切近、中、远攻击。[虚影加载](../../../raw/current/scripts/prefabs/gestalt.lua#L209-L212) [大虚影加载](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L274-L279) [敌意虚影加载](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L472-L473) [共图分发与图名](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L3-L33) [共图注册](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L403) [敌意分发](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L15-L47) [敌意图注册](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L368)

## 虚影和大虚影

| 状态 | 何时执行及实际目标 |
|---|---|
| 出现与迁移 | 出现态禁捕，离态恢复。迁移播完消融先隐藏，等 `0.25` 到不足 `0.75` 秒后，有退场资格或找不到落点就移除，否则离态时重定位并进入出现态。提前离开隐藏态会重新显示，没有缓存落点则重新启用捕获。[出现](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L92-L113) [迁移](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L149-L205) |
| 虚影扑击 | 第 15 帧以速率 20 向前并打开命中窗，第 25 帧关窗、停步、清敌。开窗时另找距离平方严格小于 2 的最近活跃、可见且不处于指定睡眠状态的活玩家，可换到非起手目标，未再检查虚影保护。选中后如有理智组件则加 10 理智，尝试昏沉量 2、击昏参数 6；无昏沉组件或加入后未击昏时发零伤 `attacked`，随后清敌并进 `mutate_pre`。[择人及效果](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L35-L68) [命中窗](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L209-L264) [距离常数](../../../raw/current/scripts/tuning.lua#L3973-L3981) |
| 大虚影扑击 | 第 8 帧朝届时战斗目标再转向，速率 30 并开窗，第 19 帧关窗停步并清敌。窗内只读当时的有效战斗目标，距离平方 `≤2` 且 `CanTarget` 才尝试攻击，然后进入 `mutate_pre`，即使该次攻击未实际造成伤害也切态。[大虚影扑击](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L268-L322) |
| 扑中后与死亡 | `mutate_pre` 播放变形动画，完成后移除；无活体派生。普通死亡清持久化、禁捕并播消融，死亡时已模拟休眠或播到一半进入模拟休眠则直接移除。空笼调用生物自身回调时直接移除，对应图中的 `captured` 演出由单独事件进入。[扑击收尾与捕获演出](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L324-L371) [死亡](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L116-L145) [虚影回调](../../../raw/current/scripts/prefabs/gestalt.lua#L99-L101) [大虚影回调](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L163-L165) |
| 附身机体 | 非忙时可进共用机体附身态。第 25 帧以捕获组件的位面标志调用入态缓存机体的 `TryToSpawnPossessedBody`，成功将虚影设为不存档。动画完按自身持久化退到空闲或移除，所以初始即不存档的虚影，即使机体拒绝仍移除。[变体动画和帧](../../../raw/current/scripts/stategraphs/SGbrightmare_gestalt.lua#L397-L401) [机体实际调用](../../../raw/current/scripts/stategraphs/commonstates.lua#L2956-L3010) |

## 敌意虚影

| 状态 | 何时执行及实际目标 |
|---|---|
| 近击 `attack` | 第 15 帧开窗并冲出，第 25 帧关窗。窗内当前战斗目标合格时就选它；否则遍历 `AllPlayers` 并逐次收紧平方距离，取最近的合格玩家。候选水平距离平方须严格小于 2，排指定睡眠或月灵阵营标签并通过 `CanTarget`。先给有理智组件的目标加 10 理智，再试普通攻击（基础 100 与位面 10），仍活的目标可加昏沉量 0.5、击昏参数 1。处理选出的目标后立即关窗。[选敌和效果](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L50-L93) [近击](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L184-L232) [数值](../../../raw/current/scripts/tuning.lua#L8805-L8816) |
| 中击 `attack_mid` | 第 8 帧重读有效的当前战斗目标，在其周围 3–5 距离放定向虚影弹；保存发弹时的目标和位置，弹体只在距保存的目标 0.75 范围内尝试命中，基础 40 与位面 15。实际切入中击后才开独立的 3.75 秒计时。[中击帧](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L235-L262) [发弹与计时](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L256-L289) [定向找目标](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L349-L369) [常数](../../../raw/current/scripts/tuning.lua#L8818-L8821) |
| 远击 `attack_far` | 第 24 帧重读有效的当前敌人，按出弹时朝向和两侧 ±15° 一次发三枚碎片弹。每枚以速率 12 向固定方向飞行，范围 20，单独检测与发射时指定敌人的三维距离（严格小于碰撞半径加 0.1），基础 50 与位面 5。命中或脱靶的回调均移除弹；实际入远击开 4.5 秒远击计时，入态还启动通用战斗攻击计时。[远击帧与通用计时](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L264-L292) [发弹和远击计时](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L291-L321) [弹体回调与参数](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L485-L556) [固定方向弹体碰撞](../../../raw/current/scripts/components/projectile.lua#L367-L395) [常数](../../../raw/current/scripts/tuning.lua#L8823-L8828) |
| 闪现和死亡 | 闪现先消融再隐藏 `0.5` 秒，离开隐藏态时显示并用缓存落点重新定位，同时清强制闪现标志。死亡入态退队并立即掉落，死亡动画结束或提前离态均移除。[闪现](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L310-L353) [闪现时长](../../../raw/current/scripts/tuning.lua#L8809-L8811) [死亡](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L155-L181) |

## 验证记录

- Steam build 26474873 对照两张实装状态图、机体共用态和两类远程弹的目标与帧。未实测网络演出和叠弹命中。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/lunar-creatures-index|月灵与裂隙生物状态图]]。
