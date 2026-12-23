---
title: "开裂的柱子（daywalker_pillar）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "梦魇疯猪的囚禁柱。挖掘降档产大理石，已在最低档的柱子受硬质击打后，扣量结算到 1 点可触发共振。梦魇疯猪的塌陷摧毁柱子时结算绝望石。"
aliases: ["daywalker_pillar", "开裂的柱子", "梦魇疯猪柱子", "开裂的柱子怎么挖", "震动柱子", "梦魇疯猪怎么解锁", "柱子掉绝望石"]
tags: [prefab, building, loot, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/daywalker_pillar.lua", "prefabs/daywalker.lua", "prefabs/cave.lua", "prefabs/eyeofterror_sinkhole.lua", "prefabs/axe_pickaxe.lua", "prefabs/pickaxe_lunarplant.lua", "components/daywalkerspawner.lua", "components/workable.lua", "components/lootdropper.lua", "stategraphs/SGdaywalker_imprisoned.lua", "stategraphs/SGdaywalker.lua", "componentutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 开裂的柱子（daywalker_pillar）

## 快速判断

- [[reference/prefabs/daywalker#洞穴选址与震柱|梦魇疯猪]] 的洞穴场地生成时周围放三根柱子。挖掘先按降档掉大理石，普通工作会把剩余工作量保留到至少 1 点。已是最低档并仍连接囚徒的柱子，受到符合硬质工作条件的击打、本次扣量结算到 1 点时可共振。[布柱](../../../raw/current/scripts/components/daywalkerspawner.lua#L114-L120)、[初始柱数](../../../raw/current/scripts/components/daywalkerspawner.lua#L57-L58)、[挖掘及共振](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L520)
- 同时保持所有仍连在同一囚徒身上的附近柱子共振，可让囚徒状态图判定挣脱。断链会保留柱体，梦魇疯猪的塌陷若把柱子工作量清到 0，才走本体最终掉落和倒塌流程。[计数](../../../raw/current/scripts/prefabs/daywalker.lua#L51-L65)、[挣脱判定](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L8-L11)、[断链后追踪](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L744-L757)、[塌陷特例](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L476)、[摧毁结算](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L554-L571)

## 注册与构造

### 开裂的柱子

`daywalker_pillar` 带联网障碍、小地图图标及柱链和囚徒关联的网络变量。主模拟挂 `MINE`、掉落与实体追踪。洞穴的疯猪生成组件按半径 1.5 格放置三根，并逐根绑定生成的梦魇疯猪。工厂挂接的基座和裂口由 [[reference/prefabs/crabking_claw_shadow|地面贴片与投影阴影 FX 族]] 承接，柱身提供挖掘、囚徒和掉落行为。[注册](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L838-L840)、[公共端](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L647-L696)、[主模拟](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L699-L721)、[洞穴装配](../../../raw/current/scripts/prefabs/cave.lua#L552)、[布柱常量](../../../raw/current/scripts/components/daywalkerspawner.lua#L57-L58)、[生成并绑定](../../../raw/current/scripts/components/daywalkerspawner.lua#L114-L120)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344740-L344742)、[囚徒简中](../../../raw/current/scripts/languages/chinese_s.po#L344730-L344732)

## 挖掘降档与震柱释放

1. 初始工作量为 10。剩余量不超过 7 或 4 时分别进入中档和低档，向下取整不超过 1 时进入最低档。普通工作先扣量再触发柱子的工作回调，该回调会把低于 1 的量拉回 1，并为这次跨过的每档掉一个大理石。进最低档后回弹判定生效，仍可用后续符合条件的击打使柱共振。[初始工作量](../../../raw/current/scripts/tuning.lua#L6933)、[降档与回弹配置](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L407-L449)、[阶段大理石](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L484)、[工作结算次序](../../../raw/current/scripts/components/workable.lua#L130-L164)
2. 共振读取这次击打扣量并应用保底之后的余量。若余量为 1 且此次没有降档，才检查震柱条件。已在最低档时，即使击打前还有 1.8 点，同一击也可在扣至 1 后满足余量条件。首次降到最低档的那一击则结算大理石。工作者须带 `player`、`possessedbody` 或 `toughworker` 之一，自身能做硬质工作或手持工具能做硬质工作，且柱内还有囚徒，才开始 `pillar_shake` 并通知囚徒。多用斧镐、亮茄粉碎者均在原厂启用硬质工作。[最低档判定](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L411-L422)、[扣量及回调](../../../raw/current/scripts/components/workable.lua#L130-L153)、[保底与降档](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L484)、[共振门禁](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L490-L519)、[多用斧镐](../../../raw/current/scripts/prefabs/axe_pickaxe.lua#L65-L68)、[亮茄粉碎者](../../../raw/current/scripts/prefabs/pickaxe_lunarplant.lua#L93-L96)、[多用斧镐简中](../../../raw/current/scripts/languages/chinese_s.po#L348770-L348772)、[亮茄粉碎者简中](../../../raw/current/scripts/languages/chinese_s.po#L349645-L349647)
3. 以梦魇疯猪为中心，6.1 范围内只计仍绑定它的柱子。状态图的判定是共振数非零、闲置数为零，通常就是三根都震起来。单柱排 6 秒检查，检查时若已全震则保持。囚徒在挣扎动画中复查并进入断链阶段，断链动画发事件后柱移除铁链并继续追踪获释的疯猪。[计数距离](../../../raw/current/scripts/prefabs/daywalker.lua#L51-L65)、[保留全震](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L452-L464)、[检查计时](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L502-L515)、[状态判定](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L8-L11)、[挣扎中的复查](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L234-L275)、[断链事件](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L395-L413)、[柱子接收](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L744-L757)

## 绝望石掉落与柱体清理

- 梦魇疯猪落击生成自己的 `daywalker_sinkhole`。塌陷扫描命中的可挖目标并尝试清空工作量。开裂的柱子收到此注册来源且工作量已归零，才跳过普通工作回调的保底，随后由 `OnWorkFinished` 结算最终掉落。固定三个绝望石，另有独立抽取的一个绝望石和一个大理石，这一路径各以 50% 结算。最后工作者是无运气组件的塌陷实体，先前玩家挖掘的运气不参与。已降档产出的大理石独立于此表。[落击](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1531-L1537)、[塌陷工作](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L99-L124)、[塌陷组件](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L204-L217)、[塌陷注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L225-L227)、[工作者传入](../../../raw/current/scripts/components/workable.lua#L73-L77)、[跳过保底的条件](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L476)、[最后工作者与回调顺序](../../../raw/current/scripts/components/workable.lua#L145-L164)、[掉落表](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L20-L27)、[抽签来源](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[无运气组件时取值](../../../raw/current/scripts/componentutil.lua#L2203-L2214)、[运气公式](../../../raw/current/scripts/componentutil.lua#L2092-L2097)、[公式绑定](../../../raw/current/scripts/componentutil.lua#L2148-L2152)、[遍历表](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)、[结算](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L554-L569)
- 工作量归零结算后，柱子撤去基座、播倒塌，随后裂口与柱体淡出。若追踪的囚徒先移除，柱子按休眠状态立即移除或做淡出，该分支没有最后一档掉落。读档后若囚徒和获释对象都无法重新关联，主模拟也会移除该柱。绝望石的其他来源见 [[reference/prefabs/dreadstone#获取|绝望石]]。[倒塌和裂口](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L523-L543)、[摧毁清场](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L554-L571)、[囚徒移除](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L723-L742)、[读档清理](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L624-L638)

## 验证记录

- 2026-11-21，Steam buildid 26474873。核验主体注册与名称、生成与链条绑定、挖矿档位、硬质工作和共振检查、塌陷摧毁与分别清理。未运行游戏，未覆盖疯猪完整战斗招式或柱链表现的逐帧同步。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
