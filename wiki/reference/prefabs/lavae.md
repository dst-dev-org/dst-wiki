---
title: "岩浆虫与超级可爱岩浆虫（lavae、lavae_pet）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "区分龙蝇随从与尖牙绑定的宠物，查召出、侦敌、喂养、发热、冻碎和掉落。"
aliases: ["lavae", "lavae_pet", "岩浆虫", "超级可爱岩浆虫", "龙蝇岩浆虫", "宠物岩浆虫", "岩浆虫喂灰", "岩浆虫冻死"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavae.lua", "prefabs/lavae_pet.lua", "prefabs/dragonfly.lua", "prefabs/lavae_egg.lua", "prefabs/lavae_tooth.lua", "prefabs/ash.lua", "components/rampingspawner.lua", "components/petleash.lua", "components/combat.lua", "components/trader.lua", "components/hunger.lua", "components/cooker.lua", "components/propagator.lua", "components/lootdropper.lua", "standardcomponents.lua", "brains/dragonflybrain.lua", "stategraphs/SGdragonfly.lua", "stategraphs/SGlavae.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩浆虫与超级可爱岩浆虫（lavae、lavae_pet）

## 快速判断

| 注册 | 简中、归属与能力 |
|---|---|
| `lavae` | 岩浆虫。龙蝇生成的敌对随从，500 生命，基础攻击 50，尝试攻击／命中距离参数 6／3，攻击周期 4 秒、步速 5.5。 [注册](../../../raw/current/scripts/prefabs/lavae.lua#L183) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347390-L347392) · [装配](../../../raw/current/scripts/prefabs/lavae.lua#L136-L178) · [参数](../../../raw/current/scripts/tuning.lua#L2647-L2653) |
| `lavae_pet` | 超级可爱岩浆虫。裂开卵通过尖牙造出的宠物，250 生命、步速 7.5、有两格库存和饥饿组件。 [注册](../../../raw/current/scripts/prefabs/lavae_pet.lua#L182) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347410-L347412) · [装配](../../../raw/current/scripts/prefabs/lavae_pet.lua#L124-L176) · [入世](../../../raw/current/scripts/prefabs/lavae_egg.lua#L27-L38) |

两者共用[[reference/stategraphs/SGlavae|状态图]]，各有本体专用的[[reference/mechanisms/ai/lavaebrain|行为树]]。它们的火伤倍率均为 0，基础抗冻值为 3。[[reference/prefabs/lavae_move_fx|移动拖尾]]负责表现，宿主何时出痕由图驱动。 [随从接入](../../../raw/current/scripts/prefabs/lavae.lua#L136-L178) · [宠物接入](../../../raw/current/scripts/prefabs/lavae_pet.lua#L141-L176) · [抗冻配置](../../../raw/current/scripts/standardcomponents.lua#L361-L367)

## 龙蝇随从的目标、引燃与退场

宿主的触发阈值、波次调度和火形态执行见 [[reference/prefabs/dragonfly#血量跨线吐虫与发怒|龙蝇的吐虫与发怒]]。

- 龙蝇吐虫态第 59 帧且宿主仍有 Brain 时调用波次生成器，先建 `lavae`、布置位置、扣当前波剩余数，再发生成事件。龙蝇先以**新生随从**为中心取最近的群目标，取不到时由群目标器另选。随后登记自己为随从的 `mother`，再尝试写战斗目标。 [吐虫帧](../../../raw/current/scripts/stategraphs/SGdragonfly.lua#L675-L687) · [脑调用](../../../raw/current/scripts/brains/dragonflybrain.lua#L57-L60) · [候选注册](../../../raw/current/scripts/components/rampingspawner.lua#L3-L8) · [生成顺序](../../../raw/current/scripts/components/rampingspawner.lua#L93-L107) · [生成接线](../../../raw/current/scripts/prefabs/dragonfly.lua#L593-L597) · [初选及母体](../../../raw/current/scripts/prefabs/dragonfly.lua#L355-L365) · [转交战斗组件](../../../raw/current/scripts/prefabs/lavae.lua#L60-L62) · [目标写入门](../../../raw/current/scripts/components/combat.lua#L471-L480)
- 重选间隔 3 秒。母体仍在且自己无敌人时，重选以**母体**为中心找最近的群目标。当前敌人为玩家才监听其死亡，死亡时另向母体群目标器取候选。留敌要求离母体严格小于 75，另过战斗组件的有效性门。碰撞只对有效、有燃烧组件且无燃料组件的对象尝试点燃。 [重选、留敌和点火](../../../raw/current/scripts/prefabs/lavae.lua#L32-L71) · [玩家死时再选](../../../raw/current/scripts/prefabs/lavae.lua#L148-L169) · [留敌外层](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 初生排 30 秒自毁，计时到点调用 `Kill()`。重选发现母体不在，或龙蝇回收战斗时标记 `reset`。已有标记且收到离屏休眠事件就直接移除；清醒时由脑优先尝试回熔岩池。仍在册的随从死亡或入冻态发出 `inevitabledeath` 时，生成器先注销并撤两种死亡监听，再向龙蝇通知剩余数量。已因冻结注销的随从实际死亡时不会再计一次。普通移除只注销，不发死亡通知。本波已无待生成随从且通知中的在册数归零时，龙蝇请求发怒。 [自毁和离屏](../../../raw/current/scripts/prefabs/lavae.lua#L73-L83) · [计时装配](../../../raw/current/scripts/prefabs/lavae.lua#L163-L174) · [战斗收尾](../../../raw/current/scripts/prefabs/dragonfly.lua#L221-L234) · [两类回调](../../../raw/current/scripts/components/rampingspawner.lua#L20-L25) · [注销与死亡通知](../../../raw/current/scripts/components/rampingspawner.lua#L36-L59) · [冻态信号](../../../raw/current/scripts/stategraphs/SGlavae.lua#L294-L307) · [发怒门](../../../raw/current/scripts/prefabs/dragonfly.lua#L345-L352)

## 宠物孵出、喂养与热量

- [[reference/prefabs/lavae-items#孵化时序|卵的孵化]]完成后先产尖牙，再用其 `petleash` 在卵位尝试生成宠物。宠物在尖牙的存档中保存，加载若成功造出原记录便重新挂接。尖牙是登记的领袖，脑可经跟随组件读到持有者。宠物实际移除时，尖牙的监听将尖牙换为灰，有库存或容器持有者时先取原槽，再尝试把灰放入。尖牙主动让宠物退场时先撤这个监听。 [孵出](../../../raw/current/scripts/prefabs/lavae_egg.lua#L27-L38) · [尖牙装配](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L73-L84) · [绑定](../../../raw/current/scripts/components/petleash.lua#L160-L205) · [内嵌存读](../../../raw/current/scripts/components/petleash.lua#L274-L307) · [移除回调](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L18-L47)
- 喂食接受 `BURNT` 食物（如灰烬）。交易须过通用活体、清醒和非忙碌门，同时宠物库存未满、物品可吃。成功先尝试入库存，之后由脑发进食动作。按基础每世界日耗 50 饥饿，见底后的更新按通用饥饿逻辑扣生命。饥饿比例变化把取暖量线性映射到 15 至 100，灯半径到 0.33 至 1、强度到 0.25 至 0.75。宠物另带烹饪组件、常开传播组件，后者有独立的范围 2、热输出 3 参数，附近对象自身仍须能接收热量。 [宠物食性及装配](../../../raw/current/scripts/prefabs/lavae_pet.lua#L124-L159) · [接礼和热光](../../../raw/current/scripts/prefabs/lavae_pet.lua#L41-L54) · [通用交易](../../../raw/current/scripts/components/trader.lua#L104-L149) · [灰的食性](../../../raw/current/scripts/prefabs/ash.lua#L84-L86) · [饥饿速度](../../../raw/current/scripts/tuning.lua#L2652) · [饥饿扣血](../../../raw/current/scripts/components/hunger.lua#L146-L163) · [烹饪门](../../../raw/current/scripts/components/cooker.lua#L12-L28) · [火热传播](../../../raw/current/scripts/components/propagator.lua#L183-L210)

## 常规死亡与冻碎

- 随从常规死亡表输入五个 `houndfire`，冻碎表输入两个 `houndfire` 和三块石头，各项基础概率为 100%。宠物常规表为空，冻碎才有一枚[[reference/prefabs/lavae-items#冷冻虫卵的定位|冷冻虫卵]]。结算按死亡事件到图时是否有 `frozen`／`thawing` 标签选择，且掉落还过通用生成规则。 [随从掉表](../../../raw/current/scripts/prefabs/lavae.lua#L14-L30) · [宠物掉表](../../../raw/current/scripts/prefabs/lavae_pet.lua#L18-L21) · [宠物覆盖](../../../raw/current/scripts/prefabs/lavae_pet.lua#L171-L172) · [死亡分派](../../../raw/current/scripts/stategraphs/SGlavae.lua#L11-L17) · [普通和冻碎结算](../../../raw/current/scripts/stategraphs/SGlavae.lua#L276-L354) · [掉表消费](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)

## 验证记录

- Steam build 26474873 静态核对两注册、宿主的直接生成／退场接线、宠物喂养和掉落。龙蝇整场战斗、跨分片迁移及卵的全部温区由关联主题承接，未实机运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boss-minions-index|首领随从与召唤部件]]。
