---
title: "小惊吓的遗失玩具（lost_toy_N）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "十种遗失玩具是温蒂的小惊吓任务地面目标。接任务后生成一批不同玩具，找到后由配对的小惊吓拾取并种下幽魂花。同分片读档按剩余记录重建，跨分片先保存记录。"
aliases: ["lost_toy_1", "lost_toy_2", "lost_toy_7", "lost_toy_10", "lost_toy_11", "lost_toy_14", "lost_toy_18", "lost_toy_19", "lost_toy_42", "lost_toy_43", "遗失的玻璃球", "多愁善感的卡祖笛", "珍视的抽线陀螺", "缺少的牙齿", "珍贵的玩具机器人", "妈妈最爱的茶杯", "宝贵的玩具木马", "最爱的陀螺", "装错的玩具眼镜蛇", "宠爱的鳄鱼玩具", "遗失玩具", "失落的玩具", "温蒂找玩具", "小惊吓寻物", "小惊吓怎么交玩具", "小惊吓跨分片"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lost_toys.lua", "prefabs/smallghost.lua", "prefabs/wendy.lua", "prefabs/gravestone.lua", "prefabs/trinkets.lua", "prefabs/snowman.lua", "brains/smallghostbrain.lua", "stategraphs/SGsmallghost.lua", "components/playerprox.lua", "components/colourtweener.lua", "componentactions.lua", "actions.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小惊吓的遗失玩具（lost_toy_N）

## 快速判断

- 温蒂对墓地冒出的小惊吓发起寻物后，跟着它的提示接近玩具。要靠近到任务领队离玩具小于 2 单位，由配对的小惊吓尝试拾取。第一次至倒数第二次拾取各长一株幽魂花，最后一次共四株，对应技能可把各次产量翻倍。[接任务](../../../raw/current/scripts/componentactions.lua#L725-L729)、[拾取门禁](../../../raw/current/scripts/brains/smallghostbrain.lua#L17-L45)、[距离参数](../../../raw/current/scripts/tuning.lua#L4794)、[掉花](../../../raw/current/scripts/prefabs/smallghost.lua#L279-L322)
- 十种任务实体各有独立注册和简中实显，共用同号奇珍杂件的动画外观。找可装包的普通物品见 [[reference/prefabs/trinkets|奇珍杂件]]。[任务实体](../../../raw/current/scripts/prefabs/lost_toys.lua#L64-L94)、[普通物品](../../../raw/current/scripts/prefabs/trinkets.lua#L142-L155)

## 十种遗失玩具

工厂遍历固定编号表，拼出十个 `lost_toy_N` 注册。各注册直接用自己的简中名称键。任务实体挂检查和接近感应，共用同编号动画，带永久 `haunted` 标签且没有物品栏组件。普通 `trinket_N` 另挂物品栏、堆叠和交易组件。[编号表](../../../raw/current/scripts/prefabs/lost_toys.lua#L6-L18)、[注册循环](../../../raw/current/scripts/prefabs/lost_toys.lua#L99-L107)、[外观和组件](../../../raw/current/scripts/prefabs/lost_toys.lua#L64-L94)、[普通物品外观](../../../raw/current/scripts/prefabs/trinkets.lua#L100-L111)、[普通物品组件](../../../raw/current/scripts/prefabs/trinkets.lua#L142-L155)

| 注册 | 简中实显与译名锚 |
|---|---|
| `lost_toy_1` | [遗失的玻璃球](../../../raw/current/scripts/languages/chinese_s.po#L347565-L347567) |
| `lost_toy_2` | [多愁善感的卡祖笛](../../../raw/current/scripts/languages/chinese_s.po#L347595-L347597) |
| `lost_toy_7` | [珍视的抽线陀螺](../../../raw/current/scripts/languages/chinese_s.po#L347610-L347612) |
| `lost_toy_10` | [缺少的牙齿](../../../raw/current/scripts/languages/chinese_s.po#L347570-L347572) |
| `lost_toy_11` | [珍贵的玩具机器人](../../../raw/current/scripts/languages/chinese_s.po#L347575-L347577) |
| `lost_toy_14` | [妈妈最爱的茶杯](../../../raw/current/scripts/languages/chinese_s.po#L347580-L347582) |
| `lost_toy_18` | [宝贵的玩具木马](../../../raw/current/scripts/languages/chinese_s.po#L347585-L347587) |
| `lost_toy_19` | [最爱的陀螺](../../../raw/current/scripts/languages/chinese_s.po#L347590-L347592) |
| `lost_toy_42` | [装错的玩具眼镜蛇](../../../raw/current/scripts/languages/chinese_s.po#L347600-L347602) |
| `lost_toy_43` | [宠爱的鳄鱼玩具](../../../raw/current/scripts/languages/chinese_s.po#L347605-L347607) |

## 接取、放置与线索

1. 墓碑可在日变更时尝试生成 `smallghost`，简中显示「小惊吓」。通常的右键接任务候选检查 `ghostlyfriend`，温蒂有这个标签。提交时要求操作者有领队组件、小惊吓没有领队，玩家若已经带着另一只小惊吓，会返回 `ONEGHOST`。接下后，小惊吓离墓、绑定任务玩家并跟随。[墓碑生成](../../../raw/current/scripts/prefabs/gravestone.lua#L21-L46)、[小惊吓名称](../../../raw/current/scripts/languages/chinese_s.po#L352475-L352477)、[温蒂标签](../../../raw/current/scripts/prefabs/wendy.lua#L153)、[动作候选](../../../raw/current/scripts/componentactions.lua#L725-L729)、[候选门禁](../../../raw/current/scripts/prefabs/smallghost.lua#L38-L40)、[动作提交](../../../raw/current/scripts/actions.lua#L5230-L5241)、[领队及接取检查](../../../raw/current/scripts/prefabs/smallghost.lua#L110-L127)、[开局检查](../../../raw/current/scripts/prefabs/smallghost.lua#L149-L160)
2. 尚无任务玩具集合时，洗牌后取互不重复的 3–5 个编号。技能 `wendy_smallghost_2` 加 3 个。默认以小惊吓为起点找距 125 的可走中心偏移，`wendy_smallghost_1` 改为 75，找不到就保留原点为中心。各玩具再在中心周围按方向找可走点，找不到该件的偏移便放在中心。每个玩具按实体引用登记到自己的小惊吓。[选型与放置](../../../raw/current/scripts/prefabs/smallghost.lua#L158-L216)、[数值](../../../raw/current/scripts/tuning.lua#L4776-L4787)
3. 小惊吓用领队到最近剩余玩具的距离驱动 [[reference/prefabs/hotcold_fx|头顶提示]]。小于 40 单位时可近程搜寻，40 至 180 单位可走方向提示。玩具显形由自身的接近组件驱动，进入与离开的阈值都用 5.5，任一符合组件可见性条件的玩家靠近都能触发。透明度目标是 0.7，离开回到 0。时长计算在该实现中只接收颜色的首个返回值，默认红分量为 1，靠近时非正时长直接设置目标，离开时以正时长过渡。[头顶提示](../../../raw/current/scripts/prefabs/smallghost.lua#L46-L69)、[方向提示](../../../raw/current/scripts/brains/smallghostbrain.lua#L47-L75)、[搜寻](../../../raw/current/scripts/brains/smallghostbrain.lua#L100-L109)、[数值](../../../raw/current/scripts/tuning.lua#L4789-L4797)、[玩具接近接线](../../../raw/current/scripts/prefabs/lost_toys.lua#L82-L94)、[可见玩家分支](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[靠近的可见性筛选](../../../raw/current/scripts/simutil.lua#L64-L85)、[远离的范围筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[目标和渐变公式](../../../raw/current/scripts/prefabs/lost_toys.lua#L19-L44)、[颜色返回值顺序](../../../raw/current/scripts/prefabs/snowman.lua#L288-L291)、[非正时长结算](../../../raw/current/scripts/components/colourtweener.lua#L54-L79)

## 拾取、放弃与重登

- 接近条件按领队与玩具的距离判断。小惊吓自身不忙时，为其清单中最靠近领队的合格玩具发起拾取。状态图到动画结束才检查目标仍有效并调用 `PickupToy`。该函数重查任务集合按实体引用登记的那一件，移出集合、种幽魂花并让玩具退场。清单归空后的玩具移除回调触发结束检查，取消提示并解绑领队，小惊吓做完结束动画后离开。幽魂花后续用途见 [[reference/prefabs/ghost-remedies|幽魂花与灵体药剂]]。[选目标](../../../raw/current/scripts/brains/smallghostbrain.lua#L17-L45)、[动画结算](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L159-L188)、[收取和种花](../../../raw/current/scripts/prefabs/smallghost.lua#L279-L322)、[移除监听](../../../raw/current/scripts/prefabs/smallghost.lua#L188-L216)、[结束检查](../../../raw/current/scripts/prefabs/smallghost.lua#L86-L108)、[结束动画](../../../raw/current/scripts/stategraphs/SGsmallghost.lua#L226-L249)
- 当前领队可以放弃，立即解绑，玩具此刻仍跟原小惊吓的记录。原小惊吓若后来被移除，会逐件清掉仍在清单里的玩具。[放弃](../../../raw/current/scripts/prefabs/smallghost.lua#L231-L243)、[宿主移除](../../../raw/current/scripts/prefabs/smallghost.lua#L261-L268)
- 玩具实体本身标为不持久化。温蒂存档带任务中的小惊吓记录，小惊吓记录剩余玩具和原分片。温蒂读档时恢复小惊吓，小惊吓在原分片按记录重建剩余玩具和监听，随后由温蒂接回跟随关系。跨分片读档只保留原记录，返回原分片再重建。[玩具保存标志](../../../raw/current/scripts/prefabs/lost_toys.lua#L82-L94)、[温蒂存读档](../../../raw/current/scripts/prefabs/wendy.lua#L324-L347)、[玩具记录](../../../raw/current/scripts/prefabs/smallghost.lua#L331-L342)、[原分片字段](../../../raw/current/scripts/prefabs/smallghost.lua#L363-L366)、[读档分流](../../../raw/current/scripts/prefabs/smallghost.lua#L368-L396)

## 验证记录

- 以 Steam build 26474873 核对十个注册、官方译名、同号外观、任意玩家显形和配对小惊吓拾取、掉花以及分片存读。未运行游戏。
- 未覆盖不可走地形的全部选点表现、不同客户端的显形时间差和模组附加的接任务路径。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
