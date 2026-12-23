---
title: "蜂窝（beehive）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "野生蜂窝日常放工蜂，受击或作祟时可调出杀人蜂。核对冬季与冻融、普通与紧急蜂池、死亡与烧尽掉落的边界。"
aliases: ["beehive","蜂窝","野生蜂窝","蜂窝受击放杀人蜂","蜂窝掉蜜脾"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beehive.lua","languages/chinese_s.po","map/forest_map.lua","components/childspawner.lua","worldsettingsutil.lua","worldsettings_overrides.lua","components/health.lua","components/combat.lua","components/lootdropper.lua","tuning.lua","standardcomponents.lua","brains/beecommon.lua","components/worldsettingstimer.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 蜂窝（beehive）

## 快速判断

- 野生蜂窝有 200 生命值。日常放出工蜂，非致死受击或满足条件的作祟可调用 `killerbee` 防卫释放。[放蜂及季节调整](../../../raw/current/scripts/prefabs/beehive.lua#L88-L111)、[作祟](../../../raw/current/scripts/prefabs/beehive.lua#L113-L139)、[生命值及蜂池](../../../raw/current/scripts/prefabs/beehive.lua#L182-L199)
- 普通死亡处理先拆掉出蜂组件，再结算固定 3 蜜＋1 蜜脾；完整烧尽单走通用烧毁。制作和收蜜见[[reference/prefabs/beebox|蜂箱]]，近距离主动放杀人蜂见[[reference/prefabs/wasphive|杀人蜂蜂窝]]。[死亡](../../../raw/current/scripts/prefabs/beehive.lua#L77-L86)、[固定表与烧毁接线](../../../raw/current/scripts/prefabs/beehive.lua#L204-L222)

## 注册与构造

| 注册与显名 | 工厂及身份 | 差异与证据 |
|---|---|---|
| `beehive` 蜂窝 | 唯一工厂返回。带网络、地图图标、碰撞和 `hive`、`beehive` 等标签。服务端才挂生命、出蜂、防卫和掉落 | 地表世界生成映射 `bees` 含蜂窝与蜜蜂，映射项只表示候选。[构造及出蜂初始化](../../../raw/current/scripts/prefabs/beehive.lua#L150-L199)、[唯一返回](../../../raw/current/scripts/prefabs/beehive.lua#L229-L244)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L342060-L342062)、[布点映射](../../../raw/current/scripts/map/forest_map.lua#L187) |

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `childspawner`、`worldsettingstimer` | 管两池、普通放蜂与补充，使用同一套世界设置计时 helper，关蜂世界设置停定时入口并压空初始普通池 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[挂载](../../../raw/current/scripts/prefabs/beehive.lua#L186-L201)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1760-L1774)、[启停接线](../../../raw/current/scripts/worldsettingsutil.lua#L87-L121) |
| `health`、`combat`、`lootdropper`、`hauntable` | 驱动死亡掉落、受击和作祟放蜂 | [[reference/components/health]]、[[reference/components/combat]]、[[reference/components/lootdropper]]、[[reference/components/hauntable]]。[生命与出蜂](../../../raw/current/scripts/prefabs/beehive.lua#L182-L199)、[战利品及回调](../../../raw/current/scripts/prefabs/beehive.lua#L203-L231) |
| 燃烧、传播、冻结、覆雪、月雹及检查 | 燃烧在点燃与烧尽分段处理，冻结暂停普通放蜂、解冻完成重查 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/freezable]]、[[reference/components/lunarhailbuildup]]、[[reference/components/inspectable]]。[资源及组件接线](../../../raw/current/scripts/prefabs/beehive.lua#L208-L239) |
| `bee`、`killerbee`、`honey`、`honeycomb` | 依次为默认子体、防卫子体和固定掉落 | [[reference/prefabs/bee-fireflies]]、[[reference/prefabs/honey]]、[[reference/prefabs/honeycomb]]。[防卫名字](../../../raw/current/scripts/prefabs/beehive.lua#L88-L91)、[默认与产物](../../../raw/current/scripts/prefabs/beehive.lua#L186-L205) |

## 出蜂与防卫如何触发

- **日常出蜂。** `OnInit` 注册并同步 `isday`。进入白天才回调尝试启动，仍要过非冬季和未被冻结。冻结停常规放蜂，解冻完成另行调用同一启动函数，未再检查 `isday`。组件只停止放蜂时钟，补充另由世界设置计时器处理。默认普通池 5，紧急池 8，紧急统计半径 20；春季普通池上限取 `ceil(5×1.33)=7`，放出和补充基准均除以 1.33。[日常放蜂门禁](../../../raw/current/scripts/prefabs/beehive.lua#L25-L45)、[冻结和解冻](../../../raw/current/scripts/prefabs/beehive.lua#L55-L75)、[季节变化](../../../raw/current/scripts/prefabs/beehive.lua#L99-L111)、[启动和旧档](../../../raw/current/scripts/prefabs/beehive.lua#L141-L147)、[构造时配置](../../../raw/current/scripts/prefabs/beehive.lua#L186-L201)、[春季倍率](../../../raw/current/scripts/tuning.lua#L433)、[默认值](../../../raw/current/scripts/tuning.lua#L1149-L1154)、[两个计时器](../../../raw/current/scripts/worldsettingsutil.lua#L34-L58)、[停放蜂](../../../raw/current/scripts/components/childspawner.lua#L248-L275)
- **防卫放蜂的实际结果。** 击中回调显式将普通与紧急池的本次候选改为 `killerbee`，从池内成功生成后登记新子体。巢外蜂维持自己的实例，已在巢外的蜂被打可经自己的 `OnAttacked` 另请求同巢增援。放蜂要过有效巢、醒态或允许离屏、还有库存、存活和可找落点等门禁。紧急池以搜索半径内的非幽灵玩家数 × 每人 1 个计算预算。当前占用按 `maxemergencychildren - emergencychildreninside` 计，已死且尚未补回的紧急蜂仍占预算。点燃的调用不传攻击者和名字覆盖，按本巢默认类型用工蜂。[点燃](../../../raw/current/scripts/prefabs/beehive.lua#L47-L53)、[受击](../../../raw/current/scripts/prefabs/beehive.lua#L88-L97)、[生成与目标](../../../raw/current/scripts/components/childspawner.lua#L532-L576)、[登记与紧急人数](../../../raw/current/scripts/components/childspawner.lua#L615-L659)、[放蜂门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L736)、[死蜂清场](../../../raw/current/scripts/components/childspawner.lua#L749-L755)、[顺序释放](../../../raw/current/scripts/components/childspawner.lua#L758-L792)、[巢外蜂求援](../../../raw/current/scripts/brains/beecommon.lua#L12-L33)
- **作祟。** 先通过普通 `CanSpawn()` 与 `HAUNT_CHANCE_HALF` 的判定，才在 25 内查可战斗的角色／动物／怪物，排除昆虫、玩家鬼魂及`INLIMBO` 对象。找到可被锁定的目标才委托受击回调尝试放蜂。通过回调仍可能找不到安全生成位置。[作祟门禁](../../../raw/current/scripts/prefabs/beehive.lua#L113-L139)、[生成失败](../../../raw/current/scripts/components/childspawner.lua#L547-L576)

关闭蜂类世界设置时，`BEEHIVE_ENABLED` 停用外部放蜂／补充计时及紧急释放，并在构造时清空普通池。季节回调仍会以新上限和巢外数重算普通池，组件读档也会恢复普通池。有效受击等显式释放仍按普通池的库存及自身门禁判断。[受击与季更](../../../raw/current/scripts/prefabs/beehive.lua#L88-L111)、[构造开关](../../../raw/current/scripts/prefabs/beehive.lua#L186-L199)、[重填](../../../raw/current/scripts/components/childspawner.lua#L315-L320)、[读档恢复](../../../raw/current/scripts/components/childspawner.lua#L434-L454)、[两池门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L737)、[计时禁用](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100)

## 拆毁与着火

战斗扣血后若致死，`death` 先于战斗的受击回调处理。巢体移除 `childspawner`、切残巢动画、去掉碰撞、关循环音并掉落，因此这一击的后续受击回调已经没有出蜂组件。直接烧尽走 `DefaultBurntFn`，陆地上生成一团灰烬后移除。若正在燃烧时由战斗杀死，死亡掉落还会经过统一的燃烧改写，普通燃烧下蜜与蜜脾被改成灰烬，受控燃烧保留原掉落。[死亡事件](../../../raw/current/scripts/components/health.lua#L584-L603)、[扣血时机](../../../raw/current/scripts/components/combat.lua#L678-L687)、[随后受击回调](../../../raw/current/scripts/components/combat.lua#L715-L719)、[宿主收尾](../../../raw/current/scripts/prefabs/beehive.lua#L77-L97)、[固定表和接线](../../../raw/current/scripts/prefabs/beehive.lua#L204-L222)、[直接烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[烧毁回调选择](../../../raw/current/scripts/standardcomponents.lua#L190-L197)、[燃烧死亡改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)、[覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548)

## 常见陷阱与限制

- **解冻与紧急配额。** 解冻完成可独立尝试启动普通放蜂，仍要满足非冬季且未冻结。紧急释放按附近非幽灵玩家数计算配额，死去的紧急蜂在池内补回前仍占用配额。[解冻入口](../../../raw/current/scripts/prefabs/beehive.lua#L25-L45)、[冻融回调](../../../raw/current/scripts/prefabs/beehive.lua#L55-L75)、[人数与配额](../../../raw/current/scripts/components/childspawner.lua#L649-L660)、[占用判定](../../../raw/current/scripts/components/childspawner.lua#L729-L737)

## 验证记录

- 核验唯一注册、简中名、布点映射、两池释放、冻融及点燃条件、作祟筛选、死亡与烧毁的不同收尾。
- 未覆盖随机地图实际投放、寻路与战斗细节、燃烧和冻融竞态的实机表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
