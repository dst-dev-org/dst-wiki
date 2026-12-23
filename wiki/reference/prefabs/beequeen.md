---
title: "蜂王（beequeen）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查巨大蜂窝何时引出蜂王、各生命阶段的召卫与号令，以及死亡战利品、留尸和巢基座恢复。"
aliases: [beequeen, beequeencorpse, 蜂王, 蜂王尸体, 蜂王血量阶段, 蜂王召卫, 蜂王掉落, 蜂王招式]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/beequeen.lua, prefabs/beequeenhive.lua, prefabs/honey_trail.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, stategraphs/SGbeequeen.lua, stategraphs/commonstates.lua, brains/beequeenbrain.lua, components/commander.lua, components/health.lua, components/healthtrigger.lua, components/combat.lua, components/lootdropper.lua, components/timer.lua, entityscript.lua, entityreplica.lua, componentutil.lua, standardcomponents.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 蜂王（beequeen）

## 快速判断

- 蜂王是由巨大蜂窝引出的战斗首领。召唤概率与巢再生计时见 [[reference/prefabs/bee-queen-hive|巨大蜂窝与小块蜂蜜]]。蜂王工厂创建后默认为 `idle` 路径。蜂窝的生成回调对仍有效、存活且非鬼魂的敲击者尝试设敌，实际锁定还要通过 `SetTarget` 的目标有效性、仇恨与藏身判定。回调随后切进 `emerge`。 [生成](../../../raw/current/scripts/prefabs/beequeenhive.lua#L134-L157) · [设敌门槛](../../../raw/current/scripts/components/combat.lua#L471-L484) · [图初态](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L884-L887) · [初态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- 查何时决定召卫或号令，见 [[reference/mechanisms/ai/beequeenbrain|蜂王行为树]]。查普攻、召卫和号令在哪一帧执行，见 [[reference/stategraphs/SGbeequeen|蜂王状态图]]。嗡嗡蜜蜂的转队、疾驰和清焦归 [[reference/prefabs/beeguard|嗡嗡蜜蜂]]。 [主模拟安装](../../../raw/current/scripts/prefabs/beequeen.lua#L462-L473) · [动作选择](../../../raw/current/scripts/brains/beequeenbrain.lua#L55-L78)
- 蜂王走到死亡第 28 帧且仍可持久化时，结算共享战利品表并标记已关联的巢基座。是否留尸决定这批战利品直接掉落还是先存起。蜂王移除时，基座仍有关联且无其他蜂王或蜂窝占用才排恢复。有击杀标记走长再生，未置标记走短恢复。 [死亡结算](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L388-L417) · [死亡掉落接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [巢恢复](../../../raw/current/scripts/prefabs/beequeenhive.lua#L114-L131)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 形态与名称依据 |
|---|---|---|
| `beequeen` | `fn` 建联网实体、六面动画、飞行巨兽物理、翼声与 `floater`，`SetPristine` 后非专服仍可排本地音乐事件，非主模拟随后返回。主模拟装战斗组件、SG 与 Brain。 | 活体。bank 为 `bee_queen`，build 为 `bee_queen_build`，工厂声明三套动画资源。`STRINGS.NAMES.BEEQUEEN` 的简中值为「蜂王」。 [动画声明](../../../raw/current/scripts/prefabs/beequeen.lua#L1-L6) · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L359-L412) · [挂载](../../../raw/current/scripts/prefabs/beequeen.lua#L462-L473) · [注册](../../../raw/current/scripts/prefabs/beequeen.lua#L503) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L342075-L342077) |
| `beequeencorpse` | 尸体工厂用 `creature = "beequeen"` 拼注册名。联网基础构造后，主模拟设置 `is_corpse` 并装同一个 `SGbeequeen`，进入 `corpse_idle`。 | 条件性留尸产物，沿用蜂王动画资源。表内无专用变异配置。本页「蜂王尸体」是对象描述。 [数据行](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1093-L1103) · [拼名](../../../raw/current/scripts/prefabs/corpses.lua#L589) · [端分界](../../../raw/current/scripts/prefabs/corpses.lua#L669-L688) · [装图](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [工厂注册](../../../raw/current/scripts/prefabs/corpses.lua#L814-L815) · [返回注册](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909) · [初态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) |

## 生命阶段与战斗配置

活体基础生命 22,500、伤害 120、移速 4、攻击周期 2 秒，攻击起手与实际命中采用不同半径配置 4／6，距离判定再计目标物理半径。原版无武器普攻对适用玩家倍率的目标先按 0.5 倍计算。`allergictobees` 标签额外给 10 点基准伤害，由受击战斗组件在普通伤害穿过护甲并仍大于零时加入，仍受实际结算影响。 [配置值](../../../raw/current/scripts/tuning.lua#L2565-L2575) · [过敏配置](../../../raw/current/scripts/tuning.lua#L1109) · [宿主接线](../../../raw/current/scripts/prefabs/beequeen.lua#L426-L444) · [附伤回调](../../../raw/current/scripts/prefabs/beequeen.lua#L195-L197) · [基础倍率](../../../raw/current/scripts/components/combat.lua#L876-L902) · [目标资格](../../../raw/current/scripts/componentutil.lua#L1607-L1609) · [受击侧附伤](../../../raw/current/scripts/components/combat.lua#L644-L661) · [起手与命中距离](../../../raw/current/scripts/components/combat.lua#L1014-L1035)

| 阶段 | 工厂初始化／按生命比例读档 | 有目标时召卫在册门槛 | 召卫冷却秒／开冷却前可连召次数 | 号令冷却秒 |
|---|---|---|---|---|
| 1 | 初始化，读档 `>75%` | `<1` | 18／0 | 0（行为树不选） |
| 2 | 读档 `>50%` 且 `≤75%` | `<8` | 16／1 | 0（行为树不选） |
| 3 | 读档 `>25%` 且 `≤50%` | `<8` | 7／0 | 20 |
| 4 | 读档 `≤25%` | `<8` | 12／1 | 16 |

表中连召次数是开冷却前可跳过启动冷却的结算次数，计数到限的下一次结算才开冷却。每阶段没有战斗目标时，行为树都用 `<1` 的召卫门槛。阈值控制行为选择，实际生成数由 [[reference/stategraphs/SGbeequeen#召卫与号令的执行|召卫状态]]在执行帧重读名册。 [阶段赋值](../../../raw/current/scripts/prefabs/beequeen.lua#L261-L299) · [阶段参数](../../../raw/current/scripts/tuning.lua#L2572-L2574) · [冷却与连召](../../../raw/current/scripts/tuning.lua#L2590-L2594) · [脑门槛](../../../raw/current/scripts/brains/beequeenbrain.lua#L55-L68) · [召卫结算](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L508-L526)

战斗中，`healthtrigger` 在 `healthdelta` 上检查 75%、50%、25%，向下从高到低调用所跨阈值，向上从低到高调用。每次回调写相应阶段参数并请求 `screech`。从低于 25% 一次恢复到 75% 以上，最后执行第 2 阶段回调。`OnLoad` 另按表中区间写阶段。阶段赋值只写配置，已有冷却由 `timer` 独立存取。 [注册阈值](../../../raw/current/scripts/prefabs/beequeen.lua#L426-L433) · [双向判定与排序](../../../raw/current/scripts/components/healthtrigger.lua#L25-L39) · [生命事件](../../../raw/current/scripts/components/health.lua#L641-L643) · [阶段回调与读档](../../../raw/current/scripts/prefabs/beequeen.lua#L265-L308) · [计时存取](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 关联机制导航

| 对象 | 活体如何使用 | 入口与证据 |
|---|---|---|
| `floater`、`inspectable` | `floater` 在端分界前由 helper 添加。`inspectable` 在主模拟添加并调用 `RecordViews`。 | [[reference/components/floater]] · [[reference/components/inspectable]] · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L394-L409) · [漂浮 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) |
| `health`、`healthtrigger`、`combat` | 主模拟生命、阶段和攻击，`combat`、`health` 走通用 Replica。 | [[reference/components/healthtrigger]] · [[reference/components/combat]] · [工厂配置](../../../raw/current/scripts/prefabs/beequeen.lua#L426-L444) · [组件接入 Replica](../../../raw/current/scripts/entityscript.lua#L653) · [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L25) · [实际构造](../../../raw/current/scripts/entityreplica.lua#L34-L59) · [客户端恢复](../../../raw/current/scripts/entityreplica.lua#L74-L84) |
| `grouptargeter`、`knownlocations`、`stuckdetection` | 每 3 秒重选时刷新出场点周围的玩家池，用当前攻击距离或 15 单位近身门槛选玩家。可保留目标须过 `CanTarget` 且离记录点严格小于 60。设 2 秒卡住检测，攻击触发 `onattackother` 时重置。 | [[reference/components/grouptargeter]] · [[reference/components/knownlocations]] · [[reference/components/stuckdetection]] · [取目标](../../../raw/current/scripts/prefabs/beequeen.lua#L136-L193) · [重置](../../../raw/current/scripts/prefabs/beequeen.lua#L211-L217) · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L439-L462) · [距离配置](../../../raw/current/scripts/tuning.lua#L2568-L2569) · [仇恨范围](../../../raw/current/scripts/tuning.lua#L2581-L2582) |
| `commander`、`timer` | `commander` 维护卫蜂名册，受袭时另向全队分享施袭者。实际号令分到目标时把追踪距离从默认 40 提升至 80，撤掉提升后清醒时逐秒回落 4。`timer` 管召卫与号令冷却。 | [[reference/components/commander]] · [[reference/components/timer]] · [受袭](../../../raw/current/scripts/prefabs/beequeen.lua#L199-L209) · [范围](../../../raw/current/scripts/prefabs/beequeen.lua#L230-L257) · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L451-L455) · [失去成员](../../../raw/current/scripts/components/commander.lua#L114-L153) · [号令提升](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L642-L657) |
| `sanityaura`、`epicscare` | 号令状态写负理智光环；尖叫用 `epicscare` 按半径 10 派发恐吓，同时警戒队伍。 | [[reference/components/sanityaura]] · [[reference/components/epicscare]] · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L457-L460) · [半径](../../../raw/current/scripts/tuning.lua#L2588) · [尖叫回调](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L25-L33) · [光环](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L573-L581) |
| `sleeper`、`locomotor`、`explosiveresist` | 装睡眠抗性 4 与递减，并且自动睡眠测试返回假；移动配置关闭地面倍率与蛛网触发，寻路允许海面和忽略墙。主模拟还挂爆炸抗性组件。 | [[reference/components/sleeper]] · [[reference/components/locomotor]] · [[reference/components/explosiveresist]] · [睡醒测试](../../../raw/current/scripts/prefabs/beequeen.lua#L313-L319) · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L414-L424) · [抗爆](../../../raw/current/scripts/prefabs/beequeen.lua#L446-L449) |
| `burnable`、`propagator`、`freezable` | 主模拟用大型燃烧与大型冻结 helper 装配，燃烧符号 `swap_fire`，冻结符号 `hive_body`，冻结抗性 4 且启用递减。 | [[reference/components/burnable]] · [[reference/components/propagator]] · [[reference/components/freezable]] · [工厂](../../../raw/current/scripts/prefabs/beequeen.lua#L464-L466) · [燃烧与传播](../../../raw/current/scripts/standardcomponents.lua#L277-L288) · [传播组件添加](../../../raw/current/scripts/standardcomponents.lua#L232-L244) · [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L370-L376) |
| `lootdropper`、`deathloothandler` | 工厂选择 `beequeen` 共享表。死亡状态调用通用 `DropDeathLoot()`，按需补挂死亡掉落组件。 | [[reference/components/lootdropper]] · [掉落表接线](../../../raw/current/scripts/prefabs/beequeen.lua#L411-L412) · [死态触发](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L392-L403) · [动态挂载与掉落](../../../raw/current/scripts/entityscript.lua#L2173-L2200) |
| `beeguard`、`honey_trail`、`ocean_splash_ripple1`／`2` | 召卫状态生成卫蜂。蜂王运行周期蜜迹任务，普攻通过命中判定时在目标处尝试落蜜，落空在面向前方 4 单位尝试落蜜。可通行点先摆放蜜迹再设置变体，不可通行点改为水花。 | [[reference/prefabs/beeguard]] · [[reference/prefabs/burntground|蜂蜜拖尾]] · [[reference/prefabs/ocean_splash_med1|水花]] · [卫蜂生成](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L508-L533) · [落点与周期](../../../raw/current/scripts/prefabs/beequeen.lua#L85-L131) · [攻击落点](../../../raw/current/scripts/prefabs/beequeen.lua#L211-L226) · [战斗事件](../../../raw/current/scripts/components/combat.lua#L1147-L1166) · [蜜迹播放与初始化](../../../raw/current/scripts/prefabs/honey_trail.lua#L77-L88) |
| `triggeredevent`、实体休眠 | 非专服每秒按本地玩家距离与 `flight` 标签发送名为 `beequeen` 的事件。主模拟活体实体休眠排 10 秒移除，唤醒取消，因此离屏回收与 `sleeper` 的睡眠测试分开。 | [音乐事件](../../../raw/current/scripts/prefabs/beequeen.lua#L346-L354) · [任务安装](../../../raw/current/scripts/prefabs/beequeen.lua#L396-L406) · [休眠／唤醒](../../../raw/current/scripts/prefabs/beequeen.lua#L313-L342) · [主模拟回调](../../../raw/current/scripts/prefabs/beequeen.lua#L479-L482) |

## 死亡结算与蜂窝再生

- 常规 `death` 流程到入态后第 28 帧，仍可持久化的活体先关闭持久化，调用 `DropDeathLoot()`，随后若已有 `hivebase` 则置 `queenkilled`。活体移除后，基座没有另一蜂王或蜂窝占用才开恢复计时。已置标记走默认 20 世界日的三段长再生，未置标记的短恢复为 10 秒并长出只剩 1 点工作量的蜂窝。 [死亡帧](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L392-L403) · [基座标记的消费者](../../../raw/current/scripts/prefabs/beequeenhive.lua#L101-L131) · [短恢复](../../../raw/current/scripts/prefabs/beequeenhive.lua#L312-L353) · [再生默认值](../../../raw/current/scripts/tuning.lua#L2584-L2586)
- 蜂王共享战利品表含 6 蜂王浆、3 蜂蜜、1 蜜脾和各 1 针刺、蜂王冠、捆绑包装蓝图、蜂王雕塑草图。蜂王浆、蜂蜜、蜜脾各另有 1 条基准 50% 记录，分开掷点并可受施害者运气影响。这些是表项。直落调用 `DropLoot`，燃烧改写与冬季盛宴额外战利品由该组件另行处理。物品查 [[reference/prefabs/honey|蜂蜜与蜂王浆]]、[[reference/prefabs/honeycomb|蜜脾]]、[[reference/prefabs/stinger|针刺]]、[[reference/prefabs/hats-armor|蜂王冠]]、[[reference/prefabs/blueprints|蓝图]]与[[reference/prefabs/sketches|雕塑草图]]。 [共享表](../../../raw/current/scripts/prefabs/beequeen.lua#L24-L43) · [运气来源及修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [各表项结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) · [直落分支](../../../raw/current/scripts/components/lootdropper.lua#L415-L456)
- `health` 在致死时求留尸资格，可能受世界是否保留尸体、着火状态及强制留尸影响。结算时若 `health.is_corpsing` 为真，生成清单先存在活体死亡掉落组件内。活体进 `corpse` 态后再检查留尸资格，成功替换时清单交给 `beequeencorpse`，由尸体工厂的 `DropCorpseLoot` 后续处理。尸体可另有损耗，所以表内数量描述的是死亡结算清单。 [致死接线](../../../raw/current/scripts/components/health.lua#L584-L610) · [留尸资格](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [直接掉或存起](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [尸体替换状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2550) · [移交与移除](../../../raw/current/scripts/componentutil.lua#L1563-L1601) · [尸体出货](../../../raw/current/scripts/prefabs/corpses.lua#L478-L496)

## 验证记录

- 2026-11-22，Steam build `26474873`。静态核验活体和条件性留尸工厂、简中名、主模拟接线、蜂窝接入、阶段参数与跨阈值事件、死亡战利品与巢基座恢复。
- 未逐一追控场抗性、尸体保留和腐败计算、全部战利品改写及活动消费者。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
