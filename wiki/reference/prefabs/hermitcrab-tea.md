---
title: "寄居蟹茶（hermitcrabtea 系列与节日欢愉茶）"
created: "2026-11-09"
updated: "2026-12-20"
type: prefab
summary: "九瓶寄居蟹茶各 10 口，喝空退瓶。常规八茶分三档，节日欢愉茶单列。七种状态按同键续期，涵盖恢复、负光环、惊吓与攻击附冷。"
aliases: ["hermitcrabtea_petals", "hermitcrabtea_petals_evil", "hermitcrabtea_foliage", "hermitcrabtea_succulent_picked", "hermitcrabtea_firenettles", "hermitcrabtea_tillweed", "hermitcrabtea_moon_tree_blossom", "hermitcrabtea_forgetmelots", "hermitcrabtea_petals_buff", "hermitcrabtea_petals_evil_buff", "hermitcrabtea_foliage_buff", "hermitcrabtea_wintersfeast", "hermitcrabtea_wintersfeast_buff", "节日欢愉茶", "hermitcrabtea_tillweed_buff", "hermitcrabtea_moon_tree_blossom_buff", "hermitcrabtea_forgetmelots_buff", "花瓣茶", "深色花瓣茶", "蕨叶茶", "多肉茶", "火荨麻茶", "犁地草茶", "月树花茶", "必忘我茶", "寄居蟹茶", "寄居蟹茶效果", "喝茶退瓶"]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermitcrabtea.lua", "prefabs/hermitcrabtea_defs.lua", "components/finiteuses.lua", "prefabs/hermitcrab_teashop.lua", "prefabs/warly.lua", "prefabs/wendy.lua", "mainfunctions.lua", "brains/catcoonbrain.lua", "actions.lua", "componentactions.lua", "components/builder.lua", "widgets/widgetutil.lua", "techtree.lua", "constants.lua", "components/edible.lua", "components/eater.lua", "components/debuff.lua", "components/debuffable.lua", "components/timer.lua", "components/sanity.lua", "components/temperature.lua", "util/sourcemodifierlist.lua", "scheduler.lua", "entityscript.lua", "componentutil.lua", "brains/braincommon.lua", "prefabs/gestalt.lua", "prefabs/hitsparks_fx.lua", "prefabs/player_common.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "components/perishable.lua", "stategraphs/SGwilson.lua", "prefabs/petals.lua", "components/hauntable.lua", "components/frostybreather.lua", "components/freezable.lua", "components/combat.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 寄居蟹茶（hermitcrabtea 系列与节日欢愉茶）

## 快速判断

- `27519578` 的 `MakeTea` 注册 9 瓶茶，注册名为 `hermitcrabtea_` 加定义中的 `name`。每瓶 10 口，普通食用扣 1 次 `finiteuses`，喝空返还 `messagebottleempty`。[工厂](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L54-L153)、[注册循环](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L246-L260)
- 优先使用：查每口的饥饿／生命／理智／温度看[每口结算](#每口结算)；查份数、喝空行为与空瓶去向看[份数与退瓶](#份数与退瓶)；查配方、柜台与材料看[获取链](#获取链)；查七种 `_buff` 的作用看[关联机制导航](#关联机制导航)。
- 重要副作用：喝空最后一口会在同一帧 `inst:Remove()` 并生成空瓶，落点按喂食者→持有者背包→持有者容器→物理掉落逐级判定；同一目标身上已有同名 buff 时再喝，不会新建 buff 实体，而是走 `Debuff:Extend` 重置计时；周期任务是否 `Cancel` 重建取决于茶种，见[常见陷阱](#常见陷阱与限制)。[退瓶](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L10-L35)、[扩展](../../../raw/current/scripts/components/debuffable.lua#L95-L108)
- 茶柜台开关与交付见 [[reference/prefabs/hermitcrab_teashop|珍珠的茶店]]。多肉茶和火荨麻茶只有饮用效果，旧的两个空状态已撤销。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermitcrabtea_petals` | `MakeTea(TEA_DEFS[1])`：`prefabname = "hermitcrabtea_"..data.name`，其余全走共用 `fn` | 理智 +`TUNING.SANITY_SMALL`（10）、生命默认 1；`buff = hermitcrabtea_petals_buff`。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L4-L8) |
| `hermitcrabtea_petals_evil` | 同上 | 理智 −`TUNING.SANITY_MED`（−15）、生命 1；buff `hermitcrabtea_petals_evil_buff`；`sanityvalue` 为负会被 `edible` 打上 `badfood`，非 PVP 下喂不了其他玩家（见陷阱）。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L10-L14) |
| `hermitcrabtea_foliage` | 同上 | 理智 +`TUNING.SANITY_TINY`（5）、生命 1；buff `hermitcrabtea_foliage_buff`。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L16-L20) |
| `hermitcrabtea_succulent_picked` | 同上 | 理智 5、生命 +`TUNING.HEALING_MEDSMALL`（8）、`temperaturedelta = -40` 持续 120 秒；`-- buff` 被注释，**不挂 buff**。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L22-L30) |
| `hermitcrabtea_firenettles` | 同上 | 理智 5、生命默认 1、`temperaturedelta = 40` 持续 120 秒；`-- buff` 被注释，**不挂 buff**。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L32-L39) |
| `hermitcrabtea_tillweed` | 同上 | 理智 5、生命 +`TUNING.HEALING_MED`（20）；buff `hermitcrabtea_tillweed_buff`。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L41-L46) |
| `hermitcrabtea_moon_tree_blossom` | 同上 | 理智 10、生命 1；buff `hermitcrabtea_moon_tree_blossom_buff`。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L48-L52) |
| `hermitcrabtea_forgetmelots` | 同上 | 理智 +`TUNING.SANITY_MEDLARGE`（20）、生命 1；buff `hermitcrabtea_forgetmelots_buff`。[定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L54-L58) |
| `hermitcrabtea_wintersfeast` | 节日欢愉茶，独立冬宴配方 | 理智与生命各 +20，腹温增量 −15，另挂同名 `_buff`。[茶定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L60-L67)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L346574-L346577) |

九种茶共用构造。bank／build 都是 `hermitcrab_tea`、初始播放 `idle4`，再 `OverrideSymbol("tea_bottle", build, "tea_bottle_"..name)` 换瓶贴图；标签 `cattoy`／`fooddrink`／`pre-preparedfood` 在 `SetPristine` **之前**加，`MakeInventoryFloatable(inst, nil, .3)` 让瓶子浮在水面；非主模拟到此返回，主模拟才挂 `inspectable` → `inventoryitem` → `finiteuses` → `edible` → `tradable` → `MakeHauntableLaunchAndPerish`。[构造](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L95-L150)

瓶身不挂 `perishable`、`stackable` 或 `burnable`。`MakeHauntableLaunchAndPerish(inst)` 只安装共享抛射回调，不扣新鲜度。新组件未设冷却时，成功取默认 5 秒。[瓶身](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L144-L147)、[工厂](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235)、[抛射](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[冷却](../../../raw/current/scripts/components/hauntable.lua#L99-L104)

`MakeTeaBuff` 遍历 `BUFF_DEFS` 另注册 7 个独立状态。茶依赖表先列空瓶，`data.buff` 为真时追加状态名。饮用回调用的是 `~= nil` 判断，扩展时不要用 `false` 表示无状态。[依赖](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L66-L72)、[饮用](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L85-L89)、[循环](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L254-L258)

### 每口结算

时间基准：`seg_time = 30` 秒、`total_day_time = 480` 秒，本页所有秒数都按 30 秒／段换算。[基准](../../../raw/current/scripts/tuning.lua#L19-L20)

| 茶 | 饥饿 | 生命 | 理智 | 温度 | 附带 buff 的结算 |
|---|---:|---:|---:|---|---|
| `petals` | 0 | 1 | +10 | — | 45 秒，每 1 秒 `sanity:DoDelta(1)`，≈+45 |
| `petals_evil` | 0 | 1 | −15 | — | 60 秒，每 1 秒 `DoDelta(-2)`，≈−120 |
| `foliage` | 0 | 1 | +5 | — | 180 秒。有 `sanity` 时加入一项 0.1 的负光环乘数，与角色倍率及其他来源相乘。 |
| `succulent_picked` | 0 | +8 | +5 | −40／120 秒 | 无 |
| `firenettles` | 0 | 1 | +5 | +40／120 秒 | 无 |
| `tillweed` | 0 | +20 | +5 | — | 15 秒，每 0.5 秒 `health:DoDelta(1)`，≈+30 |
| `moon_tree_blossom` | 0 | 1 | +10 | — | 180 秒，见下文暗影惊吓 |
| `forgetmelots` | 0 | 1 | +20 | — | 45 秒，每 1 秒 `DoDelta(2)`，≈+90 |
| `wintersfeast` | 0 | +20 | +20 | −15／60 秒 | 60 秒，补冷藏标签，命中时可给目标加寒冷 |

- 三维写入是 `edible.sanityvalue／healthvalue／hungervalue`，缺省值在工厂里定：`sanityvalue = data.sanityvalue or 0`、`healthvalue = data.healthvalue or TUNING.HEALING_TINY`（1）、`hungervalue = data.hungervalue or 0`，`foodtype = data.foodtype or FOODTYPE.GOODIES`。[赋值](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L74-L83)、[挂载](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L132-L142)
- 结算顺序：`Eater:Eat` 先按 `GetHealth／GetHunger／GetSanity` 乘 `stack_mult` 写入三维，随后才 `edible:OnEaten(eater)`，buff 在三维之后挂上；玩家 `eatwholestack` 默认 false，因此一口只乘 1。[三维](../../../raw/current/scripts/components/eater.lua#L204-L256)、[顺序](../../../raw/current/scripts/components/eater.lua#L275-L276)
- 温度走 `temperature:SetTemperatureInBelly(delta, duration)`：**覆盖**已有 `bellytemperaturedelta／bellytime` 并取消上一个到期任务，所以连喝两口是刷新时间窗而不是累加温差。[写入](../../../raw/current/scripts/components/edible.lua#L201-L208)、[覆盖](../../../raw/current/scripts/components/temperature.lua#L94-L101)
- 表内为基础配置。茶未安装 `perishable`，因此不会经它的周期任务对热饮调用 `AddChill`。已有 `chill` 和额外倍率仍按食用逻辑处理。[降温条件](../../../raw/current/scripts/components/perishable.lua#L198-L206)、[初值](../../../raw/current/scripts/components/edible.lua#L33-L38)、[换算](../../../raw/current/scripts/components/edible.lua#L238-L242)

### 份数与退瓶

- 定义：`TUNING.HERMITCRABTEA_USES = 10`；结算：`SetMaxUses` 与 `SetUses` 都取这个值，于是每瓶 10 口、`percentusedchange` 的百分比以 10 为分母。[定义](../../../raw/current/scripts/tuning.lua#L9143)、[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L126-L130)
- 一口：`HandleEdibleRemove` 在 `eatwholestack == false` 时调 `finiteuses:Use(1)`，即 `SetUses(current - 1)`，同时推 `percentusedchange` 并把动画切到 `idle1`–`idle4`（阈值 25%，`math.clamp(math.ceil(percent / 0.25), 1, 4)`）。[扣一口](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L37-L43)、[动画](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L49-L52)
- 喝空：`SetUses(0)` 在 `was_positive` 为真时加 `usesdepleted` 标签并调 `onfinished`；这就是 `OnFinishTea` 的唯一触发点。[触发](../../../raw/current/scripts/components/finiteuses.lua#L64-L79)
- 整叠吃时，`GetWholeStackEatMultiplier` 返回剩余口数，三维乘这份倍率，随后 `SetUses(0)` 退瓶。[退瓶](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L38-L42)、[倍率](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L45-L47)、[整叠食用](../../../raw/current/scripts/components/eater.lua#L204)
- 退瓶优先级（逐条）：① 先取 `inventoryitem:GetGrandOwner() or entity:GetParent()` 作为 `owner`，坐标取 `owner` 或瓶身；② 先 `inst:Remove()` 再生成 `messagebottleempty`；③ 若 `owner` 存在且其 `sg.statemem.feeder`（喂食者，由喂食状态写入）有效、背包 `isopen`、距离平方 < `TUNING.RETURN_ITEM_TO_FEEDER_RANGE`（4）的平方 → 塞给喂食者；④ 否则 `owner` 背包 `isopen` → 塞进持有者背包；⑤ 否则 `owner.components.container` → 塞进容器；⑥ 都不满足 → `inventoryitem:DoDropPhysics(x, y, z, true)`；⑦ `owner` 根本不存在 → 只 `SetPosition`。[退瓶主体](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L10-L35)、[4 格](../../../raw/current/scripts/tuning.lua#L9285)、[喂食者写入](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6426-L6435)

### 获取链

- 常规八种茶各有三档干叶配方，都需空瓶 1 个。常见档干叶用量依次为 8／6／4，稀有档为 6／4／2。配方用 `TECH.LOST`、`manufactured`、`nounlock` 和 `HERMITCRABSHOP`。[常规配方](../../../raw/current/scripts/recipes.lua#L1513-L1527)
- 常见档为 `petals`、`petals_evil`、`foliage` 和 `moon_tree_blossom`。稀有档为 `succulent_picked`、`firenettles`、`tillweed` 和 `forgetmelots`。[常见前三种](../../../raw/current/scripts/recipes.lua#L1519-L1521)、[月树花](../../../raw/current/scripts/recipes.lua#L1523)、[多肉](../../../raw/current/scripts/recipes.lua#L1522)、[稀有其余三种](../../../raw/current/scripts/recipes.lua#L1524-L1526)
- 装饰分 ≥75、≥50 和更低时分别学第三、第二和第一档，配方名带等级后缀，产物同名。冬季盛宴激活时另学 `hermitcrabtea_wintersfeast`，配方和产物均无后缀，用空瓶和节日欢愉 `wintersfeastfuel` 各 1 个。[柜台](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L75-L91)、[冬茶配方](../../../raw/current/scripts/recipes.lua#L1529)、[材料译名](../../../raw/current/scripts/languages/chinese_s.po#L355044-L355047)
- 干花瓣来自晾晒：例如花瓣的 `dryable:SetProduct("petals_dried")`，本页只用其名称，干燥机制与 8 件干叶归 [[reference/prefabs/dried-plants]]。[产出](../../../raw/current/scripts/prefabs/petals.lua#L127-L127)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`finiteuses` | `SetMaxUses／SetUses` 取 10，`SetOnFinished(OnFinishTea)`，监听 `percentusedchange` 切瓶身动画 | 仅主模拟；一口 `Use(1)`、整叠吃 `SetUses(0)` | [[reference/components/finiteuses]]；[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L126-L130) |
| 组件：`edible` | 写三维、温度、`foodtype`；`SetOnEatenFn(OnEaten)`、`SetHandleRemoveFn(HandleEdibleRemove)`、`SetOverrideStackMultiplierFn` | 仅主模拟；每口结算一次 | [[reference/components/edible]]；[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L132-L142) |
| 组件：`inventoryitem／inspectable／tradable` | 可拾取、可检视、可交易；`scrapbook_overridedata` 指向 `tea_bottle` 贴图 | 仅主模拟；没有 `stackable` 所以一瓶一格 | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L121-L124) |
| 组件：`hauntable` | `MakeHauntableLaunchAndPerish` 加组件并把瓶子抛出 | 主模拟；不触发腐败 | [[reference/components/hauntable]]；[helper](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235) |
| 标签：`cattoy／fooddrink／pre-preparedfood` | 在 `SetPristine` 前加，两端都有 | `cattoy`：进浣猫 `PLAY_TAGS`，被选为玩耍目标后按 `CATCOON_PICKUP_ITEM_CHANCE`＝0.67 走叼走分支（瓶子没有 `bait` 组件，所以直接 `GiveItem` 塞进浣猫背包）；`fooddrink`：`ACTIONS.EAT.strfn` 返回 "DRINK"，同一个吃动作只换文案；`pre-preparedfood`：沃利的进食白名单 | [标签](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L109-L111)、[浣猫目标](../../../raw/current/scripts/brains/catcoonbrain.lua#L24-L24)、[玩耍与叼走](../../../raw/current/scripts/actions.lua#L3883-L3906)、[DRINK](../../../raw/current/scripts/actions.lua#L787-L793)、[沃利](../../../raw/current/scripts/prefabs/warly.lua#L35-L38)、[偏好](../../../raw/current/scripts/components/eater.lua#L310-L318)、[0.67](../../../raw/current/scripts/tuning.lua#L2995)、[GiveItem](../../../raw/current/scripts/actions.lua#L3897-L3900) |
| buff：`hermitcrabtea_petals_buff` | 45 秒，每 1 秒 +1 理智。周期检查目标有理智、未死亡且无玩家鬼魂标签，否则停止。 | 主模拟，由 `petals` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L161-L172)、[周期检查](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L74-L80) |
| buff：`hermitcrabtea_petals_evil_buff` | 60 秒，每 1 秒 −2 理智，检查条件同花瓣茶。 | 主模拟，由 `petals_evil` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L175-L186)、[周期检查](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L84-L90) |
| buff：`hermitcrabtea_foliage_buff` | 180 秒。挂接、续期时目标有 `sanity` 才设置本来源的负光环倍率 0.1，脱离时也有该组件才移除此来源。 | 主模拟，由 `foliage` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L189-L209) |
| 状态 `hermitcrabtea_wintersfeast_buff` | 监听饮用者的 `onhitother`，按命中上下文给目标加寒冷，详见下文 | 主模拟挂接，同名续期重置计时 | [状态](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L253-L304)、[参数](../../../raw/current/scripts/tuning.lua#L9900-L9904) |
| 无状态的两款 | 多肉茶和火荨麻茶只配置基础食用量与温差 | 旧空状态已从定义表移除 | [当前两款](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L22-L39)、[当前状态表](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L158-L305) |
| buff：`hermitcrabtea_tillweed_buff` | 15 秒，每 0.5 秒向仍存活、有生命且未成鬼魂的食者请求治疗 1 点。 | 主模拟，由 `tillweed` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L212-L223)、[周期检查](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L94-L100) |
| buff：`hermitcrabtea_moon_tree_blossom_buff` | 180 秒，挂接时监听食者的 `attacked`。受击门禁通过且攻击者有效并带 `shadowsubmissive` 时，给食者生成闪光，为攻击者设置或刷新 30 秒惊慌任务。效果键另被盖瑟特的目标判定读取。 | 主模拟，由 `moon_tree_blossom` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L226-L236)、[受击与惊吓](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L114-L137)、[盖瑟特保护条件](../../../raw/current/scripts/componentutil.lua#L1996-L2000)、[读取](../../../raw/current/scripts/prefabs/gestalt.lua#L79-L81) |
| buff：`hermitcrabtea_forgetmelots_buff` | 45 秒，每 1 秒 +2 理智，检查条件同花瓣茶。 | 主模拟，由 `forgetmelots` 的 `buff` 字段挂上。 | [定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L239-L250)、[周期检查](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L104-L110) |
| 组件（buff 侧）：`debuff／timer` | `SetAttachedFn／SetDetachedFn／SetExtendedFn` 三回调；`timer:StartTimer("buffover", duration)`；`timerdone` → `debuff:Stop()` | 仅主模拟；`keepondespawn = true` | [[reference/components/debuff]]、[[reference/components/timer]]；[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L209-L239) |
| 消费者：`recipes.lua` | 常规 24 条，冬宴另 1 条，`product` 就是茶名 | `manufactured` 门禁：必须有 `current_prototyper`，且 `CanPrototypeRecipe(trees)` 或 `craftingstation:KnowsRecipe(配方名)` 二者之一；柜台 prototyper 的 `trees` 是空 `TechTree.Create()`（全 0），`TECH.LOST`＝`{MAGIC=10, SCIENCE=10, ANCIENT=10}` 满足不了，实际只能靠 `LearnItem` 学到当前等级的配方名 | [配方](../../../raw/current/scripts/recipes.lua#L1513-L1529)、[门禁](../../../raw/current/scripts/components/builder.lua#L670-L678)、[判定](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L24)、[零表](../../../raw/current/scripts/techtree.lua#L73-L79)、[LOST](../../../raw/current/scripts/constants.lua#L1324-L1324) |
| 消费者：`hermitcrab_teashop` | `TEA_RECIPES` 列 8 个茶名并塞进 `prefabs` 依赖；按装饰分学对应等级。冬茶单独列入依赖并按活动学配方 | 服务端、柜台有珍珠隐士时 | [列表](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L8-L29) |
| 消费者：`braincommon` | 影子生物的行为树读攻击者身上的 `_shadow_creature_panic_task` 决定是否 `PanicTriggerShadowCreature` | 三种 shadow creature brain | [节点](../../../raw/current/scripts/brains/braincommon.lua#L115-L122) |
| 关联 Prefab：`messagebottleempty` | 既是配方配料也是喝空后的返还物，写进 `prefabs` 依赖 | 主模拟，`OnFinishTea` 内生成 | [依赖](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L66-L72)、[生成](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L16-L16) |
| 关联 Prefab：`hitsparks_fx` | 月树花茶在食者符合条件地受击时生成。火花以食者位置为基准，按攻击者朝向偏移。蓝色闪光施加在食者身上。 | 主模拟 | [生成参数](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L114-L128)、[闪光目标](../../../raw/current/scripts/prefabs/hitsparks_fx.lua#L41-L65) |
| 资源：`anim/hermitcrab_tea.zip` | bank／build 均为 `hermitcrab_tea`，9 款瓶贴图靠 `tea_bottle_<name>` 符号覆盖 | 原版资源，不随页分发 | [声明](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L60-L64)、[覆盖](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L104-L107) |

### buff 实体的形态

- `MakeTeaBuff` 按 `"hermitcrabtea_" .. data.name .. "_buff"` 派生注册名。茶的 `OnEaten` 用 `data.buff` 同时作登记键与注册名，经过启用及死亡／鬼魂门禁，首次同键才生成并挂接到食者。这七个内部键在简中 `NAMES` 表中无独立条目。[名生成](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L165-L167)、[构造与注册](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L241-L257)、[饮用回调](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L85-L89)、[添加门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[生成](../../../raw/current/scripts/components/debuffable.lua#L95-L108)
- 状态实体不独立存档。`debuff_fn` 只 `AddTransform`（没有 `AddNetwork`）、`entity:Hide()`、`persists = false`、加 `CLASSIFIED` 标签；非主模拟分支直接 `DoTaskInTime(0, inst.Remove)` 后返回，客户端不会留下实体。[客户端分支](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L209-L226)
- 存档靠宿主：注册时 `debuffable` 把 `ent.persists = false`，由宿主 `debuffable:OnSave` 用 `GetSaveRecord` 序列化，`OnLoad` 再 `SpawnSaveRecord` 回来。[注册](../../../raw/current/scripts/components/debuffable.lua#L72-L93)、[存读](../../../raw/current/scripts/components/debuffable.lua#L126-L150)
- 食者死亡事件或计时器到期时调用 `debuff:Stop()`。玩家离场调用 `RemoveOnDespawn` 时跳过带 `keepondespawn` 的效果。周期型茶另有上表的每跳条件。[到期](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L159-L163)、[死亡监听与清理](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L180-L207)、[离场过滤](../../../raw/current/scripts/components/debuffable.lua#L39-L49)、[调用点](../../../raw/current/scripts/prefabs/player_common.lua#L1434)

## 典型接入

### 改一份茶的份数

- 前提与选择：服务端 `modmain.lua` 的 postinit。茶瓶在 `finiteuses` 里存份数，改组件实例即可，不必动 `TUNING.HERMITCRABTEA_USES`（后者会连带九瓶茶与所有引用它的模组）。
- 代码只改经过后置初始化的瓶子。`SetMaxUses` 只改分母，`SetUses` 写入当前值并发变化事件。新瓶是 3/3，原版满瓶默认不存 `uses`，重载仍是 3/3。旧档未满瓶可能在 `SetPersistData` 后按旧绝对值恢复成 9/3。本例不迁移这些存量，需另在加载后处理。[生成](../../../raw/current/scripts/mainfunctions.lua#L464-L466)、[存档回填](../../../raw/current/scripts/mainfunctions.lua#L503)、[保存和设值](../../../raw/current/scripts/components/finiteuses.lua#L48-L75)
- 原版依据：接线在 `MakeTea` 的 `SetMaxUses／SetUses`；`OnFinishTea` 由 `SetUses(0)` 的 `onfinished` 触发，改份数不影响退瓶。[接线](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L126-L130)、[完成回调](../../../raw/current/scripts/components/finiteuses.lua#L64-L79)

```lua
-- modmain.lua：把花瓣茶从 10 口改成 3 口（仅服务端）
AddPrefabPostInit("hermitcrabtea_petals", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local uses = inst.components.finiteuses
    if uses ~= nil then
        uses:SetMaxUses(3)
        uses:SetUses(3)
    end
end)
```

- 调整与验证：替换 `hermitcrabtea_petals` 为其余 8 个注册名可逐瓶改。九瓶的 `buff` 与三维不受影响。验证看喝空后是否仍退空瓶、以及 `idle` 帧是否随剩余份数变化（阈值 25%）。

## 常见陷阱与限制

- **两个已移除的名称。** `hermitcrabtea_succulent_picked_buff` 和 `hermitcrabtea_firenettles_buff` 曾注册空回调且无时长。不要在新版本显式生成它们。多肉与火荨麻茶本体一直未绑定这两个状态。[旧多肉](../../../raw/archive/build-27075228/scripts/prefabs/hermitcrabtea_defs.lua#L184-L197)、[旧火荨麻](../../../raw/archive/build-27075228/scripts/prefabs/hermitcrabtea_defs.lua#L200-L213)、[现行饮用条件](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L85-L89)
- **旧状态与读档。** 旧版缺时长时，显式构造可能在计时路径遇到空值算术。新版若遇模组保存的这类键，先核对替代对象。`debuffable:OnLoad` 仅在 `SpawnSaveRecord` 返回实体时登记。[旧构造](../../../raw/archive/build-27075228/scripts/prefabs/hermitcrabtea.lua#L206-L233)、[计时](../../../raw/current/scripts/components/timer.lua#L36-L47)、[调度](../../../raw/current/scripts/entityscript.lua#L1555-L1557)、[计算](../../../raw/current/scripts/scheduler.lua#L276-L296)、[恢复](../../../raw/current/scripts/components/debuffable.lua#L139-L149)
- **误区：喝第二口会让 buff 数值翻倍。** 同一目标已有同名效果时走 `Extend`，重启计时。花瓣、深色花瓣、犁地草、必忘我的续期函数重建周期任务。蕨叶在目标有 `sanity` 时重设同一来源倍率，月树花茶只续计时。冬茶另重发附着提示，不重复安装命中监听。[Extend](../../../raw/current/scripts/components/debuffable.lua#L104-L106)、[续期工厂](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L192-L199)、[蕨叶续期](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L198-L202)
- **蕨叶茶的负光环倍率。** `neg_aura_modifiers` 从 1 开始，连乘各来源，再乘角色的 `neg_aura_mult`。例如温蒂只有蕨叶茶这一项来源时，有效倍率是 0.75 × 0.1 = 0.075。倍率用于 `aura_val < 0` 的光环结算。[列表初始化](../../../raw/current/scripts/components/sanity.lua#L94-L95)、[默认乘法](../../../raw/current/scripts/util/sourcemodifierlist.lua#L8-L27)、[合成](../../../raw/current/scripts/util/sourcemodifierlist.lua#L47-L58)、[角色倍率](../../../raw/current/scripts/components/sanity.lua#L484-L486)、[光环分支](../../../raw/current/scripts/components/sanity.lua#L567-L571)、[温蒂](../../../raw/current/scripts/prefabs/wendy.lua#L374)、[0.75](../../../raw/current/scripts/tuning.lua#L2723)
- **月树花茶的受击与惊慌。** 重定向伤害、缺少攻击者或攻击者归属食者时，受击门禁拒绝触发。若有效的暗影攻击者提供 `_detach_from_boat_fn`，触发时会先让它离船，再安排 30 秒惊慌。食者的 180 秒状态脱离时只注销监听，已安排的惊慌任务由攻击者到时清除。[受击门禁](../../../raw/current/scripts/componentutil.lua#L114-L122)、[惊慌设置与清除](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L119-L137)、[脱离](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L229-L235)、[时长](../../../raw/current/scripts/tuning.lua#L9189-L9190)
- **冬茶命中条件。** 饮用者收到 `onhitother` 且 `data.from_doattack` 为真，自身没有生命组件或尚未死亡，才检查有效、非自身且有 `freezable` 的目标。对其请求 `AddColdness(0.5, 5)` 和碎冰表现。随后饮用者有体温组件才请求 `DoDelta(-0.75)`。抗性、重定向和状态标签仍可阻止冻结。普通 `GetAttacked` 转入时传 `nil`。[命中](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L141-L156)、[事件](../../../raw/current/scripts/components/combat.lua#L715-L725)、[入口](../../../raw/current/scripts/components/combat.lua#L570-L574)、[寒冷](../../../raw/current/scripts/components/freezable.lua#L137-L161)
- **冬茶解除。** 附着时记住已有 `fridge`，无则添加。附着和续期触发 `foodbuffattached`，解除时按记录处理标签、撤监听并发 `foodbuffdetached`，提示优先级 3。茶用 `forced_breath` 判断原有白气，原版组件实际读 `forcedbreath:value()`。解除时可能误关其他来源开启的强制白气。[附着至解除](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L256-L303)、[实际字段](../../../raw/current/scripts/components/frostybreather.lua#L117-L134)
- **边界：深色花瓣茶喂不给其他玩家。** `sanityvalue` 为负，`edible` 在赋值时就被 `oncheckbadfood` 打上 `badfood`；FEEDPLAYER 候选在非 PVP 下对带 `badfood`／`unsafefood` 的物品不出现，所以非 PVP 的普通活玩家收不到这瓶；`possessedbody` 目标另有旁路（在同一个 `edible` 候选里无条件下发 FEEDPLAYER，但仍要先过前面的食性标签匹配）。[badfood](../../../raw/current/scripts/components/edible.lua#L1-L7)、[赋值钩子](../../../raw/current/scripts/components/edible.lua#L50-L51)、[门禁](../../../raw/current/scripts/componentactions.lua#L1173-L1180)
- **未核验**：未运行游戏。空瓶返还的五个落点（喂食者、持有者背包、容器、物理掉落、无 owner 定坐标）、`idle1`–`idle4` 的实际观感、以及"客户端不建 buff 实体"都按源码推导；珍珠分档 75／50 的实际阈值表现也未实测。

## 验证记录

- 整页源码审阅基准为 Steam build 26474873。Steam build 26797476 的定向核验覆盖八项状态注册、六条饮用施加链、缺时长状态、各效果消费与清理，以及八种茶的配方材料分组。
- 八瓶简中名取 `STRINGS.NAMES.HERMITCRABTEA_<NAME>`，分别为花瓣茶、深色花瓣茶、蕨叶茶、多肉茶、火荨麻茶、犁地草茶、月树花茶、必忘我茶。[八个译名](../../../raw/current/scripts/languages/chinese_s.po#L346535-L346572)
- 茶柜解锁与制作门禁、退瓶及跨档行为的依据仍为 26474873。酿造动画、交付状态图、干燥机制、采集册和其余角色的饮用标签分支未覆盖。
- 游戏运行：未运行。

- 2026-12-20 按 Steam buildid 27519578 核对。现有九茶七状态。撤销两种空状态，保留对应茶，新增节日欢愉茶的单独配方、命中条件与白气解除风险。仅静态核对，未实机测试。

## 相关链接

- 份数与食用：[[reference/components/finiteuses]]、[[reference/components/edible]]、[[reference/components/inventoryitem]]
- buff 载体：[[reference/components/debuff]]、[[reference/components/debuffable]]、[[reference/components/timer]]
- 受影响的理智与温度：[[reference/components/sanity]]、[[reference/components/temperature]]
- 同批冬宴食物：[[reference/prefabs/wintersfeast-foods]]

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品索引]]。
