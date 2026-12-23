---
title: SendModRPCToClient 向客户端发送模组通知
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 服务器与客户端在同一命名空间按相同顺序登记，客户端回调不附加发送者，模组单用户目标的参数位置可参照内置接口试验。
aliases: [AddClientModRPCHandler, GetClientModRPC, GetClientModRPCHandler, SendModRPCToClient, 服务器发通知给客户端, 服务端到客户端模组 RPC, 指定玩家接收模组 RPC, 模组 RPC 广播]
tags: [modding, network, callback, server-client]
dst_build: "steam-buildid:27519578"
sources: [main.lua, mods.lua, modutil.lua, modindex.lua, networkclientrpc.lua, networking.lua, shardnetworking.lua, update.lua, consolecommands.lua, components/cookbookupdater.lua, components/shard_charlieinfo.lua, prefabs/scrapbook_page.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# SendModRPCToClient 向客户端发送模组通知

## 快速判断

- 服务器要通知远端玩家时，在双方的 `modmain.lua` 用 `AddClientModRPCHandler` 按相同顺序登记同一命名空间下的处理器。服务器通过 `GetClientModRPC` 取得标识，再调用 `SendModRPCToClient`。[登记](../../../../raw/current/scripts/networkclientrpc.lua#L1886-L1899) [发送包装](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924) [按名查询](../../../../raw/current/scripts/networkclientrpc.lua#L2007-L2009)
- 客户端用命名空间和编号找到回调并入队。消费队列时只把函数和消息数据交给 `TheNet:CallClientRPC`，回调按有效载荷声明参数，如 `function(message)`。Lua 分发不附加发送者或目标玩家。反方向的请求见 [[reference/api/network/mod-rpc-to-server|SendModRPCToServer 发送客户端模组请求]]。[客户端模组收件](../../../../raw/current/scripts/networkclientrpc.lua#L1965-L1976) [消费队列](../../../../raw/current/scripts/networkclientrpc.lua#L1789-L1806)
- 内置目标受发起分片限制。模组入口的单用户参数、用户列表、广播范围和房主本机回环由原生层处理，需在联机环境验证。[内置目标约定](../../../../raw/current/scripts/networkclientrpc.lua#L1676-L1685) [模组原生调用边界](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924)

## 关键接口

游戏主脚本先加载 `networkclientrpc.lua`，再加载模组。`modutil.lua` 将三件套注入模组环境，`modmain.lua` 可以直接调用。实际世界生成环境在注入前返回，运行时加载器在世界生成时也跳过 `modmain.lua`。菜单前端走 `modservercreationmain.lua` 和 `modworldgenmain.lua` 的临时加载路径。是否注入这三件套仍由 `isworldgen` 决定，运行时登记放在两端的 `modmain.lua`。[主脚本加载网络定义](../../../../raw/current/scripts/main.lua#L233-L238) [加载模组](../../../../raw/current/scripts/main.lua#L389-L402) [模组环境注入](../../../../raw/current/scripts/mods.lua#L289-L319) [注入门禁](../../../../raw/current/scripts/modutil.lua#L430-L439) [前端路径](../../../../raw/current/scripts/mods.lua#L384-L406) [运行时路径](../../../../raw/current/scripts/mods.lua#L539-L546)

| 接口 | 参数、返回与作用 |
|---|---|
| `AddClientModRPCHandler(namespace, name, fn)` | 用字符串命名空间和名称登记函数，无返回值。两级键按小写查表。函数追加到该命名空间的客户端处理器列表，追加后的序号成为 `id`。同名再登记会更新名称映射并保留旧编号的函数。可用两端一致的 `modname` 作命名空间。[模组环境入口](../../../../raw/current/scripts/modutil.lua#L862-L865) [模组名](../../../../raw/current/scripts/mods.lua#L288-L292) [键规则与专用表](../../../../raw/current/scripts/networkclientrpc.lua#L1839-L1867) [追加与编号](../../../../raw/current/scripts/networkclientrpc.lua#L1886-L1899) |
| `GetClientModRPC(namespace, name)` | 返回本端登记的标识表，含 `namespace` 和 `id`，交给发送函数。已有命名空间缺名称时返回 `nil`，缺命名空间时索引报错。`CLIENT_MOD_RPC` 是同表的旧入口。[按名查询与兼容入口](../../../../raw/current/scripts/modutil.lua#L902-L913) [查询标识](../../../../raw/current/scripts/networkclientrpc.lua#L2007-L2009) |
| `GetClientModRPCHandler(namespace, name)` | 返回本端已登记的处理函数。缺命名空间时索引该命名空间的表会报错，缺名称时取标识表的 `.id` 会报错。可在 `modmain.lua` 直接调用。[模组环境入口](../../../../raw/current/scripts/modutil.lua#L877-L880) [查询函数](../../../../raw/current/scripts/networkclientrpc.lua#L1995-L1997) |
| `SendModRPCToClient(id_table, ...)` | 由服务器调用。包装器断言本端有该命名空间和编号的回调，再把命名空间、编号和全部余参原样传给 `TheNet:SendModRPCToClient`。Lua 包装器无返回值，也不检查发送端或解析目标参数。单用户目标在余参中的位置见下文探针。[模组环境入口](../../../../raw/current/scripts/modutil.lua#L892-L895) [发送检查与透传](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924) |

### 目标用户与分片范围

同方向的内置 `SendRPCToClient(code, ...)` 注释约定第一个余参为目标 `users`。单个 `userid` 指定一位用户，用户 ID 列表指定多位用户，显式 `nil` 选择发起分片上已连接的客户端。指定单人或列表时，目标也须连接发起调用的分片。原版食谱更新从专服或远端玩家的主模拟发给 `self.inst.userid`。查理战败记录传 `nil`。主分片收到 `master_charlieinfoupdate` 且 `data.isdefeated` 为真时，向本分片广播。次级分片处理 `ischarliedefeateddirty` 时，读到同步标记为真才向本分片广播。[内置目标参数注释](../../../../raw/current/scripts/networkclientrpc.lua#L1676-L1685) [单用户发送](../../../../raw/current/scripts/components/cookbookupdater.lua#L16-L27) [主分片事件入口](../../../../raw/current/scripts/shardnetworking.lua#L309-L315) [分片发送条件](../../../../raw/current/scripts/components/shard_charlieinfo.lua#L30-L47) [分片订阅](../../../../raw/current/scripts/components/shard_charlieinfo.lua#L53-L58)

下文按内置用法把 `userid` 字符串放在模组调用的第一个余参，随后放消息。模组 Lua 包装器会透传这两个值。原生入口是否把第一个余参用于定向，需要实际联机验证。[内置目标约定](../../../../raw/current/scripts/networkclientrpc.lua#L1676-L1685) [模组原生调用边界](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924)

原版调用的载荷示例包括字符串 `"charlie_defeated"` 和图鉴页实体引用 `inst`。食谱更新的原版注释说明普通表不能直接作为 RPC 载荷，因此将材料表用 `unpack(ingredients)` 逐项送出，接收端用 `{...}` 重组。这里的材料表是消息内容，`users` 名单则是内置接口注释中的目标参数。模组入口的原生载荷处理仍需核验。[字符串消息](../../../../raw/current/scripts/components/shard_charlieinfo.lua#L30-L32) [实体发送](../../../../raw/current/scripts/prefabs/scrapbook_page.lua#L42-L52) [实体接收](../../../../raw/current/scripts/networkclientrpc.lua#L1547-L1549) [原版展开材料](../../../../raw/current/scripts/components/cookbookupdater.lua#L23-L26) [原版重组](../../../../raw/current/scripts/networkclientrpc.lua#L1456-L1462)

## 关键流程

1. **本端编号、对端解释。** 服务器发送本端登记的命名空间和编号，客户端按自己的表找处理器。两端在同一命名空间里增减登记项或改变顺序，即使都查得到编号，也可能执行不同的函数。发送端需要登记才能通过断言，接收端需要登记才能入队。[登记编号](../../../../raw/current/scripts/networkclientrpc.lua#L1886-L1899) [本端断言](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924) [对端查表](../../../../raw/current/scripts/networkclientrpc.lua#L1965-L1976)
2. **查表后入队。** `HandleClientModRPC(tick, namespace, code, data)` 在命名空间或编号无效时分别打印 `Invalid RPC namespace` 或 `Invalid RPC code`。Lua 的这条入队路径没有按发送者计数的限流判断。内置 `HandleClientRPC` 在查表前检查 `ThePlayer`。模组收件函数与共享客户端队列都没有这项检查。回调确需本地玩家时，在回调内读取并检查 `GLOBAL.ThePlayer`，例如确认玩家和所需 HUD 已创建。[服务器方向的限流](../../../../raw/current/scripts/networkclientrpc.lua#L1943-L1952) [内置收件门禁](../../../../raw/current/scripts/networkclientrpc.lua#L1740-L1748) [模组收件条件](../../../../raw/current/scripts/networkclientrpc.lua#L1965-L1976) [消费队列](../../../../raw/current/scripts/networkclientrpc.lua#L1789-L1806)
3. **更新时处理消息。** `WallUpdate` 调用 `HandleRPCQueue`。客户端时间线为空或等于该项 `tick` 时，调用 `TheNet:CallClientRPC(fn, data)`。返回真时才把时间线更新为该项的 `tick`。返回假时该项也不回队，原生返回假的具体含义待核实。时间线非空且与 `tick` 不同的项留待处理。`StaticUpdate` 调用 `TickRPCQueue` 清空时间线。[更新入口](../../../../raw/current/scripts/update.lua#L32-L43) [执行与延期](../../../../raw/current/scripts/networkclientrpc.lua#L1789-L1806) [清理时间线](../../../../raw/current/scripts/networkclientrpc.lua#L1833-L1837) [静态更新](../../../../raw/current/scripts/update.lua#L169-L184)

## 典型接入

### 从专服尝试定向通知，在同一分片的远端客户端查看载荷

专服和远端客户端安装同一目录名、同一版本、同一代码的探针模组。在测试专服启用，再让目标玩家加入并进入将执行命令的分片。`all_clients_require_mod` 使加入流程检查并临时启用客户端的这份模组。将下列两个文件放在模组根目录，探针不需要资源。[API 版本](../../../../raw/current/scripts/mods.lua#L1-L6) [声明校验](../../../../raw/current/scripts/modindex.lua#L617-L657) [客户端版本检查](../../../../raw/current/scripts/networking.lua#L411-L431) [临时启用](../../../../raw/current/scripts/networking.lua#L347-L355) [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]。

`modinfo.lua`

```lua
name = "API11 Client RPC Probe"
description = "Print a client log for a server notification."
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
AddClientModRPCHandler("dst_wiki_api11_client_probe", "notice", function(...)
    print("API11 client notice", GLOBAL.select("#", ...), ...)
end)
```

两端加载 `modmain.lua` 时各登记一次。回调每次执行都打印收到的参数数量及内容，模组环境提供 `print`，`select` 经 `GLOBAL` 读取。等玩家进入世界，在发件分片的服务器控制台执行 `c_listallplayers()`，从对应玩家那行的括号中抄取 `userid`。在同一个服务器控制台执行下面的探针命令，把 `KU_REPLACE_ME` 换成该用户 ID 字符串。[模组环境的 `print`](../../../../raw/current/scripts/mods.lua#L258-L275) [访问游戏全局](../../../../raw/current/scripts/mods.lua#L288-L292) [分片玩家列表](../../../../raw/current/scripts/consolecommands.lua#L290-L295) [全局接口](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924) [全局查询](../../../../raw/current/scripts/networkclientrpc.lua#L2007-L2009)

```lua
SendModRPCToClient(GetClientModRPC("dst_wiki_api11_client_probe", "notice"), "KU_REPLACE_ME", "notice")
```

在目标远端玩家本机的客户端日志中查找 `API11 client notice`。若后面是 `1 notice`，表示该客户端回调执行且只收到消息。若是 `2 <userid> notice`，表示这次回调也收到用户 ID 字符串，作为首个载荷值。两种结果都以本次实际收件为准，单条日志无法确认其它客户端是否也收到。若服务器报查表错误，先确认发件分片加载探针。若客户端报告无效命名空间或编号，核对两端代码及登记顺序。若没有探针日志，先核对用户 ID、分片和两端模组加载，再复测。测试结束后停用探针并重开测试会话。[发送前检查](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924) [入队与错误分支](../../../../raw/current/scripts/networkclientrpc.lua#L1965-L1976) [按启用模组加载](../../../../raw/current/scripts/mods.lua#L457-L480)

## 常见陷阱与限制

- **登记时用服务器条件把客户端排除。** 客户端缺少登记就无法定位回调。两端保留相同的登记代码，在服务端游戏逻辑中决定何时发送，客户端回调读取自己的本地状态。[两端按编号查表](../../../../raw/current/scripts/networkclientrpc.lua#L1886-L1899) [接收端查表](../../../../raw/current/scripts/networkclientrpc.lua#L1965-L1976)
- **把玩家实体写在用户参数位置，或默认房主会收到回环。** 原版图鉴页的远端分支传 `doer.userid` 作为目标，图鉴页实体另作载荷。本机房主走直接调用。模组可参考同一分流，并以接收端的实际处理结果确认生效。[原版远端和本地分流](../../../../raw/current/scripts/prefabs/scrapbook_page.lua#L42-L54) [模组发送接口](../../../../raw/current/scripts/networkclientrpc.lua#L1921-L1924)

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的注入、登记、查询、发送、客户端收件和队列，以及原版单用户与分片广播调用、探针的加载和执行入口。
- 待核验模组原生入口对单用户目标、列表和显式 `nil` 的解析，以及实际广播接收集合、房主回环、有效载荷支持类型（含中间 `nil`、嵌套表）、`CallClientRPC` 返回假的含义、本地玩家尚未建立时原生层是否交付给 Lua。
- 游戏未运行。探针说明列出用于核对参数位置的日志判据。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/network/index|网络 API 索引]]。
