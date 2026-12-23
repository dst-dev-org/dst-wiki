---
title: 活动依赖与模式装配
created: 2026-11-28
updated: "2026-12-20"
type: prefab
summary: 查 51 个活动资源组的注册、前后端加载和卸载；世界活动按主项与额外选项生效，熔炉、暴食保留模式定义，普通非 dev 建房选择器隐藏两者。
aliases:
  - event_deps
  - 活动资源加载
  - 世界活动开关
  - 节庆模式入口
  - 熔炉
  - 暴食模式入口
  - 万圣夜
  - 冬季盛宴
  - 盛夏鸦年华
  - crow_carnival_event_backend
  - crow_carnival_event_frontend
  - crow_carnival_event_global
  - hallowed_nights_event_backend
  - hallowed_nights_event_frontend
  - hallowed_nights_event_global
  - lavaarena_fest_backend
  - lavaarena_fest_frontend
  - lavaarena_fest_global
  - none_event_backend
  - none_event_frontend
  - none_event_global
  - none_fest_backend
  - none_fest_frontend
  - none_fest_global
  - quagmire_fest_backend
  - quagmire_fest_frontend
  - quagmire_fest_global
  - winters_feast_event_backend
  - winters_feast_event_frontend
  - winters_feast_event_global
  - year_of_the_beefalo_event_backend
  - year_of_the_beefalo_event_frontend
  - year_of_the_beefalo_event_global
  - year_of_the_bunnyman_event_backend
  - year_of_the_bunnyman_event_frontend
  - year_of_the_bunnyman_event_global
  - year_of_the_carrat_event_backend
  - year_of_the_carrat_event_frontend
  - year_of_the_carrat_event_global
  - year_of_the_catcoon_event_backend
  - year_of_the_catcoon_event_frontend
  - year_of_the_catcoon_event_global
  - year_of_the_dragonfly_event_backend
  - year_of_the_dragonfly_event_frontend
  - year_of_the_dragonfly_event_global
  - year_of_the_gobbler_event_backend
  - year_of_the_gobbler_event_frontend
  - year_of_the_gobbler_event_global
  - year_of_the_knight_event_backend
  - year_of_the_knight_event_frontend
  - year_of_the_knight_event_global
  - year_of_the_pig_event_backend
  - year_of_the_pig_event_frontend
  - year_of_the_pig_event_global
  - year_of_the_snake_event_backend
  - year_of_the_snake_event_frontend
  - year_of_the_snake_event_global
  - year_of_the_varg_event_backend
  - year_of_the_varg_event_frontend
  - year_of_the_varg_event_global
tags: [prefab, event, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - constants.lua
  - gamelogic.lua
  - gamemodes.lua
  - languages/chinese_s.po
  - main.lua
  - mainfunctions.lua
  - map/customize.lua
  - map/forest_map.lua
  - map/levels.lua
  - map/levels/lavaarena.lua
  - map/levels/quagmire.lua
  - networking.lua
  - prefablist.lua
  - prefabs.lua
  - prefabs/event_deps.lua
  - prefabs/forest.lua
  - prefabs/lavaarena.lua
  - prefabs/lavaarena_network.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_network.lua
  - prefabs/world.lua
  - screens/redux/festivaleventscreen.lua
  - screens/redux/hostcloudserverpopup.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/serverlistingscreen.lua
  - shardindex.lua
  - simutil.lua
  - widgets/redux/loadingwidget.lua
  - widgets/redux/serversettingstab.lua
  - widgets/redux/worldsettings/settingslist.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
  - worldgen_main.lua
reliability: verified
validation: source-reviewed
status: active
---

# 活动依赖与模式装配

## 快速判断

- `event_deps.lua` 返回 51 个资源组。`SPECIAL_EVENTS` 的 14 个取值和 `FESTIVAL_EVENTS` 的 3 个取值各产出 `global`、`frontend`、`backend` 三个注册，包含两族各自的 `none`。工厂的实体函数只调用 `CreateEntity()`，原版已核验的消费者通过 `LoadPrefabs` 使用这些资源组。[常量表](../../../raw/current/scripts/constants.lua#L841-L867) [工厂与两段循环](../../../raw/current/scripts/prefabs/event_deps.lua#L383-L417)
- 查普通世界里的活动玩法，从 [世界活动启用](#世界活动启用) 追到对应 Prefab、配方或世界组件。Steam 先按存档选择后端活动资源，再在世界装配时应用玩法活动。两处可用到同一个主活动，额外活动或两步之间的存档覆写可使结果不同。[资源集合](../../../raw/current/scripts/gamelogic.lua#L170-L179) [装配前覆写](../../../raw/current/scripts/gamelogic.lua#L834-L840) [世界施加](../../../raw/current/scripts/gamelogic.lua#L365-L373)
- 查熔炉或暴食时分别核对活动入口、服务器游戏模式和世界预设。此快照的节庆活动值为 `none`，原版节庆资源加载走 [`none_fest_*` 三组](#资源组加载与卸载)。两个旧模式仍有定义及预设，普通非 `dev` 建房选择器隐藏两者；进入游戏仍须有相应的房间、世界及连接条件。[节庆初值](../../../raw/current/scripts/constants.lua#L861-L874) [模式选择](../../../raw/current/scripts/gamemodes.lua#L213-L219) [旧模式入口与世界选择](#旧模式入口与世界选择)

## 注册与构造

`AddDependencyPrefab` 把资源及 Prefab 依赖交给 `Prefab`，缺省列表补为空表。这一工厂没有组件、网络实体装配、StateGraph 或 Brain。`ModSafeStartup` 先加载 `prefabs/global`，紧接着加载 `prefabs/event_deps`。`LoadPrefabFile` 执行脚本并把返回对象交引擎注册；后续前后端装配也会从 `PREFABFILES` 重读本文件。Redux 加载界面的 `require` 用于取得脚本定义的 `LOADING_IMAGES`，注册仍以 `LoadPrefabFile` 为入口。[Prefab 定义](../../../raw/current/scripts/prefabs.lua#L6-L19) [引擎登记](../../../raw/current/scripts/mainfunctions.lua#L129-L142) [读取与注册](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [启动顺序](../../../raw/current/scripts/main.lua#L408-L410) [装配清单](../../../raw/current/scripts/prefablist.lua#L398) [前端重读](../../../raw/current/scripts/gamelogic.lua#L234-L237) [后端重读](../../../raw/current/scripts/gamelogic.lua#L299-L302) [加载界面](../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L9-L10)

下表的活动名取世界设置的 `STRINGS.UI.CUSTOMIZATIONSCREEN.<活动键大写>`，熔炉、暴食取 `STRINGS.UI.GAMEMODES`。Special 主项的 `none` 取 `STRINGS.UI.SANDBOXMENU.SLIDENEVER`「无」，仍可另开额外活动；festival 的 `none` 表示节庆未启用，表中用「未启用」描述状态。资源组用精确注册名检索。表中“默认图集”指 `LOADING_IMAGES.none`，图集和对应贴图文件由 `AddLoadingAssets` 加进各 special `global` 组。special `backend` 在本工厂内均没有有效资源或 Prefab 依赖，鸦年华和猪王之年的显式声明也为空。三个 festival 的 `backend`、`global` 均使用空配置。[设置项](../../../raw/current/scripts/map/customize.lua#L665-L683) [设置标签消费者](../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L308) [模式标签消费者](../../../raw/current/scripts/gamemodes.lua#L213-L219) [世界设置译文一](../../../raw/current/scripts/languages/chinese_s.po#L432480-L432482) [世界设置译文二](../../../raw/current/scripts/languages/chinese_s.po#L432710-L432712) [世界设置译文三](../../../raw/current/scripts/languages/chinese_s.po#L434025-L434112) [主项无](../../../raw/current/scripts/map/customize.lua#L181-L189) [无的译文](../../../raw/current/scripts/languages/chinese_s.po#L443685-L443687) [节庆未启用判定](../../../raw/current/scripts/constants.lua#L1159-L1161) [模式译文](../../../raw/current/scripts/languages/chinese_s.po#L434960-L434972) [资源选择与工厂](../../../raw/current/scripts/prefabs/event_deps.lua#L388-L417)

| 活动 | backend 注册 | frontend 注册 | global 注册 | 资源差异 |
|---|---|---|---|---|
| 主活动「无」 `none` | `none_event_backend` | `none_event_frontend` | `none_event_global` | 普通菜单资源；默认图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L270-L277) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L51-L60) |
| 万圣夜 | `hallowed_nights_event_backend` | `hallowed_nights_event_frontend` | `hallowed_nights_event_global` | 当前菜单动画及音乐与 `none` 同一组 `rift8` 主资源，另有旧菜单引用；独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L67-L87) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L13-L19) |
| 冬季盛宴 | `winters_feast_event_backend` | `winters_feast_event_frontend` | `winters_feast_event_global` | 前端声明 `anim/dst_menu_winter2026.zip` 为 `ANIM`、`sound/music_frontend_wintersfeast2026.fsb` 为 `SOUND`。对应的两份 2025 资源改为 `PKGREF`。另有独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L92-L109) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L22-L26) |
| 盛夏鸦年华 | `crow_carnival_event_backend` | `crow_carnival_event_frontend` | `crow_carnival_event_global` | 迷你高尔夫菜单动画、鸦年华菜单音乐等；显式空 backend；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L114-L137) |
| 火鸡之年 | `year_of_the_gobbler_event_backend` | `year_of_the_gobbler_event_frontend` | `year_of_the_gobbler_event_global` | 火鸡动态菜单动画；独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L140-L148) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L29-L33) |
| 座狼之年 | `year_of_the_varg_event_backend` | `year_of_the_varg_event_frontend` | `year_of_the_varg_event_global` | 座狼菜单动画；独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L153-L160) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L35-L37) |
| 猪王之年 | `year_of_the_pig_event_backend` | `year_of_the_pig_event_frontend` | `year_of_the_pig_event_global` | 猪王菜单资源；显式空 backend；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L165-L181) |
| 胡萝卜鼠之年 | `year_of_the_carrat_event_backend` | `year_of_the_carrat_event_frontend` | `year_of_the_carrat_event_global` | 胡萝卜鼠菜单资源；独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L184-L193) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L40-L42) |
| 皮弗娄牛之年 | `year_of_the_beefalo_event_backend` | `year_of_the_beefalo_event_frontend` | `year_of_the_beefalo_event_global` | 皮弗娄牛菜单资源；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L245-L253) |
| 浣猫之年 | `year_of_the_catcoon_event_backend` | `year_of_the_catcoon_event_frontend` | `year_of_the_catcoon_event_global` | 浣猫菜单动画；独立图集。[frontend](../../../raw/current/scripts/prefabs/event_deps.lua#L198-L204) [图集](../../../raw/current/scripts/prefabs/event_deps.lua#L45-L47) |
| 兔人之年 | `year_of_the_bunnyman_event_backend` | `year_of_the_bunnyman_event_frontend` | `year_of_the_bunnyman_event_global` | 兔人菜单资源；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L233-L240) |
| 龙蝇之年 | `year_of_the_dragonfly_event_backend` | `year_of_the_dragonfly_event_frontend` | `year_of_the_dragonfly_event_global` | 龙蝇菜单动画；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L210-L217) |
| 洞穴蠕虫之年 | `year_of_the_snake_event_backend` | `year_of_the_snake_event_frontend` | `year_of_the_snake_event_global` | 洞穴蠕虫菜单动画；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L221-L228) |
| 发条骑士之年 | `year_of_the_knight_event_backend` | `year_of_the_knight_event_frontend` | `year_of_the_knight_event_global` | 发条骑士菜单资源；默认图集。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L258-L265) |
| 节庆未启用 `none` | `none_fest_backend` | `none_fest_frontend` | `none_fest_global` | 无专用依赖，三组均为空配置。[节庆循环](../../../raw/current/scripts/prefabs/event_deps.lua#L411-L417) |
| 熔炉 | `lavaarena_fest_backend` | `lavaarena_fest_frontend` | `lavaarena_fest_global` | frontend 声明菜单动画、图集、贴图及声音引用。三组的实际加载见[固定资源组](#资源组加载与卸载)。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L348-L360) |
| 暴食 | `quagmire_fest_backend` | `quagmire_fest_frontend` | `quagmire_fest_global` | frontend 声明菜单动画、图集、贴图及声音引用。三组的实际加载见[固定资源组](#资源组加载与卸载)。[依赖](../../../raw/current/scripts/prefabs/event_deps.lua#L364-L376) |

## 关联机制导航

### 资源组加载与卸载

`constants.lua` 在初始化时按两种全局活动值各拼出三张 `*_PREFABS` 表。Steam 的 special backend 实际动态拼名，`SPECIAL_EVENT_BACKEND_PREFABS` 虽有定义，这条路径不读取它。[固定列表](../../../raw/current/scripts/constants.lua#L893-L899) [动态调用](../../../raw/current/scripts/gamelogic.lua#L317-L321)

在本版原版 Lua 中，`WORLD_FESTIVAL_EVENT` 唯一赋值为 `none`。三张固定表因此分别选中空配置的 `none_fest_global`、`none_fest_frontend` 与 `none_fest_backend`。`RUN_GLOBAL_INIT` 为真时，`GlobalInit` 加载 global 组。正常资产集切换重建前端时加载 frontend 组，切入后端时加载 backend 组，双向切换时卸载离开的对应组。同为 `BACKEND` 的分支没有节庆表调用。PS4 的 `DoResetAction` 预载 frontend 和 backend 组，global 组仍由启动入口负责。熔炉与暴食的六组依赖保留注册，本版这些加载路径不会选中它们。[节庆赋值](../../../raw/current/scripts/constants.lua#L867) [固定资源组](../../../raw/current/scripts/constants.lua#L897-L899) [festival 工厂](../../../raw/current/scripts/prefabs/event_deps.lua#L411-L417) [启动门禁](../../../raw/current/scripts/main.lua#L454-L456) [global 加载](../../../raw/current/scripts/mainfunctions.lua#L1478-L1481) [重建前端](../../../raw/current/scripts/gamelogic.lua#L200-L247) [同后端分支](../../../raw/current/scripts/gamelogic.lua#L257-L288) [切入后端](../../../raw/current/scripts/gamelogic.lua#L290-L321) [PS4 预载](../../../raw/current/scripts/gamelogic.lua#L1126-L1150)

前端音乐 `FE_MUSIC` 按 festival、special、默认曲的顺序取首个可用项的 `sound`。本版启动值会选中冬季盛宴的 `dontstarve/music/music_FE_wintersfeast2026`。主菜单横幅另按分支选择，只有轮到冬季盛宴并通过活动检查，才调用 `MakeWintersFeastBanner` 使用 `dst_menu_winter2026`。[节庆曲目](../../../raw/current/scripts/constants.lua#L1002-L1016) [冬宴音乐](../../../raw/current/scripts/constants.lua#L917-L921) [选曲](../../../raw/current/scripts/constants.lua#L1055-L1059) [横幅条件](../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L382-L405) [横幅资源](../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L343-L347)

| 阶段 | 实际资源消费者 | 条件与边界 |
|---|---|---|
| 启动 `global` | `GlobalInit` 依次加载普通 `global` 和两族的 `*_GLOBAL_PREFABS`。Redux 加载界面在模块加载时按当前 `WORLD_SPECIAL_EVENT` 选定传统背景候选，候选缺失时取 `none`；控件还可优先使用已选的加载页。 | 启动入口检查 `RUN_GLOBAL_INIT`。所查 `LoadAssets` 前／后端切换分支没有按世界切 `global` 的调用；专服不经 `ShowLoading` 显示加载界面。[启动调用](../../../raw/current/scripts/main.lua#L454-L456) [global 加载](../../../raw/current/scripts/mainfunctions.lua#L1478-L1487) [传统候选](../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L9-L10) [加载页选择](../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L54-L78) [专服界面门禁](../../../raw/current/scripts/gamelogic.lua#L141-L144) |
| `FRONTEND` ↔ `BACKEND` | 加入前端资产集时加载两族的 `*_FRONTEND_PREFABS`，换到后端资产集时卸这两组。离开后端回前端时卸前一个世界集合的 special backend 及 `FESTIVAL_EVENT_BACKEND_PREFABS`。 | 资产集未变的 `FRONTEND` 分支会重读 Prefab 文件；重建前端集的分支才调用这两张前端表。资产集名称描述资源阶段。[返回前端](../../../raw/current/scripts/gamelogic.lua#L200-L247) [退出前端](../../../raw/current/scripts/gamelogic.lua#L290-L307) |
| Steam 世界 `BACKEND` | `LoadAssets` 读取 `savedata.map.topology.overrides.specialevent`，缺省或 `default` 回落 `WORLD_SPECIAL_EVENT`，将 `Settings.current_world_extraevents` 初始化为空，建集时排除 `none`。初入后端加载该集合的 special backend、固定 festival backend 和存档的世界 Prefab；同为后端时按新旧 special 集合增删，并在世界 Prefab 变化时换组。 | `LoadAssets` 在 `DoInitGame` 前运行；`DoInitGame` 才会把 shard 当前选项覆进存档，随后 `PopulateWorld` 应用主项与额外项。实际玩法活动可与此前资源选择不同。[取早期存档值](../../../raw/current/scripts/gamelogic.lua#L159-L179) [排除 none](../../../raw/current/scripts/constants.lua#L1114-L1123) [后端切换](../../../raw/current/scripts/gamelogic.lua#L257-L285) [初入后端](../../../raw/current/scripts/gamelogic.lua#L311-L324) [先加载资源](../../../raw/current/scripts/gamelogic.lua#L1040-L1068) [覆写设置](../../../raw/current/scripts/gamelogic.lua#L834-L840) [世界装配](../../../raw/current/scripts/gamelogic.lua#L929-L933) |
| PS4 预载分支 | `DoResetAction` 遍历 `SPECIAL_EVENTS`，加载全部 special backend（含 `none_event_backend`），还加载固定 festival backend 以及两族的固定 frontend。 | `LOAD_UPFRONT_MODE` 静态条件是 `PLATFORM == "PS4"`。此分支的 `LoadAssets` 在模组注册后提前返回。[平台条件](../../../raw/current/scripts/gamelogic.lua#L37) [提前返回](../../../raw/current/scripts/gamelogic.lua#L159-L165) [预载](../../../raw/current/scripts/gamelogic.lua#L1126-L1153) |

独立客户端加入时，下载地图后的 `LoadMapFile` 在 `InGamePlay()` 为真时直接安排 `LOAD_FILE`，否则先暂存加载函数，等白色淡出回调取走。断线会清空这个槽位。实际重置进入 `DoLoadWorldFile` 后，同样先执行 `LoadAssets("BACKEND", savedata)`，再执行 `DoInitGame`。主模拟组件和世界网络生成有各自的判定，见下两节。[客户端入口](../../../raw/current/scripts/mainfunctions.lua#L1501-L1525) [重置分支](../../../raw/current/scripts/gamelogic.lua#L1184-L1187) [加载顺序](../../../raw/current/scripts/gamelogic.lua#L1035-L1044) [白色淡出](../../../raw/current/scripts/mainfunctions.lua#L1490-L1499) [断线取消](../../../raw/current/scripts/mainfunctions.lua#L1851-L1859)

### 世界活动启用

1. **判定取值。** `IsSpecialEventActive(event)` 判断主项等于该活动或额外表对应值为 `true`。此快照主项 `WORLD_SPECIAL_EVENT` 初始为 `winters_feast`，额外表初始为空。`ApplySpecialEvent` 收到 `default` 时保留主项，收到 `none` 时主项置为 `none`；`nil` 直接返回。具体活动对应的 `TECH` 档存在时，应用过程把其 `SCIENCE` 设为 `0`。[初始值](../../../raw/current/scripts/constants.lua#L858-L859)、[常量](../../../raw/current/scripts/constants.lua#L845) [判定](../../../raw/current/scripts/constants.lua#L1095-L1097) [应用](../../../raw/current/scripts/simutil.lua#L624-L659)
2. **生成与读档。** 世界设置主项 `specialevent` 提供 `none`／`default`，活动组给每一活动提供独立的 `default`／`enabled` 项，均有 `masteroption`、`master_controlled` 标记。生成时从 `current_gen_params` 应用主项，然后遍历值为 `enabled` 的额外项；`PopulateWorld` 以 `savedata.map.topology.overrides` 做对应处理，再生成世界 Prefab。主项 `none` 与额外活动 `enabled` 可以同时成立。[选项取值](../../../raw/current/scripts/map/customize.lua#L181-L189) [活动组](../../../raw/current/scripts/map/customize.lua#L665-L683) [主项](../../../raw/current/scripts/map/customize.lua#L692) [生成](../../../raw/current/scripts/map/forest_map.lua#L465-L470) [读档](../../../raw/current/scripts/gamelogic.lua#L365-L391)
3. **玩法与退出。** 应用函数更新活动全局与科技；世界组件和具体实体另外消费它们。地表世界在 `master_postinit` 挂 `specialeventsetup`，该回调位于 `MakeWorld` 的 `ismastersim` 分界之后。活动装配与退出钩子、存档记录见 [[reference/components/specialeventsetup#关键接口|specialeventsetup]]。活动玩法实例见 [[reference/prefabs/carnival-plaza#关联机制导航|广场接线]]、[[reference/prefabs/candybag#配方与-hallowednights-活动档|糖果袋配方]]、[[reference/prefabs/wintersfeast-consumables#获取途径wintersfeast-门禁|冬季盛宴消耗品]]、[[reference/prefabs/winter-feast-oven#建炉做菜与取菜|建炉与烤制]]、[[reference/prefabs/winter-feast-trees#送礼与惊喜|盛宴树送礼]]。卸载资源组与这些玩法路径是独立调用。[主模拟分界](../../../raw/current/scripts/prefabs/world.lua#L568-L572) [主端回调](../../../raw/current/scripts/prefabs/world.lua#L604-L605) [地表组件](../../../raw/current/scripts/prefabs/forest.lua#L674)

### 旧模式入口与世界选择

| 层 | 代码内的条件 | 可由此确认的范围 |
|---|---|---|
| 节庆活动与主菜单 | `IsFestivalEventActive` 比较 `WORLD_FESTIVAL_EVENT`，`IsAnyFestivalEventActive` 检查它是否异于 `none`。主菜单据后者插入节庆按钮。点击后在平台不支持离线皮肤且前端离线或网络未联机时进入登录提示分支；另有已启用模组的警告，可按界面继续。 | 此 Steam 快照的初值 `none` 让该按钮分支不进入。`PREVIOUS_FESTIVAL_EVENTS_ORDER` 另记熔炉第 2 季、暴食第 1 季及熔炉第 1 季；历史表由独立的 `IsPreviousFestivalEvent` 查询。[取值与历史](../../../raw/current/scripts/constants.lua#L861-L874) [判定](../../../raw/current/scripts/constants.lua#L1146-L1161) [按钮](../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L991-L994) [点按分支](../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L777-L812) |
| 模式选择 | `GAME_MODES.lavaarena`、`.quagmire` 均标为 `internal`，分属 `LEVELTYPE.LAVAARENA`、`LEVELTYPE.QUAGMIRE`。标准建房选择器取 `GetGameModesSpinnerData`；原版内部条目在 `BRANCH == "dev"` 时才列出。实际游戏属性优先取世界设置，再回落到 `TheNet:GetServerGameMode()` 对应定义。 | 非 `dev` 默认建房选择器隐藏两项；模式表保留二者的有效定义。[分支变量](../../../raw/current/scripts/gamemodes.lua#L1) [熔炉模式](../../../raw/current/scripts/gamemodes.lua#L59-L66) [暴食模式](../../../raw/current/scripts/gamemodes.lua#L100-L107) [属性与选项](../../../raw/current/scripts/gamemodes.lua#L205-L219) [建房消费端](../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L143-L145) |
| 开房、世界与主客端 | 专服把在线状态交 `TheNet:StartServer`，成功后取 `TheNet:GetDefaultGameMode()` 写入服务器数据，经 `SetServerShardData` 完成回调才请求 `LOAD_SLOT`。新档将档位模式解析为 `level_type`，将已解析的世界选项另传为 `level_data`。`GenerateNew` 按 `level_data.location` 选世界 Prefab 并写入 `savedata.map.prefab`。熔炉和暴食预设分别使用 `lavaarena`、`quagmire`。进入既有档的加载路径后，以该档 `savedata.map.prefab` 选世界。 | 旧模式开局需要成功启动、正确的模式及匹配的世界数据。两个世界工厂通过 `MakeWorld` 共享初始化，主模拟分界之后才调用 `master_postinit`。[专服模式来源](../../../raw/current/scripts/networking.lua#L817-L826) [专服启动](../../../raw/current/scripts/networking.lua#L849-L879) [档位模式](../../../raw/current/scripts/shardindex.lua#L592-L594) [生成与读档分流](../../../raw/current/scripts/gamelogic.lua#L1092-L1113) [生成选世界](../../../raw/current/scripts/worldgen_main.lua#L386-L394) [生成写入存档](../../../raw/current/scripts/worldgen_main.lua#L442-L443) [读档选世界](../../../raw/current/scripts/gamelogic.lua#L391-L398) [熔炉预设](../../../raw/current/scripts/map/levels/lavaarena.lua#L1-L5) [暴食预设](../../../raw/current/scripts/map/levels/quagmire.lua#L1-L5) [熔炉工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [暴食工厂](../../../raw/current/scripts/prefabs/quagmire.lua#L264) [共用回调](../../../raw/current/scripts/prefabs/world.lua#L551-L569) [主端回调](../../../raw/current/scripts/prefabs/world.lua#L604-L605) |
| 客户端进入节庆房间 | 节庆界面将 `GetFestivalEventInfo().GAME_MODE` 传给快速匹配、开房设置和活动专用列表。列表在线搜索用 `TheNet:SearchServers(self.event_id)`，LAN 分支调用 `SearchLANServers(self.offlinemode)`。云开房把模式交 `StartCloudServerRequestProcess`；选中列表房间后以服务器 GUID 等参数交 `JoinServerResponse`。 | Lua 证据到搜索、开房和连接请求。服务仍需提供可加入的房间，客户端须实际连接并加载相应世界才能验证可进局；完整对局与结算另验。[活动模式映射](../../../raw/current/scripts/constants.lua#L1074-L1091) [活动界面](../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L143-L181) [在线与 LAN 搜索](../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L927-L933) [开房调用](../../../raw/current/scripts/screens/redux/hostcloudserverpopup.lua#L33) [选择房间](../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L488) [连接调用](../../../raw/current/scripts/networking.lua#L499-L506) |

主模拟在 `PopulateWorld` 按世界名生成 `<world>_network`；两种旧世界分别使用 `lavaarena_network`、`quagmire_network`。网络 Prefab 各自装配大厅与模式专属组件。两者的 `DoPostInit` 都会在非主模拟且世界未停用时调用 `TheWorld:PostInit()`。世界网络实体与 `*_fest_*` 资源组由不同工厂构造。[主模拟生成](../../../raw/current/scripts/gamelogic.lua#L583-L588) [熔炉网络](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L47-L60) [暴食网络](../../../raw/current/scripts/prefabs/quagmire_network.lua#L47-L62) [熔炉网络初始化](../../../raw/current/scripts/prefabs/lavaarena_network.lua#L19-L26) [暴食网络初始化](../../../raw/current/scripts/prefabs/quagmire_network.lua#L19-L26)

**专服默认预设的限制。** `StartDedicatedServer` 以 `customoptions = nil` 调用 `SetServerShardData`。若 `GetLevelDataOverride` 的回调收到 `nil`，默认预设查找把地点回落到 `forest`。两个旧模式的内置预设都用各自的地点。若模组和档案也没有可进入 `forest` 候选的预设，只给出旧模式名会走到 `no world options defined` 断言。`worldgenoverride.lua` 在基础世界选项赋值之后读取，不能绕过该断言。Lua 建房设置界面的模式切换另有 `EVENTSERVER_LEVEL_LOCATIONS`，会为两种模式显式选地点；这段界面逻辑不参与上述专服默认查找。[完整世界数据读取](../../../raw/current/scripts/shardindex.lua#L336-L361) [默认选项与断言](../../../raw/current/scripts/shardindex.lua#L496-L524) [用户覆写时序](../../../raw/current/scripts/shardindex.lua#L528-L535) [内置地点过滤](../../../raw/current/scripts/map/levels.lua#L61-L69) [模组和档案预设](../../../raw/current/scripts/map/levels.lua#L73-L90) [默认预设](../../../raw/current/scripts/map/levels.lua#L151-L157) [地点常量](../../../raw/current/scripts/constants.lua#L2546-L2552) [界面地点](../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L469-L470)

## 常见陷阱与限制

- 本版 Steam 新进程读取存档时，若主项配置保持 `default`、额外项均未开启且无其他覆写，后端 special 资源集合与玩法活动集合都只有冬季盛宴。若 `LoadAssets` 读到的存档主项与 shard 覆写后的主项均为 `none`，且覆写后的额外冬季盛宴为 `enabled`，则后端 special 集合为空，世界装配后冬季盛宴玩法判定为真。若早期存档主项明确为 `hallowed_nights`，覆写后才变为 `none`，后端阶段仍按万圣夜选择资源组。前端与全局固定表按启动值选定 `winters_feast_event_frontend` 和 `winters_feast_event_global`。[后端集合](../../../raw/current/scripts/gamelogic.lua#L173-L179) [启动值](../../../raw/current/scripts/constants.lua#L858-L859) [活动判定](../../../raw/current/scripts/constants.lua#L1095-L1097) [集合排除 none](../../../raw/current/scripts/constants.lua#L1114-L1123) [shard 覆写](../../../raw/current/scripts/gamelogic.lua#L834-L840) [世界施加](../../../raw/current/scripts/gamelogic.lua#L365-L373) [额外项应用](../../../raw/current/scripts/simutil.lua#L649-L659) [启动资源列表](../../../raw/current/scripts/constants.lua#L893-L899)
- 搜旧模式的世界资源时按模式名和世界 Prefab 追调用。熔炉和暴食世界文件各自把 `prefabs`、`assets` 传给 `MakeWorld`，节庆资源组的实际选择见[资源组加载与卸载](#资源组加载与卸载)。[熔炉世界](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [暴食世界](../../../raw/current/scripts/prefabs/quagmire.lua#L264)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。冬季盛宴成为启动主项，菜单资源和选曲换年。分清默认、显式关闭、额外开启与读档覆写，补独立客户端待加载取消。仅静态核对，未实机测试。
- Steam buildid 27075228 复核活动初值、固定表与动态集合、世界覆写顺序、装配清单和简中名。其他来源字节未变。
- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 51 个动态注册、三类资源消费者、世界活动生成与读档分支、旧模式的预设选择与客户端请求入口。
- 未覆盖引擎内部对后台配置、会话与资源的处理，节庆服务可用性、各世界 Prefab 玩法条件及资源文件实际打包情况。
- 未运行游戏。专服建服、独立客户端连接、旧模式开局／整局结算和 PS4 预载均无本页运行记录。

返回 [[index/reference/prefabs/special-events-index|活动与特殊模式]]。
