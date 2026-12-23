---
title: "cyclable"
created: "2026-10-23"
updated: "2026-12-20"
type: component
summary: "循环切换离散档位并回调宿主，区分右键动作资格、直接切档和读档重放。"
aliases: ["循环切换模式", "右键切换档位", "贝壳音阶", "cyclable"]
tags: [component, callback, lifecycle, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["components/cyclable.lua", "componentactions.lua", "actions.lua", "prefabs/singingshell.lua", "prefabs/carnivalgame_golf_tee.lua", "consolecommands.lua", "modutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# cyclable

## 快速判断

- 职责与适用：给实体保存一个 `1..num_steps` 档位，正向／反向循环后通知宿主；声音、动画、模式效果由回调实现。默认三档、第一档。[初始化](../../../raw/current/scripts/components/cyclable.lua#L17-L29) [切档](../../../raw/current/scripts/components/cyclable.lua#L48-L62)
- **选择调用。** `SetStep(step, doer?)` 指定档位，`Cycle(doer?, negative?)` 循环一档。两者都会调用已安装的 `oncyclefn`。在 `27519578`，第三参 `ignore_callback` 已移除，旧代码继续传 `true` 也不会静默。[当前接口](../../../raw/current/scripts/components/cyclable.lua#L32-L64)、[旧实现](../../../raw/archive/build-27075228/scripts/components/cyclable.lua#L40-L46)
- **回调时机。** 设为同一档也会回调。`OnLoad` 有数据时通过 `SetStep` 恢复且不传 `doer`。是否播放效果取决于宿主回调。自定义逻辑要区分恢复状态和发放一次性奖励。[指定](../../../raw/current/scripts/components/cyclable.lua#L40-L46)、[加载](../../../raw/current/scripts/components/cyclable.lua#L72-L77)
- 修改边界：已核验宿主在服务端添加；`cancycle` 维护候选标签并被 CYCLE 动作复查，直接调用方法不会检查它。设置 false 只限制该动作路径。[宿主](../../../raw/current/scripts/prefabs/singingshell.lua#L149-L152) [安装](../../../raw/current/scripts/prefabs/singingshell.lua#L187-L190) [候选](../../../raw/current/scripts/componentactions.lua#L358-L360) [执行](../../../raw/current/scripts/actions.lua#L5189-L5196)

## 关键接口

| 接口／字段 | 约定、副作用与证据 |
|---|---|
| `SetNumSteps(num)`／`num_steps` | 赋值触发夹取现有 step，但不调 oncyclefn；不检查正整数或自动取整。宿主应提供合法正整数，改变档数后按需要再 SetStep 刷新效果。[属性](../../../raw/current/scripts/components/cyclable.lua#L13-L14) [方法](../../../raw/current/scripts/components/cyclable.lua#L32-L33) |
| `SetOnCycleFn(fn)` | 单回调 `fn(inst, step, doer)`，不是订阅列表；构造函数形参 activcb 没有被采用。设置函数也不立即应用当前档位。[构造](../../../raw/current/scripts/components/cyclable.lua#L17-L24) [设置](../../../raw/current/scripts/components/cyclable.lua#L36-L37) |
| `SetStep(step, doer?)` | 按 `1..num_steps` 夹取，先写值再执行已安装的回调。回调返回值不会撤销设步。需要静默初始化时，先指定档位再装回调，或在宿主回调里判断阶段。[实现](../../../raw/current/scripts/components/cyclable.lua#L40-L46) |
| `Cycle(doer?, negative?)` | negative 为真减一，越过 1 绕到末档；否则加一，越界绕回 1。更新值后回调；没有计时、冷却或交互资格检查。[实现](../../../raw/current/scripts/components/cyclable.lua#L48-L62) |
| `cancycle` | 默认 true；属性增删同名标签。右键候选只查标签，动作执行查组件字段；两者不能代替自定义入口的权限校验。[属性](../../../raw/current/scripts/components/cyclable.lua#L1-L8) [候选](../../../raw/current/scripts/componentactions.lua#L358-L360) [动作](../../../raw/current/scripts/actions.lua#L5189-L5196) |
| `OnSave()`／`OnLoad(data)` | 仅保存 step；data 非 nil 时恢复并 SetStep，重新按当前档数夹取、执行回调。档数、cancycle、函数须由工厂／Hook 重建。[存读](../../../raw/current/scripts/components/cyclable.lua#L66-L75) |

## 典型接入

### 禁止贝壳右键调音，保留原有发声机制

目标模组 `modmain.lua`；使用原版 `singingshell_octave3/4/5`，不需要额外资源，通过 `GLOBAL.TheWorld` 限定主模拟。以下完整接入只关闭 CYCLE 动作资格，每次创建／加载实例都重新应用，不改变保存的音阶。[注册工厂](../../../raw/current/scripts/prefabs/singingshell.lua#L211) [原安装](../../../raw/current/scripts/prefabs/singingshell.lua#L187-L190) [后置注册](../../../raw/current/scripts/modutil.lua#L593-L599)

```lua
for _, prefab in ipairs({"singingshell_octave3", "singingshell_octave4", "singingshell_octave5"}) do
    AddPrefabPostInit(prefab, function(inst)
        if not GLOBAL.TheWorld.ismastersim then return end
        if inst.components.cyclable ~= nil then
            inst.components.cyclable.cancycle = false
        end
    end)
end
```

关闭右键资格以后，贝壳钟的作祟回调仍可直接调用 `Cycle(haunter, negative)`，走近触发仍可播放当前音。播放条件满足时才鸣响并尝试照料范围内植物。要彻底固定音阶，还须处理所有直接设步和切档入口。[作祟](../../../raw/current/scripts/prefabs/singingshell.lua#L77-L81)、[播放](../../../raw/current/scripts/prefabs/singingshell.lua#L50-L68)、[走近入口](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L159)

停用模组并重新加载后，由原构造恢复 cancycle=true；不承诺移除运行中 Hook 后立即恢复现有实体。[默认](../../../raw/current/scripts/components/cyclable.lua#L17-L24)

### 按宿主选择回调与初始化顺序

- **贝壳钟由宿主决定静默。** 先装回调、设 12 档，再单参随机设步。初始化与读档均会进入回调。若正在 `POPULATING`、已休眠、待睡或 `GetTimeAlive() == 0`，则直接跳过播音、动画和植物照料。控制台仍有三参调用，第三参本身不再提供保护。[初始化](../../../raw/current/scripts/prefabs/singingshell.lua#L187-L190)、[播放](../../../raw/current/scripts/prefabs/singingshell.lua#L50-L68)、[加载](../../../raw/current/scripts/components/cyclable.lua#L72-L77)、[控制台调用](../../../raw/current/scripts/consolecommands.lua#L1845-L1850)
- **更新显示的数值档位**：嘉年华高尔夫球座设 10 档与第 1 档后才安装 OnCycle；回调更新标准杆符号，且用 POPULATING 避免部分动画／声音。宿主 SetPar 直接 SetStep，允许自定义时才开放 cancycle；不要只看动作标签推断档位不可变。[配置](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L437-L445) [显示／入口](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L330-L346) [开放](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L353-L356)

## 常见陷阱与限制

- **按入口选择门禁。** 移除旧贝壳脚本中未接线的 `OnActivate` 不改变接近触发。当前 `_activatefn` 指向 `PlaySound`。`cyclable.inactive` 不参与动作检查。右键动作查 `cancycle`，直接切档和走近播放各有自己的入口。[旧定义](../../../raw/archive/build-27075228/scripts/prefabs/singingshell.lua#L69-L72)、[当前接线](../../../raw/current/scripts/prefabs/singingshell.lua#L158-L159)、[直接切档](../../../raw/current/scripts/components/cyclable.lua#L48-L64)、[动作](../../../raw/current/scripts/actions.lua#L5189-L5199)
- **读档回调假定有玩家**：OnLoad 没传 doer；贝壳 OnCycle 直接转发它给播放／照料流程。自定义回调应明确 nil 的处理，并区分恢复外观与玩家操作奖励。[恢复](../../../raw/current/scripts/components/cyclable.lua#L72-L75) [宿主](../../../raw/current/scripts/prefabs/singingshell.lua#L50-L68)
- **修改 num_steps 会同步所有模式表现**：该属性只夹数值，不回调、不注册网络变量；应通过宿主真实的网络／动画／声音入口应用效果，不能仅靠客户端读取服务端字段。[属性](../../../raw/current/scripts/components/cyclable.lua#L13-L14) [组件初始化](../../../raw/current/scripts/components/cyclable.lua#L17-L29) [宿主效果](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L330-L337)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。移除 SetStep 静默第三参。贝壳钟由播放函数拦截初始化与加载，球座仍先设步后装回调。仅静态核对，未实机测试。
- 版本沿用：2026-10-25，`steam-buildid:26148036`；原结论复用、锚点迁移，见[本轮依据](../../updates/build-26148036/index.md#wiki-沿用记录)。
- 源码审阅：2026-10-23，Steam buildid 25643519；覆盖完整 cyclable、右键候选与动作执行、贝壳安装／发声／作祟及球座档位显示／开放条件。未全面审校贝壳触发器、植物照料机制或嘉年华存档系统。
- 结构检查：本页格式、大小、来源与本地链接、源码锚点已通过；完整 modmain 示例通过 Full Moon Lua 5.1 syntax-only，不代表 API 绑定或游戏效果已测。
- 游戏运行：未运行；客户端候选更新、作祟绕过、保存恢复回调及模组冲突待实测。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
