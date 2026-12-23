---
title: "小皮弗娄牛（babybeefalo）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查小皮弗娄牛的产仔条件、跟随、三段体型和掉落，以及长大后如何换成成牛并回原群。"
aliases: ["babybeefalo", "小皮弗娄牛", "幼牛", "幼年皮弗娄牛", "皮弗娄牛产仔", "小皮弗娄牛怎么长大"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/babybeefalo.lua", "prefabs/beefalo.lua", "prefabs/beefaloherd.lua", "prefabs/beef_bell.lua", "components/periodicspawner.lua", "components/growable.lua", "components/combat.lua", "stategraphs/SGBeefalo.lua", "componentactions.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小皮弗娄牛（babybeefalo）

## 快速判断

- 小皮弗娄牛是独立注册。`baby`、`toddler`、`teen` 三阶段都在同一幼牛上改变体型、睡眠抗性和战利品，最后才换为[[reference/prefabs/beefalo|成年皮弗娄牛]]。查动画与中断见[[reference/stategraphs/SGBeefalo|皮弗娄牛状态图的幼牛分支]]。
- 幼牛工厂在创建后一秒安排一次选领袖。躲避、同平台跟随与牛群坐标的使用见[[reference/mechanisms/ai/babybeefalobrain|小皮弗娄牛行为树]]。

## 注册、产仔与跟随

| 注册 | 分端与主模拟配置 | 能力边界 |
|---|---|---|
| `babybeefalo` 小皮弗娄牛 | `fn` 先加六向、幼牛外观和 `beefalo/baby/animal/herdmember` 标签，客户端在 `SetPristine` 后返回。主模拟挂 `SGBeefalo` 和 `babybeefalobrain`，有生长、睡眠、跟随、牛群与周期排粪等组件。基础生命 300，食性为蔬菜类。 | 工厂无成牛的骑乘、驯化或 `saddleable` 接线，也未暴露牛铃绑定所需的 `SetBeefBellOwner`。 [幼牛工厂](../../../raw/current/scripts/prefabs/babybeefalo.lua#L111-L176) · [驱动](../../../raw/current/scripts/prefabs/babybeefalo.lua#L183-L200) · [生命](../../../raw/current/scripts/tuning.lua#L950) · [成牛鞍标签](../../../raw/current/scripts/prefabs/beefalo.lua#L1103-L1107) · [上鞍候选](../../../raw/current/scripts/componentactions.lua#L1712) · [牛铃门禁](../../../raw/current/scripts/prefabs/beef_bell.lua#L153-L167) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341705-L341707) |

- 发情时牛群会开始周期产仔，退出发情停止。默认产仔初始等待为 1.5 个完整游戏日再加不足 0.5 日。计时到点要求牛群休眠、群未满、牛群活动范围内同时带群员标签及该牛群种类标签的实体不足 16 个，还要找到合格成员。成员无 `domesticatable` 可满足该条件，有该组件时则须未驯化且无骑手。生成器另限制牛群位置半径 20 内纳入密度计数的幼牛不足 6 只。成功后给幼牛入群，再次选取这类成员并把幼牛放到它的位置。 [启停](../../../raw/current/scripts/prefabs/beefaloherd.lua#L28-L49) · [群条件与生成回调](../../../raw/current/scripts/prefabs/beefaloherd.lua#L57-L92) · [产仔配置](../../../raw/current/scripts/prefabs/beefaloherd.lua#L120-L134) · [等待常量](../../../raw/current/scripts/tuning.lua#L885-L890) · [近群上限](../../../raw/current/scripts/tuning.lua#L947-L948) · [计时](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) · [休眠与密度](../../../raw/current/scripts/components/periodicspawner.lua#L128-L180)
- 幼牛出生后一秒扫描附近 30。候选要带 `beefalo` 和 `herdmember` 且无 `baby`；找到有领袖组件且跟随者不足一名的候选后，尝试注册幼牛为跟随者。该函数未检查是否同一牛群。入群与认领跟随者是两个入口。受击会尝试设攻击者为目标，并向附近活着、非玩家的牛分享；范围基值 30，经春季倍率，最多计 5 次 `SuggestTarget` 返回真。 [认领与受击](../../../raw/current/scripts/prefabs/babybeefalo.lua#L35-L55) · [定时接线](../../../raw/current/scripts/prefabs/babybeefalo.lua#L187-L195) · [分享](../../../raw/current/scripts/components/combat.lua#L188-L218)

## 成长和掉落

| 阶段 | 体型倍率 | 睡眠抗性 | 固定战利品表 |
|---|---:|---:|---|
| `baby` | 0.5 | 1 | 3 小肉、1 牛毛 |
| `toddler` | 0.7 | 2 | 4 小肉、2 牛毛 |
| `teen` | 0.9 | 2 | 3 肉、2 牛毛 |

三阶段的设值回调决定当前表。进入死亡状态的普通掉落路径才消费该表，[[reference/prefabs/beefalowool|牛毛]]页收录相关产物。 [战利品表](../../../raw/current/scripts/prefabs/babybeefalo.lua#L18-L20) · [阶段设值](../../../raw/current/scripts/prefabs/babybeefalo.lua#L70-L89) · [死亡分流](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L628-L657)

- 成长计时用 `3 × day_time ± 2 × day_time`。这里 `day_time` 是默认白昼 300 秒，完整游戏日为 480 秒，单次抽取为 300 至不足 1500 秒。`growonly` 使计时到点只启动成长流程，状态图的 `grow_up` 动画结束才调用 `SetStage(GetNextStage())`。离屏取消生长任务并在重新唤醒时计算经过时间。读档先按所存阶段运行对应设值回调。 [时间基准](../../../raw/current/scripts/tuning.lua#L19-L29) · [成长参数](../../../raw/current/scripts/tuning.lua#L950-L951) · [随机计算](../../../raw/current/scripts/util.lua#L547-L549) · [成长装配](../../../raw/current/scripts/prefabs/babybeefalo.lua#L172-L176) · [到期与重排](../../../raw/current/scripts/components/growable.lua#L121-L151) · [加载](../../../raw/current/scripts/components/growable.lua#L249-L269) · [离屏](../../../raw/current/scripts/components/growable.lua#L273-L338) · [动画换阶段](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L768-L785)
- 进入 `grown` 时在幼牛处生成成牛，复制位置和朝向，令新成牛播 `grow_up_pop`，然后移除幼牛。原牛群实体仍有效且有群组件时才把新牛加入。[阶段表与替换](../../../raw/current/scripts/prefabs/babybeefalo.lua#L91-L109)

## 常见陷阱与限制

- 幼牛成长换体时，旧生命比例、跟随领袖和战斗目标均未复制给成牛。[换体](../../../raw/current/scripts/prefabs/babybeefalo.lua#L91-L101)

## 验证记录

- 源码审阅：Steam build 26474873。核对注册、牛群产仔与幼牛跟随、三阶段成长和换体、睡眠抗性及普通死亡掉落。
- 未覆盖：跨平台跟随实机、离屏与读档同帧的表现、多牛群产仔竞态及尸体后续。
- 游戏运行：未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
