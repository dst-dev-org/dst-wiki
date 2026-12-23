---
title: 伍迪技能树
created: 2026-12-01
updated: 2026-12-20
type: mechanism
summary: 按诅咒、人类和亲和查伍迪技能的门槛与实际消费者，含变身值修正、互斥精通、腾飞失败与读档补装。
aliases: [伍迪技能树, skilltree_woodie, 变形计时, 拥抱诅咒, 海狸人精通, 鹿人精通, 鹅人精通, 尾击, 腾飞, 露西雕刻, 暗影牧人, 月亮叛徒]
tags: [mechanism, tuning, recipe, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_defs.lua, prefabs/skilltree_woodie.lua, prefabs/woodie.lua, prefabs/player_common_extensions.lua, tuning.lua, recipes.lua, actions.lua, componentutil.lua, components/hunger.lua, components/wereness.lua, components/wereeater.lua, components/groundpounder.lua, components/map.lua, components/attackdodger.lua, components/shadowsubmissive.lua, components/damagetypebonus.lua, components/damagetyperesist.lua, components/combat.lua, components/skilltreeupdater.lua, components/workable.lua, components/builder.lua, components/inventory.lua, prefabs/wereitems.lua, prefabs/leif.lua, prefabs/leif_idol.lua, prefabs/shadowcreature.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 伍迪技能树

## 快速判断

- `skilltree_defs` 按角色名加载 `skilltree_woodie`，注册诅咒（`curse`）、人类（`human`）和亲和（`allegiance`）三组。三种动物形态的基础能力和切换流程见[[reference/prefabs/woodie|伍迪本体]]。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L310) [分组](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L75-L85)
- 变形计时在速率重算时取当前技能档，角色正在移动或处于最高活动档才应用倍率。三种形态精通互斥。鹿人精通进入普通战斗动作链，海狸人和鹅人精通有专用右键动作与耗值时序。[减速条件](../../../raw/current/scripts/prefabs/woodie.lua#L633-L672) [专用动作选择](../../../raw/current/scripts/prefabs/woodie.lua#L257-L273) [状态分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1708-L1712) [专用动作简中名](../../../raw/current/scripts/languages/chinese_s.po#L2490-L2497)
- 形态先由角色读档恢复，已保存的技能在后续握手校验并重新激活。部分节点把已处于动物形态的补装写在自己的激活回调中。[角色预载](../../../raw/current/scripts/prefabs/woodie.lua#L1592-L1617) [握手](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1093-L1100) [回放](../../../raw/current/scripts/components/skilltreeupdater.lua#L250-L286)

## 关键接口

### 诅咒

| 节点与前置 | 实际变化与消费者 |
|---|---|
| 变形计时 I → II → III（`woodie_curse_weremeter_1/2/3`） | 每次重算时，`CalculateWerenessDrainRate` 按激活的 `weremeter` 标签数取时间倍率 1.2／1.4／1.8，且要求状态带 `moving` 或活动窗口为最高档。静止且窗口已衰为第二档时只保留形态原有减速；表的速率为 `-100 / t`。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L87-L113) [倍率](../../../raw/current/scripts/tuning.lua#L7103-L7109) [实际判定](../../../raw/current/scripts/prefabs/woodie.lua#L633-L673) |
| 拥抱诅咒（`woodie_curse_master`） | 锁要求激活技能中至少 6 个带 `curse`，节点本身挂 `cursemaster`。俗气雕像的生命和理智代价各改为 0，仍照常进食并触发变身。启用饥饿的模式下，人形回调先恢复饥饿消耗，再在 `weremode` 仍为动物编号时直接将饥饿设为上限的 0%，带 `cursemaster` 则设为 15%。即使饥饿此前暂停在满值，这一步也会覆盖它。[锁与标签](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L117-L138) [计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L118) [雕像代价](../../../raw/current/scripts/prefabs/wereitems.lua#L11-L17) [触发](../../../raw/current/scripts/components/wereeater.lua#L53-L81) [恢复门禁](../../../raw/current/scripts/prefabs/woodie.lua#L1208-L1214) [比例赋值](../../../raw/current/scripts/components/hunger.lua#L98-L107) [阈值](../../../raw/current/scripts/tuning.lua#L7120) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371500-L371502) |
| 海狸人 I → II → III（`woodie_curse_beaver_1/2/3`） | I 把每次采矿工作量从 0.5 乘至 1.25，II 把砍伐从 4 乘至 7.2，III 通过 `recoilimmune` 赋形态 `toughworker`，跳过普通 `workable` 的该类反弹门槛。三项都有形态已装好时的激活补接。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L142-L193) [倍率](../../../raw/current/scripts/tuning.lua#L7122-L7125) [挂载](../../../raw/current/scripts/prefabs/woodie.lua#L833-L855) [反弹门槛](../../../raw/current/scripts/components/workable.lua#L189-L206) |
| 鹿人 I → II → III（`woodie_curse_moose_1/2/3`） | I 把跑速乘 1.11，并将冲锋碰撞时写入的眩晕比例由 0.99 降至 0.15。II 在该形态增加每 5 秒 1.5 点生命的来源；III 进入持续冲锋状态 7 帧后可用远端移动态事件或本机摇杆取消，碰撞与边界仍由状态图先判。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L220-L257) [数值](../../../raw/current/scripts/tuning.lua#L7127-L7135) [跑速](../../../raw/current/scripts/prefabs/woodie.lua#L1172-L1188) [回血](../../../raw/current/scripts/prefabs/woodie.lua#L933-L951) [碰撞眩晕](../../../raw/current/scripts/prefabs/woodie.lua#L1552-L1565) [取消](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22274-L22325) |
| 鹅人 I → II → III（`woodie_curse_goose_1/2/3`） | I 把跑速乘 1.19，II 把鹅人固有防水从 0.7 改为 1。III 在鹅人装 `attackdodger`，闪避后冷却 5 秒。战斗组件在有生命组件、有伤害且本轮未转移伤害时尝试闪避，已装备在自己身上的攻击者被排除。成功则将普通伤害置 0 并清特殊伤害。离开形态移除组件并取消其冷却任务。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L293-L337) [防水](../../../raw/current/scripts/prefabs/woodie.lua#L1021-L1025) [防水常量](../../../raw/current/scripts/tuning.lua#L2962-L2964) [跑速](../../../raw/current/scripts/prefabs/woodie.lua#L1182-L1188) [数值](../../../raw/current/scripts/tuning.lua#L7140-L7141) [装卸](../../../raw/current/scripts/prefabs/woodie.lua#L923-L970) [闪避](../../../raw/current/scripts/components/combat.lua#L607-L622) [冷却](../../../raw/current/scripts/components/attackdodger.lua#L30-L54) |
| 三种精通（`woodie_curse_epic_beaver/moose/goose`） | 每一锁计本形态的 3 个普通技能，并要求另外两种形态的精通标签均未激活；基本三段技能可跨形态选。海狸人精通解锁尾击，鹿人精通换第三段连招并给形态加 15 位面防御，鹅人精通解锁腾飞。精通过程见下节。[海狸锁](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L195-L215) [鹿锁与位面防御](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L259-L288) [鹅锁](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L339-L359) [精通简中名](../../../raw/current/scripts/languages/chinese_s.po#L371430-L371452) [鹿防御值](../../../raw/current/scripts/tuning.lua#L7135) |

### 人类

| 节点与前置 | 实际变化与消费者 |
|---|---|
| 木工（`woodie_human_lucy_1`）→ 帽子雕刻（`_2`）或拐杖雕刻（`_3`） | 分别解锁三原木制木板的 `woodie_boards`、硬木帽和木手杖。对应 `builder_skill` 由制造组件查询；正常核料要求能找到至少一把露西斧，配方中的露西数量是 0，不消耗该斧。默认四原木木板配方有 `no_builder_tag="cancarveboards"`；木工激活后，技能变化、技能初始化及物品入出事件刷新此标签，查询涵盖主栏、活动物品、溢出及符合条件的打开容器，直接装备的手持斧未计入这段 `Has`。雕刻动画取斧皮肤另见[[reference/prefabs/lucy#皮肤|露西斧皮肤]]。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L363-L387) [雕刻配方](../../../raw/current/scripts/recipes.lua#L173-L175) [普通配方](../../../raw/current/scripts/recipes.lua#L459) [制作者条件](../../../raw/current/scripts/components/builder.lua#L869-L880) [材料检查](../../../raw/current/scripts/components/builder.lua#L918-L933) [库存查询](../../../raw/current/scripts/components/inventory.lua#L1507-L1549) [刷新](../../../raw/current/scripts/prefabs/woodie.lua#L1715-L1741) [事件接线](../../../raw/current/scripts/prefabs/woodie.lua#L1867-L1869) [物品简中名](../../../raw/current/scripts/languages/chinese_s.po#L354420-L354422) [硬木帽](../../../raw/current/scripts/languages/chinese_s.po#L355235-L355237) |
| 快速捡拾者 I → II → III（`woodie_human_quickpicker_1/2/3`） | 一级挂 `woodiequickpicker`，`PICK` 动作选中 `dowoodiefastpick` 时，主模拟按激活的 `quickpicker` 节点数取长动作等待时间 0.85／0.70／0.55 秒。目标带 `noquickpick` 时优先走普通长动作；骑乘另有优先分支，徒步中摇晃采集和原有快采可先于此技能分流。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L391-L420) [主模拟动作](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1113-L1150) [客户端动作](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L413-L448) [等待](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8127-L8136) [数值](../../../raw/current/scripts/tuning.lua#L7111-L7116) |
| 树精守卫伐木者 I → II → III（`woodie_human_treeguard_1/2/max`） | I、II 分别对目标的 `evergreens` 标签加一个 √2 伤害倍率，两层合为 2 倍。常青树精带此标签，计算按标签且未加人形门禁。III 解锁[[reference/prefabs/special-tree-planting|树精守卫雕像]]，点燃烧毁与投入燃料分别由物品回调处理。[节点及前置](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L424-L454) [修正来源](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L51-L67) [倍率](../../../raw/current/scripts/tuning.lua#L7118) [常青树精标签](../../../raw/current/scripts/prefabs/leif.lua#L112) [目标过滤](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L55) [配方](../../../raw/current/scripts/recipes.lua#L172) [雕像](../../../raw/current/scripts/prefabs/leif_idol.lua#L89-L124) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347460-L347462) |

### 亲和

| 节点 | 解锁与效果 |
|---|---|
| 暗影牧人（`woodie_allegiance_shadow`） | 至少 12 个技能、`fuelweaver_killed == "1"`、无月亮亲和。启用时挂 `player_shadow_aligned`，对暗影受伤倍率 0.9、对月亮攻击倍率 1.1；撤销按来源键移除。角色只在动物形态加 `inherentshadowdominance` 和 `shadowdominance`。切回人形或失去暗影亲和时清自身威慑来源，装备仍带支配组件则保留 `shadowdominance`。[条件与回调](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L458-L511) [成就锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L159-L181) [排他锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L231-L244) [形态接线](../../../raw/current/scripts/prefabs/woodie.lua#L1149-L1169) |
| 月亮叛徒（`woodie_allegiance_lunar`） | 至少 12 个技能、`celestialchampion_killed == "1"`、无暗影亲和。启用挂 `player_lunar_aligned`，对月亮受伤倍率 0.9、对暗影攻击倍率 1.1；撤销移除标签和倍率。满月处理有正值时仍可回满，计时仍吃满月倍率，进食变身照常。月亮标签只阻拦变身值为零时新建满月请求。[条件与回调](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L513-L553) [成就与排他锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L183-L228) [新建请求门禁](../../../raw/current/scripts/prefabs/woodie.lua#L707-L732) [满月倍率](../../../raw/current/scripts/prefabs/woodie.lua#L633-L639) |

战斗结算从目标标签取攻击倍率，从攻击者或武器标签取伤害抗性。带 `shadowsubmissive` 的生物可以在其受击回调中让攻击者暂时失去 `shadowdominance`，12 秒后有装备或固有来源才加回。暗影生物的索敌也分别处理支配来源与实际可选目标，因此暗影牧人仍可在主动攻击后遭到反击。[倍率定义](../../../raw/current/scripts/tuning.lua#L7148-L7151) [攻击结算](../../../raw/current/scripts/components/combat.lua#L931-L938) [受击结算](../../../raw/current/scripts/components/combat.lua#L644-L653) [抗性判断](../../../raw/current/scripts/components/damagetyperesist.lua#L32-L41) [暗影受击与恢复](../../../raw/current/scripts/components/shadowsubmissive.lua#L1-L35) [暗影生物索敌](../../../raw/current/scripts/prefabs/shadowcreature.lua#L27-L94)

## 关键流程

### 形态精通如何执行

1. **海狸尾击。** 右键或指向位置的动作选择有海狸精通标签才提供 `USE_WEREFORM_SKILL`；能锤、挖标志牌等目标动作可能优先。主模拟状态图进入 `beaver_tailslap` 第 4 帧执行缓冲动作。消费端先扣 5 变身值，再调用形态已装好的 `groundpounder:GroundPound()`。环形参数为 3 环，伤害 1 环、破坏 3 环、平台推动 2 环、库存物推动 1 环，实际对象经组件检查。掉出海狸形态会移除该组件。[选择与优先级](../../../raw/current/scripts/prefabs/woodie.lua#L234-L273) [第 4 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22469-L22510) [动作消费](../../../raw/current/scripts/actions.lua#L6030-L6032) [扣值与执行](../../../raw/current/scripts/prefabs/woodie.lua#L1675-L1686) [参数](../../../raw/current/scripts/prefabs/woodie.lua#L818-L830) [组件处理](../../../raw/current/scripts/components/groundpounder.lua#L170-L247) [成本](../../../raw/current/scripts/tuning.lua#L7143-L7146)
2. **鹿人重击。** `weremoosecombo` 由技能节点启停。鹿人连续徒手攻击时，状态图按当前动画选后续动画，上一段为 `punch_b` 才进入 `moose_slam`；连招依赖动画衔接。第 7 帧清原缓冲攻击，对前方范围内可攻击、非友方等合条件目标逐个攻击。临时设基础伤害 136，目标有 `planarentity` 时临时加 80 位面伤害；攻击后移除临时加成并恢复鹿人基础伤害。提前中断或范围内没有合格目标时，重击可以没有有效命中。[启停](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L275-L288) [连招](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10953-L10972) [逐目标结算](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11029-L11077) [基础常数](../../../raw/current/scripts/tuning.lua#L31-L37) [重击常数](../../../raw/current/scripts/tuning.lua#L7137-L7138)
3. **鹅人腾飞。** 精通后右键动作进入起飞状态，暂时无敌并关闭输入。第 60 帧通常执行缓冲动作，先扣 20，再检查出发点，最多在当前世界地图范围随机抽 50 次。落点需为陆地、通过传送限制并且地图节点无 `nocavein`；点击点不会成为常规落点。若出发点受限或 50 次都找不到坐标，流程可正常落地但位置保持。鹅人满足虚空坠落条件时，状态图也可直接传入 `teleport_pt` 启动起飞，在第 60 帧用给定坐标，跳过缓冲动作和扣值。正常着陆及中断分支负责恢复输入、阴影／屏幕显示，关闭临时无敌与飞行标记。[选择](../../../raw/current/scripts/prefabs/woodie.lua#L315-L320) [成本](../../../raw/current/scripts/tuning.lua#L7143-L7146) [随机与先扣值](../../../raw/current/scripts/prefabs/woodie.lua#L1667-L1701) [地图抽样](../../../raw/current/scripts/components/map.lua#L874-L887) [传送限制](../../../raw/current/scripts/componentutil.lua#L1450-L1466) [虚空入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2276-L2289) [起飞、执行与中断](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22538-L22611) [着陆清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22613-L22674)

尾击和腾飞的选择器检查的是精通标签。`UseWereFormSkill` 自身按形态读取成本并调用 `DoDelta`，无最低余额检查。变身值扣至零仍可执行当次动作，实际尾击和飞行状态带 `nomorph`，离开门禁后再由角色重查还原。[选择门禁](../../../raw/current/scripts/prefabs/woodie.lua#L257-L273) [执行器](../../../raw/current/scripts/prefabs/woodie.lua#L1675-L1701) [归零钳制](../../../raw/current/scripts/components/wereness.lua#L64-L74) [还原复查](../../../raw/current/scripts/prefabs/woodie.lua#L1426-L1474) [尾击状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22469-L22500) [起飞状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22538-L22563)

### 保存技能后的恢复与撤销

伍迪的形态由角色 PreLoad 先还原，月亮亲和另存 `islunnaraligned` 让随后的满月检查可先取标签。技能组件 OnLoad 暂存已保存的选择，主模拟握手到 `STC_SENDINGSTATE` 时核对角色名（容许缺名字的旧记录）和当前技能经验，再回放合格的激活。海狸工具倍率和反弹标签、鹿人回血和位面防御、鹅人防水和闪避都有形态已经装好时的激活分支。形态退出会移除对应组件或以 `weremoose_skill` 为键的修正；这些运行对象取当前形态与节点重建，闪避组件被拆除时取消冷却任务。[角色预载与保存](../../../raw/current/scripts/prefabs/woodie.lua#L1592-L1641) [握手](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1093-L1100) [暂存与重放](../../../raw/current/scripts/components/skilltreeupdater.lua#L250-L286) [海狸补装](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L151-L193) [鹿回血补装](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L233-L247) [鹿位面补装](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L275-L288) [鹅补装](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L305-L337) [角色卸载](../../../raw/current/scripts/prefabs/woodie.lua#L923-L970)

变形计时的三个节点靠 `weremeter` 标签计档，均无激活或撤销回调。激活、撤销或握手重放这些节点时，伍迪的技能事件处理只刷新木工相关的物品监听与标签，`wereness` 仍按组件当前速率逐帧扣值。进入动物形态、动物形态下的 `newstate`、月相变化或活动窗口刷新与到期等回调重算时，才读取新的技能档位。[节点](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L87-L113) [技能事件接线](../../../raw/current/scripts/prefabs/woodie.lua#L1867-L1869) [木工刷新](../../../raw/current/scripts/prefabs/woodie.lua#L1719-L1741) [逐帧消费](../../../raw/current/scripts/components/wereness.lua#L85-L89) [形态设置示例](../../../raw/current/scripts/prefabs/woodie.lua#L1279-L1283) [状态重算](../../../raw/current/scripts/prefabs/woodie.lua#L1463-L1474) [月相重算](../../../raw/current/scripts/prefabs/woodie.lua#L730-L733) [活动窗口示例](../../../raw/current/scripts/prefabs/woodie.lua#L786-L804)

在原地手动撤销技能时需核对实际回调。例如鹿／鹅加速节点的撤销也调用 `RecalculateWereformSpeed`，但该函数在对应动物形态里只有「技能开启则设倍率」分支；移除 `wereform_speed_bonus` 在非鹿、非鹅的分支中。早于形态退出就撤技能时，旧速度倍率可以仍在。鹿人精通节点的撤销仅清连招标签，位面防御的清理由离开鹿形态的回调负责。[加速启停](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L220-L229) [鹅加速](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L293-L303) [重算](../../../raw/current/scripts/prefabs/woodie.lua#L1172-L1189) [鹿精通撤销](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L275-L288) [防御卸载](../../../raw/current/scripts/prefabs/woodie.lua#L961-L970)

## 验证记录

- 2026-12-01，Steam buildid 26797476。核验三组节点、对应的状态图／制作／战斗消费者、精通的成功和失败路径，以及部分能力在读档回放、离开形态或撤销时的处理。
- 未覆盖全部碰撞目标、地图自定义传送规则、外来装备和模组的技能重置组合。未进行游戏运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制索引]]。
