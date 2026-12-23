---
title: "木牌（propsign）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "猪王掷金小游戏抛出的手持木牌。玩家和精英猪的挥击状态会击退范围内的合格目标，命中后木牌碎裂。回合收场与读档也会安排销毁。"
aliases: ["propsign", "木牌", "猪王小游戏木牌", "猪王竞技场木牌"]
tags: [prefab, item, equipment, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/propsign.lua", "prefabs/pigking.lua", "brains/pigelitebrain.lua", "stategraphs/SGpigelite.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "components/minigame.lua", "components/inventoryitem.lua", "components/weapon.lua", "components/container.lua", "entityscript.lua", "actions.lua", "simutil.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 木牌（propsign）

## 快速判断

- [[reference/prefabs/pigking#金腰带与小游戏|猪王掷金小游戏]] 的临时道具。玩家可以捡起并装到手上挥击，竞技场精英猪也会主动寻找这类道具。[抛出](../../../raw/current/scripts/prefabs/pigking.lua#L341-L374) · [精英猪筛选](../../../raw/current/scripts/brains/pigelitebrain.lua#L21-L53)
- 想改刷新数量或抛物间隔，查猪王的出牌任务。挥击的范围、击退和命中后碎裂由攻击者的状态图控制，本体负责处理收到的事件。[回合任务](../../../raw/current/scripts/prefabs/pigking.lua#L523-L535) · [玩家挥击](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11242-L11282) · [精英猪挥击](../../../raw/current/scripts/stategraphs/SGpigelite.lua#L271-L302)

## 注册与构造

| 注册 | 初始化与显示 | 证据 |
|---|---|---|
| `propsign` | 可拾取、占用手槽的联网武器。双端先初始化库存物理、木牌外观及 `propweapon`、`minigameitem`、`irreplaceable`、`nonpotatable`、`weapon` 标签。主模拟安装检查、拾取、装备、武器、燃烧、传播和作祟组件，再接碎裂与落地事件。Prefab 名覆盖为 `homesign`，沿默认名称路径显示「木牌」。 | [实际注册](../../../raw/current/scripts/prefabs/propsign.lua#L222-L223) · [工厂](../../../raw/current/scripts/prefabs/propsign.lua#L127-L191) · [默认名称](../../../raw/current/scripts/entityscript.lua#L687-L692) · [HOMESIGN 简中](../../../raw/current/scripts/languages/chinese_s.po#L346690-L346692) |

`inventoryitem.cangoincontainer = false` 使容器的放入判定拒绝此物。装备切换手部动画符号，武器组件设基础伤害 1、攻击距离 0.5。工厂的 `sign_home` bank、`sign_elite` build 和手持用的 `swap_sign_elite` 各有用途。[组件配置](../../../raw/current/scripts/prefabs/propsign.lua#L158-L185) · [燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L166-L175) · [容器判定](../../../raw/current/scripts/components/container.lua#L269-L295) · [换装](../../../raw/current/scripts/prefabs/propsign.lua#L18-L28) · [攻击距离参数](../../../raw/current/scripts/components/weapon.lua#L48-L51) · [距离配置](../../../raw/current/scripts/tuning.lua#L485) · [资源及动画](../../../raw/current/scripts/prefabs/propsign.lua#L1-L6) [落地动画](../../../raw/current/scripts/prefabs/propsign.lua#L135-L140)

## 关联机制导航

| 入口 | 条件及结果 |
|---|---|
| 猪王补充道具 | 每轮进入抛投动画后约 2/3 秒执行。只计距猪王严格小于 16、实体可见且未死亡也未变成鬼魂的玩家。半径 12 内具有 `minigameitem` 和 `propweapon`、未进 Limbo、未起火且未烧焦的道具数量，低于该玩家数加 4 才投木牌。该玩家数也进入金块和木牌各自的抛出数量计算。生成后挂猪王取消和移除事件，再以物理速度抛出。抛出事件使精英猪候选暂锁 0.75 秒，`NOCLICK` 保持 0.5 秒。[轮次](../../../raw/current/scripts/prefabs/pigking.lua#L523-L535) · [玩家计数](../../../raw/current/scripts/simutil.lua#L143-L156) · [数量与生成](../../../raw/current/scripts/prefabs/pigking.lua#L341-L374) · [抛物事件](../../../raw/current/scripts/prefabs/pigking.lua#L319-L336) · [标签及定时解除](../../../raw/current/scripts/prefabs/propsign.lua#L89-L124) · [精英猪候选](../../../raw/current/scripts/brains/pigelitebrain.lua#L21-L53) |
| 挥击的范围门禁 | 玩家和精英猪都以攻击者前方 0.8 为中心，在半径 4.7 内查询有 `_combat` 的实体，先排除 `shadow`、`ghost`、`FX`、`NOCLICK`、`DECOR`、`INLIMBO`、`playerghost`。精英猪额外排除 `flying`。查询所得实体须仍有效、未进入 Limbo，且有生命组件时仍未死亡。之后要求实体距中心严格小于 1.7 加目标碰撞半径，且通过 `combat:CanTarget`，才发零伤的 `attacked` 表现事件与 `knockback`。[玩家筛查标签](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7-L8) · [精英猪筛查标签](../../../raw/current/scripts/stategraphs/SGpigelite.lua#L10-L11) · [玩家执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11244-L11270) · [精英猪执行](../../../raw/current/scripts/stategraphs/SGpigelite.lua#L88-L114) |
| 攻击与碎裂时序 | 玩家持道具武器执行 `ATTACK`，先进入 `attack_prop_pre`，动画结束进入 `attack_prop`。挥击第 1 帧先执行缓存攻击，再走范围击退。至少一次范围命中且手上仍有道具才记录碎裂，第 2 帧向已记录的道具发 `propsmashed`，提前退出状态也会补发尚待处理的一次。客户端有对应预测状态，实际结算走主模拟。精英猪的攻击状态把范围与碎裂检查排在第 7／8 帧，也有退出补发。[普通攻击](../../../raw/current/scripts/actions.lua#L1980-L1990) · [状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1410-L1421) · [起手](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11200-L11224) · [命中和补发](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11242-L11306) · [客户端](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L5399-L5423) · [精英状态](../../../raw/current/scripts/stategraphs/SGpigelite.lua#L255-L302) |
| `propsmashed` 与 [[reference/prefabs/shatter#生成点与宿主调用|木牌碎裂特效]] | 木牌从顶层持有者找当前参与的小游戏，有效时刷新其兴奋计时。随后在事件指定位置生成 `propsignshatterfx`、播木头破坏声、移除自己。游戏得分另由猪方收走的金块比例计算。[本体消费](../../../raw/current/scripts/prefabs/propsign.lua#L30-L43) · [监听](../../../raw/current/scripts/prefabs/propsign.lua#L179-L185) · [顶层持有者](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506) · [兴奋时间](../../../raw/current/scripts/components/minigame.lua#L135-L140) · [计分](../../../raw/current/scripts/prefabs/pigking.lua#L380-L399) |

## 结束、燃烧与读档

- 猪王取消游戏或移除时，已注册监听且仍有效的牌排一个 `1 + math.random()` 秒的破坏任务。地上木牌禁点击和拾取、停止持久化，播断裂并在 1 秒后开始消退。持有的牌若还在手上先卸下，再走碎裂特效和移除。[发取消事件](../../../raw/current/scripts/prefabs/pigking.lua#L459-L475) · [订阅](../../../raw/current/scripts/prefabs/pigking.lua#L366-L373) · [排期](../../../raw/current/scripts/prefabs/propsign.lua#L182-L191) · [分流](../../../raw/current/scripts/prefabs/propsign.lua#L45-L68)
- 烧完先标记烧焦并涂黑，再调用相同破坏入口。存档把燃烧中或已烧焦记成 `burnt`，载入遇该字段先重放烧毁回调，之后仍调用取消入口。因此读档后木牌也会退场。[烧毁及读档](../../../raw/current/scripts/prefabs/propsign.lua#L70-L87)

## 验证记录

- 核验 Steam build `26797476` 的注册、实显、猪王抛物、玩家和精英猪攻击、碎裂、持有或落地清理、烧毁和读档。
- 未运行游戏，未观察不同延迟下的短时拾取窗口和客户端动画。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]。
