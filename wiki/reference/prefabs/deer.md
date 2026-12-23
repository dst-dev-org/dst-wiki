---
title: "无眼鹿（deer、deer_red、deer_blue）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查鹿群生成点的登记与选址、普通无眼鹿的秋季成群及冬季长角和迁徙，以及宝石鹿的法阵、脱缰和掉落。"
aliases: ["deer", "deer_red", "deer_blue", "无眼鹿", "无眼鹿群", "宝石鹿", "红宝石鹿", "蓝宝石鹿", "克劳斯的鹿", "deerspawningground", "鹿群生成点"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deer.lua", "components/deerherdspawner.lua", "prefabs/klaus.lua", "prefabs/klaus_sack.lua", "stategraphs/SGdeer.lua", "stategraphs/commonstates.lua", "components/combat.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po", "prefablist.lua", "prefabs/deerspawningground.lua", "prefabs/forest.lua", "components/klaussackspawner.lua", "components/wintersurprisespawner.lua", "map/rooms/forest/DLCrooms.lua", "map/rooms/forest/terrain_noise.lua", "components/retrofitforestmap_anr.lua", "map/graphnode.lua", "map/forest_map.lua", "gamelogic.lua", "mainfunctions.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 无眼鹿（deer、deer_red、deer_blue）

## 快速判断

- 普通无眼鹿的角在撞树时掉为[[reference/prefabs/deer-antler|鹿角]]，可用于[[reference/prefabs/klaus_sack|赃物袋]]。带角普通鹿死亡会在死亡动画中掉骨片。宝石鹿死亡或活着脱缰可掉对应的宝石。 [撞树](../../../raw/current/scripts/prefabs/deer.lua#L68-L96) · [死亡掉落](../../../raw/current/scripts/stategraphs/SGdeer.lua#L627-L643) · [脱缰结算](../../../raw/current/scripts/stategraphs/SGdeer.lua#L452-L469)
- 三种鹿共用[[reference/stategraphs/SGdeer|无眼鹿状态图]]。普通鹿和宝石鹿分别使用两套[[reference/mechanisms/ai/deerbrain|行为树]]，处理鹿群警戒、克劳斯阵形和失去主人的情况。 [挂载](../../../raw/current/scripts/prefabs/deer.lua#L561-L603)
- 地图的[鹿群生成点](#鹿群生成点) `deerspawningground` 在创建时向地表组件登记，供普通鹿群选址，也供赃物袋和冬日盛宴惊喜树的生成器选址。[生成点工厂](../../../raw/current/scripts/prefabs/deerspawningground.lua#L2-L17)、[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L652-L658)、[活动挂载](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)

## 注册、战斗与掉落

| 注册 | 实体差异 |
|---|---|
| `deer` | 普通无眼鹿，默认 700 生命、25 近战伤害，能用舔盐器。工厂提供长角、撞树、迁徙和存读档接口。 [构造](../../../raw/current/scripts/prefabs/deer.lua#L500-L539) · [专用装配](../../../raw/current/scripts/prefabs/deer.lua#L588-L602) |
| `deer_red` | 红宝石鹿，与蓝鹿共用 1500 生命、50 近战伤害和 `deergemresistance` 标签。火伤倍率为 0，无 `burnable`，仍可冻结。死亡动画内掉红宝石。 [外观与名称](../../../raw/current/scripts/prefabs/deer.lua#L449-L462) · [火伤与组件](../../../raw/current/scripts/prefabs/deer.lua#L505-L524) · [冰火组件](../../../raw/current/scripts/prefabs/deer.lua#L545-L556) · [宝石掉落](../../../raw/current/scripts/stategraphs/SGdeer.lua#L627-L635) |
| `deer_blue` | 蓝宝石鹿，无 `freezable`，可以燃烧。死亡动画内掉蓝宝石。两种宝石鹿都覆盖显示名为 `deer_gemmed`，简中仍为“无眼鹿”。 [蓝鹿工厂](../../../raw/current/scripts/prefabs/deer.lua#L545-L556) · [显示名覆盖](../../../raw/current/scripts/prefabs/deer.lua#L449-L462) · [名称译文](../../../raw/current/scripts/languages/chinese_s.po#L344850-L344852) · [宝石掉落](../../../raw/current/scripts/stategraphs/SGdeer.lua#L627-L635) |

三者的基础死亡战利品来自同一概率表，保证一块肉并有 50% 概率再掉一块，死亡状态入态处理。第 23 帧再处理宝石鹿的宝石或带角普通鹿的 1–2 块骨片。工厂另注册 `deer_unshackle_fx`、`deer_growantler_fx` 两个短时效果。 [注册](../../../raw/current/scripts/prefabs/deer.lua#L700-L704) · [普通名称](../../../raw/current/scripts/languages/chinese_s.po#L344820-L344822) · [默认数值](../../../raw/current/scripts/tuning.lua#L677-L690) · [肉表](../../../raw/current/scripts/prefabs/deer.lua#L49-L53) · [常规死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) · [第 23 帧](../../../raw/current/scripts/stategraphs/SGdeer.lua#L627-L643)

## 鹿群生成点

`deerspawningground` 由独立工厂注册，是带 `Transform` 的非联网地图实体。工厂设置 `deerspawningground`、`NOBLOCK`、`NOCLICK` 标签，随后向 `TheWorld` 发送 `ms_registerdeerspawningground`，事件参数为点位实体。下文的「鹿群生成点」是描述名，工厂没有显示名设置，同版简中 `STRINGS.NAMES.DEERSPAWNINGGROUND` 查询为空。[加载项](../../../raw/current/scripts/prefablist.lua#L366)、[地表依赖](../../../raw/current/scripts/prefabs/forest.lua#L225-L229)、[工厂与注册](../../../raw/current/scripts/prefabs/deerspawningground.lua#L2-L17)

- **来源。** 地表 `BGDeciduous`、`DeepDeciduous`、`BGNoise` 房间各配置一个点，成功放置后进入地图的 `save.ents`。旧档 `Herd Mentality` 补点分支在相应迁移标志启用且当前没有任何同名点时启动，最多八次调用放置 helper。每次在桦树林地皮 `DECIDUOUS` 上寻找满足实体及建筑距离检查的位置，找到才生成点。[桦树林房间](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L111-L119)、[深桦树林](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L152-L160)、[混合背景房间](../../../raw/current/scripts/map/rooms/forest/terrain_noise.lua#L2-L9)、[房间计数](../../../raw/current/scripts/map/graphnode.lua#L360-L415)、[地图记录](../../../raw/current/scripts/map/forest_map.lua#L986)、[补点门禁](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1394-L1422)、[落点检查和生成](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L48-L87)
- **普通鹿群选址。** 已登记的鹿达 7 只时，本次召群直接返回。否则 `deerherdspawner` 优先考虑现存群中心。附近有玩家时先尝试找远离玩家的可行偏移，找不到仍用原中心。拿不到现存群中心才洗牌点位表，优先用 35 范围内没有可见玩家的点，全部点均在玩家近处时回退到洗牌后的首项。实际生成还要在中心周围取得可行偏移，由组件生成 `deer` 并登记。没有中心或找不到任何可行出生偏移时，秋季剩余天数严格超过秋长一半才排 1 到不足 2 天后的重试。[数量门槛](../../../raw/current/scripts/components/deerherdspawner.lua#L17-L22)、[现存鹿群与点位回退](../../../raw/current/scripts/components/deerherdspawner.lua#L87-L129)、[玩家查询](../../../raw/current/scripts/entityscript.lua#L1452-L1455)、[可见与距离筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[放置与重试](../../../raw/current/scripts/components/deerherdspawner.lua#L131-L166)、[生成与登记](../../../raw/current/scripts/components/deerherdspawner.lua#L214-L221)
- **同一登记的其他消费者。** 地表 [[reference/components/klaussackspawner|赃物袋生成器]] 和冬日盛宴启用时的 [[reference/components/wintersurprisespawner|惊喜树生成器]] 都收集同一批点，分别应用各自的冬季排程和落点门禁。宝石鹿的直接来源见[宝石鹿的主人和法阵](#宝石鹿的主人和法阵)。[地表装配](../../../raw/current/scripts/prefabs/forest.lua#L655-L658)、[活动装配](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)、[赃物袋选点及生成](../../../raw/current/scripts/components/klaussackspawner.lua#L40-L76)、[赃物袋登记与冬季排程](../../../raw/current/scripts/components/klaussackspawner.lua#L172-L195)、[惊喜树选点及生成](../../../raw/current/scripts/components/wintersurprisespawner.lua#L188-L214)、[惊喜树冬季排程与事件](../../../raw/current/scripts/components/wintersurprisespawner.lua#L266-L282)
- **清理与读档。** 三个组件都对登记去重，并在点位的 `onremove` 事件中从各自候选表删除它。点位随普通实体存档，世界从记录恢复实例时重新运行工厂和登记事件。鹿群组件另存召群与迁徙剩余时间、上次排期日和有效鹿的 GUID，读档后重新绑定仍可找到的成员并恢复更新。季节排程更新的是鹿群，点位留在候选表供后续选址。[鹿群的登记与注销](../../../raw/current/scripts/components/deerherdspawner.lua#L58-L82)、[赃物袋候选表](../../../raw/current/scripts/components/klaussackspawner.lua#L126-L144)、[惊喜树候选表](../../../raw/current/scripts/components/wintersurprisespawner.lua#L246-L264)、[默认持久化](../../../raw/current/scripts/entityscript.lua#L222)、[保存](../../../raw/current/scripts/mainfunctions.lua#L1117-L1135)、[读档建点和恢复位置](../../../raw/current/scripts/mainfunctions.lua#L464-L474)、[召群状态存读档](../../../raw/current/scripts/components/deerherdspawner.lua#L252-L297)

## 普通鹿的季节与鹿角

- 秋季且距上次排入生成的日数超过秋长时，再排生成计划。直接在冬季开局另有一次初始化召群分支。[[reference/components/deerherdspawner|鹿群生成器]]生成普通鹿时保存 `herdoffset` 并登记成员。冬季有已登记鹿时，生成器排迁徙并立即给有效成员推长角事件。鹿无角且无同名计时才开始等 1 到不足 2 个游戏日，到点随机选一个角型并立即装碰撞回调。角的可见动画由图执行。 [秋冬排程](../../../raw/current/scripts/components/deerherdspawner.lua#L168-L204) · [冬日初始化](../../../raw/current/scripts/components/deerherdspawner.lua#L328-L338) · [登记](../../../raw/current/scripts/components/deerherdspawner.lua#L214-L221) · [定角与计时](../../../raw/current/scripts/prefabs/deer.lua#L98-L131)
- 有角的鹿撞到有效、可工作的非树桩树木，且速度平方至少为 60，便排两帧后的复查。速度只在碰撞时检查。回调执行时鹿仍有角且树仍合格，才按角型掉道具、清角并给树一次工作。若排了多个回调，先成功的一次清角后，之后的回调会在有角检查处被挡下。鹿当时忙碌或已死只会跳过脱角动画。 [碰撞与脱落](../../../raw/current/scripts/prefabs/deer.lua#L68-L96)
- 收到迁徙事件后，鹿休眠才排离场，若已经休眠则立即排任务。唤醒会取消任务。计时为半个游戏日加不到一个时段，执行时以鹿为中心半径 30 内的 `wall`、`structure` 合计少于 10 个才直接移除。建筑门禁拦下移除时，该回调不清任务字段，唤醒可清。存档记录角型和迁徙标志，加载时恢复装角与休眠回调。 [迁徙与建筑门禁](../../../raw/current/scripts/prefabs/deer.lua#L134-L176) · [存读档](../../../raw/current/scripts/prefabs/deer.lua#L402-L414)

## 宝石鹿的主人和法阵

- 赃物袋触发克劳斯时，克劳斯生成一红一蓝两鹿并将其加入 `commander`。鹿收到加入事件会跟踪主人、记录站位偏移并加 `notaunt`，对应主人解绑时清掉这些记录。载入时若主人仍有 `commander`，鹿再请求加入。失主后，[[reference/mechanisms/ai/deerbrain#宝石鹿在阵形内外|行为树计时]]决定何时请求[[reference/stategraphs/SGdeer#挂角与脱缰|脱缰动画]]。 [赃物袋触发](../../../raw/current/scripts/prefabs/klaus_sack.lua#L107-L120) · [同时生成与登记](../../../raw/current/scripts/prefabs/klaus.lua#L293-L319) · [站位与读档](../../../raw/current/scripts/prefabs/deer.lua#L329-L358)
- 普通鹿受击直接尝试设攻击者并分享给附近鹿，宝石鹿有主人时会周期读取主人的战斗目标。宝石鹿若仍跟踪一个已判为死亡的主人，受击不会通过自身这条回调还击或分享。克劳斯有 `IsUnchained`，这项死亡门禁要求已脱链并且死亡。两类都用相同的有效性和距鹿 20 的留敌门禁。 [普通鹿](../../../raw/current/scripts/prefabs/deer.lua#L55-L66) · [宝石鹿](../../../raw/current/scripts/prefabs/deer.lua#L286-L327) · [装配](../../../raw/current/scripts/prefabs/deer.lua#L511-L524) · [留敌距离](../../../raw/current/scripts/tuning.lua#L677-L690)
- 存活、非忙碌、无主且不在施法冷却的宝石鹿接到攻击事件时，有显式目标就走单体筛选，要求目标有生命组件且距鹿严格小于 12，并排除死亡、玩家鬼魂、`deergemresistance` 与半径 3 内已有法阵的位置。攻击事件未传目标时，与命令施法一样搜半径 12 内带战斗和生命标签的实体，将玩家排在前面，其余候选须以带宝石抗性标签的实体为当前战斗目标。群体搜索有另一套排除标签，最多收 20 个。造阵先复核目标有效且距鹿严格小于 15，优先选半径 6 内无现成圈的位置，再对因重叠未放的点逐步放宽到 3，最多造六个。 [攻击事件](../../../raw/current/scripts/stategraphs/SGdeer.lua#L43-L55) · [目标和距离](../../../raw/current/scripts/prefabs/deer.lua#L189-L276) · [严格距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [数值](../../../raw/current/scripts/tuning.lua#L689-L695)
- 火阵和冰阵的造阵回调分别排 4 秒与 6 秒后的收阵，常规施法冷却分别为 8 秒与 10 秒。若 `SpawnSpells` 返回 `nil`，冷却取 4 秒。圈内冻结、减速和点燃的详细结算见[[reference/prefabs/deer_ice_circle|无眼鹿冰火法阵]]。 [生成、返回与冷却](../../../raw/current/scripts/prefabs/deer.lua#L235-L284) · [颜色参数](../../../raw/current/scripts/prefabs/deer.lua#L570-L578) · [冷却常量](../../../raw/current/scripts/tuning.lua#L692-L707)

## 常见陷阱与限制

- 施法目标全部失效或超距，且没有因重叠待重试的点时，`SpawnSpells` 返回空表，仍按冰火各自的常规冷却排程。[返回与冷却](../../../raw/current/scripts/prefabs/deer.lua#L242-L284)

## 验证记录

- 源码审阅：Steam build 26474873。核对普通鹿与两种宝石鹿的注册和驱动，以及鹿群排程、鹿角与迁徙、主人绑定、施法和死亡掉落。
- 以 Steam build 26797476 核对鹿群生成点的地图来源、旧档补点、登记与注销、消费者选址及存读档。`DEER`、`DEER_GEMMED` 的简中值与原核验版本一致。[普通鹿](../../../raw/current/scripts/languages/chinese_s.po#L344820-L344822)、[宝石鹿](../../../raw/current/scripts/languages/chinese_s.po#L344850-L344852)
- 未覆盖：全部生成点、同时碰撞时的实际先后、多人法阵重叠及动画资源实长。
- 游戏运行：未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
