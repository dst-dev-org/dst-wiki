---
title: "胡萝卜鼠健身房（yotc_carrat_gym_direction／speed／reaction／stamina）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "鼠年（Year of the Carrat）四台训练设施各含结构／套装／放置预览共 12 注册，全部由 rat_gym.lua 的 GYMDEFS 循环生成；胡萝卜鼠神龛 4 幸运金块供品换套装。交付胡萝卜鼠上架即开始 90 秒训练回合，到点结算一回合：训练计数 +1 并调 trainfn，对应种族属性未到上限 5 才真 +1（每交付一次一回合，需取出再交才能连训），夜晚自动休息、受训者鲜度低于 10% 时每次 5 秒检查有 30% 概率打断训练演出 2–4 秒、训练计时不停；套装不堆叠、落水漂浮、燃料值 180（投火增量按受体倍率与容量结算）；锤 3 下返 2 幸运金块（烧焦壳 1＋40% 木炭）、拆解杖返 4；烧毁保留烧焦壳；trader 只在 YOTC 活动期构造时挂载，非活动期读档会倒出上架的鼠。"
aliases: ["yotc_carrat_gym_direction", "yotc_carrat_gym_direction_item", "yotc_carrat_gym_direction_item_placer", "yotc_carrat_gym_speed", "yotc_carrat_gym_speed_item", "yotc_carrat_gym_speed_item_placer", "yotc_carrat_gym_reaction", "yotc_carrat_gym_reaction_item", "yotc_carrat_gym_reaction_item_placer", "yotc_carrat_gym_stamina", "yotc_carrat_gym_stamina_item", "yotc_carrat_gym_stamina_item_placer", "方向健身房", "速度健身房", "反应健身房", "耐力健身房", "方向健身房套装", "速度健身房套装", "反应健身房套装", "耐力健身房套装", "胡萝卜鼠健身房", "鼠年健身房", "rat_gym"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rat_gym.lua", "prefabs/yotc_carrat_race_common.lua", "prefabs/carrat.lua", "prefabs/firepit.lua", "components/gym.lua", "components/yotc_racestats.lua", "components/shelf.lua", "components/trader.lua", "components/lootdropper.lua", "components/deployable.lua", "components/fueled.lua", "components/perishable.lua", "stategraphs/SGrat_gym.lua", "prefabutil.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 胡萝卜鼠健身房（yotc_carrat_gym_direction／speed／reaction／stamina）

## 快速判断

- 职责与适用：一个文件、`GYMDEFS` 表循环出 4 台健身房 × 3 形态＝12 个注册；结构是 `gym` 组件宿主＋单槽货架（`shelf`），训练效果经 `SetTrainFn` 注入到受训胡萝卜鼠（`carrat`）的 `yotc_racestats`。适用需求：查"健身房怎么用／怎么连训／训练加多少""鼠年设施套装与返还"。[循环注册](../../../raw/current/scripts/prefabs/rat_gym.lua#L358-L388)、[训练组件](../../../raw/current/scripts/components/gym.lua#L109-L117)
- 优先使用：查四台差异与形态看[注册与构造](#注册与构造)；查交付、门禁与连训看[交付与训练流程](#交付与训练流程)；查套装传参差异看[部署包（本页差异）](#部署包本页差异)，工厂通则统一见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；查种族属性怎么被消耗看 [[reference/prefabs/carrat]] 与 [[reference/components/gym]]。
- 重要副作用：训练中健身房被点燃或锤击都会把上架的鼠弹出；非活动期读档会把库存倒在地上；训练时非专服客户端在 20 格内触发训练曲事件。[弹出点](../../../raw/current/scripts/prefabs/rat_gym.lua#L27-L35)、[读档倒出](../../../raw/current/scripts/prefabs/rat_gym.lua#L219-L228)
- 修改边界：`yotc_racestats` 的比赛与奖励结算归胡萝卜鼠页与赛事组件，本页追到 `ModifyX(1)` 调用及其上限钳制（钳制决定"+1"是否成立）；未运行游戏验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotc_carrat_gym_direction`（方向健身房） | `MakeGym(name, build, 1)` → `fn()`：Transform／AnimState／MiniMapEntity／SoundEmitter／Network → `MakeObstaclePhysics(1)` → tags `structure` → bank＝name、build＝`yotc_..build`、叠 `carrat_build` → `_musicstate` 网络变量 → 雪覆盖 pristine → 主模拟：lootdropper／`SetStateGraph("SGrat_gym")`／workable(HAMMER 3 下)／shelf（可取、取物校验）／**活动期才挂 trader**／inventory(maxslots=1)／timer／gym＋按名分派 trainfn／监听 `itemlose`／inspectable(getstatus)／雪覆盖／hauntable／`MakeMediumBurnable(inst,nil,nil,true)`＋三段烧毁回调／存读档 | 四台同构；bank/build 对＝`carrat_gym_direction`＋`yotc_carrat_gym_direction_build`；trainfn 调 `trainee.dodirectiongym`。[fn](../../../raw/current/scripts/prefabs/rat_gym.lua#L257-L356)、[GYMDEFS](../../../raw/current/scripts/prefabs/rat_gym.lua#L374-L379) |
| `yotc_carrat_gym_speed`（速度健身房） | 同上，trainfn 调 `trainee.dospeedgym` | build 对＝`carrat_gym_speed`＋`yotc_carrat_gym_speed_build` |
| `yotc_carrat_gym_reaction`（反应健身房） | 同上，trainfn 调 `trainee.doreactiongym` | build 对＝`carrat_gym_reaction`＋`yotc_carrat_gym_reaction_build` |
| `yotc_carrat_gym_stamina`（耐力健身房） | 同上，trainfn 调 `trainee.dostaminagym`；构造段额外 `AnimState:Hide("mouseover")` | 隐藏的是动画命名层，不改变任何交互判定。[隐藏层](../../../raw/current/scripts/prefabs/rat_gym.lua#L275-L277) |
| `yotc_carrat_gym_<x>_item`（套装，物品） | `MakeDeployableKitItem("yotc_"..name.."_item", "yotc_"..name, bank/build 同取 "yotc_"..name.."_item", "idle", {该套装动画}, {size="med",scale=0.77}, nil, {fuelvalue=TUNING.LARGE_FUEL}, carratrace_common.deployable_data)`：**第 11 参 stack_size 未传** | 类别 `item`；见[部署包（本页差异）](#部署包本页差异)。[注册](../../../raw/current/scripts/prefabs/rat_gym.lua#L359-L370) |
| `yotc_carrat_gym_<x>_item_placer` | `MakePlacer(..., name, "yotc_..build", "placer")` | 仅放置预览。[注册](../../../raw/current/scripts/prefabs/rat_gym.lua#L371) |

文件名是 `rat_gym.lua`，但**不存在名为 `rat_gym` 的注册**——12 个注册全部是 `yotc_carrat_gym_*`（符号索引对 `rat_gym` no-match，注册名取自 [Prefab 首参](../../../raw/current/scripts/prefabs/rat_gym.lua#L358) 的 `"yotc_"..name` 拼接）。名称经简中 `.po` 精确键核验：`YOTC_CARRAT_GYM_DIRECTION`＝方向健身房、`…_SPEED`＝速度健身房、`…_REACTION`＝反应健身房、`…_STAMINA`＝耐力健身房，套装键加「套装」；`CARRAT`＝胡萝卜鼠。[健身房键](../../../raw/current/scripts/languages/chinese_s.po#L355720-L355757)、[鼠名](../../../raw/current/scripts/languages/chinese_s.po#L343370-L343372)

getstatus 返回 `BURNT`（带 burnt 标签）或 `RAT`（货架上有受训者）；SG 为四台共用的 `SGrat_gym`，事件全部由 `gym` 组件推的 `rest`／`starttraining`／`endtraining` 与锤击 `hit`、上架 `ratupdate` 驱动，状态里只有按 prefab 分支的音效，无玩法数值（[事件表](../../../raw/current/scripts/stategraphs/SGrat_gym.lua#L1-L43)、[place 分支](../../../raw/current/scripts/stategraphs/SGrat_gym.lua#L102-L111)）。

## 部署包（本页差异）

工厂通则（参数位、包侧组件、默认部署回调、锤击与拆解杖两条返还链）统一见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本页只记传参差异：

- **套装不堆叠**：与 B32 小游戏相同，第 11 参 `stack_size` 未传（[工厂堆叠分支](../../../raw/current/scripts/prefabutil.lua#L132-L135)），与 B31 摆件的堆叠 10 相反。
- `floatable_data={size="med",scale=0.77}` → 落水漂浮、不沉底；`{fuelvalue = TUNING.LARGE_FUEL}`＝**燃料值 180**（`seg_time×6`＝30×6，[SEG_TIME](../../../raw/current/scripts/tuning.lua#L19)；套装挂的是 `fuel` 组件，[fuel 装配](../../../raw/current/scripts/prefabutil.lua#L154-L157)），**不等于投火可烧的秒数**：投入时按受体 `fueled` 结算——实际增量＝180 × 受体 `bonusmult` × 受体自定义倍率 × 干湿倍率（湿时 0.75，干时 1） × 投入者 `fuelmaster` 加成，再被受体剩余容量钳到 `maxfuel`，之后按受体实际消耗速率扣（[入料计算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[容量与消耗](../../../raw/current/scripts/components/fueled.lua#L305-L328)）。普通火坑 `bonusmult=2`、常态消耗 1/秒、雨天 1+2×降水率烧得更快（[火坑倍率与收料](../../../raw/current/scripts/prefabs/firepit.lua#L213-L222)、[雨中速率](../../../raw/current/scripts/prefabs/firepit.lua#L41-L43)）→ 干的套装投普通火坑请求增加 360 燃料（剩余容量至少 360 且实际耗速为 1 时可多烧 360 秒），实际增加还受火坑剩余容量约束；「1 燃料值＝1 秒」仅在受体 `bonusmult=1`、无自定义倍率、干燃料、无投入者加成、容量足够且实际耗速为 1 时成立。包本体被点燃是另一条链：`MakeSmallBurnable` 未传时长，走 helper 默认 **10 秒**（[默认 `time or 10`](../../../raw/current/scripts/standardcomponents.lua#L166-L175)）。
- 部署门禁是本组唯一的 CUSTOM 档：`deployable_data` 复用 `yotc_carrat_race_common.deployable_data`＝`DEPLOYMODE.CUSTOM`＋`custom_candeploy_fn`，回调只做 `CanDeployAtPoint`＋`IsAboveGroundAtPoint` 两次地图判定，**没有** B32 那类「半径内禁摆同类」的实体计数（[deployable_data](../../../raw/current/scripts/prefabs/yotc_carrat_race_common.lua#L117-L124)、[CUSTOM 分支](../../../raw/current/scripts/components/deployable.lua#L122-L125)）；未设 deployspacing。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`gym` | 训练主控：`SetTrainee`／`SetTrainFn`／`StartTraining`，计时到点调 trainfn | 主模拟；原版四台在此组件的训练接线上使用不同的 trainfn | [[reference/components/gym]] |
| 组件：`shelf`／`inventory` | 单槽货架登记＋单格库存（`maxslots=1`）；上架后健身房用符号覆盖把鼠画在自己身上 | shelf 的存取依赖 inventory；`cantakeitem`＋取物校验见[交付与训练流程](#交付与训练流程) | [[reference/components/shelf]]；[上架](../../../raw/current/scripts/components/shelf.lua#L34-L40) |
| 组件：`trader` | 收鼠入口（接受测试＋onaccept）；整体包在活动期分支里 | 仅 `YOTC` 活动期构造时挂载 | [[reference/components/trader]]；[挂载](../../../raw/current/scripts/prefabs/rat_gym.lua#L311-L316) |
| SG：`SGrat_gym` | 四台共用 11 个状态（idle／burnt／idle2／place／active_pre/_loop/_pst／hit／sleep_pre/_pst/sleep），只播音效与动画 | 主模拟装配；客户端随动画复制 | [状态清单](../../../raw/current/scripts/stategraphs/SGrat_gym.lua#L48-L262) |
| API／数据：`_musicstate` | `net_tinybyte` 训练曲状态；非专服客户端监听 dirty，在 20 格内把 `playtrainingmusic` 推给本地玩家 | 仅非专服客户端监听 | [音乐状态](../../../raw/current/scripts/prefabs/rat_gym.lua#L283-L288) |
| 关联 Prefab：`carrat` | 受训者；训练效果经其 `yotc_racestats:ModifyX(1)` 落账（数值受上限 5 钳制）并置 `_trained_today` | 鼠侧训练函数也只在鼠活动期构造时注册 | [[reference/prefabs/carrat]]；[trainfn](../../../raw/current/scripts/prefabs/carrat.lua#L537-L559) |
| 关联 Prefab：`collapse_small` | 锤击表现（wood 材质） | 主模拟 | [生成点](../../../raw/current/scripts/prefabs/rat_gym.lua#L57-L60) |
| 共用模块：`yotc_carrat_race_common` | 只取 `deployable_data`（CUSTOM 部署门禁）；文件里的助手环 `AddDeployHelper` 本族未用 | 加载期 require | [deployable_data](../../../raw/current/scripts/prefabs/yotc_carrat_race_common.lua#L117-L124) |

## 交付与训练流程

### 谁能收鼠：trader 只在活动期挂上

`trader` 组件整体包在 `IsSpecialEventActive(SPECIAL_EVENTS.YOTC)` 分支里，**构造时**判定（[挂载](../../../raw/current/scripts/prefabs/rat_gym.lua#L311-L316)）：活动期构造的健身房才有 trader；活动结束后世界里已建好的健身房在新一局加载重建时不再挂 trader，从此不能交付新鼠（存读档见下节）。收鼠门禁（[ShouldAcceptItem](../../../raw/current/scripts/prefabs/rat_gym.lua#L65-L73)）：

1. 交付物 prefab 必须是 `carrat`；
2. 健身房单槽库存为空（`maxslots=1`，`NumItems() <= 0`）；
3. 有 `perishable` 的鼠须满足鲜度 > `TRAINING_TIME/PERISH_TIME + 0.1`＝90/2400＋0.1＝**13.75%**（[PERISH_TIME](../../../raw/current/scripts/tuning.lua#L4398-L4409)），否则交付者说 `ANNOUNCE_WEAK_RAT`（鼠太弱）。没有 `perishable` 时跳过鲜度门槛。

### 交付后发生什么

交付成功后，`trader` 因 `deleteitemonaccept=false` 先把鼠放进健身房库存，再调用 `OnGetItemFromPlayer`。交付者带 `player` 标签时记录其 `userid` 到 `rat_trainer_id`。收到的是鼠且健身房未燃烧时，`getcarrat` 先上架、设置受训者并启动训练，再按 `_color` 设置尾巴、耳朵和萝卜部件。[交付顺序](../../../raw/current/scripts/components/trader.lua#L143-L153)、[接收与上架](../../../raw/current/scripts/prefabs/rat_gym.lua#L75-L109)。训练回合（[[reference/components/gym|gym 组件]]）：

- 计时 `TUNING.CARRAT_GYM.TRAINING_TIME`＝3 段＝**90 秒**（[常量](../../../raw/current/scripts/tuning.lua#L5219-L5222)）；每 5 秒查鲜度，<10% 时**每次检查** 30% 概率推 `endtraining` 打断演出（SG 退回 idle／`active_pst`，训练动画停）——`CheckPerish` **不停训练计时器**，90 秒总长不延长；2–4 秒后若计时器仍在且受训者还在才再推 `starttraining` 恢复演出，若计时恰在延时内到点则直接走正常结算、不再恢复（[CheckPerish](../../../raw/current/scripts/components/gym.lua#L87-L100)、[SG 事件](../../../raw/current/scripts/stategraphs/SGrat_gym.lua#L19-L32)）。训练期间 trader 被禁用；`_musicstate` 的写值有门禁——受训者在场**且非夜晚**才写 NONE→TRAINING 触发 dirty，每 4 秒一次只是检查节奏、夜间跳过写值（被打断的 2–4 秒里该任务照跑，音乐状态不受打断影响）（[PushMontage](../../../raw/current/scripts/components/gym.lua#L45-L50)），非专服客户端在 20 格内把 dirty 转成对本地玩家的 `playtrainingmusic`（[音乐状态](../../../raw/current/scripts/prefabs/rat_gym.lua#L191-L199)）。
- **到点结算一次**：`trainee.training` 计数 +1 后调 trainfn → `yotc_racestats:ModifySpeed/Direction/Reaction/Stamina(1)` 并置 `_trained_today=true`（[trainfn 与加点](../../../raw/current/scripts/prefabs/carrat.lua#L537-L559)、[组件调用点](../../../raw/current/scripts/components/gym.lua#L102-L117)）。属性是否真 +1 由鼠侧钳制决定：`ModifyX` 内部 `math.clamp(现值+1, baseline 或 0, MAX_STAT_VALUE)`，本版上限 **5**（[夹紧](../../../raw/current/scripts/components/yotc_racestats.lua#L31-L69)、[常量](../../../raw/current/scripts/tuning.lua#L5209-L5216)）——**未到上限才 +1**；该项已在 5 的鼠完成回合仍计回合并记当日已训，数值不变。计时器不自动重开——**一次交付＝一回合＝至多 +1**，连训要由训主取出再交付（取出后 `itemlose` 回调重新启用 trader）。`TRAINS_PER_DAY=4` 只出现在夜间降点公式里（合资格的鼠在夜晚随机抽 1–3 点扣减预算，各项只扣到基线，已全在基线时可扣 0，[降点](../../../raw/current/scripts/prefabs/carrat.lua#L574-L589)、[基线扣减](../../../raw/current/scripts/components/yotc_racestats.lua#L146-L190)），不是"每天最多训 4 次"的门禁。
- **夜晚休息**：组件 `WatchWorldState("phase")` 夜推 `rest`、昼推 `endrest`，SG 进睡眠态；休息不取消计时器，到点照样结算（[相位](../../../raw/current/scripts/components/gym.lua#L119-L127)）；交付瞬间已是夜晚也直接进休息（[getcarrat 尾部](../../../raw/current/scripts/prefabs/rat_gym.lua#L94-L96)）。

### 取回与保护

货架可取（`cantakeitem=true`）但取物校验按人：非玩家取不走；玩家 userid 等于 `rat_trainer_id` 才能取，训主在线时别人取会说 `NOTMINE_YOTC` 失败文案，**训主不在线（掉线）后任何人可取**（[取物校验](../../../raw/current/scripts/prefabs/rat_gym.lua#L142-L165)）。鼠烂掉即被整体删除——不掉尸也不弹鼠：livestock 的 `onperish` 先 `inst:Remove()` 删本体、再把产物（plantmeat 与 33% 概率 carrot_seeds）`GiveItem` 进健身房库存（第二件溢出落地）（[onperish](../../../raw/current/scripts/standardcomponents.lua#L937-L974)、[掉落表](../../../raw/current/scripts/prefabs/carrat.lua#L52-L56)）；本体删除后由 gym 组件的 `onremove` 监听走 `RemoveTrainee`→`OnLoseItem` 收尾（重启 trader、清符号覆盖，[SetTrainee 监听](../../../raw/current/scripts/components/gym.lua#L32-L39)、[OnLoseItem](../../../raw/current/scripts/prefabs/rat_gym.lua#L112-L123)）。`rat_gym.lua#L125-L128` 的 `perished` 弹出回调因此**不可达**——`Perish()` 先跑 `perishfn`、之后要 `IsValid` 才推 `perished`，而本体已删（[Perish 序列](../../../raw/current/scripts/components/perishable.lua#L336-L348)），属死代码，仿写别依赖。锤击每次命中先弹出上架的鼠再结算拆毁（[onhit](../../../raw/current/scripts/prefabs/rat_gym.lua#L44-L50)）。

## 烧毁与锤击返还

结构工作量 HAMMER 3 下；锤击先灭火再 `DropLoot`——`AllRecipes[结构名]` 命中 `DeconstructRecipe("yotc_carrat_gym_<x>",{幸运金块×4})`，按 `ceil(4×HAMMER_LOOT_PERCENT 0.5)`＝**2 个幸运金块**返还（[onhammered](../../../raw/current/scripts/prefabs/rat_gym.lua#L52-L63)、[配方](../../../raw/current/scripts/recipes.lua#L1654-L1657)、[百分率](../../../raw/current/scripts/tuning.lua#L155-L156)）。`MakeMediumBurnable(inst, nil, nil, true)` **显式传了 `structure=true`**，helper 默认烧毁回调选 `DefaultBurntStructureFn`，随后又被 `SetOnBurntFn(OnBurnt)` 覆盖为自带回调、首句仍调 `DefaultBurntStructureFn`：烧尽保留烧焦壳（burnt 标签、burnt 动画、workable 剩 1 下、移除 burnable），**不掉 ash、不消失**（[选择器](../../../raw/current/scripts/standardcomponents.lua#L178-L184)、[DefaultBurntStructureFn 全段](../../../raw/current/scripts/standardcomponents.lua#L52-L130)）——与 B31/B32 的 DefaultBurntFn 系（烧尽即消失）相反，因此烧焦壳锤击按 `ceil(4×BURNT_HAMMER_LOOT_PERCENT 0.25)`＝1 金块＋40% 概率 1 木炭，0.25 档在本页**可达**。

- 点燃时先禁用 trader，再弹出已上架的鼠。弹鼠走货架取回与移除受训者回调，这条清理会重新启用仍在的 trader。若燃烧中又收到鼠，`OnGetItemFromPlayer` 会将它弹出，跳过上架和训练。烧尽移除 trader，扑灭则启用仍在的 trader。[点燃与扑灭](../../../raw/current/scripts/prefabs/rat_gym.lua#L20-L42)、[取回回调](../../../raw/current/scripts/components/shelf.lua#L42-L64)、[收鼠与清理](../../../raw/current/scripts/prefabs/rat_gym.lua#L99-L139)
- 存读档：`rat_trainer_id` 与 `burnt` 存档；读档 `data.burnt` 时调 `burnable.onburnt` 复原烧焦壳（[OnSave/OnLoad](../../../raw/current/scripts/prefabs/rat_gym.lua#L201-L217)）。`OnLoadPostPass`：**非 YOTC 活动期读档会把库存全部倒地**（上架的鼠落地），随后若库存里仍有鼠则重新上架但**不启动训练**（训练剩余时间由 gym 组件自己的存档恢复）（[OnLoadPostPass](../../../raw/current/scripts/prefabs/rat_gym.lua#L219-L228)）。

## 常见陷阱与限制

- **检索口径：`rat_gym` 不是注册名**——符号索引 `prefab rat_gym` no-match 不代表注册缺失，实际 12 个注册是 `yotc_carrat_gym_*`；按文件名猜注册会空手而归。
- **边界：活动期门禁有三处，别混为一谈**——①trader 挂载在**构造时**判活动（活动后建的健身房没有 trader）；②非活动期**读档**倒空库存且重建的健身房无 trader；③胡萝卜鼠的四个训练函数也只在**鼠构造时**活动期才注册（非活动期生成的鼠 `dodirectiongym` 等是 nil，[注册点](../../../raw/current/scripts/prefabs/carrat.lua#L727-L735)）——不过②③在原版不会同时踩：无 trader 就送不进鼠，`Train` 不会被调。
- **误区：`TRAINS_PER_DAY=4` 是每日训练上限**——该常量只进夜间降点公式（抽取 1–3 点扣减预算，实际扣减受各项基线限制），游戏里没有任何"每天最多 4 次"的判定；限制连训的是"一次交付一回合"的机制本身。
- **边界：`rat_gym.lua` 有一段未接线的死代码**——L230-240 的局部 `onburnt` 引用 `yotc_racestart` 组件与 `inst._rug`（健身房都没有这两样），且全文无引用，疑似复制自赛事起点横幅一族的残留；不要把它当成健身房的烧毁行为（真正接线的是 L20 的 `OnBurnt`，经 L347 `SetOnBurntFn` 挂上）。
- **边界：每台健身房的部署门禁只查地图**——没有 B32 那种 4.25 半径禁摆同类设施的计数，四台健身房可以贴着摆；「鼠年设施周围不能建别的」不成立。
- **边界：套装燃料值 180（LARGE_FUEL＝`seg_time×6`）既不是"投火可烧 180 秒"，也不是自身燃烧时长（自燃 10 秒）**——它是套装 `fuel` 组件的 `fuelvalue`：投火实际增量＝180×受体 `bonusmult`×自定义倍率×干湿倍率（湿时 0.75，干时 1）×投入者加成，再受受体剩余容量钳制（普通火坑 `bonusmult=2`，干的套装请求 +360，常态消耗 1/秒）；「1 燃料值＝1 秒」仅在受体 `bonusmult=1`、无其他倍率、容量足够且实际耗速为 1 时成立。工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，入料结算链的证据见[部署包（本页差异）](#部署包本页差异)。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。逐行读 `rat_gym.lua`（389 行）全文；训练链读 `gym`／`shelf`／`trader` 组件与 `yotc_carrat_race_common.deployable_data`；加点与降点追到 `carrat.lua` 的 trainfn／夜间降点／YOTC 构造分支；SG 只读事件表与分支音效（无玩法数值）；部署读 `prefabutil.lua` 第 76–176 行与 `deployable.lua` 模式分支；烧毁读 `MakeMediumBurnable` 选择器与 `DefaultBurntStructureFn`；返还读 `lootdropper` 的 GetRecipeLoot／GenerateLoot 与配方行；名称 8 条 `.po` 精确键＋CARRAT 键；常量 CARRAT_GYM、CARRAT、LARGE_FUEL、两个 HAMMER 百分率、CARRAT_MUSIC_STATES。未覆盖：`yotc_racestats` 的比赛结算与 baseline 语义（归胡萝卜鼠/赛事侧）、训练曲在 dynamicmusic 的播放细节、动画实际观感与鼠上架后的表现细节。
- 源码复核（2026-11-19）：训练结算补 `yotc_racestats` 上限钳制（R10）、低鲜度改为"打断演出、计时不停"并补音乐非夜晚门禁（R11）、燃料值 180 与投火可烧秒数解耦并写明入料公式（R12）；对应重读 `yotc_racestats.lua`、`gym.lua`（45–117）、`fueled.lua`（197–328）、`firepit.lua`（41–43、213–222）、`prefabutil.lua`（120–157）、`standardcomponents.lua`（164–173）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carrat|胡萝卜鼠]]、[[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/year-events-index|新年活动设施索引]]。
