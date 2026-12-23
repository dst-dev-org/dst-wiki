---
title: "暗影心房与附身暗影心房（shadowheart、shadowheart_infused）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "暗影心房是 HIGH 品质的 SHADOW 插槽物品，拟态箱死亡且首个可变形物恰为心脏时才灌注。附身暗影心房是 PERFECT 品质的活体，可捕获并用作暗影锻造材料。两态插入 WX-78 备用机身后均可驱动暗影心房卷须生成。"
aliases: ["shadowheart", "shadowheart_infused", "shadow_heart_vein", "暗影心房", "附身暗影心房", "暗影心房卷须", "暗影心脏", "注能暗影心脏", "Possessed Shadow Atrium", "Shadow Atrium", "灌注暗影心房", "mimicheart"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowheart.lua", "prefabs/shadowheart_infused.lua", "prefabs/chest_mimic.lua", "stategraphs/SGchest_mimic.lua", "prefabs/fossil_mound.lua", "prefabs/shadowchesspieces.lua", "prefabs/stalker.lua", "stategraphs/SGcharlie_npc.lua", "stategraphs/SGshadowheart_infused.lua", "brains/shadowheart_infusedbrain.lua", "prefabs/wx78_common.lua", "components/trap.lua", "components/inventory.lua", "components/inspectable.lua", "components/stalkermanager.lua", "stringutil.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/shadow_heart_vein.lua", "prefabs/wx78_heartveinspawner.lua", "prefabs/tree_rock_data.lua", "components/socket_shadow_heart.lua", "components/socketholder.lua", "components/periodicspawner.lua", "components/lootdropper.lua", "simutil.lua", "behaviours/runaway.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 暗影心房与附身暗影心房（shadowheart、shadowheart_infused）

## 快速判断

- 职责与适用：`shadowheart` 是可拾取、可镶嵌的暗影插槽材料（HIGH）。`shadowheart_infused` 是灌注／附身后的活体形态（PERFECT），会自主移动、降低周围理智，可作暗影锻造材料。两态插入 WX-78 备用机身都可驱动[暗影心房卷须](#暗影心房卷须)生成。[心脏工厂](../../../raw/current/scripts/prefabs/shadowheart.lua#L37-L79)、[附身态工厂](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L94-L165)
- 优先使用：插槽语义读 [[reference/components/socketable]] 与 [[reference/components/socketholder]]；灌注链见[关键流程](#关键流程获取灌注与转换链)；暗影锻造配方见各装备页（[[reference/prefabs/shadow-battleaxe]]、[[reference/prefabs/beef-bell]]、[[reference/prefabs/saddles]]）。[品质消费](../../../raw/current/scripts/tuning.lua#L7603-L7627)
- 重要副作用：附身态挂 `locomotor`＋`SetBrain`＋`SetStateGraph`，落地进 `stunned` 才可拾取；拟态箱死亡只在库存首个可变形物恰为心脏时，才把它替换为附身心脏掉落（一次至多一个，先命中 tentacle 则转 tentacle）。[掉落替换](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L309)
- 修改边界：本页需整体保留两态差异、灌注唯一来源、客户端 FX 与本地动画的端分界、以及品质／环境例外；缺一会影响结论。客户端附身态会挂一个本地非联网 FX 实体，宿主与 FX 分属不同实体。修改边界不含各装备页的配方细节与主模拟链。[FX L59-L86、工厂 L115-L117](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L59-L86)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `shadowheart` | `fn` 单工厂：网络段（Transform／AnimState／SoundEmitter／Network；`MakeInventoryPhysics`；bank／build `shadowheart`、播 `idle`；`MakeInventoryFloatable`；加 `shadowheart` 标签；双端 `MakeItemSocketable_Client(inst, SOCKETNAMES.SHADOW)`）→ `SetPristine` → 客户端返回 → master 段（`WX78Common.MakeItemSocketable`、品质 `SOCKETQUALITY.HIGH`、inventoryitem 落地／入包回调、inspectable、tradable、`MakeHauntableLaunch`、`OnEntityWake`） | 物品态：可拾取、可镶嵌、有心跳节拍；无 locomotor／SG／Brain。[L37-L79](../../../raw/current/scripts/prefabs/shadowheart.lua#L37-L79)、[注册 L81](../../../raw/current/scripts/prefabs/shadowheart.lua#L81) |
| `shadowheart_infused` | `fn` 单工厂：网络段（同上，但 physics 半径 0.5、`Transform:SetFourFaced()`、加 `canbetrapped`＋`shadowheart` 标签、双端 socketable、非专用服时 `CLIENT_AttachShadowFx`）→ `SetPristine` → 客户端返回 → master 段（品质 `SOCKETQUALITY.PERFECT`、tradable、drownable、inspectable 名称覆盖为 `shadowheart`、lootdropper 掉落自身、sanityaura 负值、inventoryitem `canbepickedup=false`／`trappable=true`／落地进 stunned、locomotor、SG＋Brain、limbo／landed／loot 事件、`MakeHauntable`） | 活体态：会跳、躲避玩家、需打晕才可拾取、可 trapping；品质 PERFECT。[L94-L165](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L94-L165)、[注册 L167](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L167) |
| `shadow_heart_vein` 暗影心房卷须 | 联网地面产物，主模拟挂检视、砍伐和掉落组件，由动画与回调驱动。 | 默认需要 2 点 `CHOP` 工作量。[工厂](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L170-L210)、[注册](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L215)、[调值](../../../raw/current/scripts/tuning.lua#L7618-L7623)、[简中译名](../../../raw/current/scripts/languages/chinese_s.po#L352065-L352067) |

- 名称：`STRINGS.NAMES.SHADOWHEART`＝“暗影心房”（Shadow Atrium）；`STRINGS.NAMES.SHADOWHEART_INFUSED`＝“附身暗影心房”（Possessed Shadow Atrium）。附身态的 `inspectable:SetNameOverride("shadowheart")` 只是**检查台词键覆盖**——让检查文案取 `SHADOWHEART` 的台词，而不是把物品显示名改成未灌注态；`inspectable` 源码注释明确它是 inspect string name、非对象显示名，实体显示名仍走 `GetBasicDisplayName` 的 NAMES 链。标题与译名不随台词覆盖改变。[暗影心房](../../../raw/current/scripts/languages/chinese_s.po#L351940-L351942)、[附身暗影心房](../../../raw/current/scripts/languages/chinese_s.po#L351945-L351947)、[覆盖 L134](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L134)、[inspectable 注释 L1-L21](../../../raw/current/scripts/components/inspectable.lua#L1-L21)、[检查取键 L375](../../../raw/current/scripts/stringutil.lua#L375)、[显示链 L687-L692](../../../raw/current/scripts/entityscript.lua#L687-L692)
- 别名口径：既有 [[reference/components/socketable]] 用「暗影心脏／注能心脏」作俗称，简中实显以本页 .po 为准；两者指同一对物品。[socketable 原版品质参照](../../../raw/current/scripts/prefabs/wx78_common.lua#L715-L743)

## 关键流程：获取／灌注与转换链

本页为主章节，集中写两态的来源与转换；装备页只引用结论。

**1. 未灌注 `shadowheart` 的获取**

- 掉落来源（按类型分，别笼统说「stalker 族同掉落」）：
  - 影子棋子：shadow_rook／knight／bishop 高等级 `lootsetfn` 追加 shadowheart＋暗夜剑＋armor_sanity＋噩梦燃料。[shadowchesspieces L47-L68](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L47-L68)
  - 普通洞穴 stalker：`CaveLootFn` 在 `cavedecay`（衰减）与否两分支都 `AddChanceLoot("shadowheart",1)`；森林变体 `forest_master_postinit` 同样加 shadowheart。[stalker L1558-L1569](../../../raw/current/scripts/prefabs/stalker.lua#L1558-L1569)、[L1602-L1606](../../../raw/current/scripts/prefabs/stalker.lua#L1602-L1606)
  - 中庭 stalker（反例）：`AtriumLootFn` 常规击杀掉 thurible／armorskeleton／skeletonhat 等、**不掉 shadowheart**；只有 `OnLostAtrium` 置 `atriumdecay=true` 后失稳衰减死亡，才掉 shadowheart。别把中庭常规击杀当成未灌注心房来源。[stalker L1003-L1031](../../../raw/current/scripts/prefabs/stalker.lua#L1003-L1031)
  - 附身态另有 NPC 来源：`NPCLootFn`（stalker_npc）无论 npcdecay 与否都掉 `shadowheart_infused`，不是灌注转换。[stalker L1669-L1682](../../../raw/current/scripts/prefabs/stalker.lua#L1669-L1682)
  - 名称提示：源码 prefab 名 `stalker` 的简中是「复活的骨架」（`STRINGS.NAMES.STALKER`＝Reanimated Skeleton），不是「猎犬」。[po L352800-L352802](../../../raw/current/scripts/languages/chinese_s.po#L352800-L352802)
- 插槽用途：作为 SHADOW 插槽材料，品质 HIGH（`tuning` 注释 `SOCKETQUALITY.HIGH == shadowheart`）；与该族 PERFECT 态、nightmarefuel 的 LOW、purehorror 的 MEDIUM 同用 SHADOW 名，由接收方选品质。[L63-L64](../../../raw/current/scripts/prefabs/shadowheart.lua#L63-L64)、[tuning L7590-L7625](../../../raw/current/scripts/tuning.lua#L7590-L7625)
- [[reference/prefabs/fossil_stalker#献心与召唤|化石堆交易]]（消耗心房）：向满级化石堆献 `shadowheart` 或 `shadowheart_infused` 可召唤 stalker。门禁要求物品是两态之一、giver 带 `areaaware`、土堆 `form==1`（错形报 `WRONGSHADOWFORM`）、世界管理器无已登记的 stalker 引用、处于夜晚。献心者在中庭时还需骨架附近有等候的大门，献附身态还要求洞穴世界。管理器在已登记实体移除时才清引用，NPC 或死亡但仍登记的实例会挡住下一次交易。分支结果是：未灌注态在洞穴外生成 `stalker_forest`，洞穴非中庭生成 `stalker`，中庭有待命大门生成 `stalker_atrium`。附身态在洞穴生成 `stalker_npc`。[ItemTradeTest](../../../raw/current/scripts/prefabs/fossil_mound.lua#L27-L43) · [OnAccept](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L81) · [登记与移除](../../../raw/current/scripts/components/stalkermanager.lua#L33-L44) · [存在判断](../../../raw/current/scripts/components/stalkermanager.lua#L63-L65)

**2. 灌注／转换：`shadowheart` → `shadowheart_infused`**

- 唯一源码转换：[[reference/prefabs/mimics#暴躁箱子的显形与还原|暴躁箱子]]（`chest_mimic_revealed`）的 `MORPHABLE_ITEMS` 有两个键——`["shadowheart"]="shadowheart_infused"` 与 `["slingshot_band_tentacle"]="slingshot_band_mimic"`。`loot_setup_fn` 用 `inventory:FindItem(find_morphable)` 取**第一个**匹配任意键的物品（FindItem 按 itemslots→activeitem→溢出容器顺序），命中后 `RemoveItem(morphable,true,true,false)`＋`morphable:Remove()`，把掉落设为 `{对应 newprefab}`。所以灌注的条件是「首个命中的可变形物品恰好是 shadowheart」：若先命中 slingshot_band_tentacle，则转换的是它（变成 slingshot_band_mimic），原心脏保留并随后由死亡状态 `DropEverything(true)` 一起掉落。一次至多转换一个可变形物品；箱中无两者则无替换。[MORPHABLE 与 find L288-L309](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L309)、[FindItem 枚举 L623-L636](../../../raw/current/scripts/components/inventory.lua#L623-L636)、[DropEverything L164-L173](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L164-L173)
- 条件与例外：转换只在拟态箱死亡且库存首个可变形物为心脏时发生，不是「箱里有心脏就灌注」。世界另有直接生成附身态的路径——查理 NPC 仪式 `SpawnPrefab("shadowheart_infused")` 并进 stunned 后抛向玩家、stalker_npc 直接掉 `shadowheart_infused`、附身态自身 lootdropper 掉落自身——这些**不是**灌注转换，别混为同源。[SGcharlie L363-L368](../../../raw/current/scripts/stategraphs/SGcharlie_npc.lua#L363-L368)、[stalker L1669-L1682](../../../raw/current/scripts/prefabs/stalker.lua#L1669-L1682)、[自掉落 L90／L136-L137](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L90)

**3. 附身态 `shadowheart_infused` 的行为与消费**

- 行为链：`SGshadowheart_infused` 的 `locomote` 事件在 idle↔hop 间切换，hop 帧 4 `WalkForward`、帧 19 `StopMoving`；`stunned` 状态 `onenter` 把 `inventoryitem.canbepickedup=true`、`onexit` 恢复 false，超时回 idle；brain 用 `WhileNode` 在 `is_landed` 时优先用 `FindClosestPlayer` 取最近可见玩家，不限活人。`RunAway` 再验目标有效且距离小于 4，距离超过 6 时停下，后备行为为 `StandStill`。[近距判定](../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[选玩家](../../../raw/current/scripts/simutil.lua#L64-L85)、[退避距离](../../../raw/current/scripts/behaviours/runaway.lua#L118-L179)、[SG L1-L108](../../../raw/current/scripts/stategraphs/SGshadowheart_infused.lua#L1-L108)、[brain L4-L31](../../../raw/current/scripts/brains/shadowheart_infusedbrain.lua#L4-L31)
- 落地与沉没：`OnDropped` 进 `stunned`（默认 `GetRandomWithVariance(3,1)` 秒，`onenter` 临时开 `canbepickedup`、`onexit` 还原 false）；`OnLanded` 触发 `drownable:CheckDrownable()`；作为 npcstalker 掉落时 `OnDroppedAsLoot` 进 stunned 并给 10±1 秒覆写时长。[L40-L55](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L40-L55)、[SG stunned L68-L88](../../../raw/current/scripts/stategraphs/SGshadowheart_infused.lua#L68-L88)
- 捕获的三条不同路径（勿混为一谈）：① 普通陷阱捕获——附身态 `inventoryitem.trappable=true`，`Trap:DoSpring` 走 inventoryitem 分支，`lootprefabs={target.prefab}` 记住原 prefab，推 `ontrapped` 后 `target:Remove()` 删除原实例，玩家 `Harvest` 时再 `SpawnPrefab` 该 prefab；② SG 的 `trapped` 事件——工厂只监听 `trapped`（`EventHandler("trapped", …GoToState("trapped"))`）进 trapped 状态做本地表现，它不等于上面的 `ontrapped` 普通捕获结算；③ 陷阱内饿死——`StartStarvation` 用 `lootdropper:GenerateLoot()` 备 `starvedlootprefabs`（附身态 loot 表为 `{shadowheart_infused}`），`OnTrappedStarve` 按该名单重生同 prefab 并 `LongUpdate` 鲜度。[Prefab 监听 L136-L160](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L136-L160)、[DoSpring L282-L305](../../../raw/current/scripts/components/trap.lua#L282-L305)、[Harvest L350-L379](../../../raw/current/scripts/components/trap.lua#L350-L379)、[饥饿重生 L213-L257](../../../raw/current/scripts/components/trap.lua#L213-L257)、[SG trapped L90-L105](../../../raw/current/scripts/stategraphs/SGshadowheart_infused.lua#L90-L105)
- 品质与锻造：PERFECT 品质插槽材料；被 `shadow_battleaxe`、`shadow_beef_bell`、`saddle_shadow` 三条暗影锻造配方（各 ×1）与法杖附魔材料列表消费。[recipes L873-L875](../../../raw/current/scripts/recipes.lua#L873-L875)、[staff_common L555](../../../raw/current/scripts/prefabs/staff_common.lua#L555)
- 环境例外：附身态用于化石堆召唤只在洞穴世界生效（召唤 `stalker_npc`），非洞穴时 `ItemTradeTest` 以 `CANTSHADOWREVIVE` 拒绝。夜晚、形态、areaaware、管理器现有记录与中庭大门等条件见[获取节](#关键流程获取灌注与转换链)。[fossil_mound L35／L65-L69](../../../raw/current/scripts/prefabs/fossil_mound.lua#L35)

### 暗影心房卷须

- **生成。** WX-78 刷新最高 SHADOW 插槽品质时，HIGH 与 PERFECT 都启用[[reference/components/socket_shadow_heart|心房插座组件]]。组件只在非玩家 `wx78_backupbody` 上生成并父挂 `wx78_heartveinspawner`。生成器仅驻主模拟且不存档，首次及通常重排等待 `4 × seg_time` 加从 0 到不足一个 `seg_time` 的随机延迟，默认 120 至不足 150 秒。它在 2 到 6 单位的随机半径上搜索，要求落点周围是陆地、半径 2 内无阻挡实体，并以机身为中心检查 6 单位内同注册计数，搜不到落点时 15 秒后重试。找到落点但已有 4 株时跳过这次，按通常间隔重排。通过两道门后，由 `periodicspawner` 生成并定位卷须。 [品质](../../../raw/current/scripts/prefabs/wx78_common.lua#L701-L737) · [父挂](../../../raw/current/scripts/components/socket_shadow_heart.lua#L1-L13) · [生成器](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L5-L25) · [接线](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L56-L65) · [节长](../../../raw/current/scripts/tuning.lua#L19) · [调值](../../../raw/current/scripts/tuning.lua#L7619-L7623) · [延迟](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) · [落点失败](../../../raw/current/scripts/components/periodicspawner.lua#L142-L147) · [15 秒调值](../../../raw/current/scripts/components/periodicspawner.lua#L9) · [密度门](../../../raw/current/scripts/components/periodicspawner.lua#L150-L177) · [重排](../../../raw/current/scripts/components/periodicspawner.lua#L210-L214) · [生成](../../../raw/current/scripts/components/periodicspawner.lua#L189-L200)
- **采收与清退。** 卷须初始化时按地图拓扑（布局、房间、任务依次匹配）及对应修正从岩树共用权重表抽一个候选。抽中 `EMPTY` 就隐藏展示且不产出。砍完直接生成这个预抽结果，然后播放倒下动画并移除。移除插座组件会删生成器，生成器再向半径 6 内所有有效同标签卷须发清理请求，不检查生成者身份。该路径也释放已抽中的非空掉落，随后休眠株立即删除，醒着的株在动画结束或进入休眠时删除。砍倒与清退都调用 `SpawnLoot`，两条路径都保留预抽字段。已砍倒但仍有效的卷须若被随后清退命中，会再次尝试生成同一份非空掉落。该重叠路径来自源码静态核对，尚未实测。 [拓扑及权重](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L30-L78) · [共用权重表](../../../raw/current/scripts/prefabs/tree_rock_data.lua#L1-L67) · [掉落与砍完](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L81-L115) · [撤组件](../../../raw/current/scripts/components/socket_shadow_heart.lua#L15-L19) · [范围清退](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L28-L38) · [卷须收尾](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L139-L149)
- **读档。** 卷须分别保存已抽掉落、外观型，读档恢复后默认初始化任务会跳过已选掉落。生成器的周期从新实例重新开始，备用机身由 `socketholder` 的 postpass 恢复插槽物品，重新走插入回调和品质刷新。 [卷须存读](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L151-L168) · [初始化任务](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L205-L210) · [插槽存读](../../../raw/current/scripts/components/socketholder.lua#L391-L422) · [插入回调](../../../raw/current/scripts/components/socketholder.lua#L298-L307) · [品质刷新入口](../../../raw/current/scripts/prefabs/wx78_common.lua#L746-L758)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：socketable` | 两态均挂双端 socketable，品质 HIGH／PERFECT | 双端 helper＋master 品质设置 | [[reference/components/socketable]]、[未灌注 L55／L63-L64](../../../raw/current/scripts/prefabs/shadowheart.lua#L55)、[附身 L111／L125-L126](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L111) |
| `SG：SGshadowheart_infused` | 附身态 hop／stunned／idle 与落水；`trapped` 事件只进 trapped 状态做本地表现，不等同 trap 组件的普通 `ontrapped` 捕获结算 | 仅附身态 master 端 | [SG L1-L112](../../../raw/current/scripts/stategraphs/SGshadowheart_infused.lua#L1-L112)、[SetStateGraph L150](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L150) |
| `Brain：shadowheart_infusedbrain` | 落地后躲避玩家／站立 | 仅附身态，`while is_landed` | [brain L4-L31](../../../raw/current/scripts/brains/shadowheart_infusedbrain.lua#L4-L31)、[SetBrain L151](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L151) |
| [[reference/prefabs/mimics#暴躁箱子的显形与还原|暴躁箱子]] `chest_mimic_revealed` | 灌注转换来源：死亡时若首个可变形物是心脏则替换为附身态掉落；首命中 tentacle 则转它、心脏留给 DropEverything | 唯一转换点，一次至多转一个；库存需有可变形物且首个命中为心脏 | [MORPHABLE／find L288-L309](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L309)、[DropEverything L164-L173](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L164-L173) |
| `Prefab：fossil_stalker` | 献心召唤 stalker，按世界／区域决定形态。门禁含夜晚、form==1、areaaware、管理器无已登记引用、中庭大门，献附身态另需洞穴。 | 消耗两态心房 | [[reference/prefabs/fossil_stalker|奇异的骨架]] · [ItemTradeTest](../../../raw/current/scripts/prefabs/fossil_mound.lua#L27-L43) · [OnAccept](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L81) |
| `FX：shadowheart_infused_dark_fx` | 附身态本地 FX：`SetCanSleep(false)`、`persists=false`、`entity:SetParent(inst.entity)`、`FollowSymbol("follow_symbol",0,45,0)`、`highlightchild`；非联网实体 | 非专用服客户端创建，宿主与 FX 分实体 | [CLIENT_AttachShadowFx L59-L86](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L59-L86)、[L115-L117](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L115-L117) |
| `helper：MakeHauntableLaunch／MakeHauntable` | 未灌注态用 `MakeHauntableLaunch`，只注册 `OnHauntLaunch` 抛飞回调（不点燃）；附身态用 `MakeHauntable`（只 hauntvalue，不弹飞） | 本版作祟实现 | [未灌注 L73](../../../raw/current/scripts/prefabs/shadowheart.lua#L73)、[附身 L162](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L162) |

## 常见陷阱与限制

- **误区：两态只是换贴图。** 附身态增加 locomotor／SG／Brain／sanityaura／drownable／trappable，且默认 `canbepickedup=false`，需 stunned 才能拾取；不能按物品态预期。[L142-L151](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L142-L151)
- **误区：灌注是通用合成／烹饪。** 源码灌注只有拟态箱死亡替换掉落一条；化石堆是「献心召唤 stalker」的消费，不产出附身态；法杖／暗影锻造是消耗附身态。没有炉子或配方把心脏「做成」附身态。[chest_mimic L288-L306](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L306)、[fossil_mound L45-L69](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L69)
- **宿主／代理／动画分界。** 客户端 FX 由 `CreateEntity("shadowheart_infused_dark_fx")` 生成本地非联网实体，`SetParent`＋`FollowSymbol` 跟随符号点；它不随网络复制，CSS 清理归该 FX 自身，不把它当附身态本体的组件。[L59-L86](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L59-L86)
- **读档与命名边界。** 附身态 `SetNameOverride("shadowheart")` 只改检查文案的取词键（`SHADOWHEART`），不改实体显示名与译名；品质与插槽名由工厂重设，组件自身无 OnSave／OnLoad，动态改品质不会被保存。[L134](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L134)、[inspectable 注释 L1-L21](../../../raw/current/scripts/components/inspectable.lua#L1-L21)、[socketable 读档陷阱](../../../raw/current/scripts/components/socketable.lua#L2-L32)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。附身暗影心房落地后避开最近可见玩家，距离参数仍为 4 和 6。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，build 26474873；核实两态注册与端分界、stalker 各分支掉落（中庭常规为反例、衰减分支才给）、化石堆全部门禁、灌注首命中条件（含 tentacle 与 DropEverything）、trap 三路径（普通 ontrapped／SG trapped／饥饿重生）、SG／brain 行为、品质与环境例外、客户端 FX 宿主关系、两态简中名与 `nameoverride` 台词键语义。 2026-11-21，Steam build `26474873`。复核献心交易的世界、区域与管理器登记门槛。已登记实例的引用随其移除清理。
- 未覆盖项：未运行游戏；`chest_mimic` 与 `stalker` 各变体的生成时机、FX 外观、理智惩罚数值未展开；socketable 组件页基线为 26335394，本页按同版源码核对其消费链，未改该页。
- 游戏运行：未运行。
- Steam build 26797476 复核卷须的插槽触发、地面生成、预抽掉落、范围清退与存读，已核两版简中名称。未实测多个机身邻近时的清退时序。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
