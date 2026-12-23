---
title: "沐浴球（bathbomb）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "prefabs/bathbomb.lua 单注册的温泉浴弹：月亮树花＋硝石合成的可堆叠耗材，玩法出口有二——对可浴弹（bathbombable）的温泉出 BATHBOMB 投弹后消耗自身，月岛温泉最终状态按投弹时月相分支（非满月进入 bombed 态发光发热 90 热源、后续满月玻璃化清空状态且热归 0；满月投弹直接玻璃化），隐居者温泉激活水源＋1 天 bathbombed 计时供 Pearl 泡澡（计时到期后复位到 OnFinishFill 才完成）；或作 MED_FUEL（45 秒基础当量）的 BURNABLE 燃料被接收端收走。本 build 已整体移除 perishable，不腐坏。"
aliases: ["bathbomb", "沐浴球", "浴球", "浴弹", "Bath Bomb"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bathbomb.lua", "components/bathbomb.lua", "components/bathbombable.lua", "components/fuel.lua", "components/fueled.lua", "prefabs/hotspring.lua", "prefabs/hermithotspring.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "widgets/itemtile.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "map/static_layouts/bathbombedhotspring.lua", "map/layouts.lua", "map/tasksets/forest.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 沐浴球（bathbomb）

## 快速判断

- 职责与适用：`prefabs/bathbomb.lua` 注册 1 个可拾取耗材 `bathbomb`（[fn L16-L67](../../../raw/current/scripts/prefabs/bathbomb.lua#L16-L67)）。玩法出口有二：①**投泉**——对带 `bathbombable` 组件的温泉出 BATHBOMB 动作（月岛 `hotspring` 与隐居者 `hermithotspring`），效果由温泉侧回调实现；②**添燃料**——`fuel` 组件默认 `BURNABLE` 类型镜像 `BURNABLE_fuel` 标签（[fuel.lua L1-L19](../../../raw/current/scripts/components/fuel.lua#L1-L19)），对带 `BURNABLE_fueled` 标签的接收端出 ADDFUEL（湿了为 ADDWETFUEL）（[componentactions.lua L1310-L1328](../../../raw/current/scripts/componentactions.lua#L1310-L1328)），`TakeFuelItem` 结算 `fuelvalue` 后移除物品（[fueled.lua L205-L228](../../../raw/current/scripts/components/fueled.lua#L205-L228)）。
- 优先使用：给自定义物品加"可投浴弹"能力直接挂 `bathbomb` 组件（典型接入）；查温泉被浴弹后的状态变化读本页"投弹结算与温泉侧效果"。
- 重要副作用：投弹在组件侧先置 `is_bathbombed=true`、再置 `can_be_bathbombed=false`、然后才回调宿主（[bathbombable.lua L30-L35](../../../raw/current/scripts/components/bathbombable.lua#L30-L35)），动作 fn 最后销毁浴弹（[actions.lua L4826-L4833](../../../raw/current/scripts/actions.lua#L4826-L4833)）；月岛温泉**非满月**投弹后成为 90 单位热源（[hotspring.lua L234-L243](../../../raw/current/scripts/prefabs/hotspring.lua#L234-L243)），**满月**投弹直接玻璃化并清空两个标志、`GetHeat()` 归 0（[hotspring.lua L204-L275](../../../raw/current/scripts/prefabs/hotspring.lua#L204-L275)），隐居者温泉开启水源＋启动 1 天计时供 Pearl 泡澡（[hermithotspring.lua L479-L491](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L491)）；当燃料被收走时按 `MED_FUEL`（45 秒基础当量）给接收端加燃料并消耗自身（[fuel.lua L1-L19](../../../raw/current/scripts/components/fuel.lua#L1-L19)、[tuning.lua L1683-L1687](../../../raw/current/scripts/tuning.lua#L1683-L1687)）。
- 修改边界：浴弹本体无 SG／Replica，纯服务端组件；温泉侧的玻璃化／补水／Pearl 好感结算归温泉与 Pearl 的机制，本页只列入口。未覆盖：温泉存档细节全链、SOAKIN 后的 Pearl 好感数值。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bathbomb`（沐浴球） | `bathbomb()`：网络段（bank/build `bath_bomb`、`show_spoilage` 标签、浮水 small）→ `SetPristine` → master 段（小燃烧 `MED_BURNTIME`＋传播、inspectable、inventoryitem、stackable MEDITEM 20、tradable、fuel `MED_FUEL`、bathbomb 组件、hauntable） | `show_spoilage` 在 pristine 段（[L29](../../../raw/current/scripts/prefabs/bathbomb.lua#L29)）但本 build 无 perishable（见陷阱）；组件接线 [L39-L64](../../../raw/current/scripts/prefabs/bathbomb.lua#L39-L64)；堆叠与燃料取 [tuning.lua L82](../../../raw/current/scripts/tuning.lua#L82)、[L1685](../../../raw/current/scripts/tuning.lua#L1685)、[L1692](../../../raw/current/scripts/tuning.lua#L1692) |

## 本 build 无 perishable（线索回源结论）

派发线索提到的"perishable 疑似残留"回源核实为**整体移除**，两处调用点都是块注释：

1. [bathbomb.lua L12-L14](../../../raw/current/scripts/prefabs/bathbomb.lua#L12-L14)：`OnPutInInventory` 函数（内含 `StartPerishing`）整体包在 Lua 块注释中，其挂接调用 [L45](../../../raw/current/scripts/prefabs/bathbomb.lua#L45) 也被注释；
2. [bathbomb.lua L55-L60](../../../raw/current/scripts/prefabs/bathbomb.lua#L55-L60)：`AddComponent("perishable")`＋`SetPerishTime(PERISH_FAST)`＋`StartPerishing`＋`onperishreplacement` 整段包在 Lua 块注释中，L56 有 `@V2C 12/25/2025: removed perishable` 备注；
3. 佐证：`prefabs` 数组（[L7-L10](../../../raw/current/scripts/prefabs/bathbomb.lua#L7-L10)）与返回值尾部的 `--, prefabs`（[L69](../../../raw/current/scripts/prefabs/bathbomb.lua#L69)）同步被注释，本实体不依赖 `spoiled_food`。

结论：本 build 浴球**不腐坏、不变质食物、无新鲜度**；残留的 `show_spoilage` 标签当前无实际效果——物品栏条目（`itemtile` 是物品栏 UI，非图鉴）的新鲜度显示要求物品同时带 `fresh`/`stale`/`spoiled` 标签（由 perishable 维护），浴球没有（[itemtile.lua L731-L747](../../../raw/current/scripts/widgets/itemtile.lua#L731-L747)）。

## 投弹结算与温泉侧效果

- **候选动作**：物品带 `bathbomb` 标签（bathbomb 组件挂载，[components/bathbomb.lua L4-L8](../../../raw/current/scripts/components/bathbomb.lua#L4-L8)）且目标带 `bathbombable` 标签（bathbombable 组件按 `can_be_bathbombed` 同步，[components/bathbombable.lua L2-L8](../../../raw/current/scripts/components/bathbombable.lua#L2-L8)）→ BATHBOMB（[componentactions.lua L1061-L1065](../../../raw/current/scripts/componentactions.lua#L1061-L1065)）。
- **结算**：`can_be_bathbombed` 才执行；组件侧先置 `is_bathbombed=true`、再置 `can_be_bathbombed=false`、然后回调宿主 `onbathbombedfn`（[bathbombable.lua L30-L37](../../../raw/current/scripts/components/bathbombable.lua#L30-L37)），动作 fn 随后才把浴弹从背包移除销毁（[actions.lua L4826-L4833](../../../raw/current/scripts/actions.lua#L4826-L4833)）。
- **月岛 `hotspring` 按投弹时月相分两例**：满月投弹走 `TurnToGlassed`——玻璃化同时 `DisableBathBombing` 把 `is_bathbombed`／`can_be_bathbombed` **都清 false**（[bathbombable.lua L39-L42](../../../raw/current/scripts/components/bathbombable.lua#L39-L42)、[hotspring.lua L204-L224](../../../raw/current/scripts/prefabs/hotspring.lua#L204-L224)），`GetHeat()` 落到两态皆否的分支返回 **0**（[hotspring.lua L234-L243](../../../raw/current/scripts/prefabs/hotspring.lua#L234-L243)）；非满月投弹则点灯＋开启洗浴池＋发光动画＋音效，bombed 态输出 `HOTSPRING_HEAT.ACTIVE`＝90（未投弹而有水为 PASSIVE 45，[hotspring.lua L258-L275](../../../raw/current/scripts/prefabs/hotspring.lua#L258-L275)、[tuning.lua L3810-L3814](../../../raw/current/scripts/tuning.lua#L3810-L3814)）——非满月 bombed 的泉在**后续满月**且未玻璃化时也会 `TurnToGlassed` 清状态（[hotspring.lua L248-L252](../../../raw/current/scripts/prefabs/hotspring.lua#L248-L252)）；状态经 OnSave/OnLoad 持久化（[hotspring.lua L300-L308](../../../raw/current/scripts/prefabs/hotspring.lua#L300-L308)）。
- **隐居者 `hermithotspring`**（Pearl 家）：激活水源、开池、启动 `bathbombed` 计时一整天（`HERMITHOTSPRING_BATHBOMB_DURATION`＝`total_day_time`，[hermithotspring.lua L479-L491](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L491)、[tuning.lua L9267](../../../raw/current/scripts/tuning.lua#L9267)）。
- **Pearl 反应**（宿主条件齐备才有候选）：`DoSoakin` 先要求自身未在泡澡（无 `soakin` 状态标签）且无 `soaked_in_hotspring` 冷却计时，再在 20 距离内找带 `hermithotspring` 标签、不带 `bathbombable` 标签（即已投弹）且有 `bathingpool` 组件的泉——本泉的 `bathingpool` 由投弹激活水源时挂上（[hermithotspring.lua L479-L491](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L491)、[L390-L399](../../../raw/current/scripts/prefabs/hermithotspring.lua#L390-L399)）；泉带 timer 组件时要求 `bathbombed` 余量 ≥30 秒（`HERMITCRAB_HOTSPRING_SOAK_TIME`），余量为 nil（缺计时）即放弃——复位到 `OnFinishFill` 才完成，不要把缺计时读成已完成复位（[hermitcrabbrain.lua L492-L505](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L492-L505)、[tuning.lua L9275](../../../raw/current/scripts/tuning.lua#L9275)、[hermithotspring.lua L429-L477](../../../raw/current/scripts/prefabs/hermithotspring.lua#L429-L477)）。`DoSoakin` 还只是 Brain 优先级表里的一个 `DoAction` 节点：外层要求非 alert／非钓鱼／非 busy／无寻路目标，且排在收获肉／浆果、坐椅、钓鱼、扔瓶之后（[hermitcrabbrain.lua L733-L747](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L733-L747)）；动作经 SGhermitcrab 转 `soakin_pre`（[SGhermitcrab.lua L334](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L334)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：bathbomb | 纯标签载体（挂／摘 `bathbomb` 标签），无字段无回调 | 服务端 | [[reference/components/bathbomb]]；[components/bathbomb.lua L1-L8](../../../raw/current/scripts/components/bathbomb.lua#L1-L8) |
| 组件：stackable／fuel／burnable 等 | 20 堆叠、`MED_FUEL` 燃料（45 秒基础当量；`BURNABLE_fuel` 标签镜像，接收端 `TakeFuelItem` 结算后消耗）、`MED_BURNTIME` 燃烧、tradable | 服务端 master 段；燃料路径见"快速判断" | [bathbomb.lua L39-L53](../../../raw/current/scripts/prefabs/bathbomb.lua#L39-L53)、[fuel.lua L1-L19](../../../raw/current/scripts/components/fuel.lua#L1-L19)、[fueled.lua L205-L228](../../../raw/current/scripts/components/fueled.lua#L205-L228) |
| 组件：bathbombable（目标侧） | `can_be_bathbombed` 镜像标签；`OnBathBombed` 记状态并回调宿主 | 温泉实体；`Reset`／`DisableBathBombing` 由温泉补水／玻璃化流程调用 | [[reference/components/bathbombable]]；[bathbombable.lua L39-L46](../../../raw/current/scripts/components/bathbombable.lua#L39-L46) |
| 关联 Prefab：`hotspring` | 月岛温泉：bombed 发光发热、满月玻璃化 | [[reference/prefabs/hot-spring#投球泡澡与供热|月岛温泉的宿主状态]] | [hotspring.lua L145-L226](../../../raw/current/scripts/prefabs/hotspring.lua#L145-L226)（Refill／TurnToGlassed／RemoveGlass） |
| 关联 Prefab：`hermithotspring` | 隐居者温泉：激活水源＋计时态 | [[reference/prefabs/hermithotspring#沐浴球与入池结果|珍珠的温泉]] | [hermithotspring.lua L390](../../../raw/current/scripts/prefabs/hermithotspring.lua#L390)（EnableBathingPool）、[L479-L491](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L491) |
| Brain：Pearl `DoSoakin` | bombed 泉的泡澡触发 | 需 bathingpool＋无 `soaked_in_hotspring` 冷却＋（泉有 timer 时）余量 ≥30 秒，且为行为树选中的行为 | [hermitcrabbrain.lua L492-L505](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L492-L505)、[L733-L747](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L733-L747) |
| 资源 | `bath_bomb.zip`＋`INV_IMAGE bathbomb` | assets 声明与 bank/build 一致 | [bathbomb.lua L1-L5](../../../raw/current/scripts/prefabs/bathbomb.lua#L1-L5) |

## 典型接入

### 让自定义物品可作浴弹

- 前提与选择：目标侧已有 `bathbombable` 宿主（或自建）时，物品挂 `bathbomb` 组件即可被原版动作识别，无需写动作代码。
- 生效与撤销：标签随组件增删自动同步（[components/bathbomb.lua L4-L9](../../../raw/current/scripts/components/bathbomb.lua#L4-L9)）；投弹消耗由原版 BATHBOMB 结算负责。

```lua
-- 自定义物品 fn() 的 master 段
inst:AddComponent("bathbomb")

-- 目标侧（如自定义"可浴弹的池子"）在 master 段：
inst:AddComponent("bathbombable")
inst.components.bathbombable:SetOnBathBombedFn(function(inst, item, doer)
    -- item 此时仍在持有者背包中，回调返回后动作才将其移除并销毁
    inst.is_bathbombed = true
end)
```

- 调整与验证：`can_be_bathbombed` 默认 true（[bathbombable.lua L10-L15](../../../raw/current/scripts/components/bathbombable.lua#L10-L15)），想阶段性开门禁用 `DisableBathBombing`／`Reset`；投弹物品的销毁在动作 fn 内完成，`OnBathBombedFn` 里不要再移除 invobject。

## 获得路径

- **合成**：月亮树花×1＋硝石×1，`TECH.CELESTIAL_ONE`（天体祭坛一级），`nounlock`（[recipes.lua L835](../../../raw/current/scripts/recipes.lua#L835)）。原料见 [[reference/prefabs/moontree-blossom]]。
- 无掉落与 `SpawnPrefab` 生成点；入口有二：**配方**（上式），及**月岛浴场静态布局**在世界生成直接放置——`BathbombedHotspring` 布局含 `type="bathbomb"` 实体与已投弹温泉（[bathbombedhotspring.lua L89-L99](../../../raw/current/scripts/map/static_layouts/bathbombedhotspring.lua#L89-L99)，随布局携带的 `data.perishable.paused` 属性在本 build 无生效对象：bathbomb 不挂 perishable），经 [layouts.lua L1048](../../../raw/current/scripts/map/layouts.lua#L1048) 注册；放置数量来自森林任务集的布景配置 `count = 1`、挂在 `MoonIsland_Baths` 任务（[forest.lua L58](../../../raw/current/scripts/map/tasksets/forest.lua#L58)）——这是该任务集的配置值，不推广到所有世界设置。

## 常见陷阱与限制

- **误区：浴球会腐坏成变质食物。** 本 build 已整体移除 perishable（证据见上节），这是 2025-12-25 的改动；照旧版 wiki 描述"像花瓣一样腐坏"在本 build 不成立。
- **边界：月岛温泉的 bombed 态终局是玻璃化清空，不是复位可用。** `is_bathbombed` 无计时：存档记 `isbathbombed`，读档重走 `bathbombable:OnBathBombed()`——读档当时逢满月会直接 `TurnToGlassed` 玻璃化（[hotspring.lua L312-L324](../../../raw/current/scripts/prefabs/hotspring.lua#L312-L324)）；逢满月（含投弹当刻满月）`TurnToGlassed` 会 `DisableBathBombing` 清掉 `is_bathbombed`／`can_be_bathbombed` 两个标志——玻璃泉 `GetHeat()` 返回 0、也不能再被投弹，要走补水流程 `Reset` 才回到未投弹态（[hotspring.lua L204-L275](../../../raw/current/scripts/prefabs/hotspring.lua#L204-L275)）。隐居者温泉 `bathbombed` 计时结束调 `MakeFilled`：清醒且 bombed 时先播 `glow_pst` 退光、20 帧后 `OnFinishFill` 才 `Reset` 并 `EnableBathingPool(inst, false)` 关池（POPULATING／沉睡等分支另有即时／延迟路径，[hermithotspring.lua L429-L477](../../../raw/current/scripts/prefabs/hermithotspring.lua#L429-L477)）——两类泉不要套同一套预期。
- **边界：show_spoilage 是残留标签。** 带 tag 但无 perishable 时物品栏新鲜度条不显示（[itemtile.lua L731-L747](../../../raw/current/scripts/widgets/itemtile.lua#L731-L747)），模组仿制时不必携带该标签。

## 验证记录

- 2026-11-21，Steam build 26474873。核对月岛温泉投球、入池和供热的宿主导航。

- 源码审阅：2026-11-10，steam-buildid:26474873。`prefabs/bathbomb.lua` 全文（含三处块注释与 removed perishable 备注）；`components/bathbomb.lua`／`bathbombable.lua` 全文；BATHBOMB 动作定义与 componentactions 候选；hotspring／hermithotspring 的 OnBathBombed／GetHeat／OnSave 段与 Refill／TurnToGlassed 入口；Pearl brain 的 DoSoakin 与 SOAKIN 的 SG 接线；itemtile 的 show_spoilage 消费条件；tuning 热度／时长／堆叠／燃料值；配方；世界生成侧三文件（BathbombedHotspring 静态布局、layouts 注册、forest taskset 挂载）；`chinese_s.po` `NAMES.BATHBOMB` 实显（沐浴球）。
- 源码复核（2026-11-14）：玩法出口改双通道——补燃料路径（fuel 组件 BURNABLE 标签镜像、ADDFUEL／ADDWETFUEL 候选、TakeFuelItem 后消耗，补核 fuel.lua／fueled.lua）；投弹写清组件先置两标志再回调、动作最后销毁的顺序；月岛温泉分满月（TurnToGlassed 清两标志、GetHeat 0）／非满月（90）两例并补后续满月玻璃化；Pearl 入口补 bathingpool、无冷却、余量 ≥30 秒与上层 Brain 门禁；静态布局放置量改写为森林任务集配置 1 处；"图鉴条"改"物品栏新鲜度显示"。修订后机械校验随本批收口运行。
- 外部复检二轮修订：2026-11-14（同报告「第一轮外部定向复验」R10 残差）：摘要总括改为最终状态按投弹时月相分支；补读档重走 `OnBathBombed`、当前满月直接玻璃化（hotspring L312-L324）；隐居者泉复位链补 `MakeFilled` 的退光＋20 帧 `OnFinishFill` 才 Reset／关池（hermithotspring L429-L477）；Pearl 条改「缺计时即放弃」不再等同已完成复位。
- 未覆盖：温泉玻璃化与补水的完整状态机、Pearl 泡澡的好感结算、浴弹皮肤数据。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
