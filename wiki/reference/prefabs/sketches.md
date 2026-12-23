---
title: "雕塑草图与钓具广告（sketch、tacklesketch）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "两族「图纸类」纸张各走一条完全不同的解锁链：50 张雕塑草图（chesspiece_<x>_sketch）交给陶轮后由 craftingstation:LearnItem 记在台子上，拆／烧台子会按记录重发。另有 13 条配方制作草图本体，雕像制作通过 chesspiece_*_builder 配方生成同名中转 Prefab。12 张钓具广告（<tackle>_tacklesketch）用 teacher 组件直接把浮漂或假饵配方写进玩家 builder.recipes，读完即毁。两族都不堆叠、不可燃、可擦成莎纸，且都另有同名通用注册（sketch／tacklesketch）在 scripts 内没有生成点。"
aliases: ["sketch", "tacklesketch", "chesspiece_<x>_sketch", "<tackle>_tacklesketch", "雕塑草图", "钓具广告", "{item}草图", "{item}广告", "chesspiece_anchor_sketch", "锚雕塑草图", "oceanfishingbobber_crow_tacklesketch", "chesspiece_antlion_sketch", "chesspiece_batboss_shadow_sketch", "chesspiece_bearger_mutated_sketch", "chesspiece_bearger_sketch", "chesspiece_beefalo_sketch", "chesspiece_beequeen_sketch", "chesspiece_bishop_sketch", "chesspiece_butterfly_sketch", "chesspiece_carrat_sketch", "chesspiece_catcoon_sketch", "chesspiece_charlie_boss_sketch", "chesspiece_clayhound_sketch", "chesspiece_claywarg_sketch", "chesspiece_crabking_sketch", "chesspiece_daywalker2_sketch", "chesspiece_daywalker_sketch", "chesspiece_deerclops_mutated_sketch", "chesspiece_deerclops_sketch", "chesspiece_dragonfly_sketch", "chesspiece_eyeofterror_sketch", "chesspiece_formal_sketch", "chesspiece_guardianphase3_sketch", "chesspiece_kitcoon_sketch", "chesspiece_klaus_sketch", "chesspiece_knight_sketch", "chesspiece_malbatross_sketch", "chesspiece_manrabbit_sketch", "chesspiece_minotaur_sketch", "chesspiece_moon_sketch", "chesspiece_moosegoose_sketch", "chesspiece_muse_sketch", "chesspiece_pawn_sketch", "chesspiece_rockyboss_shadow_sketch", "chesspiece_rook_sketch", "chesspiece_sharkboi_sketch", "chesspiece_shrouden_sketch", "chesspiece_stalker_sketch", "chesspiece_toadstool_sketch", "chesspiece_twinsofterror_sketch", "chesspiece_vault_pillar_guard_sketch", "chesspiece_wagboss_lunar_sketch", "chesspiece_wagboss_robot_sketch", "chesspiece_warg_mutated_sketch", "chesspiece_wormboss_shadow_sketch", "chesspiece_wormboss_sketch", "chesspiece_yotd_sketch", "chesspiece_yoth_sketch", "chesspiece_yots_sketch", "oceanfishingbobber_ball_tacklesketch", "oceanfishingbobber_canary_tacklesketch", "oceanfishingbobber_goose_tacklesketch", "oceanfishingbobber_malbatross_tacklesketch", "oceanfishingbobber_oval_tacklesketch", "oceanfishingbobber_robin_tacklesketch", "oceanfishingbobber_robin_winter_tacklesketch", "oceanfishinglure_hermit_drowsy_tacklesketch", "oceanfishinglure_hermit_heavy_tacklesketch", "oceanfishinglure_hermit_rain_tacklesketch", "oceanfishinglure_hermit_snow_tacklesketch"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sketch.lua", "prefabs/chesspieces.lua", "recipe.lua", "prefabs/tacklesketch.lua", "components/tacklesketch.lua", "prefabs/sculptingtable.lua", "components/craftingstation.lua", "components/trader.lua", "components/teacher.lua", "components/builder.lua", "components/inventoryitem.lua", "prefabs/sculptures.lua", "prefabs/oceanfishableflotsam.lua", "prefabs/hermitcrab.lua", "prefabs/world.lua", "prefabs/toadstool.lua", "prefabs/antlion.lua", "prefabs/bearger.lua", "prefabs/cookbook.lua", "prefabs/cookingrecipecard.lua", "components/maprecorder.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 雕塑草图与钓具广告（sketch、tacklesketch）

## 快速判断

- 职责与适用：`prefabs/sketch.lua` 用"通用 `sketch` + 50 张 `chesspiece_<x>_sketch`"教**陶轮**认识某座雕像；`prefabs/tacklesketch.lua` 用"通用 `tacklesketch` + 12 张 `<tackle>_tacklesketch`"教**玩家**记住某款浮漂／假饵。查"纸张用掉以后谁记住"看[两条学习链](#关键流程两条学习链)；查"纸类到底哪些消耗"看[纸类消耗与保留](#纸类消耗与保留主章节)。
- 优先使用：要给雕像加"先找到草图才能造"，走陶轮的 `craftingstation:LearnItem`＋`nounlock` 配方；要给玩家加一次性配方解锁，走 `teacher`（与 [[reference/prefabs/blueprints]] 同链），不要用 `craftingstation`。
- 重要副作用：草图交给陶轮后**被销毁**（`trader` 的默认 `deleteitemonaccept = true` 会在 `onaccept` 之前 `item:Remove()`，台子也没有 `inventory` 组件接管），只在 `craftingstation.items/recipes` 里留下 `<x>_sketch` 与配方名的对应；台子被砸／烧时 `dropitems` 按这些名字重新 `SpawnLootPrefab`，所以"拆台能收回草图"实际是新生成的同款。钓具广告则由 `teacher:Teach` 成功时 `Remove`。
- 修改边界：雕塑材料选择、`SCULPTING` 科技与台面成品结算见 [[reference/prefabs/sculptingtable|陶轮]]。浮漂／假饵本体与钓具箱见 [[reference/prefabs/oceanfishing-accessories]]。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sketch`（通用） | `fn`：公共端＋bank/build `blueprint_sketch`、`_named`＋`sketch` 标签、`SetPrefabName("sketch")`、浮水、拾取音 `paper` → 主模拟加 `named`／`inspectable`／`inventoryitem`／`erasablepaper`／`fuel`(15)＋`hauntable`，并暴露 `GetRecipeName`／`GetSpecificSketchPrefab` | **没有 `teacher`**、生成时也不 `SetName`（只有读档分支按旧名反查 `sketchid`）；scripts 内检索 `SpawnPrefab("sketch")` 0 命中，属仅注册。名称键 `STRINGS.NAMES.SKETCH` 是模板 `"{item}草图"`。[工厂](../../../raw/current/scripts/prefabs/sketch.lua#L105-L157)、[注册](../../../raw/current/scripts/prefabs/sketch.lua#L179-L190) |
| `chesspiece_<x>_sketch`（50） | `MakeSketchPrefab(i)` 闭包 → 同 `fn`，按表项写入 `inst.sketchid`、`named:SetName(subfmt(NAMES.SKETCH, {item = NAMES[upper(recipe)]}))`，有 `image` 再 `ChangeImageName` | 固定映射：表项 `{item, recipe = item.."_builder"}`，50 条覆盖棋子／首领／月岛与裂隙首领及哼哼铃虫；`OnSave` 只存 `sketchitem`（item 名），读档按名反查序号。[表](../../../raw/current/scripts/prefabs/sketch.lua#L6-L58)、[实例化](../../../raw/current/scripts/prefabs/sketch.lua#L159-L177) |
| `tacklesketch`（通用） | `fn`：bank/build `blueprint_tackle`、`_named`＋`tacklesketch` 标签、`SetPrefabName("tacklesketch")` → 主模拟加 **`teacher`**（`onteach = OnTeach`）／`named`／`inspectable`／`inventoryitem`／`erasablepaper`／`fuel`(15)＋`hauntable` | 生成时不 `SetName`、也不 `SetRecipe`，所以 `teacher.recipe` 为 nil —— 真被读到时 `teacher:Teach` 会走"recipe == nil → `Remove` + false"分支（白毁）；同样 `SpawnPrefab("tacklesketch")` 0 命中。[工厂](../../../raw/current/scripts/prefabs/tacklesketch.lua#L50-L106)、[注册](../../../raw/current/scripts/prefabs/tacklesketch.lua#L129-L139) |
| `<tackle>_tacklesketch`（12） | `MakeSketchPrefab(i)` → 同 `fn`，写入 `sketchid`、按 `STRINGS.NAMES.TACKLESKETCH`（`"{item}广告"`）拼名、并 `teacher:SetRecipe` | 12 条 = 8 款浮漂（ball／oval／crow／robin／robin_winter／canary／goose／malbatross）＋4 款隐者饵（drowsy／rain／heavy／snow）；读档按 `sketchid` 重设名称与配方。[表](../../../raw/current/scripts/prefabs/tacklesketch.lua#L7-L21)、[实例化](../../../raw/current/scripts/prefabs/tacklesketch.lua#L108-L127) |

**命名核验**：草图名取 `NAMES.SKETCH` 模板＋`NAMES[大写的 recipe 名]`，例如 `CHESSPIECE_ANCHOR_BUILDER`＝"锚雕塑"→"锚雕塑草图"，`CHESSPIECE_WINTERSFEASTBUG_BUILDER` 对应“哼哼铃虫雕塑草图”；广告名取 `NAMES.TACKLESKETCH` 模板＋`NAMES[大写配方名]`，例如 `OCEANFISHINGBOBBER_CROW`＝"黑羽浮漂"→"黑羽浮漂广告"。[草图模板](../../../raw/current/scripts/languages/chinese_s.po#L352239-L352242)、[广告模板](../../../raw/current/scripts/languages/chinese_s.po#L353014-L353017)、[哼哼铃虫雕塑](../../../raw/current/scripts/languages/chinese_s.po#L344210-L344212)、[雕塑名](../../../raw/current/scripts/languages/chinese_s.po#L343614-L343617)

## 注册归属（本页承接）

本页承接 `prefabs/sketch.lua` 与 `prefabs/tacklesketch.lua` 的全部 64 个注册（`sketch.lua` 51＋`tacklesketch.lua` 13）：通用 `sketch`／`tacklesketch` 各 1 个，加下表 50＋12 个具体注册（[草图注册](../../../raw/current/scripts/prefabs/sketch.lua#L179-L192)）。其它页面不再重复登记这些名字；`chesspiece_*_builder` 有 52 条雕像配方，棋子工厂逐项注册同名中转 Prefab，另走 [[reference/prefabs/sculptingtable|陶轮的制作链]]。这批中转实体归棋子工厂，本页登记草图和广告。[雕像配方](../../../raw/current/scripts/recipes.lua#L879-L930)、[中转构造](../../../raw/current/scripts/prefabs/chesspieces.lua#L388-L425)、[棋子工厂返回](../../../raw/current/scripts/prefabs/chesspieces.lua#L429-L438)

**雕塑草图（50，`chesspiece_<x>_sketch`）**

`chesspiece_anchor_sketch`、`chesspiece_antlion_sketch`、`chesspiece_batboss_shadow_sketch`、`chesspiece_bearger_mutated_sketch`、`chesspiece_bearger_sketch`、`chesspiece_beefalo_sketch`、
`chesspiece_beequeen_sketch`、`chesspiece_bishop_sketch`、`chesspiece_butterfly_sketch`、`chesspiece_carrat_sketch`、`chesspiece_catcoon_sketch`、`chesspiece_charlie_boss_sketch`、
`chesspiece_clayhound_sketch`、`chesspiece_claywarg_sketch`、`chesspiece_crabking_sketch`、`chesspiece_daywalker2_sketch`、`chesspiece_daywalker_sketch`、`chesspiece_deerclops_mutated_sketch`、
`chesspiece_deerclops_sketch`、`chesspiece_dragonfly_sketch`、`chesspiece_eyeofterror_sketch`、`chesspiece_formal_sketch`、`chesspiece_guardianphase3_sketch`、`chesspiece_kitcoon_sketch`、
`chesspiece_klaus_sketch`、`chesspiece_knight_sketch`、`chesspiece_malbatross_sketch`、`chesspiece_manrabbit_sketch`、`chesspiece_minotaur_sketch`、`chesspiece_moon_sketch`、
`chesspiece_moosegoose_sketch`、`chesspiece_muse_sketch`、`chesspiece_pawn_sketch`、`chesspiece_rockyboss_shadow_sketch`、`chesspiece_rook_sketch`、`chesspiece_sharkboi_sketch`、
`chesspiece_shrouden_sketch`、`chesspiece_stalker_sketch`、`chesspiece_toadstool_sketch`、`chesspiece_twinsofterror_sketch`、`chesspiece_vault_pillar_guard_sketch`、`chesspiece_wagboss_lunar_sketch`、
`chesspiece_wagboss_robot_sketch`、`chesspiece_warg_mutated_sketch`、`chesspiece_wintersfeastbug_sketch`、`chesspiece_wormboss_shadow_sketch`、`chesspiece_wormboss_sketch`、`chesspiece_yotd_sketch`、`chesspiece_yoth_sketch`、
`chesspiece_yots_sketch`

**钓具广告（12，`<item>_tacklesketch`）**

`oceanfishingbobber_ball_tacklesketch`、`oceanfishingbobber_canary_tacklesketch`、`oceanfishingbobber_crow_tacklesketch`、`oceanfishingbobber_goose_tacklesketch`、`oceanfishingbobber_malbatross_tacklesketch`、`oceanfishingbobber_oval_tacklesketch`、
`oceanfishingbobber_robin_tacklesketch`、`oceanfishingbobber_robin_winter_tacklesketch`、`oceanfishinglure_hermit_drowsy_tacklesketch`、`oceanfishinglure_hermit_heavy_tacklesketch`、`oceanfishinglure_hermit_rain_tacklesketch`、`oceanfishinglure_hermit_snow_tacklesketch`

## 关键流程：两条学习链

**A. 雕塑草图 → [[reference/prefabs/sculptingtable|陶轮]]（站点级，随台子存档）**

1. 草图带 `sketch` 标签，陶轮的 `trader` 用 `abletoaccepttest` 收它：若 `craftingstation:KnowsItem(item:GetSpecificSketchPrefab())` 已为真则返回 `false, "DUPLICATE"`，否则收下；给非草图物品走造型材料分支。[准入](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L156)
2. 收下后 `trader:AcceptGift` 先 `RemoveFromOwner(true)`，再因默认 `deleteitemonaccept = true` 直接 `item:Remove()`，**最后**才调 `onaccept = ongivenitem`——原实体在台子记录它之前就被销毁了。[默认值](../../../raw/current/scripts/components/trader.lua#L25-L30)、[顺序](../../../raw/current/scripts/components/trader.lua#L129-L157)
3. `ongivenitem` 识别 `sketch` 标签转 `AddSketch` → `craftingstation:LearnItem(sketch:GetSpecificSketchPrefab(), sketch:GetRecipeName())`，把"草图 prefab 名"和"配方名"成对写进台子的 `items`／`recipes` 数组；重复项由 `table.contains` 去重。[学习](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L23)、[组件](../../../raw/current/scripts/components/craftingstation.lua#L9-L22)
4. 生效范围：草图对应的 `TECH.LOST` 配方设 `nounlock = true`。`builder:EvaluateTechTrees` 重算时读当前选中陶轮的 `GetRecipes`，将符合条件的配方写入 `station_recipes`。换到尚未收录该图的陶轮才需重新教。丰饶角与烟斗有自带的 `SCULPTING_ONE` 配方，制作仍须满足雕塑科技材料门槛。[两类配方](../../../raw/current/scripts/recipes.lua#L879-L885)、[汇总](../../../raw/current/scripts/components/builder.lua#L276-L299)、[科技材料门槛](../../../raw/current/scripts/components/builder.lua#L621-L626)
5. 存读与回收：台子 `craftingstation:OnSave` 存 `items`／`recipes`；砸台时 `dropitems` 先放 `pickable.product`，再按 `GetItems()` 逐个 `SpawnLootPrefab`（即重新生成草图）；烧毁时同样掉落并 `ForgetAllItems`。[存](../../../raw/current/scripts/components/craftingstation.lua#L86-L104)、[回收](../../../raw/current/scripts/prefabs/sculptingtable.lua#L50-L68)、[烧毁](../../../raw/current/scripts/prefabs/sculptingtable.lua#L172-L188)

**B. 钓具广告 → 玩家（角色存档级，与蓝图同链）**

1. 广告带 `teacher`；`componentactions.teacher` 在 `doer.replica.builder ~= nil` 时挂 `ACTIONS.TEACH`，`ACTIONS.TEACH.fn` 调 `teacher:Teach(target)`——与蓝图逐字同一段代码。[动作](../../../raw/current/scripts/componentactions.lua#L3012-L3016)、[分派](../../../raw/current/scripts/actions.lua#L3261-L3267)
2. `Teach` 依次判 `recipe == nil`／无 `builder`／`KnowsRecipe`／`CanLearn`，通过则 `builder:UnlockRecipe` 写入 `builder.recipes`（+15 理智、推 `unlockrecipe`），再调 `onteach`（广告的 `OnTeach` 推 `learnrecipe` 供客户端刷新），最后 `inst:Remove()`。[Teach](../../../raw/current/scripts/components/teacher.lua#L10-L28)、[onteach](../../../raw/current/scripts/prefabs/tacklesketch.lua#L46-L48)
3. 因此广告解锁是**永久、写在该角色（玩家实体）的 `builder.recipes` 存档里**的，不提升科技等级、也不是账号级（换角色不继承）；完整写回规则见 [[reference/prefabs/blueprints#关键流程学习链与写回主章节]]。

## 纸类消耗与保留（主章节）

同批"纸张类"物品的消耗语义分三种，写页面时不要互相套用：

| 物品族（本批页） | 读/用成功后本体 | 记录落在哪 | 可否重复使用 | 依据 |
|---|---|---|---|---|
| 蓝图 `*_blueprint` | `teacher:Teach` 内 `Remove`（一次性） | 玩家 `builder.recipes`（随玩家存档） | 否 | [Teach](../../../raw/current/scripts/components/teacher.lua#L21-L26) |
| 钓具广告 `*_tacklesketch` | 同上（一次性） | 同上 | 否 | [同组件](../../../raw/current/scripts/components/teacher.lua#L10-L28) |
| 雕塑草图 `chesspiece_*_sketch` | 交给台子即被 `trader` 销毁（`deleteitemonaccept`） | 台子 `craftingstation`（随建筑存档；砸/烧按名字重发草图） | 台子层面否（同款 `DUPLICATE`） | [学习](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L156) |
| 地图卷轴 `mapscroll` | `TeachMap` 成功即 `Remove`；空白卷轴也先删再报 `BLANK` | 合并进读者 `MapExplorer`（不入档为物品） | 否 | [TeachMap](../../../raw/current/scripts/components/maprecorder.lua#L68-L90) |
| 图鉴页 `scrapbook_page` | 教到≥1 条才从堆叠抽 1 移除，没教到保留 | 客户端图鉴数据 | 条件性可再用 | [[reference/prefabs/scrapbook-page]] |
| 食谱卡 `cookingrecipecard` | **不消耗**（只检视描述） | 物品自身 `recipe_name` | 是（可反复看） | [描述](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L20-L35) |
| 烹饪指南 `cookbook` | **不消耗**（只弹界面） | 客户端 `TheCookbook` | 是 | [读](../../../raw/current/scripts/prefabs/cookbook.lua#L6-L8) |

## 获取入口

| 族 | 来源 | 证据 |
|---|---|---|
| 雕塑草图 | 首领／精英击杀表直接给对应草图：蚁狮、蜂后、龙蝇、巨蟹、麋鹿鹅、独眼巨鹿、熊獾、克劳斯、蟾蜍、影怪首领、月岛与裂隙首领等；**毒菌蟾蜍**两形态各 1 条（与蘑菇帽／灯蓝图分开） | [蟾蜍普通](../../../raw/current/scripts/prefabs/toadstool.lua#L88-L98)、[蟾蜍悲惨](../../../raw/current/scripts/prefabs/toadstool.lua#L113-L124)、[蚁狮](../../../raw/current/scripts/prefabs/antlion.lua#L40-L41)、[熊獾](../../../raw/current/scripts/prefabs/bearger.lua#L87-L87) |
| 雕塑草图 | **13 条制作配方**：`chesspiece_anchor_sketch`（旧式 `Recipe`，SEAFARING 页签，`TECH.SEAFARING_TWO`，莎草纸×1）＋`chesspiece_butterfly_sketch`／`chesspiece_moon_sketch`（`TECH.CELESTIAL_THREE`，莎草纸×1）＋10 条 PERDOFFERING 草图（yoth／yots／yotd／manrabbit／catcoon／kitcoon／beefalo／carrat／clayhound／claywarg，幸运金块）；12 条 `Recipe2` 均 `nounlock`、旧式那条按页签科技出现，产物即草图本体 | [anchor](../../../raw/current/scripts/recipes.lua#L672-L672)、[天体两条](../../../raw/current/scripts/recipes.lua#L844-L845)、[供奉十条](../../../raw/current/scripts/recipes.lua#L1105-L1183) |
| 雕塑草图 | 野外 [[reference/prefabs/chess-sculpture-bodies#开采补件和月夜唤醒|棋形大理石棋体]]补好且剩余工作量高于覆层阈值后，可在满月或新月夜间进入挣扎，条件是棋体处于唤醒状态且尚未开始变形。挣扎期间采掘（`MINE`）触发活化，同样已补好且工作量高于覆层阈值的棋体收到 `shadowchessroar` 可直接活化。活化会掉对应草图并推 `ms_unlockchesspiece`。未挣扎时，采尽已补好的棋体会拆回对应部件，首次采开覆层则按覆层掉落表掉大理石。 | [采掘动作](../../../raw/current/scripts/prefabs/sculptures.lua#L273-L279)、[挣扎条件](../../../raw/current/scripts/prefabs/sculptures.lua#L44-L54)、[采掘触发](../../../raw/current/scripts/prefabs/sculptures.lua#L7-L13)、[咆哮门禁](../../../raw/current/scripts/prefabs/sculptures.lua#L138-L142)、[草图发放](../../../raw/current/scripts/prefabs/sculptures.lua#L164-L173)、[覆层掉落表](../../../raw/current/scripts/prefabs/sculptures.lua#L1-L5)、[补件后清表](../../../raw/current/scripts/prefabs/sculptures.lua#L56-L73)、[采尽分支](../../../raw/current/scripts/prefabs/sculptures.lua#L111-L127) |
| 钓具广告 | 漂浮物权重表：`oceanfishingbobber_crow_tacklesketch = 1.0`（黑羽浮漂广告） | [权重](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L38-L49) |
| 钓具广告 | 隐士蟹"重鱼委托"奖励：麻醉／雨天／重量级／雪天四款隐者饵广告 | [发奖](../../../raw/current/scripts/prefabs/hermitcrab.lua#L263-L281) |
| 其余 5 款鸟类广告 | 本 build 只有 `world.lua` 的 prefab 声明（旧档兼容），无法作为获取入口 | [声明](../../../raw/current/scripts/prefabs/world.lua#L241-L247) |

**配方口径。** 上表 13 条配方的产物是草图本体。表中 50 种具名草图各映射到一条 `chesspiece_*_builder` 雕像配方，例如哼哼铃虫雕塑由 `chesspiece_wintersfeastbug_builder` 消耗 2 单位雕塑材料和 2 块石头。另有两条雕像配方为丰饶角与烟斗，自带 `SCULPTING_ONE` 门槛。雕像配方按默认产物名生成同名中转 Prefab，接着交给当前原型机结算或走大理石像的后备路径。`recipes.lua` 内的 `chesspiece_[a-z_]*_sketch` 配方命中 14 行，其中 L625 是注释。`recipes_filter.lua` 将 13 条有效草图配方列入可制作筛选（L445–L446、L700–L787、L1315、L1688）。`tacklesketch` 在 `recipes.lua` 检索 0 命中。[草图映射](../../../raw/current/scripts/prefabs/sketch.lua#L6-L58)、[两条自带及其余雕像配方](../../../raw/current/scripts/recipes.lua#L879-L930)、[默认产物名](../../../raw/current/scripts/recipe.lua#L98)、[中转结算](../../../raw/current/scripts/prefabs/chesspieces.lua#L388-L425)

## 典型接入

### 用陶轮做"找到图纸才解锁"的建筑配方

- 前提与选择：目标配方必须 `nounlock = true`（站点配方）；否则 `builder.station_recipes` 不会收录，交草图也没有可见效果。物品侧要实现 `GetSpecificSketchPrefab()` 与 `GetRecipeName()` 两个方法，并用 `HasTag("sketch")` 让台子识别。
- 生效与撤销：生效靠 `craftingstation:LearnItem` 写台子；撤销只能 `ForgetItem`／`ForgetRecipe`／`ForgetAllItems`（砸台、烧台走的就是后者）。
- 原版依据：陶轮的 `ongivenitem`／`abletoaccepttest` 与 `builder` 的站点配方汇总。[台子](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L156)、[汇总](../../../raw/current/scripts/components/builder.lua#L276-L299)

```lua
-- modmain.lua：自定义"图纸→站点配方"物品挂到陶轮上
AddPrefabPostInit("my_statue_sketch", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:AddTag("sketch")
    inst.GetSpecificSketchPrefab = function(item)
        return "my_statue_sketch" -- 记在台子 items 里的键
    end
    inst.GetRecipeName = function(item)
        return "my_statue_builder" -- 必须是 nounlock 的站点配方
    end
end)
```

- 两项键的注册前提：`GetSpecificSketchPrefab` 返回的字符串必须是一个**已注册的 prefab 名**（砸台时 `dropitems` 会对它 `SpawnLootPrefab`，解析不到就什么都不掉；原版返回的正是 `chesspiece_<x>_sketch` 这个注册名）；`GetRecipeName` 必须返回 `AllRecipes` 里有效且 `nounlock = true` 的配方名（否则 `EvaluateTechTrees` 不会把它收进 `station_recipes`，交了也造不出）。示例里的 `my_statue_sketch`／`my_statue_builder` 都需要你自己注册。用 `Prefab("my_statue_sketch", ...)` 注册草图，用 `Recipe2(..., {nounlock=true})` 注册配方。制作还需注册配方的产物 Prefab。省略 `product` 时，产物沿用配方名 `my_statue_builder`。[配置传入](../../../raw/current/scripts/recipe.lua#L229-L237)、[默认产物](../../../raw/current/scripts/recipe.lua#L98)、[制作生成](../../../raw/current/scripts/components/builder.lua#L723-L727)
- 三条流程自检：**交图**→`LearnItem` 记录一对名字后台子菜单出现该雕像；**重复交同一张**→`abletoaccepttest` 返回 `false, "DUPLICATE"`，物品不收；**拆台**→`dropitems` 按 `GetItems()` 的注册名重发同款草图（新实体），台子记录随之消失。[准入与回收](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L156)、[重发](../../../raw/current/scripts/prefabs/sculptingtable.lua#L50-L58)

## 常见陷阱与限制

- **两族不是同一条链**：草图走 `trader`＋`craftingstation`（站点级、随建筑、需在台边），广告走 `teacher`＋`builder.recipes`（玩家级、随玩家、随时可造）。把草图文案写成"学会配方后在任何地方都能造"会与 `station_recipes` 的重算逻辑矛盾。[对照](../../../raw/current/scripts/components/builder.lua#L276-L299)
- **通用 `sketch`／`tacklesketch` 是空壳**：两者生成时既不设名称也不设配方（草图连 `teacher` 都没有），scripts 内检索 `SpawnPrefab("sketch")`／`SpawnPrefab("tacklesketch")` 均 0 命中；不要把它们当"通用图纸"来举例。[草图工厂](../../../raw/current/scripts/prefabs/sketch.lua#L137-L157)、[广告工厂](../../../raw/current/scripts/prefabs/tacklesketch.lua#L82-L100)
- **"拆台能拿回原草图"只对一半**：原实体在 `onaccept` 之前就被 `trader` 销毁（默认 `deleteitemonaccept = true`，台子无 `inventory` 组件可接管），砸台时 `dropitems` 是按 `craftingstation:GetItems()` 的名字**新生成**同款草图——数量对、实体不是原来那张。[销毁](../../../raw/current/scripts/components/trader.lua#L143-L152)、[回收](../../../raw/current/scripts/prefabs/sculptingtable.lua#L50-L58)
- **不可堆叠、不可燃、可擦**：两族 `fn` 组件段都没有 `stackable`，也没有 `MakeSmallBurnable`／`MakeSmallPropagator`（只有 `fuel`＝15，可当燃料但自身不着火），都挂 `erasablepaper`→制图桌可得 1 张莎纸。否定断言的检索范围：`prefabs/sketch.lua` 与 `prefabs/tacklesketch.lua` 的全部 `AddComponent`／`Make*` 调用。[草图组件段](../../../raw/current/scripts/prefabs/sketch.lua#L137-L149)、[广告组件段](../../../raw/current/scripts/prefabs/tacklesketch.lua#L83-L95)
- **草图映射至雕像的 `<item>_builder` 配方。** `GetRecipeName` 读取 `recipe` 字段，该键也供草图工厂组合显示名。实际做像时生成同名中转实体，后续见 [[reference/prefabs/sculptingtable|陶轮]]。[配方映射](../../../raw/current/scripts/prefabs/sketch.lua#L97-L102)、[草图命名](../../../raw/current/scripts/prefabs/sketch.lua#L159-L175)、[中转注册](../../../raw/current/scripts/prefabs/chesspieces.lua#L400-L425)
- **`components/tacklesketch.lua` 是死代码**：该组件会 `LearnItem` 到 `target.components.craftingstation` 并 `Remove` 自身，但 `prefabs/tacklesketch.lua` 里对应 `AddComponent` 被注释掉，实际链路走 `teacher`；改行为别去改这个组件。[组件](../../../raw/current/scripts/components/tacklesketch.lua#L13-L18)、[注释](../../../raw/current/scripts/prefabs/tacklesketch.lua#L82-L83)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。新增哼哼铃虫雕塑草图后共有 50 张具名草图、52 条雕像配方。制作草图本体的配方仍有 13 条。仅静态核对，未实机测试。
- 源码审阅：2026-11-16，Steam buildid 26474873。逐行实读 `sketch.lua`／`tacklesketch.lua`／`components/tacklesketch.lua`／`sculptingtable.lua` 相关段全文与 `craftingstation`／`trader`／`inventoryitem:RemoveFromOwner`／`teacher` 全文，`builder` 的站点配方汇总段、`sculptures` 的 `Reanimate`、`oceanfishableflotsam` 权重表、`hermitcrab` 重鱼奖励、`world.lua` 声明、`recipes.lua` 的 `chesspiece_*_builder` 段、13 条草图配方（L672／L844-L845／L1101-L1179）与 `recipes_filter.lua` 的对应筛选行、`trader` 的 `deleteitemonaccept` 默认值与 `AcceptGift` 顺序、`sculptures` 的 `CheckMorph`／`onworked`／`onshadowchessroar` 三处触发、`chinese_s.po` 的模板与示例名；49／12 两个数字用运行时注册清单计数核对。 同版核对 51 条雕像配方、51 个中转注册的实际工厂及 49 个具名草图的配方映射。
- 未覆盖项：50 张草图与首领掉落表的完整一一对应（只核验代表项）；13 条草图配方在具体站点菜单的可见条件（站点提供的科技等级与过滤）未逐站点核验；`Sculpting` 科技门槛的全部来源；静态雕像的其他掉落分支；钓具广告配方在钓鱼页签的可见条件。
- 游戏运行：未运行。

## 相关链接

- 钓具本体与获取：[[reference/prefabs/oceanfishing-accessories]]
- 草图掉落与毒菌蟾蜍：[[reference/prefabs/cave-drops]]、[[reference/prefabs/boss-parts]]
- 雕塑成品见 [[reference/prefabs/chesspiece-sculptures|基础棋子雕塑]]、[[reference/prefabs/chesspiece-event-sculptures|动物、节庆与装饰棋型]]、[[reference/prefabs/chesspiece-boss-sculptures|巨兽雕塑与变异款]]、[[reference/prefabs/chesspiece-late-game-sculptures|洞穴、裂隙与后期首领造型雕塑]]。
- 学习链主章节：[[reference/prefabs/blueprints#关键流程学习链与写回主章节]]
- 站点与组件：[[reference/components/craftingstation]]、[[reference/components/trader]]、[[reference/components/teacher]]、[[reference/components/erasablepaper]]
- 同批同伴页：[[reference/prefabs/cookbook-and-recipe-cards]]、[[reference/prefabs/mapscroll]]、[[reference/prefabs/scrapbook-notes]]

- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
