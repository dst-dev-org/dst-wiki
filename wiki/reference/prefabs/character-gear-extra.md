---
title: "角色专属装备补遗（伯尼／投泥带／电刑机）"
created: "2026-11-07"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "伯尼的限装、燃料、腐坏和换形皮肤，投泥带的同步放电、地形改造和鱼人突变，以及电刑机控制器的技能、耐久和控制器、机身与遥控视野的皮肤。"
aliases: ["bernie_inactive", "bernie_active", "bernie_big", "wurt_swampitem_shadow", "wurt_swampitem_lunar", "wx78_drone_zap", "wx78_drone_zap_remote", "伯尼", "伯尼！", "投泥带", "绝望投泥带", "光芒投泥带", "电刑机", "电刑机控制器", "角色专属装备补遗", "角色装备选例", "艾希莉", "小火花", "bernie_cat", "bernie_cat_active", "bernie_cat_big", "bernie_cat_lunar_build", "bernie_cat_shadow_build", "bernie_dog", "bernie_dog_active", "bernie_dog_big", "bernie_dog_lunar_build", "bernie_dog_shadow_build", "电刑机皮肤", "阴郁织控机", "漆面电刑机", "漆面电击控制机", "电刑机遥控视野", "wx78_dronezap_gothic", "wx78_dronezap_gothic_overlay", "wx78_dronezap_jewelbox", "wx78_dronezap_jewelbox_overlay", "wx78_dronezapremote_gothic", "wx78_dronezapremote_jewelbox"]
tags: [prefab, item, equipment]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bernie_inactive.lua", "prefabs/bernie_active.lua", "prefabs/bernie_common.lua", "prefabs/willow.lua", "prefabs/wurt_terraform_item.lua", "prefabs/wx78_drone_zap.lua", "prefabs/skilltree_wx78.lua", "prefabs/wx78_possessedbody.lua", "brains/berniebrain.lua", "components/equippable.lua", "components/fueled.lua", "components/rechargeable.lua", "components/spellcaster.lua", "components/batteryuser.lua", "components/useableequippeditem.lua", "components/inventoryitem.lua", "recipes.lua", "tuning.lua", "constants.lua", "skins_defs_data.lua", "strings.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabs/bernie_big.lua", "prefabskin.lua", "item_blacklist.lua", "skinsutils.lua", "prefabskins.lua", "widgets/redux/craftingmenu_skinselector.lua", "components/builder.lua", "prefabs/reskin_tool.lua", "screens/playerhud.lua", "widgets/dronezapover.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 角色专属装备补遗（伯尼／投泥带／电刑机）

## 快速判断

- 职责与适用：三组都靠角色标签/技能树授权，不是通用装备——Willow 的 `bernie_inactive`（活体玩偶的装备态）、Wurt 的 `wurt_swampitem_shadow/lunar`（地形改造投泥带）、WX-78 的 `wx78_drone_zap_remote`（电刑机遥控）。适合查 `restrictedtag`、技能门禁、燃料/充能与召唤物归属。
- 优先使用：限装判定查 [[reference/components/equippable]]；燃料与充能查 [[reference/components/fueled]]、[[reference/components/rechargeable]]；召唤物/无人机主体分别看 `bernie_active`、`wx78_drone_zap` 小节。
- 重要副作用：伯尼空燃料会 dead 态、掉地 3 天腐坏返料；投泥带施法会同步放电持有者物品栏内其余同类并压平新拾取件；遥控未激活技能时右键不可用，部署只检查可飞行点并生成/复用无人机，真正扣次发生在无人机开火（每次 2 点，技能 2 降为 1 点），100 是耐久上限。
- 修改边界：`bernie_big` 的战斗行为、`lavaarena_bernie`、`wurt_swamp_terraformer` 地形主体、`SGwx78_drone_zap` 的索敌/视觉、鱼人突变后的完整战斗链均不展开。持有者冷却实体的构造、附着、解除与存读档见 [[reference/prefabs/runtime-wurt-derivatives#施法冷却|沃特的施法冷却]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bernie_inactive` | fn：公共端动画＋小地图图标 → 主模拟 inspectable(BROKEN)、inventoryitem(SetSinks)、equippable(`restrictedtag="bernieowner"`)、insulator、fueled(USAGE)、timer | 装备态伯尼：有油穿戴回理智＋保温、随攻击磨损；空燃料转 dead 图标/动画。[工厂](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L235-L314)、[限装](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L275-L280)、[授权](../../../raw/current/scripts/prefabs/willow.lua#L136-L136) |
| `bernie_active` | 独立注册的活体伯尼。主模拟有 health(1000)、locomotor、combat、inventoryitem、SGbernie、berniebrain | 普通拾起和直接入容器的兜底都调用替换回调。成功转换时用活体生命百分比初始化 `bernie_inactive` 的燃料，再将替换件交给容器。[构造与注册](../../../raw/current/scripts/prefabs/bernie_active.lua#L117-L179)、[转回](../../../raw/current/scripts/prefabs/bernie_active.lua#L19-L38)、[两条回调](../../../raw/current/scripts/prefabs/bernie_active.lua#L74-L97) |
| `wurt_swampitem_shadow`／`_lunar` | `wurt_terraformer_fn(anim)`：公共端 reticule＋rechargeable/weapon 标签 → 主模拟 equippable(HANDS)、rechargeable(1 总日)、spellcaster、weapon(0)；后置换 swap／tile_type／FX | Wurt 阵营投泥带：影/月同骨架；月态额外 `OnHit_Lunar` 给跟随鱼人突变。[骨架](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L167-L236)、[影](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L239-L259)、[月](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L293-L314) |
| `wurt_terraform_projectile`／`wurt_swampitem_shadow_chargedfx`／`_lunar_chargedfx` | projectile：NOCLICK＋complexprojectile(自 20 高坠落) → 生成 `wurt_swamp_terraformer`；fx：联网跟随 owner 的 swap_object | 投射物 `persists=false`；fx 在充能完成且装备时生成。[投射物](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L338-L386)、[fx](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L450-L461) |
| `wx78_drone_zap_remote` | remotefn：公共端 batteryuser 等标签＋漂浮 → 主模拟 equippable(`restrictedtag="drone_zap_user"`)、finiteuses(100)、batteryuser | 控制器：技能 `wx78_zapdrone_1` 激活后才动态加 useableequippeditem；读档由 `SKILLTREE_EQUIPPABLE_RESTRICTED_TAGS` 放行。[工厂](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L351-L418)、[技能门禁](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L292-L305)、[读档表](../../../raw/current/scripts/constants.lua#L2152-L2165) |
| `wx78_drone_zap` | fn：MakeFlyingCharacterPhysics＋rangedweapon 标签＋owner(net_entity) → 主模拟 weapon(0 伤假武器)、SG `SGwx78_drone_zap`；`persists=false` | 遥控器 OnUse 生成，SetOwner(doer)。开火事件由遥控器监听并扣次。[工厂](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L128-L198)、[OnUse](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L259-L283) |

## 机制

### 伯尼：限装、燃料与两态转换

`bernie_inactive` 的 equippable 只允许 `restrictedtag="bernieowner"`，全库仅 `willow.lua` 给 Willow 授予该标签；非 Willow 装备会被 `IsRestricted` 拒绝，配方也限 `builder_tag="pyromaniac"`。fueled 为 USAGE 型：`BERNIE_FUEL=total_day_time×15/3=2400`、rate=1/3 每秒，装备约 15 总日；owner 攻击一次额外扣 `0.01×2400=24`（骑乘或空燃料除外）。

空燃料时 `onfuelchange` 把 dapperness/保温归 0，换 `*_dead` 图标并播 dead_loop；非空恢复 DAPPERNESS_SMALL＋INSULATION_SMALL(15s)。掉地未空燃料时每秒扫 16 格内玩家：满足“疯狂领队”或“暴脾气”条件就生成 `bernie_active`（fuel%→health%）；空燃料掉地开始 3 总日（1440s）腐坏，掉 beardhair＋beefalowool＋silk 后 Remove；入袋取消腐坏。

活体伯尼的 `OnPickup` 把替换件交给拾取者的物品栏。跳过这条回调直接入容器时（例如沃比捡取），`OnPutInInventory` 会再走同一个 `ReplaceOnPickup`，把替换件交给接收容器或物品栏。`goinactive` 在成功生成 `bernie_inactive` 后写入燃料百分比，并移除 `bernie_active`。[拾起与入容器](../../../raw/current/scripts/prefabs/bernie_active.lua#L74-L97)、[转换顺序](../../../raw/current/scripts/prefabs/bernie_active.lua#L19-L38)

[燃料配置](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L285-L289)、[攻击磨损](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L307-L311)、[空燃料双态](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L125-L160)、[复活扫描](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L69-L100)、[腐坏](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L28-L65)、[转回](../../../raw/current/scripts/prefabs/bernie_active.lua#L19-L38)

### 伯尼皮肤与阵营外观

| 简中皮肤名 | 装备态 `bernie_inactive` | 行走态 `bernie_active` | 大形态 `bernie_big` |
|---|---|---|---|
| 艾希莉 | `bernie_cat` | `bernie_cat_active` | `bernie_cat_big`、`bernie_cat_lunar_build`、`bernie_cat_shadow_build`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2157-L2215)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L395220-L395242) |
| 小火花 | `bernie_dog` | `bernie_dog_active` | `bernie_dog_big`、`bernie_dog_lunar_build`、`bernie_dog_shadow_build`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2217-L2275)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L395245-L395267) |

- **库存归属。** 每族的装备态皮肤提交其五个受限 build，另四个注册在 `AddSkinLinkInput` 中指回装备态皮肤，并被收藏展示过滤。装备态注册的 `granted_items` 列出月影两项。[受限 build](../../../raw/current/scripts/skins_defs_data.lua#L243-L252)、[库存关联](../../../raw/current/scripts/skins_defs_data.lua#L4760-L4767)、[过滤表](../../../raw/current/scripts/item_blacklist.lua#L31-L38)、[收藏过滤](../../../raw/current/scripts/skinsutils.lua#L1453-L1456)
- **形态替换。** 玩偶复活时从 `GetSkinName()` 取得皮肤名并加 `_active`，行走态放大时将 `_active` 换成 `_big`，两种活体收回玩偶时去掉各自的形态和月影 build 后缀。各次生成传递原 `skin_id`。[复活](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L82-L90)、[行走态收回与放大](../../../raw/current/scripts/prefabs/bernie_active.lua#L19-L71)、[大形态收回](../../../raw/current/scripts/prefabs/bernie_big.lua#L78-L92)
- **阵营外观。** 每族的三种大伯尼皮肤注册共用同一基础 build，并经皮肤初始化传给 `SetBernieSkinBuild`。生成后调用的 `CheckForAllegiances` 在领袖两项伯尼阵营技能均未激活时提前返回。当前阵营值为 `0` 且领袖激活月或影技能时，该入口应用阵营外观并配置阵营标签和位面组件。换皮时的 `SetBernieSkinBuild` 在已有 `bernieleader` 且该领袖激活月或影技能时应用阵营外观。两条路径均在有皮肤 build 时用同族 `_lunar_build`／`_shadow_build` 覆盖大形态符号，小形态符号用同族基础 build。[大形态换皮初始化](../../../raw/current/scripts/prefabskin.lua#L3068-L3078)、[生成后检查](../../../raw/current/scripts/prefabs/bernie_active.lua#L60-L70)、[阵营检查](../../../raw/current/scripts/prefabs/bernie_big.lua#L384-L450)、[换皮覆盖](../../../raw/current/scripts/prefabs/bernie_big.lua#L560-L581)

### 投泥带：充能、防连发与地形改造

两态投泥带都有 `rechargeable`（1 总日）与 `spellcaster`；只有充能完成才挂 SpellFn。施法后 `Discharge` 一整天，并给 owner 挂 `wurt_terraform_cast_debuff`（1 总日，CanCast 返回 `TERRAFORM_TOO_SOON`），同时扣 staffsanity `-SANITY_MEDLARGE=20`（无 staffsanity 则 sanity DoDelta）。施法还会对持有者 `Inventory:FindItems` 找到的其余投泥带一起放电（该函数覆盖主物品栏、装备槽、鼠标手持 activeitem 与 overflow 装备背包）；工厂本身不设 `restrictedtag`；施法门禁按形态各用自己的用户标签——影态 `SPELLTYPES.SHADOW_SWAMP_BOMB.."_spelluser"`、月态 `LUNAR_SWAMP_BOMB.."_spelluser"`，只限制施法、不限制装备；拾取新投泥带时，若其电量高于 debuff 剩余进度才被压平，多件轮换不能缩短冷却。

施法生成 `wurt_terraform_projectile` 从 20 高坠落，OnHit 生成 `wurt_swamp_terraformer` 执行地形改造；月态额外 `OnHit_Lunar`：只对施法者的跟随者（且带 `_combat`／`_health`／`merm`）生效，有 `DoLunarMutation` 方法才调用突变，然后统一挂 `wurt_merm_planar`。充能完成且装备时生成 chargedfx 挂 owner 的 swap_object，卸装移除；存读档延迟一帧校验 debuff。

[施法](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L46-L77)、[防连发](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L79-L85)、[同步放电](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L68-L76)、[拾取压平](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L148-L164)、[投射物](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L317-L332)、[月态](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L264-L291)

### 电刑机：技能门禁、召唤与充电

`wx78_drone_zap_remote` 的 `restrictedtag="drone_zap_user"`：技能 `wx78_zapdrone_1` 激活时 `skilltree_wx78` 给 WX-78 加标签（附身躯壳也有），未激活时 `_onskillrefresh` 动态移除 `useableequippeditem`，右键不可用；读档时 `SKILLTREE_EQUIPPABLE_RESTRICTED_TAGS` 按 prefab 名放行，避免技能标签未恢复时丢装备。

OnUse 生成 `wx78_drone_zap` 并 SetOwner(doer)；监听 `ms_drone_zap_fired` 扣 finiteuses，每次攻击 2 次、`wx78_zapdrone_2` 技能 1 次，上限 100。控制器带 `batteryuser`，充电量=1-剩余%，满电拒绝（CHARGE_FULL），允许部分充；停用或移除遥控会 Kill 无人机。

[限装](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L399-L406)、[技能门禁](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L292-L305)、[授签](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L424-L430)、[OnUse](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L259-L283)、[扣次](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L202-L216)、[充电](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L307-L323)

### 电刑机皮肤与控制器外观

六个键均为 `item`。两项视野皮肤注册的 `base_prefab` 也是 `wx78_drone_zap`，简中的精确 `SKIN_NAMES` 值均为 `n/a`。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2984-L2995) [逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21259-L21327) [精确译名](../../../raw/current/scripts/languages/chinese_s.po#L414880-L414907)

| 表现及宿主 | Gothic 键与译名 | Jewelbox 键与译名 |
|---|---|---|
| 控制器 `wx78_drone_zap_remote` | `wx78_dronezapremote_gothic`，阴郁织控机 | `wx78_dronezapremote_jewelbox`，漆面电击控制机 |
| 机身 `wx78_drone_zap` | `wx78_dronezap_gothic`，阴郁织控机 | `wx78_dronezap_jewelbox`，漆面电刑机 |
| 视野覆盖层，归 `wx78_drone_zap` | `wx78_dronezap_gothic_overlay`，`n/a` | `wx78_dronezap_jewelbox_overlay`，`n/a` |

- **库存和生成。** 控制器皮肤的 `granted_items` 配发同款机身和覆盖层，两个派生键也通过库存关联指回控制器并从收藏展示过滤。制作列表按控制器产物检查已拥有的皮肤。控制器共用机身 build，使用时从关联键取机身皮肤并传 `skin_id`。换肤工具的直接目标是控制器，机身自身设置拒绝。已生成机身存在时，控制器换肤回调向它调用 `TheSim:ReskinEntity`，同时按控制器的装备状态更新库存图。[配发](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21303-L21327) [库存关联](../../../raw/current/scripts/skins_defs_data.lua#L5125-L5128) [收藏过滤表](../../../raw/current/scripts/item_blacklist.lua#L380-L383) [收藏过滤](../../../raw/current/scripts/skinsutils.lua#L1453-L1456) [配方](../../../raw/current/scripts/recipes.lua#L788) [选皮肤](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) [生成产物](../../../raw/current/scripts/components/builder.lua#L723) [皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1216-L1234) [召唤](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L259-L267) [机身拒绝](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L178) [工具门禁](../../../raw/current/scripts/prefabs/reskin_tool.lua#L289-L296) [在场换肤](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L325-L334)
- **手持符号与库存图。** 装上时用控制器的 skin build 覆盖 `swap_object` 和 `drone_zap_remote_parts`，把库存图切到 `_held`，并显示持物手臂。卸下时清除 `drone_zap_remote_parts`，恢复普通手臂及未持的库存图。有皮肤时分别向装备者发出 `equipskinneditem` 和 `unequipskinneditem`。[库存图转换](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L27-L29) [装上和卸下](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L218-L257)
- **遥控视野。** HUD 的 `DroneZapOver` 监听 `dronevision`。进入视野时读取无人机动画的 skin build，加 `_overlay` 后同时应用于屏幕覆层和范围箭头。未着皮肤时两者用默认 `wx78_drone_zap_overlay` build。该默认 build 是 UI 资源名，没有独立的同名皮肤译名键。视野关闭时隐藏箭头并清除鱼眼效果。[视野事件](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L31-L41) [HUD 挂接](../../../raw/current/scripts/screens/playerhud.lua#L207) [事件监听](../../../raw/current/scripts/widgets/dronezapover.lua#L36-L38) [取 build 与启用](../../../raw/current/scripts/widgets/dronezapover.lua#L80-L105) [关闭](../../../raw/current/scripts/widgets/dronezapover.lua#L143-L153)

## 常见陷阱与限制

- **伯尼装备归属**：装备组件在 `bernie_inactive`。活体 `bernie_active` 的物品组件负责拾起或入容器时的形态替换。[活体工厂](../../../raw/current/scripts/prefabs/bernie_active.lua#L147-L179)、[装备工厂](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L275-L280)
- **伯尼不是全角色可用**：`restrictedtag="bernieowner"` 由 IsRestricted 强校验，非 Willow 直接拒装；配方 builder_tag 同限 pyromaniac。[限装](../../../raw/current/scripts/components/equippable.lua#L152-L162)
- **投泥带的充能是 `Inventory:FindItems` 范围的冷却**：施法同时 Discharge 该范围内的全部同类（主物品栏／装备槽／手持／overflow 装备背包）；拾取新件只在新件电量更高时压平到当前 debuff 进度，多件轮换不缩短冷却。[同步](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L68-L76)
- **遥控未激活技能不能右键**：`wx78_zapdrone_1` 未激活时 useableequippeditem 被动态移除；读档放行只解决受限标签，不替代技能激活。[门禁](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L292-L305)
- **伯尼空燃料腐坏有 3 天窗口**：掉地起 1440s 才返料；入袋会取消，别把“掉地”当成立即消失。[腐坏](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L28-L65)
- **官方名**：BERNIE_INACTIVE/ACTIVE＝伯尼、WURT_SWAMPITEM_SHADOW/LUNAR＝绝望投泥带／光芒投泥带、WX78_DRONE_ZAP/REMOTE＝电刑机／电刑机控制器。[伯尼名](../../../raw/current/scripts/languages/chinese_s.po#L342114-L342127)、[投泥带名](../../../raw/current/scripts/languages/chinese_s.po#L355369-L355377)、[电刑机名](../../../raw/current/scripts/languages/chinese_s.po#L355524-L355532)

## 相关链接

- 起身、嘲讽与停用见 [[reference/stategraphs/SGbernie|活体伯尼状态图]]。
- 关联 Prefab：[[reference/prefabs/beargerfur_sack_frost_fx]]——同层同族，本页只保留自身差异（对照见对方页）

## 验证记录

- 整页基线为 Steam build `26474873`。用 `26797476` 定向核验伯尼皮肤的库存关联、换形及月影外观，以及电刑机皮肤的宿主、译名、配发、机身换肤、手持符号与遥控视野覆盖层。
- 源码审阅：2026-11-07，Steam buildid 26335394。实读 bernie_inactive/active/common、willow、wurt_terraform_item、wx78_drone_zap、skilltree_wx78、wx78_possessedbody 与 berniebrain 的相关段；核验 restrictedtag 两条授权链、fueled 2400/15 总日与攻击磨损、空燃料 dead/腐坏、复活扫描、wurt 充能/同步放电/投射物/月态、wx78 技能门禁/读档表/100 用/充电；官方名与皮肤表抽查。
- 游戏运行：未运行。两组皮肤的实际库存授权、动画与 HUD 渲染以及大伯尼战斗链未在运行中验证。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/staffs-character-index|法杖与角色道具]]、[[index/reference/prefabs/index|Prefab 索引]]。
