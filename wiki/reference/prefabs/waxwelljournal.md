---
title: "暗影秘典（waxwelljournal）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "麦斯威尔的四项法术轮盘。库存归属、shadowmagic 与燃料门共同限制施法。施法每次扣基准容量 5%，用噩梦燃料补充。召唤还受最大理智惩罚门约束。"
aliases: ["waxwelljournal", "暗影秘典", "Codex Umbra", "麦斯威尔法术书", "暗影仆人", "暗影角斗士", "暗影陷阱", "暗影囚牢"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, componentactions.lua, components/aoespell.lua, components/builder.lua, components/fueled.lua, components/petleash.lua, components/spellbook.lua, languages/chinese_s.po, prefablist.lua, prefabs/nightmarefuel.lua, prefabs/waxwell.lua, prefabs/waxwelljournal.lua, recipes.lua, stategraphs/SGwilson.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影秘典（waxwelljournal）

## 快速判断

- 麦斯威尔默认开局配一册暗影秘典和 6 份噩梦燃料。带 `shadowmagic` 标签的角色可制作，成本为莎草纸 2、噩梦燃料 2 与生命值 50。[开局配置](../../../raw/current/scripts/tuning.lua#L3469)、[按模式选装](../../../raw/current/scripts/prefabs/waxwell.lua#L276-L278)、[制作配方](../../../raw/current/scripts/recipes.lua#L293)、[莎草纸名称](../../../raw/current/scripts/languages/chinese_s.po#L349535-L349537)
- 打开的是库存物品的四项法术轮盘。动作检查施术者的 `shadowmagic` 标签、库存归属与剩余燃料，实际目标还需通过服务端点位检查。[物品轮盘](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L633-L657)、[轮盘资格](../../../raw/current/scripts/components/spellbook.lua#L80-L86)、[库存开轮盘](../../../raw/current/scripts/componentactions.lua#L2952-L2960)、[服务端授权与选点](../../../raw/current/scripts/components/aoespell.lua#L26-L68)
- 四项法术都扣基准容量的 5%。召唤走最大理智惩罚，陷阱和囚牢各请求扣 15 当前理智。秘典可用噩梦燃料充填。燃料耗尽会停地面浮起检测，秘典仍可补充燃料。[法术燃料公式](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L33-L35)、[各法术数值](../../../raw/current/scripts/tuning.lua#L2853-L2859)、[陷阱和囚牢](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L37-L68)、[耗尽与补充](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L586-L599)、[燃料配置](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L679-L689)

## 注册与构造

`prefablist.lua` 列入此工厂，实际返回 `waxwelljournal`。简中名取 `STRINGS.NAMES.WAXWELLJOURNAL`，四项法术取各自的 `STRINGS.SPELLS`。[文件入口](../../../raw/current/scripts/prefablist.lua#L1434)、[返回](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L712)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354715-L354717)、[法术名称](../../../raw/current/scripts/languages/chinese_s.po#L419195-L419217)

| 端与阶段 | 组装与入口 |
|---|---|
| 两端构造 | Transform、AnimState、SoundEmitter、Network 与库存物理。动画使用 `book_maxwell`，带 `book`、`shadowmagic` 和 `pseudorangedweapon`。`SetPristine` 前两端建立 `spellbook`、`aoetargeting` 和补燃料音效的网络事件。[构造与端界](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L619-L669) |
| 主模拟物品 | 挂 `inventoryitem`、`inspectable`、`aoespell`、可接受噩梦燃料的 `fueled`，以及本体作燃料时的 `fuel`。燃烧和作祟使用独立入口。工厂的库存交互由轮盘驱动。[主模拟组装](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L674-L707) |

制作配方使用 `TECH.NONE` 和 `builder_tag="shadowmagic"`，麦斯威尔在角色构造中挂相同标签。普通制作的生命门比较向上取整后的当前生命是否大于 50，通过后走健康扣减。[角色标签](../../../raw/current/scripts/prefabs/waxwell.lua#L259-L263)、[配方](../../../raw/current/scripts/recipes.lua#L293)、[资源门](../../../raw/current/scripts/components/builder.lua#L593-L599)、[制作扣减](../../../raw/current/scripts/components/builder.lua#L567-L575)

## 轮盘法术与扣减

库存菜单由 `USESPELLBOOK` 打开轮盘。选项设置瞄准模板及服务端 `aoespell` 回调。服务端 `CASTAOE` 先调用 `CanCast` 验证库存总拥有者、法术书资格、燃料、瞄准开关与地图点。施法特效入口见 [[reference/prefabs/book_fx|读书特效]]。[轮盘 HUD](../../../raw/current/scripts/actions.lua#L5925-L5950)、[设置与选项](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L233-L329)、[服务端动作](../../../raw/current/scripts/actions.lua#L4543-L4549)、[施法检查](../../../raw/current/scripts/components/aoespell.lua#L26-L68)

| 法术 | 主模拟行为 | 条件与消耗 |
|---|---|---|
| 暗影仆人／暗影角斗士 | 按目标点找合格落点，经施术者的 `petleash` 尝试召唤 `shadowworker`／`shadowprotector`。 | 无余量返回 `NO_FUEL`。再检查当前理智惩罚加本次 15% 是否超过 90% 上限，超出返回 `NO_MAX_SANITY`。成功召唤后由麦斯威尔的宠物回调登记最大理智惩罚。找到落点的召唤分支返回成功并扣燃料，即使宠物栏满使 `SpawnPetAt` 返回空值。[召唤分支](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L105-L171)、[栏满条件](../../../raw/current/scripts/components/petleash.lua#L175-L190)、[惩罚登记](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L64)、[15% 配置](../../../raw/current/scripts/tuning.lua#L2802-L2812)、[90% 上限](../../../raw/current/scripts/tuning.lua#L2181) |
| 暗影陷阱 | 生成 `shadow_trap`。落点有平台时移除 `ignorewalkableplatforms`。 | 成功分支扣燃料并请求扣 15 理智。[陷阱回调](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L56-L68)、[理智常量](../../../raw/current/scripts/tuning.lua#L2045) |
| 暗影囚牢 | 生成 `shadow_pillar_spell`，赋施术者与秘典引用。落点有平台时将法术对象父挂至平台，并换算为平台局部坐标。 | 成功分支扣燃料并请求扣 15 理智。[囚牢回调](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L37-L54)、[理智常量](../../../raw/current/scripts/tuning.lua#L2045) |

满燃料为 `LARGE_FUEL × 4` 即 720 单位，每次法术扣 36。入口只检查当前值是否大于零，正值低于 36 时仍能进入法术分支，扣减在零封底。同类型单份噩梦燃料基础值 180，实际补充值经过通用燃料倍率。施法时占用的最大理智由跟随物的移除监听回收。[容量](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L681-L686)、[常量](../../../raw/current/scripts/tuning.lua#L1687)、[施法公式](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L33-L35)、[耗尽判定](../../../raw/current/scripts/components/fueled.lua#L153-L155)、[燃料范围](../../../raw/current/scripts/components/fueled.lua#L305-L323)、[噩梦燃料](../../../raw/current/scripts/prefabs/nightmarefuel.lua#L82-L83)、[补给结算](../../../raw/current/scripts/components/fueled.lua#L197-L214)、[宠物移除监听](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L64)、[解除惩罚](../../../raw/current/scripts/prefabs/waxwell.lua#L310)

## 显示与生命周期

- 轮盘打开时把库存图标换成 `waxwelljournal_open`，关闭时取消覆盖。地面浮起任务只在物品醒着、未被持有且有燃料时开始。持续检查附近带 `shadowmagic`、存活且未变为鬼魂的玩家，未浮起时靠近 2 格内开始，浮起后按 3 格范围维持。收进库存会取消任务与浮起，补燃料可重启检测。[库存图标](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L353-L365)、[玩家检测和阈值](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L483-L519)、[睡眠与唤醒](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L522-L533)、[补燃料与库存事件](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L586-L603)、[事件安装](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L700-L705)
- `SHADOW_TOPHAT` 的旧轮盘项与回调均在长注释中。原版以有 `shadowmagic` 门的 `tophat_magician` 配方制作魔术师高礼帽。秘典在配方 UI 仍是暗影站的显示条目，`PROTOTYPER_TREES.WAXWELLJOURNAL` 的 4 级配置在本快照未找到启用消费者，秘典工厂采用上述库存轮盘。[旧回调](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L173-L201)、[旧菜单项](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L330-L351)、[帽子配方](../../../raw/current/scripts/recipes.lua#L294)、[配方 UI](../../../raw/current/scripts/recipes.lua#L37)、[科技配置](../../../raw/current/scripts/tuning.lua#L1310-L1312)、[实际组装](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L674-L707)

## 关联机制导航

| 入口 | 关系 | 证据 |
|---|---|---|
| [[reference/components/spellbook]]、[[reference/components/aoespell]] | 轮盘选择配置这本书的点选 UI 和服务端回调。 | [选项组装](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L233-L329) |
| [[reference/prefabs/shadow_trap|暗影陷阱]]、[[reference/prefabs/shadow_pillar|暗影囚牢]] | 法术派生的世界实体。控制、布柱以及清理细节由各实体处理。 | [两个派生回调](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L37-L68) |
| [[reference/components/fueled]]、[[reference/prefabs/nightmare-fuel|噩梦燃料]] | 书使用 `NIGHTMARE` 燃料。地面补充在实体播放声音，持有时推送网络事件，由打开对应容器的客户端试听。 | [补给类型](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L681-L686)、[音效分发](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L566-L584) |
| [[reference/prefabs/book_fx|读书特效]] | 书的 `shadowmagic` 标签使读书状态选麦斯威尔特效。 | [书标签](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L633-L635)、[状态图选型](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10074) |

## 验证记录

- 以 Steam build 26474873 核验注册、物品及法术简中名、默认出身与配方、轮盘门禁和四条服务端回调、燃料及表现接线。
- 未运行游戏。未覆盖全部游戏模式初始物品、各类地形持书点选、专服与地面动画实显。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备]]。
