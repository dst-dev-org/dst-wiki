---
title: 沃尔夫冈技能树
created: 2026-12-01
updated: 2026-12-20
type: mechanism
summary: 按沃尔夫冈节点查工具工作暴击、健身房自动举重与体格超限、训练哨、投掷伤害、武器位面加值与阵营亲和。
aliases: [沃尔夫冈技能树, skilltree_wolfgang, 杂务锻炼, 健身房精通, 沃尔夫冈教练, 练腿日, 哑铃开发者, 重击手, 突破极限, 威力武器]
tags: [mechanism, data, callback, tuning, recipe]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_wolfgang.lua, prefabs/skilltree_defs.lua, skilltreedata.lua, widgets/redux/skilltreebuilder.lua, components/skilltreeupdater.lua, prefabs/wolfgang.lua, tuning.lua, languages/chinese_s.po, componentutil.lua, actions.lua, components/workmultiplier.lua, prefabs/player_common.lua, prefabs/player_classified.lua, components/playeractionpicker.lua, components/playercontroller.lua, entityscript.lua, stategraphs/SGwilson_client.lua, stategraphs/SGwilson_gymstates.lua, components/mightygym.lua, components/mightiness.lua, recipes.lua, components/builder.lua, components/builder_replica.lua, prefabs/wolfgang_whistle.lua, components/coach.lua, components/playerspeedmult.lua, prefabs/dumbbells.lua, components/planardamage.lua, components/spdamageutil.lua, components/weapon.lua, components/combat.lua, components/damagetypebonus.lua, components/damagetyperesist.lua, prefabs/stalker.lua, prefabs/alterguardian_phase3.lua, networkclientrpc.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃尔夫冈技能树

## 快速判断

- 角色节点由 `prefabs/skilltree_wolfgang.lua` 的 `BuildSkillsData` 返回，经公共注册器登记。基础值、固有三态及动作入口见 [[reference/prefabs/wolfgang|沃尔夫冈]]。[注册入口](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L289-L308) [分组](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L10-L16) [返回结构](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L560-L568)
- 根技能可直接分点；箭头表示前置，`locks` 列表要求相应锁同时开放。开放只推进界面的可学判定，选择真正生效后才由主模拟执行节点的 `onactivate`；撤销走 `ondeactivate`，静默更新选择跳过回调。树节点的 `tags` 用于技能计数，`inst:AddTag` 才写入游戏实体标签。[节点关系](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L32-L77) [技能标签计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [面板可学判定](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L679-L701) [激活分派](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L108) [撤销分派](../../../raw/current/scripts/components/skilltreeupdater.lua#L115-L154)

## 关键接口

### 杂务锻炼

`wolfgang_critwork_1` → `wolfgang_critwork_2` → `wolfgang_critwork_3`。沃尔夫冈装配 `SpecialWorkMultiplierFn`；工具动作在算出工作量并检查反震后调用它。无反震、工作量非零且处于强壮时取最高已学档，实际送给 `TryLuckRoll` 的是 `1 - TUNING 值`。零幸运时，未点及一／二／三档约为 1%／5%／10%／15%；正幸运再经 `CriticalStrike` 公式加成。成功把此次工作量替换为 `99999` 并触发声音事件，未成功保留原工作量。要调频率改对应档的调值，或修改角色回调的取档及判定条件。[技能节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L28-L61) [界面称呼](../../../raw/current/scripts/languages/chinese_s.po#L371200-L371202) [回调接线](../../../raw/current/scripts/prefabs/wolfgang.lua#L677) [动作结算](../../../raw/current/scripts/actions.lua#L1704-L1735) [回退原值](../../../raw/current/scripts/components/workmultiplier.lua#L27-L33) [取档与结算](../../../raw/current/scripts/prefabs/wolfgang.lua#L185-L201) [未点配置](../../../raw/current/scripts/tuning.lua#L6532) [技能配置](../../../raw/current/scripts/tuning.lua#L7154-L7156) [幸运加值公式](../../../raw/current/scripts/componentutil.lua#L2078-L2082) [暴击公式选择](../../../raw/current/scripts/componentutil.lua#L2139) [掷骰](../../../raw/current/scripts/componentutil.lua#L2203-L2214) [判定](../../../raw/current/scripts/componentutil.lua#L2237-L2247)

### 训练

| 节点与前置 | 学习后实际变化 |
|---|---|
| `wolfgang_autogym`，根，健身房精通 | 本地玩家的 `updatebell` 在推进铃表前检查动作。配重档低于 4 时可自动提交普通成功，高档只等完美窗口；角色处于 busy 时不会得到成功动作。开启时本地手动左键、点选和动作键的举重分支让给自动提交，离场入口仍可用。[节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L66-L75) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371180-L371182) [铃表与自动提交](../../../raw/current/scripts/prefabs/wolfgang.lua#L312-L369) [节拍档门槛](../../../raw/current/scripts/tuning.lua#L6549-L6559) [本地更新与手动分支](../../../raw/current/scripts/prefabs/wolfgang.lua#L398-L476) |
| `wolfgang_normal_coach`，根，沃尔夫冈教练 | 解锁训练哨配方并增删 `wolfgang_coach` 实体标签。标签使普通形态下的哨子回调可以调用 `coach:Enable()`／`Disable()`；失活本身只去资格标签，显式停止用组件入口。增益清理见 [[reference/prefabs/wolfgang#鼓舞增益的宿主与清理|鼓舞增益的宿主与清理]]。[节点与回调](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L77-L91) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371190-L371192) [配方](../../../raw/current/scripts/recipes.lua#L264) [哨子门槛](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L12-L38) [组件开关](../../../raw/current/scripts/components/coach.lua#L8-L18) |
| `wolfgang_normal_speed`，需教练节点，练腿日 | 技能激活／撤销和形态变化都重算。`RecalculateMightySpeed` 只在节点已点且形态是普通时设置 `playerspeedmult` 的 `wolfgang_normal_speed` 来源 ×1.1，其他情况移除来源。组件在主模拟写倍率并同步。[节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L93-L104) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371360-L371362) [加速与撤销](../../../raw/current/scripts/prefabs/wolfgang.lua#L164-L179) [倍率](../../../raw/current/scripts/tuning.lua#L7178) [同步](../../../raw/current/scripts/components/playerspeedmult.lua#L127-L142) [速度应用](../../../raw/current/scripts/components/playerspeedmult.lua#L178-L198) |
| `wolfgang_dumbbell_crafting`，根，哑铃开发者 | `dumbbell_heat`、`dumbbell_redgem`、`dumbbell_bluegem` 配方用 `builder_skill`；基础四种哑铃和健身房配方用 `strongman`。正常制作资格由主模拟和副本分别查询。[节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L106-L119) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371230-L371232) [配方](../../../raw/current/scripts/recipes.lua#L253-L264) [服务端校验](../../../raw/current/scripts/components/builder.lua#L870-L880) [客户端校验](../../../raw/current/scripts/components/builder_replica.lua#L311-L316) |
| `wolfgang_dumbbell_throwing_1` → `_2`，需哑铃开发者，重击手 | 投掷落点的 `OnThrownHit` 在结算范围攻击时暂用带技能倍率的 `weapon.damage` 函数，结算后恢复。落地时按投掷者当时的技能取最高档 ×1.5 或 ×2，普通挥击沿用原武器数值。未点重击手的强壮形态已有投掷能力，哑铃穿戴和形态状态负责设置投掷组件。[节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L123-L144) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371240-L371242) [倍率](../../../raw/current/scripts/tuning.lua#L7158-L7159) [落地回调](../../../raw/current/scripts/prefabs/dumbbells.lua#L124-L172) [形态配置](../../../raw/current/scripts/prefabs/dumbbells.lua#L239-L265) |
| `wolfgang_overbuff_1` → `_5`，突破极限 | 各档激活把 `mightiness:GetOverMax()` 提至至少 10／20／30／40／50，并添加同节点名标签。普通正增量只能把未超限的体格加到 100；已超限时普通正增量保持当前值。健身房成功状态传 `fromgym=true` 才能在通常玩法里推到 110／120／130／140／150，达到当前上限后自动退出。只有一至五的激活回调；直接调用通用技能撤销接口不会同步降档、删标签或截断存量。[节点链与回调](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L146-L238) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371260-L371262) [档位](../../../raw/current/scripts/tuning.lua#L7180-L7184) [当前值限位](../../../raw/current/scripts/components/mightiness.lua#L194-L222) [完美结算与退出](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L129-L170) [普通结算与退出](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L179-L219) |

健身房的输入覆写随玩家实例安装。公共工厂的 `OnSetOwner` 给主模拟的玩家实例和非主模拟的本地玩家装配 `playeractionpicker`、`playercontroller`。两端的 `player_classified` 都监听配重档变化并通知所属角色，沃尔夫冈在共同初始化中接收事件，进场时由 `OnGymCheck` 写入覆写、离场清除。本地玩家按铃表选动作；`Startbell` 也仅为 `inst == ThePlayer` 的角色启动铃表更新。[组件装配](../../../raw/current/scripts/prefabs/player_common.lua#L1014-L1034) [共同初始化](../../../raw/current/scripts/prefabs/player_common.lua#L2538-L2540) [classified 监听](../../../raw/current/scripts/prefabs/player_classified.lua#L1236-L1240) [两端登记](../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1296) [配重与铃表事件](../../../raw/current/scripts/prefabs/player_classified.lua#L434-L445) [角色接线](../../../raw/current/scripts/prefabs/wolfgang.lua#L630-L641) [覆写启停](../../../raw/current/scripts/prefabs/wolfgang.lua#L542-L565) [本地铃表](../../../raw/current/scripts/prefabs/wolfgang.lua#L398-L405)

自动举重走本地控制器的 `DoAction`。主机本地玩家直接把动作交给主模拟。连入其他主机的玩家会为 `LeftClick` 准备发送回调：没有本地 `locomotor` 时挂 `non_preview_cb`；有本地 `locomotor` 时，挂载 `preview_cb` 和提交预测动作都要求 `CanLocomote()` 为真。预测暂停等情况可阻止本次预演，无预测回调只在缺少 `locomotor` 的分支接入。进入客户端的 `mighty_gym_lift` 后，`PerformPreviewBufferedAction` 调用 `RemoteBufferedAction`；该函数确认有 `player_classified` 且其控制器启用位为真，才执行预测发送回调。[自动提交](../../../raw/current/scripts/prefabs/wolfgang.lua#L343-L370) [预测门槛](../../../raw/current/scripts/components/playercontroller.lua#L763-L770) [控制器分派](../../../raw/current/scripts/components/playercontroller.lua#L4692-L4707) [客户端状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L6207-L6239) [预演调用](../../../raw/current/scripts/entityscript.lua#L1633-L1640) [发送回调](../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)

主模拟处理远端玩家的输入请求时，暂存 `CLIENT_REQUESTED_ACTION`，再用该玩家实例的覆写重新选动作。`inst ~= ThePlayer` 比较实例与本机玩家；三处覆写在远端请求路径上只接受普通成功、完美成功和失败三种举重结果。以自动提交的 `LeftClick` 为例，主模拟经过鼠标动作选择器调用左键覆写，清除暂存后比对请求和选出动作的编号，匹配才交给控制器执行。动作键与手柄点选请求分别进入各自的服务端选择路径。主模拟状态图另查当前设施是否有效，只有进入成功状态才取训练量并加体格。调节拍查 `CalcLiftAction`；调每次收益查 `mightygym:CalculateMightiness` 与 `TUNING.GYM_RATE`。[请求转交](../../../raw/current/scripts/networkclientrpc.lua#L95-L111) [左键重选与提交](../../../raw/current/scripts/components/playercontroller.lua#L4959-L5025) [鼠标选择](../../../raw/current/scripts/components/playeractionpicker.lua#L658-L659) [左键覆写调用](../../../raw/current/scripts/components/playeractionpicker.lua#L401-L407) [动作键重选](../../../raw/current/scripts/components/playercontroller.lua#L2339-L2351) [点选重选](../../../raw/current/scripts/components/playercontroller.lua#L991-L1018) [角色覆写](../../../raw/current/scripts/prefabs/wolfgang.lua#L430-L477) [主模拟状态分派](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L27-L53) [完美加点](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L132-L137) [普通加点](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L182-L187) [训练量](../../../raw/current/scripts/components/mightygym.lua#L262-L276) [三档数值](../../../raw/current/scripts/tuning.lua#L6592-L6597)

体格组件的存档保存当前点数；读档分支可直接取回原有超限值。已保存技能由技能更新器在校验选择后重放激活回调，再建立技能的额外上限。临时调整技能上限时应区分当前点数和 `SetOverMax` 写入的额外上限字段。[数值存读](../../../raw/current/scripts/components/mightiness.lua#L125-L134) [额外上限接口](../../../raw/current/scripts/components/mightiness.lua#L194-L222) [技能存档数据](../../../raw/current/scripts/components/skilltreeupdater.lua#L216-L223) [恢复技能](../../../raw/current/scripts/components/skilltreeupdater.lua#L250-L286)

### 威力武器

`wolfgang_planardamage_1` → `_5`。节点各加 5 位面伤害，共 5／10／15／20／25。主模拟的 `RecalculatePlanarDamage` 在节点增删、`HANDS` 槽穿卸与力量形态变化时调用。当前手持物须有 `planardamage`、其 `GetDamage()` 大于 0、没有 `magicweapon` 标签，同时角色须为强壮。加值写在**武器**上，来源为角色实例、键为 `wolfgang_planardamage`；离开形态或换手持物时，向原武器清除此来源。同持一件武器但撤销技能时，回调重新求和并写回同一来源。[节点](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L243-L314) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371310-L371312) [档值](../../../raw/current/scripts/tuning.lua#L7172-L7176) [穿卸与形态回调](../../../raw/current/scripts/prefabs/wolfgang.lua#L142-L179) [门槛与清理](../../../raw/current/scripts/prefabs/wolfgang.lua#L567-L594)

这里用组件当前伤害判断资格。`GetDamage()` 的公式是基伤 × 倍率 + 外部加值，因此变更武器的位面基伤时还要考虑已有加值和触发重算的时机。装备贡献由 `weapon:GetDamage` 的特殊伤害采集分支读取；强壮的常规伤害倍率留在 `Combat:CalcDamage` 的普通伤害分支。[组件计算与加值](../../../raw/current/scripts/components/planardamage.lua#L3-L19) [加值接口](../../../raw/current/scripts/components/planardamage.lua#L38-L47) [位面类型与采集](../../../raw/current/scripts/components/spdamageutil.lua#L22-L35) [采集循环](../../../raw/current/scripts/components/spdamageutil.lua#L52-L60) [武器出伤](../../../raw/current/scripts/components/weapon.lua#L94-L103) [战斗公式](../../../raw/current/scripts/components/combat.lua#L938-L963)

### 亲和

| 分支 | 首节点所需条件 | 激活和撤销 |
|---|---|---|
| `wolfgang_allegiance_shadow_1` → `_3`，暗影守卫 | 锁 1 查本地 `fuelweaver_killed == "1"`；锁 3 要求已点的 `lunar_favor` 节点为零。 | 第一档加入 `player_shadow_aligned`、对暗影来源 ×0.9 伤害抵抗及对月亮目标 ×1.1 输出。后两档使用不同键追加对月亮目标的乘数，三个档位累计为 ×1.1／×1.2／×1.3；撤销移除各节点自己的来源和第一档的实体标签。[锁](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L316-L333) [互斥](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L354-L371) [激活与撤销](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L392-L473) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371150-L371152) |
| `wolfgang_allegiance_lunar_1` → `_3`，月亮战略家 | 锁 2 查本地 `celestialchampion_killed == "1"`；锁 4 要求已点的 `shadow_favor` 节点为零。 | 第一档加入 `player_lunar_aligned`、对月亮来源 ×0.9 伤害抵抗、对暗影目标 ×1.1 输出。后两档让对暗影目标的累计倍率为 ×1.2／×1.3；按对应键撤销。[锁](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L335-L352) [互斥](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L373-L390) [激活与撤销](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L475-L556) [译名](../../../raw/current/scripts/languages/chinese_s.po#L371120-L371122) |

原版击败对应 Boss 后的成就 RPC 在客户端写入键。两条成就锁在只读检查中返回 `"question"`，而互斥锁仍检查已点标签；只有成就键、只有连线开放、或在只读面板看到锁状态都不会添加亲和标签。伤害修正由 `damagetypebonus` 读取目标标签、`damagetyperesist` 读取攻击者或武器标签；要改分档，先核对应阵营键和组成乘数。[燃料编织者](../../../raw/current/scripts/prefabs/stalker.lua#L1093) [天体英雄](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L341) [客户端写键](../../../raw/current/scripts/networkclientrpc.lua#L1500-L1502) [成就锁只读分支](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L316-L352) [技能数据校验](../../../raw/current/scripts/skilltreedata.lua#L415-L438) [比例](../../../raw/current/scripts/tuning.lua#L7161-L7170) [输出标签消费](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L57) [承伤标签消费](../../../raw/current/scripts/components/damagetyperesist.lua#L32-L41) [承伤计算](../../../raw/current/scripts/components/combat.lua#L644-L666)

## 验证记录

- 源码审阅：2026-12-01，Steam buildid 26797476。核验四组节点、各组实际消费者、技能标签与实体标签的差异、自动举重提交和体格结算、位面加值门槛、撤销、亲和锁及成就入口。
- 未覆盖：特殊模式中的技能可用性、专服与远端客户实测、超限技能被运行时撤销后另行重建的联机场景。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制]]。
