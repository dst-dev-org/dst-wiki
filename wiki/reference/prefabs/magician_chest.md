---
title: "魔术师箱子与暗影共享储藏"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "通过建筑上的容器代理访问当前世界的十二格暗影共享储藏。货物由世界的主容器存档，拆掉入口后仍保留。"
aliases: ["magician_chest", "magician_chest_placer", "shadow_container", "魔术师箱子", "魔术箱", "麦斯威尔箱子", "暗影共享储藏", "口袋维度容器", "共享箱子拆除", "magician_chest_shadow", "magician_chest_shadow_resurrected", "梦魇魔术师箱子"]
tags: [prefab, building, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/magician_chest.lua", "prefabutil.lua", "recipes.lua", "prefabs/waxwell.lua", "components/container_proxy.lua", "components/container.lua", "prefabs/pocketdimensioncontainer_defs.lua", "prefabs/pocketdimensioncontainers.lua", "prefabs/world.lua", "worldentities.lua", "gamelogic.lua", "worldgen_main.lua", "containers.lua", "componentactions.lua", "actions.lua", "prefabs/chester.lua", "prefabs/hats.lua", "components/perishable.lua", "tuning.lua", "standardcomponents.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "entityscript.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 魔术师箱子与暗影共享储藏

## 快速判断

- 职责与适用：魔术师箱子是固定建筑，访问当前世界注册的 `shadow_container`。同一世界的魔术师箱子、暗影切斯特与魔术师高礼帽代理共用十二个储物格。[箱子绑定](../../../raw/current/scripts/prefabs/magician_chest.lua#L119-L120) [主容器定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L3-L7) [切斯特绑定](../../../raw/current/scripts/prefabs/chester.lua#L382-L383) [礼帽绑定](../../../raw/current/scripts/prefabs/hats.lua#L8285-L8295) [布局](../../../raw/current/scripts/containers.lua#L95-L122)
- 优先使用：要借鉴共享存储入口，参考 [[reference/components/container-proxy#关键接口]]。本体双端安装 `container_proxy`，主模拟绑定存储主实体。[安装与分端](../../../raw/current/scripts/prefabs/magician_chest.lua#L148-L168) [绑定时机](../../../raw/current/scripts/prefabs/magician_chest.lua#L187-L193)
- 重要副作用：锤拆处理箱体掉落并移除入口，库存仍由主实体持有。每个世界／分片分别注入其主容器。[拆除](../../../raw/current/scripts/prefabs/magician_chest.lua#L74-L82) [代理清理](../../../raw/current/scripts/components/container_proxy.lua#L32-L35) [世界实体注入](../../../raw/current/scripts/worldentities.lua#L1-L13)
- 修改边界：同一玩家切换共享入口时，先关闭旧入口的访问，再打开新入口。箱体开关动画按本入口的打开者计数，储物限制与存档落在主容器。[代理切换](../../../raw/current/scripts/components/container_proxy.lua#L83-L97) [新入口打开](../../../raw/current/scripts/components/container_proxy.lua#L110-L138) [主容器存档](../../../raw/current/scripts/components/container.lua#L979-L1003)

## 注册与构造

| 注册名 | 工厂与端 | 关键接线 |
|---|---|---|
| `magician_chest` | `fn` 创建带障碍碰撞和小地图图标的联网建筑，`container_proxy` 在 `SetPristine` 前安装。主模拟配置开关回调、锤拆与燃烧 | 配方要求制作者有 `shadowmagic`，麦斯威尔初始化时取得该标签。科技为 `TECH.NONE`，用 1 蛛丝、4 木板、9 噩梦燃料，最小间距 1.5。[工厂](../../../raw/current/scripts/prefabs/magician_chest.lua#L123-L178) [配方](../../../raw/current/scripts/recipes.lua#L295) [角色标签](../../../raw/current/scripts/prefabs/waxwell.lua#L259-L261) [注册](../../../raw/current/scripts/prefabs/magician_chest.lua#L198) |
| `magician_chest_placer` | 同厂 `MakePlacer` 使用箱体的 bank／build 和 `closed` 动画 | 本地放置预览。[调用](../../../raw/current/scripts/prefabs/magician_chest.lua#L198-L199) [helper](../../../raw/current/scripts/prefabutil.lua#L1-L31) |
| `shadow_container` | `pocketdimensioncontainer_defs.lua` 给出键 `shadow`，由 `pocketdimensioncontainers.lua` 循环调用 `MakeContainer` 注册。实体隐藏且不可睡眠，主模拟才添加供保存位置的 Transform、库存组件及世界索引。 | 隐藏库存加 `spoiler`，无独立简中 `STRINGS.NAMES` 键。「暗影共享储藏」是用途描述。[定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L1-L8) [构造与注册](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L25-L83) |

主体默认名称取 `STRINGS.NAMES.MAGICIAN_CHEST`，简中为“魔术师箱子”。[名称赋值](../../../raw/current/scripts/entityscript.lua#L840-L843) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347725-L347727)

## 关联机制导航

| 对象 | 接入与生效条件 | Wiki 或源码入口 |
|---|---|---|
| `container_proxy` 与 `container_opener` | 代理安装在可见箱体，业务开关与绑定在主模拟。新代理先让主容器关闭该玩家此前的访问，再打开并创建该玩家专用的 `container_opener`。本入口首人打开和末人关闭驱动本体动画与声音 | [[reference/components/container-proxy#关键接口]]。[双端安装](../../../raw/current/scripts/prefabs/magician_chest.lua#L148-L168) [切换监听](../../../raw/current/scripts/components/container_proxy.lua#L83-L97) [代理开关](../../../raw/current/scripts/components/container_proxy.lua#L110-L170) [箱体动作](../../../raw/current/scripts/prefabs/magician_chest.lua#L50-L70) |
| `shadow_container` 与共享入口 | 库存按世界登记，打开者计数决定客户端收到哪些数据。箱体、[[reference/prefabs/chester-hutch#切斯特的三形态|暗影切斯特]]和[[reference/prefabs/hats#两盏帽灯与一个技术实体|魔术师高礼帽会话代理]]都查 `shadow` | [暗影共享储藏](#暗影共享储藏) |
| `inspectable`、`lootdropper`、`workable` | 主模拟可检查，挂 `HAMMER` 与工作量 2，受击关本入口，完成掉本体物料、播放木质坍塌 | [[reference/components/inspectable]]、[[reference/components/lootdropper]]、[[reference/components/workable]]、[[reference/prefabs/collapse_big#注册与构造]]。[挂载](../../../raw/current/scripts/prefabs/magician_chest.lua#L165-L175) [回调](../../../raw/current/scripts/prefabs/magician_chest.lua#L74-L91) |
| `burnable`、`propagator`、`hauntable`、`lunarhailbuildup` | 主模拟使用小型建筑燃烧、中型传播、`HAUNT_TINY` 作祟值。带网络组件的主模拟实体经 `MakeSnowCovered` 安装月雹积累 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]、[[reference/components/lunarhailbuildup]]。[配置](../../../raw/current/scripts/prefabs/magician_chest.lua#L177-L185) [燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L166-L173) [雪与月雹](../../../raw/current/scripts/standardcomponents.lua#L850-L863) |
| 皮肤 | `magician_chest_shadow` 与 `magician_chest_shadow_resurrected` 都登记在 `magician_chest` 下，简中名均为“梦魇魔术师箱子”。复刻键通过 `build_name_override` 共用 `magician_chest_shadow` 外观 build。初始化经 `SetSkin`，共享库仍由主体工厂绑定到世界的 `shadow` 库。 | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7981-L8000) [宿主清单](../../../raw/current/scripts/prefabskins.lua#L1206-L1210) [初始化](../../../raw/current/scripts/prefabskin.lua#L334-L335) [公共入口](../../../raw/current/scripts/prefabskin.lua#L106-L111) [暗影库绑定](../../../raw/current/scripts/prefabs/magician_chest.lua#L119-L121) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404415-L404422) |

## 暗影共享储藏

- 出生前注入。建世界时和主模拟读取世界存档时，`AddWorldEntities` 按两种定义逐项检查存档实体表。缺少 `shadow_container` 的记录才补一条原点记录。构造时用 `TheWorld:SetPocketDimensionContainer("shadow", inst)` 登记，正常每个分片各一份。[[reference/prefabs/rabbitkinghorn#巢穴的共享储藏|巢穴储藏]] 使用同一工厂和另一个键。[注入](../../../raw/current/scripts/worldentities.lua#L1-L14) [建世界](../../../raw/current/scripts/worldgen_main.lua#L494-L497) [主模拟载入](../../../raw/current/scripts/gamelogic.lua#L517-L524) [登记及查询](../../../raw/current/scripts/prefabs/world.lua#L387-L392)
- 三类代理的接线。魔术师箱子运行中新造就绑定，读档走 `OnLoadPostPass`。切斯特变暗影时绑定并尝试把自己的库存搬进去，放不进的落在原地，读档由暗影状态的读档后回调补绑。魔术师高礼帽开始使用时才创建 `tophat_container`，该会话代理构造即绑定，停止使用时清掉本入口。[魔术师箱](../../../raw/current/scripts/prefabs/magician_chest.lua#L187-L193) [切斯特搬运](../../../raw/current/scripts/prefabs/chester.lua#L382-L431) [切斯特读档](../../../raw/current/scripts/prefabs/chester.lua#L565-L582) [帽子会话](../../../raw/current/scripts/prefabs/hats.lua#L906-L934) [代理构造](../../../raw/current/scripts/prefabs/hats.lua#L8277-L8298)
- 主实体的库存和同步。主模拟加 `container`，用三列四行布局和暗影面板，启用 `skipautoclose`；附加过滤拒绝 `irreplaceable`，也要通过组件的一般准入。物品按格写入主实体存档。初始和无人打开时，主实体把网络目标设为自身；一人打开时设为该玩家；两人或以上设为 `nil`，即取消这一目标限制，人数回落至一时再定向给剩下的打开者。[网络与组件](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L3-L22) [初始化](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L34-L67) [布局与过滤](../../../raw/current/scripts/containers.lua#L95-L122) [通用准入](../../../raw/current/scripts/components/container.lua#L269-L295) [按格存档](../../../raw/current/scripts/components/container.lua#L979-L1003)

## 典型接入

### 共享库在哪里，哪些玩家和物品能用

储物位置与主实体的准入见[暗影共享储藏](#暗影共享储藏)。

`shadowmagic` 是建造条件。普通翻找的候选要求 `container_proxy:CanBeOpened()`、本体未烧焦、操作者有库存组件且未骑乘。实际 `RUMMAGE` 再解析到主实体，检查容器限制与可见条件后委托代理。其他符合检查的角色也可访问该世界的同一个主容器。[配方](../../../raw/current/scripts/recipes.lua#L295) [动作候选](../../../raw/current/scripts/componentactions.lua#L308-L317) [角色限制](../../../raw/current/scripts/actions.lua#L1024-L1054) [主体解析](../../../raw/current/scripts/actions.lua#L1057-L1070) [实际动作](../../../raw/current/scripts/actions.lua#L1085-L1134)

### 货物如何存档，入口如何切换或关闭

库存由主实体的 `container` 按格保存有效且可持久化的物品，载入时重建并尝试放回原格。箱体记录的是燃烧中或已烧焦这一状态，读档时走烧焦回调，`OnLoadPostPass` 重新绑定世界主容器。运行中在 `POPULATING` 为假时构造的箱体立即绑定。[容器存档](../../../raw/current/scripts/components/container.lua#L979-L1003) [箱体存档](../../../raw/current/scripts/prefabs/magician_chest.lua#L107-L120) [绑定时机](../../../raw/current/scripts/prefabs/magician_chest.lua#L187-L193)

同一玩家换用共享入口时，新代理先向主容器发 `onopenother`。各代理的监听只请求关闭事件里的玩家。主容器移除该玩家的打开记录并发 `onclose`，旧代理收到后回收该玩家的 `container_opener`。新代理接着打开主容器并登记该玩家，其他玩家可以继续从各自入口访问。[监听与新入口](../../../raw/current/scripts/components/container_proxy.lua#L83-L97) [打开顺序](../../../raw/current/scripts/components/container_proxy.lua#L110-L138) [代理清理](../../../raw/current/scripts/components/container_proxy.lua#L142-L170) [主容器打开](../../../raw/current/scripts/components/container.lua#L617-L634) [主容器关闭](../../../raw/current/scripts/components/container.lua#L674-L719)

未烧焦的箱受锤击时，关闭通过这个箱打开的储物界面。锤完先熄灭仍在燃烧的箱体，结算本体掉落并移除，代理随本体清理本入口的开箱记录与绑定。建筑烧尽走通用烧焦路径，置 `burnt`、工作量置 1，普通翻找入口随标签失去候选资格。烧焦回调仅清理宿主自己的 `container`，箱体安装的是 `container_proxy`，共享物品仍归主实体保存。[锤击](../../../raw/current/scripts/prefabs/magician_chest.lua#L74-L91) [代理移除](../../../raw/current/scripts/components/container_proxy.lua#L32-L35) [关闭范围](../../../raw/current/scripts/components/container_proxy.lua#L142-L170) [烧焦处理](../../../raw/current/scripts/standardcomponents.lua#L52-L83) [候选](../../../raw/current/scripts/componentactions.lua#L308-L317)

## 常见陷阱与限制

- 每个代理指向所属世界的同一库存，增加本世界的箱子只增加访问点。到另一个分片时，代理查询的是该分片的世界索引。[注入](../../../raw/current/scripts/worldentities.lua#L1-L13) [查询](../../../raw/current/scripts/prefabs/world.lua#L387-L392) [箱体绑定](../../../raw/current/scripts/prefabs/magician_chest.lua#L119-L120)
- 暗影储藏中的腐败取主容器条件。主容器带 `spoiler` 和 `pocketdimension_container`，物品更新按世界温度，并乘地面腐败倍率 1.5，随后还会应用物品及环境条件。[标签](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L3-L7) [主容器构造](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L40-L49) [消费](../../../raw/current/scripts/components/perishable.lua#L127-L132) [后续条件](../../../raw/current/scripts/components/perishable.lua#L134-L155) [倍率](../../../raw/current/scripts/tuning.lua#L2093)

## 验证记录

- 源码审阅使用 Steam build `26797476`。复核暗影库注册、世界注入、三种入口、共享存档与同步，以及两条梦魇皮肤的归属、简中名和共用 build。箱体、预览、动作和拆除沿用旧版一致的 Lua 来源。
- 未覆盖多人交替切入口的 HUD 时序、已打开时燃烧的表现、皮肤资源内容、原版外的口袋容器扩展。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
