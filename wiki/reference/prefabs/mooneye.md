---
title: "月眼（Moonlens，<colour>mooneye 六色族）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/mooneye.lua 工厂循环注册的六色月眼：purple/blue/red/orange/yellow/green 前缀拼名，经带孔月岩交对应色宝石兑换，可做月眼守卫、月晷、懒人传送塔，紫月眼另作月岩天体门建造基址的供料（制作门建造图不扣月眼）；落地时全图追踪、周期闪烁。"
aliases: ["mooneye", "月眸", "Moonlens", "purplemooneye", "bluemooneye", "redmooneye", "orangemooneye", "yellowmooneye", "greenmooneye", "紫色月眼", "蓝色月眼", "红色月眼", "橙色月眼", "黄色月眼", "绿色月眼", "月眼"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mooneye.lua", "prefabs/moonrockcrater.lua", "prefabs/gem.lua", "prefabs/multiplayer_portal.lua", "components/tradable.lua", "recipes.lua", "components/riftspawner.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 月眼（Moonlens，<colour>mooneye 六色族）

## 快速判断

- 职责与适用：`prefabs/mooneye.lua` 用 `buildeye(colour)` 工厂循环注册 6 件 item，族内逻辑完全一致，仅颜色字符串不同；官方简中按色为"紫色月眼／蓝色月眼／红色月眼／橙色月眼／黄色月眼／绿色月眼"（逐键见下表）。主要用途是充当月眼守卫／月晷／懒人传送塔的制作材料；紫月眼还是月岩天体门建造基址的供料——制作门建造图本身不扣月眼（见"配方与拆解"）。
- 优先使用：查"哪种宝石换哪个月眼"看下表与 [[reference/prefabs/moonrockcrater]]；查"月眼用在哪"看"配方与拆解"。
- 重要副作用：落地（不在容器里）时生成 `globalmapicon` 全图追踪并在小地图画专属图标；`donotautopick` 防自动拾取。
- 修改边界：转换入口（带孔月岩）与各成品建筑的机制不在本页展开；`mooneye` 裸名**不是任何实际注册名**（工厂按 colour 前缀拼名），按注册名检索时须带颜色前缀。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 简中实显与证据 |
|---|---|---|
| `purplemooneye` | `buildeye("purple")` → `Prefab("purple".."mooneye", fn, …)` | 紫色月眼（[po L350190-L350192](../../../raw/current/scripts/languages/chinese_s.po#L350190-L350192)） |
| `bluemooneye` | `buildeye("blue")` | 蓝色月眼（[po L342275-L342277](../../../raw/current/scripts/languages/chinese_s.po#L342275-L342277)） |
| `redmooneye` | `buildeye("red")` | 红色月眼（[po L351330-L351332](../../../raw/current/scripts/languages/chinese_s.po#L351330-L351332)） |
| `orangemooneye` | `buildeye("orange")` | 橙色月眼（[po L349475-L349477](../../../raw/current/scripts/languages/chinese_s.po#L349475-L349477)） |
| `yellowmooneye` | `buildeye("yellow")` | 黄色月眼（[po L355610-L355612](../../../raw/current/scripts/languages/chinese_s.po#L355610-L355612)） |
| `greenmooneye` | `buildeye("green")` | 绿色月眼（[po L346190-L346192](../../../raw/current/scripts/languages/chinese_s.po#L346190-L346192)） |

- 工厂与拼名：`Prefab(colour.."mooneye", fn, assets, prefabs)`（[mooneye.lua L90](../../../raw/current/scripts/prefabs/mooneye.lua#L90)），工厂末逐字展开 6 个 colour 调用（[L93-L98](../../../raw/current/scripts/prefabs/mooneye.lua#L93-L98)）；`STRINGS.NAMES.MOONEYE` 无键（po 定向检索无命中），"月眸／mooneye"是台账工作名而非实显或注册名。
- 共同 `fn()`（[L40-L88](../../../raw/current/scripts/prefabs/mooneye.lua#L40-L88)）：Transform＋AnimState＋SoundEmitter＋MiniMapEntity＋Network → 小地图图标 `colour.."mooneye.png"`（`SetCanUseCache(false)`、`SetDrawOverFogOfWar(true)`，[L49-L51](../../../raw/current/scripts/prefabs/mooneye.lua#L49-L51)）→ `MakeInventoryPhysics` → bank/build `mooneyes` 播 `colour.."gem_idle"`、bloom → `MakeInventoryFloatable("small", 0.05, {0.8,0.75,0.8})` → 标签 `donotautopick` → SetPristine → 非 master 返回 → master 挂 tradable／inspectable／inventoryitem 并接线。
- master 段差异只来自 colour 参数：动画名（`gem_idle`／`gem_sparkle`）、小地图图标、图鉴 `scrapbook_anim`；组件配置六件完全相同（无 goldvalue 配置的 tradable、无 sinks 的 inventoryitem）。
- 表现：落地时生成 `globalmapicon` 追踪自身（[toground/init L26-L37](../../../raw/current/scripts/prefabs/mooneye.lua#L26-L37)），入袋移除（[topocket L19-L24](../../../raw/current/scripts/prefabs/mooneye.lua#L19-L24)）；每 4–5 秒重播 `colour.."gem_sparkle"`→`gem_idle` 闪烁（[Sparkle L11-L17](../../../raw/current/scripts/prefabs/mooneye.lua#L11-L17)）。

## 兑换与配方

- **唯一常规来源**：带孔月岩（`moonrockcrater`）+ 对应色宝石——`OnGemGiven` 用 `string.sub(item.prefab, 1, -4).."mooneye"` 动态拼注册名生成（[moonrockcrater.lua L27-L40](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L27-L40)）。宝石资格与逐色映射见月眼换算表（月岩页）。宝石全集为六色宝石＋`opalpreciousgem`（[gem.lua L95-L101](../../../raw/current/scripts/prefabs/gem.lua#L95-L101)、gem 标签 [L52](../../../raw/current/scripts/prefabs/gem.lua#L52)），后者被 `precious` 分支拒绝。
- **制作消耗（三条配方）**（[recipes.lua](../../../raw/current/scripts/recipes.lua)）：月眼守卫 `sentryward`（purplemooneye 1＋罗盘＋木板 2，[L408](../../../raw/current/scripts/recipes.lua#L408)）、月晷 `moondial`（bluemooneye 1＋月岩 2＋冰 2，[L570](../../../raw/current/scripts/recipes.lua#L570)）、懒人传送塔 `townportal`（orangemooneye 1＋传送符咒＋切石 3，[L586](../../../raw/current/scripts/recipes.lua#L586)）。六色中红／绿／黄月眼当前无配方消费。
- **施工供料（一条，非制作配方）**：月岩天体门建造基址 `multiplayer_portal_moonrock_constr`（注册 [multiplayer_portal.lua L457](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L457)）按建造计划向基址交 purplemooneye 1＋月岩 20（`CONSTRUCTION_PLANS`，[recipes.lua L1534](../../../raw/current/scripts/recipes.lua#L1534)）。制作门建造图道具 `multiplayer_portal_moonrock_constr_plans` 本身只耗木板 1＋绳子 1（[recipes.lua L833](../../../raw/current/scripts/recipes.lua#L833)）——制作套件不扣月眼，月眼在向建造基址供料时才消耗。
- **拆解**：六色月眼各有 `DeconstructRecipe`：1 月眼 → 1 带孔月岩＋1 对应宝石（`source_recipename = "moonrockcrater"`，[L1643-L1648](../../../raw/current/scripts/recipes.lua#L1643-L1648)）；按拆解法杖的通用路径宝石不返还（非 precious 宝石被跳过，[staff_common.lua L663-L674](../../../raw/current/scripts/prefabs/staff_common.lua#L663-L674)）。
- 调试：`riftspawner:DebugHighlightRifts` 按裂隙亲和生成蓝／红／绿月眼做标记（[riftspawner.lua L468-L481](../../../raw/current/scripts/components/riftspawner.lua#L468-L481)），属 debug 分支、非玩法来源。

## 常见陷阱与限制

- **边界：`mooneye` 不是注册名**：文件名与族名"mooneye"均不可直接 `SpawnPrefab("mooneye")`（工厂拼名，[L90](../../../raw/current/scripts/prefabs/mooneye.lua#L90)、[L93-L98](../../../raw/current/scripts/prefabs/mooneye.lua#L93-L98)）；动态生成点（月岩转换）按宝石名前缀拼出合法名，静态引用六色全部显式列出（如 moonrockcrater 的 prefabs 表）。
- **边界：tradable 不等于猪王收**：tradable 组件未设 `goldvalue`（默认 0），猪王不收；月眼的"交易"入口只有带孔月岩的 trader 测试（与月岩页口径一致）。
- **边界：全图图标随落地状态增删**：`globalmapicon` 只在"不在容器里"时存在，入袋即消失、再落地重建；图标不会标出容器内的月眼（[L19-L31](../../../raw/current/scripts/prefabs/mooneye.lua#L19-L31)）。
- **边界：配色只影响表现**：六件实体组件一致，颜色差异在动画名／图标／图鉴；不存在"某色月眼属性更强"的组件分支。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/mooneye.lua` 全文（98 行：工厂、6 调用逐字展开、共同 fn 与表现任务）；gem.lua 注册与标签；moonrockcrater 转换段（沿用本批月岩页核验）；recipes 三条制作消耗、月门建造图配方与施工供料行（`CONSTRUCTION_PLANS`）、6 条拆解；月门建造基址注册（multiplayer_portal.lua）；riftspawner 调试分支；po 六键逐条命中与 `MOONEYE` 缺键检索。未核验：sentryward／moondial／townportal／月门建造的成品机制（归各自页面或待建）、拆解法杖对携带态物品的可选性。
- 名称核验：六色注册名均按 `Prefab(colour.."mooneye")` 拼名逐字核实，po 实显名逐键命中；派发工作名"月眸"与裸名"mooneye"均非实显／注册名，已进 aliases 并在正文标注。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/moonrockcrater|带孔月岩]]、[[reference/prefabs/moonrockidol|月岩雕像]]、[[reference/prefabs/moonrockseed|天体宝球]]、[[reference/prefabs/moonrocknugget|月岩]]、[[index/reference/prefabs/moon-island-index|月岛主题索引]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
