---
title: "隐士之家与珍珠之家（hermithouse）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "同一房屋的五个注册阶段。前三次修屋交料并结算珍珠任务，四级开始接装饰分与商店解锁，满好感且计分启用后可扩成有四格装饰槽的五级房。"
aliases: ["hermithouse", "hermithouse_construction1", "hermithouse_construction2", "hermithouse_construction3", "hermithouse2", "隐士之家", "珍珠之家", "珍珠修房", "隐士之家升级", "珍珠装饰分解锁", "珍珠房屋装饰槽", "隐士蟹回家", "hermithouse_yule", "hermithouse_construction1_yule", "hermithouse_construction2_yule", "hermithouse_construction3_yule", "hermithouse2_yule"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermithouse.lua", "languages/chinese_s.po", "map/static_layouts/hermitcrab_01.lua", "recipes.lua", "prefabs/hermitcrab.lua", "components/spawner.lua", "components/constructionsite.lua", "components/friendlevels.lua", "components/pearldecorationscore.lua", "componentactions.lua", "containers.lua", "componentutil.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "actions.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 隐士之家与珍珠之家（hermithouse）

## 快速判断

- 珍珠岛由一级破屋起步，每次交齐施工材料便替换房屋。第四级的精确注册是 `hermithouse`，第五级是 `hermithouse2`。第四级起有装饰评分组件，只有最后一级可开四格装饰槽及珍珠换装界面。[初始布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L70)、[阶段数据](../../../raw/current/scripts/prefabs/hermithouse.lua#L346-L350)、[第五级注册](../../../raw/current/scripts/prefabs/hermithouse.lua#L929-L940)、[组件分流](../../../raw/current/scripts/prefabs/hermithouse.lua#L825-L867)
- 查修屋材料或接入方式见[施工与换屋](#施工与换屋)。查珍珠茶店、温泉为什么不显示配方，先看[装饰区与解锁](#装饰区与解锁)。第五级施工要求珍珠满好感、装饰计分启用且分数至少为 0。珍珠之家是高好感时的显示名，与最后一级门禁分开计算。[解锁](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L267)、[名称选择](../../../raw/current/scripts/prefabs/hermithouse.lua#L353-L355)、[高好感](../../../raw/current/scripts/prefabs/hermitcrab.lua#L531-L536)

## 注册与构造

公共工厂 `MakeHermitCrabHouse` 为五个注册都设置结构标签、动画、光源、物理、网络、名称与灯柱搭档。四级、五级进入装饰区房屋清单，非专服还加部署提示。主模拟另装施工、房客、计分或容器等实际功能，最后调用当前阶段的初始化函数。[工厂与端边界](../../../raw/current/scripts/prefabs/hermithouse.lua#L733-L818)、[主模拟](../../../raw/current/scripts/prefabs/hermithouse.lua#L820-L902)、[注册返回](../../../raw/current/scripts/prefabs/hermithouse.lua#L926-L942)

| 等级与实际注册 | 当前可施工去向 | 阶段差异 |
|---|---|---|
| 1 · `hermithouse_construction1` | 交料到 `hermithouse_construction2` | 珍珠岛布局初始破屋，设 `nolight`，无装饰。[布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L70)、[一级初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L193-L195)、[破屋图标与灯](../../../raw/current/scripts/prefabs/hermithouse.lua#L820-L823) |
| 2 · `hermithouse_construction2` | 交料到 `hermithouse_construction3` | 恢复屋灯分支，依然没有装饰槽。[二级初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L199-L201)、[屋内回调](../../../raw/current/scripts/prefabs/hermithouse.lua#L373-L408) |
| 3 · `hermithouse_construction3` | 交料到 `hermithouse` | 槽 4 符号位显示假的灯笼裤 FX，无可取物品。[三级初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L205-L208)、[假 FX](../../../raw/current/scripts/prefabs/hermithouse.lua#L88-L96) |
| 4 · `hermithouse` | 解锁后交料到 `hermithouse2` | 装饰计分从这一档开始接线。假灯笼裤外，槽 2 符号位再挂假风铃。工地默认禁用，随后按好友和计分状态开关。[四级初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L303-L326)、[计分挂载](../../../raw/current/scripts/prefabs/hermithouse.lua#L851-L859) |
| 5 · `hermithouse2` | 施工终点 | 四格真装饰容器，附 `groomer`。保留计分、商店跟踪和房客。[五级初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L331-L350)、[容器与换装](../../../raw/current/scripts/prefabs/hermithouse.lua#L825-L849) |

五种形态的活动显示名由同一个 `displaynamefn` 选取。默认 `STRINGS.NAMES.HERMITHOUSE` 为「隐士之家」，`highfriendlevel` 标记为真时取 `HERMITHOUSE_PEARL` 的「珍珠之家」。NPC 好感级别大于 7 后会给自己和当前房屋打上该标记，房屋升级与存读档保留标记。[房名与覆盖键](../../../raw/current/scripts/prefabs/hermithouse.lua#L353-L355)、[保存](../../../raw/current/scripts/prefabs/hermithouse.lua#L35-L54)、[好感分档](../../../raw/current/scripts/prefabs/hermitcrab.lua#L531-L536)、[传播标签](../../../raw/current/scripts/prefabs/hermitcrab.lua#L770-L775)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L346634-L346657)

## 施工与换屋

| 当前阶段 | 到下一级所需材料 |
|---|---|
| 一级 | 饼干切割机壳 10、木板 10、萤火虫 1 |
| 二级 | 大理石 10、石砖 5、荧光果 3 |
| 三级 | 月岩 10、绳子 5、地毯地板 5 |
| 四级 | 月亮碎片 10、浮木桩 10、蜘蛛丝 10 |

材料来自当前注册名的 `CONSTRUCTION_PLANS`。建造交料按材料种类与缺口累计，余料处理后才回调房屋重新检查每项材料。全齐时先记录珍珠是否在家并要求放出房客，再取出房客引用，替换成下一级房并接管原房客。升级前在家时新屋会重新收她入内。NPC 收到 `home_upgraded` 按新屋登记修房任务，第三次修旧房于冬季盛宴期间完成还当即登记感伤装饰商店配方。[施工计划](../../../raw/current/scripts/recipes.lua#L1535-L1540)、[累计材料](../../../raw/current/scripts/components/constructionsite.lua#L87-L120)、[换屋与接管](../../../raw/current/scripts/prefabs/hermithouse.lua#L447-L488)、[任务消费者](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1159-L1172)

首次进入带容器的第五级房时，槽 1／4 放长筒袜／灯笼裤，槽 2／3 放两枚风铃。交给容器失败的物品会删除。四格过滤看 `hermithouse_ornament` 标签，容器入槽、离槽各自重建或移除显示 FX。可取的洗衣虽占槽却被计分排除。各阶段装饰见上表。[升级填充](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L514)、[容器过滤](../../../raw/current/scripts/containers.lua#L724-L753)、[入槽与离槽](../../../raw/current/scripts/prefabs/hermithouse.lua#L58-L86)、[计分排除](../../../raw/current/scripts/components/pearldecorationscore.lua#L535-L554)。物品详见 [[reference/prefabs/hermithouse-laundry|隐士屋洗衣]] 与 [[reference/prefabs/hermithouse-ornament|风铃]]。

## 装饰区与解锁

四级和五级房会跟踪当前住户，收到 `friend_level_changed`、装饰区启停或计分更新便重查。读取四级档时可恢复工地启用标志并重新接房客。迁居事件用 `IsInValidHermitCrabDecorArea` 启停房体计分，原始隐士岛、猴岛和月岛任务区域不通过。换屋会承续原屋的已启用计分，原屋未启用时还有有效地点分支。实际开商店配方和施工的外层条件是**当前追踪的珍珠满好感（本版 10 级）且计分组件已启用**。房体默认有计分组件并不能单独打开配方。[联动门禁](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L301)、[读档](../../../raw/current/scripts/prefabs/hermithouse.lua#L303-L341)、[升级保留与补启用](../../../raw/current/scripts/prefabs/hermithouse.lua#L516-L533)、[迁居事件](../../../raw/current/scripts/prefabs/hermithouse.lua#L851-L859)、[允许地点](../../../raw/current/scripts/componentutil.lua#L1973-L1992)、[好感级数](../../../raw/current/scripts/components/friendlevels.lua#L83-L89)、[十档奖励表](../../../raw/current/scripts/prefabs/hermitcrab.lua#L987-L998)。搬家入口见 [[reference/prefabs/hermitcrab-relocation-kit]]。

| 设施／施工 | 首次开放或恢复所需当前装饰分 | 已开放时低于此分收回 |
|---|---:|---:|
| 四级房升五级 | 0 | 0 |
| 珍珠的灯柱 | 10 | 5 |
| [[reference/prefabs/hermitcrab_teashop|茶店]] | 25 | 15 |
| [[reference/prefabs/hermithotspring|温泉工地]] | 60 | 50 |
| 多槽晾肉架 `meatrack_hermit_multi` | 90 | 80 |

各阈值在外层条件成立时使用。四档配方按珍珠的 `craftingstation` 已知状态在两个阈值间切换，风铃本身只追加五级房容器条件。站内开方与可放地点也分开，茶店、温泉这类设施由 `CanDeployHermitDecorationAtPoint` 对同一房屋的装饰区测试中心和所求半径的八个点。[分档表](../../../raw/current/scripts/prefabs/hermithouse.lua#L13-L28)、[切换实现](../../../raw/current/scripts/prefabs/hermithouse.lua#L224-L266)、[部署抽样](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)、[各配方落点](../../../raw/current/scripts/recipes.lua#L958-L978)

## 房客昼夜与灯

新屋初始化找不到已登记的珍珠且没有排队生成时，直接生成、接管并收她入屋。加载期后的小延迟检查若处于洞穴白昼或屋正在燃烧可放出已有住户，否则走留屋点灯逻辑。之后监听 `startcaveday`，未烧焦且住户在家时排第一次延迟，照度大于 0.8 才关灯再排出门，仍处于洞穴白昼时会重试。整日只有黄昏与夜晚的时段变更，也有独立放出入口。[家中初始化](../../../raw/current/scripts/prefabs/hermithouse.lua#L537-L602)、[无白天分支](../../../raw/current/scripts/prefabs/hermithouse.lua#L878-L883)

通常夜间由珍珠的 Brain 对仍然有效且未燃烧、未烧焦的家发 `GOHOME`，还受洞穴白昼照明和 `AllNightTest` 门禁。黄昏灯柱评分为 HIGH，或黄昏和夜晚占满 16 段时，会进 `AllNightTest` 的例外。回家动作经 NPC 状态图执行，`spawner:GoHome` 只收本屋房客并把她移出场景，触发屋内音效及稍后亮灯。重新出门的回调灭灯并把有生命组件的住户设为满血。[回家门禁与优先级](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L155-L173)、[夜间分支](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L751-L759)、[夜间例外](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1851-L1861)、[SG 执行动作](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L5227-L5250)、[GOHOME 组件分派](../../../raw/current/scripts/actions.lua#L2957-L2966)、[收人](../../../raw/current/scripts/components/spawner.lua#L295-L321)、[屋灯及住户生命值](../../../raw/current/scripts/prefabs/hermithouse.lua#L373-L444)

## 关联机制导航

| 类型／对象 | 本设施如何使用 | 条件与证据 |
|---|---|---|
| 组件 `constructionsite`／`spawner`／`inspectable` | 施工容器提交材料；登记唯一珍珠房客；一级以外返回检视状态 `BUILTUP` | 主模拟。前四级有施工组件，由拾取冲突与组件启用状态决定动作提示。[构造](../../../raw/current/scripts/prefabs/hermithouse.lua#L844-L875)、[检视状态](../../../raw/current/scripts/prefabs/hermithouse.lua#L617-L621)、[动作](../../../raw/current/scripts/componentactions.lua#L273-L289) |
| 组件 `pearldecorationscore`／`deployhelper` | 计算当前房屋装饰区及分数，部署时在非专服建或更新地块轮廓提示 | 四／五级。服务端用真实装饰区，客户端用部署轮廓数据查点。[计分挂载](../../../raw/current/scripts/prefabs/hermithouse.lua#L851-L859)、[显示与查询](../../../raw/current/scripts/prefabs/hermithouse.lua#L625-L678)、[计分组件](../../../raw/current/scripts/components/pearldecorationscore.lua#L430-L469) |
| 组件 `container`／`groomer` | 四格装饰容器。珍珠换装弹窗发出皮肤请求，珍珠已在屋内时可立即处理，屋外则 Brain 可优先回家处理 | 五级。`hermithouse.crabskin` 是房体上的网络字段。[容器／换装组件](../../../raw/current/scripts/prefabs/hermithouse.lua#L825-L842)、[换装回调](../../../raw/current/scripts/prefabs/hermithouse.lua#L707-L729)、[字段](../../../raw/current/scripts/prefabs/hermithouse.lua#L755-L761)、[Brain](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L687-L697) |
| 组件 `lightpostpartner`／覆雪辅助 | 房体设三处灯柱搭档连接，外观用分阶段的 `idle_stage`、覆雪辅助和三级以上的风效果 | 灯柱搭档组件与覆雪标签在公共端配置。[标签、光和资源](../../../raw/current/scripts/prefabs/hermithouse.lua#L763-L808)、[风动与覆雪](../../../raw/current/scripts/prefabs/hermithouse.lua#L885-L894) |
| 关联 Prefab `hermitcrab` | 自身持有 `friendlevels`、商店、`SGhermitcrab` 和 Brain，消费修屋、作息与换装 | NPC 主页待建；房体仅追这些接入。[出生入口](../../../raw/current/scripts/prefabs/hermithouse.lua#L580-L601)、[好感组件](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1983-L1987)、[SG／Brain 安装](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2034-L2040) |
| 皮肤 `hermithouse_yule`、`hermithouse_construction1_yule`、`hermithouse_construction2_yule`、`hermithouse_construction3_yule`、`hermithouse2_yule` | 五个基础注册各有 yule 皮肤。三级以上切换会处理预置风铃或默认四件装饰中的风铃，来源与普通装饰共用 | 升级替换时把旧房皮肤名的注册前缀改为新房；真品已有换位或更换时跳过默认摆法的整体皮肤同步。[五皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6969-L7010)、[四级皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7114-L7124)、[皮肤入口](../../../raw/current/scripts/prefabskin.lua#L4016-L4035)、[换房皮肤](../../../raw/current/scripts/prefabs/hermithouse.lua#L472-L476)、[默认摆法核验](../../../raw/current/scripts/prefabs/hermithouse.lua#L155-L189) |

## 常见陷阱与限制

- “珍珠之家”名称出现后，五级工地仍可处于禁用。好感至少 8 级即可见名称标记，施工开放走实际最高好感和计分门禁。[称谓阈值](../../../raw/current/scripts/prefabs/hermitcrab.lua#L531-L536)、[开启判据](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L265)
- 修屋产生的是原地实体替换。新房的房客归属重新登记，三四级房的假装饰只跟各自房体；可拿下的两件风铃、两件洗衣由首次升级至五级时新生成。[换房与接管](../../../raw/current/scripts/prefabs/hermithouse.lua#L456-L488)、[首次填槽](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L514)

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。核五个房体和同族皮肤注册、动态简中房名、四次施工和房客迁继、默认槽位、好感与装饰分门禁、房客进出与着灯。
- 未覆盖：珍珠全套好感任务与奖品、装饰分其他项目全表、各形态贴图资源及专服外观。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
