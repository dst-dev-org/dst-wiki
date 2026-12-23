---
title: "熔炉护甲与头饰"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "查芦苇外衣、华丽盔甲与熔炉头饰的注册、装备提示、起始物品配置与大厅预览条件。"
aliases: ["lavaarena_armorlight", "lavaarena_armorlightspeed", "lavaarena_armormedium", "lavaarena_armormediumdamager", "lavaarena_armormediumrecharger", "lavaarena_armorheavy", "lavaarena_armorextraheavy", "lavaarena_armor_hpextraheavy", "lavaarena_armor_hppetmastery", "lavaarena_armor_hprecharger", "lavaarena_armor_hpdamager", "lavaarena_feathercrownhat", "lavaarena_lightdamagerhat", "lavaarena_rechargerhat", "lavaarena_healingflowerhat", "lavaarena_tiaraflowerpetalshat", "lavaarena_strongdamagerhat", "lavaarena_crowndamagerhat", "lavaarena_healinggarlandhat", "lavaarena_eyecirclethat", "熔炉防具", "熔炉帽子", "芦苇外衣", "羽饰芦苇外衣", "木质护甲", "锯齿木甲", "丝带木甲", "石头板条甲", "坚固的石质护甲", "华丽坚固盔甲", "华丽低语盔甲", "华丽丝带盔甲", "华丽锯齿盔甲", "羽毛头环", "带刺头盔", "水晶头饰", "花饰头带", "编织花环", "司夜女神头盔", "华丽的司夜女神头盔", "绽放花环", "洞察皇冠", "熔炉装备属性", "熔炉出生装备"]
tags: [prefab, equipment, item, ui, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/armor_lavaarena.lua", "prefabs/hats_lavaarena.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "prefabs/lavaarena.lua", "tuning.lua", "prefabs/wilson.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "gamemodes.lua", "components/inventory.lua", "constants.lua", "widgets/waitingforplayers.lua", "widgets/redux/ovalportrait.lua", "widgets/itemtile.lua", "widgets/hoverer.lua", "widgets/redux/lavaarena_communityhistory_panel.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉护甲与头饰

## 快速判断

- 查装备的简中名和显示属性，用下方注册表。游戏的 `GetDisplayName` 会把同一注册名的装备详情追加到基础名称，物品栏和地面目标悬浮文本都读取这个接口。[名称构造](../../../raw/current/scripts/entityscript.lua#L687-L691) [详情拼接](../../../raw/current/scripts/entityscript.lua#L757-L766) [物品栏](../../../raw/current/scripts/widgets/itemtile.lua#L457-L462) [地面目标](../../../raw/current/scripts/widgets/hoverer.lua#L89-L93)
- 改外观或显示属性时先分清工厂与文字入口。护甲公共工厂还设置 `hide_percentage`，由物品栏格子的 `SetPercent` 检查。[护甲工厂](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L14-L27) [格子百分比](../../../raw/current/scripts/widgets/itemtile.lua#L586-L597)
- 查出生装备，先查模式表、角色采用的起始表与库存装备门禁。大厅玩偶的预览还取决于界面收到的模式键。战斗中的穿脱、护甲吸收和加成结算要查同版活动服务端。[模式起始表](../../../raw/current/scripts/tuning.lua#L3483-L3503) [尝试穿戴门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1280) [等候界面查表](../../../raw/current/scripts/widgets/waitingforplayers.lua#L160-L164) [护甲后置](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L29-L38) [头饰后置](../../../raw/current/scripts/prefabs/hats_lavaarena.lua#L25-L36)

## 注册与构造

`PREFABFILES` 列出 `armor_lavaarena` 与 `hats_lavaarena`，标准加载循环将返回的 `Prefab` 交给登记函数。熔炉世界的依赖表包含下方二十项。表中另有注释掉的 `lavaarena_extraheavyhat`，计数按实际依赖项与头饰工厂的返回列表核对。[护甲文件](../../../raw/current/scripts/prefablist.lua#L53) [头饰文件](../../../raw/current/scripts/prefablist.lua#L547) [加载](../../../raw/current/scripts/gamelogic.lua#L300-L302) [登记](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [世界依赖及注释](../../../raw/current/scripts/prefabs/lavaarena.lua#L51-L74) [头饰注册](../../../raw/current/scripts/prefabs/hats_lavaarena.lua#L39-L47)

### 护甲

`MakeArmour` 按表项键名返回注册。公共段添加 Transform、AnimState、Network，设置库存物理，bank 与 build 均用表中 `build`，播放 `anim`，写入材质标签和脚步拟音 `foleysound`。`SetPristine` 后非主模拟返回，主模拟传入 `inst, name, data.build`。[工厂](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L1-L38) [按表组装](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L122-L126)

| 注册名 | 简中名 | 装备详情文字 | 工厂数据 |
|---|---|---|---|
| `lavaarena_armorlight` | 芦苇外衣 | 50% 防护，冷却快 5% | `armor_light`，草。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L43-L48) |
| `lavaarena_armorlightspeed` | 羽饰芦苇外衣 | 60% 防护，移动速度 +10% | `armor_lightspeed`，草。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L50-L55) |
| `lavaarena_armormedium` | 木质护甲 | 75% 防护 | `armor_medium`，木。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L57-L62) |
| `lavaarena_armormediumdamager` | 锯齿木甲 | 75% 防护，物理伤害 +10% | `armor_mediumdamager`，木。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L64-L69) |
| `lavaarena_armormediumrecharger` | 丝带木甲 | 75% 防护，冷却快 10% | `armor_mediumrecharger`，木。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L71-L76) |
| `lavaarena_armorheavy` | 石头板条甲 | 85% 防护 | `armor_heavy`，大理石。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L78-L83) |
| `lavaarena_armorextraheavy` | 坚固的石质护甲 | 90% 防护，移动速度 −15%，抵抗击退 | `armor_extraheavy`，大理石，额外标签 `heavyarmor`。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L85-L90) |
| `lavaarena_armor_hpextraheavy` | 华丽坚固盔甲 | 90% 防护，最大生命 +100，抵抗击退 | `armor_hpextraheavy`，`ruins`、`metal`。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L94-L99) |
| `lavaarena_armor_hppetmastery` | 华丽低语盔甲 | 80% 防护，最大生命 +75，同伴能力提升 | `armor_hppetmastery`，`ruins`、`metal`。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L101-L106) |
| `lavaarena_armor_hprecharger` | 华丽丝带盔甲 | 80% 防护，最大生命 +50，冷却快 15% | `armor_hprecharger`，`ruins`、`metal`。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L108-L113) |
| `lavaarena_armor_hpdamager` | 华丽锯齿盔甲 | 80% 防护，最大生命 +50，物理伤害 +20% | `armor_hpdamager`，`ruins`、`metal`。[数据](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L115-L120) |

### 头饰

`MakeHat` 用 `lavaarena_`、短名及 `hat` 拼出注册名。公共段添加 Transform、AnimState、Network 和库存物理，使用 bank `<短名>hat`、build `hat_<短名>`，播放 `anim` 并添加 `hat` 标签。`SetPristine` 后非主模拟返回，主模拟把 `inst, name, build, symbol` 交给后置。[工厂](../../../raw/current/scripts/prefabs/hats_lavaarena.lua#L1-L36) [九个调用](../../../raw/current/scripts/prefabs/hats_lavaarena.lua#L39-L47)

| 注册名 | 简中名 | 装备详情文字 |
|---|---|---|
| `lavaarena_feathercrownhat` | 羽毛头环 | 移动速度 +20% |
| `lavaarena_lightdamagerhat` | 带刺头盔 | 物理伤害 +10% |
| `lavaarena_rechargerhat` | 水晶头饰 | 冷却快 10% |
| `lavaarena_healingflowerhat` | 花饰头带 | 受到的治疗效果 +25% |
| `lavaarena_tiaraflowerpetalshat` | 编织花环 | 施加的治疗效果 +20% |
| `lavaarena_strongdamagerhat` | 司夜女神头盔 | 物理伤害 +15% |
| `lavaarena_crowndamagerhat` | 华丽的司夜女神头盔 | 物理伤害 +15%，冷却快 10%，移动速度 +10% |
| `lavaarena_healinggarlandhat` | 绽放花环 | 每秒回复 2 点生命，最多回复至 80% 生命，冷却快 10%，移动速度 +10% |
| `lavaarena_eyecirclethat` | 洞察皇冠 | 魔法伤害 +25%，冷却快 10%，移动速度 +10% |

两表中文名称取自注册名对应的大写 `STRINGS.NAMES` 键，属性取自该名对应的 `STRINGS.NAME_DETAIL_EXTENTION` 键。两种输入由名称展示路径读取。[注册名转显示名](../../../raw/current/scripts/entityscript.lua#L840-L843) [名称译文](../../../raw/current/scripts/languages/chinese_s.po#L347235-L347387) [详情定义](../../../raw/current/scripts/strings.lua#L4845-L4869) [详情译文](../../../raw/current/scripts/languages/chinese_s.po#L355985-L356082)

## 关联机制导航

### 起始装备与大厅外观

- `TUNING.GAMEMODE_STARTING_ITEMS.LAVAARENA` 有 12 个配装条目，第二项为芦苇外衣、羽饰芦苇外衣、木质护甲之一，另有 7 个角色条目为空表。以威尔逊为例，角色将模式键转为小写，主端从当前模式选 `starting_inventory`，随后调用熔炉威尔逊的后置。公共 `OnNewSpawn` 使用执行时的 `starting_inventory`。[起始表](../../../raw/current/scripts/tuning.lua#L3483-L3503) [威尔逊的表](../../../raw/current/scripts/prefabs/wilson.lua#L22-L27) [模式读取](../../../raw/current/scripts/prefabs/wilson.lua#L145-L146) [威尔逊后置](../../../raw/current/scripts/prefabs/wilson.lua#L165-L166) [新出生](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1483)
- 熔炉模式的普通物品槽配置为 0，库存组件据此初始化槽数。`GivePlayerStartingItems` 在零槽分支生成物品，有 `equippable` 才调用 `Inventory:Equip`。后者可因物品无效、装备限制、不许举重时物品带 `heavy`，或同槽旧装备禁止卸下而提前返回。走到成功写槽分支才将物品放入库存、调用 `equippable:Equip` 并写 `equipslots`。发放结束前会移除仍未持有的生成物。[模式槽数](../../../raw/current/scripts/gamemodes.lua#L76) [槽数读取](../../../raw/current/scripts/gamemodes.lua#L311-L312) [库存初始化](../../../raw/current/scripts/components/inventory.lua#L46-L49) [库存槽数](../../../raw/current/scripts/components/inventory.lua#L588-L589) [零槽发放与清理](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L888) [装备门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1280) [装备入库与写槽](../../../raw/current/scripts/components/inventory.lua#L1364-L1366)
- 等待玩家界面以 `TheNet:GetServerGameMode()` 的原值索引起始物品子表。公开配置的键是 `LAVAARENA`，活动配置的模式值为 `lavaarena`。保留公开表且查询返回小写模式时，查表为 `nil`，直接跳过这个预览分支。若该查询取得模式子表，且角色条目为空表，代码会先尝试将 `nil` 武器与 `swap_` 拼接，无法走到护甲处理。只有走到第二项读取时，才按护甲名查动画映射并更新 `swap_body`。实际房间中的可选角色和预览结果待实测。大厅就绪与出生许可见 [[reference/prefabs/lavaarena-world#选角大厅到玩家出生|熔炉选角大厅到玩家出生]]。[配置键与条目](../../../raw/current/scripts/tuning.lua#L3483-L3503) [活动模式](../../../raw/current/scripts/constants.lua#L1074-L1077) [预览分支](../../../raw/current/scripts/widgets/waitingforplayers.lua#L160-L181) [外观映射](../../../raw/current/scripts/widgets/waitingforplayers.lua#L11-L18)
- 椭圆头像的装备文字分支在 `self.la_items` 存在时直接读取大写 `.LAVAARENA`，空物品项显示 `??`。本快照把这项控件的构造包在长注释内。[注释内的控件创建](../../../raw/current/scripts/widgets/redux/ovalportrait.lua#L51-L98) [文字分支](../../../raw/current/scripts/widgets/redux/ovalportrait.lua#L135-L142)

### 华丽低语盔甲的同伴提示

社区历史界面的解锁说明点名蜘蛛宝宝、阿比盖尔或伯尼。查后两者的工厂与活动接线见 [[reference/prefabs/lavaarena-summons#角色与施法物依赖|熔炉同伴]]。该条文字由社区历史界面读取，实际同伴效果仍需核对活动服务端的施加和清理。[历史提示](../../../raw/current/scripts/languages/chinese_s.po#L435980-L435982) [界面消费](../../../raw/current/scripts/widgets/redux/lavaarena_communityhistory_panel.lua#L91-L95)

## 常见陷阱与限制

- **活动服务端边界。** 两个公共工厂调用 `lavaarena_event_server/prefabs/armor_lavaarena` 和 `lavaarena_event_server/prefabs/hats_lavaarena` 的 `master_postinit`。本快照缺该目录。穿脱时如何挂载与清理加成、装备槽设定、耐久、击退处理、冷却计算及各轮战利品发放仍待核。建房条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]，波次和掉落入口见 [[reference/prefabs/lavaarena-wave-stages#回合同步与结果消费|熔炉波次]]。[加载路径](../../../raw/current/scripts/entityscript.lua#L77-L86) [护甲接线](../../../raw/current/scripts/prefabs/armor_lavaarena.lua#L27-L33) [头饰接线](../../../raw/current/scripts/prefabs/hats_lavaarena.lua#L25-L31)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）：核对 20 个注册的公共工厂、简中名称、装备详情显示、出生配装与库存门禁、大厅预览分支。
- 未覆盖：实际房间角色可选范围与预览、同版活动服务端的实战属性、装备组件装配、加成撤销和掉落规则。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
