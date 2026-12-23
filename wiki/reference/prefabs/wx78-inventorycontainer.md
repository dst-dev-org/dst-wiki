---
title: "扩展储存单元与坍缩储存单元（wx78_inventorycontainer）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "空间扩展电路生成的锁槽单格超堆容器。停用只关界面，卸下或槽位校验失败会掉出；达到堆数阈值时保留可翻找的坍缩残余。"
aliases: ["wx78_inventorycontainer", "扩展储存单元", "坍缩储存单元", "Expansive Storage Unit", "Collapsed Storage Unit", "WX-78 单槽超堆", "空间扩展电路的尾槽", "坍缩储存单元翻找"]
tags: [prefab, item, ui]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_inventorycontainer.lua", "prefablist.lua", "wx78_moduledefs.lua", "prefabs/wx78_backupbody.lua", "containers.lua", "components/container.lua", "components/pickable.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 扩展储存单元与坍缩储存单元（wx78_inventorycontainer）

## 快速判断

- **职责与适用**：[[reference/prefabs/wx78-modules#模块定义清单|空间扩展电路]]管理的库存尾槽容器。自身有真实单格 `container` 和 `inventoryitem`，普通拾取关闭。持有时叫「扩展储存单元」，不在库存时叫「坍缩储存单元」。[单格 UI](../../../raw/current/scripts/containers.lua#L2230-L2240)、[工厂与禁拾取](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L140-L206)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L355545-L355552)
- **优先入口**：电路接线、充能与换机壳看[安装尾槽与供电](#安装尾槽与供电)。掉出时按原堆上限计算还有多少堆，区别一次全部倒出与保留可翻找的残余，看[卸下与地面翻找](#卸下与地面翻找)。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 状态 |
| --- | --- | --- |
| `wx78_inventorycontainer` | `fn` 公共段创建动画、网络、库存物理与浮水，设置显示名函数及 `pickable_rummage_str`；`SetPristine` 后主模拟安装 `inspectable`、`inventoryitem`、单格 `container`、`pickable`、`preserver` 和作祟组件 | 单一注册。库存与地面名由客户端可见的 `inventoryitem:IsHeld()` 分流。未更改实体默认的 `persists = true`；库存或容器存档和落地动作有不同入口。[Prefab 返回](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L140-L206)、[加载清单](../../../raw/current/scripts/prefablist.lua#L1534)、[默认持久](../../../raw/current/scripts/entityscript.lua#L216-L224) |

## 安装尾槽与供电

- **电路生成**：`stacksize_addedtoownerfn` 先增加 `_stacksize_modules`，用库存总格数减去数量减一找尾槽，支持玩家 `inventory` 或备份底盘的 `container`。非加载时才尝试移动旧物并 `SpawnPrefab`；旧物已锁槽时停止安装，若那就是同类储存单元则先关电。若电量低于当前模块数，原槽物走掉出分支；否则移除原槽整堆，生成并装入该槽，再把旧物放进新容器。[模块接线](../../../raw/current/scripts/wx78_moduledefs.lua#L1320-L1361)、[电路名和模块数据](../../../raw/current/scripts/wx78_moduledefs.lua#L1407-L1419)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L355490-L355492)
- **供电与移除**：激活与停用分别更新 `_stacksize_active_modules` 并按其尾槽给对应单元开电或关电。关电强制关界面，容器和存货保留；移除模块才找对应尾槽，若未处于备份机壳转移，则解锁并掉出。[上电／断电](../../../raw/current/scripts/wx78_moduledefs.lua#L1363-L1405)、[关闭界面](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L69-L95)
- **载入与机壳交换**：`container` 保存存货并按记录恢复。单元 `OnLoad` 排一次 `updatelooper` 后置更新，先按所在尾槽与 `_stacksize_modules` 校验，合格再按 `_stacksize_active_modules` 恢复供电，失配时解锁并掉出，已在地面且无 owner 则直接保留。备份底盘交换先给取出的单元设 `_backupbody_transferring`，转移后清标记；移除模块遇到该标记跳过丢弃。[组件存读](../../../raw/current/scripts/components/container.lua#L979-L1005)、[校验](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L102-L132)、[取出与标记](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L371-L398)、[清标记](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L497-L506)

## 卸下与地面翻找

- **阈值**：掉出时重加 `no_container_store`，用可堆叠存货的 `ceil(数量 / (originalmaxsize or maxsize))` 求普通堆数。少于 15 堆走 `DropEverything` 并删除；达到门槛先最多抛出 6 堆。单格仍能多次拆，因为 `DropItemBySlot(..., true)` 在有超堆时每次只取一份原上限数量，剩货留在同格。容器中仍有货时才保留坍缩实体。[掉出分支](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L11-L41)、[阈值](../../../raw/current/scripts/tuning.lua#L8206-L8207)、[逐堆掉落](../../../raw/current/scripts/components/container.lua#L120-L141)、[上限循环](../../../raw/current/scripts/components/container.lua#L207-L218)、[拆堆](../../../raw/current/scripts/components/container.lua#L1019-L1046)
- **地面动作**：`pickable` 允许候选加入 `PICK`，`pickable_rummage_str` 将此动作显示为翻找。有 `inventory` 的翻找者走 `RemoveItem` 后尝试入库，其他情况走 `DropItemBySlot` 就地掉出。两路均按原普通堆上限取一堆，尾堆不足上限就取剩余。比如还剩 180 件、原上限为 20 时，每次最多取 20 件。空了生成金属坍塌 FX 并移除。仍有货时 `Pickable:Pick` 先关本次采集，按 `SetUp(nil, 0)` 排零时长再生任务恢复可翻找状态，季节乘数不会改变零时长。[地面回调](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L43-L67)、[取堆](../../../raw/current/scripts/components/container.lua#L1009-L1046)、[组件接线](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L163-L193)、[动作候选](../../../raw/current/scripts/componentactions.lua#L665-L669)、[显示与执行](../../../raw/current/scripts/actions.lua#L1924-L1943)、[设定](../../../raw/current/scripts/components/pickable.lua#L222-L228)、[再生](../../../raw/current/scripts/components/pickable.lua#L386-L396)、[采集后任务](../../../raw/current/scripts/components/pickable.lua#L551-L573)、[季节乘数](../../../raw/current/scripts/simutil.lua#L563-L565)

## 关联机制导航

| 类型／对象 | 直接接入 | 变体、端与证据 |
| --- | --- | --- |
| 组件：`container`、`inventoryitem` | 单格允许无限堆；入库存时去掉 `no_container_store` 并锁定当前槽 | 主模拟组件，客户端的容器布局有普通库存与备份机壳位置差异。[挂载](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L175-L193)、[入库](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L25-L28)、[布局与同型优先](../../../raw/current/scripts/containers.lua#L2212-L2291) |
| 组件：`preserver` | 容器的保鲜倍率回调向当前 owner 的 `preserver` 取该物品倍率 | 主模拟，仅有相应 owner 组件时返回其倍率。[回调](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L97-L100)、[挂载](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L195-L196) |
| 组件：`pickable`、`hauntable` | 通过 `PICK` 执行翻找；作祟走弹飞并掉首件 helper | 主模拟。[组装](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L191-L201) |

## 常见陷阱与限制

- **尾槽拥挤**：原槽已有锁槽物会提前结束生成；低电与关电是两个阶段。读档也会重验实际尾槽，单凭 `SpawnPrefab` 无法模拟电路安装。[生成守卫](../../../raw/current/scripts/wx78_moduledefs.lua#L1320-L1354)、[读档校验](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L102-L132)
- **15／6 按普通上限分堆**：例如 300 件原上限 20 的同型物按 15 堆计算，超堆分支先抛 6 堆共 120 件，余 180 件在残余单元里。这个例子假定容器可正常移除存货，没有额外的掉落过滤或锁槽干预。[阈值与掉出](../../../raw/current/scripts/prefabs/wx78_inventorycontainer.lua#L11-L41)、[摘出原上限](../../../raw/current/scripts/components/container.lua#L1019-L1045)

## 验证记录

- 源码审阅：核验注册、双显示名、尾槽生成、供电与备份底盘转移、组件存读、15／6 分堆和翻找接线。
- 未覆盖：备份机壳各 UI 列和全套转移异常、长期存档或落水翻找实测、其他模组的超堆限制。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
