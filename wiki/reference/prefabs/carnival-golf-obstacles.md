---
title: "嘉年华迷你高尔夫障碍与放置预览"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "对应边界栅栏、木板障碍、弹出路障、转盘、虫洞和弹板的本体及预览，说明球区建造、施力、吐球与复位条件。"
aliases: ["carnivalgame_golfprop_cutout1", "carnivalgame_golfprop_cutout1_placer", "carnivalgame_golfprop_cutout2", "carnivalgame_golfprop_cutout2_placer", "carnivalgame_golfprop_cutout3", "carnivalgame_golfprop_cutout3_placer", "carnivalgame_golfprop_cutout4", "carnivalgame_golfprop_cutout4_placer", "carnivalgame_golfprop_cutout5", "carnivalgame_golfprop_cutout5_placer", "carnivalgame_golfprop_cutout6", "carnivalgame_golfprop_cutout6_placer", "carnivalgame_golfprop_cutout7", "carnivalgame_golfprop_cutout7_placer", "carnivalgame_golfprop_cutout8", "carnivalgame_golfprop_cutout8_placer", "carnivalgame_golfprop_cutout9", "carnivalgame_golfprop_cutout9_placer", "carnivalgame_golfprop_cutout10", "carnivalgame_golfprop_cutout10_placer", "carnivalgame_golfprop_fence", "carnivalgame_golfprop_fence_placer", "carnivalgame_golfprop_wallcorner", "carnivalgame_golfprop_wallcorner_placer", "carnivalgame_golfprop_smallspinner_cw", "carnivalgame_golfprop_smallspinner_cw_placer", "carnivalgame_golfprop_smallspinner_ccw", "carnivalgame_golfprop_smallspinner_ccw_placer", "carnivalgame_golfprop_mediumspinner_cw", "carnivalgame_golfprop_mediumspinner_cw_placer", "carnivalgame_golfprop_mediumspinner_ccw", "carnivalgame_golfprop_mediumspinner_ccw_placer", "carnivalgame_golfprop_movingwall_blue", "carnivalgame_golfprop_movingwall_blue_placer", "carnivalgame_golfprop_movingwall_red", "carnivalgame_golfprop_movingwall_red_placer", "carnivalgame_golfprop_spring", "carnivalgame_golfprop_spring_placer", "carnivalgame_golfprop_spring_nofaced", "carnivalgame_golfprop_spring_nofaced_placer", "carnivalgame_golfprop_spring_nofaced_onetime", "carnivalgame_golfprop_spring_nofaced_onetime_placer", "carnivalgame_golfprop_spring_onetime", "carnivalgame_golfprop_spring_onetime_placer", "carnivalgame_golfprop_wormhole", "carnivalgame_golfprop_wormhole_placer", "carnivalgame_golfprop_wormhole_limited", "carnivalgame_golfprop_wormhole_limited_placer", "迷你高尔夫边界栅栏", "高尔夫障碍", "弹出路障", "高尔夫转盘", "迷你虫洞", "生病的迷你虫洞", "循环定向弹板", "循环弹板"]
tags: [prefab, building, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_golfprops.lua", "prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_golfball.lua", "prefabutil.lua", "standardcomponents.lua", "components/placer.lua", "components/inspectable.lua", "components/golfballspinner.lua", "components/golfable.lua", "components/mine.lua", "components/map.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 嘉年华迷你高尔夫障碍与放置预览

## 快速判断

- **职责与适用**：两种边界外观、十款固定障碍和十二种动态机关各成对注册本体与本地放置预览。球场沿周界直接生成栅栏与墙角本体，场内配方接入其余二十二款的预览。[注册循环](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1570-L1578) [边界外观](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L534-L590) [障碍配方](../../../raw/current/scripts/recipes.lua#L1392-L1413)
- **优先使用**：查可建造条件，从 [[reference/prefabs/carnival-golf-course-shapes#自定义球场与落点|自定义球场与落点]] 进入。机关差异按[转盘与弹出路障](#转盘与弹出路障)和[虫洞与弹板](#虫洞与弹板)定位。[单点部署检查](../../../raw/current/scripts/recipes.lua#L1381-L1413)
- **重要副作用**：场内机关由球场按激活、开赛、更新、结束和停用转发回调；转盘在激活时起转，弹出路障与弹板在开赛时才走各自逻辑。[球场转发](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L264-L269) [各阶段](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L282-L318) [机关回调字段](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L206-L212)
- **修改边界**：预览的动画、相机角度、吸附与子画面走 `MakePlacer`，实际碰撞及机关状态由本体工厂和主模拟负责。[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L40) [本体构造与主模拟分界](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L158-L218)

## 注册与构造

下表每个后缀在前面加 `carnivalgame_golfprop_` 得完整的本体名，再加 `_placer` 得对应预览名。`MakeGolfProp(data.name, data)` 与 `MakePlacer(data.name.."_placer", …)` 都在同一个返回循环。两者直接把传入的完整名交给 `Prefab`。该循环返回 `24` 个本体和 `24` 个预览；设置 `_kit` 的一行在注释内。[本体工厂返回](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L223) [注册循环](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1570-L1578) [预览工厂返回](../../../raw/current/scripts/prefabutil.lua#L57-L64)

| 本体后缀 | 类别与简中名称 | 区分依据 |
|---|---|---|
| `fence`、`wallcorner` | 边界外观，统一显示“迷你高尔夫边界栅栏” | `wallcorner` 用自己的 bank/build 并覆写显示键为 `fence`。两者八面朝向、主模拟有 `savedrotation`，`no_workable=true`。[定义](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L228-L259) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343115-L343117) |
| `cutout1` 至 `cutout10` | 固定障碍，按编号为胡萝卜、玫瑰、火腿棒、玉米、蘑菇、熊獾、独眼巨鹿、蜘蛛、龙蝇、触手，各带“障碍”后缀 | 循环固定 `1..10`，共用 `carnivalgame_golf_props`，按序号取颜色和上层图形，用 `0.5` 半径物理。[资源与颜色](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L340-L352) [编号与工厂参数](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L483-L505) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343060-L343107) |
| `smallspinner_cw`、`smallspinner_ccw`、`mediumspinner_cw`、`mediumspinner_ccw` | 贴地机关，顺时针／逆时针的小型／中型转盘 | 尺寸表和两套尾缀拼接名，共用 `carnivalgame_golf_spinplate`，半径由尺寸表给出。[尺寸与方向](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L286-L335) [中型简中](../../../raw/current/scripts/languages/chinese_s.po#L343120-L343127) [小型简中](../../../raw/current/scripts/languages/chinese_s.po#L343140-L343147) |
| `movingwall_red`、`movingwall_blue` | 可伸缩碰撞机关，红色／蓝色弹出路障 | 颜色决定 build 与初始计时，实际本体从 `flat` 开始。预览用 `idle`、八面朝向并吸附米格中心。[定义](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L985-L1039) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343130-L343137) |
| `wormhole`、`wormhole_limited` | 洞口机关，迷你虫洞／生病的迷你虫洞 | 两项表定义，后者换 build 并置 `islimited`。两种本体都从带 `golfhole` 标签的状态开始。[变体](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1220-L1239) [标签与事件](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1256-L1293) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343170-L343177) |
| `spring`、`spring_onetime`、`spring_nofaced`、`spring_nofaced_onetime` | 弹射机关，依次为循环定向弹板、定向弹板、循环弹板、弹板 | 四个尾缀确定 `onetime`、`nofaced`；`onetime` 换 build，`nofaced` 选独立动画方向。[变体表与资源](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1483-L1511) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343150-L343167) |

`MakeGolfProp` 共用网络实体、Transform、AnimState 和 SoundEmitter。定义可设 `deploy_smart_radius`、贴地动画或 `common_postinit`，主模拟再加 `inspectable` 和按定义启用的 `workable`，接 `onbuilt`、主循环回调与 `master_postinit`。可锤的款式一锤触发木材 `collapse_small` 并移除本体。配方名／显示名称、墙角的实体显示名覆写，以及各机关 `inspectable.nameoverride` 选检查台词是三个入口。[公共构造](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L143-L218) [锤击与放置表现](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L126-L139) [台词覆写](../../../raw/current/scripts/components/inspectable.lua#L1-L7)

## 球区配方与预览

- **场内建造**：二十二条配方统一用 `IsGolfPropWithinGolfArea` 与 `GenericGolfCanPlace`，通过球区锚点后按 `min_spacing` 检查一个点，忽略 `carnivalgame_part` 等标签。小转盘配方传 `2`，中转盘传 `5/3*2`，其余传 `1`（十款木板写作 `0.5*2`）。这些是传给地图的配方间距，实体还可通过 `deploy_smart_radius` 影响地图的最终距离计算。预览引用、客户端测试和主端建造的共同链见 [[reference/prefabs/carnival-golf-course-shapes#自定义球场与落点|自定义球场与落点]]。[忽略列表](../../../raw/current/scripts/recipes.lua#L1269-L1271) [单点规则和逐款配方](../../../raw/current/scripts/recipes.lua#L1381-L1413) [间距消费](../../../raw/current/scripts/components/map.lua#L244-L260)
- **边界外观**：`carnivalgame_golfprop_fence_placer` 和 `carnivalgame_golfprop_wallcorner_placer` 随工厂成对注册。此版原版 `scripts` 中精确检索两名未找到引用。场内配方表只接其余二十二种预览，球场 `CreateUnparentedVisuals` 的选名直接指向本体。两种本体放到周界后登记到独立 `visuals`，和 `courseparts` 的配方构造、存档及玩法回调分开。球场删除时逐个移除这些外观，读档有待初始化时重新生成。[两款定义](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L228-L259) [配对注册](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1572-L1578) [场内配方表](../../../raw/current/scripts/recipes.lua#L1392-L1413) [登记与清理](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L500-L524) [生成](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L534-L590) [读档](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L748-L761) [移除回调](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L881-L886)
- **预览子画面**：预览无网络与持久化，可用 `placer_postinit` 设置贴地朝向、创建贴花或动画分片。木板和路障的预览把子画面交 `placer:LinkEntity` 参与预览表现，虫洞预览链接贴花。弹板预览按 `nofaced` 改贴地定向，定向款传 `-90°` 相机偏移。路障预览 `snap_to_meters` 走 `floor()+0.5`，场内实际放置仍用配方单点检查。[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L59) [木板](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L426-L454) [路障](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L692-L719) [虫洞](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1241-L1254) [弹板](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1496-L1511) [米格吸附](../../../raw/current/scripts/components/placer.lua#L411-L418)

## 转盘与弹出路障

- **转盘**：球场激活时开启主端 `golfballspinner`，停止游玩或停用时关掉。小／中半径为 `1`／`5/3`，组件在半径内找 `golfable`，对 `y < 0.1` 的球更新水平速度。设球相对盘心的水平偏移为 `(dx, dz)`，水平距离为 `r`，`minr = min(0.1, radius)`。球偏离盘心时取单位切向 `(-dz/r, dx/r)`，公式中的 `dist = max(minr, r)`。球正好在盘心时取随机方向，向量长为 `minr`，此时 `dist = minr`。逆时针版反转向量。用该向量乘 `TWOPI * dist / period * dt` 得本次速度增量，`period` 默认 `2` 秒。写回物理速度后由 `OnExternalPhysics` 通知球。工厂通过 setter 把 `radialstrength` 设为 `5`。本版 `golfballspinner` 的字段读点是 `GetRadialStrength`，原版 Lua 中未见该 getter 的调用；调整这个字段对 `SpinGolfBalls` 的速度增量无效。[开停与变体](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L266-L335) [顺时针字段赋值](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L309-L311) [逆时针字段赋值](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L331-L334) [组件默认](../../../raw/current/scripts/components/golfballspinner.lua#L1-L9) [字段存取](../../../raw/current/scripts/components/golfballspinner.lua#L38-L43) [速度结算](../../../raw/current/scripts/components/golfballspinner.lua#L52-L86)
- **弹出路障**：主端场内机关从收起开始；红色在开赛时立刻切换，蓝色初始倒计时 `1` 秒，随后 `OnUpdateGame` 计时小于 `0` 才切换，并重设 `1` 秒。每次伸出前先搜索当地低于 `0.8`、水平两轴偏移绝对值皆小于 `0.5` 的 `golfable`，升高并推开，再启用碰撞。收起时若已休眠立即关闭碰撞，否则排 `4 * FRAMES` 的任务，重新伸出会取消旧任务。游戏结束或停用令其回到 `flat`，墙体物理是按 `ITEMS` 掩码配置的三角网格。[高度](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1) [伸缩与关物理](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L851-L918) [顶球与调度](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L922-L989) [网格与初始化](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1008-L1039)

## 虫洞与弹板

- **虫洞**：高尔夫球入洞时向虫洞送 `ms_golfballentered`。虫洞把 `2 + math.random()` 秒后的任务挂在球上，随机顺序查同球场 `courseparts`，选第一个同 prefab、仍带 `golfhole` 的其它洞。缺球场或合格出口时由入口吐出。生病款吐球会立即移除涉及洞口的 `golfhole` 标签，再分别延迟执行关闭；入口与出口相同只走出口延时。停止游玩或停用时，对已经 `closed` 的生病款恢复开口，休眠中立即开，醒着则延迟。吐球的位置、速度和球座清理由 [[reference/prefabs/carnival-golf-ball-and-blockers#入洞与回位|高尔夫球入洞与回位]] 说明。[球侧派发](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L45-L49) [闭合与开口](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1128-L1160) [选出口与结束回调](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1164-L1201) [接线](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1238-L1239) [事件监听](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1284-L1293)
- **弹板**：主端 `mine` 只搜索 `golfable`，半径 `0.5`、额外目标条件 `y <= 0.2`，并沿用 `mine` 的排除标签。构造后停用，开赛 `Reset()` 时才启测试。触发先停测试，再把目标高度提到至少 `0.65`，加水平速度并给出竖直速度。定向款按板朝向推出，`nofaced` 随机选择较小的水平分量。循环款监听 `pop` 动画结束以复位，一次款停在已触发状态直到球场结束或停用，两类此时都 `Reset()` 后 `Deactivate()`。[筛选与触发](../../../raw/current/scripts/components/mine.lua#L9-L29) [复位与停用](../../../raw/current/scripts/components/mine.lua#L139-L156) [触发调用顺序](../../../raw/current/scripts/components/mine.lua#L181-L210) [弹射与复位](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1397-L1468) [接线](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1505-L1507) [组件配置](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1545-L1559)

## 关联机制导航

| 对象 | 接线与范围 |
|---|---|
| 木板障碍与 `MakeGolfObstaclePhysics` | 本体圆球走 `SMALLOBSTACLES` 组，首次唤醒另创建非网络 `BOAT_LIMITS` 圆柱并在本体移除时清理。渲染端按编号创建分片，非专用主端休眠时移除对应分片。上层分片临时用 `updatelooper` 对齐建造动画。[物理辅助](../../../raw/current/scripts/standardcomponents.lua#L771-L813) [分片创建与休眠](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L415-L479) [工厂](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L483-L505) |
| 路障、虫洞和弹板的同步与辅助表现 | 本体各自用 `net_event` 提醒客户端，通过 `updatelooper` 的后更新回调刷新本地动画。这些可见部分用父子、高亮或贴花关系组装。路障播放 `flat` 时清理活动分片；虫洞与弹板在非专用端布置贴花，监听各自的同步事件。[路障拆件与同步](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L746-L828) [路障网络接线](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1020-L1028) [虫洞](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1256-L1281) [弹板](../../../raw/current/scripts/prefabs/carnivalgame_golfprops.lua#L1513-L1540) |
| `golfable` 与球场 | 球场只向登记到 `courseparts` 的对象调用配置好的回调，转盘、升起的路障和弹板由机关先改速度，再走 `OnExternalPhysics`。见 [[reference/prefabs/carnivalgame-golfgame#玩法主流程与计分|球场玩法主流程]]。[场内转发](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L264-L269) [外部物理入口](../../../raw/current/scripts/components/golfable.lua#L76-L79) |

## 验证记录

- 源码审阅：Steam buildid 26797476 的 24 个障碍本体及其预览、建造与边界外观分工、机关触发和复位，以及主要动画同步接线。
- 未覆盖：课程布局码具体用法、切场或断线发生在机关计时任务中间时的表现、动画资源实物。
- 游戏运行：未运行，未实测双色路障节拍、虫洞配对、弹板复位与多人同步。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-golf-index|嘉年华迷你高尔夫]]。
