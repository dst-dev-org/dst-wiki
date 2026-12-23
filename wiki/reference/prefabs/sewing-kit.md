---
title: "针线包（sewing_kit）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "sewingkit.lua（文件名）注册的 sewing_kit：5 次 finiteuses 的手工缝补工具，靠 sewing 组件对带 needssewing 标签的 fueled USAGE 目标一次性回补 TUNING.SEWINGKIT_REPAIR_VALUE（5 个游戏日的燃料量，实际净回补受目标剩余空间封顶），成功后扣 1 次、给修理者推 repair 事件与 sewing_kit 成就；与可靠的胶布（sewing_tape）分工。"
aliases: ["sewing_kit", "sewingkit", "针线包", "Sewing Kit", "缝纫包", "缝补工具", "修补衣物"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sewingkit.lua", "components/sewing.lua", "components/fueled.lua", "components/finiteuses.lua", "components/inventoryitem.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "standardcomponents.lua", "tuning.lua", "achievements.lua", "recipes.lua", "recipes_filter.lua", "prefabs/blueprint.lua", "prefabs/sewing_tape.lua", "scenarios/chest_abandonedboat.lua", "scenarios/chestfunctions.lua", "util.lua", "prefabs/winter_tree.lua", "prefabs/smashables.lua", "prefabs/charlie_stage.lua", "prefabs/hedgehound_bush.lua", "prefabs/hound.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 针线包（sewing_kit）

## 快速判断

- 职责与适用：`prefabs/sewingkit.lua` 只注册 `sewing_kit` 一件（**注册名带下划线，文件名不带**）。它是"手工缝补"这一条修理通道的工具端：给带 `needssewing` 标签的目标补 `fueled` 燃料量，用完 5 次自毁。想借鉴"有限次工具＋目标侧标签门禁＋成功后额外回调"的接线时读这里。[注册](../../../raw/current/scripts/prefabs/sewingkit.lua#L54)、[数值](../../../raw/current/scripts/tuning.lua#L2375-L2376)
- 优先使用：组件接口读 [[reference/components/sewing#关键接口]]；目标侧标签生命周期读 [[reference/components/fueled#关键接口]]；耗尽语义读 [[reference/components/finiteuses#关键接口]]；想区分"针线包 vs 胶布"读[与 sewing_tape 的分工](#与-sewingtape-的分工)。
- 重要副作用：成功缝补会 ①`fueled:DoDelta(repair_value)`（净回补＝目标剩余空间与 2400 的较小值，钳制在 `[0, maxfuel]`）②扣 1 次 `finiteuses` ③调 `onsewn` 给修理者推 `repair` ④发 `sewing_kit` 成就。顺序固定，所以扣到 0 时道具先被移除、回调里不能再假设工具有效。[DoSewing](../../../raw/current/scripts/components/sewing.lua#L6-L27)
- 修改边界：本页不展开 `fueled` 的分段／速率与目标装备清单，也不展开成就系统的判定条件；`sewing_tape` 的船漏通道归 [[reference/prefabs/boat-patches]]。[胶布双通道](../../../raw/current/scripts/prefabs/sewing_tape.lua#L39-L47)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sewing_kit` | `fn`：实体基础＋`MakeInventoryPhysics` → bank／build 均 `sewing_kit`、`PlayAnimation("idle")` → `MakeInventoryFloatable("small", 0.05, 0.8)` → `scrapbook_specialinfo = "SEWINGKIT"` → `SetPristine` 端分界 → 主模拟：`finiteuses`（上限＝当前＝`TUNING.SEWINGKIT_USES`＝5，`SetOnFinished(inst.Remove)`）、`sewing`（`repair_value = TUNING.SEWINGKIT_REPAIR_VALUE`、`onsewn = onsewn`）、`inspectable`、`inventoryitem`、`MakeHauntableLaunch` | 唯一实例；无 `stackable`／`equippable`／`weapon`／`tool`，也没调 `SetSinks`。[完整工厂](../../../raw/current/scripts/prefabs/sewingkit.lua#L10-L52) |

数值（tuning 键＋本版实际值）：

| 键 | 值 | 作用点 |
|---|---|---|
| `SEWINGKIT_USES` | 5 | `finiteuses:SetMaxUses`／`SetUses` 各一次，即上限与初始都是 5 |
| `SEWINGKIT_REPAIR_VALUE` | `total_day_time * 5`＝`30 × 16 × 5`＝2400 燃料秒（＝5 个游戏日） | 直接传给 `fueled:DoDelta`，不是百分比；实际可用时长还要除以目标的 `fueled.rate` 与速率修正 |

[SEWINGKIT_USES／REPAIR_VALUE](../../../raw/current/scripts/tuning.lua#L2375-L2376)、[`total_day_time`](../../../raw/current/scripts/tuning.lua#L19-L20)、[`DoDelta` 钳制](../../../raw/current/scripts/components/fueled.lua#L305-L323)、[图鉴说明也写"最多 5 天"](../../../raw/current/scripts/languages/chinese_s.po#L365655-L365657)

名称核验（简中 `.po` 的 `msgctxt`）：`STRINGS.NAMES.SEWING_KIT`＝针线包（Sewing Kit）；配方描述 `RECIPE_DESC.SEWING_KIT`＝缝补受损的衣物。；检视语 `DESCRIBE.SEWING_KIT`＝补好！全都补好啦！；图鉴特殊说明 `SCRAPBOOK.SPECIALINFO.SEWINGKIT`＝使用针线包修复的物品可恢复最多5天的耐久。；动作 `ACTIONS.SEW.GENERIC`＝缝补。[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L351894-L351897)、[RECIPE_DESC](../../../raw/current/scripts/languages/chinese_s.po#L361475-L361477)、[DESCRIBE](../../../raw/current/scripts/languages/chinese_s.po#L19419-L19422)、[SCRAPBOOK.SPECIALINFO](../../../raw/current/scripts/languages/chinese_s.po#L365655-L365657)、[SEW 台词](../../../raw/current/scripts/languages/chinese_s.po#L1799-L1802)

获取途径（配方之外还有四种）：

- **配方**：`Recipe2("sewing_kit")`＝木头 1＋蜘蛛丝 8＋犬牙 2，`TECH.SCIENCE_TWO`；同时登记在 `TOOLS` 与 `CLOTHING` 两个制作分类里。因为既没有 `nounlock` 也没有 `builder_tag`、且有正科技等级，`blueprint.lua` 的注册循环会为它生成 `sewing_kit_blueprint`。[配方](../../../raw/current/scripts/recipes.lua#L528)、[分类](../../../raw/current/scripts/recipes_filter.lua#L924)、[分类](../../../raw/current/scripts/recipes_filter.lua#L1101)、[蓝图循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)
- **沉船宝箱场景**：`scenarios/chest_abandonedboat` 的 `LOOT` 第 8 项是 `{"sewing_kit", "panflute"}`，整项 `chance = 0.66`、`count = 1`、`initfn = RandomFiniteusesPercent`。`chestfunctions.AddChestItems` 先用 `math.random(#itemToSpawn)` 在这两个候选里等概率择一，再对整项掷 `math.random() <= 0.66`；成功只生成 1 件，所以不是"两个各 66%"或"各给一件"。`RandomFiniteusesPercent` 把次数设为 `ceil(GetRandomMinMax(.4, .8) * total)`；`math.random()` 落在 `[0,1)`，5 次的 40%～80% 向上取整只能得到 2～4，满 5 次不可达。容器格数少于条目数时先无放回抽条目，整箱一件未成时再整轮重试。[场景](../../../raw/current/scripts/scenarios/chest_abandonedboat.lua#L61-L64)、[函数](../../../raw/current/scripts/scenarios/chest_abandonedboat.lua#L17-L19)、[抽取](../../../raw/current/scripts/scenarios/chestfunctions.lua#L20-L31)、[随机浮点](../../../raw/current/scripts/util.lua#L551-L553)、[重试](../../../raw/current/scripts/scenarios/chestfunctions.lua#L49-L51)
- **冬季盛宴礼物**：`winter_tree` 的 `random_gift1` 权重表里有 `sewing_kit = .2`，由 `GetNiceWinterTreeGiftLoot` 以 `weighted_random_choice` 抽一项。[权重](../../../raw/current/scripts/prefabs/winter_tree.lua#L317-L323)、[抽取](../../../raw/current/scripts/prefabs/winter_tree.lua#L360-L377)
- **花瓶砸碎**：`smashables` 的 `vase` 分支把 `sewing_kit` 以 0.1 权重放进随机掉落池（`numrandomloot = 1`）。[掉落](../../../raw/current/scripts/prefabs/smashables.lua#L268-L281)
- **舞台奖励**：`charlie_stage` 的 `REWARDPOOL` 中 `tailor` 一行含 `sewing_kit`；表演完成且未 `skip_hound_spawn` 时随机抽一行，该行三项（`name` 字段不进 `ipairs`）先由 `hedgehound_bush` 挂载、化成 `hedgehound` 后各带一项，击杀带 `sewing_kit` 的那只才掉。[奖励池](../../../raw/current/scripts/prefabs/charlie_stage.lua#L154-L162)、[发放](../../../raw/current/scripts/prefabs/charlie_stage.lua#L172-L181)、[灌木转猎犬](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L45-L69)、[猎犬掉落](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)

## 关键流程：一次缝补

1. **候选**：`componentactions` 的 `USEITEM` 组 `sewing` 收集器只在目标带 `needssewing` 时插入 `SEW`；唯一例外是"骑着坐骑、且目标不是自己随身携带的物品"时不出候选。[候选](../../../raw/current/scripts/componentactions.lua#L1717-L1723)
2. **标签从哪来**：`fueled` 在 `fueltype`／`secondaryfueltype` 为 `FUELTYPE.USAGE`、且 `currentfuel < maxfuel`、且未设 `no_sewing` 时加 `needssewing`；满值时由 `onmaxfuel` 摘掉。所以"满耐久的衣物不出现缝补选项"是目标侧的结果，不是针线包自己在判。[标签维护](../../../raw/current/scripts/components/fueled.lua#L5-L18)、[满值摘标](../../../raw/current/scripts/components/fueled.lua#L62-L72)
3. **执行**：`ACTIONS.SEW.fn` 要求 `act.target.components.fueled ~= nil` 且 `act.invobject.components.sewing ~= nil`，然后调 `sewing:DoSewing`；`DoSewing` 自己再查一次 `needssewing`，通过才 `DoDelta`。[动作](../../../raw/current/scripts/actions.lua#L1015-L1022)、[`DoSewing`](../../../raw/current/scripts/components/sewing.lua#L6-L27)
4. **消耗**：有 `finiteuses` 就 `Use(1)`，否则若有 `stackable` 才 `Get(1):Remove()`；两者都没有则不消耗但仍返回 true。顺序是"先回补、再消耗"：最后一次同样提交完整 `repair_value`，但净回补仍受目标 `maxfuel` 封顶，工具照常耗尽。[消耗分支](../../../raw/current/scripts/components/sewing.lua#L12-L16)、[钳制](../../../raw/current/scripts/components/fueled.lua#L305-L308)
5. **回调**：`onsewn(inst, target, doer)` 在本页实现为 `doer:PushEvent("repair")`，用于驱动人物侧表现；随后 `AwardPlayerAchievement("sewing_kit", doer)`。[回调](../../../raw/current/scripts/prefabs/sewingkit.lua#L6-L8)、[成就](../../../raw/current/scripts/components/sewing.lua#L22)、[成就登记](../../../raw/current/scripts/achievements.lua#L24)
6. **玩家侧**：服务端 `SGwilson` 把 `ACTIONS.SEW` 映到 `dolongaction`，客户端预测同样映射，没有专属状态。[服务端](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1230)、[客户端](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L525)

## 与 sewing_tape 的分工

| 维度 | `sewing_kit`（本页） | `sewing_tape`（可靠的胶布） |
|---|---|---|
| 消耗模型 | `finiteuses` 5 次，耗尽 `inst.Remove` | `stackable`（`STACK_SIZE_SMALLITEM`），每次 `Get(1):Remove()` |
| 缝补量 | `SEWINGKIT_REPAIR_VALUE`＝5 个游戏日燃料量 | `SEWING_TAPE_REPAIR_VALUE`＝5 个游戏日燃料量（同值） |
| 额外通道 | 无，只有 `sewing` | 另挂 `boatpatch`（`patch_type = "tape"`）能补船漏 |
| 台词 | `ACTIONS.SEW` 走默认 `GENERIC`（缝补） | 物品带 `tape` 标签，`strfn` 返回 `PATCH`（修补） |
| 获取 | 配方／蓝图／沉船宝箱／冬宴礼物／花瓶／舞台奖励 | 配方（`handyperson` 限定） |

[胶布取值](../../../raw/current/scripts/tuning.lua#L2378)、[胶布工厂](../../../raw/current/scripts/prefabs/sewing_tape.lua#L24-L47)、[台词分支](../../../raw/current/scripts/actions.lua#L1009-L1013)

两者共用同一套 `sewing` 组件与 `needssewing` 门禁，因此"目标能不能缝"与工具是针线包还是胶布无关；差别只在消耗模型、额外通道和台词。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：sewing | 主模拟挂载；`repair_value`＋`onsewn`，承载 `DoSewing` | 唯一宿主；组件的候选注册按组件名自动完成 | [[reference/components/sewing#关键接口]]；[接线](../../../raw/current/scripts/prefabs/sewingkit.lua#L40-L42) |
| 组件：finiteuses | 上限＝当前＝5；耗尽 `inst.Remove`，不留残骸 | 主模拟 | [[reference/components/finiteuses#关键接口]]；[接线](../../../raw/current/scripts/prefabs/sewingkit.lua#L33-L36)、[耗尽](../../../raw/current/scripts/components/finiteuses.lua#L64-L79) |
| 组件：fueled（目标侧） | 提供 `needssewing` 标签与 `DoDelta`；本页不挂 | 目标侧 `FUELTYPE.USAGE` | [[reference/components/fueled#关键接口]]；[标签](../../../raw/current/scripts/components/fueled.lua#L5-L18) |
| 动作：`ACTIONS.SEW` | 候选＝目标 `needssewing`；执行检查双方组件后转 `DoSewing` | 服务端结算；无 `SetConsumption` 配置，扣次写在组件里 | [定义](../../../raw/current/scripts/actions.lua#L445)、[fn](../../../raw/current/scripts/actions.lua#L1015-L1022) |
| 组件：inventoryitem／inspectable | 可入栏、可检视；未调 `SetSinks`，`sinks` 保持 `false` | 主模拟 | [[reference/components/inventoryitem#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/sewingkit.lua#L45-L47)、[默认值](../../../raw/current/scripts/components/inventoryitem.lua#L75) |
| helper：漂浮与作祟 | `MakeInventoryFloatable("small", 0.05, 0.8)`；`MakeHauntableLaunch` | 公共端／主模拟 | [[reference/components/floater]]、[[reference/components/hauntable]]；[接线](../../../raw/current/scripts/prefabs/sewingkit.lua#L23-L49) |
| 数据：`SCRAPBOOK.SPECIALINFO.SEWINGKIT` | 图鉴特殊说明；文案自述"最多 5 天" | 图鉴面板行为未展开 | [字符串](../../../raw/current/scripts/languages/chinese_s.po#L365655-L365657) |
| 关联 Prefab：`sewing_kit_blueprint` | 由 `blueprint.lua` 的注册循环按配方生成（`CanBlueprintSpecificRecipe` 为真） | 生成期注册，非本文件声明 | [循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)、[判定](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74) |
| 关联 Prefab：`sewing_tape` | 同通道的另一种工具（堆叠、另挂 boatpatch） | 见[分工表](#与-sewingtape-的分工) | [[reference/prefabs/repair-supplies]]、[[reference/prefabs/boat-patches]] |
| 资源：`anim/sewing_kit.zip` | bank／build 同名，播 `idle` | 声明即使用 | [assets](../../../raw/current/scripts/prefabs/sewingkit.lua#L1-L4)、[使用](../../../raw/current/scripts/prefabs/sewingkit.lua#L19-L21) |

## 典型接入

### 把单次修补量改成 10 天并保留 5 次

- 前提与选择：修补量是 `sewing.repair_value` 的实例字段，工厂赋值后 `AddPrefabPostInit` 可覆盖；次数上限走 `finiteuses`，两者互不影响。
- 生效与撤销：只影响此后生成／载入的针线包；已存在的实例按存档剩余次数恢复、修补量取新值。停用后新建实例恢复 `SEWINGKIT_REPAIR_VALUE`。
- 原版依据：`SetMaxUses`／`SetUses` 与 `repair_value` 是两处独立赋值，胶布不走这段代码。[原赋值](../../../raw/current/scripts/prefabs/sewingkit.lua#L33-L42)

```lua
-- modmain.lua（模组环境）
AddPrefabPostInit("sewing_kit", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local sewing = inst.components.sewing
    if sewing ~= nil then
        sewing.repair_value = GLOBAL.TUNING.TOTAL_DAY_TIME * 10
    end
end)
```

- 调整与验证：单位是 fueled 的燃料秒，不是"天数"；`DoSewing` 每次提交完整 `repair_value`，实际净回补是目标剩余空间与该值的较小值。只缺 100 的合法目标，最后一次也只回补 100，工具照常耗尽并扣 1 次。若目标 `fueled.rate` 不为 1，实际可穿天数要再除一次。

## 常见陷阱与限制

- **误区：针线包能修任意受损物品**。它只走 `sewing` 通道，目标必须同时具备 `fueled` 且挂着 `needssewing`。护甲耐久（`armor.condition`）、工具次数（`finiteuses`）都不在这条通道上，用针线包点它们连候选都不出。[动作前置](../../../raw/current/scripts/actions.lua#L1015-L1022)
- **边界：满耐久目标不消耗**。`needssewing` 在 `currentfuel == maxfuel` 时被 `onmaxfuel` 摘掉，所以"点得动但没效果"这种情况不存在——候选直接消失。反过来，模组若手工保留标签并直接调 `DoSewing`，会白扣一次；`DoSewing` 直接解引用目标的 `components.fueled`，直调方还要先保证该组件存在。[摘标](../../../raw/current/scripts/components/fueled.lua#L62-L72)、[`DoSewing` 不查余量](../../../raw/current/scripts/components/sewing.lua#L6-L27)
- **边界：最后一次仍提交完整增量，实际回补封顶**。顺序是"先 `DoDelta`、再 `Use(1)`"，因此第 5 次也传满 `repair_value` 再耗尽移除；但 `DoDelta` 自身钳在 `[0, maxfuel]`，目标只剩 100 时这次净回补只有 100，不是"满额生效"。[顺序](../../../raw/current/scripts/components/sewing.lua#L10-L16)、[钳制](../../../raw/current/scripts/components/fueled.lua#L305-L308)
- **边界：`onsewn` 里不能假设工具还在**。`Use(1)` 触发耗尽移除后回调才执行；本页的回调只读 `doer`，所以安全，自定义回调若访问 `inst.components` 需自行判有效。[回调时机](../../../raw/current/scripts/components/sewing.lua#L12-L20)
- **边界：扣次不经 `SetConsumption`**。`sewing.lua` 直接调 `finiteuses:Use(1)`，所以 `efficientuser` 的消耗倍率对缝补**不生效**（那是 `OnUsedAsItem` 路径）。[消耗](../../../raw/current/scripts/components/sewing.lua#L12-L16)、[倍率只在 OnUsedAsItem](../../../raw/current/scripts/components/finiteuses.lua#L101-L114)
- **未核验**：骑乘例外分支的实际手感、多人同时缝补同一目标、成就授予的服务端条件未逐条核。

## 验证记录

- 源码审阅：2026-11-16，steam-buildid 26474873。逐行读完 `prefabs/sewingkit.lua`（54 行）、`components/sewing.lua`（29 行）全文；核验 `finiteuses` 的 `Use`／`SetUses`／`OnFinished`／`OnUsedAsItem`、`fueled` 的 `needssewing` 四段生命周期与 `DoDelta` 钳制、`componentactions` 的 `USEITEM` 候选、`ACTIONS.SEW` 的定义／`strfn`／`fn`、SGwilson 与客户端映射、`achievements.lua` 的 `sewing_kit` 成就行、`blueprint.lua` 的注册循环与 `CanBlueprintSpecificRecipe`、`sewing_tape` 对照、四条非配方来源（沉船宝箱／冬宴礼物／花瓶／舞台奖励）、两条配方分类；复核 `chestfunctions.AddChestItems` 的择一／掷概率顺序与 `GetRandomMinMax` 的浮点范围、`charlie_stage` 的猎犬奖励链。
- 名称核验：`chinese_s.po` 的 `NAMES.SEWING_KIT`＝针线包（注意 `msgctxt` 是 `SEWING_KIT`，与注册名一致，**不是**文件名 `sewingkit`）。
- 否定断言范围："不堆叠／不装备"依据是 `fn`（L10-L52）完整读取无 `stackable`／`equippable`；"没有 `SetSinks`"依据是全 `scripts/` 检索 `SetSinks` 未命中 `prefabs/sewingkit.lua`。
- 游戏运行：未运行。未覆盖：缝补动画与音效、骑乘目标、成就面板表现、`sewing_kit_blueprint` 的实际生成与掉落。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件：[[reference/components/sewing]]、[[reference/components/fueled]]、[[reference/components/finiteuses]]、[[reference/components/inventoryitem]]
- 相邻页：[[reference/prefabs/repair-supplies]]（本页是该页"sewing 通道"里针线包的主页面）、[[reference/prefabs/boat-patches]]、[[reference/prefabs/houndstooth]]（犬牙用途）
- 索引：[[index/reference/prefabs/tools-field-index]]、[[index/reference/prefabs/index]]

返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/tools-field-index|装备·工具与野外实用]]、[[index/reference/prefabs/index|Prefab 索引]]。
