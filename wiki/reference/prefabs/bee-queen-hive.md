---
title: "巨大蜂窝与小块蜂蜜"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "锤击巨大蜂窝可弹出蜂蜜或蜂巢，符合条件时引出蜂王。蜂王移除后，空闲的关联基座按击杀标记走长再生或短恢复。"
aliases: ["beequeenhivegrown", "beequeenhive", "巨大蜂窝", "小块蜂蜜", "有些巨大蜂窝", "蜂王巢", "蜂王怎么召唤", "巨大蜂窝掉落", "蜂王巢再生"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beequeenhive.lua", "components/workable.lua", "components/combat.lua", "components/health.lua", "stategraphs/SGbeequeen.lua", "componentutil.lua", "tuning.lua", "worldsettings_overrides.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 巨大蜂窝与小块蜂蜜

## 快速判断

- 用锤子敲巨大蜂窝。默认满工作量 16，击后剩余量低于 12 时进入蜂王出现的概率区间。引出判定只对存活的非鬼魂玩家运行，成功就锁定蜂窝并排程蜂王出现。未引出时才看本击是否弹出蜂蜜或蜂巢。[工作量](../../../raw/current/scripts/tuning.lua#L2584-L2586)、[受击与出王](../../../raw/current/scripts/prefabs/beequeenhive.lua#L173-L213)
- [[reference/prefabs/beequeen|蜂王]]移除时，基座仍有关联且无其他蜂王或蜂窝占用才排恢复。击杀标记决定走长再生或短恢复。普通蜂窝见 [[reference/prefabs/beehive|蜂窝]]，掉落物见 [[reference/prefabs/honeycomb|蜂巢]]。[计时分支](../../../raw/current/scripts/prefabs/beequeenhive.lua#L114-L131)

## 巨大蜂窝的锤击与蜂王

`beequeenhivegrown` 是可锤击的成熟实体，简中为巨大蜂窝。工厂设置锤击动作、默认满工作量和可存档的剩余工作量。[工厂](../../../raw/current/scripts/prefabs/beequeenhive.lua#L487-L501)、[注册](../../../raw/current/scripts/prefabs/beequeenhive.lua#L574)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L342090-L342092)

1. 锤击结算先扣工作量，再把击后余量交给受击回调。阈值大于零时，击到不足 1 点会把实体实际余量保在 1，本击仍按传入的扣后余量结算。蜂王出现的基础概率在余量低于阈值时为 `min(0.8, 1 - 余量 / 阈值)`，否则基础概率为零。负运气提高正概率，正运气降低它，0.8 上限在运气修正之前。世界设置可改阈值与重生期，关闭档设阈值为 0 并跳过出王判定。[扣量顺序](../../../raw/current/scripts/components/workable.lua#L130-L153)、[受击与运气公式](../../../raw/current/scripts/prefabs/beequeenhive.lua#L167-L199)、[运气掷骰](../../../raw/current/scripts/componentutil.lua#L2211-L2214)、[骰面比较](../../../raw/current/scripts/componentutil.lua#L2237-L2251)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L257-L283)
2. 成功判定会停止可锤击状态，等当前受击动画时长后移除蜂窝并原位生成蜂王。如果敲击者那时仍有效、存活且不是鬼魂，蜂王尝试将其设为初始目标。实际设敌还要通过战斗组件的目标有效性、仇恨与藏身判定。有基座时会登记并追踪蜂王实体。[排程](../../../raw/current/scripts/prefabs/beequeenhive.lua#L188-L200)、[生成与目标](../../../raw/current/scripts/prefabs/beequeenhive.lua#L134-L157)、[设敌门槛](../../../raw/current/scripts/components/combat.lua#L471-L484)
3. 符合玩家资格但本击未引出蜂王时，最多弹一件。用同一随机结果先判断蜂巢，再判断蜂蜜，余量越低，掉落机会越小。余量为正时基础概率分别是 `1% × 余量 / 满工作量` 和 `49% × 余量 / 满工作量`。普通受击后等 4 个时段开始每个时段补 1 点，直到满，后续受击会改排恢复。[掉落](../../../raw/current/scripts/prefabs/beequeenhive.lua#L173-L218)、[恢复](../../../raw/current/scripts/prefabs/beequeenhive.lua#L221-L238)

## 小块蜂蜜与蜂窝再生

`beequeenhive` 是留在原址的成长基座。洞口待机显示「小块蜂蜜」，有效基座进入成长动画后显示「有些巨大蜂窝」。首次创建排 10 秒成长；计时到点隐藏基座，生成并追踪同址的 `beequeenhivegrown`，基座仍保留。[显示覆盖](../../../raw/current/scripts/prefabs/beequeenhive.lua#L436-L442)、[两显示名](../../../raw/current/scripts/languages/chinese_s.po#L342080-L342087)、[首次计时](../../../raw/current/scripts/prefabs/beequeenhive.lua#L556-L568)、[生成](../../../raw/current/scripts/prefabs/beequeenhive.lua#L312-L353)、[基座注册](../../../raw/current/scripts/prefabs/beequeenhive.lua#L573)

结算到蜂王死亡第 28 帧时，仍可持久化的蜂王会给已关联基座写击杀标记。留尸时若提前因实体休眠切入尸体替换，可跳过这一帧。蜂王实体移除后，关联基座无另一蜂王或蜂窝占用才开计时。有标记走三段长再生，默认合计 20 个世界日，清醒时末段还有开工前的成长动画。无标记则走 10 秒短恢复，长出只剩 1 点工作量的蜂窝，随后另排补量。[击杀标记](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L392-L404)、[休眠直入尸体态](../../../raw/current/scripts/components/health.lua#L561-L564)、[留尸条件下的休眠处理](../../../raw/current/scripts/components/health.lua#L604-L609)、[清场与计时](../../../raw/current/scripts/prefabs/beequeenhive.lua#L101-L131)、[三段成长](../../../raw/current/scripts/prefabs/beequeenhive.lua#L312-L381)、[默认再生期](../../../raw/current/scripts/tuning.lua#L2584-L2586)

## 验证记录

- 以 Steam build 26474873 核对两个注册与显示名、锤击概率、出王延迟、初始目标门槛，以及死亡标记、休眠留尸和巢基座复生分支。
- 未覆盖蜂王战斗策略、全部攻击来源或模组。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
