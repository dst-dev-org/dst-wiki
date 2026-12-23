---
title: "洞穴旧档补建虫洞"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "旧洞穴档案馆和喷气孔区域先补地图与标记记录，再由主模拟尝试用标记建一对免理智消耗的普通虫洞。补地失败不会留下标记，有标记但另一端落点未找到时可由管理员指定。"
aliases: ["retrofit_archiveteleporter", "retrofit_fumaroleteleporter", "洞穴旧档补建虫洞", "档案馆补建虫洞", "喷气孔补建虫洞", "洞穴迁移虫洞没有生成"]
tags: [prefab, worldgen, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/retrofit_archiveteleporter.lua", "prefabs/retrofit_fumaroleteleporter.lua", "prefabs/cave.lua", "savefileupgrades.lua", "gamelogic.lua", "map/retrofit_savedata.lua", "map/caves_retrofit_land.lua", "map/layouts.lua", "map/object_layout.lua", "map/static_layouts/retrofit_moonmush.lua", "map/static_layouts/retrofit_fumarole.lua", "map/tasks.lua", "map/tasks/caves.lua", "map/tasksets/caves.lua", "worldgen_main.lua", "prefabs/world.lua", "components/retrofitcavemap_anr.lua", "mainfunctions.lua", "entityscript.lua", "consolecommands.lua", "prefabs/wormhole.lua", "components/teleporter.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。

# 洞穴旧档补建虫洞

## 快速判断

- 这两个注册是旧洞穴扩建的内部位置标记。档案馆迁移连接补建的月亮蘑菇区与蓝蘑菇森林，喷气孔迁移连接补建区与符合洞穴四阶钥匙条件的节点。成功后玩家实际使用的是两端互指的「虫洞」。[档案馆选点与配对](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L19-L72) · [喷气孔选点与配对](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L18-L85) · [虫洞译名](../../../raw/current/scripts/languages/chinese_s.po#L355275-L355277)
- 查缺失的通路时先确认地图补地是否留下标记，再查同一洞穴初始化时的另一端选点。如果补地成功、只是另一端选点失败，标记会留存，可由管理员指定另一端的位置。[地图空间与失败](../../../raw/current/scripts/map/caves_retrofit_land.lua#L172-L203) · [尝试与报错](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L776-L793) · [强制位置路径](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L48-L72)

## 注册与构造

| 注册名 | 旧档补地图时的布置 | 主模拟运行入口 |
|---|---|---|
| `retrofit_archiveteleporter` | 来自 `retrofit_moonmush` 的单个静态标记。[布局布点](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L83-L91) | `fn` 安装 `DoRetrofitting`，由档案馆迁移标记控制初始化调用。[工厂与注册](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L77-L98) · [调用](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L776-L793) |
| `retrofit_fumaroleteleporter` | 来自 `retrofit_fumarole` 的单个静态标记。[布局布点](../../../raw/current/scripts/map/static_layouts/retrofit_fumarole.lua#L1784-L1792) | `fn` 安装 `DoRetrofitting`，由喷气孔迁移标记控制初始化调用。[工厂与注册](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L90-L111) · [调用](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L934-L951) |

两个工厂都建立非联网 Transform 实体，标记为 `CLASSIFIED`、`NOCLICK`、`NOBLOCK`，声明 `wormhole` 为生成依赖。标记在简中语言文件的精确 `STRINGS.NAMES` 键中无条目，页面用职责描述标记，实际生成的普通虫洞有简中名。[档案馆载体](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L77-L98) · [喷气孔载体](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L90-L111) · [虫洞译名](../../../raw/current/scripts/languages/chinese_s.po#L355275-L355277) [喷气孔译名来源](../../../raw/current/scripts/languages/chinese_s.po#L343505-L343507)

## 旧档门槛与地图记录

升级入口逐项比较存档的 `meta.saveversion`。缺版本号或小于迁移版本时执行该升级函数，随后把版本推进到该值。这两个门槛使用存档格式版本。[存档升级循环与载入](../../../raw/current/scripts/gamelogic.lua#L1022-L1055)

| 迁移 | 额外门禁 | 设置的标记 |
|---|---|---|
| 档案馆，`5.06` | 有地图且 `map.prefab == "cave"`。 | `retrofit_acientarchives` 同时写入 `savedata` 顶层和 `map.persistdata.retrofitcavemap_anr`。洞穴组件另收到 `requiresreset`，初始化分支会安排保存与回档至最新快照以重新载入地图。[设置](../../../raw/current/scripts/savefileupgrades.lua#L1031-L1046) · [保存与重启请求](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1083-L1095) · [同一回档请求的用途](../../../raw/current/scripts/consolecommands.lua#L122-L133) |
| 喷气孔，`5.159` | 有洞穴地图及拓扑，且遍历节点时找不到 ID 包含 `CentipedeCaveTask` 的节点。 | `retrofit_rifts6_add_fumarole` 写入同样两层。此升级函数只写这对迁移标记。[设置](../../../raw/current/scripts/savefileupgrades.lua#L1330-L1345) · [组件标记 helper](../../../raw/current/scripts/savefileupgrades.lua#L15-L27) |

主模拟在载入地形串之后、地图 `Finalize` 之前消费顶层标记。两条路径都先清顶层标记，再找一块足够大的连续不可通行区域。找到时布地形、拓扑及对应静态布局，由布局回调把标记的坐标写入 `savedata.ents[注册名]`。没有空间时只报补地失败，这条路径没有留下对应实体记录。无论补地是否成功，调用方都会在该次迁移后重编码地图与节点瓦片数据。[地图阶段](../../../raw/current/scripts/gamelogic.lua#L514-L529) · [顶层标记与重编码](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L206) [喷气孔与重编码](../../../raw/current/scripts/map/retrofit_savedata.lua#L239-L249) · [空地条件](../../../raw/current/scripts/map/caves_retrofit_land.lua#L7-L35) · [记录回调](../../../raw/current/scripts/map/caves_retrofit_land.lua#L72-L110) · [布局登记](../../../raw/current/scripts/map/layouts.lua#L1273-L1286) [布局应用](../../../raw/current/scripts/map/object_layout.lua#L523-L527) · [档案馆布局与失败](../../../raw/current/scripts/map/caves_retrofit_land.lua#L141-L175) · [喷气孔布局与失败](../../../raw/current/scripts/map/caves_retrofit_land.lua#L178-L203)

原版默认新洞穴的任务集包含 `MoonCaveForest`、`ArchiveMaze` 和 `CentipedeCaveTask`。新图从世界生成器直接进入初始化，并带当前存档版本。就本版 `map/` 内两注册名及所属补建布局名的放置调用而言，标记的静态记录入口都在旧图迁移；正常新图任务集有独立的地形与房间布置。[洞穴任务集](../../../raw/current/scripts/map/tasksets/caves.lua#L8-L32) · [喷气孔任务](../../../raw/current/scripts/map/tasks/caves.lua#L198-L211) [月亮蘑菇任务](../../../raw/current/scripts/map/tasks/caves.lua#L320-L331) · [新图的存档版本](../../../raw/current/scripts/worldgen_main.lua#L468-L476) · [新图初始化](../../../raw/current/scripts/gamelogic.lua#L1059-L1089)

## 主模拟选点、替换与失败回退

1. 世界载入组件标记，并用 `SpawnSaveRecord` 将实体记录构造成实例和设置坐标。游戏填充完成后，洞穴的 `retrofitcavemap_anr:OnPostInit()` 根据组件标记遍历 `Ents`，找到相应注册名的首个实体就调用其 `DoRetrofitting()` 并结束搜索。[洞穴组件](../../../raw/current/scripts/prefabs/cave.lua#L551-L565) · [组件读档](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1103-L1128) · [世界数据和实体载入](../../../raw/current/scripts/gamelogic.lua#L579-L629) · [实体坐标恢复](../../../raw/current/scripts/mainfunctions.lua#L464-L474) · [初始化调用顺序](../../../raw/current/scripts/gamelogic.lua#L933-L959) · [世界调组件](../../../raw/current/scripts/prefabs/world.lua#L335-L346) · [两组消费分支](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L776-L793) [喷气孔分支](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L934-L951)
2. 档案馆只收集拓扑 ID 以 `BlueForest` 开头的节点。喷气孔先取 `keys_given` 同时含 `KEYS.TIER4`、`KEYS.CAVE` 的任务，再收集 ID 从任务名起始匹配的节点。两者都打乱候选节点，按多边形取随机样点（传入参数 15）。首个中心及四个相距 0.5 的轴向位置都通过 `IsAboveGroundAtPoint`，且中心半径 0.5 的 `FindEntities` 查不到实体的点，成为旧洞穴一端的落点。[档案馆筛选](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L6-L46) · [喷气孔筛选](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L5-L59) [任务表来源](../../../raw/current/scripts/map/tasks.lua#L15-L42)
3. 找到另一端后，标记原位也生成一个 `wormhole`。两个虫洞的 `teleporter:Target` 互相指向，分别设置 `disable_sanity_drain`，随后移除标记并返回 `true`。玩家使用时由普通虫洞的回调读取免扣理智标志。[档案馆替换](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L53-L72) · [喷气孔替换](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L66-L85) · [互指含义](../../../raw/current/scripts/components/teleporter.lua#L349-L351) · [玩家理智结算](../../../raw/current/scripts/prefabs/wormhole.lua#L32-L47)
4. 组件找不到标记，或者找到标记但 `DoRetrofitting()` 没有找到落点，都会记录建虫洞失败。后一种情况下 `DoRetrofitting()` 返回 `false` 并保留标记。服务端管理员可先确认标记及目标位置存在，再把位置向量交给标记的 `DoRetrofitting(force_pt)`。该分支要求参数有 x、y、z，并用其 `Get()` 直接落点，跳过自动筛选。原版日志所用的 `c_findnext` 在省略半径时查全体 `Ents`（本版起跳过调试池对象 `dbg_IsInPool`），查无目标会返回空值。[档案馆强制位置](../../../raw/current/scripts/prefabs/retrofit_archiveteleporter.lua#L48-L72) · [喷气孔强制位置](../../../raw/current/scripts/prefabs/retrofit_fumaroleteleporter.lua#L61-L85) · [原版日志提示](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L786-L792) [喷气孔提示](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L944-L950) · [命令查询](../../../raw/current/scripts/consolecommands.lua#L731-L791)

## 保存与再次载入

- **迁移标记。** 地图阶段清顶层标记，洞穴组件保存时只返回空表。保存会沿用已经推进的存档版本，因此再读取迁移后的存档时不会自动重试本次补地或配对。有效且未被消费的标记采用实体默认持久化，后续可在主模拟中找回。重读一份仍低于门槛的旧快照则重新执行升级。[标记消费](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L206) [喷气孔消费](../../../raw/current/scripts/map/retrofit_savedata.lua#L239-L245) · [组件保存](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L1103-L1109) · [实体默认与保存条件](../../../raw/current/scripts/entityscript.lua#L215-L224) [实体保存](../../../raw/current/scripts/mainfunctions.lua#L1112-L1132) · [元数据传递](../../../raw/current/scripts/gamelogic.lua#L542-L548) [保存元数据](../../../raw/current/scripts/mainfunctions.lua#L1154-L1162) [迁移版本比较](../../../raw/current/scripts/gamelogic.lua#L1022-L1031)
- **成品回接。** 每端虫洞的 Prefab 保存和恢复自己的 `disable_sanity_drain`。普通虫洞挂载的 `teleporter` 默认保存目标 GUID，实体恢复后由组件的 `LoadPostPass` 通过 `newents` 回接可用的对端组件。只剩一端时，这次回接查不到目标。[虫洞回调](../../../raw/current/scripts/prefabs/wormhole.lua#L95-L105) [挂载和接线](../../../raw/current/scripts/prefabs/wormhole.lua#L163-L182) · [目标保存开关](../../../raw/current/scripts/components/teleporter.lua#L15-L18) · [保存目标与回接](../../../raw/current/scripts/components/teleporter.lua#L373-L417) · [读档后处理](../../../raw/current/scripts/gamelogic.lua#L613-L629)

## 关联机制导航

| 对象 | 本页关系 |
|---|---|
| [[reference/prefabs/wormholes#世界生成配对与读档|虫洞与生病的虫洞]] | 迁移产物为普通 `wormhole`，其跳入、投物和到达逻辑由成品负责。 |
| [[reference/prefabs/nightmare-landmarks#旧档战线标记|梦魇城墙的旧档战线标记]] | 同一 `retrofit_moonmush` 布局同时写战线位置记录。它们在载入时登记，等档案馆触发开战才消费。 |
| [[reference/prefabs/archive_props#档案馆传送门怎么触发|档案馆的封印传送门]] | 档案馆传送门的宝库链路由独立宿主接线。 |

## 验证记录

- Steam build 26797476 源码审阅覆盖两注册、洞穴升级门槛、地图记录、世界载入与配对、失败保留、虫洞保存回接。两内部标记的简中精确名称键无命中。
- 随机点采样的引擎实现、具体存档地图可用空间和人工指定位置的通行结果未核验。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；`c_findnext` 遍历 `Ents` 时新增 `dbg_IsInPool` 过滤，已同步命令查询叙述，其余原结论沿用。未运行游戏。
