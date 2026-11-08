---
title: "冬季节庆耗材（winter_food1～9 与 wintersfeastfuel）"
created: "2026-11-11"
updated: "2026-11-29"
type: prefab
summary: "冬宴季九种节庆食品（除水果蛋糕外八种普通食性玩家可直食，收益为 edible 基础值；前五种兼作冬之树挂饰）与一种名为「燃料」实为冬宴烤炉固定配料的节日欢愉：两个独立工厂、无鲜度；主要自然生成与若干奖励受 Winters Feast 活动控制，各产出按入口说明条件——活动结束后仍存留的非 burnt 姜饼屋、开餐 buff 等现存实体不实时检查活动。"
aliases: ["winter_food1", "winter_food2", "winter_food3", "winter_food4", "winter_food5", "winter_food6", "winter_food7", "winter_food8", "winter_food9", "wintersfeastfuel", "小姜饼", "糖曲奇饼", "拐杖糖", "永远的水果蛋糕", "巧克力原木蛋糕", "李子布丁", "苹果酒", "热可可", "美味的蛋酒", "节日欢愉", "冬宴食物", "冬季节庆耗材"]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/wintersfeastfood.lua", "prefabs/wintersfeastfuel.lua", "constants.lua", "strings.lua", "languages/chinese_s.po", "tuning.lua", "components/edible.lua", "components/eater.lua", "components/lootdropper.lua", "components/feasts.lua", "components/klaussackloot.lua", "prefabs/klaus.lua", "prefabs/klaus_sack.lua", "prefabs/sharkboi.lua", "prefabs/winter_tree.lua", "containers.lua", "prefabs/wintersfeastbuff.lua", "prefabs/gingerbreadpig.lua", "prefabs/gingerbreadhouse.lua", "prefabs/warg.lua", "prefabs/forest.lua", "components/wintersurprisespawner.lua", "prefabs/dragonfurnace.lua", "prefabs/wintersfeastoven.lua", "prefabs/birdcage.lua", "prefabs/warly.lua", "prefabs/wormwood.lua", "recipes.lua", "simutil.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/temperature.lua", "prefabs/acorn.lua", "prefabs/pinecone.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季节庆耗材（winter_food1～9 与 wintersfeastfuel）

## 快速判断

- 职责与适用：`prefabs/wintersfeastfood.lua` 注册 9 件冬宴食品（Winters Feast 活动期的小食，前 5 件兼作冬之树挂饰）；`prefabs/wintersfeastfuel.lua` 注册单一"节日欢愉"（wintersfeastfuel）——名字带 fuel 但**不是燃料组件物品**，实际身份是 18 道冬宴烤炉菜的固定第一味材料，普通食性玩家也可以直接"吃"（基础三维全 0，实际结算也为 0，只触发台词；只认 preparedfood／pre-preparedfood 偏好标签的角色如沃利拒食，见[进食链](#进食链)）。两族都无鲜度、可堆 40。[冬宴食物工厂](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L21-L88)、[节日欢愉工厂](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L12-L51)
- 优先使用：查每件的三维／食型／温度与挂饰资格 → 本页[注册与构造](#注册与构造)；查"为什么水果蛋糕吃不了" → [进食链](#进食链)；查产出 → [获取途径](#获取途径wintersfeast-门禁)；18 道冬宴菜（berrysauce 等）与餐桌机制另见 [[reference/prefabs/wintersfeast-foods]]、[[reference/components/wintersfeasttable]]。
- 重要副作用：水果蛋糕（winter_food4）对玩家被 `eater:PrefersToEat` 特判拒绝（[eater.lua](../../../raw/current/scripts/components/eater.lua#L304-L310)），实际吃不了；进食带 `temperaturedelta` 的三件饮品会短暂改变体温（偏移生效受当前体温阈值限制，[edible.lua](../../../raw/current/scripts/components/edible.lua#L201-L208)、[temperature.lua](../../../raw/current/scripts/components/temperature.lua#L418-L423)）。
- 修改边界：本页覆盖 winter_food1～9 与 wintersfeastfuel 本体、其进食链与产出链；冬之树（winter_tree）完整生命周期、烤炉流程与餐桌扣份不在本页展开；未审校多人同步细节。

## 注册与构造

冬宴食物按 `for k = 1, NUM_WINTERFOOD do … MakeFood(k)` 注册（[循环](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L90-L93)），数量常量 `NUM_WINTERFOOD = 9`（[constants.lua](../../../raw/current/scripts/constants.lua#L1236)），`assert(#foodinfo == NUM_WINTERFOOD)` 保证表长（[L19](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L19)）。9 件共用同一 `fn`：公共端 Transform／AnimState／SoundEmitter／Network、`MakeInventoryPhysics`、bank／build `winter_ornaments`、按编号播 `food1`～`food9` 动画、`cattoy`／`wintersfeastfood`／`pre-preparedfood` 标签；treeornament 行额外加 `winter_ornament` 标签并记 `winter_ornamentid = "foodN"`，foodinfo.tags 行再逐个加（donotautopick／fooddrink）；漂浮用默认 `MakeInventoryFloatable` 后按 floater 覆盖尺寸 → `SetPristine` → 主模拟挂 edible（三维、温度逐件赋值）→ stackable（40）→ tradable／inspectable／inventoryitem → `MakeHauntableLaunch`（[工厂](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L21-L88)、[foodinfo](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L6-L17)）。节日欢愉是独立工厂：edible foodtype GENERIC、health/hunger 显式置 0、sanityvalue 留默认 0，接 `SetOnEatenFn` 说话，其余 stackable／inspectable／inventoryitem／hauntable（[wintersfeastfuel.lua](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L12-L51)）。两族都没有 `perishable` 组件，永不腐坏；也都没有 `bait` 组件（带 bait 的是 [[reference/prefabs/wintersfeast-foods|18 道冬宴菜]]）。

edible 三维（生命／饥饿／理智）与温度在工厂里逐件显式赋值，覆盖构造默认 `healthvalue=10／hungervalue=10／sanityvalue=0／temperaturedelta=0`（[edible.lua](../../../raw/current/scripts/components/edible.lua#L21-L32)）；下表数值是**基础值**，玩家实际收益由 eater 结算——先乘食物记忆与吸收系数、再可过角色 `custom_stats_mod_fn`（[eater.lua](../../../raw/current/scripts/components/eater.lua#L203-L256)；公共 eater 规则见 [[reference/components/eater]]），如沃姆木生命吸收为 0（[wormwood.lua](../../../raw/current/scripts/prefabs/wormwood.lua#L798-L800)）、沃利只吃带 `preparedfood`／`pre-preparedfood` 偏好标签的食物并受同食物记忆影响（[warly.lua](../../../raw/current/scripts/prefabs/warly.lua#L35-L42)）。温度消费端是进食时的 `temperature:SetTemperatureInBelly(delta, duration)`（[edible.lua](../../../raw/current/scripts/components/edible.lua#L201-L208)：需要食用者带 `temperature` 组件且 `chill < 1`），持续档 `FOOD_TEMP_LONG = 15`（秒，[tuning.lua](../../../raw/current/scripts/tuning.lua#L2332)）；偏移是否计入体温变化还受暖食／冷食的当前体温阈值限制（[temperature.lua](../../../raw/current/scripts/components/temperature.lua#L418-L423)），食物记忆只修正三维、不乘温度。简中名核自 `chinese_s.po`：`STRINGS.NAMES.WINTER_FOOD1～9`（[L352315-L352357](../../../raw/current/scripts/languages/chinese_s.po#L352315-L352357)）与 `STRINGS.NAMES.WINTERSFEASTFUEL`（[L352305-L352307](../../../raw/current/scripts/languages/chinese_s.po#L352305-L352307)），英文名见 [strings.lua L2745-L2753／L2781](../../../raw/current/scripts/strings.lua#L2745-L2753)。

| 注册名 | 简中名 | 食型 | 基础值 生命／饥饿／理智 | 温度 delta／时长 | 挂饰与附加标签 |
|---|---|---|---|---|---|
| `winter_food1` | 小姜饼 | GOODIES | 0／3／1 | — | 树饰（food1） |
| `winter_food2` | 糖曲奇饼 | GOODIES | 0／2／2 | — | 树饰（food2） |
| `winter_food3` | 拐杖糖 | GOODIES | 2／0／2 | — | 树饰（food3） |
| `winter_food4` | 永远的水果蛋糕 | VEGGIE | -2／6／-2 | — | 树饰（food4）；`donotautopick` |
| `winter_food5` | 巧克力原木蛋糕 | GOODIES | 1／2／1 | — | 树饰（food5） |
| `winter_food6` | 李子布丁 | VEGGIE | 0／4／0 | — | — |
| `winter_food7` | 苹果酒 | VEGGIE | 2／0／1 | +40／15 秒 | `fooddrink` |
| `winter_food8` | 热可可 | GOODIES | 1／0／2 | +40／15 秒 | `fooddrink` |
| `winter_food9` | 美味的蛋酒 | MEAT | 0／3／0 | -40／15 秒 | `fooddrink` |

wintersfeastfuel 节日欢愉：GENERIC、基础值 0／0／0（sanity 走默认 0），无温度、无挂饰资格；无 `tradable` 组件（与冬宴食物不同）。

## 进食链

- 玩家默认食性 `FOODGROUP.OMNI`（含 GOODIES、VEGGIE、MEAT、GENERIC；[eater 默认](../../../raw/current/scripts/components/eater.lua#L20-L22)、[OMNI 组成](../../../raw/current/scripts/constants.lua#L2049-L2062)），九件中除水果蛋糕外的 8 件都能直接吃；表中三维是基础值，实际收益再过 eater 的吸收／记忆／角色修正结算（口径见[注册与构造](#注册与构造)说明，不等于全角色同收益）；温度走独立的消费链——eater 结算三维后调 edible `OnEaten`，食用者有 `temperature` 组件等条件满足才设胃内偏移（[eater.lua](../../../raw/current/scripts/components/eater.lua#L270-L281)、[edible.lua](../../../raw/current/scripts/components/edible.lua#L201-L208)），是否计入体温还受暖食／冷食的当前体温阈值限制（[temperature.lua](../../../raw/current/scripts/components/temperature.lua#L418-L423)），食物记忆不乘温度；7／8／9 号带 `fooddrink`，进食走"喝"的动作分支（[actions.lua](../../../raw/current/scripts/actions.lua#L792)）。
- **水果蛋糕拒绝链**：`Eater:PrefersToEat` 对 `winter_food4 + player` 直接返回 false（[eater.lua](../../../raw/current/scripts/components/eater.lua#L304-L310)）；玩家实际进食走 `Eater:Eat`，PrefersToEat 不通过就不结算（[eater.lua L200-L205](../../../raw/current/scripts/components/eater.lua#L200-L205)），SGwilson 的 EAT 入口还会提前拦下并广播 `wonteatfood`（[SGwilson.lua](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1235-L1240)）；喂食其他玩家的 FEED 动作同样过这一关（[actions.lua](../../../raw/current/scripts/actions.lua#L2423)）。非玩家食性者（如猪的 OMNI 食性）不走该特判，水果蛋糕仍可投喂。
- **节日欢愉"吃"**：基础三维全 0（实际结算也为 0），唯一效果是 `SetOnEatenFn` 让会说话的角色说一句 `EAT_FOOD.WINTERSFEASTFUEL`——简中"它尝起来是节日的味道。"（[OnEaten](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L6-L10)、[po](../../../raw/current/scripts/languages/chinese_s.po#L24539-L24542)）。可吃范围按食性／偏好限定：GENERIC 在默认 OMNI 食性内、普通玩家可吃；沃利等按 `preferseatingtags` 只认 preparedfood／pre-preparedfood 的角色直接拒食（[eater.lua](../../../raw/current/scripts/components/eater.lua#L304-L318)），不是全角色可吃。
- 餐桌不吃这两族：冬宴餐桌 `ItemTradeTest` 只收 `wintersfeastcookedfood`／`preparedfood` 标签（[[reference/prefabs/wintersfeast-foods#不可直接食用]]），winter_food1～9 两样标签都没有，上不了开餐桌。
- 其他消费端：9 号蛋酒食型 MEAT，可喂鸟笼换蛋，结果随笼中鸟不同——普通鸟产 `bird_egg`、变异鸟（bird_mutant）产 `rottenegg`，裂隙变异鸟（bird_mutant_rift）只收 LUNAR_SHARDS、拒收蛋酒（[ShouldAcceptItem](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[DigestFood](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L153)）；`donotautopick` 让水果蛋糕不被自动拾取类逻辑选中（[simutil.lua](../../../raw/current/scripts/simutil.lua#L406-L418)）；9 件冬宴食物都带 `cattoy`，浣猫／小浣猫会当玩具（节日欢愉无 `cattoy` 等行为标签）。两族均无 bait、无 perishable，不存在诱饵吸引与腐坏倍率问题。

## wintersfeastfuel 的真实用途

"节日欢愉"不是能塞进火堆的燃料：本体没有 fueled 相关组件（[wintersfeastfuel.lua](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L33-L46)），也没有任何 fueled 消费端读它。它的真实用途：

- **烤炉固定配料**：18 条 `wintercooking_*` 配方（TECH.WINTERSFEASTCOOKING_ONE，[constants.lua](../../../raw/current/scripts/constants.lua#L1309)）一律以 `Ingredient("wintersfeastfuel", 1)` 开头（[recipes.lua](../../../raw/current/scripts/recipes.lua#L1430-L1447)），在冬宴烤炉（prototyper 档 `WINTERSFEASTCOOKING`，[wintersfeastoven.lua](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L177)）烤成冬宴菜；烤炉与菜的关系见 [[reference/prefabs/wintersfeast-foods#假-prefab-与配方-product]]。
- **死亡馈赠**：开餐 buff（wintersfeastbuff）挂在进食者身上期间死亡、且 buff 剩余时长 ≥ `MAXDURATION × DROP_SPIRIT_PERCENTAGE_THRESHOLD`（50 × 0.5 = 25，秒）时原地掉 1 个节日欢愉（[wintersfeastbuff.lua](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L43-L52)、[tuning.lua](../../../raw/current/scripts/tuning.lua#L5176-L5186)）。

烤炉配方使用 `TECH.WINTERS_FEAST`，原始 SCIENCE 为 10。主项应用冬季盛宴时，`ApplySpecialEvent` 经 `ApplyEvent` 将其降为 0。仅启用额外项 `winters_feast = "enabled"` 也会经 `ApplyExtraEvent` 达到同一结果，主项可为 `none`。世界设置见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]，成品配方与建炉门禁见 [[reference/prefabs/winter-feast-oven#建炉做菜与取菜|烤炉生产链]]。[配方](../../../raw/current/scripts/recipes.lua#L1424) [科技档](../../../raw/current/scripts/constants.lua#L1312) [双路科技应用](../../../raw/current/scripts/simutil.lua#L624-L659)

## 获取途径（WINTERS_FEAST 门禁）

多数自然生成与奖励入口先查 `IsSpecialEventActive(SPECIAL_EVENTS.WINTERS_FEAST)`（[constants.lua](../../../raw/current/scripts/constants.lua#L845)），活动期世界才启用姜饼猎手与冬之树惊喜组件（[forest.lua](../../../raw/current/scripts/prefabs/forest.lua#L684-L687)）；但 `feasts` 组件的安装不在活动判定内（[forest.lua L691](../../../raw/current/scripts/prefabs/forest.lua#L691)），盛宴设施挂开餐 buff、开餐 buff 死亡馈赠与现存非 burnt 姜饼屋锤拆等现存实体结算也不实时复查活动（[feasts.lua](../../../raw/current/scripts/components/feasts.lua#L57-L77)、[wintersfeastbuff.lua](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L43-L52)、[gingerbreadhouse.lua](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L68)）——各产出点的实际门禁见下列条目注明。

- Klaus 袋礼物：用真钥匙开 Klaus 袋时，活动期 `KlausSackLoot:GetLoot()` 额外附带两包冬宴战利品，其中一包是带电的羊奶（goatmilk）×2 ＋ `winter_food1 或 winter_food2` ×4（[klaussackloot.lua](../../../raw/current/scripts/components/klaussackloot.lua#L83-L88)），打包成礼物抛出（[klaus_sack.lua](../../../raw/current/scripts/prefabs/klaus_sack.lua#L44-L50)）。
- Klaus 必掉拐杖糖：活动期 Klaus（klaus）掉落表固定追加 2 条 `winter_food3`，chance 1.0 直接入掉落表、必掉（[klaus.lua](../../../raw/current/scripts/prefabs/klaus.lua#L550-L555)、[chance 语义](../../../raw/current/scripts/components/lootdropper.lua#L202-L211)）。
- 生物掉落：活动期死亡结算里，有专用装饰掉落表的宿主（boss 等）先按其表掉装饰球；其余非排除名单且带 monster／animal／creaturecorpse 标签的生物走**同一个随机数的两道累计门槛**（[lootdropper.lua](../../../raw/current/scripts/components/lootdropper.lua#L447-L463)）：随机值 ≤ 0.005（经 `GetChance` 幸运修正）掉基础装饰球，否则 ≤ 0.20 掉 `winter_food1～9` 随机一件——即食品落在 (0.005, 0.20] 区间，无幸运修正时基础概率 0.20 − 0.005 = **19.5%**，不是另掷一次 20%；有效幸运来源会同时改变两个门槛（[GetChance](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[两档概率](../../../raw/current/scripts/tuning.lua#L3640-L3641)）。例：随机值 0.003 → 装饰球、0.1 → 食品、0.3 → 无额外掉落。名单与 boss 覆盖见 [tuning.lua L3598-L3636](../../../raw/current/scripts/tuning.lua#L3598-L3636)。
- 鲨鱼男孩礼物（仅活动期首次重鱼特礼）：上交重量达"重鱼"档的海鱼（[AcceptTest](../../../raw/current/scripts/prefabs/sharkboi.lua#L290-L296)、[OnGivenItem](../../../raw/current/scripts/prefabs/sharkboi.lua#L298-L304) 按重鱼设 MAX/MIN 奖励档）且该男孩尚未送出过图纸时触发特礼（[GiveReward](../../../raw/current/scripts/prefabs/sharkboi.lua#L352-L367)：`sketchgiven == nil` 且 MAX 档才调用）；活动关闭时特礼只抛棋子图纸（[GiveSpecialReward](../../../raw/current/scripts/prefabs/sharkboi.lua#L333-L338)）；活动期礼包含棋子图纸＋固定鲨鱼男孩饰球＋一格变格（0.4 基础幸运判定，命中换冬季发光饰球）＋一格固定冬宴小食——**包内冬宴小食 1～2 件**（[L340-L349](../../../raw/current/scripts/prefabs/sharkboi.lua#L340-L349)、[0.4 概率](../../../raw/current/scripts/tuning.lua#L9384)）。轻鱼与第二次及以后的重鱼只走通常奖励、无礼物包。
- **冬之树礼物。** 满阶树监听 `isnight` 变化。活动期夜间有装饰且无待执行任务才排队。入夜后增减挂饰本身不排程。到点时仍须夜间、容器非空，而且距树小于 25 格的玩家至少有一位、全带 `sleeping` 且全员看不见树点。树点仍可见且有灯饰电池时，强制关灯并在 0.2 秒后重试。通过后按 `AllPlayers` 顺序只处理范围内首位玩家。有 `wintertreegiftable` 且距上次记入的世界周期至少 4 时选好礼物，其中一种 `winter_food1～9` 随机 ×1–3，挂满 8 格再加 3 件。其余情况选坏礼物，含冬宴食物 ×1–3 和木炭。生成物品后在树旁落下礼物包裹，循环随即退出。详见 [[reference/prefabs/winter-feast-trees#送礼与惊喜|冬季盛宴树送礼]]。[排程](../../../raw/current/scripts/prefabs/winter_tree.lua#L504-L514) [满阶监听](../../../raw/current/scripts/prefabs/winter_tree.lua#L620-L629) [挂饰接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1134-L1137) [执行](../../../raw/current/scripts/prefabs/winter_tree.lua#L449-L502) [可见性](../../../raw/current/scripts/simutil.lua#L541-L550) [首位与分流](../../../raw/current/scripts/prefabs/winter_tree.lua#L382-L402) [打包、落点与返回](../../../raw/current/scripts/prefabs/winter_tree.lua#L404-L446) [好礼物](../../../raw/current/scripts/prefabs/winter_tree.lua#L331-L348) [坏礼物](../../../raw/current/scripts/prefabs/winter_tree.lua#L350-L356)
- 节日欢愉：姜饼猪掉落表固定 1 个（[gingerbreadpig.lua](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L15-L19)，"必掉"限正常掉落路径）；锤**未 burnt** 姜饼屋时掉落表必含 1 个节日欢愉＋5 份碎屑，锤击者过 0.3 运气判定再得 1 个（[gingerbreadhouse.lua](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L18-L26)、[onhammered](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L68)、[0.3 概率](../../../raw/current/scripts/tuning.lua#L9370)）——屋已烧成 burnt 的锤拆直接移除、不走掉落分支，"保底 1 个"不适用；姜饼座狼掉落表必入 5 个＋0.66／0.33 两个概率位（[warg.lua](../../../raw/current/scripts/prefabs/warg.lua#L126-L132)，同样限正常掉落路径）；加本文上节的死亡馈赠（只看 buff 剩余时长、不查活动）。姜饼猎手与冬之树惊喜只在本 build 的 WINTERS_FEAST 活动期启用（[forest.lua](../../../raw/current/scripts/prefabs/forest.lua#L684-L687)、冬之树生成 [wintersurprisespawner.lua](../../../raw/current/scripts/components/wintersurprisespawner.lua#L207-L212)）。

### 冬之树挂饰（winter_food1～5）

树饰资格由容器参数决定：冬之树 8 格装饰槽、不可叠放，`itemtestfn` 只收带 `winter_ornament` 或 `hermithouse_ornament` 标签的物品（[containers.lua](../../../raw/current/scripts/containers.lua#L778-L780)）；winter_food1～5 恰好靠工厂加的 `winter_ornament` 标签入围，入槽即按 `winter_ornamentid` 换树体显示符号（[AddDecor](../../../raw/current/scripts/prefabs/winter_tree.lua#L267-L273)）。冬之树经惊喜生成器在活动期出现（[wintersurprisespawner.lua](../../../raw/current/scripts/components/wintersurprisespawner.lua#L207-L212)），也可用松果／橡果等 winter_treeseed 栽种（[pinecone.lua](../../../raw/current/scripts/prefabs/pinecone.lua#L121-L122)、[acorn.lua](../../../raw/current/scripts/prefabs/acorn.lua#L127-L128)）；树的完整机制（燃烧、变形、礼物冷却）不在本页展开。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`edible` | 食型／三维／温度逐件赋值；fuel 另接 OnEatenFn | 仅主模拟；玩家默认食性 OMNI（水果蛋糕特判、沃利偏好门禁等适用条件见进食链） | [[reference/components/edible]]、[[reference/components/eater]]；[冬宴接线](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L65-L71)、[fuel 接线](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L38-L42) |
| 组件：`stackable／inventoryitem／tradable／inspectable` | 堆 40；冬宴食物带 tradable（无金值）、fuel 无 tradable | 仅主模拟 | [[reference/components/stackable]]、[[reference/components/tradable]]；[冬宴接线](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L73-L78) |
| 标签：`winter_ornament`＋`winter_ornamentid` | winter_food1～5 进冬之树装饰槽 | 两端可见；容器 itemtestfn 收标 | [[reference/prefabs/wintersfeast-foods]]（同页区分两族）；[itemtestfn](../../../raw/current/scripts/containers.lua#L778-L780) |
| 标签：`fooddrink`／`donotautopick` | 进食"喝"分支；免自动拾取 | 两端标签，消费端在动作与拾取过滤 | [fooddrink](../../../raw/current/scripts/actions.lua#L792)、[donotautopick](../../../raw/current/scripts/simutil.lua#L406-L418) |
| API／数据：`WINTERS_FEAST` 活动门禁 | 主要自然生成与若干奖励的入口前置＋烤炉科技解锁；现存实体（非 burnt 姜饼屋、开餐 buff、盛宴设施）结算不实时查活动 | 世界事件设置 | [事件常量](../../../raw/current/scripts/constants.lua#L845)、[科技档](../../../raw/current/scripts/constants.lua#L1312)、[安装门禁](../../../raw/current/scripts/prefabs/forest.lua#L684-L691) |
| 关联 Prefab：`winter_tree`（及 twiggy／deciduous／palmcone 变体） | 挂饰宿主＋冬宴食物礼物来源 | 活动期生成或栽种；主模拟 | 见 [[reference/prefabs/winter-feast-trees|冬季盛宴树与盛宴树盆]]；[礼物与挂饰](../../../raw/current/scripts/prefabs/winter_tree.lua#L267-L273) |
| 关联 Prefab：`klaus`、`klaus_sack` | 克劳斯与赃物袋分别提供冬宴食物 | 活动期判定 | [[reference/prefabs/klaus_sack#开袋战利品|赃物袋的包裹]]、[袋端打包](../../../raw/current/scripts/prefabs/klaus_sack.lua#L44-L50)。战斗与死亡结算见 [[reference/prefabs/klaus|克劳斯]] |
| 关联 Prefab：`wintersfeastbuff` | 死亡掉节日欢愉的条件宿主 | 主模拟 debuff；由 feasts 组件挂载 | 见 [[reference/prefabs/winter-feast-oven#开餐增益与死亡馈赠|开餐增益与死亡馈赠]]；[掉落监听](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L43-L52)；餐桌侧见 [[reference/components/wintersfeasttable]] |
| 关联 Prefab：`gingerbreadpig／gingerbreadhouse／gingerbreadwarg` | 节日欢愉的主要产出者 | 活动期姜饼猎手启用（forest.lua L684-L687）；现存非 burnt 屋锤拆不实时查活动 | 本页[获取途径](#获取途径wintersfeast-门禁)；完整追猎见 [[reference/prefabs/crumbs]] |
| 关联 Prefab：`wintersfeastoven` | 节日欢愉的唯一配方消费设施 | 活动期科技；18 道冬宴菜与配方口径见已建页 [[reference/prefabs/wintersfeast-foods]] | [科技树接线](../../../raw/current/scripts/prefabs/wintersfeastoven.lua#L177) |
| 资源：`anim/winter_ornaments.zip`／`anim/wintersfeastfuel.zip` | 两族各自的 bank／build | 声明并实际使用 | [冬宴资产](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L1-L4)、[fuel 资产](../../../raw/current/scripts/prefabs/wintersfeastfuel.lua#L1-L4) |

## 常见陷阱与限制

- **误区：wintersfeastfuel 是可以塞火堆的燃料。** 它没有 fuel／fueled 相关组件，塞不进任何燃烧槽；"燃料"只体现在烤炉配方里当第一味材料。想给火堆加燃料请用原燃料类物品。
- **误区：水果蛋糕（Eternal Fruitcake）数值好就吃得下。** 玩家侧被 `PrefersToEat` 特判硬拒（EAT 入口、实际吞咽、FEED 喂人三层都拦）；它只能喂给非玩家食性者，或留着当冬之树挂饰。同时它带 `donotautopick`，自动拾取类逻辑也不会替你捡；龙蝇熔炉的焚烧过滤还专门放行它（[dragonfurnace.lua](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L129-L138)）。
- **误区：这两族和冬宴菜是一回事。** 18 道冬宴菜（berrysauce 等）是另一个注册族：无 edible、以 finiteuses 计 180 份、只被餐桌消耗；本页 9 件冬宴食物中除水果蛋糕外的 8 件普通食性可直食（收益为 edible 基础值）、都上不了餐桌（见[进食链](#进食链)），节日欢愉是烤炉配料。两族互链见 [[reference/prefabs/wintersfeast-foods]]。
- **边界：没有 bait 就没有诱饵吸引。** 本页 10 个注册都没有 `bait` 组件，进不了陷阱诱饵槽，自然也不存在"挂 bait 引鸟"类问题；带 bait 的是冬宴菜。
- **边界：蛋酒是"喝的肉"。** winter_food9 食型 MEAT，除直接喝（带降温偏移，是否生效受当前体温阈值限制）外还能喂鸟笼换蛋——结果随笼中鸟不同：普通鸟换鸟蛋、变异鸟换腐烂的蛋、裂隙变异鸟拒收（见[进食链](#进食链)）；这也是两族里唯一能进鸟笼的注册。
- **未核验**：未运行游戏；wintersfeastbuff 的完整增益曲线与餐桌侧统计归 [[reference/prefabs/wintersfeast-foods]] 的范围；`winter_ornamentid` 在装饰槽位的逐格符号替换只核了 AddDecor 主路径。

## 验证记录

- 整页审阅为 Steam build 26474873。26797476 定向核对「wintersfeastfuel 的真实用途」中的烤炉活动科技，以及「获取途径（WINTERS_FEAST 门禁）」中的树礼物排程、执行与分流。相关 Lua 与所引简中译文两版一致。

- 2026-11-21，Steam build 26474873。核对赃物袋冬宴礼物入口，补齐原有温度及冬之树栽种引文的来源。

- 源码审阅：2026-11-11，Steam buildid 26474873。通读 `prefabs/wintersfeastfood.lua` 全文（foodinfo、assert、MakeFood、注册循环）与 `prefabs/wintersfeastfuel.lua` 全文（OnEaten、fn、组件清单）；核验 edible 三维／温度赋值与构造默认值、`SetTemperatureInBelly` 消费端（edible.lua L202-L208）、水果蛋糕三层拒绝链（eater.lua L304-L310／L200-L205、SGwilson.lua L1235-L1240、actions.lua L2423）、fooddrink 与 donotautopick 消费端、鸟笼收 MEAT 与宿主分流（birdcage.lua L155-L181／L106-L153）、冬之树挂饰资格与礼物两档（winter_tree.lua L267-L273／L331-L356／L393-L401、containers.lua L778-L780）、产出链逐点核验（klaussackloot.lua L83-L88／L127-L131、klaus.lua L550-L555、lootdropper.lua L447-L463、sharkboi.lua L340-L349、gingerbreadpig L15-L19／gingerbreadhouse L20-L25／L61-L68／warg L126-L132 掉落表、wintersfeastbuff.lua L43-L52）、节日欢愉配方与科技（recipes.lua L1424／L1430-L1447、wintersfeastoven.lua L177、constants.lua L1309/L1312、simutil.lua L635-L647）。
- 2026-11-14 外部检视修订复核（R05/R06/R07/R08/R09/R10）：产出范围——姜饼猎手／冬之树惊喜组件安装限活动期而 feasts 组件在判定外（forest.lua L684-L691），ApplyFeastBuff 无活动检查（feasts.lua L57-L77），wintersfeastbuff 死亡馈赠只看剩余时长阈值（wintersfeastbuff.lua L43-L52），gingerbreadhouse onhammered 仅非 burnt 时 DropLoot 且无活动检查（gingerbreadhouse.lua L51-L68、burnable L120-L135）；生物掉落——同一随机数依次比较 GetChance(0.005)／GetChance(0.20) 两道累计门槛，食品基础概率 19.5%（lootdropper.lua L447-L463／L173-L184）；冬之树送礼外层门禁——queuegifting 要求活动＋夜间＋容器非空（winter_tree.lua L504-L514），trygifting 要求范围内至少一人、全带 sleeping 且全员看不见树点，灯饰电池可先关灯重试（winter_tree.lua L449-L502、simutil.lua L541-L550）。dogifting 只处理范围内首位玩家，带组件且距离上次记录至少 4 个世界周期才选好礼物，挂满决定好礼物档，落地包裹后退出循环（winter_tree.lua L382-L446）；鸟笼宿主分流——普通鸟 bird_egg、bird_mutant rottenegg、bird_mutant_rift 只收 LUNAR_SHARDS（birdcage.lua L106-L153／L155-L181）；基础值口径——eater.lua L203-L256 结算链、wormwood.lua L798-L800 生命吸收 0、warly.lua L35-L42 偏好标签与食物记忆、eater.lua L304-L318 偏好门禁挡无偏好标签的节日欢愉。
- 2026-11-15 外部检视修订复核（R16/R17）：鲨鱼男孩——AcceptTest 收鱼条件为无待发奖励、有库存、oceanfish 标签、有 weighable 且**绝对重量 ≥150**（sharkboi.lua L290-L296），OnGivenItem 才按该鱼种重量百分比 ≥ 0.8（tuning.lua L337）选 MAX/MIN 奖励档（L298-L304），绝对重量达标而百分比 <0.8 的鱼会被接受并选 MIN，GiveReward 仅 sketchgiven==nil 且 MAX 档调用特礼（L352-L367），非活动特礼只抛棋子图纸（L333-L338），活动期礼物包＝图纸＋固定鲨鱼饰球＋变格（0.4 基础幸运判定，tuning.lua L9384）＋固定小食、包内小食 1～2 件（L340-L349），MAX_TRADES/MIN_REWARDS/MAX_REWARDS 为 5/1/2（L36-L38）；温度链——eater 结算三维后调 edible OnEaten（eater.lua L270-L281），edible 需 temperaturedelta／temperatureduration 非 0、chill<1 且食用者带 temperature 组件才 SetTemperatureInBelly（edible.lua L201-L208），Temperature 按暖食/冷食当前体温阈值决定偏移是否计入 delta（temperature.lua L94-L101／L417-L423），食物记忆只修正三维、不乘温度。
- 名称核验：`strings.lua` L2745-L2753（WINTER_FOOD1～9）、L2781（WINTERSFEASTFUEL）；`chinese_s.po` 以 msgctxt 定位逐条读 msgstr：小姜饼／糖曲奇饼／拐杖糖／永远的水果蛋糕／巧克力原木蛋糕／李子布丁／苹果酒／热可可／美味的蛋酒／节日欢愉，进食台词 `EAT_FOOD.WINTERSFEASTFUEL`（L24534-L24537）。
- 防复发核对：两族均无 perishable（无腐坏速率／StartPerishing 问题）；10 个注册的 edible 三维全部显式赋值或确认走 0（fuel 的 sanityvalue 留默认 0，非"未设即 10"）；无 bait 组件故无吸引鸟问题；数量与概率区分定义端（tuning）与消费端（lootdropper／warg 等）。
- 游戏运行：未运行；礼物手感、挂饰视觉替换、buff 死亡掉落实况未验证。
- 结构检查：validate_page.py（见交付回报）。

## 相关链接

- 18 道冬宴菜与餐桌：[[reference/prefabs/wintersfeast-foods]]、[[reference/components/wintersfeasttable]]、[[reference/components/feasts]]
- 姜饼追猎与碎屑：[[reference/prefabs/crumbs]]
- 掉落机制：[[reference/components/lootdropper]]

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品索引]]、[[index/reference/prefabs/index|Prefab 索引]]。
