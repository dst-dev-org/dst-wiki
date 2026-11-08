---
title: "冬宴挂饰（winter_ornament_plain／fancy／light／boss／festivalevents 全族）"
created: "2026-11-12"
updated: "2026-11-15"
type: prefab
size_class: standard
summary: "冬宴（Winter's Feast）挂饰族 70 个注册：普通/精美/灯饰/节日活动/Boss 五档共用 MakeOrnament 工厂，全族可塞冬季盛宴树 8 格容器挂树；灯饰带 160 天燃料的闪烁灯珠、可当蘑菇灯/灯笼电池，Boss 挂饰在活动期按 WINTERS_FEAST_TREE_DECOR_LOOT 表随对应 Boss（及个别钩子）发放，普通档另有野怪通用掷点。"
aliases: ["winter_ornament_plain", "winter_ornament_fancy", "winter_ornament_light", "winter_ornament_boss", "winter_ornament_festivalevents", "winter_ornament_plain1", "winter_ornament_plain2", "winter_ornament_plain3", "winter_ornament_plain4", "winter_ornament_plain5", "winter_ornament_plain6", "winter_ornament_plain7", "winter_ornament_plain8", "winter_ornament_plain9", "winter_ornament_plain10", "winter_ornament_plain11", "winter_ornament_plain12", "winter_ornament_fancy1", "winter_ornament_fancy2", "winter_ornament_fancy3", "winter_ornament_fancy4", "winter_ornament_fancy5", "winter_ornament_fancy6", "winter_ornament_fancy7", "winter_ornament_fancy8", "winter_ornament_light1", "winter_ornament_light2", "winter_ornament_light3", "winter_ornament_light4", "winter_ornament_light5", "winter_ornament_light6", "winter_ornament_light7", "winter_ornament_light8", "winter_ornament_festivalevents1", "winter_ornament_festivalevents2", "winter_ornament_festivalevents3", "winter_ornament_festivalevents4", "winter_ornament_festivalevents5", "winter_ornament_boss_deerclops", "winter_ornament_boss_hermithouse", "winter_ornament_boss_pearl", "winter_ornament_shadowthralls", "winter_ornament_boss_antlion", "winter_ornament_boss_bearger", "winter_ornament_boss_beequeen", "winter_ornament_boss_dragonfly", "winter_ornament_boss_fuelweaver", "winter_ornament_boss_klaus", "winter_ornament_boss_krampus", "winter_ornament_boss_moose", "winter_ornament_boss_noeyeblue", "winter_ornament_boss_noeyered", "winter_ornament_boss_toadstool", "winter_ornament_boss_malbatross", "winter_ornament_boss_crabking", "winter_ornament_boss_crabkingpearl", "winter_ornament_boss_minotaur", "winter_ornament_boss_toadstool_misery", "winter_ornament_boss_celestialchampion1", "winter_ornament_boss_celestialchampion2", "winter_ornament_boss_celestialchampion3", "winter_ornament_boss_celestialchampion4", "winter_ornament_boss_eyeofterror1", "winter_ornament_boss_eyeofterror2", "winter_ornament_boss_wagstaff", "winter_ornament_boss_daywalker", "winter_ornament_boss_mutateddeerclops", "winter_ornament_boss_mutatedbearger", "winter_ornament_boss_mutatedwarg", "winter_ornament_boss_daywalker2", "winter_ornament_boss_sharkboi", "winter_ornament_boss_wormboss", "winter_ornament_boss_celestialrevenant", "winter_ornament_boss_warbot", "winter_ornament_boss_celestialscion", "圣诞小玩意", "圣诞灯", "华丽的装饰", "熔炉装饰", "暴食装饰", "感伤装饰", "Festive Bauble", "Festive Light", "Magnificent Adornment", "冬宴树挂饰", "冬宴装饰"]
tags: [prefab, item, loot]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/winter_ornaments.lua", "prefabs/winter_tree.lua", "prefabs/bundle.lua", "containers.lua", "components/lootdropper.lua", "components/klaussackloot.lua", "components/wintersurprisespawner.lua", "prefabs/crabking.lua", "prefabs/shadowthrall_hands.lua", "prefabs/wagstaff_npc.lua", "prefabs/hermitcrab.lua", "prefabs/mushroom_light.lua", "prefabs/hutch.lua", "prefabs/hats.lua", "prefabs/wintersfeastfood.lua", "constants.lua", "recipes.lua", "tuning.lua", "prefablist.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬宴挂饰（winter_ornament_plain／fancy／light／boss／festivalevents 全族）

## 快速判断

- 职责与适用：Winter's Feast 的装饰物品族，宿主是冬季盛宴树四变体（8 格容器）；灯饰档额外是可自发光、带耐久的灯珠电池。适合查"挂饰怎么挂树/取回""Boss 掉哪件""灯饰当电池/燃料的边界""想接一套带灯光的装饰宿主"。[工厂](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L148-L253)、[注册表](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L255-L320)
- 优先使用：查五档差异与灯饰机制见[注册与构造](#注册与构造)；查获取见[获取渠道](#获取渠道)；万圣夜同型机制对照 [[reference/prefabs/halloween-ornaments]]；冬宴食物（winter_food1～9）本体、进食链与树礼物归 [[reference/prefabs/wintersfeast-consumables]]。
- 重要副作用：灯饰挂 `lightbattery` 标签，可进蘑菇灯（决定彩色光）与哈奇，也带 CAVE 燃料可给矿灯/矿工帽补燃料；全族挂 `molebait`＋`cattoy`、可按金值卖猪王。[灯饰标签](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L185-L217)、[蘑菇灯分类](../../../raw/current/scripts/prefabs/mushroom_light.lua#L61-L80)
- 修改边界：冬季盛宴树的生长/燃烧/礼物全流程、Boss 战与克劳斯背包玩法、蘑菇灯完整机制不展开；同版 `winter_ornaments.lua` 头注（[注](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L9-L9)）提醒加新彩灯时要同步 `mushroom_light.lua` 的彩灯表。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winter_ornament_plain1`～`12`（实显"圣诞小玩意"Festive Bauble） | `MakeOrnament("plain"..i, "winter_ornament", nil, nil, 0.65)` 循环 12 | 普通档；stackable(40)＋tradable(goldvalue 1) |
| `winter_ornament_fancy1`～`8`（同显"圣诞小玩意"） | `MakeOrnament("fancy"..i, "winter_ornament", nil, nil, 按表 0.60–0.75)` | 精美档；仅漂浮系数与动画符号不同，goldvalue 2；同样可堆叠 |
| `winter_ornament_light1`～`8`（实显"圣诞灯"Festive Light） | `MakeOrnament("light"..i, "winter_ornamentlight", LIGHT_DATA[((i-1)%4)+1], nil, 0.70)`；LIGHT_DATA 4 色循环（红/绿/蓝紫/白） | 灯饰档：**无 stackable**，挂 Light(半径 0.5)＋`lightbattery`＋fueled(USAGE, no_sewing, 160 天)＋fuel(CAVE, MED_LARGE_FUEL)＋timer；初期随机亮灭、随机相位闪烁 |
| `winter_ornament_festivalevents1`～`5`（实显"熔炉装饰"/"暴食装饰"） | build 换 `winter_ornaments2018`，override 分 `winter_ornamentforge`(1–3)/`winter_ornamentgorge`(4–5) | 节日活动档；可堆叠(40)，与普通档同构，仅 build/override/漂浮系数不同，goldvalue 1 |
| `winter_ornament_boss_*` 等 37 个（实显"华丽的装饰"/"感伤装饰"） | 同工厂，override `winter_ornamentboss`（个别 build 为 `winter_ornaments2019/2020/2021/2023/2024/2025`，pearl 两件 override `winter_ornamentpearl`） | Boss 档 37 个注册：36 个 `boss_<名>` 后缀＋1 个独立拼名 `winter_ornament_shadowthralls`（无 `_boss_` 段）；`boss_daywalker`/`boss_daywalker2` 两代、`boss_crabking`/`boss_crabkingpearl` 两件、`boss_celestialchampion1..4`/`boss_eyeofterror1..2` 数字编号（[注册清单](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L255-L320)）；普通档同构，goldvalue 1 |

全族在文件头/尾两段注册：festivalevents 与 boss 段逐个 `MakeOrnament`、plain/fancy/light 段循环，最后 `return unpack(ornament)`（[清单](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L255-L320)），每件同时登记进全局 `WINTERORNAMENT_PREFAB_LIST` 供 `GetAllWinterOrnamentPrefabs()` 与掉落 helper（[helper](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L41-L61)）取用；合计 5＋12＋8＋8＋37＝70 个注册。[prefablist 登记](../../../raw/current/scripts/prefablist.lua#L1458-L1458)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L352360-L352402)

灯饰的亮灭与耐久：`timerdone`→`updatelight` 每 1.2 秒翻转 `ornamentlighton`——在背包链上（如挂树时 grand owner 是树）向宿主抛 `updatelight` 事件，否则直接启停自身 Light 并切 `_on/_off` 动画；进玩家背包即停闪、掉地上重新开始；燃料耗尽 `ondepleted` **移除 fuel 组件**，灯永久熄灭但物品保留（[updatelight](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L63-L77)、[拾放回调](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L79-L102)、[耗尽](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L116-L134)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 关联 Prefab：`winter_tree`／`winter_twiggytree`／`winter_deciduoustree`／`winter_palmconetree` | 8 格容器宿主（`ui_backpack_2x4`，不可叠放），`itemtestfn` 收 `winter_ornament` 或 `hermithouse_ornament` 标签；四个变体共用参数与 `winter_tree` 标签 | 树长满才 `canbeopened=true`，缩小/砸毁 `DropEverything` 取回 | [容器参数](../../../raw/current/scripts/containers.lua#L756-L784)、[四变体同模板](../../../raw/current/scripts/prefabs/winter_tree.lua#L1068-L1113)、[开格条件](../../../raw/current/scripts/prefabs/winter_tree.lua#L620-L622) |
| 组件：`fueled`／`fuel` | 灯饰 fueled 160 天驱动闪烁（`no_sewing` 不可缝补）；fuel(CAVE, 90 秒) 可给矿灯/矿工帽等 CAVE 燃料台补燃料 | 仅灯饰档；普通档无燃料组件 | [接线](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L211-L217)、[燃料量](../../../raw/current/scripts/tuning.lua#L1676-L1676)、[矿工帽收 CAVE](../../../raw/current/scripts/prefabs/hats.lua#L772-L775) |
| 标签：`lightbattery` | 蘑菇灯按 prefab 把 light1/5 判红、2/6 绿、3/7 蓝决定灯光色；哈奇按标签找灯珠 | 两端可见；灯 4/8 不在蘑菇灯彩灯表内 | [mushroom_light.lua:61-80](../../../raw/current/scripts/prefabs/mushroom_light.lua#L61-L80)、[hutch.lua:135](../../../raw/current/scripts/prefabs/hutch.lua#L135-L135) |
| 组件：`tradable` | 全族按档卖金：精美 2、灯 3、其余 1 | goldvalue 来自 `ORNAMENT_GOLD_VALUE[sub(id,1,5)] or 1` | [金值表](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L11-L16)、[赋值](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L208-L209) |
| 事件：`updatelight` | 灯饰在宿主容器内闪烁时抛给宿主；冬季盛宴树用混色点亮整树 | 仅 `winter_tree` 变体监听 | [树监听](../../../raw/current/scripts/prefabs/winter_tree.lua#L1136-L1136)、[混色](../../../raw/current/scripts/prefabs/winter_tree.lua#L156-L197) |
| 关联 Prefab：`winter_food1`～`9`（注册名；1～5 带树挂标签） | 凭工厂加的 `winter_ornament` 标签＋`winter_ornamentid="foodN"` 同样可进树容器上树；`wintersfeastfood` 只是标签名，注册名是 `winter_foodN` | 属冬宴食物族，机制归其页 | [[reference/prefabs/wintersfeast-consumables]]；[加标](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L37-L44)、[注册名](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L87) |
| 关联 Prefab：`hermithouse_ornament` 族 | 凭标签同样被冬树容器接收（`CloneAsFx` 挂树分支），本体机制归风铃页 | 树端仅作显示兼容 | [[reference/prefabs/hermithouse-ornament]]；[容器标签](../../../raw/current/scripts/containers.lua#L778-L780) |

## 获取渠道

按 `IsSpecialEventActive(SPECIAL_EVENTS.WINTERS_FEAST)` 门禁掉落；冬季盛宴树可由惊喜生成器在活动期种下（[wintersurprisespawner.lua:207-L212](../../../raw/current/scripts/components/wintersurprisespawner.lua#L207-L212)）。

| 渠道 | 条件与内容 | 证据 |
|---|---|---|
| Boss／指定野怪掉落 | `lootdropper:DropLoot` 查 `WINTERS_FEAST_TREE_DECOR_LOOT` 表：按 prefab 给 basic N 个普通挂饰＋special 专属 Boss 挂饰；表内未列的独立壳如 shadowthrall 三件套、蟹王经 `GetWintersFeastOrnaments` 钩子自行结算 | [lootdropper.lua:448-470](../../../raw/current/scripts/components/lootdropper.lua#L448-L470)、[掉落表](../../../raw/current/scripts/tuning.lua#L3598-L3625)、[蟹王](../../../raw/current/scripts/prefabs/crabking.lua#L1505-L1505)、[暗影三件套](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L177-L177) |
| 野怪通用掉落 | 未命中上表或 `GetWintersFeastOrnaments` 钩子、不在排除表（BEEGUARD/FROG/TENTACLE/KLAUS/STALKER/STALKER_FOREST）且带 monster/animal/creaturecorpse 标签的死亡掉落：**同一次掷点 `roll`** 先判挂饰 0.005、再判食物 0.20（幸运经 `GetChance` 分别修正两阈值）——基础食物区间 `0.005 < roll ≤ 0.20`＝19.5%，出 `winter_food1`～`9` 随机一件 | [掷点](../../../raw/current/scripts/components/lootdropper.lua#L447-L463)、[GetChance 幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L183)、[概率](../../../raw/current/scripts/tuning.lua#L3640-L3641) |
| 克劳斯背包 | 冬宴段：4 件 klaus 系 Boss 挂饰（klaus/noeyeblue/noeyered/krampus）抽 1＋精美 1＋灯饰 1＋按随机再补 1 件（灯/精美/普通三选一） | [候选表](../../../raw/current/scripts/components/klaussackloot.lua#L56-L71)、[实际抽取 L74-81](../../../raw/current/scripts/components/klaussackloot.lua#L74-L81) |
| 冬宴湿袋开袋 | 拆包 loot fn：仅当冬宴期且抽中 `trinket` 前缀（非 `trinket_26` 土豆杯）才再掷 1–6——1/2/3 档分别换普通/精美/灯饰随机一件，4–6 保留原杂件；非冬宴期或非 trinket 原样掉出 | [bundle.lua L642-L658](../../../raw/current/scripts/prefabs/bundle.lua#L642-L658) |
| 冬季盛宴树礼物 | 树夜里有挂饰、且 25 距离单位内有 4 天未受礼玩家→好礼物按 8 格划分：未挂满时挂饰位＝普通随机挂饰、另有 trinket 杂件位；挂满 8 格时挂饰位＝精美/节日各半、杂件位换成 `random_gift2` 高值表（gears/宝石/海象帽/手杖/排箫等）。礼物机制详录 [[reference/prefabs/wintersfeast-consumables]] | [礼物表 L331-L345](../../../raw/current/scripts/prefabs/winter_tree.lua#L331-L345)、[受礼判定](../../../raw/current/scripts/prefabs/winter_tree.lua#L393-L401)、[random_gift2](../../../raw/current/scripts/prefabs/winter_tree.lua#L312-L328) |
| 隐士商店 | `hermitshop_winter_ornament_boss_hermithouse`／`boss_pearl`：漂流瓶×4／×8，配方挂 `TECH.LOST`（MAGIC/SCIENCE/ANCIENT 各 10）＝只能经 `LearnItem` 授得的专用科技，与商店等级无关——pearl＝隐士友谊 10 级奖励（活动期当场另赠 1 件实物）；hermithouse＝修屋第 3 档完成且当时处于冬宴（活动外升级则不学） | [配方](../../../raw/current/scripts/recipes.lua#L949-L950)、[TECH.LOST](../../../raw/current/scripts/constants.lua#L1324-L1324)、[pearl 授得](../../../raw/current/scripts/prefabs/hermitcrab.lua#L974-L979)、[hermithouse 授得](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1167-L1171)、[retrofit 段](../../../raw/current/scripts/prefabs/hermitcrab.lua#L493-L507) |
| 瓦格斯塔夫 | 冬宴期从囚禁的月神守卫收集时抛 1 个 `winter_ornament_boss_wagstaff` | [wagstaff_npc.lua:1679-L1684](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1679-L1684) |

## 典型接入

### 给自定义宿主接"带灯光的挂饰"

- 前提与选择：宿主容器收 `winter_ornament` 标签即可复用整套灯饰逻辑——监听 `itemget`/`itemlose` 做符号替换、监听 `updatelight` 读灯饰的 `ornamentlighton` 与 Light 颜色混色；原版树 70 行内的 AddDecor/UpdateLights/RemoveDecor 三段即完整样板。
- 生效与撤销：挂饰燃料独立于宿主——挂树上时仍按秒消耗自身 fueled，耗尽自动变灭灯；取回即恢复普通物品行为，树端符号由 `itemlose` 清除。
- 原版依据：[AddDecor](../../../raw/current/scripts/prefabs/winter_tree.lua#L240-L277)、[UpdateLights](../../../raw/current/scripts/prefabs/winter_tree.lua#L156-L197)、[RemoveDecor](../../../raw/current/scripts/prefabs/winter_tree.lua#L219-L229)。

## 常见陷阱与限制

- **误区：普通档和精美档是两种名字**——两档 override 同一个 `winter_ornament` 名称键，简中都实显"圣诞小玩意"，区别只在动画符号与金值（2 vs 1）；真正的名字分档是灯饰/Boss/节日活动三组。[override](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L258-L317)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L352360-L352362)
- **边界：灯饰耗尽是永久的**——`ondepleted` 直接 `RemoveComponent("fuel")` 并清掉存档回调，任何方式都无法重亮；做长挂机展示要留意 160 天耐久（[耗尽](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L116-L134)）。
- **边界：金值表 "basic" 键是死数据**——`string.sub(ornamentid,1,5)` 对 "plain…" 得 "plain"，与表键 "basic" 永不相等，普通/Boss/节日档全部走 `or 1` 兜底；表里 `["basic"]=1` 不起作用（[赋值行](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L208-L209)）。
- **边界：灯饰不可堆叠且树槽互斥**——灯饰没有 stackable，树容器 `acceptsstacks=false`，8 格各放一件；挂满 8 格才触发礼物"fully decorated"档（[容器参数](../../../raw/current/scripts/containers.lua#L756-L784)、[礼物判定](../../../raw/current/scripts/prefabs/winter_tree.lua#L393-L401)）。
- **边界：活动中途掉落的 Boss 挂饰不会追溯**——掉落判定在 `DropLoot` 时检查活动开关，非冬宴期击杀 Boss 不补发；同版本源码注释确认 shadowthrall 的钩子只在本体三件套互斥时生效（[钩子](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L177-L177)）。

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。逐行实读 winter_ornaments.lua 全文（工厂、灯饰回调、注册清单逐行数点 70 个）；winter_tree.lua 装饰三段＋四变体循环＋开格/礼物段；containers.lua 冬树与哈奇段；lootdropper.lua DropLoot 活动段与 GetChance 幸运分支；klaussackloot 冬宴段；crabking/shadowthrall_hands/wagstaff_npc/hermitcrab 对应行；mushroom_light 彩灯表与 hutch 灯珠判定、hats.lua 矿工帽 CAVE 燃料段；wintersfeastfood foodinfo 行（treeornament）；recipes.lua 两条 hermitshop、tuning.lua 掉落表/排除表/概率/燃料常量；prefablist 登记位；.po 六个家族名称键实读。树礼物与冬宴食物口径复用 [[reference/prefabs/wintersfeast-consumables]] 同版核验（其 sources 含本批同一 winter_tree.lua/containers.lua）。未覆盖：四树变体各自的 chop/burnt 分支细节（只核了取回路径）、SGdeerclops 等活动中树怪联动、hermitcrab 礼物赠送段（L873/L979 仅定位）。
- 游戏运行：未运行。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
