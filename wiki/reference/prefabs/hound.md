---
title: "猎犬、火焰猎犬、寒冰猎犬、恐怖猎犬、蔷薇狼与黏土猎犬"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查猎犬各变体的索敌、跟随、掉落和转换，以及黏土猎犬怎样活化、月亮石怎样生成月兽猎犬、火焰猎犬死后留下的火怎样判伤和清除。"
aliases: ["hound", "firehound", "icehound", "mutatedhound", "hedgehound", "clayhound", "moonhound", "houndfire", "猎犬", "火焰猎犬", "寒冰猎犬", "恐怖猎犬", "蔷薇狼", "黏土猎犬", "月兽猎犬", "火焰猎犬死亡火堆", "猎犬变异", "猎犬死亡掉落"]
tags: [prefab, creature, ai, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hound.lua", "prefabs/houndmound.lua", "prefabs/hedgehound_bush.lua", "prefabs/houndwhistle.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "mainfunctions.lua", "components/hounded.lua", "components/childspawner.lua", "components/combat.lua", "components/follower.lua", "components/lootdropper.lua", "components/halloweenmoonmutable.lua", "components/halloweenpotionmoon.lua", "entityscript.lua", "entityreplica.lua", "components/combat_replica.lua", "components/follower_replica.lua", "standardcomponents.lua", "stategraphs/SGhound.lua", "componentutil.lua", "tuning.lua", "languages/chinese_s.po", "brains/houndbrain.lua", "brains/moonbeastbrain.lua", "components/moonbeastspawner.lua", "prefabs/moonbase.lua", "prefabs/gargoyles.lua", "prefabs/warg.lua", "prefabs/eyeflame.lua", "components/health.lua", "components/burnable.lua", "components/propagator.lua", "prefabs/dumbbells.lua", "prefabs/lavae.lua", "stategraphs/SGlavae.lua", "scenarios/chest_explosion.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬、火焰猎犬、寒冰猎犬、恐怖猎犬、蔷薇狼与黏土猎犬

## 快速判断

- 七个生物注册共用工厂和 `SGhound`。普通、火焰、寒冰、恐怖猎犬与蔷薇狼启用两栖移动；黏土猎犬用雕像状态链，`moonhound` 用月兽行为树。火焰猎犬死亡抛出的 `houndfire` 单独注册，并能实际传播热量和造成火伤。[共用工厂](../../../raw/current/scripts/prefabs/hound.lua#L460-L611)、[注册表](../../../raw/current/scripts/prefabs/hound.lua#L926-L934)、[火伤](../../../raw/current/scripts/components/propagator.lua#L219-L233)
- 查谁在追、为什么停止追或改去啃尸，先看下文索敌回调和 [[reference/mechanisms/ai/houndbrain|行为树]]。查入状态、出手时点或打断，见 [[reference/stategraphs/SGhound|状态图]]。[战斗接线](../../../raw/current/scripts/prefabs/hound.lua#L555-L561)、[SG 攻击](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L249)
- 生成方面，猎犬袭击由世界的 [[reference/components/hounded]] 管理，猎犬丘由其 `childspawner` 管理，蔷薇从灌木切成战斗体。伤害、掉落、跟随及变异由主模拟处理，共用构造在 `SetPristine` 后划分两端。[世界生成](../../../raw/current/scripts/components/hounded.lua#L408-L465)、[猎犬丘配置](../../../raw/current/scripts/prefabs/houndmound.lua#L175-L189)、[蔷薇转换](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L54-L69)、[端分界](../../../raw/current/scripts/prefabs/hound.lua#L508-L542)

## 注册与构造

`fncommon` 先构建 Transform、AnimState、SoundEmitter、DynamicShadow、Network 和角色碰撞，再添加实体标签、设置 bank／build、挂载 `spawnfader` 并调用 `SetPristine()`。主模拟先加 `locomotor`，再设置 SG、按配置装两栖移动、Brain 和生活／战斗组件。除黏土猎犬外，各生物使用 `hound` 动画 bank。表内血量、基础伤害、攻击周期（秒）和陆上跑速取同版原版调参。[共用工厂](../../../raw/current/scripts/prefabs/hound.lua#L459-L595)、[注册](../../../raw/current/scripts/prefabs/hound.lua#L926-L934)、[数值](../../../raw/current/scripts/tuning.lua#L1500-L1541)

| 注册／游戏名 | 工厂与模型 build | 生命／基础伤害／攻击周期／陆上跑速 | 专属初始化 |
|---|---|---|---|
| `hound` 猎犬 | `fndefault`，`hound_ocean` | 150／20／2／10 | 可冻、可燃，作祟变体池是 `firehound`／`icehound`。开启本厂的尸体月变资格，挂活体药水变异组件。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L613-L632)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346745-L346747) |
| `firehound` 火焰猎犬 | `fnfire`，`hound_red_ocean` | 100／30／2／10 | 可冻抗性设 4，作祟可变 `hound`／`icehound`，死亡回调生成火堆。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L634-L669)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L345540-L345542) |
| `icehound` 寒冰猎犬 | `fncold`，`hound_ice_ocean` | 100／30／2／10 | 生前挂可燃，作祟可变 `firehound`／`hound`，死亡回调播碎冰并给周围可冻实体追加冷量。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L671-L714)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346840-L346842) |
| `mutatedhound` 恐怖猎犬 | `fnmutated`，`hound_mutated` | 100／25／2.5／10 | `lunar_aligned`、`soulless`，可冻可燃，接管变异前尸体保存的归属，支持随原属外部 `childspawner` 保存，`sg.mem.nocorpse = true`。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L797-L836)、[标签](../../../raw/current/scripts/prefabs/hound.lua#L483-L496)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L348870-L348872) |
| `hedgehound` 蔷薇狼 | `fnhedge`，`hound_hedge_ocean` | 50／10／2／10 | `hedge`、`plantcreature`，可冻可燃，燃烧时长和受火伤使用植株生物倍率，死亡为碎裂动画、有 `hedgeitem` 时另行掉奖，禁止留尸且启用受电引燃配置。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L892-L922)、[标签](../../../raw/current/scripts/prefabs/hound.lua#L483-L496)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346520-L346522) |
| `clayhound` 黏土猎犬 | `fnclay`，`clayhound` | 150／20／2／8.5 | 陆生，初始为 `statue`，挂 `clay`、`heavybody`、`electricdamageimmune`，设置 `nocorpse`。专属战利品表，见黏土猎犬节。[标签](../../../raw/current/scripts/prefabs/hound.lua#L483-L491)、[初态与数值](../../../raw/current/scripts/prefabs/hound.lua#L521-L572)、[工厂](../../../raw/current/scripts/prefabs/hound.lua#L776-L795)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L344325-L344327) |
| `moonhound` 猎犬 | `fnmoon`，`hound_ocean` | 150／20／2／10 | 陆生，带 `moonbeast`，用 `moonbeastbrain`，可燃可冻且默认冻结消退时长为 3 秒。显示名覆盖为 `hound`。[行为树加载](../../../raw/current/scripts/prefabs/hound.lua#L55-L56)、[工厂](../../../raw/current/scripts/prefabs/hound.lua#L735-L760)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346745-L346747) |

简中名按对应 `STRINGS.NAMES.*` 的 `msgstr` 取值。「月兽猎犬」在本页用于区分实显同为「猎犬」的 `moonhound`。同文件还注册 `houndfire`（名称键译为「火」），单列于下文。[名称覆盖](../../../raw/current/scripts/entityscript.lua#L687-L692)、[火的名称键](../../../raw/current/scripts/languages/chinese_s.po#L346755-L346757)、[注册](../../../raw/current/scripts/prefabs/hound.lua#L926-L934)

## 关联机制导航

| 类型与对象 | 本厂接入和作用 | 条件与证据 |
|---|---|---|
| `spawnfader` | 客户端分界前加入，世界袭击生成器在生成后调用 `FadeIn()` | [[reference/components/spawnfader]]。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L508-L514)、[生成后淡入](../../../raw/current/scripts/components/hounded.lua#L427-L455) |
| `locomotor`、`embarker`、`amphibiouscreature` | 同一陆地 bank 加 `_water` 为水中 bank，允许跨平台跳跃和海面寻路。入水把陆上跑速与跳距存到实例，跑速改 `HOUND_SWIM_SPEED`（3.5），跳距改 4，离海恢复保存值。embarker 初始速度取共同陆地跑速，设 `antic` | 主模拟，五支均设 `amphibious = true`。[[reference/components/locomotor]]、[[reference/components/embarker]]、[[reference/components/amphibiouscreature]]。[两栖接线](../../../raw/current/scripts/prefabs/hound.lua#L521-L540)、[进入与退出水域](../../../raw/current/scripts/prefabs/hound.lua#L302-L316)、[游速](../../../raw/current/scripts/tuning.lua#L1505) |
| `health`、`combat`、`sanityaura` | 各变体设生命／基础伤害／周期，`combat` 以 3 秒间隔注册索敌回调，另设保留目标函数。共同理智光环为 `-TUNING.SANITYAURA_MED`，黏土雕像待机状态会关闭光环 | 主模拟。[[reference/components/health]]、[[reference/components/combat]]、[[reference/components/sanityaura]]。[接线](../../../raw/current/scripts/prefabs/hound.lua#L549-L561)、[雕像状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L832-L857) |
| `follower`、`entitytracker` | 跟随变更维护玩家忠诚上限和非玩家领袖记录。切到 `mutatedwarg` 时登记 `forcemutate` 和 `wargleader`，移除受击后的离队回调。切到其他非空领袖时清这两个字段并恢复受击离队配置 | 主模拟。[[reference/components/follower]]、[[reference/components/entitytracker]]。[安装](../../../raw/current/scripts/prefabs/hound.lua#L544-L547)、[领袖事件](../../../raw/current/scripts/prefabs/hound.lua#L386-L445)、[组件受击配置](../../../raw/current/scripts/components/follower.lua#L461-L476) |
| `lootdropper`、`inspectable` | 掉落组件接各变体的概率表或奖励回调。检查状态回调读取 SG 的 `statue` 供共同工厂的雕像变体使用 | 主模拟。[[reference/components/lootdropper]]、[[reference/components/inspectable]]。[工厂](../../../raw/current/scripts/prefabs/hound.lua#L563-L567)、[检查状态](../../../raw/current/scripts/prefabs/hound.lua#L339-L342) |
| `eater`、`sleeper`、`hauntable` | 食性是 `MEAT`／`HORRIBLE`，强胃允许怪物肉。睡眠阻力设 3，装睡眠／唤醒回调及 `newcombattarget` 唤醒。三种普通／元素猎犬的作祟走换注册工厂及新生恐慌，恐怖猎犬与蔷薇狼用恐慌 helper | 主模拟。恐怖猎犬虽挂 `eater`，行为树仍跳过找食，见 [[reference/mechanisms/ai/houndbrain]]。[[reference/components/eater]]、[[reference/components/sleeper]]、[[reference/components/hauntable]]。[接线](../../../raw/current/scripts/prefabs/hound.lua#L577-L595)、[作祟后](../../../raw/current/scripts/prefabs/hound.lua#L296-L300)、[换注册 helper](../../../raw/current/scripts/standardcomponents.lua#L1186-L1201)、[GetOnHauntChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1170-L1184)、[DoChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1133-L1167)、[OnHauntPanic](../../../raw/current/scripts/standardcomponents.lua#L1237-L1246)、[MakeHauntablePanic](../../../raw/current/scripts/standardcomponents.lua#L1248-L1253) |
| `burnable`、`propagator`、`freezable` | 中型生物燃烧 helper 同时装 `burnable` 与 `propagator`，可冻 helper 装 `freezable`。猎犬、恐怖猎犬和蔷薇狼两组皆装，寒冰猎犬生前只装燃烧组，火焰猎犬只装可冻组。寒冰猎犬死亡时可临时加 `freezable` 播碎冰效果，随后移除 | 主模拟。[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/freezable]]。[燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L264-L275)、[冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L352-L359)、[各变体](../../../raw/current/scripts/prefabs/hound.lua#L613-L714)、[恐怖猎犬](../../../raw/current/scripts/prefabs/hound.lua#L812-L836)、[蔷薇狼](../../../raw/current/scripts/prefabs/hound.lua#L892-L922) |
| `halloweenmoonmutable`、`homeseeker` | 普通猎犬挂前者，接受月亮精华转换。后者由猎犬丘等 `childspawner` 认领子体时补挂，再保存家实体 | 主模拟。[[reference/components/halloweenmoonmutable]]、[[reference/components/homeseeker]]、[[reference/components/childspawner]]。[变异接线](../../../raw/current/scripts/prefabs/hound.lua#L623-L629)、[认领](../../../raw/current/scripts/components/childspawner.lua#L457-L474) |
| Replica 与同步 | 共用工厂的 `combat`、`follower`、`health` 命中原版可复制组件表。复制入口由 `AddComponent` 调用，客户端反序列化标签后构造相应 Replica。战斗和跟随分别有同步目标与领袖的实体网络变量 | [组件入口](../../../raw/current/scripts/entityscript.lua#L632-L653)、[注册与构造](../../../raw/current/scripts/entityreplica.lua#L5-L59)、[客户端入口](../../../raw/current/scripts/entityreplica.lua#L74-L85)、[战斗目标](../../../raw/current/scripts/components/combat_replica.lua#L1-L6)、[领袖](../../../raw/current/scripts/components/follower_replica.lua#L1-L5) |
| SG 与 Brain | `SetStateGraph("SGhound")`，`SetBrain(custombrain or brain)`。`moonhound` 自选 `moonbeastbrain`，其他生物取 `houndbrain`，其中黏土分支使用自己的优先树 | 主模拟。[[reference/stategraphs/SGhound]]、[[reference/mechanisms/ai/houndbrain]]。[安装](../../../raw/current/scripts/prefabs/hound.lua#L521-L542)、[月兽分支](../../../raw/current/scripts/prefabs/hound.lua#L735-L738)、[黏土优先树](../../../raw/current/scripts/brains/houndbrain.lua#L150-L184) |
| 资源与关联生成物 | 基本陆海动画、五个相应 build 所用动画包及 `sound/hound.fsb` 由原厂声明。两栖跳跃状态可实际生成 [[reference/prefabs/splash_green|绿色水花]]，死亡依各自入口生成产物 | [资源](../../../raw/current/scripts/prefabs/hound.lua#L1-L18)、[bank 与波纹符号](../../../raw/current/scripts/prefabs/hound.lua#L499-L506)、[水花](../../../raw/current/scripts/stategraphs/SGhound.lua#L1016-L1037) |

## 关键流程

### 来袭、巢穴与蔷薇转换

- 世界 `hounded` 默认基本／冬季／夏季模板分别是 `hound`／`icehound`／`firehound`。有可用生成位置才生成，特殊变体需掷中概率、启用对应分支，并落在冬春或夏秋。目标释放流程向新猎犬建议目标，召唤接口另允许调用方后续设置领袖。比较 [[reference/prefabs/warg|座狼与姜饼座狼]] 的召犬差异及 [[reference/prefabs/warglet|青年座狼]] 的波次来源和召唤额度。设置及波次时序见 [[reference/components/hounded]]。[默认模板](../../../raw/current/scripts/components/hounded.lua#L44-L53)、[取模板和生成](../../../raw/current/scripts/components/hounded.lua#L408-L465)、[召唤接口](../../../raw/current/scripts/components/hounded.lua#L823-L833)
- [[reference/prefabs/houndmound|猎犬丘]]有独立的出巢逻辑和受击守卫。守卫路径按世界天数与幸运修正判断季节变体，若带攻击者则将其设为目标，并暂缓首次攻击。日常稀有子体按猎犬丘自身季节表配置。出巢归属和回收由该设施的 `childspawner` 处理。[守卫](../../../raw/current/scripts/prefabs/houndmound.lua#L30-L73)、[日常季节配置](../../../raw/current/scripts/prefabs/houndmound.lua#L87-L99)、[组件配置](../../../raw/current/scripts/prefabs/houndmound.lua#L176-L196)
- [[reference/prefabs/hedgehound-bush|蔷薇]]变身动画结束才移去灌木、原地生成 `hedgehound`、传 `hedgeitem` 并让新生物进 `hit`。击杀持有这一键的蔷薇狼会抛出真实奖励物。奖励与宠物标签分别保存于 `hedgeitem`／`ispet`，读档恢复，带 `ispet` 时进 `idle`。[转换](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L54-L69)、[奖励事件](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)、[存读档](../../../raw/current/scripts/prefabs/hound.lua#L318-L337)

### 索敌、口哨与回家

- 主动搜索排除 `wall`、`houndmound`、`hound`、`houndfriend` 和领袖，候选还须满足 `Combat:CanTarget`。恐怖猎犬另外在主动搜索时排除 `mutantdominant`。普通无主非宠搜 20 单位，宠物或有领袖搜 10 单位。有领袖时一般须离领袖 8 单位内才主动搜、12 单位内才保留目标，非玩家领袖的宠物跳过这两个领袖距离限制。带宠物标签或有领袖的猎犬还须在目标 20 单位内才保留它。[搜索及保留](../../../raw/current/scripts/prefabs/hound.lua#L174-L215)、[距离配置](../../../raw/current/scripts/tuning.lua#L1500-L1513)
- `attacked` 先尝试设攻击者为目标，再向同类分享。`onattackother` 同样分享所攻目标。过滤要求援助者存活，带 `hound` 或 `houndfriend`，且援助者的领袖不是该目标。传给 `ShareTarget` 的基准半径 30 还受 `SpringCombatMod` 修正，最多计五次被接纳的建议，已有目标的默认接收者会跳过。[宿主事件](../../../raw/current/scripts/prefabs/hound.lua#L243-L260)、[事件安装](../../../raw/current/scripts/prefabs/hound.lua#L605-L608)、[分享与建议](../../../raw/current/scripts/components/combat.lua#L187-L237)
- [[reference/prefabs/horns-and-whistles|幸运哨子]]在招募发起处排除 `lunar_aligned`，候选还需通过工具的招募上限等门禁。猎犬的玩家领袖忠诚上限为 `HOUNDWHISTLE_EFFECTIVE_TIME × 1.5`（原版 60 秒），工具每次传入的基础忠诚时长是该常量加随机值，再由跟随组件按领袖倍率和上限结算。非玩家领袖经跟踪器记录，活着且被追踪领袖也活着时，分离后可安排 0.2 秒恢复联系。[吹哨与忠诚时间](../../../raw/current/scripts/prefabs/houndwhistle.lua#L6-L35)、[上限及恢复](../../../raw/current/scripts/prefabs/hound.lua#L386-L429)、[常量](../../../raw/current/scripts/tuning.lua#L1942)、[忠诚结算](../../../raw/current/scripts/components/follower.lua#L365-L389)
- 宠物自然睡眠要求非白天、无战斗目标、未燃烧，且无 `homeseeker` 或在家 10 单位内。默认唤醒条件和离领袖达到 8 单位都可触发唤醒。实体在非白天（含黄昏）进入休眠，或白天结束时已休眠，工厂就调用 `DoReturn`。有有效归属的宠物在家也休眠且离家达到 30 单位时传回家附近。非宠物调用家的 `childspawner:GoHome`，由该组件核对外出成员。行为树无领袖时往家附近移动是另一触发路径。[自然睡与醒](../../../raw/current/scripts/prefabs/hound.lua#L144-L171)、[休眠回家](../../../raw/current/scripts/prefabs/hound.lua#L262-L294)、[事件接线](../../../raw/current/scripts/prefabs/hound.lua#L597-L603)、[巢穴接收](../../../raw/current/scripts/components/childspawner.lua#L701-L715)、[距离比较](../../../raw/current/scripts/entityscript.lua#L1439-L1441)

### 死亡与掉落

| 变体 | 普通表的基准物品 | 额外死亡效果 |
|---|---|---|
| 猎犬 | 怪物肉 ×1，犬牙 12.5% ×1 | 符合留尸条件时可进入尸体流程，见下节。[表](../../../raw/current/scripts/prefabs/hound.lua#L110-L114)、[接线](../../../raw/current/scripts/prefabs/hound.lua#L563-L564) |
| 火焰猎犬 | 怪物肉 ×1、犬牙 ×1、红宝石 20% ×1 | `death` 监听在死因非 `file_load` 时抛出 3 个下节的 `houndfire`。[表](../../../raw/current/scripts/prefabs/hound.lua#L116-L121)、[事件](../../../raw/current/scripts/prefabs/hound.lua#L634-L669) |
| 寒冰猎犬 | 怪物肉 ×1、犬牙 ×2、蓝宝石 20% ×1 | `death` 监听在死因非 `file_load` 时播碎冰并移除用于表现的 `freezable`。为半径 4 内带 `freezable` 标签、未命中 `FX`／`NOCLICK`／`DECOR`／`INLIMBO` 排除且仍有组件的对象调用 `AddColdness(2)`。最终是否冻住取决于受体抗性。[表](../../../raw/current/scripts/prefabs/hound.lua#L123-L129)、[范围和排除](../../../raw/current/scripts/prefabs/hound.lua#L149-L150)、[事件](../../../raw/current/scripts/prefabs/hound.lua#L671-L711) |
| 恐怖猎犬 | 怪物肉 ×1、犬牙 ×2 | 专属表，`nocorpse` 禁用留尸。[表](../../../raw/current/scripts/prefabs/hound.lua#L137-L142)、[接线](../../../raw/current/scripts/prefabs/hound.lua#L819-L833) |
| 蔷薇狼 | 共同概率表清空 | 持有 `hedgeitem` 时由自己监听的 `death` 生成并抛出该项，随即清空字段。碎裂动画由 `death_shatter` 控制，留尸被禁用。[奖励回调](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)、[接线](../../../raw/current/scripts/prefabs/hound.lua#L892-L922)、[碎裂动画](../../../raw/current/scripts/stategraphs/SGhound.lua#L685-L709) |

表中低于 100% 的概率按每条独立检定，实际可受幸运行为影响。普通掉落走 `DropLoot` 时还会处理燃烧状态和烧毁替代项。符合留尸条件时，死亡状态先把生成的物品表转存，再随尸体处理，动画和替换条件见 [[reference/stategraphs/SGhound#死亡留尸与特殊恢复|死亡状态链]]。物品用途见 [[reference/prefabs/houndstooth|犬牙]]、[[reference/prefabs/monstermeat|怪物肉]]。[概率与幸运](../../../raw/current/scripts/components/lootdropper.lua#L173-L226)、[直接掉落及烧毁](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)、[转存接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

### 普通猎犬的留尸与变异

1. **资格。** 通用留尸需要有 `corpse` 状态且未设 `sg.mem.nocorpse`。满足这一步后，强制留尸可直接通过，通常燃烧会拦下留尸，再看世界尸体保留策略或变异资格。五种生物中只有 `hound` 在工厂打开 `canlunarmutate`，供前裂隙变异链使用。还要检查 `SPAWN_MUTATED_HOUNDS` 和当时是否在水中。其他可留尸条件成立时，留尸与能否月变可以不同。[宿主配置](../../../raw/current/scripts/prefabs/hound.lua#L524-L525)、[普通猎犬](../../../raw/current/scripts/prefabs/hound.lua#L613-L629)、[尸体资格](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[月变门禁](../../../raw/current/scripts/componentutil.lua#L1505-L1521)、[留尸分支](../../../raw/current/scripts/componentutil.lua#L1546-L1560)
2. **变异与归属。** `mutatedwarg` 成为领袖可将 `forcemutate` 设真。在符合上述月变前置门槛的情况下，该字段跳过后面的概率判定。变成 `houndcorpse` 时会带走已生成的掉落表，并记仍有效且存活的座狼领袖与归属家。前裂隙复生计时到期时，仍持久化且清醒的尸体走 SG 变异流程，生成 `mutatedhound`，后者通过 `LoadCorpseData` 恢复领袖与巢穴认领并清理尸体追踪项。尸体实体若处于休眠，则直接原位 `ReplacePrefab`，这条替换调用只搬位置。[领袖配置与保存](../../../raw/current/scripts/prefabs/hound.lua#L432-L457)、[尸体替换](../../../raw/current/scripts/componentutil.lua#L1563-L1603)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L328-L359)、[复生计时](../../../raw/current/scripts/prefabs/corpses.lua#L355-L382)、[变异分流](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279)、[休眠替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[调取归属](../../../raw/current/scripts/prefabs/hound.lua#L797-L836)
3. **活体转换。** [[reference/prefabs/halloween-potions|月亮精华液]]的药水组件可调用普通猎犬的 `halloweenmoonmutable:Mutate`。变异组件要求宿主未死，普通分支生成 `mutatedhound`，复制原位置及生命百分比后移除原体。这条路径独立于死亡、留尸和复生计时。[药水入口](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L15-L23)、[工厂](../../../raw/current/scripts/prefabs/hound.lua#L626-L629)、[活体转换](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L77)

### 黏土猎犬的列阵与活化

- [[reference/prefabs/warg#祭坛追猎与黏土座狼|黏土座狼]]消费 `spawnedforhunt` 后按阵列找点，成功落位就生成 `clayhound` 并把座狼设为领袖。它用专属 `houndbrain` 分支，领袖还在雕像状态时继续等待；领袖活化完成后开始一次不足 0.5 秒的随机计时，并在 Brain 重评时递送领袖的当前战斗目标。无领袖时则由最近活玩家距离小于 5 单位触发 3 秒计时，玩家离开范围会清计时。[生成与绑定](../../../raw/current/scripts/prefabs/warg.lua#L263-L313)、[活化选择](../../../raw/current/scripts/brains/houndbrain.lua#L75-L104)
- `statue` 与 `reanimatestatue` 都保持 `notarget`、无敌与障碍碰撞。离开复活动画状态时恢复角色碰撞和可被攻击资格，再尝试设事件传入的目标。实际近战由 `SGhound` 攻击第 16 帧调用 `DoAttack`。有领袖时可在雕像领袖 10 单位内回阵并重新石化，无领袖时有独立的闲置石化分支；这两条 Brain 路径都排在追击之后。保存记录 `reanimated`，预读该标记时从初始雕像状态转 `idle`。[碰撞与无敌](../../../raw/current/scripts/stategraphs/SGhound.lua#L173-L198)、[复活与回石化](../../../raw/current/scripts/stategraphs/SGhound.lua#L832-L954)、[实击](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L237)、[Brain 优先级](../../../raw/current/scripts/brains/houndbrain.lua#L150-L189)、[存档](../../../raw/current/scripts/prefabs/hound.lua#L762-L792)
- 眼焰由状态图切换 `_eyeflames`。联网实体同步这个字段，非专用服的表现端各自创建双眼的本地 `eyeflame` 并跟随骨骼符号，关闭时移除。死亡状态关眼焰、移除碰撞并结算基础 20% 红包、10% 犬牙。`nocorpse` 令本体按生命组件的死亡清场路径消退。[眼焰回调](../../../raw/current/scripts/prefabs/hound.lua#L344-L383)、[本地特效](../../../raw/current/scripts/prefabs/eyeflame.lua#L112-L119)、[死亡状态](../../../raw/current/scripts/stategraphs/SGhound.lua#L685-L709)、[掉落表](../../../raw/current/scripts/prefabs/hound.lua#L131-L135)、[留尸标记](../../../raw/current/scripts/prefabs/hound.lua#L569-L572)、[死亡清场](../../../raw/current/scripts/components/health.lua#L589-L609)

### 月亮石的月兽猎犬

- [[reference/prefabs/moonbase#月兽干扰与中止|月亮石]]充能时启动 [[reference/components/moonbeastspawner]]，补刷的 `moonhound` 或 `moonpig` 登记 `moonbase` 并淡入。扫描带 `hound` 或 `werepig` 的生物，排除 `INLIMBO`、黏土、现有月兽和月岩像。非 `busy` 者当场尝试转换。忙碌时由旧体监听 `newstate`，退出 `busy` 后排零延时任务。停充取消生成器的周期任务，旧体上的监听与已排任务仍可执行。转换入口拦截已死旧体，执行时不再检查充能或 `busy`。[启停](../../../raw/current/scripts/components/moonbeastspawner.lua#L195-L221)、[扫描与延时](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L96)、[补刷](../../../raw/current/scripts/components/moonbeastspawner.lua#L139-L176)
- `werepig` 标签选 `moonpig`，其余合格候选选 `moonhound`。新体沿用位置和朝向并登记石座。旧体发 `detachchild`，新体收 `moontransformed`，随后旧体停止保存、隐藏并调度移除。月兽猎犬进 `taunt`，旧注册名与 `hound` 不同时另生成 `small_puff`。个体名和可转移物品的承接见 [[reference/prefabs/pigman#月猪的月台遭遇|月猪回调]]。[替换入口](../../../raw/current/scripts/components/moonbeastspawner.lua#L25-L40)、[猎犬回调](../../../raw/current/scripts/prefabs/hound.lua#L728-L733)
- 启动时，范围内的 [[reference/prefabs/gargoyle-statues|可疑月岩]]也尝试还原。有足够工作量的猎犬月岩像原地生成 `moonhound` 并进入还原动画，旧像移除碰撞并消退。死亡造型还原后立即调用 `health:Kill()`，剩余工作量过低时直接换表碎裂。[门槛与清理](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L147)、[两种造型](../../../raw/current/scripts/prefabs/gargoyles.lua#L284-L303)
- `moonbeastbrain` 在充能时可选择破坏月亮石，`SGhound` 在 `workmoonbase` 第 16 帧复查 `workable`、扣 1 工作量并生成矿石火花。近战仍由普通攻击状态第 16 帧出手。失去充能后 Brain 可派发 `moonpetrify`，完成充能也会调用组件的强制石化入口，对休眠月兽直接发事件。宿主须活着，且处于非忙碌或休眠状态，才移除自身并随机生成两种猎犬月岩像之一，保留位置和朝向后调用 `Petrify()`。与被追踪的月亮石失联足够久则由 Brain 调用 `health:Kill()`。[选择与派发](../../../raw/current/scripts/brains/moonbeastbrain.lua#L27-L110)、[实际敲打](../../../raw/current/scripts/stategraphs/SGhound.lua#L752-L774)、[实击](../../../raw/current/scripts/stategraphs/SGhound.lua#L221-L237)、[强制入口](../../../raw/current/scripts/components/moonbeastspawner.lua#L179-L191)、[充能结束](../../../raw/current/scripts/prefabs/moonbase.lua#L491-L495)、[石化与造型](../../../raw/current/scripts/prefabs/hound.lua#L716-L726)、[造型池](../../../raw/current/scripts/prefabs/hound.lua#L42-L46)

### 火焰猎犬死亡留下的火

- `houndfire` 的 `fnfiredrop` 建立可被抛出的物品式碰撞与网络实体，主模拟挂 `burnable`、`propagator` 并立即点燃。火焰猎犬正常死亡时用 `SpawnLootPrefab` 生成并抛出三个；有火焰属性的哑铃投掷命中也抛出三个，独立于哑铃本身的范围伤害。普通熔岩虫的两种默认 SG 死亡掉落表、爆炸箱陷阱也有实际掉落路径。[构造](../../../raw/current/scripts/prefabs/hound.lua#L838-L861)、[猎犬事件](../../../raw/current/scripts/prefabs/hound.lua#L634-L644)、[掉落与抛出](../../../raw/current/scripts/components/lootdropper.lua#L382-L402)、[哑铃命中](../../../raw/current/scripts/prefabs/dumbbells.lua#L124-L137)、[熔岩虫掉落表](../../../raw/current/scripts/prefabs/lavae.lua#L14-L30)、[正常死亡](../../../raw/current/scripts/stategraphs/SGlavae.lua#L280-L290)、[冻结死亡](../../../raw/current/scripts/stategraphs/SGlavae.lua#L343-L356)、[箱子陷阱](../../../raw/current/scripts/scenarios/chest_explosion.lua#L23-L49)
- `burnable` 管火焰表现，点燃后启动 `propagator`。后者在扩散更新中向受热目标加热，并对伤害半径内具备 `propagator` 和 `health`、且未禁用热伤的目标调用 `DoFireDamage`。基准伤害半径 3 单位，春季缩放；火伤还经受体的火伤倍率与生命组件结算。[点燃与启动](../../../raw/current/scripts/components/burnable.lua#L369-L389)、[大型扩散参数](../../../raw/current/scripts/standardcomponents.lua#L232-L244)、[扩散与判伤](../../../raw/current/scripts/components/propagator.lua#L174-L233)、[火伤倍率](../../../raw/current/scripts/components/health.lua#L191-L228)
- 工厂设定的燃烧时长为 `6 + math.random() * 6` 秒。自然烧尽走保留的 `DefaultBurntFn`，非海洋点生成灰烬，再移除本体；提前熄灭由 `onextinguish` 直接移除。燃烧组件负责关闭火焰 FX，移除时也执行表现清理。[工厂回调](../../../raw/current/scripts/prefabs/hound.lua#L852-L858)、[大型燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L190-L199)、[烧尽与灰烬](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[计时与耗尽](../../../raw/current/scripts/components/burnable.lua#L291-L310)、[熄灭及清理](../../../raw/current/scripts/components/burnable.lua#L454-L492)、[移除清理](../../../raw/current/scripts/components/burnable.lua#L206-L210)

## 验证记录

- 2026-11-22，Steam build `26474873` 核对了五项注册、简中名、共同和专属组件、世界生成入口、战斗和跟随回调、死亡和变异分支。
- 2026-11-29，Steam build `26797476` 核对黏土猎犬、月兽猎犬与火的注册、名称、实际生成、攻击或火伤、生命周期和清理路径。
- 未覆盖所有玩法触发者、世界生成布景、动画表现及组件通用分支。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
