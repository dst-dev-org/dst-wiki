---
title: "麋鹿鹅幼崽行为树（mosslingbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查麋鹿鹅幼崽何时离巢、发怒追击、跟守护者或呼叫成年体，以及如何挑选食物。"
aliases: [mosslingbrain, 麋鹿鹅幼崽行为树, 麋鹿鹅幼崽追击, 小鹅偷菜, 幼崽呼叫麋鹿鹅]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/mosslingbrain.lua, prefabs/mossling.lua, prefabs/mooseegg.lua, components/herd.lua, components/guardian.lua, behaviours/chaseandattack.lua, behaviours/minperiod.lua, actions.lua, bufferedaction.lua, stategraphs/SGmossling.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅幼崽行为树（mosslingbrain）

## 快速判断

- [[reference/prefabs/mossling|麋鹿鹅幼崽]]实际装配 `mosslingbrain`。根先判普通惊慌和电围栏惊慌，再判离场、发怒追击、受威胁或有守护者，最后查有巢点时的觅食和徘徊。状态动画实际何时提交见 [[reference/stategraphs/SGmossling|幼崽状态图]]。[装配](../../../../raw/current/scripts/prefabs/mossling.lua#L206-L212)、[根顺序](../../../../raw/current/scripts/brains/mosslingbrain.lua#L185-L209)

## 离场、追敌与守护者

| 分支 | 行动条件 |
|---|---|
| 离开 | `shouldGoAway` 已设且当前没有战斗目标才提出无目标、无坐标的 `GOHOME`。状态图用该动作直接进入飞离，自行在动画计时后移除。[候选](../../../../raw/current/scripts/brains/mosslingbrain.lua#L30-L34)、[根顺序](../../../../raw/current/scripts/brains/mosslingbrain.lua#L185-L198)、[飞离动作映射](../../../../raw/current/scripts/stategraphs/SGmossling.lua#L5-L11)、[飞离及移除](../../../../raw/current/scripts/stategraphs/SGmossling.lua#L243-L276) |
| 发怒 | 巢的守护者死亡处理写 `mother_dead`。该标记打开 `ChaseAndAttack`，传入 60 秒和 500 的放弃参数，节点另验目标有效性等条件。没有目标时该路径可让出优先级。[标记来源](../../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L33)、[追击参数](../../../../raw/current/scripts/brains/mosslingbrain.lua#L9-L14)、[接入](../../../../raw/current/scripts/brains/mosslingbrain.lua#L191-L198)、[追击执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L57)、[放弃条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L109-L115) |
| 受威胁或有守护者 | 有战斗目标或有守护者即进内层，先尝试躲开 `scarytoprey`，再尝试靠到有效的已登记守护者旁，之后才呼叫或面向当前战斗目标。呼叫候选另须有巢、当前有目标而且非忙，巢的守护者缺失或召唤值未到上限任一即可。[呼叫候选](../../../../raw/current/scripts/brains/mosslingbrain.lua#L143-L149)、[守护与优先级](../../../../raw/current/scripts/brains/mosslingbrain.lua#L171-L200) |

呼叫提交时，有行动者且目标仍挂 `guardian` 就执行 `guardian:Call()`。组件调整召唤值并重排衰减任务。无守护者且到上限时尝试召唤，默认阈值 20。有守护者且降到 0 时撤回。上述检查和副作用先发生，动作函数随后无返回值，缓冲动作依此走失败分支。实际找附近成年体或新刷成年体的路径见 [[reference/components/guardian|守护者组件]]。[动作](../../../../raw/current/scripts/actions.lua#L1681-L1685)、[默认值](../../../../raw/current/scripts/components/guardian.lua#L3-L19)、[值变化和分流](../../../../raw/current/scripts/components/guardian.lua#L43-L90)、[缓冲动作结果](../../../../raw/current/scripts/bufferedaction.lua#L22-L37)、[取得成年体](../../../../raw/current/scripts/components/guardian.lua#L93-L116)

## 觅食与巢点

有记录的 `herd` 坐标时才进入常态觅食根。巢群登记会写这个坐标。先尝试吃库存或拾地面食物，再评估采收。树启动时为采收选一个 4–6 秒的最短成功间隔，兜底绕巢在 15 范围内徘徊。[登记坐标](../../../../raw/current/scripts/components/herd.lua#L101-L117)、[觅食节点](../../../../raw/current/scripts/brains/mosslingbrain.lua#L155-L169)、[根门禁](../../../../raw/current/scripts/brains/mosslingbrain.lua#L194-L205)、[成功间隔](../../../../raw/current/scripts/behaviours/minperiod.lua#L1-L27)

- 直接觅食在忙且没有 `wantstoeat` 时跳过。有可食库存就尝试 `EAT`。否则在半径 15 找存在超过 5 秒、位于有效地面、可食有库存物品组件且未被持有的目标，再提出 `PICKUP`。[时间与搜寻范围](../../../../raw/current/scripts/brains/mosslingbrain.lua#L9-L18)、[取食候选](../../../../raw/current/scripts/brains/mosslingbrain.lua#L51-L87)
- 采收在非忙、库存未满时，在半径 30 先查已完成的锅、晾晒架和可收获作物，生成 `HARVEST`。此段未选中时才查可交互且可采摘的植物，限定浆果、洞穴香蕉、胡萝卜及三色蘑菇产物，生成 `PICK`。[采摘名单](../../../../raw/current/scripts/brains/mosslingbrain.lua#L20-L28)、[采收候选](../../../../raw/current/scripts/brains/mosslingbrain.lua#L89-L141)
- 两种地面目标搜索共用冲突判定。若巢群中已有成员的当前缓冲动作指向同一个对象，跳过该候选；单纯出现候选不产生独立预约记录。[群内目标判定](../../../../raw/current/scripts/brains/mosslingbrain.lua#L36-L49)、[拾取门禁](../../../../raw/current/scripts/brains/mosslingbrain.lua#L66-L87)、[采收门禁](../../../../raw/current/scripts/brains/mosslingbrain.lua#L100-L140)

## 验证记录

- Steam build 26474873 静态核对优先级、追击、召唤和取食候选。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
