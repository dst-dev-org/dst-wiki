---
title: "基底扩展器（wagpunk_floor_kit 族）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "瓦格纳竞技场的铺地套件：合成一次给 4 枚，只能在竞技场内的海块上部署，邻接须为永久陆地（码头 MONKEY_DOCK／农田 FARMING_SOIL 豁免临时瓦片限制，且都须是陆格；是否有铺地指示点不参与门禁），部署直接把该格地图瓦片改写为 WAGSTAFF_FLOOR（无建筑实体、无地皮物品），并挪走格上的绞车目标宿主——无海位可挪时尝试打捞，无论打捞成败都移除宿主；本页覆盖 wagpunk_floor_kit.lua 全部 4 个注册与地图写入边界。"
aliases: ["wagpunk_floor_kit", "基底扩展器", "Substrate Extrapolator", "瓦格纳地板", "Wagstaff 地板", "wagpunk_floor_kit_placer", "wagpunk_floor_marker", "wagpunk_floor_placerindicator"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagpunk_floor_kit.lua", "components/wagpunk_floor_helper.lua", "components/wagpunk_arena_manager.lua", "components/map.lua", "components/deployable.lua", "components/deployhelper.lua", "components/placer.lua", "components/winchtarget.lua", "tiledefs.lua", "tilegroups.lua", "recipes.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 基底扩展器（wagpunk_floor_kit 族）

## 快速判断

- 职责与适用：`wagpunk_floor_kit`（官方简中名"基底扩展器"，英文 "Substrate Extrapolator"，[po L354264-L354267](../../../raw/current/scripts/languages/chinese_s.po#L354264-L354267)）是竞技场铺地任务的**地图瓦片改写套件**：部署一次把目标海格直接写成 `WORLD_TILES.WAGSTAFF_FLOOR` 地块（引擎地图层），不生成任何建筑或地皮实体。本页覆盖同文件 4 个注册（套件、placer、marker、放置指示点）与瓦片写入边界；竞技场完成判定归 arena manager 页。
- 优先使用：查部署条件 → [部署门禁](#注册与构造)；查瓦片语义与地皮口径 → [关联机制导航](#关联机制导航)；查竞技场格子任务 → [[reference/components/wagpunk_arena_manager]]。
- 重要副作用：部署**消耗 1 枚**（堆叠自动拆 1）并**移除该格中心的铺地指示点**；格上带 `winchtarget` 标签的宿主先尝试挪回海面（推 `teleported`），无海位则 `Salvage` 打捞——拿到物品且成功脱离原容器才原地放置并推 `on_salvaged`，**无论拿到与否都移除宿主**；TURF 态由 arena manager 生成的隐形 marker 决定竞技场原点（`IsPointInWagPunkArena` 的几何基准）。
- 修改边界：瓦片渲染／行走音效是引擎地块层（本页只写 Lua 侧写入点与 tiledefs 数据）；`CanDeployDockAtPoint` 引擎判定不展开（[[reference/prefabs/dock-kits]] 有同类边界）；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagpunk_floor_kit` | `fn`：InventoryPhysics → bank=build=`wagpunk_floor_kit`、动画 `idle` → 浮水 `("med", 0.2, 0.75)` → pristine：标签 `groundtile`＋`deploykititem`＋`usedeployspacingasoffset`、`_custom_candeploy_fn = CLIENT_CanDeployKit`（[L101-L105](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L101-L105)）→ 主模拟：`inspectable`→`inventoryitem`→`deployable`（`DEPLOYMODE.CUSTOM`＋`ondeploy`）→`stackable`（`STACK_SIZE_MEDITEM`＝20）（[L113-L125](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L113-L125)） | 物品；`groundtile` 使 DEPLOY 动作文案走地面铺设分支（[actions.lua L1648](../../../raw/current/scripts/actions.lua#L1648)），但**不走 `DEPLOYMODE.TURF`**——地皮合法性由自定义检查负责。 |
| `wagpunk_floor_kit_placer` | `MakePlacer(..., "gridplacer", "gridplacer", "anim", true, ..., PlacerPostinit)`（[L276-L279](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L276-L279)） | 网格吸附放置预览：`snap_to_tile = true`、`hide_inv_icon = false`、`oncanbuild`/`oncannotbuild` 绿红着色、`deployhelper_key = "wagpunk_floor_kit"`（[L142-L149](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L142-L149)）。 |
| `wagpunk_floor_marker` | `fn_marker`：Transform＋`CLASSIFIED` 标签、**非联网实体**；客户端创建即自删（`DoTaskInTime(0, inst.Remove)`）；主模拟 `DoTaskInTime(0, UpdateNetvars)`（[L170-L187](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L170-L187)） | 隐形竞技场原点标记：`UpdateNetvars` 每帧重试直到 `TheWorld.net.components.wagpunk_floor_helper` 就绪（组件由 forest_network 装配，[L20](../../../raw/current/scripts/prefabs/forest_network.lua#L20)）再 `TryToSetMarker`——首个标记生效、冲突标记被移除（[helper L97-L109](../../../raw/current/scripts/components/wagpunk_floor_helper.lua#L97-L109)）。唯一生成方是 arena manager（TURF 态，[L1119](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1119)）。 |
| `wagpunk_floor_placerindicator` | `fn_placerindicator`：Transform＋Network、标签 `CLASSIFIED`＋`wagpunk_floor_placerindicator` → 非专用端加 `deployhelper`（keyfilter `wagpunk_floor_kit`、`onenablehelper` 生成 OnGround 半透明地面贴花）→ 主模拟存读旋转角（[L221-L274](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L221-L274)） | 可见的"待铺格"指示实体：arena manager 按 TILESPOTS 76 格批量生成（[L1120](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1119-L1120)、[坐标表 L4-L81](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L4-L81)），贴花用 `wagpunk_floor_kit_placer` bank 的 `anim` 动画铺在背景层（[L196-L219](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L196-L219)）。 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`deployable` | `DEPLOYMODE.CUSTOM` → `CanDeploy` 调 `_custom_candeploy_fn`；客户端预览与服务端 `Deployable:Deploy` 同检；无 `keep_in_inventory`，DEPLOY 动作先拆 1 枚再执行 | 每次部署消耗 1 枚、余堆留背包 | [[reference/components/deployable]]；[CUSTOM 分支](../../../raw/current/scripts/components/deployable.lua#L123-L125)、[Deploy](../../../raw/current/scripts/components/deployable.lua#L132-L147) |
| 组件：`stackable` | `maxsize = TUNING.STACK_SIZE_MEDITEM`（20）；配方一次给 4 枚 | 主模拟 | [[reference/components/stackable]]；[接线](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L124-L125)、[常量](../../../raw/current/scripts/tuning.lua#L82) |
| 组件：`deployhelper`（指示点上） | placer 触发 `TriggerDeployHelpers`（半径 64）时在指示点显示地面贴花提示 | 仅非专用端 | [[reference/components/deployhelper]]；[触发点](../../../raw/current/scripts/components/placer.lua#L535) |
| API／数据：竞技场几何门禁 | `CLIENT_CanDeployKit` 五连检：①`IsPointInWagPunkArena`（`wagpunk_floor_helper` net 同步的三矩形判定）；②不在 0.02 厚度边界带内（注释：挡 `<` 对 `<=` 的瓦片边缘外溢）；③目标格必须是海洋瓦片；④存在永久陆地或豁免瓦片（`MONKEY_DOCK`／`FARMING_SOIL`，均须是陆格）邻接；⑤以**格心**做最后的 `CanDeployDockAtPoint`（[L10-L33](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L10-L33)）。**是否有铺地指示点不参与门禁**——与底座套装的"半径 4 内必须有指示点"分开 | 邻接过滤 `IsPermanentOrDockFilterFn`＝陆格且非临时瓦片（临时瓦片表 `GROUND_ISTEMPTILE`，[tilegroups.lua L63-L68](../../../raw/current/scripts/tilegroups.lua#L63-L68)）；显式豁免 `FARMING_SOIL` 与 `MONKEY_DOCK`（[L6-L8](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L6-L8)），其余临时瓦片（`ROPE_BRIDGE`/`OCEAN_ICE`/`CHARLIE_VINE`/`LUNAR_MARSH`/`SHADOW_MARSH`/`RIFT_MOON`）不算邻接 | [Map 转发](../../../raw/current/scripts/components/map.lua#L1495-L1502)、[[reference/components/wagpunk_floor_helper]]、[[reference/prefabs/wagboss-constructionsite|底座套装门禁]] |
| API／数据：瓦片写入 | `on_deploy`：`map:SetTile(tile_x, tile_y, WORLD_TILES.WAGSTAFF_FLOOR)`（`SetTile` Lua 包装还会推 `onterraform`，[map.lua L3-L8](../../../raw/current/scripts/components/map.lua#L3-L8)）→ 消耗 1 枚 → 移除格心半径 1 内指示点 → 处理 `winchtarget` 实体 → `PushEvent("ms_wagpunk_floor_kit_deployed")` | 主模拟；事件消费＝arena manager `CheckTurfCompletion`（[L1855](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1855)） | [on_deploy](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L36-L82)、[完成校验](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L796-L807) |
| 关联 Prefab：`winchtarget` 宿主 | 格上绞车目标宿主先试 `GetNearbyOceanPointFromXZ(半径 10)` 挪走＋`splash_sink`＋推 `teleported`；无海位则 `Salvage()`——返回物品且成功脱离原容器（held 时 `RemoveFromOwner`）才原地放置并推 `on_salvaged`，**无论拿到物品与否都移除原宿主**（注释：永久格下掩埋物将不可获取） | 主模拟 | [[reference/components/winchtarget]]；[处理段](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L54-L79) |
| 关联 Prefab：`splash_sink` | 挪移成功时在同点生成的水花 FX | 表现层，FX 归既有页 | [[reference/prefabs/splash_sink]]；[生成点](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L63-L64) |
| 资源：ANIM `wagpunk_floor_kit.zip`；配方 | bank＝build＝`wagpunk_floor_kit`、动画 `idle`（物品）与 `anim`（贴花）；图标 `INV_IMAGE` | 配方＝切割石 1＋废料 1 → `numtogive = 4`，`TECH.WAGPUNK_WORKSTATION_TWO`（[recipes.lua L1019](../../../raw/current/scripts/recipes.lua#L1019)）；竞技场 TURF 态由工作台教学（[L1122](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1119-L1123)） | [assets](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L1-L4) |

## 典型接入

### 直接改写地图瓦片的一次性铺装（对照地皮物品）

- 前提与选择：需要"部署即改变地块本身（可行走陆地扩展）"时，走 `SetTile` 而非生成 `turf_*` 物品实体：套件在 `ondeploy` 里算出瓦片坐标直接写入，产物是地图层状态而非可拾取对象。与 40 个 `turfs.lua` 地皮的差异：WAGSTAFF_FLOOR **没有地皮物品**、`cannotbedug`＋`hard`、无法被铲起（[tiledefs L1233-L1249](../../../raw/current/scripts/tiledefs.lua#L1233-L1249)）；地皮口径见 [[reference/prefabs/turfs]]。
- 生效与撤销：写入后该格立即按 tiledefs 生效（行走音 `walk_wagdock`、小地图 `mini_woodfloor_noise`）；Lua 侧无撤销入口——原版不提供"拆 WAGSTAFF_FLOOR 还原海洋"，只有竞技场完成判定消费它。
- 原版依据：`on_deploy` 全序列（[L36-L82](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L36-L82)）。

```text
部署（DEPLOYMODE.CUSTOM，检查两端同走 CLIENT_CanDeployKit）
  ①竞技场内 → ②非 0.02 边界带 → ③目标格为海
  → ④有永久陆地或豁免瓦片(码头/农田)邻格 → ⑤以格心 CanDeployDockAtPoint
写入  map:SetTile(tx, ty, WAGSTAFF_FLOOR)（包装推 onterraform）
消耗  Inventory:RemoveItem 拆出的 1 枚 → stackable:Get():Remove()
清理  移除格心半径 1 内 wagpunk_floor_placerindicator
搬迁  格上 winchtarget 宿主：挪海(半径10)+splash_sink+teleported
      → 无海位则 Salvage（拿到物品且脱原容器才原地放置+on_salvaged）
      → 无论拿到物品与否都移除宿主
广播  ms_wagpunk_floor_kit_deployed → arena manager 逐格校验 76 个 TILESPOTS
```

- 调整与验证：完成判定逐个比较 `TILESPOTS` 的 76 个已列坐标（每格须已是 WAGSTAFF_FLOOR）全部达标才 `TurfCompleted`（[CheckTurfCompletion](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L796-L807)）；**76 个任务格均需新铺且每枚用在任务格时，需 76 枚＝19 次合成**（配方一次 4 枚）——铺到任务格之外的格不推进判定。示例为展示节选（非逐字源码），未在游戏内执行。

## 常见陷阱与限制

- **误区：这是地皮（turf）物品。** 虽带 `groundtile` 标签，但不在 `turfs.lua` 的 40 个注册内，也不产生可堆叠地皮物品；部署对象是引擎瓦片本身（[[reference/prefabs/turfs|地皮页]]已把本页列为界外）。
- **边界：只能铺在竞技场内的海格上。** 范围由 marker 经 `wagpunk_floor_helper` 的 net 变量广播；marker 未生成（`arena_active` 假）时一切部署被拒。0.02 边界带是刻意的拒止（瓦片边缘 `<` 与 `<=` 的溢出），不是浮点误差（[注释](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L16-L19)）。
- **边界：marker 是"先到先得"的原点。** `TryToSetMarker` 遇已有标记直接移除新标记；marker 被移除时 `arena_active` 清零、竞技场几何随之失效（[helper 冲突保护](../../../raw/current/scripts/components/wagpunk_floor_helper.lua#L97-L109)、[OnRemove](../../../raw/current/scripts/components/wagpunk_floor_helper.lua#L90-L95)）。marker 仅主模拟存在、客户端不可见。
- **边界：实体循环只处置 winchtarget，指示点清理在其之前。** 部署先改瓦片并消耗 1 枚，再移除格心半径 1 内的铺地指示点，**最后**才扫描格上实体——该循环只对带 `winchtarget` 标签的宿主挪海或打捞（打捞是尝试：拿到物品且脱离原容器才落地，宿主无论如何移除，[L54-L79](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L54-L79)）；其余实体（含玩家）不做处理、原地留在格上，只是脚下格子变成陆地。
- **无作祟、无燃烧、无新鲜度。** 套件未挂 `hauntable`/`burnable`/`perishable`（同批反例 B10-#6 口径；B17 台账同页参照）。

## 验证记录

- 源码审阅：2026-11-12，steam-buildid:26474873。通读 `prefabs/wagpunk_floor_kit.lua`（279 行）与 `components/wagpunk_floor_helper.lua`（110 行）；按需核对 `map.lua` 转发与 `CanDeployDockAtPoint` 入口、`tilegroups.lua` 临时瓦片组、`tiledefs.lua` WAGSTAFF_FLOOR 定义、`tilemanager.lua` `GROUND_ISTEMPTILE` 装配、`arena_manager.lua` TILESPOTS/状态机/事件、`deployable.lua`/`deployhelper.lua`/`placer.lua`、`recipes.lua`/`tuning.lua`/`constants.lua` 相关键。
- 否定断言检索：`wagpunk_floor_kit` 无 SpawnPrefab 生成点（只有配方、`recipes_filter.lua` 过滤表、scrapbook 元数据、arena manager 教学）；`wagpunk_floor_marker`／`wagpunk_floor_placerindicator` 生成点仅 arena manager 两处（[L1119](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1119)、[L1120](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1120)）；`map/` 静态布局对本组 0 命中（B15 反例已执行）。负面结论已排除 `prefabs` 依赖表声明与注册清单命中（B17 反例口径）。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`NAMES.WAGPUNK_FLOOR_KIT`＝"基底扩展器"（msgid "Substrate Extrapolator"，锚点见快速判断）。marker 与 placerindicator 无 NAMES 键（内部对象，[名称目录](../../../wiki/assets/prefab-names.csv)同记录）。
- 未覆盖：`CanDeployDockAtPoint` 与瓦片写入的引擎侧实现（Lua 域只见包装）；竞技场贴花的逐帧表现；瓦格纳竞技场任务线全貌（归 [[reference/components/wagpunk_arena_manager]]）；未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/wagboss-constructionsite|战争瓦器人底座与建造套件]]（B18 部署包口径主章节）、[[reference/prefabs/wagpunk-bits|废料]]（配方原料）
- [[reference/components/wagpunk_floor_helper]]、[[reference/components/wagpunk_arena_manager]]、[[reference/components/winchtarget]]、[[reference/prefabs/turfs|地皮]]、[[reference/prefabs/dock-kits|码头套装]]
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
