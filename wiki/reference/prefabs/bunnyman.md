---
title: "兔人（bunnyman）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "核对兔屋住户如何因胡萝卜认主、因携肉索敌，以及低理智观测、暗影陷阱和万圣夜吸血兔各怎样影响行为与战利品。"
aliases: ["bunnyman", "兔人", "吸血兔", "兔人吃胡萝卜招募", "兔人携肉索敌", "兔人胡须掉落"]
tags: [prefab, creature, ai, aura, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bunnyman.lua", "prefabs/rabbithouse.lua", "prefabs/shadow_trap.lua", "components/trader.lua", "components/follower.lua", "components/leader.lua", "components/combat.lua", "components/lootdropper.lua", "components/health.lua", "components/sleeper.lua", "components/timer.lua", "componentutil.lua", "entityscript.lua", "stategraphs/SGbunnyman.lua", "brains/bunnymanbrain.lua", "brains/vampirebunnybrain.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔人（bunnyman）

## 快速判断

- **职责与适用**。可用胡萝卜交易招募的兔屋住户。追查肉类引战看[招募与阵营](#招募与阵营)，追查酸雨和洞穴相位的归巢分支看[[reference/mechanisms/ai/bunnymanbrain|兔人行为树]]。兔年神龛生成的[[reference/prefabs/cozy-bunnyman|舒适的兔人]]有自己的工厂、状态图和行为树。
- **形态与副作用**。普通兔人的低理智观测、暗影陷阱强制变形、万圣夜吸血兔走不同路径。吸血兔更换 Brain、禁用交易并清掉领袖，仍使用原状态图。若要按死因结算兔绒，查看[形态与战利品](#形态与战利品)。[转换](../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L490)、[普通接入](../../../raw/current/scripts/prefabs/bunnyman.lua#L673-L700)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bunnyman` | `fn` 先建带网络的角色，装 `manrabbit` 动画 bank、`manrabbit_build` 外观、`talker` 与 `spawnfader`。`SetPristine` 后非主模拟安装名称复制回调即返回，主模拟继续挂行为组件和 `SGbunnyman`、`bunnymanbrain` | `STRINGS.NAMES.BUNNYMAN` 为「兔人」。`named` 默认从 `BUNNYMANNAMES` 抽实例名。吸血形态仍是同一个注册，主模拟调用 `SetPrefabNameOverride("vampire_bunny")`，非主模拟在复制回调按 `monster` 标签做名称覆盖。实际名称键为 `STRINGS.NAMES.VAMPIRE_BUNNY`，简中「吸血兔」。[构造](../../../raw/current/scripts/prefabs/bunnyman.lua#L516-L569)、[取名](../../../raw/current/scripts/prefabs/bunnyman.lua#L608-L610)、[安装](../../../raw/current/scripts/prefabs/bunnyman.lua#L673-L705)、[转换名](../../../raw/current/scripts/prefabs/bunnyman.lua#L433-L444)、[复制](../../../raw/current/scripts/prefabs/bunnyman.lua#L493-L496)、[实显优先级](../../../raw/current/scripts/entityscript.lua#L687-L691)、[兔人译名](../../../raw/current/scripts/languages/chinese_s.po#L342730-L342732)、[吸血兔译名](../../../raw/current/scripts/languages/chinese_s.po#L353960-L353962) |

- [[reference/prefabs/rabbithouse|兔屋]]把 `bunnyman` 配为住户，初始化没住户且未排重生时，用 `spawner.childname` 生成、认领并让住户进屋。放出与重生等条件见[[reference/prefabs/rabbithouse#出门归巢与重生|出门、归巢与重生]]。[住户配置](../../../raw/current/scripts/prefabs/rabbithouse.lua#L237-L242)、[初次生成](../../../raw/current/scripts/prefabs/rabbithouse.lua#L145-L157)

## 招募与阵营

- **胡萝卜先到手，再判断是否认主。** 常规交易先检查启用、存活、睡眠和忙碌等门禁。兔人的接受测试允许头部装备或 `eater:CanEat(item)` 认可的食物。交生、熟胡萝卜时，已有领袖且忠诚度超过 90% 会拒绝。通过后交易组件先尝试把物品交给库存，再执行接收回调。胡萝卜须确认落在兔人所有的库存，或原物品已失效且库存中找到相同种类的堆叠，才继续处理忠诚。若赠送者正是当前战斗目标，本次处理清目标。否则，赠送者有 `leader` 时进入招募分支。该分支仅在赠送者未参加小游戏时派发 `makefriend` 并添加随从，无论是否参加都会调用 `AddLoyaltyTime`。普通基础 240 秒，`polite` 赠送者多 120 秒。加时读取兔人当时的领袖及其倍率，并受随从最长时限约束。戴帽回调则移除原头部装备再装备新帽。[门禁与交易顺序](../../../raw/current/scripts/components/trader.lua#L104-L153)、[接受测试](../../../raw/current/scripts/prefabs/bunnyman.lua#L157-L170)、[回调](../../../raw/current/scripts/prefabs/bunnyman.lua#L172-L216)、[认主](../../../raw/current/scripts/components/leader.lua#L189-L199)、[忠诚计算](../../../raw/current/scripts/components/follower.lua#L353-L388)、[每段秒数](../../../raw/current/scripts/tuning.lua#L19)、[基础忠诚](../../../raw/current/scripts/tuning.lua#L2380-L2382)
- **携肉是常态主动选敌的一条分支。** 在场兔人定期搜索带 `_combat`、`_health` 且至少有 `monster`、`player`、`pirate` 之一的候选。通过战斗和装备排除检查后，`monster`、`wonkey`、`pirate` 分支可直接合格，否则要求库存持肉，且在 8 单位内。携肉检测查 `FOODTYPE.MEAT` 的可食物、排除带 `smallcreature` 的物品，穿戴带 `hidesmeats` 的装备会使这个请求返回假。带 `manrabbitscarer` 的已装备物品则在选敌判断的外层排除。普通留敌函数重新查可选敌性和目标的 `hiding` 状态标签。[搜索与留敌](../../../raw/current/scripts/prefabs/bunnyman.lua#L259-L284)、[调度](../../../raw/current/scripts/prefabs/bunnyman.lua#L673-L676)、[携肉检查](../../../raw/current/scripts/componentutil.lua#L768-L780)、[范围配置](../../../raw/current/scripts/tuning.lua#L2394)
- **直接受击与战斗分享各走自己的门禁。** 遭打会尝试设置攻击者为目标，`attacked` 和 `newcombattarget` 都可向同注册的非吸血兔建议目标，暗影寄生宿主改向其他宿主建议，吸血兔跳过分享。组件会检查来源能否仇恨该目标，接收者有目标时也不会走默认建议分支。与[[reference/prefabs/rabbitking|兔王]]发生仇恨判断时，`ShouldAggro` 可直接认兔王为领袖，或沿 `rabbitking_manrabbit` 目标的领袖链找到兔王。副作用包括添加忠诚，再视兔王当前有无目标建议追击。[事件](../../../raw/current/scripts/prefabs/bunnyman.lua#L226-L257)、[分享约束](../../../raw/current/scripts/components/combat.lua#L188-L238)、[兔王转领袖](../../../raw/current/scripts/prefabs/bunnyman.lua#L354-L389)、[仇恨消费者](../../../raw/current/scripts/components/combat.lua#L422-L449)

## 形态与战利品

| 情况 | 形态、执行门禁与结果 | 战利品选择 |
|---|---|---|
| 普通 | 最大生命 200、基础攻击 40、攻击间隔配置 2 秒。默认休眠按洞穴白昼检查。[工厂](../../../raw/current/scripts/prefabs/bunnyman.lua#L648-L681)、[常量](../../../raw/current/scripts/tuning.lua#L2382-L2394)、[休眠判断](../../../raw/current/scripts/components/sleeper.lua#L113-L124) | 普通池只抽一件，胡萝卜、肉、[[reference/prefabs/manrabbit-tail|兔绒]]权重 3、3、2。[选表](../../../raw/current/scripts/prefabs/bunnyman.lua#L303-L317)、[抽取](../../../raw/current/scripts/components/lootdropper.lua#L186-L200) |
| 低理智观测 | 客户端 `insane` 覆盖指向 `manrabbit_beard_build`。服务端光环计算要求观测者处于疯狂模式、理智比例达到或低于对应阈值（普通 40%，带 `dappereffects` 为 30%），置 `beardlord` 并重排 5 秒清理，强制定时器仍在时保留标志。该光环对满足条件的观测者为中度负值。普通条件下对应领袖可得到小幅正光环。[外观](../../../raw/current/scripts/prefabs/bunnyman.lua#L542-L548)、[光环与标志](../../../raw/current/scripts/prefabs/bunnyman.lua#L72-L98)、[观测回调](../../../raw/current/scripts/prefabs/bunnyman.lua#L144-L155)、[阈值](../../../raw/current/scripts/tuning.lua#L2359-L2360) | 掉落回调独立检查死亡来源（若取到其随从领袖则检查领袖）的理智及模式。命中时选 2 胡须、1 怪物肉。仅出现胡须外观或 `beardlord` 标志无法证明掉落走这支。[固定表](../../../raw/current/scripts/prefabs/bunnyman.lua#L41-L42)、[死因](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L147-L164)、[选择](../../../raw/current/scripts/prefabs/bunnyman.lua#L303-L317) |
| 暗影陷阱强制 | 陷阱向可强制变形目标派发带持续时间的 `ms_forcenightmarestate`。兔人开始或延长 `forcenightmare`，设置变形标志并切换主模拟动画 build。计时结束时，在场且未休眠的兔人若带状态标签 `busy` 且无 `sleeping`，会延后 1 秒。该条件未满足时，解除计时监听并恢复常态 build，包括引擎休眠或在 limbo 的兔人。退场特效只在场且未休眠时播放。若仍有观察清理任务，恢复 build 后保留 `beardlord`。观察任务到期时会再查强制定时器是否存在。读档时非吸血形态按恢复的 timer 恢复强制外观。[派发](../../../raw/current/scripts/prefabs/shadow_trap.lua#L156-L172)、[接收与恢复](../../../raw/current/scripts/prefabs/bunnyman.lua#L100-L141)、[观察任务清理](../../../raw/current/scripts/prefabs/bunnyman.lua#L85-L98)、[载入](../../../raw/current/scripts/prefabs/bunnyman.lua#L320-L351)、[组件存读](../../../raw/current/scripts/components/timer.lua#L122-L142) | 有 `forcenightmare` 时优先选 1 噩梦燃料、2 胡须、1 怪物肉。[表与门禁](../../../raw/current/scripts/prefabs/bunnyman.lua#L41-L42)、[选择](../../../raw/current/scripts/prefabs/bunnyman.lua#L303-L317) |
| 万圣夜吸血兔 | 万圣夜初始化只判一次。处于洞穴、未被暗影寄生且没有已装备物品时按 30% 抽取。成功后换 Brain、清领袖、禁用交易及强制梦魇回调，将最大生命和当前生命设为 600，并改变移速、常态睡眠条件、索敌和理智光环。有归属兔屋时也会通知房屋切换。存档记住吸血身份与初始化标志，载入时只有活动开启才还原吸血形态，非活动载入保留曾变异标志。载入后的吸血兔会丢下已装备物品。[判定](../../../raw/current/scripts/prefabs/bunnyman.lua#L499-L511)、[任务接线](../../../raw/current/scripts/prefabs/bunnyman.lua#L692-L700)、[转换](../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L490)、[载入](../../../raw/current/scripts/prefabs/bunnyman.lua#L320-L351)、[生命赋值](../../../raw/current/scripts/components/health.lua#L504-L508)、[活动配置](../../../raw/current/scripts/tuning.lua#L9848-L9856) | 取消普通掉落回调，固定 2 怪物肉、1 兔绒。活动开启时加三次随机糖果和 1 个南瓜炸弹，另有南瓜炸弹和装饰的独立概率项。[固定表](../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L414)、[活动池](../../../raw/current/scripts/prefabs/bunnyman.lua#L466-L475)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L202-L211) |

普通死亡先按当前掉落表生成物品列表。实际能留尸时由实体缓存于死亡战利品处理组件，随后传给尸体。暗影寄生宿主死亡若走复活分支，本轮死亡态跳过 `DropDeathLoot`。执行时点见[[reference/stategraphs/SGbunnyman#死亡与留尸|死亡与留尸]]。[死亡分支](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L147-L175)、[缓存与掉落](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[传给尸体](../../../raw/current/scripts/componentutil.lua#L1563-L1579)

## 关联机制导航

| 类型／对象 | 接入与证据 |
|---|---|
| `talker`、`spawnfader`、`named`、`inspectable` | 前两者在分端前挂入。主模拟挂名字、跟从状态检查，吸血形态替换通用显示名并压制说话。[共同装配](../../../raw/current/scripts/prefabs/bunnyman.lua#L548-L569)、[取名](../../../raw/current/scripts/prefabs/bunnyman.lua#L608-L610)、[检查](../../../raw/current/scripts/prefabs/bunnyman.lua#L656-L657)、[转换](../../../raw/current/scripts/prefabs/bunnyman.lua#L438-L446)、[禁言](../../../raw/current/scripts/prefabs/bunnyman.lua#L477-L484) |
| `locomotor`、`embarker`、`drownable` | 主模拟建立移动，允许平台间跳跃，再挂状态图。[[reference/components/locomotor]]。[配置](../../../raw/current/scripts/prefabs/bunnyman.lua#L581-L588)、[状态图接入](../../../raw/current/scripts/prefabs/bunnyman.lua#L678-L686) |
| `eater`、`inventory`、`trader`、`follower` | 主模拟用 `VEGGIE`／`RAW` 食性、库存和跟从状态构成交易条件。[[reference/components/trader]]、[[reference/components/follower]]。[食性表](../../../raw/current/scripts/prefabs/bunnyman.lua#L514)、[食性挂载](../../../raw/current/scripts/prefabs/bunnyman.lua#L590-L594)、[库存与交易](../../../raw/current/scripts/prefabs/bunnyman.lua#L613-L639) |
| `combat`、`health`、`lootdropper`、`sanityaura` | 主模拟配置争斗、掉落选择、周期间隔恢复和光环。[[reference/components/combat]]、[[reference/components/lootdropper]]。[战斗](../../../raw/current/scripts/prefabs/bunnyman.lua#L596-L604)、[恢复和掉落](../../../raw/current/scripts/prefabs/bunnyman.lua#L613-L626)、[光环](../../../raw/current/scripts/prefabs/bunnyman.lua#L643-L644) |
| `knownlocations`、`timer`、`sleeper`、`homeseeker` | 工厂装三者作地点记忆、强制形态计时和睡眠。房屋认领和出入改变 `homeseeker`，有屋时 Brain 可申请进屋。[[reference/components/homeseeker]]、[[reference/prefabs/rabbithouse]]。[常驻组件](../../../raw/current/scripts/prefabs/bunnyman.lua#L630-L648)、[归巢候选](../../../raw/current/scripts/brains/bunnymanbrain.lua#L94-L113) |
| `burnable`、`propagator`、`freezable`、`hauntable`、`bloomer`、`acidinfusible` | 主模拟挂环境交互组件。角色燃烧 helper 同时挂传播组件，冻结和作祟通过各自 helper 安装，作祟可触发逃跑恐慌。[挂载](../../../raw/current/scripts/prefabs/bunnyman.lua#L590-L606)、[冻结与酸雨](../../../raw/current/scripts/prefabs/bunnyman.lua#L652-L662)、[作祟](../../../raw/current/scripts/prefabs/bunnyman.lua#L681-L686)、[角色燃烧](../../../raw/current/scripts/standardcomponents.lua#L264-L275)、[冻结](../../../raw/current/scripts/standardcomponents.lua#L352-L359)、[恐慌](../../../raw/current/scripts/standardcomponents.lua#L1237-L1253) |
| `SGbunnyman`、`bunnymanbrain`、`vampirebunnybrain` | 普通与吸血兔共用一个 SG，进入不同的攻击和移动状态。两种 Brain 分别调度追击和归巢。[[reference/stategraphs/SGbunnyman]]、[[reference/mechanisms/ai/bunnymanbrain]]。[默认挂载](../../../raw/current/scripts/prefabs/bunnyman.lua#L681-L686)、[换 Brain](../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L433)、[吸血归巢](../../../raw/current/scripts/brains/vampirebunnybrain.lua#L35-L55) |
| `statue_transition_2`、`shadow_despawn` | 暗影变形转换实际生成前者。非强制进入路径的特效回调还可生成后者，有平台时挂父实体，并监听平台移除后脱离。[特效](../../../raw/current/scripts/prefabs/bunnyman.lua#L49-L69) |

## 常见陷阱与限制

- **收到胡萝卜仍可没认主。** 交易与入库、清仇恨、认主、实际进食是不同步骤。给当前敌对的兔人一根胡萝卜成功入库后，该次只执行清目标分支。后续是否重新仇恨仍受索敌、受击与目标分享控制。[已收回调](../../../raw/current/scripts/prefabs/bunnyman.lua#L172-L206)、[主动与被动索敌](../../../raw/current/scripts/prefabs/bunnyman.lua#L238-L284)

## 验证记录

- 源码审阅覆盖实际注册和简中名称、房屋认领入口、交易与索敌、变形和存读分支、战利品选择及 SG／Brain 挂载。
- 未覆盖地图房屋布点、寄生复活内部流程、动画资源存在性及名称覆盖在既有客户端实例上的实时传播。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
