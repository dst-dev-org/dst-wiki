---
title: "瓦格斯塔夫随身物品（wagstaff_item_1／wagstaff_item_2）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "瓦格斯塔夫个人物品族的两个库存物：手套与剪贴板，共用 wagstaff_personal_items 动画与 MakeItem 工厂；装饰变体额外带 hermithouse_ornament 标签并暴露 CloneAsFx，与月风暴实验工具（wagstaff_tool_1～5）是不同工厂、不同生成链。"
aliases: ["wagstaff_items", "wagstaff_item_1", "wagstaff_item_2", "手套", "剪贴板", "Glove", "Clipboard", "瓦格斯塔夫个人物品"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagstaff_items.lua", "prefabs/alterguardian_phase4_lunarrift.lua", "prefablist.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 瓦格斯塔夫随身物品（wagstaff_item_1／wagstaff_item_2）

## 快速判断

- 职责与适用：两个纯库存物，分别是手套（`wagstaff_item_1`）与剪贴板（`wagstaff_item_2`），共用 `wagstaff_personal_items` 动画 bank/build；前者带 `hermithouse_ornament` 标签并暴露 `CloneAsFx` 供装饰系统克隆 FX，后者是普通库存物。[工厂与两注册](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L13-L61)
- 优先使用：要还原这两件个人掉落物，按注册名 `wagstaff_item_1`／`wagstaff_item_2` 取；不要按文件名 `wagstaff_items` 找注册——后者是工厂文件名与 `PREFABFILES` 加载项，不是注册名。[注册](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L57-L61)、[加载项](../../../raw/current/scripts/prefablist.lua#L1389)
- 重要副作用：`MakeItem` 在服务端只为装饰变体挂 `CloneAsFx`，克隆 `hermithouse_ornament_fx` 并把 bank/build 改写为 `wagstaff_personal_items`；两件都只加 `inspectable`／`inventoryitem` 与 `MakeHauntableLaunch`，没有装备、耐久或使用逻辑。[FX 克隆](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L6-L11)、[组件段](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L45-L52)
- 修改边界：本页只覆盖这一个工厂展开的 2 个注册与装饰 FX 声明。生成端在 `alterguardian_phase4_lunarrift.lua` 分两处：prefabs 依赖数组（L34-L35）只是加载依赖声明；`WAGSTAFF_LOOT` 表（L71-L75）才是真实掉落池，且由 `LootSetupFn`（L811-L814）在 `sg.statemem.wagstaff` 为真时才 `SetLoot(WAGSTAFF_LOOT)`、否则 `SetLoot(nil)`。工具族的月风暴撒落与上交归 `wagstaff-tools.md`；战斗时序（wagstaff 标记何时置位、回收）不在本页展开。[依赖数组](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L34-L35)、[掉落池](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L71-L75)、[消费者](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L811-L814)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagstaff_item_1`（手套／Glove） | `MakeItem(info)` → `fn()` → 客户端 `SetPristine` 后 `not TheWorld.ismastersim` 提前返回；服务端再加组件 | `info = { name="wagstaff_item_1", anim="glove1", isornament=true }`；挂 `hermithouse_ornament` 标签与 `CloneAsFx`，`prefabs` 依赖 `hermithouse_ornament_fx`。[实参](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L60)、[装饰分支](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L34-L36)、[FX 挂载](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L50-L52) |
| `wagstaff_item_2`（剪贴板／Clipboard） | 同一 `MakeItem(info)` 工厂与端分界 | `info = { name="wagstaff_item_2", anim="clipboard" }`；无装饰标签与 FX 依赖（`prefabs=nil`）。[实参](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L61)、[依赖判定](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L14-L17) |

两个注册都由 `Prefab(info.name, fn, assets, prefabs)` 返回，注册名来自工厂实参 `info.name`（第 60、61 行），不是字面量 `wagstaff_items`。动画统一为 `SetBank/SetBuild("wagstaff_personal_items")` 加 `PlayAnimation(info.anim)`，都接 `MakeInventoryPhysics`／`MakeInventoryFloatable`／`MakeHauntableLaunch`。[工厂](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L19-L55)、[动画与物理](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L26-L32)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inspectable`／`inventoryitem` | 服务端挂载，提供检视与可拾取库存物；浮水参数由 `MakeInventoryFloatable` 设置 | 两个注册都有；客户端 `SetPristine` 前不挂 | [组件段](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L39-L46) |
| API：`MakeHauntableLaunch` | 服务端接入，被闹鬼时可被发射 | 两个注册都有 | [调用](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L48) |
| API：`CloneAsFx` | `isornament` 时挂到实例，克隆 `hermithouse_ornament_fx` 并改 bank/build | 仅 `wagstaff_item_1`；仅服务端 | [定义](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L6-L11) |
| 关联 Prefab：`hermithouse_ornament_fx` | 仅作为装饰变体的 `prefabs` 声明与克隆目标；本族不修改其内部 | `wagstaff_item_1` 专属；未核验 FX 内部实现 | [声明与克隆](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L7-L16)；Wiki 待建 |
| 资源：`anim/wagstaff_personal_items.zip` | bank/build 与动画来源，客户端也设置 | 两注册共用；游戏资源不分发 | [资源声明](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L1-L4) |

两件都不挂 `equippable`、`finiteuses` 或 `edible`，故不按装备／耐久／食物归类；`wagstaff_item` 是游戏侧标签，与 Wiki 分类标签无关。[标签](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L37)

## 生成与工具族边界

- 生成端两个入口要分开读：`alterguardian_phase4_lunarrift.lua` 的 prefabs 数组（L34-L35）是加载依赖声明；`WAGSTAFF_LOOT` 表（L71-L75）才是真实掉落池。真正决定是否掉落的是 `LootSetupFn`（L811-L814）——`sg.statemem.wagstaff` 为真时才 `SetLoot(WAGSTAFF_LOOT)`，否则 `SetLoot(nil)`，并始终 `SetChanceLootTable("alterguardian_phase4_lunarrift")`。把两处都当成"依赖声明"会漏掉这个有条件的消费者；详细战斗时序与回收仍不在本页展开。[依赖](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L34-L35)、[掉落池](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L71-L75)、[接线](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L811-L814)
- 与工具族区分：[[reference/prefabs/wagstaff-tools]] 覆盖 `wagstaff_tool_1～5`（`moonstormmanager` 撒落、点名上交、实验结束清场）；本族是 2 件个人物品，工厂、动画、生成链都不同。两族只互链，不重复展开。[本族动画](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L1-L4)

## 常见陷阱与限制

- **按文件名取注册名会落空**：工厂名／加载项是 `wagstaff_items`，实际注册是 `wagstaff_item_1`／`wagstaff_item_2`；这与工具族 `wagstaff_tools` → `wagstaff_tool_1～5` 是同一类命名把戏。[注册](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L57-L61)
- **装饰 FX 不等于物品自身**：`CloneAsFx` 生成的是独立的 `hermithouse_ornament_fx`，只有 `wagstaff_item_1` 有；`wagstaff_item_2` 没有 FX 依赖。[分支](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L14-L17)

## 验证记录

- 源码审阅：build 26474873，核验 `prefabs/wagstaff_items.lua` 全文（两注册工厂、端分界、装饰分支与 FX 声明）、`alterguardian_phase4_lunarrift.lua` 的 prefabs 依赖数组、`WAGSTAFF_LOOT` 掉落池与 `LootSetupFn` 中 `sg.statemem.wagstaff` 的条件接线、以及 `prefablist.lua` 的加载项；简中名按 `chinese_s.po` 精确键 `STRINGS.NAMES.WAGSTAFF_ITEM_1`（手套）、`STRINGS.NAMES.WAGSTAFF_ITEM_2`（剪贴板）核验。[po 键](../../../raw/current/scripts/languages/chinese_s.po#L354295-L354302)
- 未覆盖项：`hermithouse_ornament_fx` 内部实现、两件物品在裂隙中的具体掉落条件与回收、皮肤差异未核验；`prefablist.lua` 其余条目未逐项核对。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
