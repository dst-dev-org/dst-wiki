---
title: "喷气孔陷阱贴身灼烧与藤蔓陷阱底座（trap_fumarole_burn_fx、trap_vines_base_fx）"
created: "2026-11-05"
updated: "2026-12-20"
type: prefab
summary: "两个宿主驱动的联网地面/贴身 FX：喷气孔煤炭陷阱给受灼实体挂的贴身火焰层（端上由 trapfumaroleburning 组件管生灭、无自删），投石机暗影弹落点藤蔓陷阱的地面底座（复用 shadow_pillar_fx 的 bank/build，随宿主生成与收尾）。"
aliases: ["trap_fumarole_burn_fx", "trap_vines_base_fx", "喷气孔陷阱灼烧特效", "煤炭陷阱火焰层", "藤蔓陷阱底座", "投石机藤蔓陷阱", "shadow_pillar_fx 复用底座", "trapfumaroleburning 表现层"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_fumarole.lua", "prefabs/trap_fumarole_util.lua", "components/trapfumaroleburning.lua", "prefabs/trap_vines.lua", "prefabs/winona_catapult_projectile.lua", "stategraphs/SGwinona_catapult.lua", "entityscript.lua", "componentutil.lua", "fx.lua", "tuning.lua", "languages/chinese_s.po", "mainfunctions.lua", "prefabs/fx.lua", "components/health.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 喷气孔陷阱贴身灼烧与藤蔓陷阱底座（trap_fumarole_burn_fx、trap_vines_base_fx）

## 快速判断

- 职责与适用：两个 FX 都"生在宿主、随宿主收尾"——①`trap_fumarole_burn_fx` 是喷气孔陷阱灼烧判定给受灼实体（生物／物品）父挂的**贴身火焰动画层**（`burn_hit_small/med/large` 循环＋泛光），由 `trapfumaroleburning` 组件管理生灭；②`trap_vines_base_fx` 是投石机暗影弹落点藤蔓陷阱 `trap_vines` 的**地面底座贴片**（pre→idle 循环、半透明点采样），工厂暴露 `KillFX` 做退场。[burn 注册](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L718-L720)、[底座注册](../../../raw/current/scripts/prefabs/trap_vines.lua#L308-L309)
- 本体辨析：`trap_fumarole`（官方名"煤炭"，[po](../../../raw/current/scripts/languages/chinese_s.po#L353344-L353347)）是可合成可放置的**玩法陷阱物品**——按温度分 3 档、烤制／点燃／火伤全在其 `OnUpdate` 与 `trapfumaroleburning` 组件里，本页只辨析链条不展开（本体页见 [[reference/prefabs/fumarole-trap|煤炭（trap_fumarole）]]）；`trap_vines` 本体自带 combat／planardamage／减速 debuff（14＋20 平面伤害、×2/3 减速），**是会打人的玩法载体**而非纯 FX，其玩法细节见下节必要部分。[陷阱工厂](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L550-L654)、[藤蔓工厂](../../../raw/current/scripts/prefabs/trap_vines.lua#L215-L266)
- 重要副作用：两个 FX 自身都无伤害；`trap_fumarole_burn_fx` **不带惯用的 `FX` 标签**（只有 `DECOR`／`NOCLICK`），且**无自删**——清理完全依赖组件移除；`trap_vines_base_fx` 复用影柱法术的 `shadow_pillar_fx` bank／build（台账批 8 结论复核属实；资产声明见[藤蔓资产表](../../../raw/current/scripts/prefabs/trap_vines.lua#L6-L9)），但 alpha 0.6、无涟漪、父挂藤蔓，[[reference/prefabs/shadow_pillar|暗影囚牢·影柱法术体系]]页另记此复用关系。[burn 标签](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L695-L696)、[底座 bank](../../../raw/current/scripts/prefabs/trap_vines.lua#L285-L292)
- 修改边界：只覆盖 2 注册的工厂、生成点、父挂与清理；喷气孔陷阱的温度／烤制数值体系、投石机弹药与 Winona 技能树、`fumarole_ember`／`fumarole_cook_fx`（注册于 fx.lua 的链条 FX，本页不覆盖）不展开。
- 名称：`TRAP_FUMAROLE`＝"煤炭"（msgid "Coals"，[po](../../../raw/current/scripts/languages/chinese_s.po#L353344-L353347)）；`TRAP_VINES`、`TRAP_FUMAROLE_BURN_FX`、`TRAP_VINES_BASE_FX` 在简中 `chinese_s.po` 均无 `STRINGS.NAMES` 键（"TRAP_VINES" 全文 0 命中），标题中文为已核验效果描述，非官方译名。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_fumarole_burn_fx` | `fxfn`：Transform／AnimState／Network → 标签 `DECOR`＋`NOCLICK`（**无 `FX`**）→ bank=build=`trap_fumarole_burn_fx`、循环播 `burn_hit_small`、泛光 `shaders/anim.ksh`、FinalOffset 3 → `SetPristine` → 客户端早退 → 服务端暴露 `SetFxSize` 并置 `persists=false`。 | 贴身火焰层：`SetFxSize` 按 `burn_hit_`..size 换动画（不重复播当前档）；无 Follower——父挂由生成方做；无自删监听。[工厂](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L688-L714)、[SetFxSize](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L681-L686)、[注册](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L720) |
| `trap_vines_base_fx` | `base_fn`：Transform／AnimState／Network → 标签 `FX`＋`NOCLICK` → bank=build=`shadow_pillar_fx`、播 `pre`、alpha 0.6、点采样、贴地、背景层、SortOrder 3 → `SetPristine` → 客户端早退 → 服务端续播 `idle` 循环、暴露 `KillFX`、`persists=false`。 | 地面底座：`KillFX` 播 `pst` 后 `animover` 自删；与影柱贴片共用同一动画包（`shadow_pillar_fx.zip`，ALT_RENDERPATH），但工厂内无缩放、无海面涟漪。[工厂](../../../raw/current/scripts/prefabs/trap_vines.lua#L275-L306)、[KillFX](../../../raw/current/scripts/prefabs/trap_vines.lua#L270-L273)、[注册](../../../raw/current/scripts/prefabs/trap_vines.lua#L309) |

同文件未被本页收为覆盖注册的还有：`trap_fumarole` 本体、`trap_fumarole_placer`（[工厂](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L550-L654)、[placer](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L658-L677)）与 `trap_vines` 本体（[工厂](../../../raw/current/scripts/prefabs/trap_vines.lua#L215-L266)）；喷气孔链的 `fumarole_ember`／`fumarole_cook_fx` 注册在 [fx.lua L3589／L3620](../../../raw/current/scripts/fx.lua#L3589-L3628)，属于[[reference/prefabs/fumarole_ember|通用火星和烤制特效]]。`SpawnPrefab` 按 `fx.lua` 里的名称尝试取出通用代理。本页两种贴身或地面特效各由独立工厂注册，未命中这张表，清理仍由各自的宿主控制。[生成入口](../../../raw/current/scripts/mainfunctions.lua#L429-L437) [登记与复用](../../../raw/current/scripts/prefabs/fx.lua#L239-L262)

## 关联机制导航

### 灼烧链：谁给谁挂 burn_fx、什么时候挂

| 环节 | 触发与条件 | 端 | 证据 |
|---|---|---|---|
| 组件安装 | 陷阱激活（`settrap` 且 `_temperaturerange>=2`）时 0.5 秒周期扫描半格瓦片方形区域，对通过排除标签、有效性及碰撞范围检查，并有存活的 `health`、`inventoryitemtemperature`、`cookable` 或同时有 `propagator` 和 `burnable` 的实体 `AddComponent("trapfumaroleburning")` | 主模拟 | [激活和周期](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L88-L106) [OnUpdate](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L45-L73) |
| FX 生成 | 组件 `SetFxEnabled(true)`：首次生成 `trap_fumarole_burn_fx` 并 `SetParent(受灼实体)`，给宿主 `colouradder:PushColour(0.1,0,0,0)` 微红染；尺寸按宿主（骑乘时按坐骑）`GetCombatFxSize`，`tiny` 档归并为 `small` | 主模拟 | [SetFxEnabled](../../../raw/current/scripts/components/trapfumaroleburning.lua#L24-L51)、[体型档](../../../raw/current/scripts/componentutil.lua#L959-L976) |
| 显隐周期 | 离开有效区（`cleartime` 分支）只 `Hide`＋`_hidden=true`＋PopColour，不删除；组件尚在且再次符合显示条件时 `Show` 复用同一实体 | 主模拟 | [隐藏分支](../../../raw/current/scripts/components/trapfumaroleburning.lua#L46-L50)、[OnUpdate](../../../raw/current/scripts/components/trapfumaroleburning.lua#L135-L146) |
| FX 移除 | 宿主不在有效区或被豁免，累计超过 1 秒 → `RemoveComponent("trapfumaroleburning")` → 组件 `OnRemoveFromEntity` 里 `self.fx:Remove()`；宿主实体直接 `Remove` 调用的是组件 `OnRemoveEntity`，不经过该函数 | 主模拟 | [组件移除](../../../raw/current/scripts/components/trapfumaroleburning.lua#L143-L144)、[FX 移除](../../../raw/current/scripts/components/trapfumaroleburning.lua#L15-L22)、[RemoveComponent 回调](../../../raw/current/scripts/entityscript.lua#L670-L684)、[实体 Remove 的组件回调](../../../raw/current/scripts/entityscript.lua#L1756-L1765) |

灼烧玩法链（辨析）：有名额的烤制或导热目标按陷阱温度档乘 `TRAP_FUMAROLE_IGNITE_MULTS`（0／0.5／1）累计点燃值，每隔至少 14 帧（`FIRE_DAMAGE_DT`）按 `TRAP_FUMAROLE_DAMAGE`（25／秒）× 温度倍率 × 实际间隔 `firedamagedt` 请求火伤。此项独立于名额。有 `health` 的宿主优先让有生命且存活的坐骑代受，实际扣血还要经过火伤起算、倍率和限额检查[火伤结算](../../../raw/current/scripts/components/health.lua#L195-L233)；点燃完成后 cookable 物品变熟并父挂 `fumarole_cook_fx`，可引燃 propagator 加热（[点燃与烤制](../../../raw/current/scripts/components/trapfumaroleburning.lua#L77-L130)、[调值](../../../raw/current/scripts/tuning.lua#L9537-L9548)）。陷阱本体在客户端也注册进瓦片登记表（用于脚步声等表现，[util.SetTrap](../../../raw/current/scripts/prefabs/trap_fumarole_util.lua#L51-L62)），激活且未休眠的陷阱每次扫描按第二档 5%、第三档 10% 的概率生成 `fumarole_ember` 火星（[落星](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L75-L84)）。

### 藤蔓链：投石机弹落到藤蔓陷阱到底座

投石机在 `SGwinona_catapult` 的攻击状态生成联网弹体并写入元素与巨型标记。巨型暗影／混合弹落地时尝试铺藤。AOE 等级 1 尝试中心及半径 1.6、3 的两圈。其余等级先排半径 1、2.4 的两圈，等级至少为 2 时加半径 3.7 的一圈，至少为 3 时再加半径 5 的一圈。各点通过通行和部署检查后，先让 1 单位内的旧藤蔓执行 `DespawnTrap`，再生成新藤蔓并写入 `attacker` 与 `caster`。每个弹体的第一个成功点启动循环音效。玩法载体详见 [[reference/prefabs/spell-ground-effects#藤蔓陷阱]]。[弹体生成](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L450-L465) [落地触发](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L407-L408) [落点布置](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L291-L308) [逐点校验与生成](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L265-L288)

藤蔓本体是**联网持久玩法实体**：随机延迟后 `OnInit` 才 `Show` 并生成底座 `trap_vines_base_fx` 父挂自身、播 `spawn..variation`（3 变体），0.1 秒周期扫描 `AOE_RADIUS(1)+3` 内可目标——移动中的敌人吃 14＋20 平面伤害（每目标 1.5 秒冷却）与 ×2/3 减速（[OnInit](../../../raw/current/scripts/prefabs/trap_vines.lua#L178-L187)、[伤害与减速](../../../raw/current/scripts/prefabs/trap_vines.lua#L72-L137)、[调值](../../../raw/current/scripts/tuning.lua#L3710-L3714)）。构造时启动 `decay`，时长为 300 秒加 0～0.3 秒随机偏移，到期执行 `DespawnTrap`。[计时基值](../../../raw/current/scripts/tuning.lua#L3713) [启动](../../../raw/current/scripts/prefabs/trap_vines.lua#L250-L252) [到期回调](../../../raw/current/scripts/prefabs/trap_vines.lua#L172-L176)

与 [[reference/prefabs/shadow_pillar|暗影囚牢·影柱法术体系]] 的关系：该页已记"`trap_vines.lua` 只复用同名 `shadow_pillar_fx.zip`／bank"（其验证记录反查条目）；`trap_vines_base_fx` 的工厂与影柱 `shadow_pillar_base_fx` 的差异是——无 1 秒延迟的海面涟漪任务、生成后由藤蔓控制父挂与收尾、藤蔓读档时直接播 `idle` 而非重走 `pre`。bank 同源、行为各自维护。

### 清理路径

| 注册 | 清理方式 | 边界与证据 |
|---|---|---|
| `trap_fumarole_burn_fx` | 无自删；唯一显式移除在组件 `OnRemoveFromEntity` 的 `fx:Remove()`，由 `RemoveComponent` 触发；宿主实体直接 `Remove` 不等同于组件移除路径，原生父挂回收未核验 | 显隐周期里实体一直存活；若宿主不经组件移除路径直接消失，依赖引擎父挂级联（未运行核验）。[移除点](../../../raw/current/scripts/components/trapfumaroleburning.lua#L19-L21)、[RemoveComponent](../../../raw/current/scripts/entityscript.lua#L670-L684)、[实体 Remove 的组件回调](../../../raw/current/scripts/entityscript.lua#L1756-L1765) |
| `trap_vines_base_fx` | 宿主 `decay` 到期 `DespawnTrap`：底座先 `SetParent(nil)`＋挪回藤蔓坐标再 `KillFX`（播 `pst`→`animover` 自删）；藤蔓本体另播 `despawn..variation` 后自删；宿主被直接移除时是否随引擎父挂回收未核验 | `DespawnTrap` 前底座随藤蔓移动； OnInit 前（随机 0～0.3 秒内）被 despawn 走"无底座直接 Remove"分支。[DespawnTrap](../../../raw/current/scripts/prefabs/trap_vines.lua#L143-L163) |
| 链上本体 | `trap_vines` 持久存档：OnSave 写 `data.varation`（源码拼写）、`data.sound`；OnLoad 读 `data.variation`，字段不配对，缺失时 variation 回落 1，普通往返不能据此保留随机外观；读档补建底座播 `idle`（[藤蔓存读](../../../raw/current/scripts/prefabs/trap_vines.lua#L189-L213)）。`trap_fumarole` OnSave 只记 `settrap`（[存读](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L518-L528)），石头群与地面火星在本地生成。这里的地面火星与扫描时的 `fumarole_ember` 分开处理。[本地火星](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L162-L181) [本地石头](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L190-L209) | 两本体的落点撒环／放置逻辑跨会话重建路径不同：藤蔓读档续跑任务，煤炭陷阱读档只还原"已放置"态。 |

## 典型接入

### 给"灼烧区域"里的实体挂随生灭的表现层

- 前提与选择：区域判定实体（陷阱／地表）在服务端周期扫描并给命中者装标记组件，组件负责 FX 的生成、显隐与移除；FX 工厂只管外观（尺寸换动画交给生成方调 `SetFxSize`）。适合贴身持续表现（灼烧、腐蚀）。
- 生效与撤销：`SpawnPrefab` 后 `SetParent(宿主)`；撤销必须落在组件的 `OnRemoveFromEntity`，而不是指望 FX 自删——原版 FX 工厂没有 `animover` 监听。[工厂](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L688-L714)、[组件移除](../../../raw/current/scripts/components/trapfumaroleburning.lua#L15-L22)

```lua
-- 服务端：区域表现组件的挂接与回收（对应 trapfumaroleburning 的模式）
self.fx = SpawnPrefab("trap_fumarole_burn_fx")
self.fx.entity:SetParent(self.inst.entity)
self.fx:SetFxSize("med")
-- 组件移除时：
if self.fx then self.fx:Remove() end
```

- 调整与验证：替换点是注册名与动画名；`_hidden` 是本链的自定义字段（Hide／Show 复用同实体），复刻时要自己维护。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **边界：`trap_fumarole_burn_fx` 不带 `FX` 标签。** 工厂只加 `DECOR`／`NOCLICK`（[L695-L696](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L695-L696)）；按 `"FX"` 标签查找会漏掉它。陷阱自己的扫描排除表已列出 `DECOR`，仍会排除它。[排除表](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L45-L51)
- **误区：burn_fx 是"燃烧"状态。** 它不是着火（`burnable` 无关），显示的是"站在灼热瓦片上"的贴身受热动画；宿主真的烧起来时反而 `SetFxEnabled(false)` 隐藏（[隐藏条件](../../../raw/current/scripts/components/trapfumaroleburning.lua#L134)）。
- **边界：火焰尺寸只有三档且看宿主不看陷阱。** `GetCombatFxSize` 的 `tiny` 在本链归并为 `small`，最终动画名只有 `burn_hit_small/med/large`（[归并](../../../raw/current/scripts/components/trapfumaroleburning.lua#L41-L45)、[档位](../../../raw/current/scripts/componentutil.lua#L964-L976)）；骑乘坐骑时按坐骑体型。
- **边界：`trap_vines_base_fx` 的 `KillFX` 只在主模拟副本存在。** 该方法在工厂 SetPristine 之后的服务端段赋值；客户端靠网络移除。直接 `SpawnPrefab` 后忘了调 `KillFX` 会得到一个永远 `idle` 的底座（[KillFX 赋值](../../../raw/current/scripts/prefabs/trap_vines.lua#L300-L303)）。
- **边界：藤蔓是玩法载体，别当纯 FX 复用。** 本体有 combat（14）＋planardamage（20）＋减速 debuff，且**持久存档**。构造启动带随机偏移的 `decay`，后续弹体布点通过检查时也会提前让 1 单位内旧藤蔓退场。[计时](../../../raw/current/scripts/prefabs/trap_vines.lua#L250-L252) [清旧](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L272-L276)
- **边界：底座收尾时会先脱离宿主。** `DespawnTrap` 把底座 `SetParent(nil)` 挪到藤蔓坐标再播 `pst`——退场期间底座不再跟随藤蔓（也不再有藤蔓可跟随），这是有意设计（[脱挂](../../../raw/current/scripts/prefabs/trap_vines.lua#L148-L152)）。
- **边界：`shadow_pillar_fx` bank 复用不等于实体复用。** 本页底座与影柱 `shadow_pillar_base_fx` 是两个注册、两套清理；需要涟漪／缩放行为请看影柱页，需要藤蔓联动行为看本页。[[reference/prefabs/shadow_pillar|暗影囚牢·影柱法术体系]]

## 验证记录

- Steam build 26797476 定向核验藤蔓布点等级、落点门禁与衰减计时。当时的 `dst_build` 记录整页沿用基线 Steam build 26474873。

- 源码审阅：2026-11-05，steam-buildid:26335394（实读 `raw/current/BUILD.txt`）。完整读取 `prefabs/trap_fumarole.lua`、`prefabs/trap_vines.lua`、`prefabs/trap_fumarole_util.lua`、`components/trapfumaroleburning.lua`，按需读取 `prefabs/winona_catapult_projectile.lua` 的撒环／落地段、`stategraphs/SGwinona_catapult.lua` 攻击状态弹体段、`componentutil.lua` GetCombatFxSize、`fx.lua` 两个链条 FX 注册、`tuning.lua` 两组调值。对 2 个注册名以完整名在 `raw/current/scripts` 全域反查：`trap_fumarole_burn_fx` 命中注册（trap_fumarole.lua:720）、依赖（:16）、资产（:22）、bank/build（:698/:699）、生成（trapfumaroleburning.lua:28）——**生成点唯一**；`trap_vines_base_fx` 命中注册（trap_vines.lua:309）、依赖（:13）、生成（:179 OnInit、:200 OnLoad）——两生成点都在宿主生命周期内。`trap_vines` 的生成点为 winona_catapult_projectile.lua:276（唯一字面 SpawnPrefab）。`GetCombatFxSize` 的 `sz` 取值为 tiny／small／med／large，本链映射到 burn_hit_ 三档已核对。未运行游戏。
- 名称核验：`languages/chinese_s.po` 定向检索——`STRINGS.NAMES.TRAP_FUMAROLE`＝"煤炭"（锚点见"快速判断"）；"TRAP_VINES" 在该 po 全文 0 命中，`TRAP_FUMAROLE_BURN_FX`／`TRAP_VINES_BASE_FX` 无 NAMES 键，标题使用效果描述。
- 分档说明：`standard`——2 注册双链，各链独立小节；未选 complex，因两条链均为单层生成／清理，无多变体状态机。
- 未覆盖：动画包帧数与观感、喷气孔陷阱温度／烤制数值体系全貌、投石机弹药与技能树门禁全链、`fumarole_ember`／`fumarole_cook_fx` 工厂细节（仅记注册位置）、`DoSyncAnim` 客户端石头群重建逐帧行为、宿主不经组件路径消失时的引擎级联实测；未运行游戏。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 结果见交付记录（0 error 0 warning 后入库）。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

- 第 15 轮补正（2026-11-07）：补 `entityscript.lua` 的 `RemoveComponent`／实体 Remove 组件回调锚点与 `trap_vines` 存读锚点；同步维护日期。

- 2026-12-20 按 Steam buildid 27519578 核对。火伤基础值改为 25，火星按温度与休眠判定。贴身火焰和藤蔓底座仍为独立工厂，保留原清理及存读差异。仅静态核对，未实机测试。

## 相关链接

- [[reference/prefabs/shadow_pillar|暗影囚牢·影柱法术体系]]（底座复用其 `shadow_pillar_fx` bank／build；对照 `shadow_pillar_base_fx` 的涟漪与缩放差异）
- 返回 [[index/reference/prefabs/fx-combat-index|攻击、弹道与落点]]
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-12）。
