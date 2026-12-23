---
title: 恐怖之眼与双子魔眼
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查恐怖之眼与双子的召回、变身、跨天重置与掉落，以及啃咬落点和三种地陷共用的塌陷、修复机制。
aliases: [eyeofterror, twinofterror1, twinofterror2, twinmanager, eyeofterror_sinkhole, 恐怖之眼, 双子魔眼, 激光眼, 魔焰眼, 双子召唤, 双子变身阈值, 双子跨天重置, 恐怖盾牌掉落, 恐怖之眼啃咬地陷]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/eyeofterror.lua, prefablist.lua, prefabs/terrarium.lua, stategraphs/SGeyeofterror.lua, brains/eyeofterrorbrain.lua, components/entitytracker.lua, components/combat.lua, components/combat_replica.lua, components/health.lua, components/lootdropper.lua, prefabs/eyeofterror_sinkhole.lua, components/unevenground.lua, components/carefulwalker.lua, components/timer.lua, componentutil.lua, standardcomponents.lua, entityreplica.lua, entityscript.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 恐怖之眼与双子魔眼

## 快速判断

- 三个首领各有生命、选敌、随从名册和战利品表，共用状态图与行为树。`twinmanager` 是双子战的协调实体，追踪两只眼睛、转发盒子的命令、汇总生命和结算战斗。[共享工厂](../../../raw/current/scripts/prefabs/eyeofterror.lua#L349-L456) · [协调器](../../../raw/current/scripts/prefabs/eyeofterror.lua#L947-L987)
- 查进场、返场、夜尽退场与额外掉落，从下方流程入手。盒子激活、公告、交易和计时见 [[reference/prefabs/terrarium#激活到召唤的门禁链|盒中泰拉]]。[召唤分支](../../../raw/current/scripts/prefabs/terrarium.lua#L327-L370)
- 单眼低于自身 65% 时请求变身。双子由协调器以两只**配置最大生命之和**为基准，实际合计生命严格低于 65% 时向仍在追踪的两只分发请求。缺席计 0。[单眼](../../../raw/current/scripts/prefabs/eyeofterror.lua#L476-L479) · [双子](../../../raw/current/scripts/prefabs/eyeofterror.lua#L756-L772) · [阈值](../../../raw/current/scripts/tuning.lua#L6393-L6397)
- 战斗、退场和战利品在主模拟结算。招式帧与状态门禁见 [[reference/stategraphs/SGeyeofterror|共享状态图]]，动作选择见 [[reference/mechanisms/ai/eyeofterrorbrain|共享行为树]]，落蛋后怎样孵化见 [[reference/prefabs/eyeofterror_mini|可疑窥视者]]。[端界与装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L336-L359) · [接线](../../../raw/current/scripts/prefabs/eyeofterror.lua#L443-L454)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `eyeofterror`（恐怖之眼） | `eyefn → common_fn` 装配首领。双端预置飞行物理、动画、漂浮、标签及音乐事件。主模拟接入战斗与状态图／脑，再监听自身的 `healthdelta`、`set_spawn_target` 和休眠退场 | 生命 5,000，通用伤害 125、啃咬伤害 100 为配置基值。返回时可恢复眼形。[工厂](../../../raw/current/scripts/prefabs/eyeofterror.lua#L476-L541) · [数值](../../../raw/current/scripts/tuning.lua#L6393-L6405) · [注册](../../../raw/current/scripts/prefabs/eyeofterror.lua#L984) |
| `twinofterror1`（激光眼） | `twin1fn → common_fn`，双端加机械、无魂、电伤免疫和暗影阵营标签。主模拟将睡眠抗性设为基础值的两倍并设 `sg.mem.noelectrocute`／`nocorpse` | 生命 10,000，通用和啃咬伤害配置均为 250。嘴形吐蛋抽样上限 4，阶段血量与返场由协调器监听和调度。[工厂](../../../raw/current/scripts/prefabs/eyeofterror.lua#L566-L611) · [数值](../../../raw/current/scripts/tuning.lua#L6429-L6443) · [注册](../../../raw/current/scripts/prefabs/eyeofterror.lua#L985) |
| `twinofterror2`（魔焰眼） | `twin2fn → common_fn`，标签、睡眠抗性和 SG 标志同激光眼，另设 `_nospeech` | 生命与伤害基值同激光眼，冲撞用不同速度、时限和冷却。嘴形吐蛋抽样上限 2。返场时若已追踪不到激光眼则恢复台词。[工厂](../../../raw/current/scripts/prefabs/eyeofterror.lua#L636-L684) · [数值](../../../raw/current/scripts/tuning.lua#L6446-L6460) · [返场](../../../raw/current/scripts/prefabs/eyeofterror.lua#L826-L847) · [注册](../../../raw/current/scripts/prefabs/eyeofterror.lua#L986) |
| `twinmanager`（双子战协调器） | `twinmanagerfn` 只构造联网的 Transform 外壳，主模拟挂 `entitytracker`、事件和世界周期监听，并保存重置计数 | 由红盒生成，自己没有血量、SG 或 Brain。`IsDying` 至少要求还能追踪到一只，且所有仍在追踪的眼睛都已死亡。[工厂](../../../raw/current/scripts/prefabs/eyeofterror.lua#L947-L987) · [判据](../../../raw/current/scripts/prefabs/eyeofterror.lua#L875-L882) |

入口文件在 `prefablist` 登记。`STRINGS.NAMES.EYEOFTERROR`、`TWINOFTERROR1`、`TWINOFTERROR2` 对应上表的简中名称，合称“双子魔眼”来自点名公告 `STRINGS.TWINS_TARGET`。`twinmanager` 在简中 `.po` 的精确 `STRINGS.NAMES.TWINMANAGER` 查询无匹配，此处用职责描述。[登记](../../../raw/current/scripts/prefablist.lua#L404) · [恐怖之眼](../../../raw/current/scripts/languages/chinese_s.po#L345260-L345262) · [双子个体](../../../raw/current/scripts/languages/chinese_s.po#L353935-L353942) · [现版合称](../../../raw/current/scripts/languages/chinese_s.po#L425575-L425577) · [26474873 合称](../../../raw/archive/build-26474873/scripts/languages/chinese_s.po#L421720-L421722)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `locomotor`、`stuckdetection` | 步速 4.5，寻路参数允许海面。冲撞前重置卡住检测，配置 1 秒判定阈值 | 三主体，先于 SG 装配。冲撞速度由 SG 另设物理马达 | [[reference/components/locomotor]]、[[reference/components/stuckdetection]]。[装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L349-L374) · [冲撞](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L244-L257) |
| 组件 `health`、`combat`、`explosiveresist` | 挂各自生命与攻击基值，玩家伤害比例参数为 0.5。每秒回调重新找目标，冲撞和啃咬由 SG 发起攻击。爆炸抗性组件采用工厂安装后的默认配置 | 三主体，主模拟 | [[reference/components/health]]、[[reference/components/combat]]、[[reference/components/explosiveresist]]。[装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L358-L377) · [伤害参数](../../../raw/current/scripts/tuning.lua#L6393-L6405) |
| 组件 `knownlocations`、`grouptargeter`、`commander` | 保存 `spawnpoint`，围绕它刷新玩家和史诗生物候选。每只独自登记蛋与随从，追踪距离参数 40 | 三主体的名册各自维护。协调器只追踪双子的实体引用 | [[reference/components/knownlocations]]、[[reference/components/grouptargeter]]、[[reference/components/commander]]。[选敌](../../../raw/current/scripts/prefabs/eyeofterror.lua#L79-L170) · [装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L297-L298) · [挂载](../../../raw/current/scripts/prefabs/eyeofterror.lua#L402-L409) |
| 组件 `timer`、`lootdropper` | 工厂起三种初始出招计时，招式再次起计时见 SG。每只按自身变体挂共享掉落表 | 三主体，主模拟。双子额外清单走协调器的死亡监听 | [[reference/components/timer]]、[[reference/components/lootdropper]]。[初始计时与表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L385-L399) · [额外掉落](../../../raw/current/scripts/prefabs/eyeofterror.lua#L722-L730) |
| 组件 `sleeper`、`burnable`、`propagator`、`freezable` | `sleeper` 带抗性及睡醒测试。大体型燃烧 helper 加 `burnable`／`propagator`，巨型冻结 helper 加 `freezable` 并在宿主启用抗性递增。进入 limbo 时唤醒睡眠、灭火、解冻，再进待命态 | 三主体。双子在共同装配后加倍睡眠抗性 | [[reference/components/sleeper]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/freezable]]。[休眠组件](../../../raw/current/scripts/prefabs/eyeofterror.lua#L379-L383) · [宿主 helper](../../../raw/current/scripts/prefabs/eyeofterror.lua#L419-L424) · [烧与传火](../../../raw/current/scripts/standardcomponents.lua#L277-L287) · [冻](../../../raw/current/scripts/standardcomponents.lua#L370-L376) · [退场清理](../../../raw/current/scripts/prefabs/eyeofterror.lua#L217-L228) |
| 组件 `floater`、`inspectable`、`sanityaura`、`epicscare` | `large` 漂浮在公共段配置。检查组件、负理智光环和 SG 使用的恐吓组件由主模拟安装 | 三主体。恐吓会另通知在册随从 | [[reference/components/floater]]、[[reference/components/inspectable]]、[[reference/components/sanityaura]]、[[reference/components/epicscare]]。[漂浮调用](../../../raw/current/scripts/prefabs/eyeofterror.lua#L313-L322) · [漂浮组件](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) · [检查与光环](../../../raw/current/scripts/prefabs/eyeofterror.lua#L389-L417) · [恐吓](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L161-L164) |
| 组件 `entitytracker` | 用 `twin1`、`twin2` 追踪，存 GUID，读档恢复后重接两边的事件 | 仅协调器，主模拟。双子各自可进出场或被注销 | [[reference/components/entitytracker]]。[初次登记](../../../raw/current/scripts/prefabs/eyeofterror.lua#L795-L811) · [读档](../../../raw/current/scripts/prefabs/eyeofterror.lua#L912-L945) · [引用保存恢复](../../../raw/current/scripts/components/entitytracker.lua#L39-L64) |
| SG／Brain | 三主体实际分别安装同一个 SG 与 Brain 模块，各自持有状态和行为树实例 | 主模拟。协调器处理盒子的同名事件后，调用实际主体的图和 combat | [[reference/stategraphs/SGeyeofterror]]、[[reference/mechanisms/ai/eyeofterrorbrain]]。[接线](../../../raw/current/scripts/prefabs/eyeofterror.lua#L443-L454) · [共享 Brain 模块](../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L103-L129) · [协调器](../../../raw/current/scripts/prefabs/eyeofterror.lua#L947-L979) |
| Replica／同步与资源 | `health`／`combat` 是通用 Replica 组件名。音乐另用 `eyeofterror._musicdirty` 和非专服的本地距离任务，向本地玩家发 `triggeredevent`。三主体共用 `eyeofterror` bank，选各自 build 和 `_soundpath` | `SetPristine` 前有音乐初始化。客户端分支监听音乐事件后早退。动画资源按声明和消费者核验 | [Replica 白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26) · [音乐](../../../raw/current/scripts/prefabs/eyeofterror.lua#L58-L76) · [实体端界](../../../raw/current/scripts/prefabs/eyeofterror.lua#L313-L347) · [资产](../../../raw/current/scripts/prefabs/eyeofterror.lua#L1-L15) |
| 关联 Prefab `terrarium`、`eyeofterror_mini_grounded`、`eyeofterror_mini_projectile` | 盒子生成首领或协调器。三个主体的共享 SG 都可直接落蛋或吐弹，形成仍由该主体登记的随从 | 主模拟。眼形／嘴形各有落蛋入口 | [[reference/prefabs/terrarium]]、[[reference/prefabs/eyeofterror_mini#落蛋孵化与换实体|恐怖之蛋与落蛋弹体]]。[召唤](../../../raw/current/scripts/prefabs/terrarium.lua#L327-L370) · [直接落蛋](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L514-L528) · [吐弹](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L603-L624) |
| 关联 Prefab `eyeofterror_arrive_fx`、`eyeofterror_sinkhole`、`boat_leak` | 首次入场在自己位置生成传送门。啃咬按落点生成地陷、水花或向船发漏水事件 | 主模拟。地陷和漏水取决于不同帧的落点检查 | [[reference/prefabs/eyeofterror_arrive_fx]]、[啃咬落点](#啃咬落点)。[入场](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L810-L821) |

## 地陷与修复

同一 `MakeSinkhole` 工厂注册三种有玩法效果的联网地陷，共用 `antlion_sinkhole` 动画资源。三者都带 `antlion_sinkhole_blocker`、`NOCLICK`，部署间距参数为视觉缩放的三倍。主模拟安装 `timer` 与 `unevenground`，接收自身的 `docollapse`。三者在简中 `.po` 的精确 `STRINGS.NAMES` 键均无条目。地陷尘爆见 [[reference/prefabs/sinkhole_spawn_fx#关联机制导航|地陷尘爆]]。[加载](../../../raw/current/scripts/prefablist.lua#L408) · [工厂](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L169-L227)

| 注册名 | 地陷半径／视觉缩放 | 塌陷对工作对象的处理 |
|---|---|---|
| `eyeofterror_sinkhole` | 2／0.6 | 挖矿目标先播采掘 FX，随后对符合条件的工作对象调用 `WorkedBy(inst, 1)`。[注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L225) · [半径](../../../raw/current/scripts/tuning.lua#L6407) |
| `daywalker_sinkhole` | 3／1 | 带 `toughworker`，对同一范围规则内的工作对象调用 `Destroy`。宿主见 [[reference/prefabs/daywalker#梦魇疯猪砸地|梦魇疯猪砸地]]。[注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L226) · [半径](../../../raw/current/scripts/tuning.lua#L6953) |
| `bearger_sinkhole` | 3／1 | 带 `toughworker`，同样调用 `Destroy`。宿主见 [[reference/prefabs/bearger#关联实体与资源|装甲熊獾后跳砸地]]。[注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L227) · [半径](../../../raw/current/scripts/tuning.lua#L7971) |

- 收到 `docollapse` 后，地陷播尘爆、音效和震屏，在半径加 1 内筛砍、挖、锤、采掘、`NPC_workable` 或可采对象，排除飞行、鬼魂、带 `locomotor` 或 `NOCLICK` 等标签者。先按工作动作及可工作性处理，仍有效的树桩再移除；未走工作分支时才采集可采且无 `intense` 标签的对象。半径内另筛带 `_inventoryitem`、无 `locomotor`／`INLIMBO` 的物件，执行抛前处理，再抛起允许弹跳且物理活动的物件。生物的战斗伤害由各宿主的 SG 另结算。[工作与采集](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L75-L138) · [抛物](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L140-L149)
- `unevenground` 创建时已启用。模拟醒着时可在塌陷前发出不平地面通知，模拟睡眠会停发。接收方在有效期内且处于地陷半径内时检查自身是否使用道路速度和小心行走减速设置。[通知与停启](../../../raw/current/scripts/components/unevenground.lua#L1-L64) · [接收方判定](../../../raw/current/scripts/components/carefulwalker.lua#L72-L119)
- 塌陷时启动 20 秒 `repair`。到时醒着才补尘爆，随后禁用 `unevenground`、取消持久化并淡蚀移除。存档由 `timer` 保存剩余时间；加载先恢复组件计时，Prefab `OnLoad` 有 `repair` 就启用不平地面，`OnLoadPostPass` 则移除仍可持久化却无 `repair` 的遗留实体。读档有计时的地陷直接续计时，塌陷工作和抛掷只在 `docollapse` 回调里执行。[启动](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L140-L165) · [修复](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L53-L62) · [计时存读](../../../raw/current/scripts/components/timer.lua#L122-L142) · [装载顺序](../../../raw/current/scripts/entityscript.lua#L1972-L2021) · [淡蚀](../../../raw/current/scripts/simutil.lua#L575-L597)

### 啃咬落点

变形后的首领脑在敌人进入啃咬距离时可请求 `chomp`，SG 还检查存活、冻结、战斗睡眠和忙碌状态。第 25 帧先结算范围攻击，然后检查**宿主当时的位置**。无平台且是可视地面才创建地陷并先播一轮尘爆；无平台且无可视地面则放水花。第 50 帧先找仍有效的地陷来发 `docollapse`，否则按当时位置再查平台，可在船上发 `spawnnewboatleak` 请求中型漏水。若退出状态时地陷仍有效而且没发过 `docollapse`，从退出回调启动仅 `FRAMES` 长的 `repair` 来清掉预生成地陷。[请求](../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L30-L43) · [状态门](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L51-L58) · [第 25 帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L866-L904) · [第 50 帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L905-L925) · [退出](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L939-L944)

## 召唤、退场与变身

1. `warning` 到期后，盒子从非空的 `AllPlayers` 原表随机选一人，用于公告点名和在其近旁布点。普通盒生成恐怖之眼并切 `arrive`，红盒生成 `twinmanager` 并推 `arrive`。协调器在以玩家方向为参照的两侧各寻半径 5 的偏移，无可行走偏移时回退到径向点，生成激光眼和魔焰眼。前者直接入场，后者先进延迟态。盒子安排进场或返场后才发 `set_spawn_target`。单眼直接调用 `combat:SetTarget`，协调器替在册双子分别调用。接受新的目标还要求目标有效、通过仇恨测试，并且玩家当时未处于 `hiding` 状态。[盒子](../../../raw/current/scripts/prefabs/terrarium.lua#L336-L370) · [双子落位](../../../raw/current/scripts/prefabs/eyeofterror.lua#L775-L812) · [单眼接收](../../../raw/current/scripts/prefabs/eyeofterror.lua#L482-L484) · [双子目标转发](../../../raw/current/scripts/prefabs/eyeofterror.lua#L884-L894) · [SetTarget](../../../raw/current/scripts/components/combat.lua#L471-L484) · [仇恨测试](../../../raw/current/scripts/components/combat.lua#L422-L438) · [目标有效性](../../../raw/current/scripts/components/combat_replica.lua#L292-L308)
2. 恐怖之眼自己在 `healthdelta` 检查新比例严格低于 65%。双子在任一被追踪成员的 `healthdelta` 按当前生命求和，阈值仍按两只初始配置之和乘 65%（默认 13,000）。协调器给每个仍被追踪的成员发请求，各自过状态门禁。直接生成一只双子会使用该变体的战斗参数，此生成方式缺少协调器安装的合计血量监听。[单眼监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L476-L479) · [单眼接线](../../../raw/current/scripts/prefabs/eyeofterror.lua#L530-L538) · [双子监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L756-L772) · [参数](../../../raw/current/scripts/tuning.lua#L6393-L6397) · [激光眼生命](../../../raw/current/scripts/tuning.lua#L6429) · [魔焰眼生命](../../../raw/current/scripts/tuning.lua#L6446) · [状态图门禁](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L77-L85)
3. 天亮时盒子先关闭召唤再发 `leave`。常规飞离完成发 `finished_leaving`，单眼由盒子收进 limbo，双子的每只由协调器先收进 limbo。协调器对在册双子分别调用 `t1:IsAsleep()`、`t2:IsAsleep()` 判断实体休眠，休眠的直接收进 limbo，其他仍收到 `leave`。单眼若处于实体休眠，接到 `leave` 就直接发 `finished_leaving`。进入 limbo 后的 `sleeper` 唤醒针对的是战斗睡眠组件。两个在册位置都已空或在 limbo 后才通知盒子收起协调器；这一轮天亮回收不会直接启动冷却。[天亮](../../../raw/current/scripts/prefabs/terrarium.lua#L317-L325) · [单眼休眠处理](../../../raw/current/scripts/prefabs/eyeofterror.lua#L490-L494) · [盒子回收](../../../raw/current/scripts/prefabs/terrarium.lua#L423-L433) · [双子回收](../../../raw/current/scripts/prefabs/eyeofterror.lua#L743-L754) · [协调器退场](../../../raw/current/scripts/prefabs/eyeofterror.lua#L850-L873) · [实体休眠检查](../../../raw/current/scripts/entityscript.lua#L1498-L1500) · [组件唤醒](../../../raw/current/scripts/prefabs/eyeofterror.lua#L217-L228)
4. 下次召唤若盒子的首领引用仍在 limbo，会召回现有实体。协调器只召回仍被追踪的双子。主体常规飞离时记录周期号，`flyback` 按相隔周期对有记录者尝试每周期回复最大生命的 5%，计算的回复幅度最多一整条生命。单眼回到严格高于 65% 时才在此路径清除嘴形。双方变身记忆和退场日可存档恢复。[召回](../../../raw/current/scripts/prefabs/terrarium.lua#L349-L356) · [在册返场](../../../raw/current/scripts/prefabs/eyeofterror.lua#L826-L847) · [生命与形态](../../../raw/current/scripts/prefabs/eyeofterror.lua#L213-L249) · [存读](../../../raw/current/scripts/prefabs/eyeofterror.lua#L263-L289) · [回血比例](../../../raw/current/scripts/tuning.lua#L6393-L6395)

## 死亡、清场与掉落

| 情况 | 主体的结算 | 协调器与盒子的结算 |
|---|---|---|
| 恐怖之眼死亡 | 基础表含 `chesspiece_eyeofterror_sketch`、眼面具、乳白物、怪物肉。在 `death` 第 36 帧且 `persists` 为真时执行死亡掉落，符合留尸条件时存入尸体掉落。此时若已休眠或随后进入实体休眠，公共 health 可提前切尸体态，让死亡态第 36 帧结算落空。物品另查 [[reference/prefabs/sketches]]、[[reference/prefabs/hats-armor|眼面具]]、[[reference/prefabs/milkywhites#获得途径|乳白物]]。[表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L461-L474) · [结算帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L967-L979) · [落地或留尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [休眠切尸体态](../../../raw/current/scripts/components/health.lua#L561-L564) · [触发门](../../../raw/current/scripts/components/health.lua#L584-L609) | 死亡动画结束推 `turnoff_terrarium` 时进入盒子结束回调。盒子仍监听本体时，本体移除触发的 `onremove` 也走同一回调。[动画结束](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L982-L989) · [结束监听](../../../raw/current/scripts/prefabs/terrarium.lua#L127-L132) |
| 双子死亡 | 两只各按自己的表结算。激光眼为黄宝石，魔焰眼为绿宝石，两表都有齿轮、电子元件、梦魇燃料和 `trinket_6`。双子工厂的 `nocorpse` 使其不满足留尸门。[激光眼表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L545-L564) · [魔焰眼表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L615-L634) · [留尸判据](../../../raw/current/scripts/componentutil.lua#L1472-L1475) | 每只死亡时，协调器检查两个位置都空或已死才给**触发这次死亡的成员**追加 `chesspiece_twinsofterror_sketch` 和 [[reference/prefabs/event-and-carnival-gear#恐怖盾牌护甲自损与进食修复|恐怖盾牌]]。`SetLoot` 会保留该成员原有的 `chanceloottable`。读档重接监听时若仍有在册死者且无在册活者，也为 `t1 or t2` 恢复额外清单。[死亡监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L688-L730) · [读档](../../../raw/current/scripts/prefabs/eyeofterror.lua#L922-L945) · [两类表](../../../raw/current/scripts/components/lootdropper.lua#L26-L35) · [合并结算](../../../raw/current/scripts/components/lootdropper.lua#L186-L245) |
| 双子战结束 | 若抵达死亡第 36 帧，先检查 `persists` 再决定是否结算掉落，随后不论这次有没有掉落均发 `forgetme`。死亡动画结束还会发 `turnoff_terrarium`。[帧事件](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L967-L989) | `forgetme` 可注销该成员或移除已无另一成员的协调器。仍接到成员的 `turnoff_terrarium` 时也会在双位都空或死亡时通知盒子并移除自身。盒子监听协调器的移除事件和关盒事件，收到任一事件且仍持有协调器引用时清 crimson，计时尚未激活则起冷却。[协调器监听](../../../raw/current/scripts/prefabs/eyeofterror.lua#L689-L741) · [盒子监听](../../../raw/current/scripts/prefabs/terrarium.lua#L127-L132) · [结束逻辑](../../../raw/current/scripts/prefabs/terrarium.lua#L295-L315) · [置空引用](../../../raw/current/scripts/prefabs/terrarium.lua#L574-L579) |
| 双子跨天重置 | 初次入场和每次返场重置计数，默认 2；`cycles` 每次变化减 1。耗尽后协调器直接移除残留的双子，不走死亡帧掉落 | `entitytracker` 的成员移除回调先注销引用，协调器在两个位置都空后也移除，盒子的 `onremove` 结束入口仍会起冷却。[起始与返场](../../../raw/current/scripts/prefabs/eyeofterror.lua#L795-L847) · [周期清理](../../../raw/current/scripts/prefabs/eyeofterror.lua#L896-L909) · [默认计数](../../../raw/current/scripts/tuning.lua#L6426) · [跟踪器监听](../../../raw/current/scripts/components/entitytracker.lua#L20-L36) · [协调器移除](../../../raw/current/scripts/prefabs/eyeofterror.lua#L689-L695) · [回调顺序](../../../raw/current/scripts/entityscript.lua#L1312-L1327) |

## 验证记录

- Steam build 26797476 静态核验三种地陷、啃咬落点及塌陷和修复存读。26474873 的四个首领遭遇注册、盒子分派、追踪与生命判据、退场和死亡审阅按同一 Lua 源码沿用，双子合称按精确译键定位。
- 未覆盖所有节日掉落、动画资源、客户端音乐完整路由和引擎事件的全部并发情况。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
