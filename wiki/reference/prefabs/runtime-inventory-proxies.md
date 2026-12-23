---
title: "玩家物品栏与单件物品网络代理"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪玩家物品栏的主槽、装备槽、活动物品和界面可见性，以及单件物品的网络目标与物品格数据。"
aliases: ["inventory_classified", "inventoryitem_classified", "物品栏网络代理", "装备槽同步", "活动物品同步", "物品格耐久同步"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/world.lua", "prefabs/player_common.lua", "prefabs/inventory_classified.lua", "prefabs/inventoryitem_classified.lua", "components/inventory.lua", "components/inventory_replica.lua", "components/inventoryitem.lua", "components/inventoryitem_replica.lua", "components/finiteuses.lua", "components/container_replica.lua", "entityreplica.lua", "widgets/inventorybar.lua", "widgets/itemtile.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 玩家物品栏与单件物品网络代理

## 快速判断

- 职责与适用：`inventory_classified` 是玩家的网络子实体，保存活动物品、主槽、装备槽及界面可见状态。`inventoryitem_classified` 是物品的网络子实体，保存该物品的图标、使用进度和拾取来源等数据。[物品栏字段](../../../raw/current/scripts/prefabs/inventory_classified.lua#L1581-L1597) [物品字段](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L177-L211)
- 优先使用：查询持有范围用 [[reference/components/inventory#携带范围的选择|inventory]]；物品的归属与收纳条件用 [[reference/components/inventoryitem#生命周期|inventoryitem]]。客户端主槽接口通过 `inventory_replica` 读 classified，物品格通过 `inventoryitem_replica` 还原并消费物品数据。[物品栏读取](../../../raw/current/scripts/components/inventory_replica.lua#L308-L329) [物品反序列化](../../../raw/current/scripts/components/inventoryitem_replica.lua#L256-L264) [物品格初始化](../../../raw/current/scripts/widgets/itemtile.lua#L396-L418)
- 重要副作用：库存开关同时改网络目标和可见位；`Show`／`Hide` 走单独的可见位路径。单件物品的网络目标随持有者或容器打开人数调整，父实体始终是物品本身。[库存目标与可见位](../../../raw/current/scripts/components/inventory_replica.lua#L145-L173) [物品设父](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L19) [物品目标](../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191)
- 修改边界：实际槽位、持有者与组件进度由主模拟写入。客户端的槽位和物品格经 replica、netvar 与事件读取数据，使用进度会量化后再还原。[主槽写入](../../../raw/current/scripts/components/inventory.lua#L1140-L1152) [主模拟进度写入](../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L254) [量化与事件](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L46)

## 注册与构造

两项都是字面注册，列在 [Prefab 加载名单](../../../raw/current/scripts/prefablist.lua#L602-L603)。工厂双端建立 Network 与字段、隐藏实体、打 `CLASSIFIED` 标签并调用 `SetPristine`；主模拟额外添加 Transform 和 `persists = false`。客户端延后注册 dirty 监听。

| 注册名 | 工厂与端分界 | 父实体与销毁 |
|---|---|---|
| `inventory_classified` | `fn` 从服务器游戏模式的 `GetMaxItemSlots` 建主槽表，按 `EQUIPSLOTS` 建装备槽表。主模拟提供各槽写接口，非主模拟提供挂接及读取接口。角色公共工厂列它为依赖。[字段与构造](../../../raw/current/scripts/prefabs/inventory_classified.lua#L1556-L1607) [端接口与注册](../../../raw/current/scripts/prefabs/inventory_classified.lua#L1641-L1664) [依赖](../../../raw/current/scripts/prefabs/player_common.lua#L2231-L2236) | 主模拟 `inventory_replica` 要求宿主带 `player` 标签才创建它，以宿主为父实体，安排零延时静态任务开启库存。宿主移除时，replica 取消待执行的开启任务，调用 `Close(true)` 并回收代理。[生成](../../../raw/current/scripts/components/inventory_replica.lua#L1-L33) [回收](../../../raw/current/scripts/components/inventory_replica.lua#L38-L54) |
| `inventoryitem_classified` | `fn` 建立图标、收纳标记、拾取坐标与各进度等字段；主模拟装序列化接口，非主模拟装反序列化、挂接与 dirty 监听。它在世界的公共 classified 依赖里。[依赖](../../../raw/current/scripts/prefabs/world.lua#L221-L228) [字段与构造](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L177-L234) [端接口与注册](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L236-L263) | 主模拟 `inventoryitem_replica` 创建，以实际物品为父实体；物品移除时 replica 回收代理。[生成](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L19) [回收](../../../raw/current/scripts/components/inventoryitem_replica.lua#L64-L79) |

## 关联机制导航

| 对象 | 用途和入口 |
|---|---|
| `inventory` 组件与 replica | 在可复制组件表中。玩家公共工厂打 `player` 标签，并在主模拟装 `inventory`。组件持有库存状态，replica 把事件转为槽位更新。[[reference/components/inventory|库存组件]]。[复制登记](../../../raw/current/scripts/entityreplica.lua#L5-L17) [玩家标签](../../../raw/current/scripts/prefabs/player_common.lua#L2449-L2456) [组件安装](../../../raw/current/scripts/prefabs/player_common.lua#L2709-L2719) [转发](../../../raw/current/scripts/components/inventory_replica.lua#L14-L26) |
| `inventoryitem` 组件与 replica | 在可复制组件表中。组件的图标、持有者属性变更回调交给 replica。[[reference/components/inventoryitem|物品组件]]。[复制登记](../../../raw/current/scripts/entityreplica.lua#L5-L17) [属性回调](../../../raw/current/scripts/components/inventoryitem.lua#L1-L15) [图标读写](../../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L169) [目标切换](../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191) |
| `container_classified` | 打开容器后通过容器自己的槽位代理读内容；容器切换打开者时会重设现有物品的 replica 网络目标。[[reference/prefabs/runtime-container-proxies#containerclassified|容器槽位与打开记录]]。[容器接线](../../../raw/current/scripts/components/container_replica.lua#L191-L225) |

## 物品栏槽位与可见性

### inventory_classified

1. 主模拟的 `inventory_replica` 订阅玩家 `newactiveitem`、`itemget`／`itemlose`、`equip`／`unequip`，写活动物品引用、主槽引用和装备槽引用。有效物品引用写入后，三路都让该物品序列化使用数据，主槽 `itemget` 额外传拾取坐标。[事件接线](../../../raw/current/scripts/components/inventory_replica.lua#L14-L26) [网络槽位写入](../../../raw/current/scripts/prefabs/inventory_classified.lua#L17-L51)
2. 客户端复制时尝试附着到父实体的 replica。若 replica 尚不存在，先在父实体暂存，随后由 replica 构造接走并安装移除和可见性监听。活动物品、主槽与装备槽的 dirty 回调排零延时静态任务，按本地状态重发相应事件；`InventoryBar` 订阅玩家身上的事件刷新相应格位。[复制挂接和暂存](../../../raw/current/scripts/prefabs/inventory_classified.lua#L73-L87) [消费暂存](../../../raw/current/scripts/components/inventory_replica.lua#L28-L33) [正式挂接](../../../raw/current/scripts/components/inventory_replica.lua#L111-L128) [dirty 调度](../../../raw/current/scripts/prefabs/inventory_classified.lua#L565-L588) [事件条件](../../../raw/current/scripts/prefabs/inventory_classified.lua#L448-L510) [栏位消费](../../../raw/current/scripts/widgets/inventorybar.lua#L108-L114)
3. `Inventory:Open` 使 replica 把 target 指向玩家并写 `visible=true`；`Close` 把 target 指向 classified 自身并写 `visible=false`。已打开时 `Show`／`Hide` 修改可见位。客户端 `visibledirty` 在父实体有 HUD 时切换制作栏和物品栏，代理解绑时也会隐藏界面并推清空活动物品等事件。[组件入口](../../../raw/current/scripts/components/inventory.lua#L2019-L2048) [Hide](../../../raw/current/scripts/components/inventory.lua#L2060-L2069) [Close](../../../raw/current/scripts/components/inventory.lua#L2090-L2115) [目标与可见位](../../../raw/current/scripts/components/inventory_replica.lua#L145-L173) [HUD 监听](../../../raw/current/scripts/components/inventory_replica.lua#L60-L69) [解绑](../../../raw/current/scripts/components/inventory_replica.lua#L130-L139)

## 单件物品的数据与网络目标

### inventoryitem_classified

物品入库存时，组件更新直接持有者并把物品挂到其下，移出时清掉持有者；其 `owner` 属性回调调用 `inventoryitem_replica:SetOwner`。当持有者是容器，容器切换打开者同样调用该接口。以下 target 指 Lua 传给 `Network:SetClassifiedTarget` 的参数。[持有者属性回调](../../../raw/current/scripts/components/inventoryitem.lua#L9-L11) [设置与清除](../../../raw/current/scripts/components/inventoryitem.lua#L285-L291) [收纳与移出](../../../raw/current/scripts/components/inventoryitem.lua#L348-L375) [开关容器刷新槽内物品](../../../raw/current/scripts/components/container_replica.lua#L191-L225) [SetOwner](../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191)

| 持有状态 | 物品实体 target（有 Network 时） | `inventoryitem_classified` target（存在时） |
|---|---|---|
| 直接持有者为零人打开的容器，或已有非容器持有者 | 直接持有者 | 直接持有者 |
| 直接持有者为一人打开的容器 | 该打开者 | 该打开者 |
| 直接持有者为多人打开的容器 | `nil`，并让物品走 `ForceOutOfLimbo(true)` | `nil` |
| 无持有者 | `nil` | 物品实体自身 |

客户端收到代理时按父物品挂接 `inventoryitem` replica，replica 尚未建立时先在父物品暂存。主模拟物品销毁会回收代理，客户端已正式挂接时监听代理移除以清除其引用。[客户端入口](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L1-L15) [领取暂存](../../../raw/current/scripts/components/inventoryitem_replica.lua#L41-L46) [销毁与解绑](../../../raw/current/scripts/components/inventoryitem_replica.lua#L64-L79)

| 数据 | 主模拟写入 | 客户端读取 |
|---|---|---|
| 图标 `image`／`atlas` | 物品组件属性调 replica 的 `SetImage`／`SetAtlas` 写 hash。[属性回调](../../../raw/current/scripts/components/inventoryitem.lua#L1-L7) [写入](../../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L169) | 两字段共走 `imagedirty`，代理在父物品上发 `imagechange`，物品格监听图标刷新。[字段](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L187-L188) [监听与转发](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L17-L21) [监听登记](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L174) [物品格](../../../raw/current/scripts/widgets/itemtile.lua#L188-L200) |
| 使用进度 `percentused` | 如 `finiteuses:SetUses` 发 `percentusedchange` 后，replica 订阅并序列化。初始化物品数据时，使用进度按 armor、finiteuses、fueled 顺序取第一个存在的组件。[finiteuses](../../../raw/current/scripts/components/finiteuses.lua#L64-L75) [写监听](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L19) [初始序列化](../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L254) | `255` 表示未提供进度，`0` 表示零，正进度量化为 `1` 到 `100`。客户端通过 dirty 或物品格初始化触发反序列化，收到有效值时在父物品发 `percentusedchange`，物品格调用 `SetPercent`。[编解码](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L23-L31) [dirty 监听](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L165-L171) [初始化](../../../raw/current/scripts/widgets/itemtile.lua#L396-L418) [物品格消费](../../../raw/current/scripts/widgets/itemtile.lua#L297-L300) |
| 新鲜度与充能 | replica 监听 `perishchange`、`forceperishchange` 和 `rechargechange`，槽位初始序列化也会写进度及充能时长。[写监听](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L19) [初始序列化](../../../raw/current/scripts/components/inventoryitem_replica.lua#L236-L254) | 有效的新鲜度或充能数据从代理回推父物品事件。进行中的充能值低于 `180` 且时长字段非负时，客户端按 `FRAMES` 安排进度更新；完成值 `180` 停止本地更新。新鲜度的显示走腐烂表或带新鲜度标签的百分比，充能由已有充能框的物品格订阅。[新鲜度解码](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L33-L47) [充能解码与更新](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L49-L110) [物品格读取](../../../raw/current/scripts/widgets/itemtile.lua#L302-L321) |
| 拾取来源 `src_pos` | 主槽或容器槽位写入时调用 `SetPickupPos`。有坐标时写有效位、X 与 Z；无坐标时清有效位。[主槽写入](../../../raw/current/scripts/prefabs/inventory_classified.lua#L27-L39) [字段写入](../../../raw/current/scripts/components/inventoryitem_replica.lua#L219-L233) | 有效位为真时从 replica 取 `Vector3(x, 0, z)`，物品栏槽位 dirty 重建的 `itemget` 携带该来源。[字段读取](../../../raw/current/scripts/components/inventoryitem_replica.lua#L229-L233) [槽位事件](../../../raw/current/scripts/prefabs/inventory_classified.lua#L472-L497) |

## 常见陷阱与限制

- 客户端拿到的物品栏槽位读数可能含本地预览。主槽／装备槽读取优先使用各自的预览表；同步刷新时清这些表并从网络引用重取活动物品。判定主模拟已经落槽时应查其组件状态。[replica 读分支](../../../raw/current/scripts/components/inventory_replica.lua#L308-L329) [客户端读分支](../../../raw/current/scripts/prefabs/inventory_classified.lua#L135-L151) [刷新](../../../raw/current/scripts/prefabs/inventory_classified.lua#L410-L423)
- 收纳时检查单件物品的直接持有者及该容器的人数。容器槽位代理、逐玩家 opener 与物品自身代理各自有 target；物品仍以自身为 classified 的网络父实体。[物品设父](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L19) [目标规则](../../../raw/current/scripts/components/inventoryitem_replica.lua#L171-L191) [容器数据与 opener 目标](../../../raw/current/scripts/components/container_replica.lua#L191-L225)

## 验证记录

- 源码审阅：2026-11-29，`steam-buildid:26797476`。覆盖两个字面注册、主模拟创建与目标切换、客户端挂接、库存开关及槽位事件、代表性物品数据与物品格消费。人物公共动作过滤、控制器输入、浮持／扛重物与状态图联动、跨库存预测与 RPC 回滚暂缓。
- 游戏运行：未运行。重连、多人开关容器、网络目标切换后的可见时序和充能显示未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
