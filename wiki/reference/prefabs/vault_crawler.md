---
title: "辉光象鼻虫（vault_crawler）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查辉光象鼻虫如何从试炼吊灯落下、为何打到 1 血会缩壳，以及推动入槽、存档回接和钥石试炼计数。"
aliases: ["vault_crawler", "辉光象鼻虫", "圣殿象鼻虫", "辉光象鼻虫怎么出现", "辉光象鼻虫打不死", "辉光象鼻虫进插槽"]
tags: [prefab, creature, lifecycle, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_crawler.lua", "prefabs/archive_chandelier.lua", "prefabs/vault_key_trial.lua", "stategraphs/SGvault_crawler.lua", "components/map.lua", "components/combat.lua", "components/health.lua", "simutil.lua", "componentactions.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 辉光象鼻虫（vault_crawler）

## 快速判断

`vault_crawler` 实显「辉光象鼻虫」。主模拟装配[[reference/stategraphs/SGvault_crawler|状态图]]和[[reference/mechanisms/ai/vault_crawlerbrain|行为树]]。生命上限 1000、下限 1，普通伤害 40，尝试攻击／命中距离参数 1.2／1.9，命中弧 120°、周期 2 秒、走跑速度均为 3。把生命压到下限可使它缩壳以供推动。同厂的 `vault_crawler_socket` 由[[reference/prefabs/vault-fixtures-and-socket#辉光插槽|插槽条目]]承接。 [注册](../../../raw/current/scripts/prefabs/vault_crawler.lua#L596-L597) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L353999-L354002) · [实装](../../../raw/current/scripts/prefabs/vault_crawler.lua#L224-L271) · [参数](../../../raw/current/scripts/tuning.lua#L9567-L9574)

## 吊灯生成与试炼登记

- [[reference/prefabs/vault_refiner_pedestal#脉冲基座与杠杆|钥石试炼]]的四个供电点齐备且任务槽空闲后，才安排唤柱并尝试开启相应插槽，之后安排带对应吊灯的杠杆。在拉杆完成通知中，试炼找到同号[[reference/prefabs/archive_chandelier|蠕虫吊灯]]并调用 `DropCrawler`。有有效拉杆者时还向已记录、未死的戍卫塔建议该目标。 [启动和调度](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L251) · [杠杆放虫](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L141-L175)
- 吊灯第一次处理 `DropCrawler` 才开始 `fall`。到该动画结束，从吊灯水平位置、`y=0` 生成象鼻虫，令其进 `spawn` 并发 `ms_vaultcrawler_dropped`。试炼撤该格吊灯跟踪、改登记虫，给它试炼守卫标签与暗影伤害修正。旧吊灯若已模拟休眠就直接移除，清醒则接续 `fall_pst`、`withdraw` 或在这段期间休眠时移除。 [吊灯坠落和清除](../../../raw/current/scripts/prefabs/archive_chandelier.lua#L477-L515) · [替换登记](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L467-L477) · [守卫修正](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L189-L196)

## 索敌与缩壳

- 每 3 秒重选，有状态图时找与自己同为「在核心宝库／不在核心宝库」的最近可见活玩家，没有另设最大距离，也不在此筛 `CanTarget`。最近候选可被战斗组件拒绝，该次不会改试次近者。这条布尔比较用 `VAULT` 房间集，门厅有不同的判定函数。留敌再查 `CanTarget` 和同一布尔条件，战斗外层仍可拒绝。本体受击回调只用有效且符合房间集条件的攻击者设敌，对带 `vault_crawler_dropping` 的攻击者跳过设敌及分享。其余尝试向基准半径 30 内仍有状态图的同族分享，最多计 4 次接受建议。试炼的另一条 `attacked` 监听向在册戍卫塔转告。若攻击者是试炼守卫且当前未锁定受击者，就停止这一转告。伤害在通知前已处理，本体监听仍各走自己的条件。 [重选、留敌和受击](../../../raw/current/scripts/prefabs/vault_crawler.lua#L10-L54) · [装配](../../../raw/current/scripts/prefabs/vault_crawler.lua#L231-L265) · [房间集定义](../../../raw/current/scripts/components/map.lua#L1565-L1573) · [通用重选](../../../raw/current/scripts/components/combat.lua#L248-L271) · [留敌外层](../../../raw/current/scripts/components/combat.lua#L309-L343) · [分享](../../../raw/current/scripts/components/combat.lua#L188-L238) · [伤害结算](../../../raw/current/scripts/components/combat.lua#L669-L685) · [受击通知](../../../raw/current/scripts/components/combat.lua#L715-L720) · [试炼分享](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L484-L499)
- 生命扣至下限时由通用组件钳到 1 并派 `minhealth`。图接该事件走缩壳，受击态在第 14 帧检查血量或打开后续缩壳条件。活体未装掉落组件，也没有普通死亡掉表；状态图的 `death` 事件入口也是缩壳分支。缩壳后可右键 `START_PUSHING`，实际动作要求推物组件仍在且无人正在推。 [生命下限和事件](../../../raw/current/scripts/components/health.lua#L566-L591) · [宿主组件](../../../raw/current/scripts/prefabs/vault_crawler.lua#L224-L257) · [图分派](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L3-L34) · [受击帧](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L299-L339) · [右键入口](../../../raw/current/scripts/componentactions.lua#L708-L712) · [动作](../../../raw/current/scripts/actions.lua#L6195-L6204)

## 滚动入槽、解除与读档

- 滚动时每次更新在 0.7 内查找可见且带可入槽标签的插槽。入 `socketed` 先让滚动态离态清理，再由本体撤状态图、停脑、加 `notarget`、设无敌并清敌。随后关物理、移到插槽中心，再把插槽设为占位。虫仍是同一实体，检查显示 `SOCKETED`。解除入槽时，给有效插槽退回空位，再恢复虫的物理、状态图和脑，从 `hide_idle` 继续。虫移除也会给有效插槽退回空位。 [滚动找槽](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L565-L617) · [近槽与虫状态](../../../raw/current/scripts/prefabs/vault_crawler.lua#L100-L157) · [检查状态](../../../raw/current/scripts/prefabs/vault_crawler.lua#L172-L174) · [查找可见性](../../../raw/current/scripts/simutil.lua#L31-L42)
- 虫以无状态图记占位。读档回接时，已占位记录的虫在 0.2 内找带可入槽标签的插槽，找不到就不恢复占位；原插槽保存占位时自己也能在回接阶段找附近虫，直接走宿主入槽。两端以距离及标签寻找，未保存对方 GUID。试炼听插槽占位改变后重算，达到四份送电加四个占位时，若能取到已跟踪的 `middlering` 实体就点亮内圈；共享任务槽空闲时还会安排显现中央物件。进度回落时重写进度位，但这个重算函数没有关闭内圈的分支。运行期已安排的显现回调会检查中央托盘，执行时不重复算八项。 [虫端存读](../../../raw/current/scripts/prefabs/vault_crawler.lua#L159-L170) · [插槽端存读](../../../raw/current/scripts/prefabs/vault_crawler.lua#L513-L533) · [插槽占位事件](../../../raw/current/scripts/prefabs/vault_crawler.lua#L443-L475) · [八项和排程](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L71) · [槽位计数](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L115-L138) · [监听](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L255-L265)

## 验证记录

- Steam build 26474873 静态核对吊灯接入、战斗下限、推进入槽、存档回接与试炼计数。开槽碰撞和钥石后续流程由对应既有页面承接，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/mechanical-creatures-index|发条与机械生物]]。
