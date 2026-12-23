---
title: 沃尔夫冈（wolfgang）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 定位沃尔夫冈的三维、体格三态、哑铃与健身房结算、工作暴击、鼓舞与位面增伤，查 28 个主体皮肤的简中名及三态与鬼魂的外观切换。
aliases: [wolfgang, 沃尔夫冈, 沃尔夫冈基础属性, 沃尔夫冈体格, 沃尔夫冈力量形态, 沃尔夫冈健身, 沃尔夫冈技能树, 沃尔夫冈皮肤, 海象的服饰, 海象沃尔夫冈秃帽, wolfgang_ancient, wolfgang_combatant, wolfgang_cook, wolfgang_formal, wolfgang_formalp, wolfgang_gladiator, wolfgang_hazard, wolfgang_ice, wolfgang_lunar, wolfgang_magma, wolfgang_nature, wolfgang_none, wolfgang_pirate, wolfgang_rose, wolfgang_rosep, wolfgang_shadow, wolfgang_shadowp, wolfgang_strongman, wolfgang_survivor, wolfgang_survivorp, wolfgang_victorian, wolfgang_walrus, wolfgang_walrus_d, wolfgang_walrus_p, wolfgang_western, wolfgang_wolfman, wolfgang_wrestler, wolfgang_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wolfgang.lua, prefabs/player_common.lua, tuning.lua, languages/chinese_s.po, components/health.lua, components/hunger.lua, components/sanity.lua, components/foodaffinity.lua, components/edible.lua, components/eater.lua, components/mightiness.lua, prefabs/player_classified.lua, components/combat.lua, components/temperature.lua, actions.lua, components/workmultiplier.lua, components/expertsailor.lua, components/oar.lua, components/anchor.lua, prefabs/dumbbells.lua, componentactions.lua, components/dumbbelllifter.lua, components/mightydumbbell.lua, stategraphs/SGwilson.lua, components/strongman.lua, components/mightygym.lua, stategraphs/SGwilson_gymstates.lua, prefabs/skilltree_wolfgang.lua, prefabs/wolfgang_whistle.lua, components/coach.lua, entityscript.lua, components/debuffable.lua, components/debuff.lua, prefabskins.lua, prefabs/skinprefabs.lua, prefabskin.lua, components/skinner.lua, prefabs/player_common_extensions.lua, clothing.lua, misc_items.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃尔夫冈（wolfgang）

角色由 `MakePlayerCharacter("wolfgang", …)` 注册，简中名字的键为 `STRINGS.NAMES.WOLFGANG`。[角色注册](../../../raw/current/scripts/prefabs/wolfgang.lua#L788) [公共工厂返回](../../../raw/current/scripts/prefabs/player_common.lua#L2972) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L355220-L355222)

## 基础属性与固有能力

### 三维上限与初始化

公共工厂在两端执行 `common_postinit`，角色在此设置 `strongman`、初始 `mightiness_normal` 标签及读值方法。非主模拟在 `SetPristine()` 后退出。主模拟先装配三维组件，再执行角色的 `master_postinit`。下表适用于常规生存模式；熔炉模式进入单独的活动回调。改常规角色初始值，从对应的组件 setter 或角色常量入手。对已在游戏中的实例调用 setter 会同时重设当前值。[共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2538-L2540) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [角色回调位置](../../../raw/current/scripts/prefabs/player_common.lua#L2923-L2927) [标签与读值](../../../raw/current/scripts/prefabs/wolfgang.lua#L598-L619) [主模拟设置](../../../raw/current/scripts/prefabs/wolfgang.lua#L643-L671)

| 属性 | 上限／初始化当前值 | 实际配置 |
|---|---:|---|
| 生命 | 200／200 | `health:SetMaxHealth(TUNING.WOLFGANG_HEALTH_NORMAL)`；`WOLFGANG_HEALTH` 用于角色说明。[常量](../../../raw/current/scripts/tuning.lua#L2695-L2698) [设置](../../../raw/current/scripts/prefabs/wolfgang.lua#L657-L661) [组件](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 200／200 | `hunger:SetMax(TUNING.WOLFGANG_HUNGER)`；形态另改饥饿消耗倍率。[常量](../../../raw/current/scripts/tuning.lua#L2684) [设置](../../../raw/current/scripts/prefabs/wolfgang.lua#L653) [组件](../../../raw/current/scripts/components/hunger.lua#L48-L55) |
| 理智 | 200／200 | `sanity:SetMax(TUNING.WOLFGANG_SANITY)`；该常量取 `wilson_sanity`。[值](../../../raw/current/scripts/tuning.lua#L37-L41) [常量](../../../raw/current/scripts/tuning.lua#L2700) [设置](../../../raw/current/scripts/prefabs/wolfgang.lua#L663-L665) [组件](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

**理智消耗。** 普通新人及有肉身的存档由角色回调开启每 2 秒一次的环境扫描。半径 16 内，`epic` 按 3、其余入选的 `monster` 按 1 计入威胁，再减去纳入统计的其他玩家和随从数量；每净多一单位把负光环倍率在 1.1 上加 1/13，最终限制在 1.1–2。夜间光照项有计入的同伴时为 1.1，独处为 1.25。关闭 PvP 时排除带玩家标签的威胁并统计附近其他玩家及其随从；开启 PvP 时跳过其他玩家与其随从的同伴计数，角色自己的随从仍计入。变鬼暂停体格衰减、停扫描，复活将体格目标重置到 50% 并重启扫描。[统计与恢复](../../../raw/current/scripts/prefabs/wolfgang.lua#L44-L139) [常量](../../../raw/current/scripts/tuning.lua#L6543-L6547) [光照消费](../../../raw/current/scripts/components/sanity.lua#L528-L541) [负光环倍率](../../../raw/current/scripts/components/sanity.lua#L484-L486) [负光环消费](../../../raw/current/scripts/components/sanity.lua#L567-L590)

**食物亲和。** 角色为烤土豆 `potato_cooked` 登记 1.6 饥饿倍率。亲和可按调味食物的基础 prefab 命中，`edible:GetHunger(eater)` 将该倍率与新鲜度修正相乘，进食再经 `eater` 的吸收系数向饥饿组件结算。[译名](../../../raw/current/scripts/languages/chinese_s.po#L350035-L350037) [登记](../../../raw/current/scripts/prefabs/wolfgang.lua#L655) [倍率](../../../raw/current/scripts/tuning.lua#L2080) [基础食物查询](../../../raw/current/scripts/components/foodaffinity.lua#L56-L79) [饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L119) [进食读取](../../../raw/current/scripts/components/eater.lua#L223-L224) [结算](../../../raw/current/scripts/components/eater.lua#L244-L253)

### 体格数值、形态与消费者

`mightiness` 由角色在主模拟添加，初始 50 点，基础上限 100。`DoDelta` 改点数并按阈值尝试切换；`nomorph`、幽灵、死亡与同态判断可阻止形态切换，所以点数越过阈值后可能仍是旧形态。要调阈值查 `WIMPY_THRESHOLD`、`MIGHTY_THRESHOLD`；要调一种形态的副作用查 `STATE_DATA` 和 `BecomeState`。角色的客户端读值来自 `player_classified`，同步值向上取整为百分数，`GetCurrentMightinessState()` 的客户端分支据此推断，实际服务端形态由组件决定。[装配](../../../raw/current/scripts/prefabs/wolfgang.lua#L667-L675) [初值](../../../raw/current/scripts/components/mightiness.lua#L87-L105) [阈值](../../../raw/current/scripts/tuning.lua#L6470-L6480) [选形态](../../../raw/current/scripts/components/mightiness.lua#L202-L237) [切换门禁](../../../raw/current/scripts/components/mightiness.lua#L262-L267) [同步与取整](../../../raw/current/scripts/components/mightiness.lua#L67-L79) [净变量](../../../raw/current/scripts/prefabs/player_classified.lua#L1423-L1424) [双端读值](../../../raw/current/scripts/prefabs/wolfgang.lua#L273-L308)

| 形态 | 点数判定 | 常规伤害乘数 | 砍伐／采矿／锤击工作倍率 | 饥饿消耗倍率 | 固有冬／夏保温 |
|---|---|---:|---:|---:|---:|
| 瘦弱 `wimpy` | <25 | 0.75 | 0.75 | 0.75 | −30／+30 |
| 普通 `normal` | 25 至 <75 | 1 | 1 | 1 | 0／0 |
| 强壮 `mighty` | ≥75 | 2 | 1.5 | 1 | +30／−30 |

伤害来源写入 `combat.externaldamagemultipliers`，消费者在 `CalcDamage` 的常规伤害公式读取它；位面等特殊伤害走独立计算。保温写进 `temperature` 的两项固有值，之后与其他来源合计，最终两项各自最低为 0。饥饿组件将 `burnrate` 和其他消耗修正相乘。工具动作先取工作倍率，再经 `ShouldRecoil` 与 `ResolveSpecialWorkAmount`；强壮形态固有工作暴击和技能加成见[[reference/mechanisms/wolfgang-skilltree#杂务锻炼|杂务锻炼]]。强壮还通过 `expertsailor` 将划船推力乘 1.33、最高速度额外加 0.5、起锚速度设为 2、收帆助推强度设为 18，离开强壮形态后清除这些数值，由消费者取默认值。[形态表](../../../raw/current/scripts/components/mightiness.lua#L1-L65) [修正写入](../../../raw/current/scripts/components/mightiness.lua#L325-L373) [常量](../../../raw/current/scripts/tuning.lua#L6529-L6539) [保温常量](../../../raw/current/scripts/tuning.lua#L2269) [保温消费者](../../../raw/current/scripts/components/temperature.lua#L254-L303) [伤害消费者](../../../raw/current/scripts/components/combat.lua#L938-L963) [饥饿消费者](../../../raw/current/scripts/components/hunger.lua#L151-L154) [工作消费者](../../../raw/current/scripts/actions.lua#L1704-L1735) [航海组件](../../../raw/current/scripts/components/expertsailor.lua#L5-L35) [划船](../../../raw/current/scripts/components/oar.lua#L26-L33) [起锚](../../../raw/current/scripts/components/anchor.lua#L193-L198) [收帆](../../../raw/current/scripts/actions.lua#L4856-L4863)

**增长和恢复。** `working` 等事件按对应项目给点数；普通命中体格奖励要求 `onhitother.from_doattack`，并且是无武器或仍由本人持有且未被判作远程武器，按巨兽／小生物／其余给 1／0.25／0.5。哑铃另有自身攻击锻炼回调。自然衰减基础为每秒 0.2，随饥饿百分比分档；非负 `DoDelta` 延迟衰减 4 秒，举着哑铃移动时定时衰减走延迟分支，穿卸 `heavy` 物件切换暂停／恢复。组件保存当前点数，读档以 `DoDelta(0, true)` 尝试按点数恢复形态。衰减倍率与接入详见 [[reference/components/mightiness|力量组件]]。[角色事件接线](../../../raw/current/scripts/prefabs/wolfgang.lua#L677-L691) [工作与攻击回调](../../../raw/current/scripts/prefabs/wolfgang.lua#L203-L261) [事件数据](../../../raw/current/scripts/components/combat.lua#L723-L725) [加点与延时常量](../../../raw/current/scripts/tuning.lua#L6511-L6527) [哑铃攻击锻炼](../../../raw/current/scripts/prefabs/dumbbells.lua#L279-L283) [穿卸重物](../../../raw/current/scripts/prefabs/wolfgang.lua#L142-L162) [延迟](../../../raw/current/scripts/components/mightiness.lua#L202-L219) [衰减](../../../raw/current/scripts/components/mightiness.lua#L248-L256) [饥饿分档](../../../raw/current/scripts/components/mightiness.lua#L376-L391) [存读](../../../raw/current/scripts/components/mightiness.lua#L125-L134)

### 举哑铃与进健身房

| 行为 | 角色、物品与状态图各负责什么 |
|---|---|
| 举手持哑铃 | `strongman` 标签与已装备的哑铃给出举重候选，`ACTIONS.LIFT_DUMBBELL` 由角色的 `dumbbelllifter` 启动。服务端 `use_dumbbell_loop` 在动画结束结算一次 `Lift()`，哑铃的 `mightydumbbell` 按**当前点数**选效率并扣耐久。结算成功且体格低于基础满值才继续循环；退出态调用 `StopLifting`。调每次训练量或耗损从物品的效率／耐久配置入手。[候选](../../../raw/current/scripts/componentactions.lua#L2818-L2826) [动作](../../../raw/current/scripts/actions.lua#L5710-L5730) [组件分工](../../../raw/current/scripts/components/dumbbelllifter.lua#L17-L40) [效率](../../../raw/current/scripts/components/mightydumbbell.lua#L24-L41) [结算](../../../raw/current/scripts/components/mightydumbbell.lua#L92-L107) [循环与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8288-L8359) |
| 用哑铃攻击 | 穿戴时及收到 `mightiness_statechange` 后，哑铃按**实际形态**添加／移除投掷组件，强壮形态即可取得投掷，瘦弱形态改用 `punch` 标签。细节见 [[reference/prefabs/dumbbells|哑铃族]]。[形态消费](../../../raw/current/scripts/prefabs/dumbbells.lua#L211-L276) |
| 在健身房锻炼 | 入场需通过设施的 `CanWorkout`，`strongman` 记录设施并暂停衰减。联网配重档让角色暂时接管动作选择，本地铃表给成功／完美／失败动作；成功状态进入时才由主模拟按设施配重结算，向 `DoDelta` 传 `fromgym=true`。退场清输入覆写，设施移除饥饿消耗来源并恢复体格衰减。设施参见 [[reference/prefabs/mighty_gym|强大健身房]]。[入场动作](../../../raw/current/scripts/actions.lua#L5732-L5743) [暂停与恢复](../../../raw/current/scripts/components/strongman.lua#L6-L16) [判定](../../../raw/current/scripts/prefabs/wolfgang.lua#L312-L331) [控件启停](../../../raw/current/scripts/prefabs/wolfgang.lua#L542-L565) [配重结算](../../../raw/current/scripts/components/mightygym.lua#L262-L276) [状态结算](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L129-L156) [普通成功](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L179-L206) [退出清理](../../../raw/current/scripts/components/mightygym.lua#L309-L319) |

### 角色皮肤与三态外观

`PREFAB_SKINS.wolfgang` 的 28 个候选逐一对应 `CreatePrefabSkin`，均为 `base_prefab = "wolfgang"`、`type = "base"`。皮肤工厂保留宿主、类型和各模式的 `skins` 映射。下表使用同版 `STRINGS.SKIN_NAMES.<键>` 的简中译文。[宿主清单](../../../raw/current/scripts/prefabskins.lua#L2745-L2775) [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19376-L19717) [工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4098)

| 主体皮肤键 | 简中名 | 名称来源 |
|---|---|---|
| `wolfgang_ancient` | 古代 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414145-L414147) |
| `wolfgang_combatant` | 挑战者 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414150-L414152) |
| `wolfgang_cook` | 厨师 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414155-L414157) |
| `wolfgang_formal` | 贵宾 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414160-L414162) |
| `wolfgang_formalp` | 贵宾 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414165-L414167) |
| `wolfgang_gladiator` | 角斗士 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414170-L414172) |
| `wolfgang_hazard` | 防化兵 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414175-L414177) |
| `wolfgang_ice` | 下雪 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414180-L414182) |
| `wolfgang_lunar` | 前往月亮 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414185-L414187) |
| `wolfgang_magma` | 岩浆 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414190-L414192) |
| `wolfgang_nature` | 绿色系 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414195-L414197) |
| `wolfgang_none` | 沃尔夫冈 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414200-L414202) |
| `wolfgang_pirate` | 江洋大盗 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414205-L414207) |
| `wolfgang_rose` | 玫瑰 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414210-L414212) |
| `wolfgang_rosep` | 玫瑰 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414215-L414217) |
| `wolfgang_shadow` | 凯旋 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414220-L414222) |
| `wolfgang_shadowp` | 凯旋 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414225-L414227) |
| `wolfgang_strongman` | 难以置信的强人 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414230-L414232) |
| `wolfgang_survivor` | 冒险家 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414235-L414237) |
| `wolfgang_survivorp` | 冒险家 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414240-L414242) |
| `wolfgang_victorian` | 维多利亚 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414245-L414247) |
| `wolfgang_walrus` | 海象的服饰 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414250-L414252) |
| `wolfgang_walrus_d` | 海象沃尔夫冈秃帽 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414255-L414257) |
| `wolfgang_walrus_p` | 海象沃尔夫冈秃帽 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414260-L414262) |
| `wolfgang_western` | 狂奔者 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414265-L414267) |
| `wolfgang_wolfman` | 狼人 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414270-L414272) |
| `wolfgang_wrestler` | 巨人 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414275-L414277) |
| `wolfgang_yule` | 欢乐 | [译文](../../../raw/current/scripts/languages/chinese_s.po#L414280-L414282) |

**默认与资源共用。** 空皮肤名和缺少皮肤数据的旧存档分别由 `SetSkinName`、`SetSkinMode` 落到 `wolfgang_none`。它的 `normal_skin`、`wimpy_skin`、`mighty_skin` 分别指向 `wolfgang`、`wolfgang_skinny`、`wolfgang_mighty`。28 项登记的 `ghost_skin` 都是 `ghost_wolfgang_build`。`wolfgang_formalp`、`wolfgang_rosep`、`wolfgang_shadowp`、`wolfgang_survivorp` 各自保留皮肤键，分别复用对应无 `p` 项的三态 build。[默认注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19506-L19516) [旧档默认](../../../raw/current/scripts/components/skinner.lua#L459-L477) [空名默认与数据装载](../../../raw/current/scripts/components/skinner.lua#L577-L592)

**形态驱动外观。** `Mightiness:BecomeState` 通过切换门禁后，从目标形态读取对应的 `wimpy_skin`、`normal_skin` 或 `mighty_skin` 和默认 build。普通路径立即应用，传入 `delay_skin` 时安排 88 帧后应用，组件仍在本次 `BecomeState` 写入实际形态并发出 `mightiness_statechange`。`Skinner` 从当前皮肤键加载 `skins`，选用对应模式的 build，再由 `SetSkinsOnAnim` 应用到动画；选择外观时重用当前模式，体格、标签及修正由 `Mightiness` 管理。[三态数据](../../../raw/current/scripts/components/mightiness.lua#L1-L65) [门禁与外观时机](../../../raw/current/scripts/components/mightiness.lua#L262-L301) [实际形态变更](../../../raw/current/scripts/components/mightiness.lua#L325-L373) [加载皮肤](../../../raw/current/scripts/components/skinner.lua#L577-L611) [应用模式](../../../raw/current/scripts/components/skinner.lua#L459-L482) [应用 build](../../../raw/current/scripts/components/skinner.lua#L43-L56)

**鬼魂与复活。** 通用变鬼回调改用 `ghost` bank 和 `ghost_skin`。有复活来源 `source` 或使用复活怀表时，`DoActualRez` 直接调用 `ApplySkinOverrides`，沃尔夫冈走默认的 `normal_skin`。告密的心分支先进入 `reviver_rebirth`，入场用鬼魂外观，状态图第 88 帧调用 `ApplySkinOverrides`；退出该状态时也会调用它，为中断兜底。[变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L698-L706) [复活来源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L359-L366) [怀表与告密的心分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L412) [公共恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1824-L1832) [告密的心入场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15453-L15467) [第 88 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15472-L15479) [退出恢复](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15500-L15509)

沃尔夫冈另在 `DoActualRez` 移除 `playerghost` 并发出 `ms_respawnedfromghost` 后，将体格设回 50%。实际形态通过门禁切到 `normal` 时，力量组件另排一个 88 帧的换肤任务。原形态已是 `normal` 时，同态门禁会跳过这一步。[复活事件](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L425-L430) [角色回调](../../../raw/current/scripts/prefabs/wolfgang.lua#L112-L116) [监听接线](../../../raw/current/scripts/prefabs/wolfgang.lua#L129-L131) [体格点数选形态](../../../raw/current/scripts/components/mightiness.lua#L224-L245) [切换门禁与延迟任务](../../../raw/current/scripts/components/mightiness.lua#L262-L301)

**海象主题。** `wolfgang_walrus` 自有一套三态 build。`wolfgang_walrus_d` 与 `wolfgang_walrus_p` 共用另一套 `_walrus_d` 三态 build，两者共用 `wolfgang_walrus` 的肖像。另有 `CLOTHING` 的 `body_wolfgang_walrus`、`body_wolfgang_walrusp`（均为海象造型上衣），由身体服装槽及其三态符号映射处理。商品 `pack_costume_wolfgang` 分别列出主体 `wolfgang_walrus_p` 和上衣 `body_wolfgang_walrusp`。[海象主体](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19633-L19669) [上衣定义](../../../raw/current/scripts/clothing.lua#L4714-L4740) [上衣译文](../../../raw/current/scripts/languages/chinese_s.po#L397545-L397552) [服装模式消费](../../../raw/current/scripts/components/skinner.lua#L119-L144) [商品条目](../../../raw/current/scripts/misc_items.lua#L2306-L2318)

**健身房、哑铃与训练哨的外观宿主。**

- [[reference/prefabs/mighty_gym|强大健身房]]拥有设施皮肤 `mighty_gym_ancient`（`base_prefab = "mighty_gym"`、`type = "item"`）。入场时，角色动画临时使用设施 build 的符号，设施也以锻炼者的主体、衣着与当前力量模式准备自身动画。`BecomeState` 会把新的模式传给正在使用的设施。结束锻炼时设施恢复原皮肤 build 或默认 build。[设施皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8403-L8412) [设施取角色外观与还原](../../../raw/current/scripts/components/mightygym.lua#L278-L319) [形态变化通知](../../../raw/current/scripts/components/mightiness.lua#L295-L301) [角色取设施符号](../../../raw/current/scripts/components/mightygym.lua#L337-L355)
- [[reference/prefabs/dumbbells|哑铃族]]各自注册 `dumbbell`、`dumbbell_golden`、`dumbbell_marble`、`dumbbell_gem`、`dumbbell_heat`、`dumbbell_redgem`、`dumbbell_bluegem`，装备时从物品读 `swap_dumbbell`。暖铃按温度换自身及手持 build，物品栏图像名取物品自己的皮肤名或默认前缀后加档位。[[reference/prefabs/wolfgang-whistle|训练哨]]是独立的 `wolfgang_whistle`，`play_whistle` 从动作的乐器对象读取显示资源和皮肤 build。在本版 `PREFAB_SKINS` 和 `CreatePrefabSkin` 条目中未见上述哑铃及训练哨宿主的原版皮肤注册。[哑铃宿主](../../../raw/current/scripts/prefabs/dumbbells.lua#L633-L642) [手持符号](../../../raw/current/scripts/prefabs/dumbbells.lua#L256-L261) [暖铃图像](../../../raw/current/scripts/prefabs/dumbbells.lua#L392-L405) [训练哨资源与注册](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L75-L87) [吹奏状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9433-L9442) [乐器资源消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L690-L704)

## 技能树

节点、连线、数值和增删回调见 [[reference/mechanisms/wolfgang-skilltree|沃尔夫冈技能树]]。按 `skilltree_wolfgang.lua` 的分组，可以从这里找实际消费者。[分组](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L10-L16)

| 分支 | 相对未点技能的变化与入口 |
|---|---|
| `might` | 杂务锻炼提高强壮时工具工作的固有暴击率。查看[工作回调](../../../raw/current/scripts/prefabs/wolfgang.lua#L185-L201)和[[reference/mechanisms/wolfgang-skilltree#杂务锻炼|杂务锻炼]]。 |
| `training` | 健身房精通自动提交合格动作；教练节点开放训练哨并授予开关资格，后继练腿日提高普通形态速度；制作节点解锁三种进阶哑铃，后继节点提高落地范围攻击伤害；突破极限提高健身房允许达到的体格上限。见[[reference/mechanisms/wolfgang-skilltree#训练|训练]]。 |
| `planardamage` | 强壮时为符合条件的手持武器叠加位面伤害。查[计算与移除](../../../raw/current/scripts/prefabs/wolfgang.lua#L567-L594)和[[reference/mechanisms/wolfgang-skilltree#威力武器|武器门槛]]。 |
| `allegiance` | 暗影／月亮亲和各加同阵营抗性、对对立阵营伤害与角色阵营标签。见[[reference/mechanisms/wolfgang-skilltree#亲和|亲和]]。 |

### 鼓舞增益的宿主与清理

点 `wolfgang_normal_coach` 得到 `wolfgang_coach` 标签；拥有 `coach` 和 `mightiness` 的使用者在普通形态吹 [[reference/prefabs/wolfgang-whistle|训练哨]] 才能切换鼓舞。成功的形态转换也会关闭鼓舞。教练自身承担定时扫描：有资格的附近其他玩家获得理智；教练或附近其他玩家的在范围内随从收到延时施加请求。计时与候选详见 [[reference/components/coach#一次鼓舞的对象延迟与事件|鼓舞对象与排程]]。[技能](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L77-L91) [哨子](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L12-L38) [形态切换](../../../raw/current/scripts/components/mightiness.lua#L288-L315) [对象与调度](../../../raw/current/scripts/components/coach.lua#L20-L65)

同文件注册的 `wolfgang_coach_buff` 是主模拟的增益实体，最终挂在**接受效果的随从**上。随从上的延迟任务调用 `AddDebuff`；通过通用的状态检查后，首次附着在有效且有战斗组件的目标上设置常规伤害来源 ×2 并创建独立跟随 FX，同键重复施加只把增益计时重新设为 10 秒。到期、目标死亡或显式移除触发解绑，清除该来源及 FX。关闭教练仅取消教练的后续主任务，随从上已排的施加与已附着效果各自走完。精确入口见 [[reference/components/coach#伤害-buff-的消费与撤销|伤害增益的消费与撤销]]，表现注册 `wolfgang_coach_buff_fx` 见 [[reference/prefabs/witchbroom_fx|教练增益特效]]。[同文件注册](../../../raw/current/scripts/prefabs/wolfgang.lua#L788-L790) [排程与关闭](../../../raw/current/scripts/components/coach.lua#L60-L65) [取消主任务](../../../raw/current/scripts/components/coach.lua#L89-L94) [通用门槛](../../../raw/current/scripts/entityscript.lua#L2148-L2162) [生成／续期／移除](../../../raw/current/scripts/components/debuffable.lua#L95-L124) [停止协议](../../../raw/current/scripts/components/debuff.lua#L28-L32) [工厂与回调](../../../raw/current/scripts/prefabs/wolfgang.lua#L698-L761) [数值](../../../raw/current/scripts/tuning.lua#L7914-L7916)

## 验证记录

- 源码审阅：2026-12-01 至 2026-12-02，Steam buildid 26797476。核验角色注册及简中名、主模拟属性与三态修正、两种锻炼入口、教练增益随从宿主及停止边界、28 个主体皮肤键与译文、三态和鬼魂模式、关联服装及物品外观宿主。
- 未覆盖：熔炉与暴食模式实际效果、动画资源实显、复活换肤与其他状态交错的运行结果、皮肤商品当前获取方式、世界切换时跟随 FX 的原生父子清理。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
