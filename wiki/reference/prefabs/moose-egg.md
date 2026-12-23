---
title: "麋鹿鹅蛋与空巢（mooseegg）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "查地图筑巢点的春季抽选、靠近和等候到期两路生成，以及麋鹿鹅蛋的锤击、孵化和空巢。"
aliases: ["mooseegg", "麋鹿鹅蛋", "麋鹿鹅巢", "麋鹿鹅蛋怎么孵化", "麋鹿鹅蛋锤击", "麋鹿鹅蛋电击", "麋鹿鹅蛋多久孵化", "moose_nesting_ground", "麋鹿鹅筑巢点"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mooseegg.lua", "stategraphs/SGmooseegg.lua", "stategraphs/SGmoose.lua", "components/moosespawner.lua", "components/workable.lua", "components/inventory.lua", "components/guardian.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po", "prefablist.lua", "prefabs/forest.lua", "components/playerprox.lua", "components/timer.lua", "components/sinkholespawner.lua", "map/tasksets/forest.lua", "map/layouts.lua", "map/static_layouts/moose_nest.lua", "map/tasks/dst_tasks_forestworld.lua", "map/rooms/forest/giants.lua", "map/graphnode.lua", "map/forest_map.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "util.lua", "prefabs/moose.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅蛋与空巢（mooseegg）

## 快速判断

- 已初始化的蛋默认两天开始开裂。待孵时有 4 点锤击工作量，可提前敲裂。自然开裂后若仍处于动画且工作量有剩，锤击仍可结算。锤击回调会尝试电击带战斗组件且未通过绝缘检查的操作者。[计时与锤击](../../../raw/current/scripts/prefabs/mooseegg.lua#L13-L16)、[受击和开裂](../../../raw/current/scripts/prefabs/mooseegg.lua#L56-L88)、[基础设定](../../../raw/current/scripts/tuning.lua#L2434-L2436)、[开裂、孵化动画](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L120-L170)
- `mooseegg` 会在不同状态显示麋鹿鹅蛋或麋鹿鹅巢。查成年麋鹿鹅从哪里来，见[地图筑巢点](#地图筑巢点) `moose_nesting_ground`。[两个工厂](../../../raw/current/scripts/prefabs/mooseegg.lua#L229-L230)、[空巢状态](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L93-L102)

## 孵化、锤击与空巢

| 阶段 | 显示名称 | 源码依据 |
|---|---|---|
| 有蛋的 `mooseegg` | 麋鹿鹅蛋 | 命名组件轮取 `MOOSEEGG1`、`MOOSEEGG2`，两者简中相同。[工厂命名](../../../raw/current/scripts/prefabs/mooseegg.lua#L143-L146)、[两译名](../../../raw/current/scripts/languages/chinese_s.po#L348685-L348692) |
| 孵化后同一实体 | 麋鹿鹅巢 | 空巢换 `MOOSENEST1`、`MOOSENEST2` 名称池并移除可锤击组件，显示名由定期命名任务刷新。[空巢状态](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L93-L102)、[命名间隔](../../../raw/current/scripts/prefabs/mooseegg.lua#L143-L146)、[两译名](../../../raw/current/scripts/languages/chinese_s.po#L348695-L348702) |

蛋由成年体产卵动作或[地图筑巢点](#地图筑巢点)的到期分支生成，两条路径各自初始化蛋并登记双向引用 `egg`／`mother`。[产卵](../../../raw/current/scripts/stategraphs/SGmoose.lua#L398-L410)、[到期生成](../../../raw/current/scripts/components/moosespawner.lua#L64-L82)

产卵完成后走落地、待孵。待孵状态挂锤击。每次有效工作先结算受击回调，未绝缘时向操作者申请基础 10 点电属性攻击。绝缘检查可读取装备和外部绝缘状态。自然计时只切到开裂，按自然流程要到空巢才拆掉锤击组件。若仍留在自然开裂或孵化动画且锤击可执行，敲尽工作量会再次进入开裂、停止原计时并立即移除锤击组件。卵起初带 `lightningrod` 标签，当前卵状态图的雷击触发开裂入口是注释。[待孵](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L43-L82)、[受击与完工](../../../raw/current/scripts/prefabs/mooseegg.lua#L56-L88)、[绝缘检查](../../../raw/current/scripts/components/inventory.lua#L759-L771)、[回调顺序](../../../raw/current/scripts/components/workable.lua#L145-L166)、[有效工作](../../../raw/current/scripts/components/workable.lua#L92-L94)、[锤击动作](../../../raw/current/scripts/actions.lua#L1781-L1786)、[动作门禁](../../../raw/current/scripts/actions.lua#L1694-L1699)、[动作提交](../../../raw/current/scripts/actions.lua#L1733-L1736)、[雷标签](../../../raw/current/scripts/prefabs/mooseegg.lua#L104-L113)、[雷击注释](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L5-L12)、[开裂和孵化](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L120-L170)、[进入空巢](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L93-L102)

每次执行孵化放崽函数，默认安排五只[[reference/prefabs/mossling#孵化发怒与目标|麋鹿鹅幼崽]]逐只生成，间隔 0.2 秒。结束时若还能追踪母体，将这只母体登记为守护者，监听其死亡和移除，并给召唤值加 1（受上限约束）。瞬移至高处并滑翔的回调属于组件新建守护者时的流程。找不到母体引用时走守护者死亡处理。读档时有蛋且保留计时则回待孵，有蛋但计时不存在则开裂。无蛋留空巢。旧档的 `EggHatched` 标记也参与选择。[生成和分支](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L14-L39)、[数量](../../../raw/current/scripts/tuning.lua#L2434)、[登记和召唤值](../../../raw/current/scripts/components/guardian.lua#L29-L59)、[现有与新建守护者](../../../raw/current/scripts/components/guardian.lua#L93-L116)、[滑翔及母亡处理](../../../raw/current/scripts/prefabs/mooseegg.lua#L18-L37)、[读档](../../../raw/current/scripts/prefabs/mooseegg.lua#L39-L54)

## 地图筑巢点

`moose_nesting_ground` 随 `prefabs/mooseegg.lua` 加载，由同文件的 `nesting_ground_fn` 独立注册。两端构建 `nesting_ground` 贴地背景动画，主模拟挂 `timer` 和 `playerprox`。此处的「麋鹿鹅筑巢点」是描述名，同版简中 `STRINGS.NAMES.MOOSE_NESTING_GROUND` 查询为空，工厂也没有挂检查或动态命名组件。其 `antlion_sinkhole_blocker` 标签会让沙坑生成器排除附近符合查询范围的候选落点。[加载项](../../../raw/current/scripts/prefablist.lua#L823)、[工厂与资源](../../../raw/current/scripts/prefabs/mooseegg.lua#L162-L165)、[构造与注册](../../../raw/current/scripts/prefabs/mooseegg.lua#L192-L230)、[沙坑选点](../../../raw/current/scripts/components/sinkholespawner.lua#L142-L155)

- **地表布点。** 默认地表任务集配置 `MooseNest` 静态布局。其对象表含 `moose_nesting_ground` 和 `pond` 各 1 项、`berrybush` 5 项、`berrybush_juicy` 3 项、`carrot_planted` 3 项和 `randomtree` 5 项。抽到可选任务 `MooseBreedingTask` 时，另用 `MooseGooseBreedingGrounds` 房间，房间 `countprefabs` 配置四个筑巢点。两者都是生成配置，成功放置的实体写入 `save.ents`，世界实例化时再按记录生成。[任务集](../../../raw/current/scripts/map/tasksets/forest.lua#L2-L53)、[布局定义](../../../raw/current/scripts/map/layouts.lua#L891-L897)、[布局对象](../../../raw/current/scripts/map/static_layouts/moose_nest.lua#L62-L261)、[繁殖区任务](../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L288-L297)、[房间配额](../../../raw/current/scripts/map/rooms/forest/giants.lua#L3-L12)、[布局与房间放置](../../../raw/current/scripts/map/graphnode.lua#L238-L269)、[房间数量分支](../../../raw/current/scripts/map/graphnode.lua#L360-L415)、[落盘](../../../raw/current/scripts/map/forest_map.lua#L986)、[实例化](../../../raw/current/scripts/gamelogic.lua#L613-L621)
- **春季抽选。** 地表 `moosespawner` 收到 `isspring` 变真且 `cycles > NO_BOSS_TIME` 时，从当前 `Ents` 内按注册名找筑巢点，无放回抽取 `ceil(点数 × MOOSE_DENSITY)` 个。默认门槛是 `cycles > 26`，密度 0.5。中选点启动 8–24 个时间段的 `CallMoose`（默认 240–720 秒）并置 `mooseIncoming` 为真。计时由季节状态变化启动，首领日数门槛也在该回调内检查。[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L655-L661)、[定点与抽选](../../../raw/current/scripts/components/moosespawner.lua#L31-L41)、[排程](../../../raw/current/scripts/components/moosespawner.lua#L84-L106)、[抽样](../../../raw/current/scripts/util.lua#L299-L310)、[日数](../../../raw/current/scripts/tuning.lua#L3051)、[密度](../../../raw/current/scripts/tuning.lua#L6033)、[时段](../../../raw/current/scripts/tuning.lua#L19-L20)
- **靠近与到期。** 近／远阈值为 15／20。`playerprox` 由远转近时，若 `mooseIncoming` 为真，先清标记，在点位上方 30 生成成年体进入 `glide`，启动成年体 4–8 个时间段的 `WantsToLayEgg` 后取消点上的 `CallMoose`。季节排程本身只置标记和计时，近距回调仍由近远状态转换触发。`CallMoose` 先从计时表移除再发 `timerdone`，点位回调按计时名执行，清标记，在该点摆蛋，在距蛋约 4 的可行偏移处生成母体（无偏移时用蛋的坐标），登记双向引用后初始化蛋。成年体的产卵动作及守护见 [[reference/prefabs/moose#春季生成与守护者|麋鹿鹅]]。[近距与到期回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L167-L180)、[阈值](../../../raw/current/scripts/prefabs/mooseegg.lua#L215-L221)、[近距组件](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[组件默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[计时结束](../../../raw/current/scripts/components/timer.lua#L31-L34)、[两路生成](../../../raw/current/scripts/components/moosespawner.lua#L51-L82)
- **跨季与存档。** 生成后地图点继续保留，下一次符合门槛的入春重新从现存点抽选。离春回调不取消点上仍在等候的 `CallMoose`，到期入口本身只检查计时名。成年体按自己的离场流程处理。点位存档分别保存 `mooseIncoming` 和各计时的剩余时间、暂停状态及初始时间，读档还原这两份数据。`_seasonalnests` 是调度组件内的临时抽选结果。移除筑巢点会取消该实体的待执行任务，`playerprox` 也会停止。[季节回调与临时表](../../../raw/current/scripts/components/moosespawner.lua#L21-L25)、[抽选与调度](../../../raw/current/scripts/components/moosespawner.lua#L84-L108)、[筑巢点计时入口及存读档](../../../raw/current/scripts/prefabs/mooseegg.lua#L167-L190)、[成年体离场](../../../raw/current/scripts/prefabs/moose.lua#L85-L96)、[实体恢复](../../../raw/current/scripts/mainfunctions.lua#L464-L474)、[计时存读档](../../../raw/current/scripts/components/timer.lua#L122-L142)、[移除](../../../raw/current/scripts/entityscript.lua#L1747-L1759)、[近距任务清理](../../../raw/current/scripts/components/playerprox.lua#L204-L222)

## 验证记录

- 以 Steam build 26474873 核对卵注册、动态名称、生成来源、锤击或计时开裂与幼崽数量。相关视觉表现见 [[reference/prefabs/moose_nest_fx_idle]]。
- 以 Steam build 26797476 核对地图筑巢点的注册、布点、季节抽选、生成触发及存读档。`MOOSEEGG1`／`MOOSEEGG2` 和 `MOOSENEST1`／`MOOSENEST2` 的简中值与原核验版本一致。[蛋名称键](../../../raw/current/scripts/languages/chinese_s.po#L348685-L348692)、[空巢名称键](../../../raw/current/scripts/languages/chinese_s.po#L348695-L348702)
- 未覆盖幼崽战斗、绝缘装备全集或各地形的筑巢点数量。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
