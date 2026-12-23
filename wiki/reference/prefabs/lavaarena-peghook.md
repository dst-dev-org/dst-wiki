---
title: "熔炉酸蚀蝎与酸液（peghook）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对酸蚀蝎、酸液弹体及三个演出特效的公共工厂，定位酸蚀蝎酸液的父实体事件与生命状态、画面叠层消费者。"
aliases: ["peghook", "peghook_projectile", "peghook_spitfx", "peghook_hitfx", "peghook_splashfx", "peghook_dot", "酸蚀蝎", "酸蚀蝎酸液", "熔炉酸蚀提示", "酸蚀蝎弹体"]
tags: [prefab, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_peghook.lua", "prefabs/lavaarena.lua", "prefabs/player_common.lua", "components/lavaarenamobtracker.lua", "components/combat.lua", "components/weapon.lua", "components/complexprojectile.lua", "components/healthsyncer.lua", "components/pethealthbar.lua", "widgets/controls.lua", "widgets/statusdisplays_lavaarena.lua", "widgets/healthbadge.lua", "widgets/teamstatusbars.lua", "widgets/teammatehealthbadge.lua", "widgets/fumeover.lua", "screens/playerhud.lua", "standardcomponents.lua", "prefablist.lua", "entityscript.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉酸蚀蝎与酸液（peghook）

## 快速判断

- `peghook` 是战斗单位酸蚀蝎。同文件还注册酸液弹体、三个演出 FX 和酸蚀蝎酸液 `peghook_dot`。追查健康趋势与画面提示时，从酸液派往父实体的 `startcorrosivedebuff` 入手。[注册表](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L313-L318) [酸蚀事件](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L283-L300)
- 三种演出 FX 中，吐出特效与溅落特效自带公共清理。主模拟在吐出特效的 `animover` 时移除实体，溅落特效则按当前动画长加两帧安排移除。命中特效的公共工厂交给 `hitfx_postinit`，清理由谁负责仍需查活动脚本。[吐出](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L194-L212) [溅落](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L256-L276) [命中特效](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L219-L242)
- 本体、弹体、命中特效和酸液在主模拟委派不同活动后置。当前快照缺对应活动脚本，发射和命中判定、酸液附着与结算需另核。活动入口见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[路径拼接](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

`PREFABFILES` 加载 `lavaarena_peghook`。熔炉世界工厂另将本体 `peghook` 列为预载依赖。弹体、酸液和三种演出 FX 由同文件返回，预载关系见下文各自的依赖表。[文件入口](../../../raw/current/scripts/prefablist.lua#L654) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L28-L36) [世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [注册表](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L313-L318)

下表各工厂都有网络实体和 `SetPristine` 分界，主模拟负责表中列出的后置或清理。简中专名来自 `STRINGS.NAMES.PEGHOOK` 和 `STRINGS.NAMES.PEGHOOK_DOT`。其余四项未找到对应的 `STRINGS.NAMES` 专名，文中用注册名定位，表内用途取自各工厂。弹体另设 `peghook` 为显示名覆盖键。[名称定义](../../../raw/current/scripts/strings.lua#L2888-L2900) [两条译名](../../../raw/current/scripts/languages/chinese_s.po#L349545-L349552) [弹体覆盖](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L168)

| 注册名与工厂 | 公共壳、端分界及关联 |
|---|---|
| `peghook` → `fn` | 酸蚀蝎。六向、缩放 `0.9`，角色物理的质量／胶囊半径参数 `150 / 0.8`，初始循环 `idle_loop`，预挂 `fossilized` 覆盖 build 及 `fossilizable`、`LA_mob`、`monster`、`hostile` 标签。世界有 tracker 就先登记，主模拟才调用 `peghook_postinit`。[外壳](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L41-L64) [分界](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L68-L80) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L313) |
| `peghook_projectile` → `projectilefn` | 绿色 `gooball_fx` 弹体的公共壳。质量 `1`、无摩擦与阻尼，碰撞组 `CHARACTERS`、掩码 `WORLD`、胶囊参数 `0.2, 0.2`；初始隐藏。预置 `weapon`、`projectile`、`complexprojectile`、`NOCLICK` 标签，在非专用服调度本地尾迹，主模拟调用 `projectile_postinit`。[公共构造](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L137-L172) [后置](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L174-L180) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L314) |
| `peghook_spitfx` → `spitfxfn` | 两向，绿色 `gooball_fx` 的 `smallblast`。主模拟 `persists = false`，监听 `animover` 后移除。[工厂](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L187-L212) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L315) |
| `peghook_hitfx` → `hitfxfn` | 绿色 `gooball_fx` 的 `blast`，有 SoundEmitter。主模拟调用 `hitfx_postinit`。公共构造仅提供该动画和后置入口，具体音效、产生物及清理仍需回源活动侧。[工厂](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L219-L242) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L316) |
| `peghook_splashfx` → `splashfxfn` | `lavaarena_hits_splash` 的绿色 `aoe_hit`，以贴地背景层播放，缩放 `0.54`。主模拟 `persists = false`，按当前动画长加 `2 * FRAMES` 调度移除。[工厂](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L249-L276) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L317) |
| `peghook_dot` → `dotfn` | 酸蚀蝎酸液。`CLASSIFIED` 网络实体，在端分界前调度一次零延时回调，主模拟另调用 `dot_postinit`。[工厂与回调](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L283-L306) [注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L318) |

## 关联机制导航

### 弹体、发射与命中

- 酸蚀蝎的依赖表含 `peghook_projectile`、`peghook_spitfx`、[[reference/prefabs/fossilized_break_fx#注册与构造|公共化石化特效]]及中型[[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|出场特效]]。公共化石化专题的审阅版次为 `26335394`，本页的依赖按 `26797476` 核对。弹体声明依赖 `peghook_hitfx` 和 `peghook_dot`，命中特效声明依赖 `peghook_splashfx` 和 [[reference/prefabs/goosplash#生成缺口与依赖|goosplash]]。这些列表给出预载关系，生成、伤害和清理分别由实际调用决定。[三张依赖表](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L17-L36)
- 弹体的零间隔定时任务只在非专用服设置。每次更新先让已有尾迹面向弹体位置，`entity:IsVisible()` 为真时才创建新的非联网 `disappear` 尾迹，并为记录表登记回收监听。尾迹自己在 `animover` 移除。弹体公共壳先 `Hide()`，显示时机在活动后置链中待核。[尾迹工厂与回收](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L87-L130) [隐藏与调度](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L161-L172)
- 公共战斗链可用来检查活动侧接线。对于通过 `weapon:CanRangedAttack()` 且无传入弹体的普通远程发射分支，`combat:DoAttack` 调 `weapon:LaunchProjectile` 后返回。`weapon` 按所配注册名生成实物，再按**组件**分流到 `projectile:Throw` 或 `complexprojectile:Launch`。后者在公共更新的落地分支可调用 `Hit()`，`Hit` 停止运动与更新，随后只在配置了 `onhitfn` 时回调。本弹体公共构造仅预置标签，组件挂载、发射者及 `onhitfn` 属待核接线。[攻击分支](../../../raw/current/scripts/components/combat.lua#L1168-L1188) [武器分流](../../../raw/current/scripts/components/weapon.lua#L123-L155) [落地、停止与回调](../../../raw/current/scripts/components/complexprojectile.lua#L183-L208) [[reference/components/weapon#关键接口]] [[reference/components/complexprojectile#关键接口]]
- `SetPrefabNameOverride("peghook")` 只写弹体的 `nameoverride`，保留 `peghook_projectile` 注册身份。公共 `GetBasicDisplayName` 会读这个覆盖。公共 combat 结算也会在选出的伤害来源对象带此字段时优先用它作为 `health:DoDelta` 的归因键。活动酸液攻击是否用该弹体作来源，仍需核对命中回调。[弹体设置](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L168) [名称覆写](../../../raw/current/scripts/entityscript.lua#L846-L849) [显示名称](../../../raw/current/scripts/entityscript.lua#L687-L691) [条件归因](../../../raw/current/scripts/components/combat.lua#L669-L678)

### 酸蚀通知与消费者

- `DoT_OnInit` 运行时才取 `inst.entity:GetParent()`。当时有父实体才向它推 `startcorrosivedebuff`，参数是酸液实体本身。`dotfn` 公共段只调度一次，无补发或重试分支。实际由谁设父、何时附着、何时移除，由活动脚本决定。[读取父实体和调度](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L283-L306)
- **自身血条。** 熔炉 `Controls` 创建 `Lavaarena_StatusDisplays`，其中的 `HealthBadge` 在本机玩家收到事件时，按酸液实体登记并监听其 `onremove`。只要集合非空，血条正在更新且服务器未暂停，就将其计为下降趋势并播放下降箭头。[模式分支](../../../raw/current/scripts/widgets/controls.lua#L201-L205) [自身血条](../../../raw/current/scripts/widgets/statusdisplays_lavaarena.lua#L37-L44) [事件及清理](../../../raw/current/scripts/widgets/healthbadge.lua#L82-L91) [更新与箭头](../../../raw/current/scripts/widgets/healthbadge.lua#L384-L422)
- **队友血条。** 熔炉 `Controls` 创建 `TeamStatusBars`，后者为其他玩家绑定 `TeammateHealthBadge`。熔炉玩家挂载的 `healthsyncer` 在主模拟记录酸液并监听其移除，集合非空时可把同步状态设为下降。状态变更推送 `clienthealthstatusdirty`，队友血条收事件后调用 `GetOverTime()`，值为负时使用下降箭头动画。[模式分支](../../../raw/current/scripts/widgets/controls.lua#L201-L205) [队友绑定](../../../raw/current/scripts/widgets/teamstatusbars.lua#L19-L43) [熔炉玩家挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2530-L2532) [监听与清理](../../../raw/current/scripts/components/healthsyncer.lua#L28-L40) [状态通知](../../../raw/current/scripts/components/healthsyncer.lua#L1-L2) [状态读取与写入](../../../raw/current/scripts/components/healthsyncer.lua#L71-L121) [界面订阅](../../../raw/current/scripts/widgets/teammatehealthbadge.lua#L61-L71) [箭头回调](../../../raw/current/scripts/widgets/teammatehealthbadge.lua#L108-L116) [[reference/components/healthsyncer#关键接口]]
- **其他公共消费者。** HUD 的 `FumeOver` 收到本机玩家的酸蚀事件后启用 `over` 并停用 `top` 层，酸液移除时更新叠层。宠物健康条在实际绑定宠物时监听该宠物的酸蚀事件，供状态趋势消费。[FumeOver 挂载](../../../raw/current/scripts/screens/playerhud.lua#L202) [叠层订阅](../../../raw/current/scripts/widgets/fumeover.lua#L116-L133) [宠物订阅](../../../raw/current/scripts/components/pethealthbar.lua#L295-L301) [宠物趋势](../../../raw/current/scripts/components/pethealthbar.lua#L314-L318)
- 世界公共初始化添加 `lavaarenamobtracker`，酸蚀蝎的工厂在端分界前查组件并登记，登记项在实体移除时回收。活动后置中的战斗组件与技能脚本要另外核对。[世界挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [本体登记](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L68-L80) [跟踪与回收](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22) [物理 helper](../../../raw/current/scripts/standardcomponents.lua#L411-L429)

## 常见陷阱与限制

- 查酸伤时先确认 `dot_postinit` 及实际命中回调。公共的 `startcorrosivedebuff` 在父实体上通知状态消费者，此事件段只负责通知。持续伤害值、间隔、叠加、清理和命中对象的证据需要 `lavaarena_event_server/prefabs/lavaarena_peghook`。[公共通知与后置](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L283-L306)
- 查绿色黏液弹体时先确认注册名。`gooball_projectile` 与 `gooball_hit_fx` 的工厂见 [[reference/prefabs/lavaarena-staffs-and-projectiles#注册与构造|熔炉法杖与弹体]]。鳄鱼指挥官的加载关系及喷吐特效 `goo_spit_fx` 见 [[reference/prefabs/lavaarena-snappers-and-turtillus#关联机制导航|熔炉鳄鱼指挥官与坦克龟]]。本页酸蚀蝎声明依赖同厂的 `peghook_projectile`。[酸蚀蝎依赖](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L17-L23) [酸蚀蝎弹体注册](../../../raw/current/scripts/prefabs/lavaarena_peghook.lua#L314)

## 验证记录

- 源码审阅（2026-11-28，Steam build `26797476`）覆盖六个注册、公共弹体与两种 FX 清理、名字覆盖、父实体通知及其公开消费者。
- 按注册名、事件及 SG／Brain 词根检索公共 `scripts`。本快照缺活动服务端实现，刷怪、发射、命中、酸液附着及实际结算未核。动画包内容及帧长未核，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
