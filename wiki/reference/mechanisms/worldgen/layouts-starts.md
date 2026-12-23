---
title: 静态布局采样、开局与谜题
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 从 Tiled 地皮和对象属性追到生成记录，区分 plus 开局、测试谜题与仅登记的起点。
aliases: ["Tiled","BG_TILES","FG_OBJECTS","DefaultPlusStart","MaxPuzzle2","开局宝箱","BargainStart","PreSummerStart","NightmareStart","nightmare_start_easy","PermaWinterNight","BlueMushyStart","RuinsStart2","MaxPuzzle3","ResurrectionStoneWinter","ResurrectionStoneLit"]
tags: [mechanism, worldgen, data]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layouts/default_plus_start.lua
  - map/layouts.lua
  - map/static_layouts/bargain_start.lua
  - map/static_layouts/presummer_start.lua
  - map/static_layouts/nightmare.lua
  - map/static_layouts/nightmare_start_easy.lua
  - map/static_layouts/nightmare_begin_blocker.lua
  - map/static_layouts/blue_mushy_entrance.lua
  - map/static_layouts/ruins_start2.lua
  - map/static_layouts/MAX_puzzle2.lua
  - map/static_layouts/MAX_puzzle3.lua
  - map/static_layouts/resurrectionstone_winter.lua
  - map/static_layouts/resurrectionstonelit.lua
  - map/object_layout.lua
  - map/storygen.lua
  - map/static_layout.lua
  - map/graphnode.lua
  - mainfunctions.lua
  - components/scenariorunner.lua
  - gamelogic.lua
  - map/maze_layouts.lua
  - map/ocean_retrofit_island.lua
  - map/levels/forest.lua
  - map/startlocations.lua
  - map/forest_map.lua
  - scenarios/chest_tools.lua
  - scenarios/chest_crafting.lua
  - scenarios/chest_food.lua
  - scenarios/newgameplus.lua
  - scenarios/chest_presummer.lua
  - scenarios/packloot_nightmare.lua
  - map/rooms.lua
  - map/tasks.lua
  - map/tasks/maxwell.lua
  - map/rooms/test.lua
  - map/tasksets/forest.lua
reliability: verified
validation: source-reviewed
status: active
---

# 静态布局采样、开局与谜题

## 快速判断

- **职责与适用**　开局布景要同时核对起点配置、布局键和对象属性。示例是地表 `plus` 的三只宝箱和一具骷髅。[起点](../../../../raw/current/scripts/map/startlocations.lua#L101-L105) [四处绑定](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L65-L112)
- **优先使用**　查“为什么没生成”先找键的消费者，再回到 [按名称取布局](../../../../raw/current/scripts/map/object_layout.lua#L142-L178)。注册起点见 [[reference/api/worldgen/add-start-location|AddStartLocation]]。
- **重要副作用**　指定起点布局会重建起点节点的 `countstaticlayouts`，清除已有 `countprefabs.spawnpoint`。[起点写入](../../../../raw/current/scripts/map/storygen.lua#L653-L659)
- **修改边界**　下表区分生成入口、任务定义与仅登记的样本。即使宿主已经选定，节点预留空间失败仍会跳过对象。[预留](../../../../raw/current/scripts/map/object_layout.lua#L412-L417) [回调与失败日志](../../../../raw/current/scripts/map/object_layout.lua#L476-L484)

## 关键流程

### 从网格到生成记录

1. `StaticLayout.Get` 对模块路径调用 `require`，把类型、缩放、源路径、地皮和对象写进传入的附加配置表或新表。`BG_TILES` 的采样步长为 `ceil(64/tilewidth)`。从第一个完整行组末行的首列开始，横纵均按步长取值。例如本页宽度单位为 16 像素，16×16 采第 4、8、12、16 行与第 1、5、9、13 列，得到 4×4。64 像素网格逐格读。[载入与采样](../../../../raw/current/scripts/map/static_layout.lua#L40-L73) [导出](../../../../raw/current/scripts/map/static_layout.lua#L124-L125)
2. 表中“网格”是文件宽×高，“采样地皮编号”是上述采样值的去重集合。正数按 [GROUND_TYPES](../../../../raw/current/scripts/map/static_layout.lua#L27-L37) 映射，如 2 为 `ROAD`、6 为 `GRASS`、9 为 `WOODFLOOR`。有指定位置时 0 跳过 `SetTile`，无位置时以 0 进入预留用的数组。[地皮处理](../../../../raw/current/scripts/map/object_layout.lua#L370-L400)
3. 名含 `FG_OBJECTS` 的对象组都参与。按 `obj.type` 过滤停用项、解析代理，以矩形中心除以 64 后减去布局半宽、半高，宽高也除以 64。`properties` 中点分键形成嵌套表，布尔字符串与数字可转换。下表列原始类型，不保证它是最终实体名。[转换](../../../../raw/current/scripts/map/static_layout.lua#L75-L115)
4. 节点分别遍历 `countstaticlayouts` 和额外静态布局。计数函数收到场地面积、键与同轮共享表；每次 `Convert` 重新取定义副本。`areas` 按每个标记求内容，函数收到宽×高和标记数据，展开后移除区域键。`defs` 对布局中某个键整组替换。[节点](../../../../raw/current/scripts/map/graphnode.lua#L247-L275) [入口](../../../../raw/current/scripts/map/object_layout.lua#L509-L520) [区域与替换](../../../../raw/current/scripts/map/object_layout.lua#L187-L255)
5. 节点的 `AddEntity` 会跳过非陆地落点。成功时 `data` 和 `scenario` 分别进入记录，后者要放在对象属性顶层。`SpawnSaveRecord` 给有效实例接上组件，`SetScript` 加载 `scenarios/<名>`，世界完成后处理再调用 `Run`。[落点](../../../../raw/current/scripts/map/graphnode.lua#L238-L244) [记录](../../../../raw/current/scripts/map/graphnode.lua#L208-L228) [挂载](../../../../raw/current/scripts/mainfunctions.lua#L494-L500) [脚本](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L37) [后处理](../../../../raw/current/scripts/gamelogic.lua#L625-L634) 组件生命周期见 [[reference/components/scenariorunner|场景脚本执行器]]。

### 判读引用

“仅登记”表示在本版 `scripts` 的 Lua 中按文件名、注册键及同族前缀检索，核对了房间、任务、任务集、预设、标签、随机池及补图入口，未见原版继续选用该键。“未见挂载”表示未定位到文件加载处。检索涵盖点号和斜杠混排的模块名；迷宫按子目录拼路径，另有按后缀拼布局键的补图。范围不含引擎内部或模组。[混合写法](../../../../raw/current/scripts/map/layouts.lua#L906) [迷宫](../../../../raw/current/scripts/map/maze_layouts.lua#L54-L58) [另一路径](../../../../raw/current/scripts/map/maze_layouts.lua#L134-L137) [补图拼名](../../../../raw/current/scripts/map/ocean_retrofit_island.lua#L555-L559)

## 典型接入

### 追查开局物资

`SURVIVAL_DEFAULT_PLUS` 的世界生成预设选 `plus`，由 `start_setpeice` 取 `DefaultPlusStart`。普通 `default` 则取 `DefaultStart`。要调整物资先定位正确对象上的脚本名，修改房间散布表不会改掉这四处绑定。[预设](../../../../raw/current/scripts/map/levels/forest.lua#L671-L677) [登记](../../../../raw/current/scripts/map/levels/forest.lua#L716-L720) [起点对照](../../../../raw/current/scripts/map/startlocations.lua#L94-L105) [读取](../../../../raw/current/scripts/map/forest_map.lua#L412-L418)

下列两表只有明确写出的对象带 `scenario`。

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [default_plus_start](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L5-L8) | 16×16 · [0、6](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L37-L53) | [DefaultPlusStart](../../../../raw/current/scripts/map/layouts.lua#L399) | `plus`。`treasurechest` 依次绑定 `chest_tools`、`chest_crafting`、`chest_food`，`skeleton` 绑定 `newgameplus`。另有 `multiplayer_portal`、`spawnpoint_master`。 [对象](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L65-L112) [另见](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L117-L128) |
| [bargain_start](../../../../raw/current/scripts/map/static_layouts/bargain_start.lua#L5-L8) | 32×32 · [0、2、6](../../../../raw/current/scripts/map/static_layouts/bargain_start.lua#L37-L69) | [BargainStart](../../../../raw/current/scripts/map/layouts.lua#L401) | 仅登记。`tent`、`firepit`、`spawnpoint` 与 `diviningrodstart`。 [对象](../../../../raw/current/scripts/map/static_layouts/bargain_start.lua#L81-L103) [另见](../../../../raw/current/scripts/map/static_layouts/bargain_start.lua#L785) |
| [presummer_start](../../../../raw/current/scripts/map/static_layouts/presummer_start.lua#L5-L8) | 32×32 · [0、7、8](../../../../raw/current/scripts/map/static_layouts/presummer_start.lua#L37-L69) | [PreSummerStart](../../../../raw/current/scripts/map/layouts.lua#L406) | 仅登记。`marsh_tree`、`spawnpoint`、`campfire`，`treasurechest` 绑定 `chest_presummer`。 [对象](../../../../raw/current/scripts/map/static_layouts/presummer_start.lua#L81-L92) [另见](../../../../raw/current/scripts/map/static_layouts/presummer_start.lua#L263-L289) |
| [nightmare](../../../../raw/current/scripts/map/static_layouts/nightmare.lua#L5-L8) | 32×32 · [0、6、7](../../../../raw/current/scripts/map/static_layouts/nightmare.lua#L37-L69) | [NightmareStart](../../../../raw/current/scripts/map/layouts.lua#L400) | 仅登记。`campfire`、`spawnpoint`，`backpack` 绑定 `packloot_nightmare`。 [对象](../../../../raw/current/scripts/map/static_layouts/nightmare.lua#L81-L136) [另见](../../../../raw/current/scripts/map/static_layouts/nightmare.lua#L444-L457) |
| [nightmare_start_easy](../../../../raw/current/scripts/map/static_layouts/nightmare_start_easy.lua#L5-L8) | 32×32 · [0、6、7](../../../../raw/current/scripts/map/static_layouts/nightmare_start_easy.lua#L37-L69) | 未见挂载 | `campfire`、`spawnpoint`、`torch`、`diviningrodstart`。 [对象](../../../../raw/current/scripts/map/static_layouts/nightmare_start_easy.lua#L81-L147) [另见](../../../../raw/current/scripts/map/static_layouts/nightmare_start_easy.lua#L268-L279) |
| [nightmare_begin_blocker](../../../../raw/current/scripts/map/static_layouts/nightmare_begin_blocker.lua#L5-L8) | 32×32 · [0、6、7](../../../../raw/current/scripts/map/static_layouts/nightmare_begin_blocker.lua#L37-L69) | [PermaWinterNight](../../../../raw/current/scripts/map/layouts.lua#L633) | 仅登记。`firepit`、`rabbithole`、`torch`、`skeleton`，注册时设置居中。[配置](../../../../raw/current/scripts/map/layouts.lua#L633-L636) [对象](../../../../raw/current/scripts/map/static_layouts/nightmare_begin_blocker.lua#L81-L114) [另见](../../../../raw/current/scripts/map/static_layouts/nightmare_begin_blocker.lua#L257-L312) |
| [blue_mushy_entrance](../../../../raw/current/scripts/map/static_layouts/blue_mushy_entrance.lua#L5-L8) | 16×16 · [13](../../../../raw/current/scripts/map/static_layouts/blue_mushy_entrance.lua#L37-L53) | [BlueMushyStart](../../../../raw/current/scripts/map/layouts.lua#L906) | 仅登记。`spawnpoint`、`cave_exit`、`skeleton` 与 `cavelight`。 [对象](../../../../raw/current/scripts/map/static_layouts/blue_mushy_entrance.lua#L65-L98) |
| [ruins_start2](../../../../raw/current/scripts/map/static_layouts/ruins_start2.lua#L5-L8) | 16×16 · [12、22](../../../../raw/current/scripts/map/static_layouts/ruins_start2.lua#L37-L53) | [RuinsStart2](../../../../raw/current/scripts/map/layouts.lua#L397) | 仅登记。`spawnpoint`、`cave_exit`、`skeleton`。洞穴起点 `caves` 取的是 `CaveStart`。[对照](../../../../raw/current/scripts/map/startlocations.lua#L115-L119) [对象](../../../../raw/current/scripts/map/static_layouts/ruins_start2.lua#L65-L87) |

可直接按脚本名复核 [工具](../../../../raw/current/scripts/scenarios/chest_tools.lua#L41)、[制作](../../../../raw/current/scripts/scenarios/chest_crafting.lua#L47)、[食物](../../../../raw/current/scripts/scenarios/chest_food.lua#L46)、[骷髅](../../../../raw/current/scripts/scenarios/newgameplus.lua#L14)、[夏前宝箱](../../../../raw/current/scripts/scenarios/chest_presummer.lua#L24)、[背包](../../../../raw/current/scripts/scenarios/packloot_nightmare.lua#L44) 的 `OnCreate` 导出。脚本存在本身不能证明起点会被选中。

### 判断谜题和复活点变体是否参与选图

`MaxPuzzle2/3` 的测试房间和任务模块都有加载入口。两项任务各请求一个同名房间，房间再请求一个同名布局。在原版任务集、预设中未见选入这两个任务；默认地表任务集的复活点请求则明确指向普通 `ResurrectionStone`。[加载房间](../../../../raw/current/scripts/map/rooms.lua#L40) [任务模块](../../../../raw/current/scripts/map/tasks.lua#L127) [任务二](../../../../raw/current/scripts/map/tasks/maxwell.lua#L12-L17) [任务三](../../../../raw/current/scripts/map/tasks/maxwell.lua#L23-L28) [房间二](../../../../raw/current/scripts/map/rooms/test.lua#L24-L29) [房间三](../../../../raw/current/scripts/map/rooms/test.lua#L41-L46) [默认复活点](../../../../raw/current/scripts/map/tasksets/forest.lua#L50-L51)

| 布局文件 | 网格 · 采样地皮编号 | 注册键 | 核心对象、属性与选用条件 |
|---|---|---|---|
| [MAX_puzzle2](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle2.lua#L5-L8) | 40×40 · [2、3、9](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle2.lua#L38-L78) | [MaxPuzzle2](../../../../raw/current/scripts/map/layouts.lua#L709) | 测试任务。`rock2`、`rock1` 配 `wall_stone` 和 `wall_wood`，木墙标记 7 个。 [对象](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle2.lua#L90-L101) [木墙](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle2.lua#L189-L970) [rock1](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle2.lua#L926) |
| [MAX_puzzle3](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle3.lua#L5-L8) | 40×40 · [2、3、9](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle3.lua#L38-L78) | [MaxPuzzle3](../../../../raw/current/scripts/map/layouts.lua#L710) | 测试任务。同类岩石与围墙，木墙标记 3 个。 [对象](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle3.lua#L90-L101) [另见](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle3.lua#L145-L871) [后段](../../../../raw/current/scripts/map/static_layouts/MAX_puzzle3.lua#L926) |
| [resurrectionstone_winter](../../../../raw/current/scripts/map/static_layouts/resurrectionstone_winter.lua#L5-L8) | 8×8 · [9](../../../../raw/current/scripts/map/static_layouts/resurrectionstone_winter.lua#L37-L45) | [ResurrectionStoneWinter](../../../../raw/current/scripts/map/layouts.lua#L266) | 仅登记。`resurrectionstone`、`pighead` 与 `resource_area`，后者从草枝或草木两组资源中抽一组。[区域](../../../../raw/current/scripts/map/layouts.lua#L266-L271) [对象](../../../../raw/current/scripts/map/static_layouts/resurrectionstone_winter.lua#L57-L68) [另见](../../../../raw/current/scripts/map/static_layouts/resurrectionstone_winter.lua#L112) |
| [resurrectionstonelit](../../../../raw/current/scripts/map/static_layouts/resurrectionstonelit.lua#L5-L8) | 8×8 · [9](../../../../raw/current/scripts/map/static_layouts/resurrectionstonelit.lua#L37-L45) | [ResurrectionStoneLit](../../../../raw/current/scripts/map/layouts.lua#L265) | 仅登记。`resurrectionstone`、`pighead` 与 `maxwelllight_area`，此键未附对应 `areas`。[登记对比](../../../../raw/current/scripts/map/layouts.lua#L264-L266) [对象](../../../../raw/current/scripts/map/static_layouts/resurrectionstonelit.lua#L57-L68) [另见](../../../../raw/current/scripts/map/static_layouts/resurrectionstonelit.lua#L112) |

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对网格采样、对象层、开局记录、脚本导出、任务和布局注册。
- 未覆盖　引擎内的空间搜索、具体种子、脚本运行结果与模组额外挂载。
- 游戏运行　未运行。

相关布景见 [[reference/mechanisms/worldgen/layouts-chess|棋盘]]、[[reference/mechanisms/worldgen/layouts-caves|洞穴]]、[[reference/mechanisms/worldgen/layouts-ocean|海岛]] 和 [[reference/mechanisms/worldgen/layouts-encounters|资源奇遇]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
