---
title: "鱼人状态图（SGmerm）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "定位鱼人的攻击命中帧、受击打断、工作与变形状态，以及普通鱼人、守卫和鱼人尸体的接入差异。"
aliases: ["SGmerm", "鱼人状态图", "鱼人攻击命中帧", "鱼人守卫三连击", "鱼人守卫后跳"]
tags: ["state-machine", "actions", "event"]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGmerm.lua", "stategraphs/SGhound.lua", "stategraphs/commonstates.lua", "stategraph.lua", "prefabs/merm.lua", "prefabs/merm_fx.lua", "prefabs/mermking.lua", "prefabs/mermhouse.lua", "prefabs/mermking_gear_buffs.lua", "prefabs/corpses_defs.lua", "prefabs/corpses.lua", "components/combat.lua", "components/attackdodger.lua", "behaviours/chaseandattack.lua", "brains/mermbrain.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人状态图（SGmerm）

返回：[[index/reference/stategraphs/index]]

## 快速判断

- **适用宿主。** `prefabs/merm.lua` 的主模拟工厂给普通鱼人和鱼人守卫各三种注册安装 `SGmerm`，分别使用 [[reference/mechanisms/ai/mermbrain|普通鱼人 Brain]] 和 `mermguardbrain`。图的内部名为 `merm`，从 `init` 进入 `idle`，设了 `is_corpse` 的尸体进 `corpse_idle`。鱼人王的工厂另装 `SGmermking`。 [主模拟边界](../../../raw/current/scripts/prefabs/merm.lua#L1079-L1082) · [两个安装点](../../../raw/current/scripts/prefabs/merm.lua#L1290-L1307) · [普通鱼人安装](../../../raw/current/scripts/prefabs/merm.lua#L1461-L1474) · [六种注册](../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780) · [图定义](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1391-L1393) · [初始状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919) · [鱼人王安装](../../../raw/current/scripts/prefabs/mermking.lua#L626)
- **从哪里查。** 追击、取工具和回屋的候选条件在 Brain。进入状态后的动作时机在 SG，战斗伤害、建筑供给和入屋各由自己的消费者结算。 [追击与取用](../../../raw/current/scripts/brains/mermbrain.lua#L443-L454) · [攻击时间线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L993-L1024) · [取用时间线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L620-L645) · [回屋动作](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1336)
- **修改边界。** `busy`、`hit`、`jumping` 是状态标签，`guard`、`shadowminion`、`lunarminion` 是实体标签。图级事件处理在当前状态未消费该事件时运行。换状态会先执行旧状态的 `onexit`，再重建状态数据与时间线。 [事件与变体分派](../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L122) · [事件分派](../../../raw/current/scripts/stategraph.lua#L463-L470) · [状态重建](../../../raw/current/scripts/stategraph.lua#L529-L557) · [时间线初始化](../../../raw/current/scripts/stategraph.lua#L579-L591)

## 关键流程

### 主要状态组

| 需求 | 入口与状态 | 执行点 |
|---|---|---|
| 移动、睡醒与落水 | `locomote` 按移动意图切到公共 helper 生成的 `walk_start`／`run_start`、循环或停止状态。木乃伊走 `hn_walk_start`／`hn_run_start` 等专用分支。 | 公共 helper 还接入 `sleep`／`sleeping`／`wake`、冻结、电击、击退、登船跳跃、沉水与坠落。 [移动分派](../../../raw/current/scripts/stategraphs/SGmerm.lua#L84-L104) · [木乃伊移动](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1100-L1234) · [公共状态接线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1313-L1343) · [睡眠状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1203-L1246) · [跳跃入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L791-L815) |
| 战斗与硬直 | `doattack` 分派到 `attack`、`tri_attack`、`hn_attack`，`attacked` 可分派到 `hit`／`hit_shadow`，`attackdodged` 触发 `dodge_attack`。 | 攻击的尝试、命中判定和受击反应各有条件，见下节。 [战斗事件](../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L83) · [受击与后跳入口](../../../raw/current/scripts/stategraphs/SGmerm.lua#L105-L122) |
| 采集与设施取用 | `CHOP`、`MINE`、`DIG` 按手部物品是否有 `tool` 组件选 `use_tool` 或原有动作状态。`TILL` 直接映射到 `use_tool`，`HAMMER` → `hammer`，`MARK` → `chop`。 | `use_tool` 第 14 帧对符合条件的 `workable` 目标执行 `WorkedBy`、记工具使用，再调 `PerformBufferedAction()`。`merm_use_building` 在存活、非 `busy` 时进 `use_building`，第 13 帧确认记录的目标仍有效后调用 `OnSupply(inst)`。 [动作映射](../../../raw/current/scripts/stategraphs/SGmerm.lua#L29-L51) · [工作状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L574-L616) · [设施门禁](../../../raw/current/scripts/stategraphs/SGmerm.lua#L182-L186) · [设施状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L621-L644) · [[reference/prefabs/merm-supply-structures|工具棚和军械库供给]] |
| 吃食、拾取与回屋 | `EAT` → `eat`，`PICKUP` → `pickup`，`GOHOME` → `gohome`。 | 第 10、10、4 帧分别尝试执行缓冲动作。`eat` 在执行后用进状态时保留的物品做月亮转化检测，检测与缓冲动作返回值分开。若保留的物品带 `moonglass_piece`，宿主发起活体转化并移除碎片。 [动作映射](../../../raw/current/scripts/stategraphs/SGmerm.lua#L41-L51) · [进食时间线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L475-L506) · [转化检测](../../../raw/current/scripts/prefabs/merm.lua#L869-L874) · [公共动作接线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1336-L1344) · [执行 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L517) |
| 王座与变形 | `onarrivedatthrone` 根据王位管理器和坐姿进入 `sitdown`、`getup` 或 `transform_to_king`。`mutated`／`demutated` 切到 `lunar_transform`／`lunar_revert`。 | 王位变身的 `animover` 向世界发送 `oncandidatekingarrived`。月亮变形两态交替显示新旧 build，在退出时恢复新实体自己的 build。 [到王座分派](../../../raw/current/scripts/stategraphs/SGmerm.lua#L124-L158) · [王位变身](../../../raw/current/scripts/stategraphs/SGmerm.lua#L333-L357) · [月亮转化表现](../../../raw/current/scripts/stategraphs/SGmerm.lua#L916-L989) · [[reference/components/mermkingmanager|王位与候选管理]] |
| 死亡与尸体 | 公共死亡事件通常转入 `death`。宿主寄生死亡且存在管理器时，动画结束交给管理器复活。普通路径进 `corpse` 后尝试换成独立的 `mermcorpse`。 | 独立尸体也安装本图。它由尸体工厂使用 `corpse_idle`，能走 helper 生成的 `corpse_prerift_mutate`，变异个体走 `corpse_prerift_mutate_pst`。 [死亡分派](../../../raw/current/scripts/stategraphs/commonstates.lua#L372-L385) · [死亡状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1060-L1094) · [尸体替换及回退](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2603) · [尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L442-L449) · [尸体装图](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [变异 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L2657-L2744) |

### 普通攻击从追击到命中

1. **尝试。** 普通鱼人的 `ChaseAndAttack` 读取 `combat.target`，在追击中调用 `combat:TryAttack()`。已有 `attack` 标签时可直接返回 true。新尝试通过目标有效性、冷却、当前状态和攻击距离检查后，调用 `PushEvent("doattack", ...)` 并返回 true。此时 SG 事件入队，尚待图处理。 [追击节点](../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L102) · [战斗检查](../../../raw/current/scripts/components/combat.lua#L780-L795) · [TryAttack](../../../raw/current/scripts/components/combat.lua#L829-L843) · [事件入队](../../../raw/current/scripts/entityscript.lua#L1330-L1348) · [队列处理](../../../raw/current/scripts/stategraph.lua#L473-L487)
2. **开招。** 图级 `doattack` 处理排队事件时仍可拒绝。它要求健康组件存在且未死亡。非 `busy` 可进攻击，`busy` 时则要求 `hit` 且无 `electrocute`／`shadow_hit`。普通 `attack` 停止移动、播放 `atk`，并在进入时通过 `StartAttack()` 重启冷却。 [事件门禁](../../../raw/current/scripts/stategraphs/SGmerm.lua#L75-L83) · [进状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L993-L1006) · [开始冷却](../../../raw/current/scripts/components/combat.lua#L763-L768)
3. **出手与结算。** 从进 `attack` 起第 13 帧调用无参数的 `DoAttack()`，读取当时的 `combat.target` 和武器。`doattack` 没有转交事件的 target，时间线也不读 `statemem.target`。猎犬则在进入 `attack` 时保存事件目标，第 16 帧把保存值传给 `DoAttack`。两张图的出手还须经过当时的 `CanHitTarget` 判定，包括目标有效性、可被攻击资格、命中距离和适用的命中角度。近战命中后由对方 `combat` 接收伤害结算。 [鱼人时间线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L993-L1024) · [猎犬入口](../../../raw/current/scripts/stategraphs/SGhound.lua#L41-L47) · [猎犬时间线](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L238) · [命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1098) · [目标、兵器与未命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154) · [近战结算](../../../raw/current/scripts/components/combat.lua#L1195-L1218) · [[reference/stategraphs/SGhound#攻击从尝试到结算|猎犬攻击流程]]
4. **打断与退出。** `attacked` 先尝试电击。普通硬直须通过 `HitRecoveryDelay`，且当前非 `busy` 或带 `caninterrupt`／`frozen`。`MERM_MAX_STUN_LOCKS = 2` 是 helper 传入值，实际限制还取决于攻击类型和恢复窗口。普通 `attack` 的标签挡住普通硬直，死亡有独立分派。若在第 13 帧前实际切出，旧态的出手事件停止，已经启动的冷却仍按 `combat` 计时。正常播完攻击动画后回 `idle`。 [死亡入口](../../../raw/current/scripts/stategraphs/SGmerm.lua#L64-L73) · [受击顺序](../../../raw/current/scripts/stategraphs/SGmerm.lua#L105-L117) · [硬直 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L93-L142) · [硬直传入值](../../../raw/current/scripts/tuning.lua#L4718) · [冷却窗口](../../../raw/current/scripts/components/combat.lua#L126-L132) · [状态时间线重建](../../../raw/current/scripts/stategraph.lua#L579-L591) · [攻击结束](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1008-L1024)

### 守卫、木乃伊与暗影鱼人的战斗差异

- **守卫三连击。** 守卫工厂提供 `CanTripleAttack`，要求三叉戟增益并以当前领主作幸运判定，基础投掷参数为 `0.33`。进 `tri_attack` 后挂本次连击倍率 `0.5`，增益本身还有独立的 `1.05` 修正。第 12、18、31 帧依次尝试 `DoAttack()`，每次用当时目标重新判定。第 43 帧移除 `busy` 和 `attack`，离开状态时清理本次连击倍率。 [守卫判定](../../../raw/current/scripts/prefabs/merm.lua#L1254-L1259) · [守卫工厂](../../../raw/current/scripts/prefabs/merm.lua#L1290-L1304) · [连击参数](../../../raw/current/scripts/tuning.lua#L8367-L8368) · [增益倍率](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L54-L64) · [连击状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L726-L775) · [当时目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- **守卫后跳。** 王冠增益给带 `mermguard` 的非玩家目标装 `attackdodger`，冷却 10 秒，增益结束时移除组件。受击方有生命组件、有普通伤害值、未重定向伤害且攻击者未被受击方装备时，`combat` 才尝试闪避。通过组件判定时归零本次普通伤害、清空特殊伤害数据，并由组件回调发 `attackdodged`。SG 后跳在第 6 帧开始速度覆盖并关闭角色碰撞，第 16 帧复原，帧间离开状态由 `onexit` 补清理。动画处理与组件冷却分开。 [王冠接入与拆除](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L66-L80) · [冷却参数](../../../raw/current/scripts/tuning.lua#L8369) · [受击门禁与结算](../../../raw/current/scripts/components/combat.lua#L607-L622) · [组件判定与冷却](../../../raw/current/scripts/components/attackdodger.lua#L30-L46) · [SG 接收](../../../raw/current/scripts/stategraphs/SGmerm.lua#L118-L122) · [后跳时间线与清理](../../../raw/current/scripts/stategraphs/SGmerm.lua#L777-L837)
- **木乃伊扑击。** 鱼人屋回调可让普通鱼人换上木乃伊 Brain、外观并设 `inst.mummy`。该标记在图中优先选 `hn_attack`。扑击在状态第 12 帧尝试命中，第 17 帧清速度覆盖并去掉 `jumping`，后摇再加上 `caninterrupt`。若提前离开仍带 `jumping` 的状态，`onexit` 负责停下。 [鱼人屋](../../../raw/current/scripts/prefabs/mermhouse.lua#L134-L139) · [木乃伊切换](../../../raw/current/scripts/prefabs/merm.lua#L1343-L1364) · [状态选择](../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L58) · [扑击状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1237-L1309) · [[reference/prefabs/mermhouse|鱼人屋与木乃伊住户]]
- **暗影受击。** `shadowminion` 进 `hit_shadow` 后消失，在第 12 帧或先到的 `animover` 检查领主。无领主时移除。有领主时最多随机尝试四次，找到首个可通行落点就传送并结束搜索。四次均失败则留在原地。两种寻点结果都进 `appear`，随后回 `idle`。领主回调也能直接进 `hit_shadow`，而暗影体出生则从 `shadowmerm_spawn` 进入带运动覆盖的 `shadow_spawn`，退出时恢复碰撞与速度处理。 [受击选择](../../../raw/current/scripts/stategraphs/SGmerm.lua#L60-L62) · [暗影受击与重现](../../../raw/current/scripts/stategraphs/SGmerm.lua#L840-L912) · [失去领主](../../../raw/current/scripts/prefabs/merm.lua#L1577-L1582) · [出生事件来源](../../../raw/current/scripts/prefabs/merm.lua#L681-L708) · [出生状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L647-L688)
- **月亮受击。** `hit` 时间线起点对带 `lunarminion` 的变体调用 `DoThorns()`。生成的棘刺在主模拟扩圈，对通过距离、目标与同盟检查的对象调用 `combat:GetAttacked`。每个合格目标在同次效果中最多结算一次。若 `attack` 的门禁挡住普通受击硬直，该次受击没有进入 `hit`，因而没有触发这条棘刺链。 [受击门禁](../../../raw/current/scripts/stategraphs/SGmerm.lua#L105-L117) · [受击状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1027-L1057) · [棘刺生成](../../../raw/current/scripts/prefabs/merm.lua#L789-L795) · [扩圈、过滤与伤害](../../../raw/current/scripts/prefabs/merm_fx.lua#L6-L74) · [主模拟接入](../../../raw/current/scripts/prefabs/merm_fx.lua#L98-L114) · [棘刺注册](../../../raw/current/scripts/prefabs/merm_fx.lua#L145)

## 常见陷阱与限制

- **先辨别看到的是哪种闪避。** 普通鱼人在攻击冷却时可由 Brain 选 `RunAway` 拉开距离。图中的 `dodge_attack` 则由实际 `attackdodged` 事件驱动，闪避的伤害结果在进状态前已经由战斗组件处理。 [Brain 行为](../../../raw/current/scripts/brains/mermbrain.lua#L451-L454) · [受击结算](../../../raw/current/scripts/components/combat.lua#L615-L622) · [SG 入口](../../../raw/current/scripts/stategraphs/SGmerm.lua#L118-L122)
- **查形态替换时先定位新实体。** 活体月亮转化与回转由 Prefab 先生成对应注册，接转健康与库存、领主、住处和目标，再向新实体发事件、移除旧实体。尸体变异的入口是尸体状态 helper。 [活体换形](../../../raw/current/scripts/prefabs/merm.lua#L797-L867) · [尸体变异接线](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1348-L1389)

## 验证记录

- 源码审阅（2026-11-22，Steam build 26474873）覆盖实际宿主、动作与事件分派、普通攻击结算、主要状态组与列出的形态分支。
- 未覆盖全部公共 helper、鱼人王自身的状态图、尸体变异的世界条件及完整伤害公式。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
