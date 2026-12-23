---
title: "暴躁箱子与拟态蠕虫"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "暴躁箱子由拟态箱开关时排定显形，能搬移箱货、觅食和还原。拟态蠕虫从伪装物显形或由 WX-78 的生成器放出，会躲避玩家、被踩散并重新复制可拟态装备。"
aliases: ["chest_mimic_revealed", "itemmimic_revealed", "chest_mimic", "chest_mimic_ruinsspawn_tracker", "暴躁箱子", "拟态蠕虫", "拟态箱", "宝箱拟态", "箱怪怎么变回箱子", "拟态蠕虫怎么重新伪装", "拟态箱灌注"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/chest_mimic.lua, prefabs/itemmimic_revealed.lua, prefabs/treasurechest.lua, prefabs/wx78_mimicspawner.lua, scenarios/chest_labyrinth_mimic.lua, stategraphs/SGchest_mimic.lua, stategraphs/SGitemmimic_revealed.lua, components/itemmimic.lua, components/shadowthrall_mimics.lua, components/container.lua, components/inventory.lua, components/thief.lua, components/lootdropper.lua, components/combat.lua, components/playerprox.lua, componentutil.lua, mainfunctions.lua, simutil.lua, actions.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 暴躁箱子与拟态蠕虫

## 快速判断

| 注册 | 对象与驱动 |
|---|---|
| `chest_mimic_revealed` | 暴躁箱子，显形后的箱怪，装 `SGchest_mimic` 和 `chest_mimicbrain`。 |
| `itemmimic_revealed` | 拟态蠕虫，装备等伪装物显形后的生物，装 `SGitemmimic_revealed` 和 `itemmimic_revealedbrain`。 |
| `chest_mimic`／`chest_mimic_ruinsspawn_tracker` | 前者是同厂的九格伪装箱，译名「华丽箱子」，由容器回调驱动；后者记遗迹原点和死亡标志，靠世界事件复置箱体。两者都不装状态图或脑。 |

普通华丽箱子 `pandoraschest` 见[[reference/prefabs/treasurechest#华丽箱子|箱子家族]]；伪装物沿用被复制物件的注册，通过 [[reference/components/itemmimic|itemmimic 组件]] 标记；[[reference/prefabs/itemmimic_revealed_shadow|拟态蠕虫影尾]]有独立的表现页。两种生物的动作帧见[[reference/stategraphs/SGmimics|状态图]]，候选与避敌见[[reference/mechanisms/ai/mimics-brains|行为树]]。[三箱注册](../../../raw/current/scripts/prefabs/chest_mimic.lua#L547-L549) [两虫注册](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L287-L288) [箱译名](../../../raw/current/scripts/languages/chinese_s.po#L344305-L344312) [蠕虫译名](../../../raw/current/scripts/languages/chinese_s.po#L346915-L346917) [箱装载](../../../raw/current/scripts/prefabs/chest_mimic.lua#L422-L428) [虫装载](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L14-L16) [虫接线](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L172-L186)

## 暴躁箱子的显形与还原

- 遗迹华丽箱子在重置时查拟态组件已启用，再按默认 0.33 的世界调值判换箱。裂隙入池另查两个世界组件存在以及新裂隙的暗影亲和，刻意不读拟态组件的启用值；命中后关旧箱、丢出不可替代物、销毁余货，原地换成伪装箱再运行迷宫拟态场景。该场景有机会把部分新装装备标作物品拟态。[普通箱重置](../../../raw/current/scripts/prefabs/treasurechest.lua#L440-L475) [裂隙换箱](../../../raw/current/scripts/prefabs/treasurechest.lua#L477-L512) [装货示例](../../../raw/current/scripts/scenarios/chest_labyrinth_mimic.lua#L6-L35) [概率](../../../raw/current/scripts/tuning.lua#L8556-L8562)
- 伪装箱首位开箱者成功打开、或末位开箱者关箱触发的回调只排一次 2.5 秒显形任务。任务执行时才读箱体此刻是否打开，用最先收到的交互者尝试设敌。新暴躁箱子在旧箱当前位置出现，接手原遗迹追踪引用，并逐件把成功从箱内移出的物品交给自身库存，再移除旧箱。满九格时脑可找落点排 `MOLEPEEK`；动作实际发 `peek` 后，以当时位置新建伪装箱，带回追踪器和能移出的库存物品。两向转换都新建实体，逐件调用 `GiveItem` 且未指定槽位，因此旧槽序不保证保留。[首次开关](../../../raw/current/scripts/components/container.lua#L656-L660) [最后关箱](../../../raw/current/scripts/components/container.lua#L707-L713) [显形回调](../../../raw/current/scripts/prefabs/chest_mimic.lua#L23-L73) [还原回调](../../../raw/current/scripts/prefabs/chest_mimic.lua#L260-L279) [箱内容器收货](../../../raw/current/scripts/components/container.lua#L482-L529) [库存收货](../../../raw/current/scripts/components/inventory.lua#L1062-L1084) [还原接线](../../../raw/current/scripts/prefabs/chest_mimic.lua#L381-L386) [动作发事件](../../../raw/current/scripts/actions.lua#L3758-L3763) [事件消费者](../../../raw/current/scripts/prefabs/chest_mimic.lua#L422-L424)
- 追踪器最初在伪装箱脚下创建。遗迹重置时，伪装箱照常处理，显形箱要处于模拟休眠才处理。重置可留拟态或换普通箱；显形箱先抛不可替代物、毁余货，留拟态才把原追踪器交给新伪装箱。有追踪器则回到该记录点，改为普通箱会删追踪器。战斗死亡先给追踪器写可存档的死亡标记；下一次重置由它在原点重建箱子，重抽形态和场景，再清死亡标记。此死亡重建路径未把旧追踪引用接到新箱。[置点](../../../raw/current/scripts/prefabs/chest_mimic.lua#L76-L84) [伪装箱重置](../../../raw/current/scripts/prefabs/chest_mimic.lua#L141-L183) [活箱重置](../../../raw/current/scripts/prefabs/chest_mimic.lua#L431-L470) [标记死亡](../../../raw/current/scripts/prefabs/chest_mimic.lua#L281-L286) [追踪器存读与重建](../../../raw/current/scripts/prefabs/chest_mimic.lua#L479-L542)
- 活箱默认 950 生命、普通伤害 30 加位面 20、攻击周期 3 秒。受击尝试把施害者设敌，并把 `angry` 开启或设回 15 秒；出生有 10 秒同名计时。脑在期间跳过主动找食，伤害未被转走的命中回调仍可用 [[reference/components/thief|thief]] 尝试把对方物品打落，拾取是另一步。死亡先按库存搜索首个可变形物，把一个暗影心房或触手弹弓皮筋改为对应固定掉落，再丢其余库存。基础概率表另有纯粹恐惧三条必出加 75%／50%／50%，犬牙两条各 50%；概率项可经运气修正。灌注详情见[[reference/prefabs/shadowhearts|暗影心房]]。[战斗数值](../../../raw/current/scripts/tuning.lua#L8556-L8561) [命中消费者](../../../raw/current/scripts/components/combat.lua#L715-L730) [偷窃实际掉物](../../../raw/current/scripts/components/thief.lua#L15-L54) [受击与打落](../../../raw/current/scripts/prefabs/chest_mimic.lua#L240-L258) [愤怒初值](../../../raw/current/scripts/prefabs/chest_mimic.lua#L409-L424) [掉落表](../../../raw/current/scripts/prefabs/chest_mimic.lua#L208-L218) [选物顺序](../../../raw/current/scripts/components/inventory.lua#L623-L636) [转换选择](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L309) [概率与运气](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [死亡执行](../../../raw/current/scripts/stategraphs/SGchest_mimic.lua#L164-L173)

## 拟态蠕虫的显形、重新伪装与掉落

- 地面拟态可由[[reference/components/shadowthrall_mimics|世界组件]]复制，也能来自上面的箱内装货。使用、交互或到期经[[reference/components/itemmimicconfig|显形判定]]，只读容器优先拦，带影子拟态插座的使用者通常免触发，注册的强制动作可越过此项；也有系统直接调用 `TurnEvil`。替换前尝试从最外层持有人掉出旧物，随后新建蠕虫，转交禁掉落标志并派跳跃。有有效且带状态图的目标才发惊吓；满足重新判定、有理智组件且模式未禁理智，才扣小幅理智。替换函数把新实体放在旧物当时的位置，物品数据随旧实体移除。[伪装物克隆](../../../raw/current/scripts/components/shadowthrall_mimics.lua#L36-L67) [显形判定](../../../raw/current/scripts/componentutil.lua#L2331-L2363) [使用与入包](../../../raw/current/scripts/components/itemmimic.lua#L43-L71) [替换及惊吓](../../../raw/current/scripts/components/itemmimic.lua#L201-L229) [新旧实体](../../../raw/current/scripts/mainfunctions.lua#L439-L448)
- 活虫默认 100 生命、配置跑速 6、负小理智光环。WX-78 生成器可直接放虫、设禁掉落、写牵引点并发跳跃；生成器移除时查周围带本体标签且禁掉落的虫并尝试杀死。普通基础表是一份噩梦燃料，`SetNoLoot` 改该固定表，标志会存读。35 帧的 `stepping_delay` 到期后才装近距回调，后续从远转近而发现玩家时调用普通 `Health:Kill`，有玩家参数还给其发 `killed`。近判参数 1、远判 2.5，默认可查可见鬼魂；若装回调前已记为近，不在当时补触发。[生成器](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L5-L27) [本体配置](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L141-L176) [调值](../../../raw/current/scripts/tuning.lua#L6992-L6993) [踩踏回调](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L33-L39) [装回调与掉落存读](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L57-L84) [近远转换](../../../raw/current/scripts/components/playerprox.lua#L44-L60) [可见玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L81) [默认存活模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143) [仅登记回调](../../../raw/current/scripts/components/playerprox.lua#L165-L167)
- 重新伪装由拟态跳跃的动画结束回调执行，目标仍有效且世界组件能复制才成功。世界组件重验标签，拒绝已有 `itemmimic` 的目标并寻找可走偏移，复制成功才拿目标注册、皮肤与持久化数据造一件新物，添加拟态组件。原目标保留；新伪装物接走虫的禁掉落标志，活虫随后自删。失败则虫回空闲；这条主动复制不走定时环境生成的黑暗／休眠、启用值与数量上限门。[跳跃结算](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L135-L152) [克隆与环境分路](../../../raw/current/scripts/components/shadowthrall_mimics.lua#L36-L88) [定时启停](../../../raw/current/scripts/components/shadowthrall_mimics.lua#L103-L119) [主动接口](../../../raw/current/scripts/components/shadowthrall_mimics.lua#L198-L212)

## 验证记录

- Steam build 26474873 同版静态核对两生物注册、同厂箱与追踪器、入池与遗迹重置、搬物、显形／复制、死亡和掉落入口。未运行游戏，未验证多人同时开关箱、存档恢复后与裂隙重置同帧、克隆各装备特有的存档字段或影尾表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/special-encounters-index|拟态与特殊遭遇]]。
