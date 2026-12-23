---
title: "阿比盖尔之花（abigail_flower）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "温蒂的专属召唤道具：开局物品又可配方重制，物品侧提供身份标签与幽灵指令法术书，召唤／收回／改变行为由持有者的 ghostlybond 执行，另带药剂重定向、按附近玩家纽带等级变化的地面外观，以及与幽灵配对的花皮肤。"
aliases: ["abigail_flower", "阿比盖尔之花", "阿比盖尔的花", "温蒂之花", "温蒂的花", "召唤阿比盖尔", "幽灵指令花", "abigail_flower_ancient", "abigail_flower_creepy", "abigail_flower_dessert", "abigail_flower_formal", "abigail_flower_funeral", "abigail_flower_gladiator", "abigail_flower_handmedown", "abigail_flower_ice", "abigail_flower_lunar", "abigail_flower_lureplant", "abigail_flower_magma", "abigail_flower_masquerade", "abigail_flower_nature", "abigail_flower_pirate", "abigail_flower_rose", "abigail_flower_shadow", "abigail_flower_survivor", "abigail_flower_victorian", "abigail_flower_yule"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/abigail_flower.lua", "prefabs/ghostcommand_defs.lua", "prefabs/wendy.lua", "components/ghostlybond.lua", "components/summoningitem.lua", "components/ghostlyelixirable.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/playercontroller.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "item_blacklist.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔之花（abigail_flower）

## 快速判断

- 职责与适用：花的物品实体注册为 `abigail_flower`（[注册](../../../raw/current/scripts/prefabs/abigail_flower.lua#L456)），是温蒂的开局物品与可重制道具。花本身不生成幽灵：召唤、收回与行为切换都由**持有者的 `ghostlybond` 组件**执行，花只提供身份标签、法术书指令与皮肤 build（[动作执行](../../../raw/current/scripts/actions.lua#L3688-L3698)）。
- 名称：`STRINGS.NAMES.ABIGAIL_FLOWER`＝阿比盖尔之花（[po](../../../raw/current/scripts/languages/chinese_s.po#L341200-L341202)），工厂无 `SetPrefabNameOverride`，注册名与显示名一致。
- 优先使用：查"花怎么被使用／是否被消耗／怎么收回"读本页"物品侧流程"；查召唤、收回与升级的动画表现读 [[reference/prefabs/abigailsummonfx]]；查纽带等级成长与 `Summon`／`Recall` 内部读 [[reference/components/ghostlybond]]。
- 重要副作用：花**没有耐久、也不被移除**——召唤／收回成功后仍是同一件物品；物品侧的实际副作用是按附近玩家纽带等级换地面外观、持有者或技能变化时重算法术书、以及作为幽灵药剂的施加重定向目标（[组件段](../../../raw/current/scripts/prefabs/abigail_flower.lua#L358-L377)）。
- 修改边界：同文件另有 5 个 FX 注册（`abigailsummonfx`、`abigailsummonfx_mount`、`abigailunsummonfx`、`abigailunsummonfx_mount`、`abigaillevelupfx`，[注册段](../../../raw/current/scripts/prefabs/abigail_flower.lua#L456-L461)）归 FX 页；幽灵本体行为归 abigail 与 ghostlybond。查花的具体皮肤与同套幽灵外观见[花皮肤](#花皮肤)。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `abigail_flower` | 单工厂 `fn`（无变体）：网络段（Transform／AnimState／SoundEmitter／MiniMapEntity／Network；bank／build `abigail_flower_rework`、`level0_loop`；`MakeInventoryPhysics`；`MakeInventoryFloatable("small", 0.15, 0.9)`；标签 `abigail_flower`／`give_dolongaction`／`ghostlyelixirable` 与三档背包图覆盖均在 pristine 前设置）→ `SetPristine` → 客户端挂技能刷新回调后返回 → 主模拟补施法（`aoespell`）／药剂宿主／交互与破坏组件 | 物品，无形态切换。`spellbook`／`aoetargeting` 在 **pristine 前**挂载、双端都有，`aoespell` 只在主模拟段补；容器类与耐久类组件不存在，`burnable` 为小件可点燃并可作祟引燃（[工厂](../../../raw/current/scripts/prefabs/abigail_flower.lua#L275-L392)、[标签与覆盖](../../../raw/current/scripts/prefabs/abigail_flower.lua#L295-L309)） |

- 双端状态：`flower_skin_id` 是 `net_hash`（dirty 事件 `abiflowerskiniddirty`），`_updatespells` 是 `net_event`（[netvar](../../../raw/current/scripts/prefabs/abigail_flower.lua#L307-L309)、[通道名](../../../raw/current/scripts/prefabs/abigail_flower.lua#L331-L339)）。客户端读皮肤 id 刷新图覆盖、读 `_updatespells` 重建指令表，二者都不走组件 replica。
- 资源：`anim/abigail_flower.zip`（旧）与 `anim/abigail_flower_rework.zip`（当前使用）、三张 `INV_IMAGE`（level0／2／3）、`SCRIPT scripts/prefabs/ghostcommand_defs.lua`；`abigail_flower_old`／`abigail_flower2`／`abigail_flower_haunted`／`abigail_flower_wilted` 四张图注明 deprecated，仅为模组保留（[assets](../../../raw/current/scripts/prefabs/abigail_flower.lua#L1-L16)）。`scrapbook_deps` 记为幽魂花与噩梦燃料（[图鉴依赖](../../../raw/current/scripts/prefabs/abigail_flower.lua#L289)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`spellbook` | 幽灵指令轮盘的数据源：`SetRequiredTag("ghostlyfriend")`、半径 100、初始表为 `GetBaseCommands()`，持有者变化时整表替换为 `GetGhostCommandsFor(owner)` | 双端（pristine 前挂）；`_updatespells:push()` 只发生在持有者变化、`spellupdateneeded`、召唤／收回完成；技能激活／停用只服务端就地重算，客户端靠自己的 `onactivateskill_client`／`ondeactivateskill_client` 监听重算 | [挂载](../../../raw/current/scripts/prefabs/abigail_flower.lua#L311-L319)、[刷新](../../../raw/current/scripts/prefabs/abigail_flower.lua#L22-L50)、[服务端回调](../../../raw/current/scripts/prefabs/abigail_flower.lua#L344-L350)、[指令表](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L345-L370) |
| 组件：`aoespell`／`aoetargeting` | 指令的目标选取：允许水面、准星颜色与双摇杆参数；轮盘选中指令后把施法函数挂到 `aoespell` | 双端；`aoespell` 只在主模拟补 | [瞄准](../../../raw/current/scripts/prefabs/abigail_flower.lua#L260-L272)、[组件](../../../raw/current/scripts/prefabs/abigail_flower.lua#L321-L329) |
| 组件：`ghostlyelixirable` | 让花成为药剂的"可施用宿主"，并用 `overrideapplytotargetfn` 把目标改成 `doer.components.ghostlybond.ghost`（喂给阿比盖尔而非花） | 仅主模拟；无绑定幽灵时目标为 nil，由药剂侧决定失败 | [重定向](../../../raw/current/scripts/prefabs/abigail_flower.lua#L212-L214)、[挂载](../../../raw/current/scripts/prefabs/abigail_flower.lua#L360-L361)；药剂全链见 [[reference/prefabs/ghost-remedies]] |
| 组件：`summoningitem` | 空标记组件，只作动作 fn 的门槛；`CASTSUMMON`／`CASTUNSUMMON`／`COMMUNEWITHSUMMONED` 三处 fn 都要求 `invobject.components.summoningitem` 成立 | 主模拟；动作候选由组件动作与状态分派决定 | [组件](../../../raw/current/scripts/components/summoningitem.lua#L2-L4)、[三个 fn](../../../raw/current/scripts/actions.lua#L3688-L3708) |
| 组件：`inventoryitem`／`inspectable`／`lootdropper` | 可拾取可携带；`inspectable.getstatus` 按 `_bond_level`（被持有时改读观察者的纽带等级）显示 LEVEL1/2/3；`lootdropper` 供点燃等破坏路径使用 | 主模拟；`getstatus` 读的是客户端可见字段 | [检查状态](../../../raw/current/scripts/prefabs/abigail_flower.lua#L222-L231)、[组件](../../../raw/current/scripts/prefabs/abigail_flower.lua#L363-L368) |
| 组件：`burnable`／传播／`hauntable` | `MakeSmallBurnable` 后清空 `fxdata` 再挂营火火苗、`MakeSmallPropagator`、`MakeHauntableLaunch`（作祟前先让花落地） | 主模拟 | [L372-L377](../../../raw/current/scripts/prefabs/abigail_flower.lua#L372-L377) |
| 标签：`abigail_flower`／`give_dolongaction` | `abigail_flower` 让 SGwilson 把涉及它的动作分派到召唤／收回／交谈状态；`give_dolongaction` 只影响"给出"动作时长 | 双端（pristine 前） | [标签](../../../raw/current/scripts/prefabs/abigail_flower.lua#L295-L297)、[状态分派](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1359-L1370) |
| SG：`summon_abigail`／`unsummon_abigail`／`commune_with_abigail`／`applyelixir` | 四个状态按花的标签与法术书指令选择；召唤／收回状态在固定帧 `PerformBufferedAction`，失败回退并清理 FX；`applyelixir` 从背包 `FindItem` 找花做符号覆盖 | 客户端另有一份同名分派（SGwilson_client） | [召唤](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9628-L9724)、[收回](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9726-L9798)、[药剂](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25223-L25267) |
| 实例字段／钩子 | `OnOwnerUpdated`／`topocket`／`toground` 等实例钩子：持有者变化经 `onputininventory`／`ondropped` 与背包装备事件接线，睡眠时取消地面刷新任务、唤醒后重排 | 主模拟；背包嵌套（背包装备／卸下）单独处理 | [持有者跟踪](../../../raw/current/scripts/prefabs/abigail_flower.lua#L97-L197)、[接线](../../../raw/current/scripts/prefabs/abigail_flower.lua#L352-L387) |
| 关联 Prefab：5 个 FX | 召唤／收回按骑乘选名、升级固定用 `abigaillevelupfx`；由玩家状态生成并父挂，花只提供 skin build | 见 FX 页，本页不展开 | [[reference/prefabs/abigailsummonfx]]；[注册](../../../raw/current/scripts/prefabs/abigail_flower.lua#L456-L461) |
| API／数据：`ghostcommand_defs` | 指令表 `GetBaseCommands`／`GetGhostCommandsFor(owner)`：收回指令固定在内，改变行为与技能指令按持有者标签与技能追加 | 客户端与服务端都调用 | [指令定义](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L26-L55)、[技能追加](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L345-L366) |
| 资源：`abigail_flower_rework.zip` | bank／build 与地面 `level0..3` 动画、`abigail_flower.png` 小地图图标 | 原版复用；动画内容未解包核验 | [工厂](../../../raw/current/scripts/prefabs/abigail_flower.lua#L284-L291) |

## 物品侧流程

### 获得

- 开局：温蒂的 `GAMEMODE_STARTING_ITEMS.WENDY = {"abigail_flower"}`（[起点物品](../../../raw/current/scripts/tuning.lua#L3464)）。
- 配方：`ghostflower` 1＋`nightmarefuel` 1，`TECH.NONE`，`builder_tag="ghostlyfriend"`（[配方](../../../raw/current/scripts/recipes.lua#L149)）；所以"花丢了就没了"不成立，可从幽魂花重制。
- 老存档改装：读档数据里出现旧字段 `data.abigail` 时，温蒂补发一朵花（[改装](../../../raw/current/scripts/prefabs/wendy.lua#L330-L335)）。

### 三个动作入口

1. **对花本身使用**：`summoningitem` 组件动作按持有者标签二选一——`ghostfriend_notsummoned` 给 `CASTSUMMON`，`ghostfriend_summoned` 给 `COMMUNEWITHSUMMONED`（[候选](../../../raw/current/scripts/componentactions.lua#L2998-L3004)）。
2. **把花用在阿比盖尔身上**：目标须是阿比盖尔、其跟随者主人是该玩家、且玩家带 `ghostfriend_summoned`，才给 `CASTUNSUMMON`（[候选](../../../raw/current/scripts/componentactions.lua#L1828-L1832)）。
3. **指令轮盘**：指令有三条执行链——"收回"先给花加 `unsummoning_spell` 标签，`CAST_SPELLBOOK` 分派改走 `unsummon_abigail`；改变行为、逃跑、惊吓等以 `CastSpellBookFromInv` 执行的指令走 `commune_with_abigail`（实际效果在 `spellbook`／`aoespell` 的施法函数里）；"攻击指定点"与"指定点作祟"改由 `aoespell` + AoE 选地链执行，不经过该状态（[指令定义](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L26-L110)、[选地指令](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L210-L235)、[分派](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1699-L1704)）。

召唤与收回落到 `ghostlybond`：`Summon(花)`（用花的 `linked_skinname`／`skin_id` 给幽灵换肤）与 `Recall(false)`；改变行为指令调 `ChangeBehaviour()`；逃跑、惊吓与两条选地指令同样**经纽带组件取得存活幽灵**（`DoGhostSpell` 先读 `doer.components.ghostlybond`，无绑定或幽灵已死亡即失败），再对幽灵推事件或切状态——区别在于它们操作的是幽灵本身，而不是绑定关系（[动作 fn](../../../raw/current/scripts/actions.lua#L3688-L3708)、[换肤与状态](../../../raw/current/scripts/components/ghostlybond.lua#L167-L212)、[DoGhostSpell](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L124-L168)）。

### 指令轮盘

- 打开前先过 `spellbook:CanBeUsedBy`；未召唤（`ghostfriend_notsummoned`）时角色指令轮盘对**花**这一件硬编码跳过，避免空轮盘（[跳过](../../../raw/current/scripts/components/playercontroller.lua#L2500-L2510)）。
- 服务端在持有者变化、`onactivateskill_server`／`ondeactivateskill_server`、`ghostlybond_summoncomplete`／`ghostlybond_recallcomplete` 时重算指令表；被放进背包（`hasTag("backpack")`）时只换表不挂监听（[刷新条件](../../../raw/current/scripts/prefabs/abigail_flower.lua#L135-L168)）。

### 地面外观与皮肤

- 花在地上时每 0.5 秒找一次"最近的合格玩家"：既非死亡也非幽灵（`not IsEntityDeadOrGhost`）、有 `ghostlybond`、不在 `ghostbuild` 状态、可见、带 `ghostlyfriend`，且与花的平方距离严格小于 `ABIGAIL_FLOWER_PROX_DIST`（6×6，即 6 格内）；候选只来自 `AllPlayers` 逐个筛选，`POPULATING` 期间直接为空，不按 shard／洞穴额外排除；取该玩家的 `bondlevel`（0–3）决定 `levelN_loop` 动画与循环音效；等级变化时 0→N 播 `levelN_pre`、N→0 播 `level<旧级>_pst`，非零等级之间直接切 `levelN_loop`；例外是**落地首帧**——`toground` 先把 `_bond_level` 置 -1 强制刷新，首次刷新必走 else 分支、直接播 `levelN_loop` 而不播 `_pre`（[刷新](../../../raw/current/scripts/prefabs/abigail_flower.lua#L57-L94)、[落地强制刷新](../../../raw/current/scripts/prefabs/abigail_flower.lua#L189-L196)、[调值](../../../raw/current/scripts/tuning.lua#L4836)）。
- 背包图按等级覆盖：`bondlevel0`／`bondlevel2`／`bondlevel3` 三档 tex，等级 1 用默认图；皮肤由 `flower_skin_id` 驱动，把 build 名里的 `abigail_` 换成 `abigail_flower_` 再补等级后缀（[图覆盖](../../../raw/current/scripts/prefabs/abigail_flower.lua#L233-L252)、[图覆盖注册](../../../raw/current/scripts/prefabs/abigail_flower.lua#L299-L309)）。
- 花在地上被任何持有者拾起后立即停止地面刷新（`onputininventory`），落地重开；实体睡眠时任务被取消，唤醒后按随机相位重排（[落地／入包](../../../raw/current/scripts/prefabs/abigail_flower.lua#L180-L210)）。

### 花皮肤

下表 19 项都在 `PREFAB_SKINS.abigail_flower` 中，注册的 `base_prefab` 为 `abigail_flower`。每项的 `build_name_override` 是同套 `abigail_*`，物品数据同时把花的皮肤 ID 和该幽灵 ID 登记为 `AddSkinLinkInput(花, 幽灵)`。花侧 `skin_tags` 为空，且 `ITEM_DISPLAY_BLACKLIST` 让 `ShouldDisplayItemInCollection` 对它们返回 `false`。幽灵侧授予花皮肤的 `granted_items` 与实际幽灵换肤见 [[reference/prefabs/abigail#阿比盖尔皮肤|阿比盖尔皮肤]]。 [宿主清单](../../../raw/current/scripts/prefabskins.lua#L26-L47) · [皮肤关联](../../../raw/current/scripts/skins_defs_data.lua#L4734-L4752) · [展示黑名单](../../../raw/current/scripts/item_blacklist.lua#L3-L23) · [收藏展示门](../../../raw/current/scripts/skinsutils.lua#L1453-L1461) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L394045-L394137)

| 花皮肤注册 | 简中名 | 对应幽灵皮肤及共用 build |
|---|---|---|
| [`abigail_flower_ancient`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L41-L51) | 古代 | `abigail_ancient` |
| [`abigail_flower_creepy`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L53-L63) | 超自然 | `abigail_creepy` |
| [`abigail_flower_dessert`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L65-L75) | 甜点 | `abigail_dessert` |
| [`abigail_flower_formal`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L77-L87) | 鬼宾 | `abigail_formal` |
| [`abigail_flower_funeral`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L89-L99) | 悼殇 | `abigail_funeral` |
| [`abigail_flower_gladiator`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L101-L111) | 角斗士 | `abigail_gladiator` |
| [`abigail_flower_handmedown`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L113-L123) | 怀旧 | `abigail_handmedown` |
| [`abigail_flower_ice`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L125-L135) | 下雪 | `abigail_ice` |
| [`abigail_flower_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L137-L147) | 前往月亮 | `abigail_lunar` |
| [`abigail_flower_lureplant`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L149-L159) | 眼球草服饰 | `abigail_lureplant` |
| [`abigail_flower_magma`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L161-L171) | 岩浆 | `abigail_magma` |
| [`abigail_flower_masquerade`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L173-L183) | 假面舞会 | `abigail_masquerade` |
| [`abigail_flower_nature`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L185-L195) | 绿色系 | `abigail_nature` |
| [`abigail_flower_pirate`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L197-L207) | 江洋大盗 | `abigail_pirate` |
| [`abigail_flower_rose`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L209-L219) | 玫瑰 | `abigail_rose` |
| [`abigail_flower_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L221-L231) | 凯旋 | `abigail_shadow` |
| [`abigail_flower_survivor`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L233-L243) | 垂死坚持 | `abigail_survivor` |
| [`abigail_flower_victorian`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L245-L255) | 维多利亚 | `abigail_victorian` |
| [`abigail_flower_yule`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L257-L267) | 假日灵魂 | `abigail_yule` |

- 主模拟初始化花皮肤时，`abigail_flower_init_fn` 用对应的 `abigail_*` build 与默认 `abigail_flower_rework` 调用 `SetSkin`，把 `skin_id` 同步到 `flower_skin_id`，并更新物品图名。它从传入 build 名剔除 `_flower` 得到 `linked_skinname`。本组传入的已是幽灵 build 名，因而原样用作召唤目标皮肤。清除回调恢复默认 build、清空 `linked_skinname`、重置物品图名。 [初始化与清除](../../../raw/current/scripts/prefabskin.lua#L2274-L2288) · [召唤取值](../../../raw/current/scripts/components/ghostlybond.lua#L167-L178)
- 温蒂的召唤与收回状态从花读 `GetSkinBuild()`，有值时用它覆盖手中及相应 FX 的 `flower` 符号。 [召唤状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9632-L9640) · [召唤 FX](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9657-L9668) · [收回状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9735-L9743) · [收回 FX](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9755-L9765)

## 典型接入

### 让自定义召唤道具复用同一套物品侧门禁

- 前提与选择：分两段放——**公共段**（`SetPristine` 之前，双端都执行）加 `abigail_flower` 标签，**主模拟段**（`if not TheWorld.ismastersim then return inst end` 之后）装 `summoningitem`。标签决定 SGwilson／SGwilson_client 选哪个状态，组件决定动作 fn 是否执行；标签不是装饰，缺了就没有专属施法动作。
- 生效与撤销：没有花标签时，召唤与收回回退通用 `castspell`，而**改变行为回退 `dolongaction`**（不是 `castspell`）；`summoningitem` 只影响动作生成与 fn 执行。实际召唤条件仍在 `ghostlybond:Summon`——需要已有绑定且处于未召唤态的 ghost；`pethealthbar` 是**持有者（玩家）**的组件，`Summon` 里直接调用 `pethealthbar:SetPetSkin`、无 nil 检查，缺组件会在召唤时报错而不是返回失败。
- 还需要什么：轮盘不是标签带来的——要另挂 `spellbook`（指令表 `GetBaseCommands`／`GetGhostCommandsFor`）与 `aoespell`／`aoetargeting`，并把每条指令的 `execute` 接到 `CastSpellBookFromInv` 或选地链；`ghostcommand_defs` 的指令定义可直接当模板。
- 原版依据：服务端分派见 [SGwilson](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1359-L1370)、客户端同读标签见 [SGwilson_client](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L640-L651)、公共段标签与主模拟段组件见 [abigail_flower](../../../raw/current/scripts/prefabs/abigail_flower.lua#L300-L309) 与 [组件段](../../../raw/current/scripts/prefabs/abigail_flower.lua#L358-L370)。

```lua
-- 公共段（SetPristine 之前，双端都执行）
inst:AddTag("abigail_flower")  -- SGwilson／SGwilson_client 据此选 summon/unsummon/commune；否则回退 castspell／dolongaction

-- 主模拟段（if not TheWorld.ismastersim then return inst end 之后）
inst:AddComponent("summoningitem")  -- CASTSUMMON/CASTUNSUMMON/COMMUNEWITHSUMMONED 的 fn 门槛
-- 轮盘另需：spellbook（指令表）+ aoespell/aoetargeting + 各指令 execute 接线
```

- 调整与验证：替换点是标签（公共段）与组件（主模拟段）的放置位置；示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：召唤成功时花会被消耗或替换。** 全文件没有对花的 `Remove`／转化调用，成功与否只体现在 `ghostlybond` 状态；用"花还在不在"判断召唤失败会误判。[工厂与动作](../../../raw/current/scripts/prefabs/abigail_flower.lua#L275-L392)
- **动画先于结算**：召唤状态在 62 帧才 `PerformBufferedAction`，收回在 26 帧；FX 生成早于结算，看到特效不代表召唤成功（失败会回帧并移除仍保存的 FX，[召唤](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9657-L9697)、[收回](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9755-L9797)）。
- **边界：`CASTUNSUMMON` 只出现在"花→阿比盖尔"这一条候选上**；直接对花右键得到的是召唤或改变行为，收回要么指向阿比盖尔，要么走轮盘的收回指令。
- **边界：地面等级动画的候选池很小**——只统计满足五个条件的玩家：不可见（含 limbo）、`ghostbuild` 状态、或距离不严格小于 6 格的玩家都不参与；`POPULATING` 期间直接无候选，没人合格时固定 `level0`。
- **边界：皮肤覆盖依赖 skin build 名**，无名或名不含 `abigail_` 的 build 会被替换成不含皮肤前缀的 tex 名；改皮肤命名规则时要同步这段字符串处理（[覆盖](../../../raw/current/scripts/prefabs/abigail_flower.lua#L233-L241)）。
- **药剂不是喂给花**：`ghostlyelixirable` 把目标改写成绑定幽灵，花只是"可被找到的宿主"；无绑定幽灵时目标为空，失败提示与拒绝条件归药剂与动作侧（[[reference/prefabs/ghost-remedies]]）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。阿比盖尔之花新增“甜点”，共 19 项，沿用同套幽灵的动画。仅静态核对，未实机测试。
- 源码审阅：整页基线为 Steam build 26474873（2026-11-16），核验花工厂与双端分段、动作候选和状态分派、指令轮盘、地面等级外观、皮肤图覆盖、药剂重定向、获得链及 5 个 FX 的归属。2026-11-29 用 Steam build 26797476 定向核对「花皮肤」的 18 个注册、简中名、同套幽灵与 build、收藏展示门，以及花外观在召唤／收回中的接线。
- 未覆盖：五个 FX 的动画内容与时长（归 [[reference/prefabs/abigailsummonfx]]）、皮肤美术资源、幽灵换肤后的实际外观、指令轮盘在客户端的实际显示时序。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

## 相关链接

- [[reference/components/ghostlybond]]：召唤／收回／等级成长的组件侧实现。
- [[reference/prefabs/abigailsummonfx]]：召唤、收回与升级特效。
- [[reference/prefabs/ghost-remedies]]：幽魂花与九种幽灵药剂，含本花作为药剂宿主的完整施用链。
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
