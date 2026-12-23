---
title: "变异鸟三注册（bird_mutant、bird_mutant_spitter、mutatedbird）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "两个文件各出一族的月亮变异鸟：birds_mutant.lua 的月盲乌鸦与奇形鸟共用一套敌对鸟工厂（跟 swarmTarget、拆玩家骷髅、奇形鸟能喷胆汁），birds_mutant_rift.lua 的亮喙鸟是吃玻璃、清月雹堆积的和平鸟。生成链彼此独立：月暴 Wagstaff 实验防波、月雹后替补与成尸变异、月亮精华液 80/20 替换；两个文件各注册一张**不同键**的掉落表（`bird_mutant`／`bird_mutant_rift`，条目都是 1.00 个 `spoiled_food`），但只有显式走 `GenerateLoot`／`DropLoot` 的路径才产出：两只敌对鸟直接打死不掉（死亡状态不调 `DropDeathLoot`），亮喙鸟走普通鸟死亡状态、必掉一件。三者都被捕鸟陷阱按 `bird` 标签选中，亮喙鸟另用 settrapdata 保存辉煌冷却剩余。"
aliases: ["bird_mutant", "bird_mutant_spitter", "mutatedbird", "月盲乌鸦", "奇形鸟", "亮喙鸟", "Moonblind Crow", "Misshapen Bird", "Bright-Beaked Bird", "变异鸟", "月亮变异鸟", "喷吐鸟"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/birds_mutant.lua", "prefabs/birds_mutant_rift.lua", "prefabs/birds.lua", "prefabs/birdcage.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "components/moonstormmanager.lua", "components/halloweenpotionmoon.lua", "components/halloweenmoonmutable.lua", "components/clock.lua", "components/birdspawner.lua", "components/trap.lua", "components/lootdropper.lua", "components/eater.lua", "components/combat.lua", "componentutil.lua", "brains/bird_mutant_brain.lua", "brains/bird_mutant_rift_brain.lua", "stategraphs/SGbird_mutant.lua", "worldsettings_overrides.lua", "prefabs/madscience_lab.lua", "tuning.lua", "languages/chinese_s.po", "actions.lua", "components/health.lua", "components/mutatedbirdmanager.lua", "components/timer.lua", "prefabs/forest.lua", "simutil.lua", "standardcomponents.lua", "stategraphs/SGbird.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 变异鸟三注册（bird_mutant、bird_mutant_spitter、mutatedbird）

## 快速判断

- 职责与适用：三个注册分布在两个文件，**两个文件之间不共用工厂**：`birds_mutant.lua` 的 `commonPreMain`／`commonPostMain` 被 `runnerfn`／`spitterfn` 复用，出 `bird_mutant`（月盲乌鸦）与 `bird_mutant_spitter`（奇形鸟）；`birds_mutant_rift.lua` 的 `commonfn` 出 `mutatedbird`（亮喙鸟，`crowfn`）。前两者是 `lunar_aligned` 的敌对小型鸟，后者是吃月亮碎片的和平鸟。[两注册](../../../raw/current/scripts/prefabs/birds_mutant.lua#L284-L285)、[一个注册](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L266)
- 优先使用：查「谁会刷它」→ [生成链](#生成链)；查战斗与喷吐 → [行为与战斗](#行为与战斗)；查抓到后能做什么 → [捕捉与存栏](#捕捉与存栏)；查鸟笼里喂什么 → [鸟笼消费](#鸟笼消费)；亮喙鸟＋注能月亮碎片产纯粹辉煌的主章节在 [[reference/prefabs/purebrilliance]]，本页只记触发条件。
- 重要副作用：两个文件各用 `SetSharedLootTable` 注册了**不同键**的表（`bird_mutant`／`bird_mutant_rift`、条目相同：1.00 的 `spoiled_food`），但只有**真正调用 `DropLoot`／显式 `GenerateLoot`** 的路径才产出——亮喙鸟死亡掉落（普通燃烧改写成 `ash`），两只敌对鸟直接打死不掉，须走陷阱饥饿、`MURDER` 或容器腐坏（见[掉落](#掉落与燃烧)）。两个 mutant 带 `canbetrapped`，三者都带 `bird`。[掉落表](../../../raw/current/scripts/prefabs/birds_mutant.lua#L20-L23)、[mutant 死亡状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L94-L107)、[亮喙鸟表](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L22-L25)
- 修改边界：不重写成尸变异系统（尸体计时、gestalt 跟随归 `prefabs/corpses.lua`），不写月暴实验流程（只列相关刷怪波），不写鸟笼与纯粹辉煌的产物机制。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bird_mutant` | `runnerfn()` → `commonPreMain`（实体／物理／音效表／标签／`crow_build` 外观）→ `SetPristine` 端分界 → `trappedbuild`、可燃可冻 → `commonPostMain`（组件与 SG／Brain） | 月盲乌鸦。bank `mutated_crow`、build `bird_mutant_build`；可燃符号 `mooncrow_body`。[工厂](../../../raw/current/scripts/prefabs/birds_mutant.lua#L224-L247)、[外观](../../../raw/current/scripts/prefabs/birds_mutant.lua#L229-L230) |
| `bird_mutant_spitter` | `spitterfn()` → 同一 `commonPreMain` → 覆盖音效表（多一条 `spit_pre`）→ 追加 `bird_mutant_spitter` 标签 → 端分界 → `trappedbuild`、可燃 → 同一 `commonPostMain` → 挂 `inst.LaunchProjectile` | 奇形鸟。bank `mutated_robin`、build `bird_mutant_spitter_build`；唯一有喷吐能力的形态。[工厂](../../../raw/current/scripts/prefabs/birds_mutant.lua#L249-L281)、[喷吐投射物](../../../raw/current/scripts/prefabs/birds_mutant.lua#L30-L52) |
| `mutatedbird` | `crowfn()` → `commonfn()`：实体／物理／标签／`bird_lunar_build`＋宝石发光符号 → `SetPristine` 端分界 → 全部主模拟组件 → `crowfn` 只补 `trappedbuild = "bird_lunar_build"` | 亮喙鸟。另挂 `planarentity`＋`planardamage`（10 点位面伤害）、`timer` 的 `brilliancecooldown`、饲料计数 `_infused_eaten`；**复用普通鸟的 `SGbird`**。[工厂](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L129-L251)、[注册包装](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L253-L260) |

| 共用项 | `bird_mutant`／`bird_mutant_spitter` | `mutatedbird` | 证据 |
|---|---|---|---|
| 标签 | `bird_mutant`、`NOBLOCK`、`soulless`、`hostile`、`monster`、`scarytoprey`、`canbetrapped`、`bird`、`lunar_aligned`（奇形鸟另加 `bird_mutant_spitter`） | `soulless`、`bird`、`lunar_aligned`、`smallcreature`、`bird_mutant_rift`、`gestaltmutant` | [mutant 标签](../../../raw/current/scripts/prefabs/birds_mutant.lua#L140-L148)、[亮喙鸟标签](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L144-L149) |
| 生命／伤害 | `MUTANT_BIRD_HEALTH`＝10、`MUTANT_BIRD_DAMAGE`＝20、间隔 6、范围 2、每 1 秒重选目标（目标距离 16、脱战 30） | `RIFT_BIRD_HEALTH`＝25、`RIFT_BIRD_DAMAGE`＝10＋点位面 10；`SetAttackPeriod`／`SetRange` 都读 `RIFT_BIRD_ATTACK_RANGE`（2），且**没有**重选目标函数 | [mutant 战斗](../../../raw/current/scripts/prefabs/birds_mutant.lua#L184-L199)、[亮喙鸟战斗](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L187-L199)、[mutant 常量](../../../raw/current/scripts/tuning.lua#L6243-L6252)、[rift 常量](../../../raw/current/scripts/tuning.lua#L8864-L8872) |
| 食性 | `FOODTYPE.SEEDS` | `DIET = { FOODTYPE.LUNAR_SHARDS }` | [mutant 食性](../../../raw/current/scripts/prefabs/birds_mutant.lua#L168-L169)、[亮喙鸟食性](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L128-L128)、[赋值](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L178-L179) |
| 睡眠 | `sleeper` 抗性 2，`sleeptestfn = nil`（昼夜都不睡） | 没有 `sleeper` 组件 | [mutant 睡眠](../../../raw/current/scripts/prefabs/birds_mutant.lua#L171-L173) |
| 精神光环 | `-SANITYAURA_SMALL` | 无 `sanityaura` | [mutant 光环](../../../raw/current/scripts/prefabs/birds_mutant.lua#L175-L176) |
| 掉落 | `SetChanceLootTable('bird_mutant')`，键 `bird_mutant` 的共享表 `{spoiled_food, 1.00}`；但 `SGbird_mutant` 的 death 状态不调 `DropDeathLoot`，普通击杀不产出 | `SetChanceLootTable('bird_mutant_rift')`，键 `bird_mutant_rift` 的共享表、条目相同；走 `SGbird` 的 death 状态 `DropDeathLoot`，普通击杀必掉 1 个 | [mutant 接线](../../../raw/current/scripts/prefabs/birds_mutant.lua#L209-L210)、[mutant 死亡状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L94-L107)、[亮喙鸟接线](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L216-L217)、[普通鸟死亡](../../../raw/current/scripts/stategraphs/SGbird.lua#L118-L130) |
| 状态机／Brain | `SGbird_mutant`（`nocorpse`、`nolunarmutate`）＋`bird_mutant_brain` | 普通 `SGbird`（`nocorpse`）＋`bird_mutant_rift_brain` | [mutant SG 与 Brain](../../../raw/current/scripts/prefabs/birds_mutant.lua#L216-L219)、[亮喙鸟 SG 与 Brain](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L235-L237) |

- **名称核验**（`STRINGS.NAMES.<注册名全大写>`，三个 prefab 都没有 `SetPrefabName`／`nameoverride`）：`BIRD_MUTANT`＝**月盲乌鸦**（`Moonblind Crow`）、`BIRD_MUTANT_SPITTER`＝**奇形鸟**（`Misshapen Bird`）、`MUTATEDBIRD`＝**亮喙鸟**（`Bright-Beaked Bird`）。[BIRD_MUTANT](../../../raw/current/scripts/languages/chinese_s.po#L342210-L342212)、[BIRD_MUTANT_SPITTER](../../../raw/current/scripts/languages/chinese_s.po#L342215-L342217)、[MUTATEDBIRD](../../../raw/current/scripts/languages/chinese_s.po#L348855-L348857)
- **月亮变异管理器不在链路里**：`components/mutatedbirdmanager.lua` 是只剩注释的空壳，森林世界把挂载行注释掉了；现役的近名组件 `mutatedbuzzardmanager` 管的是裂隙**秃鹫**，不产这三种鸟。[空壳](../../../raw/current/scripts/components/mutatedbirdmanager.lua#L4-L7)、[注释掉的挂载](../../../raw/current/scripts/prefabs/forest.lua#L742-L745)、[[reference/components/mutatedbirdmanager]]、[[reference/components/mutatedbuzzardmanager]]

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`combat`＋`entitytracker` | 战斗组件按上面数值配置；`entitytracker` 存 `swarmTarget`（月暴实验的静态目标）供 Brain 判断「贴着谁打」 | mutant 两只；亮喙鸟只有 `combat`＋`entitytracker`，没有重选目标 | [[reference/components/combat]]；[mutant 配置](../../../raw/current/scripts/prefabs/birds_mutant.lua#L192-L199)、[目标距离判定](../../../raw/current/scripts/prefabs/birds_mutant.lua#L70-L79) |
| 组件：`eater`＋`cookable`（无） | mutant 只吃种子；亮喙鸟只吃月亮碎片类，地面上会主动找可食物与「月雹堆积」 | 服务端；`CanEat` 要求目标带 `edible` | [[reference/components/eater#关键接口]]；[亮喙鸟挑食](../../../raw/current/scripts/brains/bird_mutant_rift_brain.lua#L46-L60) |
| 组件：`lootdropper` | 两张不同键的共享表（条目相同）；只有显式 `GenerateLoot`／`DropLoot` 的路径产出，燃烧改写仅对 `DropLoot` 生效 | 服务端 | [[reference/components/lootdropper#关键接口]]；[掉落表](../../../raw/current/scripts/prefabs/birds_mutant.lua#L20-L23)、[死亡状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L94-L107) |
| 组件：`inventoryitem`＋`perishable`（经 helper） | 三者都能被活捉入栏；`MakeFeedableSmallLivestock` 挂鲜度（`BIRD_PERISH_TIME` 5 天），`ondropped` 切 `stunned` | 主模拟 | [[reference/components/inventoryitem]]；[mutant 入栏](../../../raw/current/scripts/prefabs/birds_mutant.lua#L201-L214)、[亮喙鸟入栏](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L206-L221) |
| 组件：`trap`（对手侧） | 两个 mutant 带 `canbetrapped` → 兔子陷阱也触发；三者带 `bird` → 捕鸟陷阱触发；`trappable` 保持默认 true，弹起后记录「活鸟」 | 服务端；能否留存看 `trappable` | [[reference/prefabs/traps]]（S3）；[触发与留存](../../../raw/current/scripts/components/trap.lua#L184-L201)、[记录产物](../../../raw/current/scripts/components/trap.lua#L282-L292) |
| 协议：`settrapdata`／`restoredatafromtrap` | 亮喙鸟用它保存／恢复 `brilliancecooldown` 剩余时间（陷阱放回时一并回填） | 仅亮喙鸟实现；兔子用同一协议保存「兔人化」剩余时间 | [设置](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L50-L66)、[陷阱读取](../../../raw/current/scripts/components/trap.lua#L363-L377) |
| 组件：`birdspawner`（世界） | 只有亮喙鸟向世界登记追踪（休眠即删）；mutant 两只不登记 | 主模拟；`enterlimbo`／`onremove` 停止追踪 | [[reference/components/birdspawner]]；[登记](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L225-L230) |
| 组件：`halloweenmoonmutable`（宿主侧） | 普通鸟带这个组件、映射到本页两个 mutant 注册；月亮精华液 `Use` 时替换 | 非本页注册自带 | [[reference/components/halloweenmoonmutable]]、[[reference/components/halloweenpotionmoon]]；[映射](../../../raw/current/scripts/prefabs/birds.lua#L185-L187)、[使用](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L23) |
| 关联 Prefab：`birdcage` | 消费端：投喂产物与饲料计数都在鸟笼侧 | 见 [鸟笼消费](#鸟笼消费) | [判定](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[入笼计数](../../../raw/current/scripts/prefabs/birdcage.lua#L206-L216) |
| 资源：`anim/bird_mutant_build.zip`／`bird_mutant_spitter_build.zip`／`bird_lunar.zip` | 三份 build（mutant 两只共用 `mutated_crow`／`mutated_robin` bank） | 客户端加载 | [mutant 资产](../../../raw/current/scripts/prefabs/birds_mutant.lua#L1-L11)、[亮喙鸟资产](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L1-L6) |

## 关键流程

### 生成链

先排除不存在的链路：`mutatedbirdmanager` 在本快照是空壳、森林只挂 `mutatedbuzzardmanager`（裂隙秃鹫），「管理器刷这几只鸟」不成立。实际入口四处、开关各异：[空壳](../../../raw/current/scripts/components/mutatedbirdmanager.lua#L4-L7)、[挂载现场](../../../raw/current/scripts/prefabs/forest.lua#L742-L745)

| 入口 | 产出与条件 | 开关／上限 | 证据 |
|---|---|---|---|
| 月暴 Wagstaff 实验防波 | 每波 `math.random(3,5)` 只 `bird_mutant` ＋ `math.random(1,3)` 只 spitter，在实验点周围 16–24 格落地并向 `swarmTarget` 靠拢；下一波间隔按实验剩余时间从 15 秒重映射到 7 秒 | 只要求实验附近 `bird_mutant` 少于 16 只；**不查** `SPAWN_MUTATED_BIRDS` | [有 Wagstaff 的波](../../../raw/current/scripts/components/moonstormmanager.lua#L703-L728)、[无 Wagstaff 的波](../../../raw/current/scripts/components/moonstormmanager.lua#L730-L754) |
| 月雹后自然刷鸟替补 | `birdspawner` 选种后，若 `SPAWN_MUTATED_BIRDS_GESTALT` 为真且几率为正，把鸟种换成 `mutatedbird`；几率随「雹后恢复」计时衰减、封顶 ×0.6，海鹦鹉被排除 | 世界设置 `mutated_bird_gestalt` 置 never 时 `SPAWN_MUTATED_BIRDS_GESTALT = false` | [替换](../../../raw/current/scripts/components/birdspawner.lua#L245)、[几率](../../../raw/current/scripts/components/birdspawner.lua#L216-L218)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L3994-L4003) |
| 月亮精华液 | 对带 `halloweenmoonmutable` 的鸟使用 `halloweenpotion_moon`（月亮精华液）：`math.random() < 0.8` 出月盲乌鸦，否则奇形鸟；血量百分比继承，在容器里则替换后交回 | 由疯科学实验室的实验产物提供（2／3／4 瓶，0.5／0.3／0.2） | [映射](../../../raw/current/scripts/prefabs/birds.lua#L185-L187)、[替换](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L35-L80)、[来源](../../../raw/current/scripts/prefabs/madscience_lab.lua#L45-L47)、[数量](../../../raw/current/scripts/prefabs/madscience_lab.lua#L72) |
| 鸟尸体变异 | 月雹砸下的 `birdcorpse` 按 `persists` 与计时器分流：非裂隙路线在延迟后换「变异前」注册——**`crow_build` 出月盲乌鸦，其它 build 出奇形鸟**；裂隙路线换 `mutatedbird`；两条都受各自 tuning 开关与「燃烧中跳过」限制 | `SPAWN_MUTATED_BIRDS`（变异前）／`SPAWN_MUTATED_BIRDS_GESTALT`（裂隙）＋裂隙激活状态 | [尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L262-L286)、[变异判定](../../../raw/current/scripts/componentutil.lua#L1505-L1537)、[替换](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279) |

### 行为与战斗

- 战斗只发生在带上目标之后：`Retarget` 每 1 秒找 `_combat` 目标，但要求「离 `swarmTarget` 不超过 `MUTANT_BIRD_AGGRO_DIST`（15）」，脱战 30；`IsValidTarget` 只放行玩家、玩家领袖的随从、或 `swarmTarget` 本身。[重选](../../../raw/current/scripts/prefabs/birds_mutant.lua#L58-L79)
- `scarytoprey` 在构造期（`commonPreMain` 的标签段）就已加上，所以新生成、还没打过架的变异鸟从一开始就会吓跑小动物；`OnNewCombatTarget` 只补 `inspectable` 并重加该 tag，`OnNoCombatTarget` 才把两者一起移除——掉过一次目标之后才变成「取决于当期有没有目标」。[构造期标签](../../../raw/current/scripts/prefabs/birds_mutant.lua#L140-L148)、[开／关](../../../raw/current/scripts/prefabs/birds_mutant.lua#L83-L94)
- Brain 优先级：恐慌 → 拆 1.3 格内的玩家骷髅（`playerskeleton`＋`HAMMER_workable`，顺手重置攻击冷却）→ 能打就打 → 跟 `swarmTarget` 走（远 15／近 6 的 leash）→ 站旁边 → 恐慌。奇形鸟另插两条：目标在 `MUTANT_BIRD_SPIT_RANGE`（10）内且 `spit_cooldown` 到期时投 `ACTIONS.TOSS`，4 格内先「站定等喷」。[行为表](../../../raw/current/scripts/brains/bird_mutant_brain.lua#L75-L123)、[喷吐条件](../../../raw/current/scripts/brains/bird_mutant_brain.lua#L66-L82)
- 喷吐在 `SGbird_mutant` 里：`TOSS` 进 `shoot`，第 14 帧按目标当时位置生成[[reference/prefabs/water-projectiles#实际发射入口|胆汁弹]]（水平速度按水平距离平方线性计算，重力 -35），并重开 3–6 秒 `spit_cooldown`；近战是 `doattack` → `attack`，第 8 帧结算伤害后立刻 `DropTarget`。[喷吐状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L143-L180)、[发射](../../../raw/current/scripts/prefabs/birds_mutant.lua#L30-L46)、[近战状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L111-L139)
- 亮喙鸟不主动打人：Brain 只有「飞走 → 吃玻璃 → 清月雹堆积」，没有攻击或追击节点；只在夜晚且月相为 `new`（新月）或 `quarter` 时飞走（`quarter` 在盈亏两段循环里都出现，见 [相位循环](../../../raw/current/scripts/components/clock.lua#L38-L50)），或受火焰伤害时飞走；威胁搜索把 `lunar_aligned` 排除在外（同类不会吓跑它）。[Brain](../../../raw/current/scripts/brains/bird_mutant_rift_brain.lua#L20-L88)
- 两只 mutant 昼夜都不睡（`sleeptestfn = nil`、抗性 2），精神光环 -`SANITYAURA_SMALL`；亮喙鸟没有 `sleeper`。[mutant 睡眠与光环](../../../raw/current/scripts/prefabs/birds_mutant.lua#L171-L176)

### 掉落与燃烧

- 两个文件各用 `SetSharedLootTable` 注册了**不同键**的表（`bird_mutant`／`bird_mutant_rift`），条目恰好相同：1 个 1.00 的 `spoiled_food`。**消费端不同**：[mutant 表](../../../raw/current/scripts/prefabs/birds_mutant.lua#L20-L23)、[亮喙鸟表](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L22-L25)、[1.00 语义](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)
  - 亮喙鸟：`SGbird` 的 death 状态调用 `DropDeathLoot()`，普通死亡必掉 1 个（[死亡状态](../../../raw/current/scripts/stategraphs/SGbird.lua#L118-L130)）。
  - 月盲乌鸦／奇形鸟：`SGbird_mutant` 的 death 状态只停移动、把 `persists` 置 false、播死亡动画，没有 `DropDeathLoot`／`GenerateLoot`（[死亡状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L94-L107)）；`health` 的死亡路径也不掉——`CanFadeOut()` 为真时排 2 秒后**启动** `ErodeAway`，后者再用默认 1 秒的侵蚀线程 `Remove`（[health](../../../raw/current/scripts/components/health.lua#L600-L603)、[ErodeAway](../../../raw/current/scripts/simutil.lua#L575-L596)）。**直接打死它们不掉东西。**
  - 会消费这张表的路径：陷阱饥饿（`StartStarvation` 在弹起时用 `GenerateLoot()` 记账，到期落在陷阱位置）（[陷阱](../../../raw/current/scripts/components/trap.lua#L245-L256)）、物品栏里 `MURDER`（直接 `GenerateLoot()` 交给凶手）（[actions](../../../raw/current/scripts/actions.lua#L3186-L3197)）、捕获后放进容器等它腐坏（`onperish` 有持有者才处理：持有者有 `inventory` 或 `container` 且鸟有 `lootdropper` 时，先 `GenerateLoot()`，再移除活鸟并把掉落交给容器；找不到接收容器或鸟缺少 `lootdropper` 时只移除活鸟）（[helper](../../../raw/current/scripts/standardcomponents.lua#L937-L974)）。
- 燃烧改写只在**真正调用 `DropLoot`** 的路径生效：`spoiled_food` 没有熟制替代（`spoiled_food_cooked`／`cookedspoiled_food` 都不存在），亮喙鸟普通燃烧中死亡时这一件退成 `ash`；`MURDER`、陷阱饥饿与容器腐坏都直接给物品、不经 `DropLoot`，不会被改写。两只敌对鸟既然普通死亡不掉，用火与否不影响产出。[mutant 可燃](../../../raw/current/scripts/prefabs/birds_mutant.lua#L241-L242)、[亮喙鸟可燃](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L222-L223)、[逐项顺序](../../../raw/current/scripts/components/lootdropper.lua#L428-L439)

### 捕捉与存栏

- 两个 mutant 同时有 `canbetrapped` 与 `bird`，所以**兔子陷阱与捕鸟陷阱都能触发**；亮喙鸟只有 `bird`，只有捕鸟陷阱能选中。三者都没有把 `trappable` 置 false，弹起后会按 `inventoryitem.trappable` 记成「活鸟物品」并把本体 `Remove`——没有 `safelydisarmedtrap` 分支。[mutant 标签](../../../raw/current/scripts/prefabs/birds_mutant.lua#L146-L147)、[亮喙鸟标签](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L146-L148)、[留存判定](../../../raw/current/scripts/components/trap.lua#L282-L292)
- 亮喙鸟把「还剩多久能再产纯粹辉煌」写进陷阱数据：`settrapdata` 读 `brilliancecooldown` 剩余时间，放回时 `restoredatafromtrap` 重启计时并刷新宝石发光；两个 mutant 只实现 `ontrapped` 里的陷阱符号回调，没有状态需要保存。[读取与恢复](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L50-L66)
- 入栏后按鲜度计时（`BIRD_PERISH_TIME`＝5 天），落地停表并进入 `stunned`；饿死时把 `GenerateLoot()`（即那个腐烂食物）塞进持有者容器。[入栏](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L221)、[helper](../../../raw/current/scripts/standardcomponents.lua#L937-L974)

### 鸟笼消费

- 鸟笼先按食物类型分流：**肉**且笼里是 `bird_mutant` → 掉 `rottenegg`（普通鸟则 `bird_egg`）；**非肉**且是 `bird_mutant` → 掉 `spoiled_food`（普通鸟走种子／粪便分支）。[分流](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L147)
- 笼里是亮喙鸟时规则整体替换：只收 `FOODTYPE.LUNAR_SHARDS`，冷却期间连注能月亮碎片也拒收；每个 `moonglass_charged` 让 `_infused_eaten` ＋1，满 `RIFT_BIRD_EAT_COUNT_FOR_BRILLIANCE`（3）时进入「纯粹辉煌冷却」、只让下一次消化吐一份 `purebrilliance`，冷却 `RIFT_BIRD_BRILLIANCE_TIMER`＝1 个游戏日。[受理条件](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[计数](../../../raw/current/scripts/prefabs/birdcage.lua#L206-L216)、[产出判定](../../../raw/current/scripts/prefabs/birdcage.lua#L112-L121)、[冷却写入](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L93-L97)
- 产物与注能碎片的完整口径（包括纯粹辉煌自身的用途）归 [[reference/prefabs/purebrilliance]]，本页只记「谁触发、什么时候触发」。

## 典型接入

### 让自定义可捕生物在陷阱收起／放回时保留计时器

- 前提与选择：目标带 `inventoryitem`（`trappable` 为真）与 `timer`，且会被陷阱捕获；原版亮喙鸟用的正是这套两点协议——`target.settrapdata(target)` 返回要保存的表，`loot:restoredatafromtrap(data)` 在重新生成同一 prefab 时回填。原版只把**冷却剩余时间**放进去（`brilliance_cooldown`），投喂计数 `_infused_eaten` 是另一条路（走 `OnSave`／`OnLoad`，且键名不对称）。改模组侧即可，无需替换陷阱组件。
- 生效与撤销：只影响此后新生成的实例与陷阱取出的实例；移除模组即恢复。载荷须是可存档的纯数据，不要塞实体引用。
- 原版依据：`DoSpring` 记录 `lootdata = target.settrapdata(target)`（[记录](../../../raw/current/scripts/components/trap.lua#L282-L292)），`Harvest` 在 `SpawnPrefab` 之后立刻 `loot:restoredatafromtrap(self.lootdata)`（[回填](../../../raw/current/scripts/components/trap.lua#L363-L377)）。

```lua
-- modmain.lua：自定义生物被陷阱收起后，放回时接着原来的计时器继续跑
local TIMER = "mytimer"

local function RememberTimer(inst)
    local t = inst.components.timer:GetTimeLeft(TIMER)
    return t ~= nil and { mytime = t } or nil
end

local function RestoreTimer(inst, data)
    if data == nil or data.mytime == nil then
        return
    end
    local timer = inst.components.timer
    if timer:TimerExists(TIMER) then
        -- 工厂可能已经启动同名计时器；StartTimer 遇同名会直接返回
        timer:StopTimer(TIMER)
    end
    timer:StartTimer(TIMER, data.mytime)
end

AddPrefabPostInit("my_creature", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.timer == nil or inst.components.inventoryitem == nil then
        return
    end
    inst.settrapdata = RememberTimer
    inst.restoredatafromtrap = RestoreTimer
end)
```

- 调整与验证：`settrapdata` 用点号调用、`restoredatafromtrap` 用冒号调用（陷阱侧写法如此），所以函数第一个参数都是本体；返回 nil 表示「没有状态要存」，陷阱不会因此报错。`StartTimer` 遇到同名计时器只打印一条提示并直接返回（[timer](../../../raw/current/scripts/components/timer.lua#L36-L40)），所以回填前要先 `StopTimer`；原版亮喙鸟的 `brilliancecooldown` 在工厂里不会预先启动，它的恢复才可以直接 `StartTimer`。示例只覆盖计时器一项，投喂计数不在其中。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：三只变异鸟由 `mutatedbirdmanager` 统一刷出。** 该组件在本快照是空壳、连挂载都被注释；实际刷怪方是 `moonstormmanager`（月暴防波）、`birdspawner`（雹后替补）与成尸链。[空壳](../../../raw/current/scripts/components/mutatedbirdmanager.lua#L4-L7)、[注释](../../../raw/current/scripts/prefabs/forest.lua#L742-L745)
- **边界：月暴防波不看 `mutated_birds` 世界设置。** 只有成尸链与 `birdspawner` 的替补检查 `SPAWN_MUTATED_BIRDS`／`SPAWN_MUTATED_BIRDS_GESTALT`；调成 never 也拦不住 Wagstaff 实验召唤的两只。[开关消费者](../../../raw/current/scripts/componentutil.lua#L1505-L1537)、[防波](../../../raw/current/scripts/components/moonstormmanager.lua#L703-L728)
- **边界：亮喙鸟的攻击间隔取自「范围」常量。** `SetAttackPeriod(TUNING.RIFT_BIRD_ATTACK_RANGE)` 与 `SetRange(...)` 都读这个值（2），`RIFT_BIRD_ATTACK_COOLDOWN`（6）在本工厂没被用到。[战斗配置](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L195-L199)、[常量](../../../raw/current/scripts/tuning.lua#L8869-L8870)
- **边界：亮喙鸟的投喂计数与冷却不是同一份数据。** 计数 `_infused_eaten` 走 `OnSave`／`OnLoad`，但写 `data.infused_eaten`、读 `data._infused_eaten`，重载后计数回到 0；冷却走 `timer`，`settrapdata` 只带冷却剩余、不带计数。[存](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L113-L121)
- **边界：亮喙鸟不是战斗单位。** 它有 `combat` 与 `planardamage`，但 Brain 没有攻击／追击节点，玩家只能主动打它；「会主动打人」只对两只 mutant 成立。[Brain](../../../raw/current/scripts/brains/bird_mutant_rift_brain.lua#L62-L88)
- **误区：打死就一定拿到腐烂食物。** 亮喙鸟是；两只敌对鸟的死亡状态不调 `DropDeathLoot`，直接打死不掉，得靠陷阱饿死、宰杀或容器腐坏。弹起只是「捕获」，产物要等检取或饿死才结算（S3 主章节）。[mutant 死亡状态](../../../raw/current/scripts/stategraphs/SGbird_mutant.lua#L94-L107)、[health 死亡路径](../../../raw/current/scripts/components/health.lua#L600-L603)
- **边界：只有亮喙鸟被世界刷鸟器追踪。** 它休眠后会被 `birdspawner` 删掉（`persists = false`），两个 mutant 不登记追踪、不会因入睡消失；「拖到晚上自动消失」只对亮喙鸟有效。[追踪](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L225-L230)、[删除条件](../../../raw/current/scripts/components/birdspawner.lua#L255-L265)
- **待核验：月暴防波与裂隙激活的组合。** 防波只按实验点距离计数；「裂隙未激活时月暴是否照常开实验」未核验。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/birds_mutant.lua`（285 行）、`prefabs/birds_mutant_rift.lua`（265 行）、两个 `bird_mutant*_brain.lua`、`components/mutatedbirdmanager.lua`；其余核验对象见 `sources`（防波、替补与追踪、成尸变异、月亮精华液替换链、`birdcage` 三条分支、`trap` 的 `settrapdata`、`lootdropper` 逐项改写、`SGbird_mutant` 的 `attack`／`shoot`、两个世界设置与相关常量）；死亡不产出的消费端另核了 `health` 与 `simutil` 的 `ErodeAway`。
- 入口反查（不是「唯一入口」）：`raw/current/scripts` 全目录检索三个注册名，产出侧只有 `moonstormmanager`、`birdspawner`、`corpses_defs`（成尸变异）与 `birds.lua`（月亮精华液映射）；消费侧为 `birdcage`、`birdtrap`（依赖声明）、图鉴与调试命令。检索含动态拼名（`overridemutantprefab` 按 build 返回注册名），未覆盖引擎侧运行期拼接。
- 未覆盖：月暴实验本体、成尸链的 gestalt 跟随与计时、`purebrilliance`／`moonglass_charged` 本体、`mutatedbuzzardmanager` 与裂隙秃鹫。
- 是否运行游戏：未运行；喷吐命中、群体上限 16 与冷却期拒收的手感未复现；27519578 引用迁移沿用（ALL）。

## 相关链接

- 共享主章节：[[reference/prefabs/traps]]（S3）、[[reference/components/lootdropper#关键接口]]（S4）
- 同组页：[[reference/prefabs/birds]]（普通鸟六注册）、[[reference/prefabs/purebrilliance]]（亮喙鸟＋鸟笼产纯粹辉煌）
- 组件：[[reference/components/mutatedbirdmanager]]（空壳考古）、[[reference/components/mutatedbuzzardmanager]]（裂隙秃鹫）、[[reference/components/halloweenmoonmutable]]、[[reference/components/halloweenpotionmoon]]、[[reference/components/birdspawner]]、[[reference/components/eater]]、[[reference/components/combat]]、[[reference/components/inventoryitem]]、[[reference/components/trap]]
- 相邻页：[[reference/prefabs/halloween-potions]]、[[reference/prefabs/ashes-and-charcoal]]、[[reference/prefabs/spoiled-food]]、[[reference/prefabs/bird-egg]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/animal-drops-index|动物掉落与巢材]]
