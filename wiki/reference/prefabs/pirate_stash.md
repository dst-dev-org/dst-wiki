---
title: "海盗宝藏（pirate_stash）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "海盗宝藏的原版显示名是 X。森林当前宝藏可由读地图或收编海盗船物品触发创建，挖掘后逐槽抛出尚在库存的财物，再清除世界引用。"
aliases: ["pirate_stash", "X", "海盗宝藏", "海盗藏宝点", "怎么挖海盗宝藏", "海盗宝藏有什么", "海盗藏宝点在哪里"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pirate_stash.lua", "prefabs/forest.lua", "prefabs/stash_map.lua", "prefabs/blueprint.lua", "components/piratespawner.lua", "components/inventory.lua", "components/workable.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海盗宝藏（pirate_stash）

## 快速判断

- 读[[reference/prefabs/stash-map|海盗地图]]指向当前藏宝点。用铲挖 `X` 可取宝藏库存。挖开后物品在一小段时间内逐槽抛出，全部排程完成才移除该实体。[显示名](../../../raw/current/scripts/languages/chinese_s.po#L349765-L349767) [取目标](../../../raw/current/scripts/prefabs/stash_map.lua#L6-L12) [挖掘及抛出](../../../raw/current/scripts/prefabs/pirate_stash.lua#L21-L63)

## 藏宝点的生成与位置

`pirate_stash` 的简中基础名为「X」。原版森林分片的海盗生成器保存一个当前藏宝点。读地图取得目标时，如果没有当前点会创建并生成初始战利品。海盗船消失时收编船上财物也会取当前点，可以先于读地图创建。同一当前点会复用，直到宝藏移除时清掉世界引用。[注册](../../../raw/current/scripts/prefabs/pirate_stash.lua#L245) [显示名](../../../raw/current/scripts/languages/chinese_s.po#L349765-L349767) [森林组件](../../../raw/current/scripts/prefabs/forest.lua#L649) [地图调用](../../../raw/current/scripts/prefabs/stash_map.lua#L6-L12) [退船收编](../../../raw/current/scripts/components/piratespawner.lua#L46-L73) [平台实体分流](../../../raw/current/scripts/components/piratespawner.lua#L93-L112) [创建与复用](../../../raw/current/scripts/components/piratespawner.lua#L621-L636) [移除清引用](../../../raw/current/scripts/prefabs/pirate_stash.lua#L151-L155)

选址随机找一个视觉地表的地图节点中心，沿随机方向每次走 4 单位，直到第一个非视觉地表点。只有该点周围严格小于 40 单位内没有可见的活玩家，才接受这次搜索。最终藏宝位置沿该方向往回退两步，玩家检查施加在回退前的点。[选址](../../../raw/current/scripts/components/piratespawner.lua#L516-L547) [玩家查询](../../../raw/current/scripts/simutil.lua#L143-L157)

## 战利品与满仓

- 新点固定抽棕榈松果树鳞片和香蕉，各 2–4 件。树果酱、金块各有 30% 另抽 2–4 件，香蕉奶昔有 50% 抽 1–3 件。鱼肉干先掷 50% 进入追加，进入后从 3–6 次中每次掷 30% 添一件。铲子先掷 20%，命中再以 20% 选黄金铲子，否则给普通铲子。[[reference/prefabs/pirate_flag_pole#世界生成与学习建造|月亮码头海盗旗]]和波莉·罗杰的帽子的专属蓝图各有独立 50% 抽取机会。[数量和物品表](../../../raw/current/scripts/components/piratespawner.lua#L553-L618) [蓝图工厂](../../../raw/current/scripts/prefabs/blueprint.lua#L225-L244)
- 海盗船消失时，可收编船上的物品、船容器和[[reference/prefabs/powder-monkeys#海盗船派生与大副发令|海盗]]库存。不可捡、不可放容器、只能入随身口袋、带 `personal_possession` 标签或受诅咒的物品走清除分支。带 `irreplaceable` 的物品豁免清除，也不入藏。宝藏库存默认 30 槽，腐坏与温度速率倍率设为 0。[物品筛选](../../../raw/current/scripts/components/piratespawner.lua#L21-L73) [平台分流](../../../raw/current/scripts/components/piratespawner.lua#L93-L112) [容量和保存组件](../../../raw/current/scripts/prefabs/pirate_stash.lua#L220-L228) [默认槽数](../../../raw/current/scripts/tuning.lua#L6730)
- 溢出时从轮转槽位起寻找可腾空的位置，优先保留现有不可替代物品和仍只有一份的两种重要蓝图。蓝图按 `prefab == "blueprint"` 及 `recipetouse` 查重，专属蓝图工厂共用的基础构造会设置该实体名。找到可替换的旧件即移除旧件并尝试装入剩余物。整圈都是保留项时，新增普通剩余物会被移除。[蓝图名](../../../raw/current/scripts/prefabs/blueprint.lua#L104-L125) [两种配方白名单](../../../raw/current/scripts/prefabs/pirate_stash.lua#L11-L17) [查重与清满仓](../../../raw/current/scripts/prefabs/pirate_stash.lua#L67-L129) [轮转更新](../../../raw/current/scripts/prefabs/pirate_stash.lua#L143-L149)

## 挖掘与读档

宝藏设置 1 点 `DIG`，第一次触发作业回调就隐藏实体，并给当时的各个已占槽分别排最长 0.8 秒的随机任务。抛出期间的新入槽也可加入队列。任务按槽查询届时仍在的物品，取出整个槽中物品再抛，最后一个任务兜底落下剩余库存并删宝藏。若一开始完全无占槽且挖掘期间也无新入槽，首个回调不会安排负责删宝藏的出货任务。[工作与入槽监听](../../../raw/current/scripts/prefabs/pirate_stash.lua#L230-L237) [作业回调时点](../../../raw/current/scripts/components/workable.lua#L148-L164) [出货延迟](../../../raw/current/scripts/prefabs/pirate_stash.lua#L9) [隐藏、任务与移除](../../../raw/current/scripts/prefabs/pirate_stash.lua#L21-L63) [入槽](../../../raw/current/scripts/prefabs/pirate_stash.lua#L143-L149)

已抛出的物品离开库存。挖掘过程中存档，宝藏保留剩余持久库存，读档由工厂恢复为可挖点，待抛任务重新由挖掘安排。轮转索引大于 1 时才写档。读档先恢复库存，逐槽入库会发 `itemget`，让构造时从 1 开始的索引推进。有保存索引时，随后用该值覆盖，且最多取当前容量。存档省略索引时沿用入库推进结果，可能从 1 变到其他槽。世界生成器另按 GUID 找回当前藏宝点。[宝藏存读](../../../raw/current/scripts/prefabs/pirate_stash.lua#L159-L167) [初始索引](../../../raw/current/scripts/prefabs/pirate_stash.lua#L211) [事件接线](../../../raw/current/scripts/prefabs/pirate_stash.lua#L235) [索引推进](../../../raw/current/scripts/prefabs/pirate_stash.lua#L143-L149) [库存存档](../../../raw/current/scripts/components/inventory.lua#L192-L205) [库存复原](../../../raw/current/scripts/components/inventory.lua#L293-L304) [入库发事件](../../../raw/current/scripts/components/inventory.lua#L1149-L1151) [加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021) [世界引用存档](../../../raw/current/scripts/components/piratespawner.lua#L809-L814) [世界引用回接](../../../raw/current/scripts/components/piratespawner.lua#L852-L854)

## 验证记录

- 已按 Steam build 26474873 核对注册、名称、藏宝点选址、退船收编、掉落、满仓和半途存读档。
- 未穷举地图边界采样、特殊物品被外部脚本直接塞入满仓的特殊路径或海盗袭击调度。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
