---
title: "鸦年华小雕像与神秘盒（carnivaldecor_figure，三赛季变体）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华盲盒摆件：三个赛季各一组（绿／黄／红神秘盒→对应 bank 的小雕像），同工厂出 3 结构＋3 套装＋3 放置预览共 9 个注册；每季 12 个造型按稀有度权重抽取，稀有度决定显示名（普通／特别／稀有鸦年华小雕像）与装饰值（12／16／20）。结构每次构造都先抽一次造型，套装带造型时是在 `onbuilt` 里**覆盖该抽样结果**（值相同早退），不是跳过抽取；锤掉时把当前造型写回套装（只有锤击这条链会写回，拆解魔杖返还的盒子不带造型），套装存读档保留造型，因此盲盒经锤击拆开后重放仍是同一造型；套装不堆叠。"
aliases: ["carnivaldecor_figure", "carnivaldecor_figure_season2", "carnivaldecor_figure_season3", "carnivaldecor_figure_kit", "carnivaldecor_figure_kit_season2", "carnivaldecor_figure_kit_season3", "carnivaldecor_figure_kit_placer", "carnivaldecor_figure_kit_season2_placer", "carnivaldecor_figure_kit_season3_placer", "鸦年华小雕像", "普通鸦年华小雕像", "特别鸦年华小雕像", "稀有鸦年华小雕像", "绿色神秘盒子", "黄色神秘盒子", "红色神秘盒子", "盲盒雕像", "神秘盒"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivaldecor_figure.lua", "prefabutil.lua", "components/lootdropper.lua", "components/carnivaldecor.lua", "entityscript.lua", "mainfunctions.lua", "util.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "components/deployable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸦年华小雕像与神秘盒（carnivaldecor_figure，三赛季变体）

## 快速判断

- 职责与适用：三个赛季各一组"神秘盒→小雕像"，每组 3 个注册（结构／套装／放置预览）＝**9 个注册**；三组共用同一工厂函数，只换 `carnival_season`（1／2／3）与 bank（`carnivaldecor_statue`／`_season2`／`_season3`）。结构是无交互的纯装饰：造型随机、显示名随稀有度、装饰值 12–20 进广场计分；但它挂了 `lootdropper`，销毁／取回只有**两条**返还路径——锤击返还同季套装（0.5 档向上取整后 1 个，并把造型写回）、拆解魔杖按配料全额返还 1 个（不写造型）；**烧毁不返还**——`MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)` 未传第 4 参 `structure=true`，烧尽走 `DefaultBurntFn`：**地面**才掉 1 个 `ash`（海面判定为真则不生成），随后实体直接消失，不留烧焦壳（见 [[reference/prefabs/carnival-decor#部署包共同口径]]）。适用需求：查"盲盒类装饰怎么按稀有度抽取""造型怎样随套装往返""同族多赛季变体如何共用工厂"。[三组注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L270-L278)、[lootdropper](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L218)
- 优先使用：查套装侧的统一口径（工厂参数位、部署、锤击返还、堆叠）看 [[reference/prefabs/carnival-decor#部署包共同口径]]；查开包特效的注册与其它生成点看 [[reference/prefabs/carnival_confetti_fx#注册与构造]]（本页只记本文件的接点）；查装饰值计分看 [[reference/components/carnivaldecor]]；查抽取规则与造型闭环看[造型、稀有度与盲盒闭环](#盲盒造型闭环)。
- 重要副作用：部署成功会生成开包特效（按赛季拼名）并播 `dontstarve/common/together/packaged`；**套装没有障碍物理**，它只经工厂的 `MakeInventoryPhysics` 拿到物品物理（碰撞组 ITEMS、默认半径 0.5），与结构侧的障碍分支无关（结构那条分支是否生效另见"边界：`data` 实参是 `TheSim`"）；**锤击**掉落后当前造型被写回套装（拆解魔杖返还的盒子不带造型），套装自身也存读档 `shape`。装饰值与 `blindbox_<稀有度>` 标签在抽取动作里一并重算。[部署表现](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L139-L150)、[套装存取](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L253-L264)、[物品物理](../../../raw/current/scripts/prefabutil.lua#L86)
- 修改边界：三赛季不是皮肤（没有皮肤表条目），是三个独立注册；奖品摊位售价（12 张奖票）与活动期门禁在上游（[[reference/prefabs/carnival-tokens#货币流向]]）；开包特效本体归 FX 页，本页不重复其条目证据。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivaldecor_figure`（第 1 季雕像，结构） | `fn_season1 → fn(data, 1, "carnivaldecor_statue")` → 公共段：Transform／AnimState／SoundEmitter／Network → `SetDeploySmartRadius(DEPLOYSPACING_RADIUS.LESS/2)` → 可选障碍物理 → bank/build 同名播 `s1` → 打 `carnivaldecor`＋`structure` → `displaynamefn = GetDisplayName`＋`SetPrefabNameOverride("carnivaldecor_figure")` → SetPristine → 主模拟：记 `carnival_season` → `carnivaldecor` 组件 → `SetShape(inst)`（随机造型）→ inspectable(`getstatus`)／lootdropper／workable(HAMMER 1 下)／`MakeSmallBurnable`＋`MakeSmallPropagator`／OnSave-OnLoad／监听 `onbuilt` 与 `loot_prefab_spawned` | 第 1 季 bank/build＝`carnivaldecor_statue`；套装名叫"绿色神秘盒子"。[工厂](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L180-L239)、[季工厂](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L241-L251)、[注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L270) |
| `carnivaldecor_figure_season2`（第 2 季雕像） | `fn_season2 → fn(data, 2, "carnivaldecor_statue_season2")`，其余同构 | 独立注册、独立 bank/build；套装为"黄色神秘盒子"。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L273) |
| `carnivaldecor_figure_season3`（第 3 季雕像） | `fn_season3 → fn(data, 3, "carnivaldecor_statue_season3")`，其余同构 | 独立注册；套装为"红色神秘盒子"。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L276) |
| `carnivaldecor_figure_kit`／`_kit_season2`／`_kit_season3`（套装，物品） | `MakeDeployableKitItem(name, "<对应结构>", "<对应 bank>", "<对应 bank>", "kit_item", nil, {size="small", scale=1.1}, nil, {fuelvalue=TUNING.SMALL_FUEL}, deployable_data)`；`deployable_data` 带 `deployspacing = DEPLOYSPACING.LESS` 与包侧 `OnSave/OnLoad`（存 `shape`） | 类别 `item`；**第 11 位 `stack_size` 未传 → 工厂不加 `stackable`，套装不可堆叠**（对比本批另三族 10）。[包侧数据](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L253-L264)、[注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L271-L277) |
| `carnivaldecor_figure_kit_placer`／`_kit_season2_placer`／`_kit_season3_placer` | `MakePlacer(name, "<对应 bank>", "<对应 bank>", "kit_item", …, placer_postinit_fn)` | 仅预览；`deployhelper_key = "carnival_plaza_decor"` 交给广场装饰辅助环放行。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L266-L278) |

三种神秘盒均由奖品摊位以 12 张奖票出售。部署模式在物品名末尾加 `_placer`，赛季后缀保留在 `_kit` 之后，三种本地预览都播放各季的 `kit_item`。玩家侧消费见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物]]。落点走默认 `CanDeployAtPoint` 分支。结构在主模拟生成，造型由构造时抽样及 `onbuilt` 读取包内造型的分支决定。[配方](../../../raw/current/scripts/recipes.lua#L1203-L1205) [三季套装与预览](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L253-L278) [默认部署模式](../../../raw/current/scripts/components/deployable.lua#L31-L45) [默认检查](../../../raw/current/scripts/components/deployable.lua#L104-L118) [生成结构](../../../raw/current/scripts/prefabutil.lua#L67-L74) [构造抽样](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L209-L213) [读取包内造型](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L139-L149)

名称经简中 `.po` 精确键核验：结构**没有** `CARNIVALDECOR_FIGURE` 键，实际显示名走 `displaynamefn` 返回的三档——`CARNIVALDECOR_FIGURE_COMMON`＝普通鸦年华小雕像、`_UNCOMMON`＝特别鸦年华小雕像、`_RARE`＝稀有鸦年华小雕像；套装三键为 `CARNIVALDECOR_FIGURE_KIT`＝绿色神秘盒子、`_KIT_SEASON2`＝黄色神秘盒子、`_KIT_SEASON3`＝红色神秘盒子。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342949-L342977)

**边界：`SetPrefabNameOverride("carnivaldecor_figure")` 的目标键在 `.po` 里不存在**——该调用只写 `inst.nameoverride` 供显示名回退链使用，回退顺序为 `displaynamefn → nameoverride → name_author_netid → inst.name`（`GetBasicDisplayName`），`displaynamefn` 优先级更高，所以缺键不影响显示；若日后移除 `displaynamefn`，`nameoverride` 查不到 `STRINGS.NAMES.CARNIVALDECOR_FIGURE`，最终落到 `inst.name`——它由 `SetPrefabName` 在名字键也缺失时写成字面量「MISSING NAME」，不是空串。[回退链](../../../raw/current/scripts/entityscript.lua#L687-L692)、[名字来源](../../../raw/current/scripts/entityscript.lua#L840-L844)、[覆盖调用](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L200-L201)

三组套装共用同一张 `deployable_data` 表（同一个 table 引用）——因为只有 `OnSave/OnLoad/deployspacing` 三个与结构无关的字段，共用不产生串味。[共用表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L253-L264)

## 造型、稀有度与盲盒闭环

### 抽取规则

- **造型池**：每季 12 个造型，键名 `s1`…`s12`（动画名同键，`SetShape` 直接 `PlayAnimation(tostring(shape), true)`）；结构初始播 `s1`，主模拟随即用 `SetShape` 换成抽取结果。[形状表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L46-L92)、[播放](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L121-L137)
- **稀有度权重**：`rare = 1`、`uncommon = 2.5`、`common = 3`，是**相对权重**（`weighted_random_choice` 按权重总和归一），不是百分比。[权重表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L32-L37)、[权重建表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L95-L99)、[抽取函数](../../../raw/current/scripts/util.lua#L733-L744)
- **每季分布**（`shape_rarity` 逐条读表）：第 1 季 rare 仅 `s1`、uncommon `s2/s3/s7`、其余 8 个 common；第 2 季 rare 仅 `s12`、uncommon `s3/s4/s8/s10`、其余 7 个 common；第 3 季 rare 仅 `s12`、uncommon `s8/s9/s10`、其余 8 个 common。按权重折算，单次抽取命中 rare 约 1/32.5（第 1、3 季）与 1/32（第 2 季），即约 3.1%——**这是按表推导，不是实测**。[稀有度表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L46-L92)
- **稀有度→装饰值**：`rare = 20`、`uncommon = 16`、`common = 12`，在 `SetShape` 里与标签一起写入（`carnivaldecor.value` 随造型变化，不是固定值）。[映射](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L39-L44)、[写入](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L132-L134)
- **稀有度→标签与检视状态**：每次改造型先摘旧 `blindbox_<稀有度>` 再加新标签；`inspectable.getstatus` 只对 rare／uncommon 返回 `"RARE"`／`"UNCOMMON"`，common 返回 nil（不显示状态字）。`blindbox_*` 标签的唯一消费者就是本文件的 `GetDisplayName`。[标签](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L128-L134)、[状态](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L152-L156)、[显示名](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L158-L162)

### 盲盒造型闭环

1. **构造期必抽，套装值只做覆盖**：`SpawnPrefab` **触发**结构构造，构造内（`fn` 主模拟）无条件调一次 `SetShape(inst)`（无参＝按稀有度权重抽一次，消耗随机数）；`SpawnPrefab` 返回后工厂才定位并推 `onbuilt`，`onbuilt` 读到非空 `data.deployable.shape` 才用 `SetShape(inst, 该值)` 覆盖刚抽到的结果，`shape == inst.shape` 时早退（不重播、不改标签）。所以带造型的盒子是"先抽后覆盖"，不是"不抽"；新买来、`shape` 为空的盒子走 `onbuilt` 时没有覆盖，留下的就是构造期抽到的那一个。[构造期抽样](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L209-L213)、[部署顺序](../../../raw/current/scripts/prefabutil.lua#L67-L74)、[覆盖与早退](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L121-L126)、[onbuilt](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L139-L144)
2. **锤击拆开后原样返还**：锤掉结构时 `lootdropper:DropLoot()` 按 `DeconstructRecipe("<结构>", {<同款套装>×1})` 返还套装，掉落瞬间的 `loot_prefab_spawned` 监听把**结构当前造型**写进新套装的 `shape`。[锤击](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L112-L119)、[回写](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L164-L168)、[返还配方](../../../raw/current/scripts/recipes.lua#L1585-L1587)
3. **回写只认锤击链**：拆解魔杖（`prefabs/staff_common.lua` 的 `destroystructure`）用的是该文件自带的局部 `SpawnLootPrefab`，只推 `on_loot_dropped`、**不推** `loot_prefab_spawned`，所以 `onreturntokit` 不触发，魔杖拆出的新盒 `shape` 为空；重放时 `onbuilt` 没有可覆盖的值，**构造期那次抽样直接生效**——结果可能与拆前相同，也可能不同，不是"必换一个"。[魔杖掉落](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)、[监听](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L232)
4. **套装保存造型**：套装侧 `OnSave/OnLoad` 只存读 `shape`，所以被打包后的神秘盒跨存档仍保留造型；重放时 `onbuilt` 用它覆盖构造期抽样（相同则早退），最终造型与拆前一致。[包侧存取](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L257-L263)、[重放](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L139-L144)
5. **结构自身也存造型**：结构 `OnSave` 存 `shape`，`OnLoad` 调 `SetShape(inst, 存档值)` 重新计算装饰值与稀有度标签（值相同则早退，不重播动画）。读档同样是"实体先构造抽样、再由存档值覆盖"，随机数照常消耗。[结构存取](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L170-L178)、[早退](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L124-L126)

### 开包特效接点

`onbuilt` 按 `carnival_season > 1` 拼 `carnival_unwrap_fx.."_s2"/"_s3"` 并在落点生成，随后播 `dontstarve/common/together/packaged`；三个特效名在各自的 Prefab `prefabs` 表里声明（本页不重复条目证据）。[拼名生成](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L146-L149)、[三声明](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L19-L29)、[[reference/prefabs/carnival_confetti_fx#注册与构造|条目与生成者导航]]

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`carnivaldecor` | 先挂组件，再由 `SetShape` 写 `value`（12／16／20）；进广场计分器 | 仅主模拟；换造型会改装饰值 | [[reference/components/carnivaldecor]]；[挂载与写入](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L211-L213) |
| 组件：`inspectable` | `getstatus = GetStatus` 按稀有度给状态字；无 `nameoverride`（名称走 `displaynamefn`） | 主模拟 | [挂载](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L215-L216)、[状态函数](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L152-L156) |
| 组件：`workable`／`lootdropper` | HAMMER 1 下；`collapse_small`(wood) → `DropLoot()` → `Remove()`；返还 1 个同季套装 | 主模拟 | [[reference/prefabs/carnival-decor#部署包共同口径]]；[锤击](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L112-L119) |
| 组件：`burnable`／`propagator` | `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`＋`MakeSmallPropagator`（比摆件／蛋骑的 Medium 档低一档） | 主模拟 | [可燃](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L225-L226) |
| API：`displaynamefn`／`SetPrefabNameOverride` | 显示名按稀有度三档；prefab 名覆盖只写 `nameoverride`，目标键缺失但被 displaynamefn 抢先；真走到 `inst.name` 时缺键会显示「MISSING NAME」 | 两端（name 与 displaynamefn 在 pristine 前设置） | [设置](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L200-L201)、[回退链](../../../raw/current/scripts/entityscript.lua#L687-L692)、[缺键兜底](../../../raw/current/scripts/entityscript.lua#L840-L844) |
| API：`weighted_random_choice` | 造型抽取（`shape_weights[season]` 由稀有度表按季预生成）；**构造期无条件抽一次**，`onbuilt`／`OnLoad` 传入的指定造型是随后的覆盖，覆盖分支不再调用它 | 主模拟 | [util](../../../raw/current/scripts/util.lua#L733-L744)、[建表](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L95-L99)、[调用点](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L121-L122) |
| 关联 Prefab：`carnival_unwrap_fx`／`_s2`／`_s3` | 部署时生成开包特效（按季拼名），无声；`packaged` 音由结构自己播 | 主模拟 `onbuilt` | [[reference/prefabs/carnival_confetti_fx#注册与构造]] |
| 关联 Prefab：`collapse_small` | 锤击表现 | 主模拟 | [生成点](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L113-L115) |
| 资源：`anim/carnivaldecor_statue.zip`、`_season2.zip`、`_season3.zip` | 每季一组 bank＝build；套装与预览复用同一组资源（套装播 `kit_item`） | 三组各自声明 | [assets](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L2-L13)、[季 bank](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L241-L251) |

## 常见陷阱与限制

- **边界：`data` 实参是 `TheSim`，所以结构没有障碍物理**——`fn(data, …)` 的 `data` 由引擎以 `prefab.fn(TheSim)` 传入，`data.physics_radius` 与 `data.master_postinit` 在其上都不存在，两个可选分支恒不生效（对比摆件／蛋骑的 `physics_radius` 来自定义表）。结构也没有 `AddPhysics` 或 `SetPhysicsRadiusOverride`，实体不带物理体。**套装的物理与此无关**：工厂只调 `MakeInventoryPhysics`（碰撞组 ITEMS、默认半径 0.5），本来就不是障碍物理。[引擎调用](../../../raw/current/scripts/mainfunctions.lua#L388)、[分支](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L188-L191)、[钩子](../../../raw/current/scripts/prefabs/carnivaldecor_figure.lua#L234-L236)、[物品物理](../../../raw/current/scripts/prefabutil.lua#L86)
- **误区：三赛季是皮肤**——三组是独立注册，各有 bank/build 与套装；没有皮肤表条目，也不共享 `carnival_season`。
- **误区：套装能叠**——三组套装都没传工厂第 11 位 `stack_size`，因此没有 `stackable` 组件，一叠只有一个；本批其它三族套装都是 10。
- **边界：造型由"构造期抽样＋套装值覆盖"两步决定，别把带造型的盒子当成不抽**——结构每次构造都先按权重抽一次（消耗随机数），`onbuilt` 只有读到非空 `data.deployable.shape` 才覆盖、相同则早退；因此"部署瞬间决定"指的是**最终造型**在 `onbuilt` 这一刻定下，而不是这一刻才开始抽。手工生成套装时不给 `shape`，拆出的雕像就是构造期抽到的造型；**拆解魔杖返还的套装正属于无 `shape` 情况**（不推 `loot_prefab_spawned`），所以"拆开后原样返还"只对锤击成立，魔杖拆出的盒子重放时既可能相同也可能换成别的造型。
- **边界：装饰值随造型变化**——`carnivaldecor.value` 在 `SetShape` 里被覆盖（12／16／20），而计分器只在登记时读取一次，运行中改造型不会刷新已登记值（见 [[reference/components/carnivaldecor#常见陷阱与限制]]）。
- 抽取值占比是被推导量，本页未做游戏内统计；稀有度分布形状随赛季不同，写检索或摘要时不要当成"每季同稀有度分布"。

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivaldecor_figure.lua`（278 行）全文，逐条比对三季 `shape_rarity` 表并核 `weighted_random_choice` 权重语义（相对权重，非百分比）；**造型时序按调用顺序核对**：包工厂 `deployablekititem_ondeploy` 的 `SpawnPrefab` **触发**结构构造，构造内先 `SetShape(inst)`（无参，必抽一次，`#L213`）；`SpawnPrefab` 返回后工厂才 `SetPosition`＋`PushEvent("onbuilt")`（`prefabutil.lua#L67-L74`），`onbuilt` 仅在 `data.deployable.shape` 非空时覆盖、`shape == inst.shape` 早退（`#L124-L126`、`#L139-L144`）；读档侧 `onload` 同样是在实体已构造抽样之后才 `SetShape(inst, 存档值)`（`#L174-L178`）；包工厂 `prefabutil.lua` 第 76–176 行（确认未传 `stack_size` 即无 `stackable`，套装物理只来自 `MakeInventoryPhysics`）；`DeconstructRecipe` 3 条与 `lootdropper` 返还链；`displaynamefn → nameoverride → inst.name` 回退链（`GetBasicDisplayName`）与 `SetPrefabName` 的缺键兜底；拆解魔杖链读 `prefabs/staff_common.lua` 的 `destroystructure`／局部 `SpawnLootPrefab`（只推 `on_loot_dropped`）；6 条名称键逐条核对（含缺失的 `CARNIVALDECOR_FIGURE`）。未覆盖：稀有度实际抽取分布未做游戏内统计、12 个造型的视觉差异、开包特效动画外观（归 FX 页）；构造期抽样与覆盖各自消耗/不消耗随机数这一点按代码路径判定，未做游戏内随机序列观测。**未核项**：结构既无 `AddPhysics` 也无 `SetPhysicsRadiusOverride`，引擎是否仍能按 AnimState 包围盒点选未验证；若不能点选，锤击入口会失效——不据此改写结论。
- Steam buildid 26797476 定向核验三季 placer 的精确注册、套装货源、预览消费及默认部署分支。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnival-decor|微型树与光线捕捉器]]、[[reference/prefabs/carnivaldecor-eggride|迷你游乐设施]]、[[reference/prefabs/carnivaldecor-lamp|盛夏夜灯]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
