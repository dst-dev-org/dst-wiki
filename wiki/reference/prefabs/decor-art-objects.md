---
title: "空画框与展示摆件（decor_pictureframe／decor_centerpiece／decor_portraitframe）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "空画框是小木牌族之外另一族 drawable 宿主（小木牌族的 minisign／minisign_drawn 与相框共 3 个 prefab 挂该组件）：被羽毛笔写上附近物品的库存图样后锁定、名字随图样变；中央摆件（艺术？）与画像（愉快画像）是同厂工厂出的纯展示摆件，只换 build 与皮肤。绘制链主章节归标志牌页，皮肤机制归本批餐桌页。"
aliases: ["decor_pictureframe", "decor_pictureframe_cawnival", "decor_pictureframe_fantasy", "decor_pictureframe_hallowed", "decor_pictureframe_handmade", "decor_pictureframe_rose", "decor_pictureframe_western", "decor_pictureframe_blueprint", "decor_centerpiece", "decor_centerpiece_cawnival", "decor_centerpiece_fantasy", "decor_centerpiece_hallowed", "decor_centerpiece_handmade", "decor_centerpiece_rose", "decor_centerpiece_western", "decor_centerpiece_blueprint", "decor_portraitframe", "decor_portraitframe_cawnival", "decor_portraitframe_fantasy", "decor_portraitframe_hallowed", "decor_portraitframe_handmade", "decor_portraitframe_rose", "decor_portraitframe_western", "decor_portraitframe_blueprint", "空画框", "装裱的画", "艺术？", "愉快画像", "画像摆件", "中央摆件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/decor_pictureframe.lua", "prefabs/furniture_decor_items.lua", "prefabs/minisign.lua", "components/drawable.lua", "components/furnituredecor.lua", "components/furnituredecortaker.lua", "prefabs/furniture_tables.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabs.lua", "skin_assets.lua", "skin_strings.lua", "prefabs/blueprint.lua", "recipes.lua", "actions.lua", "componentactions.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 空画框与展示摆件（decor_pictureframe／decor_centerpiece／decor_portraitframe）

## 快速判断

- 职责与适用：三族餐桌摆件。`decor_pictureframe`（空画框）是原版三处挂 `drawable` 组件的实体之一（小木牌族两处：[minisign](../../../raw/current/scripts/prefabs/minisign.lua#L184-L184)、[minisign_drawn](../../../raw/current/scripts/prefabs/minisign.lua#L236-L236)）：被羽毛笔写上附近物品的库存图样、把图样覆盖到 `SWAP_SIGN` 符号上并锁定，显示名跟着图样走；`decor_centerpiece`（艺术？）与 `decor_portraitframe`（愉快画像）由同一个工厂出，只有动画与浮水参数，没有 `drawable`／`machine`／`fueled`／`workable` 这类主动交互组件（交互侧只有 `furnituredecor`／`inspectable`／`MakeHauntable`）。
- 优先使用：画图／取图的完整链在 [[reference/prefabs/signs|标志牌与绘画]]，本页只写**相框侧差异**；新增同型摆件用 `furniture_decor_items.lua` 的数据表（见"典型接入"）。
- 重要副作用：相框画上后 `SetCanDraw(false)`，除非「燃烧过且当前无图样」否则不能重画；图样名写进 `net_string` 并替换显示名（`{item}画`／`装裱的画`）。
- 修改边界：皮肤机制（`PREFAB_SKINS`→`CreatePrefabSkin`→`*_init_fn`）统一在 [[reference/prefabs/decor-tableware]] 的"皮肤与蓝图纸"小节；`drawable` 接口归 [[reference/components/drawable]]；摆放／取回归 [[reference/components/furnituredecor]]、[[reference/components/furnituredecortaker]]。本页不重复这些机制，也不覆盖小木牌的种下／挖掘流转。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `decor_pictureframe` | `Prefab("decor_pictureframe", fn, assets)`（[L178](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L178-L178)）；pristine 前加 `drawable`／`furnituredecor` 双标签（[L127-L128](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L127-L128)），并先建 `net_string _imagename`（[L131](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L131-L131)） | 组件：`drawable`（带 `SetOnDrawnFn`；小木牌两处也各有）、`furnituredecor`、`inspectable`（`getstatus` 未画态）、`inventoryitem`、`MakeSmallBurnable`（自定 ignite／extinguish）、`MakeSmallPropagator`、`MakeHauntable`（[L146-L167](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L146-L167)）；两端都有 `displaynamefn`，客户端另听 `imagenamedirty` |
| `decor_centerpiece` | 动态工厂 `MakeDecorItem(name, bank, build, data)`（[L2-L81](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L2-L81)）；数据表只有 `float = {"med", 0.05, 0.68}`（[L85-L89](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L85-L89)） | 工厂固定给 `furnituredecor`、`inspectable`、`inventoryitem`、`MakeHauntable`、`MakeSmallBurnable`、`MakeSmallPropagator`；`put_on_furniture`／`onburnt`／`onsave`／`onload` 等钩子本族均为 nil |
| `decor_portraitframe` | 同工厂；数据表只有 `float = {"med", 0.05, 0.64}`（[L91-L95](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L91-L95)） | 与 `decor_centerpiece` 的差异只有 build 名与浮水参数；文件末尾 `return unpack(decor_items)` 一次返回两件（[L98](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L98-L98)），该文件因此登记在 `prefablist` 里，不在单个 prefab 文件名下 |
| 三族各 6 个皮肤＋各自 `*_blueprint` | 皮肤在 `PREFAB_SKINS` 登记（[prefabskins.lua L611-L655](../../../raw/current/scripts/prefabskins.lua#L611-L655)）；蓝图纸由配方动态生成（[blueprint.lua L239-L244](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)） | 变体清单见下表；蓝图纸生成条件见 [[reference/prefabs/decor-tableware]] 的注册表注 |

名称核验：`STRINGS.NAMES.DECOR_PICTUREFRAME`＝空画框、`…_DRAWING`＝装裱的画、`…_DRAWN`＝`{item}画`、`DECOR_CENTERPIECE`＝艺术？、`DECOR_PORTRAITFRAME`＝愉快画像（[po:344769-344802](../../../raw/current/scripts/languages/chinese_s.po#L344769-L344802)）。后两个名字不是笔误：注册名与简中名都对不上字面语义，检索时按注册名走。

配方与科技：艺术？＝树枝 1＋石头 1＋燧石 1＋金块 1；空画框＝木头 2＋树枝 2；愉快画像＝木头 2＋树枝 2＋金块 1＋羽毛笔 1；三条都 `TECH.CARPENTRY_TWO`＋`station_tag="carpentry_station"`（[recipes.lua L1038-L1042](../../../raw/current/scripts/recipes.lua#L1038-L1042)）。三条都无 `placer`，成品进背包；因为科技等级有正项且非 `nounlock`，三族各有一张蓝图纸。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`drawable` | 只挂在相框：存图样四字段、锁 `candraw`、回调 `SetOnDrawnFn` | 仅 `decor_pictureframe`；服务端存读，客户端无该组件 | [[reference/components/drawable]]；[挂载](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L146-L147) |
| 同步：`net_string _imagename` ＋ `imagenamedirty` | 图样"来源名"的同步字段；脏事件里把 `drawnameoverride` 设成"装裱的画" | 两端；客户端只读 | [建字段](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L131-L133)、[脏回调](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L18-L20) |
| 组件：`furnituredecor`／`inspectable` | 相框与两件摆件都能摆上餐桌；`getstatus` 只在"无图样"时返回 `UNDRAWN` | 两端（标签）／服务端（状态） | [[reference/components/furnituredecor]]；[状态](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L83-L87) |
| 动作：`DRAW` | 手持 `drawingtool` 对 `drawable` 目标；相框的 `CanDraw()` 决定动作成不成立 | 目标须 `candraw` 为真 | [候选](../../../raw/current/scripts/componentactions.lua#L1143-L1147)、[执行](../../../raw/current/scripts/actions.lua#L4283-L4296) |
| 关联 Prefab：`ash` | 燃烧器的默认烧毁回调 `DefaultBurntFn` 做的是「非海洋落点落 1 个灰烬后移除」，图样随之丢失 | 相框只自定 ignite／extinguish，不自定 burnt | [DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L31-L44)、[自定 ignite／extinguish](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L70-L81) |
| 资源：`decor_pictureframe.zip`＋4 张库存图集 | 相框预载 `inventoryimages1..4` 的 `ATLAS_BUILD`，供画图时按图样查图集 | 相框独有；摆件只声明自己的 anim | [assets](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L1-L10) |
| 关联 Prefab：三族 6＋6＋6 个皮肤 | 只换 build 与库存图标，不改组件 | 见"变体清单" | [[reference/prefabs/decor-tableware]]；[相框 init](../../../raw/current/scripts/prefabskin.lua#L318-L331) |

## 关键流程

### 相框的绘制差异（DRAW 链只写相框侧）

1. **能不能画**：`DRAW` 的执行前置是目标的 `drawable:CanDraw()`（[L4283-L4296](../../../raw/current/scripts/actions.lua#L4283-L4296)）；相框刚造出来时 `candraw` 默认 `true`，画上图样后由自己的回调关掉。
2. **写图**：`drawable:OnDrawn(image, src, atlas, bgimage, bgatlas)` → 相框的 `item_frame_ondrawn` 覆盖 `SWAP_SIGN`（有背景图时再覆盖 `SWAP_SIGN_BG`），然后 `SetCanDraw(false)`，并把名字置成 `src.drawnameoverride` 或 `src:GetBasicDisplayName()`（[L41-L57](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L41-L57)）。
3. **换图标与名字**：`SetImageNameAndIcon` 先写 `net_string`，再按皮肤拼 `<皮肤或本体>_drawn` 换库存图（[L22-L39](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L22-L39)）；显示名用 `DECOR_PICTUREFRAME_DRAWN` 模板（"`{item}画`"），空名回落"空画框"（[L12-L16](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L12-L16)）。
4. **怎么清图**：只有 `image == nil` 分支会清两个符号；此时**且当前没在燃烧**才恢复 `SetCanDraw(true)`（[L59-L67](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L59-L67)）。注意 `src == nil` 不是清图，只是名字为空。
5. **燃烧锁**：点燃时 `SetCanDraw(false)`，熄灭时只有"无图样"才解锁（[L70-L81](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L70-L81)）。
6. **存读档**：`OnSave` 只在"图样名与 `STRINGS.NAMES[图样大写名]` 不同"时才写 `imagename`；`OnLoad` 先看 `drawable` 回放出来的图样，再决定用存的名字还是默认命名的名字（[L89-L111](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L89-L111)）。顺序依赖 `drawable` 自己的 `OnSave`／`OnLoad`（[L83-L96](../../../raw/current/scripts/components/drawable.lua#L83-L96)）。

### 两件展示摆件的构造差异

- 工厂一次产出两件：动画 bank／build 同名字符串，`build` 传 nil 时等于 bank（[L9-L15](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L9-L15)）；`data.float` 决定做不做浮水（[L33-L36](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L33-L36)）。
- 钩子全在数据表里：`common_postinit`（pristine 之前）、`put_on_furniture`、`onburnt`、`onsave`／`onload`、`master_postinit`（[L38-L75](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L38-L75)）。两族都没填，所以行为就是"能摆、能捡、能烧、能作祟"。
- 没有 `drawable`／`machine`／`fueled`／`workable`／`deployable`：摆件不可画、不可开关、不可锤。

### 变体清单（皮肤机制见主章节）

| 族 | 6 个皮肤注册名（简中实显名） | init_fn 与额外资产 |
|---|---|---|
| `decor_pictureframe` | cawnival（鸦年华画框）、fantasy（怒放边境）、hallowed（迷魂边框）、handmade（舒适画框）、rose（玫瑰画框）、western（客厅相框）（[po:398629-398657](../../../raw/current/scripts/languages/chinese_s.po#L398629-L398657)） | `decor_pictureframe_init_fn`＝`basic_init_fn`＋服务端 `RefreshImage`（[L318-L331](../../../raw/current/scripts/prefabskin.lua#L318-L331)）；每皮肤多一张 `<皮肤>_drawn` 库存图（[skin_assets L124-L129](../../../raw/current/scripts/skin_assets.lua#L124-L129)） |
| `decor_centerpiece` | cawnival（鸦年华之鸣）、fantasy（茂盛之角）、hallowed（安息桌搭）、handmade（树之陪伴）、rose（三重绽放）、western（一对半牛轭）（[po:398504-398532](../../../raw/current/scripts/languages/chinese_s.po#L398504-L398532)） | 只有 `decor_centerpiece_init_fn`／`clear_fn`（[L298-L299](../../../raw/current/scripts/prefabskin.lua#L298-L299)） |
| `decor_portraitframe` | cawnival（蓝羽少鸦）、fantasy（鱼纳斯的诞生）、hallowed（尖叫）、handmade（戴珍珠耳环的少鱼）、rose（韦恩）、western（坠入）（[po:398659-398687](../../../raw/current/scripts/languages/chinese_s.po#L398659-L398687)） | 只有 `decor_portraitframe_init_fn`／`clear_fn`（[L332-L333](../../../raw/current/scripts/prefabskin.lua#L332-L333)） |

皮肤名统一为 `<本体>_<事件>`，全部 `type = "item"`、`rarity = "Distinguished"`、`rarity_modifier = "Woven"`（[skinprefabs.lua L3848-L3859](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3848-L3859)）；英文名与描述在 [skin_strings.lua L1339-L1350](../../../raw/current/scripts/skin_strings.lua#L1339-L1350)。相框的皮肤还有一处特殊性：换皮肤后必须重算图标，否则「已画」状态会退回未画图标（[L22-L33](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L22-L33)）。

## 典型接入

### 在模组里新增一款纯展示摆件

- 前提与选择：原版 `furniture_decor_items.lua` 里的 `MakeDecorItem` 与 `decor_items` 是**文件局部符号**，文件末尾只把两个 `Prefab` `return unpack(decor_items)` 出去（[L2](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L2-L2)、[L80-L98](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L80-L98)）。所以原版那种"往 `decor_items` 里 `table.insert`"的写法只在直接改原版文件时成立，模组照抄不到；模组侧用下面的自有工厂，或者只把它当原版结构说明。
- 生效与撤销：能摆上餐桌、能捡、能烧所需要的三件是 `furnituredecor` 标签/组件、`inventoryitem` 与主模拟的燃烧器；`float` 走 `MakeInventoryFloatable`（参数是"前缀, 参数1, 参数2"，`nil` 表示不做浮水）。
- 资源与登记：复用原版 build（如 `decor_centerpiece`）随游戏自带；自定义 build 要自备 `anim/<bank>.zip`。文件放进模组并加进 `PrefabFiles`，工厂返回的 `Prefab` 才会被收集。

```lua
-- 自有 prefab 文件 mymod_centerpiece.lua：最小同构工厂 + 一个注册
local function MakeDecorItem(name, bank, build, data)
	data = data or {}
	local assets = { Asset("ANIM", "anim/" .. bank .. ".zip") }
	if build ~= nil and build ~= bank then
		table.insert(assets, Asset("ANIM", "anim/" .. build .. ".zip"))
	end
	local function fn()
		local inst = CreateEntity()
		inst.entity:AddTransform()
		inst.entity:AddAnimState()
		inst.entity:AddFollower()
		inst.entity:AddNetwork()
		MakeInventoryPhysics(inst)
		inst.AnimState:SetBank(bank)
		inst.AnimState:SetBuild(build or bank)
		inst.AnimState:PlayAnimation("idle")
		inst:AddTag("furnituredecor")
		if data.float ~= nil then
			MakeInventoryFloatable(inst, data.float[1], data.float[2], data.float[3])
		end
		inst.entity:SetPristine()
		if not TheWorld.ismastersim then
			return inst
		end
		inst:AddComponent("furnituredecor")
		inst:AddComponent("inspectable")
		inst:AddComponent("inventoryitem")
		MakeHauntable(inst)
		MakeSmallBurnable(inst)
		MakeSmallPropagator(inst)
		return inst
	end
	return Prefab(name, fn, assets)
end

return MakeDecorItem("mymod_centerpiece", "decor_centerpiece", nil, { float = { "med", 0.05, 0.66 } })
```

- 调整与验证：原版工厂的 `put_on_furniture`／`onburnt`／`onsave`／`onload`／`common_postinit`／`master_postinit` 钩子可按需照抄（[L38-L75](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L38-L75)）；`bank` 与 `build` 不同名时要补第二条动画 Asset（[L9-L12](../../../raw/current/scripts/prefabs/furniture_decor_items.lua#L9-L12)）。示例按源码模式编写、未实际运行；原版那两个注册仍由游戏自己加载，本示例不改它。

## 常见陷阱与限制

- **误区：相框靠 `sign` 标签锁定**。锁定发生在相框自己的 `OnDrawnFn` 里，与小木牌"按 `sign` 标签分叉"的写法不同；相框根本没有 `sign` 标签，只有 `drawable`／`furnituredecor`（[L127-L128](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L127-L128)）。
- **边界：画上就改不了**。除了「燃烧中 → 熄灭且无图样」这一条，没有解除锁定的入口；取出重摆、换皮肤都不清图样（图样四字段随 `drawable` 存读）。
- **边界：图样名 ≠ 图样**。`_imagename` 只是"画的是谁"的显示用字符串；真正的图样是 `drawable` 的 image／atlas／bgimage／bgatlas 四字段，二者分开存（[L89-L111](../../../raw/current/scripts/prefabs/decor_pictureframe.lua#L89-L111)）。
- **待核验：图样在客户端怎么显示**。Lua 侧只有名字进网络（`net_string`）；全 `scripts` 检索 `drawable` 未见 replica／同步白名单文件，客户端也没有 `drawable` 组件。客户端能否看到图样取决于引擎对 `AnimState:OverrideSymbol` 的处理，本页不把它写成已核验结论。
- **边界：摆件不可画**。`decor_centerpiece`／`decor_portraitframe` 没有 `drawable`，羽毛笔对它们出不了 `DRAW`；要"带画的墙饰"只有相框一族。
- **边界：三族都不可锤**。没有 `workable`／`deconstructable`，回收只有拾起；摆上餐桌是 GIVE，不是部署（没有 `placer`／`deployable`，对比 [[reference/components/workable]]）。
- **重名提醒**：`decor_pictureframe`（空画框，可画宿主）与 `decor_portraitframe`（愉快画像，纯摆件）只差一个音节，中文名与能力完全不同；引用时逐字对注册名。

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873。相框全文（标签、net_string、drawable 回调、燃烧、存读、图标）、工厂全文（组件表与 6 个钩子）、三族皮肤注册与 init_fn、三张蓝图纸的生成条件、三条配方、po 名称 5 键＋18 个皮肤名；`AddComponent("drawable")` 全 scripts 反查共 3 处／2 个文件／3 个 prefab（相框、`minisign`、`minisign_drawn`）。
- 未覆盖：图样的客户端可见性（见"常见陷阱"待核验项）；皮肤实际外观；「艺术？」「愉快画像」的模型与动画资源本体。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/prefabs/signs|标志牌与绘画]]、[[reference/prefabs/decor-tableware]]、[[reference/components/drawable]]、[[reference/components/furnituredecor]]、[[reference/components/furnituredecortaker]]、[[reference/components/workable]]。
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
