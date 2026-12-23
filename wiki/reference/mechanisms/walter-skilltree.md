---
title: "沃尔特技能树"
created: "2026-12-01"
updated: "2026-12-20"
type: mechanism
summary: "查沃尔特的弹药、弹弓改装、童子军和沃比节点怎样改变配方、装备、骑乘和伙伴行动，以及沃比运送如何记点、接单、交货和返回。"
aliases: [沃尔特技能树, skilltree_walter, 沃尔特弹弓改装, 沃比协作, 沃比冲刺, 沃比来这，沃比去那, 沃比配送失败, walter_camp_wobycourier, DIRECTCOURIER_MAP]
tags: [mechanism, lifecycle, recipe]
dst_build: "steam-buildid:27519578"
sources:
  - languages/chinese_s.po
  - prefabs/skilltree_defs.lua
  - prefabs/skilltree_walter.lua
  - components/skilltreeupdater.lua
  - prefabs/walter.lua
  - recipes.lua
  - prefabs/slingshotammo.lua
  - prefabs/slingshotammo_container.lua
  - components/slingshotmods.lua
  - prefabs/portablefirepit.lua
  - prefabs/woby_treat.lua
  - components/healer.lua
  - stategraphs/SGwilson.lua
  - prefabs/wobysmall.lua
  - prefabs/wobybig.lua
  - prefabs/wobycommon.lua
  - prefabs/woby_commands_classified.lua
  - prefabs/hats.lua
  - brains/wobycommon.lua
  - behaviours/doaction.lua
  - brains/wobysmallbrain.lua
  - brains/wobybigbrain.lua
  - components/container.lua
  - components/wobycourier.lua
  - constants.lua
  - actions.lua
  - tuning.lua
  - componentutil.lua
reliability: verified
validation: source-reviewed
status: active
---

# 沃尔特技能树

## 快速判断

- `BuildAllData` 加载沃尔特节点和面板次序，`connects`、`locks` 与 `lock_open` 定义前置关系。弹药、弹弓改装、童子军、沃比四组同时涉及角色、装备与伙伴，改效果时查下表的实际消费端。角色出生和绑定见 [[reference/prefabs/walter|沃尔特本体]]。[注册入口](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L299-L310) · [面板与锁](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L155-L200) · [简中面板](../../../raw/current/scripts/languages/chinese_s.po#L369305-L369307) · [弹药和改装](../../../raw/current/scripts/languages/chinese_s.po#L369365-L369372) · [沃比面板](../../../raw/current/scripts/languages/chinese_s.po#L369400-L369402)
- 点亮节点、轮盘显示、角色接单和沃比搬运是不同阶段。调整靠近箱子的半径、送件容量或取消时机，应分别查地图动作、沃比行为及指令代理的定时任务。[地图搜索](../../../raw/current/scripts/actions.lua#L3482-L3522) · [搬运行为](../../../raw/current/scripts/brains/wobycommon.lua#L261-L297) · [配送启动与取消](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L627-L674)

## 关键接口

### 弹弓改装与弹药

| 节点 | 前置与消费端 |
|---|---|
| `walter_slingshot_modding`、`walter_slingshot_bands/handles/frames` | 根节点连到皮筋、手柄、框架节点，各有对应配方。打开改装界面还要求使用者是物品最终持有者。已经装上的部件会在 `CheckRequiredSkillsForPlayer` 逐槽用 `REQUIRED_SKILL` 核对持有者，射击状态会消费这一检查。[[reference/prefabs/slingshot-accessories|弹弓配件与改装]]。[前置](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L209-L225) · [配方](../../../raw/current/scripts/recipes.lua#L234-L245) · [开界面](../../../raw/current/scripts/components/slingshotmods.lua#L10-L22) · [部件查询](../../../raw/current/scripts/components/slingshotmods.lua#L71-L84) · [射击检查](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18708-L18718) |
| `walter_ammo_shattershots/lucky/utility/shadow/lunar` | 分别提供对应弹种的 `builder_skill`，部分配方另要求工作站。专用弹种还把自身技能写入 `REQUIRED_SKILL`，射击时从实际弹药读取，持有已做好的弹药仍要通过此门槛。[[reference/prefabs/slingshot-ammo|弹药族与命中效果]]。[配方](../../../raw/current/scripts/recipes.lua#L218-L231) · [弹药字段](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1297-L1304) · [角色射击检查](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18542-L18549) · [另一发射分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18720-L18736) |
| `walter_ammo_efficiency/bag` | 至少两个 `slingshotammo_crafting` 标签技能打开共同锁，阵营弹药节点也贡献这个标签。效率经配方覆写产量为原值的 1.5 倍，适用的配方还选择 `domediumaction`。弹药袋节点提供配方与 `slingshotammocontaineruser` 标签，停用时撤标签，弹药袋用该标签限制容器。[共同锁与标签](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L232-L261) · [阵营弹药标签](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L270-L294) · [产量和动作](../../../raw/current/scripts/recipes.lua#L198-L215) · [袋配方](../../../raw/current/scripts/recipes.lua#L250) · [袋权限](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L80-L88) |

沃尔特初始化技能时移除未学节点对应的已知配方，停用节点时也会移除相应列表。名单在 `UNLOCKABLE_STATION_RECIPES`，包含针刺弹、月亮弹、部分阵营弹和改装件。增加此类配方时，配方的 `builder_skill` 与角色失去技能时移除已知配方是两处接线。[配方列表及撤销](../../../raw/current/scripts/prefabs/walter.lua#L762-L803) · [事件接入](../../../raw/current/scripts/prefabs/walter.lua#L1228-L1229)

### 沃比行动与阵营

| 节点 | 前置与消费端 |
|---|---|
| `walter_woby_itemfetcher/foraging/taskaid` | 三者对应指令代理的 `pickup`、`foraging`、`working` 技能开关。激活时默认开，停用时清除。读档握手等待分支会保留有技能的已存开关。拾取和觅食由沃比共有 Brain 逻辑读主人的技能及当前开关。协助工作由大沃比 Brain 同时检查主人技能和 `ShouldWork`，小沃比的轮盘也列工作条目，但协助工作的执行在大沃比 Brain。[技能映射](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L17-L29) · [激活、停用和握手](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L143-L175) · [读入开关](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L713-L726) · [服务端切换](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L375-L387) · [拾取](../../../raw/current/scripts/brains/wobycommon.lua#L77-L89) · [觅食](../../../raw/current/scripts/brains/wobycommon.lua#L189-L201) · [协助工作条件](../../../raw/current/scripts/brains/wobybigbrain.lua#L172-L180) · [轮盘配置](../../../raw/current/scripts/prefabs/wobycommon.lua#L382-L411) |
| `walter_woby_endurance` | 大小形态都以玩家为来源向自己的 `hunger.burnratemodifiers` 登记或撤掉倍率 0.8，另刷新饥饿徽章的耐力标记。大形态同时重算奔跑速度。[小沃比](../../../raw/current/scripts/prefabs/wobysmall.lua#L264-L284) · [大沃比](../../../raw/current/scripts/prefabs/wobybig.lua#L635-L661) · [调优](../../../raw/current/scripts/tuning.lua#L7371-L7373) |
| `walter_woby_sprint/dash` | 耐力、拾取、觅食、协作四种基础技能任两种开锁，冲跑节点再连到冲刺。冲跑由骑手状态图读取指令开关和技能。冲刺由骑着沃比且学到 `walter_woby_dash` 的沃尔特在双击／双击方向时选出 `ACTIONS.DASH`，玩家状态图随后推进冲刺。[前置](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L301-L314) · [基础节点标签](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L362-L384) · [冲跑读取](../../../raw/current/scripts/stategraphs/SGwilson.lua#L454-L470) · [冲刺候选](../../../raw/current/scripts/prefabs/walter.lua#L316-L337) · [状态切换](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25359-L25393) |
| `walter_woby_shadow/lunar` | 两者都要求沃比基础锁和已会冲刺，并共用对应阵营限制。沃比读取这两个沃比节点刷新阵营外观，大沃比月亮节点另启停月能监听。骑手状态图用暗影节点和开关选择暗影冲刺，月亮节点可让正常骑乘的非暗影冲刺接上强制冲跑。[阵营锁](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L316-L360) · [小沃比外观](../../../raw/current/scripts/prefabs/wobysmall.lua#L286-L294) · [大沃比刷新](../../../raw/current/scripts/prefabs/wobybig.lua#L663-L679) · [暗影切换](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25373-L25393) · [月亮跟进](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25577-L25593) |

暗影锁核对 `fuelweaver_killed`，月亮锁核对 `celestialchampion_killed`。任一组取得对应 `*_favor` 标签时，都会限制另一阵营的弹药与沃比锁。同阵营的弹药和沃比节点可共同持有，角色的抗性和对立阵营伤害倍率由第一个节点登记，第二个不叠加，最后一个停用时才撤销。只有沃比阵营节点会触发上表的沃比效果。[共同阵营锁](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L179-L201) · [启用和撤销](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L85-L150) · [阵营倍率](../../../raw/current/scripts/tuning.lua#L7398-L7401)

### 童子军

| 节点 | 改变哪项能力 |
|---|---|
| `walter_camp_fire` | 给沃尔特添加 `portable_campfire_user`，开放便携火坑制作及部署门禁。既有讲故事代理读取节点，提高光环基础值。角色状态图读取节点选择强化的讲述动作。[节点](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L390-L395) · [配方](../../../raw/current/scripts/recipes.lua#L251) · [部署限制](../../../raw/current/scripts/prefabs/portablefirepit.lua#L266-L271) · [光环消费](../../../raw/current/scripts/prefabs/walter.lua#L1273-L1278) · [动画消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9089-L9102) |
| `walter_camp_rope/firstaid/walterhat` | 制绳将常规 3 草配方让给 2 草的 `walter_rope`。急救开放 `bandage_butterflywings`，给 `ACTIONS.HEAL` 登记 1.5 倍效果，`fasthealer` 将动作从长改中，停用时撤除两项。帽子节点在装备的帽子上提高防水和保温，并把沃尔特的理智保护倍率改为 0.25。[制绳配方](../../../raw/current/scripts/recipes.lua#L457-L458) · [急救配方](../../../raw/current/scripts/recipes.lua#L249) · [急救节点](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L402-L423) · [急救效果结算](../../../raw/current/scripts/components/healer.lua#L31-L38) · [动作时长](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1227-L1230) · [帽子刷新](../../../raw/current/scripts/prefabs/hats.lua#L1542-L1558) |
| `walter_camp_wobytreat/wobyholder` | 一个开放 `woby_treat` 配方，成品带 `pet_treat`。一个由大小沃比的技能刷新调用 `EnableRack`。架子有自己的容器，形态变化涉及晾晒进度和物品转移，见 [[reference/prefabs/runtime-woby-proxies#晾晒架容器的打开与槽位同步|晾晒架归属]]。[零食配方](../../../raw/current/scripts/recipes.lua#L248) · [成品标签](../../../raw/current/scripts/prefabs/woby_treat.lua#L19-L23) · [小形态开关](../../../raw/current/scripts/prefabs/wobysmall.lua#L296-L300) · [大形态开关](../../../raw/current/scripts/prefabs/wobybig.lua#L681-L685) |
| `walter_camp_wobycourier` | 至少三个已学 `camping` 标签节点开锁。激活“沃比来这，沃比去那”后，沃比轮盘出现“标记地点”和“运送”。角色保存坐标与地图标记的接线见 [[reference/prefabs/walter#记箱地图标记怎样创建与回收|沃尔特的地图标记]]。[计数锁](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L169-L175) · [门槛和组标签](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L440-L464) · [技能简中](../../../raw/current/scripts/languages/chinese_s.po#L369575-L369577) · [轮盘按钮](../../../raw/current/scripts/prefabs/wobycommon.lua#L297-L342) · [运送键](../../../raw/current/scripts/languages/chinese_s.po#L449940-L449942) · [标记键](../../../raw/current/scripts/languages/chinese_s.po#L449955-L449957) |

## 关键流程

### 沃比怎样标记、接单与交货

1. **标记地点。** `REMEMBERCHEST` 要求指令代理有主人与沃比，且主人有技能和 `wobycourier` 组件。组件用沃比所在点的底层地砖判定陆地，按当前分片保存世界坐标。标记时不搜索实体箱。地砖不合格时 `StoreXZ` 返回 `false`，旧记录保留，命令取消临时镜头并播放失败台词，轮盘命令本身仍返回 `true`。[指令分支](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L388-L409) · [坐标和存档](../../../raw/current/scripts/components/wobycourier.lua#L29-L76)
2. **地图接单。** “运送”条目打开 `DIRECTCOURIER_MAP`。地图动作从距点击处小于 20 世界单位的已记坐标与通过沃尔特 GUID 限制检查的玩家图标中挑最近点，同距时已记坐标优先。玩家图标还要求距沃尔特大于 4 世界单位。无候选时返回 `NOTARGET`。接单时查行动者的控制器及指令代理，再把目标坐标和箱／人类型传给 `SendCourierWoby`。[轮盘入口](../../../raw/current/scripts/prefabs/wobycommon.lua#L318-L342) · [地图候选](../../../raw/current/scripts/actions.lua#L3476-L3522) · [调用入口](../../../raw/current/scripts/actions.lua#L3539-L3559) · [地图半径](../../../raw/current/scripts/tuning.lua#L7383-L7385) · [玩家距离](../../../raw/current/scripts/constants.lua#L2934-L2935)
3. **任务执行。** 指令代理保存任务、每秒推进一次，关掉沃比的跟随牵引，清旧 Brain 动作，并标记为配送中。投给玩家时，到达附近会清 `outfordelivery` 并解锁普通包，保留 `courierdata`。两形态的 Brain 都优先运行 `CourierNode`，它只要求配送数据存在。因此沃比醒着时，即使已到玩家附近，也仍可能向目的点周围的合格箱或包安排 `STORE`。[任务启动](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L645-L673) · [到达后的分支](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L564-L599) · [小沃比 Brain](../../../raw/current/scripts/brains/wobysmallbrain.lua#L177-L181) · [大沃比 Brain](../../../raw/current/scripts/brains/wobybigbrain.lua#L226-L232) · [配送行为门禁](../../../raw/current/scripts/brains/wobycommon.lua#L266-L297)
4. **箱子收货。** 沃比处理的是自身普通背包的货物。箱候选从距目的地 12 世界单位的 `_container` 实体中筛出，要求容器类型为 `chest` 或 `pack`，可开或允许收件，实体位于可通过位置，且与沃比的平台一致。先寻找已有同类物品且能收整叠的容器，再考虑其他能收整叠的候选。沃比醒着时由 Brain 排 `ACTIONS.STORE`。休眠时的强制投递由定时任务执行，限定在箱子模式，每次至多处理一个槽的货物。[箱子搜索与两轮筛选](../../../raw/current/scripts/prefabs/wobycommon.lua#L550-L632) · [醒时行动](../../../raw/current/scripts/brains/wobycommon.lua#L266-L297) · [休眠投递分支](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L569-L583)
5. **结束、返回与召回。** 找不到能收货的目标时，Brain 清 `outfordelivery` 并停止本轮送件，强制投递也可能因遍历完候选而清掉该标志。已找到候选但 `STORE` 被拒时，失败回调只标记动作节点失败，拒绝本身不会清配送标志。箱子模式到达后累计五次检测到标志已清才会静默调用 `RecallWoby`。玩家模式没有定时强制投递和五次召回。口哨可主动撤单，取消周期任务与淡出监听。若沃比仍因配送移出场景，撤单会把它带回场景，再按当前坐下状态恢复牵引或清动作供归队。[未找到容器](../../../raw/current/scripts/brains/wobycommon.lua#L266-L285) · [动作失败处理](../../../raw/current/scripts/behaviours/doaction.lua#L11-L31) · [强制投递结尾](../../../raw/current/scripts/prefabs/wobycommon.lua#L584-L599) · [到达后计数](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L569-L599) · [撤单](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L627-L645) · [召回](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L446-L463)

## 常见陷阱与限制

- **地图接单的门禁与记点不同。** 正常轮盘以 `walter_camp_wobycourier` 控制“运送”按钮。地图位置校验的开头使用 `not act.doer.components.skilltreeupdater and act.doer.components.skilltreeupdater:IsActivated(...)`。有组件时此项短路，未复查节点是否点亮。有行动者但缺组件时会访问空组件。改这个入口时需要单独核对技能判断。[轮盘技能条件](../../../raw/current/scripts/prefabs/wobycommon.lua#L318-L342) · [地图位置校验](../../../raw/current/scripts/actions.lua#L3476-L3485) · [执行前检查](../../../raw/current/scripts/actions.lua#L3539-L3559)
- **投递失败与货物去向。** 箱子被拆掉、没有同平台候选、剩余容量不到一整叠，都会让未取出的货留在沃比包里。醒时执行 `STORE` 会重新检查槽位锁、开箱和容量，分别可能返回失败、`INUSE`、`NOTALLOWED`。到实际转移阶段，两个路径都先从沃比包取货，再用 `GiveItem(..., true)` 交货并允许放置失败时掉在容器位置。因此修改容器接收条件时应同时检查筛选和实转结果。[行为找箱](../../../raw/current/scripts/brains/wobycommon.lua#L266-L285) · [强制转移](../../../raw/current/scripts/prefabs/wobycommon.lua#L569-L599) · [醒时执行](../../../raw/current/scripts/actions.lua#L2469-L2472) · [容器到容器](../../../raw/current/scripts/actions.lua#L2494-L2510) · [失败落地](../../../raw/current/scripts/components/container.lua#L557-L566)

## 验证记录

- 以 Steam build `26797476` 为依据，静态核对四组节点的选定消费端、技能撤销与共用阵营锁、记点到地图接单、箱／人到达分支和主要投递失败路径。
- 未覆盖每种弹弓配件和各弹药的完整伤害公式、水上移动平台的后续位置变化、掉线／换分片过程中的逐帧表现及配送途中强制换形的所有时序。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|机制导航]]。
