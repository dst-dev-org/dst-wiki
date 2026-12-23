---
title: "无眼鹿状态图（SGdeer）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查无眼鹿近战帧、普通鹿的挂角和脱角，及宝石鹿受命、冰火施法和脱缰的结算时点。"
aliases: ["SGdeer", "无眼鹿状态图", "宝石鹿施法时序", "红宝石鹿火阵", "蓝宝石鹿冰阵", "无眼鹿脱缰"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deer.lua", "stategraphs/SGdeer.lua", "stategraphs/SGklaus.lua", "stategraphs/commonstates.lua", "components/combat.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 无眼鹿状态图（SGdeer）

## 快速判断

普通鹿、红宝石鹿和蓝宝石鹿共用 `SGdeer`，图内名 `deer`，起点为 `init`。三种注册的属性、掉落、选目标和阵形入口见[[reference/prefabs/deer|无眼鹿]]及[[reference/mechanisms/ai/deerbrain|无眼鹿行为树]]。 [实体挂载](../../../raw/current/scripts/prefabs/deer.lua#L561-L568) · [图定义](../../../raw/current/scripts/stategraphs/SGdeer.lua#L690-L695)

## 事件与落点

| 来源 | 门禁与执行 |
|---|---|
| `doattack` | 非忙碌且存活才接。宝石鹿无主人且无 `deercast_cd` 时先试施法。有事件目标就走单体筛选，未传目标就走群体搜索，两种都可能进 `magic_pre`。没走施法才进近战，入态开始攻击并缓存事件目标，第 12 帧尝试命中，第 28 帧撤 `busy`。近战缓存为空时，`DoAttack(nil)` 才读届时的战斗目标。 [事件](../../../raw/current/scripts/stategraphs/SGdeer.lua#L43-L55) · [两种候选](../../../raw/current/scripts/prefabs/deer.lua#L200-L233) · [缓存](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) · [结算](../../../raw/current/scripts/stategraphs/SGdeer.lua#L565-L592) · [空目标与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `deercast` | 克劳斯须有在册鹿且无 `command_cd` 才会在选攻击时试发令。命令前摇完再挑鹿并发事件。鹿侧接收要求是宝石鹿且存活，未检查鹿自己的 `deercast_cd`。不忙直接搜群体目标，忙碌则留 `wantstocast`，下次进空闲时先搜目标，再考虑长角或脱缰。 [克劳斯筛选](../../../raw/current/scripts/stategraphs/SGklaus.lua#L54-L93) · [发命令](../../../raw/current/scripts/stategraphs/SGklaus.lua#L690-L716) · [鹿侧门禁](../../../raw/current/scripts/stategraphs/SGdeer.lua#L57-L83) · [空闲分派](../../../raw/current/scripts/stategraphs/SGdeer.lua#L93-L113) |
| 受击与死亡 | 受击态普通鹿第 13 帧解除忙碌，宝石鹿第 22 帧。死亡入态处理基础战利品，第 23 帧才掉对应宝石，或给带角普通鹿清角并掉 1–2 块骨片。 [受击帧](../../../raw/current/scripts/stategraphs/SGdeer.lua#L594-L614) · [基础死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) · [额外掉落](../../../raw/current/scripts/stategraphs/SGdeer.lua#L616-L644) |

克劳斯的命令循环到点时，鹿有效、仍在册且有状态图才检查鹿的标志。鹿仍在 `casting`，或仍有 `wantstocast` 且正在 `attack` 或 `hit`，克劳斯就续等。有效在册的鹿仍有待施标志但未满足续等条件时，克劳斯先清标志再收尾。若鹿失效、离册或缺状态图，则直接收尾，跳过清标志。离开命令循环且未续等时重开 6 秒 `command_cd`。 [续等、清理与冷却](../../../raw/current/scripts/stategraphs/SGklaus.lua#L741-L765) · [冷却值](../../../raw/current/scripts/tuning.lua#L724)

## 冰火施法

- `magic_pre` 入态开攻击、存候选并把蓄力效果挂到角饰。蓝鹿在前摇第 19.5 帧调用 `DoCast`，当时即造冰阵并处理冷却，随后清目标表。前摇正常结束后若有阵列表，蓝鹿进中段、最多经过三次动画长度再收尾。返回 `nil` 则直接收尾。 [前摇](../../../raw/current/scripts/stategraphs/SGdeer.lua#L257-L313) · [中段](../../../raw/current/scripts/stategraphs/SGdeer.lua#L317-L352) · [造阵](../../../raw/current/scripts/prefabs/deer.lua#L235-L284)
- 红鹿将候选传到 `magic_pst`，中段入态马上跳向收尾。蓝鹿在收尾第 25 帧触发仍有效的已有冰阵，红鹿在该帧才调用 `DoCast`，再触发刚造出的火阵。同一帧清蓄力特效与 `casting`，第 47 帧撤忙碌。中途切出可清蓄力特效，蓝鹿已经造出的圈仍有自己的收阵任务。 [红鹿跳转与蓝鹿循环](../../../raw/current/scripts/stategraphs/SGdeer.lua#L317-L352) · [收尾与中断](../../../raw/current/scripts/stategraphs/SGdeer.lua#L356-L429) · [收阵任务](../../../raw/current/scripts/prefabs/deer.lua#L235-L240)

## 挂角与脱缰

- `growantler` 进态前由实体写角型并启用碰撞。忙碌时留请求，下次空闲才进入长角态。动画完生成效果并转 `unshackle_pst`，长角态离开时刷新角的显示。撞树的掉角在实体碰撞回调中处理，`knockoffantler` 只负责表现。 [实体装角与脱落](../../../raw/current/scripts/prefabs/deer.lua#L68-L116) · [长角入口](../../../raw/current/scripts/stategraphs/SGdeer.lua#L69-L75) · [挂角与脱角状态](../../../raw/current/scripts/stategraphs/SGdeer.lua#L199-L254)
- `unshackle` 只在未交战时接受，请求遇忙碌可留到空闲。动画完才抛出宝石，记下坐标与朝向，移除旧宝石鹿并新建普通鹿和解链效果。新鹿转 `unshackle_pst`，第 30 帧解除忙碌，播完回空闲。生成代码只移交位置与旋转，未登记新鹿为世界鹿群成员。 [请求](../../../raw/current/scripts/stategraphs/SGdeer.lua#L76-L83) · [空闲分派](../../../raw/current/scripts/stategraphs/SGdeer.lua#L97-L113) · [换体与收尾](../../../raw/current/scripts/stategraphs/SGdeer.lua#L434-L500)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
