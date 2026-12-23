---
title: "麋鹿鹅幼崽（mossling）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查麋鹿鹅幼崽怎样从蛋孵出并加入巢群，何时因守护者死亡发怒，怎样选敌和离场。"
aliases: [mossling, 麋鹿鹅幼崽, 小麋鹿鹅, 小鹅, 麋鹿鹅幼崽发怒, 麋鹿鹅幼崽离开]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mossling.lua, prefabs/mooseegg.lua, stategraphs/SGmooseegg.lua, stategraphs/SGmossling.lua, components/guardian.lua, components/herd.lua, components/combat.lua, brains/mosslingbrain.lua, stategraphs/commonstates.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅幼崽（mossling）

## 快速判断

- [[reference/prefabs/moose-egg|麋鹿鹅蛋与空巢]]生成幼崽并将它们登记到巢群。守护者死亡处理将幼崽置为发怒。此标记把后续攻击换成旋转，并打开行为树的主动追击分支。[孵化与登记](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L14-L39)、[母亡回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L33)、[旋转分流](../../../raw/current/scripts/stategraphs/SGmossling.lua#L19-L28)、[追击分支](../../../raw/current/scripts/brains/mosslingbrain.lua#L194-L198)
- 查旋转伤害、落雷和眩晕时机见 [[reference/stategraphs/SGmossling|幼崽状态图]]，查追击、召唤与觅食见 [[reference/mechanisms/ai/mosslingbrain|幼崽行为树]]。跟随旋转出现的独立 FX 见 [[reference/prefabs/mossling_spin_fx|幼崽旋转电光]]。

## 注册与构造

| 注册名 | 工厂与分端 | 主模拟配置 |
|---|---|---|
| `mossling` 麋鹿鹅幼崽 | `fn` 在两端装网络、动画和角色物理，冬季盛宴活动启用时选节日外观，客户端在 pristine 后返回。[注册](../../../raw/current/scripts/prefabs/mossling.lua#L217)、[工厂分端与外观](../../../raw/current/scripts/prefabs/mossling.lua#L101-L132)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L348740-L348742) | 安装 `SGmossling`、`mosslingbrain`、生命、战斗、体型渐变、库存、位置和群居成员等组件。基本生命 525、伤害 50、对玩家的伤害倍率 0.5。掉落表列肉和鸡腿各一份、[[reference/prefabs/goose-feather#来源麋鹿鹅与两条支线|麋鹿鹅羽毛]]两份及第三根的基础概率 33%。[驱动](../../../raw/current/scripts/prefabs/mossling.lua#L199-L212)、[战斗与群居组件](../../../raw/current/scripts/prefabs/mossling.lua#L136-L183)、[数值](../../../raw/current/scripts/tuning.lua#L2438-L2442)、[掉落表](../../../raw/current/scripts/prefabs/mossling.lua#L22-L29) |

## 孵化、发怒与目标

- 蛋每次执行放崽函数排默认五只，间隔 0.2 秒。幼崽在巢位置进入 `hatch` 并加入该巢的 `herd`，登记时会记 `herd` 坐标。末项检查母体引用，有则登记为守护者，无则调用守护者死亡处理。卵的上游生成及开裂条件见 [[reference/prefabs/moose-egg|麋鹿鹅蛋与空巢]]。[放崽与母体分支](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L14-L39)、[默认数量](../../../raw/current/scripts/tuning.lua#L2434)、[群内坐标](../../../raw/current/scripts/components/herd.lua#L101-L117)
- 巢收到守护者的死亡时，为当前群成员设 `mother_dead = true` 和跑动请求，有有效的最后攻击者引用才尝试把它设为战斗目标。单纯移除守护者时，组件清该引用。召唤值到零时，撤回守护者也清引用，巢回调只标记 [[reference/prefabs/moose#春季生成与守护者|成年麋鹿鹅]] 应离开。这两路均未调用上述死亡回调。[幼崽发怒](../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L37)、[死亡及移除监听](../../../raw/current/scripts/components/guardian.lua#L17-L19)、[回调与撤回](../../../raw/current/scripts/components/guardian.lua#L118-L141)
- 每 1.5 秒的索敌只有在已发怒或有守护者时才搜索，半径 6，候选须有 `monster` 或 `player`，并排除 `prey`、`smallcreature`、`mossling` 和 `moose`。保留旧目标只在 `CanTarget` 成立，且已发怒、当前无守护者或目标不在 13 以内三者满足其一时成立。因而有守护者且未发怒的幼崽，对距离小于 13 的旧目标不会通过这条保留回调。[装配](../../../raw/current/scripts/prefabs/mossling.lua#L142-L150)、[寻找与保留门禁](../../../raw/current/scripts/prefabs/mossling.lua#L31-L61)
- 受击时尝试把攻击者设为目标，并向附近同 prefab 的幼崽或本巢守护者共享。基础半径为 60，实际搜索应用春季倍率。共享按 `SuggestTarget` 返回真计数，最多计 60。接收方通过建议门禁后，即使 `SetTarget` 因玩家攻击者处于 `hiding` 状态而拒绝设置，这次建议也会计数。受击回调没有设置发怒标记。[受击分支](../../../raw/current/scripts/prefabs/mossling.lua#L90-L99)、[共享搜索与计数](../../../raw/current/scripts/components/combat.lua#L188-L218)、[建议目标](../../../raw/current/scripts/components/combat.lua#L232-L238)、[设置门禁](../../../raw/current/scripts/components/combat.lua#L471-L480)、[春季倍率](../../../raw/current/scripts/simutil.lua#L560-L562)、[发怒写入点](../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L33)

## 离季与清理

生成和春季状态变化时都计算 `shouldGoAway`，地表处在春季才清这个标记，洞穴即使春季也标记离开。此时若已休眠就直接移除，之后休眠事件也检查同一标记。清醒时，行为树只在没有当前战斗目标时请求以动画离开。[标记与直接移除](../../../raw/current/scripts/prefabs/mossling.lua#L77-L88)、[世界监听与初值](../../../raw/current/scripts/prefabs/mossling.lua#L181-L191)、[无目标时请求离开](../../../raw/current/scripts/brains/mosslingbrain.lua#L30-L34)、[动画分流](../../../raw/current/scripts/stategraphs/SGmossling.lua#L5-L11)

实体保存 `mother_dead` 和为真的 `shouldGoAway`，加载只恢复保存的真值。清醒飞离和休眠移除是独立路径，战斗死亡由状态图处理掉落，满足留尸条件时再接尸体状态。[保存和恢复](../../../raw/current/scripts/prefabs/mossling.lua#L63-L75)、[飞离移除帧](../../../raw/current/scripts/stategraphs/SGmossling.lua#L243-L276)、[死亡与尸体接线](../../../raw/current/scripts/stategraphs/SGmossling.lua#L448-L468)、[留尸条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

## 验证记录

- Steam build 26474873 静态核对实体、巢群、守护者事件和留场条件。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
