---
title: "洞穴弹飞、重置烟与表情效果（cavehole_flick 等）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "洞穴弹飞预警、宝箱重置、鼹鼠地表、表情和海洋迁移等八个通用表注册。"
aliases: ["slurper_respawn", "pandorachest_reset", "cavehole_flick_warn", "cavehole_flick", "mole_move_fx", "emote_fx", "tears", "spawn_fx_ocean_static", "洞穴弹飞特效", "宝箱重置烟", "隆起的土堆", "表情特效", "海洋迁移水花"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/saddle.lua", "prefabs/slurper.lua", "prefabs/waxwell.lua", "prefabs/treasurechest.lua", "prefabs/chest_mimic.lua", "prefabs/cave_hole.lua", "stategraphs/SGmole.lua", "stategraphs/SGwilson.lua", "stategraphs/SGhermitcrab.lua", "stategraphs/SGwx78_possessedbody.lua", "play_commonfn.lua", "play_the_vault.lua", "emotes.lua", "components/worldmigrator.lua", "components/playerspawner.lua", "prefabs/player_common.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴弹飞、重置烟与表情效果（cavehole_flick 等）

## 快速判断

- 八名为通用表动画，分属多个不相关生成链；洞穴击退、宝箱替换和迁移由各自调用者处理。公共工厂协议见 [[reference/mechanisms/generic-fx-factory#关键流程]]。
- `mole_move_fx` 的 `nameoverride` 实际引用 `STRINGS.NAMES.MOLE_UNDERGROUND`，简中为“隆起的土堆”；其他标题中文为效果描述，非官方译名。[键](../../../raw/current/scripts/languages/chinese_s.po#L348320-L348322)

## 注册与构造

| 注册名 | bank／build；anim | 其他字段及证据 |
|---|---|---|
| `slurper_respawn` | `die_fx`／`die`；`small` | 共享 `Tint.BLACK`、alpha 1；deathpoof 声；无 fn。[条目](../../../raw/current/scripts/fx.lua#L528-L535) |
| `pandorachest_reset` | `attune_fx`／同左；`attune_in` | 共享 `Tint.BLACK`、alpha 0.6；sound 注释，无 fn。[条目](../../../raw/current/scripts/fx.lua#L537-L544) |
| `cavehole_flick_warn` | `attune_fx`／同左；`attune_in` | 共享 `Tint.BLACK`、alpha 0.8；无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L546-L552) |
| `cavehole_flick` | `statue_ruins_fx`／同左；`transform_nightmare` | alpha 0.8；暗影消散声，`fn=fns.UsePointFiltering` 开启点采样，回池时 `onrecyclefn=fns.ResetPointFiltering` 关闭。[条目](../../../raw/current/scripts/fx.lua#L554-L562)、[helper](../../../raw/current/scripts/fx.lua#L27-L28) |
| `mole_move_fx` | `mole_fx`／`mole_move_fx`；`move` | `nameoverride` 与 `description` 选中可检视表现池，每次启动写入鼹鼠地下名和描述回调；无 sound、fn。[条目](../../../raw/current/scripts/fx.lua#L564-L572) |
| `emote_fx` | 同名 bank／build／anim | `autorotate`、`fn=fns.FinalOffset1`；无 sound。[条目](../../../raw/current/scripts/fx.lua#L580-L586) |
| `tears` | `tears_fx`／`tears`；`tears_fx` | `autorotate`、`fn=fns.FinalOffset1`；无 sound。[条目](../../../raw/current/scripts/fx.lua#L588-L594) |
| `spawn_fx_ocean_static` | `pond_splash_fx`／同左；`pond_splash` | 水花声，静态调度本地启动。`transform=UniformScale(2)` 交由 `AnimState:SetScale` 缩放，`fn` 只设偏移 1。代理仍按普通时钟约 1 秒回池。[缩放](../../../raw/current/scripts/prefabs/fx.lua#L148-L152)、[计时](../../../raw/current/scripts/prefabs/fx.lua#L178-L203)、[条目](../../../raw/current/scripts/fx.lua#L629-L637) |

## 关联机制导航

| 生成者／关系 | 条件、落点及证据 |
|---|---|
| `slurper_respawn` | 暗影鞍破损、啜食者遗迹重生（respawner 未休眠）、麦斯威尔宠物重换皮肤（玩家有效且非 nofx）分别在对应实体位置落烟。[鞍](../../../raw/current/scripts/prefabs/saddle.lua#L17-L25)、[重生](../../../raw/current/scripts/prefabs/slurper.lua#L412-L417)、[换肤](../../../raw/current/scripts/prefabs/waxwell.lua#L87-L97) |
| `pandorachest_reset` | 潘多拉箱与箱怪监听世界事件后进行重置或转换；调用点检查休眠，在箱或原位置落烟，动画与重置声由箱体处理。[箱](../../../raw/current/scripts/prefabs/treasurechest.lua#L461-L475)、[转箱怪](../../../raw/current/scripts/prefabs/treasurechest.lua#L497-L512)、[箱怪](../../../raw/current/scripts/prefabs/chest_mimic.lua#L163-L175)、[追踪器](../../../raw/current/scripts/prefabs/chest_mimic.lua#L530-L536) |
| 洞穴弹飞 | 持续检查时先延迟 2 秒警告，再延迟 2 秒弹飞；死亡、幽灵或 wereplayer 条件可阻断，弹飞还要求洞穴实体有效。FX 落玩家 x/z、y=0，伪受击及 knockback 由洞穴发送。[计时](../../../raw/current/scripts/prefabs/cave_hole.lua#L97-L98)、[警告与弹飞](../../../raw/current/scripts/prefabs/cave_hole.lua#L201-L261) |
| 鼹鼠 | `SGmole` 地下 walk 循环在 0、5、10、15、20、25 帧于自身位置落 `mole_move_fx`。[helper](../../../raw/current/scripts/stategraphs/SGmole.lua#L73-L75)、[状态](../../../raw/current/scripts/stategraphs/SGmole.lua#L329-L346) |
| 表情与眼泪 | 玩家、隐士蟹、附身 WX 状态图按 data.fx 选名、按需延迟；data.fx 非 false 且未指定时用 `emote_fx`。表情数据的 sad 指定 `tears`、延迟 17 帧；舞台剧另直接生成 `emote_fx`。这些路径为代理设置父级和 `Follower`。本地表现启动时读取父级、变换和朝向，持续跟随符号的效果未实测。[数据](../../../raw/current/scripts/emotes.lua#L34-L34)、[玩家](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24069-L24076)、[玩家 helper](../../../raw/current/scripts/stategraphs/SGwilson.lua#L339-L349)、[隐士蟹](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L3892-L3902)、[附身 WX](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L4420-L4427)、[剧本](../../../raw/current/scripts/play_commonfn.lua#L410-L425)、[本地取位](../../../raw/current/scripts/prefabs/fx.lua#L105-L114) |
| 海洋迁移水花 | `worldmigrator` 对 `oceanwhirlbigportal` ID 选 `spawn_fx_ocean_static` 并随玩家跨世界请求传递；`playerspawner` 消费覆盖名，在玩家位置生成代理并开始 13 帧淡出。映射本身不是直接生成。[映射](../../../raw/current/scripts/components/worldmigrator.lua#L9-L11)、[迁移事件](../../../raw/current/scripts/components/worldmigrator.lua#L198-L208)、[播放](../../../raw/current/scripts/components/playerspawner.lua#L134-L156) |

## 常见陷阱与限制

- 鼹鼠地下状态的描述取决于查看者。可检视池与基础池分开，二者都带 `SoundEmitter`。这些无声条目仅表示未配音效，不能据发声器判断是否播放。[两类表现](../../../raw/current/scripts/prefabs/fx.lua#L44-L83)、[检视字段](../../../raw/current/scripts/prefabs/fx.lua#L90-L101)
- 眼泪由表情数据动态选名。动画结束时检查的是**本地表现**的 `Follower`，有则直接删除，否则回池。给代理加 `Follower` 不能单独证明本地表现走删除分支。[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[隐士蟹代理](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L73-L80)、[附身机体代理](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L159-L166)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。洞穴弹飞回池时关闭点采样，鼹鼠走检视池，海洋迁移改为动画二倍缩放。表情代理挂 Follower，结束分支仍以本地实体为准。仅静态核对，未实机测试。
- 源码审阅：2026-11-01，Steam buildid 26335394。逐项核验八条 bank/build/anim/sound/fn 与特殊字段；在 `raw/current/scripts` 全树检索完整注册名及 `cavehole`、`emote`、`slurper_respawn`、`spawn_fx_ocean` 前缀，追查动态字段并区分依赖声明。动画素材及模组动态调用未覆盖。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-world-index|天气、地形与生态痕迹]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-06）。
