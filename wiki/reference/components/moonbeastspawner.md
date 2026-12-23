---
title: "moonbeastspawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "月亮石（moonbase）开始充能时对附近的“可疑的月岩”调用 Reanimate，之后周期性尝试将符合条件的 werepig 和 hound 变为月亮兽并补怪，停充时按需石化。"
aliases: ["moonbeastspawner", "月亮石怪兽生成器", "月台怪兽生成器", "月亮怪兽波次", "moonbase 充能刷怪"]
tags: [component, ai, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/moonbeastspawner.lua", "prefabs/moonbase.lua", "prefabs/fence_electric.lua", "prefabs/gargoyles.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# moonbeastspawner

## 快速判断

- 职责与适用：月亮石（`moonbase`）的服务端组件。每次启动时，对范围内的“可疑的月岩”（`gargoyle` 标签）逐一调用 `Reanimate`。之后默认每 3 秒一轮，变身分支跳过 `gargoyle`，只处理符合条件的 `werepig` 和 `hound`，并按 `maxspawns`（默认 6）尝试补怪。月亮石休眠时还可能随机破坏墙或玩家骨架，麻刺节点除外。[月亮石](../../../raw/current/scripts/languages/chinese_s.po#L348395-L348397) [构造默认值](../../../raw/current/scripts/components/moonbeastspawner.lua#L1-L10) [启动](../../../raw/current/scripts/components/moonbeastspawner.lua#L194-L208) [波次生成](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L177)
- 优先使用：需要"充能期间持续刷怪、停充即石化"的 Boss 场景节奏 → `Start()`／`Stop()`／`ForcePetrify()` 三个入口；原版全部由 moonbase 的 timer/fullmoon 逻辑驱动。[moonbase.lua:704](../../../raw/current/scripts/prefabs/moonbase.lua#L704)
- 重要副作用：变身不生成新位实体而是"替换"——旧实体隐藏、`persists = false` 后移除，新实体继承位置朝向并 `TrackEntity("moonbase")`；busy 状态的实体挂 `newstate` 监听等空闲再变。[MorphMoonBeast](../../../raw/current/scripts/components/moonbeastspawner.lua#L25-L41)
- 修改边界：组件无 OnSave/OnLoad，刷怪节奏完全由 moonbase 的 timer 状态重建；`Stop()` 时若 moonbase 在玩家屏幕外，直接 `ForcePetrify()` 兜底（正常石化由脑处理）。[Stop](../../../raw/current/scripts/components/moonbeastspawner.lua#L210-L222)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| 构造 | `(inst)` | `range = 30`、`period = 3`、`maxspawns = 6`，均可构造后改；`started`／`task`／`cc` 为运行状态。[moonbeastspawner.lua:1-10](../../../raw/current/scripts/components/moonbeastspawner.lua#L1-L10) |
| `Start()` | 无参 | 已启动时直接跳过。启动时先逐个调用 `v:Reanimate(self.inst)`，再安排 `DoSpawn` 周期任务。调用不保证复活。没有进行中的复苏任务时，“可疑的月岩”的剩余开采量若不超过 `TUNING.GARGOYLE_MINE_LOW` 就会碎裂；即使进入变身流程，`death` 变体生成的生物也会立即死亡。[启动顺序](../../../raw/current/scripts/components/moonbeastspawner.lua#L194-L208) [开采量判断](../../../raw/current/scripts/prefabs/gargoyles.lua#L133-L147) [死亡变体](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L119) |
| `Stop()` | 无参 | 取消任务并清 `cc`；宿主 `IsAsleep()` 时调 `ForcePetrify()`。[moonbeastspawner.lua:210-222](../../../raw/current/scripts/components/moonbeastspawner.lua#L210-L222) |
| `ForcePetrify()` | 无参 | 范围内所有 `moonbeast`：有 brain 则 `brain:ForcePetrify()`，屏幕外推 `moonpetrify` 事件。[moonbeastspawner.lua:181-192](../../../raw/current/scripts/components/moonbeastspawner.lua#L181-L192) |
| `DoSpawn` 内部循环 | 周期闭包 | busy 变身候选挂 `newstate` 延迟变身；月亮石清醒时被冻/睡的原生月亮兽记入 `cc` 表并随机放 wake/thaw；月亮石休眠时，在跳过变身且有 combat 的候选中逐个按 25% 抽取工作者。有工作者才在半径 10 内查 `wall` 或 `playerskeleton`，剔除 `fence_electric` 后逐个随机判定，命中则优先击杀活体，否则摧毁可工作的对象。随后按工作者逐次对月亮石调 `WorkedBy(v, 1)`，中途停充即返回。末尾按候选数与 `maxspawns` 的差额尝试补怪，本轮最多补 1 或 2 只。[moonbeastspawner.lua:61-177](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L177) |
| 候选与生成池 | tag/名字表 | 周期搜索的候选标签为 `gargoyle`、`werepig`、`hound`（排除 `INLIMBO`）；其中带 `moonbeast`、`gargoyle` 或 `clay` 的实体跳过变身，仍计入补怪所用的候选数；生成池 `MOONBEASTS = {"moonhound", "moonpig"}`。五种“可疑的月岩”按 `hound` 和 `werepig` 共用两个名称键。[名称覆盖](../../../raw/current/scripts/prefabs/gargoyles.lua#L173) [变体](../../../raw/current/scripts/prefabs/gargoyles.lua#L281-L347) [GARGOYLE_HOUND](../../../raw/current/scripts/languages/chinese_s.po#L345850-L345852) [GARGOYLE_WEREPIG](../../../raw/current/scripts/languages/chinese_s.po#L345855-L345857) [补怪计数](../../../raw/current/scripts/components/moonbeastspawner.lua#L139-L140) [候选 tag](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L63) [循环跳过](../../../raw/current/scripts/components/moonbeastspawner.lua#L79-L84) [生成池](../../../raw/current/scripts/components/moonbeastspawner.lua#L19-L23) |

## 典型接入

### 复用月亮石充能节奏（原版触发链参照）

- 前提与选择：以月亮石为例，宿主具有 AnimState 和 timer；原版入口是 moonbase 给满月＋法杖充能时启动 timer，timer 到点或修理完成再 `Start`／`Stop`，模组不宜绕开宿主直接长期 `Start`。
- 生效与撤销：`Start` 到 `Stop` 之间持续刷怪；任何一次 `Stop` 都会清任务并按需石化场上月亮兽。
- 原版依据：启动点 [moonbase.lua:443](../../../raw/current/scripts/prefabs/moonbase.lua#L443)（timer `moonchargepre` 到点）与 [270](../../../raw/current/scripts/prefabs/moonbase.lua#L270)（充能中重入），停止点 [242](../../../raw/current/scripts/prefabs/moonbase.lua#L242)、[292](../../../raw/current/scripts/prefabs/moonbase.lua#L292)，充能被打断时 [492](../../../raw/current/scripts/prefabs/moonbase.lua#L492) 强制石化。

```lua
-- 宿主 prefab 的服务端 master_postinit 中：
inst:AddComponent("moonbeastspawner")
inst.components.moonbeastspawner.range = 24        -- 可选：覆盖默认 30
inst.components.moonbeastspawner.maxspawns = 4     -- 可选：覆盖默认 6
-- 充能开始时：
inst.components.moonbeastspawner:Start()
-- 充能结束／被打断时：
inst.components.moonbeastspawner:Stop()
-- 立即石化场上月亮兽（不经过脑的定时）：
inst.components.moonbeastspawner:ForcePetrify()
```

- 调整与验证：麻刺节点同时带 `wall` 和 `fence_electric`，因此跳过这次离屏破坏。排除标签只用于墙和骨架的搜索，月亮石本身仍可能被工作者损坏。[麻刺节点](../../../raw/current/scripts/languages/chinese_s.po#L345445-L345447) [麻刺节点标签](../../../raw/current/scripts/prefabs/fence_electric.lua#L135-L139) [排除表](../../../raw/current/scripts/components/moonbeastspawner.lua#L63-L64) [离屏处理](../../../raw/current/scripts/components/moonbeastspawner.lua#L116-L137)

## 常见陷阱与限制

- 变身是不可逆替换：旧实体（如普通猎犬）被移除且 `persists = false`，掉落、驯化状态等全部丢失（([moonbeastspawner.lua:35-40](../../../raw/current/scripts/components/moonbeastspawner.lua#L35-L40)）；想保留原实体数据需在 `moontransformed` 事件接收侧自记录。
- 生成候选要求目标有 `sg` 与 `brain` 之外的直接前提：`MorphMoonBeast` 只查 health 未死；对无 SG 实体会直接报错，`DoSpawn` 循环里也直接读 `v.sg:HasStateTag`（[L82](../../../raw/current/scripts/components/moonbeastspawner.lua#L82-L83)），候选 tag 范围内混入无 SG 实体会崩。
- 生成位置用 `FindWalkableOffset` 但不查瓦片禁忌，屏幕外生成还带碰撞重试（[L139-163](../../../raw/current/scripts/components/moonbeastspawner.lua#L139-L163)）；在自定义封闭空间使用时可能把怪生成进墙内。
- 生成实体带 [[reference/components/entitytracker]] 的 `moonbase` 追踪与 [[reference/components/spawnfader]] 淡入（[L165-169](../../../raw/current/scripts/components/moonbeastspawner.lua#L165-L169)），复用生成池时依赖这两个组件存在。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。启动时对可疑的月岩调用 Reanimate，周期变身跳过它。月亮石休眠且抽到工作者时，半径 10 内的破坏目标排除麻刺节点，月亮石仍可能受损。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读 components/moonbeastspawner.lua 全文，核验 moonbase.lua 全部调用点与挂载。
- 游戏运行：未运行。
- 结构检查：未执行。

相关链接：[[reference/components/entitytracker]]、[[reference/components/spawnfader]]、[[reference/components/timer]]
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
