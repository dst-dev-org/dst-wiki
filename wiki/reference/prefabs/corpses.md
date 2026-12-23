---
title: "遗体与伏击摆设（corpses）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "查生物与玩家遗体的生成、啃食、衰败、存档和伏击摆设，以及月裂隙虚影的捕获、附身与复苏。"
aliases: ["batcorpse","beargercorpse","beecorpse","beeguardcorpse","birdcorpse","bunnymancorpse","buzzardcorpse","catcooncorpse","chestercorpse","corpse_gestalt","deercorpse","dustmothcorpse","eyeofterror_minicorpse","eyeofterrorcorpse","frogcorpse","glommercorpse","gnarwailcorpse","grassgatorcorpse","grassgekkocorpse","houndcorpse","koalefantcorpse","koalefantcorpse_prop","krampuscorpse","lightcrabcorpse","lightninggoatcorpse","mermcorpse","mermkingcorpse","molebatcorpse","molecorpse","monkeycorpse","moosecorpse","mosquitocorpse","mosslingcorpse","ottercorpse","penguincorpse","perdcorpse","pigcorpse","playercorpse","polly_rogerscorpse","powder_monkeycorpse","prime_matecorpse","rabbitcorpse","rabbitkingcorpse","rabbitkingminion_bunnymancorpse","rockycorpse","sharkcorpse","slurtlecorpse","smallbirdcorpse","spatcorpse","spider_watercorpse","spidercorpse","squidcorpse","tallbirdcorpse","tentaclecorpse","walruscorpse","wargcorpse","遗体","尸体","尸体工厂","生物留尸","玩家遗体","考拉象尸体","考拉象伏击诱饵","尸体腐化","尸体月亮变异"]
tags: [prefab, lifecycle, loot, aura]
dst_build: "steam-buildid:27519578"
sources: ["brains/corpse_gestalt_brain.lua","components/birdspawner.lua","components/corpsepersistmanager.lua","components/entitytracker.lua","components/health.lua","components/hunter.lua","components/lunarthrall_plantspawner.lua","components/mutatedbuzzardcircler.lua","components/mutatedbuzzardmanager.lua","components/prophider.lua","components/timer.lua","componentutil.lua","entityscript.lua","languages/chinese_s.po","mainfunctions.lua","prefablist.lua","prefabs/bearger.lua","prefabs/bee.lua","prefabs/books.lua","prefabs/buzzard.lua","prefabs/corpse_gestalt.lua","prefabs/corpses.lua","prefabs/corpses_defs.lua","prefabs/eyeofterror.lua","prefabs/forest.lua","prefabs/player_common.lua","prefabs/player_common_extensions.lua","prefabs/rabbitking.lua","prefabs/spat.lua","prefabs/warg.lua","prefabs/world.lua","standardcomponents.lua","stategraphs/SGbat.lua","stategraphs/SGbearger.lua","stategraphs/SGbee.lua","stategraphs/SGbeeguard.lua","stategraphs/SGbird.lua","stategraphs/SGbunnyman.lua","stategraphs/SGbuzzard.lua","stategraphs/SGcatcoon.lua","stategraphs/SGchester.lua","stategraphs/SGdeer.lua","stategraphs/SGdustmoth.lua","stategraphs/SGeyeofterror.lua","stategraphs/SGeyeofterror_mini.lua","stategraphs/SGfrog.lua","stategraphs/SGglommer.lua","stategraphs/SGgnarwail.lua","stategraphs/SGgrassgator.lua","stategraphs/SGgrassgekko.lua","stategraphs/SGhound.lua","stategraphs/SGkoalefant.lua","stategraphs/SGkrampus.lua","stategraphs/SGlightcrab.lua","stategraphs/SGlightninggoat.lua","stategraphs/SGlunarthrall_plant_gestalt.lua","stategraphs/SGmerm.lua","stategraphs/SGmermking.lua","stategraphs/SGmole.lua","stategraphs/SGmolebat.lua","stategraphs/SGmonkey.lua","stategraphs/SGmoose.lua","stategraphs/SGmosquito.lua","stategraphs/SGmossling.lua","stategraphs/SGotter.lua","stategraphs/SGpenguin.lua","stategraphs/SGperd.lua","stategraphs/SGpig.lua","stategraphs/SGpolly_rogers.lua","stategraphs/SGpowdermonkey.lua","stategraphs/SGprimemate.lua","stategraphs/SGrabbit.lua","stategraphs/SGrabbitking.lua","stategraphs/SGrabbitking_bunnyman.lua","stategraphs/SGrocky.lua","stategraphs/SGshark.lua","stategraphs/SGslurtle.lua","stategraphs/SGsmallbird.lua","stategraphs/SGspat.lua","stategraphs/SGspider.lua","stategraphs/SGspider_water.lua","stategraphs/SGsquid.lua","stategraphs/SGtallbird.lua","stategraphs/SGtentacle.lua","stategraphs/SGwalrus.lua","stategraphs/SGwarg.lua","stategraphs/SGwilson.lua","stategraphs/commonstates.lua","stringutil.lua","tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 遗体与伏击摆设（corpses）

## 快速判断

- `corpses.lua` 构造两类世界实体。遗体可保存死者外观和待结战利品，按保留条件、啃食、燃烧和变异退场。考拉象摆设由伏击宿主放出，揭露后播放动画并移除。[两套工厂](../../../raw/current/scripts/prefabs/corpses.lua#L897-L905) · [揭露回调](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1456-L1460)
- 生物留尸要先有可用的 `corpse` 状态，再通过死亡初判和实际替换时的门禁。月雹落鸟、秃鹫飞影、狩猎和玩家死亡产物各有直接生成分支，见[实际生成入口](#实际生成入口)。[留尸判定](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [动画末段](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) · [替换复判](../../../raw/current/scripts/componentutil.lua#L1563-L1601)
- 调整通用行为时，先查[外观和显示名](#外观和显示名)、[生命周期](#生命周期)与[存读档](#存读档)。工厂把两端外观和实体标签放在 `SetPristine` 前，食肉量、状态图、计时与保留登记在主模拟。[端分界](../../../raw/current/scripts/prefabs/corpses.lua#L668-L688) · [主模拟组装](../../../raw/current/scripts/prefabs/corpses.lua#L721-L809)

## 注册与构造

`prefablist.lua` 加载 `corpses`。工厂把 `CORPSE_DEFS` 中的 `creature` 拼接 `corpse`（63 个），把 `CORPSE_PROP_DEFS` 的 `creature` 拼接 `corpse_prop`（1 个）。两张表都跳过 `data_only`；`corpses` 是加载名。主模拟遗体装各定义指定的状态图，公共初始化按 `is_corpse` 进入 `corpse_idle`。玩家公用图有专用的尸体闲置和受击状态。[加载](../../../raw/current/scripts/prefablist.lua#L319-L320) · [遗体拼名](../../../raw/current/scripts/prefabs/corpses.lua#L589) · [摆设拼名](../../../raw/current/scripts/prefabs/corpses.lua#L824) · [批量返回](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909) · [装图](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [公共初态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919) · [玩家遗体初态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27162-L27177)

### 条件留尸的生物注册

下表对照构造 `creature` 字段和活体图的换件入口。每项都使用下文的留尸门禁。显式选名可使多个活体形态共用一个遗体注册，外观仍取替换时的活体状态。注册覆盖以运行清单与实际构造行对账。

| 主注册 | 定义与活体图入口 |
|---|---|
| `batcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1182) · [SGbat](../../../raw/current/scripts/stategraphs/SGbat.lua#L1857) |
| `beargercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216) · [SGbearger](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2228) |
| `beecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L554) · [SGbee](../../../raw/current/scripts/stategraphs/SGbee.lua#L378) · 见下文的蜜蜂生成缺口 |
| `beeguardcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1196) · [SGbeeguard](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L376) |
| `bunnymancorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L846) · [SGbunnyman](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L585) |
| `catcooncorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L608) · [SGcatcoon](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L582) |
| `chestercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1327) · [SGchester](../../../raw/current/scripts/stategraphs/SGchester.lua#L649) |
| `deercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L632) · [SGdeer](../../../raw/current/scripts/stategraphs/SGdeer.lua#L693) |
| `dustmothcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1341) · [SGdustmoth](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L548) |
| `eyeofterrorcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1140) · [SGeyeofterror](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L1137) · 双子另设 `nocorpse`，见下文的留尸限制 |
| `eyeofterror_minicorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1210) · [SGeyeofterror_mini](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L282) |
| `frogcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L696) · [SGfrog](../../../raw/current/scripts/stategraphs/SGfrog.lua#L289) |
| `glommercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L717) · [SGglommer](../../../raw/current/scripts/stategraphs/SGglommer.lua#L264) |
| `gnarwailcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L731) · [SGgnarwail](../../../raw/current/scripts/stategraphs/SGgnarwail.lua#L882) |
| `grassgatorcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L745) · [SGgrassgator](../../../raw/current/scripts/stategraphs/SGgrassgator.lua#L603) |
| `grassgekkocorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L762) · [SGgrassgekko](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L350) |
| `houndcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L328) · [SGhound](../../../raw/current/scripts/stategraphs/SGhound.lua#L1080) |
| `krampuscorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1168) · [SGkrampus](../../../raw/current/scripts/stategraphs/SGkrampus.lua#L252) |
| `lightcrabcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L812) · [SGlightcrab](../../../raw/current/scripts/stategraphs/SGlightcrab.lua#L266) |
| `lightninggoatcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L829) · [SGlightninggoat](../../../raw/current/scripts/stategraphs/SGlightninggoat.lua#L305) |
| `mermcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L442) · [SGmerm](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1346) |
| `mermkingcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L885) · [SGmermking](../../../raw/current/scripts/stategraphs/SGmermking.lua#L217) |
| `molecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L907) · [SGmole](../../../raw/current/scripts/stategraphs/SGmole.lua#L678) |
| `molebatcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L925) · [SGmolebat](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L395) · 定义的搜索注释复用了 `molecorpse`，实际取 `molebat` |
| `monkeycorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1224) · [SGmonkey](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L254) |
| `moosecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L779) · [SGmoose](../../../raw/current/scripts/stategraphs/SGmoose.lua#L552) · [主模拟每 5 秒重抽名称](../../../raw/current/scripts/prefabs/corpses_defs.lua#L800-L807) |
| `mosquitocorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L959) · [SGmosquito](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L227) |
| `mosslingcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L590) · [SGmossling](../../../raw/current/scripts/stategraphs/SGmossling.lua#L486) |
| `ottercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L976) · [SGotter](../../../raw/current/scripts/stategraphs/SGotter.lua#L249) |
| `penguincorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L363) · [SGpenguin](../../../raw/current/scripts/stategraphs/SGpenguin.lua#L604) |
| `perdcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L992) · [SGperd](../../../raw/current/scripts/stategraphs/SGperd.lua#L254) |
| `pigcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L514) · [SGpig](../../../raw/current/scripts/stategraphs/SGpig.lua#L665) |
| `polly_rogerscorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1013) · [SGpolly_rogers](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L627) |
| `powder_monkeycorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L942) · [SGpowdermonkey](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L565) |
| `prime_matecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L536) · [SGprimemate](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L364) |
| `rabbitcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L654) · [SGrabbit](../../../raw/current/scripts/stategraphs/SGrabbit.lua#L320) |
| `rabbitkingcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L678) · [SGrabbitking](../../../raw/current/scripts/stategraphs/SGrabbitking.lua#L847) |
| `rabbitkingminion_bunnymancorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L868) · [SGrabbitking_bunnyman](../../../raw/current/scripts/stategraphs/SGrabbitking_bunnyman.lua#L316) · [活体图显式选名](../../../raw/current/scripts/prefabs/rabbitking.lua#L487)，遗体装 `SGbunnyman` |
| `rockycorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1237) · [SGrocky](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1512) |
| `sharkcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1263) · [SGshark](../../../raw/current/scripts/stategraphs/SGshark.lua#L673) |
| `slurtlecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1030) · [SGslurtle](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L430) |
| `smallbirdcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1275) · [SGsmallbird](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L320) |
| `spatcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1047) · [SGspat](../../../raw/current/scripts/stategraphs/SGspat.lua#L278) |
| `spidercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L391) · [SGspider](../../../raw/current/scripts/stategraphs/SGspider.lua#L710) |
| `spider_watercorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L416) · [SGspider_water](../../../raw/current/scripts/stategraphs/SGspider_water.lua#L565) |
| `squidcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1064) · [SGsquid](../../../raw/current/scripts/stategraphs/SGsquid.lua#L1125) |
| `tallbirdcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L572) · [SGtallbird](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L411) |
| `tentaclecorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1289) · [SGtentacle](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L236) |
| `walruscorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1300) · [SGwalrus](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L269) |
| `wargcorpse` | [数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L195) · [SGwarg](../../../raw/current/scripts/stategraphs/SGwarg.lua#L1284) |

### 有直接生成入口的遗体和摆设

| 主注册 | 构造定义 | 生成入口 |
|---|---|---|
| `birdcorpse` | [鸟](../../../raw/current/scripts/prefabs/corpses_defs.lua#L237-L259) | 月雹、鸟类图条件留尸，见[落鸟与秃鹫飞影](#落鸟与秃鹫飞影) |
| `buzzardcorpse` | [秃鹫](../../../raw/current/scripts/prefabs/corpses_defs.lua#L289-L304) | 飞影落尸、秃鹫图条件留尸，见[落鸟与秃鹫飞影](#落鸟与秃鹫飞影) |
| `koalefantcorpse` | [考拉象遗体](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1355-L1370) | 普通座狼狩猎成功分支、考拉象图条件留尸，见[狩猎里的遗体和伏击摆设](#狩猎里的遗体和伏击摆设) |
| `koalefantcorpse_prop` | [伏击摆设](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1448-L1460) | 普通座狼和钢羊的伏击分支，见[狩猎里的遗体和伏击摆设](#狩猎里的遗体和伏击摆设) |
| `playercorpse` | [玩家遗体](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1375-L1413) | 死亡产物分流，见[玩家遗体与骷髅](#玩家遗体与骷髅) |

### 已有首领入口

| 遗体注册 | 首领页的留尸说明 |
|---|---|
| `antlioncorpse` | [[reference/prefabs/antlion#战斗退战与死亡结算|战斗、退战与死亡结算]] |
| `beequeencorpse` | [[reference/prefabs/beequeen#死亡结算与蜂窝再生|死亡结算与蜂窝再生]] |
| `deerclopscorpse` | [[reference/prefabs/deerclops#季节袭击与裂隙突变|季节袭击与裂隙突变]] |
| `dragonflycorpse` | [[reference/prefabs/dragonfly#倒地补鳞与死亡掉落|倒地补鳞与死亡掉落]] |
| `klauscorpse` | [[reference/prefabs/klaus#死亡与结算|死亡与结算]] |
| `malbatrosscorpse` | [[reference/prefabs/malbatross#死亡羽毛与留尸|死亡、羽毛与留尸]] |
| `minotaurcorpse` | [[reference/prefabs/minotaur#死亡掉落留尸与奖励箱|死亡掉落、留尸与奖励箱]] |
| `spiderqueencorpse` | [[reference/prefabs/spiderqueen#死亡留尸与月亮变异|死亡、留尸与月亮变异]] |
| `toadstoolcorpse` | [[reference/prefabs/toadstool#战斗产物与死亡结算|战斗产物与死亡结算]] |

## 实际生成入口

### 生物死亡时的条件替换

1. `CanEntityBecomeCorpse` 先要求活体图含 `corpse` 且 `sg.mem.nocorpse` 未设；随后按强制留尸、燃烧否决、世界保留器、裂隙前突变、月裂隙突变的顺序判定。两类月变还各自检查状态图、开关和环境，并缓存运气结果。裂隙前分支挡两栖实体当前入水，`forcemutate` 位于该检查之后；月裂隙分支在世界有 `riftspawner` 时要求月亮传送门激活，并挡海上和燃烧。[宿主状态门](../../../raw/current/scripts/componentutil.lua#L1472-L1487) · [两类月变](../../../raw/current/scripts/componentutil.lua#L1505-L1543) · [留尸顺序](../../../raw/current/scripts/componentutil.lua#L1546-L1561)
2. 世界挂 `corpsepersistmanager`，地表挂的 `mutatedbuzzardmanager` 注册保留函数。普通保留器登记数达到 200 时会拒绝这条留尸资格，强制或月变分支另判。秃鹫函数排除海上、秃鹫和带 `insect` 且属小型的实体，随后查该迁徙节点是否有变异秃鹫种群或附近是否有受追踪的实体／飞影。蜜蜂同时带 `insect`、`smallcreature` 时会在普通死亡初判被这一来源排除。[世界装配](../../../raw/current/scripts/prefabs/world.lua#L594-L606) · [地表装配](../../../raw/current/scripts/prefabs/forest.lua#L744-L748) · [资格与容量](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97) · [秃鹫保留源](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L409)
3. `health` 在致死时记 `is_corpsing`。活体调用 `DropDeathLoot` 时按该字段决定暂存清单或立即落物。正常动画结束后，接了通用死亡回调的图按 `is_corpsing` 决定是否进 `corpse`。若初判留尸、且未走 `health` 的自动淡出分支，休眠可立即进 `corpse` 并同步触发替换，发生在掉落帧之前时可能没有清单可移交。进入 `corpse` 后可响应同步 `forcecorpsereplace`，常规替换安排在该状态的第 1 帧。判定失败的公共分支安排侵蚀；已暂存清单在此分支没有补掉落。[死亡与休眠](../../../raw/current/scripts/components/health.lua#L561-L610) · [掉落清单](../../../raw/current/scripts/entityscript.lua#L2189-L2206) · [动画回调](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) · [替换与失败分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585)
4. 公共图先取显式目标，否则用 **状态图名**拼 `corpse`，再由 `TryEntityToCorpse` 重判。成功才生成实体，复制世界坐标、朝向、Transform 尺寸和当前 bank／build，接管已有死亡清单、可选 `SaveCorpseData` 结果及 `nolunarmutate`，按存活前的可燃组件情况处理可燃性，随后优先接月裂隙附身或接裂隙前倒计时，最后移除活体实体。公共 `corpse` 态同时支持死亡动画读档恢复和宿主的创建后回调。[目标名与回调](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2549) · [死亡读档](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L379) · [替换与转交](../../../raw/current/scripts/componentutil.lua#L1563-L1601)

### 落鸟与秃鹫飞影

- `birdspawner` 在月雹时切到围绕玩家落鸟遗体，另有定时的批次落鸟，以及鸟书在月雹期间也调用该组件的落遗体接口。达到附近的 `birdcorpse` 数量上限或找不到点时该次可空返。生成成功后进 `corpse_fall`，按当地鸟种选择 build；海鹦另改 bank 并设 `nolunarmutate`。不同入口随后可设淡出、裂隙前突变或 Gestalt 计时；海鹦在两种变异定时入口会改为同长度的淡出计时。普通鸟死亡也能经 `SGbird` 的公共状态条件留尸。[数量、落点与调度](../../../raw/current/scripts/components/birdspawner.lua#L125-L151) · [月雹切换](../../../raw/current/scripts/components/birdspawner.lua#L168-L169) · [批次分流](../../../raw/current/scripts/components/birdspawner.lua#L272-L303) · [落鸟与外观](../../../raw/current/scripts/components/birdspawner.lua#L495-L515) · [鸟书](../../../raw/current/scripts/prefabs/books.lua#L295-L308) · [读书调用接口](../../../raw/current/scripts/components/birdspawner.lua#L605-L607) · [海鹦两种计时](../../../raw/current/scripts/prefabs/corpses.lua#L286-L299) · [鸟死亡与图接线](../../../raw/current/scripts/stategraphs/SGbird.lua#L134) [目标注册](../../../raw/current/scripts/stategraphs/SGbird.lua#L896)
- 变异秃鹫管理器移除一只种群成员时，可用现有飞影、或先为当前节点的玩家生成飞影，再调用 `DropBuzzard`。该组件从空中生成 `buzzardcorpse`，进 `corpse_fall`、设 10–15 秒淡出计时，有对应秃鹫则复制其 build 并把旧实体从种群移除。活体死亡的两个分支还需区分。普通秃鹫会被地表秃鹫保留源排除，但普通活体构造启用了月裂隙变异入口。变异秃鹫自身标记 `nocorpse`，上述由飞影落尸是独立入口。[管理器调度](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L488-L494) · [管理器分支](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L148-L162) · [普通活体变异开关](../../../raw/current/scripts/prefabs/buzzard.lua#L158) · [变异秃鹫](../../../raw/current/scripts/prefabs/buzzard.lua#L509) · [飞影落尸](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L229-L254) · [死亡回调](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L567) · [条件留尸状态](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L1124)

### 狩猎里的遗体和伏击摆设

- 猎踪结算发 `spawnedforhunt`。普通座狼收到 `HUNT_ACTIONS.SUCCESS` 会在原处直生 `koalefantcorpse` 并设半日淡出计时，冬季用冬象 build；考拉象本体另有公共 `corpse` 换件路径。座狼的分数缩放分支检查 `SetMeatPct`，当前原版遗体装的是 `SetMeatPercent`，所以这个分支在原版该宿主上不设肉量。狩猎回调先模拟洒落考拉象肉，再按行动分支生成对应现场。[狩猎事件](../../../raw/current/scripts/components/hunter.lua#L408-L435) · [直生与分数分支](../../../raw/current/scripts/prefabs/warg.lua#L358-L401) · [半日配置](../../../raw/current/scripts/tuning.lua#L7982) · [实际方法](../../../raw/current/scripts/prefabs/corpses.lua#L721-L731) · [考拉象死亡回调](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L158) · [考拉象图接线](../../../raw/current/scripts/stategraphs/SGkoalefant.lua#L200)
- 普通座狼和钢羊走 `HUNT_ACTIONS.PROP` 时各自用 `prophider` 生成 `koalefantcorpse_prop`，冬季也改 build。摆设工厂建联网外观和影子，挂 `deadcreature`、检视和负理智光环，`propreveal` 后禁止点击、播 `carcass_fake` 并在 `animover` 删除。宿主进入藏匿时让摆设 `persists = false`，宿主读档从 `hiding`／旧 `hidetime` 与 `counter` 重新生成摆设。[座狼造摆设](../../../raw/current/scripts/prefabs/warg.lua#L348-L355) · [座狼装配](../../../raw/current/scripts/prefabs/warg.lua#L1020-L1026) · [钢羊造摆设](../../../raw/current/scripts/prefabs/spat.lua#L170-L197) · [工厂](../../../raw/current/scripts/prefabs/corpses.lua#L832-L892) · [揭露](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1456-L1460) · [宿主隐藏](../../../raw/current/scripts/components/prophider.lua#L78-L110) · [解除和读档](../../../raw/current/scripts/components/prophider.lua#L114-L154)

### 玩家遗体与骷髅

转幽灵且死亡回调要求有遗骸，或永久死亡移除玩家且要求生成遗骸时，先经 `SpawnDeathProduct`。WX-78 有待交还的备用机体时这一函数提前处理备用机体并返回。其余情形通过留尸门禁就生成独立 `playercorpse`，复制朝向、尺寸、bank 与角色皮肤，传入死因和头像。未通过时按 `HasPlayerSkeletons` 选角色骷髅或玩家矮坟。玩家工厂在不支持骷髅时设 `sg.mem.nocorpse`；`revivablecorpse` 分支处理留在场上的原玩家实体，走该模式的复活流程。[玩家工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2884) · [死亡产物及移除调用](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L104-L152) · [转幽灵调用](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L673-L699) · [玩家自身留在场上](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L773-L793) · [复活处理](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L434-L479)

`playercorpse` 两端挂 `playeravatardata` 并同步 `displaynameoverride`，主模拟另装非玩家 `skinner`。死因检视读角色、玩家名、击杀者／死因与用户标识。若死者的 `fire_damage_scale` 为 0，工厂调用方设 `no_destroy_on_burn`。走通用侵蚀时，玩家专用回调在原位播 `die_fx`，依骷髅开关与记录的 `skeleton_prefab` 生成 [[reference/prefabs/world-skeletons#玩家骷髅|玩家骷髅]] 或玩家矮坟，转交头像和死因后移除自身。烧毁回调走另一套退场逻辑。[死因和头像接口](../../../raw/current/scripts/prefabs/corpses_defs.lua#L131-L165) · [玩家装配](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1388-L1413) · [取防火标志](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L127-L132) · [通用侵蚀回调](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172) · [烧毁和熄灭回调](../../../raw/current/scripts/prefabs/corpses.lua#L38-L52)

## 外观和显示名

- 普通遗体先用定义的 bank、build、朝向数、尺寸，到实际替换时才用当前活体 bank／build／尺寸覆盖。可用 `SetAltBuild`、`SetAltBank` 改动画状态；遗体显示名依次从当前 build 的 `BUILDS_TO_NAMES` 映射、`displaynameoverride`、`nameoverride`、`creature` 取首个有值的名称键，再查 `STRINGS.NAMES`。同一个猎犬遗体能随 build 显示猎犬、火焰猎犬、寒冰猎犬或青年座狼。简中 PO 的独立 `STRINGS.NAMES.<注册名>` 键与运行时选用的宿主名键应分开查。[默认外观](../../../raw/current/scripts/prefabs/corpses.lua#L635-L655) · [替换覆盖](../../../raw/current/scripts/componentutil.lua#L1567-L1577) · [外观方法](../../../raw/current/scripts/prefabs/corpses.lua#L78-L83) · [显示名优先级](../../../raw/current/scripts/prefabs/corpses.lua#L60-L62) · [猎犬映射](../../../raw/current/scripts/prefabs/corpses_defs.lua#L32-L38) · [猎犬](../../../raw/current/scripts/languages/chinese_s.po#L346745-L346747) · [火焰猎犬](../../../raw/current/scripts/languages/chinese_s.po#L345540-L345542) · [寒冰猎犬](../../../raw/current/scripts/languages/chinese_s.po#L346840-L346842) · [青年座狼](../../../raw/current/scripts/languages/chinese_s.po#L354561-L354562)
- 考拉象真遗体的定义同时含 `nameoverride` 和 `displaynameoverride`。普通遗体工厂只把前者写入实例，真遗体取 `KOALEFANT_CARCASS`，显示「考拉象尸体」。摆设工厂把定义中的两个键都写入实例，显示名优先取 `displaynameoverride` 对应的 `KOALEFANT_SUMMER`，显示「考拉象」，检视仍取 `KOALEFANT_CARCASS`。普通遗体缺省检视可回退 `GENERIC_CORPSE`，另有 `BURNING`／`REVIVING` 状态。以上映射与注册名、动画 build 分开核验。[真遗体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1355-L1360) · [摆设两种覆盖键](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1448-L1453) · [真遗体赋值](../../../raw/current/scripts/prefabs/corpses.lua#L671-L676) · [摆设读取](../../../raw/current/scripts/prefabs/corpses.lua#L819-L824) · [摆设赋值](../../../raw/current/scripts/prefabs/corpses.lua#L864-L867) · [检视取键](../../../raw/current/scripts/stringutil.lua#L364-L376) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L347190-L347197) · [通用检视接线](../../../raw/current/scripts/prefabs/corpses.lua#L599-L605) · [状态](../../../raw/current/scripts/prefabs/corpses.lua#L54-L57)

## 关联机制导航

| 类型／对象 | 接线与适用范围 | 源码入口 |
|---|---|---|
| [[reference/components/inspectable]]、[[reference/components/sanityaura]] | 两工厂在主模拟挂载。可按定义改光环强度或函数，鱼人遗体对 `playermerm` 观察者用更强负光环 | [遗体装配](../../../raw/current/scripts/prefabs/corpses.lua#L734-L742) · [摆设装配](../../../raw/current/scripts/prefabs/corpses.lua#L875-L879) · [鱼人光环](../../../raw/current/scripts/prefabs/corpses_defs.lua#L459-L465) |
| [[reference/components/lootdropper]]、[[reference/components/burnable]]／[[reference/components/propagator]]、[[reference/components/hauntable]] | 普通遗体装掉落、按定义选可燃 helper，并接作祟 helper。掉落的冬宴名覆盖用 `creature` | [掉落和燃烧接线](../../../raw/current/scripts/prefabs/corpses.lua#L744-L755) · [作祟挂载](../../../raw/current/scripts/prefabs/corpses.lua#L800-L802) · [标准燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L327) |
| [[reference/components/timer]]、[[reference/components/entitytracker]]、[[reference/components/savedscale]]、[[reference/components/corpsepersistmanager]] | 普通遗体主模拟用组件恢复时间、关联实体和尺寸；建好后通过 `ms_registercorpse` 通知世界，世界监听移除并注销 | [组件与通知](../../../raw/current/scripts/prefabs/corpses.lua#L747-L809) · [登记与注销](../../../raw/current/scripts/components/corpsepersistmanager.lua#L35-L54) |
| `corpse_gestalt` | [遗体附身虚影](#遗体附身虚影)负责赶往遗体并请求启动月裂隙复苏，有独立注册 | [派发](../../../raw/current/scripts/prefabs/corpses.lua#L325-L338) · [虚影注册](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L133) |
| [[reference/components/prophider]] | 藏匿由宿主管理，主模拟摆设只接揭露；可给不同伏击宿主同一摆设构造 | [隐藏与重建](../../../raw/current/scripts/components/prophider.lua#L78-L107) · [摆设回调](../../../raw/current/scripts/prefabs/corpses.lua#L875-L887) |

## 生命周期

- **保留和自然退场。** 保留器周期更新登记尸体的来源，失去来源时安排下一轮检查。无保留源、无正在或等待开始的变异、无追踪的虚影／生成虚影计时、未侵蚀且未燃烧才自然侵蚀。`StartFadeTimer` 加一项保留源，计时完成时删去该项，尚有别的来源时可继续保留。侵蚀先撤可燃组件、禁点、结算清单、撤 `creaturecorpse` 并停存档，再走专用回调或延时淡出。考拉象真遗体将该延时设为 10 秒。[来源更新](../../../raw/current/scripts/components/corpsepersistmanager.lua#L103-L128) · [计时](../../../raw/current/scripts/prefabs/corpses.lua#L281-L284) · [计时结算](../../../raw/current/scripts/prefabs/corpses.lua#L359-L368) · [侵蚀前置](../../../raw/current/scripts/prefabs/corpses.lua#L402-L434) · [侵蚀动作](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172) · [考拉象延时](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1369-L1371)
- **啃食与掉落。** 普通遗体从三档满肉开始。每档按战斗尺寸取 2／6／14／33 单位（tiny／small／med／large），`chomped` 默认减 1，秃鹫入口可传 1.5。归零立即走侵蚀，自然退场的保留门禁和啃空触发是两个入口。`DropCorpseLoot` 提交清单时，从损耗第二档起才加工：原始列表超过一件时先替换和归组，再对每种按剩余比例向上取整、至少留一件；单件按剩余比例掷保留。多件分支能把 `bearger_fur` 换成基础 30 个 `furtuft` 再按比例算，实际落物时会按肉量调整耐久／新鲜度／燃料等其一。提交后清空缓存。缓存来自死亡转交或显式写入，直生遗体可没有它。[肉档和啃食](../../../raw/current/scripts/prefabs/corpses.lua#L176-L215) · [尺寸配置](../../../raw/current/scripts/tuning.lua#L9131-L9137) · [秃鹫啃食](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L808-L818) · [掉落加工与结算](../../../raw/current/scripts/prefabs/corpses.lua#L449-L513) · [掉落覆盖](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1471)
- **点火和熄火。** 点火会解除虚影目标并停止裂隙前复苏计时；烧尽走标准焦化淡出，并提交缓存。通常熄灭也会调用退场和结算。突变中、秃鹫专用熄火标志或 `no_destroy_on_burn` 会跳过普通熄火退场；`no_destroy_on_burn` 也跳过烧尽销毁。秃鹫在熄火调用前后临时设 `_skip_extinguish_fade`，再送 `chomped`。有效近邻遗体当前未走裂隙前复苏或变异时才啃，啃后若达到第二档且符合非 Gestalt 变异资格会另起短计时，实际复苏仍检查 `persists`。[点火和熄火](../../../raw/current/scripts/prefabs/corpses.lua#L29-L52) · [标准淡出](../../../raw/current/scripts/standardcomponents.lua#L132-L154) · [秃鹫熄火与触发复苏](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L802-L823) · [复苏检查](../../../raw/current/scripts/prefabs/corpses.lua#L269-L276)
- **月亮变异。** 裂隙前用 `revive_timer`（默认 4 秒另加最多 1 秒随机量）；裂隙附身可直接放虚影，落鸟等调用方也可用 `spawn_gestalt` 推迟生成。通用变异入口检查遗体仍可持久化。清醒时停用燃烧回调并进入相应 SG，普通附身先走前摇，附身读档从变异正段继续。虚影已追踪时遗体休眠会安排延时处理，唤醒会取消。秃鹫遗体的[休眠换件覆盖](#遗体附身虚影)直接替换实体，并可登记迁徙。走 `SetGestaltCorpse` 时，`epiccorpse` 和 `wargcorpse` 在实际换件前就当场结清已有清单。普通保留分支不必产生变异。[派虚影及结算](../../../raw/current/scripts/prefabs/corpses.lua#L302-L381) · [开场及同步分支](../../../raw/current/scripts/prefabs/corpses.lua#L237-L279) · [默认计时](../../../raw/current/scripts/tuning.lua#L9056-L9057) · [秃鹫覆盖](../../../raw/current/scripts/prefabs/corpses_defs.lua#L307-L317) · [前摇与换件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2754-L2821)
  - **变异换件的战利品与额外数据。** 清醒路线走到 SG 的生成步骤时，若新实体提供 `LoadCorpseData` 就以旧遗体为参数调用，再结算遗体当前缓存。若启动变异时实体已休眠，裂隙前与月裂隙路线直接 `ReplacePrefab`，按原位置生成新实体随即移除旧遗体，跳过这两项处理。秃鹫的休眠覆盖也调用 `ReplacePrefab`。例如普通乌鸦正常执行死亡进态、生成清单并转交给 `birdcorpse` 后，若月变走休眠直接换件，尚存的清单会随旧遗体移除。[鸟死亡进态](../../../raw/current/scripts/stategraphs/SGbird.lua#L122-L134) · [清单暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [转交](../../../raw/current/scripts/componentutil.lua#L1567-L1585) · [鸟的两种月变](../../../raw/current/scripts/prefabs/corpses_defs.lua#L262-L279) · [清醒裂隙前结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L2676-L2701) · [清醒附身结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L2804-L2819) · [月裂隙直换](../../../raw/current/scripts/prefabs/corpses.lua#L248-L254) · [裂隙前直换](../../../raw/current/scripts/prefabs/corpses.lua#L269-L276) · [直接换件实现](../../../raw/current/scripts/mainfunctions.lua#L439-L447)

### 遗体附身虚影

`corpse_gestalt`（遗体附身虚影）由单独文件注册。走月裂隙遗体分支时，普通死亡换件直接调用 `SetGestaltCorpse`，月雹落鸟可用 `StartGestaltTimer` 延迟，海鹦 build 改排淡出。派发时仍检查遗体有无燃烧，成功后互相登记为追踪对象，虚影随机朝向进入 `spawn`。虚影只检查首个月亮裂隙，有玩家在其镜头范围内才从该裂隙出发；否则尝试从遗体周围相距 30 的可行位置出发，找不到时用遗体位置。[清单和注册](../../../raw/current/scripts/prefablist.lua#L319-L320) · [虚影工厂](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L12-L62) · [注册](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L133) · [死亡换件分流](../../../raw/current/scripts/componentutil.lua#L1593-L1601) · [月雹](../../../raw/current/scripts/components/birdspawner.lua#L271-L285) · [计时与派发](../../../raw/current/scripts/prefabs/corpses.lua#L286-L292) · [燃烧门禁与互追踪](../../../raw/current/scripts/prefabs/corpses.lua#L325-L338)

- **赶路与捕获。** 虚影的行为树在闲置时先尝试机体附身节点，再沿位置追踪遗体。距离遗体在 8 内就朝遗体本身移动，在 1 内贴到遗体位置并进 `infest_corpse`。丢失遗体时，走到玩家看不见处便移除。虚影配置为带位面标记的二级[[reference/prefabs/gestalt-cage|幻灵捕获机]]目标，生成态期间关闭捕获，离开时恢复。成功捕获直接移除虚影，遗体通过 `entitytracker` 收到移除事件后失去追踪。遗体点燃会让虚影忘记目标；已进入附身态时，状态图在进态已另存遗体引用，后续仍以该引用是否有效为准。[追踪与行为优先级](../../../raw/current/scripts/brains/corpse_gestalt_brain.lua#L22-L90) · [捕获等级和回调](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L117-L128) · [出场捕获窗口](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L53-L72) · [移除追踪](../../../raw/current/scripts/components/entitytracker.lua#L20-L36) · [点燃忘记](../../../raw/current/scripts/prefabs/corpses.lua#L29-L36) · [进态缓存与使用](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L122-L160)
- **附身与清理。** `infest_corpse` 第 19 帧关闭捕获并停存档；遗体引用有效时调用 `StartLunarRiftMutation`，虚影在动画结束移除。通用 `StartLunarRiftMutation` 在非读档时先发 `ms_gestalt_possession`，再检查遗体仍可持久化；植物生成器收到首领遗体或座狼遗体时调用 `RemoveWave`。休眠任务执行时，须仍追踪虚影或仍有 `spawn_gestalt` 计时才会派发变异，否则移除遗体。普通分支调用通用入口，再移除仍被追踪的虚影。秃鹫覆盖直接调用 `ReplacePrefab`，绕过通用事件与持久化检查，有迁徙管理器时登记新实体，并移除仍被追踪的虚影。遗体醒来会取消待执行任务。座狼的换件结果与已结战利品见[[reference/prefabs/mutatedwarg#从座狼尸体附身|从座狼尸体附身]]。[附身派发与退场](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L146-L163) · [遗体复苏门禁](../../../raw/current/scripts/prefabs/corpses.lua#L243-L267) · [事件消费者](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L230-L250) · [休眠任务和取消](../../../raw/current/scripts/prefabs/corpses.lua#L302-L356) · [秃鹫覆盖](../../../raw/current/scripts/prefabs/corpses_defs.lua#L307-L318)

## 存读档

- 普通遗体保存当前 bank／build、可选的损耗肉量（四舍五入到 0.1）、掉落缓存、`corpsedata`、三个行为标记，以及变异正进行的状态。读档把 `nolunarmutate` 恢复到状态图记忆，挡下裂隙前和月裂隙的资格检查。恢复 `no_destroy_on_burn` 后，遗体跳过烧尽和普通熄火触发的销毁。`noburn` 则在读档时撤掉 `burnable` 组件。读取先兼容旧 `build`／`bank`，再以 `build_hash`／`bank_hash` 覆盖；肉量夹在 0 与满量之间，按保存状态或旧 `ready` 恢复变异。定义自带 `OnSave`／`OnLoad` 时先走定义自己的函数再走通用函数。[保存与恢复](../../../raw/current/scripts/prefabs/corpses.lua#L86-L144) · [月变资格](../../../raw/current/scripts/componentutil.lua#L1477-L1486) · [烧尽和熄火](../../../raw/current/scripts/prefabs/corpses.lua#L38-L51) · [回调顺序](../../../raw/current/scripts/prefabs/corpses.lua#L607-L615)
- `timer` 存剩余时间，引用对象由 `entitytracker` 的组件后置回调按 GUID 恢复。遗体自己的 `OnLoadPostPass` 先执行变体回调，再见仍有 `erode_timer` 时重加对应保留源；猎犬变体用此阶段重新接上跟踪到的座狼。摆设工厂也接共用外观存读函数，但原版伏击宿主设摆设不存档，按其自身隐藏记录重建。[计时保存与恢复](../../../raw/current/scripts/components/timer.lua#L122-L142) · [引用恢复](../../../raw/current/scripts/components/entitytracker.lua#L55-L64) · [后置读取顺序](../../../raw/current/scripts/entityscript.lua#L1972-L1983) · [遗体后置恢复](../../../raw/current/scripts/prefabs/corpses.lua#L147-L154) · [猎犬后置回调](../../../raw/current/scripts/prefabs/corpses_defs.lua#L348-L353) · [摆设回调](../../../raw/current/scripts/prefabs/corpses.lua#L885-L887) · [宿主重建](../../../raw/current/scripts/components/prophider.lua#L101-L106) [隐藏记录](../../../raw/current/scripts/components/prophider.lua#L143-L154)
- 玩家变体另外存角色、玩家名、用户标识、死因／击杀者及目标骷髅。专用读取须有 `char` 且有死因或击杀者才恢复这些字段和显示键；随后通用读取仍执行。[玩家保存字段和读取门禁](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1416-L1440) · [读档包装](../../../raw/current/scripts/prefabs/corpses.lua#L612-L615)

## 常见陷阱与限制

- `beecorpse` 有工厂注册与 `SGbee` 换件接线。普通蜜蜂的 `insect`＋`smallcreature` 会被地表秃鹫保留源挡下，`SGbee` 也仅接普通遗体状态。定向查本快照 `scripts/**/*.lua` 的 `beecorpse` 字面消费者、`forcecorpse` 赋值及世界保留来源后，尚未确认原版有其他能让蜜蜂通过门禁的生成入口。[注册配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L554-L567) · [蜜蜂标签](../../../raw/current/scripts/prefabs/bee.lua#L155-L156) · [状态接线](../../../raw/current/scripts/stategraphs/SGbee.lua#L378) · [保留排除](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L389)
- 具体形态可主动关闭留尸。例如装甲熊獾和恐怖之眼的双子变体设 `sg.mem.nocorpse`。看到同图装了尸体状态时，仍需检查实际活体工厂的标记和死亡处理。[装甲熊獾](../../../raw/current/scripts/prefabs/bearger.lua#L814) · [双子变体](../../../raw/current/scripts/prefabs/eyeofterror.lua#L606-L608) [另一变体](../../../raw/current/scripts/prefabs/eyeofterror.lua#L679-L681) · [通用检查](../../../raw/current/scripts/componentutil.lua#L1472-L1475)
- 换件时转交的是已生成的掉落清单，离屏早切和留尸复判失败都可能改变实际掉落。按活体记录的死亡帧和遗体实际清理入口核对。[公共死亡帧](../../../raw/current/scripts/stategraphs/commonstates.lua#L1455-L1466) · [休眠同步](../../../raw/current/scripts/components/health.lua#L561-L564) · [复判与交接](../../../raw/current/scripts/componentutil.lua#L1563-L1585)

## 验证记录

- 按 Steam build 26797476 核对遗体附身虚影的派发、追踪、捕获、变异与退场。与 26474873 对照确认既有 Lua 证据和引用译名沿用，生物条件换件、直接生成、外观、战利品与读档依旧可在同页追踪。
- 未逐个演算活体变体的实际死亡时序、资源包内每种动画、角色专属联动和世界调度的全部事件。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
