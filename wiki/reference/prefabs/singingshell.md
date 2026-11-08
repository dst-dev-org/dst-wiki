---
title: "唱歌贝壳（singingshell_octave3／singingshell_octave4／singingshell_octave5）"
created: "2026-11-17"
updated: "2026-11-19"
type: prefab
summary: "海边的十二音贝壳钟：一个 MakeShell 工厂按八度注册三件可拾取贝壳（低/中/高音），玩家走近自动鸣响当前音符并可右键调音、作祟移调，鸣响顺带照料 2 格内农场植物；敲碎掉蜗牛龟壳片并钻出小生物 FX。"
aliases: ["singingshell_octave3", "singingshell_octave4", "singingshell_octave5", "低音贝壳钟", "中音贝壳钟", "高音贝壳钟", "唱歌贝壳", "贝壳钟", "调音", "tune"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/singingshell.lua", "components/cyclable.lua", "components/singingshelltrigger.lua", "components/singingshellmanager.lua", "prefabs/player_common.lua", "prefabs/shell_cluster.lua", "prefabs/crabking.lua", "prefabs/hermitcrab.lua", "prefabs/farm_plants.lua", "components/lootdropper.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/wes.lua", "prefabs/pickaxe.lua", "components/tool.lua", "components/workable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 唱歌贝壳（singingshell_octave3／singingshell_octave4／singingshell_octave5）

## 快速判断

- 职责与适用：`prefabs/singingshell.lua` 末尾一组注册——`MakeShell(octave)` 循环体注册 `singingshell_octave5`／`octave4`／`octave3`（名字是运行时拼接，无 `singingshell` 裸名注册），外加一个独立 FX `singingshell_critterfx`。三件贝壳共享同一 `fn`：12 步 `cyclable` 音符轮、走近鸣响、锤碎出 FX。适合抄"同一工厂多注册名 + 按参数差异化 + 世界级管理器联动"的组装。[注册](../../../raw/current/scripts/prefabs/singingshell.lua#L330-L333)
- 优先使用：查三件差异看[注册与构造](#注册与构造)；查鸣响/调音/照料规则看[音符轮与鸣响](#音符轮与鸣响)；查获取链看[获取链](#获取链)。
- 重要副作用：落地（被丢出）即向世界登记活跃贝壳、按需挂 `singingshellmanager` 驱动所有玩家的 4 格触发更新；放回库存/睡眠/移除则注销，最后一个注销时移除世界组件。[登记](../../../raw/current/scripts/prefabs/singingshell.lua#L88-L100)
- 修改边界：`singingshell_creature_woodfx`／`rockfx` 由 critterfx 在钻地时生成，本页只记生成点不展开；农场照料消费端 `farmplanttendable` 归植株页（Wiki 待建）。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `singingshell_octave5` | `MakeShell(5, nil, nil, prefabs)` → `Prefab("singingshell_octave"..octave, …)`（拼接注册名） | 浮水 small×0.95；音效文件 `sea_sound_3_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L330)、[浮水表](../../../raw/current/scripts/prefabs/singingshell.lua#L25-L30)、[音效选择](../../../raw/current/scripts/prefabs/singingshell.lua#L180) |
| `singingshell_octave4` | `MakeShell(4, nil, nil, prefabs)` | 浮水 med×0.58；音效 `sea_sound_2_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L331) |
| `singingshell_octave3` | `MakeShell(3, nil, nil, prefabs)` | 浮水 med×0.68；音效 `sea_sound_1_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L332) |
| `singingshell_critterfx` | `critterfn`：独立小生物 FX，bank `singingshell_creature`、build `singingshell_creature_basic`，随机 `break_1~3` 动画 → 主模拟接 `animover` 双监听与落水/登船处理，`persists=false`、标签 `NOCLICK`＋`FX` | 纯表现：贝壳被锤碎时生成，随机演出"破壳→惊叫→跳→钻地"，按所在平台是木/非木生成 `singingshell_creature_woodfx`／`rockfx` 后自移除；无平台且非可视地面则水花消失。[critterfx](../../../raw/current/scripts/prefabs/singingshell.lua#L236-L328)；状态链、生成点与双端对照的完整展开见 [[reference/prefabs/shatter|一次性碎裂与爆裂表现族]]。 |

**三个八度没有 postinit 分支**：`MakeShell` 的 `common_postinit`／`master_postinit` 参数三处调用都传 `nil`，差异全部来自 `octave` 数值本身——浮水尺寸/缩放（`FLOATER_SIZES`）、音效文件序号、库存图标前缀 `singingshell_octaveN_` 与资产声明。因此"逐字展开实际注册名"后核对，除上述四点外三件行为完全一致。[工厂签名](../../../raw/current/scripts/prefabs/singingshell.lua#L129-L142)、[资产](../../../raw/current/scripts/prefabs/singingshell.lua#L133-L139)

贝壳公共构造：bank/build `singingshell` 动画 `idle`、`pickupsound "rock"`、标签 `singingshell`；主模拟段依次挂 scrapbook 字段、`_activatefn = PlaySound`、出生防误触（`PreventImmediateActivate`）、`_octave`／`_variation = math.random(3)`、`inspectable`（描述带当前音名）、`inventoryitem`（落地登记/入包注销、`SetSinks(false)` 不沉）、按 variation 换符号与库存图、`lootdropper`（共享掉落表 `singingshell`：蜗牛龟壳片 1.0＋0.3）、`workable`（HAMMER 1 下，完成即掉落+FX+移除，`savestate = false`）、`cyclable`（12 步、初始随机步）、`hauntable`（`HAUNT_SMALL`=3，`OnHaunt` 见下）、`OnSave`/`OnLoad`（只存 variation）、wake/sleep 登记、`exitlimbo` 防误触。[公共构造](../../../raw/current/scripts/prefabs/singingshell.lua#L141-L230)、[掉落表](../../../raw/current/scripts/prefabs/singingshell.lua#L18-L22)

## 音符轮与鸣响

- **音符**：`cyclable` 12 步对应 `NOTES` 表 12 个音名（C…B）；检视文案经 `getdescription` 用 `subfmt` 注入当前音名。初始步随机（`SetStep(math.random(12), nil, true)` 忽略回调）。[音名表](../../../raw/current/scripts/prefabs/singingshell.lua#L32-L46)、[描述](../../../raw/current/scripts/prefabs/singingshell.lua#L102-L104)、[初始步](../../../raw/current/scripts/prefabs/singingshell.lua#L209)、[cyclable 定义](../../../raw/current/scripts/components/cyclable.lua#L17-L30)
- **鸣响（PlaySound）**：`SoundEmitter:PlaySoundWithParams(inst._sound, {note = step - 1 + 0.1})`——播放当前步音高（步 1→note 0.1，步 12→note 11.1），同时播 `music` 动画，并给 2 格内（`TUNING.SINGINGSHELL_FARM_PLANT_INTERACT_RANGE`）带 `tendable_farmplant` 标签的植物 `farmplanttendable:TendTo(doer)` 照料。`doer` 按触发路径分三种：走近自动鸣响与右键调音传入**触发玩家**；作祟移调传入**作祟者**；**读档路径 `cyclable:OnLoad → SetStep(self.step)` 不传 doer（nil）**——该回调照常播音、播动画并照常调 `TendTo(nil)`，植株侧 `ontendto` 对 nil doer 照常结算（清除快乐压力）。鸣响本身**不推进音符步**。[PlaySound](../../../raw/current/scripts/prefabs/singingshell.lua#L52-L63)、[读档回调无 doer](../../../raw/current/scripts/components/cyclable.lua#L72-L77)、[植株结算](../../../raw/current/scripts/prefabs/farm_plants.lua#L115-L119)、[数值](../../../raw/current/scripts/tuning.lua#L5521-L5522)
- **玩家右键调音**：`ACTIONS.CYCLE`（rmb、priority 2，目标带 `singingshell` 标签时显示 "TUNE"）→ `cyclable:Cycle(doer)` 步进（12→1 环绕）→ `OnCycle` → 鸣响新音符。[CYCLE 动作](../../../raw/current/scripts/actions.lua#L5174-L5194)、[Cycle 实现](../../../raw/current/scripts/components/cyclable.lua#L48-L64)
- **走近自动鸣响**：玩家都带 `singingshelltrigger`（`player_common.lua` 挂载，`trigger_range = 4`＝`TUNING.SINGINGSHELL_TRIGGER_RANGE`）；组件更新时对 4 格内新进入重叠的贝壳调 `_activatefn(shell, player)`＝PlaySound（只响当前音）。两段式重叠登记保证同一玩家停留期间只触发一次，贝壳需完全离开一轮后才可再触发；贝壳落地/出场时的 `PreventImmediateActivate` 会预登记附近触发者避免落地即响。[玩家组件](../../../raw/current/scripts/prefabs/player_common.lua#L2845-L2846)、[触发更新](../../../raw/current/scripts/components/singingshelltrigger.lua#L58-L75)、[防误触](../../../raw/current/scripts/prefabs/singingshell.lua#L118-L127)、[管理器启停](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39)
- **作祟移调**：`OnHaunt`——玩家作祟且 `math.random() > 0.25`（`HAUNT_CHANCE_OCCASIONAL`）时 `Cycle(haunter, 50% 概率反向)` 并推 `ontuned` 事件（事件在脚本内无监听者，作模组观测点）。[作祟](../../../raw/current/scripts/prefabs/singingshell.lua#L81-L86)、[概率](../../../raw/current/scripts/tuning.lua#L3052)

## 获取链

| 来源 | 规则 | 证据 |
|---|---|---|
| [[reference/prefabs/shell_cluster|贝壳堆]] `shell_cluster` | 隐士岛静态布局 `hermitcrab_01` 放置，初始需 3 点 `MINE` 工作量。韦斯用普通鹤嘴锄、仅计基础 0.75 倍率时要敲四次。挖尽时三音各必出 1 件，另各按基础 50% 掷骰，实际机会可受幸运修正。沉海后可由绞盘打捞 | [布局放置](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L158)、[采掘配置](../../../raw/current/scripts/prefabs/shell_cluster.lua#L93-L96)、[工作量](../../../raw/current/scripts/tuning.lua#L860)、[工具](../../../raw/current/scripts/prefabs/pickaxe.lua#L102)、[工具默认值](../../../raw/current/scripts/components/tool.lua#L41-L45)、[工作量换算](../../../raw/current/scripts/actions.lua#L1703-L1717)、[扣除与收尾](../../../raw/current/scripts/components/workable.lua#L130-L144)、[韦斯采掘](../../../raw/current/scripts/prefabs/wes.lua#L63-L65)、[倍率值](../../../raw/current/scripts/tuning.lua#L2720)、[掉落表](../../../raw/current/scripts/prefabs/shell_cluster.lua#L19-L27)、[通用判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[打捞](../../../raw/current/scripts/components/submersible.lua#L181-L195) |
| 蟹王掉落 | `crabking` 掉落表：octave3 ×3 档（1.0/0.5/0.25）、octave4 ×4 档、octave5 ×5 档——0.5/0.25 档同为共享掉落表内的**基础概率**，经 `GetChance` 幸运修正后才是实际机会 | [掉落表](../../../raw/current/scripts/prefabs/crabking.lua#L99-L110)、[GetChance](../../../raw/current/scripts/components/lootdropper.lua#L173-L184) |
| 婆婆礼袋 | 好感奖励函数里 3 连抽 `hermit_bundle_shell_loots`（octave5 权重 2、octave4 权重 2、octave3 权重 1），用于默认/4/5/7 级奖励 | [权重表](../../../raw/current/scripts/prefabs/hermitcrab.lua#L849-L854)、[奖励](../../../raw/current/scripts/prefabs/hermitcrab.lua#L878-L885) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`cyclable` | 12 步音符轮、`Cycle` 步进环绕、初始随机步（忽略回调） | 主模拟；步进即鸣响 | [[reference/components/cyclable]]；[配置](../../../raw/current/scripts/prefabs/singingshell.lua#L206-L209) |
| 组件：`workable` | HAMMER 1 下、`savestate=false`、完成掉落+FX+移除 | 主模拟；锤击进度不写档 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/singingshell.lua#L200-L204) |
| 组件：`lootdropper` | 共享掉落表 `"singingshell"`（蜗牛龟壳片 1.0＋0.3） | 主模拟；表键与实体标签同名 | [[reference/components/lootdropper]]；[掉落表](../../../raw/current/scripts/prefabs/singingshell.lua#L18-L22) |
| 组件：`inventoryitem`／`hauntable` | 落地登记/入包注销活跃壳、`SetSinks(false)`；作祟移调 | 主模拟；三件一致 | [[reference/components/inventoryitem]]、[[reference/components/hauntable]]；[接线](../../../raw/current/scripts/prefabs/singingshell.lua#L188-L221) |
| 组件：`singingshelltrigger`（玩家侧） | 玩家 4 格触发 `_activatefn`（只鸣响不调音） | 每个玩家都挂；`death` 停更、复活重启 | [[reference/components/singingshelltrigger]]；[挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2845-L2846) |
| 世界组件：`singingshellmanager` | 活跃贝壳登记表；驱动全部玩家触发更新，最后一个注销即移除 | 按需动态添加/移除（master only） | [[reference/components/singingshellmanager]]；[启停](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39) |
| 组件：`farmplanttendable`（消费端） | 鸣响时 2 格内 `tendable_farmplant` 被 `TendTo(doer)` | 照料对象是植物本体 | [[reference/components/farmplanttendable]]；[分发](../../../raw/current/scripts/prefabs/singingshell.lua#L57-L62) |
| 关联 Prefab：`shell_cluster`／`crabking`／`hermitcrab` | 三条获取来源（见[获取链](#获取链)） | 蟹王页、婆婆 NPC 页 Wiki 待建 | [[reference/prefabs/shell_cluster|贝壳堆]]；[掉落表](../../../raw/current/scripts/prefabs/crabking.lua#L99-L110)、[权重](../../../raw/current/scripts/prefabs/hermitcrab.lua#L849-L854) |
| 资源：`anim/singingshell.zip`＋`singingshell_creature_basic.zip`＋3×3 库存图 | 三件共用 bank/build，按 `octaveN_variation` 换符号与图标 | variation 1~3 随机、存档保留 | [资产](../../../raw/current/scripts/prefabs/singingshell.lua#L133-L139)、[换图](../../../raw/current/scripts/prefabs/singingshell.lua#L193-L195) |

## 常见陷阱与限制

- **注册名是"运行时拼接"的**：`Prefab("singingshell_octave"..octave, …)`，实际注册名只有 `singingshell_octave3/4/5` 三件；按 `Prefab("singingshell")` 精确匹配找不到任何注册。`singingshell` 只是实体标签与共享掉落表键。[拼接](../../../raw/current/scripts/prefabs/singingshell.lua#L232)、[标签](../../../raw/current/scripts/prefabs/singingshell.lua#L157)
- **走近只响不调音**：触发器路径走 `_activatefn = PlaySound`，不推进音符；能改变音符的只有右键 TUNE 与作祟。别把"路过时音变了"写成自动调音。[触发与调音分流](../../../raw/current/scripts/prefabs/singingshell.lua#L174-L175)
- **`OnActivate` 是死代码**：文件内定义了 `local function OnActivate`（Cycle 后置 `cyclable.inactive = true`），但全文件无引用；`cyclable` 组件也没有 `inactive` 字段——写"贝壳自静默"类结论时以 `cancycle` 为准，勿引用此函数。[定义处](../../../raw/current/scripts/prefabs/singingshell.lua#L69-L72)
- **_variation 只影响外观**：随机 1~3 决定符号与库存图标（`octaveN_1~3`），prefab 自身 `OnSave` 只存 variation；当前音步由 `cyclable` 组件随档保存，读档经 `SetStep` 触发一次 `oncyclefn`（即补一声完整鸣响——含动画与 2 格照料副作用，此时 doer 为 nil，照料结算照常发生）；三个八度各自的音高由 `_sound` 文件＋步进参数决定，与外观编号无关。[prefab 存档](../../../raw/current/scripts/prefabs/singingshell.lua#L106-L116)、[cyclable 存取](../../../raw/current/scripts/components/cyclable.lua#L66-L77)、[读档照料](../../../raw/current/scripts/prefabs/farm_plants.lua#L115-L119)
- **锤碎 `savestate = false`**：workable 进度不写档，读档后重建为未敲状态；掉落表键与实体标签同名（`singingshell`）但语义不同。[workable 配置](../../../raw/current/scripts/prefabs/singingshell.lua#L200-L204)
- **名称**：三件实显"低音贝壳钟／中音贝壳钟／高音贝壳钟"（octave3 低、octave5 高），critterfx 为无官方名的 FX（按注册名+效果描述登记）。[po](../../../raw/current/scripts/languages/chinese_s.po#L349479-L349492)

## 验证记录

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `singingshell.lua` 全文（工厂、注册、critterfx）、`cyclable.lua`／`singingshelltrigger.lua`／`singingshellmanager.lua` 全文（含 cyclable 的存取与读档回调、doer 传参）、`player_common.lua` 组件挂载行、`actions.lua` CYCLE、`shell_cluster.lua` 全文与 `submersible.lua` 打捞段、`crabking.lua` 掉落表、`hermitcrab.lua` 礼袋权重、`farm_plants.lua` 的 `ontendto` 结算、`lootdropper.lua` 的 GetChance 与掉落表判定段、`hermitcrab_01` 布局条目、tuning 与 po；"无 `singingshell` 裸注册"与 `ontuned` 无监听按全库 grep 核过。未覆盖：`farmplanttendable` 照料内部全貌、音效资源文件、`sea_sound_*_LP` 与 note 参数的音频映射。
- 游戏运行：未运行。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
