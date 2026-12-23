---
title: "圣殿遗物与戍卫塔零件（vaultrelic 与 vault_pillar_guard_piece 族）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "圣殿（Vault）两族可持有件：遗物族（仿制圣殿碗/花瓶/花盆）是可锻造的家具装饰件，能插花供光（+5 回脑要求非光源花在零新鲜度插入且给花者带 sanity），柱上的'圣殿遗物'由世界装配直接生成并永久附着；零件族（戍卫塔核心/火花插槽/曲柄关节器）是戍卫塔战利品，可合成戍卫塔套装自建戍卫塔，或进贡蚁狮按 6 天封顶补怒气计时。"
aliases: ["vaultrelic_bowl", "vaultrelic_vase", "vaultrelic_planter", "vault_pillar_guard_piece_1", "vault_pillar_guard_piece_2", "vault_pillar_guard_piece_3", "vault_pillar_guard_pieces", "圣殿遗物", "仿制圣殿碗", "仿制圣殿花瓶", "仿制圣殿花盆", "破损圣殿遗物", "戍卫塔核心", "火花插槽", "曲柄关节器", "宝库遗物", "守卫柱碎片", "戍卫塔零件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vaultrelic.lua", "prefabs/vault_pillar_guard_pieces.lua", "prefabs/vault_pillar.lua", "prefabs/vault_furniture.lua", "prefabs/vault_pillar_guard.lua", "prefabs/vault_key_trial.lua", "prefabs/vaultroom_defs.lua", "prefabs/archive_lockbox.lua", "prefabs/antlion.lua", "prefabs/petals.lua", "prefabs/staff_common.lua", "components/vase.lua", "components/workable.lua", "components/lootdropper.lua", "components/builder.lua", "components/furnituredecortaker.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "recipes.lua", "recipes_filter.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿遗物与戍卫塔零件（vaultrelic 与 vault_pillar_guard_piece 族）

## 快速判断

- 职责与适用：同页两族 6 注册，均为 item。①遗物族（`vaultrelic.lua` 工厂 `_makeitem` 展开 3 注册）是"仿制圣殿"系列装饰件：可拾取、可锻造、可插花（vase 机制）、可摆上家具；"永久附上圣殿柱"是世界装配与读档重附的内部路径，玩家手上的遗物没有附柱动作（柱无接收端，见[附柱与存读](#遗物附柱与存读)）；②零件族（`vault_pillar_guard_pieces.lua` 工厂 `MakeGolemPiece` 循环注册 3 个）是戍卫塔（vault_pillar_guard）的三个核心零件：高价交易物兼戍卫塔套装原料。**`vault_pillar_guard_pieces` 只是文件名与 bank/build，注册名一律带编号后缀 `_1`～`_3`**（[注册循环](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L42-L52)、[作者检索注释](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L53-L56)）。
- 优先使用：查"遗物为什么叫圣殿遗物/怎么变破损"→[变体与显示名](#遗物变体显示名与插花)；查"遗物怎么拿"→[锻造与发放](#遗物锻造与发放)；查"柱子上的遗物能不能拆"→[附柱与存读](#遗物附柱与存读)；查"零件哪里掉、干什么用"→[零件掉落](#零件掉落与用途)。
- 重要副作用：遗物锤碎掉回配方原料（50% 向上取整——三件配料各 1，实际全额返还，[GetRecipeLoot](../../../raw/current/scripts/components/lootdropper.lua#L143-L148)）并生成 `collapse_small`（pot 材质）；附柱时移除 inventoryitem／workable／vase 等组件改挂 Follower；零件进贡蚁狮给怒气计时补 6 天并按缺口钳到 6 天封顶（剩时随流逝下降且过收礼门禁后可再补回）。
- 修改边界：圣殿柱（vault_pillar）、戍卫塔本体与钥匙试炼只在链条里辨析，机制归各自页；虚拟房间装配只记生成点，不展开 roomset 系统。客户端早退，玩法组件只在主模拟。
- 名称：遗物族官方名 `VAULTRELIC`＝"圣殿遗物"、`VAULTRELIC_BOWL/_VASE/_PLANTER`＝"仿制圣殿碗/花瓶/花盆"、`VAULTRELIC_BROKEN`＝"破损圣殿遗物"；零件族 `VAULT_PILLAR_GUARD_PIECE_1~3`＝"戍卫塔核心/火花插槽/曲柄关节器"，检视文本通用 `DESCRIBE.VAULT_PILLAR_GUARD_PIECE`＝"这一定是那座行走高塔的重要零件。"（[锚点见下方名称核验](#名称核验)）。

## 注册与构造

### 遗物族（vaultrelic.lua，工厂 `_makeitem`）

[注册区](../../../raw/current/scripts/prefabs/vaultrelic.lua#L257-L259)——`_makeitem(name, anim, vase)`（[工厂](../../../raw/current/scripts/prefabs/vaultrelic.lua#L170-L255)）展开且仅展开 3 注册：

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `vaultrelic_bowl` | 共同：Transform/AnimState/SoundEmitter/Follower/Network → `MakeInventoryPhysics`＋`MakeInventoryFloatable("small", .16, .95)` → bank/build `statue_vault` 播各自 anim、Hide moss1/moss2 → 标签 `furnituredecor`（及 vase 族的 `vase`）→ `SetPristine` → 客户端早退 → 主模拟：`inspectable`（nameoverride `relic`）、`inventoryitem`、`furnituredecor`（摆上/取下家具开关 workable）、`workable`（HAMMER×1→`OnHammered`）、`lootdropper`、`MakeHauntableWork`、变体 API 与存读 | anim `idle_vase1`；`vase=false`：无 Light、无 vase 组件、无 getstatus。 |
| `vaultrelic_vase` | 同上＋`vase=true` 分支：实体加 Light（半径 1.5、色 169/231/245，默认关）、`AddTag("vase")`（净空优化，[L180-L190](../../../raw/current/scripts/prefabs/vaultrelic.lua#L180-L190)）；主模拟再加 `vase` 组件（插花/供光/回脑回调）与 `getstatus`，监听 `ondeconstructstructure` | anim `idle_vase2`。 |
| `vaultrelic_planter` | 同 `vaultrelic_vase` | anim `idle_vase3`。 |

### 零件族（vault_pillar_guard_pieces.lua，工厂 `MakeGolemPiece`）

[工厂](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L6-L43)与[循环注册](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L45-L52)：`NUM_PIECES = 3`，返回 `Prefab("vault_pillar_guard_piece_"..num, fn, assets)` ×3。

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `vault_pillar_guard_piece_1`／`_2`／`_3` | Transform/AnimState/Network → `MakeInventoryPhysics` → bank/build `vault_pillar_guard_pieces` 播 `tostring(num)`（动画名就是 "1"/"2"/"3"）→ `MakeInventoryFloatable("small", .12, 1.1)` → `SetPristine` → 客户端早退 → 主模拟：`inspectable`（直接赋 `nameoverride = "vault_pillar_guard_piece"`）、`inventoryitem`、`tradable`（`goldvalue = 15`、`rocktribute = 18`）、`MakeHauntableLaunch` | 三注册除动画外同构；数值来自 TUNING（[9580-9581](../../../raw/current/scripts/tuning.lua#L9580-L9581)，注释标注 18＝"appease value for antlion, 6 days"）。 |

## 遗物：变体、显示名与插花

### 变体与破损

`SetVariation`（[L20-L41](../../../raw/current/scripts/prefabs/vaultrelic.lua#L20-L41)）约定：**1–3＝完好**（无苔/苔1/苔2）、**4–6＝破损**（同三档苔）；破损态写 `broken` netvar（`vaultrelic.broken`，[L204](../../../raw/current/scripts/prefabs/vaultrelic.lua#L204)）并播 `anim.."b"`。`OnSave` 只在 `variation ~= nil` 时记录（[L117-L125](../../../raw/current/scripts/prefabs/vaultrelic.lua#L117-L125)）；无记录则 `OnLoad`/`OnBuiltFn` 走 `ConvertToCrafted`（置 variation 1 并清空标记，[L94-L97](../../../raw/current/scripts/prefabs/vaultrelic.lua#L94-L97)）。

### 显示名（`displaynamefn`）

[DisplayNameFn](../../../raw/current/scripts/prefabs/vaultrelic.lua#L148-L152) 优先级：破损 → "破损圣殿遗物"；`HAMMER_workable` 标签不存在（摆上家具被 `SetWorkable(false)`，[workable 字段联动](../../../raw/current/scripts/components/workable.lua#L7-L11)；附柱直接移除组件，[OnRemoveFromEntity](../../../raw/current/scripts/components/workable.lua#L48-L52)）→ "圣殿遗物"；否则返回 nil，用默认 `VAULTRELIC_BOWL/_VASE/_PLANTER`（"仿制圣殿×"）。检视文本走 `inspectable.nameoverride`：默认与附柱后都是 `DESCRIBE.RELIC`（"遗物"），插花期间改 `decor_flowervase`（[GetStatus](../../../raw/current/scripts/prefabs/vaultrelic.lua#L154-L168)）。

### 插花（vase 组件）

- 动作入口：`DECORATEVASE` 要求目标带 `vase` 标签且组件启用、手持物带 `vasedecoration`（[候选](../../../raw/current/scripts/componentactions.lua#L1925-L1929)、[动作](../../../raw/current/scripts/actions.lua#L2453-L2455)）。可插的花按 `TUNING.VASE_FLOWER_MAP`：petals、lightbulb、wormlight（_lesser）、forgetmelots、moon_tree_blossom（[映射](../../../raw/current/scripts/tuning.lua#L8039-L8047)）。
- 消耗与供光：`Vase:Decorate` 消耗手中物品（deleteitemonaccept），非光源花立即"鲜"（例外：插入时剩余新鲜度为 0 则 `wilt_time=0`，`SetFlower` 直接按枯萎写入，[SetFlower](../../../raw/current/scripts/components/vase.lua#L119-L154)）；光源花按 `ENDTABLE_FLOWER_WILTTIME`＝10 天（[tuning L341](../../../raw/current/scripts/tuning.lua#L341)）计时枯萎——时长按插入时花的剩余新鲜度比例折算（[wilt_time](../../../raw/current/scripts/components/vase.lua#L215)），枯萎前按剩余比例发光（[Decorate](../../../raw/current/scripts/components/vase.lua#L198-L228)）；遗物侧 `OnUpdateFlower/OnUpdateLight` 换 `swap_flower` 符号与开关 Light（[L59-L79](../../../raw/current/scripts/prefabs/vaultrelic.lua#L59-L79)）。
- 回脑：判定读的是**新插花**的状态——`Vase:Decorate` 先扣物并 `SetFlower`，之后才调 `ondecorate`（[Decorate](../../../raw/current/scripts/components/vase.lua#L198-L228)），所以 `OnDecorate` 里 `not HasFreshFlower()` 看到的永远是刚插上的花：有剩余新鲜度的普通花一律 fresh、不给回脑，与盆中原有的枯花无关；光源花条目 `sanityboost` 本身＝0。只有插入时新鲜度为 0（`wilt_time=0` → 记 not fresh）的非光源花条目才给 +5——且还须 giver 存在并带 `sanity` 组件，而花瓣／勿忘我这类到 0% 已被腐烂物替换（[petals](../../../raw/current/scripts/prefabs/petals.lua#L102-L105)），常规玩法插到的花都在此之上——原版流程拿不到这 +5（[OnDecorate](../../../raw/current/scripts/prefabs/vaultrelic.lua#L81-L86)、[数值表](../../../raw/current/scripts/tuning.lua#L8020-L8037)）。
- 检视状态：有花时 `decor_flowervase`；非 fresh 返回 `WILTED`；只有带枯萎任务（光源花）才按剩余比例 <10% 返回 `OLDLIGHT`、否则 `FRESHLIGHT`——普通鲜花没有枯萎任务，`GetStatus` 不返回状态串（[GetStatus](../../../raw/current/scripts/prefabs/vaultrelic.lua#L154-L168)）。

## 遗物：锻造与发放

| 环节 | 机制 | 证据 |
|---|---|---|
| 配方 | `vaultrelic_bowl`＝铥矿碎片×1＋切石×1；`vaultrelic_vase`＝铥矿碎片×1＋月岩×1；`vaultrelic_planter`＝切石×1；门槛 `TECH.LOST`（MAGIC/SCIENCE/ANCIENT 各 10 级，[constants](../../../raw/current/scripts/constants.lua#L1324)） | [配方](../../../raw/current/scripts/recipes.lua#L743-L746) |
| 蓝图发放 | 知识饮水机 `product_orchestrina == "vaultrelic"` 时 `teach()` 给 20 单位内未学会的玩家各发 `vaultrelic_bowl/_vase/_planter` 蓝图；该产品 `vaultpowered=true`，断电也可用 | [映射](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L48-L60)、[发蓝图](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L72-L84) |
| 学会后建造 | 蓝图学会进入 `builder.recipes`，`KnowsRecipe` 直接为真、不再检查档位；三系各 10 的门槛数值是定义值，本页未逐一核对全部锻造站档位上限 | [KnowsRecipe 分支](../../../raw/current/scripts/components/builder.lua#L884-L893) |
| 分类归属 | 三注册列在 `CRAFTING_FILTERS.DECOR`（装饰）页签 | [DECOR 过滤](../../../raw/current/scripts/recipes_filter.lua#L1598)、[成员](../../../raw/current/scripts/recipes_filter.lua#L1684-L1686) |

锻造产出的遗物经 `OnBuiltFn` → `ConvertToCrafted`：恒为完好无苔（variation 1）。

## 遗物：附柱与存读

- **世界生成附柱**：圣殿柱 `vault_pillar:AttachRelic()`（[vault_pillar.lua](../../../raw/current/scripts/prefabs/vault_pillar.lua#L59-L82)）——40% 概率触发；触发时从模块级袋子 `_nextrelic`（首次洗牌的 bowl/vase/planter 顺序）按 `ceil(rnd²×3)` 取位（越靠前越易被取中，约 58/24/18%），取出后移到队尾——同一种可以连续出现，代码没有"每三柱各出一件"的均衡约束；变体 70% 完好（1–3）/30% 破损（4–6）。**该调用直接 `SpawnPrefab` 生成遗物再附柱，不消费玩家手上的件**。`vaultroom_defs.lua` 共 27 行调用（puzzle2、generator1、lore 系等布局的柱子循环与 fountain 房 8 柱，[例](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L939-L951)）。
- **附柱方法（内部，非玩家动作）**：`AttachToVaultPillar`（[L99-L115](../../../raw/current/scripts/prefabs/vaultrelic.lua#L99-L115)）移除 `inventoryitem`/`furnituredecor`/`vase`/`workable`/`lootdropper`/`hauntable` 与拆解监听，清 `getstatus`，物理停用，`Follower:FollowSymbol(pillar.GUID, "follow_cap", ...)` 挂柱——只被世界生成附柱与读档重附（`OnLoadPostPass`）调用；柱子没有 trader／decor 类接收端，玩家手上的遗物没有附柱动作，能做的是摆上家具。
- **存读**：`OnSave` 记 variation＋pillar GUID（返回 ents 表）；`OnLoadPostPass` 重新附柱，柱缺失则 `persists=false`＋隐藏＋删除（[L135-L146](../../../raw/current/scripts/prefabs/vaultrelic.lua#L135-L146)）——附柱遗物不会裸落在世界上。
- **摆上家具**。玩家持有带 `furnituredecor` 组件的遗物，指向有 `furnituredecortaker` 标签的桌子时，该组件可提名 GIVE。动作执行再检查接收组件是否启用且物品非空，占用的圆桌会禁用接收。圣殿圆桌 `vault_table_round` 的附加测试只要求物品非空，普通库存物若没有家具装饰组件，走不到这个 GIVE 候选。`AcceptDecor` 收下后调 `furnituredecor:PutOnFurniture`，圆桌放置时停用摆件的物理，并让带 `Follower` 的摆件跟随 `swap_object`。遗物自身 `OnPutOnFurniture` 停用 `workable`，取下时恢复。见 [[reference/prefabs/vault-furniture-and-pillar#圆桌摆放与取回|圆桌摆放与取回]]。[GIVE 候选](../../../raw/current/scripts/componentactions.lua#L1331-L1335) [GIVE 执行](../../../raw/current/scripts/actions.lua#L2334-L2339) [接收判定](../../../raw/current/scripts/components/furnituredecortaker.lua#L65-L81) [占用和摆件回调](../../../raw/current/scripts/components/furnituredecortaker.lua#L83-L96) [圆桌测试与摆放](../../../raw/current/scripts/prefabs/vault_furniture.lua#L48-L62) [遗物回调](../../../raw/current/scripts/prefabs/vaultrelic.lua#L51-L57)
- **拆解门禁**：配方带 `no_deconstruction = vaultrelic_nodecon`（`replica.inventoryitem == nil` 即已附柱者禁止拆解类效果，[recipes.lua L743](../../../raw/current/scripts/recipes.lua#L743-L746)、[消费](../../../raw/current/scripts/prefabs/staff_common.lua#L639-L641)）；本 build 未注册任何 `vaultrelic_*` 的 `DeconstructRecipe`（全文检索 0 命中）。

## 零件：掉落与用途

| 环节 | 机制 | 证据 |
|---|---|---|
| 掉落 | 钥匙试炼 4 守卫各掉固定一件：guard1→`piece_1`、guard2→`piece_2`、guard3/4→`piece_3`（`LootSetupFn` 按 `guard..i` 取 `VAULT_GOLEM_PIECE_LOOT[i]`）；最后死亡者追加 `chesspiece_vault_pillar_guard_sketch`（试炼 `_onguarddied` 置 `_vault_death_loot`）。另享公共概率掉落表（铥矿/碎片/岩石/月岩） | [概率表](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L60-L76)、[掉落表](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L79-L89)、[SetupFn](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L350-L366)、[末位标记](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558) |
| 合成戍卫塔 | 配方 `vault_pillar_guard_constr_plans`（戍卫塔套装）＝piece_1×1＋piece_2×1＋piece_3×2，`TECH.VAULT_REFINE_ONE`、`nounlock`——须圣殿锻台解锁（试炼房钥匙链）；套装只能部署在圣殿虚室**外** | [配方](../../../raw/current/scripts/recipes.lua#L1091)、[部署门禁](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L971-L997) |
| 建造链 | 套装部署 `vault_pillar_guard_constr`（戍卫塔基址）→ 材料齐 → 替换为 `vault_pillar_guard_dormant`（crafted 态，无苔、structure 标签）；基址外被 `power_point` 脉冲占有即激活成戍卫塔 | [建造完成](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L858-L860)、[激活](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L705-L711) |
| 进贡蚁狮 | 蚁狮接受 `rocktribute > 0` 的物品，还须无待发回礼、无待战斗数据（[AcceptTest](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119)）：零件 18 ×（⅓ 天/点）＝6 天增量，加到 `maxragetime` 与当前剩时后**各钳 6 天**（`ANTLION_RAGE_TIME_MAX`）——每次进贡按缺口补至封顶，不产生超额；剩时随时间流逝下降且过收礼门禁后，下一件能把差额补回；`goldvalue > 0` 另触发回礼 `townportaltalisman`（未领走前拒收后续物品） | [结算](../../../raw/current/scripts/prefabs/antlion.lua#L134-L151)、[上限与换算](../../../raw/current/scripts/tuning.lua#L3331-L3333) |
| 回收 | 锤/拆掉落走 `AllRecipes`：三零件有各自 `DeconstructRecipe`（piece_1→铥矿碎片1＋月岩2；piece_2→碎片2＋杯状小饰品；piece_3→碎片1＋月岩1）；基址锤出 4 零件；crafted 塔锤出 4 零件＋铥矿/月岩/切石各 4（HAMMER 按 50% 向上取整） | [零件拆解](../../../raw/current/scripts/recipes.lua#L1697-L1699)、[塔拆解](../../../raw/current/scripts/recipes.lua#L1575-L1577)、[锤掉落规则](../../../raw/current/scripts/components/lootdropper.lua#L242-L247)、[比例](../../../raw/current/scripts/tuning.lua#L155) |

## 名称核验

po（`languages/chinese_s.po`）精确键：[VAULTRELIC 圣殿遗物](../../../raw/current/scripts/languages/chinese_s.po#L353965-L353967)、[VAULTRELIC_BOWL 仿制圣殿碗](../../../raw/current/scripts/languages/chinese_s.po#L353970-L353972)、[VAULTRELIC_BROKEN 破损圣殿遗物](../../../raw/current/scripts/languages/chinese_s.po#L353975-L353977)、[VAULTRELIC_PLANTER 仿制圣殿花盆](../../../raw/current/scripts/languages/chinese_s.po#L353980-L353982)、[VAULTRELIC_VASE 仿制圣殿花瓶](../../../raw/current/scripts/languages/chinese_s.po#L353985-L353987)、[piece_1 戍卫塔核心](../../../raw/current/scripts/languages/chinese_s.po#L354085-L354087)、[piece_2 火花插槽](../../../raw/current/scripts/languages/chinese_s.po#L354090-L354092)、[piece_3 曲柄关节器](../../../raw/current/scripts/languages/chinese_s.po#L354095-L354097)、[DESCRIBE 通用检视](../../../raw/current/scripts/languages/chinese_s.po#L21855-L21857)。关联名：戍卫塔本体 `VAULT_PILLAR_GUARD`＝"远古戍卫塔"（[L354060-L354062](../../../raw/current/scripts/languages/chinese_s.po#L354060-L354062)）、套装"戍卫塔套装"、基址"戍卫塔基址"、crafted 态 `VAULT_PILLAR_GUARD_CRAFTED`＝"戍卫塔"、休眠态＝"远古之塔"。工作名"宝库遗物／守卫柱碎片"不是显示名，进 aliases 作检索。

## 典型接入

### 给遗物插花追加自定义效果

- 前提与选择：服务端 `AddPrefabPostInit` 包一层 `vase:SetOnDecorateFn`（组件字段是 `ondecorate`，装饰成功后回调）；不复写原版回脑逻辑。回调发生在扣物并 `SetFlower` **之后**，读盆状态拿到的是新花。
- 生效与撤销：每次插花成功触发一次；实体移除随组件清理。

```lua
-- modmain.lua（服务端）
AddPrefabPostInit("vaultrelic_vase", function(inst)
    if GLOBAL.TheWorld.ismastersim and inst.components.vase ~= nil then
        local old = inst.components.vase.ondecorate
        inst.components.vase:SetOnDecorateFn(function(inst2, giver, item, flowerid)
            if old ~= nil then old(inst2, giver, item, flowerid) end
            if giver ~= nil and giver.components.talker ~= nil then
                local vase = inst2.components.vase
                local swap = GLOBAL.TUNING.VASE_FLOWER_SWAPS[flowerid]
                if not vase:HasFreshFlower() then
                    giver.components.talker:Say("这朵插上时就没花期了，直接算枯花。")
                elseif swap ~= nil and swap.lightsource then
                    giver.components.talker:Say("光源花插上了，按剩余花期发光。")
                else
                    giver.components.talker:Say("普通花插上了，不计时枯萎。")
                end
            end
        end)
    end
end)
```

- 调整与验证：回调在物品已被消耗、新花已写入后触发（`item` 已 `Remove()`，只可读其 prefab/flowerid 参数；`inst2.components.vase:HasFreshFlower()`／`GetTimeToWilt()` 读到的是新花状态）。先判 `HasFreshFlower()` 再看光源配置：零新鲜度插入（`wilt_time=0`）时光源花同样记 not fresh 并关灯（[SetFlower](../../../raw/current/scripts/components/vase.lua#L119-L154)），不能按 `lightsource` 直接断言发光；`vaultrelic_planter` 同理。示例只做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **误区：`vault_pillar_guard_pieces` 是一个注册名。** 文件/资产名与注册名不同：循环注册的是 `_1`～`_3` 三个带编号 Prefab，按精确名检索才命中的（[L42](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L42)）。
- **边界：柱上的遗物不是可拆除结构。** 附柱移除了 workable／inventoryitem，`no_deconstruction` 再挡拆解类效果；要回收只能回收玩家自建的塔基/塔，柱上世界生成件拿不下来。
- **边界：`MakeHauntableWork` 不推进工作。** 注册的空回调返回 false（[standardcomponents L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108)）——作祟不会锤碎遗物，别按函数名推断。
- **边界：遗物不是"打死戍卫塔掉的东西"。** 遗物来自柱子装饰与锻造，与戍卫塔无关；戍卫塔掉的才是零件（两族页面同页只为组织方便，掉落链不同）。
- **边界：零件进贡是"每次补至封顶"，不是"只有第一件有效"。** 单件 18×⅓ 天＝6 天增量，`maxragetime` 与计时器剩时两处都按 `math.min(原值＋增量, 6 天)` 钳制（[结算](../../../raw/current/scripts/prefabs/antlion.lua#L134-L151)）——同一结算时点两处都已满 6 天时下一件增益为 0；但剩时随流逝下降且过收礼门禁（无待发回礼、无待战斗数据，[AcceptTest](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119)）后，下一件能把差额补回；怒气爆发后 `maxragetime` 按 0.8 折减、下限 1 天（[ontimerdone](../../../raw/current/scripts/prefabs/antlion.lua#L166-L173)），此后进贡重新有效。`goldvalue` 只影响是否回礼（回礼未领走前直接拒收后续物品），不影响计时。
- **边界：插花消耗原物，"+5 回脑"按新花判定、常规流程拿不到。** 花会被移除。非零花期的光源花才会排枯萎任务，普通花以 fresh 状态装入时不计时。回脑检查发生在新花写入之后，fresh 的普通花不给 +5，光源花条目本身为 0 点。只有插入时新鲜度为 0 且 giver 带 `sanity` 组件的非光源花条目才给 +5（[Decorate](../../../raw/current/scripts/components/vase.lua#L198-L228)、[OnDecorate](../../../raw/current/scripts/prefabs/vaultrelic.lua#L81-L86)），而花瓣／勿忘我到 0% 已被腐烂物替换（[petals](../../../raw/current/scripts/prefabs/petals.lua#L102-L105)）。
- **未核验**：戍卫塔激活后的守卫玩法（归戍卫塔页）、房间布局逐间柱数清点（仅抽验调用行）、游戏运行。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，Steam buildid 26474873；2026-11-19 复检补验插花时序（`vase.lua` Decorate／SetFlower 与 `vaultrelic.lua` OnDecorate／GetStatus、`perishable.lua` 到点替换语义、`petals.lua` onperishreplacement）、附柱加权轮转（`vault_pillar.lua` AttachRelic 取位／移队尾、柱无接收端）与蚁狮补至封顶语义（`antlion.lua` AcceptTest／OnGivenItem／ontimerdone）。`vaultrelic.lua` 259 行与 `vault_pillar_guard_pieces.lua` 56 行全文；`vault_pillar.lua`（AttachRelic）、`vault_furniture.lua`（装饰接收）、`vault_pillar_guard.lua`（掉落表/SetupFn/建造链/部署门禁）、`vault_key_trial.lua`（末位守卫战利品）、`vaultroom_defs.lua`（生成点行）、`archive_lockbox.lua`（发放映射）、`antlion.lua`（进贡结算）、`vase.lua`/`workable.lua`/`lootdropper.lua`（组件语义）、`recipes.lua`/`recipes_filter.lua`/`constants.lua`/`tuning.lua`、简中译名精确检索已核验。`Prefab("vault_pillar_guard_pieces")` 与 `DeconstructRecipe("vaultrelic_*` 以完整模式全域反查 0 命中。
- 2026-11-28，Steam buildid 26797476 局部源码复核覆盖家具装饰的 GIVE 候选与执行、`AbleToAcceptDecor`、`AcceptDecor` 和圆桌的附加接收测试。配方、蓝图发放、插花、蚁狮进贡等既有结论沿用 26474873 审阅记录。
- 游戏运行：未运行；数值（TUNING 键值）均为定义值，未实测。

## 相关链接

- 同批圣殿任务物：[[reference/prefabs/vault-key]]（钥石）、[[reference/prefabs/vault-teleporter]]（圣殿路标）、[[reference/prefabs/vault-orb]]（未精炼宝珠）
- 戍卫塔侧：[[reference/prefabs/vault_pillar_guard_swipe_fx]]（戍卫塔攻击特效；零件由塔掉落）
- [[reference/prefabs/vault-pillar-guard#从套装到休眠塔|戍卫塔套装、施工与塔体转换]]
- 知识来源链：[[reference/prefabs/archive-lockbox]]（蒸馏的知识——遗物蓝图的发放端）

返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
