---
title: "附身座狼喷焰与灼烬（warg_mutated_breath_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "会结算伤害的地面火焰：主模拟 combat／planardamage 逐帧 AOE、超冷降温，灼烬可结冰打滑；同文件另有 warg_mutated_ember_fx，薇洛暗焰喷射与突变秃鹫火墙复用同一工厂。"
aliases: ["warg_mutated_breath_fx", "warg_mutated_ember_fx", "附身座狼喷焰", "座狼喷火特效", "突变座狼火墙", "冰烬", "warg flame fx"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/warg_mutated_fx.lua", "stategraphs/SGwarg.lua", "stategraphs/SGbuzzard.lua", "prefabs/flamethrower_fx.lua", "prefabs/willow_ember.lua", "prefabs/warg.lua", "prefabs/buzzard.lua", "components/combat.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 附身座狼喷焰与灼烬（warg_mutated_breath_fx）

## 快速判断

- [[reference/prefabs/mutatedwarg|附身座狼]]喷焰吐息落地后形成**会攻击的地面火焰**。联网 FX 壳挂 `updatelooper`，主模拟挂 `combat`、`planardamage`，通过 `combat:DoAttack` 结算伤害并施加超冷。同文件注册 `warg_mutated_ember_fx`，地面灼烬在结冰分支可造成打滑。[主体简中名](../../../raw/current/scripts/languages/chinese_s.po#L348875-L348877)、[注册](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L595-L596)、[伤害](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L46-L113)、[灼烬结冰](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L538-L546)
- 优先使用：查"地面持续火焰／火墙／冰面打滑"选本页；三个原版生成者（座狼、秃鹫、薇洛暗焰喷射）见关联机制导航。
- 重要副作用：判伤条件为 hit_tick+10<tick（高焰 +15），逐帧更新时相邻命中至少隔 11／16 tick；温度高于 -2 时才降到 `MUTATED_WARG_COLDFIRE_TEMPERATURE(-2)`；秃鹫路径灼烬带 slipperyfeettarget 打滑。[超冷与命中](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L88-L99)、[打滑](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L524-L546)
- 修改边界：伤害结算在主模拟；亮度渐变（brightness netvar）双端消费、灰烬 fizzle 小特效仅非专服；实体 `persists=false` 且成对池化，存档不保存。[端分界](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L304-L317)、[fizzle 专服跳过](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L425-L427)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `warg_mutated_breath_fx` | fn：Transform＋AnimState＋SoundEmitter＋Network → bank/build `warg_mutated_breath_fx` 播 `flame1_pre`、bloom → brightness net_tinybyte（0-7）→ FX／NOCLICK、updatelooper → SetPristine → 客户端监听 brightnessdirty 早退 → 主模拟 combat（默认 20）／planardamage（30）、animqueueover 回池、暴露 SetFXOwner／RestartFX／ConfigureDamage／ExtendFx → 追加 `flame1_loop`（显式循环） | 动画与寿命按 RestartFX 参数重配；`flame{n}_pre→_loop(true)→KillFX 播 _pst`。[工厂](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L287-L337)、[RestartFX](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L224-L268) |
| `warg_mutated_ember_fx` | emberfn：Transform＋AnimState＋Network → 同 bank/build、播 `ember1_ground`（显式循环）、OnGround 背景层 SortOrder 3、隐藏 `iced` 层 → fade／fizzle net_smallbyte → updatelooper → SetPristine → 客户端监听 fadedirty 早退 → 主模拟 `persists=false`、暴露 SetFXOwner／RestartFX／KillFX／SetIced | 无 combat；`SetIced` 显示 iced 层并挂 slipperyfeettarget（仅 iced 路径）。[工厂](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L548-L591)、[SetIced](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L538-L546) |

两个注册名均无 NAMES 条目；标题中文为已核验效果描述，非官方译名。

## 关联机制导航

### 喷焰伤害与宿主（warg_mutated_breath_fx）

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 伤害结算：OnUpdateHitbox | 逐帧以自身为圆心以 `0.9×scale+3` 粗查 `_combat`，实际命中距离严格小于 `0.9×scale+目标物理半径`（padding 3 不参与判伤）；优先取有效 `attacker` 的 `combat`，缺失时回退到焰自身组件。`owner` 与 `attacker` 不同的路径还需通过独立的 `owner` 有效性检查，并可把有 `weapon` 的 `owner` 传给 `DoAttack`。`ConfigureDamage` 临时覆盖实际选中的攻击组件 | 每目标按 `hit_tick+10<tick`（tallflame +15）限频；`targets` 表由同一轮攻击共享，跨焰防重复 | [结算](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L46-L113)、[限频帧](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L39-L44)、[ConfigureDamage](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L277-L281) |
| 目标筛选：RegisterFindTags | notplayer 路径排除 lunar_aligned；PVP 排除 wall；PVE 排除 player——即座狼焰可烧玩家、薇洛焰 PVE 不烧玩家 | 按 `attacker` 是否玩家与 PVP 设置选三组之一，注册后缓存 | [三组标签](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L13-L37) |
| 生成者：SGwarg flamethrower_pre/loop/pst | 附身座狼（`canflamethrower`）扇形 -45°~45° 多距离布焰（`SpawnBreathFX`，dist 4-9，nofade/latefade 按距离）；近距空档由 SG 自身 `DoFlamethrowerAOE` 补刀；灼烬由 `SpawnCloseEmberFX` 直接生成 ember（nofade） | 座狼有效且有 `combat` 时，地面焰读取该组件的实时值。前摇、循环设普通基础伤害 `20`，位面基础值 `30`。正常退出循环进入收尾前恢复普通基础值 `50`，收尾第 `0`、`3` 帧继续布焰，仍活跃的余焰也按命中时的宿主值计算。 | [[reference/prefabs/mutatedwarg#喷焰余焰判伤与踉跄|附身座狼喷焰状态与冷却]]。[布焰](../../../raw/current/scripts/stategraphs/SGwarg.lua#L61-L87)、[前摇伤害](../../../raw/current/scripts/stategraphs/SGwarg.lua#L870-L873)、[循环伤害](../../../raw/current/scripts/stategraphs/SGwarg.lua#L954-L956)、[恢复与收尾布焰](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1070-L1097)、[宿主位面伤害](../../../raw/current/scripts/prefabs/warg.lua#L992-L994)、[普通基础值](../../../raw/current/scripts/tuning.lua#L3025)、[灼烬](../../../raw/current/scripts/stategraphs/SGwarg.lua#L38-L59) |
| 生成者：SGbuzzard flamethrower_pre/loop | 突变秃鹫低身喷出火墙：RestartFX 传 `tallflame=true`（`_tall` 后缀动画＋`fire_ground_LP` 声）、`icedember=true`（灼烬结冰）、缩放 0.85-1；落点附近已有高焰则 `ExtendFx` 续时不再堆新焰 | 伤害经 ConfigureDamage 换成 15／位面 10；火焰寿命 2.5-3s | [秃鹫布焰](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L49-L80)、[循环态](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L640-L671)、[续时](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L270-L275) |
| 消费者：月焰消退烟团 | fx.lua 的 12 个 `lunarflame_puff_*` 注册复用本 bank／build 作进食灭火烟团，纯表现无伤害 | 水晶冠秃鹫进食燃烧尸体时按尸体体型生成；协议是通用表代理，非本页实体工厂 | [[reference/prefabs/lunarflame_puff_small|月焰消退烟团]]、[数据](../../../raw/current/scripts/fx.lua#L3845-L3866) |
| 生成者：willow_ember TryLunarFire → flamethrower_fx | 薇洛"暗焰喷射"引导技能：CLASSIFIED 代理实体挂 weapon（20）／planardamage（30）／shadow_aligned 加成，挂到玩家身上；4 条 DoPeriodicTask（10 帧）流在 dist 3/5/7/9 布焰，`SetFXOwner(fx实体, 玩家)` → OnUpdateHitbox 用玩家 combat＋owner 武器结算 | 停止引导时 KillFX；代理延迟 1 秒移除等余焰结算完 | [TryLunarFire](../../../raw/current/scripts/prefabs/willow_ember.lua#L327-L358)、[代理武器](../../../raw/current/scripts/prefabs/flamethrower_fx.lua#L97-L118)、[代理布焰](../../../raw/current/scripts/prefabs/flamethrower_fx.lua#L7-L43)、[延迟移除](../../../raw/current/scripts/prefabs/flamethrower_fx.lua#L68-L79) |

### 灼烬与结冰打滑（warg_mutated_ember_fx）

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 灼烬生命周期 | 焰生成 2 帧后 SpawnEmbers（scale×1.1，同 fadeoption）；淡出曲线由 fade netvar 驱动（0-63），第 8 帧非专服生成 fizzle 烟花 | iced 焰的烬 KillFX 延迟 11-12s 才开始淡出；fade≤18 且 1 距离内打滑 | [SpawnEmbers](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L185-L206)、[淡出](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L415-L442)、[iced 延迟](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L516-L522)、[[reference/components/slipperyfeettarget#关键接口]] |

### 共享对象池与参数

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 对象池 | animqueueover 时回 `owner.flame_pool`／淡出后回 `ember_pool`，无池则 Remove；宿主在变更体初始化池 | 座狼 [warg.lua](../../../raw/current/scripts/prefabs/warg.lua#L1003-L1005)、秃鹫 [buzzard.lua](../../../raw/current/scripts/prefabs/buzzard.lua#L490-L492)、代理 [flamethrower_fx.lua](../../../raw/current/scripts/prefabs/flamethrower_fx.lua#L97-L98) | 仅主模拟；[回池](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L147-L159) |
| 数值：tuning | 焰自身初始基础伤害 20／位面 30、秃鹫 15／10、超冷 -2、高焰寿命 2.5+rand×0.5、iced 烬 11+rand×1、打滑率 20、薇洛武器 20／位面 30 | [焰自身组件](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L319-L324)、[超冷与伤害配置](../../../raw/current/scripts/tuning.lua#L7976-L7979)、[秃鹫](../../../raw/current/scripts/tuning.lua#L9098-L9099)、[寿命与烬](../../../raw/current/scripts/tuning.lua#L9113-L9118)、[薇洛](../../../raw/current/scripts/tuning.lua#L8145-L8146) | 单位为每击伤害／温度值／秒 |

## 典型接入

### 复用"带伤害的地面火焰"

- 前提与选择：主模拟生成后按序调用 `SetFXOwner(owner, attacker)` → 需要自定义伤害时 `ConfigureDamage(伤害, 位面)` → `RestartFX(scale, fadeoption, targets, tallflame, icedember)`；owner 是池宿主，attacker 是首选的 combat 持有者。调用 ConfigureDamage 后，实际选用的 combat.inst 还必须有 planardamage，源码直接读取其 GetBaseDamage，没有判空保护。
- 生效与撤销：RestartFX 重播 pre→loop、重排寿命任务；fadeoption `"nofade"/"latefade"/nil` 控制亮度起点；`targets` 传共享表可让多焰共享多段判定。回收靠 animqueueover 回池，宿主 OnRemoveEntity 清池。
- 原版依据：三个生成者的参数组合即三种官方形态——座狼（普通焰＋SG 补刀）、秃鹫（高焰＋冰烬＋续时合并）、薇洛（代理武器结算）。

```lua
-- 主模拟；myhost 为有效池宿主，myattacker 为有效伤害归属。
local combat = myattacker ~= nil and myattacker:IsValid()
    and myattacker.components.combat or nil
assert(combat ~= nil and combat.inst.components.planardamage ~= nil,
    "ConfigureDamage requires attacker combat and planardamage")
local fx = SpawnPrefab("warg_mutated_breath_fx")
fx:SetFXOwner(myhost, myattacker)              -- 池宿主与伤害归属
fx:ConfigureDamage(15, 10)                     -- 可选：改写本次伤害
fx:RestartFX(1.0, "nofade", {}, false, false)  -- 缩放/淡出/共享targets/高焰/冰烬
```

- 调整与验证：`OnUpdateHitbox` 先选 `combat`。`attacker` 缺失、失效或缺 `combat` 时选 FX 自身的组件。之后独立检查 `owner`，当 `owner` 与 `attacker` 不同时，`owner` 必须存在且有效，判伤才能继续。座狼只传一个宿主实参，两个字段引用同一实体，回退到焰的 `combat` 时不会进入这项独立门禁。`ConfigureDamage` 仍要求实际选中的战斗实体具备 `planardamage`。[伤害与门禁](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L46-L70)、[归属规则](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L180-L182)、[座狼接线](../../../raw/current/scripts/stategraphs/SGwarg.lua#L61-L65)

## 常见陷阱与限制

- **攻击与击杀归属随战斗组件选择。** 主模拟逐帧判伤，用选中的 `combat:DoAttack` 将该组件的 `inst` 传为攻击者；目标死亡时，`killed` 事件发给这个实体。座狼路径回退到焰自身组件时，由焰发起这次攻击并接收相应的击杀事件。[焰的结算](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L96-L99)、[传入攻击者](../../../raw/current/scripts/components/combat.lua#L1212-L1218)、[死亡与击杀事件](../../../raw/current/scripts/components/combat.lua#L669-L682)
- **武器与组件覆盖。** 薇洛路径将 `owner` 代理作为 `weapon` 参与结算。`ConfigureDamage` 则用焰自身的组件值临时覆盖实际选中的 `combat` 及其所属实体的 `planardamage`。[组件选择与武器路径](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L46-L70)
- **误区：多焰叠加会多次结算**：同一轮攻击共享 `targets` 表，每目标每 tick 一次超冷、仅在 hit_tick+10／15<tick 时再次伤害；独立生成而不共享表才有叠加。[共享表](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L83-L99)
- **边界：PVP／PVE 目标集不同**：PVE 组排除 player 与 wall（薇洛焰不烧玩家），PVP 在共同排除标签之外排 wall；notplayer（怪物）焰排除 lunar_aligned 而可烧玩家。[三组标签](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L17-L36)
- **边界：秃鹫路径才打滑**：slipperyfeettarget 只在 `SetIced` 后挂载；座狼／薇洛的烬是纯视觉＋淡出，无玩法组件。[SetIced](../../../raw/current/scripts/prefabs/warg_mutated_fx.lua#L538-L546)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496；597 行工厂全文（焰与烬两工厂、命中结算、淡出、池化、iced 路径）、SGwarg／SGbuzzard 攻击态、willow_ember TryLunarFire 与 flamethrower_fx 代理全程、池初始化、tuning 数值、译名检索已核验；动画资源内容、`flame*_loop` 之外动画的实际帧数、晚加入表现、客户端 targets 表复制的显示差异未核验。
- 2026-11-22，Steam build `26474873` 定向核对座狼阶段伤害、余焰判伤、攻击组件回退与击杀归属、主体简中键。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-creature-index|生物、Boss 与遭遇演出]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 4 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-12）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
