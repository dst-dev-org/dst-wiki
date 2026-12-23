---
title: "高脚鸟蛋（tallbirdegg、tallbirdegg_cracked、tallbirdegg_cooked）与高脚鸟巢"
created: "2026-11-09"
updated: "2026-12-20"
type: prefab
summary: "prefabs/tallbirdegg.lua 的三段蛋（高脚鸟蛋／孵化中／煎高脚鸟蛋）加 tallbirdnest：hatchable 破壳换实体、玩家靠近才出小鸟、cookable 烤成煎蛋与 egg=4 食材，以及巢的 pickable／childspawner 供蛋条件。"
aliases: ["tallbirdegg", "tallbirdegg_cracked", "tallbirdegg_cooked", "tallbirdnest", "高脚鸟蛋", "孵化中的高脚鸟蛋", "煎高脚鸟蛋", "高脚鸟巢"]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tallbirdegg.lua", "prefabs/tallbirdnest.lua", "prefabs/tallbird.lua", "prefabs/walter.lua", "prefabs/klaus_sack.lua", "components/klaussackloot.lua", "components/hatchable.lua", "components/pickable.lua", "components/playerprox.lua", "components/childspawner.lua", "components/lootdropper.lua", "components/stackable.lua", "cooking.lua", "preparedfoods.lua", "componentactions.lua", "prefabs/cookpot.lua", "scenarios/chest_food.lua", "scenarios/chest_random_good.lua", "tuning.lua", "languages/chinese_s.po", "screens/redux/scrapbookdata.lua", "brains/tallbirdbrain.lua", "stategraphs/SGtallbird.lua", "actions.lua", "mainfunctions.lua", "entityscript.lua", "worldsettings_overrides.lua", "prefabs/wanderingtrader.lua", "recipes.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 高脚鸟蛋（tallbirdegg、tallbirdegg_cracked、tallbirdegg_cooked）与高脚鸟巢

## 快速判断

- 职责与适用：`prefabs/tallbirdegg.lua` 返回三个注册并共用 `commonfn`；生蛋不可堆叠、不会腐坏，靠 `hatchable` 破壳并最终出小鸟，可烤成 `tallbirdegg_cooked`；巢 `tallbirdnest` 是可采摘设施，产物就是 `tallbirdegg`。[三个注册](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L284-L286)、[巢的采摘配置](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L164-L168)
- 优先使用：要改孵化节奏看[孵化与碎裂](#孵化与碎裂)；要改数值／吃法看[数值与获得](#数值与获得)；要改巢的产蛋看[高脚鸟巢](#高脚鸟巢)。
- 重要副作用：`crack` 只把蛋换成 `tallbirdegg_cracked`；`hatch` 到点时组件会立刻调 `CheckHatch`，但还要玩家在附近、蛋未被持有、落在可视地面才生成 `smallbird`——玩家已在旁边就当场出雏，否则等靠近或放下重试。**计时完成不等于必定出雏，还要上述条件成立。**[换蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L104-L126)、[出雏检查](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L36-L47)
- 修改边界：本页覆盖蛋、巢的可采状态与成鸟的归属。小鸟的成长跟随、成鸟的护巢与攻击见[[reference/prefabs/tallbird|高脚鸟成长家族]]；Walter 的吃蛋反应见[常见陷阱](#常见陷阱与限制)。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `tallbirdegg` | `normalfn` → `defaultfn("egg")` → `commonfn(anim, true, true)`；`SetPristine` 后非主模拟返回 | 完整蛋：`cattoy`＋`tallbirdegg`＋`cookable` 标签；主模拟挂 `inspectable`／`inventoryitem`／`edible`（`MEAT`）／`cookable`（产物 `tallbirdegg_cooked`）／`hatchable`；另外写 `hatchable` 的温度偏好、`inventoryitem` 的放下／拾起回调与 `OnLoadPostPass`（玩家靠近回调只在裂蛋）。[共用工厂](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L152-L198)、[完整蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L200-L231) |
| `tallbirdegg_cracked` | `crackedfn` → `defaultfn("idle_happy")`，随后改初始状态 | 裂蛋：多 `donotautopick` 标签，`hatchable.state` 直接设为 `comfy`，另挂 `playerprox`（近 4／远 6）负责“玩家靠近才出雏”，被吃时对吃者说专属台词；它仍继承 `cookable`，可烤成煎蛋，烤后原蛋消失、不能再孵。[裂蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L237-L255) |
| `tallbirdegg_cooked` | `cookedfn` → `commonfn("cooked")`（**不传** `cookable`、不给音效） | 煎蛋：无 `cookable`／`hatchable`，改挂 `stackable`（不写 `maxsize`，组件默认 20）与 `perishable`（`PERISH_FAST` → `spoiled_food`）。[煎蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L257-L282) |
| `tallbirdnest` | `tallbirdnest.lua` 的 `fn`；`SetPristine` 后非主模拟返回 | 世界设施：`pickable`（产物 `tallbirdegg`）＋`childspawner`（`tallbird`，默认上限 1）＋可燃＋可作祟；蛋的再生由高脚鸟在场驱动。[巢](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L139-L203) |

`commonfn` 的固定动作：bank `egg`／build `tallbird_egg`；`cattoy`／`tallbirdegg` 标签与（可选）`cookable` 标签在 `SetPristine` 之前加，玩法组件只在主模拟分支加（两端共有标签与 `floater`）；`edible.foodtype = FOODTYPE.MEAT`。另有一个源码事实：`commonfn` 的 `anim` 形参在函数体内**未被使用**，始终先播 `egg`，熟态动画只在服务端的 `cookedfn` 里切到 `cooked`，客户端副本不执行该行（实际两端显示未运行验证）。[动画](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L164-L166)、[熟态动画](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L263-L269)

### 名称核验

简中实显：`tallbirdegg`＝**高脚鸟蛋**、`tallbirdegg_cracked`＝**孵化中的高脚鸟蛋**、`tallbirdegg_cooked`＝**煎高脚鸟蛋**、`tallbirdnest`＝**高脚鸟巢**；四个键各命中一次，注册名与 `STRINGS.NAMES` 键同名。[高脚鸟蛋](../../../raw/current/scripts/languages/chinese_s.po#L353040-L353042)、[裂蛋](../../../raw/current/scripts/languages/chinese_s.po#L353050-L353052)、[煎蛋](../../../raw/current/scripts/languages/chinese_s.po#L353045-L353047)、[巢](../../../raw/current/scripts/languages/chinese_s.po#L353055-L353057)

## 数值与获得

| 注册 | 饥饿／生命／理智 | 鲜度 | 堆叠 | 其它 |
|---|---|---|---|---|
| `tallbirdegg` | 25／3／0（`CALORIES_MED`／`HEALING_SMALL`） | **无 `perishable`**，不会腐坏 | **无 `stackable`**，一格一件 | `cattoy`、`tallbirdegg`、`cookable`；烤制 → `tallbirdegg_cooked` |
| `tallbirdegg_cracked` | 25／3／0 | 无 | 无 | 覆盖 `edible:SetOnEatenFn`，吃后说 `EAT_FOOD.TALLBIRDEGG_CRACKED`；仍继承 `cookable`，可烤成煎蛋（烤后不能再孵） |
| `tallbirdegg_cooked` | 37.5／0／0（`CALORIES_LARGE`） | `PERISH_FAST`＝6 天＝2880 秒 → `spoiled_food` | 20（组件默认 `STACK_SIZE_MEDITEM`） | 无 `cookable`／`hatchable` |

数值来源：[完整蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L207-L208)、[煎蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L271-L277)、[堆叠默认](../../../raw/current/scripts/components/stackable.lua#L28-L28)、[常量](../../../raw/current/scripts/tuning.lua#L82-L83)、[鲜度与热量](../../../raw/current/scripts/tuning.lua#L2056-L2072)。采集册同项写作 `hungervalue=25／37.5`、`healthvalue=3／0`、`tallbirdegg_cooked` 的 `stacksize=20`／`perishable=2880`，且 `tallbirdegg` 没有 `stacksize`／`perishable` 字段，与源码一致。[采集册](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1500-L1503)

### 获得路径

| 来源 | 成立条件 | 说明与证据 |
|---|---|---|
| 高脚鸟巢 | 巢处于“有蛋”状态（`pickable.canbepicked`） | 摘取得 `tallbirdegg`；被摘后巢置空并开始等下一枚蛋。[采摘配置](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L164-L168)、[摘取回调](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L51-L63) |
| 流浪商人 | 抽中高脚鸟蛋并有库存时，用 1 个牛毛换 1 枚 | [货品](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L22-L38)、[交换配方](../../../raw/current/scripts/recipes.lua#L1006) |
| 克劳斯袋旧档 | 先前已预抽到高脚鸟蛋 | 本版 `giant_loot3` 已移除 `tallbirdegg`。用真钥匙开袋时先取已保存的奖励，再为下次重抽。[池](../../../raw/current/scripts/components/klaussackloot.lua#L24-L34)、[抽取与存读](../../../raw/current/scripts/components/klaussackloot.lua#L127-L169)、[玩家开启](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L76) |
| 布景箱子 | 世界生成的布景箱按物品表填充 | `chest_food` 与 `chest_random_good` 各含 1 枚。[食物箱](../../../raw/current/scripts/scenarios/chest_food.lua#L37-L38)、[随机箱](../../../raw/current/scripts/scenarios/chest_random_good.lua#L32-L32) |

用途：① 烹饪锅登记 `egg = 4`，`cancook` 派生 `tallbirdegg_cooked` 条目（`egg = 4`＋`precook = 1`）[食材值](../../../raw/current/scripts/cooking.lua#L129-L129)、[派生](../../../raw/current/scripts/cooking.lua#L46-L72)；② 锅料理 [[reference/prefabs/crockpot-egg-dishes#配方与基础收益|苏格兰高鸟蛋]]（`talleggs`）要求 `names.tallbirdegg` 且 `tags.veggie >= 1`，优先级 10[配方](../../../raw/current/scripts/preparedfoods.lua#L1021-L1033)；③ 烤制得煎高脚鸟蛋（S1 见下节）。

### 孵化与碎裂

三段式状态机（`hatchable` 的接口与判定细节见 [[reference/components/hatchable]]）：

1. `unhatched`：只有**夜间**且半径 `HATCH_CAMPFIRE_RADIUS`＝4 内有正热源（`HASHEATER` 实体的热值合计＞0）时才累计；白天、黄昏与夜间无火都不累计并清零（`SetHeaterPrefs(false, nil, true)` 让 `wants_heater` 仅在夜间为真）。满 `SMALLBIRD_HATCH_CRACK_TIME`＝10 秒触发 `crack`。[偏好](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L210-L216)、[阈值](../../../raw/current/scripts/tuning.lua#L1250-L1252)
2. `crack`：生成 `tallbirdegg_cracked` 并播放 `crack`／`idle_happy`，随后移除完整蛋——**“碎裂”只换来裂蛋实体，不直接换小鸟**。[回调](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L109-L115)
3. `comfy`：裂蛋按舒适累计到 `SMALLBIRD_HATCH_TIME`＝3 天触发 `hatch`；过热／过冷则累计不适，满 `SMALLBIRD_HATCH_FAIL_TIME`＝夜间时长的一半（30 秒）进入 `dead`。[计时](../../../raw/current/scripts/components/hatchable.lua#L167-L189)、[档位](../../../raw/current/scripts/tuning.lua#L1250-L1252)
4. `hatch`：组件到 `hatchtime` 时在状态回调里立刻调 `CheckHatch`；后者再要求玩家在附近（`playerprox` 近 4／远 6）、蛋未被持有、位于可视地面，才生成 `smallbird`、切它的 `hatch` 状态、发成就 `hatch_tallbirdegg` 并移除蛋。玩家已经在旁边就当场出雏；不在旁边才等 `playerprox` 的靠近回调或放下蛋时重试。[出雏](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L24-L47)、[靠近回调](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L248-L250)
5. `dead`：过热在 20 帧后掉 `cookedsmallmeat`，过冷在 30 帧后掉[[reference/prefabs/crockpot-wet-goop|潮湿黏糊]]（`wetgoop`）。同时置 `canbepickedup = false`、`persists = false`，动画结束后移除。[死亡分支](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L88-L98)、[掉落表](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L14-L22)、[清理](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L127-L143)

放入背包会 `StopUpdating`（暂停孵化），放下后 `StartUpdating` 并立即重试 `CheckHatch`；`OnLoadPostPass` 再检查一次是否被持有，避免加载顺序让背包里的蛋继续计时。[放入／放下](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L58-L78)

### 高脚鸟巢

- **成鸟归属与补充**：`childspawner` 允许离屏或清醒时放出 `tallbird`，放出与补充接入世界设置计时。默认放出周期 0、上限 1、补充基础周期 5 天。`tallbirds_setting` 的 `rare`／`often`／`always` 档把补充基础周期分别改为 10／3／2 天，最高档上限 2。巢未传 `variance`，补充间隔按基础周期上下浮动 10%。外部计时初排和到期续排都调用 `GetTimeToNextRegen()`，默认新排间隔为 4.5 至不足 5.5 天，暂停时间另计。`never` 禁用两项计时并在构造时清空巢内数量，不能据此判断巢外成鸟已移除。[默认值](../../../raw/current/scripts/tuning.lua#L1234-L1239)、[世界选项](../../../raw/current/scripts/worldsettings_overrides.lua#L1421-L1455)、[生成器](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L174-L187)、[随机幅度](../../../raw/current/scripts/components/childspawner.lua#L159-L163)、[取间隔](../../../raw/current/scripts/components/childspawner.lua#L117-L119)、[初排](../../../raw/current/scripts/worldsettingsutil.lua#L116-L122)、[计时与暂停](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L80)、[续排](../../../raw/current/scripts/worldsettingsutil.lua#L50-L60)、[出巢条件](../../../raw/current/scripts/components/childspawner.lua#L717-L727)。
- **摘蛋与补员**：摘蛋或清空巢时写 `childspawner.noregen = true`，补蛋时清为 `false`。外部补员计时检查 `regening` 和容量，不读 `noregen`。`onpicked` 还会记下采蛋者 `thief`，向自家已经出巢的高脚鸟建议该目标。[摘取与补蛋](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L51-L76)、[补员判断](../../../raw/current/scripts/components/childspawner.lua#L185-L194)
- **蛋靠鸟补**：`pickable:SetUp("tallbirdegg", nil)` 让 `MakeEmpty` 不排通用再生计时。另由 `StartNesting` 排补蛋任务。无传入余时才按基础时间加随机量计算，`rare`／`often`／`always` 三档分别为 6–10、2–3、1–2 天（不含上限），默认 3–5 天（不含上限）。巢自己的 `DoNesting` 到点将空巢标为 `readytolay`。清醒成鸟的行为树可据此提议 `LAYEGG`，下蛋状态第 65 帧尝试提交，动作检查目标仍不可采后调用 `Regen`。若巢到点时已经休眠，或准备好后巢进入休眠，另走 `ForceLay`。该路要求自家外出子代距巢严格小于 16。[通用计时](../../../raw/current/scripts/components/pickable.lua#L426-L448)、[醒时提议](../../../raw/current/scripts/brains/tallbirdbrain.lua#L28-L34)、[提交帧](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L172-L190)、[动作重查](../../../raw/current/scripts/actions.lua#L2904-L2908)、[巢计时与补蛋](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L23-L49)、[巢休眠补蛋](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L85-L89)
- **高脚鸟建巢与护蛋**：高脚鸟需无 `homeseeker`、无战斗目标，脚下是岩地或泥地，且半径 2 内按排除 `tallbird` 标签的过滤器计数为零。成功时在原地建空巢，巢接管该鸟并开始等下一枚。当前目标是巢记录的 `thief` 时，巢不可采时使用加长追击半径；巢可采才通过受击回调的保留该贼分支。补蛋回调还会清掉 `thief`。[建巢](../../../raw/current/scripts/prefabs/tallbird.lua#L124-L144)、[建巢半径](../../../raw/current/scripts/tuning.lua#L2112)、[追距](../../../raw/current/scripts/prefabs/tallbird.lua#L60-L72)、[受击保留](../../../raw/current/scripts/prefabs/tallbird.lua#L96-L111)、[补蛋清理](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L70-L76)
- **春季小鸟**：巢工厂建立时及春季状态变化时才查季节和 `spawnedsmallbirdthisseason`，春季且未标记时排 2–8 天延迟，非春季清标记。任务执行时取外出登记中的首个 `tallbird`，有效才记标志，成鸟已实体休眠时即时出小鸟，醒着则等其下次 `entitysleep`。读档在工厂排任务之后才恢复 `havespawned`，已排任务保留，执行也无需再过季节和标记门禁。[春季调度](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L111-L137)、[工厂调用](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L193-L198)、[延迟](../../../raw/current/scripts/tuning.lua#L1254-L1255)、[成鸟休眠](../../../raw/current/scripts/prefabs/tallbird.lua#L146-L157)、[先构造后读存档](../../../raw/current/scripts/mainfunctions.lua#L464-L503)、[调用读档回调](../../../raw/current/scripts/entityscript.lua#L2019-L2022)、[恢复标记](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L100-L109)
- **补蛋存读**：保存 `readytolay`、`havespawned`，有未到点的任务则另存补蛋剩余 `timetonest`。读档有剩余时间时按原剩余值排任务；没有剩余且未就绪时排默认时长；已经就绪且无剩余时保留标记，等待补蛋路径消费。[存档与分流](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L91-L109)、[默认补蛋计时](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L44-L49)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：hatchable | 破壳／孵化／不适三段计时，回调负责换实体与出雏 | 仅主模拟加；完整蛋与裂蛋挂，煎蛋不挂 | [[reference/components/hatchable]]；[配置](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L210-L216)、[回调](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L104-L144) |
| 组件：playerprox | 裂蛋用近 4／远 6 的邻近回调反复触发 `CheckHatch` | 仅裂蛋挂；完整蛋没有 | [[reference/components/playerprox]]；[挂载](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L248-L250) |
| 组件：cookable | `product = "tallbirdegg_cooked"` | 仅完整蛋；标签两端、组件主模拟 | [[reference/components/cookable]]；[接线](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L192-L195) |
| 组件：pickable | 巢的产物是 `tallbirdegg`，再生参数 `nil` | 主模拟；成鸟 `LAYEGG` 及巢休眠 `ForceLay` 均可触发 `Regen` | [[reference/components/pickable]]；[配置](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L164-L168)、[休眠](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L23-L41)、[动作](../../../raw/current/scripts/actions.lua#L2904-L2908) |
| 组件：childspawner | 巢默认上限 1 只 `tallbird`，允许离屏放出，补充基础周期 5 天，默认新排间隔 4.5 至不足 5.5 天 | 主模拟；注册的是 `SetSpawnedFn(onvacate)`（子代生成后回调，不是 vacate 回调），未注册 `SetVacateFn` | [[reference/components/childspawner]]；[挂载](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L174-L187)、[回调语义](../../../raw/current/scripts/components/childspawner.lua#L281-L283)、[调用时机](../../../raw/current/scripts/components/childspawner.lua#L570-L572) |
| 组件：lootdropper | 只在校验失败的 `dead` 分支临时挂载，掉 `cookedsmallmeat` 或 `wetgoop` | 主模拟；正常孵化不掉落 | [[reference/components/lootdropper]]；[掉落](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L88-L98) |
| 标签：`tallbirdegg`／`cattoy` | 三种蛋都带 `tallbirdegg`（Walter 吃蛋反应按此标签判定）；`cattoy` 让浣猫当玩具 | 两端都在 pristine 前加 | [标签](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L169-L175)、[Walter](../../../raw/current/scripts/prefabs/walter.lua#L557-L561) |
| 关联 Prefab：`smallbird`／`tallbird` | 出雏产物／巢的占用者 | 由宿主生成，不是本页注册 | [出雏](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L27-L33)、[生成器](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L174-L187) |

### 烤制与燃烧掉落（共享规则 S1／S2 的接入）

- **S1 烤制端**：COOK 门禁要求目标带 `cooker` 标签且未 `fueldepleted`（危险炉具另需专家厨师、骑乘时要求目标归自己所有）[门禁](../../../raw/current/scripts/componentactions.lua#L1105-L1114)；烹饪锅只有 `stewer` 标签与组件，不提供烤制[烹饪锅](../../../raw/current/scripts/prefabs/cookpot.lua#L288-L310)。**在带 `cooker` 的实体（营火、火坑、龙鳞火炉等）上烤高脚鸟蛋**得到 `tallbirdegg_cooked`。
- **S2 燃烧掉落**：改写只发生在掉落者已 `burnt`，或正在燃烧且（无 `fueled` 或 `burnable.ignorefuel`）时的 `DropLoot`[门禁与改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)。**本页例外**：完整蛋不挂 `burnable`，也没有常规 `lootdropper`（只有死亡分支临时挂），原版没有把它当燃烧掉落项的表；克劳斯袋的旧档预抽结果走包裹投放，不经 `DropLoot`。

## 典型接入

### 缩短高脚鸟蛋的孵化时间

- 前提与选择：服务端 `modmain.lua` postinit。**两段计时分别挂在两个注册上**：破壳阈值 `cracktime` 只在完整蛋 `tallbirdegg` 的 `unhatched` 阶段使用，孵化阈值 `hatchtime` 只在裂蛋 `tallbirdegg_cracked` 的 `comfy` 阶段使用——完整蛋从不进入 `comfy`，所以对它调 `SetHatchTime` 永远不会生效。
- 生效与撤销：`SetCrackTime` 只影响完整蛋的破壳累计；`SetHatchTime` 只影响裂蛋，完整蛋仍按 10 秒破壳。卸模组后新建实例恢复原值，已存进度保留到下次判定。
- 原版依据：`defaultfn` 先配三个阈值（`crack` 10 秒、`hatch` 3 天、`fail` 夜间一半）再 `StartUpdating`；`crack` 回调生成裂蛋并移除完整蛋，裂蛋 `crackedfn` 直接把状态设为 `comfy`。[配置](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L210-L216)、[换蛋](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L104-L115)、[comfy 才用 hatchtime](../../../raw/current/scripts/components/hatchable.lua#L173-L182)

```lua
-- modmain.lua：完整蛋 1 秒破壳；裂蛋 1 天孵化（两个注册各管一段）
AddPrefabPostInit("tallbirdegg", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local hatchable = inst.components.hatchable
    if hatchable ~= nil then
        hatchable:SetCrackTime(1) -- 只影响 unhatched → crack
    end
end)

AddPrefabPostInit("tallbirdegg_cracked", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local hatchable = inst.components.hatchable
    if hatchable ~= nil then
        hatchable:SetHatchTime(GLOBAL.TUNING.TOTAL_DAY_TIME) -- 只影响 comfy → hatch
    end
end)
```

- 调整与验证：`TOTAL_DAY_TIME`＝480 秒[常量](../../../raw/current/scripts/tuning.lua#L63-L63)；实测看裂蛋的 `progress` 到 480 秒进入 `hatch`，而且仍要玩家靠近才出雏。

## 常见陷阱与限制

- **误区：计时走完就出小鸟。** `hatch` 只是组件状态；到点时组件会立刻调 `CheckHatch`，但还要玩家在附近、蛋未被持有、位于可视地面。玩家已在旁边就当场出雏，不在旁边才等靠近或放下蛋重试。[检查](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L36-L47)
- **误区：高脚鸟蛋会腐坏、能叠放。** 完整蛋没有 `perishable` 也没有 `stackable`（一格一件、永不腐烂）；只有 `tallbirdegg_cooked` 才 6 天腐坏并默认叠 20。（S5/S6）
- **误区：Walter 拒收高脚鸟蛋。** 原版是 `eater:SetOnEatFn(oneat)`：吃掉带 `tallbirdegg` 标签的食物（或 `glommerfuel`）后播一遍 `WALTER_GLOMMER_GUTS` 的歌，属性照常结算。[接线](../../../raw/current/scripts/prefabs/walter.lua#L1188-L1188)、[回调](../../../raw/current/scripts/prefabs/walter.lua#L550-L561)
- **边界：到点标记就绪。** 巢自己的计时到点先设 `readytolay`。还需要成鸟到巢执行 `LAYEGG`，或巢休眠时有自家外出子代在严格小于 16 单位内才补得上。[巢计时与距离](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L23-L49)、[补蛋动作条件](../../../raw/current/scripts/brains/tallbirdbrain.lua#L28-L34)、[状态提交](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L172-L190)
- **未核验**：本页未运行游戏；温度偏好下破壳／失败的实际用时、春季小鸟的延迟分布、以及熟蛋动画在客户端的显示都只按源码推导。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。新抽袋不再出高脚鸟蛋，流浪商人可用一牛毛换蛋。巢允许离屏放出，补员基础周期 5 天，默认新排间隔 4.5 至不足 5.5 天。产蛋另计。仅静态核对，未实机测试。
- 源码审阅：2026-11-09，Steam buildid 26474873。核对 `prefabs/tallbirdegg.lua` 的 `commonfn`／`defaultfn`／`crackedfn`／`cookedfn` 与三段蛋的标签、组件与回调（含 `hatch` 到点即 `CheckHatch`）；`components/hatchable` 的状态推进与存读、`pickable` 的再生条件、`childspawner` 配置；`prefabs/tallbirdnest.lua` 的摘取／补蛋（巢入睡＋16 单位内有鸟）／春季小鸟／存档；`prefabs/tallbird.lua` 的建巢与护蛋目标；`walter.lua` 的 `oneat`；`klaussackloot`／`klaus_sack` 的战利品与开启路径；`cooking`／`preparedfoods` 的食材与专属料理；两个布景箱；`tuning` 与 `scrapbookdata` 交叉核对。
- 名称核验：`languages/chinese_s.po` 的 `NAMES.TALLBIRDEGG`＝高脚鸟蛋、`NAMES.TALLBIRDEGG_CRACKED`＝孵化中的高脚鸟蛋、`NAMES.TALLBIRDEGG_COOKED`＝煎高脚鸟蛋、`NAMES.TALLBIRDNEST`＝高脚鸟巢。
- 未覆盖：`smallbird` 的成长与跟随、高脚鸟的战斗数值与 Brain、巢被烧毁后的表现、`tallbirdegg_cracked` 的台词文本、以及克劳斯战利品在冬季盛宴下的额外包。
- 游戏运行：未运行。
- 结构检查：`validate_page.py` 通过（standard 档内）；`validate_source_links.py --strict` 0 错 0 警。

## 相关链接

- 孵化组件：[[reference/components/hatchable]]、[[reference/components/playerprox]]
- 采摘与生成：[[reference/components/pickable]]、[[reference/components/childspawner]]
- 吃与烤：[[reference/components/edible]]、[[reference/components/cookable]]、[[reference/components/stackable]]
- 同批：[[reference/prefabs/bird-egg]]、[[reference/prefabs/lightninggoat]]

返回 [[index/reference/prefabs/animal-food-index|蛋奶、蜂产品与野味水产]]、[[index/reference/prefabs/index|Prefab 索引]]。
