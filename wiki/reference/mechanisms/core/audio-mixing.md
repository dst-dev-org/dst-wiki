---
title: 声音预加载与混音切换
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查声音文件何时预加载、TheMixer 如何按优先级切换通道音量，以及暂停、滤镜和循环声各自的撤销条件。
aliases: [TheMixer, PushMix, PopMix, DeleteMix, PreloadSounds, 暂停混音, 声音预加载]
tags: [mechanism, engine, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mixer.lua
  - mixes.lua
  - preloadsounds.lua
  - main.lua
  - mainfunctions.lua
  - update.lua
  - gamelogic.lua
  - gamemodes.lua
  - constants.lua
  - dlcsupport.lua
  - easing.lua
  - widgets/moonstormover.lua
  - components/dsp.lua
  - prefabs/forest.lua
  - prefabs/cave.lua
reliability: verified
validation: source-reviewed
status: active
---

# 声音预加载与混音切换

## 快速判断

- **职责与适用**　文件预读、播放事件、调节通道音量各有入口。排查“风暴结束仍有声音”时，要同时查混音的退出和发声器的停止调用。[预读](../../../../raw/current/scripts/preloadsounds.lua#L270-L273) [月风暴表现](../../../../raw/current/scripts/widgets/moonstormover.lua#L326-L340)
- **优先使用**　查音量覆盖先看 `TheMixer.stack[1]` 的优先级和通道表，再看是否仍在过渡。查闷音、滤频去看 [[reference/components/dsp|世界组件 dsp]]。[排序](../../../../raw/current/scripts/mixer.lua#L132-L145) [刷新滤镜](../../../../raw/current/scripts/components/dsp.lua#L81-L108)
- **重要副作用**　每次成功推入都追加一项，按名字弹出只移走首个匹配项。重复推入后弹一次，原效果可能还在。[推入](../../../../raw/current/scripts/mixer.lua#L134-L145) [弹出](../../../../raw/current/scripts/mixer.lua#L103-L113)
- **修改边界**　启动脚本创建 `TheMixer`、`WallUpdate` 驱动它时均未按专服跳过。森林、洞穴安装 `dsp` 另有非专服条件。不能由 Lua 对象存在推断专服有实际声音输出。[创建](../../../../raw/current/scripts/main.lua#L281-L284) [驱动](../../../../raw/current/scripts/update.lua#L71-L76) [森林](../../../../raw/current/scripts/prefabs/forest.lua#L629-L632) [洞穴](../../../../raw/current/scripts/prefabs/cave.lua#L339-L344)

## 关键流程

### 为什么载入了声音脚本却没看到文件预读

1. `main.lua` 先载入 `mainfunctions` 和 `preloadsounds`，之后才载入 `constants`。声音表和函数定义在前，事件音乐常量等到调用时才取。[加载顺序](../../../../raw/current/scripts/main.lua#L185-L187) [常量](../../../../raw/current/scripts/main.lua#L206) [读取位置](../../../../raw/current/scripts/preloadsounds.lua#L286-L290)
2. 在本版全部 Lua 中按 `PreloadSounds` 和 `PreloadSoundList` 查直连调用，前者的外部调用在 `GlobalInit` 的 `PLATFORM == "PS4"` 分支，启动处还要求 `RUN_GLOBAL_INIT`。这条路径不能外推到所有平台或每次换世界。[启动条件](../../../../raw/current/scripts/main.lua#L454-L455) [平台条件](../../../../raw/current/scripts/mainfunctions.lua#L1478-L1485)
3. `PreloadSounds` 先用 `IsDLCInstalled(REIGN_OF_GIANTS)` 决定是否预读 DLC 表，接着读主表，最后按节庆、特殊活动、默认前端音乐的优先顺序取首个有效表的 `bank`。`PreloadSoundList` 给各文件名加 `sound/` 前缀并调用 `TheSim:PreloadFile`。这里检查安装状态。生成参数中的 DLC 启用表见 [[reference/mechanisms/core/terrain-postload|地皮表现、世界生成替换与平台加载补丁]]。[安装查询](../../../../raw/current/scripts/dlcsupport.lua#L137-L142) [两份清单](../../../../raw/current/scripts/preloadsounds.lua#L3-L25) [预读路径](../../../../raw/current/scripts/preloadsounds.lua#L270-L291) [音乐表中的 bank 与 sound](../../../../raw/current/scripts/constants.lua#L1002-L1021)

### 哪份混音决定音量

`main.lua` 调用 `Mixer.Mixer()` 后才载入 `mixes`，由该文件向全局实例登记配置，随后推入 `start`。它的优先级为 0，配置的淡入时间为 1，但空栈首次推入直接应用各通道。[启动](../../../../raw/current/scripts/main.lua#L281-L284) [初始配置](../../../../raw/current/scripts/mixes.lua#L44-L55) [首次应用](../../../../raw/current/scripts/mixer.lua#L138-L145)

| 操作 | 对栈与通道的影响 |
|---|---|
| `AddNewMix(name, fadetime, priority, levels)` | 按名存入新对象，缺省时间为 1，优先级为 0，逐项复制通道表并返回对象。重名覆盖登记表，已入栈对象仍是原引用。原版 `moonstorm` 有两次相同配置的登记。[实现](../../../../raw/current/scripts/mixer.lua#L43-L53) [第一处](../../../../raw/current/scripts/mixes.lua#L128-L139) [第二处](../../../../raw/current/scripts/mixes.lua#L173-L184) |
| `PushMix(name)` | 名称未登记则跳过。已有栈顶时，按优先级从高到低排序，首项对象变化才启动过渡。同优先级没有先后裁决条件，不宜依赖“最后推入者获胜”。[比较与分支](../../../../raw/current/scripts/mixer.lua#L132-L145) |
| `PopMix(name)` | 移除首个同名项，首项对象变化时调用 `Blend`。弹空后无法取到新快照，也没有自动还原到初始音量的步骤。[弹出](../../../../raw/current/scripts/mixer.lua#L103-L113) [快照](../../../../raw/current/scripts/mixer.lua#L56-L70) |
| `DeleteMix(name)` | 同样按名移除一项，首项对象变化时直接调新首项的 `Apply`，不删除登记表中的名字，也未清旧快照。删掉唯一项时新首项为空，存在索引空值的风险。[直接应用](../../../../raw/current/scripts/mixer.lua#L118-L126) |
| `Mix:SetLevel` 与 `TheMixer:SetLevel` | 前者设置配置表的通道值，`Mix:Apply` 才逐项写入引擎。后者直接调用 `TheSim:SetSoundVolume`，例如世界激活时写 `master`。[配置与应用](../../../../raw/current/scripts/mixer.lua#L20-L31) [直写](../../../../raw/current/scripts/mixer.lua#L73-L79) [激活](../../../../raw/current/scripts/gamelogic.lua#L703-L707) |

`Blend` 按**新栈顶列出的通道**读取现有引擎音量，重置计时。`WallUpdate(dt)` 每次交给 `Mixer:Update` 的是墙钟更新步长。正时长过渡按累计时间线性插值，比值大于 1 时清快照并应用栈顶。新表省略的通道不会因切换而自动恢复。零时长配置仍可能进入 `Blend`，更新代码直接做除法，未单列零时长分支。[采样](../../../../raw/current/scripts/mixer.lua#L56-L70) [墙钟更新](../../../../raw/current/scripts/update.lua#L33-L34) [调用](../../../../raw/current/scripts/update.lua#L71-L72) [推进](../../../../raw/current/scripts/mixer.lua#L82-L100) [线性公式](../../../../raw/current/scripts/easing.lua#L40-L41)

### 滤镜何时消退

`dsp` 里的局部函数 `RefreshDSP` 分别合并低通与高通，同类同通道由后层覆盖。变化的值传给混音器，消失的键请求清除。该组件省略时长时先补 0，直接调用混音器的设置方法省略时长则默认 3。混音器从当前记录的频率起步，无记录时低通从 25000、高通从 0 起步，非正时长直接提交目标值。[合并与对比](../../../../raw/current/scripts/components/dsp.lua#L81-L126) [起点](../../../../raw/current/scripts/mixer.lua#L151-L152) [设置](../../../../raw/current/scripts/mixer.lua#L224-L254)

`ClearLowPassFilter` 和 `ClearHighPassFilter` 把各自目标设回起点常量。即使没有混音快照，`Update` 也会推进滤镜。`UpdateFilters` 先分别更新频率，清理时还会检查同通道另一种滤镜是否生效或仍在过渡，再决定是否调用 `TheSim:ClearDSP`。[清除请求](../../../../raw/current/scripts/mixer.lua#L258-L263) [更新入口](../../../../raw/current/scripts/mixer.lua#L100) [插值](../../../../raw/current/scripts/mixer.lua#L154-L179) [清理条件](../../../../raw/current/scripts/mixer.lua#L184-L216)

## 典型接入

### 进入世界与两种暂停

- 世界监听 `playeractivated`。玩家是无缝切换目标时回调提前退出。其余情况下，若世界未停用，按淡入状态直接调用 `ActivateWorld` 或交给前端淡入回调。`ActivateWorld` 执行时仍检查世界存在且未停用，随后解除本地暂停、恢复 `master` 至 1，推入 `override_normal_mix` 或 `normal`。覆盖属性先看世界设置，再查游戏模式。停用世界的代码按字面量弹出 `normal`，不能据此认定覆盖名一并移除。[监听](../../../../raw/current/scripts/gamelogic.lua#L993-L996) [切换与淡入分支](../../../../raw/current/scripts/gamelogic.lua#L711-L731) [激活与停用](../../../../raw/current/scripts/gamelogic.lua#L693-L707) [属性查找](../../../../raw/current/scripts/gamemodes.lua#L205-L210) [模式示例](../../../../raw/current/scripts/gamemodes.lua#L85) [覆盖配置](../../../../raw/current/scripts/mixes.lua#L159-L170)
- `SetPause` 在状态改变时推入或弹出 `pause`，其优先级 4、HUD 通道目标 0.6。`OnServerPauseDirty` 则看 `(pause or autopause) and not gameautopause`，由假变真推入 `serverpause`，为假时尝试 `DeleteMix`。这份配置优先级为 2147483647，HUD 为 1，表内其余通道为 0。[本地暂停](../../../../raw/current/scripts/mainfunctions.lua#L967-L974) [服务器暂停](../../../../raw/current/scripts/mainfunctions.lua#L801-L822) [通道名](../../../../raw/current/scripts/mixes.lua#L3-L12) [两份配置](../../../../raw/current/scripts/mixes.lua#L58-L83)

### 同步退出月风暴混音和循环声

`moonstormover` 在 `fade > 0` 且尘效尚未显示时推入混音，并由焦点实体单独播放具名循环声。`fade` 仍为正且尘效已显示时，声音分支改为调整该声音的音量。`fade` 不再为正且尘效仍显示时，控件隐藏尘效、弹出混音并停止具名声。复用这种做法时，把推入放在状态切换处，退出时分别处理两个对象。[控件分支](../../../../raw/current/scripts/widgets/moonstormover.lua#L326-L340)

## 验证记录

- 源码审阅　2026-12-12，Steam buildid 26797476。核对预载入口、混音注册与切换、暂停、滤镜及月风暴控件。
- 未覆盖　引擎侧其他预载路径、实际音频输出、零时长运算的运行结果及全部游戏模式的退出清理。
- 游戏运行　未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

同一更新函数中的镜头偏移见 [[reference/mechanisms/core/camera-postprocess|镜头抖动与画面后处理]]。返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
