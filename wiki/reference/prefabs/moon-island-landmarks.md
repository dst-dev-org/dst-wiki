---
title: "天体裂缝与月亮石碎块"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "天体裂缝按月相发光并提供光环，可用指定部件变成天体设施。隐士岛的堵裂缝按时喷气。森林月亮石附近的月亮石碎块可采除，完工播放岩石碎裂音效。"
aliases: ["moon_fissure", "天体裂缝", "moon_fissure_plugged", "堵住的裂缝", "moonrock_pieces", "月亮石碎块", "天体裂缝月相", "天体裂缝怎么放部件", "天体裂缝光环", "月亮石碎块怎么挖", "月亮石碎块掉落"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moon_fissure.lua", "prefabs/moon_altar_pieces.lua", "prefabs/moonrock_pieces.lua", "prefabs/rock_break_fx.lua", "prefabs/hermitcrab.lua", "components/repairable.lua", "components/sanityaura.lua", "map/rooms/forest/terrain_moonisland.lua", "map/rooms/forest/terrain_forest.lua", "map/static_layouts/hermitcrab_01.lua", "map/static_layouts/moonbaseone.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体裂缝与月亮石碎块

## 快速判断

- 月岛的天体裂缝随月相变光，有光的档位可提供正光环。交指定天体部件会消耗部件并在原处换成对应天体设施。[光档](../../../raw/current/scripts/prefabs/moon_fissure.lua#L25-L43)、[入槽](../../../raw/current/scripts/prefabs/moon_fissure.lua#L69-L83)、[消耗并回调](../../../raw/current/scripts/components/repairable.lua#L164-L182)
- 在森林的月亮石布景中，月亮石碎块可用镐清掉，正常采尽只出岩石碎裂音效。要修复可收法杖的主体，见 [[reference/prefabs/moonbase|月亮石]]。[布景](../../../raw/current/scripts/map/static_layouts/moonbaseone.lua#L77-L99)、[完工](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L28-L31)、[动作](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L51-L58)

## 天体裂缝的月相与入槽

`moon_fissure` 实显「天体裂缝」，例如在月岛 `MoonIsland_IslandShard` 房间作为散布候选。[注册](../../../raw/current/scripts/prefabs/moon_fissure.lua#L290)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348645-L348647)、[月岛布点例](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L2-L21)

- 裂缝读取世界 `moonphase`，同一月相的昼夜共用档位。新月不亮。四分之一月、半月、四分之三月、满月依次取目标光照半径 3、6、11、11。满月额外增加裂纹层，与四分之三月使用相同的光环参数。月相变化后先延迟随机不到 1 秒，播放过渡，再过 5 帧应用档位，灯光参数随后向目标值靠近。裂缝外观的附属纹层见 [[reference/prefabs/moon_device_pillar|天体裂缝裂纹层]]。[档位](../../../raw/current/scripts/prefabs/moon_fissure.lua#L25-L43)、[插值](../../../raw/current/scripts/prefabs/moon_fissure.lua#L47-L67)、[切换](../../../raw/current/scripts/prefabs/moon_fissure.lua#L85-L125)、[监听](../../../raw/current/scripts/prefabs/moon_fissure.lua#L207-L214)
- 光环用当前档位基值除以「该基值 + 距离（最低按 1）」；最大作用距离由档位目标半径乘 1.25。实际作用按理智光环组件的距离判断计算。[档位与基值](../../../raw/current/scripts/prefabs/moon_fissure.lua#L25-L31)、[半径上限](../../../raw/current/scripts/prefabs/moon_fissure.lua#L105-L107)、[衰减](../../../raw/current/scripts/prefabs/moon_fissure.lua#L127-L134)、[光环结算](../../../raw/current/scripts/components/sanityaura.lua#L25-L33)
- 用天体部件走修复入槽。目标要求材料类别为 `MOON_ALTAR`，再查部件的 `_socket_product`。原版得以起坛的三件分别生成 `moon_altar`（天体祭坛）、`moon_altar_cosmic`（天体贡品）和 `moon_altar_astral`（天体圣殿）。同类材料缺该字段时返回 `WRONGPIECE`。通过检查并消耗部件后，生成设施、移除裂缝，将设施放到裂缝原坐标，再向设施发 `on_fissure_socket`。后续补齐和连线见 [[reference/prefabs/moon_altar]]，部件见 [[reference/prefabs/moon-altar-pieces]]。[部件对应](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L225-L236)、[材质接线](../../../raw/current/scripts/prefabs/moon_fissure.lua#L189-L205)、[通用修复](../../../raw/current/scripts/components/repairable.lua#L148-L182)、[入槽与替换](../../../raw/current/scripts/prefabs/moon_fissure.lua#L69-L83)

## 堵住的裂缝

`moon_fissure_plugged` 实显「堵住的裂缝」，独立放在隐士岛布景。它挂检查和计时组件，喷气前摇结束才喷气、发 `moonfissurevent` 并续排计时。隐士可按概率、岛范围和当前待说内容登记相应低优先级台词，详见 [[reference/prefabs/hermitcrab]]。[注册](../../../raw/current/scripts/prefabs/moon_fissure.lua#L291)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348650-L348652)、[布局例](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L884)、[计时与喷气](../../../raw/current/scripts/prefabs/moon_fissure.lua#L245-L288)、[台词条件](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1665-L1679)、[台词监听](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2085)

## 月亮石碎块的采除

`moonrock_pieces` 实显「月亮石碎块」，例如与月亮石同在森林 `MoonbaseOne` 布景。其八种外观共用 1 点采掘工作量。采完在原处生成 [[reference/prefabs/rock_break_fx|岩石碎裂音效代理]] 并移除，回调没有物品掉落。保存时只记录外观编号。[注册](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L71)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348470-L348472)、[房间](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L342-L350)、[布景放置](../../../raw/current/scripts/map/static_layouts/moonbaseone.lua#L77-L99)、[外观与存档](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L11-L26)、[采尽](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L28-L31)、[音效](../../../raw/current/scripts/prefabs/rock_break_fx.lua#L1-L13)、[工作量与组件](../../../raw/current/scripts/prefabs/moonrock_pieces.lua#L51-L66)

## 验证记录

- 以 Steam build 26474873 核对三个世界实体、正常裂缝的月相与入槽、喷气事件和碎块采除。
- 布景仅列代表位置。未核所有世界生成组合、各角色光环状态与联网视觉效果。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
