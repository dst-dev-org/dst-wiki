---
title: "盐盒（saltbox）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "九格储藏设施。常规准入检查新鲜度、cookable、部署与小生物标签及 health Replica，saltbox_valid 可绕过本设施的过滤。箱内物品的基础腐败速率取 0.25。"
aliases: ["saltbox", "saltbox_placer", "盐盒", "盐罐", "盐盒保鲜", "盐盒能放什么", "saltbox_valid", "saltbox_kitchen", "saltbox_nautical", "saltbox_shaker", "saltbox_victorian"]
tags: [prefab, building, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/saltbox.lua", "prefabutil.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "entityreplica.lua", "components/preserver.lua", "components/perishable.lua", "components/lootdropper.lua", "components/workable.lua", "standardcomponents.lua", "prefabs/spoiledfood.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 盐盒（saltbox）

## 快速判断

- 职责与适用。盐盒是九格储藏建筑。需要给特定物品开放盐盒准入时，查[物品过滤](#物品过滤)；需要调整腐败速率时，查[保鲜结算](#保鲜结算)。
- 优先使用。复用三乘三布局，单独定义物品测试；容器过滤与保鲜倍率分别在 `containers.lua`、盐盒工厂中接线。[过滤](../../../raw/current/scripts/containers.lua#L1047-L1055)、[工厂](../../../raw/current/scripts/prefabs/saltbox.lua#L78-L87)
- 重要副作用。锤击工作回调先卸货、关箱；工作耗尽后，完成回调再结算配方返料、播金属坍塌特效并移除盐盒。[执行顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[盐盒回调](../../../raw/current/scripts/prefabs/saltbox.lua#L24-L38)、[返料入口](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)
- 修改边界。外观、`saltbox`／`structure` 标签和雪层预置在客户端分界前设置。主模拟挂容器、保鲜与拆除组件。放置预览使用独立工厂。[公共和主模拟构造](../../../raw/current/scripts/prefabs/saltbox.lua#L46-L100)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `saltbox` | `fn` 建联网实体、初始闭箱和图标，`SetPristine` 后由主模拟安装容器及各项回调。 | 原版配方要求 `TECH.SCIENCE_TWO`，用 10 盐晶、1 蓝宝石、1 石砖。配方最小间距为 1.5，本体设智能放置半径 0.75。[注册](../../../raw/current/scripts/prefabs/saltbox.lua#L105-L106)、[构造](../../../raw/current/scripts/prefabs/saltbox.lua#L46-L100)、[配方](../../../raw/current/scripts/recipes.lua#L564) |
| `saltbox_placer` | `MakePlacer` 返回非联网的闭箱预览，加 `placer` 组件。 | 配方按此注册取预览。[工厂调用](../../../raw/current/scripts/prefabs/saltbox.lua#L106)、[预览实现](../../../raw/current/scripts/prefabutil.lua#L1-L32) |

简中名“盐盒”对应 `STRINGS.NAMES.SALTBOX`。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L351710-L351712)

### 盐盒皮肤

Steam build `26797476` 的四款皮肤都绑定 `saltbox`：`saltbox_kitchen` 魅力盐罐、`saltbox_nautical` 海水盐盒、`saltbox_shaker` 盐罐、`saltbox_victorian` 维多利亚盐罐。注册字段中，魅力盐罐和维多利亚盐罐的 `rarity` 为 `Elegant`、`rarity_modifier` 为 `Woven`，海水盐盒和盐罐的 `rarity` 为 `Loyal`。盐盒回调在主模拟本体或 placer 上应用皮肤 build，清除时恢复 `saltbox`，九格的界面仍用 `ui_chest_3x3`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11274-L11314) [清单](../../../raw/current/scripts/prefabskins.lua#L1717-L1723) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410595-L410612) [换皮](../../../raw/current/scripts/prefabskin.lua#L1672-L1673) [共用回调](../../../raw/current/scripts/prefabskin.lua#L106-L134) [资源](../../../raw/current/scripts/prefabs/saltbox.lua#L3-L7)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 生效条件 | Wiki／源码入口 |
|---|---|---|---|
| `container`／Replica | `WidgetSetup("saltbox")` 共享布局及物品过滤，跳过容器默认开关声。首次打开和最后关箱回调播放盐盒自身的动画和声效。 | 主模拟装组件，Replica 也读同一布局。 | [[reference/components/container#新容器的客户端布局]]；[挂载](../../../raw/current/scripts/prefabs/saltbox.lua#L78-L84)、[同步设置](../../../raw/current/scripts/components/container.lua#L86-L97)、[回调](../../../raw/current/scripts/prefabs/saltbox.lua#L14-L22)、[初次开箱](../../../raw/current/scripts/components/container.lua#L656-L659)、[最后关箱](../../../raw/current/scripts/components/container.lua#L711-L712) |
| `preserver`／`perishable` | 盐盒设置腐败倍率，物品的 `perishable` 向直接持有者查询。 | 主模拟，随物品的当前直接持有者而变。 | [[reference/components/preserver#关键接口]]；[配置](../../../raw/current/scripts/prefabs/saltbox.lua#L86-L87)、[消费](../../../raw/current/scripts/components/perishable.lua#L63-L68) |
| `inspectable`、`lootdropper`、`workable` | 提供检视与锤击，初始工作量为 2。锤完生成用金属材质音效的 `collapse_small`。 | 主模拟，卸货与拆毕分属两个回调。 | [[reference/components/workable#关键接口]]、[[reference/prefabs/collapse_big#注册与构造|建筑倒塌特效]]；[挂载](../../../raw/current/scripts/prefabs/saltbox.lua#L78-L94)、[拆除回调](../../../raw/current/scripts/prefabs/saltbox.lua#L24-L38) |
| `lunarhailbuildup`、`hauntable` | 雪层 helper 间接挂月雹积累，盐盒选小档。作祟 helper 安装返回 `false` 的空回调，不掉物也不锤击。 | 主模拟，月雹挂载要求实体带 Network。 | [[reference/components/lunarhailbuildup#让建筑参与月雹堆积与清理]]；[调用](../../../raw/current/scripts/prefabs/saltbox.lua#L96-L100)、[雪层](../../../raw/current/scripts/standardcomponents.lua#L843-L862)、[月雹档位](../../../raw/current/scripts/standardcomponents.lua#L895-L913)、[空回调](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1368-L1372) |
| 资源 | 默认 bank／build 为 `saltbox`，盐盒专用换皮回调没有生成皮肤 FX 的分支。 | 见[盐盒皮肤](#盐盒皮肤)。 | [盐盒皮肤 init／clear](../../../raw/current/scripts/prefabskin.lua#L1672-L1673)、[共用换装](../../../raw/current/scripts/prefabskin.lua#L106-L134) |

## 物品过滤

`params.saltbox` 复制冰箱的九格布局，然后替换 `itemtestfn`。常规路径要求四项同时成立。物品有 `fresh`、`stale`、`spoiled` 三个标签中的至少一个，有 `cookable`，无 `deployable` 或 `smallcreature` 标签，且 `item.replica.health == nil`。末尾的 `or item:HasTag("saltbox_valid")` 是另一条允许分支。腐烂物即使带可部署肥料的标签，也能凭 `saltbox_valid` 通过此过滤。[九格布局](../../../raw/current/scripts/containers.lua#L1000-L1017)、[盐盒测试](../../../raw/current/scripts/containers.lua#L1047-L1055)、[health Replica 注册](../../../raw/current/scripts/entityreplica.lua#L14)、[腐烂物初始化](../../../raw/current/scripts/prefabs/spoiledfood.lua#L89-L94)；[[reference/prefabs/spoiled-food#注册与构造|腐烂物与变质的鱼]]

组件和 Replica 各自先做通用准入检查，例如物品是否允许放入容器、槽序号是否有效。扩展盐盒过滤时应同步两端可见的物品标签，且继续遵守通用准入。冰箱的 `icebox_valid`、`inventoryitemtemperature` 白名单留在[[reference/prefabs/icebox#哪些物品能放进冰箱|冰箱过滤]]。[主模拟准入](../../../raw/current/scripts/components/container.lua#L269-L295)、[Replica 准入](../../../raw/current/scripts/components/container_replica.lua#L340-L373)、[冰箱白名单](../../../raw/current/scripts/containers.lua#L1019-L1022)

## 保鲜结算

主模拟盐盒把 `TUNING.PERISH_SALTBOX_MULT`（0.25）写给 `preserver`。物品的 `perishable` 到更新时读取直属容器的倍率，再计算潮湿、环境温度和本地／全局修正，按 `dt` 扣减腐败剩余时间。0.25 是容器提供的基础速率，实际腐败受后续修正影响。盐晶只出现在建筑配方，持续保鲜没有投料步骤；手动用盐晶恢复新鲜度见[[reference/prefabs/saltrock#保鲜口径|盐晶]]。[倍率](../../../raw/current/scripts/tuning.lua#L2089-L2091)、[组件返回值](../../../raw/current/scripts/components/preserver.lua#L8-L14)、[选择倍率](../../../raw/current/scripts/components/perishable.lua#L63-L68)、[环境修正与扣减](../../../raw/current/scripts/components/perishable.lua#L134-L154)、[扣时](../../../raw/current/scripts/components/perishable.lua#L190-L196)、[盐盒保鲜挂载](../../../raw/current/scripts/prefabs/saltbox.lua#L78-L87)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。AddHauntableDropItemOrWork 设置小冷却并覆盖原回调。空回调返回假，不掉物也不推进拆除。仅静态核对，未实机测试。
- 2026-11-21，Steam build 26474873，核验了主体与预览的实际注册、简中名、两端准入、腐败消费、皮肤换装、开关与锤拆顺序。
- Steam build `26797476` 定向核对四个皮肤的注册、简中键、主模拟及预览换皮。
- 未运行游戏。未实测多人界面、各皮肤资源表现和逐物品的环境腐败组合。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
