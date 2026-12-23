---
title: "oceanicemanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "地表海冰管理器负责造冰、血量和破冰排程。查大霜鲨何时延缓破冰，浮冰如何接纳实体，以及落水与掉冰条件。"
aliases: ["海冰管理", "冰面地块", "oceanicemanager 组件"]
tags: [component, lifecycle]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/oceanicemanager.lua", "prefabs/forest.lua", "components/sharkboimanager.lua", "prefabs/crabking.lua", "tuning.lua", "components/floater.lua", "components/walkableplatform.lua", "prefabs/sharkboi_arena_shadow.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# oceanicemanager

## 快速判断

- 地表主模拟先装 `oceanicemanager`，再装依赖它的 `sharkboimanager`。前者按瓦片创建、损伤和破坏 `WORLD_TILES.OCEAN_ICE`。[主模拟断言](../../../raw/current/scripts/components/oceanicemanager.lua#L10) [地表装配](../../../raw/current/scripts/prefabs/forest.lua#L711-L712)
- 造冰用 `QueueCreateIceAtPoint`，破坏用 `QueueDestroyForIceAtPoint`，直接扣血用 `DamageIceAtPoint`／`DamageIceAtTile`。排队和实际改地皮分开，详见[关键接口](#关键接口)。
- 破冰先还原地皮。还原为海洋且满足下方条件才生成浮冰，并向世界派 `icefloebreak`，载荷为浮冰实体。默认 `boat_ice`，帝王蟹可指定 `boat_ice_crabking`。[生成与通知](../../../raw/current/scripts/components/oceanicemanager.lua#L283-L318) [变体](../../../raw/current/scripts/prefabs/crabking.lua#L791-L795)
- `worldmapsetsize` 初始化三个网格。存档仅保存待删标记和血量，损伤实体由血量重建。[初始化](../../../raw/current/scripts/components/oceanicemanager.lua#L43-L54) [保存](../../../raw/current/scripts/components/oceanicemanager.lua#L508-L515)

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `CreateIceAtPoint`／`CreateIceAtTile` | `(x,y,z)`／`(tx,ty,x?,z?) → true` | 有 `undertile` 时先取原地皮，`SetTile` 后再记底层，血量设满。附近可海钓对象转投掷物，`bullkelp_plant` 可采时抛产物，再换根。带物理的普通物品弹起。[换算](../../../raw/current/scripts/components/oceanicemanager.lua#L119-L122) [铺冰与清场](../../../raw/current/scripts/components/oceanicemanager.lua#L153-L228) |
| `QueueCreateIceAtPoint` | `(x,y,z,data?) → nil` | 血量网格无记录才写占位值并排队。延迟 `base_time + random_time × math.random()` 秒，默认两参数为 2.1 和 0.3，可从 `data` 覆盖。[排队造冰](../../../raw/current/scripts/components/oceanicemanager.lua#L230-L245) |
| `QueueDestroyForIceAtPoint` | `(x,y,z,data?) → nil` | 标记待删，生成 `fx_ice_crackle` 并铺设 [[reference/prefabs/ice_crack_grid_fx|海冰裂纹网格]]。首轮延迟取 `data.destroytime` 或 70～80 帧。[破冰排程](../../../raw/current/scripts/components/oceanicemanager.lua#L418-L453) |
| `DestroyIceAtPoint` | `(x,y,z,data?) → boolean` | 非 `OCEAN_ICE` 返回 false。成功时清标记并还原地皮。`data.silent` 跳过浮冰与碎屑，恢复海洋时仍处理附近实体。[还原](../../../raw/current/scripts/components/oceanicemanager.lua#L247-L289) [实体与掉落](../../../raw/current/scripts/components/oceanicemanager.lua#L320-L385) |
| `DamageIceAtPoint`／`DamageIceAtTile` | `(x,y,z,damage)`／`(tx,ty,damage)` | 无记录或血量为 0 时返回 nil，否则减去伤害，限制到 0～30 并返回新值。先更新损伤标记，归零再排破冰。[伤害链](../../../raw/current/scripts/components/oceanicemanager.lua#L455-L482) |
| `SpawnDamagePrefab` | `(tile_index, health) → nil` | 低于满血时创建或复用 [[reference/prefabs/oceanice-damage|海冰损伤标记]]，按损伤比例显示，补满移除。[登记与移除](../../../raw/current/scripts/components/oceanicemanager.lua#L484-L502) |
| `FixupFloaterObjects` | `(x,z,r,is_ocean_tile?) → nil` | 造冰和破冰后查带 `floater` 的 `floaterobject`。参数为真或对象位于海格时直接调 `OnLandedServer`，否则调 `OnNoLongerLandedServer`。只监听 `on_landed`／`on_no_longer_landed` 会漏掉这次修正。[直接调用](../../../raw/current/scripts/components/oceanicemanager.lua#L139-L152) [造冰](../../../raw/current/scripts/components/oceanicemanager.lua#L225) [破冰](../../../raw/current/scripts/components/oceanicemanager.lua#L366) [组件监听](../../../raw/current/scripts/components/floater.lua#L37-L38) |
| `OnSave`／`OnLoad` | 常规存取 | 载入待删标记后延迟 1～10 帧重新排队，不保留当初传入的参数。按血量恢复损伤显示。[存取](../../../raw/current/scripts/components/oceanicemanager.lua#L508-L548) [重排](../../../raw/current/scripts/components/oceanicemanager.lua#L98-L102) |

## 关键流程：一次冰面破坏

1. [[reference/components/sharkboimanager|大霜鲨管理器]]在[竞技场](../../../raw/current/scripts/components/sharkboimanager.lua#L677-L679)的破冰请求和[帝王蟹](../../../raw/current/scripts/prefabs/crabking.lua#L791-L795)的拆冰请求都能排队。只要求血量网格有记录，0 也算，真正销毁才查地皮。[入队](../../../raw/current/scripts/components/oceanicemanager.lua#L418-L431) [实毁](../../../raw/current/scripts/components/oceanicemanager.lua#L247-L252)
2. 按四邻陆地铺裂纹。底层判为海洋时，给范围内仍在可见地面的候选派 `abandon_ship`，其中带 `player` 标签的另收 `onpresink`。[裂纹](../../../raw/current/scripts/components/oceanicemanager.lua#L387-L416) [预警](../../../raw/current/scripts/components/oceanicemanager.lua#L433-L453)
3. 延时回调遍历 `arena.sharkbois` 的实体键。任一只距破冰点严格小于 4 就把缩圈暂停任务重设为 85 帧，另等 70～80 帧再试。直接销毁绕过这层检查。还原地皮时优先取 `undertile`，缺值回退 `OCEAN_SWELL`。[延时检查](../../../raw/current/scripts/components/oceanicemanager.lua#L75-L92) [暂停缩圈](../../../raw/current/scripts/components/sharkboimanager.lua#L175-L182) [还原](../../../raw/current/scripts/components/oceanicemanager.lua#L261-L281)
4. 还原为海洋且非静默时，按四邻陆地计算推出方向。横、纵两轴各自的相邻陆地数都少于 2，预计落点的 `MAX_PHYSICS_RADIUS` 内又没有 `floaterobject`，才会生成浮冰。[生成条件](../../../raw/current/scripts/components/oceanicemanager.lua#L283-L318)
5. 还原为海洋就按[排除标签](../../../raw/current/scripts/components/oceanicemanager.lua#L38)筛附近实体，跳过浮冰自身和无效对象。设 `r = platform_radius - ent:GetPhysicsRadius(0)`，依次匹配下列分支。
   - 有浮冰且距离平方严格小于 `r²` 时，先向对象派无载荷的 `enteredicefloe`，对象仍有效才调 [[reference/components/walkableplatform|平台]] 的 `AddEntityToPlatform`。此处未先要求 `r > 0`，平台还会检查有无父实体。竞技场暗影收到该事件或 `onsink` 会移除自身。[登冰](../../../raw/current/scripts/components/oceanicemanager.lua#L320-L331) [平台门禁](../../../raw/current/scripts/components/walkableplatform.lua#L143-L151) [暗影监听](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L222-L223)
   - 前项未命中，有浮冰且 `r > 0`、`ent.isplayer` 为真、脚下无可见地面且没有当前平台时，移到邻接点再调用同一平台方法。此路不派 `enteredicefloe`。[玩家救援](../../../raw/current/scripts/components/oceanicemanager.lua#L332-L342)
   - 其余候选收 `onsink`，`boat` 为空，有 `drownable` 才尝试提供 `shore_pt`。发事件前无 `drownable`、发后仍有效且无 `amphibiouscreature`、无可见地面和平台，并满足「无父实体或带 `childdeployblocker`」时，物品走 `SetLanded(false,true)`，其他走 `DestroyEntity`。[落水](../../../raw/current/scripts/components/oceanicemanager.lua#L344-L361)
6. 破冰成功且非静默时另生成 `fx_ice_pop` 与 8 个 `degrade_fx_ice`，随机值小于 0.20 才抛出 1 个 `ice`。这一步独立于浮冰生成及其后续沉没。[破冰表现与实物](../../../raw/current/scripts/components/oceanicemanager.lua#L366-L385)

## 典型接入

### 让脚本破坏一片冰面（crabking 同款）

- 在主模拟的世界初始化完成后使用，`x,z` 为目标世界坐标。先确认该点已有海冰和血量记录。示例沿用帝王蟹的排队入口，指定普通浮冰 `boat_ice`。帝王蟹非立即拆冰时指定 `boat_ice_crabking`。立即静默销毁则直接调 `DestroyIceAtPoint(x,0,z,{silent=true})`。
- 生效与撤销：破坏不可撤销——地块已还原，浮冰独立成实体；重建走 `QueueCreateIceAtPoint`。
- 原版依据见[帝王蟹拆冰](../../../raw/current/scripts/prefabs/crabking.lua#L784-L799)和[重新铺冰](../../../raw/current/scripts/prefabs/crabking.lua#L888-L892)。

```lua
if TheWorld.ismastersim then
    local mgr = TheWorld.components.oceanicemanager
    if mgr then
        mgr:QueueDestroyForIceAtPoint(x, 0, z, { icefloe_prefab = "boat_ice" })
    end
end
```

- `OCEAN_ICE_TILE_HEALTH` 为 200，用于占位。`OCEAN_ICE_HEALTH` 为 30，是铺成后的满血值。`OCEAN_ICE_RADIUS` 为 1.6，参与浮冰偏移和碎屑特效半径计算。[配置](../../../raw/current/scripts/tuning.lua#L8168-L8171) [碎屑位置](../../../raw/current/scripts/components/oceanicemanager.lua#L65-L73) [浮冰位置](../../../raw/current/scripts/components/oceanicemanager.lua#L304-L315)

## 常见陷阱与限制

- 只在 [forest](../../../raw/current/scripts/prefabs/forest.lua#L711-L712) 查到直接挂载。跨世界调用先查组件，竞技场的[地表专用入口](../../../raw/current/scripts/components/sharkboimanager.lua#L673-L679)会直接访问它。
- 血量占位不保证地皮已改。直接调用 `SetTile` 绕过管理器的格子，也可能只有冰面却没有血量数据。[造冰占位](../../../raw/current/scripts/components/oceanicemanager.lua#L230-L245) [排队门禁](../../../raw/current/scripts/components/oceanicemanager.lua#L418-L423)
- 生成裂纹时在候选点半径 1 内按 `ice_crack_fx` 查重，破冰时从格心半径 4.5 内清除。[查重](../../../raw/current/scripts/components/oceanicemanager.lua#L396-L402) [清除](../../../raw/current/scripts/components/oceanicemanager.lua#L104-L109) [调用](../../../raw/current/scripts/components/oceanicemanager.lua#L273-L277)
- `_ice_damage_prefabs_grid` 中的实体引用不落存档，读档按血量重建。[恢复](../../../raw/current/scripts/components/oceanicemanager.lua#L537-L548)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。延时破冰遍历在册大霜鲨，任一只距目标不足 4 就暂停缩圈并重排。半径内先派 enteredicefloe，救援移位不派。非静默有 20% 概率抛出一块冰。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 546 行；挂载 forest.lua:708-709、消费方 sharkboimanager.lua:640/:644、crabking.lua:790/:792/:889、TUNING tuning.lua:8136-8139 逐行核对。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。

返回 [[index/reference/components/topics/world-ships|海洋与船只组件]]
