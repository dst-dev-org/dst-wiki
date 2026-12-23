---
title: "码头套装与码头桩（dock_kit／dock_woodposts_item）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "码头套装把海面地块换成 MONKEY_DOCK 并检查连通，码头桩套装部署装饰结构。含新世界与旧档补岛的码头注册器、月亮码头女王蓝图解锁，以及码头和绳桥共用的损伤贴片与木质修复入口 dock_damage。"
aliases: ["dock_kit", "dock_tile_registrator", "dock_woodposts", "dock_woodposts_item", "码头套装", "码头桩", "dock_woodposts_item_placer", "dock_damage", "码头损伤贴片", "码头", "木质码头", "dock kit", "dock_woodposts_carved", "dock_woodposts_carved_item", "dock_woodposts_carved2", "dock_woodposts_carved2_item", "dock_woodposts_carved3", "dock_woodposts_carved3_item", "dock_woodposts_chessblack", "dock_woodposts_chessblack_item", "dock_woodposts_chessblack2", "dock_woodposts_chessblack2_item", "dock_woodposts_chessblack3", "dock_woodposts_chessblack3_item", "dock_woodposts_chesswhite", "dock_woodposts_chesswhite_item", "dock_woodposts_chesswhite2", "dock_woodposts_chesswhite2_item", "dock_woodposts_chesswhite3", "dock_woodposts_chesswhite3_item", "dock_woodposts_decorated", "dock_woodposts_decorated_item", "dock_woodposts_decorated2", "dock_woodposts_decorated2_item", "dock_woodposts_decorated3", "dock_woodposts_decorated3_item", "dock_woodposts_kitchen", "dock_woodposts_kitchen_item", "dock_woodposts_kitchen2", "dock_woodposts_kitchen2_item", "dock_woodposts_kitchen3", "dock_woodposts_kitchen3_item"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/dock_kit.lua", "prefabs/dock_woodposts.lua", "prefabs/dock_damage.lua", "components/dockmanager.lua", "components/undertile.lua", "components/deployable.lua", "components/inventoryitem_replica.lua", "components/builder.lua", "prefabs/blueprint.lua", "stategraphs/SGmonkeyqueen.lua", "prefabs/monkeyqueen.lua", "map/monkeyisland_worldgen.lua", "prefabs/world.lua", "actions.lua", "recipes.lua", "tuning.lua", "constants.lua", "tiledefs.lua", "mods.lua", "util.lua", "languages/chinese_s.po", "components/ropebridgemanager.lua", "components/repairable.lua", "prefabs/cave.lua", "savefileupgrades.lua", "gamelogic.lua", "map/retrofit_savedata.lua", "map/ocean_retrofit_island.lua", "map/static_layouts/monkeyisland_01.lua", "map/static_layouts/monkeyisland_retrofitsmall_01.lua", "datagrid.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/playercontroller.lua", "prefabutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 码头套装与码头桩（dock_kit／dock_woodposts_item）

## 快速判断

- 职责与适用：本页收录三个 prefab 文件里的六个注册。`dock_kit`（码头套装）经 `dockmanager` 铺设 `MONKEY_DOCK` 并检查连通；`dock_woodposts_item`（码头桩）部署出装饰桩 `dock_woodposts`，可用 `dock_woodposts_item_placer` 预览。`dock_tile_registrator` 为新图或旧档成功补岛生成的码头补录地块。`dock_damage` 提供码头及绳桥的损伤显示与木质修复入口。[套装和注册器](../../../raw/current/scripts/prefabs/dock_kit.lua#L136-L137)、[桩和预览](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L164-L166)、[损伤贴片](../../../raw/current/scripts/prefabs/dock_damage.lua#L90)
- 优先使用：查部署门禁与消耗看[部署链](#部署链dockkit)；查码头地皮的断裂/损坏/拆除结算看 [dockmanager 语义](#dockmanager码头地皮语义)；查猴岛原生成看 [来源](#来源)；同类部署包工厂模式对比见 [[reference/prefabs/turfs]] 的 TURF 模式节。
- 重要副作用：部署会真实改写地图地块（原地块存入 undertile）；新建码头若不与陆地（或永久地块）连通会被立即判定断裂——先标记失连，1–10 帧后排预警，再等 70–80 帧才真拆还原地块，部署者播报沉船台词；实体结算只发生在实际还原为海洋时（推 `onsink`，符合条件的物品落地、其余销毁）。[on_deploy](../../../raw/current/scripts/prefabs/dock_kit.lua#L33-L50)、[标记与排期](../../../raw/current/scripts/components/dockmanager.lua#L151-L188)、[拆除结算](../../../raw/current/scripts/components/dockmanager.lua#L245-L290)
- 修改边界：本页不重写 dockmanager 内部网格算法与玩家 SG；`MONKEY_DOCK` 地皮无 turf 物品（40 地皮页已收口结论，[[reference/prefabs/turfs]]）；可行的走行语义在引擎地块层，脚本侧只登记分组。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `dock_kit`（码头套装，物品） | `fn()`：实体＋`MakeInventoryPhysics` → bank/build `dock_kit` → `pickupsound="wood"` → `MakeInventoryFloatable("med", 0.2, 0.75)` → 打 `groundtile`／`deploykititem`／`usedeployspacingasoffset` 标签 → `_custom_candeploy_fn=CLIENT_CanDeployDockKit` → SetPristine → 主模拟：inspectable → inventoryitem → deployable（CUSTOM 模式＋网格放置器＋ondeploy）→ stackable（maxsize 20） | 手写装配，未走 `MakeDeployableKitItem` 工厂（标签约定一致）；每次部署消耗 1 个（配方一次给 4 个）。[工厂](../../../raw/current/scripts/prefabs/dock_kit.lua#L52-L97)、[标签](../../../raw/current/scripts/prefabs/dock_kit.lua#L69-L73)、[deployable 设置](../../../raw/current/scripts/prefabs/dock_kit.lua#L87-L94) |
| `dock_tile_registrator`（部署注册器） | 非联网实体，仅带 Transform 和 `CLASSIFIED` 标签。`OnLoad` 从实体记录读取 `data.undertile` 并将瓦片名换为 ID；构造时排定 1 帧后调用 `dockmanager:CreateDockAtPoint(MONKEY_DOCK)` 和 `undertile:SetTileUnderneath`，随后设 `persists=false` | 无名称键、无 .po 条目。实体记录可来自新世界的猴岛布局与码头生成，也可来自旧档补岛布局。[工厂](../../../raw/current/scripts/prefabs/dock_kit.lua#L120-L134)、[回调](../../../raw/current/scripts/prefabs/dock_kit.lua#L100-L118) |
| `dock_woodposts`（码头桩，世界态） | `fn()`：实体＋SoundEmitter → `SetDeploySmartRadius(DEPLOYSPACING_RADIUS[LESS]/2)` → bank/build `dock_woodposts` → `dock_woodpost` 标签 → SetPristine → 主模拟：lootdropper（log）→ workable（HAMMER 3 下）→ `setpostid` 随机 1–3 → `inst.place` 回调 → OnSave/OnLoad 存取 post_id | 无碰撞物理组件、无 workable 之外的交互；post_id 选 `idle1/2/3` 动画并持久化；`POPULATING` 时跳过随机（保留世界生成值）。[工厂](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L58-L109)、[post_id](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L36-L41) |
| `dock_woodposts_item`（码头桩，物品） | `itemfn()`：实体＋`MakeInventoryPhysics` → `deploykititem` 标签 → bank/build 同源播 `item` → `MakeInventoryFloatable("med", 0.2, 0.75)` → SetPristine → 主模拟：inspectable → inventoryitem → deployable（ondeploy＋`SetDeploySpacing(LESS)`＋DEFAULT 模式）→ stackable（20）→ MakeSmallBurnable（MED_BURNTIME）→ MakeSmallPropagator | 部署经 `SpawnPrefab("dock_woodposts", inst.linked_skinname, inst.skin_id)` 继承皮肤；物品可燃但**没有挂作祟 helper**。[工厂](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L120-L162)、[ondeploy](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L111-L118) |
| `dock_woodposts_item_placer` | `MakePlacer("dock_woodposts_item_placer", "dock_woodposts", "dock_woodposts", "idle1")` | 基础预览播 `idle1`，带皮肤时见[码头桩皮肤](#码头桩皮肤)。`dock_kit` 则用网格放置器 `gridplacer`。[注册](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L166) |
| `dock_damage`（码头损伤贴片，效果描述） | 背景层联网实体（Transform／AnimState／Network／SoundEmitter），带 `NOBLOCK`／`ignoremouseover`，控制器提示名设为空格。主模拟设 `persists=false` 并挂 `repairable`（WOOD、`healthrepairable`、`justrunonrepaired`） | `setdamagepecent`（源码拼写）按 `damage < 0.33`、`damage < 0.66`、其余三档选 `idle1/2/3`。两个管理器按各自血量生成贴片，见[损伤贴片与修复](#损伤贴片与修复)。[工厂](../../../raw/current/scripts/prefabs/dock_damage.lua#L47-L90)、[动画档位](../../../raw/current/scripts/prefabs/dock_damage.lua#L6-L13) |

名称经简中 .po `msgctxt` 核验：`DOCK_KIT`＝码头套装、`DOCK_WOODPOSTS`＝码头桩、`DOCK_WOODPOSTS_ITEM`＝码头桩（两形态同名）；`dock_tile_registrator` 无名称键。[套装](../../../raw/current/scripts/languages/chinese_s.po#L344905-L344907)、[桩](../../../raw/current/scripts/languages/chinese_s.po#L344910-L344917)

## 部署链（dock_kit）

- **动作与预览**：`deployable:SetDeployMode(DEPLOYMODE.CUSTOM)`＋`SetUseGridPlacer(true)`；客户端候选/预览走 `inventoryitem_replica` 的 CUSTOM 分支调 `inst._custom_candeploy_fn`（即 `CLIENT_CanDeployDockKit`），与服务器同规则；DEPLOY 动作**文案**由 `DEPLOY.strfn` 自上而下取首个命中的标签——码头套装同带 `groundtile`＋`deploykititem`，先命中 GROUNDTILE 档，未匹配更早标签才轮到 `deploykititem` 的 TURRET 档（只有码头桩物品这类仅有 `deploykititem` 的才映射 TURRET）。文案与玩家动作状态独立：SG 的 DEPLOY handler 只看 complexprojectile／graveplanter／trap_fumarole，套装与桩物品都走 `doshortaction`。[副本分支](../../../raw/current/scripts/components/inventoryitem_replica.lua#L348-L350)、[自定义门禁挂载](../../../raw/current/scripts/prefabs/dock_kit.lua#L73)、[动作文案](../../../raw/current/scripts/actions.lua#L1644-L1659)、[SG handler](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1058-L1066)
- **落点门禁（三关）**：①落点地块必须是 `OCEAN_COASTAL_SHORE` 或 `OCEAN_COASTAL`；②周围一格存在"永久或码头"地块（`IsLandTile` 且非临时地块——`FARMING_SOIL` 与 `MONKEY_DOCK` 例外放行）；③引擎 `Map:CanDeployDockAtPoint`（地块中心点判定，C 侧实现，脚本不可见）。[CLIENT_CanDeployDockKit](../../../raw/current/scripts/prefabs/dock_kit.lua#L17-L31)、[过滤器](../../../raw/current/scripts/prefabs/dock_kit.lua#L13-L15)
- **部署执行**：DEPLOY 动作先把物品从栏里取出再调 `Deploy`，失败才放回；`on_deploy` 播船损音效（intensity 0.8）→ `dockmanager:CreateDockAtPoint(x, y, z, MONKEY_DOCK)` → `ResolveDockSafetyAtPoint` 检查新地块是否连通，不连通时部署者播报 `ANNOUNCE_BOAT_SINK` → 末尾 `stackable:Get():Remove()` 消耗 1 个。[动作](../../../raw/current/scripts/actions.lua#L1608-L1639)、[on_deploy](../../../raw/current/scripts/prefabs/dock_kit.lua#L33-L50)、[消耗](../../../raw/current/scripts/prefabs/dock_kit.lua#L49)
- **失效分支**：`TheWorld.components.dockmanager` 为空时跳过建码头但仍消耗物品（组件由 `world.lua` 常规挂载，[注册](../../../raw/current/scripts/prefabs/world.lua#L585)）。

## dockmanager：码头地皮语义

| 机制 | 行为 | 证据 |
|---|---|---|
| 建立地块 | `CreateDockAtTile`：先读原地块，`Map:SetTile` 换成 `MONKEY_DOCK`，再把原地块写入 `undertile:SetTileUnderneath`（补偿 farming 回调清除），最后初始化数据网格 | [实现](../../../raw/current/scripts/components/dockmanager.lua#L210-L228)、[undertile 方法](../../../raw/current/scripts/components/undertile.lua#L41-L49) |
| 连通与断裂 | 每块码头记录"邻格是陆地/永久地块"的 root 标记；`_TestForBreaking` 从被测格做 BFS，**搜不到 root 的连通块**先标记待删，随机 1–10 帧后逐块排队 `QueueDestroyForDockAtPoint`（播 `fx_dock_crackle`，再等 70–80 帧才真拆） | [root 定义](../../../raw/current/scripts/components/dockmanager.lua#L43-L62)、[BFS](../../../raw/current/scripts/components/dockmanager.lua#L88-L139)、[标记与排期](../../../raw/current/scripts/components/dockmanager.lua#L151-L188)、[排队拆除](../../../raw/current/scripts/components/dockmanager.lua#L322-L353) |
| 拆除结算 | 预警（`QueueDestroyForDockAtPoint`）：还原地块按 undertile 值（无则 `OCEAN_COASTAL`）判为海洋、且实体处于可视地面时，对台上实体推 `abandon_ship`（玩家另推 `onpresink`）；真拆（`DestroyDockAtPoint`）：清损坏实体 → 还原地块为 undertile 值（无则 `OCEAN_COASTAL`）→ **仅实际还原为海洋时**处理台上实体：范围内实体（排除 flying／FX／INLIMBO 等）一律推 `onsink`（可溺水者获岸边点），其中**仍有效、无父实体（带 `childdeployblocker` 可例外保留）、非溺水、非两栖且已不在可视地面**的实体才进入物品 `SetLanded` 落地或 `DestroyEntity` 销毁；有父实体且无该标签的实体只收到 `onsink`、跳过这两个直接处理→ 检查相邻码头是否失连 → 播 `fx_dock_pop` 并抛 boards/log 碎料 | [预警](../../../raw/current/scripts/components/dockmanager.lua#L322-L353)、[真拆](../../../raw/current/scripts/components/dockmanager.lua#L231-L320)、[台上实体结算](../../../raw/current/scripts/components/dockmanager.lua#L279-L288)、[碎料](../../../raw/current/scripts/components/dockmanager.lua#L308-L316) |
| 损坏与修复 | 每块健康 300（`MONKEYISLANDDOCK_HEALTH`）；`DamageDockAtPoint` 扣血并按比例挂 `dock_damage` 表现，≤0 走排队拆除；爆炸物（explosive／炮弹／迫击炮）是伤害来源，木质修复经[损伤贴片](#损伤贴片与修复)结算；`ResolveDockSafetyAtPoint` 对单格执行断裂检查 | [伤害](../../../raw/current/scripts/components/dockmanager.lua#L361-L388)、[安全检查](../../../raw/current/scripts/components/dockmanager.lua#L355-L359)、[健康常量](../../../raw/current/scripts/tuning.lua#L6695)、[爆炸消费](../../../raw/current/scripts/components/explosive.lua#L55)、[炮弹消费](../../../raw/current/scripts/prefabs/cannonballs.lua#L136) |
| 存档 | root／待删／健康三网格随 world 组件存取，待删标记读档后重启拆除任务 | [OnSave/OnLoad](../../../raw/current/scripts/components/dockmanager.lua#L421-L466) |

地块属性：`MONKEY_DOCK` 在 `tiledefs.lua` 注册于 **LAND 区间**（可行走陆地语义；脚本侧另入 `DockTiles` 组），且 `cannotbedug`／`flooring`／`hard`／`istemptile`——临时属性正是部署过滤里"临时地块例外放行"的来源。[注册](../../../raw/current/scripts/tiledefs.lua#L1143-L1145)、[属性](../../../raw/current/scripts/tiledefs.lua#L1148-L1157)、[分组](../../../raw/current/scripts/tilegroups.lua#L135-L136)

### 损伤贴片与修复

- 码头用 `dockmanager` 的码头血量网格，[[reference/prefabs/rope_bridge_fx|绳桥]]用洞穴 `ropebridgemanager` 的 `duration_grid`。伤害／修复结算后，低于各自最大血量的格会在地块中心生成或更新贴片，损伤比例为 `1 - 当前血量/最大血量`。回满或实际拆除地块时移除贴片。读档时，码头依据血量恢复受损贴片。绳桥的表格式记录重铺桥面，并按表内血量恢复受损贴片。[码头管理器](../../../raw/current/scripts/components/dockmanager.lua#L361-L415)、[码头拆除](../../../raw/current/scripts/components/dockmanager.lua#L231-L243)、[码头读档](../../../raw/current/scripts/components/dockmanager.lua#L455-L465)、[洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L556)、[绳桥结算](../../../raw/current/scripts/components/ropebridgemanager.lua#L260-L307)、[绳桥拆除](../../../raw/current/scripts/components/ropebridgemanager.lua#L186-L198)、[绳桥读档](../../../raw/current/scripts/components/ropebridgemanager.lua#L362-L378)
- 修复回调先尝试给贴片所在的码头格传负伤害。码头管理器缺失或返回 `nil` 时尝试绳桥。绳桥本格修复成功后，沿四个轴向逐格尝试同量修复；表格式记录在血量大于零时可修，遇无数据或零血量即停止该方向。常规修复在回调前消耗材料，回调返回值不参与修复动作的判定。[贴片回调](../../../raw/current/scripts/prefabs/dock_damage.lua#L15-L45)、[码头拒绝分支](../../../raw/current/scripts/components/dockmanager.lua#L366-L377)、[绳桥拒绝分支](../../../raw/current/scripts/components/ropebridgemanager.lua#L265-L276)、[材料消耗](../../../raw/current/scripts/components/repairable.lua#L148-L182)
- **绳桥纯数值旧记录的修复边界**。兼容分支仅用数值血量恢复受损贴片，网格中的记录仍为数字。修复本格或沿轴向递归时，如果读到该数字项，`DamageRopeBridgeAtTile` 直接取 `tile_data[1]` 会触发 Lua 数值索引错误；进入修复回调前已消耗材料。[绳桥读档](../../../raw/current/scripts/components/ropebridgemanager.lua#L366-L376)、[网格读取](../../../raw/current/scripts/datagrid.lua#L35-L37)、[网格载入](../../../raw/current/scripts/datagrid.lua#L47-L49)、[取血量](../../../raw/current/scripts/components/ropebridgemanager.lua#L265-L276)、[材料消耗](../../../raw/current/scripts/components/repairable.lua#L172-L182)

## 码头桩（dock_woodposts）

- **世界态**：`place()` 播 `monkeyisland/dock/post_place` 与 place/idle 动画；锤 3 下掉 1 个 log＋`collapse_small`（wood）后自删；受击时按 post_id 重播 place 片段（帧窗口判定）。[OnHammered](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L17-L25)、[受击](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L27-L34)
- **拆除返还**：`DeconstructRecipe("dock_woodposts", log×2, source=dock_woodposts_item)` 登记反拆配方（来源配方名即物品态）。[反拆](../../../raw/current/scripts/recipes.lua#L1671)
- **物品态部署**：DEFAULT 模式＋`SetDeploySpacing(LESS)`（半径 0.75，世界态 `SetDeploySmartRadius` 取其半）；ondeploy 生成世界态、播 `place()` 后移除物品；皮肤经 `linked_skinname`／`skin_id` 继承。[ondeploy](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L111-L118)、[间距](../../../raw/current/scripts/constants.lua#L2253-L2262)
- **世界生成**：猴岛生成器对每块码头地皮按 `dock_post_chance` 概率、仅当邻格是海洋时布 `dock_woodposts` 实体（位置略内收）；原生成码头由静态布局里的 `dock_tile_registrator` 实体重放（见下）。[try_make_post](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L225-L234)、[布置循环](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L289-L295)

### 码头桩皮肤

物品态皮肤的 `build_name_override` 指向同一行的世界态皮肤。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3992-L4335) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L660-L695) [简中](../../../raw/current/scripts/languages/chinese_s.po#L398700-L398847)

| 世界态 `dock_woodposts` | 同款简中名 | 物品态 `dock_woodposts_item` |
|---|---|---|
| `dock_woodposts_carved` | 猴柱 | `dock_woodposts_carved_item` |
| `dock_woodposts_carved2` | 帝王柱 | `dock_woodposts_carved2_item` |
| `dock_woodposts_carved3` | 猴爪柱 | `dock_woodposts_carved3_item` |
| `dock_woodposts_chessblack` | 黑战车立柱 | `dock_woodposts_chessblack_item` |
| `dock_woodposts_chessblack2` | 黑兵卒立柱 | `dock_woodposts_chessblack2_item` |
| `dock_woodposts_chessblack3` | 黑主教立柱 | `dock_woodposts_chessblack3_item` |
| `dock_woodposts_chesswhite` | 白战车立柱 | `dock_woodposts_chesswhite_item` |
| `dock_woodposts_chesswhite2` | 白兵卒立柱 | `dock_woodposts_chesswhite2_item` |
| `dock_woodposts_chesswhite3` | 白主教立柱 | `dock_woodposts_chesswhite3_item` |
| `dock_woodposts_decorated` | 流苏柱 | `dock_woodposts_decorated_item` |
| `dock_woodposts_decorated2` | 包裹柱 | `dock_woodposts_decorated2_item` |
| `dock_woodposts_decorated3` | 红顶柱 | `dock_woodposts_decorated3_item` |
| `dock_woodposts_kitchen` | 手雕桩子 | `dock_woodposts_kitchen_item` |
| `dock_woodposts_kitchen2` | 田园桩子 | `dock_woodposts_kitchen2_item` |
| `dock_woodposts_kitchen3` | 匠人桩子 | `dock_woodposts_kitchen3_item` |

物品换肤把共用 build 写入 `linked_skinname`，部署时以它和 `skin_id` 生成世界态。预览沿用 `dock_woodposts_item_placer`，控制器把物品的 `AnimState:GetSkinBuild()` 另作皮肤参数。[部署](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L111-L118) [预览注册](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L164-L166) [预览命名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369) [控制器](../../../raw/current/scripts/components/playercontroller.lua#L2906-L2918)

预览的 `idle1` 是工厂初始动画。皮肤成功应用时，回调在没有 `_post_id` 的预览上临时随机播 `idle1`～`idle3`，不写编号。落成的桩由自己的 `setpostid` 选号并存档，换肤和清肤复用已有编号。皮肤名末尾的数字选的是 build，预览与落成的动画编号各自取值。[预览工厂](../../../raw/current/scripts/prefabutil.lua#L14-L31) [预览换肤门禁](../../../raw/current/scripts/prefabskin.lua#L106-L111) [桩换肤回调](../../../raw/current/scripts/prefabskin.lua#L3858-L3880) [编号及存取](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L36-L49) [构造入口](../../../raw/current/scripts/prefabs/dock_woodposts.lua#L99-L101)

### dock_tile_registrator 的角色

- **新世界首次载入**。猴岛静态布局和 `monkeyisland_worldgen` 写入带 `data.undertile` 的实体记录。生成码头支线时，`WORLDSIM` 直接铺 `MONKEY_DOCK` 并为该格另写一条注册器记录，供载入实体时补登记。[静态布局实例](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L108-L117)、[支线铺设与记录](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L95-L112)
- **旧档补岛当次载入**。存档版本缺失或低于历史升级号 `5.12` 时执行该升级项并设置补岛标记。主模拟先消费标记尝试布置预制布局；找到位置并成功放置后，布局里的注册器和 `data.undertile` 会写入 `savedata.ents`，在同一次载入生成实体。布局选择见 [[reference/prefabs/monkey-island-landmarks#月亮码头的生成标记|月亮码头的生成标记]]。[版本判定](../../../raw/current/scripts/gamelogic.lua#L1022-L1031)、[升级标记](../../../raw/current/scripts/savefileupgrades.lua#L1240-L1243)、[迁移先行](../../../raw/current/scripts/gamelogic.lua#L517-L524)、[消费标记](../../../raw/current/scripts/map/retrofit_savedata.lua#L226-L230)、[记录写入](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L432-L464)、[布置与成功条件](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L539-L564)、[旧档布局实例](../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_01.lua#L372-L380)、[实例化](../../../raw/current/scripts/gamelogic.lua#L613-L621)
- **登记与后续读档**。两条路径都从实体记录构造注册器。`OnLoad` 读取下层瓦片；构造时排定的任务在 1 帧后调用 `CreateDockAtPoint` 补齐码头网格、写回下层瓦片，再设 `persists=false`。常规读档时已建码头的数据由 `dockmanager` 与 `undertile` 各自从存档恢复。[注册器回调](../../../raw/current/scripts/prefabs/dock_kit.lua#L100-L131)、[码头网格存取](../../../raw/current/scripts/components/dockmanager.lua#L421-L466)、[下层瓦片存取](../../../raw/current/scripts/components/undertile.lua#L57-L75)

## 来源

- **配方**（均为 `TECH.LOST`＝SCIENCE／MAGIC／ANCIENT 各 10 级，任何制作站都提供不了，也不进通用蓝图池——通用蓝图挑选排除等级 ≥10）：`dock_kit`＝木板 4＋石砖 1＋毒刺 2＋棕榈松果鳞片 1，一次给 4 个；`dock_woodposts_item`＝log 2。[配方](../../../raw/current/scripts/recipes.lua#L636-L637)、[TECH.LOST 常量](../../../raw/current/scripts/constants.lua#L1324)、[通用蓝图排除](../../../raw/current/scripts/prefabs/blueprint.lua#L44-L51)
- **解锁链**：配方专属蓝图 prefab（`dock_kit_blueprint`／`dock_woodposts_item_blueprint`）由工厂按配方自动登记（TECH.LOST 满足 `CanBlueprintSpecificRecipe`）。[[reference/prefabs/monkeyqueen|月亮码头女王]]收带 `monkeyqueenbribe` 的礼物，如生熟香蕉（[标签来源](../../../raw/current/scripts/prefabs/veggies.lua#L157-L158)）。猴咒为正或带 `wonkey` 时优先除咒，不发蓝图。否则仅 `giver.isplayer` 为真才在 `giveitem` 第 12 帧发奖。`bananapop`、`frozenbananadaiquiri`、`bananajuice` 换危险巨型漩涡地图，其余按 `BLUEPRINT_LOOTS` 顺序（大炮套装→炮弹→码头套装→码头桩→月亮码头海滩地皮，[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342480-L342482)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342845-L342847)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L353780-L353782)）选第一张未学蓝图。`FindBlueprintLootsIndex` 取 16 距离内带 `_inventoryitem` 的 `blueprint` 按 `recipetouse` 匹配的最大索引（[实现](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L23-L37)），跳过该项及之前各项。无候选时从五项随机，附近已有第 5 张时即使没学完也会随机。蓝图经 teacher 组件写入 builder 配方表后即可制作。[专属蓝图登记](../../../raw/current/scripts/prefabs/blueprint.lua#L241-L244)、[蓝图池](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L14-L20)、[收礼分流](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L109-L133)、[发奖与回退](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L153-L188)、[交易测试](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L182-L185)、[KnowsRecipe](../../../raw/current/scripts/components/builder.lua#L841-L907)
- **原生成**：猴岛任务生成原版码头（registrator＋桩，见上节）；`dock_kit`／`dock_woodposts_item` 实物无布局/掉落/商店生成点，玩家获取均走"学配方→制作"。

## 典型接入

### 用 AddPrefabPostInit 改码头套装的落点门禁

- 前提与选择：`modmain.lua`；想放宽"只能铺在近岸海面"等部署限制时，覆写 `_custom_candeploy_fn` 是唯一脚本入口（服务器 `CanDeploy` 与客户端副本都读它）。
- 生效与撤销：随实体构造常驻，两端一致生效；原函数为本地函数不可直接复用，需自带完整门禁。
- 原版依据：CUSTOM 模式门禁链见[部署链](#部署链dockkit)；modmain 运行在 mod env 中，env 直供 `TUNING`／`WORLD_TILES` 并经 `GLOBAL` 暴露 `_G`，`TheWorld` 不在其中——示例从 `GLOBAL.TheWorld` 取当前世界（[mod env](../../../raw/current/scripts/mods.lua#L258-L292)、[加载](../../../raw/current/scripts/mods.lua#L550-L571)、[setfenv](../../../raw/current/scripts/util.lua#L788-L795)）。

```lua
-- modmain.lua：放宽码头套装——允许铺在任何近岸/内陆海面格
local function CanDeployAnywhereOcean(inst, pt, mouseover, deployer, rotation)
    local x, y, z = pt:Get()
    local tile = GLOBAL.TheWorld.Map:GetTileAtPoint(x, 0, z)
    return tile == WORLD_TILES.OCEAN_COASTAL_SHORE or tile == WORLD_TILES.OCEAN_COASTAL
end

AddPrefabPostInit("dock_kit", function(inst)
    inst._custom_candeploy_fn = CanDeployAnywhereOcean
end)
```

- 调整与验证：回调四参 `(inst, pt, mouseover, deployer, rotation)`，返回布尔；跳过邻接检查后仍可部署出"连不成 root、落地即判断裂"的孤立码头（标记后预警、70–80 帧真拆，结算见 [dockmanager](#dockmanager码头地皮语义)），如需同步放宽请一并考虑；运行验证未做（本页 validation=source-reviewed）。

## 常见陷阱与限制

- **孤立码头不是立即拆除，是"标记—预警—真拆"三段**：部署后 `ResolveDockSafetyAtPoint` 找不到 root（邻格无陆地/永久地块）即标记待删，部署者播 `ANNOUNCE_BOAT_SINK`；1–10 帧后排队（播 `fx_dock_crackle`），再等 70–80 帧才真拆并还原地块。[标记与排期](../../../raw/current/scripts/components/dockmanager.lua#L151-L188)、[排队拆除](../../../raw/current/scripts/components/dockmanager.lua#L322-L353)
- **拆除实体结算只在"实际还原为海洋"时发生**：还原地块优先取 undertile 里的原地块；还原为海洋才处理台上实体——范围内实体一律推 `onsink`（可溺水者获岸边点），其中**仍有效、无父实体（带 `childdeployblocker` 例外）、非溺水、非两栖且已不在可视地面**的实体才进入处理：物品 `SetLanded` 落地、其余 `DestroyEntity` 销毁；有父实体且无该标签的实体只收到 `onsink`、不被这两个分支处理；还原为陆地时不推 `onsink`、不动实体。[结算段](../../../raw/current/scripts/components/dockmanager.lua#L264-L290)
- **码头套装不是地皮物品**：虽带 `groundtile` 标签，但走 CUSTOM 模式＋自家门禁，不经 `CanPlaceTurfAtPoint`；40 地皮页明确把它排除在 turf 注册外（[[reference/prefabs/turfs]]）。挖地类工具对 `MONKEY_DOCK` 也不生效（`cannotbedug`，[属性](../../../raw/current/scripts/tiledefs.lua#L1154)）。
- **边界**：`dock_woodposts_item` 无作祟 helper、`dock_woodposts` 世界态无碰撞——是"能被部署在世界里的装饰结构"而非建筑实体；码头桩不提供任何平台/防沉机制（可行走性来自地皮本身，与桩无关）。
- **按实体记录补登记**。`dock_tile_registrator` 在新世界首次载入或旧档补岛布局成功后生成，负责补齐码头网格与下层瓦片。玩家部署走 `dock_kit.on_deploy`，已建码头的常规读档走两个世界组件的存档恢复。[玩家部署](../../../raw/current/scripts/prefabs/dock_kit.lua#L33-L50)、[旧档布置](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L539-L564)、[注册器回调](../../../raw/current/scripts/prefabs/dock_kit.lua#L100-L131)、[码头读档](../../../raw/current/scripts/components/dockmanager.lua#L431-L466)、[下层瓦片读档](../../../raw/current/scripts/components/undertile.lua#L65-L75)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。女王优先除咒，未进除咒分支的玩家交三种指定料理换危险巨型漩涡地图，其他礼物才在发奖第 12 帧选蓝图。仅静态核对，未实机测试。
- 整页基线 Steam build 26474873。2026-11-29 在 Steam build 26797476 定向核对 30 个码头桩皮肤的宿主、简中键、换肤回调和部署／预览的传参。

- 2026-11-11，Steam build 26474873。审阅码头套装、桩、损伤贴片与码头管理器，核对两端部署门禁、下层地皮、生成布局、配方与猴后蓝图链、地块属性、常量及简中名称。`Map:CanDeployDockAtPoint` 由引擎实现，脚本证据覆盖调用点。
- 2026-11-28 定向源码审阅（Steam build 26797476）：复核 `dock_damage` 工厂、两管理器的生成、拆除与读档调用，以及修复的材料结算、绳桥扩散和旧式数值记录边界；复查简中 `STRINGS.NAMES.DOCK_DAMAGE` 精确键无条目，工厂为控制器提示设空格。复核码头注册器在新图、旧档补岛成功及已建码头常规读档时的三条加载路径。其余章节沿用原核验范围。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]、[[reference/prefabs/turfs|地皮物品]]、[[reference/prefabs/fx_boat_crackle|船沉/码头声画 FX]]。
