---
title: 暴食的汁液、树液采集工具包与糖浆
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 查树液采集工具包的交易、糖木树装拆与收取动作、鲜败汁液，以及糖浆锅区别于普通暴食锅的入料条件。
aliases: [quagmire_sap, quagmire_sap_spoiled, quagmire_sapbucket, quagmire_syrup, 汁液, 毁掉的汁液, 树液采集工具包, 糖浆, 暴食树液, 暴食采树液, 暴食煮糖浆]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/quagmire_recipebook.lua
  - containers.lua
  - entityscript.lua
  - languages/chinese_s.po
  - map/layouts.lua
  - map/static_layouts/events/quagmire_kitchen.lua
  - prefablist.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_pot.lua
  - prefabs/quagmire_sap.lua
  - prefabs/quagmire_sapbucket.lua
  - prefabs/quagmire_sugarwoodtree.lua
  - prefabs/quagmire_syrup.lua
  - prefabs/quagmire_traders.lua
  - quagmire_achievements.lua
  - recipe.lua
  - stategraphs/SGwilson.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的汁液、树液采集工具包与糖浆

## 快速判断

- **买采集工具。** 皮普顿栏的两个配方均给 3 份树液采集工具包，分别按建造者标签收 3 或 2 个 `quagmire_coin1`。用工具候选触发 `TAPTREE`，目标须有 `tappable` 标签，工具本身也须通过收集器条件。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L235-L245) [皮普顿栏接线](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L87-L104) [皮普顿译名](../../../raw/current/scripts/languages/chinese_s.po#L351175-L351177) [动作候选](../../../raw/current/scripts/componentactions.lua#L1667-L1671)
- **找加工容器。** 鲜汁液能走糖浆锅的专用物品测试，普通暴食锅明确排除它。糖浆锅的公共条件还能让带 `quagmire_stewable` 且有 `inventoryitem` 组件、未被持有的实体通过此项测试。最终熬制产量与烧焦规则由活动数据决定。[普通锅](../../../raw/current/scripts/containers.lua#L2365-L2370) [糖浆锅](../../../raw/current/scripts/containers.lua#L2425-L2448) [糖浆锅回调](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L40-L57)
- **区分代码与开局。** 注册文件列在 `PREFABFILES`。工厂调用 `SetPristine` 后，非主模拟返回，主模拟再经 `event_server_data` 请求活动模块。本页核对的交易与布局来自暴食世界。旧模式开房与进局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[汁液与工具加载文件](../../../raw/current/scripts/prefablist.lua#L1012-L1013) [糖浆加载文件](../../../raw/current/scripts/prefablist.lua#L1021-L1023) [活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

本页四个形态均装配 transform、动画、网络和库存物理。以下中文名取同版 `STRINGS.NAMES` 译文。[命名入口](../../../raw/current/scripts/entityscript.lua#L840-L844)

| 注册名／简中名 | 工厂、差异与证据 |
|---|---|
| `quagmire_sap` 汁液 | `MakeSap(name, true)`，播 `idle`，公开添 `quagmire_stewable`。依赖糖浆、烧焦食材，并将 `true` 传入主模拟 `master_postinit`。[工厂和注册](../../../raw/current/scripts/prefabs/quagmire_sap.lua#L6-L45) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351020-L351022) |
| `quagmire_sap_spoiled` 毁掉的汁液 | `MakeSap(name, false)`，共用鲜汁液 build，播 `idle_spoiled`，公开分支省去 `quagmire_stewable` 和鲜汁液依赖表，并将 `false` 传入同一回调。[工厂和注册](../../../raw/current/scripts/prefabs/quagmire_sap.lua#L12-L45) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351030-L351032) |
| `quagmire_sapbucket` 树液采集工具包 | 物品用 `quagmire_sapbucket` 的 `idle`，主模拟走本文件 `master_postinit`。糖木树的公开构造另载入相同动画 build，并在树身初始隐藏 `swap_tapper`、`sap`。[工具包工厂和注册](../../../raw/current/scripts/prefabs/quagmire_sapbucket.lua#L6-L30) [树身动画](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L65-L81) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351025-L351027) |
| `quagmire_syrup` 糖浆 | 食材物品用 `quagmire_syrup` 的 `idle`，公开添 `quagmire_stewable`，声明烧焦食材依赖，主模拟走本文件 `master_postinit`。[依赖、工厂和注册](../../../raw/current/scripts/prefabs/quagmire_syrup.lua#L6-L37) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351155-L351157) |

## 交易与在树上采集

- **交易。** 皮普顿的 `QUAGMIRE_TRADER_MERM2` 栏设 `quagmire_sapbucket` 配方，建造者标签为 `quagmire_shopper`、成本为 3 个旧硬币。折扣条目 `quagmire_sapbucket_cs` 要求 `quagmire_cheapskate`、成本为 2 个旧硬币，显式指向同一 Prefab。两条的 `numtogive` 都设 3。[商人栏](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L87-L104) [交易条目](../../../raw/current/scripts/prefabs/quagmire.lua#L235-L245) [产物和数量字段](../../../raw/current/scripts/recipe.lua#L98-L99) [数量／建造者标签](../../../raw/current/scripts/recipe.lua#L131-L138) [币名](../../../raw/current/scripts/languages/chinese_s.po#L350245-L350247)
- **安装或取下。** 糖木树列在暴食起始布景内，接桶和树侧候选详见 [[reference/prefabs/quagmire-trees-and-spices#砍伐与接桶动作|糖木树的砍伐与接桶动作]]。已登记 `quagmire_tapper` 动作的工具可对带 `tappable` 的目标提供 `TAPTREE`，工具须无 `fire`／`burnt`。执行 `TAPTREE` 再检查树上的 `quagmire_tappable` 组件，若已安装则调用 `UninstallTap`，否则手中物品有 `quagmire_tapper` 才调用 `InstallTap`。公开动作在调用后直接返回 `true`，扣件、替换和返还都须核对组件实现。[布局注册](../../../raw/current/scripts/map/layouts.lua#L992-L997) [糖木树布局条目](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L1163-L1170) [工具候选](../../../raw/current/scripts/componentactions.lua#L1667-L1671) [执行](../../../raw/current/scripts/actions.lua#L4776-L4790)
- **收汁液。** 糖木树的公开工厂预先加 `tappable`。树侧收集器只有在树已无 `tappable` 且未着火时才进入。左键在树有 `tapped_harvestable` 时加入 `HARVEST`，否则此收集器不加入候选。右键在树有该标签且角色装备带 `CHOP_tool` 的物品时加入 `HARVEST`，否则该右键分支加入 `TAPTREE`。接桶后何时或是否改变这些标签仍待核。糖木树同时声明鲜、败两种汁液依赖，暴食成就 `gather_sap` 仅收到 `quagmire_sap` 时累计。这些入口未给出树液灌满、变质或收取的计时与数量。[树的初始标签与活动入口](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L65-L89) [树侧候选](../../../raw/current/scripts/componentactions.lua#L714-L723) [汁液依赖](../../../raw/current/scripts/prefabs/quagmire_sugarwoodtree.lua#L11-L21) [成就测试](../../../raw/current/scripts/quagmire_achievements.lua#L416-L423)

## 糖浆锅的入料条件

糖浆锅 `quagmire_pot_syrup` 的工厂参数为三格、标签 `quagmire_syrup_cooker`。公开容器配置同为三格且禁整组堆叠，物品测试先检查 `quagmire_stewable`，然后满足下列任一条件即可通过。[工厂](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L33-L57) [容器配置与条件](../../../raw/current/scripts/containers.lua#L2425-L2448)

- 物品有 `inventoryitem` 组件且未被持有。
- 物品为鲜汁液 `quagmire_sap`，且容器没有 `takeonly` 标签。

因此「只取」约束在糖浆锅这段物品测试中只限制第二个分支。鲜汁液虽也有食材标签，普通锅、焗烤盘和烤架共用的测试会排除该 Prefab。配方本能编码糖浆和鲜汁液，肉类成就处理烹饪记录时另排除糖浆产物。糖浆作为鲜汁液的依赖及成就的数据值有公开依据，实际投入量与成品生成点仍待核。[普通锅及复用配置](../../../raw/current/scripts/containers.lua#L2365-L2419) [糖浆锅物品测试](../../../raw/current/scripts/containers.lua#L2444-L2448) [依赖](../../../raw/current/scripts/prefabs/quagmire_sap.lua#L6-L10) [配方本食材](../../../raw/current/scripts/components/quagmire_recipebook.lua#L29-L39) [配方本消费](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L171) [成就消费](../../../raw/current/scripts/quagmire_achievements.lua#L72-L85)

## 关联机制导航

| 对象 | 已核验的关系与范围 |
|---|---|
| 活动侧 `quagmire_tapper`、`quagmire_tappable` 与玩家状态图 | 候选收集和实际调用见[交易与在树上采集](#交易与在树上采集)。主模拟玩家状态图对 `TAPTREE` 按 `quagmire_fasthands` 选中／长动作。宿主挂载及组件实现由活动数据提供，Wiki 待建。[候选](../../../raw/current/scripts/componentactions.lua#L714-L723) [状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1552-L1555) |
| 糖浆锅与配方本 | 相关注册归糖浆锅工厂，容器测试见[糖浆锅的入料条件](#糖浆锅的入料条件)。配方本详情见 [[reference/components/quagmire_recipebook#关键接口|暴食配方本]]。[糖浆锅工厂末尾](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L51-L57) [配方本消费](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L171) |

## 待核验问题

- 当前源码快照缺少相应 `quagmire_event_server/prefabs/` 模块及专用活动组件实现。待核采集工具的安装和归还、接桶后 `tappable` 是否及何时移除和 `tapped_harvestable` 何时设置、糖木树的产液与变质、汁液及糖浆物品组件、糖浆锅结算数量和时钟，以及实际复制接线。[活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 验证记录

- 源码审阅为 Steam buildid 26797476，核对 4 个注册及名称、交易配方、公开安装和采集动作、糖浆锅物品测试及配方本、成就消费者。糖木树和糖浆锅的完整实现另属其各自注册。活动数据和运行缺口见上节。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
