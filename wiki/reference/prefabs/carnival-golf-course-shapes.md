---
title: "嘉年华迷你高尔夫球场墙与放置预览"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "对应六种球场墙及其预览，追踪自定义球场的建造门禁、墙段端点与占用判定，以及球体碰撞和遮挡。"
aliases: ["carnivalgame_golf_shape_curve1x1", "carnivalgame_golf_shape_curve1x1_placer", "carnivalgame_golf_shape_curve1x2", "carnivalgame_golf_shape_curve1x2_placer", "carnivalgame_golf_shape_curve2x1", "carnivalgame_golf_shape_curve2x1_placer", "carnivalgame_golf_shape_curve2x2", "carnivalgame_golf_shape_curve2x2_placer", "carnivalgame_golf_shape_diagonal1x1", "carnivalgame_golf_shape_diagonal1x1_placer", "carnivalgame_golf_shape_line1x1", "carnivalgame_golf_shape_line1x1_placer", "球场墙", "球道拼接", "高尔夫放置预览", "自定义球场落点"]
tags: [prefab, building, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_golf_shape.lua", "prefabs/carnivalgame_golf_meshdata.lua", "prefabs/carnivalgame_golfball.lua", "prefabs/carnivalgame_golfgame.lua", "prefabutil.lua", "prefabs/carnival_host.lua", "prefabs/forest.lua", "components/carnivalevent.lua", "components/builder.lua", "components/builder_replica.lua", "components/playercontroller.lua", "components/placer.lua", "components/map.lua", "recipe.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 嘉年华迷你高尔夫球场墙与放置预览

## 快速判断

- **职责与适用**：六种墙段用于迷你高尔夫球区内建造。墙段本体及配方共用简中“球场墙”，每种配自己的 `_placer`。[本体名字覆写](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L382-L386) [配方显示键](../../../raw/current/scripts/recipes.lua#L1386-L1391) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343190-L343192)
- **优先使用**：查造型、端点和动画分片看 `GOLF_SHAPES`，查可落点看 `GOLF_SHAPE_DATA` 和 `Map:CanDeployRecipeAtPoint`。改动墙形时分别检查这两份数据。[墙段表](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L97-L186) [落点表](../../../raw/current/scripts/recipes.lua#L1302-L1361) [地图检查](../../../raw/current/scripts/components/map.lua#L624-L642)
- **重要副作用**：可见分片可参与放置间距和球体遮挡，墙段另有独立三角网格负责物理。`curve2x2` 的锚点是空位，直墙的有效分片偏半格。[分片](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L300-L337) [墙体网格](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L214-L235) [空位与半格](../../../raw/current/scripts/recipes.lua#L1332-L1350)
- **修改边界**：`MakePlacer` 设置预览，建造走建造者缓冲和地图门禁，预置球道码走球场的 `SpawnGolfProp`。配置点各有消费入口。[预览](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L432-L435) [实际建造](../../../raw/current/scripts/components/builder.lua#L1113-L1122) [球道码生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L147-L182)

## 注册与构造

`GOLF_SHAPES` 的每个 `data.name` 由循环拼成 `carnivalgame_golf_shape_<name>`，交 `MakeGolfShape`，并用该完整名加 `_placer` 交 `MakePlacer`。表中落点偏移为配方检查使用的未旋转 XZ 坐标。[完整返回](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L431-L438) [预览按入参注册](../../../raw/current/scripts/prefabutil.lua#L57-L64) [偏移数据](../../../raw/current/scripts/recipes.lua#L1302-L1361)

| 本体 | 放置预览 | 预览动画及基础相机偏移 | 检查点偏移 |
|---|---|---|---|
| `carnivalgame_golf_shape_curve1x1` | `carnivalgame_golf_shape_curve1x1_placer` | `curve1x1`，`135°` | `(0,0)`。[曲墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L99-L109) |
| `carnivalgame_golf_shape_curve1x2` | `carnivalgame_golf_shape_curve1x2_placer` | `placercurve1x2`，`135°` | `(0,0)`、`(0,1)`。[曲墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L113-L124) |
| `carnivalgame_golf_shape_curve2x1` | `carnivalgame_golf_shape_curve2x1_placer` | `placercurve2x1`，`225°` | `(0,0)`、`(1,0)`。[曲墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L128-L139) |
| `carnivalgame_golf_shape_curve2x2` | `carnivalgame_golf_shape_curve2x2_placer` | `placercurve2x2`，`135°` | `(1,0)`、`(0,1)`、`(1,1)`。[曲墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L143-L155) |
| `carnivalgame_golf_shape_diagonal1x1` | `carnivalgame_golf_shape_diagonal1x1_placer` | `diagonal1x1`，`135°` | `(0,0)`。[斜墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L173-L183) |
| `carnivalgame_golf_shape_line1x1` | `carnivalgame_golf_shape_line1x1_placer` | `placerline1x1`，`135°` | `(0.5,0)`。[直墙数据](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L159-L169) |

- **墙段本体**：有网络的宿主按 `data.anims` 组装，把原点分片画在宿主，其余用本地子实体并转发点击和高亮。没有原点动画的 `curve2x2`、`line1x1` 的宿主带 `NOBLOCK`。每个可见分片的 `SetupAnim` 设 `golfshape`、`blocker`、部署半径 `0.5`，子分片再加 `childdeployblocker`。两端以各自的 `golf_shape_connector` 本地标记参与旋转和端点检测。[分片与标签](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L300-L337) [组装](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L349-L386) [连接点工厂](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L83-L94)
- **放置预览**：`MakePlacer` 生成不联网且 `persists=false` 的 `placer`，用贴地动画与八面朝向。此调用开启 `snaptogrid`，鼠标／手柄分支取整数格。控制器按相机朝向、基础偏移和可用的旋转偏移计算预览角度，再取最近的 `90°`。预览沿用同族 bank/build `carnivalgame_golf_shape`。[传参](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L432-L435) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L40) [鼠标对齐](../../../raw/current/scripts/components/placer.lua#L411-L418) [手柄对齐](../../../raw/current/scripts/components/placer.lua#L456-L461) [角度消费](../../../raw/current/scripts/components/placer.lua#L508-L515)

## 自定义球场与落点

1. **良羽鸦的出现和套装销售。** [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]] 是世界侧入口。地表 `carnivalevent` 的自然生成入口检查 `SPECIAL_EVENTS.CARNIVAL`。良羽鸦售出广场套装、收到首个广场建成事件或成功应召到广场时，会切到广场商品档。四款球场套装都用 `TECH.CARNIVAL_HOSTSHOP_THREE`，该商品档提供相应科技。[地表组件](../../../raw/current/scripts/prefabs/forest.lua#L696) [世界初始化](../../../raw/current/scripts/components/carnivalevent.lua#L114-L117) [良羽鸦生成门禁](../../../raw/current/scripts/components/carnivalevent.lua#L55-L74) [售出广场套装](../../../raw/current/scripts/prefabs/carnival_host.lua#L54-L60) [应召及首个广场](../../../raw/current/scripts/prefabs/carnival_host.lua#L74-L113) [事件接线](../../../raw/current/scripts/prefabs/carnival_host.lua#L200-L203) [广场商品科技](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L16) [科技值](../../../raw/current/scripts/tuning.lua#L1391-L1392) [套装配方](../../../raw/current/scripts/recipes.lua#L1230-L1233)

   **配方活动字段和球区工位。** 四款球场套装、六条球场墙配方、二十二条场内障碍配方的 `require_special_event` 都取缺省 `nil`，`GetValidRecipe` 跳过该字段的活动判定，仍检查模式与拆解配方条件。自定义球场提供 `TECH.CARNIVAL_GOLFPROPS_ONE`，球区内玩家走 `UsePrototyper`。激活比赛时球场移除 `prototyper` 标签，停用时若仍有组件便恢复标签。`Builder:EvaluateTechTrees` 用该标签验证指定工作台并筛选附近工作台。工作台对玩家停用时还会清空这档已缓冲配方。[配方字段](../../../raw/current/scripts/recipe.lua#L148) [有效性判定](../../../raw/current/scripts/recipe.lua#L212-L216) [场内配方](../../../raw/current/scripts/recipes.lua#L1386-L1413) [球区玩家](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L376-L384) [工位接线及清缓冲](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L415-L450) [工位科技值](../../../raw/current/scripts/tuning.lua#L1478-L1479) [比赛激活](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L282-L293) [比赛停用](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L334-L350) [建造者筛选](../../../raw/current/scripts/components/builder.lua#L234-L257)
2. **预览和建造各自调用落点检查。** `StartBuildPlacementMode` 按 `recipe.placer` 生成本地预览并设置 `placer.testfn`。`builder_replica:CanBuildAtPoint` 和主模拟 `Builder:MakeRecipeAtPoint` 都调用 `Map:CanDeployRecipeAtPoint`。主模拟还检查背包对本人开放、配方已缓冲，且 `always_allow_buffered_placer` 为真或已知配方。地图依次检查地面、配方 `testfn`、配方自己的间距回调。`IsGolfPropWithinGolfArea` 要求当前工作台确为 `carnivalgame_golfgame`，并以其 `IsInGolfArea` 检查所选锚点的世界坐标。[预览接线](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568) [Replica](../../../raw/current/scripts/components/builder_replica.lua#L420-L421) [主模拟](../../../raw/current/scripts/components/builder.lua#L1113-L1122) [地图](../../../raw/current/scripts/components/map.lua#L624-L642) [球区门禁](../../../raw/current/scripts/recipes.lua#L1237-L1243) [世界坐标转换](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L137-L144) [绑定](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L798)
3. **墙段另外核对两端和各占用点。** `IsGolfShapeAbleToBePlacedAtPoint_Generic` 用 `-rot` 归一后取最近 `90°`，旋转配方的端点与检查点。端点附近 `0.1` 范围内如遇其它墙端，读取其局部旋转与父墙旋转之和，角差落在 `[-179°,179°]` 就拒绝，空端可独立放置。随后逐检查点用 `min_spacing=0.5` 和场内自定义忽略列表调用 `IsDeployPointClear`。地面及球区门禁做在锚点，避让点各有独立间距检查。场内障碍使用同一球区门禁，间距只查锚点，见 [[reference/prefabs/carnival-golf-obstacles#球区配方与预览|障碍的场内配方与单点部署]]。[端点判定](../../../raw/current/scripts/recipes.lua#L1246-L1267) [旋转及逐点检查](../../../raw/current/scripts/recipes.lua#L1269-L1300) [障碍单点检查](../../../raw/current/scripts/recipes.lua#L1381-L1382) [配方](../../../raw/current/scripts/recipes.lua#L1386-L1391)
4. **成品加入球道。** 六个配方皆为空材料表，设置 `nounlock`、`no_deconstruction` 和 `always_allow_buffered_placer`。建造生成 `recipe.product`（默认配方名），赋实际位置与旋转，通知当前工作台 `buildstructure`。球场仅收 `TECH.CARNIVAL_GOLFPROPS_ONE` 的成品，登记到 `courseparts` 并设置反向引用，成品 `persists=false`。`SaveCourseData` 按 `math.floor(rot + 0.5)` 存成品的整数角度（度），读档时 `SpawnGolfProp` 直接写回记录的角度。预置球道和读档的生成还检查球场局部边界与实际 Prefab 是否能生成。[配方](../../../raw/current/scripts/recipes.lua#L1386-L1391) [产品默认](../../../raw/current/scripts/recipe.lua#L98) [生成](../../../raw/current/scripts/components/builder.lua#L723-L727) [建造事件](../../../raw/current/scripts/components/builder.lua#L817-L825) [登记](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L493-L497) [加入球道](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L99-L104) [角度编码](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L224-L235) [球场保存与读档](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L742-L761) [球道生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L147-L182)

## 关联机制导航

| 对象 | 接线与范围 |
|---|---|
| 球体物理 | 物理辅助实体按墙形从 `SHAPE_MESHES` 取三角网格，按最近 `90°` 旋转，在宿主世界坐标设 `BOAT_LIMITS` 组、`ITEMS` 和 `WORLD` 掩码。两端共用唤醒创建、休眠或移除时清理的回调。[数据入口](../../../raw/current/scripts/prefabs/carnivalgame_golf_meshdata.lua#L2-L3) [创建](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L214-L249) [清理](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L252-L268) [安装](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L390-L398) |
| 球的画面遮挡 | 墙形分片记录 `golfsortfn`，有排序偏移的分片在首次唤醒按父体旋转换算 `sortoffs`。球扫描 `golfshape` 来决定渲染偏移，见 [[reference/prefabs/carnival-golf-ball-and-blockers#关联机制导航|高尔夫球排序]]。[墙分片偏移](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L277-L289) [分片接线](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L318-L323) [球侧消费](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L204-L237) |
| `savedrotation`、`workable` 与拆除 | 主模拟装 `savedrotation` 和锤击 `workable`，一锤完成后生成木材表现的 `collapse_small`，移除墙段。`OnBuilt` 计算近似角后仍写回原有 `angle`，物理网格按最近 `90°` 构造。已挂球场的墙段按上文的球道数据路径存整数角。[组件](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L400-L407) [锤击](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L342-L346) [OnBuilt](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L271-L274) [物理网格角度](../../../raw/current/scripts/prefabs/carnivalgame_golf_shape.lua#L214-L235) |

## 验证记录

- 源码审阅：Steam buildid 26797476 的六组墙段和预览、球场科技与建造、端点和避让条件、物理辅助实体与排序接线。
- 未覆盖：预置球道码逐项内容、动画资源实物与引擎网格接缝。
- 游戏运行：未运行，未实测预览旋转、端点拼接、碰撞或读档。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-golf-index|嘉年华迷你高尔夫]]。
