---
title: "发光浆果与小发光浆果（wormlight、wormlight_lesser）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "神秘植物采出小发光浆果，原地再生回调延后开灯。两种洞穴浆果基准保质 10 天，食用后请求 240／60 秒跟随光，可作慕斯食材、鼹鼠帽燃料和哈奇光源。"
aliases: ["wormlight", "wormlight_lesser", "wormlight_plant", "神秘植物", "神秘植物采摘", "神秘植物再生", "发光浆果", "小发光浆果", "Glow Berry", "Lesser Glow Berry", "洞穴蠕虫浆果", "吃果照明", "慕斯原料", "鼹鼠帽燃料"]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: [components/eater.lua, components/fueled.lua, components/perishable.lua, components/pickable.lua, components/spell.lua, components/vase.lua, cooking.lua, languages/chinese_s.po, map/customize.lua, map/forest_map.lua, map/rooms/cave/mud.lua, prefablist.lua, prefabs/hats.lua, prefabs/hutch.lua, prefabs/preparedfoods.lua, prefabs/stalker.lua, prefabs/stalker_berry.lua, prefabs/warly.lua, prefabs/worm.lua, prefabs/worm_boss.lua, prefabs/wormlight.lua, prefabs/wormlight_plant.lua, preparedfoods_warly.lua, recipes.lua, simutil.lua, stategraphs/SGworm.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 发光浆果与小发光浆果（wormlight、wormlight_lesser）

## 快速判断

- 普通果是洞穴蠕虫的死亡掉落，小果由[神秘植物](#神秘植物的采摘与再生)采出。两种果实均为 `VEGGIE` 食物，基准保质 10 天、单堆上限 10，腐坏成腐烂物。[普通果](../../../raw/current/scripts/prefabs/worm.lua#L55-L62)、[小果](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L65-L75)、[主体组件](../../../raw/current/scripts/prefabs/wormlight.lua#L93-L145)、[数值](../../../raw/current/scripts/tuning.lua#L81)、[保质](../../../raw/current/scripts/tuning.lua#L2053-L2059)
- 果实构造时直接开启半径 0.5 的物品灯。成功吃下后，食物回调为食者请求跟随光，普通果 240 秒，小果 60 秒。跟随光的代理、联网实体及清理入口见 [[reference/prefabs/wormlight#生成父挂与清理|灯光与 FX]]。[物品灯与进食请求](../../../raw/current/scripts/prefabs/wormlight.lua#L23-L85)、[代理时长](../../../raw/current/scripts/prefabs/wormlight.lua#L328-L338)、[基础时长](../../../raw/current/scripts/tuning.lua#L1181-L1182)
- 进食照明见[换光与续期](#进食后的换光与续期)。下锅比较普通果和小果的果值与点名条件。给鼹鼠帽补充燃料时，两种果实都匹配 `WORMLIGHT` 型燃料。[锅料](../../../raw/current/scripts/cooking.lua#L89-L90)、[鼹鼠帽](../../../raw/current/scripts/prefabs/hats.lua#L1831-L1836)

## 注册与构造

`prefablist.lua` 列入 `wormlight` 文件，文件返回两种物品及六个附属光系注册。普通与小果的简中名称取各自 `STRINGS.NAMES` 键。六个附属注册在 [[reference/prefabs/wormlight#注册与构造|灯光与 FX 注册表]] 中对照。[文件入口](../../../raw/current/scripts/prefablist.lua#L1497-L1498)、[返回表](../../../raw/current/scripts/prefabs/wormlight.lua#L426-L433)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L355285-L355292)

两件共用 `item_commonfn`。Transform／AnimState／Light／Network、库存物理和漂浮设置在端分界之前建立，随后主模拟挂库存、食物、腐坏与堆叠组件。动画的 bank／build 分别为 `worm_light` 和 `worm_light_lesser`，都播放 `idle`。[共用工厂](../../../raw/current/scripts/prefabs/wormlight.lua#L60-L115)、[专属工厂](../../../raw/current/scripts/prefabs/wormlight.lua#L117-L147)

| 注册名 | 基础生命／饥饿／理智 | 进食请求与基础燃料值 |
|---|---|---|
| 发光浆果 `wormlight` | +11／+25／−10 | `wormlight_light`。`LARGE_FUEL × 1.33`＝239.4。[初始化](../../../raw/current/scripts/prefabs/wormlight.lua#L117-L131) |
| 小发光浆果 `wormlight_lesser` | +3／+12.5／−10 | `wormlight_light_lesser`。`MED_FUEL`＝45。[初始化](../../../raw/current/scripts/prefabs/wormlight.lua#L133-L147) |

表中为组件基础值。游戏日与燃料取 30 秒一段，三维由食物常量和每日热量换算。实际进食还经过食者偏好、鲜度与吸收等规则。两件腐坏到期时的替换目标都是 `spoiled_food`。[时间单位](../../../raw/current/scripts/tuning.lua#L19-L20)、[燃料](../../../raw/current/scripts/tuning.lua#L1685-L1687)、[热量基数](../../../raw/current/scripts/tuning.lua#L39-L41)、[三维常量](../../../raw/current/scripts/tuning.lua#L2032-L2044)、[热量档](../../../raw/current/scripts/tuning.lua#L2069-L2071)、[进食结算](../../../raw/current/scripts/components/eater.lua#L198-L256)、[腐坏替换](../../../raw/current/scripts/components/perishable.lua#L350-L369)

## 获取与使用

- **普通果**来自洞穴蠕虫挂接 `worm` 掉落表，其中一条 `wormlight` 的概率为 1，死亡状态调用 `DropLoot`。蛇年蠕虫会改用自己的掉落表。常规巨大洞穴蠕虫的 `worm_boss` 控制器挂接 `worm_boss` 掉落表，表中列有一份普通果。死亡收尾调用该控制器的 `DropLoot`。暗影变体切换到自己的表。[普通及蛇年表](../../../raw/current/scripts/prefabs/worm.lua#L45-L62)、[普通表接入](../../../raw/current/scripts/prefabs/worm.lua#L354-L358)、[死亡状态](../../../raw/current/scripts/stategraphs/SGworm.lua#L311-L318)、[蛇年切换](../../../raw/current/scripts/prefabs/worm.lua#L498)、[巨大蠕虫表](../../../raw/current/scripts/prefabs/worm_boss.lua#L55-L67)、[掉落执行](../../../raw/current/scripts/prefabs/worm_boss.lua#L336-L342)、[控制器表接入](../../../raw/current/scripts/prefabs/worm_boss.lua#L677-L684)、[暗影表切换](../../../raw/current/scripts/prefabs/worm_boss.lua#L1639-L1642)
- **小果**可在[洞穴神秘植物](#神秘植物的采摘与再生)上采出。骸骨生成花植的候选 `stalker_berry` 共享神秘植物名称，开花后可采小果，采后进入枯萎移除。[花植候选与生成](../../../raw/current/scripts/prefabs/stalker.lua#L1206-L1233)、[开花与采后](../../../raw/current/scripts/prefabs/stalker_berry.lua#L60-L84)、[名称及采摘设置](../../../raw/current/scripts/prefabs/stalker_berry.lua#L112-L134)
- **制作与添燃料**。鼹鼠帽配方点名普通果。给已有鼹鼠帽添燃料时匹配共有的 `FUELTYPE.WORMLIGHT`，两件都可供给，各自基础燃料值再经过受潮等公用倍率。[合成配方](../../../raw/current/scripts/recipes.lua#L432)、[共同燃料类型](../../../raw/current/scripts/prefabs/wormlight.lua#L104-L105)、[接收与结算](../../../raw/current/scripts/components/fueled.lua#L169-L173)、[燃料倍率](../../../raw/current/scripts/components/fueled.lua#L197-L220)
- 在**便携锅**中，普通果加 1 点水果值，小果加 0.5。发光浆果慕斯要普通果至少一份或小果至少两份，同时水果值至少 2，排除肉值与不可食值。完整候选与料理效果见 [[reference/prefabs/crockpot-nightmare-pie-and-glowberry-mousse|发光浆果慕斯]]。[水果值](../../../raw/current/scripts/cooking.lua#L89-L90)、[点名条件](../../../raw/current/scripts/preparedfoods_warly.lua#L52-L63)

### 神秘植物的采摘与再生

- `wormlight_plant` 在 `wormlight_plant.lua` 里独立注册，简中名为「神秘植物」。公共端同时建立网络实体与植株灯，白光半径 1.5，构造时开启。主模拟挂采摘和燃烧等组件。洞穴的 `wormlights` 生成选项映射到该株，泥地房间的 `distributeprefabs` 有对应条目。[注册](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L90)、[译文](../../../raw/current/scripts/languages/chinese_s.po#L355295-L355297)、[构造与灯光](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L32-L77)、[洞穴设置](../../../raw/current/scripts/map/customize.lua#L372)、[设置映射](../../../raw/current/scripts/map/forest_map.lua#L222)、[房间举例](../../../raw/current/scripts/map/rooms/cave/mud.lua#L32)
- 采摘产 1 个小发光浆果 `wormlight_lesser`，原株留在原地。采摘与排空回调都会当场熄灯。基准再生为 4 个完整游戏日（1920 秒），春季起表时乘 0.75，此工厂未挂冬季暂停或热枯萎逻辑。到期先恢复可摘并进入再生动画，回调在 8 帧后开灯。骸骨来源的同名 `stalker_berry` 则有自己的枯萎移除流程。[采摘与开灯回调](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L12-L30)、[植株接线](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L65-L87)、[再生基准](../../../raw/current/scripts/tuning.lua#L1184)、[春季系数](../../../raw/current/scripts/tuning.lua#L2294)、[季节修正](../../../raw/current/scripts/simutil.lua#L563-L565)、[采摘和起表](../../../raw/current/scripts/components/pickable.lua#L535-L568)、[恢复可摘](../../../raw/current/scripts/components/pickable.lua#L386-L396)、[骸骨花植](../../../raw/current/scripts/prefabs/stalker_berry.lua#L60-L84)

## 进食后的换光与续期

1. 食者先过 `Eater:PrefersToEat` 再结算三维，随后执行食物的 `OnEaten`。沃利的偏好要求 `preparedfood` 或 `pre-preparedfood` 标签，两个生果未挂这些标签，发光浆果慕斯经料理工厂挂上 `preparedfood`。[食者门槛及结果](../../../raw/current/scripts/components/eater.lua#L198-L205)、[回调顺序](../../../raw/current/scripts/components/eater.lua#L244-L276)、[标签门槛](../../../raw/current/scripts/components/eater.lua#L288-L318)、[沃利设置](../../../raw/current/scripts/prefabs/warly.lua#L35-L37)、[果实标签](../../../raw/current/scripts/prefabs/wormlight.lua#L81-L97)、[料理标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73)、[慕斯食性](../../../raw/current/scripts/preparedfoods_warly.lua#L52-L63)
2. 普通果、小果、慕斯的配置时长是同一常量的 1、0.25、4 倍，即 240、60、960 秒。食者已有同一型号时把 `lifetime` 归零再 `ResumeSpell`，恢复该型号的时长。已有不同型号则先结束旧代理，再请求新型号。吃小果可以把仍在生效的慕斯光换成 60 秒档。[果实时长与替换](../../../raw/current/scripts/prefabs/wormlight.lua#L23-L58)、[三种代理构造](../../../raw/current/scripts/prefabs/wormlight.lua#L328-L338)、[基础时长](../../../raw/current/scripts/tuning.lua#L1181-L1182)、[续期位置](../../../raw/current/scripts/components/spell.lua#L122-L128)、[慕斯回调](../../../raw/current/scripts/preparedfoods_warly.lua#L65-L86)
3. 新代理先 `SetTarget`，带 `wormlight` 标签的目标会被跳过，鬼魂或过载目标使新代理移除。代理仍有效且有目标才 `StartSpell`。每个代理配一个联网光效，由 [[reference/prefabs/wormlight#生成父挂与清理|灯光与 FX]] 说明父挂、存读档和清理。[创建顺序](../../../raw/current/scripts/prefabs/wormlight.lua#L30-L50)、[目标标签](../../../raw/current/scripts/components/spell.lua#L139-L144)、[鬼魂与过载门槛](../../../raw/current/scripts/prefabs/wormlight.lua#L246-L272)、[配对生成与移除](../../../raw/current/scripts/prefabs/wormlight.lua#L294-L337)

## 关联机制导航

| 类型／对象 | 使用与生效范围 | 页面或源码 |
|---|---|---|
| 库存组件 | 两件都挂 `inspectable`、`inventoryitem`、`tradable`、`stackable`。库存物理与小型漂浮共用。 | [[reference/components/stackable]]、[工厂](../../../raw/current/scripts/prefabs/wormlight.lua#L73-L108) |
| 食物与保鲜 | `edible` 给生果配置三维与回调。`perishable` 从构造开始计时，库存环境的鲜度规则由组件处理。 | [[reference/components/edible]]、[[reference/components/perishable]]、[工厂](../../../raw/current/scripts/prefabs/wormlight.lua#L97-L102)、[变体](../../../raw/current/scripts/prefabs/wormlight.lua#L117-L147) |
| 花瓶装饰 | 两种果实均挂 `vasedecoration`，插花表都取发光档 9。装饰枯萎余量按插入时鲜度计算。 | [[reference/prefabs/decor-tableware#插花链decoratevase|插花链]]、[标签与组件](../../../raw/current/scripts/prefabs/wormlight.lua#L81-L97)、[插花表](../../../raw/current/scripts/tuning.lua#L8020-L8047)、[插花结算](../../../raw/current/scripts/components/vase.lua#L198-L221) |
| 哈奇光源 | 两件的 `lightbattery` 标签都能命中哈奇选灯，找到电池后打开的是哈奇自身的 Light。 | [[reference/prefabs/chester-hutch#哈奇的三形态|哈奇]]、[选灯标签](../../../raw/current/scripts/prefabs/hutch.lua#L134-L136)、[开关灯](../../../raw/current/scripts/prefabs/hutch.lua#L191-L210) |
| 燃料与附属光系 | `fuel` 提供同类型、不同数值的添料入口。普通、小型、慕斯出光的代理与配对 FX 由独立注册构造。 | [[reference/components/fueled]]、[[reference/prefabs/hats-environment#燃料与耐久链|鼹鼠帽]]、[[reference/prefabs/wormlight#注册与构造|附属光系]]、[具体工厂](../../../raw/current/scripts/prefabs/wormlight.lua#L426-L433) |

## 验证记录

- 以 Steam build 26474873 核对两种库存食物、六个附属光系注册、正式简中、实例初始化、主要来源、食性和换光顺序，及配方、插花、燃料等消费入口。地面神秘植物核对洞穴生成入口、采摘、再生与灯光时序。
- 未覆盖全部地形或活动的掉落表、不同角色的进食修正、再生后 8 帧内再次采空的呈现、动画资源和联机光照实显。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品]]。
