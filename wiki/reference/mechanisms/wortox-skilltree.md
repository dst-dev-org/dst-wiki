---
title: "沃拓克斯技能树"
created: "2026-12-01"
updated: "2026-12-20"
type: mechanism
summary: "按好孩子、淘气包、中立和亲和查沃拓克斯的节点门槛与实际消费者，涵盖倾向与过载、灵魂振奋、诱饵、排箫和装备联动。"
aliases: [skilltree_wortox, 沃拓克斯技能树, 好孩子倾向, 淘气包倾向, 灵魂振奋, 灵魂诱饵, 即兴排箫手, 贪欲泛滥, 月亮骗徒, 暗影收获者]
tags: [mechanism, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_defs.lua, prefabs/skilltree_wortox.lua, prefabs/wortox.lua, tuning.lua, languages/chinese_s.po, prefabs/wortox_soul.lua, prefabs/wortox_soul_common.lua, prefabs/wortox_soul_spawn.lua, prefabs/wortox_souljar.lua, prefabs/wortox_reviver.lua, prefabs/wortox_nabbag.lua, recipes.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, actions.lua, stategraphs/SGwortox_decoy.lua, stategraphs/SGwilson.lua, prefabs/panflute.lua, components/instrument.lua, util.lua, prefabs/armor_lunarplant.lua, prefabs/hats.lua, prefabs/voidcloth_scythe.lua, components/combat.lua, components/inventory.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃拓克斯技能树

## 快速判断

- 解锁关系查 `prefabs/skilltree_wortox.lua` 的 `connects`、`locks` 和 `lock_open`。公共 `BuildAllData` 装配角色节点、组序和自定义函数。[[reference/prefabs/wortox|沃拓克斯本体]] 记录基础数值、灵魂跳入口及其附带实体的生命周期。[公共加载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L290-L311) · [分组](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L24-L29) · [定义返回](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L860-L868)
- 找角色性情变化先查 [[reference/mechanisms/wortox-skilltree#倾向与过载|倾向与过载]]。`nice`／`naughty` 用于实际倾向，部分高阶节点的锁则算 `nice1`／`naughty1`，排箫节点可以同时满足两边的锁计数。[性情计数](../../../raw/current/scripts/prefabs/wortox.lua#L251-L274) · [高阶锁](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L415-L454) · [排箫节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L597-L635)
- 亲和装备效果读取的是已开启的灵魂跳窗口，还要成功调用 `TryToPortalHop(1, false)`。该调用改变跳跃计数，达到阈值才立即结算。[月亮读取](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L113-L126) · [暗影读取](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L286-L293) · [角色结算](../../../raw/current/scripts/prefabs/wortox.lua#L614-L650)

## 关键接口

| 分支 | 节点与已核验的消费者 |
|---|---|
| 好孩子 · 回生术 | `wortox_lifebringer_1` 解锁双尾心配方并尝试绑定库存里的双尾心，撤销时可从已登记的双尾心解绑。`_2` 由幽灵收取回调检查**给予者**的技能，免这次复活的生命上限惩罚。`_3` 更新与本角色绑定的双尾心的消耗开关。[定义和回调](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L458-L505) · [配方](../../../raw/current/scripts/recipes.lua#L355-L357) · [幽灵收取](../../../raw/current/scripts/prefabs/player_common.lua#L341-L359) · [物品绑定](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L33-L45) · [施法类型开关](../../../raw/current/scripts/prefabs/wortox_reviver.lua#L64-L78) · [[reference/prefabs/wortox-reviver|双尾心]] |
| 好孩子 · 灵魂触及／堡垒 | `wortox_soulprotector_1`、`_2` 各为角色释放的灵魂增加 3 单位的治疗半径，`_2` 同时开始追踪受伤玩家。`_3` 开启延迟二次治疗。`_4` 提高追踪速度、提前二次治疗并让每多一名受疗者的衰减减半。治疗公式和实体落地细节见 [[reference/prefabs/wortox-soul#落地治疗链|灵魂物品]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L508-L549) · [角色放下时装配](../../../raw/current/scripts/prefabs/wortox.lua#L475-L489) · [物品读取](../../../raw/current/scripts/prefabs/wortox_soul.lua#L242-L262) · [二次治疗](../../../raw/current/scripts/prefabs/wortox_soul.lua#L26-L51) · [衰减](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L30-L41) · [参数](../../../raw/current/scripts/tuning.lua#L7413-L7424) |
| 好孩子 · 灵魂振奋 | `wortox_liftedspirits_1` 给未结算跳跃窗口增加 [[reference/prefabs/wortox#灵魂回声增益wortoxsoulechobuff|回声移速增益]]。`_2` 把刷新后的窗口从 5 秒变为 7.5 秒。`_3` 把本地连跳的每枚总次数从 2 变为 3。`_4` 按当前世界已探索的陆地比例增加地图每枚覆盖距离。[节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L551-L593) · [本地读取](../../../raw/current/scripts/prefabs/wortox.lua#L596-L643) · [基础参数](../../../raw/current/scripts/tuning.lua#L4568-L4571) · [技能参数](../../../raw/current/scripts/tuning.lua#L7432-L7440) · [地图距离读取](../../../raw/current/scripts/actions.lua#L3661-L3685) |
| 淘气包 · 强抢袋／灵魂罐 | `wortox_nabbag` 解锁强抢袋配方并增删 `nabbaguser`。`wortox_souljar_1` 解锁制罐、开罐，罐有此技能的最终持有者时不会开始漏魂。激活会刷新随身罐，撤销会关闭并刷新随身与已打开罐。`_2` 触发重查过载，`_3` 刷新手中强抢袋，其按实持魂数取值，诱饵伤害另读取角色缓存。物品细节见 [[reference/prefabs/wortox-nabbag|强抢袋]] 与 [[reference/prefabs/wortox-souljar|灵魂罐]]。[配方](../../../raw/current/scripts/recipes.lua#L355-L357) · [节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L639-L704) · [刷新逻辑](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L51-L64) · [开罐门禁](../../../raw/current/scripts/actions.lua#L1024-L1033) · [罐的漏魂门禁](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L61-L84) · [包内计数](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L76-L96) · [诱饵加成](../../../raw/current/scripts/prefabs/wortox.lua#L1420-L1467) |
| 淘气包 · 灵魂窃贼／穿刺 | `wortox_thief_1` 将角色死亡／陷阱抽取半径 20 加至 30，投射物找该角色的半径从 8 加至 12。`_2` 以飞向有技能的目标为条件把投射物超时 6 秒加至 8 秒。`_3` 开沿途魂矛任务，`_4` 先反向飞出再重投。参见 [[reference/prefabs/runtime-wortox-soul-spawn|灵魂投射物]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L706-L747) · [抽取](../../../raw/current/scripts/prefabs/wortox.lua#L58-L108) · [投射时限](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L104-L119) · [投射目标读取](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L196-L245) · [基础参数](../../../raw/current/scripts/tuning.lua#L4559-L4563) · [节点参数](../../../raw/current/scripts/tuning.lua#L7468-L7477) |
| 淘气包 · 灵魂诱饵 | `wortox_souldecoy_1` 让特定灵魂跳留下临时诱饵。`_2` 增加存活时限并开启荆棘。`_3` 让死亡状态转入爆炸。生成门槛和归属见 [[reference/prefabs/wortox#灵魂诱饵wortoxdecoy|本体页]]，目标筛选与死亡效果见下文。[节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L749-L779) · [持有者技能读取](../../../raw/current/scripts/prefabs/wortox.lua#L1348-L1369) · [死亡选择](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L47-L59) |
| 中规中矩 · 排箫 | `wortox_panflute_playing` 启用一游戏日 ±10% 的灵感计时，带灵感吹奏可免耗。`play_flute` 状态第 30 帧执行吹奏动作，同一次 `Instrument:Play` 处理完本次听众便调用 `OnFinishedPlaying`。若已学 `wortox_panflute_soulcaller`，从该回调开始等 52 帧，再分批在周身召来 6 个灵魂投射物。`wortox_panflute_forget` 连接已入睡且有战斗组件的听众。参见 [[reference/prefabs/panflute|排箫]] 与 [[reference/prefabs/wortox#排箫灵感与遗忘|对应增益的清理]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L597-L635) · [计时](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L165-L193) · [随机公式](../../../raw/current/scripts/util.lua#L547-L549) · [参数](../../../raw/current/scripts/tuning.lua#L7425-L7431) · [状态执行时点](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9301-L9318) · [动作入口](../../../raw/current/scripts/actions.lua#L2858-L2862) · [广播与回调](../../../raw/current/scripts/components/instrument.lua#L34-L51) · [召魂](../../../raw/current/scripts/prefabs/panflute.lua#L58-L90) · [遗忘入口](../../../raw/current/scripts/prefabs/panflute.lua#L21-L49) |

四个购买锁挂在各支线的第三个节点。三级回生术（`wortox_lifebringer_3`）与一级灵魂堡垒（`wortox_soulprotector_3`）各要求本线 `_2` 已激活，且已激活节点的 `nice1` 计数至少为 5。一级灵魂穿刺（`wortox_thief_3`）与三级灵魂诱饵（`wortox_souldecoy_3`）各要求本线 `_2` 已激活，且 `naughty1` 计数至少为 5。「一级灵魂堡垒」和「一级灵魂穿刺」是这两个 `_3` 节点的游戏标题。两线的 `_1` 分别是一级灵魂触及和一级灵魂窃贼，均为无需这些锁的根节点。中立排箫的节点带两种计数标签，达到总数也不会直接改变角色倾向。[四个锁](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L415-L454) · [回生节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L486-L495) · [触及与堡垒节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L508-L537) · [窃贼与穿刺节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L706-L735) · [诱饵节点](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L769-L779) · [触及与堡垒简中标题](../../../raw/current/scripts/languages/chinese_s.po#L372174-L372197) · [窃贼与穿刺简中标题](../../../raw/current/scripts/languages/chinese_s.po#L372214-L372237) · [排箫标签](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L597-L635) · [角色倾向读取](../../../raw/current/scripts/prefabs/wortox.lua#L251-L274)

## 关键流程

### 倾向与过载

1. 角色事件触发 `RecalculateInclination` 后，用已激活的 `nice` 节点数减 `naughty` 节点数。选任一亲和时，差值非零才沿已有方向扩大 1。绝对差值至少为 3 时确定倾向，未达时保持中立。例如 2 比 0 时，任一亲和都让结果进入好孩子，平局仍中立。[两端事件](../../../raw/current/scripts/prefabs/wortox.lua#L715-L720) · [主模拟事件](../../../raw/current/scripts/prefabs/wortox.lua#L785-L800) · [倾向计算](../../../raw/current/scripts/prefabs/wortox.lua#L251-L274) · [算法](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L94-L112) · [阈值](../../../raw/current/scripts/tuning.lua#L7404-L7410)
2. 好孩子移除角色的 `monster`、`playermonster`，离开好孩子时加回。落地灵魂首波为治疗半径内每个符合条件的玩家结算理智，包括未参与拾取或释放该魂的玩家。接受者须存活、可见、未成幽灵，带 `soulstealer` 标签和 `sanity` 组件，且没有实际过载后设置的 `_souloverloadtask`。每人的理智按自己的倾向结算，中立 2.5、好孩子 5、淘气包 0。灵魂进入二次爆发时跳过理智结算。生命治疗对符合条件的淘气包接受者再乘 0.75。食魂独立读食用者倾向，详见 [[reference/prefabs/wortox#普通食物负理智光环与食魂|食魂回调]]。[标签处理](../../../raw/current/scripts/prefabs/wortox.lua#L264-L274) · [选择与结算](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L9-L59) · [二次爆发标记](../../../raw/current/scripts/prefabs/wortox_soul.lua#L26-L34) · [实际过载任务](../../../raw/current/scripts/prefabs/wortox.lua#L334-L346) · [倍率](../../../raw/current/scripts/tuning.lua#L7404-L7410) · [理智基值](../../../raw/current/scripts/tuning.lua#L2039-L2046)
3. `CheckForOverload` 先以零散魂比阈值。激活 `wortox_souljar_2` 时，主物品栏和鼠标手持每只罐加 5，空罐也算。罐内灵魂在过载判断**之后**才加进角色的 `soulcount`。例如同一只空罐有技能时把阈值从 20 提至 25，存入更多魂不会继续抬高阈值。[角色判断与计数](../../../raw/current/scripts/prefabs/wortox.lua#L313-L369) · [主栏遍历](../../../raw/current/scripts/components/inventory.lua#L707-L711) · [加值](../../../raw/current/scripts/tuning.lua#L7463)
4. 淘气包超出阈值时先挂 `wortox_overloading_fx` 并排一次 10 秒后复查，已有复查任务时不会再开一个。复查前若 `CheckForOverload` 见到已降至阈值内，会销毁特效并取消任务。若任务到期，先移除警告，再以当前零散魂数量强制重查，仍超出才落魂并扣理智。特效外观复用 [[reference/prefabs/wortox_soulecho_buff_fx|灵魂过载警告表现]]。[警告与复查](../../../raw/current/scripts/prefabs/wortox.lua#L285-L353) · [时长](../../../raw/current/scripts/tuning.lua#L7404-L7410)

### 连跳窗口与地图距离

窗口时长和本地次数分开读取，`wortox_liftedspirits_3` 让本地再多覆盖一次，地图的每枚基础距离仍按 `WORTOX_FREEHOP_HOPSPERSOUL`。地图检测会把未结清的跳数折成距离修正，再按距离向上取整，并把地图费用限制在 1 至 20 枚。扛重物另乘 0.5 的地图距离效率，`_4` 按探索比例在 0.9 至 1.8 之间插值。探索比例来自当前世界可见陆地格数，除以总可见格数后应用修正并封顶。总可见格数为零时返回 1。实际能否跳还要过余量和动作条件。[基础值](../../../raw/current/scripts/tuning.lua#L4551-L4571) · [技能值](../../../raw/current/scripts/tuning.lua#L7432-L7440) · [探索比例](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L959-L967) · [陆地消费与附加门槛](../../../raw/current/scripts/actions.lua#L3661-L3685)

### 诱饵的升级与结算

1. `SetOwner` 绑定主人后检查其玩家标签和技能。基础存活时限 2 秒，`_2` 加 3 秒并开启荆棘反击，`_3` 开启爆炸标记。到时由 `idle` 主动杀死诱饵，更换诱饵亦通过旧诱饵死亡清理。[计时与技能](../../../raw/current/scripts/prefabs/wortox.lua#L1348-L1369) · [旧诱饵清理](../../../raw/current/scripts/prefabs/wortox.lua#L1301-L1326) · [到时杀死](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L27-L59) · [参数](../../../raw/current/scripts/tuning.lua#L7441-L7449)
2. 有荆棘时，死亡动画结算会复核记录的攻击者是否有效、可见、可作为目标并通过灵魂伤害筛选。有爆炸时先结算荆棘，再按标签查半径 4 内的实体，并要求目标有效、可见且通过诱饵的 `combat:CanTarget`。通过这些门槛后，已在 `decoylured` 表中的目标直接进入伤害分支。该表既记录生成时成功转移的目标，也会在死亡时补录当时锁定诱饵或有效主人、且通过 `SoulDamageTest` 的附近目标。因此，从未被诱饵吸引但在死亡时正锁定主人的目标，补录后即使在爆炸前改了目标，仍可被炸到。未在表中的实体须在爆炸时锁定诱饵或有效主人，再通过 `SoulDamageTest`。始终未入表且未锁定两者的旁观者，即使在半径内也被略过。由定时到期、受击或替换引起的死亡都走同一个 `death` 状态按爆炸标记分支。[标签](../../../raw/current/scripts/prefabs/wortox.lua#L1298-L1299) · [生成时登记](../../../raw/current/scripts/prefabs/wortox.lua#L1328-L1341) · [死亡时补录](../../../raw/current/scripts/prefabs/wortox.lua#L1383-L1394) · [攻击者记录与荆棘](../../../raw/current/scripts/prefabs/wortox.lua#L1410-L1454) · [爆炸与消散](../../../raw/current/scripts/prefabs/wortox.lua#L1456-L1505) · [状态分支](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L13-L16) · [死亡选择](../../../raw/current/scripts/stategraphs/SGwortox_decoy.lua#L47-L59) · [参数](../../../raw/current/scripts/tuning.lua#L7441-L7449)
3. 诱饵伤害读取有效主人身上的 `wortox_souljar_3`，按其缓存 `soulcount` 线性增加至 1.25 倍，以 100 枚封顶。这一缓存与强抢袋每次刷新时自行统计的魂数有不同来源和更新时机。[荆棘与爆炸倍率](../../../raw/current/scripts/prefabs/wortox.lua#L1420-L1467) · [角色缓存写入](../../../raw/current/scripts/prefabs/wortox.lua#L356-L369) · [强抢袋统计](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L76-L96) · [参数](../../../raw/current/scripts/tuning.lua#L7462-L7467)

### 亲和的解锁与装备消费者

| 亲和 | 门槛与生效 |
|---|---|
| `wortox_allegiance_lunar` · 月亮骗徒 | `celestialchampion_killed` 为 `"1"` 且无暗影亲和。激活增月亮阵营标签、月亮伤害抗性与对暗影目标的伤害加成，撤销移除同源修正。亮茄头盔与亮茄盔甲装配指定伤害来源的 `resistance`，穿戴者有节点且窗口存在时，调用 `TryToPortalHop(1, false)` 成功即可通过抵抗门槛。[月亮锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L183-L228) · [激活与撤销](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L783-L819) · [头盔](../../../raw/current/scripts/prefabs/hats.lua#L3914-L3923) · [盔甲](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L239-L243) · [装备门槛](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L113-L126) · [来源列表](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L148-L164) |
| `wortox_allegiance_shadow` · 暗影收获者 | `fuelweaver_killed` 为 `"1"` 且无月亮亲和。激活增暗影阵营标签、暗影伤害抗性与对月亮目标的伤害加成，撤销移除同源修正。暗影收割者的武器攻击回调检查技能、窗口和同一消费调用，成功才追加范围攻击。若范围攻击未击中任何其他单位且原目标仍有效，再尝试仅攻击原目标。详见 [[reference/prefabs/voidcloth_scythe#攻击与影契-aoe|暗影收割者]]。[织影者锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L159-L181) · [互斥锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L231-L244) · [激活与撤销](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L821-L857) · [命中与回退](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L274-L304) · [范围攻击消费者](../../../raw/current/scripts/components/combat.lua#L1312-L1340) |

“中规中矩”是中立组的界面标题。组名与亲和的中文标题取同版 PO，技能数值以实际消费者为准。[组名](../../../raw/current/scripts/languages/chinese_s.po#L369344-L369357) · [亲和组名](../../../raw/current/scripts/languages/chinese_s.po#L369274-L369277) · [月亮译名](../../../raw/current/scripts/languages/chinese_s.po#L371944-L371947) · [暗影译名](../../../raw/current/scripts/languages/chinese_s.po#L371954-L371957) · [倾向译名](../../../raw/current/scripts/languages/chinese_s.po#L371974-L371987)

## 验证记录

- Steam build `26797476`，核对分组与关键锁、倾向标签与过载、灵魂振奋本地／地图分支、诱饵筛选和清理，以及排箫、灵魂物品与两种亲和的实际接线。
- 未遍历全部技能组合、每类伤害源与各生物脑、各分片地图探索条件及相应游戏操作序列。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|跨组件机制]]。
