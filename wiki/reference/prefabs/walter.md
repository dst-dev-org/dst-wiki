---
title: "沃尔特（walter）"
created: "2026-12-01"
updated: "2026-12-20"
type: prefab
summary: "定位沃尔特的初始三维、受伤和树群理智、营火讲故事、沃比指令与伙伴恢复，以及角色皮肤的正常和幽灵外观与帽子搭配。"
aliases: [walter, 沃尔特, 沃尔特基础属性, 沃尔特受伤掉理智, 沃尔特讲故事, 沃比指令归属, 沃比口哨, 沃比记箱地图标记, walter_campfire_story_proxy, wobycourier_marker, wobycourier_marker_close, 沃尔特皮肤, walter_20s, walter_ancient, walter_bee, walter_bee_d, walter_bee_p, walter_detective, walter_formal, walter_hazard, walter_ice, walter_lunar, walter_nature, walter_none, walter_pirate, walter_rose, walter_shadow, walter_survivor, walter_ventriloquist, walter_victorian, walter_yule]
tags: [prefab, creature, lifecycle, network-sync]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - prefabs/walter.lua
  - prefabs/campfire.lua
  - prefabs/firepit.lua
  - prefabs/portablefirepit.lua
  - prefabs/player_common.lua
  - tuning.lua
  - components/health.lua
  - components/inventory.lua
  - brains/wobycommon.lua
  - components/hunger.lua
  - components/sanity.lua
  - components/edible.lua
  - components/sleepingbaguser.lua
  - components/temperature.lua
  - components/storyteller.lua
  - components/sanityaura.lua
  - components/focalpoint.lua
  - components/wobycourier.lua
  - prefabs/hats.lua
  - prefabs/bee.lua
  - prefabs/beeguard.lua
  - prefabs/beequeen.lua
  - components/combat.lua
  - prefabs/wormhole.lua
  - prefabs/slingshot.lua
  - prefabs/wobysmall.lua
  - prefabs/wobybig.lua
  - prefabs/wobycommon.lua
  - prefabs/woby_commands_classified.lua
  - prefabs/skilltree_defs.lua
  - prefabs/skilltree_walter.lua
  - actions.lua
  - componentactions.lua
  - componentutil.lua
  - mainfunctions.lua
  - networkclientrpc.lua
  - recipes.lua
  - screens/mapscreen.lua
  - simutil.lua
  - prefabskin.lua
  - prefabskins.lua
  - prefabs/skinprefabs.lua
  - components/skinner.lua
  - networking.lua
  - prefabs/player_common_extensions.lua
  - skins_defs_data.lua
  - skinsutils.lua
reliability: verified
validation: source-reviewed
status: active
---

# 沃尔特（walter）

## 基础属性与固有能力

沃尔特的注册名 `walter` 由 `MakePlayerCharacter` 传给 `Prefab`，简中名取 `STRINGS.NAMES.WALTER`。公共工厂先在主模拟添加三维组件并设默认值，再调用 `walter.lua` 内的 `master_postinit` 覆盖三维。下表为常规生存中新建角色且未点技能时的设置，三种 setter 均把当前值一同重设，读档和之后的结算还会更新当前值。[四个注册](../../../raw/current/scripts/prefabs/walter.lua#L1383-L1386) · [工厂返回](../../../raw/current/scripts/prefabs/player_common.lua#L2972) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L354525-L354527) · [默认设置](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) · [调用角色回调](../../../raw/current/scripts/prefabs/player_common.lua#L2925-L2927)

| 属性 | 未点技能的出生上限 | 实际设置点 |
|---|---:|---|
| 生命 | 130 点 | `TUNING.WALTER_HEALTH` → `health:SetMaxHealth`，刷新 HUD 时处理生命惩罚。[角色设置](../../../raw/current/scripts/prefabs/walter.lua#L1175-L1177) · [常量](../../../raw/current/scripts/tuning.lua#L2745-L2747) · [setter](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 110 点 | `TUNING.WALTER_HUNGER` → `hunger:SetMax`，常规消耗率仍由公共工厂设置。[角色设置](../../../raw/current/scripts/prefabs/walter.lua#L1175-L1177) · [常量](../../../raw/current/scripts/tuning.lua#L2745-L2747) · [setter](../../../raw/current/scripts/components/hunger.lua#L48-L55) |
| 理智 | 200 点 | `TUNING.WALTER_SANITY` 取 `wilson_sanity`，经 `sanity:SetMax` 设置。[常量](../../../raw/current/scripts/tuning.lua#L2745-L2747) · [默认值](../../../raw/current/scripts/tuning.lua#L38-L41) · [setter](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

### 受伤、低生命与树群如何改变理智

- 主模拟监听 `healthdelta`。当事件的 `amount < 0` 时，把该负值乘普通倍率 2（带 `overtime` 时为 1），再乘 `_sanity_damage_protection`，交给 `sanity:DoDelta`。计算读取事件的 `amount`，修改装备保护或发出自定义生命事件时应保留此输入。[回调](../../../raw/current/scripts/prefabs/walter.lua#L543-L547) · [发事件](../../../raw/current/scripts/components/health.lua#L643) · [倍率](../../../raw/current/scripts/tuning.lua#L4948-L4952)
- 自定义理智速率还持续扣除 `(1 - 当前生命 / 含惩罚的生命上限) × 0.2 × 保护倍率` 点每秒。树群每秒更新一次，在 10 世界单位内至少有五个带 `tree` 且无 `burnt`、`stump`、`fire` 的实体时，加 0.1 点每秒。理智组件把这一净速率并入其他持续来源，再乘更新间隔结算。[两条计算](../../../raw/current/scripts/prefabs/walter.lua#L563-L576) · [任务接入](../../../raw/current/scripts/prefabs/walter.lua#L1200-L1206) · [常量](../../../raw/current/scripts/tuning.lua#L4943-L4952) · [比例分母](../../../raw/current/scripts/components/health.lua#L482-L484) · [速率结算](../../../raw/current/scripts/components/sanity.lua#L587-L609)
- 松树先锋队帽子把同一个保护来源设为 0.5，点帽子强化后为 0.25，脱下即移除帽子这项来源。两条失智公式都读取该倍率。角色另分别开启负理智光环、玩家鬼魂和光照理智变化免疫，自定义装备理智回调只读取标为魔法理智的装备。湿度等其他持续来源仍在理智组件里结算。[帽子刷新](../../../raw/current/scripts/prefabs/hats.lua#L1542-L1558) · [脱帽](../../../raw/current/scripts/prefabs/hats.lua#L1579-L1587) · [技能倍率](../../../raw/current/scripts/tuning.lua#L7387-L7388) · [角色设置](../../../raw/current/scripts/prefabs/walter.lua#L1179-L1184) · [装备回调](../../../raw/current/scripts/prefabs/walter.lua#L754-L759) · [持续来源](../../../raw/current/scripts/components/sanity.lua#L526-L548) · [负光环过滤及汇总](../../../raw/current/scripts/components/sanity.lua#L567-L590)

### 道具、进食与伤害标签

- 默认开局随身物品含松树先锋队帽子、可靠的弹弓和鹅卵石。两端的 `pebblemaker`、`pinetreepioneer` 标签供弹弓、基础弹药、帽子与帐篷卷的配方检查。弹弓装备另检查 `slingshot_sharpshooter`。[角色标签](../../../raw/current/scripts/prefabs/walter.lua#L1134-L1142) · [初始物品表](../../../raw/current/scripts/tuning.lua#L3478) · [配方](../../../raw/current/scripts/recipes.lua#L211-L215) · [装备限制](../../../raw/current/scripts/prefabs/slingshot.lua#L543)
- 什锦干果 `trailmix` 亲和把该食物的饥饿收益乘 2.2，倍率由 `edible:GetHunger(eater)` 读取食用者的 `foodaffinity`。睡袋使用者的 0.5 倍率乘床具每次睡眠结算的饥饿量，生命与理智仍用各自字段。[角色设置](../../../raw/current/scripts/prefabs/walter.lua#L1186-L1190) · [亲和倍率](../../../raw/current/scripts/tuning.lua#L2079) · [食用者读取](../../../raw/current/scripts/components/edible.lua#L96-L118) · [睡眠倍率](../../../raw/current/scripts/tuning.lua#L3089) · [睡眠结算](../../../raw/current/scripts/components/sleepingbaguser.lua#L79-L99)
- 吃下有效的格罗姆黏液（`glommerfuel`）或带 `tallbirdegg` 标签的有效食物时，角色登记 `animqueueover` 监听。回调先移除监听，仅在 `AnimDone()` 为真时推送 `singsong`。[进食到唱歌](../../../raw/current/scripts/prefabs/walter.lua#L550-L561)
- 蜜蜂、蜂后、蜂卫的攻击回调为 `allergictobees` 提供 10 点基础额外伤害项，实际命中仍走战斗结算。普通虫洞在检查到 `nowormholesanityloss` 时跳过其理智扣除。[蜜蜂](../../../raw/current/scripts/prefabs/bee.lua#L56-L58) · [蜂后](../../../raw/current/scripts/prefabs/beequeen.lua#L195-L197) · [蜂卫](../../../raw/current/scripts/prefabs/beeguard.lua#L208-L210) · [额外值](../../../raw/current/scripts/tuning.lua#L1109) · [伤害合并](../../../raw/current/scripts/components/combat.lua#L652-L659) · [虫洞](../../../raw/current/scripts/prefabs/wormhole.lua#L45-L47)

### 营火讲故事与光环代理

场景交互收集 `TELLSTORY` 时，要求道具接入 `storytellingprop` 场景动作并带同名标签，行动者带 `storyteller`。普通营火和火坑从右键收集此候选。便携火坑带 `portable_campfire`，行动者也带 `portable_campfire_user` 时改从左键收集，否则仍走右键。沃尔特激活 `walter_camp_fire` 时取得玩家侧的便携火坑标签，停用时移除。[场景动作收集](../../../raw/current/scripts/componentactions.lua#L3245-L3256) · [候选和左右键](../../../raw/current/scripts/componentactions.lua#L872-L878) · [营火](../../../raw/current/scripts/prefabs/campfire.lua#L144-L151) · [火坑](../../../raw/current/scripts/prefabs/firepit.lua#L160-L168) · [便携火坑](../../../raw/current/scripts/prefabs/portablefirepit.lua#L148-L157) · [技能增删标签](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L390-L395)

执行动作时，主模拟经沃尔特的 `storyteller` 组件调用 `TellStory`，由 `StoryToTellFn` 检查夜晚、道具的 `campfire` 标签和 `fueled` 组件，以及燃料非空。确认营火故事表存在后，回调移除已有代理，创建新的 `walter_campfire_story_proxy` 并挂到道具上，然后用 `GetRandomKey` 抽取剧本。[动作入口](../../../raw/current/scripts/actions.lua#L1587-L1591) · [组件挂接](../../../raw/current/scripts/prefabs/walter.lua#L1194-L1196) · [角色执行条件](../../../raw/current/scripts/prefabs/walter.lua#L515-L536) · [道具挂接](../../../raw/current/scripts/prefabs/walter.lua#L1265-L1271)

代理有 Network、不存档，镜头选项开启时可登记为聚焦源。主模拟光环覆盖 4 世界单位，落在范围内时无距离衰减。营火技能提高基础光环值。对讲述者自身，另按范围内其他可见且未死亡或变成鬼魂的玩家数加成。离开夜晚、燃料段降到 0 或道具移除会中止故事。结束回调移除代理，角色被移除也会清理现存代理。镜头组件监听聚焦源的移除并撤销聚焦。[光环与镜头](../../../raw/current/scripts/prefabs/walter.lua#L1255-L1263) · [光环强度及工厂](../../../raw/current/scripts/prefabs/walter.lua#L1273-L1328) · [范围判定](../../../raw/current/scripts/components/sanityaura.lua#L25-L32) · [夜晚和燃料](../../../raw/current/scripts/prefabs/walter.lua#L1234-L1253) · [道具移除与收尾](../../../raw/current/scripts/components/storyteller.lua#L24-L28) · [组件回调](../../../raw/current/scripts/components/storyteller.lua#L51-L75) · [代理移除](../../../raw/current/scripts/prefabs/walter.lua#L505-L511) · [角色移除](../../../raw/current/scripts/prefabs/walter.lua#L685-L695) · [镜头回收](../../../raw/current/scripts/components/focalpoint.lua#L4-L8) · [注册监听](../../../raw/current/scripts/components/focalpoint.lua#L23-L28)

### 沃尔特与沃比各自处理哪些指令

| 从哪里发起 | 接收者及实际执行 |
|---|---|
| 步行时打开沃比轮盘 | 两形态的 `spellbook` 各自装配。玩家的指令代理必须指向此沃比，且实体不在换形。带 HUD 时首开检查 15 世界单位、继续开着检查 18，打开还要通过忙碌检查。小沃比提供抚摸，大沃比提供骑乘和缩小，两形态都有坐下以及按技能出现的条目。抚摸与骑乘走沃尔特作为行动者的缓冲动作，缩小转给沃比的 `TriggerTransformation`，坐下与技能开关由命令代理修改，再供沃比行为读取。[两种轮盘和门禁](../../../raw/current/scripts/prefabs/wobycommon.lua#L382-L429) · [装配](../../../raw/current/scripts/prefabs/wobycommon.lua#L524-L532) · [动作执行者](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L277-L284) · [服务端分派](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L339-L387) |
| 骑在沃比上打开轮盘 | `spellbook` 此时在沃尔特身上，下马和开包生成以沃尔特自己为目标的动作，`DISMOUNT` 调其 `rider:Dismount`，`RUMMAGE` 再把目标换为当前坐骑，缩小、冲跑开关和暗影冲刺开关仍调用指令代理。主模拟监听 `mounted`、`dismounted`。远端等 `isridingdirty` 后再读取坐骑引用，离鞍清条目并关闭正在打开的骑乘轮盘。[提交动作](../../../raw/current/scripts/prefabs/walter.lua#L50-L55) · [动作目标](../../../raw/current/scripts/components/inventory.lua#L2452-L2467) · [下马执行](../../../raw/current/scripts/actions.lua#L4168-L4173) · [坐骑容器分支](../../../raw/current/scripts/actions.lua#L1072-L1074) · [轮盘条目](../../../raw/current/scripts/prefabs/walter.lua#L74-L177) · [启停与延迟刷新](../../../raw/current/scripts/prefabs/walter.lua#L231-L259) · [设置监听](../../../raw/current/scripts/prefabs/walter.lua#L271-L302) · [主模拟事件](../../../raw/current/scripts/prefabs/walter.lua#L1225-L1226) |
| 空手右键口哨 | `setowner` 把选动作函数交给沃尔特的 `playeractionpicker`。在有控制器的正常入口，配送中可越过距离限制提供口哨，平时由本地 HUD 的沃比可见性和 16 世界单位距离分支决定。动作执行调用 `RecallWoby`，取消当前配送，解除坐下或清行为任务，再交给沃比的归队行为。口哨无需配送技能。[选动作](../../../raw/current/scripts/prefabs/walter.lua#L339-L374) · [动作](../../../raw/current/scripts/actions.lua#L6468-L6474) · [召回](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L442-L467) · [实际归队](../../../raw/current/scripts/brains/wobycommon.lua#L384-L413) · [[reference/prefabs/woby#日常指令与权限|沃比日常指令]] |

普通远端轮盘命令经 `RPC.WobyCommand` 从玩家的 `woby_commands_classified` 分派。锁包改普通背包的限制，打开同一个包的其他人会被关闭。沃尔特保留 `baglock`，供下次装配代理时恢复。骑乘时主模拟给沃尔特增加自身保温，下马归零。[RPC](../../../raw/current/scripts/networkclientrpc.lua#L1281-L1293) · [锁包](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L331-L337) · [重接恢复](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L235-L246) · [容器限制](../../../raw/current/scripts/prefabs/wobycommon.lua#L636-L655) · [保温消费者](../../../raw/current/scripts/components/temperature.lua#L254-L260) · [骑乘与下马](../../../raw/current/scripts/prefabs/walter.lua#L650-L669)

骑在沃比上时，`OnAttacked` 先用 `IsEquipmentOnAttackedOrBlocked` 排除符合条件的自身装备来源。其余事件累计 `data.damage` 点伤害，缺该字段时按 4 点计。累计达到 8 点即清零并由坐骑甩人，单次计入 8 点也可触发。未达阈值的事件会启动或重置 5 秒计时，到期清零。[自身装备检查](../../../raw/current/scripts/componentutil.lua#L126-L132) · [累计与触发](../../../raw/current/scripts/prefabs/walter.lua#L631-L648) · [计时刷新与清零](../../../raw/current/scripts/prefabs/walter.lua#L617-L629) · [调优值](../../../raw/current/scripts/tuning.lua#L4955-L4956)

### 沃比的绑定、携带与离开

1. 新角色通过零延时任务生成 `WALTER_STARTING_WOBY`（`wobysmall`）。`LinkToPlayer` 把沃尔特设为跟随领袖，把沃比初始化进饥饿与指令 classified，再把两者绑定到玩家。普通背包及技能开启后的晾晒架由沃比承载。玩家公共 `petleash` 的容量另设为 0。[角色初始化](../../../raw/current/scripts/prefabs/walter.lua#L1190-L1212) · [起始伙伴常量](../../../raw/current/scripts/tuning.lua#L4954) · [生成与放置](../../../raw/current/scripts/prefabs/walter.lua#L578-L612) · [小形态绑定](../../../raw/current/scripts/prefabs/wobysmall.lua#L309-L353) · [大形态绑定](../../../raw/current/scripts/prefabs/wobybig.lua#L694-L738) · [[reference/prefabs/runtime-woby-proxies#饥饿与指令载体的归属与回收|代理绑定与回收]]
2. 换形先从旧实体取出背包与架内物品、解除代理对旧宠物的监听，再由 `ReplacePrefab` 生成对应新形态并移除旧实体。复用代理接到新沃比，重新绑定玩家，`OnWobyTransformed` 更新 `inst.woby` 和移除监听。包内物品尝试按原槽塞回，架上物品在新架就绪后归还。缺架或拒收时在旧位置落地。旧沃比移除可能先安排 1 秒补发，但任务只在 `inst.woby` 仍为空时执行。[小变大](../../../raw/current/scripts/prefabs/wobysmall.lua#L391-L489) · [大变小](../../../raw/current/scripts/prefabs/wobybig.lua#L776-L875) · [替换原语](../../../raw/current/scripts/mainfunctions.lua#L439-L448) · [角色换绑与补发](../../../raw/current/scripts/prefabs/walter.lua#L671-L683)
3. 角色存档保存沃比实体记录与指令开关。读到宠物记录时取消默认生成，尝试恢复实体，重绑成功后载入指令状态。跨分片迁移把恢复的沃比加入 `migrationpets` 并清除保存的坐下标志。存下的开关包括坐下、拾取、觅食、协作、冲跑、暗影冲刺和包锁。正在执行的配送没有进入该指令存档。[保存、加载与迁移](../../../raw/current/scripts/prefabs/walter.lua#L710-L750) · [指令存档字段](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L700-L740)
4. 离开会关普通包并禁开，按玩法的 `drop_everything_on_despawn` 决定掉出全部或仅 `irreplaceable` 物品，晾晒架按相同规则处理。换角传 `true`，强制两处全掉，沃比随后淡出移除。玩家先被移除时，沃比的失去链接回调解锁包、清 `_playerlink` 并刷新技能依赖。两端代理的处理见上方代理页。[离开与换角接入](../../../raw/current/scripts/prefabs/walter.lua#L697-L708) · [小形态掉落及淡出](../../../raw/current/scripts/prefabs/wobysmall.lua#L356-L387) · [大形态掉落及淡出](../../../raw/current/scripts/prefabs/wobybig.lua#L741-L772) · [失去链接](../../../raw/current/scripts/prefabs/wobysmall.lua#L799-L805) · [大形态回调](../../../raw/current/scripts/prefabs/wobybig.lua#L1033-L1039)

### 沃尔特皮肤

下表 19 项都列在 `PREFAB_SKINS.walter`，由 `CreatePrefabSkin` 以 `base_prefab = "walter"`、`type = "base"` 注册。皮肤注册的工厂函数为 `nil`，角色实体仍由 `MakePlayerCharacter("walter", ...)` 创建。19 项的 `ghost_skin` 都映射到 `ghost_walter`。普通模式的 build 见表，简中名取精确 `STRINGS.SKIN_NAMES.<注册名>` 键。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2203-L2224) · [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4098) · [角色工厂入口](../../../raw/current/scripts/prefabs/walter.lua#L1383) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L412005-L412097)

| 主体皮肤键 | 简中名 | 生者 build | 注册 |
|---|---|---|---|
| `walter_20s` | [咆哮者](../../../raw/current/scripts/languages/chinese_s.po#L412005-L412007) | `walter_20s` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14452-L14462) |
| `walter_ancient` | [古代](../../../raw/current/scripts/languages/chinese_s.po#L412010-L412012) | `walter_ancient` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14464-L14474) |
| `walter_bee` | [蜜蜂服装](../../../raw/current/scripts/languages/chinese_s.po#L412015-L412017) | `walter_bee` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14476-L14485) |
| `walter_bee_d` | [嗡嗡男孩头饰](../../../raw/current/scripts/languages/chinese_s.po#L412020-L412022) | `walter_bee_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14487-L14497) |
| `walter_bee_p` | [嗡嗡男孩头饰](../../../raw/current/scripts/languages/chinese_s.po#L412025-L412027) | `walter_bee_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14499-L14510) |
| `walter_detective` | [少年侦探](../../../raw/current/scripts/languages/chinese_s.po#L412030-L412032) | `walter_detective` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14512-L14522) |
| `walter_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L412035-L412037) | `walter_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14524-L14534) |
| `walter_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L412040-L412042) | `walter_hazard` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14536-L14546) |
| `walter_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L412045-L412047) | `walter_ice` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14548-L14558) |
| `walter_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L412050-L412052) | `walter_lunar` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14560-L14570) |
| `walter_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L412055-L412057) | `walter_nature` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14572-L14582) |
| `walter_none` | [沃尔特](../../../raw/current/scripts/languages/chinese_s.po#L412060-L412062) | `walter` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14584-L14593) |
| `walter_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L412065-L412067) | `walter_pirate` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14595-L14605) |
| `walter_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L412070-L412072) | `walter_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14607-L14617) |
| `walter_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L412075-L412077) | `walter_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14619-L14629) |
| `walter_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L412080-L412082) | `walter_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14631-L14641) |
| `walter_ventriloquist` | [话匣子](../../../raw/current/scripts/languages/chinese_s.po#L412085-L412087) | `walter_ventriloquist` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14643-L14653) |
| `walter_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L412090-L412092) | `walter_victorian` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14655-L14665) |
| `walter_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L412095-L412097) | `walter_yule` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14667-L14677) |

- **默认、出生与变鬼。** 原版有效角色的出生请求直接接受本角色的 `_none`，其余基础皮肤同时检查持有权与 `PREFAB_SKINS` 宿主表。服务器新建角色时分别设置服装与基础皮肤，再设为 `normal_skin`。`SetSkinName` 把空字符串转为 `<角色>_none` 并读取 `Prefabs[skin_name].skins`。`SetSkinMode` 按模式取 build、应用到 `AnimState`，同步时仍使用登记名。玩家变鬼入口切到 `ghost_skin`，并切换到 `SGwilsonghost`、改用鬼魂物理。恢复角色外观的 `ApplySkinOverrides` 默认取 `normal_skin`。[出生校验与应用](../../../raw/current/scripts/networking.lua#L214-L223) · [新角色外观](../../../raw/current/scripts/networking.lua#L249-L259) · [读取登记](../../../raw/current/scripts/components/skinner.lua#L577-L592) · [应用与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482) · [动画应用](../../../raw/current/scripts/components/skinner.lua#L43-L48) · [变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L721) · [复活还原](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L358-L364) · [默认模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1831)
- **同 build 的嗡嗡男孩头饰。** `walter_bee_d`（`HeirloomElegant`）与 `walter_bee_p`（`Elegant`、`Woven`）共享 `walter_bee_d` 普通 build，并借用 `walter_bee` 的肖像。沃尔特戴冒险家头巾 `walterhat_nature` 时，帽子按 `skinner.skin_name` 判断。`walter_bee_d` 走 `headbase_walter_hat`，`walter_bee_p` 走普通佩戴分支。换角色外观时，帽子装配的 `base_change_cb` 会重新判断。帽子自身的皮肤和装备效果见 [[reference/prefabs/hats-event#皮肤|松树先锋队帽子皮肤]]。[两项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14487-L14510) · [受限 build 登记](../../../raw/current/scripts/skins_defs_data.lua#L3626-L3628) · [头巾判断](../../../raw/current/scripts/prefabs/hats.lua#L1590-L1628)
- **防化兵借用肖像。** `walter_hazard` 的宿主仍为 `walter`，普通模式用 `walter_hazard`，肖像指向 `wilson_hazard`。Lua 另通过 `AddSkinLinkInput("walter_hazard", "wilson_hazard")` 登记库存关联。[皮肤配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14536-L14546) · [肖像解析](../../../raw/current/scripts/skinsutils.lua#L141-L160) · [库存关联](../../../raw/current/scripts/skins_defs_data.lua#L5084)
- **配套装备与沃比。** `walterhat_nature` 和 `slingshot_bandaged` 各自登记为装备宿主的 `item` 皮肤，弹弓持握符号读取弹弓实体的 `GetSkinBuild()`。沃比的皮肤也登记在 `wobysmall` 或 `wobybig` 上。小沃比和大沃比实际换形时，按旧沃比自己的 build 映射另一形态，把它和 `skin_id` 传给 `ReplacePrefab`。对应入口见 [[reference/prefabs/ranged-weapons#弹弓皮肤|弹弓皮肤]]、[[reference/prefabs/woby#皮肤注册与阵营|沃比皮肤与阵营]]。[帽子注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14768-L14777) · [弹弓注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11733-L11743) · [弹弓持握](../../../raw/current/scripts/prefabs/slingshot.lua#L306-L318) · [小沃比注册例](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10078-L10088) · [大沃比注册例](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19310-L19319) · [小变大](../../../raw/current/scripts/prefabs/wobysmall.lua#L412-L426) · [大变小](../../../raw/current/scripts/prefabs/wobybig.lua#L797-L812)

## 技能树

`BuildAllData` 按角色加载技能数据，沃尔特定义弹药、弹弓改装、童子军、沃比四组。节点前置、技能效果所在实体与投递失败路径见 [[reference/mechanisms/walter-skilltree|沃尔特技能树]]。[公共加载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L299-L310) · [沃尔特面板组](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L155-L161)

| 分支 | 学到后检查哪里 |
|---|---|
| 弹弓改装与弹药 | 改装根节点提供打开改装界面和基础配方的条件。手柄、皮筋、框架节点开放各自的配方。弹药节点影响配方、射击资格、制弹产量和弹药袋权限。[[reference/mechanisms/walter-skilltree#弹弓改装与弹药|配方、改装与发射检查]] |
| 沃比 | 拾取、觅食与协作开关进指令代理，技能效果由沃比行为树和状态图消费。耐力改沃比的饥饿消耗，冲跑与冲刺另有骑手状态图消费。[[reference/mechanisms/walter-skilltree#沃比行动与阵营|沃比节点的消费者]] |
| 童子军 | 强化营火、制绳、急救、帽子等既有接入，并开放沃比零食、晾晒架和配送。[[reference/mechanisms/walter-skilltree#童子军|道具、晾晒架与配送节点]] |

### 记箱地图标记怎样创建与回收

`wobycourier` 组件从创建起就在沃尔特身上。“标记地点”技能指令把沃比当前位置存到玩家的组件，按分片写入玩家的指令代理。房主本机从 `NetworkLocation` 直接收到 `updatewobycourierchesticon`，远端则由坐标脏事件转发。两轴都不是无箱哨兵时，沃尔特的事件回调创建或移动不联网、不存档的 `wobycourier_marker`，其 `MiniMapEntity` 开启代理模式并注册到全局图标表。地图界面从该表读取它作为运送落点入口。[玩家安装](../../../raw/current/scripts/prefabs/walter.lua#L1194-L1198) · [记点指令](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L388-L409) · [同步和清除](../../../raw/current/scripts/components/wobycourier.lua#L9-L26) · [客户端转发](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L862-L872) · [坐标读取](../../../raw/current/scripts/componentutil.lua#L829-L838) · [沃尔特的更新](../../../raw/current/scripts/prefabs/walter.lua#L420-L441) · [父标记工厂](../../../raw/current/scripts/prefabs/walter.lua#L1337-L1359) · [地图界面读取](../../../raw/current/scripts/screens/mapscreen.lua#L1023-L1030)

父标记创建 `wobycourier_marker_close` 并用引擎 `SetParent` 挂接。子标记用同一图标、不启用代理模式，也没有单独登记到全局图标表。两个注册都不存档。更新时若坐标已清除，角色回调移除父标记，沃尔特实体被移除也触发父标记的监听清理。图标表在父标记 `onremove` 时注销。近距标记的 Lua 工厂没有独立销毁回调，其挂接使用引擎父子关系。[子标记构造](../../../raw/current/scripts/prefabs/walter.lua#L1353-L1380) · [两个注册](../../../raw/current/scripts/prefabs/walter.lua#L1385-L1386) · [角色回调中的清理](../../../raw/current/scripts/prefabs/walter.lua#L420-L438) · [图标表注册清理](../../../raw/current/scripts/simutil.lua#L882-L894)

## 验证记录

- 以 Steam build `26797476` 为依据，静态核对角色属性、理智、讲故事、轮盘和口哨、伙伴存读与换绑及三个附带注册的接线。在同版简中 PO 的精确 `NAMES`、通用检查及皮肤名称键中未找到三个内部注册的名称。正文采用职责描述。另核对 19 项角色皮肤的注册与译名、出生与变鬼的外观路径、同 build 头饰的头巾分支及配套实体归属。
- 未覆盖特殊活动模式、实际皮肤资源与库存发放、所有装备搭配、同步时序下标记子实体的引擎回收，以及晾晒与骑乘动画的全状态验证。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
