---
title: "树精守卫（leif、leif_sparse）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查常青树何时转成树精守卫、哪棵树决定变体与体型，以及仇恨、安抚和死亡的活木头掉落。"
aliases: [leif, leif_sparse, 树精守卫, 树精, 臃肿常青树树精, 砍树刷树精, 树精安抚, 树精活木头]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/leif.lua, languages/chinese_s.po, entityscript.lua, entityreplica.lua, prefabs/evergreens.lua, simutil.lua, prefabs/leif_idol.lua, prefabs/winter_tree.lua, components/wintersurprisespawner.lua, scenarios/gift_surprise.lua, prefabs/pinecone.lua, prefabs/livingtree_root.lua, prefabs/tree_rocks.lua, prefabs/mushgnome.lua, tuning.lua, worldsettings_overrides.lua, componentutil.lua, standardcomponents.lua, components/age.lua, components/combat.lua, components/combat_replica.lua, components/health_replica.lua, components/playercontroller.lua, components/sleeper.lua, components/burnable.lua, components/lootdropper.lua, prefabs/meats.lua, stategraphs/SGLeif.lua, brains/leifbrain.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 树精守卫（leif、leif_sparse）

## 快速判断

- 职责与适用：两种树精守卫是共享工厂的敌对生物。普通与臃肿常青树分别转成 `leif`、`leif_sparse`，工厂中只换动画 build。小、中、大体型来自被替换树的生长阶段。[树精工厂](../../../raw/current/scripts/prefabs/leif.lua#L208-L217)、[树种配置](../../../raw/current/scripts/prefabs/evergreens.lua#L59-L84)、[阶段](../../../raw/current/scripts/prefabs/evergreens.lua#L349-L371)
- 优先使用：查何时转化、选哪棵树见[生成入口](#生成入口)。查树精守卫何时砍墙或追敌见 [[reference/mechanisms/ai/leifbrain#关键流程|行为树]]，查攻击时点见 [[reference/stategraphs/SGLeif#攻击命中与受击|状态图]]。
- 重要副作用：树精倒下进入 `death` 时按固定表结算 6 个活木头和 1 个怪物肉。若结算时仍在燃烧，怪物肉走熟制替换，活木头受 `tree` 标签的灰烬回退豁免。[掉落表](../../../raw/current/scripts/prefabs/leif.lua#L183-L184)、[死亡态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L39-L49)、[燃烧改写](../../../raw/current/scripts/components/lootdropper.lua#L414-L444)
- 修改边界：公共构造安装物理、网络、外观与基础标签，`SetPristine()` 后由主模拟安装组件、状态图和 Brain。[构造与分界](../../../raw/current/scripts/prefabs/leif.lua#L92-L145)、[Brain 安装](../../../raw/current/scripts/prefabs/leif.lua#L183-L203)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `leif` | `normal_fn` → `common_fn("leif_build")` → 公共构造 → 主模拟组件、`SGLeif`、`leifbrain` | 普通常青树转化及冬日惊喜树会调用此注册名。[工厂与注册](../../../raw/current/scripts/prefabs/leif.lua#L208-L216)、[常青树配置](../../../raw/current/scripts/prefabs/evergreens.lua#L70)、[冬日树](../../../raw/current/scripts/prefabs/winter_tree.lua#L621-L626) |
| `leif_sparse` | `sparse_fn` → `common_fn("leif_lumpy_build")` → 相同初始化 | 臃肿常青树转化调用此注册名。[工厂与注册](../../../raw/current/scripts/prefabs/leif.lua#L212-L217)、[臃肿树配置](../../../raw/current/scripts/prefabs/evergreens.lua#L73-L86) |

两者的基础显示名均为「树精守卫」。实体的默认名取大写注册名对应的 `STRINGS.NAMES`，简中键分别是 `LEIF` 与 `LEIF_SPARSE`。[显示名初始化](../../../raw/current/scripts/entityscript.lua#L840-L843)、[LEIF 译名](../../../raw/current/scripts/languages/chinese_s.po#L347455-L347457)、[LEIF_SPARSE 译名](../../../raw/current/scripts/languages/chinese_s.po#L347465-L347467)

### 生成入口

| 入口 | 成立条件与结果 |
|---|---|
| 常青树被砍倒 | 倒下的树须有 `builds[build].leif`，先完成自身掉落并变树桩，再以砍伐者存活的整天数（砍伐者没 `age` 时用世界 `cycles`）检查最低天数。默认门槛 3 天、基础概率 `1/75`，受 `liefs` 世界设置覆盖。通过天数检查后，先按海狸 ×0 或伐木工 ×1.5 修正概率（海狸优先），再传给 `LuckFormulas.SpawnLeif`。命中后，≤30 天尝试 1 次、31–80 天随机尝试 1–2 次、>80 天随机尝试 1–3 次。[砍倒分支](../../../raw/current/scripts/prefabs/evergreens.lua#L513-L546)、[取整](../../../raw/current/scripts/components/age.lua#L55-L60)、[默认值](../../../raw/current/scripts/tuning.lua#L1062-L1064)、[设置覆盖](../../../raw/current/scripts/worldsettings_overrides.lua#L205-L231)、[角色修正](../../../raw/current/scripts/tuning.lua#L4659-L4662)、[幸运公式](../../../raw/current/scripts/componentutil.lua#L2172)、[幸运检定](../../../raw/current/scripts/componentutil.lua#L2237-L2250) |
| 砍倒后的邻树候选 | 每次以树桩为中心搜半径 15，检查可见邻树，须同时有 `evergreens`、`tree`，避开 `leif`、`stump`、`burnt`，另须还带 `growable`、阶段 ≤3 且 `noleif` 未置。新树精的注册名取命中邻树自己的 build，砍普通树也可换出 `leif_sparse`。[条件](../../../raw/current/scripts/prefabs/evergreens.lua#L436-L446)、[标签与搜索](../../../raw/current/scripts/prefabs/evergreens.lua#L496-L498)、[调用](../../../raw/current/scripts/prefabs/evergreens.lua#L539-L545)、[可见性](../../../raw/current/scripts/simutil.lua#L31-L38)、[半径](../../../raw/current/scripts/tuning.lua#L1064) |
| 等待常青树转换 | `TransformIntoLeif` 立即置 `noleif`，记录阶段尺寸和触发者，排 `1 + math.random()*3` 秒后执行。小／中／大树对应 `0.7 / 1 / 1.25`。任务执行时取原树的色调、原位置和 build，按记录的尺寸生成，若有触发者则建议仇恨，随后删树并令树精进入 `spawn`。[预约](../../../raw/current/scripts/prefabs/evergreens.lua#L489-L493)、[尺寸](../../../raw/current/scripts/prefabs/evergreens.lua#L349-L371)、[消费](../../../raw/current/scripts/prefabs/evergreens.lua#L442-L456) |
| 作祟、树精守卫雕像 | 常青树作祟专支通过低概率和同一阶段条件后直接执行 `spawn_leif`。雕像燃料或烧完走自己的一套候选筛选，额外排除正在燃烧的树，按 `TransformIntoLeif` 预约常青树转换。雕像也可能让桦栗树怪物化，该分支消费额度，结果留在桦栗树一侧。[作祟](../../../raw/current/scripts/prefabs/evergreens.lua#L801-L813)、[雕像筛选](../../../raw/current/scripts/prefabs/leif_idol.lua#L12-L32)、[分派](../../../raw/current/scripts/prefabs/leif_idol.lua#L60-L82)、[[reference/prefabs/special-tree-planting#树精雕像的两个入口|雕像两种触发与额度]] |
| 冬日盛宴惊喜树 | 世界组件放 `winter_tree` 时给它 `is_leif` 并设成树阶段，礼物挂 `gift_surprise`。开包或符合脚本条件的拾取事件搜半径 15，预约对仍有 `TransformIntoLeif` 且标记为 `is_leif` 的树执行转换。转换生成 `leif`、设尺寸 1、转 `spawn_from_wintertree`。场景给树精加可存档的 `houndfriend`，有操作人则建议为仇恨目标。[树与礼物](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L94)、[场景装配](../../../raw/current/scripts/components/wintersurprisespawner.lua#L154-L160)、[实际落树](../../../raw/current/scripts/components/wintersurprisespawner.lua#L207-L212)、[礼物事件](../../../raw/current/scripts/scenarios/gift_surprise.lua#L1-L33)、[成树挂载](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L667)、[转换](../../../raw/current/scripts/prefabs/winter_tree.lua#L621-L629)、[标记存档](../../../raw/current/scripts/prefabs/leif.lua#L55-L65) |

常青树各阶段与作祟入口见 [[reference/prefabs/evergreen-trees#树精生成|常青树的树精生成]]，冬季惊喜树的世界条件见 [[reference/components/wintersurprisespawner#关键接口|wintersurprisespawner]]。

### 体型、仇恨与安抚

- `SetLeifScale(s)` 同时改外观、物理胶囊、影子、走速（`1.5 × s`）、基础攻击（`150 × s`）、攻距与命中距离配置（`3 × s`）、最大生命（`3000 × s`）。调整最大生命前记住血量比例，调整后按比例设置。默认冷却参数 3 秒，无武器进入玩家伤害修正分支时乘 `0.33`，实际命中还依赖目标和后续结算。非 1 的尺寸存为 `leifscale`，在组件读档前恢复。[缩放](../../../raw/current/scripts/prefabs/leif.lua#L21-L41)、[存档](../../../raw/current/scripts/prefabs/leif.lua#L61-L75)、[时序](../../../raw/current/scripts/entityscript.lua#L1996-L2020)、[安装](../../../raw/current/scripts/prefabs/leif.lua#L160-L172)、[基础常量](../../../raw/current/scripts/tuning.lua#L1055-L1060)、[双距离](../../../raw/current/scripts/components/combat.lua#L146-L148)、[伤害分支](../../../raw/current/scripts/components/combat.lua#L871-L902)、[倍率结算](../../../raw/current/scripts/components/combat.lua#L938-L946)
- 常青树转换生成树精时，若记录了触发者则调用 `SuggestTarget`，该接口只在当前没有目标时尝试接纳。受击由工厂的 `attacked` 监听直接 `SetTarget(data.attacker)`，可更换已有目标，仍受目标有效性、仇恨规则和玩家隐藏状态约束。树精守卫装配未配置 `combat` 周期索敌或 Brain 的新目标回调，砍墙是另外的即时候选。[出生建议](../../../raw/current/scripts/prefabs/evergreens.lua#L448-L456)、[受击回调](../../../raw/current/scripts/prefabs/leif.lua#L88-L90)、[监听](../../../raw/current/scripts/prefabs/leif.lua#L199-L203)、[建议接口](../../../raw/current/scripts/components/combat.lua#L232-L237)、[目标门禁](../../../raw/current/scripts/components/combat.lua#L471-L483)、[战斗装配](../../../raw/current/scripts/prefabs/leif.lua#L167-L172)、[Brain 节点](../../../raw/current/scripts/brains/leifbrain.lua#L12-L21)
- 种松果、多枝树种、棕榈松果种子和活树根可以对半径 16 内有 `leif` 标签的目标做安抚抽签，命中且目标有 `sleeper` 时调用 `GoToSleep(1000)`。目标满足组件入睡门禁时，睡眠会停 Brain 并清当前战斗目标。受击、起火或受到火焰伤害可唤醒。[三种种子注册](../../../raw/current/scripts/prefabs/pinecone.lua#L135-L137)、[种子安抚](../../../raw/current/scripts/prefabs/pinecone.lua#L19-L36)、[活树根安抚](../../../raw/current/scripts/prefabs/livingtree_root.lua#L50-L68)、[安抚范围](../../../raw/current/scripts/tuning.lua#L1066-L1070)、[入睡副作用](../../../raw/current/scripts/components/sleeper.lua#L279-L306)、[受击唤醒接线](../../../raw/current/scripts/components/sleeper.lua#L13-L37)、[唤醒回调](../../../raw/current/scripts/components/sleeper.lua#L1-L4)、[[reference/prefabs/tree-seeds#种植门禁与落点|树种安抚距离档]]
- 常青树的 `chop_tree` 在被砍的树缺 `growable` 或实体休眠（`inst:IsAsleep()`）时直接返回。`old` 阶段走完砍伐音效分支就返回，多枝树也跳过唤醒和建议目标循环。通过这些门禁才搜索附近目标并向各目标建议砍伐者。石树由自己的 `OnChop` 搜索并建议砍伐者。雕像烧完或作为燃料时走 `WakeUpNearbyLeifs`，有 `doer` 才建议为战斗目标。这些搜索均以半径 20 查 `leif` 标签，给带 `sleeper` 且已睡的目标安排唤醒。[常青树门禁](../../../raw/current/scripts/prefabs/evergreens.lua#L391-L417)、[石树回调](../../../raw/current/scripts/prefabs/tree_rocks.lua#L594-L612)、[雕像唤醒](../../../raw/current/scripts/prefabs/leif_idol.lua#L44-L54)、[烧毁触发](../../../raw/current/scripts/prefabs/leif_idol.lua#L95-L108)、[燃料触发](../../../raw/current/scripts/prefabs/leif_idol.lua#L111-L122)、[半径](../../../raw/current/scripts/tuning.lua#L1070)

### 死亡掉落

主模拟进入 `death` 即调用 `DropLoot`。配置是六份 `livinglog` 和一份 `monstermeat`。若当时在燃烧，通用结算先查覆盖表、再查熟制注册名，`monstermeat` 可变为 `cookedmonstermeat`。`livinglog` 无上述转换，树精的 `tree` 标签使其略过通常的灰烬回退。死亡监听会着深色并为火焰特效同步清理时间，在该回调内仍保留燃烧状态。[死亡调用](../../../raw/current/scripts/stategraphs/SGLeif.lua#L39-L49)、[基础表](../../../raw/current/scripts/prefabs/leif.lua#L183-L184)、[烧中结算](../../../raw/current/scripts/components/lootdropper.lua#L414-L444)、[覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4547)、[肉的两种注册](../../../raw/current/scripts/prefabs/meats.lua#L906-L907)、[树标签](../../../raw/current/scripts/prefabs/leif.lua#L106-L114)、[燃烧时死亡回调](../../../raw/current/scripts/components/burnable.lua#L323-L334)、[回调接线](../../../raw/current/scripts/components/burnable.lua#L369-L375)

## 关联机制导航

下表各组件的宿主配置均在两变体共用工厂的主模拟段。

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `locomotor` | 基础走速 1.5，`SetLeifScale` 可改，先建组件再装状态图 | 主模拟 | [[reference/components/locomotor#关键接口]]、[挂载](../../../raw/current/scripts/prefabs/leif.lua#L141-L146) |
| 组件 `combat`、`health` | 攻击范围、间隔与玩家伤害修正。体型调整会改基础伤害和最大生命 | 主模拟 | [[reference/components/combat#关键接口]]、[[reference/components/health#关键接口]]、[挂载](../../../raw/current/scripts/prefabs/leif.lua#L160-L172) |
| 组件 `sanityaura` | 根据当前是否有战斗目标返回负的大／中档光环值 | 主模拟，组件调用 `aurafn` | [[reference/components/sanityaura#关键接口]]、[回调](../../../raw/current/scripts/prefabs/leif.lua#L78-L80)、[挂载](../../../raw/current/scripts/prefabs/leif.lua#L150-L151) |
| 组件 `burnable`、`propagator` | `MakeLargeBurnableCharacter` 经大号蔓延 helper 一起安装，宿主重新开启受热并设烧时和火伤修正 | 主模拟，`OnBurnt` 仅在活着且有组件时恢复受热 | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[helper](../../../raw/current/scripts/standardcomponents.lua#L277-L287)、[配置](../../../raw/current/scripts/prefabs/leif.lua#L153-L164)、[结束回调](../../../raw/current/scripts/prefabs/leif.lua#L82-L85) |
| 组件 `freezable`、`hauntable` | 超大冻结 helper 设抗性 4，另走 `MakeHauntableIgnite`，当前 helper 的作祟回调直接返回 `false` | 主模拟 | [[reference/components/freezable#关键接口]]、[[reference/components/hauntable#关键接口]]、[冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L370-L376)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[宿主](../../../raw/current/scripts/prefabs/leif.lua#L158-L175) |
| 组件 `sleeper` | 抗性 3，存睡眠、测试间隔和休眠标记，读取 `sleeping` 时调用 `GoToSleep()` | 主模拟 | [[reference/components/sleeper#生命周期]]、[设置](../../../raw/current/scripts/prefabs/leif.lua#L178-L179)、[存读](../../../raw/current/scripts/prefabs/leif.lua#L44-L75) |
| 组件 `lootdropper` | 设固定掉落，由死亡状态调用 | 主模拟 | [[reference/components/lootdropper#关键接口]]、[固定表](../../../raw/current/scripts/prefabs/leif.lua#L183-L184)、[死亡状态](../../../raw/current/scripts/stategraphs/SGLeif.lua#L39-L49) |
| 组件 `inspectable`、`drownable`、`acidinfusible` | 调用 `RecordViews()`，接入落水，酸侵蚀用三级效果与 `WEAKER` 倍率组 | 主模拟 | [[reference/components/inspectable]]、[[reference/components/drownable]]、[[reference/components/acidinfusible]]、[挂载](../../../raw/current/scripts/prefabs/leif.lua#L188-L197) |
| Replica `combat`、`health` | 通用组件加入时调用 `ReplicateComponent`，客户端按组件标记恢复。战斗 Replica 记录目标，生命 Replica 提供死亡判定，玩家控制器的目标检查会查战斗 Replica 与目标死亡状态 | 随实体网络构造，服务器仍负责实际战斗与生命结算 | [注册及客户端](../../../raw/current/scripts/entityreplica.lua#L5-L25)、[实例化](../../../raw/current/scripts/entityreplica.lua#L30-L80)、[组件入口](../../../raw/current/scripts/entityscript.lua#L648-L656)、[战斗网络字段](../../../raw/current/scripts/components/combat_replica.lua#L4-L6)、[生命读取](../../../raw/current/scripts/components/health_replica.lua#L130-L146)、[玩家目标消费](../../../raw/current/scripts/components/playercontroller.lua#L1313-L1316) |
| SG／Brain `SGLeif`、`leifbrain` | Brain 负责选墙、追敌和走动，图处理攻击、睡醒和死亡 | 主模拟，先装 SG 再装 Brain | [[reference/stategraphs/SGLeif#关键流程|状态图流程]]、[[reference/mechanisms/ai/leifbrain#关键流程|Brain 优先级]]、[SG 宿主](../../../raw/current/scripts/prefabs/leif.lua#L141-L146)、[Brain 宿主](../../../raw/current/scripts/prefabs/leif.lua#L195-L203) |
| 关联 Prefab `livinglog`、`monstermeat`、`character_fire` | 前两者进固定掉落表。`character_fire` 是依赖并由可燃 helper 配作挂在 `marker` 的火焰 FX | 掉落与可燃组件在主模拟 | [[reference/prefabs/driftwood-livinglog#活木头-livinglog|活木头来源]]、[[reference/prefabs/monstermeat#注册与构造|怪物肉三态]]、[依赖](../../../raw/current/scripts/prefabs/leif.lua#L14-L18)、[可燃配置](../../../raw/current/scripts/prefabs/leif.lua#L153-L156)、[火焰名](../../../raw/current/scripts/standardcomponents.lua#L160)、[火焰 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L285) |
| 资源 `leif` bank、两个 build、音效 | 共用走动、动作、攻击、待机动画包；两个变体各选自己的 build | 公共构造；仅核对声明与使用 | [资源](../../../raw/current/scripts/prefabs/leif.lua#L3-L11)、[bank 和 build](../../../raw/current/scripts/prefabs/leif.lua#L116-L119)、[变体](../../../raw/current/scripts/prefabs/leif.lua#L208-L217) |

## 常见陷阱与限制

- **注册名和标签的筛选范围不同。** 砍伐的唤醒分支、雕像唤醒和种植安抚按 `leif` 标签搜索，同时涵盖两个树精守卫注册名。其他实体如 `mushgnome` 也有此标签与 `sleeper` 组件。模组若只想作用于树精守卫家族，须再按实际 `prefab` 缩小范围。[标签](../../../raw/current/scripts/prefabs/leif.lua#L106-L114)、[两个注册名](../../../raw/current/scripts/prefabs/leif.lua#L216-L217)、[蘑菇地精标签](../../../raw/current/scripts/prefabs/mushgnome.lua#L105-L110)、[蘑菇地精睡眠](../../../raw/current/scripts/prefabs/mushgnome.lua#L178-L181)、[常青树查询](../../../raw/current/scripts/prefabs/evergreens.lua#L407-L417)、[雕像查询](../../../raw/current/scripts/prefabs/leif_idol.lua#L44-L55)、[种植查询](../../../raw/current/scripts/prefabs/pinecone.lua#L11-L19)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验两注册、简中名称、构造与缩放、砍伐与其他运行时转换、仇恨与安抚接线、死亡掉落和烧中改写。
- 未覆盖：静态布局的世界生成选取规则与刷量、活动完整时间配置、存读档复现与网络画面。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
