---
title: "韦伯的蜘蛛道具（spider_whistle／spider_repellent／spiderden_bedazzler）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "韦伯专属的三件蜘蛛操控物品：韦伯口哨经 followerherder 翻转随从 hostile、招出半径 16 内的巢体子体并给睡着的蜘蛛与全体蜘蛛随从上 buff，驱赶盒子先对带 spider 标签的随从无距离限制地 StopFollowing（neverexpire 直接返回），再对物品周围 8 格内带 spider、有 combat、当前有目标且不在 ignore_tags 里（默认排除 spiderqueen／FX／NOCLICK／DECOR／INLIMBO）的实体清空其目标，蛛巢装饰套装给单个蜘蛛巢挂周期性的安抚装饰；三件都用默认 100 点耐久＋直接 Use，靠 SetUseAmount 决定实际次数，正常候选只对带 spiderwhisperer 的使用者投放。"
aliases: ["spider_whistle", "spider_repellent", "spiderden_bedazzler", "韦伯口哨", "驱赶盒子", "蛛巢装饰套装", "Webby Whistle", "Shoo Box", "Den Decorating Set", "蜘蛛哨", "蜘蛛驱散器", "蜘蛛巢装饰工具"]
tags: [prefab, item, callback, tuning]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spider_whistle.lua", "prefabs/spider_repellent.lua", "prefabs/spiderden_bedazzler.lua", "prefabs/moonspiderden.lua", "prefabs/dropperweb.lua", "prefabs/spiderhole.lua", "prefabs/spider_buffs.lua", "components/followerherder.lua", "components/repellent.lua", "components/bedazzler.lua", "components/bedazzlement.lua", "components/finiteuses.lua", "components/debuffable.lua", "components/leader.lua", "components/follower.lua", "prefabs/spider.lua", "prefabs/spiderden.lua", "prefabs/spiderqueen.lua", "prefabs/oceanvine_cocoon.lua", "prefabs/webber.lua", "brains/spiderbrain.lua", "brains/spider_waterbrain.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "actions.lua", "componentactions.lua", "standardcomponents.lua", "tuning.lua", "recipes.lua", "prefablist.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 韦伯的蜘蛛道具（spider_whistle／spider_repellent／spiderden_bedazzler）

## 快速判断

- 职责与适用：三件可拾取的库存工具（`inventoryitem`，都不挂 `equippable`），都挂 `finiteuses`＋自己那一个效果组件（`followerherder`／`repellent`／`bedazzler`），并使用同一套动作外框：扣次由效果组件内部直接 `Use`，不是动作结算。正常候选（`componentactions` 的三个入口）都只对带 `spiderwhisperer` 的使用者投放；执行层只有口哨再查一次该标签，装饰动作查的是目标状态，驱赶盒子直接调组件——直接调用不继承候选过滤。[口哨](../../../raw/current/scripts/prefabs/spider_whistle.lua#L74-L87)、[盒子](../../../raw/current/scripts/prefabs/spider_repellent.lua#L29-L44)、[套装](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L34-L45)
- 优先使用：要"照抄一个靠组件自己扣次、不走动作消耗表"的物品，读本篇[耐久与次数](#耐久与次数三者的同一套算法)；随从集合与 `hostile` 字段语义读 [[reference/components/followerherder]]；驱散标签与半径读 [[reference/components/repellent]]；装饰判定读 [[reference/components/bedazzler]]，装饰状态本体读 [[reference/components/bedazzlement]]。
- 重要副作用：三件都**可燃且能传火**（`MakeSmallBurnable(TUNING.SMALL_BURNTIME)`＋`MakeSmallPropagator`），也都可被作祟弹飞（`MakeHauntableLaunch`）；口哨与套装还各自声明了 buff prefab 依赖。[口哨燃烧](../../../raw/current/scripts/prefabs/spider_whistle.lua#L84-L87)、[盒子燃烧](../../../raw/current/scripts/prefabs/spider_repellent.lua#L41-L44)、[套装燃烧](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L42-L45)
- 修改边界：本页只写三件物品自身的工厂、动作门禁与效果组件接线；蜘蛛巢本体（阶段、成长、剃取）、蜘蛛个体 AI、buff 的表现层归各自页或源码入口。本页不展开 `bedazzlement` 的周期调研逻辑以外的巢体行为。 洞穴蛛网岩的裸岩与活巢形态见 [[reference/prefabs/spiderhole-rock|蛛网岩]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `spider_whistle` | `fn`：公共段 Transform／AnimState／**SoundEmitter**／Network→bank `spider_whistle`、build `spider_whistle`、`idle`（循环）→`MakeInventoryPhysics`→`MakeInventoryFloatable("small", 0.15, 0.9)`→加标签 `spider_whistle`→`scrapbook_specialinfo = "SPIDERWHISTLE"`→`SetPristine`；主模拟挂 inventoryitem／inspectable／finiteuses／followerherder，再燃烧、传火、作祟。 | 依赖两个 buff prefab（`spider_whistle_buff`、`spider_summoned_buff`），是三者里 buff 依赖最多的一件；`SoundEmitter` 不构成区分——三件的公共段都调了 `AddSoundEmitter`。[工厂](../../../raw/current/scripts/prefabs/spider_whistle.lua#L49-L90)、[依赖](../../../raw/current/scripts/prefabs/spider_whistle.lua#L6-L10) |
| `spider_repellent` | `fn`：公共段同上（有 SoundEmitter）→bank／build `spider_repellent`、`idle`（非循环）→物理、漂浮→`scrapbook_specialinfo = "SPIDERREPELLENT"`→`SetPristine`；主模拟挂 inventoryitem／inspectable／repellent／finiteuses，再燃烧、传火、作祟。 | **无 prefabs 依赖表**，也无自定义标签（除了组件自带的）。[工厂](../../../raw/current/scripts/prefabs/spider_repellent.lua#L6-L47)、[注册](../../../raw/current/scripts/prefabs/spider_repellent.lua#L49-L49) |
| `spiderden_bedazzler` | `fn`：公共段同上，另加 `AddMiniMapEntity`→bank／build `spiderden_bedazzler`、`idle`（循环）→物理、漂浮→`scrapbook_specialinfo = "DENBEDAZZLER"`→`SetPristine`；主模拟挂 inventoryitem／inspectable／finiteuses／bedazzler，再燃烧、传火、作祟。 | 唯一带小地图实体的物品；依赖表声明 `bedazzle_buff`。[工厂](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L11-L48)、[依赖](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L6-L9) |

- **名称核验**：`STRINGS.NAMES.SPIDER_WHISTLE` = **韦伯口哨**（msgid `Webby Whistle`）[po L352710-L352712](../../../raw/current/scripts/languages/chinese_s.po#L352710-L352712)；`STRINGS.NAMES.SPIDER_REPELLENT` = **驱赶盒子**（msgid `Shoo Box`）[po L352690-L352692](../../../raw/current/scripts/languages/chinese_s.po#L352690-L352692)；`STRINGS.NAMES.SPIDERDEN_BEDAZZLER` = **蛛巢装饰套装**（msgid `Den Decorating Set`）[po L352635-L352637](../../../raw/current/scripts/languages/chinese_s.po#L352635-L352637)。三者都没有 `SetPrefabNameOverride`，注册名与显示名一一对应。
- **注册名口径**：三个文件名与注册名一致（`spider_whistle.lua`→`spider_whistle`、`spider_repellent.lua`→`spider_repellent`、`spiderden_bedazzler.lua`→`spiderden_bedazzler`），都以 `Prefab(...)` 实参为准核对过，不是循环工厂。[注册行](../../../raw/current/scripts/prefabs/spider_whistle.lua#L92-L92)、[注册行](../../../raw/current/scripts/prefabs/spider_repellent.lua#L49-L49)、[注册行](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L50-L50)
- **没有的东西**（逐文件核对三个工厂：没有 `stackable`／`edible`／`equippable`／`perishable`／`fuel` 组件，也没有 `MakeMediumBurnable` 一类的中间档；`MakeSmallBurnable` 是有的）：三件都**不可堆叠、不可食用、不可装备**，可燃但**不是**燃料。[口哨组件](../../../raw/current/scripts/prefabs/spider_whistle.lua#L70-L89)、[盒子组件](../../../raw/current/scripts/prefabs/spider_repellent.lua#L24-L46)、[套装组件](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L29-L47)
- **共同外框**：三件都是 `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`（`seg_time*0.25` = 30×0.25 = 7.5 秒）＋`MakeSmallPropagator`＋`MakeHauntableLaunch`。[可燃时长常量](../../../raw/current/scripts/tuning.lua#L1690-L1691)、[`seg_time`](../../../raw/current/scripts/tuning.lua#L19-L19)

## 耐久与次数（三者的同一套算法）

| 项 | `spider_whistle` | `spider_repellent` | `spiderden_bedazzler` |
|---|---|---|---|
| 是否设 `SetMaxUses`／`SetUses` | 否 | 否 | 否 |
| 因此 `total`／`current` | 组件默认 100／100 | 100／100 | 100／100 |
| 每次使用扣多少 | `SPIDER_WHISTLE_USE_AMOUNT = 2.5` | `SetUseAmount(10)` 硬编码 10 | `BEDAZZLER_USE_AMOUNT = 20` |
| 推导可用次数 | 100 ÷ 2.5 = **40** | 100 ÷ 10 = **10** | 100 ÷ 20 = **5** |
| 耗尽行为 | `SetOnFinished(function() inst:Remove() end)` | 同左 | 同左 |
| 图鉴标注（交叉校验） | `finiteuses=40` | `finiteuses=10` | `finiteuses=5` |

- 三个数字与图鉴数据完全吻合，可互证"默认 100 点＋UseAmount 分摊"的算法。[组件默认值](../../../raw/current/scripts/components/finiteuses.lua#L10-L21)、[口哨配置](../../../raw/current/scripts/prefabs/spider_whistle.lua#L76-L82)、[盒子配置](../../../raw/current/scripts/prefabs/spider_repellent.lua#L32-L39)、[套装配置](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L36-L40)、[图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1429-L1435)、[常量](../../../raw/current/scripts/tuning.lua#L6270-L6309)
- **扣次路径与动作消耗表无关**：三件都没有 `SetConsumption(action, n)`，扣次发生在各自组件内部——`FollowerHerder:Herd` 尾部的 `finiteuses:Use(use_amount or 1)`、`Repellent:Repel` 尾部、`Bedazzler:Bedazzle` 尾部。这条 `Use` 直连，**不经过** `OnUsedAsItem`，因此不吃 `efficientuser` 的倍率，也不受 `modifyuseconsumption` 影响。[herder 扣次](../../../raw/current/scripts/components/followerherder.lua#L35-L37)、[repellent 扣次](../../../raw/current/scripts/components/repellent.lua#L103-L105)、[bedazzler 扣次](../../../raw/current/scripts/components/bedazzler.lua#L26-L28)、[动作消耗链](../../../raw/current/scripts/components/finiteuses.lua#L101-L114)
- **与共享规则的口径差异**：本批牛角／哨子用 `SetOnFinished(inst.Remove)` 直接传函数引用，这三件用 `SetOnFinished(function() inst:Remove() end)` 包一层闭包。行为等价（回调签名 `fn(inst)`，闭包忽略实参、捕获上值），但闭包持有 `inst` 上值，物品移除后闭包随组件一起被回收；不要在模组里把这种写法当成"需要额外清理"的证据。耗尽语义与移除链统一见 [[reference/components/finiteuses]]。[牛角写法](../../../raw/current/scripts/prefabs/horn.lua#L98-L102)、[口哨写法](../../../raw/current/scripts/prefabs/spider_whistle.lua#L76-L77)
- **未找到消费者**：`TUNING.SPIDER_REPELLENT_USES = 20` 在本版 `scripts/` 全目录只有定义处一处命中，盒子实际用的是硬编码 `SetUseAmount(10)`。不要按这个常量推算盒子可用次数。[常量](../../../raw/current/scripts/tuning.lua#L6308)

## 韦伯口哨（spider_whistle）

口哨不是 `instrument`／Hear 广播族，走的是 `HERD_FOLLOWERS` 动作＋`followerherder` 组件。与演奏类只在"一次动作影响一批随从"这一点上相似：`Herd` 写的是现有随从的普通字段，既不数随从、也不建立跟随，更没有半径（半径只出现在 `OnHerd` 的巢体与蜘蛛搜索里）；封顶与加入跟随是牛角／幸运哨子自己的 Hear 回调，见 [[reference/prefabs/horns-and-whistles#跟随者上限与忠诚时间]]。演奏广播的通用规则见 [[reference/prefabs/horns-and-whistles#演奏与-hear-广播本批主章节]]。

| 阶段 | 发生什么 | 证据 |
|---|---|---|
| 候选 | `componentactions` 的 `followerherder` 入口在使用者带 `spiderwhisperer` 时投放 `ACTIONS.HERD_FOLLOWERS` | [候选](../../../raw/current/scripts/componentactions.lua#L2734-L2738) |
| 资格 | `CanHerd` 再查一次标签，不通过返回 `false, "WEBBERONLY"`；失败原因走通用 `ACTIONFAIL.HERD_FOLLOWERS.WEBBERONLY` 文案 | [检查](../../../raw/current/scripts/prefabs/spider_whistle.lua#L12-L18)、[动作层](../../../raw/current/scripts/actions.lua#L5658-L5666) |
| 翻转 hostile | `Herd` 先把物品自己的 `hostile` 取反，再把**使用者当前全部普通随从**（`leader.followers` 表键，不含 `itemfollowers`）的普通字段 `hostile` 写成同一个值——无半径、不按标签筛 | [Herd](../../../raw/current/scripts/components/followerherder.lua#L29-L33) |
| 扣次 | 然后 `finiteuses:Use(2.5)` | [扣次](../../../raw/current/scripts/components/followerherder.lua#L35-L37) |
| 召集巢内 | 以**使用者**为圆心、`SPIDER_WHISTLE_RANGE = 16` 搜 `spidercocoon` 或 `spiderden`（one-of），要求 `childspawner.childreninside > 0` 且实体提供 `SummonChildren` 才调用；死亡／冰冻由各宿主的方法自己判 | [OnHerd](../../../raw/current/scripts/prefabs/spider_whistle.lua#L23-L32) |
| 唤醒与标记 | 同半径搜 `spider`（must），排除 `spiderqueen`／`creaturecorpse`／`NOCLICK`；对**正在睡觉**的蜘蛛唤醒并加 `spider_summoned_buff` | [OnHerd](../../../raw/current/scripts/prefabs/spider_whistle.lua#L20-L21)、[唤醒](../../../raw/current/scripts/prefabs/spider_whistle.lua#L34-L40) |
| 加 buff | 最后遍历使用者 `leader.followers`，给带 `spider` 标签的随从加 `spider_whistle_buff` | [OnHerd](../../../raw/current/scripts/prefabs/spider_whistle.lua#L42-L46) |

- **`SummonChildren` 是宿主各自的实例方法，口哨只按 `spiderden`／`spidercocoon` 两个标签命中。** 带这两个标签、本版又实现了同名方法的宿主有 `spiderden`／`spiderden_2`／`spiderden_3`（共用工厂，带 `spiderden`）、`moonspiderden`、`dropperweb`、`spiderhole`（后三者同样带 `spiderden`，爬穴的标签由 `commonfn` 的实参传入）与带 `spidercocoon` 的海茧；同文件另一注册 `spiderhole_rock` 走 `commonfn("med")`，既无标签也无 `childspawner`，口哨不会命中。门禁并不统一：只有 `spiderden` 与海茧先拒已死亡／冰冻宿主，`moonspiderden` 只查 `childspawner`，`dropperweb` 与 `spiderhole` 只查 `health:IsDead()`。释放出的子体都会加 `spider_summoned_buff`；`spiderden` 在巢已 `bedazzled` 时补一次 `PacifySpiders()`，海茧与 `dropperweb` 还会让子体进 `dropper_enter`（海茧先判 `HasState`）。[巢](../../../raw/current/scripts/prefabs/spiderden.lua#L427-L447)、[海茧](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L269-L288)、[海茧标签](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L313-L319)、[月石巢](../../../raw/current/scripts/prefabs/moonspiderden.lua#L179-L189)、[垂丝网](../../../raw/current/scripts/prefabs/dropperweb.lua#L71-L82)、[爬穴](../../../raw/current/scripts/prefabs/spiderhole.lua#L109-L119)、[爬穴接线](../../../raw/current/scripts/prefabs/spiderhole.lua#L207-L235)、[公共工厂](../../../raw/current/scripts/prefabs/spiderhole.lua#L137-L175)、[爬穴两注册](../../../raw/current/scripts/prefabs/spiderhole.lua#L277-L278)
- **`spider_whistle_buff` 的键与效果**（`spider_buffs.lua` 的 `whistle_fn`，注册名 `spider_whistle_buff`，158 行文件的**首个**返回项）：时长 `SPIDER_WHISTLE_DURATION = 10` 秒；`extendedfn` 把 `target.defensive = true`、`target.no_targeting = true` 并 `DropTarget()`；`detachfn` **只**把 `no_targeting` 置回 false，不重置 `defensive`，且要先过 `target ~= nil and target:IsValid() and not target.components.health:IsDead()` 才会写。重复加同一个 buff 不会新建实体——`debuffable:AddDebuff` 对同名项走 `debuff:Extend`，即续时。[buff 定义](../../../raw/current/scripts/prefabs/spider_buffs.lua#L30-L71)、[续期](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[常量](../../../raw/current/scripts/tuning.lua#L6287-L6288)
- **`defensive`／`no_targeting` 的实际消费者**：`no_targeting` 让蜘蛛的 `FindTarget` 直接返回 nil、`OnAttacked` 首行早退；`defensive` 让蜘蛛 Brain 走 `DefensiveFollow` 而不是 `AggressiveFollow`（海黾同构）。韦伯自己被攻击时 `ReleaseSpiderFollowers` 会把这两个字段一起清掉，这是 buff 到期之外的第二条解绑路径。[选敌](../../../raw/current/scripts/prefabs/spider.lua#L210-L226)、[受击早退](../../../raw/current/scripts/prefabs/spider.lua#L308-L314)、[Brain](../../../raw/current/scripts/brains/spiderbrain.lua#L174-L183)、[海黾 Brain](../../../raw/current/scripts/brains/spider_waterbrain.lua#L134-L142)、[韦伯清字段](../../../raw/current/scripts/prefabs/webber.lua#L100-L107)
- **`spider_summoned_buff`**（`summon_fn`，158 行文件的**第三个**返回项）：时长 `SPIDER_SUMMON_TIME + math.random() * 2` = 12–14 秒；只写 `target.summoned = true/false`。消费端是洞穴蛛 Brain 的"白天不回家"条件与 `BasicWakeCheck` 的唤醒项——即"被口哨召出来的蜘蛛白天也不回巢"。[buff 定义](../../../raw/current/scripts/prefabs/spider_buffs.lua#L121-L154)、[Brain 条件](../../../raw/current/scripts/brains/spiderbrain.lua#L145-L145)、[唤醒判据](../../../raw/current/scripts/prefabs/spider.lua#L245-L257)

## 驱赶盒子（spider_repellent）

| 阶段 | 发生什么 | 证据 |
|---|---|---|
| 候选 | `repellent` 入口在使用者带 `spiderwhisperer` 时投放 `ACTIONS.REPEL`；执行时 `REPEL.fn` 只查物品有没有 `repellent` 组件，不再判角色 | [候选](../../../raw/current/scripts/componentactions.lua#L2883-L2887)、[执行](../../../raw/current/scripts/actions.lua#L5678-L5684) |
| 配置 | `AddRepelTag("spider")`、`AddIgnoreTag("spiderqueen")`、`SetRadius(SPIDER_REPELLENT_RADIUS = 8)`、`SetUseAmount(10)` | [配置](../../../raw/current/scripts/prefabs/spider_repellent.lua#L32-L36)、[常量](../../../raw/current/scripts/tuning.lua#L6309) |
| 第一步：解散随从 | 先遍历 `doer.components.leader.followers`——**这一步没有半径**，远处的随从同样处理；`ValidateTargetTags` 要求**拥有全部** `repel_tags`，通过则 `follower:StopFollowing()`，再调可选的 `onrepelfollowerfn` | [Repel](../../../raw/current/scripts/components/repellent.lua#L82-L90)、[校验](../../../raw/current/scripts/components/repellent.lua#L34-L48) |
| 第二步：清附近目标 | `onlyfollowers` 为假时，以**物品自身**坐标为圆心、半径 8 找带 `spider`、排除 `ignore_tags` 的实体，对其已有目标执行 `DropTarget()` | [附近扫描](../../../raw/current/scripts/components/repellent.lua#L92-L101) |
| 第三步：扣次 | `finiteuses:Use(10)` | [扣次](../../../raw/current/scripts/components/repellent.lua#L103-L105) |

- **`ignore_tags` 只管第二步**：`ValidateTargetTags` 里对应的排除循环是注释掉的，所以随从分支**不读** `ignore_tags`。原版把 `spiderqueen` 放进忽略表，只影响附近扫描；若蜘蛛女王真成了某人的随从，第一步照样会解散它。[注释掉的检查](../../../raw/current/scripts/components/repellent.lua#L41-L45)、[默认忽略表](../../../raw/current/scripts/components/repellent.lua#L1-L7)
- **"驱散"的实际语义**：第二步只 `DropTarget`，既不改阵营、不加逃跑、也不阻止 Brain 下一轮重新选敌；第一步只解除跟随关系，不伤害、不驱赶位移。三件事都要靠"`StopFollowing` ＋ 目标清空"这两步组合，且第二步只对有 `combat` 组件、当前持有目标的实体动手：以物品为心、半径 8 内带 `spider`、又不在 `ignore_tags` 里（默认排除 `spiderqueen`／`FX`／`NOCLICK`／`DECOR`／`INLIMBO`），不限随从。[StopFollowing](../../../raw/current/scripts/components/repellent.lua#L82-L90)、[DropTarget](../../../raw/current/scripts/components/repellent.lua#L96-L100)
- `StopFollowing` 对带 `neverexpire` 的随从直接返回、不解绑；蜘蛛随从一般不设该标记，但组件层不做保证。[永久随从](../../../raw/current/scripts/components/follower.lua#L399-L402)

## 蛛巢装饰套装（spiderden_bedazzler）

| 阶段 | 发生什么 | 证据 |
|---|---|---|
| 候选 | `bedazzler` 入口要求使用者带 `spiderwhisperer`、**目标**同时带 `spiderden` 与 `bedazzleable` 且**不带** `bedazzled`，满足才投放 `ACTIONS.BEDAZZLE` | [候选](../../../raw/current/scripts/componentactions.lua#L1073-L1077) |
| 目标检查 | `CanBedazzle` 按 `BURNING`→`BURNT`→`FROZEN`→`ALREADY_BEDAZZLED` 顺序拒绝，返回 `false, reason`；动作层 `BEDAZZLE.fn` 先调它，所以候选通过后仍会被目标状态否决 | [检查](../../../raw/current/scripts/components/bedazzler.lua#L9-L21)、[动作层](../../../raw/current/scripts/actions.lua#L5668-L5676) |
| 执行 | `Bedazzle` 调 `target.components.bedazzlement:Start()`，然后 `finiteuses:Use(BEDAZZLER_USE_AMOUNT = 20)` | [执行](../../../raw/current/scripts/components/bedazzler.lua#L23-L29)、[配置](../../../raw/current/scripts/prefabs/spiderden_bedazzler.lua#L39-L40) |
| 装饰态 | `bedazzlement:Start()`：先查 `bedazzled` 标签（已有则直接返回），再加标签、显示 `bedazzled_flare`、播 bedazzle 动画、`growable:StopGrowing()`、换小地图图标；**只有 `GetCurrentPlatform() == nil`（在地面）时**才 `DoTaskInTime(0)` 把菌毯半径改成 `SPIDERDEN_CREEP_RADIUS_BEDAZZLED`；最后起 1 秒周期的 `PacifySpiders` | [Start](../../../raw/current/scripts/components/bedazzlement.lua#L5-L36) |
| 周期安抚 | 每 `BEDAZZLEMENT_RATE = 1` 秒，以巢为圆心按巢阶段取 `BEDAZZLEMENT_RADIUS[stage]`（12／16／20）找 `spider`（排除 `spiderqueen`／`creaturecorpse`／`NOCLICK`），给每只加 `bedazzle_buff` | [PacifySpiders](../../../raw/current/scripts/components/bedazzlement.lua#L65-L80)、[常量](../../../raw/current/scripts/tuning.lua#L6300-L6303) |

- **可装饰对象只有蜘蛛巢的三个阶段**：`bedazzleable` 标签在 `MakeSpiderDenFn` 里统一添加，`spiderden`／`spiderden_2`／`spiderden_3` 共用该工厂。**蜘蛛女王不可装饰**（`spiderqueen.lua` 的标签集合里没有 `bedazzleable`，也没有 `spiderden`）；**海上蛛茧不可装饰**（`oceanvine_cocoon` 只有 `spidercocoon`，无 `spiderden`／`bedazzleable`），尽管它会被口哨的 `SummonChildren` 命中。[巢标签](../../../raw/current/scripts/prefabs/spiderden.lua#L709-L718)、[巢注册](../../../raw/current/scripts/prefabs/spiderden.lua#L838-L840)、[女王标签](../../../raw/current/scripts/prefabs/spiderqueen.lua#L134-L141)、[海茧标签](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L313-L319)
- **`bedazzle_buff` 的键与效果**（`spider_buffs.lua` 的 `bedazzle_fn`，注册名 `bedazzle_buff`，158 行文件的**第二个**返回项）：时长 `BEDAZZLEMENT_DURATION = 2` 秒；`extendedfn` 只在蜘蛛**原本没被装饰且当前无 leader** 时让它 `GoToState("hit")` 并 `SetHappyFace(true)`，随后**无条件**置 `target.bedazzled = true`；`detachfn` 先要求目标有效且存活，其中**无 leader** 的才做 `hit`／关笑脸，而 `target.bedazzled = false` 对有效活体一律执行。注意 buff 写的是蜘蛛自己实例上的 `bedazzled` 字段，与巢的 `bedazzled` **标签**是两个不同对象上的不同东西。[buff 定义](../../../raw/current/scripts/prefabs/spider_buffs.lua#L73-L119)、[常量](../../../raw/current/scripts/tuning.lua#L6302)
- **巢侧被装饰后的连带行为**（只列与 hilite 改动有关的三条）：小地图图标换成 `spiderden_bedazzled.png`、剃取降级后 15 帧自动 `Stop()`、子体出生时补一次 `PacifySpiders`。装饰态还让 `SpawnQueen`／战士分支跳过。[降级停装饰](../../../raw/current/scripts/prefabs/spiderden.lua#L658-L660)、[出生安抚](../../../raw/current/scripts/prefabs/spiderden.lua#L318-L325)、[图标切换](../../../raw/current/scripts/components/bedazzlement.lua#L21-L21)
- **装饰态可存读**：`bedazzlement` 有 `OnSave`／`OnLoad`，`bedazzled` 为真时读档后在 `DoTaskInTime(0)` 重新 `Start()`。[存读](../../../raw/current/scripts/components/bedazzlement.lua#L82-L95)

## 获得与入口

| 物品 | 配方 | 门禁 | 证据 |
|---|---|---|---|
| `spiderden_bedazzler` | 蛛丝 1＋莎草纸 1＋木板 2 | `TECH.NONE`＋`builder_tag="spiderwhisperer"` | [配方](../../../raw/current/scripts/recipes.lua#L325-L325) |
| `spider_whistle` | 蛛丝 3＋树枝 2 | `TECH.NONE`＋`builder_tag="spiderwhisperer"` | [配方](../../../raw/current/scripts/recipes.lua#L326-L326) |
| `spider_repellent` | 木板 2＋金块 2＋绳子 1 | `TECH.NONE`＋`builder_tag="spiderwhisperer"` | [配方](../../../raw/current/scripts/recipes.lua#L327-L327) |

- `builder_tag` 不是"锁定/解锁"机制，而是"只有带该标签的角色能看到并制作"；`spiderwhisperer` 在本版只有韦伯的工厂添加。[标签来源](../../../raw/current/scripts/prefabs/webber.lua#L37-L40)
- `spider_whistle` 另有**开局携带**入口：`GAMEMODE_STARTING_ITEMS.DEFAULT.WEBBER = { "spidereggsack", "monstermeat", "monstermeat", "spider_whistle" }`。[开局物品](../../../raw/current/scripts/tuning.lua#L3472)
- 三件都没有掉落表入口：`spider_repellent.lua`／`spiderden_bedazzler.lua` 无 `prefabs` 表、无生成点；口哨的 `prefabs` 表只声明 buff 依赖，不含自身产出。[依赖表](../../../raw/current/scripts/prefabs/spider_whistle.lua#L6-L10)
- **未找到的入口**（检索范围见"验证记录"）：`map/layouts.lua`、`map/rooms/**`、`map/boons.lua`、`map/static_layouts/**` 内以 `horn|whistle|bedazzler|repellent` 检索零命中，本文不声称布景或宝箱会给出这三件。

## 常见陷阱与限制

- **误区：口哨是"吹哨演奏"。** 它没有 `instrument` 组件、不带 `whistle` 标签（标签是 `spider_whistle`），走的是 `HERD_FOLLOWERS` 动作与 `followerherder`；PLAY 的标签分流到不了它，它也没有 `SetConsumption` 条目（扣次在组件内部）。把它按 [[reference/prefabs/horns-and-whistles|牛角／幸运哨子]] 的演奏链改写会直接失效。[口哨组件表](../../../raw/current/scripts/prefabs/spider_whistle.lua#L70-L87)
- **边界：口哨的 `hostile` 翻转不分蜘蛛不蜘蛛。** `Herd` 遍历的是使用者**全部**普通随从（蜂群、猪人等同样被写字段），并不筛 `spider` 标签；只有后面的 `spider_whistle_buff` 那一步按 `spider` 过滤。`hostile` 只是一个普通字段，是否产生行为取决于消费者。[翻转](../../../raw/current/scripts/components/followerherder.lua#L29-L33)、[buff 过滤](../../../raw/current/scripts/prefabs/spider_whistle.lua#L42-L46)
- **边界：`hostile` 是物品自身的开关，不按每个随从的原值取反。** 同一个口哨连吹两次，全体随从依次被写成 `false` 再写回 `true`；新加入的随从不会自动继承。[开关属于物品](../../../raw/current/scripts/components/followerherder.lua#L1-L4)
- **误区：驱赶盒子能"赶走"蜘蛛。** 随从分支只解除跟随（只要带 `spider` 标签就不限距离，远处随从一样解绑；带 `neverexpire` 的直接返回），附近分支只清战斗目标，都不改阵营、不给逃跑、不位移，也不阻止下一轮重新索敌；盒子半径 8 的中心是**物品**，不是使用者。[两条分支](../../../raw/current/scripts/components/repellent.lua#L82-L101)
- **边界：盒子的 `spiderqueen` 忽略标签对随从不生效。** `ValidateTargetTags` 的排除循环是注释状态，忽略表只喂给附近的 `FindEntities`。[忽略表用途](../../../raw/current/scripts/components/repellent.lua#L34-L48)
- **边界：装饰只对蜘蛛巢三个阶段有效，不能装饰蛛后或海上蛛茧。** 候选层要求目标同时带 `spiderden` 与 `bedazzleable`；海茧虽然带 `spidercocoon` 且能被口哨召集，但没有这两个标签。[候选](../../../raw/current/scripts/componentactions.lua#L1073-L1077)、[海茧标签](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L313-L319)
- **边界：装饰本身的"安抚"是巢发起的周期 buff，不是套装的效果。** 套装只负责 `Start()` 与扣一次耐久；周期安抚由 `bedazzlement` 每 `BEDAZZLEMENT_RATE = 1` 秒的任务发放，每次 `AddDebuff` 都把 2 秒时长续满——蜘蛛离开半径后**只是不再被这个任务续期**，已挂上的 `bedazzle_buff` 仍按最后一次续时到期；巢体 `Stop()` 也不会逐个撤 buff。装饰态存读会在 `DoTaskInTime(0)` 重开 `Start()`，但已发出的 `bedazzle_buff` 不随巢的存读重建。[周期任务](../../../raw/current/scripts/components/bedazzlement.lua#L35-L36)、[续期](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[存读](../../../raw/current/scripts/components/bedazzlement.lua#L82-L95)
- **边界：三件的次数不是配置常量而是推导值。** 源码只写 `UseAmount`，`total` 是组件默认 100；不要直接用 `TUNING.SPIDER_REPELLENT_USES = 20` 推算盒子次数（该常量零消费者）。[默认 100](../../../raw/current/scripts/components/finiteuses.lua#L10-L21)、[未用常量](../../../raw/current/scripts/tuning.lua#L6308)
- **边界：口哨的 `spider_whistle` 标签没有消费端。** 该标签只在工厂里添加，全库检索 `HasTag("spider_whistle")` 零命中；不要把它当作"可被其它系统识别的哨子类"来依赖。[标签](../../../raw/current/scripts/prefabs/spider_whistle.lua#L64-L64)
- **边界：候选过滤不等于执行保证。** 三个 `componentactions` 入口都按 `spiderwhisperer` 筛使用者，但执行层只有 `HERD_FOLLOWERS.fn` 再调一次 `CanHerd`；`REPEL.fn` 完全不判角色，`BEDAZZLE.fn` 只判目标状态。组件层能复用的检查只有 `CanHerd`／`CanBedazzle` 两个函数，`Bedazzler:Bedazzle` 自己并不调用 `CanBedazzle`——模组里直接 `Repel`／`Bedazzle` 时必须自己补门禁。[三个入口](../../../raw/current/scripts/componentactions.lua#L2734-L2738)、[Herd 动作](../../../raw/current/scripts/actions.lua#L5658-L5666)、[Repel 动作](../../../raw/current/scripts/actions.lua#L5678-L5685)、[Bedazzle 动作](../../../raw/current/scripts/actions.lua#L5668-L5676)、[组件直调](../../../raw/current/scripts/components/bedazzler.lua#L23-L29)

## 验证记录

- 2026-11-21，Steam build 26474873。核对韦伯口哨检查巢体子体的通路与洞穴蛛网岩的主体入口。

- 源码审阅：2026-11-16（首轮 2026-11-14），Steam buildid 26474873。逐行通读 `prefabs/spider_whistle.lua`（92 行）、`prefabs/spider_repellent.lua`（49 行）、`prefabs/spiderden_bedazzler.lua`（50 行）与 `prefabs/spider_buffs.lua`（158 行）全文，核验三个物品注册名与工厂分界、三个 buff 注册名与返回顺序（`spider_whistle_buff`／`bedazzle_buff`／`spider_summoned_buff`，依次对应 `whistle_fn`／`bedazzle_fn`／`summon_fn`）；通读 `components/followerherder.lua`（44 行）、`components/repellent.lua`（108 行）、`components/bedazzler.lua`（31 行）、`components/bedazzlement.lua`（97 行）。支撑读段：`components/finiteuses.lua`、`components/debuffable.lua`、`components/leader.lua`、`components/follower.lua`、`prefabs/spider.lua`（选敌／受击／唤醒／注册表）、`prefabs/spiderden.lua`（`SummonChildren`／`bedazzleable` 标签／降级停装饰／注册）、`prefabs/spiderqueen.lua` 标签段、`prefabs/oceanvine_cocoon.lua`（标签与 `SummonChildren`）、`prefabs/moonspiderden.lua` 与 `prefabs/dropperweb.lua`（各自的 `SummonChildren` 与 `spiderden` 标签）、`prefabs/webber.lua`（`spiderwhisperer` 与随从字段清理）、`brains/spiderbrain.lua`／`spider_waterbrain.lua`、`stategraphs/SGwilson.lua` 的 `herd_followers`／`repel_followers` 状态与 ActionHandler、`stategraphs/SGwilson_client.lua` 的转发、`actions.lua`、`componentactions.lua`、`standardcomponents.lua`（`MakeSmallBurnable`）、`tuning.lua`、`recipes.lua`、`prefablist.lua`、`screens/redux/scrapbookdata.lua`。
- 定性与定量交叉校验：可用次数由"默认 100 点 ÷ UseAmount"推导为 40／10／5，与图鉴 `scrapbookdata.lua` 的 `finiteuses=40`／`10`／`5` 三项逐一吻合；`SMALL_BURNTIME` = `seg_time*0.25` = 7.5 秒由 `seg_time=30` 推得，均为源码推导值，未经运行计时。
- 否定断言检索范围：`HasTag("spider_whistle")` 全库零命中；`SPIDER_REPELLENT_USES` 全库只命中 `tuning.lua` 定义处；`bedazzleable` 在 `prefabs/` 内只命中 `spiderden.lua` 一处；`AddTag("spider")` 全库只有 `spider.lua` 与 `spiderqueen.lua` 两处；世界生成四类路径（`map/layouts.lua`、`map/rooms/**`、`map/boons.lua`、`map/static_layouts/**`）以 `horn|whistle|bedazzler|repellent` 检索零命中（同范围以 `spiderden` 检索有命中，说明检索有效）。
- 未覆盖：`followerherder` 写入的 `hostile` 字段对蜘蛛以外物种的 AI 消费未逐个核验（`brains/` 内 `hostile` 的消费点只有 `daywalker2brain` 与 `wagboss_robotbrain`，均非蜘蛛）；`bedazzlement` 的地皮蔓延半径与 `SpawnQueen` 分支细节归巢体页；三件物品的图鉴 `specialinfo` 文案表（`SPIDERWHISTLE`／`SPIDERREPELLENT`／`DENBEDAZZLER`）实际显示串未展开；各宿主 `SummonChildren` 一次放出几只由 `childspawner` 的巢内计数决定，未做游戏内计数，`moonspiderden`／`dropperweb` 的子体在被召集后的仇恨与回巢行为也未实测。
- 游戏运行：未运行。所有秒数与次数均为源码常量推导，未做实际计时或耐久消耗实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 演奏与群体效应主章节（跟随上限／忠诚时间）：[[reference/prefabs/horns-and-whistles]]
- 组件：[[reference/components/followerherder]]、[[reference/components/repellent]]、[[reference/components/bedazzler]]、[[reference/components/bedazzlement]]
- 随从关系与耐久：[[reference/components/follower]]、[[reference/components/leader]]、[[reference/components/finiteuses]]、[[reference/components/debuffable]]
- 同族页面：[[reference/prefabs/spider-remedies]]、[[reference/prefabs/spider-mutators]]、[[reference/prefabs/spider_heal_fx]]
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
