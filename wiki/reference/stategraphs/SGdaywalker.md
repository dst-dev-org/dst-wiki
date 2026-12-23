---
title: "梦魇疯猪状态图（SGdaywalker、SGdaywalker_imprisoned）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查看梦魇疯猪震柱后如何断链、受寄生暗影骚扰与恢复敌对，以及扑击疲惫、落击塌陷和败北掉落的时间点。"
aliases: ["SGdaywalker", "SGdaywalker_imprisoned", "梦魇疯猪状态图", "梦魇疯猪断链", "梦魇疯猪疲惫", "梦魇疯猪落击", "梦魇疯猪掉落帧"]
tags: [state-machine, creature, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGdaywalker.lua", "stategraphs/SGdaywalker_imprisoned.lua", "stategraphs/SGdaywalker_common.lua", "prefabs/daywalker.lua", "prefabs/daywalker_pillar.lua", "prefabs/eyeofterror_sinkhole.lua", "prefabs/shadow_leech.lua", "components/health.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 梦魇疯猪状态图（SGdaywalker、SGdaywalker_imprisoned）

## 快速判断

- `daywalker` 工厂载入 `SGdaywalker`。柱子绑定使宿主换到 `SGdaywalker_imprisoned`；断链动画结束才切回战斗图，首态为 `tired`。场景及存档见 [[reference/prefabs/daywalker#洞穴选址与震柱|梦魇疯猪遭遇]]。[工厂](../../../raw/current/scripts/prefabs/daywalker.lua#L1298-L1300)、[囚禁换图](../../../raw/current/scripts/prefabs/daywalker.lua#L880-L895)、[获释换图](../../../raw/current/scripts/prefabs/daywalker.lua#L898-L923)
- 转移时分开处理柱链断开、寄生虫阶段和正式开战。战斗图负责给攻击插入结算帧；Brain 的追逐和出招请求见 [[reference/mechanisms/ai/daywalkerbrain#梦魇疯猪的迂回与追击|梦魇疯猪行为树]]。[断链帧与结束](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L395-L418)、[恢复敌对](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L499-L535)、[接收出招](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L45-L54)

## 关键流程

### 断链与恢复敌对

1. 囚禁图的 `idle` 进入时主动检查柱；`pillarvibrating` 也能送入 `struggle3`。后继挣扎循环复查的成立条件为 `resonating ~= 0` 且 `idle == 0`。计数只纳入 6.1 距离内仍以宿主为囚徒的柱，实际共振门禁见 [[reference/prefabs/daywalker-pillar#挖掘降档与震柱释放|柱子的硬质工作与共振]]。[附近柱计数](../../../raw/current/scripts/prefabs/daywalker.lua#L51-L65)、[事件与检查](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L8-L11)、[待机接入](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L29-L66)、[循环复查](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L234-L275)
2. `struggle3_loop_b` 第 8 帧复查全震并处理 `pendingbreak`。有待断标记、仍全震且 `skipsound` 未设置时，记下 `dobreak`，动画结束便直接进入 `chain_break`。后者第 23 帧发 `daywalkerchainbreak` 并生成三只 `shadow_leech`。柱收到事件后去掉链和囚徒关联，并保留对获释个体的追踪。断链图直到动画结束才调用 `MakeUnchained`，撤除无敌、复原四面朝向及碰撞并进入战斗图 `tired`。[确认与跳转](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L236-L275)、[执行帧](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L374-L418)、[寄生虫生成](../../../raw/current/scripts/prefabs/daywalker.lua#L375-L393)、[柱响应](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L744-L757)、[解除囚禁](../../../raw/current/scripts/prefabs/daywalker.lua#L898-L923)
3. `tired` 区分尚未敌对与战斗中疲惫。尚未敌对且仍追踪寄生虫时停回血并在超时保持疲惫，`leechattached` 还可触发附着反应。没有已追踪的虫时，它以全伤害吸收快速回血；达到至少三次已计循环且恢复满血后，清吸收，恢复敌对与 Brain，尝试重选目标并带盯梢起身。寄生虫链另见 [[reference/prefabs/shadow_leech|寄生暗影]]。[追踪与骚扰](../../../raw/current/scripts/prefabs/daywalker.lua#L246-L289)、[恢复 Brain](../../../raw/current/scripts/prefabs/daywalker.lua#L943-L958)、[附着事件](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L110-L116)、[疲惫进入与超时](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L479-L535)

### 扑击、疲惫与落击

| 入口 | 执行与边界 |
|---|---|
| `doattack` | 普通全局请求要求图不忙且未败。落击已解锁、未跑动，且 `nostalkcd` 成立或通过 30% 抽签时进 `attack_slam_pre`，其余进 `attack_pounce_pre`。两路选择时取当前 `combat.target`，扑击预备态仅向仍有效的目标转身。[选择](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L6-L16)、[事件](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L45-L54)、[扑击预备](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1156-L1189) |
| `attack_pounce` | 进入重置攻击冷却。第 0 帧启用早段碰撞攻击，第 5 帧结束；第 12 帧开启恢复窗口并用交叉爪招的伤害做两处圆域判定。计算疲惫时滤除仍有效的小型生物命中项，其余命中集合为空则加疲惫，有剩余则减疲惫；宿主能力开关 `canfatigue` 决定是否实际累积。[扑击 timeline](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1194-L1256)、[疲惫门禁](../../../raw/current/scripts/prefabs/daywalker.lua#L822-L850)、[配置](../../../raw/current/scripts/tuning.lua#L6958-L6969) |
| 带疲惫的受击与起身 | 受玩家正伤害的非远程击打会重排疲惫衰减，且在 `pounce_recovery` 已疲惫时优先尝试电击转换或切 `hit`，之后进入 `tired_pre`；仅跨过阈值本身还要经过状态转换。战斗中疲惫超时受曾否挨打影响；已解锁起身攻击、当前未选择盯梢起身或吼叫时，第 11 帧再查落击目标。[攻击类型与受击](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L19-L25)、[恢复窗口判定](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L85-L107)、[hit 转态](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1105-L1150)、[战斗疲惫](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L489-L522)、[起身分支](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L650-L689) |
| `attack_slam` | 第 26 帧生成 `daywalker_sinkhole`、定位并发 `docollapse`，同时由宿主自己做范围攻击，命中集合过滤后仍有目标则减疲惫。塌陷负责扫描工作目标，只有开裂柱工作量真正归零才走柱体掉表；离开此态清理强制速度并复原默认伤害。[落击帧及复位](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1528-L1584)、[塌陷工作](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L99-L124)、[柱保底特例](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L480) |

### 败北与退场交接

`health` 的 1 点下限送出 `minhealth`。世界填充外，宿主收到回调时如果已敌对、未囚禁且尚未败北，才设 `defeated`；战斗图见该标记才进入 `defeat`。第 36 帧添加 state tag `noattack`，确认已败且尚未掉落后标记、恢复 `despawn` 并掉本体战利品；第 48 帧移除实体 tag `shadow_aligned`。动画结束转 `defeat_idle_pre` 再循环 `defeat_idle`，清场由宿主的计时与休眠回调完成。[生命下限设置](../../../raw/current/scripts/prefabs/daywalker.lua#L1195-L1198)、[生命组件](../../../raw/current/scripts/components/health.lua#L566-L592)、[宿主回调](../../../raw/current/scripts/prefabs/daywalker.lua#L802-L806)、[败北门禁](../../../raw/current/scripts/prefabs/daywalker.lua#L961-L979)、[接收事件](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L122-L126)、[败北状态](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1645-L1724)、[宿主清场](../../../raw/current/scripts/prefabs/daywalker.lua#L808-L817)、[休眠清场](../../../raw/current/scripts/prefabs/daywalker.lua#L1037-L1060)

## 常见陷阱与限制

- `chain_break` 的第 23 帧已处理断链事件，而宿主直到 `animover` 仍用囚禁图。定制放出逻辑时须维持柱回调与宿主换图各自的时点。[时间边界](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L395-L418)
- 梦魇和 [[reference/stategraphs/SGdaywalker2|拾荒疯猪状态图]] 共用 `SGdaywalker_common` 的移动状态构造与部分镜头摇动函数，各自决定出招及掉落。囚禁图单独接电击状态，战斗图另接移动、落水上岸、坠落和电击。[公共构造](../../../raw/current/scripts/stategraphs/SGdaywalker_common.lua#L3-L109)、[囚禁电击](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L422-L444)、[梦魇挂接](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1784-L1807)

## 验证记录

- 源码核验（2026-11-22，Steam buildid 26474873）：宿主加载、柱判定与断链、骚扰及敌对恢复、选招、扑击疲惫、落击和败北节点。
- 未覆盖全部逐帧打断状态、详细电击衔接与动画素材。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
