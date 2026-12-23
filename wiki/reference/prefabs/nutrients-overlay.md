---
title: "农田湿度覆盖层与养分标记（nutrients_overlay、nutrients_overlay_visual）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "识别农田网络覆盖层和非联网的本地养分标记，核对按格生成、三养分等级、湿度动画、视野样式及读档或移除时的行为。"
aliases: ["nutrients_overlay", "nutrients_overlay_visual", "农田湿度覆盖层", "农田肥力显示", "土壤养分标记", "农田水分动画", "养分视野"]
tags: [prefab, fx, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/nutrients_overlay.lua, components/farming_manager.lua, components/nutrients_visual_manager.lua, prefabs/world.lua, components/map.lua, entityscript.lua, components/playervision.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 农田湿度覆盖层与养分标记（nutrients_overlay、nutrients_overlay_visual）

## 快速判断

- `nutrients_overlay` 是 `farming_manager` 为农田格创建的网络覆盖层。该实体用地面动画显示湿度百分比，并把三种养分各压成 3 位等级。游戏结算读取世界组件的格数据，修改养分或水分从 [[reference/components/farming-manager#关键接口]] 进入。[地块创建](../../../raw/current/scripts/components/farming_manager.lua#L144-L181)、[读写](../../../raw/current/scripts/components/farming_manager.lua#L368-L407)、[等级与湿度](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L39-L54)
- `nutrients_overlay_visual` 是非专服端创建的本地养分标记。覆盖层负责亮出相应等级符号，本地世界组件负责视野样式。地皮离开农田时，管理器移除覆盖层，父实体移除时清理登记的子对象。[子对象接线](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L57-L82)、[地皮移除](../../../raw/current/scripts/components/farming_manager.lua#L174-L179)、[子对象移除](../../../raw/current/scripts/entityscript.lua#L1787-L1792)

## 注册与构造

| 注册名 | 工厂与端分界 | 构造特点与证据 |
|---|---|---|
| `nutrients_overlay` | `fn` 添加 Network 及 `nutrientlevels` netvar；非专服生成 visual、监听 dirty；主模拟提供 `UpdateOverlay`／`UpdateMoisture` 并设 `persists = false` | `DECOR`／`NOCLICK`，`farm_soil_moisture` bank/build，地面朝向和世界背景层，`anim` 初始采样百分比为 0。[工厂](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L87-L111)、[主模拟分界](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L128-L139)、[注册](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L142-L143) |
| `nutrients_overlay_visual` | `visualfn` 创建非联网的 Transform／AnimState，向当前世界的 `nutrients_visual_manager` 应用样式并登记，`onremove` 注销，`persists = false` | `DECOR`／`NOCLICK`，`nutrients_overlay` bank/build，地面 `idle`，用 90° 的随机倍数旋转。资源表声明养分与湿度两个动画包。[资源](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L1-L8)、[工厂](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L57-L84)、[注册](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L142-L143) |

## 网络覆盖层

### 生成、更新与读档

- `Map:SetTile` 推世界事件 `onterraform`。管理器遇到 `WORLD_TILES.FARMING_SOIL`，在该格缺覆盖层时创建，放到格中心，立即 `UpdateOverlay(GetTileNutrients(x, y))` 后记入覆盖层网格。之后 `SetTileNutrients` 写精确格值并同步已有覆盖层。离开农田时清理原地皮记录、水分与覆盖层，该分支保留养分格值。[地图事件](../../../raw/current/scripts/components/map.lua#L3-L8)、[事件接线](../../../raw/current/scripts/components/farming_manager.lua#L612)、[地格生命周期](../../../raw/current/scripts/components/farming_manager.lua#L144-L180)、[养分写入](../../../raw/current/scripts/components/farming_manager.lua#L384-L397)
- 湿度动画由覆盖层自己的 `AnimState:SetPercent("anim", percent)` 更新。`SetSoilMoisture` 夹取输入后和上一格值比较，格值变化才写水分、通知已有覆盖层，传给动画的是原输入 `soil_moisture / MAX_SOIL_MOISTURE`。客户端养分符号的 dirty 回调独立于这条路径。[湿度数据与动画分派](../../../raw/current/scripts/components/farming_manager.lua#L96-L107)、[动画调用](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L53-L55)、[养分 dirty](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L17-L36)
- 管理器保存两类数据网格。版本 2 读档先恢复网格后扫描现有的农田格，用 `isloading` 重建覆盖层。版本 1 路径遍历旧 `tile_data` 记录，恢复其中的格数据和农田覆盖层。`isloading` 跳过初始养分随机取值，但新覆盖层仍立即从当前格读取养分。[保存与旧版恢复](../../../raw/current/scripts/components/farming_manager.lua#L482-L527)、[版本 2 恢复](../../../raw/current/scripts/components/farming_manager.lua#L530-L554)、[加载分支](../../../raw/current/scripts/components/farming_manager.lua#L153-L172)

### 养分字段与符号

`UpdateOverlay` 为每种养分从高往低匹配 `100／50／25／1／0`，反向迭代器返回的等级依次为 `4／3／2／1／0`。结果从 `net_ushortint` 的低位起每项占 3 位。`OnNutrientLevelsDirty` 解包，从 `_low` 到 `_full` 按 `符号序号 ≤ 等级` 决定显隐。等级 0 的四枚符号全隐，等级 1 只显示 `_low`，等级 4 显示四枚。具体覆盖像素由资源决定。[反向迭代](../../../raw/current/scripts/util.lua#L212-L220)、[等级编码](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L39-L50)、[网络字段](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L106-L110)、[消费规则](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L10-L36)

## 本地养分标记

- 非专服在覆盖层构造时用 `SpawnChild` 创建标记，监听 `nutrientlevelsdirty` 并主动走一次符号刷新。有画面的主模拟额外监听 `entitysleep`／`entitywake`，休眠移除并清 `inst.visual`，醒来缺标记时再创建并重放当前符号。远端客户端没有这组主模拟休眠监听，专服跳过本地标记、符号 dirty 监听与这组休眠逻辑。[端与休眠分支](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L106-L128)
- `SpawnChild` 既通过引擎 `SetParent` 绑父子，也登记到 Lua `children`。删除父覆盖层时 `EntityScript:Remove` 清理这些子对象，删除标记触发自身的 `onremove` 以注销样式登记。[生成与登记](../../../raw/current/scripts/entityscript.lua#L896-L934)、[移除事件](../../../raw/current/scripts/entityscript.lua#L1738-L1754)、[父实体清子对象](../../../raw/current/scripts/entityscript.lua#L1787-L1792)、[标记注销](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L73-L82)

## 关联机制导航

| 类型／对象 | 用途与条件 | Wiki／源码入口及证据 |
|---|---|---|
| 世界组件：`farming_manager` | 主模拟按格保存养分水分，生成、更新和移除网络覆盖层。`CycleNutrientsAtPoint` 另用覆盖层网格判定地块是否参与作物养分结算 | [[reference/components/farming-manager#关键接口]]、[世界挂载](../../../raw/current/scripts/prefabs/world.lua#L568-L583)、[结算门禁](../../../raw/current/scripts/components/farming_manager.lua#L400-L407) |
| 世界组件：`nutrients_visual_manager` | 非专服挂载；接本地 `nutrientsvision`，给已登记标记修改乘色、加色和图层。切换样式走玩家装备或强制视野入口 | [[reference/components/nutrients-visual-manager#数据视野与生命周期分工]]、[世界挂载](../../../raw/current/scripts/prefabs/world.lua#L555-L561)、[组件消费](../../../raw/current/scripts/components/nutrients_visual_manager.lua#L30-L62)、[装备事件](../../../raw/current/scripts/components/playervision.lua#L56-L61)、[强制视野](../../../raw/current/scripts/components/playervision.lua#L297-L303) |

## 常见陷阱与限制

- 动画百分比不能用来反读精确格值。比如读档时格中已经有水分，若本次计算出的夹取值等于旧格值，`SetSoilMoisture` 直接跳过动画更新；重建出的覆盖层初始仍设置为百分比 0，后续更新须实际触发湿度变化分支。引擎对超出 0～1 的动画参数如何呈现留待验证。[读档顺序](../../../raw/current/scripts/components/farming_manager.lua#L530-L542)、[相等判断](../../../raw/current/scripts/components/farming_manager.lua#L96-L107)、[初始动画](../../../raw/current/scripts/prefabs/nutrients_overlay.lua#L94-L98)

## 验证记录

- 源码审阅：2026-11-28，Steam build 26797476。核验两注册、管理器读写与两版读档入口、端分工、等级符号消费、休眠与删除清理。
- 未覆盖：动画资源中的叠绘效果、引擎对动画百分比的处理及多人网络实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮（暂行索引）]]。
