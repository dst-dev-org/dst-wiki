---
title: "火焰失败、月化结束与暗影火爆裂（spell_fire_throw 族）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "火杖投射失败、沃姆伍德月化宠物结束、施火预留和薇洛暗影火命中表现的四个通用表注册。"
aliases: ["fire_fail_fx", "wormwood_lunar_transformation_finish", "spell_fire_throw", "willow_shadow_fire_explode", "火焰失败", "月化宠物结束", "薇洛暗影火爆裂"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/staff_projectile.lua", "prefabs/wormwood_carrat.lua", "prefabs/wormwood_fruitdragon.lua", "prefabs/wormwood_lightflier.lua", "prefabs/willow_ember.lua", "prefabs/willow_flame_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火焰失败、月化结束与暗影火爆裂（spell_fire_throw 族）

## 快速判断

- 四个动画 FX 分属火杖命中失败、月化宠物结束与薇洛暗影火等路径；施法与伤害由生成者执行。通用代理与清理见 [[reference/mechanisms/generic-fx-factory#关键流程|工厂流程]]。
- 简中 `.po` 定向检索四注册名无显示名键；中文为效果描述，非官方译名。

## 注册与构造

均用通用表工厂，未列 sound 或 fn 表示该字段缺省。

| 注册名 | bank / build / anim | 差异与证据 |
|---|---|---|
| `fire_fail_fx` | `fire_fail_fx` / 同 bank / `fx` | sound `dontstarve/common/fireOut`；fn 为 `flame01` 设 bloom 和光照覆盖 1。`onrecyclefn` 清掉该符号的泛光并将光照覆盖归零。[条目](../../../raw/current/scripts/fx.lua#L2787-L2800) |
| `wormwood_lunar_transformation_finish` | `fx_moon_tea` / `moon_tea_fx` / `puff` | bloom；sound `meta2/wormwood/animation_dropdown`；fn `FinalOffset1`。[条目](../../../raw/current/scripts/fx.lua#L2817-L2824)、[函数](../../../raw/current/scripts/fx.lua#L22) |
| `spell_fire_throw` | `fire_geyser` / `fire_geyser_fx` / `pre` | 无声、无 fn。[条目](../../../raw/current/scripts/fx.lua#L2860-L2864) |
| `willow_shadow_fire_explode` | `deer_fire_charge` / 同 bank / `blast` | sound `dontstarve/common/deathpoof`；`tint = Tint.BLACK`、`tintalpha = 0.6`、`transform = UniformScale(1.5)`，无 fn。[条目](../../../raw/current/scripts/fx.lua#L2866-L2874) |

## 关联机制导航

| 生成者／关系 | 条件及依据 |
|---|---|
| 火杖投射物 | `OnHitFire` 对有效目标且目标没有正在燃烧的 burnable 时，水平坐标取目标近弹体一侧并加随机偏移，世界 y 随机 0.1～0.3；回调末尾移除弹体。[命中](../../../raw/current/scripts/prefabs/staff_projectile.lua#L25-L45)、[接线](../../../raw/current/scripts/prefabs/staff_projectile.lua#L98-L105) |
| 月化宠物 | 胡萝卜鼠、火龙果龙蝇、球状光虫结束生命时分别释放 carrot、dragonfruit、lightbulb，在原位置生成月化结束 FX 并移除自身；`finish_transformed_life` 计时结束，或计时仍在时由 `petleash:IsPet(inst)` 成立的主人攻击，可触发结束。[鼠](../../../raw/current/scripts/prefabs/wormwood_carrat.lua#L38-L65)、[龙蝇](../../../raw/current/scripts/prefabs/wormwood_fruitdragon.lua#L37-L61)、[光虫](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L29-L45)、[光虫受击](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L76-L83) |
| 薇洛暗影火 | 寻到目标并进入近距离后由 source 的 combat 执行攻击；若火焰攻击后仍有效，在攻击前读取的目标位置落爆裂 FX。[命中](../../../raw/current/scripts/prefabs/willow_flame_fx.lua#L121-L140) |
| 施火名 | `willow_ember` 的 prefabs 表声明 `spell_fire_throw`，声明不等于生成。[声明](../../../raw/current/scripts/prefabs/willow_ember.lua#L13-L20) |

## 常见陷阱与限制

- 在 scripts 全域检索 `spell_fire_throw`、`spell_fire`、`fire_throw`：除表项及依赖声明，未发现该注册名活跃生成点；`willow_ember` 的同名片段只指定[技能图标动画](../../../raw/current/scripts/prefabs/willow_ember.lua#L655-L657)。名称拆分或模组运行时调用仍有未覆盖可能。[条目](../../../raw/current/scripts/fx.lua#L2860-L2864)
- `willow_shadow_fire_explode` 在 [27075228](../../../raw/archive/build-27075228/scripts/fx.lua#L3241-L3250) 把 0.6 作为 `Vector3` 的第四参，[旧工厂](../../../raw/archive/build-27075228/scripts/prefabs/fx.lua#L69-L77) 缺 `tintalpha` 时仍取 1。`27519578` 的[独立透明度字段](../../../raw/current/scripts/fx.lua#L2866-L2874)使乘色 alpha 变为 0.6，1.5 倍缩放也从实体 `Transform` 转到本地 `AnimState`。[乘色与缩放](../../../raw/current/scripts/prefabs/fx.lua#L143-L152)
- 四项均在本地 `animover` 正常回池。`fire_fail_fx` 的清理针对 `flame01`，改写回收回调仍应保留，工厂按整段动画重置泛光和光照不会替你调符号接口。[符号清理](../../../raw/current/scripts/fx.lua#L2792-L2799)、[回收与重置](../../../raw/current/scripts/prefabs/fx.lua#L3-L42)、[泛光和监听](../../../raw/current/scripts/prefabs/fx.lua#L153-L159)

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394；核对四注册字段、工厂与上述消费者，在 scripts 树检索完整注册名和 `spell_fire`、`fire_throw`。未核验动画资源内部、其他模组动态调用。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-character-index|角色技能、施法与读书]]。

- 2026-12-20 按 Steam buildid 27519578 核对。暗影火乘色透明度从默认 1 改为 0.6，1.5 倍缩放转给动画。火杖失败回池会清除 flame01 的泛光和光照，施火名仍只见依赖。仅静态核对，未实机测试。
