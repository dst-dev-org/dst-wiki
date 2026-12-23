---
title: 开局场景的蜘蛛巢、背包、冰箱与王座镜头
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 沿布局的 scenario 查 plus 开局怎样重设蜘蛛巢，并判断背包填充、夏季冰箱和王座镜头的实际入口与触发条件。
aliases: [newgameplus, packloot_nightmare, packloot_winter_start_medium, icebox_summer, camera_maxwellthrone, 蜘蛛巢开局等级, 噩梦背包缺蓝图, 夏季冰箱陷阱, 王座镜头]
tags: [mechanism, worldgen, lifecycle, loot, event]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layouts/default_plus_start.lua
  - map/layouts.lua
  - scenarios/newgameplus.lua
  - scenarios/icebox_summer.lua
  - simutil.lua
  - map/static_layout.lua
  - map/graphnode.lua
  - map/object_layout.lua
  - mainfunctions.lua
  - entityscript.lua
  - components/scenariorunner.lua
  - gamelogic.lua
  - consolecommands.lua
  - map/levels/forest.lua
  - map/startlocations.lua
  - map/forest_map.lua
  - map/storygen.lua
  - prefabs/skeleton.lua
  - prefabs/spiderden.lua
  - components/growable.lua
  - components/health.lua
  - map/static_layouts/nightmare.lua
  - map/static_layouts/winter_start_medium.lua
  - prefabs/backpack.lua
  - components/container.lua
  - containers.lua
  - scenarios/chestfunctions.lua
  - scenarios/packloot_nightmare.lua
  - scenarios/packloot_winter_start_medium.lua
  - prefabs/blueprint.lua
  - recipes.lua
  - map/static_layouts/trap_summer.lua
  - map/traps.lua
  - prefabs/icebox.lua
  - components/workable.lua
  - componentutil.lua
  - components/seasons.lua
  - map/rooms/test.lua
  - map/tasks/maxwell.lua
  - map/rooms.lua
  - map/tasks.lua
  - map/static_layouts/maxwellhome.lua
  - scenarios/camera_maxwellthrone.lua
  - scheduler.lua
  - mathutil.lua
  - cameras/followcamera.lua
reliability: verified
validation: source-reviewed
status: active
---

# 开局场景的蜘蛛巢、背包、冰箱与王座镜头

## 快速判断

- **职责与适用**　查开局物件何时改世界、何时填容器。`plus` 起点的触发宿主是[骷髅](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L78-L86)，相邻[宝箱](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L65-L73)另挂 `chest_tools`。
- **优先使用**　排查「布了物件但没有效果」时，先查选中的布局和落地记录，再查 [[reference/components/scenariorunner|场景执行器]]。仅有[布局名](../../../../raw/current/scripts/map/layouts.lua#L399-L405)还不能证明某个预设会选它。
- **重要副作用**　`newgameplus` 扫当前实体集合，`icebox_summer` 命中后给世界发季节事件。二者影响范围都超出宿主。[遍历](../../../../raw/current/scripts/scenarios/newgameplus.lua#L4-L6) · [季节请求](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L21-L25)
- **修改边界**　物品和世界状态在持有相应组件的主模拟核对。镜头代码却依赖本地玩家引用，[旧接口](../../../../raw/current/scripts/simutil.lua#L26-L28)不能替服务器选出每个玩家。

## 关键流程

### 从布局到回调

1. 静态布局读取 `FG_OBJECTS`，剔除未激活对象、解析代理名，将属性按点号拆键。因此场景名放在 `properties.scenario`，和 `data.setepitaph` 一类宿主存档字段分层。[解析](../../../../raw/current/scripts/map/static_layout.lua#L75-L110)
2. 对节点的 `countstaticlayouts`，[ConvertGround](../../../../raw/current/scripts/map/graphnode.lua#L257-L269) 调 [Convert](../../../../raw/current/scripts/map/object_layout.lua#L509-L513)。静态项[保留 properties](../../../../raw/current/scripts/map/object_layout.lua#L5-L15)，[找到位置才交给回调](../../../../raw/current/scripts/map/object_layout.lua#L476-L484)。这条 [Node:AddEntity 路径](../../../../raw/current/scripts/map/graphnode.lua#L238-L244)还会跳过非陆地格，成功时将 [scenario 写在实体记录顶层](../../../../raw/current/scripts/map/graphnode.lua#L208-L228)。
3. [SpawnSaveRecord](../../../../raw/current/scripts/mainfunctions.lua#L464-L477) 需要先成功生成有效宿主。`saved.scenario` 使它增补执行器并直接选脚本；若只有 `saved.data.scenariorunner`，则先补组件，由持久数据恢复脚本名及 `hasrunonce`。[挂载顺序](../../../../raw/current/scripts/mainfunctions.lua#L494-L503) · [组件读档](../../../../raw/current/scripts/entityscript.lua#L2000-L2014) · [执行器存读](../../../../raw/current/scripts/components/scenariorunner.lua#L8-L23)
4. [PopulateWorld](../../../../raw/current/scripts/gamelogic.lua#L613-L635) 在实体和世界的 `LoadPostPass` 之后遍历 `Ents` 运行场景。首次有 `OnCreate` 就先执行并记位，再运行 `OnLoad`。缺 `OnLoad` 时自动摘组件，清场时先摘再调可选的 `OnDestroy`。[选脚本与 Run](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L53)

调试时，[c_doscenario](../../../../raw/current/scripts/consolecommands.lua#L333-L349) 会清掉选中实体原来的场景，清模块缓存，再新挂并立即运行。它能验证回调，却绕过布局抽选和原执行器的首跑标记。用测试世界里的空容器复核填充，避免给已有物品的容器重复加货。

### plus 起点怎样改蜘蛛巢

[地表预设 SURVIVAL_DEFAULT_PLUS](../../../../raw/current/scripts/map/levels/forest.lua#L671-L677) 以 [AddWorldGenLevel 注册](../../../../raw/current/scripts/map/levels/forest.lua#L716-L720)。选用 `start_location = "plus"` 时，[起点定义](../../../../raw/current/scripts/map/startlocations.lua#L101-L106) 指向 `DefaultPlusStart`。[地表参数](../../../../raw/current/scripts/map/forest_map.lua#L412-L418) 把它送入[起始节点](../../../../raw/current/scripts/map/storygen.lua#L654-L656)。[普通骷髅注册](../../../../raw/current/scripts/prefabs/skeleton.lua#L236)对应布局中的 `skeleton`。禁用玩家骷髅时，工厂会[隐藏并排入零延时移除](../../../../raw/current/scripts/prefabs/skeleton.lua#L166-L179)，排查时应看执行场景当时的实体集合，不能只看进场后可见的骷髅。

- [newgameplus.OnCreate](../../../../raw/current/scripts/scenarios/newgameplus.lua#L1-L14) 对当时 `Ents` 中每个带 `spiderden` 标签且有 `growable` 的实体单独掷一次，`math.random() < 0.25` 设 3，否则设 2。没有按距离、旧阶段或玩家筛选。原本三级也可能降级，之后新生的巢不在本次遍历中。
- [原版巢标签与主模拟分界](../../../../raw/current/scripts/prefabs/spiderden.lua#L713-L726)、[阶段表装配](../../../../raw/current/scripts/prefabs/spiderden.lua#L795-L799)满足此条件。[SetStage](../../../../raw/current/scripts/components/growable.lua#L207-L218) 先限制到阶段表上界，再调阶段函数。[二、三级](../../../../raw/current/scripts/prefabs/spiderden.lua#L568-L573)分别进入 [SetMedium 和 SetLarge](../../../../raw/current/scripts/prefabs/spiderden.lua#L194-L213)，会换掉落表。有 `childspawner` 时还会[更新容量和生命上限](../../../../raw/current/scripts/prefabs/spiderden.lua#L142-L160)，而 [SetMaxHealth](../../../../raw/current/scripts/components/health.lua#L504-L507) 同时写当前生命。重跑此脚本可能改变受损巢的血量。

## 典型接入

### 给背包填物品时，分清抽组与逐项掷点

[噩梦布局](../../../../raw/current/scripts/map/static_layouts/nightmare.lua#L444-L452)和[中等冬季布局](../../../../raw/current/scripts/map/static_layouts/winter_start_medium.lua#L301-L309)均把脚本挂在 `backpack`。`NightmareStart` 和 `WinterStartMedium` 在上面的布局表中有登记，本版 Lua 未检出其他按这两个名字选用的入口。以下说明显式使用时的行为。主模拟[背包装配容器](../../../../raw/current/scripts/prefabs/backpack.lua#L262-L278)，经 [WidgetSetup](../../../../raw/current/scripts/components/container.lua#L86-L91) 取[八格配置](../../../../raw/current/scripts/containers.lua#L15-L40)。

两个脚本都只导出 `OnCreate`。先建两张表，包括各组数量的随机值，再填基础表，最后随机选**一组**交给同一个 `AddChestItems`。每次调用以总格数裁剪过长列表，按 `ipairs` 读条目，每条掷一次 `chance`，命中才按 `count` 逐件生成，二者缺省均为 1。结尾检查整个容器，仍空就递归重试本次列表。[填充函数](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L14-L50)

| 场景 | 基础表 | 追加组及容易漏看的结果 |
|---|---|---|
| `packloot_nightmare` | `cutgrass`、`log` 各 3–30，加 `minerhat_blueprint`。[基础项](../../../../raw/current/scripts/scenarios/packloot_nightmare.lua#L3-L16) | 两组选一。第一组为 `gunpowder` 3–5 和 `firestaff`。第二组直接写 `item = "fishingrod_blueprint"`，没有数字下标，`ipairs` 读不到条目。基础填充正常返回时背包已非空，第二次调用也不会因此重抽。[组形状及调用](../../../../raw/current/scripts/scenarios/packloot_nightmare.lua#L19-L44) |
| `packloot_winter_start_medium` | `cutgrass` 20–25（0.33）、`log` 10–14（0.5）及 `heatrock`。[基础项](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L3-L18) | [组 1–2](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L21-L45)为 `flint` 4–10（0.66）加蓝图，或 `torch` 加 `twigs` 20–25（0.5）。[组 3–5](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L47-L84)为 `nightmarefuel` 3–5 加红宝石或蓝宝石，或 `livinglog` 3–5，三组各另有一张蓝图。[组 6–8](../../../../raw/current/scripts/scenarios/packloot_winter_start_medium.lua#L86-L135)为 `cutstone` 和 `boards` 各 4–8 加蓝图，或 `silk` 和 `beefalowool` 各 5–10 加蓝图，或两个 `count = 2` 的 `blueprint` 条目。 |

要修复第二组空抽，在自己的表中保证每组都是条目数组。`blueprint` 与配方指定蓝图有[不同注册路径](../../../../raw/current/scripts/prefabs/blueprint.lua#L237-L243)，指定项受[配方门禁](../../../../raw/current/scripts/prefabs/blueprint.lua#L62-L73)约束，可对照[矿工帽](../../../../raw/current/scripts/recipes.lua#L431)和[鱼竿](../../../../raw/current/scripts/recipes.lua#L641)。上表数量是生成请求。[GiveItem](../../../../raw/current/scripts/components/container.lua#L447-L451) 要过接收检查，失败时按[默认掉落分支](../../../../raw/current/scripts/components/container.lua#L557-L566)处理。若容器始终为空，填充函数自身没有重试上限。

### 夏季冰箱何时改变世界

[夏季陷阱布局](../../../../raw/current/scripts/map/static_layouts/trap_summer.lua#L81-L113)给宝箱配 `chest_summer`、给冰箱配 `icebox_summer`。`Hot Base` 在 [Badlands 表](../../../../raw/current/scripts/map/traps.lua#L27-L29)中已注释，不能把以下行为归给普通建造的 [[reference/prefabs/icebox|冰箱]]。

1. [OnCreate](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L28-L30) 首次填充冰箱时调用 `AddChestItems`，[候选表](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L2-L19)列出 `ice` 15（0.4）、`petals` 20（0.66）、`watermelon` 1（0.8）。[空箱会重试](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L49-L52)，所以这些是每轮的条目概率。首次填充后，[OnLoad](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L33-L35) 安装陷阱。读档时若冰箱仍挂有该场景，便重新安装。
2. [主模拟冰箱](../../../../raw/current/scripts/prefabs/icebox.lua#L72-L90) 有容器和锤击工作组件。[onopen](../../../../raw/current/scripts/components/container.lua#L656-L659) 带 `doer`，而 [worked](../../../../raw/current/scripts/components/workable.lua#L148-L165) 带 `worker`，在 `onwork` 和完工判断前发出。因此锤击可以先判陷阱，再由 [onhit](../../../../raw/current/scripts/prefabs/icebox.lua#L33-L37) 倒出物品并关门。
3. [监听器](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L54-L61) 取 `doer or worker`，以 [0.66 为基础值](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L65-L79)，正幸运降低阈值，负幸运提高阈值。无操作者直接按基础值比较。[幸运修正](../../../../raw/current/scripts/componentutil.lua#L2203-L2213) · [掷点](../../../../raw/current/scripts/componentutil.lua#L2237-L2250)。只有成功才[调用陷阱回调](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L93-L96)，正常返回后无论命中与否都清场，由 [OnDestroy](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L38-L40) 调用公共函数[移除两个监听](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L101-L107)。
4. [triggertrap](../../../../raw/current/scripts/scenarios/icebox_summer.lua#L21-L25) 播放远处的龙蝇音效，依次发 `ms_setseason("summer")` 和两次 `ms_advanceseason`。[主模拟监听](../../../../raw/current/scripts/components/seasons.lua#L466-L470) 把后者接到每日推进逻辑。[设季](../../../../raw/current/scripts/components/seasons.lua#L349-L364) 仅在季节不同才清零已过日数，随后[重算模式和剩余日数](../../../../raw/current/scripts/components/seasons.lua#L166-L215)。[每次推进](../../../../raw/current/scripts/components/seasons.lua#L267-L305) 在循环模式剩余超过一天时扣一天，否则换季。不能把两次事件读成跳过两个季节。

## 常见陷阱与限制

### 王座镜头需要有效的本地目标

[MaxwellHome](../../../../raw/current/scripts/map/layouts.lua#L616-L630) 在 [MaxHome 测试房间](../../../../raw/current/scripts/map/rooms/test.lua#L85-L90)中被引用，[同名任务](../../../../raw/current/scripts/map/tasks/maxwell.lua#L35-L43)选择此房间。二者有[房间加载](../../../../raw/current/scripts/map/rooms.lua#L40)和[任务加载](../../../../raw/current/scripts/map/tasks.lua#L127)入口。检索本版 Lua 未见任务集点名选取 `MaxHome`，也未找到[王座对象](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L649-L657) `maxwellthrone` 的同名 Prefab 注册。下述为脚本条件行为，不能据此认定存在可玩的冒险流程。

- [OnLoad](../../../../raw/current/scripts/scenarios/camera_maxwellthrone.lua#L53-L62) 只取一次 `GetPlayer()`，初始记忆距离 30、角度 45°。[平面距离平方](../../../../raw/current/scripts/entityscript.lua#L1433-L1436)直接访问目标 Transform，目标缺失时没有保护。
- 宿主[周期任务](../../../../raw/current/scripts/entityscript.lua#L1545-L1552)的请求周期为 0.05 秒，实际更新按模拟 tick 调度。[首次排程](../../../../raw/current/scripts/scheduler.lua#L280-L300)未指定初始延迟，沿用请求周期。[后续排程](../../../../raw/current/scripts/scheduler.lua#L184-L200)在回调后重新计算。两次计算都将[模拟时间](../../../../raw/current/scripts/mainfunctions.lua#L586-L600)加上周期，除以每 tick 时长，减去浮点误差修正值 0.0001 后向上取整，最早排到下一 tick。
- [阈值与更新](../../../../raw/current/scripts/scenarios/camera_maxwellthrone.lua#L3-L39)按平面距离 `d` 判断。`d < 45` 禁止控制，`35 ≤ d < 45` 用 `(d² − 35²) / 800` [线性插值](../../../../raw/current/scripts/mathutil.lua#L14-L15)，从最近的 360° 整倍角、距离 20、高度偏移 3 过渡到记忆角度、距离、偏移 1.5。`d < 35` 时只有目标朝向与整倍角不等才重设这三项。相机 setter 写[偏移与控制状态](../../../../raw/current/scripts/cameras/followcamera.lua#L169-L182)、[目标距离](../../../../raw/current/scripts/cameras/followcamera.lua#L203-L208)和[规范化的目标角](../../../../raw/current/scripts/cameras/followcamera.lua#L332-L338)。
- [离开范围](../../../../raw/current/scripts/scenarios/camera_maxwellthrone.lua#L42-L49)时，若不可控则先恢复记忆距离和角度，随后开启控制并更新记忆，没有显式恢复偏移。脚本也未导出 `OnDestroy` 取消任务。移植时需自行管理任务、目标失效和镜头归还。

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对布局落地、存读与首跑、蜘蛛巢、两套背包、冰箱触发、镜头分支及更新调度。对本版 scripts 下 Lua 检索场景名、布局路径与键、任务名，并核查动态选脚本和调试入口。
- 未覆盖　具体种子、引擎额外注册、外部注入、实际入包数量及多人镜头表现。
- 游戏运行　未运行游戏。

另见 [[reference/mechanisms/worldgen/events-objects|世界物件的随机损耗、点火与幽灵触发]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
