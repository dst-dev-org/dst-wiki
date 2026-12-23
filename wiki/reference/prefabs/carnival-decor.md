---
title: "微型树与光线捕捉器（carnivaldecor_plant、carnivaldecor_banner）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华两件可部署摆件（微型树、光线捕捉器）与各自的部署包、放置预览共 6 个注册：结构本体纯装饰、无交互，装饰值 24 进广场计分，锤 1 下播 collapse_small 并返还 1 个同款套装、拆解魔杖按配方返还 1 个套装；被点燃烧尽后走 DefaultBurntFn，**只有在地面**才生成 1 个 ash、海面不掉落，随后实体消失，不留烧焦壳也不返套装（四族 Make*Burnable 都没传 structure=true）；本页同时承载 MakeDeployableKitItem 部署包的共同口径（堆叠只作用于包本体、燃料值 15 秒／自身燃烧 10 秒、落水漂浮、部署与两条返还链）。"
aliases: ["carnivaldecor_plant", "carnivaldecor_banner", "carnivaldecor_plant_kit", "carnivaldecor_banner_kit", "carnivaldecor_plant_kit_placer", "carnivaldecor_banner_kit_placer", "微型树", "光线捕捉器", "鸦年华摆件", "嘉年华装饰套装", "可部署套装", "部署包"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_decor.lua", "prefabs/carnival_plaza.lua", "prefabs/carnival_prizebooth.lua", "prefabs/carnival_host.lua", "prefabs/carnival_crowkid.lua", "stategraphs/SGcarnival_crowkid.lua", "prefabutil.lua", "standardcomponents.lua", "components/lootdropper.lua", "components/carnivaldecor.lua", "entityscript.lua", "main.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 微型树与光线捕捉器（carnivaldecor_plant、carnivaldecor_banner）

## 快速判断

- 职责与适用：一件文件里 2 个装饰结构 × 3 种形态（结构／部署包／放置预览）＝6 个注册，全部由 `decor_defs` 表驱动循环生成。结构是**纯装饰**：无容器、无交互动作，但挂了 `lootdropper`——销毁／取回只有**两条**返还路径：锤击（`HAMMER_LOOT_PERCENT` 0.5，数量 1 向上取整后仍是 1 个同款套装）、拆解魔杖（按配料全额，1 个套装）；**烧毁不在其中**——本族 `MakeMediumBurnable(inst)` 未传第 4 参 `structure=true`，烧尽走 `DefaultBurntFn`，**落点在地面**时才掉 1 个 `ash`（`IsOceanAtPoint` 为真则不生成），随后实体直接消失，不返套装（两条链的差别见[部署包共同口径](#部署包共同口径)）；装饰值 24 由 `carnivaldecor` 组件进广场计分。适用需求：查"嘉年华摆件怎么装配""可部署套件锤掉怎么返还""同族装饰包有哪些共性与差异"。[定义表](../../../raw/current/scripts/prefabs/carnival_decor.lua#L2-L17)、[循环注册](../../../raw/current/scripts/prefabs/carnival_decor.lua#L128-L133)、[lootdropper](../../../raw/current/scripts/prefabs/carnival_decor.lua#L85)
- 优先使用：查包工厂的统一行为（参数位、包侧组件、部署与返还、堆叠语义）看[部署包共同口径](#部署包共同口径)——该节是 `prefabutil.MakeDeployableKitItem` 的工厂通则入口，本批四个装饰页与广场页各自只记自己的传参差异，广场页的用例见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物（本组差异）]]；查本体形态、随机造型与存档看[注册与构造](#注册与构造)；查装饰值怎样被计分器读取看 [[reference/components/carnivaldecor]]。
- 重要副作用：部署时包被换成结构、结构随后自行随机造型并播 `place_<n>`；锤 1 下先播 `collapse_small`（材质 wood）再返还 **1 个同款套装**（返还来自 `DeconstructRecipe`）。包本体有两个不同的"秒数"：`fuelvalue = TUNING.SMALL_FUEL`＝**15 秒是燃料值**（当燃料投入火源可供能 15 秒），自身被点燃的燃烧时长是 **10 秒**（工厂调 `MakeSmallBurnable` 未传时长，走该 helper 默认 10 秒）；包因传了 `floatable_data` 而**落水漂浮、不沉底**。[锤击闭包](../../../raw/current/scripts/prefabs/carnival_decor.lua#L19-L26)、[返还配方](../../../raw/current/scripts/recipes.lua#L1583-L1584)、[燃料值](../../../raw/current/scripts/tuning.lua#L1684)、[燃烧时长](../../../raw/current/scripts/standardcomponents.lua#L166-L173)
- 修改边界：售价与活动期门槛都不在本体——套装走 `CARNIVAL_PRIZESHOP_ONE` 的 24 张奖票配方，**卖家是奖品摊位**（`carnival_prizebooth`），配方本身不读事件状态；活动期只决定**活动外构造的宿主会不会留下**：良羽鸦宿主在非活动期构造即自删，新世界因此拿不到这两样；已存在的宿主不会因活动结束被这条删掉（见[活动期与货源](#活动期与货源)）；本文件第 48 行读了一次 `IsSpecialEventActive(SPECIAL_EVENTS.CARNIVAL)`，结果未被任何分支使用，**结构构造没有活动期判断**。[未用变量](../../../raw/current/scripts/prefabs/carnival_decor.lua#L45-L48)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivaldecor_plant`（微型树，结构） | `make_decor` 造 `Prefab(prefabname, fn, assets, prefabs)` → `common_fn(data)`：Transform／AnimState／SoundEmitter／Network → `SetDeploySmartRadius(DEPLOYSPACING_RADIUS.DEFAULT/2)` → `MakeObstaclePhysics(0.25)` → bank/build 同名 → 打 `carnivaldecor`＋`structure` → SetPristine → 主模拟：随机造型 → inspectable／lootdropper／carnivaldecor(24)／workable(HAMMER 1 下)／`MakeMediumBurnable`＋`MakeMediumPropagator`／OnSave-OnLoad／监听 `onbuilt` | 类别 `building`；`physics_radius = 0.25` 是表驱动，两件摆件同值。[定义](../../../raw/current/scripts/prefabs/carnival_decor.lua#L4-L9)、[工厂](../../../raw/current/scripts/prefabs/carnival_decor.lua#L45-L108)、[Prefab 注册](../../../raw/current/scripts/prefabs/carnival_decor.lua#L110-L122) |
| `carnivaldecor_banner`（光线捕捉器，结构） | 同上，只换 bank/build 与名称 | 两件差异只有 bank/build 与名称键；`num_anims＝3`、`sound_place＝summerevent/decor/place` 共用。[定义](../../../raw/current/scripts/prefabs/carnival_decor.lua#L11-L16) |
| `carnivaldecor_plant_kit`／`carnivaldecor_banner_kit`（套装，物品） | `MakeDeployableKitItem(name.."_kit", prefabname, bank, build, "kit_item", nil, {size="small", scale=1.1}, nil, {fuelvalue=TUNING.SMALL_FUEL}, nil, TUNING.STACK_SIZE_LARGEITEM)`：第 6 位 `assets` 传 nil、第 10 位 `deployable_data` 传 **nil**（走工厂默认部署回调、无 deployspacing、无包侧 OnSave） | 类别 `item`；堆叠上限取 `TUNING.STACK_SIZE_LARGEITEM`＝**10**；动画名 `kit_item`。[注册](../../../raw/current/scripts/prefabs/carnival_decor.lua#L131)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L81) |
| `carnivaldecor_plant_kit_placer`／`carnivaldecor_banner_kit_placer` | `MakePlacer(name.."_kit_placer", bank, build, "kit_item", …, placer_postinit_fn)`，`placer_postinit_fn` 只设 `deployhelper_key = "carnival_plaza_decor"` | 仅放置预览；该 key 被广场的 deployhelper 过滤器放行，用于显示装饰半径环（[过滤器](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L383)、[环判定](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L287-L295)）。[注册](../../../raw/current/scripts/prefabs/carnival_decor.lua#L124-L132) |

名称经简中 `.po` 精确键核验：`CARNIVALDECOR_PLANT`＝微型树、`CARNIVALDECOR_PLANT_KIT`＝微型树套装、`CARNIVALDECOR_BANNER`＝光线捕捉器、`CARNIVALDECOR_BANNER_KIT`＝光线捕捉器套装。结构端没有 `SetPrefabNameOverride`，显示名由 `SetPrefabName` 落成 `STRINGS.NAMES[<prefab 大写>]`。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342989-L342997)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342879-L342887)、[名字来源](../../../raw/current/scripts/entityscript.lua#L840-L843)

**注册名写法**：文件名是 `carnival_decor.lua`（carnival 后有下划线），注册名却是 `carnivaldecor_plant`／`carnivaldecor_banner`（连写）；同目录 `carnivaldecor_*.lua` 三个文件是**另一组入口**，不来自本文件（见[常见陷阱与限制](#常见陷阱与限制)）。

本文件第 4 个 `Prefab` 实参写的是全局 `prefabs`，而该全局在 `main.lua` 被显式置 nil（源码注释说明是为容忍脚本漏写 local），因此这两件摆件**没有依赖声明**——不是笔误可读成"有依赖表"。[全局置 nil](../../../raw/current/scripts/main.lua#L305)

## 部署包共同口径

`MakeDeployableKitItem(name, prefab_to_deploy, bank, build, anim, assets, floatable_data, tags, burnable, deployable_data, stack_size, PostMasterSimfn)` 是 `prefabutil` 包工厂的**工厂通则入口**（参数位、包侧组件、堆叠、部署与返还链）。本节只写通则，本批四个装饰页与广场页各自只记自己的传参差异——广场页的用例见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物（本组差异）]]。工厂行为如下（[工厂](../../../raw/current/scripts/prefabutil.lua#L76-L176)、[默认部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L74)）：

| 环节 | 已核验行为 | 证据 |
|---|---|---|
| 包侧装配（pristine 前） | `MakeInventoryPhysics` → bank/build/anim → `floatable_data` 非空即 `MakeInventoryFloatable(size, y_offset, scale)` → 可选 tags → **恒加 `deploykititem`** → 可选 custom_candeploy／usedeployspacingasoffset／common_postinit → SetPristine（客户端到此为止） | [工厂前段](../../../raw/current/scripts/prefabutil.lua#L82-L118) |
| 包侧装配（主模拟） | 可选 `MakeSmallBurnable`＋`MakeSmallPropagator`（由 `burnable` 非空触发，**不读 burnable 里的时长**）→ inspectable → inventoryitem（`floatable_data` 为空时才 `SetSinks(true)`）→ **仅在传入 `stack_size` 时**加 `stackable` 并设 `maxsize` → deployable（`ondeploy` 默认 `deployablekititem_ondeploy`）→ 可选 `SetDeployMode`／`SetDeploySpacing`／`restrictedtag`／`SetUseGridPlacer`／`SetDeployTossSymbolOverride` → 可选 `fuel`（`burnable.fuelvalue`）→ 可选 `master_postinit` → `MakeHauntableLaunch` → 可选 `PostMasterSimfn` → 挂 `OnSave`／`OnLoad`（取自 `deployable_data`，未传则为 nil） | [工厂后段](../../../raw/current/scripts/prefabutil.lua#L120-L172) |
| 依赖声明 | 工厂末端把 `{prefab_to_deploy}` 作为 `Prefab` 第 4 参，保证结构名可生成 | [返回](../../../raw/current/scripts/prefabutil.lua#L174-L175) |
| 部署 | 默认回调：`SpawnPrefab(inst._prefab_to_deploy, linked_skinname, skin_id)` → 落点 `SetPosition` → 对**结构**推 `onbuilt`，载荷 `{builder, pos, rot, deployable = 包}` → 包自删；结构名缺失时包不删除 | [部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L74) |
| 销毁与返还（锤击） | 结构锤击闭包：`collapse_small`＋`SetMaterial("wood")` → `lootdropper:DropLoot()` → `Remove()`；返还物来自 `DeconstructRecipe("<结构>", {<同款套装>×1})`——`lootdropper.droprecipeloot` 默认 **true**，取 `AllRecipes[结构名]` 后按 `ceil(数量 × HAMMER_LOOT_PERCENT 0.5)` 结算，本族数量 1 → 向上取整得 **1 个套装** | [锤击](../../../raw/current/scripts/prefabs/carnival_decor.lua#L19-L26)、[默认值](../../../raw/current/scripts/components/lootdropper.lua#L14)、[取配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L148)、[配比常量](../../../raw/current/scripts/tuning.lua#L155) |
| 烧毁（不返还） | 四族都调 `MakeMediumBurnable(inst)` 或 `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`，**第 4 参 `structure` 一律未传**，故 `SetOnBurntFn((structure and DefaultBurntStructureFn) or DefaultBurntFn)` 选中后一支：烧尽时先判 `TheWorld.Map:IsOceanAtPoint`，**只有地面**才生成 1 个 `ash`（海面判定为真则不生成任何掉落），然后 `inst:Remove()`；**从不加 `burnt` 标签**、不保留烧焦壳、不经 `lootdropper`。燃烧时长按 helper 分三档：包本体 10 秒（工厂调 `MakeSmallBurnable` 未传时长）、摆件与游乐设施结构 20 秒（`MakeMediumBurnable` 默认档）、雕像与夜灯结构显式 7.5 秒（`TUNING.SMALL_BURNTIME`）——这三档只覆盖本批四族，不代表全部 B31 条目。因此 `BURNT_HAMMER_LOOT_PERCENT`（0.25）与「`burnt` 且 40% 投 charcoal」两段在本批四族是死代码；即便趁燃烧中锤击，`burnt` 仍为假，只走 0.5 档返 1 个。要保留烧焦壳的结构必须显式传 `structure = true` | [摆件](../../../raw/current/scripts/prefabs/carnival_decor.lua#L95-L96)、[蛋骑](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L202-L203)、[雕像](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L225-L226)、[夜灯](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L148-L149)、[选择器](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[structure=true 对照](../../../raw/current/scripts/prefabs/anchor.lua#L106) |
| 销毁与返还（拆解魔杖） | 拆解魔杖的 `destroystructure` 直接遍历 `recipe.ingredients` 生成掉落：`ingredient_percent = ((finiteuses 百分比) or (带 inventoryitem 的 fueled 百分比) or (带 inventoryitem 的 armor 百分比) or 1) / recipe.numtogive`（有限耐久那一支另带守卫 `not FunctionOrValue(recipe.decon_ignores_finiteuses, target)`：配方声明忽略耐久时该支不成立，回落到后面的分支或 1.0；本批目标无 `finiteuses`，该守卫不影响返还数字；`numtogive` 默认 1），每条配料数量取 `max(1, ceil(amount × ingredient_percent))`，其中 `amount == 0` 直接取 0、名字以 `gem` 结尾且非 `precious*gem` 的配料整条跳过；**不走** `HAMMER_LOOT_PERCENT` 的 0.5 折扣，故本族（目标结构无 finiteuses／fueled／armor，`numtogive` 默认 1）按 1.0 全额返还 1 个套装；掉落由该文件自带的局部 `SpawnLootPrefab` 推送 `on_loot_dropped`，**不推** `loot_prefab_spawned`（因此依赖后者的造型回写不生效）。仅主模拟，目标须在 `AllRecipes` 且无 `no_deconstruction`，施法者带 `canonlyuseonrecipes` | [注册](../../../raw/current/scripts/prefabs/staff_common.lua#L786-L792)、[百分比](../../../raw/current/scripts/prefabs/staff_common.lua#L644-L649)、[逐条配料与两个特例](../../../raw/current/scripts/prefabs/staff_common.lua#L663-L674)、[掉落推送](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)、[使用门禁](../../../raw/current/scripts/components/spellcaster.lua#L191)、[numtogive 默认](../../../raw/current/scripts/recipe.lua#L133) |

- **堆叠只对包本体**：`stack_size` 是工厂第 11 个形参，不传就不加 `stackable`；结构侧从不加 `stackable`。本页两件的包取 `TUNING.STACK_SIZE_LARGEITEM`＝10，因此**同款套装最多 10 个一叠，摆件本体永不堆叠**。
- **"可作燃料"也是包本体属性，但要区分两个秒数**：`{fuelvalue = TUNING.SMALL_FUEL}` 既触发 `MakeSmallBurnable`，又给包挂 `fuel` 组件——**15 秒是燃料值**（seg_time × 0.5）；包自身被点燃后烧多久是另一回事，工厂调用 `MakeSmallBurnable(inst)` **没有传时长**，按该 helper 的默认值 **10 秒**。`TUNING.SMALL_BURNTIME`＝7.5 秒在本批内只有 figure／lamp 结构显式传入（摆件／蛋骑的 Medium 档不传时长，走 20 秒默认）；但它并非"结构专属"，全仓非结构物品也会显式传同一常量（如橡果 [小火可燃](../../../raw/current/scripts/prefabs/acorn.lua#L116-L119)）。结构侧另有自己的 `MakeMediumBurnable`／`MakeSmallBurnable`。
- **漂浮只在包上**：`floatable_data` 非空使 `SetSinks(true)` 被跳过，包落水走 `floater`；结构是地面实体，无此分支。[漂浮实现](../../../raw/current/scripts/standardcomponents.lua#L1565-L1580)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`carnivaldecor` | 主模拟挂载并设 `value = 24`；组件构造即加 `carnivaldecor` 标签，并按半径把自身登记进附近 `carnivaldecor_ranker` 计分器 | 仅主模拟；登记延迟 0 拍、跳过 `POPULATING` 与"站在平台上的实体" | [[reference/components/carnivaldecor]]；[赋值](../../../raw/current/scripts/prefabs/carnival_decor.lua#L87-L88) |
| 组件：`workable` | `ACTIONS.HAMMER`、1 下、`SetOnFinishCallback(onhammered)`；无 `SetWorkLeft` 之外的修复／拆解入口 | 主模拟 | [workable](../../../raw/current/scripts/prefabs/carnival_decor.lua#L90-L93) |
| 组件：`lootdropper` | 未显式 `SetLoot`，只靠 `droprecipeloot` 走返还配方，按 `ceil(数量 × HAMMER_LOOT_PERCENT 0.5)` 结算得 1 个套装；本批这四族（摆件／游乐／雕像／夜灯）的结构不带 `burnt` 标签——椅族与喜庆灯柱显式传了 `structure=true`，不在此列——烧尽即 `Remove`，地面掉 1 个 `ash`、海面不掉，故 `burnt` 分支（0.25 档＋40% charcoal）在本批四族不可达 | 主模拟 | [lootdropper](../../../raw/current/scripts/prefabs/carnival_decor.lua#L85)、[烧焦分支](../../../raw/current/scripts/components/lootdropper.lua#L237-L254)、[标签来源](../../../raw/current/scripts/standardcomponents.lua#L52-L53)、[椅族反例](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L329-L332)、[灯柱反例](../../../raw/current/scripts/prefabs/lantern_posts.lua#L356-L359) |
| 组件：`burnable`／`propagator` | `MakeMediumBurnable`＋`MakeMediumPropagator`（不传时长，走该 helper 默认值） | 主模拟 | [可燃](../../../raw/current/scripts/prefabs/carnival_decor.lua#L95-L96) |
| 组件：`inspectable` | 仅默认构造，无 `getstatus`／`nameoverride`；检视名就是 prefab 名 | 主模拟、两件摆件一致 | [inspectable](../../../raw/current/scripts/prefabs/carnival_decor.lua#L84) |
| API：`inst.shape`／`num_anims` | 主模拟 `math.random(num_anims)` 选 1–3，`place_<n>`／`idle_<n>` 换动画；`OnSave` 只存 `shape`，`OnLoad` 仅在存档值与自己不同时重播 idle | 造型只影响外观，不影响任何玩法数值；**包不带造型**（对比 [[reference/prefabs/carnivaldecor-figure#盲盒造型闭环]]） | [造型](../../../raw/current/scripts/prefabs/carnival_decor.lua#L74-L82)、[存读档](../../../raw/current/scripts/prefabs/carnival_decor.lua#L38-L43)、[部署表现](../../../raw/current/scripts/prefabs/carnival_decor.lua#L28-L32) |
| API：`deployhelper_key = "carnival_plaza_decor"` | 放置预览侧登记 key，广场 `deployhelper:AddKeyFilter` 放行后显示装饰半径辅助环 | 仅放置预览实体 | [prefab 侧](../../../raw/current/scripts/prefabs/carnival_decor.lua#L124-L126)、[广场侧](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L383) |
| 关联 Prefab：`carnival_plaza` | 广场是 `carnivaldecor_ranker` 宿主，读本页 24 点装饰值换算等级 | 广场套件由良羽鸦宿主售出；宿主的活动期判断只在构造段（非活动期构造即自删），已存在的宿主不因活动结束被删 | [[reference/prefabs/carnival-plaza#广场树的装饰等级|广场树的装饰等级]]；[宿主](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L367-L400)、[构造门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214) |
| 关联 Prefab：`collapse_small` | 锤击时按 wood 材质生成，仅表现 | 主模拟 | [生成点](../../../raw/current/scripts/prefabs/carnival_decor.lua#L20-L22) |
| 资源：`anim/carnivaldecor_plant.zip`、`anim/carnivaldecor_banner.zip` | bank 与 build 同名，`make_decor` 为同一名声明两条 `Asset("ANIM")`（结构与包共用同一 bank/build） | 包另用 `kit_item` 动画 | [assets](../../../raw/current/scripts/prefabs/carnival_decor.lua#L115-L119)、[包](../../../raw/current/scripts/prefabs/carnival_decor.lua#L131) |

## 活动期与货源

"活动期"只决定**活动外构造的宿主会不会留下**，不约束已建成的摆件本身，也不是按"拿到过几次"判断。三层要分开看，不要把"活动结束后来源已断"当成通则：

| 层面 | 已核验事实 | 证据 |
|---|---|---|
| 宿主初始取得 | 良羽鸦 `carnival_host` 在非活动期构造时直接 `DoTaskInTime(0, inst.Remove)`，不会留在世界里继续卖广场／摊位套件；广场的激活入口、乌鸦生成器与事件登记也整段挂在 `IsSpecialEventActive` 分支内 | [宿主自删](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)、[广场分支](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L421) |
| 本设施自身门禁 | 本页两件摆件构造期不读活动状态（第 48 行那次调用没有分支使用），装饰值计分、锤击与拆解返还都与活动状态无关 | [未用变量](../../../raw/current/scripts/prefabs/carnival_decor.lua#L45-L48) |
| 活动后仍存在的来源 | **商家**：已建好的 `carnival_prizebooth` 不读活动状态，只挂常驻的 `CARNIVAL_PRIZESHOP` prototyper 树。**货品**：`carnivaldecor_plant_kit`／`carnivaldecor_banner_kit` 的 24 张奖票配方全部 `nounlock=true`、无事件判断。两者都在时，活动结束后仍能在摊位买到摆件套装。**另一条独立来源**是投喂：世界里现存的小乌鸦通过零食门禁（`has_snack` 为空、物品为 `corn_cooked`（爆米花）或 `carnivalfood_corntea`（玉米泥））后，`give_reward` 的 `DropRewards` 直接 `SpawnPrefab` 3–8 张奖票与 1 枚代币——这是**投喂奖励**，既不是摊位购买，也不是小游戏结算；它观赛时另会投出**单张**奖票。非活动期生成的个体 `ShouldFlyAway` 为真，带飞离倾向（取 GOHOME 进 `flyaway`，2 秒后自删），能否还留在世界里、能不能喂到都不确定 | [摊位挂树](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L131-L135)、[套装配方](../../../raw/current/scripts/recipes.lua#L1203-L1217)、[投喂门禁](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L29-L37)、[爆米花简中名](../../../raw/current/scripts/languages/chinese_s.po#L344445-L344447)、[玉米泥简中名](../../../raw/current/scripts/languages/chinese_s.po#L343000-L343002)、[投喂奖励](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L16-L37)、[观赛投掷](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L187)、[应飞走](../../../raw/current/scripts/prefabs/carnival_crowkid.lua#L109)、[飞离即自删](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L245-L270) |

结论：既不能说"活动结束后必无货源"，也不能说"一定还有"——取决于世界里是否留着摊位、是否还有小乌鸦；能确定的是**摆件本体在活动结束后照常工作**（计分、锤击返还、拆解返还都不看事件状态）。

## 常见陷阱与限制

- **误区：`carnival_decor.lua` 与 `carnivaldecor_*.lua` 是同一组注册**——前者返回 `carnivaldecor_plant`／`carnivaldecor_banner` 的"结构＋套装＋预览"六件，后者是蛋骑、雕像、夜灯三组独立入口（本批另三页）。文件名里的下划线位置不能用来推断注册名。
- **误区：结构也跟着堆叠上限走**——`TUNING.STACK_SIZE_LARGEITEM` 只写在工厂第 11 参，作用于**包本体**；部署出的摆件没有 `stackable` 组件。
- **边界：造型不从包继承，但"带造型"不等于"跳过抽取"**——本页两件的包侧没有 `shape` 字段，结构构造期在 `fn` 里先随机一次（`math.random(num_anims)`），这套抽样随部署必然发生。想保留造型要像雕像那样另写 `deployable_data.OnSave/OnLoad` 与 `onbuilt` 读取：结构**仍是先抽一次**，再由 `onbuilt` 拿套装存值调用 `SetShape(inst, 值)` 覆盖，值相同则早退（不重播）。并且只有**锤击**会经 `loot_prefab_spawned` 把造型写回套装（拆解魔杖不推该事件，返还的盒子不带造型，重放时构造期抽样直接生效，可能与拆前相同也可能不同）。[雕像做法](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L139-L144)、[构造期抽样](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L209-L213)、[早退](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L121-L126)、[包侧存取](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L253-L264)、[回写监听](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L164-L168)
- **边界：锤击返 1 个是取整结果，不是配比 1.0**——`HAMMER_LOOT_PERCENT = 0.5`，本族配方数量为 1，`ceil(0.5) = 1`；若把配方数量改成 2，锤一下只返 1 个。**拆解魔杖不受这个折扣**：它按配料数量 × `ingredient_percent` 结算（本族目标无 finiteuses／fueled／armor，`numtogive` 为 1，即 1:1），配方数量改成 2 就返 2 个。
- **边界：烧掉不是"烧焦后仍可锤"，而是直接消失**——四族 `Make*Burnable` 都没传 `structure=true`，`SetOnBurntFn` 因而选中 `DefaultBurntFn`：烧尽时先按 `IsOceanAtPoint` 判地面，**地面**才生成 1 个 `ash`、**海面一个也不掉**，随后 `inst:Remove()`，不加 `burnt` 标签、不留烧焦动画，`lootdropper` 根本不会被调用；所以既没有"烧焦后锤击仍返 1 个"，也没有 40% charcoal，两条返还链（锤击／拆解魔杖）都不会在烧毁时触发。只有显式传 `structure=true` 的结构（如船锚）才走 `DefaultBurntStructureFn` 保留烧焦壳。[选择器](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[对照](../../../raw/current/scripts/prefabs/anchor.lua#L106)
- **边界：本体没有活动期门禁，但"活动后有没有货源"要看宿主与摊位**——本文件那次 `IsSpecialEventActive` 的结果没有被任何分支使用，摆件自身不读活动状态；能拿到套装的三条路要分开算（宿主初始取得／本设施自身／活动后仍存在的来源，见[活动期与货源](#活动期与货源)），不要写成"活动结束即断供"。[未用变量](../../../raw/current/scripts/prefabs/carnival_decor.lua#L48)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnival_decor.lua`（135 行）全文；包工厂 `prefabutil.lua` 第 76–176 行；锤击返还链读 `lootdropper` 默认值／`GetRecipeLoot`／`DropLoot`，本文件对应的 **2 条** `DeconstructRecipe`（`carnivaldecor_plant`、`carnivaldecor_banner`）；拆解魔杖链读 `prefabs/staff_common.lua` 的 `destroystructure`／局部 `SpawnLootPrefab` 与 `spellcaster` 的 `canonlyuseonrecipes` 门禁、`recipe.numtogive` 默认值；名称 4 条 `.po` 精确键；常量 `STACK_SIZE_LARGEITEM`／`SMALL_FUEL`／`SMALL_BURNTIME`／`HAMMER_LOOT_PERCENT`／`DEPLOYSPACING_RADIUS`；四族 `Make*Burnable` 的第 4 参 `structure` 逐处核对，并读 `DefaultBurntFn`／`DefaultBurntStructureFn` 两分支，确认 `DefaultBurntFn` 先用 `TheWorld.Map:IsOceanAtPoint` 排除海面才 `SpawnPrefab("ash")`（`standardcomponents.lua#L31-L44`），故"掉 1 个 ash"只在陆地成立；燃烧时长三档逐处核对（包 10 秒默认、摆件／蛋骑 Medium 20 秒默认、雕像／夜灯显式 7.5 秒）；以及 `burnt` 标签在 helper 体系内（`DefaultBurntStructureFn`）的唯一来源——注意该「唯一」只在 helper 体系成立：树／路牌等在自己的烧毁回调里手工 `AddTag("burnt")`（全仓 prefab 侧 21 处手工加标），故全局而言并非唯一来源（`anchor.lua` 作 `structure=true` 对照）。活动后货源另读 `carnival_host.lua#L212-L214`（非活动期宿主自删）、`carnival_plaza.lua#L402-L421`（激活与乌鸦生成器在事件分支内）、`carnival_prizebooth.lua#L131-L135`（摊位只挂常驻 prototyper 树、无事件门禁）、`recipes.lua#L1193-L1213`（套装配方 `nounlock=true`）、`SGcarnival_crowkid.lua#L16-L37`（结算仍发奖票与代币）与 `carnival_crowkid.lua#L109`（非活动期 `ShouldFlyAway`）。未覆盖：动画实际外观与摆放观感、广场计分等级阈值（归 `carnivaldecorranker` 组件页）、套件在卖场里的具体货源链。
- Steam buildid 26797476 定向复核了本页 4 段简中引文，涵盖两种摆件及其套装、爆米花和玉米泥。`.po` 整文件哈希有变化，这 4 段与整页审阅使用的 26474873 逐行一致。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnivaldecor-eggride|迷你游乐设施]]、[[reference/prefabs/carnivaldecor-figure|鸦年华小雕像]]、[[reference/prefabs/carnivaldecor-lamp|盛夏夜灯]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
