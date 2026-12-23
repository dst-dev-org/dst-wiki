---
title: "南瓜雕刻刀三件套（pumpkincarver1、pumpkincarver2、pumpkincarver3）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "pumpkincarver.lua 的 MakeCarver 循环工厂按 NUM_HALLOWEEN_PUMPKINCARVERS=3 展开为南瓜勺／南瓜刀／南瓜锯三件：共用一套动画包，实显名各自不同而检视台词共用 DESCRIBE.PUMPKINCARVER；可雕图形由注册名硬编码映射，活动判定只筛获取来源，已持有物的雕刻与拆解不再查活动。"
aliases: ["pumpkincarver1", "pumpkincarver2", "pumpkincarver3", "pumpkincarver", "南瓜勺", "南瓜刀", "南瓜锯", "南瓜雕刻刀", "Pumpkin Scooper", "Pumpkin Knife", "Pumpkin Saw", "雕刻南瓜的工具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pumpkincarver.lua", "components/pumpkincarver.lua", "components/pumpkincarvable.lua", "components/pumpkinhatcarvable.lua", "componentactions.lua", "standardcomponents.lua", "constants.lua", "tuning.lua", "componentutil.lua", "util.lua", "recipes.lua", "map/layouts.lua", "map/rooms/forest/DLCrooms.lua", "map/static_layouts/pumpkin_carving.lua", "prefabs/mermking.lua", "prefabs/pigking.lua", "prefabs/mound.lua", "screens/redux/pumpkincarvingscreen.lua", "scrapbook_prefabs.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 南瓜雕刻刀三件套（pumpkincarver1、pumpkincarver2、pumpkincarver3）

## 快速判断

- 职责与适用：一个循环工厂按 `NUM_HALLOWEEN_PUMPKINCARVERS`（=3）生成三个注册名 `pumpkincarver1`／`pumpkincarver2`／`pumpkincarver3`，分别实显"南瓜勺／南瓜刀／南瓜锯"。三者共用同一 bank／build／动画包，只播 `carver<id>` 动画；作用是当"雕刻刀"身份标记——能雕什么形状由**注册名**决定，不是组件参数；万圣夜只决定它从哪里掉出，持有后雕刻不查活动。[循环工厂](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L8-L55)、[常量](../../../raw/current/scripts/constants.lua#L1235)
- 优先使用：接雕刻流程读 [[reference/components/pumpkincarvable#关键流程数据与校验]]（图形映射与校验）；组件身份读 [[reference/components/pumpkincarver]]；获取入口见[获取途径](#获取途径四条已核验入口)。
- 重要副作用：`pumpkincarver` 组件是空壳（只存 `inst`），真实门禁在 `USEITEM` 候选（目标带 `pumpkincarvable` 或未装备／未漂浮的 `pumpkinhatcarvable`）与 `ACTIONS.CARVEPUMPKIN.fn`，这两处及 `CanBeginCarving`／`BeginCarving` 都不查活动状态；`SetNameOverride("pumpkincarver")` 让三件的**检视名**统一走一个键，而 `NAMES` 键仍是各自的三条。[空组件](../../../raw/current/scripts/components/pumpkincarver.lua#L1-L7)、[候选](../../../raw/current/scripts/componentactions.lua#L1593-L1605)、[名称覆写](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L37-L38)
- 修改边界：本页不展开雕刻屏交互、`pumpkincarvable` 的成品与光照（归组件页），也不核对南瓜帽 `pumpkinhatcarvable` 的完整提交链。[目标侧](../../../raw/current/scripts/components/pumpkincarvable.lua#L245-L275)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pumpkincarver1`（南瓜勺） | `MakeCarver(1)`：实体基础＋`MakeInventoryPhysics` → bank／build 均为 `pumpkincarver`、`PlayAnimation("carver1")` → 标签 `donotautopick` → `MakeInventoryFloatable("small", 0.15, FLOATER_SCALE)`（`{1.2, 1, 1.2}`）→ `SetPristine` → 主模拟：`scrapbook_specialinfo = "PUMPKINCARVER"`、`inventoryitem`、`pumpkincarver`、`inspectable:SetNameOverride("pumpkincarver")`、`MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`＋`MakeSmallPropagator`＋`MakeHauntableLaunch` | 可雕 `circle`／`arc`／`heart` 三形。[图形映射](../../../raw/current/scripts/components/pumpkincarvable.lua#L17-L24) |
| `pumpkincarver2`（南瓜刀） | 同 `MakeCarver(2)`，只换 `carver2` 动画 | 可雕 `square`／`triangle`／`diamond`。[映射](../../../raw/current/scripts/components/pumpkincarvable.lua#L25-L30) |
| `pumpkincarver3`（南瓜锯） | 同 `MakeCarver(3)`，只换 `carver3` 动画 | 可雕 `hexagon`／`crescent`／`star`。[映射](../../../raw/current/scripts/components/pumpkincarvable.lua#L31-L36) |

三件的差异只有 id：`AnimState:PlayAnimation("carver"..tostring(id))` 与注册名 `"pumpkincarver"..tostring(id)` 同源，其余字段逐行相同。[工厂](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L8-L49)、[循环](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L51-L57)

名称核验（简中 `.po` 的 `msgctxt`）：`STRINGS.NAMES.PUMPKINCARVER1`＝南瓜勺（Pumpkin Scooper）、`PUMPKINCARVER2`＝南瓜刀（Pumpkin Knife）、`PUMPKINCARVER3`＝南瓜锯（Pumpkin Saw）。检视名被 `inspectable:SetNameOverride("pumpkincarver")` 覆写成同一键——该键只有 `DESCRIBE.PUMPKINCARVER`（检视语＝有没有人要参与一个顶瓜瓜的项目？），**`STRINGS.NAMES.PUMPKINCARVER` 在 `.po` 里没有条目**；`SCRAPBOOK.SPECIALINFO.PUMPKINCARVER` 是图鉴说明。[NAMES1](../../../raw/current/scripts/languages/chinese_s.po#L350094-L350097)、[NAMES2](../../../raw/current/scripts/languages/chinese_s.po#L350099-L350102)、[NAMES3](../../../raw/current/scripts/languages/chinese_s.po#L350104-L350107)、[DESCRIBE](../../../raw/current/scripts/languages/chinese_s.po#L17784-L17787)、[SCRAPBOOK.SPECIALINFO](../../../raw/current/scripts/languages/chinese_s.po#L365440-L365442)

`SetNameOverride` 写的是 `inspectable.nameoverride`，消费端是 `GetDescription` 的取键顺序 `item.nameoverride or item.components.inspectable.nameoverride or item.prefab`；它改变**检视台词的键**，不改变库存／地面显示名（后者仍走 `NAMES.<注册名>`）。[取值](../../../raw/current/scripts/stringutil.lua#L375-L376)、[写入](../../../raw/current/scripts/components/inspectable.lua#L19-L21)

## 获取途径（四条已核验入口）

雕刻刀不是靠单一路径获得的节庆物品；本版源码里有四条**活动**来源，另有拆解配方，但没有常规制作配方。

| 入口 | 触发条件与概率 | 产物 | 证据 |
|---|---|---|---|
| 猪王交易 | 万圣夜活动期间（`IsSpecialEventActive(SPECIAL_EVENTS.HALLOWED_NIGHTS)`）；每次接受供品后独立判定一次 `TryLuckRoll(giver, 0.15, LuckFormulas.LootDropperChance)`，0.15 是**幸运修正前基值** | 随机 1 把（`"pumpkincarver"..math.random(NUM_HALLOWEEN_PUMPKINCARVERS)`），发射给交易者 | [猪王](../../../raw/current/scripts/prefabs/pigking.lua#L90-L125)、[概率](../../../raw/current/scripts/tuning.lua#L8567) |
| 鱼人王交易 | 同一活动判定与同一 tuning 键（源码注释写明 also from merm king）；每次接受供品后独立判定一次 `TryLuckRoll(giver, 0.15, LuckFormulas.LootDropperChance)` | 随机 1 把，发射给交易者 | [鱼人王](../../../raw/current/scripts/prefabs/mermking.lua#L155-L191)、[同一键](../../../raw/current/scripts/tuning.lua#L8567) |
| 掘坟（`mound`） | 活动期间 + 有 `worker` + `spawnghost` 未刷出鬼 + 本次没抽中菜谱卡（`elseif` 分支）后，才 `TryLuckRoll(worker, 0.15, LuckFormulas.LootDropperChance)` | 随机 1 把经 `lootdropper:SpawnLootPrefab` 落地 | [掉落](../../../raw/current/scripts/prefabs/mound.lua#L70-L88)、[概率](../../../raw/current/scripts/tuning.lua#L8568) |
| 万圣夜布景 `HalloweenPumpkinCarving` | 房间 `HalloweenPumpkinCarving` 的权重函数在活动期返回 1、否则 0；布景静态图里有一个 `type = "pumpkincarver"` 的物件 | 由 `areas.pumpkincarver` 现场抽随机 id 替换成具体注册名（`"pumpkincarver"..math.random(NUM_HALLOWEEN_PUMPKINCARVERS)`） | [布局](../../../raw/current/scripts/map/layouts.lua#L278-L282)、[房间权重](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L195)、[静态图物件](../../../raw/current/scripts/map/static_layouts/pumpkin_carving.lua#L69-L78) |

0.15 是上表三条随机分支的**基值**，不是最终掉率：`TryLuckRoll` 会用 `GetEntityLuckChance` 按 `LuckFormulas.LootDropperChance` 把交易者／掘墓者的幸运先算成有效概率再掷点（正幸运最高约 3 倍，负幸运不降低）。[幸运入口](../../../raw/current/scripts/componentutil.lua#L2237-L2251)、[公式](../../../raw/current/scripts/componentutil.lua#L2092-L2097)、[表项](../../../raw/current/scripts/componentutil.lua#L2151)

拆解不是获取入口：`DeconstructRecipe("pumpkincarver"..k)` 在 `for k = 1, NUM_HALLOWEEN_PUMPKINCARVERS` 里逐条登记，只返还南瓜籽 1＋燧石 1；`DeconstructRecipe` 构造时把 `nounlock` 与 `is_deconstruction_recipe` 置 true。[循环](../../../raw/current/scripts/recipes.lua#L1705-L1707)、[类](../../../raw/current/scripts/recipe.lua#L239-L243)

**配方不是入口**：全 `recipes.lua` 里与 `pumpkincarver` 相关的内容只出现在上面那段拆解循环里（`Recipe2` 零命中），所以这三件在制作栏里没有可制作条目；同理 `recipes_filter` 也没有它们的分类登记。检索范围（不区分大小写）：`raw/current/scripts/recipes.lua` 全文命中 **2 行**——L1705 是循环头（`for k = 1, NUM_HALLOWEEN_PUMPKINCARVERS do`，大写仅出现在常量名 `NUM_HALLOWEEN_PUMPKINCARVERS` 内）、L1706 是唯一的 `DeconstructRecipe("pumpkincarver"..tostring(k), …)` 调用；`recipes_filter.lua` 检索 0 处。并已排除 `for` 循环拼名漏检——循环变量 `k` 的上界是常量 3，已读循环本体确认。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：pumpkincarver | 主模拟挂载；组件本身只有 `self.inst`，注释指明动作在 `componentactions.lua` 注册 | 三件同 | [[reference/components/pumpkincarver]]；[组件](../../../raw/current/scripts/components/pumpkincarver.lua#L1-L7)、[挂载](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L35) |
| 动作：`ACTIONS.CARVEPUMPKIN` | `USEITEM` 候选：目标有 `pumpkincarvable` 组件直接给；有 `pumpkinhatcarvable` 时要求未装备且未漂浮 | 服务端执行；客户端也看得到目标组件（源码注释明说两者 exist on clients） | [[reference/components/pumpkincarvable#关键流程数据与校验]]；[候选](../../../raw/current/scripts/componentactions.lua#L1593-L1605)、[执行](../../../raw/current/scripts/actions.lua#L6068-L6088) |
| 数据：`PumpkinCarvable.TOOL_SHAPES` | `TOOL_SHAPES` 只登记 `"pumpkincarver"1..3` 三键；校验与雕刻屏都按 `"pumpkincarver"..i` 拼串取表 | 服务端校验遍历 i=1..3，按背包 `Has(tool, 1, true)` 汇总**所有在背包里的**原版工具的支持图形，与本次使用哪把无关 | [导出](../../../raw/current/scripts/components/pumpkincarvable.lua#L357-L362)、[校验](../../../raw/current/scripts/components/pumpkincarvable.lua#L245-L275)、[屏幕取图](../../../raw/current/scripts/screens/redux/pumpkincarvingscreen.lua#L178-L196) |
| 组件：inventoryitem／inspectable | 可入栏、可检视（名称覆写见上） | 主模拟 | [[reference/components/inventoryitem]]、[[reference/components/inspectable]]；[挂载](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L34-L38) |
| 标签：`donotautopick` | 阻止"顺手捡"类逻辑自动拾取 | 公共端（pristine 之前） | [标签](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L22)、[排除表](../../../raw/current/scripts/simutil.lua#L406-L418) |
| helper：可燃／蔓延／漂浮／作祟 | `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`（`seg_time * 0.25`＝7.5 秒）＋`MakeSmallPropagator`＋`MakeInventoryFloatable("small", 0.15, {1.2,1,1.2})`＋`MakeHauntableLaunch` | 主模拟／公共端分工同上 | [[reference/components/burnable]]、[[reference/components/floater]]；[接线](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L24-L43)、[燃时](../../../raw/current/scripts/tuning.lua#L1691) |
| 数据：图鉴条目 | `scrapbook_prefabs` 三条白名单；`scrapbookdata` 三条 `type="item"`、`speechname="pumpkincarver"`、`build/bank="pumpkincarver"`、`anim="carver1/2/3"`、`burnable=true`、`deps={flint, pumpkin_seeds}` | 生成期静态数据 | [白名单](../../../raw/current/scripts/scrapbook_prefabs.lua#L1809-L1811)、[数据行](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1193-L1195) |
| 关联 Prefab：`pumpkinhat` | `pumpkinhatcarvable` 目标的另一条雕刻分支 | 归帽子页 | [[reference/components/pumpkinhatcarvable]] |
| 资源：`anim/pumpkincarver.zip` | 三件共用同一 bank／build，只区分 `carver<id>` 动画 | 客户端段加载 | [assets](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L1-L4)、[使用](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L18-L20) |

## 常见陷阱与限制

- **误区：注册名是单数 `pumpkincarver`**。实际注册的是 `pumpkincarver1/2/3`，`Prefab("pumpkincarver"..tostring(id), …)` 在 `for i = 1, NUM_HALLOWEEN_PUMPKINCARVERS` 里展开；本版 `constants.lua` 里 `NUM_HALLOWEEN_PUMPKINCARVERS = 3`，所以恰有三件。任何按字面串 `"pumpkincarver"` 检索注册的地方都会漏，必须读工厂本体。[工厂](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L45-L57)、[常量](../../../raw/current/scripts/constants.lua#L1235)
- **边界：三件的显示名不同，检视键相同**。库存／地面名走 `NAMES.PUMPKINCARVER1～3`（三个不同名字），检视台词被 `SetNameOverride` 统一到 `DESCRIBE.PUMPKINCARVER`，于是三件检视语完全一样；`NAMES.PUMPKINCARVER` 这个键本身不存在，写"统一名称键"时不能声称它走的是 `NAMES`。[覆写](../../../raw/current/scripts/prefabs/pumpkincarver.lua#L37-L38)、[检视取值](../../../raw/current/scripts/stringutil.lua#L375-L376)
- **边界：图形映射硬编码注册名，按背包里的原版工具汇总**。`TOOL_SHAPES` 只登记这三个名字，`_ValidateCutData` 与雕刻屏都按 `"pumpkincarver"..i` 拼串并遍历背包：只有自定义雕刻刀（挂了 `pumpkincarver` 组件）时能出候选、能进屏，但没有对应形状，切口会被整体丢弃（有效切口为空时返回空串）；背包里若同时有原版工具，仍可按原版工具支持的切口通过校验，与打开屏幕用的是哪一把无关。[校验](../../../raw/current/scripts/components/pumpkincarvable.lua#L245-L275)、[屏幕](../../../raw/current/scripts/screens/redux/pumpkincarvingscreen.lua#L178-L196)
- **边界：活动只限制获取，不限制使用或拆解**。猪王／鱼人王／掘坟三条都嵌在 `IsSpecialEventActive(SPECIAL_EVENTS.HALLOWED_NIGHTS)` 分支里（掘坟那条还把菜谱卡判定放在前面用 `elseif` 抢占）；布景房间权重同样在非活动期返回 0。活动外不再新增掉落，但已获得的雕刻刀照常出候选、开雕刻屏与拆解。[猪王](../../../raw/current/scripts/prefabs/pigking.lua#L90-L126)、[房间](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L195)、[动作无活动判定](../../../raw/current/scripts/actions.lua#L6068-L6097)
- **边界：布景里的物件名不是最终注册名**。静态图写 `type = "pumpkincarver"`，由 `areas.pumpkincarver` 回调现场随机替换；直接照抄静态图名会得到一个不存在的 prefab。[替换](../../../raw/current/scripts/map/layouts.lua#L278-L282)、[静态图](../../../raw/current/scripts/map/static_layouts/pumpkin_carving.lua#L69-L78)
- **未核验**：`scenarios/magic_pumpkin` 会把带 `components.pumpkincarver` 的实体当触发器（场景判定只看组件），该场景的完整流程未逐条核。

## 验证记录

- 源码审阅：2026-11-16，steam-buildid 26474873。逐行读完 `prefabs/pumpkincarver.lua`（57 行，`MakeCarver` 循环工厂）、`components/pumpkincarver.lua` 全文、`components/pumpkincarvable.lua` 的 `TOOL_SHAPES`／`_ValidateCutData`／导出段、雕刻屏取图段；核验 `USEITEM` 候选与 `CARVEPUMPKIN.fn`、`constants.lua` 的 `NUM_HALLOWEEN_PUMPKINCARVERS`、tuning 的两个概率与燃时、`map/layouts.lua` 的 `HalloweenPumpkinCarving` 与房间权重、静态图 `pumpkin_carving` 的物件表、猪王／鱼人王／掘坟三条掉落与 `TryLuckRoll`／`GetEntityLuckChance` 的幸运修正、`DeconstructRecipe` 循环与其类定义、使用侧无活动判定、`scrapbook` 两份数据、`simutil` 的 `donotautopick` 排除表。
- 名称核验：`chinese_s.po` 的 `NAMES.PUMPKINCARVER1/2/3` 三条独立取值（南瓜勺／南瓜刀／南瓜锯）；`NAMES.PUMPKINCARVER` 与 `NAMES.PUMPKINCARVER4` 均无条目（用 `msgctxt` 精确匹配确认）。
- 否定断言范围："没有制作配方"依据是对 `recipes.lua` 全文的不区分大小写检索——命中 2 行（L1691 循环头，大写只在常量名 `NUM_HALLOWEEN_PUMPKINCARVERS` 内；L1692 唯一 `DeconstructRecipe` 调用），`Recipe2` 零命中——与 `recipes_filter.lua` 检索 0 处；并已读循环本体确认上界为常量 3、非动态拼名。
- 游戏运行：未运行。未覆盖：雕刻屏完整提交流程、南瓜帽分支、`magic_pumpkin` 场景、拆解台实际交互。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件：[[reference/components/pumpkincarver]]、[[reference/components/pumpkincarvable]]、[[reference/components/pumpkinhatcarvable]]
- 同批与相邻页：[[reference/prefabs/halloweencandy]]（同 HALLOWED_NIGHTS 活动档，文中曾以"待建"提及本页）、[[reference/prefabs/repair-supplies]]
- 索引：[[index/reference/prefabs/special-food-index]]、[[index/reference/prefabs/index]]

返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]。
