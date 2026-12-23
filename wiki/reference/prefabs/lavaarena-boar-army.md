---
title: "熔炉战猪、大熔炉猪战士、地狱独眼巨猪与普格纳"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对战猪、大熔炉猪战士和地狱独眼巨猪的公共构造、巨猪的增益表现与镜头回调，以及场地角色战斗大师普格纳的报幕面板。"
aliases: ["boaron", "boarrior", "beetletaur", "lavaarena_boarlord", "战猪", "大熔炉猪战士", "地狱独眼巨猪", "战斗大师普格纳", "熔炉报幕", "独眼巨猪镜头"]
tags: [prefab, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_boaron.lua", "prefabs/lavaarena_boarrior.lua", "prefabs/lavaarena_beetletaur.lua", "prefabs/lavaarena_boarlord.lua", "prefabs/lavaarena.lua", "prefabs/lavaarena_battlestandard.lua", "prefabs/lavaarena_groundlifts.lua", "components/lavaarenamobtracker.lua", "components/talker.lua", "components/focalpoint.lua", "components/savedrotation.lua", "standardcomponents.lua", "constants.lua", "map/startlocations.lua", "map/storygen.lua", "map/layouts.lua", "map/static_layouts/events/lava_arena.lua", "map/static_layout.lua", "map/object_layout.lua", "map/graphnode.lua", "map/forest_map.lua", "gamelogic.lua", "mainfunctions.lua", "screens/playerhud.lua", "prefablist.lua", "entityscript.lua", "scheduler.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉战猪、大熔炉猪战士、地狱独眼巨猪与普格纳

## 快速判断

- 战猪、大熔炉猪战士和地狱独眼巨猪是战斗单位，共用熔炉世界的怪物登记方式。查构造参数见[注册与构造](#注册与构造)，查波次的公共入口见 [[reference/prefabs/lavaarena-wave-stages|熔炉波次阶段与熔炉传送门]]。
- 战斗大师普格纳是场地放置的报幕角色。其 `talker` 将消息交给本机 HUD。地狱独眼巨猪的公共脚本另有增益脉冲、碎裂、镜头与献花表现的接收端。具体入口见[普格纳的放置与报幕](#普格纳的放置与报幕)及[地狱独眼巨猪的本地表现](#地狱独眼巨猪的本地表现)。
- 本版公共脚本在 `SetPristine` 后由主模拟调用活动包的 `master_postinit`。该路径在快照中缺失，攻击状态、Brain、技能数值、波次与掉落留待同版活动包取证。模式入口见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[活动载入器](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

四个加载文件列于 `PREFABFILES`。熔炉世界工厂的预载依赖另列 `lavaarena_boarlord` 及九个战斗单位注册，包括本页的 `boaron`、`boarrior` 与 `beetletaur`。[文件清单](../../../raw/current/scripts/prefablist.lua#L634-L639) [普格纳预载](../../../raw/current/scripts/prefabs/lavaarena.lua#L10) [战斗单位预载](../../../raw/current/scripts/prefabs/lavaarena.lua#L28-L36) [世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158)

表中斜线分隔 `MakeCharacterPhysics` 的质量与胶囊半径，helper 在实体上组装角色物理。三个战斗单位同时具备 `LA_mob`、`monster`、`hostile` 与预置的 `fossilizable` 标签，并预挂 `fossilized` 动画覆盖 build。[角色物理](../../../raw/current/scripts/standardcomponents.lua#L411-L429)

| 注册名／简中名 | 公共初始化差异 | 主模拟接线与注册 |
|---|---|---|
| `boaron` 战猪 | 六向、缩放 `0.8`、`50 / 0.5`，另带 `minion`。 | [外壳](../../../raw/current/scripts/prefabs/lavaarena_boaron.lua#L23-L41) [活动后置与注册](../../../raw/current/scripts/prefabs/lavaarena_boaron.lua#L57-L62) |
| `boarrior` 大熔炉猪战士 | 四向、`500 / 1.5`，显式覆盖物理半径，另带 `largecreature`、`epic`。 | [外壳](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L30-L49) [活动后置与注册](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L65-L70) |
| `beetletaur` 地狱独眼巨猪 | 四向、缩放 `1.05`、`500 / 1.75`，显式覆盖物理半径，另带 `largecreature`、`epic`。 | 公共代码先注册表现用网络字段与监听，再在主模拟挂 `EnableCameraFocus`，并把 `OnBuffTypeDirty` 一起交给活动后置。[外壳](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L211-L237) [后置](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L247-L258) [注册](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L306) |
| `lavaarena_boarlord` 战斗大师普格纳 | 两向、缩放 `1.25`，`boarlord` 的 `idle` 循环，带 `king`。`talker` 在主客分界前挂载，关闭跟随文字并设置 `3.5` 秒行时长及两种回调。 | [公共外壳及 talker](../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L96-L121) [活动后置与注册](../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L127-L132) |

译名按各注册的 `STRINGS.NAMES` 同版简中键核对。[战猪与猪战士](../../../raw/current/scripts/languages/chinese_s.po#L342330-L342337) [独眼巨猪](../../../raw/current/scripts/languages/chinese_s.po#L342105-L342107) [普格纳](../../../raw/current/scripts/languages/chinese_s.po#L347300-L347302)

## 关联机制导航

### 怪物跟踪与依赖声明

| 类型／对象 | 接线、条件与依据 |
|---|---|
| 世界组件 `lavaarenamobtracker` | 熔炉世界公共回调挂载组件。三个战斗单位在 `SetPristine` 前检查世界上有无组件，有则 `StartTracking(inst)`，实体移除时组件移出集合。战旗公共范围回调可用 `ForEachMob` 取得已登记对象。普格纳的工厂走自身报幕接线。[世界挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [战猪](../../../raw/current/scripts/prefabs/lavaarena_boaron.lua#L45-L57) [猪战士](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L53-L65) [巨猪](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L241-L258) [移除](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22) [战旗](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L37-L38) [[reference/components/lavaarenamobtracker#关键接口]] |
| 石化与出场资源 | 战猪和猪战士依赖[[reference/prefabs/fossilized_break_fx#注册与构造|公共化石化特效]]，并分别声明小型和中型[[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|出场特效]]。巨猪依赖中型出场特效及同厂的[[reference/prefabs/lavaarena_beetletaur_fossilized_break_fx_right#注册与构造|四个专属化石碎裂注册]]。两张化石化专题的审阅版次为 `26335394`，本页的依赖与专属注册按 `26797476` 源码核对。实际生成仍需活动调用方。[战猪依赖](../../../raw/current/scripts/prefabs/lavaarena_boaron.lua#L7-L11) [猪战士依赖](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L7-L18) [巨猪依赖](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L13-L20) [专属命名及注册](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L303-L310) |
| 猪战士的地刺、战旗与战猪 | 工厂依赖[[reference/prefabs/lavaarena-lifts-and-meteors#注册与构造|五种熔炉地刺]]、[[reference/prefabs/lavaarena-battlestandards#注册与构造|伤害战旗 `lavaarena_battlestandard_damager`]] 和 `boaron`。地刺公共工厂以 `boarrior` 覆盖名称，并向活动后置传入半径及表现参数。地刺施伤、旗帜放置和战猪召唤条件仍待核。[依赖](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L11-L18) [地刺公共接线](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L29-L47) [地刺变体](../../../raw/current/scripts/prefabs/lavaarena_groundlifts.lua#L55-L59) |

### 普格纳的放置与报幕

- `lavaarena` 起点将 `LavaArenaLayout` 放入起始节点的 `countstaticlayouts`。布局的 `lavaarena_boarlord` 条目写 `data.savedrotation.rotation = "45"`，静态布局解析为数字 `45`。起始节点通过 `Convert` 路径放置，没有传入 `position`。本布局设 `disable_transform = true`，保留 `flip_x = -1`、`flip_y = 1` 且不交换轴。放置回调得到按这套规则转换后的保存角度 `135°`。[起点](../../../raw/current/scripts/map/startlocations.lua#L133-L137) [起始节点](../../../raw/current/scripts/map/storygen.lua#L653-L656) [布局配置](../../../raw/current/scripts/map/layouts.lua#L979-L985) [对象原始记录](../../../raw/current/scripts/map/static_layouts/events/lava_arena.lua#L263-L271) [类型与属性解析](../../../raw/current/scripts/map/static_layout.lua#L78-L110) [节点调用](../../../raw/current/scripts/map/graphnode.lua#L260-L268) [布局 Convert](../../../raw/current/scripts/map/object_layout.lua#L509-L513) [翻轴条件](../../../raw/current/scripts/map/object_layout.lua#L320-L347) [角度换算常量](../../../raw/current/scripts/constants.lua#L14-L15) [角度计算与放置回调](../../../raw/current/scripts/map/object_layout.lua#L459-L481) [[reference/prefabs/lavaarena-world#固定布局与出生坐标]]
- `Node:AddEntity` 通过陆地判定后把记录写进世界数据。加载世界时 `SpawnSaveRecord` 按记录生成实体、读取属性，再由世界加载器调用 `LoadPostPass`。实体上已有 `savedrotation` 时，其 `LoadPostPass` 才会将保存的角度交给 `Transform:LoadRotation`。普格纳是否由活动侧挂载该组件及最终实显朝向仍待核。[记录属性](../../../raw/current/scripts/map/graphnode.lua#L204-L228) [放置条件](../../../raw/current/scripts/map/graphnode.lua#L238-L244) [写入世界记录](../../../raw/current/scripts/map/forest_map.lua#L986) [加载循环](../../../raw/current/scripts/gamelogic.lua#L613-L628) [生成](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [读档](../../../raw/current/scripts/mainfunctions.lua#L503) [按已有组件分发](../../../raw/current/scripts/entityscript.lua#L1972-L1977) [角度应用](../../../raw/current/scripts/components/savedrotation.lua#L12-L18)
- `talker:MakeChatter` 建立网络变量，非主模拟收到 `chatterdirty` 后解析字符串并交 `Say`。本机存在有效玩家与 HUD 且回调收到消息时，普格纳把报幕容器移动到 `(0, -70)`，建立头像与文字，更新文字会取消待销毁任务。`donetalkingfn` 收到无消息调用时，可安排 `0.5` 秒后销毁面板。面板移除后容器回到 `(0, 0)`，普格纳实体移除也清理面板。实际台词及触发时机由活动侧提供。[Chatter 读取与同步](../../../raw/current/scripts/components/talker.lua#L49-L94) [回调发出](../../../raw/current/scripts/components/talker.lua#L214-L245) [HUD 容器](../../../raw/current/scripts/screens/playerhud.lua#L236-L244) [显示与清理](../../../raw/current/scripts/prefabs/lavaarena_boarlord.lua#L20-L84) [[reference/components/talker#npc-的-chatter-与显示设置]]

### 地狱独眼巨猪的本地表现

- **增益表现。** 非主模拟监听 `bufftypedirty`，主模拟把同一回调传给后置。非专用服上，`_bufftype` 与当前效果类型不同才切换。`1` 使用防御脉冲，`2` 使用攻击脉冲，其他值不新建脉冲。离开 `1` 时在巨猪位置播放本地碎裂和声音。脉冲挂在本体下，切换时若正等待下次播放就移除，否则标记并在 `animover` 移除；本地碎裂自身在动画结束时移除。这里能核对的是表现，活动侧类型写入与实际增益需要另取证。[碎裂工厂](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L25-L46) [脉冲工厂与清理](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L51-L101) [切换](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L107-L122) [网络接线](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L233-L237) [两端分支](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L249-L258)
- **镜头。** `EnableCameraFocus` 在值改变时写 `_camerafocus`，非专用服本地执行更新，客户端另监听 dirty。启用时，带 `NOCLICK` 的分支只登记聚焦源，距离参数为 `6/22`。无 `NOCLICK` 的分支登记 `60/60` 聚焦，并把镜头距离设为 `30`、锁定控制。停用时注销聚焦并解锁镜头控制。[镜头分支](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L128-L149) [两端接线](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L247-L258) [[reference/components/focalpoint#关键接口]]
- **献花。** `beetletaur._spawnflower` 的公共监听从本体水平坐标的高度 `7` 抛出一个非联网花朵。同一次回调并行安排两个任务。一个在 `1.23` 秒后显示影子并播放落地音效，另一个每 `0.5` 秒检查巨猪是否仍有效且在 `end_pose_loop`，条件失效即启动侵蚀。周期任务的初始延时用周期值 `0.5` 秒，首次检查可先于落地演出。何时切镜头或推送献花事件仍需活动侧。[献花事件](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L233-L237) [花朵工厂](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L156-L176) [演出和检查](../../../raw/current/scripts/prefabs/lavaarena_beetletaur.lua#L179-L197) [周期任务入口](../../../raw/current/scripts/entityscript.lua#L1545-L1547) [初始延时](../../../raw/current/scripts/scheduler.lua#L295-L297)

## 常见陷阱与限制

- 对照攻击流程时从活动后置确认组件及 SG／Brain 的实际安装。`fossilizable` 标签和依赖表只给出公共壳的预置项，战斗单位被登记也只说明跟踪关系。在同版 `scripts` 按精确注册名、状态图／Brain 名称词根和直接 `SpawnPrefab` 调用定位，可见普格纳的布局入口及战斗单位、特效的依赖声明，未闭合其余刷怪与技能生成链。[注册后置示例](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L59-L70) [活动文件路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam build `26797476`）覆盖四注册、角色物理、怪物跟踪、普格纳布局和 HUD 回调、巨猪的网络表现与已归属 FX。
- 本快照缺 `lavaarena_event_server/`。实际波次、台词调度、增益生效、SG／Brain、攻击命中与掉落未核。动画包内容及帧长未核，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
