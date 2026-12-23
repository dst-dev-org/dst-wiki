---
title: "麋鹿鹅羽毛（goose_feather）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "查麋鹿鹅与幼崽的基准羽毛清单、幸运判定、留尸与燃烧结算，以及克劳斯袋、弃船宝箱、20 叠、7.5 秒燃料、3 秒燃烧和 6 条配方。"
aliases: ["goose_feather", "麋鹿鹅羽毛", "鹅毛", "大鹅羽毛", "麋鹿鹅掉落", "羽毛扇材料", "龙卷风法杖材料"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/goose_feather.lua", "prefabs/moose.lua", "prefabs/mossling.lua", "components/lootdropper.lua", "entityscript.lua", "componentutil.lua", "prefabs/corpses.lua", "components/klaussackloot.lua", "scenarios/chest_abandonedboat.lua", "scenarios/chestfunctions.lua", "components/tradable.lua", "components/fueled.lua", "components/snowmandecoratable.lua", "standardcomponents.lua", "prefabs/pigking.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po", "prefabs/klaus_sack.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 麋鹿鹅羽毛（goose_feather）
## 快速判断

- 职责与适用：`prefabs/goose_feather.lua` 只注册一个物品 `goose_feather`（麋鹿鹅羽毛），没有任何变体或 `_fall`／`_inv` 兄弟注册。[注册](../../../raw/current/scripts/prefabs/goose_feather.lua#L49-L49)
- 优先使用：查掉落看[来源](#来源麋鹿鹅与两条支线)；查"几根做一件"看[消费者](#消费者6-条配方)；查堆叠／燃料／燃烧时间看[注册与构造](#注册与构造)。
- 重要副作用：**没有 `tradable` 组件**（不是"金值 0"，是根本没挂），所以猪王完全不接受；带 `cattoy`／`birdfeather` 两个玩法标签，可喂浣猫、可作猫年神龛供奉；燃料值 7.5 秒但燃烧只需 3 秒。[组件链](../../../raw/current/scripts/prefabs/goose_feather.lua#L31-L44)、[标签](../../../raw/current/scripts/prefabs/goose_feather.lua#L22-L23)
- 修改边界：麋鹿鹅本体（刷新、巢、小鹅、狂暴）归 `moose.lua`／`mossling.lua`，本页只写"谁产出它"的那几行；羽毛扇见 [[reference/prefabs/cooling-fans]]，龙卷风法杖见 [[reference/prefabs/staffs-more]]（S2）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `goose_feather` | `fn()`：实体→`MakeInventoryPhysics`→bank／build `goose_feather`、播 `idle`→`MakeInventoryFloatable(inst, "med", 0.05, 0.68)`→打标签→`SetPristine()`；主模拟挂组件 | 单一注册，无分支、无外包工厂。[实体与动画](../../../raw/current/scripts/prefabs/goose_feather.lua#L6-L25) |

主模拟组件顺序：`inspectable`→`inventoryitem`→`stackable`（`STACK_SIZE_MEDITEM`）→`fuel`（`TINY_FUEL`）→`snowmandecor`→`MakeSmallBurnable(TINY_BURNTIME)`→`MakeSmallPropagator`→`MakeHauntableLaunch`。[组件链](../../../raw/current/scripts/prefabs/goose_feather.lua#L31-L46)

| 属性 | 取值 | 定义处 | 结算处与条件 |
|---|---|---|---|
| 堆叠 | 20 | `maxsize = TUNING.STACK_SIZE_MEDITEM`。[定义](../../../raw/current/scripts/prefabs/goose_feather.lua#L34-L35)、[常量](../../../raw/current/scripts/tuning.lua#L82-L82) | 与四色鸟羽的 40 叠不同 |
| 燃料 | 7.5 秒 | `TINY_FUEL = seg_time*.25`，`seg_time`＝30 秒。[定义](../../../raw/current/scripts/prefabs/goose_feather.lua#L37-L38)、[常量](../../../raw/current/scripts/tuning.lua#L1683) | `fuelvalue × bonusmult × mult × wetmult × masterymult`；湿件再乘 0.75。[结算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[湿惩罚](../../../raw/current/scripts/tuning.lua#L1681) |
| 燃烧 | 3 秒 | `TINY_BURNTIME = seg_time*.1`。[接线](../../../raw/current/scripts/prefabs/goose_feather.lua#L42-L42)、[常量](../../../raw/current/scripts/tuning.lua#L1690) | 入 `burnable:SetBurnTime`；同为羽毛却比四色鸟羽短 4.5 秒。[helper](../../../raw/current/scripts/standardcomponents.lua#L166-L173) |
| 漂浮 | `med`／偏移 0.05／缩放 0.68 | [接线](../../../raw/current/scripts/prefabs/goose_feather.lua#L20-L20) | `floater:SetSize`／`SetVerticalOffset`／`SetScale`。[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1575) |

名称核验（S1）：`NAMES.GOOSE_FEATHER`＝麋鹿鹅羽毛，prefab 没有 `SetPrefabName`，注册名与显示名一致。[po](../../../raw/current/scripts/languages/chinese_s.po#L346134-L346137)

## 来源：麋鹿鹅与两条支线

麋鹿鹅与幼崽生成战利品清单时，`1.00` 项直接入表，`0.33` 项各掷一次，判定概率可受有效击杀者的幸运调整。常规死亡态走直接掉落分支时，清单交给 `DropLoot`。已暂存的清单随成功替换移交尸体。尸体肉量等级达到 2 后，多项清单可按剩余肉量折减，影响羽毛落地数量。幼崽的死亡与留尸接线见 [[reference/prefabs/mossling#离季与清理|幼崽离季与清理]]。[取幸运与概率](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[生成清单](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)、[死亡分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[移交](../../../raw/current/scripts/componentutil.lua#L1563-L1585)、[尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)

| 来源 | 接线 | 实际结果 |
|---|---|---|
| 麋鹿鹅 `moose` | `SetChanceLootTable('moose')`，`goose_feather` 三条 `1.00` 与两条 `0.33` | 初始清单固定 3 根，额外两根分别按基础概率 33% 判定。无幸运修正时，初始清单期望 `3 + 2 × 0.33`，即 **3.66 根**。同表还有肉 6、鸟腿 2、雕塑草图 1。[表](../../../raw/current/scripts/prefabs/moose.lua#L26-L42)、[接线](../../../raw/current/scripts/prefabs/moose.lua#L227-L228) |
| 小鹅 `mossling` | `SetChanceLootTable('mossling')`，两条 `1.00` 与一条 `0.33` | 初始清单固定 2 根，额外一根基础概率 33%。无幸运修正时，初始清单期望 2.33 根。[表](../../../raw/current/scripts/prefabs/mossling.lua#L22-L29)、[接线](../../../raw/current/scripts/prefabs/mossling.lua#L163-L164) |
| 克劳斯袋 `klaus_sack` | 常规第四包从 `giant_loot3` 的 8 项中取 2 个不同项，第二次撞号改取末项 | 本版新抽羽毛的概率为 2/8＝**25%**，命中给一叠 **5 根**。旧档可沿用原先抽到的单根。[表](../../../raw/current/scripts/components/klaussackloot.lua#L24-L34)、[抽取与存读](../../../raw/current/scripts/components/klaussackloot.lua#L127-L169)、[按表项设堆叠](../../../raw/current/scripts/prefabs/klaus_sack.lua#L34-L50) |
| 弃船宝箱 `chest_abandonedboat` | 条目 `item = {"goose_feather", "malbatross_feather"}`、`count` 2–5、`chance` 0.33 | 先 33% 判定是否生成；生成时**整堆 2–5 个同色**——类型在 `count` 循环之前只掷一次（两色均匀 1/2），循环里每个都用同一个 `itemToSpawn`。[条目](../../../raw/current/scripts/scenarios/chest_abandonedboat.lua#L30-L32)、[整堆同色](../../../raw/current/scripts/scenarios/chestfunctions.lua#L22-L36) |

## 消费者：6 条配方

| 配方（注册名） | 用量 | 科技／门槛 | 证据 |
|---|---|---|---|
| `featherfan`（羽毛扇） | **5**（＋芦苇 2、绳索 2） | `TECH.SCIENCE_TWO` | [L526](../../../raw/current/scripts/recipes.lua#L526-L526) |
| `staff_tornado`（龙卷风法杖） | **10**（＋闪电羊角 1、齿轮 1） | `TECH.SCIENCE_TWO` | [L490](../../../raw/current/scripts/recipes.lua#L490-L490) |
| `book_rain`（降雨书） | 2（＋纸莎草 2） | `builder_tag = bookbuilder` | [L289](../../../raw/current/scripts/recipes.lua#L289-L289) |
| `battlesong_instant_revive`（复活战歌） | 3（＋纸莎草 1、羽毛笔 1） | 技能 `wathgrithr_songs_revivewarrior` | [L189](../../../raw/current/scripts/recipes.lua#L189-L189) |
| `oceanfishingbobber_goose`（海钓浮子） | 1 | `TECH.FISHING_ONE` | [L651](../../../raw/current/scripts/recipes.lua#L651-L651) |
| `wx78module_spin`（WX 旋转模块） | 1（＋废料数据 6） | `TECH.ROBOTMODULECRAFT_ONE` | [L781](../../../raw/current/scripts/recipes.lua#L781-L781) |

两条大消耗链的效果与上限不在本页：羽毛扇的扇风结算见 [[reference/prefabs/cooling-fans#扇风结算]]，龙卷风法杖的召唤与伤害见 [[reference/prefabs/staffs-more#配方与获取]]（S2）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`stackable`／`fuel`／`burnable`／`hauntable` | 20 叠；燃料 7.5 秒、燃烧 3 秒、`MakeSmallPropagator` 受热点燃；`MakeHauntableLaunch` 注册抛射回调，无点火分支 | 主模拟 | [接线](../../../raw/current/scripts/prefabs/goose_feather.lua#L34-L44)、[hauntable](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |
| 组件：`snowmandecor` | 标记组件＋`ITEM_DATA` 里 `goose_feather` 一行（`snowman_decor` 动画） | 主模拟；按 `hash(prefab)` 查表扣件 | [接线](../../../raw/current/scripts/prefabs/goose_feather.lua#L40-L40)、[数据](../../../raw/current/scripts/components/snowmandecoratable.lua#L26-L26) |
| 标签：`cattoy`／`birdfeather` | 浣猫玩具、猫年神龛供奉 | 两端均有 | 消费端与四色鸟羽同一处，见 [[reference/prefabs/bird-feathers#关联机制导航]] |
| 关联 Prefab：`featherfan`／`staff_tornado`／`book_rain`／`battlesong_instant_revive`／`oceanfishingbobber_goose`／`wx78module_spin` | 6 条配方消费本物品 | 见上表 | [[reference/prefabs/cooling-fans]]、[[reference/prefabs/staffs-more]] |
| 资源：`anim/goose_feather.zip` | 单条 animation 包，bank＝build＝`goose_feather` | 原版资源，不随页分发 | [assets](../../../raw/current/scripts/prefabs/goose_feather.lua#L1-L4) |

## 典型接入
### 让麋鹿鹅羽毛可以卖给猪王

- 前提与选择：服务端 `modmain.lua` postinit。与四色鸟羽不同，本 prefab **根本没有 `tradable` 组件**，要先 `AddComponent` 再写 `goldvalue`（直接赋值会因 `components.tradable == nil` 报错）；只影响之后生成的实体，移除模组即回到无组件状态。[原组件链](../../../raw/current/scripts/prefabs/goose_feather.lua#L31-L44)
- 原版依据：`pigking` 的接受判定读 `item.components.tradable.goldvalue > 0`，没有组件直接不满足；组件默认金值 0。[判定](../../../raw/current/scripts/prefabs/pigking.lua#L605-L605)、[默认值](../../../raw/current/scripts/components/tradable.lua#L3-L3)

```lua
-- modmain.lua：goose_feather 原版没有 tradable，先补组件再给金值
AddPrefabPostInit("goose_feather", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.tradable == nil then
        inst:AddComponent("tradable")
    end
    inst.components.tradable.goldvalue = 1
end)
```

- 调整与验证：金值同时决定猪王回给的金块数；本例未运行，只核对组件创建顺序与猪王判定，实机需递一根确认收下。

## 常见陷阱与限制

- **误区：麋鹿鹅羽毛能卖。** 它没有 `tradable` 组件（不是金值 0），猪王判定直接落空。[组件链](../../../raw/current/scripts/prefabs/goose_feather.lua#L31-L44)、[判定](../../../raw/current/scripts/prefabs/pigking.lua#L605-L605)
- 成年麋鹿鹅的初始清单最多有 5 根，尸体放出战利品时可按肉量折减。若成年体在普通燃烧中进入直接掉落结算，羽毛项会变成灰烬，实际落地的羽毛为 0。见 [[reference/prefabs/moose#死亡与掉落|成年体掉落流程]]。[羽毛表项](../../../raw/current/scripts/prefabs/moose.lua#L36-L40)、[尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)、[燃烧掉落](../../../raw/current/scripts/components/lootdropper.lua#L414-L444)
- **边界：燃烧时间只有 3 秒。** 燃料值 7.5 秒与燃烧时间 3 秒是两套数值（`TINY_FUEL` vs `TINY_BURNTIME`），不要混用。[燃料](../../../raw/current/scripts/tuning.lua#L1683)、[燃烧](../../../raw/current/scripts/tuning.lua#L1690)
- **边界：堆叠 20 而不是 40。** 同为羽毛，四色鸟羽是 `STACK_SIZE_SMALLITEM`＝40，本物品是 `STACK_SIZE_MEDITEM`＝20。[定义](../../../raw/current/scripts/prefabs/goose_feather.lua#L35-L35)、[对照](../../../raw/current/scripts/tuning.lua#L82-L83)
- **未核验**：未运行游戏。克劳斯袋与弃船宝箱的概率按表推导（本版新抽 2/8 与 0.33×整堆同色），未在存档里验证实际出现频率；幸运倍率的具体曲线未展开。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。第三池新抽麋鹿鹅羽毛的概率为 25%，命中给一叠 5 根。旧档可能保留单根。仅静态核对，未实机测试。
- 源码审阅：2026-11-10，Steam buildid 26474873。通读 `prefabs/goose_feather.lua` 全文；`prefabs/moose.lua` 的 `SetSharedLootTable('moose')` 与接线；`prefabs/mossling.lua` 的对应表；`components/klaussackloot.lua` 的 `giant_loot3` 与两次抽取；`scenarios/chest_abandonedboat.lua` 与 `chestfunctions.lua` 的"整堆同色"（类型只掷一次）；`components/lootdropper.lua` 的 `GetChance`／`GetEntityLuckChance` 路径与 `chanceloottable` 分派；`components/fueled.lua` 的 `TakeFuelItem`；`standardcomponents.lua` 的 `MakeSmallBurnable`／`MakeHauntableLaunch`／`MakeInventoryFloatable`；`components/snowmandecoratable.lua` 的条目；`tuning.lua` 的四个常量；`recipes.lua` 的 6 行；`chinese_s.po` 名称。
  检索范围包含掉落表、宝箱、配方和实体注册。另核对初始清单、击杀者幸运、死亡时的清单移交、尸体折算和成年体直接掉落时的燃烧转换。未覆盖全量尸体处置和 WX 模块的实际效果。
- 游戏运行：未运行。基准清单的期望根数与时长均为源码推导，`seg_time`＝30 秒、`total_day_time`＝480 秒。
- 复审修订：2026-11-10，R2 条目：P1-1（克劳斯袋 9 项、2/9）、P1-2（宝箱整堆同色）、P3-6（补 `prefabs/pigking.lua`）。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 见交付回报。

## 相关链接

- 羽毛扇：[[reference/prefabs/cooling-fans]]；龙卷风法杖：[[reference/prefabs/staffs-more]]。同族羽毛见 [[reference/prefabs/bird-feathers]]、[[reference/prefabs/malbatross-feather]]。成年体的战利品及留尸结算见 [[reference/prefabs/moose#死亡与掉落|麋鹿鹅本体]]。

返回 [[index/reference/prefabs/animal-drops-index|动物掉落与巢材]]、[[index/reference/prefabs/index|Prefab 索引]]。
