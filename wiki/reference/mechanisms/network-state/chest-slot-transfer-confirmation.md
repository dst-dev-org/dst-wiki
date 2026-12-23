---
title: "普通箱子取出一格后，客户端怎样确认转移结果"
created: "2026-12-05"
updated: "2026-12-20"
type: mechanism
size_class: simple
summary: "沿远端玩家从已开普通箱转移一格到空主栏的路径，核对本地预览、处理请求时的打开名单及同步后的槽位读数。"
aliases: ["箱子物品转移确认", "箱格转主栏", "取出物品后主栏又变空", "MoveItemFromAllOfSlot"]
tags: [mechanism, network-sync, server-client, ui]
dst_build: "steam-buildid:27519578"
sources: [components/container.lua, components/container_replica.lua, components/inventory.lua, components/inventory_replica.lua, components/inventoryitem.lua, networkclientrpc.lua, prefabs/axe.lua, prefabs/container_classified.lua, prefabs/inventory_classified.lua, widgets/containerwidget.lua, widgets/inventorybar.lua, widgets/invslot.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 普通箱子取出一格后，客户端怎样确认转移结果

## 快速判断

- 在独立客户端打开普通箱子，对装着一把普通斧头的箱格执行整格转移。此例以源格物品未锁槽为前提，主模拟移出前会复查。讨论限于普通生存模式，只有这一个箱子打开，玩家主栏已打开且有可接收空格，未使用背包、专用容器或建造栏。开关箱时机和槽位访问条件沿用 [[reference/mechanisms/network-state/chest-listener-lifetime#打开与关闭普通箱子的条件|打开与关闭普通箱子的条件]] 和 [[reference/mechanisms/network-state/chest-listener-lifetime#面板与网络对象各自解绑|面板与网络对象各自解绑]]。[斧头构造](../../../../raw/current/scripts/prefabs/axe.lua#L94-L116) [普通斧头注册](../../../../raw/current/scripts/prefabs/axe.lua#L291) [目的地与整格分支](../../../../raw/current/scripts/widgets/invslot.lua#L333-L391) [主模拟锁槽门禁](../../../../raw/current/scripts/components/container.lua#L1346-L1349)
- 执行操作的客户端可先看见主栏出现斧头、箱格清空，两处都是该客户端发送前的本地预览。确认主模拟的改动要核对实际源格和新归属。客户端要等相关预览清除后，核对源格和主栏收到的槽位值。这条 Lua 链没有逐请求的成功或失败回执。[主栏本地预览](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L629-L642) [箱格本地预览与发送](../../../../raw/current/scripts/prefabs/container_classified.lua#L777-L785) [主模拟处理](../../../../raw/current/scripts/networkclientrpc.lua#L920-L930) [箱格读数](../../../../raw/current/scripts/prefabs/container_classified.lua#L106-L110) [主栏读数](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L139-L144)

## 关键流程

### 从箱格输入到本地预览和请求

1. 箱面板构造 `InvSlot` 时传入箱子的 `replica.container`。在箱格上以 `CONTROL_FORCE_TRADE` 修饰 `CONTROL_ACCEPT`，通过 `CanTradeItem` 后进入 `TradeItem`。此处由已有的打开容器筛选与玩家主栏打开判定选中本地玩家作为目的地，调用箱子副本的 `MoveItemFromAllOfSlot`。有普通容器组件的监听主机本地直接调用组件，独立客户端走箱子的 `container_classified`。[格子构造](../../../../raw/current/scripts/widgets/containerwidget.lua#L134-L142) [输入分支](../../../../raw/current/scripts/widgets/invslot.lua#L16-L39) [候选检查](../../../../raw/current/scripts/widgets/invslot.lua#L283-L318) [目的地选择](../../../../raw/current/scripts/widgets/invslot.lua#L345-L350) [整格调用](../../../../raw/current/scripts/widgets/invslot.lua#L389) [副本分流](../../../../raw/current/scripts/components/container_replica.lua#L621-L627)
2. 源 classified 和目的地 classified 均可用且不忙、源格仍有物品时，箱子的 `MoveItemFromAllOfSlot` 先调用玩家 `inventory_classified:ReceiveItem`。主栏空格分支经玩家库存 replica 检查该格能否接收，随后在本地 `_itemspreview` 预填该格，在玩家实体上发 `itemget`。该例返回剩余量 `0`，箱子 classified 在箱体上发 `itemlose`，随后清其本地预览格。箱面板和主栏各自监听这两个宿主的事件，因此可立即重画格面。箱格的 `itemlose` 在预览清格之前发出，主栏的 `itemget` 在预览入格之后发出。[转移前置](../../../../raw/current/scripts/prefabs/container_classified.lua#L732-L748) [空格筛选](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1369-L1377) [库存副本接收条件](../../../../raw/current/scripts/components/inventory_replica.lua#L205-L229) [预览入空格](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1437-L1442) [返回剩余量](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1468-L1469) [主栏事件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L629-L642) [箱格事件](../../../../raw/current/scripts/prefabs/container_classified.lua#L485-L495) [箱面板清格](../../../../raw/current/scripts/widgets/containerwidget.lua#L287-L291) [主栏监听](../../../../raw/current/scripts/widgets/inventorybar.lua#L108-L114) [主栏格面](../../../../raw/current/scripts/widgets/inventorybar.lua#L1562-L1588)
3. 目的地预览返回非 `nil` 才会发送内置 `RPC.MoveItemFromAllOfSlot`。本例发送源箱格号、源箱实体和 `nil` 目的地，服务端用发件玩家作默认目的地。载荷未指定主栏格号，主模拟会重新选格。读取玩家库存副本是为了选目的地和读主栏，本例的发件入口在箱子 classified。以玩家主栏为**源**的整格转移由库存副本的 `MoveItemFromAllOfSlot` 转入内置 `RPC.MoveInvItemFromAllOfSlot`。[前置预览和发送](../../../../raw/current/scripts/prefabs/container_classified.lua#L756-L785) [箱格请求处理](../../../../raw/current/scripts/networkclientrpc.lua#L920-L930) [库存副本入口](../../../../raw/current/scripts/components/inventory_replica.lua#L584-L590) [主栏发件](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1154)

### 主模拟重新检查并修改两边的槽位

内置消息由 `RPC_HANDLERS` 生成编号，`SendRPCToServer` 向 `TheNet` 发送。服务端收到后查表，再按该发送者的限流计数决定是否入队。计数达到当时的上限时，这条请求不入队，超限警告只在服务端按发送者记录并去重。处理已经入队且发送者仍有效的消息时，如果该发送者已有的 `RPC_Timeline` 记录与消息的 `tick` 不同，消息会留待后续一轮处理。记录为空或与消息的 `tick` 相同，则可调用处理函数。该处理函数先校验参数，再检查源箱组件是否仍把发件玩家登记为打开者。组件随后读取**此刻**的源格，检查只读状态、锁槽、目的地是否对该玩家打开及是否接收该物品。[内置编号](../../../../raw/current/scripts/networkclientrpc.lua#L1421-L1435) [发送](../../../../raw/current/scripts/networkclientrpc.lua#L1671-L1674) [接收查表](../../../../raw/current/scripts/networkclientrpc.lua#L1710-L1719) [入队与限流](../../../../raw/current/scripts/networkclientrpc.lua#L1721-L1731) [队列执行](../../../../raw/current/scripts/networkclientrpc.lua#L1774-L1787) [请求处理](../../../../raw/current/scripts/networkclientrpc.lua#L920-L930) [打开名单](../../../../raw/current/scripts/components/container.lua#L727-L729) [组件检查](../../../../raw/current/scripts/components/container.lua#L1340-L1365) [主栏打开条件](../../../../raw/current/scripts/components/inventory.lua#L2015-L2017)

成功路径先清箱子 `slots`、在箱体上发 `itemlose` 并将物品从箱子移出，再由 `Inventory:GiveItem` 选可用空格、写入 `itemslots`、把斧头的 owner 设为玩家并在玩家实体上发 `itemget`。组件若未能交给目的地，会尝试把物品给回源箱。服务端两个 replica 把各自收到的槽事件写入对应 classified 的槽位 `net_entity`。跨端传的是每格的实体引用变化，客户端脏事件处理会在本端重新发出槽事件。[整格取出](../../../../raw/current/scripts/components/container.lua#L569-L575) [清格与移出](../../../../raw/current/scripts/components/container.lua#L1040-L1052) [交给目的地与给回](../../../../raw/current/scripts/components/container.lua#L1375-L1396) [选空位](../../../../raw/current/scripts/components/inventory.lua#L902-L908) [调用选槽](../../../../raw/current/scripts/components/inventory.lua#L1091-L1098) [主栏写入](../../../../raw/current/scripts/components/inventory.lua#L1149-L1151) [写 owner](../../../../raw/current/scripts/components/inventoryitem.lua#L348-L360) [箱体事件接线](../../../../raw/current/scripts/components/container_replica.lua#L27-L45) [玩家事件接线](../../../../raw/current/scripts/components/inventory_replica.lua#L14-L26) [箱格写入](../../../../raw/current/scripts/prefabs/container_classified.lua#L28-L39) [主栏写入](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L27-L38) [箱格字段](../../../../raw/current/scripts/prefabs/container_classified.lua#L1053-L1059) [主栏字段](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1586-L1593)

### 客户端刷新后读到什么

两处 classified 收到各自的 `items[槽号]dirty` 后，取消本处排队的刷新，再通过零延时静态任务运行各自的 `OnItemsDirty`。本例的箱体按 `netitem:value()` 发出 `itemlose`，玩家按实际收到的物品引用发出 `itemget`。随后各自调度刷新，`Refresh` 清掉 `_itemspreview`，分别发 `refresh` 和 `refreshinventory` 让面板重新读格。预览路径也会安排两秒延时的本地刷新，所以一次刷新本身只表示本地重读；只有实际槽位值符合预期，才能观察到这次转移的状态结果。[箱格 dirty 调度](../../../../raw/current/scripts/prefabs/container_classified.lua#L407-L418) [箱格 dirty 消费](../../../../raw/current/scripts/prefabs/container_classified.lua#L342-L367) [箱格刷新](../../../../raw/current/scripts/prefabs/container_classified.lua#L304-L324) [箱格延时](../../../../raw/current/scripts/prefabs/container_classified.lua#L1-L2) [主栏 dirty 调度](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L565-L581) [主栏 dirty 消费](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L472-L497) [主栏刷新](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L410-L439) [主栏延时](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L8-L11) [箱窗重读](../../../../raw/current/scripts/widgets/containerwidget.lua#L206-L226) [主栏重读](../../../../raw/current/scripts/widgets/inventorybar.lua#L1408-L1424)

## 典型接入

### 核对转移成功与关箱后的请求

比较同一把斧头的源格、目的地主栏与主模拟的 owner。查询主栏时核对实际落入的格，尤其在主模拟与客户端的其他格状态已经不同的情况下。下面是隔离其他物品操作后，按源码可预期的结果。主模拟用箱子和玩家的组件读格；独立客户端用各自的 replica 读格，有预览时两者都优先读预览。[主模拟箱格](../../../../raw/current/scripts/components/container.lua#L592-L595) [主模拟主栏](../../../../raw/current/scripts/components/inventory.lua#L777-L779) [箱格副本入口](../../../../raw/current/scripts/components/container_replica.lua#L434-L440) [箱格预览优先](../../../../raw/current/scripts/prefabs/container_classified.lua#L106-L110) [主栏副本入口](../../../../raw/current/scripts/components/inventory_replica.lua#L316-L322) [主栏预览优先](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L139-L144)

| 条件 | 主模拟结果 | 发件客户端所见 |
|---|---|---|
| 请求处理时仍打开，原格有这把斧头，主栏可接收 | 箱格为空，主栏实际接收格有斧头，owner 为玩家。 | 预览先显示转移。两处收到槽位变化并清除预览后，仍可访问的源箱格读到空，新主栏格读到该斧头。 |
| 主模拟已 `Close(player)`，执行该 RPC 时玩家仍不在源箱打开名单。发件时本端仍有旧窗、可读源格且已做预览 | 内置处理函数跳过转移。斧头留在源格，主栏没有新增。 | 本地主栏可以先显示斧头。若主栏未收到其他刷新，延时刷新清预览后回到原读数。箱侧解绑后源格可能读到 `nil`，此时用主模拟核对斧头仍在箱内。 |

`Close` 把玩家移出名单。若同一玩家在主模拟执行该 RPC 前成功重开同一箱子，`Open` 会重新登记他，处理函数可通过打开者检查并继续检查槽位与接收条件。实际联机能否在表中的窗口内完成发件、两边 dirty 的到达顺序和画面持续时间都需要实测。[关箱清名单](../../../../raw/current/scripts/components/container.lua#L674-L693) [开箱登记](../../../../raw/current/scripts/components/container.lua#L617-L634) [查打开者](../../../../raw/current/scripts/components/container.lua#L727-L729) [RPC 门禁](../../../../raw/current/scripts/networkclientrpc.lua#L920-L930) [主栏预览刷新](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L629-L642) [箱格读取门禁](../../../../raw/current/scripts/components/container_replica.lua#L434-L440)

## 常见陷阱与限制

- 点击声在格子调用副本后就能播放；`itemget`／`itemlose` 也既可由本地预览产生，又可由后来的槽位 dirty 产生。本例的请求只携带源格和容器参数，处理函数没有逐请求标识或结果消息。核对同步后的槽位能确认当前状态；若有其他操作交错，仅凭这些事件或读数无法把状态变化归给某次请求。[点击声](../../../../raw/current/scripts/widgets/invslot.lua#L381-L391) [预览和发件](../../../../raw/current/scripts/prefabs/container_classified.lua#L777-L785) [内置处理函数](../../../../raw/current/scripts/networkclientrpc.lua#L920-L930) [箱格 dirty](../../../../raw/current/scripts/prefabs/container_classified.lua#L342-L367) [主栏 dirty](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L472-L497)
- 内置 `RPC.MoveItemFromAllOfSlot` 使用 `RPC_HANDLERS`。登记模组请求时，调用者向 `AddModRPCHandler` 提供命名空间和消息名，系统在该命名空间内按登记顺序给处理函数编号。`SendModRPCToServer` 用登记得到的命名空间和编号发送。模组自行设计的显式结果通知可查 [[reference/api/network/mod-rpc-to-server#关键接口|发往服务器的 Mod RPC]] 和 [[reference/api/network/mod-rpc-to-client#关键接口|发往客户端的 Mod RPC]]。跨分片登记见 [[reference/api/network/mod-rpc-to-shard#关键接口|分片 Mod RPC]]。[内置表](../../../../raw/current/scripts/networkclientrpc.lua#L1421-L1435) [模组登记](../../../../raw/current/scripts/networkclientrpc.lua#L1869-L1883) [模组发送](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1919)

## 验证记录

- Steam build `26797476`。回查从已开普通箱整格取出一把普通斧头到玩家空主栏的输入、本地预览、内置请求、主模拟改动、槽位刷新及处理请求时的打开名单检查。
- 未覆盖按数量转移、超堆叠、背包及其他目的地，也未核验引擎底层的消息到达顺序。
- 游戏未运行。预览与拒绝对照均为源码推断。

组件契约见 [[reference/components/container#关键接口|容器]] 和 [[reference/components/inventory#关键接口|物品栏]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期]]。
