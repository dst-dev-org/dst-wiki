---
title: "姐妹骨灰罐（sisturn）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "温蒂可建的四格供花设施。填满可让附近角色获得理智光环并加快阿比盖尔羁绊；四份深色花瓣或月树花分别触发特殊分支。"
aliases: ["sisturn", "sisturn_placer", "姐妹骨灰罐", "骨灰罐放什么花", "骨灰罐理智光环", "骨灰罐深色花瓣", "骨灰罐月树花", "阿比盖尔羁绊加速", "sisturn_beachhouse", "sisturn_nest", "sisturn_victorian", "海滨小屋骨灰罐", "鸟巢骨灰罐", "维多利亚骨灰罐"]
tags: [prefab, building, recipe, aura]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sisturn.lua", "languages/chinese_s.po", "recipes.lua", "containers.lua", "components/container.lua", "components/sisturnregistry.lua", "components/sanityaura.lua", "components/sanity.lua", "components/preserver.lua", "components/perishable.lua", "components/lootdropper.lua", "components/ghostlybond.lua", "prefabs/skilltree_wendy.lua", "prefabs/wendy.lua", "prefabs/abigail.lua", "prefabs/ghostly_elixirs.lua", "stategraphs/SGabigail.lua", "componentutil.lua", "components/combat.lua", "prefabs/petals.lua", "prefabs/petals_evil.lua", "prefabs/moontree_blossom.lua", "standardcomponents.lua", "entityscript.lua", "tuning.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 姐妹骨灰罐（sisturn）

## 快速判断

- **四个槽各放一件，满槽才启动。** 温蒂能建，普通开罐者可放花瓣；拥有 `wendy_sisturn_3` 的开罐者还可放深色花瓣和月树花。满罐通常给正理智光环，四份深色花瓣走负光环分支，四份月树花则额外提供月树花状态。[配方](../../../raw/current/scripts/recipes.lua#L150)、[容器门禁](../../../raw/current/scripts/containers.lua#L790-L832)、[满槽与分支](../../../raw/current/scripts/prefabs/sisturn.lua#L48-L50)、[花种与理智](../../../raw/current/scripts/prefabs/sisturn.lua#L89-L128)
- **阿比盖尔羁绊取同世界的注册状态。** 有任一满罐时，温蒂侧的羁绊计时可用 4 倍来源倍率。月树花形态再由技能和实际消费者决定伤害缩放与药剂结算，见[世界状态与阿比盖尔](#世界状态与阿比盖尔)。[注册表聚合](../../../raw/current/scripts/components/sisturnregistry.lua#L25-L49)、[温蒂消费](../../../raw/current/scripts/prefabs/wendy.lua#L259-L280)、[倍率](../../../raw/current/scripts/tuning.lua#L4826)

## 注册与构造

| 注册名 | 职责与范围 | 同版证据 |
|---|---|---|
| `sisturn` | 姐妹骨灰罐本体，带 `structure`，小地图图标 `sisturn.png`。全端用 `sisturn` bank/build 和四个花饰符号，主模拟才挂容器、供花回调和注册表。配方石砖 3、木板 3、灰烬 1，要求 `ghostlyfriend`、无需科技站，最小间距 2。温蒂初始化加入该标签。 | [构造](../../../raw/current/scripts/prefabs/sisturn.lua#L282-L347)、[注册](../../../raw/current/scripts/prefabs/sisturn.lua#L413)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L352215-L352217)、[配方](../../../raw/current/scripts/recipes.lua#L150)、[角色标签](../../../raw/current/scripts/prefabs/wendy.lua#L152-L154) |
| `sisturn_placer` | 使用 `placer` 动画的放置预览，未挂主模拟容器。 | [注册](../../../raw/current/scripts/prefabs/sisturn.lua#L415) |
| `sisturn_moon_petal_fx` | 满格且四份月树花，生成并用 `AddChild` 登记；失效让子体播收尾，重新成立可撤销退场。精确入口复用[[reference/prefabs/scorchedground#关联机制导航|贴地和跟随特效页]]。 | [生成与撤收](../../../raw/current/scripts/prefabs/sisturn.lua#L146-L169)、[自行清理](../../../raw/current/scripts/prefabs/sisturn.lua#L385-L414) |
| `sisturn_beachhouse`、`sisturn_nest`、`sisturn_victorian` | 跨厂皮肤「海滨小屋骨灰罐」「鸟巢骨灰罐」「维多利亚骨灰罐」。换肤更新素材，主模拟处理皮肤声音及宿主花饰重新覆盖，放置预览没有 `UpdateFlowerDecor` 时跳过。 | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11525-L11555)、[简中皮肤](../../../raw/current/scripts/languages/chinese_s.po#L410700-L410712)、[换肤与清除](../../../raw/current/scripts/prefabskin.lua#L1050-L1067)、[按花种覆盖](../../../raw/current/scripts/prefabs/sisturn.lua#L184-L207) |

## 供花、光环与保鲜

1. 四格 2×2，拒绝堆叠和第二个同时打开者。主模拟过滤看容器第一个 opener，客户端看当前打开容器的本地玩家。有 opener 时，普通人只通过 `petals`，三级技能再允许 `petals_evil`、`moon_tree_blossom`；无 opener 路径也允许这三种，便于读档。技能门禁看开罐者，后述保鲜和罐光环强度则看建造者。[槽与筛选](../../../raw/current/scripts/containers.lua#L790-L832)、[取得 opener](../../../raw/current/scripts/components/container.lua#L739-L745)、[读档装载](../../../raw/current/scripts/components/container.lua#L996-L1008)、[三物简中键](../../../raw/current/scripts/languages/chinese_s.po#L348665-L348667)、[花瓣键](../../../raw/current/scripts/languages/chinese_s.po#L349610-L349622)
2. 进出槽事件更新花饰、罐的动画与本地光环，并以 `ms_updatesisturnstate` 报满格。混装也能满罐，只有四份深色花瓣判 `EVIL`，四份月树花判 `BLOSSOM`，其余判 `NORMAL`。正常重算时，满格才挂 `sanityaura`，基值为 `SANITYAURA_SMALL`，有建造者二级技能的配置用 `SANITYAURA_MED`；`EVIL` 将值反号。玩家理智组件周期取周围光环，默认光环最大 10 世界单位，按距离平方作衰减，分母至少为 1。[占格计数](../../../raw/current/scripts/components/container.lua#L103-L109)、[分类与光环](../../../raw/current/scripts/prefabs/sisturn.lua#L89-L128)、[进出事件](../../../raw/current/scripts/prefabs/sisturn.lua#L172-L181)、[入槽](../../../raw/current/scripts/prefabs/sisturn.lua#L210-L235)、[玩家消费](../../../raw/current/scripts/components/sanity.lua#L544-L573)、[距离](../../../raw/current/scripts/components/sanityaura.lua#L25-L33)、[配置值](../../../raw/current/scripts/tuning.lua#L2216-L2218)、[半径](../../../raw/current/scripts/tuning.lua#L2243-L2244)
3. 建造时记录建造者用户 ID 和技能配置。技能一级给罐内腐烂倍率 `0.5`；二级设置罐的基准光环强度。温蒂在服务器激活、取消或初始化该系技能会推 `wendy_sisturnskillchanged`，罐只收建造者且未烧焦的更新。三类花材腐烂转换为腐烂食物，腐烂组件尝试把产物放回原槽，但罐过滤不收该产物，空出来的槽会让满罐状态失效。[设施技能配置](../../../raw/current/scripts/prefabs/sisturn.lua#L23-L45)、[记录建造者](../../../raw/current/scripts/prefabs/sisturn.lua#L76-L87)、[动态事件发布](../../../raw/current/scripts/prefabs/wendy.lua#L296-L321)、[动态接收](../../../raw/current/scripts/prefabs/sisturn.lua#L350-L355)、[保鲜系数](../../../raw/current/scripts/tuning.lua#L8647)、[腐烂消费](../../../raw/current/scripts/components/perishable.lua#L66-L68)、[掉出](../../../raw/current/scripts/components/perishable.lua#L352-L376)、[花瓣](../../../raw/current/scripts/prefabs/petals.lua#L102-L105)、[深色花瓣](../../../raw/current/scripts/prefabs/petals_evil.lua#L65-L69)、[月树花](../../../raw/current/scripts/prefabs/moontree_blossom.lua#L62-L65)
4. **光环刷新顺序。** 正常插拔槽位才跑带花种符号的 `update_sanityaura`。建造者技能刷新或宿主 `OnLoad` 走 `ApplySkillModifiers`，向已有光环直接设置正基值，没再应用深色花反号。装载时容器组件先装花、再执行宿主 `OnLoad`，所以从存档装入满深色花罐后可出现光环正值，直到下次槽位变化重算。[直接更新](../../../raw/current/scripts/prefabs/sisturn.lua#L39-L45)、[花种反号](../../../raw/current/scripts/prefabs/sisturn.lua#L114-L128)、[宿主存读](../../../raw/current/scripts/prefabs/sisturn.lua#L249-L272)、[组件与宿主加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[装槽](../../../raw/current/scripts/components/container.lua#L996-L1008)

## 世界状态与阿比盖尔

- **当前世界有任一满罐，即 active。** 主模拟懒挂 `sisturnregistry`；每座罐的状态由插拔事件更新，烧毁或移除从聚合登记清掉。任一 active 罐为 `BLOSSOM`，世界便有 blossom 状态。花瓣 FX 的 `moon_blossom_sisturn` 推送和注册表的 `ms_updatesisturnstate` 是不同事件，下面的消费者实际读或监听注册表状态。[宿主接线](../../../raw/current/scripts/prefabs/sisturn.lua#L336-L347)、[聚合与广播](../../../raw/current/scripts/components/sisturnregistry.lua#L25-L49)、[事件入口与移除](../../../raw/current/scripts/components/sisturnregistry.lua#L56-L75)、[注册与读取](../../../raw/current/scripts/components/sisturnregistry.lua#L89-L106)、[花瓣表现事件](../../../raw/current/scripts/prefabs/sisturn.lua#L146-L169)
- **温蒂与阿比盖尔的羁绊计时。** 温蒂收到状态且持有阿比盖尔时，active 给 `ghostlybond` 一个乘数来源，计时按乘数累计。4 倍作用于羁绊计时；罐旁正理智光环是另一条链。温蒂二级技能另启动周围队友的负理智光环保护任务：世界有 active 罐时按温蒂位置的 25 单位筛玩家，对新入列的理智组件挂 0.75 的负光环修正，离开清除。[温蒂监听](../../../raw/current/scripts/prefabs/wendy.lua#L410-L419)、[羁绊消费](../../../raw/current/scripts/prefabs/wendy.lua#L259-L280)、[计时与乘数](../../../raw/current/scripts/components/ghostlybond.lua#L99-L117)、[技能启停](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L66-L74)、[筛玩家与清理](../../../raw/current/scripts/prefabs/wendy.lua#L101-L144)、[系数](../../../raw/current/scripts/tuning.lua#L8646)
- **月树花与三级技能。** 当前世界处于 blossom，且温蒂拥有三级技能时，她的阿比盖尔获 `player_damagescale`，影响的是以阿比盖尔为目标时适用的玩家式伤害缩放。快、慢治疗药剂在每次回血时分别检查同世界 `IsBlossom()`、领袖拥有三级技能，以及阿比盖尔未标 `INLIMBO`。三项俱全才把单次回血乘 0.5；若全世界只有普通满罐，仍用倍率 1。已有幽灵治疗 buff 的剩余时间另走计时器逻辑：同时要求同世界 blossom、领袖三级技能、阿比盖尔不在 limbo 且 SG 没有 `dissipate` 状态标签。该链在切入减速时重设剩余时间为两倍，失去任一条件时减半恢复。阿比盖尔 SG 的待机闪动也读当前世界 blossom 状态，另有随机、计时及排除条件。[标签更新](../../../raw/current/scripts/prefabs/wendy.lua#L269-L279)、[技能回调](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L80-L103)、[伤害目标判断](../../../raw/current/scripts/componentutil.lua#L1607-L1613)、[伤害消费](../../../raw/current/scripts/components/combat.lua#L871-L902)、[慢疗](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L95-L106)、[快疗](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L130-L141)、[持续时间](../../../raw/current/scripts/prefabs/abigail.lua#L747-L777)、[闲置状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L3-L14)

## 关联机制导航

| 入口 | 实际接入 | 已有页或源码 |
|---|---|---|
| `container`、`preserver`、`inspectable` | 槽位状态驱动外观和分类描述，保鲜挂载在主模拟，倍率由建造者配置。 | [构造](../../../raw/current/scripts/prefabs/sisturn.lua#L306-L318)、[保鲜倍率读取](../../../raw/current/scripts/components/preserver.lua#L8-L14)、[描述分支](../../../raw/current/scripts/prefabs/sisturn.lua#L238-L247)、[[reference/components/preserver#典型接入]] |
| `sanityaura`、`sisturnregistry`、羁绊组件 | 一为世界实体附近光环，一为全世界罐状态，各有实际消费者。 | [[reference/components/sanityaura#典型接入]]、[[reference/components/sisturnregistry]]（旧版组件入口）、[[reference/components/ghostlybond#典型接入]] |
| `workable`、`lootdropper`、燃烧、雪覆盖、作祟 | 正常锤击工作量 4，第一次有效非最终锤击可震落全部内容，末锤掉配方返料及木材小塌陷。烧尽清容器并丢内容，焦架剩 1 次工作。作祟 helper 在本 build 仍挂组件，实际回调返回 false。 | [锤击](../../../raw/current/scripts/prefabs/sisturn.lua#L52-L73)、[构造组件](../../../raw/current/scripts/prefabs/sisturn.lua#L313-L333)、[默认返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[小型结构燃烧](../../../raw/current/scripts/standardcomponents.lua#L166-L175)、[焦架和容器](../../../raw/current/scripts/standardcomponents.lua#L52-L84)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 花瓣子体 | 花瓣子体沿[[reference/prefabs/scorchedground#关联机制导航|既有特效页]]，子体不存档，罐的读档装花事件会重建。 | [设置特效存读](../../../raw/current/scripts/prefabs/sisturn.lua#L385-L410)、[装花事件](../../../raw/current/scripts/components/container.lua#L996-L1008) |

## 验证记录

- 按 Steam build 26474873 静态核对精确简中、工厂归属、槽位过滤、满格类型、保鲜、光环顺序、注册表、温蒂技能、阿比盖尔羁绊和药剂消费者。未运行游戏，未测跨分片、多人同帧修改或皮肤实际渲染。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
