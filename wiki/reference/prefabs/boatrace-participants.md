---
title: "龙舟竞赛参与者（查理的选手与小龙蝇观赛者）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "影船生成查理的选手跟随信标换航向，醒着走划船、修补与投掷动作，休眠时用单独任务修漏或划船。小龙蝇观赛者按开赛信标生成，对到点和漏水做表情，信标移除后飞离。"
aliases: ["boatrace_primemate", "boatrace_spectator_dragonling", "查理的选手", "小龙蝇观赛者", "竞渡猴", "龙舟影船船长", "竞渡观众"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boatrace_primemate.lua", "prefabs/boatrace_spectator_dragonling.lua", "prefabs/boatrace_start.lua", "prefabs/boatrace_checkpoint.lua", "prefabs/boatrace_checkpoint_indicator.lua", "prefabs/yotd_boats.lua", "brains/boatrace_primematebrain.lua", "brains/boatrace_spectator_dragonlingbrain.lua", "stategraphs/SGprimemate.lua", "stategraphs/SGboatrace_spectator_dragonling.lua", "components/boatracecrew.lua", "components/crewmember.lua", "components/boatleak.lua", "components/entitytracker.lua", "components/walkableplatform.lua", "actions.lua", "behaviours/follow.lua", "entityscript.lua", "standardcomponents.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙舟竞赛参与者（查理的选手与小龙蝇观赛者）

## 快速判断

- **职责与适用**　查理的选手是龙蝇影船的 AI 船长，按船载信标更新船队目标；小龙蝇观赛者在正式开赛时按信标分配，跟随该信标并对到点及漏水做表情。[船长交接](../../../raw/current/scripts/prefabs/yotd_boats.lua#L560-L575) [观赛者生成](../../../raw/current/scripts/prefabs/boatrace_start.lua#L442-L458) [观赛反应](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L11-L44)
- **优先使用**　从[[reference/prefabs/boatrace-common#组织比赛计分与奖品|起点塔的比赛阶段]]查影船补位与开赛，从[[reference/prefabs/boatrace-common#船载检查点指示器|船载检查点指示器]]查信标如何选择目标。选手生成与投掷浮标的落点和退场逻辑见 [[reference/prefabs/boatrace-seastacks#竞渡猴投掷与退场]]。[补位与交接](../../../raw/current/scripts/prefabs/boatrace_start.lua#L398-L458)
- **重要副作用**　选手离屏休眠仍可在所属影船上修漏或划行；正常赛毕时，影船的延时清场移除仍在其平台上、同时带 `monkey` 与 `racer` 标签的实体。观赛者以绑定信标的移除事件开始飞离。[离屏任务](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L117-L155) [影船清场](../../../raw/current/scripts/prefabs/boatrace_start.lua#L332-L347) [飞离入口](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L124-L132)
- **修改边界**　两者是临时联网生物，主模拟安装 Brain 与状态图并设 `persists=false`。两者的比赛行为由各自宿主接线。[选手接线](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L245-L264) [观赛者接线](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L140-L154)

## 注册与构造

| 注册名与简中名称 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boatrace_primemate` · 查理的选手 | 分界前设置角色物理、猴子外观、竞赛标签及 `talker`。主模拟装竞渡选手 Brain 与共享的 `SGprimemate`，给 `sg.mem.noelectrocute` 置真 | `crewmember` 由影船生成船长时另装。主模拟库存有 10 格并关闭死亡掉落；初始化延迟 1 帧装备一件不入档的 `dragonheadhat`。[译名](../../../raw/current/scripts/languages/chinese_s.po#L342380-L342382) [帽子](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L56-L61) [构造](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L159-L258) [动态挂载](../../../raw/current/scripts/prefabs/yotd_boats.lua#L560-L566) [返回](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L264) |
| `boatrace_spectator_dragonling` · 小龙蝇观赛者 | 分界前装飞行物理、飞行标签和 `floater`，使用 `dragonling` bank 与 `dragonling_build`。主模拟装飞行运动、观赛 Brain 与 `SGboatrace_spectator_dragonling` | 接收 `new_boatrace_indicator` 才登记观赛对象并飞入。主模拟工厂安装运动、追踪、计时和检视组件。[译名](../../../raw/current/scripts/languages/chinese_s.po#L342405-L342407) [接管信标](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L34-L44) [构造](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L46-L121) [返回与接线](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L140-L154) |

## 查理的选手

1. **生成与入队**　比赛有至少一枚参赛信标且少于默认 3 枚时，起点塔尝试补一艘影船，找不到合法位置则重置。补位成功后，影船工厂安排 0.5 秒的船件任务，生成选手、装 `crewmember`、调用 `boatracecrew:AddMember(..., true)` 把选手登记为船长并绑定该船。划行的近目标门禁配置为 `BOATRACE_DEFAULT_PROXIMITY² - 1`，默认平方距离 35。[补位](../../../raw/current/scripts/prefabs/boatrace_start.lua#L398-L440) [调值](../../../raw/current/scripts/tuning.lua#L8183-L8188) [影船工厂](../../../raw/current/scripts/prefabs/yotd_boats.lua#L559-L611) [队伍绑定](../../../raw/current/scripts/components/boatracecrew.lua#L55-L83) [距离门禁](../../../raw/current/scripts/components/crewmember.lua#L33-L55)
2. **航向与庆祝**　每秒更新任务要求选手仍在所登记的船上。有已追踪的信标时沿用该实体，否则搜索带 `boatrace_proximitybeacon` 标签且在同一平台或以该船为父的信标。首获信标后登记追踪并监听 `checkpoint_found`，到点回调发 `cheer`，共享状态图在允许时进入 `cheer`。若信标当前目标存在且与队伍目标不同，选手沿目标至自身的方向分步抽样；遇到非海面采样点且可取到赛道集合时，从整张检查点表随机取一个键作为候选。随后 `SetTarget` 并发 `command`，共享状态图在允许时进入 `taunt`。两种切换均要求选手未死亡且状态图没有 `busy` 标签。换目标分支还会尝试生成荆棘浮标套装，详见共享章节。[水面抽样](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L32-L54) [信标与换目标](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L63-L115) [庆祝事件](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L206-L208) [每秒更新](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L245-L251) [赛道表的键](../../../raw/current/scripts/prefabs/boatrace_start.lua#L349-L396) [取键顺序](../../../raw/current/scripts/util.lua#L281-L297) [共享 SG](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L33-L55) [[reference/prefabs/boatrace-seastacks#竞渡猴投掷与退场]]
3. **醒着时的决策**　`cheering` 状态阻挡 Brain 后续动作。优先级按浮标投掷或拾取、补漏、灭火、划船、跟随当前船、游荡排列。补漏分支在相应计时器未运行时先补库存，找已生成完且正在漏水的漏点发 `REPAIR_LEAK`；缺补漏物时会尝试补 3 个 `treegrowthsolution`。灭火分支缺可投掷的灭火物时尝试补 3 个 `waterballoon`，在队伍船半径内选处于燃烧或阴燃、`fxlevel` 最高的候选发 `TOSS`。划行要过 `Shouldrow()`，共享状态图在划船动画第 8 帧执行缓冲动作。成功回调才设划船冷却，`ROW` 最终把载有 `crewmember` 的角色交给组件施力。[优先级](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L234-L252) [修漏](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L58-L104) [灭火](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L107-L154) [划船门禁](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L157-L205) [动画与执行](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L119-L148) [ROW 消费](../../../raw/current/scripts/actions.lua#L1357-L1380)
4. **休眠与清场**　进入休眠安排任务，首延时 5 帧、之后每 18 帧一次；唤醒取消。每次先确认仍在原船，再找有漏水的船上实体，以新生 `treegrowthsolution` 直接调用 `boatleak:Repair` 并结束本轮；这一尝试保留 `Repair` 本身的漏水标签门禁。没有找到漏点且队伍有目标时直接 `crewmember:Row()`。比赛重置给影船信标发 `boatrace_finish`。影船监听器收到的首参是发事件的信标，而 `data.winner` 是第一名信标的父船或 `nil`，因此即使影船夺冠，`b == data.winner` 的赛终庆祝分支也不会触发。该比较之后仍用 `3 + 3 * math.random()` 秒排程清场。选手到点时的 `cheer` 由上文的 `checkpoint_found` 单独触发。清场按当前平台实体及 `monkey`、`racer` 双标签移除选手，再移除船并推波。[休眠与唤醒](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L117-L155) [修补门禁](../../../raw/current/scripts/components/boatleak.lua#L62-L93) [赛终事件](../../../raw/current/scripts/prefabs/boatrace_start.lua#L140-L151) [监听注册](../../../raw/current/scripts/entityscript.lua#L1214-L1228) [回调实参](../../../raw/current/scripts/entityscript.lua#L1312-L1326) [延迟清场](../../../raw/current/scripts/prefabs/boatrace_start.lua#L409-L425) [实际移除](../../../raw/current/scripts/prefabs/boatrace_start.lua#L332-L347)

## 小龙蝇观赛者

1. **与信标绑定**　成功开赛时起点塔向每枚信标发开赛事件，然后生成一只观赛者，初始位置由塔坐标加上塔指向信标的水平归一化向量决定，高度为 15。`new_boatrace_indicator` 交付信标后，观赛者登记 `entitytracker`、监听信标事件并进入 `fly_in`。落到高度小于 1 或实体睡眠时，状态图把它落到地面并进入 `idle`。[开赛位置与事件](../../../raw/current/scripts/prefabs/boatrace_start.lua#L442-L458) [接管](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L34-L44) [飞入状态](../../../raw/current/scripts/stategraphs/SGboatrace_spectator_dragonling.lua#L124-L152)
2. **跟随与反应**　Brain 在 `flight` 状态阻挡跟随，恢复后先跟随信标，随后可朝向信标。`Follow` 的最小／目标／最大距离参数默认是 1.5／3.5／3.5。收到 `checkpoint_found` 且 `indicator_found` 计时器空闲时，开 1 秒计时并进入 `emote_checkpoint`。另外每 0.33 秒检查信标所挂船的平台实体，遇到未隐藏到 `INLIMBO`、未记录且 `boatleak.has_leaks` 为真的实体就记录该实体并进 `emote_collision`，每轮最多处理一个。碰撞表情由漏水扫描触发。[Brain](../../../raw/current/scripts/brains/boatrace_spectator_dragonlingbrain.lua#L8-L28) [参数次序](../../../raw/current/scripts/behaviours/follow.lua#L1-L24) [调值](../../../raw/current/scripts/tuning.lua#L8193-L8194) [漏水扫描](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L11-L44) [到点计时](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L133-L138) [两个表情状态](../../../raw/current/scripts/stategraphs/SGboatrace_spectator_dragonling.lua#L23-L70)
3. **飞离**　信标 `onremove` 触发解绑到点回调并进入 `fly_away_pre`。前置动画结束才进 `fly_away`，该状态用固定速度向量飞离，3.5 秒超时或退出状态时移除。平台与信标的父子关系由信标负责，观赛者以事件订阅和追踪器维持关联。[移除监听与退场接线](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L34-L43) [状态入口](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L124-L132) [飞离状态](../../../raw/current/scripts/stategraphs/SGboatrace_spectator_dragonling.lua#L72-L122) [[reference/prefabs/boatrace-common#船载检查点指示器]]

## 关联机制导航

| 类型／对象 | 安装与使用 | Wiki／源码入口及证据 |
|---|---|---|
| 两者的 `entitytracker`、`inspectable`、`knownlocations`、`timer`、`locomotor` | 主模拟安装。跟踪信标、允许检视、提供位置记忆、计时和移动。选手的行走速度为 `0.5 * MONKEY_MOVE_SPEED`，观赛者用 `CRITTER_WALK_SPEED` 并允许海面寻路 | [[reference/components/entitytracker#关键接口]]；[追踪及移除清引用](../../../raw/current/scripts/components/entitytracker.lua#L20-L25)、[选手组件](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L210-L235)、[观赛者组件](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L104-L121)、[海面选项](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L46-L47) |
| 选手的 `talker`、`drownable`、`inventory` 与 `crewmember` | 端分界前添加 `talker` 并调用 `MakeChatter()`，此处没有设置播放说话音效的 `ontalk` 回调，其余在主模拟装配。库存服务于浮标、修理物、帽和桨；船长组件由影船动态装入 | [[reference/components/crewmember#龙舟-ai另一管理器与独立调度]]、[[reference/components/boatracecrew#关键接口]]；[装配](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L194-L225)、[船长组件挂接](../../../raw/current/scripts/prefabs/yotd_boats.lua#L559-L566) |
| 选手的 `burnable`、`propagator`、`freezable`、`hauntable`；观赛者的 `floater` | 选手的燃烧、传播、冰冻和作祟由主模拟 helper 组装；观赛者的漂浮 helper 在端分界前安装 | [选手调用](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L237-L242)、[燃烧与传播](../../../raw/current/scripts/standardcomponents.lua#L264-L274)、[冰冻](../../../raw/current/scripts/standardcomponents.lua#L352-L358)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1237-L1253)、[观赛者调用](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L64-L98)、[漂浮 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1581) |
| Brain 与 SG | 选手的私有 Brain 配共享 `SGprimemate`；观赛者的私有 Brain 与 SG 配套，接管飞入、表情和离开 | [[reference/stategraphs/SGprimemate#近战补漏与划船]]；[选手装配](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L245-L251)、[选手 Brain，Wiki 待建](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L234-L255)、[观赛者装配](../../../raw/current/scripts/prefabs/boatrace_spectator_dragonling.lua#L140-L148)、[观赛者 Brain，Wiki 待建](../../../raw/current/scripts/brains/boatrace_spectator_dragonlingbrain.lua#L8-L29)、[观赛者 SG，Wiki 待建](../../../raw/current/scripts/stategraphs/SGboatrace_spectator_dragonling.lua#L124-L158) |
| 关联 Prefab 与事件 | 影船生成选手；信标把检查点事件传给选手和观赛者；选手生成龙头帽、补漏物、灭火物及荆棘浮标套装，共享划船状态按需装备 `oar_monkey` | [[reference/prefabs/yotd-boats#与船体本体的机制差异]]、[[reference/prefabs/boatrace-common#船载检查点指示器]]、[[reference/prefabs/boatrace-seastacks#竞渡猴投掷与退场]]；[报到事件](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L98-L113)、[桨的生成](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L119-L137) |

## 常见陷阱与限制

- **休眠划行的入口单独核对。** 醒着时行为树先检查 `Shouldrow()`，再由缓冲动作交给 `crewmember:Row()`；休眠分支在未发现漏点且有队伍目标时直接调 `Row()`。`Row()` 自身仍要求船、队伍和船物理组件。[醒时门禁](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L158-L170) [休眠门禁](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L117-L142) [组件门禁](../../../raw/current/scripts/components/crewmember.lua#L93-L105)
- **修漏冷却也受共享状态图驱动。** 修漏、拾取和投掷共走 `action`，状态入场时若 `patch_boat_cooldown` 尚无计时便设 3 秒。因此其他动作也可能推迟下一次醒时修漏的候选。实际修漏还要经过动作与漏点的门禁。[动作映射](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L3-L16) [共用计时](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L92-L115) [执行](../../../raw/current/scripts/actions.lua#L4924-L4928)
- **清场扫描以当时的平台实体为准。** 正常比赛结束的清场直接扫描影船上的 `monkey`、`racer` 实体。船被另行移除时，`crewmember` 监听船移除清自身船引用，平台则向其仍登记的实体发 `onsink`；选手的共享状态图在 `drownable:ShouldDrown()` 通过时才走下沉移除。[清场过滤](../../../raw/current/scripts/prefabs/boatrace_start.lua#L332-L347) [船引用清理](../../../raw/current/scripts/components/crewmember.lua#L21) [绑定监听](../../../raw/current/scripts/components/crewmember.lua#L58-L68) [下沉事件](../../../raw/current/scripts/components/walkableplatform.lua#L24-L40) [共享下沉](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L39-L49)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。查理的选手在公共构造保留 MakeChatter，移除了原有的说话音效回调。仅静态核对，未实机测试。
- 源码审阅（Steam buildid 26474873）。核验两项注册与简中实显名、工厂、生成与清退、选手队伍与醒睡双路径、观赛者行为树和状态图的消费链。
- 未覆盖离开影船后的全部脱离情形、音画资源内容及多人同步表现。游戏运行未执行。

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]
