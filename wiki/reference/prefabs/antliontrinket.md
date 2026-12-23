---
title: "沙滩玩具（antliontrinket）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "蚁狮主题杂件：金价仅 1 但 rocktribute 9（全游戏第三高，仅次于 vault 守卫件 18 与热石 12），上贡蚁狮固定换城镇传送门与蚁狮帽两蓝图；来源为蚁狮 Boss 随机掉落与湿袋（会做沙帽时权重翻 20 倍）。"
aliases: ["antliontrinket", "沙滩玩具", "Beach Toy", "蚁狮贡品", "蚁狮玩具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/antliontrinket.lua", "components/lootdropper.lua", "prefabs/antlion.lua", "actions.lua", "prefabs/bundle.lua", "prefabs/pigking.lua", "prefabs/oasislake.lua", "brains/molebrain.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 沙滩玩具（antliontrinket）

## 快速判断

- 职责与适用：蚁狮主题的可堆叠杂件（砂桶＋铲子造型，官方名 `STRINGS.NAMES.ANTLIONTRINKET`＝"Beach Toy"／**沙滩玩具**）。它不是金币高值品——设计重心在**上贡链**：`rocktribute = 9`，位列全游戏第三（vault 守卫件 18、热石 12 之后；热铃 6、切石 3 更低；[vault 件贡值](../../../raw/current/scripts/tuning.lua#L9580-L9581)），上贡蚁狮必得专属蓝图对。[工厂](../../../raw/current/scripts/prefabs/antliontrinket.lua#L6-L44)
- 优先使用：查"给蚁狮送什么最划算"读本页[上贡与获取](#上贡与获取)；换金结算与猪王链走主章节 [[reference/prefabs/pig-currency]]；上贡链主章节在 [[reference/prefabs/townportaltalisman]]。
- 重要副作用：金价 1（`TUNING.GOLD_VALUES.ANTLION`）——猪王只吐 1 枚金块；带 `molebait` 标签但无 `bait` 组件——鼹鼠自动选饵还要求 `IsMoleBait`（`bait` 组件或 `bell` 标签），本件不进该链；作祟弹飞（`MakeHauntableLaunch`，无摔碎分支）。[tradable](../../../raw/current/scripts/prefabs/antliontrinket.lua#L34-L36)
- 修改边界：蚁狮怒气/地陷机制、蚁狮帽与传送门蓝图内容、鼹鼠 AI 不展开。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `antliontrinket` | `fn`：公共端实体＋`MakeInventoryPhysics`＋bank/build `antliontrinket`（动画 `1`）＋`molebait` 标签＋`MakeInventoryFloatable(inst, "med", nil, 0.65)` → 主模拟 `inspectable`＋`inventoryitem`＋`tradable`（goldvalue＝`TUNING.GOLD_VALUES.ANTLION`＝1、rocktribute＝9）＋`stackable`（40）＋`MakeHauntableLaunch` | 单注册、无变体；无 `bait` 组件（不能给陷阱挂诱饵）、也没有 `oceanfishingtackle`（不能装上海钓竿——海钓配件是另一套接口，杂件族里只有 8/17 号有）；只有 `molebait` 标签——鼹鼠自动选饵同时要求 `molebait` 与 `IsMoleBait`（`bait` 组件或 `bell`），本件匹配不到；无 `tradefor`、无万圣糖果值。[工厂](../../../raw/current/scripts/prefabs/antliontrinket.lua#L6-L44)、[注册](../../../raw/current/scripts/prefabs/antliontrinket.lua#L46-L46) |

名称经简中 .po `msgctxt "STRINGS.NAMES.ANTLIONTRINKET"` 核验＝**沙滩玩具**（[po](../../../raw/current/scripts/languages/chinese_s.po#L341430-L341432)）。派发单工作名"蚁狮贡品"非官方实显，页面按实显命名（文件名维持 antliontrinket.md）。

## 上贡与获取

**上贡链（消费端）**：蚁狮 `trader` 收 `rocktribute > 0` 的物品（[AcceptTest](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119)）。收到 `antliontrinket` 时按 prefab 特判，谢礼固定为**两蓝图** `townportal_blueprint`＋`antlionhat_blueprint`（[特判](../../../raw/current/scripts/prefabs/antlion.lua#L136-L136)），不走 `goldvalue>0 → 沙之石` 的普通分支；贡值 9 × `ANTLION_TRIBUTE_TO_RAGE_TIME`（1/3 天）＝一次上贡延长蚁狮怒气计时 3 天，上限 6 天（[结算](../../../raw/current/scripts/prefabs/antlion.lua#L141-L148)、[tuning.lua#L3331-L3333](../../../raw/current/scripts/tuning.lua#L3331-L3333)）。沙之石谢礼分支的完整口径见 [[reference/prefabs/townportaltalisman]]。

**获取路径（生成端）**：

| 来源 | 条件与权重 | 证据 |
|---|---|---|
| 蚁狮 Boss 随机掉落 | 掉落池 `trinket_1/3/8/9` 权重 2、`antliontrinket` 权重 1（合计 9），`numrandomloot`＝2——**每次抽取**玩具 1/9 ≈ 11%，两次同池不移除，整次至少一件＝`1−(8/9)²`＝**17/81 ≈ 21%** | [池](../../../raw/current/scripts/prefabs/antlion.lua#L475-L480)、[逐抽](../../../raw/current/scripts/components/lootdropper.lua#L193-L199)、[抽池不消耗](../../../raw/current/scripts/components/lootdropper.lua#L99-L112) |
| 湿袋（wetpouch） | 开袋单次加权抽 1 项；同池还有 trinket_1/3/8/9（权重 1）、cotl_trinket（1）、`blueprint`（0.5）、`trinket_26`（0.1）。玩具权重：无 `builder` 时与蓝图同为 0.1；有 `builder` 时互补翻转——不会 `deserthat` 则蓝图 2／玩具 0.1，已会则玩具 2／蓝图 0.1（"权重 2"是同池相对权重，非保底） | [表](../../../raw/current/scripts/prefabs/bundle.lua#L611-L642)、[翻转](../../../raw/current/scripts/prefabs/bundle.lua#L621-L624) |

湿袋本身来自绿洲钓鱼（`TryLuckRoll` 基率 0.6，幸运值加成），见 [[reference/prefabs/trinkets#获取与入栏路径|杂件获取路径]]；上表两项是全 scripts 内仅有的 `antliontrinket` 生成点。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`tradable` | 金价 1 → 猪王 `cointoss` 吐 1 枚 `goldnugget`；上贡侧 rocktribute 9 见上节 | 主模拟；换金链主章节 | [[reference/prefabs/pig-currency]]；[吐金循环](../../../raw/current/scripts/prefabs/pigking.lua#L74-L78) |
| 关联 Prefab：`antlion` | 上贡接收方（蓝图特判）与掉落来源 | 上贡需蚁狮当前无谢礼待领且未进战（[AcceptTest](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119)）；怒气机制归其页（Wiki 待建） | [工厂注册](../../../raw/current/scripts/prefabs/antlion.lua#L507-L507) |
| 关联 Prefab：`townportal_blueprint`／`antlionhat_blueprint` | 上贡谢礼两蓝图 | 学习后解锁传送门与蚁狮帽配方 | 蓝图机制见 [[reference/prefabs/cannonball#关联机制导航|蓝图规则参照]]；蓝图本体见 [[reference/prefabs/blueprints|蓝图与建造计划]] |
| 关联 Prefab：`wetpouch`（起皱的包裹） | 次要来源容器 | 绿洲钓鱼获得；开袋抽 1 项 | [[reference/prefabs/trinkets#获取与入栏路径]]；[注册](../../../raw/current/scripts/prefabs/bundle.lua#L698-L698) |
| 标签：`molebait` | 实体带该标签但不进鼹鼠自动选饵链：`molebrain` 的 `FindEntity` 还要 `IsMoleBait`（`bait` 组件或 `bell` 标签） | 三条接线都不命中：陷阱诱饵要 `bait` 组件（`Trap:SetBait` 绑定）、鼹鼠选饵要 `IsMoleBait`、海钓配件要 `oceanfishingtackle`，本件都没有 | Wiki 待建（mole）；[选饵条件](../../../raw/current/scripts/brains/molebrain.lua#L56-L73)、[动作](../../../raw/current/scripts/actions.lua#L3733-L3739) |
| 关联 Prefab：cotl-trinket | 另一件联动上贡件：金价 8／贡值 6，上贡蚁狮固定换三蓝图（本页换两蓝图） | —| [[reference/prefabs/cotl-trinket]] |
| 资源：`anim/antliontrinket.zip` | bank/build `antliontrinket`，动画 `1` | 单资源 | [声明](../../../raw/current/scripts/prefabs/antliontrinket.lua#L1-L4) |

## 常见陷阱与限制

- **"金价高＝贡值高"不成立**：本件金价 1（换金最差档）但贡值 9（换怒气属最高梯队）；两套数值独立（[金价](../../../raw/current/scripts/tuning.lua#L1959)、[贡值](../../../raw/current/scripts/prefabs/antliontrinket.lua#L36-L36)），别互相推导。对比：trinkets 族贡值＝`ceil(金价/3)`（向上取整，1–3——金价 7 的 9 号、8 的 8/24 号、9 的 26 号都出 3）；红眼冠贡值 6 是独立文件直设值（[cotl_trinket.lua L35-L37](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L35-L37)），不走该折算（按该式金价 8 只给 3）。
- **谢礼不是沙之石**：普通 `goldvalue>0` 贡品换沙之石，`antliontrinket` 被 prefab 特判截走换两蓝图——即使金价 1>0 也轮不到沙之石分支。[特判先行](../../../raw/current/scripts/prefabs/antlion.lua#L134-L139)
- **湿袋权重随配方状态翻转**：有 `builder` 时不会 `deserthat` 则蓝图权重 2、学会后玩具权重 2——"权重 2"只是相对同池其他候选的主次，开袋仍单次加权抽 1 项；无 `builder`（如脚本开袋）两者同为 0.1。"湿袋稳定出玩具"或"永远只出蓝图"都是错的。[互补权重](../../../raw/current/scripts/prefabs/bundle.lua#L621-L624)
- **作祟只弹飞**：`MakeHauntableLaunch` 无摔碎分支；杂件族的 `MakeHauntableLaunchAndSmash` 也注册同一个抛飞回调（见 [[reference/prefabs/trinkets#常见陷阱与限制|杂件陷阱]]）。[工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1102)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本物品使用普通抛飞回调，杂件的 LaunchAndSmash 复用同一回调，不砸碎。仅静态核对，未实机测试。
- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `antliontrinket.lua` 全文（46 行）、`antlion.lua` 上贡/掉落/谢礼段、`bundle.lua` 湿袋 loot 表与蓝图联动段、`pigking.lua` 吐金段、`tuning.lua` ANTLION 金价与怒气时长、`lootdropper.lua` 逐抽段、`trap.lua` 诱饵接口与 `actions.lua` `BAIT`/`STEALMOLEBAIT`、`oasislake.lua` 湿袋来源行、po 名称键；`antliontrinket` 全 scripts 反查确认生成点仅蚁狮掉落池＋湿袋两处；`tradable.rocktribute` 赋值全集按全 scripts 检索排序：18（vault 守卫件）＞12（热石 heatrock）＞9（本件）＞6（热铃 dumbbell_heat、cotl_trinket）＞3（切石）＞1（蛋/石块/精炼尘）。
- 未覆盖：蚁狮 Boss 战与怒气机制全文、两蓝图配方内容、鼹鼠交互细节、湿袋在脚本侧的直接开袋路径。
- 游戏运行：未运行。数值均为源码值。

相关：[[reference/prefabs/townportaltalisman|沙之石（上贡链主章节）]]、[[reference/prefabs/trinkets|奇珍杂件族（同掉落池）]]、[[reference/prefabs/pig-currency|猪王货币（tradable 主章节）]]。

返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|Prefab 索引]]。
