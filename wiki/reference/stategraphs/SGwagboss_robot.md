---
title: "战争瓦器人状态图（SGwagboss_robot）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查开机与失控的切换帧、砸地和导弹的执行、接管无人机与轨道打击的重查门禁，以及死亡第 159 帧的掉落和场地移交。"
aliases: ["SGwagboss_robot", "战争瓦器人状态图", "战争瓦器人失控帧", "战争瓦器人攻击帧", "战争瓦器人导弹齐射", "战争瓦器人轨道打击", "战争瓦器人死亡帧"]
tags: [state-machine, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGwagboss_robot.lua", "prefabs/wagboss_robot.lua", "prefabs/wagboss_missile.lua", "prefabs/wagboss_robot_leg.lua", "components/wagpunk_arena_manager.lua", "stategraphs/SGalterguardian_phase4_lunarrift.lua", "tuning.lua", "simutil.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 战争瓦器人状态图（SGwagboss_robot）

## 快速判断

- [[reference/prefabs/wagboss_robot|战争瓦器人]]在主模拟装这张图。文件加载名是 `SGwagboss_robot`，内部名是 `wagboss_robot`，初态为 `off`。[安装](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1728-L1736) [图定义](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2279)
- 查开机与关机用[启动、失控与复位](#启动失控与复位)。查出招优先级、冷却或伤害帧用[选招与判定帧](#选招与判定帧)。[[reference/mechanisms/ai/wagboss_robotbrain|行为树]]提出行动请求，图内重查招式条件。
- 查掉落和天体后裔衔接用[死亡结算与交接](#死亡结算与交接)。进入死亡态、瓦器人第 159 帧开放后裔，以及后裔自身出场动画的帧号各有自己的起点。[生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1984-L2001) [移交](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2026-L2057) [后裔出场](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L413-L479)

## 关键流程

### 启动、失控与复位

| 入口 | 执行顺序与条件 |
|---|---|
| `off` | 停机配置撤移动、战斗和 Brain，转成障碍。已入槽或世界已记永久击败时播 `idle_off`；否则播 `concealed_idle`，收到 `reveal` 才切。永久击败后的未入槽机体在这里挂收件组件。预定的激活切换会记 `activating`，直接退出 `off` 的分支（如敌对档读回 `idle`）按敌对配置；退出时都撤障碍、补入槽标记并移除 `trader`。[停机](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L747-L778) [揭示与退出](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L780-L810) [读档入口](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1312-L1329) |
| `activate` | 全局事件在带 `off` 且可打断时进激活态，受 `nointerrupt` 阻挡时记待启动。进态按 `shattered` 选择敌对或友好。敌对分支可在升屏障的场内发失控事件。第 174 帧的检查、解除 `noattack`／`nointerrupt` 和开启乐章都在 `inst.hostile` 分支内，友好分支跳过整段。若 `POPULATING`，进态立即转 `idle`。[事件门禁](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L478-L488) [激活和帧](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L814-L857) |
| `losecontrol` | 事件在不忙时进态，忙时先记在 `sg.mem`，进入 `idle` 时处理。进态用友好配置，场内有屏障时通知场地，首次路线还开镜头关注。第 45 帧碎玻璃，第 78 帧转敌对，第 96 帧检查死亡或转关机的分支，否则移除 `noattack`／`nointerrupt`。离态撤镜头关注，并在未走关机出口时补敌对配置。[分发与待办](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L489-L512) [空闲分流](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L710-L728) [失控帧](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L901-L942) [退出](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L971-L979) |
| `deactivate → turnoff → off` | 关机分支先排除带 `off` 或 `dead` 的状态。其余状态带 `nointerrupt` 时记待关机，否则进 `turnoff`。进 `turnoff` 即关战斗，随后第 84 帧立起障碍并清落点，动画结束才进 `off(true)` 通知场地。离屏回中可跳过动画，直接进 `off(true)`。管理器在 `BOSS` 阶段收到停机事件才办理场地结算。[关机事件](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L496-L504) [关机动画与结束](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2101-L2154) [停机通知](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L760-L777) [离屏分支](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L488-L519) [场地监听](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1856-L1867) |

### 选招与判定帧

全局 `doattack` 在不忙时调用 `ChooseAttack`。忙碌的 `hit` 状态有自己的事件处理，会暂存请求中的目标，第 19 帧尝试出招。技能资格来自本体的[[reference/prefabs/wagboss_robot#生命阶段与威胁等级|生命阶段]]，冷却、目标和距离由图内继续评估。[普通入口](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L472-L477) [受击帧与事件](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1244-L1271)

| 按序尝试 | 门禁与复查 |
|---|---|
| 1. `signal_pre` | 接管资格开放、接管计时不在且没有在册士兵，或者轨道打击资格开放、轨道计时不在且有候选。前摇结束转 `signal_loop`。进入循环时，只要当时允许接管就会重置其 60 秒冷却并尝试接管，此处无需再次满足「无士兵／计时不存在」；再按当时轨道资格、计时、重算落点检查来生成光束。成功才排 24–30 秒轨道冷却，否则如果允许接管，把轨道计时补到至少 8 秒。[选招门禁](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L413-L424) [循环入口](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1870-L1877) [执行门禁](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1888-L1921) [生成光束](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L395-L408) [调值](../../../raw/current/scripts/tuning.lua#L8735-L8736) |
| 2. `missiles_pre` | 允许导弹，且可齐射或导弹冷却不在时选中。选招阶段不预检热目标。发射态入场才取热目标并生成三枚，找不到时照样发射，只改用备用落点并标记 `missiles_target_fail`。[选招](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L425-L431) [一波枚数](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L3-L7) [发射与冷却](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1630-L1678) |
| 3. 近身与跃击 | 事件目标为空才退回 `combat.target`，无效实体当场清空。依次试远距且冷却就绪的跃击、踢击连段的随机门（0.5 且冷却就绪）、冷却就绪的跃击、距离合格的砸地，最后是只需跃击资格的兜底。后一条在跃击计时仍存在时也可进入；砸地入选距离是 3 加目标物理半径。[近身选招](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L433-L456) [距离值](../../../raw/current/scripts/tuning.lua#L8717) |

| 执行状态 | 判定、退出与清理 |
|---|---|
| `stomp` 砸地 | 第 27 帧启动踩踏效果、刷新攻击冷却并首次扫描，第 29、30 帧复扫。伤害范围按以机体为中心的 3.3 加受体物理半径复查，而非向请求目标直接结算。伤害和可破坏物共用当次记录，处理可打击单位时排除自己的士兵，但疾跑的螨地爬会走专门的回弹分支。落地同时处理可破坏物及抛物，离态停止踩踏效果。[踩踏帧与退出](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1288-L1349) [碰撞与去重](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L547-L581) [结构清理](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L596-L615) [半径与抛物](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L647-L655) |
| `leap_pre → leap → leap_pst` 跃击 | 前摇存有效目标和位置，第 41 帧刷新攻击及跃击计时，第 42 帧暂改碰撞并禁止打断。空中更新仍有效的目标位置，落地段的第 4、6、7 帧复用砸地扫描，第 8 帧停止移动覆盖。跳跃打断或落地提前退出时走各段的碰撞、马达或效果清理。[前摇](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1353-L1394) [目标更新](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L663-L703) [空中退出](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1433-L1481) [落地段](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1485-L1558) |
| `tantrum_loop` 踢击连段 | 前摇完成后循环 2–3 次，每次第 24、25 帧共享受击记录，临时切为 50 普通、10 位面伤害。第 25 帧末以及中途离态都恢复机体常态伤害。第 8 帧禁止打断，第 23 帧先处理死亡或待关机，再解除保护。[循环次数](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1076-L1083) [判伤与打断](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1096-L1130) [恢复](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1164-L1167) [调值](../../../raw/current/scripts/tuning.lua#L8718-L8722) |
| `missiles → missiles_idle` 导弹齐射 | 单波入态启动每秒一次的重锁任务。机体已死或战斗组件已撤时，任务解除仍有效导弹的实体锁定后取消自身。导弹沿保留点飞行和自行爆炸。发射结束时尚有齐射资格才进间歇，按威胁档算等待。到续射时点仍可齐射且保留上一波的无目标标记时，先尝试跳档，再进 `missiles_pst`。只有当前生命比例满足齐射阈值时才应用下一档。间歇收到受击会转其专用反应，携带原定续射时点。[任务取消](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L172-L182) [导弹取消锁定](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L456-L465) [任务启动](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1670-L1677) [发射退出、间歇与打断](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1697-L1751) [跳档门禁](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1077-L1088) |

### 死亡结算与交接

| 瓦器人的时间点 | 动作与结果 |
|---|---|
| 进入 `death` | 全局死亡事件避开 `dead` 或 `nointerrupt`，相关受保护状态会另外安排退出时的死亡检查。进态停移动，切演出动画及镜头，原地生成 `alterguardian_phase4_lunarrift` 并送进它自己的 `spawn`，先设为不可存档、不可点击且关闭物理。[事件门禁](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L506-L512) [延后检查示例](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1457-L1470) [死亡入态](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1980-L2001) |
| 第 15、40 帧 | 第 15 帧只处理当时的在册无人机，从 `commander` 撤登记并尝试转为可拆残骸。第 40 帧加 `noattack`，把竞技场音乐切到静音档。[时间表](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2008-L2017) [释放实现](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L267-L296) |
| 第 159 帧 | 停机体物理／可点击／存档和后背特效，扩大清理到附近合格的非士兵无人机，再处理机械本体掉落。随后生成三条腿，分别先跟踪后裔再弹出。管理器存在时切换其追踪对象，接着开放后裔的可存档、可点击和物理。[时间表](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2026-L2057) [换追踪](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L450-L463) [腿的跟踪入口](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L191-L199) |
| 第 220 帧／意外离态 | 第 220 帧调用 `ErodeAway` 进入消蚀移除。死亡状态若被强制切走，`onexit` 有单独的恢复分支，会还原机体表现与物理并移除存入 `statemem` 的后裔，包含已经完成追踪切换的情况。正常时间线按上表移交；后裔自己的退场与超新星见 [[reference/stategraphs/SGalterguardian_phase4_lunarrift|后裔状态图]]。[退场帧](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2053-L2059) [消蚀](../../../raw/current/scripts/simutil.lua#L575-L595) [异常离态](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2079-L2097) |

## 常见陷阱与限制

- **选到信号招式只是进入前摇。** 光束生成在 `signal_loop.onenter`，会重找目标。数值、伤害归属和光束生命周期见[[reference/prefabs/wagboss_beam_fx|轨道光束]]。[[reference/prefabs/wagboss-combat-parts|导弹与机械腿]]另有自己的退场逻辑。[执行](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1888-L1921)
- **待关机项由不同回调读取。** 全局 `deactivate` 先排除 `off` 和 `dead`，其余状态带 `nointerrupt` 时才延期并写 `sg.mem.toturnoff`。`idle.onenter` 会读取该项，激活或失控动画结束进入 `idle` 时也走此检查。处于 `leap` 时，由 `animover` 回调在确认动画已结束且未死亡时检查该项。`activate` 敌对分支的第 174 帧及 `losecontrol` 第 96 帧查 `sg.mem.turnoff`。状态图实例从空的 `mem` 开始，在本图及已核对的原版宿主接线中只找到这两处读取，未找到对这个字段的写入。`deactivate` 写的是 `toturnoff`，它的延期请求不会经这两处帧回调结算。[事件写入](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L496-L504) [空闲读取](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L714-L724) [跃击读取](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1459-L1469) [起身读取](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L842-L856) [失控读取](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L929-L942) [实例初始化](../../../raw/current/scripts/stategraph.lua#L332-L345)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对宿主安装、事件与招式门禁、范围与帧时序、退场和后继阶段。
- 未覆盖动画资源帧长的实测、通用受击 helper 的所有分支、派生物最终伤害修正与客户端演出表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
