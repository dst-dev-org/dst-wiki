---
title: "幸运马蹄铁（horseshoe）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "发条骑士之年（YOTH）活动幸运值物品：镀金骑士死亡掉落（必掉＋10% 第二枚）；放入背包后按堆叠×基础幸运 0.05（穿镀金骑士两件套 0.10、活动期 ×3）向持有者的 luckuser 挂幸运源，抬高全游戏 TryLuckRoll 掷点概率；不可交易、落水即沉。"
aliases: ["horseshoe", "幸运马蹄铁", "Lucky Horseshoe", "马蹄铁", "幸运值物品", "luckyitem"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/horseshoe.lua", "components/luckitem.lua", "components/luckuser.lua", "componentutil.lua", "prefabs/knight.lua", "components/yoth_knightmanager.lua", "prefabs/hats.lua", "widgets/itemtile.lua", "prefabs/pigking.lua", "prefabs/mound.lua", "prefabs/oasislake.lua", "componentactions.lua", "components/inventoryitem.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 幸运马蹄铁（horseshoe）

## 快速判断

- 职责与适用：YOTH（`SPECIAL_EVENTS.YOTH`＝"year_of_the_knight"，官方实显**发条骑士之年**）活动的幸运值物品。幸运系统（`luckitem`→`luckuser`→`TryLuckRoll`）是通用机制——做"幸运源物品"参照本页的 `SetLuck(fn)`＋堆叠倍率接线。[工厂](../../../raw/current/scripts/prefabs/horseshoe.lua#L31-L72)
- 优先使用：查幸运值怎么算读[幸运值链](#幸运值链)；查怎么获得读[关联机制导航](#关联机制导航)镀金骑士条目；查幸运影响哪些掷点看 `LuckFormulas`（[componentutil.lua#L2129-L2224](../../../raw/current/scripts/componentutil.lua#L2129-L2224)）。
- 重要副作用：无 `tradable` 组件——猪王根本不出 GIVE 选项（GIVE 仅对带 `tradable` 组件的物品入列）；`inventoryitem:SetSinks(true)` 且无浮水组件，落海即沉；`luckyitem` 标签驱动物品栏幸运特效。[标签](../../../raw/current/scripts/prefabs/horseshoe.lua#L46-L46)、[沉水设置](../../../raw/current/scripts/prefabs/horseshoe.lua#L55-L56)
- 修改边界：骑士随从战斗 AI、公主面具玩法、幸运公式族全集不展开。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `horseshoe` | `fn`：公共端实体＋`MakeInventoryPhysics`＋bank/build `horseshoe`＋`luckyitem` 标签（无 SoundEmitter）→ 主模拟 `inspectable`＋`inventoryitem`（`SetSinks(true)`）＋`stackable`（`STACK_SIZE_LARGEITEM`＝10）＋`luckitem`（`SetLuck(GetLuckFn)`）＋`MakeHauntableLaunch`＋闪光循环 | 单注册、无变体；无 `tradable`/`bait`/燃值；闪光任务 4–9 秒重播 `sparkle`，休眠即停、唤醒重启（[DoShine](../../../raw/current/scripts/prefabs/horseshoe.lua#L6-L21)、[OnEntityWake](../../../raw/current/scripts/prefabs/horseshoe.lua#L17-L21)）。[工厂](../../../raw/current/scripts/prefabs/horseshoe.lua#L31-L72)、[注册](../../../raw/current/scripts/prefabs/horseshoe.lua#L72-L72) |

名称经简中 .po `msgctxt "STRINGS.NAMES.HORSESHOE"` 核验＝**幸运马蹄铁**（msgid "Lucky Horseshoe"，[po](../../../raw/current/scripts/languages/chinese_s.po#L346725-L346727)）。派发单工作名"马蹄铁"漏掉"幸运"前缀，页面按实显命名（文件名维持 horseshoe.md）。

## 幸运值链

1. **物品层**：`GetLuckFn(inst, owner)`（[horseshoe.lua#L23-L29](../../../raw/current/scripts/prefabs/horseshoe.lua#L23-L29)）＝（戴镀金骑士两件套（`EntityHasSetBonus(owner, EQUIPMENTSETNAMES.YOTH_KNIGHT)`：头盔 `yoth_knighthat`＋胸甲 `armor_yoth_knight` 同槽齐备，[componentutil.lua#L2021-L2036](../../../raw/current/scripts/componentutil.lua#L2021-L2036)）? 0.10 : 0.05）×（YOTH 活动期 ? 3 : 1）（[键值](../../../raw/current/scripts/tuning.lua#L9337-L9339)）。
2. **堆叠倍率**：`luckitem` 每次堆叠/换主变动都把 `GetLuck() × 堆叠数` 写入持有者（`GetGrandOwner`，背包/容器内也算）`luckuser` 的幸运源（[luckitem.lua#L39-L53](../../../raw/current/scripts/components/luckitem.lua#L39-L53)）——活动 ×3 已含在 `GetLuck()` 的每件值里，再乘堆叠：满叠 10 枚基础幸运 0.5、活动期 1.5。
3. **持有者层**：`luckuser` 是**加法**源修饰表（[luckuser.lua#L20-L31](../../../raw/current/scripts/components/luckuser.lua#L20-L31)）；负幸运（其他源）另有狗群仇恨惩罚，正幸运只抬概率。
4. **掷点层**：游戏各处 `TryLuckRoll(inst, chance, formula)` 以 `math.random() ≤ 有效概率` 判定，有效概率由公式把幸运换算成倍率（[componentutil.lua#L2237-L2247](../../../raw/current/scripts/componentutil.lua#L2237-L2247)）。最常用的 `LuckFormulas.LootDropperChance = CommonChanceLuckHyperbolic(3, 6, 3)`：倍率＝`3 − 6/(6 + (幸运 − 3))`（幸运>0 时，[实现](../../../raw/current/scripts/componentutil.lua#L2092-L2096)）——0.05 → ×1.03，满叠 0.5 → ×1.29，活动期满叠 1.5 → ×1.67；倍率随幸运单调上升、渐近趋近 ×3 但达不到（幸运=3→×2.00、6→×2.33、9→×2.50）。

消费端举例（均为 `LootDropperChance` 公式）：绿洲钓湿袋基率 0.6（[oasislake.lua#L195-L197](../../../raw/current/scripts/prefabs/oasislake.lua#L195-L197)）、坟墓出食谱卡（[mound.lua#L84-L84](../../../raw/current/scripts/prefabs/mound.lua#L84-L84)）、猪王交易投南瓜炸弹与雕刻南瓜（[pigking.lua#L113-L125](../../../raw/current/scripts/prefabs/pigking.lua#L113-L125)）。**幸运只影响走 `TryLuckRoll` 的掷点**，不是全局掉落率乘数；权重表抽取（风滚草、湿袋内物品等）不走幸运。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`luckitem`／`luckuser` | 幸运源物品→玩家加法幸运；`stacksizechange`/`equipped`/`unequipped`/`updateownerluck` 事件刷新 | 物品在玩家物品栏（含容器）即生效；horseshoe 无 `equippable`，永远走 `GetLuck` 分支 | [[reference/components/inventoryitem]]（源码 [luckitem.lua](../../../raw/current/scripts/components/luckitem.lua)、[luckuser.lua](../../../raw/current/scripts/components/luckuser.lua)） |
| 关联 Prefab：`knight_yoth`（镀金骑士） | **唯一生成点**：死亡掉落表 `knight_gilded`＝齿轮×2（1.0）＋`redpouch_yoth`（1.0，内裹 4 幸运金块）＋**horseshoe（1.0）＋horseshoe（0.10）**＋`yoth_lance`（0.25）；四骑同出时最后一名补掉头盔＋胸甲 | 骑士是 YOTH 活动物：由公主面具（`mask_princesshat`，YOTH 门禁）佩戴者经 `petleash` 召唤 4 名随从（`YOTH_HORSE_NAMES`），`yoth_knightmanager` 管冷却与生成 | Wiki 待建（knight_yoth/YOTH 活动）；[掉落表](../../../raw/current/scripts/prefabs/knight.lua#L72-L80)、[最后一骑补掉](../../../raw/current/scripts/prefabs/knight.lua#L262-L288)、[召唤](../../../raw/current/scripts/components/yoth_knightmanager.lua#L81-L110)、[面具 petleash](../../../raw/current/scripts/prefabs/hats.lua#L6422-L6425) |
| API／事件：YOTH 活动门禁 | 幸运 ×3 与骑士生成都要求 `IsSpecialEventActive(SPECIAL_EVENTS.YOTH)`；活动常量 `YOTH = "year_of_the_knight"` | 活动开启方式归活动系统（[constants.lua#L856](../../../raw/current/scripts/constants.lua#L856)、[实显名](../../../raw/current/scripts/languages/chinese_s.po#L434085-L434087)） | [事件常量](../../../raw/current/scripts/constants.lua#L841-L857) |
| 标签：`luckyitem` | 物品栏格子按 `playluckyfx` 播幸运特效 | 客户端 HUD；同族 `unluckyitem` 为负幸运鱼 | Wiki 待建（itemtile）；[消费](../../../raw/current/scripts/widgets/itemtile.lua#L922-L924) |
| 资源：`anim/horseshoe.zip` | bank/build `horseshoe`，动画 `idle`＋`sparkle` | 单资源 | [声明](../../../raw/current/scripts/prefabs/horseshoe.lua#L1-L4) |

## 常见陷阱与限制

- **套装条件是"头盔＋身体"两件齐**：`EntityHasSetBonus` 要求 HEAD 与 BODY 两槽都带同名 `setbonus`——只戴头盔或只穿胸甲都拿不到 0.10 档。[双槽判定](../../../raw/current/scripts/componentutil.lua#L2021-L2036)
- **幸运 ≠ 全局掉落加成**：只改 `TryLuckRoll` 掷点（且按公式换算，不是 ×(1+幸运)）；把 0.05 当"+5% 一切掉落"会错。活动期 ×3 乘在**物品层每件幸运值**上（[GetLuckFn](../../../raw/current/scripts/prefabs/horseshoe.lua#L23-L29)），对任何走 `TryLuckRoll` 的掷点生效——各公式再自行换算，不限单一公式。[掷点层](../../../raw/current/scripts/componentutil.lua#L2237-L2247)
- **堆叠即乘区、分格不加总**：每个堆叠实体按「每件幸运 × 堆叠数」贡献一个独立幸运源，`luckuser` 按源**加法**汇总（[luckitem.lua 逐堆写入 L39-L53](../../../raw/current/scripts/components/luckitem.lua#L39-L53)、[luckuser.lua 加法源 L3-L17](../../../raw/current/scripts/components/luckuser.lua#L3-L17)、[SetLuckSource L38-L50](../../../raw/current/scripts/components/luckuser.lua#L38-L50)）——`5+5` 两叠合计 0.5 与 `10` 一叠相同；分格不产生额外总量、也不损失总量；换主人/拆叠都会触发重算。[堆叠监听](../../../raw/current/scripts/components/luckitem.lua#L25-L28)
- **离场即沉底**：无 `floater` 组件＋`SetSinks(true)`，扔进海里直接沉没不漂回岸——比多数杂件（浮水）更难回收。[sink 判定](../../../raw/current/scripts/components/inventoryitem.lua#L538-L546)
- **猪王不收、作祟不摔碎**：无 `tradable` 组件故无 GIVE 选项（[动作入列 tradable 键](../../../raw/current/scripts/componentactions.lua#L1869-L1877)）；`MakeHauntableLaunch` 只弹飞。

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `horseshoe.lua` 全文（72 行）、`luckitem.lua`/`luckuser.lua` 全文、`componentutil.lua` 幸运公式与掷点段、`EntityHasSetBonus`、`knight.lua` 镀金骑士掉落与补掉段、`yoth_knightmanager.lua` 召唤段、`hats.lua` 公主面具 petleash/setbonus 段、`itemtile.lua` 标签消费行、`trader.lua`/`componentactions.lua` GIVE 入列、`constants.lua`/`tuning.lua` 键值、po 名称键；`horseshoe` 全 scripts 反查生成点（仅 knight_gilded 掉落表）。未覆盖：骑士战斗 AI 全文、公主面具获取链、幸运公式族其余 40+ 公式、闪光的资产细节。
- 游戏运行：未运行。数值均为源码值。
- 结构检查：未执行（待主代理验收时按需运行）。

相关：[[reference/prefabs/pig-currency|猪王货币（tradable 主章节）]]、[[reference/prefabs/trinkets|奇珍杂件族]]、[[reference/prefabs/basic-mineral-materials|幸运金块（redpouch_yoth 内容物）]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|Prefab 索引]]。
