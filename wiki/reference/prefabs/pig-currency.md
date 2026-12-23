---
title: "猪王货币（pig_coin／pig_token）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "猪王掷金小游戏两件套：金腰带（pig_token）由猪携带（初始 1%、猪年 50%），忠诚满 90% 会丢给领袖，交给猪王开启小游戏；猪鼻铸币（pig_coin）是小游戏的非猪年奖励（每场按级数合计 0/2/4/6 枚，玩家轮换接取），右键投掷召唤一名精英猪斗士随从并消耗一枚。两者金价均为 0：猪王只收金腰带。本页兼 tradable 金值链主章节。"
aliases: ["pig_coin", "pig_token", "猪鼻铸币", "金腰带", "Clout Snout", "Golden Belt", "猪王货币", "猪王小游戏", "猪币"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pig_coin.lua", "prefabs/pig_token.lua", "prefabs/pigking.lua", "prefabs/pigman.lua", "brains/pigbrain.lua", "prefabs/bundle.lua", "components/spellcaster.lua", "components/trader.lua", "components/tradable.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "constants.lua", "tuning.lua", "prefabs/heatrock.lua", "prefabs/cutstone.lua", "prefabs/refined_dust.lua", "prefabs/egg.lua", "prefabs/goldnugget.lua", "prefabs/vault_pillar_guard_pieces.lua", "prefabs/dumbbells.lua", "prefabs/inv_rocks.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 猪王货币（pig_coin／pig_token）

## 快速判断

- 职责与适用：围绕猪王掷金小游戏的两件玩家物品——`pig_token`（金腰带，`STRINGS.NAMES.PIG_TOKEN`）是**开局钥匙**，`pig_coin`（猪鼻铸币，`STRINGS.NAMES.PIG_COIN`）是**奖励＋召唤道具**。做"NPC 交易代币＋投掷召唤件"参照本页；`tradable` 组件的猪王换金结算（goldvalue 链）以本页[交易链主章节](#猪王交易链tradable-主章节)为准。
- 优先使用：查猪怎么给金腰带读[金腰带链](#金腰带链携带--开局)；查铸币召唤读[猪鼻铸币链](#猪鼻铸币链召唤--消耗)；查任意物品换金读[交易链主章节](#猪王交易链tradable-主章节)。
- 重要副作用：两件 `tradable.goldvalue` 都是默认 0——**猪王不收猪鼻铸币**（验收要求 goldvalue>0 或金腰带）；金腰带可燃（`MakeSmallBurnable`）；铸币作祟弹飞、金腰带作祟弹飞但可燃。[组件段](../../../raw/current/scripts/prefabs/pig_token.lua#L30-L42)
- 修改边界：猪王小游戏的对手和铸币斗士的战斗与退场见 [[reference/prefabs/year-pig-elite-contest|猪王摔跤赛精英猪与猪鼻铸币斗士]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pig_coin`（猪鼻铸币） | `fn`：公共端实体＋`MakeInventoryPhysics`＋bank/build `pig_coin`＋`cointosscast` 标签＋浮水（small）＋`scrapbook_specialinfo = "PIGCOIN"` → 主模拟 `fxcolour`/`castsound`＋`stackable`（40）＋`spellcaster`（见下）＋`tradable`＋`inspectable`＋`inventoryitem`＋`MakeHauntableLaunch`＋闪光循环（[无休眠检查](../../../raw/current/scripts/prefabs/pig_coin.lua#L16-L22)） | 声明依赖 `cointosscastfx`/`cointosscastfx_mount`/`pigelitefighter1-4`；无燃值；`goldvalue` 未设＝0。[工厂](../../../raw/current/scripts/prefabs/pig_coin.lua#L48-L97)、[注册](../../../raw/current/scripts/prefabs/pig_coin.lua#L99-L99) |
| `pig_token`（金腰带） | `fn`：公共端实体＋`MakeInventoryPhysics`＋bank/build `pig_token`＋浮水（med, 0.71）＋`scrapbook_specialinfo = "PIGTOKEN"` → 主模拟 `stackable`（40）＋`MakeSmallBurnable`（`SMALL_BURNTIME`＝1/4 时段）＋`MakeSmallPropagator`＋`tradable`＋`inspectable`＋`inventoryitem`＋`MakeHauntableLaunch` | 无标签（`pig_token` 判定走 prefab 名）；`goldvalue` 未设＝0；可燃可延烧。[工厂](../../../raw/current/scripts/prefabs/pig_token.lua#L6-L45)、[注册](../../../raw/current/scripts/prefabs/pig_token.lua#L47-L47) |

名称经简中 .po 核验：`PIG_COIN`＝猪鼻铸币（[po](../../../raw/current/scripts/languages/chinese_s.po#L349740-L349742)）、`PIG_TOKEN`＝金腰带（[po](../../../raw/current/scripts/languages/chinese_s.po#L349745-L349747)）。

## 金腰带链（携带 → 开局）

1. **携带**：普通猪（`pigman`）初始化时按概率随身带一枚金腰带——平时 `TUNING.PIG_TOKEN_CHANCE`＝0.01、猪王之年（YOTP，`SPECIAL_EVENTS.YOTP`＝"year_of_the_pig"）期 0.5（[tuning.lua#L449-L450](../../../raw/current/scripts/tuning.lua#L449-L450)、[OnInit](../../../raw/current/scripts/prefabs/pigman.lua#L304-L311)）；猪离舍时按同概率重掷增删（[ReplacePigToken](../../../raw/current/scripts/prefabs/pigman.lua#L325-L336)）。携带的金腰带在猪的物品栏里，猪死亡照常掉落。
2. **讨取**：被收买且忠诚度 ≥ `PIG_FULL_LOYALTY_PERCENT`（0.9）的猪会主动把金腰带用 DROP 动作丢给领袖（[pigbrain.lua#L165-L179](../../../raw/current/scripts/brains/pigbrain.lua#L165-L179)）。
3. **开局**：交给猪王（`trader` 验收走 prefab 名特判，见下节）触发 `StartMinigame`：10 轮 × 6 秒的掷金小游戏（[参数](../../../raw/current/scripts/prefabs/pigking.lua#L479-L480)）；开局门禁 `CanStartMinigame`——距入夜须大于 `PIG_MINIGAME_REQUIRED_TIME`（4 时段）、场地无杂物无危险且无精英在场（[门禁](../../../raw/current/scripts/prefabs/pigking.lua#L559-L570)）。
4. **结算**：玩家与猪王精英争抢抛出的金块；结束按 `1 − 精英猪物品栏内掷金数/投掷数` 作计分代理定级（≥0.6→4 级、≥0.3→3、≥0.1→2、否则 1，[GetMinigameScore](../../../raw/current/scripts/prefabs/pigking.lua#L380-L393)）。发奖（[LaunchRewards](../../../raw/current/scripts/prefabs/pigking.lua#L401-L449)）：
   - **YOTP 期**：红包数量按玩家数——2/4 级每玩家 2 包、1/3 级每玩家 1 包（3–4 级每包 4 枚、否则 1 枚 `lucky_goldnugget`）；
   - **非 YOTP**：**每场固定总量**——`goldnugget` 合计 `2 + 级数×2` 枚、`pig_coin` 合计 `(级数−1)×2` 枚（1 级 0 枚、2 级 2、3 级 4、4 级 6），生成完按玩家轮换角度抛出，不随玩家人数放大（反例：两玩家 4 级合计 10 金块＋6 铸币，并非每人一份）。

## 猪鼻铸币链（召唤 → 消耗）

`pig_coin` 带 `cointosscast` 标签＋`spellcaster`（`canusefrominventory`＝可背包直接右键、`canuseontargets`＝可对移动目标施放、`canonlyuseonlocomotorspvp`＝目标限自己或非 PvP 限制组合，[设置](../../../raw/current/scripts/prefabs/pig_coin.lua#L80-L84)）。施放经 `ACTIONS.CASTSPELL` 路由到 `cointosscastspell` 状态（[路由](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1309-L1321)、[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16440-L16484)：投币动画＋`cointosscastfx(_mount)`＋施法光，53 帧 `PerformBufferedAction`、70 帧解锁控制）。`spellfn`（[实现](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L46)）：

- 有施法者时，先在其位置随机生成一名 `pigelitefighter1`～`pigelitefighter4`，骑乘时将实体置于 3 单位高度。设置施法者为领袖后再找附近落点并进入 `spawnin`。
- **消耗一枚**：从堆叠取一枚移除（`stackable:Get():Remove()`），单枚直接 `Remove`。

斗士的属性、战斗与退场见 [[reference/prefabs/year-pig-elite-contest#铸币召唤战斗与退场|铸币斗士行为]]。

## 猪王交易链（tradable 主章节）

对猪王（`trader` 组件＋"trader"标签，[接线](../../../raw/current/scripts/prefabs/pigking.lua#L686-L691)）递物的完整分支：

1. **动作入列**：手持物必须有 `tradable` 组件且目标带 "trader" 标签才出现 GIVE 选项（[componentactions.lua#L1869-L1877](../../../raw/current/scripts/componentactions.lua#L1869-L1877)）——无 `tradable` 的物品（如 [[reference/prefabs/horseshoe]]）连递物动作都没有。
2. **可递测试**：`AbleToAcceptTest` 对金腰带走 `CanStartMinigame` 门禁（失败带 `PIGKINGGAME_*` 拒绝原因），其余物品直接放行（[测试](../../../raw/current/scripts/prefabs/pigking.lua#L587-L596)）。
3. **验收**：`AcceptTest`——鱼人（merm）只收金腰带；其余要求 `tradable.goldvalue > 0`，或万圣活动期 `halloweencandyvalue > 0`，或 prefab 为 `pig_token`（[验收](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)）。`goldvalue` 组件默认 0（[tradable.lua#L3](../../../raw/current/scripts/components/tradable.lua#L3-L3)），未设即视为 0。
4. **收下结算**（[OnGetItemFromPlayer](../../../raw/current/scripts/prefabs/pigking.lua#L572-L581)）：`goldvalue > 0` 或万圣糖果件 → 2/3 秒后 `ontradeforgold`：**吐 `goldnugget` × goldvalue（每点 1 枚）**（[吐金](../../../raw/current/scripts/prefabs/pigking.lua#L74-L78)）＋投出 `tradefor` 清单物品（杂件换棋子草图，[投放](../../../raw/current/scripts/prefabs/pigking.lua#L80-L88)）＋万圣期另发糖果（`值 or 1 ＋ rand(2) ＋ 2`，穿戏服再 `+rand(4)+2`，[糖果](../../../raw/current/scripts/prefabs/pigking.lua#L90-L126)）；`pig_token` → 开小游戏（上节）。

goldvalue 已核数值速查（实际赋值项）：杂件族 [[reference/prefabs/trinkets]]（金价 1–9；38–46 号无表值、回退 3）、[[reference/prefabs/antliontrinket]] 1、[[reference/prefabs/cotl-trinket]] 8、[[reference/prefabs/basic-mineral-materials|幸运金块]] 1（[goldnugget.lua#L147-L148](../../../raw/current/scripts/prefabs/goldnugget.lua#L147-L148)）、蛋 1（[egg.lua#L78](../../../raw/current/scripts/prefabs/egg.lua#L78)）、vault 守卫件 15（[vault_pillar_guard_pieces.lua#L34-L35](../../../raw/current/scripts/prefabs/vault_pillar_guard_pieces.lua#L34-L35)）；pig_coin/pig_token 均为 0（不进换金链）。

rocktribute 对照（上贡链，与 goldvalue 独立）：vault 守卫件 18、热石 12、[[reference/prefabs/antliontrinket|沙滩玩具]] 9、热铃（dumbbell_heat）6、[[reference/prefabs/cotl-trinket|红眼冠]] 6、切石 3、蛋／精炼尘／石块 1；热石、切石、精炼尘只设 `tradable.rocktribute`、未赋 `goldvalue`（组件默认 0，[tradable.lua#L3](../../../raw/current/scripts/components/tradable.lua#L3-L3)），进不了猪王换金链（`AcceptTest` 要求 `goldvalue > 0`，[pigking.lua#L598-L606](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)）。贡值口径与 [[reference/prefabs/antliontrinket]]／[[reference/prefabs/townportaltalisman]] 联动。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`spellcaster` | 铸币投掷施法；`CastSpell(target, pos, doer)` 调 `spellfn` | 主模拟；动作端 SGwilson 两图 | [[reference/components/spellcaster]]；[CastSpell](../../../raw/current/scripts/components/spellcaster.lua#L134-L143) |
| 组件：`tradable`/`trader` | 交易双方组件；验收/结算链见主章节 | 主模拟 | [[reference/components/tradable]]、[[reference/components/trader]] |
| 关联 Prefab：[[reference/prefabs/pigman|猪人（pigman）]] | 金腰带携带者与讨取对象 | 携带概率随 YOTP 翻 50 倍 | [[reference/mechanisms/ai/pigbrain#pigbrain-普通猪|普通猪行为树]]、[携带/重掷](../../../raw/current/scripts/prefabs/pigman.lua#L304-L336)、[讨取脑](../../../raw/current/scripts/brains/pigbrain.lua#L165-L179) |
| 关联 Prefab：`pigelitefighter1`～`pigelitefighter4` | 铸币成功执行施法回调时随机生成一名斗士 | 主模拟，施法回调需要施法者才能召出 | [[reference/prefabs/year-pig-elite-contest#铸币召唤战斗与退场|铸币斗士的生成与退场]] · [铸币回调](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L46) |
| 关联 Prefab：`redpouch_yotp`／`redpouch_yoth`／`lucky_goldnugget` | YOTP 奖品红包／YOTH 骑士红包／活动金块 | YOTP 期小游戏发红包；活动货币口径见 [[reference/prefabs/basic-mineral-materials]] | [发奖分支](../../../raw/current/scripts/prefabs/pigking.lua#L406-L424)、[红包注册](../../../raw/current/scripts/prefabs/bundle.lua#L685-L692) |
| API／事件：`SPECIAL_EVENTS.YOTP` | 小游戏投掷物与奖品随活动切换 | 活动开启归活动系统 | [[reference/prefabs/yotr-token]]（同族神龛门禁先例）；[常量](../../../raw/current/scripts/constants.lua#L849-L849) |
| 资源：`anim/pig_coin.zip`／`anim/pig_token.zip` | 各自 bank/build，动画 `idle`（铸币另有 sparkle 循环） | 单资源 | [声明](../../../raw/current/scripts/prefabs/pig_coin.lua#L1-L4)、[声明](../../../raw/current/scripts/prefabs/pig_token.lua#L1-L4) |

## 常见陷阱与限制

- **猪王不收猪鼻铸币**：铸币金价 0 且 prefab 不是 `pig_token`，`AcceptTest` 三条件全不满足——GIVE 动作会出现（有 tradable 组件）但递出被拒（"unimpressed"）。"把铸币投回猪王换金"是错的。[验收](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)
- **YOTP 期铸币断供**：发奖分支按活动分流——YOTP 期只发 `redpouch_yotp` 红包，`pig_coin` 只在非 YOTP 奖励出现；"猪年刷铸币"恰好相反。[分流](../../../raw/current/scripts/prefabs/pigking.lua#L406-L435)
- **对目标施放不锁敌**。`spellfn` 使用施法者的位置和身份生成斗士，未把传入的 `target` 设为斗士的战斗目标。[施放回调](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L46)
- **金腰带会烧**：`MakeSmallBurnable`＋`MakeSmallPropagator`——猪舍火场里可能把"钥匙"烧没。[燃值](../../../raw/current/scripts/prefabs/pig_token.lua#L33-L34)
- **鱼人（Wurt）能交金腰带**：`AcceptTest` 的 merm 特判只拦非金腰带物品——鱼人玩家可以开局小游戏（注释原话"Wurt can still play the mini-game"）。[特判](../../../raw/current/scripts/prefabs/pigking.lua#L599-L602)

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `pig_coin.lua`/`pig_token.lua` 全文（99/47 行）、`pigking.lua` 验收/结算/小游戏/发奖段、`pigman.lua` 携带段、`pigbrain.lua` 讨取段、`pigelitefighter.lua` 全文与 `pigelitefighterbrain.lua`/`SGpigelitefighter.lua` 退场链、`spellcaster.lua` 施放与 CanCast、`trader.lua` 验收链、`componentactions.lua` GIVE 入列、`SGwilson.lua` 路由与状态、`constants.lua`/`tuning.lua` 键值、po 名称键（含四名斗士）；`pig_coin`/`pig_token` 全 scripts 反查生成与消费点（pigking.lua 发奖/验收、pigman.lua 携带）；`tradable.rocktribute` 赋值全集按全 scripts 检索＝vault 守卫件 18、热石 12、热铃 6（仅 dumbbell_heat）、切石 3、蛋／精炼尘／石块 1，杂件族与两联动件按各自文件直设。
- 未覆盖：小游戏逐轮流程与精英猪站位、猪王睡眠态对交易的影响、`spellcaster` 组件全文、金币拾取分发细节。
- 铸币施放、落点与消耗按 26797476 核对，该实现与本页基准版逐字节相同。
- 游戏运行：未运行。数值均为源码值。

相关：[[reference/prefabs/trinkets|奇珍杂件族（goldvalue 最大用户）]]、[[reference/prefabs/antliontrinket|沙滩玩具]]、[[reference/prefabs/cotl-trinket|红眼冠]]、[[reference/prefabs/horseshoe|幸运马蹄铁]]、[[reference/prefabs/basic-mineral-materials|幸运金块]]、[[reference/prefabs/yotr-token|挑战手套（YOT 代币先例）]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|Prefab 索引]]。
