---
title: "三色世界蘑菇与八种生熟蘑菇帽"
created: "2026-11-08"
updated: "2026-12-20"
type: prefab
summary: "红、绿、蓝蘑菇植株的相位开合、下雨原地再生、挖取与世界补生。另查三色及月亮蘑菇的八种生熟帽、三维鲜度、烤制、来源与月亮蘑菇昏睡。"
aliases: ["red_cap", "red_cap_cooked", "green_cap", "green_cap_cooked", "blue_cap", "blue_cap_cooked", "moon_cap", "moon_cap_cooked", "red_mushroom", "green_mushroom", "blue_mushroom", "红蘑菇", "绿蘑菇", "蓝蘑菇", "蘑菇采摘时间", "蘑菇挖掘", "三色生熟帽", "采摘的红蘑菇", "熟红蘑菇", "采摘的绿蘑菇", "熟绿蘑菇", "采摘的蓝蘑菇", "熟蓝蘑菇", "月亮蘑菇", "熟月亮蘑菇", "蘑菇", "蘑菇族"]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mushrooms.lua", "prefabs/moon_mushroom.lua", "prefabs/mushroom_farm.lua", "prefabs/mushtree.lua", "prefabs/mushtree_moon.lua", "prefabs/mushgnome.lua", "prefabs/molebathill.lua", "prefabs/toadstool.lua", "prefabs/skilltree_wormwood.lua", "components/edible.lua", "components/perishable.lua", "components/stackable.lua", "components/cookable.lua", "components/cooker.lua", "actions.lua", "componentactions.lua", "components/tradable.lua", "components/pickable.lua", "components/worldstate.lua", "components/snowmandecoratable.lua", "components/regrowthmanager.lua", "standardcomponents.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "map/customize.lua", "map/forest_map.lua", "map/graphnode.lua", "map/terrain.lua", "map/rooms/forest/DLCrooms.lua", "map/rooms/cave/generic.lua", "map/rooms/cave/fungusnoise.lua", "map/rooms/cave/bluemush.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 三色世界蘑菇与八种生熟蘑菇帽

## 快速判断

- 职责与适用：`MakeMushroom` 为每色返回地面蘑菇、生帽、熟帽。月亮蘑菇另注册两种帽。本页覆盖三株和八件物品。[数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L447-L488)、[注册](../../../raw/current/scripts/prefabs/mushrooms.lua#L430-L444)、[月亮蘑菇](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L170-L171)
- 优先使用：调三维／保质／堆叠先看[生熟数值](#生熟数值与鲜度)；烤制产物看[烤制链](#烤制链)；获得看[获得路径](#世界蘑菇与获得路径)；月亮蘑菇的昏睡与醒神接线看[月亮蘑菇的食用回调](#月亮蘑菇的食用回调)。
- 重要副作用：生帽与熟帽的负生命或负理智赋值会立即给实体打 `badfood`；月亮蘑菇在进食者未被冰冻／钉住／石化时施加昏睡或困倦（有坐骑会同时推坐骑昏睡，技能另有分支；3 秒只是时长参数），熟月亮蘑菇扣饥饿与理智但清除眩晕。[badfood](../../../raw/current/scripts/components/edible.lua#L1-L7)、[睡眠](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L25-L49)、[醒神](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L112-L116)
- 修改边界：地面动作与两套再生见[世界蘑菇与获得路径](#世界蘑菇与获得路径)。蘑菇树、农场、地精、蝠丘和蟾蜍在此只作产物来源。

## 注册与构造

三色世界蘑菇走 `mushfn`，注册见[世界蘑菇表](#世界蘑菇与获得路径)。八种蘑菇帽分属三色的 `capfn`／`cookedfn` 与月亮工厂。[三色工厂](../../../raw/current/scripts/prefabs/mushrooms.lua#L430-L444)、[月亮工厂](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L170-L171)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `red_cap` | `capfn` → `capcommonfn`：bank／build＝`mushrooms`、`PlayAnimation("red_cap")`、`pickupsound="vegetation_firm"`、公共端 tag `cookable`／`mushroom`、浮水 `{"small",0.1,0.88}` → `SetPristine` → 主模拟挂组件 | `cookable.product="red_cap_cooked"`；主模拟末挂 `snowmandecor`。堆叠 40。[公共函数](../../../raw/current/scripts/prefabs/mushrooms.lua#L302-L362)、[红帽数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L450-L460) |
| `red_cap_cooked` | `cookedfn` → `cookedcommonfn`：同名 bank／build、`PlayAnimation("red_cap_cooked")`、浮水 `{"small",0.05,0.9}` → `SetPristine` → 主模拟 | 组件为 stackable／tradable／inspectable／fuel／burnable／propagator／inventoryitem／edible／perishable／hauntable；**无** `cookable`、**无** `mushroom` tag、无 `snowmandecor`。[熟帽工厂](../../../raw/current/scripts/prefabs/mushrooms.lua#L364-L415) |
| `green_cap` | 同 `capfn`：`PlayAnimation("green_cap")` | 数值与 `red_cap` 不同（见[生熟数值](#生熟数值与鲜度)）；堆叠 40；同样可烤制、可作雪人装饰。[绿帽数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L463-L473) |
| `green_cap_cooked` | 同 `cookedfn`：`PlayAnimation("green_cap_cooked")` | 熟态只有 `HEALING_TINY` 的负生命与 `SANITY_MED` 的理智；除燃料外无专属接线。 |
| `blue_cap` | 同 `capfn`：`PlayAnimation("blue_cap")` | 生帽是四色里唯一给 `HEALING_MED` 正生命的一件；理智 `−SANITY_MED`。[蓝帽数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L476-L486) |
| `blue_cap_cooked` | 同 `cookedfn`：`PlayAnimation("blue_cap_cooked")` | 熟态生命转为 `−HEALING_SMALL`、理智 `+SANITY_SMALL`。 |
| `moon_cap` | `capfn`（moon_mushroom.lua）：bank／build＝`moon_cap`、`PlayAnimation("moon_cap")`、tag `cookable`／`moonmushroom`／`mushroom`、浮水 `{"med",0.0,0.7}` → `SetPristine` → 主模拟 | 多一条 `edible:SetOnEatenFn(mooncap_oneaten)`；`cookable.product="moon_cap_cooked"`；**无** `snowmandecor`、无燃料。[月亮生帽](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L51-L109) |
| `moon_cap_cooked` | `cookedfn`：同名 bank／build、`PlayAnimation("moon_cap_cooked")`、浮水 `{"small",0.05,1.0}` → `SetPristine` → 主模拟 | 燃料 `TINY_FUEL`、食用回调 `mooncap_cooked_oneaten`；无 `mushroom`／`moonmushroom` tag，不可再烤、不可进蘑菇农场。[月亮熟帽](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L118-L168) |

数据表每项 11 个字段：`name`、`animname`、`pickloot`（生帽名，也拼出熟帽名）、`open_time`、生三维 `sanity`／`health`／`hunger`、熟三维 `cookedsanity`／`cookedhealth`／`cookedhunger` 与 `transform_prefab`；后者未被消费，对应的 `transformer` 接线整段被注释。[字段与三行数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L447-L488)、[注释段](../../../raw/current/scripts/prefabs/mushrooms.lua#L241-L245)

- `capcommonfn` 在 `SetPristine` 前把 `cookable`／`mushroom` 写进公共端供客户端识别，组件只在主模拟添加。[tag](../../../raw/current/scripts/prefabs/mushrooms.lua#L318-L320)、[组件](../../../raw/current/scripts/prefabs/mushrooms.lua#L356-L357)
- 月亮蘑菇的 `moonmushroom` tag 只用于蘑菇农场的准入判断，不参与烤制。[tag](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L67-L73)、[农场判定](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L265)

## 生熟数值与鲜度

时间基准 `seg_time`＝30、`total_day_time`＝480 秒，`perish_warp`＝1；饥饿基准 `calories_per_day`＝75。[时间基准](../../../raw/current/scripts/tuning.lua#L19-L20)、[perish_warp](../../../raw/current/scripts/tuning.lua#L47-L47)、[热量基准](../../../raw/current/scripts/tuning.lua#L41-L41)

八注册的食物类型统一为 `FOODTYPE.VEGGIE`，鲜度统一 `SetPerishTime(TUNING.PERISH_MED)`＝10 天（4800 秒），腐坏替换 `spoiled_food`；堆叠统一 `TUNING.STACK_SIZE_SMALLITEM`＝40。[食性](../../../raw/current/scripts/constants.lua#L2025-L2029)、[生帽鲜度](../../../raw/current/scripts/prefabs/mushrooms.lua#L347-L350)、[熟帽鲜度](../../../raw/current/scripts/prefabs/mushrooms.lua#L409-L412)、[月亮鲜度](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L98-L101)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L81-L83)

| 注册 | 饥饿／生命／理智 | badfood | 备注与证据 |
|---|---|---|---|
| `red_cap` | 12.5／**−20**（`−HEALING_MED`）／0 | 有 | 负生命使生吃成为净损失。[红帽行](../../../raw/current/scripts/prefabs/mushrooms.lua#L455-L457) |
| `red_cap_cooked` | 0／+1（`HEALING_TINY`）／**−10**（`−SANITY_SMALL`） | 有 | 熟后只补 1 生命并扣 10 理智。[红熟行](../../../raw/current/scripts/prefabs/mushrooms.lua#L457-L459) |
| `green_cap` | 12.5／0／**−50**（`−SANITY_HUGE`） | 有 | 三色生帽里理智惩罚最大。[绿帽行](../../../raw/current/scripts/prefabs/mushrooms.lua#L467-L471) |
| `green_cap_cooked` | 0／**−1**（`−HEALING_TINY`）／+15（`SANITY_MED`） | 有 | 熟后理智回正，但生命仍为负。[绿熟行](../../../raw/current/scripts/prefabs/mushrooms.lua#L470-L472) |
| `blue_cap` | 12.5／**+20**（`HEALING_MED`）／**−15**（`−SANITY_MED`） | 有 | 唯一生吃给大额生命的一件。[蓝帽行](../../../raw/current/scripts/prefabs/mushrooms.lua#L480-L484) |
| `blue_cap_cooked` | 0／**−3**（`−HEALING_SMALL`）／+10（`SANITY_SMALL`） | 有 | 熟后生命转负、理智回正。[蓝熟行](../../../raw/current/scripts/prefabs/mushrooms.lua#L483-L485) |
| `moon_cap` | 12.5／0／+10（`SANITY_SMALL`） | 无 | 食用回调附加昏睡，见[月亮蘑菇的食用回调](#月亮蘑菇的食用回调)。[月亮生帽行](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L92-L96) |
| `moon_cap_cooked` | **−12.5**（`−CALORIES_SMALL`）／0／**−10**（`−SANITY_SMALL`） | 有 | 熟后扣饥饿与理智，但清除眩晕。[月亮熟帽行](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L156-L160) |

`badfood` 只由 `edible` 的 `healthvalue < 0` 或 `sanityvalue < 0` 触发，**不看饥饿**：因此 `moon_cap_cooked` 即便触发了负饥饿，也是靠 −10 理智进入 `badfood`；`moon_cap` 的正理智不吃惩罚。[判定](../../../raw/current/scripts/components/edible.lua#L1-L7)

### 烤制链

- 四个生帽（三色 + 月亮）都在主模拟挂 `cookable`，`product` 分别指向同名 `_cooked`；熟帽没有 `cookable`，不能二次烤制。[三色](../../../raw/current/scripts/prefabs/mushrooms.lua#L356-L357)、[月亮](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L105-L106)
- 服务端 `ACTIONS.COOK` 从持有者物品栏取出待烤食材，交给 `Cooker:CookItem` → `Cookable:Cook`：新物品生成后，原料被 `Remove`，产物进入原持有者物品栏。[动作](../../../raw/current/scripts/actions.lua#L2014-L2040)、[锅](../../../raw/current/scripts/components/cooker.lua#L25-L50)
- `Cookable:Cook` 会把「已损失的新鲜度打五折」传给产物：`new_percent = 1 - (1 - raw_percent) * 0.5`。生帽与熟帽都是 10 天，满鲜生帽烤完仍满鲜，陈旧生帽烤后会回到两态之间的一半损失。[结算](../../../raw/current/scripts/components/cookable.lua#L28-L35)
- 熟帽额外带 `fuel`（`TINY_FUEL`＝7.5）且可燃烧 3 秒；生帽没有 `fuel`。八件的燃烧、熟帽的燃料都只在主模拟。[燃料](../../../raw/current/scripts/prefabs/mushrooms.lua#L392-L394)、[燃烧](../../../raw/current/scripts/prefabs/mushrooms.lua#L336-L337)、[常量](../../../raw/current/scripts/tuning.lua#L1683-L1691)
- 可烤目标在客户端靠 `cookable` tag 识别，服务端才检查 `components.cookable`；只给 tag 不给组件不会真的产出熟帽。[cookable 组件](../../../raw/current/scripts/components/cookable.lua#L18-L38)

### 月亮蘑菇的食用回调

- `mooncap_oneaten` 先排除被冰冻、被钉住、被石化的进食者，然后取 `MOON_MUSHROOM_SLEEPTIME`＝3 秒。**分支不是互斥的**：有坐骑时先对坐骑推 `ridersleep`（`sleepiness=4`），**不 return**，随后仍会走进食者自己的分支——Wormwood 技能 `wormwood_moon_cap_eating` 激活时在进食者位置生成 `sleepcloud_lunar` 并 `SetOwner`，否则按 `sleeper`／`grogginess` 施加 `AddSleepiness(4, 3)` 或 `AddGrogginess(2, 3)`，两者都没有才推 `knockedout`；3 秒是传给这些调用的时长参数，是否生效取决于目标身上的组件。[回调](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L25-L49)、[技能](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L139-L147)
- `mooncap_cooked_oneaten` 在进食者仍有效且有 `grogginess` 时调用 `ResetGrogginess()`，因此熟月亮蘑菇是「以饥饿和理智换醒神」的解毒类食物。[熟回调](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L112-L116)

## 世界蘑菇与获得路径

三株由数据表的 `name` 进入 `Prefab(data.name, mushfn, …)`，共用 `mushcommonfn`。网络实体与动画在公共端初始化，主模拟挂采摘、挖掘和雨计数。[注册循环](../../../raw/current/scripts/prefabs/mushrooms.lua#L490-L499)、[工厂注册](../../../raw/current/scripts/prefabs/mushrooms.lua#L430-L444)、[端分界](../../../raw/current/scripts/prefabs/mushrooms.lua#L172-L195)、[交互接线](../../../raw/current/scripts/prefabs/mushrooms.lua#L218-L257)

| 地面注册 | 开放相位与采摘物 | 证据 |
|---|---|---|
| 红蘑菇 `red_mushroom` | `day`，产 `red_cap` | [数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L450-L453)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351350-L351352) |
| 绿蘑菇 `green_mushroom` | `dusk`，产 `green_cap` | [数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L463-L466)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L346210-L346212) |
| 蓝蘑菇 `blue_mushroom` | `night`，产 `blue_cap` | [数据](../../../raw/current/scripts/prefabs/mushrooms.lua#L476-L479)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L342310-L342312) |

- **采摘门禁**：构造按 `cavephase` 设初始状态。切相且未采空时，开合任务延后约 3～9 秒切换 `caninteractwith`。未采空且能交互才有 `pickable` 标签，普通采摘候选还排除 `fire`／`intense`。实际采摘时组件再查 `canbepicked`、`caninteractwith` 与 `stuck`。[相位与初态](../../../raw/current/scripts/prefabs/mushrooms.lua#L255-L265)、[延迟](../../../raw/current/scripts/prefabs/mushrooms.lua#L56-L72)、[开合回调](../../../raw/current/scripts/prefabs/mushrooms.lua#L197-L216)、[标签](../../../raw/current/scripts/components/pickable.lua#L1-L7)、[候选](../../../raw/current/scripts/componentactions.lua#L665-L669)、[执行](../../../raw/current/scripts/components/pickable.lua#L535-L555)
- **摘后原地再生**：摘下把 `rain` 设成随机 11～20。构造时已排周期任务，首次约 30～60 秒，之后每 30 秒检查；空株在下雨的检查点减 1，归零直接 `Regen()`。再生回调先收起交互，适相再排开放。冬季 helper 暂停的是 `pickable` 自带计时，雨任务自身照常判断下雨与空株；该株也不挂 `witherable`。[采后与雨检查](../../../raw/current/scripts/prefabs/mushrooms.lua#L16-L48)、[再生相位](../../../raw/current/scripts/prefabs/mushrooms.lua#L74-L83)、[周期](../../../raw/current/scripts/prefabs/mushrooms.lua#L247-L257)、[冬季暂停](../../../raw/current/scripts/standardcomponents.lua#L830-L841)、[Regen](../../../raw/current/scripts/components/pickable.lua#L386-L396)
- **挖取**：1 点 `DIG` 后移除植株。尚未采空掉 2 个同色帽，已采空掉 1 个。判定只读 `canbepicked`，闭合的满株也给 2 个。[挖取回调](../../../raw/current/scripts/prefabs/mushrooms.lua#L228-L239)、[余量判定](../../../raw/current/scripts/components/pickable.lua#L382-L384)
- **挖除后的世界补生**：`onremove` 推 `beginregrowth`。世界计时基准是 20 游戏日，对应的 `isday`／`isdusk`／`isnight` 期间以 2 倍推进，实际还受轮询、玩家距离和落点条件限制。该倍率读取世界相位标记，株体开合读取 `cavephase`。[挂接](../../../raw/current/scripts/standardcomponents.lua#L1627-L1640)、[落点](../../../raw/current/scripts/components/regrowthmanager.lua#L83-L105)、[倍率](../../../raw/current/scripts/components/regrowthmanager.lua#L198-L212)、[常量](../../../raw/current/scripts/tuning.lua#L3193-L3195)、[相位标记](../../../raw/current/scripts/components/worldstate.lua#L63-L80)
- **作祟换色**：对世界蘑菇作祟有 `HAUNT_CHANCE_OCCASIONAL`＝25% 概率换成同类型另一颜色，保留可摘／入土状态；否则开放时关回土里。[换色表](../../../raw/current/scripts/prefabs/mushrooms.lua#L101-L115)、[回调](../../../raw/current/scripts/prefabs/mushrooms.lua#L121-L170)
- **世界生成的地块过滤**：`mushroom` 生成选项用于地表和洞穴，映射到三色注册。房间的分布流程按候选点地皮筛选，`pickspawnprefab` 把命中 `terrain.filter` 的品种从加权池移除。三色显式排除 ROAD／WOODFLOOR／SCALE／CARPET／CHECKER／ROCKY／DESERT_DIRT／MONKEY_DOCK，不排除 MARSH 和 DIRT，公共循环再加 ARCHIVE／VAULT／VAULT_CLEAN。挖除后的运行时补生另查该管理器的落点条件。[设置](../../../raw/current/scripts/map/customize.lua#L376)、[映射](../../../raw/current/scripts/map/forest_map.lua#L206)、[房间布点](../../../raw/current/scripts/map/graphnode.lua#L449-L463)、[先筛后抽](../../../raw/current/scripts/map/forest_map.lua#L21-L48)、[显式排除](../../../raw/current/scripts/map/terrain.lua#L52-L54)、[追加](../../../raw/current/scripts/map/terrain.lua#L149-L154)、[运行时落点](../../../raw/current/scripts/components/regrowthmanager.lua#L59-L105)
- **房间分布权重举例**：地表 `BGDeciduous` 三色各 0.3，洞穴 `CaveExitRoom` 各 0.1。`FungusNoiseForest` 三色各 0.5，`FungusNoiseMeadow` 各 2.5。蓝菇区例子只列蓝菇，`BlueMushForest` 为 0.5，`BlueMushMeadow` 为 2.5。这些权重在候选池中过滤后参与抽取。[落叶林](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L111-L140)、[洞穴出口](../../../raw/current/scripts/map/rooms/cave/generic.lua#L15-L36)、[菌地林](../../../raw/current/scripts/map/rooms/cave/fungusnoise.lua#L9-L23)、[菌地草地](../../../raw/current/scripts/map/rooms/cave/fungusnoise.lua#L35-L49)、[蓝菇林](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L9-L18)、[蓝菇草地](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L32-L41)

| 获得路径 | 产出 | 条件与证据 |
|---|---|---|
| 世界蘑菇采摘 | `red_cap`／`green_cap`／`blue_cap` | 开放且未采空，在切相延迟后按实际交互状态结算。 |
| 世界蘑菇挖掘 | 同上 | 判当前采空状态，满株给 2 个，空株给 1 个。 |
| [[reference/prefabs/mushroom_farm#种植与采收|蘑菇农场（mushroom_farm）]] | 生菇帽或彩色孢子对应的菇帽 | 彩色孢子或沃姆伍德产量升级可把上限从 4 提到 6。种下即长第一份，后续间隔为 3.75 游戏日乘种植者时长倍率再除以上限 `N`，无中断且无催熟时到满产共等 `N−1` 个间隔。每次成功采收扣一次，积雪刷新处理已有可采产物时按份掉 `spoiled_food`，也扣一次。4 次耗尽后用一件 `livinglog` 修复。[生长](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L46-L76) [雪损与采收](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L115-L142) [修复](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L275) [常量](../../../raw/current/scripts/tuning.lua#L1671-L1673) |
| `mushtree_small`／`mushtree_medium`／`mushtree_tall` | 绿／红／蓝帽 | 砍倒后 `DropLoot` 给固定表：小树 `log`＋`green_cap`、中树 `log`＋`red_cap`、高树 2 `log`＋`blue_cap`；树桩另留。[树数据](../../../raw/current/scripts/prefabs/mushtree.lua#L309-L351)、[掉落](../../../raw/current/scripts/prefabs/mushtree.lua#L626-L633) |
| `mushtree_moon`（月亮蘑菇树） | `moon_cap` | 砍倒固定掉 2 `log`＋1 `moon_cap`。[数据](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L74-L92)、[掉落](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L222-L230) |
| `mushgnome`（蘑菇地精） | `moon_cap`×2 | 共享掉落表两条 `moon_cap` 均为 1.0 概率。[掉落](../../../raw/current/scripts/prefabs/mushgnome.lua#L18-L29) |
| `molebathill`（裸鼹蝠丘） | `moon_cap` | 随机挖掘表权重 0.5，每次抽 2 件（同表有胡萝卜种子 0.10、草 5）。[表](../../../raw/current/scripts/prefabs/molebathill.lua#L12-L21) |
| `toadstool`／`toadstool_dark`（毒菌蟾蜍） | 三色帽各 1.0＋0.33＋0.33 | 两份蟾蜍掉落表相同三色条目。[普通](../../../raw/current/scripts/prefabs/toadstool.lua#L100-L110)、[暗影](../../../raw/current/scripts/prefabs/toadstool.lua#L126-L136) |
| 蘑菇农场种月亮蘑菇 | `moon_cap` | 准入要求 `moonmushroom` tag 且种植者已点 Wormwood 技能 `wormwood_moon_cap_eating`，否则拒绝并提示 `MUSHROOMFARM_NOMOONALLOWED`；月亮蘑菇没有孢子映射。[准入](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L265) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：edible | 写三维与 `FOODTYPE.VEGGIE`；月亮两态另设 `SetOnEatenFn` | 主模拟；`badfood` 在赋值时判定 | [[reference/components/edible#关键接口]]；[三色生](../../../raw/current/scripts/prefabs/mushrooms.lua#L341-L345)、[月亮](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L91-L96) |
| 组件：perishable | `SetPerishTime(PERISH_MED)`＋`StartPerishing`；腐坏替换 `spoiled_food` | 八件同值 10 天；主模拟 | [[reference/components/perishable#关键接口]]；[生](../../../raw/current/scripts/prefabs/mushrooms.lua#L347-L350)、[熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L409-L412) |
| 组件：stackable | 构造后显式把 `maxsize` 设为 40 | 生熟一致；组件默认是 20 | [[reference/components/stackable#关键接口]]；[设置](../../../raw/current/scripts/prefabs/mushrooms.lua#L330-L331)、[默认](../../../raw/current/scripts/components/stackable.lua#L23-L28) |
| 组件：cookable | `product` 指向同名熟帽；熟帽无此组件 | 仅生帽；客户端靠 tag 识别 | [[reference/components/cookable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/mushrooms.lua#L356-L357)、[Cook](../../../raw/current/scripts/components/cookable.lua#L18-L38) |
| 组件：fuel／burnable／propagator | 熟帽给 `TINY_FUEL`＝7.5；八件都 `MakeSmallBurnable`（3 秒）＋`MakeSmallPropagator` | 生帽无 `fuel`、熟帽无 `cookable` | [[reference/components/fuel#关键接口]]、[[reference/components/burnable#关键接口]]；[燃料](../../../raw/current/scripts/prefabs/mushrooms.lua#L392-L393)、[生](../../../raw/current/scripts/prefabs/mushrooms.lua#L336-L337)、[熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L394-L395) |
| 组件：tradable | 只挂载，不设 `goldvalue`（默认 0） | 八件都有；猪王拒收 | [[reference/components/tradable#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/mushrooms.lua#L333-L334)、[默认](../../../raw/current/scripts/components/tradable.lua#L1-L7) |
| 组件：hauntable | 帽：`MakeHauntableLaunchAndPerish`＋10% 换色；植物：25% 换色 | 帽换色保留堆叠／湿度／新鲜度；熟帽同样换色 | [[reference/components/hauntable#关键接口]]；[帽](../../../raw/current/scripts/prefabs/mushrooms.lua#L352-L354)、[回调](../../../raw/current/scripts/prefabs/mushrooms.lua#L273-L300) |
| 组件：pickable | 世界蘑菇只设产物与回调，不设再生秒数 | 仅三色世界蘑菇；相位与雨计数控制 | [[reference/components/pickable#关键接口]]；[SetUp](../../../raw/current/scripts/prefabs/mushrooms.lua#L218-L224)、[Regen](../../../raw/current/scripts/components/pickable.lua#L386-L396) |
| 组件：workable | 世界蘑菇可 `DIG`，1 次完成并移除 | 1～2 个帽；植株消失后交世界再生 | [[reference/components/workable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/mushrooms.lua#L228-L239) |
| 组件：snowmandecor | 生帽挂空标记组件，雪人装饰表按注册名取动画 | 仅 `red_cap`／`green_cap`／`blue_cap`；月亮生帽与所有熟帽没有 | [[reference/components/snowmandecor]]；[挂载](../../../raw/current/scripts/prefabs/mushrooms.lua#L359-L359)、[表](../../../raw/current/scripts/components/snowmandecoratable.lua#L11-L38) |
| 组件：floater／inventoryitem | `MakeInventoryFloatable` 控制浮水；`pickupsound` 只在生帽公共端设 | 生帽三色小号、月亮中号；熟帽小号 | [[reference/components/floater#关键接口]]；[生](../../../raw/current/scripts/prefabs/mushrooms.lua#L322-L322)、[熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L378-L378) |
| 关联 Prefab：`mushroom_farm` | 按 `mushroom` 或 `spore` 标签准入，带 `moonmushroom` 时另查给物者技能 | 主模拟给物路径，设施组件见 [[reference/prefabs/mushroom_farm#关联机制导航]] | [准入](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L265) |
| 资源：`anim/mushrooms.zip`／`anim/moon_cap.zip` | 三色与月亮各自一个 bank／build；生熟共用同一包 | 生帽动画名＝颜色帽／`moon_cap`，熟帽＝同名 + `_cooked` | [三色资产](../../../raw/current/scripts/prefabs/mushrooms.lua#L1-L14)、[月亮资产](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L1-L11) |

## 典型接入

### 统一八件蘑菇的堆叠与保质

- 前提与选择：服务端 `modmain.lua`；八件独立注册，须逐件 postinit，不能改本地数据表回灌。工厂在 postinit 之前就挂好 `perishable` 并 `StartPerishing()`（此刻满鲜），用 `SetNewMaxPerishTime` 按当前百分比换算、不会把已入包的食物回鲜。
- 生效与撤销：postinit 每次构造运行；停用模组恢复工厂原值。读档时 `Perishable:OnLoad` 照抄存档剩余秒数，比例按新上限重算。[SetNewMaxPerishTime](../../../raw/current/scripts/components/perishable.lua#L263-L267)
- 原版依据：八件的原始值见[生熟数值与鲜度](#生熟数值与鲜度)；工厂在挂完组件后立即 `StartPerishing`，故 postinit 改上限时仍满鲜。[Perishable:OnLoad](../../../raw/current/scripts/components/perishable.lua#L396-L408)

```lua
-- modmain.lua：八件蘑菇统一堆叠 20、保质 10 天
local function retune(prefab)
    AddPrefabPostInit(prefab, function(inst)
        if not GLOBAL.TheWorld.ismastersim then
            return
        end
        if inst.components.stackable ~= nil then
            inst.components.stackable.maxsize = 20
        end
        if inst.components.perishable ~= nil then
            inst.components.perishable:SetNewMaxPerishTime(GLOBAL.TUNING.PERISH_MED)
        end
    end)
end

for _, prefab in ipairs({
    "red_cap", "red_cap_cooked",
    "green_cap", "green_cap_cooked",
    "blue_cap", "blue_cap_cooked",
    "moon_cap", "moon_cap_cooked",
}) do
    retune(prefab)
end
```

- 调整与验证：单位：个与秒；`maxsize` 影响新构造实例，`SetNewMaxPerishTime` 对已有实例按比例保留。

## 常见陷阱与限制

- **误区：熟帽是生帽的升级**：`red_cap_cooked` 只回 1 生命却扣 10 理智，`green_cap_cooked` 仍 −1 生命，`blue_cap_cooked` 把 +20 变成 −3；只有月亮熟帽的「醒神」是独特收益。[红熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L457-L459)、[绿熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L470-L472)、[蓝熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L483-L485)
- **边界：`badfood` 不看饥饿**：判定只看负生命或负理智；月亮熟帽的负饥饿本身不触发，靠 −10 理智触发。[判定](../../../raw/current/scripts/components/edible.lua#L1-L7)
- **边界：只有生帽带 `mushroom` tag**：熟帽没有该 tag，不能塞进蘑菇农场；`moon_cap` 还另带 `moonmushroom`，农场只在种植者点了 Wormwood 技能时接受。[生 tag](../../../raw/current/scripts/prefabs/mushrooms.lua#L318-L320)、[准入](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L265)
- **边界：生帽无 `fuel`、熟帽无 `cookable`**：把熟帽当燃料可以，把熟帽再烤不行；反过来生帽可烤但作燃料无效。[生](../../../raw/current/scripts/prefabs/mushrooms.lua#L336-L350)、[熟](../../../raw/current/scripts/prefabs/mushrooms.lua#L386-L396)
- **边界：世界蘑菇没有普通再生计时器**：`SetUp(product, nil)` 不启动 `regentime`，只有 `inst.rain` 在雨中递减到 0 才 `Regen`；不下雨就不恢复可摘。[SetUp](../../../raw/current/scripts/components/pickable.lua#L222-L228)、[雨计数](../../../raw/current/scripts/prefabs/mushrooms.lua#L41-L48)
- **边界：作祟换色先弹飞再换**：帽的 `MakeHauntableLaunchAndPerish` 是主回调，`AddHauntableCustomReaction(..., true, false, true)` 作为副回调后执行；因此 10% 换色与 100% 弹飞叠加，新帽继承堆叠、湿度和新鲜度。[副回调](../../../raw/current/scripts/standardcomponents.lua#L1342-L1366)、[换色](../../../raw/current/scripts/prefabs/mushrooms.lua#L281-L289)
- **未核验**：农场产量／雪覆盖、月亮蘑菇昏睡与坐骑分支、quagmire 钩子均未运行验证；`event_server_data` 的 quagmire 数据不在本快照 `scripts` 根内。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。三色蘑菇的生成排除表不再列 MARSH 与 DIRT，运行期补生仍另查落点。仅静态核对，未实机测试。
- 源码审阅：Steam buildid 26474873。涵盖三色世界蘑菇的注册、显示名、开合、动作门禁、摘后雨计数和挖除补生。物品段核过八件生熟帽、来源、鲜度、作祟及月亮蘑菇食用回调。
- 名称依据：[生红](../../../raw/current/scripts/languages/chinese_s.po#L351340-L351342)、[熟红](../../../raw/current/scripts/languages/chinese_s.po#L351345-L351347)、[生绿](../../../raw/current/scripts/languages/chinese_s.po#L346200-L346202)、[熟绿](../../../raw/current/scripts/languages/chinese_s.po#L346205-L346207)、[生蓝](../../../raw/current/scripts/languages/chinese_s.po#L342300-L342302)、[熟蓝](../../../raw/current/scripts/languages/chinese_s.po#L342305-L342307)、[生月](../../../raw/current/scripts/languages/chinese_s.po#L348610-L348612)、[熟月](../../../raw/current/scripts/languages/chinese_s.po#L348615-L348617)。
- 未覆盖模组注入、全部动态生成点和缺失的 Gorge 事件数据。未运行游戏。

## 相关链接

- 同类数据表驱动的生熟食物：[[reference/prefabs/farm-crops-staple]]、[[reference/prefabs/farm-crops-fruit]]、[[reference/prefabs/wild-berries]]
- 可食与鲜度：[[reference/components/edible]]、[[reference/components/perishable]]
- 采摘与世界再生：[[reference/components/pickable]]、[[reference/components/regrowthmanager]]
- 关联 Prefab：[[reference/prefabs/farm-crops-spice]]——同层同族，本页只保留自身差异（对照见对方页）
- 同批可种产物的重型变体：[[reference/prefabs/giant-crops]]
- 蘑菇入锅的名称门槛见 [[reference/prefabs/crockpot-mushroom-cake-and-bait#配料门槛与基础收益|蘑菇蛋糕与酿夜帽]]。

返回 [[index/reference/prefabs/crops-seeds-gathered-index|作物、种子与采集物]]、[[index/reference/prefabs/index|Prefab 索引]]。
