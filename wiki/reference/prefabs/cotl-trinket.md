---
title: "红眼冠（cotl_trinket）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "Cult of the Lamb（羔羊教团）联动杂件：无活动门禁的常驻内容，金价 8、贡值 6，上贡蚁狮固定换砖地板/黄金地板/咩咩雕像三蓝图；唯一常规来源是绿洲钓鱼湿袋。"
aliases: ["cotl_trinket", "红眼冠", "Red Crown", "羔羊教团杂件", "COTL 玩具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cotl_trinket.lua", "prefabs/antlion.lua", "prefabs/bundle.lua", "prefabs/pigking.lua", "prefabs/oasislake.lua", "brains/molebrain.lua", "constants.lua", "strings.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 红眼冠（cotl_trinket）

## 快速判断

- 职责与适用：Cult of the Lamb 联动主题杂件（官方名 `STRINGS.NAMES.COTL_TRINKET`＝"Red Crown"／**红眼冠**，即联动作品中的红冠）。联动内容在当前版本为**常驻**——自身与关联 Prefab（`cotl_tabernacle` 咩咩雕像、COTL 地板）均无 `IsSpecialEventActive` 门禁，也没有对应 `SPECIAL_EVENTS` 常量（[constants.lua#L841-L857](../../../raw/current/scripts/constants.lua#L841-L857) 无 COTL 项）。[工厂](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L6-L45)
- 优先使用：查"联动杂件怎么接线"参照本页＋[[reference/prefabs/antliontrinket]] 的同构写法；换金链走 [[reference/prefabs/pig-currency]]；上贡链主章节 [[reference/prefabs/townportaltalisman]]。
- 重要副作用：金价 8（`TUNING.GOLD_VALUES.COTL_TRINKET`）、贡值 6（上贡蚁狮固定换三张 COTL 蓝图）；带 `molebait` 标签；作祟弹飞。[tradable](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L35-L37)
- 修改边界：咩咩雕像升级链（`cotl_tabernacle`）与 COTL 地板机制不展开。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cotl_trinket` | `fn`：公共端实体＋`MakeInventoryPhysics`＋bank/build `cotl_trinket`（动画 `1`）＋`molebait` 标签＋`MakeInventoryFloatable(inst, "med", nil, 0.65)` → 主模拟 `scrapbook_anim`＋`inspectable`＋`inventoryitem`＋`tradable`（goldvalue 8、rocktribute 6）＋`stackable`（40）＋`MakeHauntableLaunch` | 单注册、无变体；无 `bait`、无 `tradefor`、无糖果值。与杂件族不同：`scrapbook_anim` 在主模拟段才设置（[cotl_trinket.lua#L30](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L30-L30)），客户端实体不带。[工厂](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L6-L45)、[注册](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L47-L47) |

名称经简中 .po `msgctxt "STRINGS.NAMES.COTL_TRINKET"` 核验＝**红眼冠**（[po](../../../raw/current/scripts/languages/chinese_s.po#L344520-L344522)）。派发单工作名"猫年幸运饰品"与实显不符（见[陷阱](#常见陷阱与限制)），页面按实显命名（文件名维持 cotl-trinket.md）。

## 上贡与获取

**上贡链（消费端）**：蚁狮收 `rocktribute > 0` 物品时按 prefab 特判——`cotl_trinket` 的谢礼固定为**三蓝图** `turf_cotl_brick_blueprint`（砖地板）、`turf_cotl_gold_blueprint`（黄金地板）、`cotl_tabernacle_level1_blueprint`（低微咩咩雕像）（[特判](../../../raw/current/scripts/prefabs/antlion.lua#L136-L139)）；贡值 6 为独立文件直设（[cotl_trinket.lua#L37](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L37)），不按杂件族的 `ceil(金价/3)` 折算（该式对本件金价 8 只给 3，族内口径见 [[reference/prefabs/trinkets#注册与构造|奇珍杂件]]），贡值 6 × 1/3 天＝延长怒气计时 2 天，上限 6 天（[结算](../../../raw/current/scripts/prefabs/antlion.lua#L141-L148)）。蓝图名经 po 核验：`TURF_COTL_BRICK`＝砖地板（[po](../../../raw/current/scripts/languages/chinese_s.po#L353705-L353707)）、`COTL_TABERNACLE_LEVEL1`＝低微咩咩雕像（[po](../../../raw/current/scripts/languages/chinese_s.po#L344504-L344507)）。

**获取路径（生成端）**：全 scripts 内仅一处——湿袋 `wetpouch` 权重表固定含 `cotl_trinket = 1`（与 trinket_1/3/8/9 同权重，[表](../../../raw/current/scripts/prefabs/bundle.lua#L611-L624)），开袋抽 1 项；湿袋来自绿洲钓鱼（`TryLuckRoll` 基率 0.6，幸运加成，[oasislake.lua#L195-L197](../../../raw/current/scripts/prefabs/oasislake.lua#L195-L197)）。湿袋条目**不受任何活动门禁**、也**不参与冬季盛宴换挂饰**（换挂饰分支只针对 `trinket` 前缀，[bundle.lua#L644-L646](../../../raw/current/scripts/prefabs/bundle.lua#L644-L646)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`tradable` | 金价 8 → 猪王吐 8 枚 `goldnugget`；上贡侧见上节 | 主模拟；换金链主章节 | [[reference/prefabs/pig-currency]]；[吐金循环](../../../raw/current/scripts/prefabs/pigking.lua#L74-L78) |
| 关联 Prefab：`antlion` | 上贡接收方（COTL 蓝图特判） | 需蚁狮无待领谢礼且未进战 | Wiki 待建；[特判](../../../raw/current/scripts/prefabs/antlion.lua#L136-L137) |
| 关联 Prefab：咩咩雕像 | 上贡蓝图 `cotl_tabernacle_level1_blueprint` 解锁低微咩咩雕像，施工两次依次升级为有所改进及完美无瑕咩咩雕像 | 常驻、无活动门禁 | [[reference/prefabs/cotl_tabernacle#蓝图与原位升阶|三阶段的蓝图与施工]]；[名键](../../../raw/current/scripts/strings.lua#L3925-L3927) |
| 关联 Prefab：`wetpouch` | 唯一常规来源容器 | 绿洲钓鱼；无活动门禁 | [[reference/prefabs/trinkets#获取与入栏路径]]；[注册](../../../raw/current/scripts/prefabs/bundle.lua#L698-L698) |
| 标签：`molebait` | 仅带该标签、无 `bait` 组件：鼹鼠自动选饵还要 `IsMoleBait`（`bait` 组件或 `bell`），本件不进该链 | 全局鼹鼠 AI | Wiki 待建（mole）；[选饵条件](../../../raw/current/scripts/brains/molebrain.lua#L56-L73) |
| 资源：`anim/cotl_trinket.zip` | bank/build `cotl_trinket`，动画 `1` | 单资源 | [声明](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L1-L4) |

## 常见陷阱与限制

- **COTL 不是年兽活动**：派发单工作名"猫年幸运饰品（Year of the CatLuck）"有误——`cotl_*` 前缀对应 **Cult of the Lamb（羔羊教团）联动**：奖励蓝图是咩咩雕像与 COTL 地板（po 实显"低微咩咩雕像"等），官方描述均指小羊（[描述串](../../../raw/current/scripts/strings.lua#L5702-L5703)）；scripts 无 "catluck" 字串、无 COTL 活动常量。写"活动限时获取"会错——本件无活动门禁，绿洲钓鱼常驻可得。
- **上贡谢礼是三蓝图**：prefab 特判优先于 `goldvalue>0 → 沙之石` 分支，金价 8 也换不到沙之石（对比 [[reference/prefabs/antliontrinket]] 换两蓝图）。[特判](../../../raw/current/scripts/prefabs/antlion.lua#L134-L139)
- **不是杂件族成员**：`cotl_trinket` 注册在独立文件、不在 `trinkets.lua` 的 `NUM_TRINKETS` 循环里（46 名单不含它），`PickRandomTrinket` 也不会抽到；只在湿袋权重表与蚁狮特判出现。[独立注册](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L47-L47)

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `cotl_trinket.lua` 全文（47 行）、`antlion.lua` 特判/结算段、`bundle.lua` 湿袋 loot 表与冬季换挂饰分支、`pigking.lua` 吐金段、`oasislake.lua` 湿袋来源行、`constants.lua` SPECIAL_EVENTS 表（否定断言：无 COTL 键）、`strings.lua`/po 名称键；`cotl_trinket` 全 scripts 反查生成点（antlion.lua 特判、bundle.lua 权重表两处，无 SpawnPrefab 生成）。未覆盖：咩咩雕像升级机制、COTL 地板配方、联动皮肤。
- 游戏运行：未运行。数值均为源码值。
- 结构检查：未执行（待主代理验收时按需运行）。

相关：[[reference/prefabs/antliontrinket|沙滩玩具（同构上贡件）]]、[[reference/prefabs/townportaltalisman|沙之石（上贡链主章节）]]、[[reference/prefabs/trinkets|奇珍杂件族]]、[[reference/prefabs/pig-currency|猪王货币]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|Prefab 索引]]。
