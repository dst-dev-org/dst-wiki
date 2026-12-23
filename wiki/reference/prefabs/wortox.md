---
title: "沃拓克斯（wortox）"
created: "2026-12-01"
updated: "2026-12-20"
type: prefab
summary: "沃拓克斯的三维、食物与负理智光环倍率、收魂与食魂、灵魂跳和过载、诱饵及排箫增益，另收录 20 个主体皮肤的简中名、生者与鬼魂 build 及外观传递边界。"
aliases: [wortox, 沃拓克斯, 沃拓克斯基础属性, 沃拓克斯食魂, 灵魂跳结算, 沃拓克斯灵魂过载, wortox_decoy, wortox_forget_debuff, wortox_panflute_buff, wortox_soulecho_buff, 沃拓克斯皮肤, 沃拓克斯角色外观, 基础沃拓克斯, 无眼鹿服装, 无眼鹿拓克斯之角, 沃拓克斯牛头人, wortox_ancient, wortox_dragon, wortox_formal, wortox_hazard, wortox_ice, wortox_lunar, wortox_masquerade, wortox_minotaur, wortox_nature, wortox_noeyeddeer, wortox_noeyeddeer_d, wortox_noeyeddeer_p, wortox_none, wortox_original, wortox_pirate, wortox_rose, wortox_shadow, wortox_survivor, wortox_victorian, wortox_yule]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wortox.lua, prefabs/player_common.lua, prefablist.lua, languages/chinese_s.po, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/eater.lua, components/edible.lua, components/inventory.lua, components/souleater.lua, components/debuffable.lua, components/timer.lua, entityscript.lua, components/combat.lua, actions.lua, stategraphs/SGwilson.lua, stategraphs/SGwortox_decoy.lua, prefabs/wortox_soul.lua, prefabs/wortox_soul_common.lua, prefabs/wortox_souljar.lua, prefabs/panflute.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_wortox.lua, prefabs/player_classified.lua, widgets/itemtile.lua, prefabskins.lua, prefabs/skinprefabs.lua, prefabskin.lua, skinsutils.lua, networking.lua, components/skinner.lua, prefabs/player_common_extensions.lua, constants.lua, clothing.lua, prefabs/deer.lua, prefabs/minotaur.lua, prefabs/wortox_soul_spawn.lua, prefabs/wortox_nabbag.lua, components/equippable.lua, fx.lua, components/instrument.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃拓克斯（wortox）

## 基础属性与固有能力

原版加载表列出 `wortox`，角色文件以 `MakePlayerCharacter("wortox", …)` 调用公共工厂，返回同名 Prefab。简中 `STRINGS.NAMES.WORTOX` 为「沃拓克斯」。共同回调装 `monster`、`playermonster`、`soulstealer`、`souleater` 标签与灵魂跳选点，主模拟回调装事件与结算。默认常规生存出生物品为 6 枚灵魂，各服务器模式可另选起始表，再由公共新生入口发放。[角色注册](../../../raw/current/scripts/prefabs/wortox.lua#L1600) · [公共工厂返回](../../../raw/current/scripts/prefabs/player_common.lua#L2972) · [加载表](../../../raw/current/scripts/prefablist.lua#L1507) · [简中](../../../raw/current/scripts/languages/chinese_s.po#L355324-L355327) · [共同回调](../../../raw/current/scripts/prefabs/wortox.lua#L689-L721) · [模式表构造](../../../raw/current/scripts/prefabs/wortox.lua#L33-L38) · [默认表](../../../raw/current/scripts/tuning.lua#L3458-L3476) · [新生发放](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1483)

| 属性 | 无技能新角色的基础上限 | 设置与实际写入 |
|---|---:|---|
| 生命 | 200 点 | 公共工厂的生命值已设置后，角色回调用 `WORTOX_HEALTH` 覆盖。`health:SetMaxHealth` 同时写入上限和当前值，并刷新生命惩罚。[组件](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 175 点 | `WORTOX_HUNGER` 经 `hunger:SetMax` 同时写入上限和当前值。基础消耗沿用工厂的 `WILSON_HUNGER_RATE`，默认每游戏日 75 点。[组件](../../../raw/current/scripts/components/hunger.lua#L48-L55) · [速率](../../../raw/current/scripts/tuning.lua#L41) · [调参](../../../raw/current/scripts/tuning.lua#L118-L122) |
| 理智 | 150 点 | `WORTOX_SANITY` 经 `sanity:SetMax` 同时写入上限和当前值，再调用 `DoDelta(0)` 刷新。[组件](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

新建时这三项组件的当前值按角色设定初始化，之后可被存档或游戏流程更新。[工厂设置](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) · [调用角色回调](../../../raw/current/scripts/prefabs/player_common.lua#L2919-L2927) · [角色设置](../../../raw/current/scripts/prefabs/wortox.lua#L761-L778) · [三维与倍率](../../../raw/current/scripts/tuning.lua#L4551-L4560)

### 普通食物、负理智光环与食魂

- 普通食物走 `eater`，生命、饥饿与理智变化分别乘 0.5 的吸收倍率。还有石榴和烤石榴的饥饿亲和，`edible:GetHunger` 先应用亲和倍率，`eater` 再对结果应用吸收倍率。负理智光环以 0.5 参与 `sanity:GetAuraMultipliers`，光环结算只在对应光环值为负时取该乘数。[装配](../../../raw/current/scripts/prefabs/wortox.lua#L765-L778) · [吸收](../../../raw/current/scripts/components/eater.lua#L211-L242) · [亲和](../../../raw/current/scripts/components/edible.lua#L96-L118) · [光环乘数](../../../raw/current/scripts/components/sanity.lua#L484-L486) · [光环结算](../../../raw/current/scripts/components/sanity.lua#L567-L584)
- `EAT` 对有 `soul` 组件的灵魂进入 `souleater:EatSoul`，从堆中取一枚，发 `oneatsoul`、调用角色注册的 `OnEatSoul`，最后移除仍有效的灵魂。该回调直接补 25 饥饿，未点技能的中立沃拓克斯同时扣 5 理智。好孩子扣 10，淘气包免扣。这里直接修改角色组件数值，食物吸收倍率留在 `eater` 分支。[动作分流](../../../raw/current/scripts/actions.lua#L796-L807) · [食魂组件](../../../raw/current/scripts/components/souleater.lua#L14-L29) · [食魂回调](../../../raw/current/scripts/prefabs/wortox.lua#L545-L558) · [数值](../../../raw/current/scripts/tuning.lua#L2039-L2046) · [饥饿参数](../../../raw/current/scripts/tuning.lua#L2065-L2074)

### 收魂与过载检查

- 活着进入世界或从幽灵复活时，角色向世界注册掉落、死亡、陷阱放魂监听，成为幽灵时撤销。同一个来源的死亡或陷阱路径设 5 秒 `nosoultask` 去重，附近的抽取半径基值为 20。物品栏谋杀与有操作者的陷阱收取另走角色事件。具体投放、索敌和入包见 [[reference/prefabs/runtime-wortox-soul-spawn#生成入口|灵魂投射物生成]] 与 [[reference/prefabs/wortox-soul|灵魂物品]]。[死亡与陷阱](../../../raw/current/scripts/prefabs/wortox.lua#L50-L108) · [角色侧事件](../../../raw/current/scripts/prefabs/wortox.lua#L111-L132) · [监听启停](../../../raw/current/scripts/prefabs/wortox.lua#L134-L167) · [事件装配](../../../raw/current/scripts/prefabs/wortox.lua#L783-L800) · [抽取半径](../../../raw/current/scripts/tuning.lua#L4558-L4563)
- `GetSouls` 按当前库存遍历命中的原版 `wortox_soul` 堆叠枚数计数，遍历包括主栏、装备、鼠标手持和背包溢出栏。普通物品内的容器不在递归范围内。得到灵魂或灵魂罐、灵魂堆叠变大都会发起检查，初始技能加载完才继续。普通阈值为 20，超过才触发。实际过载时零散魂降到阈值的一半附近，角色扣理智并发出 `souloverload`，掉出的灵魂按物品自己的 `DoHeal` 链结算。技能抬高阈值、淘气包预警及罐内计数的区别见 [[reference/mechanisms/wortox-skilltree#倾向与过载|倾向与过载]]。[原版灵魂筛选](../../../raw/current/scripts/prefabs/wortox.lua#L170-L172) · [逐叠计数](../../../raw/current/scripts/prefabs/wortox.lua#L205-L244) · [库存查找](../../../raw/current/scripts/components/inventory.lua#L638-L665) · [过载](../../../raw/current/scripts/prefabs/wortox.lua#L313-L368) · [延后检查](../../../raw/current/scripts/prefabs/wortox.lua#L377-L393) · [物品触发](../../../raw/current/scripts/prefabs/wortox.lua#L442-L473) · [落地治疗](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L3-L24) · [基数](../../../raw/current/scripts/tuning.lua#L4551-L4561)

### 灵魂跳的动作入口与扣魂时机

| 阶段 | 条件、消费与结果 |
|---|---|
| 提供动作 | `setowner` 安装选点回调。未指定使用物品的右键在普通场景要通过地图可通行、落点阻挡与传送允许检查，`CanSoulhop` 查相应灵魂余量并排除骑乘，即可提供 `BLINK`。世界地图的远跳另经动作重映射提供 `BLINK_MAP`。[角色选点](../../../raw/current/scripts/prefabs/wortox.lua#L495-L541) · [地图重映射](../../../raw/current/scripts/actions.lua#L3661-L3686) |
| 主模拟结算 | 未指定使用物品的动作进入 `portal_jumpin_pre` 后执行 buffered action。动作要求这个前置状态与有效动作点，再调用 `TryToPortalHop` 复查零散魂。成功后交给 `portal_jumpin`，最后在 `portal_jumpout` 的入口移位并发 `soulhop`。[状态入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1351-L1358) · [前置动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21027-L21047) · [动作](../../../raw/current/scripts/actions.lua#L3562-L3621) · [移位与事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21121-L21177) |
| 延迟或立即扣魂 | 基础本地跳未扛重物时，一枚覆盖 5 秒窗口内的两次跳跃。第一跳开窗口，下一跳达到两跳阈值便立即结算。只跳一次也在到期时尝试扣一枚。地图和扛重物的本地跳走立即结算。窗口内给可遍历灵魂施加冷却，进入冷却的灵魂带 `nosouljar` 标签。最终 `FinishPortalHop` 用 `ConsumeByName` 按累计费用向上取整且至少请求 1 枚，然后清计数和回响增益。[窗口与扣魂](../../../raw/current/scripts/prefabs/wortox.lua#L580-L651) · [库存扣料遍历](../../../raw/current/scripts/components/inventory.lua#L1772-L1799) · [冷却标签](../../../raw/current/scripts/prefabs/wortox_soul.lua#L91-L97) · [基础配置](../../../raw/current/scripts/tuning.lua#L4568-L4571) |

只带罐中灵魂时，必须先取到可消费的库存位置。带未结算计时开罐时，罐的 `OnOpen` 调 `TryToPortalHop(1, true)`。若原版零散魂少于 1，调用返回 `false`，开罐回调继续，先前窗口没有被这次调用结清。罐门禁与放入预结算见 [[reference/prefabs/wortox-souljar#开合与灵魂跳结算|灵魂罐开合]]。角色存档保存计数与累计费用，读档恢复这两项并调度净变量刷新。此回调未重建窗口任务。[罐回调](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L103-L115) · [余量复查](../../../raw/current/scripts/prefabs/wortox.lua#L614-L627) · [角色存读档](../../../raw/current/scripts/prefabs/wortox.lua#L723-L736)

### 主体皮肤与角色外观

下表 20 个键均在 `PREFAB_SKINS.wortox` 中。各项由 `CreatePrefabSkin` 登记为 `base_prefab = "wortox"`、`type = "base"`，是实体构造函数为 `nil` 的皮肤记录。表中名称取各键的 `STRINGS.SKIN_NAMES`，生者与鬼魂两列分别取登记的 `normal_skin` 与 `ghost_skin`。[宿主清单](../../../raw/current/scripts/prefabskins.lua#L2881-L2903) · [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4098) · [名称入口](../../../raw/current/scripts/skinsutils.lua#L968-L974) · [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L414610-L414707) · [注册一](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20498-L20628) · [注册二](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20630-L20704) · [注册三](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20706-L20792)

| 主体皮肤键 | 简中名 | 生者 build | 鬼魂 build |
|---|---|---|---|
| `wortox_ancient` | 古代 | `wortox_ancient` | `ghost_wortox_ancient` |
| `wortox_dragon` | 龙 | `wortox_dragon` | `ghost_wortox_dragon` |
| `wortox_formal` | 贵宾 | `wortox_formal` | `ghost_wortox_formal` |
| `wortox_hazard` | 防化兵 | `wortox_hazard` | `ghost_wortox_build` |
| `wortox_ice` | 下雪 | `wortox_ice` | `ghost_wortox_ice` |
| `wortox_lunar` | 前往月亮 | `wortox_lunar` | `ghost_wortox_lunar` |
| `wortox_masquerade` | 假面舞会 | `wortox_masquerade` | `ghost_wortox_masquerade` |
| `wortox_minotaur` | 牛头人 | `wortox_minotaur` | `ghost_wortox_minotaur` |
| `wortox_nature` | 绿色系 | `wortox_nature` | `ghost_wortox_nature` |
| `wortox_noeyeddeer` | 无眼鹿服装 | `wortox_noeyeddeer` | `ghost_wortox_noeyeddeer` |
| `wortox_noeyeddeer_d` | 无眼鹿拓克斯之角 | `wortox_noeyeddeer_d` | `ghost_wortox_noeyeddeer` |
| `wortox_noeyeddeer_p` | 无眼鹿拓克斯之角 | `wortox_noeyeddeer_d` | `ghost_wortox_noeyeddeer` |
| `wortox_none` | 基础沃拓克斯 | `wortox` | `ghost_wortox_build` |
| `wortox_original` | 无邪 | `wortox_original` | `ghost_wortox_original` |
| `wortox_pirate` | 江洋大盗 | `wortox_pirate` | `ghost_wortox_pirate` |
| `wortox_rose` | 玫瑰 | `wortox_rose` | `ghost_wortox_rose` |
| `wortox_shadow` | 凯旋 | `wortox_shadow` | `ghost_wortox_shadow` |
| `wortox_survivor` | 冒险家 | `wortox_survivor` | `ghost_wortox_survivor` |
| `wortox_victorian` | 维多利亚 | `wortox_victorian` | `ghost_wortox_victorian` |
| `wortox_yule` | 欢乐 | `wortox_yule` | `ghost_wortox_yule` |

- **默认与切换。** 有效原版角色的出生请求直接接受 `wortox_none`。选用其他主体键时，服务端校验玩家归属及宿主清单，`wortox_original` 也走这条校验。`skinner:SetSkinName` 把空串归为 `wortox_none` 并从登记读取模式表。出生设为 `normal_skin`，公共变鬼流程切到 `ghost_skin`，复活流程调用 `ApplySkinOverrides` 恢复生者模式。`SetSkinMode` 把当前模式的 build 交给 `AnimState:SetSkin`。服装符号在允许服装的模式重刷，鬼魂模式跳过服装覆盖。[出生校验与应用](../../../raw/current/scripts/networking.lua#L214-L259) · [载入皮肤表](../../../raw/current/scripts/components/skinner.lua#L577-L592) · [模式选择](../../../raw/current/scripts/components/skinner.lua#L459-L482) · [动画与服装](../../../raw/current/scripts/components/skinner.lua#L43-L57) · [服装模式表](../../../raw/current/scripts/constants.lua#L2767-L2779) · [变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L706) · [复活入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L412) · [告密的心](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15472-L15479) · [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **共享资源与独立槽位。** 无眼鹿三键共用 `ghost_wortox_noeyeddeer` 及 `wortox_noeyeddeer` 大头像，两项同名鹿角还共用 `wortox_noeyeddeer_d` 生者 build。两件「无眼鹿服」`body_wortox_noeyeddeer` 与 `body_wortox_noeyeddeerp` 共用上衣 build，占 `body` 槽并覆盖 `tail` 等符号。角色在好孩子倾向下经 `HasSpinnableTail` 判定能否用 `idle_nice`，该检查对 `wortox_noeyeddeer` 主体键及覆盖尾巴的服装另有分支。防化兵 `wortox_hazard` 的大头像复用 `wilson_hazard`，生者 build 仍为 `wortox_hazard`。[防化兵与头像](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20543-L20553) · [头像读取](../../../raw/current/scripts/skinsutils.lua#L140-L159) · [无眼鹿三键](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20630-L20672) · [上衣](../../../raw/current/scripts/clothing.lua#L5354-L5376) · [上衣译名](../../../raw/current/scripts/languages/chinese_s.po#L397810-L397817) · [尾巴检查](../../../raw/current/scripts/components/skinner.lua#L433-L452) · [待机动画](../../../raw/current/scripts/prefabs/wortox.lua#L738-L747)
- **生物题材。** 牛头人 `wortox_minotaur` 与无眼鹿三键均应用到沃拓克斯。野生[[reference/prefabs/deer|无眼鹿]]由 `deer`、`deer_red`、`deer_blue` 的实体构造使用 `deer_build`，[[reference/prefabs/minotaur|远古守护者]]由 `minotaur` 的实体构造使用 `rook_rhino`。两种生物的属性和行为走各自构造与状态图。[牛头人外观](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20600-L20613) · [无眼鹿构造](../../../raw/current/scripts/prefabs/deer.lua#L443-L454) · [无眼鹿注册](../../../raw/current/scripts/prefabs/deer.lua#L700-L704) · [远古守护者构造](../../../raw/current/scripts/prefabs/minotaur.lua#L507-L519) · [远古守护者注册](../../../raw/current/scripts/prefabs/minotaur.lua#L731-L733)

#### 技能关联实体的外观来源

- **灵魂与灵魂投射物。** `wortox_soul`、`wortox_soul_spawn` 各自加载 `wortox_soul_ball`。常规 `play_flute` 在第 30 帧结算 `PLAY` 时，`Instrument:Play` 在同一次调用内处理听众，再调用排箫的 `OnFinishedPlaying`。吹奏者激活 `wortox_panflute_soulcaller` 时，回调从此延迟 `52 * FRAMES` 启动招魂，再分别调度各枚 `wortox_soul_spawn` 及其 `wortox_soul_spawn_fx`。生成调用传入固定 Prefab 名，给投射物记下吹奏者为 `_soulsource`，生成特效使用自己的 `wortox_teleport_reviver_fx` build。[灵魂](../../../raw/current/scripts/prefabs/wortox_soul.lua#L275-L278) · [投射物](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L348-L355) · [状态与结算帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9301-L9307) · [动作](../../../raw/current/scripts/actions.lua#L2858-L2862) · [回调时机](../../../raw/current/scripts/components/instrument.lua#L34-L50) · [回调接线](../../../raw/current/scripts/prefabs/panflute.lua#L128-L132) · [排箫招魂](../../../raw/current/scripts/prefabs/panflute.lua#L58-L89) · [生成特效](../../../raw/current/scripts/fx.lua#L3224-L3229)
- **排箫。** [[reference/prefabs/panflute#排箫皮肤|排箫]]有自己的 `item` 皮肤，吹奏时用道具的 `GetSkinBuild()` 覆盖演奏者的 `pan_flute01`，道具无皮肤 build 时用基础 `pan_flute`，退出状态清除这个符号覆盖。`PLAY` 走 `instrument` 与 `tool`，不占装备槽。催眠、免耗用、遗忘与招魂由排箫回调中的目标、技能及增益条件结算。[道具皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9286-L9326) · [吹奏与清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9288-L9338) · [符号覆盖](../../../raw/current/scripts/stategraphs/SGwilson.lua#L690-L703) · [动作和组件](../../../raw/current/scripts/prefabs/panflute.lua#L127-L144) · [效果回调](../../../raw/current/scripts/prefabs/panflute.lua#L9-L99)
- **强抢袋。** [[reference/prefabs/wortox-nabbag|强抢袋]] `wortox_nabbag` 是独立的 `HANDS` 槽装备。原版玩家的装备门禁读取 `wortox_nabbag` 节点授予的 `nabbaguser` 标签。持有者物品栏的占用率决定袋体分档，装备回调用固定的 `swap_wortox_nabbag` build，择动作状态覆盖 `swap_object` 并挂接袋体。武器伤害读取物品栏分档，`wortox_souljar_3` 激活时另按灵魂数加成。[技能标签](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L639-L655) · [装备默认槽](../../../raw/current/scripts/components/equippable.lua#L25-L33) · [门禁检查](../../../raw/current/scripts/components/equippable.lua#L147-L161) · [装备入口](../../../raw/current/scripts/components/inventory.lua#L1266-L1274) · [装备装配](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L203-L226) · [分档与伤害](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L22-L49) · [物品栏计数](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L70-L97) · [手持与袋体](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L99-L149)
- **灵魂诱饵。** `wortox_decoy:SetOwner` 的玩家分支调用 `CopySkinsFromPlayer`，生成时复制主体与四个服装槽，按主人当下的模式及猴子诅咒状态应用到诱饵的 `AnimState`。强抢袋等装备的手持符号走各自装备回调。诱饵的时长、荆棘及爆炸仍读取主人技能，实际诱敌与清理见下文。[主人接线](../../../raw/current/scripts/prefabs/wortox.lua#L1348-L1369) · [复制范围](../../../raw/current/scripts/components/skinner.lua#L683-L720)

## 技能树

原版技能定义入口为 `skilltree_wortox.lua`，由公共 `BuildAllData` 注册。[[reference/mechanisms/wortox-skilltree|沃拓克斯技能树]] 汇总门槛与实际消费者，包括 **好孩子**的回生、掉魂治疗与灵魂振奋，**淘气包**的强抢袋、灵魂罐、搜魂与诱饵，**中立**的排箫，以及**亲和**装备与战斗接线。角色同文件提供的玩法实体见下文，表现层入口见 [[reference/prefabs/wortox_soulecho_buff_fx|灵魂回声与过载特效]] 和 [[reference/prefabs/wortox_soul_spawn_fx|灵魂分身表现]]。[公共注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L290-L311) · [技能定义返回](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L860-L868)

### 灵魂回声增益（wortox_soulecho_buff）

学习 `wortox_liftedspirits_1` 后，`TryToPortalHop` 进入未立即消费且计数仍低于阈值的分支时，对沃拓克斯施加这个主模拟增益。附着时启动 `buffover`，为有 `locomotor` 的目标加 1.2 倍外部移速并父挂 `wortox_soulecho_buff_fx`。重复施加可把现有计时器延长到更长的新时长。计时器缺失时，延长回调也会尝试设置时长，但组件不会重建计时器。计时到、宿主死亡或角色调用 `FinishPortalHop` 会解除。解除时移除移速修正、粒子实体及增益本身。[注册](../../../raw/current/scripts/prefabs/wortox.lua#L1601) · [结算与施加](../../../raw/current/scripts/prefabs/wortox.lua#L580-L594) · [免费窗口分支](../../../raw/current/scripts/prefabs/wortox.lua#L626-L647) · [生命周期](../../../raw/current/scripts/prefabs/wortox.lua#L821-L888) · [现有计时器才能更新](../../../raw/current/scripts/components/timer.lua#L95-L114) · [倍率](../../../raw/current/scripts/tuning.lua#L7432-L7437)

### 排箫灵感与遗忘

| 注册 | 宿主及产生条件 | 清理及可见效果 |
|---|---|---|
| `wortox_panflute_buff` | `wortox_panflute_playing` 激活后，角色计时器到点给沃拓克斯加此主模拟增益。排箫的 `OnPlayed` 发现它便移除、加 5 理智，令随后本次 `UseModifier` 返回 0 耗用。 | 宿主死亡或节点撤销也移除。末份移除时清 `player_classified` 的图标布尔量并尝试为仍有节点的角色重开计时，死亡时会暂停。客户端由物品格读取该字段表现排箫音符。[注册](../../../raw/current/scripts/prefabs/wortox.lua#L1605) · [授予](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L31-L49) · [重置](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L165-L193) · [撤销](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L609-L618) · [挂载与清理](../../../raw/current/scripts/prefabs/wortox.lua#L1190-L1252) · [吹奏](../../../raw/current/scripts/prefabs/panflute.lua#L9-L26) · [耗用修正](../../../raw/current/scripts/prefabs/panflute.lua#L92-L99) · [联网字段](../../../raw/current/scripts/prefabs/player_classified.lua#L1430-L1431) · [物品格](../../../raw/current/scripts/widgets/itemtile.lua#L861-L884) |
| `wortox_forget_debuff` | `wortox_panflute_forget` 先在本次排箫吹奏标记。听众进入 `sleeper` 分支，加困倦后已睡着且有 `combat` 才尝试附着。目标还须存活、未成幽灵且启用增益。附着时立即为这位吹奏者登记仇恨过滤，`combat:ShouldAggro` 会读取该记录。 | 听众醒来才开始 5 秒倒计时。带有效过滤的目标死亡也结束。解除时撤掉该吹奏者的过滤并移除实体。目标已有同名增益时，会调用原实体的延长回调。已有倒计时的情况下重置计时，延长前记录的吹奏者保持不变。[注册](../../../raw/current/scripts/prefabs/wortox.lua#L1604) · [排箫标记](../../../raw/current/scripts/prefabs/panflute.lua#L21-L26) · [听众分支](../../../raw/current/scripts/prefabs/panflute.lua#L29-L54) · [生命周期](../../../raw/current/scripts/prefabs/wortox.lua#L1122-L1183) · [通用增益门槛](../../../raw/current/scripts/entityscript.lua#L2148-L2162) · [同名增益处理](../../../raw/current/scripts/components/debuffable.lua#L95-L107) · [仇恨过滤消费者](../../../raw/current/scripts/components/combat.lua#L404-L428) · [时长](../../../raw/current/scripts/tuning.lua#L7426-L7433) |

### 灵魂诱饵（wortox_decoy）

- 学 `wortox_souldecoy_1` 后，主模拟 `portal_jumpin` 第 4 帧再读 `_freesoulhop_counter == 1`，满足时在起跳点生成诱饵并调用 `SetOwner`。立即结算或达到连跳阈值会在进入状态前清零，这些跳不会生成。诱饵是具备 1 点生命、`follower` 与 `combat` 的临时联网实体，显示名由主人名格式化为「{name}？」。漏调用 `SetOwner` 会触发零延迟自删。[状态生成](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21106-L21118) · [计数与结算](../../../raw/current/scripts/prefabs/wortox.lua#L574-L594) · [构造与兜底](../../../raw/current/scripts/prefabs/wortox.lua#L1507-L1596) · [注册](../../../raw/current/scripts/prefabs/wortox.lua#L1606) · [简中格式](../../../raw/current/scripts/languages/chinese_s.po#L355334-L355337)
- `SetOwner` 把同一主人的旧诱饵标为到期并杀死，随后接管新诱饵。新诱饵只尝试吸引附近当前锁定主人、能改打它且通过 `SoulDamageTest` 的有效可见目标，未引到目标也能存活。死亡时先清主人引用，对仍在摄像距离内、符合目标条件的单位尝试交还仇恨。技能决定后续走爆炸或消散状态。状态进入结算后移除实体。二、三级的持续时间、荆棘、爆炸及其筛选见 [[reference/mechanisms/wortox-skilltree#诱饵的升级与结算|诱饵的升级与结算]]。[换主与诱敌](../../../raw/current/scripts/prefabs/wortox.lua#L1298-L1375) · [目标筛选](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L62-L98) · [死亡接线](../../../raw/current/scripts/prefabs/wortox.lua#L1377-L1408) · [消失状态](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L27-L59) · [爆炸移除](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L76-L96) · [消散移除](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L116-L135)

## 验证记录

- Steam build `26797476`，核对本体与附带注册、简中名、初始设置、食魂、收魂监听、过载与跳跃结算、附带实体的宿主和清理。另核对 20 个主体皮肤的绑定、简中名、默认与共享资源、生者及鬼魂模式，以及技能关联实体的外观来源。
- 未逐项验证特殊模式差异、灵魂跳中断后的全部重连／存读档组合、各生物脑对仇恨过滤的使用，以及皮肤发放与库存后端、其他宿主完整目录和外观的实际画面与网络时序。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色]]。
