---
title: "环境与功能帽族（strawhat 等 34 注册）"
created: "2026-11-07"
updated: "2026-12-20"
type: prefab
summary: "hats.lua 中 34 顶环境／功能帽（HEAD 槽）的工厂、组件、配方与消费端，覆盖保温／防水／降温、照明与夜视、护目、隐身与伪装、地形改造、孢子、滑冰、耕作和信号眼镜。另按宿主查物品皮肤、穿戴显示和换肤差异。"
aliases: ["strawhat", "earmuffshat", "winterhat", "catcoonhat", "walrushat", "beefalohat", "flowerhat", "kelphat", "watermelonhat", "icehat", "iceskaterhat", "iceskater_wfhat", "霜鳍帽", "鱼鳍帽", "小精灵帽", "rainhat", "eyebrellahat", "minerhat", "molehat", "deserthat", "goggleshat", "moonstorm_goggleshat", "nightcaphat", "bushhat", "plantregistryhat", "nutrientsgoggleshat", "inspectacleshat", "roseglasseshat", "scrap_monoclehat", "spiderhat", "mermhat", "antlionhat", "bat_bosscorpsehat", "red_mushroomhat", "green_mushroomhat", "blue_mushroomhat", "moon_mushroomhat", "蜘蛛帽", "聪明的伪装", "刮地皮头盔", "蝙蝠帽", "红蘑菇帽", "绿蘑菇帽", "蓝蘑菇帽", "月亮蘑菇帽", "蘑菇帽", "草帽", "兔耳罩", "冬帽", "猫帽", "贝雷帽", "牛角帽", "花环", "海花环", "西瓜帽", "冰帽", "雨帽", "眼球伞", "矿工帽", "鼹鼠帽", "沙漠护目镜", "时髦的护目镜", "星象护目镜", "睡帽", "灌木丛帽", "耕作先驱帽", "高级耕作先驱帽", "检查专用镜", "玫瑰色眼镜", "视界扩展器", "保温帽", "防水帽", "夜视帽", "护目镜", "防沙尘暴", "hat_antlion_swamp", "hatbat_bosscorpse_vampire", "beefalohat_fantasy", "beefalohat_klaus", "beefalohat_moosegoose", "麋鹿鹅帽", "beefalohat_mystical", "beefalohat_pigking", "beefalohat_pigking_alt", "bushhat_cawnival", "bushhat_mystical", "bushhat_swamp", "catcoonhat_advent", "catcoonhat_clown", "catcoonhat_trapper_rooster", "catcoonhat_trapperup_rooster", "hat_puppy_cap", "deserthat_fedora", "earmuffshat_beeguard", "earmuffshat_deerclops", "eyebrellahat_adventure", "eyebrellahat_crystal", "eyebrellahat_fantasy", "eyebrellahat_insect", "eyebrellahat_rose", "eyebrellahat_victorian", "flowerhat_crown", "flowerhat_healing", "flowerhat_holly_wreath", "flowerhat_ribbon_wreath", "flowerhat_wreath", "goggleshat_fedora", "hat_ice_pengulls", "hat_ice_shark", "mermhat_clown", "minerhat_bonnet", "minerhat_cowboy", "minerhat_floppy", "minerhat_western", "molehat_goggles", "molehat_tail", "rainhat_bonnet", "rainhat_cowboy", "rainhat_floppy", "rainhat_western", "strawhat_bonnet", "strawhat_cowboy", "strawhat_floppy", "strawhat_western", "walrushat_advent", "walrushat_blue", "walrushat_cawnival", "walrushat_ceremonial", "walrushat_minigolf_green", "walrushat_minigolf_purple", "walrushat_minigolf_red", "walrushat_party", "watermelonhat_banana", "watermelonhat_cantaloupe", "watermelonhat_pumpkin", "winterhat_advent", "winterhat_bearger", "winterhat_black_davys", "winterhat_fancy_puppy", "winterhat_fancy_puppyalt", "winterhat_pink_hibiscus", "winterhat_plum_pudding", "winterhat_rooster", "winterhat_rooster_alt", "winterhat_stocking_cap_green_forest", "winterhat_western"]
tags: [prefab, item, equipment]
size_class: complex
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hats.lua", "recipes.lua", "tuning.lua", "componentactions.lua", "constants.lua", "simutil.lua", "languages/chinese_s.po", "components/playervision.lua", "components/fueled.lua", "components/equippable.lua", "components/inventory.lua", "components/playerlightningtarget.lua", "components/sandstormwatcher.lua", "components/moonstormwatcher.lua", "components/miasmawatcher.lua", "components/sleepingbaguser.lua", "components/combat.lua", "components/heater.lua", "components/temperature.lua", "components/moisture.lua", "components/weather.lua", "components/caveweather.lua", "components/moonsparkchargeable.lua", "components/farmplantstress.lua", "components/grue.lua", "components/sanity.lua", "stategraphs/SGwilson.lua", "prefabs/beefalo.lua", "prefabs/walrus.lua", "prefabs/moonstorm_spark.lua", "prefabs/moonstorm_static.lua", "prefabs/wagstaff_npc.lua", "prefabs/wormlight.lua", "prefabs/lightbulb.lua", "prefabs/fireflies.lua", "prefabs/slurtleslime.lua", "prefabs/daywalker2.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/bundle.lua", "components/autoterraformer.lua", "components/periodicspawner.lua", "components/perishable.lua", "components/klaussackloot.lua", "components/playercontroller.lua", "componentutil.lua", "containers.lua", "prefabs/antlion.lua", "prefabs/bat_boss.lua", "prefabs/batbat.lua", "prefabs/gridplacer.lua", "prefabs/junk_pile_common.lua", "prefabs/leafpile.lua", "prefabs/merm.lua", "prefabs/mosquitomermsalve.lua", "prefabs/mushroom_farm.lua", "prefabs/mushroom_light.lua", "prefabs/mushtree_moonspore.lua", "prefabs/player_common.lua", "prefabs/spider.lua", "prefabs/spiderqueen.lua", "prefabs/toadstool.lua", "prefabs/tumbleweed.lua", "widgets/bloodover.lua", "widgets/healthbadge.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/reskin_tool.lua", "components/iceskater.lua", "components/slipperyfeet.lua", "prefabs/iceskater_fx.lua", "prefabs/shark.lua", "prefabs/sharkboi.lua", "prefabs/wintersfeastcandle.lua", "prefabs/staff_common.lua", "stringutil.lua", "standardcomponents.lua", "mods.lua", "mainfunctions.lua", "modutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 环境与功能帽族（strawhat 等 34 注册）

## 快速判断

- `MakeHat` 注册[87 顶玩法帽](../../../raw/current/scripts/prefabs/hats.lua#L8300-L8395)。本页收 34 顶环境与功能帽，均占 HEAD 槽。工厂与跟随层见 [[reference/prefabs/hats|帽子跟随层与帽灯特效族]]。
- 查[分族注册表](#本页注册分族表)、[滑冰与补鲜](#滑冰与补鲜)、[视觉系统](#视觉标签与玩家视野)、[燃料与耐久链](#燃料与耐久链)、[伪装与隐身](#伪装与隐身消费端)、[地形改造与孢子链](#地形改造与孢子链)和[物品皮肤与宿主](#物品皮肤与宿主)。
- 先分消耗类型。多数 fueled 帽耗尽移除，矿工帽只熄灯。霜鳍帽的自然腐坏和滑冰耗损可叠加，耗尽后仍能伪装。
- [皮肤](#物品皮肤与宿主)按宿主查。表现层见 [[reference/prefabs/hats|帽子特效]]。数值按脚本推导。

## 注册与构造

### 工厂与共同骨架

`MakeHat(name)`：`fname = "hat_"..name`（动画 build）、`symname = name.."hat"`（bank 与**注册名**）（[hats.lua#L16-L20](../../../raw/current/scripts/prefabs/hats.lua#L16-L20)）。本页各帽以 `simple()` 为骨架：Transform／AnimState／Network＋`hat` 标签＋snowmandecor，公共段加漂浮，主模拟装 inventoryitem、inspectable、tradable、equippable 和 MakeHauntableLaunch（[hats.lua#L188-L235](../../../raw/current/scripts/prefabs/hats.lua#L188-L235)）。装备表现三路：`_onequip`／`opentop_onequip`／`fullhelm_onequip` 把 build 的 `swap_hat` 符号盖到持有者（[hats.lua#L31-L171](../../../raw/current/scripts/prefabs/hats.lua#L31-L171)）。`_base_onequip` 对 fueled 调 `StartConsuming`，卸下调 `StopConsuming`（[hats.lua#L40-L42](../../../raw/current/scripts/prefabs/hats.lua#L40-L42)、[L101-L103](../../../raw/current/scripts/prefabs/hats.lua#L101-L103)）。皮肤走 `_base_onequip` 的 `GetSkinBuild`→`OverrideItemSkinSymbol`＋`skin_equip_sound`（[hats.lua#L31-L47](../../../raw/current/scripts/prefabs/hats.lua#L31-L47)），见[物品皮肤与宿主](#物品皮肤与宿主)。

### 本页注册分族表

单位换算（[tuning.lua#L19-L29](../../../raw/current/scripts/tuning.lua#L19-L29)、[L2223-L2227](../../../raw/current/scripts/tuning.lua#L2223-L2227)、[L2270-L2273](../../../raw/current/scripts/tuning.lua#L2270-L2273)、[L2959-L2964](../../../raw/current/scripts/tuning.lua#L2959-L2964)）：`total_day_time` = 480 秒（16 段×30）；insulator 保温值单位是**秒**（SMALL 60／MED 120／LARGE 240）；waterproofer 效果是比例（SMALL 20%／SMALLMED 35%／LARGE 70%／ABSOLUTE 100%）；dapperness 单位是**理智/秒**（TINY ≈10.7／SMALL ≈16／MED ≈26.7／LARGE ≈53.3 每天合计）。

**表A 保温／降温／防水（16 注册）**

| 注册名（官方名） | 组件与关键数值 | 获取与证据 |
|---|---|---|
| `strawhat`（草帽） | 夏季保温 SMALL＋防水 SMALL＋fuel（LARGE_FUEL，可点燃可燃烧）＋fueled USAGE 5 天耗尽自毁 | 配方 12 cutgrass NONE（[recipes.lua#L530](../../../raw/current/scripts/recipes.lua#L530)）；[hats.lua#L237-L271](../../../raw/current/scripts/prefabs/hats.lua#L237-L271) |
| `earmuffshat`（兔耳罩） | 冬季保温 SMALL＋fueled USAGE 5 天；opentop 装备（露发） | 配方 2 rabbit＋1 twigs NONE（[recipes.lua#L533](../../../raw/current/scripts/recipes.lua#L533)）；[hats.lua#L302-L329](../../../raw/current/scripts/prefabs/hats.lua#L302-L329) |
| `winterhat`（冬帽） | 冬季保温 MED＋dapperness TINY＋fueled USAGE 10 天 | 配方 4 牛毛＋4 蛛丝 SCIENCE_TWO（[recipes.lua#L535](../../../raw/current/scripts/recipes.lua#L535)）；[hats.lua#L331-L352](../../../raw/current/scripts/prefabs/hats.lua#L331-L352) |
| `catcoonhat`（猫帽） | 冬季保温 SMALL＋dapperness MED＋fueled USAGE 10 天 | 配方 1 浣猫尾＋4 蛛丝 SCIENCE_TWO（[recipes.lua#L536](../../../raw/current/scripts/recipes.lua#L536)）；[hats.lua#L1714-L1736](../../../raw/current/scripts/prefabs/hats.lua#L1714-L1736) |
| `walrushat`（贝雷帽） | 冬季保温 MED＋dapperness LARGE＋fueled USAGE 25 天 | 海象（MacTusk）基础掉率 25%（[walrus.lua#L23-L29](../../../raw/current/scripts/prefabs/walrus.lua#L23-L29)）；[hats.lua#L654-L675](../../../raw/current/scripts/prefabs/hats.lua#L654-L675) |
| `beefalohat`（牛角帽） | 冬季保温 LARGE＋防水 SMALL＋fueled USAGE 10 天＋**装备给持有者加 `beefalo` 标签**（[hats.lua#L605-L613](../../../raw/current/scripts/prefabs/hats.lua#L605-L613)） | 配方 8 牛毛＋1 牛角 SCIENCE_ONE（[recipes.lua#L534](../../../raw/current/scripts/recipes.lua#L534)）；[hats.lua#L625-L651](../../../raw/current/scripts/prefabs/hats.lua#L625-L651)；消费端见[伪装](#伪装与隐身消费端) |
| `flowerhat`（花环） | dapperness TINY＋`flipdapperonmerms`＋perishable 6 天耗尽自毁＋可堆肥 | 配方 12 petals NONE（[recipes.lua#L529](../../../raw/current/scripts/recipes.lua#L529)）；[hats.lua#L1142-L1172](../../../raw/current/scripts/prefabs/hats.lua#L1142-L1172) |
| `kelphat`（海花环） | dapperness **−TINY**＋`flipdapperonmerms`（鱼人反转收益）＋perishable 6 天＋可堆肥 | 配方 6 kelp NONE（[recipes.lua#L537](../../../raw/current/scripts/recipes.lua#L537)）；[hats.lua#L1174-L1203](../../../raw/current/scripts/prefabs/hats.lua#L1174-L1203) |
| `watermelonhat`（西瓜帽） | 装备降温目标 55 度（heater endo）＋夏季保温 MED＋装备潮湿阈值 32＋perishable 3 天→变 `spoiled_food`＋防水 SMALL＋dapperness −SMALL | 配方 1 西瓜＋3 twigs SCIENCE_ONE（[recipes.lua#L541](../../../raw/current/scripts/recipes.lua#L541)）；[hats.lua#L1738-L1783](../../../raw/current/scripts/prefabs/hats.lua#L1738-L1783) |
| `icehat`（冰帽） | 装备降温目标 40 度＋夏季保温 LARGE＋移速 ×0.9＋装备潮湿阈值 49＋perishable 8 天（耗尽给直接持有者传 30 点潮湿增量）＋repairable(ICE)（修复材料见 [[reference/prefabs/ice]]）＋waterproofer **effectiveness=0** | 配方 2 绳＋10 冰 SCIENCE_TWO（[recipes.lua#L542](../../../raw/current/scripts/recipes.lua#L542)）；[hats.lua#L1660-L1712](../../../raw/current/scripts/prefabs/hats.lua#L1660-L1712) |
| `rainhat`（雨帽） | 防水 LARGE＋fueled USAGE 10 天＋`equippable.insulated = true`（**雷电绝缘**） | 配方 2 鼹鼠＋1 草帽＋1 骨片 SCIENCE_TWO（[recipes.lua#L532](../../../raw/current/scripts/recipes.lua#L532)）；[hats.lua#L1267-L1288](../../../raw/current/scripts/prefabs/hats.lua#L1267-L1288) |
| `eyebrellahat`（眼球伞） | 防水 **ABSOLUTE(100%)**＋夏季保温 LARGE＋雷电绝缘＋fueled USAGE 9 天＋pristine `umbrella` 标签＋装备放大持有者 DynamicShadow(2.2,1.4)；耗尽推 `umbrellaranout` | 配方 1 独眼鹿眼球＋15 twigs＋4 骨片 SCIENCE_TWO（[recipes.lua#L554](../../../raw/current/scripts/recipes.lua#L554)）；[hats.lua#L1290-L1363](../../../raw/current/scripts/prefabs/hats.lua#L1290-L1363) |
| `red_mushroomhat`／`green_mushroomhat`／`blue_mushroomhat`／`moon_mushroomhat`（红／绿／蓝／月亮蘑菇帽） | 共用 `common_mushroom` 工厂：perishable 6 天耗尽自毁＋forcecompostable＋装备期 periodicspawner 产孢子（red/green/blue→spore_medium/small/tall，60–61 秒/个；moon→spore_moon，1.5–1.75 秒/个且落近即爆）＋夏季保温 SMALL＋防水 SMALL＋装备期饥饿消耗 ×0.75；装备加 `spoiler`（直接持有的易腐物倍率 ×1.5），moon 版另加 `moon_spore_protection`＋受击经 `ShouldProcOnAttackedOrBlocked` 门禁排队 3 次 `periodicspawner:TrySpawn`（每次 0.25 秒间隔；重复命中把剩余尝试数重置为 3，已有任务时不另起一组） | 红/绿/蓝：6 对应色蘑菇 TECH.LOST（[recipes.lua#L555-L557](../../../raw/current/scripts/recipes.lua#L555-L557)），蓝图出自毒菌蟾蜍必掉其一（[toadstool.lua#L68-L71](../../../raw/current/scripts/prefabs/toadstool.lua#L68-L71)）与克劳斯布袋池（[klaussackloot.lua#L11-L22](../../../raw/current/scripts/components/klaussackloot.lua#L11-L22)）；月亮版 4 moon_cap＋1 红蘑菇帽 TECH.CELESTIAL_ONE `nounlock`（[recipes.lua#L834](../../../raw/current/scripts/recipes.lua#L834)）；[hats.lua#L1871-L2045](../../../raw/current/scripts/prefabs/hats.lua#L1871-L2045) |

**表B 照明／视觉／护目（11 注册）**

| 注册名（官方名） | 组件与关键数值 | 获取与证据 |
|---|---|---|
| `minerhat`（矿工帽） | fueled **FUELTYPE.CAVE**（吃荧光果／萤火虫／蛞蝓龟黏液）燃时 (night+dusk)×2.6=468 秒＋防水 SMALL＋装备开关生成 `minerhatlight`（光参归 hats.md）＋耗尽推 `torchranout` | 配方 1 草帽＋1 金＋1 萤火虫 SCIENCE_TWO（[recipes.lua#L431](../../../raw/current/scripts/recipes.lua#L431)）；[hats.lua#L677-L787](../../../raw/current/scripts/prefabs/hats.lua#L677-L787) |
| `molehat`（鼹鼠帽） | pristine `nightvision` 标签＋fueled **FUELTYPE.WORMLIGHT** 1.5 天。有 `SoundEmitter` 的穿戴者在 `mole_onequip` 执行时听到开机声，卸下经 `mole_onunequip` 播关机声。换肤对装备回调的影响见[物品皮肤与宿主](#物品皮肤与宿主) | 配方 2 鼹鼠＋2 电子件＋1 发光浆果 SCIENCE_TWO（[recipes.lua#L432](../../../raw/current/scripts/recipes.lua#L432)）；[hats.lua#L1785-L1839](../../../raw/current/scripts/prefabs/hats.lua#L1785-L1839) |
| `deserthat`（沙漠护目镜） | pristine `goggles` 标签（防沙尘暴）＋夏季保温 MED＋dapperness MED＋防水 SMALL＋fueled USAGE 10 天；**TECH.LOST 蓝图** | 湿布袋掉 `deserthat_blueprint`（[bundle.lua#L611-L628](../../../raw/current/scripts/prefabs/bundle.lua#L611-L628)）；配方 goggleshat＋猪皮（[recipes.lua#L539](../../../raw/current/scripts/recipes.lua#L539)）；[hats.lua#L2208-L2240](../../../raw/current/scripts/prefabs/hats.lua#L2208-L2240) |
| `goggleshat`（时髦的护目镜） | **仅 dapperness MED＋fueled USAGE 10 天＋opentop**——无 `goggles` 标签，源码注明"只为准头不防沙尘暴" | 配方 1 金＋1 猪皮 SCIENCE_ONE（[recipes.lua#L538](../../../raw/current/scripts/recipes.lua#L538)）；[hats.lua#L2242-L2267](../../../raw/current/scripts/prefabs/hats.lua#L2242-L2267) |
| `moonstorm_goggleshat`（星象护目镜） | pristine `goggles`＋装备加 `moonstormevent_detector`＋`moonsparkchargeable`（月熠火花充能 +10%/次）＋dapperness MED＋防水 SMALL＋fueled USAGE 1 天；TECH.LOST 蓝图 | 月风暴工作站蓝图（[recipes.lua#L1016](../../../raw/current/scripts/recipes.lua#L1016)），配方 2 月玻璃＋1 土豆（[recipes.lua#L540](../../../raw/current/scripts/recipes.lua#L540)）；[hats.lua#L2269-L2312](../../../raw/current/scripts/prefabs/hats.lua#L2269-L2312) |
| `plantregistryhat`（耕作先驱帽） | pristine `plantinspector` 标签＋useableitem→`plantregistry_open` 态＋植物注册表弹窗＋夏季保温 SMALL | 配方 1 肥料＋3 种子＋1 电子件 SCIENCE_TWO（[recipes.lua#L448](../../../raw/current/scripts/recipes.lua#L448)）；[hats.lua#L3065-L3116](../../../raw/current/scripts/prefabs/hats.lua#L3065-L3116) |
| `nutrientsgoggleshat`（高级耕作先驱帽） | 耕作先驱帽全量＋pristine `nutrientsvision`＋`detailedplanthappiness`＋shadowlevel 1；配方 `nounlock` | 配方 1 耕作先驱帽＋4 铥矿碎片＋1 紫宝石 ANCIENT_TWO（[recipes.lua#L806](../../../raw/current/scripts/recipes.lua#L806)）；[hats.lua#L3118-L3159](../../../raw/current/scripts/prefabs/hats.lua#L3118-L3159) |
| `inspectacleshat`（检查专用镜） | pristine `inspectaclesvision`＋`cannotuse`＋signalpulse／signallevel netvar＋useableitem 小游戏态＋`restrictedtag="inspectacleshatuser"`（Winona 技能树授予）；信号 FX 归 hats.md | 配方 1 goggleshat＋2 电子件＋builder_skill winona_wagstaff_1（[recipes.lua#L317](../../../raw/current/scripts/recipes.lua#L317)）；[hats.lua#L5043-L5081](../../../raw/current/scripts/prefabs/hats.lua#L5043-L5081) |
| `roseglasseshat`（玫瑰色眼镜） | pristine `roseglassesvision`＋dapperness TINY＋`restrictedtag="handyperson"`（仅 Winona 可装）＋技能 winona_charlie_1 动态挂 closeinspector、charlie_2 给 `wormholetracker` | 配方 12 petals＋3 twigs＋builder_skill winona_charlie_1（[recipes.lua#L318](../../../raw/current/scripts/recipes.lua#L318)）；[hats.lua#L5085-L5177](../../../raw/current/scripts/prefabs/hats.lua#L5085-L5177) |
| `scrap_monoclehat`（视界扩展器） | pristine `scrapmonolevision`＋装备 `AddCameraExtraDistance`(+20 视距)＋分时段 dapperness（昼 +SMALL／黄昏 0／夜 −TINY）＋fueled USAGE 12 天且 `no_sewing`（不可缝补） | Daywalker 掉落（[daywalker2.lua#L56](../../../raw/current/scripts/prefabs/daywalker2.lua#L56)）；[hats.lua#L4664-L4717](../../../raw/current/scripts/prefabs/hats.lua#L4664-L4717) |
| `antlionhat`（刮地皮头盔） | finiteuses 400 次＋container 1 槽（只收 `groundtile` 地皮）＋autoterraformer 装备期改造脚下地块，每次扣 1 并喷 turf_smoke_fx＋防水 SMALL＋shadowlevel 1＋pristine `turfhat` 标签（见[地形改造与孢子链](#地形改造与孢子链)） | 蚁狮被杀必掉蓝图（[antlion.lua#L39-L41](../../../raw/current/scripts/prefabs/antlion.lua#L39-L41)）或上贡 antliontrinket 随机换取（[antlion.lua#L136](../../../raw/current/scripts/prefabs/antlion.lua#L136)）；配方 5 牛毛＋3 猪皮＋1 townportaltalisman TECH.LOST（[recipes.lua#L587](../../../raw/current/scripts/recipes.lua#L587)）；[hats.lua#L2371-L2446](../../../raw/current/scripts/prefabs/hats.lua#L2371-L2446) |

**表C 伪装／状态功能（5 注册）**

| 注册名（官方名） | 组件与关键数值 | 获取与证据 |
|---|---|---|
| `bushhat`（灌木丛帽） | pristine `hide` 标签＋useableitem→`owner.sg:GoToState("hide")`；持有者离开 hide 态即自动停用；无 fuel／无保温 | 配方 1 草帽＋1 绳＋1 挖起的浆果丛 SCIENCE_TWO（[recipes.lua#L545](../../../raw/current/scripts/recipes.lua#L545)）；[hats.lua#L1091-L1140](../../../raw/current/scripts/prefabs/hats.lua#L1091-L1140) |
| `nightcaphat`（睡帽） | **无额外玩法组件**（走 `simple()` 工厂，仍装 inventoryitem／inspectable／tradable／equippable＋floater 缩放 0.65），只有 pristine `good_sleep_aid` 标签（睡袋理智恢复 ×1.3）；兔年活动卧兔生成并装备 | [yotr_rabbitshrine.lua#L129-L132](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L129-L132)；[hats.lua#L1074-L1089](../../../raw/current/scripts/prefabs/hats.lua#L1074-L1089) |
| `spiderhat`（蜘蛛帽） | 装备加 `monster`＋`spiderdisguise`、踢掉猪跟随者，1 秒后每 0.5 秒收编 12 范围内无主蜘蛛（总随从数须低于 10）；卸下、装模型、落地或耗尽尝试解散，见下文；fueled USAGE 燃时 120 秒耗尽自毁，**`no_sewing` 不可缝补**＋防水 SMALL＋dapperness −SMALL | 蜘蛛女王掉落（[spiderqueen.lua#L33](../../../raw/current/scripts/prefabs/spiderqueen.lua#L33)）＋克劳斯布袋池（[klaussackloot.lua#L30](../../../raw/current/scripts/components/klaussackloot.lua#L30)）；无制作配方，拆解 4 蛛丝＋2 蛛腺体＋1 怪兽肉（[recipes.lua#L1686](../../../raw/current/scripts/recipes.lua#L1686)）；[hats.lua#L789-L900](../../../raw/current/scripts/prefabs/hats.lua#L789-L900) |
| `mermhat`（聪明的伪装） | 装备加 `merm`＋`mermdisguise`（原生 `merm` 者不加标记）、踢掉猪跟随者；卸下撤标签、延迟一帧移除 merm 跟随者，原有 `monster` 标签还原；perishable 15 天耗尽自毁＋dapperness −TINY＋opentop 露发＋无 armor | 配方 1 pondfish＋1 cutreeds＋2 twigs，`builder_tag=merm_builder`（Wurt 限定）（[recipes.lua#L111](../../../raw/current/scripts/recipes.lua#L111)）；[hats.lua#L2912-L3004](../../../raw/current/scripts/prefabs/hats.lua#L2912-L3004) |
| `bat_bosscorpsehat`（蝙蝠帽） | 装备加 `monster`＋`batdisguise`，pristine `bathat`（batbat 套装）／`icebox_valid`／`acidrainimmune` 等；dapperness **CRAZINESS_MED＝−0.333 理智/秒**（480 秒天 −160）；perishable 6 天耗尽变 `spoiled_food`；装备期若持有者满足吸血门禁（`IsLifeDrainable` 且有 health、非 equipmentmodel）则 `StopPerishing` 并每 0.6 秒 `AddTime(PERISH_FAST×0.0006)`＝**每秒回 0.1% 腐坏时间**（0.06%/tick），同时持续 −3 HP/0.6 秒；防水 SMALL；符合吸血条件且非模型、有 combat、非读档时排 0 秒任务发 10 点攻击。onhitother 带 from_doattack 时基础回复 6.8 HP（要求持有者存活且受伤、目标可吸血且存活、非远程武器、非骑乘，并乘 AoE 递减倍率）；无 armor 无武器组件 | 猎犬蝙蝠 bat_boss 及酸蚀变体必掉（[bat_boss.lua#L46-L54](../../../raw/current/scripts/prefabs/bat_boss.lua#L46-L54)）；克劳斯布袋[首池](../../../raw/current/scripts/components/klaussackloot.lua#L1-L9)也有，[常规第四组](../../../raw/current/scripts/components/klaussackloot.lua#L127-L169)从首池六选一，旧档沿用预抽。拆解 2 batwing＋4 houndstooth＋1 怪兽肉（[recipes.lua#L1700](../../../raw/current/scripts/recipes.lua#L1700)）；[hats.lua#L6511-L6674](../../../raw/current/scripts/prefabs/hats.lua#L6511-L6674)、[吸血目标标签](../../../raw/current/scripts/componentutil.lua#L185-L187) |

**表D 滑冰（2 注册）**

| 注册名（官方名） | 构造与消耗 | 获取 |
|---|---|---|
| `iceskaterhat`（[霜鳍帽](../../../raw/current/scripts/languages/chinese_s.po#L346850-L346852)） | [理智 TINY，带 frozen](../../../raw/current/scripts/prefabs/hats.lua#L6928-L6975)。自然腐坏叠加滑冰消耗，耗尽显示[鱼鳍帽](../../../raw/current/scripts/languages/chinese_s.po#L346855-L346857)，保留同一实体 | [[reference/prefabs/sharkboi#投降换鱼与结算|大霜鲨]]默认[五笔](../../../raw/current/scripts/prefabs/sharkboi.lua#L38-L40)换靴后，库存 ≤0、无待发奖励且 `skaterhatgiven == nil`，再给一条鱼种内重量比例[至少 0.8](../../../raw/current/scripts/tuning.lua#L337)的海鱼，[不再查绝对重量 150](../../../raw/current/scripts/prefabs/sharkboi.lua#L296-L324)。发帽后[置旗](../../../raw/current/scripts/prefabs/sharkboi.lua#L380-L405) |
| `iceskater_wfhat`（[小精灵帽](../../../raw/current/scripts/languages/chinese_s.po#L346860-L346862)） | [理智 SMALL](../../../raw/current/scripts/prefabs/hats.lua#L6977-L7030)。工厂不启动自然腐坏，无冰修补，耗尽移除 | 冬季盛宴蜡烛结算时仍有燃料且为 GOOD 才[累计成功夜数](../../../raw/current/scripts/prefabs/wintersfeastcandle.lua#L527-L548)，默认[第六次](../../../raw/current/scripts/tuning.lua#L9859-L9861)的 [BIGGIFT](../../../raw/current/scripts/prefabs/wintersfeastcandle.lua#L370-L385) 含帽 |

### 滑冰与补鲜

两帽均保温 SMALL，装备标签 `noslip` 令[滑倒判定](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L123)在换状态时停止累积。主模拟给玩家[添加 iceskater](../../../raw/current/scripts/prefabs/hats.lua#L6767-L6809)。卸下或换主会移除旧主的整个组件、解绑事件并补扣不足一秒的用量。

[允许启用](../../../raw/current/scripts/components/iceskater.lua#L131-L175)时生成 `iceskater_fx`，骑乘、重物、昏沉等会阻止启用。[跑动启动更新](../../../raw/current/scripts/components/iceskater.lua#L177-L214)后还要查[平台、水面或冰面与速度](../../../raw/current/scripts/components/iceskater.lua#L250-L305)。动作特效向玩家发 [starticeskating 和 stopiceskating](../../../raw/current/scripts/prefabs/iceskater_fx.lua#L38-L95)，启停耗损任务，滑行时主模拟饥饿消耗倍率 1.33。两顶帽自身的 `_fx` 只管穿戴表现，见 [[reference/prefabs/hats]]。

两帽都设 [PERISH_FASTISH](../../../raw/current/scripts/tuning.lua#L2057)（基准 8 天）。设时不会自行[开任务](../../../raw/current/scripts/components/perishable.lua#L247-L253)，读档按[paused 与 time](../../../raw/current/scripts/components/perishable.lua#L388-L407)恢复。无持有者、未挂 `rainimmunity` 且位置可受酸雨时，酸雨可另扣自然腐坏时间。霜鳍帽和小精灵帽滑行每秒按满鲜度分别扣[1/480 和 2/480](../../../raw/current/scripts/tuning.lua#L9916-L9919)，仅霜鳍帽再乘 `CalcModifier()`，低于 1 时先截到非负再[映射到 0.5～1](../../../raw/current/scripts/prefabs/hats.lua#L6751-L6764)。

霜鳍帽[穿戴时](../../../raw/current/scripts/prefabs/hats.lua#L6811-L6857)加 `sharkdisguise`，令[[reference/prefabs/shark|鲨鱼]][主动索敌排除](../../../raw/current/scripts/prefabs/shark.lua#L91-L101)佩戴者。卸下撤伪装，原有的 `scarytooceanprey` 保留。[耗尽](../../../raw/current/scripts/prefabs/hats.lua#L6859-L6895)停腐坏、鲜度归零、置 `isdepleted`、换图藏冰并禁滑，伪装仍在。[读档](../../../raw/current/scripts/prefabs/hats.lua#L6910-L6926)时鲜度 ≤0 重建此状态。

霜鳍帽与冰帽均可用 [[reference/prefabs/ice|冰]] 补 25 个百分点，`noannounce` 抑制[通用修理提示](../../../raw/current/scripts/stringutil.lua#L352-L354)。霜鳍帽修好后显冰、重开腐坏并重判 `ShouldEnable()`，由禁转启才强制请求台词。两顶滑冰帽[拆解](../../../raw/current/scripts/recipes.lua#L1702-L1703)都返 4 牛毛和 4 蛛丝，小精灵帽多 1 叮丁质。霜鳍帽在[移除前](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)收到 `ondeconstructstructure`，另返[min(3, floor(鲜度比例 × 4)) 块冰](../../../raw/current/scripts/prefabs/hats.lua#L6897-L6908)。

### 其余 53 注册的分派

| 分派 | 注册名 | 依据 |
|---|---|---|
| 归 [[reference/prefabs/hats-armor|防护与战斗帽族]]（25 注册） | 23 顶有 armor，包括三顶可穿戴宿主面具。另有启迪之冠和寄生宿主帽 | 构造、配方与消费端见防护页 |
| 归 [[reference/prefabs/hats-event|事件装扮与角色帽族]]（28 注册） | tophat（高礼帽）、featherhat、walterhat、ghostflowerhat、dragonheadhat／dragonbodyhat／dragontailhat、pumpkinhat（无面南瓜）、玩偶面具族 9 顶、远古 3 顶、mask_charlie_bosshat、monkey_mediumhat／monkey_smallhat、polly_rogershat、salty_doghat、batnosehat、balloonhat、rabbithat | tophat [hats.lua#L1044-L1071](../../../raw/current/scripts/prefabs/hats.lua#L1044-L1071)、幸运兽三件套 [L2183-L2213](../../../raw/current/scripts/prefabs/hats.lua#L2183-L2213)、波莉·罗杰的帽子 [L2613-L2700](../../../raw/current/scripts/prefabs/hats.lua#L2613-L2700) |

### 物品皮肤与宿主

Steam build `27519578` 共 70 个物品皮肤，分属 19 顶帽。`CreatePrefabSkin` 以 `Prefab(name, nil, …)` 建立皮肤记录，`base_prefab` 指向帽本体。各注册均列于对应的 `PREFAB_SKINS`。清洁扫把按 `target.prefab` 取候选，按选择限制与客户端拥有权筛选，再对已有实体调用 `TheSim:ReskinEntity`。装备回调读取 `GetSkinBuild()` 覆盖穿戴符号（通常为 `swap_hat`），并处理帽本体的燃料。`basic_init_fn`／`basic_clear_fn` 通常切换地面动画和物品栏图标，浮水时重切动画。[皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4094)、[候选筛选](../../../raw/current/scripts/prefabs/reskin_tool.lua#L115-L186)、[换肤调用](../../../raw/current/scripts/prefabs/reskin_tool.lua#L252-L261)、[穿戴符号](../../../raw/current/scripts/prefabs/hats.lua#L31-L47)、[通用回调](../../../raw/current/scripts/prefabskin.lua#L105-L142)。

| 装备宿主 | 物品皮肤注册（简中名） | 注册依据 |
|---|---|---|
| `antlionhat` | `hat_antlion_swamp`（红树林头盔） | [6644–6653](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6644-L6653) |
| `bat_bosscorpsehat` | `hatbat_bosscorpse_vampire`（吸血蝙蝠帽） | [6819–6827](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6819-L6827) |
| `beefalohat` | `beefalohat_fantasy`（魔幻皮毛）、`beefalohat_klaus`（克劳斯帽）、`beefalohat_moosegoose`（麋鹿鹅帽）、`beefalohat_mystical`（神秘游牧帽）、`beefalohat_pigking`（猪王帽）、`beefalohat_pigking_alt`（猪王帽） | [候选](../../../raw/current/scripts/prefabskins.lua#L255-L263)、[2030–2091](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2030-L2091) |
| `bushhat` | `bushhat_cawnival`（鸦年华灌木丛帽）、`bushhat_mystical`（月灌木帽）、`bushhat_swamp`（苔藓浆果帽） | [2949–2985](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2949-L2985) |
| `catcoonhat` | `catcoonhat_advent`（节庆绒毛猫帽）、`catcoonhat_clown`（丝滑帽）、`catcoonhat_trapper_rooster`（捕兽者的帽子）、`catcoonhat_trapperup_rooster`（绑好的捕兽者的帽子）、`hat_puppy_cap`（小狗帽子） | [3116–3156](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3116-L3156)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L398305-L398307)、[6797–6806](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6797-L6806)、[宿主名单](../../../raw/current/scripts/prefabskins.lua#L442-L449) |
| `deserthat` | `deserthat_fedora`（侦探软呢帽） | [3980–3990](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3980-L3990) |
| `earmuffshat` | `earmuffshat_beeguard`（甜蜜蜜蜂耳罩）、`earmuffshat_deerclops`（毛茸鹿耳罩） | [4694–4714](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4694-L4714) |
| `eyebrellahat` | `eyebrellahat_adventure`（高脚鸟眼球伞）、`eyebrellahat_crystal`（玻璃眼球伞）、`eyebrellahat_fantasy`（猛兽眼球伞）、`eyebrellahat_insect`（蠕动眼球伞）、`eyebrellahat_rose`（玫瑰眼球伞）、`eyebrellahat_victorian`（维多利亚眼球伞） | [4819–4880](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4819-L4880) |
| `flowerhat` | `flowerhat_crown`（羽毛头环）、`flowerhat_healing`（生命绽放花环）、`flowerhat_holly_wreath`（冬青花环）、`flowerhat_ribbon_wreath`（缎带花环）、`flowerhat_wreath`（带刺桂冠） | [5947–6000](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5947-L6000) |
| `goggleshat` | `goggleshat_fedora`（侦探护目镜） | [6238–6247](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6238-L6247) |
| `icehat` | `hat_ice_pengulls`（企鸥冰帽）、`hat_ice_shark`（大白鲨冰帽） | [6777–6795](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6777-L6795) |
| `mermhat` | `mermhat_clown`（愚夫帽） | [8338–8346](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8338-L8346) |
| `minerhat` | `minerhat_bonnet`（美丽头灯）、`minerhat_cowboy`（牛仔头灯）、`minerhat_floppy`（镶边照明灯）、`minerhat_western`（老矿工头灯） | [8414–8455](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8414-L8455) |
| `molehat` | `molehat_goggles`（鼹鼠帽2.0）、`molehat_tail`（鼹鼠帽3.0） | [8699–8719](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8699-L8719) |
| `rainhat` | `rainhat_bonnet`（防雨女帽）、`rainhat_cowboy`（牛仔雨帽）、`rainhat_floppy`（松软的雨帽）、`rainhat_western`（牛仔雨帽）。`cowboy` 与 `western` 同译名。 | [10280–10321](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10280-L10321) |
| `strawhat` | `strawhat_bonnet`（稻草软帽）、`strawhat_cowboy`（牛仔草帽）、`strawhat_floppy`（松软稻草帽）、`strawhat_western`（牧场主草帽） | [12565–12611](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12565-L12611) |
| `walrushat` | `walrushat_advent`（冬青果贝雷帽）、`walrushat_blue`（海风贝雷帽）、`walrushat_cawnival`（鸦年华贝雷帽）、`walrushat_ceremonial`（雅仕扁帽）、`walrushat_minigolf_green`（蛋形球童帽）、`walrushat_minigolf_purple`（蝴蝶结球童帽）、`walrushat_minigolf_red`（旗帜球童帽）、`walrushat_party`（歌舞同乐会扁帽） | [14366–14450](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14366-L14450)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L411965-L411967)、[宿主名单](../../../raw/current/scripts/prefabskins.lua#L2192-L2202) |
| `watermelonhat` | `watermelonhat_banana`（香蕉头巾）、`watermelonhat_cantaloupe`（蜜瓜礼帽）、`watermelonhat_pumpkin`（时髦南瓜） | [15472–15501](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15472-L15501)、[宿主名单](../../../raw/current/scripts/prefabskins.lua#L2307-L2312) |
| `winterhat` | `winterhat_advent`（节庆冷杉帽）、`winterhat_bearger`（熊獾帽）、`winterhat_black_davys`（黑色冬帽）、`winterhat_fancy_puppy`（小狗针织帽）、`winterhat_fancy_puppyalt`（小狗针织帽）、`winterhat_pink_hibiscus`（粉色冬帽）、`winterhat_plum_pudding`（李子布丁帽）、`winterhat_rooster`（咯咯响的冬帽）、`winterhat_rooster_alt`（咯咯响的冬帽）、`winterhat_stocking_cap_green_forest`（喜庆的绒线帽）、`winterhat_western`（牧牛人冬帽） | [19135–19247](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19135-L19247)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L414030-L414032)、[宿主名单](../../../raw/current/scripts/prefabskins.lua#L2701-L2714) |

- **鼹鼠帽的回调差异。** `molehat_goggles` 传 `opentop=true`，添加 `open_top_hat` 并用 `opentop_onequip` 显示头与头发层。皮肤 clear 移除该标签并把装备回调设为 `simple_onequip`。这两个回调都跳过 `mole_onequip` 的开机声。`molehat_tail` 传 `false`，init 保留当时的装备回调，仍为 `mole_onequip` 时才会在装备时播放开机声。卸下均经 `mole_onunequip` 播放关机声。两种声音均要求穿戴者有 `SoundEmitter`。`nightvision` 继续由装备标签提供，装备与卸下仍经[共同骨架](#工厂与共同骨架)启停 `FUELTYPE.WORMLIGHT` 的燃料消耗。[皮肤参数](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8699-L8719)、[init／clear](../../../raw/current/scripts/prefabskin.lua#L3831-L3842)、[头部显示](../../../raw/current/scripts/prefabs/hats.lua#L107-L128)、[原版音效与标签](../../../raw/current/scripts/prefabs/hats.lua#L1785-L1836)、[夜视消费](../../../raw/current/scripts/components/playervision.lua#L42-L49)。
- **灌木丛帽的穿戴挂饰。** 三件中 `bushhat_cawnival` 声明 `carnival_sparkle_bush`。主模拟的皮肤回调监听装备事件，生成 FX 并跟随穿戴者的 `swap_hat`。卸下或移除帽时清理 FX，皮肤 clear 撤监听。进入隐身仍由帽本体 `useableitem` 触发 `hide` 状态。[FX 配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2949-L2985)、[FX 注册](../../../raw/current/scripts/prefabskin.lua#L4153-L4159)、[装备与清理](../../../raw/current/scripts/prefabskin.lua#L1945-L1986)、[隐身入口](../../../raw/current/scripts/prefabs/hats.lua#L1091-L1137)。
- **贝雷帽的穿戴声。** 冬青果贝雷帽未配置穿戴声，`walrushat_ceremonial` 声明 `skin_sound.equip`。主模拟的 `walrushat_init_fn` 读入穿戴声，穿戴者具备 `SoundEmitter` 时由共用装备回调播放，清除皮肤会清空该字段。[声音配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14398-L14407)、[声音注册](../../../raw/current/scripts/prefabskin.lua#L4149-L4151)、[装备声读入与清空](../../../raw/current/scripts/prefabskin.lua#L20-L59)、[宿主回调](../../../raw/current/scripts/prefabskin.lua#L1424-L1443)、[播放](../../../raw/current/scripts/prefabs/hats.lua#L44-L46)。
- **跨宿主皮肤关联。** 三件灌木丛帽皮肤的 `granted_items` 各列同主题的浆果丛、打蜡浆果丛及其挖起形态，共四件。四件草帽皮肤各列同后缀的矿工帽和雨帽皮肤。矿工帽皮肤走基本换肤，实际照明仍由 `minerhat` 按燃料生成 `minerhatlight`，熄灯时穿戴符号为 `swap_hat_off`。`deserthat_fedora` 的 `granted_items` 列 `goggleshat_fedora`，两者分别继承沙漠护目镜与时髦的护目镜的构造。后者的外观回调只换 build 与图标，`goggles` 仍由 `deserthat` 的构造添加。[灌木丛帽关联](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2949-L2984)、[草帽关联](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12565-L12611)、[矿工帽换肤](../../../raw/current/scripts/prefabskin.lua#L1445-L1449)、[帽灯与熄灯符号](../../../raw/current/scripts/prefabs/hats.lua#L677-L709)、[护目镜关联](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3980-L3990)、[两顶帽的换肤](../../../raw/current/scripts/prefabskin.lua#L387-L398)、[两顶帽的标签](../../../raw/current/scripts/prefabs/hats.lua#L2208-L2259)。
- **共用动画 build。** `beefalohat_pigking_alt`、`winterhat_fancy_puppyalt` 和 `winterhat_rooster_alt` 分别使用 `beefalohat_pigking`、`winterhat_fancy_puppy` 和 `winterhat_rooster` 的 build。换肤仍按各自注册名选取。[牛角帽 build](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2072-L2091)、[冬帽 build](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19165-L19225)。

## 关联机制导航

### 视觉标签与玩家视野

装备上的标签由玩家 `playervision` 组件在 equip/unequip（客户端含 inventoryclosed）时统一刷新（[playervision.lua#L41-L80](../../../raw/current/scripts/components/playervision.lua#L41-L80)）：

| 装备标签 | 来源帽 | 生效链与消费端 |
|---|---|---|
| `nightvision` | molehat（pristine） | → `CanEntitySeeInDark` 为真（[simutil.lua#L502-L515](../../../raw/current/scripts/simutil.lua#L502-L515)）；换鼹鼠色表（黄昏/夜晚 mole_vision_on，[playervision.lua#L9-L15](../../../raw/current/scripts/components/playervision.lua#L9-L15)、[L175-L194](../../../raw/current/scripts/components/playervision.lua#L175-L194)）；Grue 查克启动被跳过（[grue.lua#L111-L116](../../../raw/current/scripts/components/grue.lua#L111-L116)）；理智黑暗判定按 0.9 光值（[sanity.lua#L535](../../../raw/current/scripts/components/sanity.lua#L535)） |
| `goggles` | deserthat、moonstorm_goggleshat（pristine） | → 推 `gogglevision` 事件；沙尘暴／月风暴／瘴气移速恢复（[sandstormwatcher.lua#L22-L26](../../../raw/current/scripts/components/sandstormwatcher.lua#L22-L26)、[moonstormwatcher.lua#L18-L25](../../../raw/current/scripts/components/moonstormwatcher.lua#L18-L25)、[miasmawatcher.lua#L50-L54](../../../raw/current/scripts/components/miasmawatcher.lua#L50-L54)）；`CanEntitySeePoint` 风暴分支（[simutil.lua#L541-L550](../../../raw/current/scripts/simutil.lua#L541-L550)） |
| `nutrientsvision`＋`detailedplanthappiness` | nutrientsgoggleshat | → 推世界级 `nutrientsvision`（仅本地玩家）；植物压力描述给具体压力源（[farmplantstress.lua#L108](../../../raw/current/scripts/components/farmplantstress.lua#L108)） |
| `plantinspector` | plantregistryhat、nutrientsgoggleshat | → componentactions 给植物/肥料加 PLANTREGISTRY_RESEARCH、ASSESSPLANTHAPPINESS 动作（[componentactions.lua#L60-L82](../../../raw/current/scripts/componentactions.lua#L60-L82)） |
| `inspectaclesvision` | inspectacleshat | → 推 `inspectaclesvision` 事件；小游戏参与走持有者 `inspectaclesparticipant` 组件与 netvar（[hats.lua#L4746-L4821](../../../raw/current/scripts/prefabs/hats.lua#L4746-L4821)） |
| `roseglassesvision` | roseglasseshat | → 推事件；近距检查走 closeinspector（技能门禁） |
| `scrapmonolevision` | scrap_monoclehat | → 推事件；视距扩大走 `AddCameraExtraDistance`（[hats.lua#L4664-L4670](../../../raw/current/scripts/prefabs/hats.lua#L4664-L4670)） |

`moonstormevent_detector`（moonstorm_goggleshat 装备期加／卸下移除）：月风暴游走者与 Wagstaff 的地图指示追踪门禁（[moonstorm_static.lua#L473-L479](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L473-L479)、[wagstaff_npc.lua#L388-L394](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L388-L394)）。`moonsparkchargeable` 挂星象护目镜，月熠火花（moonstorm_spark）命中时 `DoSpark` 充能 fueled +10%（[moonstorm_spark.lua#L42-L46](../../../raw/current/scripts/prefabs/moonstorm_spark.lua#L42-L46)、组件 [moonsparkchargeable.lua](../../../raw/current/scripts/components/moonsparkchargeable.lua)）。

### 燃料与耐久链

- **fueled 类型决定补给方式**（[fueled.lua#L5-L18](../../../raw/current/scripts/components/fueled.lua#L5-L18)）：`FUELTYPE.USAGE` 帽（本页大部分）打 `needssewing` 标签→用**缝纫包**补（蜘蛛帽 USAGE＋`no_sewing` 例外，不可缝补，[fueled.lua#L63](../../../raw/current/scripts/components/fueled.lua#L63)）；`FUELTYPE.CAVE`（矿工帽）与 `FUELTYPE.WORMLIGHT`（鼹鼠帽）打 `<fueltype>_fueled` 标签→直接吃对应燃料物品（荧光果/萤火虫/蛞蝓龟黏液 [lightbulb.lua#L58](../../../raw/current/scripts/prefabs/lightbulb.lua#L58)、[fireflies.lua#L237](../../../raw/current/scripts/prefabs/fireflies.lua#L237)、[slurtleslime.lua#L65](../../../raw/current/scripts/prefabs/slurtleslime.lua#L65)；发光浆果 [wormlight.lua#L105](../../../raw/current/scripts/prefabs/wormlight.lua#L105)）。
- **消耗窗口**：装备即耗（`_base_onequip` StartConsuming），卸下／入袋／掉地（矿工帽另挂 SetOnDroppedFn）即停（[hats.lua#L40-L42](../../../raw/current/scripts/prefabs/hats.lua#L40-L42)、[L101-L103](../../../raw/current/scripts/prefabs/hats.lua#L101-L103)、[L767](../../../raw/current/scripts/prefabs/hats.lua#L767)）。
- **耗尽分支**：多数帽 `inst.Remove` 自毁；矿工帽只熄灯，仍装备且有持有者才推 `torchranout`（[hats.lua#L721-L737](../../../raw/current/scripts/prefabs/hats.lua#L721-L737)）；眼球伞推 `umbrellaranout`（[hats.lua#L1306-L1325](../../../raw/current/scripts/prefabs/hats.lua#L1306-L1325)）；易腐帽通常在容器内仍计时，受保鲜条件影响，蝙蝠帽耗尽变 `spoiled_food`（`onperishreplacement`，可借 `icebox_valid` 入冰箱，[hats.lua#L6665-L6668](../../../raw/current/scripts/prefabs/hats.lua#L6665-L6668)）。
- 降温帽的 heater：`SetThermics(false, true)`=仅 endothermic；temperature 组件把装备换热并入 delta，把持有者体温向 40（冰帽）/55（西瓜帽）度拉。两帽均未启用 `equippedheataffectsinventory`，不会据此冷藏物品（[temperature.lua#L372-L380](../../../raw/current/scripts/components/temperature.lua#L372-L380)、[heater.lua#L25-L27](../../../raw/current/scripts/components/heater.lua#L25-L27)）。
- 装备潮湿。冰帽增速 1、阈值 49，西瓜帽 0.5、32。先[汇总装备](../../../raw/current/scripts/components/inventory.lua#L2718-L2738)，[达阈值后](../../../raw/current/scripts/components/moisture.lua#L270-L285)限制装备增速，降雨等另算。见[总增速](../../../raw/current/scripts/components/moisture.lua#L338-L355)和[调试显示](../../../raw/current/scripts/components/moisture.lua#L107-L112)。
- 雷电绝缘：`equippable.insulated` → `Equippable:IsInsulated`（[equippable.lua#L64-L66](../../../raw/current/scripts/components/equippable.lua#L64-L66)）→ `Inventory:IsInsulated`（[inventory.lua#L759-L770](../../../raw/current/scripts/components/inventory.lua#L759-L770)）→ 闪电命中改推 `lightningdamageavoided`（[playerlightningtarget.lua#L3-L10](../../../raw/current/scripts/components/playerlightningtarget.lua#L3-L10)）；月风暴火花伤害也被跳过（[moonstorm_spark.lua#L27](../../../raw/current/scripts/prefabs/moonstorm_spark.lua#L27)）。

### 伪装与隐身消费端

- **牛角帽**：装备给持有者加 `beefalo` 标签；牛群 retarget 的 CANT 过滤含 `beefalo`，找不到戴帽玩家（[beefalo.lua#L312-L313](../../../raw/current/scripts/prefabs/beefalo.lua#L312-L313)＋[hats.lua#L605-L613](../../../raw/current/scripts/prefabs/hats.lua#L605-L613)）。
- **灌木丛帽**：`hide` 玩家状态带 `hiding` statetag（[SGwilson.lua#L5622-L5654](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5622-L5654)）；`Combat:SetTarget` 拒绝新设处于 `hiding` 的玩家为目标（[combat.lua#L471-L480](../../../raw/current/scripts/components/combat.lua#L471-L480)），个别 AI（兔人、大影触手等）另有同类过滤。
- **蜘蛛帽**：`spiderdisguise`（＋`monster`）进蜘蛛 retarget CANT（[spider.lua#L210-L211](../../../raw/current/scripts/prefabs/spider.lua#L210-L211)），蜘蛛女王同（[spiderqueen.lua#L39](../../../raw/current/scripts/prefabs/spiderqueen.lua#L39)）；危险感判定不把蜘蛛算威胁（[player_common.lua#L27](../../../raw/current/scripts/prefabs/player_common.lua#L27)）；翻 junk_pile／叶堆／风滚草不触发蜘蛛敌意（[junk_pile_common.lua#L48](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L48)、[leafpile.lua#L258](../../../raw/current/scripts/prefabs/leafpile.lua#L258)、[tumbleweed.lua#L133](../../../raw/current/scripts/prefabs/tumbleweed.lua#L133)）。
- **鱼人帽**：`merm`＋`mermdisguise`——普通鱼人可跟随带 `merm` 的领队，有王时也可通过（[merm.lua L975](../../../raw/current/scripts/prefabs/merm.lua#L975)），守卫拒绝跟随伪装者，常规[赠礼](../../../raw/current/scripts/prefabs/merm.lua#L414-L417)也排除（[merm.lua L970-L972](../../../raw/current/scripts/prefabs/merm.lua#L970-L972)）；[[reference/prefabs/mosquitomermsalve|蚊血注射液]]不能用在伪装玩家（[mosquitomermsalve.lua#L14](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L14)）。
  [鱼人重选目标](../../../raw/current/scripts/prefabs/merm.lua#L123-L140)先查自身是否为 NPC_contestant、有无鱼人王或玩家领队，任一成立即返回。其余只查 character，排除 INLIMBO、merm、NPC_contestant，故伪装者也被排除。
- **蝙蝠帽**：`bathat` 与 batbat 组套装——蝙蝠杖命中吸血时的理智扣减系数 0.5×→0.25×（[batbat.lua#L47-L54](../../../raw/current/scripts/prefabs/batbat.lua#L47-L54)）；healthbadge 把戴帽计入血条告警态、bloodover 常开（[healthbadge.lua#L378-L396](../../../raw/current/scripts/widgets/healthbadge.lua#L378-L396)、[bloodover.lua#L71-L76](../../../raw/current/scripts/widgets/bloodover.lua#L71-L76)）。
- `umbrella` 标签（眼球伞 pristine）：雨声切伞声（[weather.lua#L991](../../../raw/current/scripts/components/weather.lua#L991)、[caveweather.lua#L693](../../../raw/current/scripts/components/caveweather.lua#L693)）。

### 地形改造与孢子链

- **蚁狮帽（注册名 `antlionhat`；`turfhat` 是标签，不是注册名）**：装备自动开 1 槽地皮容器并 `StartTerraforming`。`AutoTerraformer:DoTerraform` 分四支（[L57-L104](../../../raw/current/scripts/components/autoterraformer.lua#L57-L104)）：①槽内地皮＝目标格当前地皮 → 直接返回，不耗地皮也不计次数；②有槽内地皮且 `CanPlaceTurfAtPoint` → 消耗该地皮、`SetTile` 后计一次使用；③过了 `CanTerraformAtPoint` 且有 `undertile` 底层 → 还原底层，**不耗槽内地皮**；④无底层 → 有槽内地皮就消耗并铺它，没有就置 `WORLD_TILES.DIRT`——**槽空仍能刮**，随后 `HandleDugGround`＋土块 `collapsesoil`＋计一次使用。同格重复改造有 0.25 秒冷却，`FinishTerraforming` 每次都扣 1 点 finiteuses 并喷 `turf_smoke_fx`，400 次耗尽自毁（[autoterraformer.lua#L60-L109](../../../raw/current/scripts/components/autoterraformer.lua#L60-L109)、[hats.lua#L2395-L2431](../../../raw/current/scripts/prefabs/hats.lua#L2395-L2431)）。`turfhat` 标签令 playercontroller 装备期换用 `gridplacer_turfhat` 网格放置器（[playercontroller.lua#L44-L50](../../../raw/current/scripts/components/playercontroller.lua#L44-L50)、[gridplacer.lua#L92-L125](../../../raw/current/scripts/prefabs/gridplacer.lua#L92-L125)）。
- **蘑菇帽孢子**：装备期 periodicspawner 仍走[内部计时](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102)，按色尝试产孢子（普通三色 60–61 秒/个；月版 1.5–1.75 秒/个、`_alwaysinstantpops` 落近即爆，[periodicspawner.lua#L41-L52](../../../raw/current/scripts/components/periodicspawner.lua#L41-L52)、[mushtree_moonspore.lua#L68-L79](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L68-L79)）；孢子是菇农场种源，`spore_to_cap` 映射 tall→blue_cap／medium→red_cap／small→green_cap（[mushroom_farm.lua#L33-L40](../../../raw/current/scripts/prefabs/mushroom_farm.lua#L33-L40)）。三色孢子可直接装入 [[reference/prefabs/mushroom_light|菌伞灯]]，白光蘑菇灯的槽位要求 `lightbattery` 或 `lightcontainer`。[选用主体对应槽位定义](../../../raw/current/scripts/prefabs/mushroom_light.lua#L303-L304)、[两灯准入](../../../raw/current/scripts/containers.lua#L670-L682)。`spoiler` 查[直接持有者](../../../raw/current/scripts/components/perishable.lua#L157-L192)，在已有[保鲜倍率](../../../raw/current/scripts/components/perishable.lua#L60-L132)上乘 [1.5](../../../raw/current/scripts/tuning.lua#L2093)；`moon_spore_protection` 把穿戴者排除出月孢子范围攻击（[mushtree_moonspore.lua#L49](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L49)）。月亮蘑菇帽是 `spore_moon` 的三条入口之一（另两条见孢子页：砍过的月亮树、蘑菇地精）：装备期 `periodicspawner:Start()`（[hats.lua#L1871-L1889](../../../raw/current/scripts/prefabs/hats.lua#L1871-L1889)），生成回调置 `_alwaysinstantpops`（[hats.lua#L1937-L1973](../../../raw/current/scripts/prefabs/hats.lua#L1937-L1973)），三条入口与帽产分支的对照见 [[reference/prefabs/mushtree-spores#月亮孢子差异]]。

### 关联 Prefab 与技能门禁

| 对象 | 关系 | 证据 |
|---|---|---|
| `minerhatlight` | 矿工帽开关回调生成/移除的联网帽灯 | [hats.lua#L677-L709](../../../raw/current/scripts/prefabs/hats.lua#L677-L709)；机制归 [[reference/prefabs/hats|帽子跟随层与帽灯特效族]] |
| `inspectacleshat_fx` | 检查专用镜的 LED 信号跟随层 | 归 [[reference/prefabs/hats|帽子跟随层与帽灯特效族]] |
| `deserthat_blueprint`／`moonstorm_goggleshat_blueprint` | 两顶 TECH.LOST 帽的蓝图实体 | [bundle.lua#L611-L628](../../../raw/current/scripts/prefabs/bundle.lua#L611-L628)、[recipes.lua#L1016](../../../raw/current/scripts/recipes.lua#L1016) |
| `SKILLTREE_EQUIPPABLE_RESTRICTED_TAGS` | inspectacleshatuser→winona 的全局映射（restrictedtag 的授予方在技能树侧） | [constants.lua#L2152-L2156](../../../raw/current/scripts/constants.lua#L2152-L2156) |

## 典型接入

### 调整原版环境帽的数值

- 用 modmain.lua 的 [AddPrefabPostInit](../../../raw/current/scripts/modutil.lua#L592-L599) 在主模拟改冬帽保温和耗尽回调。
- 每次构造重新应用。燃料剩余量单独存档，移除模组后由原工厂装配。
- 原版依据：组件组合见[表A](#本页注册分族表)锚点。

```lua
-- modmain.lua：把冬帽保温提到 LARGE、去掉移除耐久
AddPrefabPostInit("winterhat", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst.components.insulator:SetInsulation(GLOBAL.TUNING.INSULATION_LARGE)
    inst.components.fueled:SetDepletedFn(nil)   -- 不再耗尽自毁
end)
```

- [模组环境](../../../raw/current/scripts/mods.lua#L258-L300)可直用 TUNING，TheWorld 经 GLOBAL 取。[SetDepletedFn(nil)](../../../raw/current/scripts/components/fueled.lua#L133-L151)只清回调，[耗尽时判空](../../../raw/current/scripts/components/fueled.lua#L308-L323)，仍扣燃料。

### 新建一顶环境帽（保温＋防水＋夜视）

- 在 `modmain.lua` 的 `PrefabFiles` 数组追加 `"myhat"`。独立文件由[模组加载器](../../../raw/current/scripts/mods.lua#L646-L661)交给 [LoadPrefabFile](../../../raw/current/scripts/mainfunctions.lua#L171-L189)，直接用游戏全局。
- `nightvision` 放在 SetPristine 前。装备标签由 playervision 扫描，卸下失效。
- 原版依据：骨架 [hats.lua#L188-L235](../../../raw/current/scripts/prefabs/hats.lua#L188-L235)、鼹鼠帽标签与 fueled [hats.lua#L1785-L1839](../../../raw/current/scripts/prefabs/hats.lua#L1785-L1839)。

```lua
-- mod 的 scripts/prefabs/myhat.lua（PrefabFiles 登记）；需自备 anim/hat_myhat.zip
local assets = { Asset("ANIM", "anim/hat_myhat.zip") }
local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("hat_myhat")
    inst.AnimState:SetBuild("hat_myhat")
    inst.AnimState:PlayAnimation("anim")
    inst:AddTag("hat")
    inst:AddTag("nightvision")            -- pristine：夜视消费端见 playervision
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end
    inst:AddComponent("inventoryitem")
    inst:AddComponent("inspectable")
    inst:AddComponent("equippable")
    inst.components.equippable.equipslot = EQUIPSLOTS.HEAD
    inst:AddComponent("insulator")
    inst.components.insulator:SetInsulation(TUNING.INSULATION_MED)
    inst:AddComponent("waterproofer")
    inst.components.waterproofer:SetEffectiveness(TUNING.WATERPROOFNESS_SMALL)
    return inst
end
return Prefab("myhat", fn, assets)
```

- 自备上述 bank、build 与动画。本例只接组件和标签，未写佩戴符号覆盖，未运行。

## 常见陷阱与限制

- **误区：时髦的护目镜（goggleshat）能防沙尘暴。** 源码注释明确它"不做在眼睛上、仅为装饰"（[hats.lua#L2242-L2243](../../../raw/current/scripts/prefabs/hats.lua#L2242-L2243)）：它只有 dapperness 和 fueled，无 `goggles` 标签。**本页中**写 `goggles` 的是沙漠护目镜（deserthat）与星象护目镜；该标签并非本页独占——亮茄头盔（[hats.lua#L3879-L3882](../../../raw/current/scripts/prefabs/hats.lua#L3879-L3882)）与无面南瓜（[hats.lua#L6100-L6104](../../../raw/current/scripts/prefabs/hats.lua#L6100-L6104)）也会加，所以判断能不能防沙尘暴只认标签、不认"是不是护目镜"。
- **边界：冰帽的防水是 0%。** pristine 带 `waterproofer` 标签（优化用），但组件 `effectiveness = 0`（[hats.lua#L1660-L1669](../../../raw/current/scripts/prefabs/hats.lua#L1660-L1669)、[L1693-L1694](../../../raw/current/scripts/prefabs/hats.lua#L1693-L1694)），且装备潮湿阈值 49——"有 waterproofer 组件/标签"不等于有效防水。
- **边界：fueled USAGE 帽不能喂燃料物品。** 按缝补协议补给（`needssewing` 标签链，[fueled.lua#L5-L18](../../../raw/current/scripts/components/fueled.lua#L5-L18)）；矿工帽（CAVE）与鼹鼠帽（WORMLIGHT）是例外。蜘蛛帽／视界扩展器 `no_sewing` 连缝纫包也不收（[hats.lua#L4714](../../../raw/current/scripts/prefabs/hats.lua#L4714)、[L894](../../../raw/current/scripts/prefabs/hats.lua#L894)）。
- **作祟。** 骨架先设[小冷却](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)。花环、蘑菇帽等再调[组合函数](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235)仍只[抛射](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)，不掷概率或扣鲜度。
- **边界：保温值与理智值的单位不同。** insulator 保温是秒（一段 30 秒，冬帽 MED=120 秒）；dapperness 是理智/秒（冬帽 TINY≈10.7/天）；fueled 天数按 480 秒/天换算，别按 300 秒的 day_time 换算。
- **牛角帽。** 发情期主动索敌仍排除牛标签，未被骑乘的牛受击可触发 OnAttacked 反击链（[beefalo.lua#L360-L368](../../../raw/current/scripts/prefabs/beefalo.lua#L360-L368)）。
- **蜘蛛帽。** 有直接持有者和 leader 时，非蜘蛛语者撤伪装，向战斗蜘蛛建议攻击原主并解散。能否转火另判。蜘蛛语者仅清忠诚耗尽者，见[卸装分支](../../../raw/current/scripts/prefabs/hats.lua#L789-L821)。
- **蘑菇帽。** 背包内物品查背包自身的标签，角色的 spoiler 不递归。
- **蝙蝠帽。** 理智按 −100/day_time 计算，穿戴攻击和持续扣血的门槛不同。
- **边界：蚁狮帽不是「每格一块地皮」。** finiteuses 每完成一格必 −1；槽内地皮只在「直接铺」与「无底层时铺入」两支被消耗，还原底层那支不耗（[格子分支](../../../raw/current/scripts/components/autoterraformer.lua#L57-L104)）；槽空时只要 `CanTerraformAtPoint` 通过就能继续刮（无底层则置泥地）。耗尽自毁时容器物品全部掉地（[hats.lua#L2400-L2403](../../../raw/current/scripts/prefabs/hats.lua#L2400-L2403)）。
- **灌木丛帽。** 离开 hiding 后可重选，已有目标能否保留另查各 AI。
- **边界：睡帽离开睡袋无任何效果。** `good_sleep_aid` 的唯一消费端是 sleepingbaguser 的理智 tick ×1.3 与起身 `goodsleep` 标记（[sleepingbaguser.lua#L65](../../../raw/current/scripts/components/sleepingbaguser.lua#L65)、[L81-L85](../../../raw/current/scripts/components/sleepingbaguser.lua#L81-L85)）；兔年活动获取（卧兔装备）。
- **边界：帽注册名与官方名不能互推。** 兔耳罩=earmuffshat（Rabbit Earmuffs）、贝雷帽=walrushat（Tam o' Shanter）、冰帽=icehat（Ice Cube）、骨头头盔=skeletonhat（且带 armor）；名称键核验见[验证记录](#验证记录)。
- **边界：`waterproofer` 标签在 pristine 只为客户端动作过滤优化。** 实际防水由主模拟组件 `effectiveness` 决定；给帽追加防水时两处都要动（或只用组件，接受无 pristine 优化）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。环境组增至 34 顶、70 款皮肤。霜鳍帽自然与滑冰双耗，耗尽留帽，可冰修。小精灵帽默认只滑冰耗损，耗尽移除。蘑菇帽加速看直接持有者，蝙蝠帽加入布袋首池。仅静态核对，未实机测试。
- 历史基线 26474873。Steam build 27075228 定向核对 69 个皮肤注册和译名、三款新增帽的穿戴与声音条件。
- 历史皮肤核验（Steam build `26797476`，2026-11-29）逐名对照注册、宿主候选名单与共用换肤／穿戴回调，定向确认差异回调与字段。皮肤名逐键取 `STRINGS.SKIN_NAMES.<注册名>`，如[牛角帽](../../../raw/current/scripts/languages/chinese_s.po#L395160-L395187)和[冰帽](../../../raw/current/scripts/languages/chinese_s.po#L402150-L402157)。动画与声音资源未核查。
- 2026-11-07，steam-buildid:26335394。原审阅覆盖工厂、当时 32 顶帽的构造、29 条配方及表内消费端，含装备视觉、温湿度、伪装、地形、吸血与孢子。
- 27519578 静态复核 87 顶帽的分派，环境组 34 顶均无 armor。核两款滑冰帽的来源、使用和耗尽差异，以及 19 个宿主的 70 个皮肤键。
- 名称核验：`languages/chinese_s.po` 按 `STRINGS.NAMES.<KEY>` 逐键检索——[草帽](../../../raw/current/scripts/languages/chinese_s.po#L352895)、[兔耳罩](../../../raw/current/scripts/languages/chinese_s.po#L345185)、[冬帽](../../../raw/current/scripts/languages/chinese_s.po#L355010)、[猫帽](../../../raw/current/scripts/languages/chinese_s.po#L343435)、[贝雷帽](../../../raw/current/scripts/languages/chinese_s.po#L354510)、[牛角帽](../../../raw/current/scripts/languages/chinese_s.po#L342010)、[花环](../../../raw/current/scripts/languages/chinese_s.po#L345660)、[海花环](../../../raw/current/scripts/languages/chinese_s.po#L346960)、[西瓜帽](../../../raw/current/scripts/languages/chinese_s.po#L354610)、[冰帽](../../../raw/current/scripts/languages/chinese_s.po#L346835)、[雨帽](../../../raw/current/scripts/languages/chinese_s.po#L351270)、[眼球伞](../../../raw/current/scripts/languages/chinese_s.po#L345250)、[矿工帽](../../../raw/current/scripts/languages/chinese_s.po#L348230)、[鼹鼠帽](../../../raw/current/scripts/languages/chinese_s.po#L348305)、[沙漠护目镜](../../../raw/current/scripts/languages/chinese_s.po#L344865)、[时髦的护目镜](../../../raw/current/scripts/languages/chinese_s.po#L346100)、[星象护目镜](../../../raw/current/scripts/languages/chinese_s.po#L348495)、[睡帽](../../../raw/current/scripts/languages/chinese_s.po#L348925)、[灌木丛帽](../../../raw/current/scripts/languages/chinese_s.po#L342750)、[耕作先驱帽](../../../raw/current/scripts/languages/chinese_s.po#L349785)、[高级耕作先驱帽](../../../raw/current/scripts/languages/chinese_s.po#L349005)、[检查专用镜](../../../raw/current/scripts/languages/chinese_s.po#L346900)、[玫瑰色眼镜](../../../raw/current/scripts/languages/chinese_s.po#L351590)、[视界扩展器](../../../raw/current/scripts/languages/chinese_s.po#L351795)；补入 8 注册：[蜘蛛帽](../../../raw/current/scripts/languages/chinese_s.po#L352652)、[聪明的伪装](../../../raw/current/scripts/languages/chinese_s.po#L348117)、[刮地皮头盔](../../../raw/current/scripts/languages/chinese_s.po#L341427)、[蝙蝠帽](../../../raw/current/scripts/languages/chinese_s.po#L341937)、[红蘑菇帽](../../../raw/current/scripts/languages/chinese_s.po#L351357)、[绿蘑菇帽](../../../raw/current/scripts/languages/chinese_s.po#L346217)、[蓝蘑菇帽](../../../raw/current/scripts/languages/chinese_s.po#L342317)、[月亮蘑菇帽](../../../raw/current/scripts/languages/chinese_s.po#L348657)（四帽通用检查名 [蘑菇帽](../../../raw/current/scripts/languages/chinese_s.po#L348797)）。
- 2026-11-07 的补入项归本页，硬木帽与两顶 YOTH 帽归 [[reference/prefabs/hats-armor|防护与战斗帽族]]。
- 34 顶帽共用工厂，视觉、燃料、滑冰与伪装链需整体对照。
- 未覆盖孢子完整生命周期、蝙蝠战斗流程、睡帽全部来源及[名单](#物品皮肤与宿主)外的皮肤。
- 未运行游戏。

## 相关链接

- [[reference/prefabs/hats|帽子跟随层与帽灯特效族]]（hats.lua 内 13 个 FX＋1 个技术注册、矿工帽灯与检查专用镜信号层）
- [[reference/prefabs/hats-armor|防护与战斗帽族]]、[[reference/prefabs/hats-event|事件装扮与角色帽族]]（87 顶玩法帽的另两个分族页）
- [[reference/components/insulator|insulator 组件]]、[[reference/components/waterproofer|waterproofer 组件]]（保温／防水的通用消费端）
- [[reference/components/fueled|fueled 组件]]（fueltype、needssewing 与装备期消耗）
- [[reference/components/playervision|playervision 组件]]（夜视／护目／营养视野的统一入口）
- [[reference/components/equippable|equippable 组件]]（equipslot、dapperness、insulated、restrictedtag）
- [[reference/components/heater|heater 组件]]、[[reference/components/temperature|temperature 组件]]（降温帽的换热链）
- 返回 [[index/reference/prefabs/wearables-index|穿戴防具与饰品]]、[[index/reference/prefabs/index|原版 Prefab 索引]]
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 2 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-11）。
