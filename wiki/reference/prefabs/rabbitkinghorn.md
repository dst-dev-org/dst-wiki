---
title: "挖洞兔号角、便携式巢穴与共享储藏"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "rabbitkinghorn 以 PLAY 动作在玩家旁生成临时的 rabbitkinghorn_chest，后者只是每个 shard（地表／洞穴）各一份的 12 格口袋维度容器 rabbitkinghorn_container 的代理界面；记录配方与耐久扣减的真实条件、范围 12 的农场照料副作用、150 秒到期与开启暂停、按 shard 隔离的共享容器与存读档接线。"
aliases: ["rabbitkinghorn", "rabbitkinghorn_chest", "rabbitkinghorn_container", "挖洞兔号角", "便携式巢穴", "兔王号角", "兔子王号角", "巢穴共享储藏"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbitkinghorn.lua", "prefabs/rabbitkinghorn_chest.lua", "prefabs/pocketdimensioncontainers.lua", "prefabs/pocketdimensioncontainer_defs.lua", "prefabs/weed_plants.lua", "containers.lua", "widgets/containerwidget.lua", "components/container_proxy.lua", "components/container.lua", "components/perishable.lua", "components/timer.lua", "components/instrument.lua", "components/finiteuses.lua", "components/farmplanttendable.lua", "actions.lua", "bufferedaction.lua", "worldentities.lua", "worldgen_main.lua", "gamelogic.lua", "prefabs/world.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 挖洞兔号角、便携式巢穴与共享储藏

## 快速判断

- 职责与适用：`rabbitkinghorn` 是可吹奏的消耗型道具，`rabbitkinghorn_chest` 是它吹出的临时巢穴，真正的库存是世界上的 [`rabbitkinghorn_container`](#巢穴的共享储藏)。[号角注册](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L143)、[巢穴注册](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L126)、[库存注册](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L72-L83)
- 优先使用：想让玩家随身取物参照「道具吹出一次性的容器代理」这条链；只想改存取容量看世界（shard）级容器本体，不要改巢穴。[世界容器](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L59-L67)
- 重要副作用：吹号由号角自己的 `instrument` 遍历半径 12 内、无 `FX`／`DECOR`／`INLIMBO` 的实体逐个回调 `onheard`（听众不需要挂 `instrument`、也不自行监听），其中带 `farmplanttendable` 的对象会被尝试照料一次；耐久扣减只看「本次有没有置上应扣标志」——有效地面路径上 `OnPlayed` 在搜索落点前就置真，所以**有效地面上吹一次必扣 1**；无效地面（船上、水面）先置 `false`，只有当 12 格内存在带 `farmplanttendable` 的听众（不论本次能否真的照料）才被 `OnHeard` 重新置真并扣 1。[照料](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L56-L61)、[扣减](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L70-L88)、[有效地面分支](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L34-L53)
- 修改边界：巢穴只是代理，内容物属于世界（shard）级容器 `rabbitkinghorn_container`；容器语义归 [[reference/components/container]]，代理的开合与共享归 [[reference/components/container-proxy]]，本页不重复。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rabbitkinghorn` | `fn()`：`MakeInventoryPhysics` → `horn`／`tool` 标签 → `MakeInventoryFloatable("small", 0.3, 1.3)` → `SetPristine` → 端分界 → 挂 `inspectable`、`instrument`（`SetRange(TUNING.RABBITKINGHORN_RANGE)`＝12、`SetOnHeardFn`、`SetOnPlayedFn`、`SetAssetOverrides`）、`tool:SetAction(ACTIONS.PLAY)`、`finiteuses`（`SetMaxUses`＝`SetUses`＝3、`SetOnFinished(inst.Remove)`、`SetConsumption(ACTIONS.PLAY, 1)`、`SetModifyUseConsumption(UseModifier)`）、`inventoryitem`、`MakeHauntableLaunch` | 挖洞兔号角／Burrowing Horn；耐久面板只有 3 次，但真正扣减由 `UseModifier` 逐次判定。[工厂](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L90-L140) |
| `rabbitkinghorn_chest` | `fn()`：动画 `spawn_pre`→`close_idle`、缩放 1.3、**pristine 段先挂 `container_proxy`**（客户端也要，用于展示）→ 非专用服播开箱音 → `SetPristine` → 端分界 → `scrapbook_anim`、`inspectable`、`container_proxy` 的 `SetOnOpenFn`／`SetOnCloseFn`、`hauntable`（`HAUNT_TINY`）、`timer`（`despawn`＝`TUNING.RABBITKINGHORN_DURATION`）、`OnLoadPostPass` 与 `not POPULATING` 时立即 `AttachPocketContainer` | 便携式巢穴／Portable Den；无 `inventoryitem`／`deployable`／`health`，不进物品栏，也不能被拆。[工厂](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L77-L124) |
| `rabbitkinghorn_container` | 定义表用 `rabbitkinghorn` 为世界键，循环送入 `MakeContainer` 注册。实体隐藏且不可睡眠，主模拟添加 Transform 供存档、配置 `container` 并向 `TheWorld` 登记。 | 隐藏主容器，注册名无独立简中 `STRINGS.NAMES` 键。「巢穴共享储藏」是用途描述。[定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L10-L13)、[工厂及返回](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L25-L83) |

### 名称核验

`STRINGS.NAMES.RABBITKINGHORN`＝挖洞兔号角（Burrowing Horn）、`STRINGS.NAMES.RABBITKINGHORN_CHEST`＝便携式巢穴（Portable Den）；注册名与名称键同名，均全大写。[号角](../../../raw/current/scripts/languages/chinese_s.po#L351225-L351227)、[巢穴](../../../raw/current/scripts/languages/chinese_s.po#L351230-L351232)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`instrument` | `ACTIONS.PLAY` 的实现体：先调 `onplayed(self.inst, musician)`，再对施术者位置半径 12 内、无 `FX`／`DECOR`／`INLIMBO` 的实体逐个调 `onheard(listener, musician, self.inst)` | 仅主模拟；`onplayed`／`onheard` 都是号角自己的 `instrument` 遍历范围后逐个回调，听众不需要挂 `instrument`、也不自行监听；号角这一侧只对带 `farmplanttendable` 的听众尝试照料 | [播放顺序](../../../raw/current/scripts/components/instrument.lua#L34-L51)、[接线](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L117-L121) |
| 组件：`farmplanttendable`（听众侧） | `OnHeard` 只要听众身上有该组件就调 `TendTo(musician)`，然后**无条件**把号角的「本次应扣耐久」标志置真——`TendTo` 的返回值没有被读取 | 能否真的照料取决于 `tendable`／`ontendtofn`（已照料过的植株、非可照料阶段、杂草等都会返回 nil），但这些情形照样置标志；它是「置标志」的判定点，不负责扣耐久 | [照料回调](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L56-L61)、[TendTo 返回值](../../../raw/current/scripts/components/farmplanttendable.lua#L21-L28)、[杂草同挂](../../../raw/current/scripts/prefabs/weed_plants.lua#L554-L555) |
| 组件：`finiteuses` | 3 次；`UseModifier` 返回 `uses`（＝1）才扣，否则返回 0 | 扣减发生在 `BufferedAction:Do()` 里动作函数**成功之后**，所以同一次吹号里先由 `OnPlayed`／`OnHeard` 置标志、再结算；有效地面必扣、无效地面视有无 `farmplanttendable` 听众而定 | [Hook](../../../raw/current/scripts/components/finiteuses.lua#L101-L114)、[调用点](../../../raw/current/scripts/bufferedaction.lua#L22-L32) |
| 组件：`tool`／`inventoryitem`／`hauntable` | 号角：`tool:SetAction(ACTIONS.PLAY)`、可漂浮、作祟弹飞；巢穴：作祟值 `HAUNT_TINY` | `ACTIONS.PLAY.fn` 只认 `invobject.components.instrument` | [PLAY](../../../raw/current/scripts/actions.lua#L2858-L2862) |
| 组件：`container_proxy`（巢穴） | 把世界容器设为 master，转发 `Open`／`Close`／`OnUpdate`；`onopenother` 时关闭自己这一侧 | 主模拟侧才有 `openlist`；客户端只保留 `container_opener` | [[reference/components/container-proxy]]；[代理实现](../../../raw/current/scripts/components/container_proxy.lua#L83-L175) |
| 组件：`container`（世界容器） | 12 格（3 列×4 行；由 `params.shadowchester.widget.slotpos` 的 `for y = 2.5, -0.5, -1` × `for x = 0, 2` 双循环逐项插入得出，`widgets/containerwidget.lua` 按 `ipairs(slotpos)` 建槽——`containers.lua` 这一段与 `pocketdimensioncontainer_defs.lua` 的该条目里都没有字面量 `12`）、`skipopensnd`／`skipclosesnd`／`skipautoclose`、多开时改用全局网络目标；格位过滤 `itemtestfn` 拒绝带 `irreplaceable` 的物品 | 该实体 `CLASSIFIED`、隐藏、不可睡眠，每个 shard 各一份 | [容器本体](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L34-L67)、[格位](../../../raw/current/scripts/containers.lua#L110-L130)、[建槽](../../../raw/current/scripts/widgets/containerwidget.lua#L134-L135) |
| 组件：`timer`（巢穴） | 只跑一个 `despawn` 计时：开箱 `PauseTimer`、关箱 `ResumeTimer`、到点播 `despawn` 后 `Remove` | `timerdone` 监听在工厂里绑定 | [计时器](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L113-L115)、[开关](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L33-L57) |
| API／数据：`TUNING.RABBITKINGHORN_RANGE`／`_USES`／`_DURATION` | 12 格、3 次、`day_time × 0.5`＝150 秒 | 三个值都在工厂构造时读一次（号角取距离与次数、巢穴取时长），改表只影响新生成的实例；`day_time`＝10 段×30 秒＝300 秒 | [常量](../../../raw/current/scripts/tuning.lua#L8541-L8543)、[基准](../../../raw/current/scripts/tuning.lua#L19-L29) |
| Prefab：`rabbitkinghorn_container` | 巢穴代理访问的世界主实体，库存和存档由主实体持有 | 用当前分片的 `rabbitkinghorn` 键读取 | [巢穴的共享储藏](#巢穴的共享储藏) |
| 关联 Prefab：`rabbitking_passive` | 三张 `RABBITKINGSHOP` 配方之一（号角＝胡萝卜 4＋采下的芦苇 1，即 `Ingredient("cutreeds", 1)`），拆解返还同材料 | 需要站在和善兔王旁（`PROTOTYPER_TREES.RABBITKINGSHOP`） | [[reference/prefabs/rabbitking]]；[配方](../../../raw/current/scripts/recipes.lua#L993)、[拆解](../../../raw/current/scripts/recipes.lua#L1628)、[CUTREEDS 译名](../../../raw/current/scripts/languages/chinese_s.po#L344710-L344712) |
| 资源：`anim/rabbitkinghorn.zip`、`anim/rabbitkinghorn_chest.zip`、容器 UI `anim/ui_portal_rabbitkinghorn_3x4.zip`、`sound/rifts4.fsb` | 号角与巢穴的 bank／build；容器界面沿用 `shadowchester` 的格位布局换 bank／build | 原版资源，不随页分发 | [号角资产](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L1-L4)、[巢穴资产](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L1-L4)、[UI 定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L10-L14) |

## 关键流程

```text
吹号（ACTIONS.PLAY，item=tool:PLAY）
  BufferedAction:Do → ACTIONS.PLAY.fn → instrument:Play(doer)
    onplayed = OnPlayed
      先把 inst.rabbitkinghorn_shouldfiniteuses_use 置真
      doer:IsOnValidGround() 为假 → 把它改置 false、inst.rabbitkinghorn_badspawnpoint = true，
                                    2 + rand(0.25) 秒后玩家播 ANNOUNCE_RABBITKINGHORN_BADSPAWNPOINT，不生成巢穴
      为真 → 从 r=4 到 1 逐圈 FindWalkableOffset(半径 = r + 物理半径 + 2 + rand(), 8 次)
             自定义检查 = NoEnts（落点 MAX_PHYSICS_RADIUS 内无实体重叠），allow_water=false、allow_boats=false
             命中则用该落点，全部未命中就用玩家坐标
             SpawnPrefab("rabbitkinghorn_chest") → SetPosition → RemoveFromScene → 1.3 秒后 ReturnToScene
    onheard = OnHeard（半径 12 内每个听众）
      听众身上有 farmplanttendable（不论 TendTo 是否真的照料成功）→ 把标志置真（无效地面路径上会把它从 false 抬回 true）
  → OnUsedAsItem → UseModifier：标志存在则清标志并返回 1（扣 1），否则返回 0（不扣）
  → 3 次用尽：finiteuses.SetOnFinished(inst.Remove) 直接删除号角物品
巢穴生命周期
  timer:StartTimer("despawn", 150)（工厂里启动）
  Open → PauseTimer("despawn")；Close → ResumeTimer("despawn")
  timerdone(despawn) → 若巢穴已休眠：立即 Remove
                       否则 persists=false、SetCanBeOpened(false)、播 despawn、animover 后 Remove
  内容物不随巢穴消失：容器按 shard 常驻，下一次吹号再开同一个容器
```

- **落点检查只有三重**：`FindWalkableOffset` 内部要求「地表点 + 传送许可 + 自定义检查通过」；`NoHolesNoInvisibleTiles`（判洞口与世界边缘不可见地块）在本文件中只有定义、没有任何调用点，所以「巢穴不会落在洞口旁」没有源码支撑。[落点调用](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L36-L45)、[未引用的检查函数](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L22-L29)
- **耐久扣减与效果同批、但顺序在后**：`UseModifier` 由 `finiteuses:OnUsedAsItem` 在动作成功后调用，因此读到的是本次吹号刚由 `OnPlayed`（有效地面）或 `OnHeard`（无效地面且有 `farmplanttendable` 听众）置上的标志；一次吹号即使又生成巢穴又碰到多株作物，也只扣 1。[结算顺序](../../../raw/current/scripts/bufferedaction.lua#L22-L32)、[扣减规则](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L70-L88)
### 巢穴的共享储藏

- 建世界保存和主模拟读档构造实体前，各自调用 `AddWorldEntities`。若存档里该注册的记录为空，就在原点补一条。主实体构造时登记为 `TheWorld` 的 `rabbitkinghorn` 值，正常每分片各一份。运行时新吹出的巢穴在 `POPULATING` 为假时立即绑定，随世界实体载入的巢穴经 `OnLoadPostPass` 绑定。[补入存档](../../../raw/current/scripts/worldentities.lua#L1-L14)、[建世界](../../../raw/current/scripts/worldgen_main.lua#L494-L497)、[主模拟读档](../../../raw/current/scripts/gamelogic.lua#L517-L524)、[世界索引](../../../raw/current/scripts/prefabs/world.lua#L387-L392)、[巢穴绑定](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L73-L75) [绑定阶段](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L113-L121)
- 主实体按格保存有效且可持久化的物品并在载入后尝试放回。巢穴到期时移除访问入口，下次吹出的巢穴仍查本分片的主实体。12 格布局由 `shadow_container` 复制，继承拒收 `irreplaceable` 的规则，更换界面资源并清掉 `animloop`。库存物品以世界温度结算腐败，这个主容器的定义没有暗影储藏的 `spoiler` 标签。[库存存读](../../../raw/current/scripts/components/container.lua#L979-L1003)、[巢穴到期](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L59-L75)、[格子与过滤](../../../raw/current/scripts/containers.lua#L110-L131)、[两个容器定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L1-L15)、[腐败读取](../../../raw/current/scripts/components/perishable.lua#L157-L164)
- 客户端同步跟随主容器的打开人数，和 [[reference/prefabs/magician_chest#暗影共享储藏|暗影共享储藏]] 使用同一个工厂。两种储藏用不同的世界键。[同步回调](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L3-L22)、[初始化](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L57-L67)

## 典型接入

### 延长便携式巢穴的存续时间

- 前提与选择：`modmain.lua`＋`AddPrefabPostInit("rabbitkinghorn_chest", …)`；工厂里 `timer` 与 `despawn` 监听都已就位，PostInit 只需替换这一轮计时的时长，不必重写 `timerdone` 回调。
- 生效与撤销：PostInit 在工厂之后重设 `despawn`，所以 600 秒只对**本次新造出的巢穴**成立；巢穴一旦进了存档，再读档时 `timer:OnLoad` 会对同名计时先 `StopTimer` 再按存档里的剩余时间与 `paused` 状态 `StartTimer`，构造期设的 600 秒被覆盖——既存巢穴按存档继续，删掉这段也只影响之后新生成的实例。
- 原版依据：计时启动 [StartTimer](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L113-L115)、到期分支 [ontimerdone](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L59-L71)、读档覆盖 [Timer:OnLoad](../../../raw/current/scripts/components/timer.lua#L135-L141)。

```lua
-- modmain.lua：巢穴存续 10 分钟（默认 150 秒）
AddPrefabPostInit("rabbitkinghorn_chest", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local timer = inst.components.timer
    if timer ~= nil then
        timer:StopTimer("despawn")
        timer:StartTimer("despawn", 600)
    end
end)
```

- 调整与验证：时长单位是秒；`ontimerdone` 只按名字 `despawn` 匹配，改名会让原回调失效。本页只做源码核对，未在游戏内验证改成 600 秒后的实际表现。

## 常见陷阱与限制

- **误区：号角召唤兔子或兔王。** 它生成的是可开合的巢穴容器，事件链里没有任何生物生成；兔王族的生成入口见 [[reference/prefabs/rabbitking]]。
- **误区：耐久只在「真照顾到作物」时才扣。** 置标志与照料成败是两件事：有效地面路径上 `OnPlayed` 在搜索落点前就把标志置真，所以**有效地面上吹一次必扣 1**（哪怕周围没作物）；无效地面（船上、水面）先置 `false` 并延迟约 2 秒播报失败台词，但只要 12 格内有带 `farmplanttendable` 的听众（已照料过、非可照料阶段、杂草都算），`OnHeard` 就会把它重新置真——于是**不生成巢穴也扣 1**。[拒绝分支](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L34-L53)、[照料回调](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L56-L61)、[播报](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L63-L68)
- **边界：号角用完不会掉落残骸。** `finiteuses:SetOnFinished(inst.Remove)` 直接删除物品实例，没有 `ash` 或拆解产物。[耗尽](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L126-L131)
- **边界：共享按分片生效。** 同一分片的巢穴都解析到自己的世界主容器，去另一个分片打开巢穴时查的是该分片库存。[巢穴的共享储藏](#巢穴的共享储藏)
- **边界：共享不是「排队独占」，而是按 doer 关旧视图。** 同一玩家开第二处巢穴时，`ContainerProxy:Open` 先在共享 master 上推 `onopenother`（带的是**本次要打开的那个 doer**），每个 proxy 的回调只对同一个 doer 执行 `ContainerProxy:Close` → `master.components.container:Close(doer)`，把自己那份视图关掉；之后才 `master.components.container:Open(doer)` 给新代理开视图。`container.openlist` 按 doer 维护，所以两名玩家各开一处互不影响，看到的是同一份内容（`opencount > 1` 时容器网络目标改为全局）。`Container:Open` 自己那层「同 prefab／同 type 逐个 Close」属于普通容器机制，与代理切换是两层。这条只做了源码核对，未做联机实测。[代理开箱顺序](../../../raw/current/scripts/components/container_proxy.lua#L110-L117)、[按 doer 关旧视图](../../../raw/current/scripts/components/container_proxy.lua#L83-L89)、[代理关闭转发](../../../raw/current/scripts/components/container_proxy.lua#L142-L151)、[普通容器的同类关闭](../../../raw/current/scripts/components/container.lua#L617-L634)、[多开改全局目标](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L1-L16)
- **边界：共享库存拒收 `irreplaceable`。** 巢穴借用 `shadow_container` 的准入函数，腐败按主容器和环境条件计算。[巢穴的共享储藏](#巢穴的共享储藏)
- **边界：开启期间不消失，但「休眠」会立即消失。** 到期时若巢穴已休眠（`IsAsleep()`）直接 `Remove`，不走 `despawn` 动画；正在开箱的玩家会把计时器暂停，关箱才恢复。[到期分支](../../../raw/current/scripts/prefabs/rabbitkinghorn_chest.lua#L59-L71)
- **边界：两个临时标志都不是持久状态。** `rabbitkinghorn_shouldfiniteuses_use` 只在本次吹号里表示「该扣 1 点」：无效地面分支会把它显式写成 `false`（不是 `nil`），`UseModifier` 扣过之后才置 `nil`；`rabbitkinghorn_badspawnpoint` 只用于延迟播报，被 `UseModifier` 读一次即清空。[标志读取](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L70-L88)、[失败分支置 false](../../../raw/current/scripts/prefabs/rabbitkinghorn.lua#L51-L53)

## 验证记录

- 源码审阅：Steam build `26797476` 复核口袋储藏注册、世界注入、代理绑定、物品存档、布局和腐败。号角与巢穴旧结论沿用旧版核验，经比对旧版 Lua 来源和实用简中锚点一致。
- 未覆盖：容器 UI 控件的实际布局渲染、`SetAssetOverrides` 在客户端播放时的资源替换细节、`container` 组件自身的全部接口（见 [[reference/components/container]]）。
- 游戏运行：未运行；以上均为该快照的源码静态审阅，耐久扣减与到期时序未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

## 相关链接

[[reference/prefabs/rabbitking]]、[[reference/components/container]]、[[reference/components/container-proxy]]、[[reference/components/finiteuses]]、[[reference/components/instrument]]、[[reference/prefabs/event-weapons]]。
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
