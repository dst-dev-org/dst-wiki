---
title: "位面命中与抵抗表现（planar_hit_fx）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "位面命中爆点看护甲结算前的位面伤害与装备防御，挂到受击目标。抵抗偏转看普通伤害进入 planarentity 吸收时是否还含位面伤害，在参照实体周围落点。"
aliases: ["planar_hit_fx", "planar_resist_fx", "位面命中表现", "位面抵抗表现", "位面偏转", "位面爆点", "位面防御特效"]
tags: [prefab, fx, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "components/planarentity.lua", "components/combat.lua", "languages/chinese_s.po", "components/inventory.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 位面命中与抵抗表现（planar_hit_fx）

## 快速判断

- 职责与适用：位面特殊伤害（spdamage.planar）攻防两侧的伴随表现，共 2 注册；触发条件分别在 combat 与 planarentity 组件，本页只展开表现接线和必要边界，机制见 [[reference/components/planarentity|planarentity]]。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L2765-L2785)
- 优先使用：查"位面命中特效／抵抗偏转"选本页；伤害变换曲线、防御装备与版本增量选 [[reference/components/planarentity|planarentity]]。
- 重要副作用：无；`planar_hit_fx` 另有 `FinalOffset 7` 高层显示。[条目](../../../raw/current/scripts/fx.lua#L2776-L2785)
- 修改边界：`planar_hit_fx` 是**父挂**用例（挂到受击目标）；`planar_resist_fx` 是环带落点；动画是否循环未核验。[挂接](../../../raw/current/scripts/components/planarentity.lua#L38-L40)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `planar_resist_fx` | 通用表条目 → 网络代理，非专服端延迟启动本地表现，fn 内联 | bank／build=`planar_resist_fx`，anim=`deflect`，音效 `rifts/fx/planar_resist_fx`；fn 随机 0.8～1.2 倍缩放并 50% 水平翻转。[条目](../../../raw/current/scripts/fx.lua#L2765-L2774) |
| `planar_hit_fx` | 同上协议，无音效 | bank／build=`planar_damage_fx`，anim=`damage2`；fn 随机 1.2～1.4 倍缩放、50% 翻转、`SetFinalOffset(7)`。[条目](../../../raw/current/scripts/fx.lua#L2776-L2785) |

定向检索简中 .po 未发现这 2 个注册名的 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 本地播放时各自随机缩放／翻转，命中额外调高层次 | 仅抵抗项有音效，回池时停声 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L2765-L2785)、[停声](../../../raw/current/scripts/prefabs/fx.lua#L11-L32) |
| 生成者：位面抵抗 | 防御方有 `planarentity`，普通伤害经装备与倍率处理后为正且目标未无敌，进入 `AbsorbDamage` 时若 `spdmg` 或其 `planar` 为 nil，才调用 `OnResistNonPlanarAttack`。以 `spawn_effect_on` 返回的实体或防御方为参照，在物理半径外 0.2～0.7 的环带落点，y 随机 0～1 | 服务端，普通伤害分支在加成前检查正值 | [抵抗生成](../../../raw/current/scripts/components/planarentity.lua#L7-L36)、[护甲与鞍](../../../raw/current/scripts/components/combat.lua#L628-L642)、[倍率与门禁](../../../raw/current/scripts/components/combat.lua#L644-L652)、[吸收分支](../../../raw/current/scripts/components/combat.lua#L658-L661) |
| 生成者：位面命中 | 闪避处理后 `spdamage.planar` 为真值、攻击者有 planarentity、且防御方 inventory **无**位面特别防御（`EquipHasSpDefenseForType("planar")` 为假）时，`OnPlanarAttackUndefended` 生成后 **`SetParent` 挂到受击目标** | 服务端；`GetAttacked` 要求目标有 health、damage 非 nil、无伤害重定向，此分支还要有 `components.inventory` 且未设 `ignorecombat` | [命中生成](../../../raw/current/scripts/components/planarentity.lua#L38-L40)、[门禁](../../../raw/current/scripts/components/combat.lua#L615)、[闪避](../../../raw/current/scripts/components/combat.lua#L617-L621)、[combat 分支](../../../raw/current/scripts/components/combat.lua#L624-L627) |
| 机制页 | 触发条件、伤害变换与装备交互 | 版本增量（26148036 增加 planar 门槛）已在机制页标注 | [[reference/components/planarentity#关键接口]] |

## 典型接入

### 借用位面攻防表现

- 前提与选择：要跟随真实结算，让目标走 `combat:GetAttacked` 并核对上表对应分支。只借用外观可单独生成。下例假设 `target` 是已选的参照实体，`x, z` 是它的水平世界坐标，`theta` 是已算好的弧度角。
- 生效与撤销：命中代理挂目标，抵抗代理设世界坐标。本地表现正常播到 `animover` 回池，主模拟另给代理排 1 秒回池任务。[结束](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[监听](../../../raw/current/scripts/prefabs/fx.lua#L159)、[代理](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)
- 原版依据：[抵抗落点与命中挂接](../../../raw/current/scripts/components/planarentity.lua#L15-L40)。

```lua
-- 伴随伤害路径自动触发；手动复刻抵抗落点的几何
local radius = target:GetPhysicsRadius(0) + 0.2 + math.random() * 0.5
local fx = SpawnPrefab("planar_resist_fx")
fx.Transform:SetPosition(x + radius * math.cos(theta), math.random(), z - radius * math.sin(theta))
```

- 调整与验证：theta 朝攻击者并加 ±1 弧度抖动，无攻击者或双方水平坐标重合时全随机（[几何](../../../raw/current/scripts/components/planarentity.lua#L19-L30)）；缩放与翻转由数据 fn 决定，各端随机结果未必一致。

## 常见陷阱与限制

- **边界：命中表现要求持有 inventory 且未设 ignorecombat**：combat 的触发分支位于 `self.inst.components.inventory` 且 `not ignorecombat` 的判断块内；没有 inventory 的生物不显示 `planar_hit_fx`，有 inventory 的生物也要满足上表其余条件，不能按玩家／生物划分。[分支](../../../raw/current/scripts/components/combat.lua#L624-L627)
- **两次判断之间会结算护甲与鞍具**。命中只检查结算前的字段真值，Lua 中 0 也是真值。`inventory:ApplyDamage` 会移除结算后非正的特殊伤害项，抵抗看的是之后传入的表。模组传入 `planar = 0` 时，若其余门槛都满足，两种表现有可能同时触发。[结算顺序](../../../raw/current/scripts/components/combat.lua#L624-L661)、[移除字段](../../../raw/current/scripts/components/inventory.lua#L455-L492)、[吸收判断](../../../raw/current/scripts/components/planarentity.lua#L7-L13)
- **边界：表现不改伤害**：`planar_resist_fx` 的偏转观感伴随的是 `AbsorbDamage` 的非线性减伤曲线（[曲线](../../../raw/current/scripts/components/planarentity.lua#L7-L13)）；`planar_hit_fx` 在护甲结算前生成本身不减伤。
- **边界：落点差异**：命中表现挂目标随其移动；抵抗表现固定在世界落点（y 随机），生成后不跟随。[挂接](../../../raw/current/scripts/components/planarentity.lua#L38-L40)
- **动画时长和循环未核验**。当前工厂用 `SetBankAndPlayAnimation` 播放，两条目都只监听 `animover`。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)、[animover 监听](../../../raw/current/scripts/prefabs/fx.lua#L159)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。两条目配置、加载器协议、combat 两个触发分支（含 inventory 限定与 planar 门槛）、planarentity 两个生成函数与落点几何逐条核验；.po 名称键定向核验无结果。未覆盖：`spawn_effect_on` 的实际使用者、动画资源内容、位面防御装备清单。
- 游戏运行：未运行；爆点挂接与偏转表现未实测。

返回 [[index/reference/prefabs/fx-status-index|增益、受击、护盾与状态反馈]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。位面命中在护甲结算前检查字段真值，抵抗在普通伤害进入吸收时检查余下字段。两处检查可能受装备结算影响，动画各自回池。仅静态核对，未实机测试。
