---
title: 洞穴蝙蝠行为树（batbrain）
created: 2026-11-22
updated: "2026-12-20"
type: mechanism
summary: 查洞穴蝙蝠的追击、归巢、吃食、酸浸后按队伍指令偷硝石或离开编队。
aliases: [batbrain, 洞穴蝙蝠行为树, 洞穴蝙蝠偷硝石, 洞穴蝙蝠归巢]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bat.lua, prefabs/cavelight.lua, brains/batbrain.lua, behaviours/chaseandattack.lua, behaviours/wander.lua, components/teamattacker.lua, components/knownlocations.lua, actions.lua, bufferedaction.lua, components/inventory.lua, components/thief.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴蝙蝠行为树（batbrain）

## 快速判断

- [[reference/prefabs/bat|洞穴蝙蝠]]主模拟挂 `batbrain`，两层优先节点周期都是 0.25 秒，`jumping` 时挡住内层树。惊慌和电围栏避险会离队。酸浸分支排在常规追击前面，具体偷取与出手帧见[[reference/stategraphs/SGbat|蝙蝠状态图]]。[装配](../../../../raw/current/scripts/prefabs/bat.lua#L253-L273) [优先顺序](../../../../raw/current/scripts/brains/batbrain.lua#L184-L222) [离队](../../../../raw/current/scripts/components/teamattacker.lua#L68-L84)

## 关键流程

| 情况 | 决策及门禁 |
|---|---|
| 酸浸时的队令 | 试酸浸分支时先调用 `JoinFormation()`。`HOLD` 找食，`ATTACK` 偷硝石，无队令则先找食、失败再偷。实际拿到动作才 `LeaveFormation()`，即暂不跟编队，成员仍在队。避险时的 `LeaveTeam()` 才离队。[分派](../../../../raw/current/scripts/brains/batbrain.lua#L148-L178) [根](../../../../raw/current/scripts/brains/batbrain.lua#L184-L209) [组件区分](../../../../raw/current/scripts/components/teamattacker.lua#L68-L84) |
| 进食与偷取 | 不忙才找食。库存中先找能吃的食物并发 `EAT`；没有再在 30 内找可通行点上的食物，普通至少存在 8 秒，酸浸至少 1 秒，派 `PICKUP`。偷硝石从 30 内在标签门禁内的玩家或容器找，逐个容器扫描。玩家库存分支要求玩家在有效地面，合并身穿背包与主栏的硝石候选；普通容器另扫自己槽位。随机选候选后排 `STEAL`，缓冲验证要求硝石仍被持有，且持有者等于派发时的记录。执行用当时持有者并重验距硝石严格小于 4。受害方的库存或容器也须通过防偷检查。根据持有者类型可先尝试攻击，再尝试掉出物品。有锁槽时即使报告偷取成功，硝石也可能仍在原处。[觅食](../../../../raw/current/scripts/brains/batbrain.lua#L44-L64) [偷取候选](../../../../raw/current/scripts/brains/batbrain.lua#L66-L146) [结算门禁](../../../../raw/current/scripts/actions.lua#L812-L829) [缓冲验证](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) [偷取结果](../../../../raw/current/scripts/components/thief.lua#L15-L58) [锁槽](../../../../raw/current/scripts/components/inventory.lua#L721-L731) |
| 追击与回巢 | 酸浸分支让位后可追击，参数为 60 秒、40 距离。`isday` 时正常返家要求有效 `homeseeker.home`、巢有 `childspawner` 且不在队。无队长才执行后备吃食、节流撤离和游荡。撤离用 60 秒 `MinPeriod`，`iscaveday` 时沿用返家，否则在半径 40 找首个 `batdestination`，该对象需已有子体生成器或 `hideout`，普通洞穴光是一个入口。[追击及返家顺序](../../../../raw/current/scripts/brains/batbrain.lua#L202-L220) [追击终止](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115) [两种归巢](../../../../raw/current/scripts/brains/batbrain.lua#L19-L42) [调值](../../../../raw/current/scripts/tuning.lua#L995-L996) [洞穴光](../../../../raw/current/scripts/prefabs/cavelight.lua#L208-L212) [hideout](../../../../raw/current/scripts/prefabs/cavelight.lua#L236-L244) |
| 游荡中心 | 初始化以当前位置补记 `home`，已有坐标则保留。`GetWanderPos` 返回这个坐标，无队长分支的 `Wander` 选方向时若离家严格超过 40 就向家点移动。队伍组件另可用 `home` 做离队牵引。[游荡中心取值](../../../../raw/current/scripts/brains/batbrain.lua#L180-L182) [初始化完成](../../../../raw/current/scripts/brains/batbrain.lua#L225-L227) [坐标写入](../../../../raw/current/scripts/components/knownlocations.lua#L61-L69) [游荡选择](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129) [队伍牵引](../../../../raw/current/scripts/components/teamattacker.lua#L60-L66) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。无队长的洞穴蝙蝠游荡时能取到家点，离家超过 40 时选择回程。仅静态核对，未实机测试。
- 源码审阅：Steam build 26474873 的优先级、编队切换、偷取与归巢候选、游荡坐标。
- 未覆盖：实际飞行寻路与团队指令轮换的完整周期。游戏运行未执行。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
