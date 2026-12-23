---
title: "仿制遗物族（ruinsrelic_*）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "玩家可在遗迹科学机器制作的仿真遗物家具：6 个 ruinsrelic_* 注册由同一 item(name,…) 工厂生成，2 个 placer；碟子／碗／盘子／花瓶是可摆放装饰，椅子／桌子是带碰撞设施但仅椅子可坐；原版未燃烧且未受外部改动时敲碎每件返 1 个 cutstone，椅子落成推隐士 CHEVO_makechair 事件。"
aliases: ["ruinsrelic", "ruinsrelic_plate", "ruinsrelic_bowl", "ruinsrelic_chipbowl", "ruinsrelic_vase", "ruinsrelic_chair", "ruinsrelic_table", "ruinsrelic_chair_placer", "ruinsrelic_table_placer", "仿制遗物", "仿制遗物碟子", "仿制遗物碗", "仿制遗物盘子", "仿制遗物花瓶", "仿制遗物椅子", "仿制遗物桌子", "replica relic", "ruinsrelic_chair_tesla", "ruinsrelic_chair_toilet"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ruinsrelic.lua", "prefabs/hermitcrab.lua", "prefabs/furniture_chairs.lua", "stategraphs/SGhermitcrab.lua", "recipes.lua", "components/lootdropper.lua", "tuning.lua", "components/inspectable.lua", "stringutil.lua", "entityscript.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 仿制遗物族（ruinsrelic_*）

## 快速判断

- 职责与适用：一组玩家可制作的「仿制／ replica 」遗物家具，用于装饰与坐下。复用点是一个 `item(name, animated, sound, radius, deploy_smart_radius)` 工厂按参数批量产出 6 件，并用 `deploy_smart_radius` 是否为 nil 区分「装饰品」与「可部署设施」两条初始化分支。[工厂 L37-L149](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L37-L149)
- 优先使用：查某件家具的组件／碰撞／摆放方式先定位其 `item(...)` 实参；蓝图配方见 [[reference/prefabs/blueprints]]，本页只写工厂与组装。[返回与注册 L152-L159](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L152-L159)
- 重要副作用：可敲击（HAMMER，工作量 1），敲碎时 `DropLoot` 并移除、生成 `collapse_small`，原版未燃烧且未受外部改动时每件返 1 个 cutstone；放上家具的装饰会被禁用可工作；椅子落成推 `CHEVO_makechair` 供隐士任务消费。[敲击 L45-L51](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L45-L51)、[事件 L63-L66](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L63-L66)
- 修改边界：本文件是「玩家可制作的仿制版」；真正的洞穴遗迹遗物在 `smashables.lua`（源码注释明示），椅形见 [[reference/prefabs/ruins_chair|遗物椅与破损遗物椅]]。`isdecor` 分支决定是否有 `inventoryitem`／`furnituredecor`。[注释 L151](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L151)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ruinsrelic_plate`／`ruinsrelic_bowl`／`ruinsrelic_chipbowl`／`ruinsrelic_vase` | 同一 `item(name, animated, sound, radius, deploy_smart_radius)` 工厂，均不传 `deploy_smart_radius` → `isdecor=true`：Follower＋`MakeInventoryPhysics`＋`MakeInventoryFloatable`、加 `furnituredecor` 标签（pristine），master 挂 inventoryitem／furnituredecor 并接放上／取下回调；`vase`／`bowl` 的 floater 竖直偏移 0.3，`plate`／`chipbowl` 为 0.1（按 name） | 装饰类，可进家具槽、非可敲击设施主体仍挂 workable。[L78-L85](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L78-L85)、[L124-L129](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L124-L129)、[偏移 L69](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L69) |
| `ruinsrelic_chair` | 同工厂，`deploy_smart_radius=1`、`radius=0.25`、`animated=true`、`sound="rock"` → `isdecor=false`：`SetDeploySmartRadius`、障碍物理、`SetFinalOffset(-1)`、加 `structure`／`limited_chair`／`uncomfortable_chair`；master 挂 sittable，若世界有 `ruinsshadelingspawner` 则接 `OnEntityWake`／`OnEntitySleep` 延迟尝试生成 shade；`OnBuilt` 推 `CHEVO_makechair` | 可坐设施；唤醒时经 `TheWorld.components.ruinsshadelingspawner:TrySpawnShadeling` 尝试刷影怪，休眠取消任务。[L95-L101](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L95-L101)、[L131-L139](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L131-L138)、[L8-L27](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L8-L27) |
| `ruinsrelic_table` | 同工厂，`deploy_smart_radius=1.6`、`radius=0.5`、`animated=true`、`sound="rock"` → `isdecor=false`：障碍物理，无椅子的坐下／刷影分支 | 可部署障碍设施，无 `sittable`。[返回 L152-L159](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L152-L159) |
| `ruinsrelic_chair_placer`／`ruinsrelic_table_placer` | `MakePlacer` 预览实体，非成品；对应椅子／桌子的建造预览 | 仅 placer，不是成品注册。[L158-L159](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L158-L159) |

- 实际返回逐字核实：`return item("plate"...), item("bowl"...), item("chipbowl"...), item("vase"...), item("chair"...), item("table"...), MakePlacer(...chair...), MakePlacer(...table...)`；注册名由 `"ruinsrelic_"..name` 拼出（L148），静态索引按字面 `Prefab("...")` 查不到，**不要据索引 no-match 判定不存在**。[L148-L159](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L148-L159)
- 名称：六件分别对应 `STRINGS.NAMES.RUINSRELIC_*`，简中为“仿制遗物碟子（plate）／碗（bowl）／盘子（chipbowl）／花瓶／椅子／桌子”。`inspectable.nameoverride = "relic"` 只是**检查台词键**（inspectable 源码注释明确它是 inspect string name、非对象显示名），让检查文案取 `RELIC` 的描述；物品实显名称仍走实体显示链的各自 `NAMES` 键，标题与译名不随台词覆盖改变。[po L351620-L351647](../../../raw/current/scripts/languages/chinese_s.po#L351620-L351647)、[L115](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L115)、[inspectable 注释 L1-L21](../../../raw/current/scripts/components/inspectable.lua#L1-L21)、[台词取键 L375](../../../raw/current/scripts/stringutil.lua#L375)、[实体显示链 L687-L692](../../../raw/current/scripts/entityscript.lua#L687-L692)

### 仿制遗物椅皮肤

`ruinsrelic_chair_tesla`（超级电容椅）与 `ruinsrelic_chair_toilet`（旧式冲水马桶）都绑定 `ruinsrelic_chair`。两款共用换肤与清理回调，应用各自 build，清肤回到 `ruins_chair` build。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11203-L11221) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1698-L1702) [应用与清理](../../../raw/current/scripts/prefabskin.lua#L1361-L1362) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L410560-L410567)

带面向或独立椅背符号的皮肤回调见 [[reference/prefabs/furniture-chairs#椅凳皮肤|木工椅凳皮肤]]。

## 关键流程：敲击、家具槽与隐士事件

- 敲击链：所有成品挂 `workable`（`ACTIONS.HAMMER`、`SetWorkLeft(1)`、`OnFinish=OnHammered`）；敲碎生成 `collapse_small` 并 `fx:SetMaterial(sound)`、`lootdropper:DropLoot()`、移除自身。本工厂未显式 `SetLoot`，组件默认 `droprecipeloot=true`，`GenerateLoot` 会合并 `AllRecipes[inst.prefab]` 的配方返料。六款配方各用 1 或 2 个 cutstone，且成品无 finiteuses，原版未燃烧时按 `ceil(amount × HAMMER_LOOT_PERCENT)`、系数 0.5，均返 1 个 cutstone。外部改配方、关闭 `droprecipeloot` 或燃烧改写时，应另查对应条件。[组件默认值](../../../raw/current/scripts/components/lootdropper.lua#L1-L19)、[配方合并](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)、[返料计算](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[DropLoot](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)、[系数](../../../raw/current/scripts/tuning.lua#L155-L156)。[L45-L51](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L45-L51)、[L117-L122](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L117-L122)
- 家具槽：装饰类的 `furnituredecor.onputonfurniture`→`workable:SetWorkable(false)`、`ontakeofffurniture`→`SetWorkable(true)`；即放进家具时不可再敲，取下后恢复。[L29-L35](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L29-L35)、[L128-L129](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L128-L129)
- 隐士事件：`ruinsrelic_chair` 建造完成（`OnBuilt`）推世界事件 `CHEVO_makechair`（带 `target` 与 `doer`（值为局部变量 builder））。`hermitcrab.lua` 的消费点**不推进任务**：先按 `target` 与 `CHEVO_marker` 的距离（`ISLAND_RADIUS`=35）过门禁，再用 `data.doer` 判断建造者是否已会 `carpentry_station`（`doer` 为 nil 时按"已会"处理，不发蓝图）。只有目标是 `uncomfortable_chair`（本页椅子正是）且建造者不会木工时才会补蓝图，且补之前先查她周围 `ISLAND_RADIUS` 内有没有现成的木工蓝图：地面或 limbo 里已有就不生成、台词只说"已有"；她背包里有一份时只把它记进 `entitytracker("commentitemtotoss")` 备丢、不另生成（`blueprint_given` 仍为真，台词走"已给你蓝图"；`commentitemtotoss` 已有记录时也不再生成）；一件都没有才 `SpawnPrefab("carpentry_station_blueprint")` 并塞进她背包。最后写 `comment_data` 台词，全程没有 `CompleteTask`。`TASKS.MAKE_CHAIR` 的完成点是 `onsatinchair`（隐士自己坐下时由 `SGhermitcrab` 推出；玩家坐上去不推）。同事件也由 `furniture_chairs.lua` 推出，消费方不区分来源。[L63-L66](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L63-L66)、[消费 L1200-L1268](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200-L1268)、[任务完成 L2066-L2068](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2066-L2068)、[推事件 L4424](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4424)、[furniture_chairs L52](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L52)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：workable` | HAMMER、工作量 1，原版未燃烧且未受外部改动时敲碎返 1 个 cutstone 并移除；`SetWorkable` 被家具槽切换 | 全成品 master 段；装饰类放上家具时禁用 | [L117-L120](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L117-L120) |
| `组件：furnituredecor` | 装饰类随家具槽放上／取下切换可工作性 | 仅 `isdecor` 分支 | [L127-L129](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L127-L129) |
| `组件：sittable` | 仅椅子可坐 | master 段，`name=="chair"` | [L131-L132](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L131-L132) |
| `API／数据：ruinsshadelingspawner` | 椅子唤醒时尝试生成影怪，休眠取消 | 世界组件存在才挂回调 | [L134-L137](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L134-L137) |
| `事件：CHEVO_makechair` | 椅子落成推出，隐士消费 | 世界事件 | [L65](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L65)、[hermitcrab L1200](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200) |
| `Prefab：collapse_small` | 敲碎时的碎石 FX，`SetMaterial(sound)` | 依赖声明，不掉落为物品 | [L46-L48](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L46-L48) |
| `配方：ruinsrelic_*` | 6 件均由 cutstone（1 或 2）制作，`TECH.LOST`；椅子／桌子配方各带 placer，但只有椅子显式 `min_spacing=2`（桌子无此字段）；工厂侧两款成品的 `deploy_smart_radius` 分别为椅子 1、桌子 1.6，与配方的 `min_spacing` 是不同量 | 蓝图制作 | [recipes L737-L742](../../../raw/current/scripts/recipes.lua#L737-L742)、[工厂实参 L156-L157](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L156-L157) |

## 常见陷阱与限制

- **仿制品 ≠ 洞穴遗物**：本文件只产玩家制作版；洞穴里可敲的真遗物在 `smashables.lua`，两者的生成来源与掉落不同。[注释 L151](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L151)
- **静态索引查不到注册名**：注册名由拼接产生，`source_index prefab ruinsrelic` 返回 no-match 属预期；判定存在须回读 `item(...)` 调用与 `return Prefab("ruinsrelic_"..name...)`。[L148-L159](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L148-L159)
- **作祟不推进工作**：本族用 `MakeHauntableWork`，回调返回 false，既不消耗工作量也不弹飞。[L143](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L143)、[空回调与挂载](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108)
- **装饰与设施分界**：只有传了 `deploy_smart_radius` 的椅子／桌子走障碍物理与 `onbuilt`；盘／碗／碟／花瓶是带 `inventoryitem` 的装饰，别按设施预期它们有碰撞或落成事件。[L78-L93](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L78-L93)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本族实际使用 MakeHauntableWork，空回调返回假，不推进工作或抛飞。仅静态核对，未实机测试。
- 页头 `dst_build` 记整页核验基线 Steam build 26474873。2026-11-29 在 Steam build 26797476 定向核对仿制遗物椅的 2 个皮肤注册、宿主、简中键和外观回调。

- 源码审阅：2026-11-17，build 26474873；核实 6 注册＋2 placer 由拼接工厂产出、装饰／设施两分支（仅椅子可坐并推隐士事件）、敲击与家具槽切换、默认 droprecipeloot 与配方返料（原版未燃烧时每件 1 个 cutstone）、6 条 cutstone 配方（仅椅子显式 min_spacing）与两款 smart radius、6 个简中名、`nameoverride` 的检查台词键语义。 2026-11-21，Steam build `26474873`。复核仿制遗物与洞穴原生遗物椅的工厂区分及椅形入口。
- 未覆盖项：未运行游戏；`ruinsshadelingspawner:TrySpawnShadeling` 的生成条件与 `smashables.lua` 真遗物未展开；`collapse_small` 碎石 FX 外观与外部改动后的掉落结果未核验。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
