---
title: "防滑粉与防滑颗粒（nonslipgrit、nonslipgritboosted）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "两件消耗型防滑物品：防滑粉留在包里，持有者在可打滑地面跑动或旋转（仅计状态与装备均无 noslip、未被防滑池覆盖且选中本物的累计帧）按秒扣进度并刷新自身粒子，累计消耗 180 秒后用尽；防滑颗粒每触发一次在物品所在位置铺一块防滑池（60 秒后进入消失动画），共 25 块。进度不可补充、耗尽即删。"
aliases: ["nonslipgrit", "nonslipgritboosted", "nonslipgrit_buff", "nonslipgritpool", "防滑粉", "防滑颗粒", "防滑砂", "防滑池"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nonslipgrit.lua", "components/nonslipgritsource.lua", "components/nonslipgrituser.lua", "components/nonslipgritpool.lua", "components/slipperyfeet.lua", "components/fueled.lua", "constants.lua", "tuning.lua", "recipes.lua", "simutil.lua", "standardcomponents.lua", "entityscript.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/container.lua", "components/inventoryitem_replica.lua", "prefabs/inventoryitem_classified.lua", "widgets/itemtile.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 防滑粉与防滑颗粒（nonslipgrit、nonslipgritboosted）

## 快速判断

- 职责与适用：同工厂出的两件**消耗型防滑物品**——`nonslipgrit`（防滑粉，官方名「防滑粉」）与 `nonslipgritboosted`（防滑颗粒，「防滑颗粒」）。两者都不是装备、没有使用动作：把物品留在持有者物品栏里，由持有者的 `nonslipgrituser` 在打滑累计阶段调用 **一件** 物品上的 `nonslipgritsource`（`Inventory:FindItem` 取第一个带 source 的物品，不区分粉或颗粒；站在防滑池上时本帧不调用），普通粉按累计秒数扣进度，颗粒则在地面铺防滑池。[注册](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L377-L381)、[两个回调](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L17-L30)
- 优先使用：物品获取、消耗与铺池见本页。查物品来源登记、持有者选物或池覆盖，分别看 [[reference/components/nonslipgritsource]]、[[reference/components/nonslipgrituser]] 与 [[reference/components/nonslipgritpool]]。防滑粉附着的粒子和音效见 [[reference/prefabs/madscience_lab_goop]]。
- 重要副作用：普通粉每次回调给**自己**挂 0.25 秒 `nonslipgrit_buff`（维持粒子与音效）并扣 `dt*100/180` 点；颗粒每次回调生成 1 块池并扣 4 点（100／25）。进度归零时 `fueled:SetDepletedFn(inst.Remove)` 直接删物品，不返料。[进度与消耗](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L14-L30)、[耗尽](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67)
- 修改边界：在主模拟更改物品回调、普通粉状态或防滑池的生命周期，物品格的进度则走下文的网络同步。

## 注册与构造

本文件一次注册五个名字，物品只有前两个；后三个是它们的附属实体。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `nonslipgrit` | `fn` → `fn_common(false)`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank／build `nonslipgrit`＋anim `idle` → `MakeInventoryFloatable("small", 0.08, {0.9,0.7,0.9}, true, -2, {sym_build="nonslipgrit"})` → 加 tag `donotautopick` → `SetPristine` → 端分界 → `inspectable`＋`inventoryitem`＋`MakeHauntableLaunch` → `fueled`（MAGIC／rate 0／满 100／耗尽即删）→ `nonslipgritsource:SetOnDeltaFn(OnDelta)` | 普通粉；声明前置 `nonslipgrit_buff`。[工厂](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L32-L77)、[分派](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L69-L74)、[声明](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L6-L8) |
| `nonslipgritboosted` | 同工厂 `fn_common(true)`；anim `idleboosted`、assets 与 bank／build 共用 | 颗粒；`SetOnDeltaFn(OnDelta_Boosted)`，声明前置 `nonslipgritpool`。[分派](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L70-L73)、[声明](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L10-L12) |
| `nonslipgritpool` | `fn_pool`：Transform／AnimState／SoundEmitter／Network → `pool_pre`＋`pool_idle`、地面朝向、背景层、`NOCLICK`＋`nonslipgritpool` tag → 端分界 → `nonslipgritpool` 组件＋`timer("dissolve", NONSLIPGRITBOOSTED_POOL_TIME)` | 只有颗粒生成；`timer` 到点后先播 `pool_pst`、`persists=false`，`animover` 才 `Remove`（消失动画期间实体与 `nonslipgritpool` tag 仍在）；表现与半径见 [[reference/components/nonslipgritpool]]。[工厂](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L111-L148)、[到点处理](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L87-L94) |
| `nonslipgrit_buff` | `fn_buff`：非主机在 0 秒自删（不联网）；主机侧 Transform、`CLASSIFIED`、`debuff` 与 `timer` | 附着时生成 `nonslipgrit_buff_fx` 并父挂物品。重复挂接复用原 FX，剩余不足 0.25 秒时将已有 `buffover` 计时设回 0.25 秒。到期或宿主死亡时脱离，移除 FX 与状态实体。[注册](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L380)、[构造与流程](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L176-L237) |
| `nonslipgrit_buff_fx` | `fn_buff_fx`：Transform／SoundEmitter／Network、`FX`、循环音、`persists=false` → 专服 return → 双发射器（`fx/confetti`、`fx/snow`）→ `EmitterManager` 按父级位移补发 | 玩法归属与分层见 [[reference/prefabs/madscience_lab_goop]]。[工厂](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L304-L375) |

物品侧共同点：没有 `stackable`／`equippable`／`edible`／`useableitem`——每格 1 件、不能装备、无右键动作，效果只来自"在持有者物品栏里"。[组件清单](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L58-L74)

`nonslipgrit_buff` 与 `nonslipgritpool` 的同名简中 `STRINGS.NAMES` 键未找到。「普通粉状态」与「防滑池」是效果描述。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：nonslipgritsource` | 入包登记为持有者的防滑来源；`SetOnDeltaFn` 决定"被消耗时做什么" | 仅 mastersim；持有者须有 `slipperyfeet` 才注册 | [[reference/components/nonslipgritsource]]；[接线](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L69-L74) |
| `组件：fueled`（当进度条用） | `fueltype = FUELTYPE.MAGIC`、`rate = 0`（不自耗）、`InitializeFuelLevel(100)`、`SetDepletedFn(inst.Remove)` | `accepting` 未开启 → 不收燃料，进度只能被 source 改 | [[reference/components/fueled]]；[配置](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67)、[MAGIC 注释](../../../raw/current/scripts/constants.lua#L1998) |
| `组件：floater`（`MakeInventoryFloatable`） | 落水漂浮，并指定换 bank 的漂浮参数（`true`、`-2`、`sym_build="nonslipgrit"`） | 两变体相同 | [调用](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L49)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1580) |
| `组件：hauntable`（`MakeHauntableLaunch`） | 幽灵作祟抛起物品；两条工厂都在加 `inventoryitem` 之后调用 | 两变体相同 | [调用](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L61) |
| `API／数据：TUNING` | `NONSLIPGRIT_TOTAL_USE_TIME = seg_time*6`（180 秒）、`NONSLIPGRITBOOSTED_NUMBER_OF_POOLS = 25`、`NONSLIPGRITBOOSTED_POOL_TIME = seg_time*2`（60 秒） | 180 秒只计进入累计分支、未被池覆盖且选中本物的时间。25 是颗粒可铺的池数，60 秒是每个池的消失计时 | [tuning](../../../raw/current/scripts/tuning.lua#L9152-L9154) |
| `API／数据：配方` | Shell Weaver 制造站：`shellweaver_nonslipgrit`（1 盐块＋1 石头，`SHELLWEAVER_ONE`）、`shellweaver_nonslipgritboosted`（1 盐块＋1 防滑粉，`SHELLWEAVER_THREE`），均 `manufactured=true` | 无掉落、无世界生成 | [recipes](../../../raw/current/scripts/recipes.lua#L984-L985)、[manufactured](../../../raw/current/scripts/recipe.lua#L158) |
| `API／数据：tag "donotautopick"` | 构造即加，使物品不进自动拾取候选表 | 与 `_inventoryitem`／`pickable` 的自动拾取扫描互斥 | [加 tag](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L50)、[排除表](../../../raw/current/scripts/simutil.lua#L406-L418) |
| `关联 Prefab：nonslipgritpool` | 由 `OnDelta_Boosted` 在物品当前世界坐标生成并随机旋转 | 只有颗粒铺池，普通粉永不生成 | [生成](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L24-L29) |

### 消耗公式与生效条件

- **普通粉**：`OnDelta(inst, dt)` = 给自己重挂 0.25 秒 buff ＋ `fueled:DoDelta(-(dt*100)/180)`；`dt` 是“未被池覆盖、且本物被 `FindItem` 选中”的那一帧累计时长，所以满进度可支撑约 180 秒这样的有效累计，站在池上或未进入累计分支的帧不计。旋转状态也能累计，扣料不检查实际移动速度。[公式](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L17-L20)、[累计与跳过](../../../raw/current/scripts/components/slipperyfeet.lua#L238-L262)
- **颗粒**：`OnDelta_Boosted` = `SpawnPrefab("nonslipgritpool")` 摆到物品坐标 ＋ 扣 `100/25 = 4` 点；池数由回调次数决定（第 25 次回调把进度打到 0，触发 `depleted` → `Remove`），与真实跑动秒数无关。两种防滑物同带时同样只按 `FindItem` 命中一件，没有“颗粒优先”规则。[公式](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L24-L30)、[取物顺序](../../../raw/current/scripts/components/inventory.lua#L623-L636)
- **何时被调用**：累计要求 `slipperyfeet` 已有打滑源。站上海冰地块可提供 `ocean_ice`。滑面实体须经 `slipperyfeettarget:IsSlipperyAtPosition(x, y, z)` 判定覆盖当前位置才提供 `ice_entity`。附近有候选但未覆盖时仍可继续逐帧搜索，不保留该来源。启动和 `newstate` 时要求状态带 `running` 或 `spinning`，且状态与已穿戴装备均无 `noslip`。进入累计后按帧判断：本帧被任意防滑池覆盖 → **跳过** `user:DoDelta`（随身粉／颗粒不消耗），但同样不计入新的滑度、已有滑度继续衰减；未被覆盖且有 user → 调 `user:DoDelta(dt)`，由 user 用 `Inventory:FindItem` 取第一件带 source 的物品（普通格 → 手上活动物品 → 溢出容器，后者再走 `Container:FindItem` 逐槽扫）再分派。[打滑源](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L95)、[海冰](../../../raw/current/scripts/components/slipperyfeet.lua#L7-L31)、[启动滑面搜索](../../../raw/current/scripts/components/slipperyfeet.lua#L35-L49)、[覆盖判定](../../../raw/current/scripts/components/slipperyfeet.lua#L104-L115)、[逐帧更新来源](../../../raw/current/scripts/components/slipperyfeet.lua#L223-L235)、[状态门禁](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L123)、[累计分支](../../../raw/current/scripts/components/slipperyfeet.lua#L238-L262)、[取物顺序](../../../raw/current/scripts/components/inventory.lua#L623-L636)、[转发](../../../raw/current/scripts/components/nonslipgritsource.lua#L27-L35)、[溢出槽扫描](../../../raw/current/scripts/components/container.lua#L763-L769)
- **耗尽**：`fueled:DoDelta` 把进度夹到 0 时触发 `depleted` → `inst.Remove`，物品消失且不返还任何东西；`fueled.rate = 0` 保证它不会自己掉。[耗尽](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67)、[DoDelta](../../../raw/current/scripts/components/fueled.lua#L305-L323)

## 常见陷阱与限制

- **误区：`nonslipgrit_buff` 是玩家 buff**。`OnDelta` 里 `inst:AddDebuff(...)` 的 `inst` 是**砂自己**，`AddDebuff` 只是顺手给物品补 `debuffable`；全库除本 prefab 外无读取方，作用是让 `nonslipgrit_buff_fx` 粒子跟着物品存在，而不是给玩家加状态。[挂载](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L17-L19)、[AddDebuff](../../../raw/current/scripts/entityscript.lua#L2148-L2158)
- **边界：颗粒没有持续粒子**。`AddDebuff` 只在普通粉的 `OnDelta` 里，颗粒分支不挂 buff，所以颗粒不会拖着粉粒跑；它只在铺池瞬间生成池实体。
- **误区：可以补料**。`fueled.accepting` 全程为默认 `false`，物品也没有 `fueler`；`FUELTYPE.MAGIC` 的源码注释就是"不想要任何关联燃料时用它"。进度不可补充，用完即删。[fueled 配置](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67)、[MAGIC](../../../raw/current/scripts/constants.lua#L1998)
- **边界：`POOL_RADIUS`（22 行）是死常量**。真正生效的半径是同文件 `POOL_RADIUS_SQ = 3*3` 传给 `SetIsGritAtPoint` 的那个，改半径别改 22 行。[死常量](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L22)、[实际半径](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L96-L100)
- **边界：铺池位置是“物品的实际世界坐标”**。物品入栏时 `AddChild` 到持有者并把本地坐标归零、放进背包则先挂到容器、容器再挂到人，所以普通格里的池通常落在持有者脚下；但取点用的是该物当时的实际世界坐标（背包内是“容器→人”父挂后的结果），不要假设一定等于持有者坐标，也不要写成固定偏移。判定侧（池帮谁）见 [[reference/components/nonslipgritpool]]。[父挂与归零](../../../raw/current/scripts/components/inventoryitem.lua#L348-L366)、[取点](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L23-L29)
- **端分界**：`inventoryitem`／`fueled`／`nonslipgritsource` 都只在 mastersim 分支添加，客户端拿不到 `components.fueled` 这类服务端组件；但进度不是完全不公开——物品通用 replica 在服务端订阅 `percentusedchange` 并读 `fueled:GetPercent()`，经 `inventoryitem_classified` 的 `percentused` 字节同步到客户端，客户端再收到 `percentusedchange`，物品格据此画使用百分比（1–100 的量化值，255＝无）。所以客户端读的是**量化百分比**，读不到的是组件对象本身。[replica 订阅](../../../raw/current/scripts/components/inventoryitem_replica.lua#L10-L18)、[序列化取 fueled](../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L242)、[classified 量化](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L31)、[物品格消费](../../../raw/current/scripts/widgets/itemtile.lua#L297-L300)、[端分界](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L52-L56)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。实体滑面覆盖当前位置才提供打滑源。跑步或旋转通过状态与装备检查后，防滑粉只计未被池覆盖且选中本物的累计时长。仅静态核对，未实机测试。
- 源码审阅：2026-11-18，`steam-buildid:26474873`。逐行读 `prefabs/nonslipgrit.lua`（381 行）；定向核对 `components/nonslipgritsource.lua`、`nonslipgrituser.lua`、`slipperyfeet.lua:7-31/92-95/117-125/234-258`、`inventory.lua:623-636/1459-1466`、`inventoryitem.lua:348-366`、`container.lua:763-769`、`inventoryitem_replica.lua:10-18/236-242`、`inventoryitem_classified.lua:23-31`、`widgets/itemtile.lua:300-303`、`fueled.lua:305-323`、`entityscript.lua:2140-2150`、`simutil.lua:406-418`、`constants.lua:1999`、`tuning.lua:9117-9119`、`recipes.lua:983-984`、`standardcomponents.lua:1772-1787`。覆盖五个注册、物品侧装配、累计与池覆盖两路结果、进度同步与获取；未覆盖实机节奏与观感。
- 2026-11-29 定向核对 Steam build `26797476` 的普通粉状态与防滑池注册、施加、计时、消失动画、滑度累计门禁与精确简中名称键。
- 游戏运行：未运行；"180 秒／25 块"的实际使用体感、池的可视覆盖与粒子位置均未实测。

返回 [[index/reference/prefabs/special-planting-remedies-index|特殊种植、药剂与角色制品（暂行索引）]]
