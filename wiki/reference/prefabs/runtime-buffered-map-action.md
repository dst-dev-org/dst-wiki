---
title: "地图选点动作代理（bufferedmapaction）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪运输无人机与传送宝珠碎片如何为指定玩家挂起地图动作、同步动作码，以及在哪里取消和结算。"
aliases: ["bufferedmapaction", "地图选点动作代理", "地图动作缓冲实体", "地图选点取消"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/bufferedmapaction.lua", "prefabs/wx78_drone_delivery.lua", "prefabs/vault_orb_refined.lua", "components/mapdeliverable.lua", "components/vaultorbteleporter.lua", "components/playercontroller.lua", "screens/mapscreen.lua", "networkclientrpc.lua", "componentactions.lua", "actions.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 地图选点动作代理（bufferedmapaction）

## 快速判断

- `bufferedmapaction` 是一次地图选点会话的网络实体。运输无人机和传送宝珠碎片分别由自己的主模拟组件在 `StartMapAction` 成功时创建它，以物件为父实体，以发起玩家为网络目标。[无人机创建](../../../raw/current/scripts/components/mapdeliverable.lua#L68-L83) [宝珠创建](../../../raw/current/scripts/components/vaultorbteleporter.lua#L43-L58) [父实体与玩家](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L62-L75)
- 调整地图选点显示可查选点动作码和宿主的 `bufferedmapaction_icondata`。针对两种用法的实际准入、送达与传送去向，见 [[reference/components/mapdeliverable|mapdeliverable]]、[[reference/components/vaultorbteleporter|vaultorbteleporter]]。[动作码和标记](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L1-L29)
- 设置代理会使本地玩家尝试打开指定物件的地图选点界面；移除会清理对应宿主字段并触发组件接线的取消通知。组件保存的 `self.bufferedmapaction` 另有清理入口。[界面入口](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L21-L47) [无人机取消](../../../raw/current/scripts/components/mapdeliverable.lua#L68-L91) [宝珠取消](../../../raw/current/scripts/components/vaultorbteleporter.lua#L43-L65)
- 代理承载动作码，地图目标及选点经地图界面送往动作执行。飞行路线和传送目标各由具名动作函数校验。[界面派发](../../../raw/current/scripts/screens/mapscreen.lua#L1347-L1385) [投递执行](../../../raw/current/scripts/actions.lua#L6890-L6900) [传送执行](../../../raw/current/scripts/actions.lua#L7044-L7064)

## 注册与构造

`prefablist.lua` 登记加载 `bufferedmapaction`。`prefabs/bufferedmapaction.lua` 字面返回 `Prefab("bufferedmapaction", fn)`，配送无人机与传送宝珠碎片也分别声明了该依赖。[加载](../../../raw/current/scripts/prefablist.lua#L182) [注册](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L109) [无人机依赖](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L540-L546) [宝珠依赖](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L5-L7)

| 端 | `fn` 的接口与分界 |
|---|---|
| 共用 | 创建 Transform 和 Network，加 `CLASSIFIED` 标签，建立 `net_ushortint` 字段 `bufferedmapaction.action` 与 `actiondirty` 事件，安装 `GetAction`／`OnRemoveEntity` 后调用 `SetPristine`。`GetAction()` 按字段值查 `ACTIONS_BY_ACTION_CODE`。[读取](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L50-L52) [共用构造](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L78-L91) |
| 主模拟 | `SetupMapAction` 写宿主字段、设父实体、写 `action.code`，用 `SetClassifiedTarget(doer)` 定向并记录 `inst.doer`。`IsDoer(doer)` 要求参数非空且等于该记录。工厂设 `persists = false`。[设置与判断](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L58-L75) [端分界](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L93-L107) |
| 非主模拟 | `OnEntityReplicated` 找父实体，有父实体才写 `parent.bufferedmapaction` 并接取消监听。构造时订阅 `actiondirty`；本端 `IsDoer(doer)` 要求参数非空且等于 `ThePlayer`。[挂接与判断](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L32-L41) [客户端判定](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L54-L56) [端分界](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L93-L99) |

## 关联机制导航

| 宿主 | 创建条件与动作消费者 |
|---|---|
| `wx78_drone_delivery`、`wx78_drone_delivery_small` | 主模拟工厂挂 `mapdeliverable` 和开始／取消回调。`STARTMAPDELIVER` 检查起点可飞，再调用 `StartMapAction`；组件拒绝已有代理或开始回调返回失败的请求，成功后以 `MAPDELIVER_MAP` 配置代理。场景收集器在代理动作与 `IsDoer` 命中且对应左键路径时给出 `MAPDELIVER_MAP` 候选。[[reference/prefabs/wx78-delivery-drone#地图投递与落地|运输无人机]]。[工厂与变体](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L592-L618) [两次工厂调用](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L670-L671) [开始动作](../../../raw/current/scripts/actions.lua#L6861-L6868) [组件门禁](../../../raw/current/scripts/components/mapdeliverable.lua#L68-L82) [动作收集](../../../raw/current/scripts/componentactions.lua#L570-L585) |
| `vault_orb_refined` | 主模拟工厂挂 `vaultorbteleporter`。`STARTVAULTORBTELEPORT` 从动作物品调用组件。组件先检查已有代理和开始回调，成功后创建 `VAULTORBTELEPORT_MAP` 代理。该宿主的开始回调为发起者加目的地追踪标签。物品收集器按动作与 `IsDoer` 选择 `VAULTORBTELEPORT_MAP` 或起始动作。[[reference/prefabs/vault-orb#传送消费者|传送宝珠碎片]]。[组件挂接](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L82-L101) [标签](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L49-L52) [开始动作](../../../raw/current/scripts/actions.lua#L7010-L7014) [组件门禁](../../../raw/current/scripts/components/vaultorbteleporter.lua#L43-L58) [动作收集](../../../raw/current/scripts/componentactions.lua#L3102-L3111) |

## 地图界面、取消与执行

1. 主模拟 `SetupMapAction` 遇到有 HUD 的发起者会直接调用 `OnActionDirty`，非主模拟通过 dirty 监听进入。该函数要求有 `ThePlayer` 及其 `playercontroller`，从代理父实体取地图目标，再以 `GetAction()` 的结果调用 `PullUpMap`。若宿主给了 `bufferedmapaction_icondata`，先创建有 MiniMapEntity 的本地图标并设代理为父实体。图标名按 `selectedicon`、`icon`、宿主 prefab 名回退，并绘于战争迷雾之上。无人机工厂给了 `name.."_selected"`。[图标和 dirty](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L1-L29) [主模拟直接调用](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L62-L75) [无人机图标](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L583-L597) [设置地图目标](../../../raw/current/scripts/components/playercontroller.lua#L467-L476)
2. 地图销毁或换目标时，`MapScreen` 向旧地图目标推 `cancelmaptarget`，传入界面所属玩家。非主模拟代理的监听以空动作码和坐标、带宿主的 `DoActionOnMap` RPC 转发取消。服务端取消分支以 RPC 发起玩家重新推此事件，主模拟的代理监听核对发起者是原 `doer` 后才移除。[关闭](../../../raw/current/scripts/screens/mapscreen.lua#L147-L160) [换目标](../../../raw/current/scripts/screens/mapscreen.lua#L581-L591) [客户端转发](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L32-L39) [服务端取消](../../../raw/current/scripts/networkclientrpc.lua#L1152-L1180) [玩家核对](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L62-L75)
3. 确认选点时，两项具名动作都声明 `closes_map`。界面的相应分支先发取消事件并关闭地图，再用局部变量保存的目标和所选点调用 `OnMapAction`。这是界面调用顺序，选点成败有自己的检查。`MAPDELIVER_MAP` 检查点和飞行线路后进入 `SendToPoint`。`VAULTORBTELEPORT_MAP` 核对目标图标、通路、物品组件以及图标指向的实体，再调用 `Activate`。[动作定义](../../../raw/current/scripts/actions.lua#L723-L734) [界面顺序](../../../raw/current/scripts/screens/mapscreen.lua#L1347-L1385) [配送执行](../../../raw/current/scripts/actions.lua#L6890-L6900) [传送位置与执行](../../../raw/current/scripts/actions.lua#L7016-L7064)

`SendToPoint` 在配送已经进行时拒绝，当前有组件代理时还校验动作与 `IsDoer`。随后运行开始配送回调，成功才 `CancelMapAction`、保存出发点和目的地并启动组件更新。宝珠的 `Activate` 先要求目的地组件，再调用宿主回调，实际位移由发送给玩家的 `vault_teleport` 事件所携 `onplayerready` 回调执行。[配送执行](../../../raw/current/scripts/components/mapdeliverable.lua#L101-L129) [宝珠目标组件](../../../raw/current/scripts/components/vaultorbteleporter.lua#L67-L80) [位移与耗用](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L9-L47)

## 常见陷阱与限制

- 宿主字段 `target.bufferedmapaction` 与组件内 `self.bufferedmapaction` 各有生命周期。实体移除时，本体回调只清理仍指向自己的父实体字段，组件接的 `onremove` 监听调用各自的取消回调。组件主动 `CancelMapAction()` 时显式移除实体并清组件引用，组件自身或宿主销毁也有清理入口。`EntityScript:Remove` 先推 `onremove`，稍后才调用实体的 `OnRemoveEntity`。[父字段清理](../../../raw/current/scripts/prefabs/bufferedmapaction.lua#L43-L47) [配送监听及宿主移除](../../../raw/current/scripts/components/mapdeliverable.lua#L12-L38) [配送组件取消](../../../raw/current/scripts/components/mapdeliverable.lua#L85-L91) [宝珠监听及宿主移除](../../../raw/current/scripts/components/vaultorbteleporter.lua#L10-L29) [宝珠组件取消](../../../raw/current/scripts/components/vaultorbteleporter.lua#L60-L65) [移除次序](../../../raw/current/scripts/entityscript.lua#L1738-L1759) [实体回调位置](../../../raw/current/scripts/entityscript.lua#L1787-L1805)
- 原版宿主各自接上了连续动作的收尾。无人机的取消回调发送 `interruptcontinuousaction`，等收到匹配锁定者的 `stopcontinuousaction` 时，经 `SetLockedForUser` 清理代理引用和锁。宝珠的取消回调还移除目的地追踪标签，宝珠收到 `stopcontinuousaction` 时调用组件 `CancelMapAction`。[无人机锁清理](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L180-L189) [无人机的两条回调](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L497-L507) [无人机监听](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L628-L635) [宝珠回调](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L49-L63) [宝珠监听](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L97-L101)

## 验证记录

- 源码审阅覆盖 `steam-buildid:26797476` 的字面注册、两类主模拟宿主、代理同步与本地消费、取消转发与实际执行入口。简中 `STRINGS.NAMES` 和 `SKIN_NAMES` 精确键未命中该运行实体，标题采用功能描述。
- 公共地图输入、连续动作状态图、远端动作预测与技能树资格暂缓至 PC 先导。未运行游戏，未实测图标寿命、远端消息到达时序或多人争用。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
