---
title: "胡萝卜鼠秤（yotc_carrat_scale）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "胡萝卜鼠年活动设施：把胡萝卜鼠交给秤可查看四项赛跑属性（指针符号＋随机属性演示动画），鼠作为秤的库存物品（1 格）停在秤上、仅训练者本人（或其离线后任何人）能取回；上秤从鼠的剩余鲜度继续腐烂计时（满鲜度基准 5 天），产物会被自动弹到秤旁地面；套装不堆叠、烧毁留烧焦壳、锤击返幸运金块不返套装。"
aliases: ["yotc_carrat_scale", "yotc_carrat_scale_item", "yotc_carrat_scale_item_placer", "胡萝卜鼠秤", "胡萝卜鼠秤套装", "体重秤", "查属性"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotc_carrat_scale.lua", "prefabs/yotc_carrat_race_common.lua", "prefabs/carrat.lua", "prefabs/firepit.lua", "components/trader.lua", "components/shelf.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/fueled.lua", "components/lootdropper.lua", "components/perishable.lua", "standardcomponents.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 胡萝卜鼠秤（yotc_carrat_scale）

## 快速判断

- 职责与适用：`yotc_carrat_scale.lua` 共 3 个注册——结构 `yotc_carrat_scale`（`structure` 建筑设施）、部署套装与放置预览。用途是把胡萝卜鼠放上秤查看它的四项赛跑属性（速度／方向／反应／耐力，各 0–5 点），并作为「归属锁定」的临时存放点；不训练属性（训练归四个 `yotc_carrat_gym_*` 健身器，另一注册族）。[注册](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L389-L402)、[属性上限](../../../raw/current/scripts/tuning.lua#L5209-L5216)
- 优先使用：查上秤／取回／归属门禁看[上秤与取回](#上秤与取回)；查套装参数与拆除返还看[部署包与结构销毁（本族差异）](#部署包与结构销毁本族差异)，工厂通则入口在 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；查属性本身与赛跑机制见 [[reference/prefabs/carrat]] 与 [[reference/prefabs/carrat-race-track|胡萝卜鼠赛道]]。
- 重要副作用：鼠上秤后即开始腐烂计时（入任何背包都会 `StartPerishing`，**从当前剩余鲜度继续倒计**、上秤不回鲜），烂掉后产物落在秤旁地面；秤上的属性显示**只读**——夜间衰减会由鼠端回调 `updateratstats` 刷新指针，但不会主动归零。[入包起腐](../../../raw/current/scripts/standardcomponents.lua#L980-L1001)、[余量扣减](../../../raw/current/scripts/components/perishable.lua#L190-L210)、[夜间衰减回调](../../../raw/current/scripts/prefabs/carrat.lua#L578-L584)
- 修改边界：属性点数存读档、训练收益与夜间衰减都在鼠端（`carrat`／`yotc_racestats`）；秤侧只展示 `yotc_racestats` 当前值，缺组件时按全 0 显示。燃烧行为与赛道三结构同型（留烧焦壳），与 B31／B32 嘉年华族（烧尽即消失）相反。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotc_carrat_scale`（结构） | `fn()`：Transform／AnimState／MiniMap／Sound／Network → `MakeObstaclePhysics(0.25)` → bank/build 同名＋`AddOverrideBuild("carrat_build")`（空秤时借用鼠的构造件）→ `structure` → 雪覆盖 pristine → SetPristine → 主模拟：lootdropper／workable（HAMMER 3 下，`onhit` 先弹鼠）／shelf／trader／inventory（`maxslots=1`）／timer（**从未使用，遗留**）／监听 `itemget`／`itemlose`／`animover`／inspectable（`getstatus`）／雪覆盖＋月雹／hauntable／`MakeMediumBurnable(inst, nil, nil, true)`＋propagator＋三个自定义燃烧回调／`onbuilt`；`updateratstats`、`OnRemoveItem`、`OnSave`／`OnLoad`／`OnLoadPostPass` 挂实例 | 类别 `building`；burnable 第 4 参 `structure=true` → 烧尽走 `DefaultBurntStructureFn` 留烧焦壳，自定义 `OnBurnt` 再移除 `trader`；检视状态 `BURNT`／`CARRAT_GOOD`（任一属性 ≥5）／`CARRAT`。[工厂](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L308-L387)、[检视](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L251-L258) |
| `yotc_carrat_scale_item`（套装，物品） | `MakeDeployableKitItem("yotc_carrat_scale_item", "yotc_carrat_scale", "<名>_item", "<名>_item", "idle", {item 动画包}, {size="med", scale=0.77}, nil, {fuelvalue=TUNING.LARGE_FUEL}, carratrace_common.deployable_data)` | 工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；本族差异见[部署包与结构销毁（本族差异）](#部署包与结构销毁本族差异)。[套装](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L390-L401) |
| `yotc_carrat_scale_item_placer`（放置预览） | `MakePlacer("…_placer", "yotc_carrat_scale", "yotc_carrat_scale", "placer")`——预览动画是 **`placer`**（与部署态 `idle` 不同），无 postinit、无高亮环／地毯（共享模块的辅助环只接在赛道三结构上） | 仅客户端表现。[placer](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L402) |

名称经简中 `.po` 精确键核验：`YOTC_CARRAT_SCALE`＝胡萝卜鼠秤、`YOTC_CARRAT_SCALE_ITEM`＝胡萝卜鼠秤套装。[秤键](../../../raw/current/scripts/languages/chinese_s.po#L355790-L355797)

货源：套装走活动祭坛 `yotc_carratshrine` 供奉购买——`Recipe2("yotc_carrat_scale_item", {Ingredient("lucky_goldnugget", 1)}, TECH.CARRATOFFERING_THREE, {nounlock=true, actionstr="PERDOFFERING"})`；祭坛本体是另一注册。[配方](../../../raw/current/scripts/recipes.lua#L1174)

## 上秤与取回

### 接收与显示

- 接收门禁（`trader.SetAcceptTest`）：只收 `carrat`；有 `perishable` 时鲜度需 **> `TRAINING_TIME/PERISH_TIME + 0.1`**＝90/2400＋0.1＝**13.75%**（`TRAINING_TIME`＝3×`seg_time`=90，与健身房训练窗口同一常数；`PERISH_TIME`=2400），否则拒绝并让给予者说 `ANNOUNCE_WEAK_RAT`（弱鼠）。没有 `perishable` 时跳过鲜度门槛。`deleteitemonaccept = false` → 鼠进入秤自己的 `inventory`（1 格，作为秤的子实体隐藏）。（[接收测试](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L75-L84)、[accept 分支](../../../raw/current/scripts/components/trader.lua#L143-L148)、[鲜度常量](../../../raw/current/scripts/tuning.lua#L4398-L4409)、[seg_time](../../../raw/current/scripts/tuning.lua#L19-L20)）
- `onaccept` 只在交付者带 `player` 标签时记录其 `userid`。`itemget` 先于 `onaccept`，由 `OnGetItem` 对非燃烧状态下收到的 `carrat` 完成上架：登记 `inst.rat`、回写 `item.gymscale`（鼠端夜间衰减用它回调刷新显示）、禁用 trader（一秤一鼠）、监听鼠的 `onremove`、`shelf:PutItemOnShelf`、播 `on`／`on_extend`／`on_loop` 动画，并按 `yotc_racestats`（缺组件按全 0）把四根指针符号覆盖为 `direction_<n>`／`stamina_<n>`／`reaction_<n>`／`speed_<n>`（延迟 12 帧）；鼠有 `_color` 时，尾巴、耳朵和胡萝卜造型这三处外观换用彩色 build，否则回退 `carrat_build`。[交付顺序](../../../raw/current/scripts/components/trader.lua#L143-L153)、[库存事件](../../../raw/current/scripts/components/inventory.lua#L1141-L1155)、[OnGetItem](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L92-L133)、[指针覆盖](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L7-L19)
- 空闲演示动画：`on_loop` 中每次 `animover` 掷 `1..50`，命中前 `总点数` 时播对应属性的动作；属性按**速度 → 方向 → 反应 → 耐力**的累计区间判定（速度点数先抽）。[演示](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L260-L287)
- `itemget` 会将进入库存的非鼠物品弹回地面。燃烧中收到的鼠同样走 `ejectitem`，不上架。

### 取回与归属

- 取回走 `shelf`（`cantakeitem=true`，挂 `takeshelfitem` 标签）；测试函数 `OnShelfTakeTest` 四分支：**无 taker（系统丢弃）→ 允许**；非玩家 → 拒绝；taker 是登记的训练者 → 允许；训练者**已不在服务器**（`AllPlayers` 里找不到 userid）→ 允许，其余玩家会被告知 `RECOVER_RACER` 失败话术。[取回测试](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L203-L226)、[shelf 语义](../../../raw/current/scripts/components/shelf.lua#L42-L66)
- 失去路径共用 `OnLoseItem` 复位：清 `rat.gymscale`、重开 trader、指针覆盖为 `5,5,5,5`（视觉复位）、播 `off`／`off_pst`／`idle`、清除彩色覆盖。触发源：玩家取回（`shelf:TakeItem` → `OnLoseShelfItem`）、鼠被删除（`onremove` 监听 → `OnRemoveItem`）、锤击命中和点燃时也会弹出已上架的鼠。点燃先禁用 trader，弹鼠触发的货架清理会重新启用它。后续收鼠仍受上述燃烧检查。[复位](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L154-L186)、[锤击弹鼠](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L53-L60)、[点燃弹鼠](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L38-L44)
- **鼠在秤上会腐烂，且是从剩余鲜度继续倒计时**：2400 秒（`total_day_time×5`＝5 天）是 `SetPerishTime` 写入的**满鲜度基准时长**，入任何背包即 `StartPerishing`、按当前余量继续扣减，余量归零才结算——上秤不回满鲜度，普通环境下剩 20% 鲜度的鼠上秤约 480 秒就烂。腐烂结算（鼠端 livestock `onperish`）会删除鼠并按其掉落表（plantmeat 必掉 1、carrot_seeds 33%）把产物 `GiveItem` 给秤的 inventory——产物触发秤的 `itemget` 监听后被 `ejectitem` 丢到秤旁地面；秤经鼠的 `onremove` 监听复位。`OnGotShelfItem` 里挂的 `perished` 监听在此路径**不会触发**：`Perishable:Perish` 先跑 perishfn（鼠已删除），随后 `PushEvent("perished")` 有 `IsValid` 守卫被拦下。[基准时长与起停](../../../raw/current/scripts/standardcomponents.lua#L980-L1001)、[余量扣减](../../../raw/current/scripts/components/perishable.lua#L190-L210)、[SetPerishTime](../../../raw/current/scripts/components/perishable.lua#L247-L253)、[onperish](../../../raw/current/scripts/standardcomponents.lua#L937-L974)、[perished 守卫](../../../raw/current/scripts/components/perishable.lua#L336-L348)、[ejectitem](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L21-L29)

### 存读档与活动门

- `OnSave` 存 `rat_trainer_id` 与 `burnt`；`OnLoad` 恢复两者；鼠本体作为秤的库存物品（1 格）随实体持久化，不进这份存档字段。`OnLoadPostPass`：**活动（`SPECIAL_EVENTS.YOTC`）未开启时 `inventory:DropEverything()`**——把秤上的鼠丢到地面（非活动期鼠落地即晕，见鼠页），是唯一由活动门控触发的自动清空（发生在读档 postpass；鼠的腐烂是另一条与活动无关的自动移除——从剩余鲜度继续、满鲜度基准 5 天，见上节）。[存读档](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L228-L243)、[读档后清空](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L245-L249)

## 部署包与结构销毁（本族差异）

工厂通则唯一维护在 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本节只记本页与通则的差异；结构燃烧行为与赛道三结构同型，机制主章节在 [[reference/prefabs/carrat-race-track#部署包与放置预览本族差异|赛道页·部署包与放置预览（本族差异）]]。

| 环节 | 本页行为 | 证据 |
|---|---|---|
| 堆叠 | 套装**未传 `stack_size`** → 不堆叠 | [套装](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L390-L401)、[工厂分支](../../../raw/current/scripts/prefabutil.lua#L132-L135) |
| 燃料与漂浮 | `fuelvalue = TUNING.LARGE_FUEL`＝**180 点基础燃料值**（`seg_time×6`，`seg_time`=30）；投进受体**不保证折 180 秒**：实际入炉量 = 基础值 × 受体 `bonusmult` × 受体自定义倍率 × 湿燃料惩罚（湿时 ×0.75）× 投入者燃料精通加成，再被受体容量截断，燃烧时长由受体消耗率决定——仅当受体 `bonusmult=1`、无自定义倍率与精通加成、燃料干燥、剩余容量足以容纳整笔增量且实际耗速为 1 时，才按基础值换成相同秒数（普通火坑的 `bonusmult`=2 把请求增加量翻倍）；包本体烧 10 秒（工厂 `MakeSmallBurnable` 默认），烧尽 `DefaultBurntFn`——地面 1 ash、海面不掉；`floatable_data {size="med", scale=0.77}` → 漂浮 | [燃料常量](../../../raw/current/scripts/tuning.lua#L1684-L1687)、[seg_time](../../../raw/current/scripts/tuning.lua#L19-L20)、[入炉折算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[容量截断与消耗](../../../raw/current/scripts/components/fueled.lua#L305-L328)、[消耗率默认 1](../../../raw/current/scripts/components/fueled.lua#L85-L90)、[火坑倍率](../../../raw/current/scripts/prefabs/firepit.lua#L213-L222)、[漂浮分支](../../../raw/current/scripts/prefabutil.lua#L92-L94)、[燃烧分支](../../../raw/current/scripts/prefabutil.lua#L120-L123) |
| 部署门禁 | 与赛道件共用共享模块 `deployable_data`：CUSTOM＋`CanDeployAtPoint 且 IsAboveGroundAtPoint`，无间距／活动期限制 | [共享部署数据](../../../raw/current/scripts/prefabs/yotc_carrat_race_common.lua#L117-L124) |
| 锤击返还 | 结构 HAMMER 3 下；`DeconstructRecipe("yotc_carrat_scale", {lucky_goldnugget ×1})` → `ceil(1×0.5)`＝**1 幸运金块**（不是套装）；锤击特效 `collapse_small`（wood），锤前若在燃烧先熄灭 | [配方](../../../raw/current/scripts/recipes.lua#L1658)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L148)、[锤击](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L62-L73) |
| 结构烧毁 | `structure=true` → 留 `burnt` 壳（`workable` 重置 1 下、小地图关闭、`canlight=false`）；烧焦壳再锤：`ceil(1×0.25)`＝仍 1 个幸运金块＋40% 1 个 charcoal；自定义 `OnBurnt` 额外移除 trader（烧毁后不能再收鼠） | [helper](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[留壳](../../../raw/current/scripts/standardcomponents.lua#L52-L77)、[烧焦档](../../../raw/current/scripts/components/lootdropper.lua#L144-L148)、[木炭分支](../../../raw/current/scripts/components/lootdropper.lua#L252-L253) |
| 鼠的安全 | 两条销毁路径都不吞鼠：锤击**每一下**先弹鼠、点燃时先弹鼠——真正砸下最后一锤或烧尽时鼠已不在秤上 | [onhit](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L53-L60)、[OnIgnite](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L38-L44) |

## 常见陷阱与限制

- **误区：秤能训练属性**——秤只显示 `yotc_racestats` 当前值并做归属锁定；训练增益在 `yotc_carrat_gym_*` 健身器（独立注册族，未核验不在本页）。秤上唯一会发生的数值变化是鼠端夜间衰减（未训练当晚随机降点，鼠端回调 `updateratstats` 刷新指针）。[回调](../../../raw/current/scripts/prefabs/carrat.lua#L578-L584)
- **归属门禁是按 userid 的**——训练者在线时别人取不走（说 `RECOVER_RACER`）；训练者**掉线后**任何玩家都能取；系统路径（taker 为 nil，如腐烂弹射）无门禁。想让多人共用一秤取鼠，只能等训练者离线。[取回测试](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L203-L226)
- **鲜度门槛是「上秤资格」而非保护**——有 `perishable` 且鲜度 ≤13.75% 的鼠被拒收（`ANNOUNCE_WEAK_RAT`）；已上秤的鼠从剩余鲜度继续倒计时腐烂（满鲜度基准 5 天，上秤不回鲜），烂了产物落一地（plantmeat／carrot_seeds），鼠没了。要长期保存只能轮换上秤或用别的存放方式。[接收测试](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L75-L84)、[腐烂路径](../../../raw/current/scripts/standardcomponents.lua#L937-L974)、[余量扣减](../../../raw/current/scripts/components/perishable.lua#L190-L210)
- **`on_rot_fn`（perished 监听）对本路径是死代码**——鼠烂掉时 `onperish` 已把鼠删除，`Perishable:Perish` 的 `IsValid` 守卫拦下了 `perished` 推送；复位实际由 `onremove` 监听完成。仿写时别依赖 `perished`。[守卫](../../../raw/current/scripts/components/perishable.lua#L336-L348)、[复位链](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L179-L186)
- **结构烧毁行为与嘉年华部署包族相反**——本族 `MakeMediumBurnable` 第 4 参传 `structure=true`（留壳、0.25 档＋40% 木炭可达），B31／B32 嘉年华族未传（烧尽即消失）。两套结论不能混用。[对比](../../../raw/current/scripts/standardcomponents.lua#L178-L185)
- **边界：`timer` 组件是遗留**——构造时添加但全文件无任何 `AddTimer`／`DoTaskInTime` 之外的消费，不承载任何机制。[构造](../../../raw/current/scripts/prefabs/yotc_carrat_scale.lua#L359)

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。逐行读 `yotc_carrat_scale.lua` 全文（404 行）；按需读共享模块 `yotc_carrat_race_common.lua` 的部署数据段、`trader.lua` 的接收分支、`shelf.lua` 全文、`inventory.lua` 的 GiveItem／RemoveItem 事件与 `inventoryitem.lua` 的入包／移除钩子、`standardcomponents.lua` 的 livestock 助手与 `onperish`／`MakeMediumBurnable`／`DefaultBurntStructureFn`、`perishable.lua` 的 `Perish`、`lootdropper.lua` 的配方返还与烧焦分支、`prefabutil.lua` 工厂段（60–176）、`recipes.lua` 供奉配方与 DeconstructRecipe、`carrat.lua` 的夜间衰减回调与 `gymscale` 反查、`tuning.lua` 常量块、`.po` 名称键。外部复检修订（同日）：按复审意见回源重核 `fueled.lua` 的 `TakeFuelItem`／`DoDelta`／`DoUpdate`（入炉折算倍率链与容量截断）、`firepit.lua` 的燃料装配（`bonusmult`=2 反例）、`perishable.lua` 的 `SetPerishTime`／逐帧余量扣减（五天为满鲜度基准）。未覆盖：四个健身器注册（`yotc_carrat_gym_*`，本批未派发）、指针符号在各等级的实际外观、腐烂产物的落地位置偏差。
- 游戏运行：未运行；以上为该快照的源码静态审阅。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carrat|胡萝卜鼠]]、[[reference/prefabs/carrat-race-track|胡萝卜鼠赛道]]、[[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]、[[index/reference/prefabs/year-events-index|年度活动（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
