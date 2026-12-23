---
title: "皮弗娄牛鞍具与鞍角（saddle_basic、saddle_war、saddle_race、saddle_wathgrithr、saddle_shadow、saddlehorn）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "五个可装备鞍具与鞍角：配方与安装门、替换与甩落、骑乘属性与耐久、梦魇鞍具的破损修复、鞍角的卸鞍消耗与武器属性，以及驭牛鞍、喜庆鞍具、猛冲者鞍具和节日王座鞍具的皮肤 build 与换肤回调。"
aliases: ["saddle_basic", "saddle_war", "saddle_race", "saddle_wathgrithr", "saddle_shadow", "saddlehorn", "saddle_basic_western", "saddle_basic_yotb", "saddle_basic_yotbalt", "saddle_race_advent", "saddle_war_advent", "鞍具", "闪亮鞍具", "战争鞍具", "战斗鞍具", "梦魇鞍具", "鞍角", "牛鞍", "驭牛鞍", "喜庆鞍具", "猛冲者鞍具", "节日王座鞍具"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/saddle.lua", "prefabs/saddlehorn.lua", "prefabs/beefalo.lua", "components/saddler.lua", "components/unsaddler.lua", "components/rideable.lua", "components/rider.lua", "components/domesticatable.lua", "components/combat.lua", "components/locomotor.lua", "components/finiteuses.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "bufferedaction.lua", "stategraphs/SGwilson.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "entityscript.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛鞍具与鞍角

本页覆盖 `saddle.lua` 工厂展开的五个鞍具注册与独立的 `saddlehorn`。鞍具是挂在牛鞍槽上的物品，不是玩家的 `equippable`；骑乘数值的宿主侧（驯化进度、服从衰减、甩落）在 [[reference/prefabs/beefalo]]，本页只写鞍具侧与接口顺序。`saddle_shadow_fx` 的表现归 [[reference/prefabs/saddle_shadow_fx]]，这里只写生成接线。

## 快速判断

- 职责与适用：五个鞍具分别提供速度、伤害与减伤；鞍角是唯一的卸鞍工具，同时是一把武器。鞍具通过 `rideable.saddle` 槽安装，不占玩家的手／身体／头部装备槽。[工厂](../../../raw/current/scripts/prefabs/saddle.lua#L256-L322)
- 优先使用：查装不上／被甩落看[安装与替换](#安装与替换)；查卸下与耐久看[卸下耐久与损坏](#卸下耐久与损坏)；查数值差异看[骑乘属性与消费点](#骑乘属性与消费点)；查梦魇鞍具破损看[梦魇鞍具](#梦魇鞍具)。
- 重要副作用：安装不消耗耐久；只有「无执行者的强制卸鞍」（牛死亡、服从度过低甩鞍）会让鞍具掉耐久；鞍角卸鞍只消耗鞍角自身 1 次。梦魇鞍具耐久耗尽时不消失，而是变成可修理的破损状态。[耐久回调](../../../raw/current/scripts/prefabs/saddle.lua#L2-L9)、[破损](../../../raw/current/scripts/prefabs/saddle.lua#L17-L35)
- 外观与接线：普通、闪亮和战争鞍具换肤时会更新物品动画、物品图和鞍的替换符号，详见[鞍具皮肤](#鞍具皮肤)。牛本体的驯化、服从和骑乘见 [[reference/prefabs/beefalo]]，鞍角的武器伤害走 `weapon` 组件。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `saddle_basic`／`saddle_war`／`saddle_race`／`saddle_wathgrithr`／`saddle_shadow` | 五个都走 `MakeSaddle(name, data)`：内部 `fn()` 做 Transform／AnimState／Network → `MakeInventoryPhysics` → bank 固定 `saddlebasic`、build 取注册名、播 `idle`（梦魇鞍具循环）→ `MakeInventoryFloatable`（各档参数）→ 附加 tag（战争／战斗／梦魇带 `combatmount`，梦魇另带 `show_broken_ui`）→ `SetPristine` → 端分界；主模拟挂 `inspectable`、`inventoryitem`、`SetupSaddler()`、`finiteuses`（`forgerepairable` 为真时不接 `OnUsedUp`），再跑可选 `postinit`。[MakeSaddle](../../../raw/current/scripts/prefabs/saddle.lua#L256-L322) | **工厂是循环外的普通函数，`Prefab(name, fn, assets, data.prefabs)` 在函数体内执行一次、由文件尾部五次 `MakeSaddle` 调用展开**，所以 source_index 没有这五个 `Prefab("...")` 的字面命中。[展开点](../../../raw/current/scripts/prefabs/saddle.lua#L407-L412) |
| `saddle_shadow_fx` | 同文件 `ShadowSaddleFx`，注册在五个鞍具之后 | FX 注册，不是鞍具；归 [[reference/prefabs/saddle_shadow_fx]]。[注册](../../../raw/current/scripts/prefabs/saddle.lua#L413-L413) |
| `saddlehorn` | `fn()`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank／build `saddlehorn`、播 `idle` → tag `weapon` → `MakeInventoryFloatable(inst, "med")` → `SetPristine`；主模拟 `weapon`（伤害与 `attackwear=3`）、`unsaddler` 标记、`finiteuses`（10 次、`ACTIONS.UNSADDLE` 每次 1）、`inspectable`、`inventoryitem`、`equippable`（换手部符号）、`MakeHauntableLaunch`。[L38-L67](../../../raw/current/scripts/prefabs/saddlehorn.lua#L38-L67) | 无 `saddler`；只提供 `unsaddler` 标记与 `UNSADDLE` 消耗；是武器也是工具。 |

**名称核验**：`SADDLE_BASIC`＝**鞍具**、`SADDLE_RACE`＝**闪亮鞍具**、`SADDLE_WAR`＝**战争鞍具**、`SADDLE_WATHGRITHR`＝**战斗鞍具**、`SADDLE_SHADOW`＝**梦魇鞍具**、`SADDLEHORN`＝**鞍角**，六个 `NAMES` 键各命中一次。[基本／闪亮](../../../raw/current/scripts/languages/chinese_s.po#L351680-L351687)、[梦魇／战争／战斗](../../../raw/current/scripts/languages/chinese_s.po#L351690-L351702)、[鞍角](../../../raw/current/scripts/languages/chinese_s.po#L351675-L351677)

| 配方 | 材料 | 科技／站点 |
|---|---|---|
| `saddle_basic` | `beefalowool`×4、`pigskin`×4、`goldnugget`×4 | `TECH.SCIENCE_TWO`。[配方](../../../raw/current/scripts/recipes.lua#L682-L682) |
| `saddle_war` | `rabbit`×4、`steelwool`×4、`log`×10 | `TECH.SCIENCE_TWO`。[配方](../../../raw/current/scripts/recipes.lua#L683-L683) |
| `saddle_race` | `livinglog`×2、`silk`×4、`butterflywings`×68 | `TECH.SCIENCE_TWO`；`68` 是源码字面值，不是笔误转录。[配方](../../../raw/current/scripts/recipes.lua#L684-L684) |
| `saddle_wathgrithr` | `goldnugget`×4、`marble`×3、`feather_robin_winter`×6 | `TECH.NONE`，`builder_skill = "wathgrithr_beefalo_saddle"`（女武神技能解锁）。[配方](../../../raw/current/scripts/recipes.lua#L194-L194) |
| `saddle_shadow` | `shadowheart_infused`×1、`horrorfuel`×8、`dreadstone`×8、`voidcloth`×5 | `TECH.SHADOWFORGING_TWO`、`station_tag = "shadow_forge"`、`nounlock`。[配方](../../../raw/current/scripts/recipes.lua#L874-L874) |
| `saddlehorn` | `twigs`×2、`boneshard`×2、`feather_crow`×1 | `TECH.SCIENCE_TWO`；只作为成品，不是其它配方的材料。[配方](../../../raw/current/scripts/recipes.lua#L681-L681) |

### 鞍具皮肤

表中前三个物品皮肤的 `base_prefab` 均为 `saddle_basic`，宿主皮肤表也一并列出。它们沿用普通鞍具的速度倍率 ×1.4、5 次耐久、空手骑乘攻击加成 0 和减伤 0。[宿主列表](../../../raw/current/scripts/prefabskins.lua#L1703-L1708)、[普通鞍具数据](../../../raw/current/scripts/prefabs/saddle.lua#L324-L331)、[调值](../../../raw/current/scripts/tuning.lua#L402-L410)、[默认减伤](../../../raw/current/scripts/components/saddler.lua#L53-L55)

Steam build 27075228 为闪亮鞍具和战争鞍具[首次建立皮肤列表](../../../raw/current/scripts/prefabskins.lua#L1709-L1716)。两项新注册均为 `item`，`rarity` 为 `Loyal`，`release_group` 为 188。[旧版列表](../../../raw/archive/build-26797476/scripts/prefabskins.lua#L1661-L1670)

| 皮肤注册 | 简中显示名 | 动画 build 与宿主 |
|---|---|---|
| `saddle_basic_western` | 驭牛鞍 | `saddle_basic_western`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11223-L11231)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L410570-L410572) |
| `saddle_basic_yotb` | 喜庆鞍具 | `saddle_basic_yotb`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11233-L11241)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L410575-L410577) |
| `saddle_basic_yotbalt` | 喜庆鞍具 | 仍用 `saddle_basic_yotb`。独立注册用 `build_name_override` 指向同一 build，初始化也传这个 build。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11243-L11252)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L410580-L410582) |
| `saddle_race_advent` | 猛冲者鞍具（`STRINGS.SKIN_NAMES.saddle_race_advent`） | 与注册名同名，`base_prefab` 为闪亮鞍具 `saddle_race`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11254-L11262)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L410585-L410587) |
| `saddle_war_advent` | 节日王座鞍具（`STRINGS.SKIN_NAMES.saddle_war_advent`） | 与注册名同名，`base_prefab` 为战争鞍具 `saddle_war`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11264-L11272)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L410590-L410592) |

- **地面与物品栏**：`saddle_basic_init_fn` 调 `basic_init_fn`，用对应 build 换物品动画，物品图按 `GetSkinName()` 选取。它还用物品 GUID 和同一 build 调 `saddler:SetSwaps`。清除皮肤时恢复普通 build、默认物品图和无皮肤 GUID 的 `swap_saddle`。[物品外观](../../../raw/current/scripts/prefabskin.lua#L106-L141)、[鞍具回调](../../../raw/current/scripts/prefabskin.lua#L2031-L2038)、[替换字段](../../../raw/current/scripts/components/saddler.lua#L27-L31)
- **闪亮与战争鞍具**：两项注册的 `init_fn` 分别调用 `saddle_race_init_fn`、`saddle_war_init_fn`，`CreatePrefabSkin` 按宿主名绑定 `saddle_race_clear_fn`、`saddle_war_clear_fn`。初始化先调 `basic_init_fn`，再调 `saddler:SetSwaps(build_name, "swap_saddle", inst.GUID)`。清除时先用 `basic_clear_fn` 恢复各自的默认 build 和物品图，再用同一默认 build 调 `SetSwaps`，保留 `swap_saddle`，省略第三个参数使 `skin_guid` 变为 `nil`。直接调用前需确认主模拟已添加 `saddler`。[绑定](../../../raw/current/scripts/prefabskin.lua#L4157-L4159)、[回调](../../../raw/current/scripts/prefabskin.lua#L2039-L2054)、[主模拟](../../../raw/current/scripts/prefabs/saddle.lua#L291-L302)
- **装到牛背与骑乘**：`Rideable:SetSaddle` 在成功装鞍时读 `GetSkinBuild()`，存在 build 就用鞍的 GUID 执行 `OverrideItemSkinSymbol`，否则走 `saddler` 的普通符号覆盖。`GetSkinBuild()` 通过 `GetBuildForItem` 读取 `build_name_override`。上牛时 `Rider:Mount` 按 `saddler.skin_guid` 选择皮肤覆盖或普通覆盖，两者都读取 `swapbuild` 和 `swapsymbol`。[装鞍](../../../raw/current/scripts/components/rideable.lua#L136-L153)、[build 查询](../../../raw/current/scripts/entityscript.lua#L830-L838)、[覆盖取值](../../../raw/current/scripts/skinsutils.lua#L131-L138)、[骑乘](../../../raw/current/scripts/components/rider.lua#L81-L103)

## 关键流程

从候选动作、安装门到数值消费与耐久结算的完整顺序；鞍角另列。

### 骑乘与鞍具总则

这是本批「鞍具装备与骑乘」的共享主章节；[[reference/prefabs/beef-bell]] 与 [[reference/prefabs/beefalo]] 只引用这里的接口与顺序。

1. **候选动作**：玩家物品带 `saddler` 组件时，对一个带 `saddleable` tag 且不带 `dogrider_only` 的目标插入 `ACTIONS.SADDLE`（priority 1）；`saddleable` tag 由 `rideable` 组件在构造时加到宿主身上，所以「有这个 tag」不等于「当前允许装」。[动作入口](../../../raw/current/scripts/componentactions.lua#L1711-L1715)、[tag](../../../raw/current/scripts/components/rideable.lua#L54-L70)
2. **动作结算**：`SADDLE.fn` 拒绝目标战斗中（`TARGETINCOMBAT`）、目标死亡、物品拟态；通过后推 `saddle` 事件、从背包 `RemoveItem`、调 `target.components.rideable:SetSaddle(doer, invobject)`。[SADDLE.fn](../../../raw/current/scripts/actions.lua#L4175-L4189)
3. **安装门**：`SetSaddle` 先处理旧鞍（清 `swap_saddle` 符号、`RemoveChild`、`ReturnToScene`、推 `unequipped`、抛出点取牛当前位置并把 `y` 置 3（世界坐标）、`canride=false`），再看 `self.saddleable`：为真才 `AddChild`、`RemoveFromScene`、推 `equipped`、覆盖 `swap_saddle` 符号、`canride=true`；为假则把**新**鞍甩出并让牛对执行者 `SuggestTarget`。[SetSaddle](../../../raw/current/scripts/components/rideable.lua#L113-L164)
4. **`saddleable` 来源**：牛在 `obediencedelta` 时按 `data.new >= TUNING.BEEFALO_SADDLEABLE_OBEDIENCE`（0.1）设置；读档时 `domesticatable:OnLoad` 先归零再 `DeltaObedience`，因此会重算一次。低于 0.1 时安装会被甩鞍，而不是动作不可见。[牛侧](../../../raw/current/scripts/prefabs/beefalo.lua#L661-L664)、[阈值](../../../raw/current/scripts/tuning.lua#L906-L908)
5. **上牛**：`ACTIONS.MOUNT` 先看战斗状态（目标有战斗目标时，只有鞍带 `combatmount` 才允许），再要求 `rideable.canride`、未死、未冻结、未拴、未被骑；`rider:Mount` 另测 `TestObedience()`（牛要求 0.5）与 `TestRider`，通过后才把鞍的 `swap_saddle` 与 FX 转到骑手、把牛挂为子实体并 `SetRider`。[MOUNT.fn](../../../raw/current/scripts/actions.lua#L4142-L4166)、[Mount](../../../raw/current/scripts/components/rider.lua#L67-L108)、[服从阈值](../../../raw/current/scripts/tuning.lua#L906-L908)
6. **骑乘中的消费点**：速度倍率只在 `rider:IsRiding()` 时乘进 `locomotor`；伤害加成只在骑手**空手（坐骑）**攻击分支加到 `basedamage`，并叠鞍的 `damagetypebonus`／`planardamage`（持武器分支改用武器伤害，不读鞍）；减伤在牛受击时读 `rideable.saddle`，与是否被骑无关。[速度](../../../raw/current/scripts/components/locomotor.lua#L179-L186)、[伤害](../../../raw/current/scripts/components/combat.lua#L922-L929)、[减伤](../../../raw/current/scripts/components/combat.lua#L634-L641)
7. **存档顺序**：鞍具由 `domesticatable:OnSave` 内的 `rideable:OnSaveDomesticatable` 存成 `saddle` 的 save record；读档时 `domesticatable:OnLoad` **先**恢复服从、**再**调 `rideable:OnLoadDomesticatable` 生成鞍，源码注释明确要求 domesticatable 先于 rideable 读档。[存档](../../../raw/current/scripts/components/domesticatable.lua#L216-L245)、[鞍记录](../../../raw/current/scripts/components/rideable.lua#L215-L233)

### 安装与替换

- **已带鞍**：`SetSaddle` 总会先卸下旧鞍；一次只保留一个。用 SADDLE 动作替换时 `doer` 非 nil，旧鞍只会被 `FlingItem` 甩出，不会触发耐久消耗。[替换](../../../raw/current/scripts/components/rideable.lua#L113-L134)
- **装不上**：`saddleable` 为假时新鞍被甩到牛附近，且牛对执行者 `SuggestTarget`；这不是「动作失败」，物品已经离开背包，需要自己捡回。[失败分支](../../../raw/current/scripts/components/rideable.lua#L158-L162)
- **战斗中**：目标有战斗目标时 `SADDLE.fn` 直接返回 `TARGETINCOMBAT`；`UNSADDLE` 同理。[门禁](../../../raw/current/scripts/actions.lua#L4175-L4204)
- **骑乘中更换**：动作链没有针对「执行者正在骑乘」的专门禁令；被骑的牛已被 `RemoveFromScene`，通常不可再被选中。给另一头牛上鞍、或在骑乘中卸鞍的实机可达性未运行验证。[挂载与移除场景](../../../raw/current/scripts/components/rider.lua#L67-L108)
- **鞍槽与骑手**：`rideable.saddle` 是唯一数据源；骑手的 `rider:GetSaddle()` 只是镜像，`saddlechanged` 事件同步。改动鞍槽时不能只改镜像，否则速度／伤害读不到鞍。[rider 镜像](../../../raw/current/scripts/components/rider.lua#L1-L60)

### 卸下、耐久与损坏

| 路径 | 调用与结果 | 耐久 | 证据 |
|---|---|---|---|
| 鞍角卸鞍（UNSADDLE） | 物品带 `unsaddler`、目标 `saddled`、非右键 → `ACTIONS.UNSADDLE`（priority 3，`rmb=false`）→ `SetSaddle(doer, nil)`；SGwilson 播 21 帧动作，第 15 帧 `PerformBufferedAction` | **不扣鞍具耐久**；鞍角经 `finiteuses` 的 `UNSADDLE` 消耗扣 1 次（10 次用尽后 `inst.Remove`） | [动作入口](../../../raw/current/scripts/componentactions.lua#L1892-L1896)、[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7776-L7807)、[消耗](../../../raw/current/scripts/prefabs/saddlehorn.lua#L48-L52) |
| 强制甩鞍 | `SetSaddle(nil, nil)`：牛死亡、`shake_off_saddle` 状态（服从度 < `BEEFALO_KEEP_SADDLE_OBEDIENCE=0.4` 时在 idle／alert 超时随机进入） | `saddle:ListenForEvent("on_landed", OnSaddleDiscard)` 落地后 `finiteuses:Use()`，**扣 1 次** | [死亡](../../../raw/current/scripts/components/rideable.lua#L72-L74)、[甩鞍状态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L225-L239)、[判定](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L152-L155)、[回调](../../../raw/current/scripts/components/rideable.lua#L44-L50) |
| 普通鞍具用尽 | `OnUsedUp`：生成 `ground_chunks_breaking`，然后 `inst:Remove()` | 物品消失，不返还材料 | [OnUsedUp](../../../raw/current/scripts/prefabs/saddle.lua#L6-L9) |
| 梦魇鞍具用尽 | `MakeForgeRepairable` 接管 `onfinished`：生成 `slurper_respawn`、移除 `saddler`、播 `broken`、加 `broken` tag、名字覆盖为 `BROKEN_FORGEDITEM` | 物品保留；用 `voidcloth` 修复后 `SetupSaddler()` 复原并去掉 `broken` | [破损](../../../raw/current/scripts/prefabs/saddle.lua#L17-L35)、[接线](../../../raw/current/scripts/prefabs/saddle.lua#L402-L402)、[工厂](../../../raw/current/scripts/standardcomponents.lua#L1644-L1672) |

- 耐久只有「被甩落」这一条消耗路径：`finiteuses` 没有登记 SADDLE／UNSADDLE 的消耗，`saddler:SetDiscardedCallback(OnDiscarded)` 是唯一回调。[配置](../../../raw/current/scripts/prefabs/saddle.lua#L243-L254)
- 鞍角自身：`finiteuses:SetMaxUses(10)`、`SetOnFinished(inst.Remove)`、`SetConsumption(ACTIONS.UNSADDLE, 1)`；消耗发生在 `bufferedaction` 的 `invobject:OnUsedAsItem` 阶段。[L48-L52](../../../raw/current/scripts/prefabs/saddlehorn.lua#L48-L52)、[统一入口](../../../raw/current/scripts/bufferedaction.lua#L24-L34)

### 骑乘属性与消费点

| 鞍具 | 速度倍率 | 空手骑乘攻击加成 | 减伤 | 耐久 | 其它 |
|---|---:|---:|---:|---:|---|
| `saddle_basic` 鞍具 | ×1.4 | +0 | 0 | 5 | 无额外 tag |
| `saddle_war` 战争鞍具 | ×1.25 | +16 | 0 | 8 | `combatmount`：目标战斗中也可上牛 |
| `saddle_race` 闪亮鞍具 | ×1.55 | +0 | 0 | 8 | 无 `combatmount` |
| `saddle_wathgrithr` 战斗鞍具 | ×1.3 | +5 | 0.4×`multiplayer_armor_absorption_modifier` | 6 | `combatmount`；女武神技能配方 |
| `saddle_shadow` 梦魇鞍具 | ×1.45 | +0 | 0.6×`multiplayer_armor_absorption_modifier` | 12 | 平面防御 15、平面伤害 18、对月阵营 ×1.1、受暗影伤害 ×0.9、`show_broken_ui` |

- 数值来源：基本／战争／闪亮在 `tuning.lua` 的 `SADDLE_*` 段，战斗／梦魇在同文件的扩展段；表里是定义值，实际速度还受骑手与其它倍率相乘。[基本三档](../../../raw/current/scripts/tuning.lua#L402-L412)、[战斗](../../../raw/current/scripts/tuning.lua#L8119-L8122)、[梦魇](../../../raw/current/scripts/tuning.lua#L8489-L8496)
- **伤害加成只给空手骑乘**：`Combat:CalcDamage` 只在 `weapon == nil` 且 `rider:IsRiding()` 的分支读 `rider:GetSaddle()`，把 `saddler:GetBonusDamage()` 加进 `basedamage`，再叠 `damagetypebonus`／`SpDamageUtil`；持武器或未骑乘时这段不执行。[伤害](../../../raw/current/scripts/components/combat.lua#L922-L929)
- **减伤给牛**：牛受击时读 `rideable.saddle`，调 `saddler:ApplyDamage`：先按鞍的 `damagetyperesist` 乘类型抗性，再扣 `absorbpercent`，平面伤害再减 `planardefense`。这套只保护牛，不保护骑手。[ApplyDamage](../../../raw/current/scripts/components/saddler.lua#L61-L90)、[受击](../../../raw/current/scripts/components/combat.lua#L634-L641)
- **速度倍率只给骑手**：`ServerGetSpeedMultiplier` 在 `rider:IsRiding()` 时乘 `saddler:GetBonusSpeedMult()`；空鞍或被甩下后不生效。[速度](../../../raw/current/scripts/components/locomotor.lua#L179-L186)
- **鞍的额外组件**：梦魇鞍具的 `planardamage`／`planardefense`／`damagetypebonus`／`damagetyperesist` 都挂在鞍具物品上，由 `postinit` 添加；`planardamage`／`damagetypebonus` 随骑手空手攻击结算，`planardefense`／`damagetyperesist` 随牛受击结算。[接线](../../../raw/current/scripts/prefabs/saddle.lua#L383-L402)

### 梦魇鞍具

- **获取**：暗影锻炉配方（`station_tag = "shadow_forge"`、`TECH.SHADOWFORGING_TWO`、`nounlock`），材料见配方表；没有牛铃式的诅咒或复活效果，本页不写「暗影伤害惩罚」。[配方](../../../raw/current/scripts/recipes.lua#L874-L874)
- **外观与 FX**：`commoninit` 用 bank `saddle_shadow`、红色符号光照、轻覆盖与 `hat_voidcloth` build；装备时生成 `saddle_shadow_fx` 并 `SetOwner(owner)`，卸下时移除；骑手 `Mount` 时把 FX 的 owner 切到骑手。[接线](../../../raw/current/scripts/prefabs/saddle.lua#L39-L53)、[骑手切换](../../../raw/current/scripts/components/rider.lua#L98-L107)
- **破损**：耐久耗尽走 `MakeForgeRepairable` 的 `_onbroken`，不执行普通 `OnUsedUp`；破损时移除 `saddler`，所以不能装、也不提供速度／减伤，直到用 `voidcloth` 修好。[破损](../../../raw/current/scripts/prefabs/saddle.lua#L17-L35)、[修复](../../../raw/current/scripts/prefabs/saddle.lua#L28-L35)
- **界面**：`show_broken_ui` tag 让物品格显示破损条；`broken` tag 与 `inspectable.nameoverride` 共同给出破损名称。[tag](../../../raw/current/scripts/prefabs/saddle.lua#L372-L372)、[物品格](../../../raw/current/scripts/widgets/itemtile.lua#L101-L101)

## 鞍角

- **只此一件卸鞍工具**：组件集合里只有 `unsaddler` 标记（空组件），`componentactions.unsaddler` 靠它给 `saddled` 目标插入 `UNSADDLE`；没有别的物品提供该组件。[组件](../../../raw/current/scripts/components/unsaddler.lua#L1-L5)、[动作](../../../raw/current/scripts/componentactions.lua#L1892-L1896)
- **武器属性**：`weapon:SetDamage(TUNING.SADDLEHORN_DAMAGE)`（`wilson_attack*.5`）、`attackwear=3`；`equippable` 只改手上符号，不提供防御。[属性](../../../raw/current/scripts/prefabs/saddlehorn.lua#L42-L44)、[数值](../../../raw/current/scripts/tuning.lua#L378-L378)
- **10 次寿命**：每次 `UNSADDLE` 扣 1，耗尽 `inst.Remove`；鞍具本身不因这次卸鞍掉耐久。[寿命](../../../raw/current/scripts/prefabs/saddlehorn.lua#L48-L52)
- **配方位置**：独立成品，材料为树枝／骨头碎片／乌鸦羽毛，`TECH.SCIENCE_TWO`；不是其它配方的中间材料（`recipes.lua` 中无第二处 `Ingredient("saddlehorn", ...)`）。[配方](../../../raw/current/scripts/recipes.lua#L681-L681)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：saddler（鞍具） | 存 `bonusdamage`／`speedmult`／`absorbpercent`／`swapbuild`／`swapsymbol`／`discardedcb` | 仅主模拟；每一个鞍具一个实例 | [[reference/components/saddler#关键接口]]；[SetupSaddler](../../../raw/current/scripts/prefabs/saddle.lua#L243-L254) |
| 组件：unsaddler（鞍角） | 空标记，供动作选择器识别「可卸鞍」 | 仅主模拟；无字段与方法 | [[reference/components/unsaddler#关键接口]]；[组件](../../../raw/current/scripts/components/unsaddler.lua#L1-L5) |
| 组件：rideable（牛） | `SetSaddle`／`SetSaddleable`／`IsSaddled`／`canride`／`OnSaveDomesticatable` | 仅主模拟；`canride` 与 `saddled` 是 netvar 驱动的 tag | [[reference/components/rideable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/beefalo.lua#L1197-L1201) |
| 组件：rider（玩家） | 骑乘后镜像 `saddle`，读速度与伤害的入口 | 仅主模拟；`Mount` 前测服从与自定义 rider test | [[reference/components/rider#关键接口]]；[Mount](../../../raw/current/scripts/components/rider.lua#L67-L108) |
| 组件：domesticatable（牛） | 存档顺序的宿主：先服从、后鞍 | 仅主模拟；`OnLoad` 中恢复 `obedience` 再调 `rideable:OnLoadDomesticatable` | [[reference/components/domesticatable#关键接口]]；[存读](../../../raw/current/scripts/components/domesticatable.lua#L216-L245) |
| 组件：finiteuses（双方） | 鞍具的「甩落扣 1」、鞍角的「每次卸鞍扣 1」 | 仅主模拟；鞍具用尽走 `OnUsedUp`／梦魇走 `_onbroken` | [[reference/components/finiteuses#关键接口]]；[鞍具](../../../raw/current/scripts/prefabs/saddle.lua#L304-L310)、[鞍角](../../../raw/current/scripts/prefabs/saddlehorn.lua#L48-L52) |
| 组件：planardamage／planardefense／damagetypebonus／damagetyperesist（梦魇） | 给骑手加平面伤害与对月增伤，给牛加平面防御与暗影减伤 | 仅主模拟；破损时随 `saddler` 一起失效（组件仍在物品上，但鞍不可装） | [接线](../../../raw/current/scripts/prefabs/saddle.lua#L383-L402) |
| SG／状态：`SGwilson` 的 `unsaddle` | 21 帧动作，第 15 帧执行缓冲动作 | 玩家侧 | [状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7776-L7807) |
| FX：`saddle_shadow_fx` | 梦魇鞍具装备／卸下、骑手上下牛时切 owner | 服务端代理 + 客户端本地帧 | [[reference/prefabs/saddle_shadow_fx]]；[接线](../../../raw/current/scripts/prefabs/saddle.lua#L39-L53) |

## 典型接入

### 给自定义物品补一条鞍具槽

- 前提与选择：物品工厂已经提供 `inspectable`／`inventoryitem`；只补 `saddler`＋`finiteuses` 就能被原版 `SADDLE` 动作识别。不要给鞍具加 `equippable`，原版读的是 `saddler` 字段，不是玩家装备槽。
- 生效与撤销：对示例中的无皮肤鞍具，`SetSwaps(build, "swap_saddle")` 决定牛身上的外观；`SetDiscardedCallback` 必须接，否则被甩落时不会掉耐久；`finiteuses` 用尽要自己决定消失还是破损。
- 原版依据：见[安装与替换](#安装与替换)与[卸下耐久与损坏](#卸下耐久与损坏)；工厂顺序见 [saddle.lua](../../../raw/current/scripts/prefabs/saddle.lua#L243-L322)。

```lua
-- modmain.lua：给自定义鞍具补 saddler 与耐久（仅服务端）
AddPrefabPostInit("my_saddle", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end

    inst:AddComponent("saddler")
    inst.components.saddler:SetBonusDamage(16)
    inst.components.saddler:SetBonusSpeedMult(1.25)
    inst.components.saddler:SetSwaps(inst.AnimState:GetBuild(), "swap_saddle")
    inst.components.saddler:SetDiscardedCallback(function(item)
        item.components.finiteuses:Use()
    end)

    inst:AddComponent("finiteuses")
    inst.components.finiteuses:SetMaxUses(8)
    inst.components.finiteuses:SetUses(8)
    inst.components.finiteuses:SetOnFinished(function(item)
        GLOBAL.SpawnPrefab("ground_chunks_breaking")
            .Transform:SetPosition(item.Transform:GetWorldPosition())
        item:Remove()
    end)
end)
```

- 调整与验证：自定义鞍若想走梦魇式「破损可修」，改用 `GLOBAL.MakeForgeRepairable`，并像原版一样在 `forgerepairable` 为真时不要接 `SetOnFinished`。示例未运行游戏。

## 常见陷阱与限制

- **误区：装上鞍就掉耐久。** 原版只有无执行者的强制卸鞍才 `finiteuses:Use()` 扣鞍具耐久。**替换鞍不使用鞍角**：`SADDLE.fn` 直接把新鞍交给 `rideable:SetSaddle(doer, invobject)`，旧鞍被甩出但不扣耐久；**用鞍角卸鞍**时消耗的是鞍角自身 1 次（`finiteuses:SetConsumption(ACTIONS.UNSADDLE, 1)`），鞍具耐久不变。[耐久回调](../../../raw/current/scripts/prefabs/saddle.lua#L2-L4)、[替换](../../../raw/current/scripts/components/rideable.lua#L113-L134)、[SADDLE／UNSADDLE](../../../raw/current/scripts/actions.lua#L4175-L4204)、[鞍角消耗](../../../raw/current/scripts/prefabs/saddlehorn.lua#L48-L52)
- **误区：`saddleable` tag 等于可装。** tag 由 `rideable` 构造时添加；真正决定是否接收新鞍的是 `rideable.saddleable` 布尔（服从度 ≥0.1 才为真），不满足时新鞍被甩出并激怒牛。[tag](../../../raw/current/scripts/components/rideable.lua#L54-L70)、[判定](../../../raw/current/scripts/components/rideable.lua#L136-L162)
- **边界：耐久降低来自服从度，而不是战斗。** 服从度低于 0.4 时牛会在 idle／alert 超时进入 `shake_off_saddle`，把鞍甩掉并扣 1 次；0.4 与 0.1 都是定义值，不是玩家可见百分比。[阈值](../../../raw/current/scripts/tuning.lua#L906-L908)、[状态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L152-L155)
- **边界：鞍具的属性只在该用的位置结算。** 速度与空手攻击加成只在骑乘时生效，减伤在牛受击时生效；写成「装上就加移动速度」或「骑手也吃鞍的减伤」都不对。[速度](../../../raw/current/scripts/components/locomotor.lua#L179-L186)、[减伤](../../../raw/current/scripts/components/combat.lua#L634-L641)
- **边界：梦魇鞍具没有诅咒。** 「暗影」体现在配方、光照、平面属性与破损修理上；诅咒与复活链在阴郁牛铃页。[梦魇属性](../../../raw/current/scripts/prefabs/saddle.lua#L365-L404)、[阴郁铃](../../../raw/current/scripts/prefabs/beef_bell.lua#L277-L283)
- **边界：`saddle_race` 的 `butterflywings` 数量是 68。** 这是 `recipes.lua` 的字面值，不要按「蝴蝶翅膀×6」或「×8」改写。[配方](../../../raw/current/scripts/recipes.lua#L684-L684)

## 验证记录

- 整页基线为 Steam build 26474873。本次按 Steam build 26797476 → 27075228 局部核验[鞍具皮肤](#鞍具皮肤)中闪亮与战争鞍具的宿主列表、皮肤注册、简中名、换肤回调及牛背与骑手的符号覆盖。26797476 已核验普通鞍具皮肤的注册、宿主、名称、基础调值和地面／物品栏／牛背／骑乘外观接线。
- 源码审阅：2026-11-17，Steam buildid 26474873；通读 `saddle.lua` 全文、`saddlehorn.lua` 全文、`saddler`／`unsaddler`／`rideable`／`rider`／`domesticatable` 相关段、`actions.lua` 的 SADDLE／UNSADDLE／MOUNT、`componentactions` 两处入口、`SGwilson` 的 unsaddle 状态、`SGBeefalo` 的甩鞍段、`combat`／`locomotor` 的消费点、`finiteuses`／`bufferedaction`／`standardcomponents` 的修理工厂、`recipes`／`tuning` 与名称键。
- 未覆盖：各皮肤的实际显示与换肤交互、骑乘中替换鞍的实机可达性、鞍具被甩进海里后的落地与耐久结算、梦魇鞍具破损后修理的实际 UI 流程、多人同时给同一头牛上鞍的时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 牛本体与驯化／骑乘：[[reference/prefabs/beefalo]]
- 牛铃与绑定：[[reference/prefabs/beef-bell]]
- 梦魇鞍具 FX：[[reference/prefabs/saddle_shadow_fx]]
- 组件：[[reference/components/saddler]]、[[reference/components/unsaddler]]、[[reference/components/rideable]]、[[reference/components/rider]]、[[reference/components/domesticatable]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
