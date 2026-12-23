---
title: "一角鲸行为树（gnarwailbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: "mechanism"
summary: "查断角惊慌、水上作战、跟船编队、转向送礼者，以及先找食再抛物的候选门禁。"
aliases: ["gnarwailbrain", "一角鲸行为树", "一角鲸跟船", "一角鲸抛东西"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gnarwail.lua, brains/gnarwailbrain.lua, behaviours/leash.lua, behaviours/chaseandattack.lua, components/boatphysics.lua, entityscript.lua, simutil.lua, tuning.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 一角鲸行为树（gnarwailbrain）

## 快速判断

[[reference/prefabs/gnarwail|一角鲸]]用 `gnarwailbrain`，0.3 秒是根节点重评参数。优先断角惊慌、电围栏避险和水上交战，其后牵引跟船及靠近送礼者，再到避船、寻食、抛物和游荡。执行帧见[[reference/stategraphs/SGgnarwail|一角鲸状态图]]。 [实际安装](../../../../raw/current/scripts/prefabs/gnarwail.lua#L567-L569) [根顺序](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L219-L268)

## 作战、领袖和送礼

- 已断角时，当前战斗目标严格近于最大船半径加 2 且不在无船遮盖海面，才走惊慌避让。交战分支要求目标不在视觉地面，船面因而仍可参与。目标在船上时可进入追击节点，即使攻击组件有冷却；无平台则须冷却已过。追击按春季修正 15 秒与最大船半径加 13，攻击事件计数上限 2，命中与落空都计入。之后尝试跟随或面对，候选函数排除跳跃中的自己及带 `smallcreature` 的目标。 [根门禁](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L219-L244) [候选](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L185-L197) [常量和地面](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L8-L22) [地面定义](../../../../raw/current/scripts/entityscript.lua#L1847-L1859) [春季修正](../../../../raw/current/scripts/simutil.lua#L560-L562) [记数监听](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) [次数退出](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)
- 领袖无船时，裸海中取朝鲸方向的物理半径和再加 0.1；岸上找可游点，找不到以自身位置作锚。领袖有船时，船速平方大于 1 走编队，目标位置受半径 25 中带 `blocker` 或 `gnarwail` 的候选推开；较慢则取朝鲸方向离船心「最大船半径加 4」的点。超过鲸走速才把外层牵引距离缩到 0.5，内阈同为 0.5；达到走速已可要求跑。跟随期间每秒按船速调整跑速，远于指定船距时加 0.1 后夹在原走速与原跑速之间，失去领袖时恢复，潜游时跳过更新。 [船及无船锚点](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L59-L129) [牵引](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L244-L247) [执行](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) [队形与跑速](../../../../raw/current/scripts/prefabs/gnarwail.lua#L331-L381) [跟船速度](../../../../raw/current/scripts/prefabs/gnarwail.lua#L399-L443) [船速](../../../../raw/current/scripts/components/boatphysics.lua#L285-L287)
- 若找到正在尝试交易的可见活玩家，走向送礼者；半径参数为最大船半径加 16。没有送礼者且不忙才进一般取食和游荡子树。 [交易候选](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L131-L140) [范围](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L8-L16) [可见查找](../../../../raw/current/scripts/simutil.lua#L143-L156) [次序](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L245-L265)

## 找食、抛物与避船

- 常规分支先避开附近船。无战斗目标才尝试找食：上次吃食至今至少 15 秒或尚未吃过，找半径 15 内存在至少 3 秒、能吃且所在点不可步行的物。缓冲另外要求库存物已落稳且未被持有。 [先避船和找食](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L249-L256) [食物候选](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L142-L169) [食物间隔](../../../../raw/current/scripts/tuning.lua#L5119-L5123) [段长](../../../../raw/current/scripts/tuning.lua#L19-L20)
- 完整角、抛物时钟就绪，且无战斗目标或已有领袖，才在 15 内找不可步行点的海鱼或库存物，排除 `INLIMBO`、够不到、特效和鱼肉。有领袖时取无生命组件的候选，无领袖只取 `ediblefish_meat`。领袖作普通物品的抛向，海鱼留给自己；有鱼肉表的海鱼换成表中物品，本体抛的是循环最后取得的一件。抛物调用后关资格并重排 30 秒。 [候选与抛向](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L24-L57) [树门](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L257-L263) [抛物实现](../../../../raw/current/scripts/prefabs/gnarwail.lua#L291-L329) [时钟恢复](../../../../raw/current/scripts/prefabs/gnarwail.lua#L242-L246) [时长](../../../../raw/current/scripts/tuning.lua#L5119-L5123)
- 游荡参数 8；附近有船时偏向远离它。当前在涌浪或粗糙海域时只选这两种海点，已在其它地块时可接受别的海点。 [避船偏向](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L171-L183) [地块门](../../../../raw/current/scripts/brains/gnarwailbrain.lua#L203-L217)

## 验证记录

- Steam build 26474873 静态核对该脑的根优先级、编队和速度、交易侧候选、找食抛物及水域门禁。未运行游戏，未测试海况和船队轨迹。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物 AI 与行为树]]。
