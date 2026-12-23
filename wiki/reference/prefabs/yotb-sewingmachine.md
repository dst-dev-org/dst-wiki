---
title: "缝纫机（yotb_sewingmachine）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "牛年时装赛的缝纫机：3 槽容器只收款式碎片，塞满后按 yotb_costumes 的配方缝出牛皮肤蓝图（约 20 秒、无效配方走拒绝退料）；4 锤拆除只散落容器内容、本体无返还配方，烧毁走 structure=true 留焦壳（焦壳再锤只赌 40% 木炭）；部署包不堆叠、基础燃料值 45。缝制结算语义见 yotb_sewer 组件页，本页写设施侧。"
aliases: ["yotb_sewingmachine", "yotb_sewingmachine_item", "yotb_sewingmachine_item_placer", "缝纫机", "缝纫机套装", "Sewing Machine", "牛年缝纫机", "时装缝制台"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotb_sewingmachine.lua", "prefabs/yotb_beefaloshrine.lua", "containers.lua", "yotb_sewing.lua", "yotb_costumes.lua", "components/yotb_sewer.lua", "components/fueled.lua", "prefabs/firepit.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabutil.lua", "actions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 缝纫机（yotb_sewingmachine）

## 快速判断

- 职责与适用：牛年（Year of the Beefalo）的服装缝制设施，一个文件返回 3 个注册（结构、套装、放置预览）。结构＝`container`（3 槽，只收带 `yotb_pattern_fragment` 标签的款式碎片）＋`yotb_sewer` 缝制组件：塞满并按按钮/动作 `YOTB_SEW` 后按 `yotb_sewing.lua` 配方表结算出 `war_blueprint` 等 9 种牛皮肤蓝图之一；缝制动作与配方语义归 [[reference/components/yotb_sewer]]，碎片来源见 [[reference/prefabs/yotb-dolls]]。[返回块](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L210-L212)、[容器定义](../../../raw/current/scripts/containers.lua#L292-L340)
- 优先使用：想加自定义缝纫配方往 `require("yotb_sewing").recipes` 追加表项（见[典型接入](#典型接入)）；查缝制流程／拒绝／存档语义看 [[reference/components/yotb_sewer]]；查拆除／烧毁差异看[常见陷阱与限制](#常见陷阱与限制)。
- 重要副作用：拆除先灭火、再 `container:DropEverything` 散落容器内容，然后 `DropLoot`——**本体没有 `DeconstructRecipe`，散落的之外什么都不返**；`MakeMediumBurnable(inst, nil, nil, true)` 第 4 参 `structure=true`，烧毁走 `DefaultBurntStructureFn` 留焦壳（掉空并移除容器、限锤 1 下），是本批牛年设施里唯一有烧毁壳的；**烧毁不会取消进行中的缝制任务**（`StopSewing` 未被原版接线，三条结局见[常见陷阱与限制](#常见陷阱与限制)）。[拆除](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L26-L41)、[可燃](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L201-L202)
- 修改边界：配方数据与缝制时长不在本文件（`yotb_costumes.costumes` × `yotb_sewing.lua`）；容器槽位／过滤在 `containers.lua`；开缝入口分三层，条件互不相同——场景候选按 yotb_sewer 的注册入口（右键＋"满且关"标签或自己打开的满箱，排除烧毁与骑乘），容器按钮只查满箱，`ACTIONS.YOTB_SEW.fn` 才查 `sewingmachine` 标签／缝制态／他人开箱占用／CanSew；三层都不读活动期（见[容器与开缝动作](#注册与构造)）。[场景候选](../../../raw/current/scripts/componentactions.lua#L1010-L1022)、[动作实现](../../../raw/current/scripts/actions.lua#L5588-L5604)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotb_sewingmachine`（结构，building） | `fn`：障碍物理 0.5、缩放 0.9、`structure`＋`sewingmachine` 标签、bank `beefalo_sewingmachine`／build `yotb_beefalo_sewingmachine`、雪覆盖 pristine → 主模拟：container(WidgetSetup)＋yotb_sewer(4 个表现回调)＋inspectable＋lootdropper＋workable(HAMMER 4)＋hauntable(HAUNT_TINY)＋雪覆盖＋月雹堆积 → `MakeMediumBurnable(inst, nil, nil, true)`＋`MakeSmallPropagator` → OnSave/OnLoad(burnt) | [fn](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L141-L208)、[回调装配](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L179-L183) |
| `yotb_sewingmachine_item`（套装，item） | `MakeDeployableKitItem` 传：floatable `{size="med", scale=0.77}`、`{fuelvalue=TUNING.MED_FUEL}`；**未传 `deployable_data`（走默认部署回调）也未传 `stack_size`（不堆叠）**。工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本页只记差异 | 基础燃料值 `MED_FUEL`＝45；包本体燃烧走工厂 `MakeSmallBurnable` 默认 10 秒、`DefaultBurntFn`（地面掉 1 个 ash、海面不掉）。[注册](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L211)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1685) |
| `yotb_sewingmachine_item_placer` | `MakePlacer("beefalo_sewingmachine", "yotb_beefalo_sewingmachine", "placer")`，无附加环／播报 | [placer](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L212) |

名称经简中 `.po` 精确键核验：`YOTB_SEWINGMACHINE`＝缝纫机、`YOTB_SEWINGMACHINE_ITEM`＝缝纫机套装。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355695-L355702)

### 容器与开缝动作

容器定义见 [containers.lua](../../../raw/current/scripts/containers.lua#L292-L340)。3 槽（`ui_chest_3x1`）、`acceptsstacks=false`（碎片一件一槽，3 件满）、`itemtestfn` 只放行带 `yotb_pattern_fragment` 标签的物品。开缝入口分三层，条件互不相同：

- **场景动作候选**（[componentactions](../../../raw/current/scripts/componentactions.lua#L1010-L1022)，随 yotb_sewer 组件经 action 组件网络同步到客户端）：**右键**＋目标无 `burnt` 标签＋玩家非骑乘＋（`readytosew` 标签**或** replica 容器满且**是该玩家自己打开的**）才出候选；不看 `sewingmachine` 标签、不看活动期。由此可判：满箱且无人打开时，任何玩家右键都见 `YOTB_SEW`；满箱被某玩家打开时只有打开者本人见（`readytosew` 已被 `onopen` 摘除、`IsOpenedBy` 对他人不成立），其他玩家看不到；骑乘者一律看不到。
- **容器按钮**（[buttoninfo](../../../raw/current/scripts/containers.lua#L316-L340)）：`validfn` 只查 replica 容器满（不查标签、开关状态与骑乘），客户端点击发 `DoWidgetButtonAction` RPC、服务端执行同一动作。
- **动作执行**（[ACTIONS.YOTB_SEW.fn](../../../raw/current/scripts/actions.lua#L5588-L5604)，仅主模拟）：查 `sewingmachine` 标签；缝制中则直接按"成功"跳过；容器被**他人**打开报 `INUSE`；`CanSew`（容器存在且满）不过则失败；全过才 `StartSewing`。

三层都没有牛年活动门禁。`yotb_sewer` 在"满且关"时打 `readytosew` 标签（[标签维护](../../../raw/current/scripts/components/yotb_sewer.lua#L3-L13)）。

## 典型接入

### 给缝纫机追加自定义配方

- 前提与选择：配方表在模块级数组 `recipes` 里，`IsRecipeValid`／`CalculateRecipe` 每次调用时遍历它——放原料只是入箱（`itemtestfn` 只看标签），**开缝（`StartSewing`）才做配方匹配**。Mod 环境注入了 `require` 与 `table`（[CreateEnvironment](../../../raw/current/scripts/mods.lua#L263-L275)），`modmain.lua` 顶层 `require("yotb_sewing")` 后 `table.insert` 追加即可，无需 postinit；正常启动顺序是 modmain 先执行（[LoadMods](../../../raw/current/scripts/main.lua#L399) → [modmain 加载](../../../raw/current/scripts/mods.lua#L526-L547)）、标准 prefab 文件后注册（[gamelogic 注册循环](../../../raw/current/scripts/gamelogic.lua#L230-L239)），此时追加的条目可被缝纫机模块的依赖扫描收进表（`require` 返回同一份缓存模块表）；若在缝纫机 prefab 文件首次加载**之后**才追加，则不会自动补进已构造的依赖表（运行时匹配不受影响）。`modmain` 在加载此模组的进程中执行，各进程修改各自 Lua 环境里的模块表；缝制产物由主模拟结算。产出 prefab 必须真实注册。`test` 收到的是"prefab 名 → 数量"表，`priority` 高者优先（[结算](../../../raw/current/scripts/yotb_sewing.lua#L22-L63)、[收料](../../../raw/current/scripts/components/yotb_sewer.lua#L100-L106)）。
- 生效与撤销：结算读的是**开缝那一刻**的 `recipes` 表；删除配方行即可撤销，已缝出的产物不受影响。旧档未完成的缝制任务在 `OnLoad` 里按存档的产物与剩余时间续排、不重查配方表——删除配方后，旧任务仍会尝试生成存档里的产物，前提是产物仍可生成且结算环境有效（[OnLoad](../../../raw/current/scripts/components/yotb_sewer.lua#L160-L198)）。缝制时长取配方的 `time`（缺省 1 秒）。

```lua
-- modmain.lua（追加到当前 Lua 进程的配方表，缝制由主模拟结算）
local sewing = require("yotb_sewing")

table.insert(sewing.recipes, {
    test = function(ingredients)
        return ingredients["yotb_pattern_fragment_1"] ~= nil
            and ingredients["yotb_pattern_fragment_1"] > 0
            and ingredients["yotb_pattern_fragment_2"] ~= nil
            and ingredients["yotb_pattern_fragment_2"] > 0
            and ingredients["yotb_pattern_fragment_3"] ~= nil
            and ingredients["yotb_pattern_fragment_3"] > 0
    end,
    priority = 10, -- 高于原版 1～3，避免被三件套组合抢先匹配
    time = 5,      -- 秒；缺省 1
    prefab_name = "nightcaphat",
    skins = nil,
})
```

- 调整与验证：正常启动顺序下（modmain 先于标准 prefab 注册），本示例的追加条目会被 `yotb_sewingmachine.lua` 的 `prefabs` 依赖扫描收进（[扫描](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L22-L24)）；依赖表只是预载声明，`SpawnPrefab` 不依赖它——产出未注册时才会在结算任务 `dosew` 内报错（[SpawnPrefab 无 nil 检查](../../../raw/current/scripts/components/yotb_sewer.lua#L46-L48)），`done`／`canbeopened=true`（[yotb_sewer.lua#L55-L57](../../../raw/current/scripts/components/yotb_sewer.lua#L55-L57)）不再执行，任务没能把 `StartSewing` 设下的 `canbeopened=false` 改回可开状态。游戏内复现步骤（本页未实测）：`c_spawn("yotb_sewingmachine")` 放置结构，`yotb_pattern_fragment_1/2/3` 三种碎片各取一件放入 3 槽（`c_give` 后手放），按容器按钮或对结构右键执行 `YOTB_SEW`，5 秒后（结算读取本配方 `time=5`）检查弹出的 `nightcaphat`。容器 `itemtestfn` 不变，碎片之外的原料塞不进去；要收别的原料需同步改 `containers.lua` 的 `params.yotb_sewingmachine.itemtestfn`。

## 常见陷阱与限制

- **边界：锤击不返套装**——结构无 `DeconstructRecipe`（`recipes.lua` 中仅 `yotb_post` 有，[对照](../../../raw/current/scripts/recipes.lua#L1634)），`DropLoot` 的配方返还链落空，拆除只散落容器内容；拆解魔杖也因目标不在 `AllRecipes` 而无法施放（工厂通则的"目标须在 AllRecipes"门槛，见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]）。想给玩家留后路要自己补返还逻辑。
- **边界：烧毁流程与摆件族相反**——本结构 `structure=true`：烧毁即 `DefaultBurntStructureFn` 打 `burnt` 标签、播 `burnt` 动画、关小地图图标、容器掉空、`workable` 限 1 锤（[实现](../../../raw/current/scripts/standardcomponents.lua#L52-L70)）；焦壳再锤走的 `DropLoot` 因无配方而只剩"40% 概率掉 1 木炭"（[木炭分支](../../../raw/current/scripts/components/lootdropper.lua#L252-L254)），`BURNT_HAMMER_LOOT_PERCENT` 0.25 档没有配方可打折、实际不生效。存读档用 `data.burnt` 复现焦壳（[存读](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L124-L134)）。这与本批玩偶摆件"烧尽即消失"是两套行为，别混写。
- **边界：缝制任务没有烧毁取消接线**——组件提供 `StopSewing(reason)`（`reason=="fire"` 时取消任务并把已定产物原样投放，[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L130-L147)），但**原版设施没接**：`DefaultBurntStructureFn` 只停 stewer/dryer/grower 等并"掉空＋关闭＋移除"容器，不调 yotb_sewer（[实现](../../../raw/current/scripts/standardcomponents.lua#L52-L130)、[容器段](../../../raw/current/scripts/standardcomponents.lua#L80-L84)；全仓检索 `StopSewing(` 仅组件定义一处）。结构先烧尽而缝制任务仍挂时的三条路径：①正常配方任务到点走 `dosew`——先 `SpawnPrefab` 抛出产物、随后写 `container.canbeopened` 撞上已被移除的容器**报错**（产物已落地，容器锁死态随容器一起消失）；②拒绝任务到点走 `doreject`——`DropEverything` 直接访问缺失容器**报错**（原装碎片已随烧毁掉出，无产物）；③趁焦壳还在补最后一锤——宿主 `Remove`，挂着的任务随实体取消（无报错、无产物）。锤击**未烧毁**的结构走 `onhammered`：先灭火、再散落容器（缝制开始时容器已被 `DestroyContents` 清空，见 [[reference/components/yotb_sewer]]），缝制任务挂在结构上、结构删除即中断；产物只在正常完成时弹出。[dosew](../../../raw/current/scripts/components/yotb_sewer.lua#L38-L58)、[doreject](../../../raw/current/scripts/components/yotb_sewer.lua#L60-L72)
- **边界：没有活动期门禁**——结构构造、容器参数、场景动作候选、容器按钮与动作执行五处都不读 `IsSpecialEventActive`；货源门禁在神龛侧：套装配方 `BEEFOFFERING_THREE` 只在皮弗娄牛神龛（投喂牛肉毛解锁 prototyper）附近可造（[配方](../../../raw/current/scripts/recipes.lua#L1160)、[神龛树](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L37)），配方 `nounlock=true`。
- **误区：`fuelvalue` 是燃烧时长**——套装的 `MED_FUEL`＝45 是**燃料值**（基础投入量），套装自身被点燃时烧 10 秒（工厂 `MakeSmallBurnable` 默认）；结构烧毁时长是 `MakeMediumBurnable` 默认 20 秒。投料时，受体先按 `fuelvalue × bonusmult × mult × wetmult × masterymult` 算请求量，再按剩余容量截断。以干燥套装投入普通火坑为例，其他倍率为 1 时请求增加 90 燃料，实际最多增加 90。若火坑只剩 30 容量就只加 30，能烧多久还取决于当时耗速。（[套装 fuel 注入](../../../raw/current/scripts/prefabutil.lua#L154-L157)、[结算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[火坑 bonusmult 与速率](../../../raw/current/scripts/prefabs/firepit.lua#L213-L222)、[默认速率](../../../raw/current/scripts/components/fueled.lua#L89)）。部署包的通用规则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。通读 `yotb_sewingmachine.lua`（213 行）全文；容器参数与按钮读 `containers.lua` 对应段；配方链读 `yotb_sewing.lua` 与 `yotb_costumes.lua` 的 `prefab_name` 生成（9 种蓝图）、`yotb_sewer` 收料结算段；烧毁链读 `MakeMediumBurnable` 第 4 参与两分支 `DefaultBurntStructureFn`／`DefaultBurntFn`、`lootdropper` 的配方链与 40% 木炭分支；拆除返还以 `recipes.lua` 全文检索确认无 `DeconstructRecipe("yotb_sewingmachine")`；开缝动作与神龛 prototyper 树；`.po` 两条精确键。外部复检增核：开缝三层拆分（`componentactions` 候选收集器与 action 组件同步、`containers` buttoninfo、`actions` 的 YOTB_SEW.fn）、烧毁未接 StopSewing（`standardcomponents` 烧毁段＋全仓 `StopSewing(` 检索）、modmain 先于 prefab 注册的加载时序（`main.lua`／`mods.lua`／`gamelogic.lua`）、`TakeFuelItem` 乘数链与 `MakeSmallBurnable` 默认时长（`fueled.lua`／`prefabutil.lua`）。未覆盖：动画外观、缝制/拒绝的完整演出（归 [[reference/components/yotb_sewer]]）、蓝图解锁链（归 [[reference/prefabs/yotb-dolls]]）。
- 游戏运行：未运行；示例为语法核验＋源码接线核验，未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
