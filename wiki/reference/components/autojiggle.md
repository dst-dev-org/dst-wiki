---
title: "autojiggle"
created: "2026-10-26"
updated: "2026-12-20"
type: "component"
summary: "跟随宿主的自动抖动表现组件：盯 owner 的移动/受击/冰冻/电击动画与预测暂停，按状态变化与滑冰、飞行扫帚动画帧触发循环摆动或单次回弹回调，驱动装备跟随 FX 的物理感。"
aliases: ["autojiggle", "自动抖动", "跟随摆动", "跑动摆动回调"]
tags: ["component", "callback", "server-client"]
dst_build: "steam-buildid:27519578"
sources: ["components/autojiggle.lua", "prefabs/woby_rack.lua", "prefabs/armor_voidcloth.lua", "prefabs/hats.lua"]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# autojiggle

## 快速判断

- 职责与适用：挂在跟随实体（装备展示 FX、Woby 背架）上，逐帧读 owner 的 locomotion 状态与动画，触发 `onjiggleloopfn`（进入奔跑）或 `onjiggleoneshotfn`（停止、受击或特殊移动帧）。组件只发回调，动画切换由宿主回调自己播。[autojiggle.lua:103-201](../../../raw/current/scripts/components/autojiggle.lua#L103-L201)
- 优先使用：宿主上 `AddComponent("autojiggle")` → `SetOnJiggleLoopFn`／`SetOnJiggleOneShotFn` → 需要区分走/跑时 `OverrideRunAnims` → 最后 `SetOwner(owner)` 启动；owner 离开用 `SetOwner(nil)` 停表。[autojiggle.lua:26-43](../../../raw/current/scripts/components/autojiggle.lua#L26-L43)、[armor_voidcloth.lua:204-206](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L204-L206)
- 重要副作用：重复 `SetOwner` 同一对象无操作。仅在有 owner 且由停更转为更新时补跑 `OnUpdate(0)`，此时若判为奔跑便触发 loop。[autojiggle.lua:26-43](../../../raw/current/scripts/components/autojiggle.lua#L26-L43)、[:81-92](../../../raw/current/scripts/components/autojiggle.lua#L81-L92)
- 修改边界：纯表现组件，无网络同步；可同时跑在服务端与客户端（原版即客户端挂载，预测暂停在两端用不同读法）。owner 必须带 AnimState。[armor_voidcloth.lua:211-216](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L211-L216)、[:94-101](../../../raw/current/scripts/components/autojiggle.lua#L94-L101)

## 关键接口

| 接口／字段 | 签名或默认 | 条件、作用与证据 |
|---|---|---|
| `SetOwner(owner)` | owner 实体或 nil | 换主先解绑旧 owner，再监听新 owner 的 `starticeskating`／`stopiceskating`。不会主动重采滑冰状态。宿主未睡且不在 `sleepstatepending` 时请求唤醒，换成 nil 时停更。移除组件也解绑。[autojiggle.lua:12-43](../../../raw/current/scripts/components/autojiggle.lua#L12-L43) |
| `SetOnJiggleLoopFn(fn)` | `fn(inst)` | 进入 running 边沿触发；宿主回调内自行播循环动画。[autojiggle.lua:45-47](../../../raw/current/scripts/components/autojiggle.lua#L45-L47)、[:175-180](../../../raw/current/scripts/components/autojiggle.lua#L175-L180) |
| `SetOnJiggleOneShotFn(fn)` | `fn(inst)` | 特殊移动按动画阶段和帧触发，普通停止及 nopredict 升沿见下文。[autojiggle.lua:49-51](../../../raw/current/scripts/components/autojiggle.lua#L49-L51)、[:181-194](../../../raw/current/scripts/components/autojiggle.lua#L181-L194) |
| `OverrideRunAnims(anims)` 等 | 默认见下表 | 四组覆写整表替换，不是追加；列表用于 `OwnerMatchesAnimSet` 命中判定。[autojiggle.lua:53-67](../../../raw/current/scripts/components/autojiggle.lua#L53-L67) |
| `OwnerMatchesAnimSet(anims)` | boolean | owner 当前动画是否命中列表任一项（`AnimState:IsCurrentAnimation`）。[autojiggle.lua:94-101](../../../raw/current/scripts/components/autojiggle.lua#L94-L101) |
| `OnEntitySleep`／`OnEntityWake` | 引擎生命周期钩子 | 停更时清除移动、奔跑、预测暂停、扫帚和滑冰五个前帧标志；重新启动时置为 false 并调 `OnUpdate(0)`。[autojiggle.lua:69-92](../../../raw/current/scripts/components/autojiggle.lua#L69-L92) |

默认动画集（构造内初始化，覆写用）：`runanims = {"run_pre","run_loop"}`、`frozenanims = {"frozen","frozen_loop_pst"}`、`hitanims = {"hit","shock_loop"}`、`electrocuteanims = {"shock","shock_loop"}`。[autojiggle.lua:8-11](../../../raw/current/scripts/components/autojiggle.lua#L8-L11)

### OnUpdate 判定流程

1. **moving**：owner 有 sg 用 `sg:HasStateTag("moving")`，否则退 `owner:HasTag("moving")`。[autojiggle.lua:106-110](../../../raw/current/scripts/components/autojiggle.lua#L106-L110)
2. **running**：移动时看 owner。玩家命中滑冰或飞行扫帚分支时不算奔跑，其余算奔跑。非玩家中，带 `character` 或 `companion` 的需命中 `runanims`，其他移动者直接算奔跑。非 moving 且命中 electrocuteanims → running=true、nopredict=true（电击期用奔跑摆动）。[autojiggle.lua:111-162](../../../raw/current/scripts/components/autojiggle.lua#L111-L162)。跟随宿主见 [woby_rack.lua:193-194](../../../raw/current/scripts/prefabs/woby_rack.lua#L193-L194)、[armor_voidcloth.lua:256](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L256)、[hats.lua:7982-7987](../../../raw/current/scripts/prefabs/hats.lua#L7982-L7987)
3. **nopredict**（受击/暂停征兆）：非 moving、非冰冻时——主模拟有 SG 时读 `owner.sg:HasAnyStateTag("nopredict","pausepredict")`；其余情况读 owner 标签或 `owner.player_classified.pausepredictionframes:value() > 0`，再或命中 hitanims。命中 frozenanims 时整段跳过（冰冻不触发受击单次）。[autojiggle.lua:165-172](../../../raw/current/scripts/components/autojiggle.lua#L165-L172)
4. **触发**：running 升沿调 loop。滑冰或扫帚分支只按下述条件调 one-shot。两者均未命中且不在奔跑时，从奔跑、滑冰、扫帚退出，或移动停止、nopredict 升沿，均可触发一次 one-shot。最后记录五个前帧标志。[autojiggle.lua:175-200](../../../raw/current/scripts/components/autojiggle.lua#L175-L200)

玩家移动且 `self.iceskating` 为真时，设动画总帧数为 N。`dt > 0` 时，`skate_ice_pre` 的 N−2 帧、`skate_ice_loop` 的第 20／42 帧、`skate_ice_stop_to_loop` 的 N−4 帧及 `skate_ice_stop_r/l/m` 的第 1 帧触发回弹。除预备动画外，首次识别滑冰（上一帧未识别）也可触发，不受 `dt > 0` 限制。滑冰标志为假才检查 `run_witchbroom_pre/loop`，只有 loop 在 `dt > 0` 且帧号为 2 时触发。[滑冰与扫帚](../../../raw/current/scripts/components/autojiggle.lua#L111-L153)

## 典型接入

### 原版宿主配置举例

- **woby_rack（Woby 背架，网络化 decor 实体）**：owner 随 highlightchild 换主回调（`SetOnChangeOwnerFn`）；owner 置空时整体 `RemoveComponent("autojiggle")` 连同 updatelooper 拆除，恢复时重建并配齐三件套——loop 随机播 `loop_swing_run1-3`、one-shot 播 `pst_swing_settle1-3` 后推 `idle_sway1-3`、`OverrideRunAnims({"run_woby_loop","sprint_woby_loop","run_woby_pre"})`。[woby_rack.lua:62-76](../../../raw/current/scripts/prefabs/woby_rack.lua#L62-L76)、[:94-131](../../../raw/current/scripts/prefabs/woby_rack.lua#L94-L131)、[:230](../../../raw/current/scripts/prefabs/woby_rack.lua#L230)
- **armor_voidcloth（虚空布护甲 9 帧跟随特效）**：owner 先查 `HasTag("locomotor")` 再挂组件；只配 one-shot（settle+i 后推 idle+i），不配 loop——奔跑循环摆动不需要。组件在客户端 `OnEntityReplicated` 与服务端非专用（`fx_AttachToOwner`→非 Dedicated 分支）各挂一份，本地各自跑表现。[armor_voidcloth.lua:203-209](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L203-L209)、[:211-216](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L211-L216)、[:229-232](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L229-L232)
- **bat_bosscorpsehat（蝙蝠王冠帽跟随特效，hats.lua）**：同样 `locomotor` 门槛，loop＋one-shot 双回调（`swing_loop..i` 循环、`settle..i`＋`idle..i` 回弹）。[hats.lua:7982-7989](../../../raw/current/scripts/prefabs/hats.lua#L7982-L7989)、[:7991-8003](../../../raw/current/scripts/prefabs/hats.lua#L7991-L8003)
- **iceskaterhat**：跟随 FX 生成时检查 owner 的 `locomotor` 标签，设置两种回调后再 `SetOwner`。[hats.lua:8058-8066](../../../raw/current/scripts/prefabs/hats.lua#L8058-L8066)

### 给自定义跟随 FX 接奔跑摆动

- 前提与选择：模组 prefab 或 `AddPrefabPostInit`；FX 挂在 owner（玩家/生物）下，owner 带 `locomotor` 才有意义。
- 生效与撤销：挂组件即随宿主睡眠自动启停；卸 owner 用 `SetOwner(nil)`，拆组件等同 woby_rack 的清理路径。

```lua
AddPrefabPostInit("myhat_fx", function(inst)
    if not GLOBAL.TheNet:IsDedicated() then
        local owner = inst.entity:GetParent()
        if owner ~= nil and owner:HasTag("locomotor") then
            inst:AddComponent("autojiggle")
            inst.components.autojiggle:SetOnJiggleLoopFn(function(fx)
                fx.AnimState:PlayAnimation("swing_loop", true)
            end)
            inst.components.autojiggle:SetOnJiggleOneShotFn(function(fx)
                fx.AnimState:PlayAnimation("settle")
                fx.AnimState:PushAnimation("idle", false)
            end)
            inst.components.autojiggle:SetOwner(owner)
        end
    end
end)
```

- 调整与验证：动画名换成实际 build 的名称；`TheNet:IsDedicated()` 门槛沿用原版（专用服务器不跑表现）。[armor_voidcloth.lua:229-232](../../../raw/current/scripts/prefabs/armor_voidcloth.lua#L229-L232)

## 常见陷阱与限制

- **owner 必须带 AnimState**：`OwnerMatchesAnimSet` 直接 `self.owner.AnimState:IsCurrentAnimation`；owner 无 AnimState 时更新帧报错。`SetOwner(nil)` 会先停更，不会踩到。[autojiggle.lua:94-101](../../../raw/current/scripts/components/autojiggle.lua#L94-L101)
- **单次回弹可在移动中重复触发**：滑冰和扫帚循环每次命中指定帧都可能回弹。普通奔跑只在进入时通知 loop，持续摆动由回调播放循环动画。宿主休眠期间错过的停止边沿不补发 one-shot。[autojiggle.lua:69-79](../../../raw/current/scripts/components/autojiggle.lua#L69-L79)、[:175-194](../../../raw/current/scripts/components/autojiggle.lua#L175-L194)
- **Override* 是整表替换**：自定义列表需含全部要识别的动画（pre/loop/pst），漏掉会导致该状态判不出；`runanims` 仅用于带 `character` 或 `companion` 的非玩家 owner。[autojiggle.lua:53-67](../../../raw/current/scripts/components/autojiggle.lua#L53-L67)、[:112-157](../../../raw/current/scripts/components/autojiggle.lua#L112-L157)
- **`ismastersim` 在构造时快照**：组件在客户端构造则走客户端 nopredict 读法（tags／player_classified），迁移实体实例不重判。[autojiggle.lua:3](../../../raw/current/scripts/components/autojiggle.lua#L3)、[:165-171](../../../raw/current/scripts/components/autojiggle.lua#L165-L171)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。换主时解绑并重挂滑冰监听。移动分类看 owner，滑冰和飞行扫帚可在指定动画帧触发单次回弹。仅静态核对，未实机测试。
- 源码审阅：2026-10-26，Steam buildid 26148036；覆盖 autojiggle.lua 全部 125 行（含 OnUpdate 全分支与端别读法）、三个宿主的挂载/回调/清理路径与 owner 门槛（locomotor／highlightchild 换主）。未覆盖：实际动画观感、客户端预测暂停时序的运行验证。
- 游戏运行：未运行。
- 结构检查：2026-10-26 执行 validate_page.py（standard 档）与 validate_source_links.py（--strict）通过；页内 Lua 示例经 parser_probe.exe --syntax-only 语法检查通过。

- 版本沿用：2026-10-28 原始哈希等价批量沿用-70（26148036→26230496，本页 sources 所列文件原始字节全部未变），页内未决项零标记、符号反查无命中、严格链接通过；批次依据见 [[updates/build-26230496/index#wiki-沿用记录]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
