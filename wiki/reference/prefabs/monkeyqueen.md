---
title: "月亮码头女王（monkeyqueen）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月亮码头女王收带 monkeyqueenbribe 标签的礼物。猴咒或芜猴标记优先进除咒分支，可开启通行宽限。其余玩家交三种指定料理得漩涡地图，其他礼物换蓝图。"
aliases: ["monkeyqueen", "月亮码头女王", "猴女王", "女王香蕉换蓝图", "月亮码头女王去诅咒", "女王通行宽限"]
tags: [prefab, creature, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/monkeyqueen.lua", "map/static_layouts/monkeyisland_01.lua", "components/trader.lua", "prefabs/veggies.lua", "stategraphs/SGmonkeyqueen.lua", "prefabs/blueprint.lua", "components/cursable.lua", "curse_monkey_util.lua", "prefabs/cursed_monkey_token.lua", "brains/powdermonkeybrain.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po", "preparedfoods.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 月亮码头女王（monkeyqueen）

## 快速判断

- 女王未处于忙态时可收带 `monkeyqueenbribe` 的物品，包括生熟香蕉与香蕉料理。收礼后有猴咒或 `wonkey` 标记优先进除咒，其余玩家按礼物分流到漩涡地图或蓝图。[收礼门禁](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L20-L43) [香蕉标签](../../../raw/current/scripts/prefabs/veggies.lua#L157-L158) [料理标签](../../../raw/current/scripts/preparedfoods.lua#L537-L584) [收礼与发奖](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L84-L191)

## 岛上女王与收礼门禁

`monkeyqueen` 的简中实显为「月亮码头女王」。猴岛布局直接摆放该实体，公共侧设置地图图标、`talker` 与 `speech_override_fn`，主模拟才安装 `SGmonkeyqueen` 和 `talker.ontalk`。显示台词时，本地有玩家且该玩家无 `wonkey` 标记会改成猴语，收礼测试本身只用忙态和物品标签。[注册](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L199) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348355-L348357) [岛上放置](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L568) [构造](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L123-L173) [收礼与台词](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L20-L50)

主模拟在实体唤醒时添加 `updatelooper` 做靠近检测，实体休眠时移除整个组件。状态图的睡眠另算。先在 10 范围找可见活玩家，或同时有 `monkey`、`pirate` 标签且库存带 `monkeyqueenbribe` 物品的可见实体。命中可唤醒睡着的女王；未命中再查 15 范围，仍无目标且不在忙态、引导或睡眠中才入睡。[实体回调](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L112-L121) [挂载](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L191-L192) [距离与分支](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L17-L18) [实际近身查询](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L53-L79) [实体筛选](../../../raw/current/scripts/simutil.lua#L31-L42) [活玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L90)

主模拟由 `trader` 执行能否交付和所收物品两道测试，忙时返回 `QUEENBUSY`。普通单次交易从物品堆取一件，通过后传 `{ giver = giver, item = item }` 进 `getitem`，随后移除该件。符合标签的 [[reference/prefabs/tropical-gathered-fruits#香蕉的-monkeyqueenbribe-标签|生熟香蕉]] 均可交。`getitem` 只把 `bananapop`、`frozenbananadaiquiri`、`bananajuice` 三个 prefab 记作料理。自定义物品仅加标签能通过物品测试，不会被当作这三种料理。[[reference/prefabs/powder-monkeys#火药猴的猴屋与礼物|火药猴]]也有寻找女王递香蕉的行为。[组件接入](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L182-L189) [女王收礼](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L20-L43) [通用交易和拆堆](../../../raw/current/scripts/components/trader.lua#L104-L157) [标签来源](../../../raw/current/scripts/prefabs/veggies.lua#L157-L158) [火药猴递香蕉](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L467-L490)

## 香蕉换蓝图

`getitem` 收到 `animover` 且 `AnimDone()` 时，有正数猴咒或残留 `wonkey` 标记的送礼者先进入除咒分支。其余送礼者按 `giver.isplayer` 分流，真值进入 `giveitem`，否则进入无奖后段 `getitem_pst`。手动进态需传送礼者，仅加 `player` 标签不足以获奖。

`giveitem` 第 12 帧才结算，提前离态会错过奖励。三种指定料理换 `mapscroll_pirate`，先加 `nosteal`，再调 `MakeWhirlpoolScroll()` 转为[[reference/prefabs/mapscroll|漩涡地图]]并抛出。其他礼物按顺序考虑 `boat_cannon_kit`、`cannonball_rock_item`、`dock_kit`、`dock_woodposts_item`、`turf_monkey_ground`。[蓝图清单](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L14-L20) [收礼结算](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L136-L202)

以女王为中心，在 16 范围内扫描带 `_inventoryitem` 标记的 [[reference/prefabs/blueprints|蓝图]]，记下属于清单者的最大序号。按顺序考虑更靠后的配方，选第一个送礼者未学的配方。无建造组件时按都未学处理。若筛不到，五项中随机抽一项，可重复。女王抛出对应蓝图后加 `nosteal`。两类奖励都从 `pt.y = 6` 调 `FlingItem`，送礼者仍有效时才临时设为抛掷目标，抛出后清空目标。[抛掷参数](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L175-L178) 配方专用蓝图可用 `prefab == "blueprint"` 和 `recipetouse` 识别。[扫描蓝图](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L22-L40) [顺序、回退和抛出](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L153-L191) [蓝图字段](../../../raw/current/scripts/prefabs/blueprint.lua#L120) [专用蓝图构造](../../../raw/current/scripts/prefabs/blueprint.lua#L205-L242)

## 去诅咒与通行宽限

除咒前摇动画结束时，会创建一个引导道具，送礼者失效时放在女王处。送礼者仍有效且有库存时，如果具备 `cursable`，女王调用 `RemoveCurse("MONKEY", n)`。`givenpreparedfood` 为真时 n 为 10，其余为 4。组件查库存至多消耗 n 枚对应令牌，猴咒计数另减 n，最低归零。已变成芜猴者在归零时会排恢复变身任务。飞向女王的道具再通知引导成功或失败，此时前面的扣除已经结算。令牌和变身链见 [[reference/prefabs/monkey-holo#猴子诅咒链|猴咒令牌]]。[除咒时点](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L241-L286) [扣除与撤咒](../../../raw/current/scripts/components/cursable.lua#L26-L55) [恢复任务](../../../raw/current/scripts/curse_monkey_util.lua#L33-L50) [芜猴译名](../../../raw/current/scripts/languages/chinese_s.po#L333445-L333447) [引导结果](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L125-L137) [道具接近](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L176-L187)

有效且有库存的送礼者走到这一分支时，余下令牌数的检查为「≥0」，因此即使尚有诅咒也会开启或刷新女王自身的 `right_of_passage` 计时。默认半个世界日（240 秒）。火药猴的选打目标逻辑会在对应检查处见计时即返回，这个判断位于部分容器分支之后。计时结束时女王向 40 范围内的海盗发出到期台词事件。[开表条件](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L260-L277) [时长](../../../raw/current/scripts/tuning.lua#L6811) [世界日](../../../raw/current/scripts/tuning.lua#L19-L20) [火药猴分支](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L272-L287) [到期通知](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L80-L95)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。交易认标签，三种指定料理才给 10 层除咒或漩涡图，其余为 4 层或蓝图。先判猴咒，再看 giver.isplayer，发奖态第 12 帧抛出。仅静态核对，未实机测试。
- 已按 Steam build 26474873 静态复核注册、译名、收礼拆堆、动画分流、蓝图筛选、扣咒及通行计时消费者。海盗行为全树、地图各变体生成率和联机实测未覆盖。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
