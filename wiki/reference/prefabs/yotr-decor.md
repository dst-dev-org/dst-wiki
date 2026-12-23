---
title: "矮兔灯与高兔灯（yotr_decor_1、yotr_decor_2）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "兔年（Year of the Bunnyman）两盏可投燃料的装饰灯：同一 makedeco 循环出 6 个注册，结构复用火坑的 fueled 分区参数（4 区、满箱 6 分钟、最大雨强时消耗 3 倍），点燃挂 torchfire 灯效、烧到 0 区熄灭留实体（OUT）可再投；燃料进入最高区（≥75%，270 燃料）置木炭队列、烧到 0 区兑现掉 1 木炭——普通营火与普通火坑走同一队列，只有 quagmire_campfire 与火坑的 quagmire 分支用 disable_charcoal 关掉这条；4 锤拆除只必掉 1 个 ash；本体无 propagator 不传火；还挂 storytellingprop 供 Walter 讲故事。"
aliases: ["yotr_decor_1", "yotr_decor_2", "yotr_decor_1_item", "yotr_decor_2_item", "yotr_decor_1_item_placer", "yotr_decor_2_item_placer", "矮兔灯", "高兔灯", "Short Rabbit Lamp", "Tall Rabbit Lamp", "兔年装饰", "兔年灯"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotr_decor.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/firepit.lua", "prefabs/campfire.lua", "prefabs/walter.lua", "prefabs/willow.lua", "prefabutil.lua", "prefablist.lua", "components/fueled.lua", "components/burnable.lua", "standardcomponents.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 矮兔灯与高兔灯（yotr_decor_1、yotr_decor_2）

## 快速判断

- 职责与适用：兔年（Year of the Bunnyman）的两盏营地装饰灯——`yotr_decor_1`＝矮兔灯、`yotr_decor_2`＝高兔灯；同一 `makedeco(name, bank, build)` 循环各返回"结构＋套装＋放置预览"共 6 个注册（调用只传 name，bank/build 回落为注册名）。结构是**可投燃料的营地灯**：与火坑同源的 fueled 分区驱动灯效，同时挂 `storytellingprop`（[[reference/components/storytellingprop]]）与 `campfire` 标签——后者是 Walter"营火故事"与 Willow 燃料加成的开关（见[燃料与灯效](#燃料与灯效)与 [walter 判定](../../../raw/current/scripts/prefabs/walter.lua#L515-L518)）。[循环注册](../../../raw/current/scripts/prefabs/yotr_decor.lua#L222-L234)、[makedeco](../../../raw/current/scripts/prefabs/yotr_decor.lua#L116-L220)
- 优先使用：想复刻"fueled 分区灯"抄 `onfuelchange`／`updatefuelrate` 的写法；查燃料与熄灭规则看[燃料与灯效](#燃料与灯效)；查部署/拆除看[常见陷阱与限制](#常见陷阱与限制)；查讲故事目标语义看 [[reference/components/storytellingprop]]。
- 重要副作用：烧到 0 区自动熄灭**保留实体**（`OUT` 状态可再投燃料），不产生 `burnt` 标签；**燃料进入最高区（≥75%，270／360 燃料）置木炭队列、烧到 0 区兑现掉 1 个木炭**——普通营火（`campfire`）与普通火坑走同一套队列（营火 0 区无队列时改掉灰并侵蚀消失），关掉它的只有 `quagmire_campfire` 与火坑的 quagmire 分支（`disable_charcoal=true`），兔灯没设该字段，这条是活的；主动扑灭同样经分区变化兑现队列；拆除只必掉 1 个 ash＋collapse_small（stone）。[熄灭](../../../raw/current/scripts/prefabs/yotr_decor.lua#L62-L68)、[木炭队列](../../../raw/current/scripts/prefabs/yotr_decor.lua#L75-L78)、[对照 campfire onfuelchange](../../../raw/current/scripts/prefabs/campfire.lua#L46-L80)、[quagmire 营火分支](../../../raw/current/scripts/prefabs/campfire.lua#L213-L233)、[对照 firepit quagmire 分支](../../../raw/current/scripts/prefabs/firepit.lua#L226-L230)
- 修改边界：两盏灯除动画 build 与放置音效外没有任何行为差异（同一函数生成）；灯的部署、燃烧与拆除都独立于兔年活动状态。神龛的制作、供奉和兔子生成见下方关联行。本页未覆盖兔年营地生成布局。[音效分支](../../../raw/current/scripts/prefabs/yotr_decor.lua#L90-L92)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotr_decor_1`／`yotr_decor_2`（结构，building） | `makedeco` 内 `fn`：MiniMapIcon（优先级 1）、`campfire`＋`structure` 标签、bank/build 同名、障碍物理 0.3、`SetDeploySmartRadius(默认/2)` → 主模拟：burnable（自定义回调组）＋lootdropper＋workable(HAMMER 4)＋fueled(FIREPIT 参数组)＋`storytellingprop`＋hauntable(自定义 OnHaunt)＋inspectable(getstatus) → 监听 `onbuilt` → 0 拍后重挂灯效跟随 | 两灯同函数，仅 name 不同；音效 `decor1_place`／`decor2_place` 按 `inst.prefab` 分支。[fn 主体](../../../raw/current/scripts/prefabs/yotr_decor.lua#L125-L195) |
| `yotr_decor_1_item`／`yotr_decor_2_item`（套装，item） | `MakeDeployableKitItem` 传：floatable `{size="med", scale=0.77}`、`{fuelvalue=TUNING.LARGE_FUEL}`、`deployable_data`（CUSTOM 模式＋自定义 `candeploy`）；**第 11 参 `stack_size` 未传 → 不堆叠**。工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本页只记差异 | 基础燃料值 `LARGE_FUEL`＝180；包本体燃烧走工厂 `MakeSmallBurnable` 默认 10 秒、`DefaultBurntFn`（地面掉 1 个 ash、海面不掉）。[注册](../../../raw/current/scripts/prefabs/yotr_decor.lua#L206-L218)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1687) |
| `yotr_decor_1_item_placer`／`yotr_decor_2_item_placer` | `MakePlacer(name.."_item_placer", name, name, "placer")`，无附加环／播报 | [placer](../../../raw/current/scripts/prefabs/yotr_decor.lua#L219) |

名称经简中 `.po` 精确键核验：`YOTR_DECOR_1`＝矮兔灯、`YOTR_DECOR_2`＝高兔灯（两个 `_ITEM` 键与结构同名）。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355890-L355909)。**检索缺口**：`prefablist.lua` 里的 `"yotr_decor"` 是文件名条目（生成列表），实际注册名只有 `yotr_decor_1/2` 及其 `_item`／placer，别把文件名当注册名（[prefablist 条目](../../../raw/current/scripts/prefablist.lua#L1567)）。

## 燃料与灯效

结构手动挂 `burnable`（不调 `Make*Burnable`）：`fxprefab=nil`，点燃回调生成 `torchfire` 跟随 `firefx` 符号并 `AttachLightTo`，熄灭回调删灯效、恢复影子并 `InitializeFuelLevel(0)`（[点火](../../../raw/current/scripts/prefabs/yotr_decor.lua#L26-L35)、[熄灭](../../../raw/current/scripts/prefabs/yotr_decor.lua#L37-L46)）。`fueled` 参数与火坑同源（[装配](../../../raw/current/scripts/prefabs/yotr_decor.lua#L168-L177)、[常量](../../../raw/current/scripts/tuning.lua#L1707-L1710)）：

| 项 | 值 | 说明与证据 |
|---|---|---|
| `maxfuel` | `FIREPIT_FUEL_MAX`＝(夜 60 秒＋黄昏 120 秒)×2＝**360 秒** | seg_time=30、night_segs=2、dusk_segs=4（[tuning](../../../raw/current/scripts/tuning.lua#L19-L24)） |
| 初始燃料 | `FIREPIT_FUEL_START`＝**180 秒**（半箱） | 放置即点燃（分区回调见燃料>0 点火） |
| 分区 | `SetSections(4)`；非空燃料的分区号按 `min(floor(燃料占比×4)+1, 4)` 计算（0 区＝空箱），**最高区从 75% 起**（本灯即 270 燃料）；`bonusmult`＝`FIREPIT_BONUS_MULT`＝**2** | 基础入料倍率为 2，实际入料还受湿燃料、投入者与其他倍率、剩余容量影响（[结算](../../../raw/current/scripts/components/fueled.lua#L210)）；[分区计算](../../../raw/current/scripts/components/fueled.lua#L177-L179) |
| 雨天加速 | `rate = 1 + FIREPIT_RAIN_RATE(2) × 降水率`，最高 3 倍；本灯没有 `rainimmunity` 组件 | [updatefuelrate](../../../raw/current/scripts/prefabs/yotr_decor.lua#L52-L54) |
| 耗尽与排队 | 分区回调**只在分区变化时触发**：进入最高区 → `queued_charcoal = not disable_charcoal`（本灯恒 true，已在最高区继续投料不会重复触发、队列不重置）；进入 0 区 → `Extinguish`（留实体，`getstatus` 报 `OUT`）＋若 `queued_charcoal` 掉 1 木炭；主动扑灭走 `onextinguish → InitializeFuelLevel(0)`，同样按"进入 0 区"兑现队列 | [分区对比与回调](../../../raw/current/scripts/components/fueled.lua#L305-L320)、[InitializeFuelLevel](../../../raw/current/scripts/components/fueled.lua#L289-L303)、[onfuelchange](../../../raw/current/scripts/prefabs/yotr_decor.lua#L62-L79)、[onextinguish](../../../raw/current/scripts/prefabs/yotr_decor.lua#L37-L46)、[getstatus](../../../raw/current/scripts/prefabs/yotr_decor.lua#L81-L84) |
| 烧毁 | **不会烧毁**：burnable 未设 `SetBurnTime`，`Burnable:ExtendBurning` 里 `burntime == nil` → 不安排 `DoneBurning` 任务，燃料由 `fueled` 消耗（点燃即 `StartConsuming`），烧空即熄 | [Ignite 消耗](../../../raw/current/scripts/components/burnable.lua#L380-L381)、[无烧毁任务](../../../raw/current/scripts/components/burnable.lua#L403) |

燃烧只在"有燃料时"持续：手动扑灭或燃料耗尽都会走 `onextinguish` 把燃料归零，之后可继续投料重燃——投燃料候选由 `fueled.accepting=true` 挂出的 `BURNABLE_fueled` 标签（[onaccepting](../../../raw/current/scripts/components/fueled.lua#L45-L50)、[默认类型](../../../raw/current/scripts/components/fueled.lua#L94)）与燃料物品的 `*_fuel` 标签配对（[候选](../../../raw/current/scripts/componentactions.lua#L1315-L1327)），点燃与否不影响候选。`campfire` 标签的实际消费在别处：Walter 只在**夜晚**对着 `campfire` 标签且非空的 fueled 物体讲营火故事（空箱报 `NO_FIRE`，[StoryToTellFn](../../../raw/current/scripts/prefabs/walter.lua#L515-L527)）；Willow 对 campfire 类目标投料享受 `WILLOW_CAMPFIRE_FUEL_MULT` 加成（[willow](../../../raw/current/scripts/prefabs/willow.lua#L65)）。注意**本体没有 propagator**（文件里没有 `Make*Propagator`），灯不向外传火；被外部火源点燃时同样走分区消耗到熄灭，不产生烧毁。`OnHaunt`（被作祟）10% 概率（`HAUNT_CHANCE_RARE`）给非空燃料加 `MED_FUEL`＝45 秒并记 `HAUNT_SMALL`（[OnHaunt](../../../raw/current/scripts/prefabs/yotr_decor.lua#L97-L106)、[常量](../../../raw/current/scripts/tuning.lua#L3057-L3068)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`fueled`／`burnable` | 见[燃料与灯效](#燃料与灯效)；`SetTakeFuelFn` 只播加燃料音效 | 主模拟；客户端靠动画与 torchfire 表现 | [组件装配](../../../raw/current/scripts/prefabs/yotr_decor.lua#L154-L177) |
| 组件：`storytellingprop` | 构造即加，成为 TELLSTORY 目标（讲故事者为 Walter 一类 `storyteller` 宿主） | 主模拟装配、动作按标签候选 | [[reference/components/storytellingprop]]；[装配](../../../raw/current/scripts/prefabs/yotr_decor.lua#L179) |
| 组件：`workable`／`lootdropper` | HAMMER 4 下；`onhammered`＝DropLoot（无配方返还）＋**必掉 1 个 ash**＋collapse_small(stone)＋Remove | 主模拟 | [onhammered](../../../raw/current/scripts/prefabs/yotr_decor.lua#L11-L19) |
| 组件：`hauntable` | 冷却 `HAUNT_COOLDOWN_HUGE`、自定义 OnHaunt（加分不作祟移动） | 主模拟 | [装配](../../../raw/current/scripts/prefabs/yotr_decor.lua#L181-L183) |
| 关联 Prefab：`torchfire` | 灯效本体（含光亮），点燃时生成、熄灭/拆除随宿主清理；读档 0 拍后重挂 `FollowSymbol` | 仅表现；`persists=false` 由其 prefab 决定 | [点火](../../../raw/current/scripts/prefabs/yotr_decor.lua#L26-L35)、[OnInit](../../../raw/current/scripts/prefabs/yotr_decor.lua#L110-L114) |
| 关联 Prefab：`yotr_rabbitshrine` | 兔神龛在主模拟构造时先挂 `RABBITSHRINE` 原型科技树。正常造完或无供品读档时，`MakeEmpty` 移除 `prototyper` 并改挂 trader；收到胡萝卜后恢复科技树（`RABBITOFFERING=3`），两件灯套装各需 5 幸运金块，配方标 `nounlock` 与 `PERDOFFERING` | 神龛本身有 `TECH.YOTR` 制作配方。收到供品还会排兔子生成检查，这条检查另有活动期门禁 | [构造](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L413-L417)、[新建](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L290-L293)、[读档](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L340-L347)、[空龛与供品](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L238-L272)、[生成检查](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L149)、[神龛配方](../../../raw/current/scripts/recipes.lua#L1466)、[套装配方](../../../raw/current/scripts/recipes.lua#L1132-L1133) |
| 资源：`anim/yotr_decor_1.zip` 等 | 结构与套装各有 build，套装另用 `*_item.zip`；INV_IMAGE／MINIMAP_IMAGE 同名 | 原版自带 | [assets](../../../raw/current/scripts/prefabs/yotr_decor.lua#L117-L123) |

## 常见陷阱与限制

- **边界：木炭队列是活的，普通营火也能兑现**——`queued_charcoal` 在**进入最高区**（燃料占比 ≥75%，本灯即 270／360 燃料）时置真、**烧到 0 区**时兑现掉 1 个木炭（无需把整箱加满）。普通营火（`campfire` 走 `fn`，`onfuelchange` 同款队列，0 区无队列时改掉灰）与普通火坑都保留这条（[campfire onfuelchange](../../../raw/current/scripts/prefabs/campfire.lua#L46-L80)、[firepit onfuelchange](../../../raw/current/scripts/prefabs/firepit.lua#L52-L69)）；关掉它的只有两处 quagmire 分支：`quagmire_campfire` 的 `quagmire_fn`（`disable_charcoal=true`，返回块绑定该注册）与火坑构造里的 `GetServerGameMode() == "quagmire"` 判断（[campfire quagmire 分支](../../../raw/current/scripts/prefabs/campfire.lua#L213-L233)、[firepit quagmire 分支](../../../raw/current/scripts/prefabs/firepit.lua#L226-L230)）。兔灯在一次连续燃烧中同样凭分区变化排队和兑现。读档行为有差别：普通营火与火坑另存 `queued_charcoal`。兔灯没有保存此标记，`fueled` 只记录燃料量。若先排队、燃料降到 270 以下再存档，载入没有重进 4 区就会失去原队列。[营火存读](../../../raw/current/scripts/prefabs/campfire.lua#L118-L125)、[火坑存读](../../../raw/current/scripts/prefabs/firepit.lua#L114-L122)、[兔灯构造尾部](../../../raw/current/scripts/prefabs/yotr_decor.lua#L168-L194)、[燃料存读](../../../raw/current/scripts/components/fueled.lua#L133-L143)
- **边界：烧不毁、也传不出火**——无 `SetBurnTime` 无 `DoneBurning`、无 propagator；"点燃烧毁掉 ash"的通则（[[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]] 烧毁行）只适用**套装**，结构侧是熄灭留实体。拆除的 1 个 ash 是 `onhammered` 手写的（[拆除](../../../raw/current/scripts/prefabs/yotr_decor.lua#L13-L14)），与烧毁无关。
- **边界：锤击不返套装也不返材料**——结构无 `DeconstructRecipe`（兔年配方里只有物品侧条目，[配方区](../../../raw/current/scripts/recipes.lua#L1124-L1133)），`DropLoot` 落空；拆解魔杖因目标不在 `AllRecipes` 无法施放（门槛见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]）。
- **边界：部署门禁只查地面**——套装 `candeploy`＝`CanDeployAtPoint` 且 `IsAboveGroundAtPoint(x,y,z,false)`（[deployable_data](../../../raw/current/scripts/prefabs/yotr_decor.lua#L197-L204)）；对"附近神龛／活动期"没有任何要求，活动外照样可部署可点亮。货源门禁只在神龛侧（配方 `nounlock=true`，需神龛 prototyper 在附近）。
- **误区：按 `prefablist.lua` 找 `yotr_decor` 注册**——该表是生成导出的文件名列表（`carnival_decor` 同理），运行时注册名是 `yotr_decor_1/2`；按 `SpawnPrefab("yotr_decor")` 找消费者会一无所获（[条目](../../../raw/current/scripts/prefablist.lua#L1567)）。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。通读 `yotr_decor.lua`（235 行）全文；fueled/burnable 协作读 `burnable.lua` 的 Ignite/ExtendBurning、`fueled.lua` 的 bonusmult 结算与分区计算／分区对比（GetCurrentSection／DoDelta／InitializeFuelLevel）；木炭队列对照 `campfire.lua` 的 `fn`（普通营火同队列）与 `quagmire_fn`（`disable_charcoal=true` 绑定 `quagmire_campfire`）、`firepit.lua` 的 `onfuelchange` 与 quagmire 世界分支，及全仓 `disable_charcoal` 检索；拆除与烧毁分支读 `standardcomponents` 两工厂与 `DefaultBurntFn`；套装工厂参数、CUSTOM 部署判定、神龛 prototyper/供品/配方链、`.po` 四条精确键与 prefablist 条目。未覆盖：动画外观、灯效亮度随区变化与否（代码未见 SetFXLevel）、兔年营地生成布局与活动日历（归活动侧页面）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
