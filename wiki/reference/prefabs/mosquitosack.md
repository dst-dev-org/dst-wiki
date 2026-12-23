---
title: "蚊子血囊（mosquitosack）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "蚊子死亡掉落表基础概率 50% 产出的多用途材料（可被有效幸运使用者修正）：默认堆叠 20、可直接当 8 点治疗品；沃特蚊子技能线四条配方（小痒痒／蚊子炸弹／嗡嗡肥料／蚊血注射液）与弹弓、水球、救生垫等共 10 条配方的材料；能装水变水球（产物按持有者分流），也是刷新小痒痒鲜度的唯一修理材料。无新鲜度。"
aliases: ["mosquitosack", "蚊子血囊", "Mosquito Sack", "蚊子血袋"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mosquitosack.lua", "prefabs/mosquito.lua", "stategraphs/SGmosquito.lua", "prefabs/balloons_empty.lua", "components/repairer.lua", "components/repairable.lua", "components/fillable.lua", "components/inventoryitem.lua", "components/inventory.lua", "components/stackable.lua", "components/health.lua", "components/lootdropper.lua", "actions.lua", "componentactions.lua", "recipes.lua", "constants.lua", "prefabs/pond.lua", "prefabs/mosquitomusk.lua", "tuning.lua", "standardcomponents.lua", "entityscript.lua", "componentutil.lua", "prefabs/corpses.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蚊子血囊（mosquitosack）

## 快速判断

- 职责与适用：可拾取材料物品（inventoryitem），四个独立用途——`healer` 8 点治疗、`repairer`（vitae）刷新小痒痒鲜度、`fillable` 装水变水球、10 条配方的通用材料。[组件段 L33-L46](../../../raw/current/scripts/prefabs/mosquitosack.lua#L33-L46)
- 优先使用：查"蚊子血囊／血袋／mosquitosack"到本页；刷新鲜度的修理结算细节（候选条件、满鲜度拒绝）归 [[reference/prefabs/mosquitomusk]] 的「修理」节，本页只写血囊这一侧。
- 重要副作用：可燃（3 秒）、可传火、可浮水；作祟只弹飞；无新鲜度；默认堆叠 20。
- 修改边界：蚊子本体（宿主）见 [[reference/prefabs/mosquito-lightflier]]，沃特技能树页 Wiki 待建；水球与小痒痒各有归属页，本页不展开它们的内部机制。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mosquitosack` | `fn` 单工厂：网络段（`MakeInventoryPhysics`；bank/build 均 `bladder`、播 `idle`；`MakeInventoryFloatable("small", 0.05)`）→ `SetPristine` → 客户端返回 → master 段（`MakeSmallBurnable(TINY_BURNTIME)`＋`MakeSmallPropagator`＋`MakeHauntableLaunchAndIgnite`；`inspectable`／`inventoryitem`／`stackable`／`repairer`／`fillable`／`healer`） | 无变体（快照内没有皮肤条目）。网络段无任何游戏标签；`fillable`／`repairer`／`freshen_vitae` 标签由组件构造器在 master 段添加（实体标签自动同步到客户端，候选判定可用）。[构造全文](../../../raw/current/scripts/prefabs/mosquitosack.lua#L6-L49) |

- 名称键 `STRINGS.NAMES.MOSQUITOSACK`＝蚊子血囊（英文 Mosquito Sack）。[po L348735-L348737](../../../raw/current/scripts/languages/chinese_s.po#L348735-L348737)
- 组件明细：`stackable` 默认上限 `STACK_SIZE_MEDITEM`＝20（[stackable.lua L28](../../../raw/current/scripts/components/stackable.lua#L28)、[tuning L82](../../../raw/current/scripts/tuning.lua#L82)）；`repairer` 材料 `MATERIALS.VITAE`（`"vitae"`）＋`perishrepairpercent = 1`（[L38-L40](../../../raw/current/scripts/prefabs/mosquitosack.lua#L38-L40)、[constants L1958](../../../raw/current/scripts/constants.lua#L1958)）；`fillable.filledprefab = "waterballoon"`（[L42-L43](../../../raw/current/scripts/prefabs/mosquitosack.lua#L42-L43)）；`healer` 8 点 `HEALING_MEDSMALL`（[L45-L46](../../../raw/current/scripts/prefabs/mosquitosack.lua#L45-L46)）。

## 获得

| 来源 | 条件与概率 | 证据 |
|---|---|---|
| 击杀蚊子 | 共享掉落表 `{"mosquitosack", .5}`：死亡瞬间按表中基础概率 50% 掷定出 1 个（`LootDropper:GetChance` 下可被有效幸运使用者修正）；若生成蚊子尸骸，血囊挂在尸骸上、尸骸被销毁时掉出（未生成尸骸则立即掉落） | [掉落表 L25-L28](../../../raw/current/scripts/prefabs/mosquito.lua#L25-L28)、[SetChanceLootTable L212-L213](../../../raw/current/scripts/prefabs/mosquito.lua#L212-L213)、[GetChance L173-L184](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[死亡掉落 SGmosquito L93](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L88-L110)、[存取链 entityscript L2189-L2200](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[componentutil L1579](../../../raw/current/scripts/componentutil.lua#L1579)、[尸骸掉落 corpses.lua L489](../../../raw/current/scripts/prefabs/corpses.lua#L489) |
| 谋杀库存蚊子 | 谋杀按堆叠数逐个 `GenerateLoot`，每只按基础概率 50% 掷定，**不经幸运修正**——动作只在动作目标的 `causeofdeath` 字段记录凶手（[actions L3186-L3187](../../../raw/current/scripts/actions.lua#L3167-L3201)），幸运消费者读的是 `components.health.causeofdeath`（[lootdropper L163-L171](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)），该字段由正常死亡结算写入（[health.lua L584-L591](../../../raw/current/scripts/components/health.lua#L584-L591)），谋杀直接逐只 `GenerateLoot`、不经过死亡结算；蚊子 `canmurder` 默认为真 | [MURDER 结算 L3180-L3196](../../../raw/current/scripts/actions.lua#L3167-L3201)、[health.lua L95](../../../raw/current/scripts/components/health.lua#L95) |
| 气球堆消失 | `balloons_empty`（气球遗留物）在地面放置满 `BALLOON_PILE_DECAY_TIME`＝3 天后自行消失，生成 2 个血囊；进包**取消任务并清零已过时间**（`stopdecay` 清 `_decaystart`），重新落地从 3 天重开；只有留在地面时存档才保存已过时间 | [dodecay L14-L21](../../../raw/current/scripts/prefabs/balloons_empty.lua#L14-L21)、[start/stopdecay L24-L37](../../../raw/current/scripts/prefabs/balloons_empty.lua#L24-L37)、[tuning L5946](../../../raw/current/scripts/tuning.lua#L5946)、[进包／落地接线 L111-L114](../../../raw/current/scripts/prefabs/balloons_empty.lua#L111-L114)、[地面存档 OnSave L39-L55](../../../raw/current/scripts/prefabs/balloons_empty.lua#L39-L55) |

- 作祟异常路径：活蚊子被幽灵作祟时按概率直接进入 `splat` 爆浆状态（[mosquito.lua L251-L258](../../../raw/current/scripts/prefabs/mosquito.lua#L251-L258)），该状态只造成范围伤害后 `Remove`，**不走死亡掉落**（[SGmosquito splat L58-L77](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L58-L77)）——作祟爆浆拿不到血囊。
- 燃烧死亡：蚊子烧死时不生成尸骸，走立即 `DropLoot`；源在燃烧中时掉落按燃烧换算处理——血囊无熟制变体，受控燃烧下带火掉落、普通烧死换算为灰烬（[DropLoot 换算 L415-L442](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)）。

## 用途

### 治疗：标准 healer 接入

`healer` 挂 `HEALING_MEDSMALL`＝8 点（[L45-L46](../../../raw/current/scripts/prefabs/mosquitosack.lua#L45-L46)），无 canhealfn／onhealfn，是标准治疗品接入；通用结算（HEAL 动作候选、efficientuser 倍率、满血仍消耗）见 [[reference/components/healer]]。

### 装水变水球

- 持血囊对带 `watersource` 标签的目标（水塘、绿洲湖、温泉、冰岩等）出现 FILL 动作（[componentactions L1266-L1269](../../../raw/current/scripts/componentactions.lua#L1266-L1269)；水塘打标签示例 [pond.lua L235](../../../raw/current/scripts/prefabs/pond.lua#L235)）；对场景目标右键的候选入口同条件（[L2335-L2337](../../../raw/current/scripts/componentactions.lua#L2335-L2337)）。
- 结算 `fillable:Fill(source)`：产物按持有者分流——血囊被持有时，`GetGrandOwner()` 递归取**最外层持有者**（[inventoryitem.lua L501-L506](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)），从其 `inventory`／`container` 拆出 1 份血囊移除，水球经 `GiveItem(filleditem, nil, ...)` 交给该最外层持有者的 inventory／container（**不指定原槽**）——`GiveItem` 未指定槽时自行选槽（[inventory.lua L1094-L1096](../../../raw/current/scripts/components/inventory.lua#L1094-L1096)），**最终落位由 GiveItem 的选槽、堆叠与满栏处理决定：可并入主物品栏或背包 overflow 里同类未满堆（[inventory.lua L857-L867](../../../raw/current/scripts/components/inventory.lua#L857-L867)），无可用槽转活动物品或落地，不保证回原槽或固定进入主物品栏**；无持有者（丢在地上）才在血囊原位置生成水球再移除 1 份。两条路径都消耗 1 个血囊（堆叠拆一份）（[fillable.lua L28-L62](../../../raw/current/scripts/components/fillable.lua#L28-L62)、[FILL 结算](../../../raw/current/scripts/actions.lua#L2127-L2164)）。
- 血囊的 `acceptsoceanwater` 为默认 false、也没有 `fillable_showoceanaction` 标签，**不能对海面装水**（[fillable 默认 L9-L14](../../../raw/current/scripts/components/fillable.lua#L9-L14)、[海洋装水候选](../../../raw/current/scripts/componentactions.lua#L2119-L2121)）。这是不耗冰的单个水球来源；批量配方见下表 `waterballoon` 行。

### 修理：刷新小痒痒鲜度

- 血囊是全库唯一 `repairable` 材料 `"vitae"` 的修理物——挂该材料的可修对象只有小痒痒（[mosquitomusk L35-L38](../../../raw/current/scripts/prefabs/mosquitomusk.lua#L35-L38)，全库检索 `MATERIALS.VITAE` 仅此一处消费者）。
- 血囊 `repairer` 四通道里只有 `perishrepairpercent = 1` 非零（其余为 0），因此只加 `freshen_vitae` 标签、只能走鲜度分支：给小痒痒 `SetPercent(现有+1)`（即回满）并消耗 1 个血囊（[repairer.lua L1-L24](../../../raw/current/scripts/components/repairer.lua#L1-L24)、[鲜度分支](../../../raw/current/scripts/components/repairable.lua#L126-L133)、[材料校验与消耗](../../../raw/current/scripts/components/repairable.lua#L148-L183)）。动作候选、满鲜度拒绝、`noannounce` 等结算细节见 [[reference/prefabs/mosquitomusk]]「修理」节。

### 配方消费

| 配方 | 材料 | 门禁 | 证据 |
|---|---|---|---|
| `mosquitomusk`（小痒痒） | 血囊 1＋牛毛 1 | `builder_skill="wurt_mosquito_craft_1"` | [recipes L113](../../../raw/current/scripts/recipes.lua#L113) |
| `mosquitobomb`（蚊子炸弹） | 血囊 1＋蚊子 4 | `builder_skill="wurt_mosquito_craft_2"` | [recipes L114](../../../raw/current/scripts/recipes.lua#L114) |
| `mosquitofertilizer`（嗡嗡肥料） | 血囊 1＋硝石 2＋粪便 1 | `builder_skill="wurt_mosquito_craft_2"` | [recipes L115](../../../raw/current/scripts/recipes.lua#L115) |
| `mosquitomermsalve`（蚊血注射液） | 血囊 2 | `builder_skill="wurt_mosquito_craft_2"` | [recipes L116](../../../raw/current/scripts/recipes.lua#L116) |
| `slingshot`（弹弓） | 树枝 1＋血囊 2 | `builder_tag="pebblemaker"`（沃尔特） | [recipes L211](../../../raw/current/scripts/recipes.lua#L211) |
| `waterballoon`（水球） | 血囊 2＋冰 1，出 4 个 | `TECH.SCIENCE_ONE` | [recipes L512](../../../raw/current/scripts/recipes.lua#L512)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354590-L354592) |
| `flotationcushion`（救生垫） | 血囊 1＋绳索 1 | `TECH.SEAFARING_ONE` | [recipes L634](../../../raw/current/scripts/recipes.lua#L634) |
| `oceanfishinglure_hermit_rain` | 舟壳 1＋血囊 1 | `TECH.LOST`（隐居者处学得） | [recipes L661](../../../raw/current/scripts/recipes.lua#L661) |
| `beeswax_spray` | 血囊 2＋蜂蜡 3＋纯粹恐惧 5 | `TECH.SHADOWFORGING_TWO`＋`nounlock`＋暗影术基座（`station_tag="shadow_forge"`） | [recipes L872](../../../raw/current/scripts/recipes.lua#L872)、[纯粹恐惧 po L346720-L346722](../../../raw/current/scripts/languages/chinese_s.po#L346720-L346722)、[基座 po L352055-L352057](../../../raw/current/scripts/languages/chinese_s.po#L352055-L352057) |
| `wintercooking_berrysauce` | 血囊 2＋冬宴燃料 1 | `TECH.WINTERSFEASTCOOKING_ONE`（冬宴炉） | [recipes L1440](../../../raw/current/scripts/recipes.lua#L1440) |

## 燃烧与作祟（无新鲜度）

- **无新鲜度**：`mosquitosack.lua` 全文无 `perishable` 挂载（逐文件复核），与它修理的小痒痒（8 天腐坏）形成对照。
- 燃烧：`MakeSmallBurnable(TINY_BURNTIME)`＝3 秒，陆地烧毁生成灰烬（ash helper 排除海面，水面不留灰）；`MakeSmallPropagator` 传火（[L27-L28](../../../raw/current/scripts/prefabs/mosquitosack.lua#L27-L28)、[helper L12-L44](../../../raw/current/scripts/standardcomponents.lua#L12-L44)）。
- 作祟：`MakeHauntableLaunchAndIgnite` 的回调只弹飞、不点火，返回 true（[L29](../../../raw/current/scripts/prefabs/mosquitosack.lua#L29)、[helper L1064-L1131](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)）。

## 常见陷阱与限制

- **边界：作祟蚊子不掉血囊**：作祟直接 `splat` 的路径绕过 `DropDeathLoot`；要血囊请正常击杀（含打爆贪血蚊子——爆浆前的死亡状态已调用掉落）。[mosquito.lua L251-L258](../../../raw/current/scripts/prefabs/mosquito.lua#L251-L258)、[SGmosquito L58-L110](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L58-L110)
- **边界：血囊掉落可能延迟随尸骸出现**：死亡瞬间按表中基础概率 50% 掷定（可被有效幸运使用者修正），生成蚊子尸骸时挂在尸骸上、尸骸销毁时才落地；不要把"打死没掉"当成概率失败。[entityscript L2189-L2200](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[corpses.lua L489](../../../raw/current/scripts/prefabs/corpses.lua#L489)
- **边界：气球堆计时不是进包暂停**：`balloons_empty` 入包即取消任务并清零 `_decaystart`，地上两天→入包→再落地会从 3 天重开；只有持续留在地面，存档才保留已过时间（验证场景：地上两天→入包→再落地，重开 3 天而非剩 1 天）。[balloons_empty L24-L55](../../../raw/current/scripts/prefabs/balloons_empty.lua#L24-L55)、[L111-L114](../../../raw/current/scripts/prefabs/balloons_empty.lua#L111-L114)
- **边界：修理物只能刷小痒痒**：`"vitae"` 材料没有其他 `repairable` 消费者；四通道仅鲜度非零，不能修血量／耐久／工作量。[repairable.lua L106-L146](../../../raw/current/scripts/components/repairable.lua#L106-L146)
- **误区：能对海装水**：`acceptsoceanwater` 默认 false 且无 `fillable_showoceanaction`，海面无 FILL 候选。[componentactions L2119-L2121](../../../raw/current/scripts/componentactions.lua#L2119-L2121)
- **边界：不是食物也不是燃料物品**：无 `edible`／`fuel` 组件；虽可点燃但自身不能喂火堆。[构造 L33-L46](../../../raw/current/scripts/prefabs/mosquitosack.lua#L33-L46)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`healer` | 标准 8 点治疗 | 服务端 | [[reference/components/healer]]；[L45-L46](../../../raw/current/scripts/prefabs/mosquitosack.lua#L45-L46) |
| 组件：`repairer` | 材料 vitae、`perishrepairpercent = 1`，加 `freshen_vitae` 标签 | 服务端 | [[reference/components/repairer]]；[L38-L40](../../../raw/current/scripts/prefabs/mosquitosack.lua#L38-L40) |
| 组件：`fillable` | `filledprefab = "waterballoon"`；不带海洋装水 | 服务端结算；候选两端 | [[reference/components/fillable]]；[L42-L43](../../../raw/current/scripts/prefabs/mosquitosack.lua#L42-L43) |
| 组件：`stackable` | 默认上限 20 | 服务端 | [[reference/components/stackable]] |
| 关联 Prefab：`mosquito` | 血囊的主要来源（掉落／谋杀）；血囊不驱蚊——驱蚊靠小痒痒标签 | [[reference/prefabs/mosquito-lightflier]] | [掉落表 L25-L28](../../../raw/current/scripts/prefabs/mosquito.lua#L25-L28) |
| 关联 Prefab：`mosquitomusk` | 修理目标（vitae 消费者） | 本体页已有 | [[reference/prefabs/mosquitomusk]] |
| 关联 Prefab：`waterballoon` | 装水产物（1:1）与配方产物（2+冰→4） | 投掷结算见[[reference/prefabs/waterballoon#发射与落点|水球]] | [fillable.lua L41-L43](../../../raw/current/scripts/components/fillable.lua#L41-L43) |
| 关联 Prefab：`balloons_empty` | 放置 3 天消失换 2 血囊；进包清零计时、落地重开 | 服务端计时，仅地面累计；存档只保存地面已过时间 | [L14-L37](../../../raw/current/scripts/prefabs/balloons_empty.lua#L14-L37) |
| 资源：`anim/bladder.zip` | bank/build 均 `bladder`，`idle` | assets 声明 | [L1-L4](../../../raw/current/scripts/prefabs/mosquitosack.lua#L1-L4)、[L15-L17](../../../raw/current/scripts/prefabs/mosquitosack.lua#L15-L17) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。蚊子血囊的抛飞回调返回真且不点火。活蚊子的自定义爆浆反应另算。仅静态核对，未实机测试。
- 源码审阅：2026-11-10，steam-buildid:26474873（与 `raw/current/BUILD.txt` 一致）。覆盖 `mosquitosack.lua` 全文、蚊子掉落表与死亡／作祟／splat 路径、`balloons_empty.lua` 全文、`healer`／`repairer`／`repairable`／`fillable` 相关段落（鲜度分支、消耗、装水）、MURDER／FILL／REPAIR 动作与候选入口、10 条配方行、`STACK_SIZE_MEDITEM`／`VITAE`／燃烧与作祟 helper、`deathloothandler` 存取与尸骸掉落链、`chinese_s.po` 名称。
- 逐文件复核：`mosquitosack.lua` 无 `perishable` 挂载；`MATERIALS.VITAE` 的 `repairable` 消费者全库仅 `mosquitomusk.lua` 一处。
- 游戏运行：未运行；概率与装水行为均为源码审阅。
- 外部复检修订（2026-11-14，R14/R19）：50% 统一为掉落表基础概率口径并补 `GetChance` 幸运修正（摘要、获得表两行、陷阱、mosquitomermsalve 与 mosquitomusk 复述同步）；气球堆改"进包取消任务并清零已过时间、落地重开 3 天、地面存档才保存已过时间"；装水改 `Fill` 持有者分流（`GetGrandOwner`→inventory/container `GiveItem` 不指定原槽；无持有者才原位生成）；烧毁灰烬补海面排除；beeswax_spray 配方材料与工位改简中实显（纯粹恐惧 5／暗影术基座，补 po 锚点）。
- 二轮定向复验修订（2026-11-14，R14）：谋杀路径纠偏——谋杀不经死亡结算、不写 `components.health.causeofdeath`，幸运修正不适用于谋杀（上一轮"谋杀者是幸运候选"撤回）；装水产物归属改为最外层持有者的 inventory／container（背包内血囊的水气球入角色主背包，补 `GetGrandOwner` 递归实现锚点）。
- 三轮定向复验修订（2026-11-14，R14 余项 P2）：二轮行「水气球入角色主背包、不回背包」勘误——`GiveItem` 未指定槽时走 `GetNextAvailableSlot`，可选背包 overflow 里同类未满堆合并，无可用槽转活动物品或落地；最终落位由选槽、堆叠与满栏处理决定，不保证回原槽或固定进入主物品栏（补 inventory.lua 选槽锚点）。
- 机械校验（页面、导航、严格链接、索引一致性）：2026-11-14 外部复检修订，随报告回执执行（见修订回执）。

相关：[[reference/prefabs/mosquitomusk]]、[[reference/components/healer]]、[[reference/components/repairer]]、[[reference/components/fillable]]。

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
