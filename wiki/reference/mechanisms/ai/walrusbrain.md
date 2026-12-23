---
title: "海象行为树（walrusbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查海象和小海象何时拉开距离、跟队、追击、返营和寻找地上肉食。"
aliases: [walrusbrain, 海象行为树, 海象风筝, 小海象逃跑, 海象返营]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/walrusbrain.lua, prefabs/walrus.lua, prefabs/walrus_camp.lua, components/follower.lua, behaviours/follow.lua, behaviours/leash.lua, simutil.lua, bufferedaction.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 海象行为树（walrusbrain）

## 快速判断

- [[reference/prefabs/walrus|海象父子]]共用一个行为树，实际差异由 `follower`、`taunt_attack` 与眼下领袖或跟班决定。攻击、回营和吃食的动作提交在 [[reference/stategraphs/SGwalrus|海象状态图]]。[共用挂载](../../../../raw/current/scripts/prefabs/walrus.lua#L152-L175)、[幼体工厂](../../../../raw/current/scripts/prefabs/walrus.lua#L212-L235)、[根顺序](../../../../raw/current/scripts/brains/walrusbrain.lua#L120-L148)

## 决策优先级

| 从高到低 | 行为条件 |
|---|---|
| 惊慌、牵引返营、逃离 | 先处理惊慌与电围栏惊慌。无领袖且未带 `flare_summoned` 时牵引节点以营地为中心，参数是外 80、返回 40。随后尝试从附近角色或怪物逃开，排除海象、猎犬和 `notarget`，逃离距离参数为 5 与 15。[配置](../../../../raw/current/scripts/brains/walrusbrain.lua#L11-L31)、[威胁筛选](../../../../raw/current/scripts/brains/walrusbrain.lua#L56-L60)、[信号弹例外](../../../../raw/current/scripts/brains/walrusbrain.lua#L101-L110)、[排序](../../../../raw/current/scripts/brains/walrusbrain.lua#L120-L129) |
| 小海象受惊返回、跟队 | 有 `taunt_attack`、没有任何跟班，且领袖缺失或无效时尝试回家。这个分支可以在白天竞争优先级。之后才是以 2、3、4 为最小、目标和最大距离的领袖跟随。营地通常使小海象的领袖为成年、跟班为猎犬。[受惊判据](../../../../raw/current/scripts/brains/walrusbrain.lua#L85-L99)、[跟随参数](../../../../raw/current/scripts/brains/walrusbrain.lua#L26-L28)、[排序](../../../../raw/current/scripts/brains/walrusbrain.lua#L128-L136)、[营地关系](../../../../raw/current/scripts/prefabs/walrus_camp.lua#L219-L247)、[登记到领袖的跟班表](../../../../raw/current/scripts/components/follower.lua#L316-L330) |
| 追击、跟战斗目标 | 有战斗目标时，攻击冷却未结束便让出追击节点。根接下来尝试以 8、11.5、15 为跟随参数追随战斗目标。跟随开始时，未判为异平台且距离低于最小值可后退。被判为异平台或超出最大值则试着追近。平台比较只在允许跳平台时启用。攻击节点的追击超时参数为 10 秒。[时空参数](../../../../raw/current/scripts/brains/walrusbrain.lua#L14-L24)、[冷却判断](../../../../raw/current/scripts/brains/walrusbrain.lua#L112-L114)、[攻击和跟随](../../../../raw/current/scripts/brains/walrusbrain.lua#L131-L138)、[平台与跟随门禁](../../../../raw/current/scripts/behaviours/follow.lua#L75-L111) |
| 夜间回营及低优先分支 | 夜里无领袖、有家园且没有战斗目标时尝试回去，两条回家分支都须有有效家园才构造 `GOHOME`。其后可在无领袖时跟半径 40 的最近存活玩家，再觅食、面向玩家或领袖，最后绕营地徘徊。[夜间条件](../../../../raw/current/scripts/brains/walrusbrain.lua#L78-L99)、[无领袖的跟随](../../../../raw/current/scripts/brains/walrusbrain.lua#L33-L54)、[末尾优先级](../../../../raw/current/scripts/brains/walrusbrain.lua#L136-L146) |

牵引在距营地至少 80 时启动，返至 40 或更近时完成。信号弹标签只用在这一种返营坐标提供函数。角色仍可走其他回家分支。[牵引门禁](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)、[两种半径比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)、[本树路径](../../../../raw/current/scripts/brains/walrusbrain.lua#L78-L110)

## 地面觅食

查半径 10 内第一个可见且带 `edible_MEAT` 的候选，排除 `INLIMBO` 和 `outofreach`。若候选不在有效地面，或其周围 5 距离有 `character`，本次直接放弃。以食物为中心的这次筛选也可能查到附近的海象自身。提交动作又要通过默认的持有者快照校验和本分支的检查，目标的持有者须为空或为海象自身。[肉食搜索](../../../../raw/current/scripts/brains/walrusbrain.lua#L62-L76)、[首个可见候选](../../../../raw/current/scripts/simutil.lua#L31-L42)、[食物周边的检查](../../../../raw/current/scripts/simutil.lua#L233-L237)、[海象的角色标签](../../../../raw/current/scripts/prefabs/walrus.lua#L139-L144)、[缓冲有效性](../../../../raw/current/scripts/bufferedaction.lua#L39-L47)

## 验证记录

- Steam build 26474873 静态核对优先级、光照阶段、跟随与返营条件、地面取食。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|行为树索引]]。
