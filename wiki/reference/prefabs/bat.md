---
title: 洞穴蝙蝠（bat）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 洞穴蝙蝠从蝙蝠洞与地表洞口出巢，可成群战斗、定期产鸟粪，酸浸后增加硝石食性和偷取行为。
aliases: [bat, Batilisk, 洞穴蝙蝠, 洞穴蝙蝠酸浸, 洞穴蝙蝠掉落]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bat.lua, prefabs/batcave.lua, prefabs/cave_entrance.lua, prefabs/mound.lua, components/childspawner.lua, components/teamattacker.lua, components/teamleader.lua, components/acidinfusible.lua, components/acidbatwavemanager.lua, components/periodicspawner.lua, components/lootdropper.lua, stategraphs/SGbat.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴蝙蝠（bat）

## 快速判断

- `bat` 的简中名是「洞穴蝙蝠」。[[reference/prefabs/bat-caves#蝙蝠洞|蝙蝠洞]]和地表开洞口都会放出它。酸浸时可吃和偷硝石，正常死亡和酸浸死亡用不同战利品表。状态和 AI 分别见[[reference/stategraphs/SGbat|蝙蝠状态图]]、[[reference/mechanisms/ai/batbrain|洞穴蝙蝠行为树]]。巨蝠洞的住客另见[[reference/prefabs/bat_boss|猎犬蝙蝠]]。[注册](../../../raw/current/scripts/prefabs/bat.lua#L333) [译名](../../../raw/current/scripts/languages/chinese_s.po#L341820-L341822) [洞巢](../../../raw/current/scripts/prefabs/batcave.lua#L105-L129) [地表入口](../../../raw/current/scripts/prefabs/cave_entrance.lua#L210-L236) [酸浸差异](../../../raw/current/scripts/prefabs/bat.lua#L174-L207)

## 放出、成群与归巢

- 蝙蝠洞的定时放出在洞穴白天停止，其他时段开启。满巢时玩家触发靠近，近距回调直接按 `CanSpawn()` 尝试放出，白天也可通过这道门禁。上限 10 次尝试，每个成功个体可获得 4 秒惊慌，传入的玩家会被生成器尝试设为目标。地表的 `cave_entrance_open` 也把 `bat` 设为子体，监听 `isday`。万圣惊夜挖坟的概率分支能直接排三只 `bat`，并发 `fly_back`。[洞巢满员](../../../raw/current/scripts/prefabs/batcave.lua#L22-L37) [定时昼相](../../../raw/current/scripts/prefabs/batcave.lua#L68-L74) [近距与昼相接线](../../../raw/current/scripts/prefabs/batcave.lua#L124-L129) [直接放出门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L727) [生成器设敌](../../../raw/current/scripts/components/childspawner.lua#L554-L574) [地表接线](../../../raw/current/scripts/prefabs/cave_entrance.lua#L210-L236) [挖坟生成](../../../raw/current/scripts/prefabs/mound.lua#L94-L115)
- 酸雨蝠群可在玩家周围直接生成普通蝙蝠，先隐藏，再延迟发 `fly_back` 并由管理器追踪。猎犬蝙蝠嚎叫时除释放附近巢内个体，也可直接从天花板补 `bat`，给它们建议目标。[蝠群直生](../../../raw/current/scripts/components/acidbatwavemanager.lua#L101-L111) [数量与跟踪](../../../raw/current/scripts/components/acidbatwavemanager.lua#L130-L143) [嚎叫放出](../../../raw/current/scripts/stategraphs/SGbat.lua#L315-L352)
- 双端有 `bat`、`flying` 等标签，主模拟不触发地面粘滞、允许水上寻路，挂 `SGbat` 与 `batbrain`。生命 50、伤害 20、攻击周期 1 秒，攻击/命中距离参数为 1.5/1。主动候选半径 8，排除 `bat`、`batdisguise`，要求 `character` 或 `monster` 且可攻击。重选、受击和新目标事件可建队、找队或呼叫队友，惊慌、电围栏避险、正在烧时挡住建队或入队。队伍未达到可集体攻击的规模时，个体可重选或受击设敌并分享。保留目标还可由 `ORDERS.ATTACK` 放行。[实体构造](../../../raw/current/scripts/prefabs/bat.lua#L218-L285) [调值](../../../raw/current/scripts/tuning.lua#L987-L996) [队伍与战斗](../../../raw/current/scripts/prefabs/bat.lua#L36-L110) [队伍可攻击判定](../../../raw/current/scripts/components/teamleader.lua#L194-L196)
- 实体进入模拟休眠且仍在场时监听 `isday`，白天排 10 至不足 11 秒后查有效巢及其 `childspawner`，直接尝试归巢。变回非白天、进 limbo 或恢复模拟更新会取消相应任务。正常更新时的昼相返家由行为树派动作。[休眠与任务](../../../raw/current/scripts/prefabs/bat.lua#L112-L158) [装配](../../../raw/current/scripts/prefabs/bat.lua#L310-L328)

## 食性、酸浸与掉落

| 状况 | 食性与变化 | 死亡机会表的基础概率 |
|---|---|---|
| 普通 | 肉食，`strongstomach`；3 秒重选 | [[reference/prefabs/batwing|洞穴蝙蝠翅膀]] 25%、鸟粪 15%、怪物肉 10% |
| 酸浸 | 肉和硝石，1 秒重选，建 `thief`，不自发睡，换外观和光效。伤害 ×1.5、移速 ×1.25 | 洞穴蝙蝠翅膀 50%、鸟粪 30%、怪物肉 20%、硝石 20% |

酸雨与避雨免疫由 `acidinfusible` 决定是否切换。解除时恢复原表和食性、节奏，移除 `thief`。机会表逐项判定，成尸时先存战利品。活体还独立尝试产[[reference/prefabs/fertilizer-materials|鸟粪]]，常规计时为 120 至不足 360 秒；已有同物距落点严格小于 8，或搜索半径 30 内已有至少两件时会挡住生成。[普通和酸浸表](../../../raw/current/scripts/prefabs/bat.lua#L22-L34) [酸浸与解除](../../../raw/current/scripts/prefabs/bat.lua#L167-L215) [倍率装配](../../../raw/current/scripts/prefabs/bat.lua#L317-L322) [倍率值](../../../raw/current/scripts/tuning.lua#L7785-L7786) [酸雨门禁](../../../raw/current/scripts/components/acidinfusible.lua#L181-L190) [概率表遍历](../../../raw/current/scripts/components/lootdropper.lua#L213-L226) [成尸结算](../../../raw/current/scripts/entityscript.lua#L2189-L2200) [产粪接线](../../../raw/current/scripts/prefabs/bat.lua#L292-L297) [计时](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) [密度与间隔](../../../raw/current/scripts/components/periodicspawner.lua#L150-L180)

## 验证记录

- 源码审阅：Steam build 26474873 的生成消费者、战斗队伍、离屏归巢、酸浸食性与战利品。
- 未覆盖：全部地图布点、蝠群编队的完整调度、运气实测及飞行寻路。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
