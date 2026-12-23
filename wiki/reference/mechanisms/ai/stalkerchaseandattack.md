---
title: StalkerChaseAndAttack 兼容节点
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
size_class: simple
summary: 解释旧追击节点固定的避让参数、与中庭行为树的区别以及父节点如何改写移动点。
aliases: [StalkerChaseAndAttack, ChaseAndAttackAndAvoid, 织影者绕门]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [behaviours/stalkerchaseandattack.lua, behaviours/chaseandattackandavoid.lua, brains/stalkerbrain.lua, prefabs/stalker.lua, components/combat.lua, stategraphs/SGstalker.lua]
reliability: verified
validation: source-reviewed
status: active
---

# StalkerChaseAndAttack 兼容节点

## 快速判断

- **适用范围**。旧类文件标记废弃，保留给模组兼容。本版 scripts 的 Lua 按模块名与类名检索，仅命中自身定义。要显式配置避让距离，用父类 `ChaseAndAttackAndAvoid`。[兼容层](../../../../raw/current/scripts/behaviours/stalkerchaseandattack.lua#L1-L9)
- **原版入口**。[[reference/mechanisms/ai/stalkerbrain|远古织影者]]的中庭分支直接调用父类，传入从 `entitytracker` 取门的函数和距离 6。根周期参数 0.5 秒，先检查失去战场、技能和吞食，再追击，之后才考虑门边待机。[宿主加载](../../../../raw/current/scripts/prefabs/stalker.lua#L80) · [安装](../../../../raw/current/scripts/prefabs/stalker.lua#L1503) · [距离](../../../../raw/current/scripts/brains/stalkerbrain.lua#L25) · [门](../../../../raw/current/scripts/brains/stalkerbrain.lua#L43-L45) · [中庭分支](../../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L563)

## 关键流程

### StalkerChaseAndAttack

旧构造在 `inst, findavoidanceobjectfn` 后插入固定 `avoid_dist = 6`，再顺传追击时限、放弃距离、攻击次数上限、新目标函数和步行开关。迁移到父类时要补上这一个位置，否则后面的参数会错位。[转发](../../../../raw/current/scripts/behaviours/stalkerchaseandattack.lua#L5-L9) · [父构造](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L1-L11)

1. `READY` 先校验目标，缺目标且给了回调才尝试另找。有避让回调就缓存避让对象。无战斗目标失败，有则开始计时并进入 `RUNNING`。运行时战斗目标丢失或失效会失败，目标有效但已死则成功，均清目标并停步。[启动和中断](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L37-L70)
2. 避让对象仍有效、比战斗目标更近且两方向夹角绝对值小于 45° 时，按夹角符号在避让点旁取偏移。6 用于计算侧向点，移动与放弃距离仍比较原战斗目标距离。节点可向改写后的点移动或请求朝向该点，攻击请求仍交给战斗组件。[改点与请求](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L72-L112) · [当前目标](../../../../raw/current/scripts/components/combat.lua#L829-L842) · [状态图全局入口](../../../../raw/current/scripts/stategraphs/SGstalker.lua#L130-L134)
3. 命中和落空事件都增加计数并重置追击时钟，停节点时解绑。若配置次数上限，达标先成功。否则达到配置的放弃距离或超过时限会放弃并失败。继续追击时请求休眠 0.125 秒。中庭直接调用未传这三项上限。[事件](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L13-L34) · [终止判据](../../../../raw/current/scripts/behaviours/chaseandattackandavoid.lua#L115-L128) · [实参](../../../../raw/current/scripts/brains/stalkerbrain.lua#L540)

## 验证记录

- 已核对旧构造、父节点状态与中庭原版调用。
- 未覆盖第三方模组、门边其他技能或最终命中结果。
- 未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 components/combat.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 1 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/behaviours-index|移动与追击行为节点]]。
