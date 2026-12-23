---
title: 旺达（wanda）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 定位旺达的初始三维、伤害转老化、年龄档位修正、怀表门禁与回春、倒走及复活，以及角色基础皮肤和年龄／幽灵外观。此版本原版未注册旺达技能树。
aliases: [wanda, 旺达, 旺达基础属性, 旺达年龄, 旺达老化, 旺达回春, 旺达怀表权限, 旺达倒走历史, 旺达技能树, 旺达皮肤, wanda_bishop, wanda_bishop_d, wanda_bishop_p, wanda_formal, wanda_hazard, wanda_ice, wanda_lunar, wanda_masquerade, wanda_nature, wanda_none, wanda_pirate, wanda_rose, wanda_shadow, wanda_steampunk, wanda_survivor, wanda_victorian, wanda_western, wanda_whiterabbit, wanda_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wanda.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/oldager.lua, components/age.lua, widgets/wandaagebadge.lua, components/combat.lua, components/inventory.lua, components/drownable.lua, components/thief.lua, components/staffsanity.lua, prefabs/staff_common.lua, components/positionalwarp.lua, components/pocketwatch.lua, components/pocketwatch_dismantler.lua, prefabs/pocketwatch.lua, prefabs/pocketwatch_common.lua, prefabs/pocketwatch_portal.lua, prefabs/pocketwatch_weapon.lua, components/equippable.lua, actions.lua, componentactions.lua, recipes.lua, components/builder.lua, stategraphs/SGwilson.lua, entityscript.lua, components/foodaffinity.lua, components/edible.lua, preparedfoods.lua, prefabs/skilltree_defs.lua, screens/playerinfopopupscreen.lua, languages/chinese_s.po, prefabs/skinprefabs.lua, prefabskin.lua, prefabskins.lua, networking.lua, components/skinner.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 旺达（wanda）

旺达由 `MakePlayerCharacter("wanda", …)` 交给公共工厂，最终返回名为 `wanda` 的 Prefab。简中显示键为 `STRINGS.NAMES.WANDA`。角色的依赖表列有年龄转换和攻击特效，实际生成点见下文，特效分别由[[reference/prefabs/oldager_become_younger_front_fx|年龄转换特效]]与[[reference/prefabs/wanda_attack_pocketwatch_old_fx|旺达怀表攻击与治疗特效]]页承接。倒走落点标记另归[[reference/prefabs/pocketwatch_warp_marker|怀表与传送门附属表现]]。[角色依赖与注册](../../../raw/current/scripts/prefabs/wanda.lua#L20-L40) [具名调用](../../../raw/current/scripts/prefabs/wanda.lua#L446) [公共工厂返回值](../../../raw/current/scripts/prefabs/player_common.lua#L2966-L2973) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L354535-L354537)

## 基础属性与固有能力

### 出生属性与初始化位置

常规生存模式下，公共工厂先执行 `common_postinit`，同步角色使用的标签与表现配置。非主模拟在 `SetPristine()` 后返回。主模拟则先装配三项属性组件并设公共默认值，再调用旺达的 `master_postinit` 覆盖上限，挂接寿命和怀表相关组件。修改旺达出生值从该回调查起，已有存档的当前寿命由 `health:OnLoad` 恢复。[共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2534-L2540) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [公共初值](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [角色回调](../../../raw/current/scripts/prefabs/player_common.lua#L2923-L2927) [寿命读档](../../../raw/current/scripts/components/health.lua#L155-L179)

| 属性 | 常规新生初值／上限 | 实际设置 |
|---|---|---|
| 剩余寿命 | 42／60 年，表盘 38 岁 | `health:SetMaxHealth(TUNING.WANDA_OLDAGER)` 先设满 60，再用 `SetPercent(0.70, true)` 写入 42。表盘按 `20 + (1 - health比例) × 60` 显示年龄并取最接近的整数岁。[配置](../../../raw/current/scripts/tuning.lua#L2749-L2752) [角色设置](../../../raw/current/scripts/prefabs/wanda.lua#L410-L415) [组件写值](../../../raw/current/scripts/components/health.lua#L504-L508) [写比例](../../../raw/current/scripts/components/health.lua#L547-L554) [表盘上下界](../../../raw/current/scripts/tuning.lua#L5019-L5023) [表盘公式](../../../raw/current/scripts/widgets/wandaagebadge.lua#L182-L191) |
| 饥饿 | 175／175 点 | `hunger:SetMax(TUNING.WANDA_HUNGER)` 同时写上限和当前值，基础饥饿速率仍在公共工厂设置。[角色设置](../../../raw/current/scripts/prefabs/wanda.lua#L427-L429) [常量](../../../raw/current/scripts/tuning.lua#L2749-L2752) [组件写值](../../../raw/current/scripts/components/hunger.lua#L48-L55) [公共速率](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2770) |
| 理智 | 200／200 点 | `sanity:SetMax(TUNING.WANDA_SANITY)` 同时写上限和当前值。此常量取自 `wilson_sanity`。[角色设置](../../../raw/current/scripts/prefabs/wanda.lua#L427-L429) [常量来源](../../../raw/current/scripts/tuning.lua#L37-L41) [常量](../../../raw/current/scripts/tuning.lua#L2749-L2752) [组件写值](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

默认模式的旺达起始物品是 1 只不老表和 3 份时间碎片，角色按游戏模式选择清单，公共 `OnNewSpawn` 发放。太妃糖 `taffy` 的亲和倍率登记为 1.6，乘到该食物的饥饿收益。其负生命效果是食物数据中的独立字段。[起始物品](../../../raw/current/scripts/tuning.lua#L3474-L3481) [选表](../../../raw/current/scripts/prefabs/wanda.lua#L35-L40) [赋值](../../../raw/current/scripts/prefabs/wanda.lua#L390-L391) [发放](../../../raw/current/scripts/prefabs/player_common.lua#L1479-L1486) [亲和登记](../../../raw/current/scripts/prefabs/wanda.lua#L408) [亲和查找](../../../raw/current/scripts/components/foodaffinity.lua#L69-L79) [倍率](../../../raw/current/scripts/tuning.lua#L2078-L2081) [食物收益](../../../raw/current/scripts/components/edible.lua#L96-L118) [太妃糖数据](../../../raw/current/scripts/preparedfoods.lua#L33-L46) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L353030-L353032)

### 伤害如何变成老化

公共玩家组件 `age` 按游戏时钟和暂停时间记录存活时长，并将其折算为存活天数供玩家资料和生存成就使用。旺达的剩余寿命存于 `health.currenthealth`，由 `health` 存读档，年龄表盘读取生命比例换算岁数。`oldager` 负责把自然流逝和排队的受伤／回春量累积到整数年，再结算到这份寿命。[公共装配](../../../raw/current/scripts/prefabs/player_common.lua#L2804) [天数及成就](../../../raw/current/scripts/components/age.lua#L3-L18) [生存计时](../../../raw/current/scripts/components/age.lua#L25-L35) [时间与天数换算](../../../raw/current/scripts/components/age.lua#L51-L61) [寿命存读档](../../../raw/current/scripts/components/health.lua#L155-L179) [表盘换算](../../../raw/current/scripts/widgets/wandaagebadge.lua#L182-L191) [逐年结算](../../../raw/current/scripts/components/oldager.lua#L72-L90)

`master_postinit` 挂载 `oldager`，将其接到 `health.redirect`，登记 `pocketwatch_heal` 与 `debug_key` 两个可接收的治疗原因，并将 `health.canheal` 设为 false、禁用生命惩罚。对到达重定向的 `DoDelta`，`oldager:OnTakeDamage` 把负生命量或获准的治疗量按 `60/150` 转为待结算年数。反向输入会先清掉未结算的相反项。普通治疗原因进入重定向但不会排入回春。直接 `SetPercent` 则先走 `SetVal` 写入寿命，适合检查哪些调用会绕开时间结算。[宿主装配](../../../raw/current/scripts/prefabs/wanda.lua#L396-L415) [转发](../../../raw/current/scripts/prefabs/wanda.lua#L265-L267) [生命重定向](../../../raw/current/scripts/components/health.lua#L614-L629) [老化换算](../../../raw/current/scripts/components/oldager.lua#L29-L53) [直接设值](../../../raw/current/scripts/components/health.lua#L551-L554)

组件的默认自然速率是每 40 秒 1 年。它在 `health:IsDead()` 为假且待结算量非负时累加自然项，并独立结算已排队的年数。跨整数年时调用 `health:DoDelta(-years_delta, …, "oldager_component")`，用防重入标志越过旺达的重定向。只改 `oldager.rate` 会改变自然项的速度，`StopDamageOverTime()` 才清除待结算量和其速率。非主模拟表盘还以固定 `1/40` 自然项预测年内指针，调服务器速率时需要同步考虑这一处。组件接口与时间结算细节见[[reference/components/oldager#关键接口|oldager]]。[初始速率](../../../raw/current/scripts/components/oldager.lua#L9-L22) [自然项与累积](../../../raw/current/scripts/components/oldager.lua#L55-L82) [整数年结算](../../../raw/current/scripts/components/oldager.lua#L84-L96) [清理](../../../raw/current/scripts/components/oldager.lua#L115-L122) [客户端预测](../../../raw/current/scripts/widgets/wandaagebadge.lua#L193-L214)

### 年龄档位与实际修正

主模拟用 `onhealthchange` 读取剩余寿命比例。比例 ≥0.75 时为年轻档（显示 ≤35 岁），≤0.25 时为年老档（显示 ≥65 岁），之间为中年档。比例先决定阈值，表盘随后对显示年龄取整。幽灵、`health:IsDead()` 或状态带 `nomorph` 时跳过这次切档，退出 `nomorph` 时重查。已有年轻档或年老档跨过两个阈值时，静默更新可以直接换到对端，非静默的单次更新先进入中年档。[档位阈值](../../../raw/current/scripts/tuning.lua#L5019-L5023) [切档分支](../../../raw/current/scripts/prefabs/wanda.lua#L166-L199) [状态重查](../../../raw/current/scripts/prefabs/wanda.lua#L217-L224) [表盘取整](../../../raw/current/scripts/widgets/wandaagebadge.lua#L182-L191)

| 作用 | 年轻／中年／年老 | 实际读取点 |
|---|---|---|
| 普通攻击伤害倍率 | 1／1／0.5 | `CustomCombatDamage` 在 `mount == nil` 时按武器标签选普通或暗影倍率。坐骑出现在该参数时回调返回 1。该回调乘常规伤害项，位面伤害走单独的 `customspdamagemultfn`。[角色回调](../../../raw/current/scripts/prefabs/wanda.lua#L271-L285) [坐骑来源](../../../raw/current/scripts/components/combat.lua#L882-L908) [伤害结算](../../../raw/current/scripts/components/combat.lua#L938-L963) |
| 带 `shadow_item` 的武器伤害倍率 | 1／1.2／1.75 | 警钟燃料清空时，物品撤掉 `shadow_item` 并切换基础伤害，后续攻击按普通倍率。命中特效由旺达另挂 `onhitotherfn` 处理，检查武器、目标与有效性，中年和年老各选怀表或其他暗影武器的特效。[燃料变动](../../../raw/current/scripts/prefabs/pocketwatch_weapon.lua#L82-L96) [命中特效](../../../raw/current/scripts/prefabs/wanda.lua#L287-L302) [回调装配](../../../raw/current/scripts/prefabs/wanda.lua#L427-L434) [战斗调用](../../../raw/current/scripts/components/combat.lua#L722-L726) |
| 装备的负理智光环倍率 | 1／0.33／0 | `sanity:Recalc` 调用旺达的装备回调。只有装备带 `shadow_item` 且其 `GetDapperness` 为负才缩放。[角色修正](../../../raw/current/scripts/prefabs/wanda.lua#L201-L213) [理智计算](../../../raw/current/scripts/components/sanity.lua#L510-L524) |
| 走 `staffsanity` 的施法理智倍率 | 1／0.5／0.25 | 切档时 `SetMultiplier`，法杖实际调用 `DoCastingDelta` 时乘到理智变化，例见传送法杖的施法分支。[组件结算](../../../raw/current/scripts/components/staffsanity.lua#L5-L13) [法杖调用](../../../raw/current/scripts/prefabs/staff_common.lua#L410-L415) |
| 倒走表回退距离 | 8／4／2 个历史点 | 切档时 `positionalwarp:SetWarpBackDist`，查询遇到历史队尾会提前停下。[常量](../../../raw/current/scripts/tuning.lua#L5054-L5056) [取历史点](../../../raw/current/scripts/components/positionalwarp.lua#L125-L144) |

档位值集中在 [tuning.lua 的旺达常量](../../../raw/current/scripts/tuning.lua#L5035-L5056)。进入年老档时加 `slowbuilder`（建造状态走 `dolongestaction` 分支）、置 `inventory.noheavylifting`（重物装备入口拒绝）并挂 0.75 锤击倍率。中年和年轻档都会撤销这三项，刷新法杖理智倍率与倒走距离。外观用同一批切档回调更新，静默时跳过语音和过渡特效，非静默时可能延后换皮。[年老](../../../raw/current/scripts/prefabs/wanda.lua#L69-L96) [中年清理](../../../raw/current/scripts/prefabs/wanda.lua#L123-L133) [年轻清理](../../../raw/current/scripts/prefabs/wanda.lua#L135-L163) [建造动作](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1182-L1190) [装备门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1274) [锤击倍率消费](../../../raw/current/scripts/actions.lua#L1704-L1725) [外观任务](../../../raw/current/scripts/prefabs/wanda.lua#L42-L67)

### 怀表的操作者资格、施法与清理

旺达共同回调添加 `pocketwatchcaster` 与 `clockmaker`。前者供点目标／物品栏动作过滤、`CAST_POCKETWATCH.fn` 和警钟装备限制读取。动作候选还看怀表的充能、目标或 `pocketwatch_castfrominventory`，以及骑乘时的物品标签。后者供配方 `builder_tag` 和拆表门禁读取。拆表的 `ONCOOLDOWN` 分支只拦带 `rechargeable` 且尚未充满的目标。警钟装配的是 `fueled`，燃料耗尽仍可通过这条冷却检查，拆解还需通过操作者资格和动作执行。角色标签只解决对应入口的资格。实际施法经过怀表组件的 `inactive` 判断，再交给每只表的 `DoCastSpell`；共享工厂在放电和充满时切换此字段。[角色标签](../../../raw/current/scripts/prefabs/wanda.lua#L371-L378) [点目标候选](../../../raw/current/scripts/componentactions.lua#L1569-L1581) [物品栏候选](../../../raw/current/scripts/componentactions.lua#L2857-L2863) [执行入口](../../../raw/current/scripts/actions.lua#L3147-L3152) [警钟限制](../../../raw/current/scripts/prefabs/pocketwatch_weapon.lua#L159-L168) [装备检查](../../../raw/current/scripts/components/equippable.lua#L153-L162) [配方](../../../raw/current/scripts/recipes.lua#L362-L369) [制造检查](../../../raw/current/scripts/components/builder.lua#L869-L880) [警钟燃料](../../../raw/current/scripts/prefabs/pocketwatch_weapon.lua#L153-L184) [拆解执行](../../../raw/current/scripts/actions.lua#L5695-L5702) [拆解检查](../../../raw/current/scripts/components/pocketwatch_dismantler.lua#L5-L14) [施法组件](../../../raw/current/scripts/components/pocketwatch.lua#L21-L32) [充能回调](../../../raw/current/scripts/prefabs/pocketwatch_common.lua#L12-L24)

| 怀表 | 旺达本体如何接入，效果在哪里发生 |
|---|---|
| 不老表 `pocketwatch_heal` | 施法者有 `health` 且未死亡时，先调其 `oldager:StopDamageOverTime()` 清待结算项，再用表名作为原因送入 +20 生命量，排入 8 年回春，最后生成特效并开始冷却。回春结算受剩余寿命上限约束。施法函数直接解引用 `oldager`，模组若只给普通角色加施法标签，仍须为该表提供对应组件和寿命接线，或改写此结算。[不老表实结算](../../../raw/current/scripts/prefabs/pocketwatch.lua#L29-L41) [治疗量](../../../raw/current/scripts/tuning.lua#L5028-L5029) [宿主原因](../../../raw/current/scripts/prefabs/wanda.lua#L396-L398) [时间换算](../../../raw/current/scripts/components/oldager.lua#L37-L49) [满寿命清理](../../../raw/current/scripts/components/oldager.lua#L84-L96) [简中](../../../raw/current/scripts/languages/chinese_s.po#L349840-L349842) |
| 倒走表 `pocketwatch_warp` | 读施法者的 `positionalwarp:GetHistoryPosition(false)`，有位置才放电并把坐标写入状态内存。缺位置返回禁传送区或无历史点的失败原因。成功分支由状态图进入落地态执行 `Physics:Teleport`，再发 `onwarpback`，旺达收到后才回退历史指针。这个施法实现也直接解引用角色组件。[取点与失败](../../../raw/current/scripts/prefabs/pocketwatch.lua#L368-L382) [动作到状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20659-L20672) [落点执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20771-L20794) [宿主回退](../../../raw/current/scripts/prefabs/wanda.lua#L339-L348) [简中](../../../raw/current/scripts/languages/chinese_s.po#L349880-L349882) |
| 溯源表 `pocketwatch_recall` | 首次施法按当前坐标写表的标记。表已有标记且分片可用时才放电并写入 `reset_warp = true` 的目的地数据。同分片落地后，旺达收到 `onwarpback` 就重置历史；跨分片由状态图另行处理迁移。裂缝出口也会在到达回调中重置抵达者已有的 `positionalwarp`。[标记与目的地](../../../raw/current/scripts/prefabs/pocketwatch.lua#L226-L247) [落地与迁移分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20736-L20750) [历史重置](../../../raw/current/scripts/prefabs/wanda.lua#L339-L348) [裂缝出口](../../../raw/current/scripts/prefabs/pocketwatch_portal.lua#L393-L403) [简中](../../../raw/current/scripts/languages/chinese_s.po#L349865-L349867) |
| 第二次机会表 `pocketwatch_revive` | 目标须是未处于 `reviving` 的幽灵玩家。成功派发 `respawnfromghost`，由目标玩家流程按死亡位置回魂或尝试迁移。旺达的幽灵可以作祟自用，成功会销毁原表。怀表进入旺达的持有事件时，唯独此表的 `keepondeath` 为假，供其在普通死亡掉落路径后作祟。[目标与作祟](../../../raw/current/scripts/prefabs/pocketwatch.lua#L113-L144) [复活转交](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L569-L605) [死亡位置与分片例外](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L540-L566) [持有标记](../../../raw/current/scripts/prefabs/wanda.lua#L305-L312) [简中](../../../raw/current/scripts/languages/chinese_s.po#L349870-L349872) |

主模拟的 `itemget`／`equip` 回调还给收到的怀表设置 `keepondrown` 和 `nosteal`。死亡掉落读取 `keepondeath`，落水处理读取 `keepondrown`，偷窃过滤读取 `nosteal`。离手触发 `itemlose`／`unequip` 时，回调对仍有效且带 `pocketwatch` 标签的物品清掉三个标记。各表自身组件、配方和物品清理详见[[reference/prefabs/pocketwatch|旺达怀表族]]。[监听装配](../../../raw/current/scripts/prefabs/wanda.lua#L417-L425) [标记与清理](../../../raw/current/scripts/prefabs/wanda.lua#L305-L322) [死亡掉落](../../../raw/current/scripts/components/inventory.lua#L1873-L1893) [落水处理](../../../raw/current/scripts/components/drownable.lua#L275-L289) [偷窃过滤](../../../raw/current/scripts/components/thief.lua#L11-L13)

### 幽灵、复活与读档

常规出生及读档会装配生死监听。变为幽灵时，旺达清掉切档监听和声音覆盖、记为 `old` 并隐藏倒走标记。回到活人时清除旧的 `age_state`，按当前寿命静默尝试重建档位并重新监听，按物品栏是否有倒走表启用落点标记。角色把 `skeleton_prefab` 置空，活人初始化另设 `sg.mem.nocorpse`。第二次机会表只在复活目标附近寻找同 `userid` 的旧骨架并移除，能否找到骨架取决于该目标的实际死亡路径。[角色出生与读档](../../../raw/current/scripts/prefabs/wanda.lua#L352-L367) [活人恢复与幽灵清理](../../../raw/current/scripts/prefabs/wanda.lua#L226-L261) [骨架与回调设置](../../../raw/current/scripts/prefabs/wanda.lua#L431-L442) [表的骨架回调](../../../raw/current/scripts/prefabs/pocketwatch.lua#L58-L76)

倒走历史属于角色的 `positionalwarp`。组件每 0.1 秒尝试采样一次，实际写入还需离上一点的距离严格大于 2、传送许可通过，角色也不能处于 `jumping` 状态。组件收到存档数据且 `inst.migration == nil` 时恢复历史和索引，取消尚未执行的初始化 `Reset()`。迁移分支跳过恢复，保留初始化重置任务。[采样调度与初始化](../../../raw/current/scripts/components/positionalwarp.lua#L12-L23) [采样条件](../../../raw/current/scripts/components/positionalwarp.lua#L99-L123) [组件存读档与重置](../../../raw/current/scripts/components/positionalwarp.lua#L146-L187)

角色 `onload` 在组件读档之后运行。非幽灵、非尸体分支传入 `isloading = true`，建立活人状态时保留组件已恢复的历史。幽灵或尸体走 `onbecameghost`，移除切档监听并隐藏标记，隐藏操作只改显示。实际从幽灵复活时，`ms_respawnedfromghost` 触发非读档分支，显式调用 `Reset()`。持有倒走表的事件仍负责控制存活时的落点标记。改存读档逻辑可从[[reference/components/positionalwarp#生命周期|positionalwarp 生命周期]]定位。[先恢复组件](../../../raw/current/scripts/entityscript.lua#L2013-L2021) [角色后读档](../../../raw/current/scripts/prefabs/player_common.lua#L1319-L1325) [角色调用分支](../../../raw/current/scripts/prefabs/wanda.lua#L226-L261) [读档传参](../../../raw/current/scripts/prefabs/wanda.lua#L352-L362) [复活事件](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L425-L431) [倒走表标记事件](../../../raw/current/scripts/prefabs/pocketwatch.lua#L386-L416)

### 角色基础皮肤

下表各项的 `CreatePrefabSkin` 均声明 `base_prefab = "wanda"`、`type = "base"`，也都列在 `PREFAB_SKINS.wanda`。工厂把 `skins` 表保存在皮肤注册上，供角色的 `skinner` 按皮肤键读取。[工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4091) [旺达宿主表](../../../raw/current/scripts/prefabskins.lua#L2244-L2265) [读取注册](../../../raw/current/scripts/components/skinner.lua#L577-L592)

生者 build 按 `young_skin`／`normal_skin`／`old_skin` 排列。

| 主体皮肤键 | 简中名 | 生者 build | 注册 |
|---|---|---|---|
| `wanda_bishop` | [发条主教服装](../../../raw/current/scripts/languages/chinese_s.po#L412180-L412182) | `wanda_bishop_young`/`wanda_bishop`/`wanda_bishop_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14856-L14866) |
| `wanda_bishop_d` | [旺达主教灯泡](../../../raw/current/scripts/languages/chinese_s.po#L412185-L412187) | `wanda_bishop_d_young`/`wanda_bishop_d`/`wanda_bishop_d_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14868-L14881) |
| `wanda_bishop_p` | [旺达主教灯泡](../../../raw/current/scripts/languages/chinese_s.po#L412190-L412192) | `wanda_bishop_d_young`/`wanda_bishop_d`/`wanda_bishop_d_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14883-L14897) |
| `wanda_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L412195-L412197) | `wanda_formal_young`/`wanda_formal`/`wanda_formal_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14899-L14912) |
| `wanda_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L412200-L412202) | `wanda_hazard_young`/`wanda_hazard`/`wanda_hazard_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14914-L14925) |
| `wanda_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L412205-L412207) | `wanda_ice_young`/`wanda_ice`/`wanda_ice_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14927-L14940) |
| `wanda_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L412210-L412212) | `wanda_lunar_young`/`wanda_lunar`/`wanda_lunar_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14942-L14955) |
| `wanda_masquerade` | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L412215-L412217) | `wanda_masquerade_young`/`wanda_masquerade`/`wanda_masquerade_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14957-L14970) |
| `wanda_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L412220-L412222) | `wanda_nature_young`/`wanda_nature`/`wanda_nature_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14972-L14985) |
| `wanda_none` | [基础旺达](../../../raw/current/scripts/languages/chinese_s.po#L412225-L412227) | `wanda_young`/`wanda`/`wanda_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14987-L15003) |
| `wanda_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L412230-L412232) | `wanda_pirate_young`/`wanda_pirate`/`wanda_pirate_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15005-L15018) |
| `wanda_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L412235-L412237) | `wanda_rose_young`/`wanda_rose`/`wanda_rose_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15020-L15033) |
| `wanda_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L412240-L412242) | `wanda_shadow_young`/`wanda_shadow`/`wanda_shadow_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15035-L15048) |
| `wanda_steampunk` | [修补匠](../../../raw/current/scripts/languages/chinese_s.po#L412245-L412247) | `wanda_steampunk_young`/`wanda_steampunk`/`wanda_steampunk_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15050-L15063) |
| `wanda_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L412250-L412252) | `wanda_survivor_young`/`wanda_survivor`/`wanda_survivor_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15065-L15078) |
| `wanda_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L412255-L412257) | `wanda_victorian_young`/`wanda_victorian`/`wanda_victorian_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15080-L15093) |
| `wanda_western` | [狂奔者](../../../raw/current/scripts/languages/chinese_s.po#L412260-L412262) | `wanda_western_young`/`wanda_western`/`wanda_western_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15095-L15108) |
| `wanda_whiterabbit` | [白兔](../../../raw/current/scripts/languages/chinese_s.po#L412265-L412267) | `wanda_whiterabbit_young`/`wanda_whiterabbit`/`wanda_whiterabbit_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15110-L15123) |
| `wanda_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L412270-L412272) | `wanda_yule_young`/`wanda_yule`/`wanda_yule_old` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15125-L15138) |

**默认与应用。** 有效的原版角色生成请求可直接选 `<角色>_none`，其他基础皮肤须由该客户端拥有且属于该角色。新玩家生成回调把皮肤键交给 `skinner:SetSkinName`，先应用 `normal_skin`，再执行新生回调。传入空字符串时，`SetSkinName` 改用 `<角色>_none`；旧角色缺 `skin_data` 时，`SetSkinMode` 也会加载这项默认注册。`wanda_none` 的年轻／中年／年老 build 分别是 `wanda_young`、`wanda`、`wanda_old`。[生成请求校验](../../../raw/current/scripts/networking.lua#L207-L223) [生成应用](../../../raw/current/scripts/networking.lua#L249-L264) [空键处理](../../../raw/current/scripts/components/skinner.lua#L577-L592) [旧档兜底](../../../raw/current/scripts/components/skinner.lua#L459-L474) [默认注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14987-L15003)

**活人年龄外观。** 各注册按 `young_skin`／`normal_skin`／`old_skin` 提供三个 build。`wanda_bishop_d` 和 `wanda_bishop_p` 是两个键，三个年龄 build 均取 `wanda_bishop_d` 系列。`wanda_hazard` 的肖像配置复用 `wilson_hazard`，三个年龄 build 则对应 `wanda_hazard` 系列。旺达按剩余寿命切档，档位回调设置 `age_state`、玩法修正和显示模式 `overrideskinmode`。`skinner` 按显示模式从当前皮肤表选取 build，交给 `AnimState:SetSkin`。档位回调在没有 `ghostbuild` 标签时才调用 `UpdateSkinMode`。静默切档取消待执行任务并立即应用目标模式。非静默切档把目标模式排到 15 帧后。若已有待执行任务，先取消旧任务并立即应用前次排队的 `queued_skinmode`，再排新任务。延时回调直接应用排定的模式，`ghostbuild` 检查只发生在档位回调派发时。[灯泡注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14868-L14897) [防化兵注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14914-L14925) [按寿命切档](../../../raw/current/scripts/prefabs/wanda.lua#L166-L199) [年龄模式](../../../raw/current/scripts/prefabs/wanda.lua#L69-L105) [年轻档模式](../../../raw/current/scripts/prefabs/wanda.lua#L135-L143) [换皮调度](../../../raw/current/scripts/prefabs/wanda.lua#L51-L67) [按模式取 build](../../../raw/current/scripts/components/skinner.lua#L459-L477) [动画应用](../../../raw/current/scripts/components/skinner.lua#L43-L45)

**幽灵与回魂。** 表中各项的 `ghost_skin` 都指向 `ghost_wanda_build`。公共死亡流程变为幽灵时选此模式。回魂时旺达按当前寿命静默重建档位。若回魂状态仍带 `ghostbuild`，档位回调先写 `overrideskinmode`。例如 `reviver_rebirth` 状态会在切回活人外观时通过 `ApplySkinOverrides` 读取该值。[幽灵切换](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) [回魂事件](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L425-L431) [重建年龄档](../../../raw/current/scripts/prefabs/wanda.lua#L226-L232) [回魂状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15437-L15439) [状态内切换](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15454-L15478) [应用当前档位](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1831)

**怀表外观。** 可施法的怀表物品由共享工厂按自己的 bank 和 build 初始化。警钟 `pocketwatch_weapon` 单独设置物品 build，装备时也用固定的 `pocketwatch_weapon` build 覆盖持有者的 `swap_object`。燃料未耗尽时，警钟的跟随特效挂在该符号上，卸下时清理。物品机制见[[reference/prefabs/pocketwatch|旺达怀表族]]。[共享工厂](../../../raw/current/scripts/prefabs/pocketwatch_common.lua#L31-L43) [警钟物品](../../../raw/current/scripts/prefabs/pocketwatch_weapon.lua#L121-L135) [持握与跟随](../../../raw/current/scripts/prefabs/pocketwatch_weapon.lua#L12-L57)

## 技能树

Steam build `26797476` 的原版旺达无注册技能树。`SKILLTREE_DEFS` 从空表开始，`BuildAllData()` 逐项载入启用角色的 `prefabs/skilltree_<角色>` 再登记，`SKILLTREE_CHARACTERS` 中的 `wanda` 行被注释。玩家工厂仍给角色挂通用 `skilltreeupdater`，角色资料弹窗则按该角色是否有 `SKILLTREE_DEFS` 条目决定是否创建技能树。年龄档位和怀表权限均走前述角色回调。[初始表](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L1-L3) [登记写入](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L93-L99) [原版加载名单](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L315) [通用 updater](../../../raw/current/scripts/prefabs/player_common.lua#L2519) [资料弹窗](../../../raw/current/scripts/screens/playerinfopopupscreen.lua#L41-L50)

## 验证记录

按 Steam build `26797476` 核对注册与简中名称、出生三维、寿命转换、年龄档位及工作／战斗消费者、怀表施法／冷却／复活和历史的宿主接线、原版技能树名单，以及基础皮肤的宿主、默认处理与活人／幽灵应用。
未展开活动模式、服装搭配、皮肤实物资源、特效实体销毁和跨分片运行时细节。上述数值与分支均为静态源码核验，未运行游戏；27519578 引用迁移沿用。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
