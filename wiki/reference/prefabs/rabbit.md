---
title: "兔子（rabbit）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "单个注册的四季小猎物：从兔洞按白天刷出，逃跑与回家都看「有没有家」，吃地面上的蔬菜类诱饵；一个 prefab 承载普通兔、冬兔与兔人化（beardling）三种外观与掉落——玩家理智过低或兔子被强制噩梦化时，掉落从固定 1 个小块肉变成加权单抽的胡须／怪物肉／梦魇燃料，烤制产物则看**烹饪者**理智（或兔子自身的强制噩梦状态）变成烤怪物肉，陷阱则用 settrapdata 保存兔人化的剩余时间。"
aliases: ["rabbit", "兔子", "Rabbit", "兔人化兔子", "兔妖", "冬兔", "SGrabbit"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbit.lua", "prefabs/rabbithole.lua", "brains/rabbitbrain.lua", "components/trap.lua", "components/lootdropper.lua", "components/eater.lua", "components/cookable.lua", "components/sanityaura.lua", "components/spawner.lua", "components/corruption.lua", "prefabs/shadow_trap.lua", "prefabs/king_cane.lua", "componentactions.lua", "components/rabbitkingmanager.lua", "constants.lua", "recipes.lua", "cooking.lua", "map/customize.lua", "map/forest_map.lua", "map/rooms/forest/terrain_grass.lua", "map/rooms/forest/terrain_savanna.lua", "map/rooms/cave/rabbits.lua", "worldsettings_overrides.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po", "actions.lua", "components/cooker.lua", "components/health.lua", "components/inventoryitem.lua", "prefabs/hats.lua", "prefabs/meats.lua", "stategraphs/SGrabbit.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔子（rabbit）

## 快速判断

- 职责与适用：`prefabs/rabbit.lua` 只有 `rabbit` 一个注册，但一个 prefab 承载三种外观与两套掉落：普通兔、冬季换 build 的冬兔，以及「兔人化」的 `beard_monster` 外观（玩家理智过低时的视觉与掉落变体、或被暗影陷阱／国王魔杖强制变的形态）。[注册](../../../raw/current/scripts/prefabs/rabbit.lua#L452)、[三套 build 切换](../../../raw/current/scripts/prefabs/rabbit.lua#L118-L140)
- 优先使用：查「它为什么掉怪物肉」→ [掉落：三套表](#掉落三套表)；查「怎么抓、抓回来是什么」→ [捕捉与存栏](#捕捉与存栏)；查「兔洞怎么开合、怎么挖」→ [生成：兔洞](#生成兔洞)；陷阱判据看 [[reference/prefabs/traps]]（S3）、掉落口径看 [[reference/components/lootdropper#关键接口]]（S4）。
- 重要副作用：`lootdropper` 的表由 `SetLootSetupFn` 在**每次生成掉落前**重算，依据是 `causeofdeath`（击杀者或其领袖的理智）；兔人化形态的掉落是「胡须 .5／怪物肉 1／梦魇燃料 1 抽一件」，强制噩梦形态则必掉 1 个梦魇燃料、再 50% 追加一件。烤制产物看**烹饪者**理智（`COOK` 把执行者当 `chef` 传进产物函数）或兔子自身的强制噩梦状态，才会变成 `cookedmonstermeat`。[掉落设定](../../../raw/current/scripts/prefabs/rabbit.lua#L90-L116)、[重算入点](../../../raw/current/scripts/components/lootdropper.lua#L186-L191)
- 修改边界：本页不写兔人（`bunnyman`）、兔王（[[reference/prefabs/rabbitking]]）与兔洞的交易／幸运兔王逻辑；不写兔人化的世界事件消费者（暗影陷阱与国王魔杖只列到「推什么事件」）；不把兔子当锅料——`cooking.lua` 里没有它的登记。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rabbit` | `fn()`：实体 → Transform／AnimState／SoundEmitter／DynamicShadow／Network → `MakeCharacterPhysics` → bank `rabbit`／build `rabbit_build`／播 `idle` → 标签 → 「疯狂」客户端 build／图标覆盖 → `MakeFeedableSmallLivestockPristine` → `SetPristine` 端分界。主模拟：`locomotor`（`RABBIT_RUN_SPEED`）→ `drownable` → `SGrabbit` → `rabbitbrain` → `eater`（`VEGGIE`）→ `inventoryitem` → `sanityaura` → `cookable` → `knownlocations`／`timer` → `health` → `lootdropper`（先 `SetLootSetupFn` 再立刻调一次建表）→ 非 Gorge 模式补 `combat`／可燃／可冻 → `inspectable`／`sleeper`／`tradable` → `BecomeRabbit` → `MakeHauntablePanic` → 事件与鲜度 helper → `settrapdata`／`restoredatafromtrap` → 存读与醒来钩子 | 唯一注册；Gorge 模式改走 `event_server_data("quagmire", "prefabs/rabbit").master_postinit`，没有战斗与可燃。[工厂](../../../raw/current/scripts/prefabs/rabbit.lua#L329-L450)、[Gorge 分支](../../../raw/current/scripts/prefabs/rabbit.lua#L412-L420) |

- **标签**：`animal`、`prey`、`rabbit`、`smallcreature`、`canbetrapped`、`cattoy`、`catfood`、`stunnedbybomb`、`nightmarecorruptable`、`cookable`（`inventoryitem.trappable` 没有改，保持默认 true）。[标签段](../../../raw/current/scripts/prefabs/rabbit.lua#L347-L358)、[trappable 默认](../../../raw/current/scripts/components/inventoryitem.lua#L74)
- **名称核验**：`STRINGS.NAMES.RABBIT`＝**兔子**（`Rabbit`）；三种外观都走同一个名称键——RABBIT 只有一条 msgid，工厂没有 `SetPrefabName`，也没有按 build／形态改名的 `displaynamefn`。[RABBIT](../../../raw/current/scripts/languages/chinese_s.po#L351205-L351207)
- **数值**：生命 `RABBIT_HEALTH`＝25、跑速 `RABBIT_RUN_SPEED`＝5、入栏鲜度 `RABBIT_PERISH_TIME`＝5 个游戏日；兔人化理智阈值 `BEARDLING_SANITY`＝0.4、戴「暗影优雅」加成时 `DAPPER_BEARDLING_SANITY`＝0.3。[生命与速度](../../../raw/current/scripts/tuning.lua#L1483)、[鲜度](../../../raw/current/scripts/tuning.lua#L1822)、[理智阈值](../../../raw/current/scripts/tuning.lua#L2359-L2360)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`lootdropper` | `SetLootSetupFn(LootSetupFunction)`：每次 `GenerateLoot` 前按「强制噩梦／击杀者疯狂／普通」重设表；构建时也先调一次 | 服务端 | [[reference/components/lootdropper#关键接口]]；[接线](../../../raw/current/scripts/prefabs/rabbit.lua#L408-L410)、[重算](../../../raw/current/scripts/components/lootdropper.lua#L186-L191) |
| 组件：`eater` | 只吃 `FOODTYPE.VEGGIE`；地面诱饵要同时带 `bait`、未种植、在可通行点、与兔子同一平台 | 服务端 | [[reference/components/eater#关键接口]]；[食性](../../../raw/current/scripts/prefabs/rabbit.lua#L383-L384)、[进食动作](../../../raw/current/scripts/brains/rabbitbrain.lua#L34-L50) |
| 组件：`cookable` | 产物是**函数**：强制噩梦或**烹饪者**疯狂 → `cookedmonstermeat`，否则 `cookedsmallmeat` | 主模拟；`chef` 由 `COOK` 的执行者传入 | [[reference/components/cookable#关键接口]]；[产物函数](../../../raw/current/scripts/prefabs/rabbit.lua#L275-L281) |
| 组件：`sanityaura` | `aurafn`：强制噩梦形态或观察者疯狂时给 -`SANITYAURA_MED`，否则 0 | 服务端计算、客户端读取 | [[reference/components/sanityaura]]；[接线](../../../raw/current/scripts/prefabs/rabbit.lua#L271-L273)、[挂载](../../../raw/current/scripts/prefabs/rabbit.lua#L393-L394) |
| 组件：`inventoryitem` | `canbepickedup = false`＋`canbepickedupalive = true`＋下沉＋`grabbableoverridetag = "rabbitdisguise"`（洞穴花环佩戴者满足该覆盖标签） | 主模拟 | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/rabbit.lua#L386-L391)、[标签来源](../../../raw/current/scripts/prefabs/hats.lua#L5269-L5278) |
| 组件：`trap`（对手侧） | `canbetrapped`＋默认 `trappable` → 被捕获成活兔物品；`settrapdata` 保存兔人化剩余时间 | 服务端 | [[reference/prefabs/traps]]（S3）；[门禁](../../../raw/current/scripts/components/trap.lua#L184-L201)、[留存](../../../raw/current/scripts/components/trap.lua#L282-L292) |
| 组件：`homeseeker`（运行时才加） | 不是本工厂挂的：兔洞的 `spawner:TakeOwnership` 给子体补 `homeseeker` 并 `SetHome`，`ReleaseChild` 会移除；没家的兔子永远收不到「回家」 | 服务端 | [[reference/components/spawner]]；[补挂](../../../raw/current/scripts/components/spawner.lua#L201-L209)、[移除](../../../raw/current/scripts/components/spawner.lua#L306-L312) |
| SG／Brain：`SGrabbit`／`rabbitbrain` | 逃跑（对 `scarytoprey` 分 3／6 与 5／10 两档）、`gohome`、夜晚与春季回家、吃地面蔬菜诱饵、游荡 | 服务端决策、客户端表现 | [Brain](../../../raw/current/scripts/brains/rabbitbrain.lua#L52-L70) |
| 事件：`ms_forcenightmarestate` | 带 `duration` 就 `DoShadowFx` 并 `BecomeBeardling`；来源是暗影陷阱（`SHADOW_TRAP_NIGHTMARE_TIME`＋随机）与国王魔杖的 `CORRUPTNIGHTMARE`（`duration = 99999`） | 服务端 | [监听](../../../raw/current/scripts/prefabs/rabbit.lua#L435-L437)、[暗影陷阱](../../../raw/current/scripts/prefabs/shadow_trap.lua#L162-L167)、[腐化条目](../../../raw/current/scripts/components/corruption.lua#L136-L143)、[动作门禁](../../../raw/current/scripts/componentactions.lua#L2319-L2325) |
| 组件：`rabbitkingmanager`（世界） | 玩家击杀带 `rabbit`／`manrabbit` 标签的受害者时按 `NAUGHTY_VALUE` 累加孽值（兔子＝1），可能召出兔王 | 仅玩家击杀 | [[reference/components/rabbitkingmanager]]；[判定](../../../raw/current/scripts/components/rabbitkingmanager.lua#L442-L453)、[常量](../../../raw/current/scripts/constants.lua#L2287) |
| 关联 Prefab：`rabbithole` | 出生点与「家」；白天开刷、春季塌陷、挖开时如果占用就掉 1 只兔子 | 见[生成：兔洞](#生成兔洞) | [兔洞](../../../raw/current/scripts/prefabs/rabbithole.lua#L24-L29)、[spawner](../../../raw/current/scripts/prefabs/rabbithole.lua#L263-L268) |

## 关键流程

### 生成：兔洞

兔洞的布点、塌陷和出巢门禁另见 [[reference/prefabs/ground-burrows#兔洞|兔洞]]。

- 兔子本体不自己刷，靠 `rabbithole` 的 `spawner`：洞口在白天且非春季时排 `math.random(60, 180)` 秒的延迟生成，天黑或春季把队列停掉（`stopspawning` 用 60–120 秒的空档）；被占用时按 `RABBIT_RESPAWN_TIME` 配权重刷。[刷怪开合](../../../raw/current/scripts/prefabs/rabbithole.lua#L31-L65)、[配置](../../../raw/current/scripts/prefabs/rabbithole.lua#L263-L268)、[常量](../../../raw/current/scripts/tuning.lua#L1820-L1821)
- 春季（或春季下雨后）洞口进入 `springmode`：切 `idle_flooded` 外观、`iscollapsed` 网络位为真，停止刷兔子；换季后再用 `MIN/MAX_RABBIT_HOLE_TRANSITION_TIME`（半天到两天）随机延迟切回普通模式。[开合](../../../raw/current/scripts/prefabs/rabbithole.lua#L67-L95)、[过渡常量](../../../raw/current/scripts/tuning.lua#L1824-L1825)
- 挖洞：`DIG` 一次完成。若洞里还占用，先 `SpawnLootPrefab("rabbit")` 掉一只兔子，再删洞——所以挖到的是「活兔物品」，不是掉落表产物。[挖洞](../../../raw/current/scripts/prefabs/rabbithole.lua#L24-L29)
- 世界布点：`rabbits` 世界设置只声明 `world = {"forest"}`；房间侧以 `rabbithole` 计数出现（草地／噪声地的 `smallmammal` 小包、稀树草原的权重、噩梦区静态布局里的固定点位）。洞穴里的 `map/rooms/cave/rabbits.lua` 放的是 `rabbithouse`（兔人房），不是 `rabbithole`——所以「洞穴也有兔子」在本快照不成立。[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1959-L1983)、[customize](../../../raw/current/scripts/map/customize.lua#L332)、[草地小包](../../../raw/current/scripts/map/rooms/forest/terrain_grass.lua#L16)、[稀树草原](../../../raw/current/scripts/map/rooms/forest/terrain_savanna.lua#L28)、[洞穴兔房](../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L14-L31)
- 世界设置 `rabbits`：never → `RABBIT_ENABLED = false`（不再补刷），其余档只改 `RABBIT_RESPAWN_TIME`（6／4／2／1 个游戏日×野生动物重生修正）。[设置表](../../../raw/current/scripts/worldsettings_overrides.lua#L1959-L1983)

### 行为：逃跑、回家与进食

- Brain 优先级：恐慌 → 电栏恐慌 → 两档逃跑（3／6 与 5／10，猎手条件含 `scarytoprey`，排除 `rabbitdisguise` 佩戴者）→ `gohome` → 夜晚回家 → 春季回家 → 吃地面诱饵 → 游荡。[行为表](../../../raw/current/scripts/brains/rabbitbrain.lua#L52-L70)、[猎手参数](../../../raw/current/scripts/brains/rabbitbrain.lua#L52-L56)
- 「回家」需要 `homeseeker.home` 有效且不在 `trapped` 状态：`GoHomeAction` 里的四个条件缺一不可。[回家条件](../../../raw/current/scripts/brains/rabbitbrain.lua#L20-L27)
- 白天之后的状态切换是**外观**不是新 prefab：冬夏切换用 `DoTaskInTime(math.random() * .5, ...)` 延迟改 build＋图标，冬季切 `rabbit_winter_build`；强制噩梦形态的兔子不参与季节切换。[季节切换](../../../raw/current/scripts/prefabs/rabbit.lua#L206-L237)
- 被攻击时只通报同族：30 格内带 `rabbit` 标签的前 5 只被推 `gohome`；强制噩梦形态被「假 attacked 事件」触发变身时会忽略这条通知。[通报](../../../raw/current/scripts/prefabs/rabbit.lua#L296-L311)

### 掉落：三套表

| 形态／条件 | 掉落接线 | 实际结果 |
|---|---|---|
| 普通 | `SetLoot({"smallmeat"})` | 固定 1 个小块肉（`SetLoot` 会清空随机表与概率表，所以无从加权）[普通表](../../../raw/current/scripts/prefabs/rabbit.lua#L90-L94) |
| 击杀者（或其领袖）处于疯狂模式——**不读兔子当前外观** | `SetLoot(nil)` 后 `AddRandomLoot("beardhair", .5)`／`("monstermeat", 1)`／`("nightmarefuel", 1)`，`numrandomloot = 1` | 抽 1 件，权重和 2.5：胡须 20%、怪物肉 40%、梦魇燃料 40%；玩家看到的 `beard_monster` 外观只是客户端 build 覆盖，不是判据。[疯狂表](../../../raw/current/scripts/prefabs/rabbit.lua#L96-L104)、[客户端覆盖](../../../raw/current/scripts/prefabs/rabbit.lua#L360-L364) |
| 强制噩梦形态（暗影陷阱／国王魔杖） | `SetLoot({"nightmarefuel"})` 必掉 1 个；再用幸运修正掷 0.5，命中才追加「胡须 .5／怪物肉 1」的单抽 | 必得 1 梦魇燃料；50% 再得 1 件（命中后按 1:2 出胡须或怪物肉）[强制表](../../../raw/current/scripts/prefabs/rabbit.lua#L106-L116) |
| 触发判定 | `LootSetupFunction` 先看自身计时器 `forcenightmare`，再看 `causeofdeath`（有领袖则取领袖）的理智是否进入疯狂模式且百分比 ≤ 阈值 | 「疯狂」按击杀瞬间的理智判定，击杀后理智回升不会改回表[判定](../../../raw/current/scripts/prefabs/rabbit.lua#L283-L292)、[阈值](../../../raw/current/scripts/prefabs/rabbit.lua#L81-L84) |

- **S4 口径**：三套表里只有「随机表」有加权，权重和不等于 1 时按归一化概率理解；普通与强制形态的主件走 `SetLoot`／`1.0` 的确定性路径。燃烧死亡只在真正调用 `DropLoot` 时逐项改写：`smallmeat` → `cookedsmallmeat`、`monstermeat` → `cookedmonstermeat`，而 `beardhair`／`nightmarefuel` 没有熟制替代才退成 `ash`；受控燃烧排在熟制检查之后，保留原物。[加权抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L111)、[逐项顺序](../../../raw/current/scripts/components/lootdropper.lua#L428-L439)、[熟制注册](../../../raw/current/scripts/prefabs/meats.lua#L906-L910)、[改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- 入栏饿死时同样跑 `GenerateLoot()`，所以饿死的兔人化兔子也按当时的表产出。[helper](../../../raw/current/scripts/standardcomponents.lua#L937-L971)

### 烤制、光环与「看上去变了但没变」

- 烤制：`cookable.product = GetCookProductFn`——**烹饪者**疯狂或兔子处于强制噩梦形态时烤出 `cookedmonstermeat`，否则 `cookedsmallmeat`；`chef` 是 `COOK` 的执行者（[COOK](../../../raw/current/scripts/actions.lua#L2034)、[CookItem](../../../raw/current/scripts/components/cooker.lua#L25-L28)、[产物函数](../../../raw/current/scripts/components/cookable.lua#L18-L27)）。烤制音效用同一判定；被击杀／被烧的音效另由 `getmurdersound`／`getincineratesound` 按 doer 判断。[产物](../../../raw/current/scripts/prefabs/rabbit.lua#L275-L281)
- 精神光环：只有「强制噩梦形态」或「观察者自己在疯狂」时才是 -`SANITYAURA_MED`；普通兔子不扣理智。[光环](../../../raw/current/scripts/prefabs/rabbit.lua#L271-L273)
- 客户端表现：理智低（`insane`）的玩家看到的 build 被 `SetClientsideBuildOverride` 换成 `beard_monster`，背包图标也被换；这层是纯客户端外观，物品数据仍是同一 prefab。[客户端覆盖](../../../raw/current/scripts/prefabs/rabbit.lua#L360-L364)
- 兔人化真身：`BecomeBeardling` 改 build、图标、音效，并启动 `forcenightmare` 计时器（传 nil 表示读档恢复，不做存活检查）；计时器到期后按季节恢复成普通／冬兔，并撤掉三个事件监听。[变身](../../../raw/current/scripts/prefabs/rabbit.lua#L170-L197)、[恢复](../../../raw/current/scripts/prefabs/rabbit.lua#L150-L168)

### 捕捉与存栏

- `canbetrapped` 且 `inventoryitem.trappable` 保持默认 true → 陷阱弹起后记录「`rabbit` 这个物品本身」，兔子被 `Remove`；S3 的通用门禁、耐久与检取结算见 [[reference/prefabs/traps]]。[留存](../../../raw/current/scripts/components/trap.lua#L282-L292)
- 兔人化状态跨陷阱保留：`settrapdata` 读出 `forcenightmare` 剩余时间，`restoredatafromtrap` 用 `BecomeBeardling(inst, 剩余)` 重建形态（这条协议的通用写法见 [[reference/prefabs/mutant-birds#典型接入]]）。[读与写](../../../raw/current/scripts/prefabs/rabbit.lua#L258-L269)、[回填](../../../raw/current/scripts/components/trap.lua#L363-L377)
- 入栏：按 5 天鲜度计时，落地停表并切 `stunned`；兔人化计时另由 `enterlimbo`／`exitlimbo` 暂停与恢复，进背包不会让变身倒计时继续走。[鲜度](../../../raw/current/scripts/prefabs/rabbit.lua#L439)、[暂停恢复](../../../raw/current/scripts/prefabs/rabbit.lua#L142-L148)

### 与兔人、兔王的边界

- 兔人（`bunnyman`）是独立 prefab（洞穴兔房刷），兔子不会被它「转化」；两者只在世界事件层面共享 `ms_forcenightmarestate` 与孽值统计（`rabbitkingmanager` 同时统计 `rabbit` 与 `manrabbit`）。[孽值判定](../../../raw/current/scripts/components/rabbitkingmanager.lua#L442-L453)
- 击杀兔子计孽值 1，可能触发兔王出场；阈值、形态与幸运兔王入口全归 [[reference/prefabs/rabbitking]]，本页不重复。[常量](../../../raw/current/scripts/constants.lua#L2287)

## 典型接入

### 让自定义生物的掉落在死亡时按「谁杀的」重算

- 前提与选择：目标已有 `lootdropper`，并且**死亡路径真的会调用 `GenerateLoot`／`DropLoot`**（`SG` 的 death 里 `DropDeathLoot`、物品栏里的 `MURDER`、陷阱饥饿等）。原版兔子把表写进 `SetLootSetupFn`：`GenerateLoot` 每次都先跑这个钩子，所以它适合「依赖击杀者」的分支。击杀者字段要按宿主来源取——兔子在自己的 `SG` 死亡里写实体字段 `inst.causeofdeath`（[SGrabbit](../../../raw/current/scripts/stategraphs/SGrabbit.lua#L210-L219)），通用 `health` 只写组件字段 `health.causeofdeath`（[health](../../../raw/current/scripts/components/health.lua#L584-L591)），`MURDER` 也会补写实体字段（[actions](../../../raw/current/scripts/actions.lua#L3186-L3197)）。
- 生效与撤销：钩子在服务端 `GenerateLoot`（死亡、入栏饿死、被陷阱记录）时执行，每次都会重设，写钩子时要把默认表也写进去，否则上一次的分支会残留。`_fixedloot` 为真时原版兔子会跳过所有分支，可用来让「固定掉落」优先。
- 原版依据：`LootSetupFunction` 只读 `causeofdeath`（含 follower 领袖）与自身计时器（[原版钩子](../../../raw/current/scripts/prefabs/rabbit.lua#L283-L292)），`GenerateLoot` 先跑钩子再抽表（[调用时机](../../../raw/current/scripts/components/lootdropper.lua#L186-L191)）。

```lua
-- modmain.lua：按「谁杀的」重算表；击杀者先读实体字段，再退到 health 的字段
AddPrefabPostInit("my_creature", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local lootdropper = inst.components.lootdropper
    if lootdropper == nil then
        return
    end

    lootdropper:SetLootSetupFn(function(dropper)
        local victim = dropper.inst
        local killer = victim.causeofdeath
            or (victim.components.health ~= nil and victim.components.health.causeofdeath)
            or nil

        -- 随从击杀时把账算在领袖头上（与原版兔子同口径）
        if killer ~= nil and killer.components.follower ~= nil then
            killer = killer.components.follower:GetLeader() or killer
        end

        dropper:SetLoot({ "smallmeat" })
        if killer ~= nil and killer:HasTag("player") then
            dropper:AddChanceLoot("goldnugget", 0.5)
        end
    end)
end)
```

- 调整与验证：`SetLoot` 会清掉随机表与 `numrandomloot`，所以「默认 + 附加」时先 `SetLoot` 再 `AddChanceLoot`。`AddChanceLoot` 的 0.5 是**基础概率**，结算时经 `GetChance` 按幸运修正（幸运来源是 `health.causeofdeath` 或 `workable.lastworker`），实际概率可能高于或低于 50%（[GetChance](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L202-L210)）。击杀者字段可能为 nil（饿死、陷阱记录），要分支兜底；示例只改表、不接死亡掉落，宿主没有 `DropDeathLoot` 这类调用时钩子不会被执行。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：兔子的掉落固定是小块肉。** 表在死亡时按击杀者理智重算；兔人化且击杀者疯狂时是「胡须／怪物肉／梦魇燃料」的单抽，强制噩梦形态则是必掉梦魇燃料加 50% 追加。[判定](../../../raw/current/scripts/prefabs/rabbit.lua#L283-L292)
- **误区：兔人化就是「低理智的视觉效果」。** 视觉上的 `beard_monster` build 是客户端覆盖，真正的兔人化要 `BecomeBeardling` 起 `forcenightmare` 计时器（暗影陷阱／国王魔杖）。三项判定都不是「仅计时器」：掉落表在「强制噩梦 → 强制表」与「击杀者／领袖疯狂 → 兔人化表」两个分支各自改；光环与烤制产物写作 `IsForcedNightmare(inst) or IsCrazyGuy(观察者／厨师)`，所以一只从未被强制噩梦化的普通兔子，被疯狂玩家击杀时走兔人化掉落表、被疯狂玩家烹饪时产物变烤怪物肉、被疯狂玩家观察时带负理智光环——三项各自按对应判定成立。[计时器](../../../raw/current/scripts/prefabs/rabbit.lua#L86-L88)、[光环](../../../raw/current/scripts/prefabs/rabbit.lua#L271-L273)、[烤制](../../../raw/current/scripts/prefabs/rabbit.lua#L275-L281)、[掉落](../../../raw/current/scripts/prefabs/rabbit.lua#L283-L292)
- **边界：兔子有 `cookable` 但不是锅料。** `cooking.lua` 的 `AddIngredientValues` 与 `aliases` 里没有 `rabbit`（也没有 `rabbit_cooked`），所以它对锅子结算没有肉类贡献；只有 `cookable` 的直接烤制生效。反例（有登记但没有 `cookable` 的路径）见 [[reference/prefabs/mole]]。[锅料表](../../../raw/current/scripts/cooking.lua#L118-L139)、[别名表](../../../raw/current/scripts/cooking.lua#L178-L183)
- **边界：没家的兔子不会回家。** `homeseeker` 由兔洞 `spawner:TakeOwnership` 补上；模组直接 `SpawnPrefab("rabbit")` 出来的个体没有家，Brain 的回家分支全部失效，只会逃跑与游荡。[补挂](../../../raw/current/scripts/components/spawner.lua#L201-L209)
- **边界：洞穴里的「兔子」是兔人房。** 洞穴房间 `map/rooms/cave/rabbits.lua` 放 `rabbithouse`（兔人房），不是 `rabbithole`；把兔子当洞穴生物会误判它的家与刷新条件。[洞穴兔房](../../../raw/current/scripts/map/rooms/cave/rabbits.lua#L14-L31)
- **边界：春季兔洞塌陷不是装饰。** 塌陷由 `iscollapsed` 网络位与 `spawner:SetQueueSpawning(true, …)` 一起实现，洞不刷兔子；挖开塌陷洞仍按占用状态决定是否掉兔子。[开合](../../../raw/current/scripts/prefabs/rabbithole.lua#L46-L95)
- **边界：两档逃跑用不同半径。** 一档是 3／6（贴近就跑），一档是 5／10（看见就跑，且要求目标不是 `INLIMBO`／`NOCLICK`／`rabbitdisguise`）；把兔子面具当成「完全安全」会忽略前一档仍会被非恐慌条件触发。[猎手参数](../../../raw/current/scripts/brains/rabbitbrain.lua#L52-L60)
- **待核验：兔洞交易（胡萝卜换兔王进度）与幸运兔王入口**归兔王页；本页只确认挖洞掉兔子与孽值统计，未核验 `trader` 段的完整条件。

## 验证记录

- 2026-11-21，Steam build 26474873。定向核对兔洞的出巢与塌陷接线，补兔洞主体导航。

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/rabbit.lua`（452 行）、`prefabs/rabbithole.lua`（301 行）、`brains/rabbitbrain.lua`（70 行）；按需核验 `components/trap.lua` 的留存与 `settrapdata` 协议、`components/lootdropper.lua` 的 `lootsetupfn` 调用点与加权抽取、烧毁改写，`components/eater.lua` 的 `SetDiet`／`TestFood`、`components/cookable.lua` 的产物函数分支、`components/spawner.lua` 的 `homeseeker` 补挂与移除、`components/corruption.lua`／`prefabs/shadow_trap.lua`／`componentactions.lua` 的 `ms_forcenightmarestate` 两条来源、`components/rabbitkingmanager.lua` 的孽值统计、`prefabs/hats.lua` 的 `rabbitdisguise`、`cooking.lua` 的原料登记、`map/customize.lua`／森林与洞穴房间的布点、`worldsettings_overrides.lua` 的 `rabbits_setting`、`tuning.lua` 的 `RABBIT_*`／`BEARDLING_SANITY`、`languages/chinese_s.po` 的 `RABBIT` 键。
- 否定断言的检索范围：锅料（`cooking.lua` 全文的 `AddIngredientValues`／`aliases` 逐条查 `rabbit`）、洞穴兔子（`map/rooms/cave/rabbits.lua` 全文与 `map/customize.lua` 的 `world` 字段）、兔人化外观是否换本体 prefab（`prefabs/rabbit.lua` 全文只有 build／图标／音效与客户端 build 覆盖，**没有把本体换成别的 prefab**；文件内 `SpawnPrefab` 只有 `DoShadowFx` 的 `statue_transition_2` 与 `shadow_despawn` 两个变身特效，见 [L52-L58](../../../raw/current/scripts/prefabs/rabbit.lua#L52-L58)）。未覆盖引擎侧运行期拼名。
- 未覆盖：兔王线与兔洞交易、`SGrabbit` 的完整状态表、`cattoy`／`catfood` 的猫浣熊消费细节、`bunnyman` 本体。
- 是否运行游戏：未运行；理智阈值判定、兔人化计时与陷阱回填均未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 共享主章节：[[reference/prefabs/traps]]（S3 捕捉两判据）、[[reference/components/lootdropper#关键接口]]（S4 掉落口径）
- 同族与相邻页：[[reference/prefabs/rabbitking]]（兔王族四注册）、[[reference/prefabs/mole]]、[[reference/prefabs/birds]]、[[reference/prefabs/smallmeat]]、[[reference/prefabs/halloweencandy]]（只有 VEGGIE 糖能当地面诱饵）、[[reference/prefabs/ashes-and-charcoal]]
- 组件：[[reference/components/eater]]、[[reference/components/cookable]]、[[reference/components/inventoryitem]]、[[reference/components/spawner]]、[[reference/components/sanityaura]]、[[reference/components/rabbitkingmanager]]、[[reference/components/trap]]
- 伙伴／随从口径：[[reference/prefabs/beef-bell]]（S1 主章节）
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/animal-food-index|动物与食物索引]]
