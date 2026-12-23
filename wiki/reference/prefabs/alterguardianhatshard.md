---
title: "启迪碎片（alterguardianhatshard）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/alterguardianhatshard.lua 双注册的单格孢子盒与符号跟随 FX：碎片本体只收 spore 标签物品（三种蘑菇孢子按色染色并换库存图色后缀、月孢子 spore_moon 白光无后缀，未被持有时才点亮）、preserver 倍率 0 让孢子不腐；主消费是薇诺娜宝石发电机的无耗燃料与宝箱扩容升级材料。"
aliases: ["alterguardianhatshard", "启迪碎片", "Enlightened Shard", "天体守卫帽碎片"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/alterguardianhatshard.lua", "containers.lua", "components/preserver.lua", "components/perishable.lua", "prefabs/mushtree_spores.lua", "prefabs/mushtree_moonspore.lua", "prefabs/mushroom_light.lua", "prefabs/lantern_posts.lua", "prefabs/winona_battery_high.lua", "prefabs/dragonfly_chest.lua", "prefabs/treasurechest.lua", "prefabs/alterguardian_phase3.lua", "prefabs/alterguardian_phase3dead.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 启迪碎片（alterguardianhatshard）

## 快速判断

- 职责与适用：`prefabs/alterguardianhatshard.lua` 注册两件实体：可堆放单枚蘑菇孢子的随身光容器 `alterguardianhatshard`（官方简中"启迪碎片"，[chinese_s.po L341250-L341252](../../../raw/current/scripts/languages/chinese_s.po#L341250-L341252)）与给薇诺娜发电机跟随机符号用的非持久 FX `alterguardianhatshard_symbol_fx`（[注册](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L196-L197)）。碎片是 item，不是穿戴帽——穿戴侧的天体守卫帽是 `alterguardianhat`（启迪之冠，[po L341245-L341247](../../../raw/current/scripts/languages/chinese_s.po#L341245-L341247)）。
- 优先使用：要做一个"装入特定物品即变色、落地时发光、物品不腐"的单格容器，按本页"注册与构造"抄组件配置；要把碎片接进自定义建筑当光源燃料，参考薇诺娜发电机的 trader 接入（[主要消费](#主要消费)）。
- 重要副作用：`droponopen = true`——打开碎片会把里面的孢子直接扔出来；装入蘑菇孢子后按色染色并换库存图，**碎片未被持有时**才点亮对应色光（入袋关灯）；装入月孢子则未持有时点亮为白光、库存图不带色后缀——染色与换图不受持有影响，开灯只看 `IsHeld()`（[UpdateLightState L49-L80](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L49-L80)）；放进蘑菇灯／灯笼柱会触发 `fulllighter` 保存分支。
- 修改边界：本页不含天体守卫帽本体（6 格孢子手持容器，归帽页）、薇诺娜发电机的完整供电机制（见 [[reference/prefabs/winona-batteries]]）、宝箱扩容升级的完整链路。孢子的世界行为（游荡、捕网）归孢子页。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `alterguardianhatshard` | `fn()`：Transform＋AnimState＋Light＋Network → `MakeInventoryPhysics`＋`MakeInventoryFloatable("small", 0.07, 0.73)` → bank/build `alterguardianhatshard` 播 `idle`、MultColour 0.7 → Light（半径 0.5／falloff 0.85／intensity 0.5，初始关闭）→ 标签 `fulllighter`／`lightcontainer`／`portablestorage` → SetPristine → 非 master 返回 → master 挂 tradable／inspectable／inventoryitem／container／preserver 并接线。 | item；容器 1 格、只收 `spore` 标签物品、不可叠、开着掉落；preserver 倍率 0。无 SG／Brain；`assets` 声明 8 个库存图名（基础＋3 色＋各自 `_open`）。[工厂 L83-L136](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L83-L136)、[容器参数 containers.lua L1770-L1791](../../../raw/current/scripts/containers.lua#L1770-L1791)、[资源 L1-L13](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L1-L13) |
| `alterguardianhatshard_symbol_fx` | `symbolfxfn()`：Transform＋AnimState＋Follower＋Network → 同 bank/build 播循环 `float`、bloom、LightOverride 0.5 → 标签 `FX`／`NOCLICK` → SetPristine → 非 master 返回 → master 随机帧、挂 `SetupFxFromHatShard` 方法、`persists = false`。 | 非持久符号跟随 FX，无容器／组件；唯一的 master 侧方法是 `SetupFxFromHatShard`——读**传入的源碎片实例**容器槽 1 的孢子给 `SetShardColour` 三色染色，调用方须持有碎片实例才传参（薇诺娜发电机仅在宝石槽确有碎片时调用，[winona_battery_high.lua L275-L287](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L275-L287)）。[工厂 L164-L194](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L164-L194)、[染色 L138-L161](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L138-L161)、[注册 L197](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L197)；工厂参数、跟随符号与清理的完整展开见 [[reference/prefabs/armor_lunarplant_glow_fx|装备与帽饰跟随光效]]。 |

## 孢子颜色与灯协议

- 资格与颜色键：容器 `itemtestfn` 只收 `item:HasTag("spore")`（[containers.lua L1789-L1791](../../../raw/current/scripts/containers.lua#L1789-L1791)）；当前带该标签的注册物是三种蘑菇孢子 `spore_medium`／`spore_tall`／`spore_small`（红／蓝／绿，常量与注册在 [mushtree_spores.lua L2-L4](../../../raw/current/scripts/prefabs/mushtree_spores.lua#L2-L4)、[L204-L206](../../../raw/current/scripts/prefabs/mushtree_spores.lua#L204-L206)）与月孢子 `spore_moon`（[mushtree_moonspore.lua L123](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L123)、[L184](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L184)）。
- 换物即重算：`itemget`／`itemlose` 都调 `UpdateLightState`（[L132-L133](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L132-L133)）。槽 1 有物品时按"红=`spore_medium`、绿=`spore_small`、蓝=`spore_tall`"逐项等值匹配出 r/g/b 计数，光色与染色调 `COLOUR_TINT {0.4,0.2}`／`MULT_TINT {0.7,0.35}` 按 `g+b`／`r+b`／`r+g` 计数取索引再加各自 `r/3` 等通道值（[L49-L72](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L49-L72)）；开灯仅在不持有时执行（bloom 与染色不受持有影响，[L59-L64](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L59-L64)）。
- 颜色后缀只认三种蘑菇孢子：`_shardcolour`（`_red`/`_green`/`_blue`）只在这三个等值分支里赋值；`spore_moon` 装入时三计数全 0，走"有物"分支给等通道白光（三通道各 0.4）与 0.7 灰染，但不产生颜色后缀（[L53-L72](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L53-L72)）。
- 亮灯分两条触发路径：**地面直接放入月孢子**——`itemget` 即触发 `UpdateLightState`，碎片不持有而点亮白光、挂 bloom，库存图保持基础名（[L59-L63](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L59-L63)）；**持有后再丢出**——入袋时 `OnPutInInventory` 关容器并关灯（[L36-L39](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L36-L39)），原样丢出走 `OnDropped`，只在 `_shardcolour ~= nil` 才重新开灯（代码注释明示 Enable(false) 不是冗余，ReturnToScene 会重开所有灯，[L41-L44](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L41-L44)）——月孢子碎片无颜色后缀，落地后不再亮灯；蘑菇孢子碎片则按各自颜色复亮。
- 库存图随颜色与开合变化：`UpdateInventoryImage` 拼 `alterguardianhatshard .. (_shardcolour or "") .. (开 and "_open" or "")` 调 `ChangeImageName`（[L20-L24](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L20-L24)、[L80](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L80)）；开合时 `Bounce` 在地面播 `bounce`→`idle`（[L26-L34](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L26-L34)，容器 onopenfn/onclosefn 接线 [L122-L123](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L122-L123)）。
- 保存：`preserver:SetPerishRateMultiplier(0)`，容器内可腐物品的衰减倍率读持有者的 preserver（[L127-L128](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L127-L128)、[preserver.lua L8-L14](../../../raw/current/scripts/components/preserver.lua#L8-L14)、[perishable.lua L63-L68](../../../raw/current/scripts/components/perishable.lua#L63-L68)）——孢子放进去不会腐坏。

## 主要消费

- **薇诺娜宝石发电机（`winona_battery_high`）插座**：trader 收碎片须给电者有薇诺娜技能 `winona_lunar_1`，否则 `NOGENERATORSKILL`（[winona_battery_high.lua L1152-L1165](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1152-L1165)、trader 接线 [L1326-L1329](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1326-L1329)）。每枚碎片 `SetGem` 生成一枚 `alterguardianhatshard_symbol_fx` 跟随宝石符号并按碎片内孢子染色，`_shard_level` +1，首枚把 fueled 速率修正器 `"shard"` 设为 0——燃料消耗改由电池自身的 shard 充能条（`shardload` 计时器 + 过载阈值再生）承担（[L275-L287](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L275-L287)、[充能与再生 L846-L860](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L846-L860)、[再生速度 L87-L93](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L87-L93)）；取出时回退并 `FlingGem` 弹出（[L304-L316](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L304-L316)）。发电机的完整供电机制见 [[reference/prefabs/winona-batteries]]。
- **宝箱扩容升级**：普通宝箱与龙鳞宝箱完成堆叠扩容升级后，`lootdropper:SetLoot({"alterguardianhatshard"})`——锤掉升级宝箱必得 1 枚（[treasurechest.lua L335-L337](../../../raw/current/scripts/prefabs/treasurechest.lua#L335-L337)、[dragonfly_chest.lua L173-L175](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L173-L175)）；拆解法杖拆升级宝箱也必得 1 枚（[treasurechest.lua L373-L377](../../../raw/current/scripts/prefabs/treasurechest.lua#L373-L377)、[dragonfly_chest.lua L187-L192](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L187-L192)）。
- **配方消耗**（[recipes.lua](../../../raw/current/scripts/recipes.lua)）：宝箱扩容升级件 `chestupgrade_stacksize`（弹性空间制造器）1（废料 4＋纯粹辉煌 2，TECH.LOST，[L562](../../../raw/current/scripts/recipes.lua#L562)）、`wagpunkhat`（W.A.R.B.I.S.头戴齿轮）1（[L861](../../../raw/current/scripts/recipes.lua#L861)）、`armorwagpunk`（W.A.R.B.I.S.盔甲）1（[L862](../../../raw/current/scripts/recipes.lua#L862)）；建造材料：`wagstaff_npc_pstboss` 1（[L1546](../../../raw/current/scripts/recipes.lua#L1546)）、坍塌宝箱重建各 1（[L1551-L1552](../../../raw/current/scripts/recipes.lua#L1551-L1552)）；投石架 `slingshot_frame_wagpunk` 拆解返还 1（[L1727](../../../raw/current/scripts/recipes.lua#L1727)）。
- **光源家具的 `fulllighter` 分支**：碎片放进蘑菇灯／灯笼柱时按"有 fulllighter"走免腐／额外分支（[mushroom_light.lua L119-L135](../../../raw/current/scripts/prefabs/mushroom_light.lua#L119-L135)、[lantern_posts.lua L43-L68](../../../raw/current/scripts/prefabs/lantern_posts.lua#L43-L68)）。

## 获得路径

- **天体英雄三阶段死亡**：战利品表 `alterguardian_phase3` 中启迪碎片 1 枚必得（[alterguardian_phase3.lua L29-L31](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L29-L31)）。
- **天体英雄尸体（`alterguardian_phase3dead`）**：必得的是启迪之冠 1 顶（[alterguardian_phase3dead.lua L27-L30](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L27-L30)），拆解之冠得 5 枚碎片（`DeconstructRecipe("alterguardianhat", {alterguardianhatshard 5})`，[recipes.lua L1684](../../../raw/current/scripts/recipes.lua#L1684)）——即尸体重建路线一冠＝5 枚。
- 升级宝箱锤击／拆解（见上节）与升级件配方返还互为进出；除此之外全 scripts 未检索到其他 `SpawnPrefab("alterguardianhatshard")` 生成点（检索范围：全 prefabs/ 目录与 recipes.lua）。

## 常见陷阱与限制

- **边界：`droponopen` 的开盒即倾倒**：打开碎片不是"取出 1 件"而是整格掉落（container 组件按 `droponopen` 处理）；想保留孢子只能从掉落物里再捡回去（[container 参数 L125](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L125)、[containers.lua L1786](../../../raw/current/scripts/containers.lua#L1786)）。
- **边界：symbol_fx 不是独立发光体**：`alterguardianhatshard_symbol_fx` 无 Light 组件，只靠 AnimState bloom／LightOverride 表现；它由发电机在装机时生成并父挂，`persists=false` 不入档，发电机侧 `UnsetGem` 时移除（[symbolfxfn L164-L194](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L164-L194)、[UnsetGem L294-L309](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L294-L309)）。
- **边界：改名只换图不换名**：`ChangeImageName` 切换的 8 个图名在 `STRINGS.NAMES.*` 中只有基础键 `ALTERGUARDIANHATSHARD`（po 全文件检索无 `_RED`／`_OPEN` 等后缀键），彩色／开合态不产生独立显示名。
- **误区：碎片是帽**：穿戴效果的入口是 `alterguardianhat`（启迪之冠），碎片只是其拆解材料与发电机电芯；两者注册名相近但工厂、标签、容器参数完全不同（帽为 `hand_inv` 6 格容器，[containers.lua L1797-L1809](../../../raw/current/scripts/containers.lua#L1797-L1809)）。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/alterguardianhatshard.lua` 全文（197 行：双注册、颜色/灯协议、FX 工厂）；容器参数、孢子注册名与 spore 标签全集（mushtree_spores／mushtree_moonspore）、preserver→perishable 倍率链、蘑菇灯／灯笼柱 fulllighter 分支、发电机 trader 门禁与 SetGem／UnsetGem 分支、两类升级宝箱的 SetLoot／拆解点、phase3／phase3dead 战利品表、recipes 消耗与拆解、po 名称键。未核验：发电机 fueled 全链与 `shardload` 计时器、天体守卫帽本体机制、`bounce` 动画的实际资源内容、宝箱升级流程细节。
- 名称核验：`ALTERGUARDIANHATSHARD`＝启迪碎片（msgctxt 精确命中，[L341250-L341252](../../../raw/current/scripts/languages/chinese_s.po#L341250-L341252)）；派发工作名"天体守卫帽碎片"与实显不符，已进 aliases。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/hats|帽类总览]]、[[reference/prefabs/boss-materials|Boss 材料与建造材料]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
