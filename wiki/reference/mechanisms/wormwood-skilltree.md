---
title: "沃姆伍德技能树"
created: "2026-12-01"
updated: "2026-12-20"
type: mechanism
summary: "按种子侦探、左侧制作、右侧开花与两支月亮亲和查技能门槛和实际生效位置，包括蘑菇农场、光合作用、变异伙伴、受击缠藤和亮茄武器。"
aliases: [skilltree_wormwood, 沃姆伍德技能树, 种子侦探, 农场工人, 花朵力量, 沃姆伍德光合作用, 月亮耕耘者, 月亮守卫]
tags: [mechanism, data, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_defs.lua, prefabs/skilltree_wormwood.lua, components/skilltreeupdater.lua, prefabs/wormwood.lua, languages/chinese_s.po, recipes.lua, components/builder.lua, tuning.lua, components/bloomness.lua, components/farmplanttendable.lua, prefabs/farm_plants.lua, prefabs/mushroom_farm.lua, prefabs/moon_mushroom.lua, prefabs/ipecacsyrup.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, prefabs/bee.lua, prefabs/beebox.lua, prefabs/wasphive.lua, brains/butterflybrain.lua, brains/moonbutterflybrain.lua, components/mine.lua, prefabs/trap_bramble.lua, prefabs/armor_bramble.lua, prefabs/armor_lunarplant.lua, components/lunarplant_tentacle_weapon.lua, prefabs/sword_lunarplant.lua, prefabs/pickaxe_lunarplant.lua, prefabs/shovel_lunarplant.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃姆伍德技能树

## 快速判断

- 节点由 `BuildAllData` 加载和注册，分组键为 `crafting`、`gathering`、`allegiance1`、`allegiance2`。种子侦探是通向左右两侧的根节点。调整路线看节点的 `connects` 和 `locks`，调整效果看主模拟回调与配方、角色任务、设施或装备的实际读点。[加载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L293-L310) · [分组](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L9-L15) · [根节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L22-L44) · [技能激活与回调](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L108)
- [[reference/prefabs/wormwood#基础属性与固有能力|沃姆伍德本体]] 已有地面播种、自我施肥和满花照料。农场工人扩大照料距离并改变采摘状态，花朵力量改生长配方输入和续满花时长，光合作用、陷阱复位各有额外门槛。[本体标签](../../../raw/current/scripts/prefabs/wormwood.lua#L753-L756) · [施肥装配](../../../raw/current/scripts/prefabs/wormwood.lua#L839-L852) · [扫描与技能条件](../../../raw/current/scripts/prefabs/wormwood.lua#L317-L376) · [施肥与上限](../../../raw/current/scripts/prefabs/wormwood.lua#L502-L509) [续时](../../../raw/current/scripts/prefabs/wormwood.lua#L566-L574)
- 月亮耕耘者与月亮守卫的前置标签计数分别读左侧制作和右侧开花。角色的月亮亲和由两侧任一一级接入，变异伙伴与亮茄装备效果按对应的具体节点执行。[制作计数和亲和写入](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L383-L430) · [开花计数和亲和写入](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L158-L208)

## 关键接口

### 种子侦探与左侧制作

| 节点 | 实际消费者与边界 |
|---|---|
| 种子侦探 `wormwood_identify_plants2` | 激活加 `farmplantidentifier`，撤销移除。农作物的显示名分支允许携带者绕过登记册中是否已知名称的检查。检查尚未识别的随机株时，检查描述还可调用 `BeIdentified`，保存预抽到的作物类型，实际出苗时先用这个结果。固有的地面播种与查看压力另读 `plantkin`。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L371785-L371787) · [标签](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L22-L44) · [显示和检查描述](../../../raw/current/scripts/prefabs/farm_plants.lua#L651-L674) [随机识别](../../../raw/current/scripts/prefabs/farm_plants.lua#L693-L716) · [出苗消费者](../../../raw/current/scripts/prefabs/farm_plants.lua#L151-L167) |
| 树苗制造 → 浆果丛制造 → 多汁浆果丛制造，或猴尾草制造 → 食人花制造 | `builder_skill` 分别授权产出 `dug_sapling_moon`、两种 `dug_berrybush`、`dug_berrybush_juicy`、`dug_monkeytail` 和 `lureplantbulb` 的配方。配方有普通材料及生命材料，名中的 `wormwood_` 是配方键，实际生成取 `product`。[节点连线](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L46-L100) · [配方与产物](../../../raw/current/scripts/recipes.lua#L343-L348) · [配方门禁](../../../raw/current/scripts/components/builder.lua#L958-L968) · [生成读取](../../../raw/current/scripts/components/builder.lua#L723-L727) · [译名键](../../../raw/current/scripts/languages/chinese_s.po#L371675-L371677) [多汁浆果丛](../../../raw/current/scripts/languages/chinese_s.po#L371795-L371797) [食人花](../../../raw/current/scripts/languages/chinese_s.po#L371855-L371857) [猴尾草和树苗](../../../raw/current/scripts/languages/chinese_s.po#L371915-L371927) |
| 蘑菇精通 I／II `wormwood_mushroomplanter_ratebonus1/2` 与蘑菇增产器 `wormwood_mushroomplanter_upgrade` | [[reference/prefabs/mushroom_farm#种植与采收|蘑菇农场]] 在开始一批生长时读交付种植物的玩家节点。两档时间倍率分别为 0.9、0.8，二级优先。普通蘑菇的产量上限为 4，增产器使其取孢子档 6。设施把结果写入 `harvestable`，单次增长间隔为配置的总时长除以上限，写入后立即调用一次 `Grow()`。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L102-L137) · [档位与写入](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L24-L74) · [倍率](../../../raw/current/scripts/tuning.lua#L7888-L7889) · [简中档名](../../../raw/current/scripts/languages/chinese_s.po#L371875-L371897) |
| 月亮蘑菇云 `wormwood_moon_cap_eating` | 增产器的后继节点。蘑菇农场的月亮蘑菇接收门禁读交付者是否激活此技能。吃生 `moon_cap` 的独立回调在未冻结、未被固定、未石化时，若有骑乘仍先向坐骑发 `ridersleep`，随后有技能的食用者在自身世界坐标生成 `sleepcloud_lunar` 并设为效果所有者。普通的食用者自身催眠分支由 `elseif` 接续。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L127-L147) · [农场接收](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L275) · [生菇挂接](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L90-L96) · [食用与坐骑](../../../raw/current/scripts/prefabs/moon_mushroom.lua#L25-L49) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371865-L371867) |
| 可怜的树液 `wormwood_syrupcrafting` | 蘑菇精通 II 的另一后继节点，开放 [[reference/prefabs/ipecacsyrup|泻根糖浆]] 配方。配方用红蘑菇、蜂蜜和变质食物各一件，食用效果由产物处理。[连线](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L114-L156) · [配方](../../../raw/current/scripts/recipes.lua#L342) · [食用回调](../../../raw/current/scripts/prefabs/ipecacsyrup.lua#L39-L44) · [简中节点](../../../raw/current/scripts/languages/chinese_s.po#L371935-L371937) [简中物品](../../../raw/current/scripts/languages/chinese_s.po#L346905-L346907) |

### 右侧开花与农场

| 节点 | 实际消费者与边界 |
|---|---|
| 成长冲刺 I／II `wormwood_blooming_speed1/2` | 激活回调把 `bloomness.stage_duration` 配置为 0.9／0.75 游戏日，传回原 `full_bloom_duration`。`SetDurations` 只更新配置字段，之后切换到非零未满花阶段、或由凋谢转回开花时才取配置的阶段时长，当前 `timer` 沿用原值。成长冲刺两档均没有 `ondeactivate` 回调，撤销后的配置见下文。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L220-L263) · [配置与消费者](../../../raw/current/scripts/components/bloomness.lua#L32-L55) [重新开花](../../../raw/current/scripts/components/bloomness.lua#L67-L84) · [档值](../../../raw/current/scripts/tuning.lua#L7861-L7864) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371725-L371737) |
| 花朵力量 `wormwood_blooming_max_upgrade` | 成长冲刺 II 的后继节点。生长配方的正值送进组件前乘 1.3，满花时施肥续时上限由 5 游戏日升为 7.5。该节点效果通过施肥时读取激活态实现，刚达到满花仍按 `full_bloom_duration` 增加基础时间，角色默认 3 游戏日。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L286-L297) · [输入倍率](../../../raw/current/scripts/prefabs/wormwood.lua#L502-L509) · [续时](../../../raw/current/scripts/prefabs/wormwood.lua#L566-L574) · [初始配置](../../../raw/current/scripts/prefabs/wormwood.lua#L839-L843) · [初次满花读取](../../../raw/current/scripts/components/bloomness.lua#L32-L41) · [配置值](../../../raw/current/scripts/tuning.lua#L4604-L4606) [倍率](../../../raw/current/scripts/tuning.lua#L5904) [续时上限](../../../raw/current/scripts/tuning.lua#L7861-L7864) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371695-L371697) |
| 遮荫植物 `wormwood_blooming_overheatprotection` | 也是成长冲刺 II 的后继。进入满花或在满花时激活，固有夏季隔热从 `INSULATION_SMALL` 改为 `INSULATION_MED_LARGE`。满花时撤销回到基础隔热，离开满花清零。[节点回调](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L259-L284) · [满花接线](../../../raw/current/scripts/prefabs/wormwood.lua#L364-L394) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371705-L371707) |
| 光合作用 `wormwood_blooming_photosynthesis` | 花朵力量的后继。主模拟要求技能已激活、当前满花、角色非 `playerghost` 且判定为日照。按下方流程给自身登记每 10 秒回复 1 点生命的来源。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L286-L315) · [角色判定和来源](../../../raw/current/scripts/prefabs/wormwood.lua#L723-L739) · [回复参数](../../../raw/current/scripts/tuning.lua#L7868-L7872) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371715-L371717) |
| 农场工人 `wormwood_blooming_farmrange1` | 满花自动照料的扫描半径乘 1.5，从 4 到 6。技能还独立设置 `farmplantfastpicker`，两端 `PICK` 在目标有 `farm_plant` 且没有更优先的 `noquickpick` 时选择 `domediumaction`。采摘状态选择不读满花。[标签回调](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L318-L335) · [扫描](../../../raw/current/scripts/prefabs/wormwood.lua#L327-L345) · [半径](../../../raw/current/scripts/tuning.lua#L4594) [倍率](../../../raw/current/scripts/tuning.lua#L7866) · [主模拟状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1113-L1120) [预测状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L412-L419) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371685-L371687) |
| 肥料护理 `wormwood_quick_selffertilizer` | 自施使用带 `slowfertilize` 的物品时，主模拟选择 `fertilize`，激活技能把该状态执行缓冲动作的时点从第 88 帧提前到第 45 帧。普通 `fertilize_short` 由另一状态执行。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L337-L349) · [选择状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1023-L1028) · [长状态时序](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21293-L21343) · [短状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21367-L21391) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371905-L371907) |
| 平易近蜂 `wormwood_bugs` | 肥料护理分出的节点。蜂箱采收和靠近杀人蜂巢的放蜂分支均查询此技能，打击蜂巢的放蜂回调另行执行。普通蝴蝶及月亮蝴蝶的逃跑候选也读取此技能。蜜蜂主动搜索的过滤名单本来已有 `plantkin`，另有技能判断。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L337-L358) · [蜂箱](../../../raw/current/scripts/prefabs/beebox.lua#L133-L140) [蜂巢](../../../raw/current/scripts/prefabs/wasphive.lua#L33-L53) · [蝴蝶](../../../raw/current/scripts/brains/butterflybrain.lua#L31-L38) [月亮蝴蝶](../../../raw/current/scripts/brains/moonbutterflybrain.lua#L18-L25) · [主动索敌](../../../raw/current/scripts/prefabs/bee.lua#L112-L137) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371755-L371757) |
| 荆棘陷阱专家 → 荆棘外壳专家 | 陷阱专家在满花扫描中开启 [[reference/prefabs/bramble-trap|荆棘陷阱]] 自动复位。候选须有 `mine`、已触发，且没有上次复位时间或距它严格超过 3 秒。外壳专家由荆棘外壳与荆棘茄甲的穿戴回调监听 `onattackother`，要求穿戴者是 `plantkin` 并已点技能。冷却外累计到 3 次事件释放尖刺，进入冷却或走失效分支会清计数。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L360-L381) · [扫描与复位](../../../raw/current/scripts/prefabs/wormwood.lua#L317-L346) · [复位回调](../../../raw/current/scripts/components/mine.lua#L139-L148) [记录时点](../../../raw/current/scripts/prefabs/trap_bramble.lua#L41-L55) · [外壳计数与监听](../../../raw/current/scripts/prefabs/armor_bramble.lua#L15-L76) [茄甲计数](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L255-L301) [茄甲监听](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L66-L80) · [参数](../../../raw/current/scripts/tuning.lua#L7880-L7882) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371745-L371747) [外壳专家](../../../raw/current/scripts/languages/chinese_s.po#L371665-L371667) |

### 月亮耕耘者与月亮守卫

两个一级节点均依赖 `MakeCelestialChampionLock`，实际解锁查询本地 `TheGenericKV` 的 `celestialchampion_killed == "1"`，只读查看返回 `"question"`。月亮耕耘者 I 另需至少 5 个激活的 `crafting` 标签节点，月亮守卫 I 另需至少 5 个激活的 `blooming` 标签节点。任一一级首次激活时添加 `player_lunar_aligned`，并对已有相应组件登记承受月亮阵营伤害倍率 0.9、对暗影阵营伤害倍率 1.1。两个一级共享同一个修正键 `wormwood_allegiance_lunar`，另一个仍激活时保留来源。[通用解锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L207-L229) · [守卫计数与状态回调](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L158-L208) · [耕耘者计数与状态回调](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L383-L431) · [倍率](../../../raw/current/scripts/tuning.lua#L7100-L7101)

| 节点 | 产物或装备消费者 |
|---|---|
| 月亮耕耘者 I／II／III `wormwood_allegiance_lunar_mutations_1/2/3` | I 分别连到 II 与 III。配方对应胡萝卜鼠、球状光虫、沙拉蝾螈，除具体技能外均检查对应 `petleash` 名额。制作生成各自的 `wormwood_mutantproxy_*`，延时出场再查容量。代理、伙伴生成、材料回收见 [[reference/prefabs/runtime-wormwood-mutants#从制作到登记随从|沃姆伍德月化伙伴及出场代理]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L397-L449) · [技能配方与名额检查](../../../raw/current/scripts/recipes.lua#L349-L351) · [简中节点](../../../raw/current/scripts/languages/chinese_s.po#L371825-L371847) · [胡萝卜鼠](../../../raw/current/scripts/languages/chinese_s.po#L343370-L343372) [球状光虫](../../../raw/current/scripts/languages/chinese_s.po#L347495-L347497) [沙拉蝾螈](../../../raw/current/scripts/languages/chinese_s.po#L345790-L345792) |
| 月亮守卫 I `wormwood_allegiance_lunar_plant_gear_1` | 开放荆棘茄甲 `armor_lunarplant_husk` 配方。普通亮茄盔甲穿戴时对 `plantkin` 注册受击监听，事件与攻击者通过门禁后再凭此技能申请 [[reference/prefabs/runtime-wormwood-vines|受击缠藤]]。荆棘茄甲的受击回调另走尖刺。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L174-L208) · [配方](../../../raw/current/scripts/recipes.lua#L352) · [简中节点](../../../raw/current/scripts/languages/chinese_s.po#L371805-L371807) [护甲名](../../../raw/current/scripts/languages/chinese_s.po#L341575-L341577) · [挂接门禁](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L26-L41) · [普通盔甲接线](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L232-L246) · [荆棘茄甲接线](../../../raw/current/scripts/prefabs/armor_lunarplant.lua#L285-L305) |
| 月亮守卫 II `wormwood_allegiance_lunar_plant_gear_2` | 亮茄剑、亮茄镐斧、亮茄铲各装 `lunarplant_tentacle_weapon`。该组件默认在穿戴者的 `onattackother` 检验技能、事件记录的武器和有效目标，按基础概率 0.2 交给 `TryLuckRoll`。通过后仍需在目标附近找到合格落点，才生成 `lunarplanttentacle` 并指定攻击目标。[节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L204-L218) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L371815-L371817) · [剑](../../../raw/current/scripts/prefabs/sword_lunarplant.lua#L269) [镐斧](../../../raw/current/scripts/prefabs/pickaxe_lunarplant.lua#L213) [铲](../../../raw/current/scripts/prefabs/shovel_lunarplant.lua#L212) · [默认门禁与概率](../../../raw/current/scripts/components/lunarplant_tentacle_weapon.lua#L1-L16) [监听与生成](../../../raw/current/scripts/components/lunarplant_tentacle_weapon.lua#L41-L81) |

## 关键流程

### 满花后的日照与角色回血

1. 激活光合作用时订阅 `isday` 并立即刷新。满花启用时也按 `TheWorld.state.isday` 刷新，随后由每 0.5 秒的满花扫描更新日照判定。[技能监听](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L299-L315) · [满花启用](../../../raw/current/scripts/prefabs/wormwood.lua#L364-L387)
2. 白天直接通过日照判定。非白天且已点技能时，扫描以角色为中心 30 距离内、带 `daylight` 且不在 `INLIMBO` 的实体，实际距离还须严格小于相应 `Light:GetCalculatedRadius() × 0.7`。此检测的结果交给角色的 `UpdatePhotosynthesisState`，和同一任务前半段的目标照料分支各自结算。[日照与照料](../../../raw/current/scripts/prefabs/wormwood.lua#L317-L362) · [搜索距离](../../../raw/current/scripts/tuning.lua#L5774)
3. `UpdatePhotosynthesisState` 用 `photosynthesizing` 记录是否生效，状态变化才登记或移除 `health` 的 `photosynthesis_skill` 回复来源。离开满花、变鬼、撤销技能都会重新判断并撤掉来源。撤销技能还解绑 `isday` 监听。[回复来源](../../../raw/current/scripts/prefabs/wormwood.lua#L723-L739) · [离开满花](../../../raw/current/scripts/prefabs/wormwood.lua#L388-L407) · [变鬼回调](../../../raw/current/scripts/prefabs/wormwood.lua#L584-L589) · [撤销监听](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L308-L315)

## 常见陷阱与限制

- **按实际节点和读点核对计时。** `wormwood_blooming_speed3` 当前在成长冲刺回调的条件判断里出现，也作为花朵力量的图标名。实际节点键是 `wormwood_blooming_max_upgrade`，升满花读组件配置的 `full_bloom_duration`，技能升级值用在已满花时的续时上限。单看调值表中 `WORMWOOD_BLOOM_FULL_DURATION_UPGRADED` 会漏掉这一差别。[技能节点](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L220-L297) · [调值](../../../raw/current/scripts/tuning.lua#L7861-L7864) · [实际升档](../../../raw/current/scripts/components/bloomness.lua#L32-L41) · [实际续时](../../../raw/current/scripts/prefabs/wormwood.lua#L566-L574)
- **成长冲刺的阶段配置随组件实例保留。** 主模拟若在同一实例上成功撤销 II 并保留 I，撤销路径会查询 II 的 `ondeactivate`。成长冲刺两档均未配置这个回调，I 在此路径也不会重新激活。因此后续切换到非零未满花阶段或从凋谢转回开花，仍读已写入的 0.75 游戏日。新角色实例构造时先写入 1 游戏日的基础配置，后续技能激活可再写入相应档值。[节点定义](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L220-L263) · [撤销路径](../../../raw/current/scripts/components/skilltreeupdater.lua#L120-L149) · [读配置](../../../raw/current/scripts/components/bloomness.lua#L32-L55) [从凋谢转回开花](../../../raw/current/scripts/components/bloomness.lua#L67-L84) · [本体初始化](../../../raw/current/scripts/prefabs/wormwood.lua#L839-L843) [基础值](../../../raw/current/scripts/tuning.lua#L4604)
- **蘑菇农场取正在种植的玩家。** 配方制造者和设施维护者可与此次交付种植物的玩家不同。已有批次的 `growtime`、`maxproduce` 属于设施状态，存读档会保存与恢复它们。[读种植者与写入](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L46-L74) · [接收与维护分支](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L245-L275) · [存读档](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L283-L307)

## 验证记录

- 源码审阅覆盖 Steam buildid 26797476 的树定义、关键节点简中名、各分支的角色和外部消费者、月亮前置门槛，以及满花和光合作用的启停。
- 未覆盖技能 UI 输入与存档迁移、全部武器幸运结算、全部技能并发时序和各附属注册内部实现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/index|机制索引]]。
