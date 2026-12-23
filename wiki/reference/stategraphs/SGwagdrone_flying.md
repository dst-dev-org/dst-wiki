---
title: "黄莺状态图（SGwagdrone_flying）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查黄莺的起降、待机和退场门，电球第 12 帧挂载、第 34 帧垂直发射及落地伤害。"
aliases: [SGwagdrone_flying, 黄莺状态图, 黄莺发射电球, 黄莺起飞关机]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wagdrone_flying.lua, prefabs/wagdrone_common.lua, prefabs/wagboss_robot.lua, stategraphs/SGwagdrone_flying.lua, prefabs/wagdrone_projectile.lua, components/combat.lua, componentutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 黄莺状态图（SGwagdrone_flying）

## 快速判断

[[reference/prefabs/wagdrone|黄莺]]没有独立 Brain，出战由战争瓦器人把坐标交给移动组件并发 `doattack`。图初始为 `off_idle`，接管后由事件开启。它在脚下显示瞄点，再把独立电球垂直发到当时的脚下方向。伤害归电球自身战斗组件。[[reference/stategraphs/SGwagdrone_rolling|螨地爬状态图]]也收同一组启停和退场事件，并负责滚动脑的装卸和定置接线。 [装配](../../../raw/current/scripts/prefabs/wagdrone_flying.lua#L246-L267) · [宿主驱动](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L45-L109) · [图注册](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L724) · [发射](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L679-L698) · [电球战斗装配](../../../raw/current/scripts/prefabs/wagdrone_projectile.lua#L213-L220)

## 启动、跑位和关闭

- 已标记退场时不再响应移动和启动。其余时候 `activate` 清关机意图，处在 off 且不忙才立即起飞，忙时把启动意图留给 `off_idle`。`deactivate` 清启动意图，开着且不忙时立即关机，忙时等回 `idle` 再切。`despawn` 另记永久退场，进入关机空闲即隐去并移除。 [全局事件](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L7-L58) · [待机清队列](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L344-L362) · [关机空闲](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L417-L470)
- 起飞第 6 帧开启悬停更新，第 16 帧切到 `CHARACTERS` 碰撞组和场地海陆边缘碰撞，并隐藏动态影。关机第 16 帧切回 `FLYERS` 组、清飞行者和海陆边缘碰撞并重开影。常规离开关机态或开机态都有恢复各自所需物理的收尾。关机空闲使残骸可锤，离态撤锤拆权限。 [物理分支](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L304-L317) · [关机时序](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L365-L413) · [开机时序](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L475-L526) · [可锤与退出](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L428-L470)
- 移动事件要求已开机，想前进且挂 `idle` 才进跑步前摇，不再前进且挂 `moving` 则走停步。前摇第 4 帧开始累计加速，纵向悬停由各态的更新函数用当时高度反算竖直电机速度。 [移动入口](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L7-L20) · [悬停更新](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L68-L113) · [跑位状态](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L549-L644)

## 瞄点、发射和电伤

- `doattack` 只查非 off、非 busy。入态停步，第 1 帧亮灯并打开瞄点，第 12 帧造 `wagdrone_projectile_fx`，附着机体及指定动画符号以蓄能。第 33 帧提交瞄点，第 34 帧从本体当时的世界坐标发射并清图态持有引用，垂直初速为 -15。第 37 帧进入悬停回稳。离态关瞄点并删除尚未发出的附着弹。 [入口](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L21-L25) · [攻击帧与清理](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L649-L719) · [瞄点和跟随](../../../raw/current/scripts/prefabs/wagdrone_flying.lua#L82-L153) · [附着和发射](../../../raw/current/scripts/prefabs/wagdrone_projectile.lua#L141-L161)
- 电球脱离黄莺后由自身更新。高度严格小于 0.1 才着地，停止物理，开 18 帧的电伤窗口。以当时落点宽筛，再严格查距小于 1.5 加候选碰撞半径，并通过战斗和目标门。成功走到这一分支的候选会被标记，每球最多处理同一目标一次。`electrocute` 也由电球即时派送，电免疫目标仍会收到事件。 [落地与目标窗](../../../raw/current/scripts/prefabs/wagdrone_projectile.lua#L62-L139) · [原版过滤](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L3-L11) · [电球接线](../../../raw/current/scripts/prefabs/wagdrone_projectile.lua#L236-L250)
- 基础伤害 30，具 `electricdamageimmune` 或绝缘装备者走 0.5 倍基础且跳过通用电倍率；其余按通用电伤乘 `1.5 + 湿度倍率`，干燥 45、满湿 75，之后仍有普通战斗结算。黄莺只是发射者，死亡命名覆盖由电球设置。完整载体见[[reference/prefabs/wagboss_missile_target_fx|无人机电球和电束]]。 [伤害参数](../../../raw/current/scripts/tuning.lua#L8709-L8711) · [电伤倍率](../../../raw/current/scripts/tuning.lua#L659-L660) · [免疫定义](../../../raw/current/scripts/componentutil.lua#L22-L24) · [通用伤害](../../../raw/current/scripts/components/combat.lua#L1196-L1218) · [显示名覆盖](../../../raw/current/scripts/prefabs/wagdrone_projectile.lua#L236-L247)

## 验证记录

- Steam build 26474873 静态核对启停、状态图主要帧、瞄点、发射与电伤边界，未实测客户端同步、引擎碰撞或湿度实战伤害。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
