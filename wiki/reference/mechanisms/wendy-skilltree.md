---
title: 温蒂技能树
created: 2026-12-01
updated: "2026-12-20"
type: mechanism
summary: 按温蒂技能的前置条件定位骨灰罐、幽灵灵药、小惊吓、墓碑、指令和亲和的消费者，并说明阿比盖尔重建时如何接入亲和。
aliases: [温蒂技能树, skilltree_wendy, 受佑姐妹骨灰罐, 鬼魂复仇, 小惊吓任务, 幽灵团队, 暗影姐妹情, 月亮姐妹情]
tags: [mechanism, data, callback, recipe, tuning, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_wendy.lua, prefabs/skilltree_defs.lua, components/skilltreeupdater.lua, skilltreedata.lua, languages/chinese_s.po, prefabs/wendy.lua, prefabs/abigail.lua, components/ghostlybond.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, prefabs/sisturn.lua, components/sisturnregistry.lua, components/sanityauraadjuster.lua, util/sourcemodifierlist.lua, components/sanity.lua, containers.lua, componentutil.lua, components/combat.lua, prefabs/ghostly_elixirs.lua, prefabs/elixir_container.lua, components/container.lua, recipes.lua, components/builder.lua, components/avengingghost.lua, prefabs/smallghost.lua, prefabs/gravestone.lua, prefabs/flower_evil.lua, components/decoratedgrave_ghostmanager.lua, prefabs/abigail_flower.lua, prefabs/ghostcommand_defs.lua, stategraphs/SGabigail.lua, tuning.lua, componentactions.lua, actions.lua, prefabs/moondial.lua, components/ghostgestalter.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 温蒂技能树

## 快速判断

- **改学习门槛。** 温蒂的树由 `skilltree_defs` 加载 `prefabs/skilltree_wendy.lua`。`connects` 定义后继，节点的 `locks` 指定必须满足的锁。原版的树数据从 `STRINGS.SKILLTREE.WENDY` 取节点标题与说明。同版有四级幽灵团队的翻译文本，指令分支定义止于 `wendy_ghostcommand_3`，该节点给两条指令。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L282-L310) [节点与字符串](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L37-L53) [连线与锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L77) [指令分支](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L237-L260) [遗留译名](../../../raw/current/scripts/languages/chinese_s.po#L370030-L370032)
- **改生效条件。** 配方看 `builder_skill`，节点行为看主模拟激活／撤销回调或消费者当时查询的 `IsActivated`。技能节点的 `tags` 供技能树分组与计数，实体配方、交互和伤害用的标签由回调显式增删。[分组](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L39-L51) [技能标签计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [回调进入主模拟](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L108) [制作门槛](../../../raw/current/scripts/components/builder.lua#L869-L880) [实体标签例子](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L110-L125)
- **改伙伴效果。** 有的状态在学习时写现存阿比盖尔，有的落在幽灵绑定、法术执行或世界状态更新。直接生成一个 `abigail` 之后，还要沿温蒂的 `ghostlybond` 与幽灵的 `LinkToPlayer` 核对接线。基础绑定与退出见 [[reference/prefabs/wendy#阿比盖尔的绑定与召回|温蒂本体]]。[初始化](../../../raw/current/scripts/components/ghostlybond.lua#L147-L165) [亲和恢复](../../../raw/current/scripts/prefabs/abigail.lua#L407-L459) [世界状态入口](../../../raw/current/scripts/prefabs/wendy.lua#L259-L279)

## 关键接口

下表的箭头对应树的后继关系。正常学习还需当前 XP 有空余点数；锁只用来检查前置，技能键才用于 `IsActivated`。分组标识以源码命名为准。[可分配点与门槛](../../../raw/current/scripts/skilltreedata.lua#L400-L436) [技能编号和锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L32-L43)

### 受佑姐妹骨灰罐 · `wendy_sisturn_*`

三个节点按 1 → 2 → 3 学习。世界注册表汇总已填满的罐，分别记录有没有活跃罐、有没有月树花满罐。填满和取花才依库存改变罐的表现、光环和世界状态。详细实体流程见 [[reference/prefabs/sisturn#世界状态与阿比盖尔|姐妹骨灰罐]]。[三个节点](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L55-L106) [三个译名](../../../raw/current/scripts/languages/chinese_s.po#L370210-L370232) [装花后更新](../../../raw/current/scripts/prefabs/sisturn.lua#L210-L223) [状态汇总](../../../raw/current/scripts/components/sisturnregistry.lua#L25-L49)

| 节点 | 修改对象和实际消费者 |
|---|---|
| `wendy_sisturn_1` | 罐 `onbuilt` 记录建造者 `userid`，按其技能把存物腐烂速率乘 0.5。罐存储建造者和配置，读档调用 `ApplySkillModifiers`；角色技能初始化或变动发世界事件，当前罐的监听核对建造者 ID 才重读配置。[建造者配置](../../../raw/current/scripts/prefabs/sisturn.lua#L24-L45) [建造](../../../raw/current/scripts/prefabs/sisturn.lua#L76-L86) [保存／载入](../../../raw/current/scripts/prefabs/sisturn.lua#L249-L270) [倍率](../../../raw/current/scripts/tuning.lua#L8647) [角色通知](../../../raw/current/scripts/prefabs/wendy.lua#L296-L320) [罐监听](../../../raw/current/scripts/prefabs/sisturn.lua#L350-L355) |
| `wendy_sisturn_2` | 建造者配置另把罐内置光环的幅值档取为 `SANITYAURA_MED`，供后续 `update_sanityaura` 使用。节点还启动温蒂身上每秒一次的 `sanityauraadjuster`。世界有活跃罐时，按离**温蒂** 25 的范围收集玩家，为其负光环倍率叠加以该温蒂为来源的 0.75 修正，离开集合时按来源和键移除。[光环读配置](../../../raw/current/scripts/prefabs/sisturn.lua#L24-L43) [罐光环幅值](../../../raw/current/scripts/tuning.lua#L2218) [满罐光环计算](../../../raw/current/scripts/prefabs/sisturn.lua#L114-L127) [启停](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L66-L77) [周期](../../../raw/current/scripts/components/sanityauraadjuster.lua#L14-L24) [范围与修正](../../../raw/current/scripts/prefabs/wendy.lua#L101-L148) [负光环修正系数](../../../raw/current/scripts/tuning.lua#L8646) [负光环消费](../../../raw/current/scripts/components/sanity.lua#L484-L486) |
| `wendy_sisturn_3` | 物品准入查**打开罐的人**。他有节点时可放普通花瓣、深色花瓣和月树花，无打开者的读档等分支也可放这三种。已有绑定幽灵与月树花满罐时，温蒂或技能回调向幽灵加 `player_damagescale`，战斗按这个标签决定目标是否纳入玩家伤害倍率逻辑；另外，阿比盖尔的回复灵药读取其领袖技能和世界满罐状态。[容器判定](../../../raw/current/scripts/containers.lua#L818-L832) [状态更新](../../../raw/current/scripts/prefabs/wendy.lua#L259-L279) [节点启停](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L80-L103) [标签消费者](../../../raw/current/scripts/componentutil.lua#L1607-L1613) [战斗分支](../../../raw/current/scripts/components/combat.lua#L876-L892) [回复逻辑](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L89-L146) |

**回复灵药。** 已有 `ghostly_healing` 灵药、阿比盖尔的领袖已激活 `wendy_sisturn_3`、世界有月树花满罐，且阿比盖尔未进 limbo、状态图也没有 `dissipate`，`updatehealingbuffs()` 才把当前剩余时间乘 2，并记录 `slowed`。条件退出会把剩余时间除 2。快、慢回复每次结算都检查同一领袖技能、月树花满罐及阿比盖尔未标 `INLIMBO`，满足时单次回复乘 0.5。排查两个效果应分别看各自条件和调用时机。[计时器变更](../../../raw/current/scripts/prefabs/abigail.lua#L747-L777) [缓慢回复](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L89-L122) [快速回复](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L124-L146) [召出刷新](../../../raw/current/scripts/stategraphs/SGabigail.lua#L320-L329) [回挂刷新](../../../raw/current/scripts/stategraphs/SGabigail.lua#L410-L424)

### 灵药 · `wendy_potion_*`

| 依次学习 | 修改对象和实际消费者 |
|---|---|
| `container` · 野餐盒 | `elixir_container` 配方查节点；开箱另要求实体标签 `elixircontaineruser`，该标签由节点回调增删。详见 [[reference/prefabs/character-containers|角色专属容器]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L110-L125) [配方](../../../raw/current/scripts/recipes.lua#L162) [容器限制](../../../raw/current/scripts/prefabs/elixir_container.lua#L111-L114) [标签检查](../../../raw/current/scripts/components/container.lua#L1650-L1653) |
| `revive` · 恐怖经历 | 开放 `ghostlyelixir_revive`。伙伴侧药效 `ONAPPLY` 取目标的 follower 领袖，其有 `ghostlybond` 才设羁绊等级为 3。玩家侧独立结算理智、饥饿与生命惩罚恢复。[前置](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L127-L133) [配方](../../../raw/current/scripts/recipes.lua#L157) [目标分支](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L285-L316) |
| `duration` · 药效强劲 | 施用后按**施用者**技能和灵药的 `skill_modifier_long_duration` 标记，给 `decay` 定时器用 `1 + TUNING.SKILLS.WENDY.POTION_DURATION_MOD`，原版取 2 倍。基础持续时间还按目标是否是玩家选择。[分支](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L135-L145) [施用](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L348-L366) [计时器](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L556-L570) [倍率](../../../raw/current/scripts/tuning.lua#L7325-L7333) |
| `yield` · 额外产出 | 制作者有技能且实际制作时，配方的 `override_numtogive_fn` 分别以 0.4、0.1 为基础概率走幸运修正掷骰，每次命中多一剂。基础一剂加两次命中可得三剂，UI 分支只返回 1。基础灵药和三个技能灵药共用这段逻辑。[回调](../../../raw/current/scripts/recipes.lua#L129-L159) [概率](../../../raw/current/scripts/tuning.lua#L9372-L9373) [制作读取](../../../raw/current/scripts/components/builder.lua#L747-L750) |

药剂具体效果与施用入口见 [[reference/prefabs/ghost-remedies|幽魂花与阿比盖尔药剂]]。[技能译名](../../../raw/current/scripts/languages/chinese_s.po#L370130-L370162)

### 鬼魂复仇、小惊吓任务与哀悼荣耀

| 节点 | 修改对象和实际消费者 |
|---|---|
| `wendy_avenging_ghost` · 鬼魂复仇 | 公共玩家在主模拟监听自己变鬼，扫描 `PLAYER_CAMERA_SEE_DISTANCE` 内带 `player` 标签的实体。找到任一有技能者，即可给**刚变鬼的玩家**启动复仇，按时段使用阿比盖尔基准伤害，开启自己的光环。默认 15 秒，范围命中触发 `onareaattackother` 后 1.1 秒内计时按半速消耗；到期或复活时清光环与 FX、恢复原伤害。已有剩余时间的玩家鬼魂另有读档回放。[节点](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L149-L157) [译名](../../../raw/current/scripts/languages/chinese_s.po#L369990-L369992) [公共装配](../../../raw/current/scripts/prefabs/player_common.lua#L2524-L2528) [触发与读档任务](../../../raw/current/scripts/components/avengingghost.lua#L5-L52) [邻近门槛](../../../raw/current/scripts/components/avengingghost.lua#L71-L88) [启用与清理](../../../raw/current/scripts/components/avengingghost.lua#L90-L174) |
| `wendy_smallghost_1` → `2` → `3` · 小惊吓任务 | 1 级在墓碑日更时增加小幽灵出现掷骰的概率项，开任务时还改玩具中心的寻点距离。2 级在开任务时提高玩具数量，配置加 3 个。第 3 级在拾到玩具时检查小幽灵的当前领袖，满足则每次额外生成一朵哀悼荣耀。[学习次序](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L160-L182) [译名](../../../raw/current/scripts/languages/chinese_s.po#L370240-L370262) [墓碑日更](../../../raw/current/scripts/prefabs/gravestone.lua#L23-L39) [玩具布置](../../../raw/current/scripts/prefabs/smallghost.lua#L160-L181) [数量配置](../../../raw/current/scripts/tuning.lua#L4776-L4787) [奖励生成](../../../raw/current/scripts/prefabs/smallghost.lua#L292-L305) |
| `wendy_ghostflower_butterfly` → `hat` → `grave` · 哀悼荣耀 | 依次用 `builder_skill` 解锁普通蝴蝶与月蛾、幽魂花冠、多年生植物祭坛。制作门槛落在配方；祭坛建成后，调谐和复活走其自己的组件。详见 [[reference/prefabs/wendy_resurrectiongrave#建造调谐与回档|祭坛接入]]。[学习次序](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L184-L206) [译名](../../../raw/current/scripts/languages/chinese_s.po#L370040-L370062) [配方](../../../raw/current/scripts/recipes.lua#L163-L166) |
| `wendy_gravestone_1` → `wendy_makegravemounds` · 墓碑 | 一级回调增删墓碑升级及 `gravedigger_user` 标签，挖墓动作候选查后者，执行走工具与 `gravediggable`。装饰墓碑的幽灵管理器按技能寻找附近墓，采摘邪恶花也按此技能改变理智增减符号。二级开放灵魂容器 `graveurn` 和产品为 `wendy_recipe_gravestone` 的手作墓碑配方。[节点回调](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L208-L235) [动作判定](../../../raw/current/scripts/componentactions.lua#L2370-L2374) [挖墓执行](../../../raw/current/scripts/actions.lua#L6239-L6252) [墓地管理](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L157-L167) [采花](../../../raw/current/scripts/prefabs/flower_evil.lua#L25-L32) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L345680-L345682) [制作](../../../raw/current/scripts/recipes.lua#L160-L161) |

### 幽灵团队 · `wendy_ghostcommand_*`

1 → 2 → 3 分别在指令表加入「逃离」「攻击」「惊吓和作祟」。花的 `GetGhostCommandsFor(owner)` 保留基础轮盘动作，再按持有者技能加入对应条目，玩家更替时花会撤销旧监听、接入新持有者。`DoGhostSpell` 检查公共和对应冷却（玩家有冷却组件时）、伙伴引用、伙伴是否已死，再派事件或切状态；派发后立即设置 4 秒公共冷却。此处的成功值表示派发成功，实体侧仍能拒绝该指令。例：逃离进入 `DoGhostEscape`，若幽灵已处在带 `nocommand` 的状态会直接返回。各指令终止和形态分支见 [[reference/prefabs/abigail#技能指令|阿比盖尔技能指令]]。[学习次序](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L237-L260) [指令配置](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L172-L183) [攻击](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L210-L232) [惊吓](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L259-L271) [作祟](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L299-L319) [译名](../../../raw/current/scripts/languages/chinese_s.po#L334995-L335012) [组装](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L345-L365) [拥有者监听](../../../raw/current/scripts/prefabs/abigail_flower.lua#L135-L167) [派发门槛](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L124-L151) [公共冷却](../../../raw/current/scripts/tuning.lua#L8632-L8634) [实体拒绝](../../../raw/current/scripts/prefabs/abigail.lua#L468-L486)

### 暗影与月亮姐妹情 · `wendy_shadow_*`／`wendy_lunar_*`

两支内部分别是 1 → 2 → 3。可操作界面中首级各用两个共同锁，一个检查 `TheGenericKV` 的击杀记录字符串 `"1"`，暗影看 `fuelweaver_killed`，月亮看 `celestialchampion_killed`；另一个按激活节点的 `lunar_favor` 或 `shadow_favor` 排除相反亲和。击杀锁在只读查询会返回 `"question"`。[暗影节点](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L265-L275) [月亮节点](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L333-L343) [暗影击杀与互斥](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L159-L195) [月亮击杀与互斥](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L207-L242)

| 节点 | 修改对象和实际消费者 |
|---|---|
| `shadow_1`／`lunar_1` | 主模拟的激活回调给温蒂 `player_shadow_aligned`／`player_lunar_aligned`，给现存阿比盖尔 `shadow_aligned`／`lunar_aligned`。分别向两者已存在的伤害类型组件登记同亲和抗性倍率 0.9、对方亲和攻击倍率 1.1，并给阿比盖尔基础位面防御 15。撤销时按来源和键移除修正及标签，并将幽灵基础位面防御设回 0。温蒂自身的基础位面防御不由此节点设置。[暗影启停](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L277-L318) [月亮启停](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L345-L386) [配置](../../../raw/current/scripts/tuning.lua#L7325-L7335) |
| `shadow_2`／`lunar_2` | 对应技能灵药各自走 `builder_skill`，施用到阿比盖尔进入 `super_elixir_buff` 槽。暗影灵药使她的范围攻击换用暗影易伤。月亮灵药按幽灵是否带 `gestalt` 给不同位面伤害，形态变更会重新登记该灵药的位面加成。[配方](../../../raw/current/scripts/recipes.lua#L158-L159) [双槽与月亮应用](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L319-L366) [暗影易伤选择](../../../raw/current/scripts/prefabs/abigail.lua#L382-L396) [形态变更](../../../raw/current/scripts/prefabs/abigail.lua#L662-L700) |
| `shadow_3` | 温蒂监听自身 `murdered`。已点技能、纽带有幽灵且幽灵没有 `INLIMBO` 时，读取事件 `stackmult` 调幽灵 `DoShadowBurstBuff`。库存 `MURDER` 是生产该事件的入口之一。首次创建 buff 先有 8 秒，再按剩余堆叠量延长，总剩余最多 160 秒。阿比盖尔据 buff 取额外位面伤害，防御加成在 buff 附着与移除时增删。[监听](../../../raw/current/scripts/prefabs/wendy.lua#L414-L418) [门槛](../../../raw/current/scripts/prefabs/wendy.lua#L251-L256) [事件生产](../../../raw/current/scripts/actions.lua#L3180-L3184) [计时](../../../raw/current/scripts/prefabs/abigail.lua#L592-L605) [伤害](../../../raw/current/scripts/prefabs/abigail.lua#L284-L300) [防御与清理](../../../raw/current/scripts/prefabs/abigail.lua#L1216-L1267) [时长配置](../../../raw/current/scripts/tuning.lua#L7337-L7339) |
| `lunar_3` | 月晷装 `ghostgestalter`，交互候选按执行者技能给 `MUTATE`。服务端月晷回调另要求地表、夜间、纽带有幽灵并已完成召唤。普通形态在满月或非新月且 `iswaxingmoon` 为真时可切月灵，月灵在新月或非满月且 `iswaxingmoon` 为假时可切回。实际作用由阿比盖尔的 `gestalt_mutate` 事件进入状态图。详见 [[reference/prefabs/moondial#阿比盖尔形态转换|月晷形态转换]]。[动作候选](../../../raw/current/scripts/componentactions.lua#L633-L637) [动作执行](../../../raw/current/scripts/actions.lua#L6261-L6270) [组件分派](../../../raw/current/scripts/components/ghostgestalter.lua#L43-L47) [月晷接入](../../../raw/current/scripts/prefabs/moondial.lua#L201-L206) [月相与召唤门槛](../../../raw/current/scripts/prefabs/moondial.lua#L116-L144) [幽灵请求](../../../raw/current/scripts/prefabs/abigail.lua#L727-L737) |

## 关键流程

### 已学技能时绑定新伙伴或从档案重绑

1. **伙伴已在。** 激活首级亲和会同时给温蒂和现存的阿比盖尔写配置。组件之后若因 `onremove` 补生阿比盖尔，新的 `LinkToPlayer` 读取的是温蒂此时的实体亲和标签，重设自身标签、抗性、伤害加成及基础位面防御。纽带召唤已有实体时走返回场景和换肤。[激活写入](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L277-L296) [月亮写入](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L345-L364) [删除后补生](../../../raw/current/scripts/components/ghostlybond.lua#L9-L12) [链接重置](../../../raw/current/scripts/prefabs/abigail.lua#L430-L458) [召出路径](../../../raw/current/scripts/components/ghostlybond.lua#L167-L186)
2. **先重绑，后重放技能。** 温蒂存档的纽带载入阶段重建伙伴，设存档时的召唤完成标志。技能组件的 `OnLoad` 只缓存选择数据，主模拟握手到 `STC_SENDINGSTATE` 才尝试读回。只有角色匹配（或旧档无角色名）且选择通过校验时才重放激活，因此加载后可从亲和回调再次写入已存在的幽灵。握手到 `READY` 时温蒂再发 `wendy_sisturnskillchanged`，世界中匹配该建造者的罐才重新计算技能配置。[纽带恢复](../../../raw/current/scripts/components/ghostlybond.lua#L65-L92) [技能载入与重放](../../../raw/current/scripts/components/skilltreeupdater.lua#L250-L285) [握手节点](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1094-L1100) [初始化通知](../../../raw/current/scripts/prefabs/wendy.lua#L317-L320) [接线](../../../raw/current/scripts/prefabs/wendy.lua#L409-L412) [罐刷新条件](../../../raw/current/scripts/prefabs/sisturn.lua#L350-L355)

## 常见陷阱与限制

- **停掉二级骨灰罐轮询时的状态。** `StopTask()` 取消轮询，现有玩家列表和此前登记的修正仍可能留在场。正常轮询时离开集合才逐个清理，来源实体移除则由 `SourceModifierList` 的 `onremove` 清理。如果模组需要游戏内撤销立刻生效，应同时对旧集合移除同来源、同键的修正。[停止／开始](../../../raw/current/scripts/components/sanityauraadjuster.lua#L7-L24) [来源和键](../../../raw/current/scripts/prefabs/wendy.lua#L119-L144) [来源移除](../../../raw/current/scripts/util/sourcemodifierlist.lua#L64-L97)
- **深色花瓣满罐的符号。** 进出物触发的 `update_sanityaura` 会按满罐类型赋正负号；建造者技能刷新走 `ApplySkillModifiers`，直接给已存在的光环写新幅值。新增状态刷新时应明确要复用哪条更新路径。[类型与符号](../../../raw/current/scripts/prefabs/sisturn.lua#L89-L127) [技能赋值](../../../raw/current/scripts/prefabs/sisturn.lua#L39-L45) [刷新事件](../../../raw/current/scripts/prefabs/sisturn.lua#L350-L355)
- **直接构造指令或变形动作。** `MUTATE` 的动作执行只查目标组件再进月晷的条件，技能在候选收集处检查；花的轮盘条目负责检查技能，`DoGhostSpell` 负责检查幽灵与冷却。模组自行构造此类动作或调用时，需要在自己的入口校验所需技能和条件。[月晷候选](../../../raw/current/scripts/componentactions.lua#L633-L637) [执行](../../../raw/current/scripts/actions.lua#L6261-L6270) [轮盘筛选](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L345-L365) [指令分派](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L124-L151)

## 验证记录

- 源码审阅于 2026-12-01，Steam buildid 26797476。核对各分支前置和主要消费者、骨灰罐效果的不同宿主、指令派发与执行边界，以及亲和在伙伴更换和重连时的接线。
- 未覆盖第三方节点的网络兼容、所有灵药数值、墓碑产物的完整生命周期和联机时序实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制索引]]。
