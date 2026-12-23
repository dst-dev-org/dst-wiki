---
title: "火药猴行为树（powdermonkeybrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查火药猴战斗、搭船、开炮和干扰设施的优先级，以及拾物、搜箱、偷窃、送礼和归巢的门禁。"
aliases: ["powdermonkeybrain", "火药猴行为树", "火药猴偷东西", "火药猴抢劫", "火药猴回猴屋"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/powdermonkey.lua", "brains/powdermonkeybrain.lua", "behaviours/runaway.lua", "entityscript.lua", "bufferedaction.lua", "components/crewmember.lua", "components/piratespawner.lua", "components/thief.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火药猴行为树（powdermonkeybrain）

## 快速判断

[[reference/prefabs/powder-monkeys|火药猴]]的根节点重评参数为 0.25 秒。顺序是惊慌、电围栏避险、猴屋燃烧惊慌、弃船、受击后逃跑、追击、开炮或就位、划船、撤回登记船和牵引、干扰设施、给女王礼物、带货归巢、劫掠、夜间返家、采蕉及游荡。船员身份是场景装配，部分分支共用于猴屋猴和船员。提交帧见[[reference/stategraphs/SGpowdermonkey|火药猴状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/powdermonkey.lua#L325-L332) · [根顺序](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L610-L672)

## 逃跑、弃船与船上行动

- 有战斗目标和 `hit` 计时才进受击后逃跑分支。该节点直接取当前战斗目标，要求目标有效且初始距离严格小于 5。有可回的家时优先尝试回家，否则逃到与猎手距离严格大于 10。追击用 10 秒、30 距离参数，要求未在战斗冷却或 busy，撤退时只追还在己方登记船上的目标。拾物排除式读取 `bufferedaction.id`，通用缓冲构造存的是 `action`，通常的拾物缓冲不会靠该字段比较被拦。 [参数和逃跑门](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L9-L18) · [当前目标](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L602-L633) · [逃跑取目标及结算](../../../../raw/current/scripts/behaviours/runaway.lua#L120-L182) · [距离比较](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [追击门](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L344-L368) · [缓冲字段](../../../../raw/current/scripts/bufferedaction.lua#L2-L20)
- 当前平台实体的生命组件判死时，直接写弃船标记。另一路先要求猴有船员组件、登记船为空或失效、自己仍站在某个平台。在这些条件下，只要已标记无物可偷，或主槽的非私人物品按堆叠合计超过 3 件，也写弃船标记。已标记且仍站在平台时围船心找弃船点，至多检查 16 个方向；检测点在提交的内圈点上再加一次径向偏移，全部失败仍提交最后的内圈点。 [计数与弃船](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L370-L424)
- 炮位来自登记船炮表，或无登记船时搜周围 25；再在周围 25 内为炮找船，排己方船，要求炮到船严格小于 25 且无 `monkey_biz`。开炮还要求猴距炮严格小于 2、炮看船和看猴的夹角至少 90 度，候选阶段就将炮朝目标旋转并附加从 -30 到不足 30 度的散布。准备就位分支虽对非船员传 45 度，选炮函数没有读其 `arc` 参数。 [配对、就位与开炮](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L517-L599)
- 划船要求实际在登记船、非 busy 且船员组件允许。初选地点优先船缘以内 0.35，没有地形偏移点则查船心；检查点周围 1.3 有阻挡就换，最多 9 次，合格后缓存。[[reference/mechanisms/ai/primematebrain#划船与平台内活动|大副划船]]也经过登记船和 `Shouldrow` 门禁，另用自己的选点逻辑。撤退时跟随登记船，后续牵引阈值传 4／2。干扰设施要求无 busy 或 `reactiondelay` 且登记船有控制器，在猴周围 10 查未被预约的结构，先登记再针对升起的锚、降下的反向帆、升起的普通帆提出降锚、升帆或锤击。火药猴清理设施预约的函数在有关动作帧、离船员和本体移除时调用。 [划船点](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L44-L92) · [船员划船门](../../../../raw/current/scripts/components/crewmember.lua#L33-L56) · [撤回](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L628-L652) · [设施候选](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L94-L174) · [清预约](../../../../raw/current/scripts/prefabs/powdermonkey.lua#L145-L155) · [移除](../../../../raw/current/scripts/prefabs/powdermonkey.lua#L198-L207) · [离船员](../../../../raw/current/scripts/components/piratespawner.lua#L164-L175)

## 地面拾取、搜箱、偷窃与藏货

1. 劫掠要求非 busy、受击计时已停、库存未满。已有目标且战斗就绪时不搜，船员站在己方船而船无目标时也不搜。先在 15 内找可拾可装容器、未被持有、非活木斧且不在海上的地面物品，优先生熟洞穴香蕉，其余取筛后首项。 [门禁与地面候选](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L186-L242)
2. 没有地面候选，有登记船控制器才在 10 内挑非空、无 `outofreach` 且未被预约的箱子，交给 `EMPTY_CONTAINER`。地面和箱子都未返回动作之后，女王的 `right_of_passage` 才能阻止下一步的角色偷窃并标记无物可偷。 [箱子条件](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L113-L119) · [分支顺序](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L248-L289)
3. 再要求猴没有战斗目标，才找 10 内有非禁偷主槽物品、可索敌的非猴角色。双方都在平台上时，平台中心距最多为两船半径之和加 4。实际 `STEAL` 第 14 帧还要求猴、对象距离严格小于 4，执行器查防偷库存并再选物，使其往猴的方向掉落。该请求没有武力标志，猴可在后来通过拾取取得掉物。 [角色候选](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L289-L342) · [动作距离](../../../../raw/current/scripts/actions.lua#L812-L829) · [防偷与掉出](../../../../raw/current/scripts/components/thief.lua#L11-L37)

无船员组件且女王非 busy，库存有礼物标签才请求送礼。藏货候选要求有完好的家和至少一件非香蕉、非私人物品，向猴屋发 `GOHOME`；夜间返家另要求无战斗目标。采蕉倒查 15 内存在可摘的香蕉丛后，却把列表第一项交给 `PICK`，实际对象可能与通过检查的香蕉丛不同。游荡中心取当前平台或已知家点，船上边界取平台半径减 0.3，其他使用 20。 [送礼、归巢与采蕉](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L438-L509) · [游荡参数](../../../../raw/current/scripts/brains/powdermonkeybrain.lua#L9-L41)

## 验证记录

- Steam build 26474873 静态核对实际根节点、候选和重要动作门禁。女王回礼、海盗船自动控制和各类船设施的工作回调由各自入口承接，未做行为仿真。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
