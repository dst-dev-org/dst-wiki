---
title: "WX-78 电路模块与电路提取器（wx78module_*／wx78_moduleremover）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "WX-78 模块族由 wx78_moduledefs 的 23 条定义驱动，MakeModule 工厂拼出 wx78module_<name> 注册；模块本体只提供库存/槽位/类型/耐久与激活回调，技能效果在定义表的 activatefn 侧。电路提取器是带 upgrademoduleremover 空标记的拆卸工具，候选、面板与拔出流程归组件等入口；扫描数据表由本页定义、wx78-scanner 消费。"
aliases: ["wx78_modules", "wx78module_maxhealth", "wx78module_taser", "wx78module_light", "wx78module_stacksize", "wx78module_bee", "wx78module_chess", "wx78module_cold", "wx78module_digestion", "wx78module_heat", "wx78module_light2", "wx78module_maxhealth2", "wx78module_maxhunger", "wx78module_maxhunger1", "wx78module_maxsanity", "wx78module_maxsanity1", "wx78module_movespeed", "wx78module_movespeed2", "wx78module_music", "wx78module_nightvision", "wx78module_radar", "wx78module_screech", "wx78module_shielding", "wx78module_spin", "wx78_moduleremover", "电路提取器", "Circuit Extractor", "WX-78 电路", "WX78 模块", "芯片", "拆卸器", "wx78_moduleremover_gothic", "wx78_moduleremover_jewelbox"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_modules.lua", "prefabs/wx78_moduleremover.lua", "wx78_moduledefs.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "recipes.lua", "widgets/redux/craftingmenu_skinselector.lua", "components/builder.lua", "prefabs/wx78.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# WX-78 电路模块与电路提取器（wx78module_*／wx78_moduleremover）

## 快速判断

- 职责与适用：WX-78 的可安装电路族，共 23 个 `wx78module_<name>` 注册，外加拆卸工具 `wx78_moduleremover`。模块本体只承载库存、所需槽位、电路类型、耐久与回调转接；具体增益由定义表的 `activatefn`／`deactivatefn` 在宿主上执行。适合查"数据驱动同族工厂""安装/拆卸的耐久消耗"与"模块定义表如何被扫描仪复用"。[工厂](../../../raw/current/scripts/prefabs/wx78_modules.lua#L22-L98)、[定义表](../../../raw/current/scripts/wx78_moduledefs.lua#L1645-L1692)
- 优先使用：查某模块占几格、属于哪条电路带、带哪些 FX，看[模块定义清单](#模块定义清单)；查本体构造与耐久消耗看[注册与构造](#注册与构造)；查拆卸器边界看[电路提取器](#电路提取器wx78moduleremover)；扫描目标→模块配方映射的宿主侧见 [[reference/prefabs/wx78-scanner]]。
- 重要副作用：模块从宿主移除时，若宿主不在换电路状态（`upgrademoduleowner:IsSwapping()` 为 false），按 `finiteuses:Use(use)` 扣耐久——学了 `wx78_circuitry_betterunplug` 用 `HALF_MODULE_CONSUMPTION`，否则用 `WX78_MODULE_CONSUMPTION`；技能可来自跟随者的 leader。[移除回调](../../../raw/current/scripts/prefabs/wx78_modules.lua#L10-L20)
- 修改边界：本页写模块族本体、定义表接口与拆卸器本体。模块增益对宿主属性/技能树的实际改写（health/sanity/shield/taser 等）只在定义表给入口，不逐条展开；`wx78_inventorycontainer` 见 [[reference/prefabs/wx78-inventorycontainer|扩展储存单元]]，`wx78_foodbrick` 见 [[reference/prefabs/wx78-foodbrick|营养砖]]，`wx78_lightbeam`／`wx78_taser_projectile_fx` 归 FX 页，均只做一层导航。[定义表回调](../../../raw/current/scripts/wx78_moduledefs.lua#L150-L218)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wx78module_<name>`（23 个） | `MakeModule(data)` → `fn()` → 客户端 bank/build（可 `overridebank/overridebuild`）、动画 `data.name`、netvar `_netid/_slots/_type`、`SetPristine` 后客户端返回；服务端 `inspectable`／`inventoryitem`／`upgrademodule`／`finiteuses`／`MakeHauntableLaunch` | 注册地址 `Prefab("wx78module_"..data.name, …)`；全部注册由 `for _, def in ipairs(module_definitions)` 展开并 `unpack`。[工厂](../../../raw/current/scripts/prefabs/wx78_modules.lua#L22-L98)、[注册](../../../raw/current/scripts/prefabs/wx78_modules.lua#L97-L105) |
| `wx78_moduleremover`（电路提取器） | 独立文件 `fn()`：bank/build `wx78_moduleremover`、动画 `idle`、`scrapbook_specialinfo="WX78MODULEREMOVER"`、浮水；服务端 `inspectable`／`inventoryitem`／`upgrademoduleremover`＋小燃/传播/闹鬼 | 无耐久、无 `equippable`；本体只是空能力标记。[构造](../../../raw/current/scripts/prefabs/wx78_moduleremover.lua#L6-L37)、[注册](../../../raw/current/scripts/prefabs/wx78_moduleremover.lua#L39) |

模块客户端 `inst._netid/_slots/_type` 只写入客户端可读信息（`data.module_netid`、`data.slots`、`data.type`），供 UI 与检视使用，不是可变的玩法接口。[netvar](../../../raw/current/scripts/prefabs/wx78_modules.lua#L54-L58)

服务端 `upgrademodule` 组件按定义表接线：`SetRequiredSlots(data.slots)`、`SetType(data.type)`、`onactivatedfn/onactivatedfn` 取 `activatefn`、`ondeactivatedfn` 取 `deactivatefn`、`onaddedtoownerfn` 取 `addedtoownerfn`；`onremovedfromownerfn` 被包装为"先执行定义表 `removedfromownerfn`（若有），再执行 `on_module_removed`"。[upgrademodule 接线](../../../raw/current/scripts/prefabs/wx78_modules.lua#L72-L84)

`finiteuses` 上限与初值都是 `TUNING.WX78_MODULE_USES`，`SetOnFinished(inst.Remove)`——耐久归零直接自毁；`slots > 4` 用固定浮水参数，其余按槽位缩放。[耐久](../../../raw/current/scripts/prefabs/wx78_modules.lua#L87-L90)、[浮水](../../../raw/current/scripts/prefabs/wx78_modules.lua#L48-L52)

## 模块定义清单

下表取自 `wx78_moduledefs.lua` 的 `module_definitions`（按插入顺序），`slots` 为所需能量格，`extra` 为随模块导入的额外 prefab。激活效果见各定义项的 `activatefn`，本表不复制其数值。[定义表](../../../raw/current/scripts/wx78_moduledefs.lua#L210-L1638)

| 模块名（注册后缀） | 电路带 | slots | extra（若有） |
|---|---|---:|---|
| `maxhealth` | ALPHA | 1 | — |
| `maxsanity1` | ALPHA | 1 | — |
| `maxsanity` | ALPHA | 2 | — |
| `movespeed` | BETA | 6 | — |
| `movespeed2` | BETA | 2 | — |
| `heat` | BETA | 3 | — |
| `nightvision` | BETA | 4 | — |
| `cold` | BETA | 3 | — |
| `taser` | BETA | 2 | electrichitsparks、electrichitsparks_electricimmune、wx78_taser_projectile_fx |
| `light` | BETA | 3 | wx78_lightbeam |
| `maxhunger` | ALPHA | 2 | — |
| `maxhunger1` | ALPHA | 1 | — |
| `music` | BETA | 3 | wx78_musicbox_fx |
| `bee` | ALPHA | 3 | wx78_shield_full/half 等 6 项 |
| `maxhealth2` | ALPHA | 2 | — |
| `radar` | BETA | 1 | — |
| `screech` | GAMMA | 3 | — |
| `stacksize` | BETA | 1 | [[reference/prefabs/wx78-inventorycontainer|wx78_inventorycontainer]] |
| `light2` | BETA | 1 | — |
| `digestion` | GAMMA | 2 | wx78_foodbrick |
| `spin` | GAMMA | 3 | — |
| `shielding` | GAMMA | 4 | — |
| `chess` | GAMMA | 1 | — |

`CIRCUIT_BARS` 分 ALPHA／BETA／GAMMA 三带；表中 `taser` 与 `light` 的额外 prefab 分别见 [[reference/prefabs/wx78_taser_projectile_fx]] 与 [[reference/prefabs/wx78_big_spark]]（lightbeam 已归后者），`wx78_foodbrick` 见 [[reference/prefabs/wx78-foodbrick]]，`wx78_inventorycontainer` 的尾槽、供电与卸下见 [[reference/prefabs/wx78-inventorycontainer#安装尾槽与供电|安装尾槽与供电]]。[taser extra](../../../raw/current/scripts/wx78_moduledefs.lua#L743-L753)、[light extra](../../../raw/current/scripts/wx78_moduledefs.lua#L818-L828)、[foodbrick extra](../../../raw/current/scripts/wx78_moduledefs.lua#L1495-L1505)、[inventorycontainer extra](../../../raw/current/scripts/wx78_moduledefs.lua#L1407-L1419)

## 定义表接口与扫描数据（跨页共用）

`wx78_moduledefs.lua` 除静态定义外还导出可调用接口。新增一个模块要分四处接线，不能把它们当成一件事：

1. **网络 ID**：`AddNewModuleDefinition(def)` 只做三件事——断言 `module_netid < 64`（`player_classified.upgrademodulebars` 容量有限）、把递增 id 写进传入定义表的 `module_netid` 并登记到 `module_netid_lookup`、返回 id；它**不会**把新条目插入 `module_definitions`。[接口](../../../raw/current/scripts/wx78_moduledefs.lua#L1662-L1670)
2. **定义表**：`module_definitions` 本身是模块清单；`GetModuleDefinitionFromNetID(netid)` 只按上面那张 lookup 反查，不参与生成。[反查](../../../raw/current/scripts/wx78_moduledefs.lua#L1673-L1680)
3. **实际 Prefab**：`wx78_modules.lua` 在加载时 `for _, def in ipairs(module_definitions)` 对每个定义调 `MakeModule`，才注册出 `wx78module_<name>`。[遍历注册](../../../raw/current/scripts/prefabs/wx78_modules.lua#L100-L105)
4. **配方**：`wx78module_<name>` 的配方是 `recipes.lua` 里同名 `Recipe2(...)` 单独注册的，和上面三处都不在同一文件。[配方](../../../raw/current/scripts/recipes.lua#L753-L781)

因此只调用 `AddNewModuleDefinition` 得不到可生成的 Prefab，也得不到配方。若保留面向模组的用法，需把定义项加入 `module_definitions`（`require` 返回的是同一张表），并保证在 `wx78_modules.lua` 遍历生成之前完成；id 由遍历顺序从 1 递增，各端须以相同顺序加载定义，客户端可读的 `inst._netid = data.module_netid` 才能一致。[netid 写入实例](../../../raw/current/scripts/prefabs/wx78_modules.lua#L54-L58)

- `AddCreatureScanDataDefinition(prefab_name, module_name, maxdata, recipename)`：给可扫描 prefab 写 `scandata_definitions[prefab_name] = { maxdata, module, recipename }`；`AddSpecialCreatureScanDataDefinition(id, checkfn, module_name, maxdata)` 用 `checkfn` 判定特殊扫描（如戴阴影寄生虫面具的生物）；`GetCreatureScanDataDefinition(ent_or_id)` 按字符串键或 checkfn 取回数据。这组扫描接口独立于模块注册，可单独使用。[扫描接口](../../../raw/current/scripts/wx78_moduledefs.lua#L7-L51)、[导出](../../../raw/current/scripts/wx78_moduledefs.lua#L1684-L1692)

**跨页共用断言（本页为主章节宿主）**：`scandata_definitions` 里的 `module` 被 [[reference/prefabs/wx78-scanner]] 的 `GetCreatureRecipeScan` 拼成 `wx78module_<module>` 配方名，`recipename` 存在时覆盖该拼装。两页共用同一份定义表，扫描仪页不复制本表；改扫描映射应改本页接口或定义项，并同步扫描仪页的摘要/验证记录。[拼装](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L104-L110)、[消费](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L424-L424)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`upgrademodule` | 模块侧接口：required slots、type、四组回调转接到定义表 | 23 个模块的服务端；客户端不挂 | [[reference/components/upgrademodule]]；[接线](../../../raw/current/scripts/prefabs/wx78_modules.lua#L72-L84) |
| 组件：`finiteuses` | 耐久与自毁；移除宿主时消耗耐久 | 上限 `TUNING.WX78_MODULE_USES`；`SetOnFinished(inst.Remove)` | [设置](../../../raw/current/scripts/prefabs/wx78_modules.lua#L87-L90) |
| 组件：`upgrademoduleowner`（宿主侧） | 宿主多栏模块、按电量前缀激活、换电路判定 `IsSwapping()` | 在 WX-78／备份机体上，不在模块本体 | [[reference/components/upgrademoduleowner]]；[调用](../../../raw/current/scripts/prefabs/wx78_modules.lua#L11-L19) |
| 组件：`upgrademoduleremover` | 拆卸器本体的空能力标记 | 仅 `wx78_moduleremover`；候选/面板/SG/拔出归其他入口 | [[reference/components/upgrademoduleremover]]；[挂载](../../../raw/current/scripts/prefabs/wx78_moduleremover.lua#L30) |
| 数据：`CIRCUIT_BARS` | 定义项的 `type` 字段，决定电路带与 UI 栏 | 全部 23 条定义 | [示例](../../../raw/current/scripts/wx78_moduledefs.lua#L212-L214) |
| 关联 Prefab：`wx78_inventorycontainer` | `stacksize` 模块的额外 prefab，模块被安装时生成/供电 | 宿主接入见 [[reference/prefabs/wx78-inventorycontainer|扩展储存单元]] | [声明](../../../raw/current/scripts/wx78_moduledefs.lua#L1417) |
| 资源：`anim/wx_chips.zip` | 模块 bank `chips`／build `wx_chips`，动画名为 `data.name` | 可被 `overridebank/overridebuild` 覆盖 | [资源声明](../../../raw/current/scripts/prefabs/wx78_modules.lua#L1-L8)、[设置](../../../raw/current/scripts/prefabs/wx78_modules.lua#L31-L45) |

## 电路提取器（wx78_moduleremover）

`wx78_moduleremover` 是独立库存物，不带 SG/Brain，本体只挂 `upgrademoduleremover` 组件作为"空能力标记"。组件页语义明确：候选、检视面板、玩家状态机与模块拔出分属其他入口，因此本页不写具体拔出步骤。`scrapbook_specialinfo = "WX78MODULEREMOVER"` 供图鉴使用；它还可小燃/传播/闹鬼发射。[构造](../../../raw/current/scripts/prefabs/wx78_moduleremover.lua#L6-L37)、[[reference/components/upgrademoduleremover]]

简中名按 `chinese_s.po` 精确键核验：`STRINGS.NAMES.WX78_MODULEREMOVER` = 电路提取器（Circuit Extractor）；模块族各名按 `STRINGS.NAMES.WX78MODULE_<TYPE>` 键，例如 `WX78MODULE_BEE` = 豆增压电路、`WX78MODULE_TASER` 与 `WX78MODULE_LIGHT` 等。[拆卸器 po](../../../raw/current/scripts/languages/chinese_s.po#L355555-L355557)、[模块 po](../../../raw/current/scripts/languages/chinese_s.po#L355385-L355477)

### 电路提取器皮肤

| 简中名 | 皮肤键（`wx78_moduleremover`） |
|---|---|
| 深红锻造提取器 | `wx78_moduleremover_gothic` |
| 华丽提取器 | `wx78_moduleremover_jewelbox` |

两项都登记在提取器的 `PREFAB_SKINS`，共享提取器的应用和还原回调。回调通过 `basic_init_fn` 换 build 和库存图，`basic_clear_fn` 恢复默认。提取器配方设 `builder_tag="upgrademoduleowner"`，常规制作检查制作者是否有该标签，WX-78 在构造时带此标签。选皮肤仍按配方产物与拥有状态，原宿主的 `upgrademoduleremover` 仍是拆卸入口。[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21437-L21457) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2996-L3000) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L414950-L414957) · [应用与还原](../../../raw/current/scripts/prefabskin.lua#L1251-L1256) · [通用函数](../../../raw/current/scripts/prefabskin.lua#L106-L142) · [组件装配](../../../raw/current/scripts/prefabs/wx78_moduleremover.lua#L24-L39) · [配方](../../../raw/current/scripts/recipes.lua#L749) · [制作皮肤选择](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) · [制作入口](../../../raw/current/scripts/components/builder.lua#L1045-L1054) · [已知配方标签检查](../../../raw/current/scripts/components/builder.lua#L870-L874) · [学习配方标签检查](../../../raw/current/scripts/components/builder.lua#L954-L962) · [WX-78 标签](../../../raw/current/scripts/prefabs/wx78.lua#L691-L696)

## 常见陷阱与限制

- **`wx78_modules` 不是注册名**：文件与主题名是 `wx78_modules`，实际注册是 `wx78module_<name>`；按前者查注册/生成会落空，与 `wagstaff_items` → `wagstaff_item_1/2` 同类。[注册](../../../raw/current/scripts/prefabs/wx78_modules.lua#L97-L105)
- **`AddNewModuleDefinition` 不等于完整注册**：它只分配网络 ID 与登记 lookup，不写入 `module_definitions`；单独调用不会有 Prefab 被生成，配方还要去 `recipes.lua` 单独注册。模组新增模块须把定义项加入定义表并在 `wx78_modules.lua` 遍历前完成，各端加载顺序保持一致。[接口](../../../raw/current/scripts/wx78_moduledefs.lua#L1662-L1670)、[遍历](../../../raw/current/scripts/prefabs/wx78_modules.lua#L100-L105)、[配方](../../../raw/current/scripts/recipes.lua#L753-L781)
- **模块本体不含增益数值**：`activatefn` 等回调只在定义表侧配置，实际 health/sanity/shield 等改写发生在宿主；从模块 prefab 找不到这些数值。[回调配置](../../../raw/current/scripts/prefabs/wx78_modules.lua#L75-L84)
- **移除消耗有门禁**：换电路（`IsSwapping()` 真）时不扣耐久；技能减免只针对 leader 已激活 `wx78_circuitry_betterunplug` 的情况，且技能可能挂在 follower 的 leader 上。[消耗](../../../raw/current/scripts/prefabs/wx78_modules.lua#L10-L20)
- **拆卸器只是标记**：不要把候选筛选、检视面板、玩家状态机与拔出流程写进本体，它们归组件与其他入口。[[reference/components/upgrademoduleremover]]

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验电路提取器皮肤的制作标签门禁、皮肤选择、两项注册、简中名、应用及还原。
- 源码审阅：build 26474873，核验 `wx78_modules.lua` 全文、`wx78_moduleremover.lua` 全文、`wx78_moduledefs.lua` 的定义表（23 条 name/type/slots/extra）、`AddNewModuleDefinition`／`GetModuleDefinitionFromNetID`／三组扫描数据接口与导出（确认 ID 接口只写 netid 与 lookup、不插入 `module_definitions`，Prefab 由 `wx78_modules.lua` 遍历生成，配方在 `recipes.lua#L753-L781` 单独注册）、`wx78_scanner.lua` 的 `GetCreatureRecipeScan` 拼装；简中名按 `chinese_s.po` 精确键 `WX78_MODULEREMOVER` 与 `WX78MODULE_*` 核验。组件 internals 按语义读组件页，未逐行回源。
- 未覆盖项：23 条 `activatefn`／`deactivatefn` 的逐项属性改写与技能树分支未展开；`upgrademodule`／`upgrademoduleowner`／`upgrademoduleremover` 组件内部与玩家状态机未核验；`wx78_musicbox_fx`、`wx78_shield_*` 等 extra prefab 未逐页复核；`player_classified.upgrademodulebars` 容量上限只记断言不核验实现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[reference/components/upgrademodule|模块组件]]、[[index/reference/prefabs/index|Prefab 索引]]。
