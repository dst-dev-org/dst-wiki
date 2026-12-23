---
title: "避雷针（lightning_rod）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "避雷针参与天气落点 40 范围的改道。收到雷击事件后刷新一份电荷，随天亮递减剩余期限，WX-78 可整次取电，夜棍可按比例取电。"
aliases: ["lightning_rod", "lightning_rod_placer", "避雷针", "落雷重定向", "避雷针范围", "避雷针充电", "避雷针取电", "WX-78 避雷针充电", "夜棍取电", "lightning_rod_adventure", "lightning_rod_gothic", "lightning_rod_nautical", "lightning_rod_retro", "lightning_rod_robot", "哥特遣雷使", "惩戒避雷针", "实验能量虹吸管", "避雷针300X"]
tags: [prefab, building, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lightningrod.lua", "prefabs/mastupgrade_lightningrod.lua", "prefabutil.lua", "languages/chinese_s.po", "recipes.lua", "components/weather.lua", "components/clock.lua", "components/worldstate.lua", "componentutil.lua", "prefabs/moonstorm_lightning.lua", "components/battery.lua", "components/batteryuser.lua", "components/workable.lua", "components/lootdropper.lua", "tuning.lua", "standardcomponents.lua", "entityscript.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "prefabs/nightstick.lua", "prefabs/wx78.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 避雷针（lightning_rod）

## 快速判断

- 避雷针由天气在拟落点半径 40 的扫描内选中。原落点先受 `lightningblocker` 分流，选中避雷针后复查针位是否被已发现的挡雷物覆盖，最终雷型决定是否派发充能事件。[天气选点](../../../raw/current/scripts/components/weather.lua#L627-L660)、[分流与命中](../../../raw/current/scripts/components/weather.lua#L666-L699)
- 收到 `lightningstrike` 时亮灯并刷新 `chargeleft` 至少为 3。这个值同时容纳天亮计数与一份可取电荷。未取电时第三次天亮放空，第一段取决于被击时刻。[命中与日变](../../../raw/current/scripts/prefabs/lightningrod.lua#L42-L79)、[计数进位](../../../raw/current/scripts/components/clock.lua#L346-L354)、[实际电量](../../../raw/current/scripts/prefabs/lightningrod.lua#L100-L114)
- 以电池方式取电走 [[reference/components/batteryuser]]。无倍率成功取电会放空，数值倍率允许只扣一部分，接收者成功后才扣源。陆上主体的电池回调和桅杆的避雷导线要按各自工厂核对。[消费](../../../raw/current/scripts/prefabs/lightningrod.lua#L100-L132)、[调用流程](../../../raw/current/scripts/components/batteryuser.lua#L31-L48)、[桅杆接线](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L155-L187)

## 注册与构造

| 注册名 | 工厂与端分界 | 实际职责 |
|---|---|---|
| `lightning_rod` 避雷针 | `fn` 构造带 `structure`、`lightningrod` 标签及 Light 的联网实体，智能部署半径 0.5。主模拟才挂事件和组件 | 科学一级配方用 4 金块、1 切石，最小间距 1。Light 初始关闭，半径 1.5，充能态开启。[构造](../../../raw/current/scripts/prefabs/lightningrod.lua#L142-L196)、[工厂返回](../../../raw/current/scripts/prefabs/lightningrod.lua#L208-L209)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347515-L347517)、[配方](../../../raw/current/scripts/recipes.lua#L568) |
| `lightning_rod_placer` | 同厂 `MakePlacer`，以 `lightning_rod` bank／build 播放 `idle` | 配方的本地无网络预览，不持久化。[工厂返回](../../../raw/current/scripts/prefabs/lightningrod.lua#L209)、[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[注册返回](../../../raw/current/scripts/prefabutil.lua#L64) |
| 另厂皮肤 `lightning_rod_adventure`、`lightning_rod_gothic`、`lightning_rod_nautical`、`lightning_rod_retro`、`lightning_rod_robot` | 五者 `base_prefab` 均为此主体，依次为电鳗、哥特遣雷使、惩戒避雷针、实验能量虹吸管、避雷针300X | 皮肤回调更新动画 build，取电与雷击接线由此主体维护。[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7838-L7890)、[回调](../../../raw/current/scripts/prefabskin.lua#L1529-L1530)、[外观操作](../../../raw/current/scripts/prefabskin.lua#L106-L121)、[皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L403715-L403737) |

## 关联机制导航

| 对象或组件 | 关系 | 入口 |
|---|---|---|
| [[reference/components/weather]]、[[reference/components/lightningblocker]] | 天气发起 `ms_sendlightningstrike`，在主模拟筛出候选并选择是否给主体 `lightningstrike`。避雷针以标签参与改道 | [天气监听](../../../raw/current/scripts/components/weather.lua#L821-L823)、[天气发起](../../../raw/current/scripts/components/weather.lua#L1094-L1116)、[主体标签和监听](../../../raw/current/scripts/prefabs/lightningrod.lua#L162-L179) |
| [[reference/components/battery]]、[[reference/components/batteryuser]] | 安装三个电池回调，宿主管供电、部分倍率和消费。`inspectable` 只在 `charged` 时给 `CHARGED` 状态 | [组件接线](../../../raw/current/scripts/prefabs/lightningrod.lua#L188-L197)、[检查与消费](../../../raw/current/scripts/prefabs/lightningrod.lua#L94-L132)、[电池接口委派](../../../raw/current/scripts/components/battery.lua#L31-L46)、[协议时序](../../../raw/current/scripts/components/batteryuser.lua#L31-L48) |
| [[reference/prefabs/lightning_rod_fx|避雷针电弧动画]]、[[reference/prefabs/lightning|闪电表现]] | 避雷针自己播音并在当前针位生成电弧。天气另在最终落点生成本次雷电表现，月风暴产物走月风暴主体 | [针体电弧](../../../raw/current/scripts/prefabs/lightningrod.lua#L29-L38)、[天气落点](../../../raw/current/scripts/components/weather.lua#L695-L729)、[月风暴产物](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L58-L73)、[生成任务](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L105-L111) |
| [[reference/prefabs/mast-upgrades|桅杆的避雷导线]] | 桅杆件也在同一标签扫描内，自己接收雷击事件，但充能由桅杆件维护，主模拟装配无 `battery` | [桅杆件构造与接线](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L140-L190)、[充电回调](../../../raw/current/scripts/prefabs/mastupgrade_lightningrod.lua#L77-L96)、[陆上电池](../../../raw/current/scripts/prefabs/lightningrod.lua#L188-L194) |
| `workable`、`lootdropper`、`hauntable` | 主模拟配置锤击初始 4 点、受击动画和拆除掉物，并接积雪及月雹 helper；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作。主体没有挂燃烧组件 | [工作与作祟](../../../raw/current/scripts/prefabs/lightningrod.lua#L179-L205)、[锤毁与金属倒塌特效](../../../raw/current/scripts/prefabs/lightningrod.lua#L16-L27)、[工作量及完成回调](../../../raw/current/scripts/components/workable.lua#L130-L166)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |

### 拟落点、改道与挡雷

1. 天气从拟落点用半径 40 扫描 `lightningrod`、`lightningtarget` 或 `lightningblocker`，排除 `playerghost` 与 `INLIMBO`。遍历中每类一旦填入候选就保留，Lua 这里没有另做距离排序。挡雷物必须覆盖拟落点才能在第一层取得优先。[扫描和分支](../../../raw/current/scripts/components/weather.lua#L627-L660)
2. 若原落点由挡雷物接走，调用其 `DoLightningStrike`，该分支不向针派发。否则天气把落点移至选中针位，传入当前雷型，针位在月风暴时再覆盖。原落点已定为 `moonstorm_lightning` 时，移到风暴外且没有后置挡雷重设仍会沿用。天气以第一轮发现的挡雷物复查针位。命中后置挡雷物时，先尝试改为 `thunder`，再调用其 `DoLightningStrike`。只有针位在月风暴、把 `thunder` 再覆盖成 `moonstorm_lightning` 时，这次后置挡雷才会和针的充能结算同时发生。整个针分支以最终类型为 `lightning` 或 `moonstorm_lightning` 时派发 `lightningstrike`。[继承与覆盖](../../../raw/current/scripts/components/weather.lua#L666-L682)、[针位复查与派发](../../../raw/current/scripts/components/weather.lua#L684-L699)
3. 针分支处理完只生成最终表现实体，范围电击和点火的 `StrikeLightningAtPoint` 在没有前置挡雷、也没有选中针时的另一分支，且函数本身只处理普通 `lightning`。最终若生成月风暴闪电，仍会在其落点运行月玻璃逻辑。[派发与表现](../../../raw/current/scripts/components/weather.lua#L695-L729)、[电击和点火门禁](../../../raw/current/scripts/componentutil.lua#L1065-L1090)、[月玻璃生成](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L58-L73)、[主体调度](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L99-L111)

### 电荷、取电与拆除

- 进充能态时加 bloom、开 Light 并监听 `cycles`，每次有效命中都取 `max(现有 chargeleft, 3)` 并立刻播放一次电弧，后续电弧每次随机再排 10～40 秒。世界进入 `day` 时增加日计数，`cycles` 更新回调先播电弧，然后在 `chargeleft > 1` 时减 1，余量不大于 1 时清电荷、监听、光和电弧任务。一次雷击充满后若未取电且未再受击，会在第三次天亮时放空，第一段可能只跨很短一段夜末。[计时与命中](../../../raw/current/scripts/prefabs/lightningrod.lua#L29-L79)、[时钟](../../../raw/current/scripts/components/clock.lua#L346-L354)、[广播](../../../raw/current/scripts/components/clock.lua#L390-L393)、[世界状态](../../../raw/current/scripts/components/worldstate.lua#L24-L35)、[日计数写入](../../../raw/current/scripts/components/worldstate.lua#L59-L61)
- 正常取电进入 `CHARGE_FROM`，动作候选来自电池与接收者标签。主模拟执行时查目标电池，优先选动作携带的物品接收者，其次用操作者，玩家状态图分别选择物品或自身的动作表现。电池允许且接收回调返回成功后才执行减少电荷。[动作发现](../../../raw/current/scripts/componentactions.lua#L179-L183)、[物品使用](../../../raw/current/scripts/componentactions.lua#L1067-L1071)、[动作执行](../../../raw/current/scripts/actions.lua#L5866-L5882)、[玩家状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1688-L1690)、[成功后扣源](../../../raw/current/scripts/components/batteryuser.lua#L31-L48)
- `chargeleft` 的可取电量为 `chargeleft - (ceil(chargeleft) - 1)`，例如 `2.6` 能取 `0.6`，实际值恰好为整数时能取 1。[[reference/prefabs/nightstick|夜棍]]请求所欠燃料比例且允许部分充电；源把请求降到可供值。成功且实际电量大于倍率时，避雷针播电弧并减去倍率；恰好取尽或无倍率成功则直接放电。WX-78 走无倍率路径，实际模块电量已满会拒绝，成功时恢复生命、扣理智、加一格电并推电击事件。[倍率与扣费](../../../raw/current/scripts/prefabs/lightningrod.lua#L100-L132)、[夜棍接收](../../../raw/current/scripts/prefabs/nightstick.lua#L107-L122)、[夜棍部分充电配置](../../../raw/current/scripts/prefabs/nightstick.lua#L180-L189)、[WX-78 挂载](../../../raw/current/scripts/prefabs/wx78.lua#L783-L784)、[WX-78 接收](../../../raw/current/scripts/prefabs/wx78.lua#L458-L473)
- 保存记录 `charged` 与 `chargeleft`，加载符合正余量条件时走 `setcharged`，会立即重播并重排电弧，原电弧剩余等待时间未保存。锤拆完成按配方返 2 金块和 1 切石并出金属 [[reference/prefabs/collapse_big#注册与构造|小型倒塌特效]]，移除实体时统一注销观察与待执行任务。[存读](../../../raw/current/scripts/prefabs/lightningrod.lua#L81-L92)、[重排](../../../raw/current/scripts/prefabs/lightningrod.lua#L29-L38)、[锤拆](../../../raw/current/scripts/prefabs/lightningrod.lua#L16-L22)、[默认返料](../../../raw/current/scripts/components/lootdropper.lua#L13-L14)、[返料比例和取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[配方查询](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[实体清理](../../../raw/current/scripts/entityscript.lua#L1749-L1754)

## 验证记录

- 源码审阅于 2026-11-21，Steam build `26474873`。核验本体、预览、皮肤、天气改道与两层挡雷、月风暴例外、世界日变化、取电和存读拆除。
- 游戏未运行。未测引擎候选返回顺序、多人同时取电、动画资源及月风暴场景中的实际效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
