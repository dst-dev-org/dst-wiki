---
title: "青蛙与明眼青蛙（frog、lunarfrog）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查蛙塘与蛙雨的生成区别、明眼青蛙的裂隙抽取、舌击掉物和蛙腿掉落。"
aliases: [frog, lunarfrog, 青蛙, 明眼青蛙, 月蛙, 变异青蛙, 青蛙打掉东西, 舌击打掉物品]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/frog.lua, prefabs/pond.lua, components/childspawner.lua, components/frograin.lua, prefabs/corpses_defs.lua, stategraphs/SGfrog.lua, components/combat.lua, components/thief.lua, components/inventory.lua, components/grogginess.lua, components/lootdropper.lua, componentutil.lua, util.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 青蛙与明眼青蛙（frog、lunarfrog）

## 快速判断

- [[reference/prefabs/pond-and-oasis|蛙塘]]的子代是普通青蛙。[[reference/components/frograin|蛙雨]]在生成时才从普通和明眼青蛙中选注册，月亮裂隙状态和幸运检定决定能否出明眼青蛙。[蛙塘子代](../../../raw/current/scripts/prefabs/pond.lua#L347-L367)、[选种并生成](../../../raw/current/scripts/components/frograin.lua#L51-L63)
- 两种蛙共用[[reference/stategraphs/SGfrog|青蛙状态图]]和[[reference/mechanisms/ai/frogbrain|青蛙行为树]]。舌击可能让受击者掉出物品，明眼青蛙另有平面伤害和致昏累积。[驱动与命中回调](../../../raw/current/scripts/prefabs/frog.lua#L156-L186)、[月蛙属性](../../../raw/current/scripts/prefabs/frog.lua#L228-L252)

## 注册与差异

| 注册与名称 | 主模拟差异 | 蛙腿和尸体 |
|---|---|---|
| `frog` 青蛙 | 100 生命、10 普通伤害、攻击周期参数 1 秒，附带睡眠组件。[构造](../../../raw/current/scripts/prefabs/frog.lua#L193-L210)、[数值](../../../raw/current/scripts/tuning.lua#L1486-L1489)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L345755-L345757) | 固定战利品表一份[[reference/prefabs/froglegs|蛙腿]]。可由公共尸体门禁留尸。[基表](../../../raw/current/scripts/prefabs/frog.lua#L179-L183)、[尸体门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1475)、[留尸判定](../../../raw/current/scripts/componentutil.lua#L1546-L1560) |
| `lunarfrog` 明眼青蛙 | 150 生命、10 普通伤害、5 平面伤害，攻击周期参数也是 1 秒。分端前添加 `lunar_aligned`、`gestaltmutant`、`soulless`，主模拟无睡眠组件。[变体构造](../../../raw/current/scripts/prefabs/frog.lua#L213-L252)、[数值](../../../raw/current/scripts/tuning.lua#L7989-L7997)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L347630-L347632) | 基表一份蛙腿，追加一份的基础概率为 50%，可经有效死因实体的幸运修正。`nocorpse` 封住公共尸体分支。[基表](../../../raw/current/scripts/prefabs/frog.lua#L179-L183)、[变体追加与禁尸](../../../raw/current/scripts/prefabs/frog.lua#L237-L249)、[基础概率](../../../raw/current/scripts/tuning.lua#L7995)、[概率修正和抽取](../../../raw/current/scripts/components/lootdropper.lua#L163-L207)、[尸体门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1475) |

共用工厂先设网络、蛙类及 `canbetrapped` 等标签，非主模拟在 `SetPristine` 后返回。主模拟启用跳平台并装落水、战斗、掉物等组件。[工厂分端](../../../raw/current/scripts/prefabs/frog.lua#L121-L167)、[共用组件](../../../raw/current/scripts/prefabs/frog.lua#L169-L188)、[双注册](../../../raw/current/scripts/prefabs/frog.lua#L257-L259)

## 生成、裂隙与掉物

- 蛙塘白天且非冬季的昼夜回调开启放蛙，离开白天停止并请求已出的子代回家。积雪回调另管结冰停放和解冻重启。子代接管同时记 `knownlocations.home` 并绑定 `homeseeker.home`。[昼夜分支](../../../raw/current/scripts/prefabs/pond.lua#L278-L301)、[积雪分支](../../../raw/current/scripts/prefabs/pond.lua#L145-L186)、[绑定家园](../../../raw/current/scripts/components/childspawner.lua#L457-L469)
- 蛙雨使用组件更新时记录的月亮裂隙状态。裂隙开启且针对该玩家的 `RiftPossession` 幸运检定通过，才创建 `lunarfrog`，基础机会为 60%。否则创建 `frog`。雨蛙生成后不存档，从高 35 处进入下落状态。普通青蛙的 `frogcorpse` 定义中，把尸体转成明眼青蛙的配置处于注释内。[裂隙状态更新](../../../raw/current/scripts/components/frograin.lua#L97-L117)、[检定与下落](../../../raw/current/scripts/components/frograin.lua#L51-L63)、[概率](../../../raw/current/scripts/tuning.lua#L7987)、[普通蛙尸定义与注释](../../../raw/current/scripts/prefabs/corpses_defs.lua#L696-L718)
- 战斗结算通过未格挡分支才调用蛙的 `OnHitOther`。伤害未重定向时，普通蛙尝试掉出一件，明眼蛙的循环上限是 `2 + 2 × random()`，整数步循环尝试两次或三次。盗取组件挑无 `nosteal` 的物品，库存有防偷保护、没有合格物品或掉出失败时，结果可少于尝试次数。玩家库存会依次查物品栏、手上拖动的物品和溢出容器，并以非整堆参数执行掉出。[战斗回调](../../../raw/current/scripts/components/combat.lua#L715-L731)、[两种蛙的次数与门禁](../../../raw/current/scripts/prefabs/frog.lua#L97-L119)、[抽取范围](../../../raw/current/scripts/tuning.lua#L7996-L7997)、[随机计算](../../../raw/current/scripts/util.lua#L551-L553)、[盗取](../../../raw/current/scripts/components/thief.lua#L11-L55)、[库存搜索](../../../raw/current/scripts/components/inventory.lua#L623-L636)、[实际掉出](../../../raw/current/scripts/components/inventory.lua#L721-L752)
- 明眼蛙的致昏分支独立于伤害重定向检查。原目标有 `grogginess` 且当前累积加 0.35 严格低于抗性时，调用加量接口，组件自身的免疫仍可挡下。[致昏门禁](../../../raw/current/scripts/prefabs/frog.lua#L97-L118)、[数值](../../../raw/current/scripts/tuning.lua#L7994)、[抗性](../../../raw/current/scripts/components/grogginess.lua#L114-L116)、[免疫与加量](../../../raw/current/scripts/components/grogginess.lua#L170-L193)

## 验证记录

- Steam build 26474873 静态核对两种注册、蛙塘和蛙雨、尸体条件及舌击掉物。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
