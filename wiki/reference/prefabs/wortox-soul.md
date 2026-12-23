---
title: "沃拓克斯之魂（wortox_soul）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "沃拓克斯的灵魂资源物品：由带魂目标死亡/被谋杀/陷阱捕获按数量结算生成、以投射物飞向拾魂者，也可由双尾心自用施法或腐坏返还；落地 1 秒后范围治疗并消散、入包持久保存，被灵魂跳消耗、可被沃拓克斯食用，也是灵魂罐（B23 待建）的唯一收纳物。"
aliases: ["wortox_soul", "灵魂", "Soul", "沃拓克斯灵魂", "沃拓克斯之魂"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wortox_soul.lua", "prefabs/wortox_soul_common.lua", "prefabs/wortox_soul_spawn.lua", "prefabs/wortox.lua", "components/soul.lua", "components/souleater.lua", "components/rechargeable.lua", "components/inventoryitem_replica.lua", "components/stackable.lua", "components/container_replica.lua", "prefabs/inventoryitem_classified.lua", "components/trap.lua", "containers.lua", "componentutil.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "entityreplica.lua", "prefabs/wortox_souljar.lua", "fx.lua", "widgets/invslot.lua", "widgets/itemtile.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃拓克斯之魂（wortox_soul）

## 快速判断

- 职责与适用：沃拓克斯的资源型物品与能力货币。主体是单一注册 `wortox_soul`；生成、治疗与计数逻辑集中在共享文件 `wortox_soul_common.lua`，投放由独立投射物注册 `wortox_soul_spawn` 完成。资源回收与消费链覆盖本页；沃拓克斯角色侧的超载、倾向与技能树归角色页后续批次。[注册](../../../raw/current/scripts/prefabs/wortox_soul.lua#L357)、[helper](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L149-L159)
- 优先使用：要"范围治疗＋自动消失的掉落资源"看本页"落地治疗"小节；要"按携带量与带罐上限算取出数"看 `SetDesiredMaxTakeCountFunction` 条目；要复刻投掷拾魂看 `wortox_soul_spawn` 条目。
- 重要副作用：落地即进入 1 秒治疗倒计时（`persists=false`），治疗在 `TUNING.WORTOX_SOULHEAL_RANGE`（8）内按实体结算；灵魂跳按 `ConsumeByName` 结算——每枚魂覆盖窗口内总跳数（基础 2），不扛重物的本地连跳窗口到期或达阈值才扣，地图跳与扛重物跳立即扣；无 `nosouljar` 标签才能进灵魂罐。
- 修改边界：魂罐容器 `wortox_souljar` 已排入 B23 待建，本页只定位接口；`wortox_soul_spawn` 投射物的索敌重定向与魂矛伤害（`wortox_thief_*`／`wortox_souljar_3` 技能）只定位；治疗/ sanity 的 FX 见 [[reference/prefabs/wortox_soul_heal_fx]]、[[reference/prefabs/wortox_soul_spawn_fx]] 等专页。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wortox_soul` | `fn` 单工厂：网络段（Transform／AnimState／SoundEmitter／Network；bank／build `wortox_soul_ball`，`idle_loop`，缩放 0.8；标签 `nosteal`、`sloweat`、`NOCLICK`、`soul`、`rechargeable`、`rechargeable_bonus`、`waterproofer` 全在 pristine 加；`_hastail`／`_issmall` 两个 net_bool）→ `SetPristine` → 客户端只监听 `hastaildirty` 驱动拖尾 → master 段（`inventoryitem`：`canbepickedup = false`、`canonlygoinpocketorpocketcontainers = true`；`stackable` 上限 `STACK_SIZE_SMALLITEM`＝40、`forcedropsingle = true`；`rechargeable` 充满/放空回调增删 `nosouljar` 标签；`inspectable`、`soul`、`waterproofer` 效果 0；`onputininventory`→`topocket`、`ondropped`→`toground`，构造即 `toground`） | 物品，无形态切换；`MakeSmallVisual`（罐漏出的小形态）与 `SoulProtectorTick`（追踪治疗）等回调以实例字段暴露给外部调用。[构造](../../../raw/current/scripts/prefabs/wortox_soul.lua#L264-L332)、[组件段](../../../raw/current/scripts/prefabs/wortox_soul.lua#L304-L330) |

- 文件名≠注册名：`wortox_soul_spawn` 是**同族独立 prefab**（`prefabs/wortox_soul_spawn.lua` 末尾单独 `Prefab()` 注册），不是本文件的第二个注册，也不等同于通用表特效 `wortox_soul_spawn_fx`（后者在 `fx.lua`，见 [[reference/prefabs/wortox_soul_spawn_fx]]）。[投射物注册](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L397)、[fx 表](../../../raw/current/scripts/fx.lua#L3224)
- 基础数值：治疗延迟 `WORTOX_SOUL_HEAL_DELAY`＝1 秒；治疗半径 `WORTOX_SOULHEAL_RANGE`＝8；递减 `WORTOX_SOULHEAL_LOSS_PER_PLAYER`＝2；单次保底 `WORTOX_SOULHEAL_MINIMUM_HEAL`＝5；超载基数 `WORTOX_MAX_SOULS`＝20（`wortox_souljar_2` 每罐 +5，非绝对携带上限）；灵魂跳每枚魂覆盖的总跳数 `WORTOX_FREEHOP_HOPSPERSOUL`＝2、免费窗口 `WORTOX_FREEHOP_TIMELIMIT`＝5 秒；堆叠上限 `STACK_SIZE_SMALLITEM`＝40。[tuning](../../../raw/current/scripts/tuning.lua#L4555-L4571)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`soul` | 空组件仅 pristine 加 `soul` 标签；供 `EAT` 动作分支与容器 itemtest 识别 | 消费端：沃拓克斯 `souleater` 食用、`wortox_souljar` 收纳 | [组件](../../../raw/current/scripts/components/soul.lua#L4-L10)、[容器测试](../../../raw/current/scripts/containers.lua#L2012) |
| 组件：`souleater` | 食用方组件（沃拓克斯 master 段挂载）；`EatSoul` 从整叠取 1 枚、推 `oneatsoul` 并 `Remove` | 客户端按 `souleater` 标签筛 `EAT` 动作 | [EatSoul](../../../raw/current/scripts/components/souleater.lua#L14-L26)、[挂载](../../../raw/current/scripts/prefabs/wortox.lua#L777-L778) |
| 组件：`rechargeable` | 灵魂跳免费窗口内 `Discharge(窗口时长)`、结束时 `SetPercent(1)`；放空→`nosouljar` 标签、充满→移除 | 组件不在 [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、无自身 replica，但冷却进度随 `rechargechange` 事件写入 inventoryitem replica 的 classified、充能时长经 `SetChargeTime` 同步；物品格部件（有充能框）订阅事件显示进度 | [Discharge](../../../raw/current/scripts/components/rechargeable.lua#L129-L132)、[SetPercent(1)](../../../raw/current/scripts/prefabs/wortox.lua#L198-L199)、[回调](../../../raw/current/scripts/prefabs/wortox_soul.lua#L91-L97)、[充能事件](../../../raw/current/scripts/components/rechargeable.lua#L101-L115)、[库存同步](../../../raw/current/scripts/components/inventoryitem_replica.lua#L12-L26) |
| 组件：`inventoryitem`／`stackable` | `canbepickedup=false` 屏蔽地面拾取动作；`forcedropsingle` 只压制玩家丢弃的"整堆"选项（每次丢 1 枚），超载与死亡掉落走整堆落地；整堆落地时 `OnDroppedFn` 按 4 格内 `soul` 实体数只拆允许部分、剩余堆仍是一个实体 | 两组件在白名单内有 replica；拾取动作客户端按 `CanBePickedUp` 筛选 | [PICKUP 筛选](../../../raw/current/scripts/componentactions.lua#L479-L488)、[掉落拆分](../../../raw/current/scripts/prefabs/wortox_soul.lua#L77-L89)、[整堆落地](../../../raw/current/scripts/prefabs/wortox.lua#L222-L244) |
| Replica／同步 | `soul`／`souleater`／`rechargeable`／`waterproofer`／`updatelooper` 均不在白名单；本实体专用 netvar 只有 `_hastail`／`_issmall` 两个 | 拖尾（`OnHasTailDirty`）与小型化外观是实体自带客户端表现；冷却进度不走实体 netvar——经 inventoryitem replica 的 classified（进度 0–180 与充能时长）同步，客户端 classified 逐帧本地推进并回推 `rechargechange`；`nosouljar` 罐收纳判定**双端都运行**——灵魂罐的共享 `itemtestfn` 经 `widgetsetup` 同时装入服务端组件与客户端 container replica，最终收纳由主模拟复核 | [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[拖尾](../../../raw/current/scripts/prefabs/wortox_soul.lua#L163-L174)、[classified 同步](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L49-L117)、[客户端装载](../../../raw/current/scripts/components/container_replica.lua#L44-L51)、[客户端 itemtest](../../../raw/current/scripts/components/container_replica.lua#L340-L374) |
| API／数据：`wortox_soul_common` | `DoHeal`／`HasSoul`／`GetNumSouls`／`SpawnSoulAt(S)`／`GiveSouls`／`SoulDamageTest` 共享入口，沃拓克斯、陷阱、投射物三方共用 | `GetNumSouls`：`dualsoul` 标签=2、`epic`=7–8 随机、其余=1 | [helper](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L3-L159) |
| API／数据：`SetDesiredMaxTakeCountFunction` | 注册"从物品格取出灵魂"的期望数量：以 `WORTOX_MAX_SOULS`(20) − 已携带数为**基数**（非绝对携带上限）；有 `wortox_souljar_2` 技能时物品栏槽位与手持每只 `wortox_souljar`（只看 prefab）再 +5，返回 `max(基数−已携带, 0)` | `updateprefabs` guard 包裹、计数走客户端 replica；只在 `invslot` 槽位部件的取出路径生效，取出数为 0 时点击被拒 | [注册](../../../raw/current/scripts/prefabs/wortox_soul.lua#L335-L355)、[工厂](../../../raw/current/scripts/componentutil.lua#L787-L794)、[消费](../../../raw/current/scripts/widgets/invslot.lua#L133-L159)、[超载分支](../../../raw/current/scripts/prefabs/wortox.lua#L313-L345) |
| 关联 Prefab：`wortox_soul_spawn` | 死亡溢出/陷阱路径的投放投射物：飞向范围内最近的 `soulstealer`（优先魂源）；命中时目标背包开着则直接 `GiveItem`，否则落地 | 命中落地同样走 `OnDropped(true)` 进治疗链；索敌与魂矛细节归投射物，本页只定位 | [OnHit](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L70-L87)、[索敌](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L196-L232) |
| 关联 Prefab：`wortox_souljar` | 唯一收纳容器；漏出时调 `MakeSmallVisual` 让灵魂以小形态播放并消失 | 容器机制、泄漏与技能（`wortox_souljar_*`）归 wortox_souljar 页（B23 待建），本页只定位 | [漏出](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L17-L39) |
| 关联 Prefab：`wortox_soul_heal_fx`／`wortox_soul_in_fx`／`wortox_soul_spawn_fx` | 治疗跟随特效／入包特效／生成特效 | 只引不展开 | [[reference/prefabs/wortox_soul_heal_fx]]、[[reference/prefabs/wortox_soul_in_fx]]、[[reference/prefabs/wortox_soul_spawn_fx]] |
| 资源：`wortox_soul_ball.zip` | bank／build 与拖尾动画 `disappear`；`wortox_soul_common.lua` 以 SCRIPT 资产随包声明 | 原版复用 | [assets](../../../raw/current/scripts/prefabs/wortox_soul.lua#L3-L7) |

## 获得：生成与投放

1. **死亡溢出**：带魂目标（`HasSoul`：有 combat+health 或 murderable，且无 `SOULLESS_TARGET_TAGS`）在沃拓克斯 `WORTOX_SOULEXTRACT_RANGE`（20）内死亡时，按目标生魂数经 `SpawnSoulsAt` 投放；结算时机分流——无 `lootdropper`、带 `forcewortoxsouls`、爆炸或留尸（`corpsing`）的目标在死亡事件直接结算，有 `lootdropper` 且四条件皆不满足的目标在战利品掉落事件（`entity_droploot`，挂 TheWorld）结算；同一具尸体 5 秒内不重复结算（`nosoultask`）。[判魂](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L62-L67)、[死亡与掉落分流](../../../raw/current/scripts/prefabs/wortox.lua#L58-L90)、[挂钩](../../../raw/current/scripts/prefabs/wortox.lua#L135-L137)
2. **谋杀**（事件 `murdered`）：可谋杀目标直接 `GiveSouls`（按 `stackmult` 放大）进背包，不投掷。[谋杀](../../../raw/current/scripts/prefabs/wortox.lua#L111-L126)、[挂钩](../../../raw/current/scripts/prefabs/wortox.lua#L790-L791)
3. **陷阱**：陷阱捕捉带魂目标时记录 `numsouls`/`starvednumsouls`（trap 组件）；沃拓克斯经 `starvedtrapsouls`（困死）走 `SpawnSoulsAt`、`harvesttrapsouls`（收获）走 `GiveSouls`。[trap](../../../raw/current/scripts/components/trap.lua#L285-L290)、[两路](../../../raw/current/scripts/prefabs/wortox.lua#L92-L131)
4. **投放**：`SpawnSoulsAt` 按数量在目标周围撒 `wortox_soul_spawn` 投射物（首枚标记魂源）；投射物索敌后命中——目标背包开着直接 `GiveItem` 入包，否则落地进治疗链。`GiveSouls` 则生成整叠直接入包。[撒放](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L107-L139)、[入包或落地](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L70-L87)
5. **双尾心返还**（`wortox_reviver`，生命使者技能线）：主人对绑定双尾心自用施法时按剩余鲜度 `ceil(percent×10)` 生成等量灵魂丢在脚下（`wortox_ignoresoulcounts` 包裹，不触发角色侧灵魂计数检查）；腐坏时返还 1 枚。详见 [[reference/prefabs/wortox-reviver]]。[自用](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L102-L107)、[腐坏](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L153-L177)
6. 检索范围声明：`rg 'SpawnPrefab\("wortox_soul"\)'` 全 scripts 命中四个位置（OnHit 内含入包／落地两分支调用，共 5 行）——`wortox_soul_common.GiveSouls`、`wortox_soul_spawn.OnHit`、`wortox_reviver` 自用施法与 `OnPerish`（另有依赖表与图鉴声明）；无世界生成、配方或宝箱入口——灵魂不是可制造物，负面断言在此检索范围内成立。

## 回收与消费

### 落地治疗链

- 落地（`ondropped` → `toground`）：`persists=false` 不入存档，1 秒后 `KillSoul_FromPocket`；若整堆被丢出，`OnDropped` 按"`num = 10 − 4 格内 `soul` 实体数`"只拆出允许的数量（逐枚 `stackable:Get` 拆成单只），剩余堆仍是一个实体、保留多枚；结算按实体——每只（含剩余堆）各自在 1 秒后调一次 `DoHeal`，不按堆内枚数循环，周围已拥挤（≥10 只）时整堆不拆。[落地](../../../raw/current/scripts/prefabs/wortox_soul.lua#L54-L62)、[拆分](../../../raw/current/scripts/prefabs/wortox_soul.lua#L77-L89)、[取单件](../../../raw/current/scripts/components/stackable.lua#L109-L132)
- 治疗（`wortox_soul_common.DoHeal`）：以灵魂位置为圆心、半径 8（＋技能修正）结算——命中的是**当前已受伤、可见、非死亡/幽灵、非 Wanda 老化状态**的玩家；每名受疗目标收到 `max(保底5, (HEALING_MED(20)×soul_heal_premult − 递减×(受疗人数−1)) × soul_heal_mult)`——倍率乘在 `max` **内**，受保底约束；递减**基础档 2**（`WORTOX_SOULHEAL_LOSS_PER_PLAYER`），技能 `wortox_soulprotector_4` 时实际代入 2×0.5＝1；普通原版首治 `soul_heal_mult` 字段未设、按 `or 1` 走 ×1。顽劣（naughty）倾向的受疗者再按该受疗者自己的 `NAUGHTY_SOULHEAL_RECEIVED_MULT`(0.75) 缩水；受疗者还需有 combat 组件才生成 `wortox_soul_heal_fx`。同时给范围内每位 `soulstealer` 玩家（含投魂者本人）sanity：基础 `SANITY_TINY×0.5`，按**受领者**倾向取 nice ×2／naughty ×0／默认 ×1 的倍率，与是否受伤无关；爆裂中的第二次治疗与超载中的玩家除外。[DoHeal](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L11-L58)、[递减分支](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L30-L44)
- 普通分支治疗随 `idle_pst` 动画播完自毁；无"新鲜度/腐坏"，也没有 `edible` 组件——食用走 EAT 的 soul 分支而非 eater。[自毁](../../../raw/current/scripts/prefabs/wortox_soul.lua#L46-L51)
- 技能增强（`ModifyStats`，沃拓克斯**丢弃**灵魂时对每枚结算一次）：`wortox_soulprotector_1/2` 各 +3 治疗半径；`_2/4` 追踪速度 +4；`_2` 开启 0.1 秒一跳的追人 `SoulProtectorTick`（追最伤玩家，距离 <4 减速）；`_3` 改为爆裂——落地 1 秒的首治照常结算（倍率按上文 `or 1` 走 ×1），随后立即播爆裂动画（`burst`→`idle_small_loop`），再等 3.5 秒（`_4` −1.5 秒）播 `idle_small_pst` 并二次治疗，二次治疗先把倍率赋为 `(soul_heal_mult or 0) + 0.5`＝**×0.5**（不是首治的 1.5）；受疗者按两次各自的受伤与范围条件重筛；`_4` 把多人递减基础档 2 减半为 1（代入上文通式）。追踪状态下灵魂在被 1 秒倒计时结算前被 tick 驱动飞向最伤玩家（速度 >4 时带拖尾），无目标时停住。[ModifyStats](../../../raw/current/scripts/prefabs/wortox_soul.lua#L242-L262)、[tick](../../../raw/current/scripts/prefabs/wortox_soul.lua#L196-L241)、[爆裂时序](../../../raw/current/scripts/prefabs/wortox_soul.lua#L26-L44)、[触发点](../../../raw/current/scripts/prefabs/wortox.lua#L475-L479)

### 灵魂跳消耗（ConsumeByName）

- 门禁与参数：`CanSoulhop` 要求 `inventory:Has("wortox_soul", ≥1)` 且未骑乘；本地右键（`BLINK`）、地图跳（`BLINK_MAP`）与扛重物本地跳都汇入同一 `TryToPortalHop`，差异只在 `souls` 与 `consumeall` 两个参数。每枚魂覆盖窗口内**总跳数**（`GetHopsPerSoul`＝`WORTOX_FREEHOP_HOPSPERSOUL` 2，技能 `wortox_liftedspirits_3` 直接把总跳数 +1）；不扛重物的本地跳每跳把 `_freesoulhop_counter`／`_soulhop_cost` 各 +1。[CanSoulhop](../../../raw/current/scripts/prefabs/wortox.lua#L512-L520)、[累计与分支](../../../raw/current/scripts/prefabs/wortox.lua#L614-L651)、[BLINK 传参](../../../raw/current/scripts/actions.lua#L3575-L3596)、[地图跳恒传](../../../raw/current/scripts/actions.lua#L3609-L3621)
- 结算：不扛重物的本地跳在计数未达总跳数时当跳免费（重置 5 秒窗口，技能 `wortox_liftedspirits_2` ×1.5），首跳即开窗；计数达阈值或 `consumeall=true`（地图跳恒传——`souls` 按距离折算 clamp 1–20；扛重物本地跳也传）立即 `FinishPortalHop` → `ConsumeByName("wortox_soul", max(ceil(_soulhop_cost), 1))` 最少扣 1 枚——两跳共扣 1 枚，只跳一次也会在窗口到期扣 1 枚。免费窗口期间主物品栏（含装备栏、手持物与背包 overflow）的灵魂被 `rechargeable:Discharge(窗口)` 打入冷却（放空→`nosouljar`）；立即结算分支先移除冷却再扣魂。`ForEachItem` 不递归口袋容器，灵魂罐内存放的灵魂不进冷却。[窗口与立即结算](../../../raw/current/scripts/prefabs/wortox.lua#L580-L651)、[冷却](../../../raw/current/scripts/prefabs/wortox.lua#L178-L203)、[冷却调用](../../../raw/current/scripts/prefabs/wortox.lua#L636-L637)、[ForEachItem 遍历范围](../../../raw/current/scripts/components/inventory.lua#L667-L684)

### 食用与罐存

- 食用：仅持 `souleater` 的角色（沃拓克斯）可对灵魂执行 `EAT`：`EatSoul` 从叠中取 1 枚移除，沃拓克斯 +`CALORIES_MED` 饥饿；倾向 nice −2×`SANITY_TINY` sanity、naughty 不变、默认 −`SANITY_TINY`；`sloweat` 标签选用慢进食状态动画。[动作分支](../../../raw/current/scripts/actions.lua#L804-L806)、[效果](../../../raw/current/scripts/prefabs/wortox.lua#L545-L556)、[动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1247-L1257)
- 罐存（定位）：`wortox_souljar` 的容器 itemtest 只收 `soul` 标签且无 `nosouljar` 标签的物品——灵魂跳免费窗口内放空的灵魂无法入罐；从物品格取出受上文 `SetDesiredMaxTakeCountFunction` 门禁（20 基数＋带罐动态上限）；罐漏出调 `MakeSmallVisual`。容器机制整体归 wortox_souljar 页（B23 待建），此处不展开。[收纳测试](../../../raw/current/scripts/containers.lua#L2012)、[漏出](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L17-L39)

## 常见陷阱与限制

- `canbepickedup = false`：灵魂躺在地上**不能**用拾取动作拿（`PICKUP` 动作按 `replica.inventoryitem:CanBePickedUp` 筛选，不成立即不出现）；入包只能靠投放命中时背包开着、谋杀/收获直接 `GiveSouls`。复刻"地上可捡的灵魂"必须显式改回 `true`。[筛选](../../../raw/current/scripts/componentactions.lua#L479-L488)、[设置](../../../raw/current/scripts/prefabs/wortox_soul.lua#L304-L307)
- 落地即倒计时的状态机：构造即 `toground`（`persists=false`），入包才 `topocket`（`persists=true`）；存档里永远不会有"躺着的灵魂"，读档后地面灵魂消失不是 bug 而是设计。两条落地分支都在 1 秒倒计时结束时立即 `DoHeal`（播完动画才移除）。[状态对](../../../raw/current/scripts/prefabs/wortox_soul.lua#L18-L74)
- 组件挂载≠组件联网：`soul`／`rechargeable`／`waterproofer`／`updatelooper` 都不在 `REPLICATABLE_COMPONENTS` 白名单——但冷却进度**不依赖组件 replica**：`SetCharge` 推 `rechargechange`，inventoryitem replica 监听后序列化进 classified（进度 0–180 与充能时长），客户端 classified 逐帧本地推进并回推事件，物品格部件带充能框（`rechargeframe`）时订阅显示——客户端能感知冷却进度。`nosouljar` 的罐收纳判定**客户端同样执行**：灵魂罐的共享 `itemtestfn`（读 `soul` 与 `nosouljar` 标签）经 `containers.widgetsetup` 复制进客户端 container replica，物品格拖入时 `CanTakeItemInSlot` 调用它，最终收纳仍由主模拟复核；标签实际显示时序未双端实测（游戏未运行）。拖尾／小型化是本实体仅有的两个专用 netvar。[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[充能事件](../../../raw/current/scripts/components/rechargeable.lua#L101-L115)、[classified 同步](../../../raw/current/scripts/prefabs/inventoryitem_classified.lua#L49-L117)、[物品格消费](../../../raw/current/scripts/widgets/itemtile.lua#L311-L321)、[共享 itemtest](../../../raw/current/scripts/containers.lua#L2011-L2013)、[客户端装载](../../../raw/current/scripts/components/container_replica.lua#L44-L51)
- 计数口径多样：`GetSouls` 按 prefab 计整叠枚数；治疗人数按受疗者计；超载口径以 `WORTOX_MAX_SOULS`(20) 为**基数**（`wortox_souljar_2` 下每只物品栏/手持罐 +5 动态抬高，源码没有写死的绝对携带上限，超载按角色条件分支落在 wortox.lua）；物品格取出的期望数以同一 20 为基数计算；堆叠上限是 40（`STACK_SIZE_SMALLITEM`）——20 基数／带罐动态上限／40 堆叠／UI 取出门禁是四个互不相同的口径，引用时勿混。[GetSouls](../../../raw/current/scripts/prefabs/wortox.lua#L213-L220)、[取出计数](../../../raw/current/scripts/prefabs/wortox_soul.lua#L335-L354)、[超载分支](../../../raw/current/scripts/prefabs/wortox.lua#L313-L345)
- 爆裂分支会治疗两次：两条分支都在落地 1 秒后先结算一次 `DoHeal`（L51 在分支外）；爆裂（技能 `_3`）只是额外在 3.5 秒后（`_4` 缩短 1.5 秒）再治一次——倍率先赋为 `(soul_heal_mult or 0) + 0.5`＝**×0.5**，而首治按 `or 1` 走 ×1：对同一名始终合格且仍缺血的普通受疗者，单目标名义 20 → 10，多人递减（基础档 2／`_4` 减半为 1）、保底 5 与受领侧顽劣倍率照常参与；受疗者按两次各自的受伤与范围条件重筛——"落地治疗有 3.5 秒延迟""二治倍率 1.5"均不成立。[分支](../../../raw/current/scripts/prefabs/wortox_soul.lua#L26-L52)、[重筛与结算](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L11-L41)、[倍率](../../../raw/current/scripts/tuning.lua#L7419)

## 验证记录

- 源码审阅：2026-11-14，Steam build 26474873。核验单一注册 `wortox_soul`（对照 `wortox_soul_spawn`、`wortox_soul_spawn_fx` 两个易混名区分归属）；获得链四路（死亡溢出/谋杀/困死陷阱/收获陷阱）与投放（投射物入包或落地）；落地治疗与技能分支、灵魂跳消耗、食用、罐存接口与取出封顶。名称核验：`STRINGS.NAMES.WORTOX_SOUL`＝灵魂（[po L355355-L355357](../../../raw/current/scripts/languages/chinese_s.po#L355355-L355357)）。
- 外部检视修订：2026-11-15，R18–R22 回源复核——治疗公式改"倍率乘在 `max` 内、按受疗人数计一次、顽劣倍率按受疗者"口径并补"特效需 combat／理智按受领者倾向"两约束；灵魂跳改"同一 helper 三种调用（普通本地/地图跳/扛重物）"口径并统一"每枚魂覆盖总跳数"；补客户端冷却感知链（rechargeable→rechargechange→inventoryitem classified→itemtile 订阅）；落地拆分与结算改"按实体"口径；20 改"超载基数＋取出计算基数、带罐动态上限、40 堆叠"分立口径。sources 增补 `inventoryitem_replica`／`inventoryitem_classified`／`itemtile`／`stackable` 并重录哈希。
- 外部检视二轮点修：2026-11-15，R18 残留（递减打通：L64 明示基础档 2、`wortox_soulprotector_4` 实际代入 1）＋R20 残留（`nosouljar` 罐收纳判定改"客户端经 container replica 同样运行、最终收纳由主模拟复核"）＋R23 新增（二治倍率基数：首治 `or 1`＝×1、二治 `(or 0)+0.5`＝×0.5，名义 20→10，受疗者按两次各自条件重筛）。sources 增补 `container_replica` 并重录哈希。
- 未覆盖：`wortox_soul_spawn` 投射物的索敌重定向/魂矛完整行为（`wortox_thief_*`、`wortox_souljar_3` 技能）、`wortox_souljar` 容器机制（B23）、沃拓克斯角色侧超载与倾向结算、`wortox_soulecho_buff`（见 [[reference/prefabs/wortox_soulecho_buff_fx]]）。游戏未运行。
- 结构检查：2026-11-15，validate_page／validate_source_links(strict)／validate_source_hashes 通过（结果见批回执）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
