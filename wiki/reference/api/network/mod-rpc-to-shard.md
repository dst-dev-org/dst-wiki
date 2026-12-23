---
title: SendModRPCToShard 发送跨分片模组请求
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在发送分片与目标分片以相同顺序登记同一命名空间下的 RPC，由目标分片的回调取得来源分片与请求载荷。
aliases: [AddShardModRPCHandler, GetShardModRPC, GetShardModRPCHandler, SendModRPCToShard, 分片间模组 RPC, 地面和洞穴互发请求, 跨分片 RPC 回调的来源分片, 分片 RPC 同帧自发自收]
tags: [modding, network, callback]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, main.lua, networkclientrpc.lua, shardnetworking.lua, update.lua, gamelogic.lua, entityscript.lua, scheduler.lua, mainfunctions.lua, dumper.lua, util.lua, components/cookbookupdater.lua, components/writeable_replica.lua]
reliability: verified
validation: source-reviewed
status: active
---

# SendModRPCToShard 发送跨分片模组请求

## 快速判断

- 地面和洞穴等分片需要互发模组请求时，在发送端和接收端的 `modmain.lua` 登记同一命名空间中的处理函数，保持该命名空间内的登记顺序一致。发送端用 `GetShardModRPC` 取得标识，再传给 `SendModRPCToShard`。[运行时模组入口](../../../../raw/current/scripts/mods.lua#L524-L546) [登记与发送](../../../../raw/current/scripts/networkclientrpc.lua#L1901-L1929) [按名查表](../../../../raw/current/scripts/networkclientrpc.lua#L2011-L2013)
- 可参照内置接口试用 `SendModRPCToShard(id_table, target_shard, ...)` 定向发送。目标分片的处理函数写成 `function(source_shard, ...)`，首参由网络分发提供，后面才是经原生层成功传输的用户载荷。发送函数没有回执，收件后要等队列处理。[内置目标约定](../../../../raw/current/scripts/networkclientrpc.lua#L1687-L1695) [发送透传](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929) [收件入队](../../../../raw/current/scripts/networkclientrpc.lua#L1978-L1989) [队列调用](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1830) [同队列内置回调的参数](../../../../raw/current/scripts/networkclientrpc.lua#L1602-L1605)
- 执行到队列中的消息时，远端来源须仍在本端的可用分片表中，本分片来源可通过这道检查。同一分片内的后续工作可由普通 Lua 函数处理，避免回调同步把新的分片 RPC 投回当前队列。[队列丢弃和重入判断](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1830) [分片可用性](../../../../raw/current/scripts/shardnetworking.lua#L9-L18)

## 关键接口

下表接口由 `modutil.lua` 注入运行时模组环境，`modmain.lua` 可直接调用。真正的世界生成环境在注入这些接口前返回。游戏主脚本先加载网络脚本，游戏全局环境也有这些入口。[模组环境创建](../../../../raw/current/scripts/mods.lua#L288-L319) [世界生成门禁](../../../../raw/current/scripts/modutil.lua#L430-L439) [网络脚本加载](../../../../raw/current/scripts/main.lua#L233-L239) [运行时加载模组](../../../../raw/current/scripts/main.lua#L389-L402)

| 接口 | 参数、返回与用途 |
|---|---|
| `AddShardModRPCHandler(namespace, name, fn)` | 用稳定独有的字符串命名空间、字符串名称和处理函数登记，无返回值。名称与命名空间的查表键按小写处理。处理函数追加到命名空间自己的列表，标识表的 `id` 取追加后的列表序号。同名再登记会更新按名查得的标识，旧处理函数仍在原序号上。[模组包装器](../../../../raw/current/scripts/modutil.lua#L867-L870) [键规则](../../../../raw/current/scripts/networkclientrpc.lua#L1839-L1867) [登记与编号](../../../../raw/current/scripts/networkclientrpc.lua#L1901-L1914) |
| `GetShardModRPC(namespace, name)` | 取本端的 `{ namespace, id }` 标识表，用于发送。命名空间存在而名称缺失时返回 `nil`，命名空间缺失则在索引时出错。`SHARD_MOD_RPC` 是同一登记表的旧入口。[模组入口](../../../../raw/current/scripts/modutil.lua#L902-L917) [查表实现](../../../../raw/current/scripts/networkclientrpc.lua#L2011-L2013) |
| `GetShardModRPCHandler(namespace, name)` | 由已登记名称对应的 `id` 查回并返回函数本体。传入未登记的命名空间会在按名称索引时出错，已有命名空间下的未知名称会在读取 `.id` 时出错。[模组入口](../../../../raw/current/scripts/modutil.lua#L882-L885) [按编号取函数](../../../../raw/current/scripts/networkclientrpc.lua#L1999-L2001) |
| `SendModRPCToShard(id_table, ...)` | 首参是本端登记的标识。Lua 检查对应命名空间和编号已登记，然后把 `namespace`、`id` 和所有余参交给 `TheNet:SendModRPCToShard`，无返回值。下方探针参照内置接口，把目标分片键放在首个余参，其后传用户载荷。[模组包装器](../../../../raw/current/scripts/modutil.lua#L897-L900) [检查与透传](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929) [内置目标约定](../../../../raw/current/scripts/networkclientrpc.lua#L1687-L1695) |

原版 `SendRPCToShard(code, shards, ...)` 的注释把 `shards` 写作 `nil`（所有已连接分片）、单个分片 ID 或分片列表。原版世界设置同步用连接事件传来的 `world_id` 定向发送，并用 `SHARDID.MASTER` 向主分片请求补同步。模组包装器把 `...` 原样交给自己的原生发送入口。模组入口如何解释目标参数，以及广播是否包含当前分片，留待原生层核验。[内置接口注释](../../../../raw/current/scripts/networkclientrpc.lua#L1687-L1695) [内置定向发送](../../../../raw/current/scripts/shardnetworking.lua#L24-L48) [模组发送实现](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929)

原版跨分片同步世界设置时，Lua 先把设置表转成字符串，接收端收到后再解析。其他方向的内置 RPC 也有发送前展开普通表、将实体引用作为余参的用例。这些是设计模组载荷时的参考。模组分片的 Lua 包装器只透传余参，尚待核验实体引用、直接表值、参数中间的 `nil` 和其他类型能否经该原生入口传输。探针先用固定字符串核对接收日志。[原版分片打包](../../../../raw/current/scripts/shardnetworking.lua#L24-L40) [字符串输出](../../../../raw/current/scripts/dumper.lua#L252-L270) [接收端解析](../../../../raw/current/scripts/networkclientrpc.lua#L1602-L1607) [沙箱加载](../../../../raw/current/scripts/util.lua#L810-L816) [客户端配方展开](../../../../raw/current/scripts/components/cookbookupdater.lua#L23-L26) [写字请求携带实体](../../../../raw/current/scripts/components/writeable_replica.lua#L94-L101) [模组透传](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929)

## 关键流程

1. **接收分片查表入队。** `HandleShardModRPC` 以收到的命名空间与编号找本端处理函数。命名空间或编号无效时会打印对应错误。查到函数就保存函数、来源、数据和 `tick`，与内置分片 RPC 共用 `RPC_Shard_Queue`。分片 Lua 收件路径没有客户端到服务器方向的按发送者计数门槛，原生层是否另有流量限制待核验。两端登记顺序不一致时，相同编号也可能命中另一函数。[内置分片入队](../../../../raw/current/scripts/networkclientrpc.lua#L1750-L1757) [模组登记](../../../../raw/current/scripts/networkclientrpc.lua#L1901-L1914) [服务器方向的 Lua 计数门槛](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1963) [模组分片入队](../../../../raw/current/scripts/networkclientrpc.lua#L1978-L1989)
2. **按执行时的分片状态检查来源。** `WallUpdate` 消费队列。远端在状态变为 `READY` 时加入可用表，离开该状态时移除。队列用 `tostring(sender)` 查可用性，也放行与 `TheShard:GetShardId()` 相等的来源键。未通过检查的项会丢弃。实际调用将原 `sender` 和 `data` 分别交给 `TheNet:CallShardRPC(fn, sender, data)`。[驱动入口](../../../../raw/current/scripts/update.lua#L32-L45) [队列分支](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1830) [分片可用性](../../../../raw/current/scripts/shardnetworking.lua#L9-L18) [远端状态更新](../../../../raw/current/scripts/shardnetworking.lua#L63-L99)
3. **按来源的时间线调用或延期。** 队列以原 `sender` 为时间线键。该来源尚无记录或记录与该项 `tick` 相同时，尝试调用，`CallShardRPC` 返回真值才写入该 `tick`。返回假值时，本次调用既不更新时间线，也不重新入队，原生返回假值的具体含义待核验。来源可用但 `tick` 不符的项放到待处理队列，并将该来源的时间线设为 `0`。`StaticUpdate` 调用 `TickRPCQueue` 清空时间线，延期项再由后续队列处理检查。[队列与时间线](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1837) [静态更新](../../../../raw/current/scripts/update.lua#L169-L184)

## 典型接入

### 从一个专服分片发一条请求，在另一个分片看日志

准备一个只有两个服务器分片的测试集群。两个分片都须安装同一版本的探针模组并在各自的 `modoverrides.lua` 返回表中启用，示例目录名与启用键都用 `dst_wiki_api11_shard_probe`，该键的值为 `{ enabled = true }`。模组无需游戏资源。重启两个分片，让各自的运行时加载器执行同一份 `modmain.lua`。[专服读取覆盖表](../../../../raw/current/scripts/modindex.lua#L373-L411) [覆盖表启用逻辑](../../../../raw/current/scripts/modindex.lua#L429-L447) [按启用模组加载](../../../../raw/current/scripts/mods.lua#L431-L477) [入口执行](../../../../raw/current/scripts/mods.lua#L524-L546) [模组 API 版本](../../../../raw/current/scripts/mods.lua#L1-L6) [声明校验](../../../../raw/current/scripts/modindex.lua#L617-L657)

`modinfo.lua`

```lua
name = "API11 Shard RPC Probe"
description = "Print a receiving shard log for a shard RPC."
author = "Wiki example"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
```

`modmain.lua`

```lua
AddShardModRPCHandler("dst_wiki_api11_shard_probe", "ping", function(source_shard, message)
    if message == "ping" then
        print("API11 shard ping", source_shard, message)
    end
end)
```

等两个分片的世界都已启动并互相可用，在发送分片的服务器控制台执行下面整行。`Shard_GetConnectedShards()` 返回可用远端表的副本，命令直接使用该表中唯一的实际键作为目标，保留原键值。[可用表登记](../../../../raw/current/scripts/shardnetworking.lua#L63-L99) [分片表查询](../../../../raw/current/scripts/shardnetworking.lua#L145-L147) [游戏全局控制台执行](../../../../raw/current/scripts/mainfunctions.lua#L2184-L2202) [模组环境中的 `print`](../../../../raw/current/scripts/mods.lua#L258-L274)

```lua
local shards = Shard_GetConnectedShards(); local target = next(shards); assert(target ~= nil and next(shards, target) == nil, "expected exactly one connected remote shard"); SendModRPCToShard(GetShardModRPC("dst_wiki_api11_shard_probe", "ping"), target, "ping")
```

预期在目标分片的日志看到固定前缀 `API11 shard ping`、来源分片 ID 和 `ping`。若触发唯一远端断言，先查两个分片的连接状态。若发送端查表失败或接收端报 `Invalid RPC namespace`／`Invalid RPC code`，先核实两个分片加载了同一份 `modmain.lua`。把载荷改为 `"other"` 时，处理函数即使执行也会跳过打印，因此用 `"ping"` 的正向日志确认接收。完成测试后，在两个分片的覆盖表中停用探针并重启，使运行时重新加载启用的模组。[发送前检查](../../../../raw/current/scripts/networkclientrpc.lua#L1926-L1929) [无效收件分支](../../../../raw/current/scripts/networkclientrpc.lua#L1978-L1989) [覆盖表启用与停用](../../../../raw/current/scripts/modindex.lua#L429-L447)

## 常见陷阱与限制

- **处理回调在当前队列遍历中同步向自己再发。** 分片队列先记录原长度。调用后如果发现旧队列多出新项，会打印同帧调用警告，遍历结束后用待处理队列替换旧表。如果自发自收在此时同步追加进旧表，新项就会丢失。分片内逻辑可直接调用普通函数。如果确需试验回环发送，可用运行中的世界实体 `GLOBAL.TheWorld:DoTaskInTime(0, fn)` 将发送移到后续模拟 tick。调度器会把不晚于当前的唤醒 tick 至少推至下一 tick。Lua 的来源检查和延时调度都无法证明原生层支持回环。[队列重入与替换](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1830) [实体调度入口](../../../../raw/current/scripts/entityscript.lua#L1555-L1563) [唤醒 tick](../../../../raw/current/scripts/scheduler.lua#L276-L301) [模拟更新](../../../../raw/current/scripts/update.lua#L222-L242)
- **把发送调用返回当成请求已处理。** 发送无回执，收件分片可能查表失败，也可能在队列执行时因来源失效而丢弃。客户端收到世界停用通知时，`DeactivateWorld` 还会经 `DisableRPCSending` 把全局发送入口换成空函数。用接收端的实际处理结果验收。[收件检查](../../../../raw/current/scripts/networkclientrpc.lua#L1978-L1989) [队列处理](../../../../raw/current/scripts/networkclientrpc.lua#L1808-L1830) [世界停用](../../../../raw/current/scripts/gamelogic.lua#L690-L701) [停用发送](../../../../raw/current/scripts/networkclientrpc.lua#L2030-L2039)

## 验证记录

- Steam build 26797476 的源码审阅覆盖模组环境、按命名空间编号与函数查询、定向发参的 Lua 透传、原版载荷处理、分片收件与队列分支，以及双分片探针接入条件。
- 待核验原生目标参数的解析与类型、列表和广播范围及是否包含当前分片、来源 ID 类型、回环和传输限制、载荷支持类型及 `CallShardRPC` 返回假值的含义。
- 游戏未运行。探针日志为依据 Lua 调用链给出的预期结果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

另见 [[reference/api/network/mod-rpc-to-server|客户端向服务器发模组请求]]。返回 [[index/reference/api/network/index|网络 API 索引]]。
