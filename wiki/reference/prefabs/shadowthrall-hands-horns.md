---
title: "墨荒（双手与犄角）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查双手与犄角墨荒从受控裂缝出场、相互设敌与留敌、受召的同注册变体及掉落和离场。"
aliases: [shadowthrall_hands, shadowthrall_horns, 墨荒, 双手墨荒, 犄角墨荒, 躁动, 刮擦, 裂影仆从的手和角, 墨荒什么时候掉落]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowthrall_hands.lua, prefabs/shadowthrall_horns.lua, components/shadowthrallmanager.lua, components/combat.lua, components/lootdropper.lua, stategraphs/SGshadowthrall_hands.lua, stategraphs/SGshadowthrall_horns.lua, stategraphs/SGshrouden.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒（双手与犄角）

## 快速判断

| 注册 | 普通简中／暗影阵营显示名 | 生命／基础伤害／位面伤害 | 出手和远近 |
|---|---|---|---|
| `shadowthrall_hands` | 墨荒／躁动 | 1000／35／20 | 冲跑连续扫击；战斗范围参数 8。 |
| `shadowthrall_horns` | 墨荒／刮擦 | 1200／20／20 | 近处连续拍击，远处跳扑吞食；战斗范围参数 6。 |

普通名相同，本文按部位区分。只有本地观察玩家有 `player_shadow_aligned` 时才用对应阵营名称。两者基础攻击周期均 4 秒；犄角位面伤害实际读暗影岩石首领常数 `ROCKY_BOSS_SHADOW_PLANAR_DAMAGE`。动作见[[reference/stategraphs/SGshadowthrall-hands-horns|双手与犄角状态图]]，轮攻与站位见[[reference/mechanisms/ai/shadowthrall-hands-horns-brains|双手与犄角行为树]]。[两个简中键与阵营名](../../../raw/current/scripts/languages/chinese_s.po#L351985-L352002) [双手显示](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L121-L123) [犄角显示](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L115-L117) [双手组件](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L304-L327) [犄角组件](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L290-L313) [两种调值](../../../raw/current/scripts/tuning.lua#L7717-L7735) [实际犄角位面键](../../../raw/current/scripts/tuning.lua#L9625)

## 裂缝三槽和协同索敌

- [[reference/prefabs/rift-portals#暗影裂隙|暗影裂隙]]事件给[[reference/components/shadowthrallmanager|墨荒管理器]]提供队型。受控裂缝完成动画后才开始检查；距裂缝中心严格小于 14 的最近可见活玩家触发造队。`TRIO` 放出双手、犄角、[[reference/prefabs/shadowthrall-mouth-wings|双翼]]；巨口队使用独立注册。三槽随机分配角度与 0／0.6／1.2 秒出场延时，落点探测失败时仍在裂缝中心生成；三者用裂缝坐标作 `spawnpoint`，互记同伴实体。管理器数的是已造并登记的实体，死亡动画结束前仍在册，实际移除才退册。[裂隙队型](../../../raw/current/scripts/components/shadowthrallmanager.lua#L164-L172) [动画后排检查](../../../raw/current/scripts/components/shadowthrallmanager.lua#L502-L534) [近距常数](../../../raw/current/scripts/components/shadowthrallmanager.lua#L14-L17) [三槽及配队](../../../raw/current/scripts/components/shadowthrallmanager.lua#L211-L266) [距离可见门](../../../raw/current/scripts/simutil.lua#L64-L79) [实际生成](../../../raw/current/scripts/components/shadowthrallmanager.lua#L453-L469) [退册](../../../raw/current/scripts/components/shadowthrallmanager.lua#L357-L392)
- 两者每 3 秒有主动重选。出现或隐形时跳过；仍有近处的玩家敌人则保留此轮，距离门分别是 `8`／`6` 加敌人物理半径，比较严格小于。双手另看犄角吞下的对象，若它是自己的近期目标，暂不重选。其余提议严格 12 内最近可见活玩家，设敌仍有战斗组件门。受击时除非正在盯近距玩家，否则尝试设施害者；新目标事件旧目标为空时才向同伴提议，不会保证同伴改锁。[双手的重选及分享](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L30-L100) [犄角的重选及分享](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L30-L94) [战斗设敌与提议](../../../raw/current/scripts/components/combat.lua#L232-L271) [重选周期设置](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L310-L319) [犄角周期](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L296-L305) [目标范围](../../../raw/current/scripts/tuning.lua#L7758-L7759)
- 定期留敌先过 `CanTarget`，再比较本体和敌人的平方距离是否严格小于 `40²`。即使敌人过远，只要任一在册同伴距**本体**严格小于 40 就可保留；距离条件不要求那位同伴正与敌人交战。裂缝管理器的「仍交战」是另一层，队内任一挂战斗组件的实体有敌，或处在近期受击时窗，都可阻止正常脱战释放。[双手留敌](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L57-L75) [犄角留敌](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L51-L69) [战斗周期校验](../../../raw/current/scripts/components/combat.lua#L309-L343) [管理器检查](../../../raw/current/scripts/components/shadowthrallmanager.lua#L274-L336)

## 暗影憎恶召唤的同注册个体

- `shrouden` 的召唤还会造出这两种注册，按各自 `OnShroudenSummon` 转入专用跑击／跳扑图态。它们卸脑，注销主动重选、留敌和受击接线，设不可选及无敌，按召唤来源额外加 5 位面伤害。遭主人的 `resetboss` 或模拟休眠即直接移除，不存档；通常执行专用动画后的 `Remove()`。召唤入口在掉落侧调用 `SetLoot(nil)` 并将冬季饰品回调设为 `nil`，普通概率表仍在，正常专用退场不进入死亡掉落帧。[主人生成与交接](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L374-L384) [召唤帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1495-L1547) [双手调整](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L141-L169) [犄角调整](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L121-L147) [加成常数](../../../raw/current/scripts/tuning.lua#L9763) [固定表接口](../../../raw/current/scripts/components/lootdropper.lua#L30-L32) [双手收尾](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L601-L624) [犄角收尾](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L789-L818) [吐出后收尾](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L957-L986)

## 正常死亡与管理器清场

- 两只共享同样的常规掉落分布。基础各给 3 个[[reference/prefabs/voidcloth|暗影碎布]]、1 个纯粹恐惧、2 个[[reference/prefabs/nightmare-fuel|噩梦燃料]]，再分别以 33%、50%、67% 的基础概率尝试加一个相应物品。概率项可受有效施害者运气影响。双手在死亡第 53 帧、犄角在第 44 帧以自身平面坐标和高度 3 结算。受控裂缝释放时，管理器先令剩余在册者不存档、清固定／概率／随机表及装配回调，再把生命设为零。动画层仍可走死亡，基础常规物品表已清。[双手表](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L17-L28) [犄角表](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L17-L28) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [随机表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [手掉落帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_hands.lua#L276-L291) [角掉落帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_horns.lua#L409-L424) [管理器清理](../../../raw/current/scripts/components/shadowthrallmanager.lua#L394-L445)

## 验证记录

- Steam build 26474873 同版核验 `shadowthrall_hands` 与 `shadowthrall_horns` 两项注册、裂缝名册、战斗组件和召唤路径。翼、口、寄生体和蜈蚣归各自入口；未实机验证地图落点、动画传送、联机命中与活动饰品下的组合情况。[双手注册](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L345) [犄角注册](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L331)
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
