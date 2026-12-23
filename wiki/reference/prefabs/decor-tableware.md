---
title: "餐桌花瓶与餐桌灯（decor_flowervase／decor_lamp）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "两件可拾取的餐桌摆件：花瓶把 vasedecoration 小物件插成花样式、按花种决定是否点灯（理智只在「插入即蔫」的花上结算），灯是 CAVE 型 fueled 的开关照明；两族各 6 个皮肤，蓝图纸由配方动态生成。本页同时是本批皮肤机制的主章节。"
aliases: ["decor_flowervase", "decor_flowervase_cawnival", "decor_flowervase_fantasy", "decor_flowervase_hallowed", "decor_flowervase_handmade", "decor_flowervase_rose", "decor_flowervase_western", "decor_flowervase_blueprint", "decor_lamp", "decor_lamp_cawnival", "decor_lamp_fantasy", "decor_lamp_hallowed", "decor_lamp_handmade", "decor_lamp_rose", "decor_lamp_western", "decor_lamp_blueprint", "餐桌花瓶", "餐桌灯", "插花", "餐桌摆件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/decor_flowervase.lua", "prefabs/decor_lamp.lua", "prefabs/furniture_tables.lua", "components/vase.lua", "components/fueled.lua", "components/furnituredecor.lua", "components/machine.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabs.lua", "skin_assets.lua", "skin_strings.lua", "prefabs/blueprint.lua", "recipes.lua", "tuning.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 餐桌花瓶与餐桌灯（decor_flowervase／decor_lamp）

## 快速判断

- 职责与适用：两件"餐桌摆件"物品。`decor_flowervase`（餐桌花瓶）接收 `vasedecoration` 小物件并把它变成花样式，按花种决定是否发光；理智只在「插入即蔫」的花上结算（见关键流程第 6 步）；`decor_lamp`（餐桌灯）是 CAVE 型 `fueled` 的开关照明，亮度随剩余燃料连续变化。两件都是可拾取物品，**没有** `deployable`／`placer`／`workable`，摆放方式是"给承物家具"（`furnituredecortaker`）。
- 优先使用：改可插花种改 `TUNING.VASE_FLOWER_MAP`（[[reference/components/vase]]）；改灯容量改 `InitializeFuelLevel` 的实参或 `TUNING.LANTERN_LIGHTTIME`（[[reference/components/fueled]]）；新增一款只有 idle 动画的摆件照本页"典型接入"的工厂数据表。
- 重要副作用：插花**消耗插入物、花瓶保留**（`deleteitemonaccept` 默认 `true`）；灯被丢到地上或摆上餐桌时，只要**有燃料且不在库存**（`inventoryitem:IsHeld()` 为假）就会自动点亮并开始烧燃料，入包、燃料耗尽或右击关灯都会熄灭。
- 修改边界：皮肤机制（`skinname`／`skin_assets`／`init_fn`）在本页"皮肤与蓝图纸"小节统一说明，同批的展示摆件页与[[reference/prefabs/phonograph-and-records|留声机页]]引用本节；放置／取回的通用语义归 [[reference/components/furnituredecor]]、[[reference/components/furnituredecortaker]]，本页只写这两件自己的接线。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `decor_flowervase` | `Prefab("decor_flowervase", fn, assets)`（[L195](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L195-L195)）；pristine 前先加 `furnituredecor`／`vase` 两个标签（[L136-L139](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L136-L139)），`SetPristine()` 后主模拟分支装组件 | 库存物品＋可选灯光（初始关闭、颜色 169/231/245，[L141-L145](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L141-L145)）；组件：`furnituredecor`、`inspectable`（`getstatus`）、`inventoryitem`、`lootdropper`（`SetLootSetupFn`）、`vase`（三个回调）、`MakeHauntable`、`MakeSmallBurnable`（自定 ignite／extinguish／burnt）、`MakeSmallPropagator`（[L155-L183](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L155-L183)） |
| `decor_lamp` | `Prefab("decor_lamp", fn, assets)`（[L111](../../../raw/current/scripts/prefabs/decor_lamp.lua#L111-L111)）；pristine 只加 `furnituredecor` 标签（[L58](../../../raw/current/scripts/prefabs/decor_lamp.lua#L58-L58)） | 没有 `vase`／没有 `inspectable.getstatus`；组件：`fueled`（CAVE）、`furnituredecor`、`inspectable`、`inventoryitem`、`machine`（[L74-L99](../../../raw/current/scripts/prefabs/decor_lamp.lua#L74-L99)），外加与花瓶相同的作祟／燃烧／火势蔓延 helper（[L102-L106](../../../raw/current/scripts/prefabs/decor_lamp.lua#L102-L106)） |
| `decor_flowervase_*` 6 个、`decor_lamp_*` 6 个 | 不由本文件产出：`PREFAB_SKINS` 登记（[prefabskins.lua L620-L637](../../../raw/current/scripts/prefabskins.lua#L620-L637)），每个皮肤是独立的 `CreatePrefabSkin` | `type = "item"`、`base_prefab` 指向本体；机制见下文"皮肤与蓝图纸" |
| `decor_flowervase_blueprint`／`decor_lamp_blueprint` | `blueprint.lua` 为每个"可图纸化"配方动态生成 `<recipe>_blueprint`（[L239-L244](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)） | 生成条件：配方非 `nounlock`、无 `builder_tag`、科技等级有正项（[L62-L74](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)）；两条配方都在 `TECH.CARPENTRY_TWO`，因此各有一张蓝图纸 |

名称核验：`STRINGS.NAMES.DECOR_FLOWERVASE`＝餐桌花瓶、`STRINGS.NAMES.DECOR_LAMP`＝餐桌灯（[po:344774-344782](../../../raw/current/scripts/languages/chinese_s.po#L344774-L344782)）。两族皮肤的中文实显名不在 `NAMES` 下，而在 `SKIN_NAMES`（见下表）。重名注意：`decor_lamp`（餐桌灯）与 `carnivaldecor_lamp`（盛夏夜灯，另一族）是两份注册，中文名与获取链都不同。

配方与科技：花瓶＝木头 2＋绳子 1；灯＝树枝 2＋猫尾 2＋荧光果 2；两条都 `TECH.CARPENTRY_TWO`＋`station_tag="carpentry_station"`（[recipes.lua L1039-L1040](../../../raw/current/scripts/recipes.lua#L1039-L1040)）。两条都无 `placer`／`dropitem` 等附加项，成品直接进背包。猫尾一侧的交叉核对见 [[reference/prefabs/coontail]]。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`vase` | 花瓶侧：`SetOnUpdateFlowerFn`／`SetOnUpdateLightFn`／`SetOnDecorateFn` 三个回调；灯侧无 | 仅 `decor_flowervase`；服务端 | [[reference/components/vase]]；[挂载](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L169-L172) |
| 组件：`fueled` | 灯侧：`fueltype = FUELTYPE.CAVE`、容量 `TUNING.LANTERN_LIGHTTIME`、耗尽／刷新／取燃料三个回调 | 仅 `decor_lamp`；服务端 | [[reference/components/fueled]]；[接线](../../../raw/current/scripts/prefabs/decor_lamp.lua#L74-L81) |
| 组件：`machine` | 灯侧开关：`turnonfn`／`turnofffn` 指向本文件的灯函数，`cooldowntime = 0` | 仅 `decor_lamp`；候选由 `enabled` 标签出，右击开关 | [[reference/components/machine]]；[接线](../../../raw/current/scripts/prefabs/decor_lamp.lua#L96-L99) |
| 组件：`furnituredecor` | 两件都在 pristine 加标签；灯额外用 `onputonfurniture` 在"上桌"时重新判一次开关 | 两端（标签）／服务端（回调） | [[reference/components/furnituredecor]]；[灯的回调](../../../raw/current/scripts/prefabs/decor_lamp.lua#L84-L85) |
| 组件：`inventoryitem` | 灯的 `SetOnDroppedFn`／`SetOnPutInInventoryFn` 直接接"丢下就开、收起就关"；花瓶只用 `ChangeImageName` 换图标 | 仅灯有丢弃回调 | [灯](../../../raw/current/scripts/prefabs/decor_lamp.lua#L91-L93)、[花瓶图标](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L10-L21) |
| 标签：`furnituredecortaker`（家具侧） | 承物家具（桌子等）收下摆件后 `Follower:FollowSymbol`、关物理；拾起／入包时把摆件取下 | 家具侧组件，不在本文件 | [[reference/components/furnituredecortaker]]；[收下](../../../raw/current/scripts/prefabs/furniture_tables.lua#L12-L19) |
| 动作：`DECORATEVASE` | 花瓶的唯一插花入口：手持带 `vasedecoration` 标签的物品对带 `vase` 标签的目标 | 目标 `vase.enabled` 为假时动作执行失败 | [候选](../../../raw/current/scripts/componentactions.lua#L1925-L1933)、[执行](../../../raw/current/scripts/actions.lua#L2453-L2458) |
| 关联 Prefab：`ash`／`spoiled_food` | 烧毁落灰；有花时花瓶额外多落 1 个灰烬；`ondeconstructstructure` 时按有花与否落腐烂物 | 见"常见陷阱" | [onburnt](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L92-L101)、[OnDeconstruct](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L103-L107) |
| 资源：`decor_flowervase.zip`／`swap_flower.zip`／`decor_lamp.zip` | 花瓶本体与花样式符号、灯本体各自独立 build；花瓶另有 3 张库存图（空／有花／蔫） | 皮肤另加 dynamic anim 与图标，见皮肤小节 | [花瓶 assets](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L1-L8)、[灯 assets](../../../raw/current/scripts/prefabs/decor_lamp.lua#L1-L4) |

## 关键流程

### 插花链（DECORATEVASE）

1. **出候选**：手持带 `vasedecoration` 标签的物品（荧光果、发光浆果等）对带 `vase` 标签的目标出 `DECORATEVASE`；骑乘时要求目标是自己的（`IsGrandOwner`）（[L1925-L1933](../../../raw/current/scripts/componentactions.lua#L1925-L1933)）。
2. **落花**：`vase:Decorate(doer, item)` 查 `TUNING.VASE_FLOWER_MAP[item.prefab]`，命中后**随机**取该键下某个样式 id；堆叠取一，否则从持有者身上移除；`wilt_time` 取"物品 perishable 剩余百分比 × `TUNING.ENDTABLE_FLOWER_WILTTIME`"（[L198-L228](../../../raw/current/scripts/components/vase.lua#L198-L228)）。
3. **可插清单**：`petals`（花瓣）、`lightbulb`（荧光果）、`wormlight`（发光浆果）、`wormlight_lesser`（小发光浆果）、`forgetmelots`（必忘我）、`moon_tree_blossom`（月树花）；只有 `lightbulb`、`wormlight`、`wormlight_lesser` 三个键在 `VASE_FLOWER_SWAPS` 里标记 `lightsource`（[tuning.lua L8020-L8047](../../../raw/current/scripts/tuning.lua#L8020-L8047)）。
4. **变样式**：花瓶的 `OnUpdateFlower` 显示 `swap_flower` 符号并覆盖成 `f<id>` 或 `f<id>_wilt`，在非 `POPULATING` 且未休眠时播 `hit`→`idle`，并刷新库存图（[L40-L52](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L40-L52)）。
5. **发光与蔫化**：光源花开蔫化任务（默认 `ENDTABLE_FLOWER_WILTTIME`＝10 天，可被物品新鲜度缩短）与周期灯光任务（`ENDTABLE_LIGHT_UPDATE`＝0.75 段）；半径 1.5→3、强度 0.4→0.8 随剩余时间线性衰减（[L5-L11](../../../raw/current/scripts/components/vase.lua#L5-L11)、[L119-L154](../../../raw/current/scripts/components/vase.lua#L119-L154)）。非光源花**不建蔫化任务**，正常情况下一直算新鲜（点燃会打断，见「常见陷阱」）——这是源码分支，不是"耐久无限"的巧合。
6. **理智结算**：`OnDecorate` 在 `SetFlower` **之后**执行，此时新鲜花已把 `fresh` 置真，所以 `not HasFreshFlower()` 只对「插入即蔫」（`wilt_time == 0`，即新鲜度为 0% 的可腐坏花）成立——**新鲜插入不给理智**；生效还要该样式 `sanityboost` 不为 0 且给花者有 `sanity`（光源花三键的 `sanityboost` 都是 0）（[OnDecorate](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L55-L60)、[顺序](../../../raw/current/scripts/components/vase.lua#L215-L225)）。
7. **检查文本**：恒定两态是空（`EMPTY`）与蔫（`WILTED`）；只有建了蔫化任务的光源花才有 `OLDLIGHT`（剩余不足 10%）／`FRESHLIGHT` 两档时间态，非光源的新鲜花**没有**自定义检查文本（`getstatus` 落到 nil）（[L68-L78](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L68-L78)、[GetTimeToWilt](../../../raw/current/scripts/components/vase.lua#L95-L97)）。

### 灯的燃料与开关

1. **点亮时机**：`inventoryitem` 的丢弃回调与 `furnituredecor` 的上桌回调都指向 `lamp_ondropped`＝"先关再开"，所以丢到地上或摆上餐桌都会在**有燃料且 `inventoryitem:IsHeld()` 为假**时自动点亮（[L37-L41](../../../raw/current/scripts/prefabs/decor_lamp.lua#L37-L41)、[L92](../../../raw/current/scripts/prefabs/decor_lamp.lua#L92-L92)、[IsHeld](../../../raw/current/scripts/components/inventoryitem.lua#L462-L464)）。
2. **开**：`lamp_turnon` 遇到空燃料或"正被手持"直接返回；否则 `fueled:StartConsuming()`、`Light:Enable(true)`、`machine.ison = true`、播 `on`（[L25-L35](../../../raw/current/scripts/prefabs/decor_lamp.lua#L25-L35)）。
3. **烧**：容量 `LANTERN_LIGHTTIME`＝(`night_time`+`dusk_time`)×2.6＝468 秒，按 1/秒扣；开灯首帧额外按 `TURNON_FUELED_CONSUMPTION`＝0.5 秒结算一次，满油时用 `TURNON_FULL_FUELED_CONSUMPTION`＝1/60 秒（[tuning.lua L1678-L1679](../../../raw/current/scripts/tuning.lua#L1678-L1679)、[tuning.lua L1736-L1737](../../../raw/current/scripts/tuning.lua#L1736-L1737)、[时段长度](../../../raw/current/scripts/tuning.lua#L19-L29)）。
4. **光随燃料**：`SetUpdateFn` 每次结算后把强度从 0.4 线性拉到 0.6、半径 2→4（[L17-L23](../../../raw/current/scripts/prefabs/decor_lamp.lua#L17-L23)）。
5. **加燃料**：`SetTakeFuelFn(lamp_turnon)` 意味着加完燃料会自动点亮；能收的只有 `fuel.fueltype == FUELTYPE.CAVE` 的物品（[L74-L81](../../../raw/current/scripts/prefabs/decor_lamp.lua#L74-L81)、[判定](../../../raw/current/scripts/components/fueled.lua#L169-L175)）。荧光果 `MED_LARGE_FUEL`＝90 秒、萤火虫 `LARGE_FUEL`＝180 秒（[lightbulb](../../../raw/current/scripts/prefabs/lightbulb.lua#L56-L58)、[fireflies](../../../raw/current/scripts/prefabs/fireflies.lua#L235-L237)、[tuning.lua L1683-L1688](../../../raw/current/scripts/tuning.lua#L1683-L1688)）。
6. **关**：`lamp_turnoff` 停消耗、关灯、`machine.ison = false`、播 `off`→`idle`；手持、燃料耗尽、右击关灯都走这里（[L7-L15](../../../raw/current/scripts/prefabs/decor_lamp.lua#L7-L15)）。

### 皮肤与蓝图纸（本批主章节）

**注册三层**（同批展示摆件页与留声机页直接引用本节，不再各自展开）：

1. `PREFAB_SKINS[base_name]` 列出该本体的全部皮肤名（[prefabskins.lua L620-L637](../../../raw/current/scripts/prefabskins.lua#L620-L637)）。这张表是自动生成的（[L1](../../../raw/current/scripts/prefabskins.lua#L1-L1)）。
2. `Prefab` 构造函数把 `PREFAB_SKINS[自己的名字]` 逐个塞进 `self.deps`，所以**皮肤是本体 prefab 的依赖**，加载本体就要求皮肤 prefab 也存在（[prefabs.lua L14-L19](../../../raw/current/scripts/prefabs.lua#L14-L19)）。
3. 每个皮肤由 `CreatePrefabSkin(name, {base_prefab, type, rarity, init_fn, skin_tags, release_group})` 独立注册（[skinprefabs.lua L3640-L3649](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3640-L3649)），`init_fn` 调本族在 [prefabskin.lua L300-L315](../../../raw/current/scripts/prefabskin.lua#L300-L315) 里的 `*_init_fn`。

**init／clear 做了什么**：`decor_flowervase_init_fn`＝`basic_init_fn(inst, build_name, "decor_flowervase")`＋服务端 `inst:RefreshImage()`；`decor_lamp_init_fn` 只有 `basic_init_fn`（[L300-L315](../../../raw/current/scripts/prefabskin.lua#L300-L315)）。`basic_init_fn` 在非预览的客户端实体上直接返回，其余情况按组件条件处理：`AnimState:SetSkin(build, 本体的 build)`、把库存图标换成皮肤名、正在漂浮时切到浮水动画（[L106-L129](../../../raw/current/scripts/prefabskin.lua#L106-L129)）；`*_clear_fn` 反向做（[L130-L142](../../../raw/current/scripts/prefabskin.lua#L130-L142)）。花瓶的 `RefreshImage` 必须在服务端补一次，因为它的图标要按"皮肤名 + `_flowers`／`_wilted`"拼（[L10-L25](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L10-L25)）。

| 皮肤注册名 | 简中实显名（po 行） | init_fn |
|---|---|---|
| `decor_flowervase_cawnival` | 鸦年华花瓶（[398540-398542](../../../raw/current/scripts/languages/chinese_s.po#L398540-L398542)） | `decor_flowervase_init_fn` |
| `decor_flowervase_fantasy` | 怒放花瓶（[398545-398547](../../../raw/current/scripts/languages/chinese_s.po#L398545-L398547)） | 同上 |
| `decor_flowervase_hallowed` | 恐怖树桩瓶（[398550-398552](../../../raw/current/scripts/languages/chinese_s.po#L398550-L398552)） | 同上 |
| `decor_flowervase_handmade` | 工艺花瓶（[398555-398557](../../../raw/current/scripts/languages/chinese_s.po#L398555-L398557)） | 同上 |
| `decor_flowervase_rose` | 孤芳花瓶（[398560-398562](../../../raw/current/scripts/languages/chinese_s.po#L398560-L398562)） | 同上 |
| `decor_flowervase_western` | 客厅花瓶（[398565-398567](../../../raw/current/scripts/languages/chinese_s.po#L398565-L398567)） | 同上 |
| `decor_lamp_cawnival` | 鸦年华夜灯（[398570-398572](../../../raw/current/scripts/languages/chinese_s.po#L398570-L398572)） | `decor_lamp_init_fn` |
| `decor_lamp_fantasy` | 精灵头灯（[398575-398577](../../../raw/current/scripts/languages/chinese_s.po#L398575-L398577)） | 同上 |
| `decor_lamp_hallowed` | 万圣毛皮灯（[398580-398582](../../../raw/current/scripts/languages/chinese_s.po#L398580-L398582)） | 同上 |
| `decor_lamp_handmade` | 暖绒灯（[398585-398587](../../../raw/current/scripts/languages/chinese_s.po#L398585-L398587)） | 同上 |
| `decor_lamp_rose` | 浣猫花灯（[398590-398592](../../../raw/current/scripts/languages/chinese_s.po#L398590-L398592)） | 同上 |
| `decor_lamp_western` | 客厅台灯（[398595-398597](../../../raw/current/scripts/languages/chinese_s.po#L398595-L398597)） | 同上 |

**资产与文案**：皮肤各自的库存图在 `skin_assets.lua` 里声明——花瓶 6 套各带 `_flowers`／`_wilted` 两张（[L112-L123](../../../raw/current/scripts/skin_assets.lua#L112-L123)），动画走 `anim/dynamic/*.zip` + `.dyn`（[L1784-L1807](../../../raw/current/scripts/skin_assets.lua#L1784-L1807)）；英文名与描述在 `skin_strings.lua`（[L1320-L1331](../../../raw/current/scripts/skin_strings.lua#L1320-L1331)、[描述](../../../raw/current/scripts/skin_strings.lua#L5546-L5557)），中文名走 `SKIN_NAMES` 键（上表）。皮肤全部 `rarity = "Distinguished"`、`rarity_modifier = "Woven"`，各款使用对应的 build，另见 `skin_tags` 与 `release_group`（[skinprefabs.lua L3640-L3770](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3640-L3770)）。

**皮肤 ≠ 蓝图纸**：蓝图纸是"学会配方"的消耗品，由配方**动态**生成（`decor_flowervase_blueprint` 等），没有任何皮肤表项；两者只是都叫"变体"，来源与作用完全不同。

## 典型接入

### 复用 `vase` 做一个自定义插花摆件

- 前提与选择：目标带 `vase` 标签、手里物品带 `vasedecoration` 标签，原版候选才命中（[候选](../../../raw/current/scripts/componentactions.lua#L1925-L1933)；骑乘时另要求目标是自己的，即 `IsGrandOwner`）。执行侧还查 `vase.enabled`、物品非空与 `TUNING.VASE_FLOWER_MAP` 映射，不在映射里时 `Decorate` 返回 `false`（[Decorate](../../../raw/current/scripts/components/vase.lua#L198-L207)）；不需要改 `componentactions`。回调三件套按 [[reference/components/vase]] 的接口表接线。
- 生效与撤销：`enabled` 为假时动作执行函数直接失败，禁插花只需 `vase:Disable()`；`OnRemoveFromEntity` 会摘标签并清计时器。
- 资源与前置：实体要自带 `Light` 实体组件（`OnUpdateLightFn` 里会写 `vaseinst.Light`），花样式符号来自 `swap_flower` 的 build（`f<id>`／`f<id>_wilt`），未插花时先 `HideSymbol`。
- 原版依据：装饰回调的接线方式与 [decor_flowervase.lua L169-L172](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L169-L172) 一致；清花时组件推 `nil`（[PushFlower](../../../raw/current/scripts/components/vase.lua#L105-L109)），原版回调据此隐藏符号（[L40-L52](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L40-L52)）。

```lua
-- 自定义插花摆件（服务端分支）：标签给候选用，回调给表现用
inst:AddTag("vase") -- 与 decor_flowervase 一样在 pristine 前加
inst.entity:SetPristine()
if not TheWorld.ismastersim then
	return inst
end
local vase = inst:AddComponent("vase")
vase:SetOnUpdateFlowerFn(function(vaseinst, flowerid, fresh)
	if flowerid == nil then -- ClearFlower() 会推 nil，此时隐藏符号
		vaseinst.AnimState:HideSymbol("swap_flower")
		return
	end
	vaseinst.AnimState:ShowSymbol("swap_flower")
	vaseinst.AnimState:OverrideSymbol("swap_flower", "swap_flower",
		string.format("f%d%s", flowerid, fresh and "" or "_wilt"))
end)
vase:SetOnUpdateLightFn(function(vaseinst, radius, intensity, falloff)
	vaseinst.Light:Enable(radius > 0)
	if radius > 0 then
		vaseinst.Light:SetRadius(radius)
		vaseinst.Light:SetIntensity(intensity)
		vaseinst.Light:SetFalloff(falloff)
	end
end)
```

- 调整与验证：可插种类只能通过 `TUNING.VASE_FLOWER_MAP` 扩（键是物品 prefab 名，值是 `VASE_FLOWER_SWAPS` 下标数组，[L8039-L8047](../../../raw/current/scripts/tuning.lua#L8039-L8047)）；用「插一朵花」与「`ClearFlower()` 清花」两条分支各验一次符号显隐。示例按源码模式编写、未实际运行。

## 常见陷阱与限制

- **边界：花瓶不收别的花**。可插清单只有 `VASE_FLOWER_MAP` 里那 6 个 prefab 名；不在表里的物品 `Decorate` 返回 `false`，但 `DECORATEVASE` 的执行函数**不检查返回值**、仍报动作成功（[Decorate](../../../raw/current/scripts/components/vase.lua#L198-L206)、[执行](../../../raw/current/scripts/actions.lua#L2453-L2458)），表现为"动了但没插上"。
- **边界：非光源花通常不会蔫，但会被点燃打断**。`SetFlower` 只在 `lightsource` 为真时建蔫化任务（[L119-L154](../../../raw/current/scripts/components/vase.lua#L119-L154)），所以花瓣类插上后一直算新鲜；例外是点燃：`onignite` 先 `vase:Disable()` 再 `WiltFlower()`，熄灭只 `Enable()`、不恢复新鲜（[L81-L90](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L81-L90)）。标蔫入口不止一个：插花路径用 `SetFlower(flowerid, 0)`（读档 `wilt=0` 也走它，[L240-L243](../../../raw/current/scripts/components/vase.lua#L240-L243)），组件还提供 `WiltFlower()` 供燃烧等外部调用（[L156-L175](../../../raw/current/scripts/components/vase.lua#L156-L175)）。
- **边界：被消耗的是插入物，花瓶保留**。`Decorate` 拆堆或从持有者取出插入物后按 `deleteitemonaccept`（默认 `true`）移除它，花瓶本体留下；取出花瓶不会返还花。燃尽时的灰烬按「有无花 × 落点」分：有花 → 花瓶自身先落 1 个灰（`SpawnLootPrefab("ash")`，不查地形）＋默认烧毁回调在非海洋落点再落 1 个 → 陆地 2、海洋 1；无花 → 只走默认回调 → 陆地 1、海洋 0（[L92-L101](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L92-L101)、[SpawnLootPrefab](../../../raw/current/scripts/components/lootdropper.lua#L382-L399)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L31-L44)）。
- **误区：灯"可加油"就能用任意燃料**。`fueltype = FUELTYPE.CAVE`，只有 CAVE 型物品能塞进去；判定在 `Fueled:CanAcceptFuelItem`（[L169-L175](../../../raw/current/scripts/components/fueled.lua#L169-L175)）。
- **边界：空油时开关会假开**。`machine:TurnOn` 先调 `turnonfn` 再把 `ison` 置真（[L86-L93](../../../raw/current/scripts/components/machine.lua#L86-L93)），而 `lamp_turnon` 遇到空燃料是**直接 return**——状态位与真实灯态会不一致。候选层有 `fueldepleted` 标签挡住空油的右击开灯（[L2768-L2781](../../../raw/current/scripts/componentactions.lua#L2768-L2781)），但脚本直接调 `machine:TurnOn()` 踩得到。
- **边界：两件都不能锤也不能拆**。本页两个 prefab 都没有 `workable`／`deconstructable`，没有 `placer`，回收只有"拾起"一条路；锤击与拆解机制见 [[reference/components/workable]]。
- **边界：`lootdropper` 的战利品表不等于会掉**。花瓶只设了 `SetLootSetupFn`（有花时 `spoiled_food`，[L62-L66](../../../raw/current/scripts/prefabs/decor_flowervase.lua#L62-L66)），而烧毁走 `DefaultBurntFn`：只落灰烬、不调 `DropLoot`（[standardcomponents.lua L31-L44](../../../raw/current/scripts/standardcomponents.lua#L31-L44)）；本页核对的调用点里未命中花瓶实例的 `DropLoot`。

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对花瓶与灯各六款的注册、回调、资源声明和名称键。
- 源码审阅：2026-11-16，Steam buildid 26474873。两文件全文（注册、pristine 标签、全部组件接线、燃烧／存读回调）、`vase.lua`／`fueled.lua`／`machine.lua`／`furnituredecor.lua` 相关段、`furniture_tables.lua` 收放物链、皮肤三层（`prefabskins`／`prefabs.lua` deps／`skinprefabs`／`prefabskin`）、`skin_assets`／`skin_strings`／po 共 12 个皮肤名、两条配方与蓝图纸生成条件、`VASE_FLOWER_MAP` 与燃料常量。
- 未覆盖：动画资源本体未验证；`ondeconstructstructure` 对花瓶的实际可达性（花瓶不是 `structure`，本页未在玩法路径上找到推事件者）；皮肤在游戏内实际外观。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/components/vase]]、[[reference/components/fueled]]、[[reference/components/machine]]、[[reference/components/furnituredecor]]、[[reference/components/furnituredecortaker]]、[[reference/components/workable]]、[[reference/prefabs/coontail]]、[[reference/prefabs/bee-fireflies]]。
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
