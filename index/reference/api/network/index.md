---
title: 网络 API 索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# 网络 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/network/add-replicable-component|AddReplicableComponent 组件 replica 登记]] | 在服务端与客户端登记同名组件，让持有该组件的网络实体可经实例标签与本端 replica 查询，并排查值未同步。 | AddReplicableComponent、注册自定义组件副本、让组件在客户端有可查询的 replica、客户端 replica 为 nil / active |
| [[reference/api/network/mod-rpc-to-server|SendModRPCToServer 发送客户端模组请求]] | 在同一命名空间内保持客户端与服务器的 RPC 登记顺序一致，由服务器将网络层提供的发送方与客户端的请求参数交给回调。 | AddModRPCHandler、GetModRPC、SendModRPCToServer、客户端发请求给服务器、服务端获取 RPC 发送玩家、模组 RPC 回调没触发 / active |
| [[reference/api/network/mod-rpc-to-client|SendModRPCToClient 向客户端发送模组通知]] | 服务器与客户端在同一命名空间按相同顺序登记，客户端回调不附加发送者，模组单用户目标的参数位置可参照内置接口试验。 | AddClientModRPCHandler、GetClientModRPC、GetClientModRPCHandler、SendModRPCToClient、服务器发通知给客户端、服务端到客户端模组 RPC、指定玩家接收模组 RPC、模组 RPC 广播 / active |
| [[reference/api/network/mod-rpc-to-shard|SendModRPCToShard 发送跨分片模组请求]] | 在发送分片与目标分片以相同顺序登记同一命名空间下的 RPC，由目标分片的回调取得来源分片与请求载荷。 | AddShardModRPCHandler、GetShardModRPC、GetShardModRPCHandler、SendModRPCToShard、分片间模组 RPC、地面和洞穴互发请求、跨分片 RPC 回调的来源分片、分片 RPC 同帧自发自收 / active |

返回 [[index/reference/api/index|API]]。
