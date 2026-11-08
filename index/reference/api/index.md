---
title: API索引
created: 2026-10-10
updated: 2026-12-03
type: index
tags: [overview]
---

# API

按公共接入点收录模组声明格式、注册／Hook、公共函数、事件、网络、常量与引擎接口；组件自身接口留组件页。多页主题归同一目录，按需建立；稳定接口白名单尚未建立。

| 主题入口 | 需求范围 | 当前内容 |
|---|---|---|
| [[index/reference/api/modinfo/index|modinfo]] | 元信息、配置与游戏模式声明 | 字段清单／配置与名称／模式；源码审阅 |
| [[index/reference/api/hooks/index|Hook API]] | 接入已有实体的初始化与决策逻辑 | 命名及批量 Prefab、玩家初始化、组件挂载、Brain 实例启动 |
| [[index/reference/api/loading/index|模组加载与初始化]] | 选择加载入口和初始化时机 | 脚本导入、入口环境、启动及世界初始化回调 |
| [[index/reference/api/recipes/index|制作配方 API]] | 注册配方并组织制作栏 | 制作与角色配方、拆解返料、制作栏分类、配方 Hook |
| [[index/reference/api/cooking/index|烹饪 API]] | 让食材和料理参与烹饪 | 食材登记、投料过滤、料理选择与成品收取 |
| [[index/reference/api/actions/index|交互动作 API]] | 为对象提供交互动作并接入状态图 | 动作定义、候选收集、两端可见性、状态图处理器与定义扩展 |
| [[index/reference/api/network/index|网络 API]] | 登记组件 replica 并传递模组请求 | 组件 replica、客户端与服务器双向 RPC、分片间 RPC |
| [[index/reference/api/worldgen/index|世界生成 API]] | 为新世界登记生成内容 | 房间、任务、任务集、世界预设与起点 |
| [[index/reference/api/ui/index|界面 API]] | 修改已有界面类和接入 HUD | 类构造 Hook、全局类选择与 HUD 焦点 |
| [[index/reference/api/characters/index|选角 API]] | 注册模组可选角色 | 角色名单、大厅选择和服务端校验 |
| [[index/reference/api/assets/index|Prefab 与资源声明 API]] | 声明待加载的 Prefab 和资源、接入图标 | Prefab 文件、资源加载、地图与物品栏图集 |

返回 [[index/reference/index|机制与接口参考]]。
