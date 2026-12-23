---
title: "青年座狼（warglet）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查青年座狼的猎犬波次来源、有限嚎叫召唤、幸运哨子招募、两栖配置与死亡掉落，定位共享 Brain 和实际状态图。"
aliases: ["warglet", "青年座狼", "青年座狼嚎叫召唤", "猎犬波次升级"]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/warglet.lua", "prefablist.lua", "languages/chinese_s.po", "prefabs/forest.lua", "components/hounded.lua", "prefabs/cave.lua", "brains/wargbrain.lua", "stategraphs/SGhound.lua", "stategraphs/commonstates.lua", "components/leader.lua", "components/follower.lua", "components/follower_replica.lua", "components/combat.lua", "components/combat_replica.lua", "components/amphibiouscreature.lua", "prefabs/houndwhistle.lua", "components/health.lua", "components/health_replica.lua", "components/lootdropper.lua", "components/spawnfader.lua", "componentutil.lua", "prefabs/corpses_defs.lua", "standardcomponents.lua", "entityscript.lua", "entityreplica.lua", "tuning.lua", "mathutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 青年座狼（warglet）

## 快速判断

- 青年座狼是地表默认猎犬袭击的升级生物。要借鉴按波次名额替换生成物，查 `hounded` 的 `upgrade_spawn`、`ShouldUpgrade` 和最终放怪入口。[地表接线](../../../raw/current/scripts/prefabs/forest.lua#L646)、[默认配置](../../../raw/current/scripts/components/hounded.lua#L44-L93)、[扣名额与释放](../../../raw/current/scripts/components/hounded.lua#L942-L971)
- 它安装 [[reference/mechanisms/ai/wargbrain|座狼行为树]]，由 [[reference/stategraphs/SGhound|猎犬状态图]] 执行嚎叫、攻击和两栖动作。要调召唤，先看本页的宿主上限，再看共享 Brain 的请求门禁与 `SGhound` 的第 10 帧执行。[宿主接线](../../../raw/current/scripts/prefabs/warglet.lua#L272-L309)、[召唤配置](../../../raw/current/scripts/prefabs/warglet.lua#L343-L347)、[执行帧](../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L660)
- 它既能成为幸运哨子的跟随者，也能用自身 `leader` 接收召来的猎犬。招募、忠诚时间与嚎叫声由各自入口处理。[组件](../../../raw/current/scripts/prefabs/warglet.lua#L309-L313)、[口哨](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L35)、[召唤物归属](../../../raw/current/scripts/stategraphs/SGhound.lua#L127-L143)
- 生命、战斗与行为接线在主模拟侧，`spawnfader` 在两端构造。`noknockback` 拦公共击退入口，`nolunarmutate` 拦通用月亮变异资格。是否留尸另有门禁。[分界](../../../raw/current/scripts/prefabs/warglet.lua#L236-L280)、[击退](../../../raw/current/scripts/stategraphs/commonstates.lua#L3124-L3161)、[变异与留尸](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[留尸门禁](../../../raw/current/scripts/componentutil.lua#L1546-L1561)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `warglet`（青年座狼） | `Prefab("warglet", fncommon, assets, prefabs)`。公共段创建网络、角色物理、四向外观和 `spawnfader`，设置缩放 `1.5` 与 `hound`、`hostile`、`hound_summoner` 等标签，再 `SetPristine()`。主模拟段先挂 `locomotor`，再设 SG，随后完成两栖路线、Brain、其他组件和回调。 | 独立注册和工厂。简中显示键为 `STRINGS.NAMES.WARGLET`。成年形态见 [[reference/prefabs/warg|座狼家族]]。[加载名](../../../raw/current/scripts/prefablist.lua#L1407)、[注册](../../../raw/current/scripts/prefabs/warglet.lua#L369)、[构造](../../../raw/current/scripts/prefabs/warglet.lua#L236-L309)、[名称查找](../../../raw/current/scripts/entityscript.lua#L840-L844)、[简中译名](../../../raw/current/scripts/languages/chinese_s.po#L354559-L354562) |

## 关联机制导航

### 组件、状态图与同步

| 类型／对象 | 使用方式与生效条件 | Wiki／源码入口及证据 |
|---|---|---|
| SG／Brain `SGhound`、`wargbrain` | 主模拟安装。SG 记 `noknockback`、`nolunarmutate`，宿主提供 `chomp_power = 1.5` 给啃尸执行帧。Brain 负责召唤、啃尸、追击及游荡，目标来源由宿主的 `combat` 等入口提供。 | [[reference/stategraphs/SGhound#吃地面食物啃尸与续咬|啃尸执行]]、[[reference/mechanisms/ai/wargbrain#决策顺序|决策顺序]]。[接线](../../../raw/current/scripts/prefabs/warglet.lua#L272-L309)、[啃咬结算](../../../raw/current/scripts/stategraphs/SGhound.lua#L451-L473)、[维护战斗目标](../../../raw/current/scripts/prefabs/warglet.lua#L321-L326) |
| 组件 `locomotor`、`embarker`、`amphibiouscreature` | 主模拟允许跨平台跳跃与海上寻路，`embarker.antic = true`。陆跑速度字段为 `HOUND_SPEED / 1.5`，入水改为 `HOUND_SWIM_SPEED / 1.5`、跳距设为 `4`，出水恢复缓存。动画 bank 随两栖组件在 `hound`、`hound_water` 间切换。 | [[reference/components/locomotor#移动与动作边界|移动]]、[[reference/components/embarker#完成取消与生命周期|登船]]、[[reference/components/amphibiouscreature#岸边跳跃由移动与状态图协作|两栖跳跃]]。[接线](../../../raw/current/scripts/prefabs/warglet.lua#L245-L247)、[入水和出水](../../../raw/current/scripts/prefabs/warglet.lua#L275-L307)、[速度常量](../../../raw/current/scripts/tuning.lua#L1500-L1505) |
| 组件 `health`、`combat`、`sanityaura`、`inspectable` | 主模拟默认生命 `600`，基础普伤 `40`，攻击周期 `2` 秒，基础理智光环 `-SANITYAURA_MED`，挂载检查能力。`combat` 每 `3` 秒重找目标，另设保留函数，监听受击、命中和新战斗目标。 | [[reference/components/health#关键接口|生命]]、[[reference/components/combat#关键接口|战斗]]、[[reference/components/sanityaura#关键接口|光环]]、[[reference/components/inspectable#关键接口|检查]]。[配置](../../../raw/current/scripts/prefabs/warglet.lua#L315-L331)、[事件接线](../../../raw/current/scripts/prefabs/warglet.lua#L357-L361)、[猎犬数值](../../../raw/current/scripts/tuning.lua#L1500-L1513)、[青年座狼生命](../../../raw/current/scripts/tuning.lua#L3035-L3037) |
| 组件 `follower`、`leader`、`entitytracker` | 主模拟同时可归属领袖与接收召唤物。开始跟随非玩家领袖时，若未取到已追踪的领袖便记录它。解除跟随后，双方仍活着且能取到原记录时安排 `0.2` 秒后的恢复任务。开始新跟随可取消该任务，执行时再取记录并确认原领袖存活。 | [[reference/components/follower#生命周期与实际跟随|跟随]]、[[reference/components/leader#关系解除与恢复|领袖登记]]、[[reference/components/entitytracker#关键接口|实体记录]]。[装配](../../../raw/current/scripts/prefabs/warglet.lua#L309-L313)、[开始／结束跟随](../../../raw/current/scripts/prefabs/warglet.lua#L171-L205)、[订阅](../../../raw/current/scripts/prefabs/warglet.lua#L357-L361)、[跟随事件发出](../../../raw/current/scripts/components/leader.lua#L170-L198) |
| 组件 `sleeper`、`eater` | 主模拟睡眠抗性 `3`，测试间隔用 `GetRandomWithVariance(6, 2)`。自主入睡门禁含 `pet_hound`、非白天、无目标、未燃烧与家附近条件，已有领袖时离得远可触发唤醒，新战斗目标也会唤醒。`eater` 接受 `MEAT` 和 `HORRIBLE` 并设强胃。 | [[reference/components/sleeper#生命周期|睡醒]]、[[reference/components/eater#关键接口|食性]]。[测试和唤醒](../../../raw/current/scripts/prefabs/warglet.lua#L44-L68)、[配置与订阅](../../../raw/current/scripts/prefabs/warglet.lua#L333-L341)、[食性](../../../raw/current/scripts/prefabs/warglet.lua#L235)、[新目标订阅](../../../raw/current/scripts/prefabs/warglet.lua#L357) |
| 组件 `lootdropper` | 主模拟接共享 `warglet` 概率表。`SGhound` 死亡时请求结算，留尸情形将生成的掉落表缓存给尸体。 | [[reference/components/lootdropper#关键接口|掉落组件]]。[配置](../../../raw/current/scripts/prefabs/warglet.lua#L328-L329)、[表](../../../raw/current/scripts/prefabs/warglet.lua#L33-L42)、[死亡入口](../../../raw/current/scripts/stategraphs/SGhound.lua#L685-L709)、[留尸时暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200) |
| 组件 `hauntable`、`freezable`、`burnable`、`propagator` | 主模拟经 helper 挂载。作祟可唤醒并置恐慌标记。冰冻抗性 `2`，燃烧时长配置 `8` 秒，冰火 FX 绑定 `hound_body`。小型热传播组件由燃烧 helper 间接安装，随后设 `acceptsheat = false`。 | [[reference/components/hauntable#按效果选工厂|作祟]]、[[reference/components/freezable#状态机受击与清理|冻结]]、[[reference/components/burnable#生命周期|燃烧]]、[[reference/components/propagator#关键接口|热传播]]。[工厂调用](../../../raw/current/scripts/prefabs/warglet.lua#L349-L364)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1237-L1253)、[冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L352-L358)、[燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L264-L275)、[热传播 helper](../../../raw/current/scripts/standardcomponents.lua#L202-L214) |
| 组件及同步 `spawnfader` | 两端均在 pristine 前挂载。世界放怪成功后调用 `FadeIn`，客户端监听 `fadedirty` 读取淡入进度和方向。 | [[reference/components/spawnfader#关键接口|淡入组件]]。[两端挂载](../../../raw/current/scripts/prefabs/warglet.lua#L260-L270)、[放怪后淡入](../../../raw/current/scripts/components/hounded.lua#L446-L455)、[网络字段与监听](../../../raw/current/scripts/components/spawnfader.lua#L1-L27)、[变化入口](../../../raw/current/scripts/components/spawnfader.lua#L36-L51) |
| Replica `combat`、`follower`、`health` | 主模拟添加对应组件时，经通用注册表创建 Replica 并加同步标签，客户端按标签构建对应代理，可分别读取战斗目标、领袖，以及 `isdead` 标签表示的死亡状态。 | [工厂](../../../raw/current/scripts/prefabs/warglet.lua#L311-L326)、[组件装配](../../../raw/current/scripts/entityscript.lua#L632-L653)、[Replica 注册及实例化](../../../raw/current/scripts/entityreplica.lua#L5-L59)、[客户端构建](../../../raw/current/scripts/entityreplica.lua#L74-L85)、[当前战斗目标](../../../raw/current/scripts/components/combat_replica.lua#L48-L54)、[领袖](../../../raw/current/scripts/components/follower_replica.lua#L4-L18)、[死亡标签](../../../raw/current/scripts/components/health_replica.lua#L130-L140) |

### 生成物、资源与外部入口

| 对象 | 使用方式与生效条件 | Wiki／源码入口及证据 |
|---|---|---|
| 世界组件 `hounded` | 地表默认袭击把它列为升级生物。每次选中升级时先扣 `5` 个普通名额，再尝试向目标释放。释放失败照常扣除，后续有足够剩余名额时再次判定。它自己嚎叫时走同组件的公共 `SummonSpawn(pt)`，当前世界的普通／季节预制物配置决定产物。地表默认选 [[reference/prefabs/hound|猎犬、寒冰猎犬或火焰猎犬]]，洞穴用 `SetSpawnData` 将这部分换成 `worm`。 | [[reference/components/hounded#一次袭击的生命周期|猎犬波次]]、[[reference/mechanisms/ai/wargbrain#召唤请求与执行|召唤链]]。[配置](../../../raw/current/scripts/components/hounded.lua#L44-L93)、[波次扣除与释放](../../../raw/current/scripts/components/hounded.lua#L942-L971)、[释放门禁](../../../raw/current/scripts/components/hounded.lua#L460-L470)、[公共召唤](../../../raw/current/scripts/components/hounded.lua#L830-L833)、[生成选择](../../../raw/current/scripts/components/hounded.lua#L408-L435)、[洞穴造物表](../../../raw/current/scripts/prefabs/cave.lua#L240-L245)、[洞穴接线](../../../raw/current/scripts/prefabs/cave.lua#L553-L555) |
| 关联 Prefab `monstermeat`、`houndstooth` | 常规死亡掉落表给怪物肉 `3` 份、猎犬牙齿 `1` 份，另各一条基础概率 `0.50`、`0.33`。非必出条目各自抽取，概率可经幸运修正。 | [[reference/prefabs/monstermeat|怪物肉]]、[[reference/prefabs/houndstooth#掉落来源|猎犬牙齿]]。[表](../../../raw/current/scripts/prefabs/warglet.lua#L33-L42)、[概率与抽取](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[共享表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) |
| 关联 Prefab `houndcorpse` | 符合留尸条件时，公共替换从内部图名 `hound` 拼出 `houndcorpse`，复制外观、掉落和禁止月亮变异标记。 | [[reference/stategraphs/SGhound#死亡留尸与特殊恢复|留尸状态]]。[生命归零测试](../../../raw/current/scripts/components/health.lua#L584-L592)、[替换](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2550)、[图名](../../../raw/current/scripts/stategraphs/SGhound.lua#L1121-L1123)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L328-L345)、[复制条件与数据](../../../raw/current/scripts/componentutil.lua#L1546-L1587) |
| 关联 Prefab `splash_green` | `SGhound` 两栖起跳和落地时间线在对应帧检查 `swimming` 后生成。 | [[reference/prefabs/splash_green|入水飞溅特效]]。[依赖声明](../../../raw/current/scripts/prefabs/warglet.lua#L10-L16)、[消费](../../../raw/current/scripts/stategraphs/SGhound.lua#L1009-L1037) |
| 关联 Prefab `houndwhistle` | 幸运哨子按 `hound` 听众分支处理。本体装有 `follower`，会参与施放者的 `hound` 跟随名额计数。玩家领袖使忠诚上限为 `40 × 1.5 = 60` 秒，实际新增忠诚时间由哨子与组件另算。 | [[reference/prefabs/horns-and-whistles#跟随者上限与忠诚时间|哨子招募]]。[实体标签](../../../raw/current/scripts/prefabs/warglet.lua#L252-L258)、[哨子门禁与时长参数](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L35)、[宿主上限](../../../raw/current/scripts/prefabs/warglet.lua#L171-L186)、[基础秒数](../../../raw/current/scripts/tuning.lua#L1942)、[忠诚时间限幅](../../../raw/current/scripts/components/follower.lua#L365-L388) |
| 资源 `hound`、`hound_water`、`hound_warglet` | 陆地 bank 为 `hound`，水上为 `hound_water`，build 为 `hound_warglet`。声明猎犬地面／水面动画、青年座狼 build 和猎犬声音包。 | [资源声明](../../../raw/current/scripts/prefabs/warglet.lua#L1-L8)、[声音表](../../../raw/current/scripts/prefabs/warglet.lua#L20-L31)、[共用动画](../../../raw/current/scripts/prefabs/warglet.lua#L260-L264)、[两栖 bank 配置](../../../raw/current/scripts/prefabs/warglet.lua#L288-L305)、[bank 切换](../../../raw/current/scripts/components/amphibiouscreature.lua#L83-L105) |

## 常见陷阱与限制

### 嚎叫上限是可消耗字段

`base_hound_num` 初始 `1`，`max_hound_spawns` 初始 `3`，并打开 `spawn_fewer_hounds`。30 单位内带 `player` 且无 `playerghost` 的实体按 `clamp(1 + 3 × 玩家年龄天数 / 100, 1, 4)` 算每人加成，再折半向上取整。设加总后的基础数为 `B`，当前 `leader:CountFollowers()` 为 `F`，先取 `min(F + B/2, B)`，再做 `log(x)/0.4 + 1` 并取最近的整数。随后以现有 `max_hound_spawns` 限幅，最后减 `F`，才得到宿主当前提供的名额。Brain 要求这个结果严格大于零才请求嚎叫，执行帧会重算。[宿主算法](../../../raw/current/scripts/prefabs/warglet.lua#L207-L233)、[字段初始化](../../../raw/current/scripts/prefabs/warglet.lua#L343-L347)、[默认值和半径](../../../raw/current/scripts/tuning.lua#L3029-L3037)、[取整](../../../raw/current/scripts/mathutil.lua#L35-L43)、[跟随者计数](../../../raw/current/scripts/components/leader.lua#L65-L85)、[请求门禁](../../../raw/current/scripts/brains/wargbrain.lua#L18-L22)

每次 AI 请求发出后，进入带召唤参数的 `howl`、到第 10 帧且世界组件存在时，SG 才重算并扣除执行名额。扣除发生在逐只尝试找落点之前，找不到落点时仍有这次字段写入。若执行时算出负值，`SGhound` 的上限处理没有零下限，减去负数会抬高字段，生成循环此时不执行。普通读档从工厂的初始值开始，`OnSave` 虽写出上限，`OnPreLoad` 只在 `data.reanimated` 为真时读回。[入态与执行帧](../../../raw/current/scripts/stategraphs/SGhound.lua#L636-L660)、[重算、扣除和生成](../../../raw/current/scripts/stategraphs/SGhound.lua#L127-L143)、[落点门禁](../../../raw/current/scripts/components/hounded.lua#L427-L458)、[存档回调](../../../raw/current/scripts/prefabs/warglet.lua#L161-L169)、[字段及回调接线](../../../raw/current/scripts/prefabs/warglet.lua#L343-L355)

已进入召唤 `howl` 时，若 `heardwhistle` 在第 `10` 帧前被该状态处理，处理器只改 `count`，保留 `spawnhounds`。青年座狼到执行帧仍尝试召唤，正常播完后直接回 `idle`。活体在 `chomp_loop` 收到 AI 的 `dohowl` 时，`caninterrupt` 允许它在 `busy` 中立即进入召唤嚎叫。从先前忙碌状态延后的请求也可由 `chomp_pst` 的第 `8` 帧消费。[状态内口哨处理](../../../raw/current/scripts/stategraphs/SGhound.lua#L640-L681)、[啃尸标签](../../../raw/current/scripts/stategraphs/SGhound.lua#L494-L498)、[请求接收](../../../raw/current/scripts/stategraphs/SGhound.lua#L49-L58)、[啃尸收尾](../../../raw/current/scripts/stategraphs/SGhound.lua#L543-L550)

### 战斗目标、领袖归属和移动各有入口

自动重找排除墙、猎犬丘和带 `hound`／`houndfriend` 的实体，也避开当前领袖自身。默认无领袖时搜索距离是 `20`，带 `pet_hound` 或有领袖时用 `10`，并应用领袖距离门禁。受击时另直接尝试把攻击者设为目标，受击与命中都会分享目标，传入的基础搜寻范围为 `30`，单次上限为 `5` 个成功接受建议的接收者。接收方须带 `hound` 或 `houndfriend`，还要通过组件和宿主的阵营／领袖等判断。领袖关系也参与保留目标的距离判断。要改变实际贴身随行，须同时查 [[reference/components/follower#生命周期与实际跟随|follower 的牵引机制]] 与 [[reference/mechanisms/ai/wargbrain#决策顺序|本体的 Brain 决策]]。[自动重找与保留](../../../raw/current/scripts/prefabs/warglet.lua#L70-L109)、[范围配置](../../../raw/current/scripts/tuning.lua#L1503-L1513)、[受击、命中与分享](../../../raw/current/scripts/prefabs/warglet.lua#L44-L47)、[战斗监听回调](../../../raw/current/scripts/prefabs/warglet.lua#L111-L128)、[分享门禁与计数](../../../raw/current/scripts/components/combat.lua#L187-L218)、[设领袖与牵引](../../../raw/current/scripts/components/follower.lua#L293-L349)

`stopday` 和实体休眠可触发归家入口，`DoReturn` 以已有 `homeseeker` 及有效 home 为前提。青年座狼的原版 `fncommon` 未添加 `homeseeker`，所以这两个回调的归家动作还需要外部接线提供 home。`sleeper:IsAsleep()` 所表示的生物睡眠与实体休眠分别有各自调用点。[归家入口](../../../raw/current/scripts/prefabs/warglet.lua#L130-L159)、[睡眠测试](../../../raw/current/scripts/prefabs/warglet.lua#L52-L68)、[工厂组件与订阅](../../../raw/current/scripts/prefabs/warglet.lua#L275-L364)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码核对，覆盖 `warglet` 注册、简中名称、构造、召唤计数与执行、口哨、两栖配置和死亡掉落路径。
- 未展开地表袭击调度的完整生命周期、游戏资源包内容及模组添加的家或领袖分支。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
