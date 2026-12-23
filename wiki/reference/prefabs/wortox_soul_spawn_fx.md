---
title: "沃拓克斯传送、灵魂与分身特效（wortox_soul_spawn_fx 等）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "沃拓克斯复活传送上下动画、灵魂生成、分身爆裂／消退与抵抗表现的七种通用表注册。"
aliases: ["wortox_teleport_reviver_top", "wortox_teleport_reviver_bottom", "wortox_soul_spawn_fx", "wortox_decoy_explode_fx", "wortox_decoy_fizzle_fx", "wortox_decoy_expire_fx", "wortox_resist_fx", "沃拓克斯灵魂特效", "灵魂分身特效", "沃拓克斯抵抗特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwortox_decoy.lua", "prefabs/wortox_reviver.lua", "prefabs/wortox.lua", "prefabs/panflute.lua", "prefabs/skilltree_wortox.lua", "prefabs/hats.lua", "prefabs/armor_lunarplant.lua", "languages/chinese_s.po", "prefabs/fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃拓克斯传送、灵魂与分身特效（wortox_soul_spawn_fx 等）

## 快速判断

- 七名均为通用表表现；传送、灵魂实体、分身伤害和抵抗判定在生成方。代理、本地动画及回收见 [[reference/mechanisms/generic-fx-factory#关键流程]]。
- 效果中文为根据动画和调用语境核验的描述，非官方译名；七个注册名的 NAMES 键未命中，角色 Wortox 官方简中名为沃拓克斯。[角色名称](../../../raw/current/scripts/languages/chinese_s.po#L355325-L355327)

## 注册与构造

除 resist 外 bank／build 都为 `wortox_teleport_reviver_fx`。表中未列的 sound 字段与 fn 均未设置。

| 注册名 | anim 与字段 | 证据 |
|---|---|---|
| `wortox_teleport_reviver_top` | `reviver_teleport`；sound `meta5/wortox/ttheart_in_f31`，fn `FinalOffset1` | [条目](../../../raw/current/scripts/fx.lua#L3209-L3215) |
| `wortox_teleport_reviver_bottom` | `reviver_jumpout`；无 sound，fn `FinalOffset1` | [条目](../../../raw/current/scripts/fx.lua#L3217-L3222) |
| `wortox_soul_spawn_fx` | `soul_spawn_poof`；sound `dontstarve/characters/wortox/soul/hop_out`，无 fn | [条目](../../../raw/current/scripts/fx.lua#L3224-L3229) |
| `wortox_decoy_explode_fx` | `decoy_laughsplode`；代理 `nofaced`，sound `hop_out`，fn `FinalOffset1` | [条目](../../../raw/current/scripts/fx.lua#L3231-L3238) |
| `wortox_decoy_fizzle_fx` | `decoy_deathfade`；代理 `nofaced`，sound 与 fn 同上 | [条目](../../../raw/current/scripts/fx.lua#L3240-L3247) |
| `wortox_decoy_expire_fx` | `decoy_expirefade`；代理 `nofaced`，sound 与 fn 同上 | [条目](../../../raw/current/scripts/fx.lua#L3249-L3256) |
| `wortox_resist_fx` | bank／build `planar_resist_fx`，anim `deflect`；sound `hop_out`，乘色 `Tint.BLACK`。fn 在 0.8～1.2 倍间随机缩放，以一半概率水平翻转，另设偏红加色。`onrecyclefn` 将加色四通道全部归零 | [条目](../../../raw/current/scripts/fx.lua#L3258-L3273) |

## 关联机制导航

| 生成者 | 触发、落点及证据 |
|---|---|
| 复活传送状态 | 物品施法需 caster 与 linkeditem 的 owner；owner 为自己走 selfuse，owner 缺失或两点间禁止传送时失败。仅传送到其他 owner 的许可分支进入 `wortox_teleport_reviver`，旧位置生成 top；pst 按有效平台及偏移或目标坐标传送，在新位置生成 bottom。无敌和控制器恢复由状态负责。bottom 条目无声，到达音效 `ttheart_out_f1` 由玩家在 pst 第 1 帧播放。[入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16860-L16903)、[到达](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16906-L16934)、[到达音效](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16955-L16960)、[物品接线](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L83-L137) |
| 排箫召灵魂 | 完成演奏且激活 `wortox_panflute_soulcaller` 时延迟 52 帧开始；每次 `SummonSoul` 同点生成 FX 和独立灵魂实体。[召唤](../../../raw/current/scripts/prefabs/panflute.lua#L58-L64)、[调度](../../../raw/current/scripts/prefabs/panflute.lua#L66-L88) |
| 分身荆棘 | `wortox_souldecoy_2` 开启荆棘，爆炸与消退均可触发。`DoThorns_decoy` 要求目标有效可见、通过 combat 标签筛选和 `CanTarget`，再通过 `SoulDamageTest` 才在目标位置生成 soul FX；伤害由随后 combat 处理。[技能](../../../raw/current/scripts/prefabs/wortox.lua#L1351-L1364)、[命中与爆炸](../../../raw/current/scripts/prefabs/wortox.lua#L1420-L1459)、[消退](../../../raw/current/scripts/prefabs/wortox.lua#L1501-L1505) |
| 分身死亡 | death 按 `decoyexplodes` 分爆炸与 fizzle 状态；各在第 18 帧落点生对应 FX、第 22 帧进入结算并移除分身。非爆炸分支当 `expired` 或 `math.random() > 0.05` 时选 expire，否则选 fizzle。[分支](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L48-L59)、[爆炸](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L62-L96)、[消退](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L99-L136) |
| 月亮装备抵抗 | `OnResistDamage` 在持有人或物品附近按攻击者方向或随机方向生成 resist；y 为随机值，帽和护甲通过 `SetupLunarResists` 接线。`ShouldResistFn` 要求已装备，持有者激活 `wortox_allegiance_lunar`、有 `finishportalhoptask` 且 `TryToPortalHop(1, false)` 成功。[抵抗资格](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L113-L126)、[表现](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L127-L146)、[回调绑定](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L148-L164)、[帽接线](../../../raw/current/scripts/prefabs/hats.lua#L3921)、[护甲接线](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L239-L243)、[帽声明](../../../raw/current/scripts/prefabs/hats.lua#L7203)、[护甲声明](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L17-L17) |

## 常见陷阱与限制

- `wortox_soul_spawn_fx` 是视觉声效，`wortox_soul_spawn` 才是召唤的灵魂实体；不要把两者当同一注册。
- 分身 fizzle 与 expire 是不同动画但共用声音和显示偏移；不要从 FX 推断爆炸伤害。
- 灵魂生成和三种分身表现的 `hop_out` 已移到 `sound`，本地工厂在执行 `fn` 前直接播放，只换回调不能静音。七项都按 `animover` 正常回池，回池停声后才执行抵抗项的加色清理。新播放重设乘色无法代替加色归零。[播声](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[乘色、监听与回调](../../../raw/current/scripts/prefabs/fx.lua#L143-L169)、[清理](../../../raw/current/scripts/prefabs/fx.lua#L3-L32)

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394。逐项核对注册字段，在 `raw/current/scripts` 全树检索七个完整名称及 `wortox_decoy_`／`wortox_teleport_reviver_` 等前缀，区分依赖声明与生成。未解包动画资源，未核验其他模组调用。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-character-index|角色技能、施法与读书]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。

- 2026-12-20 按 Steam buildid 27519578 核对。灵魂生成和三种分身表现移用 sound，抵抗项回池清加色。分身自行删除，到达声由玩家状态播放，月亮装备另有抵抗门槛。仅静态核对，未实机测试。
