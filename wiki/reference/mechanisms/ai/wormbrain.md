---
title: "洞穴蠕虫行为树（wormbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查洞穴蠕虫候选家点、伏击返家、绕家牵引的取值差异，以及追击和拾食的优先级。"
aliases: ["wormbrain", "洞穴蠕虫行为树", "洞穴蠕虫怎么选家", "洞穴蠕虫觅食", "洞穴蠕虫返家伪装"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/worm.lua", "brains/wormbrain.lua", "brain.lua", "behaviours/leash.lua", "behaviours/chaseandattack.lua", "behaviours/standstill.lua", "behaviours/wander.lua", "components/eater.lua", "components/knownlocations.lua", "components/locomotor.lua", "stategraphs/SGworm.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴蠕虫行为树（wormbrain）

## 快速判断

[[reference/prefabs/worm|洞穴蠕虫]]主模拟装 `wormbrain`，根节点重评参数为 0.25 秒。带 `lure` 时优先停步。有家点后树才纳入惊慌、电围栏避险、家点牵引、返家伏击和觅食。没有家时，后备是追击、按当前位置游荡及站立。动作帧见[[reference/stategraphs/SGworm|洞穴蠕虫状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/worm.lua#L374-L375) · [根顺序](../../../../raw/current/scripts/brains/wormbrain.lua#L93-L117) · [停步](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L28)

## 家点、伏击与追击

- 家点由实体自己的每 3 秒任务找。按当前坐标检查最多 30 个偏移点，候选须通过地图 `IsAboveGroundAtPoint`，半径 7 内至少 3 个未处于 `INLIMBO` 的 `pickable`，且半径 30 内带 `worm` 的实体最多 1 个。首个满足的点写 `knownlocations.home`，后一次任务见已有点便取消。坐标由组件保存和恢复。 [选址](../../../../raw/current/scripts/prefabs/worm.lua#L177-L213) · [任务及起始时钟](../../../../raw/current/scripts/prefabs/worm.lua#L350-L367) · [坐标存读](../../../../raw/current/scripts/components/knownlocations.lua#L43-L69)
- `Leash` 在构建树时直接取家坐标传入。已有该点时，距它达到或超过 50 才启动，退到 35 内含边界即结束。若 `OnStart` 运行时没有家点，这次构建的牵引节点保留空值并失败，后来找到家点仍可进入有家分支，直到重建树时才会给牵引传入新坐标。返家和有家游荡则在运行时重读该值。追击两处都传 20 秒、50 距离，目标距蠕虫达到 50 或已开始的追击计时严格超过 20 秒会放弃。命中或落空事件会清计时。 [各处读点](../../../../raw/current/scripts/brains/wormbrain.lua#L93-L117) · [构建时机](../../../../raw/current/scripts/brain.lua#L205-L216) · [牵引捕获与执行](../../../../raw/current/scripts/behaviours/leash.lua#L1-L29) · [牵引边界](../../../../raw/current/scripts/behaviours/leash.lua#L35-L50) · [时间重置](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) · [放弃条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114) · [距离调值](../../../../raw/current/scripts/tuning.lua#L1171-L1179)
- 返家伏击必须先让更高节点退出，而且当时没有战斗目标、距 `lastluretime` 至少 30 秒并有家点。动作是目标实体为空的 `WALKTO`，位置用该家点，距离参数 5。成功回调派 `dolure`，不直接切图。本体的 `lastluretime` 初值是 0，从正式 `lure` 离态才改写，包含正常结束和被打断。 [动作门禁](../../../../raw/current/scripts/brains/wormbrain.lua#L18-L29) · [路径提交](../../../../raw/current/scripts/components/locomotor.lua#L1018-L1034) · [成功](../../../../raw/current/scripts/entityscript.lua#L1657-L1667) · [初值](../../../../raw/current/scripts/prefabs/worm.lua#L364-L367) · [离态更新](../../../../raw/current/scripts/stategraphs/SGworm.lua#L493-L516) · [冷却调值](../../../../raw/current/scripts/tuning.lua#L1175-L1179)

## 找食的顺序

| 顺序 | 请求及条件 |
|---|---|
| 1. 吃库存 | 若忙碌或上次成功吃食距今不足 30 秒，整个节点让位。可以吃的库存物优先排 `EAT`；库存满而找不到可吃物时，停止搜索。成功吃食才写食者的时间。 [节点门禁](../../../../raw/current/scripts/brains/wormbrain.lua#L41-L55) · [读计时](../../../../raw/current/scripts/components/eater.lua#L63-L69) · [完成写入](../../../../raw/current/scripts/components/eater.lua#L270-L284) · [间隔](../../../../raw/current/scripts/tuning.lua#L1178-L1179) |
| 2. 拾地面食物 | 在半径 15 的同一批候选内先扫拾取，要求存在严格超过 8 秒、可拾、未被持有、在有效地面且能吃。满足便发 `PICKUP`。 [搜索标签](../../../../raw/current/scripts/brains/wormbrain.lua#L31-L40) · [实体及动作](../../../../raw/current/scripts/brains/wormbrain.lua#L57-L74) · [搜索范围](../../../../raw/current/scripts/tuning.lua#L1173-L1174) |
| 3. 采摘，再收成 | 无地面食物候选才检查 `PICK`，排除与自己同注册名的目标，要求可互动且现在可摘。再无候选才向准备好收成的 `crop` 排 `HARVEST`。这两种候选不复用散落物的 8 秒、地面和食性检查。 [采摘和农作物](../../../../raw/current/scripts/brains/wormbrain.lua#L76-L90) |

## 验证记录

- Steam build 26474873 静态核对家点、优先级与委托执行。未实测地图障碍、掉线清场与寻路组合。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
