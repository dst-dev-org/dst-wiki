---
title: "蚁狮上贡状态图（SGantlion）"
created: "2026-11-22"
updated: "2026-11-22"
type: stategraph
summary: "蚁狮和平态处理出场、离场、上贡和地陷演出。带奖贡品第 80 帧抛出谢礼，战斗贡品在吞咽动画完成后请求开战，仍可存档且未挂 `combat` 才装战斗图。"
aliases: ["SGantlion", "蚁狮和平状态图", "蚁狮上贡动画", "蚁狮谢礼帧", "蚁狮战斗贡品"]
tags: [state-machine]
dst_build: "steam-buildid:26474873"
sources: ["stategraphs/SGantlion.lua", "prefabs/antlion.lua", "prefabs/antlion_spawner.lua", "components/sinkholespawner.lua"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 蚁狮上贡状态图（SGantlion）

## 快速判断

- [[reference/prefabs/antlion|蚁狮]]在主模拟构造和退战时安装此图。图定义名为 `antlion`，初态 `idle`，生成点刷出新本体后显式发送 `enterworld`。 [图定义](../../../raw/current/scripts/stategraphs/SGantlion.lua#L582-L585) · [构造](../../../raw/current/scripts/prefabs/antlion.lua#L495-L504) · [恢复](../../../raw/current/scripts/prefabs/antlion.lua#L364-L381) · [生成点](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L6-L14)
- 上贡在宿主处理收取与奖品登记，此图接管发放、拒绝表现和开战交接。地陷动画监听组件的开始与结束，地点和波次由组件处理。 [贡品回调](../../../raw/current/scripts/prefabs/antlion.lua#L115-L164) · [收贡与地陷事件](../../../raw/current/scripts/stategraphs/SGantlion.lua#L100-L143) · [地陷组件](../../../raw/current/scripts/components/sinkholespawner.lua#L45-L73)

## 关键流程

### 贡品动作与排队

一般贡品动作允许在不忙、带 `caninterrupt`、冻结或解冻时插入。通过门禁会先解除冻结。忙且无法打断时只请求唤醒。`idle` 和部分动画收尾会检查积压动作，顺序为待发谢礼 → 待离场 → 战斗贡品 → 进行中的地陷。该排队顺序适用于 `TryActionState`，能立即响应的各事件另走自己的入口。 [状态门禁与顺序](../../../raw/current/scripts/stategraphs/SGantlion.lua#L34-L78) · [即时分流](../../../raw/current/scripts/stategraphs/SGantlion.lua#L106-L142) · [空闲检查](../../../raw/current/scripts/stategraphs/SGantlion.lua#L147-L164)

| 事件／动作 | 状态与时点 | 收尾或打断 |
|---|---|---|
| `onaccepttribute`，有待发奖品 | 进 `trinkettribute`，初始 `busy`／`nosleep`／`nofreeze`／`noelectrocute`，第 80 帧调 `GiveReward` 并解除 `noelectrocute`。 | 第 98 帧优先处理已积压动作或睡眠，否则释放其余限制。动画队列结束再检查下一步。 [事件](../../../raw/current/scripts/stategraphs/SGantlion.lua#L113-L120) · [检查手法](../../../raw/current/scripts/stategraphs/SGantlion.lua#L88-L98) · [动作与提交](../../../raw/current/scripts/stategraphs/SGantlion.lua#L286-L315) |
| `onaccepttribute`，无待发奖品 | `rocktribute` 播放吃贡品动作。第 85 帧先看积压动作及睡眠，再按结果释放忙碌、防睡、防冻限制。 | 动画结束的常规路径检查此时 `GetRageLevel()`，开心档播放 `hightributeresponse`。 [普通贡品](../../../raw/current/scripts/stategraphs/SGantlion.lua#L199-L226) · [开心表演](../../../raw/current/scripts/stategraphs/SGantlion.lua#L228-L259) · [怒气分档](../../../raw/current/scripts/prefabs/antlion.lua#L193-L198) |
| `onacceptfighttribute` | 总是先保存 `{ target, trigger }` 到 `wantstofightdata`。过门禁即进 `fighttribute`，否则等积压处理。 | 吞咽动画完成后先唤醒、解冻，再调 `StartCombat`。宿主要求实体仍可存档且尚无 `combat` 才切图。吞咽中风暴结束会先关持久化，忙碌时记录待离场，吞咽完成也无法通过切图门禁。 [请求记录](../../../raw/current/scripts/stategraphs/SGantlion.lua#L106-L112) · [动作状态](../../../raw/current/scripts/stategraphs/SGantlion.lua#L317-L344) · [宿主交接](../../../raw/current/scripts/prefabs/antlion.lua#L284-L334) · [风暴结束监听](../../../raw/current/scripts/prefabs/antlion.lua#L210-L221) · [关闭持久化](../../../raw/current/scripts/prefabs/antlion.lua#L103-L113) · [忙碌时排队](../../../raw/current/scripts/stategraphs/SGantlion.lua#L127-L133) · [[reference/stategraphs/SGantlion_angry#沙堡与沙刺|切换后的战斗招式]] |
| `onrefusetribute` | 通过动作门禁才进 `refusetribute`，第 48 帧先检查积压动作及睡眠。 | 动画结束执行通用收尾，默认回到 `idle`。 [入口](../../../raw/current/scripts/stategraphs/SGantlion.lua#L122-L126) · [拒绝动作](../../../raw/current/scripts/stategraphs/SGantlion.lua#L262-L284) |

### 出场、离场与地陷演出

- `enterworld` 先在生成点 2 单位内清理指定 `workable`，处理残桩，在 1.5 单位内清理花并尝试抛开符合条件的地面物品。离开状态时恢复物理碰撞配置，将蚁狮放回记录的生成点。 [出场处理](../../../raw/current/scripts/stategraphs/SGantlion.lua#L346-L405)
- `antlion_leaveworld` 在非忙时进 `leaveworld`，忙时排队。离场动画的第 35 帧关闭物理，动画结束后移除。宿主对已休眠个体直接调用 `Remove()`。 [离场排队](../../../raw/current/scripts/stategraphs/SGantlion.lua#L127-L133) · [离场动作](../../../raw/current/scripts/stategraphs/SGantlion.lua#L408-L436) · [宿主休眠路径](../../../raw/current/scripts/prefabs/antlion.lua#L103-L113)
- `onsinkholesstarted` 设置演出标记并尝试进入 `sinkhole_pre`，`onsinkholesfinished` 清标记。起手动画结束按标记进循环或收势，循环也用标记安排末轮。落点、塌陷及修复见 [[reference/prefabs/antlion-terrain-hazards#蚁狮地陷|蚁狮地陷]]。 [组件事件](../../../raw/current/scripts/stategraphs/SGantlion.lua#L134-L142) · [起手](../../../raw/current/scripts/stategraphs/SGantlion.lua#L439-L463) · [循环收尾](../../../raw/current/scripts/stategraphs/SGantlion.lua#L465-L523)

## 验证记录

- 源码审阅（2026-11-22，Steam buildid 26474873）覆盖宿主接入、贡品优先级和提交帧、出入场及地陷演出交接。
- 未覆盖公共睡眠、冻结、电击状态的全部时间线及动画长度实测。未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
