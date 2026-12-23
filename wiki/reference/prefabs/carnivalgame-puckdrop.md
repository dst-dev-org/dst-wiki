---
title: "鸟房落球（carnivalgame_puckdrop_station）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版嘉年华小游戏部署包：投 carnival_gametoken 启动落球台，状态图按预设轨道逐次累计撞击分、落中格翻倍后按分逐张发 carnival_prizeticket；套装不堆叠、台体不可燃。"
aliases: ["carnivalgame_puckdrop_station", "carnivalgame_puckdrop_kit", "carnivalgame_puckdrop_kit_placer", "鸟房落球", "鸟房落球套装", "冰球推盘", "落球小游戏"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_puckdrop.lua", "prefabs/carnivalgame_common.lua", "stategraphs/SGcarnivalgame_puckdrop_station.lua", "prefabutil.lua", "components/deployable.lua", "components/lootdropper.lua", "brains/carnival_crowkidbrain.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸟房落球（carnivalgame_puckdrop_station）

## 快速判断

- 职责与适用：可部署的嘉年华小游戏台（`structure`／`carnivalgame_part`），由 `carnivalgame_common.lua` 的 `CarnivalStationFn` 与另两款小游戏共用同一主机框架；本页主体是落球台及其套装／预览。[carnivalgame_puckdrop.lua:255-257](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L255-L257)
- 优先使用：做小游戏台复用 [部署包共同口径](#部署包共同口径) 与 [minigame 生命周期](#得分判定与结算)；查射击／转盘同类台见 [[reference/prefabs/carnivalgame-shooting]]、[[reference/prefabs/carnivalgame-wheelspin]]。
- 重要副作用：每次开奖按 `_minigame_score` 逐张生成 `carnival_prizeticket` 并随机向 12 格内待发礼炮连锁一发；投入代币而非奖票启动。[carnivalgame_puckdrop.lua:131-134](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L131-L134)
- 修改边界：得分由状态图 timeline 写死，非物理模拟；台体不调用任何 `Make*Burnable`，套装的燃烧／返还走工厂默认。端／变体差异见[注册与构造](#注册与构造)。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_puckdrop_station` | `station_fn` → `CARNIVALGAME_COMMON.CarnivalStationFn(station_common_postinit, station_master_postinit)`；pristine 前建地板子实体与相机，master 段挂小游戏组件、workable、lootdropper | 唯一小游戏主机；`SetStateGraph("SGcarnivalgame_puckdrop_station")`、监听 `onbuilt`；文件实注册名，非文件名 `carnivalgame_puckdrop`。[carnivalgame_puckdrop.lua:241-257](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L241-L257) [carnivalgame_puckdrop.lua:203-239](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L203-L239) |
| `carnivalgame_puckdrop_kit` | `MakeDeployableKitItem` | 可部署套装；部署走 `DEPLOYMODE.CUSTOM` 回调，先过地图可部署与地面检查，再要求 4.25 半径内无 `carnivalgame_part`（见[部署包共同口径](#部署包共同口径)）。[carnivalgame_puckdrop.lua:256](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L256) [carnivalgame_puckdrop.lua:245-253](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L245-L253) |
| `carnivalgame_puckdrop_kit_placer` | `MakePlacer`，动画 `idle_off`，旋转 90 | 放置预览；创建地板子实体 `CreateFlooring` 并 `LinkEntity`。[carnivalgame_puckdrop.lua:257](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L257) [carnivalgame_puckdrop.lua:80-84](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L80-L84) |

`station_common_postinit` 设 bank/build/动画 `idle_off`、图标；`_camerafocus_dist_min/max = nil`，故激活时不启用相机聚焦；非专用服创建 `carnivalgame_puckdrop_floor` 地板子实体并随 `place` 动画同步。[carnivalgame_puckdrop.lua:186-201](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L186-L201) [carnivalgame_puckdrop.lua:22-84](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L22-L84)

## 部署包共同口径

本组三款小游戏共用本主章节；射击、转盘页只链接到此并写各自差异。`CarnivalStationFn` 与 `MakeDeployableKitItem` 是本批源码事实基准，与 B31 装饰页的[部署包共同口径](carnival-decor.md#部署包共同口径) 同源，但**堆叠与台体可燃两点结论相反**，见下表。

| 环节 | 已核验行为 | 证据 |
|---|---|---|
| 台体主机装配 | `CarnivalStationFn`：Transform／AnimState／SoundEmitter／Light／MiniMap／Network → `MakeObstaclePhysics(.5)` → `structure`／`birdblocker`／`carnivalgame_part` → `MakeSnowCoveredPristine` → 相机聚焦与音乐 → `common_postinit` → `SetPristine` → 主模拟加 `savedrotation`／`inspectable`／`trader`／`minigame`／`workable`(HAMMER，3 下)／`lootdropper` → `master_postinit`。**全程无 `Make*Burnable`，台体不可燃** | [carnivalgame_common.lua:251-313](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L251-L313) |
| 投币门禁 | `trader` 的 `AbleToAcceptTest` 只接受 `carnival_gametoken`，否则返回 `CARNIVALGAME_INVALID_ITEM`；`onaccept` 调 `minigame:Activate()`。奖品发放用 `carnival_prizeticket`，两物不可混 | [carnivalgame_common.lua:169-179](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L169-L179) [carnivalgame_puckdrop.lua:131-134](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L131-L134) |
| 套装包装配 | `MakeDeployableKitItem(name, prefab_to_deploy, bank, build, anim, assets, floatable_data, tags, burnable, deployable_data, stack_size, PostMasterSimfn)`：pristine 前 `MakeInventoryPhysics` → bank/build/anim → `floatable_data` 非空即 `MakeInventoryFloatable` → 恒加 `deploykititem` → `custom_candeploy_fn`；主模拟 `burnable` 非空即 `MakeSmallBurnable(inst)`＋`MakeSmallPropagator(inst)`（**不读时长、不传 structure**）→ `fuel` 组件取 `burnable.fuelvalue` → deployable → `MakeHauntableLaunch` → `OnSave/OnLoad` | [prefabutil.lua:76-176](../../../raw/current/scripts/prefabutil.lua#L76-L176) |
| 本组实际部署门禁 | 三款包都把 `deployable_data.deploymode` 设为 `DEPLOYMODE.CUSTOM`，由 `Deployable:CanDeploy` 把 `(inst, pt, mouseover, deployer, rot)` 转给 `custom_candeploy_fn`；落球与转盘的回调先调 `CanDeployAtPoint`＋`IsAboveGroundAtPoint`，再要求 `CountEntities(落点, 4.25, {"carnivalgame_part"}) == 0`。射击是例外：7 靶点与按钮点各查半径 3、站台点查半径 4（见射击页），**不是统一的 4.25** | [deployable.lua:104-129](../../../raw/current/scripts/components/deployable.lua#L104-L129) [carnivalgame_puckdrop.lua:245-253](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L245-L253) [carnivalgame_wheelspin.lua:377-385](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L377-L385) [carnivalgame_shooting.lua:613-635](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L613-L635) |
| 堆叠 | 三页调用只到第 10 参 `deployable_data`，**第 11 参 `stack_size` 不传** → 不加 `stackable` → **套装不堆叠**。与 B31 装饰页传 `STACK_SIZE_LARGEITEM`（10）相反 | [carnivalgame_puckdrop.lua:256](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L256) [prefabutil.lua:132-135](../../../raw/current/scripts/prefabutil.lua#L132-L135) |
| 燃料与漂浮 | `floatable_data={size="med",scale=0.77}` 非空 → 落水漂浮、跳过 `SetSinks(true)`；`burnable.fuelvalue` = `MED_FUEL`（本页与转盘；射击为 `LARGE_FUEL`）只给包挂 `fuel` 组件，**不是燃烧时长**——`MakeSmallBurnable(inst)` 未传时长，烧 10 秒 | [tuning.lua:1685-1687](../../../raw/current/scripts/tuning.lua#L1685-L1687) [standardcomponents.lua:166-173](../../../raw/current/scripts/standardcomponents.lua#L166-L173) |
| 烧毁 | 套装 `MakeSmallBurnable` 未传 `structure` → `DefaultBurntFn`：先判是否海面，仅陆地掉 1 `ash` 后 `Remove()`，**不加 `burnt` 标签**；`BURNT_HAMMER_LOOT_PERCENT`(0.25) 与 40% 木炭分支不可达。台体本身不可燃，无此流程 | [standardcomponents.lua:166-173](../../../raw/current/scripts/standardcomponents.lua#L166-L173) [carnivalgame_common.lua:251-313](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L251-L313) |
| 拆除返还 | `onhammered`：播 `collapse_small` 并 `SetMaterial("wood")` → `lootdropper:DropLoot()` → `Remove()`。`lootdropper` 构造即 `droprecipeloot=true`（无显式 `loot` 也取配方）；`AllRecipes[台体]` 命中 `DeconstructRecipe("<台体>",{<同款套装>×1})`，按 `ceil(1 × HAMMER_LOOT_PERCENT 0.5)` = 1 返还。拆解杖走配方百分比分支，目标无 `finiteuses`／`fueled`／`armor`，按 1.0 全额返 1 套装 | [carnivalgame_common.lua:33-41](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L33-L41) [lootdropper.lua:14](../../../raw/current/scripts/components/lootdropper.lua#L14) [lootdropper.lua:242-249](../../../raw/current/scripts/components/lootdropper.lua#L242-L249) [lootdropper.lua:134-147](../../../raw/current/scripts/components/lootdropper.lua#L134-L147) [recipes.lua:1607](../../../raw/current/scripts/recipes.lua#L1607) [tuning.lua:155](../../../raw/current/scripts/tuning.lua#L155) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：minigame` | `SetUpMinigameComponent` 注册激活／关闭回调、`gametype="carnivalgame"`；激活态由 `_minigametask` 判定 | 仅主模拟；`_game_duration=30`；`_turnon_time` 默认 1.5（本页未覆写，沿用 common），shooting 覆写 1、wheelspin 覆写 0.75 | [[reference/components/minigame]] [carnivalgame_common.lua:222-238](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L222-L238) |
| `组件：trader` | 投 `carnival_gametoken` → `Activate()`，激活中禁用、关闭后恢复 | 主模拟 | [[reference/components/trader]] [carnivalgame_common.lua:122-125](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L122-L125) |
| `组件：activatable` | `station_OnPress` 在游戏进行中调 `PickCurrentDoor`（停门），`quickaction=true` | 主模拟 | [carnivalgame_puckdrop.lua:174-180](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L174-L180) |
| `SG：SGcarnivalgame_puckdrop_station` | `place`／`idle_off`／`turn_on`／`cycle_doors`／`drop_ball`／`play_doorN_gameM`／`gameover`／`spawn_rewards(_x2)`／`no_rewards`／`turn_off` | 主模拟装配；客户端随动画复制 | [SGcarnivalgame_puckdrop_station.lua](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L6-L104) |
| `API：ScorePoints／ActivateRandomCannon` | 撞击分在 SG timeline 直接累加，不走 `ScorePoints`；开炮只在 `spawnticket` 发生 | 主模拟 | [carnivalgame_common.lua:185-198](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L198) |
| `关联 Prefab：carnival_prizeticket／carnivalcannon` | 逐张发奖票；`ActivateRandomCannon` 随机点 12 格内 `carnivalcannon`+`inactive` 一发 | 开奖时序内 | [[reference/prefabs/carnival-tokens]] [carnivalgame_common.lua:185-192](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L192) |
| `资源：carnivalgame_puckdrop_station／_floor` | bank/build 与地板子实体 anim，均为原版动画包 | 客户端表现 | [carnivalgame_puckdrop.lua:5-20](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L5-L20) |

## 得分判定与结算

> 三段共用 `carnivalgame_common.lua` 的生命周期：`Activate` → `OnActivateGame` → `_turnon_time` 后 `SetIsPlaying`+`OnStartPlaying` → 每 0.1 秒 `UpdateGameFn` → 到时或 `FlagGameComplete` → `SetIsOutro`+`RemoveGameItems`+`OnStopPlaying` → 延时 `SpawnRewards` → 延时 `Deactivate`+`OnDeactivateGame`。[carnivalgame_common.lua:50-144](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L50-L144)

1. **选门与出球**：`OnStartPlaying` 随机 `_current_game = math.random(5)`，并设 `_inactive_timeout` = `CARNIVALGAME_PUCKDROP_INACTIVE_TIMEOUT_MIN`(3) + `random()×VAR`(2) 秒；SG `cycle_doors` 在 1–3 号门间循环，玩家按键（`station_OnPress`）或超时回调 `PickCurrentDoor` 取消该任务，SG 转 `drop_ball` → `play_doorN_gameM`。[carnivalgame_puckdrop.lua:93-114](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L93-L114) [SGcarnivalgame_puckdrop_station.lua:38-84](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L38-L84)
2. **计分**：每个 `play_doorN_gameM` 的 timeline 用 `HitBumpper` 每次给 `_minigame_score+1`，`HitRubberBand`／`HitPeg`／`HitFrame`／`HitLand` 只播音效不加分。`HitLand` 所在帧仅按落点播放落点音效（三元两分支同音），不写也不改中奖格；中奖格由 `AddPlayState` 传入的预设 `landing_bucket` 在该轨道状态 `onenter` 时写入 `sg.mem.landing_bucket`（1 左／2 中／3 右），`gameover` 结算读该值判断是否翻倍。共 3 门 × 5 局 = 15 条预设轨道，分值写死。[SGcarnivalgame_puckdrop_station.lua:161-202](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L161-L202) [SGcarnivalgame_puckdrop_station.lua:86-104](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L86-L104) [SGcarnivalgame_puckdrop_station.lua:211-297](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L211-L297)
3. **翻倍与发奖**：`gameover` 中 `_minigame_score==0` 走 `no_rewards`；落点为中格（2）时 `_minigame_score` 翻倍。`SpawnRewards` 从动画长度 +0.1 秒起，按最终分每张隔 0.25 秒生成 1 个 `carnival_prizeticket` 并随机开一炮。[SGcarnivalgame_puckdrop_station.lua:86-104](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L86-L104) [carnivalgame_puckdrop.lua:136-146](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L136-L146)

`OnStopPlaying` 返回 0.5 秒延时进入开奖；围观／参与／观战半径基于 `CARNIVALGAME_PUCKDROP_ARENA_RADIUS`(6)。本页在 `station_master_postinit` 写 `inst.components.minigame._spectator_rewards_score = 14`，这是写在 minigame **组件**上的设置值：当前消费者小乌鸦脑 `OnEndOfGame` 拿到的是**站体实体**，读的是实体字段 `minigame._spectator_rewards_score`（该字段缺失时取 16），并在命中后排 0.5–1 秒延时抛奖票。scripts 下该字段仅三处匹配（本页写入、转盘写入、消费者读取），故 14 未被当前消费者读取，原版生效阈值仍是 16；此外还有 `score > 5` 且随机命中参与者幸运概率的独立抛票路径。经实体字段读取 `_minigame_score` 与 `minigame.components.minigame.participator_dist`，可确认消费者手中的 `minigame` 是站体实体而非组件。[carnivalgame_puckdrop.lua:120-129](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L120-L129) [carnivalgame_puckdrop.lua:209-215](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L209-L215) [carnival_crowkidbrain.lua:182-213](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L213) [tuning.lua:5989-5991](../../../raw/current/scripts/tuning.lua#L5989-L5991)

## 常见陷阱与限制

- **文件名≠注册名**：文件 `carnivalgame_puckdrop.lua` 不注册 `carnivalgame_puckdrop`；首参为 `carnivalgame_puckdrop_station`，另有 `_kit`／`_kit_placer`。检索三款小游戏时勿以文件名当注册名。[carnivalgame_puckdrop.lua:255-257](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L255-L257)
- **激活动词是复用遗留**：`GetActivateVerb` 返回 `"WHEELSPIN_STOP"`（复制自转盘），po 中该键译文为「按」；不是落球专用动词。[carnivalgame_puckdrop.lua:182-184](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L182-L184)
- **得分不经 `ScorePoints`**：撞击分由 SG timeline 直接累加，故不会触发 `ScorePoints` 内的随机开炮；开炮只在 `spawnticket` 发生。改计分入口时需同步此差异。[SGcarnivalgame_puckdrop_station.lua:198](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L198) [carnivalgame_common.lua:194-198](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L194-L198)
- **台体不可燃、套装不堆叠**：与 B31 装饰页相反，见[部署包共同口径](#部署包共同口径)；勿套用装饰页的堆叠 10／结构燃烧结论。
- `test_scores=nil` 使 `PrintTestScores` 为死代码，`HitLand` 的三元两分支播同一音效；属原版遗留，不作为可配置行为。[SGcarnivalgame_puckdrop_station.lua:157-159](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L157-L159) [SGcarnivalgame_puckdrop_station.lua:202](../../../raw/current/scripts/stategraphs/SGcarnivalgame_puckdrop_station.lua#L202)

## 验证记录

- 源码审阅：2026-11-18，`steam-buildid:26474873`：核验三注册、共享工厂与生命周期、SG 计分与翻倍、投币门禁、拆除返还与燃烧分族。
- 未覆盖项：小乌鸦幸运聚合公式未实测、`carnivalcannon` 连锁的目标筛选细节、SG 15 条 timeline 逐帧分值未逐条累加复核；观众奖励字段读写位置已按源码核对（见[得分判定与结算](#得分判定与结算)末段）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
