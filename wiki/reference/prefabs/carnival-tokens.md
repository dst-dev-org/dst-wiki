---
title: "鸦年华代币与奖票（carnival_gametoken、carnival_prizeticket）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华活动货币：代币是七个小游戏的入场费，主获取是良羽鸦 plaza 档用种子／金块换，另有小乌鸦投喂奖励与 DIY 球场退币（奖励回调无活动门禁，能否触发由现存宿主决定）；奖票按小游戏得分每 1 分发 1 张，在奖品摊位花 12～48 张换食物、装饰与装备。本页是活动货币获得与兑换流向的主章节。"
aliases: ["carnival_gametoken", "carnival_gametoken_multiple", "carnival_prizeticket", "鸦年华代币", "鸦年华奖票", "奖票", "Cawnival Token", "Prize Tickets", "嘉年华代币", "嘉年华奖券", "活动货币"]
tags: [prefab, item, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_gametoken.lua", "prefabs/carnival_prizeticket.lua", "prefabs/carnival_host.lua", "prefabs/carnival_prizebooth.lua", "prefabs/carnivalgame_common.lua", "prefabs/carnivalgame_feedchicks.lua", "prefabs/carnivalgame_golf_tee.lua", "prefabs/carnivalgame_golfgame.lua", "prefabs/carnivalgame_puckdrop.lua", "prefabs/carnivalgame_wheelspin.lua", "prefabs/carnival_cannons.lua", "prefabs/carnivaldecor_lamp.lua", "prefabs/carnivaldecor_eggride.lua", "prefabs/carnival_crowkid.lua", "prefabs/mole.lua", "prefabs/dustmoth.lua", "prefabs/dustmeringue.lua", "stategraphs/SGcarnival_crowkid.lua", "brains/carnival_hostbrain.lua", "brains/carnival_crowkidbrain.lua", "brains/dustmothbrain.lua", "recipes.lua", "recipes_filter.lua", "constants.lua", "tuning.lua", "prefablist.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸦年华代币与奖票（carnival_gametoken、carnival_prizeticket）

## 快速判断

- 职责与适用：两个可堆叠的活动货币物品，分工是"代币付入场、奖票领奖品"。适合查"小游戏结算发多少""摊位兑换花多少""想给自定义小游戏接一套门票/奖票结算"三类需求。[代币工厂](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L15-L59)、[奖票工厂](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L53-L96)
- 优先使用：查获得与消耗流向直接看[货币流向](#货币流向)；接自定义小游戏复用 carnivalgame_common 的 trader 门槛＋`_minigame_score` 结算模式，见[典型接入](#典型接入)；奖品摊位货架条目与玉米泥等食品数值归 [[reference/prefabs/carnival-food]] 等对应物品页。
- 重要副作用：代币带 `molebait`＋`bait`，`edible`（ELEMENTAL、2 饥饿）——**鼹鼠**会把它当元素食物吃掉并作饵；尘蛾食型同为 ELEMENTAL 但其 trader 接收端与地面寻食都另要求 `dustmothfood` 标签（全库唯一加标点是尘蛾酥 dustmeringue），代币**喂不进也扫不到**；落地 `SetSinks(true)` 掉进水里即沉没销毁；奖票每次落地 0.1 秒后尝试吸附 1 格内、容得下整叠的同类。[可食](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L37-L39)、[鼹鼠食谱](../../../raw/current/scripts/prefabs/mole.lua#L229-L229)、[尘蛾接收端](../../../raw/current/scripts/prefabs/dustmoth.lua#L62-L66)、[尘蛾寻食标签](../../../raw/current/scripts/brains/dustmothbrain.lua#L57-L86)、[唯一加标点](../../../raw/current/scripts/prefabs/dustmeringue.lua#L28)、[沉没](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L47)、[自动合堆](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L10-L24)
- 修改边界：小游戏玩法内部、良羽鸦／小乌鸦的活动 AI 与鸦年华树的生成流程不展开（设施侧归属另页）；两个货币本体只有本地动画（sparkle／堆叠档位），无独立 FX prefab。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnival_gametoken`（鸦年华代币，Cawnival Token） | 单工厂 `fn`：公共端 bank/build `carnival_gametoken`＋`molebait` 标签，**无漂浮组件**（全文无 MakeInventoryFloatable）→ 主模拟 edible(ELEMENTAL, hunger 2)＋tradable（`goldvalue` 行被注释，按默认 0）＋inspectable＋inventoryitem(`SetSinks(true)`)＋stackable(40)＋bait＋hauntable；`shine` 定时 4～9 秒重播 sparkle 动画 | 物品类别 `item`；本地表现无独立 FX。`TUNING.GOLD_VALUES.CARNIVAL_GAMETOKEN = 1` 存在但未接线。[工厂](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L15-L59)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343300-L343302)、[金值常量](../../../raw/current/scripts/tuning.lua#L1958) |
| `carnival_prizeticket`（奖票，Prize Tickets 实显"奖票"） | 单工厂 `fn`：公共端 bank/build `carnival_prizeticket`＋`cattoy` 标签＋漂浮(med, 0.68) → 主模拟 inventoryitem＋inspectable(`getstatus` 按堆叠档返回)＋stackable(60)＋fuel(TINY_FUEL)＋`MakeSmallBurnable`/`MakeSmallPropagator`＋hauntable；`on_landed` 起 0.1 秒尝试吸收 1 格内同 prefab 落地物；堆叠数变化按 1／2–5／>5 三档换图标与 idle/jostle 动画 | 物品类别 `item`；堆叠上限 TINYITEM=60，比代币高一档。[工厂](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L53-L96)、[合堆](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L8-L24)、[分档](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L26-L47)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343335-L343337)、[堆叠上限](../../../raw/current/scripts/tuning.lua#L83-L84) |

`carnival_gametoken_multiple` 不是独立 prefab，是良羽鸦摊位的配方条目名（1 金块 → `product="carnival_gametoken"`、`numtogive=3`）；`recipes_filter.lua` 里单独登记它只为制作栏显示。两个注册都在 [prefablist.lua](../../../raw/current/scripts/prefablist.lua#L215-L220)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`trader` | 六种站体共用 `carnivalgame_common` 的 `AbleToAcceptTest` 按 prefab 名只收 `carnival_gametoken`、收到即激活小游戏 | 仅主模拟；**高尔夫 tee 装自己的 `Trader_AbleToAcceptTest`，不走公共入口**：无所属球场→`false`（无拒绝理由）；有球场但 `CanStartGame` 为假（tee／hole 未都登记）→`false`＋`CARNIVALGAME_GOLFGAME_NOTREADY`；场已就绪但物品非代币→`false`＋`CARNIVALGAME_INVALID_ITEM`；`OnAcceptItem` 仍调 `golfgame.components.minigame:Activate`（仅在有 golfgame 时） | [[reference/components/trader]]；[通用站](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L169-L179)、[高尔夫 tee](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L245-L264)、[球场门槛](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L371-L374) |
| 组件：`stackable` | 代币 40、奖票 60；奖票按堆叠数三档换图标 | 主模拟构造；奖票图标切换在 `stacksizechange` 事件 | [常量](../../../raw/current/scripts/tuning.lua#L83-L84)、[图标切换](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L32-L47) |
| 组件：`edible`／`bait` | 代币 ELEMENTAL 食物（hunger 2）＋鼹鼠饵；奖票无 | 主模拟；无附加回调 | [代币](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L37-L54) |
| 组件：`fuel`／`burnable` | 奖票 TINY_FUEL 可作燃料、可点燃传播；代币无 | 主模拟 | [奖票](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L84-L88)、[常量](../../../raw/current/scripts/tuning.lua#L1683-L1684) |
| API：`Recipe2` 摊位条目 | 奖票 12/18/24/36/48 张换 21 条奖品（`CARNIVAL_PRIZESHOP_ONE`）；代币两条进货（`CARNIVAL_HOSTSHOP_THREE`） | 奖品摊位树＝1 级；良羽鸦 wander 树＝1 级、plaza 树＝3 级，代币只在 plaza 档 | [奖票条目](../../../raw/current/scripts/recipes.lua#L1197-L1217)、[代币条目](../../../raw/current/scripts/recipes.lua#L1220-L1223)、[科技树](../../../raw/current/scripts/tuning.lua#L1383-L1393)、[摊位接线](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L131-L135)、[host 接线](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L21) |
| 关联 Prefab：`carnival_cannons`／`carnivaldecor_eggride`／`carnivaldecor_lamp` | 三个设施都只收代币（同名 `AbleToAcceptTest`）；时长各表——礼炮 1 币 1 发、灯 1 币点亮一天（`CARNIVALDECOR_LAMP_TOKEN_TIME = total_day_time`）、蛋骑 1 币运转五天（`CARNIVALDECOR_EGGRIDE_TOKEN_TIME = total_day_time*5`） | 礼炮/蛋骑有未激活拒绝分支（`HasTag("inactive")` 才收币）；灯该分支被注释掉，点亮期间仍可投币续时 | [礼炮](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L75-L80)、[蛋骑](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L125-L133)、[灯](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L61-L68)、[两时长](../../../raw/current/scripts/tuning.lua#L6010-L6014) |
| 关联 Prefab：`carnival_crowkid` | 小乌鸦被投喂零食后抛 3–8 张奖票＋1 代币；作为观众按得分/幸运补抛奖票 | 主模拟；零食链与门禁见 [[reference/prefabs/carnival-food]] | [零食奖励](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L16-L38)、[观众补抛](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L212)、[既有核验](../prefabs/carnival-food.md#关联机制导航) |

## 货币流向

### 代币：获得 → 消耗

- 获得（三路）：①良羽鸦 plaza 摊位配方——种子×1 → 1 枚、金块×1 → 3 枚（[recipes.lua:1222-1223](../../../raw/current/scripts/recipes.lua#L1222-L1223)）；②customizable（DIY）高尔夫球场关闭时退回 1 枚（[退回](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L228-L232)，回调按设施 `customizable` 判定、无活动门禁）；③小乌鸦投喂零食的奖励回调直接生成 1 枚（[SG](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L20-L28)，回调同样无活动门禁；零食链归 [[reference/prefabs/carnival-food]]）。难度球场（easy/medium/hard 套件同为 plaza 档可购[recipes.lua:1230-1232](../../../raw/current/scripts/recipes.lua#L1230-L1232)）代币照常消耗且不返还，DIY 不计分（[不计分](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L243-L243)）。
- 消耗（四处）：7 个小游戏站台入场——feedchicks／herding／memory／puckdrop／shooting／wheelspin 六台共用 [carnivalgame_common.lua:169-174](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L169-L174) 的 `AbleToAcceptTest`（[接线](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L292-L293)）；**高尔夫 tee 走自己的回调**，三种拒绝分情况：无所属球场→`false`（理由为空）、有场但缺有效球座／球洞登记→`false`＋`CARNIVALGAME_GOLFGAME_NOTREADY`、场已就绪但物品错误→`false`＋`CARNIVALGAME_INVALID_ITEM`（[高尔夫 tee](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L245-L264)）；礼炮发射、蛋骑灯饰、灯饰点亮（见上表三行）。除 customizable 高尔夫退币外，其余入场费不返还。
- 门禁：三条来源都没有代币级的活动判断，门禁落在对应宿主实体上——良羽鸦本体在活动期外自毁（[carnival_host.lua:212-214](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)，构造期判定：活动结束后已在世界里的宿主不即时移除，读档重建时才消失），plaza 摊位配方随其 prototyper 存在；②③两路的奖励/退币回调本身**没有活动门禁**，能否触发取决于对应小乌鸦或球场实体是否还在，实体的生成与存续归各宿主页。

### 奖票：获得 → 兑换

- 获得：小游戏结束时按 `_minigame_score` 每 1 分抛 1 张（0.25 秒间隔）——六台站体是整数分、每分 1 张（例 [feedchicks.lua:222-229](../../../raw/current/scripts/prefabs/carnivalgame_feedchicks.lua#L222-L229)）；**高尔夫是例外**：它的 `_minigame_score` 来自球场结算分，可含小数（一杆进洞 easy/medium/hard＝12.5／25／37.5 分），球座 `SpawnRewards` 用 `for i=1,score` 整数步长只发 12／25／37 张、持续时间仍 `0.25*score`，击球显示另用实际击球数（赢时至多显示 10，[球座发奖](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L202-L221)），自定义球场直接结算 0 分、打赢也不发票（[球场结算](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L241-L262)）；小乌鸦被投喂零食后固定 3＋ceil(rand×5)＝3–8 张（[SG:20-25](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L20-L25)）；观众补抛——良羽鸦 ceil(得分/5) 张（0 分则不抛，[hostbrain:73-82](../../../raw/current/scripts/brains/carnival_hostbrain.lua#L73-L82)），小乌鸦在得分≥**16** 时抛 1 张（阈值表达式 `minigame._spectator_rewards_score or 16`，[crowkidbrain:203-212](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L203-L212)）：落球／转盘虽把 14／15 写在**站体组件的** `inst.components.minigame._spectator_rewards_score`（[落球](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L203-L215)、[转盘](../../../raw/current/scripts/prefabs/carnivalgame_wheelspin.lua#L340-L352)），但消费者拿到的是站体实体、读的是实体上的 `minigame._spectator_rewards_score`（scripts 下该字段仅三处匹配），读不到就取 16——这 14／15 是**未被当前消费者读取的设置值，原版生效阈值仍是 16**；此外还有独立的 `score>5` 幸运路径，命中也只是稍后（0.5＋随机×0.5 秒）尝试抛出 1 张（基础 0.25、每点幸运 +0.25，[crowkidbrain:182-213](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L182-L213)）。
- 兑换：奖品摊位（`carnival_prizebooth`）21 条配方按 12/18/24/36/48 张分价（[recipes.lua:1197-1217](../../../raw/current/scripts/recipes.lua#L1197-L1217)）；摊位树 `CARNIVAL_PRIZESHOP`＝1 级，活动期由良羽鸦售出摊位套件后自建。
- 常量：通用游戏时长 `CARNIVALGAME_DURATION = 30`（[tuning.lua:5967](../../../raw/current/scripts/tuning.lua#L5967)，[common.lua:224](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L224) 装载），高尔夫游戏单列 `CARNIVALGAME_GOLFGAME_DURATION = seg_time×1.5`＝45 秒（[golfgame.lua:839](../../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L839)、[tuning.lua:9588](../../../raw/current/scripts/tuning.lua#L9588)）；观众补抛基础概率 `CARNIVAL_CROWKID_TOSS_REWARD_CHANCE = 0.25`（[tuning.lua:9375](../../../raw/current/scripts/tuning.lua#L9375)）。

## 典型接入

### 给自定义小游戏接一套门票/奖票结算

- 前提与选择：模组站台挂 `minigame` 组件并复用 carnivalgame_common 的结构——用 `trader:SetAbleToAcceptTest` 按 prefab 名收代币（`trader` 组件构造时自行加同名标签，通用站与高尔夫 tee 都没在 pristine 前手工补）、得分写 `inst._minigame_score`、奖票在小游戏的 `SpawnRewards` 里按分抛（该函数与 `OnStopPlaying` 的返回值都是延时秒数，决定发奖和关台的先后）。
- 生效与撤销：`minigame:Activate()` 启动；计时到点先由 `FlagGameComplete` 置 outro、`RemoveGameItems`，再按 `OnStopPlaying` 的返回延时调 `SpawnRewards` 抛奖票，之后按发奖延时 `ShutdownGame`→`minigame:Deactivate` 才进 `OnDeactivateMinigame`（重开 trader、清零分数、`RemoveGameItems`、`OnDeactivateGame`）（[收尾与发奖](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L50-L69)、[关闭游戏](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L122-L143)）；通用时长 30 秒，高尔夫 45 秒（见[货币流向](#货币流向)常量条）。代币被 trader 收走即消耗，奖票落地自动合堆无需清理。
- 原版依据：[激活与结算链](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L55-L68)、[分数累加](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L194-L198)。完整造物工程参照 [[index/cookbook/index]] 与 [[cookbook/new-item]]。

## 常见陷阱与限制

- **边界：代币"可交易"未接金值**——`tradable` 组件挂着，但 `goldvalue` 赋值行被注释（[carnival_gametoken.lua:41-42](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L41-L42)），`TUNING.GOLD_VALUES.CARNIVAL_GAMETOKEN = 1` 是死数据；卖猪王换不到金块。奖票连 `tradable` 都没有。
- **边界：代币只会被鼹鼠吃掉**——ELEMENTAL 档食物的食者是鼹鼠与尘蛾，但只有鼹鼠真的吃代币：尘蛾的 trader 接收端要求 `dustmothfood` 标签（[dustmoth.lua:62-66](../../../raw/current/scripts/prefabs/dustmoth.lua#L62-L66)），地面寻食同样按该标签找（[dustmothbrain.lua:57-86](../../../raw/current/scripts/brains/dustmothbrain.lua#L57-L86)），而全库给 `dustmothfood` 加标的只有尘蛾酥 dustmeringue（[dustmeringue.lua:28](../../../raw/current/scripts/prefabs/dustmeringue.lua#L28)）——代币对尘蛾只是食谱类型相容（同 ELEMENTAL 食型），喂食与寻食链都匹配不到。鼹鼠侧照旧：2 点饥饿的口粮兼 `molebait`＋`bait` 饵（[组件行](../../../raw/current/scripts/prefabs/carnival_gametoken.lua#L37-L54)）。
- **边界：奖票自动合堆每次落地只调度一次，且目标要容得下来源整叠**——`on_landed` 事件每次只排一个 0.1 秒后的合堆任务（[carnival_prizeticket.lua:92](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L92)）；候选是 1 格内"已落地、可与自身合堆、且剩余空间 ≥ 来源整叠"的同类，动作是**目标收下来源**（`item.components.stackable:Put(inst)`，[MergeStacks](../../../raw/current/scripts/prefabs/carnival_prizeticket.lua#L8-L24)）；游戏内抛出的多张奖票散落后靠各自的落地事件逐步并成大堆，是这条规则的表现而非额外逻辑。
- **误区：代币可从任何档位的良羽鸦摊位买到**——两条代币配方都是 `CARNIVAL_HOSTSHOP_THREE`，只有 plaza 档（`CARNIVAL_HOSTSHOP_PLAZA`＝3 级）满足；wander 档只有鸦年华树苗（[配方](../../../raw/current/scripts/recipes.lua#L1220-L1223)、[树](../../../raw/current/scripts/tuning.lua#L1387-L1393)）。

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。逐行实读 carnival_gametoken.lua、carnival_prizeticket.lua 全文；结算链核对 7 个小游戏文件的 SpawnRewards（feedchicks/golf_tee/memory/herding/puckdrop/shooting/wheelspin 逐一读 spawnticket/SpawnRewards 段）＋golf refund 分支；观众补抛两 brain 段与 SG DropRewards 段；摊位/礼炮/蛋骑/灯的 AbleToAcceptTest 段与灯时长常量；配方行、科技树两档、recipes_filter 登记位、prefablist 两行；.po 三名称键实读；ELEMENTAL 食性反查消费端（FOODGROUP.OMNI 不含 ELEMENTAL，实际食者 mole.lua/dustmoth.lua 两条 SetDiet）。交叉复用既有页核验：小乌鸦零食链取 [[reference/prefabs/carnival-food]] 同版结论。未覆盖：7 个小游戏各自的玩法结算细节（只核了入口费与 SpawnRewards 分支）、crowkid minigame_spectator 组件内部、luck 抽签 `GetEntitiesLuckChance` 的聚合语义（按调用点写为"参与者幸运提升"）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
