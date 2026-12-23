---
title: "普通鱼人 Brain（mermbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "说明普通鱼人如何在战斗、进食、找工具、应召、跟随与白天回屋之间选择，以及哪些形态仍使用这棵行为树。"
aliases: ["mermbrain", "鱼人行为树", "鱼人白天回屋", "鱼人取工具", "鱼人帮忙采集", "鱼人追击与冷却退避"]
tags: ["mechanism", "ai", "actions"]
dst_build: "steam-buildid:27519578"
sources: ["brains/mermbrain.lua", "behaviours/chaseandattack.lua", "behaviours/runaway.lua", "behaviours/doaction.lua", "behaviourtree.lua", "brain.lua", "entityscript.lua", "stategraph.lua", "stategraphs/SGmerm.lua", "stategraphs/commonstates.lua", "prefabs/merm.lua", "prefabs/mermhouse.lua", "prefabs/offering_pot.lua", "components/combat.lua", "components/locomotor.lua", "components/childspawner.lua", "components/mermkingmanager.lua", "actions.lua", "bufferedaction.lua", "standardcomponents.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 普通鱼人 Brain（mermbrain）

返回：[[index/reference/mechanisms/ai/index]]

## 快速判断

- **适用宿主。** 普通鱼人、月亮鱼人和暗影鱼人的主模拟工厂经 `common_master` 安装 `SGmerm` 和 `mermbrain`。守卫三型通过 `guard_master` 使用 `mermguardbrain`。鱼人屋可把同一普通鱼人换成木乃伊 Brain，仍使用 [[reference/stategraphs/SGmerm|SGmerm]]。 [加载模块](../../../../raw/current/scripts/prefabs/merm.lua#L107-L108) · [主模拟门禁](../../../../raw/current/scripts/prefabs/merm.lua#L1079-L1082) · [普通安装](../../../../raw/current/scripts/prefabs/merm.lua#L1461-L1474) · [变体入口](../../../../raw/current/scripts/prefabs/merm.lua#L1584-L1592) · [月亮入口](../../../../raw/current/scripts/prefabs/merm.lua#L1704-L1711) · [守卫安装](../../../../raw/current/scripts/prefabs/merm.lua#L1290-L1307) · [注册](../../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780) · [木乃伊换 Brain](../../../../raw/current/scripts/prefabs/merm.lua#L1343-L1364) · [鱼人屋触发](../../../../raw/current/scripts/prefabs/mermhouse.lua#L134-L139)
- **从哪里查。** 决策先看 `MermBrain:OnStart` 的节点顺序和各节点的资格回调。攻击目标的获取与维持还要看宿主的 `combat` 回调，动作效果及执行帧看 SG 和动作消费者。 [行为树入口](../../../../raw/current/scripts/brains/mermbrain.lua#L415-L449) · [宿主目标回调](../../../../raw/current/scripts/prefabs/merm.lua#L115-L154) · [SG 动作映射](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L41-L51)
- **启动与停止。** `SetBrain` 记下构造函数，在合适的实体状态创建 Brain。未处于停止状态时调用 `_Start_Internal()`，后者跑 `OnStart` 建树，并将未暂停的 Brain 加入调度。构造时待睡、实体睡眠或在 limbo 会延后创建。禁用时停止并清除实例，重新启用时按已记录的构造函数创建。 [安装与启停](../../../../raw/current/scripts/entityscript.lua#L1129-L1171) · [启动与更新](../../../../raw/current/scripts/brain.lua#L206-L235) · [退树处理](../../../../raw/current/scripts/brain.lua#L245-L255)

## 关键流程

### 优先级与候选

根与主体各用一个重评参数为 `0.25` 秒的 `PriorityNode`。根只在 SG 无 `jumping` 状态标签时允许主体分支。重评时，主体按下列顺序选择返回 `RUNNING` 或 `SUCCESS` 的分支。`FAILED` 让出该次选择，重评之间可继续访问正在运行的分支。`WhileNode` 会随访问复查条件，`IfNode` 通过后会让子节点继续至成功或失败。 [树根和主体](../../../../raw/current/scripts/brains/mermbrain.lua#L509-L522) · [优先级实现](../../../../raw/current/scripts/behaviourtree.lua#L533-L564) · [重评与继续访问](../../../../raw/current/scripts/behaviourtree.lua#L582-L633) · [条件节点](../../../../raw/current/scripts/behaviourtree.lua#L768-L789)

| 顺序 | 决策与执行边界 |
|---|---|
| 惊慌、避电与配合治疗 | 惊吓行为按管理器的本地 `king` 字段选不同台词，随后是惊慌触发、避电围栏，再尝试面向治疗者。治疗候选是附近的领主或有 `merm` 标签的玩家，实际交互须是对本鱼人的 `HEAL`，且该玩家不是鱼人的战斗目标。 [树中顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L428-L441) · [治疗者条件](../../../../raw/current/scripts/brains/mermbrain.lua#L37-L69) |
| 补足工具 | 手上已装备物品，或库存已找到可装备到手槽的物品，就不继续找。先尝试捡地上的工具，再靠近可供货的工具棚。设施分支在近处复查需求和供货资格，再发 `merm_use_building` 给 SG。 [需要工具](../../../../raw/current/scripts/brains/mermbrain.lua#L189-L208) · [找棚与近处复查](../../../../raw/current/scripts/brains/mermbrain.lua#L210-L265) · [捡工具](../../../../raw/current/scripts/brains/mermbrain.lua#L267-L292) · [树中顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L443-L449) · [[reference/prefabs/merm-supply-structures|工具棚供给链]] |
| 追击或退避 | 无目标或未冷却时尝试 `ChaseAndAttack`。节点需要有效战斗目标，本树未传找新目标回调。追击超时参数为 10 秒、放弃距离参数为 20 单位，两者建树时都走 `SpringCombatMod`。有目标且在冷却时转试 `RunAway`。开始退避须有有效目标且水平距离小于 5 单位，初次检查失败时下游分支仍可选。已开始退避时，距离大于 8 单位会停止并返回成功。 [参数与分支](../../../../raw/current/scripts/brains/mermbrain.lua#L10-L18) · [树中接线](../../../../raw/current/scripts/brains/mermbrain.lua#L451-L454) · [季节修正](../../../../raw/current/scripts/simutil.lua#L560-L562) · [追击起跑与失效](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63) · [追击放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115) · [退避目标](../../../../raw/current/scripts/brains/mermbrain.lua#L109-L111) · [退避起步](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) · [水平距离](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [退避状态与停止](../../../../raw/current/scripts/behaviours/runaway.lua#L149-L179) · [冷却判断](../../../../raw/current/scripts/components/combat.lua#L126-L132) |
| 赛事与进食 | 有 `NPC_contestant` 标签时尝试领奖、标记桩、惊慌或看向赛事目标。随后进食分支遇到 `waking` 直接退出，否则先查库存，带 `moonglass_piece` 标签的月亮碎片也可成为库存候选。无领主且库存无候选时才查地面。地面目标须可食、位于有效地面，附近无 `scarytoprey` 惊吓源。选中月亮碎片后，实际转化检测在 [[reference/stategraphs/SGmerm#主要状态组|SG 的吃食状态]]。 [赛事](../../../../raw/current/scripts/brains/mermbrain.lua#L415-L425) · [进食顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L456-L459) · [进食候选](../../../../raw/current/scripts/brains/mermbrain.lua#L113-L141) |
| 王座候选与到达 | `ShouldGoToThrone` 先运行。有效王座空出候选时，管理器可先登记鱼人、设置王子显示名和 `mermprince` 标签，即使后面的无战斗目标条件未通过。两项都通过才运行靠近分支，临近后复查王座并尝试发 `onarrivedatthrone`。 [求取王座](../../../../raw/current/scripts/brains/mermbrain.lua#L147-L180) · [先后顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L461-L467) · [候选登记](../../../../raw/current/scripts/components/mermkingmanager.lua#L176-L193) |
| 协助领主工作 | 顺序是耕地、挖掘、砍伐、采矿。前两项外层检查手中 `tool` 是否支持 `DIG`，各项再走 `BrainCommon.NodeAssistLeaderDoAction`。进入 SG 后的工具分派和第 14 帧执行见 [[reference/stategraphs/SGmerm#主要状态组|采集状态]]。 [工具门禁](../../../../raw/current/scripts/brains/mermbrain.lua#L294-L298) · [协作顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L469-L489) |
| 应召、交易与跟随 | 应召候选排除有领主、带 `lunarminion` 或 `shadowminion` 的鱼人，寻找有有效召集人且有物品的祭品盘。走近后由祭品盘的 `AnswerCall` 再查海带与召集人，处理给料、招募和进食。随后尝试面向交易者、跟随领主、面向领主。跟随的随机目标距离受忠诚比例与是否在船上影响。 [应召资格与执行入口](../../../../raw/current/scripts/brains/mermbrain.lua#L378-L411) · [祭品盘结算](../../../../raw/current/scripts/prefabs/offering_pot.lua#L220-L237) · [跟随目标距离](../../../../raw/current/scripts/brains/mermbrain.lua#L365-L372) · [树中顺序](../../../../raw/current/scripts/brains/mermbrain.lua#L491-L505) |
| 着火、回屋与闲逛 | 已知家着火时尝试惊慌，之后评估回屋。末尾才面向附近对象或闲逛。闲逛节点以未跟随时的已知家位置为中心来源。 [最后几项](../../../../raw/current/scripts/brains/mermbrain.lua#L507-L519) · [家着火与游荡位置](../../../../raw/current/scripts/brains/mermbrain.lua#L330-L343) |

### 白天回屋从候选到重新入池

1. **候选与动作创建。** `ShouldGoHome` 要求白天且无领主。家有 `childspawner` 时还要求有效的普通巢外子体数大于 1。有一只普通巢外子体时，即使另有应急子体也过不了这项检查。走到 `GoHomeAction` 后，创建 `GOHOME` 缓冲动作还要求无战斗目标、家存在且有效、未在燃烧且无 `burnt` 标签。 [两层条件](../../../../raw/current/scripts/brains/mermbrain.lua#L302-L328) · [仅计普通巢外表](../../../../raw/current/scripts/components/childspawner.lua#L305-L313)
2. **寻路与重评。** `DoAction` 在 `READY` 时取动作，取得后让 locomotor 以跑步意图接近，并进入 `RUNNING`。拿不到动作、动作失效或失败回调会得到 `FAILED`，成功回调给 `SUCCESS`。若回屋的 `WhileNode` 条件失效，或上层重评选中更高分支，回屋分支可被替换。节点重置只重置行为状态，具体的移动、缓冲动作和动画各有自己的生命周期。 [回屋节点](../../../../raw/current/scripts/brains/mermbrain.lua#L509-L510) · [DoAction 状态](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L58) · [优先级重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L633) · [节点重置与 While](../../../../raw/current/scripts/behaviourtree.lua#L171-L180) · [While 实现](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)
3. **到达与执行。** locomotor 到达时把动作交给实体，SG 的 ActionHandler 进 `gohome`，第 4 帧尝试执行缓冲动作。若该帧前已切换状态，旧帧事件停止。缓冲动作重新检查实体等通用有效性。房屋不存在或已失效时，动作无法通过这一步。 [抵达提交](../../../../raw/current/scripts/components/locomotor.lua#L1610-L1641) · [动作入图](../../../../raw/current/scripts/entityscript.lua#L1676-L1683) · [状态切换](../../../../raw/current/scripts/stategraph.lua#L579-L591) · [SG 映射](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L41-L44) · [第 4 帧接线](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L1336) · [动作 helper](../../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L517) · [执行有效性](../../../../raw/current/scripts/bufferedaction.lua#L22-L46)
4. **动作结算。** `GOHOME` 在执行时读取目标的当前组件。鱼人屋的常规分支走 `childspawner:GoHome`。 [动作分派](../../../../raw/current/scripts/actions.lua#L2957-L2976) · [鱼人屋装配](../../../../raw/current/scripts/prefabs/mermhouse.lua#L273-L279)

   - **组件和子体登记都在。** 普通／应急子体分别补回对应池中的名额。组件先触发回屋回调，再移出对应巢外表、移除实体并补回名额。鱼人屋回调读到的是移出前的普通巢外计数。 [回调与入池](../../../../raw/current/scripts/components/childspawner.lua#L668-L715) · [鱼人屋回调](../../../../raw/current/scripts/prefabs/mermhouse.lua#L150-L158) · [[reference/prefabs/mermhouse#放出回巢与补充|鱼人屋的子体管理]]
   - **组件仍在，但登记不在。** 普通和应急表都找不到该鱼人时，`childspawner:GoHome` 返回空值，缓冲动作按失败处理。 [巢外表检查](../../../../raw/current/scripts/components/childspawner.lua#L701-L715) · [动作返回值](../../../../raw/current/scripts/bufferedaction.lua#L22-L36)
   - **有效的房屋已失去组件。** 例如房屋在动作创建之后烧毁，结构燃尽回调会移除 `childspawner`。第 4 帧的通用有效性检查不复查燃烧状态。若动作仍执行，且目标也无 `spawner` 或 `hideout`，`GOHOME` 会给目标发 `onwenthome`、移除鱼人并返回成功，此路径没有子体入池。 [鱼人屋燃烧配置](../../../../raw/current/scripts/prefabs/mermhouse.lua#L295-L298) · [结构回调接入](../../../../raw/current/scripts/standardcomponents.lua#L178-L185) · [燃尽移除组件](../../../../raw/current/scripts/standardcomponents.lua#L52-L75) · [缓冲动作有效性](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [普通目标兜底](../../../../raw/current/scripts/actions.lua#L2962-L2972)

## 常见陷阱与限制

- **登船时检查根门禁。** 普通鱼人进带 `jumping` 标签的 `hop_pre` 时，根的门禁会让决策分支暂时失效。战斗冷却时的 `RunAway` 是本树主动远离目标的分支，守卫王冠触发的后跳由 SG 事件处理。 [登船状态标签](../../../../raw/current/scripts/stategraphs/commonstates.lua#L791-L815) · [根条件](../../../../raw/current/scripts/brains/mermbrain.lua#L517-L522) · [冷却退避](../../../../raw/current/scripts/brains/mermbrain.lua#L451-L454) · [[reference/stategraphs/SGmerm#守卫木乃伊与暗影鱼人的战斗差异|守卫后跳]]
- **取用事件可以先于节点失败发出。** 工具棚分支的 `CollectTool` 直接发事件，返回 nil，所以外层 `DoAction` 报 `FAILED`。排查工具有没有实际领取时，继续查 SG 接收、设施供给以及进入库存的结果。 [CollectTool](../../../../raw/current/scripts/brains/mermbrain.lua#L255-L265) · [DoAction](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43) · [SG 接收](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L182-L186) · [[reference/prefabs/merm-supply-structures|设施供给]]
- **普通月亮鱼人和暗影鱼人的过滤按分支生效。** 两者分别有 `lunarminion` 与 `shadowminion`。两者都不响应本树的祭品盘召集。王位管理器的该条候选检查明确排除暗影鱼人。暗影鱼人的工厂没有为其添加活体的 `eater` 或 `sleeper`，照样安装本树，找食物回调会按实际组件存在与否选候选。 [月亮标签](../../../../raw/current/scripts/prefabs/merm.lua#L1689-L1702) · [暗影标签](../../../../raw/current/scripts/prefabs/merm.lua#L1548-L1558) · [活体组件组](../../../../raw/current/scripts/prefabs/merm.lua#L876-L892) · [工厂门禁](../../../../raw/current/scripts/prefabs/merm.lua#L1167-L1178) · [暗影注册](../../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780) · [找食物](../../../../raw/current/scripts/brains/mermbrain.lua#L113-L141) · [应召排除](../../../../raw/current/scripts/brains/mermbrain.lua#L378-L395) · [王位资格](../../../../raw/current/scripts/components/mermkingmanager.lua#L176-L193)
- **实体睡眠另有回屋路径。** 若宿主仍有 `wantstoteleport`、无领主且能取得回家直达耗时，实体睡眠监听会排定回家任务，唤醒时会取消。任务执行时先将已装备物品掉在家周围，再直接调用 `childspawner:GoHome`。本页的白天行为树条件适用于在场的 `GOHOME` 分支。 [睡眠回调及任务](../../../../raw/current/scripts/prefabs/merm.lua#L607-L652) · [事件接线](../../../../raw/current/scripts/prefabs/merm.lua#L1140-L1150)

## 验证记录

- 源码审阅（2026-11-22，Steam build 26474873）覆盖 Brain 的安装与调度、节点优先级和候选条件、白天回屋链及形态差异。
- 未覆盖守卫和木乃伊的完整行为树、协作节点的全部工作目标、祭品盘的招募计时及回屋并发时的实际表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
