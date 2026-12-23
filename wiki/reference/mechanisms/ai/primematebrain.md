---
title: "大副行为树（primematebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查大副弃船、找补丁与漏口、跨船追击、划船和平台内游荡的条件与优先级。"
aliases: ["primematebrain", "大副行为树", "海盗大副补漏", "大副跨船追击", "大副弃船"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/primemate.lua", "brains/primematebrain.lua", "behaviours/follow.lua", "stategraphs/SGprimemate.lua", "components/crewmember.lua", "bufferedaction.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大副行为树（primematebrain）

## 快速判断

[[reference/prefabs/powder-monkeys|大副]]的行为树根节点重评参数为 0.25 秒，依次检查惊慌、电围栏避险、弃船、补漏、追击、划船、跟随脚下平台与游荡。船长每秒选择航向目标是实体的单独定时回调。补漏及划船的执行帧见[[reference/stategraphs/SGprimemate|大副状态图]]，搜箱及炮位由[[reference/mechanisms/ai/powdermonkeybrain|火药猴行为树]]发起。 [挂载与发令](../../../../raw/current/scripts/prefabs/primemate.lua#L378-L400) · [根顺序](../../../../raw/current/scripts/brains/primematebrain.lua#L200-L224)

## 弃船、补漏与追击

- 当前所在平台的生命组件判死，立即写弃船标记。实体收到弃船事件也可延时写入同一标记。有标记并仍有当前平台时，在平台半径内缩 0.5、由船心指向自己的方向生成 `ABANDON` 的目的地。到达后本图负责跳船；先前是否登记为其船员不参与这一步。 [实体事件及延时](../../../../raw/current/scripts/prefabs/primemate.lua#L239-L241) · [注册监听](../../../../raw/current/scripts/prefabs/primemate.lua#L387-L393) · [候选](../../../../raw/current/scripts/brains/primematebrain.lua#L157-L182) · [映射](../../../../raw/current/scripts/stategraphs/SGprimemate.lua#L12-L15)
- 没有 `patch_boat_cooldown` 才找补漏。用库存的 `boatpatch` 物品，围绕登记船中心 4 内取第一个有 `boatleak` 且 `has_leaks` 不明确为假的对象。候选没有要求大副当时已经站在登记船上，也没复核候选属于该船。提交时还要过缓冲拥有者门禁及 `boat_leak` 标签检查。共享 `action` 入态即开 3 秒冷却。 [实际候选](../../../../raw/current/scripts/brains/primematebrain.lua#L122-L151) · [缓冲拥有者](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [实际修补](../../../../raw/current/scripts/actions.lua#L4924-L4928) · [冷却](../../../../raw/current/scripts/stategraphs/SGprimemate.lua#L94-L116)
- 有当前战斗目标时，只要大副没有当前平台就直接通过这层门禁，脚下是海水也可。在船上要求敌人同平台，或敌人到**船心**距离严格小于攻击距离加当前平台半径。追击节点传入 60 秒、40 距离，命中仍由战斗和状态图结算。周期搜敌中要求同船属于个体重选路径，已获得敌人的追击走这里的另一套平台条件。 [实体重选](../../../../raw/current/scripts/prefabs/primemate.lua#L71-L96) · [追击参数](../../../../raw/current/scripts/brains/primematebrain.lua#L17-L20) · [追击门及根顺序](../../../../raw/current/scripts/brains/primematebrain.lua#L184-L218)

## 划船与平台内活动

要求有船员组件、通过 `Shouldrow` 且当前平台等于登记船。初次在船心向外搜半径减 0.35 的点，没找到就用船心，有位置便缓存并请求 `ROW`。`Shouldrow` 要求船队控制器有目标或航向。只有船队状态为 `assault`、控制器的目标有效且船心到它的平方距离严格小于船员组件上限时，才因接近目标停止排新划船动作。这一判断读船队控制器的目标。跟随分支读的是脚下平台，传入 0／1／2 的距离参数。有平台时以其中心游荡、限平台半径减 1；无平台时使用已知家点和半径 20。 [划船选点和游荡](../../../../raw/current/scripts/brains/primematebrain.lua#L17-L20) · [实际位置](../../../../raw/current/scripts/brains/primematebrain.lua#L46-L86) · [划船门禁](../../../../raw/current/scripts/components/crewmember.lua#L33-L56) · [平台中心对象](../../../../raw/current/scripts/brains/primematebrain.lua#L153-L155) · [跟随参数](../../../../raw/current/scripts/brains/primematebrain.lua#L207-L220) · [通用跟随](../../../../raw/current/scripts/behaviours/follow.lua#L75-L111)

## 验证记录

- Steam build 26474873 静态核对本体挂载、实际树、候选与动作提交链。海盗船的航向力学、实机跨船路径及竞速大副未覆盖。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
