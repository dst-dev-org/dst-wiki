---
title: SendModRPCToServer 发送客户端模组请求
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在同一命名空间内保持客户端与服务器的 RPC 登记顺序一致，由服务器将网络层提供的发送方与客户端的请求参数交给回调。
aliases: [AddModRPCHandler, GetModRPC, SendModRPCToServer, 客户端发请求给服务器, 客户端到服务端模组 RPC, 服务端获取 RPC 发送玩家, 模组 RPC 回调没触发]
tags: [modding, network, callback, server-client]
dst_build: "steam-buildid:27519578"
sources: [modutil.lua, mods.lua, modindex.lua, main.lua, networkclientrpc.lua, update.lua, networking.lua, components/writeable_replica.lua, components/writeable.lua, components/cookbookupdater.lua, screens/consolescreen.lua, mainfunctions.lua, gamelogic.lua]
reliability: verified
validation: source-reviewed
status: active
---

# SendModRPCToServer 发送客户端模组请求

## 快速判断

- 在两端的 `modmain.lua` 用 `AddModRPCHandler` 登记同一命名空间下的回调，保持登记顺序一致。客户端处理按键或界面操作时，用 `GetModRPC` 取标识表，再交 `SendModRPCToServer` 发送。[模组环境入口](../../../../raw/current/scripts/modutil.lua#L857-L860) [登记与发送](../../../../raw/current/scripts/networkclientrpc.lua#L1869-L1918) [按名查表](../../../../raw/current/scripts/networkclientrpc.lua#L2003-L2005)
- 普通服务端回调写成 `function(player, ...)`。网络分发提供发送方，经原生层成功传输的请求参数从第二个回调参数起传入。服务端收件后先排队，发送函数的返回值无法确认回调已执行。[发送包装器](../../../../raw/current/scripts/modutil.lua#L887-L890) [收件与入队](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1963) [队列调用](../../../../raw/current/scripts/networkclientrpc.lua#L1759-L1787)
- 客户端发出的是操作请求。需要修改世界时，在服务端以 `player` 检查该玩家能否操作目标。例如原版写字请求把发送者交给可书写组件，组件要求当前书写人就是该发送者。从房主主模拟或专服逻辑发起同类操作时，可以让 RPC 回调与服务端代码调用同一个普通函数，各自传入明确的操作玩家。[发送者处理](../../../../raw/current/scripts/networkclientrpc.lua#L1935-L1946) [原版转交](../../../../raw/current/scripts/networkclientrpc.lua#L1066-L1076) [书写人检查](../../../../raw/current/scripts/components/writeable.lua#L184-L205)

## 关键接口

三件套由 `modutil.lua` 注入模组环境，`modmain.lua` 可以直接调用。游戏主脚本在加载模组前引入了 `networkclientrpc.lua`，其中定义了相应的游戏全局函数。控制台 Local 模式执行的是游戏全局环境下的命令。[[reference/api/loading/modimport#关键接口|模组环境与脚本导入]]。[注入模组环境](../../../../raw/current/scripts/mods.lua#L288-L319) [加载网络脚本](../../../../raw/current/scripts/main.lua#L233-L238) [游戏加载模组](../../../../raw/current/scripts/main.lua#L389-L402) [本地控制台分支](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L175) [执行命令](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2202)

| 接口 | 参数、返回与实际用途 |
|---|---|
| `AddModRPCHandler(namespace, name, fn)` | 两个字符串键和一个处理函数。以稳定、独有的命名空间隔离模组，例如两端一致的 `modname`。回调追加到该命名空间的列表，`name` 保存列表序号对应的标识表。命名空间和名称查表都按小写键。接口无返回值。[模组标识](../../../../raw/current/scripts/mods.lua#L288-L292) [入口](../../../../raw/current/scripts/modutil.lua#L857-L860) [键规则与登记](../../../../raw/current/scripts/networkclientrpc.lua#L1839-L1884) |
| `GetModRPC(namespace, name)` | 返回本端登记的标识表，含 `namespace` 和 `id`，可直接传给发送函数。命名空间存在而名称缺失时返回 `nil`，命名空间缺失则在索引它时出错。`MOD_RPC` 是同一登记表的旧入口。[查询实现](../../../../raw/current/scripts/networkclientrpc.lua#L2003-L2005) [模组环境兼容入口](../../../../raw/current/scripts/modutil.lua#L902-L909) |
| `GetModRPCHandler(namespace, name)` | 在 `modmain.lua` 可直接调用。按同一标识表的 `id` 取本端已登记的回调函数。查发送用的标识表时用 `GetModRPC`。命名空间不存在时，索引名称即报错。命名空间存在但名称不存在时，读 `.id` 报错。[模组环境入口](../../../../raw/current/scripts/modutil.lua#L872-L875) [查询函数](../../../../raw/current/scripts/networkclientrpc.lua#L1991-L1993) |
| `SendModRPCToServer(id_table, ...)` | 首参用 `GetModRPC` 返回的表。服务器是接收端，余参用于携带请求内容。发送前断言本端对应的命名空间与编号已有回调，然后把命名空间、编号和余参交给 `TheNet:SendModRPCToServer`。发送接口无返回值。[模组环境包装器](../../../../raw/current/scripts/modutil.lua#L887-L890) [发送前检查](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1919) |

运行时加载器在两端按启用模组执行 `modmain.lua`。真正的世界生成环境在注入三件套前返回，也跳过 `modmain.lua`。菜单前端是另一条临时加载路径，准备菜单时执行 `modservercreationmain.lua` 和 `modworldgenmain.lua`。三件套是否注入仍按 `isworldgen` 判断。运行时的按名登记放在两端的 `modmain.lua` 顶层，发送则等客户端已经进入世界并有玩家后再触发。[世界生成门禁](../../../../raw/current/scripts/modutil.lua#L430-L439) [前端加载入口](../../../../raw/current/scripts/mods.lua#L374-L411) [运行时加载入口](../../../../raw/current/scripts/mods.lua#L524-L546)

## 关键流程

1. **两端各自登记。** 网络分发使用命名空间与列表编号。服务器按收到的编号选取自己的函数。若两端在同一命名空间的登记顺序不同，同一个编号可能命中不同函数。重复登记同名项会追加函数并更新名称映射，旧编号仍留在该命名空间的函数列表中。[登记表](../../../../raw/current/scripts/networkclientrpc.lua#L1839-L1884) [发送与服务端查表](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1934)
2. **服务器确定发件人。** `HandleModRPC` 查到回调后，普通分支接受玩家对象，收到只有用户 ID 的发送者会打印 `Invalid RPC sender: expected player, got userid` 并跳过。若回调需要处理只有用户 ID 的发送者，在服务器的 `modmain.lua` 中先执行对应的 `AddModRPCHandler`，再在收件前调用 `GLOBAL.MarkUserIDRPC(namespace, name)`。该全局函数按登记的回调函数标记。三个模组 RPC 方向中，客户端到服务器的收件分支读取此标记。该分支仍按命名空间与编号查找回调，再根据标记决定是否接受用户 ID，并用 `sender.userid` 或原 `sender` 作为首参。普通玩家操作保持未标记的接入方式。[模组全局入口](../../../../raw/current/scripts/mods.lua#L258-L319) [模组环境接口](../../../../raw/current/scripts/modutil.lua#L857-L909) [按函数标记](../../../../raw/current/scripts/networkclientrpc.lua#L2015-L2028) [三个收件分支](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1989)
3. **按发送者计数入队。** 客户端传给服务器的模组 RPC 与内置 RPC 共用同一 Lua 队列和计数表。计数键是收件分支最终选出的 `sender`，例如玩家对象或用户 ID。上限从 `20` 起，每成功调用一次 `AddModRPCHandler` 加 `5`，包括同名重复登记。该上限在服务器进程的 Lua 环境内对各发送者共用。每次接受请求入队时计数加一，扫到队列项时即减一，包括随后延期的项。上限约束的是 Lua 入队计数，原生传输层的限额待核验。[内置入队与共享常量](../../../../raw/current/scripts/networkclientrpc.lua#L1697-L1737) [登记增加上限](../../../../raw/current/scripts/networkclientrpc.lua#L1869-L1884) [模组入队](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1963) [扫队列时扣减](../../../../raw/current/scripts/networkclientrpc.lua#L1759-L1787)
4. **更新循环消费队列。** `WallUpdate` 调用 `HandleRPCQueue`。队列丢弃已失效的玩家对象，时间线不符的项留待处理。其余项调用 `TheNet:CallRPC(fn, sender, data)`，返回真值才把时间线置为该项的 `tick`。返回假值时该项也不回队，原生返回假值的含义待核验。`StaticUpdate` 调用 `TickRPCQueue` 清理时间线。[队列执行与延期](../../../../raw/current/scripts/networkclientrpc.lua#L1759-L1787) [时间线清理](../../../../raw/current/scripts/networkclientrpc.lua#L1833-L1837) [更新入口](../../../../raw/current/scripts/update.lua#L32-L45) [静态更新](../../../../raw/current/scripts/update.lua#L169-L184)

## 典型接入

### 从远端客户端发一条请求，在服务器看日志

在测试房间启用探针模组。服务器与远端客户端安装同一目录名、版本和代码的模组。`all_clients_require_mod` 让加入流程检查并临时启用这个模组。探针无需游戏资源。[[reference/api/modinfo/fields#运行端与用户配置|模组声明字段]]列有其他加载组合。[版本与字段读取](../../../../raw/current/scripts/mods.lua#L1-L6) [声明校验](../../../../raw/current/scripts/modindex.lua#L617-L657) [客户端版本检查](../../../../raw/current/scripts/networking.lua#L411-L431) [客户端临时启用](../../../../raw/current/scripts/networking.lua#L347-L355)

`modinfo.lua`

```lua
name = "API11 RPC Probe"
description = "Print a server log for a client RPC."
author = "Wiki example"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
all_clients_require_mod = true
```

`modmain.lua`

```lua
AddModRPCHandler("dst_wiki_api11_probe", "ping", function(player, message)
    if message == "ping" then
        print("API11 ping", player.userid, message)
    end
end)
```

等远端客户端的玩家进入世界后，在该客户端的控制台执行整行。有 Remote／Local 标签时，确认显示 **Local**，可按 `Ctrl` 切换。非管理员的 PC 客户端没有该标签，命令直接在本端执行。[标签与切换](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L86) [按键与执行分支](../../../../raw/current/scripts/screens/consolescreen.lua#L149-L175) [本地命令执行](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2202)

```lua
SendModRPCToServer(GetModRPC("dst_wiki_api11_probe", "ping"), "ping")
```

预期在服务器日志看到 `API11 ping`、该远端玩家的 `userid` 和 `ping`。若客户端查表或发送报错，先确认本端已加载声明与登记。若服务器没有探针日志，可先查 `Rate limiting RPCs`。若报命名空间或编号无效，再核对两端代码和登记顺序。把发送的最后一个参数改成 `"other"` 时，即使回调执行也会跳过打印。验证回调是否执行，以 `"ping"` 的日志为准。改用自己的命名空间时须同时修改登记和发送。测试结束后停用探针并重开测试会话，使两端重新加载模组。[查表与发送检查](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1919) [服务端错误分支](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1963) [按启用模组加载](../../../../raw/current/scripts/mods.lua#L457-L480)

## 常见陷阱与限制

- **只在主模拟登记，或按端增减同一命名空间中的登记项。** 客户端也需要本地登记，才能取得发送标识并通过发送前检查。两端都加载相同的登记逻辑，权限检查放入处理函数。[登记编号](../../../../raw/current/scripts/networkclientrpc.lua#L1869-L1884) [各端查表](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1934) [按名取得标识](../../../../raw/current/scripts/networkclientrpc.lua#L2003-L2005)
- **把本地 `ThePlayer` 随请求传入以指定发送者。** 网络层独立提供服务端回调的首参。发送接口的余参用于携带请求内容，经原生层成功传输的值从第二个回调参数起传入。服务端以实际发送者核验权限和目标状态。[发送参数](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1919) [队列分别转交发送者和数据](../../../../raw/current/scripts/networkclientrpc.lua#L1774-L1780) [原版收参](../../../../raw/current/scripts/networkclientrpc.lua#L1066-L1076)
- **把普通 Lua 表直接作为请求内容。** 原版同向的写字请求传目标实体和字符串文本，接收函数把它们接在发送玩家之后。原版的食谱通知提供了另一个方向的用例，发件处注释说明不能直接发送普通表，因此逐项展开材料，再由接收回调重组。设计模组载荷时可参考原版的逐项传参方式，并联机验证所用类型。模组 Lua 入口把余参交给独立的 `TheNet:SendModRPCToServer`，该原生入口对实体引用、普通表及中间 `nil` 的处理待核验。[原版写字发参](../../../../raw/current/scripts/components/writeable_replica.lua#L94-L101) [原版写字收参](../../../../raw/current/scripts/networkclientrpc.lua#L1066-L1076) [文本校验](../../../../raw/current/scripts/networkclientrpc.lua#L4-L13) [原版逐项发送](../../../../raw/current/scripts/components/cookbookupdater.lua#L23-L26) [原版重组](../../../../raw/current/scripts/networkclientrpc.lua#L1456-L1462) [模组原生入口](../../../../raw/current/scripts/networkclientrpc.lua#L1916-L1919)
- **入队计数达到上限。** 当前请求被丢弃。若该发送者尚无警告标记，模组收件分支打印 `Rate limiting RPCs from [MOD]`，附 `last one being ID` 和 `of namespace` 字段。内置 RPC 也写同一警告表。同一发送者计数扣到零时清除警告标记，之后再次超限还可打印。[内置警告](../../../../raw/current/scripts/networkclientrpc.lua#L1721-L1731) [模组警告](../../../../raw/current/scripts/networkclientrpc.lua#L1943-L1953) [扣到零时清理](../../../../raw/current/scripts/networkclientrpc.lua#L1766-L1772)
- **发送调用结束后便把操作当成已完成。** Lua 侧先排队，超限、发送者失效等情况会跳过处理。世界停用还会把全局发送函数换成空函数。需要确认结果时应观察服务端实际处理产生的结果。[入队门禁](../../../../raw/current/scripts/networkclientrpc.lua#L1931-L1963) [执行门禁](../../../../raw/current/scripts/networkclientrpc.lua#L1759-L1787) [世界停用](../../../../raw/current/scripts/gamelogic.lua#L690-L701) [停用发送](../../../../raw/current/scripts/networkclientrpc.lua#L2030-L2039)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的模组环境、登记和查表、发送和收件、入队与消费，以及探针的双端加载和本地发送路径。
- 待核验模组原生入口的载荷编码与支持类型、原生限流、`TheNet:CallRPC` 返回假值的含义、房主本机回环及无玩家对象时的具体网络触发条件。
- 游戏未运行。探针日志是按源码推导的预期结果。

另见 [[reference/api/network/mod-rpc-to-client|SendModRPCToClient 向客户端发送模组通知]]、[[reference/api/network/mod-rpc-to-shard|SendModRPCToShard 发送跨分片模组请求]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/network/index|网络 API 索引]]。
