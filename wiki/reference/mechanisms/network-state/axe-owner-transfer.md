---
title: 普通斧头转手后怎样查询持有者和耐久
created: 2026-12-05
updated: 2026-12-20
type: mechanism
summary: 普通斧头从 A 的主栏丢到地上再进 B 的主栏，核对主模拟的 owner、客户端的槽位和耐久，以及旧引用、新格首读与补读。
aliases: ["斧头丢下再拾起", "物品换持有者", "原持有者的旧引用", "拾起后查看耐久"]
tags: [mechanism, network-sync, server-client, ui]
dst_build: "steam-buildid:27519578"
sources: [prefabs/axe.lua, tuning.lua, actions.lua, class.lua, components/finiteuses.lua, components/inventory.lua, components/inventoryitem.lua, components/inventory_replica.lua, components/inventoryitem_replica.lua, prefabs/inventory_classified.lua, prefabs/inventoryitem_classified.lua, entityscript.lua, netvars.lua, widgets/inventorybar.lua, widgets/itemslot.lua, widgets/itemtile.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通斧头转手后怎样查询持有者和耐久

## 快速判断

普通生存模式下，A 从物品栏主栏丢出一把剩 99 次／100 次的普通斧头 `axe`，B 拾起后收进自己的主栏，两次动作之间没有其他操作修改耐久。主模拟上的同一斧头依次由 A 持有、落地、由 B 持有。独立客户端先用本地玩家的 `replica.inventory:GetItemInSlot(slot)` 重新取得该格当前物品，再沿这件物品的 `replica.inventoryitem.classified` 查询当前可读的耐久。主模拟直接读斧头的 `components.inventoryitem.owner` 和 `components.finiteuses:GetPercent()`。耐久原值、字节和格面显示的换算见 [[reference/mechanisms/network-state/axe-durability#从一次砍击到可读的整数|NS01 的耐久链]]。[普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291) [构造上限来源](../../../../raw/current/scripts/prefabs/axe.lua#L45) [默认上限](../../../../raw/current/scripts/tuning.lua#L157) [斧头组件](../../../../raw/current/scripts/prefabs/axe.lua#L94-L116) [主栏查询](../../../../raw/current/scripts/components/inventory_replica.lua#L316-L322) [主模拟比例](../../../../raw/current/scripts/components/finiteuses.lua#L116-L118)

玩家的 `inventory_classified` 保存玩家槽位指向的实体，斧头的 `inventoryitem_classified` 保存斧头的耐久字节。斧头的 `owner` 值留在主模拟的 `inventoryitem` Lua 属性中，赋值会触发回调，重设斧头及其 classified 的网络目标。对照客户端读数时，分别检查本地槽位引用、当前物品上的 classified 绑定和格面。[主栏引用](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1586-L1593) [耐久字节](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L198) [网络目标](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191)

## 关键流程

### 主模拟清 A 槽、落地，再写 B 槽

1. **A 丢下。** `DROP` 调用 A 的 `inventory:DropItem`。它通过斧头的 `inventoryitem:RemoveFromOwner` 进入 A 的 `Inventory:RemoveItem`。主栏分支先清 `itemslots[slot]`，再在 A 上发 `itemlose`，此时 `data.prev_item` 仍是斧头，而且物品侧的 owner 仍是 A。随后 `OnRemoved` 脱离 A、清 owner、回到场景。`DropItem` 对返回的同一斧头执行 `OnDropped`，有效物品在此再次走 `OnRemoved`，再处理掉落物理并在斧头上发 `ondropped`。在 `ondropped` 中查 owner，读到的是 `nil`。[DROP](../../../../raw/current/scripts/actions.lua#L1169-L1191) [DropItem](../../../../raw/current/scripts/components/inventory.lua#L733-L749) [按 owner 移出](../../../../raw/current/scripts/components/inventoryitem.lua#L475-L482) [清槽与事件顺序](../../../../raw/current/scripts/components/inventory.lua#L1405-L1412) [移出与掉落](../../../../raw/current/scripts/components/inventoryitem.lua#L369-L392)
2. **B 拾起并进主栏。** 令 B 的手槽已被别的装备占用，主栏有可收纳的空位，且没有会接收它的容器。在普通生存模式的这一分支，`PICKUP` 把地上的目标斧头传给 B 的 `GiveItem`。`GiveItem` 先执行斧头的 `OnPickup`，然后登记主栏空格，调用 `OnPutInInventory(B)`，最后在 B 上发 `itemget`。在斧头的 `onpickup` 中，事件的 `data.owner` 表示拾取者 B，此时物品的实际 owner 仍为空。斧头的 `onputininventory` 及 B 的 `itemget` 才处在 owner 已设为 B、B 的槽位已登记的阶段。若 B 手槽空着，原版 `PICKUP` 可直接走 `Equip`，查 B 的装备槽并参照 NS01 的装备格流程。[PICKUP 分支](../../../../raw/current/scripts/actions.lua#L934-L961) [拾取先于选槽](../../../../raw/current/scripts/components/inventory.lua#L1051-L1058) [空主栏候选](../../../../raw/current/scripts/components/inventory.lua#L902-L907) [设槽与 itemget](../../../../raw/current/scripts/components/inventory.lua#L1149-L1155) [物品 onpickup](../../../../raw/current/scripts/components/inventoryitem.lua#L447-L459) [物品 onputininventory](../../../../raw/current/scripts/components/inventoryitem.lua#L348-L360)
3. **跟着 owner 改网络目标。** `inventoryitem` 给类属性 `owner` 赋值时，由 `Class` 的 `__newindex` 调用已登记的回调，再转给物品 replica 的 `SetOwner`。后者调整 limbo 标记与网络目标，`owner` 值本身留在主模拟组件上。本例的玩家直接持有分支中，斧头和它的 classified 依次都以 A、都以 B 为网络目标；地上阶段两次持有之间，斧头目标为 `nil`，它的 classified 目标为斧头自己。主模拟上 classified 创建时以斧头为父实体，修改目标的逻辑没有重建子实体。地上阶段仍可通过主模拟的原实体读耐久，客户端看到地上的斧头时应独立检查 classified 是否可读。[类属性赋值](../../../../raw/current/scripts/class.lua#L36-L45) [owner 回调](../../../../raw/current/scripts/components/inventoryitem.lua#L9-L11) [属性回调登记](../../../../raw/current/scripts/components/inventoryitem.lua#L94-L96) [设定与清除 owner](../../../../raw/current/scripts/components/inventoryitem.lua#L285-L291) [子实体父属](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L16) [设置目标](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191)

### A 的旧格消失，B 的新格首读与补读

主模拟的玩家 `inventory` replica 在各自的玩家实体上监听 `itemlose`／`itemget`。A 的 `itemlose` 清 A 的槽位 netvar。B 的 `itemget` 将斧头写入 B 的槽位 netvar，读回确为同一斧头后再调用它的 `SerializeUsage()`，将该斧头 `finiteuses:GetPercent()` 编成耐久字节 99。若换手前该字节已是 99，这次同值写入按普通 `set` 的约定不会单独触发 `percentuseddirty`。[玩家事件接线](../../../../raw/current/scripts/components/inventory_replica.lua#L14-L26) [SetSlotItem](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L27-L39) [SerializeUsage](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L243) [字节编码](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L30) [同值写入规则](../../../../raw/current/scripts/netvars.lua#L44-L50)

独立客户端的玩家 `inventory_classified` 收到主栏槽位 dirty 后，把 `OnItemsDirty` 排入零延时静态任务。父玩家存在时，读取到空槽会在该玩家上发本地 `itemlose`，事件数据只有 `slot`。读到物品则发本地 `itemget`，其中 `item` 是该客户端当下读出的斧头。A 的旧格执行 `SetTile(nil)` 并销毁原格面，B 用收到的物品新建 `ItemTile(item)`，按格面的拾取动效条件显示。新格面在构造时订阅该物品的 `percentusedchange` 并调用 `Refresh()` 首读。槽位处理接着请求 `QueueRefresh(0)`。刷新任务运行时若玩家的 classified 仍有父实体，就在该玩家上发 `refreshinventory`，物品栏再按当前各格的物品刷新或重建格面。两次读取都要求斧头的 classified 已绑定、有父物品且耐久字节有效。条件满足时，`DeserializeUsage()` 主动在父斧头上发百分比事件，让格面取得 99%，无需等待新的 `percentuseddirty`。如果这两次读取时数据都还未就绪，就继续查之后的刷新或 `percentuseddirty`。[槽 dirty 调度](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L565-L581) [本地事件与刷新调度](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L472-L497) [物品栏监听](../../../../raw/current/scripts/widgets/inventorybar.lua#L108-L114) [A 清格](../../../../raw/current/scripts/widgets/inventorybar.lua#L1507-L1513) [销毁旧格面](../../../../raw/current/scripts/widgets/itemslot.lua#L57-L65) [B 新格](../../../../raw/current/scripts/widgets/inventorybar.lua#L1562-L1588) [订阅](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) [主动刷新](../../../../raw/current/scripts/widgets/itemtile.lua#L378) [远端分支](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L418) [反序列化条件](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L263) [字节还原事件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [排入刷新](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L426-L430) [父玩家刷新事件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L410-L423) [耐久 dirty 监听](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L169) [按格刷新](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1424)

## 典型接入

### 比较三端在每一步可查询的对象

用主模拟和两个独立客户端分别观察，记下 A 的原主栏槽号与 B 实际接收的槽号。A 丢下后先观察落地阶段，再让 B 拾起。下表给出原版 Lua 的预期。客户端槽位查询有本地预览时优先读预览，所以以槽同步、`OnItemsDirty` 和后续物品栏刷新所见为确认点。监听主机的本地玩家拥有主模拟组件，其 `ItemTile` 首读直接取 `finiteuses` 比例。[槽查询的预览分支](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L139-L144) [刷新清预览](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L410-L423) [主机首读](../../../../raw/current/scripts/widgets/itemtile.lua#L392-L404)

| 观察端 | A 仍持有 | A 丢出后、B 拾起前 | B 拾起并进主栏后 |
|---|---|---|---|
| 主模拟 | 从 A 的 `components.inventory:GetItemInSlot` 取得斧头，物品 owner 为 A。 | A 原槽已清。通过先前记录的有效斧头或 `ondropped` 的事件实体读 owner 为 `nil`，剩余 99 次。 | 从 B 的 `components.inventory:GetItemInSlot` 取得同一斧头，owner 为 B，仍剩 99 次。[主栏查询](../../../../raw/current/scripts/components/inventory.lua#L777-L779) [移出旧槽](../../../../raw/current/scripts/components/inventory.lua#L1405-L1412) [写入新槽](../../../../raw/current/scripts/components/inventory.lua#L1149-L1155) |
| A 的独立客户端 | 从自己的 replica 主栏槽取斧头；其 classified 就绪时字节为 99。 | 处理本地 `itemlose` 后旧格清空。若本端还能见到地上的物品，按地面实体观察，别用原槽确认它的耐久或归属。 | A 的旧槽继续与斧头无关。B 持有时目标已切给 B，A 要停止从先前保存的旧斧头或旧 classified 引用读取当前耐久。[目标切换](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191) [清格事件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L472-L497) |
| B 的独立客户端 | 自己的主栏里尚无这把斧头。 | 可以对本端可拾取的地面斧头发起拾取，物品栏尚无这把斧头的槽位。 | 自己的槽位同步出斧头后，从本地 `replica.inventory:GetItemInSlot` 重新取得它，再在当前绑定且有效的物品 classified 上查 `percentused:value()`。格面在建格或随后刷新时读到有效字节 99，即可显示 99%。[主栏查询](../../../../raw/current/scripts/components/inventory_replica.lua#L316-L322) [耐久读取](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [百分比文字格式](../../../../raw/current/scripts/widgets/itemtile.lua#L586-L599) |

随玩家主栏读档时，`Inventory:OnLoad` 对各槽调用 `SpawnSaveRecord`，生成成功再走 `GiveItem`。从重建物品查值的入口见 [[reference/mechanisms/network-state/axe-durability-save-load#持有者的物品格重新读取恢复值|NS06 的读档后重读]]。随玩家进洞时，见 [[reference/mechanisms/network-state/axe-durability-shard-migration#客户端在目标世界重新读取|NS08 的目标世界重读]]。[主栏逐槽恢复](../../../../raw/current/scripts/components/inventory.lua#L293-L303)

## 常见陷阱与限制

- **把 A 缓存的物品当成仍由 A 持有。** 本地旧格面、物品实体和物品 classified 是不同对象。客户端物品 replica 监听 classified 的 `onremove`，收到后清空当前绑定。代码自行缓存的 Lua 引用应按持有范围失效，并在再次使用时从当前槽取物品和 classified，检查实体有效性。独立客户端要核对本地持有关系，可查本地玩家的主栏、鼠标拿起的物品和装备槽。客户端的 `IsHeldBy` 只接受本地 `ThePlayer`，并要求斧头已有 classified，才通过该玩家的 `replica.inventory:IsHolding` 比对这些引用，有槽位预览时采用对应预览。[绑定与清理](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L71-L80) [客户端持有查询](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L201-L207) [玩家 replica 转发](../../../../raw/current/scripts/components/inventory_replica.lua#L292-L298) [本地持有判据](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L101-L132) [实体有效性](../../../../raw/current/scripts/entityscript.lua#L1807-L1809)
- **B 先有格子却读不到百分比。** 检查 B 本地槽位是否已解析为斧头，以及当前斧头有无绑定 classified。classified 收到时尝试接到父物品 replica；若父物品存在但 replica 尚未准备好，会暂存在父物品供构造时接上。无绑定、无父物品或字节为哨兵 255 时，格面首读没有得到新的有效比例。等绑定及字节就绪后重新执行格面 `Refresh()` 可复查。源码提供槽位任务延后和绑定路径，引擎何时在 A 撤下旧实体、何时在 B 交齐槽位与耐久未实测。[classified 绑定](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L7-L15) [replica 接收暂存](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L41-L45) [缺少绑定的分支](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L263) [有效比例的条件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30)

## 验证记录

- 2026-12-05 按 Steam buildid 26797476 审阅普通斧头从 A 主栏丢下、B 拾起到主栏的主模拟结算、网络目标、客户端槽位和格面接线。通用 owner 契约见 [[reference/components/inventoryitem#关键接口|inventoryitem 字段与可见目标]] 和 [[reference/components/inventoryitem#生命周期|物品生命周期]]。
- 未运行游戏。三端读数与刷新为源码预期；未测网络调度、客户端旧实体撤下时点、装备槽完整换手流程或经容器转移。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期索引]]。
