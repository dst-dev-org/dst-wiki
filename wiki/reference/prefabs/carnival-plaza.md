---
title: "鸦年华树与广场（carnival_plaza）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华广场树本体与它的部署包：8 格内鸦年华装饰按分值累计出 1～3 级（每级换树干／层板美术并改小乌鸦上限 1/2/4），活动期才挂 activatable（可敲铃召唤良羽鸦），注册进广场表与挂 childspawner 还要世界存在 carnivalevent 组件；本页同时是本组「部署包三件套、包体堆叠参数、拆除返还口径」的主章节；拆除两条路径都返还树苗——砍倒掉 1 个（ceil(1×0.5)），拆解杖 100% 返还 1 个。"
aliases: ["carnival_plaza", "carnival_plaza_kit", "carnival_plaza_kit_placer", "鸦年华树", "鸦年华树苗", "广场树", "嘉年华广场", "鸦年华广场", "Cawnival Tree", "Cawnival Sapling"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_plaza.lua", "components/carnivaldecorranker.lua", "components/carnivaldecor.lua", "components/carnivalevent.lua", "components/childspawner.lua", "components/deployhelper.lua", "components/sheltered.lua", "components/workable.lua", "components/lootdropper.lua", "prefabs/carnival_host.lua", "prefabs/carnival_crowkid.lua", "prefabs/carnivalgame_common.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "components/playercontroller.lua", "components/inventoryitem_replica.lua", "components/deployable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸦年华树与广场（carnival_plaza）

## 快速判断

- 职责与适用：`prefabs/carnival_plaza.lua` 只注册一棵树（简中「鸦年华树」），另有包体 `carnival_plaza_kit`（「鸦年华树苗」）与 placer。它是鸦年华场地的**装饰计数器与活动锚点**：数周围装饰定美术等级、按等级放小乌鸦、敲树铃召唤良羽鸦、作为遮雨点；适合查「广场怎么升级／为什么没有小乌鸦／为什么敲铃没反应」。[工厂与注册](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L473-L475)
- 优先使用：等级算法与美术见[广场树的装饰等级](#广场树的装饰等级)；活动门禁与宿主接线见[活动开放条件与宿主协作](#活动开放条件与宿主协作)；本组在部署包上的传参、拆除与返还差异见[部署包与部署产物（本组差异）](#部署包与部署产物本组差异)，包工厂本身的通则（参数位、包侧组件、堆叠、部署回调）见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]。
- 重要副作用：等级上限 3 级（≥200 分）且**不是**商店等级，改的是树的美术与小乌鸦上限 1／2／4；砍倒（CHOP，默认工作量 10）后 `shelter` 标签摘除、14 帧震屏、动画结束即删、掉 1 个树苗（无其他材料）；活动期内且世界存在 `carnivalevent` 组件时，在 0 帧后注册进 `carnivalevent`，被移除时注销。
- 修改边界：落叶特效细节归 [[reference/prefabs/green_leaves]]，代币与奖票流向归 [[reference/prefabs/carnival-tokens]]，良羽鸦 AI 与商店货架、小乌鸦行为归各自页；本页未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnival_plaza`（鸦年华树） | `fn`：公共端 Transform／AnimState／SoundEmitter／MiniMapEntity／Network＋`idle`（循环），标签 `carnivaldecor_ranker`＋`carnival_plaza`＋`structure`＋`carnivalgame_part`＋`shelter`，`SetDeploySmartRadius(DEPLOYSPACING_RADIUS[DEPLOYSPACING.DEFAULT] / 2)`、`MakeObstaclePhysics(.4)`、小地图图标 `carnival_plaza.png`；非专服端另建地板与 `deployhelper`；主模拟挂 `inspectable(getstatus)`、`savedrotation`、`lootdropper`、`carnivaldecorranker`；活动成立才挂 `activatable`，世界另有 `carnivalevent` 时才注册广场并挂 `childspawner` | 单一形态，无季节变体；无 `carnivaldecor` 组件（自己是计分端，不给自己计分）。[构造](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L348-L450) |
| `carnival_plaza_kit`（鸦年华树苗） | `MakeDeployableKitItem` 第 11 形参（`stack_size`）**未传** → 无 `stackable` 组件，一次一件 | 动画 `kit_item`、bank／build 与本体同、漂浮 `{size = "med", scale = 0.77}`、燃料 `{fuelvalue = TUNING.LARGE_FUEL}`（`seg_time * 6`）；`deployable_data` 自带 `deploymode = DEPLOYMODE.CUSTOM` 与 `custom_candeploy_fn`。[包体](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L474-L474)、[常量](../../../raw/current/scripts/tuning.lua#L1687) |
| `carnival_plaza_kit_placer` | `MakePlacer`，`postinit_fn` 在预览件上再跑一次 `CreateFloor` 显示地板 | 第 9 形参 `fixedcameraoffset` 传 90，`anim` 为 `idle`。[placer](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L469-L475) |

`custom_candeploy_fn` 只在**放置广场**时执行：以落点为中心、半径 6 环上按 45° 步长取 i=0…8 共 9 次地形采样（几何上只落成 8 个位置，0° 与 360° 同向；按 `sin/cos` 计算，不承诺引擎侧坐标逐位相等），每个点都要 `IsAboveGroundAtPoint`；之后才要求 `CanDeployAtPoint` 通过、落点本身在陆地上、**落点 8 格内 `carnivalgame_part` 实体计数为 0**（本体自己带这个标签，构造时生成的 5 格环 blocker 也带，所以两个广场挤不到一起）。这 8 格是**本套装自己的**门禁，别外推到其他小游戏，见[常见陷阱与限制](#常见陷阱与限制)。[部署限制](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L452-L467)、[标签](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L367-L371)

无论活动是否开启，构造时都会以 5 格半径做 9 次调用生成 `carnivalgame_placementblocker`（作为本体的引擎子实体）——这段循环在活动门禁之外。**别和上一条的 6 格环混起来**：6 格环是部署时对新落点周围的地形采样（只判陆地），5 格环是构造时生成的占地 blocker（带 `carnivalgame_part` 标签，会进入别人的标签计数）。9 次调用在几何上同样只对应 8 个位置（0° 与 360° 同向），同样不承诺引擎坐标逐位相等。这是广场占地的实现，不是可玩对象。[占位器](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L444-L447)、[生成器](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L315-L324)、[blocker 标签](../../../raw/current/scripts/prefabs/carnivalgame_placementblocker.lua#L7-L9)

### 部署包与部署产物（本组差异）

树苗由 [[reference/prefabs/carnival-crows#良羽鸦开店与鸣铃|良羽鸦]] 出售。进入部署模式后，玩家的 `playercontroller` 从物品 replica 取 `kit prefab + "_placer"`、在本地生成预览，并把预览测试接到该物品的 `CanDeploy`。广场预览的本地地板由 `CreateFloor` 创建并用 `LinkEntity` 交给预览组件着色。树苗包自身设 `DEPLOYMODE.CUSTOM`，主模拟 `Deployable:Deploy` 复查落点，纯客户端 replica 也走对应的 `_custom_candeploy_fn`。通过后，主模拟的包体部署回调生成 `carnival_plaza` 并发送 `onbuilt`。共用工厂见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]。[货源](../../../raw/current/scripts/recipes.lua#L1220) [预览消费](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2929) [命名与客户端检查](../../../raw/current/scripts/components/inventoryitem_replica.lua#L327-L369) [预览与地板](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L178-L211) [套装配置](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L452-L475) [主模拟检查](../../../raw/current/scripts/components/deployable.lua#L123-L146) [生成广场](../../../raw/current/scripts/prefabutil.lua#L67-L74)

本节只写**经营设施这一组**（礼炮／广场／奖品摊位）在部署包与部署产物上的用法与差异——三件套的组成、本组各页的实际传参、拆除与返还口径。包工厂本身的通则（`MakeDeployableKitItem` 的参数位、包侧组件、堆叠语义、部署回调）是**全批唯一入口**，维护在 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；本节不重复定义通则，只记本组差异。

- **三件套**：结构本体 `<name>`、包体 `<name>_kit`（`MakeDeployableKitItem`）、预览件 `<name>_kit_placer`（`MakePlacer`）。包体是纯物品：`inventoryitem`＋`deploykititem` 标签＋`deployable`，可选 `floatable`／`stackable`／`fuel`／`hauntable`；placer 只有 `CLASSIFIED`／`NOCLICK`／`placer` 标签、`persists = false`，**不是物品、不进包、不算正文对象**。[包体工厂](../../../raw/current/scripts/prefabutil.lua#L76-L135)、[placer 工厂](../../../raw/current/scripts/prefabutil.lua#L1-L69)
- **包本体堆叠参数要分开记**：`stack_size` 是 `MakeDeployableKitItem` 的第 11 个形参，只有传了才 `AddComponent("stackable")` 并设 `maxsize`；`floatable_data`（第 7）与 `burnable.fuelvalue`（第 9）是彼此独立的参数。**本次实际传入值**：礼炮传 `TUNING.STACK_SIZE_LARGEITEM`＝10（可堆 10），广场与奖品摊位都**没传** → 无堆叠组件（一件一格、不可叠）。[堆叠装配](../../../raw/current/scripts/prefabutil.lua#L132-L135)、[礼炮包体](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L188-L193)
- **部署产物与销毁**：`deployablekititem_ondeploy` 生成结构、`SetPosition`、向结构推 `onbuilt`（含 `builder`／`pos`／`rot`），最后把包体 `Remove`；结构侧 `onbuilt` 负责落位动画与旋转（广场走 `savedrotation`）。拆除各走自己的 `workable`，**工作量不同**：广场是 `CHOP` 且未调 `SetWorkLeft`（取组件默认工作量 10；工具 `effectiveness` 为 1 时即 10 下、为 2 时 5 下），礼炮与摊位是 `HAMMER` 1 下。三者都未设 `loot` 表，但 `lootdropper` 构造即 `droprecipeloot = true`，`GenerateLoot` 在 `self.loot` 为空时仍读 `AllRecipes[self.inst.prefab]`，而三个 prefab 名下都注册了拆解配方 → 毁坏时按 `ceil(1 × 0.5)` 掉 1 个对应套件（广场掉 1 个树苗），拆解杖另按 100% 返还 1 个；**不是拆掉即无返还**。[部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[广场拆除](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L430-L433)、[默认工作量](../../../raw/current/scripts/components/workable.lua#L27-L35)、[默认返还配方](../../../raw/current/scripts/components/lootdropper.lua#L14-L14)、[配方回读](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1595-L1601)
- **预览辅助环**：礼炮与摊位的 placer `postinit_fn` 把 `deployhelper_key` 设为 `"carnival_plaza_decor"`；广场自己的 placer `postinit` 是 `placerdecor(inst)`，只再跑一次 `CreateFloor` 显示地板，**不设该键**。玩家手持带键的 placer 时 `placer` 每帧以 64 半径调 `TriggerDeployHelpers`，命中广场的 `deployhelper`（`AddKeyFilter("carnival_plaza_decor")`）→ 广场上亮出辅助环并高亮（`GetCurrentPlatform() == nil` 且距广场 ≤ `CARNIVAL_DECOR_RANK_RANGE`＝8 时变绿）。[触发](../../../raw/current/scripts/components/placer.lua#L530-L535)、[过滤](../../../raw/current/scripts/components/deployhelper.lua#L4-L14)、[广场侧](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L288-L300)、[广场 placer](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L469-L471)、[礼炮 placer](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L184-L186)、[摊位 placer](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L164-L166)

### 广场树的装饰等级

计分端是 `carnivaldecorranker`：构造时加 `carnivaldecor_ranker` 标签并 0 帧后 `recalculate_decor`——以本体位置为心、半径 `TUNING.CARNIVAL_DECOR_RANK_RANGE`（8）找带 `carnivaldecor` 标签的实体，只收 `GetCurrentPlatform() == nil`（落地、不在船上）的那些，记其 `carnivaldecor:GetDecorValue()`；随后 `UpdateDecorValue` 求总和并算 **`rank = min(floor(总分 / TUNING.CARNIVAL_DECOR_VALUE_PER_RANK) + 1, TUNING.CARNIVAL_DECOR_RANK_MAX)`**，即 0～99 分 1 级、100～199 分 2 级、≥200 分 3 级（每 100 分一级、封顶 3）。[公式](../../../raw/current/scripts/components/carnivaldecorranker.lua#L32-L45)、[常量](../../../raw/current/scripts/tuning.lua#L5961-L5963)

日常增量靠装饰侧：`carnivaldecor` 构造（非 `POPULATING`）时 0 帧后找 8 格内的 ranker 并 `AddDecor`，移除时 `RemoveDecor`，两边都会立即重算并触发 `onrankchanged`（仅等级变化时）。已核验的装饰分值：礼炮 18、摆件两件 `carnivaldecor_plant`（微型树）与 `carnivaldecor_banner`（光线捕捉器）各 24、蛋骑 36、灯 48、盲盒雕塑按稀有度表取、**奖品摊位只加了组件未设 `value`，用组件默认值 1**。24 分属那两件注册，不存在名为 `carnival_decor` 的 prefab（那是文件名）；命名陷阱与两件的构造见 [[reference/prefabs/carnival-decor#常见陷阱与限制]]。[装饰侧](../../../raw/current/scripts/components/carnivaldecor.lua#L4-L44)、[分值](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L135-L136)、[两件注册名](../../../raw/current/scripts/prefabs/carnival_decor.lua#L4-L16)、[24 分](../../../raw/current/scripts/prefabs/carnival_decor.lua#L87-L88)、[摊位默认值](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L131-L135)

等级变化按方向换美术与音效：升 1→2 播 `upgrade_1to2`、2→3 播 `upgrade_2to3`、降级播 `downgrade_3to2`／`downgrade_2to1`；`trunk` 与 `trunk_painted` 二选一，`level2`／`level3` 两个层板符号按级显示。构造末尾以 `snap_animations = true` 直调 `UpdateArtForRank(1, 1, true)`，读档重建不会重放升级动画（`POPULATING` 期也不会）。[美术切换](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L87-L136)、[构造末次](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L438-L438)

同一回调还改小乌鸦上限：`max_crows = 新等级 + (新等级 == 3 and 1 or 0)` → **1 级 1 只、2 级 2 只、3 级 4 只**（不是 1/2/3）；缩额时先扣 `childreninside`，再对多出来的 `childrenoutside` 置 `ShouldFlyAway` 并推 `detachchild` 让它们飞走。examine 状态返回 `"LEVEL_" .. rank`，但简中只配了 `GENERIC`／`LEVEL_2`／`LEVEL_3`，**1 级回落 `GENERIC` 文案**。[乌鸦上限](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L138-L166)、[状态串](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L168-L170)、[文案键](../../../raw/current/scripts/languages/chinese_s.po#L10565-L10577)、[回退规则](../../../raw/current/scripts/stringutil.lua#L1-L23)

### 活动开放条件与宿主协作

世界活动开关见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]，良羽鸦和小乌鸦的生成、商店与奖励见 [[reference/prefabs/carnival-crows|良羽鸦与小乌鸦]]。

门禁在**构造时**分两层：外层 `if IsSpecialEventActive(SPECIAL_EVENTS.CARNIVAL) then` 只决定要不要 `activatable`（`standingaction = true`、`OnActivate`）；内层再要求 `TheWorld.components.carnivalevent ~= nil`，才在 0 帧后 `RegisterPlaza(inst)`、监听 `onremove` 注销，并挂 `childspawner`（`carnival_crowkid`，初始上限 1、`childreninside = 0`、`SetRegenPeriod(4, 0)`、`SetSpawnPeriod(5, 5)`、`spawnradius {min = 2, max = 6}`、`spawn_height = 30`、`allowboats = false`、`canspawnfn = IsSafeToSpawnCrowKid`、出生即 `glide`）。注册是**延迟到 0 帧任务里再判一次** `carnivalevent` 是否还在，不是构造当帧同步注册。所以「活动成立」只是挂 `activatable` 的条件，不等于广场一定进表、一定有小乌鸦。活动外建成的树仍升级、仍可砍、仍遮雨，但**没有铃、没有小乌鸦、不进广场表**；活动开始也不会给已存在的树补挂这些组件。[活动门禁](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L428)、[安全生成判定](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L19-L29)

敲铃链路：`GetActivateVerb` 返回 `"SUMMONHOST"`（简中动词「鸣响」）→ `OnActivate` 播 `ringing`→`idle` 并放 `summerevent/plaza/ringing`，然后 `carnivalevent:SummonHost(inst)`；没有活动组件时返回 `false, "NOCARNIVAL"`。`SummonHost` 只是转调当前宿主 `carnival_host:SummonedToPlaza(plaza)`，宿主侧再验：目标必须带 `carnival_plaza` 标签、`summoncooldown` 为空、无 `busy` 标签、SG 不在 `flight`（否则 `false, "HOSTBUSY"`），通过才记 `home` 点、开 15 秒冷却并 `glide`／`flyaway` 飞过来。[激活动作](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L248-L285)、[事件组件](../../../raw/current/scripts/components/carnivalevent.lua#L87-L115)、[宿主门禁](../../../raw/current/scripts/prefabs/carnival_host.lua#L74-L110)

每次 `RegisterPlaza` 都把广场写入 `_plazas`，并向世界推 `ms_carnivalplazabuilt`。满足构造门禁的广场在读档重建时也会安排登记。仍在监听的良羽鸦首次收到通知时，先置 `hassold_plaza`／`hasbeento_plaza` 并把自身 prototyper 树换成 `CARNIVAL_HOSTSHOP_PLAZA`，再注销监听，最后调用 `OnSummonedToPlaza` 尝试飞到广场。若召唤因 `HOSTBUSY` 被拒，两个标记、货架和监听状态仍保留已写入的结果。移除的广场由 `onremove` → `UnregisterPlaza` 从表里清掉。[构造登记](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L413) [注册与清除](../../../raw/current/scripts/components/carnivalevent.lua#L87-L96) [召唤门禁与通知次序](../../../raw/current/scripts/prefabs/carnival_host.lua#L74-L114)

良羽鸦初始使用 `CARNIVAL_HOSTSHOP_WANDER`（`CARNIVAL_HOSTSHOP = 1`）。该个体首次售出 `carnival_plaza_kit`、首次收到广场登记通知或成功响应召唤时，货架切到 `CARNIVAL_HOSTSHOP_PLAZA`（`= 3`），并随 `hassold_plaza` 存读档。`carnival_plaza_kit` 本身是 `CARNIVAL_HOSTSHOP_ONE`（1 金块＋3 种子），奖品摊位套件、代币等需要宿主提供 `CARNIVAL_HOSTSHOP_THREE`。[货架切换](../../../raw/current/scripts/prefabs/carnival_host.lua#L15-L24) [购买回调](../../../raw/current/scripts/prefabs/carnival_host.lua#L54-L66) [召唤与存读档](../../../raw/current/scripts/prefabs/carnival_host.lua#L90-L133) [科技树](../../../raw/current/scripts/tuning.lua#L1387-L1393) [配方](../../../raw/current/scripts/recipes.lua#L1220-L1223)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`carnivaldecorranker` | 本页核心：8 格内装饰求和 → 1～3 级；`onrankchanged` 换美术并改小乌鸦上限 | 主模拟；构造时 0 帧重算，装饰进出即时重算 | [[reference/components/carnivaldecorranker]]；[组件](../../../raw/current/scripts/components/carnivaldecorranker.lua#L2-L30) |
| 组件：`childspawner` | 只在「活动成立且世界有 `carnivalevent`」时挂；`childname = "carnival_crowkid"`，上限随等级 1／2／4 | 主模拟；`StartSpawning` 在构造末启动 | [[reference/components/childspawner]]；[配置](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L407-L427) |
| 组件：`activatable` | 活动期才挂，`standingaction`＋`OnActivate`＝敲铃召唤；砍倒时置 `inactive = false` | 主模拟；`_choppeddown` 后 `OnActivate` 直接返回 false | [[reference/components/activatable]]；[接线](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L405) |
| 组件：`workable` | CHOP：每次敲击播 `hit`＋橙／黄落叶，工作量取组件默认 10；砍完播 `fallleft`／`fallright` 倒地 | 主模拟；`SetWorkLeft` 未调用 | [[reference/components/workable]]；[接线](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L430-L433)、[默认量](../../../raw/current/scripts/components/workable.lua#L27-L35) |
| 组件：`deployhelper`（非专服） | `AddKeyFilter("carnival_plaza_decor")`＋`onenablehelper`，为 `deployhelper_key` 相同的 placer 亮辅助环 | 仅非专服端；`OnEntitySleep` 时从全局表摘除 | [[reference/components/deployhelper]]；[广场侧](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L379-L385) |
| 组件：`savedrotation`／`lootdropper` | 记住部署旋转（`onbuilt` 里按 `data.rot` 设朝向）；未设 `loot`，默认 `droprecipeloot` 按拆解配方掉 1 个树苗 | 主模拟 | [接线](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L396-L397) |
| 标签：`shelter` | 玩家 2 格内的 `shelter` 实体令其进入 sheltered（遮雨／隔热），砍倒时 `RemoveTag("shelter")` | 双端标签；玩家侧 `sheltered` 每帧 `CountEntities(..., 2, {"shelter"})` | [[reference/components/sheltered]]；[判定](../../../raw/current/scripts/components/sheltered.lua#L63-L85) |
| API：世界事件 `ms_carnivalplazabuilt` | `carnivalevent:RegisterPlaza` 每次登记时推送。仍在监听的良羽鸦首次收到后切 3 级货架、取消监听再尝试召唤 | 主模拟世界事件 | [推送](../../../raw/current/scripts/components/carnivalevent.lua#L87-L90) [监听](../../../raw/current/scripts/prefabs/carnival_host.lua#L200-L203) [回调](../../../raw/current/scripts/prefabs/carnival_host.lua#L108-L114) |
| API：`playcarnivalmusic` | 玩家在 `TUNING.CARNIVAL_THEME_MUSIC_RANGE`（12）内时每秒向 `ThePlayer` 推一次 `playcarnivalmusic, false`。音乐任务分两处、守的不是同一件事：①**非主模拟端**（`if not TheWorld.ismastersim` 分支）构造时直接 `DoPeriodicTask(1, UpdateGameMusic)` 再 `return`，这里没有 `IsDedicated` 判断；②**主模拟端**另挂 `entitywake`／`entitysleep`，`event_OnEntityWake` 里才用 `not TheNet:IsDedicated()` 排除专服。构造前的 `if not TheNet:IsDedicated()` 管的是**地板与 deployhelper** 那条分支，与音乐任务无关 | 客户端表现；专服不跑音乐任务（在主模拟 wake handler 里排除） | [更新](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L252-L268)、[客户端分支](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L387-L391)、[地板／deployhelper](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L379-L385)、[唤醒接线](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L440-L441) |
| 关联 Prefab：`carnival_crowkid` | `childspawner` 生成的小乌鸦，出生走 `glide`；数量由等级决定 | 主模拟；`IsSafeToSpawnCrowKid` 排除月雹与 10 格内 hostile | [[reference/prefabs/carnival-crows#活动启用与生成|小乌鸦的生成与飞离]] [生成回调](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L27-L29) |
| 关联 Prefab：`orange_leaves_chop`／`yellow_leaves_chop` | 每次敲击**必出其一**（各 50%），落点 y 抬升 `math.random()`；不用绿／红 | 主模拟；`prefabs` 表已声明 | [[reference/prefabs/green_leaves#关联机制导航]]；[调用](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L43-L44) |
| 关联 Prefab：`carnivalgame_placementblocker` | 构造时（**不看活动期**）以 5 格半径做 9 次调用生成占位器；i=0 与 i=8 重合，实为 8 个唯一位置，作为本体的引擎子实体占地 | 主模拟 | [生成](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L444-L447)、[工厂](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L315-L324) |
| 资源 | 本体 assets＝`anim/carnival_plaza.zip`＋`anim/carnival_plaza_floor.zip`＋`anim/firefighter_placement.zip`（辅助环用）；包体复用本体 assets | 包内容未解包 | [assets](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L4-L17) |
| 名称 | `STRINGS.NAMES.CARNIVAL_PLAZA`＝鸦年华树、`CARNIVAL_PLAZA_KIT`＝鸦年华树苗 | 显示名按 prefab 名取 | [两键](../../../raw/current/scripts/languages/chinese_s.po#L343315-L343322) |

## 常见陷阱与限制

- **广场装饰等级与商店科技各有条件。** 树上的 1～3 级来自 8 格内装饰分值（`floor(总分/100)+1`，封顶 3），用于美术与小乌鸦上限。良羽鸦自己的 `CARNIVAL_HOSTSHOP` 则在该个体首次售出树苗、首次收到广场登记通知或成功响应召唤时从 1 切到 3。[等级公式](../../../raw/current/scripts/components/carnivaldecorranker.lua#L32-L45) [售出触发](../../../raw/current/scripts/prefabs/carnival_host.lua#L54-L66) [通知与召唤触发](../../../raw/current/scripts/prefabs/carnival_host.lua#L90-L114)
- **误区：小乌鸦随等级线性增加**。`max_crows = 等级 + (等级 == 3 and 1 or 0)`，实测梯度是 1／2／4，3 级多出的一只是特例。[上限](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L145-L146)
- **边界：只有落地装饰计分**。两边都过滤 `GetCurrentPlatform() ~= nil` 的实体（船上／平台上不计），且必须在 8 格半径内；把装饰摆在广场外圈就白摆。同理，奖品摊位挂着 `carnivaldecor` 但没设 `value`，只按默认 1 分算。[计分过滤](../../../raw/current/scripts/components/carnivaldecorranker.lua#L2-L13)、[摊位默认值](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L127-L129)
- **边界：活动门禁是构造期判定**。活动外建成或活动外读档重建的广场没有 `activatable`；没有 `carnivalevent` 组件时也不会注册、不会挂 `childspawner`，活动开始都不会补上。反之活动结束后已在世界里的广场不会自毁（它的存活由玩家砍伐决定），敲铃时宿主可能已不在。宿主同样只在构造期判定：活动未开启时宿主**不是在构造里同步删除**，而是在构造末尾排一个 0 延迟任务 `DoTaskInTime(0, inst.Remove)`（任务轮询时才删，同一帧内实体仍短暂存在）；活动结束后已在世界中的宿主不自毁，读档重建时才会被这条构造期任务删掉。[门禁](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L402-L428)、[宿主自毁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)
- **边界：砍倒掉 1 个树苗，不是永久无返还**。`chop_down_tree` 先 `DropLoot`（默认 `droprecipeloot` 读 `DeconstructRecipe("carnival_plaza", {carnival_plaza_kit×1})` → `ceil(1 × 0.5)`＝1 个树苗），再摘 `shelter`、置 `persists = false`，`animover` 后 `Remove`，14 帧后另有全场震屏。掉落**只有树苗**，没有木头等其他材料；等级不是存档属性，而由周围装饰实时算出，树苗本身不携带等级与已计分值。拆解杖按 100% 返还 1 个树苗（`destroystructure` 直接生成并删除本体，不走砍伐动画）。[倒地](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L52-L85)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1600)、[拆解杖](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L680)
- **边界：8 格 `carnivalgame_part` 计数是广场套装自己的门禁，不是给小游戏设的反向禁摆区**。这条检查只在「放置**广场**」时执行，对象是新落点 8 格内的该标签计数。别把它推成「广场周围 8 格不能落小游戏」——**谁在放、就测谁自己的距离**：弹珠台套装查落点 4.25 格内的 `carnivalgame_part`；高尔夫 tee 反而把 `carnivalgame_part` 放进放置净空的**忽略表**，改查「当前制作站是 `carnivalgame_golfgame` 且落点在球场区域内」。所以距广场中心 7 格处落一套小游戏，引擎不会因「7 < 8」直接拒绝；能否落下取决于该套装自己的检查（例如弹珠台会数到广场 5 格环上的 blocker 而可能被拒），也不代表其他检查一定通过。[本套装门禁](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L452-L467)、[弹珠台 4.25](../../../raw/current/scripts/prefabs/carnivalgame_puckdrop.lua#L245-L253)、[高尔夫 tee](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L467-L487)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行实读 carnival_plaza.lua 全文；核验注册与三件套、部署限制与占位器、等级公式与美术／音效分支、乌鸦上限梯度、活动门禁与注册注销、敲铃→SummonHost→宿主门禁链、宿主货架切换与配方科技档；跨文件核验 carnivaldecor／carnivaldecorranker 的计数与过滤、carnivalevent 的注册与事件、childspawner 参数语义、deployhelper 触发路径、sheltered 的 2 格判定、workable 默认工作量、空 `loot` 表下 `droprecipeloot` 返还、`destroystructure` 的 100% 返还公式与 examine 的 `GENERIC` 回退。外部复检补核：部署门禁只在广场套装执行（对比 `carnivalgame_puckdrop` 的 4.25 格计数与 `carnivalgame_golf_tee` 的忽略表＋球场区域条件）、6 格地形采样与 5 格 blocker 环的用途区分、`activatable` 与「注册＋childspawner」的两层条件、0 帧延迟注册的二次判定、宿主 `DoTaskInTime(0, Remove)` 与同步删除的区别，以及音乐链的端归属（构造期 `not TheNet:IsDedicated()` 守地板／deployhelper、非主模拟分支直接排任务、主模拟 wake handler 才另设专服守卫）。落叶生成与 `.po` 两名称键、`LEVEL_2`／`LEVEL_3` 键已复核（落叶细节沿用 [[reference/prefabs/green_leaves]] 的同版结论）。未覆盖：乌鸦 AI 与零食链（归 [[reference/prefabs/carnival-crows#小乌鸦投喂与观赛|小乌鸦投喂与观赛]]）、宿主 AI 状态机、动画时长与外观、活动结束到宿主自毁的时序、运行验证。
- Steam buildid 26797476 定向核验树苗的预览注册、名称消费、地板接线及两端 `CUSTOM` 部署检查，也核验广场构造登记通知、良羽鸦扩货和注销监听的顺序及召唤失败分支。
- 游戏运行：未运行游戏；validation 保持 source-reviewed。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
