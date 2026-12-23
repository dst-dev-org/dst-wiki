---
title: "洞穴探险者的桥梁套件（rope_bridge_kit）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "绳桥的合成物品包：绳×2＋木板×4 合成、最多 10 堆叠，部署时沿瓦片射线检查一次最多铺 6 格绳桥，每格消耗一枚、逐格延时排队给洞穴的 ropebridgemanager 建瓦片与桥面 FX；仅洞穴可用，地震期间禁止部署。"
aliases: ["rope_bridge_kit", "洞穴探险者的桥梁套件", "绳桥套件", "桥梁套件", "绳桥", "Spelunker's Bridge Kit", "rope_bridge_kit_placer"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rope_bridge.lua", "components/deployable.lua", "componentutil.lua", "components/ropebridgemanager.lua", "prefabs/cave.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴探险者的桥梁套件（rope_bridge_kit）

## 快速判断

- 职责与适用：`rope_bridge_kit`（官方简中名"洞穴探险者的桥梁套件"，[po L351585-L351587](../../../raw/current/scripts/languages/chinese_s.po#L351585-L351587)）是绳桥的**合成物品包**：右键部署时沿瓦片方向做一次射线检查，把一条最多 `ROPEBRIDGE_LENGTH_TILES`（6）格的桥位串整段交给洞穴的 `ropebridgemanager` 排队建造——改瓦片、铺 `rope_bridge_fx` 桥面、挂损伤层都发生在管理器侧，本页覆盖套件工厂、部署检查与逐格消耗排队。
- 优先使用：查桥的表现／瓦片／损伤修理 → [[reference/prefabs/rope_bridge_fx]]；查排队生成与销毁机制 → [[reference/components/ropebridgemanager]]。改"一次铺多格的消耗规则"看本页[部署链](#典型接入)。
- 重要副作用：部署一次消耗**桥位格数**（不是 1 枚）套件，且保持物品不脱手由 `ondeploy` 手动扣（`keep_in_inventory_on_deploy`）；套件本身还是 `LARGE_FUEL`（180 秒档）燃料、可燃可作祟弹飞。
- 修改边界：只覆盖本文件 3 个注册中与套件相关的部分——`rope_bridge_fx`（桥面表现注册）与 `rope_bridge_kit_placer`（放置预览）在本文分别互链与简记；地图引擎侧 `IsValidTileForRopeBridgeAtPoint`／`CanDeployRopeBridgeAtPoint` 的 C++ 判定不展开。未运行游戏。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rope_bridge_kit` | `kitfn`：InventoryPhysics → bank=build=`rope_bridge`、动画 `rope_bridge_kit`、`MakeInventoryFloatable("med")` → pristine 标签 `deploykititem`＋`usedeployspacingasoffset`、pristine 前挂 `_custom_candeploy_fn = CLIENT_CanDeploy`（[L372-L375](../../../raw/current/scripts/prefabs/rope_bridge.lua#L372-L375)）→ 主模拟：`stackable`（10）、`deployable`（`DEPLOYMODE.CUSTOM`＋`ondeploy`＋`keep_in_inventory_on_deploy = true`）、`fuel`（`LARGE_FUEL`）＋小燃烧／蔓延＋`MakeHauntableLaunch`（[L387-L400](../../../raw/current/scripts/prefabs/rope_bridge.lua#L387-L400)） | 物品；无配方外交付来源（`map/` 全域 0 命中，见验证记录）。两个标签与通用部署包工厂 `MakeDeployableKitItem` 的约定一致（[工厂起 L76、`deploykititem` 标签 L101](../../../raw/current/scripts/prefabutil.lua#L76-L101)、[`usedeployspacingasoffset` L106-L107](../../../raw/current/scripts/prefabutil.lua#L106-L107)），本 prefab 手写工厂但语义相同。 |
| `rope_bridge_fx` | 同文件另一注册 `Prefab("rope_bridge_fx", fn, assets)`（[L583](../../../raw/current/scripts/prefabs/rope_bridge.lua#L583-L585)） | 桥面表现（含双绳本地子实体、netvar 位编码、放置／摇晃／断裂动画、小地图图标）。**命名带 `_fx` 但承担"桥本体"的可见形态**；其表现与清理细节全归 [[reference/prefabs/rope_bridge_fx]]，本页不重写。套件的 `prefabs` 依赖表声明 `rope_bridge_fx`／`gridplacer`／`dock_damage`（[L14-L18](../../../raw/current/scripts/prefabs/rope_bridge.lua#L14-L18)）——声明经由管理器间接成立，不是套件直接生成。 |
| `rope_bridge_kit_placer` | `MakePlacer(..., "eight", placer_postinit)`（[L585](../../../raw/current/scripts/prefabs/rope_bridge.lua#L583-L585)） | 放置预览：吸附瓦片中心并向所在象限偏移 0.1 格（保证方向判定），按 `Bridge_DeployCheck_Helper` 结果摆出桥位串模型（每格一块桥板＋双绳，共享 `RopeBridge_Options`）；本机 helper 判无效时**整段隐藏不出件**（判定跑在本机模拟上：非房主客户端的 helper 跳过组件门禁、只按瓦片检查出预览，见[常见陷阱](#常见陷阱与限制)），有效但套件数不足才按 `i <= numkits` 染绿／红（[SetPieceTint 调用](../../../raw/current/scripts/prefabs/rope_bridge.lua#L540)），方向映射 x→0/180、z→−90/90（[placer_onupdatetransform](../../../raw/current/scripts/prefabs/rope_bridge.lua#L484-L545)） |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`deployable` | `DEPLOYMODE.CUSTOM` → `CanDeploy` 调 `_custom_candeploy_fn`（`CLIENT_CanDeploy`）；`Deploy` 先 `CanDeploy` 后 `ondeploy`——自定义检查在服务端部署路径同样生效 | `keep_in_inventory_on_deploy` 时 DEPLOY 动作不预扣物品，改由 `ondeploy` 消耗 | [[reference/components/deployable]]；[CUSTOM 分支](../../../raw/current/scripts/components/deployable.lua#L124-L125)、[Deploy 先检后调](../../../raw/current/scripts/components/deployable.lua#L132-L139) |
| API／数据：`Bridge_DeployCheck_Helper` | 套件选项 `RopeBridge_Options`：`maxlength = TUNING.ROPEBRIDGE_LENGTH_TILES`（6）、瓦片合法性交给地图引擎两个函数、`deployskipfirstlandtile = true`（跳过落点陆块首格）、`requiredworldcomponent = "ropebridgemanager"`（[L293-L298](../../../raw/current/scripts/prefabs/rope_bridge.lua#L293-L298)） | 主模拟缺 `ropebridgemanager` 组件直接判 invalid——**地表世界没装该组件，套件实际只能在洞穴部署** | [helper 入口与门禁](../../../raw/current/scripts/componentutil.lua#L522-L528)；[仅洞穴安装](../../../raw/current/scripts/prefabs/cave.lua#L556) |
| API／数据：地震门禁 | `CLIENT_CanDeploy` 与 placer 都先查 `TheWorld.net.components.quaker:IsQuaking()`，地震中不可部署／预览整段隐藏 | 客户端出动作前与服务端 `Deployable:Deploy → CanDeploy` 都会走该检查 | [部署检查](../../../raw/current/scripts/prefabs/rope_bridge.lua#L303-L304)、[placer 检查](../../../raw/current/scripts/prefabs/rope_bridge.lua#L497-L500) |
| 关联 Prefab：`ropebridgemanager`（世界组件） | `OnDeploy` 拿到 `spots` 后逐格 `QueueCreateRopeBridgeAtPoint(x, 0, z, spawndata)`，`base_time = 0.25 × i` 逐格顺延、中点格带小地图偏移（[L340-L351](../../../raw/current/scripts/prefabs/rope_bridge.lua#L340-L351)） | 仅主模拟；改瓦片与生成 FX 都在管理器排队任务里 | [[reference/components/ropebridgemanager]]；[[reference/prefabs/rope_bridge_fx]]（表现层） |
| 资源：ANIM `rope_bridge.zip`；配方 绳 2＋木板 4 | `TECH.SCIENCE_TWO`（[recipes.lua L608](../../../raw/current/scripts/recipes.lua#L608)）；`ROPEBRIDGE_LENGTH_TILES = 6`（[tuning.lua L8498](../../../raw/current/scripts/tuning.lua#L8498)）、`LARGE_FUEL = seg_time×6`（[tuning.lua L1687](../../../raw/current/scripts/tuning.lua#L1687)） | `assets_kit` 只声明同一动画包 | [资产](../../../raw/current/scripts/prefabs/rope_bridge.lua#L9-L12) |

## 典型接入

### 多格消耗型部署（一次部署铺 N 格、按格扣料）

- 前提与选择：需要"一次动作建一条多格设施、料不够整段不建"时，复刻本模式：自定义 `CanDeploy` 在检查阶段就算出完整 `spots` 并核对持有量，`ondeploy` 里再按同一 helper 重算后统一扣料，两段共用同一份 options 保证判定一致。
- 生效与撤销：消耗发生在排队**之前**——即使管理器稍后建桥失败，套件已扣（原版无回滚）；`keep_in_inventory_on_deploy = true` 让 DEPLOY 动作不预扣，全部消耗由 `ondeploy` 完成。
- 原版依据：下列为改写展示节选（非逐字源码，行号为核验依据）。

```text
检查   CLIENT_CanDeploy：地震中拒绝
       → Bridge_DeployCheck_Helper(部署者, 落点, RopeBridge_Options) 得 valid + spots（≤6 格）
       → 堆叠数 ≥ #spots 或背包总量 ≥ #spots 才允许出动作
部署   OnDeploy：同 helper 重算 valid
       → ropebridgemanager 不存在则整段放弃（helper 的 requiredworldcomponent 门禁）
       扣料：本堆 ≥ #spots → stackable:Get(#spots):Remove()
             否则背包总量够 → 本堆整体 Remove，再 ConsumeByName 补差 #spots - 本堆数
             两处都不够 → return（已扣 0）
       逐格排队：base_time = 0.25×i（第 i 格在部署后 0.25×i 秒建造），中点格记小地图偏移
```

- 调整与验证：`maxlength`、瓦片函数、`requiredworldcomponent` 都走 options 表，藤桥（`vine_bridge_fx`）用同一 helper 换参复用（[componentutil.lua L661](../../../raw/current/scripts/componentutil.lua#L661)）；把 `base_time` 改 0 即整段同时开建。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **缺组件的门禁属于主模拟，「地表不可用」要分三处看。** `Bridge_DeployCheck_Helper` 只在 `TheWorld.ismastersim` 时检查 `requiredworldcomponent`（[componentutil.lua L524-L529](../../../raw/current/scripts/componentutil.lua#L524-L529)），瓦片射线检查两端都跑（[L531-L581](../../../raw/current/scripts/componentutil.lua#L531-L581)）；`ropebridgemanager` 只在 `cave.lua` 装配（[L556](../../../raw/current/scripts/prefabs/cave.lua#L556)）。同一地表例子分三种情形：**非房主客户端**——预览用的 helper 跳过组件门禁，瓦片合法时桥位串照常摆出件（[rope_bridge.lua L496-L501](../../../raw/current/scripts/prefabs/rope_bridge.lua#L496-L501)）；**房主（主模拟）实例**——helper 在组件检查处直接判 invalid，预览整段隐藏（[L547-L551](../../../raw/current/scripts/prefabs/rope_bridge.lua#L547-L551)）；**部署是否被接受**由服务端决定——`Deployable:Deploy` 先 `CanDeploy` 再 `ondeploy`（[deployable.lua L132-L139](../../../raw/current/scripts/components/deployable.lua#L132-L139)），主模拟缺组件即拒绝、不扣料。想让套件上地表工作，得先给地表世界挂 `ropebridgemanager`，单改瓦片函数没用。
- **消耗按"格数"不按"次数"。** 一次 6 格部署最多吃 6 枚套件；只有 3 枚时，铺到 3 格长的桥位串是允许的（`#spots` 随地形缩短），但 4 格需求配 3 枚会被整段拒绝——没有"铺一半"。
- **边界：`CLIENT_CanDeploy` 名字带 CLIENT 但不止客户端用。** `Deployable:Deploy` 在服务端也先调 `CanDeploy`→`_custom_candeploy_fn`（[deployable.lua L124-L125](../../../raw/current/scripts/components/deployable.lua#L124-L125)），所以地震与持量检查在服务端部署路径同样生效；只有绕过 `Deployable:Deploy` 直接调 `ondeploy`（模组侧）才会跳过这些门禁。
- **边界：扣料后无失败回滚。** 套件先扣后排队，管理器侧建桥（改瓦片）失败不会退料；`random_time = 0.0` 已显式写死，逐格延时就是 0.25×i 秒，没有随机抖动（[L340-L351](../../../raw/current/scripts/prefabs/rope_bridge.lua#L340-L351)）。
- **边界：桥的存活与套件无关。** 建成后拆桥／地震塌桥／修理都发生在 `ropebridgemanager`＋`dock_damage` 侧，套件不是"耐久容器"；再铺新桥要再合成新套件。桥的生命周期见 [[reference/prefabs/rope_bridge_fx]]。
- **作祟只有弹飞。** `MakeHauntableLaunch` 直接调用 `Launch`，写 `HAUNT_TINY`；回调不点燃，套件可被点燃是燃烧／蔓延组件的正常路径，与作祟无关（[standardcomponents.lua L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本物品使用 MakeHauntableLaunch，直接抛飞、不点燃，未调用点燃组合。仅静态核对，未实机测试。
- 源码审阅：2026-11-11，steam-buildid:26474873（实读 `raw/current/BUILD.txt`）。完整读取 `prefabs/rope_bridge.lua`（585 行）与 `components/deployable.lua`；按需读取 `componentutil.lua` `Bridge_DeployCheck_Helper` 全文与 placer 预览段、`components/ropebridgemanager.lua`（沿用既有页核验的排队／生成链，本页只引调用点）、`prefabs/cave.lua` 组件安装行、`recipes.lua`／`tuning.lua` 相关键。对注册名全域反查：`rope_bridge_kit` 命中注册（L584）、配方（recipes.lua L608）、`recipes_filter.lua`、`scrapbook_prefabs.lua` 与本文件工厂内字符串——无 `SpawnPrefab` 生成点；`rope_bridge_kit_placer` 命中注册（L585）；部署预览名由 `inventoryitem_replica` 按 `prefab .. "_placer"` 推导（[inventoryitem_replica.lua L368](../../../raw/current/scripts/components/inventoryitem_replica.lua#L368)），与该注册名对上。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`STRINGS.NAMES.ROPE_BRIDGE_KIT`＝"洞穴探险者的桥梁套件"（msgid "Spelunker's Bridge Kit"，锚点见快速判断）；`ROPE_BRIDGE_FX` 无 NAMES 键（既有 FX 页已核），本页标题按套件实显名。
- 分档说明：`size_class: standard`；桥面表现不再重复展开（已有专门页），单页承载套件＋部署链＋placer。
- 未覆盖：`IsValidTileForRopeBridgeAtPoint`／`CanDeployRopeBridgeAtPoint` 引擎侧判定细节（Lua 域只有包装转发，[L287-L291](../../../raw/current/scripts/prefabs/rope_bridge.lua#L287-L291)）；`ropebridgemanager` 排队与瓦片写入内部（归组件页）；placer 桥位模型的逐帧表现；未运行游戏。

## 相关链接

- [[reference/prefabs/rope_bridge_fx|绳桥与藤桥的桥面表现]]（同文件 `rope_bridge_fx` 注册的权威页）、[[reference/components/ropebridgemanager|ropebridgemanager 组件]]
- [[reference/components/deployable|deployable 组件]]、[[reference/prefabs/boat-patches|船补丁]]（同为一次性修补／铺设类消耗品）
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
