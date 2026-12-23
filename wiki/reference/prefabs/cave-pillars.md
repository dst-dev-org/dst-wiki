---
title: "洞穴石柱与钟乳柱"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "洞穴石柱、钟乳柱与三种月光玻璃钟乳柱由房间布点或静态布局放置。五种石柱有静态碰撞，钟乳柱与月光玻璃钟乳柱无物理体。遗迹柱还参与远古守护者的撞击停顿和震动结算。"
aliases: ["洞穴石柱", "洞穴钟乳柱", "遗迹柱", "远古守护者撞柱", "洞穴石柱碰撞", "石柱怎么挖", "pillar_algae", "pillar_cave", "pillar_cave_flintless", "pillar_cave_rock", "pillar_ruins", "pillar_stalactite", "月光玻璃钟乳柱", "moonglass_stalactite1", "moonglass_stalactite2", "moonglass_stalactite3"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pillar.lua", "standardcomponents.lua", "entityscript.lua", "languages/chinese_s.po", "map/rooms/cave/ruins.lua", "map/rooms/cave/spillagmites.lua", "map/rooms/cave/rocky.lua", "map/rooms/cave/bats.lua", "map/graphnode.lua", "map/forest_map.lua", "map/layouts.lua", "map/maptags.lua", "map/storygen.lua", "map/static_layouts/walledgarden.lua", "map/static_layouts/batbosscave3.lua", "map/static_layouts/retrofit_moonmush.lua", "map/retrofit_savedata.lua", "map/caves_retrofit_land.lua", "map/object_layout.lua", "gamelogic.lua", "components/map.lua", "components/blinkstaff.lua", "componentutil.lua", "prefabs/minotaur.lua", "brains/minotaurbrain.lua", "components/quaker.lua", "components/timer.lua", "prefabs/ruinsrespawner.lua", "prefabs/moonglass_stalactites.lua", "map/rooms/cave/bluemush.lua", "map/rooms/cave/vents.lua", "savefileupgrades.lua", "components/retrofitcavemap_anr.lua", "prefabs/world.lua", "prefabs/batbosscave.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴石柱与钟乳柱

## 快速判断

- 六项是洞穴布景。五种石柱以半径 2.35 建立静态碰撞，`pillar_stalactite` 则挂 `NOBLOCK`。共用工厂没有装配采掘组件。可挖的 [[reference/prefabs/stalagmites#采掘与掉落|石笋族]] 使用另一套工厂。[柱体工厂](../../../raw/current/scripts/prefabs/pillar.lua#L14-L59) [障碍物理](../../../raw/current/scripts/standardcomponents.lua#L658-L669)
- 改分布查房间权重或布局对象，改远古守护者撞柱查 `pillar_ruins` 的两个专用标签。碰撞发生在柱体，落石另由守护者请求。[布点消费](../../../raw/current/scripts/map/graphnode.lua#L449-L464) [标签与物理](../../../raw/current/scripts/prefabs/pillar.lua#L22-L32) [撞击回调](../../../raw/current/scripts/prefabs/minotaur.lua#L254-L271)
- [月光玻璃钟乳柱](#月光玻璃钟乳柱)的三种外观由另一工厂生成。月亮蘑菇林、遗迹岛及档案馆入口房间将它们列为联网布景候选，三种都没有本体采掘。[工厂](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L6-L33)

## 注册与构造

六项由 `pillar(name, collide)` 返回实际注册。公共端建立 Transform、AnimState 和 Network，bank、build 与动画包名均取对应注册名，初始循环 `idle`。主模拟越过 `SetPristine` 后监听 `shake`，收到时播放 `hit`，再排入 `idle`。下表中文称呼用于描述。已按注册名精确查简中 PO 的六个 `STRINGS.NAMES.PILLAR_*` 键，均无命中，原版工厂也未设置显示名覆盖。[资源与摇动](../../../raw/current/scripts/prefabs/pillar.lua#L1-L9) [构造与返回](../../../raw/current/scripts/prefabs/pillar.lua#L14-L59) [默认名路径](../../../raw/current/scripts/entityscript.lua#L840-L849) [简中译文表](../../../raw/current/scripts/languages/chinese_s.po)

| 注册名 | 公共端物理与标签 | 原版房间分布样例 |
|---|---|---|
| `pillar_algae` | 静态障碍。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L55) | 遗迹 `WetWilds`。[房间配置](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L14-L28) |
| `pillar_cave` | 静态障碍。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L56) | `SpillagmiteForest`。[房间配置](../../../raw/current/scripts/map/rooms/cave/spillagmites.lua#L9-L23) |
| `pillar_cave_flintless` | 静态障碍。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L57) | `SlurtleCanyon` 同表另有真正的无燧石岩 `rock_flintless` 等规格。[房间配置](../../../raw/current/scripts/map/rooms/cave/rocky.lua#L8-L24) |
| `pillar_cave_rock` | 静态障碍。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L58) | `BatsAndSlurtles` 的分布表同时有 `pillar_cave_flintless` 和本项。[房间配置](../../../raw/current/scripts/map/rooms/cave/rocky.lua#L30-L47) |
| `pillar_ruins` | 静态障碍，另有 SoundEmitter 和 `charge_barrier`、`quake_on_charge`。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L54) [专用分支](../../../raw/current/scripts/prefabs/pillar.lua#L22-L29) | 神圣区背景房 `BGSacred`。[房间配置](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L395-L417) |
| `pillar_stalactite` | 未传 `collide`，走 `NOBLOCK` 分支，不建物理体。[注册](../../../raw/current/scripts/prefabs/pillar.lua#L59) [分支](../../../raw/current/scripts/prefabs/pillar.lua#L28-L32) | `SpillagmiteForest` 同时把它和 `pillar_cave` 列为两个独立候选。[房间配置](../../../raw/current/scripts/map/rooms/cave/spillagmites.lua#L9-L23) |

## 世界放置与旧档补建

- **新图分布。** 房间 `distributepercent` 给剩余候选点设一重概率，再由 `pickspawnprefab` 按地面过滤并以 `distributeprefabs` 权重抽取，选到后才写入实体表。表内的权重不是单种石柱的固定生成率。[布点](../../../raw/current/scripts/map/graphnode.lua#L449-L467) [加权选择](../../../raw/current/scripts/map/forest_map.lua#L16-L52)
- **新图布局。** `RuinedGuarden` 的 `WalledGarden` 写入 `pillar_ruins`。另外，`FernyBatCave` 携带 `BatBossCave_Spawner` 标签，处理器会消费一次标记，`batbosscave` 未禁用时在三个布局中抽选。被抽到的第三种 `bat_boss_cave3` 含 `pillar_cave_rock`。房间配置和标签额外静态布局均交给图节点转换。[遗迹房间](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L491-L500) [遗迹布局映射](../../../raw/current/scripts/map/layouts.lua#L790-L795) [遗迹柱对象](../../../raw/current/scripts/map/static_layouts/walledgarden.lua#L100) [蝙蝠洞房间](../../../raw/current/scripts/map/rooms/cave/bats.lua#L53-L57) [三种布局](../../../raw/current/scripts/map/maptags.lua#L23-L28) [选用门禁](../../../raw/current/scripts/map/maptags.lua#L162-L172) [收集静态布局](../../../raw/current/scripts/map/storygen.lua#L1175-L1185) [布图消费](../../../raw/current/scripts/map/graphnode.lua#L256-L275) [第三种布局映射](../../../raw/current/scripts/map/layouts.lua#L1387-L1389) [洞穴岩柱对象](../../../raw/current/scripts/map/static_layouts/batbosscave3.lua#L212)
- **旧档补建。** 主模拟在地图装载后、按记录生成实体前处理 `retrofit_acientarchives`。补建找到适合的空地才放置 `retrofit_moonmush`，该布局直接列出 `pillar_cave` 和 `pillar_stalactite`，另列一处 [[reference/prefabs/grotto-pools#瀑布变体与生成|小瀑布]]。这条路径在补建时写入实体记录。柱体常规构造只接 `shake`，遗迹重置由另一个监听 `resetruins` 的刷新器工厂处理。[读档阶段](../../../raw/current/scripts/gamelogic.lua#L517-L523) [补建标记](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L205) [空地分支](../../../raw/current/scripts/map/caves_retrofit_land.lua#L101-L118) [布局调用](../../../raw/current/scripts/map/caves_retrofit_land.lua#L144-L147) [布局映射](../../../raw/current/scripts/map/layouts.lua#L1273-L1279) [放置消费者](../../../raw/current/scripts/map/object_layout.lua#L523-L527) [钟乳柱](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3325) [洞穴石柱](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3435) [实体生成](../../../raw/current/scripts/gamelogic.lua#L613-L620) [柱体接线](../../../raw/current/scripts/prefabs/pillar.lua#L38-L46) [遗迹刷新器](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L62-L73)
- **蝙蝠洞旧档补建。** 洞穴存档应用 5.24 升级时置 `retrofit_bat_boss_cave`。主模拟读回该标记后，在世界 `PostInit` 阶段从 `FernyBatCave` 节点找合格位置，直接生成 `batbosscave` 洞实体，并在尝试后清除标记。这个步骤没有铺设静态布局，第三种蝙蝠洞布局中的 `pillar_cave_rock` 由上文的新图流程放置。[洞穴升级标记](../../../raw/current/scripts/savefileupgrades.lua#L15-L24) [5.24 升级](../../../raw/current/scripts/savefileupgrades.lua#L1417-L1420) [存档版本门禁](../../../raw/current/scripts/gamelogic.lua#L1022-L1028) [主模拟组件](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L7-L9) [读回标记](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1131) [世界后初始化](../../../raw/current/scripts/gamelogic.lua#L958-L959) [组件回调分派](../../../raw/current/scripts/prefabs/world.lua#L342-L345) [执行并清除标记](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1076-L1079) [候选与尝试](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L586-L601) [生成实体](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L85-L105) [蝙蝠洞工厂](../../../raw/current/scripts/prefabs/batbosscave.lua#L84-L150) [新图布局柱体](../../../raw/current/scripts/map/static_layouts/batbosscave3.lua#L212)

## 月光玻璃钟乳柱

三次调用各传一个编号，工厂拼出对应注册名并返回 `Prefab`。[共用注册返回](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L28)

| 注册名 | 公共端循环动画 | 工厂调用 |
|---|---|---|
| `moonglass_stalactite1` | `stalactite1` | [工厂调用](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L31) |
| `moonglass_stalactite2` | `stalactite2` | [工厂调用](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L32) |
| `moonglass_stalactite3` | `stalactite3` | [工厂调用](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L33) |

- **构造与通行。** 三种使用 `moonglass_bigwaterfall` 的动画 bank 和 build，带 `NOBLOCK`。有引擎 Transform、AnimState、Network，工厂两端均未构造物理体或添加组件，也没有 `pillar.lua` 家族的 `shake` 接线。默认放置检查会跳过 `NOBLOCK`，自带忽略表的调用按自己的列表检查。中文为布景描述，三个注册名均无对应简中 `STRINGS.NAMES` 键，工厂也无名称覆盖。获取月亮碎片查 [[reference/prefabs/world-rocks#月光玻璃|可采挖的月光玻璃]]。[构造与名称边界](../../../raw/current/scripts/prefabs/moonglass_stalactites.lua#L1-L29)、[普通柱体的摇动接线](../../../raw/current/scripts/prefabs/pillar.lua#L38-L46)、[默认忽略标签](../../../raw/current/scripts/components/map.lua#L189-L199)、[放置检查](../../../raw/current/scripts/components/map.lua#L263-L279)
- **布点。** `MoonMushForest`、`RuinsIsland` 和 `ArchiveMazeEntrance` 各给三项同样的权重 `0.007`。落点先过所在房间的分布概率，再从经过滤的候选按相对权重抽取，抽中并通过落点地面检查才会记录实体。[月亮蘑菇林](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L127-L156)、[遗迹岛](../../../raw/current/scripts/map/rooms/cave/vents.lua#L199-L231)、[档案馆入口](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L544-L567)、[房间布点](../../../raw/current/scripts/map/graphnode.lua#L449-L464)、[落点地面](../../../raw/current/scripts/map/graphnode.lua#L238-L244)、[权重计算](../../../raw/current/scripts/map/forest_map.lua#L16-L52)

## 关联机制导航

| 对象 | 消费方式与实际边界 |
|---|---|
| 静态物理和放置检查 | 五种静态柱的 helper 加 `blocker`，设物理组为 `OBSTACLES`，掩码纳入物品、角色和巨型生物。钟乳柱的 `NOBLOCK` 进入默认放置忽略表。带自定义忽略表的放置调用走该调用自己的过滤。[静态 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669) [放置过滤](../../../raw/current/scripts/components/map.lua#L189-L199) [放置消费](../../../raw/current/scripts/components/map.lua#L263-L279) |
| 通行与传送检查 | `Map:IsPassableAtPoint` 检查地面／平台这一层，柱子的物理体仍由碰撞系统处理。以瞬移法杖为例，请求和落点执行另查地面目标阻碍及跨区域传送许可。阻碍查询收 `groundtargetblocker` 和 `groundhole`，本族工厂没有给柱体加这两个标签。[地面判断](../../../raw/current/scripts/components/map.lua#L40-L72) [阻碍标签](../../../raw/current/scripts/components/map.lua#L206-L207) [阻碍查询](../../../raw/current/scripts/components/map.lua#L227-L237) [法杖请求与结算](../../../raw/current/scripts/components/blinkstaff.lua#L51-L68) [跨区域许可](../../../raw/current/scripts/componentutil.lua#L1390-L1408) |
| 守护者碰撞与 AI | `pillar_ruins` 的 `charge_barrier` 使符合速度等门禁的碰撞处理发出 `collision_stun`。同柱的 `quake_on_charge` 分支将目标记入近期碰撞表，推柱体 `shake` 并调用地震函数。AI 同样用 `quake_on_charge` 搜柱确定近柱和跳砸条件。其余五项也能接收 `shake`，工厂只给遗迹柱两个守护者专用标签。[标签与监听](../../../raw/current/scripts/prefabs/pillar.lua#L22-L44) [碰撞安装](../../../raw/current/scripts/prefabs/minotaur.lua#L530-L531) [速度等门禁](../../../raw/current/scripts/prefabs/minotaur.lua#L282-L290) [碰撞消费](../../../raw/current/scripts/prefabs/minotaur.lua#L254-L269) [近柱查询](../../../raw/current/scripts/brains/minotaurbrain.lua#L60-L67) [跳砸检查](../../../raw/current/scripts/brains/minotaurbrain.lua#L125-L136) · [[reference/prefabs/minotaur#受击阶段与场地碰撞|远古守护者的场地碰撞]] |
| 动态 `timer`、地震及落石 | 守护者对遗迹柱尝试发起微型地震时查柱上的 `ram_quake`。通过后发 `ms_miniquake`，尝试安排落石，必要时给柱加 `timer` 并启动 20 秒计时。这个计时和守护者自己的近期碰撞表分别控制回调。原版重载柱体时工厂未挂 `timer`，且该计时保存数据未请求自动补组件。地震与落石各自结算。[地震及冷却](../../../raw/current/scripts/prefabs/minotaur.lua#L203-L217) [近期碰撞](../../../raw/current/scripts/prefabs/minotaur.lua#L254-L266) [落石门禁与放置](../../../raw/current/scripts/prefabs/minotaur.lua#L344-L377) [世界地震监听](../../../raw/current/scripts/components/quaker.lua#L750) [计时保存](../../../raw/current/scripts/components/timer.lua#L122-L142) [缺失组件回载](../../../raw/current/scripts/entityscript.lua#L1987-L2015) · [[reference/components/quaker#地震生命周期|地震机制]] · [[reference/prefabs/cave-rock-obstacles|块状废墟]] |

## 验证记录

- Steam buildid 26797476 源码核对六项注册、简中命名路径、新图权重与布局样例、两条旧档补建路径（月亮蘑菇林静态布局，以及 5.24 蝙蝠洞仅补洞实体、不铺柱体布局）、端分界、放置检测和远古守护者撞柱。[5.24 升级标记](../../../raw/current/scripts/savefileupgrades.lua#L1417-L1420) [主模拟专用](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L9) [读回标记](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1131) [候选节点与两次尝试](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L586-L601) [只生成实体](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L85-L105) [执行后清标记](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1076-L1079)
- 同版核对三个月光玻璃钟乳柱的工厂拼名、动画、默认放置过滤和三处房间分布。按三个注册名精确查 `languages/chinese_s.po` 的 `STRINGS.NAMES`，均无命中。
- 未穷举布局组合、碰撞边缘、客户端寻路及实际传送落点表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|自然资源与地貌]]。
