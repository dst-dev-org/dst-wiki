---
title: 猎犬蝙蝠行为树（bat_bossbrain）
created: 2026-11-22
updated: "2026-12-20"
type: mechanism
summary: 查猎犬蝙蝠的嚎叫节流、近身扑帽、酸浸觅食及潮内外归巢门禁。
aliases: [bat_bossbrain, 猎犬蝙蝠行为树, 猎犬蝙蝠何时嚎叫, 猎犬蝙蝠归巢, 猎犬蝙蝠偷硝石]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bat_boss.lua, brains/bat_bossbrain.lua, behaviours/minperiod.lua, behaviours/chaseandattack.lua, components/acidbatwavemanager.lua, components/locomotor.lua, stategraphs/SGbat.lua, behaviourtree.lua, actions.lua, bufferedaction.lua, components/inventory.lua, components/thief.lua, tuning.lua, behaviours/wander.lua, components/knownlocations.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬蝙蝠行为树（bat_bossbrain）

## 快速判断

- [[reference/prefabs/bat_boss|猎犬蝙蝠]]装 `bat_bossbrain`。普通形态的两层优先节点周期均 0.25 秒，带 `jumping` 时挡住内层。内层先避险、再嚎叫和战斗、再吃食和归巢。实际出手和嚎叫结算在[[reference/stategraphs/SGbat|共享状态图]]。[装配](../../../../raw/current/scripts/prefabs/bat_boss.lua#L526-L540) [普通树](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L179-L220)

## 关键流程

| 情况 | 决策及门禁 |
|---|---|
| 嚎叫和攻击 | 有战斗目标且 `NumBatsToSpawn()` 至少为 2 时，才可派 `dohowl`。`MinPeriod` 允许初次立即尝试，从上次子节点成功起至少隔 15 秒，计的是事件派发而非实际召出。战斗并行尝试 60 秒、40 距离的追击，以及扑咬事件。后者要求无攻击冷却、无 `busy`、无 `chompcd`，且当时战斗目标严格在 4 内。它发送 `doattack`，实际走哪种攻击由状态图再选。追击节点先执行，若它失败，当次并行节点直接失败，后面的扑咬检查不会执行。[数量门槛](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L134-L136) [事件与优先级](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L178-L201) [节流](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29) [距离和时长](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L6-L9) [追击终止](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115) [参数](../../../../raw/current/scripts/tuning.lua#L9650-L9664) [并行失败](../../../../raw/current/scripts/behaviourtree.lua#L661-L675) [二次选择](../../../../raw/current/scripts/stategraphs/SGbat.lua#L81-L130) |
| 吃食与硝石 | 战斗让位后，酸浸先尝试直接吃地上食物，失败再偷硝石，随后还有通用吃食节点。食物搜索为半径 30，不忙且不在 `doing`，要求可通行、可吃，普通至少存在 8 秒、酸浸至少 1 秒。偷窃分支不忙才扫玩家和容器，玩家须在有效地面，合并主栏与装备背包候选，普通容器另扫自身槽位。缓冲时记录持有者，执行前要求持有者相同且物品仍被持有。`STEAL` 按当时的持有者分派，重验猎犬蝙蝠到硝石的距离严格小于 4。库存或容器可防偷，通过后根据持有者类型可先尝试攻击，再尝试掉出物品。锁槽可阻止掉出，即使这一支仍报告偷取成功。[地面食物](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L6-L9) [食物判定](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L32-L46) [偷取与先吃后偷](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L49-L132) [根顺序](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L202-L216) [偷取执行](../../../../raw/current/scripts/actions.lua#L812-L829) [缓冲验证](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) [偷取结果](../../../../raw/current/scripts/components/thief.lua#L15-L58) [锁槽](../../../../raw/current/scripts/components/inventory.lua#L721-L731) |
| 两条归巢路 | 正常等 `iscaveday`。酸浸且在蝠群追踪表内的个体跳过这一分支，但仍可走下一条，仅检查被跟踪且满足从初始化或上次成功起的 60 秒节流。动作需有家且家有 `childspawner`。被跟踪且距家严格超过 30 时会设置 `do_not_locomote`，让状态图走第 51 帧结算的飞离路径。普通形态兜底游荡以 `knownlocations` 的 `home` 为中心，选方向时距家超过 40 就往回走。两种形态初始化时都以当前位置补记 `home`，已有坐标则保留。[记家](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L223-L225) [取点](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L138-L148) [判断回程](../../../../raw/current/scripts/behaviours/wander.lua#L86-L120) [保留旧点](../../../../raw/current/scripts/components/knownlocations.lua#L61-L69) [根和两个分支](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L202-L220) [动作设置](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L16-L30) [节流](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L29) [居巢及距离](../../../../raw/current/scripts/tuning.lua#L995-L996) [飞离派发](../../../../raw/current/scripts/stategraphs/SGbat.lua#L23-L39) [飞离帧](../../../../raw/current/scripts/stategraphs/SGbat.lua#L461-L476) |

同一 Brain 读 `shadowthrall` 切到枯萎猎犬蝙蝠专用树。该分支换成低血量且有敌、无分身和无待分身标志时请求 `doclone`，之后追击和扑咬，绕分身游荡。普通形态的嚎叫、觅食和归巢条件不走这棵树。[暗影树](../../../../raw/current/scripts/brains/bat_bossbrain.lua#L138-L177) [血量门槛](../../../../raw/current/scripts/tuning.lua#L9667-L9673)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。两种猎犬蝙蝠都补记家点，普通形态游荡超过 40 时回头，枯萎形态仍绕分身游荡。仅静态核对，未实机测试。
- 源码审阅：Steam build 26474873 的普通分支、嚎叫节流、扑咬提议、酸浸候选及蝠群返家。
- 未覆盖：分身完整生命周期、逃逸路径的实际地形结果。游戏运行未执行。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
