---
title: "农业、造林与研究书（book_gardening、book_horticulture、book_horticulture_upgraded、book_silviculture、book_research_station）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "五本成长／研究类技能书的目标筛选、催长分支与数值，附园艺书的隐藏施法实体 book_horticulture_spell：目标集合按标签分三套，扩展园艺书 15 目标且带 tending，研究书给 16 格内玩家 +2 三系临时科技。"
aliases: ["book_gardening", "应用园艺学", "园艺书", "book_horticulture", "园艺学简编版", "book_horticulture_upgraded", "园艺学扩展版", "升级园艺书", "book_silviculture", "应用造林学", "造林书", "book_research_station", "万物百科", "研究书", "book_horticulture_spell", "技能书", "读书", "book_research_station_howto", "天才的生存之道", "book_silviculture_livinglog", "被诅咒的造林学"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/books.lua", "components/book.lua", "components/reader.lua", "components/builder.lua", "components/pickable.lua", "components/growable.lua", "prefabs/farm_plants.lua", "prefabs/spiderden.lua", "stategraphs/SGwilson.lua", "actions.lua", "componentactions.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "recipes.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 农业、造林与研究书（book_gardening、book_horticulture、book_horticulture_upgraded、book_silviculture、book_research_station）

本页覆盖 `books.lua` 的四个成长注册、一个研究注册，以及只由园艺书生成的施法实体 `book_horticulture_spell`。工厂、READ 阅读链与物品属性见 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]。

## 快速判断

- 职责与适用：成长书（园艺两版共用一套规则）把 30 格内的植物／树推进生长（或按分支切片），研究书给 16 格内玩家一次性临时科技。成长真正怎么长由目标自身的组件分支决定，书只负责选目标与排队。[成长判定](../../../raw/current/scripts/prefabs/books.lua#L49-L113)
- 优先使用：查目标集合差异看[成长书的目标集合](#成长书的目标集合)；查基础／扩展园艺书看[两版园艺书的差异](#两版园艺书的差异)；查隐藏施法实体与读档续跑看[园艺书的施法实体](#园艺书的施法实体bookhorticulturespell)。
- 重要副作用：`book_gardening` 与 `book_silviculture` 对范围内的每个命中对象各排一次成长（前者无目标也算成功，后者报 `NOSILVICULTURE`）；两本园艺书的 10／15 是**成功推进次数上限**：候选经组件细筛后只要还有人，阅读就成功（随后目标可能全部长不动），细筛后为空才失败。[排队](../../../raw/current/scripts/prefabs/books.lua#L115-L128)
- 修改边界：不展开 `growable`／`pickable`／`crop`／`harvestable` 各自完整生命周期，也不展开农田养分与作物品质；成品归农业系列页。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `book_gardening` | `MakeBook` → 共用 `fn`，无专属初始化 | 5 次、−33／−33；无 `fx`；`fn` 取 30 格内除 `pickable`／`stump`／`withered`／`barren`／`INLIMBO` 外的全部实体，先随机长一个，其余在 `1-1/(n+1)` 秒窗口内随机错开；无论有多少目标都返回成功。[定义](../../../raw/current/scripts/prefabs/books.lua#L442-L460) |
| `book_horticulture` | 同上 | 5 次、−33／−33；`fx_under="plants_small"`、`deps book_horticulture_spell`；`fn` 调 `do_book_horticulture_spell(x, z, TUNING.BOOK_GARDENING_MAX_TARGETS)`（本版 10）；细筛后无目标 `NOHORTICULTURE`。[定义](../../../raw/current/scripts/prefabs/books.lua#L472-L481) |
| `book_horticulture_upgraded` | 同上 | 3 次、−33／−50；`fx_under="plants_big"`、层音效第 22 帧；`fn` 调 `do_book_horticulture_spell(x, z, TUNING.BOOK_GARDENING_UPGRADED_MAX_TARGETS, true)`（本版 15），多一个 `maximize`；细筛后无目标同样失败。[定义](../../../raw/current/scripts/prefabs/books.lua#L493-L503) |
| `book_silviculture` | 同上 | 5 次、−33／−33；`fx_under="roots"`、层音效第 17 帧；`fn` 取 30 格内有 `leif`／`silviculture`／`tree`／`winter_tree` 的实体并排除 `magicgrowth`／`player`／`FX`／`pickable`／`stump`／`withered`／`barren`／`INLIMBO`／`ancienttree`，再筛出有 `pickable`／`crop`／`growable`／`harvestable` 组件或 `leif` 标签者；无目标 `NOSILVICULTURE`。[定义](../../../raw/current/scripts/prefabs/books.lua#L515-L546) |
| `book_research_station` | 同上 | 3 次、−33／+33；`deps` 两版研究台 FX，由 `fn` 逐玩家生成；16 格内每个存活可见玩家各得 `{SCIENCE=2, MAGIC=2, SEAFARING=2}` 的临时科技加成，没有目标检查，恒返回成功。[定义](../../../raw/current/scripts/prefabs/books.lua#L934-L951) |
| `book_horticulture_spell` | `Prefab("book_horticulture_spell", book_horticulture_spell_fn)` 单独注册，非物品 | 不联网、不渲染：客户端生成后立即自删（0 秒任务），服务端 `Hide()` 并加 `CLASSIFIED`；只带 Transform 与存读档回调。[工厂](../../../raw/current/scripts/prefabs/books.lua#L156-L177) [导出](../../../raw/current/scripts/prefabs/books.lua#L1095) |

名称取自 `chinese_s.po`：应用园艺学、园艺学简编版、园艺学扩展版、应用造林学、万物百科；施法实体没有 NAMES 条目。[GARDENING](../../../raw/current/scripts/languages/chinese_s.po#L342620-L342621) [HORTICULTURE](../../../raw/current/scripts/languages/chinese_s.po#L342625-L342626) [HORTICULTURE_UPGRADED](../../../raw/current/scripts/languages/chinese_s.po#L342630-L342631) [SILVICULTURE](../../../raw/current/scripts/languages/chinese_s.po#L342660-L342661) [RESEARCH_STATION](../../../raw/current/scripts/languages/chinese_s.po#L342655-L342656)

### 书籍皮肤

这两款皮肤各自对应造林书与研究书的物品宿主，阅读沿用宿主的催长或临时科技回调。换肤与持书外观见 [[reference/prefabs/books-creature-and-web#书籍皮肤|书籍皮肤共用链]]。 [皮肤目录](../../../raw/current/scripts/prefabskins.lua#L356-L363)

造林书与研究书的原版配方均设置 `builder_tag="bookbuilder"`。薇克巴顿自带这个标签，菜单制作与读者条件见 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]。 [配方](../../../raw/current/scripts/recipes.lua#L272-L273)

| 物品宿主 | 皮肤注册／简中名 |
|---|---|
| `book_research_station` | `book_research_station_howto`（天才的生存之道）。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2609-L2618) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398090-L398092) |
| `book_silviculture` | `book_silviculture_livinglog`（被诅咒的造林学）。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2620-L2629) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398095-L398097) |

### 成长书的目标集合

园艺两版共用一套筛选，实际是三套；30 格内先按标签粗筛，再按组件细筛。“`pickable`”是 `pickable` 组件在**当前可采**时才加的标签，不是组件本身，所以采空的灌木仍在候选内，成熟待采的反而被排除。[标签组](../../../raw/current/scripts/prefabs/books.lua#L19-L23) [可采标签](../../../raw/current/scripts/components/pickable.lua#L1-L7)

| 书 | 粗筛（`FindEntities` 的 must／cant） | 细筛 | 每个目标的处理 |
|---|---|---|---|
| `book_gardening` | 无 must；cant `pickable`／`stump`／`withered`／`barren`／`INLIMBO` | 无（全部进 `trygrowth`） | 各自一次 `trygrowth`，错峰执行[筛选](../../../raw/current/scripts/prefabs/books.lua#L448-L458) |
| `book_horticulture`／`_upgraded` | must（oneof）`plant`／`lichen`／`oceanvine`／`mushroom_farm`／`kelp`；cant 另含 `magicgrowth`／`player`／`FX`／`leif`／`pickable`／`stump`／`withered`／`barren`／`INLIMBO`／`silviculture`／`tree`／`winter_tree` | 有 `pickable`／`crop`／`growable`／`harvestable` 之一 | 交给施法实体，按目标数逐个 `trygrowth`[筛选](../../../raw/current/scripts/prefabs/books.lua#L179-L190) |
| `book_silviculture` | must（oneof）`leif`／`silviculture`／`tree`／`winter_tree`；cant 另含 `magicgrowth`／`player`／`FX`／`pickable`／`stump`／`withered`／`barren`／`INLIMBO`／`ancienttree` | 有 `pickable`／`crop`／`growable`／`harvestable` 之一，或有 `leif` 标签 | 各自一次 `trygrowth`，错峰执行[筛选](../../../raw/current/scripts/prefabs/books.lua#L524-L542) |

对两本园艺书与造林书，阅读成败在此之前就已确定：标签粗筛与组件细筛后还有人选就返回成功（即使随后每个目标都未通过下面的生长条件），细筛后为空才失败；`book_gardening` 不筛组件，候选为空也照样成功。`trygrowth` 的分支顺序决定“长”还是“睡”：无效／limbo／枯萎直接失败；`leif` 标签只做 `sleeper:GoToSleep(1000)` 并算成功；`maximize` 先做 `MaximizePlant`；`growable` 分支只在该组件 `magicgrowable` 为真、或目标带 `tree`／`winter_tree` 且非 `stump` 时进入（组件默认 `magicgrowable` 为 nil，蜘蛛巢这类只有 `growable` 的目标会被跳过、继续走后面的 pickable／crop／harvestable），进入后优先 `simplemagicgrower`，其次 `domagicgrowthfn`（扩展园艺书会给 2 秒 `magic_growth_delay`），再次普通 `DoGrowth`；`pickable` 已完成交互的对象失败，否则 `FinishGrowing` 并 `ConsumeCycles(1)`；`crop` 在 `rate>0` 时 `DoGrow(1/rate, true)`；最后只处理带 `mushroom_farm` 标签且可收的 `harvestable`。[顺序](../../../raw/current/scripts/prefabs/books.lua#L49-L113) [分支条件](../../../raw/current/scripts/prefabs/books.lua#L66-L82) [默认值](../../../raw/current/scripts/components/growable.lua#L22) [蜘蛛巢](../../../raw/current/scripts/prefabs/spiderden.lua#L795)

### 两版园艺书的差异

| 项目 | `book_horticulture` | `book_horticulture_upgraded` |
|---|---|---|
| 使用次数 | 5 | 3 |
| 阅读／翻阅理智 | −33／−33 | −33／−50 |
| 目标上限 | 10 | 15 |
| `maximize` | 否 | 是：`farmplanttendable:TendTo()`、置 `magic_tending`、按 `plant_def.nutrient_consumption×6` 补回养分；`domagicgrowthfn` 走 2 秒延迟 |
| 读书层 FX | `plants_small` | `plants_big` |

数值与分支证据：[两版 def](../../../raw/current/scripts/prefabs/books.lua#L493-L503) [maximize](../../../raw/current/scripts/prefabs/books.lua#L33-L46) [延迟消费](../../../raw/current/scripts/prefabs/farm_plants.lua#L576-L632) [上限](../../../raw/current/scripts/tuning.lua#L5862) [扩展上限](../../../raw/current/scripts/tuning.lua#L6851)

### 园艺书的施法实体（`book_horticulture_spell`）

阅读时 `fn` 只负责收集目标并生成一个隐藏实体（细筛后为空则不生成、直接失败）；`_targets` 是当时筛出的实体列表，`_count` 是还允许成功的次数（10 或 15），`_maximize` 标记是否走扩展分支。`GrowNext` 每轮弹出一个目标，`trygrowth` 失败就继续弹下一个、不扣 `_count`；成功且 `_count>1` 时减一并预约 0.1–0.4 秒后的下一轮，`_count` 用尽或目标耗尽即自删。[入口](../../../raw/current/scripts/prefabs/books.lua#L179-L201) [推进](../../../raw/current/scripts/prefabs/books.lua#L115-L128)

实体把 `_targets` 的 GUID、`_count`、`_maximize` 写进存档，读档后按实体引用重建队列并延迟 0.3 秒内的随机时刻继续。注意读档回调写的是 `inst._maximize = inst.maximize`（未读 `data.maximize`），而工厂从未设置 `inst.maximize`，所以中断过的扩展园艺书剩余目标会按普通催长处理。[存档](../../../raw/current/scripts/prefabs/books.lua#L130-L154)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`growable`／`pickable`／`crop`／`harvestable` | 成长分支的实际执行者 | 全在服务端；标签与组件状态决定能走到哪条分支 | [判定](../../../raw/current/scripts/prefabs/books.lua#L66-L112)；[[reference/components/growable]] |
| 组件：`farmplanttendable`／农田养分 | 扩展园艺书的 tending 与补肥 | 只对带 `farmplantstress` 的农田作物生效 | [maximize](../../../raw/current/scripts/prefabs/books.lua#L33-L46) |
| 组件：`builder` | 研究书发临时科技 | `GiveTempTechBonus` 按次计数；制作（放置类在 `BufferBuild` 缓冲时、制作类在完成回调时）只有在必须依赖临时科技（无临时科技时既不会做、也不能就地原型）时才 `ConsumeTempTechBonuses` 减一层 | [加成](../../../raw/current/scripts/components/builder.lua#L191-L220) [消耗条件](../../../raw/current/scripts/components/builder.lua#L989-L1003) [放置时点](../../../raw/current/scripts/components/builder.lua#L1151-L1154) |
| SG：`book`→`book2` | 成长书的读条 | 主章节已说明；层 FX 与音效由 def 决定 | [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|主章节]]；[[reference/prefabs/fx_book_mount]] |
| 关联 Prefab：`book_horticulture_spell` | 两本园艺书的实际催长执行者 | 仅主模拟存在，隐藏且不联网 | [工厂](../../../raw/current/scripts/prefabs/books.lua#L156-L177) |
| 关联 Prefab：`fx_book_research_station`／`_mount` | 研究书的玩家特效 | `deps` 声明，按骑乘选型 | [生成](../../../raw/current/scripts/prefabs/books.lua#L943-L949) |

## 典型接入

### 让自定义作物进入园艺书的目标集合

目标模组 `modmain.lua`，无新资源：给自定义植物补上园艺书粗筛要求的标签，使它进入 `plant` 这一组候选。不需要改 `books.lua`，也不要复制 `trygrowth`。[粗筛](../../../raw/current/scripts/prefabs/books.lua#L180-L186)

```lua
AddPrefabPostInit("my_mod_crop", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    inst:AddTag("plant")
end)
```

只加标签只解决“被选中”，还要同时满足：不在 cant 列表里（尤其成熟可采时会被 `pickable` 挡掉）、具备 `pickable`／`crop`／`growable`／`harvestable` 之一、且目标能走到对应分支（`crop` 需要 `rate>0`，`pickable` 要先采空）。`book_gardening` 不走标签粗筛，它按 cant 列表收全体实体，只要不在 cant 列表里，同一株也会进入它的候选。[细筛](../../../raw/current/scripts/prefabs/books.lua#L182-L190)

## 常见陷阱与限制

- **把三套筛选当成一套**：`book_gardening` 收“除 pickable／stump／withered／barren／limbo 外的一切”，园艺书只认 `plant`／`lichen`／`oceanvine`／`mushroom_farm`／`kelp`，造林书认 `leif`／`silviculture`／`tree`／`winter_tree`；把园艺书的目标规则套到另外两本会错判可作用对象。[筛选](#成长书的目标集合)
- **升级版换来的不是更多耐久**：扩展园艺书 3 次、基础版 5 次；升级换来的是 15 个目标、tending 与补肥。[次数](../../../raw/current/scripts/prefabs/books.lua#L493-L494)
- **造林书遇到树精只催眠不催长**：带 `leif` 标签的目标走 `sleeper:GoToSleep(1000)` 分支，算成功但不会成长；`book_gardening` 同样会催眠范围内的树精。[leif 分支](../../../raw/current/scripts/prefabs/books.lua#L57-L60)
- **无目标时不一定扣次数**：`book_gardening` 恒返回成功（照样扣 1 次）；两本园艺书与造林书在细筛后目标为空时分别返回 `NOHORTICULTURE`／`NOSILVICULTURE`，不扣次数；候选非空但一个也没长成，仍算成功并扣次。[空集](../../../raw/current/scripts/prefabs/books.lua#L188-L190)
- **研究书的 +2 不叠等级**：重复阅读只增加“可消耗层数”，三系临时加值始终是 2；只有必须依赖临时科技才做得出的配方才会消耗一层（已学会或可就地原型的配方不消耗），层数归零才清空。[计数](../../../raw/current/scripts/components/builder.lua#L196-L220) [消耗条件](../../../raw/current/scripts/components/builder.lua#L989-L1003)
- **读档会丢掉扩展园艺书的最大化**：读档回调没有采用存档里的 `maximize`，中断后剩余目标按普通催长处理。[回调](../../../raw/current/scripts/prefabs/books.lua#L141-L154)

## 验证记录

- 整页基线为 Steam build `26474873`。用 `26797476` 核验「书籍皮肤」的两个注册、物品宿主、`SKIN_NAMES` 译名与原版配方的制作者标签。
- 源码审阅：2026-11-16，Steam buildid 26474873。核对五个注册的 def 与 `fn`、`trygrowth`／`MaximizePlant`／`GrowNext` 分支、施法实体的存读档、三套标签筛选、`builder` 临时科技计数；未覆盖：`growable`／`crop` 内部成长时长、农田养分与品质结算。
- 名称核对：`chinese_s.po` 的 `STRINGS.NAMES.BOOK_*` 五键逐字比对；`book_horticulture_spell` 无 NAMES 条目。
- 游戏运行：未运行；目标数量与错峰、扩展园艺书的 tending／补肥、施法实体读档续跑与树精催眠待实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
