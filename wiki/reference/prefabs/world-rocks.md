---
title: "岩石、月光玻璃与石化树"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "岩石、月光玻璃与石化树的采掘工作量、外观和掉落，另查地表陨石生成器的波次、落地出岩与天体宝球。玄武岩及玄武岩柱是静态障碍，另查地表布点与月雹积层。"
aliases: ["rock1", "rock2", "rock_flintless", "rock_flintless_med", "rock_flintless_low", "rock_moon", "rock_moon_shell", "moonglass_rock", "rock_petrified_tree", "rock_petrified_tree_short", "rock_petrified_tree_med", "rock_petrified_tree_tall", "rock_petrified_tree_old", "岩石", "巨砾", "硝石岩", "金脉岩石", "无燧石岩", "月岩岩石", "可疑的岩石", "月光玻璃", "月光玻璃矿", "石化树", "挖岩石掉落", "陨石天体宝球", "采月亮碎片", "basalt", "basalt_pillar", "玄武岩", "玄武岩柱", "玄武岩能挖吗", "meteorspawner", "陨石生成器", "地表流星雨", "shadowmeteor", "流星"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rocks.lua", "actions.lua", "components/workable.lua", "components/lootdropper.lua", "components/lunarhailbuildup.lua", "components/inspectable.lua", "components/worldmeteorshower.lua", "components/meteorshower.lua", "entityscript.lua", "mainfunctions.lua", "standardcomponents.lua", "simutil.lua", "prefabs/shadowmeteor.lua", "prefabs/moonrockseed.lua", "prefabs/evergreens.lua", "map/rooms/forest/terrain_moonisland.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/basalt.lua", "stringutil.lua", "componentactions.lua", "map/resource_substitution.lua", "map/level.lua", "map/storygen.lua", "map/rooms/forest/mandrake.lua", "map/layouts.lua", "map/static_layouts/insane_pig.lua", "map/graphnode.lua", "map/object_layout.lua", "prefabs/meteorspawner.lua", "map/rooms/forest/terrain_rocky.lua", "prefabs/forest.lua", "gamelogic.lua", "worldsettings_overrides.lua", "map/levels.lua", "map/terrain.lua", "map/forest_map.lua", "components/map.lua", "prefabs/world.lua", "prefabs/moon_device.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩石、月光玻璃与石化树

## 快速判断

- `rocks.lua` 的岩石、地面月光玻璃与石化树用 `MINE`。岩石满载工作量通常为 6，石化树和预置无燧石岩变体另有初始值。耗尽才结算本体的矿物表。[采掘接线](../../../raw/current/scripts/prefabs/rocks.lua#L291-L310)、[结算](../../../raw/current/scripts/prefabs/rocks.lua#L168-L181)、[常量](../../../raw/current/scripts/tuning.lua#L856-L873)
- 找金块用 `rock2`，找硝石用 `rock1`，无燧石岩只在本体表给石头。月岛的月光玻璃 `moonglass_rock` 掉月亮碎片，可疑的岩石 `rock_moon_shell` 挖完另生成天体宝球。[陆地矿表](../../../raw/current/scripts/prefabs/rocks.lua#L65-L109)、[月光玻璃表](../../../raw/current/scripts/prefabs/rocks.lua#L131-L136)、[宝球生成](../../../raw/current/scripts/prefabs/rocks.lua#L391-L405)
- 区分[采掘与掉落](#采掘与掉落)、[可疑的岩石](#可疑的岩石)、[月光玻璃](#月光玻璃)和[石化树](#石化树)。矿物物品的使用与入栏规则见 [[reference/prefabs/basic-mineral-materials]]、[[reference/prefabs/moonglass-materials]]，巨石枝的砍倒转采掘见 [[reference/prefabs/tree-rocks]]。
- [玄武岩障碍](#玄武岩障碍)的本体没有采掘组件，月雹覆盖后仍可单独清积层。[障碍工厂](../../../raw/current/scripts/prefabs/basalt.lua#L28-L53)、[积层动作](../../../raw/current/scripts/actions.lua#L6638-L6652)
- [陨石生成器](#陨石生成器)在岩地布点，进入世界后由组件按冷却和邻近玩家情况发起流星雨。实际落点与出岩在陨石一侧结算。[房间配置](../../../raw/current/scripts/map/rooms/forest/terrain_rocky.lua#L40-L51)、[波次冷却](../../../raw/current/scripts/components/meteorshower.lua#L252-L276)

## 注册与构造

| 注册与简中名 | 初始工作量与分支 | 入口 |
|---|---|---|
| `rock1` 岩石 | 6，普通岩石外观，硝石表 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L315-L325)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L524)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351460-L351462) |
| `rock2` 岩石 | 6，金脉外观与小地图图标，金块表 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L327-L337)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L525)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351465-L351467) |
| `rock_flintless`、`rock_flintless_med`、`rock_flintless_low`，均为岩石 | 按注册分别为 6、4、2，初始动画为 `full`、`med`、`low`，用三张石头表 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L339-L376)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L526-L528)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351525-L351537) |
| `rock_moon` 岩石 | 6，月岩表，有月岛布点 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L378-L389)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L529)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351555-L351557)、[布点例](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L103-L107) |
| `rock_moon_shell` 可疑的岩石 | 6，带 `meteor_protection` 标签，共用月岩小地图图标，采完执行外壳收尾 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L407-L423)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L530)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351560-L351562) |
| `moonglass_rock` 月光玻璃 | 6，单一注册内随机四种外观 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L429-L462)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L531)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348440-L348442) |
| `rock_petrified_tree`、`rock_petrified_tree_short`、`rock_petrified_tree_med`、`rock_petrified_tree_tall`、`rock_petrified_tree_old`，均显示石化树 | 通用注册随机尺寸，固定注册分别为小／中／大／老，尺寸改采掘量、碰撞体与掉落 | [工厂](../../../raw/current/scripts/prefabs/rocks.lua#L465-L522)、[注册](../../../raw/current/scripts/prefabs/rocks.lua#L532-L536)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351565-L351567) |

`baserock_fn` 公共端建带碰撞、动画和地图图标的联网实体，附 `boulder` 标签与雪外观。主模拟在 `SetPristine` 后挂载采掘、战利品、检视、月雹小档及作祟组件。显示名取注册名写入的名称，石化树主动统一实例名。月壳的 `inspectable.nameoverride="ROCK_MOON"` 用于检视台词，悬停名仍为「可疑的岩石」。[端分界](../../../raw/current/scripts/prefabs/rocks.lua#L243-L312)、[名称写入](../../../raw/current/scripts/entityscript.lua#L840-L844)、[显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[检视取名](../../../raw/current/scripts/components/inspectable.lua#L1-L8)、[月壳](../../../raw/current/scripts/prefabs/rocks.lua#L407-L420)

## 采掘与掉落

普通采掘由工具效率等决定实际扣除的工作量。每次结算后，共用 `OnWork` 在 `0 < workleft < 2` 时播 `low`，`2 ≤ workleft < 4` 时播 `med`，`workleft ≥ 4` 时播 `full`。阈值来自全局 `ROCKS_MINE=6`，小岩、石化树同用阈值。工作量清零时播破裂 FX，按本体的共享机会表掉物，通常立即移除。月壳保留到专用收尾。[工具结算](../../../raw/current/scripts/actions.lua#L1704-L1727)、[采掘回调](../../../raw/current/scripts/prefabs/rocks.lua#L168-L200)、[常量](../../../raw/current/scripts/tuning.lua#L856-L858)、[月壳例外](../../../raw/current/scripts/prefabs/rocks.lua#L414-L422)

| 本体注册 | 工作耗尽固定给 | 逐条随机加掉的基础机会 |
|---|---|---|
| `rock1` | 石头 ×3、硝石 ×1、燧石 ×1 | 硝石 25%，燧石 60%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L65-L74) |
| `rock2` | 石头 ×3、金块 ×1、燧石 ×1 | 金块 25%，燧石 60%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L76-L85) |
| `rock_flintless`／`_med`／`_low` | 依次为石头 ×4／×3／×2 | 各追加 1 石头的基础机会依次为 60%／40%／20%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L87-L109) |
| `rock_moon` | 石头 ×1、燧石 ×1、月岩 ×2 | 两条独立月岩项，分别 60% 与 30%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L111-L119) |
| `rock_moon_shell` | 石头 ×1、燧石 ×1、月岩 ×3 | 月岩 30%。宝球另走完成回调。[表](../../../raw/current/scripts/prefabs/rocks.lua#L121-L129) |
| `moonglass_rock` | 月亮碎片 ×2 | 月亮碎片 25%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L131-L136) |

表中 100% 项直接并入掉落列表。低于 100% 的项逐项抽取，`lootdropper` 用仍有效的最后工作者修正概率。该表只计算本体采掘。若月雹积层监听仍在，工作量清零的 `worked` 事件先触发积层的破坏结算，随后才执行本体 `OnWork`。[工作事件顺序](../../../raw/current/scripts/components/workable.lua#L145-L166)、[幸运来源](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[机会表执行](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[月雹监听](../../../raw/current/scripts/components/lunarhailbuildup.lua#L165-L173)

## 陨石生成器

- **新世界布点。** 地表 `Rocky` 房间的 `countprefabs` 抽取 1～2 个 `meteorspawner` 的布点目标，另有独立的月岩岩石和烧灼地面记录。图节点先检查可用点数，再写陆地上的实体记录，世界载入实体记录时才实例化。生成器自身非联网、带 `CLASSIFIED`，只挂 `meteorshower`，构造先随机波次等级并启动冷却。[房间](../../../raw/current/scripts/map/rooms/forest/terrain_rocky.lua#L40-L51)、[计数与落点](../../../raw/current/scripts/map/graphnode.lua#L359-L415)、[陆地门禁](../../../raw/current/scripts/map/graphnode.lua#L238-L245)、[实例化](../../../raw/current/scripts/gamelogic.lua#L613-L629)、[工厂](../../../raw/current/scripts/prefabs/meteorspawner.lua#L1-L14)、[冷却初始化](../../../raw/current/scripts/components/meteorshower.lua#L128-L142)
- **波次与落点。** 正数冷却到点时，在生成器附近 `METEOR_SHOWER_SPAWN_RADIUS + 60` 范围内有人即开波，否则每 `SEG_TIME / 3` 重试，约半天用完重试数后仍可开波。波次要求抽出的时长和频率均为正。波内 `半径 + 30` 范围无人时按离屏系数降低生成频率。每次尝试扇形搜索可通行点，找不到便跳过这颗；找到才在该点生成 `shadowmeteor`，尺寸和落地掉落另行判定。[重试常量](../../../raw/current/scripts/components/meteorshower.lua#L3-L5)、[冷却](../../../raw/current/scripts/components/meteorshower.lua#L252-L276)、[波次与离屏](../../../raw/current/scripts/components/meteorshower.lua#L200-L235)、[扇形搜索](../../../raw/current/scripts/components/meteorshower.lua#L152-L197)、[半径与离屏倍率](../../../raw/current/scripts/tuning.lua#L3124-L3127)
- **读档续接。** 组件保存等级、剩余时间相对该档最大时长的比例、波内间隔和冷却重试数。读档按当前最大时长还原剩余时间（无版本字段的老记录直接以秒裁切），根据有无波内间隔恢复周期任务或冷却任务。当前保存的中／大陨石余量键是 `mediumleft/largeleft`，加载读取的是 `medium_remaining/large_remaining`，因此本版新写档中这两项读回默认为 0。世界设置 `meteorshowers=never` 将新冷却／新波次所用的时长和速率归零，存有波内间隔的读档分支仍会先排任务。[组件存读档](../../../raw/current/scripts/components/meteorshower.lua#L278-L321)、[设置分支](../../../raw/current/scripts/worldsettings_overrides.lua#L3106-L3146)、[应用设置](../../../raw/current/scripts/worldsettings_overrides.lua#L3302)
- **首次月壳转换。** 地表的 `worldmeteorshower` 单独存进度。只有陨石落在有效地面并在掉落循环掷中候选，才会将候选交给世界组件。进度尚未锁定时，普通月岩岩石候选先累加机会值，再看总机会值、已过 60 个循环或掷骰；特制月壳候选直接将进度锁为 1。转换或强制标记会让该候选跳过普通岩石的空间筛选，实际仍须生成成功；进度已锁的月壳候选会改回普通月岩岩石。[地表组件](../../../raw/current/scripts/prefabs/forest.lua#L678)、[转换及存档](../../../raw/current/scripts/components/worldmeteorshower.lua#L14-L60)、[落地候选结算](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L134-L179)、[落地门禁](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L62-L65)

### 流星（shadowmeteor）

- `shadowmeteor` 注册为联网的落地攻击实体，简中键显示「流星」。主模拟以任务驱动，无状态图、Brain 或持久化。地表陨石雨选中落点后立即传尺寸和外围标记。[[reference/prefabs/moon_device|月亮虹吸器]]的陨石调度体分六次生成，只写位置，交由工厂的零延时任务抽小／中／大。 [注册](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L342) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L351955-L351957) · [工厂与自动尺寸](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L302-L339) · [陨石雨](../../../raw/current/scripts/components/meteorshower.lua#L165-L196) · [虹吸器调度](../../../raw/current/scripts/prefabs/moon_device.lua#L593-L629)
- `SetSize` 取消自动尺寸任务，按尺寸设置破坏量与掉落候选，父挂[[reference/prefabs/houndwarning_lvl1|落点警示]]。预警 1 秒后播放撞击动画，同时安排 0.33 秒后的撞击结算、监听动画结束移除本体，并从动画开始计 3 秒设兜底移除。撞击回调先播放音效、移除落点警示并请求震屏，再判定落点。有效视觉陆地才烧灼、处理附近可工作物／战斗实体／地面物品并走掉落循环。船面等无效落点改走溅水分支。 [设置与警示](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L186-L230) · [候选与调度](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L232-L299) · [撞击结算](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L46-L179) · [视觉陆地判定](../../../raw/current/scripts/entityscript.lua#L1847-L1849)

## 可疑的岩石

- 陨石生成侧可在一波中选到特制月壳陨石，普通的 `rock_moon` 落地候选也可能在世界组件里升级为 `rock_moon_shell`。该组件在确定月壳后锁住升级状态，后续遇到月壳候选会改回普通 `rock_moon`。撞击回调须通过 `IsOnValidGround()` 才进入掉落循环。船面不满足视觉陆地判定，回调在处理音效、警示和震屏后改走溅水分支。[波次选型](../../../raw/current/scripts/components/meteorshower.lua#L171-L173)、[波次抽签](../../../raw/current/scripts/components/meteorshower.lua#L217-L220)、[陨石候选](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L245-L287)、[世界转换](../../../raw/current/scripts/components/worldmeteorshower.lua#L14-L40)、[有效地面](../../../raw/current/scripts/entityscript.lua#L1847-L1849)、[溅水分支](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L46-L68)、[落地后的具体生成](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L134-L179)
- 采掘归零时本体先掉矿物，暂留外壳。随后 `workfinished` 监听移除碰撞，原地生成 `moonrockseed`（天体宝球）并调用其 `OnSpawned`。外壳转为不存档且不可点击，播放破裂动画，2 秒后开始淡出清理。宝球自己的灯光和原型机用途见 [[reference/prefabs/moonrockseed]]。[采掘结算](../../../raw/current/scripts/prefabs/rocks.lua#L168-L181)、[完成事件](../../../raw/current/scripts/components/workable.lua#L151-L166)、[外壳收尾](../../../raw/current/scripts/prefabs/rocks.lua#L391-L420)、[淡出](../../../raw/current/scripts/simutil.lua#L575-L597)、[宝球初始化回调](../../../raw/current/scripts/prefabs/moonrockseed.lua#L205-L212)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L348465-L348467)

## 月光玻璃

地面 `moonglass_rock` 在部分月岛房间列为生成候选。它的 `rock_type` 在主模拟构造时抽 1～4，只改动画 bank 和 build。存档保存此字段，读档恢复外观。四型共用月亮碎片机会表，碎片物品注册为 `moonglass`。 [月岛布点例](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L21-L29)、[换外观与存档](../../../raw/current/scripts/prefabs/rocks.lua#L425-L460)、[掉落表](../../../raw/current/scripts/prefabs/rocks.lua#L131-L136)、[碎片译名](../../../raw/current/scripts/languages/chinese_s.po#L348420-L348422)

洞穴布景的三种月光玻璃钟乳柱见 [[reference/prefabs/cave-pillars#月光玻璃钟乳柱|月光玻璃钟乳柱]]。

## 石化树

常青树石化先记下原树坐标与 RGB、移除原树，再按成长阶段尝试生成短／中／高／老的固定矿体。生成成功才把原 RGB 和 X／Z 写给矿体，矿体的 Y 固定为 0。直接生成无后缀的 `rock_petrified_tree` 则抽尺寸：随机数大于 0.90 取老，大于 0.60 取矮，小于 0.30 取中，其余取高。[石化映射与换树](../../../raw/current/scripts/prefabs/evergreens.lua#L723-L754)、[通用注册抽取](../../../raw/current/scripts/prefabs/rocks.lua#L482-L494)、[固定注册](../../../raw/current/scripts/prefabs/rocks.lua#L504-L522)

| 尺寸 | 固定注册 | 工作量 | 固定石头 | 基础加掉项 |
|---|---|---:|---:|---|
| 矮 | `rock_petrified_tree_short` | 2 | 1 | 石头 35%，硝石 25%，燧石 25%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L153-L159) |
| 中 | `rock_petrified_tree_med` | 3 | 1 | 石头 75%，硝石 40%，燧石 25%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L138-L144) |
| 高 | `rock_petrified_tree_tall` | 4 | 2 | 石头 35%，硝石 65%，燧石 75%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L145-L152) |
| 老 | `rock_petrified_tree_old` | 1 | 0 | 石头各 50% 两条，硝石 25%，燧石 75%。[表](../../../raw/current/scripts/prefabs/rocks.lua#L160-L166) |

换尺寸同时设置动画、碰撞和采掘量。`treeSize` 会存档，读取它时重设该尺寸的初始工作量。四个变体实例的 `prefab` 统一为 `rock_petrified_tree`，生成仍可用原注册名，生成流程会给统一名和不同的原注册名分别调用已注册的 prefab postinit。按当前尺寸分支时读 `treeSize`。[尺寸与读档](../../../raw/current/scripts/prefabs/rocks.lua#L202-L241)、[实例名](../../../raw/current/scripts/prefabs/rocks.lua#L465-L478)、[生成与 postinit](../../../raw/current/scripts/mainfunctions.lua#L387-L407)、[工作量](../../../raw/current/scripts/tuning.lua#L870-L873)

## 玄武岩障碍

| 注册与简中名 | 工厂差异 | 证据 |
|---|---|---|
| `basalt` 玄武岩 | 主模拟从 `block1`、`block4`、`block2` 中抽一个动画 | [注册](../../../raw/current/scripts/prefabs/basalt.lua#L57)、[随机外观](../../../raw/current/scripts/prefabs/basalt.lua#L43-L47)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341810-L341812) |
| `basalt_pillar` 玄武岩柱 | 固定 `block3`，共用小地图图标和障碍物理 | [注册](../../../raw/current/scripts/prefabs/basalt.lua#L58)、[公共端](../../../raw/current/scripts/prefabs/basalt.lua#L22-L37)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341815-L341817) |

- **工厂。** 两项共用联网实体、`blocker` 动画资源、`basalt.png` 和半径 1 的静态障碍。主模拟挂 `inspectable`，两项都用 `BASALT` 检视台词，悬停仍按各自的注册名取译名。工厂另随机设置灰阶，文件中的 `onsave`／`onload` 没有绑定实例回调，不能依赖其保存本次抽到的动画。[构造及局部函数](../../../raw/current/scripts/prefabs/basalt.lua#L1-L58)、[静态碰撞组](../../../raw/current/scripts/standardcomponents.lua#L658-L669)、[悬停取名](../../../raw/current/scripts/entityscript.lua#L840-L849)、[台词取键](../../../raw/current/scripts/stringutil.lua#L364-L376)
- **布点。** `MandrakeHome` 的计数函数掷中才委托 `InsanePighouse`，布局里的对象类型包含 `basalt`，由图节点落布局实体。[房间配置](../../../raw/current/scripts/map/rooms/forest/mandrake.lua#L2-L14)、[布局映射](../../../raw/current/scripts/map/layouts.lua#L311)、[布局对象](../../../raw/current/scripts/map/static_layouts/insane_pig.lua#L60-L75)、[图节点调用](../../../raw/current/scripts/map/graphnode.lua#L256-L269)、[布局执行](../../../raw/current/scripts/map/object_layout.lua#L509-L527)
- **资源替换。** `basalt` 是 `rock1`／`rock2` 的替换候选。关卡构造从 `data.substitutes` 取配置，缺项时默认空表。配置某种岩石后，关卡先抽一个替代物，再按 `perstory` 对各任务掷签，命中时由 `pertask` 改房间的分布权重。按 `substitutes` 定向反查本版 Lua，内置关卡的登记数据均未设置该字段，这批关卡不会走此替换路径。自定义关卡若给 `Level(data)` 传入该字段，可启用同一逻辑。[内置关卡入口](../../../raw/current/scripts/map/levels.lua#L799-L802)、[模组关卡入口](../../../raw/current/scripts/map/levels.lua#L775-L783)、[字段默认值](../../../raw/current/scripts/map/level.lua#L13-L14)、[替换候选](../../../raw/current/scripts/map/resource_substitution.lua#L1-L3)、[按任务抽取](../../../raw/current/scripts/map/level.lua#L55-L73)、[权重消费](../../../raw/current/scripts/map/storygen.lua#L1212-L1229)
- **地面过滤。** 两种玄武岩的过滤表都列 `ROAD`、`WOODFLOOR`、`SCALE`、`CARPET`、`CHECKER`。遇到这些地面，世界生成的候选过滤会剔除对应条目，运行时的 `Map:CanPlacePrefabFilteredAtPoint` 会拒绝该 Prefab。地面表只限制传入的候选。按 `basalt_pillar` 的全名反查本版 Lua，命中为工厂注册、世界依赖、地面表和图鉴注释，地图布点及生成调用均无直接字面命中。[地面表](../../../raw/current/scripts/map/terrain.lua#L77-L81)、[世界生成过滤](../../../raw/current/scripts/map/forest_map.lua#L23-L35)、[运行时过滤](../../../raw/current/scripts/components/map.lua#L607-L621)、[世界依赖](../../../raw/current/scripts/prefabs/world.lua#L160-L161)
- **月雹积层。** `MakeSnowCovered` 在主模拟给联网本体挂积层组件，随后设大档。带 `MINE_tool` 的工具对有 `LunarBuildup` 的目标提供 `REMOVELUNARBUILDUP`，执行时复查积层可清性并将工作送给积层组件。正常 `MINE` 要求本体持有匹配且可工作的 `workable`，玄武岩两项均未挂载。[工厂](../../../raw/current/scripts/prefabs/basalt.lua#L43-L53)、[积层挂接](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[大档](../../../raw/current/scripts/standardcomponents.lua#L923-L927)、[工具动作候选](../../../raw/current/scripts/componentactions.lua#L1854-L1864)、[动作分流](../../../raw/current/scripts/actions.lua#L6638-L6652)、[本体工作门禁](../../../raw/current/scripts/actions.lua#L1694-L1699) · [[reference/components/lunarhailbuildup#关键接口|月雹积层]]

## 关联机制导航

| 类型 | 用途 | 入口 |
|---|---|---|
| `workable` | 每次 `MINE` 更新工作进度。普通岩石和月光玻璃沿用默认 `savestate=false`，月光玻璃只额外保存外观。 | [[reference/components/workable#关键接口]]、[初始化](../../../raw/current/scripts/prefabs/rocks.lua#L291-L296)、[组件默认](../../../raw/current/scripts/components/workable.lua#L34)、[存档](../../../raw/current/scripts/components/workable.lua#L106-L120) |
| `lootdropper` | 本体共用逐条机会表，由最后工作者影响概率项。 | [[reference/components/lootdropper#关键接口]]、[机会表](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) |
| 雪与月雹 | 雪用符号覆盖，主模拟的联网岩石另挂月雹并设小档。 | [[reference/components/lunarhailbuildup#关键接口]]、[雪及挂接](../../../raw/current/scripts/standardcomponents.lua#L843-L863)、[月雹小档](../../../raw/current/scripts/standardcomponents.lua#L909-L914) |
| `hauntable` 与 FX | `MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进采掘。岩石挖完生成破裂 FX，石化树另加 `collapse_small`。 | [[reference/components/hauntable#关键接口]]、[[reference/prefabs/rock_break_fx]]、[作祟接线](../../../raw/current/scripts/prefabs/rocks.lua#L304-L310)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[破裂生成](../../../raw/current/scripts/prefabs/rocks.lua#L168-L181)、[石化树标记](../../../raw/current/scripts/prefabs/rocks.lua#L478-L494) |

## 验证记录

- 以 Steam build 26474873 核对注册、简中名、采掘工作量与常规掉落、陨石落地变体、外壳收尾、月光玻璃外观及石化树尺寸存档。
- 以 Steam build 26797476 复核流星注册、两条常规生成链、预警、撞地和清理，并比对两版简中名称。未实测实际落点或动画事件时序。
- Steam build 26797476 核对玄武岩族构造、命名、碰撞、月雹积层与生成入口。既有 Lua 证据文件与上一版字节一致，既有简中键的三行译文证据同位一致。
- Steam build 26797476 核对 `meteorspawner` 计数布点、冷却重试、离屏波次、落点筛选、组件读档和世界月壳进度。生成器以注册名定位，简中名称表无该注册键。
- 未覆盖全部地图房间与活动替换配置、联机动画实显或实测掉率。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
