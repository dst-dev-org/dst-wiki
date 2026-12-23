---
title: hauntable
created: 2026-10-21
updated: "2026-12-20"
type: component
summary: 选择幽灵作祟 helper、保留宿主反应，并判断动作资格、冷却与恐慌清理边界
aliases: [幽灵作祟, 作祟冷却, MakeHauntable, AddHauntableCustomReaction, 恐慌反应]
tags: [component, callback, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/hauntable.lua, standardcomponents.lua, actions.lua, componentactions.lua, prefabs/flint.lua, brains/pigbrain.lua, stategraphs/SGwilsonghost.lua, tuning.lua, modutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# hauntable

## 快速判断

- 职责与适用：目标实体接受幽灵作祟，管理 `haunted` 标签、冷却和着色；具体效果由 `onhaunt(inst, haunter)` 决定。追加反应优先用下文组合 helper，保留宿主原回调。[组件构造](../../../raw/current/scripts/components/hauntable.lua#L9-L49)。
- 优先使用：只调间隔改现有 `cooldown`；新目标按“按效果选工厂”选择。**工厂名不保证对应效果仍启用**。
- 重要副作用：回调失败也可能进入 `haunted` 状态及冷却，但失败分支不再推送 `haunted` 事件（26148036 核验：C-17，事件仅在 onhaunt 成功后触发）；动作成功与效果成功不同，见下文执行链。
- 修改边界：燧石在主模拟端添加 helper；客户端动作收集只展示候选，不能替代服务端检查。模组修改也放主模拟端。[宿主](../../../raw/current/scripts/prefabs/flint.lua#L36-L57)、[动作收集](../../../raw/current/scripts/componentactions.lua#L419-L422)。

## 关键接口

### 动作资格与实际执行

`HAUNT` 声明 `ghost_valid=true`、`ghost_exclusive=true`；幽灵 SG 把它映射到 `haunt_pre`，在第 15 帧执行缓冲动作。服务端动作再次要求目标有效、非 limbo、有组件、未被持有，且没有 `haunted` 或 `catchable` 标签。`DoHaunt` 本身不重复这些资格检查；脚本直接调用会绕过动作门禁，不能据此判断玩家当前能否作祟。[动作声明](../../../raw/current/scripts/actions.lua#L462)、[SG 映射](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L20)、[执行时机](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L207-L221)、[服务端门禁](../../../raw/current/scripts/actions.lua#L3154-L3164)。

动作先向施作者推 `haunt`，数据 `{ target = target }`；`DoHaunt` 在 `onhaunt` 返回成功时才向目标推无数据的 `haunted`（26148036 核验：C-17，旧版无论成败都在函数末尾推送），不返回成功值；动作随后直接返回真。存在 `itemmimic` 时提前调用 `TurnEvil(doer)` 并返回，跳过普通回调与 `haunted` 事件，变身细节不在本页覆盖。[DoHaunt](../../../raw/current/scripts/components/hauntable.lua#L82-L115)。

| 接口／字段 | 接入约定与副作用 |
|---|---|
| `SetOnHauntFn(fn)` | 替换单一回调；返回真值走成功分支，`false/nil` 走失败分支。需要保留原效果时使用下述组合 helper。[setter](../../../raw/current/scripts/components/hauntable.lua#L35-L39) |
| `cooldown` | 秒；裸组件为 `nil`，成功默认 5 秒、失败默认 3 秒；工厂常预设为 3 秒，使两分支都用同一间隔。[计时赋值](../../../raw/current/scripts/components/hauntable.lua#L88-L111)、[常量](../../../raw/current/scripts/tuning.lua#L3053-L3057) |
| `SetHauntValue(val)` | 非假值才赋值，并置 `no_wipe_value=true`。普通成功且施作者非空时，未置该标志的值会清空。特殊值 `HAUNT_INSTANT_REZ` 会向 `playerghost` 推 `respawnfromghost`，不能把任意数值当作通用奖励。[赋值](../../../raw/current/scripts/components/hauntable.lua#L46-L50)、[消费](../../../raw/current/scripts/components/hauntable.lua#L88-L98) |
| `Panic(panictime)` | 默认 3 秒；以 `max` 延长现有恐慌和冷却，置 `haunted/panic` 并启动更新；它本身不调用 `onhaunt` 或 shader。需要 Brain 消费 `panic` 才会逃跑。[组件](../../../raw/current/scripts/components/hauntable.lua#L52-L59)、[猪人消费者](../../../raw/current/scripts/brains/pigbrain.lua#L390-L396) |
| `StopHaunt()` / `SetOnUnHauntFn(fn)` | 清冷却、`haunted` 与 shader，再调用停止更新判定；回调参数为宿主。不会立即清 `panic/panictimer`。`OnUpdate` 在冷却到期后调用它，恐慌另行倒计时。[停止与更新](../../../raw/current/scripts/components/hauntable.lua#L144-L178) |

### 按效果选工厂

在 `27519578`，下表多数工厂只读目标 `inst`。继续传旧的概率、速度、时长或冷却参数会被静默忽略。工厂本身不返回组件，多数会覆盖 `onhaunt`。要改固定冷却，可在注册后设置字段，但有些回调会在作祟时重写它。[默认值与单位](../../../raw/current/scripts/tuning.lua#L3053-L3079)

| 需求 | 推荐入口与本版本实际行为 |
|---|---|
| 仅接受作祟 | `MakeHauntable(inst)` 补组件、设 3 秒冷却并调用 `SetHauntValue(HAUNT_TINY)`，保留原回调。裸组件的默认回调返回真。[基础](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090)、[默认回调](../../../raw/current/scripts/components/hauntable.lua#L1-L3) |
| 发射地面物品 | `MakeHauntableLaunch(inst)`、`MakeHauntableLaunchAndSmash(inst)`、`MakeHauntableLaunchAndIgnite(inst)` 设 3 秒冷却。回调直接用小速度发射，写 `HAUNT_TINY`，物品已落地时调 `SetLanded(false, true)`，返回真。没有砸碎或点火。[共享回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[发射和燧石入口](../../../raw/current/scripts/standardcomponents.lua#L1092-L1102)、[组合入口](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131) |
| 发射并保留已有冷却配置 | `MakeHauntableLaunchAndPerish(inst)` 和 `MakeHauntableLaunchAndDropFirstItem(inst)` 只安装同一发射回调，不腐败、不掉物。新组件未配置冷却时，成功取默认 5 秒。[Perish 组合](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235)、[掉物组合](../../../raw/current/scripts/standardcomponents.lua#L1337-L1340)、[成功计时](../../../raw/current/scripts/components/hauntable.lua#L99-L104) |
| 冻结现有生物 | `MakeHauntableFreeze(inst)` 的回调先将冷却设为 5 秒。有 `freezable`、未冻结且通过半概率判定才按抗性与已有寒冷值补冷、设 10 秒冷却并返回真。其余返回假。[挂接](../../../raw/current/scripts/standardcomponents.lua#L1116-L1119)、[冻结判定](../../../raw/current/scripts/standardcomponents.lua#L1074-L1084) |
| 恐慌 | `MakeHauntablePanic(inst)` 和 `MakeHauntablePanicAndIgnite(inst)` 设 `panicable` 和 5 秒冷却。回调唤醒已有 `sleeper`，直接置恐慌、重设计时为 3 秒并返回真。两者都不点火，实际移动由 Brain 决定。[Panic 家族](../../../raw/current/scripts/standardcomponents.lua#L1237-L1260)、[猪人](../../../raw/current/scripts/brains/pigbrain.lua#L394-L396) |
| 换 Prefab | `MakeHauntableChangePrefab(inst, newprefab)` 固定半概率、关闭成功冷却。名称字符串共用缓存回调，表走独立闭包。调用前自行检查名称或非空名称数组，入口已移除 `nil` 与空表保护，也不再转发 `nofx`。只有 [LaunchOrChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1203-L1224) 这个组合入口仍保留原检查及这些可选参数。[换物注册](../../../raw/current/scripts/standardcomponents.lua#L1169-L1201) |
| 采集、点燃、腐败、掉物 | 仅传 `inst` 的 `MakeHauntableWork`、`WorkAndIgnite`、`Ignite`、`Perish`、`DropFirstItem` 均注册[总返回假的回调](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)，不执行对应操作。[Work](../../../raw/current/scripts/standardcomponents.lua#L1104-L1114)、[Ignite](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[Perish](../../../raw/current/scripts/standardcomponents.lua#L1226-L1230)、[DropFirstItem](../../../raw/current/scripts/standardcomponents.lua#L1332-L1335) |

组合入口 `AddHauntableCustomReaction(inst, fn, secondrxn, ignoreinitialresult, ignoresecondaryresult)` 会保存旧回调。`secondrxn=true` 先原版后自定义；默认只有前段成功才继续，`ignoreinitialresult=true` 可取消此门槛；`ignoresecondaryresult=true` 保留前段结果。若目标是“总追加副作用并保留原判定”，可选这三个标志都为真。它保留的是**回调结果**，不回滚自定义函数对字段的修改。[完整实现](../../../raw/current/scripts/standardcomponents.lua#L1342-L1366)。

## 典型接入

### 延长燧石作祟间隔，保留原发射反应

在已有服务端模组的 `modmain.lua` 加入以下完整代码；无额外资源，不替换 Prefab 或回调。默认模组入口见 [[cookbook/mod-starter#全局名称与加载环境]]。只调整燧石，`6` 的单位为秒；原版已安装 `MakeHauntableLaunchAndSmash`，因此直接改字段足够。[宿主](../../../raw/current/scripts/prefabs/flint.lua#L36-L57)、[注册入口](../../../raw/current/scripts/modutil.lua#L593-L599)。

```lua
AddPrefabPostInit("flint", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local hauntable = inst.components.hauntable
    if hauntable ~= nil then
        hauntable.cooldown = 6
    end
end)
```

生效于加载／生成并经过 post-init 的燧石；已经开始的冷却使用已写入 `cooldowntimer` 的值，下次作祟才读取新配置。退出并禁用模组后重载回原构造值，无须删组件或手工清标签；不提供热卸载。地面燧石、被持有燧石、冷却中再次作祟应分别验证，后两者由动作门禁拒绝。[读取与门禁](../../../raw/current/scripts/components/hauntable.lua#L99-L111)、[HAUNT.fn](../../../raw/current/scripts/actions.lua#L3154-L3164)。本例仅完成源码与语法核验，未在游戏中执行。

## 常见陷阱与限制

- **区分状态、回调结果和实际效果。** 回调返回假时，有效目标仍设 `haunted=true`、计时并着色。仅回调真值会触发目标的无载荷 `haunted` 事件。自 `27519578` 起，`LaunchAndIgnite` 抛射后的回调由假变真。未另行包装时会发该事件，使用 `secondrxn=true` 的追加反应也能通过默认门槛。不要用这个事件判断已经点燃。[旧回调](../../../raw/archive/build-27075228/scripts/standardcomponents.lua#L1191-L1217)、[新入口](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[回调结果与计时](../../../raw/current/scripts/components/hauntable.lua#L88-L112)、[后段条件](../../../raw/current/scripts/standardcomponents.lua#L1342-L1355)。
- **检查换物是否落地。** 抽中后若 `SpawnPrefab` 返回 `nil` 且流程正常返回，作祟回调仍返回真。新实体存在时才复制双方都有的堆叠、湿度和耐久等状态，转交满足条件的归属，在新实体上发 `spawnedfromhaunt`（`haunter, oldPrefab`），在旧实体上发 `despawnedfromhaunt`（`haunter, newPrefab`），随后禁存、隐藏旧实体并排零延迟移除任务。关闭 `cooldown_on_successful_haunt` 后不会启动正常成功计时，留存的旧实体要有其他解除路径。[替换与事件](../../../raw/current/scripts/standardcomponents.lua#L1133-L1167)、[返回值](../../../raw/current/scripts/standardcomponents.lua#L1174-L1201)、[成功分支](../../../raw/current/scripts/components/hauntable.lua#L88-L104)。
- **清理不等于撤销自定义效果**：移除组件只关 FX、shader、移除标签，不调用 `onunhaunt`；`StopHaunt` 也未清恐慌计时。需要撤销自定义修改时自行设计幂等恢复，避免假定每个回调只执行一次。[更新与移除](../../../raw/current/scripts/components/hauntable.lua#L144-L185)。
- **关 `usefx` 不能保证关 shader**：`DoHaunt` 独立调用 `StartShaderFx`，需要可用 AnimState；无普通 AnimState 的宿主要核验 `SetAnimStateGetterFn` 的返回对象。[FX](../../../raw/current/scripts/components/hauntable.lua#L61-L64)、[shader getter](../../../raw/current/scripts/components/hauntable.lua#L117-L138)。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。校正作祟工厂尾参、共享回调与冷却。抛射成功可放行后置反应，换物事件还取决于新实体存在。仅静态核对，未实机测试。
- 版本增量复核：2026-10-25，Steam buildid 26148036；漂移文件 components/hauntable.lua、actions.lua、componentactions.lua、tuning.lua 对照 R-01/R-04/C-17 逐条核验：DoHaunt 的 `haunted` 事件移入 onhaunt 成功分支（hauntable.lua:90，旧 :114 函数末尾推送），失败分支仍置状态／冷却／着色但不再发事件，正文"26148036 核验"标注 3 处；HAUNT 声明与 fn 门禁逐行未变，tuning 仅整体位移；锚点重定位 8 处、结论修订 3 处；未覆盖：运行验证。

- 2026-10-21，`steam-buildid:25643519`：已审阅组件全文、表中 helper 实效分支、组合回调、动作收集／执行与幽灵 SG、燧石构造和猪人恐慌消费者。结论范围以正文锚点为准，不覆盖全部宿主与复活完整流程。
- 示例仅调整原宿主冷却；完整 `modmain.lua` 片段已通过 Lua 5.1 语法检查；本页元数据、大小、链接及源码行锚点通过指定页检查。
- 未运行游戏；联机显示、冷却实际时序、换物存档及特殊组件交互未做运行验证。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。
