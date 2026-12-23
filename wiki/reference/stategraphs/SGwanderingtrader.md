---
title: "流浪商人状态图（SGwanderingtrader）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查流浪商人的露出、交易演出和收摊，以及传送／舞台隐藏的第 24 帧和到达时的第 2 帧。"
aliases: ["SGwanderingtrader", "流浪商人状态图", "流浪商人露出", "流浪商人隐藏帧", "流浪商人交易演出"]
tags: [mechanism, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wanderingtrader.lua, stategraphs/SGwanderingtrader.lua, stategraph.lua, entityscript.lua, simutil.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 流浪商人状态图（SGwanderingtrader）

## 快速判断

[[reference/prefabs/wanderingtrader|流浪商人]]主模拟挂 `SGwanderingtrader`，从 `idle` 开始。实体有库存并露出时可启用商店，玩家完成交换的反馈才送 `dotrade`。状态图负责演出，交换的材料与额度结算在[[reference/prefabs/wanderingtrader#货表交换和时钟|主体的交易流程]]。 [挂载](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L573-L585) · [图定义](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L414-L417) · [商店开闭](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L462-L478) · [激活反馈](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L113-L120)

## 露出、交易反馈与收摊

- `ShouldKeepShowingWares()` 在 `sg.mem.trading` 已置位，或严格 4 范围有可见活玩家时为真。清醒且空闲时满足就进 `trading_start`。行走中先转 `walk_stop`，收步动画结束仍满足才露出。走路帧可暂加自身速度 ×0.35 修正，离态清理。 [展示门](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L6-L13) · [近人函数](../../../raw/current/scripts/simutil.lua#L64-L90) · [半径](../../../raw/current/scripts/tuning.lua#L344) · [空闲与走路](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L33-L124)
- `trading_start` 入态停止移动、露出，按实际库存启用工作站。露出播完若仍满足展示门，再播交易前摇，否则播收掩。交易循环正常播完会先记 `keeprevealed`，再按门禁续播或转 `trading_stop`。若更新中先失去展示门，直接进 `trading_stop` 时没有该交接标志，循环离态先撤露出、拆工作站，收摊入态再露出并按库存决定是否装回。收摊动画播完会重新检查展示门，选择再开场或盖回伪装。 [露出与交接](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L127-L164) · [交易循环两条出口](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L165-L197) · [收摊](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L198-L241) · [实体显隐](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L470-L478)
- 工作站激活先记 `didtrade` 并送反馈，图端只在当时未忙碌才切 `dotrade`。缺货时立即播对应台词并设 15 秒说话冷却，其余成交在 `didtrade` 仍置位时走说话冷却门，未置位则直接播。忙碌可跳过这段演出，材料与额度已经在制作链处理。`dotrade` 播完回交易循环，收摊入态按 `didtrade` 选有无成交的台词，并清已成交标志。 [反馈设置](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L113-L120) · [说话冷却](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L90-L101) · [图端门](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L20-L25) · [演出](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L242-L271) · [收摊台词](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L198-L213)

## 路线传送和舞台隐藏

| 入口 | 可见性与收尾 |
|---|---|
| 路线 `teleport` | 清醒预传送先保存 `HiddenActionFn` 并入消失动画。第 24 帧去影子、加状态 `invisible` 和实体 `NOCLICK`。播完或实体休眠会触发挂起回调，先清回调，再排零延时传送。清醒时收到 `arrive` 可走全局到达态，仍在 `teleport` 且已休眠时此状态会消费该事件并回 `idle`。 [挂起与清理](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L407-L427) · [休眠入口](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L480-L484) · [传送演出](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L304-L343) · [事件分派](../../../raw/current/scripts/stategraph.lua#L463-L471) |
| 舞台 `hide`／`hiding` | 先暂停隐藏路线原因。醒着进 `hide`，第 24 帧去影子并加不可见和不可点。若隐藏回调仍挂起，`hide` 处理 `animover` 或实体实际进入休眠时会执行它，先进入 `hiding` 再移出场景。收到请求时已休眠则直接执行。`hide` 无 `busy` 标签，先前排队的全局 `dotrade` 可在隐藏演出中切走。`hide` 离态恢复影子、清 `NOCLICK`，会保留 `HiddenActionFn`，下一次实际休眠仍可能处理。 [实体隐藏](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L429-L447) · [休眠入口](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L480-L484) · [隐藏演出](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L377-L411) · [全局成交事件](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L20-L25) · [入队入口](../../../raw/current/scripts/entityscript.lua#L1330-L1344) · [入队记状态](../../../raw/current/scripts/stategraph.lua#L392-L398) · [局部交给全局](../../../raw/current/scripts/stategraph.lua#L463-L479) |
| `arrive` | 独立全局事件或舞台显示回调可进到达态。入态不可见、无影子、不可点，第 2 帧恢复影子和点击并撤 `invisible` 状态标签。提前离态也恢复影子和点击，正常播完回空闲。 [全局入口](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L26-L29) · [显示回调](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L443-L447) · [到达](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L345-L375) |

## 验证记录

- Steam build 26474873 静态核对购物演出、舞台隐藏、路线传送和到达的状态与时点。未运行游戏，未重放多事件到达顺序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
