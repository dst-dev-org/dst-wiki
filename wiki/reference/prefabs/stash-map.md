---
title: "海盗地图（stash_map）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "海盗船长持有的 READ 一次性地图：向 piratespawner 的当前海盗藏身处（pirate_stash）推图钉并揭示区域——读图只是触发藏身处惰性创建的调用方之一；普通森林读者（有 player_classified）才走揭图，无组件 shard 报 NOT_FOUND、无 classified 调用者报 NO_MAP，两种失败经 READ 动作入口读后仍扣页（直接调用组件不扣）；与瓶中信链无关。"
aliases: ["stash_map", "海盗地图", "藏宝图", "海盗藏宝图", "Pirate Map", "Stash Map"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stash_map.lua", "components/mapspotrevealer.lua", "components/piratespawner.lua", "components/inventory.lua", "prefabs/primemate.lua", "stategraphs/SGprimemate.lua", "prefabs/pirate_stash.lua", "messagebottletreasures.lua", "actions.lua", "languages/chinese_s.po", "speech_wilson.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 海盗地图（stash_map）

## 快速判断

- 职责与适用：一次性 READ 物品，揭示"当前海盗藏身处"（`pirate_stash`）的位置；只想给一次性地图类物品接揭示行为时，机制本体在 [[reference/components/mapspotrevealer]]，本页写海盗链的差异与获取。[工厂](../../../raw/current/scripts/prefabs/stash_map.lua#L19-L66)
- 优先使用：藏宝图类行为复用 `mapspotrevealer`＋`SetGetTargetFn`＋`postreveal` 两件套（本页[机制](#机制)）；要改揭示点只换 `getrevealtargetpos`。
- 重要副作用：经 READ 动作入口读时**无论成功与否**都从堆叠抽 1 移除（该入口在 `RevealMap` 返回后无条件调 `postreveal`，不按返回值分流；直接调用组件 `RevealMap` 不执行 `postreveal`、不扣页）。失败分两段：**取目标段**——所在 shard 没有 `piratespawner` 组件时 `getrevealtargetpos` 返回 `STASH_MAP_NOT_FOUND`（如洞穴）；**揭图段**——已取得位置但调用者没有 `player_classified` 时 `RevealMap` 返回 `NO_MAP`。普通森林玩家（有 classified）才必走揭图成功。可燃、可作祟弹开、可在制图师桌擦回莎纸。[消费](../../../raw/current/scripts/prefabs/stash_map.lua#L51-L53)、[动作](../../../raw/current/scripts/actions.lua#L3274-L3279)、[NO_MAP 分支](../../../raw/current/scripts/components/mapspotrevealer.lua#L38-L64)
- 修改边界：`piratespawner` 的海盗船袭击调度、`pirate_stash` 战利品表与 `primemate` AI 不展开（源码入口见导航）；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `stash_map` | `fn`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics`、bank/build `stash_map`、`cattoy` 标签、浮水、拾取音 `paper` → 主模拟 `erasablepaper`／`inspectable`／`inventoryitem`／`tradable`／`mapspotrevealer`／`stackable`（40）／`fuel`＋小燃＋传播＋作祟弹开 | 单注册。prefab 本体只加 `cattoy`；`mapspotrevealer` 标签由组件构造时补挂，供动作系统识别。[工厂](../../../raw/current/scripts/prefabs/stash_map.lua#L19-L66)、[标签来源](../../../raw/current/scripts/components/mapspotrevealer.lua#L5) |

## 机制

`getrevealtargetpos` 首查 `TheWorld.components.piratespawner` 与其 `GetCurrentStash()`（[目标函数](../../../raw/current/scripts/prefabs/stash_map.lua#L6-L12)）。`GetCurrentStash` 是惰性生成：还没有藏身处时按 `FindStashLocation` 落 `pirate_stash` 实体并立即生成其战利品，**永不返回 nil**（[生成](../../../raw/current/scripts/components/piratespawner.lua#L621-L630)）——但**读图只是触发惰性创建的调用方之一**：海盗船消失的收编流程（`OnPirateBoatVanish`→`SendLootToStash`→`GetCurrentStash`，[L92-L106](../../../raw/current/scripts/components/piratespawner.lua#L93-L106)、[L46-L48](../../../raw/current/scripts/components/piratespawner.lua#L46-L47)）同样会创建藏身处，首次阅读未必是首次生成。取到目标后 `RevealMap` 还要求调用者有 `player_classified` 才推图钉并揭示（[NO_MAP 分支](../../../raw/current/scripts/components/mapspotrevealer.lua#L52-L64)）——普通森林玩家有 classified 必成功；无 classified 的脚本调用者取得坐标也在揭图段失败（`false, "NO_MAP"`）。取目标段的失败分支 `false, "STASH_MAP_NOT_FOUND"` 只在所在 shard 没有该组件时到达（`piratespawner` 仅由 `forest.lua#L649` 无条件挂载，`cave.lua` 无），此时 READ 失败并按 doer 台词表报错（如 [wilson](../../../raw/current/scripts/speech_wilson.lua#L440)）。与 `messagebottle` 不同，本页**未设** `SetPreRevealFn`，没有"已读过只给便签"之类的拦截分支：READ 一律尝试揭示（动作串由 `ACTIONS.TEACH.strfn` 标成 READ，执行在 `ACTIONS.TEACH.fn` 的 `mapspotrevealer` 分支），该分支在 `RevealMap` 之后无条件执行 `postreveal`，即 `stackable:Get():Remove()`——不按返回值分流，地图永远按次消费；直接调用组件 `RevealMap` 不经过该分支、不扣页。[接线](../../../raw/current/scripts/prefabs/stash_map.lua#L49-L53)、[动作串](../../../raw/current/scripts/actions.lua#L3250-L3259)、[动作集成](../../../raw/current/scripts/actions.lua#L3274-L3279)

藏身处 `pirate_stash` 是可挖实体：DIG 后按槽位把内部战利品逐个弹出并自毁（[OnDigged](../../../raw/current/scripts/prefabs/pirate_stash.lua#L50-L62)）。

**获取与销毁**：`piratespawner.spawnpirateship` 生成海盗船时，船长 `prime_mate` 的物品栏里放一张 `stash_map`，并打上 `personal_possession` 标签（[发图](../../../raw/current/scripts/components/piratespawner.lua#L316-L318)）。玩家获得手段是击杀船长——死亡掉落来自 `inventory` 组件构造时默认注册的 death 监听（[注册](../../../raw/current/scripts/components/inventory.lua#L59-L60)→[回调](../../../raw/current/scripts/components/inventory.lua#L4-L8) `DropEverything(true)`），`DropItem` 推 `dropitem` 事件（[推送](../../../raw/current/scripts/components/inventory.lua#L749)）触发船长 `OnDropItem` 摘掉 `personal_possession`，使地图成为正常可拾物品（[摘标](../../../raw/current/scripts/prefabs/primemate.lua#L116-L120)）；船长沉水／潜水走 `SGprimemate` 的水路 handler，同样 `DropEverything(true)`（[沉水](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L40-L49)、[潜水](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L253-L254)）。反过来，海盗撤退／船消失时，`piratespawner` 对船上物品收编进藏身处，但 `personal_possession` 且非 `irreplaceable` 的物品**直接移除**——地图随船长跑路而销毁，不会进藏身处（[清理](../../../raw/current/scripts/components/piratespawner.lua#L22-L39)）。无配方（`recipes.lua` 全表 0 命中）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`mapspotrevealer` | `SetGetTargetFn` 给藏身处坐标；`postreveal` 消费一页 | 仅主模拟；揭示与客户端图钉机制归组件页 | [[reference/components/mapspotrevealer]]；[接线](../../../raw/current/scripts/prefabs/stash_map.lua#L49-L53) |
| API／数据：`piratespawner`（世界组件） | 目标点来源与藏身处惰性生成；读图与海盗船消失收编都是创建触发方 | 服务端世界组件；袭击调度不在本页 | 见 [[reference/components/piratespawner|海盗生成器]]；[取藏身处](../../../raw/current/scripts/components/piratespawner.lua#L621-L628)、[收编触发](../../../raw/current/scripts/components/piratespawner.lua#L46-L47) |
| 关联 Prefab：`pirate_stash` | 揭示目标；挖开取战利品 | 由 `GetCurrentStash` 惰性生成——读图或海盗船消失收编都可能是首次触发 | [[reference/prefabs/pirate_stash#藏宝点的生成与位置|海盗宝藏]]、[挖掘](../../../raw/current/scripts/prefabs/pirate_stash.lua#L50-L62) |
| 关联 Prefab：`prime_mate` | 持图船长；击杀后掉落获得 | 海盗船袭击时生成；`personal_possession` 语义见[机制](#机制) | 见 [[reference/prefabs/powder-monkeys#海盗船派生与大副发令|海盗船派生与大副发令]]；[掉落](../../../raw/current/scripts/prefabs/primemate.lua#L372-L373) |
| 组件：`erasablepaper`／`burnable`／`propagator`／`hauntable`／`fuel` | 擦回莎纸、可燃可传火、作祟只弹开、燃料 15 | 仅主模拟；擦除宿主同 [[reference/prefabs/scrapbook-page#关联机制导航]] | [[reference/components/erasablepaper]]；[组件段](../../../raw/current/scripts/prefabs/stash_map.lua#L44-L63) |
| 关联 Prefab：`messagebottle` 系 | **无生成/数据交集**：`stash_map` 不在瓶中信宝藏数据 `messagebottletreasures.lua` 内，也不由 `messagebottlemanager` 给出 | 两条藏宝链并行 | [[reference/prefabs/utility-and-throwables]]；[宝藏数据](../../../raw/current/scripts/messagebottletreasures.lua#L42-L145) |
| 资源：`anim/stash_map.zip` | bank/build `stash_map`，动画 `idle` | 单注册 | [声明](../../../raw/current/scripts/prefabs/stash_map.lua#L1-L3)、[设置](../../../raw/current/scripts/prefabs/stash_map.lua#L28-L30) |

## 常见陷阱与限制

- **分诊勘误：stash_map 不是瓶中信宝藏图。** 它是海盗袭击链（`piratespawner` → `prime_mate` → 击杀掉落）的一次性地图；瓶中信的显影走 `messagebottlemanager`，两者共享的只有"都用 `mapspotrevealer` 组件"这一层，瓶中信口径见 [[reference/prefabs/utility-and-throwables]]（检索记录：`messagebottletreasures.lua` 全文无 `stash_map` 条目）。[宝藏数据](../../../raw/current/scripts/messagebottletreasures.lua#L42-L145)
- **经 READ 动作入口读失败也消耗，失败分两段**：`postreveal` 在该动作入口内于 `RevealMap` 返回后无条件执行、不按返回值分流（直接调用组件不扣页）。按调用者分三种情形：**洞穴**（shard 无 `piratespawner` 组件）——取目标段返回 `STASH_MAP_NOT_FOUND`、报错台词仍扣一页；**普通森林玩家**（有 `player_classified`）——取到坐标即推图钉并揭示，必成功；**无 `player_classified` 的脚本调用者**——取得坐标后在揭图段返回 `NO_MAP`、同样扣一页。不存在"森林里读图必成功"的无条件断言——那只对有 classified 的玩家成立。[动作](../../../raw/current/scripts/actions.lua#L3274-L3279)、[NO_MAP 分支](../../../raw/current/scripts/components/mapspotrevealer.lua#L52-L64)、组件口径见 [[reference/components/mapspotrevealer#常见陷阱与限制]]
- **地图会随海盗撤退销毁**：不要写"船长死后图必到手"——只有击杀掉落这一条稳定路径；逃跑/消失路径会把图直接移除。[清理](../../../raw/current/scripts/components/piratespawner.lua#L22-L39)
- **官方名**：`STASH_MAP`＝"Pirate Map"／海盗地图；"藏宝图"是俗称（`msgctxt "STRINGS.NAMES.STASH_MAP"`）。[po](../../../raw/current/scripts/languages/chinese_s.po#L352820-L352822)

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对海盗宝藏主体入口，以及读图找不到藏宝点时的威尔逊台词。

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `stash_map.lua` 全文、`mapspotrevealer.lua`（tag/RevealMap）、`piratespawner.lua` 的物品清理／发图／取藏身处三段、`primemate.lua` 掉落与摘标、`inventory.lua` 的 death 监听与 dropitem、`SGprimemate.lua` 水路 handler、`pirate_stash.lua` 挖掘段、TEACH 动作与 `messagebottletreasures.lua` 全文（负向检索 `stash_map` 0 命中）；配方缺席按全表检索确认。
- 2026-11-12 内部检视（RV3）修订：R3 死亡掉落归因改 `inventory` 组件默认 death 监听（原引 SGprimemate 实为沉水 handler，水路另句保留）；R4 `STASH_MAP_NOT_FOUND` 条件改为"shard 无 piratespawner 组件（如洞穴）"，森林读图必成。未覆盖：`FindStashLocation` 选点细节、海盗袭击触发节奏、`pirate_stash` 战利品表内容。
- 游戏运行：未运行。
- 结构检查：未执行（待主代理验收时按需运行）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
