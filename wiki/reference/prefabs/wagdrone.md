---
title: "黄莺与螨地爬（wagdrone_flying、wagdrone_rolling）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查黄莺与螨地爬如何部署、被战争瓦器人接管、转为残骸，以及螨地爬的收编和维修。"
aliases: [wagdrone_flying, wagdrone_rolling, 黄莺, 螨地爬, 瓦格斯塔夫无人机, 战争瓦器人接管无人机, 螨地爬残骸修理, wagdrone_rolling_fancy, wagdrone_rolling_fire, wagdrone_rolling_spikey]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wagdrone_flying.lua, prefabs/wagdrone_rolling.lua, prefabs/wagdrone_common.lua, prefabs/wagdrone_parts.lua, prefabs/wagboss_robot.lua, prefabs/gestalt_cage.lua, brains/wagstaff_npcbrain.lua, brains/wagdrone_rollingbrain.lua, stategraphs/SGwagboss_robot.lua, stategraphs/SGwagdrone_flying.lua, stategraphs/SGwagdrone_rolling.lua, components/wagpunk_arena_manager.lua, components/knowndynamiclocations.lua, components/commander.lua, components/combat.lua, tuning.lua, languages/chinese_s.po, prefabs/skinprefabs.lua, prefabskins.lua, prefabskin.lua, skins_defs_data.lua, prefabs/reskin_tool.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 黄莺与螨地爬（wagdrone_flying、wagdrone_rolling）

## 快速判断

| 注册 | 实装与职责 |
|---|---|
| `wagdrone_flying` 黄莺 | [[reference/stategraphs/SGwagdrone_flying|黄莺状态图]]控制起降和电球，战争瓦器人供给移动点与出手事件。工厂不挂 Brain、战斗或生命组件，移动速度参数 7。 [译名](../../../raw/current/scripts/languages/chinese_s.po#L354229-L354232) · [装配](../../../raw/current/scripts/prefabs/wagdrone_flying.lua#L244-L272) · [速度](../../../raw/current/scripts/tuning.lua#L8709) · [宿主驱动](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L45-L107) |
| `wagdrone_rolling` 螨地爬 | [[reference/stategraphs/SGwagdrone_rolling|螨地爬状态图]]按状态装卸[[reference/mechanisms/ai/wagdrone_rollingbrain|专属行为树]]。滚动冲撞，固定时可连电束。生命上限 280、最低 1、跑速参数 9、滚动基础伤害 50。 [译名](../../../raw/current/scripts/languages/chinese_s.po#L354239-L354242) · [脑开关](../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L102-L104) · [行为树入口](../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L273-L290) · [装配](../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L188-L227) · [参数](../../../raw/current/scripts/tuning.lua#L8698-L8705) |

两者是独立注册，初始图态都是 `off_idle`。部署入口见[[reference/prefabs/gestalt-cage|幻灵捕获机]]，战场推进见[[reference/components/wagpunk_arena_manager|场地管理器]]。电球、连线的伤害载体另见[[reference/prefabs/wagboss_missile_target_fx|无人机电场与场地特效]]，滚动碰撞火花见[[reference/prefabs/wagdrone_rolling_collide_small_fx|碰撞特效]]。[[reference/prefabs/wx78-scout-and-shadow-drones|WX-78 无人机]]有独立注册及驱动。 [图初态](../../../raw/current/scripts/stategraphs/SGwagdrone_flying.lua#L724) · [滚动图初态](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L1321)

## 布置、控制和释放

- 场地进度和标记允许时，一级装载笼部署螨地爬、二级部署黄莺，生成后只登记到场地管理器。瓦格斯塔夫也可把对应机位标记换成同样两种实体并登记。场地登记维护计数及移除监听。无人机的战斗指挥则在战争瓦器人的士兵名册。 [放置回调与标记](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L346-L364) · [一级产物](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L391) · [二级产物](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L512) · [NPC 放置](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L144) · [场地登记](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L439-L448)
- 战争瓦器人接管时在半径 40 查 `wagdrone`，场内改以场心为中心并过滤场外。排离场、可锤残骸、耗尽及 `NOCLICK`。入队先去掉残骸和友方配置，跟踪指挥者并换红灯；`HackDrones` 在入队前取耐久百分比（若有），入队后仍由 `HackDrones` 用该值写生命比例。处理完候选后给全体发 `activate`。离队清引用和红灯，发 `deactivate` 并清滚动移动指令。只收到指挥者移除监听时，该监听自身仅清引用与红灯。 [接管筛选](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L243-L265) · [入队、离队与监听](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L72-L110) · [队伍事件](../../../raw/current/scripts/components/commander.lua#L95-L124)
- 战争瓦器人为两队分别开更新函数。黄莺由宿主直接发环绕坐标，交战期间约每 4 至不足 6 秒给全体发 `doattack`，各台仍要过状态图门。螨地爬的环绕点写到 `dest`，交战且在册滚动机多于一台时由宿主加发定置／回滚事件。 [黄莺调度](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L45-L109) · [滚动机调度](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L111-L188) · [按名册开关](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L190-L241)
- 黄莺缺少普通攻击所需的战斗目标组件。螨地爬受击降到生命下限可进入损坏态，并有恢复路径。两种无人机经 `ChangeToLoot` 配成可锤残骸后，共用同一锤拆掉落表。首领死亡演出第 15 帧释放仍在册机，第 159 帧还回查附近符合筛选的非在册机。释放调用 `ChangeToLoot`，去掉友方及任务限制配置并请求关机。残骸的 `workable` 要等机体关机空闲才可实际锤；掉落可包括陀螺传导核心、齿轮、晶体管及废料。存档记录 `isloot` 后可恢复残骸配置。共用 `despawn` 则是另一条链：离屏即删，清醒禁止存档并安排状态图收场，若先离屏也直接移除。 [普通攻击目标门](../../../raw/current/scripts/components/combat.lua#L1059-L1070) · [损坏入口](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L50-L65) · [损坏恢复](../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L610-L625) · [两次释放帧](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2010-L2034) · [释放筛选](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L267-L295) · [锤击与掉落](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L125-L169) · [退场](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L61-L70) · [黄莺存读](../../../raw/current/scripts/prefabs/wagdrone_flying.lua#L157-L174) · [螨地爬存读](../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L112-L131)

## 螨地爬收编与修理

- [[reference/prefabs/wagdrone-parts|陀螺传导核心]]的候选界面查 `wagdrone` 和锤拆／库存件标签。服务端使用再查有效、可持久化及精确 `wagdrone_rolling`。因此黄莺残骸可入候选但不能收编。螨地爬无耐久组件就地改为友方，有耐久且未满就补满，两种都耗一个核心。满耐久仍返回成功并不扣。 [核心执行与候选](../../../raw/current/scripts/prefabs/wagdrone_parts.lua#L13-L37)
- 友方保留原注册，换成库存件、2000 次耐久和动态部署点，不接玩家领袖。生命重定向对负变化按最大生命折算，至少扣一次，回调总返回真，生命变化不再下传。拾取清部署点并强制关机；放地且还有用量才更新部署点并开机；浮起或耗尽会清点并请求关闭，耗尽仍保留友方配置。修满后若未被持有且不在漂浮，会补缺失部署点并请求开机。 [受伤换用量](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L173-L218) · [动态点记忆](../../../raw/current/scripts/components/knowndynamiclocations.lua#L22-L34) · [友方改造](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L220-L253) · [浮起接线与友方读档](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L265-L286) · [用量](../../../raw/current/scripts/tuning.lua#L8698-L8705)

## 螨地爬皮肤

三项注册的 `base_prefab` 均为 `wagdrone_rolling`，也都在该宿主的 `PREFAB_SKINS` 组中。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13884-L13912) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2104-L2109) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L411750-L411762)

| 简中名 | 皮肤键 |
|---|---|
| 镀金螨地爬 | `wagdrone_rolling_fancy` |
| 烈火螨地爬 | `wagdrone_rolling_fire` |
| 尖刺螨地爬 | `wagdrone_rolling_spikey` |

应用走 `basic_init_fn`，换主体 build；有 `inventoryitem` 时一并改库存图，清除时恢复。核心收编在原地给同一个螨地爬补 `inventoryitem`，图标取当时的 `GetSkinName()`。捕获机与瓦格斯塔夫的普通部署调用都未传入皮肤。[应用及清除](../../../raw/current/scripts/prefabskin.lua#L1723-L1724) · [通用函数](../../../raw/current/scripts/prefabskin.lua#L106-L142) · [收编](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L220-L235) · [捕获机](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L347-L352) · [NPC 部署](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L135)

三项都登记为 `Loyal` 并有受限 build，现有三个 `AddItemIDPairing` 调用均为注释。清洁扫把为玩家选择普通候选时检查 `CheckClientOwnership`，因此不能仅凭 `PREFAB_SKINS` 判断账号已拥有或正常部署会出现此皮肤。[受限 build](../../../raw/current/scripts/skins_defs_data.lua#L3573-L3575) · [镀金与尖刺 ID](../../../raw/current/scripts/skins_defs_data.lua#L9671-L9672) · [烈火 ID](../../../raw/current/scripts/skins_defs_data.lua#L9943) · [换皮候选](../../../raw/current/scripts/prefabs/reskin_tool.lua#L155-L189)

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验螨地爬皮肤的三项注册、简中名、库存图和账号选择条件。
- Steam build 26474873 静态核对两机注册、两个部署消费者、宿主接管与释放、存读档入口和核心修理。未展开整个战场和 WX-78 的技能或实机运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/mechanical-creatures-index|发条与机械生物]]。

