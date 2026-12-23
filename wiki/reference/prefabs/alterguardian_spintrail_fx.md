---
title: "天体英雄与月脉冲特效（alterguardian_spintrail_fx 等）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "七个通用表注册覆盖天体英雄轨迹、尖刺、月装置破裂、陷阱消散与月脉冲波纹。月脉冲另有联网投放体与本地控制器。"
aliases: ["alterguardian_spike_breakfx", "alterguardian_spintrail_fx", "alterguardian_phase1fallfx", "alterguardian_phase3trappst", "moon_geyser_explode", "moonpulse_fx", "moonpulse2_fx", "moonpulse", "moonpulse_spawner", "天体英雄轨迹", "月脉冲特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "simutil.lua", "prefabs/alterguardian_phase2spike.lua", "prefabs/alterguardian_phase3trap.lua", "prefabs/moon_device.lua", "prefabs/moonpulse.lua", "stategraphs/SGalterguardian_phase1.lua", "stategraphs/SGalterguardian_phase2.lua", "prefabs/fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体英雄与月脉冲特效（alterguardian_spintrail_fx 等）

## 快速判断

- 七个通用表注册名覆盖天体英雄战斗与月装置演出：尖刺受阻、旋转轨迹、装置破裂和两种月脉冲波纹。联网的 `moonpulse_spawner` 与本地 `moonpulse` 负责投放与演出，实际战斗伤害和刷怪由各宿主负责。工厂代理与各端本地表现的共同协议见 [[reference/mechanisms/generic-fx-factory#关键流程]]。
- 中文为按条目及调用语境核验的效果描述，非官方译名；`languages/chinese_s.po` 定向检索七名无显示名键。实际动画外观与时长未作游戏验证。

## 注册与构造

下表均由通用工厂注册；未列的 `sound`、`fn` 字段未设置，bank/build 相同时合写。

| 注册名 | bank / build；anim | 差异与证据 |
|---|---|---|
| `alterguardian_spike_breakfx` | `alterguardian_spike`；`spike_pst` | 无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L2034-L2037) |
| `alterguardian_spintrail_fx` | `alterguardian_sinkhole`；`pre` | 无 sound。`eightfaced = true` 将八向交给代理，`animqueue = true`。`fn` 设置贴地背景层，追加 `idle` 并安排侵蚀。[条目](../../../raw/current/scripts/fx.lua#L2040-L2052)、[代理朝向](../../../raw/current/scripts/prefabs/fx.lua#L189-L199) |
| `alterguardian_phase1fallfx` | `alterguardian_spawn_death`；`fall_pre` | 无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L2090-L2093) |
| `moon_geyser_explode` | `moon_altar_geyser` / `moon_geyser`；`explode` | 无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L2096-L2099) |
| `moonpulse_fx` | `moon_altar_geyser` / `moon_geyser`；`moonpulse` | 无 sound、fn。`bloom = true` 由[工厂](../../../raw/current/scripts/prefabs/fx.lua#L153-L157)设置 `shaders/anim.ksh` 泛光。[条目](../../../raw/current/scripts/fx.lua#L2102-L2107) |
| `moonpulse2_fx` | 同上；`moonpulse2` | 无 sound、fn，`bloom = true`。[条目](../../../raw/current/scripts/fx.lua#L2109-L2114) |
| `alterguardian_phase3trappst` | `alterguardian_meteor`；`meteor_pst` | sound `turnoftides/common/together/moon_glass/mine`，无 fn。[条目](../../../raw/current/scripts/fx.lua#L2116-L2120) |

## 关联机制导航

| 生成者／触发 | 落点、端与关联 | 证据 |
|---|---|---|
| 二阶段尖刺轨迹 `emerge` → `try_spawn_spike` | 对候选点先 `DoAttack`；命中时在该点生成 `alterguardian_spike_breakfx`，否则生成尖刺实体。两侧额外候选点须可通行。主模拟任务触发，FX 不父挂。 | [分支](../../../raw/current/scripts/prefabs/alterguardian_phase2spike.lua#L76-L85)、[展开](../../../raw/current/scripts/prefabs/alterguardian_phase2spike.lua#L91-L120)、[任务安装](../../../raw/current/scripts/prefabs/alterguardian_phase2spike.lua#L232-L249) |
| 一阶段 SG `spawn_landfx` | 多个状态的时间轴调用，在 Boss 坐标落 `alterguardian_spintrail_fx` 与 `mining_moonglass_fx`；例如一处第 1 帧、另一处第 18 帧。 | [生成](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L233-L236)、[例一](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L399-L404)、[例二](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L485-L492) |
| 二阶段 SG `spawn_spintrail` | 旋转状态更新中按时间窗口周期调用，在 Boss 当前位置生成同一轨迹和月玻璃效果；伤害由 SG 另行处理。 | [生成](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L49-L53)、[更新一](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L311-L318)、[更新二](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L436-L443) |
| 月装置 `breaksequence` | 装置位置生成 `alterguardian_phase1fallfx`；9 帧后 `break_device` 执行三阶段破裂，其中 stage1 在 x/z、y=0 生成 `moon_geyser_explode`，再延迟 1 帧生成 Boss。 | [落下与延时](../../../raw/current/scripts/prefabs/moon_device.lua#L329-L334)、[破裂与 Boss](../../../raw/current/scripts/prefabs/moon_device.lua#L320-L325)、[爆发落点](../../../raw/current/scripts/prefabs/moon_device.lua#L289-L295) |
| 三阶段陷阱移除 | 主模拟 `onremove` 清理存留的 pulse FX、掉落战利品，并在陷阱位置生成 `alterguardian_phase3trappst`；寿命计时也是移除的入口之一。 | [回调](../../../raw/current/scripts/prefabs/alterguardian_phase3trap.lua#L262-L277)、[监听](../../../raw/current/scripts/prefabs/alterguardian_phase3trap.lua#L318-L325) |
| `moonpulse_spawner` 与 `moonpulse` | 联网投放体在非专用端创建无网络的本地 `moonpulse`，主模拟的投放体 1 秒后移除。本地效果分三阶段，各自在阶段进入 0.18 秒后分别生成小、小、大波，即 `moonpulse_fx` 两次和 `moonpulse2_fx` 一次，落在 pulse 的 x/z、y=0。屏幕闪光、镜头摇动与声音由 `moonpulse` 另管。 | [端与创建](../../../raw/current/scripts/prefabs/moonpulse.lua#L190-L204)、[spawner](../../../raw/current/scripts/prefabs/moonpulse.lua#L223-L255)、[三阶段](../../../raw/current/scripts/prefabs/moonpulse.lua#L78-L100)、[两个注册](../../../raw/current/scripts/prefabs/moonpulse.lua#L257-L258)、[小波](../../../raw/current/scripts/prefabs/moonpulse.lua#L44-L55)、[大波](../../../raw/current/scripts/prefabs/moonpulse.lua#L58-L75) |

## 常见陷阱与限制

- 轨迹的 `PushAnimation("idle")` 已省略[旧版显式循环参数](../../../raw/archive/build-27075228/scripts/fx.lua#L2392-L2406)。[本地回调](../../../raw/current/scripts/fx.lua#L2040-L2052)在 2 秒后启动 2 秒侵蚀，[ErodeAndRecycle](../../../raw/current/scripts/fx.lua#L45-L47) 经 [ErodeCB](../../../raw/current/scripts/simutil.lua#L599-L622) 恢复侵蚀参数，再调用所属池的回收函数。工厂仍监听 [animqueueover](../../../raw/current/scripts/prefabs/fx.lua#L159)，条目未保存延时任务供回池时取消。不能保证轨迹一定持续 4 秒，队列提前结束与复用的先后需实测。主模拟代理约 1 秒[独立回池](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)。
- `moonpulse_fx`／`moonpulse2_fx` 表项没有音效；wave1／wave2 声音从 `TheFocalPoint` 播放。月脉冲生成点在各非专服的本地控制器，不能概括为全部由主模拟生成。手写的 `moonpulse_spawner` 仍按自己的计时器 `Remove`，与两种通用波纹分开。
- SG 与尖刺、陷阱、装置各自产生的伤害、掉落和 Boss 不由本页 FX 执行。FX 均按上表落点生成，未设置父挂。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。轨迹八向改在代理设置，idle 不再显式传 true。队列监听与侵蚀回池并存，月脉冲改用 bloom，手写投放体仍直接删除。仅静态核对，未实机测试。
- Steam build `26335394` 对应 2026-11-01 的整页源码审阅。逐项核验表项 bank/build/anim/sound/fn 与轨迹 animqueue。递归检索 `raw/current/scripts` 中七个完整注册名与 `alterguardian_spike`、`alterguardian_spintrail`、`alterguardian_phase1fall`、`alterguardian_phase3trap`、`moon_geyser`、`moonpulse` 前缀，检查动态拼名；命中调用按上表列出，依赖声明不计生成。未检查资源动画帧或游戏演出。
- 定向源码审阅（2026-11-21，Steam build `26474873`）：仅核 `moonpulse_spawner` 与 `moonpulse` 两个注册的分端生成与清理。其他特效断言沿上列核验范围。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-creature-index|生物、Boss 与遭遇演出]]。
