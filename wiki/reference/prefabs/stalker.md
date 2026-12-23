---
title: "复活的骨架与远古织影者（stalker 家族）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "对照献心复活的洞穴骨架、地表骨架、中庭战斗形态与远古织影者 NPC，查地表催生植株、中庭随从护盾，以及击杀和衰亡的结算差异。"
aliases: [stalker, stalker_forest, stalker_atrium, stalker_npc, shadowchanneler, stalker_berry, stalker_bulb, stalker_bulb_double, stalker_fern, 复活的骨架, 远古织影者, 骨魔, 骨架献心复活, 织影者衰亡掉落, 织影者护盾, 织影者心控, 看不见的手, 骨架催生植株]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/stalker.lua, prefabs/fossil_mound.lua, prefabs/atrium_gate.lua, prefabs/world.lua, prefabs/shadowchanneler.lua, prefabs/mindcontroller.lua, prefabs/stalker_bulb.lua, prefabs/stalker_berry.lua, prefabs/stalker_ferns.lua, prefabs/eyeturret.lua, components/stalkermanager.lua, components/trader.lua, components/healthtrigger.lua, components/timer.lua, components/health.lua, components/commander.lua, components/lootdropper.lua, components/entitytracker.lua, components/pickable.lua, components/combat.lua, components/combat_replica.lua, entityscript.lua, stringutil.lua, stategraphs/SGstalker.lua, brains/stalkerbrain.lua, simutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 复活的骨架与远古织影者（stalker 家族）

## 快速判断

- 职责与适用。四个注册共用 `MakeStalker`，普通暗影心房按世界和献心人区域生成地表、洞穴或中庭形态。附身的暗影心房在洞穴唤起同名 NPC。[四个工厂调用](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799) · [献心分流](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L82)
- 优先使用。先用[注册与构造](#注册与构造)和[献心换体与中庭绑定](#献心换体与中庭绑定)确认宿主，再查[战斗阶段与随从](#战斗阶段与随从)或[死亡结算与大门](#死亡结算与大门)。
- 重要副作用。四形态均登记到所在世界的暗影任务管理器，所有掉落分支均消费共享的八枚化石碎片表。中庭战斗结算另由追踪该实体的大门接手。[登记](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1512) · [化石共享表](../../../raw/current/scripts/prefabs/stalker.lua#L82-L92) · [门的死亡监听](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1442-L1459)
- 修改边界。组装骨架与献心门禁见[[reference/prefabs/fossil_stalker#献心与召唤|奇异的骨架]]。决策与实际动作分别查[[reference/mechanisms/ai/stalkerbrain|行为树]]和[[reference/stategraphs/SGstalker|状态图]]。中庭阶段的血量判定、随从的护盾判定与大门的结算条件各自读取不同状态。

## 注册与构造

共用构造在 `SetPristine` 前创建物理、动画、动态阴影、声音和网络，使用 `stalker_shadow_build`，再叠加对应形态的 build。主模拟通过 `SetStateGraph("SGstalker")` 与 `SetBrain(brain)` 安装共用逻辑，注册到世界管理器后调用各自的 `master_postinit`。[共用构造](../../../raw/current/scripts/prefabs/stalker.lua#L1346-L1436) · [图、树及专属初始化顺序](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1517)

| 注册与简中实显 | 主模拟的差异 |
|---|---|
| `stalker` 复活的骨架 | 洞穴战斗形态，`stalker` bank、`stalker_cave_build`，基础生命 4000，使用洞穴索敌、缠绕和 75% 生命触发器。[注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796) · [专属挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1583-L1594) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L352800-L352802) |
| `stalker_forest` 复活的骨架 | 地表形态，`stalker_forest` bank／`stalker_forest_build`，基础生命 4000，显示名覆盖为 `stalker`。Brain 走地表游荡，清醒时可沿地面催开短命植株，日出后进入衰亡计时。[注册](../../../raw/current/scripts/prefabs/stalker.lua#L1797) · [衰亡](../../../raw/current/scripts/prefabs/stalker.lua#L1280-L1304) · [显示名与专属挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1598-L1624) |
| `stalker_atrium` 远古织影者 | 中庭战斗形态，`stalker` bank／`stalker_atrium_build`，基础生命 16000，额外绑定大门、引导者、心控、治疗随从和结算回调。[注册](../../../raw/current/scripts/prefabs/stalker.lua#L1798) · [专属挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1628-L1665) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L352805-L352807) |
| `stalker_npc` 远古织影者 | NPC 形态共用中庭外观，基础生命 4000，`npcstalker` 分支负责跟随、谈话、检视与腐化。携 `shadowlure` 标签的武器可触发其被击杀入口。[注册](../../../raw/current/scripts/prefabs/stalker.lua#L1799) · [受击与装配](../../../raw/current/scripts/prefabs/stalker.lua#L1735-L1792) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L352815-L352817) |

主模拟基础生命取 `atriumstalker` 选择 16000 或 4000。两个战斗注册的基本攻击伤害参数 200，对玩家倍率 0.5，攻击间隔洞穴 4 秒、中庭 3 秒。地表与 NPC 的 `combat` 把保留目标回调设为恒假。[共用组件及战斗参数](../../../raw/current/scripts/prefabs/stalker.lua#L1438-L1491) · [恒假回调](../../../raw/current/scripts/prefabs/stalker.lua#L357-L359) · [基础调值](../../../raw/current/scripts/tuning.lua#L3375-L3383) · [中庭调值](../../../raw/current/scripts/tuning.lua#L3402-L3404)

## 献心换体与中庭绑定

1. 完成骨架且形态正确后，交易仍检查夜晚、所在世界是否已有被登记的骨架实体、附身心房是否在洞穴，以及献心人是否在中庭。区域看**献心人**。献心人在中庭时，两种心房都要以**骨架**为中心在 8.5 单位内找到可见、带 `stargate` 且在等待织影者的门。管理器的登记对四形态通用，引用在移除时清除，尚未移除的尸体也占用登记。[交易门禁](../../../raw/current/scripts/prefabs/fossil_mound.lua#L16-L43) · [可见性过滤](../../../raw/current/scripts/simutil.lua#L31-L42) · [门的等待谓词](../../../raw/current/scripts/prefabs/atrium_gate.lua#L530-L547) · [管理器存活引用](../../../raw/current/scripts/components/stalkermanager.lua#L33-L65)
2. 普通心房在地表生成 `stalker_forest`，洞穴且献心人不在中庭时生成 `stalker`。洞穴中庭的接收回调按相同中心、距离和条件再找一次可见等待门，命中才生成 `stalker_atrium` 并由本体和门双向追踪，找门失败的回退是 `stalker`。洞穴的附身心房生成 `stalker_npc`，该分支直接换出 NPC，不设置门追踪。[生成和绑定](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L69) · [共用查找](../../../raw/current/scripts/simutil.lua#L31-L42)
3. 交易先按默认行为消耗一枚，再调用接收回调。取得新实体后才移除骨架，复制**骨架原坐标与朝向**，进 `resurrect` 并向献心人请求 −40 理智。中庭门另外限制取钥、更新灯光和交战表现、挂死亡与移除监听。[交易消费](../../../raw/current/scripts/components/trader.lua#L129-L157) · [换体](../../../raw/current/scripts/prefabs/fossil_mound.lua#L71-L81) · [理智调值](../../../raw/current/scripts/tuning.lua#L2186) · [门追踪回调](../../../raw/current/scripts/prefabs/atrium_gate.lua#L475-L515)

## 战斗阶段与随从

- **洞穴形态。** 每次切入交战时，生命大于 75% 就创建暂停的 `snare_cd`，剩余一帧。生命在 75% 或更低时，直接启动 5 秒首发计时。独立的 `healthtrigger` 监听生命变化，从严格高于阈值降到 75% 或更低、或从严格低于阈值升到 75% 或更高时，才发 `roar` 并尝试恢复已有的暂停计时。从恰好 75% 离开时不会触发。战斗外树可重置交战标记。[交战和回调](../../../raw/current/scripts/prefabs/stalker.lua#L363-L397) · [阈值判式](../../../raw/current/scripts/components/healthtrigger.lua#L25-L36) · [暂停与恢复](../../../raw/current/scripts/components/timer.lua#L68-L92) · [首发调值](../../../raw/current/scripts/tuning.lua#L3387-L3393) · [重置分支](../../../raw/current/scripts/brains/stalkerbrain.lua#L564-L585)
- **中庭形态。** 战斗树用当前生命严格小于 10000 判断防御阶段，激活心控、引导者和编织暗影候选。螺旋骨刺用反向门禁，缠绕另查目标和冷却。门仍带 `intense` 且实体距门的 X、Z 轴差都严格小于 14.55 才判在战场。离场优先走 `OnLostAtrium()`，活体先记衰亡再调用 `Kill()`。[阶段与选择](../../../raw/current/scripts/brains/stalkerbrain.lua#L43-L109) · [场地与衰亡](../../../raw/current/scripts/prefabs/stalker.lua#L976-L1007) · [门场地判定](../../../raw/current/scripts/prefabs/atrium_gate.lua#L51-L61)
- **编织暗影（`stalker_minion`）。** 另一条召唤链以活体接近或离屏条件回血，不参与 `commander` 护盾。状态图调用吞食时按本次扫到的最多三只发事件，宿主仍活着时每只请求回 400。未放出的点在宿主死亡时取消，读档续批以保存的余点数重新布点。[[reference/prefabs/stalker-minions#召唤靠近和吞食|生成、回血与清理]] · [宿主消费与死亡取消](../../../raw/current/scripts/prefabs/stalker.lua#L805-L827) · [取消和读档](../../../raw/current/scripts/prefabs/stalker.lua#L1102-L1163) · [回血调值](../../../raw/current/scripts/tuning.lua#L3414)

### 看不见的手与中庭护盾

- `shadowchanneler` 注册的 `NAMES` 实译为「看不见的手」，工厂无 `inspectable`，无独立检视键。中庭战斗树在防御期、登记兵为零且引导者冷却已结束时可选该招。前摇播完调用 `SpawnChannelers`，以大门或本体为中心在半径 8.7 的环上尝试 6 点，首点立即尝试，余点每隔 1 秒。通过 `IsAboveGroundAtPoint` 才生成、面向圆心并登记。[注册](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L140) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L351910-L351912) · [行为树](../../../raw/current/scripts/brains/stalkerbrain.lua#L92-L96) · [前摇](../../../raw/current/scripts/stategraphs/SGstalker.lua#L945-L969) · [生成](../../../raw/current/scripts/prefabs/stalker.lua#L664-L711) · [数量](../../../raw/current/scripts/tuning.lua#L3410)
- 网络实体以 `appear` 入场，非专服本地装理智透明度表现。主模拟装 1 点生命、`combat` 和理智光环，保留目标回调恒假，未装移动、状态图或行为树。入场先带 `notarget` 且无敌，动画结束或 `OnLoad` 撤掉两项保护。理智光环只对疯狂观察者给负值，生命重定向挡带 `quakedebris` 的来源。眼睛炮塔自动索敌仍要求候选可见、可选且满足仇恨条件，例如玩家已把它设为战斗目标。`notarget` 的入场阶段过不了 `CanTarget`。[工厂](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L68-L135) · [出场与理智](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L6-L23) · [落石过滤](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L64-L66) · [炮塔索敌](../../../raw/current/scripts/prefabs/eyeturret.lua#L75-L112) · [目标门禁](../../../raw/current/scripts/components/combat.lua#L772-L774) · [目标标签](../../../raw/current/scripts/components/combat_replica.lua#L311-L324)
- `commander` 一收兵就更新盾，已登记兵数非零时拒绝未设 `ignore_absorb` 的非正生命变化。兵死亡事件当场注销；直接移除仍在册的兵也注销。最后一兵离册时撤盾并重开 20 秒冷却。死亡的手变成 `NOCLICK`、停止存档，`disappear` 动画结束或动画时长加一帧时移除。宿主进死亡态或移除时可取消后续生成，对仍活着且在册的兵调用 `Kill()`；若当时仍处于无敌入场窗口，该次 `Kill()` 会受阻。[收兵、注销和监听](../../../raw/current/scripts/components/commander.lua#L1-L12) · [在册变更](../../../raw/current/scripts/components/commander.lua#L101-L125) · [护盾与清理](../../../raw/current/scripts/prefabs/stalker.lua#L713-L738) · [冷却](../../../raw/current/scripts/tuning.lua#L3411) · [死亡动画](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L25-L39) · [宿主死亡](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L129) · [宿主移除](../../../raw/current/scripts/prefabs/stalker.lua#L1643-L1656) · [Kill](../../../raw/current/scripts/components/health.lua#L529-L536) · [无敌门禁](../../../raw/current/scripts/components/health.lua#L614-L630)
- 活着的手可存档，通过 `entitytracker` 保存指挥者 GUID。读档后先解析组件的引用，再在手的 `OnLoadPostPass` 对仍有 `commander` 的宿主重新登记。织影者若保存了合法的余点参数且仍活着，另恢复未生成的召唤批次。[指挥者追踪与恢复](../../../raw/current/scripts/prefabs/shadowchanneler.lua#L42-L61) · [引用存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [后处理顺序](../../../raw/current/scripts/entityscript.lua#L1972-L1984) · [宿主保存与续放](../../../raw/current/scripts/prefabs/stalker.lua#L1113-L1153)

## 地表生长与 NPC 交互

- 地表形态在清醒且 `StartBlooming` 后安排 `damp_trail` 与寻点催生。可通行、部署点空旷且附近 `stalkerbloom` 少于 4 个才随机选 `stalker_bulb`、`stalker_bulb_double`、`stalker_berry` 或 `stalker_fern`。入睡取消生成和刷新任务，保留唤醒恢复条件。复活动画暂停催生，森林死亡步态第 69 帧停止催生。[拖尾和植株](../../../raw/current/scripts/prefabs/stalker.lua#L1190-L1239) · [开关与休眠](../../../raw/current/scripts/prefabs/stalker.lua#L1241-L1277) · [复活暂停](../../../raw/current/scripts/stategraphs/SGstalker.lua#L285-L303) · [死亡末段](../../../raw/current/scripts/stategraphs/SGstalker.lua#L636-L656)
- NPC 从附身心房换出后可对持 `shadowlure` 的玩家建立跟随，检视如[[reference/prefabs/ancient_husk#织影者如何检视|远古遗骸]]的目标，或尝试腐化。`spawned_once` 等任务进度读写世界 `stalkermanager`。受到带 `shadowlure` 的攻击判定武器时尝试自杀，`data.weapon` 为空时回查攻击者手持栏。交易组件与标签的配置在此工厂中均为注释。[跟随](../../../raw/current/scripts/brains/stalkerbrain.lua#L252-L276) · [进度、受击与装配](../../../raw/current/scripts/prefabs/stalker.lua#L1719-L1792) · [首次唤起](../../../raw/current/scripts/stategraphs/SGstalker.lua#L362-L373) · [[reference/components/stalkermanager|世界进度存储]]

### 地表催生植株的采摘与枯萎

寻点时在候选点半径 2.5 内数 `stalkerbloom`，小于 4 才过这一项门禁。过关后按下表权重选注册。四种短命植株用 `SetPrefabNameOverride` 共用已有名称和检视键。覆盖在 `SetPristine` 前设定，主模拟负责采摘、枯萎和移除。[选点与权重](../../../raw/current/scripts/prefabs/stalker.lua#L1206-L1233) · [显示名读取](../../../raw/current/scripts/entityscript.lua#L687-L692) · [检视键读取](../../../raw/current/scripts/stringutil.lua#L364-L376)

| 注册／权重 | 实显与 Wilson 检视 | 采摘产物 |
|---|---|---|
| `stalker_berry`／1 | `wormlight_plant`，神秘植物，「我觉得挺安全。」[覆盖](../../../raw/current/scripts/prefabs/stalker_berry.lua#L106-L120) · [注册](../../../raw/current/scripts/prefabs/stalker_berry.lua#L151) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L355295-L355297) · [台词](../../../raw/current/scripts/languages/chinese_s.po#L23625-L23627) | 1 颗[[reference/prefabs/wormlight-fruit|小发光浆果（wormlight_lesser）]]。[配置](../../../raw/current/scripts/prefabs/stalker_berry.lua#L124-L129) |
| `stalker_bulb`／0.5 | `flower_cave`，荧光花，「是科学的力量让它发光。」[覆盖](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L110-L125) · [注册](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L183) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L345670-L345672) · [台词](../../../raw/current/scripts/languages/chinese_s.po#L12835-L12837) | 1 个[[reference/prefabs/lightbulb|荧光果（lightbulb）]]，灯光构造目标半径 3。[单株](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L157-L168) |
| `stalker_bulb_double`／0.5 | 同用 `flower_cave`，简中显示与 Wilson 检视同上。[注册](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L184) | 2 个荧光果，灯光构造目标半径 4.5。[双株](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L170-L180) |
| `stalker_fern`／8 | `cave_fern`，蕨类植物，「它是一种蕨类植物。」[覆盖](../../../raw/current/scripts/prefabs/stalker_ferns.lua#L45-L57) · [注册](../../../raw/current/scripts/prefabs/stalker_ferns.lua#L97) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L343490-L343492) · [台词](../../../raw/current/scripts/languages/chinese_s.po#L10805-L10807) | 变体 2 出 1 个[[reference/prefabs/lichen-foliage#获得路径|蕨叶（foliage）]]，另外三种外观各出 2 个。此植株开启快速采摘。[随机外观与产物](../../../raw/current/scripts/prefabs/stalker_ferns.lua#L59-L75) |

初始不能采，`bloom` 结束开放交互，并排 5 到不足 6 秒后的自动枯萎。采摘时组件先创建产物，再由植株回调取消枯萎任务、播放采后动画并移除，发光型立即熄灯；自然枯萎会禁采、播放枯萎动画并移除，发光型走淡灭。四型都暂停采摘再生，`persists = false`，没有把采摘进度带进存档。[浆果时序与装配](../../../raw/current/scripts/prefabs/stalker_berry.lua#L48-L84) · [浆果存档标志](../../../raw/current/scripts/prefabs/stalker_berry.lua#L124-L146) · [荧光花时序](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L52-L88) · [荧光花存档标志](../../../raw/current/scripts/prefabs/stalker_bulb.lua#L150-L180) · [蕨类时序](../../../raw/current/scripts/prefabs/stalker_ferns.lua#L13-L35) · [蕨类存档标志](../../../raw/current/scripts/prefabs/stalker_ferns.lua#L69-L92) · [掉落和回调](../../../raw/current/scripts/components/pickable.lua#L493-L513) · [采后顺序](../../../raw/current/scripts/components/pickable.lua#L535-L559) · [枯萎调值](../../../raw/current/scripts/tuning.lua#L3400)

## 死亡结算与大门

各分支叠加**固定八枚化石碎片**。工厂设置 `SetChanceLootTable("stalker")`，各分支的 `SetLoot(nil)` 清的是本地掉落／随机表设置。`GenerateLoot` 调用形态配置后仍消费独立的共享表。下表中 50% 项列基础概率，`GetChance` 可按幸运玩家修正。[共享表](../../../raw/current/scripts/prefabs/stalker.lua#L82-L92) · [宿主设置](../../../raw/current/scripts/prefabs/stalker.lua#L1438-L1442) · [清除边界](../../../raw/current/scripts/components/lootdropper.lua#L26-L39) · [消费及幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L225)

| 主体与结束条件 | 八枚化石之外的本体结算 |
|---|---|
| 洞穴 `stalker` | 正常死亡给暗影心房、2 个噩梦燃料，另外两个燃料各基础 50%。活着进入睡眠后 30 秒仍未被唤醒的衰亡回调，会先置 `cavedecay`，附加掉落缩为暗影心房。已死实体进入睡眠可排 1 秒直接掉落／移除，唤醒可取消睡眠任务。[衰亡、睡眠与掉落](../../../raw/current/scripts/prefabs/stalker.lua#L1522-L1569) |
| 地表 `stalker_forest` | 初始化为暗影心房和一项基础 50% 噩梦燃料。非夜晚安排 2 至不足 3 秒后的衰亡，夜晚事件可取消。若衰亡执行时正在溺水或坠落态则同延时重试。实际衰亡清掉燃料项并调用 `Kill()`。[初始掉落](../../../raw/current/scripts/prefabs/stalker.lua#L1602-L1606) · [日夜衰亡](../../../raw/current/scripts/prefabs/stalker.lua#L1280-L1304) |
| 中庭 `stalker_atrium` 非衰亡 | 给暗影香炉、骨头盔甲、骨头头盔、[[reference/prefabs/sketches#注册归属本页承接|远古织影者雕塑草图]]、4 个噩梦燃料，再各抽两项基础 50% 燃料。冬季盛宴另加专属饰品 1 个、普通随机饰品 3 个。结算种出[[reference/prefabs/flowers#flowerrose-与-plantedflower附属入口|玫瑰（flower_rose）]] 并设 `planted`，清醒死亡由 `death3_pst` 第 304 帧处理，睡着时有 1 秒兜底。同一实体用 `persists` 护住掉落与种花，死亡回调另外给击杀当时仍在 `AllPlayers` 的已登记玩家发成就 RPC。[掉落表](../../../raw/current/scripts/prefabs/stalker.lua#L1010-L1032) · [离屏、成就与死亡](../../../raw/current/scripts/prefabs/stalker.lua#L1046-L1110) · [动画结算](../../../raw/current/scripts/stategraphs/SGstalker.lua#L755-L768) |
| 中庭 `stalker_atrium` 衰亡 | 活体脱离有效战场、主动失战，或睡眠回调等可调用 `OnLostAtrium`。若死亡时尚无衰亡标志，首次查询用死亡时是否在有效战场回填。活体睡着安排的衰亡延时是在场 10 秒、离场 1 秒。唤醒可取消。衰亡的附加掉落为暗影心房，走常规 `death` 动画或离屏掉落分支，跳过种花和战斗成就。[离场](../../../raw/current/scripts/prefabs/stalker.lua#L976-L1007) · [掉落](../../../raw/current/scripts/prefabs/stalker.lua#L1010-L1032) · [离屏与归因](../../../raw/current/scripts/prefabs/stalker.lua#L1034-L1110) · [失战分支](../../../raw/current/scripts/brains/stalkerbrain.lua#L528-L558) · [动画分流](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L129) |
| NPC `stalker_npc` | 附加物为附身暗影心房，现行 `NPCLootFn` 两支一致。走普通 `death` 的掉落帧，无独立的中庭战斗结算。[NPC 掉落表](../../../raw/current/scripts/prefabs/stalker.lua#L1669-L1682) · [死亡分流](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L129) · [掉落帧](../../../raw/current/scripts/stategraphs/SGstalker.lua#L584-L595) |

**大门结算独立于本体掉落。** 门确认死者是当前追踪的实例，解绑并根据 `IsAtriumDecay()` 传给 `Destabilize`。该函数还要求门的 `pickable.caninteractwith`：衰亡时弹出钥匙并走取钥回调，正常时排过载计时。开关配置允许暗影裂隙、当前未启用、未已有 Charlie 的手时，门在非衰亡分支还可生成手。过载爆炸另发 `resetruins`，若 Charlie 已被击败同时发 `resetvault`。[[reference/prefabs/atrium-landmarks#过载与冷却|大门状态与钥匙]] · [门监听](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1442-L1459) · [过载入口](../../../raw/current/scripts/prefabs/atrium_gate.lua#L352-L384) · [爆炸与重置](../../../raw/current/scripts/prefabs/atrium_gate.lua#L397-L422)

衰亡和 NPC 的受击自杀都调用 `health:Kill()`。这个方法传 `ignore_absorb`，所以可跳过中庭兵盾的重定向，仍受无敌或传送中的保护。复活动画的无敌窗口也适用。[击杀实现](../../../raw/current/scripts/components/health.lua#L529-L543) · [生命扣减门禁](../../../raw/current/scripts/components/health.lua#L614-L630) · [盾重定向](../../../raw/current/scripts/prefabs/stalker.lua#L726-L738) · [复活无敌](../../../raw/current/scripts/stategraphs/SGstalker.lua#L285-L304)

## 关联机制导航

| 类型与对象 | 变体、职责与依据 |
|---|---|
| 组件 `inspectable`、`lootdropper` | 四形态主模拟，记录被观察。掉落装共享表，各形态配置见[死亡结算与大门](#死亡结算与大门)。[[reference/components/inspectable|检视]] · [[reference/components/lootdropper|掉落]] · [挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1438-L1442) |
| 组件 `locomotor`、`drownable` | 四形态主模拟，步速调值 4.2，三个非 NPC 注册设置 `ignorewalls`。SG 通用 `sink` 和坠落事件接线。[[reference/components/locomotor|移动]] · [[reference/components/drownable|落水]] · [挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1444-L1455) · [通用事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L115-L119) |
| 组件 `health`、`sanityaura`、`combat`、`explosiveresist` | 四形态主模拟，生命关闭默认淡出，负向巨大理智光环。攻击配置限两战斗形态。[[reference/components/health|生命]] · [[reference/components/sanityaura|光环]] · [[reference/components/combat|战斗]] · [[reference/components/explosiveresist|爆炸抗性]] · [挂载](../../../raw/current/scripts/prefabs/stalker.lua#L1448-L1491) |
| 组件 `grouptargeter`、`timer`、`epicscare`、`healthtrigger` | 前两项给战斗形态，用玩家候选组和技能计时。`epicscare` 给战斗形态和 NPC。`healthtrigger` 只挂洞穴战斗形态。[[reference/components/grouptargeter|目标组]] · [[reference/components/timer|计时器]] · [[reference/components/epicscare|威吓]] · [[reference/components/healthtrigger|生命阈值]] · [战斗装配](../../../raw/current/scripts/prefabs/stalker.lua#L1457-L1486) · [洞穴专属](../../../raw/current/scripts/prefabs/stalker.lua#L1583-L1594) · [NPC 专属](../../../raw/current/scripts/prefabs/stalker.lua#L1772-L1778) |
| 组件 `talker`、`npc_talker`、`areaaware`、`follower` | `talker` 给两战斗形态和 NPC，`npc_talker` 仅 NPC，两者均在 `SetPristine` 前装配。NPC 的区域识别与跟随在主模拟。[[reference/components/talker|显示台词]] · [[reference/components/npc_talker|NPC 队列]] · [[reference/components/areaaware|区域识别]] · [[reference/components/follower|追随]] · [共用装配](../../../raw/current/scripts/prefabs/stalker.lua#L1408-L1424) · [NPC 专属](../../../raw/current/scripts/prefabs/stalker.lua#L1749-L1785) |
| 组件 `entitytracker`、`commander`、`teleportedoverride` | 中庭战斗形态主模拟。追踪门，登记护盾兵，传送覆盖只在有效战场内给门附近的目标点（4／8 单位偏移失败时取门坐标）。[[reference/components/entitytracker|实体追踪]] · [[reference/components/commander|指挥者]] · [[reference/components/teleportedoverride|传送覆盖]] · [追踪组件](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1500) · [目的地判定](../../../raw/current/scripts/prefabs/stalker.lua#L983-L1001) · [附加装配](../../../raw/current/scripts/prefabs/stalker.lua#L1628-L1636) |
| 网络字段 `_camerafocus`、`_music`、`_hasshield` | 中庭和 NPC 构造焦点字段，中庭还构造音乐及盾字段。远端构造分支只对中庭装焦点／音乐 dirty 监听。主模拟启用焦点时另在非专服本地处理。中庭的盾字段用来调控制器目标的史诗优先级。[构造和监听](../../../raw/current/scripts/prefabs/stalker.lua#L1386-L1432) · [本地效果](../../../raw/current/scripts/prefabs/stalker.lua#L124-L181) |
| SG 与 Brain | 四形态主模拟共用 [[reference/stategraphs/SGstalker|SGstalker]] 与 [[reference/mechanisms/ai/stalkerbrain|stalkerbrain]]，各自按主体字段分支。`ms_registerstalker` 给[[reference/components/stalkermanager|世界管理器]]登记，并提供 NPC 数据存取。[安装与推送](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1512) · [世界装配](../../../raw/current/scripts/prefabs/world.lua#L594-L598) · [管理器监听](../../../raw/current/scripts/components/stalkermanager.lua#L33-L65) |
| 实际生成的随从、骨刺与 FX | 近战缠绕和中庭螺旋骨刺用 `fossilspike`、`fossilspike2`，见[[reference/prefabs/fossilspike_base|骨刺地面基座]]。中庭护盾受击表现生成[[reference/prefabs/stalker_shield1|骨盾表现]]，心控挂 `mindcontroller`。看不见的手和编织暗影的职责见[战斗阶段与随从](#战斗阶段与随从)。[缠绕工厂](../../../raw/current/scripts/prefabs/stalker.lua#L556-L602) · [螺旋工厂](../../../raw/current/scripts/prefabs/stalker.lua#L831-L850) · [盾 FX](../../../raw/current/scripts/stategraphs/SGstalker.lua#L166-L186) · [心控实体](../../../raw/current/scripts/prefabs/mindcontroller.lua#L41-L69) |
| 实际生成的地表植株和痕迹 | [[reference/prefabs/damp_trail|地面痕迹]]走定期刷新。四种植株的实显与收成见[地表催生植株的采摘与枯萎](#地表催生植株的采摘与枯萎)。[生成者](../../../raw/current/scripts/prefabs/stalker.lua#L1190-L1239) |
| 交易物与掉落装备 | 两种[[reference/prefabs/shadowhearts|暗影心房]]决定献心分支。中庭非衰亡的[[reference/prefabs/tools-misc#注册与构造|暗影香炉]]、[[reference/prefabs/armor-classic#注册与构造|骨头盔甲]]、[[reference/prefabs/hats-armor#注册与构造|骨头头盔]]沿各自工厂查使用方式。[献心](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L69) · [装备掉表](../../../raw/current/scripts/prefabs/stalker.lua#L1010-L1024) |
| 资源 | 共用骨架动画叠形态 build。地表使用自己的 bank，中庭与 NPC 共用外观但加载各自的动作资源。[[reference/prefabs/stalker-minions|随从资源归各自工厂]] · [构造与主动画](../../../raw/current/scripts/prefabs/stalker.lua#L1354-L1373) · [资源声明](../../../raw/current/scripts/prefabs/stalker.lua#L1-L33) |

## 验证记录

- 2026-11-22 源码审阅，Steam buildid 26474873。核验四注册及实显、交易换体、状态图及行为树接线、阶段、随从与四类死亡结算，确认各主体与大门的门禁。
- 2026-11-29，Steam buildid 26797476。复核中庭护盾兵的出场、死亡和读档，以及四种地表催生植株的实显、采摘、枯萎。既有 Lua 来源与 26474873 逐文件一致，所引简中名称在两版一致。
- 未覆盖整套台词和腐化目标清单、跨端镜头可见性、所有直属组件内部及活动掉落概率的实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
