---
title: "月亮码头女王（monkeyqueen）"
created: "2026-11-21"
updated: "2026-11-21"
type: prefab
summary: "月亮码头女王收生熟香蕉。收礼动画结束后，有猴咒或保留芜猴标记的送礼者优先进除咒分支，普通玩家按附近蓝图和已学配方决定蓝图掉落。去咒流程可开启女王侧通行宽限。"
aliases: ["monkeyqueen", "月亮码头女王", "猴女王", "女王香蕉换蓝图", "月亮码头女王去诅咒", "女王通行宽限"]
tags: [prefab, creature, worldgen]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/monkeyqueen.lua", "map/static_layouts/monkeyisland_01.lua", "components/trader.lua", "prefabs/veggies.lua", "stategraphs/SGmonkeyqueen.lua", "prefabs/blueprint.lua", "components/cursable.lua", "curse_monkey_util.lua", "prefabs/cursed_monkey_token.lua", "brains/powdermonkeybrain.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月亮码头女王（monkeyqueen）

## 快速判断

- 女王未处于忙态时可收带 `monkeyqueenbribe` 的生香蕉和熟香蕉。收礼后有猴咒或 `wonkey` 标记优先进除咒，普通玩家走蓝图结算。[收礼门禁](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L19-L47) [香蕉标签](../../../raw/current/scripts/prefabs/veggies.lua#L157-L158) [完成收礼动画](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L81-L119)

## 岛上女王与收礼门禁

`monkeyqueen` 的简中实显为「月亮码头女王」。猴岛布局直接摆放该实体，实体使用女王地图图标和独立状态图。显示台词时，本地有玩家且该玩家无 `wonkey` 标记会改成猴语，收礼测试本身只用忙态和物品标签。[注册](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L193) [译名](../../../raw/current/scripts/languages/chinese_s.po#L345650-L345652) [岛上放置](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L568) [构造](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L119-L161) [收礼与台词](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L19-L54)

可见活玩家或随身带生熟香蕉的实体靠近时，睡着的女王会切到苏醒。检测函数固定用 10 范围查询，睡眠分支也调用这同一范围。无人触发且女王未在忙态、引导或睡眠中时，她才进入睡眠动画。[距离与分支](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L12-L13) [实际近身查询](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L57-L78) [活玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L90)

主模拟由 `trader` 执行能否交付和所收物品两道测试，忙时返回 `QUEENBUSY`。普通单次交易从物品堆取一件，通过后进入收礼动画并移除该件。符合标签的 [[reference/prefabs/tropical-gathered-fruits#香蕉的-monkeyqueenbribe-标签|生熟香蕉]] 均可交，[[reference/prefabs/powder-monkeys#火药猴的猴屋与礼物|火药猴]]也有寻找女王递香蕉的行为。[组件接入](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L172-L183) [女王收礼](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L19-L47) [通用交易和拆堆](../../../raw/current/scripts/components/trader.lua#L104-L157) [标签来源](../../../raw/current/scripts/prefabs/veggies.lua#L157-L158) [火药猴递香蕉](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L467-L490)

## 香蕉换蓝图

收礼动画结束时，有正数猴咒或残留 `wonkey` 标记的送礼者先进入除咒分支。其余送礼者须带 `player` 标签才会出蓝图。女王按顺序考虑 `boat_cannon_kit`、`cannonball_rock_item`、`dock_kit`、`dock_woodposts_item`、`turf_monkey_ground`。[蓝图清单](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L16-L22) [收礼结算](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L61-L119)

以女王为中心，在 16 范围内扫描带 `_inventoryitem` 标记的 [[reference/prefabs/blueprints|蓝图]]，记下属于清单者的最大序号。按顺序考虑更靠后的配方，选第一个送礼者未学的配方。无建造组件时按都未学处理。若筛不到，五项中随机抽一项，可重复。女王抛出对应蓝图并加 `nosteal`。配方专用蓝图可用 `prefab == "blueprint"` 和 `recipetouse` 识别。[扫描蓝图](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L24-L42) [顺序、回退和抛出](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L95-L117) [蓝图字段](../../../raw/current/scripts/prefabs/blueprint.lua#L120) [专用蓝图构造](../../../raw/current/scripts/prefabs/blueprint.lua#L205-L242)

## 去诅咒与通行宽限

除咒前摇动画结束时，会创建一个引导道具。送礼者仍有效且有库存时，如果具备 `cursable`，女王调用 `RemoveCurse("MONKEY", 4)`。组件查库存至多消耗四枚对应令牌，猴咒计数另减 4，最低归零。已变成芜猴者在归零时会排恢复变身任务。飞向女王的道具再通知引导成功或失败，此时前面的扣除已经结算。令牌和变身链见 [[reference/prefabs/monkey-holo#猴子诅咒链|猴咒令牌]]。[除咒时点](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L143-L180) [扣除与撤咒](../../../raw/current/scripts/components/cursable.lua#L26-L55) [恢复任务](../../../raw/current/scripts/curse_monkey_util.lua#L33-L50) [芜猴译名](../../../raw/current/scripts/languages/chinese_s.po#L330800-L330802) [引导结果](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L125-L137) [道具接近](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L176-L187)

有效且有库存的送礼者走到这一分支时，余下令牌数的检查为「≥0」，因此即使尚有诅咒也会开启或刷新女王自身的 `right_of_passage` 计时。默认半个世界日（240 秒）。火药猴的选打目标逻辑会在对应检查处见计时即返回，这个判断位于部分容器分支之后。计时结束时女王向 40 范围内的海盗发出到期台词事件。[开表条件](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L159-L175) [时长](../../../raw/current/scripts/tuning.lua#L6793) [世界日](../../../raw/current/scripts/tuning.lua#L19-L20) [火药猴分支](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L272-L287) [到期通知](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L79-L94)

## 验证记录

- 已按 Steam build 26474873 静态复核注册、译名、收礼拆堆、动画分流、蓝图筛选、扣咒及通行计时消费者。海盗行为全树、地图各变体生成率和联机实测未覆盖。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
