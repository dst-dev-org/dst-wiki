---
title: "无眼鹿与宝石鹿行为树（deerbrain、deergemmedbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查普通无眼鹿的群体警戒和单独逃跑，以及宝石鹿的阵形、追击、复位与失主脱缰。"
aliases: ["deerbrain", "deergemmedbrain", "无眼鹿行为树", "无眼鹿怎么逃跑", "宝石鹿阵形", "宝石鹿失主"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/deerbrain.lua", "brains/deergemmedbrain.lua", "behaviours/chaseandattack.lua", "behaviours/leash.lua", "components/deerherding.lua", "entityscript.lua", "prefabs/deer.lua", "prefabs/deer_fx.lua", "stategraphs/SGdeer.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 无眼鹿与宝石鹿行为树（deerbrain、deergemmedbrain）

## 快速判断

普通鹿使用 `deerbrain`，红蓝宝石鹿使用 `deergemmedbrain`。普通鹿由世界组件判定是否在活跃鹿群内，宝石鹿根据跟踪的主人和相对站位选择阵形。攻击结算与脱缰换体见[[reference/stategraphs/SGdeer|无眼鹿状态图]]。 [实际装配](../../../../raw/current/scripts/prefabs/deer.lua#L580-L603) · [活跃群员](../../../../raw/current/scripts/components/deerherding.lua#L121-L123) · [宝石鹿站位](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L23-L50)

## 普通鹿在群内外

- 根节点先更新半径 6 内最近的玩家警戒目标，世界组件只给活跃群员记录该目标。活跃群员优先执行群体树，其次才试独行树。远离群位时优先回群位，随后面向群登记的最近有效警戒目标。若群正在吃草，在等待两秒后绕吃草点游荡，否则可继续靠近队形。群位是群中心加偏移，吃草点用双倍偏移。 [更新与群位](../../../../raw/current/scripts/brains/deerbrain.lua#L21-L40) · [群位和吃草点](../../../../raw/current/scripts/brains/deerbrain.lua#L56-L80) · [根与群体优先序](../../../../raw/current/scripts/brains/deerbrain.lua#L112-L139) · [警戒记录](../../../../raw/current/scripts/components/deerherding.lua#L252-L280)
- 独行树优先处理作祟恐慌，其次在有战斗目标时先试攻墙、再试逃离该目标。逃避回调只接受 `target.isplayer`，开始与停止距离用同一留敌常量 20。常规与电围栏恐慌随后，再试面向玩家、舔盐器和游荡。 [独行门禁与优先序](../../../../raw/current/scripts/brains/deerbrain.lua#L43-L52) · [逃离与其余节点](../../../../raw/current/scripts/brains/deerbrain.lua#L83-L110) · [距离](../../../../raw/current/scripts/tuning.lua#L677-L687)

## 宝石鹿在阵形内外

- 法阵触发的 `shouldavoidmagic` 被恐慌测试读走并清掉。恐慌或避电围栏时先尝试回主人站位，再跑相应逃避；之后是攻墙、无主追击、有主追击和站位，最后才是重置或脱缰。 [冰圈标志](../../../../raw/current/scripts/prefabs/deer_fx.lua#L156-L165) · [火圈标志](../../../../raw/current/scripts/prefabs/deer_fx.lua#L290-L298) · [消耗标志](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L60-L66) · [完整优先序](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L103-L139)
- 无主时可进 6 秒参数的追击节点，命中或落空事件都会清计时起点。有主时，战斗目标有效且距离严格小于 3 加目标碰撞半径，或鹿仍跟踪已脱链且死亡的克劳斯，才能进入有主追击分支。普通距离门禁未满足时会清战斗目标。站位用主人坐标加相对偏移，缺偏移时用主人坐标。距站位至少 7 时把远离标志置真，跑回站位的节点运行中距离降至 1 或更近才成功。该高优先分支让出控制后，后面的节点清远离标志，再尝试距离参数为 0.5 的就位节点。 [无主参数与站位](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L9-L50) · [计时清除](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) · [重开与超时](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114) · [有主追击门禁](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L68-L87) · [近战距离](../../../../raw/current/scripts/tuning.lua#L679) · [严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [分支](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L116-L125) · [往返节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L50)
- 有主时且走到复位节点会清失主计时，并尝试等 10 秒后退出交战。失主则在该节点第一次执行时记当前时间加 0.5–2 秒，越过期限且优先节点让出控制后，脱缰节点先退出交战，再推 `unshackle`。完成动画才生成普通鹿。 [计时门禁](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L89-L101) · [复位与脱缰节点](../../../../raw/current/scripts/brains/deergemmedbrain.lua#L126-L136) · [交战状态](../../../../raw/current/scripts/prefabs/deer.lua#L315-L327) · [动画换体](../../../../raw/current/scripts/stategraphs/SGdeer.lua#L434-L473)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
