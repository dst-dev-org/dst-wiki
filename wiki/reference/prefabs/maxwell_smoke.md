---
title: "麦斯威尔烟（maxwell_smoke）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "发条残骸生成噩梦发条生物前的落点烟雾。maxwelltalker 也在出现、收尾和取消分支请求同一注册，原版未检出该组件的直接挂载。条目本身无音效。"
aliases: ["maxwell_smoke", "麦斯威尔烟", "消散烟", "maxwell 特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "components/maxwelltalker.lua", "prefabs/chessjunk.lua", "languages/chinese_s.po", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 麦斯威尔烟（maxwell_smoke）

## 快速判断

- 发条残骸修复完成或锤毁后抽中生成生物时，先在原地落烟。`maxwelltalker` 的台词分支也有生成调用。烟雾只负责表现。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L342-L346)、[残骸分支](../../../raw/current/scripts/prefabs/chessjunk.lua#L80-L118)
- 过场逻辑见 [[reference/components/maxwelltalker|麦斯威尔演出组件]]，显示对白时它会调用宿主的 [[reference/components/talker|talker]]。[对白](../../../raw/current/scripts/components/maxwelltalker.lua#L155-L162)
- 重要副作用：无音效字段——消散声（`maxwell/disappear(_adventure)`）由 `maxwelltalker` 在宿主上播放。[条目](../../../raw/current/scripts/fx.lua#L342-L346)
- 修改边界：台词宿主位置或残骸所在点一次性落点（不父挂）；动画是否重复未核验。[落点](../../../raw/current/scripts/components/maxwelltalker.lua#L46-L46)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `maxwell_smoke` | 通用表代理，非专服端以零延迟任务启动本地表现，无 `fn` | bank／build=`max_fx`，anim=`anim`；无音效、无 tint、无 transform。[条目](../../../raw/current/scripts/fx.lua#L342-L346) |

注册名在简中 .po 无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 通用表条目，无附加字段 | 单注册 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L342-L346) |
| 生成者：台词结束（两模式立即） | `DoTalk` 台词线程收尾有 `disappearanim` 时：冒险模式播 disappear_adventure 声后**立即**落点；普通模式关影子、播 disappear 声后**立即**落点——两分支都无延迟任务 | 组件路径，未检出原版直接挂载 | [收尾](../../../raw/current/scripts/components/maxwelltalker.lua#L182-L190) |
| 生成者：出现分支（普通模式延迟） | `DoTalk` 开场带 appearanim 时：冒险模式只出声 Sleep(1.4) 不生成；**普通模式 Sleep(0.4)→disappear 声→落点** | 组件路径，需自备宿主 | [开场](../../../raw/current/scripts/components/maxwelltalker.lua#L133-L142) |
| 生成者：取消分支（延迟任务） | `OnCancel` 在 `disableplayer` 生效、有 `wilson` 且其处于 `sleep`、配置了 `disappearanim` 时，冒险模式立即落点；普通模式 `DoTaskInTime(0.4)` 延迟任务内落点——**只有取消分支使用延迟任务** | 组件方法 | [取消](../../../raw/current/scripts/components/maxwelltalker.lua#L39-L54) |
| 生成者：发条残骸 | `SpawnScionAtXZ` 先在 `(x, 0, z)` 生成烟，再尝试生成噩梦发条生物 | 修理完成后延迟 0.7 秒调用，或锤毁时 `TryLuckRoll` 通过后调用 | [依赖](../../../raw/current/scripts/prefabs/chessjunk.lua#L23)、[落点](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L56)、[修理与锤毁](../../../raw/current/scripts/prefabs/chessjunk.lua#L80-L118) |
| 资源 | bank／build=`max_fx`（麦斯威尔专属资源） | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L342-L346) |

## 典型接入

### 复用消散烟

- 前提与选择：给自定义 talker 实体配表现时，先分清分支语义——台词收尾与冒险取消立即生成、普通出现与普通取消有 Sleep／延迟任务；fx 只管烟。
- 生效与撤销：落点烟雾通常在 `animover` 时回池，主模拟的代理按约 1 秒的任务回池。台词宿主的 `animqueueover` 移除监听管的是宿主自身。[回收](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[宿主收尾](../../../raw/current/scripts/components/maxwelltalker.lua#L182-L193)
- 原版依据见 [发条残骸落点](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L56) 和 [过场开场](../../../raw/current/scripts/components/maxwelltalker.lua#L133-L142)。

```lua
local fx = SpawnPrefab("maxwell_smoke")
fx.Transform:SetPosition(inst.Transform:GetWorldPosition())
```

- `ACTIONS.TALKTO` 先查 `talkable`，再查目标的 `maxwelltalker` 是否存在且未在说话。本快照 Lua 未检出 `AddComponent("maxwelltalker")`。要复用过场需自行接入，`SaveGameIndex:GetCurrentMode` 在联机环境的实际分支未测。[动作门禁](../../../raw/current/scripts/actions.lua#L1533-L1545)、[模式判断](../../../raw/current/scripts/components/maxwelltalker.lua#L133-L142)

## 常见陷阱与限制

- **误区：烟自带消散声**：数据条目无 sound；各分支的消散／再现声（两种冒险／普通音效名）都由 `maxwelltalker` 调用宿主发声器。[条目](../../../raw/current/scripts/fx.lua#L342-L346)
- **边界：三分支时序不同**：台词收尾两模式都立即、普通出现分支 Sleep 后生成、取消分支只有普通模式走 0.4 秒任务——三者在源码中是不同代码块，不能合并成"消散即生成"。[收尾](../../../raw/current/scripts/components/maxwelltalker.lua#L182-L190)
- **看到烟不能断定触发了台词。** 发条残骸生成烟后才尝试生成生物。这里改动的图鉴字段不控制烟雾生成。[生成顺序](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L56)、[图鉴分支](../../../raw/current/scripts/prefabs/chessjunk.lua#L191-L195)
- **边界：动画是否重复未核验**：工厂调用 `SetBankAndPlayAnimation`，未显式传循环参数，实际循环性未核验。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。单注册配置、加载器协议、maxwelltalker 三分支结构（台词收尾两模式立即／普通出现 Sleep 后／取消延迟任务）、chessjunk 声明辨析核验；.po 名称键定向核验无结果。未覆盖：`max_fx` 动画资源内容、组件宿主实体与端、冒险模式判定在联机的实际走向、晚加入时序。
- 游戏运行：未运行；烟雾视觉未实测。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。麦斯威尔烟还由发条残骸修复或锤毁抽中后生成，图鉴分支不改调用。maxwelltalker 未检出原版直接挂载，台词取消仅普通模式排 0.4 秒任务，宿主移除和表现回池分开。仅静态核对，未实机测试。
