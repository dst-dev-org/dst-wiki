---
title: "月光玻璃锯片（carpentry_blade_moonglass）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "carpentry_blades.lua 的 MakeBlade 工厂产物：由 material 拼出注册名与 build_override 的锯片，只能作为锯马（carpentry_station）的刀片装配件，交入后把制作站科技树从 CARPENTRY 2 级换成 3 级并覆写动画 build；不堆叠、不可装备、落水即沉。"
aliases: ["carpentry_blade_moonglass", "carpentry_blades", "月光玻璃锯片", "Moon Glass Saw Blade", "锯片", "锯马刀片", "木工台刀片"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carpentry_blades.lua", "prefabs/carpentry_station.lua", "techtree.lua", "mods.lua", "mainfunctions.lua", "components/inventoryitem.lua", "components/inventoryitemholder.lua", "components/inventoryitem_replica.lua", "components/prototyper.lua", "components/workable.lua", "componentactions.lua", "standardcomponents.lua", "recipes.lua", "recipes_filter.lua", "tuning.lua", "constants.lua", "prefablist.lua", "scrapbook_prefabs.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 月光玻璃锯片（carpentry_blade_moonglass）

## 快速判断

- 职责与适用：`carpentry_blades.lua` 用 `MakeBlade(material, tech_level)` 注册"木工台刀片"这一类物品；本版只调用一次，产出 `carpentry_blade_moonglass`（月光玻璃锯片）。它不自己干活——交进锯马后由锯马读取物品上的两个字段换科技树与外观。想借鉴"配件物品携带装配数据、宿主自己消费"的写法时读这里。[工厂](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L5-L57)、[唯一调用](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L59)
- 优先使用：改装配效果读[注册与构造](#注册与构造)与 `carpentry_station` 的 `OnBladeGiven`／`OnBladeTaken`；加同族材质刀片按[典型接入](#典型接入)写自有工厂并配套 `TUNING.PROTOTYPER_TREES` 键（原工厂首行有 `assert`）；不要指望在物品侧写"更换制作站科技"。
- 重要副作用：交入时把 `prototyper.trees` 整体替换成 `TUNING.PROTOTYPER_TREES.CARPENTRY_STATION_STONE`（`CARPENTRY = 3`）并 `AnimState:AddOverrideBuild`；取回时若 `prototyper` 仍在就换回 `CARPENTRY_STATION`（2 级）并清除覆写 build。物品自身除这两个字段外没有任何行为。拒收退件同样走 `OnBladeTaken`；`prototyper` 仍在时才会把科技树写回默认 2 级，若 `prototyper` 本身就是缺失项则写不回，只按物品字段清 `build_override`。[交入](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L126)、[取回](../../../raw/current/scripts/prefabs/carpentry_station.lua#L128-L136)、[退件](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L210)
- 修改边界：只核验到"交入／取回"的字段消费与配方入口；锯马整体行为归未来的 `carpentry_station` 页，本页不展开其燃烧、锤拆与图鉴面板。[宿主](../../../raw/current/scripts/prefabs/carpentry_station.lua#L140-L213)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carpentry_blade_moonglass` | `MakeBlade("moonglass", "CARPENTRY_STATION_STONE")`：注册名 `"carpentry_blade_"..material`、`build_override = "carpentry_station_"..material.."_build"`、资产 `anim/carpentry_blade_moonglass.zip`＋`anim/carpentry_station_moonglass_build.zip`（注册名与 `BANK_NAME` 相同时不重复加第三份）。工厂首行 `assert(TUNING.PROTOTYPER_TREES[tech_level] ~= nil)` | 唯一实例；`BANK_NAME = "carpentry_blade_moonglass"` 是**硬编码常量**，所有材质共用同一 bank，只有 build 按材质拼名。[命名](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L3-L18)、[断言](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L6) |
| 共同初始化 | 实体基础＋`MakeInventoryPhysics` → `SetBank(BANK_NAME)`／`SetBuild(name)`／`PlayAnimation("idle")` → 标签 `carpentry_blade` → `SetPristine` 端分界 → 主模拟：`scrapbook_adddeps = { "carpentry_station" }`、`blade_tech_tree = TUNING.PROTOTYPER_TREES[tech_level]`、`build_override`、`inspectable`、`inventoryitem:SetSinks(true)`、`MakeHauntableLaunch` | 客户端只到 `SetPristine`；`blade_tech_tree` 与 `build_override` 是**主模拟字段**，由锯马在同一端读取。[BladeFn](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L20-L54)、[端分界](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L35-L39) |

名称与文案核验（简中 `.po` 的 `msgctxt`）：`STRINGS.NAMES.CARPENTRY_BLADE_MOONGLASS`＝月光玻璃锯片（Moon Glass Saw Blade）；配方描述 `RECIPE_DESC.CARPENTRY_BLADE_MOONGLASS`＝当普通刀片无法切割时使用。；检视语 `DESCRIBE.CARPENTRY_BLADE_MOONGLASS`＝就像我的头脑一样，剃刀般锋利！；图鉴特殊说明 `SCRAPBOOK.SPECIALINFO.CARPENTRY_BLADE_MOONGLASS`＝可以装备在锯马上，用来建造新的东西。[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L343359-L343362)、[RECIPE_DESC](../../../raw/current/scripts/languages/chinese_s.po#L359120-L359122)、[DESCRIBE](../../../raw/current/scripts/languages/chinese_s.po#L10629-L10632)、[SCRAPBOOK.SPECIALINFO](../../../raw/current/scripts/languages/chinese_s.po#L364215-L364217)

文件名与注册名不一致：文件 `prefabs/carpentry_blades.lua`（复数）只注册 `carpentry_blade_moonglass`，源码行尾自带一行注释 `-- For searching: "carpentry_blade_moonglass"` 就是为检索留的。[注册行](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L59)

获取途径：`Recipe2("carpentry_blade_moonglass")`＝月光玻璃 6 ＋月蛾 1，`TECH.CELESTIAL_THREE`，带 `nounlock = true`。`nounlock` 的两个实际效果：①不生成蓝图（`blueprint.lua` 的 `CanBlueprintSpecificRecipe` 直接排除 nounlock）；②制作站不会把它写进“已解锁配方”（`Builder:UnlockRecipe` 跳过 nounlock，因而也没有解锁的理智奖励）。配方列在 `CRAFTING_STATION` 制作分类的 `----MOON_ALTAR-----` 注释段里，能造出来靠的是站在提供 `CELESTIAL = 3` 的制作站旁（`MOON_ALTAR_FULL` 与 `MOONORB_UPGRADED` 两棵科技树都是 3 级）。[配方](../../../raw/current/scripts/recipes.lua#L841)、[分类](../../../raw/current/scripts/recipes_filter.lua#L437-L441)、[蓝图排除](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L66)、[解锁跳过](../../../raw/current/scripts/components/builder.lua#L463-L473)、[科技树](../../../raw/current/scripts/tuning.lua#L1298-L1308)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：inventoryitem | 物品可入栏；`SetSinks(true)` 让它在落地且脚下不可通行（水面／虚空）时下沉 | 主模拟设置；`sinks` 默认 `false` | [[reference/components/inventoryitem#关键接口]]；[接线](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L48-L49)、[默认值](../../../raw/current/scripts/components/inventoryitem.lua#L75)、[`SetSinks`](../../../raw/current/scripts/components/inventoryitem.lua#L310-L317) |
| 组件：inspectable | 主模拟挂载；检视名走 `NAMES` 键，图鉴说明走 `SCRAPBOOK.SPECIALINFO` | 主模拟 | [[reference/components/inspectable#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L46) |
| 宿主：carpentry_station（锯马） | `inventoryitemholder:SetAllowedTags({ "carpentry_blade" })` 只按标签收件（另要求物品有 `inventoryitem`、持有器可收）；`OnBladeGiven` 读 `item.blade_tech_tree` 与 `item.build_override`，任一为 nil 就 `TakeItem` 退还——这会触发已接线的 `OnBladeTaken`；`prototyper` 仍在时把 `prototyper.trees` 写回默认 `CARPENTRY_STATION`，`prototyper` 为 nil 时只能按字段清 `build_override` | 主模拟；两个字段由物品侧写入 | [过滤与回调](../../../raw/current/scripts/prefabs/carpentry_station.lua#L193-L196)、[交入](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L126)、[退件回调](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L210) |
| 数据：`TUNING.PROTOTYPER_TREES.CARPENTRY_STATION_STONE` | `TechTree.Create({ CARPENTRY = 3 })`；与 `CARPENTRY_STATION`（`CARPENTRY = 2`）成对，交入／取回在两个键之间切换 | 常量表；改档位即改装配效果 | [树定义](../../../raw/current/scripts/tuning.lua#L1466-L1472) |
| 动作／交互：GIVE 到 `inventoryitemholder_give` | 锯马没装刀片时 `inventoryitemholder` 自动加 `inventoryitemholder_give` 标签，组件动作据此给 GIVE 候选；装好后加 `inventoryitemholder_take` 改出取回动作 | 服务端标签镜像 | [[reference/components/inventoryitemholder#关键接口]]；[标签](../../../raw/current/scripts/components/inventoryitemholder.lua#L1-L18)、[候选](../../../raw/current/scripts/componentactions.lua#L1452) |
| 关系：`scrapbook_adddeps = { "carpentry_station" }` | 图鉴里把锯马列为相关依赖；由调试/图鉴生成端读 `t.scrapbook_adddeps` 并入 deps | 仅图鉴展示，不生成实体 | [声明](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L1)、[消费](../../../raw/current/scripts/debugcommands.lua#L3550-L3558) |
| 关联 Prefab：`carpentry_station` | 宿主；`Prefab(...,prefabs)` 的依赖数组在本文件未给，锯马注册在自己的文件里 | 依赖声明不等于生成 | [锯马注册](../../../raw/current/scripts/prefabs/carpentry_station.lua#L212-L213) |
| 数据：图鉴条目 | `scrapbook_prefabs` 与 `scrapbookdata` 都有 `carpentry_blade_moonglass` 条目（`type="item"`、`deps` 含锯马／月蛾／月玻璃） | 生成期静态数据 | [白名单](../../../raw/current/scripts/scrapbook_prefabs.lua#L1778)、[数据行](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L263) |
| 资源：`anim/carpentry_blade_moonglass.zip`、`anim/carpentry_station_moonglass_build.zip` | 前者是物品本体（bank 名同），后者是锯马装上后覆写的动画 build | 声明即使用；`AddOverrideBuild` 在宿主端 | [assets](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L11-L18)、[覆写](../../../raw/current/scripts/prefabs/carpentry_station.lua#L125) |

## 典型接入

### 加一枚"另一种材质"的锯片（自有工厂与注册）

- 前提与选择：`MakeBlade` 是 `carpentry_blades.lua` 的**文件局部函数**，`TechTree` 也不是游戏全局——`techtree.lua` 返回模块表，`tuning.lua` 用 `require("techtree")` 取本地引用。模组既不能 `return MakeBlade(...)`，也不能 `GLOBAL.TechTree.Create(...)`；要在自己的 Prefab 文件里显式 `require("techtree")` 并写一份同形工厂，再把文件名登进 `modmain.lua` 的 `PrefabFiles`。[模块](../../../raw/current/scripts/techtree.lua#L1)、[消费](../../../raw/current/scripts/tuning.lua#L1)、[原工厂](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L5-L59)
- 自有工厂要满足的接线：实体带 `carpentry_blade` 标签（锯马 `SetAllowedTags` 的唯一识别条件，不看物品名）；主模拟写 `blade_tech_tree`（完整科技树**表**，不是键名）与 `build_override`（`carpentry_station_<material>_build`）；文件返回 `Prefab(...)`，否则 `LoadPrefabFile` 不登记任何东西。[交入读取](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L126)、[收集](../../../raw/current/scripts/mods.lua#L646-L661)、[执行](../../../raw/current/scripts/mainfunctions.lua#L171-L203)

```lua
-- mod 文件 scripts/prefabs/mymat_blade.lua；modmain.lua 里写 PrefabFiles = { "mymat_blade" }
local TechTree = require("techtree")
local BANK, MATERIAL = "carpentry_blade_moonglass", "mymat"
local NAME, BUILD = "carpentry_blade_" .. MATERIAL, "carpentry_station_" .. MATERIAL .. "_build"
TUNING.PROTOTYPER_TREES.CARPENTRY_STATION_MYMAT = TechTree.Create({ CARPENTRY = 3 })
local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank(BANK)
    inst.AnimState:SetBuild(NAME)
    inst.AnimState:PlayAnimation("idle")
    inst:AddTag("carpentry_blade")
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end
    inst.blade_tech_tree = TUNING.PROTOTYPER_TREES.CARPENTRY_STATION_MYMAT
    inst.build_override = BUILD
    inst:AddComponent("inspectable")
    inst:AddComponent("inventoryitem")
    inst.components.inventoryitem:SetSinks(true)
    MakeHauntableLaunch(inst)
    return inst
end
return Prefab(NAME, fn, {
    Asset("ANIM", "anim/" .. BANK .. ".zip"),
    Asset("ANIM", "anim/" .. BUILD .. ".zip"),
    Asset("ANIM", "anim/" .. NAME .. ".zip"),
})
```

- 调整与验证：注册名建议保持 `carpentry_blade_<material>`，否则锯马仍能收（按标签），但图鉴与配方名对不上；`build_override` 必须指向宿主已加载的 build 包，资源缺失时引擎的实际表现未静态核验，不能假设会安全回退。[交入](../../../raw/current/scripts/prefabs/carpentry_station.lua#L123-L125)

## 常见陷阱与限制

- **误区：锯片是"可装备的工具"**。`BladeFn` 完整没有 `equippable`，也没有 `weapon`／`tool`／`finiteuses`；它的全部作用是在被锯马持有期间提供两个数据字段。[完整工厂](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L20-L54)
- **边界：不堆叠**。构造里没有 `stackable`，所以一件一格；不要按"小零件"假设能叠。[同上](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L20-L54)
- **边界：交入失败会退件，并可能把科技树打回默认**。`OnBladeGiven` 在 `prototyper` 为 nil 或物品缺 `blade_tech_tree`／`build_override` 时调 `inventoryitemholder:TakeItem(giver)` 退还；`TakeItem` 必触发 `onitemtakenfn`，本页宿主接的是 `OnBladeTaken`——只要 `prototyper` 还在就写回 `CARPENTRY_STATION`（2 级），并在物品有 `build_override` 时清覆写 build。所以"只带标签不带字段"的物品被推回时，模组原先设的科技树可能已被覆盖。[退件](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L121)、[取回回调](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L210)、[复位](../../../raw/current/scripts/prefabs/carpentry_station.lua#L128-L136)
- **边界：科技树是整体替换，不是叠加**。交入时 `inst.components.prototyper.trees = item.blade_tech_tree` 直接覆盖；取回时（含拒收退件）只要 `prototyper` 仍在就写回 `CARPENTRY_STATION`；若 `prototyper` 本就是 nil，只能清 `build_override`、写不回科技树。所以模组在锯马上另设的科技树会被覆盖，除非 `prototyper` 已被移除。[覆盖](../../../raw/current/scripts/prefabs/carpentry_station.lua#L123)、[回滚](../../../raw/current/scripts/prefabs/carpentry_station.lua#L128-L131)
- **未核验**：锯马被烧毁时 `inventoryitemholder:TakeItem()` 的掉落表现（`OnHammered` 里有这一步，燃烧路径未逐条核）。

## 验证记录

- 源码审阅：2026-11-16，steam-buildid 26474873。复核 `techtree` 模块导出与 `require("techtree")` 用法、`mods.lua` 的 `PrefabFiles` 执行／收集链、`inventoryitemholder:TakeItem` 的退件回调；逐行读完 `prefabs/carpentry_blades.lua`（59 行，`MakeBlade` 工厂＋唯一调用）与 `prefabs/carpentry_station.lua` 全文（213 行，含 `OnBladeGiven`／`OnBladeTaken`／`inventoryitemholder` 接线）；核对 `inventoryitem:SetSinks` 与 `sinks` 默认值、`inventoryitemholder` 的 give／take 标签镜像与 `TakeItem`、`componentactions` 的 GIVE 候选、`prototyper`／`builder` 的 `nounlock` 语义、`tuning` 的 `CARPENTRY_STATION`／`CARPENTRY_STATION_STONE` 两棵树、`recipes.lua` 的唯一配方与 `recipes_filter` 的 `MOON_ALTAR` 分类、`scrapbook_prefabs` 与 `scrapbookdata` 条目。
- 名称核验：`chinese_s.po` 的 `NAMES.CARPENTRY_BLADE_MOONGLASS`＝月光玻璃锯片；`NAMES.CARPENTRY_BLADE`（无材质后缀）无条目，说明没有第二个注册名共用该名称键。
- 否定断言范围："不堆叠／不可装备"依据是 `BladeFn`（L20-L54）完整读取无 `stackable`／`equippable`；"唯一实例"依据是 `carpentry_blades.lua` 文件尾只有一次 `MakeBlade` 调用，且全 `scripts/` 检索 `carpentry_blade` 仅命中该文件与消费端。
- 游戏运行：未运行。未覆盖：`AddOverrideBuild` 的实际外观、交入／取回动画、锯马燃烧后刀片去向、多人同时交入。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件：[[reference/components/inventoryitem]]、[[reference/components/inventoryitemholder]]、[[reference/components/inspectable]]
- 相邻页：[[reference/prefabs/repair-supplies]]（`PrefabFiles` 注册与材料枚举写法）、[[index/reference/prefabs/tools-field-index]]
- 索引：[[index/reference/prefabs/index]]

返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]。
