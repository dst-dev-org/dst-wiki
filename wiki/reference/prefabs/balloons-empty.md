---
title: "一堆气球（balloons_empty）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "维斯的气球堆道具：用 4 个水球做成、当作不扣减的工具材料参与五条气球配方；建成时在脚下炸出水花并尝试给建造者加湿，3 天老化倒计时只在留在地面（容器外）时推进（到期掉 2 个血囊后消散），可作祟吹出气球、落水漂浮。"
aliases: ["balloons_empty", "一堆气球", "气球堆", "空气球", "气球束", "气球工具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/balloons_empty.lua", "components/balloonmaker.lua", "components/builder.lua", "components/container.lua", "components/floater.lua", "components/inventory.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "componentutil.lua", "components/moisture.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 一堆气球（balloons_empty）

## 快速判断

- 职责与适用：单一注册 `balloons_empty`（[注册](../../../raw/current/scripts/prefabs/balloons_empty.lua#L123)），维斯（Wes）的气球堆道具。它同时是**成品**（4 个水球做成）和**工具材料**（另外五条气球配方以数量 0 引用它，不扣减），本身不是建筑，也没有放置预览（[配方](../../../raw/current/scripts/recipes.lua#L372-L377)）。
- 名称：`STRINGS.NAMES.BALLOONS_EMPTY`＝一堆气球（msgid `Pile o' Balloons`，[po](../../../raw/current/scripts/languages/chinese_s.po#L341745-L341747)）。
- 优先使用：查气球堆消失与存档读[老化与掉血囊](#老化与掉血囊)，查建成水花与潮湿读[建成：水花与潮湿](#建成水花与潮湿)。作祟吹气球见 [[reference/components/balloonmaker]]，成品气球的爆裂、手持联动与染色见 [[reference/prefabs/role-tools#气球与共享回调|气球与共享回调]]。
- 重要副作用：落到世界上（含丢进海里漂浮）即开始、入容器即停的 3 天倒计时，到期掉 2 个血囊并留一团小烟；制作完成瞬间（入包或背包满时落地都算）在成品所在位置生成 `waterballoon_splash` 并按 20 点基础量给建造者加湿；被幽灵作祟时，保留 `balloonmaker` 就有 0.75 概率调用吹气球接口。
- 修改边界：五种气球沿各自的成品工厂注册，库 `balloons_common` 提供成品使用的共享函数。支付理智和制作交付走[获得](#获得)的配方链。手持气球的表现层见 [[reference/prefabs/balloon_held_child]]，水花见 [[reference/prefabs/waterballoon_splash]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `balloons_empty` | 单工厂 `fn`（无变体）：网络段（Transform／AnimState／SoundEmitter／MiniMapEntity／Network；`MakeInventoryPhysics`；pristine 加 `cattoy` 标签；bank／build `balloons_empty`、`idle`；小地图图标；`MakeInventoryFloatable(inst)` 即默认 `small` 漂浮体）→ `SetPristine` → 客户端直接返回 → 主模拟补 `inventoryitem`／`inspectable`／`balloonmaker`（源码注明弃用，仅为模组保留）／`hauntable`，并接老化、`ondropped` 与存档钩子 | 物品，无形态切换、无耐久、不可装备。`cattoy` 只是标签（本文件不挂 `cattoy` 组件），猫狸按标签识别、走默认逗玩分支（[标签](../../../raw/current/scripts/prefabs/balloons_empty.lua#L81)、[[reference/components/cattoy]]） |

- 组件挂载顺序（[工厂](../../../raw/current/scripts/prefabs/balloons_empty.lua#L70-L121)）：`inventoryitem`（L100）→ `inspectable`（L103）→ `balloonmaker`（L105，注释 deprecated）→ `hauntable`（L107-L109，`HAUNT_TINY` 作祟值 + `OnHaunt`）→ `startdecay`（L111）→ `onputininventory`/`ondropped` 监听（L113-L114）→ `OnBuiltFn`／`OnLoad`／`OnSave`（L116-L118）。
- 资源表只声明 `anim/balloons_empty.zip` 与 `sound/pengull.fsb`；依赖表声明 `balloon`、`mosquitosack`、`waterballoon_splash`（[assets 与依赖](../../../raw/current/scripts/prefabs/balloons_empty.lua#L1-L12)）——声明只保证加载顺序，实际生成点见下文。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventoryitem` | 可拾取、可进背包、可被丢弃；入包时停止老化计时 | 主模拟；跨端拾取判定走 replica | [挂载](../../../raw/current/scripts/prefabs/balloons_empty.lua#L100-L114) |
| 组件：`floater` | `MakeInventoryFloatable(inst)` 只加 `floater` 并把尺寸设为 `small`；落水进入漂浮态后，客户端挂水面波纹，主模拟按持有状态等条件处理湿度与水花 | 双端（组件内自建 net_bool／net_float）；未设置换 bank，漂浮时不切 `floating_item` 动画 | [helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584)、[主模拟落水](../../../raw/current/scripts/components/floater.lua#L167-L199)、[着水更新](../../../raw/current/scripts/components/floater.lua#L11-L18)、[客户端波纹](../../../raw/current/scripts/components/floater.lua#L201-L217) |
| 组件：`balloonmaker` | 提供 `MakeBalloon(x,y,z)` 供作祟路径就地生成一只 `balloon` | 主模拟；组件已弃用，动作入口不存在 | [[reference/components/balloonmaker]]、[实现](../../../raw/current/scripts/components/balloonmaker.lua#L5-L15) |
| 组件：`hauntable` | 作祟值 `HAUNT_TINY`；`OnHaunt` 要 `balloonmaker` 存在且 `math.random() <= HAUNT_CHANCE_OFTEN`（0.75）才调用 `MakeBalloon` 并返回 `true` | 主模拟 | [作祟](../../../raw/current/scripts/prefabs/balloons_empty.lua#L62-L68)、[调值](../../../raw/current/scripts/tuning.lua#L3060-L3067) |
| 组件：`lootdropper`（按需现加） | 到期时若没有 `lootdropper` 就先加一个，再 `SpawnLootPrefab("mosquitosack")` 两次 | 主模拟；只在 `dodecay` 内创建 | [掉落](../../../raw/current/scripts/prefabs/balloons_empty.lua#L14-L22) |
| 标签：`cattoy` | 让猫狸把气球堆当可逗玩目标；命中后走猫脑默认分支（无 `cattoy` 组件回调） | 双端（pristine 前） | [[reference/components/cattoy]]、[标签](../../../raw/current/scripts/prefabs/balloons_empty.lua#L81) |
| SG／Brain：无 | 不装 StateGraph、不装 Brain；外观只有 `idle` 循环 | — | [资源与动画](../../../raw/current/scripts/prefabs/balloons_empty.lua#L83-L87) |
| API／数据：`TUNING.BALLOON_PILE_DECAY_TIME` | 老化总时长＝`total_day_time`×3＝1440 秒（`seg_time` 30×16=480 秒/天） | 主模拟读取 | [调值](../../../raw/current/scripts/tuning.lua#L19-L20)、[定义](../../../raw/current/scripts/tuning.lua#L5946) |
| 关联 Prefab：`waterballoon_splash` | 建成时在自身位置生成一次水花 | 主模拟；生成位置是气球堆当前位置 | [[reference/prefabs/waterballoon_splash]]、[建成](../../../raw/current/scripts/prefabs/balloons_empty.lua#L57-L60) |
| 关联 Prefab：`small_puff` | 到期消散时的一团小烟（不父挂到气球堆） | 主模拟 | [消散](../../../raw/current/scripts/prefabs/balloons_empty.lua#L20) |
| 关联 Prefab：`mosquitosack` | 到期掉落的两个血囊（橡胶来源） | 主模拟 | [掉落](../../../raw/current/scripts/prefabs/balloons_empty.lua#L18-L19)；血囊全链见 [[reference/prefabs/mosquitosack]] |
| 资源：`balloons_empty.zip`／`balloons_empty.png` | bank／build／`idle` 与小地图图标 | 原版复用；动画内容未解包核验 | [工厂](../../../raw/current/scripts/prefabs/balloons_empty.lua#L83-L87) |

## 物品侧流程

### 获得

- 配方：`waterballoon` 4 个 → `balloons_empty`，`TECH.NONE`，要求建造者带 `balloonomancer`（维斯）且沿用 `sg_state="makeballoon"`（[配方](../../../raw/current/scripts/recipes.lua#L372)）。
- 开局：维斯的起点物品就是一堆气球（`GAMEMODE_STARTING_ITEMS.WES`，[起点物品](../../../raw/current/scripts/tuning.lua#L3468)）。
- 作为工具材料：`balloon`、`balloonspeed`、`balloonparty`、`balloonvest`、`balloonhat` 五条配方各写 `Ingredient("balloons_empty", 0)`＋5 点理智消耗（[五条配方](../../../raw/current/scripts/recipes.lua#L373-L377)）。数量 0 的配料不会被扣减（扣料按数量循环 0 次，[扣料](../../../raw/current/scripts/components/builder.lua#L546-L565)），但**仍要求身上至少有 1 个**——制作检查对每条配料取 `max(1, 数量)`（[材料检查](../../../raw/current/scripts/components/builder.lua#L918-L933)），所以它是"要带在身上、能反复用"的工具；其中 `balloon` 与 `balloonparty` 另带 `dropitem`，成品直接掉在脚边。

### 建成：水花与潮湿

- `OnBuiltFn` 在**制作完成那一刻**触发，与"是否真的进了背包"无关：`GiveOrDropItem` 之后统一调 `prod:OnBuilt`（[制作分支](../../../raw/current/scripts/components/builder.lua#L646-L655)、[调用点](../../../raw/current/scripts/components/builder.lua#L769-L791)），背包满时物品会先落地（[落地兜底](../../../raw/current/scripts/components/inventory.lua#L1208-L1209)）仍然算完成。触发时在成品当前位置生成 `waterballoon_splash`，并对建造者 `DoDeltaMoistureToEntity(builder, 20)`（[onbuilt](../../../raw/current/scripts/prefabs/balloons_empty.lua#L57-L60)）。
- 水花和潮湿分别处理，增加的是建造者的湿度。对有 `moisture` 组件的建造者，传给 `DoDelta` 的量为 `20 × (1 − GetWaterproofness())`。强制干燥时提前返回，其他情况还受湿度上下限约束。水花自身的职责见 [[reference/prefabs/waterballoon_splash|建成水花]]。[加湿分流](../../../raw/current/scripts/componentutil.lua#L2399-L2408) [湿度结算](../../../raw/current/scripts/components/moisture.lua#L132-L147)

### 老化与掉血囊

- 构造与 `ondropped` 都调用 `startdecay`，仅在原任务为空时从满时长开始计时，入包即 `stopdecay`（取消任务并清 `_decaystart`）；放进箱子同样算"入包"——容器放入也走 `inventoryitem:OnPutInInventory`，同样触发 `onputininventory`（[start／stop](../../../raw/current/scripts/prefabs/balloons_empty.lua#L24-L37)、[接线](../../../raw/current/scripts/prefabs/balloons_empty.lua#L111-L114)、[容器触发](../../../raw/current/scripts/components/container.lua#L537-L546)）。
- 到期 `dodecay`：现加 `lootdropper` → 掉 2 个血囊 → 在自身位置生成 `small_puff` → `Remove`（[dodecay](../../../raw/current/scripts/prefabs/balloons_empty.lua#L14-L22)）。
- 存档：只有 `_decaystart` 存在且已过时间大于 0 才写 `decaytime`；读档仅在 `_decaytask` 仍存在且存档带 `decaytime` 时用它重排剩余时间，并把 `_decaystart` 反推成"整段已开始多久"（[存](../../../raw/current/scripts/prefabs/balloons_empty.lua#L39-L46)、[读](../../../raw/current/scripts/prefabs/balloons_empty.lua#L48-L55)）。

### 作祟与落水

- 作祟通过概率检查后，`MakeBalloon` 在原地尝试生成一只普通气球，不消耗气球堆或理智。即使生成返回空值，`OnHaunt` 仍会返回 `true`。[作祟回调](../../../raw/current/scripts/prefabs/balloons_empty.lua#L62-L68) [生成判定](../../../raw/current/scripts/components/balloonmaker.lua#L5-L15)。生成上限见 [[reference/components/balloonmaker|balloonmaker]]。
- 落水时，主模拟在首次显示漂浮效果的分支中，给未被持有且未带 `likewateroffducksback` 的气球堆把湿度提到至少 `TUNING.OCEAN_WETNESS`。启用飞溅、宿主未休眠且物品未被持有才会生成落水水花。即使休眠跳过水花，`floater_startfloating` 和着水标志仍会更新。建成时的 `waterballoon_splash` 另走上面的 `OnBuiltFn`。[漂浮](../../../raw/current/scripts/components/floater.lua#L167-L199)

## 常见陷阱与限制

- **误区：不落地也会自己消失。** 老化任务在构造与每次落到世界上（含丢进海里漂浮）时建立、入包（含放进容器）即取消并清零；背包或箱子里不推进倒计时，只有"留在容器外那段时间"进存档（[计时接线](../../../raw/current/scripts/prefabs/balloons_empty.lua#L24-L55)）。
- **边界：建成与放置不是一回事。** `OnBuiltFn` 在制作完成时执行（入包或背包满落地都算），因此水花出现在成品位置而非日后摆出的位置；把它当"放置时效果"会错位。
- **边界：数量 0 的配料是"不扣减"不是"不需要"。** 五条气球配方仍要求背包里有这堆气球；把它丢在地上就做不了气球（[配方](../../../raw/current/scripts/recipes.lua#L373-L377)）。
- **边界：作祟依赖弃用组件。** `OnHaunt` 先判 `balloonmaker` 是否存在；删掉这个"deprecated"组件会让作祟静默失败，而不是换别的表现（[作祟](../../../raw/current/scripts/prefabs/balloons_empty.lua#L62-L68)）。
- **气球堆的两种效果**：建成生成 `waterballoon_splash`，地面过期生成 `small_puff`。成品气球的伤害使用 [[reference/prefabs/role-tools#气球与共享回调|爆裂接线]]。
- **气球堆的交互**：能携带和作祟，工厂未挂 `deployable` 或返回 `placer`。[工厂](../../../raw/current/scripts/prefabs/balloons_empty.lua#L70-L123)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。休眠抑制落水水花，保留湿度与漂浮事件。建造者按防水比例接受基础 20 点，作祟成功只说明尝试生成。仅静态核对，未实机测试。
- 源码审阅：2026-11-16，Steam buildid 26474873。核验单一注册 `balloons_empty` 的工厂分段、六条组件、老化与存档算术、建成水花与加湿、作祟路径、漂浮行为、配方与起点物品、五条以数量 0 引用的气球配方；名称核验 `STRINGS.NAMES.BALLOONS_EMPTY`＝一堆气球。
- 未覆盖：`balloonmaker.MakeBalloon` 的世界气球上限实现、`balloons_empty.zip` 动画内容、客户端漂浮表现时序。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

## 相关链接

- [[reference/components/balloonmaker]]：气球堆上的弃用组件与 `MakeBalloon`。
- [[reference/prefabs/waterballoon_splash]]：建成时生成的水花及其两条生成路径。
- [[reference/prefabs/balloon_held_child]]：气球家族的表现层（手持代理、彩带庆典）。
- [[reference/components/cattoy]]：`cattoy` 标签与逗玩回调的分工。
- [[reference/prefabs/mosquitosack]]：到期掉落物血囊的来源与用途。
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
