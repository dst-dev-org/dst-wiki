---
title: "蚁狮（antlion）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "绿洲沙漠的蚁狮随夏季干燥沙尘暴出场。普通贡品延缓怒气并可换奖，特定温档的暖石或热铃可请求开战。另查退战、死亡清单与秃鹫相关的留尸条件。"
aliases: ["antlion", "antlion_spawner", "antlioncorpse", "蚁狮", "蚁狮刷新", "蚁狮上贡", "蚁狮地陷", "蚁狮开战", "蚁狮掉落", "蚁狮尸体"]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/antlion.lua", "prefabs/antlion_spawner.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "map/layouts.lua", "map/rooms/forest/DLCrooms.lua", "map/tasks/dst_tasks_forestworld.lua", "components/sandstorms.lua", "components/trader.lua", "actions.lua", "componentactions.lua", "prefabs/heatrock.lua", "prefabs/dumbbells.lua", "components/tradable.lua", "components/worldsettingstimer.lua", "worldsettings_overrides.lua", "worldsettingsutil.lua", "components/sinkholespawner.lua", "standardcomponents.lua", "entityreplica.lua", "components/combat.lua", "components/lootdropper.lua", "components/health.lua", "components/corpsepersistmanager.lua", "prefabs/world.lua", "prefabs/forest.lua", "components/mutatedbuzzardmanager.lua", "components/migrationmanager.lua", "entityscript.lua", "stategraph.lua", "simutil.lua", "componentutil.lua", "stategraphs/commonstates.lua", "stategraphs/SGantlion.lua", "stategraphs/SGantlion_angry.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蚁狮（antlion）

## 快速判断

- 蚁狮是兼有上贡交互与战斗形态的生物。绿洲沙漠的生成点等到夏季干燥沙尘暴，再延时刷出本体。击杀登记在生成点，当年夏季结束后才清除击杀标记。 [沙尘暴条件](../../../raw/current/scripts/components/sandstorms.lua#L26-L49) · [生成点](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L6-L48) · [击杀登记](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L99-L104)
- 查平息地陷或换奖，看[上贡、奖品与怒气](#上贡奖品与怒气)。普通贡品改变怒气计时，温档 ≤1 或 ≥4 的暖石、热铃走战斗贡品分支。吞咽动画结束时请求开战，实体仍可存档且尚无 `combat` 才切图。 [贡品分流](../../../raw/current/scripts/prefabs/antlion.lua#L115-L154) · [请求时点](../../../raw/current/scripts/stategraphs/SGantlion.lua#L317-L343) · [切换门禁](../../../raw/current/scripts/prefabs/antlion.lua#L284-L314)
- 地陷由 `sinkholespawner` 启动，战斗图布置沙堡、沙刺。三种地形实体独立处理塌陷或出土结算，详见 [[reference/prefabs/antlion-terrain-hazards|蚁狮地陷、沙堡与沙刺]]。 [开袭](../../../raw/current/scripts/prefabs/antlion.lua#L166-L173) · [战斗布点](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L64-L111)

## 注册与构造

| 注册名 | 工厂与端分界 | 对象与关键初始化 |
|---|---|---|
| `antlion` | `fn` 注册。两端建联网实体、动画、小地图和半径 1.5 的障碍物物理。客户端在 pristine 后只监听战斗音乐状态，主模拟继续挂载组件。 | 简中名「蚁狮」，`STRINGS.NAMES.ANTLION`。初始是上贡图，战斗组件、战斗图和 Brain 进入战斗才装。 [注册](../../../raw/current/scripts/prefabs/antlion.lua#L500-L507) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L341420-L341422) · [两端与预复制](../../../raw/current/scripts/prefabs/antlion.lua#L401-L454) |
| `antlion_spawner` | `fn` 构造非联网 `CLASSIFIED` 生成点，挂 `timer` 与 `entitytracker`。 | 追踪当前蚁狮、在沙尘暴开关时启停生成延时，持久化 `spawned`／`killed`。 [工厂与注册](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L82-L109) · [存读档](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L51-L79) |
| `antlioncorpse` | 通用尸体工厂将 `creature = "antlion"` 拼成注册名，定义指定 `SGantlion_angry`，复用本体 bank／build。 | 附带尸体注册。显示名工厂沿用 `ANTLION`，正文以「蚁狮尸体」描述。尸体有独立的可燃性、负理智光环、战利品清单与衰败链。 [定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1314-L1323) · [拼名](../../../raw/current/scripts/prefabs/corpses.lua#L589) · [批量注册](../../../raw/current/scripts/prefabs/corpses.lua#L814-L815) · [工厂入口](../../../raw/current/scripts/prefabs/corpses.lua#L895-L901) · [显示名](../../../raw/current/scripts/prefabs/corpses.lua#L60-L63) · [尸体构造](../../../raw/current/scripts/prefabs/corpses.lua#L734-L768) |

## 关联机制导航

| 类型／对象 | 蚁狮如何使用 | 入口 |
|---|---|---|
| `inspectable` | 主模拟挂载。检查状态按剩余 `rage` 占上限的比例分档，战斗中直接给 `UNHAPPY`。 | [[reference/components/inspectable#关键接口|inspectable]] · [状态回调](../../../raw/current/scripts/prefabs/antlion.lua#L193-L208) · [挂载](../../../raw/current/scripts/prefabs/antlion.lua#L456-L459) |
| `trader` | 设置接收门禁和接收／拒绝回调，战斗关闭，退战恢复。 | [[reference/components/trader#关键接口|trader]] · [初始化](../../../raw/current/scripts/prefabs/antlion.lua#L461-L464) · [开战关闭](../../../raw/current/scripts/prefabs/antlion.lua#L312-L323) · [退战恢复](../../../raw/current/scripts/prefabs/antlion.lua#L357-L370) |
| `worldsettingstimer`、`sinkholespawner` | `rage` 用于地陷开袭，`wall_cd` 用于战斗招式。地陷组件处理目标和波次，塌陷在生成的 `antlion_sinkhole` 内执行。 | [[reference/components/worldsettingstimer#关键接口|worldsettingstimer]] · [[reference/components/sinkholespawner#关键接口|sinkholespawner]] · [[reference/prefabs/antlion-terrain-hazards#塌陷与修复|坑的三段结算]] · [挂载](../../../raw/current/scripts/prefabs/antlion.lua#L466-L472) |
| `lootdropper` | 从初始构造即配置死亡几率表及两次带权抽取，死亡的提交时点见下文。 | [[reference/components/lootdropper#关键接口|lootdropper]] · [配置](../../../raw/current/scripts/prefabs/antlion.lua#L473-L480) |
| `sleeper`、`freezable` | 默认睡眠测试返回 false、唤醒测试返回 true，睡眠和冻结均配置递减。冻结由 `MakeHugeFreezableCharacter` 加入，基础抗性 4。实体休眠回调另在开战时安装。 | [[reference/components/sleeper#关键接口|sleeper]] · [[reference/components/freezable#关键接口|freezable]] · [测试](../../../raw/current/scripts/prefabs/antlion.lua#L225-L231) · [挂载](../../../raw/current/scripts/prefabs/antlion.lua#L482-L489) · [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L370-L377) |
| `combat`、`health`、`sanityaura` | 仅战斗期间挂载。默认生命 6000、施法范围 15、中等负理智光环。血量归零后由状态图决定战利品提交与收尾。 | [[reference/components/combat#关键接口|combat]] · [[reference/components/health#关键接口|health]] · [[reference/components/sanityaura#关键接口|sanityaura]] · [战斗挂载](../../../raw/current/scripts/prefabs/antlion.lua#L296-L308) · [默认值](../../../raw/current/scripts/tuning.lua#L3285-L3295) |
| `burnable`、`propagator` | 开战由 `MakeLargeBurnableCharacter` 加入，退战一起移除。 | [[reference/components/burnable#关键接口|burnable]] · [[reference/components/propagator#关键接口|propagator]] · [helper](../../../raw/current/scripts/standardcomponents.lua#L277-L288) · [接入](../../../raw/current/scripts/prefabs/antlion.lua#L307-L314) · [清理](../../../raw/current/scripts/prefabs/antlion.lua#L369-L376) |
| `deathloothandler` | `DropDeathLoot` 首次提交时按需添加，标记已进入结算并存放留尸清单。 | [[reference/components/deathloothandler#entityscript-辅助方法|死亡辅助方法]] · [动态添加与提交](../../../raw/current/scripts/entityscript.lua#L2172-L2206) |
| Replica 与战斗音乐 | 主模拟预复制 `health`／`combat`，两者是可复制组件。两端以 `_isfighting` 切换本机距离检测与音乐事件。 | [预复制](../../../raw/current/scripts/prefabs/antlion.lua#L430-L454) · [复制登记](../../../raw/current/scripts/entityreplica.lua#L5-L15) · [音乐消费](../../../raw/current/scripts/prefabs/antlion.lua#L67-L99) |
| SG／Brain、资源 | 开战装战斗图和 Brain，退战卸 Brain 并恢复上贡图。`antlion` bank、`antlion_build`、`sand_splash` 符号覆盖、`antlion.png` 小地图图标供本体表现。 | [[reference/stategraphs/SGantlion|上贡状态图]] · [[reference/stategraphs/SGantlion_angry|战斗状态图]] · [[reference/mechanisms/ai/antlionbrain|蚁狮行为树]] · [切换](../../../raw/current/scripts/prefabs/antlion.lua#L310-L321) · [安装及资源](../../../raw/current/scripts/prefabs/antlion.lua#L401-L418) |

## 位置、生成与离场

1. 地表 `Lightning Bluff` 任务同时选用蚁狮房间和绿洲房间。蚁狮房间布置 `AntlionSpawningGround`，实际布局把生成点 `antlion_spawner` 放在原点。 [任务房间](../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L140-L152) · [房间装配](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L347-L369) · [布局](../../../raw/current/scripts/map/layouts.lua#L908-L915)
2. 沙尘暴组件在夏季且湿度、积雪均未超过零时激活。生成点首次看到本轮激活且 `spawned`、`killed` 均未标记时，先置 `spawned`。没有已追踪蚁狮才开 10～20 秒延时，计时到期在生成点放置 `antlion` 并送入 `enterworld`。沙尘暴关闭会取消待出场计时并清 `spawned`。击杀监听标 `killed` 并解除追踪，夏季结束才清 `killed`。 [风暴切换](../../../raw/current/scripts/components/sandstorms.lua#L26-L49) · [生成条件](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L6-L48) · [击杀处理](../../../raw/current/scripts/prefabs/antlion_spawner.lua#L99-L104)
3. 和平态监听风暴结束，先设 `persists = false`，实体休眠时直接移除，醒着时停止地陷并交给上贡图离场。战斗开始时注销该监听或取消待安装任务，退战时重装监听并立即复查风暴是否仍开。 [离场](../../../raw/current/scripts/prefabs/antlion.lua#L103-L113) · [初次与重装检查](../../../raw/current/scripts/prefabs/antlion.lua#L210-L221) · [注销](../../../raw/current/scripts/prefabs/antlion.lua#L284-L294) · [退战复查](../../../raw/current/scripts/prefabs/antlion.lua#L347-L384)

## 上贡、奖品与怒气

- **收取门禁。** `tradable` 选择 `GIVE`，主模拟 `trader:AbleToAccept` 拦住已禁用、已死、睡眠、忙碌等情形。`WantsToAccept` 再按蚁狮测试，须无待发奖、和平图尚未记录 `sg.mem.wantstofightdata`，且 `rocktribute > 0`。战斗贡品用普通 `PushEvent` 把 `onacceptfighttribute` 入队，和平图消费时才写该字段。若前一件贡品的事件还在队列中，接着请求交易仍按当时的忙碌、待发奖和贡值等门禁判断。一旦通过，原版默认先移除所收贡品再调 `onaccept`。若只是意愿测试没过，`GIVE` 动作仍可返回成功，此时 `AcceptGift` 返回 false 并请求拒绝动画。 [动作候选](../../../raw/current/scripts/componentactions.lua#L1869-L1877) · [动作返回](../../../raw/current/scripts/actions.lua#L2304-L2329) · [组件默认](../../../raw/current/scripts/components/trader.lua#L25-L38) · [收取链](../../../raw/current/scripts/components/trader.lua#L104-L163) · [蚁狮测试与入队请求](../../../raw/current/scripts/prefabs/antlion.lua#L115-L132) · [普通事件入口](../../../raw/current/scripts/entityscript.lua#L1330-L1348) · [状态图入队](../../../raw/current/scripts/stategraph.lua#L392-L399) · [队列消费](../../../raw/current/scripts/stategraph.lua#L473-L485) · [写入标记](../../../raw/current/scripts/stategraphs/SGantlion.lua#L106-L112)
- **战斗贡品。** [[reference/prefabs/heatrock#暖石何时切换温度档发热或制冷|暖石]] `heatrock` 和热铃 `dumbbell_heat` 具备 `rocktribute` 与 `currentTempRange`。当前温档 ≤1 发 `freeze`，≥4 发 `burn`，均提前结束收贡回调。吞咽动画完成后调用 `StartCombat`。只有 `persists` 仍为真且还没有 `combat` 才安装战斗组件与战斗图。吞咽中风暴结束会先关闭持久化，忙碌状态只记录待离场，之后即使收到吞咽完成事件也不会切图。成功切换后，还在射程且可成为目标的送礼者才会被尝试设为目标。只要传入送礼者，冻结会添加足够的冷量，热档会请求点燃并发战吼。 [暖石挂载](../../../raw/current/scripts/prefabs/heatrock.lua#L234-L255) · [热铃挂载](../../../raw/current/scripts/prefabs/dumbbells.lua#L580-L597) · [热铃注册](../../../raw/current/scripts/prefabs/dumbbells.lua#L640) · [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L345130-L345132) · [暖石名称](../../../raw/current/scripts/languages/chinese_s.po#L346515-L346517) · [温档分流](../../../raw/current/scripts/prefabs/antlion.lua#L121-L132) · [风暴事件](../../../raw/current/scripts/prefabs/antlion.lua#L210-L221) · [关持久化](../../../raw/current/scripts/prefabs/antlion.lua#L103-L113) · [离场请求](../../../raw/current/scripts/stategraphs/SGantlion.lua#L127-L133) · [开战门禁](../../../raw/current/scripts/prefabs/antlion.lua#L284-L314) · [实际目标与效果](../../../raw/current/scripts/prefabs/antlion.lua#L331-L344)
- **普通贡品。** `antliontrinket`（沙滩玩具）登记 `townportal_blueprint` 和 `antlionhat_blueprint`，`cotl_trinket` 登记 `turf_cotl_brick_blueprint`、`turf_cotl_gold_blueprint`、`cotl_tabernacle_level1_blueprint`。其余 `goldvalue > 0` 的普通贡品登记一枚 [[reference/prefabs/townportaltalisman|沙之石]]，其余只累计安抚。奖品在上贡图 `trinkettribute` 起第 80 帧生成并抛出，发完即清奖励及送礼者字段。 [谢礼分流](../../../raw/current/scripts/prefabs/antlion.lua#L134-L139) · [沙滩玩具名](../../../raw/current/scripts/languages/chinese_s.po#L341430-L341432) · [生成与清理](../../../raw/current/scripts/prefabs/antlion.lua#L175-L191) · [提交帧](../../../raw/current/scripts/stategraphs/SGantlion.lua#L286-L308)
- **默认计时。** 初始 `rage` 为 4.2 个世界日。普通贡品用 `rocktribute × 1/3` 个世界日增加累计时长和现行剩余时长，上限均为 6 个世界日。若无现行计时，则以累计时长新开。收贡立即叫停尚在排队的地陷；`rage` 到期尝试开袭，然后用累计时长的 0.8 倍重开，最短 1 个世界日。世界设置 `antliontribute = never` 禁用计时执行，旧档仍可能从 `sinkholespawner:OnLoad` 恢复已保存的待袭位置。 [收贡计时](../../../raw/current/scripts/prefabs/antlion.lua#L141-L154) · [到期回调](../../../raw/current/scripts/prefabs/antlion.lua#L166-L173) · [默认值](../../../raw/current/scripts/tuning.lua#L3329-L3337) · [设置](../../../raw/current/scripts/worldsettings_overrides.lua#L135-L165) · [禁用门禁](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L80) · [暂停判定](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100) · [队列恢复](../../../raw/current/scripts/components/sinkholespawner.lua#L266-L291)

## 战斗、退战与死亡结算

### 战斗切换与目标

- `StartCombat` 先切音乐标志，实体仍持久且尚无 `combat` 才挂战斗结构、禁用交易、暂停怒气并停止地陷。战斗组件以 3 秒为周期搜索最近的存活、可见玩家，距离须小于默认 15 单位。初次延时在 0 至 3 秒内随机，实体休眠会取消重选任务。候选与当前目标不同且无 `notarget` 时，回调的第二个返回值 `true` 使组件直接尝试 `SetTarget`。实际换人仍须通过目标有效性、仇恨许可与玩家 `hiding` 状态门禁。起手目标来自贡品，受击回调可尝试改为射程内的攻击者。受击时保留旧目标要同时满足三个条件。旧目标仍在射程内，旧目标的 `combat:IsRecentTarget(inst)` 命中当前目标或上次目标 GUID，旧目标的 `laststartattacktime`（缺失取 0）加 3 秒仍未早于当前时间。目标记录和计时独立，旧目标这次起手时可以瞄准别的实体。持续保留目标的 `KeepTargetFn` 另检查 `CanTarget` 与范围。 [切换](../../../raw/current/scripts/prefabs/antlion.lua#L284-L334) · [选择与保留](../../../raw/current/scripts/prefabs/antlion.lua#L237-L258) · [近期目标判断](../../../raw/current/scripts/components/combat.lua#L346-L348) · [起手刷新冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [冷却时间戳](../../../raw/current/scripts/components/combat.lua#L138-L140) · [搜寻范围](../../../raw/current/scripts/simutil.lua#L64-L81) · [存活判定](../../../raw/current/scripts/componentutil.lua#L7-L20) · [默认范围](../../../raw/current/scripts/tuning.lua#L3290) · [重选消费者](../../../raw/current/scripts/components/combat.lua#L248-L271) · [定时与休眠](../../../raw/current/scripts/components/combat.lua#L273-L292) · [提交目标](../../../raw/current/scripts/components/combat.lua#L471-L480)
- 醒着时由 [[reference/mechanisms/ai/antlionbrain#关键流程|行为树]] 请求吃石、施法或退战，[[reference/stategraphs/SGantlion_angry#沙堡与沙刺|战斗图]]决定具体动作。实体休眠时另走宿主任务：满血等 5 秒请求退战，受伤则每 2 秒请求恢复 200，满血后再等 10 秒。唤醒取消这条任务。完成退战时恢复交易、去掉战斗组件，`rage` 取原剩余与默认 1 日下限中的较小值重开。载入有生命组件数据的档案会预先装回战斗形态，旧 `rage` 计时按世界设置计时器迁移，加载阶段清 `wall_cd`。 [休眠回血](../../../raw/current/scripts/prefabs/antlion.lua#L260-L282) · [默认回血](../../../raw/current/scripts/tuning.lua#L3293-L3295) · [退战](../../../raw/current/scripts/prefabs/antlion.lua#L347-L384) · [加载](../../../raw/current/scripts/prefabs/antlion.lua#L386-L397) · [迁移](../../../raw/current/scripts/worldsettingsutil.lua#L132-L147)

### 死亡清单与留尸

- 符合提交条件时，共享表基础清单固定含懒人传送塔蓝图、刮地皮头盔蓝图、蚁狮雕塑草图各 1，沙之石 6、肉 4、石头 2。另有沙之石和石头各两项基础 50% 判定。两次饰品权重抽取可重复，`trinket_1`、`trinket_3`、`trinket_8`、`trinket_9` 权重各 2，`antliontrinket` 为 1。落地还会受掉落组件的燃烧转换等处理影响。 [几率表](../../../raw/current/scripts/prefabs/antlion.lua#L37-L61) · [饰品配置](../../../raw/current/scripts/prefabs/antlion.lua#L473-L480) · [权重抽法](../../../raw/current/scripts/components/lootdropper.lua#L87-L112) · [清单生成](../../../raw/current/scripts/components/lootdropper.lua#L186-L227) · [落地转换](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- **地表原版留尸资格。** 公共世界先装 `corpsepersistmanager`，地表再装 `mutatedbuzzardmanager` 并登记留尸判定。普通条件要求尸体管理器未达到容量、蚁狮未燃烧且不在海上。满足这些条件后，所在迁徙节点须有变异秃鹫种群，或附近有管理器追踪的秃鹫实体或飞影。默认距离为 25 单位，已进入 `INLIMBO` 的秃鹫实体会被跳过。通用门禁先要求图中有 `corpse`、没有 `nocorpse` 标记，再看 `forcecorpse` 这一强制分支。蚁狮战斗图提供 `corpse`，未安装裂隙前变异或月裂隙附身对应的状态。 [公共世界挂载](../../../raw/current/scripts/prefabs/world.lua#L594-L606) · [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L744-L748) · [世界调用组件后初始化](../../../raw/current/scripts/prefabs/world.lua#L335-L346) · [注册与具体条件](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L409) · [节点种群统计](../../../raw/current/scripts/components/migrationmanager.lua#L337-L351) · [近邻门禁](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L183-L197) · [距离配置](../../../raw/current/scripts/tuning.lua#L9094) · [容量门禁](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97) · [状态门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1487) · [通用判定顺序](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [蚁狮图接线](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L548-L554)
- **死亡结算。** `death` 第 42 帧若仍可存档，先设 `persists = false` 再调 `DropDeathLoot`。初判没有留尸资格时直接落地，有留尸资格时生成并暂存清单。仅初判符合留尸资格的个体可以因休眠强制切入 `corpse`，在第 42 帧前触发此路径会跳过清单生成。实际替换时重新判定资格，通过才生成 `antlioncorpse`，由它后续结算已有清单。替换复判失败时通用状态走侵蚀。完整分流见 [[reference/stategraphs/SGantlion_angry#死亡动作与留尸|战斗状态图的死亡动作与留尸]]。 [第 42 帧](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L236-L263) · [清单提交](../../../raw/current/scripts/entityscript.lua#L2188-L2206) · [休眠处理](../../../raw/current/scripts/components/health.lua#L561-L564) · [监听与即时切换](../../../raw/current/scripts/components/health.lua#L584-L609) · [复判与移交](../../../raw/current/scripts/componentutil.lua#L1546-L1585) · [复判失败](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2548) · [尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)

## 验证记录

- 源码审阅（2026-11-22 至 2026-11-23，Steam buildid 26474873）覆盖本体、生成点与尸体注册、上贡至作战的交接、地陷启停、战斗接线、定期重选和退战、清单与尸体替换。
- 未覆盖特殊节庆附加掉落、跨分片地陷预警的完整接收链或模组改变的留尸名单。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/antlion-terrain-hazards|蚁狮地陷、沙堡与沙刺]]
- [[reference/prefabs/pond-and-oasis#绿洲湖的充水与干涸|绿洲湖的季节变化]]

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
