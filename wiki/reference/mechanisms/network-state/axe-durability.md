---
title: 普通斧头的耐久怎样显示在持有者的物品栏
created: 2026-12-05
updated: 2026-12-20
type: mechanism
summary: 从主模拟剩余次数追踪普通斧头在远端装备格的耐久首读与刷新，并用韦斯的第二次砍击说明取整为何让显示保持 99%。
aliases: ["斧头砍了耐久没变", "远端装备格显示旧耐久", "percentuseddirty", "DeserializeUsage"]
tags: [mechanism, network-sync, server-client, ui]
dst_build: "steam-buildid:27519578"
sources: [prefabs/axe.lua, tuning.lua, actions.lua, bufferedaction.lua, entityscript.lua, components/finiteuses.lua, components/inventory.lua, components/inventoryitem.lua, components/inventory_replica.lua, components/inventoryitem_replica.lua, prefabs/inventory_classified.lua, prefabs/inventoryitem_classified.lua, entityreplica.lua, netvars.lua, widgets/inventorybar.lua, widgets/itemtile.lua, prefabs/wes.lua, components/efficientuser.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通斧头的耐久怎样显示在持有者的物品栏

## 快速判断

普通生存模式下，玩家装备满耐久的普通斧头 `axe`，对可砍的树成功执行一次 `CHOP`。斧头仍在手中，耗次倍率为 1 时，主模拟剩 **99 次／100 次**，远端持有者的装备格应显示 **99%**。要查一格为什么仍显示旧值，先确认这名玩家手中同一把斧头的剩余次数，再查斧头的 `inventoryitem_classified` 所存整数，最后查物品格收到的事件。[斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291) [使用次数](../../../../raw/current/scripts/tuning.lua#L157) [动作耗次](../../../../raw/current/scripts/prefabs/axe.lua#L107-L116) [百分比编码与还原](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L30)

已有入口分别说明[[reference/prefabs/axe#注册与构造|各斧头的配置]]、[[reference/components/finiteuses#关键接口|怎样修改次数]]、[[reference/components/inventoryitem#生命周期|物品何时取得持有者]]和[[reference/api/network/add-replicable-component#关键流程|replica 如何建立]]。原版斧头在客户端公共初始化后返回，`components.finiteuses` 留在主模拟。远端持有者通过斧头的 `replica.inventoryitem.classified` 读同步值。[主模拟组件挂载](../../../../raw/current/scripts/prefabs/axe.lua#L94-L116) [客户端绑定 classified](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L71-L75)

## 关键流程

### 从一次砍击到可读的整数

1. **主模拟结算动作。** 本例中 `DoToolWork` 对树执行 `WorkedBy_Internal` 并返回成功。`BufferedAction:Do` 在动作返回成功且 `invobject` 仍有效时才调用斧头的 `OnUsedAsItem`，由实体分发给组件。`finiteuses` 取得此动作的消耗 1，应用使用者倍率及可选的物品修正，再由 `Use → SetUses` 写入 `current`。这一步扣的是使用次数，树上完成的工作量另行计算。[砍击入口](../../../../raw/current/scripts/actions.lua#L1749-L1761) [工作结算](../../../../raw/current/scripts/actions.lua#L1714-L1738) [动作返回与分发](../../../../raw/current/scripts/bufferedaction.lua#L22-L36) [组件分发](../../../../raw/current/scripts/entityscript.lua#L1819-L1824) [耗次修正](../../../../raw/current/scripts/components/finiteuses.lua#L101-L113) [扣次](../../../../raw/current/scripts/components/finiteuses.lua#L85-L87)
2. **斧头发出新比例。** `SetUses` 先将 100 改为 99，再在斧头实体上发 `percentusedchange`，其中 `data.percent = current / total = 0.99`。斧头的 `inventoryitem` replica 在主模拟已创建自己的 classified 子实体，并在斧头上监听该事件，把比例传给子实体的 `SerializePercentUsed`。[写入和发事件](../../../../raw/current/scripts/components/finiteuses.lua#L64-L74) [比例](../../../../raw/current/scripts/components/finiteuses.lua#L116-L118) [子实体与监听](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L17)
3. **classified 保存整数。** `percentused` 是 `net_byte`。比例为空时写 255，非正时写 0，正数按 `floor(percent * 100 + 0.5)` 取整，再夹在 1 至 100 之间。本例字节从 100 变 99。给玩家装备斧头时，主模拟经 `OnPutInInventory` 调用 `SetOwner` 写入该玩家，再由 `owner` 字段回调通知 replica。玩家直接持有时，`opencount` 取 0，斧头和它的 classified 的网络目标均设为该玩家。应到实际持有者一端查该子实体。[装备并入栏](../../../../raw/current/scripts/components/inventory.lua#L1364-L1366) [入栏时调用 SetOwner](../../../../raw/current/scripts/components/inventoryitem.lua#L348-L353) [SetOwner 写入 owner](../../../../raw/current/scripts/components/inventoryitem.lua#L285-L287) [owner 回调](../../../../raw/current/scripts/components/inventoryitem.lua#L9-L11) [字段接线](../../../../raw/current/scripts/components/inventoryitem.lua#L96) [网络目标](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L189) [字节声明](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L198) [编码](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L25)

持有者变化时，见 [[reference/mechanisms/network-state/axe-owner-transfer#比较三端在每一步可查询的对象|普通斧头换手后的持有者与耐久查询]]。

### 新建物品格与已有物品格

主模拟在玩家装备事件上还有一条写入入口。玩家的 `inventory_classified:SetSlotEquip` 写装备引用并确认该格读回同一件物品后，调用**物品**的 `replica.inventoryitem:SerializeUsage()`。对普通斧头，它重新读取 `finiteuses:GetPercent()` 并写进**斧头**的 classified。这样，装备一把已经使用过的斧头也有当前值可供首读。[玩家装备事件](../../../../raw/current/scripts/components/inventory.lua#L1377) [玩家 replica 监听](../../../../raw/current/scripts/components/inventory_replica.lua#L14-L26) [装备格赋值](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L41-L49) [从物品组件取比例](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L243)

**装备引用决定格面显示哪件物品。** 玩家的 `inventory_classified` 为每个装备槽声明 `net_entity`。远端监听对应槽的 dirty 事件，调度 `OnEquipsDirty` 读取该引用。若已有父玩家、读到的物品非空，且本地装备预览没有为该槽记录同一件物品，才由父玩家在本地发 `equip`。物品栏监听自己的持有者，收到该事件且已有对应槽时，用 `ItemTile(item)` 建格面。物品栏重建布局时也能直接查询已装备物品并为其建格面。[装备引用声明](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1595-L1597) [取得父玩家](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L79-L85) [各槽 dirty 监听](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L583-L587) [读取引用与本地事件条件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L499-L509) [物品栏监听](../../../../raw/current/scripts/widgets/inventorybar.lua#L110) [按事件建格面](../../../../raw/current/scripts/widgets/inventorybar.lua#L1591-L1594) [重建布局取装备](../../../../raw/current/scripts/widgets/inventorybar.lua#L253-L262)

玩家的 `inventory_classified` 在客户端的监听登记任务中先执行自己的 `Refresh()`。它先清空 `_refreshtask`、将 `_busy` 设为 `false`，从 `_active:value()` 重取 `_activeitem`，清掉 `_returningitem` 和物品、装备预览。若已有父玩家，它再发出 `refreshinventory`。已监听该事件的物品栏查询当前装备，在已有装备槽中为新读到的物品建格面，或刷新仍对应同一件物品的格面。随后处理装备槽 dirty 时，`OnEquipsDirty` 按当时的父玩家、装备引用和预览判断是否发 `equip`。本地装备操作可以在刷新后重新建立预览。物品栏的 `OnShow()` 更新位置并显示已有的悬停格，耐久首读由建格面或刷新触发。[监听登记任务](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1649-L1651) [先刷新](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L565-L567) [刷新复位与事件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L410-L424) [界面监听](../../../../raw/current/scripts/widgets/inventorybar.lua#L114) [查询装备](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1412) [装备槽分支](../../../../raw/current/scripts/widgets/inventorybar.lua#L1427-L1437) [dirty 条件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L499-L509) [重建预览](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L658-L680) [显示回调](../../../../raw/current/scripts/widgets/inventorybar.lua#L1609-L1614)

远端的常规刷新查 `GetEquips()`，布局重建对每个槽查 `GetEquippedItem(slot)`。有装备预览时各自从预览取值。无预览时，`GetEquips()` 跳过与 `_activeitem` 相同的物品；`GetProxyEquips()` 生成装备预览底表时也执行同样的过滤。无预览且手槽引用恰等于 `_activeitem` 时，单槽查询仍可读到该引用并建格，常规刷新从装备表读到空槽时会清除已有格面。[单槽读取](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L146-L151) [装备表与预览底表](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L180-L203) [重建布局](../../../../raw/current/scripts/widgets/inventorybar.lua#L253-L262) [装备槽刷新](../../../../raw/current/scripts/widgets/inventorybar.lua#L1427-L1437)

**格面上的耐久取自斧头。** `ItemTile` 保存传入的物品，先监听**这件物品**的 `percentusedchange`，再在构造末尾调用 `Refresh()`。首读和之后砍击的更新各有入口。[保存物品与端标记](../../../../raw/current/scripts/widgets/itemtile.lua#L77-L80) [订阅](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) [构造末尾](../../../../raw/current/scripts/widgets/itemtile.lua#L378)

| 持有者的界面 | 首次显示或显式调用 `Refresh()` | 已显示时再砍一次 |
|---|---|---|
| 监听主机的本地持有者 | `ismastersim` 为真，直接把斧头的 `components.finiteuses:GetPercent()` 交给 `SetPercent`。 | 格面监听到主模拟斧头的 `percentusedchange`，直接用原始比例更新。[主模拟首读](../../../../raw/current/scripts/widgets/itemtile.lua#L392-L404) [事件消费](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) |
| 独立客户端的远端持有者 | 若斧头有 `replica.inventoryitem`，格面的 `Refresh()` 调用其 `DeserializeUsage()`。replica 在已绑定的 classified 上调用 `DeserializePercentUsed`。当字节不是 255 且父物品存在时，该函数在父斧头上发出 `percentusedchange`，格面收到后显示当前值。[远端首读](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L418) [replica 调用](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L263) [反序列化](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) | 客户端 classified 以零延时静态任务登记 `percentuseddirty` 监听。字节发生变化并触发 dirty 时，同一反序列化函数把 99 还原成 0.99，在父斧头发 `percentusedchange`，格面收到后更新。[登记时机](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L236-L247) [dirty 监听](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L168) [netvar 约定](../../../../raw/current/scripts/netvars.lua#L44-L50) |

两端的 `ItemTile:SetPercent` 均先检查 `hide_percentage` 标签。正常显示时把比例乘 100，正数不足 1 时提为 1，再用 `%2.0f%%` 输出零位小数的百分数字符串。监听主机格式化的是组件比例，远端格式化的是字节还原的比例。在本例中二者都得到 `99%`。[文字格式](../../../../raw/current/scripts/widgets/itemtile.lua#L586-L599)

以晚加入后首次建格为例，若远端持有者已能取得这把斧头、已绑定它的 classified，且首读时 `percentused:value()` 已是 99，格面会直接显示 `99%`，无需再砍一次。当同一格面已显示 `99%`，同一把斧头以倍率 1 再成功砍一次，主模拟从 99 次减到 98 次。远端字节变为 98 且 dirty 被处理后，已有格面显示 `98%`。这组读数以 Lua 读侧可用为条件，晚加入时装备引用、父物品、耐久字节与格面建立的实际先后仍待联机验证。[首读的字节条件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [再次扣次](../../../../raw/current/scripts/components/finiteuses.lua#L64-L74) [变化触发](../../../../raw/current/scripts/netvars.lua#L44-L50) [格面更新](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300)

存读档场景见 [[reference/mechanisms/network-state/axe-durability-save-load#持有者的物品格重新读取恢复值|读档后物品格如何重新读取耐久]]。

## 典型接入

### 排查远端装备格仍显示旧百分比

选同一名持有者、同一把普通斧头，对可继续砍的树逐次执行动作。主模拟用该玩家的 `components.inventory:GetEquippedItem(EQUIPSLOTS.HANDS)` 取斧头，独立客户端用本地持有者的 `replica.inventory:GetEquippedItem(EQUIPSLOTS.HANDS)` 取其装备。斧头仍在手中时，比较下列同一步的读数。监听主机的本地持有者可另作一组对照。[主模拟手槽查询](../../../../raw/current/scripts/components/inventory.lua#L773-L775) [replica 手槽查询](../../../../raw/current/scripts/components/inventory_replica.lua#L324-L329)

| 对照条件 | 主模拟斧头 `finiteuses.current / total`（砍前 → 砍后） | 远端斧头 `replica.inventoryitem.classified.percentused:value()` | 远端格面预期 |
|---|---|---|---|
| 耗次倍率 1，满耐久砍第一下 | 100/100 → 99/100 | 100 → 99 | 100% → 99% |
| 韦斯仅用原版砍击耗次倍率，从满耐久连续成功砍击，观察第二下前后 | 99.25/100 → 98.5/100 | 99 → 99 | 99% → 99% |

韦斯为 `efficientuser` 登记的 `CHOP` 倍率是 0.75。一把满耐久普通斧头的前两次砍击各消耗 0.75 次。第二下前后的剩余比例分别是 0.9925 和 0.985。编码将 `current / total` 乘 100，得到以百分比表示的数值 99.25 和 98.5，再分别加 0.5 后向下取整，两个字节值均为 99。第二下主模拟仍发出含 0.985 的事件。按普通 `set` 的约定，这次同值写入不会触发新的 dirty。即便此时主动刷新格面，远端也只能从 99 还原出 0.99。这里的预期专指远端，监听主机仍用原始比例格式化。[[reference/prefabs/wes#工作攻击与耐久|韦斯的工作与耗次]] [角色接线](../../../../raw/current/scripts/prefabs/wes.lua#L63-L73) [耗次倍率值](../../../../raw/current/scripts/tuning.lua#L2730) [取得动作倍率](../../../../raw/current/scripts/components/efficientuser.lua#L14-L23) [应用倍率](../../../../raw/current/scripts/components/finiteuses.lua#L101-L113) [剩余比例](../../../../raw/current/scripts/components/finiteuses.lua#L116-L118) [整数规则](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L30) [同值写入约定](../../../../raw/current/scripts/netvars.lua#L44-L47)

## 常见陷阱与限制

- **先确认装备引用与耐久是否各自就绪。** 没查到手槽物品时，重建布局不会创建斧头格面。客户端的斧头 classified 会取父物品并尝试绑定 replica；若父物品存在而 replica 尚未就绪，会暂存在父物品上供后续绑定。`AttachClassified` 只保存引用并登记移除监听。格面的首读由 `ItemTile:Refresh()` 发起。缺少 classified、字节为 Lua 初始化写入的哨兵 255，或 classified 缺少父物品时，首读不会发百分比事件。此时新格面没有耐久文字，已有格面的耐久文字保持原样。[未查到装备](../../../../raw/current/scripts/widgets/inventorybar.lua#L253-L262) [父物品与暂存](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L7-L14) [尝试绑定](../../../../raw/current/scripts/entityreplica.lua#L88-L95) [replica 接收暂存](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L41-L45) [绑定](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L71-L75) [无 classified 时跳过](../../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L263) [哨兵初值](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L219) [反序列化条件](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [创建耐久文字](../../../../raw/current/scripts/widgets/itemtile.lua#L586-L599)

  继续排查时，主动重读需要 replica 已绑定、字节不为 255，且 classified 已取得父斧头。满足这些条件后，刷新现有格面或新建格面的构造首读都能取当前值。若已登记的监听收到后续 `percentuseddirty`，字节有效且父斧头存在时也可直接通知斧头上的格面订阅。初次 `OnEntityReplicated` 若取不到父物品，本次调用进入打印警告的分支。[取得父物品](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L7-L14) [格面构造首读](../../../../raw/current/scripts/widgets/itemtile.lua#L378) [远端主动读](../../../../raw/current/scripts/widgets/itemtile.lua#L416-L418) [dirty 监听](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L168) [两条路径共用的父物品与字节门禁](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30)

- **只看格面文字来判断动作是否扣次。** 主模拟次数原样时先查动作结算和耗次修正。次数已减时按上述公式重算新旧字节；字节相同可解释韦斯的结果。若普通倍率的首击在远端已经读到字节 99，格面仍显示 100%，继续对照 dirty 的事件源是否为该 classified、`percentusedchange` 的事件源是否为其父斧头，以及当前格面的 `self.item` 是否为这一件。重建格面后能读出 99% 只验证了首读路径。[反序列化发送者](../../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L27-L30) [格面订阅及显示](../../../../raw/current/scripts/widgets/itemtile.lua#L297-L300)

## 验证记录

- 2026-12-05 按 Steam buildid 26797476 审阅普通斧头扣次、装备和持有者接线、classified 编解码、首格建立、初读与后续刷新；按原版韦斯倍率和整数编码计算第二次砍击的对照值。
- 未运行监听主机或独立客户端。正文读数由同版 Lua 推导；晚加入时各对象和字段的实际可用顺序、首个 dirty 是否由已登记的监听者收到，以及换持有者的表现均未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期索引]]。
