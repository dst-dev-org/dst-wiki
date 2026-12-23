---
title: "帐篷与遮阳篷"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "固定睡眠建筑。帐篷允许黄昏和夜间进入，遮阳篷允许白天进入。两者共用玩家睡眠状态和每秒结算，每次有效唤醒扣 1 次耐久。"
aliases: ["tent", "siestahut", "帐篷", "遮阳篷", "帐篷睡觉", "遮阳篷降温", "帐篷使用次数", "tent_placer", "siestahut_placer", "tent_an", "tent_ancient", "tent_beach", "tent_chess", "tent_circus", "tent_kid", "tent_leaf", "tent_spider", "siestahut_cawnival", "siestahut_mystical", "siestahut_swamp"]
tags: [prefab, building, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tent.lua", "languages/chinese_s.po", "recipes.lua", "tuning.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/sleepingbag.lua", "components/sleepingbaguser.lua", "components/finiteuses.lua", "components/lootdropper.lua", "components/moisture.lua", "componentutil.lua", "entityscript.lua", "components/workable.lua", "components/burnable.lua", "standardcomponents.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 帐篷与遮阳篷

## 快速判断

- **入睡时段。** 这两种固定建筑共用玩家的 `tent` 状态。帐篷接受非白天，遮阳篷接受白天。进入时还检查燃烧、近处危险与至少 25 饥饿，预备动作到第 6 帧再检查目标仍可用。[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12573-L12632)、[饥饿阈值](../../../raw/current/scripts/tuning.lua#L2069-L2072)
- **每秒效果。** 两者的床具基础值均为生命 +2、理智 +1，帐篷每次扣 1 饥饿，遮阳篷扣 1/3。帐篷只对低于 40 的体温升温，遮阳篷只对高于 40 的体温降温，符合条件时每次变 1。人物倍率、饥饿、装备和数值上限影响实际结算。[床具配置](../../../raw/current/scripts/prefabs/tent.lua#L182-L188)、[变体](../../../raw/current/scripts/prefabs/tent.lua#L205-L235)、[体温回调](../../../raw/current/scripts/prefabs/tent.lua#L125-L136)、[计时与基准](../../../raw/current/scripts/tuning.lua#L3083-L3094)、[人物结算](../../../raw/current/scripts/components/sleepingbaguser.lua#L79-L107)
- **耐久。** 两种建筑都新建即有 15 次。已建立占用后有效唤醒才扣 1，睡眠期间的每秒恢复不扣次数。末次耗尽使未焦本体失去持久化并在销毁动画结束后移除。[次数](../../../raw/current/scripts/tuning.lua#L2354-L2356)、[占用与清理](../../../raw/current/scripts/components/sleepingbag.lua#L61-L85)、[唤醒与耗尽](../../../raw/current/scripts/prefabs/tent.lua#L66-L74)、[扣次](../../../raw/current/scripts/prefabs/tent.lua#L93-L102)

## 注册与构造

| 注册名 | 工厂与差异 | 命名及配方 |
|---|---|---|
| `tent` 帐篷 | `tent` 经 `common_fn` 建筑构造，用 `tent` bank／build，睡中播放循环动画和两路周期声音，床具相位默认 `night`。[工厂](../../../raw/current/scripts/prefabs/tent.lua#L205-L219)、[声轨](../../../raw/current/scripts/prefabs/tent.lua#L16-L35)、[相位默认值](../../../raw/current/scripts/components/sleepingbag.lua#L35-L42)、[注册](../../../raw/current/scripts/prefabs/tent.lua#L240-L241) | 简中「帐篷」。科学二，6 蛛丝、4 树枝、3 绳子。[PO](../../../raw/current/scripts/languages/chinese_s.po#L353125-L353127)、[配方](../../../raw/current/scripts/recipes.lua#L578-L579) |
| `siestahut` 遮阳篷 | `siestahut` 经同一构造，使用 `siesta_canopy` bank／build，多 `siestahut` 标签，床具相位设 `day`，没有帐篷的睡中循环与声音配置。[工厂及注册](../../../raw/current/scripts/prefabs/tent.lua#L222-L243) | 简中「遮阳篷」。科学二，2 蛛丝、4 木板、3 绳子。[PO](../../../raw/current/scripts/languages/chinese_s.po#L352175-L352177)、[配方](../../../raw/current/scripts/recipes.lua#L578-L579) |
| `tent_placer`、`siestahut_placer` | 各自是同厂建造预览，使用各自 `idle` 动画。[返回](../../../raw/current/scripts/prefabs/tent.lua#L240-L243) | 图纸沿 [[reference/prefabs/blueprints]]。 |

共同构造在 `SetPristine` 前完成网络实体、半径 1 障碍物、地图图标、`tent`／`structure` 标签与覆雪准备。主模拟再挂检查、锤击、返料、有限次数与睡眠，接大型结构可燃、中型传火、覆雪、月雹累积和工作作祟 helper。[共同构造](../../../raw/current/scripts/prefabs/tent.lua#L138-L168)、[服务端接线](../../../raw/current/scripts/prefabs/tent.lua#L170-L202)

## 关联机制导航

| 对象 | 设施接入 | 入口与证据 |
|---|---|---|
| `sleepingbag`、`sleepingbaguser`、`moisture` | 床具记录占用、相位与收益参数，玩家侧安排周期任务。床具 `dryingrate` 为 1，玩家湿度组件在有该值时采用负的床具速率作为基础，仍继续执行后续干燥计算。 | [[reference/components/sleepingbag#占用与唤醒]]、[[reference/components/sleepingbaguser#每次结算与退出]]、[设施参数](../../../raw/current/scripts/prefabs/tent.lua#L182-L188)、[读取床具速率](../../../raw/current/scripts/components/moisture.lua#L304-L307)、[湿度结算](../../../raw/current/scripts/components/moisture.lua#L345-L360) |
| `SLEEPIN` 与玩家 SG | 场景候选由玩家、`insomniac` 与 `hassleeper` 等标签筛选。无随动作物品时玩家走 `tent`，第 6 帧才执行缓冲动作并进入隐藏和无敌。 | [场景候选](../../../raw/current/scripts/componentactions.lua#L803-L808)、[状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1156-L1166)、[动作](../../../raw/current/scripts/actions.lua#L2700-L2711)、[状态结算](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12605-L12663) |
| `finiteuses`、`workable`、`lootdropper`、`burnable` | 唤醒扣次和耗尽自行销毁分开处理。锤击结束走实际返料并生成木材倒塌表现，火灾由结构烧焦流程处理。 | [[reference/components/finiteuses]]、[[reference/prefabs/collapse_big]]、[锤击](../../../raw/current/scripts/prefabs/tent.lua#L40-L60)、[耗尽](../../../raw/current/scripts/prefabs/tent.lua#L66-L74)、[可燃装配](../../../raw/current/scripts/prefabs/tent.lua#L190-L198) |
| 皮肤 | 帐篷 `tent_an`、`tent_ancient`、`tent_beach`、`tent_chess`、`tent_circus`、`tent_kid`、`tent_leaf`、`tent_spider` 共用帐篷外观初始化。遮阳篷 `siestahut_cawnival`、`siestahut_mystical`、`siestahut_swamp` 走另一 build；鸦年华型在非 placer 上延迟生成挂件并使其跟随遮阳篷影子符号，清除皮肤时移除已存挂件。 | [帐篷皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12775-L12858)、[帐篷初始化](../../../raw/current/scripts/prefabskin.lua#L1514-L1515)、[遮阳篷皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11490-L11523)、[挂件生成和清除](../../../raw/current/scripts/prefabskin.lua#L1914-L1939)、[[reference/prefabs/carnival_sparkle_bush]] |

## 入睡、唤醒与拆除

- **入场的两次判断。** 初次判非白天／白天、床具燃烧、危险和饥饿。到第 6 帧还要有缓冲动作、目标有 `sleepingbag` 与 `tent`、未占用、相位门禁仍对且未燃烧。组件再以床无 `sleeper`、人物无 `sleepingbag` 建立双向关系。原版 `SLEEPIN` 返回真只表明找到了组件并调用，不能拿动作返回值替代占用检查。[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12573-L12646)、[动作返回](../../../raw/current/scripts/actions.lua#L2700-L2711)、[组件占用](../../../raw/current/scripts/components/sleepingbag.lua#L61-L72)
- **入场相位与已入睡监听。** 帐篷初次判定用 `isday`，所以黄昏可进；已睡后监听世界 `phase` 的变更，帐篷要求新相位为 `night`，遮阳篷要求新相位为 `day`。黄昏转夜不会唤醒帐篷使用者，转入白天则会。每次任务先扣饥饿，再尝试回理智，未饥饿才尝试回血，随后运行体温回调，若已饥饿再唤醒。[相位转换](../../../raw/current/scripts/components/sleepingbaguser.lua#L32-L59)、[默认相位](../../../raw/current/scripts/components/sleepingbag.lua#L35-L42)、[日相位](../../../raw/current/scripts/prefabs/tent.lua#L222-L235)、[每秒结算](../../../raw/current/scripts/components/sleepingbaguser.lua#L79-L107)
- **离场和燃烧。** 移动、受击处理、玩家死亡、锤打床具和拆除都有唤醒路径。睡者监听床具发出的 `onignite`，床具点燃时立即调用唤醒。燃烧期间挡新入睡，结构真正烧焦时默认 helper 移除睡眠组件，清理仍在占用的使用者。成功唤醒先解绑人物所指床具并停止任务，再执行设施扣次。预备动作被打断而无占用时不会扣次。[移动](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1841-L1845)、[受击](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1892-L1901)、[死亡](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2150-L2154)、[状态退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12649-L12663)、[受锤](../../../raw/current/scripts/prefabs/tent.lua#L51-L60)、[设施睡醒回调](../../../raw/current/scripts/prefabs/tent.lua#L89-L110)、[监听源](../../../raw/current/scripts/entityscript.lua#L1214-L1229)、[床具的点燃事件](../../../raw/current/scripts/components/burnable.lua#L371-L378)、[默认烧焦](../../../raw/current/scripts/standardcomponents.lua#L93-L99)、[解除与移除](../../../raw/current/scripts/components/sleepingbag.lua#L74-L93)
- **锤拆与档案。** 未焦初始 4 点工作量，焦架设为 1 点。进行锤击时先跑唤醒回调，最后一击再落料，因此返料读取的是当时剩余耐久比例。普通存档由 `finiteuses` 记录非满次数，宿主在燃烧中或焦态写 `burnt`，读档回放焦化并关闭睡眠入口，床具不保存活跃会话。[构造与锤击](../../../raw/current/scripts/prefabs/tent.lua#L170-L184)、[锤击回调](../../../raw/current/scripts/components/workable.lua#L148-L164)、[返料比例](../../../raw/current/scripts/components/lootdropper.lua#L134-L147)、[焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[耐久存读](../../../raw/current/scripts/components/finiteuses.lua#L48-L58)、[宿主存读](../../../raw/current/scripts/prefabs/tent.lua#L113-L123)、[组件先载入](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

## 验证记录

- 源码审阅：Steam build `26474873`，核对注册、简中名称、建设、睡眠进退、身体结算、耐久、烧拆与皮肤接线。
- 未覆盖：洞穴与特殊模式的实机时段表现、多人并发入场、音效资源、皮肤切换与旧档实机。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。可收放建筑另见 [[reference/prefabs/portable-tent|宿营帐篷]]，便携睡眠物品另见 [[reference/prefabs/bedroll|草席卷与毛皮铺盖]]。
