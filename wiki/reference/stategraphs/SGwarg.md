---
title: "座狼状态图（SGwarg）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "按状态组查座狼的普通攻击取目标与命中帧、嚎叫召唤、姜饼糖霜、啃尸、留尸及同图变体。"
aliases: ["SGwarg", "座狼状态图", "座狼攻击帧", "座狼嚎叫", "姜饼座狼糖霜"]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGwarg.lua", "stategraphs/SGhound.lua", "stategraphs/commonstates.lua", "stategraph.lua", "entityscript.lua", "prefabs/warg.lua", "prefabs/warglet.lua", "prefabs/warg_gooicing.lua", "prefabs/houndwhistle.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "components/combat.lua", "components/health.lua", "components/corpsepersistmanager.lua", "components/pinnable.lua", "brains/wargbrain.lua", "brains/houndbrain.lua", "componentutil.lua", "physics.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 座狼状态图（SGwarg）

## 快速判断

- [[reference/prefabs/warg|座狼、姜饼座狼]]及同厂黏土、附身变体在主模拟加载 `SGwarg`。图内部名为 `warg`，默认 `init`；活体通常先去 `idle`，姜饼和黏土构造随后分别切入 `gingerbread_intro` 和 `statue`，共享图的 `wargcorpse` 由 `init` 进入 `corpse_idle`。[活体装配](../../../raw/current/scripts/prefabs/warg.lua#L1041-L1112)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L195-L211)、[尸体设置](../../../raw/current/scripts/prefabs/corpses.lua#L679-L691)、[尸体安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)、[默认状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1418-L1420)、[初态 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- [[reference/mechanisms/ai/wargbrain|座狼行为树]]决定何时尝试召唤、啃尸和追战，状态图决定是否接住事件和何时执行。青年座狼共用 Brain，实际加载 [[reference/stategraphs/SGhound|SGhound]]。[行为树分支](../../../raw/current/scripts/brains/wargbrain.lua#L59-L125)、[状态图事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L138-L213)、[青年座狼宿主](../../../raw/current/scripts/prefabs/warglet.lua#L324-L347)
- 普通攻击在 `attack` 第 11 帧读取当时的战斗目标。嚎叫用 `TimeEvent(10 * FRAMES)` 检查召唤条件，姜饼投射每一发单独落地结算。状态时间线从入态起计时，`FrameEvent(n)` 也换算为 `TimeEvent(n * FRAMES)`。跨状态时另标明动画已推进的帧数。[近战](../../../raw/current/scripts/stategraphs/SGwarg.lua#L420-L459)、[嚎叫](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L652)、[投射](../../../raw/current/scripts/stategraphs/SGwarg.lua#L655-L692)、[帧事件换算](../../../raw/current/scripts/stategraph.lua#L183-L195)、[入态计时](../../../raw/current/scripts/stategraph.lua#L579-L591)、[时间线执行](../../../raw/current/scripts/stategraph.lua#L661-L693)

## 关键流程

### 状态组速查

| 查什么 | 入口与状态 |
|---|---|
| 攻击、受击与控制 | `doattack` → `ChooseAttack` → `attack`、`attack_icing` 或 `flamethrower_pre`。受击先试触电，普通受击再查 `busy`、`caninterrupt`、`frozen` 和受击恢复；`hit` 有自己的攻击排队。[事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[事件门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L138-L174)、[触电门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L282-L297)、[受击状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L294-L336) |
| 跑动、睡醒与冻结 | 图注册公共 locomote、sleep／wake、freeze 事件，加入跑动、睡眠扩展及冻结状态。入睡回调将暂存的 `dohowl` 和 `dostagger` 清掉。[全图注册](../../../raw/current/scripts/stategraphs/SGwarg.lua#L138-L145)、[状态 helper](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1293-L1342) |
| 召唤与伪装揭露 | `dohowl` 或 `spawn_shake` → `howl`，`heardwhistle` 也可触发带次数的嚎叫。[嚎叫事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L166-L192)、[揭露](../../../raw/current/scripts/stategraphs/SGwarg.lua#L339-L365)、[嚎叫](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L652) |
| 入场和啃尸 | 姜饼入场为 `gingerbread_intro`；普通啃尸从 `chomp` 进入 `chomp_pre` 或衔接 `chomp_pre_from_loop`。[入场](../../../raw/current/scripts/stategraphs/SGwarg.lua#L694-L728)、[啃尸事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L194-L202)、[啃尸状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L463-L591) |
| 同图变体 | 黏土用 `statue`、`reanimatestatue`、`transformstatue`；附身用 `flamethrower_*` 和 `stagger_*`。`gingerbread`、`lunar_aligned`、`clay` 是实体标签，`intro_state`、`busy`、`statue` 等用于 `sg:HasStateTag`。[变体标签与记忆](../../../raw/current/scripts/prefabs/warg.lua#L827-L856)、[图内雕像状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L730-L848)、[喷焰与踉跄](../../../raw/current/scripts/stategraphs/SGwarg.lua#L852-L1282) |
| 死亡与留尸 | `death` 经公共 helper 转 `corpse`，符合留尸条件才接入尸体 Prefab 的 `corpse_idle`，随后可能进入月裂隙变异。[死亡状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L369-L415)、[留尸与变异 helper](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1284-L1292)、[月裂隙状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1386-L1416) |

### 普通攻击从尝试到结算

1. **尝试与门禁。** `combat:TryAttack` 已见 `attack` 标签时直接返回真，其余通过 `CanAttack` 才排入带 `target` 的 `doattack`。全图处理只在宿主未死亡且当前无 `busy` 时选择攻击。`hit` 的同名状态事件优先处理：无待执行踉跄时，若仍忙便暂存非空事件目标，第 9 帧按踉跄、嚎叫、暂存攻击的顺序处理；若已不忙则立即选择攻击。[攻击尝试](../../../raw/current/scripts/components/combat.lua#L780-L795)、[派发](../../../raw/current/scripts/components/combat.lua#L829-L843)、[事件排队](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[事件优先级](../../../raw/current/scripts/stategraph.lua#L264-L272)、[分发到全图](../../../raw/current/scripts/stategraph.lua#L463-L480)、[图内门禁和受击排队](../../../raw/current/scripts/stategraphs/SGwarg.lua#L161-L165)、[第 9 帧与状态事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L294-L336)
2. **入态与执行目标。** `ChooseAttack` 用事件目标或当时的 `combat.target`，再剔除无效实体，优先判断喷焰和糖霜条件，余下进 `attack`。普通 `attack` 停移动，面向有效的入态目标并临时保存它，仅当它仍等于当前战斗目标时调用 `StartAttack` 重开冷却。第 11 帧的 `combat:DoAttack()` 没有目标参数，从当时的 `combat.target` 取值。前摇中更换目标后，可能面向旧对象、实际对新对象尝试命中。[动作选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[入态与 11 帧](../../../raw/current/scripts/stategraphs/SGwarg.lua#L420-L440)、[启动冷却](../../../raw/current/scripts/components/combat.lua#L763-L768)、[执行时取值](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
3. **命中与打断。** 执行时仍须过 `CanHitTarget` 的有效性、可受击与距离检查，失败派 `onmissother`。普通受击由全图门禁处理，例如原版 `attack` 要到第 20 帧才允许普通打断，若第 20 帧已执行待处理的踉跄则立即切走；第 31 帧移除 `busy`。若冻结、死亡等合格事件在第 11 帧前已切走，原状态的这一执行帧不会继续。[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1098)、[落空分支](../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[全图门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L138-L160)、[攻击后半段](../../../raw/current/scripts/stategraphs/SGwarg.lua#L441-L459)、[切换状态](../../../raw/current/scripts/stategraph.lua#L529-L594)

### 普通嚎叫与口哨嚎叫

- `dohowl` 要求活体。当前没有 `busy` 时直接进 `howl`，带 `busy` 时暂存 `sg.mem.dohowl`。`idle`、`hit` 第 9 帧、`chomp_pst` 第 8 帧都可以消费暂存请求，进入 `howl` 时清除它。进入 `stagger_pre` 或执行入睡回调也会清除这项待办。`spawn_shake` 来自普通座狼伪装揭露，第 3 帧移除 `invisible`、`noattack`、`temp_invincible`，动画完成后走普通嚎叫。[请求与暂存](../../../raw/current/scripts/stategraphs/SGwarg.lua#L166-L174)、[空闲和受击](../../../raw/current/scripts/stategraphs/SGwarg.lua#L268-L328)、[揭露](../../../raw/current/scripts/stategraphs/SGwarg.lua#L339-L365)、[啃尸收尾](../../../raw/current/scripts/stategraphs/SGwarg.lua#L565-L589)、[嚎叫入口](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L603)、[踉跄入口](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1129-L1135)、[入睡](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1335-L1339)
- `howl` 入态停止物理移动并清 `dohowl`。入态计时达到 `10 * FRAMES` 时，时间事件仅在 `statemem.count == nil` 时调用 `SpawnHounds`。对成功返回的猎犬写入 `lastwasattackedtime`，令它在有战斗目标时须等约 4～6 秒才按该时间戳通过啃尸门槛，之后再次受击会改时间戳。成功数量及位置由 [[reference/prefabs/warg#索敌召唤与糖霜|座狼工厂与世界组件]] 决定。没有重复次数或次数剩 1 时，第 36 帧可先处理踉跄再加 `caninterrupt`，第 45 帧在可打断时移除 `busy`。[生成事件与收尾](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L634)、[座狼生成函数](../../../raw/current/scripts/prefabs/warg.lua#L717-L744)、[猎犬读取时间戳](../../../raw/current/scripts/brains/houndbrain.lua#L205-L214)、[更新受击时间](../../../raw/current/scripts/components/combat.lua#L574-L578)
- `houndwhistle` 的听见回调会先处理目标及有 `follower` 的听者，再延时派给座狼 `heardwhistle`。普通和姜饼座狼构造有 `leader`，口哨招募另需 `follower`。图的全局事件排除雕像、月阵营、死亡和已冻结状态。睡着则唤醒并清目标，其他可接收者视情况清乐手目标，未在嚎叫时进入 `howl`，传 `{count=2}`。[口哨入口](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L35)、[全图事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L175-L192)、[工厂组件期](../../../raw/current/scripts/prefabs/warg.lua#L923-L962)、[分支组件期](../../../raw/current/scripts/prefabs/warg.lua#L979-L1063)
- **嚎叫中收到口哨。** `SGwarg` 的状态内事件先把非月阵营宿主的 `count` 改成 2、移除 `caninterrupt` 并加 `busy`。口哨若在召唤时间事件前被处理，`count` 已有值，跳过本轮召唤。若召唤事件已执行，先前生成的猎犬会保留。这轮动画结束后进入 `count=1` 的嚎叫，仍跳过生成，播完回 `idle`。青年座狼在 [[reference/stategraphs/SGhound]] 以 `spawnhounds` 标记召唤嚎叫，口哨只改 `count`，原标记仍让 `FrameEvent(10)` 尝试生成。`animover` 也优先处理该标记，直接回 `idle`。[座狼的生成与连播](../../../raw/current/scripts/stategraphs/SGwarg.lua#L607-L652)、[状态与全图分发](../../../raw/current/scripts/stategraph.lua#L463-L471)、[青年座狼的嚎叫标记与处理](../../../raw/current/scripts/stategraphs/SGhound.lua#L640-L681)

### 姜饼入场与糖霜攻击

1. 构造时主动进 `gingerbread_intro`，该状态带 `intro_state`。动画结束时若战斗组件仍存在且无目标，就重播本状态，否则回 `idle`；行为树在这段优先站住。索敌回调在该标签生效时要求候选带 `character`。这个状态没有 `busy`，有效的 `doattack` 可以走全图切换。[工厂入口](../../../raw/current/scripts/prefabs/warg.lua#L1059-L1063)、[入场状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L694-L728)、[站立决策](../../../raw/current/scripts/brains/wargbrain.lua#L59-L65)、[索敌限定](../../../raw/current/scripts/prefabs/warg.lua#L169-L182)、[全图攻击门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L161-L165)
2. 在无喷焰优先分支的姜饼活体上，`ChooseAttack` 要求 `gingerbread` 且 `_next_goo_time` 缺失或严格小于当前时刻才选 `attack_icing`，其余用普通 `attack`。糖霜状态停移动、直接启动战斗冷却，从入态起第 14、17、26、33、42、49 帧依次调用 `LaunchGooIcing`。这项函数按座狼位置生成抛体并用 `Launch2` 发射；两者起点重合时物理 helper 另外随机选发射方向。每次投射将 `_next_goo_time` 重置到当前时刻加 10 秒。因此冷却从实际最后一次发射往后算；若切走则未执行的发射和对应冷却刷新不会发生。[选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[投射帧](../../../raw/current/scripts/stategraphs/SGwarg.lua#L655-L692)、[发射方法](../../../raw/current/scripts/prefabs/warg.lua#L548-L560)、[随机方向与抛物](../../../raw/current/scripts/physics.lua#L83-L110)、[冷却配置](../../../raw/current/scripts/tuning.lua#L5180-L5183)
3. `warg_gooicing` 在主模拟注册物理碰撞与落地检查。碰撞须有有效的 `_combat` 目标且无 `gingerbread` 标签，直接传该目标。落地则在半径 1.5 内查 `_combat`，另排除 `INLIMBO`、`fire`、`burnt`、`gingerbread`。两条链最终都要求有 `combat` 并排除有效的施放者。若对象有 `pinnable` 且无 `health` 或仍活着，就调用 `Stick`，并走粘附分支的溅射。`Stick` 要求可钉且可见，被它拒绝仍走该分支而不绕回伤害。其他带 `combat` 的合格目标走 `GetAttacked(caster, 20)`，合格目标缺失时只溅射。结算时移除抛体。[实例与回调](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L25-L68)、[主模拟注册](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L70-L114)、[半径与伤害配置](../../../raw/current/scripts/tuning.lua#L5180-L5183)、[实际粘附门槛](../../../raw/current/scripts/components/pinnable.lua#L110-L135)。粘附接入见 [[reference/components/pinnable]]。

### 啃尸的目标与咬下时点

`chomp` 需非空目标及活体宿主，正处 `chewing` 可直接接续，否则要等宿主不忙。首次 `chomp_pre` 过 1 帧后进入执行状态，接续则把动画跳到第 1 帧再进去。执行状态经过 11 帧（对应动画第 12 帧）对保留的尸体目标重验有效性和距离。通过才发 `chomped`，`amount=2`。尸体的 `OnChomped` 实际扣肉量至最低 0。若目标失效或离开范围，清缓存目标，结束时接 `chomp_pst`。通过检查时可进入 `chomp_loop`，等后续 Brain 请求再咬。[接收与门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L194-L202)、[动画及执行](../../../raw/current/scripts/stategraphs/SGwarg.lua#L463-L537)、[扣肉量](../../../raw/current/scripts/prefabs/corpses.lua#L212-L216)、[监听安装](../../../raw/current/scripts/prefabs/corpses.lua#L722-L731)

`SGwarg` 的 `chomp_loop` 同时带 `busy` 和 `caninterrupt`，`dohowl` 在这里仍记到 `sg.mem.dohowl`。从第 2 轮起，咀嚼超时遇到这项待办才提前进入 `chomp_pst`，收尾第 8 帧消费仍保留的请求并进入 `howl`。途中触发入睡回调或进入 `stagger_pre` 则清除待办。`SGhound` 的 `chomp_loop` 同样有这两个标签，其 `dohowl` 接受 `caninterrupt`，青年座狼此时可直接进入召唤嚎叫。[座狼的事件门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L166-L174)、[咀嚼轮次与收尾](../../../raw/current/scripts/stategraphs/SGwarg.lua#L539-L580)、[嚎叫入口](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L603)、[踉跄入口](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1129-L1135)、[入睡](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1335-L1339)、[猎犬图召唤参数](../../../raw/current/scripts/stategraphs/SGhound.lua#L15-L19)、[猎犬图事件门禁](../../../raw/current/scripts/stategraphs/SGhound.lua#L49-L58)、[猎犬图咀嚼标签](../../../raw/current/scripts/stategraphs/SGhound.lua#L494-L506)

### 死亡、留尸与变异入口

1. `health` 在生命越过零时先计算留尸结果，然后派发死亡事件。`PushEvent("death")` 先调实体监听器、再将 SG 事件排队，`PushEvent` 返回后 `health` 才写入 `is_corpsing`。`death` 入态停止移动、播放动画并调用 `DropDeathLoot`，按当时的 `is_corpsing` 直接掉落或存表。启用 `nocorpse` 的黏土、附身活体不具备留尸资格。其余先查 `forcecorpse`，普通燃烧中死亡会拦留尸，再由尸体保留管理器与变异条件决定。[死亡事件与时序](../../../raw/current/scripts/components/health.lua#L584-L610)、[事件排队](../../../raw/current/scripts/entityscript.lua#L1312-L1349)、[资格](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[留尸决策](../../../raw/current/scripts/componentutil.lua#L1546-L1561)、[保留管理器](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97)、[变体设置](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1054)、[死亡状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L369-L415)、[存表和落地](../../../raw/current/scripts/entityscript.lua#L2188-L2200)
2. 动画完成且 `is_corpsing` 为真就进 `corpse`，第 1 帧或 `forcecorpsereplace` 事件尝试替换。成功时共用的 `wargcorpse` 接手活体的 bank、build、位置与战利品，重新读取 `init` 进 `corpse_idle`；失败分支移除碰撞并安排消退。尸体名字根据已复制的 build 映射回普通／姜饼名称。[死亡动画完成处理](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)、[替换时钟与失败](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2586)、[替换及继承](../../../raw/current/scripts/componentutil.lua#L1563-L1603)、[尸体名映射](../../../raw/current/scripts/prefabs/corpses_defs.lua#L64-L68)、[实际名称消费者](../../../raw/current/scripts/prefabs/corpses.lua#L60-L63)
3. 普通、姜饼座狼在活体侧指定 `SPAWN_MUTATED_WARG`，实际裂隙变异还查变异状态支持、裂隙、水面、燃烧和滚骰等条件。`wargcorpse` 裂隙变体配置选择 `mutatedwarg`。获准进入 Gestalt 尸体分支时尝试生成月灵，并叫尸体结算携带的战利品。已存列表经处理并调用 `DropLoot` 后就会清空，即使处理后没有剩余条目。动画结束再次触发同一入口时，已无这张表可掉。持久化且清醒的尸体可经 `corpse_lunarrift_mutate_pre` 等 3 秒转入动画，动画结束再创建附身座狼并移除旧尸体；持久化但休眠的分支使用直接替换。[装配](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1054)、[资格及滚骰](../../../raw/current/scripts/componentutil.lua#L1477-L1481)、[实际条件](../../../raw/current/scripts/componentutil.lua#L1525-L1544)、[尸体变体](../../../raw/current/scripts/prefabs/corpses_defs.lua#L195-L211)、[月灵及战利品入口](../../../raw/current/scripts/prefabs/corpses.lua#L371-L377)、[战利品处理与清空](../../../raw/current/scripts/prefabs/corpses.lua#L468-L496)、[清醒与休眠](../../../raw/current/scripts/prefabs/corpses.lua#L243-L267)、[公共变异状态时钟](../../../raw/current/scripts/stategraphs/commonstates.lua#L2747-L2822)

### 黏土与附身的专属状态入口

- 黏土起步为雕像，状态 helper 改障碍物理、加 `notarget`、设无敌。`reanimate` 转复活演出，退出会恢复角色碰撞与目标能力并尝试设传入目标。`becomestatue` 要求不忙、未死才进入石化演出。姜饼与黏土把共享图的 `sg.mem.noelectrocute` 设真，阻止公共受电跳转。实体的 `electricdamageimmune` 另用于电伤判断。[雕像 helper](../../../raw/current/scripts/stategraphs/SGwarg.lua#L235-L264)、[石化门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L204-L209)、[演出与恢复](../../../raw/current/scripts/stategraphs/SGwarg.lua#L730-L848)、[变体标记](../../../raw/current/scripts/prefabs/warg.lua#L838-L846)、[图内禁用](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1051)、[触电资格](../../../raw/current/scripts/componentutil.lua#L997-L1001)、[电伤免疫判断](../../../raw/current/scripts/componentutil.lua#L22-L24)
- 附身由工厂装 `canflamethrower` 与 `flamethrower_cd`，攻击选择在能力开启、计时器不存在时优先进 `flamethrower_pre`。前摇切八面、暂改近战默认伤害，喷焰循环另重设计时器。在循环受位面伤害会登记 `dostagger`，再次受位面伤害且超过首次登记后的 0.3 秒可切到 `hit`；受电还有单独优先入口。异常离开喷焰循环时恢复六面、基础伤害并停循环声音。喷焰通路和产物详见 [[reference/prefabs/warg_mutated_breath_fx]]。[能力装配](../../../raw/current/scripts/prefabs/warg.lua#L989-L1016)、[喷焰选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[前摇与默认伤害](../../../raw/current/scripts/stategraphs/SGwarg.lua#L852-L895)、[循环计时器](../../../raw/current/scripts/stategraphs/SGwarg.lua#L944-L963)、[循环受击与退出](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1036-L1078)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码审阅，核对宿主、事件分发、命中取值、嚎叫生成、糖霜落点和死亡留尸的状态链。
- 覆盖范围。黏土、附身就分流和主要状态差异取证，其完整演出、生成管理和旧档恢复未展开。
- 游戏运行。未运行游戏验证状态切换和动作结果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
