---
title: "肉串与火鸡正餐（kabobs、turkeydinner）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "肉串查树枝名称和不可食、怪物值上限；火鸡正餐查生鸟腿名称数量、肉类值和果蔬。两菜都有腹内升温配置，薇格弗德的火鸡正餐偏好也覆盖调味版。"
aliases: [kabobs, kabobs_spice_garlic, kabobs_spice_sugar, kabobs_spice_chili, kabobs_spice_salt, turkeydinner, turkeydinner_spice_garlic, turkeydinner_spice_sugar, turkeydinner_spice_chili, turkeydinner_spice_salt, 肉串, 火鸡正餐]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/foodaffinity.lua, components/perishable.lua, containers.lua, cooking.lua, languages/chinese_s.po, prefabs/preparedfoods.lua, prefabs/wathgrithr.lua, preparedfoods.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 肉串与火鸡正餐（kabobs、turkeydinner）

## 快速判断

- 肉串需要肉类值、实际树枝 `twigs`、至多 1 点不可食值和至多 1 点怪物值，优先级 5。火鸡正餐需要至少两份生鸟腿 `drumstick`、合计严格大于 1 的肉类值，还需水果值或至少 0.5 蔬菜值，优先级 10。锅中其他配方仍可竞争。[肉串配方](../../../raw/current/scripts/preparedfoods.lua#L143-L157)、[火鸡正餐配方](../../../raw/current/scripts/preparedfoods.lua#L224-L238)、[候选规则](../../../raw/current/scripts/cooking.lua#L238-L265)
- 两菜基础食性都是 `MEAT`，都有腹内升温配置。肉串的基础保质为 15 个游戏日，火鸡正餐为 6 日；辣味都设 `nochill`，火鸡正餐的热持续配置另从 10 秒增到 15 秒。[两菜温度与保质](../../../raw/current/scripts/preparedfoods.lua#L143-L157)、[火鸡正餐字段](../../../raw/current/scripts/preparedfoods.lua#L224-L238)、[保质常量](../../../raw/current/scripts/tuning.lua#L2056-L2059)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[辣味派生](../../../raw/current/scripts/spicedfoods.lua#L47-L58)

## 注册与构造

| 基础名与实际注册族 | 原版数据与名称 |
|---|---|
| 肉串 `kabobs`、`kabobs_spice_garlic`、`kabobs_spice_sugar`、`kabobs_spice_chili`、`kabobs_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L143-L158)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L346950-L346952) |
| 火鸡正餐 `turkeydinner`、`turkeydinner_spice_garlic`、`turkeydinner_spice_sugar`、`turkeydinner_spice_chili`、`turkeydinner_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L224-L239)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L353890-L353892) |

基础表将键写入 `name`，调味表拼接小写 `spice_*` 后缀，两表均由成品工厂用 `Prefab(data.name, …)` 注册。本页归属 10 个注册。原版简中取 `SPICE_*_FOOD` 模板插入基础菜名，例如「甜肉串」和「辣火鸡正餐」。共用初始化、出品及调味见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅料理共用工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|锅料理调味变体]]。[基础键](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[四款派生](../../../raw/current/scripts/spicedfoods.lua#L17-L45)、[工厂](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[格式化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)

## 配料门槛与基础收益

表中三维依次为生命／饥饿／理智，表示成品基础配置。实际食用值见本页角色偏好和共用的 [[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度链]]。[基础数值常量](../../../raw/current/scripts/tuning.lua#L2031-L2073)

| 料理 | 食谱 `test` 与优先级 | 基础三维／保质／烹饪时间系数 |
|---|---|---|
| 肉串 | 有肉类值和 `names.twigs`，`tags.monster` 缺省或 `<= 1`，`tags.inedible` 存在且 `<= 1`；优先级 5。[食谱](../../../raw/current/scripts/preparedfoods.lua#L143-L157) | 3／37.5／5；15 日；2 |
| 火鸡正餐 | `names.drumstick > 1` 且 `tags.meat > 1`，另满足 `tags.veggie >= 0.5` 或存在 `tags.fruit`；优先级 10。[食谱](../../../raw/current/scripts/preparedfoods.lua#L224-L238) | 20／75／5；6 日；3 |

- **肉串按键与总值同时检查。** 原版树枝贡献 1 点 `inedible`，加入第二个有正不可食值的配料会越上限。怪物值等于 1 仍过本菜的 `test`。如果鱼类标签、树枝及不可食值也让 [[reference/prefabs/crockpot-fishsticks-and-tacos#配料门槛与基础收益|炸鱼排条目 `fishsticks`]] 命中，则优先级 10 的后者会排除肉串；仍需按锅具规则比较其他候选。同类配方见 [[reference/prefabs/crockpot-fig-dishes#配料门槛与基础收益|无花果烤串]]。[树枝值](../../../raw/current/scripts/cooking.lua#L131-L135)、[肉串判定](../../../raw/current/scripts/preparedfoods.lua#L143-L146)、[炸鱼排判定](../../../raw/current/scripts/preparedfoods.lua#L79-L88)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L345620-L345622)、[候选筛选](../../../raw/current/scripts/cooking.lua#L249-L265)
- **生、熟鸟腿分别计名。** 生鸟腿和炸鸟腿都可通过普通锅槽位的食材登记检查，都加 0.5 肉类值，熟形态登记为 `drumstick_cooked`。配料别名表不合并这两个名字，因此炸鸟腿不能替代火鸡正餐所需的那两份生鸟腿。两份生腿的肉类值合计恰为 1，还须从其他槽位取得额外肉类值，同时满足果蔬门槛。[食材登记与熟形态](../../../raw/current/scripts/cooking.lua#L46-L65)、[鸟腿值](../../../raw/current/scripts/cooking.lua#L106-L109)、[普通锅槽位](../../../raw/current/scripts/containers.lua#L373-L375)、[别名及计数](../../../raw/current/scripts/cooking.lua#L177-L186)、[名称累加](../../../raw/current/scripts/cooking.lua#L217-L230)、[配方](../../../raw/current/scripts/preparedfoods.lua#L224-L227)

## 腹内温度与角色偏好

- 肉串与火鸡正餐的基础腹内温度差均为 40，时长分别为 15 和 10 秒。常规热食可在腐烂更新时积累 `chill`。食用时若要触发升温，食用者须有 `temperature` 组件且食物的 `chill < 1`，按本版配置传入 `40 × (1 - chill)` 与对应时长。辣味配置对两菜均设 `nochill`，保留肉串的 15 秒并把火鸡正餐提升到 15 秒。[肉串温度](../../../raw/current/scripts/preparedfoods.lua#L147-L154)、[正餐温度](../../../raw/current/scripts/preparedfoods.lua#L228-L235)、[温度常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[调味倍率表](../../../raw/current/scripts/tuning.lua#L4635-L4639)、[热食冷却](../../../raw/current/scripts/components/perishable.lua#L198-L205)、[冷却门禁](../../../raw/current/scripts/components/edible.lua#L238-L247)、[食用端](../../../raw/current/scripts/components/edible.lua#L183-L208)、[辣味配置](../../../raw/current/scripts/spicedfoods.lua#L47-L58)
- 薇格弗德给 `turkeydinner` 单独登记 1.2 的饥饿偏好。`foodaffinity` 还会通过调味表的 `basename` 匹配相同基础键，因此四款调味正餐也满足这一项。在食物保持新鲜的原版路径中，`edible:GetHunger` 对基础 75 应用 1.2，得到 90，随后由食用者继续结算。[角色接线](../../../raw/current/scripts/prefabs/wathgrithr.lua#L162-L171)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354680-L354682)、[偏好常量](../../../raw/current/scripts/tuning.lua#L2078-L2082)、[基础键与偏好选取](../../../raw/current/scripts/components/foodaffinity.lua#L56-L97)、[饥饿倍率消费](../../../raw/current/scripts/components/edible.lua#L96-L118)

## 关联机制导航

| 类型／对象 | 本页接入与条件 | 入口 |
|---|---|---|
| 锅具与 `stewer` | 基础菜进入 `cookpot`、`portablecookpot`、`archive_cookpot` 的候选表，四款变体由 `portablespicer` 生成 | [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|锅具分表与出品]]、[[reference/components/stewer]]；[表登记](../../../raw/current/scripts/cooking.lua#L189-L208) |
| 关联 Prefab | 树枝参与肉串的名称判定；生鸟腿与炸鸟腿同有肉类值，火鸡正餐数量门槛读取生腿名 | [[reference/prefabs/basic-gathered-materials|常用采集材料]]、[[reference/prefabs/drumstick|鸟腿与炸鸟腿]]；[树枝](../../../raw/current/scripts/cooking.lua#L131-L135)、[鸟腿](../../../raw/current/scripts/cooking.lua#L106-L109)、[两道判定](../../../raw/current/scripts/preparedfoods.lua#L143-L146)、[正餐判定](../../../raw/current/scripts/preparedfoods.lua#L224-L227) |
| 组件与 helper | 两菜分别传 `med` 及缩放 0.55、0.75 的浮水配置；主模拟共用 `edible`、库存、堆叠、腐烂及其他成品组件。调味版本使用共用餐盘及浮水参数 | [[reference/prefabs/crockpot-everyday-meats#关联机制导航|成品组件与辅助挂载]]；[肉串水上外观](../../../raw/current/scripts/preparedfoods.lua#L154-L157)、[正餐水上外观](../../../raw/current/scripts/preparedfoods.lua#L235-L238)、[变体参数](../../../raw/current/scripts/spicedfoods.lua#L39-L45)、[工厂挂载](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94)、[组件装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L157) |
| 食用端 | 正餐的调味版本由基础键获得相同角色偏好；温度字段在进食回调另行消费 | [[reference/components/foodaffinity#结算与生命周期|食物偏好]]、[[reference/components/temperature|角色温度]]；[基础键回退](../../../raw/current/scripts/components/foodaffinity.lua#L56-L79)、[温度调用](../../../raw/current/scripts/components/edible.lua#L201-L208) |

## 验证记录

- 源码审阅：2026-11-19，Steam build 26474873。核对十个注册和简中显示、树枝及生熟鸟腿进锅判定、基础数值与优先级、腹内温度及正餐调味版的角色偏好。
- 未覆盖：所有四槽组合和模组配方、其他角色和进食事件、热食完整运行时温程、动画与贴图资产实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
