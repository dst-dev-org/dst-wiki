---
title: 网络变量同步与模组 RPC 请求
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 客户端只发送操作名，主模拟核对玩家、归属、距离和冷却后更新临时路标，远端监听网络变量刷新状态，另可试验定向回执和跨分片通知。
aliases: [网络变量同步, net_bool, net_shortint, net_string, net_entity, dirty 事件, 模组 RPC 服务端校验, 客户端请求与定向回执, 跨分片通知, network-sync-and-rpc]
tags: [cookbook, modding, network, network-sync, server-client, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modutil.lua
  - modindex.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - prefabs/world.lua
  - prefabs/player_common.lua
  - prefabs/log.lua
  - prefabs/chesterlight.lua
  - prefabs/decor_pictureframe.lua
  - prefabs/wx78_lightbeam.lua
  - prefabs/carnivalgame_golfgame.lua
  - update.lua
  - netvars.lua
  - networkclientrpc.lua
  - shardnetworking.lua
  - constants.lua
  - entityscript.lua
  - math2d.lua
  - components/health.lua
  - components/playercontroller.lua
  - components/writeable_replica.lua
  - components/writeable.lua
  - components/cookbookupdater.lua
  - screens/consolescreen.lua
reliability: verified
validation: source-reviewed
status: active
---

# 网络变量同步与模组 RPC 请求

## 适用条件

在已有 DST 世界模组中，玩家要在脚下放一个临时路标，附近其他玩家也要能读取它的类别、开关、切换次数和放置者。示例把路标画成原版木头，**状态变化看日志**，没有拾取、照明或存档功能。先在平地测试，换成自己的界面时只需接上发送操作的入口。

| 需求 | 本例的做法 |
|---|---|
| 现在是什么状态 | 路标实体上声明四个 `net_*`。主模拟写值，远端在实体可用时读当前值，收到脏事件再重读。 |
| 玩家想做什么 | 远端发一次模组 RPC（远程过程调用），主模拟决定是否执行。房主本地玩家直接走同一套校验。 |
| 谁需要知道这次操作成功了 | 可选 RPC 只打印通知。晚加入的玩家从路标读取现状，无需重放通知。 |

`TheWorld.ismastersim` 判断当前分片是否由本端模拟。`TheWorld.ismastershard` 还要求它不是次级分片。洞穴等次级分片也要在自己的主模拟处理路标请求。[世界标记](../../raw/current/scripts/prefabs/world.lua#L426-L431) [网络变量读写约定](../../raw/current/scripts/netvars.lua#L44-L57) [三向发送入口](../../raw/current/scripts/networkclientrpc.lua#L1916-L1928)

## 最小 demo

### 同步加载

沿用 [[cookbook/mod-starter#文件与替换点|模组起步骨架]] 的其余元信息，在 `modinfo.lua` 设置以下字段。每个参与分片和客户端都加载相同版本，统一替换文件名、注册名、名称键、事件、字段及 RPC 命名空间中的 `my_mod_` 前缀。网络变量的类型、顺序、名称和事件名在各端保持一致，监听逻辑可以不同。[互斥字段](../../raw/current/scripts/modindex.lua#L684-L685) [客户端版本检查](../../raw/current/scripts/networking.lua#L411-L430) [同构要求](../../raw/current/scripts/netvars.lua#L29-L36)

```lua
client_only_mod = false
all_clients_require_mod = true
```

### scripts/prefabs/my_mod_marker.lua

新增此文件。复用 `anim/log.zip` 的 bank、build 和 `idle`，不需要自带资源。在 `AddNetwork` 后、`SetPristine` 前完成四个声明。第三个参数是自己约定的事件名，`_dirty` 后缀只为便于识别。四个值共享一个刷新函数。[资源和工厂](../../raw/current/scripts/prefabs/log.lua#L1-L28) [Prefab 参数](../../raw/current/scripts/prefabs.lua#L6-L12) [创建实体](../../raw/current/scripts/mainfunctions.lua#L512-L521) [控制器目标排除标签](../../raw/current/scripts/components/playercontroller.lua#L2090-L2097) [共享事件的原版用法](../../raw/current/scripts/prefabs/chesterlight.lua#L73-L82)

```lua
local assets = { Asset("ANIM", "anim/log.zip") }
local DIRTY = "my_mod_marker_dirty"

local function Report(inst)
    local owner = inst._owner:value()
    local who = owner ~= nil and owner:IsValid() and owner.prefab or "-"
    print("[my_mod_marker]", inst._kind:value(), inst._active:value(),
        inst._changes:value(), who)
end

local function MakeMarker()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    inst.AnimState:SetBank("log")
    inst.AnimState:SetBuild("log")
    inst.AnimState:PlayAnimation("idle")
    inst:AddTag("NOCLICK")

    inst._active = net_bool(inst.GUID, "my_mod_marker.active", DIRTY)
    inst._changes = net_shortint(inst.GUID, "my_mod_marker.changes", DIRTY)
    inst._kind = net_string(inst.GUID, "my_mod_marker.kind", DIRTY)
    inst._owner = net_entity(inst.GUID, "my_mod_marker.owner", DIRTY)
    inst.entity:SetPristine()

    if not TheWorld.ismastersim then
        inst:ListenForEvent(DIRTY, Report)
        Report(inst)
        return inst
    end

    inst.persists = false
    inst.Report = Report
    return inst
end

return Prefab("my_mod_marker", MakeMarker, assets)
```

远端先读一次，此时可能只有初值。收到 `my_mod_marker_dirty` 后重读整组，不依赖四个字段的到达次序或事件次数。放置者暂不可读时显示 `-`，可读时只打印角色注册名，同角色的两名玩家可能同名。主模拟在每次提交写入后主动调用 `Report`，无需等脏事件，也不在该端重复安装监听。[原版主动刷新](../../raw/current/scripts/prefabs/chesterlight.lua#L37-L50) [监听与派发参数](../../raw/current/scripts/entityscript.lua#L1214-L1228) [回调收到来源和数据](../../raw/current/scripts/entityscript.lua#L1312-L1326)

### modmain.lua

把下段放在运行时入口，仅登记一次。已有 `PrefabFiles` 时把文件名并入原数组。模组环境提供 `AddPlayerPostInit` 和三组 RPC 的登记、查询、发送函数。游戏全局经 `GLOBAL` 访问，世界和本地玩家等事件发生后再取。两个通知开关默认关闭，各端仍按相同顺序登记。[入口与环境](../../raw/current/scripts/mods.lua#L539-L545) [环境字段](../../raw/current/scripts/mods.lua#L263-L289) [注入](../../raw/current/scripts/mods.lua#L317) [运行时限制](../../raw/current/scripts/modutil.lua#L432-L438) [登记](../../raw/current/scripts/modutil.lua#L857-L870) [发送与查询](../../raw/current/scripts/modutil.lua#L887-L917) [文件收集](../../raw/current/scripts/mods.lua#L654-L670) [加载并注册](../../raw/current/scripts/mainfunctions.lua#L176-L200)

```lua
PrefabFiles = { "my_mod_marker" }
GLOBAL.STRINGS.NAMES.MY_MOD_MARKER = "临时路标"

local NS = "my_mod_marker"
local TEST_RECEIPT = false
local TEST_SHARD = false
local allowed = { camp = true, road = true, on = true, off = true, clear = true }

local function Place(player, kind)
    local marker = GLOBAL.SpawnPrefab("my_mod_marker")
    if marker == nil or not marker:IsValid() then
        return
    end
    marker.Transform:SetPosition(player.Transform:GetWorldPosition())
    player._my_mod_marker = marker
    marker:ListenForEvent("onremove", function()
        if player._my_mod_marker == marker then
            player._my_mod_marker = nil
        end
    end)
    marker:ListenForEvent("onremove", function()
        if marker:IsValid() then
            marker:Remove()
        end
    end, player)
    marker._owner:set(player)
    marker._kind:set(kind)
    marker._active:set(false)
    marker._changes:set(0)
    marker:Report()
end

local function Notify(player, op)
    if TEST_RECEIPT and player ~= GLOBAL.ThePlayer then
        SendModRPCToClient(GetClientModRPC(NS, "receipt"), player.userid, op)
    end
    if TEST_SHARD and not GLOBAL.TheWorld.ismastershard
        and GLOBAL.Shard_IsWorldAvailable(GLOBAL.SHARDID.MASTER) then
        SendModRPCToShard(GetShardModRPC(NS, "notice"), GLOBAL.SHARDID.MASTER, op)
    end
end

local function Apply(player, op, ...)
    local world = GLOBAL.TheWorld
    if world == nil or not world.ismastersim
        or type(op) ~= "string" or not allowed[op] or GLOBAL.select("#", ...) ~= 0
        or type(player) ~= "table" or not player:IsValid()
        or not player:HasTag("player") or player:HasTag("playerghost")
        or player:IsInLimbo() or player.Transform == nil
        or type(player.userid) ~= "string" or player.userid == ""
        or player.components.health == nil or player.components.health:IsDead() then
        return
    end

    local now = GLOBAL.GetTime()
    if now < (player._my_mod_next or 0) then
        return
    end
    player._my_mod_next = now + 0.5

    local marker = player._my_mod_marker
    if op == "camp" or op == "road" then
        if marker == nil then
            Place(player, op)
        end
        return
    end
    if marker == nil or not marker:IsValid() or marker.prefab ~= "my_mod_marker"
        or marker:IsInLimbo() or marker._owner:value() ~= player
        or not player:IsNear(marker, 4) then
        return
    end
    if op == "clear" then
        marker:Remove()
        return
    end
    local active = op == "on"
    if marker._active:value() == active then
        return
    end
    marker._active:set(active)
    marker._changes:set(math.min(9999, marker._changes:value() + 1))
    marker:Report()
    Notify(player, op)
end

AddModRPCHandler(NS, "request", Apply)
AddClientModRPCHandler(NS, "receipt", function(op)
    if op == "on" or op == "off" then
        print("[my_mod_receipt]", op)
    end
end)
AddShardModRPCHandler(NS, "notice", function(source, op)
    local world = GLOBAL.TheWorld
    if world ~= nil and world.ismastershard and source ~= nil
        and (op == "on" or op == "off") then
        print("[my_mod_notice]", source, op)
    end
end)

AddPlayerPostInit(function(inst)
    inst:ListenForEvent("my_mod_request", function(player, op)
        if player ~= GLOBAL.ThePlayer or GLOBAL.TheWorld == nil
            or type(op) ~= "string" or not allowed[op] then
            return
        end
        if GLOBAL.TheWorld.ismastersim then
            Apply(player, op)
        else
            SendModRPCToServer(GetModRPC(NS, "request"), op)
        end
    end)
end)
```

### 发出第一条请求

等玩家进入世界，在**远端玩家的本地控制台**执行 `ThePlayer:PushEvent("my_mod_request", "camp")`，移开一步看路标。间隔至少 1 个模拟秒，把末尾的 `"camp"` 依次改成 `"on"`、`"off"`、`"clear"` 再执行。预期主模拟依次打印 `camp false 0`、`camp true 1`、`camp false 2` 和角色名，最后清除实体。换用 `"road"` 可放另一类路标。管理员若选了远程执行，命令会送到服务器，无法检验这条客户端发包路径。[控制台分流](../../raw/current/scripts/screens/consolescreen.lua#L169-L174) [命令执行](../../raw/current/scripts/mainfunctions.lua#L2185-L2201) [事件入口](../../raw/current/scripts/entityscript.lua#L1343-L1344)

`AddPlayerPostInit` 按 `player` 标签挂到多个玩家，故在事件回调中核对当前 `GLOBAL.ThePlayer`，不要在登记时缓存最初的空值。房主路径可测执行逻辑，验证发包仍需远端玩家。[初始全局](../../raw/current/scripts/main.lua#L328-L333) [玩家标签](../../raw/current/scripts/prefabs/player_common.lua#L2453) [回调筛选](../../raw/current/scripts/modutil.lua#L586-L589) [生成与派发](../../raw/current/scripts/mainfunctions.lua#L387-L411) [名称键读取](../../raw/current/scripts/entityscript.lua#L840-L843)

## 按需求扩展

### 给界面显示当前值

界面打开时从所绑定实体重读 `:value()`，再用相同事件名监听变化。独立观察者提前关闭或切换目标时，用原函数和原来源调用 `observer:RemoveEventCallback("my_mod_marker_dirty", fn, marker)`，清掉旧引用。参看 [[reference/mechanisms/network-state/chest-listener-lifetime#面板与网络对象各自解绑|面板与网络对象各自解绑]]。[移除指定监听](../../raw/current/scripts/entityscript.lua#L1249-L1255)

| 字段 | 选择与边界 |
|---|---|
| `net_bool` | 保存开关。按 Lua 侧约定，普通 `:set(x)` 在实际改变时可在两端触发脏事件。同值重写不适合作为点击信号。原版 `net_event:push()` 先 `:set_local(true)` 再 `:set(true)`。`:set_local` 自身不触发同步和脏事件，不能拿来向服务端提交请求。[方法约定](../../raw/current/scripts/netvars.lua#L44-L57) [一次性事件](../../raw/current/scripts/netvars.lua#L85-L98) |
| `net_shortint` | 记录开关实际改变次数。类型表标注有符号范围 `-32767..32767`，本例在 9999 封顶，之后开关仍可变化。不要依赖越界后的原生处理。[类型表](../../raw/current/scripts/netvars.lua#L6-L17) [原版声明](../../raw/current/scripts/prefabs/wx78_lightbeam.lua#L171-L175) [主模拟写](../../raw/current/scripts/prefabs/wx78_lightbeam.lua#L48-L53) [读取](../../raw/current/scripts/prefabs/wx78_lightbeam.lua#L84) |
| `net_string` | 类别只允许 `camp` 或 `road` 两个短字符串。若只需固定少数选项，可改用数字枚举，两端同时更改声明和解码。[字符串写与刷新](../../raw/current/scripts/prefabs/decor_pictureframe.lua#L35-L37) [读值](../../raw/current/scripts/prefabs/decor_pictureframe.lua#L18-L19) [声明及监听](../../raw/current/scripts/prefabs/decor_pictureframe.lua#L131-L142) |
| `net_entity` | 持有放置者实体引用。显示前判空、判有效，服务端用对象身份比较。不要将角色名或客户端提供的编号作为所有权证明。[实体读写](../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L273-L278) [声明与监听](../../raw/current/scripts/prefabs/carnivalgame_golfgame.lua#L800-L812) [有效性](../../raw/current/scripts/entityscript.lua#L1807-L1808) |

### 试验回执和分片通知

每个方向在同一命名空间按登记顺序分配编号。发送端的 `Get*RPC` 取得本端标识表，发送包装器断言本端编号已登记，收端用自己的表解读。把登记放进主客分支可能造成缺号或错调。只在发送点决定是否启用扩展。[编号分配](../../raw/current/scripts/networkclientrpc.lua#L1869-L1914) [查询](../../raw/current/scripts/networkclientrpc.lua#L2003-L2013) [发送检查](../../raw/current/scripts/networkclientrpc.lua#L1916-L1928) [收件分派](../../raw/current/scripts/networkclientrpc.lua#L1931-L1988)

1. **请求**。本例没有调用 `MarkUserIDRPC`，`Apply` 以发送玩家为首参。收件阶段会检查发送者形式和队列限额，处理队列时还会筛无效玩家。业务权限仍由 `Apply` 判断。需要改用用户 ID 时先查 [[reference/api/network/mod-rpc-to-server#关键流程|服务端发送者分支]]。[入队](../../raw/current/scripts/networkclientrpc.lua#L1935-L1956) [队列执行](../../raw/current/scripts/networkclientrpc.lua#L1774-L1784) [用户 ID 标记](../../raw/current/scripts/networkclientrpc.lua#L2015-L2027)
2. **定向回执**。把 `TEST_RECEIPT` 改为 `true` 后，远端玩家成功改变开关才尝试向其 `userid` 发送操作名，客户端回调只接载荷。用两个客户端对照谁打印了 `my_mod_receipt`。[原版单用户发送](../../raw/current/scripts/components/cookbookupdater.lua#L34-L37) [原版接收](../../raw/current/scripts/networkclientrpc.lua#L1464-L1467) [客户端队列](../../raw/current/scripts/networkclientrpc.lua#L1789-L1806) 另见 [[reference/api/network/mod-rpc-to-client#目标用户与分片范围|目标用户与分片范围]]。
3. **跨分片**。把 `TEST_SHARD` 改为 `true` 后，在次级分片改变开关。主分片可用时尝试向它发送操作名。主分片回调先收来源分片，再收载荷，只记日志。要改变玩法还须校验来源授权。避免在分片回调里同帧再给自己发消息。[主分片 ID](../../raw/current/scripts/constants.lua#L2489-L2492) [可用性](../../raw/current/scripts/shardnetworking.lua#L16-L17) [原版发送](../../raw/current/scripts/shardnetworking.lua#L222-L228) [原版接收](../../raw/current/scripts/networkclientrpc.lua#L1632-L1633) [来源检查及同帧风险](../../raw/current/scripts/networkclientrpc.lua#L1808-L1823) 另见 [[reference/api/network/mod-rpc-to-shard#关键流程|分片队列]]。

两个通知按内置 RPC 的目标位设计为联机探针。模组 Lua 包装层只透传余参，实际定向、原生载荷支持与投递情况需实测。通知在路标写值后才尝试，发送函数没有返回成功凭据。切勿根据收件日志的先后推断网络变量已刷新。[内置目标约定](../../raw/current/scripts/networkclientrpc.lua#L1676-L1694) [模组调用](../../raw/current/scripts/networkclientrpc.lua#L1921-L1928) [更新循环处理队列](../../raw/current/scripts/update.lua#L32-L43)

## 边界与验证

- **拒绝篡改**。服务器只接一个白名单操作名，不收玩家、坐标、目标、归属或次数。仅允许带非空用户 ID、在场且存活的非幽灵玩家。按玩家实例找唯一标记，生成位置取服务端玩家坐标。修改与清除前再校验路标类型、有效性、归属和距离。原版写字也分别在发送、收件和组件内检查参数与操作者。[玩家身份](../../raw/current/scripts/prefabs/player_common.lua#L1001-L1010) [幽灵标签](../../raw/current/scripts/prefabs/player_common.lua#L142-L144) [生命组件](../../raw/current/scripts/prefabs/player_common.lua#L2757-L2759) [死亡判断](../../raw/current/scripts/components/health.lua#L547-L548) [离场判断](../../raw/current/scripts/entityscript.lua#L338-L340) [生成与定位](../../raw/current/scripts/mainfunctions.lua#L429-L443) [发出写字请求](../../raw/current/scripts/components/writeable_replica.lua#L94-L101) [接收](../../raw/current/scripts/networkclientrpc.lua#L1066-L1075) [实际写入](../../raw/current/scripts/components/writeable.lua#L184-L193)
- **拒绝路径待测**。让另一名没有路标的玩家在旁边发 `on`，或让主人走到水平距离大于等于 4 个世界单位再发 `clear`，原标记应不变。`IsNear` 比较 XZ 距离平方，严格小于 16 才通过。0.5 个模拟秒的冷却在玩家和参数通过后、目标检查前开始，重复放置、过远和同值请求也会占用冷却。等冷却结束再重复 `on`，已开启时次数应不变。另在测试客户端绕过事件入口直发非法操作或附加参数，确认服务端未改值。[距离](../../raw/current/scripts/entityscript.lua#L1433-L1440) [平方公式](../../raw/current/scripts/math2d.lua#L7-L9) [模拟时钟](../../raw/current/scripts/mainfunctions.lua#L586-L592)
- **撤销与重进待测**。分别试主动清除、玩家实体移除、旁观者晚加入、保存后重载。玩家进入幽灵状态只会被拒绝操作，清理由 `onremove` 驱动。移除路标时清玩家反向引用，移除玩家时连带移除路标。实体移除路径随后拆掉双向监听。此路标设置 `persists = false`，跳过普通世界实体保存。完整停用时各端移除示例或禁用模组并重启会话，避免重复登记。[移除顺序](../../raw/current/scripts/entityscript.lua#L1738-L1754) [双向解除](../../raw/current/scripts/entityscript.lua#L1258-L1286) [保存条件](../../raw/current/scripts/mainfunctions.lua#L1117-L1120)

已按 Steam buildid 26797476 回核运行时加载、四种网络变量用例、三向 RPC 的 Lua 分派、玩家与实体门禁和移除路径。未运行游戏，未核验原生传输、资源渲染、断线后实体移除时机、跨分片迁移与第三方兼容。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
