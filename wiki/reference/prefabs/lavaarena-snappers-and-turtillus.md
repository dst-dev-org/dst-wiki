---
title: "熔炉鳄鱼指挥官与坦克龟"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对鳄鱼指挥官、坦克龟和喷吐特效的公共工厂，定位鳄鱼指挥官的黏液弹体依赖及活动后置边界。"
aliases: ["snapper", "turtillus", "goo_spit_fx", "鳄鱼指挥官", "坦克龟", "鳄鱼指挥官喷吐特效", "鳄鱼指挥官的黏液弹体依赖"]
tags: [prefab, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_snapper.lua", "prefabs/lavaarena_turtillus.lua", "prefabs/lavaarena.lua", "prefabs/fireball_projectile.lua", "components/lavaarenamobtracker.lua", "standardcomponents.lua", "prefablist.lua", "entityscript.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉鳄鱼指挥官与坦克龟

## 快速判断

- `snapper` 鳄鱼指挥官和 `turtillus` 坦克龟是熔炉战斗单位，公共构造负责外形、物理与怪物跟踪。鳄鱼指挥官同厂另注册初始隐藏的 `goo_spit_fx`，并声明依赖独立文件中的 `gooball_projectile`。两种注册是喷吐表现和弹体的不同入口。[鳄鱼注册](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L98-L99) [依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L20) [弹体注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L225)
- 查喷吐 FX 显示、弹体发射和坦克龟的攻击切换时，继续查表中的各自主模拟活动后置。这一版公共快照缺 `lavaarena_event_server/`，可查到接线参数与构造条件，实际攻击仍需活动侧证据。旧模式入口见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

`PREFABFILES` 加载 `lavaarena_snapper` 与 `lavaarena_turtillus`，熔炉世界工厂的预载依赖另列两种战斗单位 `snapper` 与 `turtillus`。喷吐 FX `goo_spit_fx` 由鳄鱼文件返回，并列在鳄鱼本体的依赖表。[文件清单](../../../raw/current/scripts/prefablist.lua#L659-L662) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L28-L36) [世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [喷吐依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L17) [喷吐注册](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L99)

两战斗单位均添加 Transform、AnimState、SoundEmitter、DynamicShadow、Network，调用角色物理 helper，循环 `idle_loop`，预挂 `fossilized` 覆盖 build 及 `LA_mob`、`monster`、`hostile`、`fossilizable` 标签。两单位的简中名按 `STRINGS.NAMES.SNAPPER`、`STRINGS.NAMES.TURTILLUS` 核对。`goo_spit_fx` 未找到对应的 `STRINGS.NAMES` 专名，文中用注册名定位，表内喷吐表现描述取自工厂与本体的依赖关系。[角色物理](../../../raw/current/scripts/standardcomponents.lua#L411-L429) [名称定义](../../../raw/current/scripts/strings.lua#L2896-L2897) [鳄鱼译名](../../../raw/current/scripts/languages/chinese_s.po#L352495-L352497) [龟译名](../../../raw/current/scripts/languages/chinese_s.po#L353910-L353912)

| 注册名／工厂 | 专属构造、端分界与证据 |
|---|---|
| `snapper` → `fn` | 鳄鱼指挥官。四向，角色物理的质量／胶囊半径参数 `100 / 0.75`，使用 `snapper` bank 及 `lavaarena_snapper_basic` build。`SetPristine` 后主模拟调 `snapper_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L25-L47) [分界与后置](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L57-L63) [注册](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L98) |
| `goo_spit_fx` → `fxfn` | 喷吐表现的联网实体。两向、绿色 `gooball_fx`，带 `FX`、`NOCLICK`，构造时 `Hide()`。主模拟调 `goospit_postinit`，动画、显示及清理时点留待活动侧核验。[工厂](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L68-L93) [注册](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L99) |
| `turtillus` → `fn` | 坦克龟。六向、缩放 `0.8`，角色物理参数 `150 / 0.8`（显式物理半径覆盖），使用 `turtillus` bank 及 `lavaarena_turtillus_basic` build。`SetPristine` 后主模拟调 `master_postinit`。[构造](../../../raw/current/scripts/prefabs/lavaarena_turtillus.lua#L17-L41) [分界与后置](../../../raw/current/scripts/prefabs/lavaarena_turtillus.lua#L51-L57) [注册](../../../raw/current/scripts/prefabs/lavaarena_turtillus.lua#L62) |

## 关联机制导航

| 类型／对象 | 公共接线、消费者与边界 |
|---|---|
| 世界组件 `lavaarenamobtracker` | 两个战斗工厂在 `SetPristine` 前检查组件并登记，组件在单位 `onremove` 时移出集合。[世界挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [鳄鱼登记](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L51-L63) [龟登记](../../../raw/current/scripts/prefabs/lavaarena_turtillus.lua#L45-L57) [回收](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22) [[reference/components/lavaarenamobtracker#关键接口]] |
| 公共化石化与出场特效 | 两者的依赖表都列出[[reference/prefabs/fossilized_break_fx#注册与构造|公共化石化特效]]和小型[[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|出场特效]]。公共化石化专题的审阅版次为 `26335394`，本页的依赖按 `26797476` 核对。生成条件要从活动调用验证。[鳄鱼依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L20) [龟依赖](../../../raw/current/scripts/prefabs/lavaarena_turtillus.lua#L7-L11) |
| `gooball_projectile`、`gooball_hit_fx` | 鳄鱼依赖 `gooball_projectile`。该弹体调用活动 `projectile_postinit` 时传入参数 `20` 与命中 FX 名 `gooball_hit_fx`。两项的工厂、尾迹和注册归 [[reference/prefabs/lavaarena-staffs-and-projectiles#熔炉共用弹体与尾迹|熔炉法杖与弹体]]，实际发射、碰撞、伤害及命中特效生成需查活动后置。[鳄鱼依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L16) [后置入参](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L116-L122) [两项注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L225-L228) |
| `goo_spit_fx` 与伤害战旗 | 鳄鱼依赖本页的 `goo_spit_fx` 和 [[reference/prefabs/lavaarena-battlestandards#注册与构造|伤害战旗 `lavaarena_battlestandard_damager`]]。依赖声明提供加载范围，实际吐出表现与战旗生成仍待同版活动调用。[依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L16-L19) [喷吐表现后置](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L87-L93) |

## 常见陷阱与限制

- `goo_spit_fx` 同时具备 `gooball_fx` 动画资源和本体加载依赖。查喷吐攻击时，按触发目的分别看 `goospit_postinit`、`snapper_postinit` 和弹体的 `projectile_postinit`。[[reference/prefabs/lavaarena-peghook#弹体发射与命中|酸蚀蝎页的武器与弹体公共分流]]可用于检查实际组件接线。酸蚀蝎与鳄鱼这两处弹体构造拥有独立注册与活动后置。[鳄鱼依赖及后置](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L20) [弹体后置](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L116-L122)

## 验证记录

- 源码审阅（2026-11-28，Steam build `26797476`）覆盖三个注册、两种单位的工厂与跟踪接线、喷吐 FX 的初态、黏液弹体的工厂参数及依赖。
- 公共 `scripts` 的注册、生成调用及 SG／Brain 词根检索未闭合波次刷新、喷吐、坦克龟技能、伤害与掉落。对应 `lavaarena_event_server/` 实现缺失。动画包内容及帧长未核，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
