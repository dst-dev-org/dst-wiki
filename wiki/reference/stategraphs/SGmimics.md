---
title: "暴躁箱子与拟态蠕虫状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "对照暴躁箱子的显形咬击、普通攻击和食物动作帧，以及拟态蠕虫的出场保护、复制跳跃与死亡入口。"
aliases: ["SGchest_mimic", "SGitemmimic_revealed", "暴躁箱子攻击帧", "拟态箱什么时候咬", "拟态蠕虫复制帧", "拟态蠕虫跳跃保护"]
tags: [state-machine, creature, event]
dst_build: "steam-buildid:27519578"
sources: [prefabs/chest_mimic.lua, prefabs/itemmimic_revealed.lua, components/combat.lua, components/health.lua, components/shadowthrall_mimics.lua, stategraphs/SGchest_mimic.lua, stategraphs/SGitemmimic_revealed.lua, stategraphs/commonstates.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暴躁箱子与拟态蠕虫状态图

## 快速判断

[[reference/prefabs/mimics|暴躁箱子和拟态蠕虫]]各装一张图。箱图初态 `taunt`，由开关箱转换入口另切 `spawn`；虫图初态 `idle`，现形和 WX-78 生成入口发 `jump`。两图的移动都接共用行走分发。觅食、藏身和找复制目标见[[reference/mechanisms/ai/mimics-brains|行为树]]。[箱图接线](../../../raw/current/scripts/prefabs/chest_mimic.lua#L422-L428) [箱图定义](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L27-L30) [箱初态](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L341) [显形跳入](../../../raw/current/scripts/prefabs/chest_mimic.lua#L32-L50) [虫图接线](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L172-L186) [虫移动与动作](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L3-L18) [虫初态](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L229)

## 暴躁箱子的咬击、吞食与退场

| 状态 | 结算点及门禁 |
|---|---|
| `spawn` | 入态停步、开始攻击冷却并暂取消朝向分面。显形时旧箱若已开，直接播出场，第 38 帧尝试咬；若原箱已关，先播开箱动作，第 42 帧尝试咬。两帧都调用无显式实参的 `DoAttack()`，读取当时的战斗目标。到该帧仍留在 `spawn` 才出手；此前收到受击事件转入 `hit` 会打断。动画队列结束转嘲讽，离态恢复六面朝向。[受击中断](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L12-L16) [入态及帧](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L215-L271) [目标回退与伤害门](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `attack` | 活着时，非忙或处于 `hit` 才接受攻击事件，入态缓存有传入的目标并朝向它，第 18 帧以缓存发起攻击；没缓存时由战斗组件回退到当时目标。受击进入 `hit` 需活着且当前无攻击／击退标签，或允许打断。普通攻击动画结束约 1/3 转嘲讽，否则空闲。[事件门](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L10-L31) [入态及结算](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L58-L92) [目标回退与伤害门](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `pickup`／`eat` | 拾取和找地还原的 `MOLEPEEK` 都进 `pickup`，第 18 帧尝试缓冲动作；若此前离态，就清动作。进食也在第 18 帧尝试，动画正常播完去 4–6 轮咀嚼，转态与动作是否成功是两件事。咀嚼收尾第 4 帧撤忙标签。[分派](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L3-L8) [拾取态](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L176-L212) [咀嚼](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L274-L311) [动作帧](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L328-L336) [共用动作态](../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L523) |
| `death` | 入态立即关碰撞、请求按掉落组件掉物，再丢库存；无动画结束自删回调，普通移除由生命组件启动淡出任务。[死亡态](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L160-L174) [生命淡出](../../../raw/current/scripts/components/health.lua#L598-L610) |

## 拟态蠕虫的出场、复制与死亡

- `jump` 仅在图非忙时进 `jump_pre`，随机选方向，按基准 3 的位移和动画时长计算速度，上限 16.5。入态带 `noattack` 并撤 SANITY 碰撞；第 15 帧去该标签、速度乘 0.35 并恢复 SANITY 碰撞。提前离态也会停掉速度覆盖并恢复碰撞。近距踩散由本体计时及玩家近距组件负责。[事件入口](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L3-L13) [出场跳跃](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L31-L78) [踩散回调](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L33-L39) [计时安装](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L57-L61)
- `NUZZLE` 先播眼睛收起再进 `try_mimic`。入态缓存有效实体目标，以当时距离算速度，F1 写速度；只有目标为空才沿朝向用基准 3 后备。若入态仍有已无效的目标引用，分支未给距离赋值，不能依赖正常后备。动画结束用仍有效的缓存目标调用世界组件复制；成功才传禁掉落标志、放烟并移除活虫，失败回空闲。该态没有执行 `PerformBufferedAction`，普通离态会清尚存动作及速度、还 SANITY 碰撞。[动作入口](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L15-L18) [前摇与入态](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L81-L132) [复制及离态](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L135-L163) [主动复制接口](../../../raw/current/scripts/components/shadowthrall_mimics.lua#L198-L208) [清缓冲](../../../raw/current/scripts/entityscript.lua#L1596-L1601)
- 两个跳跃主态的进出各切一次[[reference/prefabs/itemmimic_revealed_shadow|本地影尾]]，本体的死亡监听也会切。普通死亡用共用死亡态，入态请求掉落，第 1 帧播死亡声；生命组件处理淡出。重新仿形成功走直接移除链。[出场尾迹](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L35-L51) [复制尾迹](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L102-L107) [死亡尾迹](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L47-L49) [共用死亡态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1599-L1625) [死亡声](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L223-L229) [生命淡出](../../../raw/current/scripts/components/health.lua#L598-L610)

## 验证记录

- Steam build 26474873 静态核对两图分派、接入、时间线与关键离态。未运行游戏，未验证动画资源长度、同帧踩散和复制的表现或网络同步。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/special-encounters-index|拟态与特殊遭遇状态图]]。
