---
title: "被附身的尸体（player_hosted）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "洞穴暗影寄生死亡分支创建的敌对替身，继承玩家皮肤、身份与骷髅注册，自己执行战斗、存读档与死亡遗骸收尾。"
aliases: ["player_hosted", "被附身的尸体", "亡者分身", "暗影寄生玩家替身", "SpawnHostedPlayer", "hosted_userid"]
tags: [prefab, creature, lifecycle, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/player_hosted.lua", "prefabs/cave.lua", "prefabs/hats.lua", "components/shadowparasitemanager.lua", "components/skinner.lua", "components/inspectable.lua", "stategraphs/SGwilson.lua", "stategraphs/SGplayer_hosted.lua", "brains/hostedbrain.lua", "standardcomponents.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 被附身的尸体（player_hosted）

## 快速判断

- 职责与适用：暗影寄生死亡流程可生成这个独立联网敌怪。默认名称为「被附身的尸体」，本地玩家的 `userid` 匹配实体上的 `hosted_userid` 时改显示「亡者分身」。它的战斗和移动由主模拟组件、`SGplayer_hosted` 与 `hostedbrain` 执行。[名称路径](../../../raw/current/scripts/prefabs/player_hosted.lua#L48-L54) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L349820-L349827) [服务器工厂](../../../raw/current/scripts/prefabs/player_hosted.lua#L95-L130)
- 优先入口：查原版生成与交接走洞穴的 `shadowparasitemanager:SpawnHostedPlayer`。该方法为新实体装备寄生帽、复制原玩家身份与外观、写入落点并触发 `intro`。[洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L527) [生成与写入](../../../raw/current/scripts/components/shadowparasitemanager.lua#L381-L398) [装备入口](../../../raw/current/scripts/components/shadowparasitemanager.lua#L141-L147)
- 重要副作用：替身进入死亡态后把物品掉在地上并退出持久化，动画结束才尝试生成遗骸并移除自身。遗骸种类和玩家资料取决于地图点位、骷髅支持、生成与用户数据可用性。[死亡入态](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L102-L122) [死亡完成](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L127-L174)

## 注册与构造

| 注册名 | 工厂与端分界 | 主要数据 |
|---|---|---|
| `player_hosted` | `fn` 先创建 `Transform`、动画、声音、动态阴影、`Network` 和角色物理，设敌对标签、动画及名字回调。声明 `net_string` 后 `SetPristine`，非主模拟返回。主模拟挂组件和 AI。 | `skeleton_prefab` 初始为 `skeleton_player`，创建端可覆写。`hosted_userid` 是挂在替身自身 `GUID` 的同步字段；其写端是管理器和主模拟读档回调。默认显示名从 Prefab 名推导，匹配标识时使用 `displaynamefn` 覆盖。[工厂](../../../raw/current/scripts/prefabs/player_hosted.lua#L58-L97) [主模拟与注册](../../../raw/current/scripts/prefabs/player_hosted.lua#L99-L133) [写端](../../../raw/current/scripts/components/shadowparasitemanager.lua#L388-L392) [读档写入](../../../raw/current/scripts/prefabs/player_hosted.lua#L39-L43) [默认名](../../../raw/current/scripts/entityscript.lua#L840-L844) [名称优先级](../../../raw/current/scripts/entityscript.lua#L687-L692) |

## 生成、恢复与死亡

1. `SGwilson` 的死亡动画完成时，`hosted` 标志成立且世界挂有 `shadowparasitemanager` 才关闭当次普通骷髅候选，并调用 `SpawnHostedPlayer`。该函数先生成替身，生成失败即返回；成功则装备寄生帽、复制原玩家的 `skeleton_prefab`、`userid` 和皮肤，再把替身放到原玩家位置并发送 `intro`。替身自己的状态图在存活时接受该事件。[原版调用门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3859-L3867) [生成与交接顺序](../../../raw/current/scripts/components/shadowparasitemanager.lua#L381-L398) [替身事件](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L59-L63)
2. `OnSave` 写 `skeleton_prefab` 与 `hosted_userid:value()`，`OnLoad(data)` 在有数据时恢复这两项。`skinner:CopySkinsFromPlayer` 把衣物和皮肤应用到替身动画，并留下独立的复制来源数据，由 `skinner` 自己存取。[Prefab 存读档](../../../raw/current/scripts/prefabs/player_hosted.lua#L34-L44) [复制外观](../../../raw/current/scripts/components/skinner.lua#L683-L713) [皮肤组件存读](../../../raw/current/scripts/components/skinner.lua#L811-L831)
3. 替身死亡时，状态入口掉出库存，停止燃烧并设置 `persists = false`。死亡动画完成后，只有位置可通行且 `skeleton_prefab` 非空才尝试生成遗骸。支持玩家骷髅时先按 `skeleton_prefab` 生成。首选返回 `nil` 或当前不支持玩家骷髅时，尝试 `shallow_grave_player`。两个尝试都未生成实体时不留遗骸。生成成功先定位，再用 `hosted_userid` 查询 `TheNet:GetClientTableForUser`，取得数据才写死因说明与头像。遗骸分支结束后，代码生成 `die_fx` 并移除替身。遗骸归属见[[reference/prefabs/world-skeletons#矮坟|骷髅与矮坟]]。[入态](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L102-L122) [门禁与生成顺序](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L127-L139) [用户数据与清理](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L141-L174)

## 关联机制导航

| 对象 | 组装与消费者 | 证据 |
|---|---|---|
| [[reference/components/skinner]]、[[reference/components/inspectable]] | 主模拟 `skinner` 配为非玩家数据并复制原玩家皮肤；检查回调独立比较查看者与 `hosted_userid`，匹配返回状态键 `ME`。该键用于检查，名字由另一回调按 `ThePlayer` 决定。 | [组件与状态回调](../../../raw/current/scripts/prefabs/player_hosted.lua#L48-L54) [组件安装](../../../raw/current/scripts/prefabs/player_hosted.lua#L99-L107) [检查状态消费](../../../raw/current/scripts/components/inspectable.lua#L27-L39) |
| `sanityaura`、`locomotor`、`inventory`、`health`、`combat` | 给敌怪设置负理智光环、移动与库存、生命、仇恨和徒手伤害。装备寄生帽时，帽子的装备回调加 `shadowthrall_parasite_hosted` 标签并重设 `combat` 的两个目标回调。 | [工厂配置](../../../raw/current/scripts/prefabs/player_hosted.lua#L106-L120) [帽子回调](../../../raw/current/scripts/prefabs/hats.lua#L5625-L5643) |
| `burnable`、`propagator` | 主模拟 `MakeMediumBurnableCharacter` 添加两个组件，燃效挂 `torso`，传播器关闭接收热量。 | [挂载](../../../raw/current/scripts/prefabs/player_hosted.lua#L122) [helper](../../../raw/current/scripts/standardcomponents.lua#L264-L274) |
| `SGplayer_hosted`、`hostedbrain` | 替身自己的状态图接手 `intro`、死亡和受击。行为树启动时，`Ents[GUID]` 有对应实体才加入 `PARASITES` 并监听 `attacked` 和 `onremove`；行为树按优先级处理战斗和其他动作。停止时撤销 `PARASITES` 登记、清空 `reserved_target`，并移除上述两个回调。 | [安装](../../../raw/current/scripts/prefabs/player_hosted.lua#L127-L128) [事件](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L51-L68) [登记与监听](../../../raw/current/scripts/brains/hostedbrain.lua#L110-L118) [行为树节点](../../../raw/current/scripts/brains/hostedbrain.lua#L120-L136) [停止清理](../../../raw/current/scripts/brains/hostedbrain.lua#L139-L145) |
| [[reference/components/shadowparasitemanager]]、[[reference/prefabs/shadowthrall-parasite-centipede#游离面具与宿主切换|寄生面具与宿主切换]] | 原版由管理器发帽并装备。装备后的宿主身份及表现依赖寄生帽回调；工厂初态可从帽子接入分开检查。 | [发帽并装备](../../../raw/current/scripts/components/shadowparasitemanager.lua#L141-L147) [帽子写入](../../../raw/current/scripts/prefabs/hats.lua#L5625-L5643) |
| 动画资源 | 工厂声明 `player_basic`、`player_actions`、`player_shadow_thrall_parasite`，基础 bank/build 取 `wilson`。`intro` 状态播 `parasite_death_pst` 动画。 | [资源](../../../raw/current/scripts/prefabs/player_hosted.lua#L1-L5) [初始动画](../../../raw/current/scripts/prefabs/player_hosted.lua#L79-L85) [入场](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L85-L91) |

## 常见陷阱与限制

- 只通过注册工厂创建替身时，复制皮肤、身份、寄生帽及 `intro` 属于创建端的额外交接。定位正常原版表现时应核对 `SpawnHostedPlayer` 的完整调用条件。[注册](../../../raw/current/scripts/prefabs/player_hosted.lua#L124-L133) [创建端写入](../../../raw/current/scripts/components/shadowparasitemanager.lua#L381-L398)
- 用户数据取不到时，已经生成的遗骸保留位置，跳过写入说明和头像；这两个字段的写入条件与遗骸出现的条件各自判断。[死亡完成分支](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L132-L169)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核对替身注册、创建端交接、主模拟与客户端字段、角色名与检查状态、存读档与死亡收尾。
- 未覆盖：角色公共控制、预测与技能树，寄生体全套感染和玩家死亡门禁，替身 AI 的所有分支。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
