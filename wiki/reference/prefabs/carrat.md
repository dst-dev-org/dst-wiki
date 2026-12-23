---
title: "胡萝卜鼠与月化萝卜丛（carrat、carrat_planted）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "carrat.lua 的两个注册：活体胡萝卜鼠（25 血、见人就逃、只吃落地 bait 食物、出土超过 120 秒后的下一次 idle 检查才埋回）与伪装成胡萝卜的 carrat_planted（采摘／挖出／点燃才放出活鼠）；含月化入口分别产出 carrat 还是 carrat_planted（含在叠物品只消耗一件、容器可能拒收）、月岛布景、陷阱捕获的属性存档、以及直接烤制而非锅料的食物口径。"
aliases: ["carrat", "carrat_planted", "胡萝卜鼠", "胡萝卜鼠植株", "月化胡萝卜", "胡萝卜"]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carrat.lua", "prefabs/yotc_carratshrine.lua", "prefabs/carrot.lua", "prefabs/veggies.lua", "prefabs/plant_normal.lua", "prefabs/campfire.lua", "prefabs/firepit.lua", "components/quaker.lua", "components/halloweenmoonmutable.lua", "components/halloweenpotionmoon.lua", "components/cookable.lua", "components/cooker.lua", "components/container.lua", "components/inventory.lua", "components/stackable.lua", "components/lootdropper.lua", "components/trap.lua", "components/perishable.lua", "standardcomponents.lua", "brains/carratbrain.lua", "stategraphs/SGcarrat.lua", "prefabs/corpses_defs.lua", "map/forest_map.lua", "map/rooms/forest/terrain_moonisland.lua", "map/static_layouts/retrofit_moonisland_large.lua", "recipes.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 胡萝卜鼠与月化萝卜丛（carrat、carrat_planted）

## 快速判断

- 职责与适用：`carrat.lua` 出两个注册——活体生物 `carrat`（玩家点不起来的活物，可靠陷阱装进背包、可烤）与只在世界布景／月化里出现的 `carrat_planted`（外形与显名都是胡萝卜，被采／挖／烧才生成活鼠）。[注册](../../../raw/current/scripts/prefabs/carrat.lua#L941-L942)
- 优先使用：要判断「月亮精华液会得到什么」看[三条月化入口](#生成入口四条)；要按捕获后还原数据看[捕捉](#捕捉与陷阱属性存档)；要改产物看 `cookable.product` 与共享掉落表。
- 重要副作用：活鼠出土超过 120 秒后，要到**下一次适用的 `idle` 超时检查**才埋回（`idle` 自身每 1–2 秒重入一次，其它状态不会在 120 秒时被打断；活动侧的皮弗娄牛鼠除外），埋回时会**移除** `lootdropper`／`combat`／`cookable`／`locomotor`，所以埋回状态下打它不掉落、也烤不了。[出土循环](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L93-L119)、[埋回时移除的组件](../../../raw/current/scripts/prefabs/carrat.lua#L204-L273)
- 修改边界：赛事（`yotc_carrat_*`、`carrat_ghostracer`）与月化宠物 `wormwood_carrat` 是别的注册，本页只写与本页两注册的关系边界；掉落换算与烧焦分支归 [[reference/components/lootdropper]]，陷阱两判据归 [[reference/prefabs/traps]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carrat` | `fn()`：六向 transform、`carrat_build`、初始动画 `planted`；pristine 段加 `animal`／`canbetrapped`／`catfood`／`cattoy`／`prey`／`smallcreature`／`stunnedbybomb`／`lunar_aligned`／`plantcreature`／`cookable`（与 `MakeFeedableSmallLivestockPristine` 给的 `small_livestock`、`show_spoilage`）；`SetPristine` → 端分界 → `inventoryitem`（`canbepickedup=false`、`canbepickedupalive=true`、下沉）、`locomotor`、`SGcarrat`（初始状态 `emerge_fast`）、`carratbrain`、`eater`（`FOODGROUP.OMNI`＋`SetStrongStomach`）、`cookable`（`plantmeat_cooked`）、`homeseeker`、`health`（25）、`lootdropper`（`SetChanceLootTable("carrat")`）、`combat`、自定义 `burnable`（`6 × PLANTMOB_BURNTIME_MULT`、`canlight=false`、`PLANTMOB_FIRE_DAMAGE_SCALE`）、`propagator`、`freezable`、`inspectable`、`sleeper`、`tradable`、`MakeHauntablePanic`、`MakeFeedableSmallLivestock(2400 秒)` | 胡萝卜鼠／Carrat；活体但玩家**不能直接点地拾取**：`canbepickedup=false`，而 `canbepickedupalive` 只在执行者不是玩家时才放行（[拾取判定](../../../raw/current/scripts/actions.lua#L894-L901)）；也不能生吃（没有 `edible`）；`inst.GoToSubmerged`／`GoToEmerged`／`settrapdata`／`restoredatafromtrap` 都挂在这个实例上。[工厂](../../../raw/current/scripts/prefabs/carrat.lua#L663-L819) |
| `carrat_planted` | `planted_fn()`：`carrat` bank／`carrat_build`、动画 `planted`、`SetPristine` → 端分界 → `inspectable`（`nameoverride="CARROT_PLANTED"`）、`pickable`（`remove_when_picked=true`）、`MakeSmallBurnable`、`MakeSmallPropagator`、`hauntable`、`workable`（`ACTIONS.DIG`、1 次）、每 30 秒播放 `planted_ruffle` 的周期任务；只保存颜色 | 「胡萝卜」；没有 `health`／`lootdropper`／`inventoryitem`，本体不是可拾取物，三条交互路径都 `SpawnPrefab("carrat")` 后自删。[工厂](../../../raw/current/scripts/prefabs/carrat.lua#L884-L939) |

`carrat_planted` 的三条放出路径（都是「在原位置生成 `carrat`，再删除自己」）：

| 触发 | 生成后处理 | 证据 |
|---|---|---|
| 采摘（`pickable.onpickedfn`） | 生成活鼠并继承颜色；活鼠按 `emerge_fast` 出土 | [采摘](../../../raw/current/scripts/prefabs/carrat.lua#L849-L856) |
| 点燃（`burnable.onignite`） | 生成活鼠并立即 `Ignite`，原植株下一帧 `Remove` | [点燃](../../../raw/current/scripts/prefabs/carrat.lua#L858-L870) |
| 挖掘（`workable` 的 `DIG` 完成回调） | 生成活鼠并 `sg:GoToState("dug_up")`，原植株删除 | [挖出](../../../raw/current/scripts/prefabs/carrat.lua#L872-L882) |

### 名称核验

`STRINGS.NAMES.CARRAT`＝胡萝卜鼠（Carrat）、`STRINGS.NAMES.CARRAT_PLANTED`＝胡萝卜（Carrot，msgid 与胡萝卜物品同名）。`carrat_planted` 的 `inspectable.nameoverride` 还指向 `CARROT_PLANTED`，其简中同样是「胡萝卜」，所以玩家看不到「胡萝卜鼠植株」这类名字；活鼠埋回时也会 `SetPrefabNameOverride("CARROT_PLANTED")`。[CARRAT](../../../raw/current/scripts/languages/chinese_s.po#L343370-L343372)、[CARRAT_PLANTED](../../../raw/current/scripts/languages/chinese_s.po#L343385-L343387)、[CARROT_PLANTED](../../../raw/current/scripts/languages/chinese_s.po#L343410-L343412)、[显名改动](../../../raw/current/scripts/prefabs/carrat.lua#L260-L260)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`hatchable`／`edible` | **都没有**：胡萝卜鼠不是蛋、也不能生吃；食物侧只有 `cookable`（直接烤制） | 火（`cooker`，篝火与火坑都挂）**接收**并直接烤成 `plantmeat_cooked`；「锅料」不接收（`cooking.lua` 无登记）；生吃不成立（无 `edible`） | [组件清单](../../../raw/current/scripts/prefabs/carrat.lua#L754-L806)、[CanCook 只查 cookable](../../../raw/current/scripts/components/cooker.lua#L12-L23)、[篝火挂 cooker](../../../raw/current/scripts/prefabs/campfire.lua#L174-L174)、[火坑挂 cooker](../../../raw/current/scripts/prefabs/firepit.lua#L211-L211) |
| 组件：`cookable` | `product = "plantmeat_cooked"`；`Cook()` 里因本体带 `smallcreature` 标签而**跳过**鲜度折半，产物鲜度按 1 | 主模拟；活鼠被 `Cooker:CookItem` 消费后 `Remove()` | [[reference/prefabs/plantmeat]]；[产物](../../../raw/current/scripts/prefabs/carrat.lua#L768-L770)、[折半条件](../../../raw/current/scripts/components/cookable.lua#L18-L36)、[消费](../../../raw/current/scripts/components/cooker.lua#L25-L49) |
| 组件：`perishable`（helper 添加） | `MakeFeedableSmallLivestock(2400 秒)`：默认 `StopPerishing`，只在被放进容器时开始计时；出土时 `SetPercent(1)` 重置 | 腐烂结算走标准 `onperish`：把 `lootdropper` 产物塞回持有者并删除本体 | [[reference/components/perishable]]；[接线](../../../raw/current/scripts/prefabs/carrat.lua#L805-L806)、[重置](../../../raw/current/scripts/prefabs/carrat.lua#L469-L469)、[结算](../../../raw/current/scripts/standardcomponents.lua#L937-L974) |
| 组件：`eater` | `SetDiet({FOODGROUP.OMNI}, {FOODGROUP.OMNI})`＋`SetStrongStomach(true)`；吃的是地上带 `bait` 组件、未被持有、同平台、可通行且无 `planted` 标签的物品 | brain 的 `eat_food_action` 负责挑食，避开 `scarytoprey` 3 格内的食物 | [[reference/components/eater]]；[食性](../../../raw/current/scripts/prefabs/carrat.lua#L764-L766)、[挑食](../../../raw/current/scripts/brains/carratbrain.lua#L93-L151) |
| 组件：`lootdropper` | `SetChanceLootTable("carrat")` → 共享表 `plantmeat` 1.00／`carrot_seeds` 0.33 | 埋回状态没有该组件 | [[reference/components/lootdropper]]；[表](../../../raw/current/scripts/prefabs/carrat.lua#L52-L56)、[挂载](../../../raw/current/scripts/prefabs/carrat.lua#L778-L779) |
| SG：`SGcarrat` | 初始状态 `emerge_fast`；只有 `idle` 的 `ontimeout` 会判「出土已严格超过 120 秒且不是皮弗娄牛鼠」→ `submerge`（`idle` 每次重入的超时是 1–2 秒，所以实际埋回发生在 120 秒后的下一次 `idle` 超时）；埋地态可被 `pickup`／`dug_up`／点燃强制出土 | 埋地态 `tags` 含 `noattack`／`noknockback` 等 | [初始状态](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L942-L942)、[计时](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L93-L119)、[埋地态](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L191-L213) |
| Brain：`carratbrain` | 见人就逃（`scarytoprey` 3 格内起步、5 格停）、吃地上的 `bait` 食物、`beefalo_carrat` 时才回皮弗娄牛、否则游走 20 格 | 赛事分支只在挂了 `yotc_racecompetitor` 时接管 | [根节点](../../../raw/current/scripts/brains/carratbrain.lua#L171-L229)、[逃逸半径](../../../raw/current/scripts/brains/carratbrain.lua#L9-L11) |
| 组件：`burnable`（自定义） | 不用 `MakeSmallBurnableCharacter`：`SetBurnTime(6 × PLANTMOB_BURNTIME_MULT)`、`canlight=false`、`AddBurnFX("fire")`、`health.fire_damage_scale = PLANTMOB_FIRE_DAMAGE_SCALE` | 烧毁转换见「掉落」节 | [燃烧](../../../raw/current/scripts/prefabs/carrat.lua#L786-L791) |
| API／数据：`TUNING.CARRAT` | `WALK_SPEED`4／`RUN_SPEED`7／`HEALTH`25×`multiplayer_attack_modifier`／`PERISH_TIME`＝`total_day_time×5`＝2400 秒／`PLANTED_RUFFLE_TIME`30／`EMERGED_TIME_LIMIT`＝`seg_time×4`＝120 秒 | 编译期常量 | [常量](../../../raw/current/scripts/tuning.lua#L4398-L4409)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L29) |
| 关联 Prefab：`carrat_ghostracer`／`yotc_carrat_*` | 普通胡萝卜鼠由落地回调报名。查理的胡萝卜鼠和赛道设施各有自己的注册。 | `on_dropped` 在活动外切入晕眩后返回。鼠年活动开启时才搜索附近同平台的合格起点，并尝试向世界赛事组件报名。 | [回调接线](../../../raw/current/scripts/prefabs/carrat.lua#L806) · [丢落活动门](../../../raw/current/scripts/prefabs/carrat.lua#L382-L399) · [起点筛选](../../../raw/current/scripts/prefabs/carrat.lua#L313-L326) · 健身房、秤、神龛与赛道门槛见 [[reference/prefabs/carrat-race-track#常见陷阱与限制|赛道的活动边界]]。 |
| 关联 Prefab：`wormwood_carrat` | 沃姆伍德的月化宠物，`SetPrefabNameOverride("carrat")` 让它沿用鼠的显示名，但注册与配方都是独立条目 | 由 `wormwood_carrat` 配方产出，不是本页注册 | 源码入口：[月化宠物](../../../raw/current/scripts/prefabs/wormwood_carrat.lua#L116-L116)、[配方](../../../raw/current/scripts/recipes.lua#L349-L349) |

## 关键流程

### 生成入口（四条）

1. **月亮精华液 × 胡萝卜物品 → `carrat`（活鼠）**：`VEGGIES.carrot` 的 `halloweenmoonmutable_settings = {prefab = "carrat"}`，物品工厂据此挂组件；药水的 `Use` 调 `Mutate()`，后者在原件的世界坐标 `SpawnPrefab("carrat")`，再按情形处理原件与新鼠：
   - **地面单件**：原件 `Remove()`，新鼠留在原地；没有容器可给时默认走 `push_attacked_on_new_inst`，给新鼠补一次空 `attacked` 事件。
   - **在叠物品**：走 `stackable:Get():Remove()`，只取走并删掉 **1 件**，其余堆叠原样保留。
   - **原件在背包或容器里**：先把新鼠生成在**原件位置**（`SpawnPrefab` 后 `SetPosition(原件世界坐标)`），再交给接收方 `GiveItem`——**是否接收、失败后落到哪都由接收方决定**：普通容器失败时会 `DropOverstackedExcess` 后把物件 `SetPosition` 到**容器坐标**并走 `inventoryitem:OnDropped(true)`（`drop_on_fail` 传 `false` 时才停在原地）；玩家背包则按自身流程（格位 → 溢出容器 → 活动槽／左件回调）处理，最终不行才 `DropItem` 掉到地上。`Mutate` 不检查返回值。[生成位置](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L48-L50)、[容器失败分支](../../../raw/current/scripts/components/container.lua#L557-L566)、[物品栏接收顺序](../../../raw/current/scripts/components/inventory.lua#L1166-L1216)
   - 若目标已设 `SetConversionOverrideFn`，覆盖分支优先于 `prefab_mutated`，这里配置的 prefab 不会被用到。
   - 非活动期间玩家想把它装进背包只能靠陷阱收获（活动赛跑窗口内 `canbepickedup` 会被置真、玩家可直接拾取，见「捕捉」节）。[设置](../../../raw/current/scripts/prefabs/veggies.lua#L45-L51)、[挂组件](../../../raw/current/scripts/prefabs/veggies.lua#L672-L677)、[药水](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L30)、[变异](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L77)、[取一件](../../../raw/current/scripts/components/stackable.lua#L109-L120)、[入槽门禁](../../../raw/current/scripts/components/container.lua#L269-L296)、[拾取开关](../../../raw/current/scripts/prefabs/carrat.lua#L429-L438)
2. **月亮精华液 × 成熟农田植株 → `carrat`（活鼠）**：同一个 `halloweenmoonmutable_settings` 被 `plant_normal.lua` 读取，但组件只在 `onmatured` 时才挂，所以未成熟的植株不会被月化。[挂载时机](../../../raw/current/scripts/prefabs/plant_normal.lua#L30-L41)
3. **月亮精华液 × 野生 `carrot_planted` → `carrat_planted`**：这条是另一条路径，`carrot_planted` 自己把 mutated prefab 设成 `carrat_planted`；也就是说月化得到的是「伪装成胡萝卜的植株」，要再采／挖／烧才出活鼠。[接线](../../../raw/current/scripts/prefabs/carrot.lua#L47-L48)
4. **世界布景与其它投放**：月岛地形房间按权重撒 `carrat_planted`（0.2／0.25／1 三套房间），`forest_map.lua` 的 `TRANSLATE_TO_PREFABS` 也把世界生成选项 `moon_carrot` 翻译成 `carrat_planted`；赛事祭坛的供奉配方产出 `carrat`（`yotc_shrinecarrat`）；`lunacyarea` 地块的地震碎屑 uncommon 档 `loot` 里含 `carrat`。[房间](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L79-L90)、[映射](../../../raw/current/scripts/map/forest_map.lua#L238)、[祭坛配方](../../../raw/current/scripts/recipes.lua#L1169)、[地震碎屑](../../../raw/current/scripts/components/quaker.lua#L787-L807)

### 出土与埋地循环

- 初始状态就是 `emerge_fast`，`sg.mem.emerge_time` 记录出土时刻；只有 `idle` 的超时回调会比较 `emerge_time + EMERGED_TIME_LIMIT < GetTime()`（严格大于 120 秒），且 `idle` 的 `SetTimeout` 是 `1 + math.random()*1`，所以「出土够久」要等到下一次 `idle` 超时才会转 `submerge`；其它状态期间不会被强行打断。[出土](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L214-L248)、[计时与重入周期](../../../raw/current/scripts/stategraphs/SGcarrat.lua#L93-L119)
- 埋回（`submerged` 状态的 `onenter` 调 `inst:GoToSubmerged()`）是一次「植物化」：去掉 `animal`／`canbetrapped`／`catfood`／`cattoy`／`prey`／`smallcreature` 六个标签，移除 `locomotor`／`drownable`／`cookable`／`lootdropper`／`combat`／`sleeper`／`tradable`／`freezable`，加 `pickable`＋`workable(DIG)`，并把名字覆盖成 `CARROT_PLANTED`。[埋回](../../../raw/current/scripts/prefabs/carrat.lua#L204-L273)
- 再出来（`GoToEmerged`）反向复原：补回标签与组件、`SetPrefabNameOverride(nil)`、鲜度 `SetPercent(1)`、重新 `SetBrain(brain)`；`_is_burrowed` 同步写入存档，读档时 `common_onload` 直接 `GoToState("submerged")`。[复原](../../../raw/current/scripts/prefabs/carrat.lua#L445-L506)、[存](../../../raw/current/scripts/prefabs/carrat.lua#L113-L122)、[读](../../../raw/current/scripts/prefabs/carrat.lua#L124-L131)

### 捕捉与陷阱属性存档

- 两判据口径见 [[reference/prefabs/traps]]。`carrat` 带 `canbetrapped`，而 `inventoryitem.trappable`／`lootdropper.trappable` 都保持默认 `true`，所以两判据都通过：陷阱触发后 `DoSpring` 走 `inventoryitem.trappable` 分支，产物名单就是 `{ "carrat" }` 本身，老鼠被 `Remove`。[门禁](../../../raw/current/scripts/components/trap.lua#L184-L201)、[产物记录](../../../raw/current/scripts/components/trap.lua#L283-L296)
- 收获时 `Trap:Harvest` 会 `SpawnPrefab` 出新生鼠、按 `lootdata` 还原后直接 `inventory:GiveItem` 进背包（不给玩家点地拾取的机会），并用 `perishable:LongUpdate(已过时长)` 把被困期间算进 5 天鲜度。[收获](../../../raw/current/scripts/components/trap.lua#L350-L375)
- 记录产物时还会调 `inst.settrapdata(inst)`，把**颜色与四项赛事属性**存进 `lootdata`；取陷阱时对新生鼠调 `restoredatafromtrap` 还原。没有这些字段（例如非活动存档）时取回的是默认色、默认属性的鼠。[存](../../../raw/current/scripts/prefabs/carrat.lua#L592-L600)、[还原](../../../raw/current/scripts/prefabs/carrat.lua#L602-L614)、[取用](../../../raw/current/scripts/components/trap.lua#L350-L370)

### 掉落与烤制

汇总口径（生成顺序、烧焦转换、权重与概率的差别）见 [[reference/components/lootdropper]]。

| 场景 | 结果 | 判据 |
|---|---|---|
| 普通死亡 | `plantmeat` 必掉 1、`carrot_seeds` 33% | 共享表逐项独立判定；权重和为 1 不代表必掉，这里是两条独立概率。[表](../../../raw/current/scripts/prefabs/carrat.lua#L52-L56) |
| 燃烧死亡 | `plantmeat` → `plantmeat_cooked`（命中 `<prefab>_cooked`）；`carrot_seeds` → `seeds_cooked`（命中 `BURNED_LOOT_OVERRIDES` 的覆盖表）；薇洛受控燃烧只对**没有**烤制对应物的项保留原物，本页两项都已被前两级改写 | `DropLoot` 的烧焦分支按 `BURNED_LOOT_OVERRIDES`→`_cooked`／`cooked`→受控燃烧→`ash` 顺序逐项替换。[转换](../../../raw/current/scripts/components/lootdropper.lua#L414-L441)、[覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548) |
| 直接烤 | 活鼠变成 `plantmeat_cooked`，本体 `Remove`；产物鲜度不折半 | `ACTIONS.COOK` → `Cooker:CookItem` → `cookable:Cook`。[动作](../../../raw/current/scripts/actions.lua#L2014-L2037) |
| 陷阱取回 | 新生鼠（不是原实例） | 见上节 |
| 成尸 | 不发生：`corpses_defs.lua` 全文件检索 `carrat` 零命中，死亡状态直接 `DropDeathLoot` → `DropLoot` | 检索范围 `raw/current/scripts`，含 `prefabs/corpses_defs.lua` 全文件；未覆盖引擎侧。[对照：同文件的兔王成尸条目](../../../raw/current/scripts/prefabs/corpses_defs.lua#L678-L692) |

- **食物口径是两套判定的差别**：`carrat` 只挂 `cookable`，所以能被带 `cooker` 的火（篝火／火坑）直接烤成 `plantmeat_cooked`；而 `cooking.lua` 里没有任何 `carrat` 条目（全文件检索零命中），所以它**不能当锅料**；同时它没有 `edible`，不能生吃。[只认 cookable](../../../raw/current/scripts/components/cooker.lua#L12-L23)

## 典型接入

### 给模组物品接上「月亮精华液 → 胡萝卜鼠」

- 前提与选择：`modmain.lua`＋`AddPrefabPostInit("<你的物品>", …)`；药水只认目标身上的 `halloweenmoonmutable` 组件，`Mutate()` 读 `prefab_mutated`，所以只要补这一个组件就能接入，不必改药水。**但**若该目标原本已设 `SetConversionOverrideFn`，覆盖分支优先，这里新设的 `prefab_mutated` 不会被用到——接入前先确认没有覆盖回调。
- 生效与撤销：仅主模拟生效；新鼠先在原件位置生成，再交给目标所在容器／背包的 `GiveItem`，**接收与失败处置由接收方判**：入槽门禁、格位过滤、已满都可能失败；普通容器失败会把物件挪到容器坐标并 `OnDropped`，玩家背包失败则按自身流程（溢出容器 → 活动槽／左件回调）处理，最终 `DropItem`。在叠物品只消耗 1 件。目标本身最好也是可入槽物品。撤销＝删除该段并重载。
- 原版依据：组件挂法与 mutated prefab 取值 [veggies.lua](../../../raw/current/scripts/prefabs/veggies.lua#L672-L677)、变异与容器分支 [Mutate](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L77)。

```lua
-- modmain.lua：让模组的 moon_carrot 物品也能被月亮精华液变成胡萝卜鼠
AddPrefabPostInit("moon_carrot", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.halloweenmoonmutable == nil then
        inst:AddComponent("halloweenmoonmutable")
    end
    inst.components.halloweenmoonmutable:SetPrefabMutated("carrat")
end)
```

- 调整与验证：`moon_carrot` 只是示例名，须换成实际注册名；`push_attacked_on_new_inst` 默认为 `true`，目标不在容器里时新鼠会收到一次空 `attacked` 事件，如需避免可设为 `false`。本页只做源码核对，未在游戏内验证该改动。

## 常见陷阱与限制

- **误区：月化胡萝卜一律变「活鼠」。** 物品与成熟农田植株变 `carrat`，而野生的 `carrot_planted` 变的是 `carrat_planted`（还要再采／挖／烧一次才出活鼠）。三条入口的 mutated prefab 取值不同，不能混写。[物品与农田](../../../raw/current/scripts/prefabs/veggies.lua#L45-L51)、[野生植株](../../../raw/current/scripts/prefabs/carrot.lua#L47-L48)
- **误区：`carrat_planted` 采下来是胡萝卜。** 它的 `pickable` 没有产物，采摘回调直接生成活鼠并自删；玩家看到的名字「胡萝卜」来自 `nameoverride`，不是物品形态。[采摘](../../../raw/current/scripts/prefabs/carrat.lua#L849-L856)、[显名](../../../raw/current/scripts/prefabs/carrat.lua#L906-L907)
- **边界：埋回状态打不掉东西。** 埋回时 `lootdropper`／`combat`／`cookable` 都被移除，只有 `pickable`／`workable`／`burnable` 还在；想取掉落必须先让它出土（采、挖或用火）。[移除清单](../../../raw/current/scripts/prefabs/carrat.lua#L225-L232)
- **边界：`carrat` 不吃田里的作物。** 挑食条件要求物品带 `bait` 组件、未被持有、同一平台、可通行且无 `planted` 标签；种在地里的作物没有 `bait` 组件，因此「偷菜」只发生在落地成件的食物上。[挑食条件](../../../raw/current/scripts/brains/carratbrain.lua#L93-L104)
- **边界：它不跟随玩家，也不能被捡起来带走。** 玩家点地拾取在 `canbepickedup=false` 时被 `ACTIONS.PICKUP` 拒绝（`canbepickedupalive` 只给非玩家执行者），非活动期间只能靠陷阱把它装进背包；brain 里没有跟随节点，`beefalo_carrat`（活动侧的皮弗娄牛鼠）只有回皮弗娄牛的 `GOHOME`。[拾取门禁](../../../raw/current/scripts/actions.lua#L894-L901)[根节点](../../../raw/current/scripts/brains/carratbrain.lua#L224-L227)
- **边界：捕获换的是新实例。** 陷阱把 `{ "carrat" }` 记为产物后删除原鼠，取陷阱时 `SpawnPrefab` 出的新鼠要靠 `restoredatafromtrap` 补颜色与属性；任何未写进 `settrapdata` 的运行时字段都不会跟过去。[存档字段](../../../raw/current/scripts/prefabs/carrat.lua#L592-L614)
- **边界：两套新旧农场都可能月化，但时机不同。** 成熟农田植株在 `onmatured` 才挂 `halloweenmoonmutable`；野生的 `carrot_planted` 一直在身上带着该组件。旧版农田（`crop` 组件那条链）在枯萎时会主动移除该组件，本页未逐一核验其余分支。[农田](../../../raw/current/scripts/prefabs/plant_normal.lua#L30-L41)、[移除点](../../../raw/current/scripts/components/crop.lua#L274-L276)

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/carrat.lua`（942 行）；按需读取 `components/halloweenmoonmutable.lua`、`components/halloweenpotionmoon.lua`、`prefabs/carrot.lua`、`prefabs/veggies.lua` 的 `carrot` 统计行与物品工厂、`prefabs/plant_normal.lua` 的 `onmatured`、`components/cookable.lua`／`components/cooker.lua`／`actions.lua` 的烤制链、`components/lootdropper.lua` 的生成与烧焦顺序、`components/trap.lua` 的两判据与产物记录、`standardcomponents.lua` 的三段 livestock helper 与 `onperish`、`brains/carratbrain.lua`、`stategraphs/SGcarrat.lua` 的出土／埋地状态、`components/quaker.lua` 的 `lunacyarea` 碎屑、`map/rooms/forest/terrain_moonisland.lua` 与 `map/forest_map.lua` 的布景、`prefabs/corpses_defs.lua` 的检索、`tuning.lua` 的 `CARRAT` 块、`languages/chinese_s.po` 名称键。
- 未覆盖：`carrat_ghostracer`／`yotc_carrat_*` 与 `wormwood_carrat` 的内部机制、赛事组件 `yotc_racecompetitor` 的全流程、`crop`（旧版农田）全部月化分支、`onperish` 里 `murdered` 事件的其它消费者。
- 游戏运行：未运行；以上均为该快照的源码静态审阅，出土计时、陷阱还原与烤制产物未在游戏内复现。
- 局部源码审阅：2026-11-29，Steam build 26797476。复核落地报名回调、鼠年活动门与同平台起点筛选。赛道设施的活动门槛由赛道页承接。本页引用的 3 处简中译文区间与 build 26474873 逐行一致。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/prefabs/farm-crops-staple]]、[[reference/prefabs/plantmeat]]、[[reference/components/lootdropper]]、[[reference/prefabs/traps]]、[[reference/components/perishable]]、[[reference/components/eater]]、[[reference/prefabs/spell_fire_throw]]（月化宠物结束时的 carrot 释放）、[[reference/prefabs/beef-bell]]。
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
