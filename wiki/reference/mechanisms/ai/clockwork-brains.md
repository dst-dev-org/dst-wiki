---
title: "发条骑士、主教与战车行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查发条生物等待齿轮交付、重选目标、闪避、跨平台追撞、跟随与归家。"
aliases: [knightbrain, bishopbrain, rookbrain, 发条行为树, 发条骑士闪避, 发条主教追击, 发条战车追撞, 发条归家, 发条等待齿轮]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/knightbrain.lua, brains/bishopbrain.lua, brains/rookbrain.lua, prefabs/knight.lua, prefabs/bishop.lua, prefabs/rook.lua, prefabs/clockwork_common.lua, simutil.lua, components/combat.lua, components/followermemory.lua, components/knownlocations.lua, stategraphs/SGknight.lua, stategraphs/SGbishop.lua, stategraphs/commonstates.lua, behaviours/chaseandattack.lua, behaviours/chaseandram.lua, behaviours/runaway.lua, behaviours/follow.lua, behaviours/faceentity.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 发条骑士、主教与战车行为树

## 快速判断

- [[reference/prefabs/clockworks|六种发条活体]]按三类型实装 `knightbrain`、`bishopbrain`、`rookbrain`。三树都把惊慌和电围栏避让放在等待递物与追敌前，归家及跟随在战斗后。攻击请求最终由[[reference/stategraphs/SGclockworks|三张状态图]]结算。[骑士顺序](../../../../raw/current/scripts/brains/knightbrain.lua#L326-L358) [主教顺序](../../../../raw/current/scripts/brains/bishopbrain.lua#L56-L73) [战车顺序](../../../../raw/current/scripts/brains/rookbrain.lua#L71-L95)

## 共享等待、索敌与归家

- 等递物分支要求无领队。有最近受击时间时，还须距该时刻严格超过 3 秒。候选为 20 内按距离排序、正在对自己准备 `USEITEMON` 的玩家，既可来自其缓冲动作，也可在无缓冲动作时读远程交互。旧对象还在交易且距严格小于 10 则保留，否则重新找，若换人以一轮成功给树留下切换时间。面向节点先停步，有 `canrotate` 才转身。实际齿轮动作成功仍由活体与物品门禁判断。[等待与切换](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L336-L405) [面向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)
- 三厂主动重选每 3 秒检查。骑士半径 10，主教和战车 12；自身离家已达到该半径、正跟玩家或有领队记忆便不主动找敌。搜索排棋子及机器人一方的 `chessbff`，对 `chessfriend` 要求进半半径，最后校验可攻击及盟友关系。受击会尝试设敌；未跟随玩家的发条忽略未跟随玩家的其他棋子打自己，其他施害者可由这类发条建议给野生同类，分享基准距离 40 由战斗组件再套季节修正、上限 5 次成功建议。留敌通常要求距家或无家时距自己严格小于 40，原先就是盟友的目标可保留，后来才成为盟友的被拒；战车醒着且带 `running` 标记时跳过这层留敌规则。[三厂装配](../../../../raw/current/scripts/prefabs/knight.lua#L82-L84) [骑士轮询](../../../../raw/current/scripts/prefabs/knight.lua#L123-L129) [主教轮询](../../../../raw/current/scripts/prefabs/bishop.lua#L243-L249) [战车轮询](../../../../raw/current/scripts/prefabs/rook.lua#L50-L57) [战车装配](../../../../raw/current/scripts/prefabs/rook.lua#L189-L196) [距离常量](../../../../raw/current/scripts/tuning.lua#L593-L617) [共享判定](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L64-L127) [留敌、受击与分享](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L146-L177) [入战时记录](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L227-L229) [建议计数](../../../../raw/current/scripts/components/combat.lua#L187-L238) [春季修正](../../../../raw/current/scripts/simutil.lua#L560-L562)
- 第一次收到模拟睡眠或唤醒时撤两监听，仅 `home` 尚无记录才记当时位置。跟着任何领队时，家位置回调返回空，失去记忆领队时按组件条件记新家。无敌人时三树距家严格大于 1 才派 `WALKTO`，骑士与主教带跑动意图派发，但两图的 `locomote` 只接步行，战车则直接派步行。通用睡眠要求距家严格小于 1、没战斗目标、未着火或冻结，并且 20 内无可见 `character`；有领队记忆时从该威胁查找排除玩家。[家、威胁与睡眠](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L3-L62) [保留旧家坐标](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) [骑士步态](../../../../raw/current/scripts/stategraphs/SGknight.lua#L11-L22) [主教步态](../../../../raw/current/scripts/stategraphs/SGbishop.lua#L4-L15) [图内移动分派](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407) [失去领队回调](../../../../raw/current/scripts/prefabs/clockwork_common.lua#L271-L277) [记忆组件门](../../../../raw/current/scripts/components/followermemory.lua#L178-L191) [骑士归家](../../../../raw/current/scripts/brains/knightbrain.lua#L32-L40) [主教归家](../../../../raw/current/scripts/brains/bishopbrain.lua#L20-L28) [战车归家](../../../../raw/current/scripts/brains/rookbrain.lua#L23-L31) [骑士家距](../../../../raw/current/scripts/brains/knightbrain.lua#L63-L66) [主教家距](../../../../raw/current/scripts/brains/bishopbrain.lua#L51-L54) [战车家距](../../../../raw/current/scripts/brains/rookbrain.lua#L62-L65)

## 三树的战斗与跟随差异

| 行为树 | 优先级与边界 |
|---|---|
| `knightbrain` | `jumping` 期间整个内层树不运行。普通或损坏骑士的追击基准是 10 秒、距目标达到 20 放弃；有目标且攻击冷却时改走闪避，给受击恢复写入 2 秒。闪避候选是有效的当前目标且水平距严格小于 5，运行中距离严格大于 8 就结束。并行树里有 `TryJoust`，六候选的骑士不挂 `canjoust`，这条长枪派发属于活动骑士。[冷却、闪避和长枪入口](../../../../raw/current/scripts/brains/knightbrain.lua#L63-L109) [参数](../../../../raw/current/scripts/brains/knightbrain.lua#L10-L20) [根树](../../../../raw/current/scripts/brains/knightbrain.lua#L291-L342) [逃离候选](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L125) [水平距](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) [受击恢复值](../../../../raw/current/scripts/tuning.lua#L593-L600) |
| `bishopbrain` | 直接用 `ChaseAndAttack` 步行追敌，基准时间 60 秒、放弃距离 40，无冷却闪避分支。骑士与主教空闲时可面向领队，其后才尝试面向 14 内合格玩家，继续面向要求严格小于 16 且仍无 `notarget`，最后停步。[参数和盯人](../../../../raw/current/scripts/brains/bishopbrain.lua#L8-L37) [主教树](../../../../raw/current/scripts/brains/bishopbrain.lua#L56-L73) [骑士盯人](../../../../raw/current/scripts/brains/knightbrain.lua#L42-L60) [骑士收尾](../../../../raw/current/scripts/brains/knightbrain.lua#L355-L389) [通用追击放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L117) |
| `rookbrain` | 优先 `ChaseAndRam`，无目标时这节点会失败，冷却中的有目标且无领队才闪避（进入距 <5、结束距 >8）。跑向目标前检查双方平台，有 embarker 就比较，即使冲锋时临时禁跳也一样；异平台用步行移向目标点，正在跑则先停并将节点判失败。同一次评估仍会继续走后续代码：若角差 >60°，且距敌至少 10 或战车本身在平台上，就会再次停步并向状态图请求强制攻击。该越敌分支未检查同平台，实际出手由状态图决定。非预警阶段的普通攻击尝试只在同平台。追撞离本轮起点达到 25 或计时严格超过 5 秒中止，此分支也只在同平台请求强制攻击。无领队的战车离家 >1 时不取玩家面向，面向玩家的查找／保留参数为 16／18。[树与面向](../../../../raw/current/scripts/brains/rookbrain.lua#L10-L48) [节点顺序](../../../../raw/current/scripts/brains/rookbrain.lua#L71-L95) [平台判断](../../../../raw/current/scripts/behaviours/chaseandram.lua#L33-L64) [转向、追撞及停止](../../../../raw/current/scripts/behaviours/chaseandram.lua#L82-L149) [闪避起停](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L125) [安全距离](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L180) |

- 三者对当前领队的跟随参数均为 5／7／12，战车向跟随节点传入不可跑，其余保留默认移动请求参数。只有开启平台跳跃才比较是否异平台；在同平台的普通判距中小于 5 后退、严格大于 12 才接近，异平台可直接尝试接近。已在接近时，达到同平台且小于 7 才结束该分支。[骑士跟随](../../../../raw/current/scripts/brains/knightbrain.lua#L297-L299) [派发](../../../../raw/current/scripts/brains/knightbrain.lua#L355-L358) [主教](../../../../raw/current/scripts/brains/bishopbrain.lua#L63-L69) [战车](../../../../raw/current/scripts/brains/rookbrain.lua#L84-L91) [跑速默认](../../../../raw/current/scripts/behaviours/follow.lua#L20-L35) [距离及平台](../../../../raw/current/scripts/behaviours/follow.lua#L75-L139)

## 验证记录

- 源码审阅为 Steam build 26474873，核三树的装配和共享等待、重选、留敌、归家、追撞、闪避及跟随的可执行门。未展开马年骑士分组座位、通用寻路细节或运行实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
