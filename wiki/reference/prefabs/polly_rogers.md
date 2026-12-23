---
title: "波莉·罗杰与咸狗"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查两顶帽子如何放出随行伙伴、替玩家拾物与退场，以及咸狗怎样在海里积盐、上岸抖盐。"
aliases: ["polly_rogers", "salty_dog", "波莉·罗杰", "咸狗", "海盗鹦鹉拾物", "咸狗积盐", "咸狗抖盐"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/polly_rogers.lua, prefabs/hats.lua, components/spawner.lua, components/amphibiouscreature.lua, components/timer.lua, components/inventory.lua, stategraphs/SGpolly_rogers.lua, stategraphs/SGsalty_dog.lua, brains/pollyrogerbrain.lua, recipes.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 波莉·罗杰与咸狗

## 快速判断

- 波莉·罗杰和咸狗是两顶海盗伙伴帽的生物宿主。两者共用[[reference/mechanisms/ai/pollyrogerbrain|跟随与拾物行为树]]，各有自己的[[reference/stategraphs/SGpolly_rogers|出场、拾物和退场状态]]。咸狗在海中累积盐晶，上岸后满盐才由脑发起抖盐。 [两工厂](../../../raw/current/scripts/prefabs/polly_rogers.lua#L87-L120) · [咸狗接线](../../../raw/current/scripts/prefabs/polly_rogers.lua#L199-L249) · [满盐分支](../../../raw/current/scripts/brains/pollyrogerbrain.lua#L113-L132)
- 需要帽子的配方、蓝图和耐久见[[reference/prefabs/hats-event#注册与构造|事件帽中的月岛海盗猴帽表]]、[[reference/prefabs/pirate_flag_pole#世界生成与学习建造|海盗旗杆]]及[[reference/prefabs/blackflag|黑旗]]。旗杆给配方材料，放出伙伴的入口在帽子的 `spawner`。 [配方连接](../../../raw/current/scripts/recipes.lua#L558) · [咸狗帽加工](../../../raw/current/scripts/recipes.lua#L988) · [帽端放出](../../../raw/current/scripts/prefabs/hats.lua#L2487-L2491)

## 注册与构造

| 生物注册 | 帽端入口与主模拟差异 |
|---|---|
| `polly_rogers`／波莉·罗杰 | `polly_rogershat` 用零延时装备任务，放出高度 15。飞行物理，种子食性，挂 `SGpolly_rogers`。 [帽端](../../../raw/current/scripts/prefabs/hats.lua#L2613-L2654) · [初始高度](../../../raw/current/scripts/prefabs/hats.lua#L2550-L2566) · [组装](../../../raw/current/scripts/prefabs/polly_rogers.lua#L87-L120) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L349900-L349902) |
| `salty_dog`／咸狗 | `salty_doghat` 用 0.7 秒装备任务，放出高度 0。常规角色物理、怪物食物食性，另有跳平台、水陆切换、计数和定时组件，挂 `SGsalty_dog`。 [帽端](../../../raw/current/scripts/prefabs/hats.lua#L2658-L2700) · [组装](../../../raw/current/scripts/prefabs/polly_rogers.lua#L199-L249) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L351735-L351737) |

两注册共用生命 50、走速 7、跑速 10。公共构造先建联网、物理、动画和影子，主模拟加移动、跟随、生命、战斗、可检查、食性、战利品和一格库存。两型均可寻路过海且关闭蛛网触发。不同身体符号接收击中特效、燃烧和冻结。生物工厂设 `persists=false`，帽子可通过 `spawner` 把在册伙伴按已收回状态存档。 [注册](../../../raw/current/scripts/prefabs/polly_rogers.lua#L252-L253) · [共同构造](../../../raw/current/scripts/prefabs/polly_rogers.lua#L31-L85) · [数值](../../../raw/current/scripts/tuning.lua#L6784-L6788) · [波莉身体](../../../raw/current/scripts/prefabs/polly_rogers.lua#L111-L118) · [咸狗身体](../../../raw/current/scripts/prefabs/polly_rogers.lua#L240-L247) · [帽端存档配置](../../../raw/current/scripts/prefabs/hats.lua#L2634-L2642) · [实际存读](../../../raw/current/scripts/components/spawner.lua#L152-L179)

## 放出、收回与替补

- 装备任务运行时把帽标为已戴，`inst.polly` 为空且没有待生成任务时请求释放。任务随后把在册子体写入 `inst.polly`，设置佩戴者为领袖，清波莉飞走标志或给咸狗当前图态写排队重召标志。释放回调在未戴时立即尝试收回。已戴且有持有人时，该回调让波莉滑翔、让咸狗收 `summon`，并写入伙伴的 `child.hat`。 [释放门](../../../raw/current/scripts/prefabs/hats.lua#L2487-L2491) · [装备任务与领袖](../../../raw/current/scripts/prefabs/hats.lua#L2517-L2534) · [释放回调](../../../raw/current/scripts/prefabs/hats.lua#L2569-L2592)
- 在册子体死亡或被移除后，生成器按基础一天安排替补。若帽一直戴着且仍有持有人，定时新生的子体先经 `GoHome` 进帽，由 `onoccupied` 清 `inst.polly` 并停止跟随，再放出并走上述演出回调。定时分支不运行装备任务的尾段，因此只建立 `child.hat`，`inst.polly` 仍为空，佩戴者也不会由此次放出绑定为新子体的领袖。 [登记监听](../../../raw/current/scripts/components/spawner.lua#L186-L204) · [定时触发](../../../raw/current/scripts/components/spawner.lua#L7-L12) · [创建和释放](../../../raw/current/scripts/components/spawner.lua#L230-L260) · [放出回调分派](../../../raw/current/scripts/components/spawner.lua#L280-L290) · [收回与重排](../../../raw/current/scripts/components/spawner.lua#L295-L331) · [帽的两回调](../../../raw/current/scripts/prefabs/hats.lua#L2569-L2592) · [等待值](../../../raw/current/scripts/tuning.lua#L6787)
- 卸戴、戴给模型和燃料耗尽都会取消待装备任务，再按 `inst.polly` 查到的对象发飞走或返还。此时即使生成器仍有在册替补，缓存为空就不会给它发撤走事件。`GoHome` 只收同一在册且仍在帽外的子体，进帽后从场景隐藏并由帽回调脱离跟随。玩家退场与活宠迁移查询另读 `spawner.child`，退场会对在册活体设无敌并发 `despawn`。 [撤走和耗尽](../../../raw/current/scripts/prefabs/hats.lua#L2493-L2515) · [卸戴和模型](../../../raw/current/scripts/prefabs/hats.lua#L2536-L2548) · [回帽门禁](../../../raw/current/scripts/components/spawner.lua#L295-L322) · [收回回调](../../../raw/current/scripts/prefabs/hats.lua#L2569-L2572) · [迁移与退场](../../../raw/current/scripts/prefabs/hats.lua#L2594-L2611)

## 咸狗积盐与掉落

- 水陆组件实际切进海水才开始或恢复 `salty` 定时器，切出时暂停而保留剩余时间。每 60 秒触发，到期少于两枚时加一、更新外观，满两枚仍重开下一轮。外观按当前盐数切两档，计数清零后清符号覆盖。 [水陆回调](../../../raw/current/scripts/components/amphibiouscreature.lua#L55-L107) · [积盐与水陆处理](../../../raw/current/scripts/prefabs/polly_rogers.lua#L153-L197) · [暂停和恢复](../../../raw/current/scripts/components/timer.lua#L72-L97) · [时钟单位](../../../raw/current/scripts/tuning.lua#L19-L20) · [盐阈值](../../../raw/current/scripts/tuning.lua#L9163-L9164)
- 抖盐按状态图的时点尝试掉一枚，最后一处把计数余量清掉并按枚生成[[reference/prefabs/saltrock|盐晶]]。每枚继承脚下湿度后抛出。盐计数掉落和一格库存的普通死亡掉落各有入口。咸狗死亡态没有主动抖盐，波莉死亡用共用 `DropDeathLoot`，工厂未填独立的固定战利品。 [单枚和余量](../../../raw/current/scripts/prefabs/polly_rogers.lua#L123-L151) · [抖盐](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L88-L147) · [咸狗死亡](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L61-L70) · [波莉死亡](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L311-L331) · [库存死亡监听](../../../raw/current/scripts/components/inventory.lua#L59-L60) · [回调](../../../raw/current/scripts/components/inventory.lua#L4-L8)

## 验证记录

- Steam build 26474873 静态核对两只伙伴的实际装配、帽端放收与替补、水陆定时和产盐。未运行游戏，跨分片交接只核到帽的迁移接线和退场回调。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
