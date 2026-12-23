---
title: "熔炉地刺与流星表现"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "9 项注册。对照大熔炉猪战士依赖的地刺变体、地狱魔杖依赖的流星和溅射主体、地面投影与命中 FX。实际生成、伤害和清理需活动后置。"
aliases: [lavaarena_groundlift, lavaarena_groundliftembers, lavaarena_groundliftempty, lavaarena_groundliftrocks, lavaarena_groundliftwarning, lavaarena_meteor, lavaarena_meteor_splash, lavaarena_meteor_splashbase, lavaarena_meteor_splashhit, 熔炉地刺, 地刺预警, 流星, 流星溅射, 流星地面投影]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: [prefabs/lavaarena_groundlifts.lua, prefabs/lavaarena_meteor.lua, prefabs/lavaarena_boarrior.lua, prefabs/fireballstaff.lua, prefablist.lua, entityscript.lua, components/parryweapon.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉地刺与流星表现

## 快速判断

- 地刺五项共用最初隐藏的联网工厂，以参数选择动画、隐藏符号和声音发射器。流星（`lavaarena_meteor`）族分坠落主体、溅射、地面投影与命中表现。[地刺工厂](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L6-L59) [流星工厂](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L22-L47) [流星注册](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L134-L137)
- 查格挡时关注 `groundspike` 标签。若地刺被作为攻击者传入通用格挡组件，`TryParry` 会拒绝格挡。[标签](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L29-L39) [格挡判定](../../../raw/current/scripts/components/parryweapon.lua#L39-L42)
- 查实际出现、施伤和结束时机，需活动服务端。公开片段能区分表现段、依赖声明和活动接线入口。[[reference/prefabs/event-dependencies#旧模式入口与世界选择|熔炉模式入口]] [活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

两份文件列入 `PREFABFILES`。五种地刺从 `MakeGroundLift` 返回，公共构造先隐藏，设置 `notarget`、`hostile`、`groundspike`、`object`、`stone`；有动画时用 `lavaarena_boarrior_fx`，否则加 `CLASSIFIED`。端分界后主模拟调用 `master_postinit(inst, radius, hasanim, hassound)`。[加载](../../../raw/current/scripts/prefablist.lua#L648-L652) [公共工厂](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L6-L52)

| 注册名 | 公共构造差异与活动后置 |
|---|---|
| `lavaarena_groundlift` | 参数 `.7, true, false`，隐藏 `embers`。[注册](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L55) |
| `lavaarena_groundliftembers` | 参数 `.7, true, false`，未传隐藏符号表。[注册](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L56) |
| `lavaarena_groundliftrocks` | 参数 `.7, true, false`，隐藏 `embers` 和 `splash`。[注册](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L57) |
| `lavaarena_groundliftwarning` | 参数 `.7, false, false`，无 AnimState 或 SoundEmitter。[注册](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L58) |
| `lavaarena_groundliftempty` | 参数 `1, false, true`，无 AnimState，建 SoundEmitter。[注册](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L59) |
| `lavaarena_meteor` | `fn` 联网播放 `lavaarena_firestaff_meteor` 的 `crash`，带 `notarget`，交活动 `meteor_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L22-L47) [注册](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L134) |
| `lavaarena_meteor_splash` | `splashfn` 联网播放 `lavaarena_fire_fx` 的 `firestaff_ult`，建 SoundEmitter，交 `splash_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L49-L75) [注册](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L135) |
| `lavaarena_meteor_splashbase` | `splashbasefn` 联网播放 `firestaff_ult_projection`，地面背景层、排序 3。主模拟设置不持久化，公开工厂没有独立自删计时器。[构造](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L77-L104) [注册](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L136) |
| `lavaarena_meteor_splashhit` | `splashhitfn` 联网播放 `firestaff_ult_hit`，动画缩放 .5，交 `splashhit_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L106-L132) [注册](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L137) |

五项地刺把显示名覆盖键设为 `boarrior`，对应简中「大熔炉猪战士」；流星实体用 `STRINGS.NAMES.LAVAARENA_METEOR`，对应「流星」。[地刺覆盖](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L29-L39) [显示取名](../../../raw/current/scripts/entityscript.lua#L687-L691) [注册名及覆盖](../../../raw/current/scripts/entityscript.lua#L840-L849) [猪战士译名](../../../raw/current/scripts/languages/chinese_s.po#L342335-L342337) [流星译名](../../../raw/current/scripts/languages/chinese_s.po#L347360-L347362)

## 关联机制导航

| 对象 | 公开接线与边界 |
|---|---|
| 大熔炉猪战士 | `boarrior` 工厂声明五种地刺依赖。地刺的半径参数、动画和声音能力传入后置；实际攻击选用何种变体、何时显示或移除待活动源码。[[reference/prefabs/lavaarena-boar-army|熔炉猪族]] [猪战士依赖](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L11-L18) [参数传递](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L41-L49) |
| 格挡组件 | `TryParry` 先拒绝带 `groundspike` 的攻击者，再走角度判定。地刺作为攻击者是否进入该链，仍需核对活动后置。[[reference/prefabs/lavaarena-melee-weapons#格挡与投掷|熔炉格挡入口]] [判定](../../../raw/current/scripts/components/parryweapon.lua#L39-L60) |
| 地狱魔杖、流星与溅射 | 地狱魔杖声明流星，流星声明溅射，溅射声明地面投影和命中表现。公共列表能定位三层工厂；实际生成、父挂、声音播放与移除要找活动回调。[[reference/prefabs/lavaarena-staffs-and-projectiles|熔炉法杖]] [法杖依赖](../../../raw/current/scripts/prefabs/fireballstaff.lua#L13-L21) [流星依赖](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L11-L20) |

## 常见陷阱与限制

- 地刺的 `.7`／`1` 是传入活动工厂的 `radius`。命中半径、筛选和结算必须追到后置消费才能确定。流星投影的 `persists = false` 只表明不持久化；实际移除者和与溅射之间的关系仍待核验。[地刺参数](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L47-L59) [投影结尾](../../../raw/current/scripts/prefabs/lavaarena_meteor.lua#L95-L104)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 9 项注册、显示名、公共表现、依赖和格挡组件的标签分支。
- 未覆盖活动代码的生成、命中、伤害、持续、父挂与清理，也未核验原生动画生命周期。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
