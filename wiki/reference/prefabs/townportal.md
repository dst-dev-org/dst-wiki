---
title: "懒人传送塔（townportal）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "玩家引导一座懒人传送塔后，同一分片内已建立链接的其他塔和沙之石可传到这座塔。开始引导扣理智并持续降低理智变化率，出发者在传送激活时扣理智。"
aliases: ["townportal", "懒人传送塔", "城镇传送门", "懒人传送塔蓝图", "懒人传送塔怎么用", "引导传送塔", "同分片传送", "传送塔理智消耗", "townportal_placer", "townportal_relic", "隐秘传送"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/townportal.lua", "prefabs/townportaltalisman.lua", "prefabs/blueprint.lua", "prefabs/antlion.lua", "stategraphs/SGantlion.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabutil.lua", "components/channelable.lua", "components/teleporter.lua", "components/townportalregistry.lua", "components/inspectable.lua", "components/sanity.lua", "components/lootdropper.lua", "prefabs/cave.lua", "prefabs/forest.lua", "entityreplica.lua", "componentutil.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 懒人传送塔（townportal）

## 快速判断

- 职责与适用。懒人传送塔是建在世界中的同分片传送设施。同一分片内，其他塔与沙之石可经已建立的单向链接前往登记器认可的引导塔。地表与洞穴各装自己的登记器。[双世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L675)、[洞穴](../../../raw/current/scripts/prefabs/cave.lua#L533)、[配对](../../../raw/current/scripts/components/townportalregistry.lua#L30-L48)
- 优先使用。要造塔先读[建造与拆除](#建造与拆除)，要了解为什么只有一端能右键传送，读[同分片引导与到达](#同分片引导与到达)。随身出发物和蚁狮普通上贡链见 [[reference/prefabs/townportaltalisman|沙之石]]。
- 重要副作用。有理智组件的引导者开始时请求扣 15 理智，持续处理中叠加负理智速率，停止后移除速率项。玩家从已链接的塔出发并在状态图的激活帧通过检查时请求扣 50 理智。[引导／停用](../../../raw/current/scripts/prefabs/townportal.lua#L46-L82)、[出发](../../../raw/current/scripts/prefabs/townportal.lua#L103-L112)、[理智数值](../../../raw/current/scripts/tuning.lua#L2043-L2048)
- 修改边界。主模拟维护引导与目标，玩家状态图负责动作帧和到达演出。传送塔配对及正在引导的会话不持久化。配对阶段决定适用的位置条件，分支见[同分片引导与到达](#同分片引导与到达)。[主模拟构造](../../../raw/current/scripts/prefabs/townportal.lua#L194-L235)、[目标存档开关](../../../raw/current/scripts/components/teleporter.lua#L373-L381)、[世界门禁](../../../raw/current/scripts/componentutil.lua#L1390-L1408)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `townportal` | `fn` → Transform、AnimState、SoundEmitter、MiniMapEntity、Network，半径 0.1 的障碍物理、`structure`／`townportal`、积雪表现 → Pristine → 主模拟挂工作、检查、引导、传送并登记 | 本体实显「懒人传送塔」。默认 `idle_off` 与 `townportal.png`，接到链接或成为引导端时改变表现。无自有 SG 或 Brain 接线，玩家的状态机负责使用。[构造](../../../raw/current/scripts/prefabs/townportal.lua#L169-L235)、[注册](../../../raw/current/scripts/prefabs/townportal.lua#L288)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353300-L353302) |
| `townportal_placer` | 同文件返回 `MakePlacer`，bank／build 皆 `townportal`，预览播 `idle` | 配方放置预览。[预览注册](../../../raw/current/scripts/prefabs/townportal.lua#L289)、[摆放 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[配方](../../../raw/current/scripts/recipes.lua#L586) |
| `townportalsandcoffin_fx` | 同文件返回 `fx_fn` 的独立沙柱，与塔本体构造分开 | 由玩家进出状态生成，沿用 [[reference/prefabs/terrariumchest_fx#注册与构造|传送塔沙柱的既有主页]]。[工厂与返回](../../../raw/current/scripts/prefabs/townportal.lua#L254-L290)、[进出生成](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16113-L16119)、[到达生成](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16166-L16174) |

## 建造与拆除

- `TECH.LOST` 配方用橙色月眼 1、沙之石 1、石砖 3，最小间距 2，需学会专属 `townportal_blueprint`。击杀蚁狮的战利品表含这张蓝图，也可交沙滩玩具触发温和交互，贡物被接收后先记待发谢礼，至蚁狮状态图的谢礼帧弹出传送塔和蚁狮帽两张蓝图。专属蓝图注册沿用 [[reference/prefabs/blueprints|蓝图页]]，贡物入口见 [[reference/prefabs/antliontrinket|沙滩玩具]]。[配方](../../../raw/current/scripts/recipes.lua#L586)、[素材简中](../../../raw/current/scripts/languages/chinese_s.po#L349475-L349477)、[专属蓝图注册](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)、[蚁狮掉落表](../../../raw/current/scripts/prefabs/antlion.lua#L37-L43)、[表挂载](../../../raw/current/scripts/prefabs/antlion.lua#L472-L480)、[接收与选谢礼](../../../raw/current/scripts/prefabs/antlion.lua#L115-L138)、[弹出](../../../raw/current/scripts/prefabs/antlion.lua#L179-L190)、[谢礼帧](../../../raw/current/scripts/stategraphs/SGantlion.lua#L286-L303)
- `workable` 的锤击工作量为 4。敲引导中的塔会中断引导，敲已链接的出发塔会向登记器发停用事件，当前激活端仍在时登记器可给该出发塔重新发链接，故敲出发端并不等同于关闭整个配对。完工回调按配方返料，播放金属小坍塌并删除塔，登记器在移除回调时退登，移除激活端会通知已链接实体清目标。普通配方返料比例为 0.5，逐项向上取整，三种材料对应 1、1、2。[敲击／完工](../../../raw/current/scripts/prefabs/townportal.lua#L120-L141)、[工作量](../../../raw/current/scripts/prefabs/townportal.lua#L205-L211)、[停用与移除](../../../raw/current/scripts/components/townportalregistry.lua#L50-L77)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[调用返料](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 同分片引导与到达

1. **建立目的端。** 未被链接且可引导的塔会给右键候选。`STARTCHANNELING` 经玩家的 `startchanneling` 状态执行，`channelable` 主模拟核 enabled、玩家 SG 和预引导状态，随后进 `channeling` 并执行塔回调。回调播启动、广播 `townportalactivated`，有理智组件的引导者请求扣 15 理智，并以塔为 key 叠加 `-DAPPERNESS_SUPERHUGE`。该项数值为 `-100/(day_time*0.5)` 理智／秒（标准调参约 −0.667／秒），实际变化还受同一理智速率结算的其他项影响。[候选](../../../raw/current/scripts/componentactions.lua#L254-L262)、[动作](../../../raw/current/scripts/actions.lua#L4298-L4310)、[状态入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1520-L1526)、[状态执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20190-L20222)、[引导门禁](../../../raw/current/scripts/components/channelable.lua#L119-L145)、[塔回调](../../../raw/current/scripts/prefabs/townportal.lua#L46-L65)、[速率结算](../../../raw/current/scripts/components/sanity.lua#L578-L594)、[调参](../../../raw/current/scripts/tuning.lua#L19-L29)、[修饰量](../../../raw/current/scripts/tuning.lua#L2229)
2. **给出发端建立目标。** 每个分片的登记器只有一格激活端，空槽且引导点过门禁才收为目的端。屏障升起的 WagPunk 竞技场内、Vault 房间和查理首领竞技场会拒绝成为激活点。首次激活时遍历已登记者，新实体登记时也会尝试补链。两条路径都按出发位置和目的位置检查竞技场屏障及虚拟房间许可，沙之石按当时可取到的最外层持有者定位。塔收到 `linktownportals(目的端)` 后写目标，并停止现有引导或关闭空闲引导，成为出发端。激活端靠 `ReceivePlayer` 接收来客。局部引导动画和理智收费由塔回调发起，在登记器拒收激活者时仍可能发生，故亮起不足以证明配对成功。[单槽和配对](../../../raw/current/scripts/components/townportalregistry.lua#L30-L48)、[沙之石登记](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L156-L188)、[新登记](../../../raw/current/scripts/components/townportalregistry.lua#L79-L95)、[目的端门禁](../../../raw/current/scripts/componentutil.lua#L1450-L1466)、[点对点门禁](../../../raw/current/scripts/componentutil.lua#L1390-L1408)、[目标与外观](../../../raw/current/scripts/prefabs/townportal.lua#L46-L100)、[到达处理](../../../raw/current/scripts/components/teleporter.lua#L325-L346)
3. **出发者执行传送。** 其他未在引导的玩家右键有 `teleporter` 标签的塔，由 `TELEPORT` 在 `give` 状态进入 `entertownportal`。第 8 帧开始无敌并关闭控制，第 18 帧隐藏，第 26 帧调用 `teleporter:Activate`，按出发端组件当前是否启用及是否有目标判定。此时若链接已被撤，直接转本地退出状态。通过时先执行源塔的回调，对有理智组件的玩家请求扣 50 理智，再由组件传送；从塔出发没有沙之石消耗。[候选](../../../raw/current/scripts/componentactions.lua#L887-L896)、[状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1304-L1307)、[动作检查](../../../raw/current/scripts/actions.lua#L3067-L3087)、[进塔帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16104-L16163)、[当前可用性](../../../raw/current/scripts/components/teleporter.lua#L43-L45)、[组件激活](../../../raw/current/scripts/components/teleporter.lua#L96-L125)、[源塔扣费](../../../raw/current/scripts/prefabs/townportal.lua#L103-L112)
4. **目的端处理落点和演出。** 组件先按目标塔的 `offset=2` 找附近可达位置，再通知目的端接收。找不到偏移会尝试目标原位，实际移位仍受地形许可。接收端安排在 2.8 秒后进入到达状态，在 2.9 秒后跳转相机并淡入。`exittownportal_pre` 在玩家当时落点生成第二根沙柱并隐藏、无敌 32 帧，再进入退出态。到达事件延迟 1 秒向玩家推 `townportalteleport`（俏皮话入口）。[落点与地形](../../../raw/current/scripts/components/teleporter.lua#L174-L232)、[到达和相机](../../../raw/current/scripts/components/teleporter.lua#L302-L346)、[塔参数和监听](../../../raw/current/scripts/prefabs/townportal.lua#L213-L224)、[沙柱与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16165-L16227)、[到达回调](../../../raw/current/scripts/prefabs/townportal.lua#L114-L118)
5. **停用与恢复。** 手动停引导、玩家离开引导状态或被移除都会走 `StopChanneling`。激活端停用让世界向所有已链接者广播空目标，并取消引导者的负理智速率项。非激活端发送停用事件时，登记器直接把当前激活端或空目标回发给该实体。竞技场屏障或玩家进出触发的复查有独立规则。屏障升起时处理场内出发端的拆链，仍有激活端时为未链接且不在本轮禁侧的实体直接发目标，并按该分支重新启用其引导组件。首次激活和新登记检查点对点许可，屏障复查和非激活端停用按各自事件分支发目标。`saveenabled=false` 关闭目标持久化，读档后须重新引导建链。[引导者清理](../../../raw/current/scripts/components/channelable.lua#L149-L214)、[停止回调](../../../raw/current/scripts/prefabs/townportal.lua#L68-L100)、[两类停用](../../../raw/current/scripts/components/townportalregistry.lua#L50-L61)、[登记器复查](../../../raw/current/scripts/components/townportalregistry.lua#L99-L164)、[存档](../../../raw/current/scripts/components/teleporter.lua#L373-L381)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `channelable`、`teleporter` | 设置开始与停止回调、出发扣费、目标偏移与相机时序 | 本体主模拟。场景动作读 `channelable`／`channeled` 和 `teleporter` 标签，塔本身未装对应 Replica | [[reference/components/channelable#生命周期与原版协作]]、[[reference/components/teleporter#关键接口]]、[宿主接线](../../../raw/current/scripts/prefabs/townportal.lua#L213-L224)、[引导标签](../../../raw/current/scripts/components/channelable.lua#L2-L16)、[传送标签](../../../raw/current/scripts/components/teleporter.lua#L1-L33)、[Replica 名单](../../../raw/current/scripts/entityreplica.lua#L1-L74) |
| 组件 `inspectable`、`workable`、`lootdropper` | 引导或传送组件活跃时检查显示 `ACTIVE`；工作与返料项见建造段 | 本体主模拟 | [[reference/components/inspectable#关键接口]]、[[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]、[状态](../../../raw/current/scripts/prefabs/townportal.lua#L162-L167)、[工作与掉落](../../../raw/current/scripts/prefabs/townportal.lua#L205-L211)、[状态回调消费](../../../raw/current/scripts/components/inspectable.lua#L27-L37)、[检查接线](../../../raw/current/scripts/prefabs/townportal.lua#L226-L227) |
| 组件 `hauntable`、`lunarhailbuildup` | 作祟 helper 安装的空回调返回 false，不推进工作；积雪 helper 加月雹积垢，覆写为大型档位 | 本体主模拟。雪符号预设在 Pristine 前，积垢挂载在主模拟 | [[reference/components/hauntable#关键接口]]、[[reference/components/lunarhailbuildup]]、[工厂接线](../../../raw/current/scripts/prefabs/townportal.lua#L188-L203)、[积雪和积垢](../../../raw/current/scripts/standardcomponents.lua#L843-L862)、[组件挂载](../../../raw/current/scripts/standardcomponents.lua#L891-L898)、[大型档](../../../raw/current/scripts/standardcomponents.lua#L923-L927)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 世界组件／事件 `townportalregistry` | 塔发送登记、激活、停用，接收 `linktownportals` | 森林／洞穴分片各自处理，涉及竞技场事件时按所在位置复查 | [[reference/components/townportalregistry#关键流程]]、[塔登记位置](../../../raw/current/scripts/prefabs/townportal.lua#L226-L235)、[组件监听](../../../raw/current/scripts/components/townportalregistry.lua#L159-L164) |
| SG `wilson` 与 `wilson_client` | 玩家预引导和场景传送动作接入见上。离场演出在主模拟进出状态中生成 | 客户端动作预演走 `give` 或持物 `dolongaction`；引导的开启有客户端动作映射 | [客户端传送](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L583-L586)、[客户端引导](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L777-L784)、[服务端进出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16104-L16227) |
| 关联 Prefab `globalmapicon`、`collapse_small`、`townportalsandcoffin_fx` | 延迟 0 秒让世界图标追踪塔，激活端换图标及优先级；锤毁生小坍塌；传送演出用沙柱 | 地图代理在塔工厂初始化任务生成，沙柱由玩家状态生成 | [图标生成](../../../raw/current/scripts/prefabs/townportal.lua#L155-L160)、[激活图标](../../../raw/current/scripts/prefabs/townportal.lua#L50-L59)、[[reference/prefabs/collapse_big#注册与构造]]、[[reference/prefabs/terrariumchest_fx#生成点与宿主条件]] |
| 皮肤 `townportal_relic`「隐秘传送」 | 设置 `townportal_relic` 外观 build，主模拟调用皮肤音效 helper，清除时移除相应音效字段 | 跨厂注册，仍用原塔的配对和扣费回调 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13314-L13323)、[外观和音效接线](../../../raw/current/scripts/prefabskin.lua#L1103-L1113)、[皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L411490-L411492) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本体的工作型作祟回调返回假，不推进工作。皮肤名引文对准 townportal_relic 的简中键。仅静态核对，未实机测试。
- 源码审阅：2026-11-21，Steam build `26474873`。核验原版塔及同厂预览、沙柱归属、建造与返料、同分片引导、初次配对、停用和屏障复查、传送动作帧、理智结算、到达落点、存档及皮肤接线。
- 未覆盖：未穷查虚拟房间布局、特殊地形、多次抢引导和中途拆除的多人竞态，也未检视皮肤素材和实际音效。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
