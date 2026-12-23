---
title: "格罗姆黏液、俗气像与以太余烬（glommerfuel、wereitem_*、willow_ember）"
created: 2026-11-14
updated: "2026-12-20"
type: prefab
summary: "三组互不相连的物品注册：格罗姆的黏液（食＋燃料＋三类施肥＋配方原料）、伍迪三形态俗气像（吃下强制变身、猪王不收）、薇洛以太余烬（燃烧受害者或薇洛本人死亡掉落、轻便只进口袋、点数施法并兼职打火机燃料）；三个文件共 5 个物品注册加 1 个隐藏 buff。"
aliases: ["glommerfuel", "wereitem_beaver", "wereitem_moose", "wereitem_goose", "willow_ember", "buff_firefrenzy", "格罗姆的黏液", "格里默黏液", "黏液", "俗气海狸像", "俗气鹿像", "俗气鹅像", "狼型随身物", "以太余烬", "薇洛余烬", "余烬", "狂热焚烧", "火力狂热"]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/glommerfuel.lua", "prefabs/glommer.lua", "prefabs/wereitems.lua", "prefabs/willow_ember.lua", "prefabs/willow_ember_common.lua", "prefabs/willow.lua", "prefabs/lighter.lua", "prefabs/skilltree_willow.lua", "prefabs/skilltree_woodie.lua", "prefabs/woodie.lua", "components/wereeater.lua", "prefabs/pigking.lua", "components/fertilizer.lua", "components/fuel.lua", "components/burnable.lua", "standardcomponents.lua", "mainfunctions.lua", "actions.lua", "components/grower.lua", "components/crop.lua", "components/pickable.lua", "prefabs/fertilizer_nutrient_defs.lua", "prefabs/butterfly.lua", "prefabs/birds.lua", "cooking.lua", "prefabs/walter.lua", "recipes.lua", "stategraphs/SGwilson.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 格罗姆黏液、俗气像与以太余烬（glommerfuel、wereitem_*、willow_ember）

本页覆盖三个文件的 5 个物品注册与 1 个隐藏 buff：`glommerfuel`（单注册）、`wereitem_beaver`／`wereitem_moose`／`wereitem_goose`（`MakeWereItem` 工厂三连）、`willow_ember`＋`buff_firefrenzy`（[willow_ember.lua 尾部双注册](../../../raw/current/scripts/prefabs/willow_ember.lua#L1083-L1084)）。三者没有共用的机制链，只因物品属性页合并；格罗姆本体与黏液周期在 [[reference/prefabs/glommer-flower]] 收口，本页只写物品侧。伍迪／薇洛本体、wereness 变身系统与技能树细节归角色批次。

## 快速判断

- 职责与适用：黏液是「什么都沾一点」的万用物（食物／燃料／肥料／配方原料）；俗气像是伍迪的「可制造变身按钮」——吃一口立刻强制变成对应形态；余烬是薇洛技能树的法力点数，按点消耗施放火焰法术，同时也是打火机的专用燃料。[黏液构造](../../../raw/current/scripts/prefabs/glommerfuel.lua#L22-L74)、[俗气像工厂](../../../raw/current/scripts/prefabs/wereitems.lua#L19-L79)、[余烬构造](../../../raw/current/scripts/prefabs/willow_ember.lua#L918-L1009)
- 优先使用：查施肥数值与去向 → [黏液：一物四用](#黏液一物四用)；查变身食 → [俗气像与强制变身](#俗气像与强制变身)；查施法消耗与获得 → [余烬：获得与生命周期](#余烬获得与生命周期)、[六法术与点数消耗](#六法术与点数消耗)。
- 重要副作用：黏液吃下扣 50 理智回 40 血；俗气像对非 `cursemaster` 吃者扣 20 血 15 理智，对伍迪（`cursemaster` 技能）零惩罚并强制变身；余烬在地面 1 天自动消失、无法点击拾取，只能靠薇洛打火机的「吸取」频道回收（该频道需 `willow_attuned_lighter` 技能）。[edible](../../../raw/current/scripts/prefabs/glommerfuel.lua#L69-L72)、[GetHealthFn](../../../raw/current/scripts/prefabs/wereitems.lua#L11-L17)、[toground](../../../raw/current/scripts/prefabs/willow_ember.lua#L72-L87)
- 修改边界：格罗姆与格罗姆花、伍迪与 wereness、薇洛技能树整体、Bernie、emberlight 火球本体不在本页；`glommercorpse` 归后续批次，`werebeaver_transform_fx` 等 FX 有各自页面可引。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `glommerfuel` | `fn()`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank/build `glommer_fuel`、`idle` → `MakeInventoryFloatable` → `MakeDeployableFertilizerPristine`（客户端部署标记）→ tag `fertilizerresearchable` → `SetPristine()` 分端；主模拟依次 `inspectable`／`inventoryitem`／`stackable`（默认上限 20）→ `fertilizerresearchable`（key＝注册名）→ `fuel`（`LARGE_FUEL`=180 秒，默认 `BURNABLE` 型）→ `MakeSmallBurnable`（燃时 7.5 秒）＋`MakeSmallPropagator` → `fertilizer`（值 300、soil_cycles 8、营养 {8,8,8}）→ `MakeDeployableFertilizer` → `MakeHauntableLaunch` → `edible`（+40 血／+9.375 饥饿／−50 理智）。[全文](../../../raw/current/scripts/prefabs/glommerfuel.lua#L22-L74) | 物品＋食物＋燃料＋肥料；无 `perishable`——**黏液不腐坏**；营养定义引用 `fertilizer_nutrient_defs` 的 `FERTILIZER_DEFS.glommerfuel`（[L17](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L17-L17)） |
| `wereitem_beaver`／`wereitem_moose`／`wereitem_goose` | `MakeWereItem(were_mode)` 闭包工厂，三次调用注册三名（[L82-L84](../../../raw/current/scripts/prefabs/wereitems.lua#L82-L84)）；构造：bank/build `wereitems`、`idle_<mode>` 动画、tag `monstermeat`／`wereitem`／`unsafefood`，goose 用不同浮高参数；主模拟 `edible`（`ismeat`、`FOODTYPE.MEAT`、饥饿 25、health/sanity 走 GetFn）→ `bait` → `tradable`（goldvalue 默认 0）→ `inspectable`／`inventoryitem`／`stackable`（`STACK_SIZE_LARGEITEM`=10）→ 小型可燃／蔓延 → `MakeHauntableLaunchAndPerish`，末尾记 `inst.were_mode`。[工厂](../../../raw/current/scripts/prefabs/wereitems.lua#L19-L79) | 物品＋肉类食物；血／理智惩罚按吃者分支：`cursemaster` 为 0，否则 −20／−15（[GetHealthFn／GetSanityFn](../../../raw/current/scripts/prefabs/wereitems.lua#L11-L17)）；`scrapbook_healthvalue` 固定记 −20 版本 |
| `willow_ember` | `fn()`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` 后 `RemovePhysicsColliders` → bank/build `willow_embers`、`idle_loop`、缩放 0.8 → tag `nosteal`／`NOCLICK`／`willow_ember` → `scrapbook_specialinfo`；**端分界前**就挂 `spellbook`（要求使用者带 `ember_master` tag、半径 100、开关盖换图标 `willow_ember_open`）与 `aoetargeting`、`clientpickupsoundsuppressor`、net_event `willow_ember._updatespells`；客户端 0 帧起监听技能刷新；主模拟：`fuel`（`fueltype = FUELTYPE.LIGHTER`、`HUGE_FUEL`=270 秒）→ `aoespell` → `inventoryitem`（`canbepickedup=false`、`canonlygoinpocket=true`、OnDroppedFn 拆堆）→ `locomotor` → `stackable`（40）→ `inspectable`，事件 `onputininventory → topocket`／`ondropped → toground`，构造末尾即 `toground`。[fn](../../../raw/current/scripts/prefabs/willow_ember.lua#L918-L1009) | 物品＋随身法器：spellbook／aoetargeting 挂在物品自身，法术清单随持有者技能动态换（[updatespells](../../../raw/current/scripts/prefabs/willow_ember.lua#L863-L873)）；`NOCLICK`＋不可拾起 → 地面上的余烬无法点击，只有打火机吸取能回收 |
| `buff_firefrenzy`（伴随 buff） | `bufffn()`：仅主模拟、`Hide()`、`persists=false`、`CLASSIFIED`；`debuff` 三回调＋`keepondespawn`，时长用 `DoTaskInTime(WILLOW_FIREFRENZY_DURATION)` 而非 timer。[bufffn](../../../raw/current/scripts/prefabs/willow_ember.lua#L1056-L1081) | 隐藏非网络实体；attach 给施法者挂 tag `firefrenzy`＋`willow_frenzy` 环绕 FX（[Buff_OnAttached](../../../raw/current/scripts/prefabs/willow_ember.lua#L1016-L1034)） |

## 关联机制导航

| 类型／对象 | 本页注册如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：edible | 黏液固定三维；俗气像 `SetGetHealthFn`／`SetGetSanityFn` 按吃者 tag 动态取值 | 黏液全角色可吃；俗气像的 `unsafefood` tag 阻止 FEEDPLAYER 喂人（[安全检查](../../../raw/current/scripts/actions.lua#L2400-L2411)） | [黏液 edible](../../../raw/current/scripts/prefabs/glommerfuel.lua#L69-L72)、[俗气像 edible](../../../raw/current/scripts/prefabs/wereitems.lua#L50-L55) |
| 组件：fertilizer／deployable | `MakeDeployableFertilizer`（DEPLOYMODE.CUSTOM、网格 placer `gridplacer_farmablesoil`、用后留包）把营养写进 `farming_manager` 养分格并消耗自身 | 落点必须是可耕土块（`fertilizer_candeploy`） | [Pristine](../../../raw/current/scripts/standardcomponents.lua#L1609-L1614)、[ondeploy](../../../raw/current/scripts/standardcomponents.lua#L1590-L1603) |
| 动作：FERTILIZE | 黏液可对四类目标施肥：`crop`（旧式作物，`fertilizervalue`×rate 进度）、`grower`（旧农场，`soil_cycles` 8 周期）、`pickable`（可采摘植物，用 `withered_cycles`，黏液未设＝默认 1）、自身 `fertilizable`（沃姆伍德）；分支另有 `quagmire_fertilizable`（猪王镇模式） | 施完 `OnApplied` 消耗一件（堆叠取 1） | [FERTILIZE.fn](../../../raw/current/scripts/actions.lua#L1813-L1842)、[crop](../../../raw/current/scripts/components/crop.lua#L96-L96)、[grower](../../../raw/current/scripts/components/grower.lua#L77-L77)、[pickable](../../../raw/current/scripts/components/pickable.lua#L259-L293) |
| 组件：fuel／fueled | 黏液＝普通 `BURNABLE` 燃料 180 秒；余烬＝`LIGHTER` 型 270 秒 | `LIGHTER` 型全 scripts 只有打火机一个消费端（rg `FUELTYPE.LIGHTER` 仅 lighter.lua／willow_ember.lua，2026-11-14）；燃料型由 tag `<type>_fuel` 暴露 | [默认型](../../../raw/current/scripts/components/fuel.lua#L13-L13)、[余烬 fuel](../../../raw/current/scripts/prefabs/willow_ember.lua#L975-L977)、[打火机](../../../raw/current/scripts/prefabs/lighter.lua#L383-L383) |
| 组件：wereeater（伍迪） | 吃到带 `wereitem` tag 的食物 → `ForceTransformToWere(food.were_mode)`；普通 `monstermeat` tag 食物计数到 2 也触发（无指定形态） | 仅伍迪挂载；已变身时忽略；计数 0.5 天忘一件，`wereeaterchanged` 事件驱动感知斧 | [EatMosterFood](../../../raw/current/scripts/components/wereeater.lua#L53-L82)、[挂载](../../../raw/current/scripts/prefabs/woodie.lua#L1824-L1825) |
| 组件：spellbook／aoespell／aoetargeting（余烬） | 物品自身就是法器：开书要求使用者 `ember_master`（`willow_embers` 技能激活时挂上，[技能](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L110-L119)）；选法术→AOE 瞄准→`aoespell` 结算 | 法术按持有者技能树动态增删，双端经 net_event 同步 | [spellbook 设置](../../../raw/current/scripts/prefabs/willow_ember.lua#L941-L948)、[选法术](../../../raw/current/scripts/prefabs/willow_ember.lua#L627-L851)、[同步](../../../raw/current/scripts/prefabs/willow_ember.lua#L863-L894) |
| API／数据：WILLOW_EMBER_* 与 SPELLCOSTS | 六法术单价 firethrow 1／fireburst 4／fireball 2／firefrenzy 2／lunarfire 5／shadowfire 5；施法只从背包槽与手持物扣点 | 冷却：lunar 13 秒、shadow 8 秒（`spellbookcooldowns`）；lunar 骑乘时禁用 | [SPELLCOSTS](../../../raw/current/scripts/prefabs/willow_ember.lua#L30-L37)、[冷却](../../../raw/current/scripts/tuning.lua#L8162-L8163)、[扣点](../../../raw/current/scripts/prefabs/willow_ember.lua#L144-L194) |
| 关联 Prefab：emberlight／willow_shadow_flame／flamethrower_fx 等 | fireball 生成 `emberlight`（已有页）、shadowfire 生成 5 处 `willow_shadow_flame`、lunarfire 挂 `flamethrower_fx` 喷焰、firethrow 落点 `willow_throw_flame` 并点燃／投燃料／清瘴气 | deps 与 SpawnPrefab 即真实生成 | [ThrowFire_SpawnFire](../../../raw/current/scripts/prefabs/willow_ember.lua#L199-L248)、[注册名](../../../raw/current/scripts/prefabs/willow_ember.lua#L13-L26) |
| 关联 Prefab：glommer | 黏液的获得宿主：periodicspawner 每 2～4 天 1 件；死亡掉落表含 2 件 | 周期与 goo 态在花页已收口 | [[reference/prefabs/glommer-flower]]；[掉落表](../../../raw/current/scripts/prefabs/glommer.lua#L19-L27) |
| 资源：glommer_fuel／wereitems／willow_embers 动画 | 各自独立 bank/build；余烬另用 `spell_icons_willow` 图标 | 客户端构造段设齐 | [余烬资源](../../../raw/current/scripts/prefabs/willow_ember.lua#L3-L11) |

### 名称核验

`glommerfuel`＝**格罗姆的黏液**、`wereitem_beaver`／`wereitem_moose`／`wereitem_goose`＝**俗气海狸像／俗气鹿像／俗气鹅像**、`willow_ember`＝**以太余烬**；五个 `NAMES` 键各命中一次（[GLOMMERFUEL](../../../raw/current/scripts/languages/chinese_s.po#L346070-L346072)、[WEREITEM 三连](../../../raw/current/scripts/languages/chinese_s.po#L354780-L354792)、[WILLOW_EMBER](../../../raw/current/scripts/languages/chinese_s.po#L354830-L354832)）。六法术实显名取自 `STRINGS.PYROMANCY`（拼写书 UI 直接消费，spell defs 的 label）：火焰投掷／燃烧术／火球术／狂热焚烧／月焰／暗焰（[PYROMANCY](../../../raw/current/scripts/languages/chinese_s.po#L357774-L357802)）。`buff_firefrenzy` 无 `NAMES` 键——隐藏非网络 buff，无实显名（检索范围：`languages/chinese_s.po` 全文 rg `BUFF_FIREFRENZY`，2026-11-14）。

## 黏液：一物四用

**获得**（物品侧汇总，周期细节见花页）：格罗姆活着时每 2～4 天掉 1 件、死亡掉落 2 件（[[reference/prefabs/glommer-flower]] 的黏液周期与掉落表行）；无其他生成点（负面断言：全 `scripts/` rg `glommerfuel`，命中仅 glommer.lua 生成／掉落、配方、 fertilizer 定义、walter 彩蛋与清单文件，无世界生成放置，2026-11-14 核验）。

四个消费方向，数值全部对到定义端与结算端：

1. **食物**：+40 血／+9.375 饥饿／−50 理智，任何角色可吃（无 `monstermeat` tag，不计入伍迪变身食物计数）；**沃尔特**吃下会触发清唱彩蛋（[进食回调](../../../raw/current/scripts/prefabs/walter.lua#L557-L561)）。
2. **燃料**：`LARGE_FUEL`＝180 秒普通燃料（火堆／营火族）；本身 `MakeSmallBurnable`（7.5 秒烧尽）＋蔓延。
3. **肥料**：三口径——①部署到耕土：营养 {8,8,8} 写入农田养分格；②FERTILIZE 旧农场 `grower`：+8 生长周期；③FERTILIZE 旧式作物 `crop`：进度 +300×rate。对可采摘植物（浆果丛等）走 `withered_cycles`（黏液未设，默认 1）。三个数值定义：[GLOMMERFUEL_FERTILIZE/SOILCYCLES](../../../raw/current/scripts/tuning.lua#L1660-L1661)、[NUTRIENTS](../../../raw/current/scripts/tuning.lua#L5891)；营养定义表 [L17](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L17-L17)（也在登记簿排序表内，[L54 起](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L54-L72)）。
4. **配方原料**：`slingshot_handle_sticky`（沃尔特技能）、`megaflare`（3 小型信号弹＋1 黏液）、`treegrowthsolution`（2 无花果＋1 黏液，`TECH.SCIENCE_TWO`）、`critter_glomling_builder`（黏液＋太妃糖，孤儿院小动物）（[配方](../../../raw/current/scripts/recipes.lua#L240-L240)、[L406](../../../raw/current/scripts/recipes.lua#L406-L406)、[L446](../../../raw/current/scripts/recipes.lua#L446-L446)、[L825](../../../raw/current/scripts/recipes.lua#L825-L825)）。

`fertilizerresearchable`（key＝`inst.prefab`）让黏液可对植物登记簿做肥料研究、登记营养配方（[研究动作](../../../raw/current/scripts/actions.lua#L5488-L5493)）。

## 俗气像与强制变身

**获得**：只有配方——伍迪常驻 tag `werehuman`（[common_postinit](../../../raw/current/scripts/prefabs/woodie.lua#L1745-L1748)）解锁三条 `TECH.NONE` 配方：goose＝3 怪兽肉＋3 种子、beaver＝3 怪兽肉＋2 木头、moose＝3 怪兽肉＋2 草（[配方](../../../raw/current/scripts/recipes.lua#L169-L171)）。**变身不会产出俗气像**：全 `scripts/` rg `wereitem` 无 woodie.lua 命中（2026-11-14），wereness 变身链与俗气像没有生成关系；变身系统的产出与消耗归伍迪批次。

**用途**：
- **吃下即变身**：伍迪 `wereeater` 对带 `wereitem` tag 的食物直接 `ForceTransformToWere(food.were_mode)`——海狸像变海狸、鹿像变鹿、鹅像变鹅，无需攒 2 件怪物食；`cursemaster` 技能（[woodie_curse_master](../../../raw/current/scripts/prefabs/skilltree_woodie.lua#L133-L138)）使吃像零血／理智惩罚，且变回人时饥饿保留 15%（`CURSE_MASTER_MIN_HUNGER`，[L1211](../../../raw/current/scripts/prefabs/woodie.lua#L1209-L1213)、[数值](../../../raw/current/scripts/tuning.lua#L7120)）。没有 wereness／wereeater 的角色吃它走普通食物结算：+25 饥饿、−20 血、−15 理智。
- **不能入锅**：烹饪锅只收 `cooking.IsCookingIngredient(item.prefab)` 通过的注册名（[闭集判定](../../../raw/current/scripts/cooking.lua#L186-L186)），`wereitem_*` 不在 `cooking.lua` 的 ingredients 表——放入即被拒。
- **猪王不收**：`tradable` 组件挂着但 `goldvalue` 默认 0，猪王 AcceptTest 要求 goldvalue＞0 或活动物品（[AcceptTest](../../../raw/current/scripts/prefabs/pigking.lua#L604-L605)）。
- **其他**：`bait` 可下陷阱当诱饵；`monstermeat` tag 让它计入伍迪的怪物食计数并触发食客吐槽；可燃（小型）、被闹鬼时按 LaunchAndPerish 弹飞或消亡。

## 余烬：获得与生命周期

**获得（死亡掉落一路）**：薇洛激活 `willow_embers` 技能后（该技能同时给 `ember_master`），在 `OnRespawnedFromGhost` 里对世界的 `entity_droploot`／`entity_death` 建监听（[监听挂载](../../../raw/current/scripts/prefabs/willow.lua#L103-L113)、[生命周期接线](../../../raw/current/scripts/prefabs/willow.lua#L182-L185)、[存活时生效](../../../raw/current/scripts/prefabs/willow.lua#L116-L120)）。事件入链的共用前置是技能点亮、受害者有效且无 5 秒冷却标记，之后按受害者分两支：**薇洛本人**（`victim == inst`）直接出余烬——燃烧、类别与 40 距离检查全部绕过，未着火也掉；**其他受害者**须薇洛存活、在 40 距离（`WILLOW_EMBERDROP_RANGE`）内、未带 `noember`、正在燃烧且真正死亡（`HasEmbers`＝burnable＋IsBurning＋非 `noember`＋animal／character／largecreature／monster／smallcreature 之一）——`OnEntityDeath` 虽让无 lootdropper 或爆炸的受害者试走结算，但回调调 `IsValidVictim(victim)` 未传 `explosive`，爆炸本身不能替代死亡与燃烧判定，未着火的其他受害者不掉（[受害者筛选](../../../raw/current/scripts/prefabs/willow.lua#L68-L92)、[爆炸路由](../../../raw/current/scripts/prefabs/willow.lua#L94-L101)、[HasEmbers](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L3-L11)）。数量 epic 7～8 个、大型生物 3 个、其余 1 个；每具尸体 5 秒冷却防多个薇洛重复刷（[数量](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L13-L19)、[落点](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L31-L58)）。蝴蝶与鸟类带 `noember`（[butterfly](../../../raw/current/scripts/prefabs/butterfly.lua#L95-L95)、[birds](../../../raw/current/scripts/prefabs/birds.lua#L274-L274)）。全库 `SpawnPrefab("willow_ember")` 仅 willow_ember_common.lua 两处（`SpawnEmberAt` 与未被原版调用的 `GiveEmbers`），死亡掉落即唯一来源（2026-11-15 检索）。

**生命周期**：
- 在地面：`persists = false`（不入存档）、`NOCLICK` 不可点击，`WILLOW_EMBER_DURATION`＝480 秒（1 天）后播 `idle_pst` 自毁（[toground／KillEmber](../../../raw/current/scripts/prefabs/willow_ember.lua#L72-L87)、[数值](../../../raw/current/scripts/tuning.lua#L8150)）。
- 回收：只有薇洛打火机的「吸取」频道，且需要 `willow_attuned_lighter` 技能——channelcastable 组件只在技能激活时挂载、失活即移除（[技能门禁](../../../raw/current/scripts/prefabs/lighter.lua#L113-L125)）；频道每 0.3 秒扫 2.5 距离内的火／闷烧／`willow_ember` tag 实体，对余烬挂 `snuffed` 后塞进薇洛背包并重播 `idle_pre`（[UpdateSnuff](../../../raw/current/scripts/prefabs/lighter.lua#L23-L63)、[频道接线](../../../raw/current/scripts/prefabs/lighter.lua#L120-L120)；技能本体归薇洛技能树批次）。
- 进包：`topocket` 取消自毁计时并恢复 `persists`；`canonlygoinpocket=true`——**不能放进任何容器**；落地时拆堆：按「半径 4 内已有余烬实体数（含堆自身）凑满 10」拆出单件，拆不完的部分保持整堆躺在地上（[OnDropped](../../../raw/current/scripts/prefabs/willow_ember.lua#L91-L104)、[topocket](../../../raw/current/scripts/prefabs/willow_ember.lua#L901-L913)）。
- 副业：`FUELTYPE.LIGHTER` 型燃料 270 秒，只有薇洛打火机声明吃 `LIGHTER` 型（[fuel](../../../raw/current/scripts/prefabs/willow_ember.lua#L975-L977)、[打火机 fueltype](../../../raw/current/scripts/prefabs/lighter.lua#L383-L383)）。

施法动画走 `castspellmind`／`repeatcastspellmind` 状态（按 `canrepeatcast` 与 `willow_ember` tag 分流，[SGwilson](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1324-L1328)）。

## 六法术与点数消耗

法术清单由持有者技能树决定（[SKILLTREE_SPELL_DEFS](../../../raw/current/scripts/prefabs/willow_ember.lua#L627-L851)、[顺序](../../../raw/current/scripts/prefabs/willow_ember.lua#L853-L861)）：基础包为空，`willow_embers`→火焰投掷、`willow_fire_burst`→燃烧术、`willow_fire_ball`→火球术、`willow_fire_frenzy`→狂热焚烧、`willow_allegiance_lunar_fire`／`willow_allegiance_shadow_fire`→月焰／暗焰。每个法术先 `CheckStackSize` 验持有点数，施放成功才 `ConsumeEmbers`（只扫背包槽与手持，含跨堆换堆细节）；点数不足返回 `NOT_ENOUGH_EMBERS`（[结账](../../../raw/current/scripts/prefabs/willow_ember.lua#L400-L465)）。

| 法术（技能） | 单价 | 效果 | 附加门禁 |
|---|---|---|---|
| 火焰投掷 `willow_embers` | 1 | 落点生成 `willow_throw_flame`：点燃可燃物／解冻／给收 BURNABLE 燃料的设施投 1 块木板、清瘴气；可连发 | — |
| 燃烧术 `willow_fire_burst` | 4 | 对 `GetBurstTargets`（[目标过滤](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L70-L113)）：10 距离内带 `miasma`／`monster`／`smallcreature`／`largecreature`／`animal`／`bigbernie`／`character` 之一且非 INLIMBO／flight／player／ghost／invisible／noattack／notarget；无 combat 的仅瘴气保留，有 combat 的须带 `canlight`／`nolight`／`fire` 状态标签之一（burnable 组件三态，[标签](../../../raw/current/scripts/components/burnable.lua#L7-L10)），盟友与同伴剔除、唯 `canlight` 的友方大伯尼特许保留；按距离延迟 0～0.5 秒分别清瘴气／点燃／发 `onlighterlight`（[回调](../../../raw/current/scripts/prefabs/willow_ember.lua#L276-L310)） | 无合格目标返回 `NO_TARGETS` 不扣点；只有瘴气也可施放并扣 4 点（[结账](../../../raw/current/scripts/prefabs/willow_ember.lua#L400-L408)） |
| 火球术 `willow_fire_ball` | 2 | 落点生成固定光源 `emberlight` | — |
| 狂热焚烧 `willow_fire_frenzy` | 2 | 给自己挂 `buff_firefrenzy`：60 秒内对燃烧目标伤害 ×1.25（`customdamagemultfn`，[willow.lua](../../../raw/current/scripts/prefabs/willow.lua#L152-L154)、[接线](../../../raw/current/scripts/prefabs/willow.lua#L180-L180)）；重复施放重置时长（[Buff_OnExtended](../../../raw/current/scripts/prefabs/willow_ember.lua#L1049-L1054)） | — |
| 月焰 `willow_allegiance_lunar_fire` | 5 | 持续 5 秒引导喷焰（`flamethrower_fx`），可提前停；冷却 13 秒 | 骑乘禁用（`CANT_SPELL_MOUNTED`）；`spellbookcooldowns` |
| 暗焰 `willow_allegiance_shadow_fire` | 5 | 以自身为圆心、半径 2 处均分 5 个方位撒 `willow_shadow_flame`（各带 0～0.2 秒随机延迟）；冷却 8 秒 | `spellbookcooldowns` |

数值定义：[SPELLCOSTS 与基准](../../../raw/current/scripts/tuning.lua#L8131-L8163)（单价 L8131-L8136、狂热时长 L8141、乘数 L8142、喷焰 L8144-L8146、掉落距离 L8148、地面寿命 L8150、爆发半径 L8154）。

## 常见陷阱与限制

- **边界：三个组件挂了不等于有消费者**：俗气像的 `tradable`（goldvalue 0，猪王拒收）、黏液的 `edible`（无 AI／系统食客，只有沃尔特吃后唱歌的彩蛋接线）都是「挂了但价值为零／低」的实例；给新物品配 `tradable` 时要显式设 `goldvalue`。
- **边界：余烬不是普通掉落物**：`NOCLICK`＋`canbepickedup=false`＋只进口袋＋地面 1 天自毁——想给其他角色「捡余烬」没有直接通路，回收入口只有薇洛打火机吸取；做捡拾类 mod 要先改这三处。
- **边界：`buff_firefrenzy` 不用 timer 组件**：时长由 `DoTaskInTime` 驱动，与药剂族 timer 协议不同；`keepondespawn` 语义同 debuff 族。
- willow_ember.lua 构造尾部给 `inst.OnEntitySleep`／`OnEntityWake` 赋的是 mainfunctions.lua 的同名全局（按 guid 查 `Ents`），以 inst 调用时查不到条目、实际为空操作（[赋值](../../../raw/current/scripts/prefabs/willow_ember.lua#L1001-L1002)、[休眠入口](../../../raw/current/scripts/mainfunctions.lua#L696-L698)、[唤醒入口](../../../raw/current/scripts/mainfunctions.lua#L725-L727)）——改余烬休眠行为不要指望这两行。
- **误区：伍迪变身掉俗气像**：获得端只有配方；wereness 变身不产出该注册名（见 [俗气像与强制变身](#俗气像与强制变身) 负面断言）。

## 验证记录

- 源码审阅：2026-11-14，Steam buildid 26474873。三文件全文核对（glommerfuel 77 行、wereitems 85 行、willow_ember 1085 行逐段；willow_ember_common 全文）；黏液四方向数值对到定义端（tuning）与结算端（actions/grower/crop/pickable/standardcomponents）；俗气像 GetFn 分支、wereeater 强制变身链、猪王 AcceptTest、烹饪锅闭集排除核对；余烬获得门禁（技能／tag／范围／数量／5 秒冷却）、生命周期（toground/topocket/拆堆/吸取）、六法术扣点与冷却、frenzy 伤害乘数核对；负面断言各记录检索范围；简中 `NAMES` 键 5 个＋`PYROMANCY` 六法术名命中（`buff_firefrenzy` 无 NAMES 键，隐藏实体无显示名）。未覆盖：薇洛／伍迪技能树整体与角色本体、wereness 变身系统、emberlight／willow_shadow_flame 等 FX 本体、打火机完整机制、游戏运行验证。修订：2026-11-14 按 R2-04/05/06/07/08/09 补吸取技能门禁、改六法术实显名、统一「格罗姆」译名、改 glommercorpse 归属、换监听锚点并补 sources。修订：2026-11-15 按 B20 外检 R13/R14 更正：获得改两分支口径（薇洛本人免燃烧-类别-距离检查，他者须死亡＋燃烧＋tag＋40 距离，爆炸不替代判定）并同步摘要与验证记录；燃烧术目标补瘴气与可点燃友方大伯尼、只有瘴气可施放扣点，补 sources components/burnable.lua。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/glommer-flower]]：黏液的获得宿主（周期与掉落）。
- [[reference/prefabs/emberlight]]：火球法术的产物本体。
- [[reference/prefabs/werebeaver_transform_fx]]、[[reference/prefabs/weremoose_smash_fx]]、[[reference/prefabs/weregoose_splash]]：狼型形态 FX（与俗气像无注册依赖，仅主题相关）。
- [[reference/prefabs/halloween-potions]]：同属「点数／消耗型随身物」的对比参照（debuff 协议页）。
返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
