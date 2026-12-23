---
title: 普通斧头退出读档后怎样恢复耐久
created: 2026-12-05
updated: 2026-12-20
type: mechanism
summary: 原版常规世界的普通斧头随玩家主物品栏读档时，存档含 uses 则恢复剩余次数，缺 uses 则沿用构造时的 100/100，持有者的物品格再读取由当前次数算出的耐久。
aliases: [斧头读档耐久, 退出重进后物品耐久, 剩余次数存档, finiteuses.uses]
tags: [mechanism, lifecycle, data, item, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/finiteuses.lua, components/inventory.lua, components/inventoryitem_replica.lua, entityreplica.lua, entityscript.lua, gamelogic.lua, mainfunctions.lua, networking.lua, prefabs/axe.lua, prefabs/inventoryitem_classified.lua, prefabs/player_common.lua, screens/redux/pausescreen.lua, shardindex.lua, tuning.lua, widgets/inventorybar.lua, widgets/itemtile.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通斧头退出读档后怎样恢复耐久

## 快速判断

- 以原版常规世界、正常保存退出时仍在玩家主栏格里的一把部分耐久 `axe` 为例。斧头记录中的 `data.finiteuses.uses` 保存剩余次数。若还剩 99 次，保存值就是 `99`。[存档字段](../../../../raw/current/scripts/components/finiteuses.lua#L48-L51) [主栏保存](../../../../raw/current/scripts/components/inventory.lua#L192-L202)
- 读档先按普通斧头的定义建实例，初始为 100/100，再应用记录中的 `uses`，本例恢复为 99/100。满耐久普通斧头省略这项组件数据，读回时沿用构造值。[斧头默认值](../../../../raw/current/scripts/prefabs/axe.lua#L110-L116) [上限](../../../../raw/current/scripts/tuning.lua#L157) [构造与装载](../../../../raw/current/scripts/mainfunctions.lua#L464-L474) [应用存档](../../../../raw/current/scripts/mainfunctions.lua#L503)
- 主模拟的 `SetUses` 按 `current / total` 发出 `percentusedchange`，物品 replica 的监听者调用 classified 将比例写成整数同步值。远端格面经 replica 请求读取，classified 有有效字节和父物品时解码，格面用解码后的比例生成文字。[事件](../../../../raw/current/scripts/components/finiteuses.lua#L64-L67) [比例](../../../../raw/current/scripts/components/finiteuses.lua#L116-L117) [主模拟监听](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L16) [编解码](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L29) [远端读取](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L417) [格面文字](../../../../raw/current/scripts/widgets/itemtile.lua#L595-L599)

## 关键流程

### 剩余次数进到玩家存档哪里

`FiniteUses:OnSave()` 在当前次数与总次数不同，或 `doesnotstartfull` 为真时写出 `{ uses = self.current }`。普通斧头按满次数构造，满耐久时这一项可省。存档保留次数的数值，包含小数次数。总次数、比例、网络字节和格面文字分别来自构造或运行期计算。组件自身的存读接口见 [[reference/components/finiteuses#生命周期|有限使用次数的生命周期]]。[保存条件](../../../../raw/current/scripts/components/finiteuses.lua#L44-L56) [普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291) [斧头构造](../../../../raw/current/scripts/prefabs/axe.lua#L110-L116)

1. 暂停菜单确认退出走 `DoRestart(true)`。主模拟先对 `AllPlayers` 调用 `OnDespawn`，再经 `ShardGameIndex:SaveCurrent` 进入 `SaveGame`。正常退出时以清理完成后的物品所在位置为准。本例假定斧头仍在主栏。[确认退出](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L204-L215) [退出保存](../../../../raw/current/scripts/mainfunctions.lua#L1760-L1785) [分片存档入口](../../../../raw/current/scripts/shardindex.lua#L307-L319) [退出后的掉落条件](../../../../raw/current/scripts/prefabs/player_common.lua#L1439-L1463)
2. `SaveGame` 对有非空 `userid` 的玩家调用 `SerializeUserSession`。它取得玩家的 `GetSaveRecord()`，将记录序列化后交给 `TheNet:SerializeUserSession`。[玩家保存入口](../../../../raw/current/scripts/mainfunctions.lua#L1202-L1207) [序列化](../../../../raw/current/scripts/networking.lua#L303-L318)
3. `GetSaveRecord` 将 `GetPersistData()` 的结果放进 `record.data`，后者按组件名收集各 `OnSave()` 返回的非空表。玩家的 `Inventory:OnSave` 对 `persists` 为真的主栏物品逐件取得 `GetSaveRecord()`，所以第 `k` 格斧头的剩余次数在玩家记录的 `data.inventory.items[k].data.finiteuses.uses`。退出时仍装备的同类物品记录在 `data.inventory.equip[k]`。[记录身份](../../../../raw/current/scripts/entityscript.lua#L248-L252) [记录数据](../../../../raw/current/scripts/entityscript.lua#L313) [组件收集](../../../../raw/current/scripts/entityscript.lua#L1936-L1943) [主栏与装备记录](../../../../raw/current/scripts/components/inventory.lua#L192-L210)

如果保存时斧头在光标上（`activeitem`）、`persists` 为真，且对应装备槽未装备同一实体，物品记录写入 `data.inventory.activeitem`。读档时这一分支重建成功后调用 `GiveItem(item)`。[光标格面](../../../../raw/current/scripts/widgets/inventorybar.lua#L1387-L1398) [光标物品保存](../../../../raw/current/scripts/components/inventory.lua#L219-L220) [光标物品载入](../../../../raw/current/scripts/components/inventory.lua#L316-L320)

### 主模拟先构造物品再恢复组件

1. 服务端恢复玩家会话的 Lua 入口 `ResumeExistingUserSession(data, guid)` 从 `Ents[guid]` 找到玩家，将 `data.data or {}` 交给该玩家的 `SetPersistData`。玩家预装了 `inventory` 组件，分派后 `Inventory:OnLoad` 逐格调用 `SpawnSaveRecord(v, newents)`。生成成功后，主栏分支再 `GiveItem(item, k)`，装备分支再 `Equip(item)`。[玩家会话恢复](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [玩家组件](../../../../raw/current/scripts/prefabs/player_common.lua#L2717) [组件分派](../../../../raw/current/scripts/entityscript.lua#L2000-L2021) [主栏与装备载入](../../../../raw/current/scripts/components/inventory.lua#L293-L311)
2. `SpawnSaveRecord` 先以 `saved.prefab` 和记录的皮肤参数创建新实例，再设位置并检查实体有效性。普通 `axe` 在主模拟、非 `quagmire` 分支安装 `finiteuses`，设置 `total` 和 `current` 为 `TUNING.AXE_USES`，原版常规值为 100。工厂返回后，`SpawnSaveRecord` 还会应用保存的组件数据。[生成与有效性](../../../../raw/current/scripts/mainfunctions.lua#L464-L477) [构造分支](../../../../raw/current/scripts/prefabs/axe.lua#L94-L116) [上限默认](../../../../raw/current/scripts/tuning.lua#L157) [应用存档](../../../../raw/current/scripts/mainfunctions.lua#L503)
3. 新实例的 `SetPersistData` 先调用数据中对应组件的 `OnLoad`，然后调用实体自己的 `inst.OnLoad`（若有）。`FiniteUses:OnLoad` 遇到非 `nil` 的 `uses` 时执行 `SetUses(data.uses)`。缺少 `finiteuses` 数据块时，分派循环跳过该组件。数据块存在但缺 `uses` 时，组件的 `OnLoad` 沿用构造值。[组件分派](../../../../raw/current/scripts/entityscript.lua#L2000-L2015) [实体回调](../../../../raw/current/scripts/entityscript.lua#L2019-L2020) [恢复次数](../../../../raw/current/scripts/components/finiteuses.lua#L54-L67)

### 世界实体的映射与后置加载

对仍在地上且符合 `SaveGame` 保存条件的普通斧头，世界存档按 prefab 分组保存其记录，载入时 `PopulateWorld` 补回记录内省略的 `prefab`，再调用同一个 `SpawnSaveRecord`。当调用方传入 `newents`，它在 `SetPersistData` 前把新实体与数据登记进去：记录有 `saved.id` 时用该 ID 为键，否则用新实体为键。世界实体循环完成后，`PopulateWorld` 才逐个调用 `LoadPostPass(newents, data)`。普通玩家会话恢复入口在调用玩家 `SetPersistData` 时省略这个映射；斧头的标量恢复在组件 `OnLoad` 中当场完成。[世界记录](../../../../raw/current/scripts/mainfunctions.lua#L1117-L1134) [登记新实体](../../../../raw/current/scripts/mainfunctions.lua#L485-L490) [世界载入与后置阶段](../../../../raw/current/scripts/gamelogic.lua#L614-L629) [后置回调分派](../../../../raw/current/scripts/entityscript.lua#L1972-L1983) [玩家入口](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125)

眼骨怎样通过 `newents` 找回重建的切斯特，见 [[reference/mechanisms/network-state/saved-entity-reference-rebind#世界载入分两步恢复对象和关系|眼骨与切斯特的关联恢复]]。

### 持有者的物品格重新读取恢复值

主模拟构造普通斧头时先加 `inventoryitem`，其 replica 创建 `inventoryitem_classified` 并监听这把斧头的 `percentusedchange`。设置默认耐久与读档时的 `SetUses` 都会发该事件。读档写入 99 次后，`GetPercent()` 算得 0.99，监听者将其编码成新 classified 上的字节 99。主模拟创建的 classified 设置了 `persists = false`。[构造顺序](../../../../raw/current/scripts/prefabs/axe.lua#L100-L116) [复制入口](../../../../raw/current/scripts/entityscript.lua#L648-L656) [复制注册](../../../../raw/current/scripts/entityreplica.lua#L16-L17) [监听](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L16) [事件](../../../../raw/current/scripts/components/finiteuses.lua#L64-L67) [编码与持久设置](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L29) [classified 设置](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L251-L253)

物品栏查到重建后的主栏物品时，为它建格面或刷新已有格面。监听主机的本地持有者由 `ItemTile:Refresh` 直接读新斧头的 `finiteuses:GetPercent()`。独立客户端的持有者由格面调用新斧头的 `replica.inventoryitem:DeserializeUsage()`。若 classified 已绑定且可读字节 99，它在父斧头发出带 0.99 的 `percentusedchange`，由物品格监听并格式化为 `99%`。首次读取与后续 dirty 的条件见 [[reference/mechanisms/network-state/axe-durability#新建物品格与已有物品格|普通斧头的新建物品格与已有物品格]]。[主栏刷新](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1423) [监听和构造首读](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) [构造末尾](../../../../raw/current/scripts/widgets/itemtile.lua#L378) [本地读组件](../../../../raw/current/scripts/widgets/itemtile.lua#L392-L402) [远端读 replica](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L417) [转发](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L262) [解码](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L29) [格面格式](../../../../raw/current/scripts/widgets/itemtile.lua#L595-L599)

## 常见陷阱与限制

- 改动斧头重建时的总次数后，已有 `uses` 的存档仍按保存的绝对次数恢复，随后以重建时的总次数计算比例。若希望迁移旧比例，需要另有旧上限或旧比例作为依据。[[reference/components/finiteuses#修改已有斧头总次数保留初始比例与原版耗尽行为|修改总次数的接入边界]] [保存和恢复](../../../../raw/current/scripts/components/finiteuses.lua#L48-L67) [比例计算](../../../../raw/current/scripts/components/finiteuses.lua#L116-L117)
- 出现主模拟次数已恢复、远端暂时没有耐久文字时，先查物品格绑定的实体，及其 classified、父物品和字节是否已可读。`255` 是 classified 初始化使用的哨兵，读取时会跳过发事件。剩余次数的精度应从存档字段或主模拟组件核对，远端百分比经过整数编码。[初始化值](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L219) [编码与读取条件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L29)

## 验证记录

- 2026-12-05 按 Steam buildid 26797476 审阅普通斧头退出保存、玩家主栏记录和载入、世界实体重建、组件恢复及持有者两端的重新取值。
- 同会话晚加入见普通斧头显示页。跨实体关联的具体恢复和跨分片交接由各案例页核验。随身斧头进洞时的交接见 [[reference/mechanisms/network-state/axe-durability-shard-migration|普通斧头随玩家从地表进洞穴后怎样接续耐久]]。
- 未运行游戏。读数按 Lua 实现推导，玩家会话的引擎回调及远端对象、字段和格面实际就绪时序未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期索引]]。
