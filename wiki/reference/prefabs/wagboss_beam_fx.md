---
title: "W.A.R.B.O.T. 轨道光束与机械 Boss 战伴随特效族（wagboss_beam_fx 等 4 注册）"
created: "2026-11-05"
updated: "2026-12-20"
type: prefab
summary: "Wagstaff 机械 Boss 战的 4 个伴随注册：轨道打击光束（FX＋Light＋combat/planardamage 的混合载体，伤害由光束实体自身结算）、机械腿超新星灼烧阻挡的地面喷射标记（弹射落地的是腿本体，本 FX 在阻挡时才出现）、终场演出里被拽走的瓦格斯塔夫联网说话体（自带本地白剪影子层）与其伴随的 containment 装置（官方名'月亮精华提取器'，混合载体）。"
aliases: ["wagboss_beam_fx", "wagboss_robot_leg_fx", "wagstaff_npc_finale_fx", "alterguardian_contained", "轨道打击光束", "机械腿灼烧标记", "瓦格斯塔夫剪影", "月亮精华提取器", "战争瓦器人", "W.A.R.B.O.T.", "颗粒状传输", "机械Boss战特效"]
tags: [prefab, fx, creature, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagboss_beam.lua", "prefabs/wagboss_robot_leg.lua", "prefabs/wagstaff_npc.lua", "stategraphs/SGwagboss_robot.lua", "stategraphs/SGalterguardian_phase4_lunarrift.lua", "stategraphs/SGwagstaff_npc.lua", "components/lunarsupernovablocker.lua", "prefabs/wagboss_util.lua", "prefabs/alterguardian_phase3dead.lua", "components/wagpunk_arena_manager.lua", "components/health.lua", "components/colouradder.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# W.A.R.B.O.T. 轨道光束与机械 Boss 战伴随特效族（wagboss_beam_fx 等 4 注册）

## 快速判断

- 职责与适用：本页收拢机械 Boss 战相关 3 个工厂文件里的 **4 个注册**：`wagboss_beam_fx` 是 W.A.R.B.O.T.（战争瓦器人）轨道打击的光束——**混合载体**，FX 外观之下带 combat/planardamage 真实结算；`wagboss_robot_leg_fx` 是机械腿阻挡月相超新星时的地面喷射标记（纯本地子层伴随的联网壳）；`wagstaff_npc_finale_fx` 是终场演出中瓦格斯塔夫被天体拽走的联网说话体（本地白剪影子层负责"剪影"观感）；`alterguardian_contained` 是官方名"月亮精华提取器"的伴随装置——混合载体，随瓦格斯塔夫 NPC 的工作流出现、收集、erosion 进出场。[beam 注册](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L492)、[leg_fx 注册](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L267)、[finale 注册](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1767)、[contained 注册](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1768)
- 本体辨析：`wagboss_robot`（W.A.R.B.O.T.，官方名见 [po](../../../raw/current/scripts/languages/chinese_s.po#L354189-L354192)）、`wagboss_robot_leg`（机械腿本体，落地后成 `lunarsupernovablocker` 阻挡物）、`wagstaff_npc`／`wagstaff_npc_pstboss`（瓦格斯塔夫 NPC）与 `alterguardian_phase4_lunarrift`（月相天体 Boss）是玩法实体，不在本页覆盖。
- 重要副作用：光束生成后 6 秒执行 `KillFx`。休眠立即移除，清醒时先撤伤害并开始退场。机械腿 FX **无自删**，生命期挂在组件的 source 单槽映射上。`wagstaff_npc_finale_fx` 动画播完会推全局事件 `ms_wagboss_snatched_wagstaff`，驱动竞技场管理器移除 NPC。[计时](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L479-L481) [光束退场](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L393-L419) [NPC 事件](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1583-L1591)
- 修改边界：只覆盖 4 注册的工厂、生成点、父子/跟随与清理；Boss 战状态机全貌、超新星伤害体系（lunarsupernovaburning）、提取器工作流剧情与竞技场管理器不展开。
- 名称：官方名 `ALTERGUARDIAN_CONTAINED`＝"月亮精华提取器"（[po](../../../raw/current/scripts/languages/chinese_s.po#L341259-L341262)）、宿主 `WAGSTAFF_NPC`＝"颗粒状传输"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354319-L354322)）；`WAGBOSS_BEAM_FX`／`WAGBOSS_ROBOT_LEG_FX`／`WAGSTAFF_NPC_FINALE_FX` 无 `STRINGS.NAMES.*` 键，标题中文为已核验效果描述，**非官方译名**。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagboss_beam_fx` | `fn`：Transform／AnimState／SoundEmitter／Light／Network；标签 `FX`＋`NOCLICK`；AnimState `beam_pre`→`beam_loop`＋泛光＋LightOverride 0.3；Light 蓝色（0.01,0.35,1）初始禁用；`animsync` net_bool；`SetPrefabNameOverride("wagboss_robot")`（死亡播报归属）；非专服造本地地面标记子体 | **混合载体**：主模拟加 combat（默认伤害 0）＋planardamage（[TUNING.WAGBOSS_BEAM_PLANAR_DAMAGE＝50](../../../raw/current/scripts/tuning.lua#L8727-L8729)），AOE 由光束自身每帧结算（见导航）。[工厂](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L423-L488)、[结算组件](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L472-L477) |
| `wagboss_robot_leg_fx` | `fxfn`：Transform／AnimState／Network；标签 `FX`＋`NOCLICK`；bank/build `wagboss_leg`、`ground_spray` 循环、贴地＋`LAYER_BACKGROUND` 排序 3＋泛光；非专服加本地子体 `CreateFx2`（`wagboss_lunar_blast/supernova_hit_large`，偏移 0.6）；主模拟仅 `persists=false` | **无自删、无净变量**：方向/显隐全由宿主组件每帧写入；子体与壳都是纯视觉。[工厂](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L228-L262)、[本地子体](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L206-L226) |
| `wagstaff_npc_finale_fx` | `finale_fn`：Transform／AnimState／SoundEmitter／Follower／Network；六向；bank `wilson`、build `wagstaff`、播 `wagstaff_finale`→`wagstaff_finale2`；遮 face/帽子符号并覆盖 `fx_white`；erosion 参数 -1.0（初始隐藏）；talker（chatter）＋npc_talker；非专服造本地剪影子体 | 联网体是"被拽走的瓦格斯塔夫"本体层（可说话、可 Materialize/Brighten）；**剪影观感来自本地子体** `finale_CreateSilhouette`（build `wagstaff_finale`、Hide bgwhite、FinalOffset 1）。[工厂](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1593-L1639)、[剪影子体](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1559-L1575) |
| `alterguardian_contained` | `alterguardian_containedfn`：Transform／AnimState／SoundEmitter／Light／Network；MakeInventoryPhysics(50,.5)；bank/build `alterguardian_contained`、`idle`、erosion -1.0；Light 橙色（255,179,107）初始禁用；主模拟 `persists=false`＋lootdropper＋inspectable＋`erode` 方法，听 `docollect` 事件 | **混合载体**：装置带掉落与光照（收集时亮灯、冬熟节掉 Boss 挂饰），可见状态全由动画与 erosion 事件驱动，无战斗组件。[工厂](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1687-L1716)、[docollect](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1676-L1685) |

## 关联机制导航

### wagboss_beam_fx 的伤害结算归属

[[reference/prefabs/wagboss_robot|战争瓦器人]]进入 `signal_loop` 时，`onenter` 先检查接管资格，满足即刷新接管冷却并尝试接管无人机。随后若仍有轨道打击资格且冷却计时不存在，调用 `TryOrbitalStrike` 重选目标，成功生成光束才设 24–30 秒冷却。[循环入口](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1888-L1921) [生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L395-L408) [冷却调值](../../../raw/current/scripts/tuning.lua#L8736)

搜索先筛 `grouptargeter`。机体场内时检查候选在场内，机体场外时要求水平距离小于 18 单位。结果为空才查当前 `combat.target`，排除已有生命组件且死亡的目标。此回退分支在场内用目标的 x、y 和机体的 z 检查场地。执行时从 n 个合格候选中最多取 `min(6, floor(n / 2) + 1)` 个，每个生成一束，`TrackTarget` 使光束在 `beam_pre` 期间向目标滑移。[距离常量](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L279) [筛选与数量](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L298-L330) [生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L395-L408) [跟踪](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L100-L120)

| 结算分支 | 行为（伤害归属） | 证据 |
|---|---|---|
| 可工作物（CHOP/DIG/HAMMER/MINE/NPC_workable） | `workable:Destroy(inst)`——**破坏归属记在光束实体**；树桩直接移除 | [L193-L201](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L193-L201) |
| 可采集物 | `pickable:Pick(inst)`——采集归属光束 | [L202-L204](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L202-L204) |
| brightmare 类（敌对方） | 回血 `WAGBOSS_BEAM_BRIGHTMARE_HEAL＝5` 并登记月灼源 | [L206-L211](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L206-L211) |
| 有 health 目标·首帧 | `inst.components.combat:DoAttack(v)`——首击走光束的 combat，**0 物理＋50 平面伤害** | [L214-L215](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L205-L234) |
| 有 health 目标·持续 | `health:DoDelta(-CalcLunarBurnTickDamage(v, 40 DPS))`——按帧 tick，每 12 tick 一次可见"脉冲"（overtime=false），并登记 `RegisterLunarBurnSource`；骑乘目标坐骑同步扣血；同时 `MaximizeGrogginess` | [L216-L230](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L205-L234)、[伤害公式](../../../raw/current/scripts/prefabs/wagboss_util.lua#L114-L128) |
| 掉落物 | 停用物理后 `TossLaunch` 弹飞 | [L235-L241](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L235-L241) |

距离驱动的白色加色按 `Remap` 计算并双向去重（epic×0.4、largecreature×0.6）。清醒退场时若仍有加色，安排 0.75 秒淡出。伤害在光束实体结算，死亡播报经 `SetPrefabNameOverride` 记回 `wagboss_robot`。[距离加色](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L268-L287) [淡出](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L313-L341) [播放侧安排](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L393-L410) [名称覆盖](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L449)

### wagboss_robot_leg_fx 的生成时机（Boss 战阶段）

机械腿不是普通落点装饰：W.A.R.B.O.T. 的 `death` 状态把腿本体弹射出去（[SGwagboss_robot L2041-L2043](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2041-L2043)），腿落地后挂 `lunarsupernovablocker`（[MakeLandedAtXZ L43-L68](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L43-L68)；落地判定与 `foot_land` 落地音在 [L70-L106](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L70-L106)）。随后月相天体 Boss 施放超新星时，对范围内带 `lunarsupernovablocker` 的实体逐个 `AddSource`（[SGalterguardian_phase4_lunarrift L226-L228](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L198-L240)）；组件为**每个灼烧源**生成一枚 `wagboss_robot_leg_fx` 子体挂到腿上，按源方向 `atan2` 旋转、同点位则隐藏（[AddSource L27-L46](../../../raw/current/scripts/components/lunarsupernovablocker.lua#L27-L46)）。台账所记"落地喷雾"与源码不符：**落地只有音效，本 FX 是超新星灼烧期间的阻挡标记**。

### wagstaff_npc_finale_fx 与 alterguardian_contained 的载体链

- 终场：月相天体 Boss 的 `finale` 状态生成 finale_fx 并 `AttachToAlter`（父挂 Boss＋`FollowSymbol(player_follow)`，[SG L1563-L1564](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1548-L1596)）；时间线驱动它说话、`Materialize`（erosion 显形 2 秒）、`Brighten`（加白 2 秒）（[Materialize/Brighten](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1466-L1493)）。`animover` 时若 Boss 状态仍在等它，推 `ms_wagboss_snatched_wagstaff`，竞技场管理器监听后移除世界上的瓦格斯塔夫（[wagpunk_arena_manager L1905](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1905-L1905)）。
- 客户端：`OnEntityReplicated` 复制父挂与跟随，剪影子体也挂到 Boss 上并双双登记 `highlightchildren`（[L1507-L1516](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1507-L1534)、[AttachToAlter](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1519-L1534)）；客户端 PostUpdate 把剪影动画对齐到本体 `wagstaff_finale2`（[L1551-L1556](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1551-L1556)）。
- 提取器：瓦格斯塔夫 NPC（pstboss）经 `spawndevice` 事件在身旁 2 格生成装置并同步 erosion（[spawn_device L594-L605](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L594-L605)、[erode 同步 L580-L591](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L580-L591)）；推送点三处——重定位 [L699](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L671-L701)、读档 [L726](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L722-L731)、phase3 残骸处 [alterguardian_phase3dead L127-L136](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L127-L136)。NPC 的 `capture_appearandwork` 超时后对目标推 `orbtaken`、对装置推 `docollect`（[SGwagstaff_npc L433-L442](../../../raw/current/scripts/stategraphs/SGwagstaff_npc.lua#L433-L442)）——装置亮灯播 `collect`，冬熟节额外弹出 `winter_ornament_boss_wagstaff`（[L1676-L1685](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1676-L1685)）。

### 清理路径

| 注册 | 清理方式 | 边界与证据 |
|---|---|---|
| `wagboss_beam_fx` | 6 秒执行 `KillFx`。休眠分支直接 `Remove` 并返回。清醒分支播 `beam_pst`，有地面标记则播 `ground_marker_pst`，撤范围判伤、注销本束光的月灼来源、停循环音并为现有加色安排淡出。随后在 `animover` 或进入休眠时移除。 | `persists=false`。直接移除会触发受体按来源注册的清理，见下文。本地标记子体无独立 Remove，是否随壳回收未核验。[计时](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L479-L481) [KillFx](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L393-L419) [加色淡出](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L313-L341) |
| `wagboss_robot_leg_fx` | 无自删：`RemoveSource` 时 `fx:Remove()`；腿本体被移除时是否随引擎父子回收未核验 | source 是组件上的映射表，源失效/离开范围/停止灼烧都会摘除（[RemoveSource](../../../raw/current/scripts/components/lunarsupernovablocker.lua#L57-L67)、[OnUpdate](../../../raw/current/scripts/components/lunarsupernovablocker.lua#L81-L106)）。 |
| `wagstaff_npc_finale_fx` | 无自删钩子：`finale_OnRemoveEntity` 摘剪影子体与 highlightchildren 登记；Boss 移除时是否随引擎父子回收未核验（[L1495-L1505](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1495-L1505)） | `persists=false`；剪影子体仅本地存在。 |
| `alterguardian_contained` | 有显式 Remove，在共享 `erode` 的 `remove` 分支：`SGwagstaff_npc` 的 `ERODEOUT_DATA` 设 4 秒、`erodein=false`、`remove=true`，`capture_emote` 入态 1 秒时间线推 `doerode`，NPC `donpcerode` 把 `time`／`erodein`／`remove` 透传给 `_device:erode`，结束时 `Remove`；relocate／读档／pstboss 生成仍会重建 | `persists=false`；`erode` 同时按 tick 随机启停 Light／DynamicShadow；具体时间参数与所有路径是否都命中负 `erodein`＋`remove` 未运行核验。[共享 erode](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L306-L365)、[透传](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L579-L591)、[ERODEOUT_DATA](../../../raw/current/scripts/stategraphs/SGwagstaff_npc.lua#L63-L68)、[capture_emote](../../../raw/current/scripts/stategraphs/SGwagstaff_npc.lua#L536-L545) |

## 典型接入

### 复刻"伤害与视觉同体"的 Boss AOE 光束

- 前提与选择：需要 AOE 表现自带真实结算（破坏/采集/伤害记在 FX 而非 Boss）时，复刻 beam 模式：FX 实体挂 combat＋planardamage，`updatelooper` 每帧跑结算函数；死亡归属用 `SetPrefabNameOverride` 记回宿主。
- 生效与撤销：用 `DoTaskInTime` 调度伤害停用及退场。光束在清醒退场时显式注销本束月灼，已有加色经淡出后弹出。原版把光束实体本身作为来源传给 `health:RegisterLunarBurnSource` 和 `colouradder:PushColour`。两组件监听该来源的 `onremove`，因此提前移除光束也会注销它的月灼及加色项目。[月灼登记与注销](../../../raw/current/scripts/components/health.lua#L268-L310) [加色回调](../../../raw/current/scripts/components/colouradder.lua#L1-L8) [加色登记](../../../raw/current/scripts/components/colouradder.lua#L84-L107) [加色回收](../../../raw/current/scripts/components/colouradder.lua#L109-L120) [移除事件](../../../raw/current/scripts/entityscript.lua#L1747-L1753)
- 原版依据：[结算函数](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L153-L311)、[KillFx](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L393-L419)。

```lua
local fx = SpawnPrefab("wagboss_beam_fx")
fx:TrackTarget(target, x, z) -- beam_pre 期间向 target 滑移
```

- 调整与验证：替换点是注册名、伤害调值与结算标签集；`TrackTarget` 只在 `beam_pre` 生效，错过该动画窗口则光束停在原地。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：光束伤害是 Boss 打的。** 首击与破坏都由光束实体的 combat/workable 结算（Boss 不在调用链里）；唯一的回写是死亡播报的名字覆盖。做"受伤来源"统计或战利品判定时要按光束实体处理。
- **边界：`inst.caster` 无赋值点。** 结算里的 `commander:IsSoldier` 豁免分支依赖 `inst.caster`，而全域 `grep -rn "wagboss_beam"` 仅命中注册/依赖/一处生成，**没有任何代码给 beam 写 caster**——士兵豁免实际不可达，复刻时要么补赋值要么删分支（[唯一读取点](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L167-L167)）。
- **边界：机械腿 FX 不是落地喷雾。** 腿落地只播音效（[DoLandingSfx](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L70-L75)）；FX 在超新星灼烧且腿在范围内时才出现，方向背向灼烧源，同一腿对多个源会叠多层。
- **边界：finale 体是联网说话体，剪影才是本地层。** 直接 `SpawnPrefab("wagstaff_npc_finale_fx")` 而不 `AttachToAlter` 会得到一个悬空、erosion 隐藏的实体；专用服务器上没有剪影子体（[非专服分支](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1632-L1635)）。
- **边界：beam 的地面标记只在非专服存在。** `CreateRing` 子体在专服为 nil，客户端靠 `animsync` 净变量 dirty 对齐标记动画时间（[L38-L68](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L38-L68)）；专服只剩联网动画壳与伤害结算。
- **边界：contained 的 Light 由共享 erode 与收集事件共同控制。** 初始或入场 `erodein` 时逐 tick 随机启停 Light／DynamicShadow；`docollect` 点亮收集动画；退场 `erodein=false` 再次渐隐，并在 `remove=true` 时 `Remove`。不能概括成“只有 `docollect` 才开灯”，也不能把 `erode` 当成只改材质。[共享 erode](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L306-L365)、[docollect](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1676-L1685)

## 验证记录

- 源码审阅（2026-11-22，Steam build 26474873）：核对信号循环的出招资格与光束生成、`KillFx` 的清醒与休眠分支，以及光束移除时受体注销月灼与加色的接线。
- 早期覆盖（2026-11-05，Steam build 26335394）：核对四个注册的工厂、生成与跟随、清理链及简中名称。版本沿用记录见页尾。
- 未覆盖：瓦器人战斗图全貌、机械腿本体的落地物理、超新星伤害与月灼抗性、天体后裔其余状态、竞技场和剧情完整流程，以及演出动画资源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/rocky_snip_fx|岩甲 Boss 攻击特效与枯萎变体表现]]（同为 Boss 战 SG 生成 FX；对照"伤害留宿主"与"伤害在 FX"两种归属写法）
- [[reference/prefabs/deerclops_laserscorch|独眼巨鹿激光族]]（同为混合载体激光族，含焦痕/烟尾分层）
- [[reference/prefabs/charlie_boss_aoe_flame_fx|藏影女王 Boss 战表现特效族]]（同为 Boss 战多注册、混合载体伤害归属辨析）
- 返回 [[index/reference/prefabs/fx-creature-index|生物、Boss 与遭遇演出]]（WAGboss 机械 Boss 战）
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 2 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-12）。
