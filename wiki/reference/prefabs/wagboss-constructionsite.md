---
title: "战争瓦器人底座与建造套件（wagboss_robot_constructionsite 族）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "瓦格纳竞技场的机器人首领建造组：底座套装（合成后仅在竞技场指示点上部署）立起底座，玩家经建造 UI 分次投入 3 枚战争瓦器人零件（CONSTRUCTION_PLANS 按槽计量，超额剩余缩堆退还给有背包的玩家建造者、否则落地），材料齐后底座按阶段播放合体动画并替换成 wagboss_robot；本页同时是 B18「部署包口径」的主章节。"
aliases: ["wagboss_robot_constructionsite", "战争瓦器人底座", "W.A.R.B.O.T. Base", "wagboss_robot_constructionsite_kit", "战争瓦器人底座套装", "W.A.R.B.O.T. Base Kit", "底座套装", "wagboss_robot_creation_parts", "战争瓦器人零件", "W.A.R.B.O.T. Parts", "wagboss_robot_constructionsite_kit_placer", "wagboss_robot_constructionsite_placerindicator", "Wagboss 建造站"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagboss_robot_constructionsite.lua", "components/constructionsite.lua", "components/constructionbuilder.lua", "containers.lua", "mainfunctions.lua", "components/deployable.lua", "components/deployhelper.lua", "components/placer.lua", "components/wagpunk_arena_manager.lua", "prefabs/bundle.lua", "actions.lua", "recipes.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/wagboss_robot.lua", "prefabutil.lua", "components/map.lua", "prefabs/fossil_piece.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 战争瓦器人底座与建造套件（wagboss_robot_constructionsite 族）

## 快速判断

- 职责与适用：`wagboss_robot_constructionsite`（底座，官方简中名"战争瓦器人底座"，英文 "W.A.R.B.O.T. Base"）是竞技场机器人首领的**建造站建筑**：由底座套装（`..._kit`，"战争瓦器人底座套装"）在竞技场中心部署，玩家用建造 UI 分次投入 3 枚 `wagboss_robot_creation_parts`（"战争瓦器人零件"）把它建成 `wagboss_robot`。本页覆盖同文件全部 5 个注册、部署门禁、建造消耗与替换链，并作为 B18 部署包口径的主章节（见[典型接入](#典型接入)）。
- 优先使用：查套装怎么拿/怎么部署 → [注册与构造](#注册与构造)；查零件消耗与阶段动画 → [建造消耗与替换链](#典型接入)；查竞技场流程 → [[reference/components/wagpunk_arena_manager]]。
- 重要副作用：套装部署会**移除半径 4 内的放置指示点**并消耗自身（每次 1 枚）；底座建成后整体替换为 boss 并广播 `ms_wagboss_robot_constructed`；两件物品均无 `hauntable`／燃烧组件（不可作祟、不可点燃）。
- 修改边界：底座负责部署、投料与替换。建成后的入槽与接战见[[reference/prefabs/wagboss_robot#生成充能与开战|战争瓦器人]]；竞技场状态机归 arena manager 页；Map 引擎侧 `IsPointInWagPunkArena` 只引包装转发（[[reference/components/wagpunk_floor_helper]]）；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagboss_robot_constructionsite` | `fn_constructionsite`：Transform/Anim/Sound/MiniMap/Network → bank=build=`wagboss_robot`、动画 `construction_small` → `physicsradiusoverride = 3.5`（注释 [WBRPR] 与 wagboss_robot 同步）＋ObstaclePhysics → 小地图图标、pristine 标签 `constructionsite` → 主模拟：`constructionsite` 组件（`SetConstructionPrefab("construction_container_1x1")`＋`SetOnConstructedFn`）→`inspectable`→监听 `onbuilt`（[L72-L107](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L72-L107)） | 建筑（部署后设施）；`OnLoad` 直接重跑 `OnConstructed_constructionsite`（[L68-L70](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L68-L70)），读档即按已存材料重估阶段动画，材料齐的底座读档后重排合体动画、收到 `animqueueover` 才替换。 |
| `wagboss_robot_constructionsite_kit` | `fn_kit`：InventoryPhysics → bank=build=`wagboss_robot`、动画 `construction_kit` → 浮水 `("med", 0.2, 0.75)` → pristine：标签 `deploykititem`＋`usedeployspacingasoffset`、`_custom_candeploy_fn = CLIENT_CanDeployKit`（[L166-L169](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L166-L169)）→ 主模拟：`inspectable`→`inventoryitem`→`deployable`（`DEPLOYMODE.CUSTOM`＋`ondeploy`）（[L183-L185](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L183-L185)） | 物品；**无 `stackable`**，一次持 1 枚；两个标签与公共工厂 `MakeDeployableKitItem` 的约定一致（[prefabutil L101-L107](../../../raw/current/scripts/prefabutil.lua#L101-L107)），本文件手写工厂。 |
| `wagboss_robot_constructionsite_kit_placer` | `MakePlacer(..., "wagboss_robot", "wagboss_robot", "construction_small", ..., PlacerPostinit)`（[L336](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L334-L338)） | 部署预览：`PlacerPostinit` 设 `deployhelper_key`、`onupdatetransform` 吸附到半径 4 内的指示点（[L202-L210](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L202-L210)）、`override_build_point_fn` 让手柄模式沿用吸附点（[L211-L216](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L211-L216)）。 |
| `wagboss_robot_constructionsite_placerindicator` | `fn_placerindicator`：Transform＋Network、标签 `CLASSIFIED`＋`wagboss_robot_constructionsite_placerindicator` → 非专用端加 `deployhelper`（keyfilter `..._kit`、`onenablehelper` 生成半透明地面贴花）（[L256-L290](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L256-L290)） | 放置指示实体：**唯一生成方是竞技场管理器**（CONSTRUCT 态、且仅当瓦器人已被永久击败的重打路径，[L1137](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1134-L1146)）；主模拟无专属保存逻辑。 |
| `wagboss_robot_creation_parts` | `fn_parts`：InventoryPhysics → bank=build=`wagboss_robot_creation_parts`、动画 `idle` → 浮水 `("med", 0.2, 0.75)` → 主模拟：`inspectable`→`inventoryitem`→`stackable`（`STACK_SIZE_LARGEITEM`＝10）（[L300-L332](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L300-L332)） | 物品；唯一玩法消费端是底座的建造计划（3 枚）——不参与任何配方产物，只被合成与投入。 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`constructionsite` | `SetConstructionPrefab` 指定建造 UI 容器；`AddMaterial` 按 `CONSTRUCTION_PLANS` 的 prefab 对到计划槽并扣量，超额剩余份数缩小现有堆后退还；`OnConstruct` 消耗容器内物品、清 builder、调 `onconstructedfn` | 仅主模拟；退还优先给有背包的玩家 builder，无背包／非玩家落地；材料存档于组件 `OnSave/OnLoad` | [[reference/components/constructionsite]]；[计量](../../../raw/current/scripts/components/constructionsite.lua#L131-L150)、[消耗与退还分支](../../../raw/current/scripts/components/constructionsite.lua#L94-L112) |
| 组件：`constructionbuilder`（玩家） | CONSTRUCT 动作 → `StartConstruction` 生成 UI 容器（`persists = false`、挂玩家身上）并进 `constructing` 状态；APPLYCONSTRUCTION → `OnFinishConstruction` 把容器物品交给建造站 | 玩家端组件；`CanStartConstruction` 要求 SG `construct` 且未在建造 | [[reference/components/constructionbuilder]]；[开始](../../../raw/current/scripts/components/constructionbuilder.lua#L53-L84)、[完成](../../../raw/current/scripts/components/constructionbuilder.lua#L120-L149) |
| 组件：`deployable` | `DEPLOYMODE.CUSTOM` → `CanDeploy` 调 `_custom_candeploy_fn`；客户端预览与服务端 `Deployable:Deploy` 都走同一检查 | 无 `keep_in_inventory`：DEPLOY 动作先从背包拆件再执行 | [[reference/components/deployable]]；[CUSTOM 分支](../../../raw/current/scripts/components/deployable.lua#L123-L125)、[Deploy 先检后调](../../../raw/current/scripts/components/deployable.lua#L132-L147) |
| 组件：`deployhelper`（指示点上） | keyfilter 匹配 placer 的 `deployhelper_key`；placer 触发 `TriggerDeployHelpers`（半径 64）时在指示点生成贴花提示 | 仅非专用端；2 拍自动收起，placer 持续触发则保持 | [[reference/components/deployhelper]]；[过滤匹配](../../../raw/current/scripts/components/deployhelper.lua#L3-L14)、[触发点](../../../raw/current/scripts/components/placer.lua#L535) |
| API／数据：`CONSTRUCTION_PLANS` | 底座计划＝`{ wagboss_robot_creation_parts ×3 }`（单槽 UI）；`AddMaterial` 按 slot 记量、超量返还持有者 | 读取于组件与 CONSTRUCT 动作两侧 | [计划表](../../../raw/current/scripts/recipes.lua#L1559)、[表头](../../../raw/current/scripts/recipes.lua#L1532)、[动作侧](../../../raw/current/scripts/actions.lua#L4469) |
| API／数据：竞技场门禁 | `CLIENT_CanDeployKit`：`TheWorld.Map:IsPointInWagPunkArena`（经 `wagpunk_floor_helper` net 同步）＋半径 `TUNING.WAGBOSS_ROBOT_CONSTRUCTIONSITE_KIT_PLACEMENT_RADIUS`（4，[tuning.lua L8770](../../../raw/current/scripts/tuning.lua#L8770)）内 `CountEntities` 指示点 > 0 | 客户端出动作与服务端部署同检；无指示点时整套件无法部署 | [部署检查](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L121-L128)、[Map 转发](../../../raw/current/scripts/components/map.lua#L1495-L1502) |
| 关联 Prefab：`construction_container_1x1` | 建造 UI 容器：builder 只通过站点 `constructionprefab` 名 `SpawnPrefab` 并验证 `container` 能被建造者打开（Open→IsOpenedBy），**不检查工厂来源**；投料还要容器 widget 参数带材料筛选（`itemtestfn` 按槽位 ingredient）与应用按钮（APPLYCONSTRUCTION）协议。原版 1×1 由 `bundle.lua` 的 `MakeContainer` 工厂提供（WidgetSetup 单槽、工厂内即设 `persists = false`；builder 生成后再挂玩家并复设），可作自定义参考 | 玩家开始建造时临时生成，停止建造时物品退回背包 | [builder 生成与验证](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L76)、[筛选与按钮](../../../raw/current/scripts/containers.lua#L523-L541)、[1×1 参数](../../../raw/current/scripts/containers.lua#L565-L571)、[容器工厂](../../../raw/current/scripts/prefabs/bundle.lua#L70-L106)、[builder 挂载与复设](../../../raw/current/scripts/components/constructionbuilder.lua#L60-L64)、[退回逻辑](../../../raw/current/scripts/components/constructionbuilder.lua#L87-L101) |
| 关联 Prefab：`wagboss_robot` | `ReplacePrefab` 替换产物＋`ms_wagboss_robot_constructed` 事件载荷 | 主模拟；事件消费：arena manager `TrackWagboss`＋按需放灵体笼指示点 | [[reference/prefabs/wagboss_robot#生成充能与开战|战争瓦器人生成、充能与开战]]；[注册](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1739)、[替换](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L18)、[事件消费](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1862-L1867) |
| 资源：ANIM `wagboss_robot.zip`／`wagboss_robot_creation_parts.zip`；配方 | 底座与套装共用 `wagboss_robot` 动画包 | 配方：套装＝切割石 2＋木板 2＋废料 1、零件＝切割石 1＋废料 2，均为 `TECH.WAGPUNK_WORKSTATION_TWO`（[recipes.lua L1022-L1023](../../../raw/current/scripts/recipes.lua#L1022-L1023)） | [资产](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L4-L7)、[零件资产](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L295-L298) |

## 典型接入

### B18 部署包口径主章节：一次性部署包（kit → 产物，每次 1 枚）

- 前提与选择：需要"持包右键、按自定义门禁放置产物"时复刻本模式。三个要点：`_custom_candeploy_fn` 在 `SetPristine` **之前**赋值（客户端预览才拿得到检查）；`DEPLOYMODE.CUSTOM` 让同一检查在客户端与服务端都生效；每次部署恰好消耗 1 枚时**不要**设 `keep_in_inventory_on_deploy`，直接让 DEPLOY 动作拆件、`ondeploy` 内 `inst:Remove()` 收尾。
- 生效与撤销：DEPLOY 动作（[fn](../../../raw/current/scripts/actions.lua#L1608-L1642)）先从背包 `RemoveItem`（非整堆）取出该枚再调 `Deploy`；`ondeploy` 生成产物、清指示点并移除自身——失败回退由动作层负责（Deploy 失败会把物品放回背包）。产物与包本体完全解耦：包被移除后产物独立存在。
- 原版依据：`OnDeploy_kit` 的完整消耗序列（[L130-L147](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L130-L147)）。

```lua
-- 展示节选（非逐字源码；行号为核验依据）
local function CLIENT_CanDeployKit(inst, pt, mouseover, deployer, rotation)
    if not TheWorld.Map:IsPointInWagPunkArena(pt:Get()) then
        return false
    end
    return TheSim:CountEntities(pt.x, pt.y, pt.z,
        TUNING.WAGBOSS_ROBOT_CONSTRUCTIONSITE_KIT_PLACEMENT_RADIUS,
        {"CLASSIFIED", "wagboss_robot_constructionsite_placerindicator"}) > 0
end
-- ondeploy：播声 → 移除半径内指示点 → SpawnPrefab 产物 → PushEvent("onbuilt") → inst:Remove()
```

- 调整与验证：同批两种变体——`fossil_piece` 用默认 DEPLOYMODE（[ondeploy 内 `stackable:Get():Remove()` 拆堆](../../../raw/current/scripts/prefabs/fossil_piece.lua#L35-L42)）、`wagpunk_floor_kit` 可堆叠 20（每次部署由 `Inventory:RemoveItem` 自动拆 1，见 [[reference/prefabs/wagpunk-floor-kit]]）；需要"一次动作消耗多枚"时改用 `keep_in_inventory_on_deploy`＋`ondeploy` 手动按量扣，原版参照已核：[[reference/prefabs/rope-bridge|绳桥套件]]。示例只做语法检查，未在游戏内执行。

### 建造 UI 分次投料（CONSTRUCTION_PLANS 多次应用）

- 前提与选择：需要"同一建筑分多次投料、每次只消耗带来的部分"时，用 `constructionsite` 组件而非普通容器：`SetConstructionPrefab` 指定 UI 容器注册名——builder 只要求该 prefab 有 `container` 组件且能被建造者打开（`Open`→`IsOpenedBy`），不检查工厂来源；要能投料还需容器 widget 参数带施工材料筛选（`itemtestfn` 按槽位 ingredient）与应用按钮（`APPLYCONSTRUCTION`），原版 1×1 工厂（`bundle.lua` 的 `MakeContainer`）可作参考；`SetOnConstructedFn` 接阶段动画，材料计量表写进 `recipes.lua` 的 `CONSTRUCTION_PLANS[prefab]`。
- 生效与撤销：玩家 CONSTRUCT 开 UI → 投料 → APPLYCONSTRUCTION 结算（组件按 prefab 对到计划槽并扣量，[AddMaterial](../../../raw/current/scripts/components/constructionsite.lua#L131-L150)；超额剩余份数缩小现有堆后给有背包的玩家 builder，无背包／非玩家 `DoDropPhysics` 落地，[退还分支](../../../raw/current/scripts/components/constructionsite.lua#L94-L112)）；`STOPCONSTRUCTION` 退回 UI 内未结算物品；材料随底座存档，读档重估阶段。
- 原版依据：底座阶段动画按 `materialsin / materialsneeded` 分档——1/3 转中件、2/3 转大件、满额走合体链并替换（[L20-L59](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L20-L59)、[替换](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L18)）。

## 常见陷阱与限制

- **误区：底座套装可以随处部署。** 两层门禁缺一不可：落点须在竞技场范围内（`wagpunk_floor_helper` 广播的 `arena_active`），且半径 4 内存在指示点实体；指示点只在"瓦器人被永久击败后"的 CONSTRUCT 态生成（首次打 boss 的机器人由管理器直接生成），（[门禁](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L121-L128)、[指示点生成](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1134-L1146)）。
- **边界：零件投入是"建造站"语义，不是配方。** 3 枚零件写进 `CONSTRUCTION_PLANS`（建造计划），玩家在底座 UI 里投料；底座本体没有 `Recipe2`，套装与零件才有配方（[计划](../../../raw/current/scripts/recipes.lua#L1559)、[配方](../../../raw/current/scripts/recipes.lua#L1022-L1023)）。
- **边界：配方的解锁是工作台学习，不是科技树。** `TECH.WAGPUNK_WORKSTATION_TWO` 是 shop 型科技（[constants.lua L1303](../../../raw/current/scripts/constants.lua#L1303)），两条配方 `nounlock = true`，只能由竞技场工作台 `craftingstation:LearnItem` 解锁——套装与零件在瓦器人被永久击败后才教学（`AddWagbossDefeatedRecipes`，[L1085-L1091](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1085-L1091)），地板套件在 TURF 态先行解锁（[L1122](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1119-L1123)）。
- **边界：替换后由战争瓦器人接手。** `ReplacePrefab` 生成新实体定位到原位并移除旧实例。底座满额读档同样先重排合体动画，收到 `animqueueover` 才替换。入槽和接战见[[reference/prefabs/wagboss_robot#生成充能与开战|战争瓦器人]]。[替换包装](../../../raw/current/scripts/mainfunctions.lua#L439-L448) [动画排队](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L20-L70) [替换回调](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L18) [OnLoad 链](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L68-L70)
- **无作祟、无燃烧。** 套装、零件、底座均未挂 `hauntable`／`burnable`。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。套装、零件和底座未挂作祟或燃烧组件，抛飞工厂的改动不影响这三者。仅静态核对，未实机测试。
- 源码审阅：2026-11-12，steam-buildid:26474873。通读 `prefabs/wagboss_robot_constructionsite.lua`（338 行）与 `components/constructionsite.lua`（257 行）、`components/constructionbuilder.lua`（181 行）；按需核对 `deployable.lua` CUSTOM/Deploy、`deployhelper.lua`、`placer.lua` 触发行、`bundle.lua` 容器工厂、`containers.lua` 施工容器筛选与按钮参数、`mainfunctions.lua` `ReplacePrefab` 包装、`actions.lua` CONSTRUCT/DEPLOY、`recipes.lua` 计划与配方、`wagpunk_arena_manager.lua` 门禁与事件、`tuning.lua`/`constants.lua` 相关键。
- 否定断言检索：`wagboss_robot_constructionsite` 的 SpawnPrefab 仅 kit 的 `ondeploy` 一处；`wagboss_robot_constructionsite_kit`／`wagboss_robot_creation_parts` 无任何 SpawnPrefab（只有配方、`recipes_filter.lua` 过滤表、scrapbook 元数据、arena manager LearnItem 教学）——负面结论已排除 `prefabs` 依赖表声明与注册清单命中（B17 反例口径）。`map/` 静态布局对本组 0 命中（B15 反例已执行）。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`NAMES.WAGBOSS_ROBOT_CONSTRUCTIONSITE`＝"战争瓦器人底座"（[L354194-L354197](../../../raw/current/scripts/languages/chinese_s.po#L354194-L354197)）、`..._KIT`＝"战争瓦器人底座套装"（[L354199-L354202](../../../raw/current/scripts/languages/chinese_s.po#L354199-L354202)）、`NAMES.WAGBOSS_ROBOT_CREATION_PARTS`＝"战争瓦器人零件"（[L354204-L354207](../../../raw/current/scripts/languages/chinese_s.po#L354204-L354207)）。placer 与 placerindicator 无 NAMES 键（内部对象）。
- 未覆盖：[[reference/prefabs/wagboss_robot|战争瓦器人本体]]、竞技场状态机全貌（归 [[reference/components/wagpunk_arena_manager]]）、`CanEntitySeeTarget` 黑暗门禁细节；未运行游戏。

## 相关链接

- [[reference/components/wagpunk_arena_manager|wagpunk_arena_manager 组件]]、[[reference/components/wagpunk_floor_helper|竞技场范围同步]]
- [[reference/prefabs/wagpunk-bits|废料]]（套装与零件的配方原料）、[[reference/prefabs/rope-bridge|绳桥套件]]（多枚消耗型部署包对照）、[[reference/prefabs/wagpunk-floor-kit|基底扩展器]]
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
