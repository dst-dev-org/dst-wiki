---
title: "hounded"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界级猎犬袭击组件：等待→警告→分批放狗的状态机，按玩家年龄/聚团定波次，支持季节变体、地表青年座狼升级、洞穴蠕虫首领覆写、断线重连的波次保存与地点豁免。"
aliases: ["猎犬袭击", "狗群波次", "hounded"]
tags: [component, creature, state-machine]
size_class: complex
dst_build: "steam-buildid:27519578"
sources: ["components/hounded.lua", "prefabs/cave.lua", "prefabs/worm_boss.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# hounded

## 快速判断

- 职责与适用：世界级组件（仅主端），地表与洞穴各一份（[forest](../../../raw/current/scripts/prefabs/forest.lua#L646)、[cave](../../../raw/current/scripts/prefabs/cave.lua#L553-L555)，洞穴装配用 `SetSpawnData(wormspawn)` 换成蠕虫波数据）；按平均玩家年龄自动升级波次强度。
- 优先使用：改难度走世界事件 `hounded_setdifficulty`（never/rare/default/often/always，[L651-L663](../../../raw/current/scripts/components/hounded.lua#L651-L663)、[L720-L726](../../../raw/current/scripts/components/hounded.lua#L720-L726)）；暂停/恢复用 `pausehounded`/`unpausehounded`（带 source 的 SourceModifierList，[L612-L622](../../../raw/current/scripts/components/hounded.lua#L612-L622)）。
- 重要副作用：给陆上玩家推 `houndwarning`（HOUNDWARNINGTYPE LVL1~4，[constants](../../../raw/current/scripts/constants.lua#L2461)）与警告语音；洞穴蠕虫波在警告声里伴随 `ms_miniquake`（[L901-L903](../../../raw/current/scripts/components/hounded.lua#L901-L903)）；释放的猎犬默认 `SuggestTarget` 目标玩家。
- 修改边界：生成数与间隔全由 `_spawndata` 表驱动，`SetSpawnData` 可整体替换（洞穴 wormspawn 见 [cave.lua](../../../raw/current/scripts/prefabs/cave.lua#L240)）；组件不管猎犬 AI 与掉落。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `_spawndata` 默认结构 | `base_prefab/winter_prefab/summer_prefab/upgrade_spawn`、`attack_levels`（warnduration+numspawns）、`attack_delays`、`warning_speech`、`warning_sound_thresholds`、`ShouldUpgrade(amount, wave_pre_upgraded)`、可选 `specialupgradecheck` | 默认 `hound`／`icehound`／`firehound`／`warglet`，等级 intro→crazy。`ShouldUpgrade` 的第一项返回值决定是否升级，后两项可指定扣多少名额及预升级标记。[默认表](../../../raw/current/scripts/components/hounded.lua#L44-L94)、[返回值处理](../../../raw/current/scripts/components/hounded.lua#L945-L971) |
| `SetSpawnData(data)` | 同上结构 | 装配期调用（洞穴在装配行即调）；影响后续所有波次的 prefab 与节奏（[L748-L750](../../../raw/current/scripts/components/hounded.lua#L748-L750)）。 |
| `SpawnModeNever/Light/Normal/Med/Heavy` | — | `never` 关闭；`light/med/heavy` 用 constant 模式固定延迟与警告时长；`normal`（escalating）按平均玩家年龄 <8/25/50/100 天分档（[L790-L821](../../../raw/current/scripts/components/hounded.lua#L790-L821)、[L120-L140](../../../raw/current/scripts/components/hounded.lua#L120-L140)）。 |
| `SetSummerVariant(bool)` / `SetWinterVariant(bool)` | — | 开关季节变体（`hounded_setsummervariant`/`setwintervariant` 世界事件驱动，[L679-L693](../../../raw/current/scripts/components/hounded.lua#L679-L693)）；按 `TUNING.HOUND_SPECIAL_CHANCE`（夏季 ×1.5）掷出时冬/春出 icehound、夏/秋出 firehound（[L395-L425](../../../raw/current/scripts/components/hounded.lua#L395-L425)、[tuning](../../../raw/current/scripts/tuning.lua#L1491)）。 |
| `SetWaveOverrideSettings({wavetype, setting})` | 洞穴蠕虫首领预升级设置 | `hounds_worm_boss_setdifficulty` 将难度映射为 `0`、`0.5`、`1`、`2` 或 `9999`。`wormspawn.specialupgradecheck` 决定预升级，设置为 `0` 时即使存在已存首领记录也不会选中。[难度映射](../../../raw/current/scripts/components/hounded.lua#L665-L677)、[写入](../../../raw/current/scripts/components/hounded.lua#L786-L788)、[洞穴门禁](../../../raw/current/scripts/prefabs/cave.lua#L265-L285) |
| `hounded_storeupgraded` 事件 | 上行实体 | 蠕虫首领被收进包裹时保存其记录，并重排波次。规划时若已有该记录，倒计时乘 `UPGRADEDSPAWN_NOTKILLED_DELAY_MULT`（`1/6`）。释放时选中升级且找到落点，才用 `SpawnSaveRecord` 并清除记录。[推送](../../../raw/current/scripts/prefabs/worm_boss.lua#L569)、[保存与调度](../../../raw/current/scripts/components/hounded.lua#L695-L698)、[倍率](../../../raw/current/scripts/components/hounded.lua#L20)、[规划时应用](../../../raw/current/scripts/components/hounded.lua#L185-L189)、[还原](../../../raw/current/scripts/components/hounded.lua#L427-L436) |
| `GetWorldEscalationLevel()` | → attack_levels 条目 | 与 CalcEscalationLevel 同档位，注释说明供树石 loot 数据使用（[L752-L768](../../../raw/current/scripts/components/hounded.lua#L752-L768)）。 |
| `ForceReleaseSpawn(target)` / `SummonSpawn(pt, radius_override)` / `ForceNextWave()` | 调试/强制入口 | 直接生成一只攻击目标的狗／在指定点半径内生成／立即打完当前波（[L823-L841](../../../raw/current/scripts/components/hounded.lua#L823-L841)）。 |
| `GetTimeToAttack` / `GetWarning` / `GetAttacking` | 读取器 | 外部 UI/模组查询倒计时与阶段；`GetAttacking` ＝ 倒计时到点**且已规划**（`_timetoattack <= 0 and _attackplanned`）（[L736-L746](../../../raw/current/scripts/components/hounded.lua#L736-L746)）。 |
| OnSave/OnLoad | 全局倒计时＋`missingplayerspawninfo`（按 userid） | 离线玩家的在途波次保存，重连经 `_delayedplayerspawninfo` 续放；读档保底警告期至少 5 秒（[L534-L582](../../../raw/current/scripts/components/hounded.lua#L534-L582)、[L1125-L1166](../../../raw/current/scripts/components/hounded.lua#L1125-L1166)）。 |

## 关键流程

### 一次袭击的生命周期

1. 规划 `PlanNextAttack`：清地点豁免、escalating 时按平均年龄换档，取 `attack_delays` 基数＋方差为倒计时；无玩家时每秒重试；存档已带 `attackplanned=true` 的波次按原值恢复；存档标记为 false／缺失而倒计时仍 >0 时走早退路径——26474873 起在该分支补置 `_attackplanned = true`（旧版不补记，`GetAttacking()` 保持 false、袭击循环不推进）（[L162-L205](../../../raw/current/scripts/components/hounded.lua#L162-L205)）。
2. 警告：倒计时进入 `warnduration` 后置 `_warning`，按剩余时间分档播 `houndwarning`（<30s 每 0.3~1.3s）并定期警告语音；蠕虫波警告间隔额外 +4s（[L1088-L1116](../../../raw/current/scripts/components/hounded.lua#L1088-L1116)）。
3. 组波 `GetWaveAmounts`：20 距离内玩家成组；每玩家按**自己**年龄取数量，组内总量按 `n^(1/(0.95+0.05n))` 削峰；按 [[reference/components/houndedtarget]] 的 `GetTargetWeight` 加权分摊；`IsHoundThief` 的玩家（偷狗贼）被重分配额外目标，上限 `max_thieved_spawn_per_thief`（洞穴装配设为 1）（[L207-L341](../../../raw/current/scripts/components/hounded.lua#L207-L341)、[L28](../../../raw/current/scripts/components/hounded.lua#L28)）。
4. 释放 `HandleSpawnInfoRec`：按组平均年龄用 `0.5–8` 秒间隔逐次放怪。每次先选目标。配置 `upgrade_spawn` 和 `ShouldUpgrade` 时，以该目标的剩余名额调用回调，随后扣名额并尝试释放。[放怪调度](../../../raw/current/scripts/components/hounded.lua#L928-L992)
   - **地表默认。** 剩余 `5`、`6`、`7`、至少 `8` 个名额时，升级几率分别为 `5%`、`15%`、`30%`、`70%`。选中升级时扣 `5` 个名额，并尝试释放一只 [[reference/prefabs/warglet|青年座狼]]。默认回调不检查预升级标记。例如同一目标剩 `10` 个名额，若两次选中该目标并分别掷中 `70%`、`5%` 的升级判定，就会先后各扣 `5` 个名额。目标通过释放门禁且找到落点才会尝试创建实体，失败也保留已扣除的名额。[升级种类](../../../raw/current/scripts/components/hounded.lua#L47-L50)、[默认概率](../../../raw/current/scripts/components/hounded.lua#L82-L93)、[扣名额并释放](../../../raw/current/scripts/components/hounded.lua#L952-L975)、[出生点与放怪](../../../raw/current/scripts/components/hounded.lua#L427-L470)
   - **洞穴覆写。** 洞穴通过 `SetSpawnData(wormspawn)` 换成自己的生成规则。若规划阶段标记了 `available`，洞穴回调返回当前目标的全部剩余名额作为扣除量，并把标记转成 `used`。组件在尝试释放 `worm_boss` 前清除当前波和在途玩家的预升级标记。[洞穴装配](../../../raw/current/scripts/prefabs/cave.lua#L553-L555)、[升级种类](../../../raw/current/scripts/prefabs/cave.lua#L242-L245)、[规划时选中](../../../raw/current/scripts/components/hounded.lua#L180-L184)、[洞穴预升级](../../../raw/current/scripts/prefabs/cave.lua#L265-L285)、[扣除量和标记](../../../raw/current/scripts/prefabs/cave.lua#L314-L321)、[标记消费与释放](../../../raw/current/scripts/components/hounded.lua#L952-L971)
5. 收尾：组队列清空后 `PlanNextAttack` 排下一波（[L1083-L1087](../../../raw/current/scripts/components/hounded.lua#L1083-L1087)）。

### 地点豁免

释放与警告只面向 `_targetableplayers` 为 nil 或 `"land"` 的玩家；分 `"arena"`（瓦冈朋克竞技场）、`"vault"`、`"charliearena"`、`"water"` 四类，每次警告/释放前刷新（[L624-L649](../../../raw/current/scripts/components/hounded.lua#L624-L649)、[L460-L470](../../../raw/current/scripts/components/hounded.lua#L460-L470)）。

## 常见陷阱与限制

- **波次强度看平均年龄，数量看个人年龄**：升级 delay 用平均值、`CalcPlayerAttackSize` 用个人值；新玩家在组里会把整组波拉低到 intro 数量（[L120-L149](../../../raw/current/scripts/components/hounded.lua#L120-L149)）。
- **玩家中途退出会留"在途狗"**：退出时 `SavePlayerSpawnInfo` 把剩余数量存进 missingplayerspawninfo，重连后由 `_delayedplayerspawninfo` 单独走一套倒计时与警告（不与其他玩家合波）（[L570-L582](../../../raw/current/scripts/components/hounded.lua#L570-L582)、[L999-L1048](../../../raw/current/scripts/components/hounded.lua#L999-L1048)）。
- **暂停语义不对称**：`pausehounded` 在未进警告时冻结倒计时；已进警告或已有在途波则继续（[L1057-L1062](../../../raw/current/scripts/components/hounded.lua#L1057-L1062)）。
- **出生点失败不重试**：扣名额和预升级标记消费都早于 `ReleaseSpawn`。找不到合法出生点时本次没有产物，先前的扣除照常生效。已保存的升级实体记录在找到落点后才可能被读取消费。[扣除和释放](../../../raw/current/scripts/components/hounded.lua#L952-L971)、[落点与存档记录](../../../raw/current/scripts/components/hounded.lua#L427-L458)

## 验证记录

- 源码审阅：2026-10-28，steam-buildid:26230496。覆盖组件全文、cave/forest 装配与 wormspawn 数据、worm_boss 存取事件、HOUND_SPECIAL_CHANCE/HOUNDWARNINGTYPE 常量；未覆盖 wormspawn 表逐字段与 warglet prefab 细节。
- 2026-11-22，Steam build `26474873` 源码核对地表默认升级、洞穴预升级覆写、名额扣除与实体还原门禁。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、Lua 语法探测通过（见批级记录）。

相关：[[reference/components/houndedtarget]]、[[reference/components/luckuser]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：语义修订——`PlanNextAttack` 存档恢复早退路径补 `_attackplanned = true`（存档标记为假／缺失而倒计时仍 >0 时，旧版读档后 `GetAttacking()` 保持 false、袭击不推进；带 true 的存档不受影响），读取器条目补该语义；锚点迁移 19 处。依据：[C-1](../../updates/build-26474873/detail-components.md)；本页升版与批次记录见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-01）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
