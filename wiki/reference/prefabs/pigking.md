---
title: "猪王（pigking）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "猪王在睡眠和小游戏激活时关闭交易，普通受礼按金价或万圣物品分支抛出物品。金腰带另查入夜时间、场地和危险，合格才开掷金小游戏。"
aliases: ["pigking", "猪王", "猪王受礼", "猪王换金", "猪王不收礼", "猪王睡觉", "猪王金腰带"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pigking.lua", "components/trader.lua", "componentactions.lua", "actions.lua", "stategraphs/SGpigking.lua", "map/layouts.lua", "map/static_layouts/default_pigking.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 猪王（pigking）

## 快速判断

- 夜幕给猪王置睡眠意图，实际进入睡眠状态时关闭交易。平时用 `GIVE` 递物，再由猪王校验递礼人和礼物。[昼夜](../../../raw/current/scripts/prefabs/pigking.lua#L129-L141) [睡眠开关](../../../raw/current/scripts/stategraphs/SGpigking.lua#L117-L129) [礼物验收](../../../raw/current/scripts/prefabs/pigking.lua#L587-L606)
- 给可换金的物品会在短延时后抛奖励。想开掷金应给金腰带，须另过时间、场地和危险门禁。[分流](../../../raw/current/scripts/prefabs/pigking.lua#L559-L581)

## 注册与活动状态

`pigking` 的简中名为「猪王」。例如世界生成的 `DefaultPigking` 静态布局放该注册。它以半径 2 的障碍物落地并带小地图标。主模拟挂交易组件和猪王状态图，监听 `isnight`。入夜时在空闲且小游戏未运行才立即睡下，从其他状态返空闲时再处理睡眠意图。离开睡眠状态即开放交易，随后播放醒转动画。小游戏激活期间另由小游戏回调关交易。[注册](../../../raw/current/scripts/prefabs/pigking.lua#L731) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349715-L349717) [布局](../../../raw/current/scripts/map/layouts.lua#L312-L317) [布点](../../../raw/current/scripts/map/static_layouts/default_pigking.lua#L169) [本体](../../../raw/current/scripts/prefabs/pigking.lua#L629-L663) [状态接线](../../../raw/current/scripts/prefabs/pigking.lua#L686-L711) [昼夜](../../../raw/current/scripts/prefabs/pigking.lua#L129-L141) [空闲衔接](../../../raw/current/scripts/stategraphs/SGpigking.lua#L32-L42) [睡醒](../../../raw/current/scripts/stategraphs/SGpigking.lua#L117-L146) [小游戏开关](../../../raw/current/scripts/prefabs/pigking.lua#L248-L268)

## 普通受礼

1. 交易候选可由物品的 `tradable` 组件与目标的 `trader` 标签收集。实际给予先跑 `AbleToAccept`，验收时再走 `WantsToAccept`。交易禁用、空礼物和不能接受的拟态物品可提前失败。猪王自定义可递检查，仅金腰带需另查开局。可递但不愿收的物品触发拒绝动作。[候选](../../../raw/current/scripts/componentactions.lua#L1869-L1875) [动作](../../../raw/current/scripts/actions.lua#L2304-L2329) [组件门禁](../../../raw/current/scripts/components/trader.lua#L103-L135) [拒绝](../../../raw/current/scripts/components/trader.lua#L159-L162) [猪王判定](../../../raw/current/scripts/prefabs/pigking.lua#L583-L606)
2. 验收要求正的 `goldvalue`、万圣夜活动期间正的 `halloweencandyvalue`，或金腰带注册。带 `merm` 标签的递礼者仅能交金腰带。普通受礼走吐金动画并排 2/3 秒后的抛投任务。结算生成与金价值相同数量的金块，逐项抛出 `tradefor` 清单物品，活动期间还可抛糖果等奖励。物品定值与换金口径归 [[reference/prefabs/pig-currency#猪王交易链tradable-主章节|猪王交易链]]。[验收](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606) [普通排程](../../../raw/current/scripts/prefabs/pigking.lua#L572-L580) [抛出表](../../../raw/current/scripts/prefabs/pigking.lua#L59-L126)

## 金腰带与小游戏

- **开局。** 距入夜须超过 4 时段（120 秒，时钟可用时），猪王不能已置睡眠标志。场地 12 内检查起火、建筑、残余游戏物件和可采拆物，猪王和两种方尖碑受例外。另查递礼者未燃烧或阴燃、猎犬未预警或进攻、24 内未出现所列敌对对象和有战斗目标的实体。上一局仍有精英在名册也拒开。[开局门禁](../../../raw/current/scripts/prefabs/pigking.lua#L559-L570) [场地](../../../raw/current/scripts/prefabs/pigking.lua#L271-L282) [危险](../../../raw/current/scripts/prefabs/pigking.lua#L284-L310) [距离与时间](../../../raw/current/scripts/tuning.lua#L451-L452) [时段单位](../../../raw/current/scripts/tuning.lua#L19)
- **生效与退场。** 游戏激活时停交易、暂停猎犬事件并开启场地建造限制，此时可暂时收起场内方尖碑。游戏停用时恢复交易并解除猎犬与建造限制，最后一个已登记精英移除才恢复已收起的方尖碑。金腰带的获取、轮数、得分和发奖见 [[reference/prefabs/pig-currency#金腰带链携带--开局|金腰带链]]。[场地与开关](../../../raw/current/scripts/prefabs/pigking.lua#L239-L268) [精英收尾](../../../raw/current/scripts/prefabs/pigking.lua#L699-L705)

## 验证记录

- 源码核验注册、布局示例、昼夜与交易时序、物品判定和小游戏场地开关。
- 未穷举玩家动作的通用附加条件、商品表和联机演出。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
