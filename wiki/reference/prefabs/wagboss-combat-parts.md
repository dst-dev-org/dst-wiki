---
title: "热追踪导弹与战争瓦器人腿"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "战争瓦器人的热追踪导弹分配热目标，在命中或贴地时爆炸。机械腿在机体死亡退场时抛出，落地后可挡超新星并随追踪的首领清理。"
aliases: ["wagboss_missile", "热追踪导弹", "wagboss_robot_leg", "战争瓦器人腿", "热追踪导弹怎么锁定", "热追踪导弹爆炸", "机械腿挡超新星"]
tags: [prefab, mechanism]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagboss_missile.lua", "prefabs/wagboss_robot_leg.lua", "prefabs/wagboss_util.lua", "stategraphs/SGwagboss_robot.lua", "stategraphs/SGalterguardian_phase4_lunarrift.lua", "components/lunarsupernovablocker.lua", "components/lunarsupernovaburning.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 热追踪导弹与战争瓦器人腿

## 快速判断

- 查看热追踪导弹如何锁定、换目标或结算爆炸见[追踪与爆炸](#追踪与爆炸)。
- 断腿落地后挡超新星的条件见[遮挡与清理](#遮挡与清理)。

## 热追踪导弹

`wagboss_missile` 实显「热追踪导弹」。战争瓦器人的导弹状态每波生成三枚，从合格热目标循环分配。无目标才以机体为中心，沿各枚发射方向选 5 至不足 10 单位外的点。选热目标排除机体自己的士兵及已冻的目标，由热源、温度等条件排序。机体在竞技场内时还限定目标在场内。飞行中由宿主每秒尝试重选。宿主无战斗组件或已死亡时，剩余导弹解除实体锁定，沿最后保留的位置飞行。[注册](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L899)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354185-L354187)、[波次](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L5-L7)、[生成及随机位置](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1638-L1677)、[热源筛选](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L60-L102)、[热候选排序](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L126-L167)、[解除锁定](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L172-L182)、[导弹清除锁定](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L456-L465)

### 追踪与爆炸

- 导弹以发射者的水平坐标为起点，从世界高度 7 起飞，通常先绕行 2 秒再追踪。实体失效时保留最后记录位置。高度低于 `max(0.5, 目标物理半径) × 2.5` 且水平距离小于 `0.5 + 目标物理半径` 会提前爆炸，非改目标状态下降到高度 0.5 以下也会引爆。命中事件可让同锁定目标的其他导弹在 2 秒内不接受换目标。每波命中记录参与后续目标分配。导弹休眠时移除，移除时连带清掉[[reference/prefabs/wagboss_missile_target_fx|落点标记]]。[绕行参数](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L15)、[飞行和命中](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L214-L290)、[发射和落点标记](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L379-L424)、[换锁门禁](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L426-L454)、[重分配](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L213-L234)、[锁定和休眠清理](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L678-L696)、[拆环](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L482-L486)
- 爆炸先从 4.2 单位内找候选，再以水平距离严格小于 `1.2 + 目标物理半径` 复核，排除发射者与其已登记的士兵。一般候选依次尝试破坏可工作物、采收可采物、攻击合格战斗目标。可挖且带生成组件的目标跳过破坏支路。直接攻击由导弹本体结算，基础普通伤害 75、位面伤害 10。一般分支还尝试熄灭仍有效的可燃物，并抛开合格散物。热源另走提前熄灭、消耗热石或消耗暖源新鲜度等分支。[范围常量](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L212)、[候选及排除](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L490-L502)、[范围与热源](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L522-L575)、[一般结算](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L577-L625)、[伤害组件](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L671-L676)、[基础伤害](../../../raw/current/scripts/tuning.lua#L8724-L8725)

## 战争瓦器人腿

`wagboss_robot_leg` 的简中名为「战争瓦器人腿」，译名原文末尾有一个空格。机体进入死亡退场状态时先生成天体后裔，再在动画第 159 帧抛出三条腿，并为每条登记该天体后裔。腿落地改成障碍并挂超新星阻挡组件。触发下沉判定时先走沉没。运行中落地若找不到首领会清除。读档回接时，已落地的腿重查实体跟踪器，能找到首领才继续监听，否则清除。[注册](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L266)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354210-L354212)、[死亡退场状态与天体后裔](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1980-L2001)、[天体后裔简中名](../../../raw/current/scripts/languages/chinese_s.po#L341310-L341312)、[死亡第 159 帧](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2026-L2045)、[落地和沉没](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L43-L105)、[追踪与读档](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L108-L141)、[清除](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L17-L31)

### 遮挡与清理

超新星会向范围内的腿登记来源，为每个来源挂一份[[reference/prefabs/wagboss_beam_fx|超新星阻挡标记]]。首次登记开始抖动，最后一个来源解绑后归回待机。保护按几何判定，先在受击目标周围 4 单位搜腿，腿须比该目标离源更近，其物理半径决定遮挡角。满足才挡住该轮超新星首击，并在挡住时抑制此源贡献的持续灼烧。被追踪首领移除时，腿撤碰撞与阻挡组件，清醒时渐隐，休眠则移除。[超新星扫描](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L214-L245)、[遮挡几何](../../../raw/current/scripts/prefabs/wagboss_util.lua#L132-L166)、[灼烧来源筛选](../../../raw/current/scripts/components/lunarsupernovaburning.lua#L58-L93)、[按未遮挡来源扣血](../../../raw/current/scripts/components/lunarsupernovaburning.lua#L111-L141)、[首末来源](../../../raw/current/scripts/components/lunarsupernovablocker.lua#L27-L67)、[腿动画](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L33-L41)、[清除](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L17-L31)、[移除回调](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L191-L199)

## 验证记录

- 2026-11-21 源码审阅（Steam build 26474873）。核对导弹发射、锁定和爆炸门禁、机械腿抛出及超新星遮挡。
- 未复算所有热源得分、最终装备减伤或其他首领阶段。未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。

另见 [[reference/prefabs/wagboss_robot#死亡掉落与后续首领|战争瓦器人机体与死亡交接]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
