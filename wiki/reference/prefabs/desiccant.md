---
title: "小包干燥剂与大包干燥剂（desiccant、desiccantboosted）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "可携带吸湿物品：持有者当帧湿度 >0 或加成前速率 >0 时才被选源命中——按 0.5／0.75 湿度点每秒给自己充水（写入夹到 100）并从持有者速率里减去同值；持有者净速率为正时该减量先乘 0.07（实际只抵消 0.035／0.0525）。满 100 退出竞争，只有自身 ≥20 且当前或目标温度 >55 且持有者已干（moisture<=0 且 rate<=0）时才丢开外部控制，且只在自身水量高于目标湿度时按 1 点／秒下降。"
aliases: ["desiccant", "desiccantboosted", "小包干燥剂", "大包干燥剂", "干燥剂"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/desiccant.lua", "components/moistureabsorbersource.lua", "components/moistureabsorberuser.lua", "components/moisture.lua", "components/inventoryitem.lua", "components/inventoryitemmoisture.lua", "components/inventoryitemtemperature.lua", "components/inventory.lua", "componentutil.lua", "standardcomponents.lua", "tuning.lua", "recipes.lua", "recipe.lua", "widgets/itemtile.lua", "strings.lua", "entityscript.lua", "components/propagator.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小包干燥剂与大包干燥剂（desiccant、desiccantboosted）

## 快速判断

- 职责与适用：同工厂出两个注册名的**可携带除湿物品**——`desiccant`（小包，官方名「小包干燥剂」）与 `desiccantboosted`（大包，「大包干燥剂」）。它们没有使用动作、不是装备，效果全部来自"留在持有者的 `Inventory` 里"：物品自带 `moistureabsorbersource`，入包后由持有者侧 `moistureabsorberuser` 参与每帧选源（持有者当帧湿度 >0 或加成前速率 >0 才扫，且只取有效速率最高的一件），抵掉持有者本轮一部分增湿速率。[注册](../../../raw/current/scripts/prefabs/desiccant.lua#L181-L182)、[源接线](../../../raw/current/scripts/prefabs/desiccant.lua#L156-L163)
- 优先使用：要复刻"可携带除湿物品"，接线照 [[reference/components/moistureabsorbersource]]；本页给物品侧口径——速率常量、满值停吸、放水门控、端与表现。
- 重要副作用：被选中时同时做两件事——按 `DESICCANT_DRY_RATE` 0.5（强化 0.75）给自己的 `inventoryitemmoisture` 加水（写入经 `SetMoisture` 夹在 0–100），并从持有者本轮速率里减去本源速率。两者数值可以不等：持有者净速率 >0 时本源速率先乘 0.07，实际只抵消 0.035／0.0525，而物品仍按 0.5／0.75 充水。自身到 `MAX_WETNESS`(100) 后速率回调返回 0，退出竞争。[速率与充能](../../../raw/current/scripts/prefabs/desiccant.lua#L16-L38)、[满值门禁](../../../raw/current/scripts/prefabs/desiccant.lua#L7-L14)、[写入夹取](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L146-L154)
- 修改边界：选源、净速率折算、外部控制与温度计算属组件页（见关联导航）；本页只覆盖本 prefab 的装配与本文件内回调。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `desiccant` | `fn` → `fn_common(false)`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank／build `desiccant`＋anim `idle` → `MakeInventoryFloatable("small", 0.05, 0.95)` → 加 tag `meltable` → 两个 netvar → `SetPristine` → 端分界（客户端只挂两个事件后 return）→ 主模拟装配 | 小包；速率／充能回调为 `GetRate`／`ApplyDrying`。[工厂](../../../raw/current/scripts/prefabs/desiccant.lua#L112-L171)、[分派](../../../raw/current/scripts/prefabs/desiccant.lua#L173-L179) |
| `desiccantboosted` | 同工厂 `fn_common(true)`；anim `idleboosted`，bank／build 与 assets 表共用 | 大包；回调为 `GetRate_Boosted`／`ApplyDrying_Boosted`（0.75）。[boosted 分支](../../../raw/current/scripts/prefabs/desiccant.lua#L123-L127)、[0.75](../../../raw/current/scripts/prefabs/desiccant.lua#L28-L38) |

主模拟装配顺序（有依赖）：`inspectable` → `inventoryitem`（`EnableTemperature(true)`、`SetTemperatureMaxMoisturePenalty(0)`、`SetNoWetTemperaturePenalty(true)`）→ 改 `inventoryitemmoisture` 配置（`SetExternallyControlled(true)`，源码注释要求放在 `inventoryitem` 之后）→ 写 `inventoryitemtemperature.inherentinsulation = INSULATION_TINY` → 加 `moistureabsorbersource` 并登记两个回调 → 监听 `temperaturedelta`／`onputininventory` → `MakeHauntableLaunch`。[装配](../../../raw/current/scripts/prefabs/desiccant.lua#L145-L168)

- `inventoryitemmoisture` 不是本 prefab 加的：`inventoryitem` 构造时若实体没有 `waterproofer` 就自动 `EnableMoisture(true)`；本 prefab 只是在之后改配置。[自动挂载](../../../raw/current/scripts/components/inventoryitem.lua#L87-L89)、[配置](../../../raw/current/scripts/prefabs/desiccant.lua#L151-L153)
- **没有 `stackable`／`equippable`／`edible`／`useableitem`**：每格 1 件、不能装备、无右键使用动作；"使用"就是留在物品栏里（含穿在身上的容器内的情形）。[组件清单](../../../raw/current/scripts/prefabs/desiccant.lua#L145-L168)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：moistureabsorbersource` | 入包登记为持有者的吸湿源；`SetGetDryingRateFn`／`SetApplyDryingFn` 提供速率与充能 | 仅 mastersim；持有者须有 `moisture` 才挂 user | [[reference/components/moistureabsorbersource]]；[接线](../../../raw/current/scripts/prefabs/desiccant.lua#L156-L163) |
| `组件：inventoryitemmoisture` | 本物品的储水槽；`SetExternallyControlled(true)`、`SetOnlyWetWhenSaturated(true)`、`SetOnMoistureDeltaCallback` | 外部控制只停自然漂移（不向目标湿度靠）；`DoDelta`／`SetMoisture` 等直接写入不受这个开关限制 | [[reference/components/inventoryitemmoisture]]；[配置](../../../raw/current/scripts/prefabs/desiccant.lua#L151-L153) |
| `组件：inventoryitemtemperature` | 自身温度参与"能否放水"门控；`inherentinsulation = INSULATION_TINY`（`seg_time`＝30）影响升降温度速率 | 由 `EnableTemperature(true)` 间接添加 | [[reference/components/inventoryitemtemperature]]；[配置](../../../raw/current/scripts/prefabs/desiccant.lua#L148-L154)、[INSULATION_TINY](../../../raw/current/scripts/tuning.lua#L2269) |
| `组件：moisture`（持有者侧） | 唯一调用方：`OnUpdate` 在湿度或速率为正时调 `GetDesiccantBonus(rate, dt)` 并把结果从速率里减去 | 仅 mastersim；`ForceDry` 期间提前返回 | [[reference/components/moisture]]；[调用点](../../../raw/current/scripts/components/moisture.lua#L357-L371) |
| `组件：floater`（`MakeInventoryFloatable`） | 落水漂浮：size `small`、垂直偏移 0.05、缩放 0.95 | 两变体相同 | [调用](../../../raw/current/scripts/prefabs/desiccant.lua#L129)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1580) |
| `组件：hauntable`（`MakeHauntableLaunch`） | 幽灵作祟时抛起物品，无自定义回调 | 两变体相同 | [调用](../../../raw/current/scripts/prefabs/desiccant.lua#L168) |
| `Replica／同步：net_event "desiccant.playsfx"` | 主模拟在充能跳变时 `_playsfx:push()`；客户端收到后转 `item_buff_changed`，由物品格 UI 播吸水动画与音效 | 只影响客户端表现，不改湿度 | [netvar 与客户端分支](../../../raw/current/scripts/prefabs/desiccant.lua#L133-L142)、[UI 消费](../../../raw/current/scripts/widgets/itemtile.lua#L901-L921) |
| `Replica／同步：net_bool "desiccant.isdamp"` | 主模拟按自身湿度置位（0＜湿度＜100）；客户端 `OnIsDampDirty` 改 `wet_prefix` 为 "Damp"／"Saturated" 并推 `inventoryitem_updatetooltip` | 前缀字符串取 `STRINGS.WET_PREFIX` | [dirty 回调](../../../raw/current/scripts/prefabs/desiccant.lua#L72-L87)、[置位](../../../raw/current/scripts/prefabs/desiccant.lua#L95-L101)、[常量](../../../raw/current/scripts/strings.lua#L1269-L1270)、[显示名拼接](../../../raw/current/scripts/entityscript.lua#L711-L715) |
| `API／数据：TUNING` | `DESICCANT_DRY_RATE` 0.5、`DESICCANTBOOSTED_DRY_RATE` 0.75、`DESICCANT_HELD_TEMPERATURE` 15、`DESSICANT_MIN_TEMPERATURE` 20、`DESSICANT_THRESHOLD_TEMPERATURE` 55、`MOISTUREABSORBER_RAINED_ON_EFFICIENCY_MULT` 0.07、`MAX_WETNESS` 100 | 注意 `DESSICANT_*` 与 `DESICCANT_DRY_RATE` 拼写不一致（源码原样） | [tuning](../../../raw/current/scripts/tuning.lua#L9156-L9161)、[MAX_WETNESS](../../../raw/current/scripts/tuning.lua#L88) |
| `API／数据：配方` | Shell Weaver 制造站两档：`shellweaver_desiccant`（1 盐块＋1 莎草纸，`SHELLWEAVER_ONE`）、`shellweaver_desiccantboosted`（1 盐块＋1 干燥剂，`SHELLWEAVER_THREE`），均 `manufactured=true`（产物由制造站生成） | 无掉落、无世界生成，配方是唯一获取点 | [recipes](../../../raw/current/scripts/recipes.lua#L986-L987)、[manufactured](../../../raw/current/scripts/recipe.lua#L158) |
| `资源：anim/desiccant.zip` | bank `desiccant`／build `desiccant`，anim `idle`／`idleboosted` | 两注册共用同一 assets 表 | [assets](../../../raw/current/scripts/prefabs/desiccant.lua#L1-L3)、[播放](../../../raw/current/scripts/prefabs/desiccant.lua#L121-L127) |

### 三条门禁：谁能吸、吸多少、何时放水

1. **谁能吸**：只由持有者 `moisture:OnUpdate` 在“当帧湿度 > 0 或该帧速率 > 0”时调用（或关系，不是“已干且不涨湿才跳过”）；睡袋里速率被换成 `-sleepingbagdryingrate`（负值），此时靠湿度 > 0 一侧命中。[调用条件](../../../raw/current/scripts/components/moisture.lua#L357-L359)、[睡袋分支](../../../raw/current/scripts/components/moisture.lua#L345-L347)
2. **吸多少**：`GetRate` 只看自己是否满（`moisture >= MAX_WETNESS`），未满返回 0.5／0.75；持有者在自己物品范围内取最高有效速率，只有被选中的一件被 `ApplyDrying`。source 侧还有一道折算：传进来的 `rate` 是持有者**净速率**（`moisture:OnUpdate` 里 `moisturerate + equipped − drying + bonus`），它 > 0 才把本源速率乘 0.07（小包 0.035、大包 0.0525），`rate <= 0` 不乘；而 `ApplyDrying` 用常量不受影响，仍按 0.5／0.75 充水（写入夹到 100）。[选源](../../../raw/current/scripts/components/moistureabsorberuser.lua#L20-L42)、[净速率](../../../raw/current/scripts/components/moisture.lua#L349-L354)、[折算条件](../../../raw/current/scripts/components/moistureabsorbersource.lua#L31-L41)、[充能](../../../raw/current/scripts/prefabs/desiccant.lua#L24-L26)、[写入夹取](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L146-L154)
3. **何时放水**：构造时只把外部控制初值写成 `true`（`SetExternallyControlled(true)`，**不调用**门控函数），之后只有 `temperaturedelta`／`onputininventory` 两个事件会重算；持有者变干本身不会触发重算，要等下一次事件。门是“自身温度 ≥ 20 且（当前温度或目标温度）> 55 且持有者已干”，其中“已干”＝`owner_moisture <= 0 and owner_moisture_rate <= 0`，速率由本 prefab 的 `GetOwnerMoisture` 按常规式重算（不读睡袋分支、不含本物品加成）。三条不全成立 → 外部控制开：只停自然漂移，`ApplyDrying` 的充能与其它 `DoDelta` 仍能改水量；三条全成立 → 交回自然漂移，按 `inventoryitemmoisture` 的目标湿度走：高于目标 −1 点／秒、低于目标 +0.5 点／秒。目标取自 `GetTargetMoisture` 的 `or` 链（先命中者生效）：① 浮在水面 → `MAX_WETNESS`；② 有“暴露根” → 下雨且该根无 `rainimmunity` 时取世界潮湿度，否则 0；暴露根在无 owner 的落地物上是它自身，在暴露容器上是该容器并沿父链上溯（遇骑乘者转骑手、遇不暴露的父容器作废、父链是 inventory 则改为读该持有者）；③ 否则 owner 有 `moisture` → 持有者湿度；④ 其余 → 0。所以“每秒放 1 点”只在自身水量高于目标时成立。[门控](../../../raw/current/scripts/prefabs/desiccant.lua#L53-L69)、[构造初值](../../../raw/current/scripts/prefabs/desiccant.lua#L151-L166)、[已干判定与速率重算](../../../raw/current/scripts/prefabs/desiccant.lua#L40-L58)、[目标湿度](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L179-L227)、[漂移速率](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L229-L240)

**三种速率情形**（选源用 `moisture` 当帧值，放水门控用 `GetOwnerMoisture` 复算值）：

| 持有者当帧状态（选源侧） | 是否选源 | 对持有者的抵消量 | 放水门控（独立按复算值） |
|---|---|---|---|
| 湿度 > 0、速率 < 0（已湿、正在自然变干） | 命中（湿度一侧） | 速率不 > 0 → 不乘 0.07，减 0.5／0.75，干得更快 | 独立判：复算湿度 > 0 → `is_owner_dry` 假 → 外部控制开 |
| 湿度 = 0、速率 > 0（已干但正在变湿，如淋雨） | 命中（速率一侧） | 乘 0.07 → 0.035／0.0525 | 独立判：复算速率 > 0（左列正负都不影响）→ `is_owner_dry` 假 → 外部控制开 |
| 湿度 = 0、速率 ≤ 0（已干且不再变湿） | 不命中 | — | 独立判：复算湿度 = 0 且复算速率 ≤ 0 → `is_owner_dry` 真 → 温度门通过才交回自然漂移 |

两列不是同一条链：左三列用 `moisture:OnUpdate` 当帧的 `rate`，放水列用 `GetOwnerMoisture` 的常规复算值。睡袋里两者会分叉——选源侧 `rate = -sleepingbagdryingrate`（≤ 0，靠“湿度 > 0”命中），复算侧仍按常规式（淋雨等情形可为正），所以“已干”“正在变湿”只能按复算值判；两列因此可能对不上——湿度 = 0、睡袋把选源速率压到 ≤ 0 时左列不命中，而复算速率仍可为正，放水判据照样是 `is_owner_dry` 假。[睡袋速率](../../../raw/current/scripts/components/moisture.lua#L304-L306)、[复算式](../../../raw/current/scripts/prefabs/desiccant.lua#L40-L58)

同一函数的后半段“持有者还没到已干时把自身温度压回 15”是门控的一部分：该判断只看**当前**温度，且 15 低于 `DESSICANT_MIN_TEMPERATURE`(20)，所以只要持有者 moisture > 0 或速率 > 0，袋子一被捂热就被压回 15，进不了放水分支。[降温](../../../raw/current/scripts/prefabs/desiccant.lua#L67-L69)

## 常见陷阱与限制

- **误区：带着就一定干燥**。调用条件是“湿度 > 0 **或** 速率 > 0”，两者**同时**不成立（已干且本轮速率非正）时 `moisture:OnUpdate` 根本不调这个源；反过来，人还湿着但正在自然变干（速率 < 0）仍会被选中，此时不乘 0.07、抵消满额 0.5／0.75，反而干得更快。强干状态（`ForceDry`，含 [[reference/components/moistureimmunity]]）期间 `OnUpdate` 提前返回，袋子也不会充能。[提前返回](../../../raw/current/scripts/components/moisture.lua#L338-L343)、[调用条件](../../../raw/current/scripts/components/moisture.lua#L357-L359)
- **边界：满袋只是停吸，反吸要过温度门**。到 `MAX_WETNESS` 后速率归 0、前缀变 “Saturated”，物品仍在且不掉落；放火边打开自然漂移后，也只在自身水量高于目标湿度时才以 −1 点／秒下降（低于目标反而 +0.5 点／秒吸水）。[满值](../../../raw/current/scripts/prefabs/desiccant.lua#L7-L14)、[漂移](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L229-L240)
- **边界：持有者指"最终持有者"**。`GetGrandOwner` 把穿在身上的背包展开成人；选源时扫的是持有者 `Inventory:ForEachItem`（`itemslots`／`equipslots`／`activeitem` ＋ `GetOverflowContainer()`，后者是穿在 BODY 且可打开的容器内容），所以**穿在身上的背包里的干燥剂照样生效**；扫不到的是未被人持有的容器内容（放在地上的箱子、丢在地上的背包）——这些位置算出的 owner 是容器本身、没有 `moisture`，于是不挂 user。[grand owner](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)、[扫描范围](../../../raw/current/scripts/components/inventory.lua#L667-L684)、[overflow 定义](../../../raw/current/scripts/components/inventory.lua#L1459-L1467)
- **误读：`ApplyDrying(rate, dt)` 里的 `rate`**。两个回调都不读它，充能只用常量与 `dt`；既不能当"本帧吸走多少"，也不会随持有者速率缩放。[充能回调](../../../raw/current/scripts/prefabs/desiccant.lua#L24-L26)
- **边界：`meltable` tag 不带来熔化**。该 tag 的消费端是 `propagator`：火在传播范围内对带 `frozen`／`meltable` tag 的实体推 `firemelt` 并加 `firemelt` tag；本 prefab 没有 `firemelt` 监听，所以除了被加 tag 之外没有任何行为，近火不会熔掉——真正的开关是上面的温度门控。[加 tag](../../../raw/current/scripts/prefabs/desiccant.lua#L131)、[tag 消费端](../../../raw/current/scripts/components/propagator.lua#L213-L215)
- **端分界**：客户端没有这些组件，只读两个 netvar；在客户端读 `components.inventoryitemmoisture` 或加 source 都会落空。[客户端分支](../../../raw/current/scripts/prefabs/desiccant.lua#L139-L143)

## 验证记录

- 源码审阅：2026-11-18，`steam-buildid:26474873`。逐行读 `prefabs/desiccant.lua`（182 行）与 `components/moistureabsorbersource.lua`、`moistureabsorberuser.lua`、`inventoryitemmoisture.lua`；定向核对 `moisture.lua:253-264/304-306/338-371`、`inventoryitem.lua:87-89/191-272/501-506`、`inventoryitemmoisture.lua:133-167/179-240`、`inventoryitemtemperature.lua:201-292`、`inventory.lua:667-684/1459-1467`、`componentutil.lua:1805-1839`、`tuning.lua:88/2259/9121-9126`、`recipes.lua:985-986`、`widgets/itemtile.lua:902-922`、`strings.lua:1264-1265`、`entityscript.lua:711-715`、`propagator.lua:213-215`。覆盖注册、装配、选源/折算/放水三道门禁与获取；未覆盖实机手感数值与模组宿主。
- 游戏运行：未运行；净增湿时段的吸湿与折算、火边放水节奏、满袋后的实际体验均未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/special-planting-remedies-index|特殊种植、药剂与角色制品（暂行索引）]]
