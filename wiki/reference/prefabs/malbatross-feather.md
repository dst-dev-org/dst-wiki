---
title: "邪天翁羽毛与羽毛帆布（malbatross_feather、malbatross_feathered_weave）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "邪天翁受击、撞上合格桅杆与执行死亡动画时会生成羽毛。两种死亡态走到第 39 帧时按已生成落体数补至至少 24，弃船宝箱也可产出羽毛。羽毛帆布用 6 根羽毛和 1 个丝线制作，每套飞翼风帆用 4 张帆布。"
aliases: ["malbatross_feather", "malbatross_feathered_weave", "malbatross_feather_fall", "邪天翁羽毛", "羽毛帆布", "邪天翁帆材料", "邪天翁掉落", "羽毛布"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/malbatross_feather.lua", "prefabs/malbatross_feathered_weave.lua", "prefabs/malbatross.lua", "prefabs/mast.lua", "scenarios/chest_abandonedboat.lua", "scenarios/chestfunctions.lua", "map/static_layouts/abandonedboat.lua", "components/floater.lua", "components/inventoryitem.lua", "components/fuel.lua", "components/lootdropper.lua", "components/snowmandecoratable.lua", "componentutil.lua", "standardcomponents.lua", "components/tradable.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po", "stategraphs/SGmalbatross.lua", "components/health.lua", "modutil.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 邪天翁羽毛与羽毛帆布（malbatross_feather、malbatross_feathered_weave）

## 快速判断

- `malbatross_feather`（邪天翁羽毛）与 `malbatross_feathered_weave`（羽毛帆布）是物品注册。邪天翁先生成[羽毛落体](#羽毛落体)，由落体动画结束事件生成可拾取羽毛。[羽毛与落体注册](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L70-L83)、[帆布注册](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L46-L46)
- 优先使用：查"羽毛到底怎么来"看[来源](#来源不在死亡掉落表里)；查帆布能做什么看[配方链](#配方链羽毛帆布--邪天翁帆)；查两者差异看[两者差异](#两者差异逐项对照)。
- 重要副作用：死亡掉落表处理肉、喙、宝石与草图，羽毛由状态图在死亡动画中另行生成。羽毛也来自受击、撞上合格桅杆与弃船宝箱。帆布没有羽毛的 `birdfeather`、`cattoy` 或 `snowmandecor`。[掉落表](../../../raw/current/scripts/prefabs/malbatross.lua#L396-L412) [死亡帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L478-L501) [帆布组件链](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L41)
- 修改边界：宿主的仇恨、战斗与离场见 [[reference/prefabs/malbatross]]，风帆与桅杆见 [[reference/prefabs/mast]]，丝线一侧的配方口径见 [[reference/prefabs/silk#主要消费]]（S2）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `malbatross_feather` | `fn()`：实体→`MakeInventoryPhysics`→bank／build `malbatross_feather`、播 `idle`→`MakeInventoryFloatable(inst, "med", 0.05, 0.68)`→`cattoy`／`birdfeather`→`SetPristine()`；主模拟挂组件 | 物品态；组件链与麋鹿鹅羽毛逐项相同（20 叠、7.5 秒燃料、3 秒燃烧、snowmandecor、无 tradable）。[实体段](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L7-L26)、[组件段](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L32-L45) |
| `malbatross_feather_fall` 羽毛落体 | `fallfn()` 建两面朝向的联网动画载体，复用羽毛的 bank／build，播放 `fall`。 | 工厂未装库存交互与物理。主模拟负责[换出物品并清理](#羽毛落体)。[工厂与注册](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L51-L83) |
| `malbatross_feathered_weave` | `fn()`：实体→`MakeInventoryPhysics`→bank／build `malbatross_feathered_weave`、播 `idle`→`MakeInventoryFloatable(inst, "small", 0.05, { 1.25, 1.0, 1.25 })`→`SetPristine()`；主模拟挂组件 | 独立文件；20 叠、燃料 15 秒、燃烧 7.5 秒、`inventoryitem:SetSinks(false)`；工厂**没有任何 `AddTag`**。[实体段](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L6-L26)、[组件段](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L41) |

名称取自 `NAMES.MALBATROSS_FEATHER`（邪天翁羽毛）与 `NAMES.MALBATROSS_FEATHERED_WEAVE`（羽毛帆布）。「羽毛落体」是职责描述，本版简中 PO 未命中 `STRINGS.NAMES.MALBATROSS_FEATHER_FALL`。[羽毛](../../../raw/current/scripts/languages/chinese_s.po#L347744-L347747)、[帆布](../../../raw/current/scripts/languages/chinese_s.po#L347749-L347752)

### 两者差异逐项对照

| 项目 | `malbatross_feather` | `malbatross_feathered_weave` | 证据 |
|---|---|---|---|
| 堆叠 | `STACK_SIZE_MEDITEM`＝20 | `STACK_SIZE_MEDITEM`＝20 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L35-L36)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L29)、[常量](../../../raw/current/scripts/tuning.lua#L82-L82) |
| 标签 | `cattoy`＋`birdfeather`（另有 `fuel` 组件自带的 `BURNABLE_fuel`） | 工厂无 `AddTag`，只有 `fuel` 组件自带的 `BURNABLE_fuel` | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L23-L24)、[fuel 定标签](../../../raw/current/scripts/components/fuel.lua#L1-L8) |
| 燃料 | `TINY_FUEL`＝7.5 秒 | `SMALL_FUEL`＝15 秒 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L38-L39)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L36-L37)、[常量](../../../raw/current/scripts/tuning.lua#L1683-L1684) |
| 燃烧 | `TINY_BURNTIME`＝3 秒 | `SMALL_BURNTIME`＝7.5 秒 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L43-L43)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L39-L39)、[常量](../../../raw/current/scripts/tuning.lua#L1690-L1691) |
| 雪人装饰 | 有（`snowmandecor`＋`ITEM_DATA` 一行） | 无 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L41-L41)、[条目](../../../raw/current/scripts/components/snowmandecoratable.lua#L30-L30) |
| 交易 | 无 `tradable` 组件 | 无 `tradable` 组件 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L32-L45)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L41) |
| 漂浮 | `med`／0.05／0.68 | `small`／0.05／`{1.25, 1.0, 1.25}` 三轴缩放 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L21-L21)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L20-L20)、[表缩放](../../../raw/current/scripts/components/floater.lua#L98-L108) |
| 下沉 | 走组件默认 `sinks = false` | 显式 `SetSinks(false)`，落到的仍是同一个默认值 | [默认](../../../raw/current/scripts/components/inventoryitem.lua#L75-L75)、[setter](../../../raw/current/scripts/components/inventoryitem.lua#L310-L311)、[接线](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L33-L34) |

## 来源：不在死亡掉落表里

邪天翁的 `lootdropper` 挂 `SetChanceLootTable('malbatross')`，表里是肉、喙、蓝宝石、黄宝石与草图。死亡动画在 `lootdropper` 之外生成羽毛。[接线](../../../raw/current/scripts/prefabs/malbatross.lua#L509-L510) [表](../../../raw/current/scripts/prefabs/malbatross.lua#L396-L412) [海上死亡帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L478-L507)

邪天翁的三条生成路径共用 `spawnfeather(inst, time)`。每次在以本体为圆心半径 1–3 的随机点生成一个随机朝向的 `malbatross_feather_fall`，把 `inst.feathers` 累加 1，传 `time` 时还会调整下落动画进度。[落体生成](../../../raw/current/scripts/prefabs/malbatross.lua#L188-L206)

| 触发路径 | 判定 | 结果 |
|---|---|---|
| 被攻击 `attacked` | 每次被击中做 **4 次** `TryLuckRoll(attacker, 0.05, LuckFormulas.LootDropperChance)` | 每次判定各出一根落体；至少掉一根的概率 1−0.95⁴≈**18.55%**，期望 0.2 根／次（推导）。幸运值会抬高有效概率。[调用](../../../raw/current/scripts/prefabs/malbatross.lua#L143-L147)、[常量](../../../raw/current/scripts/tuning.lua#L9412)、[幸运](../../../raw/current/scripts/componentutil.lua#L2237-L2251) |
| 撞桅杆 | 命中该分支要连过四道门禁：目标有效且**不在 `recentlycharged`**、不是同时带 `smashable` 与 `health`（那条分支直接击杀）、有 `workable` 且 `CanBeWorked()` 且动作不是 `NET`、最后才要求带 `mast` 标签 | 命中时 3 次无条件＋2 次 `math.random() < 0.3`，期望 3＋2×0.3＝**3.6 根**（推导）；结算后写 `recentlycharged[other] = true` 并 3 秒后清除，**同一个目标 3 秒内只结算一次**。只带 `mast` 但不可做工（没有 `workable` 或 `CanBeWorked()` 为假）的目标拿不到毛，撞树等其它 `workable` 目标也不掉毛。[门禁](../../../raw/current/scripts/prefabs/malbatross.lua#L252-L263)、[结算与去重](../../../raw/current/scripts/prefabs/malbatross.lua#L265-L290)、[清除](../../../raw/current/scripts/prefabs/malbatross.lua#L248-L249) |
| 死亡动画 | 海上 `death_ocean` 与地表 `death` 都在第 33／35／38 帧各出 1 个落体，第 34／36 帧各掷 30%。第 39 帧再按当时的累计数补至至少 24 | 需要实际执行对应帧。留尸条件下，实体休眠可立即切换尸体态，跳过尚未执行的帧。羽毛生成与肉、喙等清单的出物或留尸交接分开。[[reference/stategraphs/SGmalbatross#死亡帧与留尸替换|执行与早切]] [海上帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L478-L501) [地表帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L810-L833) [休眠切态](../../../raw/current/scripts/components/health.lua#L561-L610) |
| 弃船宝箱（不经邪天翁） | 条目 `item = {"goose_feather", "malbatross_feather"}`、`count` 2–5、`chance` 0.33；类型只掷一次 | 33% 出这一堆，且**整堆 2–5 个同色**（与麋鹿鹅羽毛二选一，均匀 1/2）；由 `map/static_layouts/abandonedboat.lua` 的 scenario 摆进世界。[条目](../../../raw/current/scripts/scenarios/chest_abandonedboat.lua#L30-L32)、[整堆同色](../../../raw/current/scripts/scenarios/chestfunctions.lua#L22-L36)、[摆位](../../../raw/current/scripts/map/static_layouts/abandonedboat.lua#L121-L121) |

`inst.feathers` 累计的是已经生成的落体，随本体存读档。第 39 帧补量时会计入先前受击、撞桅和死亡早期帧已经产出的羽毛，包括已拾走的羽毛。若进入该帧时已经达到 24，则无需补量。[计数](../../../raw/current/scripts/prefabs/malbatross.lua#L202-L205) [存档](../../../raw/current/scripts/prefabs/malbatross.lua#L305-L321) [补量](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L495-L501)

### 羽毛落体

主模拟收到落体的 `animover` 后，在同一世界坐标生成 `malbatross_feather`，调用新羽毛的 `floater:OnLandedServer()`，随后移除落体。漂浮组件判定落点是海面且不属于视觉地面时，使新羽毛漂浮。满足库存湿度结算门禁时也会加湿并压低温度上限。客户端在通用构造段播放动画，物品生成回调只接在主模拟。第 39 帧计算的是落体数量，实际可拾羽毛要等各落体走完换物回调。[落体分端与换物](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L51-L83)、[水面判定](../../../raw/current/scripts/components/floater.lua#L129-L132)、[落地结算](../../../raw/current/scripts/components/floater.lua#L167-L195)、[累计与补量](../../../raw/current/scripts/prefabs/malbatross.lua#L188-L206) [海上补量](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L495-L501)

## 配方链：羽毛帆布 → 邪天翁帆

| 环节 | 配方 | 说明 |
|---|---|---|
| 羽毛帆布 | `malbatross_feather` 6＋`silk` 1，`TECH.SCIENCE_TWO` | 羽毛侧最大单笔消耗；丝线侧的口径见 [[reference/prefabs/silk#主要消费]]（S2）。[L471](../../../raw/current/scripts/recipes.lua#L471-L471) |
| 邪天翁帆套件 `mast_malbatross_item` | `driftwood_log` 3＋`rope` 3＋`malbatross_feathered_weave` 4，`TECH.SEAFARING_ONE` | 帆布**唯一**的成品去向：一块帆要吃 4 张帆布，即 24 根羽毛。[L618](../../../raw/current/scripts/recipes.lua#L618-L618) |
| 部署 | `mast_malbatross_item` 的 `setondeploy(inst, "mast_malbatross")` | 放置后变成世界实体 `mast_malbatross`；拆除返料另有一条拆解配方。[部署](../../../raw/current/scripts/prefabs/mast.lua#L585-L589)、[注册](../../../raw/current/scripts/prefabs/mast.lua#L617-L618)、[拆解](../../../raw/current/scripts/recipes.lua#L1642) |
| 羽毛的其它去向 | `oceanfishingbobber_malbatross` 1 根 | 除了帆布，羽毛只进这一条配方。[L652](../../../raw/current/scripts/recipes.lua#L652-L652) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`stackable`／`fuel`／`burnable` | 两者各按自己的常量挂载，见[差异表](#两者差异逐项对照) | 主模拟 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L35-L43)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L39) |
| 组件：`inventoryitem` | 羽毛未设 `nobounce`，帆布显式 `SetSinks(false)`，两者都落在组件默认值上 | 主模拟 | [帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L33-L34)、[默认](../../../raw/current/scripts/components/inventoryitem.lua#L66-L66)、[sinks 默认](../../../raw/current/scripts/components/inventoryitem.lua#L75-L75) |
| 组件：`hauntable` | 两者都是 `MakeHauntableLaunch`：只抛飞 | 主模拟 | [羽毛](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L44-L44)、[帆布](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L41-L41) |
| 组件：`snowmandecor` | 只有羽毛有；帆布没有 | 主模拟 | [条目](../../../raw/current/scripts/components/snowmandecoratable.lua#L30-L30) |
| 标签：`cattoy`／`birdfeather` | 只有羽毛有；消费端与四色鸟羽同一处 | 两端均有 | [[reference/prefabs/bird-feathers#关联机制导航]] |
| 关联 Prefab：`malbatross_feather_fall` | 落体载体，`animover` 生成真羽毛后自删 | 服务端；每次 `spawnfeather` 一个 | [工厂](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L51-L79) |
| 关联 Prefab：`malbatross` | 宿主在受击与合格撞桅时生成落体，死亡动画的帧事件也生成落体并按累计数补量 | 服务端 | [[reference/prefabs/malbatross#死亡羽毛与留尸|活体与死亡产出]] [受击](../../../raw/current/scripts/prefabs/malbatross.lua#L143-L147) [撞桅](../../../raw/current/scripts/prefabs/malbatross.lua#L252-L290) [死亡补量](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L495-L501) |
| 关联 Prefab：`mast_malbatross_item`／`mast_malbatross` | 帆布唯一的成品去向 | 部署后为世界实体 | [部署](../../../raw/current/scripts/prefabs/mast.lua#L587-L587) |
| 资源：`anim/malbatross_feather.zip`／`anim/malbatross_feathered_weave.zip` | 各带自己一份 animation 包；落体复用羽毛的 bank／build | 原版资源，不随页分发 | [羽毛 assets](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L1-L4)、[帆布 assets](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L1-L4) |

## 典型接入

### 让邪天翁经实例字段的每次掉毛生成两个落体

- 前提与选择：在 `modmain.lua` 用 `AddPrefabPostInit` 包装主模拟实例的 `spawnfeather` 字段。适用于同时调整受击和死亡动画生成的落体。撞桅调用文件局部同名函数，保持原数。[受击调用](../../../raw/current/scripts/prefabs/malbatross.lua#L143-L147) [死亡调用](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L814-L833) [撞桅调用](../../../raw/current/scripts/prefabs/malbatross.lua#L275-L283)
- 生效与撤销：构造时包装新建或载入的本体实例。卸载后新建或重新载入的实例回到每次调用生成一个落体，旧存档的累计数仍会读回。[挂钩](../../../raw/current/scripts/modutil.lua#L592-L599) [构造后执行](../../../raw/current/scripts/mainfunctions.lua#L387-L407) [存档创建](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [绑定](../../../raw/current/scripts/prefabs/malbatross.lua#L553-L557) [存读档](../../../raw/current/scripts/prefabs/malbatross.lua#L305-L321)
- 原版依据：原函数调用一次会生成一个落体并增加一个计数。包装后死亡第 39 帧仍按进入补量循环时的差额决定迭代数，每次迭代增加两个计数，因而可超过 24。例如入循环前累计 10，则做 14 次调用，最后累计 38。[原函数](../../../raw/current/scripts/prefabs/malbatross.lua#L188-L206) [补量循环](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L827-L833)

```lua
-- modmain.lua：受击与死亡动画经实例字段生成落体，撞桅调用文件局部函数。
AddPrefabPostInit("malbatross", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    local old = inst.spawnfeather
    inst.spawnfeather = function(mb, time)
        old(mb, time)
        old(mb, time)
    end
end)
```

- 调整与验证：对照受击恰好命中一次判定，落体由 1 个变 2 个。一次合格的撞桅仍固定产生 3 个落体，外加两次独立的 30% 掷签。死亡路径对照第 33／35／38 帧的落体数，并在走到第 39 帧时按执行前计数核对补量。[受击](../../../raw/current/scripts/prefabs/malbatross.lua#L143-L147) [撞桅](../../../raw/current/scripts/prefabs/malbatross.lua#L275-L283) [死亡帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L481-L501)

## 常见陷阱与限制

- **边界：击杀场地的可拾羽毛不一定有 24 根。** 死亡时间线走到第 39 帧时补的是该本体已生成的落体总数。早切时可能跳过补量，已经拾走的羽毛也仍算在总数内。[计数](../../../raw/current/scripts/prefabs/malbatross.lua#L188-L206) [补量](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L495-L501) [早切](../../../raw/current/scripts/components/health.lua#L561-L564)
- **边界：羽毛帆布没有玩法标签。** 它只从 `fuel` 组件间接拿到 `BURNABLE_fuel`，既不是 `birdfeather`（不能供奉猫年神龛）也不是 `cattoy`，与羽毛本体不同。[组件链](../../../raw/current/scripts/prefabs/malbatross_feathered_weave.lua#L28-L41)、[对照](../../../raw/current/scripts/prefabs/malbatross_feather.lua#L23-L24)
- **边界：两者堆叠相同但燃料不同。** 同为 20 叠，羽毛 7.5 秒燃料／3 秒燃烧，帆布 15 秒／7.5 秒；别按"羽毛类"套一个值。[常量](../../../raw/current/scripts/tuning.lua#L1683-L1684)、[燃烧常量](../../../raw/current/scripts/tuning.lua#L1690-L1691)
- **边界：`SetSinks(false)` 不是差异点。** `inventoryitem.sinks` 默认就是 false，这行只是显式写默认值。[默认](../../../raw/current/scripts/components/inventoryitem.lua#L75-L75)、[setter](../../../raw/current/scripts/components/inventoryitem.lua#L310-L311)
- **边界：撞树、或撞不可做工的桅杆，都不掉毛。** 先要过 `workable`／`CanBeWorked()`／动作非 `NET` 这道门才轮到 `mast` 标签；反例是一个**只带 `mast` 标签但没有 `workable`** 的目标——它在门禁处就被挡下，一根都不生成。[门禁](../../../raw/current/scripts/prefabs/malbatross.lua#L252-L263)

## 验证记录

- Steam build 26797476 核对落体注册与换物、三条宿主生成路径、计数存读档和留尸早切。物品、配方、宝箱及原示例沿用 26474873 的审阅，所引脚本逐件同一，已引译文的锚点和内容一致。
- 未覆盖：幸运倍率曲线、实机动画时长与落体可拾数量。
- 游戏运行：未运行。受击与撞桅的概率／期望是源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

## 相关链接

- 同族羽毛：[[reference/prefabs/bird-feathers]]、[[reference/prefabs/goose-feather]]
- 丝线一侧：[[reference/prefabs/silk]]
- 海航设施：[[reference/prefabs/mast]]

返回 [[index/reference/prefabs/animal-drops-index|动物掉落与巢材]]、[[index/reference/prefabs/index|Prefab 索引]]。
