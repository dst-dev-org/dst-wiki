---
title: 暴食的锅、法国砂锅与挂锅装置
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 对照暴食大锅、锅、糖浆锅和大小法国砂锅的格数及入料条件，追挂锅装置、投料时的容器落地尝试与存入失败处理。
aliases: [quagmire_pot, quagmire_pot_small, quagmire_pot_syrup, quagmire_pot_hanger, quagmire_pot_hanger_item, quagmire_casseroledish, quagmire_casseroledish_small, 大锅, 锅, 糖浆锅, 大法国砂锅, 小法国砂锅, 挂锅装置, 暴食锅怎么加料, 暴食糖浆锅]
tags: [prefab, actions, recipe, fx, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/container.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - containers.lua
  - entityscript.lua
  - languages/chinese_s.po
  - prefablist.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_casseroledish.lua
  - prefabs/quagmire_crates.lua
  - prefabs/quagmire_pot.lua
  - prefabs/quagmire_pot_hanger.lua
  - prefabs/quagmire_traders.lua
  - prefabs/wilson.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的锅、法国砂锅与挂锅装置

## 快速判断

- 大锅和大法国砂锅用四格，锅、小法国砂锅和糖浆锅用三格，公开配置均关闭整组堆叠。普通配置排除鲜汁液，糖浆锅给鲜汁液专设入料分支。[容器配置](../../../raw/current/scripts/containers.lua#L2345-L2448)
- 投料时可能先尝试放下自己持有的活动容器，并调用开启，再尝试存入。存入失败时尝试交还原料，已经发生的放下和开启不会回滚。[打开](../../../raw/current/scripts/actions.lua#L1101-L1134) [投料](../../../raw/current/scripts/actions.lua#L2544-L2590)
- 三个加载文件都在公开清单里，工厂的活动后置初始化另走 `event_server_data`。局内的炊具交易与模式入口分别见[挂锅装置与取得渠道](#挂锅装置与取得渠道)和 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[砂锅加载](../../../raw/current/scripts/prefablist.lua#L975) [锅和挂锅装置加载](../../../raw/current/scripts/prefablist.lua#L1007-L1008) [活动加载](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

| 注册名／简中名 | 共同构造、形态与差异 |
|---|---|
| `quagmire_pot` 大锅、`quagmire_pot_small` 锅 | `MakePot` 按后缀注册，分别传 4 和 3，均使用库存物理、联网动画和 `quagmire_stewer`、`quagmire_pot`。主模拟向活动 `master_postinit` 传后缀和格数。[构造与注册](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L17-L57) [大锅名称](../../../raw/current/scripts/languages/chinese_s.po#L350880-L350882) [锅名称](../../../raw/current/scripts/languages/chinese_s.po#L350905-L350907) |
| `quagmire_pot_syrup` 糖浆锅 | 同厂，后缀 `_syrup`、三格，并加 `quagmire_syrup_cooker`。公开构造从挂锅装置动画取 `goop_syrup` 符号。[构造与注册](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L27-L57) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350910-L350912) |
| `quagmire_casseroledish` 大法国砂锅、`quagmire_casseroledish_small` 小法国砂锅 | 另一 `MakePot` 工厂，库存物理、联网动画与 `quagmire_stewer`、`quagmire_casseroledish`。默认隐藏的 `goop` 取自烤箱动画。活动主模拟收到各自后缀和 4／3 格。[构造、回调与注册](../../../raw/current/scripts/prefabs/quagmire_casseroledish.lua#L17-L52) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350235-L350242) |
| `quagmire_pot_hanger` 挂锅装置 | `fn` 构建场上联网 FX，默认隐藏鼠标高亮与三种锅内容符号。主模拟调用 `master_postinit(inst, AddHighlightChildren, OnPotSteam)`，依序传入实例、高亮函数和蒸汽函数。[构造](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L69-L103) [注册](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L129-L130) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350895-L350897) |
| `quagmire_pot_hanger_item` 挂锅装置 | `itemfn` 构建库存物理、联网与 `item` 动画，主模拟调用 `master_postinit_item`。它与场上形态互列依赖。[依赖](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L7-L15) [构造与注册](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L105-L130) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350900-L350902) |

## 普通锅与法国砂锅的入料规则

四格和三格均用 `cooker` 类型的容器界面，`acceptsstacks = false`。普通锅的 `itemtestfn` 同时用于大、小法国砂锅及 [[reference/prefabs/quagmire-cooking-stations#关联机制导航|大、小烤架]]。先要求 `quagmire_stewable` 标签且物品 Prefab 不是鲜汁液 `quagmire_sap`，再看两个可通过的分支。[普通配置与共享关系](../../../raw/current/scripts/containers.lua#L2345-L2419)

- 物品有 `inventoryitem` 组件且无直接持有者，在这一步可通过，即使带 `preparedfood`、`overcooked` 或容器带 `takeonly`。
- 否则，物品不得是 `spoiled_food`，也不得带 `preparedfood` 或 `overcooked`，容器须无 `takeonly`。[物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370)

两条路径的「持有」按物品组件的直接持有者判断。容器的 `CanTakeItemInSlot` 另检查库存物品、容器限制、装备模式与槽位。[持有的定义](../../../raw/current/scripts/components/inventoryitem.lua#L462-L464) [容器的完整检查](../../../raw/current/scripts/components/container.lua#L269-L296)

糖浆锅用独立三格配置。物品先须带 `quagmire_stewable`，再满足下列任一条件：有 `inventoryitem` 且无直接持有者，或物品是鲜汁液且容器无 `takeonly`。鲜败汁液的构造与树液采集见 [[reference/prefabs/quagmire-sap-and-syrup#糖浆锅的入料条件|糖浆锅的入料条件]]。[糖浆锅配置和测试](../../../raw/current/scripts/containers.lua#L2425-L2448)

## 从投料候选到容器落地

1. 持有带 `quagmire_stewable` 的物品且其 Prefab 不是 `spoiled_food` 时，若目标有 `quagmire_stewer` 且其容器 Replica 已由此玩家打开，燃料收集器跳过添料候选。物品收集器另按所有者、目标可开、非只读、坐骑等条件提供 `STORE`。[燃料候选](../../../raw/current/scripts/componentactions.lua#L1310-L1329) [存入候选](../../../raw/current/scripts/componentactions.lua#L1373-L1404)
2. `STORE` 的普通玩家分支先走 `CanTakeItemInSlot`。目标同时有 `quagmire_stewer` 和 `inventoryitem` 组件时会进入强制打开路径，若目标的最外层持有者是别人就静默返回。随后按 `acceptsstacks` 从原持有者取物。成功取到原料时，若目标由自己持有，先调用 `DropItem` 尝试放下容器，再按该路径调用容器或代理的 `Open`。锁槽可能使掉落提前返回，动作继续尝试存入。最后容器的 `GiveItem` 会重新检查能否接收，其结果决定是否进入存入失败处理。失败时，有 `playercontroller` 且已附接客户端控制器的玩家走物品栏 `GiveItem`，放不下时可触发该接口的落地回退。其他情况走 `GiveActiveItem`。原料有效且已有活动物品时，先尝试用 `GiveItem` 归还原活动物品，调用未成功时尝试掉落仍在活动栏的原物品，随后清空活动栏。接着处理有效原料，若拾取回调未接管，就调用 `SetActiveItem`。原料已锁定在槽位时，`SetActiveItem` 在设置活动物品和调用 `DropItem` 之前结束（开发分支触发断言，其他分支直接返回）。原料未锁定在槽位且允许进入容器时设为活动物品，未锁定在槽位但不允许进入容器时尝试掉落原料。动作未检查交回的结果，也没有回滚已发生的掉落或开启。[投料执行](../../../raw/current/scripts/actions.lua#L2544-L2590) [容器再次检查](../../../raw/current/scripts/components/container.lua#L447-L451) [掉落门禁](../../../raw/current/scripts/components/inventory.lua#L721-L731) [活动栏接收](../../../raw/current/scripts/components/inventory.lua#L1012-L1027) [原活动物品的归还](../../../raw/current/scripts/components/inventory.lua#L570-L586) [活动物品设置与掉落](../../../raw/current/scripts/components/inventory.lua#L1250-L1264) [物品栏回退](../../../raw/current/scripts/components/inventory.lua#L1208-L1210)
3. 直接打开也有先掉落的分支。目标被持有且满足活动容器条件时，公共动作依持有者为玩家自身、口袋维度容器或已打开容器走相应掉落路径，再按可见性等条件决定发送打开事件及打开容器。[打开动作](../../../raw/current/scripts/actions.lua#L1101-L1134)

## 挂锅装置与取得渠道

| 入口 | 与本页对象的关系 |
|---|---|
| 木箱与安装 | `pot_hanger` 套件数据列出挂锅装置物品与锅，`oven` 套件列出烤箱物品与小法国砂锅。装置的活动物品初始化是追查安装条件的入口，共用公开动作见 [[reference/prefabs/quagmire-cooking-stations#安装与木箱|炊具安装]]，木箱配方和拆包条件见 [[reference/prefabs/quagmire-old-street-and-crates#炊具木箱与拆包|炊具木箱与拆包]]。[套件表](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L15-L35) [装置物品回调](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L118-L126) |
| 大锅、大法国砂锅、糖浆锅交易 | 皮普顿的配方栏为每件列出 4 个旧硬币的 `quagmire_shopper` 条目和 3 个的 `quagmire_cheapskate` 折扣条目，折扣指向相同物品。[常价及折扣](../../../raw/current/scripts/prefabs/quagmire.lua#L238-L248) [皮普顿栏](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L87-L104) [旧硬币名称](../../../raw/current/scripts/languages/chinese_s.po#L350245-L350247) |
| 火坑与锅交互 | 对有 `quagmire_cookwaretrader` 标签的目标，`quagmire_stewer` 收集器给 `GIVE`。当执行到 `quagmire_cookwaretrader` 组件分支，返回 `AcceptCookware(doer, invobject)` 的结果。火坑配活动组件的入口见烤架页。[候选](../../../raw/current/scripts/componentactions.lua#L1661-L1665) [执行](../../../raw/current/scripts/actions.lua#L2342-L2350) |
| 挂锅装置的复制与蒸汽 | 客端取得父火坑时登记高亮，装置移除时从父列表删除自己。收到 `_steam` 创建本地临时蒸汽和音效，动画结束移除。[高亮](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L17-L25) [蒸汽和清理](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L27-L67) [监听和活动回调](../../../raw/current/scripts/prefabs/quagmire_pot_hanger.lua#L85-L102) |
| 产物和角色入口 | 锅、砂锅声明 `quagmire_food` 和 [[reference/prefabs/quagmire-tableware-and-cooking-buff|烧焦食材]] 为依赖，构造也声明 `_overcooked` 库存图。威尔逊在暴食分支加 `quagmire_potmaster`。产物选择、烧焦条件、标签对时间的修正由实际活动消费者决定。[锅依赖与资源](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L1-L15) [砂锅依赖与资源](../../../raw/current/scripts/prefabs/quagmire_casseroledish.lua#L1-L15) [角色标签](../../../raw/current/scripts/prefabs/wilson.lua#L68-L73) |

## 验证记录

- 2026-11-28，Steam buildid 26797476。核验七个注册、名称、格数、普通锅和糖浆锅入料条件、公开投料与打开副作用、挂锅装置表现和取得入口。
- 缺 `quagmire_event_server`。容器在活动主模拟的实际挂载、燃料与计时、成品如何盛装、烧焦判定及生成未核验。[活动加载](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
