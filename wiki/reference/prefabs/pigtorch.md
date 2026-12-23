---
title: "猪火炬（pigtorch）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "猪人聚落照明设施：满燃料 60 秒、3 段火焰随燃料档位变亮变大；燃烧中每个周期先扣 `dt × rate × rate_modifiers` 再重算 rate，下雨且自身无 `rainimmunity` 时 rate 为 `1 + 2 × 降水强度`（最高 3 倍），有免疫则固定 1。燃料耗尽只熄灭不损毁；唯一产出是锤击工作量 4 点（普通工具 4 下）拆掉得 3 原木＋1 便便；守卫在有 `home` 且火炬燃料段号 ≤1 时会尝试补料，干料基值 60 点、湿料打折后不保证补满。"
aliases: ["pigtorch", "pigtorch_fuel", "猪火炬", "猪人火炬"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pigtorch.lua", "prefabs/pigtorch_flame.lua", "components/burnable.lua", "components/fueled.lua", "components/fuel.lua", "components/spawner.lua", "components/worldsettingstimer.lua", "components/workable.lua", "components/homeseeker.lua", "components/inventoryitem.lua", "components/inventory.lua", "worldsettingsutil.lua", "brains/pigguardbrain.lua", "actions.lua", "constants.lua", "tuning.lua", "map/static_layouts/pigguards.lua", "map/static_layouts/maxwell_pig_shrine.lua", "prefabs/world.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 猪火炬（pigtorch）

## 快速判断

- 职责与适用：世界布景设施 `pigtorch`（官方名「猪火炬」）——猪人聚落的照明柱：点燃期间提供火焰与光（火焰表现见 [[reference/prefabs/fire]]，本页不再重写），同时是猪人守卫的“家”（`spawner`）：守卫在拿得到 `home` 且火炬燃料段号 ≤1 时会造一份 `pigtorch_fuel` 去 `ADDFUEL`（优先级低于战斗、逃跑、回家与找食，不保证每次都会来）。附带的 `pigtorch_fuel` 是只给这套机制用的燃料物品。[注册](../../../raw/current/scripts/prefabs/pigtorch.lua#L185-L186)
- 优先使用：要抄"燃料—火焰—可拆"三件套的设施，看本页的接力流程与 `onhammered`（[[reference/prefabs/collapse_big]] 已用它作最小倒塌用法例）；只要火焰档位／光半径，看 fire 页。
- 重要副作用：满燃料 60（`night_time`＝60 秒）、3 段；燃烧中每周期（`fueled.period`＝1 秒）**先**按 `dt × rate × rate_modifiers` 扣、**再**跑 `updatefn` 重算 rate——`rate` 默认 1，下雨且自身无 `rainimmunity` 时为 `1 + 2 × 降水强度`（最多 3），带 `rainimmunity` 则固定 1。段变化同步火焰档位与光半径 3／4／5。燃料到 0 只 `Extinguish`，结构不消失。[数值](../../../raw/current/scripts/tuning.lua#L1717-L1718)、[段回调](../../../raw/current/scripts/prefabs/pigtorch.lua#L70-L80)、[周期与顺序](../../../raw/current/scripts/components/fueled.lua#L265-L273)、[扣减后再调 updatefn](../../../raw/current/scripts/components/fueled.lua#L325-L336)
- 修改边界：火焰档位表、光、firefx 归 fire 页；倒塌与材质声归 collapse 页；本页只管本 prefab 的燃料、破坏、spawner 与作祟链路。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pigtorch` | `fn`：Transform／AnimState／SoundEmitter／Network → `MakeObstaclePhysics(0.33)` → bank `pigtorch`／build `pig_torch`、anim `idle` 循环 → tag `structure`＋`wildfireprotected` → `SetPristine` → 端分界（客户端无组件）→ 主模拟装配 | 固定世界设施；无 `health`、无 `propagator`，因此不进"被打掉血"与"火传播"两条链。[工厂](../../../raw/current/scripts/prefabs/pigtorch.lua#L96-L162)、[标签](../../../raw/current/scripts/prefabs/pigtorch.lua#L110-L111) |
| `pigtorch_fuel` | `pigtorch_fuel()`：只有 Transform＋Network → `SetPristine` → 端分界 → `fuel`（`fuelvalue`＝60、`fueltype`＝`FUELTYPE.PIGTORCH`）＋`inventoryitem:SetOnDroppedFn(inst.Remove)` | 无动画、无 `inspectable`；删除挂在**真正落地**的 `OnDropped` 回调上（`ADDFUEL` 走 `RemoveItem`，不触发它）。[工厂](../../../raw/current/scripts/prefabs/pigtorch.lua#L164-L183)、[落地回调](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392)、[两路区别](../../../raw/current/scripts/components/inventory.lua#L721-L753) |
| `pigtorch_flame`（关联注册，另文件） | `campfire_fire` bank／build＋`firefx` 三档（半径 3／4／5），**没有 `heater`** | 由 `burnable:AddBurnFX` 生成并绑 `fire_marker`；表现归 [[reference/prefabs/fire]]。[火焰工厂](../../../raw/current/scripts/prefabs/pigtorch_flame.lua#L20-L48) |

主模拟装配顺序：`inspectable` → `burnable`（`canlight = false`、`AddBurnFX("pigtorch_flame", Vector3(-5,40,0), "fire_marker")`、监听 `onextinguish`）→ `fueled`（`accepting = true`、`maxfuel = PIGTORCH_FUEL_MAX`、`SetSections(3)`、`fueltype = FUELTYPE.PIGTORCH`、`SetSectionCallback(onfuelchange)`、`InitializeFuelLevel(max)`）→ `WatchWorldState("israining", onisraining)` 并立即调一次 → `lootdropper`（3 原木＋1 便便）→ `workable`（`SetWorkAction(HAMMER)`、`SetWorkLeft(4)`＝4 点工作量）→ `spawner`（先 `WorldSettings_Spawner_SpawnDelay` 再 `Configure("pigguard", PIGHOUSE_SPAWN_TIME)`）→ `hauntable`（`HAUNT_SMALL`）。[装配](../../../raw/current/scripts/prefabs/pigtorch.lua#L121-L159)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：fueled` | 燃料进度（0–60）＋3 段；段变化回调驱动点燃与火焰档位；补料入口 `TakeFuelItem` | `accepting = true` 才收燃料；`rate` 只在燃烧中生效 | [[reference/components/fueled]]；[配置](../../../raw/current/scripts/prefabs/pigtorch.lua#L128-L134) |
| `组件：burnable` | 火焰与光的表现层；`canlight = false`（不能被玩家点燃）、`AddBurnFX` 绑 `fire_marker` | 点燃由 fuel 段回调触发；`Ignite` → `fueled:StartConsuming()`，`Extinguish` → `StopConsuming` | [[reference/components/burnable]]；[接线](../../../raw/current/scripts/prefabs/pigtorch.lua#L123-L126)、[点火/熄火联动](../../../raw/current/scripts/components/burnable.lua#L352-L390) |
| `组件：workable` | `SetWorkAction(ACTIONS.HAMMER)`＋`SetWorkLeft(4)`，`SetOnFinishCallback(onhammered)`、`SetOnWorkCallback(onhit)` | 4 是**工作量点数**，不是次数：普通工具每次 1 点＝4 下，`tool:GetEffectiveness` 与 `workmultiplier` 更高的工具更少次；只接受锤，结束才掉战利品 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/pigtorch.lua#L141-L145)、[动作结算](../../../raw/current/scripts/actions.lua#L1704-L1736)、[扣工作量](../../../raw/current/scripts/components/workable.lua#L130-L166) |
| `组件：lootdropper` | `SetLoot{"log","log","log","poop"}`，仅 `onhammered` 里 `DropLoot()` 调用 | 燃料耗尽与作祟都不掉战利品 | [[reference/components/lootdropper]]；[战利品表](../../../raw/current/scripts/prefabs/pigtorch.lua#L21-L27) |
| `组件：spawner` | `Configure("pigguard", PIGHOUSE_SPAWN_TIME)`＋`SetOnlySpawnOffscreen(true)`＋`SetOnVacateFn(OnVacate)`；`WorldSettings_Spawner_SpawnDelay` 先登记计时器，紧接着的 `Configure` → `SpawnWithDelay(0)` 又把它重设为 0，所以**计时路径**的初始延迟是 0；`OnPreLoad` 补存档兼容 | 自动放出要三件事：计时完成（`externaltimerfinished`）、`PIGHOUSE_ENABLED` 为真（为假时计时器不排任务）、且火炬已休眠/离屏（`IsAsleep()`）；完成时已睡则当场放，否则等到下次休眠。这条开关/离屏门禁**只管计时路径**：作祟走 `ReleaseChild()`，不受它们约束。4 天只在现有子体死亡/被困/解绑/移除触发同一回调时用于重排 | [[reference/components/spawner]]；[配置](../../../raw/current/scripts/prefabs/pigtorch.lua#L148-L149)、[SpawnWithDelay 外部计时器分支](../../../raw/current/scripts/components/spawner.lua#L102-L113)、[计时器启动与完成回调](../../../raw/current/scripts/worldsettingsutil.lua#L158-L180)、[开关为假时不排任务](../../../raw/current/scripts/components/worldsettingstimer.lua#L77-L79)、[离屏补触发](../../../raw/current/scripts/components/spawner.lua#L14-L19)、[死亡/被困/解绑/移除触发](../../../raw/current/scripts/components/spawner.lua#L186-L210)、[重排](../../../raw/current/scripts/components/spawner.lua#L324-L331) |
| `组件：hauntable` | `OnHaunt`：先 `TakeFuelItem(SpawnPrefab("pigtorch_fuel"))`，再 `spawner:ReleaseChild()` 并返回 true | 只主模拟；作祟**直接**调 `ReleaseChild`，不读 `PIGHOUSE_ENABLED`、也不要求离屏——只有当前没有子体（`self.child == nil`）时才现造一只并把它放到火炬旁。燃料物品由作祟现造即消耗。[OnHaunt](../../../raw/current/scripts/prefabs/pigtorch.lua#L86-L90)、[ReleaseChild](../../../raw/current/scripts/components/spawner.lua#L230-L253) |
| `API／数据：ADDFUEL` | 补燃料动作：从 doer 背包 `RemoveItem` → `target.components.fueled:TakeFuelItem(fuel, doer)`；成功返回 true；失败时对原版不可堆叠的 `pigtorch_fuel` 调用 `GiveItem` 尝试归还 | 需要目标 `accepting` 且 `fueltype` 匹配（`PIGTORCH`）；成功时燃料源推 `fueltaken`、火炬目标推 `takefuel`（带 `fuelvalue`） | [动作实现](../../../raw/current/scripts/actions.lua#L2189-L2213)、[成功分支](../../../raw/current/scripts/components/fueled.lua#L197-L230)、[CanAcceptFuelItem](../../../raw/current/scripts/components/fueled.lua#L169-L175)、[fuel:Taken](../../../raw/current/scripts/components/fuel.lua#L31-L36) |
| `API／数据：消费者 pigguardbrain` | 守卫脑 `AddFuelAction`：`home ~= nil` 且 `home.components.fueled:GetCurrentSection() <= 1` 时找/现造 `pigtorch_fuel` 并发 `ACTIONS.ADDFUEL`；该节点排在恐慌、攻击、逃避、回家、找食之后 | `home` 来自 spawner 的 `homeseeker`；段号 ≤1 ＝ 燃料为 0（段 0）或 `0 < fuel < 20`（段 1），20 点已进段 2；现造的是干料 60 点（未折算基值）。`home.components.fueled` 没有 nil 检查：正常删除 home 会经 `homeseeker` 的 `onremove` 监听把 home 清掉并移除组件，所以只有“自定义或被保留下来的 home 缺少 `fueled`”时 `AddFuelAction` 才可能报错 | [AddFuelAction](../../../raw/current/scripts/brains/pigguardbrain.lua#L27-L41)、[节点优先级](../../../raw/current/scripts/brains/pigguardbrain.lua#L74-L96)、[段号定义](../../../raw/current/scripts/components/fueled.lua#L177-L179)、[home 登记](../../../raw/current/scripts/components/spawner.lua#L201-L208)、[home 移除时清空](../../../raw/current/scripts/components/homeseeker.lua#L1-L12)、[挂 home 与 onremove 监听](../../../raw/current/scripts/components/homeseeker.lua#L26-L37) |
| `关联 Prefab：pigguard`／`collapse_small` | spawner 的子体；`collapse_small` 用于拆毁与守卫出场两处 | [[reference/prefabs/pigman#注册与构造|猪人守卫]]、[[reference/prefabs/collapse_big]] | [子体](../../../raw/current/scripts/prefabs/pigtorch.lua#L149)、[出场烟尘](../../../raw/current/scripts/prefabs/pigtorch.lua#L82-L84) |
| `API／数据：世界布景` | 由静态布景放置（猪人守卫营地、麦斯威尔猪人神龛），并在 `world.lua` 的前置 prefab 表中登记 | 无配方、无掉落获取 | [营地布景](../../../raw/current/scripts/map/static_layouts/pigguards.lua#L96-L106)、[神龛布景](../../../raw/current/scripts/map/static_layouts/maxwell_pig_shrine.lua#L330-L340)、[world 表](../../../raw/current/scripts/prefabs/world.lua#L164) |
| `API／数据：tag "wildfireprotected"` | 构造即加，使夏季野火不把它选作起火点 | 不影响玩家用火把点燃（`canlight = false` 已挡住主动点燃） | [加 tag](../../../raw/current/scripts/prefabs/pigtorch.lua#L111)、[野火排除表](../../../raw/current/scripts/components/wildfires.lua#L27) |

### 燃料—火焰—守卫的接力

1. **点火**：构造时 `InitializeFuelLevel(60)` 把段号从 0 拉到 3，触发 `onfuelchange`；非 0 段就 `Ignite()`，`burnable:Ignite` 内部再 `fueled:StartConsuming()`——所以猪火炬从放下起就是持续燃烧状态。[初始化](../../../raw/current/scripts/prefabs/pigtorch.lua#L128-L134)、[点燃分支](../../../raw/current/scripts/prefabs/pigtorch.lua#L70-L79)
2. **消耗**：只有 `consuming` 为真时 `fueled:DoUpdate` 才扣 `dt × rate × rate_modifiers`，同一周期里**扣完才**跑 `updatefn`，所以 rate 的变化从下一周期才计入。`rate` 默认 1；下雨由 `SetUpdateFn(onupdatefueledraining)` 每周期重算为 `1 + PIGTORCH_RAIN_RATE(2) × precipitationrate`（`precipitationrate` 上限 1 → 最多 3），雨停复位 1 并清空 updatefn；`inst.components.rainimmunity ~= nil` 时固定 1（猪火炬本身没有该组件）。[消耗](../../../raw/current/scripts/components/fueled.lua#L325-L336)、[周期任务](../../../raw/current/scripts/components/fueled.lua#L265-L273)、[雨中倍率与免疫](../../../raw/current/scripts/prefabs/pigtorch.lua#L51-L68)
3. **档位**：段号变化时（第 3／2／1 段，各 20 点）先确保点燃，再 `SetFXLevel(段号, 段内百分比)`，火焰档位与光半径随之变化；段号 0 则 `Extinguish()`。[段回调](../../../raw/current/scripts/prefabs/pigtorch.lua#L70-L80)、[SetFXLevel](../../../raw/current/scripts/components/burnable.lua#L176-L183)
4. **补料**：玩家可自己 `ADDFUEL`，但 `FUELTYPE.PIGTORCH` 只有 `pigtorch_fuel` 携带，且它一落地就自删；常规补料来自守卫脑（段 0/1 时现造一份干料）。60 是干料的未折算基值：`TakeFuelItem` 里还要乘 `bonusmult`、`multfn`、`wetmult`（湿燃料 ×0.75）与 `fuelmaster` 加成后再夹到 0–60，所以湿料或减益下**不保证一次补满**。成功后燃料源推 `fueltaken`、火炬推 `takefuel`；失败时通过 `GiveItem` 尝试归还这件燃料，去向由库存规则决定。如果最终走落地分支，才触发 `OnDropped` 删除燃料。[TakeFuelItem](../../../raw/current/scripts/components/fueled.lua#L197-L230)、[WET_FUEL_PENALTY](../../../raw/current/scripts/tuning.lua#L1681)、[fuel:Taken](../../../raw/current/scripts/components/fuel.lua#L31-L36)、[失败还物](../../../raw/current/scripts/actions.lua#L2197-L2207)、[库存归还](../../../raw/current/scripts/components/inventory.lua#L1066-L1096)、[落地分支](../../../raw/current/scripts/components/inventory.lua#L1178-L1209)
5. **熄火与外部熄灭**：燃料 0 → `Extinguish`；任何其它来源把火弄灭（源码注释点名"creepy hands"）会推 `onextinguish`，本 prefab 借此把燃料清零，避免"火灭了但燃料还在"。[onextinguish](../../../raw/current/scripts/prefabs/pigtorch.lua#L45-L49)、[Extinguish 尾段](../../../raw/current/scripts/components/burnable.lua#L454-L489)

### 两条终结路径

- **锤毁（唯一产出路径）**：`workable` 的 4 点工作量被敲完（普通工具 4 下）→ `onhammered`：`DropLoot()`（3 原木＋1 便便）→ `SpawnPrefab("collapse_small")` 定位并 `SetMaterial("wood")` → `inst:Remove()`。锤击过程中 `onhit` 会让在场的守卫 `SuggestTarget(worker)` 并播 `hit` 动画。[onhammered](../../../raw/current/scripts/prefabs/pigtorch.lua#L29-L43)、[工作量结算](../../../raw/current/scripts/components/workable.lua#L130-L166)
- **燃料烧完（无产出）**：没有 `health`、没有 `propagator`、也没监听 `onburnt`；`burnable` 的 `burntime` 未设（`SetBurnTime` 从未调用），`ExtendBurning` 因此不排 `DoneBurning` 定时器。燃料用完只是熄灭，结构与人都在，等着被补料或拆掉。[默认值](../../../raw/current/scripts/components/burnable.lua#L39)、[定义](../../../raw/current/scripts/components/burnable.lua#L116-L118)、[定时器条件](../../../raw/current/scripts/components/burnable.lua#L399-L404)

## 常见陷阱与限制

- **误区：照抄成“可燃会烧毁的建筑”**。`burnable` + `fueled` 在这里表达的是“有燃料才有火”，而不是“会被火烧成灰”：没有 `propagator` 所以不传播火，`burntime` 未设所以 `ExtendBurning` 不排 `DoneBurning`，也就没有燃尽回调；`DoneBurning` 本身并不要求 `health`（它只推 `onburnt` 并调 `self.onburnt`），要可烧毁应设燃烧时长并在 `onburnt` 里接掉落／移除，`health` 只在还需要烧前被打掉或腐蚀时才涉及。[DoneBurning](../../../raw/current/scripts/components/burnable.lua#L291-L315)、[燃尽任务条件](../../../raw/current/scripts/components/burnable.lua#L399-L404)
- **边界：有光无热**。`pigtorch_flame` 只加 `firefx`（三档光半径 3／4／5），没有 `heater`；贴着它不会回暖，靠它过冬是误区。[火焰工厂](../../../raw/current/scripts/prefabs/pigtorch_flame.lua#L20-L48)、[档位表](../../../raw/current/scripts/prefabs/pigtorch_flame.lua#L13-L18)
- **边界：`onvacate` 的 `collapse_small` 不是损毁**。守卫从火炬出场时也会在原位置播一次小倒塌烟尘（没 `SetMaterial`，只有烟声），结构仍在；别把它当成拆除事件。[OnVacate](../../../raw/current/scripts/prefabs/pigtorch.lua#L82-L84)、[触发点](../../../raw/current/scripts/components/spawner.lua#L287-L289)
- **误区：`pigtorch_fuel` 能当普通燃料囤**。它没有动画、没有 `inspectable`，`inventoryitem:SetOnDroppedFn(inst.Remove)` 让它在**真正落地**时消失；`ADDFUEL` 的 `RemoveItem` 只是把它从栏位移出交给火炬，不触发落地回调，所以补料链里不会“先自己消失”。它只是 `ADDFUEL`／作祟链路里的临时凭证。[燃料物品](../../../raw/current/scripts/prefabs/pigtorch.lua#L179-L180)、[OnDropped](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392)、[RemoveItem 路径](../../../raw/current/scripts/components/inventory.lua#L721-L753)
- **边界：雨天是“更快烧”而不是“更快灭”**。倍率乘在消耗上（`1 + 2 × 降水强度`，最多 3 倍），且 rate 的重算在同一周期扣减之后、下一周期才生效。“满燃料约 20 秒烧完”的前提是：降水强度持续为 1、自身无 `rainimmunity`、无额外 `rate_modifiers`，其间没有补料（`bonusmult` 只乘在补入的燃料值上，满料起步时不影响估时）；晴天满料 60 秒，一段约 20 秒。[雨中倍率与免疫](../../../raw/current/scripts/prefabs/pigtorch.lua#L51-L68)、[扣减顺序](../../../raw/current/scripts/components/fueled.lua#L325-L336)
- **边界：`onextinguish` 与段回调互相触发**。`onextinguish` 把燃料清零会再触发一次段回调进入 `Extinguish`，但 `burnable:Extinguish` 有 `if self.burning` 前置，第二次是空操作，不会递归。[熄灭保护](../../../raw/current/scripts/components/burnable.lua#L465-L479)
- **端分界**：所有玩法组件只在 mastersim 添加，客户端只有动画；火焰实体由 `burnable` 在服务端生成（其 prefab 自带 `Network`），客户端只能看到表现，读不到 `components.fueled`。

## 验证记录

- 源码审阅：2026-11-18，`steam-buildid:26474873`。逐行读 `prefabs/pigtorch.lua`（186 行）与 `prefabs/pigtorch_flame.lua`（48 行）；定向核对 `components/burnable.lua:116-118/135-137/176-183/291-315/352-390/399-404/454-479`、`fueled.lua:169-175/177-179/197-230/265-273/305-336`、`fuel.lua:31-36`、`spawner.lua:14-19/102-113/186-210/230-253/324-331`、`worldsettingsutil.lua:158-180/193-209`、`worldsettingstimer.lua:7-30/62-100`、`brains/pigguardbrain.lua:27-41/74-96`、`actions.lua:1703-1735/2188-2212`、`workable.lua:130-166`、`inventoryitem.lua:378-392`、`inventory.lua:721-753`、`homeseeker.lua:1-12/26-37`、`constants.lua:1995-2006`、`tuning.lua:1671/1707-1708/6042-6043`、静态布景与 `world.lua:164`；`inspect_prefab_names` 核 `STRINGS.NAMES.PIGTORCH`＝「猪火炬」，`pigtorch_flame` 无 NAMES 条目。覆盖注册、燃料/火焰/破坏/守卫/作祟五条链；未覆盖实机燃烧时长与守卫刷新体感。
- 游戏运行：未运行；雨中燃烧速度、守卫补料频率未实测；spawner 计时路径的放出时机按源码判定≈首次离屏/休眠，作祟直放路径未实机。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/special-planting-remedies-index|特殊种植、药剂与角色制品（暂行索引）]]
