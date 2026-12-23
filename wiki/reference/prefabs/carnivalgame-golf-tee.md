---
title: "迷你高尔夫落球器／球座（carnivalgame_golf_tee）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "迷你高尔夫球座（官方名『迷你高尔夫落球器』）及其部署包、放置预览共 3 个注册：它是球场的开球位置、代币投币入口、标准杆(par)调节器和奖励发放处。开局由它延时弹出球杆（0.5 秒）与高尔夫球（1.2 秒），玩家挥杆命中推 golfclub_onswinghit 记一次击球；结算时按标准杆显示分数、逐张抛奖票，自定义球场退币。锤击默认零掉落，只有自定义球场返落球器套装。"
aliases: ["carnivalgame_golf_tee", "carnivalgame_golf_tee_kit", "carnivalgame_golf_tee_kit_placer", "迷你高尔夫落球器", "迷你高尔夫落球器套装", "高尔夫球座", "发球台", "开球位置", "标准杆", "par"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivalgame_golf_tee.lua", "prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_golfball.lua", "prefabs/carnival_golfclub.lua", "prefabs/staff_common.lua", "components/golfclub.lua", "components/golfable.lua", "components/lootdropper.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 迷你高尔夫落球器／球座（carnivalgame_golf_tee）

## 快速判断

- 职责与适用：一个文件返回 3 个注册——球座本体、落球器套装、放置预览。球座是**球场的开球端与交互枢纽**：它是代币 `trader`（投币开局）、`cyclable`（调 par 1–10）、奖励抛出点，并在开局生成球杆与球（[注册](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L494-L496)、[构造](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L377-L462)）。适用需求：查"迷你高尔夫怎么开球""标准杆怎么调""打完怎么发票／退币""球座锤了掉什么"。
- 优先使用：挥杆→进洞→结算的全局顺序与计分公式在 **[[reference/prefabs/carnivalgame-golfgame#玩法主流程与计分|高尔夫玩法主章节]]**，本页只写球座这一端提供的接口；进洞触发见 [[reference/prefabs/carnivalgame-golf-hole#进洞判定]]。代币的获得与兑换见 [[reference/prefabs/carnival-tokens]]。
- 重要副作用：球座 `OnActivateGame` 是**球与球杆的实际生成点**，且两者 `persists=false`、`irreplaceable`，球杆被 `FlingItem` 抛出供玩家拾取、球被设初速度直接滚动（[生成](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L92-L134)）。`OnAcceptItem` 收到代币后调 `golfgame.components.minigame:Activate()`（[接受](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L260-L265)）。
- 修改边界：球座无燃烧逻辑；锤击链与 B31 装饰相反——构造时 `droprecipeloot=false`，普通球场锤击零掉落（见[常见陷阱](#常见陷阱与限制)）。球座带 `prototyper` 仅在 customizable 时加入且随即移除自身 `prototyper` 标签（[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L353-L363)）。界面动画与观感未核验。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalgame_golf_tee`（球座／落球器，结构） | `teefn` → Transform／AnimState／SoundEmitter／MiniMap／Light／Network → `MakeGolfObstaclePhysics(0.25,0.14)` → `SetDeploySmartRadius(PLACER_DEFAULT/2)` → bank/build 同名、打 `structure`／`birdblocker`／`golf_tee` 标签、`override_open_crafting_range=1.5` → `MakeSnowCoveredPristine` → 客户端垫草地 `floor_parts` → SetPristine → 主模拟：inspectable(getstatus)／trader／lootdropper(`droprecipeloot=false`)／workable(HAMMER 3 下)／cyclable(10 档)／`MakeHauntable`/`MakeSnowCovered`／监听 `onbuilt`／`updategolfgameprop`／`loot_prefab_spawned` | 类别 `building`；`prefabs` 依赖声明 `carnivalgame_golfclub`＋`carnivalgame_golfball`。[构造](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L377-L462)、[依赖](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L7-L11) |
| `carnivalgame_golf_tee_kit`（落球器套装，物品） | `MakeDeployableKitItem(..., "carnivalgame_golf_tee", …, "tee_kit", assets, {size="med",scale=0.77}, {"irreplaceable"}, nil, deployable_data)`：`deploymode=CUSTOM`、`deployspacing=PLACER_DEFAULT`、包本体加 `golfpropitem` | 类别 `item`；未传 `stack_size`。[注册](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L495)、[deployable_data](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L472-L488)。通用行为见 [[reference/prefabs/carnival-decor#部署包共同口径]] |
| `carnivalgame_golf_tee_kit_placer`（放置预览） | `MakePlacer(..., "idle_inactive", …, 0, nil, placer_postinit_fn)` | `placer_postinit_fn` 只垫一块草地 `carnivalgame_golf_mat`（[注册](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L490-L496)） |

名称经简中 `.po` 精确键核验：`STRINGS.NAMES.CARNIVALGAME_GOLF_TEE`＝迷你高尔夫落球器、`CARNIVALGAME_GOLF_TEE_KIT`＝迷你高尔夫落球器套装；检视文本另有 `.GENERIC`／`.INACTIVE`／`.PLAYING` 三态（[译名](../../../raw/current/scripts/languages/chinese_s.po#L343195-L343202)）。**注意官方名是"落球器"，"球座／发球台"是需求俗称**，写入 aliases 而非 title 译名。

## 击球入口与记分

### 投币与开球

- **投币门禁**：`Trader_AbleToAcceptTest` 依次判三条，拒绝各自的返回值不同（[判定](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L245-L258)）：① 球座没有所属球场（`golfgame==nil`）→ 仅 `false`，**不给理由字符串**（源码注明正规游戏不会出现、故无专用文案）；② 有球场但 `CanStartGame()` 为假（球座／球洞未登记齐）→ `false`＋`"CARNIVALGAME_GOLFGAME_NOTREADY"`；③ 球场就绪但物品不是 `carnival_gametoken` → `false`＋`"CARNIVALGAME_INVALID_ITEM"`。三条都通过才返回 `true`。`OnAcceptItem` → `golfgame.components.minigame:Activate()`（[接受](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L260-L265)）。
- **生成球杆**（`OnActivateGame` 起 0.5 秒后）：`SpawnPrefab("carnivalgame_golfclub")`，设 `tee_owner`／`persists=false`／`irreplaceable`，监听其 `golfclub_onswinghit`，`lootdropper:FlingItem` 抛出（[SetupGolfClub](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L101-L111)）。球杆本体是 `golfclub`＋`golfclub_reticule`＋`weapon`（伤害 `CANE_DAMAGE`）＋`equippable`（[prefab](../../../raw/current/scripts/prefabs/carnival_golfclub.lua#L37-L80)、[组件](../../../raw/current/scripts/components/golfclub.lua#L1-L89)）。
- **生成球**（1.2 秒后）：按球座朝向 `theta` 算方向向量，`SpawnPrefab("carnivalgame_golfball")`，给球挂 `golfpropitem` 并设 XZ 边界＝球场世界坐标边界、设回弹点，放到球座前方 `startradius=0.5`／`startheight=0.25`，初速度 `speed=1.5` 并调 `golfable:OnExternalPhysics`（[SetupGolfBall](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L113-L134)）。

### 挥杆记分闭环

| 环节 | 事实 | 证据 |
|---|---|---|
| 瞄准／挥杆 | `GolfClub:StartAiming` 要求目标有 `golfable` 且未被占用；`OnSwingHit` 按玩家朝向调 `golfable:OnHit(doer,self,dir,speed)`，再推 `golfclub_onswinghit`（载荷含 `golfable`） | [golfclub](../../../raw/current/scripts/components/golfclub.lua#L26-L84) |
| 球被击出 | `golfable:OnHit` 设球速度 `speed×(cosθ, 0, -sinθ)`，回调球 `OnHit`（进 NOCLICK、恢复物理、挂 `OnUpdateRolling`） | [golfable](../../../raw/current/scripts/components/golfable.lua#L65-L74)、[球侧](../../../raw/current/scripts/prefabs/carnivalgame_golfball.lua#L121-L147) |
| 记一次击球 | 球座 `GolfClub_OnSwingHit` 从 `data.golfable.inst.golfgame` 取球场 → `RecordExcitement()`、把 `minigame_endtime` 续到 `GetTime()+CARNIVALGAME_GOLFGAME_DURATION`（"正在玩不超时"）、`AddGolfScore()`（击球数 +1） | [回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L92-L99)、[计数](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L473-L483) |
| 计时上限 | `GOLF_MAX_SWING_SPEED=11.99`，注释说明子步物理最坏 30 次/秒、球径 0.4，速度须 <12 才能避免穿网格（配置约束，不是击球实测） | [常量](../../../raw/current/scripts/tuning.lua#L9605) |

## 标准杆与 cyclic 调节

- 球座有 `cyclable`：10 档、初始第 1 档；`OnCycle` 每档把 `number_par_01` 覆盖为 `number_par_%02d`（[设置](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L437-L441)、[回调](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L330-L339)）。`SetPar(par)`＝`SetStep(par)`、`GetPar()`＝`step`（[接口](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L341-L347)）。
- **谁能调 par**：`cancycle` 默认 `false`；`SetIsCustomizable()` 置 `true` 并加 `prototyper`（`redirect_to_prototyper=golfgame`、覆盖 `overridecanuseprototyper` 返回 false），随后 `RemoveTag("prototyper")`——球座本身不作为制作站（[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L349-L363)）。`OnActivateGame` 又把 `cancycle` 关掉，开局后不能再调（[开球](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L172-L184)）。
- **par 参与结算**：球场 `SaveCourseData` 把 `tee:GetPar()` 写进球道码头；`CalculateMinigameScore` 用 `tee:GetPar()` 与击球数比较决定倍率（[[reference/prefabs/carnivalgame-golfgame#计分与结算]]、[存码](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L224-L239)）。
- **检视状态**：`GetStatus` 在 `_minigametask` 存在时返回 `PLAYING`、`CanStartGame()` 为真时返回通用（nil）、否则 `INACTIVE`（[实现](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L365-L375)）。

## 结算与奖励

| 阶段 | 球座侧行为 | 证据 |
|---|---|---|
| 停玩动画（击球显示） | `OnStopPlaying` 播 `spawn_rewards_pre`→`spawn_rewards_loop`，用 `GetGolfScore()`（**实际击球数**，不是结算分）覆盖 `number_score_01`：`IsGameWon()` 为真则 `number_score_%02d`（`math.min(10, score)`，封顶显示 10），否则 `number_score_x`；返回 `pre_time + (customizable ? 3 : 0)` 作发奖前延迟 | [实现](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L202-L214) |
| 发票（结算分→票） | 球场把结算分 `_minigame_score` 传给 `tee:SpawnRewards(score)`（[球场调用](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L328-L332)）：`for i = 1, score` 逐张延时 `0.25*i` 秒 `spawnticket`、每张另 `ActivateRandomCannon()`，返回 `0.25*score` 作关闭前延迟。结算分可为小数——胜利且难度球场按倍率算，一杆进洞 easy/medium/hard＝`5×2.5/10×2.5/15×2.5`＝**12.5/25/37.5**（[结算公式](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L241-L261)、[难度与倍率常量](../../../raw/current/scripts/tuning.lua#L9590-L9599)）；Lua 数值 `for` 只跑到不超过上限的整数 `i`，故实际发票张数为 **12/25/37**。张数既不等于难度基础分 5/10/15，也不是界面显示的击球数 | [发票](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L216-L221)、[spawnticket](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L186-L189) |
| 退币（仅自定义） | `OnDeactivateGame` 若 `customizable` 则把 `cancycle` 打开并 `spawntoken`：临时把 lootdropper 速度／高度重置后 `SpawnLootPrefab("carnival_gametoken")` 退 1 枚代币，再 `ActivateRandomCannon()`，最后恢复抛球杆配置 | [退币](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L191-L200)、[关闭](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L228-L243) |
| 清理球具 | `RemoveGameItems` → `ClearGolfClub`／`ClearGolfBall`：取消生成任务、移除有效球杆；球若未 `_inhole` 才移除并视情况掉 `dirt_puff` | [清理](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L136-L170) |

> 结论：预设难度球场打完**只按结算分发票、不退代币**（`customizable` 为假）；自定义球场额外退 1 枚代币且 par 可调、发票前多等 3 秒，且 `CalculateMinigameScore` 对自定义／无球座／未获胜一律返回 0、不发票。注意三个数不是一回事：**界面击球显示**用实际击球数（封顶 10），**结算分**在 [主章节计分与结算](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L241-L261) 按难度×倍率算（可含 0.5 小数），**可生成票张数**由结算分经 `for i=1,score` 取整得到；它们不走同一条公式，不能合称"计分公式相同"。

## 部署、返还与关联

- **部署门禁（部件套装）**：与球洞同一套——`custom_candeploy_fn` 从 `deployer.replica.builder:GetCurrentPrototyper()` 取当前 prototyper，要求其 `prefab=="carnivalgame_golfgame"`，用球场对外 API `IsInGolfArea(x,z)` 判落点、`IsDeployPointClear` 判空；`IsInGolfArea` 挂在球场实体上、接**世界坐标**（`inst.IsInGolfArea=IsWorldCoordsInGolfArea`，内部先减球场原点，[API](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L798)／[坐标转换](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L137-L145)），当前制作站资格只在自定义球场由 playerprox＋`OverrideCanUsePrototyper` 区域校验提供（[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L431-L451)、[区域资格](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L415-L420)）。忽略标签表要求与 `recipes.lua`、`carnivalgame_golf_hole.lua` 同步（[判定](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L466-L488)、[注释](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L466-L467)）；球场本体套装另用半径 10.2 的净空门禁，两套不混（见球场页）。`OnBuilt` 按 `data.rot` 设旋转后 `AddGolfProp`，若 `CanStartGame()` 则续播 `activate`→`idle_active`（[建成](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L284-L302)）。
- **状态刷新**：监听 `updategolfgameprop` 事件，在 `idle_inactive`／`deactivate` 与 `idle_active`／`activate` 间随 `CanStartGame()` 切换（[刷新](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L304-L318)）。
- **锤击／返还链（反例）：两条路径判定不同**：
  - **锤击（`workable`）**：`OnHammered` 先 `ResetLootdropperConfig` 再 `DropLoot()` → `collapse_big`（wood）→ `Remove()`（[锤击](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L267-L282)）。构造时 `droprecipeloot=false` 且未 `SetLoot`，受此字段约束 → **普通球场锤球座零掉落**；仅 `SetIsCustomizable()` 置 `true`（[默认](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L427-L429)、[自定义](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L353-L357)）后按 `DeconstructRecipe("carnivalgame_golf_tee",{kit×1})` 返 1 个落球器套装（`ceil(1×0.5)=1`，[配方](../../../raw/current/scripts/recipes.lua#L1608)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L161)）。
  - **拆解杖（`staff_common.destroystructure`）**：只查 `AllRecipes[target.prefab]` 与配方 `no_deconstruction`，**不读 `droprecipeloot`**，故普通球场也能拆出 1 个 kit（与锤击独立）；用独立 `SpawnLootPrefab` 推 `on_loot_dropped`、**不推 `loot_prefab_spawned`**（[调用](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673)、[生成](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)）。
  - **球场回挂触发条件**：仅**锤击自定义球场**掉出的套装经 `lootdropper:SpawnLootPrefab` 推 `loot_prefab_spawned`（[事件](../../../raw/current/scripts/components/lootdropper.lua#L382-L402)），由 `OnLootPrefabSpawned` 重新 `AddGolfProp`（[监听](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L320-L328)）；拆解杖那条不触发此监听、kit 不自动回挂。
- **配对门槛**：`CanStartGame()` 要求球场同时登记 `golf_tee`＋`golf_hole`（[[reference/prefabs/carnivalgame-golfgame#玩法主流程与计分]]）；两者都由各自套装部署，计数在球场侧。

## 常见陷阱与限制

- **误区：投币就能开局**——必须 `CanStartGame()`（球座＋球洞都在）；否则 `Trader_AbleToAcceptTest` 拒绝且给 `CARNIVALGAME_GOLFGAME_NOTREADY`，活动提示键在 `.po` 有译项（[判定](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L245-L258)、[提示键](../../../raw/current/scripts/languages/chinese_s.po#L4954-L4955)）。注意还有两个不同的拒绝分支：球座**没有所属球场**时只返回 `false`、**不带理由字符串**；球场就绪但物品不是代币才返回 `CARNIVALGAME_INVALID_ITEM`——不是所有拒绝都给 NOTREADY。
- **边界：球杆／球不存档**——两者 `persists=false`＋`irreplaceable`，只在小游戏运行时存在，被 `RemoveGameItems` 清理；不要在球座上做跨存档的球具持久化假设（[生成](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L101-L134)、[清理](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L136-L170)）。
- **边界：拆解杖返还与锤击不是一回事**——锤击受 `droprecipeloot=false` 约束（普通球场零掉落、customizable 才返 1 个）；拆解杖走 `staff_common.destroystructure`，只查 `DeconstructRecipe`、不读该字段，普通球场也拆出 1 个 kit，且用独立 `SpawnLootPrefab` 推 `on_loot_dropped`、不触发球座 `OnLootPrefabSpawned` 的回挂。两条路径门禁、数量触发与回挂都不同（[拆解调用](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673)、[事件差异](../../../raw/current/scripts/prefabs/staff_common.lua#L605-L635)、[配方](../../../raw/current/scripts/recipes.lua#L1608)）。燃烧方面：球座族没有 `Make*Burnable`、不产生 `burnt` 标签；装饰页的 `DefaultBurntFn` 只负责地面掉 1 ash 后 `Remove`，其 lootdropper 的 0.25 档与『`burnt` 且 40% 投 charcoal』在 B31 四族里同为死代码（见 [[reference/prefabs/carnival-decor#部署包共同口径]]），不要当成可达的燃烧分族套到球座。
- **误区：官方名是"落球器"不是"球座"**——`NAMES` 键译为"迷你高尔夫落球器"；源码函数名／标签仍是 tee，写文档时按官方名出标题、俗称入 aliases。
- **边界：抛球具时临时改 lootdropper 速度配置**——`ConfigLootDropper`／`ResetLootdropperConfig` 会改 `min_speed`/`max_speed`/`y_offset`/`spawn_loot_inside_prefab`；`spawntoken` 与锤击前后都成对重置，直接改这些字段会影响球杆抛出手感（[配置](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L78-L90)、[退币](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L191-L200)）。

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivalgame_golf_tee.lua`（495 行）全文，并读球（309 行）、球杆 prefab（80 行）、`golfclub`／`golfable` 组件全文、`carnivalgame_golfgame.lua` 的计数／计分／存码、`carnivalgame_common.lua` 结算链、`lootdropper` 掉落链、`recipes.lua` 落球器拆解配方、`tuning.lua` 的 `GOLF_*` 常量、`.po` 名称与提示键；另对照 `carnival-decor` 页烧毁结论，核对 `standardcomponents.lua` 的 `DefaultBurntFn` 与 `lootdropper.lua` 的 `burnt` 分支。未覆盖：界面分数覆盖符号的实际显示、动画观感、游戏运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnivalgame-golfgame|迷你高尔夫球场（玩法主章节）]]、[[reference/prefabs/carnivalgame-golf-hole|迷你高尔夫球洞]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施索引]]。
