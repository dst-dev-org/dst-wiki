---
title: "小浣猫与藏身道具（kitcoon）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "对照八种地貌小浣猫、特殊小浣猫与藏身道具，查活动布点、抚摸跟随、进托儿所及捉迷藏时本体和道具的切换。"
aliases: ["kitcoon_deciduous", "kitcoon_desert", "kitcoon_forest", "kitcoon_grass", "kitcoon_hider_prop", "kitcoon_marsh", "kitcoon_moon", "kitcoon_rocky", "kitcoon_savanna", "kitcoon_yot", "小浣猫", "小浣猫捉迷藏", "小浣猫躲在哪里", "特殊小浣猫", "小浣猫藏身道具", "抚摸小浣猫"]
tags: [prefab, creature, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/kitcoon.lua", "prefabs/kitcoonden.lua", "prefabs/forest.lua", "components/specialeventsetup.lua", "components/kitcoonden.lua", "components/hideandseekhider.lua", "components/hideandseekhidingspot.lua", "components/kitcoon.lua", "components/leader.lua", "components/follower.lua", "prefabs/kitcoon_nametag.lua", "brains/kitcoonbrain.lua", "stategraphs/SGkitcoon.lua", "prefabs/critters.lua", "actions.lua", "componentactions.lua", "entityreplica.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小浣猫与藏身道具（kitcoon）

## 快速判断

- **实体与玩法。** 八种地貌小浣猫和一种特殊小浣猫共用工厂，主模拟使用 [[reference/stategraphs/SGkitcoon|小浣猫状态图]] 与 [[reference/mechanisms/ai/kitcoonbrain|小浣猫行为树]]。藏身道具由藏点组件在小浣猫藏进去时生成，用动画与周期音效提示位置。[工厂和图](../../../raw/current/scripts/prefabs/kitcoon.lua#L291-L335) · [藏点消费](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L58-L83)
- **区分名称。** 本页的九个生物注册简中种类名均为「小浣猫」，围绕地貌藏点、托儿所与跟随。岩石巢穴领养的「浣猫崽」属于 [[reference/prefabs/critters#注册与构造|critter_kitten]]，它的玩伴候选另接受 `kitcoon` 标签。[小浣猫译名](../../../raw/current/scripts/languages/chinese_s.po#L347015-L347062) · [浣猫崽译名](../../../raw/current/scripts/languages/chinese_s.po#L344625-L344632) · [领养变体配置](../../../raw/current/scripts/prefabs/critters.lua#L374-L375)
- **先找哪一端。** 玩法开局资格、找方和结算归 [[reference/prefabs/kitcoon-den#猫狸收容与捉迷藏|小浣猫托儿所]]。本页解释发现、归属和藏点控制。项圈与命名写入见 [[reference/prefabs/kitcoon-nametag#使用与解除|小浣猫项圈]]，名字与跟随归属走各自回调。[命名与静止守卫](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L38-L75) · [获得领袖回调](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L162)

## 注册与构造

`MakeKitcoon` 构造联网角色，各形态共用 `kitcoon` 动画 bank 并选择 `<name>_build`。角色物理、`kitcoon`／`companion` 等标签和动画在 `SetPristine` 前创建。后续组件、Brain 和 SG 属于主模拟。下表的区域键是春节活动初始化查世界拓扑 ID 所用的模式，现有藏点优先，并按数据决定备选落点。[动画与端边界](../../../raw/current/scripts/prefabs/kitcoon.lua#L206-L248) · [主模拟装配](../../../raw/current/scripts/prefabs/kitcoon.lua#L250-L306) · [从区域挑藏点](../../../raw/current/scripts/components/specialeventsetup.lua#L98-L150)

| 注册名／简中名 | 工厂分支与初始活动配置 | 证据 |
|---|---|---|
| `kitcoon_deciduous` · 小浣猫 | 基础变体，区域键 `Speak to the king`，区域内备选藏点 `deciduoustree_short`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L444) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347015-L347017) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L240) |
| `kitcoon_desert` · 小浣猫 | 基础变体，区域键 `Lightning Bluff`，区域内备选藏点 `houndbone`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L448) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347020-L347022) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L244) |
| `kitcoon_forest` · 小浣猫 | 基础变体，区域键 `Forest hunters`，区域内备选藏点 `evergreen_short`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L442) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347025-L347027) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L238) |
| `kitcoon_grass` · 小浣猫 | 基础变体，区域键 `Beeeees!`，区域内备选藏点 `flower`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L446) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347030-L347032) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L242) |
| `kitcoon_marsh` · 小浣猫 | 基础变体，区域键 `Squeltch`，区域内备选藏点 `marsh_bush`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L445) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347035-L347037) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L241) |
| `kitcoon_moon` · 小浣猫 | 基础变体，区域键 `MoonIsland_`，区域内备选藏点 `moonglass_rock`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L449) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347040-L347042) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L245) |
| `kitcoon_rocky` · 小浣猫 | 基础变体，区域键 `Dig that rock`，区域内备选藏点 `rock_moon`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L447) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347050-L347052) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L243) |
| `kitcoon_savanna` · 小浣猫 | 基础变体，区域键 `Great Plains`，区域内备选藏点 `grass`。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L443) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347055-L347057) · [活动配置](../../../raw/current/scripts/components/specialeventsetup.lua#L239) |
| `kitcoon_yot` · 小浣猫 | `MakeKitcoon(name, true)`，共用组件和动作。跳过基础计数，主模拟有独有的实例收集监听。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L450) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347060-L347062) · [独有分支](../../../raw/current/scripts/prefabs/kitcoon.lua#L318-L335) |
| `kitcoon_hider_prop` · 藏身道具 | `hider_fn`，联网 `DECOR`，在 pristine 前挂 `spawnfader` 并淡入。默认用 `kitcoon_savanna_build` 播循环 `hiding_small`，入藏时用本体 build 覆盖。主模拟设不单独持久化，安装声效任务和睡醒回调。此工厂的执行来自动画、计时与藏点事件监听。 | [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L451) · [道具工厂](../../../raw/current/scripts/prefabs/kitcoon.lua#L372-L405) · [覆盖外观](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L58-L73) |

九型译文来自精确种类键。命名道具可给目标写实例名。藏身道具使用工厂名及用途作检索，简中 `STRINGS.NAMES.KITCOON_*` 的精确键检索没有该道具的种类名。[命名写入](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L62-L66) · [同组种类键](../../../raw/current/scripts/languages/chinese_s.po#L347015-L347062)

### 活动布点与特殊变体

- **基础八型。** 地表世界挂 `specialeventsetup`。检查当前事件相对上次新增的项目，新增 `YOT_CATCOON` 才走活动布局代码。它查询当前世界活动监听返回的已有实体，并按已存在的注册移除相应生成项。余下基础变体逐个生成并尝试藏入区域里的现有实体或新建藏点。备选点还会尝试应急场景，最终可落在玩家出发点附近而未藏好。[地表安装](../../../raw/current/scripts/prefabs/forest.lua#L674) · [活动初始化触发](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L322) · [现存实例与新增布局](../../../raw/current/scripts/components/specialeventsetup.lua#L228-L280) · [现存实例回复](../../../raw/current/scripts/prefabs/kitcoon.lua#L308-L316) · [应急落点与末级兜底](../../../raw/current/scripts/components/specialeventsetup.lua#L204-L225)
- **特殊小浣猫。** 活动中收容后托儿所计数恰好达到 8 时查询当前世界 `kitcoon_yot` 的回填。已有实例就跳过，没有才在窝边生成。这 8 是窝内计数，允许相同变体。新个体把托儿所作为临时藏点指针并调用 `Found(doer)`，发现者来自收容动作，设施自行部署吸纳时可能为空。调用前的临时藏点指针不等于已登记为窝内成员。[基础计数](../../../raw/current/scripts/prefabs/kitcoon.lua#L331-L335) · [独有回复](../../../raw/current/scripts/prefabs/kitcoon.lua#L318-L326) · [收容计数](../../../raw/current/scripts/components/kitcoonden.lua#L28-L37) · [生成及发现](../../../raw/current/scripts/prefabs/kitcoonden.lua#L65-L88) · [部署侧吸纳](../../../raw/current/scripts/prefabs/kitcoonden.lua#L34-L47)

## 跟随、托儿所与发现

- **抚摸换领袖。** `kitcoon` 的左键抚摸候选进入 `ACTIONS.PET`，动作给目标发 `on_petted`。执行时，抚摸者需要 `leader`，随后唤醒小浣猫。领袖不同时发 `makefriend` 并登记该玩家，停止恐慌和回窝计时，再切亲昵状态。试图给猫命名走项圈流程。[左键候选](../../../raw/current/scripts/componentactions.lua#L516-L526) · [PET 消费](../../../raw/current/scripts/actions.lua#L4238-L4248) · [抚摸回调](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L145) · [登记动作](../../../raw/current/scripts/components/leader.lua#L189-L199) · [实际改领袖](../../../raw/current/scripts/components/follower.lua#L316-L344)
- **领袖与归属。** 失去领袖时，宿主尝试收进以自身为中心的首个近处托儿所；得到领袖时先终止正在玩捉迷藏的藏匿，再注销已有窝的成员。收容由托儿所回调解除领袖、跟踪 `home` 并唤醒。这也是右键 `RETURN_FOLLOWER` 的消费端，动作还要求领袖就是操作者且操作者有附近托儿所标签。存档后置步骤从 `home` 重新登记。[领袖变化](../../../raw/current/scripts/prefabs/kitcoon.lua#L147-L162) · [遣返执行](../../../raw/current/scripts/actions.lua#L4251-L4262) · [收容和注销](../../../raw/current/scripts/prefabs/kitcoonden.lua#L65-L98) · [后置恢复](../../../raw/current/scripts/prefabs/kitcoon.lua#L189-L202) · [附近距配置](../../../raw/current/scripts/tuning.lua#L5278)
- **被谁找到。** `OnFound` 移除 `NOCLICK`。发现者为存活玩家时，有窝的小浣猫设 10 秒回窝计时，无窝且对方有 `leader` 才建立跟随；随后进入发现动画并可转亲昵。发现者不符合的情形，若小浣猫已经引擎休眠，尝试直接回窝；若仍活动，有窝则排回窝计时，同时进入驱出状态并开始恐慌。计时到时且离窝至少 10 单位时，尝试找附近可行落点或回窝坐标，瞬移、唤醒并进驱出状态。[发现动作](../../../raw/current/scripts/prefabs/kitcoon.lua#L69-L97) · [回窝执行](../../../raw/current/scripts/prefabs/kitcoon.lua#L49-L65) · [计时消费](../../../raw/current/scripts/prefabs/kitcoon.lua#L165-L171) · [距离定义](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [发现动画](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L123-L148)

## 藏身道具的接入与清理

1. `GoHide` 登记藏点、记本日已玩，并给藏点装 `hideandseekhidingspot`。主模拟小浣猫回调加 `NOCLICK`，按分配的藏匿等待时间启动恐慌。等待至少 31 帧时，预留最后 29 帧启动跳入前摇。即时分支直接调用 `HideInSpot`，会跳过 `OnHide`。延时到点时，藏点实体失效则调用 `Found(nil)`。实体仍有效时，先用 `OnHide` 生成短时 [[reference/prefabs/madscience_lab_goop|kitcoon_hide_fx]]，再访问该实体的藏点组件。[候选保留和计时](../../../raw/current/scripts/components/hideandseekhider.lua#L19-L64) · [小浣猫回调](../../../raw/current/scripts/prefabs/kitcoon.lua#L99-L127)
2. `HideInSpot` 把小浣猫挂藏点、移出活动场景，按其 `_hiding_prop` 生成道具并另挂到藏点。只有在该藏点 prefab 有偏移配置时才给道具安装引擎 Follower 并设置符号跟随。道具在主模拟隔 10 秒随机播音，首次延时单独随机；休眠取消，唤醒时须在场且未已有任务才重建。[藏身组合](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L58-L83) · [道具名接线](../../../raw/current/scripts/prefabs/kitcoon.lua#L250-L257) · [音效执行](../../../raw/current/scripts/prefabs/kitcoon.lua#L344-L405) · [音效频率及偏移](../../../raw/current/scripts/tuning.lua#L5294-L5306)
3. 藏点的采摘、工作、燃起、开容器、激活和拾取事件由道具作为监听者处理。搜索会先释放已藏的本体，脱父、回场景、复制藏点位置，通知 `Found(doer)`。再拆藏点组件，发 `onhidingspotremoved` 并显式移除尚有效的道具。藏点组件的拆除入口见 [[reference/components/hideandseekhidingspot#生命周期|藏点组件生命周期]]。真正藏下时可将小浣猫存为藏点组件的记录，读入时调用 `HideInSpot` 重建道具；正在赶去藏点时则保存剩余计时。[释放和移除](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L18-L48) · [事件及搜索](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L75-L93) · [搜索动作](../../../raw/current/scripts/actions.lua#L4264-L4270) · [藏点重建](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L96-L116) · [尚在赶路的存档](../../../raw/current/scripts/components/hideandseekhider.lua#L95-L126)

## 关联机制导航

| 类型／对象 | 装配与实际用途 |
|---|---|
| `follower`、`entitytracker`、`kitcoon`、`named`、`inspectable` | 主模拟建领袖和窝引用。follower 设置小游戏期间保留领袖，带通用复制；`kitcoon` 提供动作分类接入。named 给命名道具写入实例名。[挂载段](../../../raw/current/scripts/prefabs/kitcoon.lua#L259-L269) · [Kitcoon 组件](../../../raw/current/scripts/components/kitcoon.lua#L1-L10) · [组件复制名单](../../../raw/current/scripts/entityreplica.lua#L5-L25) · [命名写入](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L62-L66) |
| `locomotor`、`embarker`、`drownable` | 常规移动与登船、落水。代码将配置速度按体型比例缩放后赋给 locomotor，并允许跨平台跳跃。[移动装配](../../../raw/current/scripts/prefabs/kitcoon.lua#L280-L289) |
| `timer`、`sleeper`、`hideandseekhider` | 恐慌、回窝、受领袖距离影响的睡醒测试和藏时回调分别走自身组件。睡醒判断使用 `SLEEP_NEAR_LEADER_DISTANCE` 2.5。[[reference/components/hideandseekhider|藏匿组件]] 与 [[reference/components/hideandseekhidingspot#生命周期|藏点组件]] 从各端管理守候状态及清理。[组件挂载](../../../raw/current/scripts/prefabs/kitcoon.lua#L271-L295) · [睡醒门槛](../../../raw/current/scripts/prefabs/kitcoon.lua#L12-L27) · [恐慌计时](../../../raw/current/scripts/prefabs/kitcoon.lua#L44-L47) |
| 状态图／行为树 | [[reference/stategraphs/SGkitcoon|SGkitcoon]] 使用独立状态定义。[[reference/mechanisms/ai/kitcoonbrain|kitcoonbrain]] 管理命名暂停、主人或窝附近的活动顺序和玩耍候选。[实际安装](../../../raw/current/scripts/prefabs/kitcoon.lua#L301-L306) · [行为树根](../../../raw/current/scripts/brains/kitcoonbrain.lua#L269-L322) |
| 关联 Prefab | 成体浣猫见 [[reference/prefabs/catcoon|浣猫]]；托儿所与逗猫玩具见 [[reference/prefabs/kitcoon-den|小浣猫托儿所]]；项圈见 [[reference/prefabs/kitcoon-nametag|小浣猫项圈]]。 |
| 动画与效果 | 小浣猫共用动作包，专属 build 区分变体。藏身道具播隐藏动画和周期音效。延时藏匿切进去时，隐藏回调会另建短效动画，复制本体毛发符号。[角色资源](../../../raw/current/scripts/prefabs/kitcoon.lua#L206-L214) · [遮藏动画](../../../raw/current/scripts/prefabs/kitcoon.lua#L375-L389) · [短效启动](../../../raw/current/scripts/prefabs/kitcoon.lua#L120-L127) · [短效清理](../../../raw/current/scripts/prefabs/kitcoon.lua#L409-L438) |

## 常见陷阱与限制

- **提前翻找的边界。** `GoHide` 登记时已经装上藏点组件。右键动作候选和动作执行都可在道具生成前命中此组件。若此时翻找动作先结算，释放逻辑没有道具便跳过 `Found`，所以藏匿者的藏点指针和等待任务仍在。翻找仍会拆掉藏点组件。若计时到点时藏点实体依然有效且组件未重挂，等待回调会先走 `OnHide`，再尝试访问已经缺失的组件。此顺序由源码静态推导，未在游戏中重现。[右键候选](../../../raw/current/scripts/componentactions.lua#L434-L438) · [翻找动作](../../../raw/current/scripts/actions.lua#L4264-L4273) · [先放出再拆组件](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L85-L88) · [释放检查道具](../../../raw/current/scripts/components/hideandseekhidingspot.lua#L18-L32) · [Found 清指针和计时](../../../raw/current/scripts/components/hideandseekhider.lua#L70-L83) · [组件拆除顺序](../../../raw/current/scripts/entityscript.lua#L670-L684) · [等待回调查实体](../../../raw/current/scripts/components/hideandseekhider.lua#L19-L35)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核对十个注册、译名、活动生成、主模拟关系接入、藏匿和发现以及道具的消费者与清理。
- 未覆盖：各地图库实际落点、本地网络淡入观感、mod 改写名称和状态图的兼容分支。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
