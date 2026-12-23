---
title: "唱歌贝壳（singingshell_octave3／singingshell_octave4／singingshell_octave5）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "三种贝壳钟的十二音步、走近触发、右键和作祟移调。区分恢复音步与实际鸣响，说明播放时的植物照料、获取和锤碎掉落。"
aliases: ["singingshell_octave3", "singingshell_octave4", "singingshell_octave5", "低音贝壳钟", "中音贝壳钟", "高音贝壳钟", "唱歌贝壳", "贝壳钟", "调音", "tune"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/singingshell.lua", "components/cyclable.lua", "components/singingshelltrigger.lua", "components/singingshellmanager.lua", "prefabs/player_common.lua", "prefabs/shell_cluster.lua", "prefabs/crabking.lua", "prefabs/hermitcrab.lua", "prefabs/farm_plants.lua", "components/lootdropper.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/wes.lua", "prefabs/pickaxe.lua", "components/tool.lua", "components/workable.lua", "components/submersible.lua", "map/static_layouts/hermitcrab_01.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "components/farmplanttendable.lua", "components/hauntable.lua", "prefabs/singingshell_wintersfeastbug.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 唱歌贝壳（singingshell_octave3／singingshell_octave4／singingshell_octave5）

## 快速判断

- 职责与适用：`prefabs/singingshell.lua` 末尾一组注册——`MakeShell(octave)` 循环体注册 `singingshell_octave5`／`octave4`／`octave3`（名字是运行时拼接，无 `singingshell` 裸名注册），外加一个独立 FX `singingshell_critterfx`。三件贝壳共享同一 `fn`：12 步 `cyclable` 音符轮、走近鸣响、锤碎出 FX。适合抄"同一工厂多注册名 + 按参数差异化 + 世界级管理器联动"的组装。[注册](../../../raw/current/scripts/prefabs/singingshell.lua#L309-L312)
- 优先使用：查三件差异看[注册与构造](#注册与构造)；查鸣响/调音/照料规则看[音符轮与鸣响](#音符轮与鸣响)；查获取链看[获取链](#获取链)。
- **活动登记。** 丢下或唤醒时向世界登记，有需要就挂 `singingshellmanager`。入包、休眠或移除时注销。管理器还计入翅铃，最后一个活动对象注销后才移除。[登记](../../../raw/current/scripts/prefabs/singingshell.lua#L83-L95)、[挂接](../../../raw/current/scripts/prefabs/singingshell.lua#L169-L202)、[末件注销](../../../raw/current/scripts/components/singingshellmanager.lua#L49-L54)、[翅铃](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L71-L83)
- **范围。** 下文讲三种海边贝壳钟及其锤碎表现。翅铃是另一种独立注册的发声物件，复用扫描和调音机制。植物侧规则见 [[reference/components/farmplanttendable]]。[翅铃注册](../../../raw/current/scripts/prefabs/singingshell_wintersfeastbug.lua#L182-L184)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L352199-L352207)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `singingshell_octave5` | `MakeShell(5, nil, nil, prefabs)` → `Prefab("singingshell_octave"..octave, …)`（拼接注册名） | 浮水 small×0.95；音效文件 `sea_sound_3_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L309)、[浮水表](../../../raw/current/scripts/prefabs/singingshell.lua#L25-L30)、[音效选择](../../../raw/current/scripts/prefabs/singingshell.lua#L161) |
| `singingshell_octave4` | `MakeShell(4, nil, nil, prefabs)` | 浮水 med×0.58；音效 `sea_sound_2_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L310) |
| `singingshell_octave3` | `MakeShell(3, nil, nil, prefabs)` | 浮水 med×0.68；音效 `sea_sound_1_LP`。[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L311) |
| `singingshell_critterfx` | `critterfn`：独立小生物 FX，bank `singingshell_creature`、build `singingshell_creature_basic`，随机 `break_1~3` 动画 → 主模拟接 `animover` 双监听与落水/登船处理，`persists=false`、标签 `NOCLICK`＋`FX` | 纯表现：贝壳被锤碎时生成，随机演出"破壳→惊叫→跳→钻地"，按所在平台是木/非木生成 `singingshell_creature_woodfx`／`rockfx` 后自移除；无平台且非可视地面则水花消失。[critterfx](../../../raw/current/scripts/prefabs/singingshell.lua#L215-L307)；状态链、生成点与双端对照的完整展开见 [[reference/prefabs/shatter|一次性碎裂与爆裂表现族]]。 |

**三个八度没有 postinit 分支**：`MakeShell` 的 `common_postinit`／`master_postinit` 参数三处调用都传 `nil`，差异全部来自 `octave` 数值本身——浮水尺寸/缩放（`FLOATER_SIZES`）、音效文件序号、库存图标前缀 `singingshell_octaveN_` 与资产声明。因此"逐字展开实际注册名"后核对，除上述四点外三件行为完全一致。[工厂签名](../../../raw/current/scripts/prefabs/singingshell.lua#L113-L126)、[资产](../../../raw/current/scripts/prefabs/singingshell.lua#L117-L123)

贝壳公共构造：bank/build `singingshell` 动画 `idle`、`pickupsound "rock"`、标签 `singingshell`；主模拟段依次挂 scrapbook 字段、`_activatefn = PlaySound`、`_octave`／`_variation = math.random(3)`、`inspectable`（描述带当前音名）、`inventoryitem`（落地登记/入包注销、`SetSinks(false)` 不沉）、按 variation 换符号与库存图、`lootdropper`（共享掉落表 `singingshell`：蜗牛龟壳片 1.0＋0.3）、`workable`（HAMMER 1 下，完成即掉落+FX+移除，`savestate = false`）、`cyclable`（12 步、初始随机步）、`hauntable`（`HAUNT_SMALL`=3，`OnHaunt` 见下）、`OnSave`/`OnLoad`（只存 variation）、唤醒登记和休眠、移除时注销。[公共构造](../../../raw/current/scripts/prefabs/singingshell.lua#L125-L209)、[掉落表](../../../raw/current/scripts/prefabs/singingshell.lua#L18-L22)

## 音符轮与鸣响

- **音符**：`cyclable` 12 步对应 `NOTES` 表 12 个音名（C…B）；检视文案经 `getdescription` 用 `subfmt` 注入当前音名。先安装回调、设为 12 档，再单参 `SetStep` 随机选步。回调仍执行，是否发声由宿主判断。[音名表](../../../raw/current/scripts/prefabs/singingshell.lua#L32-L46)、[描述](../../../raw/current/scripts/prefabs/singingshell.lua#L97-L99)、[初始步](../../../raw/current/scripts/prefabs/singingshell.lua#L187-L190)、[cyclable 定义](../../../raw/current/scripts/components/cyclable.lua#L17-L30)、[设置与回调](../../../raw/current/scripts/components/cyclable.lua#L40-L46)
- **先查播放条件。** 在 `27519578`，`PlaySound` 遇到 `POPULATING`、已休眠、`sleepstatepending` 或 `GetTimeAlive() == 0` 会直接返回。通过后才以 `note = step - 1 + 0.1` 播放当前音步（0.1 至 11.1），播 `music` 动画并尝试照料植物。发声本身不改音步。[触发条件与效果](../../../raw/current/scripts/prefabs/singingshell.lua#L48-L68)
- **植物照料。** 半径 2 内带 `tendable_farmplant` 标签且有组件的植物收到 `TendTo(doer)`。走近和右键传玩家，作祟传作祟者。运行时若另行设步且未传操作者，通过播放条件后仍可能传 `nil`。植株的 `ontendto` 调用不以操作者存在为前提，成功后组件清掉可照料状态。[范围](../../../raw/current/scripts/tuning.lua#L5539-L5540)、[调用](../../../raw/current/scripts/prefabs/singingshell.lua#L58-L64)、[组件](../../../raw/current/scripts/components/farmplanttendable.lua#L21-L26)、[植株绑定](../../../raw/current/scripts/prefabs/farm_plants.lua#L869-L870)、[快乐压力](../../../raw/current/scripts/prefabs/farm_plants.lua#L115-L119)
- **玩家右键调音**：`ACTIONS.CYCLE`（rmb、priority 2，目标带 `singingshell` 标签时显示 "TUNE"）→ `cyclable:Cycle(doer)` 步进（12→1 环绕）→ `OnCycle` → 满足播放条件才鸣响新音符。[动作声明](../../../raw/current/scripts/actions.lua#L520)、[CYCLE 动作](../../../raw/current/scripts/actions.lua#L5182-L5202)、[Cycle 实现](../../../raw/current/scripts/components/cyclable.lua#L48-L64)
- **走近。** 玩家触发器在半径 4 内首次发现贝壳钟时，先写入重叠表，再调用 `_activatefn(shell, player)` 播当前音。旧版出生与 `exitlimbo` 的预登记已移除。若首轮因静默条件没有发声，持续命中不会补响。至少一轮未命中后再次进入才会重试。[玩家组件](../../../raw/current/scripts/prefabs/player_common.lua#L2846-L2847)、[重叠更新](../../../raw/current/scripts/components/singingshelltrigger.lua#L58-L75)、[当前接线](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L172)、[旧预登记](../../../raw/archive/build-27075228/scripts/prefabs/singingshell.lua#L118-L127)、[管理器启停](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39)
- **作祟移调。** `haunter.isplayer` 且随机数大于 0.25 时直接 `Cycle`，另一次随机数大于 0.5 时反向。新版本不再派发旧的 `ontuned`。该宿主的 `OnHaunt` 也没有显式返回真，因此调音发生后仍可能进入组件的失败冷却分支。不要靠 `haunted` 事件统计移调。[当前回调](../../../raw/current/scripts/prefabs/singingshell.lua#L77-L81)、[主模拟安装](../../../raw/current/scripts/prefabs/singingshell.lua#L192-L194)、[旧事件](../../../raw/archive/build-27075228/scripts/prefabs/singingshell.lua#L81-L86)、[概率](../../../raw/current/scripts/tuning.lua#L3062)、[成功与失败](../../../raw/current/scripts/components/hauntable.lua#L88-L112)

## 获取链

| 来源 | 规则 | 证据 |
|---|---|---|
| [[reference/prefabs/shell_cluster|贝壳堆]] `shell_cluster` | 隐士岛静态布局 `hermitcrab_01` 放置，初始需 3 点 `MINE` 工作量。韦斯用普通鹤嘴锄、仅计基础 0.75 倍率时要敲四次。挖尽时三音各必出 1 件，另各按基础 50% 掷骰，实际机会可受幸运修正。沉海后可由绞盘打捞 | [布局放置](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L158)、[采掘配置](../../../raw/current/scripts/prefabs/shell_cluster.lua#L93-L98)、[工作量](../../../raw/current/scripts/tuning.lua#L866)、[工具](../../../raw/current/scripts/prefabs/pickaxe.lua#L102)、[工具默认值](../../../raw/current/scripts/components/tool.lua#L41-L45)、[工作量换算](../../../raw/current/scripts/actions.lua#L1704-L1718)、[扣除与收尾](../../../raw/current/scripts/components/workable.lua#L130-L144)、[韦斯采掘](../../../raw/current/scripts/prefabs/wes.lua#L63-L65)、[倍率值](../../../raw/current/scripts/tuning.lua#L2730)、[掉落表](../../../raw/current/scripts/prefabs/shell_cluster.lua#L19-L27)、[通用判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[打捞](../../../raw/current/scripts/components/submersible.lua#L181-L195) |
| 蟹王掉落 | `crabking` 掉落表：octave3 ×3 档（1.0/0.5/0.25）、octave4 ×4 档、octave5 ×5 档——0.5/0.25 档同为共享掉落表内的**基础概率**，经 `GetChance` 幸运修正后才是实际机会 | [掉落表](../../../raw/current/scripts/prefabs/crabking.lua#L101-L112)、[GetChance](../../../raw/current/scripts/components/lootdropper.lua#L173-L184) |
| 婆婆礼袋 | 好感奖励函数里 3 连抽 `hermit_bundle_shell_loots`（octave5 权重 2、octave4 权重 2、octave3 权重 1），用于默认/4/5/7 级奖励 | [权重表](../../../raw/current/scripts/prefabs/hermitcrab.lua#L849-L854)、[奖励](../../../raw/current/scripts/prefabs/hermitcrab.lua#L878-L885)、[4 级](../../../raw/current/scripts/prefabs/hermitcrab.lua#L913-L921)、[5 级](../../../raw/current/scripts/prefabs/hermitcrab.lua#L924-L932)、[7 级](../../../raw/current/scripts/prefabs/hermitcrab.lua#L944-L952) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`cyclable` | 12 步音符轮、`Cycle` 步进环绕、随机设步会调用回调 | 主模拟；播放和照料另查宿主状态 | [[reference/components/cyclable]]；[配置](../../../raw/current/scripts/prefabs/singingshell.lua#L187-L190) |
| 组件：`workable` | HAMMER 1 下、`savestate=false`、完成掉落+FX+移除 | 主模拟；锤击进度不写档 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/singingshell.lua#L181-L185) |
| 组件：`lootdropper` | 共享掉落表 `"singingshell"`（蜗牛龟壳片 1.0＋0.3） | 主模拟；表键与实体标签同名 | [[reference/components/lootdropper]]；[掉落表](../../../raw/current/scripts/prefabs/singingshell.lua#L18-L22) |
| 组件：`inventoryitem`／`hauntable` | 落地登记/入包注销活跃壳、`SetSinks(false)`；作祟移调 | 主模拟；三件一致 | [[reference/components/inventoryitem]]、[[reference/components/hauntable]]；[接线](../../../raw/current/scripts/prefabs/singingshell.lua#L169-L202) |
| 组件：`singingshelltrigger`（玩家侧） | 玩家 半径 4 触发 `_activatefn`（尝试播放，不调音） | 每个玩家都挂；`death` 停更、复活重启 | [[reference/components/singingshelltrigger]]；[挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2846-L2847) |
| 世界组件：`singingshellmanager` | 贝壳钟和翅铃共用的活跃登记表；驱动全部玩家触发更新，最后一个注销即移除 | 按需动态添加/移除（master only） | [[reference/components/singingshellmanager]]；[启停](../../../raw/current/scripts/components/singingshellmanager.lua#L27-L39) |
| 组件：`farmplanttendable`（消费端） | 鸣响时 半径 2 内 `tendable_farmplant` 被 `TendTo(doer)` | 照料对象是植物本体 | [[reference/components/farmplanttendable]]；[分发](../../../raw/current/scripts/prefabs/singingshell.lua#L58-L63) |
| 关联 Prefab：`shell_cluster`／`crabking`／`hermitcrab` | 三条获取来源（见[获取链](#获取链)） | 另见 [[reference/prefabs/crabking|蟹王]] 与 [[reference/prefabs/hermitcrab|隐士蟹]] | [[reference/prefabs/shell_cluster|贝壳堆]]；[掉落表](../../../raw/current/scripts/prefabs/crabking.lua#L101-L112)、[权重](../../../raw/current/scripts/prefabs/hermitcrab.lua#L849-L854) |
| 资源：`anim/singingshell.zip`＋`singingshell_creature_basic.zip`＋3×3 库存图 | 三件共用 bank/build，按 `octaveN_variation` 换符号与图标 | variation 1~3 随机、存档保留 | [资产](../../../raw/current/scripts/prefabs/singingshell.lua#L117-L123)、[换图](../../../raw/current/scripts/prefabs/singingshell.lua#L174-L176) |

## 常见陷阱与限制

- **注册名是"运行时拼接"的**：`Prefab("singingshell_octave"..octave, …)`，实际注册名只有 `singingshell_octave3/4/5` 三件；按 `Prefab("singingshell")` 精确匹配找不到任何注册。`singingshell` 只是实体标签与共享掉落表键。[拼接](../../../raw/current/scripts/prefabs/singingshell.lua#L211)、[标签](../../../raw/current/scripts/prefabs/singingshell.lua#L141)
- **走近只尝试播放。** `_activatefn` 指向 `PlaySound`。玩家主动调音和作祟才走切档，初始化、读档和其他脚本也可以直接设步。[走近入口](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L159)、[直接切档](../../../raw/current/scripts/components/cyclable.lua#L40-L64)
- **分清动作门禁。** 旧的 `OnActivate` 没接到走近触发器，现已删除。关闭 `cancycle` 只挡动作路径，不能阻止走近或作祟直接调用。[旧定义](../../../raw/archive/build-27075228/scripts/prefabs/singingshell.lua#L69-L72)、[动作](../../../raw/current/scripts/actions.lua#L5189-L5199)、[作祟](../../../raw/current/scripts/prefabs/singingshell.lua#L77-L81)
- **外观和音步分别存档。** 外观编号 `variation` 为 1 至 3，决定符号和图标。音步由组件保存，读档经 `SetStep` 恢复且不传 `doer`。[外观](../../../raw/current/scripts/prefabs/singingshell.lua#L101-L111)、[音步](../../../raw/current/scripts/components/cyclable.lua#L66-L77)
- **恢复音步不会在世界装载中补响。** `PopulateWorld` 设 `POPULATING` 后按存档创建实体。组件的 `OnLoad` 虽会触发回调，贝壳的播放函数在此阶段提前返回，动画和照料也跳过。此结论限于这个加载阶段。[置位](../../../raw/current/scripts/gamelogic.lua#L358-L360)、[装载实体](../../../raw/current/scripts/gamelogic.lua#L614-L620)、[写入存档数据](../../../raw/current/scripts/mainfunctions.lua#L503)、[调用组件](../../../raw/current/scripts/entityscript.lua#L2013-L2020)、[播放早退](../../../raw/current/scripts/prefabs/singingshell.lua#L50-L56)、[复位](../../../raw/current/scripts/gamelogic.lua#L652-L654)
- **锤碎 `savestate = false`**：workable 进度不写档，读档后重建为未敲状态；掉落表键与实体标签同名（`singingshell`）但语义不同。[workable 配置](../../../raw/current/scripts/prefabs/singingshell.lua#L181-L185)
- **名称**：三件实显"低音贝壳钟／中音贝壳钟／高音贝壳钟"（octave3 低、octave5 高），critterfx 为无官方名的 FX（按注册名+效果描述登记）。[po](../../../raw/current/scripts/languages/chinese_s.po#L352184-L352197)

## 验证记录

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `singingshell.lua` 全文（工厂、注册、critterfx）、`cyclable.lua`／`singingshelltrigger.lua`／`singingshellmanager.lua` 全文（含 cyclable 的存取与读档回调、doer 传参）、`player_common.lua` 组件挂载行、`actions.lua` CYCLE、`shell_cluster.lua` 全文与 `submersible.lua` 打捞段、`crabking.lua` 掉落表、`hermitcrab.lua` 礼袋权重、`farm_plants.lua` 的 `ontendto` 结算、`lootdropper.lua` 的 GetChance 与掉落表判定段、`hermitcrab_01` 布局条目、tuning 与 po；"无 `singingshell` 裸注册"与 `ontuned` 无监听按全库 grep 核过。未覆盖：`farmplanttendable` 照料内部全貌、音效资源文件、`sea_sound_*_LP` 与 note 参数的音频映射。
- 游戏运行：未运行。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。

- 2026-12-20 按 Steam buildid 27519578 核对。贝壳钟设步仍进入回调，世界装载期间播放和照料都跳过。走近先记重叠，作祟不再发 ontuned。仅静态核对，未实机测试。
