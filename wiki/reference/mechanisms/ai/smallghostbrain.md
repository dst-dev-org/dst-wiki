---
title: "小惊吓行为树（smallghostbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查小惊吓如何按领队距离分流拾取、搜寻与指路，以及避战和无家消散的优先级。"
aliases: ["smallghostbrain", "小惊吓行为树", "小惊吓怎么找玩具", "小惊吓指路", "小惊吓避战"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/smallghostbrain.lua", "prefabs/smallghost.lua", "stategraphs/SGsmallghost.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小惊吓行为树（smallghostbrain）

## 快速判断

[[reference/prefabs/smallghost|小惊吓]]先尝试拾近处的任务玩具，再查避战、近程搜寻、跟随、方向提示与兜底游荡。距离按跟随领袖到各配对玩具计算。缓冲动作映射与专用拾取的实际结算见[[reference/stategraphs/SGsmallghost|状态图]]。 [装配](../../../../raw/current/scripts/prefabs/smallghost.lua#L531-L532) · [选目标](../../../../raw/current/scripts/brains/smallghostbrain.lua#L17-L45) · [根顺序](../../../../raw/current/scripts/brains/smallghostbrain.lua#L246-L303)

## 以领队为中心的寻物

| 距离或条件 | 分支 |
|---|---|
| 距最近登记玩具小于 2 | 只在小惊吓不忙且有领袖时提议 `PICKUP`，按距离找最近的登记实体。状态图要等拾取动画完成才消费。 [选目标](../../../../raw/current/scripts/brains/smallghostbrain.lua#L17-L45) · [平方阈值](../../../../raw/current/scripts/tuning.lua#L4794) · [动画结算](../../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L175-L188) |
| 小于 40 | 可触发近程搜寻。先安排可用的领袖台词，再优先近距跟随，兜底以领袖为中心、沿玩具方向偏移游荡。越出近程分支后可清近程台词标志，台词仍受 20 秒间隔影响。 [搜索范围](../../../../raw/current/scripts/brains/smallghostbrain.lua#L100-L109) · [台词和方向](../../../../raw/current/scripts/brains/smallghostbrain.lua#L195-L221) · [根分支](../../../../raw/current/scripts/brains/smallghostbrain.lua#L264-L280) |
| 40 至 180，两端均可 | 普通跟随之后才可生成方向提示。提示点按玩具和领袖的相对方向计算，再加入随机偏移。提交 `JUMPIN` 候选时设置 `is_hinting`。结束检查排在拾取、避战之后，实际运行时遇到领袖缺失、与领袖距离过远，或没有玩具/最近玩具超出 180 才清标志。领袖到玩具小于 40 会让近程搜寻成为候选，结束检查不因这条距离单独清标志。状态图在当前提示动画播完时根据标志继续或返回空闲。 [生成和结束判定](../../../../raw/current/scripts/brains/smallghostbrain.lua#L47-L98) · [范围参数](../../../../raw/current/scripts/tuning.lua#L4794-L4797) · [根与跟随优先级](../../../../raw/current/scripts/brains/smallghostbrain.lua#L246-L283) · [动画循环](../../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L273-L285) |

## 避战与无家退场

- 避战分支在直接拾取之后。附近单位当前瞄向领袖或组队战斗锁定领袖可即刻命中避战判断。其他分支检查存活、距离、本单位或领袖的战斗近期状态。优先拉开距离，仍处在交战监视范围则朝领袖看。 [参数和判定](../../../../raw/current/scripts/brains/smallghostbrain.lua#L114-L180) · [避战分支](../../../../raw/current/scripts/brains/smallghostbrain.lua#L231-L258)
- 无更高优先选择时，游荡中心取领袖位置或已知 `home`，同时等待 10 秒。走到末项时只有两者均无才进入消散。有家园的墓碑小惊吓还会由实体感应另行处理显身与隐藏。 [游荡与消散](../../../../raw/current/scripts/brains/smallghostbrain.lua#L284-L303) · [墓碑感应](../../../../raw/current/scripts/prefabs/smallghost.lua#L245-L277)

## 导航

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
