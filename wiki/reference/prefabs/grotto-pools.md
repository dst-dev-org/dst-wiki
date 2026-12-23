---
title: "玻璃绿洲与小玻璃绿洲（grotto_pool_big、grotto_pool_small）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "大小玻璃绿洲的池本体供取水和碰撞。大池生成装饰瀑布与四个可挖矿体，小池随机生成两种可挖瀑布之一。有标记的旧档补建月亮蘑菇林时，布局还可直接放一处小瀑布。"
aliases: ["grotto_pool_big", "grotto_pool_small", "玻璃绿洲", "小玻璃绿洲", "玻璃绿洲取水", "玻璃绿洲挖矿", "玻璃绿洲月光玻璃", "grotto_moonglass_1", "grotto_moonglass_3", "grotto_moonglass_4", "grotto_waterfall_big", "grotto_waterfall_small1", "grotto_waterfall_small2", "玻璃绿洲瀑布", "可挖小瀑布"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/grotto_pool_big.lua", "prefabs/grotto_pool_small.lua", "prefabs/grotto_pool_moonglass.lua", "prefabs/grotto_waterfall_big.lua", "prefabs/grotto_waterfall_small.lua", "prefabs/cave.lua", "components/watersource.lua", "components/fillable.lua", "components/grottowaterfallsoundcontroller.lua", "components/lootdropper.lua", "components/worldstate.lua", "components/workable.lua", "components/map.lua", "standardcomponents.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "scrapbookpartitions.lua", "fx.lua", "map/rooms/cave/bluemush.lua", "map/rooms/cave/ruins.lua", "map/graphnode.lua", "map/layouts.lua", "map/static_layouts/grotto_pool_large.lua", "map/static_layouts/grotto_pool_small.lua", "map/static_layouts/retrofit_moonmush.lua", "map/retrofit_savedata.lua", "map/caves_retrofit_land.lua", "map/object_layout.lua", "gamelogic.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 玻璃绿洲与小玻璃绿洲（grotto_pool_big、grotto_pool_small）

## 快速判断

- 两种都是洞穴的地面取水地标，用可灌装物品对池本体取水。两池本体在主模拟只挂 `inspectable`（检视）和 `watersource`（取水），没有 `bathingpool`（泡澡）或 `fishable`（垂钓）的接线。大瀑布供展示。大池的四个矿体和两种小瀑布各自在主模拟处理采掘。附近瀑布声由洞穴的声音控制器按距离处理。[大池组件](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L179-L188) [小池组件](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L146-L155) [大瀑布工厂](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L6-L35) [小瀑布采掘接线](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L101-L113) [声音选取](../../../raw/current/scripts/components/grottowaterfallsoundcontroller.lua#L117-L145)

## 注册与构造

| 注册与简中名 | 池本体与主模拟生成物 |
|---|---|
| `grotto_pool_big`（玻璃绿洲） | 池障碍半径 5.5。在池心生成 `grotto_waterfall_big`，另在固定偏移放置 4 个矿体，分别是 `grotto_moonglass_1`、`grotto_moonglass_3` 与两处 `grotto_moonglass_4`。瀑布是独立的动画实体。 [注册](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L193) [译名](../../../raw/current/scripts/languages/chinese_s.po#L346220-L346222) [位置](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L17-L42) [半径接线](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L135) [大瀑布工厂](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L6-L35) |
| `grotto_pool_small`（小玻璃绿洲） | 池障碍半径 2，在池心随机生成 `grotto_waterfall_small1` 或 `grotto_waterfall_small2`。这两种小瀑布自身挂 `MINE`。 [注册](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L160) [译名](../../../raw/current/scripts/languages/chinese_s.po#L346225-L346227) [生成](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L15-L26) [半径接线](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L102) [两种矿点](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L105-L113) [另一工厂](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L153-L161) |

两池用 `MakeObstaclePhysics` 建立静态障碍，碰撞掩码包含物品、角色与巨型生物。新图 `MoonMushForest` 的 `countstaticlayouts` 配置包含 `GrottoPoolBig` 和 `GrottoPoolSmall`，`ArchiveMazeEntrance` 也配置 `GrottoPoolSmall`。图节点把两种布局里的池本体写入实体表，瀑布在池本体构造后生成。[碰撞 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L670) [半径](../../../raw/current/scripts/tuning.lua#L5718-L5720) [月亮蘑菇林](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L127-L137) [档案馆入口](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L544-L552) [图节点消费](../../../raw/current/scripts/map/graphnode.lua#L256-L269) [布局映射](../../../raw/current/scripts/map/layouts.lua#L1193-L1194) [大池对象](../../../raw/current/scripts/map/static_layouts/grotto_pool_large.lua#L60) [小池对象](../../../raw/current/scripts/map/static_layouts/grotto_pool_small.lua#L60)

### 瀑布变体与生成

三种瀑布都在端分界前建 Transform、AnimState 和 Network，共用 `moonglass_bigwaterfall` 的 bank、build 与资源包。主模拟随机选初始动画帧。下表的智能放置半径由物品放置间距检查读取，两个小瀑布另给 `GetPhysicsRadius` 覆写 2.5 供查询，这些设定没有创建物理体。池的静态碰撞来自池本体。[大瀑布公共构造](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L1-L30) [小瀑布一型](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L74-L103) [小瀑布二型](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L120-L151) [半径覆写](../../../raw/current/scripts/entityscript.lua#L1351-L1357) [智能放置半径](../../../raw/current/scripts/entityscript.lua#L861-L870) [间距检查](../../../raw/current/scripts/components/map.lua#L244-L260)

| 注册名 | 消费者、交互与变体差异 |
|---|---|
| `grotto_waterfall_big` | 大池 `setup_children` 按固定槽位放在池心。播放 `water_big` 并预设 `NOCLICK`，智能放置半径 3.5。大池的月光玻璃独立放在四个矿体槽位。[注册](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L35) [槽位及生成](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L17-L42) [构造](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L13-L32) |
| `grotto_waterfall_small1` | 小池 `setup_children` 将 `math.random(1,2)` 拼进名字，在池心选一型或二型。一型播放 `water_small1`，智能放置半径 1.5，主模拟记 `_type = 1` 并装配采掘。旧档补建另有直接放置入口。[注册](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L168) [随机生成](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L15-L25) [构造与采掘](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L81-L115) |
| `grotto_waterfall_small2` | 同一小池入口随机选用。播放 `water_small2`，智能放置半径 1，主模拟记 `_type = 2` 并装配同样的采掘。二型另把图鉴代理设为 `grotto_pool_small`，图鉴重定向读取该字段。[注册](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L169) [随机生成](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L15-L25) [构造与采掘](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L127-L163) [图鉴消费者](../../../raw/current/scripts/scrapbookpartitions.lua#L139-L145) |

两种小瀑布都覆盖显示名键为 `STRINGS.NAMES.MOONGLASS_ROCK`，同版简中为「月光玻璃」。大瀑布的 `NOCLICK` 在公共端设定，工厂未覆写显示名，精确检索简中表未命中其独立 `STRINGS.NAMES` 键。[一型显示键](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L86-L96) [二型显示键](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L132-L144) [显示名消费](../../../raw/current/scripts/entityscript.lua#L687-L692) [月光玻璃译文](../../../raw/current/scripts/languages/chinese_s.po#L348440-L348442) [大瀑布构造](../../../raw/current/scripts/prefabs/grotto_waterfall_big.lua#L13-L25)

洞穴旧档带 `retrofit_acientarchives` 标记时，主模拟在正式生成实体前执行补建。找到足够的空地才铺 `retrofit_moonmush`，它把一处 `grotto_waterfall_small1` 直接写进实体记录，并另列大小池本体和 [[reference/prefabs/cave-pillars#世界放置与旧档补建|洞穴石柱与钟乳柱]]。地图直接放置的小瀑布走自己的采掘和读档回调。新图的池布局则处于上文所述的房间生成阶段。[装载顺序](../../../raw/current/scripts/gamelogic.lua#L517-L523) [补建标记](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L205) [空地门禁](../../../raw/current/scripts/map/caves_retrofit_land.lua#L101-L118) [补建放置](../../../raw/current/scripts/map/caves_retrofit_land.lua#L144-L147) [布局映射](../../../raw/current/scripts/map/layouts.lua#L1273-L1276) [布局消费者](../../../raw/current/scripts/map/object_layout.lua#L523-L527) [写入存档实体表](../../../raw/current/scripts/map/caves_retrofit_land.lua#L72-L98) [直接放瀑布](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L119) [大池对象举例](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L130) [小池对象举例](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L163) [生成实体](../../../raw/current/scripts/gamelogic.lua#L613-L620)

## 取水与采掘

- 池的公共端预置 `watersource` 标签，主模拟挂组件，`available` 默认真。对池取水时，`FILL` 以水源标签确定供水方并调用物品的 `fillable:Fill`。两厂的 `watersource` 用默认行为，未设置一次性取水或耗水回调。[大池接线](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L152-L155) [小池接线](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L119-L122) [水源默认](../../../raw/current/scripts/components/watersource.lua#L1-L25) [动作候选](../../../raw/current/scripts/componentactions.lua#L1266-L1270) [水源选择](../../../raw/current/scripts/actions.lua#L2127-L2149) [结算](../../../raw/current/scripts/actions.lua#L2162-L2165) [灌装回调](../../../raw/current/scripts/components/fillable.lua#L28-L41)
- 大池的矿体和小池的两种瀑布用 `ROCKS_MINE`（6 点）工作量。挖尽仍留实体，外观切到挖空并挂 `NOCLICK`。它们都绑定共享表 `moonglass_prop`，固定掉两块月光玻璃，第三块基础概率 0.5 并可受运气修正。小瀑布同文件还有 `smallfalls` 表，挂到组件上的键为 `moonglass_prop`。有工作者时按工作者位置抛落，无工作者用矿体位置。[矿表与接线](../../../raw/current/scripts/prefabs/grotto_pool_moonglass.lua#L11-L16) [大池矿体](../../../raw/current/scripts/prefabs/grotto_pool_moonglass.lua#L108-L120) [小瀑布另表](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L11-L15) [工作量](../../../raw/current/scripts/tuning.lua#L856) [落点与挖空](../../../raw/current/scripts/prefabs/grotto_pool_moonglass.lua#L40-L66) [小瀑布结算](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L39-L65) [运气和共享表](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [掉落判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)
- 挖空的矿体和小瀑布开始监听 `iscavefullmoon`，该布尔值变化时按 10% 掷恢复，成功恢复工作量并解除监听。两个回调接收当前布尔值但没有用它做真假门禁。挖空状态可经 `workable` 读档回调重放。[大矿体监听和读档](../../../raw/current/scripts/prefabs/grotto_pool_moonglass.lua#L18-L73) [小瀑布监听和读档](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L17-L72) [世界状态通知](../../../raw/current/scripts/components/worldstate.lua#L24-L35) [洞穴昼夜变化](../../../raw/current/scripts/components/worldstate.lua#L63-L69) [洞穴月相变化](../../../raw/current/scripts/components/worldstate.lua#L82-L87) [恢复概率](../../../raw/current/scripts/tuning.lua#L5720)
- 对小瀑布的实际工具采掘经过 `MINE` 和 `DoToolWork`，后者检查 `workable` 的动作类型和剩余工作量，结算后调用工厂安装的 `on_mined`。挖尽时在瀑布位置生成 [[reference/prefabs/rock_break_fx|碎岩效果]]，清除半径覆写并保留实体。读档时恢复挖空外观和监听，恢复成功时移除 `NOCLICK`、恢复半径覆写与工作量，并在原位生成 `halloween_moonpuff`。恢复和清除半径覆写均在主模拟回调中执行，半径覆写本身是 Lua 字段。[半径字段](../../../raw/current/scripts/entityscript.lua#L1351-L1357) 池本体的碰撞体由池工厂维护。[工具候选](../../../raw/current/scripts/componentactions.lua#L1854-L1866) [工具工作量](../../../raw/current/scripts/actions.lua#L1694-L1738) [采掘动作](../../../raw/current/scripts/actions.lua#L1768-L1779) [采掘组件保存和结算](../../../raw/current/scripts/components/workable.lua#L106-L152) · [[reference/components/workable#工作顺序与原版完成位置|workable]] [挖尽、读档与恢复](../../../raw/current/scripts/prefabs/grotto_waterfall_small.lua#L17-L72) [恢复效果定义，Wiki 待建](../../../raw/current/scripts/fx.lua#L1457-L1464) [半径字段](../../../raw/current/scripts/entityscript.lua#L1351-L1357)

## 子实体、读档与附近音效

主模拟构造时用零延时任务按池址建立所缺的矿体和瀑布。大池保存子实体 GUID 与槽位索引，小池保存瀑布 GUID，`OnLoadPostPass` 在新实体表里接回可用引用。池被移除时按这些引用清理子实体。[大池接线与排程](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L169-L188) [大池存读档与清理](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L48-L85) [小池接线与排程](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L136-L155) [小池存读档与清理](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L28-L52) [读档后处理](../../../raw/current/scripts/gamelogic.lua#L625-L629)

非专用端另排零延时雾气。大小池的雾气各自由本地构造函数生成，池被移除时一并清理。非专用端在池的构造里安排 `ms_registergrottopool` 登记，洞穴的声音控制器将附近池分配给复用的 [[reference/prefabs/grottopool_sfx|瀑布声发射器]]。直接放置瀑布只运行对应瀑布工厂。[大池雾气排程](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L131-L135) [大雾构造与清理](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L92-L116) [小池雾气排程](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L98-L102) [小雾构造与清理](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L59-L83) [大池登记排程](../../../raw/current/scripts/prefabs/grotto_pool_big.lua#L169-L172) [小池登记排程](../../../raw/current/scripts/prefabs/grotto_pool_small.lua#L136-L139) [洞穴控制器](../../../raw/current/scripts/prefabs/cave.lua#L338-L350) [登记与发声器](../../../raw/current/scripts/components/grottowaterfallsoundcontroller.lua#L157-L197)

## 验证记录

- Steam buildid 26797476 源码核对两池和三种瀑布的注册、取水、新图与旧档生成、子实体和矿况读档、挖空恢复和非专用端音效接线。
- 未穷举洞穴布局、负载时序和实际碰撞、音量表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
