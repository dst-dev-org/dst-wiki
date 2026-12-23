---
title: "食物增益（foodbuffs）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "六个食用增益的实际施加入口、受益组件与同键续期。覆盖辣味攻击、蒜香减伤、甜味工作、蓝带鱼排免湿，以及蘑菇蛋糕的抗困与短时免疫。"
aliases: [buff_attack, buff_playerabsorption, buff_workeffectiveness, buff_moistureimmunity, buff_sleepresistance, buff_sleepimmunity, 食物增益, 调味增益, 免湿, 抗困, 蘑菇蛋糕防睡]
tags: [prefab, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/combat.lua, components/debuff.lua, components/debuffable.lua, components/edible.lua, components/eater.lua, components/grogginess.lua, components/health.lua, components/moisture.lua, components/moistureimmunity.lua, components/wisecracker.lua, components/workmultiplier.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/foodbuffs.lua, prefabs/player_common.lua, preparedfoods.lua, preparedfoods_warly.lua, spicedfoods.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 食物增益（foodbuffs）

## 快速判断

- 辣味、蒜香和甜味料理吃下后分别申请攻击、减伤和工作增益。蓝带鱼排申请免湿。蘑菇蛋糕清理符合条件的食者当前困倦，再分别申请抗困与短时免疫。[调味回调](../../../raw/current/scripts/spicedfoods.lua#L5-L22)、[鱼排回调](../../../raw/current/scripts/preparedfoods_warly.lua#L91-L108)、[蛋糕回调](../../../raw/current/scripts/preparedfoods.lua#L866-L876)
- 改效果时看各变体的附着／撤销函数和消费组件。改时长看注册行传入的配置。同键再施加只走续期，六项都复用已有的修改来源。[注册与配置](../../../raw/current/scripts/prefabs/foodbuffs.lua#L213-L225)、[续期](../../../raw/current/scripts/prefabs/foodbuffs.lua#L163-L171)、[同键选择](../../../raw/current/scripts/components/debuffable.lua#L95-L108)
- 本体在主模拟创建并附着，食者的台词通过事件处理。工厂也提供伏特羊肉冻使用的带电增益，单独见 [[reference/prefabs/electricchargedfx|充电效果]]。[非联网本体](../../../raw/current/scripts/prefabs/foodbuffs.lua#L182-L208)、[台词接收](../../../raw/current/scripts/components/wisecracker.lua#L307-L319)

## 注册与构造

`prefablist` 加载 `foodbuffs`，工厂用 `"buff_" .. name` 生成注册名。下表时长按默认 30 秒一格、16 格一日、白昼基准 10 格换算。蓝带鱼排、蘑菇蛋糕的简中名取食物键。这六个内部效果在简中 `NAMES` 表中无独立键。[加载](../../../raw/current/scripts/prefablist.lua#L460)、[注册工厂](../../../raw/current/scripts/prefabs/foodbuffs.lua#L213-L225)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L27)、[食物译名](../../../raw/current/scripts/languages/chinese_s.po#L345760-L345762)、[蛋糕译名](../../../raw/current/scripts/languages/chinese_s.po#L352145-L352147)

| 注册名 | 施加入口与目标键 | 挂载效果、默认时长与清理 |
|---|---|---|
| `buff_attack` | 辣味食物食者，键等于注册名 | 目标有 `combat` 时给外部攻击倍率一项 ×1.2，240 秒后移除该来源。倍率进入 `CalcDamage` 的普通伤害计算。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L219)、[附着与撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L17-L27)、[伤害计算](../../../raw/current/scripts/components/combat.lua#L938-L946) |
| `buff_playerabsorption` | 蒜香食物食者；键等于注册名 | 目标有 `health` 时给外部吸收列表加 1/3，240 秒后移除该来源。负生命变化且允许吸收时，结算乘 `max(1 − 外部吸收之和, 0)`。旧的 `playerabsorb` 字段另有施害者条件。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L220)、[附着与撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L5-L15)、[加法语义](../../../raw/current/scripts/components/health.lua#L88-L92)、[结算](../../../raw/current/scripts/components/health.lua#L624-L630) |
| `buff_workeffectiveness` | 甜味食物食者，键等于注册名 | 为食者挂载或复用 `workmultiplier`，砍、凿和锤的工作量各乘 2，240 秒。拆除三项来源即可。工具工作量公式还会算工具与目标等各项修正。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L221)、[动作表](../../../raw/current/scripts/prefabs/foodbuffs.lua#L29-L44)、[工作量](../../../raw/current/scripts/actions.lua#L1694-L1718)、[各动作入口](../../../raw/current/scripts/actions.lua#L1749-L1783)、[倍率组件](../../../raw/current/scripts/components/workmultiplier.lua#L9-L25) |
| `buff_moistureimmunity` | 蓝带鱼排食者；键等于注册名 | 300 秒；带 `wet` 标签的食者跳过附着逻辑。其余食者添加免湿来源，有 `moisture` 的目标会在首个强制干燥来源生效时归零湿度并暂停更新。最后一个强制干燥来源移除后恢复更新。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L222)、[附着和撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L46-L59)、[免湿来源](../../../raw/current/scripts/components/moistureimmunity.lua#L21-L55)、[强制干燥](../../../raw/current/scripts/components/moisture.lua#L48-L97) |
| `buff_sleepresistance` | 蘑菇蛋糕食者；键 `shroomsleepresist` | 有 `grogginess` 时加 10 点困倦抵抗，影响默认倒地阈值，480 秒后移除此来源。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L224)、[附着和撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L106-L116)、[默认阈值](../../../raw/current/scripts/components/grogginess.lua#L53-L55)、[抵抗读取](../../../raw/current/scripts/components/grogginess.lua#L114-L116) |
| `buff_sleepimmunity` | 蘑菇蛋糕食者；键 `shroomsleepimmunity` | 有 `grogginess` 时给困倦组件加免疫来源，`AddGrogginess` 见免疫提前返回，30 秒后移除此来源。这项禁用自身附着与脱离台词键。[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L225)、[附着和撤销](../../../raw/current/scripts/prefabs/foodbuffs.lua#L118-L128)、[困倦入口](../../../raw/current/scripts/components/grogginess.lua#L170-L175) |

数值来源见[攻击、减伤、工作和免湿](../../../raw/current/scripts/tuning.lua#L4641-L4650)及[困倦抵抗和免疫](../../../raw/current/scripts/tuning.lua#L5627-L5630)。

## 关联机制导航

| 对象 | 接入与生效条件 | 入口 |
|---|---|---|
| 食物与食者 | 食用回调对食者请求 `AddDebuff`。组件需启用，常规调用还会检查死亡和玩家鬼魂；首次同键才生成效果。调味料理有原回调时，调味回调先执行。 | [食用](../../../raw/current/scripts/components/eater.lua#L248-L276)、[食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)、[门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[调味包装](../../../raw/current/scripts/spicedfoods.lua#L60-L75)、[[reference/components/debuffable]] |
| 附着与清理 | 主模拟隐形实体用 `debuff` 挂到食者，监听食者死亡。计时器 `buffover` 到期、目标死亡或移除对应键后走脱离。同键续期从完整配置时长重新倒计时。这些效果设置了 `keepondespawn`，玩家的常规离场清理会跳过它们。 | [停用与工厂](../../../raw/current/scripts/prefabs/foodbuffs.lua#L134-L208)、[离场过滤](../../../raw/current/scripts/components/debuffable.lua#L39-L48)、[按键移除](../../../raw/current/scripts/components/debuffable.lua#L110-L119)、[停用实现](../../../raw/current/scripts/components/debuff.lua#L28-L51)、[离场调用](../../../raw/current/scripts/prefabs/player_common.lua#L1431-L1436) |
| 台词 | 带台词的变体在附着、续期、脱离发送事件。玩家的 `wisecracker` 按台词优先级择一。当更新逻辑允许说话时，通过 `talker` 发出。 | [事件数据](../../../raw/current/scripts/prefabs/foodbuffs.lua#L140-L179)、[记录与优先级](../../../raw/current/scripts/components/wisecracker.lua#L307-L319)、[台词分支](../../../raw/current/scripts/components/wisecracker.lua#L595-L600)、[简中台词示例](../../../raw/current/scripts/languages/chinese_s.po#L5920-L5922) |

## 常见陷阱与限制

- 蘑菇蛋糕当前困倦的重置发生在两个挂接请求之前，并有自身的组件、存活与非鬼魂检查。移除或查询两项效果要用蛋糕传入的两个登记键。短效拦截的是 `AddGrogginess`，对直接换状态或其他睡眠机制需查对应入口。[回调](../../../raw/current/scripts/preparedfoods.lua#L866-L876)、[按键获取](../../../raw/current/scripts/entityscript.lua#L2143-L2146)、[免疫门禁](../../../raw/current/scripts/components/grogginess.lua#L170-L173)

## 验证记录

- 源码审阅（Steam build 26797476）覆盖六项注册、原版施加、消费者、续期、脱离与台词。
- 未覆盖完整存读档时序、各角色台词、骑乘攻击或装备组合的实测数值、其他睡眠入口。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
