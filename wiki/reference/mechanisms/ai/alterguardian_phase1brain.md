---
title: "天体英雄第一阶段与天体仇灵行为树（alterguardian_phase1brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "非翻滚充能时优先评估受伤护盾，再看当前战斗目标是否可攻击，最后选向目标偏移或绕出生点游荡。"
aliases: ["alterguardian_phase1brain", "天体英雄一阶段 AI", "天体仇灵 AI", "天体英雄开盾条件", "天体仇灵护盾条件"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/alterguardian_phase1brain.lua", "prefabs/alterguardian_phase1.lua", "stategraphs/SGalterguardian_phase1.lua", "behaviours/useshield.lua", "behaviours/standandattack.lua", "behaviourtree.lua", "components/combat.lua", "brain.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第一阶段与天体仇灵行为树（alterguardian_phase1brain）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|普通一阶段与天体仇灵]]共用该 Brain。主模拟共厂通过 `SetBrain` 安装，Brain 实际启动时建立树，初始化完成后记录 `spawnpoint`。攻击和护盾事件由[[reference/stategraphs/SGalterguardian_phase1|一阶段状态图]]消费。[模块导入](../../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L73) [共厂安装](../../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L414-L433) [共同工厂](../../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L498-L514) [仇灵包装](../../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L641-L643) [初始化](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L51-L82) [启动回调](../../../../raw/current/scripts/brain.lua#L205-L218)

## 关键流程

| 顺序 | 判定与动作 | 让位／重评 |
|---|---|---|
| 外层 `WhileNode` | 未带 SG `charge` 时才访问内层。 | 外和内层优先节点的配置重评周期均为 0.25 秒。`WhileNode` 每次被访问时重查，充能期间停掉内层决策。[建树](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L51-L75) [优先级重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L635) [门禁实现](../../../../raw/current/scripts/behaviourtree.lua#L768-L777) |
| 先尝试 `UseShield` | 默认累计受击伤害须**严格超过 2000**。节点排除装备代替承伤事件和冻结状态，带护盾或 `ignoredamageforshield` 时跳过累伤；本宿主参数禁用起火触发及敌对投射物单独触发。 | 进入节点运行时重置累伤并记时，送 `entershield`；运行超过 8.5 秒才有资格送 `exitshield`，期间受击不改这个时间。受电击时运行分支失败。SG 还要求生命高于最低值才接受开关盾。[参数与周期](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L11-L16) [建树与阈值](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L51-L64) [默认 2000](../../../../raw/current/scripts/tuning.lua#L6182-L6183) [受击过滤](../../../../raw/current/scripts/behaviours/useshield.lua#L27-L40) [条件与送事件](../../../../raw/current/scripts/behaviours/useshield.lua#L54-L166) [SG 门禁](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L89-L92) [开关盾事件](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L135-L149) |
| 次选 `StandAndAttack` | 需要已有战斗目标、`CanAttack` 通过且无冷却。节点再验证当前目标，停走、可旋转时朝向目标，调用 `TryAttack`。 | 当前目标消失或超时会清目标并失败。SG 接受事件后再按距离和冷却选翻滚或震地。[建树](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L55-L61) [节点](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L79) [战斗门](../../../../raw/current/scripts/components/combat.lua#L780-L795) [状态图选招](../../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L5-L17) |
| 后备 `Wander` | 有战斗目标则取消出生点中心约束，游荡方向取朝向目标的角度再加随机偏差。无目标时以 `spawnpoint` 为中心，传给 `Wander` 的半径为 60。 | 生效前仍需外层未在充能，优先分支可在重评时接管。[方向和建树](../../../../raw/current/scripts/brains/alterguardian_phase1brain.lua#L18-L75) |

## 验证记录

- Steam build 26474873 静态核对两位宿主的实际装配、护盾累计门槛、战斗请求与游荡回退。未游戏运行，未量测重评在具体帧中的时间抖动。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
