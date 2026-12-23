---
title: "梦魇城墙、梦魇灯座与方尖碑"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "档案馆开战时，战线优先尝试旧档前线点和中心标记，条件不满足时沿入口拓扑布点。梦魇城墙生成器在原位长出城墙，读档会立即替换。梦魇灯座随相位切换出怪，两种方尖碑分别由附近清醒或疯狂玩家触发。"
aliases: ["nightmaregrowth", "nightmaregrowth_spawner", "retrofitted_grotterwar_homepoint", "retrofitted_grotterwar_spawnpoint", "nightmarelight", "sanityrock", "insanityrock", "梦魇城墙", "梦魇城墙生成器", "旧档战线标记", "梦魇灯座", "方尖碑", "梦魇城墙铭文", "梦魇城墙清障", "梦魇灯座刷怪", "梦魇灯座相位", "方尖碑怎么通过", "理智方尖碑", "疯狂方尖碑", "sanityrock_fantasy", "sanityrock_gothic", "insanityrock_fantasy", "insanityrock_gothic", "附魔之柱", "黑暗之柱"]
tags: [prefab, worldgen, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightmaregrowth.lua", "components/grottowarmanager.lua", "prefabs/archive_props.lua", "components/workable.lua", "actions.lua", "prefabs/nightmarelight.lua", "map/static_layouts/sacred_barracks.lua", "components/worldstate.lua", "components/childspawner.lua", "components/riftspawner.lua", "prefabs/nightmarerock.lua", "map/static_layouts/rooms/atrium_hallway_two/three.lua", "components/sanity.lua", "prefabs/queen_torch.lua", "prefabs/pigking.lua", "stategraphs/SGnightmarerock.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/cave.lua", "map/caves_retrofit_land.lua", "map/static_layouts/retrofit_moonmush.lua", "map/rooms/cave/bluemush.lua", "map/tasks/caves.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "prefabs/nightmarefissure.lua", "savefileupgrades.lua", "components/retrofitcavemap_anr.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 梦魇城墙、梦魇灯座与方尖碑

## 快速判断

- 梦魇城墙的裂纹生成会尝试清掉附近可作业的建筑、树和巨石，墙本体有负理智光环。戴有远古阅读标签的装备可读墙上那段铭文。[城墙和裂纹](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L47-L67) [阅读和光环](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L20-L37) [本体构造](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L113-L157)
- 档案馆开战时才会消费可用的旧档布点标记。旧档分支未能接管时，改查入口拓扑。两条路径都能在运行时放置梦魇城墙生成器。[前线点消费与回退](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L194) · [入口边布点](../../../raw/current/scripts/components/grottowarmanager.lua#L233-L263)
- 梦魇灯座在 `wild`、`dawn` 放出梦魇，回到 `calm` 时关闭、补员并处理仍在外的子体。[平静](../../../raw/current/scripts/prefabs/nightmarelight.lua#L82-L105) [放出阶段](../../../raw/current/scripts/prefabs/nightmarelight.lua#L124-L169)
- 两种方尖碑同名。`sanityrock` 查附近的清醒玩家，`insanityrock` 查疯狂玩家。方尖碑实体未休眠时，附近的女王火炬能抑制升起。[玩家筛选及火炬](../../../raw/current/scripts/prefabs/nightmarerock.lua#L124-L165) [两类工厂](../../../raw/current/scripts/prefabs/nightmarerock.lua#L252-L276)

## 梦魇城墙

`nightmaregrowth` 实显「梦魇城墙」。档案馆触发突破事件后，[[reference/components/grottowarmanager#关键接口|地底战争管理器]] 首次开战时布防，再请求梦魇相位切到 `wild`。旧图标记及普通入口拓扑都可产生城墙生成器，详见下文。[注册](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L262-L266) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348945-L348947) [档案馆事件](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L699) [开战](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L292)

墙有半径 1.1 的障碍物理，并设置负理智光环 `-SANITYAURA_SUPERHUGE`。其主模拟在创建时排零延时裂纹任务，成长也调用同一函数。每次该函数搜索 4 范围内带 `structure`、`tree` 或 `boulder` 标签的对象，仅对仍有效且可工作的目标调用 `Destroy`。清障结果走各目标自己的工作回调。裂纹有单槽引用，墙移除时显式移除仍有效的裂纹，读档保存并恢复它的朝向。墙本体没有常规作业组件，也没有靠梦魇换相直接结束的回调。[成长、清障与清理](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L42-L111) [工作完成调用](../../../raw/current/scripts/components/workable.lua#L73-L77) [主模拟组成](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L113-L160) [裂纹不持久化](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L177-L191)

每堵墙首次走检视状态或成功阅读时从当前世界进程的五段序列分配一段，后续沿用。普通检视也可经过状态函数分配段号。检视时装备带 `ancient_reader` 标签的物品才返回对应正文，装备来源见 [[reference/prefabs/hats-event|活动面具]]。墙单独保存段号，读档用恢复值更新模块序列的最大值。[分配与读取](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L17-L37) [检视动作词](../../../raw/current/scripts/actions.lua#L1215-L1225) [段号持久化](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L92-L111) [故事键](../../../raw/current/scripts/languages/chinese_s.po#L356084-L356107)

### 战线注册与构造

| 注册名 | 主模拟构造与职责 |
|---|---|
| `nightmaregrowth_spawner`（梦魇城墙生成器） | `spawner_fn` 排延时长墙任务并安装读档回调。旧档标记与入口拓扑均可在运行时生成它。[工厂与注册](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L194-L226) [注册表](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L262-L266) · [旧档选择](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L156) [拓扑选择](../../../raw/current/scripts/components/grottowarmanager.lua#L233-L263) |
| `retrofitted_grotterwar_homepoint` | `retrofit_home_fn` 向世界发 `ms_register_retrofitted_grotterwar_homepoint`。洞穴管理器记为单个中心引用。[构造与注册](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L245-L266) · [事件接收](../../../raw/current/scripts/components/grottowarmanager.lua#L347-L350) |
| `retrofitted_grotterwar_spawnpoint` | `retrofit_spawner_fn` 向世界发 `ms_register_retrofitted_grotterwar_spawnpoint`。洞穴管理器用实体为键登记到前线点表。[构造与注册](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L228-L266) · [事件接收](../../../raw/current/scripts/components/grottowarmanager.lua#L347-L350) |

三个内部注册都只建非联网 Transform 实体，主模拟才接入上述行为。简中精确 `STRINGS.NAMES` 键无条目，「梦魇城墙生成器」是职责描述。运行时生成器等待 2.5 秒加随机 0–3 秒，在原位生成墙、调用 `growfn`、震屏并移除自身。如果保存时生成器仍在等待，读档先恢复它的位置，随后 `SpawnerOnLoad` 直接生成墙并移除生成器，跳过延时成长与震屏。墙自身的零延时裂纹与清障任务仍会安排。[两条生成路径](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L194-L226) [延时参数](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L39-L43) [实体落点与读档](../../../raw/current/scripts/mainfunctions.lua#L464-L503) [空数据也可调用 Prefab 读档](../../../raw/current/scripts/entityscript.lua#L1987-L2022) [墙出厂任务](../../../raw/current/scripts/prefabs/nightmaregrowth.lua#L141-L157)

### 旧档战线标记

- **先写地图记录。** 档案馆的洞穴存档升级门槛为 `5.06`。主模拟载入旧图时，成功补地才由 `retrofit_moonmush` 写入七个前线点和一个中心点的坐标记录。补地失败只报失败，此布局没有标记记录。地图标记、地形空间和同次补建虫洞详见 [[reference/prefabs/cave-retrofit-teleporters#旧档门槛与地图记录|洞穴旧档补建虫洞]]。[旧档标记](../../../raw/current/scripts/savefileupgrades.lua#L1031-L1046) · [写记录](../../../raw/current/scripts/map/caves_retrofit_land.lua#L72-L110) [布置与失败](../../../raw/current/scripts/map/caves_retrofit_land.lua#L145-L175) · [全部八个位置](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3507-L3593)
- **载入时登记，开战时消费。** 洞穴主模拟先装 `grottowarmanager`。世界恢复实体记录时，两个工厂分别登记引用。未消费的点随实体入档，下次载入由工厂重新登记。华丽基座满足供电条件时安排 7 秒后发出 `ms_archivesbreached`，保存时的 `startwar` 标记可在读档恢复基座后重新进入定时门禁。管理器存读 `_enabled2`，自动开战只在未启用时布防，读回已开战的存档不会因开战事件再布一次。裂缝的运行行为见 [[reference/prefabs/nightmare-fissures#布局档案馆战线与旧档|梦魇裂缝的档案馆战线]]。[洞穴安装](../../../raw/current/scripts/prefabs/cave.lua#L518-L526) · [载入实体记录](../../../raw/current/scripts/gamelogic.lua#L579-L629) · [实体默认及保存门槛](../../../raw/current/scripts/entityscript.lua#L215-L224) [保存](../../../raw/current/scripts/mainfunctions.lua#L1112-L1132) · [供电与启战](../../../raw/current/scripts/prefabs/archive_props.lua#L790-L807) [定时](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L699) [基座读档](../../../raw/current/scripts/prefabs/archive_props.lua#L880-L901) · [布防门禁](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L292) [管理器存档](../../../raw/current/scripts/components/grottowarmanager.lua#L360-L371)
- **销毁旧点并原位换新。** 有登记表且中心引用有效时，管理器逐个检查前线点。有效点先取坐标并删除，再在原位创建生成器或 `fissure_grottowar`。计数从随机 1–3 起步，每消费一个有效点加一，除以 3 的余数为 0 时放生成器、为 1 时有 50% 的概率放生成器，其余放裂缝。裂缝的 `knownlocations` 记录中心为 `war_home`，各落点播放过渡并清场，最后在中心生成战线音效，删除中心与清空两类登记。进入这条分支即返回成功，即使表里的前线点当时都已失效也不会再走拓扑回退。[标记门槛、替换与销毁](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L177) · [裂缝挂载](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L576-L590)
- **入口拓扑回退。** 旧档分支无法满足登记表与有效中心条件时，管理器尝试入口拓扑。有多个 `GrottoWarEntrance` 时从拓扑表尾部取首个。普通新洞穴给 `MoonMushForest_entrance` 独立配置该标签，入口路径按故事深度不同的邻接边选点，要求找到可走且远离地洞的偏移后才落地。缺入口会报日志，单个点找不到偏移便跳过。正常新图的 `map/` 布置只找到入口标签接线，两个旧档点名的直接布置均来自 `retrofit_moonmush`，实际生成器在运行时由管理器创建。[新图房间入口](../../../raw/current/scripts/map/tasks/caves.lua#L320-L331) [入口房间标签](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L160-L182) · [节点与偏移](../../../raw/current/scripts/components/grottowarmanager.lua#L174-L231) [边线与生成](../../../raw/current/scripts/components/grottowarmanager.lua#L233-L270) · [旧档静态点](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3507-L3593)
- **旧档修补的清理名单。** 洞穴 `5.061` 升级另设 `retrofit_acientarchives_fixes`。组件初始化若找不到精确 ID 为 `AncientArchivesRetrofit:2:MoonMush` 的节点，会遍历全图直接移除仍有效的 `nightmaregrowth`、`nightmaregrowth_spawner` 和 `fissure_grottowar`。两种前线位置标记不在这份删除名单里。[修补标记](../../../raw/current/scripts/savefileupgrades.lua#L1069-L1079) · [拓扑判断和清理名单](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L795-L825) [实际删除](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L39-L49)

## 梦魇灯座

`nightmarelight` 实显「梦魇灯座」，例如放于 `sacred_barracks` 遗迹布局。主模拟读取世界梦魇相位，驱动灯光、光环及出怪。可见的辅助动画见 [[reference/prefabs/nightmarelightfx|梦魇灯座光源]]，全局周期见 [[reference/components/nightmareclock|梦魇时钟]]。[注册](../../../raw/current/scripts/prefabs/nightmarelight.lua#L300) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348950-L348952) [布局](../../../raw/current/scripts/map/static_layouts/sacred_barracks.lua#L551) [世界相位](../../../raw/current/scripts/components/worldstate.lua#L108-L114) [挂载与监听](../../../raw/current/scripts/prefabs/nightmarelight.lua#L265-L295)

| 梦魇相位 | 灯光目标半径与光环 | 子体处理 |
| --- | --- | --- |
| `calm`（未知相位也回退此档） | 0，光环 0 | 停出怪、启动补员。对巢外追踪子体清战斗目标、清固定表及共享概率表，调用已有生命组件的击杀方法。[平静与清理](../../../raw/current/scripts/prefabs/nightmarelight.lua#L63-L105) [未知回退](../../../raw/current/scripts/prefabs/nightmarelight.lua#L172-L177) |
| `warn` | 3，负小档 | 此分支调整声光和动画，未切换子体出怪或补员开关。[警告](../../../raw/current/scripts/prefabs/nightmarelight.lua#L107-L122) |
| `wild` | 6，负中档 | 启动放出，停止补员。[暴动](../../../raw/current/scripts/prefabs/nightmarelight.lua#L124-L148) |
| `dawn` | 3，负小档 | 仍启动放出，停止补员。[收束](../../../raw/current/scripts/prefabs/nightmarelight.lua#L150-L169) |

灯座未休眠时，换相延迟随机最多 2 秒，新的相位取消上一次待办。构造时直接应用相位，休眠中收到换相或带换相待办进入休眠也立即应用。默认巢池上限随机 1–2，放出间隔基础 1 个时段，补员基础 5 秒。世界设置可改这些调值。设为从不时初始巢内数为零，并关闭出怪与补员计时。[换相与休眠](../../../raw/current/scripts/prefabs/nightmarelight.lua#L172-L208) [巢池与世界设置](../../../raw/current/scripts/prefabs/nightmarelight.lua#L272-L289) [默认值](../../../raw/current/scripts/tuning.lua#L6096-L6100) [设置档](../../../raw/current/scripts/worldsettings_overrides.lua#L882-L927)

普通子体是爬行梦魇。放出时先判基础 35% 的少见子体分支，该分支才在梦魇尖喙和潜伏梦魇之间抉择。潜伏梦魇的条件基准是 40%，本世界裂隙池当前有暗影裂隙时改为 90%，用于少见子体内的第二次判定。[少见分支配置](../../../raw/current/scripts/prefabs/nightmarelight.lua#L282-L283) [生成器选择](../../../raw/current/scripts/components/childspawner.lua#L517-L529) [选择后求值](../../../raw/current/scripts/components/childspawner.lua#L547-L560) [少见子体二次判定](../../../raw/current/scripts/prefabs/nightmarelight.lua#L213-L220) [暗影池状态](../../../raw/current/scripts/components/riftspawner.lua#L316-L323) [基础概率](../../../raw/current/scripts/tuning.lua#L8416-L8417) [爬行译名](../../../raw/current/scripts/languages/chinese_s.po#L344565-L344567) [尖喙译名](../../../raw/current/scripts/languages/chinese_s.po#L348935-L348937) [潜伏译名](../../../raw/current/scripts/languages/chinese_s.po#L351615-L351617)

## 方尖碑的清醒与疯狂门禁

`sanityrock` 和 `insanityrock` 均实显「方尖碑」，例如同在 `atrium_hallway_two` 的遗迹房间布局。前者在范围内有 `IsSane()` 玩家时升起，后者改查 `IsInsane()`。两者都忽略带 `notarget` 的玩家。普通疯狂模式的底层状态在理智 ≤15% 转为疯狂、≥17.5% 转回，也会受强制状态影响。启悟与疯狂各有判定。[两注册和判定方向](../../../raw/current/scripts/prefabs/nightmarerock.lua#L252-L276) [清醒型译名](../../../raw/current/scripts/languages/chinese_s.po#L351755-L351757) [疯狂型译名](../../../raw/current/scripts/languages/chinese_s.po#L346885-L346887) [同房放置](../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/three.lua#L323-L334) [玩家条件](../../../raw/current/scripts/prefabs/nightmarerock.lua#L124-L154) [理智接口](../../../raw/current/scripts/components/sanity.lua#L138-L152) [理智分档](../../../raw/current/scripts/components/sanity.lua#L387-L403) [默认阈值](../../../raw/current/scripts/tuning.lua#L2195-L2196)

方尖碑每 0.2 秒检查，降态要求符合条件玩家距离小于 10 才排升起，升态用距离小于 11 维持。主模拟未休眠的方尖碑检测到 [[reference/prefabs/queen-torch|女王火炬]] 时，把待激活状态置为假。状态改变先排短延迟，再由状态图进入升起或下降，在动作开头改碰撞。普通降态仍挡物品，只有升态挡角色。升态且未处于小游戏隐藏态时，无平台的方尖碑还会登记共享寻路墙，降下、隐藏或删除时撤销自己的登记。[距离及间隔](../../../raw/current/scripts/prefabs/nightmarerock.lua#L15-L20) [执行与光源覆盖](../../../raw/current/scripts/prefabs/nightmarerock.lua#L109-L177) [火炬查找](../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) [火炬译名](../../../raw/current/scripts/languages/chinese_s.po#L351200-L351202) [碰撞](../../../raw/current/scripts/prefabs/nightmarerock.lua#L82-L107) [状态图切换](../../../raw/current/scripts/stategraphs/SGnightmarerock.lua#L14-L57) [共享寻路](../../../raw/current/scripts/prefabs/nightmarerock.lua#L25-L71) [移除](../../../raw/current/scripts/prefabs/nightmarerock.lua#L188-L191)

[[reference/prefabs/pigking|猪王]] 游戏启动会搜场地内两类方尖碑，请求隐藏。该状态去掉物品与角色挡碰，收起动画结束后隐藏实体。游戏的最后一只精英离场时发恢复请求，重新显形时清开近处再恢复激活检查。升降落点效果另见 [[reference/prefabs/sanity_raise|方尖碑的升降特效]]。[小游戏请求](../../../raw/current/scripts/prefabs/pigking.lua#L239-L265) [恢复时机](../../../raw/current/scripts/prefabs/pigking.lua#L699-L706) [请求、碰撞与清场](../../../raw/current/scripts/prefabs/nightmarerock.lua#L82-L107) [请求状态](../../../raw/current/scripts/prefabs/nightmarerock.lua#L179-L182) [收起与显形](../../../raw/current/scripts/stategraphs/SGnightmarerock.lua#L60-L117)

### 方尖碑外观

| 简中名 | `sanityrock` | `insanityrock` | 共享 build |
|---|---|---|---|
| 附魔之柱 | `sanityrock_fantasy` | `insanityrock_fantasy` | `sanityrock_fantasy` |
| 黑暗之柱 | `sanityrock_gothic` | `insanityrock_gothic` | `sanityrock_gothic` |

四项均为 `type = "item"`。两种宿主的回调都以 `blocker_sanity` 为默认 build，疯狂方尖碑的两个皮肤分别覆写到对应的清醒方尖碑皮肤 build。`sanityrock` 工厂将 `activeonsane` 设为 `true`，`insanityrock` 设为 `false`。升降触发条件见上文。[清醒宿主声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11316-L11335) [疯狂宿主声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7412-L7432) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L1724-L1728) [疯狂宿主名单](../../../raw/current/scripts/prefabskins.lua#L1137-L1141) [清醒宿主简中键](../../../raw/current/scripts/languages/chinese_s.po#L410615-L410622) [疯狂宿主简中键](../../../raw/current/scripts/languages/chinese_s.po#L402445-L402452) [换皮回调](../../../raw/current/scripts/prefabskin.lua#L1708-L1712) [宿主工厂](../../../raw/current/scripts/prefabs/nightmarerock.lua#L253-L276)

## 验证记录

- Steam build 26797476 源码审阅补入三个战线注册、旧档布局、开战消费、回退与存读。原四注册的 Lua 来源与 Steam build 26474873 相同，沿用原有机制证据并逐段复核译名和铭文。另核两类方尖碑皮肤的注册、共享 build 与简中键。
- 未核全地图布点、遗迹梦魇完整攻击与掉落支线、皮肤资源呈现、寻路与联网的引擎实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
