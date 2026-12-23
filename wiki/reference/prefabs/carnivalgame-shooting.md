---
title: "保卫鸟巢（carnivalgame_shooting_station）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版嘉年华小游戏部署包：投 carnival_gametoken 启动射击台，按瞄准表选角发射弹丸，命中敌靶加分、误击友靶本轮判负，结束按分逐张发 carnival_prizeticket。"
aliases: ["carnivalgame_shooting_station", "carnivalgame_shooting_target", "carnivalgame_shooting_projectile", "carnivalgame_shooting_button", "carnivalgame_shooting_kit", "carnivalgame_shooting_kit_placer", "保卫鸟巢", "射击小游戏"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_shooting.lua", "prefabs/carnivalgame_common.lua", "components/carnivalgameshooter.lua", "entityscript.lua", "stategraphs/SGcarnivalgame_shooting_target.lua", "stategraphs/SGcarnivalgame_shooting_button.lua", "recipes.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 保卫鸟巢（carnivalgame_shooting_station）

## 快速判断

- 职责与适用：由 `carnivalgame_common.lua` 的 `CarnivalStationFn` 构建的射击小游戏主机（`structure`／`carnivalgame_part`），挂 `carnivalgameshooter` 做瞄准发射；本页只述宿主侧接线与判定，组件内部见 [[reference/components/carnivalgameshooter]]。[carnivalgame_shooting.lua:609-611](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L609-L611)
- 优先使用：判定与回合见[射击判定与结算](#射击判定与结算)；部署包、门禁与返还复用 [[reference/prefabs/carnivalgame-puckdrop#部署包共同口径]]，本页差异见[注册与构造](#注册与构造)。
- 重要副作用：弹丸命中回调向站台推 `onshothit`，站台在落点半径 2 内按当时的敌友集合逐个推命中事件；一次落点可命中多个候选，清完敌靶或命中友靶的当次回调只立即结束当前回合并清空候选集合（后续候选复查失败而跳过），下一轮依胜负分别延时 1／3 秒后才由 `DoNextRound` 开始，并非立即切换；已加分保留；开奖逐张发 `carnival_prizeticket`。[carnivalgame_shooting.lua:451-482](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L451-L482) [carnivalgame_shooting.lua:288-317](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L288-L317)
- 修改边界：第 3 轮起混入友靶；瞄准表摆动、弹丸内部参数归组件页；台体不可燃、套装不堆叠（[共同口径](carnivalgame-puckdrop.md#部署包共同口径)）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_shooting_station` | `station_fn` → `CarnivalStationFn(station_common_postinit, station_master_postinit)` | 小游戏主机；文件 `return` 顺序为靶→弹丸→站→按钮→套装→预览，站体是第 3 个 `Prefab`。[carnivalgame_shooting.lua:875-880](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L875-L880) [carnivalgame_shooting.lua:609-611](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L609-L611) |
| `carnivalgame_shooting_target` | `targetfn`；master 加 `inspectable` + `SGcarnivalgame_shooting_target` | 7 个靶由站台 `objectspawner` 生成，非 kit 直接部署；带 `carnivalgame_target`／`carnivalgame_part`。[carnivalgame_shooting.lua:875](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L875) [carnivalgame_shooting.lua:751-791](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L751-L791) |
| `carnivalgame_shooting_button` | `button_fn`；master 加 `activatable` + `SGcarnivalgame_shooting_button`，`persists=false` | 站台内生成后 SetParent，不独立部署；按事件 `carnivalgame_shooting_shoot`。[carnivalgame_shooting.lua:878](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L878) [carnivalgame_shooting.lua:692-738](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L692-L738) |
| `carnivalgame_shooting_projectile` | `projectilefn`；`complexprojectile` 弹丸，`persists=false` | 由组件 `Shoot()` 生成，落点与弹道由组件换算；prefab 默认 HorizontalSpeed 15／Gravity -35，`Shoot()` 发射时覆盖为 20／-40（见组件页）。[carnivalgame_shooting.lua:876](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L876) [carnivalgame_shooting.lua:814-873](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L814-L873) |
| `carnivalgame_shooting_kit` | `MakeDeployableKitItem` | 套装；`fuelvalue=TUNING.LARGE_FUEL`（另两款为 `MED_FUEL`），仍不堆叠。[carnivalgame_shooting.lua:879](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L879) |
| `carnivalgame_shooting_kit_placer` | `MakePlacer`，旋转 180、`"eight"`、`placerdecor` | 预览含 7 靶位、站台地板、靶区地板与按钮。[carnivalgame_shooting.lua:880](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L880) [carnivalgame_shooting.lua:638-669](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L638-L669) |

`TUNING.CARNIVALGAME_SHOOTING_ARENA_RADIUS = 11`，围观／参与／观战半径按此 +8／+3／+0／+3／+6 设定，均大于另两款（半径 6）。[carnivalgame_shooting.lua:556-560](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L556-L560) [tuning.lua:5979](../../../raw/current/scripts/tuning.lua#L5979)

开台延迟 `_turnon_time=1` 秒（指 `OnActivateGame` 到 `StartPlayingGame` 的间隔），在 `master_postinit` 覆写 `carnivalgame_common.lua` 的默认值 1.5；本组另两款中落球未覆写、沿用 1.5，转盘覆写为 0.75。[carnivalgame_shooting.lua:592](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L592)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：carnivalgameshooter` | master 端 `AddComponent` + `Initialize()`；瞄准由 `Server_OnUpdateAiming` 每墙帧驱动，发射由按钮事件触发 | 仅主模拟调用 `Shoot()`；`net_tinybyte _arrow_state` 只同步 0 关／1 开并归中／2 摆动 +1／3 摆动 -1 四种状态（开局写 1，主模拟每墙帧按方向写 2／3，停打与关台写 0）；服务器若有本地箭头就直接设角，客户端按 dirty 事件归中／启动／改方向或关闭后用本地 dt 积分并钳制角度，不逐帧同步绝对角 | [[reference/components/carnivalgameshooter]] [carnivalgame_shooting.lua:241-251](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L241-L251) [carnivalgame_shooting.lua:319-327](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L319-L327) [carnivalgame_shooting.lua:387-400](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L387-L400) [carnivalgame_shooting.lua:485-553](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L485-L553) [carnivalgame_shooting.lua:565-566](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L565-L566) |
| `组件：objectspawner` | `onnewobjectfn=station_NewObject` 给每个靶挂命中监听；建造时 `SpawnObject` 出 7 靶，`OnRemoveGame` 逐个移除 | 主模拟；7 靶为临时子对象 | [carnivalgame_shooting.lua:562-563](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L562-L563) [carnivalgame_shooting.lua:440-444](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L440-L444) |
| `组件：updatelooper` | 服务端 `Server_OnUpdateAiming`／客户端 `Client_OnUpdateAiming` 按帧驱动箭头摆动 | 两端各自注册／移除 | [carnivalgame_shooting.lua:545](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L545) [carnivalgame_shooting.lua:500-525](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L500-L525) |
| `SG：shooting_target／shooting_button` | 靶按 startround／endofround／hit 事件切 friendly／enemy 状态；按钮 `shoot` 状态播 press | 主模拟装配 | [SGcarnivalgame_shooting_target.lua](../../../raw/current/scripts/stategraphs/SGcarnivalgame_shooting_target.lua#L1-L42) [SGcarnivalgame_shooting_button.lua](../../../raw/current/scripts/stategraphs/SGcarnivalgame_shooting_button.lua#L1-L6) |
| `API：ScorePoints／ActivateRandomCannon` | 命中敌靶走 `ScorePoints()`（+1、记兴奋、随机开炮） | 主模拟 | [carnivalgame_common.lua:194-198](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L194-L198) |
| `关联 Prefab：carnival_prizeticket／carnivalcannon` | 开奖逐张发票并随机点礼炮 | 开奖时序内 | [[reference/prefabs/carnival-tokens]] |

## 射击判定与结算

> 与另两款共用 `carnivalgame_common.lua` 生命周期（`Activate` → `OnActivateGame` → `_turnon_time`（本页 1 秒，common 默认 1.5 秒）后 `OnStartPlaying` → **每 0.1 秒** `UpdateGameFn`（`DoPeriodicTask(0.1, ...)`，不是每帧）→ `FlagGameComplete` → `SpawnRewards` → `Deactivate`），详见 [[reference/prefabs/carnivalgame-puckdrop#得分判定与结算]]。本页 `OnUpdateGame` 为空；瞄准另走 `updatelooper` 的 `AddOnWallUpdateFn`／`RemoveOnWallUpdateFn`，服务端 `Server_OnUpdateAiming`、客户端 `Client_OnUpdateAiming` 按墙钟每帧驱动箭头，与 0.1 秒游戏任务不是同一时钟。[carnivalgame_common.lua:71-88](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L71-L88) [carnivalgame_shooting.lua:319-345](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L319-L345) [carnivalgame_shooting.lua:592](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L592)

1. **布靶与开局**：`TARGET_POINTS` 是 7 个局部向量 `(ARC_R×cos(5.5°·i), 0, ARC_R×ARC_X×sin(5.5°·i))`，即 `(10×cos(5.5°·i), 0, 25×sin(5.5°·i))`（i=-3..3，`ARC_R=10`、`ARC_X=2.5`；横向偏移是弧半径 10 乘 `ARC_X` 2.5 再乘 sin，不是只乘 2.5）。`OnBuilt` 用 `VecUtil_RotateDir(v.x, v.z, -rot×DEGREES)` 把这组点按站台朝向旋转后平移到世界坐标，生成 7 靶并 `GoToState("place")`；这与瞄准组件 `Shoot()` 把发射角按同一 `Vector3(r×cos, 0, r×ARC_X×sin)` 映射、再随站台旋转到场地坐标的写法一致。`OnActivateGame` 让各靶错峰 0~0.5 秒 `carnivalgame_turnon`，复位 `carnivalgameshooter:Initialize()`，箭头归中。[carnivalgame_shooting.lua:42-54](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L42-L54) [carnivalgame_shooting.lua:205-224](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L205-L224) [carnivalgameshooter.lua:36-48](../../../raw/current/scripts/components/carnivalgameshooter.lua#L36-L48) [tuning.lua:5980-5981](../../../raw/current/scripts/tuning.lua#L5980-L5981)
2. **回合选靶**（`DoNextRound`）：第 1、2 轮从 7 靶打乱后取 `ceil(7/2)=4` 个为敌靶；第 3 轮起随机选 1 个友靶，只给该友靶和索引不相邻的敌靶推 `carnivalgame_target_startround`（相邻靶不推开轮事件、也不进本轮集合），其余为敌靶。友靶落在两端（索引 1 或 7）时只有一侧邻位可排除，敌靶为 5 个，落在中间时排除两侧、敌靶为 4 个。只有本轮入选的靶才收到 `{isactivated, isfriendlytarget}`（前两轮即入选的 4 个敌靶；第 3 轮起即该友靶与入选的不相邻敌靶），相邻未入选的靶既不收事件也不进本轮集合。[carnivalgame_shooting.lua:256-286](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L256-L286)
3. **发射与命中链**：按按钮 → `carnivalgame_shooting_shoot`（仅 `_round_delay==nil` 且 `GetIsPlaying()` 时 `Shoot()`，否则只播按钮音）→ 弹丸 `OnHit` 向 `shooter` 推 `onshothit` → 站台 `OnShotHit` 用 `TheSim:FindEntities(落点, 2, {"carnivalgame_target"})` 取候选，逐个在当时 `_picked_enemies`／`_picked_friendlies` 复查，命中者推 `carnivalgame_shooting_target_hit` → `station_NewObject` 的 `on_target_hit` 结算。`PushEvent` 先同步跑普通监听、再给 SG 排队，因此同批候选顺序即时处理：前序命中一旦在当次回调里结束当前回合并清空候选集合，后序候选复查失败而跳过；下一轮是依胜负 1／3 秒后的延时任务，不在这批候选的处理当帧发生。[carnivalgame_shooting.lua:573-586](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L573-L586) [carnivalgame_shooting.lua:451-482](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L451-L482) [carnivalgame_shooting.lua:805-812](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L805-L812) [entityscript.lua:1312-1336](../../../raw/current/scripts/entityscript.lua#L1312-L1336)
4. **判定与奖励**：命中敌靶 → `ScorePoints()`（+1）并把该靶从敌靶集合移除，敌靶集合空了才 `DoEndOfRound(true)`（延时 1 秒进下一轮）；命中友靶 → `DoEndOfRound(false)`（延时 3 秒、播 6 次 caw 与 `hit_wrong_target`，**不扣分**）。`DoEndOfRound` 清空的是 `_picked_enemies`／`_picked_friendlies` 两个候选集合，不是 `_minigame_score`；同批里先打中的敌靶分在判负后仍保留。`OnStopPlaying` 返回 1 秒延时，`SpawnRewards` 按分每张隔 0.25 秒发 1 个 `carnival_prizeticket`。[carnivalgame_shooting.lua:463-478](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L463-L478) [carnivalgame_shooting.lua:288-317](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L288-L317) [carnivalgame_shooting.lua:356-366](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L356-L366) [carnivalgame_shooting.lua:403](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L403)

命中判定是**按落点邻域找靶**（半径 2）而非弹丸直接碰撞靶实体：靶函数只设 `SetPhysicsRadiusOverride(0.5)`，没有 `AddPhysics` 也没设角色物理组；弹丸物理组为 `COLLISION.CHARACTERS`、mask 只含 GROUND／OBSTACLES／ITEMS，故不与靶发生物理碰撞，实际命中由 `complexprojectile` 落点回调驱动。[carnivalgame_shooting.lua:451-461](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L451-L461) [carnivalgame_shooting.lua:751-791](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L751-L791) [carnivalgame_shooting.lua:822-832](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L822-L832)

## 常见陷阱与限制

- **文件名≠注册名**：文件 `carnivalgame_shooting.lua` 不注册 `carnivalgame_shooting`；含 station／target／button／projectile 四实体注册，首个 `Prefab` 实参是 `carnivalgame_shooting_target`。[carnivalgame_shooting.lua:875-878](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L875-L878)
- **误击友靶清空候选集合而非分数**：友靶命中立即 `DoEndOfRound(false)`，`_picked_enemies`／`_picked_friendlies` 被清空使本轮剩余敌靶不再可击，失败延时长（3 秒）；已累加的 `_minigame_score` 保留，不回退（判负时尚未进入 `SpawnRewards` 开奖，无票可退）。[carnivalgame_shooting.lua:473-477](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L473-L477) [carnivalgame_shooting.lua:288-298](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L288-L298)
- **按钮与靶各有状态图**：按钮 `persists=false`，其状态图 `idle_off` 会把 `activatable.inactive` 置回 false；靶状态图复用 memory 卡音效资源（`summerevent/carnival_games/memory/card/...`），不算本玩法专属资源。[carnivalgame_shooting.lua:692-738](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L692-L738) [SGcarnivalgame_shooting_target.lua](../../../raw/current/scripts/stategraphs/SGcarnivalgame_shooting_target.lua#L99-L120)
- **发射节流**：`_round_delay` 非 nil（含回合切换延时）时按按钮不发射，只播 `button_press`；改发射入口需保留该门禁与回调返回 `true`。[carnivalgame_shooting.lua:573-586](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L573-L586)
- 部署校验逐靶位与按钮位检查地面与 3 格内 `carnivalgame_part`，再查站台位 4 格，任一不满足即不可部署。[carnivalgame_shooting.lua:617-635](../../../raw/current/scripts/prefabs/carnivalgame_shooting.lua#L617-L635)

## 验证记录

- 源码审阅：2026-11-18，`steam-buildid:26474873`：核验六注册、`CarnivalStationFn` 装配、靶／按钮各自的状态图（台体与弹丸无 SG）、组件宿主接入、回合选靶与命中判定、拆除返还与燃烧分族引用主章节。
- 未覆盖项：`carnivalgameshooter` 内部弹道换算（见组件页）、`carnivalgame_shooting_projectile_fx` 定义、`minigame` 观众奖励消费者、实际游玩回合未逐帧复现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
