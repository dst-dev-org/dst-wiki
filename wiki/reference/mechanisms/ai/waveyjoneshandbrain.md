---
title: "波浪·琼斯手部行为树（waveyjoneshandbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查海上影手如何挑最近的船上设施、按理智出动作，以及预留与释放目标的边界。"
aliases: ["waveyjoneshandbrain", "波浪·琼斯手部行为树", "海浪之手拆补丁", "海浪之手起锚", "影手抢目标"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/waveyjones.lua, brains/waveyjoneshandbrain.lua, components/shadowhandspawner.lua, behaviours/doaction.lua, stategraphs/SGwaveyjoneshand.lua, components/anchor.lua, actions.lua, simutil.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 波浪·琼斯手部行为树（waveyjoneshandbrain）

## 快速判断

[[reference/prefabs/waveyjones|波浪·琼斯]]的操作手挂此脑。本体提供环境威胁，操作手挑船具并派缓冲动作。受困时整组停评，其余时候先尝试操作，失败时才站定。提交由[[reference/stategraphs/SGwaveyjoneshand|手部状态图]]负责。 [实装](../../../../raw/current/scripts/prefabs/waveyjones.lua#L256-L280) · [树节点](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L143-L155)

## 候选、理智和实际动作

- 有 `reactiondelay` 时直接返回。否则要求手当前所在平台有船体组件，以该平台中心和船体半径查 `boat_repaired_patch` 或 `structure` 的实体。已被世界预留者排掉，通过六类条件之一的实参才进入候选，再按手到候选实体的水平距离平方取最近项。预留用设施 GUID，和生成器用船 GUID 去重标记是两张表。 [选目标](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L58-L104) · [水平距离](../../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [按船去重](../../../../raw/current/scripts/components/shadowhandspawner.lua#L148-L161) · [设施预留](../../../../raw/current/scripts/components/shadowhandspawner.lua#L288-L302)
- 拿到候选先写 `inst.waveyjonestarget`、预留，再算平台周围的最低理智。查询只取船体范围内可见活玩家，有 `sanity` 才纳入，没读到低值按 1。此查询以位置为准，不检查这些玩家是否站在该平台。 [理智聚合](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L46-L56) · [玩家范围](../../../../raw/current/scripts/simutil.lua#L143-L157) · [实际先后](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L101-L125)

| 设施类别 | 脑端派单与动作结算 |
|---|---|
| 已修漏孔 | 有 `boatleak` 和修补标记，最低理智 ≤0.25 才构造 `UNPATCH`。执行先查目标与漏孔组件；没有战利品组件可直接返回成功。临时贴片回到小漏孔，其余可按贴片类别返物、恢复小漏孔，有修复生命量时可回扣船体生命。 [候选和阈值](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L28-L32) · [选动作](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L101-L110) · [执行](../../../../raw/current/scripts/actions.lua#L5384-L5422) |
| 船锚 | 要有锚组件、已落下且无切换标记，派 `RAISE_ANCHOR`，执行由锚登记手为起锚者，再由锚推进。 [锚筛选](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L22-L26) · [选动作](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L109-L111) · [执行](../../../../raw/current/scripts/actions.lua#L4893-L4895) · [锚端登记](../../../../raw/current/scripts/components/anchor.lua#L181-L200) |
| 转向舵与桅杆 | 舵要有组件且图内方向为 0，等概率派两种旋向，执行尝试设置 ±1。桅杆要收帆且未切换，派 `RAISE_SAIL` 请求展开。 [候选](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L10-L20) · [选动作](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L112-L121) · [升帆](../../../../raw/current/scripts/actions.lua#L4837-L4842) · [旋向](../../../../raw/current/scripts/actions.lua#L4980-L4992) |
| 火与燃料物件 | 通过通用筛选后，带 `fire` 标签的目标派熄灭时不受理智门限制。仅走特殊燃料分支时，候选要允许特殊熄灭、燃料比例大于 0，派动作还要最低理智 ≤0.5。执行时重新查燃烧和燃料。真正燃烧的物件若尚有燃料会降一档，否则调用熄灭，两种结果均返回成功。特殊燃料分支仍要允许特殊熄灭且燃料非空才降一档，该分支无显式成功返回。 [候选](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L34-L44) · [理智门](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L119-L125) · [通用动作](../../../../raw/current/scripts/actions.lua#L2880-L2891) |

## 预留释放

- 预留在动作分流之前。若最近候选只满足贴片或特殊燃料筛选但没过相应理智门，且无其它可派动作，这次 `DoAction` 失败，脑没有同时撤销该预留。后续选到别的目标时会覆盖手中引用，旧 GUID 可以留在世界表里。 [先预留后分流](../../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L88-L126) · [空动作失败](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43) · [世界表存取](../../../../raw/current/scripts/components/shadowhandspawner.lua#L288-L302)
- 操作手在短动作提交后、起锚态离态或实体移除时，清除当前引用所指的预留。此函数只操作当前目标。受困入态会清缓冲，但入态没有调用预留清除，若打断起锚则由起锚离态清理。 [清除函数](../../../../raw/current/scripts/prefabs/waveyjones.lua#L170-L175) · [手的移除接线](../../../../raw/current/scripts/prefabs/waveyjones.lua#L269-L275) · [短动作和起锚](../../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L98-L147) · [受困](../../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L174-L187)

## 验证记录

- Steam build 26474873 静态核对船内候选、理智分流、实际动作与预留。未运行游戏，未采样移动船的平台跟随或多手竞争。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物行为树]]。
