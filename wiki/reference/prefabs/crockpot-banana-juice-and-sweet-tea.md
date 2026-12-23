---
title: "香蕉奶昔与舒缓茶（bananajuice、sweettea）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "香蕉奶昔按生熟香蕉件数取候选，舒缓茶要必忘我或干必忘我，并要甜味值与冰冻值。两道菜登记三种锅具，各有四种调味版。舒缓茶提供基础理智，并通过食用回调施加可刷新的理智回复。"
aliases: [bananajuice, bananajuice_spice_garlic, bananajuice_spice_sugar, bananajuice_spice_chili, bananajuice_spice_salt, sweettea, sweettea_spice_garlic, sweettea_spice_sugar, sweettea_spice_chili, sweettea_spice_salt, sweettea_buff, 香蕉奶昔, 舒缓茶, 甜茶, 必忘我泡茶, 舒缓茶理智回复]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/debuff.lua, components/debuffable.lua, components/eater.lua, components/edible.lua, components/lootdropper.lua, components/piratespawner.lua, components/stewer.lua, componentutil.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/forgetmelots.lua, prefabs/preparedfoods.lua, prefabs/primemate.lua, preparedfoods.lua, scheduler.lua, spicedfoods.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 香蕉奶昔与舒缓茶（bananajuice、sweettea）

## 快速判断

- 香蕉奶昔要生、熟香蕉合计至少两件，排除肉、鱼及怪物值。两件香蕉配冰块可同时通过冰香蕉冻唇蜜的测试，后者优先级更高。[奶昔和冰香蕉冻唇蜜](../../../raw/current/scripts/preparedfoods.lua#L555-L585)、[候选筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- 舒缓茶用必忘我或干必忘我，配有甜味值、冰冻值的原料。基础理智值为 +15，成功施加的 `sweettea_buff` 有独立计时，目标符合条件时每 2 秒回复 1 理智。[茶的定义](../../../raw/current/scripts/preparedfoods.lua#L880-L903)、[理智常量](../../../raw/current/scripts/tuning.lua#L2043-L2048)、[周期回调](../../../raw/current/scripts/prefabs/forgetmelots.lua#L129-L146)、[回复常量](../../../raw/current/scripts/tuning.lua#L5855-L5857)

## 注册与构造

| 基础成品 | 调味成品注册 | 简中键 |
|---|---|---|
| 香蕉奶昔 `bananajuice` | `bananajuice_spice_garlic`、`bananajuice_spice_sugar`、`bananajuice_spice_chili`、`bananajuice_spice_salt` | [BANANAJUICE](../../../raw/current/scripts/languages/chinese_s.po#L341760-L341762) |
| 舒缓茶 `sweettea` | `sweettea_spice_garlic`、`sweettea_spice_sugar`、`sweettea_spice_chili`、`sweettea_spice_salt` | [SWEETTEA](../../../raw/current/scripts/languages/chinese_s.po#L352995-L352997) |

两道基础菜随 `preparedfoods` 登记到普通烹饪锅 `cookpot`、便携烹饪锅 `portablecookpot` 和档案馆烹饪锅 `archive_cookpot`。四种调味版进入 `portablespicer` 配方表。基础表用原键赋名，调味表按基础键和香料后缀派生，最终均由 `Prefab(data.name, …)` 注册。显示名把基础简中名称代入调味模板，例如「蒜香舒缓茶」。[分表登记](../../../raw/current/scripts/cooking.lua#L189-L208)、[基础键赋名](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味名生成](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[派生入口](../../../raw/current/scripts/spicedfoods.lua#L80-L81)、[注册](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载表](../../../raw/current/scripts/prefablist.lua#L960)、[显示回调](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L37)、[接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L83-L88)、[名称解析](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

两道菜都挂 `fooddrink`，食性为 `FOODTYPE.VEGGIE`。`fooddrink` 由工厂加到实体上，玩家状态图的快吃分支据此选择饮用动画。构造与网络分界、主模拟组件的共用流程见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]。[奶昔配置](../../../raw/current/scripts/preparedfoods.lua#L572-L585)、[茶的配置](../../../raw/current/scripts/preparedfoods.lua#L880-L900)、[标签挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73-L79)、[主模拟动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6559-L6575)、[客户端预测动画](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L2980-L2989)

## 配方与基础收益

| 成品 | 配方测试 | 优先级 | 生命／饥饿／理智 | 基础保质／`cooktime` |
|---|---|---|---|---|
| 香蕉奶昔 | `cave_banana` 与 `cave_banana_cooked` 的总件数至少 2，无 `meat`、`fish`、`monster` | 1 | +8／+25／+33 | 15 游戏日／0.5 |
| 舒缓茶 | 有 `forgetmelots` 或 `forgetmelots_dried`，有 `sweetener` 和 `frozen`，无 `monster`、`veggie`、`meat`、`fish`、`egg`、`fat`、`dairy`、`inedible` | 1 | +3／0／+15 | 3 游戏日／1 |

三维取成品基础配置，食用时受新鲜度和食者结算影响。保质按满鲜度的食物定义计，烹饪时间另由锅具的时长倍率参与计算。共用流程见 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|锅料理新鲜度与保质]]。[奶昔数据](../../../raw/current/scripts/preparedfoods.lua#L572-L585)、[茶的数据](../../../raw/current/scripts/preparedfoods.lua#L880-L903)、[生命和理智常量](../../../raw/current/scripts/tuning.lua#L2031-L2048)、[保质和饥饿常量](../../../raw/current/scripts/tuning.lua#L2053-L2074)、[锅具计时](../../../raw/current/scripts/components/stewer.lua#L167-L172)、[食用结算](../../../raw/current/scripts/components/eater.lua#L198-L255)

- **奶昔按香蕉键计数。** 生香蕉与熟香蕉各给 1 果值，配方测试读两种键的件数。两种香蕉各 1、冰块 1、树枝 1 时，奶昔以优先级 1 通过测试，冰香蕉冻唇蜜以 2 通过，香蕉冻以 20 通过。锅具只保留最高优先级候选，三道香蕉菜在这组材料下的比较以香蕉冻居首。[生熟展开](../../../raw/current/scripts/cooking.lua#L46-L64)、[香蕉值](../../../raw/current/scripts/cooking.lua#L85-L87)、[树枝与冰块](../../../raw/current/scripts/cooking.lua#L133-L137)、[名称和标签汇总](../../../raw/current/scripts/cooking.lua#L217-L230)、[三道测试](../../../raw/current/scripts/preparedfoods.lua#L537-L585)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)
- **舒缓茶同时读名字和食材值。** 必忘我和干必忘我各带 1 装饰值，干品另带 1 干制值。食谱卡用必忘我 1、蜂蜜 1、冰块 2。蜜脾也提供甜味值。黄油的脂肪值和乳制品值会使测试失败。改用蜂王浆时，一件提供 3 甜味值。干必忘我 1、蜂王浆 1、冰块 2 会同时通过舒缓茶和[[reference/prefabs/crockpot-butterfly-muffin-and-taffy#配方与基础收益|太妃糖]]的测试，太妃糖的优先级 10 淘汰优先级 1 的舒缓茶。[鲜品标签](../../../raw/current/scripts/cooking.lua#L161-L161)、[干品标签](../../../raw/current/scripts/cooking.lua#L167-L171)、[甜味来源](../../../raw/current/scripts/cooking.lua#L97-L98)、[黄油与冰块](../../../raw/current/scripts/cooking.lua#L131-L137)、[茶的测试及卡片](../../../raw/current/scripts/preparedfoods.lua#L880-L903)、[太妃糖测试](../../../raw/current/scripts/preparedfoods.lua#L33-L46)、[优先级筛选](../../../raw/current/scripts/cooking.lua#L238-L265)

## 舒缓茶的理智回复与腹温

- `sweettea_buff` 由 `forgetmelots.lua` 独立注册，主模拟构造隐藏、非联网的效果实体，带 `keepondespawn`。客户端直接构造时调度 0 秒后移除。简中显示名取成品舒缓茶的 `NAMES.SWEETTEA`，状态无独立译名键。[构造与注册](../../../raw/current/scripts/prefabs/forgetmelots.lua#L162-L196)、[舒缓茶译名](../../../raw/current/scripts/languages/chinese_s.po#L352995-L352997)
- **食用先结算基础理智。** 主模拟工厂把 `oneatenfn` 交给 `edible`。食者通过 `PrefersToEat` 后，`eater` 先算并应用基础三维，随后调用 `edible:OnEaten`，由茶的回调请求添加 `sweettea_buff`。新鲜度可能改变基础理智结算，有效食用时周期回复仍由独立回调处理。[回调接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L123)、[食用门禁](../../../raw/current/scripts/components/eater.lua#L198-L205)、[理智结算](../../../raw/current/scripts/components/eater.lua#L233-L255)、[食用回调](../../../raw/current/scripts/components/eater.lua#L270-L276)、[有效理智值](../../../raw/current/scripts/components/edible.lua#L72-L94)、[回调触发](../../../raw/current/scripts/components/edible.lua#L183-L186)、[茶的回调](../../../raw/current/scripts/preparedfoods.lua#L895-L902)
- **状态持续和续杯。** `AddDebuff` 要求目标启用了效果，并通过死亡与玩家鬼魂检查。状态在主模拟开始 60 秒倒计时，首次周期回调在约 2 秒后调度。每次要求目标有生命组件且仍存活、有理智组件且无 `playerghost` 标签，符合条件时提交 +1 理智。目标死亡、检查失败或计时结束时停止。已有同名状态时复用原实体并重置计时和周期任务。[状态添加](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[死亡与鬼魂检查](../../../raw/current/scripts/componentutil.lua#L8-L20)、[同名状态处理](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[延长回调](../../../raw/current/scripts/components/debuff.lua#L53-L56)、[周期调度](../../../raw/current/scripts/entityscript.lua#L1545-L1552)、[首次延迟](../../../raw/current/scripts/scheduler.lua#L295-L300)、[周期与结束](../../../raw/current/scripts/prefabs/forgetmelots.lua#L129-L160)、[主模拟和计时接线](../../../raw/current/scripts/prefabs/forgetmelots.lua#L162-L192)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L19)、[回复常量](../../../raw/current/scripts/tuning.lua#L5855-L5857)
- **四种调味茶保留理智回调。** 蒜香、甜味和辣味先调用香料回调，再调用舒缓茶原回调。盐味沿用原回调。基础茶配置腹内温差 +40、持续 5 秒，食者带温度组件且食物仍有热度时按 `1 - chill` 缩放温差。辣味茶把持续配置延长至 15 秒并设 `nochill`。四种调味与保质字段的共用关系见 [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[茶的温度与回调](../../../raw/current/scripts/preparedfoods.lua#L880-L903)、[香料表](../../../raw/current/scripts/spicedfoods.lua#L17-L28)、[温度与回调派生](../../../raw/current/scripts/spicedfoods.lua#L47-L75)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[腹温结算](../../../raw/current/scripts/components/edible.lua#L188-L208)

## 关联机制导航

| 对象 | 与本页的关系 | 入口 |
|---|---|---|
| 生熟香蕉、必忘我和干必忘我 | 分别给两道菜提供被测试的实物键 | [[reference/prefabs/tropical-gathered-fruits|香蕉和熟香蕉]]、[[reference/prefabs/weeds|必忘我]]、[[reference/prefabs/dried-plants|干必忘我]] |
| 蜂蜜、冰块和黄油 | 蜂蜜、冰块给舒缓茶的甜味值和冰冻值，黄油触发排除条件 | [[reference/prefabs/honey|蜂蜜与蜂王浆]]、[[reference/prefabs/ice|冰块]]、[[reference/prefabs/butter#烹饪用途|黄油的烹饪用途]] |
| `stewer`、成品组件与饮用状态 | 按三种烹饪锅的配方表取候选。主模拟工厂挂载 `edible`、库存与腐败等共用组件。饮品状态读取 `fooddrink`，理智回调走食用结算 | [[reference/components/stewer]]、[[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件]]、[上锅求值](../../../raw/current/scripts/components/stewer.lua#L147-L147)、[组件装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L104-L157) |
| `sweettea_buff`、`honeyed` | `forgetmelots.lua` 导出独立回复实体，茶的食用回调负责请求添加。茶及调味版有 `honeyed`，普通熊獾可以在库存搜索分支读取 | [回复实体注册](../../../raw/current/scripts/prefabs/forgetmelots.lua#L194-L196)、[原标签及继承](../../../raw/current/scripts/preparedfoods.lua#L895-L900)、[调味浅拷贝](../../../raw/current/scripts/spicedfoods.lua#L25-L28)、[[reference/prefabs/crockpot-honey-meats#蜜汁标签与腹内温度|普通熊獾的条件]] |
| 香蕉奶昔的海盗掉落与藏宝点 | `primemate` 的共享随机掉落表有基础奶昔，条目的基础机会为 0.2，再由 `GetChance` 处理。创建当前海盗藏宝点时另有 0.5 的条件向生成列表加入 1–3 份 | [掉落表](../../../raw/current/scripts/prefabs/primemate.lua#L40-L44)、[掉落表接线](../../../raw/current/scripts/prefabs/primemate.lua#L367-L373)、[概率修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[机会抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[藏宝名单](../../../raw/current/scripts/components/piratespawner.lua#L592-L596)、[生成接线](../../../raw/current/scripts/components/piratespawner.lua#L615-L629) |

## 验证记录

- 整页源码审阅基准为 Steam build 26474873。Steam build 26797476 的定向核验覆盖 `sweettea_buff` 的注册、食用与调味回调、续期与停止、运行端和简中键。
- 2026-11-20 的整页审阅核对两道基础和八个调味注册、简中显示、锅表、两组候选反例、基础三维与保质、饮用动画分支，以及舒缓茶的理智回调、刷新条件和辣味腹温配置。
- 未覆盖全菜谱四槽组合、各角色食物修正、理智回复的到期同帧调度和跨存档行为、藏宝点的完整入藏与取出流程。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
