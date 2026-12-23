---
title: 伍迪（woodie）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 伍迪的三维、露西斧与伐木特性，同一角色进出海狸人、鹿人、鹅人时的物品处理、能力恢复与存读档，以及 27 个主体皮肤的简中名和生者、动物、鬼魂外观切换。
aliases: [woodie, 伍迪, 伍迪基础属性, 伍迪变身, 海狸人, 鹿人, 鹅人, 伍迪满月, 伍迪变身读档, 伍迪技能树, 伍迪皮肤, 伍迪角色外观, 树精守卫的服饰, 树精伍迪之颅, woodie_ancient, woodie_combatant, woodie_cook, woodie_formal, woodie_formalp, woodie_gladiator, woodie_hazard, woodie_hippie, woodie_hockey, woodie_ice, woodie_lunar, woodie_magma, woodie_masquerade, woodie_nature, woodie_none, woodie_pirate, woodie_rose, woodie_rosep, woodie_shadow, woodie_shadowp, woodie_survivor, woodie_survivorp, woodie_treeguard, woodie_treeguard_d, woodie_treeguard_p, woodie_victorian, woodie_yule]
tags: [prefab, creature, lifecycle, network-sync]
dst_build: "steam-buildid:27519578"
sources: [prefabs/woodie.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, prefablist.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/inventory.lua, components/beard.lua, components/temperature.lua, components/moisture.lua, components/edible.lua, components/eater.lua, components/wereness.lua, components/wereeater.lua, components/workable.lua, components/possessedaxe.lua, components/drownable.lua, prefabs/pigman.lua, prefabs/evergreens.lua, prefabs/deciduoustrees.lua, prefabs/wereitems.lua, prefabs/player_classified.lua, stategraphs/SGwilson.lua, entityscript.lua, mainfunctions.lua, components/skilltreeupdater.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_woodie.lua, languages/chinese_s.po, prefabskins.lua, prefabs/skinprefabs.lua, prefabskin.lua, skinsutils.lua, networking.lua, components/skinner.lua, constants.lua, clothing.lua, prefabs/leif.lua, prefabs/lucy.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 伍迪（woodie）

`prefabs/woodie.lua` 只通过 `MakePlayerCharacter("woodie", …)` 注册伍迪，三种动物形态沿用该玩家实体。依赖表加载起始物品和变身特效等其他实体。简中角色名为「伍迪」。[加载名](../../../raw/current/scripts/prefablist.lua#L1491) [角色注册](../../../raw/current/scripts/prefabs/woodie.lua#L1879) [工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2972) [依赖表](../../../raw/current/scripts/prefabs/woodie.lua#L56-L95) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355240-L355242)

## 基础属性与固有能力

### 三维上限与初始值

以下为常规生存模式的角色初始化。`common_postinit` 设置标签和形态净变量。主模拟的公共玩家工厂先装配组件，再由角色 `master_postinit` 改写三维。熔炉和暴食绕开这段生存能力接线。[共同回调](../../../raw/current/scripts/prefabs/woodie.lua#L1745-L1787) [工厂调用](../../../raw/current/scripts/prefabs/player_common.lua#L2923-L2927) [模式分支与三维](../../../raw/current/scripts/prefabs/woodie.lua#L1797-L1825)

| 属性 | 初始值／基础上限 | 设置点与来源 |
|---|---:|---|
| 生命 | 150／150 | `WOODIE_HEALTH` 取 `wilson_health`；`health:SetMaxHealth` 写当前值与上限、按生命惩罚刷新。[常量](../../../raw/current/scripts/tuning.lua#L37-L40) [伍迪三维常量](../../../raw/current/scripts/tuning.lua#L4653-L4655) [组件](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 150／150 | `WOODIE_HUNGER` 取 `wilson_hunger`；`hunger:SetMax` 同时写两值，基础消耗速率由公共工厂设为 `WILSON_HUNGER_RATE`。[工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2769) [组件](../../../raw/current/scripts/components/hunger.lua#L48-L55) |
| 理智 | 200／200 | `WOODIE_SANITY` 取 `wilson_sanity`；`sanity:SetMax` 同时写两值并调用 `DoDelta(0)`。[组件](../../../raw/current/scripts/components/sanity.lua#L312-L316) |
| 变身值 | 0／100 | 主模拟挂 `wereness`，组件初始速率为 0。形态与变身值分别同步。[`wereness` 初值](../../../raw/current/scripts/components/wereness.lua#L15-L36) [角色挂载](../../../raw/current/scripts/prefabs/woodie.lua#L1822-L1825) |

### 露西斧、胡须、食物亲和与标签

- **[[reference/prefabs/lucy|露西斧]]。** 默认出生物资内有露西斧，由公共玩家新生入口发放。人形的 `working` 监听检查目标为 CHOP、手上斧有 `possessable_axe`、斧无耐久组件或剩余次数大于 0，且 `Inventory:FindItem` 在物品栏、活动物品和溢出容器都找不到露西斧。满足时生成露西斧、复制原斧注册名与剩余次数到还原字段、移除原斧并装备露西斧。持有资格另由斧的 `possessedaxe` 检查 `woodcutter`。[起始物资](../../../raw/current/scripts/tuning.lua#L3465-L3472) [发放](../../../raw/current/scripts/prefabs/player_common.lua#L1480-L1481) [工作事件](../../../raw/current/scripts/components/workable.lua#L145-L152) [换斧](../../../raw/current/scripts/prefabs/woodie.lua#L677-L705) [查找范围](../../../raw/current/scripts/components/inventory.lua#L623-L636) [持有资格](../../../raw/current/scripts/components/possessedaxe.lua#L1-L3)
- **伐木与礼貌。** `woodcutter` 走专用砍树动画及连砍时间线。符合生成条件时，常青树倒下唤醒树精、落叶树唤醒桦树精的概率计算给 `woodcutter` 乘 1.5；有 `beaver` 时先取海狸人的倍率 0。另有 `polite` 标签，例如猪人收下能建立跟随关系的食物时提高跟随时长上限。[连砍](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5043-L5089) [常青树](../../../raw/current/scripts/prefabs/evergreens.lua#L530-L545) [落叶树](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L537-L559) [倍率](../../../raw/current/scripts/tuning.lua#L4659-L4663) [猪人](../../../raw/current/scripts/prefabs/pigman.lua#L100-L111)
- **固有胡须。** 角色关闭胡须成长并拒绝剃须。人形 `bits=3`，动物形态 `bits=0`；温度组件把胡须保温量加到冬季保温、从夏季保温减去。动物形态另设自身冬夏保温。[装配](../../../raw/current/scripts/prefabs/woodie.lua#L1811-L1818) [剃取与重置](../../../raw/current/scripts/prefabs/woodie.lua#L603-L612) [胡须保温](../../../raw/current/scripts/components/beard.lua#L81-L92) [温度消费](../../../raw/current/scripts/components/temperature.lua#L254-L278)
- **蜜汁卤肉。** 给 `honeynuggets` 配 1.4 饥饿值亲和倍率。食物计算将该倍率与新鲜度等修正相乘，再由进食组件结算。[设置](../../../raw/current/scripts/prefabs/woodie.lua#L1820) [倍率](../../../raw/current/scripts/tuning.lua#L2081) [食物计算](../../../raw/current/scripts/components/edible.lua#L96-L118) [进食结算](../../../raw/current/scripts/components/eater.lua#L223-L252) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L346710-L346712)

### 进入形态与变身值

| 入口 | 实际条件与结果 |
|---|---|
| 满月 | 满月观察器在本轮 `fullmoontriggered` 尚未置位时检查变身值。已有正值就补到 100%；零值且无 `player_lunar_aligned` 时，写入来源 `"fullmoon"`、置满并请求开始消耗。人形消费此来源时随机取一种动物形态。满月结束清满月标记及仍待处理的满月来源，人形的这笔变身值归零。[月相入口](../../../raw/current/scripts/prefabs/woodie.lua#L707-L732) [来源消费](../../../raw/current/scripts/prefabs/woodie.lua#L1426-L1458) |
| 食物 | `wereeater` 从成功进食的 `oneat` 读食物标签。人形累计两次带 `monstermeat` 标签的进食事件 触发随机形态，每次进食重启半天遗忘任务，任务到时减一；食用[[reference/prefabs/glommer-were-ember|俗气海狸像、俗气鹿像或俗气鹅像]]则直接选其 `were_mode`。动物形态的进食事件在该组件直接返回。食物触发写来源及满表，消耗由形态回调启动。[计数与触发](../../../raw/current/scripts/components/wereeater.lua#L5-L12) [遗忘与门禁](../../../raw/current/scripts/components/wereeater.lua#L37-L81) [雕像数据与注册](../../../raw/current/scripts/prefabs/wereitems.lua#L73-L84) [雕像译名](../../../raw/current/scripts/languages/chinese_s.po#L354780-L354792) [角色回调](../../../raw/current/scripts/prefabs/woodie.lua#L1531-L1540) |
| 状态门禁 | `onwerenesschange` 遇 `nomorph`、`silentmorph`、鬼魂或死亡时返回。退出前两个状态标签后，`newstate` 触发复查，按当时变身值和来源决定进或退，满月已过的排队请求可失效。[复查](../../../raw/current/scripts/prefabs/woodie.lua#L1426-L1474) [状态图门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2291-L2303) |

**区分当前形态与变身请求。** `inst.weremode` 是同步的 0／1／2／3，依次为人形、海狸人、鹿人、鹅人。[[reference/components/wereness|变身值组件]]的 `weremode` 保存待消费的字符串来源，进入形态后清来源。主模拟在同一 `inst` 上改标签、小地图图标、皮肤和网络玩家标志，发出 `startwereplayer`／`stopwereplayer` 给露西斧等监听者。本机 HUD 用形态净变量切换状态栏、音乐和覆盖层。非主模拟端只给本机控制的玩家实体注册 `weremodedirty` 监听，有 HUD 且未成鬼魂时据此应用动作选择与夜视。变身值由 `player_classified` 同步，天然消耗按主模拟的 `rate × dt` 结算。[编号](../../../raw/current/scripts/prefabs/woodie.lua#L105-L119) [切换](../../../raw/current/scripts/prefabs/woodie.lua#L1053-L1081) [清来源示例](../../../raw/current/scripts/prefabs/woodie.lua#L1279-L1283) [本机激活](../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1043) [激活通知](../../../raw/current/scripts/prefabs/player_common.lua#L826-L828) [形态监听](../../../raw/current/scripts/prefabs/woodie.lua#L557-L574) [客户端应用](../../../raw/current/scripts/prefabs/woodie.lua#L423-L485) [计量同步与消耗](../../../raw/current/scripts/components/wereness.lua#L1-L13) [更新](../../../raw/current/scripts/components/wereness.lua#L64-L89) [转发](../../../raw/current/scripts/prefabs/player_classified.lua#L398-L405)

**动画前置与物品。** 主机使用 `SGwilson`。进入共用变身状态会解冻、拔除钉身状态、放下重物、关闭物品栏和已打开的容器，骑乘者先下坐骑。关闭时会尝试收回光标上的物品，装不下则掉落。三条变身动画在开始时都调用 `DropEquipped(true, true)`，保留背包和禁止卸下的装备，其他装备直接掉落（包括装备在手的露西斧）。主栏普通物品仍由原物品栏持有；恢复人形打开物品栏，掉出的装备留待拾回。[主状态图](../../../raw/current/scripts/prefabs/player_common.lua#L2883) [状态清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L281-L297) [前置状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2949-L2997) [三处卸装](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3005-L3011) [鹿人](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3130-L3140) [鹅人](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3302-L3308) [卸装条件](../../../raw/current/scripts/components/inventory.lua#L1919-L1927) [关闭](../../../raw/current/scripts/components/inventory.lua#L2090-L2116) [活动物品](../../../raw/current/scripts/components/inventory.lua#L570-L585)

### 形态能力、消耗与恢复

三种形态共用 `-.1` 理智／秒的自定义速率项、冬夏固有保温、强制夜视、停止说话与接投掷物、禁止被钉，风沙、月亮风暴、瘴气及谨慎行走的速度倍率都设为 1。启用饥饿的模式下暂停其消耗，已经挨饿时先补至上限的 0.1%。生命、理智上限沿用原组件，切换不重设它们的当前值。下表为未学技能时的形态值。固有防水 70% 对应 `WATERPROOFNESS_LARGE = 0.7`。[海狸人回调](../../../raw/current/scripts/prefabs/woodie.lua#L1252-L1308) [鹿人回调](../../../raw/current/scripts/prefabs/woodie.lua#L1310-L1366) [鹅人回调](../../../raw/current/scripts/prefabs/woodie.lua#L1368-L1424) [防水常量](../../../raw/current/scripts/tuning.lua#L2962) [夜视切换](../../../raw/current/scripts/prefabs/woodie.lua#L415-L421) [理智速率](../../../raw/current/scripts/tuning.lua#L4657) [理智结算](../../../raw/current/scripts/components/sanity.lua#L592-L595)

| 形态 | 固有技能与属性 | 变身值减速条件 |
|---|---|---|
| 海狸人 | 基础跑速 6.6，徒手基础伤害 27.2，命中 `tree` 或 `beaverchewable` 加 17，生命伤害吸收 25%，固有防水 70%。动作选择器和 `worker` 提供 `CHOP`（砍伐）、`MINE`（采矿）、`DIG`（挖掘）、`HAMMER`（锤击），每次基础工作量分别为 4／0.5／0.5／0.25，依赖目标可工作条件。[数值](../../../raw/current/scripts/tuning.lua#L4664-L4671) [固有防水](../../../raw/current/scripts/prefabs/woodie.lua#L1273) [木质加伤](../../../raw/current/scripts/prefabs/woodie.lua#L618-L620) [动作选择](../../../raw/current/scripts/prefabs/woodie.lua#L367-L389) [工作量](../../../raw/current/scripts/prefabs/woodie.lua#L847-L851) | 工作或带目标的攻击／落空刷新减速窗口。尾击的落空事件有专门排除条件。[监听与计时](../../../raw/current/scripts/prefabs/woodie.lua#L786-L815) [安装](../../../raw/current/scripts/prefabs/woodie.lua#L852-L855) |
| 鹿人 | 基础跑速 5.4，徒手基础伤害 59.5，生命伤害吸收 90%，固有防水 70%。鼠标或指向动作可发起 `TACKLE`，状态图和 `tackler` 判碰撞、冲锋边界与结束。[数值](../../../raw/current/scripts/tuning.lua#L4673-L4680) [固有防水](../../../raw/current/scripts/prefabs/woodie.lua#L1331) [动作选择](../../../raw/current/scripts/prefabs/woodie.lua#L275-L309) [组件](../../../raw/current/scripts/prefabs/woodie.lua#L1827-L1837) [冲锋判定](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22305-L22325) | 攻击、带目标的落空、合条件的受击／格挡刷新战斗窗口，装备触发的部分受击／格挡事件被过滤。[事件](../../../raw/current/scripts/prefabs/woodie.lua#L895-L913) [监听](../../../raw/current/scripts/prefabs/woodie.lua#L923-L939) |
| 鹅人 | 基础跑速 8.4，基础伤害与生命伤害吸收为零，固有防水 70%。有 `drownable` 且世界无 `cave` 标签时才禁用溺水并替换碰撞遮罩，可在水面移动。[数值](../../../raw/current/scripts/tuning.lua#L4683-L4687) [防水常量](../../../raw/current/scripts/tuning.lua#L2962-L2964) [属性设置](../../../raw/current/scripts/prefabs/woodie.lua#L1375-L1389) [水面开关](../../../raw/current/scripts/prefabs/woodie.lua#L737-L766) | 跑动或飞行状态在计算速率时刷新窗口，退出后逐档消退。[跑动窗口](../../../raw/current/scripts/prefabs/woodie.lua#L622-L631) [速率计算](../../../raw/current/scripts/prefabs/woodie.lua#L654-L665) |

消耗速率为 `-100 / t`。三态基础 `t` 都是 15 秒，满月乘 2；活动窗口乘 16，过一次对应窗口时长后降为乘 10，再过一次回基础。海狸人、鹿人、鹅人的窗口时长分别是 4、6、2 秒。入形态各自初始化活动窗口，因此 15 秒表示无修正速率下的满表等效时间。出入状态、月相或活动窗口变化会重算速率。[分段计算](../../../raw/current/scripts/prefabs/woodie.lua#L633-L673) [窗口常量](../../../raw/current/scripts/tuning.lua#L4657-L4687) [初始窗口](../../../raw/current/scripts/prefabs/woodie.lua#L769-L777) [海狸初始化](../../../raw/current/scripts/prefabs/woodie.lua#L852-L855) [鹿人初始化](../../../raw/current/scripts/prefabs/woodie.lua#L933-L939) [状态变化](../../../raw/current/scripts/prefabs/woodie.lua#L1463-L1474)

**正常恢复。** 表归零先停消耗，再由角色发 `transform_person`。海狸和鹅在还原动画事件中调用人形回调、开启物品栏，鹿人在第 16 帧处理。该回调恢复默认跑速、徒手伤害、吸收率、理智速率、胡须、接物和说话，撤销形态动作覆盖及夜视，拆除形态专属组件／修正；人形回调把 `inherentWaterproofness` 设为 0。总防水仍计入装备与其他防水修正，降雨结算也会计入遮挡。启用饥饿的模式下重启消耗，并在仍带动物形态编号时将饥饿设为 0（「拥抱诅咒」为 15%）。溺水开关按人形恢复。鹅在水面还原可播水花，若之后走到溺水伤害结算，再按结算时的形态选表。动物形态的溺水回调扣 100 变身值；救生物品提前返回时跳过该回调。[归零](../../../raw/current/scripts/components/wereness.lua#L64-L73) [人形回调](../../../raw/current/scripts/prefabs/woodie.lua#L1191-L1250) [人形防水设置](../../../raw/current/scripts/prefabs/woodie.lua#L1217) [防水结算](../../../raw/current/scripts/components/moisture.lua#L212-L251) [海狸还原](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3087-L3100) [鹿人还原](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3242-L3252) [鹅人还原与水花](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3367-L3383) [溺水回调](../../../raw/current/scripts/prefabs/woodie.lua#L1572-L1580) [伤害表](../../../raw/current/scripts/tuning.lua#L4347-L4359) [结算](../../../raw/current/scripts/components/drownable.lua#L339-L392)

**中断与清理。** 海狸与鹅进形态的回调在动画事件才执行；若此前退出且角色存活、仍为人形，会重新打开物品栏并恢复输入。装备在动画开始即已按条件卸下。鹿人进入在第 24 帧、还原在第 16 帧常规执行回调；各自第 10／14 帧移除 `transformpre` 之后，提前退出也有补做回调的分支。较早中断走外观或界面恢复分支。工人组件移除时会清工作、命中监听和活动计时，但 `onmissother` 注册的是 `OnBeaverOnMissOther`，卸载传入 `OnBeaverFighting`，所以该注册未被这次移除清掉，后续带目标的落空事件仍可能走海狸计时函数。[海狸中断](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3021-L3055) [鹅中断](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3312-L3340) [鹿人进入](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3145-L3205) [鹿人退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3237-L3292) [工作监听清理](../../../raw/current/scripts/prefabs/woodie.lua#L852-L878) [实际移除按函数匹配](../../../raw/current/scripts/entityscript.lua#L1231-L1256)

### 死亡、复活与读档

| 场景 | 保留、清理及重建 |
|---|---|
| 死亡转鬼 | 人形的排队变身值清为零；已经变身时保留形态编号和当前表值，并在非尸体分支换成对应动物鬼魂皮肤。无论原来是哪种形态，都清待变来源和食物记忆，停耗值，撤事件监听与月相观察，撤形态专属工人／战斗／水面／动作／音效／夜视。公共死亡流程先设鬼魂状态，再通知伍迪；本机鬼魂界面单独隐藏形态 HUD。[公共事件](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L719-L738) [伍迪清理](../../../raw/current/scripts/prefabs/woodie.lua#L1503-L1529) [HUD](../../../raw/current/scripts/prefabs/woodie.lua#L471-L485) |
| 复活 | 公共流程清鬼魂标签后发 `ms_respawnedfromghost`。伍迪装回监听，按保留编号执行对应形态回调，仍是动物形态时关闭物品栏；之后检查当前月相。组件仅在正值时启动消耗，形态恢复本身不会把耗尽的表填满。[复活通知](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L422-L430) [复活接线](../../../raw/current/scripts/prefabs/woodie.lua#L1476-L1501) [启动条件](../../../raw/current/scripts/components/wereness.lua#L50-L55) |
| 存档 | 角色保存 `isbeaver`／`ismoose`／`isgoose` 之一、`fullmoontriggered`、`islunnaraligned`（存档键原拼写）。`wereness` 仅在正值时保存 `current` 和待变来源 `mode`，不保存消耗速率或活动计时。未变形时尚未过期的怪物食物计数和遗忘余时由 `wereeater` 自己保存；仍持有的可持久化装备和物品由 `inventory` 写成物品记录。[角色保存](../../../raw/current/scripts/prefabs/woodie.lua#L1633-L1641) [变身值保存](../../../raw/current/scripts/components/wereness.lua#L91-L105) [食物记忆](../../../raw/current/scripts/components/wereeater.lua#L84-L101) [物品记录](../../../raw/current/scripts/components/inventory.lua#L192-L228) |
| 装载顺序 | 普通玩家恢复调用 `SetPersistData`，先走角色 `OnPreLoad`，再恢复各组件，最后执行公共及角色 `OnLoad`。形态标记在 PreLoad 直接跑对应回调并回 idle，跳过入形态动画及该动画的卸装；同时预置满月标记和月亮亲和标签。正值存档由组件恢复并重启消耗，库存按记录生成物品；公共 OnLoad 可先恢复鬼魂形态。若实装为活着的动物形态而变身值为零，伍迪 OnLoad 显式复查以触发还原。最后重查月相，技能由后续握手回放，另见[[reference/mechanisms/woodie-skilltree|伍迪技能树]]。[用户装载](../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [装载次序](../../../raw/current/scripts/entityscript.lua#L1987-L2021) [预载](../../../raw/current/scripts/prefabs/woodie.lua#L1592-L1617) [组件读档](../../../raw/current/scripts/components/wereness.lua#L98-L105) [物品重建](../../../raw/current/scripts/components/inventory.lua#L293-L325) [鬼魂恢复](../../../raw/current/scripts/prefabs/player_common.lua#L1265-L1278) [伍迪 OnLoad](../../../raw/current/scripts/prefabs/woodie.lua#L1620-L1631) [技能握手](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1093-L1100) [技能回放](../../../raw/current/scripts/components/skilltreeupdater.lua#L250-L286) |

鹅人从地表水面读档是装载顺序的特例。PreLoad 将 `drownable.enabled` 写为 `false`，溺水组件的延迟初始化只把 `nil` 改为 `true`。公共 OnLoad 的水上回退检查也跳过 `false`，所以已恢复的地表鹅人保留水面移动能力。[鹅人开关](../../../raw/current/scripts/prefabs/woodie.lua#L737-L766) [组件初始化](../../../raw/current/scripts/components/drownable.lua#L1-L12) [公共回退](../../../raw/current/scripts/prefabs/player_common.lua#L1327-L1349)

### 主体皮肤与形态外观

`PREFAB_SKINS.woodie` 收录下表 27 个键。每个 `CreatePrefabSkin` 登记均为 `base_prefab = "woodie"`、`type = "base"`，工厂注册无实体构造函数的皮肤记录。简中名取各键的 `STRINGS.SKIN_NAMES`。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2820-L2849) [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19863-L20182) [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4098) [名称入口](../../../raw/current/scripts/skinsutils.lua#L959-L974) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L414350-L414482)

| 主体皮肤键 | 简中名 | 人形 build（`normal_skin`） |
|---|---|---|
| `woodie_ancient` | 古代 | `woodie_ancient` |
| `woodie_combatant` | 挑战者 | `woodie_combatant` |
| `woodie_cook` | 厨师 | `woodie_cook` |
| `woodie_formal` | 贵宾 | `woodie_formal` |
| `woodie_formalp` | 贵宾 | `woodie_formal` |
| `woodie_gladiator` | 角斗士 | `woodie_gladiator` |
| `woodie_hazard` | 防化兵 | `woodie_hazard` |
| `woodie_hippie` | 环保青年 | `woodie_hippie` |
| `woodie_hockey` | 团队精神 | `woodie_hockey` |
| `woodie_ice` | 下雪 | `woodie_ice` |
| `woodie_lunar` | 前往月亮 | `woodie_lunar` |
| `woodie_magma` | 岩浆 | `woodie_magma` |
| `woodie_masquerade` | 假面舞会 | `woodie_masquerade` |
| `woodie_nature` | 绿色系 | `woodie_nature` |
| `woodie_none` | 伍迪 | `woodie` |
| `woodie_pirate` | 江洋大盗 | `woodie_pirate` |
| `woodie_rose` | 玫瑰 | `woodie_rose` |
| `woodie_rosep` | 玫瑰 | `woodie_rose` |
| `woodie_shadow` | 凯旋 | `woodie_shadow` |
| `woodie_shadowp` | 凯旋 | `woodie_shadow` |
| `woodie_survivor` | 冒险家 | `woodie_survivor` |
| `woodie_survivorp` | 冒险家 | `woodie_survivor` |
| `woodie_treeguard` | 树精守卫的服饰 | `woodie_treeguard` |
| `woodie_treeguard_d` | 树精伍迪之颅 | `woodie_treeguard_d` |
| `woodie_treeguard_p` | 树精伍迪之颅 | `woodie_treeguard_d` |
| `woodie_victorian` | 维多利亚 | `woodie_victorian` |
| `woodie_yule` | 欢乐 | `woodie_yule` |

**默认与共用资源。** 生存出生以 `normal_skin` 应用皮肤。有效角色的出生校验直接接受 `woodie_none`，其余主体键须属于玩家且列在宿主表中。空串由 `SetSkinName` 归入 `woodie_none`。上表贵宾、玫瑰、凯旋、冒险家四对同名主体与 `woodie_treeguard_d`／`woodie_treeguard_p` 分别共用人形 build，仍为各自的皮肤键。树精三键共用树精衣装的大头像，其中「树精守卫的服饰」与「树精伍迪之颅」各用不同人形 build。另有两个同题材上衣键 `body_woodie_treeguard`、`body_woodie_treeguardp` 共用上衣 build，属服装的 `body` 槽。野生[[reference/prefabs/leif|树精守卫]] `leif`／`leif_sparse` 则由各自的实体注册和 build 构造。防化兵 `woodie_hazard` 共用 `wilson_hazard` 大头像，仍使用自己的 `normal_skin`。[出生校验与应用](../../../raw/current/scripts/networking.lua#L214-L259) [空串与皮肤表](../../../raw/current/scripts/components/skinner.lua#L577-L592) [树精三键](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20124-L20158) [树精上衣](../../../raw/current/scripts/clothing.lua#L5001-L5029) [树精实体](../../../raw/current/scripts/prefabs/leif.lua#L208-L217) [防化兵](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19932-L19942) [头像取用](../../../raw/current/scripts/skinsutils.lua#L140-L159)

**bank、build 与服装。** 主模拟的 `CustomSetSkinMode` 为同一角色设置 bank，再由 `skinner:SetSkinMode` 按已选主体键的模式表取 build，经 `SetSkinsOnAnim` 应用于 `AnimState:SetSkin`。动物模式清服装符号覆盖，服装槽值继续由 `skinner` 保留，恢复 `normal_skin` 时重用。下列动物及鬼魂 build 在 27 款中一致。[伍迪模式表与设置](../../../raw/current/scripts/prefabs/woodie.lua#L1085-L1147) [取 build 与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482) [应用与服装](../../../raw/current/scripts/components/skinner.lua#L43-L57) [清符号](../../../raw/current/scripts/components/skinner.lua#L662-L670) [可穿衣模式](../../../raw/current/scripts/constants.lua#L2767-L2779)

| 形态 | 生者模式／bank／build | 鬼魂模式／build（bank 均为 `ghost`） |
|---|---|---|
| 人形 | `normal_skin`／`wilson`／见上表 | `ghost_skin`／`ghost_woodie_build` |
| 海狸人 | `werebeaver_skin`／`werebeaver`／`werebeaver_build` | `ghost_werebeaver_skin`／`ghost_werebeaver_build` |
| 鹿人 | `weremoose_skin`／`weremoose`／`weremoose_build` | `ghost_weremoose_skin`／`ghost_weremoose_build` |
| 鹅人 | `weregoose_skin`／`weregoose`／`weregoose_build` | `ghost_weregoose_skin`／`ghost_weregoose_build` |

- **进入和退出。** 海狸与鹅通常在变身动画事件调用对应形态回调换 bank，反向动画事件调用人形回调恢复主体 build。鹿人入场动画先覆盖 `weremoose_build` 的局部符号，第 24 帧的回调在 `transform` 状态标签仍存在时跳过外观设置，正常退离该状态才切到鹿人 bank 并清临时符号。鹿人还原则在动画开头即设 `normal_skin`，过渡时仍覆盖鹿人符号，早于第 14 帧打断且仍在鹿人形态时会切回鹿人 bank。[海狸进出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3021-L3031) [海狸还原](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3087-L3100) [鹅人进出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3312-L3323) [鹅人还原](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3367-L3383) [鹿人进场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3127-L3201) [鹿人回调](../../../raw/current/scripts/prefabs/woodie.lua#L1310-L1313) [鹿人还原](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3210-L3288) [人形回调](../../../raw/current/scripts/prefabs/woodie.lua#L1191-L1198)
- **死亡与复活。** 普通转鬼先由公共入口应用 `ghost_skin`，伍迪若保留动物形态编号再换该形态的鬼魂 build。形态编号改变时同步维护生者、鬼魂模式覆写，退出动物形态时清除。复活的外观恢复走当前生者覆写或 `normal_skin`，告密的心在 `reviver_rebirth` 第 88 帧应用，遭中断由状态退出补做。[公共转鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L738) [动物转鬼](../../../raw/current/scripts/prefabs/woodie.lua#L1503-L1509) [模式覆写](../../../raw/current/scripts/prefabs/woodie.lua#L1065-L1077) [恢复入口](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832) [告密的心分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L412) [复活动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15453-L15507)
- **露西斧。** [[reference/prefabs/lucy#皮肤|露西斧的四个皮肤键]]各自绑定物品 `lucy`。常规出生发放按物品名查 `starting_item_skins`，伐木转化则用无皮肤参数的 `SpawnPrefab("lucy")`。手持贴图在装备时读斧本身的 `GetSkinBuild()` 覆盖 `swap_object`，无物品皮肤时用 `swap_lucy_axe`。正常动物变身按上文卸装规则处理该物品。[露西宿主表](../../../raw/current/scripts/prefabskins.lua#L1186-L1192) [露西皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7892-L7934) [发放](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L876) [伐木转化](../../../raw/current/scripts/prefabs/woodie.lua#L681-L694) [装备与卸下](../../../raw/current/scripts/prefabs/lucy.lua#L86-L105)

## 技能树

树由 `prefabs/skilltree_defs.lua` 按 `woodie` 加载。**诅咒**系改变消耗窗口、俗气雕像代价与复原饥饿，并分别增强三形态；三项精通只能选其一。**人类**系接入采集状态、露西雕刻配方与对树精守卫的伤害。**亲和**系改阵营伤害，暗影亲和的威慑依赖当前动物形态，月亮亲和只挡零值时由满月发起的新变身。具体节点、恢复回调与主动能力失败分支见[[reference/mechanisms/woodie-skilltree|伍迪技能树]]。[加载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L310) [分组](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L75-L80) [满月门禁](../../../raw/current/scripts/prefabs/woodie.lua#L707-L732) [暗影威慑接线](../../../raw/current/scripts/prefabs/woodie.lua#L1149-L1169)

## 验证记录

- 2026-12-01，Steam buildid 26797476。核验角色注册与简中名、未学技能的数值、变身进出与中断、玩家和物品的延续、鬼魂与存读档，以及技能回放入口。
- 2026-12-02，同版核验 27 个主体皮肤的绑定、简中名、共用资源，三种动物的生者与鬼魂外观、切换和恢复，以及露西斧的物品皮肤边界。
- 未覆盖熔炉／暴食的独立玩法、模组提供的状态与装备、全部迁移和改档组合，以及皮肤库存后端、动画实际画面和其他宿主的完整皮肤目录。未进行游戏运行；27519578 引用迁移沿用（ALL）。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
