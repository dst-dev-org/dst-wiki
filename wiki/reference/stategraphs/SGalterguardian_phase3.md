---
title: "天体英雄第三阶段状态图（SGalterguardian_phase3）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "召唤圈、启迪陷阱、两式激光和近刺按冷却、在册陷阱及距离竞争。激光第 21 帧锁点，死亡第 65 帧掉落，动画结束才留下剧情宝球。"
aliases: ["SGalterguardian_phase3", "天体英雄三阶段状态图", "天体英雄激光锁点", "天体英雄启迪陷阱", "天体英雄三阶段死亡"]
tags: [state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGalterguardian_phase3.lua", "prefabs/alterguardian_phase3.lua", "components/combat.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄第三阶段状态图（SGalterguardian_phase3）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#注册与构造|普通第三阶段]]主模拟装入本图。[[reference/mechanisms/ai/alterguardian_phase3brain|行为树]]负责请求攻击、回位与闪避，状态图负责招式分流、保存目标位置和真正执行。[装配](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L397-L427) [事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L19-L48)
- `doattack` 要求存活、未忙碌及有效的事件目标。召唤优先查无召唤冷却且到目标的距离平方小于 364。让位后，只有陷阱冷却已结束、在册陷阱不多于 4、且 `geyser` 未登记或本体到记录点的距离平方小于 72 才选陷阱。其后距离严格大于 3.5 时随机选三束或横扫激光，否则近刺。[分支](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L5-L48) [默认调值](../../../raw/current/scripts/tuning.lua#L6203-L6227)

## 关键流程

| 入口／条件 | 当前步骤与结果 | 后续／中断／清理及证据 |
|---|---|---|
| `atk_stab` | 起手开启普攻冷却，第 29 和第 45 帧调用近刺。该态未把传入对象存入 `statemem.target`，近刺 helper 传空值给战斗组件，由组件回取出手时的当前目标。 | 动画结束进攻击后闲置，受击或死亡若提前切走本态，余下帧随状态退出而取消。[近刺 helper](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L289-L291) [近刺帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L417-L442) [战斗回取](../../../raw/current/scripts/components/combat.lua#L1059-L1076) |
| `atk_summon_pre → atk_summon_loop → atk_summon_pst` | 前摇建立或复用召唤圈及[[reference/prefabs/alterguardian_summon_fx|召唤光柱]]，环态持续检查附近目标并按时间发出弹幕。 | 结束进入 `atk_summon_pst` 后启动召唤冷却。提前退出召唤链也走圈体和光柱的收尾通知。[创建／清理](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L222-L245) [状态时序](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L444-L562) |
| `atk_traps` | 进态另设 15 秒状态超时。状态留到第 44 帧才首次调用 Prefab 的 `DoTraps` 并启动 `traps_cd`，第 54 帧调用第二次并扩大落点范围。`DoTraps` 筛玩家和落点来调度陷阱投射物。 | 选招用该宿主的 `_traps` 名册数，实际投射仍取执行时的位置。陷阱登记及存档归[[reference/prefabs/alterguardian_phase1#普通路线的换相掉落与残骸|主体页]]。[陷阱态](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L565-L645) [筛选、生成和登记](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L140-L215) |
| `atk_beam` 或 `atk_sweep` | 两式进态皆保存事件目标，第 21 帧若目标仍有效便保存其坐标并释放目标引用。三束在第 35 帧按保存点发射，缺坐标时沿本体朝向取替代点。横扫在第 37 帧传保存点给扫描函数，没有保存点时按当时朝向与基础距离生成。额外扫线取决于保存点及与本体的距离。 | 锁点后换目标或移动不会更新保存点。每个激光的实际命中由所生成的激光体结算。[三束](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L648-L716) [横扫](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L768-L825) [扫线生成](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L146-L203) |
| `death` | 进态关闭三阶段乐章，第 65 帧按 `_loot_dropped` 去重后散落战利品。 | 动画结束生成 `alterguardian_phase3deadorb` 后移除战斗宿主，剧情取球与尸体采掘仍有后续结算。[死亡和动画结束](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L876-L958) [[reference/prefabs/alterguardian_phase1#普通路线的换相掉落与残骸|后续结算]] |

## 验证记录

- Steam build 26474873 静态核对三阶段装配、选招与执行门禁、激光锁点、死亡到剧情宝球的时序。激光实体的伤害细节与陷阱实际投放场景未运行核验。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
