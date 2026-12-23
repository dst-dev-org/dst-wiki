---
title: "幽魂花与阿比盖尔药剂（ghostflower、ghostly_elixirs）"
created: 2026-11-14
updated: "2026-12-20"
type: prefab
summary: "哀悼荣耀（幽魂花）由墓地小幽灵的玩具刷新，是全部幽灵灵药与温蒂花系配方的共用原料；ghostly_elixirs.lua 以 potion+buff 循环工厂注册 9 件药剂与 9 个隐藏 buff 实体，经 APPLYELIXIR 两路施用（戴幽魂花冠者转喂佩戴者；温蒂背包右键经阿比盖尔之花喂阿比盖尔），同键 debuff 只续时、普通与超级双键并存。"
aliases: ["ghostflower", "ghostlyelixir_slowregen", "ghostlyelixir_slowregen_buff", "ghostlyelixir_fastregen", "ghostlyelixir_fastregen_buff", "ghostlyelixir_shield", "ghostlyelixir_shield_buff", "ghostlyelixir_attack", "ghostlyelixir_attack_buff", "ghostlyelixir_speed", "ghostlyelixir_speed_buff", "ghostlyelixir_retaliation", "ghostlyelixir_retaliation_buff", "ghostlyelixir_revive", "ghostlyelixir_revive_buff", "ghostlyelixir_shadow", "ghostlyelixir_shadow_buff", "ghostlyelixir_lunar", "ghostlyelixir_lunar_buff", "哀悼荣耀", "幽魂花", "幽灵花", "亡者补药", "灵魂万灵药", "不屈药剂", "夜影万金油", "强健精油", "蒸馏复仇", "恐怖经历", "诅咒之苦", "光之怒", "幽灵灵药", "阿比盖尔药剂", "幽魂药剂"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ghostflower.lua", "prefabs/ghostly_elixirs.lua", "components/ghostlyelixir.lua", "components/ghostlyelixirable.lua", "prefabs/smallghost.lua", "prefabs/gravestone.lua", "prefabs/abigail_flower.lua", "prefabs/abigail.lua", "prefabs/player_common.lua", "prefabs/hats.lua", "prefabs/wendy.lua", "prefabs/skilltree_wendy.lua", "prefabs/ghostvision_buff.lua", "prefabs/elixir_container.lua", "fx.lua", "containers.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "components/health.lua", "components/debuffable.lua", "components/debuff.lua", "components/timer.lua", "componentutil.lua", "recipes.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 幽魂花与阿比盖尔药剂（ghostflower、ghostly_elixirs）

本页覆盖两个文件的注册：`ghostflower`（物品，哀悼荣耀）与 `ghostly_elixirs.lua` 循环注册的 9 件药剂物品＋9 个伴随 buff 实体（potion_prefab＋buff_prefab 成对，[L635-L636](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L635-L636)）。药剂是给「幽灵系目标」用的施用族：不进 `edible`，靠 APPLYELIXIR 动作挂 debuff；阿比盖尔本体见 [[reference/prefabs/abigail|阿比盖尔]]、花与祭坛见 [[reference/prefabs/abigail-flower|阿比盖尔之花]]、[[reference/prefabs/sisturn|姐妹骨灰罐]]，ghostvision_buff 自身归后续批次，本页只定位接线。

## 快速判断

- 职责与适用：`ghostflower` 是温蒂系的万能原料（9 种灵药＋花冠＋蝴蝶＋复活墓的配方材料），也是小幽灵玩法的中枢产物；`ghostlyelixir_*` 九件药剂按「目标筛选 → AddDebuff → 隐藏 buff 实体计时」结算，与万圣节药水同用 debuffable 协议但动作是 APPLYELIXIR 施用、不是吃（EAT）。[注册循环](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L608-L637)、[花注册](../../../raw/current/scripts/prefabs/ghostflower.lua#L81-L81)
- 优先使用：查获得 → [获得途径](#获得途径)；查某瓶药的效果数值 → [药剂效果与数值](#药剂效果与数值)；复刻「喂目标挂 buff、重复喂只续时」→ [使用与 buff 结算](#使用与-buff-结算)；机制推导直接引 [[reference/prefabs/halloween-potions]] 的 AddDebuff／debuffable 章节。
- 重要副作用：同目标同键（`elixir_buff`／`super_elixir_buff`）只存一个 buff，异名药剂先移除旧 buff 再挂新；普通键与超级键（shadow／lunar）各存一个、可并存；对 playerghost 目标 AddDebuff 直接拒绝、药水不消耗。[键选择](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L348-L360)、[死亡／幽灵门禁](../../../raw/current/scripts/entityscript.lua#L2153)
- 修改边界：药剂 FX（36 个注册名）、elixir_container 容器细节、阿比盖尔受击力场与形态本体不在本页展开，只给接线锚点；药剂配方表与产出加成见 [配方](#灵药配方与产出加成)。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ghostflower` | `fn()`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank／build `ghostflower`、`idle` 循环加 bloom shader → tag `ghostflower` → `MakeInventoryFloatable` → `SetPristine()` 端分界；主模拟挂 `inspectable`／`inventoryitem`／`stackable`（上限 `STACK_SIZE_SMALLITEM`=40），`ondropped → toground`，暴露 `DelayedGrow` 供小幽灵用，构造末尾即 `toground`。[L41-L79](../../../raw/current/scripts/prefabs/ghostflower.lua#L41-L79) | 物品；无 `edible`／`burnable`／`perishable`（不腐坏、不可点燃、不能吃）。`toground` 播 `idle` 并随机起帧、排一个 3～9 秒的自续任务 `dofx`：不在 `inlimbo` 时按 1／2 随机生成 `ghostflower_spirit1_fx`／`spirit2_fx` 再排下一次（[dofx](../../../raw/current/scripts/prefabs/ghostflower.lua#L14-L21)）；`DelayedGrow` 藏起实体 0.25～0.5 秒后播 `grow`（[L29-L32](../../../raw/current/scripts/prefabs/ghostflower.lua#L29-L32)）。两个 FX 的注册不在本文件，在 [fx.lua 表注册](../../../raw/current/scripts/fx.lua#L1121-L1133)，见 [[reference/prefabs/ghostflower_spirit1_fx]] |
| `ghostlyelixir_slowregen`／`fastregen`／`shield`／`attack`／`speed`／`retaliation`／`shadow`／`lunar`／`revive`（9 件） | `AddPotion` 按 `potion_prefab = "ghostlyelixir_"..name`、`buff_prefab = potion_prefab.."_buff"` 拼名，9 次调用成对注册 18 名（[循环](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L639-L648)、[拼名](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L608-L610)）；`potion_fn(anim, tunings, buff_prefab)`：bank／build `ghostly_elixirs`、各自 `anim`、tag `ghostlyelixir`（shadow／lunar 另加 `super_elixir`）、`MakeInventoryFloatable`（浮高取各自 `FLOATER` 档）；主模拟记下 `buff_prefab`／`potion_tunings`，挂 `inspectable`／`inventoryitem`／`stackable`（未改上限，默认 `STACK_SIZE_MEDITEM`=20）／`ghostlyelixir`（`doapplyelixerfn = DoApplyElixir`），`fuel`＝`SMALL_FUEL`（15 秒）；hauntable：speed 用自定义 `speed_potion_haunt`，其余 `MakeHauntableLaunch`。[potion_fn](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L395-L453) | 物品；不可食用（无 edible）、不腐坏；deps 按各档非空字段计：恒含自己的 buff 与 `ghostvision_buff`，slowregen／fastregen／shield／attack／speed／retaliation／revive 七档另含 4 个 FX（`fx`＋`dripfx`＋`fx_player`＋`dripfx_player`），shadow／lunar 只定义非玩家 2 个 FX（无 player 变体字段），shield／retaliation 再加各自 `shield_prefab` 力场（[deps](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L620-L630)）。FX 全表见 [[reference/prefabs/ghostlyelixir_slowregen_fx]] |
| `ghostlyelixir_*_buff`（9 个） | `buff_fn(tunings)`：仅主模拟构造（客户端 0 帧自删），`entity:Hide()`、`persists = false`、tag `CLASSIFIED`；挂 `debuff`（AttachedFn／DetachedFn／ExtendedFn，`keepondespawn = true`）与 `timer`（构造即 `StartTimer("decay", tunings.DURATION)`）。[buff_fn](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L573-L606) | 隐藏非网络实体；不单独入库，由宿主 `debuffable:OnSave` 嵌进宿主存档（[OnSave／OnLoad](../../../raw/current/scripts/components/debuffable.lua#L126-L148)） |

## 关联机制导航

| 类型／对象 | 本页注册如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：ghostlyelixir（药剂） | `Apply(doer, target)`：目标带 `elixir_drinker` 先改指向 `inventoryitem.owner`，再问目标 `ghostlyelixirable:GetApplyToTarget`，成功后从栈顶消耗 1 瓶 | 仅主模拟；`doapplyelixerfn` 在 `potion_fn` 里接到 `DoApplyElixir` | [组件全文](../../../raw/current/scripts/components/ghostlyelixir.lua#L8-L29) |
| 组件：ghostlyelixirable（宿主侧） | 默认 `GetApplyToTarget` 返回自身；阿比盖尔之花用 `overrideapplytotargetfn` 改指向 `doer.components.ghostlybond.ghost`；花冠重定向后的佩戴者也靠它承接（见下行动作行） | Abigail（[L890](../../../raw/current/scripts/prefabs/abigail.lua#L890)）、全部玩家（[player_common](../../../raw/current/scripts/prefabs/player_common.lua#L2528)，作用是承接花冠重定向，非投喂挂钩）、阿比盖尔之花（重定向，[L212-L214](../../../raw/current/scripts/prefabs/abigail_flower.lua#L212-L214)、[L360-L361](../../../raw/current/scripts/prefabs/abigail_flower.lua#L360-L361)） | [组件全文](../../../raw/current/scripts/components/ghostlyelixirable.lua#L8-L14) |
| 组件：debuffable／debuff／timer | `EntityScript:AddDebuff(key, prefab, nil, nil, pre_buff_fn)` → 已有同键走 `Extend`，没有才生成 buff 实体；buff 的 `decay` timer 到点或宿主死亡即 `Stop` | 键：普通药共用 `elixir_buff`，shadow／lunar 用 `super_elixir_buff`；机制推导复用 [[reference/prefabs/halloween-potions]] 已核验链路 | [AddDebuff](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[分支](../../../raw/current/scripts/components/debuffable.lua#L95-L107)、[Attach/Extend](../../../raw/current/scripts/components/debuff.lua#L35-L57) |
| 动作：APPLYELIXIR（仅此一路施用） | 两路候选：①对带 `elixir_drinker` 的目标（装备中的幽魂花冠）USEITEM——Apply 把目标换成花冠的 `inventoryitem.owner`＝佩戴者；②`elixirbrewer`（温蒂）背包右键药剂（target=nil）→ `FindItem(ghostlyelixirable)` 命中背包里的阿比盖尔之花→重定向到绑定阿比盖尔，无花报 `NO_ELIXIRABLE`；超级药在花冠路被拒（`TOO_SUPER`）。玩家间转移药瓶走 GIVETOPLAYER，仅转移不施用 | 候选①在 componentactions 的 USEITEM per-component 分支；候选②在 INVENTORY 分支且要求施用者带 `elixirbrewer`；喂花冠时客户端走 `drinkelixir` 状态；`GIVE.fn` 的 `ghostlyelixirable` 分支原版无候选路径 | [USEITEM 候选](../../../raw/current/scripts/componentactions.lua#L1337-L1341)、[INVENTORY 候选](../../../raw/current/scripts/componentactions.lua#L2740-L2744)、[stroverride](../../../raw/current/scripts/actions.lua#L6206-L6214)、[fn](../../../raw/current/scripts/actions.lua#L6217-L6237)、[GIVETOPLAYER](../../../raw/current/scripts/actions.lua#L2354-L2374)、[GIVE 分支（无原版入口）](../../../raw/current/scripts/actions.lua#L2301-L2302) |
| 组件：fuel | 药剂可作普通燃料，值 `SMALL_FUEL` | 全 9 件同值；`fueltype` 默认 `BURNABLE` | [fuel](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L449-L450)、[默认型](../../../raw/current/scripts/components/fuel.lua#L13-L13) |
| 组件：hauntable（speed 专属） | 玩家鬼魂 haunt 速度药剂：药剂被弹飞，鬼魂自身获得 1.75 倍移速 3 秒（`ms_respawnedfromghost` 或到时移除） | 仅 speed 档 `speed_hauntable`；其余药剂只有通用弹飞 | [speed_potion_haunt](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L369-L393) |
| API／数据：skilltree_wendy | `wendy_potion_duration` 使带 `skill_modifier_long_duration` 的药剂时长 ×(1+1)；`wendy_potion_yield` 开启产出掷运；slowregen／fastregen 的 tick 在「带领者有 `wendy_sisturn_3` 且 sisturn 处于开花态」时减半 | 技能组 potion／sisturn；`buff_skill_modifier_fn` 只改时长不改 tick | [时长乘数](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L556-L571)、[tick 减半](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L96-L105)、[potion 技能组](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L108-L146) |
| 关联 Prefab：ghostvision_buff | attack 的玩家分支挂「显形幽灵」视觉 buff，detach 时移除 | 注册在 prefabs/ghostvision_buff.lua，本体归后续批次 | [挂载](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L179-L187)、[注册](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L151-L151) |
| 关联 Prefab：abigailforcefieldbuffed／abigailforcefieldretaliation | shield／retaliation 的 `shield_prefab` 由阿比盖尔受击时取用换装力场；玩家分支则给佩戴者挂固定减 50 点的 `externalreductionmodifiers`（health.lua L630 结算） | 阿比盖尔侧本体见 [[reference/prefabs/abigail|阿比盖尔]] | [取用](../../../raw/current/scripts/prefabs/abigail.lua#L185)、[玩家减伤](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L233-L243)、[结算](../../../raw/current/scripts/components/health.lua#L630) |
| 资源：ghostly_elixirs／ghostflower 动画、spell_icons_wendy | 药剂共用一套 bank/build，按注册 anim 区分瓶身；花共用 `ghostflower` build | 客户端构造段即设齐 | [花资源](../../../raw/current/scripts/prefabs/ghostflower.lua#L1-L12)、[药剂资源](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L612-L617) |

## 获得途径

### 幽魂花：小幽灵与墓地玩具

`ghostflower` 唯一的运行时生成点是小幽灵 `smallghost`：墓碑在世界日期变更时先查两道门——世界里至少有一名玩家、且本墓碑没有有效已绑定小幽灵——才进入概率：每名带 `ghostlyfriend` 的玩家（即温蒂）按幸运公式贡献一项基础 5%（`GHOST_GRAVESTONE_CHANCE`），若其点亮 `wendy_smallghost_1` 再贡献一项基础 10%（`WENDYSKILL_SMALLGHOST_EXTRACHANCE`），各项累加成总概率后**统一掷一次**；掷中后若 50 世界距离（`UNIQUE_SMALLGHOST_DISTANCE`）内没有未接任务的 ghostkid 才生成一只并绑定本墓碑——附近只有接任务（`questing`）的小幽灵不阻挡，**依然可能生成**（[墓碑侧](../../../raw/current/scripts/prefabs/gravestone.lua#L21-L46)、[数值](../../../raw/current/scripts/tuning.lua#L778)、[半径](../../../raw/current/scripts/tuning.lua#L4800)、[技能加成](../../../raw/current/scripts/tuning.lua#L8638)）。小幽灵在墓地附近埋下 `lost_toy_*` 玩具并逐个拾起：每拾起一件玩具在原地长 1 株幽魂花（走 `DelayedGrow`），最后一件额外再长 3 株；温蒂点了 `wendy_smallghost_3` 时每一批都翻倍（[pickup_toy](../../../raw/current/scripts/prefabs/smallghost.lua#L287-L321)、[spawn_ghostflower](../../../raw/current/scripts/prefabs/smallghost.lua#L279-L285)）。

负面断言（检索范围：全 `scripts/` 目录 rg 注册名，含 map／静态布局，2026-11-14）：`SpawnPrefab("ghostflower")` 全库仅 smallghost.lua 一处，无世界生成放置、无宝箱／掉落表条目、无其他消费者生成；`ghostflower` 出现在 gravestone.lua／abigail_flower.lua／hats.lua 等文件里的均为 FX 依赖、scrapbook deps 或配方引用，不是生成点。商店、交易、猪王也不收（无 trader 相关接线）。

### 灵药：配方与产出加成

九瓶灵药全走配方，制作栏是温蒂专属 `ELIXIRBREWING`（owner_tag `elixirbrewer`，温蒂角色常驻 tag，[wendy.lua](../../../raw/current/scripts/prefabs/wendy.lua#L153-L154)、[栏位](../../../raw/current/scripts/constants.lua#L1572-L1572)）；基础六瓶 `TECH.NONE`，revive／shadow／lunar 分别要 `wendy_potion_revive`／`wendy_shadow_2`／`wendy_lunar_2` 技能（[配方](../../../raw/current/scripts/recipes.lua#L151-L159)）。温蒂点 `wendy_potion_yield` 后，制作时有两次掷运：40% 概率多 1 瓶、再 10% 概率再 1 瓶（仅服务端制作，`override_numtogive_fn`，[elixir_numtogive](../../../raw/current/scripts/recipes.lua#L129-L142)、[概率](../../../raw/current/scripts/tuning.lua#L9372-L9373)）。

幽魂花作为原料的其他消费配方（均在温蒂 Wendy 配方过滤内，[recipes](../../../raw/current/scripts/recipes.lua#L149-L166)）：`abigail_flower`（花 1＋`nightmarefuel` 1，builder_tag `ghostlyfriend`）、`ghostflowerhat`（花 6，`wendy_ghostflower_hat`）、`wendy_butterfly`／`wendy_moonbutterfly`（花 2／4＋蝶翅，`wendy_ghostflower_butterfly`，产物是活的蝴蝶）、`wendy_resurrectiongrave`（花 10＋`cutstone` 1＋生命上限惩罚 `EFFIGY_HEALTH_PENALTY`，`wendy_ghostflower_grave`）。花冠本体（perishable 可腐、rechargeable、脱帽清 `elixir_buff`）归温蒂花系批次，本页只定位（[hats.lua](../../../raw/current/scripts/prefabs/hats.lua#L5183-L5245)）。

## 使用与 buff 结算

施用动作只有 APPLYELIXIR 一个、两条入口：①对装备中的幽魂花冠（目标带 `elixir_drinker`）USEITEM——`Apply` 把目标换成花冠的 `inventoryitem.owner` 即佩戴者，超级药在 Apply 之前即被拒（`TOO_SUPER`）；②温蒂（`elixirbrewer`）背包右键药剂（target=nil）→ 在自己背包里 `FindItem(ghostlyelixirable)` 找阿比盖尔之花→重定向到 `ghostlybond.ghost`——普通与超级药都走这条「浇在花上喂阿比盖尔」主路径，无花报 `NO_ELIXIRABLE`（[stroverride](../../../raw/current/scripts/actions.lua#L6206-L6214)、[fn](../../../raw/current/scripts/actions.lua#L6217-L6237)、[USEITEM 候选](../../../raw/current/scripts/componentactions.lua#L1337-L1341)、[INVENTORY 候选](../../../raw/current/scripts/componentactions.lua#L2740-L2744)、[花重定向](../../../raw/current/scripts/prefabs/abigail_flower.lua#L212-L214)）。两条入口分别拒绝与重定向，**原版没有把超级药施到玩家身上的客户端入口**。玩家间转移药瓶走 GIVETOPLAYER、不触发施用（[GIVETOPLAYER](../../../raw/current/scripts/actions.lua#L2354-L2374)）；对阿比盖尔/玩家/花直接 GIVE 的候选原版不存在。`DoApplyElixir` 的键选择：普通药统一键 `elixir_buff`，shadow／lunar 用 `super_elixir_buff`；`AddDebuff` 的 `pre_buff_fn` 在注册前执行——已有 buff 的 prefab 与新瓶不同就先 `RemoveDebuff`（换药），相同则留待 `Extend`（[DoApplyElixir](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L348-L367)）。

- 首挂：`buff_OnAttached` 把 buff 实体父挂到目标，按目标是否 player 走 `ONAPPLY_PLAYER`／`ONAPPLY`；有 `TICK_RATE` 的两瓶（slowregen／fastregen）起周期 tick；全部起 15 秒一次的滴落 FX 任务（`GHOSTLYELIXIR_DRIP_FX_DELAY`＝`seg_time/2`）；监听目标 `death` 立即 `Stop`（[OnAttached](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L475-L503)）。
- 时长：`AddDebuff` 返回后立即调 `buff_skill_modifier_fn`，按目标分支取 `DURATION(_PLAYER)`，温蒂 `wendy_potion_duration` 技能把带 `skill_modifier_long_duration` 标记的药剂乘 (1+`POTION_DURATION_MOD`=1)，即 ×2，然后 Stop+Start `decay`（[乘数](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L556-L566)、[数值](../../../raw/current/scripts/tuning.lua#L7331)）。`decay` 到点 → `debuff:Stop`（[OnTimerDone](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L505-L509)）。
- 续时：同键再喂同 prefab → `debuffable:AddDebuff` 走 Extend → `buff_OnExtended` 先 `StopTimer("decay")` 再 `StartTimer` 满时长，取消并重启 tick 任务，非玩家目标重挂环绕 FX（[OnExtended](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L511-L532)）。**续时是重置为满时长，不是叠加**；timer 组件同名 `StartTimer` 只告警不重置（[timer L36-L40](../../../raw/current/scripts/components/timer.lua#L36-L40)），这里因为显式先 Stop 不受影响；读档恢复走 timer `OnLoad` 的 Stop+Start 剩余时长（[timer OnLoad](../../../raw/current/scripts/components/timer.lua#L135-L142)）。
- 换药：同键异 prefab → `pre_buff_fn` 先摘旧（旧 buff `OnDetached` 里 `Remove()`），再全新挂载，`ONAPPLY` 重新执行。普通键与超级键互不干扰，可并存。
- 门禁：目标死亡或带 `playerghost` 时 `EntityScript:AddDebuff` 返回 false——**玩家鬼魂不能被施药**：componentactions 对玩家鬼魂只有「reviver 类物品的 GIVETOPLAYER」候选，药剂无施用入口；即便绕过 UI 直达 `AddDebuff` 也返回 false、药水不消耗；`skip_test` 未被本族使用（[门禁](../../../raw/current/scripts/entityscript.lua#L2153)、[判定](../../../raw/current/scripts/componentutil.lua#L15-L19)、[playerghost 候选](../../../raw/current/scripts/componentactions.lua#L1412-L1416)）。
- detach：任务与 FX 清理、按目标分支跑 `ONDETACH(_PLAYER)`、移除自身（[OnDetached](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L534-L554)）。

### 药剂效果与数值

时长基准：`total_day_time`＝480 秒（1 天），`seg_time`＝30 秒（[基准](../../../raw/current/scripts/tuning.lua#L19-L20)）；阿比盖尔档 [L4852-L4873](../../../raw/current/scripts/tuning.lua#L4852-L4873)，玩家档 [L8649-L8671](../../../raw/current/scripts/tuning.lua#L8649-L8671)。玩家 shield／retaliation 的力场链分三段：**上药**时挂固定减伤 modifier（key `forcefield`）；**受击**须本次事件过 `ShouldProcOnAttackedOrBlocked`（非重定向、攻击者经持有链解析后非本人）且花冠 `rechargeable` 已满才触发——立即移除固定减伤、`Discharge(10)` 放空花冠（清充能并把回充时间设为 10 秒）并出力场 FX，retaliation 档此时才扫描反伤；**充能恢复**由花冠 `rechargechange` 回调在回满时调 `debuff:recharge()` 重新挂回减伤——冷却期受击不触发、不反伤（[受击链](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L3-L85)、[proc 门禁](../../../raw/current/scripts/componentutil.lua#L114-L122)、[充能回调](../../../raw/current/scripts/prefabs/hats.lua#L5207-L5216)）。

| 注册名（简中名） | 阿比盖尔效果与时长 | 玩家分支效果与时长 | 配方（原料；门禁） |
|---|---|---|---|
| `ghostlyelixir_slowregen`（亡者补药） | 2 血／秒，480 秒；带领者（温蒂）有 `wendy_sisturn_3` 且 sisturn 开花时减半为 1 血／秒 | 1 血／秒，20 秒（`ghostly_healing`） | `spidergland`×1＋`ghostflower`×1 |
| `ghostlyelixir_fastregen`（灵魂万灵药） | 20 血／秒，30 秒；同样按带领者技能＋开花态减半 | 5 血／秒，20 秒；无 `skill_modifier_long_duration`，时长技能不生效 | `reviver`×1＋`ghostflower`×3 |
| `ghostlyelixir_shield`（不屈药剂） | 480 秒；阿比盖尔受击时换 `abigailforcefieldbuffed` 力场 | 120 秒；上药挂固定减伤 50 点 modifier（additive，仅对带来源的攻击伤害生效：≤50 点全额抵消、100 点恰减一半、伤害越高相对减幅越低）＋受击力场链（见上段三段式：过 proc 门禁且花冠满充才触发，触发即移除减伤、放空花冠并出力场 FX，回满重挂） | `log`×1＋`ghostflower`×1 |
| `ghostlyelixir_attack`（夜影万金油） | 480 秒；`UpdateDamage` 使伤害按夜晚档结算 | 360 秒（0.75 天）；挂 `ghostvision_buff` 显形幽灵，detach 移除 | `stinger`×1＋`ghostflower`×3 |
| `ghostlyelixir_speed`（强健精油） | 移速 ×1.75，480 秒（locomotor 外部乘数） | 480 秒；tag `vigorbuff`（地面移速加成消费方在他页） | `honey`×1＋`ghostflower`×1 |
| `ghostlyelixir_retaliation`（蒸馏复仇） | 480 秒；换 `abigailforcefieldretaliation`＋受击生成 `abigail_retaliation` 反击 | 120 秒；同 shield 的固定 50 点减伤与受击力场链，触发时扫描 5 距离内合格目标（带 `_combat`，排除玩家／同伴／墙／鬼魂等）并分两路结算（[两分支](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L25-L81)）：**无 owner 的立即命中路径**（玩家佩戴即此路）要求目标可被攻击且非玩家追随者盟友，即时结算 20 点原始伤害（`GHOSTLYELIXIR_RETALIATION_DAMAGE`，[数值](../../../raw/current/scripts/tuning.lua#L4868)）并生成 `abigail_retaliation`；**有 owner 分支**经 owner `CanTarget`＋盟友判断后只生成延迟实体、不即时 `GetAttacked`；延迟实体 12 帧后先复验目标（仍有效、非 limbo、仍有 combat）才结算 20 点，被移除／进 limbo／失 combat 则跳过，实体 30 帧自删（[延迟门禁与时序](../../../raw/current/scripts/prefabs/abigail.lua#L993-L1031)）；冷却期不触发 | `livinglog`×1＋`ghostflower`×3 |
| `ghostlyelixir_revive`（恐怖经历） | 仅 2 秒；`ONAPPLY` 即把 `ghostlybond` 绑定升到 3 级（效果持久，buff 时长只是形式） | 0.3 秒；理智 +5、饥饿 +12.5（`CALORIES_SMALL`）、生命上限惩罚 −25%（`MAX_HEALING_NORMAL`＝−0.25，`DeltaPenalty` 加负数即减惩罚） | `forgetmelots`×1＋`ghostflower`×3；`wendy_potion_revive` |
| `ghostlyelixir_shadow`（诅咒之苦） | 超级药：480 秒（`SKILLS.WENDY.SHADOWELIXIR_DURATION`）；形态结算消费方在 abigail.lua（按 `super_elixir_buff` 的 prefab 判别） | 原版无玩家可达用法（花冠路 `TOO_SUPER` 拒绝、右键路重定向阿比盖尔）；tunings 无玩家字段，把 buff 强制挂到玩家（如控制台）时计时函数才按 Abigail 档 480 秒回退（可被时长技能 ×2） | `horrorfuel`×1＋`ghostflower`×3；`wendy_shadow_2` |
| `ghostlyelixir_lunar`（光之怒） | 超级药：120 秒；planardamage +10（目标带 `gestalt` tag 则 +100），detach 移除 bonus | 同上：原版无玩家可达用法，强制挂载时按 Abigail 档 120 秒回退（可被时长技能 ×2） | `purebrilliance`×1＋`ghostflower`×3；`wendy_lunar_2` |

阿比盖尔侧的力场与形态本体（abigail.lua 受击换装 [L185](../../../raw/current/scripts/prefabs/abigail.lua#L185)、反击 [L206-L216](../../../raw/current/scripts/prefabs/abigail.lua#L206-L216)、伤害档 [L284-L287](../../../raw/current/scripts/prefabs/abigail.lua#L284-L287)、月影 bonus [L675-L700](../../../raw/current/scripts/prefabs/abigail.lua#L675-L700)）归阿比盖尔批次；本表数值均已对到定义端与消费端。

## 常见陷阱与限制

- **误区：玩家鬼魂也能喝药（玩家分支＝鬼魂分支）**：`AddDebuff` 的死亡／幽灵门禁把 `playerghost` 一并拒绝（[L2153](../../../raw/current/scripts/entityscript.lua#L2153)），且 UI 层对玩家鬼魂根本没有药剂施用候选（GIVETOPLAYER 只收 reviver 类物品）。玩家分支的真正入口是**活人玩家**：戴上幽魂花冠后被喂、`Apply` 把目标换成花冠的 `inventoryitem.owner`（[花冠 onequip 挂 `elixir_drinker`](../../../raw/current/scripts/prefabs/hats.lua#L5186-L5190)、[转喂](../../../raw/current/scripts/components/ghostlyelixir.lua#L9-L14)）。
- **边界：同键换药不是「刷新」而是「重挂」**：异名药剂先 `RemoveDebuff` 再全新挂载，`ONAPPLY` 会重跑；但同 prefab 只走 Extend，`ONAPPLY` 不重跑（tick 类只有时长与任务被重置）。想让「换药保留旧效果」需换键。
- **边界：幽魂花的 FX 链不随进包清理**：`dofx` 自续任务只在触发时检查 `inlimbo`，`ondropped → toground` 每次都追加新链任务；把花反复拿起再放下，可能短暂并存多条 FX 链，表现灵光更密（纯表现，无玩法影响）（[dofx](../../../raw/current/scripts/prefabs/ghostflower.lua#L14-L21)、[toground](../../../raw/current/scripts/prefabs/ghostflower.lua#L34-L39)）。
- 幽魂花不可燃、不腐坏、不能吃：三个组件都没挂，`MakeInventoryFloatable` 只是水上漂浮表现；药剂可烧（`fuel` 15 秒）但不腐坏。别按「植物／药水」直觉补可燃／保质属性。
- elixir_container（温蒂配方 `wendy_potion_container`，可提携 9 格）按 tag 同时收 `ghostlyelixir` 与 `ghostflower` 两族（[itemtestfn](../../../raw/current/scripts/containers.lua#L2043-L2043)）；容器本体与 `elixircontaineruser` 门禁见 [[reference/prefabs/character-containers|战斗号子罐与野餐盒]]。

## 验证记录

- 2026-11-21，Steam build 26474873。定向核对小惊吓寻物入口，补遗失玩具主体导航。

- 源码审阅：2026-11-14，Steam buildid 26474873。两文件全文逐行核对（注册拼名、18 名成对、tunings 九档全读）；buff 链（DoApplyElixir→EntityScript:AddDebuff→debuffable→buff_OnAttached／OnExtended／OnDetached、timer decay、keepondespawn、persists=false）逐层核对；施用入口按 R2 复审修正后复核：APPLYELIXIR 两路候选（USEITEM 花冠、INVENTORY 背包右键→花重定向）、GIVETOPLAYER 仅转移、GIVE 无原版候选路径、playerghost 拒绝门禁；smallghost→玩具→幽魂花获得链与墓碑生成门禁核对；九条配方、产出掷运、花系消费配方与 `ELIXIRBREWING` 栏位核对；阿比盖尔侧只定位未展开（力场／伤害档／月影 bonus 锚点已核）；简中 `NAMES` 键 10 个逐条命中。未覆盖：阿比盖尔本体与花（后续批次）、ghostvision_buff 本体、sisturn 开花态的内部判定、佩戴中花冠作为施用目标的 UI 通路细节、FX 动画资源内容、读档后 buff 完整恢复路径（机制复用 [[reference/prefabs/halloween-potions]] 同版结论）。修订：2026-11-14 按 R2-01/02/03/09 更正施用入口两路表述、shadow/lunar 玩家回退时长、减伤 50 点口径并补 sources。修订：2026-11-15 按 B20 外检 R09–R12 更正 buff 拼名（`potion_prefab.."_buff"`）与 deps 非空字段口径、玩家力场链三段式（上药减伤／受击触发放空／充能回调重挂）与反伤门禁、超级药玩家档改标强制挂载回退、墓碑生成改概率累加单掷与 questing 幽灵不阻挡。修订：2026-11-15 二轮复验补 R10 残留：反伤分两路（无 owner 立即命中／有 owner 只生成延迟实体）、延迟结算前目标复验（有效、非 limbo、有 combat）并补原始伤害出处。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 小惊吓任务的玩具拾取、放弃与读档见 [[reference/prefabs/lost-toys#拾取放弃与重登|小惊吓的遗失玩具]]。

- [[reference/prefabs/halloween-potions]]：AddDebuff／debuffable 同键 Extend 与 pre_buff_fn 时序的机制参考。
- [[reference/prefabs/ghostflower_spirit1_fx]]、[[reference/prefabs/ghostlyelixir_slowregen_fx]]：本页全部表现 FX。
- [[reference/prefabs/glommer-flower]]：同为「跟随者产物」结构的获得链参照（格罗姆黏液）。
返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
