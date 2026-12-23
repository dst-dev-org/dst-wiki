---
title: "沃特技能树"
created: "2026-12-01"
updated: "2026-12-20"
type: mechanism
summary: "按两栖动物、鱼人国度与亲和查沃特技能的实际消费者，包括潮湿水盾、鱼人王喂食、耗饥修正与贡品、鱼人变体及阵营施法。"
aliases: [skilltree_wurt, 沃特技能树, 沃特水盾, 沃特探路, 沃特鱼人王饥饿, 沃特鱼人王贡品, 沃特月亮亲和, 沃特暗影亲和]
tags: [mechanism, data, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_wurt.lua, prefabs/skilltree_defs.lua, prefabs/wurt.lua, prefabs/player_common.lua, components/skilltreeupdater.lua, widgets/redux/skilltreebuilder.lua, languages/chinese_s.po, tuning.lua, components/health.lua, components/temperature.lua, components/moisture.lua, components/locomotor.lua, components/leader.lua, components/builder.lua, components/inventoryitem_replica.lua, components/spellcaster.lua, components/trader.lua, components/mermkingmanager.lua, components/shard_mermkingwatcher.lua, components/debuffable.lua, simutil.lua, actions.lua, recipes.lua, prefabs/merm.lua, prefabs/mermking.lua, prefabs/mosquito.lua, prefabs/mosquitobomb.lua, prefabs/mosquitofertalizer.lua, prefabs/mosquitomermsalve.lua, prefabs/mermking_gear_buffs.lua, prefabs/horrorfuel.lua, prefabs/purebrilliance.lua, prefabs/wurt_terraform_item.lua, brains/mermguardbrain.lua, stategraphs/SGmerm.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃特技能树

## 快速判断

- `BuildAllData` 载入 `skilltree_wurt`，按 `wurt` 注册 `SKILLS` 并保存 `ORDERS`。三组 `amphibian`、`swampmaster`、`allegiance` 由界面转大写查面板名，简中为「两栖动物」「鱼人国度」「亲和」。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L295-L310) · [分组](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L55-L64) · [面板消费者](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L522-L539) · [亲和、两栖动物](../../../raw/current/scripts/languages/chinese_s.po#L369275-L369282) · [鱼人国度](../../../raw/current/scripts/languages/chinese_s.po#L369385-L369387)
- 改解锁路径查 `connects`、`locks` 和 `lock_open`。改技能效果，先查点亮后是主模拟回调改状态，还是配方、道具和生物行为在执行时读取节点或标签。`CountSkillTag` 统计已激活节点，主模拟在激活状态更新后运行 `onactivate`。[技能消费](../../../raw/current/scripts/components/skilltreeupdater.lua#L59-L107) · [撤销回调](../../../raw/current/scripts/components/skilltreeupdater.lua#L120-L148)
- 任一分片有在任的活鱼人王时，[[reference/prefabs/wurt#基础属性与固有能力|沃特本体]] 切换到有王的三维上限。地表的活王也能使洞穴里的沃特获得这组上限。对应技能在喂食时影响鱼人王的饥饿上限和消耗倍率，也控制贡品授权与增益，阵营技能则另有变体和施法消费者。[全分片王位查询](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L295) · [主分片收集王位](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L154-L166) · [洞穴接收变更](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L207-L213) · [沃特监听](../../../raw/current/scripts/prefabs/wurt.lua#L677-L678) · [出生与读档查询](../../../raw/current/scripts/prefabs/wurt.lua#L705-L708) · [鱼人王的饥饿参数](../../../raw/current/scripts/prefabs/mermking.lua#L562-L588)

## 关键接口

### 两栖动物

两档 `wurt_amphibian_sanity_*` 连到 `wurt_amphibian_temperature`，再分出厚皮 `thickskin_1/2` 与回血 `healing_1/2`。主模拟 `RefreshWetnessSkills` 在活着且有 `amphibian` 节点时开始听 `moisturedelta`，监听首次装上立即更新。变鬼走移除监听分支，并调用一次湿度结算，复活再调用刷新。结算按当时的湿度和已激活的技能标签计数。[两栖动物节点](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L72-L173) · [湿度结算与监听](../../../raw/current/scripts/prefabs/wurt.lua#L517-L594)

| 节点／标签 | 生效位置和影响 |
|---|---|
| `wetness_sanity` | 湿度比例大于零时，在 `sanity.externalmodifiers` 以 `wetness_skill` 写入该等级的理智速率乘湿度比例。干燥或相关计数归零时移除此修正。沃特的固有潮湿免理智惩罚另由本体设置。[写入](../../../raw/current/scripts/prefabs/wurt.lua#L536-L550) · [档值](../../../raw/current/scripts/tuning.lua#L7302-L7305) |
| `wurt_amphibian_temperature` | 激活时将 `temperature.maxmoisturepenalty` 减 20，`moisture` 的 `optimalPlayerTempDrying` 与 `maxPlayerTempDrying` 分别减 1.5 和 4，撤销时反向调整。原版未受其他修改时，三项分别从 30、2、5 变为 10、0.5、1。前者参与湿度温度偏移，后两项是体温干燥计算的参数。[回调](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L97-L125) · [温度基值](../../../raw/current/scripts/tuning.lua#L2939) · [温度计算](../../../raw/current/scripts/components/temperature.lua#L305-L307) · [干燥基值](../../../raw/current/scripts/components/moisture.lua#L37-L38) · [干燥计算](../../../raw/current/scripts/components/moisture.lua#L294-L301) · [偏移](../../../raw/current/scripts/tuning.lua#L7290-L7293) |
| `wetness_defense` | 有湿度且激活厚皮时安装 `health.deltamodifierfn`。通过下文命中门槛后，以湿度抵扣生命损失。[挂接](../../../raw/current/scripts/prefabs/wurt.lua#L542-L563) · [伤害结算](../../../raw/current/scripts/prefabs/wurt.lua#L481-L514) |
| `wetness_healing` | 湿度比例大于零时按档登记 `health:AddRegenSource`。每次回复量是 `0.5 × 以 0.1 为步长就近取整的湿度比例`，周期为 6.5／4 秒。干燥或相关计数归零时移除。[回复登记](../../../raw/current/scripts/prefabs/wurt.lua#L552-L557) · [回复配置](../../../raw/current/scripts/tuning.lua#L7312-L7315) |
| `marsh_wetness` | 厚皮或回血的二级节点可装暗影、月亮沼泽的地块事件监听。事件为进入时登记同一个 `marsh_wetness` 湿度速率加项 `0.5`，离开时移除。公共玩家工厂已开始监听月亮沼泽，沃特在此补暗影沼泽。[节点标签](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L146-L172) · [速率回调](../../../raw/current/scripts/prefabs/wurt.lua#L524-L533) · [装卸监听](../../../raw/current/scripts/prefabs/wurt.lua#L596-L623) · [公共监听](../../../raw/current/scripts/prefabs/player_common.lua#L2666) · [速率加项](../../../raw/current/scripts/tuning.lua#L7317) · [湿度消费](../../../raw/current/scripts/components/moisture.lua#L317-L355) |

**水盾怎样结算。** `Health:DoDelta` 先处理伤害重定向、无敌和组件吸收，再把当前变化量交给 `RedirectDamageToMoisture`，随后才检查组件的单次伤害上限。该回调只处理 `amount < 0`、有 `afflicter`、非持续变化且未设置 `ignore_absorb` 的输入。实际吸收 `min(-amount, 当前湿度 / 每点伤害所需湿度)`，并扣掉等价湿度。两档耗水分别为每点伤害 `3.3333`／`2` 点湿度。例如二级且现有 20 点湿度时，传到该回调的 `-20` 变为 `-10`，湿度减到 0。回血或没有伤害来源的生命扣减会原样返回。[组件时序](../../../raw/current/scripts/components/health.lua#L614-L641) · [回调与公式](../../../raw/current/scripts/prefabs/wurt.lua#L481-L514) · [耗水表](../../../raw/current/scripts/tuning.lua#L7307-L7310)

### 鱼人国度

| 节点 | 实际消费者 |
|---|---|
| `wurt_mosquito_craft_1/2/3` | 一级授权小痒痒配方，二级授权蚊子炸弹、嗡嗡肥料、蚊血注射液。二级亦在激活和库存 `itemget`／`itemlose` 时检查至少一份 `mosquitomusk` 标签物，符合时加 `mosquitograbber`，蚊子的拾取权限读取该标签，撤销节点时移除监听与标签。三级由炸弹结算、肥料部署和药膏治疗另查节点，分别增加两只蚊子、三项地块养分各加 8、施加 `merm_healthregenbuff`。[配方](../../../raw/current/scripts/recipes.lua#L113-L116) · [物品译名](../../../raw/current/scripts/languages/chinese_s.po#L348715-L348732) · [库存检测](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L45-L50) · [节点回调](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L179-L214) · [蚊子覆盖标签](../../../raw/current/scripts/prefabs/mosquito.lua#L208) · [拾取检查](../../../raw/current/scripts/components/inventoryitem_replica.lua#L88-L95) · [蚊子追加](../../../raw/current/scripts/prefabs/mosquitobomb.lua#L18-L43) · [养分追加](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L68-L74) · [追加养分值](../../../raw/current/scripts/tuning.lua#L8321) · [药膏附加](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L21-L38) |
| `wurt_civ_1/2/3` 及各自后续 `_2` | 分别解锁食堂海带盘、工具棚、军械库的基础与高级配方。`builder_skill` 由 `builder` 校验，地点的 `IsMarshLand` 直接比较 `WORLD_TILES.MARSH`。设施的消费规则见 [[reference/prefabs/offering_pot|食堂海带盘]] 与 [[reference/prefabs/merm-supply-structures|鱼人装备补给设施]]。[节点连线](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L218-L263) · [配方](../../../raw/current/scripts/recipes.lua#L118-L123) · [地面检查](../../../raw/current/scripts/recipes.lua#L61-L63) · [制造资格](../../../raw/current/scripts/components/builder.lua#L958-L968) |
| `wurt_pathfinder` | 由沃特主模拟每 1 秒在 30 世界单位内扫描活玩家，给其中无 `merm` 标签的玩家开启三类沼泽地面加速。受益者用来源沃特的 GUID 记账，离开扫描范围或来源撤销、换角、离场时移除相应来源，最后一个来源消失才清地面加速。地面倍率仍由受益者的 `locomotor` 判定。[节点](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L267-L274) · [扫描与来源](../../../raw/current/scripts/prefabs/wurt.lua#L38-L115) · [活玩家查询](../../../raw/current/scripts/simutil.lua#L143-L156) · [半径](../../../raw/current/scripts/tuning.lua#L8319) · [离场](../../../raw/current/scripts/prefabs/wurt.lua#L636-L639) · [换角](../../../raw/current/scripts/prefabs/wurt.lua#L686-L689) · [地面倍率](../../../raw/current/scripts/components/locomotor.lua#L645-L650) |
| `wurt_merm_flee` | 有战斗目标的鱼人守卫检查带此节点的当前领队，且自身生命比例不高于 `0.2`。守卫 Brain 的对应优先分支尝试与目标保持距离、面向目标和呼喊求治，然后才轮到下方的追击节点。[节点](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L309-L314) · [阈值](../../../raw/current/scripts/prefabs/merm.lua#L113) · [门槛](../../../raw/current/scripts/prefabs/merm.lua#L1241-L1252) · [行为分支](../../../raw/current/scripts/brains/mermguardbrain.lua#L348-L359) |
| `wurt_merm_king_hunger_1/2/3` | 改鱼人王的饥饿组件。鱼人王收下可吃且无 `fish` 标签的食物，在 `Eat` 前读这次喂食者的技能。前两档可把 200 点基础上限按档升为 250／300，只接受不低于当前上限的新上限。喂食者激活三级时，给王登记 `wurt_skill` 耗饥倍率 `0.85`。饥饿归零时触发无喂食者的刷新，只有当当前饥饿上限与基础值 200 不同时，才将上限重设为 200 并移除 `wurt_skill`。[节点](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L279-L304) · [进食前刷新](../../../raw/current/scripts/prefabs/mermking.lua#L233-L252) · [归零触发](../../../raw/current/scripts/prefabs/mermking.lua#L309-L317) · [参数刷新](../../../raw/current/scripts/prefabs/mermking.lua#L562-L588) · [上限基值](../../../raw/current/scripts/tuning.lua#L4754-L4756) · [倍率](../../../raw/current/scripts/tuning.lua#L7295-L7300) |

### 亲和

两条一级节点共享「至少 12 个已激活技能」的锁。暗影另检查 `fuelweaver_killed` 且当前激活树无 `lunar_favor`，月亮另检查 `celestialchampion_killed` 且无 `shadow_favor`。击杀锁在可实际判定时读 `TheGenericKV`，`readonly` 分支返回问号。一级回调加对应 `player_*_aligned` 与物品施法者标签，向同阵营伤害抗性登记 `0.9`、向对立阵营的伤害倍率登记 `1.1`，撤销时移除同来源修正与标签。[点数与节点锁](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L351-L377) · [击杀与互斥锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L159-L242) · [暗影加卸](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L375-L401) · [月亮加卸](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L416-L451) · [倍率](../../../raw/current/scripts/tuning.lua#L7319-L7322)

| 节点 | 生效入口 |
|---|---|
| `wurt_lunar_allegiance_1` | 普通随从接收月亮碎片的特例读取此节点。纯粹辉煌的 `spellcaster` 在施法后遍历施法者的随从，为存活且带 `lunarminion` 的目标申请位面增益，随后消耗一份物品。[收礼检测](../../../raw/current/scripts/prefabs/merm.lua#L397-L412) · [施法接线](../../../raw/current/scripts/prefabs/purebrilliance.lua#L84-L92) · [目标与消耗](../../../raw/current/scripts/prefabs/purebrilliance.lua#L36-L48) |
| `wurt_shadow_allegiance_1` | 亡故随从的暗影转化读取旧领队的此节点。纯粹恐惧的对应施法遍历施法者的随从，为存活且带 `shadowminion` 的目标申请位面增益，随后消耗一份物品。[暗影转化](../../../raw/current/scripts/prefabs/merm.lua#L729-L737) · [施法接线](../../../raw/current/scripts/prefabs/horrorfuel.lua#L248-L251) · [目标与消耗](../../../raw/current/scripts/prefabs/horrorfuel.lua#L134-L147) |
| `wurt_lunar_allegiance_2`／`wurt_shadow_allegiance_2` | 分别授权光芒投泥带／绝望投泥带的配方，技能回调另加对应施法者标签。真正施法走 `ACTIONS.CASTSPELL` 与 `SpellCaster:CanCast`，还要通过物品的施法函数与持有者施法冷却门槛。[二级回调](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L455-L468) · [配方](../../../raw/current/scripts/recipes.lua#L125-L126) · [动作执行](../../../raw/current/scripts/actions.lua#L3450-L3472) · [施法门槛](../../../raw/current/scripts/components/spellcaster.lua#L152-L164) · [持有者冷却](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L57-L84) · [物品放电与充能](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L104-L115) |

## 关键流程

### 贡品如何影响沃特和随从

1. 技能连线依次为 `wurt_mermkingshoulders` → `wurt_mermkingcrown` → `wurt_mermkingtrident`，鱼人王分别检查大理石甲 `armormarble`、铥矿皇冠 `ruinshat`、刺耳三叉戟 `trident`。贡品分支要求赠礼者先具鱼人身份，再有该件技能，且鱼人王库存没有同类物品。[节点连线](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L318-L347) · [贡品筛选](../../../raw/current/scripts/prefabs/mermking.lua#L201-L224) · [大理石甲](../../../raw/current/scripts/languages/chinese_s.po#L341525-L341527) · [铥矿皇冠](../../../raw/current/scripts/languages/chinese_s.po#L351610-L351612) · [刺耳三叉戟](../../../raw/current/scripts/languages/chinese_s.po#L353395-L353397)
2. 王的交易组件先收进库存，再运行接收回调切到专有状态并发 `added` 事件。沃特在收到全分片事件、激活对应技能或复活时，通过 `Try*Upgrade` 重查自己的对应节点与 `Has*Anywhere()`，条件齐备时给自己和 `follower.ismerm` 的现有随从申请相应增益。[王的交易接线](../../../raw/current/scripts/prefabs/mermking.lua#L663-L668) · [交易入库](../../../raw/current/scripts/components/trader.lua#L134-L155) · [接受贡品事件](../../../raw/current/scripts/prefabs/mermking.lua#L254-L263) · [全分片事件](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L215-L237) · [贡品查询](../../../raw/current/scripts/components/mermkingmanager.lua#L302-L332) · [沃特消费](../../../raw/current/scripts/prefabs/wurt.lua#L189-L267) · [复活重查](../../../raw/current/scripts/prefabs/wurt.lua#L626-L629) · [事件接线](../../../raw/current/scripts/prefabs/wurt.lua#L679-L689)
3. 加入领队的鱼人会走玩家工厂的 `additional_OnFollowerAdded`，再核一次三件贡品。离队清掉三个增益，失去某件贡品的全分片事件及节点撤销也会清对应增益。大理石甲在有 `health` 的宿主上登记伤害吸收。铥矿皇冠在有 `sanity` 的宿主上登记负理智光环倍率，并给非玩家的 `mermguard` 安装闪避组件。刺耳三叉戟在有 `combat` 的宿主上登记 `1.05` 的外部伤害倍率，守卫三连仍需通过运气判定。见 [[reference/prefabs/merm-buffs#贡品与随从更替|鱼人王贡品增益]]。[领队新增与移除](../../../raw/current/scripts/components/leader.lua#L170-L205) · [玩家工厂转交](../../../raw/current/scripts/prefabs/player_common.lua#L2377-L2386) · [沃特随从回调](../../../raw/current/scripts/prefabs/wurt.lua#L270-L303) · [增益消费者](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L54-L98) · [三连判定](../../../raw/current/scripts/prefabs/merm.lua#L1254-L1258)

### 鱼人转化、投泥带和位面增益

- **月亮赠礼入口。** 鱼人收到 `moonglass_piece` 的特例要求它当前跟随赠礼者、赠礼者已学月亮一级，而且接受者没有月亮或暗影变体标签。鱼人的 `eat` 状态在执行缓冲动作后，将保存的物品交给 `TestForLunarMutation`，它检查标签后触发换实体。月亮型活着失去领队时走 `DoLunarRevert`。替换时转接生命、库存、领队、住处和战斗目标，细节见 [[reference/prefabs/merm#形态转换|鱼人形态转换]]。[赠礼特例](../../../raw/current/scripts/prefabs/merm.lua#L397-L412) · [动作时序](../../../raw/current/scripts/stategraphs/SGmerm.lua#L474-L495) · [换形实现](../../../raw/current/scripts/prefabs/merm.lua#L797-L873) · [离队复原](../../../raw/current/scripts/prefabs/merm.lua#L1682-L1686)
- **暗影随从死亡入口。** 沃特在鱼人死亡并从 `leader` 移除时暂留 `old_leader`。鱼人死亡状态读取该有效旧领队的暗影一级，并排除本来就是暗影型的死者，才生成暗影鱼人或暗影鱼人守卫，并让旧领队接管新实体。[记录旧领队](../../../raw/current/scripts/prefabs/wurt.lua#L270-L284) · [死亡状态调用](../../../raw/current/scripts/stategraphs/SGmerm.lua#L1087-L1093) · [门槛](../../../raw/current/scripts/prefabs/merm.lua#L729-L737) · [生成与继承](../../../raw/current/scripts/prefabs/merm.lua#L681-L707)
- **投泥带落点与攻击。** 投泥带把自己选定的地块类型和命中回调交给弹体。通用落地点先生成代理改泥再跑专属回调。光芒投泥带从落点候选中判定该物持有者的 `leader:IsFollower`，有 `DoLunarMutation` 时调用并接收返回实体，随后申请位面增益。绝望投泥带改出的暗影沼泽则可被攻击回调消费，沃特要有暗影二级且站在 `SHADOW_MARSH`，鱼人分支查当前领队的暗影二级及鱼人自己的脚下地块。两者经运气判定且找到有效落点才生成暗影触手。[弹体发射](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L46-L55) · [月亮命中](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L262-L289) · [通用落地](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L317-L331) · [沃特攻击](../../../raw/current/scripts/prefabs/wurt.lua#L454-L473) · [鱼人攻击](../../../raw/current/scripts/prefabs/merm.lua#L1261-L1284) · [守卫接线](../../../raw/current/scripts/prefabs/merm.lua#L1324) · [普通鱼人接线](../../../raw/current/scripts/prefabs/merm.lua#L1486-L1489)
- **位面增益的实际宿主。** 上述阵营材料施法及光芒投泥带调用同一个 `wurt_merm_planar`，挂在通过各自筛选的鱼人随从上。主模拟附着函数把目标的位面伤害基值设为 20，再调用鱼人的 `UpdateDamageAndHealth`。解除时将位面基值清零并再次调用相同函数。该函数从配置的普通伤害中扣去当前位面基值，并对活体重设生命上限，将当前生命补至新上限再按生命惩罚限幅。死者跳过生命刷新，同名增益再次施加走 `Extend`，也跳过这次附着结算。增益初始计时 `8 × 30 = 240` 秒，到期或宿主死亡时解除。两个同文件 FX 由这个增益生成，暗影持续父挂，月亮播附着和脱离的一次性动画。该组注册、与普通伤害的刷新关系及清理见 [[reference/prefabs/wurt_shadow_merm_planar_fx|沃特位面增益与投泥带外围特效族]]。[伤害与时长](../../../raw/current/scripts/tuning.lua#L8363-L8365) · [时间单位](../../../raw/current/scripts/tuning.lua#L19) · [鱼人数值刷新](../../../raw/current/scripts/prefabs/merm.lua#L474-L507) · [重设生命](../../../raw/current/scripts/components/health.lua#L504-L508) · [有效上限](../../../raw/current/scripts/components/health.lua#L525-L527) · [生命限幅](../../../raw/current/scripts/components/health.lua#L566-L582) · [同名增益](../../../raw/current/scripts/components/debuffable.lua#L95-L108) · [挂接与时间](../../../raw/current/scripts/prefabs/wurt.lua#L712-L745) · [解除](../../../raw/current/scripts/prefabs/wurt.lua#L749-L778) · [增益工厂](../../../raw/current/scripts/prefabs/wurt.lua#L789-L812)

## 常见陷阱与限制

- **技能已亮仍要实际喂食。** 鱼人王的容量与耗饥修正在实际进食前读取喂食者的技能。交鱼触发交易，换一个较低档或未升级的喂食者，王会保留已有的较高上限。三级节点没有撤销回调，撤销该节点或改由未学三级者喂食时，同一名鱼人王已经登记的 `0.85` 仍会保留。若修正已登记而王的饥饿上限恰为 200，饥饿归零也会保留该修正。[收礼分支](../../../raw/current/scripts/prefabs/mermking.lua#L233-L252) · [三级节点](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L300-L304) · [设置与移除条件](../../../raw/current/scripts/prefabs/mermking.lua#L562-L588)
- **入队受不同门槛约束。** 直接送礼、范围招募、召回和阵营转换分别检查条件。暗影鱼人被范围招募的标签过滤直接排除，即使赠礼人已有暗影一级。月亮赠礼只处理给己方普通随从的碎片，投泥带的月亮回调则按落点和物品持有者的随从表选择目标。[范围过滤](../../../raw/current/scripts/prefabs/merm.lua#L239-L267) · [礼物条件](../../../raw/current/scripts/prefabs/merm.lua#L397-L417) · [召回筛选](../../../raw/current/scripts/prefabs/merm.lua#L961-L976) · [投泥带筛选](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L274-L289)
- **同名位面增益重复施加走扩展回调。** `debuffable` 让已附着的实例执行 `Extend`。`OnExtendedBuff` 读取现有 `expire` 的剩余时间。若短于 `WURT_PLANAR_TIME_BUFF_LASTS`，就补至完整时长（默认 240 秒），相等或更长则保留，不叠加时长。[同名增益](../../../raw/current/scripts/components/debuffable.lua#L95-L113) · [实际计时](../../../raw/current/scripts/prefabs/wurt.lua#L715-L724) · [扩展回调](../../../raw/current/scripts/prefabs/wurt.lua#L781-L812)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。鱼人同名位面增益重复施加时，将较短的剩余时间补至标准时长，保留相等或更长的计时。仅静态核对，未实机测试。
- 源码审阅（2026-12-01，Steam build `26797476`）覆盖树注册、条件与主模拟接线，以及三组节点的角色、道具、鱼人、鱼人王和守卫消费端。
- 未覆盖完整技能点存档／RPC 交互、湿度监听在连续跨地块时的事件顺序、投泥带重叠改地、变体动画和实际战斗边界。
- 游戏运行未执行。

返回 [[index/reference/mechanisms/index|内部机制]]。
