---
title: "海星与海星陷阱（trap_starfish、dug_trap_starfish）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "月球岛的环境陷阱海星（trap_starfish）与其挖起件海星陷阱（dug_trap_starfish）：常驻 AOE 地雷，0.1 秒周期扫触发，8 帧后对半径 1.4 内带 _combat、monster/character/animal 三类之一且可被打的目标一拍 60 点伤害输入（敌我不分：玩家与敌怪都挨打，海星自身和缺三类标签的实体不算），咬合后约 60±2 秒自动复位；唯一回收方式是铲子挖起，部署挖起件会得到一枚已咬合的陷阱。"
aliases: ["trap_starfish", "dug_trap_starfish", "海星", "海星陷阱", "Anenemy", "Anenemy Trap", "海星地雷", "dug_trap_starfish_placer"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_starfish.lua", "components/mine.lua", "componentactions.lua", "components/playercontroller.lua", "components/birdspawner.lua", "entityreplica.lua", "prefabs/player_common.lua", "entityscript.lua", "simutil.lua", "components/combat.lua", "components/inventoryitemtemperature.lua", "components/hauntable.lua", "map/forest_map.lua", "map/customize.lua", "map/terrain.lua", "map/rooms/forest/terrain_moonisland.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海星与海星陷阱（trap_starfish、dug_trap_starfish）

## 快速判断

- 职责与适用：`trap_starfish`（官方简中名"海星"，[po L353350-L353352](../../../raw/current/scripts/languages/chinese_s.po#L353350-L353352)）是月球岛**常驻环境陷阱**（世界生成摆放，玩家走近会被咬）；`dug_trap_starfish`（官方简中名"海星陷阱"，[po L345105-L345107](../../../raw/current/scripts/languages/chinese_s.po#L345105-L345107)）是挖起件——铲子挖起后可堆叠携带、再部署。两者共用同一文件与 mine 组件触发协议。
- 优先使用：改触发节奏／复位调度 → [[reference/components/mine]]；做"挖起再部署"的同款流程对照 B04-R 移植件口径（`dug_` 前缀＋deployable 再部署，本页[部署即咬合](#常见陷阱与限制)是与移植件的差异点）。
- 重要副作用：咬合对半径 1.4 内过双份筛选的目标交 `combat:GetAttacked(inst, 60)`（60 是伤害输入值，继续走受伤方护甲等结算）：合法＝带 `_combat`、monster/character/animal 至少一类、可见、未死亡且可被打——玩家与敌怪都算（敌我不分）；消耗品陷阱——咬合不可手动复位，只能挖起重来；海星上不会落鸟（`birdblocker`）。
- 修改边界：只覆盖本文件 3 个注册（海星本体、挖起件、`dug_trap_starfish_placer`，[L277-L279](../../../raw/current/scripts/prefabs/trap_starfish.lua#L277-L279)）；mine 组件内部的睡眠降频、存读细节归组件页。未运行游戏。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_starfish` | `trap_starfish()`：Transform／AnimState／SoundEmitter／MiniMap（图标 `star_trap.png`）／Network → bank=build=`star_trap`、循环 `idle` → `SetDeploySmartRadius` → pristine 标签 `trap`＋`trapdamage`＋`birdblocker`＋`wet`（[L172-L175](../../../raw/current/scripts/prefabs/trap_starfish.lua#L172-L175)）→ 主模拟：`inspectable`（`nameoverride = "TRAP_STARFISH"`、咬合时状态 CLOSED）、`lootdropper`（空表，挖起走专用回调）、`workable`（DIG ×1，完成即挖起）、`hauntable`（值 `HAUNT_TINY` 但**未设 onhaunt 回调**）、`mine`（半径 1.4、`SetAlignment(nil)` 不排除玩家、不可复用）→ 构造尾 `reset(inst)` 直接进入待发状态（[L198-L207](../../../raw/current/scripts/prefabs/trap_starfish.lua#L198-L207)） | 世界实体（不可入包）；`scrapbook_damage = 60`。**触发扫描与伤害扫描用两份不同的标签表**，见下节。 |
| `dug_trap_starfish` | `dug_trap_starfish()`：InventoryPhysics → bank=build=`star_trap`、动画 `inactive` → `MakeInventoryFloatable("med")` → 主模拟：`inspectable`（同 `nameoverride`）、`inventoryitem`（`InheritMoisture(100, true)` 继承湿度）、`stackable`（10）、`deployable`（`ondeploy = on_deploy`）（[L262-L272](../../../raw/current/scripts/prefabs/trap_starfish.lua#L262-L272)） | 物品；无 `wet` 标签、无小地图；部署动作字符串走 `trap` 标签缺失的默认——本件无 `trap` 标签，动作串 GENERIC。 |
| `dug_trap_starfish_placer` | `MakePlacer(..., "star_trap", "star_trap", "trap_idle")`（[L279](../../../raw/current/scripts/prefabs/trap_starfish.lua#L277-L279)） | 放置预览直接播咬合姿态动画。 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`mine` | 触发协议全交给组件：`SetTestTimeFn` 返回 0.1 秒（BASE 0.1＋VARIANCE 0），`SetReusable(false)` 打 `mine_not_reusable` 标签；`SetAlignment(nil)`——组件不追加排除标签，玩家也会踩响 | 主模拟；实体睡眠时组件把检测降频到 10 秒一查（[mine.lua L166-L169](../../../raw/current/scripts/components/mine.lua#L166-L169)），醒来恢复 | [mine 配置](../../../raw/current/scripts/prefabs/trap_starfish.lua#L198-L207)、[测试周期](../../../raw/current/scripts/components/mine.lua#L155-L156)；[[reference/components/mine]] |
| API／数据：两份目标筛选表 | **触发**（组件 `MineTest`→`FindEntity`，找 1 个即炸）用组件默认表：须 `_combat`、oneof `monster`/`character`/`animal`，排除 `notraptrigger`/`flying`/`ghost`/`playerghost`/`spawnprotection`，`FindEntity` 内筛可见、默认回调查未死亡与 `CanBeAttacked`；**伤害**（本文件 `do_snap`→`FindEntities` AOE）用文件内表：同样须 `_combat`＋oneof 三类之一，排除表**没有 `spawnprotection`**，代码内同样要求 `entity:IsVisible()`、未死亡、`CanBeAttacked`，命中者交 `combat:GetAttacked(inst, 60)` 继续结算——**两端都要求可见且可被攻击**，两份排除标签表的差异只在 `spawnprotection` | 触发只挑一个目标引爆炸弹，伤害是独立 AOE——两份表的差异只在出生保护；进入伤害候选仍要过共同条件 | [FindEntity 可见筛选](../../../raw/current/scripts/simutil.lua#L31-L42)、[触发回调](../../../raw/current/scripts/components/mine.lua#L1-L29)、[文件内表](../../../raw/current/scripts/prefabs/trap_starfish.lua#L34-L40)、[AOE 扫描](../../../raw/current/scripts/prefabs/trap_starfish.lua#L42-L53) |
| API／数据：咬合与复位 | 咬合：播 `trap`＋`trap_idle`，8 帧后 `do_snap` 结算 AOE `GetAttacked(inst, 60)`；同时 `start_reset_task` 排 `GetRandomWithVariance(60, 2)` 秒后 `mine:Reset()` 重新待发 | 60±2 秒取自 `STARFISH_TRAP_NOTDAY_RESET`（2×seg_time±2，[tuning.lua L3843-L3852](../../../raw/current/scripts/tuning.lua#L3843-L3852)）；该键名里的 NOTDAY 是遗留命名，本文件无条件使用，无昼夜分支 | [咬合排程](../../../raw/current/scripts/prefabs/trap_starfish.lua#L74-L85)、[复位任务](../../../raw/current/scripts/prefabs/trap_starfish.lua#L65-L71) |
| API／动作：回收与再部署 | 挖起：DIG 完成 → `on_deactivate` → 掉 `dug_trap_starfish`＋Remove（[L110-L114](../../../raw/current/scripts/prefabs/trap_starfish.lua#L110-L114)）；`mine_not_reusable` 使右键复位动作与 `RESETMINE` 都不可用（[componentactions.lua L628-L629](../../../raw/current/scripts/componentactions.lua#L628-L629)、[playercontroller.lua L2037](../../../raw/current/scripts/components/playercontroller.lua#L2037)） | 部署：`on_deploy` 生成新 `trap_starfish` 并立即 `mine:Spring()`——落点是**已咬合**态，约 60±2 秒后才重新待发（[L221-L226](../../../raw/current/scripts/prefabs/trap_starfish.lua#L221-L226)） | 挖起件无锤拆路径；作祟侧见下方陷阱条目 |
| API／数据：存读 | `mine:OnSave` 记 sprung/inactive；本文件另存未完成的复位倒计时 `reset_task_time_remaining`，读档取消组件默认重排、按剩余时间续排 | 咬合中存档 → 读档后剩余复位时间连续（[on_save](../../../raw/current/scripts/prefabs/trap_starfish.lua#L132-L135)、[on_load 续排](../../../raw/current/scripts/prefabs/trap_starfish.lua#L141-L149)） | [[reference/components/mine]] |
| 世界生成 | 月球岛房间摆布：`MoonIsland_IslandShard`（陨石海岸，权重 1.0）、`MoonIsland_Beach`（卵石滩，0.75）；瓦片门禁只允许卵石滩／沼泽（`OnlyAllow`）；世界设置键 `moon_starfish` 经 `TRANSLATE_TO_PREFABS` 映射到本 prefab，非 default 时按倍率缩放；旧存档由 `retrofit_moonisland_small/medium` 静态布局直摆 | 生成在海星滩格上；世界设置调倍率不改房间 | [IslandShard](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L14)、[Beach](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L43)、[瓦片门禁](../../../raw/current/scripts/map/terrain.lua#L114)、[设置键](../../../raw/current/scripts/map/customize.lua#L385)、[翻译分支](../../../raw/current/scripts/map/forest_map.lua#L285-L286)、[映射表](../../../raw/current/scripts/map/forest_map.lua#L242)、[retrofit 直摆](../../../raw/current/scripts/map/static_layouts/retrofit_moonisland_small.lua#L922) |
| 消费端：`birdblocker` | 鸟类生成器把带该标签的实体视为落点阻挡 | 全部鸟类；无昼夜门禁 | [BIRDBLOCKER_TAGS](../../../raw/current/scripts/components/birdspawner.lua#L461) |

## 典型接入

### 挖起—携带—再部署的一次性地雷链

- 前提与选择：需要"环境里常驻、可挖走搬运、部署有代价（落地即咬合不能立刻生效）"的陷阱时复刻本链：本体不可入包、专用 `dug_` 物品承接搬运，`on_deploy` 生成新本体并 `Spring()` 而非复用原实体。
- 生效与撤销：部署产物与挖起件是两个独立实体（不是形态切换）；本体一生只有"待发→咬合→自动复位"循环，唯一退出方式是挖起（掉 `dug_` 件）；存档连续跟踪复位倒计时。
- 原版依据：下列为改写展示节选（非逐字源码，行号为核验依据）。

```text
待发   构造/复位后 mine 每 0.1 秒 FindEntity（组件默认筛选，含 spawnprotection 排除）
       首查延迟 0.9~1.0 秒；睡眠期降频 10 秒
咬合   Explode：issprung=true、minesprung 标签、停止检测
       → 播 trap 动画，8 帧（≈0.27 秒，FRAMES=1/30）后 do_snap：
         FindEntities 半径 1.4（文件内表：_combat＋三类之一，无 spawnprotection）
         → 逐个过可见/未死亡/可被打 → GetAttacked(inst, 60)
       → 排 60±2 秒复位任务（存档记剩余时间）
复位   mine:Reset() → 重新待发（GetStatus CLOSED 期间检视为咬合态）
回收   铲子 DIG ×1 → 掉 dug_trap_starfish（海星陷阱）→ Remove
再部署 on_deploy：SpawnPrefab 新本体 → trap_idle 动画 → mine:Spring()（已咬合态）
       → 约 60±2 秒后才重新待发，不会咬部署者
```

- 调整与验证：伤害 60、半径 1.4、周期 0.1、复位 60±2 全在 TUNING；想改"部署即待发"，把 `on_deploy` 里的 `Spring()` 换成 `Reset()` 即可（但原版注释明确是防咬部署者的有意设计）。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **咬合不可手动复位。** `SetReusable(false)` → `mine_not_reusable` 标签 → 右键复位不出动作（[componentactions.lua L627-L631](../../../raw/current/scripts/componentactions.lua#L627-L631)）；这和犬牙陷阱（可 `CHECKTRAP` 收回／复位）不同，海星唯一交互是挖起。`CHECKTRAP` 动作对它也不存在——那是 `trapsprung` 标签的协议，海星走 `minesprung`。
- **部署得到的是哑雷。** `on_deploy` 生成即 `Spring()`（[L221-L226](../../../raw/current/scripts/prefabs/trap_starfish.lua#L221-L226)），约 60±2 秒后才武装；把海星陷阱当"随放随用"的战斗道具会扑空——要么提前布好，要么等复位。
- **边界：触发目标与伤害目标不是同一份筛选。** 触发端额外排除 `spawnprotection`（出生保护）：该标签目标能躲过触发扫描，却仍可进入 AOE 候选（文件内表没排它），最终是否挨打还要过可见、未死亡、`CanBeAttacked` 三关；两份表都要求 `_combat`＋三类标签之一，都排除飞行／幽灵／`notraptrigger`。
- **边界：海星不会触发同类、也不会被同类咬伤。** 本体工厂不装 `combat`（组件清单 [L183-L207](../../../raw/current/scripts/prefabs/trap_starfish.lua#L183-L207) 无 combat），因此没有 `_combat` 标签——该标签在主模拟 `AddComponent("combat")` 时由 `ReplicateComponent` 按 `"_.."..组件名` 补打（[entityreplica.lua L34-L43](../../../raw/current/scripts/entityreplica.lua#L34-L43)），全库显式补打只有玩家（[player_common.lua L2556](../../../raw/current/scripts/prefabs/player_common.lua#L2556)）；而触发端必带 `_combat`（[mine.lua L8](../../../raw/current/scripts/components/mine.lua#L8)）、伤害端文件内表同样必带（[L39](../../../raw/current/scripts/prefabs/trap_starfish.lua#L39)、[L48](../../../raw/current/scripts/prefabs/trap_starfish.lua#L47-L51)），海星两条路都被过滤。**「敌我不分」指玩家与敌怪在圈内同样按完整筛选挨打**（`_combat`＋三类标签之一＋可见＋未死亡＋可被打），不是「带 `_combat` 就挨打」——缺三类标签的实体与被可见性筛掉的隐形对象两边都不算，也不含海星自身。
- **边界：`wet` 是恒湿标记。** 本体 pristine 打 `wet`（[L175](../../../raw/current/scripts/prefabs/trap_starfish.lua#L172-L175)）：`GetWetMultiplier`／`GetIsWet` 对带该标签的实体直接按全湿结算（[entityscript.lua L770-L773](../../../raw/current/scripts/entityscript.lua#L770-L773)、[L794-L797](../../../raw/current/scripts/entityscript.lua#L794-L797)）——受电击伤害取全湿倍率（[combat.lua L1209](../../../raw/current/scripts/components/combat.lua#L1209)）、物品受热打折（[inventoryitemtemperature.lua L260](../../../raw/current/scripts/components/inventoryitemtemperature.lua#L260)），与鲨鱼／鱼人等水生恒湿实体同用法；不是防水，也没有任何浇灭交互。
- **作祟无效。** `hauntable` 组件挂了、也设了 `HAUNT_TINY` 值，但没有 `SetOnHauntFn`——`DoHaunt` 对 `onhaunt == nil` 直接空返回（[hauntable.lua L82-L83](../../../raw/current/scripts/components/hauntable.lua#L82-L83)）；海星不会被作祟出任何效果，与 B10-#6 的 helper 注释案例（挂 `MakeHauntableLaunch` 才弹飞）是不同的"无效"路径。

## 验证记录

- 源码审阅：2026-11-11，steam-buildid:26474873（实读 `raw/current/BUILD.txt`）。完整读取 `prefabs/trap_starfish.lua`（279 行）与 `components/mine.lua`（230 行）；按需读取 `simutil.lua` `FindEntity`、`components/hauntable.lua` DoHaunt 段、`componentactions.lua` mine 动作段、`components/playercontroller.lua` minesprung 分支、`components/birdspawner.lua` 标签行、`entityreplica.lua` ReplicateComponent 段、`prefabs/player_common.lua` 玩家 `_combat` 行、`entityscript.lua` 两个 wet 入口及 `components/combat.lua`／`components/inventoryitemtemperature.lua` 的 wet 结算行、`map/` 六处生成入口（房间×2、瓦片门禁、设置键、翻译分支、retrofit 布局首条）、`tuning.lua` 相关键、`recipes.lua`（无配方）。对注册名全域反查：`trap_starfish` 命中注册（L277）、`map/forest_map.lua` 映射表、`map/rooms/forest/terrain_moonisland.lua` 两房间、`map/static_layouts/retrofit_moonisland_small/medium.lua`、`scrapbook_prefabs.lua` 与本文件 `on_deploy` 生成点——生成点唯一；`dug_trap_starfish` 命中注册（L278）与本文件 `on_deactivate` 掉落（唯一）；`dug_trap_starfish_placer` 命中注册（L279）。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`TRAP_STARFISH`＝"海星"（msgid "Anenemy"）、`DUG_TRAP_STARFISH`＝"海星陷阱"（msgid "Anenemy Trap"）；检视字符串经 `nameoverride = "TRAP_STARFISH"` 走同一键，`DESCRIBE.TRAP_STARFISH.CLOSED`＝"它差点吞了我！"（[po L21015-L21017](../../../raw/current/scripts/languages/chinese_s.po#L21015-L21017)）。
- 分档说明：`size_class: standard`（双注册＋mine 协议复用，触发/伤害双表差异单列）。
- 未覆盖：mine 组件睡眠降频与读档全分支（归组件页，本页只引调度行）；`wet` 消费端只核验 `GetWetMultiplier`／`GetIsWet` 两个入口及其电击（combat.lua L1209）与物品受热（inventoryitemtemperature.lua L260）两处结算，其余 `GetIsWet` 调用点未穷举；海星动画包观感；retrofit 布局全部摆点数；未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/mine|mine 组件]]（触发协议权威页）、[[reference/prefabs/houndstooth|犬牙]]（可复用地雷对照）
- [[reference/prefabs/mitegland|火腺]]（同属月球岛洞穴螨生态链的产物页）
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
