---
title: "熔合暗影、绝望石与诅咒特效（dreadstone_spawn_fx 族）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "熔合暗影出现、绝望石堆变化、寄生附体和牛铃诅咒的四个通用表表现。"
aliases: ["fused_shadeling_spawn_fx", "dreadstone_spawn_fx", "shadowthrall_parasite_attach_poof_fx", "beef_bell_shadow_cursefx", "熔合暗影出现", "融合暗影出现", "绝望石特效", "恐惧石特效", "寄生附体特效", "牛铃暗影诅咒"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "stategraphs/SGfused_shadeling.lua", "prefabs/nightmarefissure.lua", "prefabs/shadowthrall_parasite.lua", "prefabs/shadow_beef_bell_curse.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔合暗影、绝望石与诅咒特效（dreadstone_spawn_fx 族）

## 快速判断

- 四注册分别由[[reference/prefabs/ruins-shadelings|熔合暗影]]的状态图、裂隙、寄生体转化和牛铃诅咒生成；自身负责声画，物品、复活和惩罚由生成者处理。代理及动画结束清理见 [[reference/mechanisms/generic-fx-factory#关键流程|工厂流程]]。
- 名称：宿主 `DREADSTONE` 官方简中名“绝望石”（[po](../../../raw/current/scripts/languages/chinese_s.po#L345009-L345012)）；四个 FX 注册名无 `STRINGS.NAMES` 键，标题其余中文为效果描述，旧译“恐惧石”保留为别名。

## 注册与构造

通用表工厂；未列 sound 或 fn 即该字段缺省。

| 注册名 | bank / build / anim | 差异与依据 |
|---|---|---|
| `fused_shadeling_spawn_fx` | `fused_shadeling` / 同 bank / `spawn_fx` | 无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L2802-L2806) |
| `dreadstone_spawn_fx` | `mutate_fx` / 同 bank / `mutate` | `nofaced`，`tint = Tint.BLACK`，默认不透明。`fn` 只设 FinalOffset 1，单独改色应替换本项 `tint`，避免改写[共用向量](../../../raw/current/scripts/fx.lua#L5-L8)；无 sound。[条目](../../../raw/current/scripts/fx.lua#L2808-L2815) |
| `shadowthrall_parasite_attach_poof_fx` | `shadow_thrall_parasite_transition_fx` / 同 bank / `transition` | 无 `sound` 字段，`fn` 用本地表现自带的 SoundEmitter 播 `hallowednights2024/thrall_parasite/possess_monster` ，以 `soundfx` 为句柄安排 35 帧后停声。[条目](../../../raw/current/scripts/fx.lua#L3381-L3399) |
| `beef_bell_shadow_cursefx` | `shadowcurse` / `cowbell_shadow_cursefx` / `player_shadow` | sound `rifts4/beefalo_revive/player_debuff`，fn `FinalOffset1`。[条目](../../../raw/current/scripts/fx.lua#L3177-L3183)、[函数](../../../raw/current/scripts/fx.lua#L22) |

## 关联机制导航

| 生成者 | 触发、端与落点 |
|---|---|
| 熔合暗影 | `appear` 入状态在自身位置生成 `fused_shadeling_spawn_fx`，本体另播放出现音效。[状态](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L435-L446) [正式简中](../../../raw/current/scripts/languages/chinese_s.po#L345840-L345842) |
| 梦魇裂隙 | 绝望石冷却非加载恢复时父挂特效，7 帧后显示石堆；从控制释放时仅在可采且未睡眠分支父挂同一 FX 并延迟 7 帧切换动画，其他分支直接切换。[冷却](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L370-L385)、[释放](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L411-L431) |
| 寄生附体 | 中间实体动画结束后，目标有效且有 inventory、health，并成功生成面具时才装备面具、恢复生命、切换状态，再给 FX 代理加 Follower 绑定目标 `swap_hat`；未父挂目标，不能据此保证本地动画持续跟随符号。[附体](../../../raw/current/scripts/prefabs/shadowthrall_parasite.lua#L141-L170)、[[reference/mechanisms/generic-fx-factory#关键流程|工厂流程]] |
| 牛铃诅咒 | debuff 非加载附着 150 帧后把 FX `AddChild` 到目标，计划在 162 帧触发 Stop；目标 death 事件可提前 Stop 并进入脱离回调。脱离时对有效目标应用生命惩罚与存活时理智变化；加载分支立即触发，不等待该 FX。[调度](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L8-L35)、[FX 与惩罚](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L39-L67) |

## 常见陷阱与限制

- 寄生附体给代理加 `Follower`，本地表现仍在 `animover` 回池。工厂会先停声，若 `_soundtask` 还在，`onrecyclefn` 再取消它、清引用并按句柄停声。不要依赖 35 帧任务必然执行。[条目](../../../raw/current/scripts/fx.lua#L3381-L3399)、[取位](../../../raw/current/scripts/prefabs/fx.lua#L105-L110)、[回收顺序](../../../raw/current/scripts/prefabs/fx.lua#L3-L32)
- 裂隙加载恢复不生成该 FX；不要把延迟显示石堆写成 FX 自身生成玩法对象。[恢复](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L370-L385)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。绝望石转用共享黑色。寄生附体借用已有发声器，回池会取消未完的 35 帧停声任务，跟随器加在代理上。仅静态核对，未实机测试。
- 源码审阅：2026-11-01，Steam buildid 26335394；核对四表项、工厂和上述直接生成链，全 scripts 搜索完整名及 `dreadstone_spawn`、`fused_shadeling_spawn`、`parasite_attach_poof`、`shadow_cursefx`。未核验动画资源与模组动态生成。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-shadow-index|暗影生物、裂隙生物与附着]]。
