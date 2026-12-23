---
title: 暴食的螃蟹陷阱、石蟹与鱼鲜
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 查暴食螃蟹陷阱与淡水钓竿的交易、捕蟹与钓鱼的公共动作，以及蟹肉和三文鱼的生熟注册与食材消费者。
aliases: [quagmire_crabtrap, quagmire_pebblecrab, quagmire_crabmeat, quagmire_crabmeat_cooked, quagmire_salmon, quagmire_salmon_cooked, 螃蟹陷阱, 石蟹, 蟹肉, 熟蟹肉, 三文鱼, 熟三文鱼, 暴食钓鱼, 暴食捕蟹]
tags: [prefab, creature, item, recipe]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/cooker.lua
  - components/fishable.lua
  - components/fishingrod.lua
  - components/quagmire_recipebook.lua
  - components/trap.lua
  - containers.lua
  - entityscript.lua
  - gamelogic.lua
  - languages/chinese_s.po
  - mainfunctions.lua
  - map/layouts.lua
  - map/startlocations.lua
  - map/static_layouts/events/quagmire_kitchen.lua
  - prefablist.lua
  - prefabs/fishingrod.lua
  - prefabs/meats.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_crabtrap.lua
  - prefabs/quagmire_fish.lua
  - prefabs/quagmire_goatkid.lua
  - prefabs/quagmire_pebblecrab.lua
  - prefabs/quagmire_pond.lua
  - prefabs/trap.lua
  - quagmire_achievements.lua
  - standardcomponents.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的螃蟹陷阱、石蟹与鱼鲜

## 快速判断

- **找工具。** 暴食世界的比利交易栏有螃蟹陷阱和淡水钓竿，螃蟹陷阱的配方成本是 1 枚红色马克硬币。钓竿沿用 `fishingrod`，主模拟按暴食模式走专用后置初始化。[交易栏](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L46) [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L209-L223) [钓竿分支](../../../raw/current/scripts/prefabs/fishingrod.lua#L71-L94) [币名](../../../raw/current/scripts/languages/chinese_s.po#L350255-L350257)
- **找食材。** 石蟹是布局中的生物，蟹肉和三文鱼各有生熟物品。要核对暴食盐池的构造和布点，见 [[reference/prefabs/quagmire-salt-and-mushrooms#盐池与盐架|盐池与盐架]]。钓鱼、收陷阱的公共动作和具体局内产物各有证据边界。[石蟹布局](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L3967-L3975) [食材工厂](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L68-L105)
- **找模式。** 注册文件列在 `PREFABFILES`。工厂调用 `SetPristine` 后，非主模拟返回，主模拟再经 `event_server_data` 请求活动模块。加载器登记脚本返回的 Prefab。局内生成还取决于世界、布局和相应动作接线。暴食世界与普通建房选择器的范围见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[清单](../../../raw/current/scripts/prefablist.lua#L977-L983) [石蟹加载项](../../../raw/current/scripts/prefablist.lua#L999-L1002) [加载循环](../../../raw/current/scripts/gamelogic.lua#L234-L237) [登记](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

主体在主模拟分界之前设置网络实体、动画与公开标签。食材和陷阱用 `MakeInventoryPhysics`，该助手添加物理体。[共用食材工厂](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L1-L31) [库存物理](../../../raw/current/scripts/standardcomponents.lua#L379-L394)

| 注册名／简中名 | 工厂、差异与证据 |
|---|---|
| `quagmire_crabtrap` 螃蟹陷阱 | 可携物品形态，`fn` 用 `quagmire_crab_trap` 动画和 `birdtrap.png` 地图图标，公开设置 `trap` 标签，主模拟调用本文件的 `master_postinit`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_crabtrap.lua#L7-L37) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350280-L350282) |
| `quagmire_pebblecrab` 石蟹 | 生物，`fn` 用 `quagmire_pebble_crab` 动画、角色物理与六向朝向，公开设置 `animal`、`prey`、`smallcreature`、`canbetrapped`、`cattoy`、`crab`，调用 `MakeFeedableSmallLivestockPristine` 添 `show_spoilage`、`small_livestock` 标签。主模拟调用本文件的 `master_postinit`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_pebblecrab.lua#L11-L49) [助手](../../../raw/current/scripts/standardcomponents.lua#L976-L978) [小牲畜标签](../../../raw/current/scripts/standardcomponents.lua#L1026-L1029) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350850-L350852) |
| `quagmire_crabmeat` 蟹肉、`quagmire_crabmeat_cooked` 熟蟹肉 | `MakeMeatItem` 从 `data.name`、`data.cooked` 分别注册生、熟食材，主模拟先走共用 `master_postinit` 再走对应 `master_postinit_raw`／`master_postinit_cooked`。生形态加 `cookable`，播放一次 `idle`，熟形态播 `cooked`。[变体包装](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L36-L72) [蟹肉数据](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L91-L105) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350270-L350277) |
| `quagmire_salmon` 三文鱼、`quagmire_salmon_cooked` 熟三文鱼 | 同工厂及回调分工。生三文鱼设 `fish = true`，生形态循环 `idle` 并初始化空 `inst.data`。熟形态仍走通用熟制分支。每个食材都用数据给出的动画 build，带 `meat`、`catfood`、`quagmire_stewable` 标签。[工厂](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L1-L65) [三文鱼数据与注册](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L68-L89) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350980-L350987) |

名称来自上述 `STRINGS.NAMES.QUAGMIRE_*` 的简中译文，实体设置 Prefab 名时按大写注册名查该表。[命名入口](../../../raw/current/scripts/entityscript.lua#L840-L844)

## 捕蟹与钓鱼

- **陷阱。** 比利的配方将 `quagmire_crabtrap` 与普通 `trap` 和 `birdtrap` 分开登记。石蟹条目随暴食起始布景 `Quagmire_Kitchen` 放置，工厂预置 `canbetrapped`。普通陷阱把 `canbetrapped` 设为 `targettag`。通用 `Trap:OnUpdate` 在陷阱已布设时按 `targettag`、范围和目标过滤条件找触发对象。`DoTriggerOn` 在目标的库存物品或掉落组件允许捕获时才记录目标，未通过组件检查时，陷阱仍发 `springtrap`，目标收到 `safelydisarmedtrap`。公共 `trap` 收集器见 `trapsprung` 才给 `CHECKTRAP`，执行再检查目标装有 `trap` 组件后调用 `Harvest`。通用 `Trap:DoSpring` 在捕捉分支根据猎物的组件选表。`inventoryitem.trappable` 取猎物自身的 Prefab，`lootdropper.trappable` 分支取 `GenerateLoot()` 的结果，两条均不满足则清空产物表。`Trap:Harvest` 在已触发分支读取届时的 `lootprefabs` 并逐项生成。操作者有库存时通过 `GiveItem` 尝试交付，否则放在陷阱位置。暴食螃蟹陷阱使用的 `targettag`、`range` 和石蟹的实际 `trappable` 配置仍待活动模块核验。石蟹工厂将蟹肉列作依赖，实际捕获是否给活蟹、何时转成蟹肉与产量须回查活动后置初始化。[交易配方](../../../raw/current/scripts/prefabs/quagmire.lua#L209-L223) [起始布景](../../../raw/current/scripts/map/startlocations.lua#L140-L145) [布局注册](../../../raw/current/scripts/map/layouts.lua#L992-L997) [石蟹首条布局](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L3967-L3975) [普通陷阱的目标标签](../../../raw/current/scripts/prefabs/trap.lua#L78-L81) [通用目标过滤与触发](../../../raw/current/scripts/components/trap.lua#L180-L210) [动作候选](../../../raw/current/scripts/componentactions.lua#L899-L903) [动作执行](../../../raw/current/scripts/actions.lua#L1687-L1692) [触发选表](../../../raw/current/scripts/components/trap.lua#L270-L299) [收取时生成与交付](../../../raw/current/scripts/components/trap.lua#L350-L379) [蟹肉依赖](../../../raw/current/scripts/prefabs/quagmire_pebblecrab.lua#L6-L9)
- **钓竿。** 比利的 `quagmire_shopper` 配方收 3 个 `quagmire_coin1`，`quagmire_cheapskate` 配方收 2 个同种币，两条的产物均为 `fishingrod`。手持钓竿的公开候选要求目标有 `fishable` 标签且竿上目前没有已捕获的鱼。执行 `FISH` 调 `StartFishing`，后续 `REEL` 按是否已钩鱼、正在咬钩分别收线、钩鱼或停钓。通用 `fishable:HookFish` 从目标的选鱼回调或鱼表取名，再生成鱼。盐池的公开工厂声明三文鱼依赖，主模拟调用活动模块中对应的回调。盐池实际挂载的钓鱼组件、选鱼来源和耗竭行为仍待核。完整钓竿状态见 [[reference/components/fishingrod#状态与事件顺序|钓竿状态与事件]]。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L211-L218) [候选](../../../raw/current/scripts/componentactions.lua#L1272-L1277) [执行](../../../raw/current/scripts/actions.lua#L1889-L1909) [钓竿钩鱼](../../../raw/current/scripts/components/fishingrod.lua#L146-L156) [实际选鱼和生成](../../../raw/current/scripts/components/fishable.lua#L58-L79) [盐池依赖](../../../raw/current/scripts/prefabs/quagmire_pond.lua#L7-L10) [盐池回调](../../../raw/current/scripts/prefabs/quagmire_pond.lua#L38-L49)

## 关联机制导航

| 对象 | 已核验的关系与范围 |
|---|---|
| `trap`、`fishable`、`fishingrod` | 公共动作各查实际挂载组件。暴食钓竿公开挂 `fishingrod`，盐池、石蟹和螃蟹陷阱的主模拟分支各自请求活动模块。它们实际挂载的组件、Brain、状态图与复制接线仍待核。普通陷阱的公开实现见 [[reference/prefabs/traps#注册与构造|陷阱与捕鸟陷阱]]，组件入口见 [[reference/components/trap]]、[[reference/components/fishable]]。[钓竿挂载](../../../raw/current/scripts/prefabs/fishingrod.lua#L65-L87) [盐池回调](../../../raw/current/scripts/prefabs/quagmire_pond.lua#L38-L44) [石蟹回调](../../../raw/current/scripts/prefabs/quagmire_pebblecrab.lua#L38-L44) [陷阱回调](../../../raw/current/scripts/prefabs/quagmire_crabtrap.lua#L26-L32) |
| 生熟食材与 `cookable` | 生食材的 `cookable` 标签和熟态依赖是公开证据。普通烹饪执行要求实际 `cookable` 组件，调用 `Cook` 后才把生成产物交还玩家。暴食两对食材的烹饪回调实际配置、鲜度及食用组件待核。见 [[reference/components/cookable]]。[生熟工厂与依赖](../../../raw/current/scripts/prefabs/quagmire_fish.lua#L36-L105) [执行](../../../raw/current/scripts/actions.lua#L2014-L2040) [烹饪组件](../../../raw/current/scripts/components/cooker.lua#L12-L31) |
| 食材容器、配方本与成就 | 通用暴食锅的物品测试读取 `quagmire_stewable`，并按原料是否已持有和容器是否只取等条件继续判定。配方本将熟三文鱼、熟蟹肉编为食材 ID。暴食肉类成就把蟹肉和三文鱼的生熟形态都列入肉类，扫描 `data.ingredients`，跳过产物为糖浆的记录。同一肉类表另含 `meats.lua` 的暴食小肉两项，它们由该文件注册。[容器测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [配方本条目](../../../raw/current/scripts/components/quagmire_recipebook.lua#L23-L39) [配方本消费](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L171) [成就表](../../../raw/current/scripts/quagmire_achievements.lua#L18-L24) [成就判定](../../../raw/current/scripts/quagmire_achievements.lua#L72-L85) [小肉注册](../../../raw/current/scripts/prefabs/meats.lua#L927-L928) |

## 待核验问题

- 本快照未收录 `requireeventfile` 请求的 `quagmire_event_server/prefabs/quagmire_crabtrap`、`quagmire_pebblecrab`、`quagmire_fish`、`quagmire_pond`、`fishingrod` 对应模块。公开工厂能确认各自的回调入口。待核项包括螃蟹陷阱的 `targettag`、`range` 和布防判定，石蟹的 `trappable` 配置与捕捉、宰杀结算，盐池钓鱼组件与鱼表耗竭，烧烤产物与计时，以及各宿主的主模拟组件和状态复制。[活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 验证记录

- 源码审阅为 Steam buildid 26797476，核对 6 个注册名及简中名称、可见构造、公开候选与执行条件、布局及食材消费者。活动数据和运行缺口见上节。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
