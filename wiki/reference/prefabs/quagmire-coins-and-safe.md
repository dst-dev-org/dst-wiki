---
title: "暴食货币、货币特效与保险箱"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "四种货币的交易配方和估价显示、饕餮的青睐的特效依赖，以及保险箱的布局、容器界面和锁住显示。"
aliases: ["quagmire_coin1", "quagmire_coin2", "quagmire_coin3", "quagmire_coin4", "quagmire_coin_fx", "quagmire_safe", "旧硬币", "蓝宝石徽章", "红色马克硬币", "饕餮的青睐", "保险箱", "锁住的保险箱", "暴食货币", "暴食保险箱"]
tags: [prefab, item, event, recipe, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_coins.lua", "prefabs/quagmire_safe.lua", "prefabs/quagmire.lua", "prefabs/quagmire_altar.lua", "standardcomponents.lua", "containers.lua", "components/container_replica.lua", "components/quagmire_recipeprices.lua", "componentactions.lua", "widgets/quagmire_notificationwidget.lua", "map/forest_map.lua", "map/static_layout.lua", "map/object_layout.lua", "map/static_layouts/events/quagmire_kitchen.lua", "mainfunctions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食货币、货币特效与保险箱

## 快速判断

- 旧硬币、蓝宝石徽章、红色马克硬币、饕餮的青睐是四个独立配方材料名。暴食世界用它们登记交易配方，祭坛文件声明四者为依赖。公开脚本的估价通知消费货币计数，实际献祭发放规则需事件包。[货币注册](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L70-L74) [配方](../../../raw/current/scripts/prefabs/quagmire.lua#L190-L207) [祭坛依赖](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L6-L12) [估价接收](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L147-L163)
- 四种货币共用构造，第 4 种将 `hasfx = true` 交主端且带 `quagmire_coin_fx` 依赖。FX 本身循环播放 `opal_loop`，实际生成或停播由主端扩展决定。[货币主端分界](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L28-L44) [FX 工厂与注册](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L46-L74)
- 保险箱有 3×3 容器布局；公共显示名回调按容器副本可开启状态切换“锁住的保险箱”。布局中有一处带 `isunlocked = true` 的保险箱记录，钥匙如何解锁、箱中有何物品仍需主端证据。[容器配置](../../../raw/current/scripts/containers.lua#L1209-L1237) [显示条件与主端接线](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L12-L45) [布局字段](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L341-L350)

## 注册与构造

`prefablist.lua` 分别加载 `quagmire_coins` 和 `quagmire_safe`。玩家可见简中名按原版 `STRINGS.NAMES` 键核验，币的 FX 沿用其注册名。[币加载文件](../../../raw/current/scripts/prefablist.lua#L976) [保险箱加载文件](../../../raw/current/scripts/prefablist.lua#L1009) [币译名](../../../raw/current/scripts/languages/chinese_s.po#L350245-L350262) [保险箱译名](../../../raw/current/scripts/languages/chinese_s.po#L350970-L350977)

| 注册名 | 工厂与外观 | 变体及证据 |
|---|---|---|
| `quagmire_coin1` 旧硬币 | `MakeCoin(1)`，用默认 `coin01` 与阴影。 | [外观分支](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L20-L30) [注册实参](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L70) |
| `quagmire_coin2` 蓝宝石徽章、`quagmire_coin3` 红色马克硬币 | `MakeCoin(2/3)`，各自替换币和阴影符号。 | [替换规则](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L20-L26) [注册实参](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L71-L72) |
| `quagmire_coin4` 饕餮的青睐 | `MakeCoin(4, true)`，替换两处符号；该实参令工厂声明 FX 并区别传给主端。 | [依赖名](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L6-L9) [工厂](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L20-L44) [注册实参](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L73) |
| `quagmire_coin_fx` | 同 bank／build 的联网表现，循环播放 `opal_loop`，带 `FX`、`NOCLICK`；主端调用 `master_postinit_fx`。 | [工厂](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L46-L68) [注册](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L74) |
| `quagmire_safe` 保险箱 | 静态 `structure`，联网，初始播放 `closed`，预配隐藏积雪符号。主模拟调用事件包 `master_postinit`。 | [工厂](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L19-L46) [积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L843-L848) [注册](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L48) |

货币本体共用 bank／build `quagmire_coins`，播放 `idle`，带 `quagmire_coin` 标签、网络与物品物理。物品栏、堆叠、附加表现和 FX 清理配置留待主端扩展核验。[币的构造和主端接线](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L11-L43) [物品物理](../../../raw/current/scripts/standardcomponents.lua#L379-L392) [FX 主端接线](../../../raw/current/scripts/prefabs/quagmire_coins.lua#L60-L67)

## 关联机制导航

### 货币的配方消费者

[[reference/prefabs/quagmire-world#世界逻辑与网络实体|暴食共用世界回调]] 将交易物写成配方，`Ingredient` 按货币注册名指定所需材料。商品各档的用量、产量与制作者标签见 [[reference/prefabs/quagmire-traders-and-goats#商店页签与配方|商店页签与配方]]。[世界配方入口](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188)

| 货币 | 使用该货币的交易示例 |
|---|---|
| 旧硬币 | 锅具、烤箱及两种烤架套装的两档配方都使用旧硬币。部分种子包也用这种货币。[炊具套装](../../../raw/current/scripts/prefabs/quagmire.lua#L192-L198) [大型烤架套装](../../../raw/current/scripts/prefabs/quagmire.lua#L242-L248) [种子包](../../../raw/current/scripts/prefabs/quagmire.lua#L226-L231) |
| 蓝宝石徽章 | 银盘和银碗各自的两档配方都使用蓝宝石徽章。铁钥匙也用这种货币。[银质餐具](../../../raw/current/scripts/prefabs/quagmire.lua#L200-L204) [铁钥匙](../../../raw/current/scripts/prefabs/quagmire.lua#L232) |
| 红色马克硬币 | 羊奶、螃蟹陷阱与屠宰工具使用红色马克硬币。[羊奶](../../../raw/current/scripts/prefabs/quagmire.lua#L206) [螃蟹陷阱与屠宰工具](../../../raw/current/scripts/prefabs/quagmire.lua#L222-L223) |
| 饕餮的青睐 | 远古钥匙使用饕餮的青睐。[远古钥匙配方](../../../raw/current/scripts/prefabs/quagmire.lua#L207) [[reference/prefabs/quagmire-portal-and-keys#三种钥匙的配方与目标|钥匙的用途]] |

祭坛对四种币的声明见 [[reference/prefabs/quagmire-altar-and-buried-park#献祭动作与同步|饕餮祭坛]]。估价组件用四个网络槽接收货币数量，按队列转发 `quagmire_recipeappraised`；通知控件以计数绘制相应的货币图标。发币时间、数量算法、落点和所有权须补祭坛的主端处理。[四类型常量](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L32-L33) [数量网络槽](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L60-L62) [估价事件与队列](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L95-L163) [通知绘制](../../../raw/current/scripts/widgets/quagmire_notificationwidget.lua#L98-L110) [[reference/components/quagmire_recipeprices#关键接口|quagmire_recipeprices]]

### 保险箱的布局与锁住显示

| 入口 | 生效条件与读写范围 | 证据 |
|---|---|---|
| 厨房布局 | 有四个保险箱记录，前三个 `properties` 为空，另一处布局名为 `unlocked empty safe` 且携带 `data.isunlocked = true`。静态布局将字符串 `"true"` 解析为布尔值，生成器把数据写进实体记录；载入记录时交 `SetPersistData`。 | [三处记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L141-L170) [第四处记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L341-L350) [解析](../../../raw/current/scripts/map/static_layout.lua#L93-L110) [放置传值](../../../raw/current/scripts/map/object_layout.lua#L459-L482) [写存档数据](../../../raw/current/scripts/map/forest_map.lua#L623-L650) [传入持久化接口](../../../raw/current/scripts/mainfunctions.lua#L494-L503) |
| 容器和名称 | 保险箱 UI 复制普通箱子 3×3 槽位，使用独立的 `quagmire_ui_chest_3x3` bank／build。仅当 `replica.container` 存在且 `CanBeOpened()` 为假时，`displaynamefn` 返回“锁住的保险箱”。副本用 `_cannotbeopened` 的反值提供状态，通用容器的场景翻检候选也会读此状态。 | [界面设置](../../../raw/current/scripts/containers.lua#L1209-L1237) [回调](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L12-L17) [副本字段](../../../raw/current/scripts/components/container_replica.lua#L277-L283) [翻检候选](../../../raw/current/scripts/componentactions.lua#L291-L306) [[reference/components/container#关键接口|container]] |
| 锁的接线 | 保险箱声明 `quagmire_key` 为依赖，主端回调交给事件包。钥匙配方、外观分组见 [[reference/prefabs/quagmire-portal-and-keys#三种钥匙的配方与目标|三种钥匙]]。 | [钥匙依赖](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L7-L10) [主端回调](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L35-L45) [事件模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86) |

## 常见陷阱与限制

- `unlocked empty safe` 是地图编辑记录名。可核验数据是 `isunlocked = true` 被传入还原接口，真正如何应用取决于主端构造后接入的加载逻辑。其余三处属性为空，默认锁态、内容表、开锁消耗和读档还原结果待核验。[布局原始记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L141-L170) [带属性记录](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L341-L350) [实体 OnLoad 调用](../../../raw/current/scripts/entityscript.lua#L1996-L2021)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖六个注册、四种货币和两种箱名的简中键、货币配方示例、估价计数以及保险箱布局和界面接线。发币与 FX 生命周期、保险箱完整主端锁逻辑与战利品未验证。
- 游戏未运行。交易、献祭发币、保险箱开锁和内容还原均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
