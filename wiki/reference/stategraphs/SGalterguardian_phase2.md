---
title: "天体英雄第二阶段状态图（SGalterguardian_phase2）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "按目标地面、距离和冷却选择反船、旋转、召唤、尖刺或近劈，普通死亡第 44 帧结算并在第 10 秒进入下一阶段。"
aliases: ["SGalterguardian_phase2", "天体英雄二阶段状态图", "天体英雄旋转", "天体英雄尖刺帧", "天体英雄二阶段掉落"]
tags: [state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGalterguardian_phase2.lua", "prefabs/alterguardian_phase2.lua", "components/combat.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第二阶段状态图（SGalterguardian_phase2）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|普通第二阶段]]的主模拟宿主装入此图。[[reference/mechanisms/ai/alterguardian_phase2brain|行为树]]负责追击等候选，`doattack` 事件由状态图选招，实际判伤还需通过对应执行分支。[安装](../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L356-L371) [事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L8-L37)
- 近劈和尖刺的近身结算使用出手时的当前目标。旋转会保存传入目标以调整方向，仍用范围筛选独立判定周边对象。[近劈、尖刺](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L201-L275) [目标回取](../../../raw/current/scripts/components/combat.lua#L1059-L1076) [旋转执行](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L400-L474)

## 关键流程

| 入口／条件 | 当前步骤与结果 | 后续／中断／清理及证据 |
|---|---|---|
| `doattack` 保存的候选 | 活着、未忙碌且 `data.target` 有效才进入选招。按先后检查目标不在有效地面、旋转无冷却且距离严格小于 18、召唤无冷却、尖刺无冷却、距离严格小于 4.5。 | 分别进 `antiboat_attack`、`spin_pre`、`atk_summon`、`atk_spike`、`atk_chop`。条件均不满足时保持原状态。[事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L16-L36) [默认距离](../../../raw/current/scripts/tuning.lua#L6190-L6196) |
| `spin_pre → spin_loop → spin_pst` | 旋转前摇保存目标；循环根据目标调整方向，按定时窗口生成拖尾并对范围对象逐个判定。 | 退出旋转环时清马达速度覆盖、恢复地速倍率并停止移动，非超时退出还关闭循环音效。`spin_pst` 进态沿用传入速度继续移动并重启 `spin_cd`，第 8 帧仍以劈击范围加目标物理半径筛周边对象，按对象尝试击杀、破坏或攻击。第 11 帧停止移动，提前离态也会清理。[前摇](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L295-L397) [循环和退出](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L400-L503) [收尾](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L506-L579) |
| `atk_chop` 或 `atk_spike` | 近劈第 23 帧调用无显式目标的 `DoAttack`。尖刺进态起 `spike_cd`，第 28 帧尝试近身打击，第 32 帧调用 `DoSpikeAttack`，由宿主排尖刺轨迹。 | 尖刺超时切收尾。地面轨迹与命中调用有各自触发点，打击失手仍可走到第 32 帧。[近劈及尖刺帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L201-L275) [轨迹生成入口](../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L72-L105) |
| `atk_summon` | 第一轮进入开始召唤冷却，创建并复用[[reference/prefabs/alterguardian_summon_fx|召唤光柱]]。每轮第 23 帧试攻，第 28 帧执行召唤，第 32 帧按剩余次数决定是否重入。 | 正常链结束或中断退出均向还有效的光柱发 `endloop`，连续轮次保留光柱。[召唤与退出](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L582-L648) |
| `death` | 进态关当前乐章、移除碰撞并起 10 秒计时。第 44 帧依据 `_loot_dropped` 去重掉落。 | 超时发 `phasetransition`，Prefab 移除二阶段，生成第三阶段后建议旧目标并进 `spawn`。掉落标记随宿主存档。[死亡图](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L724-L792) [换相与存读](../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L232-L259) |

## 验证记录

- Steam build 26474873 静态核对二阶段装配、选招优先级、攻击与召唤关键帧、死亡掉落及换相。尖刺具体落点和反船命中边界未展开，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
