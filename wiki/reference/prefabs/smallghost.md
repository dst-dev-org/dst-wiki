---
title: "小惊吓（smallghost）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查墓碑小惊吓何时显身、如何接取或放弃寻物、听到完成前发生什么，以及任务如何随温蒂跨分片保存。"
aliases: ["smallghost", "小惊吓", "小幽灵", "温蒂寻物任务", "小惊吓消失", "小惊吓读档", "小惊吓放弃任务"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/smallghost.lua", "prefabs/gravestone.lua", "prefabs/wendy.lua", "components/questowner.lua", "componentactions.lua", "actions.lua", "languages/chinese_s.po", "components/playerprox.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小惊吓（smallghost）

## 快速判断

- 墓边可互动的寻物幽灵。想查玩具编号、放置与显形，见[[reference/prefabs/lost-toys|遗失玩具]]。想查头顶距离反馈，见[[reference/prefabs/hotcold_fx|冷热寻物指示]]。装饰墓碑出现的大惊吓见[[reference/prefabs/ghost|幽灵与大惊吓]]。
- 温蒂只能同时带一只参加任务。主动放弃立即解绑，保留未拾取的玩具。原小惊吓被移除时会清理仍在集合中的玩具。拾取和结束动画的具体结算见[[reference/stategraphs/SGsmallghost|小惊吓状态图]]，寻物与避战优先级见[[reference/mechanisms/ai/smallghostbrain|小惊吓行为树]]。

## 注册与构造

| 注册名 | 工厂与分端 | 差异与证据 |
|---|---|---|
| `smallghost` 小惊吓 | `fn` 先装同步动画、幽灵物理等，预置 `ghostkid` 与交互候选函数。主模拟挂 `SGsmallghost`、`smallghostbrain`，装跟随、位置、近距感应、任务、负理智光环、对话及拒收交易。 | 宿主是墓碑或任务领队，走 `LinkToHome` / `LinkToPlayer`。同文件的 `hotcold_fx` 由已有特效页承接。现有[[reference/components/ghostbabysitter|幽灵照看组件]]的恢复事件在小惊吓工厂没有挂接，实际任务绑定走跟随组件。 [构造分端](../../../raw/current/scripts/prefabs/smallghost.lua#L416-L450) · [绑定与组件](../../../raw/current/scripts/prefabs/smallghost.lua#L456-L532) · [双注册](../../../raw/current/scripts/prefabs/smallghost.lua#L573-L574) · [中文名](../../../raw/current/scripts/languages/chinese_s.po#L352475-L352477) |

## 墓碑显身与绑定

- [[reference/prefabs/gravestone|墓碑]]在日期变更时，先查在线玩家、自己的幽灵引用、随机与附近非任务小惊吓，再生成小惊吓并调用 `LinkToHome`。绑定会监听小惊吓移除以清墓碑记录，并记下当时的小惊吓位置。 [生成入口](../../../raw/current/scripts/prefabs/gravestone.lua#L21-L46) · [绑定](../../../raw/current/scripts/prefabs/smallghost.lua#L129-L147)
- 墓碑在生成回调中紧接着调用 `LinkToHome`。它读取 `playerprox.isclose` 缓存，初始值为假，默认目标模式只安排周期检测。因此这条刚生成的路径先移出场景，即使当时已有玩家在旁。感应配置为靠近 15、远离 17。检测到靠近时，若小惊吓在 limbo 就返回场景并按已知位置复位，随后以零延时任务进入 `appear`。离远且无跟随领袖时先播消失，动画回调才安排移出场景。 [生成与绑定顺序](../../../raw/current/scripts/prefabs/gravestone.lua#L36-L42) · [初绑读缓存](../../../raw/current/scripts/prefabs/smallghost.lua#L129-L147) · [初值](../../../raw/current/scripts/components/playerprox.lua#L127-L143) · [缓存访问](../../../raw/current/scripts/components/playerprox.lua#L173-L175) · [定时检测](../../../raw/current/scripts/components/playerprox.lua#L190-L196) · [默认模式接线](../../../raw/current/scripts/components/playerprox.lua#L224-L232) · [距离配置](../../../raw/current/scripts/prefabs/smallghost.lua#L496-L499) · [靠近](../../../raw/current/scripts/prefabs/smallghost.lua#L245-L259) · [离远](../../../raw/current/scripts/prefabs/smallghost.lua#L270-L277)

## 接取、终止和奖励

- 右键动作候选要求操作者带 `ghostlyfriend`。提交接取由[[reference/components/questowner|任务组件]]查操作者有领队组件、小惊吓尚无跟随领袖。该操作者带另一只任务幽灵时返回 `ONEGHOST`。每次成功接取都会检查实体的 `_toys`。字段尚未初始化才新建，已经存在的集合会保留。随后解绑墓碑、清 `home`、移除感应组件，登记 `player.questghost` 并开始跟随。每次接取均安排每 0.25 秒更新提示的任务，直接覆盖 `_hotcold_task` 字段。 [候选](../../../raw/current/scripts/componentactions.lua#L725-L729) · [客户端门禁](../../../raw/current/scripts/prefabs/smallghost.lua#L38-L40) · [动作提交](../../../raw/current/scripts/actions.lua#L5230-L5247) · [绑定领队](../../../raw/current/scripts/prefabs/smallghost.lua#L110-L127) · [接取与开局](../../../raw/current/scripts/prefabs/smallghost.lua#L149-L181) · [开局收尾](../../../raw/current/scripts/prefabs/smallghost.lua#L188-L229)
- 专用拾取从任务集合删掉该实体，种下幽魂花并让玩具侵蚀退场。每次 1 株，末件共 4 株。有对应第三级技能的任务领队时各次翻倍。玩具的移除事件回头检测集合是否已空，归空后的完成检查取消 `_hotcold_task` 当前指向的任务并清特效，再解绑并切结束状态。玩具被外部移除也能触发集合检查，种花仍由专用拾取处理。 [拾取与掉花](../../../raw/current/scripts/prefabs/smallghost.lua#L279-L322) · [玩具移除监听](../../../raw/current/scripts/prefabs/smallghost.lua#L188-L216) · [完成检查](../../../raw/current/scripts/prefabs/smallghost.lua#L86-L108)
- 主动放弃要求操作者仍是领袖。实体立即解绑、清动作及提示动画标志，任务组件按成功结果撤 `questing`。放弃不会清玩具或取消提示周期任务。随后重接会覆盖任务句柄，完成时只取消当前句柄。玩家死亡走解绑，清掉跟随和 `player.questghost`，仍保留 `questing`。因此客户端可继续给出放弃候选，但原玩家已不满足服务端的领袖条件。仍有绑定时若玩家实体被移除，迁移或存活不到 0.01 秒会直接移除小惊吓，否则先播消散。小惊吓实际移除时侵蚀余下玩具。 [解绑](../../../raw/current/scripts/prefabs/smallghost.lua#L71-L84) · [完成时取消](../../../raw/current/scripts/prefabs/smallghost.lua#L86-L108) · [接取续设与主动放弃](../../../raw/current/scripts/prefabs/smallghost.lua#L223-L243) · [标签](../../../raw/current/scripts/components/questowner.lua#L1-L7) · [主动放弃验证](../../../raw/current/scripts/components/questowner.lua#L66-L84) · [界面候选](../../../raw/current/scripts/componentactions.lua#L725-L729) · [玩家死亡与移除](../../../raw/current/scripts/prefabs/smallghost.lua#L462-L473) · [小惊吓移除](../../../raw/current/scripts/prefabs/smallghost.lua#L261-L268)

## 存档与分片

小惊吓记录余下玩具的存档记录、原分片与发型。任务绑定的小惊吓不随世界普通实体存档，温蒂保存 `questghost` 的记录并在加载后恢复绑定。在原分片读档时按记录尝试生成玩具，只登记成功生成的玩具并监听其移除。异分片恢复时保留 `_toy_datas` 和原分片标记。如果在异分片恢复后主动放弃、再接取，`_toys` 仍未初始化时可在当前分片生成新一批。 [保存](../../../raw/current/scripts/prefabs/smallghost.lua#L331-L342) · [分片与发型](../../../raw/current/scripts/prefabs/smallghost.lua#L363-L366) · [读档分流](../../../raw/current/scripts/prefabs/smallghost.lua#L368-L396) · [按记录生成可失败](../../../raw/current/scripts/mainfunctions.lua#L464-L477) · [重接建集条件](../../../raw/current/scripts/prefabs/smallghost.lua#L149-L160) · [温蒂接回](../../../raw/current/scripts/prefabs/wendy.lua#L324-L347)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。静态核对 `smallghost` 注册与组件、墓碑显身、接取放弃、玩具清理和分片恢复入口。动画资源和跨分片的运行表现未检。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
