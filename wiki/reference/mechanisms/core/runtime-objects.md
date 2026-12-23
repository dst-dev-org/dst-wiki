---
title: 制作排序对象、物品代理与输入事件
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 追踪制作菜单如何迭代排序对象、客户端如何预览同一物品的不同件数，以及输入处理器如何分发和解除回调。
aliases: [MetaClass, EntityScriptProxy, EventProcessor, stackable_preview_context, traps.lua]
tags: [mechanism, ui, event, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - metaclass.lua
  - crafting_sorting.lua
  - widgets/redux/craftingmenu_widget.lua
  - util.lua
  - entityscriptproxy.lua
  - entityscript.lua
  - prefabs/inventory_classified.lua
  - prefabs/container_classified.lua
  - components/stackable_replica.lua
  - events.lua
  - input.lua
  - frontend.lua
  - traps.lua
  - map/object_layout.lua
  - components/scenariorunner.lua
reliability: verified
validation: source-reviewed
status: active
---

# 制作排序对象、物品代理与输入事件

## 快速判断

- **职责与适用**　排查界面读到什么，先区分有自定义迭代规则的排序对象、包装已有实体的代理，以及保存回调的事件处理器。[对象构造](../../../../raw/current/scripts/metaclass.lua#L128-L157) · [实体代理](../../../../raw/current/scripts/entityscriptproxy.lua#L81-L90) · [事件表](../../../../raw/current/scripts/events.lua#L13-L26)
- **优先使用**　查制作顺序跟 `metaipairs`，查某次键盘输入跟 `Input:OnRawKey`。[制作列表](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L221-L228) · [输入分发](../../../../raw/current/scripts/input.lua#L186-L192)
- **重要副作用**　给代理的缺失字段直接赋值会写回原对象。要保留预览专用值，沿用 `SetProxyProperty`。[写入转发](../../../../raw/current/scripts/entityscriptproxy.lua#L3-L8) · [局部写入](../../../../raw/current/scripts/entityscriptproxy.lua#L49-L53)
- **修改边界**　客户端预览与服务器确认分开。放一件到槽位时，Lua 先更新预览，再发送 RPC。[客户端绑定](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L1601-L1618) · [操作顺序](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L773-L778)

## 关键接口

### 排序对象怎样支持自定义遍历

`MetaClass(base, _ctor)` 接受单个构造函数，也可从基类表复制键值，并以 `_base` 保留类型链。调用类时创建 `newproxy(true)` 的 userdata，元表的 `_` 存实例字段，`c` 指向类。显式 `__index` 可以接管读取，默认表达式 `mt._[k] or c[k]` 会让实例值 `false` 也回退到类。没有自定义写入函数时，赋值落在 `mt._`。[建类与实例化](../../../../raw/current/scripts/metaclass.lua#L128-L171) · [读写分支](../../../../raw/current/scripts/metaclass.lua#L6-L27)

制作菜单载入 `crafting_sorting` 后用自己构造 `DefaultSort`。菜单调用 `metaipairs`，它选取元表上的 `__ipairs`，再由 MetaClass 转给实例或类的实现。默认排序在有当前过滤器时，先按数组顺序产出 `sorted`，再以 `pairs` 产出 `unsorted` 的键。没有当前过滤器时只遍历全局候选集 `self.unsorted`。迭代出来的配方仍要通过有效性、隐藏、筛选和工作站条件，调顺序不能保证显示。[菜单装配](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L20-L35) · [排序初始化](../../../../raw/current/scripts/crafting_sorting.lua#L1-L22) · [迭代入口](../../../../raw/current/scripts/util.lua#L1679-L1682) · [元方法转发](../../../../raw/current/scripts/metaclass.lua#L64-L70) · [实际产出](../../../../raw/current/scripts/crafting_sorting.lua#L74-L96) · [逐项筛选](../../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L221-L228)

### 输入回调如何解绑

`EventProcessor:AddEventHandler(event, fn)` 返回一个新的句柄，处理器把它作为事件子表的键。重复注册同一函数会产生不同句柄。保留希望撤销的那一次返回值并调用其 `Remove()`，它按事件名和句柄删键。`HandleEvent` 在原表上用 `pairs` 遍历，直接调用 `fn(...)`，不按返回值中止，也没有注册顺序保证。[句柄](../../../../raw/current/scripts/events.lua#L1-L8) · [登记与移除](../../../../raw/current/scripts/events.lua#L17-L33) · [分发](../../../../raw/current/scripts/events.lua#L38-L46)

`Input` 用不同处理器承接通用按键与单键回调。`OnInputKey(key, is_up)` 原样传第二参给形参名为 `down` 的 `OnRawKey`。后者先给通用回调传 `key, down`，再按第二参真值走 `onkeydown` 或 `onkeyup`，此处键码充当事件名，单键回调无额外参数。前端通过通用回调转给 `FrontEnd:OnRawKey`，禁用控制时该方法提前返回。不要仅据桥接层的形参名推断引擎布尔值含义。[处理器创建](../../../../raw/current/scripts/input.lua#L1-L17) · [注册](../../../../raw/current/scripts/input.lua#L119-L128) · [桥接](../../../../raw/current/scripts/input.lua#L764-L765) · [调用次序](../../../../raw/current/scripts/input.lua#L186-L192) · [前端接线](../../../../raw/current/scripts/frontend.lua#L221) · [前端处理](../../../../raw/current/scripts/frontend.lua#L1199-L1209)

## 典型接入

### 同一物品在手上和槽中显示不同件数

1. `entityscript` 加载代理定义。`ProxyClass` 按被包装的类缓存代理类。若再次包装同一代理类的实例，构造器取出底层对象。比较函数用 `rawequal` 比较解包结果，首个代理设置基类的 `__eq`，代理计数随关联 userdata 的回收回调递减，归零时清空它。[模块加载](../../../../raw/current/scripts/entityscript.lua#L2210) · [构造与回收](../../../../raw/current/scripts/entityscriptproxy.lua#L11-L55)
2. `inventory_classified` 把手上物品的上下文设为 `"activeitem"`，槽位物品用 classified 实例，容器也包装自己的物品。若原上下文存在且不同，并且有堆叠副本，包装函数会把当时读到的件数带到新上下文。[手持与入槽](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L610-L641) · [物品栏包装](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L57-L69) · [容器包装](../../../../raw/current/scripts/prefabs/container_classified.lua#L46-L58) · [容器槽位](../../../../raw/current/scripts/prefabs/container_classified.lua#L478-L480)
3. `components` 和 `replica` 的代理按实际组件对象缓存，返回的组件代理把 `inst` 指回物品代理。这样 `StackSize()` 能按 `self.inst.stackable_preview_context` 取预览，取不到才解码网络值。非主模拟设置预览时重设超时任务，超时会清空整张预览表。要查真实拆分与合并，见 [[reference/components/stackable|物品堆叠]]。[代理回指](../../../../raw/current/scripts/entityscriptproxy.lua#L62-L90) · [设置与清除](../../../../raw/current/scripts/components/stackable_replica.lua#L66-L95) · [件数读取](../../../../raw/current/scripts/components/stackable_replica.lua#L106-L107)

## 常见陷阱与限制

- **实体事件另有监听表。** `ListenForEvent` 在来源和监听者两侧登记。`PushEvent_Internal` 先复制回调，再传入来源实体和数据，另有状态图和 Brain 路径。不要套用输入事件的参数或遍历方式。[实体登记](../../../../raw/current/scripts/entityscript.lua#L1214-L1228) · [分发](../../../../raw/current/scripts/entityscript.lua#L1312-L1344)
- **找陷阱脚本时先辨路径。** 根目录 [traps.lua 唯一一行](../../../../raw/current/scripts/traps.lua#L1) 是指向 scenarios 目录的注释。检索本版 scripts 下全部 Lua 的 `traps` 模块名和路径字面量，未见直接加载这个根文件。世界布局查的是 `map/traps` 的 `Layouts`，[[reference/components/scenariorunner|场景执行器]] 则拼接 `scenarios/` 和脚本名加载。[布局选择](../../../../raw/current/scripts/map/object_layout.lua#L146-L163) · [场景加载](../../../../raw/current/scripts/components/scenariorunner.lua#L31)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的排序迭代、两类物品代理入口、堆叠预览、输入与实体回调及陷阱脚本路径。
- 未覆盖引擎输入映射、实际垃圾回收时机、动态构造的任意加载路径及 RPC 服务端结算。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
