---
title: "普通箱子关箱后，哪些监听和引用会清掉"
created: "2026-12-05"
updated: "2026-12-20"
type: mechanism
summary: "沿普通箱子的开关过程，查清面板、打开标记、槽位 classified 和箱体各自在何时解除监听或清空引用。"
aliases: ["箱子关闭后旧监听", "箱子面板关了但槽位读不到", "DetachOpener", "DetachClassified", "箱体移除"]
tags: [mechanism, lifecycle, ui, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["actions.lua", "componentactions.lua", "components/container.lua", "components/container_replica.lua", "components/workable.lua", "containers.lua", "entityreplica.lua", "entityscript.lua", "prefabs/container_classified.lua", "prefabs/container_opener.lua", "prefabs/treasurechest.lua", "screens/playerhud.lua", "standardcomponents.lua", "widgets/containerwidget.lua", "widgets/controls.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 普通箱子关箱后，哪些监听和引用会清掉

## 快速判断

- 用未升级、未烧焦的普通 `treasurechest` 对照一次打开与关闭。它在主模拟装配 `container`，使用独立的三乘三箱子窗口。开关接口见 [[reference/components/container#关键接口|容器组件]]，宿主接线见 [[reference/prefabs/treasurechest#关联机制导航|箱子]]。[注册](../../../../raw/current/scripts/prefabs/treasurechest.lua#L766-L767) [组件装配](../../../../raw/current/scripts/prefabs/treasurechest.lua#L142-L156) [布局](../../../../raw/current/scripts/containers.lua#L1209-L1228)
- 排查关箱后仍触发的槽位回调时，先看监听注册在哪一端、由哪个对象持有。主模拟的 replica 构造让箱体订阅自身的 `itemget`／`itemlose` 来同步槽位。远端 replica 挂接 `container_opener` 或 `container_classified` 时，才由箱体监听所挂对象的 `onremove`。面板另外向本端箱体订阅界面事件。[主模拟槽位接线](../../../../raw/current/scripts/components/container_replica.lua#L22-L45) [远端挂接](../../../../raw/current/scripts/components/container_replica.lua#L153-L178) [面板订阅](../../../../raw/current/scripts/widgets/containerwidget.lua#L122-L129)

## 关键流程

### 打开与关闭普通箱子的条件

1. 普通箱子的 `RUMMAGE` 候选要箱体未带 `burnt`、副本报告可开、玩家有库存副本且未骑乘。动作实际执行时，已经登记为打开者的玩家先走关箱分支。首次打开还要通过限制、角色、人数、`canbeopened` 和普通箱的可见性检查。可见性检查未通过时，动作仍可返回成功，箱体的打开名单没有因此更新。[动作候选](../../../../raw/current/scripts/componentactions.lua#L291-L306) [开关分支](../../../../raw/current/scripts/actions.lua#L1085-L1136)
2. 主模拟 `components.container:Open(doer)` 更新 `openlist` 和 `opencount`，再由 replica 创建定向给该玩家的 `container_opener`。监听主机上的打开者有 HUD 时直接打开窗口。远端通过 `AttachOpener` 安排零延时打开任务；实际打开还需 `classified` 已挂接、`doer` 为 `ThePlayer`、有 HUD 且本地窗口尚未打开。[登记和主机界面](../../../../raw/current/scripts/components/container.lua#L617-L647) [创建 opener](../../../../raw/current/scripts/components/container_replica.lua#L191-L205) [客户端接线](../../../../raw/current/scripts/prefabs/container_opener.lua#L7-L18) [调度](../../../../raw/current/scripts/components/container_replica.lua#L137-L151) [挂接](../../../../raw/current/scripts/components/container_replica.lua#L168-L179) [远端打开门禁](../../../../raw/current/scripts/components/container_replica.lua#L486-L511)
3. 主模拟 `components.container:Close(doer)` 先从打开名单去掉该玩家并减人数，再调用 `RemoveOpener`。单人关箱后，主模拟把已存在的槽位 classified 的 target 恢复为箱体，移除该玩家的 opener 并清掉对应表项。有 HUD 的主机在组件里直接关面板；远端由 opener 的移除回调进入下节的清理。多人打开时的 target 分支见 [[reference/prefabs/runtime-container-proxies#槽位数据与打开记录|槽位数据与打开记录]]。[主模拟关闭](../../../../raw/current/scripts/components/container.lua#L674-L705) [恢复 target](../../../../raw/current/scripts/components/container_replica.lua#L64-L69) [删除 opener](../../../../raw/current/scripts/components/container_replica.lua#L208-L226)

### 面板与网络对象各自解绑

| 观察对象 | 监听和清理 |
|---|---|
| **普通箱子的 HUD 面板** | `ContainerWidget:Open` 把 `itemlose`、`itemget` 和 `refresh` 的函数存到面板上，用 `widget.inst` 监听箱体。远端的 `container_classified` 把槽位 dirty 转成箱体的 `itemget`／`itemlose`，刷新也由箱体发给该面板。关闭时，HUD 找到该箱的面板，`Close` 用原函数和原箱体逐条注销三项监听，再清 `self.container`。延迟任务置 `should_close_widget` 后，若旧窗口仍在 `controls.containers[container]`，`Controls:OnUpdate` 才会清表项并销毁该窗口。若回收前同一箱子重新走到开窗分支，新窗口会覆盖该表项。此时更新循环只能处理当前表项，旧窗口已经退出这条回收路径。其三项监听在关闭时已注销。[槽位和刷新事件](../../../../raw/current/scripts/prefabs/container_classified.lua#L304-L314) [槽位 dirty 消费](../../../../raw/current/scripts/prefabs/container_classified.lua#L342-L367) [dirty 调度](../../../../raw/current/scripts/prefabs/container_classified.lua#L407-L421) [订阅](../../../../raw/current/scripts/widgets/containerwidget.lua#L122-L129) [HUD 关闭入口](../../../../raw/current/scripts/screens/playerhud.lua#L380-L396) [清理](../../../../raw/current/scripts/widgets/containerwidget.lua#L299-L340) [新窗口写入表项](../../../../raw/current/scripts/screens/playerhud.lua#L398-L425) [处理当前表项](../../../../raw/current/scripts/widgets/controls.lua#L634-L639) |
| **远端的 opener** | `AttachOpener` 让箱体监听该 opener 的 `onremove`，并在箱体上添加 `itemget`／`itemlose` 的制造栏刷新回调。opener 移除时，`DetachOpener` 注销三项监听，清自己保存的 opener 和移除函数，再刷新制造栏并调用 replica 的 `Close`。后者先取消尚未执行的开窗任务；本地已打开且 HUD 仍在时才调 HUD 关窗。[接线和解绑](../../../../raw/current/scripts/components/container_replica.lua#L168-L189) [取消任务和关面板](../../../../raw/current/scripts/components/container_replica.lua#L515-L537) |
| **远端的槽位 classified** | `AttachClassified` 让箱体监听该 classified 的 `onremove`。这条回调的 `DetachClassified` 只注销自身监听并把 `classified` 与 `ondetachclassified` 置空。关面板由 opener 的清理链负责。classified 复制到达时，`OnEntityReplicated` 先找父箱。找到父箱且内部 replica 已存在时，`TryAttachClassifiedToReplicaComponent` 直接调 `AttachClassified`。父箱还没有内部 replica 时，先暂存在父箱的 `container_classified` 字段，等 replica 构造时接走。若暂存时即移除，由 classified 自己的 `OnRemoveEntity` 清暂存字段。classified 实体上的 dirty 订阅，包括向 `TheWorld` 订阅的 `stackitemdirty`，属于该实体自己的移除清理。[挂接与暂存](../../../../raw/current/scripts/prefabs/container_classified.lua#L62-L76) [查找内部 replica](../../../../raw/current/scripts/entityreplica.lua#L88-L94) [接走暂存](../../../../raw/current/scripts/components/container_replica.lua#L49-L53) [绑定和解绑](../../../../raw/current/scripts/components/container_replica.lua#L153-L166) [classified 的订阅](../../../../raw/current/scripts/prefabs/container_classified.lua#L407-L429) [事件双向清理](../../../../raw/current/scripts/entityscript.lua#L1258-L1288) [实体移除入口](../../../../raw/current/scripts/entityscript.lua#L1749-L1754) |

旧 classified 移除后，`DetachClassified` 到清空引用为止。主模拟在构造 replica 时创建槽位 classified。开箱路径调整已有对象的网络目标，另外创建 opener。远端要恢复读槽，需有槽位 classified 的复制回调成功挂接，并有该箱的 opener。[创建槽位对象](../../../../raw/current/scripts/components/container_replica.lua#L22-L25) [开箱目标与 opener](../../../../raw/current/scripts/components/container_replica.lua#L191-L205) [解绑与挂接](../../../../raw/current/scripts/components/container_replica.lua#L153-L166) [槽位读取](../../../../raw/current/scripts/components/container_replica.lua#L434-L440)

远端可把 `IsOpenedBy(guy)` 和 `GetItemInSlot(slot)` 并列观察。前者要求 `guy` 非空且等于 `ThePlayer`，同时本地 opener、classified 均在，replica 的 `_isopen` 为真。后者要求 opener 与 classified，缺任一时返回 `nil`。此时用主模拟的实际槽位判断物品是否还在箱内。直接调 HUD 关闭方法走面板清理，主模拟的关闭入口在容器组件。[远端打开判定和读取](../../../../raw/current/scripts/components/container_replica.lua#L410-L447) [HUD 关闭](../../../../raw/current/scripts/screens/playerhud.lua#L380-L396) [主模拟关闭](../../../../raw/current/scripts/components/container.lua#L674-L693) 关箱后查转移结果，见 [[reference/mechanisms/network-state/chest-slot-transfer-confirmation#核对转移成功与关箱后的请求|核对转移成功与关箱后的请求]]。

### 真正移除箱体

- Lua `EntityScript:Remove()` 先发出箱体自己的 `onremove`，再清理双向事件订阅和待执行任务，随后依次执行组件的 `OnRemoveEntity` 和 replica 的同名钩子。组件的钩子就是 `Close`。主模拟的 replica 钩子移除剩余的 classified 和 opener 并清相应记录。远端若先移除箱体，事件清理已从仍挂接的 opener、classified 移除箱体的订阅。随后远端 replica 钩子只处理仍挂接的 opener，清其 `_parent` 并调用 `DetachOpener`。若 classified 先移除且监听仍在，移除事件会触发 `DetachClassified`，将 `classified` 与 `ondetachclassified` 置空。[事件清理](../../../../raw/current/scripts/entityscript.lua#L1258-L1288) [移除顺序](../../../../raw/current/scripts/entityscript.lua#L1738-L1766) [组件钩子](../../../../raw/current/scripts/components/container.lua#L1086-L1087) [replica 钩子](../../../../raw/current/scripts/components/container_replica.lua#L111-L125) [classified 引用清理](../../../../raw/current/scripts/components/container_replica.lua#L153-L166)
- 对照正常关箱与锤毁时，分别观察 opener 和箱体的 `onremove`。未升级普通箱在锤击过程的 `onwork` 回调中已经关箱，最后一次锤击仍先执行这段回调，随后 `onfinish` 才删除宿主。即使锤毁前有开盖画面，开关清理也可以先于宿主删除。[锤击回调安装](../../../../raw/current/scripts/prefabs/treasurechest.lua#L159-L170) [先工作后完成](../../../../raw/current/scripts/components/workable.lua#L148-L164) [关箱与删除](../../../../raw/current/scripts/prefabs/treasurechest.lua#L49-L72)

## 常见陷阱与限制

- 烧焦后看见容器消失时，先查的是组件。普通箱走默认烧毁路径时先关箱再 `RemoveComponent("container")`，留下烧焦箱体。主模拟的 `UnreplicateComponent` 从 `_container` 切到 `__container` 标签，和实体的 `Remove` 是不同的清理入口。[普通箱烧毁分支](../../../../raw/current/scripts/prefabs/treasurechest.lua#L343-L364) [默认处理](../../../../raw/current/scripts/standardcomponents.lua#L52-L84) [默认处理末尾](../../../../raw/current/scripts/standardcomponents.lua#L104-L130) [组件移除](../../../../raw/current/scripts/entityscript.lua#L670-L684) [副本标签](../../../../raw/current/scripts/entityreplica.lua#L62-L67) 这条路径的组件移除钩子仍是 `Close`。就 Lua 路径而言，箱体保留主模拟 replica 构造时注册的两条 `itemget`／`itemlose` 回调，内部 replica 继续引用隐藏的槽位 classified。用于解绑这两条回调的 replica `OnRemoveFromEntity` 实现处于注释内。切换标签后，`inst.replica.container` 经标签校验读为 `nil`，内部 `rawget(inst.replica, "_").container` 仍保有原对象。若随后锤掉残架，箱体 `Remove` 清事件登记，再调用内部 replica 的 `OnRemoveEntity` 回收 classified。[组件钩子](../../../../raw/current/scripts/components/container.lua#L1086-L1087) [主模拟订阅](../../../../raw/current/scripts/components/container_replica.lua#L22-L45) [已注释的解绑](../../../../raw/current/scripts/components/container_replica.lua#L79-L109) [隐藏实体](../../../../raw/current/scripts/prefabs/container_classified.lua#L1031-L1039) [属性读取](../../../../raw/current/scripts/entityscript.lua#L210-L211) [标签校验](../../../../raw/current/scripts/entityreplica.lua#L30-L32) [锤毁删箱](../../../../raw/current/scripts/prefabs/treasurechest.lua#L49-L61) [实体移除清理](../../../../raw/current/scripts/entityscript.lua#L1749-L1766) [回收 classified](../../../../raw/current/scripts/components/container_replica.lua#L111-L125)

## 验证记录

- Steam build `26797476`。回查普通箱主模拟开关，远端 opener 与 classified 的挂接、面板订阅、三处解绑，以及同端实体移除钩子与烧焦组件移除。
- 未覆盖持有者转移、槽位请求最终结果、存读档和跨分片。
- 游戏未运行。快速重开窗口的实际呈现，以及网络 target 切换后远端实体的实际到达、撤销或回调先后待实测。烧焦残架的引用与订阅按 Lua 路径判定，引擎侧的运行期回收待实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期]]。
