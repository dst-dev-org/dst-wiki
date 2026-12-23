---
title: "小丑（balatro_machine）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "Balatro 地标实显小丑。站立互动开一局五张牌，选小丑后有两次弃换或跳过机会。结算按段位给奖励，已选小丑但提前离开可触发惩罚。"
aliases: ["balatro_machine", "小丑", "JIMBO", "Balatro 机器", "小丑怎么玩", "小丑奖励", "小丑扑克牌"]
tags: [prefab, worldgen, loot, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/balatro_machine.lua", "prefabs/balatro_util.lua", "prefabs/balatro_score_utils.lua", "components/activatable.lua", "components/combat.lua", "components/playingcardsmanager.lua", "components/retrofitforestmap_anr.lua", "stategraphs/SGwilson.lua", "actions.lua", "componentactions.lua", "map/forest_map.lua", "map/static_layouts/balatro.lua", "util.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小丑（balatro_machine）

## 快速判断

- 小丑在可启动时接受站立互动。牌局开始发五张牌和三个小丑选项，选定一个后有两次弃换或跳过机会。完成后退出牌局，按最终段位排奖励。[挂载](../../../raw/current/scripts/prefabs/balatro_machine.lua#L729-L747) [初始牌局](../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L237) [操作与计分](../../../raw/current/scripts/prefabs/balatro_machine.lua#L565-L635) [结束](../../../raw/current/scripts/prefabs/balatro_machine.lua#L508-L536)
- 提前退出分两种。尚未选小丑时走无奖励收尾。选过小丑、尚无最终段位时走逃跑惩罚，可能刷敌人。具体是否生成还取决于对应世界设置和可走落点。[退出分流](../../../raw/current/scripts/prefabs/balatro_machine.lua#L508-L536) [惩罚表](../../../raw/current/scripts/prefabs/balatro_machine.lua#L51-L57) [落点及设置](../../../raw/current/scripts/prefabs/balatro_machine.lua#L138-L193)

## 注册与互动

`balatro_machine` 单独注册，实显「小丑」。地表 `balatro` 生成映射和同名静态布景都使用该注册。旧世界补建在设置为 `never` 时跳过，进入放置分支后先试指定地皮再放宽。[注册](../../../raw/current/scripts/prefabs/balatro_machine.lua#L752) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L341720-L341722) [生成映射](../../../raw/current/scripts/map/forest_map.lua#L260-L261) [布景](../../../raw/current/scripts/map/static_layouts/balatro.lua#L56-L64) [补建禁用](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1229-L1233) [放置](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1274-L1287)

可启动时的 `ACTIVATE` 候选由 `inactive` 等门禁决定，执行再查组件。组件启动时先将自己置为不可再启动，机器记录当前使用者，再将玩家送入 `playingbalatro` 状态打开牌局。该状态每次更新要求能看见机器、且满足 3 距离检查，受火伤也会退场。关牌局或当前使用者实体移除都进入同一结算入口。[候选](../../../raw/current/scripts/componentactions.lua#L142-L155) [执行](../../../raw/current/scripts/actions.lua#L3096-L3108) [占用](../../../raw/current/scripts/components/activatable.lua#L48-L68) [开启牌局](../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L237) [弹窗与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7377-L7442) [关窗和移除接线](../../../raw/current/scripts/prefabs/balatro_machine.lua#L529-L551) [移除回调](../../../raw/current/scripts/prefabs/balatro_machine.lua#L729-L747)

## 弃换、段位与退出

服务器只接收当前使用者的牌局操作，只允许一次从三个给定选项中选小丑。初发与弃换都从本局牌堆移去已抽出的牌。选定小丑后可从第 1 轮推进到第 3 轮，零弃牌也消耗一轮。达到第 3 轮时，服务器记录最终段位，关闭才使用该段位触发结算。[候选和牌数](../../../raw/current/scripts/prefabs/balatro_util.lua#L38-L54) [抽出并移除](../../../raw/current/scripts/util.lua#L301-L309) [初发](../../../raw/current/scripts/prefabs/balatro_machine.lua#L225-L231) [消息与换牌](../../../raw/current/scripts/prefabs/balatro_machine.lua#L544-L635) [关闭发奖](../../../raw/current/scripts/prefabs/balatro_machine.lua#L508-L536)

机器工厂每次创建空的本局状态，并无本局数据的存读档接线。结算通过实体上的延时任务走完，读档不会恢复上一局的牌、用户或未执行的发奖排程。[初始化](../../../raw/current/scripts/prefabs/balatro_machine.lua#L723-L752) [排程](../../../raw/current/scripts/prefabs/balatro_machine.lua#L172-L216) [会话清理](../../../raw/current/scripts/prefabs/balatro_machine.lua#L496-L536)

## 普通奖励、惩罚与实体牌

段位 1–8 的分数下限依次为 0、120、150、200、400、600、1000、1400，取满足的最高档。正常奖励表依次是敌人、两组建材、两组香蕉类、2 金块、8 金块、宝石与 12 金块。第 1 段位的敌人和提前逃跑惩罚都在[[reference/prefabs/bee-fireflies|杀人蜂]]、猎犬、蜘蛛之间先随机挑一组，再查对应开关。杀人蜂两组表分别请求 4 只与 2 只。开关为假时跳过该组，不重抽，单件找不到可走点也跳过。生成回调向生物的战斗组件传入 `inst.doer`，但此工厂把使用者写在 `_currentgame.user`，未设置该目标字段。[段位表](../../../raw/current/scripts/prefabs/balatro_util.lua#L19-L30) [取最高档](../../../raw/current/scripts/prefabs/balatro_score_utils.lua#L119-L125) [各项与逃跑表](../../../raw/current/scripts/prefabs/balatro_machine.lua#L35-L57) [落点与战斗调用](../../../raw/current/scripts/prefabs/balatro_machine.lua#L138-L169) [组别和世界设置判定](../../../raw/current/scripts/prefabs/balatro_machine.lua#L172-L193) [使用者字段](../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L237) [战斗目标判定](../../../raw/current/scripts/components/combat.lua#L471-L480)

普通段位 4–8 在世界有扑克牌管理器时追加一段发牌奖励。发放与段位同数量的面朝下实体牌，段位 6–8 额外再发一张和一张 Balatro 唱片。放置实体牌和唱片的回调直接使用查得的偏移量，未提供找不到落点时的回退。无实体牌奖励的分支可在普通奖励实际生成前重新开放机器。有实体牌奖励时，机器在发牌回调走到结束时重新开放。[追加条件与排程](../../../raw/current/scripts/prefabs/balatro_machine.lua#L180-L216) [实体牌和唱片](../../../raw/current/scripts/prefabs/balatro_machine.lua#L91-L136) [创建面朝下的牌](../../../raw/current/scripts/components/playingcardsmanager.lua#L124-L140)

招呼玩家与奖励对话见 [[reference/stategraphs/SGbalatro_machine|小丑状态图]]。

## 验证记录

- 整页基线为 Steam build 26474873，覆盖机器注册、名称、生成入口、玩家状态、弃换和关闭、奖励门禁、重新开放时序与本局状态范围。用 26797476 定向核对 `STRINGS.NAMES.BALATRO_MACHINE` 译名和挂图入口。
- 未覆盖全部小丑牌技能、界面表现和联机实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
