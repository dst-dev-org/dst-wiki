---
title: "大虎（ticoon）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "浣猫神龛供奉产物 ticoon_builder 召出大虎。大虎先收集同世界登记的捉迷藏点，再跟随制作者并选最近一处引路。领路完成会解除跟随，点位移除与主动放弃可让大虎进入退场流程。"
aliases: ["ticoon", "ticoon_builder", "大虎", "大虎供奉", "小浣猫捉迷藏向导"]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ticoon.lua", "prefabs/yot_catcoonshrine.lua", "components/builder.lua", "components/leader.lua", "components/questowner.lua", "components/hideandseekhidingspot.lua", "brains/ticoonbrain.lua", "stategraphs/SGticoon.lua", "entityscript.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "util.lua", "simutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 大虎（ticoon）

## 快速判断

- **职责与适用**。大虎 `ticoon` 是给玩家引路的同伴，供奉先制作内部实体 `ticoon_builder`，由它实际召出大虎。两个名称键的简中均为“大虎”。[注册](../../../raw/current/scripts/prefabs/ticoon.lua#L333-L372) · [简中](../../../raw/current/scripts/languages/chinese_s.po#L353200-L353207)
- **优先使用**。查获取见[神龛供奉与召出](#神龛供奉与召出)，查如何找猫及退出跟随见[跟踪、完成与退场](#跟踪完成与退场)。活动配置见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]，小浣猫的开局和结算见 [[reference/prefabs/kitcoon-den#猫狸收容与捉迷藏|小浣猫托儿所]]。[目标注册](../../../raw/current/scripts/prefabs/ticoon.lua#L89-L115) · [到达动作](../../../raw/current/scripts/brains/ticoonbrain.lua#L75-L89)
- **重要副作用**。任务开始时先从世界收集藏匿点，再给制作者添加大虎随从，最后按是否有点开始引路或提醒无点可找。没有藏匿点也照常跟随。到达指定点只完成领路，小浣猫的找到与否由藏匿点事件处理。[开始](../../../raw/current/scripts/prefabs/ticoon.lua#L89-L115) · [到达](../../../raw/current/scripts/prefabs/ticoon.lua#L162-L173) · [点位移除](../../../raw/current/scripts/prefabs/ticoon.lua#L64-L87)
- **修改边界**。服务端选目标、挂组件并执行 Brain 与 SG。客户端借 `follower` replica 判断谁可右键，真正开始任务由制作回调直接调用，场景开始动作仍被服务端拦住。[双端分界](../../../raw/current/scripts/prefabs/ticoon.lua#L248-L264) · [客户端候选](../../../raw/current/scripts/prefabs/ticoon.lua#L117-L134) · [动作执行](../../../raw/current/scripts/actions.lua#L5230-L5251)

## 注册与构造

| 注册名 | 工厂与端 | 差异与证据 |
|---|---|---|
| `ticoon` | `fn` 双端有 `catcoon` bank、`ticoon_build`、物理和 Network。主端装 `inspectable`、`health`、`combat`、`lootdropper`、`entitytracker`、`follower`、`locomotor`、`questowner`、`eater`、`sleeper`、`embarker`、`drownable`，通过 helper 装可燃、可冻、作祟恐慌，最后上 `ticoonbrain`／`SGticoon`。 | 常量生命 200、基础伤害 30，击杀掉落表为肉 50%、猫尾 5%；`lucky_goldnugget` 虽列依赖，当前共用掉落表未加入。[工厂](../../../raw/current/scripts/prefabs/ticoon.lua#L227-L326) · [参数](../../../raw/current/scripts/tuning.lua#L5313-L5316) · [依赖及掉落表](../../../raw/current/scripts/prefabs/ticoon.lua#L11-L22) · [注册](../../../raw/current/scripts/prefabs/ticoon.lua#L371-L372) |
| `ticoon_builder` | `builder_fn` 是非联网 `CLASSIFIED` 中转实体，`persists=false`，安排零延迟自删。仅主端接 `OnBuiltFn`。 | `OnBuiltFn` 在制作者附近召出大虎，随后直接调用任务开始并清掉中转实体。单独生成 `ticoon_builder` 只会执行自删任务。[中转构造](../../../raw/current/scripts/prefabs/ticoon.lua#L333-L372) |

## 神龛供奉与召出

1. **供奉条件**。接收羽毛的浣猫神龛提供 `CATCOONOFFERING=3` 的原型树。大虎配方用 1 幸运金块、`CATCOONOFFERING_THREE` 与 `nounlock` 供奉动作，`builder` 执行前还要检查制作者没有 `leader` 组件，或其带 `ticoon` 标签的随从计数是 0。这个计数只查该玩家的随从，既有大虎脱离跟随后就不再占该名额。[神龛](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L27-L35) · [配方](../../../raw/current/scripts/recipes.lua#L1149) · [执行检查](../../../raw/current/scripts/components/builder.lua#L683-L688) · [随从计数](../../../raw/current/scripts/components/leader.lua#L69-L86)
2. **真实建成链**。`builder` 生成 `ticoon_builder`，对这种无 `inventoryitem` 的产物先处理材料和 `buildstructure`，再走 `EntityScript:OnBuilt` 调用 `OnBuiltFn`。回调以制作者的位置为中心，用 2 单位半径尝试找可走点，失败就用原位置。生成 `ticoon` 后直接调用 `questowner:BeginQuest(builder)`。没有 `leader` 的制作者仍可在满足其余条件时完成制作、支付材料并召出大虎，随后任务开始失败，中转照常删除自己。神龛建造和供奉门见 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|神龛建造与供奉科技]]。[生成产物](../../../raw/current/scripts/components/builder.lua#L712-L727) · [非库存产物处理](../../../raw/current/scripts/components/builder.lua#L799-L833) · [分派](../../../raw/current/scripts/entityscript.lua#L1726-L1735) · [召出](../../../raw/current/scripts/prefabs/ticoon.lua#L333-L346) · [任务开始前置](../../../raw/current/scripts/prefabs/ticoon.lua#L89-L97)

## 跟踪、完成与退场

- **选点与引路**。大虎向 `TheWorld` 发 `ms_collecthiddenkitcoons`，已有 `hideandseekhidingspot` 组件的实体把自己追加到结果表。收集后给制作者添加大虎随从。结果非空时按大虎与点位坐标的距离平方选最近一处，写到 `entitytracker` 的 `tracking` 并监听点位移除。无点时写 `NOTHING_TO_TRACK`，仍保持跟随。领路中距离领袖过远会折返，附近没有领袖会等待。Brain 用点位坐标发起 `WALKTO`，传入 4 单位的到达距离。该步成功后执行 `CompleteQuest()`，将状态设为 `NEARBY` 并停止跟随，保留点位与移除监听。[世界收集](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L12-L16) · [启动与选点](../../../raw/current/scripts/prefabs/ticoon.lua#L89-L115) · [按坐标取最近](../../../raw/current/scripts/util.lua#L33-L49) · [距离常量](../../../raw/current/scripts/brains/ticoonbrain.lua#L14-L19) · [坐标动作](../../../raw/current/scripts/brains/ticoonbrain.lua#L57-L62) · [行为优先级](../../../raw/current/scripts/brains/ticoonbrain.lua#L75-L94) · [到达回调](../../../raw/current/scripts/prefabs/ticoon.lua#L162-L173)
- **找到、失去踪迹或放弃**。点位移除时默认 `SUCCESS`，当大虎仍有领袖且事件无 `finder` 或找到者不是领袖时改 `LOST_TRACK` 并通知领袖。随后清目标、停止动作、设 `persists=false`，交 `SGticoon` 做找到表现。跟随者本人可放弃，领袖攻击也尝试停止跟随并放弃。真正执行的放弃回调会卸点位监听、清跟随并设 `persists=false`；随后由状态图退场，或在实体休眠时回收。[找到者与事件](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L18-L47) · [点位移除](../../../raw/current/scripts/prefabs/ticoon.lua#L64-L87) · [领袖攻击](../../../raw/current/scripts/prefabs/ticoon.lua#L28-L37) · [放弃与休眠](../../../raw/current/scripts/prefabs/ticoon.lua#L132-L160) · [表现入口](../../../raw/current/scripts/stategraphs/SGticoon.lua#L23-L37)
- **实际清除**。找到事件直接切入 `happy_done`，动画队列结束时传 `true` 进入 `idle`，这次跳过退场检查，空闲动画播完再次进入 `idle` 时重查。放弃事件在实体没有 `busy` 标签时进 `hiss`，播完按普通方式进 `idle`。每次不带延后参数进入 `idle` 时，若 `persists=false` 且没有战斗目标，就切到 `despawn`，随后在 `despawn_loop` 的动画完成事件里通过 `ErodeAway` 渐隐并移除。实体休眠时若 `persists=false`，`OnEntitySleep` 可直接删除。[事件入口](../../../raw/current/scripts/stategraphs/SGticoon.lua#L29-L37) · [表现结束](../../../raw/current/scripts/stategraphs/SGticoon.lua#L265-L310) · [空闲门槛](../../../raw/current/scripts/stategraphs/SGticoon.lua#L49-L69) · [退场状态](../../../raw/current/scripts/stategraphs/SGticoon.lua#L313-L352) · [渐隐移除](../../../raw/current/scripts/simutil.lua#L575-L597) · [休眠移除](../../../raw/current/scripts/prefabs/ticoon.lua#L194-L198)
- **断线与读档**。失去领袖时，无缓存的玩家 userid 就尝试放弃。有缓存时留 120 秒重连时间，到期仍无领袖才尝试放弃。读档后重新绑定可恢复的点位监听，有缓存 userid 时也安排 120 秒任务，届时以该缓存是否仍在判断。`AbandonQuest()` 只在 `questing` 时执行，领路已经完成的大虎仍可等藏匿点的移除事件。[失去领袖](../../../raw/current/scripts/prefabs/ticoon.lua#L46-L62) · [读档恢复](../../../raw/current/scripts/prefabs/ticoon.lua#L200-L225) · [任务状态](../../../raw/current/scripts/components/questowner.lua#L66-L109)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对两注册与简中译名、制作和任务真实入口、查点、完成和退出条件。
- 未覆盖：多人同时制作、断线或回档、睡眠移除时机和检视文案实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
