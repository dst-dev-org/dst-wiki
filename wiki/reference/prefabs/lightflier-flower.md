---
title: "光虫花（lightflier_flower）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "洞穴里显示为荧光花的光虫花。采摘、照明计时完成或点燃可放出球状光虫，株内再生、光虫回巢和植株移除后的世界补种各有触发条件。"
aliases: ["lightflier_flower", "光虫花", "荧光花", "球茎花", "球状光虫的花"]
tags: [prefab, worldgen, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lightflier_flower.lua", "prefabs/flower_cave.lua", "prefabs/lightflier.lua", "prefabs/cave.lua", "brains/lightflierbrain.lua", "stategraphs/SGlightflier.lua", "components/childspawner.lua", "components/pickable.lua", "components/halloweenmoonmutable.lua", "components/regrowthmanager.lua", "actions.lua", "entityscript.lua", "standardcomponents.lua", "worldsettingsutil.lua", "worldsettings_overrides.lua", "tuning.lua", "map/customize.lua", "map/rooms/cave/bluemush.lua", "map/rooms/cave/vents.lua", "map/rooms/cave/ruins.lua", "map/caves_retrofit_land.lua", "map/layouts.lua", "map/static_layouts/retrofit_moonmush.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 光虫花（lightflier_flower）

## 快速判断

- 洞穴世界植物，使用 `flower_cave` 的显示名「荧光花」。世界设置把它的补种选项称为「光虫花」。采摘触发球状光虫 `lightflier`，分辨时查注册名与产物。[显示名覆盖](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L378)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L345670-L345672)、[世界设置译名](../../../raw/current/scripts/languages/chinese_s.po#L432865-L432867)、[产物回调](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L241-L261)
- [惊出、召回与回巢](#惊出召回与回巢)说明如何放出或接回球状光虫，[两种再生入口](#两种再生入口)区分一次采摘与整株移除。光虫的捕获和编队见 [[reference/prefabs/mosquito-lightflier#球状光虫的花与编队|球状光虫]]。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lightflier_flower` | `single` → `commonfn`。公共端建联网实体、动画、声音、地图图标、Light 与 LightWatcher，设置 `plant`／`lightflier_home`，以 `SetPrefabNameOverride("flower_cave")` 取名。非主模拟端监听 `lightdirty` 后返回 | 主模拟配置采摘、子体、计时和存读档，随机选 `_single`／`_springy` bank 与 build，存档保存选中的 `plantname`。[公共端](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L340-L386)、[主模拟](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L391-L440)、[形态与注册](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L443-L492)、[取名优先级](../../../raw/current/scripts/entityscript.lua#L687-L692) |

## 生成与突变

- 洞穴房间把它作为散布候选，例如蓝蘑菇林、火山喷气孔区和遗迹。`AncientArchivesRetrofit:2:MoonMush` 的旧图补布局也调用 `retrofit_moonmush`，布局内直接放置该注册。[蘑菇林](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L143-L151)、[喷气孔](../../../raw/current/scripts/map/rooms/cave/vents.lua#L215-L225)、[遗迹](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L553-L561)、[旧图补布局](../../../raw/current/scripts/map/caves_retrofit_land.lua#L144-L147)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L1273)、[布局实体](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L1196-L1199)
- [[reference/prefabs/flowers#荧光花六注册与产光|普通非枯萎荧光花]]的 `halloweenmoonmutable` 将它设为突变目标。命中组件通用路径时，在原花位置生成新实体并移除旧花；有 `plantname` 时把源株的名字和 bank／build 后缀同步给新株。[旧株接线](../../../raw/current/scripts/prefabs/flower_cave.lua#L339-L344)、[外观继承](../../../raw/current/scripts/prefabs/flower_cave.lua#L258-L264)、[生成与替换](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L45-L77)

## 惊出、召回与回巢

- `pickable:SetUp(nil, …)` 没有物品产物。成功 `Pick` 时回调自己生成一只 `lightflier`、登记为巢外子体、在植株处推 `startled`；随后关灯、停照明计时、播采摘动画、暂停株内再生并启动召回任务。玩家采摘、`turnoff` 到期及点燃时都有进入 `Pick` 的路径，后两者先查 `CanBePicked()` 并在无 picker 时调用。`SetMaxChildren(1)` 配置的是子体组件容量，花的直接生成回调不先查现存子体个数。[注册接线](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L396-L412)、[无物品产物](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L480-L482)、[Pick 结算](../../../raw/current/scripts/components/pickable.lua#L535-L573)、[放出](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L81-L89)、[计时与采摘](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L219-L261)、[点燃](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L283-L294)、[`startled` 消费](../../../raw/current/scripts/stategraphs/SGlightflier.lua#L19-L23)
- 召回先等 60 秒加至多 60 秒随机延时，再每 8 秒检查。花已可采或巢外数量低于目标 1 时停止；否则挑一只 `formationfollower.active` 为假的巢外成员，记为 `_lightflier_returning_home`。清醒光虫的 Brain 消费这个字段并提交 `GOHOME`，还要求自身非 busy、家有效、未着火且不可采。已归家的子体会被移除；花空着时先 `Regen()`，再 `ForceOn()`。[召回](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L194-L217)、[延时与目标数](../../../raw/current/scripts/tuning.lua#L5680-L5684)、[Brain](../../../raw/current/scripts/brains/lightflierbrain.lua#L43-L85)、[动作](../../../raw/current/scripts/actions.lua#L2957-L2966)、[收回](../../../raw/current/scripts/components/childspawner.lua#L668-L709)、[花的回巢回调](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L276-L281)

## 两种再生入口

- **采摘后等原株恢复**。回调在 `Pick` 安排再生之前调用 `Pause()`，此次采摘本身不开始计时。巢外子体死亡、被捕或脱离等触发 `OnChildKilled` 后才 `Resume()`；有剩余外部计时则恢复，否则空株用 `MakeEmpty()` 建立计时。默认基础 12 天由 `lightfliers` 世界设置调整。[采摘顺序](../../../raw/current/scripts/components/pickable.lua#L551-L573)、[恢复](../../../raw/current/scripts/components/pickable.lua#L147-L176)、[子体监听](../../../raw/current/scripts/components/childspawner.lua#L38-L43)、[捕获通知](../../../raw/current/scripts/prefabs/lightflier.lua#L182-L190)、[移出子体的回调](../../../raw/current/scripts/components/childspawner.lua#L739-L747)、[恢复](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L271-L274)、[常量](../../../raw/current/scripts/tuning.lua#L5676-L5681)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2298-L2322)
- **`lightfliers = never` 的可采边界**。构造时将新株设为不可采，并禁用外部再生计时。读入先前设置下的满株存档时，若有 `pickable` 数据且 `picked` 未置真、`time` 为空，组件会把 `canbepicked` 写回真。有效子体回巢时，空株也会直接经 `Regen()` 恢复可采。两条恢复路径都可改写可采状态，外部计时仍受设置控制。[构造](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L477-L482)、[保存可采状态](../../../raw/current/scripts/components/pickable.lua#L295-L304)、[读档覆盖](../../../raw/current/scripts/components/pickable.lua#L327-L345)、[回巢](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L276-L281)、[直接再生](../../../raw/current/scripts/components/pickable.lua#L386-L395)、[计时启用参数](../../../raw/current/scripts/worldsettingsutil.lua#L252-L271)
- **植株移除后等世界补种**。洞穴的 `regrowthmanager` 接收植株 `onremove` 转发的 `beginregrowth`，记录移除的注册与位置。`lightflier_flower_regrowth` 调该类型的进度倍率，默认基础 5 天、倍率 1。到期在原位置附近试种，同地块类型、可种植、避道路／玩家／建筑等条件可推迟实际补种。[洞穴接线](../../../raw/current/scripts/prefabs/cave.lua#L536-L539)、[登记](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L414-L418)、[移除回调](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639)、[替换队列](../../../raw/current/scripts/components/regrowthmanager.lua#L114-L129)、[类型条目](../../../raw/current/scripts/components/regrowthmanager.lua#L174-L176)、[阈值与重试](../../../raw/current/scripts/components/regrowthmanager.lua#L225-L258)、[落点](../../../raw/current/scripts/components/regrowthmanager.lua#L59-L105)、[常量](../../../raw/current/scripts/tuning.lua#L5686-L5687)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2512-L2537)

## 关联机制导航

| 对象 | 使用与条件 | 证据 |
|---|---|---|
| Light／LightWatcher 与 `lightdirty` | 三个 netvar 同步亮灭、帧与过渡时长。客户端按 dirty 渐变，常态灯半径 3；从 `CHARGED` 进入光照时，只有可采株能 `TurnOn`，`turnoff` 到期会触发采摘。采后关闭并停两组灯计时，光虫回巢可立即点亮。 | [灯曲线](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L30-L79)、[dirty](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L91-L102)、[充放电](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L112-L172)、[到期](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L219-L232)、[公共灯参数与同步](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L340-L386)、[基础参数](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L459-L464) |
| [[reference/components/pickable]]、[[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]、[[reference/components/timer]] | 主模拟连接采摘产虫、子体恢复及株内再生与照明计时。读档恢复 `light_state`、外观；在加载对象引用后检查有无待召回的巢外子体。 | [装配](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L391-L412)、[存读档与召回](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L296-L323)、[形态与旧档计时](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L443-L487) |
| `lootdropper`、[[reference/components/inspectable]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]] | 主模拟挂检视、掉落组件、中型可燃和小型传播；采摘由回调手动放出活虫。作祟工厂在本版只返回假。 | [装配](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L398-L438)、[燃烧和传播 helper](../../../raw/current/scripts/standardcomponents.lua#L178-L215)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |

## 验证记录

- 2026-11-28，Steam buildid 26797476。核对工厂与名称覆盖、原版房间／布局与突变、采摘与计时消费、子体出入、两种再生入口和设置分工。
- 未核对所有房间权重、月亮事件全链、休眠回巢与光照变化同时发生时的实显。跨设置迁档按源码推导，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/plants-and-transplants-index|植株、树木与移植件]]。
