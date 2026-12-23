---
title: "眼球草（eyeplant）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查食人花周围眼球草的补生与回收，以及眼球草的自主咬击、受命拾取和库存转移。"
aliases: ["eyeplant", "眼球草", "食人花眼球草", "眼球草咬击", "眼球草拾取"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/eyeplant.lua", "prefabs/lureplant.lua", "prefabs/eyeturret.lua", "components/lureplantspawner.lua", "components/minionspawner.lua", "components/combat.lua", "components/digester.lua", "brains/lureplantbrain.lua", "behaviours/controlminions.lua", "stategraphs/SGeyeplant.lua", "actions.lua", "bufferedaction.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 眼球草（eyeplant）

## 快速判断

- 眼球草是食人花登记的仆从。它靠自己的 combat 定时索敌，由[[reference/stategraphs/SGeyeplant|眼球草状态图]]咬击。采摘、收获和拾取由食人花的行为树派发，眼球草工厂没有装独立 Brain。 [实体驱动](../../../raw/current/scripts/prefabs/eyeplant.lua#L110-L149) · [食人花行为树](../../../raw/current/scripts/brains/lureplantbrain.lua#L8-L16) · [派发](../../../raw/current/scripts/behaviours/controlminions.lua#L80-L113)
- 想放置食人花，见[[reference/prefabs/plant-spawners|食人花种子]]。自然出现的食人花由[[reference/components/lureplantspawner|世界生成器]]创建，眼球草使用花体上的[[reference/components/minionspawner|仆从生成器]]补生。[[reference/prefabs/eyeturret|眼睛炮塔]]是另一注册家族，自有状态图与行为树。 [世界生成](../../../raw/current/scripts/components/lureplantspawner.lua#L135-L149) · [食人花接入](../../../raw/current/scripts/prefabs/lureplant.lua#L391-L394) · [炮塔挂载](../../../raw/current/scripts/prefabs/eyeturret.lua#L307-L308)

## 注册与自身战斗

`eyeplant` 简中名“眼球草”。主模拟走速为 0，生命 30，基础近战伤害 20，攻击距离参数 2.5，保留目标距离参数 4。combat 的攻击间隔字段设为 1 秒，状态图的连续咬击另由动画结束时的范围判断驱动。植物带 `eyeplant`、`hostile`、`plantcreature` 等标签，装库存与肉食性组件。 [注册](../../../raw/current/scripts/prefabs/eyeplant.lua#L154) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L345275-L345277) · [标签](../../../raw/current/scripts/prefabs/eyeplant.lua#L96-L102) · [战斗和组件](../../../raw/current/scripts/prefabs/eyeplant.lua#L110-L147) · [数值](../../../raw/current/scripts/tuning.lua#L1204-L1208) · [咬击循环](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L108-L138)

- 重选参数 0.2 秒。以 2.5 为搜索半径，从可见且带战斗、生命标签的候选中找角色、怪物、动物、猎物、眼球草或食人花。过滤 `magicgrowth`、`INLIMBO`、`plantkin` 和死亡对象。有主人时显式排除主人实体，同一主人的另一眼球草不会被这条检查排除。候选仍须由 combat 门禁接纳，建议不会把已有非结构目标自动换走。 [主人及候选](../../../raw/current/scripts/prefabs/eyeplant.lua#L7-L33) · [可见性](../../../raw/current/scripts/simutil.lua#L31-L42) · [重选与建议](../../../raw/current/scripts/components/combat.lua#L232-L271) · [设目标门禁](../../../raw/current/scripts/components/combat.lua#L471-L480)
- 留敌由外层先查对象有效、未进 `INLIMBO` 且有战斗组件，再走眼球草的条件：有生命组件、未死且距离严格小于 4，最后仍须通过 `CanBeAttacked`。留敌回调不会重查候选标签。获得新目标时，存活且当前状态无 `attack`、`hit` 标签就切咬击。第 14 帧以执行时的战斗目标尝试命中。播放完攻击动画后的续咬另判距离平方是否不超过攻击距离平方，无武器时该上限是 `(2.5 + 目标碰撞半径)²`。 [留敌与触发](../../../raw/current/scripts/prefabs/eyeplant.lua#L35-L49) · [外层检查](../../../raw/current/scripts/components/combat.lua#L309-L343) · [咬击帧与续咬](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L108-L138) · [攻击距平方](../../../raw/current/scripts/components/combat.lua#L1014-L1025) · [命中检查](../../../raw/current/scripts/components/combat.lua#L1120-L1154)

## 食人花如何补生和清理

- 每朵花管理自己的编号、落点与仆从，默认上限 27，实际随可用落点数调整。准备落点时查花体白名单、地面、路径、空位和洞缘。补生取 5 到不足 10 秒后尝试，从编号取预备落点时只重查该点瓦片。成功后让眼球草进 `spawn`，登记主人和事件，再定位并传花的皮肤。存档经花体组件保存仆从引用和落点，读档时重新绑定能找到的实体。 [默认量](../../../raw/current/scripts/components/minionspawner.lua#L39-L57) · [白名单](../../../raw/current/scripts/prefabs/lureplant.lua#L18-L36) · [备点与查瓦片](../../../raw/current/scripts/components/minionspawner.lua#L239-L283) · [生成](../../../raw/current/scripts/components/minionspawner.lua#L298-L332) · [存读重绑](../../../raw/current/scripts/components/minionspawner.lua#L118-L176) · [皮肤](../../../raw/current/scripts/prefabs/lureplant.lua#L303-L314)
- 花死亡、开始受火伤、诱饵被摘或进入休眠等路径关生成并请求清空。清空会重置补生进行标志并在不足 1 秒后尝试杀死各株，但已排的补生任务并未取消。回调仍要查生成开关、上限和空号。冬季已经处于 `hibernate` 时只续睡，花体离屏回调只停循环声。受火伤停止后须花存活、非冬季且没有休眠任务才重开。 [摘取与休眠](../../../raw/current/scripts/prefabs/lureplant.lua#L90-L150) · [死亡](../../../raw/current/scripts/prefabs/lureplant.lua#L199-L205) · [冬季与离屏声音](../../../raw/current/scripts/prefabs/lureplant.lua#L242-L274) · [受火伤启停](../../../raw/current/scripts/prefabs/lureplant.lua#L276-L286) · [清空与补生](../../../raw/current/scripts/components/minionspawner.lua#L285-L332)
- 眼球草受击可通知花藏饵，死亡还会补发 `attacked` 再注销。注销后排 3 秒尝试回收编号，生成仍开且未满时请求补生。复用编号时若表为空，或遍历既未遇相同也未遇更小的号码，代码不在末尾追加。补生可能因为没有可用落点或空号提前离开，留下 `spawninprogress`，阻挡下一次普通排程。 [藏饵接线](../../../raw/current/scripts/prefabs/lureplant.lua#L391-L394) · [死亡补发](../../../raw/current/scripts/components/minionspawner.lua#L59-L67) · [编号归还](../../../raw/current/scripts/components/minionspawner.lua#L89-L100) · [注销与回收](../../../raw/current/scripts/components/minionspawner.lua#L203-L227) · [回调及后续排程](../../../raw/current/scripts/components/minionspawner.lua#L298-L356)

## 从采集到库存与消化

- 花的 `ControlMinions` 按最后一个预备落点距花的 1.1 倍缓存扫描半径，在其中查有效、落在可用地面且存在超过 1 秒的对象。每个对象只选距它严格小于 3.5 的最近眼球草，忙碌就不改派第二近的一株。优先给已成熟的 `crop`、已完成的 `stewer` 或 `dryer` 派 `HARVEST`。通用收获动作还支持其他组件，本派发筛选不因这些组件单独成立。随后才试可交互采摘和可进容器的普通或活体拾取。派发和实际收取分开，由眼球草状态图的第 14 帧尝试结算。 [选最近](../../../raw/current/scripts/behaviours/controlminions.lua#L9-L26) · [半径、标签与派发](../../../raw/current/scripts/behaviours/controlminions.lua#L28-L119) · [通用收获](../../../raw/current/scripts/actions.lua#L2652-L2665) · [采集帧](../../../raw/current/scripts/stategraphs/SGeyeplant.lua#L152-L176)
- 获得带生命组件的库存对象会排零延时 `MURDER`。对象换持有者可使缓冲动作失效。宰杀按对象堆叠数逐次生成掉落，尝试给执行者，物品未必进普通槽。花每 2 秒只扫描仍在仆从表里的眼球草的普通库存槽，跳过活动手持槽和其他容器。花有空位时尝试转入自己的库存，转移可降低高于 20% 的鲜度。花已满则移除眼球草相应槽里的物件。花还会定时消化库存，以货架对象和堆叠量筛选。 [宰杀排程](../../../raw/current/scripts/prefabs/eyeplant.lua#L51-L57) · [持有者校验](../../../raw/current/scripts/bufferedaction.lua#L22-L46) · [宰杀结算](../../../raw/current/scripts/actions.lua#L3167-L3207) · [收物](../../../raw/current/scripts/prefabs/lureplant.lua#L152-L176) · [消化筛选](../../../raw/current/scripts/prefabs/lureplant.lua#L207-L213) · [收物周期](../../../raw/current/scripts/prefabs/lureplant.lua#L424-L430) · [消化](../../../raw/current/scripts/components/digester.lua#L14-L37)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
