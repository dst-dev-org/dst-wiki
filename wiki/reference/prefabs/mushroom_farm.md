---
title: "蘑菇农场（mushroom_farm）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "用菇帽或彩色孢子种菇，核对沃姆伍德种植技能、分次生长、雪覆盖损耗、采收和活木修复。"
aliases: ["mushroom_farm", "mushroom_farm_placer", "蘑菇农场", "种蘑菇", "孢子种植", "蘑菇农场修复", "月亮蘑菇种植", "mushroom_farm_handmade", "mushroom_farm_mystical"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mushroom_farm.lua", "components/trader.lua", "components/harvestable.lua", "components/lootdropper.lua", "prefabs/mushrooms.lua", "prefabs/moon_mushroom.lua", "prefabs/mushtree_spores.lua", "prefabs/mushtree_moonspore.lua", "prefabs/books.lua", "prefabutil.lua", "standardcomponents.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇农场（mushroom_farm）

## 快速判断

- **职责与适用。** 空农场通过 `GIVE` 收一件生菇帽或可持有的彩色孢子。`moon_cap` 另查给物者的沃姆伍德月亮蘑菇技能。可用活木修复耗尽采收次数的农场。[给物判定](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L274) [角色动作](../../../raw/current/scripts/actions.lua#L2304-L2329)
- **优先使用。** 改种植量、菇种和生长间隔从 `StartGrowing` 入手。种下立即把第一份计入可采产量，之后逐份累积。执行采收时再按当时产量生成菇帽物品。生菇帽通常上限 4，彩色孢子或沃姆伍德的产量升级可将上限提高到 6。[种植接线](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L46-L74) [产量递增](../../../raw/current/scripts/components/harvestable.lua#L128-L140) [采收生成](../../../raw/current/scripts/components/harvestable.lua#L185-L207)
- **重要副作用。** 采下当时已有的产物会消耗一次。积雪更新命中可采产物时，按现有数量掉出腐烂物并消耗一次。耗尽后给一件 `livinglog` 恢复 4 次和 3 点锤击工作量。[雪覆盖与采收](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L90-L142) [修复与常量](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L267-L274) [次数](../../../raw/current/scripts/tuning.lua#L1671-L1673)
- **修改边界。** `trader`、采收库存和次数由主模拟更新。动作候选读标签，实际受理通过 `trader` 的启用状态及判定函数；园艺书的施法实体另走催熟回调。[主模拟与配置](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L344-L374) [标签候选](../../../raw/current/scripts/componentactions.lua#L1438-L1447) [催熟判定](../../../raw/current/scripts/prefabs/books.lua#L100-L108)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mushroom_farm` 蘑菇农场 | `fn` 创建联机建筑和小地图图标，加入 `structure`、`playerowned`、`mushroom_farm` 和交易候选标签，通过 `SetPristine` 后主模拟再设组件与回调 | 科学二级（炼金引擎可提供）建造，配方 `spoiled_food ×8`、`poop ×5`、`livinglog ×2`，`min_spacing=2`。[工厂](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L326-L374) [配方](../../../raw/current/scripts/recipes.lua#L449-L449) [名称键](../../../raw/current/scripts/languages/chinese_s.po#L348810-L348812) |
| `mushroom_farm_placer` | 同文件 `MakePlacer` 返回的非联网建造预览，复用建筑 bank／build，播放 `idle` | UI 放置预览注册，随主体归属。[两项返回](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L411-L412) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) |

### 蘑菇农场皮肤

Steam build `26797476` 中，`mushroom_farm_handmade`（舒适蘑菇农场）和 `mushroom_farm_mystical`（神秘蘑菇农场）同归 `mushroom_farm`。设施与预览套用各自皮肤 build，默认 build 均是 `mushroom_farm`。作物另按产物前缀选择 `mushroom_farm_<前缀>_build`，用于覆盖 `swap_mushroom` 符号。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8847-L8867) [清单](../../../raw/current/scripts/prefabskins.lua#L1357-L1361) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L404810-L404817) [换皮](../../../raw/current/scripts/prefabskin.lua#L3851-L3856) [通用回调](../../../raw/current/scripts/prefabskin.lua#L106-L111) [作物符号](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L42-L44) [预览](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L411-L412)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `trader` | `SetAbleToAcceptTest` 接材料与技能判定，`onaccept` 分派种植或修复，允许给没有 `tradable` 的物品 | 主模拟。`GIVE` 按当前 `trader` 状态复查，普通投料按一件计 | [[reference/components/trader#关键接口]] [挂载](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L371-L374) [消耗顺序](../../../raw/current/scripts/components/trader.lua#L129-L155) |
| 组件 `harvestable` | 控制当前产量、普通生长定时、采收和园艺书催熟 | 主模拟。正数产量且启用才标 `harvestable`，动作进 `Harvest` 后先清计数再发产物 | [[reference/components/harvestable#关键接口]] [挂载](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L365-L368) [可采标签](../../../raw/current/scripts/components/harvestable.lua#L1-L14) [采收结算](../../../raw/current/scripts/components/harvestable.lua#L176-L214) |
| 组件 `inspectable`、`workable`、`lootdropper` | 检视返回耗尽、积雪和产量状态，锤到结束时掉当前产物及配方返料，然后生成木质倒塌效果 | 主模拟。焦架的工作量由烧毁辅助函数置为 1，动态产物与配方返料各走自己的结算 | [[reference/components/workable]] [挂载](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L376-L386) [掉落设置](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L187-L211) [返料](../../../raw/current/scripts/components/lootdropper.lua#L236-L250) [特效](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L161-L171) |
| 组件 `burnable`、`propagator`、`hauntable`、`lunarhailbuildup` | 构造中型可燃建筑和大型传播器，接点燃／熄灭／烧尽回调。雪层辅助函数在主模拟挂月雹堆积，`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作 | 主模拟。烧毁清理区分农场的库存与交易状态，月雹规则走共用组件 | [[reference/components/lunarhailbuildup]] [构造和回调](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L388-L399) [雪层接线](../../../raw/current/scripts/standardcomponents.lua#L850-L862) [月雹](../../../raw/current/scripts/standardcomponents.lua#L895-L898) [作祟](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 关联 Prefab 生菇帽、三色孢子、腐烂物、灰烬、`collapse_small` | 菇帽用作种源和收获结果，三色孢子可投种或在长到六份时吐出，雪覆盖出腐烂物、点燃出灰烬，锤毁用木质倒塌效果 | 截取原版宿主触发，物品自身获得与用途见各自主页 | [[reference/prefabs/mushrooms#世界蘑菇与获得路径]]、[[reference/prefabs/mushtree-spores]]、[[reference/prefabs/collapse_big#注册与构造]] [孢子映射](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L33-L38) [雪损](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L115-L125) [满产吐孢子](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L145-L157) [点燃](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L221-L236) |
| 资源 `mushroom_farm` 与四种菇色 build | 设施用同名 bank／build，`DoMushroomOverrideSymbol` 以产物注册名前缀选红、绿、蓝或月亮 build | 播放生长、待机和挨锤的阶段动画，种植及正常读档重新套颜色 | [资源表](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L3-L9) [选色](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L42-L43) [读档](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L295-L310) |

## 种植与采收

- **给物与修复。** `trader` 在空且可种时启用，已有可采产物时禁用。耗尽时先打开收料入口，服务端只收 `livinglog`，积雪分支排在耗尽分支之后。活木重置次数和工作量，随后重新按当前积雪等状态判断是否可种。[状态顺序](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L78-L104) [给物](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L274)
- **种源。** 生菇帽的 `mushroom` 标签与采后同键产出配套，熟帽缺这个标签。`moon_cap` 还有 `moonmushroom` 标签，给物者须激活 `wormwood_moon_cap_eating`。能入物品栏的蓝、红、绿孢子分别以 `spore_tall`、`spore_medium`、`spore_small` 映射到同色菇帽。原版月亮孢子也有 `spore` 标签，但该世界实体没有库存物品形态，且农场的三色映射中无 `spore_moon`。[三色生帽](../../../raw/current/scripts/prefabs/mushrooms.lua#L318-L344) [三色熟帽](../../../raw/current/scripts/prefabs/mushrooms.lua#L364-L415) [月亮生帽](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L67-L73) [月亮熟帽](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L118-L168) [彩色孢子](../../../raw/current/scripts/prefabs/mushtree_spores.lua#L132-L161) [月亮孢子构造](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L123-L181) [技能门禁](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L264)
- **间隔与上限。** 每份间隔取 `3.75 × 完整游戏日秒数 × 种植者时长倍率 ÷ 上限`。沃姆伍德二阶加速乘 0.8，一阶乘 0.9，二阶优先。种下即 `Grow()` 取得第一份，故无催熟、无中断时从种到满要再经过 `上限−1` 个间隔。上限 4 时基础约 2.8125 游戏日，上限 6 时基础约 3.125 游戏日。[计时配置](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L46-L74) [连续生长](../../../raw/current/scripts/components/harvestable.lua#L128-L153) [一日定义](../../../raw/current/scripts/tuning.lua#L19-L27) [时长基数](../../../raw/current/scripts/tuning.lua#L1671-L1673) [技能倍率](../../../raw/current/scripts/tuning.lua#L7888-L7889)
- **产物与吐孢子。** `HARVEST` 从第一份就能收，清空现有产量、消耗一次并按当前产量逐个生成同种菇帽。每一次 `Grow()` 到 6 份时掷 50% 吐孢子判定，成功且产物有三色映射才掉同色孢子，因此沃姆伍德产量升级种下的三色菇帽同样能触发，月亮菇帽无对应掉落。[采收门禁](../../../raw/current/scripts/componentactions.lua#L413-L416) [动作](../../../raw/current/scripts/actions.lua#L2652-L2658) [结算](../../../raw/current/scripts/components/harvestable.lua#L176-L214) [扣次、产量判定](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L138-L157) [概率](../../../raw/current/scripts/tuning.lua#L1671-L1673)
- **园艺书催熟。** 园艺书的目标链要求农场已有可采产物，才把此农场交给 `DoMagicGrowth`。农场每次手动长一份，暂禁普通采收和给物，再排 0.5 秒后继续，到 `Grow()` 无法再增加时恢复 `harvestable`。读者技能与种植者已确定的上限、种类仍各走自己的入口。园艺书的全体筛选与阅读结算见 [[reference/prefabs/books-farming-and-research#成长书的目标集合]]。[书的分支](../../../raw/current/scripts/prefabs/books.lua#L100-L108) [农场催熟](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L315-L323) [暂停与恢复](../../../raw/current/scripts/components/harvestable.lua#L87-L95)

## 状态与恢复

| 触发 | 处理与影响 | 证据 |
|---|---|---|
| 覆盖积雪及状态刷新 | 监听 `issnowcovered` 并更新农场。当前 `CanBeHarvested` 时，按数量放出 `spoiled_food`，产量清零、调用 `StopGrowing`、扣一次。尚有次数的积雪农场关闭给物，化雪再评估；耗尽态仍预留活木修复入口 | [刷新](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L90-L125) [雪覆盖监听](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L277-L280) [挂载](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L388-L392) |
| 点火、熄灭、烧成焦架 | 点燃按当时可采数量掉灰烬，清产量、停普通生长、禁给物。熄灭刷新当前状态；烧尽走建筑焦架并移除 `harvestable` 与 `trader` | [点火到烧尽](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L214-L242) [焦架工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70) [采收组件移除](../../../raw/current/scripts/standardcomponents.lua#L93-L96) |
| 锤到底 | 正燃烧则先熄灭，然后动态检查是否可采，若可采则把现有数量放入掉落表。配方材料另经 `lootdropper` 的通用返料结算，建筑移除 | [锤毁](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L161-L171) [动态产物](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L200-L211) [返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L156) |
| 存读档 | 组件保存产量、普通生长剩余时长或暂停时长；有活动剩余时长才由组件重新起普通计时。组件恢复后，Prefab 再还原种类、上限、间隔与剩余次数，重绘当前状态。保存时已焦或正燃烧，读档走烧尽回调 | [组件存档](../../../raw/current/scripts/components/harvestable.lua#L97-L114) [主机顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2020) [设施存档](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L283-L310) |

## 常见陷阱与限制

- **给物候选和消费资格分层。** `alltrader` 只让物品产生 `GIVE` 候选。即使物品能给，`AbleToAccept` 仍检查启用状态、拟态和宿主材料门禁。原厂未设置整堆交易，受理时依 `trader` 的默认数量消耗一件，再执行设施接线。[候选](../../../raw/current/scripts/componentactions.lua#L1438-L1447) [服务端动作](../../../raw/current/scripts/actions.lua#L2304-L2329) [组件受理](../../../raw/current/scripts/components/trader.lua#L104-L119) [数量与消耗](../../../raw/current/scripts/components/trader.lua#L129-L155)

## 验证记录

- 源码审阅（2026-11-21，Steam build `26474873`）覆盖主体与放置预览、投料与采收动作、技能、逐份定时、催熟、雪损、烧毁、锤拆及存档链。
- Steam build `26797476` 定向核对两个皮肤的注册、简中键、换皮与作物符号来源。
- 未实测游戏、多人动作表现、催熟期间跨档或积雪／点火同时发生的调度、实际附属资源效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
