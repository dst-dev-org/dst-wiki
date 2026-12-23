---
title: 普通斧头随玩家从地表进洞穴后怎样接续耐久
created: 2026-12-05
updated: 2026-12-20
type: mechanism
summary: 原版地表进洞穴时，留在玩家主物品栏的部分耐久普通斧头写入玩家记录，来源端将该记录序列化后交给引擎。洞穴端收到玩家记录后重建斧头并应用 uses。远端格面构造、刷新或收到耐久事件时，按新斧头的可读同步值更新显示。
aliases: [进洞后斧头耐久, 地表到洞穴随身物品, 主物品栏跨分片, 玩家迁移保存剩余次数, StartMigration]
tags: [mechanism, lifecycle, data, item, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, componentactions.lua, components/finiteuses.lua, components/inventory.lua, components/inventory_replica.lua, components/inventoryitem_replica.lua, components/playerspawner.lua, components/worldmigrator.lua, componentutil.lua, entityreplica.lua, entityscript.lua, mainfunctions.lua, networkclientrpc.lua, networking.lua, prefabs/axe.lua, prefabs/cave_entrance.lua, prefabs/inventoryitem_classified.lua, prefabs/player_common.lua, prefabs/world.lua, shardnetworking.lua, stategraphs/SGwilson.lua, tuning.lua, widgets/inventorybar.lua, widgets/itemtile.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通斧头随玩家从地表进洞穴后怎样接续耐久

## 快速判断

- 以原版常规双分片世界为例，一名玩家从地表的已打开洞穴入口出发，主物品栏留有一把可保存的部分耐久普通斧头 `axe`。若还剩 99 次，玩家记录表 `record` 的 `record.data.inventory.items[k].data.finiteuses.uses` 保存 `99`，`k` 为主栏槽位。来源端将整张玩家记录表序列化成字符串交给引擎。[会话序列化](../../../../raw/current/scripts/networking.lua#L303-L318) [记录的持久化数据](../../../../raw/current/scripts/entityscript.lua#L308-L315) [主栏记录](../../../../raw/current/scripts/components/inventory.lua#L192-L202) [剩余次数](../../../../raw/current/scripts/components/finiteuses.lua#L48-L56)
- 洞穴端的玩家会话恢复入口若收到这份记录，先构造新斧头再应用 `uses`，本例恢复为 99/100。远端格面的构造或刷新能主动读耐久，已登记的 `percentuseddirty` 回调也能发出耐久事件。同步值可读且成功传到新斧头的格面时，显示 `99%`。关联的重建和格面读取复用 [[reference/mechanisms/network-state/axe-durability-save-load|普通斧头退出读档后的耐久恢复]]。[会话恢复](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [主栏加载](../../../../raw/current/scripts/components/inventory.lua#L293-L303) [格面远端读取](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L417) [耐久回调](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L167)

## 关键流程

### 地表主模拟交出玩家会话

1. 打开的地表洞穴入口 `cave_entrance_open` 挂载 [[reference/components/worldmigrator|worldmigrator]]，按 `shard_name = "Caves"` 匹配目标。分片就绪与门户登记都能触发绑定。入口可用且显示动作时，`migrator` 标签让组件动作收集 `MIGRATE`，主模拟状态 `migrate` 在动画完成时执行该动作，调用门户的 `Activate(doer)`。[入口注册](../../../../raw/current/scripts/prefabs/cave_entrance.lua#L243-L245) [入口组件](../../../../raw/current/scripts/prefabs/cave_entrance.lua#L134-L135) [洞穴分片名](../../../../raw/current/scripts/prefabs/cave_entrance.lua#L224-L227) [分片就绪绑定](../../../../raw/current/scripts/shardnetworking.lua#L92-L108) [门户登记与首次绑定](../../../../raw/current/scripts/components/worldmigrator.lua#L34-L35) [首次绑定分支](../../../../raw/current/scripts/shardnetworking.lua#L125-L139) [状态标签](../../../../raw/current/scripts/components/worldmigrator.lua#L13-L18) [动作收集](../../../../raw/current/scripts/componentactions.lua#L1004-L1008) [进入状态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1458) [动画结束](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L19657-L19677) [动作执行](../../../../raw/current/scripts/actions.lua#L4110-L4116)
2. `Activate` 有目标分片且玩家未在退出流程中时，向世界发出 `ms_playerdespawnandmigrate`，附玩家、源门户 ID 和目标分片 ID。世界挂载的 [[reference/components/playerspawner|playerspawner]] 监听该事件，先禁用控制、停止移动并淡出，再延后执行 `PlayerRemove`。它先调用 `player:OnDespawn(migrationdata)`。玩家清理在有迁移数据时跳过按游戏模式配置的整栏掉落分支，仍会按 `irreplaceable` 标签掉落物品。本文以随后仍在主栏的可保存斧头为准。[玩家激活分支](../../../../raw/current/scripts/components/worldmigrator.lua#L198-L211) [世界组件](../../../../raw/current/scripts/prefabs/world.lua#L589) [事件监听](../../../../raw/current/scripts/components/playerspawner.lua#L211-L216) [淡出与回调](../../../../raw/current/scripts/components/playerspawner.lua#L134-L157) [清理与延后](../../../../raw/current/scripts/components/playerspawner.lua#L81-L103) [迁移掉落分支](../../../../raw/current/scripts/prefabs/player_common.lua#L1439-L1444) [标签掉落](../../../../raw/current/scripts/prefabs/player_common.lua#L1463) [主栏标签检查](../../../../raw/current/scripts/components/inventory.lua#L1813-L1821)
3. `PlayerRemove` 为玩家写入 `migration`。其中 `worldid` 是**来源分片**，`portalid` 是源门户，`sessionid` 取自来源世界的会话标识。玩家的 `OnSave` 将这张表放进玩家记录的 `record.data.migration`。`SerializeUserSession` 要求玩家对象存在、`userid` 非空，且当前是服务器端或该玩家就是本地 `ThePlayer`。本例由来源分片服务器取玩家记录，序列化后调用 `TheNet:SerializeUserSession`。`PlayerRemove` 随后移除来源端玩家实体，再调用 `TheShard:StartMigration(userid, migrationdata.worldid)`。这里的第二个参数来自事件，指**目标分片**。[保存与发起的次序](../../../../raw/current/scripts/components/playerspawner.lua#L81-L103) [记录的迁移字段](../../../../raw/current/scripts/prefabs/player_common.lua#L1213-L1217) [序列化门禁与参数](../../../../raw/current/scripts/networking.lua#L303-L318)

主栏保存逐件检查 `persists`，再取物品的 `GetSaveRecord()`；物品的 `data` 收集各组件的持久字段。斧头在出发前的最新剩余次数以序列化时仍在槽内的实例为准。完整字段和持久化条件见 [[reference/mechanisms/network-state/axe-durability-save-load#剩余次数进到玩家存档哪里|剩余次数进到玩家存档哪里]]。[栏位记录](../../../../raw/current/scripts/components/inventory.lua#L192-L206) [实体记录](../../../../raw/current/scripts/entityscript.lua#L308-L315) [组件数据收集](../../../../raw/current/scripts/entityscript.lua#L1936-L1946)

### 洞穴主模拟用收到的记录重建斧头

1. 若引擎在洞穴端调用 `ResumeExistingUserSession(data, guid)`，参数 `data` 是玩家记录表，对应前文的 `record`。服务器从 `Ents[guid]` 找到玩家后，调用 `SetPersistData(data.data or {})`，传入记录里的玩家持久化数据表，缺表时传空表。玩家 `OnPreLoad` 先从持久化数据表读取 `migration`。随后 `SetPersistData` 把 `inventory` 字段交给库存组件的 `OnLoad`，它对主栏子记录调用 `SpawnSaveRecord`，生成成功后以记录槽位 `k` 调用 `GiveItem(item, k)`。[会话恢复入口](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [预加载迁移数据](../../../../raw/current/scripts/prefabs/player_common.lua#L1255-L1262) [玩家钩子装配](../../../../raw/current/scripts/prefabs/player_common.lua#L2938-L2942) [数据分派](../../../../raw/current/scripts/entityscript.lua#L1996-L2021) [主栏物品加载](../../../../raw/current/scripts/components/inventory.lua#L293-L303)
2. `SpawnSaveRecord` 在归栏前按记录构造新 `axe`，并应用组件数据。常规世界的原版普通斧头从 100/100 起步，`FiniteUses:OnLoad` 遇到 `uses` 才调用 `SetUses`，因此本例恢复到 99/100。缺少 `finiteuses` 数据块或块内没有 `uses` 时，保留构造值。细节见 [[reference/mechanisms/network-state/axe-durability-save-load#主模拟先构造物品再恢复组件|主模拟先构造物品再恢复组件]]。[按记录构造](../../../../raw/current/scripts/mainfunctions.lua#L464-L477) [应用数据](../../../../raw/current/scripts/mainfunctions.lua#L503) [普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291) [组件构造](../../../../raw/current/scripts/prefabs/axe.lua#L100-L116) [上限](../../../../raw/current/scripts/tuning.lua#L157) [次数恢复条件](../../../../raw/current/scripts/components/finiteuses.lua#L54-L67)
3. `ResumeExistingUserSession` 应用玩家数据后调用 `SpawnAtLocation`。有迁移数据且其来源分片 ID 不同于当前分片时，`playerspawner` 调用 `GetMigrationPortalLocation`。它按来源分片和源门户 ID 查配对门户，找到时按该门户的位置选点。本例的门户事件未传目标坐标，写出的 `migration` 无 `dest_x`、`dest_y`、`dest_z`，所以找不到配对门户时退到 `GetAnySpawnPoint()`。`SpawnAtLocation` 在迁移分支结束前清除玩家的迁移字段。这些步骤发生在主栏恢复之后。[从恢复到落地](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2139) [迁移落点与清理](../../../../raw/current/scripts/components/playerspawner.lua#L238-L262) [配对条件](../../../../raw/current/scripts/components/worldmigrator.lua#L145-L146) [门户查找](../../../../raw/current/scripts/componentutil.lua#L1097-L1107) [按门户选点](../../../../raw/current/scripts/componentutil.lua#L1109-L1127) [坐标分支](../../../../raw/current/scripts/componentutil.lua#L1128-L1134) [默认选点](../../../../raw/current/scripts/componentutil.lua#L1139) [门户事件载荷](../../../../raw/current/scripts/components/worldmigrator.lua#L208) [坐标字段来源](../../../../raw/current/scripts/components/playerspawner.lua#L87-L94)

### 客户端在目标世界重新读取

Lua 提供 `MigrateToServer` 作为重连接口，它通过 `StartNextInstance` 发起 `JOIN_SERVER`。该入口中远端客户端在特定条件下也会调用 `SerializeUserSession(ThePlayer)`，源码注释说明这里在玩家停用前保存本地小地图。洞穴侧的斧头恢复依据服务器玩家记录。[客户端重连入口](../../../../raw/current/scripts/networking.lua#L646-L668) [服务器恢复](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125)

新斧头在洞穴主模拟的 `inventoryitem` replica 构造时创建自己的 `inventoryitem_classified`。恢复 `SetUses(99)` 发出 `percentusedchange`，监听者把比例 0.99 编成字节 99，classified 本身设为 `persists = false`。[创建与监听](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L16) [已恢复次数发事件](../../../../raw/current/scripts/components/finiteuses.lua#L64-L67) [比例](../../../../raw/current/scripts/components/finiteuses.lua#L116-L118) [字节编码](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L29) [classified 保存属性](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L251-L253)

客户端物品栏从目标世界的玩家 `replica.inventory:GetItems()` 取得主栏物品。格面为空或绑定的是别的实例时，物品栏刷新会为新斧头建 `ItemTile`，否则刷新已有格面。classified 的复制回调取得父物品并尝试挂接，`AttachClassified` 记录引用和移除回调，`RegisterNetListeners` 登记事件回调。这些步骤只准备读取所需的对象和监听。[主栏读侧](../../../../raw/current/scripts/components/inventory_replica.lua#L332-L338) [物品栏刷新](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1424) [复制回调](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L7-L14) [挂接入口](../../../../raw/current/scripts/entityreplica.lua#L88-L94) [记录引用](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L71-L74) [登记监听](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L174)

- **格面主动读。** `ItemTile` 构造末尾调用 `Refresh()`，已有格面也可经 `Refresh()` 重读。远端分支调用新斧头的 `replica.inventoryitem:DeserializeUsage()`，此调用检查 classified 已挂接才转给它解码。[构造首读](../../../../raw/current/scripts/widgets/itemtile.lua#L378) [刷新入口](../../../../raw/current/scripts/widgets/itemtile.lua#L384) [远端读取](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L417) [转发条件](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L262)
- **同步事件触发读。** classified 的监听已经登记后，处理 `percentuseddirty` 时会直接调用 `DeserializePercentUsed`。[耐久字段的 dirty 事件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L198) [注册延后](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L242-L247) [事件和回调](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L167)

任一路径执行到解码时，classified 须有父斧头且字节值有别于初始哨兵 `255`。字节为 99 时，解码在父斧头上发出带 0.99 的 `percentusedchange`，已监听这把斧头的格面将它显示为 `99%`。本地与远端的读法见 [[reference/mechanisms/network-state/axe-durability-save-load#持有者的物品格重新读取恢复值|持有者的物品格重新读取恢复值]]。[初始字节](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L219) [解码门槛及发事件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [格面监听](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) [格面格式化](../../../../raw/current/scripts/widgets/itemtile.lua#L595-L599)

## 常见陷阱与限制

- **玩家会话与分片消息各有入口。** 斧头在玩家主栏时，本例走玩家事件与会话迁移。当传给 `Activate` 的是物品本身时，组件另有 `Shard_CreateTransaction_TransferInventoryItem` 分支。API11 的 [[reference/api/network/mod-rpc-to-shard|SendModRPCToShard]] 用于向另一个分片发送模组请求，接收端按命名空间和编号找到处理函数后入队。玩家分支的保存调用和会话恢复属于上述玩家链路，API11 的收件成功无法验证会话已迁移。[玩家与物品分支](../../../../raw/current/scripts/components/worldmigrator.lua#L198-L229) [物品事务入口](../../../../raw/current/scripts/shardnetworking.lua#L296-L304) [模组发送](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929) [模组收件](../../../../raw/current/scripts/networkclientrpc.lua#L1978-L1989)
- **从两端的可观察值定位问题。** 洞穴主模拟若恢复为 100/100，先核实际收到的玩家记录有没有这把斧头的 `uses`，再查对应物品是否成功构造和归栏。若主模拟已恢复为 99/100 而远端格面还没显示，先查目标槽、classified 的父实体和耐久字节，再查是否实际执行了格面读取或 `percentuseddirty` 回调，以及格面是否监听了父斧头的事件。[归栏入口](../../../../raw/current/scripts/components/inventory.lua#L293-L303) [恢复门槛](../../../../raw/current/scripts/components/finiteuses.lua#L54-L58) [格面绑定](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1424) [主动读](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L417) [dirty 监听](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L167) [解码门槛](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [格面监听](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300)

## 验证记录

- 2026-12-05 按 Steam buildid 26797476 审阅地表洞穴入口绑定、玩家迁移事件与序列化、洞穴侧的玩家恢复入口、主栏斧头重建与持有者格面读取。
- 会话记录在引擎内的保存、选取、传递及完成条件，客户端重连接口和目标端恢复入口的原生触发时序，以及物品就绪、classified 挂接、格面读取和 dirty 通知在目标侧的实际先后均待核验。
- 未运行游戏或双分片实验。99/100 为会话记录按预期交接时的源码推导，`99%` 还取决于客户端成功读取同步值并更新格面。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期索引]]。
