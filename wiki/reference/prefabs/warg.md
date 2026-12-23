---
title: "座狼、姜饼座狼与黏土座狼"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查座狼、姜饼座狼和黏土座狼的出生路径、召犬和死亡掉落，以及祭坛如何选中黏土阵列、糖霜弹如何碰撞判伤或束缚。"
aliases: ["warg", "gingerbreadwarg", "claywarg", "warg_gooicing", "座狼", "姜饼座狼", "黏土座狼", "姜饼黏液弹", "座狼召唤猎犬", "姜饼座狼怎么出现"]
tags: [prefab, creature, ai, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "mainfunctions.lua", "prefabs/warg.lua", "prefabs/forest.lua", "prefabs/cave.lua", "prefabs/gingerbreadpig.lua", "prefabs/koalefant.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "prefabs/hound.lua", "prefabs/houndwhistle.lua", "prefabs/warg_gooicing.lua", "components/hunter.lua", "components/gingerbreadhunter.lua", "components/playerprox.lua", "components/hounded.lua", "components/prophider.lua", "components/lootdropper.lua", "components/health.lua", "componentutil.lua", "simutil.lua", "standardcomponents.lua", "entityscript.lua", "entityreplica.lua", "stategraphs/SGwarg.lua", "stategraphs/SGgingerbreadpig.lua", "brains/wargbrain.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/wargshrine.lua", "components/leader.lua", "components/pinnable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 座狼、姜饼座狼与黏土座狼

## 快速判断

- 座狼（`warg`）、姜饼座狼（`gingerbreadwarg`）与黏土座狼（`claywarg`）共用 `MakeWarg`、[[reference/stategraphs/SGwarg|座狼状态图]]和 [[reference/mechanisms/ai/wargbrain|座狼行为树]]。普通座狼走普通怪物踪迹结算，姜饼座狼来自冬季盛宴的姜饼猪追踪，黏土座狼由动物足迹的祭坛分支选中。[构造与注册](../../../raw/current/scripts/prefabs/warg.lua#L979-L1112)、[动物追猎](../../../raw/current/scripts/components/hunter.lua#L368-L437)、[姜饼追踪](../../../raw/current/scripts/components/gingerbreadhunter.lua#L173-L218)
- 普通座狼通过战斗嚎叫和追猎结算召犬。黏土座狼在接到 `spawnedforhunt` 时独立布阵，姜饼座狼的召唤数量固定为 0，战斗时能投出 `warg_gooicing`。[普通召犬](../../../raw/current/scripts/prefabs/warg.lua#L717-L743)、[黏土事件与姜饼配置](../../../raw/current/scripts/prefabs/warg.lua#L964-L988)、[糖霜发射](../../../raw/current/scripts/prefabs/warg.lua#L548-L560)
- 召唤、糖霜碰撞和死亡结算走主模拟。在共享状态图里，攻击事件通过门禁只表示进入动作，实际出手由各状态的时间事件执行。[工厂端分界](../../../raw/current/scripts/prefabs/warg.lua#L907-L939)、[攻击选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[时间事件](../../../raw/current/scripts/stategraphs/SGwarg.lua#L420-L449)、[糖霜落地](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L97-L111)

## 注册与构造

`prefablist` 的 `warg` 是加载文件名。文件末尾四次调用 `MakeWarg(data)`，每次返回一个 `Prefab(name, fn, assets, prefabs)`，加载器逐个登记返回值。共同的 `fn` 建立 Transform、AnimState、SoundEmitter、DynamicShadow、Network，设置六面朝向、角色碰撞、基础标签和动画后调用 `SetPristine()`。非主模拟在此之后返回。主模拟继续挂组件，按变体装回调，随后设置 `SGwarg` 和 `wargbrain`。[加载条目](../../../raw/current/scripts/prefablist.lua#L1404)、[加载器](../../../raw/current/scripts/mainfunctions.lua#L171-L205)、[共同初始化](../../../raw/current/scripts/prefabs/warg.lua#L783-L939)、[安装与返回](../../../raw/current/scripts/prefabs/warg.lua#L1041-L1112)。四个生物沿用 `SetPrefabName` 从大写注册键取名的路径，简中名见表内 `.po`。[通用显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[按注册名初始化](../../../raw/current/scripts/entityscript.lua#L840-L844)

| 注册与归属 | 动画 bank／build | 主模拟差异与证据 |
|---|---|---|
| `warg` 座狼，本页主体 | `warg`／`warg_build` | 挂 `sleeper` 和 `prophider`，接 `spawnedforhunt` 及按周围玩家变化的召唤数量。名称取 `STRINGS.NAMES.WARG`。[分支](../../../raw/current/scripts/prefabs/warg.lua#L1018-L1038)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L354554-L354557) |
| `gingerbreadwarg` 姜饼座狼，本页主体 | `warg`／`warg_gingerbread_build` | `gingerbread` 和 `electricdamageimmune` 是实体标签。挂 `sleeper`、叠加 `gingerbread_pigman` 动画 build，选择糖霜回调，`sg.mem.noelectrocute = true`，构造时主动进入 `gingerbread_intro`。名称取 `STRINGS.NAMES.GINGERBREADWARG`。[标签](../../../raw/current/scripts/prefabs/warg.lua#L827-L846)、[分支](../../../raw/current/scripts/prefabs/warg.lua#L979-L988)、[入态](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1063)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346029-L346032) |
| `claywarg` 黏土座狼，本页主体 | `claywarg`／`claywarg` | 出厂进入 `statue`。`spawnedforhunt` 回调布置黏土猎犬阵列，共用 `SpawnHounds` 读到的召唤数量固定为 0。名称取 `STRINGS.NAMES.CLAYWARG`。[专属回调](../../../raw/current/scripts/prefabs/warg.lua#L964-L978)、[安装与注册](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1095)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L344330-L344332) |
| `mutatedwarg` [[reference/prefabs/mutatedwarg|附身座狼]] | `warg`／`warg_mutated_actions` | `lunar_aligned`、`epic`，装 `planarentity`、`planardamage`、`timer`，开启喷焰并允许按数量召唤。关闭此活体自己的留尸／再变异资格。喷焰产物见 [[reference/prefabs/warg_mutated_breath_fx]]。[专属分支](../../../raw/current/scripts/prefabs/warg.lua#L989-L1016)、[留尸标记](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1054)、[返回](../../../raw/current/scripts/prefabs/warg.lua#L1105-L1112)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L348874-L348877) |

## 关联机制导航

| 组件或同步入口 | 实际接入与适用阶段 |
|---|---|
| `combat`、`health`、`locomotor` | 本页三个座狼主体共用基础生命 1800、基础伤害 50、攻击距离设置 4、攻击周期 3 秒、跑速 5.5，黏土跑速取独立常量。实际出手查状态图。[安装](../../../raw/current/scripts/prefabs/warg.lua#L928-L946)、[调参](../../../raw/current/scripts/tuning.lua#L3022-L3033)。参见 [[reference/components/combat]]、[[reference/components/health]]、[[reference/components/locomotor]]。 |
| `leader`、`sleeper`、`prophider` | `leader` 是共同组件，用来接收成功生成且能跟随的猎犬。`sleeper` 装于普通和姜饼座狼，`prophider` 只在普通分支接追猎伪装。[共同组件](../../../raw/current/scripts/prefabs/warg.lua#L923-L930)、[领袖设定](../../../raw/current/scripts/prefabs/warg.lua#L717-L742)、[分支](../../../raw/current/scripts/prefabs/warg.lua#L979-L988)、[伪装组件](../../../raw/current/scripts/prefabs/warg.lua#L1018-L1038)。参见 [[reference/components/leader]]、[[reference/components/sleeper]]、[[reference/components/prophider]]。 |
| `inspectable`、`sanityaura`、`hauntable` | 检视用 `GetStatus`，雕像状态返回 `STATUE`，其余用默认检视。共同负向理智光环 `-TUNING.SANITYAURA_LARGE`，作祟值 `TUNING.HAUNT_TINY`。[检视回调](../../../raw/current/scripts/prefabs/warg.lua#L543-L546)、[组件安装](../../../raw/current/scripts/prefabs/warg.lua#L923-L955)、[作祟值](../../../raw/current/scripts/prefabs/warg.lua#L1056-L1057)。参见 [[reference/components/inspectable]]、[[reference/components/sanityaura]]、[[reference/components/hauntable]]。 |
| `burnable`、`propagator`、`freezable` | 本页两主体用 `MakeLargeBurnableCharacter(inst, "swap_fire")`，共同装可燃与传播组件，基础燃烧时间 10 秒，`canlight` 和 `acceptsheat` 均为假。大体型可冻 helper 装抗性 3 的 `freezable`，黏土分支跳过两种 helper。两主体如死亡时正在燃烧，`OnDead` 延长燃烧至状态图接手。[可燃 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L288)、[可冻 helper](../../../raw/current/scripts/standardcomponents.lua#L361-L368)、[调用分界](../../../raw/current/scripts/prefabs/warg.lua#L964-L1043)、[死亡回调](../../../raw/current/scripts/prefabs/warg.lua#L565-L571)。参见 [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/freezable]]。 |
| `lootdropper`、`deathloothandler` | 主模拟构造给本页主体按注册名选共享掉落表，死亡结算由 `SetDeathLootLevel` 按需挂 `deathloothandler`。留尸时先存战利品列表，直接落地时走 `DropLoot`。[安装](../../../raw/current/scripts/prefabs/warg.lua#L951-L956)、[死亡入口](../../../raw/current/scripts/stategraphs/SGwarg.lua#L369-L375)、[动态组件与结算](../../../raw/current/scripts/entityscript.lua#L2173-L2200)。参见 [[reference/components/lootdropper]]。 |
| `combat`／`health` Replica | 两者在白名单中，主模拟 `AddComponent` 触发注册和 `_combat`／`_health` 标记，客户端按反序列化的标记构造相应 Replica。客户端从共同实体构造取得外观与网络实体，主模拟负责 SG、Brain 及实际战斗组件。[组件入口](../../../raw/current/scripts/entityscript.lua#L632-L657)、[Replica 规则](../../../raw/current/scripts/entityreplica.lua#L5-L85)、[宿主分界](../../../raw/current/scripts/prefabs/warg.lua#L907-L946)、[SG／Brain](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1063) |
| 变体显示资源与同步 | 两主体共用 `vargr.fsb` 和 `warg_actions.zip`，各自模型 build 单独声明，姜饼另声明 `warg_gingerbread.zip`。黏土眼焰及附身八面过渡各有专属 netvar。黏土眼焰在 dirty 回调中建立／移除跟随符号的本地 `eyeflame`，独立服务器只处理光与声音。附身的喷焰池和同步详见 [[reference/stategraphs/SGwarg]]。[资源](../../../raw/current/scripts/prefabs/warg.lua#L795-L810)、[专属网络字段和 FX](../../../raw/current/scripts/prefabs/warg.lua#L838-L903)、[眼焰回调](../../../raw/current/scripts/prefabs/warg.lua#L407-L447) |

## 关键流程

### 动物足迹生成普通座狼

[[reference/prefabs/animal-tracking#最终猎物|动物足迹的最终猎物]]由世界 `hunter` 选名。节庆神龛和春雨沙暴条件有更早分支，选到普通怪物路径时才会在座狼与钢羊之间分流。月裂隙传送门活跃且未击败附身座狼可让普通怪物分支选中座狼。有效落点上先生成猎物，之后用 `spawnedforhunt` 传 `action`、`score` 等数据。座狼的三种追踪结算都会先模拟考拉象掉两块大肉，并有基础 50% 的机会掉当季象鼻。[选名与派发](../../../raw/current/scripts/components/hunter.lua#L368-L437)、[月裂隙判定](../../../raw/current/scripts/components/hunter.lua#L46-L50)、[座狼回调](../../../raw/current/scripts/prefabs/warg.lua#L375-L405)、[模拟掉落](../../../raw/current/scripts/prefabs/koalefant.lua#L27-L39)

| 怪物追踪得分 | 实际生成与后续 |
|---|---|
| `< 0.25`，`PROP` | `prophider` 让座狼退出现有场景并摆出 `koalefantcorpse_prop`，冬季换冬装 build。定时检查发现最近的合格玩家距离小于 15 时揭露并建议以该玩家为目标。计数耗尽也揭露，且不执行该玩家目标回调。显形进入 `spawn_shake` 后接嚎叫。[判定值](../../../raw/current/scripts/tuning.lua#L976-L977)、[伏击回调](../../../raw/current/scripts/prefabs/warg.lua#L327-L356)、[隐藏与恢复](../../../raw/current/scripts/components/prophider.lua#L48-L132)、[显形状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L339-L365) |
| `0.25 ≤ 分数 < 0.4`，`SLEEP` | 先以随机 `6 ≤ radius_override < 8` 调 `SpawnHounds`，再延迟至初始化完成后给座狼及成功生成、仍有效且有 `sleeper` 的猎犬追加睡意。`SpawnHounds` 可能无返回表，睡眠回调仍先处理座狼，随后把该返回值直接交给 `ipairs`，这条路径在无表时有 Lua 参数错误风险。[计分分流](../../../raw/current/scripts/components/hunter.lua#L400-L424)、[数量阈值](../../../raw/current/scripts/tuning.lua#L976-L977)、[睡眠回调与调度](../../../raw/current/scripts/prefabs/warg.lua#L316-L325)、[追猎分支](../../../raw/current/scripts/prefabs/warg.lua#L391-L401)、[返回值](../../../raw/current/scripts/prefabs/warg.lua#L717-L744) |
| `≥ 0.4`，`SUCCESS` | 同样尝试在随机半径上生成猎犬，并生成真正的 `koalefantcorpse`、启动衰变计时。源码用 `ent.SetMeatPct` 作肉量调整门禁，本版这一尸体工厂实际暴露 `SetMeatPercent`，因此按追踪分数重设肉量的分支未执行。[成功回调](../../../raw/current/scripts/prefabs/warg.lua#L358-L401)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1355-L1371)、[接口挂载](../../../raw/current/scripts/prefabs/corpses.lua#L722-L731) |

### 祭坛追猎与黏土座狼

1. 追踪结算须先找到生成点。座狼神龛装上火炬时向世界派发激活事件，`hunter` 记录激活来源并同时要求 `YOTV` 活动启用。只有座狼神龛条件成立时选 `claywarg`，若蛇年神龛条件也成立则在 `claywarg` 与 `yots_worm_lantern_spawner` 间各以半数机会选取。该分支先于春雨沙暴和普通怪物踪迹选名。猎物落地后收到 `spawnedforhunt`。[激活事件](../../../raw/current/scripts/prefabs/wargshrine.lua#L126-L138)、[记录激活源](../../../raw/current/scripts/components/hunter.lua#L488-L517)、[活动门禁](../../../raw/current/scripts/components/hunter.lua#L569-L575)、[选名和落位](../../../raw/current/scripts/components/hunter.lua#L368-L437)
2. `OnSpawnedForHunt_Clay` 按随机八向取 12 个阵列候选，不读事件里的 `action` 或 `score`。逐点确认地图可通行，再检查近处没有贴得太近的无 `locomotor` 实体或雕像，搜索排除物品和 FX 等标签。成功点才移开贴近地面的物品、生成 [[reference/prefabs/hound#黏土猎犬的列阵与活化|黏土猎犬]]、令其采用阵列朝向并把黏土座狼设为领袖。[清理落点和生成](../../../raw/current/scripts/prefabs/warg.lua#L235-L280)、[阵列](../../../raw/current/scripts/prefabs/warg.lua#L282-L314)、[事件挂载](../../../raw/current/scripts/prefabs/warg.lua#L964-L978)
3. `wargbrain` 在雕像状态下检测最近活玩家。距离不足 5 单位时开启 3 秒计时，达时后由 Brain 重评尝试活化。雕像和活化动画都维持障碍碰撞、`notarget` 和无敌，退出活化状态后恢复角色碰撞并尝试设目标。近战由 `SGwarg` 的攻击第 11 帧调用 `DoAttack()`，黏土分支的糖霜回调为空，召犬数为 0。闲置节点可再次发送 `becomestatue`，仅活着且不忙碌时接受。[Brain 判据](../../../raw/current/scripts/brains/wargbrain.lua#L24-L34)、[Brain 优先级](../../../raw/current/scripts/brains/wargbrain.lua#L59-L125)、[回石化门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L205-L209)、[物理和无敌](../../../raw/current/scripts/stategraphs/SGwarg.lua#L235-L263)、[活化状态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L732-L801)、[实际攻击](../../../raw/current/scripts/stategraphs/SGwarg.lua#L420-L440)、[空回调接线](../../../raw/current/scripts/prefabs/warg.lua#L964-L966)
4. 活化后醒着时每 0.5 秒更新随从站位，休眠或重新石化会取消任务，回雕像时若原有任务则按完整阵形重新给随从分点。活化存档写 `reanimated`，预读该标记转 `idle`。死亡入态关眼焰、移除碰撞并掉落下表战利品。`leader` 在死亡时清理未设 `keepdeadleader` 的随从，实体移除时清余下关系。`nocorpse` 令本体走生命组件的消退路径。[队形和调度](../../../raw/current/scripts/prefabs/warg.lua#L475-L541)、[存读档](../../../raw/current/scripts/prefabs/warg.lua#L464-L473)、[死亡](../../../raw/current/scripts/stategraphs/SGwarg.lua#L368-L384)、[领袖死亡](../../../raw/current/scripts/components/leader.lua#L11-L26)、[移除处理](../../../raw/current/scripts/components/leader.lua#L240-L252)、[移除接线](../../../raw/current/scripts/components/leader.lua#L306)、[留尸标记](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1054)、[死亡清场](../../../raw/current/scripts/components/health.lua#L589-L609)

### 姜饼猪追踪生成姜饼座狼

地表世界主模拟在冬季盛宴开启时挂 `gingerbreadhunter`。`StartNewHunt` 先清零共享追猎计数。[[reference/prefabs/gingerbreadpig|姜饼猪]]的 `playerprox` 用默认 `AnyPlayer` 模式，只感应可见的存活玩家，近距 15、远距 45。近距回调记录当时的玩家，猪离开 `scared` 时设置 `chased_by_player`。已触发近距之后，只要仍有合格玩家在 45 单位内，原追赶者单独离开就不会触发远离回调。[盛宴挂载](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)、[开猎清零](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L102)、[距离与活体设置](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L128-L132)、[范围模式](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[范围与可见性](../../../raw/current/scripts/simutil.lua#L159-L172)、[受惊退出](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L117-L119)

远离回调先清 `chased_by_player`，再从原猪位置尝试取五个点。全部成功才增加计数，前四点生成饼干屑，第五点做终点结算，返回后旧猪另换成一份饼干屑。找点失败时保留旧猪，本次调用不会铺路线或增加计数。无论成功与否，回调末尾都清掉记录的玩家。[猪侧回调](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L71)、[取点与计数](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L171)、[前四点与末点](../../../raw/current/scripts/components/gingerbreadhunter.lua#L173-L218)、[实际替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)

计数不超过 3 时，第五点生成下一只被追的猪。超过 3 后用近距回调记下的 `player_chased_by` 执行运气骰，该实体仍有效才传入，缺失时直接用 20% 基础值。骰未中会抽 2～5 个造屋尝试，逐点查是否在地表。终点没有生成任何屋时便生成姜饼座狼，包括骰中直接跳过造屋和尝试落点全部失败两种情况。结算后清零。[基础值](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L11)、[玩家参数](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L71)、[运气公式](../../../raw/current/scripts/componentutil.lua#L2146)、[实际运气判定](../../../raw/current/scripts/componentutil.lua#L2237-L2251)、[终点分流](../../../raw/current/scripts/components/gingerbreadhunter.lua#L184-L216)。建屋路径见 [[reference/prefabs/gingerbreadhouse#追踪怎样抵达姜饼屋]]。

### 索敌、召唤与糖霜

1. 重新索敌按 1 秒设置刷新。`RetargetFn` 在离场、`hidden` 或 `statue` 时退出，排除 `wall`、`warg`、`hound`，并在姜饼的 `intro_state` 附加 `character` 筛选。保持目标另查 40 单位距离、`CanTarget` 及存活。受击回调设置攻击者为目标，并尝试把它分享给附近活着的座狼或猎犬，过滤攻击者恰是对方领袖的情形。[目标回调](../../../raw/current/scripts/prefabs/warg.lua#L169-L201)、[调参](../../../raw/current/scripts/tuning.lua#L3022-L3033)、[接线](../../../raw/current/scripts/prefabs/warg.lua#L932-L939)
2. 普通座狼从基础数量 2 起算，给 30 单位内每个带 `player` 且无 `playerghost` 的实体按生存天数线性加 1～4，模组如设 `spawn_fewer_hounds` 会把每人所加值折半向上取整。以活随从与已登记随从尸体总数为 `F`、加完的数量为 `H`，源码取 `RoundToNearest(log(min(F + H/2, H))/0.4 + 1, 1)`，应用可选 `max_hound_spawns` 上限后再扣掉 `F`。普通猎犬与相关变体的领袖、尸体记录见 [[reference/prefabs/hound#普通猎犬的留尸与变异]]。[数量函数](../../../raw/current/scripts/prefabs/warg.lua#L203-L233)、[基础值](../../../raw/current/scripts/tuning.lua#L3028-L3033)、[尸体计数](../../../raw/current/scripts/prefabs/warg.lua#L746-L766)、[猎犬尸体保存](../../../raw/current/scripts/prefabs/hound.lua#L432-L457)
3. [[reference/mechanisms/ai/wargbrain|行为树]]要求宿主年龄超过 5 秒、候选数为正、有战斗目标，符合时尝试 `dohowl`。Brain 的 15 秒间隔约束节点尝试，普通嚎叫要执行到第 10 帧才调用 `SpawnHounds()`，届时重算数量。世界无 `hounded`、数量不为正或找不到落点都可导致零生成。`SummonSpawn` 按当前世界的配置选种，地表默认用 `hound`、`icehound` 或 `firehound`，洞穴覆盖基础及两季节分支为 `worm`。只给成功生成且带 `follower` 的实体设置领袖。启用 `max_hound_spawns` 的宿主在尝试循环前就按本次 `num` 更新预算，失败落点无退款。追猎的 `SLEEP`／`SUCCESS` 另外直接调用该函数，口哨嚎叫的带次数分支不在第 10 帧生成。[Brain 门禁](../../../raw/current/scripts/brains/wargbrain.lua#L18-L22)、[Brain 调用](../../../raw/current/scripts/brains/wargbrain.lua#L76-L86)、[间隔值](../../../raw/current/scripts/tuning.lua#L3028-L3033)、[嚎叫执行](../../../raw/current/scripts/stategraphs/SGwarg.lua#L594-L652)、[实际召唤](../../../raw/current/scripts/prefabs/warg.lua#L717-L744)、[地表安装](../../../raw/current/scripts/prefabs/forest.lua#L642-L649)、[默认生成配置](../../../raw/current/scripts/components/hounded.lua#L44-L49)、[落点与选种](../../../raw/current/scripts/components/hounded.lua#L364-L458)、[调用默认值](../../../raw/current/scripts/components/hounded.lua#L831-L833)、[洞穴装配](../../../raw/current/scripts/prefabs/cave.lua#L552-L556)、[洞穴选种](../../../raw/current/scripts/prefabs/cave.lua#L240-L245)
4. 姜饼座狼的 `NumHoundsToSpawn` 固定为 0，战斗中可进入独立的 `attack_icing`。青年座狼也用 [[reference/mechanisms/ai/wargbrain]]，其 [[reference/prefabs/warglet|宿主]]加载另一张状态图，用自己的数量与预算规则。[姜饼回调](../../../raw/current/scripts/prefabs/warg.lua#L979-L988)、[糖霜选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)

### 姜饼黏液弹的碰撞与落地

- `warg_gooicing` 单独加载和注册。「姜饼黏液弹」描述其用途，简中表无同名 `STRINGS.NAMES.WARG_GOOICING`。姜饼座狼在可进入攻击且糖霜冷却允许时进 `attack_icing`，完整施放在第 14、17、26、33、42、49 帧各出一发。每发由 `LaunchGooIcing` 创建实体，记录 `_caster`、以随机方向抛出，并把下一次糖霜可用时间推到当前时刻的 10 秒后。该冷却用于选择下一次攻击状态，当前状态的后续发射帧仍执行。[加载](../../../raw/current/scripts/prefablist.lua#L1404-L1405)、[注册](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L114)、[状态选择](../../../raw/current/scripts/stategraphs/SGwarg.lua#L9-L25)、[攻击门禁](../../../raw/current/scripts/stategraphs/SGwarg.lua#L161-L165)、[发射帧](../../../raw/current/scripts/stategraphs/SGwarg.lua#L656-L691)、[发射回调](../../../raw/current/scripts/prefabs/warg.lua#L548-L560)、[调参](../../../raw/current/scripts/tuning.lua#L5180-L5183)
- 主模拟注册物理碰撞并每帧检查落地。碰撞给出的对象须有效、带 `_combat` 且无 `gingerbread`；落地在高度降到碰撞半径加 0.05 时尝试结算，由 `FindEntity` 在 1.5 单位内取一个可见的 `_combat` 对象，另排除 `INLIMBO`、`fire`、`burnt`、`gingerbread`。结算还要求目标具备 `combat`，并排除仍有效的施放者；落地挑到施放者后直接走只溅射分支。[碰撞与落地](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L31-L68)、[工厂与回调](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L70-L114)、[单实体选择](../../../raw/current/scripts/simutil.lua#L31-L42)、[范围](../../../raw/current/scripts/tuning.lua#L5180-L5183)
- 有 `pinnable` 且无 `health` 或仍活着的目标进入 `Stick("goo_icing", splashfxlist)`。`Stick` 内部仍查允许被钉、可见与存活，束缚被拒也只走这一分支。其他合格目标调用 `GetAttacked(caster, 20)`，没有合格目标则只落斑。未被钉的候选从目标位置落斑，其他情况用弹体位置，落斑贴地。结算末尾移除不存档的弹体，已束缚对象后续由自身 `pinnable` 消退或解缚，表现归 [[reference/prefabs/icing_splat_fx|糖霜溅斑]]。[命中分支](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L17-L51)、[弹体存档](../../../raw/current/scripts/prefabs/warg_gooicing.lua#L97-L109)、[束缚检查及解缚](../../../raw/current/scripts/components/pinnable.lua#L110-L179)

### 死亡掉落与留尸

| 主体 | 共享战利品表的固定项与额外条目基础值 |
|---|---|
| 座狼 | 4 怪物肉加两项各 50%，1 犬牙加 66% 和 33% 两项。[掉落表](../../../raw/current/scripts/prefabs/warg.lua#L96-L108) |
| 姜饼座狼 | 5 节日欢愉加 66% 和 33% 两项，2 饼干屑加两项各 50%，1 犬牙加 66% 和 33% 两项。[掉落表](../../../raw/current/scripts/prefabs/warg.lua#L124-L141)。参见 [[reference/prefabs/crumbs]]。 |
| 黏土座狼 | 4 红包加两项各 50%，1 犬牙加 66% 和 33% 两项。[掉落表](../../../raw/current/scripts/prefabs/warg.lua#L110-L122) |

每个额外条目分别掷骰，取值可由 `lootdropper:GetChance` 按有效使用者的运气调整。死亡入态先 `DropDeathLoot()`；已决定留尸时把生成列表存入死亡战利品，之后由尸体携带，直接落地则经过 `DropLoot` 的燃烧转换及冬季盛宴额外结算分支。座狼和姜饼座狼共用 `wargcorpse`，可继承原模型，正常留尸及月裂隙变异都另有门禁，详见 [[reference/stategraphs/SGwarg#死亡留尸与变异入口]]。黏土及附身分支在活体上关闭留尸资格。[每项抽取](../../../raw/current/scripts/components/lootdropper.lua#L173-L226)、[落地分支](../../../raw/current/scripts/components/lootdropper.lua#L415-L467)、[死亡入态与存储](../../../raw/current/scripts/stategraphs/SGwarg.lua#L369-L375)、[结算分路](../../../raw/current/scripts/entityscript.lua#L2173-L2200)、[留尸门禁与承接](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[替换尸体](../../../raw/current/scripts/componentutil.lua#L1546-L1603)、[变体记忆](../../../raw/current/scripts/prefabs/warg.lua#L1045-L1054)

## 验证记录

- 2026-11-22，Steam build `26474873` 源码审阅，核对登记与工厂、组件与端边界、追猎生成、召唤数量与执行、糖霜、死亡掉落与留尸条件。
- 2026-11-29，Steam build `26797476` 核对黏土座狼的祭坛生成、活化与阵列、攻击与清场，以及姜饼黏液弹的出手、命中、表现与清理。
- 未覆盖祭坛的所有激活与停用方式、存读档时序及投射表现。旧版曾用同版既有清单对照座狼变体注册，未运行游戏验证行为。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
