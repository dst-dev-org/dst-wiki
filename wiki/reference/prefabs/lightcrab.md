---
title: "发光蟹（lightcrab）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "猴岛特产的小型发光生物：本体自带一盏半径 1 的常亮灯并挂 lightbattery，只靠猴岛布景与猴岛传送门两个入口出现（洞穴与月岛都没有布点）。死亡固定按权重抽一件（小鱼块 .25／荧光果 .25／外壳碎片 .5，一次一张表、权重和 1 也只是 50% 出碎片），`DropLoot` 的燃烧改写是逐项的：小鱼块先变小鱼块熟肉，荧光果与外壳碎片只在**普通燃烧**时退成灰烬、受控燃烧保持原件；带 canbetrapped 所以兔子陷阱能抓成活蟹，烤制产物是小鱼块熟肉。"
aliases: ["lightcrab", "发光蟹", "Crustashine", "猴岛发光蟹", "亮壳蟹"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lightcrab.lua", "brains/lightcrabbrain.lua", "stategraphs/SGlightcrab.lua", "prefabs/monkeyisland_portal.lua", "prefabs/corpses_defs.lua", "prefabs/hutch.lua", "prefabs/winter_tree.lua", "prefabs/lantern_posts.lua", "prefabs/mushroom_light.lua", "containers.lua", "map/layouts.lua", "map/customize.lua", "prefabs/forest.lua", "components/trap.lua", "components/lootdropper.lua", "components/cookable.lua", "components/eater.lua", "components/inventoryitem.lua", "components/sleeper.lua", "cooking.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po", "mainfunctions.lua", "prefabs/meats.lua", "prefabs/trap.lua", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 发光蟹（lightcrab）

## 快速判断

- 职责与适用：`prefabs/lightcrab.lua` 只有一个注册 `lightcrab`，是一只自带常亮灯、会逃不会打的小型猎物；玩法价值集中在「猴岛可再生资源」与「可抓的活体光源」两点上。[注册](../../../raw/current/scripts/prefabs/lightcrab.lua#L127)、[灯参数](../../../raw/current/scripts/prefabs/lightcrab.lua#L52-L56)
- 优先使用：查它在哪刷、刷多快 → [生成：猴岛布景与传送门](#生成猴岛布景与传送门)；查掉什么、为什么不是必掉 → [掉落与烤制](#掉落与烤制)；查抓它用什么 → [捕捉与存栏](#捕捉与存栏)；掉落口径主章节在 [[reference/components/lootdropper#关键接口]]（S4），捕捉判据主章节在 [[reference/prefabs/traps]]（S3）。
- 重要副作用：死亡只 **`numrandomloot = 1` 抽一次**，权重 0.25／0.25／0.5 意味着「外壳碎片 50%、小鱼块 25%、荧光果 25%」，权重和为 1 不等于必掉其中某件；可燃死亡走 S4 的**逐项改写**：`fishmeat_small` 先命中熟制替代（`fishmeat_small_cooked`），`lightbulb`／`slurtle_shellpieces` 只在**普通燃烧**时退成 `ash`；受控燃烧下前者照样变熟肉、后两者保持原件。[表](../../../raw/current/scripts/prefabs/lightcrab.lua#L103-L107)、[可燃](../../../raw/current/scripts/prefabs/lightcrab.lua#L112)、[逐项顺序](../../../raw/current/scripts/components/lootdropper.lua#L428-L439)、[熟制注册](../../../raw/current/scripts/prefabs/meats.lua#L918-L919)
- 修改边界：不写猴岛传送门的交易与活动事件（只写它吐东西的分支）、不写哈奇与冬季盛宴树的容器机制（只记它们按 `lightbattery` 取物）、不推断它没有的攻击行为（见[常见陷阱](#常见陷阱与限制)）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lightcrab` | `fn()`：实体 → Transform／AnimState／SoundEmitter／**Light**／DynamicShadow／Network → 胶囊物理 → 六向朝向 → bank／build `lightcrab`、播 `idle` → `Light` 四项参数与 `Enable(true)` → 标签 → `MakeFeedableSmallLivestockPristine` → `SetPristine` 端分界。主模拟：`locomotor`（走 1／跑 6.1）→ `SGlightcrab` → `lightcrabbrain` → `eater`（`FOODGROUP.OMNI`）→ `inventoryitem` → `cookable`（`fishmeat_small_cooked`）→ `health`（25）→ `lootdropper` → `combat` → 可燃／可冻 → `inspectable`／`sleeper`／`MakeHauntablePanic` → 鲜度 helper | 唯一注册；没有 `lightbattery` 的消费端逻辑，只有标签。[工厂](../../../raw/current/scripts/prefabs/lightcrab.lua#L33-L125) |

- **名称与标签**：`STRINGS.NAMES.LIGHTCRAB`＝**发光蟹**（英文 `Crustashine`，不是「亮壳蟹」），工厂没有 `SetPrefabName`／`displaynamefn`；标签为 `animal`、`prey`、`smallcreature`、`canbetrapped`、`cattoy`、`catfood`、`stunnedbybomb`、`lightbattery`、`cookable`，`inventoryitem` 与 `lootdropper` 的 `trappable` 都是默认 true。[LIGHTCRAB](../../../raw/current/scripts/languages/chinese_s.po#L347484-L347487)、[标签段](../../../raw/current/scripts/prefabs/lightcrab.lua#L58-L68)、[trappable 默认](../../../raw/current/scripts/components/inventoryitem.lua#L74)
- **数值**：生命 `LIGHTCRAB_HEALTH`＝25、走速 1／跑速 6.1、入栏鲜度 `LIGHTCRAB_PERISH_TIME`＝5 个游戏日；灯半径 1、强度 0.75、衰减 0.5、颜色 125/255 灰。[常量](../../../raw/current/scripts/tuning.lua#L6762-L6765)、[灯](../../../raw/current/scripts/prefabs/lightcrab.lua#L52-L56)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`lootdropper` | `numrandomloot = 1`＋三条 `AddRandomLoot`（0.25／0.25／0.5） | 服务端 `GenerateLoot` | [[reference/components/lootdropper#关键接口]]；[接线](../../../raw/current/scripts/prefabs/lightcrab.lua#L103-L107) |
| 组件：`cookable` | 直接烤制产物 `fishmeat_small_cooked`，并播蟹死亡音效 | 主模拟 | [[reference/components/cookable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/lightcrab.lua#L94-L96) |
| 组件：`eater` | 食性 `FOODGROUP.OMNI`（肉／菜／虫／种子／通用／糖果），只吃带 `edible` 的食物 | 服务端 | [[reference/components/eater#关键接口]]；[食性](../../../raw/current/scripts/prefabs/lightcrab.lua#L85-L86)、[判定](../../../raw/current/scripts/components/eater.lua#L288-L302) |
| 组件：`inventoryitem` | `canbepickedup = false`＋`canbepickedupalive = true`＋下沉；`trappable` 未改 | 主模拟 | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/lightcrab.lua#L88-L92) |
| 组件：`sleeper` | `SetSleepTest(nil)`（清空后不会自行入睡）＋恒真 `SetWakeTest` | 主模拟 | [[reference/components/sleeper]]；[接线](../../../raw/current/scripts/prefabs/lightcrab.lua#L116-L118)、[空测试语义](../../../raw/current/scripts/components/sleeper.lua#L137-L146) |
| SG／Brain：`SGlightcrab`／`lightcrabbrain` | 状态含 `idle`／`eat`／`death`／`portal_spawn`／`stunned`／`trapped`／`hit`；Brain 只有「跳跃中待机 → 恐慌 → 电栏恐慌 → 躲 `scarytoprey` → 吃地面诱饵 → 游荡」 | 服务端决策、客户端表现 | [状态表](../../../raw/current/scripts/stategraphs/SGlightcrab.lua#L38-L166)、[Brain](../../../raw/current/scripts/brains/lightcrabbrain.lua#L47-L59) |
| 组件：`trap`（对手侧） | `canbetrapped` 命中兔子陷阱的 `targettag`；没有 `bird` 标签，捕鸟陷阱不选它 | 服务端 | [[reference/prefabs/traps]]（S3）；[兔子陷阱标签](../../../raw/current/scripts/prefabs/trap.lua#L78-L80)、[留存](../../../raw/current/scripts/components/trap.lua#L282-L292) |
| API／数据：`lightbattery` 标签 | 按该标签取物的谓词不止两处：哈奇的电池槽、冬季盛宴树的灯位，以及 `containers.lua` 的 `mushroom_light`／`mushroom_light2`／`yots_lantern_post` 槽位判定与 `prefabs/lantern_posts.lua`／`prefabs/mushroom_light.lua` 的 `is_battery_type`（后几处多数同时接受 `spore`／`lightcontainer`）；放入活体后是否另需形态条件未核验 | 服务端容器 | [哈奇](../../../raw/current/scripts/prefabs/hutch.lua#L134-L136)、[冬季盛宴树](../../../raw/current/scripts/prefabs/winter_tree.lua#L159)、[蘑菇灯槽位](../../../raw/current/scripts/containers.lua#L670-L672)、[灯柱槽位](../../../raw/current/scripts/containers.lua#L688-L689)、[灯柱谓词](../../../raw/current/scripts/prefabs/lantern_posts.lua#L47-L49)、[蘑菇灯谓词](../../../raw/current/scripts/prefabs/mushroom_light.lua#L113-L117) |
| 关联 Prefab：`lightcrabcorpse` | 依赖声明：死亡后可能留下蟹壳尸体（同一 build 与 `SGlightcrab`） | 见成尸数据 | [成尸定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L812-L826) |

## 关键流程

### 生成：猴岛布景与传送门

- **猴岛静态布局**：`monkeyisland_prefabs_area` 在每个区域都插 1 只 `lightcrab`，再以 50% 概率插第 2 只；这些是布局随机的活体布点，不是刷怪器。[布点](../../../raw/current/scripts/map/layouts.lua#L72-L93)
- **猴岛传送门**：传送门每 `MONKEYISLAND_PORTAL_SPEWTIME`（15 秒）走一次 `try_portal_spawn`，先清掉超出 80 格或进 Limbo 的旧物，再按「在场物品数 < `MONKEYISLAND_PORTAL_MAXLOOT`（10）」决定吐真货还是吐装饰；真货是从 9 项权重表里 `weighted_random_choice` 抽 1 项，`lightcrab` 的权重是 `MONKEYISLAND_PORTAL_LIGHTCRABWEIGHT`（默认 2.0，其余各项合计 41），所以默认单次约 2/43≈4.65%，抽中就直接 `SpawnPrefab` 并播放 `portal_spawn` 状态。[权重表](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L37-L44)、[抽取](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L140-L158)、[上限与装饰分流](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L184-L194)、[节奏](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L352-L358)、[常量](../../../raw/current/scripts/tuning.lua#L6705-L6713)
- **世界设置**：`lightcrab_portalrate`（仅森林）改的是传送门权重而不是布景：never 0／rare 1／default 2／often 4／always 8（`lightcrab_portalrate` 的注释掉的 default 段说明默认取 tuning 的 2.0）。[设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2905-L2926)、[选项声明](../../../raw/current/scripts/map/customize.lua#L451)
- **预载与否定范围**：`lightcrab` 在森林世界的预载表里（与猴岛布景同世界）；在本快照 `raw/current/scripts` 全目录检索 `lightcrab` 字面量，命中只有这些入口加图鉴／调试命令／成尸定义，`map/rooms/cave/**` 与月岛布局里没有它的布点条目。[预载](../../../raw/current/scripts/prefabs/forest.lua#L451)

### 行为与光

- 光：本体自带 `Light`，半径 1、强度 0.75、衰减 0.5、灰色，构造时直接 `Enable(true)`，不依赖燃料与昼夜。[灯](../../../raw/current/scripts/prefabs/lightcrab.lua#L52-L56)
- 行为与睡眠：Brain 共六项——跳跃中待机（Standby）、恐慌、电栏恐慌、躲 `scarytoprey`（5／9 格）、吃地面诱饵（5 格内、`CanEat`＋`bait`＋未种植＋可通行＋同一平台）、游荡（10±10 秒），**没有攻击或追击节点**；工厂又清空睡眠测试、把醒来测试写成恒真，所以它不会自行入睡。[Brain](../../../raw/current/scripts/brains/lightcrabbrain.lua#L23-L59)、[睡眠](../../../raw/current/scripts/prefabs/lightcrab.lua#L116-L118)、[语义](../../../raw/current/scripts/components/sleeper.lua#L137-L146)

### 掉落与烤制

- 死亡表是随机表抽 1 次：`fishmeat_small` 0.25、`lightbulb` 0.25、`slurtle_shellpieces` 0.5，权重和 1，所以概率就是权重本身——外壳碎片 50%、小鱼块 25%、荧光果 25%，每次都只出一件。[表](../../../raw/current/scripts/prefabs/lightcrab.lua#L103-L107)、[加权抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L111)
- 可燃与烤制：死亡走 `DropDeathLoot()`（[蟹的死亡状态](../../../raw/current/scripts/stategraphs/SGlightcrab.lua#L87-L98)）→ `DropLoot`；普通燃烧时按 S4 的逐项顺序改写，`fishmeat_small` 先命中 `fishmeat_small_cooked`，`lightbulb`／`slurtle_shellpieces` 没有熟制替代才退成 `ash`；受控燃烧分支排在这两类检查之后，所以小鱼块照样先变熟肉、未命中替代的两项保持原件（落地闷烧）。`cookable.product = "fishmeat_small_cooked"` 是另一套（直接烤制），它不在 `cooking.lua` 的原料登记里，所以对锅子没有肉类贡献。[可燃](../../../raw/current/scripts/prefabs/lightcrab.lua#L112)、[逐项顺序](../../../raw/current/scripts/components/lootdropper.lua#L428-L439)、[熟制注册](../../../raw/current/scripts/prefabs/meats.lua#L918-L919)、[烤制](../../../raw/current/scripts/prefabs/lightcrab.lua#L94-L96)、[登记表](../../../raw/current/scripts/cooking.lua#L46-L139)

### 捕捉与存栏

- `canbetrapped` + 默认 `trappable` → 兔子陷阱（`targettag = "canbetrapped"`）弹起后记录「`lightcrab` 这个物品」，蟹被 `Remove` 并作为活蟹进陷阱；捕鸟陷阱要求 `bird` 标签，这里不成立。入栏后按 5 天鲜度计时、落地停表并切 `stunned`，饿死时把 `GenerateLoot()`（即那张随机表抽 1 件）塞进持有者容器。通用门禁与耐久见 [[reference/prefabs/traps]]（S3）。[标签](../../../raw/current/scripts/prefabs/lightcrab.lua#L61)、[留存](../../../raw/current/scripts/components/trap.lua#L282-L292)、[鲜度](../../../raw/current/scripts/prefabs/lightcrab.lua#L122)、[helper](../../../raw/current/scripts/standardcomponents.lua#L937-L974)

## 典型接入

### 给自定义小生物加一盏「自带电池」的常亮灯

- 前提与选择：灯与 `lightbattery` 标签都要在**自己的 prefab 工厂里、`SetPristine()` 之前**加：原版发光蟹就是先 `AddLight`／`AddNetwork`，再配置灯、打标签，最后 `SetPristine`。`AddPrefabPostInit` 拿到的是工厂 `fn` 返回之后的实例（后初始化钩子在工厂返回后才逐个执行），所以它不是补灯的位置，本页也不示范在那里改灯。
- 生效与撤销：灯参数与标签都和发光蟹处在同一段、`SetPristine` 之前，服务端与客户端各执行一次；移除模组后新生成的实例不再带灯与标签。客户端谓词与灯光的联网可见性本轮未做运行期验证。
- 原版依据：`AddLight` → `SetRadius`／`SetIntensity`／`SetFalloff`／`SetColour`／`Enable(true)`（[灯](../../../raw/current/scripts/prefabs/lightcrab.lua#L52-L56)），标签在 pristine 段（[标签](../../../raw/current/scripts/prefabs/lightcrab.lua#L65)），`SetPristine` 在两者之后（[分界](../../../raw/current/scripts/prefabs/lightcrab.lua#L72-L76)）；`AddPrefabPostInit` 的执行点在工厂返回后（[后初始化](../../../raw/current/scripts/mainfunctions.lua#L387-L399)）。

```lua
-- my_glow_bug.lua：自带常亮灯、并能被「找 lightbattery」的槽位识别的自定义小生物
local assets =
{
    Asset("ANIM", "anim/my_glow_bug.zip"),
}

local function fn()
    local inst = CreateEntity()

    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddLight()
    inst.entity:AddNetwork()

    inst.AnimState:SetBank("my_glow_bug")
    inst.AnimState:SetBuild("my_glow_bug")
    inst.AnimState:PlayAnimation("idle")

    -- 与发光蟹同一段：灯参数与 lightbattery 标签都在 SetPristine 之前
    inst.Light:SetRadius(1)
    inst.Light:SetIntensity(0.75)
    inst.Light:SetFalloff(0.5)
    inst.Light:SetColour(125 / 255, 125 / 255, 125 / 255)
    inst.Light:Enable(true)

    inst:AddTag("lightbattery")

    inst.entity:SetPristine()

    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inventoryitem")
    inst:AddComponent("inspectable")

    return inst
end

return Prefab("my_glow_bug", fn, assets)
```

- 调整与验证：`my_glow_bug` 的资产名、bank／build 与 `Prefab` 名换成自己的；灯参数沿用发光蟹的半径 1／强度 0.75／衰减 0.5，需要更强的光就改这几个值。示例只做语法检查，未在游戏内执行，也未验证客户端谓词与灯的联网表现。

## 常见陷阱与限制

- **误区：权重和是 1 就一定会掉指定物。** 这张表用 `numrandomloot = 1` 抽一次，权重 0.5 只是「50% 出外壳碎片」，不是「必掉」。同族反例见 [[reference/prefabs/shell-materials]] 的发光蟹一行。[表](../../../raw/current/scripts/prefabs/lightcrab.lua#L103-L107)
- **误区：它会攻击。** `combat` 组件存在，但 Brain 没有攻击节点、状态机没有攻击状态；它只会躲、吃地面诱饵和游荡。[Brain](../../../raw/current/scripts/brains/lightcrabbrain.lua#L47-L59)、[状态表](../../../raw/current/scripts/stategraphs/SGlightcrab.lua#L38-L166)
- **边界：它不是洞穴或月岛生物。** 布点只有猴岛静态布局与猴岛传送门（检索范围见[生成](#生成猴岛布景与传送门)）；把「洞穴发光蟹」当原版行为是误判。[布点](../../../raw/current/scripts/map/layouts.lua#L88-L91)
- **边界：传送门抽中 ≠ 一定生成。** 先按在场物品数（上限 10）与 80 格范围清理，超限时改吐装饰；抽中 `lightcrab` 后还要 `SpawnPrefab` 成功。[分流](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L184-L194)
- **边界：陷阱能用但工具要选对。** 只有带 `canbetrapped` 目标标签的陷阱（兔子陷阱）会触发；捕鸟陷阱的 `targettag` 是 `bird`，对发光蟹不成立。[两套标签](../../../raw/current/scripts/prefabs/trap.lua#L78-L80)
- **边界：锅料与烤制分开。** `cooking.lua` 的原料表里没有 `lightcrab`，因此它对锅子结算没有肉类贡献；能直接烤成小鱼块熟肉的是 `cookable`。[登记表](../../../raw/current/scripts/cooking.lua#L46-L139)、[烤制](../../../raw/current/scripts/prefabs/lightcrab.lua#L94-L96)

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/lightcrab.lua`（127 行）、`brains/lightcrabbrain.lua`、`stategraphs/SGlightcrab.lua` 的状态表；否定断言的范围是 `raw/current/scripts` 全目录 `lightcrab` 字面量（含 `map/rooms/**`、`map/static_layouts/**`、`map/customize.lua`、`prefabs/**`、`components/**`、`worldsettings_overrides.lua`、`tuning.lua`、图鉴与调试命令）、`brains/lightcrabbrain.lua` 全文节点表与 `SGlightcrab` 状态表，未覆盖引擎侧运行期拼名。按需核验 `prefabs/monkeyisland_portal.lua` 的权重表／抽取／上限分流／计时、`map/layouts.lua` 的猴岛布点函数、`map/customize.lua` 与 `worldsettings_overrides.lua` 的 `lightcrab_portalrate`、`prefabs/forest.lua` 预载、`prefabs/corpses_defs.lua` 的成尸数据、`components/trap.lua` 的留存、`components/lootdropper.lua` 的加权抽取与烧毁改写、`components/sleeper.lua` 的空测试语义、`components/eater.lua` 的 `TestFood`、`prefabs/hutch.lua` 与 `prefabs/winter_tree.lua` 的 `lightbattery` 谓词、`cooking.lua` 的原料登记、`tuning.lua` 的 `LIGHTCRAB_*` 与 `MONKEYISLAND_PORTAL_*`、`languages/chinese_s.po` 的 `LIGHTCRAB` 键。
- 未覆盖：猴岛传送门的交易与活动事件本体、哈奇／冬季盛宴树放入光源后的表现、`lightcrabcorpse` 的成尸与燃烧细节。
- 是否运行游戏：未运行；传送门权重、陷阱捕获与烤制均未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 共享主章节：[[reference/components/lootdropper#关键接口]]（S4）、[[reference/prefabs/traps]]（S3）
- 掉落物与相邻页：[[reference/prefabs/lightbulb]]（25% 荧光果）、[[reference/prefabs/shell-materials]]（外壳碎片 50%）、[[reference/prefabs/fishmeat]]、[[reference/prefabs/ashes-and-charcoal]]
- 组件与同组页：[[reference/components/trap]]、[[reference/components/eater]]、[[reference/components/cookable]]、[[reference/components/inventoryitem]]、[[reference/components/sleeper]]、[[reference/prefabs/birds]]、[[reference/prefabs/mole]]、[[reference/prefabs/rabbit]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/animal-drops-index|动物掉落与巢材]]
