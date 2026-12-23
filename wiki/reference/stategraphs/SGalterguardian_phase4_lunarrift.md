---
title: "天体后裔状态图（SGalterguardian_phase4_lunarrift）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "后裔状态图负责冲刺与砸地连段、超新星蓄力及阶段清理。死亡按场地与进度分流，两路在自爆第 23 帧结算。"
aliases: ["SGalterguardian_phase4_lunarrift", "天体后裔状态图", "天体后裔砸地帧", "天体后裔超新星", "天体后裔自爆帧"]
tags: [state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGalterguardian_phase4_lunarrift.lua", "stategraphs/SGwagboss_robot.lua", "prefabs/alterguardian_phase4_lunarrift.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体后裔状态图（SGalterguardian_phase4_lunarrift）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|天体后裔]]在主模拟装入此图。[[reference/stategraphs/SGwagboss_robot#死亡结算与交接|战争瓦器人]]死亡时生成后裔并显式进 `spawn`，本图接手出场、攻击和自爆。[[reference/mechanisms/ai/alterguardian_phase4_lunarriftbrain|后裔行为树]]提供试攻及追击请求。[安装](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L1081-L1094) [机器人生产](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1980-L2001)
- 全局 `doattack` 只在无 `busy` 时交给 `ChooseAttack`。函数取事件目标，缺值时回用当前战斗目标，有效后先查超新星资格和冷却，再按档位给冲刺和砸地。连段预算耗尽时重置计数。受击硬直 `hit` 和嘲讽 `taunt` 在带 `busy` 时接管 `doattack`，事件带目标才存入状态记忆。`hit` 第 15 帧可用缓存目标重选招，`taunt` 第 80 帧优先使用已有砸地目标，否则才尝试用缓存目标选招。[全局分支](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L5-L49) [受击缓存与第 15 帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L483-L517) [嘲讽缓存与第 80 帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L527-L588) [档位](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L474-L527)

## 关键流程

| 入口／条件 | 当前步骤与结果 | 后续／中断／清理及证据 |
|---|---|---|
| `spawn` 出场 | 本体带 `noattack`，第 159 帧启常驻待机音，第 190 帧解除 `nointerrupt`。机器人在自己的第 159 帧给后裔开物理、点击和存档。 | 直接退出出场时开领域、等级 3 乐章并关镜头关注。经嘲讽离开出场时，这些由嘲讽分支衔接。[出场](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L413-L479) [嘲讽衔接](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L532-L610) [机器人交接](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2025-L2057) |
| `dash_pre → dash_loop → dash_pst` | 选招增加冲刺计数并传入候选目标，冲刺过程可按当前状态记录调整路径、对路过对象判伤。 | 冲刺后摇决定能否再接动作，按状态退出处理速度覆盖、碰撞与冲刺 FX，查三段具体回调。[前摇](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L784-L920) [循环与后摇](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L921-L1087) |
| `taunt → slam` | 第 34 帧释放目标引用并停止追踪，第 42 帧生成两侧地面 FX，第 43 帧做两侧首轮范围判定，第 44 帧沿用这批命中记录补扫。第 74／75 帧生成喷发与第二批 FX，第 76 帧重建判定记录再打两侧。 | 同一轮两侧共享去重表，第二批可重新命中第一批目标。第 43／76 帧提交后清可撤销对象的临时引用。演出参见[[reference/prefabs/alterguardian_laserscorch|砸地与喷发 FX]]。[AOE 助手](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L180-L214) [砸地时间轴](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L614-L777) |
| `supernova` 与爆发 | 必须有 `cansupernova` 且没有 `supernova_cd`。起手第 44 帧置混音标签，第 51 帧进入防死、不可打断阶段。进入蓄力重启冷却与连段计数，爆发环再次重启冷却并按范围处理伤害、持续灼烧和格挡来源。 | 初入爆发环先改成本招位面伤害执行一次判定，再恢复本体常规伤害。续环与退出分别维持或撤销防死、标签和混音。[选招](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L5-L14) [伤害助手](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L215-L248) [起手及蓄力](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1089-L1194) [爆发和收尾](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1239-L1363) [冷却调值](../../../raw/current/scripts/tuning.lua#L8754) |
| `death → quickdefeated` 或 `defeated → finale` | 已记录世界胜利、或死亡地点不在升起屏障的场地内时走短分支，首次满足地点门禁则走剧情，`finale` 挂接瓦格斯塔夫表现子体。 | 两路进 `selfdestruct`。第 23 帧结算掉落、停止领域并关存档，按当时场地和剧情子体分别发场地结束事件与永久胜利事件。常规动画结束移除本体，意外退出有子体、镜头、符号和音乐清理。[死亡择路](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1365-L1475) [剧情链](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1490-L1625) [自爆](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1629-L1699) |

## 验证记录

- Steam build 26474873 静态核对装配、出场分工、选招与关键伤害帧、超新星标签阶段及死亡双路。未运行游戏，未展开每个冲刺命中与混音边界。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
