---
title: "挑战手套（yotr_token）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "兔年活动货币：神龛 1 金块兑换、交给拳击兔人开枕头大战的消耗件。门禁分三层——YOTR 活动门的是神龛建造科技；神龛供品（胡萝卜）在位才有原型机、供品失去即拆；代币在原型机处按 RABBITOFFERING_THREE 兑换，活动结束既有有效原型机仍可兑换。兔人忙碌时预检拒收、无场地退款；无猪王交易值。"
aliases: ["yotr_token", "挑战手套", "兔年纪念币", "Glove of Challenge"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotr_token.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/cozy_bunnyman.lua", "brains/cozy_bunnymanbrain.lua", "components/trader.lua", "prefabs/moonstorm_static.lua", "simutil.lua", "recipes.lua", "constants.lua", "tuning.lua", "prefabs/pigking.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 挑战手套（yotr_token）

## 快速判断

- 职责与适用：兔年（Year of the Bunnyman，`SPECIAL_EVENTS.YOTR`）活动的挑战代币——在兔人神龛用金块兑换、交给拳击兔人（`cozy_bunnyman`）预约枕头大战小游戏的任务消耗件（忙碌兔人预检拒收、无场地退款；接受后只进入准备态，开赛由竞技场另行接线）。适合查"活动货币"的门禁链与流向（沿用 [[reference/prefabs/yotr-food]] 的神龛树口径）。[工厂](../../../raw/current/scripts/prefabs/yotr_token.lua#L6-L40)
- 优先使用：活动货币类物品的"配方门禁＋NPC 消费"组装可参照本页；神龛原型机临时解锁的写法在 [[reference/prefabs/yotr-food#关联机制导航|yotr-food]] 已有同款配方证据。
- 重要副作用：无 `burnable`／`fuel`／`hauntable`（全文件无这三个 helper），不可点燃也不可作祟；`tradable` 未设 `goldvalue`（默认 0），猪王不收（验收条件 `goldvalue > 0`）。[组件段](../../../raw/current/scripts/prefabs/yotr_token.lua#L31-L37)、[猪王验收](../../../raw/current/scripts/prefabs/pigking.lua#L604-L605)
- 修改边界：枕头大战玩法（`yotr_fightring`）、神龛建造与兔子 AI 不展开；本页只写代币的铸造门禁与消费分支。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotr_token` | `fn`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics`、bank/build `yotr_token`、`cattoy`＋`renewable`＋`yotr_token` 标签、浮水 → 主模拟 `inventoryitem`＋`stackable`（40）＋`inspectable`＋`tradable` | 单注册、无变体；`assets` 只声明 `anim/yotr_token.zip`。[工厂](../../../raw/current/scripts/prefabs/yotr_token.lua#L6-L40)、[标签](../../../raw/current/scripts/prefabs/yotr_token.lua#L19-L21) |

## 铸造门禁（三层）

1. **活动层（只门神龛建造科技）**：神龛配方 `Recipe2("yotr_rabbitshrine", …, TECH.YOTR)`；`TECH.YOTR = { SCIENCE = 10 }`，活动开启时 `ApplySpecialEvent` 把 `TECH.YOTR.SCIENCE` 改为 0 才可合成——活动未开时该科技等级不可达。活动门禁的另一步是该神龛刷兔（`CheckForSpawn` 的 YOTR 检查，[L146-L149](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L149)），**不门代币配方本身**。[配方](../../../raw/current/scripts/recipes.lua#L1466)、[科技定义](../../../raw/current/scripts/constants.lua#L1319)、[改档](../../../raw/current/scripts/simutil.lua#L624-L641)
2. **神龛层（供品在位才有原型机，失去即拆）**：神龛本体制成后还不是原型机——`trader` 只收胡萝卜（`abletoaccepttest`），玩家供奉胡萝卜经 `SetOffering` 收纳展示后调 `MakePrototyper` 挂上 `prototyper`（树 `TUNING.PROTOTYPER_TREES.RABBITSHRINE`，即 `RABBITOFFERING = 3`）；供品被移除或腐烂（`onremove`/`perished` 监听）时走 `MakeEmpty` **移除原型机**、回到收胡萝卜状态。[供品](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L216-L245)、[拆原型机](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L247-L271)、[原型机](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L190-L198)、[树](../../../raw/current/scripts/tuning.lua#L1359-L1361)
3. **配方层**：`Recipe2("yotr_token", {Ingredient("goldnugget", 1)}, TECH.RABBITOFFERING_THREE, {nounlock=true, actionstr="PERDOFFERING"})`——1 金块在神龛原型机处兑换一枚，与同树的幸运金块供品共用 PERDOFFERING 动作口径。[配方](../../../raw/current/scripts/recipes.lua#L1125)、[科技](../../../raw/current/scripts/constants.lua#L1279)

拳击兔人只在 YOTR 活动期间从神龛生成（[CheckForSpawn 门禁](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L169)）。活动结束后：**既有且仍有供品、保持原型机的神龛可继续兑换**（活动门禁不覆盖代币配方）；供品一旦失去，原型机即被拆、铸造随之不可见（见下）。

## 消费流向

[[reference/prefabs/cozy-bunnyman#挑战手套与抵达|舒适的兔人]]的 `trader` 按标签收代币（[验收](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L43-L50)），但接受前还有一道**忙碌预检**：`AbleToAcceptItem` 在兔人已绑定竞技场（entitytracker `arena`）、记有枕头大战位置、参与/观战小游戏或神龛比赛进行中时直接拒绝（BUSY）——代币不离开玩家，走不到下文的退款（[预检](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L54-L73)）。

预检通过后 `trader` 收下代币（`deleteitemonaccept = false` 是该 prefab 的显式覆写（[覆写](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L579)），代币先进兔人物品栏（[false 分支](../../../raw/current/scripts/components/trader.lua#L143-L153)）——组件默认是 `true` 即收下即销毁（[默认值](../../../raw/current/scripts/components/trader.lua#L28)；`moonstorm_static` 未覆写走默认，[trader 挂载](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L232)）。接受后的流向（[OnGetItemFromPlayer](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L104-L124)）：

- 兜底：身上仍有 `arena` 绑定 → 代币退回玩家（`GiveItem`）＋拒绝台词；
- `GetNextArena` 找到场地 → 推 `gotyotrtoken`＋`needspillow = true`＋`TrackEntity("arena", …)`，代币被兔人收下——`gotyotrtoken` 只是进 SG 的 `gottoken` 态（[SG 接线](../../../raw/current/scripts/stategraphs/SGcozy_bunnyman.lua#L112-L116)）并完成上述准备，**实际开赛由竞技场侧的 `pillowfight_startgame` 事件另行接线**（[开赛回调](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L363-L369)、[监听](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L604-L607)）；
- 竞技场表为空（`TheWorld.yotr_fightrings` 无项或不存在）→ 代币退回玩家，给 `COZY_RABBIT_NOARENA` 拒绝台词。

小游戏结束后由 `OnSetupPrizes` 把奖品装进 `redpouch_yotr` 奖袋（奖品类型/数量来自小游戏数据，非代币本身）→ 兔人持有待领取（[奖袋](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L328-L351)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`stackable`／`tradable`／`inspectable`／`inventoryitem` | 40 叠；`goldvalue` 未设＝0，猪王不收 | 仅主模拟；不可燃、无 hauntable | [[reference/components/stackable]]、[[reference/components/tradable]]；[组件段](../../../raw/current/scripts/prefabs/yotr_token.lua#L31-L37) |
| 关联 Prefab：`yotr_rabbitshrine` | 铸造点（供奉胡萝卜 → 原型机 → PERDOFFERING 配方） | 建造受 YOTR 活动门禁 | 无独立 Wiki 页（同树供品见 [[reference/prefabs/yotr-food]]）；[MakePrototyper](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L190-L197) |
| 关联 Prefab：`cozy_bunnyman` | 唯一消费者；按 `yotr_token` 标签收 | YOTR 活动期间由神龛生成 | [[reference/prefabs/cozy-bunnyman|舒适的兔人]]；[验收](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L43-L50) |
| 关联 Prefab：`yotr_fightring` 系 | 代币间接目标：兔人绑定的竞技场/枕头大战 | 世界组件登记 `TheWorld.yotr_fightrings` | 火把见 [[reference/prefabs/yotr_fightring_torch]]；玩法本体 Wiki 待建 |
| 关联 Prefab：`redpouch_yotr` | 通关奖品袋（名称 override 回 `redpouch`） | 兔人赛后持有 | Wiki 待建；[定义](../../../raw/current/scripts/prefabs/bundle.lua#L479-L485) |
| API／数据：`renewable` 标签 | 森林资源再生统计把它算作可再生占位（`RENEW_ONEOF_TAGS`） | 构造即挂 | 无独立 Wiki 页；[消费](../../../raw/current/scripts/components/forestresourcespawner.lua#L102-L103) |
| 资源：`anim/yotr_token.zip` | bank/build `yotr_token`，动画 `idle` | 单注册 | [声明](../../../raw/current/scripts/prefabs/yotr_token.lua#L1-L4)、[设置](../../../raw/current/scripts/prefabs/yotr_token.lua#L15-L17) |

## 常见陷阱与限制

- **页面名勘误**：派发单工作名"兔年纪念币"，官方实显为 `YOTR_TOKEN`＝"Glove of Challenge"／**挑战手套**（`msgctxt "STRINGS.NAMES.YOTR_TOKEN"`），按实显命名。[po](../../../raw/current/scripts/languages/chinese_s.po#L355955-L355957)
- **"神龛在场就能铸"不完整，"供奉过"也不够**：原型机跟随**当前供品**——供奉胡萝卜（`SetOffering`）才挂 `prototyper`；供品被移除或腐烂即走 `MakeEmpty` 拆掉原型机、回到收胡萝卜状态。空神龛或失去供品后配方都不可见。[供品触发](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L216-L245)、[拆原型机](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L247-L271)
- **活动结束后代币失去主要去处，但兑换不一定断**：`cozy_bunnyman` 只在 YOTR 活动期间从神龛生成（`CheckForSpawn` 活动门禁），活动结束或神龛不在时兔人推 `gobacktocave` 离场；兔人被绑定竞技场/游戏进行中在**预检**就拒收（代币不动，见消费流向）。活动门禁不覆盖代币配方——既有且仍有供品、保持原型机的神龛可继续兑换；供品失去则原型机被拆、铸造随之不可见。常变死库存的是"活动结束＋兔人离场"的组合。[生成门禁](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L169)、[离场](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L111-L124)、[预检拒收](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L54-L73)
- **不是猪王货币**：`tradable.goldvalue` 默认 0，猪王只收 `goldvalue > 0`（或万圣节糖果值/pig_token），代币换不到金。[猪王验收](../../../raw/current/scripts/prefabs/pigking.lua#L604-L605)
- **红鞭炮（firecrackers）与代币不同层、无交互**：鞭炮走 PERDOFFERING 供品树口径——配方 `TECH.PERDOFFERING_ONE`＋`lucky_goldnugget`×1（[鞭炮配方](../../../raw/current/scripts/recipes.lua#L1189)），与代币的 `TECH.RABBITOFFERING_THREE`（[代币配方](../../../raw/current/scripts/recipes.lua#L1125)）不同层，YOTR 门禁链（`TECH.YOTR`→神龛→`RABBITOFFERING_THREE`）不门禁鞭炮；两个 prefab 在 scripts 内无引用关系。鞭炮口径见 [[reference/prefabs/explosives]]（其摘要作"配方锁农历新年神龛"）。

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `yotr_token.lua` 全文、`yotr_rabbitshrine.lua` 的供品/原型机/生成门禁段、`cozy_bunnyman.lua` 的验收与消费段、`trader.lua` 接收默认、`pigking.lua` 验收条件、`simutil.lua` ApplySpecialEvent、配方与科技常量、po 名称键；代币无配方外生成点按全 scripts 检索确认（仅神龛 `prefabs` 声明与配方）。未覆盖：枕头大战小游戏的完整流程、幸运金块获取、多语言名称。
- 2026-11-14 内部检视（RV3）修订：R5 `deleteitemonaccept = false` 归因改 `cozy_bunnyman.lua#L579` 显式覆写（原误标"组件默认"；`trader.lua#L143-L153` 保留为 false 时入栏的行为证据），并对照组件默认 `true`（`moonstorm_static` 未覆写，上交即销毁）；R6 红鞭炮归属改 PERDOFFERING 供品树口径（`recipes.lua#L1185`），与代币 `RABBITOFFERING_THREE`（L1121）不同层、prefab 级无引用（双向 grep 复核）。
- 游戏运行：未运行。
- 结构检查：未执行（待主代理验收时按需运行）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
