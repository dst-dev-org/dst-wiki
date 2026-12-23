---
title: "熔炉锻锤、铁匠的刀刃、暴怒的露西与双矛"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "10 项注册。定位锻锤、铁匠的刀刃、暴怒的露西、尖齿矛和螺旋矛的预瞄、跃击、格挡、投掷、突刺与特效清理；各武器的实际结算需活动后置。"
aliases: [hammer_mjolnir, hammer_mjolnir_crackle, hammer_mjolnir_cracklebase, hammer_mjolnir_cracklehit, cracklehitfx, lavaarena_heavyblade, lavaarena_lucy, lavaarena_lucy_spin, spear_gungnir, spear_lance, 锻锤, 铁匠的刀刃, 暴怒的露西, 尖齿矛, 螺旋矛, 铁砧攻击, 投掷露西, 火刺, 冲天刺, 熔炉格挡, 熔炉跃击]
tags: [prefab, item, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/hammer_mjolnir.lua, prefabs/lavaarena_heavyblade.lua, prefabs/lavaarena_lucy.lua, prefabs/spear_gungnir.lua, prefabs/spear_lance.lua, prefabs/lavaarena.lua, prefablist.lua, entityscript.lua, actions.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, components/aoeweapon_base.lua, components/aoeweapon_leap.lua, components/aoeweapon_lunge.lua, components/parryweapon.lua, components/aoetargeting.lua, components/combat.lua, tuning.lua, prefabs/woodie.lua, prefabs/wathgrithr.lua, prefabs/wolfgang.lua, prefabs/wx78.lua, prefabs/winona.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, languages/chinese_s.po, components/playercontroller.lua, prefabs/player_classified.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉锻锤、铁匠的刀刃、暴怒的露西与双矛

## 快速判断

- 锻锤（`hammer_mjolnir`）与螺旋矛（`spear_lance`）分别接跃击和超级跳分流，尖齿矛（`spear_gungnir`）接突刺，铁匠的刀刃（`lavaarena_heavyblade`）接格挡，暴怒的露西（`lavaarena_lucy`）接投掷。分流可从玩家状态图按标签定位。[主模拟动作分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1322-L1337) [客户端分流](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L603-L618)
- 选用地面预瞄与已有状态时，按各武器的形状、距离和事件前提接入。活动包才决定实际武器组件、效果参数和范围结果。[[reference/prefabs/lavaarena-staffs-and-projectiles#公用施法门禁|公用施法门禁]] [活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86)
- 查回旋表现时先区分联网代理、本地动画与装备状态的接斧烟效。查锻锤地面投影时，投影标记不持久化，实际移除入口待核。[露西同步](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L163-L222) [锻锤投影](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L120-L148)

## 注册与构造

五份文件列入 `PREFABFILES`。五个武器本体在公共侧设置库存物理、联网动画、`weapon` 与 `rechargeable` 标签以及禁骑乘的 `aoetargeting`；活动入口都在 `SetPristine` 后仅走主模拟。工厂中的组件注释为预置标签的说明，具体组件和参数由后置装配。[锻锤加载](../../../raw/current/scripts/prefablist.lua#L544) [刀刃与露西加载](../../../raw/current/scripts/prefablist.lua#L649-L651) [双矛加载](../../../raw/current/scripts/prefablist.lua#L1196-L1197)

| 注册名 | 公共构造、预瞄与活动入口 |
|---|---|
| `hammer_mjolnir` | `fn` 用锻锤本体和手持动画资源，设 `hammer`、`tool`、`aoeweapon_leap`；普通地面盘，从前方 7 向内找点，主模拟交 `hammer_postinit`。[选点](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L28-L41) [构造](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L43-L90) [注册](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L185) |
| `hammer_mjolnir_crackle` | `cracklefn` 播 `crackle_hit`、建 SoundEmitter、声明投影依赖，主模拟交 `crackle_postinit`。[投影依赖](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L23-L26) [构造](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L92-L118) [注册](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L186) |
| `hammer_mjolnir_cracklebase` | `cracklebasefn` 播 `crackle_projection`，地面背景层且缩放 1.5，主模拟设不持久化。公开工厂无自删任务。[构造](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L120-L148) [注册](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L187) |
| `hammer_mjolnir_cracklehit` | `MakeCrackleHit(…, false)`，联网循环 `crackle_loop`、缩放 1.5，无 SoundEmitter，主模拟交 `cracklehit_postinit`。[共用工厂](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L150-L183) [注册](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L188) |
| `cracklehitfx` | `MakeCrackleHit(…, true)` 有 SoundEmitter，共用动画和主模拟后置；WX-78 声明此依赖，实际播放或生成待核。[共用工厂](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L150-L183) [注册](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L189) [WX-78 依赖](../../../raw/current/scripts/prefabs/wx78.lua#L28-L30) |
| `lavaarena_heavyblade` | `fn` 用 `sword_buster`，带 `sharp`、`parryweapon`，弧形预瞄，前方和鼠标方向长度 6.5，`alwaysvalid`，主模拟交 `master_postinit`。[预瞄](../../../raw/current/scripts/prefabs/lavaarena_heavyblade.lua#L16-L32) [构造与注册](../../../raw/current/scripts/prefabs/lavaarena_heavyblade.lua#L46-L94) |
| `lavaarena_lucy` | `fn` 用 `lavaarena_lucy` 外观和默认露西物品图，带 `sharp`、`throw_line`、`chop_attack`、`tool`，长条预瞄，方向长度 6.5，`alwaysvalid`，主模拟交 `master_postinit`。[资源](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L1-L6) [预瞄](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L28-L44) [构造](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L60-L110) [注册](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L224) |
| `lavaarena_lucy_spin` | `fxfn` 建联网坐标代理，主模拟暴露 `SetOrigin(x, y, z)`、不持久化并在 .5 秒后移除；非主模拟监听 `origindirty`。[工厂与注册](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L186-L225) |
| `spear_gungnir` | `fn` 带 `sharp`、`pointy`、`aoeweapon_lunge`，直线预瞄，前方和鼠标方向长度 6.5，主模拟交 `master_postinit`。[预瞄](../../../raw/current/scripts/prefabs/spear_gungnir.lua#L21-L38) [构造](../../../raw/current/scripts/prefabs/spear_gungnir.lua#L52-L98) [注册](../../../raw/current/scripts/prefabs/spear_gungnir.lua#L150) |
| `spear_lance` | `fn` 带 `sharp`、`pointy`、`aoeweapon_leap`、`superjump`，小型地面盘，前向默认从 5 向内找点，另显式设置动作距离 16；主模拟交 `master_postinit`。[预瞄](../../../raw/current/scripts/prefabs/spear_lance.lua#L18-L31) [构造与注册](../../../raw/current/scripts/prefabs/spear_lance.lua#L33-L81) |

五件武器按 `STRINGS.NAMES` 取上述简中名；默认 `CASTAOE` 文案为「铁砧攻击」「格挡」「投掷露西」「火刺」「冲天刺」，键取注册名大写并可由 `spellbook` 覆盖。[实体名称](../../../raw/current/scripts/entityscript.lua#L840-L849) [锻锤](../../../raw/current/scripts/languages/chinese_s.po#L346460-L346462) [刀刃](../../../raw/current/scripts/languages/chinese_s.po#L347340-L347342) [露西](../../../raw/current/scripts/languages/chinese_s.po#L347355-L347357) [双矛](../../../raw/current/scripts/languages/chinese_s.po#L352555-L352562) [动作键](../../../raw/current/scripts/actions.lua#L4535-L4541) [锻锤动作](../../../raw/current/scripts/languages/chinese_s.po#L415-L417) [刀刃与露西动作](../../../raw/current/scripts/languages/chinese_s.po#L430-L437) [双矛动作](../../../raw/current/scripts/languages/chinese_s.po#L445-L452)

## 关联机制导航

### 突刺、跃击与超级跳

| 武器与公共分流 | 实际调用前提与退场 |
|---|---|
| 尖齿矛的 `combat_lunge_start` | 前置动画完毕进入 `lunge_lag` 并提交动作；接到 `combat_lunge` 后，须有武器、落点、`aoeweapon_lunge` 和正确动画才调 `DoLunge`。成功后状态再处理传送与表现，退场恢复仍跟踪的质量和着色。[[reference/components/aoeweapon-lunge#关键接口|突刺组件]] [前置](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17473-L17504) [调用](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17506-L17536) [位移与退场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17579-L17635) |
| 锻锤的 `combat_leap_start` | 提交动作后响应 `combat_leap`，接收武器和落点；挂有 `aoeweapon_leap` 且正播放等待动画时进入跳跃。进入后第 12 帧恢复碰撞并传送，第 13 帧解除 `nointerrupt`、武器仍有效才调 `DoLeap`。退场会恢复未还原的物理与方位，清除着色和有效落点 FX。[[reference/components/aoeweapon-leap#关键接口|跃击组件]] [前置](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17639-L17683) [入场校验](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17690-L17718) [落地与结算](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17748-L17768) [清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17785-L17804) |
| 螺旋矛的 `combat_superjump_start` | 提交动作后等待 `combat_superjump`，进入飞跃须有武器、落点、跃击组件和等待动画。飞跃置无敌，落地状态第 4 帧恢复物理、解除无敌并对仍有效武器调 `DoLeap`，然后清掉跟踪的武器。提前离场且仍跟踪有效武器时会发 `superjumpcancelled`，并清理表现和无敌。 [前置和入场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17830-L17883) [飞跃开始与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17899-L17961) [落地结算和清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18023-L18069) |

公共 `DoLunge` 沿线段并在终点补扫，`DoLeap` 按落点和物理半径筛选；公用 `OnHit` 按条件破坏、采集或攻击非盟友。组件默认值、武器的预瞄长度和活动实装结算各有入口。尖齿矛声明 [[reference/prefabs/spear_gungnir_lungefx|突刺烟效]]，通用突刺组件需要设置 FX 名和正数间距才生成尾迹。螺旋矛与铁匠的刀刃声明 [[reference/prefabs/superjump_fx|超级跳 FX]]，活动回调的消费待核。[线段与补扫](../../../raw/current/scripts/components/aoeweapon_lunge.lua#L55-L108) [突刺 FX 条件](../../../raw/current/scripts/components/aoeweapon_lunge.lua#L186-L215) [尖齿矛依赖](../../../raw/current/scripts/prefabs/spear_gungnir.lua#L12-L19) [跃击筛选](../../../raw/current/scripts/components/aoeweapon_leap.lua#L55-L64) [命中分流](../../../raw/current/scripts/components/aoeweapon_base.lua#L86-L133) [螺旋矛依赖](../../../raw/current/scripts/prefabs/spear_lance.lua#L7-L16) [刀刃依赖](../../../raw/current/scripts/prefabs/lavaarena_heavyblade.lua#L7-L14)

### 格挡与投掷

- 铁匠的刀刃走 `parry_pre`。该状态在提交动作期间同步监听 `combat_parry`。事件添加 `parrying` 状态标签，前置超时据此进入 `parry_idle`。载荷提供 `data.weapon` 时才安装伤害重定向；受击时要求该武器仍装备、有 `parryweapon` 且 `TryParry` 接受来袭角度和攻击条件。组件拒绝 `groundspike` 攻击者以及非空且非 `"stun"` 的 `stimuli`。[[reference/components/parryweapon#关键接口|格挡组件]] [[reference/prefabs/lavaarena-lifts-and-meteors|地刺]] [事件与安装](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5771-L5795) [前置转移](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5820-L5837) [受击消费](../../../raw/current/scripts/components/combat.lua#L581-L585) [格挡筛选](../../../raw/current/scripts/components/parryweapon.lua#L39-L66)
- `parry_idle` 入场才开始计算事件传来的 `duration`。正值安排到期退出，零或负值立即退出，空值不设到期任务。前置传入的 30 帧用于主模拟状态的 `busy` 和 `pausepredict` 标签超时。若仍在待机，超时移除这两个标签并保留已安装的重定向。前置换装时退出，前置或待机离场且未转移格挡时清除伤害重定向。待机离场会取消自身的到期任务。[前置换装和离场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5813-L5838) [待机时长与超时](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5845-L5888) [待机离场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5903-L5912)
- 在上述 30 帧分支，有 `playercontroller` 时远端预测通知的帧数为 0。客户端收到该通知且宿主有 HUD 时会推送 `cancelmovementprediction`，只有正帧数才安排定时暂停。[帧数门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5871-L5878) [主模拟通知](../../../raw/current/scripts/components/playercontroller.lua#L577-L581) [客户端处理](../../../raw/current/scripts/prefabs/player_classified.lua#L645-L653)
- 暴怒的露西走 `throw_line`，同 [[reference/prefabs/lavaarena-darts-and-bombs#预瞄与动作提交|炉火晶石的公开提交和目标 FX 清理]]。装备事件的接斧分支要求物品有 `projectileowner` 并满足玩家状态条件，`catch_equip` 播接取动画并生成 `lucy_transform_fx`；投掷物何时回到装备栏、活动代码何时设置 `projectileowner` 未核。常规 [[reference/prefabs/lucy|露西斧]] 用独立注册。[投掷分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1330-L1335) [装备事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2120-L2127) [接取状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18982-L19016)
- 露西的回旋 FX 由 `SetOrigin` 写入两项坐标；非专用主机同步调用更新，远端收到 `origindirty` 后调用同一函数。代理已有父实体时才建本地 `return` 动画。本地效果可随淡出、13 帧计时或代理移除清理，代理自身 .5 秒移除。公开代码分开维护坐标代理和本地动画；活动代码的父挂、坐标输入及回收条件仍待核验。[本地动画与淡出](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L114-L161) [父实体与清理](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L163-L195) [代理寿命](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L198-L222)

## 常见陷阱与限制

- 熔炉开局表列沃尔夫冈、WX-78 和薇诺娜的锻锤、伍迪的暴怒露西和薇格弗德的尖齿矛；角色按服务器模式取表，新生成时经公共发放。无库存槽时仅尝试装备并保留成功持有的物品。熔炉世界还声明锻锤、双矛和铁匠的刀刃，波次掉落和活动装备门禁未从这些依赖证实。[开局表](../../../raw/current/scripts/tuning.lua#L3483-L3496) [沃尔夫冈](../../../raw/current/scripts/prefabs/wolfgang.lua#L644) [WX-78](../../../raw/current/scripts/prefabs/wx78.lua#L736) [薇诺娜](../../../raw/current/scripts/prefabs/winona.lua#L190) [伍迪](../../../raw/current/scripts/prefabs/woodie.lua#L1798) [薇格弗德](../../../raw/current/scripts/prefabs/wathgrithr.lua#L163) [出生入口](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1481) [发放分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L889) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L41-L49) [刀刃依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L76-L77)
- 螺旋矛的距离 16 是 `aoetargeting` 提供给动作的距离；瞄准函数独立默认从前方 5 选点，命中区域由跃击与活动配置决定。铁匠的刀刃的弧形盘和露西的长条用 `alwaysvalid`，仍需动作与实际结算通过各自门禁。[螺旋矛选点](../../../raw/current/scripts/prefabs/spear_lance.lua#L18-L31) [距离配置](../../../raw/current/scripts/prefabs/spear_lance.lua#L59-L68) [刀刃瞄准](../../../raw/current/scripts/prefabs/lavaarena_heavyblade.lua#L70-L81) [露西瞄准](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L88-L99)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）覆盖 10 项注册、译名、预瞄、公共玩家状态与条件、格挡状态的 30 帧超时与远端预测通知、露西回旋和开局发放入口。
- 未覆盖熔炉活动后置的组件挂载、实际落点修正或选敌配置、攻击与格挡参数、冷却、装备归还、掉落、FX 生成与退出清理。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
