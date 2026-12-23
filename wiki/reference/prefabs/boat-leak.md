---
title: "漏洞（boat_leak）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "船体漏洞实体的两路生成与平台登记、压住如何暂缓失血、船补丁与海带补丁的动作门禁、到期回漏与固定／动态漏洞的读档差异。"
aliases: ["boat_leak", "漏洞", "船体漏点", "船漏水", "踩住漏点", "海带补丁回漏"]
tags: [prefab, lifecycle, state-machine, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_leak.lua", "components/boatleak.lua", "components/hullhealth.lua", "prefabs/boat.lua", "prefabs/yotd_boats.lua", "components/walkableplatform.lua", "physics.lua", "components/moisture.lua", "util/sourcemodifierlist.lua", "prefabs/boatpatch.lua", "components/repairable.lua", "prefabs/sewing_tape.lua", "prefabs/treegrowthsolution.lua", "actions.lua", "componentactions.lua", "brains/waveyjoneshandbrain.lua", "stategraphs/SGwaveyjoneshand.lua", "mainfunctions.lua", "gamelogic.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 漏洞（boat_leak）

## 快速判断

- 职责与适用。`boat_leak` 是单个船体漏洞的世界实体，原位切换为已修补的补丁外观。[[reference/components/boatleak|boatleak 组件]]管理状态，船的 `hullhealth` 按登记的漏洞状态结算失血。[构造](../../../raw/current/scripts/prefabs/boat_leak.lua#L212-L241) [船体结算](../../../raw/current/scripts/components/hullhealth.lua#L68-L95)
- 优先使用。碰撞如何选点、哪些攻击和设施请求动态漏洞，查[[reference/prefabs/boat#漏水生成与修补接入|船体的生成入口]]。修补物的注册、材料和直接修船查[[reference/prefabs/boat-patches|船体修补物]]。
- 重要副作用。压住漏洞使该点暂缓扣血，仍可用补丁。补漏先消耗物品，约 0.4 秒后才切换修复态。海带补丁在切换时按当时的状态定时。[塞漏状态](../../../raw/current/scripts/components/boatleak.lua#L135-L142) [修补时序](../../../raw/current/scripts/components/boatleak.lua#L62-L94) [海带计时](../../../raw/current/scripts/components/boatleak.lua#L251-L260)
- 修改边界。实体初始化、漏洞扫描、扣血与存读档由服务端控制。固定漏洞随船重建，动态漏洞单独存档，读档后需要重新归入当前平台。[端分界](../../../raw/current/scripts/prefabs/boat_leak.lua#L220-L241) [固定存读](../../../raw/current/scripts/components/hullhealth.lua#L256-L287) [动态存读](../../../raw/current/scripts/components/boatleak.lua#L285-L321)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 证据 |
|---|---|---|
| `boat_leak` | `fn` 建立 Transform、AnimState、SoundEmitter、Network；设 `boat_leak` bank、`boat_leak_build` 和常驻标签 `boatleak` 后 `SetPristine`。服务端初始 `persists = false`，挂三组件和漏洞／修复回调，再排一次零延时平台检查。 | [构造与唯一注册](../../../raw/current/scripts/prefabs/boat_leak.lua#L212-L246) |

简中游戏名为“漏洞”。实体按注册名的大写键取名称，简中 `STRINGS.NAMES.BOAT_LEAK` 实译“漏洞”。[取名](../../../raw/current/scripts/entityscript.lua#L840-L844) [简中译文](../../../raw/current/scripts/languages/chinese_s.po#L342500-L342502)

## 漏洞从生成到移除

### 固定点与事件生成

- **固定漏洞。** `hullhealth` 为船初始化 6 个漏位。碰撞路径累计选中位置的损伤，满足小漏阈值且船未标记 `leakproof` 时，`RefreshLeakIndicator` 创建或复用该点实体，按小／中漏阈值切态。首建定位、`SetBoat`、登记 `leak_indicators`，并监听实体移除以清掉该槽；碰撞也可以把已修好的实体切回漏态。[六个漏位](../../../raw/current/scripts/components/hullhealth.lua#L17-L42) [生成和清槽](../../../raw/current/scripts/components/hullhealth.lua#L97-L134) [碰撞刷新入口](../../../raw/current/scripts/components/hullhealth.lua#L187-L200)
- **动态漏洞。** 常规船和龙蝇船的 `spawnnewboatleak` 监听器收到 `data.pt` 时，把落点的 `y` 置零，生成并定位实体，设 `isdynamic = true`，再 `SetBoat`、应用 `data.leak_size`、登记到 `leak_indicators_dynamic`，有 `walkableplatform` 时显式加入平台跟随。`isdynamic` 的 setter 同时打开 `persists`。[常规船](../../../raw/current/scripts/prefabs/boat.lua#L188-L207) [龙蝇船](../../../raw/current/scripts/prefabs/yotd_boats.lua#L299-L319) [持久化属性](../../../raw/current/scripts/components/boatleak.lua#L9-L25)
- **防漏例外。** 草筏和水獭掠夺者草筏的事件监听改为按请求的漏点大小直接扣血。海冰仍走动态生成；漏洞在零延时检查中发现当前平台 `leakproof` 或没有平台就移除。这个兜底只在构造时排一次，结算按船的登记表读取实体状态。[草船分支](../../../raw/current/scripts/prefabs/boat.lua#L215-L227) [草筏监听](../../../raw/current/scripts/prefabs/boat.lua#L836-L845) [水獭筏监听](../../../raw/current/scripts/prefabs/boat.lua#L1210-L1218) [海冰监听](../../../raw/current/scripts/prefabs/boat.lua#L1351-L1359) [兜底条件](../../../raw/current/scripts/prefabs/boat_leak.lua#L47-L54) [任务注册](../../../raw/current/scripts/prefabs/boat_leak.lua#L237-L243)

### 压住、修补与拆除

- **压住。** `FindLeakBlocker` 每次更新在漏洞周围半径 0.4 搜索标签满足条件的玩家、生物或物品，排除 FX、NOCLICK、DECOR、INLIMBO、flying。命中者使漏洞进 `_plugged`，离开后恢复原漏态；命中者可受潮，物品还可能被弹出。船每秒累加有效登记实体的漏水损伤，小漏 0.5、中漏 1，`_plugged` 与修复态计 0。被压住时 `boat_leak` 标签保留。[范围与扫描](../../../raw/current/scripts/prefabs/boat_leak.lua#L113-L159) [抖动与弹出](../../../raw/current/scripts/prefabs/boat_leak.lua#L174-L209) [压住状态](../../../raw/current/scripts/components/boatleak.lua#L181-L232) [每秒结算](../../../raw/current/scripts/components/hullhealth.lua#L36-L43) [每点伤害](../../../raw/current/scripts/components/hullhealth.lua#L68-L95)
- **对漏洞补漏。** `boatpatch` 组件的候选分支检查物品 `boat_patch` 和目标 `boat_leak` 标签；`REPAIR_LEAK` 执行时要求物品存在、目标仍有 `boatleak` 组件及 `boat_leak` 标签。木船上两类补丁都能堵漏洞。`BoatLeak:Repair` 先向漏洞当前平台尝试 `repairable:Repair`，材料匹配且船能接受修复时由船回血并消耗补丁，失败则由漏洞消耗一件。直接对船的 `REPAIR` 另走材料和 `healthrepairable` 的候选门禁，结算只调用船的 `repairable`。[补漏候选](../../../raw/current/scripts/componentactions.lua#L1079-L1083) [执行](../../../raw/current/scripts/actions.lua#L4924-L4928) [消费](../../../raw/current/scripts/components/boatleak.lua#L62-L94) [满血分支](../../../raw/current/scripts/components/repairable.lua#L106-L115) [材料与消费](../../../raw/current/scripts/components/repairable.lua#L148-L182) [直接修船候选](../../../raw/current/scripts/componentactions.lua#L1688-L1709) [直接修船执行](../../../raw/current/scripts/actions.lua#L984-L1000)
- **切换修复态。** 木船的 WOOD 与船补丁匹配，海带补丁的 KELP 在木船上只堵漏。两者消耗后播放收尾动画，0.4 秒后分别切为 `repaired`（无到期任务）和 `repaired_kelp`。切态时移除 `boat_leak`、添加 `boat_repaired_patch`，停水声与扫描，清掉对目标的潮湿加成。缝纫胶带走 `repaired_tape`；树果酱走 `repaired_treegrowth`，依次播完 `pre_idle`、`idle` 后移除漏洞实体。[船用材料](../../../raw/current/scripts/prefabs/boat.lua#L572-L577) [船补丁](../../../raw/current/scripts/prefabs/boatpatch.lua#L69-L74) [海带补丁](../../../raw/current/scripts/prefabs/boatpatch.lua#L105-L113) [修复切态](../../../raw/current/scripts/components/boatleak.lua#L87-L121) [停止扫描](../../../raw/current/scripts/prefabs/boat_leak.lua#L26-L45) [缝纫胶带](../../../raw/current/scripts/prefabs/sewing_tape.lua#L39-L40) [树果酱](../../../raw/current/scripts/prefabs/treegrowthsolution.lua#L70-L78) [四类修复态](../../../raw/current/scripts/components/boatleak.lua#L234-L260)
- **拆补丁与沉没。** 海妖船长手选中带 `boatleak` 组件和 `boat_repaired_patch` 标签的目标，且平台搜索范围内最低理智比例不高于 25% 时，请求 `UNPATCH`。执行时按到期计时任务是否仍在分支：有计时任务就直接回 `small_leak`，无掉落；否则按当前 build 弹出缝纫胶带或船补丁，掉落物有 `healthrepairvalue` 时按该值对当前船体扣血，再回小漏。船被移除时，平台清理会把船面搜索范围内符合清理条件的漏洞实体移除，包括已修复态；动态表遇失效实体会跳过。[补丁目标](../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L28-L30) [搜索理智](../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L46-L55) [AI 请求](../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L101-L107) [执行状态](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L7-L12) [拆补丁结算](../../../raw/current/scripts/actions.lua#L5384-L5419) [船体移除](../../../raw/current/scripts/components/walkableplatform.lua#L24-L49) [扫描与销毁](../../../raw/current/scripts/components/walkableplatform.lua#L77-L98) [销毁回退](../../../raw/current/scripts/physics.lua#L210-L219) [无效项处理](../../../raw/current/scripts/components/hullhealth.lua#L81-L90)

### 海带补丁到期与读档

1. **计时取哪个状态。** `repaired_kelp` 切换当时只有 `current_state == "med_leak"` 才取 **0.5 天**，`small_leak` 与两种 `_plugged` 都取 **0.75 天**。因此按下补漏后、切态前踩住或离开中漏，能改变计时分支。[延时](../../../raw/current/scripts/components/boatleak.lua#L87-L94) [状态判断](../../../raw/current/scripts/components/boatleak.lua#L251-L260) [时长](../../../raw/current/scripts/tuning.lua#L8287-L8288)
2. **正常到期先记为中漏。** 到期回调清掉计时任务引用、播 `pre_timeout`，同时直接把 `current_state` 写成 `med_leak`，船体下一次结算与存档可读到中漏，实体仍保留 `boat_repaired_patch` 标签。若 `UNPATCH` 在这段时间内对船上的该漏洞实际结算，会走无计时分支，抛出船补丁并先切到小漏。到期时还另排了一个任务，等待动画长度加 2 帧；它没有登记为 `_repaired_timeout_task`，切到小漏时仍会保留。若此时实体和组件仍存续，任务会尝试生成 `repaired_kelp_timeout_fx`，并经 `SetState` 切到中漏。没有提前拆除时，漏水扫描也在这一步重新启用。`LongUpdate` 发现时间已经耗尽时直接调用生成特效和切态的回调。[到期实现](../../../raw/current/scripts/components/boatleak.lua#L33-L60) [余时与取消](../../../raw/current/scripts/components/boatleak.lua#L131-L155) [拆补丁结算](../../../raw/current/scripts/actions.lua#L5393-L5419) [中漏回调](../../../raw/current/scripts/components/boatleak.lua#L193-L220) [LongUpdate](../../../raw/current/scripts/components/boatleak.lua#L323-L337)
3. **固定漏洞随船存。** `hullhealth` 仅记录仍有效的固定点实体，保存槽位、累计损伤、原样状态及补丁剩余时间。`LoadPostPass` 恢复累计损伤并按该槽重建，再恢复状态与剩余时间。存下 `_plugged` 的固定漏洞会先恢复该状态，由阻塞扫描重算是否仍压住；重建坐标会重新抽取位置偏差。[位置与重建](../../../raw/current/scripts/components/hullhealth.lua#L97-L134) [随船存读](../../../raw/current/scripts/components/hullhealth.lua#L256-L287) [解除阻塞](../../../raw/current/scripts/prefabs/boat_leak.lua#L116-L137)
4. **动态漏洞单独存。** 实体走世界持久化，组件将 `_plugged` 归一为相应未塞状态，再记录该状态和补丁剩余时间。世界加载流程先实例化实体并扫描平台，组件延时用当前平台还原贴图与状态、重新登记，找不到平台则移除。两路存档均可恢复普通倒计时的剩余时间；若存档时仍是 `pre_timeout` 开始后写入的中漏状态，则直接恢复中漏，档内已无到期任务。[世界存档门禁](../../../raw/current/scripts/mainfunctions.lua#L1112-L1120) [世界读档顺序](../../../raw/current/scripts/gamelogic.lua#L613-L629) [动态存读](../../../raw/current/scripts/components/boatleak.lua#L285-L321) [到期保存态](../../../raw/current/scripts/components/boatleak.lua#L48-L60)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 条件与证据 |
|---|---|---|
| 组件：`boatleak` | 状态、贴图、补丁计时和动态持久化；从船继承漏洞 build 与 override。 | 服务端，`SetBoat` 在首次切态前执行。[[reference/components/boatleak]] [挂载](../../../raw/current/scripts/prefabs/boat_leak.lua#L230-L241) [贴图继承](../../../raw/current/scripts/components/boatleak.lua#L263-L273) |
| 组件：`updatelooper`、`inspectable`、`hauntable` | `updatelooper` 常驻；`onsprungleak` 挂检查和作祟并扫描阻塞，`onrepairedleak` 停扫描、卸两组件，并挂 `NOCLICK`、`NOBLOCK`。 | 服务端运行期。[[reference/components/updatelooper]]、[[reference/components/inspectable]]、[[reference/components/hauntable]] [回调](../../../raw/current/scripts/prefabs/boat_leak.lua#L10-L45) |
| 组件：`lootdropper` | 给 `UNPATCH` 的补丁抛出分支提供 `FlingItem`。 | 服务端常驻。[[reference/components/lootdropper]] [挂载](../../../raw/current/scripts/prefabs/boat_leak.lua#L230-L239) [消费](../../../raw/current/scripts/actions.lua#L5389-L5419) |
| 平台与船体 | 生成、跟随、漏水伤害、随船清理。 | [[reference/prefabs/boat]]、[[reference/prefabs/yotd-boats]]、[[reference/components/hullhealth]]、[[reference/components/walkableplatform]]。 |
| 相关 Prefab 与资源 | 压住时刷 `splash`，海带到期尝试刷 `repaired_kelp_timeout_fx`；基础漏水 bank 和通用／古董船 build 有明确资源声明。 | [[reference/prefabs/splash]]、[[reference/prefabs/boat_grass_erode|草／海带船侵蚀与垫料特效]] [压住水花](../../../raw/current/scripts/components/boatleak.lua#L181-L189) [到期特效生成](../../../raw/current/scripts/components/boatleak.lua#L33-L45) [漏洞动画资源](../../../raw/current/scripts/prefabs/boat_leak.lua#L1-L6) [古董船覆盖](../../../raw/current/scripts/prefabs/boat.lua#L962-L973) |

## 常见陷阱与限制

- 单独用 `SpawnPrefab("boat_leak")` 只能创建实体。船的每秒失血取自己的登记表；要复用原版动态入口，应在支持该事件的船上用 `spawnnewboatleak`，提供船面上的 `pt` 和 `leak_size`。[原版接入](../../../raw/current/scripts/prefabs/boat.lua#L188-L207) [扣血来源](../../../raw/current/scripts/components/hullhealth.lua#L68-L95)
- 补漏后的 0.4 秒内，`boat_leak` 标签尚未撤掉。修补请求本身没有给漏洞加锁；在这段时间再次通过服务端门禁，就可能再次消耗补丁。直接移除活跃漏洞时，实体的 `onremove` 会清掉用该实体作为来源的潮湿加成。[扣料和延时](../../../raw/current/scripts/components/boatleak.lua#L62-L98) [潮湿来源](../../../raw/current/scripts/prefabs/boat_leak.lua#L142-L151) [潮湿修饰器](../../../raw/current/scripts/components/moisture.lua#L313-L326) [来源移除监听](../../../raw/current/scripts/util/sourcemodifierlist.lua#L64-L92) [实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754)

## 验证记录

- 源码审阅：2026-11-26，Steam build 26474873。核对 `boat_leak` 工厂与简中名称、固定／动态生成与清理、阻塞与按点扣血、补漏和直接修船门禁、海带到期时拆除与存读档分支。
- 范围缺口：事件发起方及各船体完整工厂见相关页；未检查动画包内容、引擎内部调度和联机表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]
