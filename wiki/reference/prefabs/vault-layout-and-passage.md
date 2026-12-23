---
title: "宝库布局标记、边界碰撞与无效地砖"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "洞穴读入后按放置记录装配宝库大厅和内层布局。八个坐标标记供虚室登记、圣殿路标定位与落点选择，两套常驻网格处理角色碰撞，净化房的无效地砖标记影响虚室点传送寻路。"
aliases: ["vaultmarker_lobby_center", "vaultmarker_lobby_to_archive", "vaultmarker_lobby_to_vault", "vaultmarker_vault_center", "vaultmarker_vault_east", "vaultmarker_vault_north", "vaultmarker_vault_south", "vaultmarker_vault_west", "vaultcollision_lobby", "vaultcollision_vault", "vault_invalidtile", "宝库布局标记", "宝库边界碰撞", "宝库无效地砖", "宝库什么时候生成", "宝库虚室复进", "净化房传送寻路"]
tags: [prefab, worldgen, mechanism, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_markers.lua", "prefabs/vaultcollision.lua", "prefabs/vault_invalidtile.lua", "prefabs/lobbyvaultroom_defs.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_teleporter.lua", "prefabs/vault_lobby_exit.lua", "prefabs/vault_compass.lua", "prefabs/archive_props.lua", "prefabs/archive_orchestrina_main.lua", "prefabs/cave.lua", "prefabs/world.lua", "map/layouts.lua", "map/static_layouts/vault_lobby.lua", "map/static_layouts/vault_vault.lua", "map/static_layout.lua", "maputil.lua", "gamelogic.lua", "savefileupgrades.lua", "components/worldstaticlayouts.lua", "components/virtualroommanager.lua", "components/virtualroomset.lua", "components/virtualroomteleporter.lua", "componentutil.lua", "components/blinkstaff.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 宝库布局标记、边界碰撞与无效地砖

## 快速判断

- 大厅和内层的固定地形由洞穴世界装配。静态布局落下八个坐标标记，其中两个中心标记负责所属虚室集。可见的 [[reference/prefabs/vault-teleporter|圣殿路标]] 和 [[reference/prefabs/vault-decon-and-exit#大厅裂口|大厅裂口]] 有各自的互动工厂。[世界装配](../../../raw/current/scripts/prefabs/cave.lua#L487-L515) [标记注册](../../../raw/current/scripts/prefabs/vault_markers.lua#L431-L438)
- 两种 `vaultcollision_*` 处理角色边界碰撞。净化房的 `vault_invalidtile` 实体给宝库虚室点传送查询标记不可用瓦，连同实际地砖类型一起进入该查询。[碰撞网格](../../../raw/current/scripts/prefabs/vaultcollision.lua#L142-L177) [净化房标记](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1119-L1134) [传送寻路](../../../raw/current/scripts/componentutil.lua#L1344-L1357)

## 注册与构造

| 注册名 | 工厂与所属房间集 | 用途与证据 |
|---|---|---|
| `vaultmarker_lobby_center` | `lobbycenterfn`，主模拟挂 `virtualroomset`，声明 `LOBBYVAULT` 并禁用轮转。自身同时向 `LOBBYVAULT` 和 `VAULT` 登记为 `MARKER` | 大厅坐标原点、网格挂载点、内层安全回退点，并处理大厅出口配对。[大厅构造](../../../raw/current/scripts/prefabs/vault_markers.lua#L379-L405) [安全回退](../../../raw/current/scripts/prefabs/vault_markers.lua#L178-L185) [网格生成](../../../raw/current/scripts/prefabs/vault_markers.lua#L243-L265) |
| `vaultmarker_lobby_to_vault`、`vaultmarker_lobby_to_archive` | `lobbyfn`，主模拟向两集登记为 `MARKER` | 前者是内层返回大厅的落点、罗盘在大厅的指向及内层归位数据的坐标。后者参与八标记完整性检查，在静态布局中与大厅裂口同点。[工厂](../../../raw/current/scripts/prefabs/vault_markers.lua#L408-L428) [大厅布点](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L210-L239) [落点映射](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L60-L67) [罗盘](../../../raw/current/scripts/prefabs/vault_compass.lua#L50-L59) [内层归位](../../../raw/current/scripts/prefabs/vault_markers.lua#L112-L128) [完整性清单](../../../raw/current/scripts/prefabs/vault_markers.lua#L187-L208) |
| `vaultmarker_vault_center` | `centerfn`，主模拟挂 `virtualroomset`，声明 `VAULT` 并登记为 `MARKER` | 持有内层房间定义、原点、校验和轮换回调。[工厂和回调](../../../raw/current/scripts/prefabs/vault_markers.lua#L269-L311) [虚室组件取原点](../../../raw/current/scripts/components/virtualroomset.lua#L58-L67) |
| `vaultmarker_vault_north`、`vaultmarker_vault_east`、`vaultmarker_vault_south`、`vaultmarker_vault_west` | 通用 `fn`，主模拟向 `VAULT` 登记为 `MARKER` | 按打乱后的方向放内层路标，也为进门或房间互通提供落点。[工厂和登记](../../../raw/current/scripts/prefabs/vault_markers.lua#L73-L97) [内层布点](../../../raw/current/scripts/map/static_layouts/vault_vault.lua#L61-L115) [方向对标记](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L52-L67) |
| `vaultcollision_lobby`、`vaultcollision_vault` | `lobbyfn`／`vaultfn` 向同一工厂传入各自顶点。联网、静态物理，`WORLD` 组、掩码为 `CHARACTERS`，主模拟设置不持久化 | 匹配大厅与内层的静态外框，`staysthroughvirtualrooms` 使网格免于虚室卸载。[工厂](../../../raw/current/scripts/prefabs/vaultcollision.lua#L142-L177) [卸载过滤](../../../raw/current/scripts/components/virtualroomset.lua#L982-L985) |
| `vault_invalidtile` | `fn`，联网、无动画或物理组件，`NOBLOCK`／`NOCLICK`，睡醒或休眠回调与移除回调均在主模拟早退前配置 | 记录该实体所在的地砖。[首次登记与查询](../../../raw/current/scripts/prefabs/vault_invalidtile.lua#L3-L29) [工厂与注册](../../../raw/current/scripts/prefabs/vault_invalidtile.lua#L31-L54) |

标记工厂共用 `CLASSIFIED`、Transform 和无网络构造，客户端若构造则排移除。八个实际注册见文件返回表。这些对象为内部实体，标题采用功能描述，简中 `.po` 的各自 `STRINGS.NAMES.<注册名大写>` 精确键均未命中。[通用构造](../../../raw/current/scripts/prefabs/vault_markers.lua#L77-L96) [其余工厂与注册](../../../raw/current/scripts/prefabs/vault_markers.lua#L269-L280) [大厅侧工厂及总注册](../../../raw/current/scripts/prefabs/vault_markers.lua#L379-L438)

## 关联机制导航

| 组件或对象 | 实际接线与入口 |
|---|---|
| [[reference/components/worldstaticlayouts|worldstaticlayouts]] | 洞穴登记 `VAULT` 的布局回调，再由世界 `OnLoadPostPass` 调用放置。组件按 `placedlayouts` 跳过已经放过的布局。[登记](../../../raw/current/scripts/prefabs/cave.lua#L552-L559) [实际执行](../../../raw/current/scripts/prefabs/world.lua#L399-L401) [保存与跳过](../../../raw/current/scripts/components/worldstaticlayouts.lua#L18-L49) |
| [[reference/components/virtualroommanager|virtualroommanager]] 与 [[reference/components/virtualroomset|virtualroomset]] | 前者接收世界 `ms_register_virtualroom_entity`、`ms_unregister_virtualroom_entity`，维护 `MARKER` 和 `TELEPORTER` 等上下文。标记登记选 `onlyoneprefab=true` 时，同房间集同上下文的旧同名实体会被移除。两中心装 `virtualroomset`，分别采用大厅与内层定义。[事件和去重](../../../raw/current/scripts/components/virtualroommanager.lua#L36-L119) [大厅定义](../../../raw/current/scripts/prefabs/lobbyvaultroom_defs.lua#L1-L16) [内层定义](../../../raw/current/scripts/prefabs/vault_markers.lua#L283-L309) |
| [[reference/components/virtualroomteleporter|virtualroomteleporter]] 与圣殿路标 | 路标以 `TELEPORTER` 上下文登记，组件恢复逻辑与打乱方向，宿主提供目的坐标覆盖。大厅 `IN` 用内层南标记，内层 `OUT` 用大厅通往内层的标记。内层按逻辑方向查目的房连边，再按目的房的打乱后方向取四向标记。场景布路标使用当前房打乱后方向，`OUT` 的内层实体位置用南标记。[组件读档](../../../raw/current/scripts/components/virtualroomteleporter.lua#L164-L176) [路标登记](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L500-L504) [落点覆盖](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L89-L130) [两种映射](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L52-L67) [路标布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L135-L187) |
| 大厅裂口与钥石试炼裂口 | `LOBBYVAULT` 校验要求已登记的 `vault_lobby_exit` 和 `archive_portal`，前者以档案传送门实体为实际回程目标。`VAULT` 校验另给 `vault_key_exit` 设置档案馆小合奏机目标。大厅裂口绳子等交互见 [[reference/prefabs/vault-decon-and-exit|宝库裂口]]。[大厅校验和绑目标](../../../raw/current/scripts/prefabs/vault_markers.lua#L321-L376) [档案传送门登记](../../../raw/current/scripts/prefabs/archive_props.lua#L1133-L1141) [试炼裂口绑定](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L223) [两种裂口登记](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L405-L413) [小合奏机登记](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L424-L429) |

## 洞穴布局的初装与补放

1. **新世界首次载入。** 洞穴登记 `CreateLayout_Vault`。载入先恢复世界持久数据和地图对象，再为这些对象回接引用，最后由世界后处理调用 `PlaceLayouts()`。没有 `placedlayouts.VAULT` 时，在已登记的档案传送门附近沿螺旋搜索，先放 `Vault_Lobby`，同一次调用紧接着搜索并放 `Vault_Vault`。候选地块按当时的地图瓦类型筛选，刚铺下的大厅地砖也参与不可通行瓦检查。包围盒检查只纳入已有原点与包围盒的已登记虚室集。新放大厅中心的 `virtualroomset` 排零延时任务设置原点，本次内层搜索时新大厅的地砖已落地，原点仍待任务设置。带组件保存数据的虚室可在 `OnLoad` 的 `DoInit()` 中提前设置原点。缺档案传送门、缺布局定义或找不到必需落点时，回调返回失败，放置组件断言，只有成功才记录已放置。[世界载入与回接](../../../raw/current/scripts/gamelogic.lua#L579-L581) [对象和世界后处理](../../../raw/current/scripts/gamelogic.lua#L613-L629) [布局定义](../../../raw/current/scripts/map/layouts.lua#L1205-L1228) [选择地块并放置](../../../raw/current/scripts/prefabs/cave.lua#L487-L515) [地块过滤](../../../raw/current/scripts/maputil.lua#L428-L481) [落地与拓扑登记](../../../raw/current/scripts/maputil.lua#L503-L529) [大厅中心布局记录](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L199-L206) [包围盒检查](../../../raw/current/scripts/components/virtualroommanager.lua#L202-L224) [原点取值](../../../raw/current/scripts/components/virtualroomset.lua#L590-L596) [原点初始化任务](../../../raw/current/scripts/components/virtualroomset.lua#L58-L67) [同步初始化](../../../raw/current/scripts/components/virtualroomset.lua#L77-L86) [组件读档](../../../raw/current/scripts/components/virtualroomset.lua#L1222-L1251) [完成标记](../../../raw/current/scripts/components/worldstaticlayouts.lua#L18-L33)
2. **旧洞穴档。** 仍缺有效 `placedlayouts.VAULT` 的档使用同一后处理补放。5.25 迁移碰到旧 `vaultroommanager.spawnedlayouts` 时写入已放标记，以避免重放静态布局。该迁移还把旧房间记录接到中心标记，并用旧 `vaultmarker_lobby_to_vault` 的坐标补 `IN` 路标。新静态布局自身则携带 `IN`／`IN`、房间集 `VAULT` 字段，经布局属性解析和组件 `OnLoad` 注入。版本迁移的其余分支见 [[reference/mechanisms/vault-virtualroom-migration#关键流程|vault→virtualroom 迁移]]。[布置记录读档](../../../raw/current/scripts/components/worldstaticlayouts.lua#L35-L49) [旧档完成字段](../../../raw/current/scripts/savefileupgrades.lua#L1423-L1445) [旧档房间与入口](../../../raw/current/scripts/savefileupgrades.lua#L1517-L1535) [注入旧档入口](../../../raw/current/scripts/savefileupgrades.lua#L1553-L1573) [新布局路标属性](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L332-L342) [点分属性解析](../../../raw/current/scripts/map/static_layout.lua#L93-L110) [加载布局对象](../../../raw/current/scripts/maputil.lua#L483-L497) |

## 虚室的首次布置、复进与读档

- **有齐八个标记时。** 世界管理器接收实体登记，初始化期间将通知排队，内层中心再延到任务中校验完整性。首次校验成功时在大厅中心与内层中心各放一套边界网格，并调用 `SetRoom(1)`，此房号是 `mask1`。已经标记为有效且再次收到登记变动时会早退。由有效变成不完整时切房号 0。大厅有独立的出口绑定校验。[登记队列](../../../raw/current/scripts/components/virtualroommanager.lua#L41-L59) [递送队列](../../../raw/current/scripts/components/virtualroommanager.lua#L300-L309) [八标记检查与状态转换](../../../raw/current/scripts/prefabs/vault_markers.lua#L187-L265) [首房声明](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1237-L1247)
- **在固定壳内换房。** 切房时先卸载与保存当前房，再显示目标房。目标无实体保存记录时先铺该房地砖，再执行 `CreateRoomEntities`；有记录时同样恢复房间的设定地砖，实体走 `SpawnSaveRecord` 与 `LoadPostPass`。相关物件见 [[reference/prefabs/vault-furniture-and-pillar#布点与存档|圆桌、矮凳和柱]]、[[reference/prefabs/vault-room-controls|理智光环与房间机关]]、[[reference/prefabs/lightsout-trial|熄灯试炼]] 和 [[reference/prefabs/vault-key-trial|钥石试炼]]。内层无人时中心还可下一 tick 尝试用大厅入口点数据把虚室归到 `mask1`，失败时直接 `SetRoom(1)`。[进出和保存](../../../raw/current/scripts/components/virtualroomset.lua#L669-L718) [装配或回接](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1195) [无人归位](../../../raw/current/scripts/prefabs/vault_markers.lua#L112-L141)
- **已装配世界读档。** 世界跳过已完成的静态布局，标记随实体重建重新登记，中心的 `virtualroomset` 读取正在显示的房号和其余房间保存记录，当前场上的实体由世界读入和回接。八标记校验仍会重建不持久化的网格，并调用 `SetRoom(1)`。若加载后已经是房号 1，该调用就地保留当前房。若房号不同，则走切房流程。[世界实体回接](../../../raw/current/scripts/gamelogic.lua#L613-L629) [组件存读](../../../raw/current/scripts/components/virtualroomset.lua#L1209-L1250) [校验后建网与归首房](../../../raw/current/scripts/prefabs/vault_markers.lua#L243-L265) [同房早退条件](../../../raw/current/scripts/components/virtualroomset.lua#L700-L717)

## 边界碰撞与净化房传送寻路

- **边界网格。** 两套网格由中心检查生成，到各自中心坐标就位，并监听对应中心的 `onremove` 以移除自己。大厅一侧的创建门禁读取内层中心的 `inst.vaultcollision`，创建结果才写到 `lobbycenter.vaultcollision`；内层一侧检查并写回内层中心。代码由标记完整性触发，净化房拉杆控制的是另一组 [[reference/prefabs/vault-decon-and-exit#碰撞主体|内殿屏障碰撞]]。[挂载、门禁和清理](../../../raw/current/scripts/prefabs/vault_markers.lua#L243-L265) [网格物理与标签](../../../raw/current/scripts/prefabs/vaultcollision.lua#L142-L177)
- **净化房无效地砖标记。** `decon1` 首次构造在中心 3×3 加南北各一格，共 11 个 `vault_invalidtile`。每个标记首次触发睡眠或唤醒更新时，把自身所处瓦坐标写成 `true`，再移除两种回调。实体移除时清空该格。它的工厂没有地砖写入，也没有物理，数据消费是 `VAULT` 的 `IsTileInvalidForPathing`，把标记和实际地砖的无效判定取或。点传送权限查询检查同一虚室集内的起点与八邻域连通性，懒人魔杖在发起和真正瞬移前都走这个权限检查。[净化房额外标记](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1119-L1134) [标记存取与工厂](../../../raw/current/scripts/prefabs/vault_invalidtile.lua#L3-L54) [注册路径回调](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L9-L15) [八邻域连通性](../../../raw/current/scripts/componentutil.lua#L1253-L1317) [点传送查询入口](../../../raw/current/scripts/componentutil.lua#L1344-L1357) [权限查询](../../../raw/current/scripts/componentutil.lua#L1390-L1408) [懒人魔杖两次检查](../../../raw/current/scripts/components/blinkstaff.lua#L51-L67)

## 常见陷阱与限制

- `vaultmarker_lobby_to_archive` 的已核验用途为大厅固定布点、双房间集标记登记和八标记完整性门禁。对当前 Lua 精确检索该注册名只定位到布局、洞穴预制体清单、工厂注册和门禁。裂口实际绑定使用档案传送门的实体引用，尚未找到读取这一标记坐标的额外通行入口。[同点布置](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L221-L239) [洞穴清单](../../../raw/current/scripts/prefabs/cave.lua#L187-L194) [门禁](../../../raw/current/scripts/prefabs/vault_markers.lua#L187-L208) [大厅绑定](../../../raw/current/scripts/prefabs/vault_markers.lua#L364-L375)
- 大厅的两枚方向标记同时登记进两房间集，主模拟的 `lobbyfn` 和大厅中心共用 `OnRemove_lobby`。移除时依次向世界发两次 `ms_unregister_virtualroom_entity`，载荷带 `inst` 和 `context = MARKER`，`roomsetname` 先为 `LOBBYVAULT`，再为 `VAULT`。只有通用 `OnRemove` 单独撤销 `VAULT` 登记。动态替换、删标记后再补与静态初装应分别看对应回调。[通用移除](../../../raw/current/scripts/prefabs/vault_markers.lua#L73-L75) [大厅方向标记](../../../raw/current/scripts/prefabs/vault_markers.lua#L408-L428) [大厅共用移除](../../../raw/current/scripts/prefabs/vault_markers.lua#L316-L319)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。两枚大厅方向标记与大厅中心共用移除回调，依次注销 LOBBYVAULT 和 VAULT 的 MARKER 登记。仅静态核对，未实机测试。
- Steam build 26797476 源码审阅覆盖十一注册、静态装配、旧档补放、标记消费者、复进与读档回接，以及碰撞和净化房点传送权限。
- 未找到大厅通档案馆标记的另一个坐标消费者。引擎物理与网络时序未实测，未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
