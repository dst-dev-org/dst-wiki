---
title: "查理舞台的地板、台沿与座位"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "帷幕主体为查理剧场重建三类不可点部件。地板给在场对象临时地面参数并在主模拟发 onstage，台沿装饰边界，座位由镀金发条骑士读作跟随目标。"
aliases: ["charlie_stage", "charlie_stage_lip", "charlie_seat", "查理舞台地板", "查理舞台台沿", "查理舞台座位", "镀金发条骑士看戏", "onstage"]
tags: [prefab, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/charlie_stage.lua", "entityscript.lua", "components/locomotor.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "stategraphs/SGwilson.lua", "brains/knightbrain.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 查理舞台的地板、台沿与座位

## 快速判断

- 地板、台沿和座位都是不可点的剧场部件。要查开演动作、冷却或奖励，见[[reference/prefabs/charlie-stage-post#开演奖励与冷却|帷幕主体]]；要查换节目单和念台词，见[[reference/prefabs/charlie-stage-actors#装剧本开演与收尾|装剧本、开演与收尾]]。[主体装配](../../../raw/current/scripts/prefabs/charlie_stage.lua#L274-L307) [演出组件](../../../raw/current/scripts/prefabs/charlie_stage.lua#L604-L608)
- 要改站上舞台时的移动或说话表现，顺着地板的检测任务查 `locomotor` 与玩家状态图。要改镀金发条骑士的看戏站位，查座位标签和骑士行为树。[地板检测](../../../raw/current/scripts/prefabs/charlie_stage.lua#L331-L365) [骑士站位](../../../raw/current/scripts/brains/knightbrain.lua#L242-L288)

## 注册与构造

| 注册名 | 工厂与初始化 | 实际放置关系 |
|---|---|---|
| `charlie_stage`（地板） | `fn` 创建联网贴地背景，标签含 `stage`、`DECOR`、`NOCLICK`，在端分界前排地板检测任务。发条骑士活动启用时换 `charlie_stage_yoth` build。 | 每次布置时用 `AddChild` 挂到帷幕主体。主模拟设 `persists = false`，挂唤醒／休眠回调。[构造](../../../raw/current/scripts/prefabs/charlie_stage.lua#L479-L513) [父子装配](../../../raw/current/scripts/prefabs/charlie_stage.lua#L297-L301) |
| `charlie_stage_lip`（台沿） | `lipfn` 播 `charlie_stage` 的 `lip` 动画，置背景层，带 `DECOR`、`NOCLICK`。主模拟设 `persists = false`。 | 每次布置时用 `AddChild` 挂到帷幕主体。[构造](../../../raw/current/scripts/prefabs/charlie_stage.lua#L515-L545) [父子装配](../../../raw/current/scripts/prefabs/charlie_stage.lua#L297-L301) |
| `charlie_seat`（座位） | `seatfn` 创建联网背景部件，播放 `test`，带 `DECOR`、`NOCLICK`、`charlie_seat`。主模拟设 `persists = false`。 | 每次布置独立放四张，先尝试以台为中心、半径 6 的可走偏移，失败才用原偏移。[构造](../../../raw/current/scripts/prefabs/charlie_stage.lua#L646-L672) [放置](../../../raw/current/scripts/prefabs/charlie_stage.lua#L303-L307) [偏移回退](../../../raw/current/scripts/prefabs/charlie_stage.lua#L236-L245) |

同一文件末尾分开返回三种部件和帷幕主体。上表中文为部件描述，使用注册名定位。[注册表](../../../raw/current/scripts/prefabs/charlie_stage.lua#L675-L678)

## 关联机制导航

| 对象 | 消费条件与结果 | 源码入口 |
|---|---|---|
| `locomotor`／地面检测 | 地板零延时启动周期任务，立即执行首轮。主模拟以 4.3 为半径查带 `locomotor` 标签的实体，排除 `flying`、`ghost`、`playerghost`、`INLIMBO`、`FX`、`DECOR`，向每个命中实体推送临时倍率 `1.0`、临时地皮 `MOSAIC_GREY`，再发 `onstage`。客户端只给距离严格小于 4.3、拥有移动组件且不带 `playerghost` 的本地玩家推倍率和地皮。 | [筛选与调度](../../../raw/current/scripts/prefabs/charlie_stage.lua#L331-L365) [倍率消费与过期](../../../raw/current/scripts/components/locomotor.lua#L654-L691) |
| 玩家 `onstage`／`SGwilson` | 主模拟玩家监听 `onstage`，反复刷新默认 `FRAMES` 长度的在台标记。`IsActing()` 会认可该标记或状态图的 `acting` 标签。说话时若通过未在说话、未骑乘等检查，状态图可进入 `acting_talk` 或 `acting_mime`。 | [事件接线](../../../raw/current/scripts/prefabs/player_common.lua#L709-L712) [在台标记](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1001-L1017) [说话状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2173-L2182) |
| `GildedStageSeating` | 镀金骑士的领队有 `stageactor` 且 `GetStage()` 有值时，行为树才启用看戏节点。以该舞台为中心在半径 15 查 `charlie_seat`，按源码的物理阻挡筛选及编队序号选目标；无对应座位时仍有后续跟随节点。 | [座位筛选](../../../raw/current/scripts/brains/knightbrain.lua#L242-L288) [节点门禁与后备](../../../raw/current/scripts/brains/knightbrain.lua#L303-L315) |

## 常见陷阱与限制

- 帷幕正常移除会走 `AddChild` 对应的子体清理，地板和台沿随主体移除。座位走独立位置放置，清理模组自建剧场时需另外跟踪座位。主模拟地板休眠会取消检测任务，唤醒再启动；临时移动参数由 `locomotor` 自行过期。[放置边界](../../../raw/current/scripts/prefabs/charlie_stage.lua#L297-L307) [子体登记](../../../raw/current/scripts/entityscript.lua#L921-L934) [父体移除](../../../raw/current/scripts/entityscript.lua#L1787-L1791) [检测任务](../../../raw/current/scripts/prefabs/charlie_stage.lua#L367-L377) [移动参数过期](../../../raw/current/scripts/components/locomotor.lua#L671-L689)
- 地板的活动外观读取 `IsSpecialEventActive(SPECIAL_EVENTS.YOTH)`，世界如何启用活动见[[reference/prefabs/event-dependencies|活动依赖与模式装配]]。骑士看戏的行为树还要读取领队当前绑定的舞台，站到地板触发 `onstage` 是玩家说话表现的独立入口。[外观选择](../../../raw/current/scripts/prefabs/charlie_stage.lua#L486-L500) [骑士门禁](../../../raw/current/scripts/brains/knightbrain.lua#L303-L315) [玩家标记](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1008-L1017)

## 验证记录

- 已审阅 Steam build 26797476 的三项注册、布置调用、地面和说话消费者、骑士站位与移除分支。部件无直接对应的简中 `STRINGS.NAMES` 键，使用效果描述。
- 未覆盖引擎的动画资源表现、实际座位选择次序及网络预测误差。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/stage-performance-index|舞台与查理事件]]。
