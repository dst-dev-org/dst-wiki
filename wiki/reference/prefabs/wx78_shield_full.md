---
title: "WX78 护盾动画（wx78_shield_full）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "WX-78 与附身体的电荷护盾表现有 full、half 两态及四条转场。破盾两项在本地排 11 帧脱挂，提前回池会取消任务。"
aliases: ["wx78_shield_full", "wx78_shield_half", "wx78_shield_full_to_half", "wx78_shield_half_to_full", "wx78_shield_full_to_empty", "wx78_shield_half_to_empty", "WX78护盾动画", "护盾特效", "破盾特效", "电荷护盾动画", "WX78 盾特效"]
tags: [prefab, fx, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "components/wx78_shield.lua", "wx78_moduledefs.lua", "languages/chinese_s.po", "constants.lua", "widgets/healthbadge.lua", "prefabs/wx78.lua", "prefabs/wx78_possessedbody.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# WX78 护盾动画（wx78_shield_full）

## 快速判断

- 职责与适用：WX-78 电荷护盾的六种动画表现（常驻两态＋四条转场），全部父挂宿主；阈值切换、周期重播与读档重放的触发都在 [[reference/components/wx78_shield|wx78_shield 组件]]，本页只记动画与挂接。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[循环](../../../raw/current/scripts/fx.lua#L3873-L3917)
- 优先使用：查"护盾亮起／破盾动画"选本页；护盾充能、伤害拦截与穿透阈值选 [[reference/components/wx78_shield|wx78_shield]]。
- 重要副作用：六项无音效。`RGB(243, 187, 6)` 返回归一化的黄色和 alpha 1，两个 `fn` 均用 `unpack` 传给 `SetMultColour`，并设 `FinalOffset 1`。血条对应常量的 RGB 相同，alpha 为 0.5。[染色](../../../raw/current/scripts/fx.lua#L3882-L3892)、[RGB](../../../raw/current/scripts/constants.lua#L1662)、[血条](../../../raw/current/scripts/widgets/healthbadge.lua#L214-L221)
- 修改边界：全部先父挂宿主，只有两种破盾转场排延时脱挂，任务可能随本地表现回池取消。动画时长与循环未核验。[脱挂及回收](../../../raw/current/scripts/fx.lua#L3888-L3917)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wx78_shield_full`／`wx78_shield_half` | 循环注册，代理 `nofaced = true`，非专服端延迟启动本地表现 | anim 为 `full` 或 `half`；fn=`Wx78ShieldFn`（黄色＋FinalOffset 1）。[循环](../../../raw/current/scripts/fx.lua#L3901-L3917) |
| `wx78_shield_full_to_half`／`wx78_shield_half_to_full` | 同上协议 | 转场动画，同为 `Wx78ShieldFn`，无脱挂。[循环](../../../raw/current/scripts/fx.lua#L3901-L3917) |
| `wx78_shield_full_to_empty`／`wx78_shield_half_to_empty` | fn=`Wx78ShieldBreakFn`，`onrecyclefn=Wx78ShieldBreakRecycleFn` | 染黄后将 `11 * FRAMES` 的脱挂任务保存在 `_detachtask`。`DetachFromParent` 执行时若仍有父级，先写当前世界位置再 `SetParent(nil)`。回池时取消任务并清引用。[破盾](../../../raw/current/scripts/fx.lua#L3888-L3899)、[脱挂](../../../raw/current/scripts/fx.lua#L38-L43)、[绑定](../../../raw/current/scripts/fx.lua#L3901-L3917) |

定向检索简中 .po 未发现这 6 个注册名的 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 循环注册 6 名；数据内音效行被注释，无音效 | 代理另排 1 秒回池，本地正常到 `animover` 回池 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L3901-L3917)、[监听](../../../raw/current/scripts/prefabs/fx.lua#L159)、[代理回收](../../../raw/current/scripts/prefabs/fx.lua#L201-L203) |
| 生成者：阈值切换 | `SetCurrent` 将数值限制在 0 到上限之间后，仅在新旧值不同时选动画。新值达到阈值时，从 0 起播 `full`，旧值大于 0 且不超过阈值则播 `half_to_full`。新值低于阈值且大于 0 时，从 0 起播 `half`，从阈值及以上降下播 `full_to_half`。降到 0 按旧值是否达到阈值分别播 `full_to_empty` 或 `half_to_empty` | 服务端，其他变化不触发转场。组件初值为阈值 15、上限 100 | [状态机](../../../raw/current/scripts/components/wx78_shield.lua#L92-L126)、[初值](../../../raw/current/scripts/components/wx78_shield.lua#L35-L43)、[[reference/components/wx78_shield|wx78_shield]] |
| 生成者：父挂 | `SpawnShieldEffect` 统一将代理 `SetParent(inst.entity)`。WX-78 与 `wx78_possessedbody` 都装配此组件，装配时改上限为 1、当前值为 0 | 服务端，上限后续可被电路改写 | [父挂](../../../raw/current/scripts/components/wx78_shield.lua#L28-L30)、[WX-78](../../../raw/current/scripts/prefabs/wx78.lua#L788-L791)、[附身体](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L629-L632) |
| 生成者：周期重播 | `OnUpdate` 中 `effect_cooldown`（初始 5 秒）归零且仍有盾时重播 `full`／`half`（按阈值选），冷却重置为 10＋随机 8 秒；**前提是充能源合计非零，驱动组件更新**——合计为零时 `StopUpdatingComponent`，重播与回充都停 | 服务端；常驻态不是生成一次就永久显示 | [周期](../../../raw/current/scripts/components/wx78_shield.lua#L205-L218)、[更新启停](../../../raw/current/scripts/components/wx78_shield.lua#L56-L70) |
| 读档重放 | 组件 `OnLoad` 以 `SetCurrent` 恢复，能否触发看限幅后的新旧值。两种宿主还会在实体读档时直接写 `currentshield`，这一步不经过选名逻辑 | 组件只保存非零 current，不能据最终值反推播放过的动画 | [组件](../../../raw/current/scripts/components/wx78_shield.lua#L221-L229)、[本体](../../../raw/current/scripts/prefabs/wx78.lua#L192-L211)、[附身体](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L464-L483) |
| 依赖与充能 | `BEE_MODULE_DATA` 的 `extra_prefabs` 声明六名。有 `wx78_circuitry_alphabuffs_2` 时，电路按数量、比例和最大生命计算上限，最低 1，并更新 `BEE_CIRCUIT` 充能源 | 声明本身不生成动画 | [豆增压电路](../../../raw/current/scripts/languages/chinese_s.po#L355384-L355387)、[声明](../../../raw/current/scripts/wx78_moduledefs.lua#L1198-L1206)、[上限和充能](../../../raw/current/scripts/wx78_moduledefs.lua#L1108-L1138) |
| 资源 | bank／build=`wx78_shield_fx`，动画名为注册名去掉 `wx78_shield_` 后的部分 | 动画时长与循环性未核验 | [循环](../../../raw/current/scripts/fx.lua#L3873-L3917) |

## 典型接入

### 复刻护盾表现切换

- 前提与选择：主模拟按新旧盾值和阈值选名、父挂代理。下例用于自定义通用表破盾条目，演示本地脱挂与任务清理，传入未设置 `fn` 或 `onrecyclefn` 的独立定义。
- 生效与撤销：启动时记录任务，回池时取消并清空引用。已有回调时应分别保留启动和清理逻辑。宿主提前移除时的实际显示未核验。
- 原版依据：[生成选名](../../../raw/current/scripts/components/wx78_shield.lua#L106-L126)、[脱挂](../../../raw/current/scripts/fx.lua#L38-L43)、[回收配对](../../../raw/current/scripts/fx.lua#L3888-L3917)。

```lua
local function ConfigureBreakFx(def)
    def.fn = function(fx)
        fx.AnimState:SetFinalOffset(1)
        fx.AnimState:SetMultColour(unpack(RGB(243, 187, 6)))
        fx._detachtask = fx:DoTaskInTime(11 * FRAMES, function(inst)
            if inst.entity:GetParent() then
                local x, y, z = inst.Transform:GetWorldPosition()
                inst.Transform:SetPosition(x, y, z)
                inst.entity:SetParent(nil)
            end
        end)
    end
    def.onrecyclefn = function(fx)
        if fx._detachtask then
            fx._detachtask:Cancel()
            fx._detachtask = nil
        end
    end
end
```

- 调整与验证：阈值还影响[伤害拦截](../../../raw/current/scripts/components/wx78_shield.lua#L188-L203)。测试可从 15 加到 16、再降到 15 或 0，分辨阈值等号的两侧。若改护盾颜色，分别核对 FX 和 HUD 的常量及各自透明度。

## 常见陷阱与限制

- **误区：存在 `wx78_shield_empty` 常驻注册**：枚举只有 full／half 与四条转场，"empty"只出现在 `*_to_empty` 名内；破盾后靠周期重播门禁（`currentshield > 0`）不再显示，没有空盾常驻条目。[枚举](../../../raw/current/scripts/fx.lua#L3873-L3881)
- **边界：常驻态靠周期重播维持，且有前提**：`full`／`half` 每次重播会重新请求一次代理和本地动画，重播需要组件更新在跑（充能源合计非零才 `StartUpdatingComponent`）且冷却到期时恰有盾。冷却在无盾期间降到非正后，`effect_cooldown > 0` 分支从此跳过——恢复护盾只会经 `SetCurrent` 触发数值切换表现，**周期重播不会自动恢复**（`SetCurrent` 与重新启动更新都不重置冷却）。[更新启停](../../../raw/current/scripts/components/wx78_shield.lua#L56-L70)、[状态机](../../../raw/current/scripts/components/wx78_shield.lua#L106-L126)、[冷却分支](../../../raw/current/scripts/components/wx78_shield.lua#L212-L218)
- **阈值比较用绝对盾值**。`oldpercent` 用于 `wxshielddelta`，选名直接比较 `old`。阈值 15 且上限足够时，15→16 触发 `half_to_full`，16→15 无转场，15→0 触发 `full_to_empty`。[状态机](../../../raw/current/scripts/components/wx78_shield.lua#L92-L126)
- **11 帧从本地启动计算**。脱挂任务走普通 `DoTaskInTime`。如在任务执行前回池，回收回调会阻止旧任务把下一次播放从新宿主上摘下。[脱挂与清理](../../../raw/current/scripts/fx.lua#L3888-L3899)、[回收回调](../../../raw/current/scripts/prefabs/fx.lua#L24-L32)
- **动画时长与循环未核验**。`SetBankAndPlayAnimation` 以变体短名启动播放，无法据脱挂延迟判断动画总长。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。六名循环配置（含 nofaced 与注释音效）、染色 fn 与血条同步注释、破盾延时脱挂、组件状态机六分支／周期重播／读档重放、模块依赖声明逐条核验；.po 名称键定向核验无结果。未覆盖：`wx78_shield_fx` 动画资源内容、`wx78_possessedbody` 宿主的组件接线条目、转场期间宿主移除的表现归属。
- 游戏运行：未运行；护盾亮灭节奏与破盾脱挂表现未实测。

返回 [[index/reference/prefabs/fx-status-index|增益、受击、护盾与状态反馈]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。六项共享黄色和无朝向设置。破盾任务改为登记并在回池时取消，示例补齐清理。电路可改写初始上限，阈值按绝对盾值比较。仅静态核对，未实机测试。
