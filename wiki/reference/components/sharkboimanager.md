---
title: "sharkboimanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "查地表海冰竞技场如何铺冰、埋入随机物与指定卷轴、累计收鱼召出大霜鲨，以及开战缩冰和末只移除后的清场冷却。"
aliases: ["鲨鱼仔竞技场", "冰钓洞", "sharkboimanager", "大霜鲨竞技场", "竞技场暗影", "冰下卷轴"]
tags: [component, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/sharkboimanager.lua", "prefabs/forest.lua", "tuning.lua", "components/oceanicemanager.lua", "components/map.lua", "componentutil.lua", "simutil.lua", "worldsettings_overrides.lua", "prefabs/sharkboi_arena_shadow.lua", "prefabs/sharkboi_arena_shadow_data.lua", "prefabs/mapscroll.lua", "components/workable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# sharkboimanager

## 快速判断

- 地表主模拟在 [[reference/components/oceanicemanager|海冰管理器]] 之后安装本组件。世界尺寸确定后选址建场。中央 `icefishing_hole` 按场地累计收鱼，默认第 3 条可召出 [[reference/prefabs/sharkboi|大霜鲨]]，还要满足生成开关与阶段条件。[装配](../../../raw/current/scripts/prefabs/forest.lua#L711-L712) [选址入口](../../../raw/current/scripts/components/sharkboimanager.lua#L925-L928) [收鱼判断](../../../raw/current/scripts/components/sharkboimanager.lua#L456-L475)
- 优先使用：模组一般只读状态：`IsPointInArena(x, y, z)`、`GetArenaStateString()`、`GetFishPrefab()`（[L52-L64](../../../raw/current/scripts/components/sharkboimanager.lua#L52-L64)、[L184-L193](../../../raw/current/scripts/components/sharkboimanager.lua#L184-L193)、[L386-L402](../../../raw/current/scripts/components/sharkboimanager.lua#L386-L402)）；客户端表现数据经 `world.net` 的 [[reference/components/sharkboimanagerhelper]] netvar 同步（[推送](../../../raw/current/scripts/components/sharkboimanager.lua#L12-L32)）。
- 主要副作用有改地皮、创建冰钓洞与冰下暗影、在外围生成冰块。扩圈时可能立即击碎压岸的船，召出首领时会推开附近符合条件的战斗单位。[建场](../../../raw/current/scripts/components/sharkboimanager.lua#L636-L671) [扩圈](../../../raw/current/scripts/components/sharkboimanager.lua#L323-L338) [入场击退](../../../raw/current/scripts/components/sharkboimanager.lua#L411-L454)
- 修改边界：竞技场同一时刻至多一个（`PlaceOceanArenaAtPosition` 判重）。最后一只在册首领移除即开始清场与冷却，默认 20 天冷却结束后再次强制清场，重置场地并选址。[判重](../../../raw/current/scripts/components/sharkboimanager.lua#L681-L700)、[移除回调](../../../raw/current/scripts/components/sharkboimanager.lua#L550-L557)、[冷却](../../../raw/current/scripts/components/sharkboimanager.lua#L349-L363)、[默认配置](../../../raw/current/scripts/tuning.lua#L7016-L7019)。世界设置 `sharkboi` 的 `rare/default/often/always` 分别设 40/20/7/1 天，`never` 关闭召出开关。[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L517-L538)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `STATES` | UNDEFINED→CREATINGARENA→CREATEDARENA→BOSSSPAWNED→BOSSFIGHTING→CLEANUP | `SetArenaState` 断言新状态严格高于旧状态；`SetArenaState` 驱动 ArenaFinishCreating/SpawnBoss/StartShrinking/StartCleanup（[L44-L51](../../../raw/current/scripts/components/sharkboimanager.lua#L44-L51)、[L195-L227](../../../raw/current/scripts/components/sharkboimanager.lua#L195-L227)）。 |
| `arena` 表 | `{state, origin, radius, desiredradius, caughtfish, fishinghole, sharkbois, cooldowntask}` | 运行期数据；radius 初始按季节取 MAX（冬）或 MIN（[L686-L691](../../../raw/current/scripts/components/sharkboimanager.lua#L686-L691)、[L156-L158](../../../raw/current/scripts/components/sharkboimanager.lua#L156-L158)）。 |
| `MAX_ARENA_SIZE` / `MIN_ARENA_SIZE` | 6×TILE_SCALE / 2.5×TILE_SCALE | 圆形瓦片缓存 `TILEOFFSET_CACHE` 供半径区间遍历（[L40-L42](../../../raw/current/scripts/components/sharkboimanager.lua#L40-L42)、[L78-L108](../../../raw/current/scripts/components/sharkboimanager.lua#L78-L108)）。 |
| `GetRandomArenaTilePosition(min_radius, max_radius)` | 已有 `arena.origin` 时返回世界坐标三值或 nil | 从按 `r,dx,dz` 升序排列的缓存副本末尾取首个 `min_radius ≤ r < max_radius` 的点，方法内不洗牌。`ForEachTileInBetween` 遍历时含上界。调用方另加随机偏移。[排序和查询](../../../raw/current/scripts/components/sharkboimanager.lua#L67-L124) [取点用途](../../../raw/current/scripts/components/sharkboimanager.lua#L642-L646) |
| `PlaceOceanArenaAtPosition(x, y, z)`／`TryToPlaceOceanArena()`／`FindAndPlaceOceanArenaOverTime()` | 前两者返回布尔值，最后一个负责调度 | 按海深优先排序后取首个合格点并对齐格心。候选数为零时按需启动地图后台搜索，5 秒后再试。[选点与调度](../../../raw/current/scripts/components/sharkboimanager.lua#L715-L773) [地图筛选](../../../raw/current/scripts/components/map.lua#L1413-L1444) [启动](../../../raw/current/scripts/components/sharkboimanager.lua#L925-L928) |
| `TryToMakeArenaBig()`／`TryToMakeArenaSmall()` | 只处理 `CREATEDARENA` 或 `BOSSSPAWNED` | 入冬尝试扩到上限，铺冰并追加暗影，检查压岸船只。其余季节把目标半径设为下限并启动收缩。[扩缩圈](../../../raw/current/scripts/components/sharkboimanager.lua#L294-L347) [季节监听](../../../raw/current/scripts/components/sharkboimanager.lua#L930-L941) |
| 冰洞钓鱼 tick | `startfishinginvirtualocean` 启动每位钓手的周期任务 | 每秒尝试一次，经 `LuckFormulas.SharkBoiSpawn` 计算。命中后还要求手持海钓竿、当前目标带 `fishinghook`。按场心向 `schoolspawner` 查鱼，无场地、组件或查询结果则回退 `oceanfish_medium_2`。[任务与挂鱼](../../../raw/current/scripts/components/sharkboimanager.lua#L476-L521) [接线](../../../raw/current/scripts/components/sharkboimanager.lua#L569-L573) [选鱼](../../../raw/current/scripts/components/sharkboimanager.lua#L386-L402) [默认鱼](../../../raw/current/scripts/components/sharkboimanager.lua#L37) [配置](../../../raw/current/scripts/tuning.lua#L7024-L7026) [幸运判定](../../../raw/current/scripts/componentutil.lua#L2237-L2251) |
| `OnPlayerFishCaught` | `fishcaught` 计数 | 先清该钓手任务。有场地才累计，达到配置数的整数倍、允许召出且仍为 `CREATEDARENA` 才转 `BOSSSPAWNED`。已召出时不会按每 3 条重复生成。[计数与分支](../../../raw/current/scripts/components/sharkboimanager.lua#L456-L475) |
| `SpawnBoss()` | — | 先尝试收登记钓手线上已上钩的鱼，在冰洞处生成 `sharkboi`（进 `spawn` 态），无洞则用场地中心。记录实体、追踪并保留冰洞，挂受击与移除监听，推开附近战斗单位。[生成与接线](../../../raw/current/scripts/components/sharkboimanager.lua#L413-L454)、[出场入口](../../../raw/current/scripts/components/sharkboimanager.lua#L576-L581) |
| `OnAttacked_SharkBoi` / `OnRemove_SharkBoi` | 组件侧监听 | `BOSSSPAWNED` 时，在册首领受玩家或其跟随者攻击触发 `BOSSFIGHTING`，并通知其他在册大霜鲨入敌意。最后一只在册首领触发 `onremove` 时转 `CLEANUP`，同一回调排冷却。[事件接线与分支](../../../raw/current/scripts/components/sharkboimanager.lua#L532-L566) |
| `ForceCleanup()` | — | 停任务，在最大场地范围内逐格请求破冰，移除冰洞和在册大霜鲨、推 `ms_cleanedupsharkboiarena`；清理阶段先逐格毁冰并逐 tick 推 `ms_cleanupticksharkboiarena`（[L274-L283](../../../raw/current/scripts/components/sharkboimanager.lua#L274-L283)、[L365-L384](../../../raw/current/scripts/components/sharkboimanager.lua#L365-L384)）。 |
| `OnSave`／`OnLoad`／`LoadPostPass` | 场心、计数、状态名、半径、剩余冷却、冰洞与首领 GUID | 读档从 `UNDEFINED` 恢复。读取 `CREATINGARENA` 会推进到完工，已建场地不会重复执行完工。未知状态回退到 `UNDEFINED`，先遇到严格递增断言，不能依赖后面的清场兜底。[存取](../../../raw/current/scripts/components/sharkboimanager.lua#L791-L847) [状态入口](../../../raw/current/scripts/components/sharkboimanager.lua#L195-L227) [恢复实体](../../../raw/current/scripts/components/sharkboimanager.lua#L849-L900) |

## 关键流程

### 一次竞技场周期

1. 选址成功后先铺冰，再由零延时任务转 `CREATEDARENA`。完工依次尝试随机暗影、造中央冰钓洞、放指定卷轴暗影，再尝试生成三档 `sharkboi_ice_hazard`。外圈按环半径分档，每个落点还要通过查空与海面检查。最后接监听并向世界推 `ms_spawnedsharkboiarena`，载荷为场地表。[铺冰](../../../raw/current/scripts/components/sharkboimanager.lua#L681-L700) [完工](../../../raw/current/scripts/components/sharkboimanager.lua#L636-L671)
2. 钓鱼与开战：冰钓 `fishcaught` 累计默认 3 条且允许生成时召出大霜鲨。玩家或其随从触发在册首领受击并转入 `BOSSFIGHTING`，此时移除冰洞并开始缩冰。默认每 2 秒尝试减半径 0.1，最低到 `MIN_ARENA_SIZE`。[收鱼计数](../../../raw/current/scripts/components/sharkboimanager.lua#L456-L475)、[开战事件](../../../raw/current/scripts/components/sharkboimanager.lua#L532-L548)、[移洞与缩冰](../../../raw/current/scripts/components/sharkboimanager.lua#L215-L225)、[最小值](../../../raw/current/scripts/components/sharkboimanager.lua#L146-L155)、[默认配置](../../../raw/current/scripts/tuning.lua#L7016-L7026)
3. 收场：大霜鲨在生命下限投降后仍可交易，详见 [[reference/prefabs/sharkboi#投降换鱼与结算|投降、换鱼与结算]]。最后一只在册首领移除才进入 `CLEANUP`，逐格请求破冰并同时排冷却任务。清场半径停止缩减时走 `ForceCleanup`。默认 20 天冷却结束后再调用 `ForceCleanup`，清空 `arena` 并重开选址。[末只移除](../../../raw/current/scripts/components/sharkboimanager.lua#L550-L557)、[逐格清场](../../../raw/current/scripts/components/sharkboimanager.lua#L274-L291)、[冷却与强制清场](../../../raw/current/scripts/components/sharkboimanager.lua#L349-L384)、[默认冷却](../../../raw/current/scripts/tuning.lua#L7016-L7019)

### 冰下暗影与卷轴

- 初建和扩圈都调 `CreateEntityDecorationsAtPoint`。每格分别按 4.5%、9%、13.5% 掷三次，可多次命中。原格点距中心严格大于 3 才横纵各随机偏移约 ±1.5，放置 `sharkboi_arena_shadow` 后再 `RollItem()`。非 `POPULATING` 构造还会预抽一次，最终看 `item`。鱼群参数为 1.1 时，八种鱼的权重都变成 0，键仍在抽取表中。[扩圈](../../../raw/current/scripts/components/sharkboimanager.lua#L337-L338) [装饰生成](../../../raw/current/scripts/components/sharkboimanager.lua#L591-L637) [初抽](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L216-L220) [权重与抽取](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow_data.lua#L78-L144)
- 初建完工另取一个 `0 ≤ r < radius` 的点，加随机偏移，先 `SetItem("mapscroll_sharkboi")` 再定位。这一项不在随机表。实际完成作业后才生成卷轴，回调 `MakeWhirlpoolScroll()` 转为漩涡图。[固定内容](../../../raw/current/scripts/components/sharkboimanager.lua#L639-L646) [物品回调](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow_data.lua#L31-L33) [卷轴数据](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow_data.lua#L48-L54) [转换](../../../raw/current/scripts/prefabs/mapscroll.lua#L157-L166) [接线](../../../raw/current/scripts/prefabs/mapscroll.lua#L198-L208)
- 暗影的 `DIG` 工作量默认 3。作业者须同时带 `shark` 和 `epic`，离上次有效作业超过 1 秒，正工作量一次只折算 1 点。即使倍率为零也可能派 `worked`，应看剩余工作量。物品和工作进度可保存，破冰收到 `enteredicefloe` 或 `onsink` 则直接移除，无法再取物。[工作量](../../../raw/current/scripts/tuning.lua#L9923) [计时](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L62-L71) [倍率和存取](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L110-L151) [主模拟挂接](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L198-L231) [作业结算](../../../raw/current/scripts/components/workable.lua#L106-L165) [出物与收尾](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L74-L108)

## 常见陷阱与限制

- **缩冰是地形操作**。`DestroyIceTileAtPoint` 只向 [[reference/components/oceanicemanager|海冰管理器]] 排队。延时检查时若任一在册大霜鲨距离破冰点不足 4，缩圈暂停任务重设为 85 帧，破冰再等 70～80 帧重试。[请求](../../../raw/current/scripts/components/sharkboimanager.lua#L673-L679) [回调](../../../raw/current/scripts/components/oceanicemanager.lua#L75-L92) [暂停与恢复](../../../raw/current/scripts/components/sharkboimanager.lua#L171-L182)
- **扩圈看玩家距离**。距场心小于当前半径加 `PLAYER_CAMERA_SEE_DISTANCE` 的范围内有可见玩家时，5 秒后重试。[扩圈门禁](../../../raw/current/scripts/components/sharkboimanager.lua#L299-L320) [距离检查](../../../raw/current/scripts/simutil.lua#L159-L172)
- **上钩基础机会**。禁用首领或处在 `BOSSSPAWNED` 时传给幸运判定的基础值从 0.2 降到 0.05。[条件](../../../raw/current/scripts/components/sharkboimanager.lua#L483-L492) [配置](../../../raw/current/scripts/tuning.lua#L7024-L7026)
- **兼容旧档**。能解析旧 `sharkboi` 单一 GUID 时先转为实体键表。只有此分支且阶段为 `BOSSSPAWNED` 又缺洞时，才移开场心附近半径 4 内非 FX、带 Transform 的对象并补洞。另有 `sharkbois` 列表时重建登记表并对可恢复个体调用 `TrackFishingHole`。最后重接事件。[恢复顺序](../../../raw/current/scripts/components/sharkboimanager.lua#L849-L900)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。初建与扩圈每点最多命中三次暗影，初建完工另设卷轴，暗影需 shark 与 epic 两标签及超过 1 秒的有效作业间隔。仅旧单体档特定阶段补洞，普通已建状态不重放完工。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496。覆盖组件全文、forest 装配行、TUNING 竞技场段；未覆盖 sharkboi/icefishing_hole prefab 内部与 oceanicemanager 瓦片实现。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、Lua 语法探测通过（见批级记录）。

相关：[[reference/components/sharkboimanagerhelper]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 3 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-09-rest）。

返回 [[index/reference/components/topics/combat|装备战斗与投射物]]
