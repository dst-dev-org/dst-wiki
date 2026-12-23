---
title: "虫洞"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "普通虫洞的世界生成配对、读档、玩家跳入与投物、失败回退和薇诺娜的地图临时出口。另查生病的虫洞的成对布局、使用次数与退场。"
aliases: ["wormhole", "虫洞", "虫洞配对", "普通虫洞", "虫洞传送", "虫洞理智", "虫洞吐出", "虫洞投物", "虫洞无目标", "wormhole_limited_1", "生病的虫洞", "限次虫洞", "一次性虫洞", "WormholeOneShot", "wormhole_claw", "wormhole_fantasy", "wormhole_gothic", "wormhole_lureplant", "wormhole_spider", "wormhole_worm", "利齿虫洞", "黏滑虫洞", "茄科虫洞", "食人花虫洞", "巨蛛虫洞", "发光浆果丛"]
tags: [prefab, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wormhole.lua", "stategraphs/SGwormhole.lua", "map/network.lua", "map/locations.lua", "gamelogic.lua", "mainfunctions.lua", "components/teleporter.lua", "components/trader.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/wormhole_limited.lua", "stategraphs/SGwormhole_limited.lua", "prefablist.lua", "prefabs/world.lua", "entityscript.lua", "map/forest_map.lua", "map/layouts.lua", "map/static_layouts/wormhole_oneshot.lua", "map/static_layouts/sanity_wormhole_oneshot.lua", "map/object_layout.lua", "map/graphnode.lua", "map/rooms/forest/blockers.lua", "map/tasks/forest.lua", "map/tasksets/forest.lua", "map/level.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/reskin_tool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 虫洞

## 快速判断

- 普通虫洞传往同一分片的配对出口。世界生成记录两端互指，加载时用存档 ID 解析目标。地表与洞穴之间的迁移另见 [[reference/prefabs/cave-passages#入口与出口的跨分片配对]]。[地图位置设置](../../../raw/current/scripts/map/locations.lua#L7-L13)、[配对](../../../raw/current/scripts/map/network.lua#L909-L928)、[目标还原](../../../raw/current/scripts/components/teleporter.lua#L410-L417)
- 玩家走 `JUMPIN`，默认消耗 15 理智。给物走 `trader`，收下先落地再尝试传送。入口预检失败和已经跳入后的失败回退见[失败与退回](#失败与退回)。[人物动作](../../../raw/current/scripts/actions.lua#L2983-L2995)、[理智](../../../raw/current/scripts/prefabs/wormhole.lua#L32-L52)、[常量](../../../raw/current/scripts/tuning.lua#L2045)、[给物回调](../../../raw/current/scripts/prefabs/wormhole.lua#L73-L76)
- 生病的虫洞沿用同分片传送。工厂初始一次玩家用量。旧布局的配对记录缺少次数字段，载入时会把次数设为 0，绑定出口后仍可用。两端退场的触发条件见[限次病态虫洞](#限次病态虫洞)。[次数初始化和读档](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L9-L15)、[工厂产出](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L155-L190)、[活动门槛](../../../raw/current/scripts/components/teleporter.lua#L43-L53)

## 注册与构造

`wormhole` 简中名为「虫洞」。工厂先建联网实体与用于缓冲动作的无碰撞物理体，在公共端加 `wormhole`、`trader`、`alltrader` 等标签，主模拟挂 `SGwormhole`、接近检测、传送组件和给物处理，后者保留接受的物品。[注册](../../../raw/current/scripts/prefabs/wormhole.lua#L189)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L355275-L355277)、[公共构造](../../../raw/current/scripts/prefabs/wormhole.lua#L115-L150)、[主模拟](../../../raw/current/scripts/prefabs/wormhole.lua#L152-L175)

### 普通虫洞的外观与地图图标

| 注册 | 简中名 |
|---|---|
| `wormhole_claw` | 利齿虫洞 |
| `wormhole_fantasy` | 黏滑虫洞 |
| `wormhole_gothic` | 茄科虫洞 |
| `wormhole_lureplant` | 食人花虫洞 |
| `wormhole_spider` | 巨蛛虫洞 |
| `wormhole_worm` | 发光浆果丛 |

六项的 `base_prefab` 都是普通虫洞 `wormhole`，`type = "item"`。皮肤初始化替换 build，并把本体的小地图图标换成 `build_name .. ".png"`；清除时恢复 `teleporter_worm_build` 和 `wormhole.png`。简中「发光浆果丛」来自 `wormhole_worm` 的精确皮肤键，对应宿主仍是虫洞。生病的虫洞使用独立注册 `wormhole_limited_1`。[皮肤声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20184-L20247) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L2850-L2858) [精确简中键](../../../raw/current/scripts/languages/chinese_s.po#L414485-L414512) [换皮回调](../../../raw/current/scripts/prefabskin.lua#L1839-L1845) [本体图标](../../../raw/current/scripts/prefabs/wormhole.lua#L115-L133) [限次宿主注册](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L187-L190)

清洁扫把为普通虫洞请求换肤时，先调用本端的 `ReskinEntity`。若本端的 `teleporter.targetTeleporter` 有值，再用同一个 `cached_skin` 和操作者 `userid` 向目标实体请求换肤。[扫把换肤](../../../raw/current/scripts/prefabs/reskin_tool.lua#L252-L268)

## 世界生成配对与读档

- 地表位置配置把 `wormhole_prefab` 设为 `wormhole`。地图生成在标记替换阶段成对处理两处位置，给两端不同 ID，并各自写 `data.teleporter.target` 指向对端 ID。跨岛额外配对也写成同样的互指记录。[位置配置](../../../raw/current/scripts/map/locations.lua#L7-L13)、[生成步骤](../../../raw/current/scripts/map/network.lua#L770-L776)、[标记配对](../../../raw/current/scripts/map/network.lua#L901-L928)、[额外位置配对](../../../raw/current/scripts/map/network.lua#L972-L989)
- 载入先按存档 ID 建立实体表，随后 `LoadPostPass` 用目标 ID 查对端并确认其有 `teleporter` 组件，才绑定目标。普通读档时，`teleporter` 把已有出口的 GUID 写入存档与引用表。工厂本身只挂组件，配对从记录中来。[建表](../../../raw/current/scripts/mainfunctions.lua#L485-L491)、[加载轮次](../../../raw/current/scripts/gamelogic.lua#L613-L629)、[保存出口](../../../raw/current/scripts/components/teleporter.lua#L373-L396)、[还原目标](../../../raw/current/scripts/components/teleporter.lua#L410-L417)
- `teleporter` 的活动判定基于启用状态与配置的出口。普通虫洞的分支用同分片目标，组件活动时加 `teleporter` 标签，供动作选择。玩家接近时，活动的虫洞才进入开口动画，远离时非忙碌才尝试合口。接近检测的进、出阈值分别配置为 4、5。[活动与标签](../../../raw/current/scripts/components/teleporter.lua#L1-L7)、[活动与忙碌](../../../raw/current/scripts/components/teleporter.lua#L43-L53)、[开合回调](../../../raw/current/scripts/prefabs/wormhole.lua#L61-L71)、[接近与接线](../../../raw/current/scripts/prefabs/wormhole.lua#L158-L168)、[虫洞状态机](../../../raw/current/scripts/stategraphs/SGwormhole.lua#L13-L79)

## 跳入与抵达

1. 普通虫洞带 `teleporter` 标签时给出 `JUMPIN` 候选。人在 `jumpin_pre` 时执行动作，确认目标有活动的传送组件后进入 `jumpin`，并在入口登记即将传送者。角色跳入动画结束时，先解除登记，再调入口的 `Activate`。[候选](../../../raw/current/scripts/componentactions.lua#L887-L897)、[前置动作](../../../raw/current/scripts/actions.lua#L2983-L2995)、[登记](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15700-L15716)、[执行时点](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15816-L15838)
2. 原版虫洞的激活回调在玩家身上扣 `SANITY_MED=15` 理智，前提是有理智组件、无 `nowormholesanityloss` 标签且入口未设 `disable_sanity_drain`。后者会由入口存读档。原版出口的偏移量为 0，普通地面配对按出口位置传送，然后进出口的接收回调。[激活与消耗](../../../raw/current/scripts/prefabs/wormhole.lua#L32-L52)、[数值](../../../raw/current/scripts/tuning.lua#L2045)、[保存](../../../raw/current/scripts/prefabs/wormhole.lua#L95-L105)、[偏移配置](../../../raw/current/scripts/prefabs/wormhole.lua#L163-L168)、[激活顺序](../../../raw/current/scripts/components/teleporter.lua#L96-L123)、[落点](../../../raw/current/scripts/components/teleporter.lua#L174-L233)
3. 出口接收玩家时若没开口会进入开口过程。组件默认安排 3 秒后切镜头、4 秒后进入角色抵达状态，普通角色的抵达状态是 `jumpout`。完成时递减忙碌计数并推 `doneteleporting`，虫洞延后 1.5 秒复查没人靠近且不忙才合口。[出口回调](../../../raw/current/scripts/prefabs/wormhole.lua#L55-L59)、[默认时序](../../../raw/current/scripts/components/teleporter.lua#L21-L24)、[接收与抵达](../../../raw/current/scripts/components/teleporter.lua#L302-L347)、[完成事件](../../../raw/current/scripts/components/teleporter.lua#L237-L242)、[角色抵达状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15743-L15746)、[合口检查](../../../raw/current/scripts/prefabs/wormhole.lua#L16-L29)

## 失败与退回

- 普通入口在前置动作执行时没有活动传送组件，角色回到 `idle`。已经进入 `jumpin` 后，若动画结束时入口失效、传送组件消失或激活返回 false，则进 `jumpout`，不进入成功传送所用的隐藏与控制屏蔽流程。出口尚未配置时组件不会激活。主动离开未成功的跳入状态还会解除已登记的传送者。[前置失败](../../../raw/current/scripts/actions.lua#L2983-L2995)、[激活门槛](../../../raw/current/scripts/components/teleporter.lua#L43-L45)、[结算与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15816-L15871)
- 薇诺娜的虫洞残影可标为地图虫洞动作。该动作先要求残影指向的入口仍有活动传送组件，再从地图选点附近选一处不同于残影目标的虫洞作为临时出口。附近未找到时把入口自身交给临时出口分支。回自身的分支会缩短抵达时间并跳过该次镜头淡变。这个回退只属于地图临时传送流程。[残影接线](../../../raw/current/scripts/prefabs/wormhole.lua#L83-L93)、[临时出口搜索](../../../raw/current/scripts/actions.lua#L3003-L3019)、[地图动作门槛](../../../raw/current/scripts/actions.lua#L3042-L3065)、[临时出口](../../../raw/current/scripts/components/teleporter.lua#L70-L82)

## 给虫洞投物

入口接收给物时允许非交易品，仍走通用接收门禁，例如虫洞状态机处于 `busy` 时不能接收。接受后先放到地上，再激活物品的传送。有目标时，出口暂时挂住并隐藏物品，3.5 秒后重新放回场景并按物理分支吐出。无目标时激活返回 false，给物回调已落地的物品留在该端。[虫洞接线](../../../raw/current/scripts/prefabs/wormhole.lua#L170-L175)、[接收门禁](../../../raw/current/scripts/components/trader.lua#L104-L121)、[通用交付](../../../raw/current/scripts/components/trader.lua#L129-L157)、[本地落地](../../../raw/current/scripts/prefabs/wormhole.lua#L73-L76)、[激活门槛](../../../raw/current/scripts/components/teleporter.lua#L96-L103)、[物品到达](../../../raw/current/scripts/components/teleporter.lua#L244-L299)

## 限次病态虫洞

### 注册与布局入口

- `prefabs/wormhole_limited.lua` 由加载条目 `wormhole_limited` 引入，工厂实际只返回 `makewormhole(1)`，注册名拼成 `wormhole_limited_1`。世界工厂也列它为依赖。公共端使用病态虫洞动态图和图标，主模拟挂 `SGwormhole_limited`、查验、接近检测、`teleporter`、`inventory` 与 `trader`。`SetPrefabNameOverride("wormhole_limited")` 令显示名取 `STRINGS.NAMES.WORMHOLE_LIMITED`，简中「生病的虫洞」。[加载](../../../raw/current/scripts/prefablist.lua#L1493-L1497)、[世界依赖](../../../raw/current/scripts/prefabs/world.lua#L169-L173)、[工厂与注册](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L122-L190)、[名称覆盖消费](../../../raw/current/scripts/entityscript.lua#L687-L692)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L355280-L355282)
- 地图生成 `GlobalPrePopulate` 实际调用 `ProcessInsanityWormholes`。有 `OneshotWormhole` 节点且内外各能找到一个邻居时，它在两邻居上各尝试放置 `WormholeOneShot`，给两处 `wormhole_limited_1` 写不同 `id` 与互指的 `data.teleporter.target`。布局要能找到位置，节点只在陆地格登记实体。`SaneWormholeOneShot` 的布局也含该实体，当前 Lua 只找到这个键的登记。[地图调用](../../../raw/current/scripts/map/forest_map.lua#L850-L854)、[预处理](../../../raw/current/scripts/map/network.lua#L765-L767)、[邻居与互指记录](../../../raw/current/scripts/map/network.lua#L814-L897)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L646-L655)、[实际布局](../../../raw/current/scripts/map/static_layouts/wormhole_oneshot.lua#L61-L73)、[另一布局](../../../raw/current/scripts/map/static_layouts/sanity_wormhole_oneshot.lua#L237-L249)、[放置结果](../../../raw/current/scripts/map/object_layout.lua#L476-L485)、[陆地条件](../../../raw/current/scripts/map/graphnode.lua#L238-L245)
- `SanityWormholeBlocker` 房间提供 `OneshotWormhole` 标签，旧任务 `The other side` 将它设为入口。对 Steam build 26797476 的 `raw/current/scripts` 内 `*.lua` 按字面回查，任务名只命中 `AddTask` 定义，房间名只命中自身定义和该任务入口。原版关卡与任务集对这个任务名均为零命中，地表 `default` 和 `classic` 不纳入这条旧布点链。预处理依赖实际节点标签，模组可改写任务选集，新增的节点仍须满足上文的邻接与放置条件。[房间标签](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L280-L286)、[旧任务](../../../raw/current/scripts/map/tasks/forest.lua#L664-L680)、[默认地表任务](../../../raw/current/scripts/map/tasksets/forest.lua#L2-L47)、[经典地表任务](../../../raw/current/scripts/map/tasksets/forest.lua#L80-L110)、[选集的模组回调](../../../raw/current/scripts/map/level.lua#L89-L104)

### 次数、投物与退场

1. `JUMPIN` 候选读活动的 `teleporter` 标签，动画前后沿用上文动作检查，未配对时玩家不能进入传送流程。以两个互指的限次虫洞为例，玩家激活时若有理智组件就扣 15。一次型将两端次数置 0、标记不再持久化、禁用传送和接收物品。`Activate` 已先通过活动检查，之后仍按组件流程完成本次移动和抵达。[候选](../../../raw/current/scripts/componentactions.lua#L887-L897)、[前置检查](../../../raw/current/scripts/actions.lua#L2983-L2995)、[动画结算](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15816-L15838)、[扣除和禁用](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L53-L91)、[数值](../../../raw/current/scripts/tuning.lua#L2045)、[执行顺序](../../../raw/current/scripts/components/teleporter.lua#L96-L125)
2. 接收物品走 `trader`，先落地再尝试激活，物品分支播放吞入音效、没有扣次数逻辑。没有出口时物品留在原端。接收端吐出物品或完成玩家抵达后都会收到 `doneteleporting`。该端再等 1.5 秒检查忙碌，次数用尽且两端都不忙时清理这对互指虫洞，休眠体直删，醒着的交 `death` 动画末尾移除。若自己仍忙则该次不清理，若对端忙则改走闭合。[投物与吞入](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L87-L115)、[接收物品](../../../raw/current/scripts/components/teleporter.lua#L244-L299)、[玩家抵达](../../../raw/current/scripts/components/teleporter.lua#L311-L347)、[清理判断](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L17-L46)、[死亡动画](../../../raw/current/scripts/stategraphs/SGwormhole_limited.lua#L112-L136)
3. 只保存大于 0 的 `usesleft`，加载没有此字段时会写 0。地图预处理写的成对记录只有 `id` 与 `data.teleporter.target`，因此经 `SpawnSaveRecord`、`SetPersistData` 载入也会得到 0，再由组件后置加载绑定出口。活动门槛看启用与出口，未读取次数。读档为 0 的实例仍可能传送，而投物可在出口吐出后触发用尽清理。玩家用尽时两端 `persists = false`，世界保存会跳过这类实体。[次数存读](../../../raw/current/scripts/prefabs/wormhole_limited.lua#L9-L15)、[布局记录](../../../raw/current/scripts/map/network.lua#L872-L885)、[记录装入](../../../raw/current/scripts/map/graphnode.lua#L208-L228)、[生成与装存档](../../../raw/current/scripts/mainfunctions.lua#L464-L503)、[调用 OnLoad](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[绑定出口](../../../raw/current/scripts/components/teleporter.lua#L410-L417)、[活动门槛](../../../raw/current/scripts/components/teleporter.lua#L43-L45)、[世界保存](../../../raw/current/scripts/mainfunctions.lua#L1113-L1122)

## 关联机制导航

- [[reference/components/teleporter]] 说明通用激活、存档和跟随者处理。[[reference/prefabs/wrapping-supplies]] 有蜡纸作为普通给物的对照。
- [[reference/prefabs/cave-passages]] 说明洞穴入口与楼梯的跨分片方式。

## 验证记录

- 同版定向核对六项普通虫洞皮肤的注册、简中键、本体图标替换、限次宿主边界与扫把向配对端发出的换肤请求。皮肤资源未实测。

- 以 Steam build 26797476 核对限次虫洞的注册、旧任务与房间的 Lua 字面引用、布局调用、互指配对、跳入、投物、次数与退场。普通虫洞的注册、生成、读档、动作、理智和投物沿用同内容 Lua 与译名锚点。
- 世界入口检索限于原版 Lua 字面量。运行期拼名、引擎内部调用、模组改图、全部技能解锁条件、边界地形和联机表现未覆盖。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
