---
title: "普通鸟族六注册（crow、robin、robin_winter、canary、quagmire_pigeon、puffin）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "birds.lua 用一个 makebird 工厂出六个注册：三个按地皮选的野外鸟（乌鸦／红雀／雪雀）、只在特殊模式出现的鸽子、由稻草人把乌鸦顶替出来的金丝雀，以及只在水面出现的海鹦鹉。同一工厂还带三件共用副作用——死亡只随机抽一件羽毛或小块肉、活着的鸟在飞走或周期任务时把慈悲物品掉在脚下、入栏后按鲜度饿死并把掉落塞进容器；捕捉仍走 birdtrap 的 bird 标签而非 canbetrapped。"
aliases: ["crow", "robin", "robin_winter", "canary", "quagmire_pigeon", "puffin", "乌鸦", "红雀", "雪雀", "金丝雀", "鸽子", "海鹦鹉", "普通鸟", "鸟", "捕鸟", "引鸟", "鸟掉羽毛"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/birds.lua", "components/birdspawner.lua", "brains/birdbrain.lua", "stategraphs/SGbird.lua", "components/eater.lua", "components/cookable.lua", "components/lootdropper.lua", "components/periodicspawner.lua", "components/sleeper.lua", "components/trap.lua", "prefabs/birdtrap.lua", "prefabs/birdcage.lua", "standardcomponents.lua", "prefabs/world.lua", "prefabs/quagmire.lua", "map/layouts.lua", "cooking.lua", "gamemodes.lua", "tuning.lua", "languages/chinese_s.po", "components/inventoryitem.lua", "componentutil.lua", "constants.lua", "entityscript.lua", "prefabs/corpses.lua", "prefabs/meats.lua", "prefabs/trap.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 普通鸟族六注册（crow、robin、robin_winter、canary、quagmire_pigeon、puffin）

## 快速判断

- 职责与适用：`prefabs/birds.lua` 全文只有**一个** `Prefab(` 调用点（`makebird(...)` 工厂内部的 `Prefab(name, fn, assets, prefabs)`，实参是变量 `name`）；六个注册名以实参形式出现在末尾六次 `makebird(...)` 里，工厂内另有一批同名字面量分支（`name == "canary"`、`name == "quagmire_pigeon"`、`name == "puffin"`、`bank or "crow"` 等）。所以检索 `Prefab("crow")` 不会有命中，按鸟名检索则命中这些实参与分支；改属性只能改工厂里的 `name == "..."` 分支或末尾实参。[工厂返回](../../../raw/current/scripts/prefabs/birds.lua#L427)、[六次调用](../../../raw/current/scripts/prefabs/birds.lua#L436-L441)
- 优先使用：自然刷鸟、地皮鸟种、落点与「诱饵／陷阱重定位」→ [[reference/components/birdspawner]]；捕捉与耐久 → [[reference/prefabs/traps]]（S3）；掉落加权与燃烧分支 → [[reference/components/lootdropper#关键接口]]（S4）；羽毛消费端 → [[reference/prefabs/bird-feathers]]；直接烤制 → [[reference/components/cookable]]。
- 重要副作用：死亡只**随机抽一件**（`numrandomloot = 1`），不是羽毛与肉各掉一份；活鸟另有「慈悲物品」周期任务与 20% 的飞走复查；入栏后按鲜度饿死，饿死时把 `GenerateLoot()` 的结果塞进持有者容器。[掉落表](../../../raw/current/scripts/prefabs/birds.lua#L319-L328)、[慈悲物品](../../../raw/current/scripts/prefabs/birds.lua#L380-L385)、[入栏鲜度](../../../raw/current/scripts/prefabs/birds.lua#L399)
- 修改边界：不写生成器调度与玩家数量修正（[[reference/components/birdspawner]] 已写）、不写陷阱组件本体（S3）、不写中毒金丝雀形态（[[reference/prefabs/canary-poisoned]]）、不写变异鸟两注册（[[reference/prefabs/mutant-birds]]）。

## 注册与构造

| 注册名／变体 | 工厂展开（`makebird(name, soundname, no_feather, bank, custom_loot_setup, water_bank)`） | 差异与证据 |
|---|---|---|
| `crow` | `makebird("crow", "crow")` | 基础鸟。地皮表里 `ROCKY`／`DIRT`／`MARSH` 只有它，`SAVANNA`／`FOREST` 与 robin 二选一；嘉年华布景会把非 `crow` 的地皮鸟强制改回 `crow`。[地皮表](../../../raw/current/scripts/components/birdspawner.lua#L17-L33) |
| `robin` | `makebird("robin", "robin")` | 夏季形态；冬季由生成器**把名字换成** `robin_winter`，不是 robin 自己换 build。[冬季替换](../../../raw/current/scripts/components/birdspawner.lua#L249) |
| `robin_winter` | `makebird("robin_winter", "junco")` | 声音名是 `junco`、build 是 `robin_winter_build`；地皮表里没有它，只由 robin 在冬季替换而来。 |
| `canary` | `makebird("canary", "canary")` | 羽毛权重被写死 `.1`；依赖表追加 `canary_poisoned`；毒气吸气逻辑只给它挂。[羽毛权重](../../../raw/current/scripts/prefabs/birds.lua#L324)、[依赖](../../../raw/current/scripts/prefabs/birds.lua#L228-L229)、[毒气](../../../raw/current/scripts/prefabs/birds.lua#L401-L417) |
| `quagmire_pigeon` | `makebird("quagmire_pigeon", "quagmire_pigeon", true)` | 第三实参 `no_feather = true` → 不掉羽毛、资源里也没有 `feather_quagmire_pigeon`；依赖表整表换成 `quagmire_smallmeat`／`quagmire_cookedsmallmeat`；掉落与烤制产物都走 `quagmire_*` 变体。[依赖分支](../../../raw/current/scripts/prefabs/birds.lua#L207-L222)、[烤制产物](../../../raw/current/scripts/prefabs/birds.lua#L351-L352) |
| `puffin` | `makebird("puffin", {name="puffin", bank="turnoftides"}, true, "puffin", puffin_loot_setup, "puffin_water")` | 唯一同时有自定义 `bank` 与 `water_bank` 的鸟：浮水时不沉、可穿过 LIMITS 墙（碰撞掩码只留地面）、惊飞距离取 `WATERBIRD_SEE_THREAT_DISTANCE`；`no_feather = true` 但定制掉落表掉的仍是 `feather_crow`。[工厂](../../../raw/current/scripts/prefabs/birds.lua#L259-L265)、[浮水与换 bank](../../../raw/current/scripts/prefabs/birds.lua#L290-L292)、[惊飞距离](../../../raw/current/scripts/prefabs/birds.lua#L360-L364)、[定制表](../../../raw/current/scripts/prefabs/birds.lua#L430-L434)、[给定制表追加羽毛依赖](../../../raw/current/scripts/prefabs/birds.lua#L230-L231) |

**六注册共用的构造顺序**（`fn`）：实体与网络组件 → 碰撞体（浮水鸟 `GROUND`，其余 `WORLD`）→ 标签 → `MakeFeedableSmallLivestockPristine` →（浮水鸟）`MakeInventoryFloatable` → `SetPristine` 端分界；主模拟再按序挂 `locomotor`／`SGbird`／`lootdropper`／`occupier`／`eater`（`SEEDS`）／`halloweenmoonmutable`／`sleeper`／`inventoryitem`／`cookable`／`health`／`inspectable`／`combat` 与可燃可冻／`brain`／`hauntable`／`periodicspawner`／事件监听／世界刷鸟追踪／`MakeFeedableSmallLivestock`。[共用标签](../../../raw/current/scripts/prefabs/birds.lua#L269-L277)、[SG](../../../raw/current/scripts/prefabs/birds.lua#L313)、[主模拟组件段](../../../raw/current/scripts/prefabs/birds.lua#L319-L399)

| 共用项 | 取值／接线 | 证据 |
|---|---|---|
| 标签 | `bird`、注册名本身、`smallcreature`、`likewateroffducksback`、`stunnedbybomb`、`noember`、`cookable`；**没有 `canbetrapped`** | [标签段](../../../raw/current/scripts/prefabs/birds.lua#L269-L277) |
| 生命／战斗 | `TUNING.BIRD_HEALTH`＝25；`combat.hiteffectsymbol = "crow_body"`；`MakeSmallBurnableCharacter("crow_body")`＋`MakeTinyFreezableCharacter`——三者都只在非 `quagmire` 模式挂 | [战斗与可燃](../../../raw/current/scripts/prefabs/birds.lua#L354-L372)、[常量](../../../raw/current/scripts/tuning.lua#L1801) |
| 拾取 | `inventoryitem.canbepickedup = false`、`canbepickedupalive = true`、非浮水鸟 `SetSinks(true)`；`nobounce = true` | [拾取段](../../../raw/current/scripts/prefabs/birds.lua#L343-L349) |
| 惊飞距离 | 普通鸟 `BIRD_SEE_THREAT_DISTANCE`＝5；海鹦鹉 `WATERBIRD_SEE_THREAT_DISTANCE`＝6 | [赋值](../../../raw/current/scripts/prefabs/birds.lua#L360-L364)、[常量](../../../raw/current/scripts/tuning.lua#L1090)、[水鸟常量](../../../raw/current/scripts/tuning.lua#L4090) |
| 陷阱符号 | `inst.trappedbuild = name.."_build"`，由 birdtrap 的 `onspring` 读取 | [字段](../../../raw/current/scripts/prefabs/birds.lua#L305)、[陷阱侧](../../../raw/current/scripts/prefabs/birdtrap.lua#L76-L97) |
| 变异钩子 | `lunar_mutation_chance`／`gestalt_possession_chance` 与 `spawn_lunar_mutated_tuning = "SPAWN_MUTATED_BIRDS"`／`spawn_gestalt_mutated_tuning = "SPAWN_MUTATED_BIRDS_GESTALT"`，由成尸链读取 | [赋值](../../../raw/current/scripts/prefabs/birds.lua#L300-L308)、[读取端](../../../raw/current/scripts/componentutil.lua#L1505-L1530) |

**名称核验**（`chinese_s.po`，键为 `STRINGS.NAMES.<注册名全大写>`，无 `SetPrefabName`／`nameoverride`）：`CROW`＝**乌鸦**、`ROBIN`＝**红雀**、`ROBIN_WINTER`＝**雪雀**、`CANARY`＝**金丝雀**、`PUFFIN`＝**海鹦鹉**、`QUAGMIRE_PIGEON`＝**鸽子**。[CROW](../../../raw/current/scripts/languages/chinese_s.po#L344680-L344682)、[ROBIN](../../../raw/current/scripts/languages/chinese_s.po#L351445-L351447)、[ROBIN_WINTER](../../../raw/current/scripts/languages/chinese_s.po#L351450-L351452)、[CANARY](../../../raw/current/scripts/languages/chinese_s.po#L342820-L342822)、[PUFFIN](../../../raw/current/scripts/languages/chinese_s.po#L350085-L350087)、[QUAGMIRE_PIGEON](../../../raw/current/scripts/languages/chinese_s.po#L350855-L350857)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`eater`＋`cookable` | 食性 `{FOODTYPE.SEEDS}`；烤制产物 `cookedsmallmeat`（鸽子 `quagmire_cookedsmallmeat`） | 主模拟；`CanEat` 只对带 `edible` 的种子类成立，落点重定位与地面取食都靠它 | [[reference/components/eater#关键接口]]、[[reference/components/cookable#关键接口]]；[食性](../../../raw/current/scripts/prefabs/birds.lua#L332-L333)、[烤制](../../../raw/current/scripts/prefabs/birds.lua#L351-L352)、[判定](../../../raw/current/scripts/components/eater.lua#L288-L302) |
| 组件：`lootdropper` | `AddRandomLoot(feather, 权重)`＋`AddRandomLoot(smallmeat, 1)`＋`numrandomloot = 1` | 尾羽权重 `canary` 为 `.1`、其余为 `1`；海鹦鹉走定制表；鸽子走 `quagmire_smallmeat` | [[reference/components/lootdropper#关键接口]]；[表](../../../raw/current/scripts/prefabs/birds.lua#L319-L328) |
| 组件：`periodicspawner`（慈悲物品） | `SetPrefab(SpawnPrefabChooser)`＋`SetDensityInRange(20, 2)`＋`SetMinimumSpacing(8)`；游戏模式属性 `disable_bird_mercy_items` 为真时整段不挂 | 主模拟；假种子／道具由年龄与幸运决定 | [[reference/components/periodicspawner#关键接口]]；[接线](../../../raw/current/scripts/prefabs/birds.lua#L380-L385)、[关掉点](../../../raw/current/scripts/gamemodes.lua#L135) |
| 组件：`sleeper`＋`perishable`（经 helper） | `watchlight = true`、睡眠测试＝`DefaultSleepTest` 且不在 `flight` 状态；`perishable` 由 `MakeFeedableSmallLivestock` 挂上，入栏开始计时、落地停表 | 主模拟；饿死回调把 `GenerateLoot()` 结果塞进 `inventory`／`container` | [[reference/components/sleeper]]；[睡眠测试](../../../raw/current/scripts/prefabs/birds.lua#L13-L15)、[默认睡眠判定](../../../raw/current/scripts/components/sleeper.lua#L94-L101)、[入栏](../../../raw/current/scripts/prefabs/birds.lua#L399)、[helper](../../../raw/current/scripts/standardcomponents.lua#L980-L1044)、[饿死](../../../raw/current/scripts/standardcomponents.lua#L937-L974) |
| 组件：`occupier` | 供鸟笼占位；金丝雀额外把 `onoccupied` 换成毒气开关 | 主模拟；鸟笼带 `cage` 标签才启动吸气 | [[reference/components/occupier]]；[占位](../../../raw/current/scripts/prefabs/birds.lua#L330)、[金丝雀占用](../../../raw/current/scripts/prefabs/birds.lua#L167-L173)、[鸟笼标签](../../../raw/current/scripts/prefabs/birdcage.lua#L586) |
| 组件：`halloweenmoonmutable` | `SetPrefabMutated(halloweenmoonmutablefn)`：`math.random() < 0.8` → `bird_mutant`，否则 `bird_mutant_spitter` | 主模拟；由月亮精华液对本体使用触发 | [[reference/components/halloweenmoonmutable]]、[[reference/components/halloweenpotionmoon]]；[映射函数](../../../raw/current/scripts/prefabs/birds.lua#L185-L187)、[挂载](../../../raw/current/scripts/prefabs/birds.lua#L335-L337) |
| 组件：`trap`（对手侧） | 本页六注册都不带 `canbetrapped`；捕鸟陷阱按 `targettag = "bird"` 选中它们 | 服务端；陷阱自身的耐久、检取与饥饿逻辑不在此 | [[reference/prefabs/traps]]（S3）；[捕鸟陷阱标签](../../../raw/current/scripts/prefabs/birdtrap.lua#L140-L144)、[搜索](../../../raw/current/scripts/components/trap.lua#L203-L210) |
| SG／Brain：`SGbird`／`birdbrain` | 飞行、啄食、受惊、被抓、入栏等状态；Brain 只有一个优先级表：恐慌／受惊／`threatnear`／`gohome` → `flyaway` | 服务端决策、客户端表现；`flyaway` 状态带 `flight`／`busy`／`notarget` | [状态表](../../../raw/current/scripts/stategraphs/SGbird.lua#L342-L376)、[Brain](../../../raw/current/scripts/brains/birdbrain.lua#L8-L35) |
| API／数据：`NAUGHTY_VALUE` | 击杀计入孽值：`crow` 1、`robin`／`robin_winter`／`canary` 2 | 玩家击杀事件 | [常量](../../../raw/current/scripts/constants.lua#L2270-L2285) |
| 关联 Prefab：`birdcorpse`／`feather_<name>`／`cookedsmallmeat`／`smallmeat` | 依赖声明（成尸、羽毛、烤制产物、被杀掉落） | 仅声明，不等于本次一定生成 | [依赖表](../../../raw/current/scripts/prefabs/birds.lua#L207-L232) |
| 资源：`anim/crow.zip`＋`anim/<name>_build.zip`＋`sound/birds.fsb` | 六份资产**声明**都含 `anim/crow.zip` 与 `sound/birds.fsb`，再按注册名加 `<name>_build.zip`；`AnimState` bank 默认取 `crow`，海鹦鹉是 `puffin`、浮水时切 `puffin_water`；声音前缀五只为 `dontstarve`、海鹦鹉为 `turnoftides` | 客户端加载；声明不等于资源已核验存在 | [资产](../../../raw/current/scripts/prefabs/birds.lua#L192-L205)、[bank](../../../raw/current/scripts/prefabs/birds.lua#L281)、[声音银行](../../../raw/current/scripts/prefabs/birds.lua#L234-L245)、[浮水换 bank](../../../raw/current/scripts/prefabs/birds.lua#L419-L422)、[海鹦鹉实参](../../../raw/current/scripts/prefabs/birds.lua#L441) |

## 关键流程

### 生成入口

- 稻草人触发改选金丝雀的点位与时机见[[reference/prefabs/scarecrow#金丝雀如何出现|友善的稻草人]]。

- **自然刷鸟**：`birdspawner` 按活跃玩家调度，选种顺序是「quagmire 模式 → 鸽子；否则按地皮取表 → 嘉年华布景附近把非乌鸦改回乌鸦（与下一支是 `elseif`，两者互斥）／稻草人吸引把乌鸦换成金丝雀 → 月雹后按几率换成 `mutatedbird` → 冬季把 robin 换成 robin_winter」。落点、夜间停刷、雨／雹后倍率与玩家吸引差值都在组件页，这里只记与鸟种有关的分支。[选种](../../../raw/current/scripts/components/birdspawner.lua#L222-L249)、[调度与门禁](../../../raw/current/scripts/components/birdspawner.lua#L172-L213)
- **世界预载与布景**：`crow`／`robin`／`robin_winter`／`canary`／`puffin` 都在世界预载表里；`quagmire_pigeon` 不在，它在 Gorge 自己的预载表里，另有两条交易配方（3 币／折扣商人 2 币）产出同一注册。[世界预载](../../../raw/current/scripts/prefabs/world.lua#L123-L126)、[海鹦鹉预载](../../../raw/current/scripts/prefabs/world.lua#L236)、[Gorge 预载](../../../raw/current/scripts/prefabs/quagmire.lua#L96)、[商店条目](../../../raw/current/scripts/prefabs/quagmire.lua#L210-L216)
- **静态布景**：`SwampPig` 静态布局用 `unknown_bird = {"crow", "robin"}` 摆一只活鸟，这是本快照里唯一的布景级活鸟生成点。[布景定义](../../../raw/current/scripts/map/layouts.lua#L360-L364)
- **不产生活鸟的入口**：羽毛、烤制产物、`birdcorpse` 都只是依赖声明；鸟书、捕鸟陷阱另走各自路径（陷阱页与 birdspawner 页）。

### 落点、取食与惊飞

- 生成器给候选点后，`SpawnBird` 会在落点 15 半径内找「可吃且有 `bait` 组件」的地面物品（要求 `eater:CanEat`、未被持有、8 半径内无 `scarytoprey`、可通行），命中就把落点改到食物上并给它一个 `EAT` 缓冲动作；同一次遍历里也会考虑已布防的陷阱，但**不查 bait**。两条分支的完整语义在 [[reference/prefabs/traps]]（S3）与 [[reference/components/birdspawner]]，本页不重复。[重定位](../../../raw/current/scripts/components/birdspawner.lua#L519-L560)
- 鸟的食性只有 `SEEDS`，所以地面能引它的是种子类；`eater:CanEat` 还要求目标带 `edible` 组件。[食性](../../../raw/current/scripts/prefabs/birds.lua#L332-L333)、[判定](../../../raw/current/scripts/components/eater.lua#L288-L302)
- 惊飞由 Brain 单点判定：夜晚、月雹、正在受火焰伤害（但自己没着火）、或惊飞距离内有玩家／怪物／`scarytoprey`，任一成立就 `flyaway`；被作祟恐慌、`threatnear`、`gohome` 也进同一状态。[判定](../../../raw/current/scripts/brains/birdbrain.lua#L8-L35)
- `flyaway` 状态本身还带一次「掉落复查」：不在竞技场屏障内、有 `periodicspawner`、且 `math.random() <= TUNING.BIRD_LEAVINGS_CHANCE`（0.2）时调一次 `TrySpawn()`，物品落在**鸟起飞的位置**。[起飞掉落](../../../raw/current/scripts/stategraphs/SGbird.lua#L342-L376)、[常量](../../../raw/current/scripts/tuning.lua#L1798)

### 慈悲物品（活着时的低密度掉落）

- 只在游戏模式属性 `disable_bird_mercy_items` 为假时挂 `periodicspawner`；基础 40 秒＋随机 60 秒一次，最短 8 格不得有同件物品，20 半径内同件物品最多 2 个——密度与间距都按**同一 prefab** 计数。[挂载](../../../raw/current/scripts/prefabs/birds.lua#L380-L385)、[判重](../../../raw/current/scripts/components/periodicspawner.lua#L150-L178)、[默认周期](../../../raw/current/scripts/components/periodicspawner.lua#L17-L23)
- 掉落内容由 `SpawnPrefabChooser` 决定，返回 nil 时本次失败（`periodicspawner` 按基础时间的 25% 重试）：开局 3 天内只给种子；之后按 20 半径内**最年长玩家**天数——≥3 时，天数 ≤ `autumnlength`（比较秋季**长度**，与当前季节无关）给种子、≤ 一整年按 0.8、超过按 0.6 幸运掷种子（掷不中返回 nil）；`0 ≤ 天数 < 3` 按 `0.35 − 天数 × 0.1` 掷「慈悲道具」（燧石×3／树枝×2／干草），**掷不中回落种子**；无玩家时 `oldestplayer = −1`、`>= 0` 不成立，**直接回落种子**；冬季 `ChooseSeeds` 返回 nil，这些回落都变成「本次不出东西」。[选择器](../../../raw/current/scripts/prefabs/birds.lua#L50-L103)、[重试](../../../raw/current/scripts/components/periodicspawner.lua#L128-L136)、[常量](../../../raw/current/scripts/tuning.lua#L9388-L9390)
- 这不是死亡掉落，也不进 `lootdropper`：物品直接 `SpawnPrefab` 到鸟的坐标。

### 死亡掉落、烤制与入栏

- 死亡掉落走 S4 口径：`AddRandomLoot` 累加权重、`numrandomloot = 1` 只抽一次，「羽毛 vs 小块肉」因此是权重比、不是各自独立判定——乌鸦／红雀／雪雀 1:1（各 50%），金丝雀 0.1:1（羽毛 1/11≈9.09%），海鹦鹉 `feather_crow` 与小肉 1:1，鸽子只有 `quagmire_smallmeat`（必掉）。[表](../../../raw/current/scripts/prefabs/birds.lua#L319-L328)、[抽表](../../../raw/current/scripts/components/lootdropper.lua#L99-L111)
- 六注册都带 `MakeSmallBurnableCharacter`（Gorge 除外），但燃烧改写是**逐项**的、且只在真正走到 `DropLoot` 时发生：`smallmeat` 先命中熟制替代变 `cookedsmallmeat`（注册名不是 `smallmeat_cooked`，走 `cooked` 前缀那支），羽毛 `feather_*` 没有替代才退成 `ash`；受控燃烧排在这两类检查之后，保留原物（落地闷烧）。鸽子在 Gorge 没有 `burnable`，走不到这一步。[可燃](../../../raw/current/scripts/prefabs/birds.lua#L366-L372)、[逐项顺序](../../../raw/current/scripts/components/lootdropper.lua#L428-L439)、[熟制注册](../../../raw/current/scripts/prefabs/meats.lua#L909-L910)、[改写分支](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- 直接烤制用 `cookable.product`：普通鸟给 `cookedsmallmeat`，鸽子给 `quagmire_cookedsmallmeat`。六注册都带 `smallcreature`，所以 `Cookable:Cook` 会跳过鲜度继承——熟肉按自身初始鲜度生成；`1 - (1 - 原鲜度) * 0.5` 那条折损公式只对不带该标签的宿主生效。[产物](../../../raw/current/scripts/prefabs/birds.lua#L351-L352)、[结算](../../../raw/current/scripts/components/cookable.lua#L20-L40)
- 入栏：`MakeFeedableSmallLivestock` 在 `onputininventory` 时启动 `perishable`（`BIRD_PERISH_TIME`＝5 天）、`ondropped` 时停表并切到 `stunned`；饿死时把 `lootdropper:GenerateLoot()` 的结果按堆叠塞进持有者容器，并给持有者发 `murdered`（`negligent = true`）。[鲜度](../../../raw/current/scripts/prefabs/birds.lua#L399)、[饿死](../../../raw/current/scripts/standardcomponents.lua#L937-L974)、[鲜度常量](../../../raw/current/scripts/tuning.lua#L1802)

### 捕捉（S3 只引用）

- 本页六注册都**没有** `canbetrapped`，`trap`（兔子陷阱，`targettag = "canbetrapped"`）抓不到；能命中它们的是 `birdtrap` 的 `targettag = "bird"`。留存仍看 `inventoryitem.trappable`／`lootdropper.trappable`（鸟两者默认 true，会被换成「活鸟物品」）。[鸟标签](../../../raw/current/scripts/prefabs/birds.lua#L269-L277)、[两套判定](../../../raw/current/scripts/components/trap.lua#L184-L201)、[记录产物](../../../raw/current/scripts/components/trap.lua#L282-L292)、[兔子陷阱标签](../../../raw/current/scripts/prefabs/trap.lua#L78-L80)、[捕鸟陷阱标签](../../../raw/current/scripts/prefabs/birdtrap.lua#L140-L144)

### 金丝雀的毒气链（形态本身见 canary-poisoned 页）

- 只有 `canary`、且世界有 `toadstoolspawner` 时才接这段：占用者换成 `OnCanaryOccupied`（宿主带 `cage` 标签才开始吸气），`exitlimbo` 时停表转入呼气。吸气每 `SEG_TIME` 涨 1 级；`gaslevel > 12` 且 `math.random() * 12 < gaslevel - 12` 时向世界和**鸟笼**各推一次 `birdpoisoned`，数据里带 `poisoned_prefab = "canary_poisoned"`。[接线与判定](../../../raw/current/scripts/prefabs/birds.lua#L401-L417)、[吸气](../../../raw/current/scripts/prefabs/birds.lua#L129-L148)、[呼气](../../../raw/current/scripts/prefabs/birds.lua#L107-L127)
- 鸟笼收到事件后移除原鸟、把笼子切到 `_sick` 外观、按原鸟剩余鲜度比例生成 `canary_poisoned` 放进笼子；同世界的其他金丝雀还会把自己的气级压到 `math.random(6) - 1`。[笼侧](../../../raw/current/scripts/prefabs/birdcage.lua#L457-L477)、[互相压制](../../../raw/current/scripts/prefabs/birds.lua#L409-L413)
- 气级走 `OnSave`／`OnLoad` 单独存取（`data.gaslevel`，向上取整保存、向下取整恢复），与鸟的其余状态分开。

## 典型接入

### 让自定义小生物像鸟一样「入栏开始腐烂、腐坏掉进容器」

- 前提与选择：目标已有 `inventoryitem` 与 `lootdropper`，在服务端 `modmain.lua` 里用 `AddPrefabPostInit` 追加。helper `MakeFeedableSmallLivestock` 做三件事：打 `small_livestock`／`show_spoilage` 标签、无 `eater` 时补一个空组件、用 `perishable` 把「入栏启动／落地停表」接到物品回调上。
- 生效与撤销：它**覆盖**回调而不是叠加。重复的 `perishable` 不会留下两份计时器——`AddComponent` 打告警后返回同一个组件，helper 随后重设它的腐坏时间与 `onperish`；真正被整体替换的是 `eater.oneatfn`（吃一口回满鲜度）与 `inventoryitem.onputininventoryfn`／`ondropfn` 三个单槽字段。要保留宿主原行为，就把原入栏／落地回调当参数传给 helper，并在调用后把 `oneatfn` 接回来。
- 原版依据：它只是 `MakeSmallPerishableCreature` 外层（[顺序](../../../raw/current/scripts/standardcomponents.lua#L1031-L1041)），后者依次 `SetPerishTime`／`StopPerishing`／`SetOnPerishFn` 并重设两个物品回调（[实现](../../../raw/current/scripts/standardcomponents.lua#L980-L1001)）；重复组件与单槽 setter 见 [AddComponent](../../../raw/current/scripts/entityscript.lua#L632-L646)、[inventoryitem](../../../raw/current/scripts/components/inventoryitem.lua#L293-L308)。

```lua
-- modmain.lua：给已有 inventoryitem + lootdropper 的小生物补「入栏即腐烂」，
-- 并把宿主原有的入栏／落地／进食回调接回来
AddPrefabPostInit("my_bird", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local inv = inst.components.inventoryitem
    if inv == nil or inst.components.lootdropper == nil then
        return
    end

    -- 这两个是单槽回调：先取旧值，再作为参数交给 helper 接续
    local oldput = inv.onputininventoryfn
    local olddrop = inv.ondropfn

    local eater = inst.components.eater
    local oldeat = eater ~= nil and eater.oneatfn or nil

    GLOBAL.MakeFeedableSmallLivestock(inst, GLOBAL.TUNING.BIRD_PERISH_TIME, oldput, olddrop)

    -- helper 用 SetOnEatFn 覆盖 oneatfn（吃一口回满鲜度），把旧回调接到它后面
    if eater ~= nil and oldeat ~= nil and eater.oneatfn ~= oldeat then
        local helperoneat = eater.oneatfn
        eater:SetOnEatFn(function(i, food, feeder)
            if helperoneat ~= nil then
                helperoneat(i, food, feeder)
            end
            oldeat(i, food, feeder)
        end)
    end
end)
```

- 调整与验证：`BIRD_PERISH_TIME`＝5 个游戏日，可换成自己的秒数；宿主已有 `perishable` 时其时间与 `onperish` 会被重设（日志出现重复组件告警），这是 helper 的设计而非两份计时器；`lootdropper` 没配表时饿死产物为空。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：死亡会同时掉羽毛和肉。** 六注册默认都是 `numrandomloot = 1` 的加权单抽，抽中羽毛就没有肉；金丝雀羽毛的权重 `.1` 对应的是 1/11 而不是「10%」，见 [[reference/prefabs/bird-feathers]] 的来源表。[抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L111)
- **误区：慈悲物品是鸟被打死后掉的。** 它由活鸟的 `periodicspawner` 与 `flyaway` 状态各触发一次，走 `SpawnPrefab` 直接落地，不经过 `lootdropper`；因此击杀奖励与「飞走时掉东西」是两件事。[周期](../../../raw/current/scripts/prefabs/birds.lua#L380-L385)、[起飞](../../../raw/current/scripts/stategraphs/SGbird.lua#L372-L376)
- **边界：冬季没有种子那一支。** `ChooseSeeds` 在冬季返回 nil，回落随之变成「本次不出东西」，`periodicspawner` 按基础时间的 25% 重试；道具掷骰只在「有玩家且天数 <3」时开放。[选择器](../../../raw/current/scripts/prefabs/birds.lua#L63-L103)、[失败重试](../../../raw/current/scripts/components/periodicspawner.lua#L128-L136)
- **边界：自然鸟睡着会被删除，入栏的不会。** 鸟工厂向世界 `birdspawner` 注册追踪（`persists = false`），睡着后由 `AutoRemoveTarget` 删除；`enterlimbo`／`onremove`／`death` 会先 `StopTrackingFn` 恢复原 `persists`，故进背包、笼子、Limbo 的鸟不在删除范围。[追踪](../../../raw/current/scripts/prefabs/birds.lua#L390-L397)、[删除](../../../raw/current/scripts/components/birdspawner.lua#L255-L265)
- **边界：`quagmire_pigeon` 没有战斗、可燃、可冻三件套。** 三处都包在 `TheNet:GetServerGameMode() ~= "quagmire"` 里；同一模式还关掉慈悲物品（`disable_bird_mercy_items`）。[分支](../../../raw/current/scripts/prefabs/birds.lua#L366-L372)、[模式属性](../../../raw/current/scripts/gamemodes.lua#L135)
- **边界：鸟不是锅料。** `cooking.lua` 的 `AddIngredientValues` 与 `aliases` 里没有这六个注册名（含 `_cooked` 形式），它们对烹饪结算不贡献肉／菜标签；`cookable` 只负责直接烤制。[登记表](../../../raw/current/scripts/cooking.lua#L118-L139)、[别名](../../../raw/current/scripts/cooking.lua#L178-L187)
- **误区：金丝雀随时会变毒鸟。** 需要同时满足：是 `canary`、世界有 `toadstoolspawner`、正被 `cage` 占用、气级 > 12 且随机判定通过；普通玩家手持或地面的金丝雀不吸气。[占用门禁](../../../raw/current/scripts/prefabs/birds.lua#L129-L139)
- **边界：海鹦鹉不沉但也不参与月雹后变异。** 生成器在变异分支显式排除 `puffin`，成尸链里 `puffin_build` 也直接转成淡出计时而不是变异。[排除](../../../raw/current/scripts/components/birdspawner.lua#L245)、[尸体分支](../../../raw/current/scripts/prefabs/corpses.lua#L286-L292)

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/birds.lua`（441 行）、`components/birdspawner.lua`（628 行）、`brains/birdbrain.lua`、`components/periodicspawner.lua`、`components/cookable.lua`；其余逐项核验对象见 `sources`：`SGbird` 的 `idle`／`peck`／`flyaway`、`eater` 的 `TestFood`、`trap`／`birdtrap` 的判据与 `onspring`、`birdcage` 的 `birdpoisoned` 与 `cage` 标签、`standardcomponents` 的两个 helper、`lootdropper` 的加权抽取与逐项改写、`sleeper` 的 `DefaultSleepTest`、世界预载与 `SwampPig` 布景、`quagmire.lua` 的两条鸽子配方、`cooking.lua` 的原料登记、`NAUGHTY_VALUE`、`BIRD_*` 常量、六个名称键。
- 入口反查（不是「唯一入口」）：`raw/current/scripts` 全目录检索六个注册名，生成侧只有 `birdspawner` 的 `PickBird`／预载与布景，消费侧为 `birdtrap`、`birdcage`、`catcoon`（礼物表）、`feathers`、图鉴与调试命令；未发现 `SpawnPrefab("crow")` 这类直接生成点。检索覆盖 `.lua` 全目录并检查了动态拼名（`"feather_"..name`、`name.."_build"`），未覆盖引擎侧运行期拼接。
- 未覆盖：鸟生成器的完整调度与雹事件尸体批量（见 [[reference/components/birdspawner]]）、`canary_poisoned` 状态机（见 [[reference/prefabs/canary-poisoned]]）、变异鸟两注册（见 [[reference/prefabs/mutant-birds]]）、烤制与进食的数值结算（见组件页）。
- 是否运行游戏：未运行；以上均为 `26474873` 快照的静态审阅，概率、时序与容器接管未在游戏内复现；27519578 引用迁移沿用（ALL）。

## 相关链接

- 共享主章节：[[reference/prefabs/traps]]（S3 捕捉两判据）、[[reference/components/lootdropper#关键接口]]（S4 掉落口径）
- 同组与相邻页：[[reference/prefabs/mutant-birds]]、[[reference/prefabs/bird-feathers]]、[[reference/prefabs/smallmeat]]、[[reference/prefabs/bird-egg]]、[[reference/prefabs/canary-poisoned]]、[[reference/prefabs/ashes-and-charcoal]]、[[reference/prefabs/halloweencandy]]、[[index/reference/prefabs/moon-island-index]]
- 组件：[[reference/components/birdspawner]]、[[reference/components/birdattractor]]、[[reference/components/eater]]、[[reference/components/cookable]]、[[reference/components/periodicspawner]]、[[reference/components/sleeper]]、[[reference/components/occupier]]、[[reference/components/halloweenmoonmutable]]、[[reference/components/halloweenpotionmoon]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/animal-food-index|动物与食物索引]]
