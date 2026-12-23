---
title: "尘蛾行为树（dustmothbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查尘蛾的逃离、卡住脱困、修巢、找食和掸尘顺序。"
aliases: [dustmothbrain, 尘蛾行为树, 尘蛾逃跑, 尘蛾不吃, 尘蛾卡住]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/dustmoth.lua, brains/dustmothbrain.lua, behaviours/runaway.lua, behaviours/wander.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 尘蛾行为树（dustmothbrain）

## 快速判断

[[reference/prefabs/dustmoth|尘蛾]]的根节点重评参数为 0.25 秒，先试惊慌、避电围栏和逃离，再处理卡住，之后才依次试修巢、吃食、掸尘和游荡。实际动作在[[reference/stategraphs/SGdustmoth|尘蛾状态图]]里结算。[挂载](../../../../raw/current/scripts/prefabs/dustmoth.lua#L235-L240)、[节点顺序](../../../../raw/current/scripts/brains/dustmothbrain.lua#L109-L134)

## 逃离、脱困和任务候选

- 逃离用 3.5 的搜索半径参数和严格超过 6 的安全距离。第一格空时先试逃离任一可见的 `scarytoprey` 候选，排除 `NOCLICK`。下一条逃离还排除 `player`，第一格被任何物品占用时也会尝试这条。[威胁条件](../../../../raw/current/scripts/brains/dustmothbrain.lua#L8-L25)、[两级顺序](../../../../raw/current/scripts/brains/dustmothbrain.lua#L109-L116)、[字符串模式](../../../../raw/current/scripts/behaviours/runaway.lua#L4-L26)、[候选与结束](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179)、[可见筛选](../../../../raw/current/scripts/simutil.lua#L31-L42)
- 非忙碌时每隔 0.5 秒测水平位移，位移不超过 0.25 则积时，超过则清零。达到 6 秒且有缓冲动作、当时不忙，行为树才清动作并打开 4 秒的脱困游荡窗口。离屏停用位置采样，唤醒重排。[采样常量](../../../../raw/current/scripts/prefabs/dustmoth.lua#L38-L39)、[采样与休眠](../../../../raw/current/scripts/prefabs/dustmoth.lua#L87-L114)、[唤醒](../../../../raw/current/scripts/prefabs/dustmoth.lua#L173-L175)、[脱困分支](../../../../raw/current/scripts/brains/dustmothbrain.lua#L118-L125)
- 修巢须不忙、已蓄能，家园实体有效且巢的 `workable.workable` 为假。吃食则须不忙且未蓄能，优先用第一格的 `dustmothfood`，否则在半径 32 内找可见、存在至少 1 秒且位于有效地面的同标签物件，排除 `outofreach` 和 `INLIMBO`。食物搜索和掸尘都可能触发寻找动画。连续两次触发须隔严格超过 12 秒，每次在该门禁后按 35% 尝试。[修巢入口](../../../../raw/current/scripts/brains/dustmothbrain.lua#L44-L54)、[找食](../../../../raw/current/scripts/brains/dustmothbrain.lua#L57-L87)、[搜索动画](../../../../raw/current/scripts/brains/dustmothbrain.lua#L17-L40)、[冷却值](../../../../raw/current/scripts/tuning.lua#L5750)
- 不忙且允许掸尘时，在半径 14 查可见 `dustable` 并排除 `INLIMBO`。用 `PET` 缓冲动作接近，距目标参数为目标物理半径加 1，无物理时为 1.5。最后才用 `knownlocations.home` 游荡，有坐标且距它严格超过 40 时转回该点。缺少家点时照常从当前位置选方向。[掸尘与顺序](../../../../raw/current/scripts/brains/dustmothbrain.lua#L90-L105)、[家点参数](../../../../raw/current/scripts/brains/dustmothbrain.lua#L127-L132)、[游荡执行](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
