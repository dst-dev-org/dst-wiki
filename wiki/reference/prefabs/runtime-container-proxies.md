---
title: "容器槽位、打开标记与收物通知"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪容器槽位同步、逐玩家的打开标记，以及外层容器转入物品或库存尝试打开专用容器时的收物通知。"
aliases: ["container_classified", "container_opener", "container_closed_receiveitem_classified", "容器槽位同步", "多人开箱", "关闭容器收物通知"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/world.lua", "prefabs/container_classified.lua", "prefabs/container_opener.lua", "prefabs/container_closed_receiveitem_classified.lua", "components/container.lua", "components/container_replica.lua", "components/container_proxy.lua", "components/inventory.lua", "components/inventoryitem_replica.lua", "entityreplica.lua", "entityscript.lua", "widgets/containerwidget.lua", "widgets/itemtile.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 容器槽位、打开标记与收物通知

## 快速判断

- 职责与适用：`container_classified` 保存一个容器的网络槽位，`container_opener` 对应一个玩家的一次打开记录，`container_closed_receiveitem_classified` 传递外层容器转入物品或库存尝试打开专用容器时的界面通知。三个注册的父实体和客户端消费入口见下文。
- 优先使用：配置槽位、布局与准入用 [[reference/components/container#新容器的客户端布局|容器组件与共享布局]]；多个入口转接同一主容器用 [[reference/components/container-proxy#关键接口|container_proxy]]。这两条组装链分别在 replica 创建、打开成功后生成相应代理。[槽位创建](../../../raw/current/scripts/components/container_replica.lua#L22-L45) [代理打开](../../../raw/current/scripts/components/container_proxy.lua#L110-L138)
- 重要副作用：普通容器的打开人数变化，会同时调整槽位代理和已在槽内物品的网络目标；每人的 opener 仍单独定向给该玩家。[目标切换](../../../raw/current/scripts/components/container_replica.lua#L191-L225) [物品目标](../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191)
- 修改边界：主模拟维护实际槽位和打开名单。客户端普通容器的 `GetItemInSlot` 需要同时拿到 classified 和 opener，`IsOpenedBy` 还要求本地界面打开且查询对象为 `ThePlayer`。[服务端打开名单](../../../raw/current/scripts/components/container.lua#L617-L637) [客户端门禁](../../../raw/current/scripts/components/container_replica.lua#L410-L423) [槽位读取](../../../raw/current/scripts/components/container_replica.lua#L434-L447)

## 注册与构造

三个字面注册均列入 [Prefab 加载名单](../../../raw/current/scripts/prefablist.lua#L308-L310)和[世界的公共 classified 依赖](../../../raw/current/scripts/prefabs/world.lua#L221-L228)。工厂均添加 Network、隐藏实体、打 `CLASSIFIED` 标签并调用 `SetPristine`；主模拟另加 Transform，且设 `persists = false`；各端接口见下表。

| 注册名 | 工厂与端分界 | 父实体与销毁 |
|---|---|---|
| `container_classified` | `fn` 双端建立槽位 netvar。主模拟提供 `SetSlotItem`，非主模拟挂接父实体并延后注册 dirty 监听。[构造](../../../raw/current/scripts/prefabs/container_classified.lua#L1031-L1071) [端接口与注册](../../../raw/current/scripts/prefabs/container_classified.lua#L1092-L1111) | 主模拟的 `container_replica` 将它设为容器的网络子实体，初始 target 指向容器；容器移除时由 replica 回收。[创建](../../../raw/current/scripts/components/container_replica.lua#L22-L45) [回收](../../../raw/current/scripts/components/container_replica.lua#L111-L125) |
| `container_opener` | `fn` 的非主模拟分支提供 `OnEntityReplicated`，按父实体的 replica 或组件类型挂接。[构造与注册](../../../raw/current/scripts/prefabs/container_opener.lua#L20-L43) [挂接](../../../raw/current/scripts/prefabs/container_opener.lua#L7-L18) | 普通容器以自身为父实体，每个打开者一个；共享入口的 `container_proxy` 另建一个以入口为父实体的 opener。两类 opener 都定向给对应玩家，随各自打开记录回收。[普通开关](../../../raw/current/scripts/components/container_replica.lua#L191-L225) [入口开关](../../../raw/current/scripts/components/container_proxy.lua#L110-L163) |
| `container_closed_receiveitem_classified` | `fn` 建立 `item`、`isclosed`、`isstack`。非主模拟订阅 `itemdirty` 并安装清理回调，主模拟在构造后安排 0.2 秒移除。[构造与注册](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L40-L69) | 外层容器向专用容器转入物品时，父实体为外层容器。人物库存尝试打开专用容器时，父实体为专用容器，target 为库存所属玩家。[外层容器路径](../../../raw/current/scripts/components/container.lua#L447-L479) [人物库存路径](../../../raw/current/scripts/components/inventory.lua#L1112-L1134) |

## 关联机制导航

| 对象 | 用途和入口 |
|---|---|
| `container` 组件与 replica | `container` 在可复制组件表内。主模拟组件发出槽位和打开变化，replica 管理 classified 与 opener；布局仍沿 [[reference/components/container#新容器的客户端布局|两端共享容器配置]] 初始化。[登记](../../../raw/current/scripts/entityreplica.lua#L5-L17) [replica 构造](../../../raw/current/scripts/components/container_replica.lua#L22-L61) [布局初始化](../../../raw/current/scripts/components/container_replica.lua#L232-L236) |
| `container_proxy` | 入口挂接自己的 opener，业务开关交给主容器。[[reference/components/container-proxy#关键接口|入口与主容器分工]]。[客户端挂接](../../../raw/current/scripts/components/container_proxy.lua#L47-L62) [主模拟打开](../../../raw/current/scripts/components/container_proxy.lua#L110-L128) |
| `inventoryitem_classified` | 槽位代理引用物品实体，物品的使用进度与拾取来源由物品自己的 replica 写入。[[reference/prefabs/runtime-inventory-proxies#inventoryitemclassified|单件物品同步]]。[槽位写入](../../../raw/current/scripts/prefabs/container_classified.lua#L28-L39) |

## 槽位数据与打开记录

### container_classified

1. 工厂按 `containers.MAXITEMSLOTS` 建好槽位 netvar 池。主模拟的 `WidgetSetup` 与客户端的 `AttachClassified` 均用 `GetNumSlots()` 分配本容器实际使用的槽位，`InitializeSlots` 要求客户端槽位监听尚未注册。客户端复制时先尝试挂到已存在的 replica，若 replica 尚不可用则暂存到父实体，待 replica 构造时接走。[槽位池](../../../raw/current/scripts/prefabs/container_classified.lua#L1050-L1068) [分配门禁](../../../raw/current/scripts/prefabs/container_classified.lua#L8-L22) [挂接与暂存](../../../raw/current/scripts/prefabs/container_classified.lua#L62-L76) [消费暂存](../../../raw/current/scripts/components/container_replica.lua#L49-L54) [初始化](../../../raw/current/scripts/components/container_replica.lua#L153-L165) [布局](../../../raw/current/scripts/components/container_replica.lua#L232-L236)
2. `container:GiveItem` 写实际槽位并推 `itemget`；移出槽位的路径推 `itemlose`。服务端 replica 把事件转为 `SetSlotItem`，有物时还写该物品的使用进度和拾取来源，失物时传空。客户端收到 `items[n]dirty` 后排零延时静态任务，从槽位重建父实体的 `itemget`／`itemlose`，打开的 `ContainerWidget` 订阅这两个事件。[实际放入](../../../raw/current/scripts/components/container.lua#L532-L547) [失物事件](../../../raw/current/scripts/components/container.lua#L1041-L1048) [服务端接线](../../../raw/current/scripts/components/container_replica.lua#L27-L45) [槽位写入](../../../raw/current/scripts/prefabs/container_classified.lua#L28-L39) [dirty 调度](../../../raw/current/scripts/prefabs/container_classified.lua#L407-L418) [父实体事件](../../../raw/current/scripts/prefabs/container_classified.lua#L342-L368) [界面订阅](../../../raw/current/scripts/widgets/containerwidget.lua#L110-L126)
3. 普通容器在更新打开名单与人数后通知 replica。没有打开者时槽位代理的 target 为容器，一人时为该玩家，多人时传 `nil`。各分支也让现有槽内物品重新执行 `inventoryitem_replica:SetOwner(容器)`。客户端槽位读取仍检查本地 opener 和 classified 两者。[开关顺序](../../../raw/current/scripts/components/container.lua#L617-L634) [关闭顺序](../../../raw/current/scripts/components/container.lua#L674-L685) [target 与物品刷新](../../../raw/current/scripts/components/container_replica.lua#L64-L74) [增删打开者](../../../raw/current/scripts/components/container_replica.lua#L191-L225) [客户端读取](../../../raw/current/scripts/components/container_replica.lua#L434-L447)

### container_opener

普通容器以 `SpawnChild("container_opener")` 建网络子实体；`AddChild` 会设置网络父实体。客户端复制回调先检查父实体的 `replica.container`，再查 `components.container_proxy`，两者尚未命中时把 opener 暂存到父实体。普通容器 replica 可在构造时接走该暂存 opener。挂接普通容器后安排零延时任务尝试为 `ThePlayer` 打开界面，届时还需 classified 和 HUD；移除 opener 会触发解绑并关闭界面。代理入口的客户端组件则只记录 opener，`IsOpenedBy` 据此确认本地玩家，opener 移除时清空引用。[建子实体](../../../raw/current/scripts/components/container_replica.lua#L191-L205) [SpawnChild](../../../raw/current/scripts/entityscript.lua#L896-L909) [AddChild](../../../raw/current/scripts/entityscript.lua#L921-L935) [客户端挂接分支](../../../raw/current/scripts/prefabs/container_opener.lua#L1-L18) [暂存消费](../../../raw/current/scripts/components/container_replica.lua#L55-L60) [普通容器挂接与解绑](../../../raw/current/scripts/components/container_replica.lua#L137-L151) [事件接线](../../../raw/current/scripts/components/container_replica.lua#L168-L189) [界面门禁与关闭](../../../raw/current/scripts/components/container_replica.lua#L486-L537) [代理入口读取](../../../raw/current/scripts/components/container_proxy.lua#L47-L62)

主模拟的代理入口在打开时先向主容器发送 `onopenother`，让此前的入口请求关闭同一玩家的会话，然后打开主容器。确认主容器为该玩家打开后才创建入口自己的 opener。主容器发出对应玩家的 `onclose` 时，入口清理自己的 opener 与打开记录。[主容器监听](../../../raw/current/scripts/components/container_proxy.lua#L83-L97) [生成条件](../../../raw/current/scripts/components/container_proxy.lua#L110-L128) [关闭事件](../../../raw/current/scripts/components/container.lua#L707-L719) [入口清理](../../../raw/current/scripts/components/container_proxy.lua#L153-L169)

## 专用容器收物通知

### container_closed_receiveitem_classified

外层容器从自己的槽内查找有 `priorityfn` 的容器。候选已被任一玩家打开时，可进入列表。候选关闭时，还需 `ignoreclosedspoverflow` 为假、`canbeopened` 为真、`droponopen` 未启用且实体无 `portablecontainer` 标签。库存的候选筛选也用 `portablecontainer`，但按库存主人是否已打开判断。库存选定候选后，尝试 `Open` 时另查 `portablestorage`，见表中第二行。[外层容器筛选](../../../raw/current/scripts/components/container.lua#L789-L813) [打开人数](../../../raw/current/scripts/components/container.lua#L723-L729) [库存筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1493) [库存开盖](../../../raw/current/scripts/components/inventory.lua#L1112-L1118)

容器的 `MoveItemFrom*OfSlot` 在转入前临时设置目标的标志。目标支持 `ignorespoverflow` 且把来源认作自己的专用容器时，设 `ignorespoverflow`，这一回目标的 `GiveItem` 跳过全部专用容器候选；否则，若目标支持 `ignoreclosedspoverflow`，设该标志，仅排除关闭的候选。目标 `GiveItem` 返回后，失败时先尝试把物品放回来源容器，随后把置真的标志设回假。[候选过滤](../../../raw/current/scripts/components/container.lua#L789-L813) [整槽转移](../../../raw/current/scripts/components/container.lua#L1383-L1406) [半槽转移](../../../raw/current/scripts/components/container.lua#L1451-L1474) [指定数量转移](../../../raw/current/scripts/components/container.lua#L1526-L1549)

| 写入路径 | 网络负载 | 客户端消费 |
|---|---|---|
| 外层容器的 `GiveItem` 通过外层入槽检查且 `slot` 仍为 `nil` 时，按物品优先级与溢出过滤尝试候选。内层 `GiveItem` 返回成功，或部分转入使原堆叠数量变化时，创建通知。[转入与生成](../../../raw/current/scripts/components/container.lua#L447-L475) [溢出过滤](../../../raw/current/scripts/components/container.lua#L367-L374) | 父实体为外层容器，`item` 指专用容器，`isclosed` 固定置真以选择该通知分支。此创建点沿用通知的初始网络 target。[字段写入](../../../raw/current/scripts/components/container.lua#L459-L465) | dirty 回调要求父实体与 `item` 已存在，并检查专用容器的 replica 存在且对 `ThePlayer` 尚未打开。满足时在父实体暂存 `_receiveitemonopen`，并在专用容器物品上发 `container_got_item_while_closed`；物品格可缩放图标并清掉匹配的记录。[dirty](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L7-L21) [图标消费](../../../raw/current/scripts/widgets/itemtile.lua#L280-L295) |
| 人物库存的 `GiveItem` 选中专用容器槽位，该容器对库存主人尚未打开、允许打开，且 `droponopen` 未启用、实体无 `portablestorage` 标签。 | 调用 `Open` 尝试打开后直接生成通知，以专用容器为父、以库存主人为 target。合堆分支的 `item` 为已有堆叠、`isstack` 为真；空槽分支的 `item` 为传入物品、`isstack` 为假。[打开及写入](../../../raw/current/scripts/components/inventory.lua#L1112-L1134) | dirty 回调在父实体与 `item` 存在时暂存物品与 `isstack`。若该记录在容器槽位监听初始化时存在，合堆路径确认持有该物后排队处理堆叠变化，空槽路径在网络槽位中找到该物后排队处理入槽；初始化随后清暂存。[dirty](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L7-L13) [暂存](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L23-L28) [槽位监听消费](../../../raw/current/scripts/prefabs/container_classified.lua#L407-L455) |

外层容器路径在主模拟生成通知后，还检查主机的本地界面。存在 `ThePlayer`、外层容器已为该玩家打开、专用容器尚未为该玩家打开，且外层容器的最外层持有者为空或带 `container` 组件时，直接在专用容器上发 `container_got_item_while_closed`。[主机本地事件](../../../raw/current/scripts/components/container.lua#L467-L471)

通知实体移除时只清除仍指向自己那份数据的 `_receiveitemonopen`。槽位监听初始化若读到外层容器路径的暂存，也会在确认持有且对本地玩家尚未打开时安排一次物品格事件，然后清暂存。[移除条件](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L33-L38) [初始化补发](../../../raw/current/scripts/prefabs/container_classified.lua#L431-L455)

## 常见陷阱与限制

- 槽位数据和打开状态要分别检查。多人打开时，槽位代理走 `nil` target 分支，每人的 opener 继续按玩家定向；客户端界面开启和读取槽位分别有自己的条件。[多人目标和 opener](../../../raw/current/scripts/components/container_replica.lua#L191-L225) [槽位读取](../../../raw/current/scripts/components/container_replica.lua#L434-L447) [界面开启](../../../raw/current/scripts/components/container_replica.lua#L486-L511)
- 先按调用点解释通知的 `item`。外层容器转入时它指专用容器，`isclosed` 选择该通知路径，图标事件仍检查本地玩家实际的打开状态。库存尝试打开专用容器时，`item` 指传入物品或已有堆叠。实际收纳由组件的 `GiveItem`／`Put` 路径完成，通知写入界面使用的暂存。[外层容器路径](../../../raw/current/scripts/components/container.lua#L447-L475) [库存路径](../../../raw/current/scripts/components/inventory.lua#L1112-L1134) [通知消费](../../../raw/current/scripts/prefabs/container_closed_receiveitem_classified.lua#L7-L30)

## 验证记录

- 源码审阅：2026-11-29，`steam-buildid:26797476`。覆盖三个注册的构造、槽位写入与读取、普通／代理入口的打开与清理、专用容器两路通知的条件、负载和消费。人物公共输入、跨容器的客户端动作预览及 RPC 回滚暂缓。
- 游戏运行：未运行。多人开关、宿主与远端客户端的通知到达顺序、短寿命通知的动效结果未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
