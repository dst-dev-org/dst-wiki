---
title: "万圣节糖果（halloweencandy_1～14）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "十四颗万圣节糖果共用 MakeCandy 工厂与一张 candyinfo 表：可食物品只有基础三维收益（实际结算再过公共 eater 规则）、无附加回调也永不腐坏；产出依赖 Hallowed Nights 活动的各来源门禁——猪王／鱼人王掷糖（受礼进入掷糖结算才撒糖）、活动怪物、落叶堆（活动期生成，已存堆扫除不再查活动）与世界生成 boon。"
aliases: ["halloweencandy_1", "halloweencandy_2", "halloweencandy_3", "halloweencandy_4", "halloweencandy_5", "halloweencandy_6", "halloweencandy_7", "halloweencandy_8", "halloweencandy_9", "halloweencandy_10", "halloweencandy_11", "halloweencandy_12", "halloweencandy_13", "halloweencandy_14", "糖果苹果", "糖果玉米", "不太甜的玉米", "粘液蜘蛛", "浣猫糖果", "葡萄干", "鬼魂棒棒糖", "果冻虫", "触手棒棒糖", "巧克力猪", "糖果虱", "无敌硬糖", "熔岩椒", "万圣节糖果", "万圣节 candy"]
tags: [prefab, item, food, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/halloweencandy.lua", "constants.lua", "strings.lua", "languages/chinese_s.po", "tuning.lua", "components/edible.lua", "components/eater.lua", "components/bait.lua", "components/selfstacker.lua", "components/trap.lua", "components/lootdropper.lua", "components/birdspawner.lua", "components/leafpilemanager.lua", "prefabs/birds.lua", "prefabs/rabbit.lua", "brains/rabbitbrain.lua", "brains/molebrain.lua", "brains/catcoonbrain.lua", "prefabs/pigking.lua", "prefabs/mermking.lua", "prefabs/pigman.lua", "prefabs/bunnyman.lua", "prefabs/merm.lua", "prefabs/mermhouse.lua", "prefabs/leafpile.lua", "prefabs/trinkets.lua", "containers.lua", "map/boons.lua", "componentutil.lua", "prefabs/warly.lua", "prefabs/wormwood.lua", "screens/redux/scrapbookdata.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 万圣节糖果（halloweencandy_1～14）

## 快速判断

- 职责与适用：`prefabs/halloweencandy.lua` 用一个 `MakeCandy` 工厂循环注册 14 颗万圣节糖果（Hallowed Nights）。它们是可拾取、可食用、可堆叠（40）的普通物品：进食只结算 edible 基础三维（实际收益再过 eater 吸收／记忆，见[注册与构造](#注册与构造)表注），无附加回调、无鲜度；多余的作用是当陷阱诱饵、给浣猫／小浣猫当玩具、塞进糖果袋收纳。[工厂](../../../raw/current/scripts/prefabs/halloweencandy.lua#L26-L78)、[注册循环](../../../raw/current/scripts/prefabs/halloweencandy.lua#L81-L83)
- 优先使用：想要"活动期限定小零食＋随机掉落池"的组合 → 直接借用本页"注册与构造"的工厂与 candyinfo 表；要改产出 → 本页[获取途径](#获取途径hallowednights-门禁)；糖果袋容器机制另见 [[reference/prefabs/candybag]]。
- 重要副作用：14 颗都带 `bait` 组件，可进陷阱诱饵槽；捕中时诱饵被消耗（[DoSpring](../../../raw/current/scripts/components/trap.lua#L313-L334)）。地面糖果作诱饵只能吸引吃它食型的生物（鸟类只吃 SEEDS，见[进食与消费链](#进食与消费链)）。
- 修改边界：本页只覆盖 14 颗糖果本体与其产出链；糖果袋容器、万圣节饰品（halloween_ornament）、南瓜炸弹（pumpkin_bomb）与怪物变体的完整行为不在本页展开；未审校多人同步细节。

## 注册与构造

注册名按 `for k = 1, NUM_HALLOWEENCANDY do … MakeCandy(k)` 生成（[循环](../../../raw/current/scripts/prefabs/halloweencandy.lua#L81-L83)），数量常量 `NUM_HALLOWEENCANDY = 14`（[constants.lua](../../../raw/current/scripts/constants.lua#L1233)）。14 颗共用同一 `fn`：公共端 Transform／AnimState／SoundEmitter／Network、`MakeInventoryPhysics`、bank／build `halloweencandy`、按编号播动画 `1`～`14`、加 `cattoy`／`halloweencandy`／`pre-preparedfood` 标签、按 candyinfo 配漂浮参数 → `SetPristine`（客户端到此返回）→ 主模拟挂 edible（三维逐颗赋值）→ stackable（`STACK_SIZE_SMALLITEM = 40`，[tuning.lua](../../../raw/current/scripts/tuning.lua#L83)）→ tradable／inspectable／inventoryitem → `selfstacker` → `bait` → `MakeHauntableLaunch`（[工厂](../../../raw/current/scripts/prefabs/halloweencandy.lua#L26-L78)）。`assert(#candyinfo == NUM_HALLOWEENCANDY)` 保证表长（[L24](../../../raw/current/scripts/prefabs/halloweencandy.lua#L24)）。

效果差异全部来自文件顶部的 candyinfo 表（[L6-L22](../../../raw/current/scripts/prefabs/halloweencandy.lua#L6-L22)）；三维（生命／饥饿／理智）在工厂里逐颗显式赋值，覆盖 edible 的默认值 `healthvalue=10／hungervalue=10／sanityvalue=0`（[edible.lua](../../../raw/current/scripts/components/edible.lua#L21-L23)），14 颗都不留默认 10 点生命。下表"官方名"取 `STRINGS.NAMES.HALLOWEENCANDY_N`（[strings.lua](../../../raw/current/scripts/strings.lua#L2645-L2658)）；candyinfo 行尾注释里的英文名（如 12 号 "ONI"）是开发占位名，不是实显名。简中名逐条核自 `chinese_s.po` 的 `STRINGS.NAMES.HALLOWEENCANDY_N`（[L346255-L346322](../../../raw/current/scripts/languages/chinese_s.po#L346255-L346322)）。

| 注册名 | 简中名 | 食型 | 基础值 生命／饥饿／理智 | 世界生成布景与其他获取线索 |
|---|---|---|---|---|
| `halloweencandy_1` | 糖果苹果 | GOODIES | 1／1／1 | WoodBoon item_area |
| `halloweencandy_2` | 糖果玉米 | GOODIES | 1／0／2 | WoodBoon item_area |
| `halloweencandy_3` | 不太甜的玉米 | VEGGIE | 1／2／0 | GrassBoon item_area |
| `halloweencandy_4` | 粘液蜘蛛 | GOODIES | 2／0／1 | GrassBoon item_area |
| `halloweencandy_5` | 浣猫糖果 | GOODIES | 1／0／2 | GrassBoon item_area |
| `halloweencandy_6` | "葡萄干" | VEGGIE | 2／1／0 | GrassBoon item_area |
| `halloweencandy_7` | 葡萄干 | VEGGIE | 2／0／1 | TwigsBoon resource_area |
| `halloweencandy_8` | 鬼魂棒棒糖 | GOODIES | 1／0／2 | GrassBoon resource_area（随机池） |
| `halloweencandy_9` | 果冻虫 | GOODIES | 1／2／0 | 仅随机池（见下节） |
| `halloweencandy_10` | 触手棒棒糖 | GOODIES | 2／0／1 | 仅随机池 |
| `halloweencandy_11` | 巧克力猪 | GOODIES | 1／1／1 | 仅随机池；鱼人王掷糖池排除它 |
| `halloweencandy_12` | 糖果虱 | GOODIES | 1／2／0 | 仅随机池 |
| `halloweencandy_13` | 无敌硬糖 | GOODIES | 1／0／2 | 仅随机池 |
| `halloweencandy_14` | 熔岩椒 | VEGGIE | 0／1／2 | 仅随机池 |

表中三维是 candyinfo／edible 的**基础值**，不等于所有角色的实际收益：eater 结算时先乘食物记忆与吸收系数、再可过角色 `custom_stats_mod_fn`（[eater.lua](../../../raw/current/scripts/components/eater.lua#L203-L256)；公共 eater 规则见 [[reference/components/eater]]）。例：沃姆木生命吸收为 0，吃糖补不了生命（[wormwood.lua](../../../raw/current/scripts/prefabs/wormwood.lua#L798-L800)）；沃利因糖果带 `pre-preparedfood` 偏好标签而可吃，但受同食物重复记忆影响（[warly.lua](../../../raw/current/scripts/prefabs/warly.lua#L35-L42)）。

注册名与编号动画一一对应（`PlayAnimation(tostring(num))`，[L39](../../../raw/current/scripts/prefabs/halloweencandy.lua#L39)），无皮肤注册、无运行时形态切换；14 颗都无 `perishable` 组件，永远不会腐坏。

## 进食与消费链

- 进食：edible 食型与三维来自 candyinfo，未接 `SetOnEatenFn`，没有任何活动 buff、惩罚或附加效果。玩家默认食性是 `FOODGROUP.OMNI`（含 GOODIES、VEGGIE；[eater 默认食性](../../../raw/current/scripts/components/eater.lua#L20-L22)、[OMNI 组成](../../../raw/current/scripts/constants.lua#L2048-L2061)），14 颗都能直接吃；`pre-preparedfood` 标签只被沃利的偏好食表读取（[warly.lua](../../../raw/current/scripts/prefabs/warly.lua#L37)）。表中三维是基础值，玩家实际收益再过 eater 的吸收／记忆结算（口径见[注册与构造](#注册与构造)表注）。
- 堆叠与掉落：一格 40 颗。主模拟唤醒时先清配对，若糖果未作陷阱诱饵、未燃烧、未满堆、未被持有且速度平方小于 1，就随机延迟至多 0.1 秒尝试并堆。还要找到可堆叠对象才能合并。[条件](../../../raw/current/scripts/components/selfstacker.lua#L18-L26)、[配对与唤醒](../../../raw/current/scripts/components/selfstacker.lua#L36-L76)。作祟只发射本体（`MakeHauntableLaunch`）。
- 陷阱与诱饵：`bait` 组件只负责登记诱饵归属与被吃／被偷事件（[bait.lua](../../../raw/current/scripts/components/bait.lua#L21-L29)），放进陷阱后捕中目标时被移除（[trap DoSpring](../../../raw/current/scripts/components/trap.lua#L313-L334)）。吸引端各自再查食性：
  - 鸟类食性只有 SEEDS（[birds.lua](../../../raw/current/scripts/prefabs/birds.lua#L332-L333)），`CanEat` 永不通过 → 地面糖果不会吸引鸟（[birdspawner](../../../raw/current/scripts/components/birdspawner.lua#L542-L548) 的诱饵分支）；
  - 兔子食性 VEGGIE（[rabbit.lua](../../../raw/current/scripts/prefabs/rabbit.lua#L384)），其 AI 会捡食地面上能吃的诱饵（[rabbitbrain](../../../raw/current/scripts/brains/rabbitbrain.lua#L29-L34)）→ 只有 3／6／7／14 四颗 VEGGIE 糖能作地面诱饵引兔；
  - 鼹鼠只认 `molebait` 标签（[molebrain.lua](../../../raw/current/scripts/brains/molebrain.lua#L64)），糖果引不了鼹鼠。
- 玩具：`cattoy` 标签进入浣猫／小浣猫的 PLAY_TAGS，会被它们当玩具拍打（[catcoonbrain.lua](../../../raw/current/scripts/brains/catcoonbrain.lua#L24)、kitcoonbrain.lua L197 同表）。
- 交易：糖果自带 `tradable` 但 `goldvalue=0`、无 `halloweencandyvalue`（[tradable.lua](../../../raw/current/scripts/components/tradable.lua#L3)），猪王收礼判定 `goldvalue > 0 or is_event_item or 猪王令牌`（[pigking.lua](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)）→ 糖果给猪王直接被拒；鱼人王例外——其 VEGETARIAN 食组含 GOODIES／VEGGIE（[constants.lua](../../../raw/current/scripts/constants.lua#L2097-L2107)），未饱时会直接把糖果当食物吃掉、不进掷糖（见[获取途径](#获取途径hallowednights-门禁)鱼人王段）；换糖方向见下节。
- 收纳：糖果袋的 `itemtestfn` 按 `halloweencandy` 标签接收（[containers.lua](../../../raw/current/scripts/containers.lua#L1761)），容器机制见 [[reference/prefabs/candybag]]。

## 获取途径（HALLOWED_NIGHTS 门禁）

产出入口的活动门禁落在各自的生成、配置或结算点：猪王／鱼人王掷糖与活动怪物掉落的代码内嵌 `IsSpecialEventActive(SPECIAL_EVENTS.HALLOWED_NIGHTS)`（[constants.lua](../../../raw/current/scripts/constants.lua#L1095-L1097)）；落叶堆的门禁在生成侧——管理器 `TryToEnable` 按活动＋秋季启用生成，现存堆经存档恢复、管理器未启用时在非冬季按间隔衰减，其扫除结算不再复查活动（见落叶堆条目）；boon 在世界生成布景函数内按活动分支。活动判定与科技解锁链（世界生成／读档施加 `ApplySpecialEvent`，见 simutil.lua L635-L647 与 [[reference/prefabs/candybag#配方与-hallowednights-活动档]]）不在本页重复展开。

- 猪王掷糖（活动期进入掷糖结算的受礼才撒）：受礼先过收礼判定 `AcceptTest`——金值 > 0、活动期糖值 > 0 或猪王令牌（[pigking.lua](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)）；金值 > 0 或正活动糖值才进 cointoss＋`ontradeforgold` 掷糖（[pigking.lua](../../../raw/current/scripts/prefabs/pigking.lua#L572-L581)），合格猪王令牌走 `StartMinigame` 小游戏、**不掷糖**。掷糖数量 `numcandies = (tradable.halloweencandyvalue or 1) + math.random(2) + 2`（[pigking.lua](../../../raw/current/scripts/prefabs/pigking.lua#L90-L103)）：缺省基值 1、`math.random(2)` 取 1～2，**无装扮 4～5 颗**；穿着带 `COSTUME`／`HALLOWED` 标签的服饰再随机加 3～6 颗（`math.random(4) + 2`），**带装扮 7～11 颗**。糖果型号从 3 个随机型号（1～14 全池；三次独立抽取、可重复，单笔至多 3 种）抽取。南瓜炸弹候选数为 `numcandies % 8`，先算余数、再过**一次** TryLuckRoll（基础 0.2）后整批生成，不是每颗独立判定（[pigking.lua](../../../raw/current/scripts/prefabs/pigking.lua#L105-L119)、[tuning.lua](../../../raw/current/scripts/tuning.lua#L9845)）。万圣节小玩意（trinket_32～46）活动期 `halloweencandyvalue = 5`（[trinkets.lua](../../../raw/current/scripts/prefabs/trinkets.lua#L157-L160)、[编号区间](../../../raw/current/scripts/constants.lua#L1608-L1609)）：**无装扮 8～9 颗、带装扮 11～15 颗**；另按 0.15 运气判定掉南瓜雕刻刀（[tuning.lua](../../../raw/current/scripts/tuning.lua#L8567)）。
- 鱼人王掷糖：只受鱼人的礼（[ShouldAcceptItem](../../../raw/current/scripts/prefabs/mermking.lua#L204-L226)）。活动小玩意（糖值 5）与鱼获走 trade 状态掷糖，公式与装扮加成同猪王（[mermking.lua](../../../raw/current/scripts/prefabs/mermking.lua#L156-L192)）；可食物品——糖果在其 VEGETARIAN 食组内（[constants.lua](../../../raw/current/scripts/constants.lua#L2097-L2107)、食组接线 [L630-L631](../../../raw/current/scripts/prefabs/mermking.lua#L630-L631)）——在未吃饱时直接进 eat 状态由 `eater:Eat` 吃下，**不进 SG trade、不掷糖**（[OnGetItemFromPlayer](../../../raw/current/scripts/prefabs/mermking.lua#L228-L253)、[SGmermking](../../../raw/current/scripts/stategraphs/SGmermking.lua#L104-L123)）。随机池 `validcandytypes` 显式排除 11 号巧克力猪（`EXCLUDE_PIG_CANDY`，[L17-L27](../../../raw/current/scripts/prefabs/mermking.lua#L17-L27)）。
- 活动怪物掉落（"必掉"限正常掉落路径）：活动期怪物变体的掉落表固定追加 3 个 chance=1 糖位与 1 个 chance=1 炸弹位——chance=1 的含义是必入 `GenerateLoot` 掉落清单，正常掉落路径下全部落地；另挂 0.15 概率炸弹位与 0.1 概率饰品位两个基础概率位（<1 的档位经 `GetChance` 幸运修正，[lootdropper.lua](../../../raw/current/scripts/components/lootdropper.lua#L202-L211)、[GetChance](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)；三怪的饰品位分别指定 7／9／8 号饰球）：科学怪猪 [L666-L673](../../../raw/current/scripts/prefabs/pigman.lua#L666-L673)、吸血兔人 [L468-L475](../../../raw/current/scripts/prefabs/bunnyman.lua#L468-L475)、木乃伊鱼人 [L1392-L1399](../../../raw/current/scripts/prefabs/merm.lua#L1392-L1399)。宿主死亡时正在燃烧或已 burnt 的，`DropLoot` 还会按燃烧换算改写产物——糖果无 `BURNED_LOOT_OVERRIDES` 覆盖、无熟制变体且非受控燃烧时，非结构宿主的糖果会换成灰烬；受控燃烧在此保留原名（[lootdropper.lua](../../../raw/current/scripts/components/lootdropper.lua#L415-L444)、[tuning.lua](../../../raw/current/scripts/tuning.lua#L4529-L4548)），故表级 chance=1 不等于任何死法都掉原物。转化入口按族不同：普通猪在初始化时判定转科学怪猪——非 `shadowthrall_parasite_hosted`（暗影宿主）且身上无任何装备才进入 `HN_MONSTER_CHANCE = 0.3` 掷骰（[pigman.lua](../../../raw/current/scripts/prefabs/pigman.lua#L312-L323)、[tuning.lua](../../../raw/current/scripts/tuning.lua#L9848)，读档走 OnPreLoad [L710-L722](../../../raw/current/scripts/prefabs/pigman.lua#L710-L722)）；兔人同款前置与 0.3 判定但额外要求洞穴世界（[bunnyman.lua](../../../raw/current/scripts/prefabs/bunnyman.lua#L502-L511)）；鱼人走木屋——活动期建造（含世界生成）时每座鱼人木屋按 0.3 判定为木乃伊木屋，其后孵出的鱼人都是木乃伊（[mermhouse.lua](../../../raw/current/scripts/prefabs/mermhouse.lua#L291-L293)），木屋状态经存档恢复（[L187-L197](../../../raw/current/scripts/prefabs/mermhouse.lua#L187-L197)），存档中已是木乃伊的鱼人读档时恢复形态（[merm.lua](../../../raw/current/scripts/prefabs/merm.lua#L712-L718)）。
- 落叶堆 TREAT：落叶堆只在活动期且秋季生成（`TryToEnable` 按活动＋秋季启用，[leafpilemanager.lua](../../../raw/current/scripts/components/leafpilemanager.lua#L136-L142)）；现存堆由管理器保存／恢复，管理器未启用时在**非冬季**按间隔逐堆衰减（[L166-L187](../../../raw/current/scripts/components/leafpilemanager.lua#L166-L187)），其扫除结算 `OnSweepedFn → DropLootFor → RollLootFor` 不再复查活动（[OnSweepedFn](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437)）。翻找时先掷一次定大类：TRICK 段宽度随堆尺寸递减——小／中／大堆 trick 门槛分别为 0.25／0.15／0.05（`LEAFPILE_TRICK_CHANCE 0.25` 减每级 0.1 偏置，[RollLootFor](../../../raw/current/scripts/prefabs/leafpile.lua#L160-L183)、[tuning.lua](../../../raw/current/scripts/tuning.lua#L9830-L9834)），其后固定宽 0.6 的段进 TREAT（`LEAFPILE_TREAT_CHANCE`），其余落 DEBRIS。TREAT 池内按权重归一化抽取（candy／炸弹／饰品／装饰球权重 0.1／0.3／0.4／0.1，合计 0.9，[LOOTDATA](../../../raw/current/scripts/prefabs/leafpile.lua#L82-L90)），candy 位每次抽取命中概率 0.1/0.9＝1/9，不是绝对 10%；普通扫除命中糖位且堆未烧时才从 1～14 全池随机一颗，堆已烧毁或正在烧时该位在糖号抽取前折成灰烬（烧毁回调也走此链，[DropLootFor](../../../raw/current/scripts/prefabs/leafpile.lua#L217-L245)、[OnBurnt](../../../raw/current/scripts/prefabs/leafpile.lua#L272-L276)、[取糖](../../../raw/current/scripts/prefabs/leafpile.lua#L239-L243)）。抽取次数随堆尺寸增加：小堆 1 次，中／大堆每高一级以 0.5 概率多抽一次（`LEAFPILE_ADDITIONAL_LOOT_PER_STAGE_CHANCE`，[L185-L193](../../../raw/current/scripts/prefabs/leafpile.lua#L185-L193)），大堆单次翻找最多抽 3 次、可能命中多颗。
- 世界生成 boon 布景（活动判定在布景函数内、生成时检查）：活动期 WoodBoon 固定放糖果袋＋1／2 号糖（[boons.lua](../../../raw/current/scripts/map/boons.lua#L8-L21)），GrassBoon 放 3～6 号糖、资源区随机池含 8 号（[L44-L60](../../../raw/current/scripts/map/boons.lua#L44-L60)），TwigsBoon 资源区固定 7 号（[L62-L77](../../../raw/current/scripts/map/boons.lua#L62-L77)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`edible` | 食型＋三维按 candyinfo 逐颗赋值，覆盖默认值；无 OnEatenFn、无 perishable | 仅主模拟；玩家默认食性 OMNI 可食全部食型 | [[reference/components/edible]]、[[reference/components/eater]]；[接线](../../../raw/current/scripts/prefabs/halloweencandy.lua#L55-L59) |
| 组件：`stackable／selfstacker／inventoryitem／tradable／inspectable` | 堆 40、唤醒时可自动并堆、可拾取、带交易组件但无金值；作祟发射 | 仅主模拟 | [[reference/components/stackable]]、[[reference/components/tradable]]；[接线](../../../raw/current/scripts/prefabs/halloweencandy.lua#L61-L70) |
| 组件：`bait`（消费者：trap） | 进陷阱诱饵槽；DoSpring 捕中时消耗 | 仅主模拟挂组件并结算；客户端实体在 `SetPristine` 后即返回，无 bait 副本 | [[reference/components/bait]]；[消费](../../../raw/current/scripts/components/trap.lua#L313-L334) |
| 标签：`halloweencandy` | 糖果袋过滤容器按此标签接收 | 两端 params 共享 | [[reference/prefabs/candybag]]；[过滤](../../../raw/current/scripts/containers.lua#L1761) |
| 标签：`cattoy` | 浣猫／小浣猫 PLAY_TAGS 玩耍对象 | 仅主模拟 AI | 源码入口（见 [[reference/mechanisms/ai/catcoonbrain|浣猫行为树]]）：[catcoonbrain](../../../raw/current/scripts/brains/catcoonbrain.lua#L24) |
| API／数据：`HALLOWED_NIGHTS` 活动门禁 | 掷糖结算、怪物掉落与 boon 布景内嵌检查；落叶堆只在生成侧启用，已存堆扫除不复查活动 | 世界事件设置，生成／读档施加 | [[reference/prefabs/candybag#配方与-hallowednights-活动档]]；[判定](../../../raw/current/scripts/constants.lua#L1095-L1097) |
| 关联 Prefab：`trinket_32～46` | 活动期 `halloweencandyvalue=5`，是猪王／鱼人王掷糖的"高价糖票" | 依赖活动期才赋值 | 源码入口（见 [[reference/prefabs/trinkets|奇珍杂件]]）：[trinkets.lua](../../../raw/current/scripts/prefabs/trinkets.lua#L157-L160) |
| 关联 Prefab：`franken_pig／vampire bunny／mummy merm` 变体 | 掉落表必入 3 糖＋1 炸弹（chance=1），另 0.15 炸弹／0.1 饰品基础概率位；"必掉"限正常掉落路径 | 0.3 转化率，活动期生成或读档触发 | 本页[获取途径](#获取途径hallowednights-门禁)；变体行为见 [[reference/prefabs/pigman#变身存档与死亡配置]]、[[reference/prefabs/bunnyman#形态与战利品]]、[[reference/prefabs/merm#形态转换]] |
| 关联 Prefab：`leafpile` | TREAT 池 candy 权重 0.1（池总 0.9，每次抽取命中 1/9）；大类按堆尺寸分 trick／treat／debris 段 | 活动期＋秋季生成 | 源码入口（见 [[reference/prefabs/leafpile|落叶堆]]）：[LOOTDATA](../../../raw/current/scripts/prefabs/leafpile.lua#L82-L90) |
| 关联 Prefab：`pumpkin_bomb／pumpkincarver` | 掷糖与怪物掉落链的伴随产物，本页只记触发概率 | 活动期限定 | 源码入口（见 [[reference/prefabs/pigking|猪王]]）：[猪王段](../../../raw/current/scripts/prefabs/pigking.lua#L113-L125) |
| 资源：`anim/halloweencandy.zip` | 14 颗共用一 bank／build，按编号动画区分外观 | 声明并实际使用 | [资产](../../../raw/current/scripts/prefabs/halloweencandy.lua#L1-L4)、[播放](../../../raw/current/scripts/prefabs/halloweencandy.lua#L37-L40) |

采集册按注册名逐颗登记（stacksize=40 与三维同 candyinfo），样例见 [scrapbookdata.lua](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L656-L661)。

## 常见陷阱与限制

- **误区：糖果像普通食物一样会腐烂或带副作用。** 工厂不挂 `perishable`，14 颗都无鲜度；也没有任何 SetOnEatenFn / buff / 惩罚，"糖吃多了有坏事"在本 build 无实现。漂浮参数（floater）只影响浮水外观，不代表保鲜。
- **误区：挂了 `bait` 就能吸引鸟或鼹鼠。** bait 只保证能进陷阱诱饵槽；地面诱饵还要目标 `CanEat` 通过——鸟类只吃 SEEDS、鼹鼠只认 `molebait`，糖果引不了它们；只有 3／6／7／14 四颗 VEGGIE 糖能引兔子。证据见[进食与消费链](#进食与消费链)。
- **误区：糖果可以卖给猪王或鱼人王换糖。** `goldvalue=0` 且无 `halloweencandyvalue`，猪王收礼判定直接拒绝；鱼人王未饱时会把糖果直接吃掉，但吃糖不进掷糖。糖果是掷糖链的产出端而不是投入端。
- **边界：boon 固定糖号与随机池的分工。** 世界生成 boon 只覆盖 1～8 号（其中 8 号在随机池），9～14 号只出现在猪王／鱼人王掷糖、活动怪物与落叶堆的随机池里；11 号排除仅作用于鱼人王掷糖池，猪王全池 1～14。
- **边界：掷糖数量公式是"基量＋随机"，不是固定值。** `halloweencandyvalue or 1` 意味着任何**进入掷糖结算**的受礼活动期至少 4 颗（猪王令牌与鱼人王收食不进掷糖；1＋1＋2；完整区间见[获取途径](#获取途径hallowednights-门禁)：缺省基值 1／活动基值 5 × 有／无装扮 = 4～5、7～11、8～9、11～15 颗）。`numcandies % 8` 的炸弹候选数在糖果数不足 8 时等于糖果数本身（4～7），满 8 起归零重数（如 8→0、9→1、11→3、15→7），候选数需再过一次 0.2 基础概率的运气判定才整批生成，不保证产出。
- **未核验**：未运行游戏；未检索引擎侧（C++）；`tradable` 的 rocktribute、皮肤系统与多人同步细节未逐项审校。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。十四种万圣节糖果在主模拟先装 selfstacker 和 bait，再接作祟，唤醒后按条件尝试并堆。仅静态核对，未实机测试。
- 源码审阅：2026-11-11，Steam buildid 26474873。通读 `prefabs/halloweencandy.lua` 全文（candyinfo、assert、MakeCandy、注册循环、文件尾 FOODTYPE 对照注释）；核验 edible 三维逐颗赋值与默认值覆盖（components/edible.lua 构造函数）、堆叠上限、bait 组件与 trap 消费、鸟类／兔子／鼹鼠食性及诱饵吸引端（birdspawner、birds、rabbit、rabbitbrain、molebrain）、浣猫 PLAY_TAGS；产出链逐点核验：猪王掷糖块与收礼判定（pigking.lua L90-L125／L572-L581／L598-L606）、鱼人王同款与排除表（mermking.lua L17-L27／L156-L192）、三种活动怪物的转化门禁与掉落位（pigman／bunnyman／merm）、落叶堆 TREAT 池与生成门禁（leafpile、leafpilemanager、tuning LEAFPILE_*）、boon 三处布景（map/boons.lua）、chance 1.0 直接入表语义（lootdropper.lua L202-L211）、TryLuckRoll 语义（componentutil.lua L2237-L2250）；活动门禁常量与默认事件（constants.lua L844／L858／L1095-L1097／L1233／L1311）。
- 2026-11-14 外部检视修订复核（R02/R03/R04/R05/R10）：端归属——bait 仅主模拟，客户端在 `SetPristine` 后返回（halloweencandy.lua L49-L53），`AddComponent("bait")` 在其后（L70），bait.lua 无客户端副本；掷糖数量——`math.random(2)`=1～2、装扮加成 `math.random(4) + 2`=3～6，缺省基值 1／活动基值 5 × 有／无装扮四组合区间 4～5／7～11／8～9／11～15（pigking.lua L90-L103、mermking.lua L156-L171、trinkets.lua L154-L157），炸弹为余数＋一次 TryLuckRoll 整批生成（pigking.lua L105-L119）；落叶堆消费端——TREAT 权重合计 0.9、按总权重归一化抽取（leafpile.lua L112-L121／L195-L212），trick 门槛按尺寸 0.25／0.15／0.05、中／大堆每级 0.5 概率多抽（leafpile.lua L160-L193），命中 candy 后随机型号（L239-L243）；怪物掉落分层——chance=1 入 GenerateLoot 清单（lootdropper.lua L202-L211），DropLoot 燃烧／burnt 换算层（lootdropper.lua L415-L444：override→熟制变体→L436-L437 受控燃烧保留原名→非结构非豁免改 ash；普通燃烧掉灰烬、受控燃烧保留糖果原名）、`BURNED_LOOT_OVERRIDES` 无糖果条目（tuning.lua L4511-L4530）、受控燃烧分支可达（skilltree_willow.lua L53-L63 给 controlled_burner、lighter.lua L231-L238 点燃、burnable.lua L352-L366 记录 controlled_burn／L342-L344 GetControlledBurn；三宿主 burnable 接入 pigman.lua L842／bunnyman.lua L605／merm.lua L897）、GetChance 幸运修正（lootdropper.lua L173-L184）、三怪饰品位 7／9／8 号（pigman.lua L672／bunnyman.lua L474／merm.lua L1405）；基础值口径——eater 结算乘食物记忆与吸收、可过 custom_stats_mod_fn（eater.lua L203-L256），沃姆木生命吸收 0（wormwood.lua L798-L800）、沃利偏好标签与食物记忆（warly.lua L35-L42）。
- 2026-11-15 外部检视修订复核（R12/R14/R19）：掷糖入口——猪王收礼判定（pigking.lua L598-L606：金值>0／活动糖值>0／猪王令牌），金值或正糖值才进 cointoss＋ontradeforgold（L572-L581），合格令牌走 StartMinigame 不掷糖；鱼人王 ShouldAcceptItem 仅受鱼人的礼（mermking.lua L204-L226），活动糖值与鱼获走 SG trade 掷糖、可食物品（VEGETARIAN 食组含 GOODIES/VEGGIE，constants.lua L2098-L2108、mermking.lua L630-L631）未吃饱时走 eat 状态由 eater:Eat 吃下、不掷糖（mermking.lua L228-L253、SGmermking.lua L104-L123）；落叶堆门禁在生成侧——TryToEnable 按活动＋秋季启用（leafpilemanager.lua L127-L146），现存堆保存恢复（L191-L215）、禁用后仅非冬季按间隔衰减（OnUpdate L153-L187：需 not enabled 且 not iswinter 才 Decay，冬季禁用更新不清堆），扫除 OnSweepedFn→DropLootFor→RollLootFor 无活动检查（leafpile.lua L433-L437），堆烧毁或燃烧时糖位在糖号抽取前折 ash（L225／L239、OnBurnt L272-L276）；candyinfo 仅配食型／三维／漂浮、无获取配置，8 号经 boons GrassBoon resource_area 的 PickSomeWithDups 随机池（boons.lua L44-L60），表头已改"世界生成布景与其他获取线索"。
- 名称核验：`strings.lua` L2637-L2650 的 `STRINGS.NAMES.HALLOWEENCANDY_1～14` 与 `chinese_s.po` L343505-L343572 的 `STRINGS.NAMES.HALLOWEENCANDY_N`（msgctxt→msgstr）逐条对照，官方英文名与 candyinfo 行尾注释不一致处（如 12～14 号）以 strings 为准。
- 防复发核对：edible 三维默认值叠加（14 颗全部显式赋值，无遗留默认 10 点生命）；无 perishable，故不存在腐坏速率与 StartPerishing 问题；bait 不等于吸引鸟（已按消费端核）。
- 游戏运行：未运行；掷糖手感、boon 实际布景位置、怪物转化观感未验证。
- 结构检查：validate_page.py（见交付回报）。

## 相关链接

- 容器：[[reference/prefabs/candybag]]
- 掉落机制：[[reference/components/lootdropper]]
- 同批节庆页：[[reference/prefabs/halloween-potions]]（万圣夜药水，同 HALLOWED_NIGHTS 活动档）

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品索引]]、[[index/reference/prefabs/index|Prefab 索引]]。
