---
title: "月亮石（moonbase）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "修复森林月亮石后可插法杖。满月夜为唤星者魔杖转化或腐化国王魔杖净化充能。月兽会干扰，取杖、满月夜结束或石座工作量归零会中止充能。"
aliases: ["moonbase", "月亮石", "月台", "月亮石修复", "月亮石满月", "月亮石怎么插杖", "月亮石唤月者魔杖", "月亮石国王魔杖净化", "月亮石防守"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonbase.lua", "prefabs/moonrocknugget.lua", "prefabs/moonrockcrater.lua", "components/worldstate.lua", "components/moonbeastspawner.lua", "components/pickable.lua", "stategraphs/SGmoonpig.lua", "stategraphs/SGhound.lua", "map/rooms/forest/terrain_forest.lua", "map/static_layouts/moonbaseone.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月亮石（moonbase）

## 快速判断

- 用月岩类材料修好森林月亮石，在满月夜让唤星者魔杖或已腐化的国王魔杖留在座上充能。成功时前者变成唤月者魔杖，后者在原实体上解腐化。[修复](../../../raw/current/scripts/prefabs/moonbase.lua#L499-L534)、[充能门禁](../../../raw/current/scripts/prefabs/moonbase.lua#L257-L276)、[两种结果](../../../raw/current/scripts/prefabs/moonbase.lua#L459-L495)
- 充能期间可取杖，取走会停止。月兽把石座工作量打到零会抛出留在座上的杖。周围可用镐清掉的碎块见 [[reference/prefabs/moon-island-landmarks#月亮石碎块的采除|月亮石碎块]]。[取杖](../../../raw/current/scripts/prefabs/moonbase.lua#L390-L432)、[归零](../../../raw/current/scripts/prefabs/moonbase.lua#L195-L251)

## 修复和插杖

`moonbase` 实显「月亮石」，放在地表森林的 `MoonbaseOne` 布景。工作量初始 4，满值 6，没有普通工具工作动作。修复类别为月岩，月岩加 2 点，带孔月岩加 4 点。超过 4 点时走完好档，正常修复回调将它补到满并移除修复组件，空座重新允许交杖。[注册](../../../raw/current/scripts/prefabs/moonbase.lua#L725)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348395-L348397)、[房间](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L342-L350)、[放置](../../../raw/current/scripts/map/static_layouts/moonbaseone.lua#L77)、[工作量与动作](../../../raw/current/scripts/prefabs/moonbase.lua#L675-L697)、[完好判定](../../../raw/current/scripts/prefabs/moonbase.lua#L37-L39)、[修复与启用交易](../../../raw/current/scripts/prefabs/moonbase.lua#L278-L284)、[修复回调](../../../raw/current/scripts/prefabs/moonbase.lua#L499-L534)、[月岩](../../../raw/current/scripts/prefabs/moonrocknugget.lua#L42-L45)、[带孔月岩](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L77-L80)、[修复量](../../../raw/current/scripts/tuning.lua#L2135-L2139)、[工作量常量](../../../raw/current/scripts/tuning.lua#L2157-L2158)

交杖检查接受带 `icestaff` 标签、注册为 `king_cane` 或注册名以 `staff` 收尾的物品。交成功后禁收第二件并启用取杖。国王魔杖、有皮肤构建的杖保留原物品实体并挂为子实体，普通无皮肤杖移除原实体，记录产品名和剩余次数供取回时复建。能插入的杖只有符合充能门禁时才启动这场事件。[接受条件](../../../raw/current/scripts/prefabs/moonbase.lua#L306-L317)、[保存实体或登记产品](../../../raw/current/scripts/prefabs/moonbase.lua#L333-L387)、[取杖交还](../../../raw/current/scripts/prefabs/moonbase.lua#L390-L432)、[可取门禁](../../../raw/current/scripts/components/pickable.lua#L535-L555)

## 满月充能与产物

1. 启动查地表世界 `isfullmoon`，该标志要求夜晚与满月月相同时成立。座上还须有可取的唤星者魔杖（`yellowstaff`），或持有已腐化的杖实体。修好的空座可交杖。已有合格杖时，受到损伤后只要工作量仍大于零，充能可以继续。[世界标志](../../../raw/current/scripts/components/worldstate.lua#L72-L93)、[杖名与检测](../../../raw/current/scripts/prefabs/moonbase.lua#L19-L39)、[归零及正工作量](../../../raw/current/scripts/prefabs/moonbase.lua#L195-L276)
2. 满月标志开启时安排默认 10 秒起步延迟。满足条件时进入充能准备，使用未耗完的起步延迟且正常排程至少 1 秒。准备结束才启动默认 49.9 秒的正式计时，并开始月兽活动。中途插杖仍会尝试启动，满月夜结束前须留够结算时间。[入夜与退出](../../../raw/current/scripts/prefabs/moonbase.lua#L608-L622)、[起步计时](../../../raw/current/scripts/prefabs/moonbase.lua#L269-L276)、[正式计时](../../../raw/current/scripts/prefabs/moonbase.lua#L435-L458)、[时段单位](../../../raw/current/scripts/tuning.lua#L19)、[时长](../../../raw/current/scripts/tuning.lua#L2154-L2156)
3. 正式计时结束时仍有合格杖才结算。唤星者魔杖改为 `opalstaff`，即唤月者魔杖，转换清掉原杖使用次数记录。存实体的皮肤杖换成新实体时传递 `morph_skin` 和 `skin_id`。腐化国王魔杖走已有原物品的 `MakeUncorrupted`，仍留在石座等待取回。转化显示的附属冷星见 [[reference/prefabs/staffcoldlight]]。[结果与实体](../../../raw/current/scripts/prefabs/moonbase.lua#L459-L495)、[冷星归属](../../../raw/current/scripts/prefabs/moonbase.lua#L161-L179)、[唤星者译名](../../../raw/current/scripts/languages/chinese_s.po#L355615-L355617)、[唤月者译名](../../../raw/current/scripts/languages/chinese_s.po#L349460-L349462)、[国王魔杖译名](../../../raw/current/scripts/languages/chinese_s.po#L346980-L346982)

## 月兽干扰与中止

- 正式阶段的月兽组件唤醒附近石像，周期性查附近猎犬和疯猪并尝试转变，另按场内数量与可用落点生成月兽。月兽敲座扣工作量。石座实体休眠时，组件也可选出附近战斗实体模拟敲座，每次 1 点。[周期参数](../../../raw/current/scripts/components/moonbeastspawner.lua#L1-L10)、[唤醒与周期](../../../raw/current/scripts/components/moonbeastspawner.lua#L194-L208)、[转变门禁](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L102)、[离屏敲座](../../../raw/current/scripts/components/moonbeastspawner.lua#L116-L137)、[新生月兽](../../../raw/current/scripts/components/moonbeastspawner.lua#L139-L177)、[月猪敲座](../../../raw/current/scripts/stategraphs/SGmoonpig.lua#L267-L275)、[月犬敲座](../../../raw/current/scripts/stategraphs/SGhound.lua#L765-L773)
- 工作量归零会关交杖、抛回当前杖，停止充能计时和月兽活动。零量且无掉落组件时生成 1–2 枚月岩并挂该组件，修回正量会撤掉组件。未等成功便取杖，或满月夜结束，也会停计时，返回下次重新充能的状态。[归零掉落及中止](../../../raw/current/scripts/prefabs/moonbase.lua#L195-L255)、[其余停止分支](../../../raw/current/scripts/prefabs/moonbase.lua#L278-L301)、[取走与重查](../../../raw/current/scripts/prefabs/moonbase.lua#L390-L432)、[夜晚结束](../../../raw/current/scripts/prefabs/moonbase.lua#L608-L616)

## 验证记录

- 以 Steam build 26474873 核对修复、插入与取出、满月计时、两个产物分支和打坏后的中止。两件法杖的使用见 [[reference/prefabs/yellowstaff]] 与 [[reference/prefabs/opalstaff]]，国王魔杖的腐化见 [[reference/prefabs/staffs-more]]。
- 未核每种皮肤映射、月兽全部行动、全部地图布景或实际联机表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
