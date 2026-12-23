---
title: "赃物袋（klaus_sack）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "地表赃物袋平时由入冬排程，冬季盛宴有独立生成路径。用普通鹿角会弹骨片，袋未登记克劳斯也未登记真钥匙时引出战斗。袋已清除克劳斯登记时可用真钥匙开袋。"
aliases: ["klaus_sack", "赃物袋", "克劳斯的袋子", "赃物袋怎么开", "赃物袋什么时候出现", "用鹿角召唤克劳斯", "赃物袋有什么"]
tags: [prefab, worldgen, loot, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/klaus_sack.lua", "prefabs/forest.lua", "components/klaussackspawner.lua", "components/klaussacklock.lua", "components/klaussackloot.lua", "components/entitytracker.lua", "components/worldsettingstimer.lua", "stategraphs/SGklaus.lua", "tuning.lua", "worldsettings_overrides.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 赃物袋（klaus_sack）

## 快速判断

- 找袋看地表冬季和活动排程。交普通鹿角始终按错钥处理并弹骨片，是否引出克劳斯由袋记着的克劳斯和真钥匙决定。要取包裹，用「麋鹿茸」在袋不再登记克劳斯时开袋。[生成时机](../../../raw/current/scripts/components/klaussackspawner.lua#L172-L187) [活动初始化](../../../raw/current/scripts/components/klaussackspawner.lua#L202-L228) [真假钥匙](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L90) [钥匙译名](../../../raw/current/scripts/languages/chinese_s.po#L347070-L347072)

## 生成与离场

`klaus_sack` 实显「赃物袋」。原版地表挂生成组件，从已登记的鹿群生成点选址。先挑周围地块可行走、35 范围没有查询命中的玩家且附近无建筑的点。合格点只有带建筑的时，转取建筑数较少的记录，仍无选址就随机用一个登记点。最终对齐地皮中心，并处理半径 2 内建筑。有可工作组件就调用摧毁，其余直接移除。[注册](../../../raw/current/scripts/prefabs/klaus_sack.lua#L233) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347075-L347077) [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L654-L657) [生成点登记](../../../raw/current/scripts/components/klaussackspawner.lua#L135-L144) [选址与处理](../../../raw/current/scripts/components/klaussackspawner.lua#L28-L87)

- 平时入冬且无现存袋、无活动计时时，默认首排 1 个世界日再加不足 2 日的随机延迟。默认每冬安排 1 次，计数在排程时增加。冬季移除袋且仍有当冬名额时，按当前设置的重生延迟加生成延迟和随机量再排。`often` 档每冬 2 次，重生延迟 5 日，生成随机量沿用默认。`always` 档每冬 3 次，重生延迟 2 日，生成随机量不足 1 日，首次排程也用这项随机量。出冬停计时并清计数。计时器可由世界设置禁用。[排程计数](../../../raw/current/scripts/components/klaussackspawner.lua#L93-L110) [移除与入冬](../../../raw/current/scripts/components/klaussackspawner.lua#L146-L181) [计时接线](../../../raw/current/scripts/components/klaussackspawner.lua#L202-L216) [默认值](../../../raw/current/scripts/tuning.lua#L736-L741) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L384-L418) [禁用计时](../../../raw/current/scripts/components/worldsettingstimer.lua#L71-L79) [暂停判定](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100)
- 冬季盛宴初始化时，如无袋且无活动计时，会直接调用生成回调。世界设置的「从不」用来停计时，这条直接调用仍可尝试生成。活动中袋移除后默认排 20 个世界日。平时袋构造将过期日设为当前周期数加冬季长度，切换唤醒或休眠时检查是否离场。非活动、过期且没有登记克劳斯或真钥匙，才会删袋。[活动排程](../../../raw/current/scripts/components/klaussackspawner.lua#L146-L156) [直接生成](../../../raw/current/scripts/components/klaussackspawner.lua#L218-L226) [生成回调](../../../raw/current/scripts/components/klaussackspawner.lua#L93-L97) [期限、存读和检查](../../../raw/current/scripts/prefabs/klaus_sack.lua#L129-L173) [期限初始化](../../../raw/current/scripts/prefabs/klaus_sack.lua#L218-L228)

## 用鹿角与真钥匙

普通[[reference/prefabs/deer-antler#赃物袋交互|鹿角]]作为错钥会扣一件，弹骨片并使袋抖动。袋未登记克劳斯也未登记真钥匙时，才召出[[reference/prefabs/klaus#召出失鹿与脱战|克劳斯]]并命其生成宝石鹿。选点优先在较远的可走位置找附近玩家更少的点，再试近处，仍无选址则以袋位置为后备。无钥匙组件的物品不进入这一分支。[错钥与门禁](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L90) [召唤及选点](../../../raw/current/scripts/prefabs/klaus_sack.lua#L91-L125) [按结果扣一件](../../../raw/current/scripts/components/klaussacklock.lua#L18-L36)

克劳斯的死亡态执行第 27 帧时，若已脱链且 `persists` 仍为真，就抛出 `klaussackkey`「麋鹿茸」，并发事件让袋登记，详见[[reference/prefabs/klaus#死亡与结算|克劳斯死亡与结算]]。袋的实体跟踪在目标移除时清登记，读档按 GUID 重接，克劳斯尚存时重接掉钥监听。若用真钥匙时仍登记有克劳斯，就拒绝且保留钥匙。未登记克劳斯即可开袋，扣真钥匙，移除锁组件并安排退场。[第 27 帧](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L321) [登记与读档](../../../raw/current/scripts/prefabs/klaus_sack.lua#L139-L156) [跟踪与存读](../../../raw/current/scripts/components/entitytracker.lua#L20-L37) [GUID 重接](../../../raw/current/scripts/components/entitytracker.lua#L39-L64) [开袋与退场](../../../raw/current/scripts/prefabs/klaus_sack.lua#L55-L76)

## 开袋战利品

每次开袋取世界已预抽并存档的物品组，然后重抽下次。常规四组中，首组固定护身符、金块并以木炭补足 3–4 项。第二组护身符为 50%，第三组坎普斯背包为 10%，这两组仍给金块并以木炭补足。末组从首个首领物品池取一项、第三池取两个不同项，另有 50% 再从蓝图池取一项。[首领池](../../../raw/current/scripts/components/klaussackloot.lua#L1-L34) [四组抽取](../../../raw/current/scripts/components/klaussackloot.lua#L76-L80) [常规组](../../../raw/current/scripts/components/klaussackloot.lua#L103-L137) [取出重抽和存档](../../../raw/current/scripts/components/klaussackloot.lua#L139-L169)

冬季盛宴附两组，分别是四件挂饰，以及两份带电的羊奶配四份同款小姜饼或糖曲奇饼。该组食物的其他获取见[[reference/prefabs/wintersfeast-consumables#获取途径wintersfeast-门禁|冬季节庆耗材]]。每组在袋端打成一包。活动为 `gift`，平时为 `bundle`。[活动组](../../../raw/current/scripts/components/klaussackloot.lua#L82-L100) [选入本次](../../../raw/current/scripts/components/klaussackloot.lua#L139-L149) [打包和抛出](../../../raw/current/scripts/prefabs/klaus_sack.lua#L34-L50)

## 验证记录

- 已按 Steam build 26474873 核对注册、名称、两种生成排程、钥匙消费与包裹结算。
- 未逐项核验首领战斗和随机生成点的实机分布。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
