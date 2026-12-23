---
title: "螨地爬行为树（wagdrone_rollingbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查螨地爬等玩家拾取、按部署点找工作、接受宿主移动点和冲撞回弹如何改路径。"
aliases: [wagdrone_rollingbrain, 螨地爬行为树, 螨地爬部署巡逻, 螨地爬砍树挖矿, 螨地爬回弹]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wagdrone_rolling.lua, prefabs/wagdrone_common.lua, prefabs/wagboss_robot.lua, brains/wagdrone_rollingbrain.lua, stategraphs/SGwagdrone_rolling.lua, components/knowndynamiclocations.lua, behaviours/leash.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 螨地爬行为树（wagdrone_rollingbrain）

## 快速判断

[[reference/prefabs/wagdrone|螨地爬]]只在状态图打开脑时运行这棵树。开着且仍持久化时，先等玩家拾取，再尝试往目标跑，后备清目标并停住。目标提供移动方向，工作和攻击由[[reference/stategraphs/SGwagdrone_rolling|滚动状态图的扫描]]独立消费。 [开关方法](../../../../raw/current/scripts/prefabs/wagdrone_rolling.lua#L102-L104) · [状态图装卸](../../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L740-L785) · [脑根](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L273-L296) · [扫描](../../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L161-L193)

## 挑目标和返回部署点

- 范围外也可等拾取：遍历玩家的缓冲动作，只有缓冲为空才查远程交互；动作是对本机的 `PICKUP` 就让站定分支优先，未额外要求距玩家多少。根和内层的重评参数均为 0.25 秒。树自身只要求持久化且非 off；定置与损坏的移动门另在图上。 [拾取检测](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L25-L43) · [根门](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L273-L288) · [图的移动门](../../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L35-L49)
- 有动态部署点时，以部署点的当前坐标和所在平台为准，工作圈半径 20，边缘严格不算。先筛同平台且可见的砍伐、采矿标签候选，去掉打蜡／事件物和排除标签，按离本机最近选。没有工作候选才同法筛可见、未坏、非固定／关机的滚动同类。两类均落空且自机距部署点严格大于 1 时，才取部署点作坐标后备。部署点能随平台移动。 [部署点入口](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L45-L47) · [两轮候选](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L67-L117) · [回点条件](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L135-L161) · [范围](../../../../raw/current/scripts/tuning.lua#L8704-L8705) · [[reference/components/knowndynamiclocations|动态位置组件]]
- 已保存的实体目标每次还要过有效／可见／在场、所属平台、类型和部署圈距离门。工作复核对 `CHOP`、`MINE` 都要求可工作，但额外 `NOCLICK` 检查只作用在 `MINE`，初筛的排除标签也不全部重做。复核失败会清目标并结束当轮。 [已存实体筛选](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L49-L65) · [部署圈复核](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L140-L158)
- 无部署点时先用宿主写的 `dest`，其次脑内目标，再缺才在半径 16 选首个合格的可见同平台滚动同类。无部署点的实体路径还需小于相应阈值，玩家为 8、其他实体为 16；坐标路径跳过这重实体阈值。已记录实体时朝向差严格小于 60°才改追踪点，没过这道更新门可以沿用旧点。有效方向的追踪点越过目标再延伸 5。牵引以跑步接近，启动半径 1、结束半径 0.6。 [无部署点同类回退](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L120-L132) · [宿主写环绕点](../../../../raw/current/scripts/prefabs/wagboss_robot.lua#L178-L188) · [指令、距离及朝向](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L163-L201) · [牵引节点](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L281-L287) · [距离定义](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60)

## 回弹与清理

- 状态图工作碰撞可发 `spinning_recoil`。脑须仍有已存目标，且 `self.dest` 相对当前坐标的水平向量非零，才按该向量计算偏角、记开始时间、清自己的 `recoil` 倍率并请求重评。树访问牵引时，把 0.7 秒内逐步衰减的偏角叠到届时采用的追踪点方向。偏角绝对值大于 90°可在前 0.49 秒减速，再逐步恢复倍率。等拾取分支占先时，树可能暂时不访问牵引，回弹计时仍随游戏时间流逝。图的普通工作减速可压住回弹，同型互撞有例外。停脑时撤监听，清目标和回弹计时，并在仍处于速度恢复时撤自己的倍率。 [图端回弹与工作减速](../../../../raw/current/scripts/stategraphs/SGwagdrone_rolling.lua#L356-L384) · [拾取优先级](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L281-L287) · [时长参数](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L9-L12) · [回弹与速度](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L202-L264) · [挂载和移除](../../../../raw/current/scripts/brains/wagdrone_rollingbrain.lua#L292-L308)

## 验证记录

- Steam build 26474873 静态核对实际脑装配、拾取优先级、部署与宿主目标筛选、回弹重评。未实测船上转向及同时收到多个工作目标的移动。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
