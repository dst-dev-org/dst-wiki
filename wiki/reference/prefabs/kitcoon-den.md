---
title: "小浣猫托儿所与逗猫玩具（kitcoonden、kitcoondecor1、kitcoondecor2）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "浣猫神龛供品换得的两族设施共 9 注册：托儿所收容小浣猫并主持捉迷藏——开局需窝内至少 3 只且每只每天一局、藏匿点在 30 格内按标签资格与数量筛选、60 秒限时；活动期玩家找到藏匿点会收到抛出的红包，结算按找到数与找方人数给每名找方发 1 或 4 个幸运金块的红包，活动外或零找到走加权杂项表；两件空中逗猫玩具由小浣猫 CATPLAYAIR 与玩家激活播放动画。锤击托儿所返 1 幸运金块、锤玩具返 6；烧毁保留烧焦壳，玩具烧后拆除 cattoy 与 activatable，烧焦壳锤击走 0.25 档并可能掉木炭。"
aliases: ["kitcoonden", "kitcoonden_kit", "kitcoonden_kit_placer", "kitcoondecor1", "kitcoondecor1_kit", "kitcoondecor1_kit_placer", "kitcoondecor2", "kitcoondecor2_kit", "kitcoondecor2_kit_placer", "小浣猫托儿所", "小浣猫托儿所套装", "火鸡不倒翁", "逗猫小鱼", "猫窝", "猫狸窝", "捉迷藏", "红包"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/kitcoonden.lua", "prefabs/kitcoondecor.lua", "prefabs/kitcoon.lua", "prefabs/bundle.lua", "prefabs/yot_catcoonshrine.lua", "components/kitcoonden.lua", "components/activatable.lua", "components/hideandseekgame.lua", "components/hideandseeker.lua", "components/hideandseekhider.lua", "components/hideandseekhidingspot.lua", "components/cattoy.lua", "components/playerprox.lua", "components/lootdropper.lua", "prefabutil.lua", "standardcomponents.lua", "entityscript.lua", "recipes.lua", "recipe.lua", "actions.lua", "tuning.lua", "constants.lua", "simutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小浣猫托儿所与逗猫玩具（kitcoonden、kitcoondecor1、kitcoondecor2）

## 快速判断

- 职责与适用：一个文件 1 个托儿所、一个文件 2 件逗猫玩具，各含本体／部署套装／放置预览三种形态，共 9 个注册。托儿所是 `kitcoonden` 组件的宿主：收容小浣猫（`kitcoon`）、对玩家开放「玩捉迷藏」激活，找到藏匿点按活动状态分红包或杂项；玩具挂 `cattoy` 组件＋`cattoyairborne` 标签，供小浣猫逗玩与玩家激活播动画。[托儿所注册](../../../raw/current/scripts/prefabs/kitcoonden.lua#L448-L450)、[玩具注册](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L185-L191)
- 优先使用：查收容与捉迷藏规则看[猫狸收容与捉迷藏](#猫狸收容与捉迷藏)；查套装传参差异看[部署包（本页差异）](#部署包本页差异)，工厂通则（参数位、包侧组件、部署与返还链）统一见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；查烧毁与锤击返还看[烧毁与锤击返还](#烧毁与锤击返还)；查玩具怎么被猫选中看 [[reference/components/cattoy]]。
- 重要副作用：托儿所通过开局门槛后分派藏匿点，进行中每秒检查附近可加入的玩家；最后一个藏匿点注销时结算，超时会注销剩余藏匿点；活动期收容使窝内计数**恰好到 8** 时向当前世界询问有无 `kitcoon_yot` 实例，没有才在窝里放出特殊小浣猫（无"已发放"标记，实例不在了可再次触发）；玩具烧毁后失去逗玩与激活功能但保留烧焦壳可锤。[收满放独](../../../raw/current/scripts/prefabs/kitcoonden.lua#L76-L87)、[烧毁](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L51-L56)
- 修改边界：捉迷藏的找方超距离提醒、藏匿点假身体符号偏移与小浣猫行为归 [[reference/prefabs/kitcoon|小浣猫]] 与各组件（[[reference/components/hideandseeker]]、[[reference/components/hideandseekhidingspot]]、[[reference/prefabs/kitcoon-nametag|小浣猫项圈]]）；神龛本体与活动布点不在本页；未运行游戏验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `kitcoonden`（托儿所，结构） | `fn()`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → `SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2＝1)` → `MakeSmallObstaclePhysics(0.5)` → bank/build `kitcoonden`、`idle` → tags `structure`／`kitcoonden`／`no_hideandseek` → 雪覆盖 pristine → `OverrideActivateVerb`（激活动词换「玩捉迷藏」）→ 主模拟：workable(HAMMER 4 下)／lootdropper／MediumBurnable＋自定义 OnBurnt／SmallPropagator／inspectable(getstatus)／kitcoonden 组件＋增减回调／activatable(inactive=false)／hideandseekgame 配置／timer／playerprox(全员、6/9 滞回、仅活人)／雪覆盖／存读档／MakeHauntableWork／监听 `onbuilt` 与 `onremove` | 类别 `building`；小地图图标 `kitcoonden.png`；`no_hideandseek` 让自己不进藏匿点候选；getstatus 返回 `PLAYING_HIDEANDSEEK`（警告计时器还在，前 50 秒）／`PLAYING_HIDEANDSEEK_TIME_ALMOST_UP`（后 10 秒）。[fn](../../../raw/current/scripts/prefabs/kitcoonden.lua#L344-L446)、[getstatus](../../../raw/current/scripts/prefabs/kitcoonden.lua#L338-L342) |
| `kitcoonden_kit`（套装，物品） | `MakeDeployableKitItem("kitcoonden_kit","kitcoonden","kitcoonden","kitcoonden","kit_item",assets,{size="small",scale=1.1},nil,{fuelvalue=TUNING.SMALL_FUEL})`：**第 11 参 `stack_size` 未传**，`deployable_data` 传 nil（默认部署回调） | 类别 `item`；见[部署包（本页差异）](#部署包本页差异)。[注册](../../../raw/current/scripts/prefabs/kitcoonden.lua#L449) |
| `kitcoonden_kit_placer` | `MakePlacer(..., "kitcoonden","kitcoonden","placer")` | 仅放置预览。[注册](../../../raw/current/scripts/prefabs/kitcoonden.lua#L450) |
| `kitcoondecor1`（火鸡不倒翁，玩具） | `MakeKitcoonDecor("kitcoondecor1", true, 3)`：Transform／AnimState／SoundEmitter／Network → `SetDeploySmartRadius(LESS/2＝0.375)` → `SetPhysicsRadiusOverride(0.25)`（**无阻挡物理**，被注释掉的是 MakeSmallObstaclePhysics）→ bank/build 同名 → tags `structure`／`no_hideandseek`／`cattoyairborne` → 主模拟：`num_play_states=3`／cattoy＋SetOnPlay／workable(HAMMER 4 下)／activatable(standingaction)／lootdropper／inspectable(仅 BURNT)／MediumBurnable＋自定义 OnBurnt／MediumPropagator／存读档／hauntable／监听 `onbuilt` | 类别 `building`（可放置的结构物，但可穿过）；玩家可走上去、不挡路。两件玩具 `airborne_toy` 都为 true，都打 `cattoyairborne`。[工厂](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L99-L183)、[调用](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L190-L191) |
| `kitcoondecor1_kit`／`kitcoondecor2_kit` | `MakeDeployableKitItem(name.."_kit", name, bank, build, "kit_item", nil, {size="small",scale=1.1}, nil, {fuelvalue=TUNING.SMALL_FUEL}, {deployspacing=DEPLOYSPACING.LESS})`：第 6 参 assets 传 nil、`deployable_data` 只设 deployspacing | 类别 `item`；`stack_size` 同样未传。[注册](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L186) |
| `kitcoondecor2`（逗猫小鱼，玩具） | 同 `kitcoondecor1`，差异只有 `num_play_states=2` 与音效表（`yotc_2022_2/common/decor2`，只有 play1/play2） | 玩具间无玩法差异，只有动画状态数与音效键。[音效表](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L10-L27) |
| `kitcoondecor{1,2}_kit_placer` | `MakePlacer(name.."_kit_placer", bank, build, "placer")` | 仅放置预览。[注册](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L187) |

名称经简中 `.po` 精确键核验：`KITCOONDEN`＝小浣猫托儿所、`KITCOONDEN_KIT`＝小浣猫托儿所套装、`KITCOONDECOR1`＝火鸡不倒翁（套装加「套装」）、`KITCOONDECOR2`＝逗猫小鱼（套装加「套装」）；激活动词 `ACTIONS.ACTIVATE.HIDEANDSEEK`＝「玩捉迷藏」。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L346985-L347012)、[动词](../../../raw/current/scripts/languages/chinese_s.po#L80-L82)

本文件依赖声明只有 `kitcoonden_kit_placer` 与非活动奖励表的键（[kitcoonden.lua#L8-L15](../../../raw/current/scripts/prefabs/kitcoonden.lua#L8-L15)）；玩具文件的 `prefabs` 也只声明 `kitcoonden_kit_placer`（[kitcoondecor.lua#L3-L6](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L3-L6)），红包、幸运金块等都靠运行时注册表，不构成预载依赖。

## 部署包（本页差异）

工厂通则（参数位、包侧组件装配顺序、默认部署回调、两条返还链）唯一维护在 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本页只记传参差异：

- **本页三个套装都没传第 11 参 `stack_size` → 套装不堆叠**（[工厂堆叠分支](../../../raw/current/scripts/prefabutil.lua#L132-L135)），与 B31 摆件（堆叠 10）不同、与 B32 小游戏相同。
- 包本体燃烧参数与 B31 同型：`{fuelvalue = TUNING.SMALL_FUEL}`＝**燃料值 15**，不是"投火可烧 15 秒"——投火实际增量＝15×受体 `bonusmult`×自定义倍率×干湿倍率（湿时 0.75，干时 1）×投入者加成、再受剩余容量钳制（普通火坑 `bonusmult=2`，干的套装请求 +30；[入料计算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[容量与消耗](../../../raw/current/scripts/components/fueled.lua#L305-L328)、[火坑倍率装配](../../../raw/current/scripts/prefabs/firepit.lua#L213-L222)）；触发 `MakeSmallBurnable`，未传时长走默认 **10 秒**（[工厂可燃段](../../../raw/current/scripts/prefabutil.lua#L120-L123)、[fuel 装配](../../../raw/current/scripts/prefabutil.lua#L154-L157)）；`floatable_data` 非空 → 落水漂浮、不沉底（[漂浮段](../../../raw/current/scripts/prefabutil.lua#L92-L94)）（[SMALL_FUEL](../../../raw/current/scripts/tuning.lua#L1684)）。
- 部署门禁三个套装走默认档：`deployable_data` 未设 `deploymode`，`Deployable:CanDeploy` 落在 `DEPLOYMODE.DEFAULT` 分支只查 `CanDeployAtPoint`（[deployable.lua](../../../raw/current/scripts/components/deployable.lua#L113-L114)）；玩具套装另设 `deployspacing=LESS`（[LESS＝0.75](../../../raw/current/scripts/constants.lua#L2253-L2259)），托儿所套装没设。结构侧的 `SetDeploySmartRadius` 只是把本体半径登记给地图做摆放间距参考（[实现](../../../raw/current/scripts/entityscript.lua#L861-L866)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`kitcoonden` | 收容账本：`AddKitcoon` 登记＋监听实体 `onremove` 自动减员并转发回调 | 主模拟；`OnAddKitcoon`／`OnRemoveKitcoon` 由本文件注入 | [[reference/components/kitcoonden]]；[组件](../../../raw/current/scripts/components/kitcoonden.lua#L28-L37) |
| 组件：`activatable` | 托儿所的激活开关（`inactive=true` 才可激活）；玩具设 `standingaction=true` | `DoActivate` 先置 false 再调 `OnActivate`，失败分支自行改回 | [[reference/components/activatable]]；[语义](../../../raw/current/scripts/components/activatable.lua#L48-L69) |
| 组件：`hideandseekgame`／`hideandseekhider`／`hideandseekhidingspot` | 托儿所配置 30／+8 两档范围与四条播报键；小浣猫侧藏匿与找方校验 | 藏匿点组件挂到候选实体上、结算后自移除 | [[reference/components/hideandseekgame]]、[[reference/components/hideandseekhider]]、[[reference/components/hideandseekhidingspot]] |
| 组件：`cattoy` | 玩具 `SetOnPlay(on_cattoy_play)`，两件都打 `cattoyairborne`（空中玩具） | 小浣猫脑按标签选 CATPLAYAIR；组件与标签须同时存在 | [[reference/components/cattoy]]；[挂载](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L144-L145) |
| 组件：`playerprox` | 6／9 滞回给玩家加/除 `near_kitcoonden`（「遣返」门禁） | 全员模式、仅活人 | [[reference/components/playerprox]]；[配置](../../../raw/current/scripts/prefabs/kitcoonden.lua#L423-L428) |
| 组件：`workable`／`lootdropper`／`burnable`／`propagator` | HAMMER 4 下；返还走配方；托儿所 MediumBurnable＋SmallPropagator、玩具 MediumBurnable＋MediumPropagator，`SetOnBurntFn` 均被覆盖 | 主模拟；返还明细见[烧毁与锤击返还](#烧毁与锤击返还) | [[reference/components/lootdropper]]、[[reference/components/burnable]] |
| API／数据：`NUM_BASIC_KITCOONS` | `kitcoon.lua` 装载期计出 8；托儿所收容数**恰好等于** 8 即触发特殊小浣猫收集（`==` 判定，超过不触发） | 触发分支仅 `YOT_CATCOON` 活动期；实例回填监听不判活动期 | [计数](../../../raw/current/scripts/prefabs/kitcoon.lua#L331-L333) |
| 关联 Prefab：`kitcoon_*`／`kitcoon_yot` | 被收容对象与计数恰好到 8 时放出的特殊小浣猫；收容不建立跟随、只记 home | 生成在窝的位置并立即走被找到流程——找方为收容 `doer`：遣返收容传玩家、部署收容不传（`Found(nil)` 走无玩家分支） | [[reference/prefabs/kitcoon-nametag|小浣猫项圈（含小浣猫族）]] |
| 关联 Prefab：`redpouch_yot_catcoon`／`lucky_goldnugget` | 活动期奖励载体（红包，显名覆盖到 `redpouch`）与红包内容物 | 仅活动期结算的红包分支使用 | [红包](../../../raw/current/scripts/prefabs/bundle.lua#L471-L477)、[包装备](../../../raw/current/scripts/prefabs/kitcoonden.lua#L119-L132) |

## 猫狸收容与捉迷藏

### 小浣猫怎么进窝

| 途径 | 条件与结算 | 证据 |
|---|---|---|
| 部署自动收容 | 部署时对结构推 `onbuilt`：10 格（`KITCOON_NEAR_DEN_DIST`）内所有带 `kitcoon` 标签、且 `follower:GetLeader()==nil` 的小浣猫逐只 `AddKitcoon` | [onbuilt](../../../raw/current/scripts/prefabs/kitcoonden.lua#L34-L47)、[常量](../../../raw/current/scripts/tuning.lua#L5278) |
| 玩家「遣返」 | `ACTIONS.RETURN_FOLLOWER`：目标是自己跟随中的小浣猫，且**玩家带 `near_kitcoonden` 标签**（playerprox 在 6 格内加、9 格外除的滞回），取 10 格内第一个 `kitcoonden` 实体收容 | [动作](../../../raw/current/scripts/actions.lua#L4251-L4262)、[playerprox](../../../raw/current/scripts/components/playerprox.lua#L9-L42)、[加标签](../../../raw/current/scripts/prefabs/kitcoonden.lua#L49-L55) |

收容时（[组件](../../../raw/current/scripts/components/kitcoonden.lua#L28-L37)＋[回调](../../../raw/current/scripts/prefabs/kitcoonden.lua#L65-L88)）：小浣猫脱离跟随者、把窝记为 `entitytracker` 的 "home"、叫醒；捉迷藏未进行时收容会令 `inactive=true`，允许玩家尝试开局；窝内计数归零则设为 `false`，关闭激活。是否开得成仍看至少 3 只、每日资格和藏匿点门槛；**活动期（`YOT_CATCOON`）收容使窝内计数恰好等于 8**（`==` 判定，组件无上限、第 9 只不触发；`NUM_BASIC_KITCOONS`＝8 个基础变体，[计数](../../../raw/current/scripts/prefabs/kitcoon.lua#L331-L333)、[变体表](../../../raw/current/scripts/prefabs/kitcoon.lua#L442-L450)）时向当前世界派发 `ms_collect_uniquekitcoons`，世界中现存的 `kitcoon_yot` 实例经各自的监听把自身回填进结果（[回填监听](../../../raw/current/scripts/prefabs/kitcoon.lua#L318-L326)，注册只看是否独特变体、不判活动期）——**回填为空（当前世界没有任何 `kitcoon_yot` 实例）才在窝的位置生成新的 `kitcoon_yot`**：机制是"当场问世界"，没有持久化的"曾经发过"标记，先前放出的实例移除、监听不再回填之后再次凑到恰好 8 时照样再放一只。生成后先把该实例对窝的藏匿点引用写入，再以收容 `doer` 为找到者调 `hideandseekhider:Found`：**遣返收容**传玩家（[动作](../../../raw/current/scripts/actions.lua#L4251-L4262)）→ `OnFound` 玩家分支，无 home 记录即建立跟随；**部署自动收容**调 `AddKitcoon(kitcoon)` 不传玩家（[onbuilt](../../../raw/current/scripts/prefabs/kitcoonden.lua#L34-L47)）→ `Found(nil)` 走无玩家分支，**不建立跟随**——醒着时进 evicted 态并受惊、无传送计时（该实例没记 home，睡眠分支的 `TeleportHome` 对它是空操作）（[Found 分支](../../../raw/current/scripts/prefabs/kitcoon.lua#L69-L96)）。两种收容都只判数量，不判 8 只是否各是一个变体。

### 开局门禁与藏匿点资格

激活（右键「玩捉迷藏」）在 `OnActivate` 里逐条复核，任一失败都重新开放激活并让玩家说出原因（[activatable 语义](../../../raw/current/scripts/components/activatable.lua#L48-L69)：`inactive=true` 才可激活，构造时设 false 即锁）：

1. 窝内至少 3 只（`KITCOONDEN_HIDEANDSEEK_MIN_KITCOONS`）。
2. 每只都能玩：`hideandseekhider:CanPlayHideAndSeek()`＝`last_day_played < 当前天数`，**每只小浣猫每个世界天只参与一局**（[判定](../../../raw/current/scripts/components/hideandseekhider.lua#L66-L67)）。
3. 30 格（`HIDING_RADIUS_MAX`）内候选点：带 `pickable`／`structure`／`plant` 任一标签、不带 `fire`／`wall`／`INLIMBO`／`no_hideandseek`／`locomotor`，且脚下可通行（[标签表](../../../raw/current/scripts/prefabs/kitcoonden.lua#L116-L117)、[通行过滤](../../../raw/current/scripts/prefabs/kitcoonden.lua#L164-L167)）；收集按 `FindEntities` 返回顺序、从**首个离窝超过 5 格的点**起——首个远点之前扫到的合格点一律不进池，首个远点本身若可通行则进池（[循环](../../../raw/current/scripts/prefabs/kitcoonden.lua#L154-L170)）。引擎按距离升序返回实体（[Klei 原注释](../../../raw/current/scripts/simutil.lua#L44)），故被跳过的实为 5 格内全部合格点，池子组成是确定的＝**全部可通行且离窝超过 5 格的合格点**（循环里 `inst.persists`／`hideandseekhidingspot` 两判据指窝自身、对窝恒真，不起候选过滤作用）；「**数量 ≥ 窝内小浣猫数 × 5**」是对这个池判的（[计数](../../../raw/current/scripts/prefabs/kitcoonden.lua#L172-L175)）。

通过后洗牌逐只分配藏匿点（`GoHide`，小浣猫按各自的 `gohide_timeout`（默认 3 秒）钻入并生成假身体，[默认值](../../../raw/current/scripts/components/hideandseekhider.lua#L7)），登记藏匿点、把激活者加为首个找方，并启动 60 秒总限计时器与 50 秒警告计时器（[OnActivate](../../../raw/current/scripts/prefabs/kitcoonden.lua#L144-L194)、[常量](../../../raw/current/scripts/tuning.lua#L5289-L5292)）。

### 进行、找到与结算

- **找方加入**：游戏开始后组件每 1 秒脉冲，把 30 格内没挂 `hideandseeker` 的活玩家吸为找方（[pulse](../../../raw/current/scripts/components/hideandseekgame.lua#L97-L110)）；加入与开局各有一句播报（[OnAddSeeker](../../../raw/current/scripts/prefabs/kitcoonden.lua#L202-L212)）。
- **找到**：对藏匿点右键「调查」（`HIDEANSEEK_FIND`），或触发藏匿点本体的被摘取、工作、点燃、开启、激活、拾取等事件，都会进入释放与注销流程。假身体监听的是藏匿点实体上的事件。只有能识别到玩家找到者才增加找到数，活动期也才从藏匿点向该玩家抛 1 个含 1 幸运金块的红包。玩家找到最后一个藏匿点时，游戏先增加找到数、注销藏匿点并结算，清空找方表后才进入单次找到回调。有 talker 的找到者会播最后一只文案并移除自身 `hideandseeker`；其他找方在下一次每秒检查时发现游戏已结束并移除组件。[驱逐监听](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L4-L10)、[事件源](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L75-L87)、[计数与回调](../../../raw/current/scripts/components/hideandseekgame.lua#L35-L46)、[注销](../../../raw/current/scripts/components/hideandseekgame.lua#L126-L136)、[结算顺序](../../../raw/current/scripts/components/hideandseekgame.lua#L67-L80)、[播报与红包](../../../raw/current/scripts/prefabs/kitcoonden.lua#L214-L239)、[找方检查](../../../raw/current/scripts/components/hideandseeker.lua#L3-L13)、[周期任务](../../../raw/current/scripts/components/hideandseeker.lua#L33-L37)
- **60 秒超时**：总限计时器触发 `Abort`——藏匿点全部释放（无找到者），随后照样走结算。
- **结算奖励**（[OnHideAndSeekOver](../../../raw/current/scripts/prefabs/kitcoonden.lua#L244-L295)）：活动期且**至少找到 1 只**时按矩阵发红包——1 名找方：找到 ≤4 只发两个 1 金块红包、≤8 发一个 4 金块、更多发两个 4 金块；多名找方：≤4 发一个 1 金块、≤8 发两个 1 金块、更多发一个 4 金块（每名找方各得一份）。红包外壳是 `redpouch_yot_catcoon`（显名覆盖为「红包」）。**活动外或零找到**：发 `1 + ceil(找到数/2)` 个按权重抽的杂项（[权重表](../../../raw/current/scripts/tuning.lua#L5318-L5342)：燧石／草／树枝／花瓣各 10，橡果等 9 种各 3，小鱼等与饰品 1–2）。

## 烧毁与锤击返还

两族结构的 `SetOnBurntFn` 都被**自定义回调覆盖**，回调首句调 `DefaultBurntStructureFn`，所以烧完**保留烧焦壳**——与 B31 摆件「烧尽即消失」相反（[选择器](../../../raw/current/scripts/standardcomponents.lua#L178-L184)：`MakeMediumBurnable` 默认烧 20 秒；[DefaultBurntStructureFn](../../../raw/current/scripts/standardcomponents.lua#L52-L130)：加 `burnt` 标签、播 burnt、小地图熄灭、workable 剩 1 下、末尾移除 burnable）。因此 `BURNT_HAMMER_LOOT_PERCENT`(0.25) 与 40% 木炭分支在本页**可达**（[lootdropper](../../../raw/current/scripts/components/lootdropper.lua#L134-L150)、[常量](../../../raw/current/scripts/tuning.lua#L155-L156)）：

| 对象 | 锤击（未烧） | 锤击（烧焦壳） | 拆解魔杖 |
|---|---|---|---|
| 托儿所（HAMMER 4 下） | `DeconstructRecipe("kitcoonden",{幸运金块×1})` → `ceil(1×0.5)`＝**1 个幸运金块** | `ceil(1×0.25)`＝1 金块＋40% 概率 1 木炭 | 配方全额 **1 个幸运金块** |
| 玩具（HAMMER 4 下） | `ceil(12×0.5)`＝**6 个幸运金块** | `ceil(12×0.25)`＝3 金块＋40% 概率木炭 | **12 个幸运金块** |

- 配方与获取：套装是浣猫神龛（`yot_catcoonshrine`）旁的供品配方——`kitcoonden_kit` 1 金块、两件玩具套装各 12 金块，`TECH.CATCOONOFFERING_THREE`＋`nounlock`＋按钮文案 PERDOFFERING（[配方](../../../raw/current/scripts/recipes.lua#L1150-L1154)、[拆除配方](../../../raw/current/scripts/recipes.lua#L1659-L1661)、[神龛挂树](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L32-L34)）；`AllRecipes[结构名]` 命中是锤击有返还的前提（[取配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)）。
- 烧毁的额外收尾：托儿所 `OnBurnt` 移除 `kitcoonden` 标签、锁激活、0 拍后终止进行中的捉迷藏并清空窝内小浣猫（[OnBurnt](../../../raw/current/scripts/prefabs/kitcoonden.lua#L100-L112)）；玩具 `OnBurnt` 直接移除 `cattoy` 与 `activatable`，烧焦玩具既不能被猫逗玩也不能再激活（[OnBurnt](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L51-L56)）。两族 `OnSave` 都在燃烧或烧焦时写 `burnt=true`，读档复原为烧焦态并顺手清月尘堆积（[托儿所存读档](../../../raw/current/scripts/prefabs/kitcoonden.lua#L317-L330)、[玩具存读档](../../../raw/current/scripts/prefabs/kitcoondecor.lua#L84-L97)）。
- 玩具锤击回调**不先灭火**：燃烧中锤掉仍走 DropLoot，本体带 `structure` 标签所以掉落不被 ash 覆盖（[DropLoot 覆盖分支](../../../raw/current/scripts/components/lootdropper.lua#L415-L449)）。

## 常见陷阱与限制

- **误区：锤托儿所什么都不给**——`AllRecipes["kitcoonden"]` 命中 `DeconstructRecipe`（1 金块），锤 4 下返 1 个幸运金块；检索时别只搜 `kitcoonden_kit` 的 Recipe2 行而漏掉 L1661 的拆除配方。
- **边界：烧毁不会让结构消失**——本页结构与 B31 摆件的分岔点不在 `Make*Burnable` 传参（本页同样没在 `MakeMediumBurnable` 第 4 参传 `structure=true`），而在**构造段 `SetOnBurntFn` 覆盖**为调 `DefaultBurntStructureFn` 的自定义回调；照抄 B31「烧尽掉 1 ash 后 Remove」的结论到本页会全错。
- **边界：「每天一局」的门禁在小浣猫侧**——托儿所结算后把激活重新打开（窝内还有猫时 `inactive=true`），真正拦住连开的是每只小浣猫的 `last_day_played`；有一只玩过今天，整局就开不起来并报失败文案「我想今天就到此为止吧。」（[复核](../../../raw/current/scripts/prefabs/kitcoonden.lua#L148-L151)、[每日判定](../../../raw/current/scripts/components/hideandseekhider.lua#L66-L67)、[文案键](../../../raw/current/scripts/languages/chinese_s.po#L4505-L4507)）。
- **误区：活动期零找到也发红包**——红包分支要求「活动期**且**找到数 > 0」；零找到走杂项表。矩阵里 `num_seekers==1 且找到 0` 的「发一个 1 金块红包」分支因此不可达，是死分支（[分支条件](../../../raw/current/scripts/prefabs/kitcoonden.lua#L254-L279)）。
- **边界：收满 8 只触发特殊小浣猫不核验变体，也没有"已发过"标记**——每次收容后数窝内数量是否**恰好等于** 8（`==` 判定），同一变体放 8 只同样触发；触发时向当前世界派发收集事件、由现存 `kitcoon_yot` 实例的监听回填自身，**回填为空才生成**——没有持久化的"曾经发过"位，先前放出的实例不在世界了（被删／死亡），再次凑到恰好 8 时会再放一只（[判断](../../../raw/current/scripts/prefabs/kitcoonden.lua#L76-L87)、[回填监听](../../../raw/current/scripts/prefabs/kitcoon.lua#L318-L326)）。
- **边界：玩具没有阻挡碰撞**——构造段物理被注释，只有 0.25 的半径覆盖值供间距／选中查询用，玩家与小浣猫可直接穿过（[SetPhysicsRadiusOverride](../../../raw/current/scripts/entityscript.lua#L1351-L1353)）；托儿所有 0.5 的 `MakeSmallObstaclePhysics`。
- **检索口径**：`kitcoondecor` 本身**不是注册名**——`kitcoondecor.lua` 只注册 `kitcoondecor1`／`kitcoondecor2`（外加各自的套装与 placer）；不要把 `kitcoondecor` 当作第三种玩具去检索。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。逐行读 `kitcoonden.lua`（450 行）与 `kitcoondecor.lua`（193 行）全文；收容/激活/捉迷藏链读 `kitcoonden`／`activatable`／`hideandseekgame`／`hideandseekhider`／`hideandseekhidingspot`／`cattoy`／`playerprox` 组件与 `kitcoon.lua` 的变体计数及特殊小浣猫收集；部署包读 `prefabutil.lua` 第 76–176 行与 `deployable.lua` 的模式分支；烧毁读 `DefaultBurntStructureFn`／`DefaultBurntFn` 与 `lootdropper` 的 GenerateLoot／GetRecipeLoot／DropLoot；配方读 `recipes.lua`／`recipe.lua`（DeconstructRecipe 定义）与神龛 prototyper 树；名称 6 条 `.po` 精确键＋激活动词；常量 DEPLOYSPACING_RADIUS、KITCOON_*、HAMMER 两个百分率、SMALL_FUEL。未覆盖：`hideandseeker` 的超距离提醒细节（归组件页）、藏匿假身体符号偏移表、神龛布点与活动开关的世界生成、动画实际观感。
- 源码复核（2026-11-19）：特殊小浣猫改为"当场问世界"的监听回填口径（删"已放出过就不再给"）、写明计数恰好等于 8 的 `==` 判定与部署／遣返两种收容的有／无玩家路径；另按 R12 同一源码事实把套装"燃料值 15 秒"改为燃料值 15 与投火结算说明。重读 `prefabs/kitcoonden.lua`（34–88）、`prefabs/kitcoon.lua`（49–97、318–333）、`components/kitcoonden.lua`、`components/hideandseekhider.lua`（66–84）、`actions.lua`（4250–4261）、`prefabutil.lua`（120–157）、`components/fueled.lua`（197–328）、`prefabs/firepit.lua`（213–222）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/kitcoon-nametag|小浣猫项圈]]、[[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/year-events-index|新年活动设施索引]]。
