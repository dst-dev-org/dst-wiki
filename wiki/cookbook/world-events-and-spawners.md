---
title: 世界事件、周期刷怪与分片调度
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 在主分片地表用一个世界计时器调度多个蛙巢，非冬季白天每轮最多放出一只青蛙，按巢和分片限制在外数量，读档恢复归属与剩余时间。
aliases: [世界事件调度, 周期刷怪, 分片刷怪上限, 读档重复刷怪, 世界状态监听, world-events-and-spawners]
tags: [cookbook, modding, component, event, lifecycle, creature, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - modindex.lua
  - networking.lua
  - main.lua
  - class.lua
  - prefabs.lua
  - mainfunctions.lua
  - gamelogic.lua
  - entityscript.lua
  - scheduler.lua
  - prefabs/world.lua
  - prefabs/forest.lua
  - prefabs/cave.lua
  - components/clock.lua
  - components/seasons.lua
  - components/worldstate.lua
  - components/worldsettingstimer.lua
  - components/childspawner.lua
  - components/homeseeker.lua
  - components/health.lua
  - prefabs/treasurechest.lua
  - prefabs/frog.lua
  - brains/frogbrain.lua
  - stategraphs/SGfrog.lua
  - actions.lua
  - consolecommands.lua
  - util.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 世界事件、周期刷怪与分片调度

## 适用条件

想让多个刷怪点共用一次放行机会，玩家增加时不加速，换天、重连或读档也不额外刷一波。以青蛙（`frog`）为例，世界管**什么时候放、这一轮最多放几只**，巢穴管**哪些是我的、还能放几只**。[译名](../../raw/current/scripts/languages/chinese_s.po#L345755-L345757) [普通青蛙注册](../../raw/current/scripts/prefabs/frog.lua#L258)

| 本例规则 | 检查位置 |
|---|---|
| 主分片的地表每 30 游戏秒到期一次，非冬季白天才发事件 | 世界组件到期时读取当前时段与季节，黄昏、夜晚、冬季的机会直接跳过，天亮不重置倒计时 |
| 一个巢最多两只，所有巢合计最多三只在外 | 每轮把休眠巢的在外数也计入，只从清醒且有余量的巢中随机选一个，尝试放一只 |
| 只统计本分片现有示例巢仍在管理的普通子代 | 野生、已脱离归属和其他来源的青蛙不占名额。移除一个巢不会自动删除它已放出的青蛙 |

这些数值是示例策略。只需单个巢自行补员时，可直接用 [[reference/components/childspawner#计时保存与清理|巢穴自己的计时]]。本例有跨巢总额，不能让每个巢同时自行出巢。

## 最小 demo

### 在主分片地表挂载一次

沿用 [[cookbook/mod-starter#最小-demo|模组起步文件]]，在原有 `modinfo.lua` 中设 `client_only_mod = false`、`all_clients_require_mod = true`，各分片与客户端使用同版。发布前统一替换 `my_mod_`，包括文件、注册名、组件键、计时名、事件和私有字段。已有 `PrefabFiles` 时把新文件名并入原表。[标志](../../raw/current/scripts/modindex.lua#L684-L685) [远端加载](../../raw/current/scripts/networking.lua#L347-L355) [入口](../../raw/current/scripts/mods.lua#L526-L545) [加载预制体](../../raw/current/scripts/mods.lua#L654-L679)

`modmain.lua` 顶层只登记回调和文件、填写名称。游戏全局通过 `GLOBAL` 读取，等回调收到世界才判断分片。[入口环境](../../raw/current/scripts/mods.lua#L288-L298) [显示名](../../raw/current/scripts/entityscript.lua#L840-L844) [登记](../../raw/current/scripts/modutil.lua#L592-L599) [回调派发](../../raw/current/scripts/mainfunctions.lua#L387-L406)

```lua
PrefabFiles = { "my_mod_frognest" }
GLOBAL.STRINGS.NAMES.MY_MOD_FROGNEST = "蛙巢"

AddPrefabPostInit("world", function(inst)
    if inst.ismastersim and inst.ismastershard and inst:HasTag("forest")
        and inst.components.my_mod_frogwaves == nil then
        inst:AddComponent("my_mod_frogwaves")
    end
end)
```

地表和洞穴分别传入 `forest`、`cave` 标签，工厂把预制体名设为 `world`。各分片服务端都可以是主模拟，只有主模拟且分片非次级时 `ismastershard` 才为真。判断主分片和判断地形是两件事。原版主模拟已有 `worldsettingstimer`，直接复用。[地表](../../raw/current/scripts/prefabs/forest.lua#L748) [洞穴](../../raw/current/scripts/prefabs/cave.lua#L584) [标志与标签](../../raw/current/scripts/prefabs/world.lua#L426-L441) [命名与两端分流](../../raw/current/scripts/prefabs/world.lua#L555-L581)

### 一个世界组件负责放行

新建 `scripts/components/my_mod_frogwaves.lua`。组件模块与下面的预制体文件直接使用游戏全局。组件类收到世界实例，`WatchWorldState` 的回调首参是该组件。监听只在昼夜标志变化时打印调试信息，登记时不会补发初值。每次到期都直接读 `world.state.isday` 与 `world.state.iswinter` 决定是否放行。[模块路径](../../raw/current/scripts/main.lua#L129-L153) [组件方法注入](../../raw/current/scripts/entityscript.lua#L42-L59) [构造](../../raw/current/scripts/entityscript.lua#L648-L656) [类实例化](../../raw/current/scripts/class.lua#L181-L194) [世界状态表](../../raw/current/scripts/prefabs/world.lua#L531-L533) [监听登记](../../raw/current/scripts/components/worldstate.lua#L281-L295) [变更派发](../../raw/current/scripts/components/worldstate.lua#L24-L35)

```lua
local TIMER = "my_mod_frog_tick"
local PERIOD = 30
local LIMIT = 3

local function OnDay(self, isday)
    print("my_mod_frog_day", self.inst.GUID, isday)
end

local function OnTimer(world)
    local self = world.components.my_mod_frogwaves
    if self == nil or not self.active then
        return
    end
    self:Arm()
    if not world.state.isday or world.state.iswinter then
        return
    end

    local report = { outside = 0, ready = {} }
    world:PushEvent("my_mod_frog_census", report)
    if not self.active or report.outside >= LIMIT or #report.ready == 0 then
        return
    end

    local nest = report.ready[math.random(#report.ready)]
    local spawner = nest:IsValid() and nest.components.childspawner
    if spawner and not nest:IsAsleep() then
        if not spawner:IsFull() then
            spawner:AddChildrenInside(1)
        end
        local child = spawner:SpawnChild(nil, nil, 2)
        if child then
            print("my_mod_frog_tick", nest.GUID, child.GUID, report.outside + 1)
        end
    end
end

local Waves = Class(function(self, inst)
    self.inst = inst
    local timers = inst.components.worldsettingstimer
    if not timers:TimerExists(TIMER) then
        timers:AddTimer(TIMER, PERIOD, true, OnTimer)
        inst._my_mod_frog_timer = OnTimer
    elseif inst._my_mod_frog_timer ~= OnTimer then
        print("my_mod_frog_tick name conflict")
        return
    end

    self.active = true
    self:WatchWorldState("isday", OnDay)
    self:Arm()
end)

function Waves:Arm()
    local timers = self.inst.components.worldsettingstimer
    if self.active and not timers:ActiveTimerExists(TIMER) then
        timers:StartTimer(TIMER, PERIOD)
    end
end

function Waves:OnRemoveFromEntity()
    if self.active then
        self.active = false
        self:StopWatchingWorldState("isday", OnDay)
        self.inst.components.worldsettingstimer:StopTimer(TIMER)
    end
end

return Waves
```

**计时名和倒计时分开看。** `TimerExists` 查定义，`ActiveTimerExists` 查是否还有 `timeleft`。到期先停表，再以宿主为唯一实参调用注册的回调。这里每次先续下一轮，不另外监听 `timerdone`。无候选、满员和找不到落点都只损失本轮机会。[登记与重名](../../raw/current/scripts/components/worldsettingstimer.lua#L7-L26) [到期与启动](../../raw/current/scripts/components/worldsettingstimer.lua#L45-L79) [游戏时间](../../raw/current/scripts/mainfunctions.lua#L590-L593) [一次任务](../../raw/current/scripts/entityscript.lua#L1555-L1562) [按帧调度](../../raw/current/scripts/scheduler.lua#L276-L300)

**事件只用来收集。** 世界把同一张临时表传给各巢的事件回调，普通监听函数在 `PushEvent` 返回前依次执行。所有巢报完数再抽一个，不靠监听先后决定名额。一次到期只遍历这些监听者，不按玩家另建任务，也不扫描地图上的全部实体。[复制列表及传参](../../raw/current/scripts/entityscript.lua#L1312-L1328) [事件入口](../../raw/current/scripts/entityscript.lua#L1343-L1345)

### 每个巢只管本巢子代

新建 `scripts/prefabs/my_mod_frognest.lua`。借用箱子的外观标记巢穴位置，不提供容器、碰撞和建造配方。替换外观时一起替换动画包、bank、build 和动画名。两端创建网络实体，只有符合条件的主模拟添加刷怪组件并监听本地世界。[预制体加载](../../raw/current/scripts/mainfunctions.lua#L171-L200) [预制体参数](../../raw/current/scripts/prefabs.lua#L6-L12) [资源声明](../../raw/current/scripts/prefabs.lua#L25-L29) [箱子工厂](../../raw/current/scripts/prefabs/treasurechest.lua#L101-L145) [外观参数](../../raw/current/scripts/prefabs/treasurechest.lua#L766)

```lua
local assets = { Asset("ANIM", "anim/treasure_chest.zip") }

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    inst.AnimState:SetBank("chest")
    inst.AnimState:SetBuild("treasure_chest")
    inst.AnimState:PlayAnimation("closed")
    inst.entity:SetPristine()

    local world = TheWorld
    if not (world.ismastersim and world.ismastershard and world:HasTag("forest")) then
        return inst
    end

    inst:AddComponent("childspawner")
    local spawner = inst.components.childspawner
    spawner.childname = "frog"
    spawner:StopRegen()
    spawner:SetMaxChildren(2)

    inst:ListenForEvent("my_mod_frog_census", function(source, report)
        if inst:IsValid() and inst.components.childspawner == spawner then
            local count = spawner:CountChildrenOutside()
            report.outside = report.outside + count
            if count < spawner.maxchildren and not inst:IsAsleep() then
                table.insert(report.ready, inst)
            end
        end
    end, world)
    return inst
end

return Prefab("my_mod_frognest", fn, assets, { "frog" })
```

- **库存。** 普通子代总数是巢内库存加在外数。构造时关自动再生，保留默认的停止自动出巢状态。`SetMaxChildren(2)` 会按已有在外数重算库存，只在初始化设置。以后只给选中的未满巢补一个，放出失败时库存仍在。不要每轮重设上限或另调 `StartSpawning`。[默认值](../../raw/current/scripts/components/childspawner.lua#L52-L80) [停止再生](../../raw/current/scripts/components/childspawner.lua#L148-L151) [总数](../../raw/current/scripts/components/childspawner.lua#L169-L175) [更新条件](../../raw/current/scripts/components/childspawner.lua#L230-L245) [计数与容量](../../raw/current/scripts/components/childspawner.lua#L305-L321) [补员](../../raw/current/scripts/components/childspawner.lua#L795-L809)
- **落点。** `SpawnChild(nil, nil, 2)` 不指定攻击目标，使用默认子代，传入半径 2。仍须通过库存、休眠等检查并找到落点。成功后才扣一个库存、设置家并登记在外。世界是事件源，巢是监听者，闭包用 `inst` 取本巢。[监听双方](../../raw/current/scripts/entityscript.lua#L1214-L1229) [休眠](../../raw/current/scripts/entityscript.lua#L1498-L1500) [放行条件](../../raw/current/scripts/components/childspawner.lua#L717-L727) [找点与生成](../../raw/current/scripts/components/childspawner.lua#L532-L575) [扣减与接管](../../raw/current/scripts/components/childspawner.lua#L615-L633) [家的归属](../../raw/current/scripts/components/childspawner.lua#L457-L475)

## 按需求扩展

- **让洞穴独立调度。** 同时调整世界和巢的筛选，保留 `ismastersim`，允许次分片，在洞穴到期时读 `world.state.iscaveday`，登记和解绑监听也改用 `iscaveday`。洞穴的 `phasechanged` 走洞穴分支。各分片各计一份，若想共用总额，还需设计跨分片申请、确认与超时回收，见 [[cookbook/network-sync-and-rpc#试验回执和分片通知|分片通知]]。[时钟事件](../../raw/current/scripts/components/clock.lua#L395-L397) [两个时段变量](../../raw/current/scripts/components/worldstate.lua#L63-L79) [分流](../../raw/current/scripts/components/worldstate.lua#L212-L215)
- **改季节或时段。** 从 [[reference/components/worldstate#变量清单与事件来源|状态来源]] 选门禁。若要随配置缩放新一轮间隔和读档余量，一起传入新周期作为最大时间和启动时间，见 [[reference/components/worldsettingstimer#随世界设置缩放的再生延迟|比例恢复]]。[季节事件](../../raw/current/scripts/components/seasons.lua#L241-L248) [冬季标志](../../raw/current/scripts/components/worldstate.lua#L116-L122)
- **改成自定义生物。** 同步更换巢的依赖和 `childname`，从 [[cookbook/creatures-and-bosses#建立宿主和战斗规则|生物宿主]] 接入，再决定何时回家。青蛙在非白天或冬季有回家分支，追击等行为可能优先，不能把停刷当成全部归巢。成功归巢会移除外部实体、补回库存。[青蛙接入](../../raw/current/scripts/prefabs/frog.lua#L165-L186) [行为优先级](../../raw/current/scripts/brains/frogbrain.lua#L15-L38) [状态入口](../../raw/current/scripts/stategraphs/SGfrog.lua#L4-L7) [执行动作](../../raw/current/scripts/stategraphs/SGfrog.lua#L99-L103) [回家派发](../../raw/current/scripts/actions.lua#L2962-L2967) [入巢](../../raw/current/scripts/components/childspawner.lua#L668-L684)

## 边界与验证

### 恢复与撤销

**夜间读档不能依赖监听缓存。** 地表构造时 `isday` 默认为真。随后世界先加载组件数据，`worldstate` 直接写入存档值，不通知监听者。即使时钟再发相同时段，值未变也不会触发 `isday` 回调。若把构造时缓存的白天标志用于放行，非冬季黄昏或夜间读档后就可能误刷。[构造默认值](../../raw/current/scripts/components/worldstate.lua#L188-L195) [加载顺序](../../raw/current/scripts/gamelogic.lua#L579-L589) [组件加载](../../raw/current/scripts/entityscript.lua#L2013-L2015) [状态直写](../../raw/current/scripts/components/worldstate.lua#L340-L346) [时钟恢复](../../raw/current/scripts/components/clock.lua#L478-L481) [变更条件](../../raw/current/scripts/components/worldstate.lua#L24-L35)

1. **世界只恢复一条倒计时。** 世界组件数据随地图保存。新世界或没有该计时项的旧档使用构造时启动的周期。若有活动记录，原版加载时先停同名倒计时，再按保存的剩余比例乘当前最大时间启动。不要再在加载回调补发事件。长更新只调整剩余时间，本例不逐轮补刷。[世界保存](../../raw/current/scripts/mainfunctions.lua#L1147-L1160) [加载入口](../../raw/current/scripts/gamelogic.lua#L579-L580) [保存与恢复](../../raw/current/scripts/components/worldsettingstimer.lua#L176-L203) [长更新](../../raw/current/scripts/components/worldsettingstimer.lua#L205-L214)
2. **巢只恢复自己的存量。** `childspawner` 保存库存、在外旧 ID 及引用列表，加载库存后在 `LoadPostPass` 接回能找回的子代。示例不在构造或读档时手动生成。若旧 ID 无映射，该项不会接回。旧版若曾开启自动出巢或再生，要先迁移旧档里的真值，不能只改构造默认值。参见 [[cookbook/save-load-and-persistence#世界记录最后一个箱子|两阶段恢复]]。[库存与引用](../../raw/current/scripts/components/childspawner.lua#L332-L345) [活动标志](../../raw/current/scripts/components/childspawner.lua#L371-L377) [恢复库存与开关](../../raw/current/scripts/components/childspawner.lua#L434-L448) [恢复归属](../../raw/current/scripts/components/childspawner.lua#L483-L502) [实体后处理](../../raw/current/scripts/gamelogic.lua#L613-L629)
3. **区分停调度和删巢。** 主模拟执行 `TheWorld:RemoveComponent("my_mod_frogwaves")` 时解绑原监听并停止同名倒计时。定义保留在世界上，回调按键找当前组件，不捕获旧实例。同一份模块重新挂载可复用定义，遇到其他同名定义则放弃启动。此操作不持久化禁用状态，不删除巢和子代。宿主整体移除走另一条路径，统一清监听与任务。[拆组件](../../raw/current/scripts/entityscript.lua#L670-L684) [解绑](../../raw/current/scripts/components/worldstate.lua#L297-L322) [停表](../../raw/current/scripts/components/worldsettingstimer.lua#L82-L96) [移除实体](../../raw/current/scripts/entityscript.lua#L1747-L1760)
4. **名额随归属变化。** 子代死亡、移除等通知让巢解除监听并扣除在外数。巢实体移除时，其世界事件订阅也被清理，子代失去家。需要同时清场时，应在删巢前另行处理本巢仍拥有的子代，不能按 `frog` 名称清全图。[死亡通知](../../raw/current/scripts/components/health.lua#L586-L591) [监听事件](../../raw/current/scripts/components/childspawner.lua#L38-L50) [解除归属](../../raw/current/scripts/components/childspawner.lua#L739-L756) [监听清理](../../raw/current/scripts/entityscript.lua#L1258-L1271) [家被移除](../../raw/current/scripts/components/homeseeker.lua#L1-L11) [订阅来源](../../raw/current/scripts/components/homeseeker.lua#L26-L37)

### 待执行验收

在非冬季白天的主分片地表，用托管主机控制台在两处相邻空地各执行一次 `c_spawn("my_mod_frognest")`，保持两巢清醒。每次成功在服务端打印巢 ID、青蛙 ID 和本轮放出后的预计在外总数。单巢不得超过两只，两巢合计到三只便停。让一只死亡，等下一次满足条件的到期再看补员。[命令](../../raw/current/scripts/consolecommands.lua#L208-L225) [生成位置](../../raw/current/scripts/util.lua#L20-L30)

在非冬季黄昏或夜间、倒计时即将到期且巢有空位时保存重载。保持巢清醒，确认天亮前到期不放蛙，天亮回调本身只打印时段变化，只有白天到期才尝试放蛙。再测所有巢休眠、移除组件和移除巢。核对剩余时间与现存归属，确认没有额外一轮。用远端客户端、专服和洞穴次分片对照，客户端不执行调度，洞穴不挂该世界组件。

已按 Steam build `26797476` 核对世界挂载、时段监听、计时与存读档、子代归属及清理。未覆盖旧机制存档迁移、跨分片共用名额和其他模组改写组件的情形。未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
