---
title: "沃姆伍德的受击缠藤（wormwood_vined_debuff）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "亮茄盔甲的受击回调可将藤蔓挂到攻击者，登记定身来源并提交一次攻击结算。定时或目标事件触发脱离，先解除来源，再播放退场动画。"
aliases: ["wormwood_vined_debuff", "沃姆伍德受击缠藤", "亮茄盔甲定身", "藤蔓定身", "ms_escape_rooted"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/wormwood_vined_debuff.lua", "prefabs/armor_lunarplant.lua", "components/debuffable.lua", "components/debuff.lua", "components/rooted.lua", "components/locomotor.lua", "components/combat.lua", "components/timer.lua", "entityscript.lua", "componentutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 沃姆伍德的受击缠藤（wormwood_vined_debuff）

## 快速判断

- **职责与适用** — 亮茄盔甲给符合条件的攻击者挂接联网藤蔓。藤蔓同时播放缠绕动画，并在主模拟向攻击者的 `rooted` 登记定身来源。[装备触发](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L26-L41) [挂接](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L12-L20)
- **优先使用** — 查哪次受击可以施加，从 [[reference/prefabs/armor-rift#亮茄甲的-wormwood-技能门禁触发链|亮茄盔甲的技能联动]] 的 `attacked`／`blocked` 监听入手。查为何提前解除，读藤蔓监听的目标事件及其计时器。[监听注册](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L66-L79) [提前解除事件](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L22-L34) [定时结束](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L55-L59)
- **重要副作用** — 目标存在 `health` 且活着、并有 `combat` 时，附着回调把藤蔓本身作为攻击者，向目标战斗组件提交基础伤害 10。6 秒从实例构造的计时器起算，同键重复施加不会重置。[伤害入口](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L36-L42) [定时器](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L88-L96) [同键分支](../../../raw/current/scripts/components/debuffable.lua#L95-L107) [数值](../../../raw/current/scripts/tuning.lua#L7877-L7878)
- **修改边界** — 退出先移除该藤蔓来源，再播 `spike_pst`。宿主还有其他来源时仍保留定身，来源协议见 [[reference/components/rooted#关键接口|rooted]]。[脱离](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L45-L52) [来源管理](../../../raw/current/scripts/components/rooted.lua#L19-L26)

## 注册与构造

| 注册名 | 公共构造 | 主模拟 |
|---|---|---|
| `wormwood_vined_debuff` | `fn` 创建 Transform、Follower、AnimState 和 Network。以 `weed_ivy` 为 bank、`weed_ivy_lunar` 为 build，播 `spike_pre` 后循环 `spike_loop`，`soil01` 用 `farm_soil` 覆盖。 | 主模拟安装 `debuff` 与 `timer`，接设跟随符号、附着、脱离及 `timerdone` 回调。本工厂的效果绑定面向宿主实体。[加载条目](../../../raw/current/scripts/prefablist.lua#L1506) [资源](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L1-L4) [工厂与注册](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L63-L101) |

简中 `NAMES.WORMWOOD_VINED_DEBUFF` 精确键未命中。标题以效果描述命名，角色与护甲的译名查 `NAMES.WORMWOOD` 和 `NAMES.ARMOR_LUNARPLANT`。[沃姆伍德](../../../raw/current/scripts/languages/chinese_s.po#L355300-L355302) [亮茄盔甲](../../../raw/current/scripts/languages/chinese_s.po#L341570-L341572)

## 关联机制导航

| 对象 | 本页接线与条件 | Wiki／源码入口与证据 |
|---|---|---|
| 亮茄盔甲／`OnHit_Vines` | 亮茄盔甲的主模拟后置构造设置回调。穿戴者有 `plantkin` 时，盔甲监听穿戴者的 `attacked` 与 `blocked`，脱下解绑。回调排除无事件数据、重定向、自己或其持有物发起的攻击，并要求原始 `data.attacker` 有 `locomotor` 且未死亡。穿戴者激活技能 `wormwood_allegiance_lunar_plant_gear_1` 时，向该攻击者申请添加同名键的 debuff。 | [[reference/prefabs/armor-rift|亮茄盔甲]]。[主模拟回调](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L232-L246) [监听与解绑](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L66-L101) [回调门禁](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L26-L41) [共用判据](../../../raw/current/scripts/componentutil.lua#L111-L122) |
| 攻击者的 `debuffable`／藤蔓的 `debuff` | `EntityScript:AddDebuff` 补装目标组件，正常路径检查是否允许 debuff 且目标未死／未成鬼魂。组件对空键创建 Prefab、登记、设为 `persists = false` 并附着；已有键则调用 `Extend`。目标改跟随符号时，藤蔓用目标 GUID、符号与偏移更新引擎 Follower。 | [[reference/components/debuffable|debuffable]]、[[reference/components/debuff|debuff]]。[入口与门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162) [登记与重复键](../../../raw/current/scripts/components/debuffable.lua#L72-L107) [更新符号](../../../raw/current/scripts/components/debuffable.lua#L51-L60) [父级与跟随](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L8-L20) |
| `rooted`／`locomotor` | 藤蔓按需在目标身上安装 `rooted`，登记自己为来源。该组件设置速度修饰为 0，有 Physics 时停止并设暂时零质量；主模拟速度计算消费外部速度倍率。 | [[reference/components/rooted|rooted]]。[挂接](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L12-L20) [状态与修饰写入](../../../raw/current/scripts/components/rooted.lua#L1-L27) [速度读取](../../../raw/current/scripts/components/locomotor.lua#L179-L205) |
| `combat:GetAttacked` | 藤蔓在登记定身来源和监听以后才尝试攻击，发起方参数为藤蔓实体。10 是送入的基础伤害，实际扣血经受击结算，可能受重定向、减免或无敌影响。 | [[reference/components/combat|combat]]。[调用时序](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L17-L43) [战斗入口](../../../raw/current/scripts/components/combat.lua#L570-L605) [伤害修饰与扣血](../../../raw/current/scripts/components/combat.lua#L644-L689) |

## 关键流程

1. **附着。** `RegisterDebuff` 已记录目标上的键，才调用 `AttachTo`。藤蔓先设引擎父级并跟随符号，再登记定身、订阅目标事件，最后尝试伤害。因此命中触发的死亡也有本藤蔓监听。[登记顺序](../../../raw/current/scripts/components/debuffable.lua#L72-L89) [目标写入](../../../raw/current/scripts/components/debuff.lua#L34-L40) [附着顺序](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L12-L43)
2. **停止。** `stop_vined_debuff` 到期、目标发出 `death`、`enterlimbo`、`teleported`、`onremove` 或 `ms_escape_rooted`，以及目标发出 `newstate` 时其当前状态带 `flight`，都调用 `debuff:Stop()`。宿主的同名记录先删，然后触发脱离回调。[停止条件](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L22-L34) [定时](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L55-L59) [到期事件](../../../raw/current/scripts/components/timer.lua#L31-L44) [Stop](../../../raw/current/scripts/components/debuff.lua#L28-L32) [退登记](../../../raw/current/scripts/components/debuffable.lua#L110-L123)
3. **解除与退场。** 目标仍有效且有 `rooted` 时，藤蔓显式撤掉自己的来源。最后一个来源消失才移除组件并撤回移动修饰。其后藤蔓播 `spike_pst`，等待 `animover` 移除效果实体。[藤蔓脱离](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L45-L52) [最后来源与撤销](../../../raw/current/scripts/components/rooted.lua#L19-L48) [来源移除](../../../raw/current/scripts/components/rooted.lua#L51-L66)

## 常见陷阱与限制

- **同键再次受击不会延长当前藤蔓，也不会再次执行附着伤害。** 已有记录走 `Extend`，藤蔓没有配置 `onextendedfn`。脱离时宿主先释放键，旧实例仍在播放退出动画，因此这时可以重新挂接新实例。[回调安装](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L88-L96) [Extend](../../../raw/current/scripts/components/debuff.lua#L53-L57) [记录处理](../../../raw/current/scripts/components/debuffable.lua#L95-L123) [退场动画](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L45-L52)
- **直接生成后仍需宿主挂接。** 定身和伤害在附着回调中执行。计时到期调用 `debuff:Stop()`，该方法需要已有 `target` 才会移除宿主的效果记录并走脱离。[构造](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L63-L98) [计时回调](../../../raw/current/scripts/prefabs/wormwood_vined_debuff.lua#L55-L59) [目标依赖](../../../raw/current/scripts/components/debuff.lua#L28-L41)

## 验证记录

- 源码审阅：Steam buildid 26797476。核对亮茄盔甲的触发、藤蔓挂接、定身与攻击结算入口、同键重施和解除事件。
- 未覆盖：角色公共预测、技能树先导、跨存档重挂与具体目标的结算组合。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
