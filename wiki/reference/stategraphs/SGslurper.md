---
title: "啜食者状态图（SGslurper）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查啜食者的滚击、接续跳扑、头部装备复查与死亡掉落帧。"
aliases: ["SGslurper", "啜食者状态图", "啜食者滚击", "啜食者跳扑帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurper.lua", "stategraphs/SGslurper.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/inventory.lua", "components/inventoryitem.lua", "entityscript.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 啜食者状态图（SGslurper）

## 快速判断

[[reference/prefabs/slurper|啜食者]]主模拟用 `SGslurper`，内名 `slurper`，初态 `idle`。装备结算不使用滚击入态保存目标，而是在跳扑第 24 帧重新读战斗目标。 [宿主挂载](../../../raw/current/scripts/prefabs/slurper.lua#L339-L346) · [图定义](../../../raw/current/scripts/stategraphs/SGslurper.lua#L366) · [装备复核](../../../raw/current/scripts/stategraphs/SGslurper.lua#L117-L132)

## 从滚击到头部装备

| 环节 | 门禁与执行 |
|---|---|
| 进入滚击 | 通用 `doattack` 接收存活且不忙的实体，非电击的受击态可例外。入态停步，关闭地面速度倍率，开始攻击并播 `atk`。第 20 帧按当前面对方向设速度覆盖 20。离态会停滚动声、清覆盖并恢复地面速度倍率。 [攻击事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [进入与第 20 帧](../../../raw/current/scripts/stategraphs/SGslurper.lua#L173-L199) |
| 滚击第 30 帧 | 读现在的 combat 目标，先要求引用有效，距其严格小于 2 才尝试普通命中。对这个引用另作 `HatTest`，通过便接跳扑。接跳扑这一检查没有重复第一个距离门，也不依赖本次普通命中成功。 [第 30 帧](../../../raw/current/scripts/stategraphs/SGslurper.lua#L201-L216) · [命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1090) · [戴帽条件](../../../raw/current/scripts/prefabs/slurper.lua#L82-L94) |
| 跳扑 | `headslurp` 第 8 帧前冲，第 23 帧清覆盖并停步。第 24 帧再次读当时的战斗目标，要求有效、严格小于 2 且通过 `HatTest`，随后尝试掉旧帽、装活体。掉帽和装入是先后两个调用，都可能被各自条件挡下。 [跳扑](../../../raw/current/scripts/stategraphs/SGslurper.lua#L97-L146) · [距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [掉落门禁](../../../raw/current/scripts/components/inventory.lua#L721-L731) · [装备门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1281) |
| 进装备槽与跳扑收尾 | 实际装备会先把活体放入库存并停止场景内的动画、脑与图更新，跳扑的 `animover` 回调本身仍配置为 `headslurpmiss`。场景内确实走到该收尾态时，动画完按 `shouldburp` 选嘲讽或打嗝。装备回调置该标志，打嗝入态清标志。 [装备与移场](../../../raw/current/scripts/components/inventory.lua#L1364-L1366) · [入库](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360) · [场景停用与恢复](../../../raw/current/scripts/entityscript.lua#L348-L413) · [停止与重启状态图](../../../raw/current/scripts/stategraph.lua#L707-L731) · [跳扑收尾与打嗝](../../../raw/current/scripts/stategraphs/SGslurper.lua#L80-L94) · [失败动作](../../../raw/current/scripts/stategraphs/SGslurper.lua#L135-L170) · [标志设置](../../../raw/current/scripts/prefabs/slurper.lua#L164-L173) |

## 灯光、死亡与重生

- 睡前第 7 帧关灯，回到 `idle` 入态开灯。图里还有一条第 5 帧开灯配置写在 `endtimeline`，该共用睡眠构造器的唤醒状态读取 `waketimeline`，因此这条配置不执行。 [空闲开灯](../../../raw/current/scripts/stategraphs/SGslurper.lua#L18-L29) · [睡眠配置](../../../raw/current/scripts/stategraphs/SGslurper.lua#L344-L360) · [共用睡醒消费](../../../raw/current/scripts/stategraphs/commonstates.lua#L1203-L1267)
- 受击状态停步并记录受击恢复起点。死亡入态停步、卸碰撞，第 12 帧播死亡声，第 60 帧播爆声并 `DropLoot`。清醒时遗迹生成器可另送新体进 `ruinsrespawn`，播出生动画后回空闲。 [受击和死亡](../../../raw/current/scripts/stategraphs/SGslurper.lua#L228-L265) · [新体入口](../../../raw/current/scripts/prefabs/slurper.lua#L412-L417) · [重生状态](../../../raw/current/scripts/stategraphs/SGslurper.lua#L329-L340)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
