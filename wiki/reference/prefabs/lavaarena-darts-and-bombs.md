---
title: "熔炉吹箭、熔化吹箭与炉火晶石"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "11 项注册。比较吹箭、熔化吹箭和炉火晶石的预瞄、施法状态、弹体与本地表现。实际发射、命中与爆炸由活动后置接线。"
aliases: [blowdart_lava, blowdart_lava_projectile, blowdart_lava_projectile_alt, blowdart_lava2, blowdart_lava2_projectile, blowdart_lava2_projectile_explosive, lavaarena_firebomb, lavaarena_firebomb_projectile, lavaarena_firebomb_explosion, lavaarena_firebomb_proc_fx, lavaarena_firebomb_sparks, 熔炉吹箭, 熔化吹箭, 炉火晶石, 齐射, 炉火炸弹, 熔炉吹箭尾迹]
tags: [prefab, item, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/blowdart_lava.lua, prefabs/blowdart_lava2.lua, prefabs/lavaarena_firebomb.lua, prefabs/lavaarena_lucy.lua, prefabs/lavaarena.lua, prefablist.lua, entityscript.lua, actions.lua, stategraphs/SGwilson.lua, tuning.lua, prefabs/wilson.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, languages/chinese_s.po, prefabs/blowdart.lua, components/combat.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉吹箭、熔化吹箭与炉火晶石

## 快速判断

- 吹箭（`blowdart_lava`）和熔化吹箭（`blowdart_lava2`）各配普通和另一种弹体；炉火晶石（`lavaarena_firebomb`）另有联网投射代理和三种表现。选瞄准样式时先比较长条、长条多线和小型地面盘。[[reference/prefabs/reticuleaoe|瞄准圈工厂]]
- 公开的玩家状态图能证实何时提交吹箭和投掷动作。吹箭的第二段音效、晶石的爆炸与火花分别涉及不同入口，需独立追查生成和命中。[吹箭时序](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18306-L18365) [晶石依赖](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L17-L31)
- 公开工厂可复用预瞄和表现分工。物品的服务端组件、弹道与命中回调由缺失的活动后置决定。[[reference/prefabs/event-dependencies#旧模式入口与世界选择|熔炉模式入口]] [活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

三个文件均在 `PREFABFILES`。物品公共段设置库存物理、动画和 `aoetargeting`，三个后置都在 `SetPristine` 后仅由主模拟调用。[加载表](../../../raw/current/scripts/prefablist.lua#L145-L146) [晶石加载](../../../raw/current/scripts/prefablist.lua#L645)

| 注册名 | 公共构造与主模拟入口 |
|---|---|
| `blowdart_lava` | `fn` 设置 `blowdart`、`aoeblowdart_long`、`sharp`、`weapon`、`rechargeable`；用 `reticulelongmulti`／`reticulelongmultiping`，再调用活动 `blowdart_postinit`。[构造](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L59-L103) [注册](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L193) |
| `blowdart_lava_projectile` | `commonprojectilefn(false)`，循环 `attack_3`。联网主体在库存物理后移除碰撞体，非专用端更新本地尾迹，主模拟调用 `projectile_postinit(inst, false)`。[构造](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L146-L186) [注册](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L194) |
| `blowdart_lava_projectile_alt` | `commonprojectilefn(true)`，额外建 `_fade` 的 `net_tinybyte` 并把 `true` 传给活动后置。[分支](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L166-L182) [工厂与注册](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L189-L195) |
| `blowdart_lava2` | `fn` 设置 `blowdart`、`sharp`、`weapon`、`rechargeable`；用 `reticulelong`／`reticulelongping`，再调用本文件对应的活动 `blowdart_postinit`。[构造](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L64-L107) [注册](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L220) |
| `blowdart_lava2_projectile` | `commonprojectilefn("attack_4", "", false)`，移除碰撞体，初始细尾迹计数 2–4，主模拟将 `false` 传给本文件对应的活动 `projectile_postinit`；声明穿刺火花依赖。[构造](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L172-L214) [依赖](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L20-L23) [注册](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L221) |
| `blowdart_lava2_projectile_explosive` | 大号 `attack_4_large`，细尾迹计数 3–5，`_large` 尾迹后缀、`_fade` netvar 和活动后置的 `true`；声明 `explosivehit` 依赖。[变体](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L192-L207) [工厂与注册](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L216-L222) [依赖](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L25-L28) |
| `lavaarena_firebomb` | `fn` 设置 `throw_line`、`weapon`、`rechargeable`，用小型地面盘；主模拟调用 `firebomb_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L48-L85) [注册](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L251) |
| `lavaarena_firebomb_projectile` | `projectilefn` 创建联网弹体、组 `ITEMS`、掩码 `GROUND`、胶囊 `.2/.2`，公共段有 `projectile` 和 `complexprojectile` 标签；主模拟进 `projectile_postinit`。[工厂](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L115-L155) [注册](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L252) |
| `lavaarena_firebomb_explosion` | `explosionfn` 播放联网 `used` 动画，有 SoundEmitter，交 `explosion_postinit`。[工厂](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L160-L186) [注册](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L253) |
| `lavaarena_firebomb_proc_fx` | `procfxfn` 播放联网 `hitfx` 动画，有 SoundEmitter，交 `procfx_postinit`。[工厂](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L189-L215) [注册](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L254) |
| `lavaarena_firebomb_sparks` | `sparksfn` 用 `sparks_molotov` 循环播放 `1`；主模拟设为不持久化并暴露 `SetSparkLevel`，将值夹到 1–3 后转成动画名。[工厂与方法](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L218-L248) [注册](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L255) |

三件物品按注册名取 `STRINGS.NAMES` 简中译名。没有法术书名称覆盖时，`CASTAOE` 以注册名大写取对应动作文本，依次为「齐射」「火球」「炉火炸弹」。[实体名称](../../../raw/current/scripts/entityscript.lua#L840-L849) [吹箭名](../../../raw/current/scripts/languages/chinese_s.po#L342240-L342247) [晶石名](../../../raw/current/scripts/languages/chinese_s.po#L347325-L347327) [动作键](../../../raw/current/scripts/actions.lua#L4535-L4541) [吹箭动作](../../../raw/current/scripts/languages/chinese_s.po#L385-L392) [晶石动作](../../../raw/current/scripts/languages/chinese_s.po#L425-L427)

## 关联机制导航

### 预瞄与动作提交

- 两种吹箭的 `aoetargeting` 禁骑乘，设置 `alwaysvalid`；前向预瞄 6.5，鼠标点按方向折算为同长度。炉火晶石禁骑乘，前向预瞄从 5 到 0 每次减 .25 找可通行且未阻挡的点。默认预瞄的长度、动作允许距离、实际伤害范围各有自己的计算入口。[[reference/prefabs/lavaarena-staffs-and-projectiles#公用施法门禁|公用施法门禁]] [吹箭预瞄](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L29-L43) [熔化吹箭预瞄](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L34-L48) [晶石预瞄](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L33-L45) [晶石瞄准组件](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L69-L77)
- `CASTAOE` 已进入玩家状态图时，`blowdart` 走 `blowdart_special`，公共的 `projectiledelay = 4 * FRAMES` 把缓冲动作提交从 14 帧分支前移到按 `10 * FRAMES` 倒计时的更新分支，提交后解除 `nointerrupt`。吹箭独有的 `aoeblowdart_long` 选择较长动画及 29 帧超时，并于第 20 帧播第二次吹射音；另一支超时为 22 帧。普攻单独走 `blowdart`，连发与首发分别从 9 和 14 帧减去相同延迟。[动作分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1322-L1337) [武器延迟](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L25) [熔化吹箭延迟](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L30) [特殊状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18306-L18378) [普攻分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1410-L1418) [普攻时序](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10480-L10523)
- 炉火晶石与 [[reference/prefabs/lavaarena-melee-weapons#格挡与投掷|暴怒的露西]] 都带 `throw_line` 标签，共用同名投掷状态。手持物未提供有效提前量时，第 7 帧解除 `nointerrupt` 并提交动作；活动后置若提供 `projectiledelay`，状态还支持提前提交。已有落点 FX 且动作成功时，解除当前状态对 FX 的监听并安排 1.05 秒后 `KillFX` 或移除；未转移的有效 FX 在退场时清理。晶石的公开依赖表列出 `reticuleaoesmallhostiletarget`，实际生成要求 `aoetargeting` 配置目标 FX。两个物品各自的实际发射和施效仍需查活动后置。[晶石依赖](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L17-L25) [晶石标签与瞄准](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L61-L85) [露西标签](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L75-L77) [状态分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1330-L1335) [投掷与清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18904-L18979)

### 弹体表现与清理

- 两份吹箭弹体在非专用端跟随可见弹体造本地尾迹，尾迹各自监听 `animover` 移除。有 `_fade` 的变体会按 `(5 - _fade + 1) / 5` 调整尾迹动画进度，结果不大于 0 时跳过；熔化吹箭的细尾迹计数随成功创建递减。公开代码可见淡出读取和效果自删，弹体自身的寿命、`_fade` 写入、扩散或爆炸结算由活动接线决定。[吹箭尾迹](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L110-L144) [熔化吹箭尾迹](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L114-L170)
- 晶石弹体在非专用端创建本地 `spin_loop` 并挂到联网代理，非主模拟监听 `directiondirty` 更新动画旋转。活动后置负责何时为 `direction` 写值以及撞地后的行为；本地动画没有独立 Lua 移除逻辑，父实体移除时的原生行为未核验。[本地动画与同步](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L90-L155)
- 两种吹箭声明 [[reference/prefabs/weaponsparks|武器火花]]，大号熔化弹体另声明 `explosivehit`；晶石弹体依赖爆炸和 [[reference/prefabs/fire|firehit]]。从本段公共工厂可以定位表现和活动回调，具体哪次命中生成何种 FX、火花主体何时移除待核。[吹箭依赖](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L12-L23) [熔化吹箭依赖](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L12-L28) [晶石弹体依赖](../../../raw/current/scripts/prefabs/lavaarena_firebomb.lua#L27-L31)

## 常见陷阱与限制

- 熔炉的 `blowdart_lava` 与生存模式的 `blowdart_pipe` 在简中都叫「吹箭」。生存吹箭在同一实体上挂 `weapon` 和 `projectile`，普通攻击把掉落分支返回的吹箭物品直接投向目标。熔炉的 `blowdart_lava` 另有普通和 `alt` 两种弹体注册，`blowdart_lava2` 另有普通和 `explosive` 两种，实际发射由活动后置接线。[[reference/prefabs/ranged-weapons#注册与构造|生存吹箭]] [同名译文](../../../raw/current/scripts/languages/chinese_s.po#L342240-L342252) [生存吹箭工厂](../../../raw/current/scripts/prefabs/blowdart.lua#L235-L250) [生存公共组件](../../../raw/current/scripts/prefabs/blowdart.lua#L89-L96) [脱手发射](../../../raw/current/scripts/components/combat.lua#L1168-L1175) [基础吹箭弹体注册](../../../raw/current/scripts/prefabs/blowdart_lava.lua#L193-L195) [熔化吹箭弹体注册](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L220-L222)
- 熔炉世界声明两种吹箭和炉火晶石；同版开局表含基础吹箭。以威尔逊为例，角色按服务器模式选表，新生成玩家的公共发放函数有库存槽时生成入包，无库存槽时尝试装备并移除未持有项。熔化吹箭和炉火晶石的波次掉落接线未见于这些公共入口。[世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L41-L49) [炉火晶石依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L73-L77) [开局表](../../../raw/current/scripts/tuning.lua#L3483-L3496) [模式表映射](../../../raw/current/scripts/prefabs/wilson.lua#L23-L27) [模式选择](../../../raw/current/scripts/prefabs/wilson.lua#L146) [出生入口](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1481) [发放分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L889)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）覆盖 11 项注册、译名与两种同名吹箭的区别、生存吹箭脱手发射、预瞄和动作提交、公开的同步及清理、开局发放入口。
- 未覆盖活动后置的装备、弹体与目标筛选、伤害、冷却、掉落、移除，以及碰撞和父挂清理的引擎执行。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
