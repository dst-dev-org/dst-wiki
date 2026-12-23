---
title: "绑定、施工与书写的交互代理"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查清绑定、施工槽和书写 classified 的父实体、网络接收者、客户端消费条件及撤销路径。"
aliases: ["attunable_classified", "constructionsite_classified", "writeable_classified", "绑定来源代理", "施工材料槽同步", "书写权限代理"]
tags: [prefab, network, network-sync, server-client, ui]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/attunable_classified.lua", "prefabs/constructionsite_classified.lua", "prefabs/writeable_classified.lua", "components/attunable.lua", "components/attuner.lua", "components/constructionsite.lua", "components/constructionsite_replica.lua", "components/constructionbuilder.lua", "components/writeable.lua", "components/writeable_replica.lua", "entityreplica.lua", "entityscript.lua", "widgets/statusdisplays.lua", "widgets/containerwidget.lua", "networkclientrpc.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 绑定、施工与书写的交互代理

## 快速判断

- `attunable_classified` 父接且定向发送给已绑定玩家，携带来源 GUID 和类型标签；远处来源实体不可见时，玩家 `attuner` 仍可判断绑定类别。 [连接](../../../raw/current/scripts/prefabs/attunable_classified.lua#L17-L26) [玩家查询](../../../raw/current/scripts/components/attuner.lua#L13-L32)
- `constructionsite_classified` 和 `writeable_classified` 父接交互目标，网络接收者分别是正在施工或书写的玩家。施工代理携带材料槽计数，书写代理以可见性传达当前编写权限；最终提交由服务端组件处理。 [施工](../../../raw/current/scripts/components/constructionsite_replica.lua#L58-L95) [书写](../../../raw/current/scripts/components/writeable_replica.lua#L73-L101) [书写网络目标](../../../raw/current/scripts/components/writeable_replica.lua#L122-L126)
- 判断客户端能否读数据时先核对收到的是当前权限代理还是宿主 replica。施工启用标志在宿主上同步，书写正文由宿主组件持有及存档。 [施工布尔值](../../../raw/current/scripts/components/constructionsite_replica.lua#L1-L13) [书写存读](../../../raw/current/scripts/components/writeable.lua#L91-L109)

## 注册与构造

三者是隐藏的 Network／`CLASSIFIED` 实体，主模拟设 `persists=false`。施工和书写在主模拟另加 Transform，工厂注释说明用于随父实体睡眠，客户端用 `OnEntityReplicated` 接线。 [绑定构造](../../../raw/current/scripts/prefabs/attunable_classified.lua#L28-L53) [施工构造](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L47-L77) [书写构造](../../../raw/current/scripts/prefabs/writeable_classified.lua#L23-L44)

| 注册名 | 创建者与父实体 | 客户端入口 |
|---|---|---|
| `attunable_classified` | `attunable:LinkToPlayer` 通过身份、未绑定与费用门禁后生成；存档恢复的建链跳过费用回调。父实体和网络目标都是玩家。 [实际注册](../../../raw/current/scripts/prefabs/attunable_classified.lua#L56) [建链](../../../raw/current/scripts/components/attunable.lua#L86-L109) [附加](../../../raw/current/scripts/prefabs/attunable_classified.lua#L17-L21) | 零延迟任务等初值反序列化后，向父玩家的 `attuner` 注册。 [时序](../../../raw/current/scripts/prefabs/attunable_classified.lua#L35-L51) |
| `constructionsite_classified` | 主模拟的 `constructionsite` replica 构造时生成，父实体是施工目标。`SetBuilder(builder)` 定向发送给建造者；空建造者把 classified target 设为目标实体本身。 [实际注册](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L82) [创建](../../../raw/current/scripts/components/constructionsite_replica.lua#L1-L13) [改目标](../../../raw/current/scripts/components/constructionsite_replica.lua#L62-L71) | `OnEntityReplicated` 取父实体并挂到 replica；尚无 replica 时暂存引用。 [挂接](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L29-L41) |
| `writeable_classified` | 主模拟的 `writeable` replica 构造时生成，父实体是可书写对象。`SetWriter(writer)` 定向发送给书写者，空书写者则把 target 设为对象本身。 [实际注册](../../../raw/current/scripts/prefabs/writeable_classified.lua#L47) [创建](../../../raw/current/scripts/components/writeable_replica.lua#L3-L17) [改目标](../../../raw/current/scripts/components/writeable_replica.lua#L122-L126) | `OnEntityReplicated` 走和施工同类的挂接／暂存路径；真正挂接后另排界面启动任务。 [挂接](../../../raw/current/scripts/prefabs/writeable_classified.lua#L5-L17) [开界面任务](../../../raw/current/scripts/components/writeable_replica.lua#L49-L60) |

## 三种交互的写入与消费

### 绑定来源与玩家 attuner

`LinkToPlayer` 在主模拟生成代理、按需加 `attunable_tag`，随后 `AttachToPlayer` 写 `net_uint source_guid` 并注册。客户端注册成功要求父实体存在且有 `attuner`；同一路径在成功时设置代理 `OnRemoveEntity`，移除时调用父玩家 `UnregisterAttunedSource`。服务端解链显式删除代理。绑定关系的存档写在来源组件，恢复时按 userid 重新建链。 [建链](../../../raw/current/scripts/components/attunable.lua#L93-L109) [注册与注销](../../../raw/current/scripts/prefabs/attunable_classified.lua#L1-L26) [解链](../../../raw/current/scripts/components/attunable.lua#L121-L134) [存档与恢复](../../../raw/current/scripts/components/attunable.lua#L137-L164)

`attuner` 按来源 GUID 存代理并推送 `gotnewattunement`／`attunementlost`。客户端消费本地玩家关系，例如复活按钮可从代理标签区分绑定类型，失去单个来源时还会查是否存在同类来源。同帧事件顺序无保证。 [关系表](../../../raw/current/scripts/components/attuner.lua#L58-L78) [界面消费](../../../raw/current/scripts/widgets/statusdisplays.lua#L356-L383)

### 施工材料槽与建造者

服务端成功打开施工用容器后，`OnStartConstruction` 将操作玩家设为 `builder`，驱动 replica 的网络目标 setter。停工或施工结算清空 `builder`，同一个代理恢复以宿主为网络目标。材料添加、扣除和读档向代理写槽位计数。代理固定四个 `net_byte` 槽，越界写入无效果，读取越界槽返回 0。 [开始施工](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L69) [builder 写入与清空](../../../raw/current/scripts/components/constructionsite.lua#L73-L83) [结算清空](../../../raw/current/scripts/components/constructionsite.lua#L113-L119) [添加和扣除](../../../raw/current/scripts/components/constructionsite.lua#L131-L159) [读档](../../../raw/current/scripts/components/constructionsite.lua#L232-L238) [槽与读写](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L5-L22) [netvar 定义](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L53-L65)

replica 有权威组件时读取组件，否则 `GetSlotCount` 从代理读，缺代理返回 0；客户端 `IsBuilder` 也依赖代理存在且 `guy == ThePlayer`。`_enabled` 是宿主 GUID 上的 net_bool。容器界面先核对玩家 `constructionbuilderuidata` 的活动容器，再读施工点材料计划和槽计数。 [宿主字段](../../../raw/current/scripts/components/constructionsite_replica.lua#L1-L8) [读取条件](../../../raw/current/scripts/components/constructionsite_replica.lua#L78-L99) [界面对象匹配](../../../raw/current/scripts/widgets/containerwidget.lua#L128-L135) [槽位消费](../../../raw/current/scripts/widgets/containerwidget.lua#L183-L185)

### 书写权限与界面

服务端 `BeginWriting` 只在当前无书写者时设 `writer`，字段回调定向发送权限代理；有本地主机 HUD 时服务端路径可直接开界面。远端挂到 replica 后排零延迟任务，确认代理仍存在、`doer == ThePlayer` 且有 HUD 才开。 [writer 回调](../../../raw/current/scripts/components/writeable.lua#L43-L45) [字段接线](../../../raw/current/scripts/components/writeable.lua#L85-L87) [服务端开界面](../../../raw/current/scripts/components/writeable.lua#L162-L173) [客户端接入](../../../raw/current/scripts/components/writeable_replica.lua#L49-L90)

`writeable_classified` 无文本 netvar。远端写入经 `RPC.SetWriteableText` 发给服务端，服务端检查实体和可选字符串后仍需宿主组件确认当前书写者及 UTF-8 长度才保存。结束时清空 writer，网络目标回到宿主；远端失去代理时 `DetachClassified` 取消开界面任务并关闭现有界面。 [代理构造](../../../raw/current/scripts/prefabs/writeable_classified.lua#L23-L44) [发送](../../../raw/current/scripts/components/writeable_replica.lua#L93-L101) [RPC](../../../raw/current/scripts/networkclientrpc.lua#L1066-L1075) [权威写入](../../../raw/current/scripts/components/writeable.lua#L184-L203) [结束](../../../raw/current/scripts/components/writeable.lua#L207-L228) [撤销界面](../../../raw/current/scripts/components/writeable_replica.lua#L63-L67) [取消与关闭](../../../raw/current/scripts/components/writeable_replica.lua#L104-L126)

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `attunable`／`attuner` | 来源组件拥有建链、撤销和读档；玩家组件消费注册事件和类型标签。 [[reference/components/attunable#关键接口]]、[[reference/components/attuner#关键接口]]。[来源维护](../../../raw/current/scripts/components/attunable.lua#L105-L134) [玩家关系表](../../../raw/current/scripts/components/attuner.lua#L67-L78) |
| `constructionsite`／`constructionbuilder` | 宿主管理材料，施工者打开临时容器后才进入施工，两者的实际业务状态由服务端持有。 [[reference/components/constructionsite#关键接口]]、[[reference/components/constructionbuilder#关键接口]]。[施工入口](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L69) [材料](../../../raw/current/scripts/components/constructionsite.lua#L131-L159) |
| `writeable` | 宿主组件处理文本、作者字段和存档，权限代理由 replica 管理。 [[reference/components/writeable#关键接口]]。[存读](../../../raw/current/scripts/components/writeable.lua#L91-L109) [权威写入](../../../raw/current/scripts/components/writeable.lua#L184-L203) |
| `EntityScript` 的 Replica 挂接 | 施工与书写可以直接绑定父实体已创建的内部 replica；否则暂存到父实体，构造 replica 时接回并替换清理回调。服务器移除宿主时 `EntityScript:Remove()` 调用 replica 的 `OnRemoveEntity`，由 replica 显式删除代理；客户端已挂接时，监听代理 `onremove` 来解绑。 [直接挂接](../../../raw/current/scripts/entityreplica.lua#L88-L94) [宿主移除](../../../raw/current/scripts/entityscript.lua#L1756-L1766) [施工接回及移除](../../../raw/current/scripts/components/constructionsite_replica.lua#L6-L13) [施工解绑](../../../raw/current/scripts/components/constructionsite_replica.lua#L33-L51) [书写接回](../../../raw/current/scripts/components/writeable_replica.lua#L9-L17) [书写解绑](../../../raw/current/scripts/components/writeable_replica.lua#L38-L66) |

## 常见陷阱与限制

- 施工客户端读到 0 时，可能是槽位为 0、索引超出固定范围或客户端没收到代理。判断施工许可和库存结算使用对应服务端组件。 [代理读取](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L5-L22) [replica 读取](../../../raw/current/scripts/components/constructionsite_replica.lua#L82-L95)
- 代理直接挂接和暂存后再接回具有不同清理路径。父实体缺失时回调只写日志；暂存期间移除代理则清父字段。宿主动态卸组件与删除宿主也有区别，`EntityScript:RemoveComponent` 调组件的 `OnRemoveFromEntity` 并取消 replica 标签，显式删除代理的路径在 `OnRemoveEntity`。 [施工回调](../../../raw/current/scripts/prefabs/constructionsite_classified.lua#L29-L41) [书写回调](../../../raw/current/scripts/prefabs/writeable_classified.lua#L5-L17) [卸组件](../../../raw/current/scripts/entityscript.lua#L670-L683) [取消 replica](../../../raw/current/scripts/entityreplica.lua#L62-L66) [宿主销毁](../../../raw/current/scripts/entityscript.lua#L1756-L1766)

## 验证记录

- 源码审阅 2026-11-29，Steam build `26797476`。核对三个内部注册、父实体和网络目标、客户端挂接与移除、服务端写入与代表性 UI 消费。三个注册的 `STRINGS.NAMES` 精确简中键无匹配，页面用职责描述。施工流程的具体各宿主、各书写布局和网络引擎复制细节未逐一核验。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
