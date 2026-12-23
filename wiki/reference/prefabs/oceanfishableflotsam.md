---
title: "海洋残骸（可垂钓漂浮物 oceanfishableflotsam 双形态）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "prefabs/oceanfishableflotsam.lua 双注册：海面水中形态可被海钓钩取与绞盘打捞（不可点击拾取）；冲滩陆上形态被拾取得 2 次加权掉落，作祟以 25% 概率掉同样产出但本体保留，万圣夜另有 0.1 基础概率追加饰品。生成走 flotsamgenerator（常规 30–180 秒/玩家、首发 0–150 秒、本版不设场上数量硬上限，生成器产物挂 3–4 天沉没计时），两形态均无鲜度。"
aliases: ["oceanfishableflotsam", "oceanfishableflotsam_water", "海洋残骸", "漂浮物", "浮渣", "海洋漂浮物", "可垂钓漂浮物", "Ocean Debris"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanfishableflotsam.lua", "components/flotsamgenerator.lua", "components/pickable.lua", "components/oceanfishable.lua", "components/winchtarget.lua", "prefabs/winch.lua", "prefabs/forest.lua", "components/oceanwhirlportalphysics.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 海洋残骸（可垂钓漂浮物 oceanfishableflotsam 双形态）

## 快速判断

- 职责与适用：`prefabs/oceanfishableflotsam.lua` 注册两个形态：**水中形态** `oceanfishableflotsam_water`（[首个注册 L352](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L352)，`waterfn`——按文件首注册名检索会先命中它）与**陆上形态** `oceanfishableflotsam`（[L353](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L353)，`landfn`，官方名"海洋残骸"）。水中形态负责"在海里被发现与获取"（海钓钩取／绞盘打捞），陆上形态负责"被拾取／作祟换产出"。
- 优先使用：查生成与沉没节奏读[生成与沉没循环](#生成与沉没循环)；查垂钓与打捞获取读[获取路径](#获取路径)；查掉落表读[拾取产物](#拾取产物)；FX 表现归 [[reference/prefabs/flotsam_puddle|冲滩浮渣伴生水洼]]。
- 重要副作用：拾取的产出在 `OnPicked` 里直接生成在残骸位置，本体不给玩家——真正移除本体的是 pickable 的 `remove_when_picked`（`onpickedfn` 的返回值不被 `Pick` 消费，[pickable.lua L553-L555](../../../raw/current/scripts/components/pickable.lua#L553-L555)）；作祟成功走同一 `OnPicked` 掉产出，但未经 `Pick`、本体保留；陆上形态落回海面会被推回水中形态（[L291-L301](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L291-L301)），这条原版转换分支不挂沉没计时。
- 修改边界：**两个形态都没有 `perishable` 组件**——"鲜度"对本 prefab 不成立，产物（如 `spoiled_fish`）的腐坏归产物自身；海钓竿侧与鱼群机制归 [[reference/prefabs/ocean-fish|海鱼]]；`flotsamgenerator` 生成节奏细节归 [[reference/components/flotsamgenerator]]。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `oceanfishableflotsam_water` | `waterfn`（[L222-L281](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L222-L281)）：两端建实体＋Physics（质量 1、阻尼 0.16、胶囊 0.5）、水中碰撞掩码（[L12-L15](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L12-L15)）→ SetPristine → 客户端返回 → master 段挂 `oceanfishable`／`winchtarget`、接漏沉回调与周期任务 | 标签 `oceanfishable`／`oceanfishinghookable`／`winchtarget`／`swimming`／`notarget`／`NOCLICK`／`NOBLOCK`（[L238-L245](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L238-L245)）——不可点击拾取；`catch_distance = TUNING.OCEAN_FISHING.MUDBALL_CATCH_DIST`（2，[tuning.lua L245](../../../raw/current/scripts/tuning.lua#L245)）、收线速率固定 0.5（[L173-L175](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L173-L175)）；`winchtarget.depth = 2`；`overrideflotsamsinkfn` 覆盖默认沉没（见下） |
| `oceanfishableflotsam` | `landfn`（[L303-L350](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L303-L350)）：两端建实体（无 Physics，动画 `catching_pst`→`idle_land`）→ SetPristine → master 段挂 `inspectable`／`inventoryitem`／`pickable`／`lootdropper`／`symbolswapdata`／`hauntable` | `inventoryitem` 三连：`canbepickedup = false`（不可主动捡进包）、`cangoincontainer = false`、`canonlygoinpocket = true`（注释：防止从绞盘取出时被设为手持）；`pickable` `remove_when_picked = true`、拾取音 `hookline/common/ocean_flotsam/picked`；`symbolswapdata` 记 `flotsam`／`swap_body` 供存档换符号 |

两形态的引用关系：水形态 `water_prefabs` 声明 `oceanfishableflotsam`（落陆时生成），陆形态 `land_prefabs` 由掉落权重表键名循环生成（[L51-L54](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L51-L54)）。水中形态被钩住时加 `scarytooceanprey` 标签（[L177-L180](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L177-L180)）。

## 生成与沉没循环

- **生成**：世界组件 `flotsamgenerator`（挂在 forest 世界上，[forest.lua L684](../../../raw/current/scripts/prefabs/forest.lua#L684)）按玩家排程刷漂浮物：每名玩家一个延时任务，首次延时 0–150 秒、之后每次 30–180 秒（默认值 `TUNING.FLOTSAM_SPAWN_DELAY` min/max，[tuning.lua L5059-L5060](../../../raw/current/scripts/tuning.lua#L5059-L5060)），均乘 `_timescale`（本快照内恒为 1 且无修改入口，[flotsamgenerator.lua L125-L133](../../../raw/current/scripts/components/flotsamgenerator.lua#L125-L133)）。配置值 `TUNING.FLOTSAM_SPAWN_MAX`（4，[tuning.lua L5059](../../../raw/current/scripts/tuning.lua#L5059)）在本版**不是场上数量硬上限**：`_maxflotsam` 除定义（[L59](../../../raw/current/scripts/components/flotsamgenerator.lua#L59)）外只有三处消费——正数开关（`ToggleUpdate` 只在该值 >0 时启动更新循环，≤0 时停止并取消全部排程，[L159-L183](../../../raw/current/scripts/components/flotsamgenerator.lua#L159-L183)）、存读档往返（[L377-L402](../../../raw/current/scripts/components/flotsamgenerator.lua#L377-L402)）与调试字符串分母（[L427-L432](../../../raw/current/scripts/components/flotsamgenerator.lua#L427-L432)），常规排程与 `SpawnFlotsam` 都不按当前实例数截断。到点执行时玩家必须有当前平台（`GetCurrentPlatform()`，船或其他可行走平台），否则本轮不出、只重排（[L107-L123](../../../raw/current/scripts/components/flotsamgenerator.lua#L107-L123)）。落点在以玩家为圆心、半径 40（`RANGE`）的扇形上取点，逐点要求：`IsSurroundedByWater(…, 2)`（环水判定的半径参数传 2）、35 单位（`RANGE−SHORTRANGE`）内无 `player`／`flotsam` 标签实体、5 单位（`SHORTRANGE`）内无 `INLIMBO`／`fx` 实体（常量 [L37-L38](../../../raw/current/scripts/components/flotsamgenerator.lua#L37-L38)、检查 [L70-L105](../../../raw/current/scripts/components/flotsamgenerator.lua#L70-L105)）——是两圈世界单位过滤，不是地皮格数；行船速度会偏置扇形朝向（[L81-L96](../../../raw/current/scripts/components/flotsamgenerator.lua#L81-L96)）。权重表 7 名（[L19-L28](../../../raw/current/scripts/components/flotsamgenerator.lua#L19-L28)）中 `oceanfishableflotsam_water` 权重 1（与 driftwood_log／cutgrass／twigs 同权，船骸碎片各 0.3）。生成时 50% 概率旋转 180°（[L332-L335](../../../raw/current/scripts/components/flotsamgenerator.lua#L332-L335)）。
- **沉没计时（仅生成器产物）**：`SpawnFlotsam` 生成后调 `setinsttoflotsam`——加 `flotsam` 标签并挂 `timer("flotsamgenerator_sink")`，寿命 3–4 天（基准 `TOTAL_DAY_TIME×3` 加 0–1 天随机增量，[L303-L320](../../../raw/current/scripts/components/flotsamgenerator.lua#L303-L320)、[L40-L41](../../../raw/current/scripts/components/flotsamgenerator.lua#L40-L41)）；到期走实体自己的 `overrideflotsamsinkfn`——水中形态播 `dissappear` 动画后移除（清醒时）或直接移除（休眠时）（[oceanfishableflotsam.lua L199-L206](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L199-L206)），没有该回调的漂浮物走默认 `splash_sink`＋Remove（[flotsamgenerator.lua L205-L216](../../../raw/current/scripts/components/flotsamgenerator.lua#L205-L216)）。存档只保存／恢复已追踪实体的 GUID 与剩余时长，不负责新实体（[L377-L419](../../../raw/current/scripts/components/flotsamgenerator.lua#L377-L419)）。
- **陆形回海（无计时）**：陆上形态被丢到海面（`on_landed` 且落点是海洋）→ 推 `onsink` → `OnSink` 在原地生成水中形态并移除自身（[L291-L301](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L291-L301)）——残骸不会被"丢海里销毁"；但 `OnSink` 与水形态工厂都不调 `setinsttoflotsam`，这条原版转换分支产出的水中形态**没有沉没计时**、也没有 `flotsam` 标签，不进生成器追踪，会一直浮着直到被再次钓获或打捞。另一条独立路径：钓获投射物落水复用同一实体回游泳形态（[L116-L138](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L116-L138)），该实体原带的计时（若有）继续走。

## 获取路径

### 海钓钩取（水中形态）

- 挂钩：抛竿后水形态凭 `oceanfishinghookable` 标签可被钩住；`OnUpdate` 周期任务（0 间隔）在 1.4 格内找 `fishinghook` 并 `SetRod`（[L68-L99](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L68-L99)）；张力超过 `LINE_TENSION_HIGH`（0.80）后按张力插值 0.5→2.25 加速收向竿（[L78-L91](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L78-L91)）。距竿主人 `catch_distance`（2）＋0.25 内加 `oceanfishing_catchable` 标签（[oceanfishable.lua L125-L132](../../../raw/current/scripts/components/oceanfishable.lua#L125-L132)）。
- 收获换实体：钓获触发 `MakeProjectile` → 水形态加 `complexprojectile` 飞向落点（[L140-L157](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L140-L157)）；`OnLand` 分流（[L116-L138](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L116-L138)）：落水 → 恢复游泳形态（继续被钓）；落陆 → 原地生成**陆上形态**＋2 帧后父挂 `flotsam_puddle` 水洼，水中形态移除。竿侧动作与手感归 [[reference/prefabs/ocean-fish|海鱼]]。

### 绞盘打捞（水中形态）

- [[reference/prefabs/boat-waterpump-and-winch#放线与打捞|绞盘]]（船载 `winch`）爪头放下时找 `winchtarget`，线长够到 `depth = 2` 即 `Salvage()`：`OnSalvage` 在原位生成**陆上形态**并作为返回值（[L208-L212](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L208-L212)、[winchtarget.lua L19-L25](../../../raw/current/scripts/components/winchtarget.lua#L19-L25)），绞盘把产物收进自己的容器、推 `on_salvaged`，水中形态 Remove（[winch.lua L127-L167](../../../raw/current/scripts/prefabs/winch.lua#L127-L167)、[L169-L188](../../../raw/current/scripts/prefabs/winch.lua#L169-L188)）。漩涡与竞技场也有同款 Salvage 调用（[oceanwhirlportalphysics.lua L197](../../../raw/current/scripts/components/oceanwhirlportalphysics.lua#L197)）。
- 产物进入绞盘容器后由玩家取出；因 `canonlygoinpocket`，取出时不会被自动设为手持。

### 拾取产物

- 玩家对陆上形态出拾取动作 → `Pickable:Pick`（[pickable.lua L535-L583](../../../raw/current/scripts/components/pickable.lua#L535-L583)）调用 `onpickedfn`＝`OnPicked`（[L182-L197](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L182-L197)）：**2 次**加权随机掉落（本地权重表 [L18-L50](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L18-L50)）：海带 35、割下的草 19、树枝 15、浮木原木／乌鸦羽毛／烂鱼各 5、球茎海带根 1、10 种小饰品各 0.20、海钓浮标（球形／椭圆）各 1、六色匙型／旋转亮片假饵各 1/3、乌鸦装饰鱼钩 1.0。万圣夜活动期间再掷一次 `TryLuckRoll`——基础概率 0.1（`TUNING.HALLOWEEN_ORNAMENT_FLOTSAM_CHANCE`，[tuning.lua L2906](../../../raw/current/scripts/tuning.lua#L2906)），有拾取者时按其 luck 修正——成功掉一枚随机万圣节饰品（[L189-L193](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L189-L193)）。随后播 `flotsam_break` 碎裂。`Pick` 在回调后置 `canbepicked = false`，并因 `remove_when_picked` 把本体 `Remove()`（[pickable.lua L577-L579](../../../raw/current/scripts/components/pickable.lua#L577-L579)）——本 prefab 无 product 配置，产物全靠回调在原地生成，本体自始至终不进玩家背包。
- `OnPicked` 源码注释称返回 true 可阻止 inventoryitem 交出本体，但 `Pickable:Pick` 不消费 `onpickedfn` 的返回值（[pickable.lua L553-L555](../../../raw/current/scripts/components/pickable.lua#L553-L555)）；"本体不给玩家"实际由无 product 配置与 `remove_when_picked` 保证，该返回值在本快照内没有实际消费方。
- 作祟：`OnHaunt` 掷 `HAUNT_CHANCE_OCCASIONAL`（0.25）成功时**直接调用** `OnPicked(inst, nil)`——同样掉 2 次加权产出与 `flotsam_break`，但未经 `Pick`：`remove_when_picked` 不触发、本体保留，可被继续拾取；作祟路径 `picker` 为 nil，万圣夜追加按纯 0.1 基础概率判定；成功后把 `hauntvalue` 升到 `HAUNT_MEDIUM`（[L283-L289](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L283-L289)）。
- **缺口**：`lootdropper:SetChanceLootTable("oceanfishableflotsam")`（[L338](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L338)）引用的共享掉落表在快照全部 scripts 内没有 `SetSharedLootTable` 注册——该组件路径实际掉不出东西，真实掉落只走上面的本地权重表；模组若复用 `DropLoot` 需自行注册同名表。

## 常见陷阱与限制

- **边界：检索按双注册名走**：文件首注册是 `oceanfishableflotsam_water`，`Prefab("oceanfishableflotsam")` 在第二行；只按本名找"首个 Prefab"会错拿水中形态。
- **边界：没有鲜度**：两个工厂都没挂 `perishable`（全文核验），拾取产物的新鲜度是产物自己的事；给残骸加"腐坏"是模组行为不是原版行为。
- **边界：水形态不可直接拾取**：`notarget`＋`NOCLICK`＋无 inventoryitem，想"捡海里的残骸"只能钩取或打捞；`NOBLOCK` 允许在其上建造。
- **边界：打捞产物落水回流**：绞盘打捞出的陆上形态若被丢回海面会转回水中形态，但该转换不挂沉没计时（见[生成与沉没循环](#生成与沉没循环)），只会作为无计时、无 `flotsam` 标签的漂浮物一直存在；批量打捞后想囤在甲板需注意别掉下船。
- **边界：生成依赖海洋世界**：`flotsamgenerator` 只在 `TheWorld.has_ocean` 时找落点；无海世界不会生成。

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对水中浮物的绞盘打捞回调及船具入口。

- 源码审阅：2026-11-18，steam-buildid:26474873。`prefabs/oceanfishableflotsam.lua` 全文（双工厂、钩取收线、投射落点分流、拾取权重表、作祟、漏沉回调）；`components/flotsamgenerator.lua` 全文（权重、排程、计时、存档）；`components/oceanfishable.lua` 全文（挂钩与可获标签）；`components/winchtarget.lua` 全文；`prefabs/winch.lua` 打捞段；`prefabs/forest.lua` 组件挂载与 prefab 声明行；`components/oceanwhirlportalphysics.lua` Salvage 调用行；tuning 数值核验。修订复验：`flotsamgenerator.lua` 首发／后续排程与 `_timescale`（L125-L133）、执行平台要求（L107-L123）、落点两圈过滤与环水（L37-L38、L70-L105）、`setinsttoflotsam` 寿命公式（L303-L320）、存读档边界（L377-L419）；`components/pickable.lua` `Pick` 对 `onpickedfn` 返回值不消费、`remove_when_picked` 移除本体（L535-L583）；本 prefab `OnSink`／`OnHaunt`／`OnLanded` 行号复核；tuning `HAUNT_CHANCE_OCCASIONAL = 0.25`。二轮修订复验（2026-11-19）：`_maxflotsam` 全部消费点逐处核验（定义 L59、正数开关 L160、OnSave L380、OnLoad L402、调试分母 L432），确认 `ScheduleSpawn`（L125-L133）、`SpawnFlotsamForPlayer`（L107-L123）与 `SpawnFlotsam`（L322-L342）均无当前实例数比较；tuning `FLOTSAM_SPAWN_MAX = 4`（L5041）。
- 未核验：海钓竿与浮标的钓获动作细节（归 ocean-fish 页）、`flotsam_puddle`／`flotsam_break` FX 内部（归 flotsam_puddle 页）、`TryLuckRoll` 的 luck 修正公式内部（入口分支已核：无拾取者 roll≤基础值、有拾取者经 luck 修正）、绞盘线长与放爪动画细节。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
