---
title: "蜘蛛女王（spiderqueen）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "普通三级蜘蛛巢通过破巢门禁后生成蜘蛛女王，巢区密度决定旧巢是否保留。活女王能产蜘蛛随从并结成一级巢，符合变异条件的女王尸体可生成破碎蜘蛛洞。"
aliases: ["spiderqueen", "蜘蛛女王", "spiderqueencorpse", "蜘蛛女王尸体", "蜘蛛女王怎么生成", "蜘蛛女王掉落"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spiderqueen.lua", "prefablist.lua", "prefabs/spiderden.lua", "prefabs/moonspiderden.lua", "components/growable.lua", "worldsettings_overrides.lua", "tuning.lua", "entityscript.lua", "simutil.lua", "standardcomponents.lua", "entityreplica.lua", "components/combat.lua", "components/incrementalproducer.lua", "componentutil.lua", "components/health.lua", "components/lootdropper.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "stategraphs/SGspiderqueen.lua", "stategraphs/commonstates.lua", "brains/spiderqueenbrain.lua", "mainfunctions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛女王（spiderqueen）

## 快速判断

- 蜘蛛女王是普通蜘蛛巢成熟后可生成的活体巨兽。要判断旧巢是否保留，先看下方的破巢门禁和密度分支。女王产后跟随的普通蜘蛛、蜘蛛战士和护士蜘蛛属于 [[reference/prefabs/spider-creatures#注册与构造|蜘蛛家族]]。[破巢](../../../raw/current/scripts/prefabs/spiderden.lua#L262-L309) [产物回调](../../../raw/current/scripts/prefabs/spiderqueen.lua#L77-L96)
- 活女王可结成普通一级巢。符合条件的尸体另走裂隙前变异，生成 [[reference/prefabs/moonspiderden#注册与生成|破碎蜘蛛洞]]。两条路径各有自己的触发条件。[活体结巢](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L110-L135) [尸体目标](../../../raw/current/scripts/prefabs/corpses_defs.lua#L490-L509)
- 主模拟负责选敌、产仔和掉落。普通死亡可直接落战利品，也可先将战利品交给之后生成的尸体。动作帧查 [[reference/stategraphs/SGspiderqueen#关键流程|状态图]]，行为优先级查 [[reference/mechanisms/ai/spiderqueenbrain#关键流程|行为树]]。[端分界与接线](../../../raw/current/scripts/prefabs/spiderqueen.lua#L143-L173) [死亡掉落分支](../../../raw/current/scripts/entityscript.lua#L2188-L2205)

## 注册与构造

| 注册 | 初始化与关系 |
| --- | --- |
| `spiderqueen` | `prefablist.lua` 加载女王文件，`fn` 注册单个活体，简中键 `STRINGS.NAMES.SPIDERQUEEN` 为「蜘蛛女王」。公共构造设角色物理、动画、动态阴影、网络及 `spiderqueen`、`spider`、`epic` 等标签，`SetPristine` 后客户端早退。[加载](../../../raw/current/scripts/prefablist.lua#L1216) [注册](../../../raw/current/scripts/prefabs/spiderqueen.lua#L235) [构造](../../../raw/current/scripts/prefabs/spiderqueen.lua#L120-L151) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352659-L352662) |
| `spiderqueencorpse` | 独立的尸体实体，由 `corpses.lua` 按女王数据将 `creature .. "corpse"` 拼成注册名。公共构造挂尸体标签和显示名回调，名称沿用女王的 `NAMES` 键。主模拟复用 `SGspiderqueen`。女王定义配置裂隙前月亮变异，开关为 `SPAWN_MUTATED_SPIDERQUEEN`，目标为 `moonspiderden`。计时接线、侵蚀与掉落结算由通用遗体工厂处理，详见 [[reference/prefabs/corpses#生命周期|遗体的生命周期]]。[女王配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L490-L510) [拼名](../../../raw/current/scripts/prefabs/corpses.lua#L589) [工厂注册](../../../raw/current/scripts/prefabs/corpses.lua#L804-L815) [批量返回](../../../raw/current/scripts/prefabs/corpses.lua#L897-L909) [显示名](../../../raw/current/scripts/prefabs/corpses.lua#L60-L63) [端分界](../../../raw/current/scripts/prefabs/corpses.lua#L668-L696) [裂隙前状态图接线](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L291-L294) [状态图与通用计时](../../../raw/current/scripts/prefabs/corpses.lua#L768-L780) [通用侵蚀](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172) [通用掉落](../../../raw/current/scripts/prefabs/corpses.lua#L489-L496) |

## 普通蜘蛛巢怎样生成女王

1. `spiderden`、`spiderden_2`、`spiderden_3` 共用巢工厂。三级的下一成长阶段调用 `AttemptMakeQueen`。作祟先尝试引出防卫者，未走该返回分支而且巢为三级时，还可经小概率判定进入同一女王入口。[阶段表](../../../raw/current/scripts/prefabs/spiderden.lua#L568-L574) [作祟](../../../raw/current/scripts/prefabs/spiderden.lua#L582-L603) [安装](../../../raw/current/scripts/prefabs/spiderden.lua#L792-L799) [三个注册](../../../raw/current/scripts/prefabs/spiderden.lua#L838-L840)
2. 缺 `growable` 直接退出，关闭 `SPAWN_SPIDERQUEEN` 则重设三级表现并退出。装饰安抚（`bedazzled`）和正在使用的睡袋均挡住尝试。未找到严格 30 距离内的可见玩家时，将成长阶段重设为三级，下一任务按 61–120 秒的原始时长重排。该玩家检测未传 `isalive` 筛选，重排仍可受春季生长倍率影响。[门禁和重排](../../../raw/current/scripts/prefabs/spiderden.lua#L256-L290) [距离包装](../../../raw/current/scripts/entityscript.lua#L1452-L1455) [可见玩家检测](../../../raw/current/scripts/simutil.lua#L159-L172) [成长调时](../../../raw/current/scripts/components/growable.lua#L57-L78)
3. 通过门禁后，原版默认以旧巢为中心在 60 距离内数带 `spiderden` 或 `spiderqueen` 的实体，旧巢在这次计数内。此时先把旧巢降成一级并移除睡袋，35 帧后生成女王并进 `birth`。计数低于 4 时保留已降级的旧巢，达到或超过 4 时女王照常生成，随后移除旧巢。这个判定取自破巢开始时，世界设置可改检查半径及阈值。生成点先尝试距旧巢 1.25 的可通行且不靠近洞口的偏移，找不到合格偏移便用原位置。[计数和延迟](../../../raw/current/scripts/prefabs/spiderden.lua#L293-L309) [一级回调](../../../raw/current/scripts/prefabs/spiderden.lua#L178-L192) [阶段执行](../../../raw/current/scripts/components/growable.lua#L207-L219) [落点与移除](../../../raw/current/scripts/prefabs/spiderden.lua#L232-L254) [默认值](../../../raw/current/scripts/tuning.lua#L1114-L1120) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L420-L450)

普通巢的成长间隔和子体关联可从 [[reference/prefabs/plant-spawners#蜘蛛巢spiderden|蜘蛛卵部署资料]]继续查。活女王结巢由行为树择点后转入状态图，结茧动画结束替换为新的 `spiderden`。密度计数通过游戏标签区分实体，破碎蜘蛛洞也带 `spiderden`，属于巢区检查对象。[择点](../../../raw/current/scripts/brains/spiderqueenbrain.lua#L18-L45) [结巢](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L110-L135) [破碎巢标签](../../../raw/current/scripts/prefabs/moonspiderden.lua#L382)

## 关联机制导航

| 类型／对象 | 女王接入与边界 | 证据与入口 |
| --- | --- | --- |
| `health`、`combat` | 主模拟设最大生命 2500，基础攻击伤害 80、攻击距离 5、攻击周期 3 秒。换靶与受击反击入口见下。 | [挂载](../../../raw/current/scripts/prefabs/spiderqueen.lua#L164-L173) [常量](../../../raw/current/scripts/tuning.lua#L2011-L2015) |
| `health`、`combat` Replica | 实体在公共构造启用网络。两项组件由通用 Replica 注册表处理，活女王的服务端组件、SG 与 Brain 都在早退之后安装。 | [分界](../../../raw/current/scripts/prefabs/spiderqueen.lua#L120-L173) [组件接入](../../../raw/current/scripts/entityscript.lua#L648-L656) [Replica 表](../../../raw/current/scripts/entityreplica.lua#L5-L26) [SG 与 Brain](../../../raw/current/scripts/prefabs/spiderqueen.lua#L223-L230) |
| `sanityaura`、`sleeper`、`locomotor` | 对带 `spiderwhisperer` 的观察者返回零光环，其余为负 `SANITYAURA_HUGE`。睡眠组件监测光照、抗性 4。步速 1.75，蜘蛛网地皮的减速倍率设为 1，不触发蛛网，寻路忽略蛛网。 | [光环回调](../../../raw/current/scripts/prefabs/spiderqueen.lua#L58-L60) [挂载](../../../raw/current/scripts/prefabs/spiderqueen.lua#L177-L191) [步速常量](../../../raw/current/scripts/tuning.lua#L2011) |
| `burnable`、`propagator`、`freezable` | 大型角色燃烧 helper 同时挂 `burnable` 和 `propagator`，女王另用蜘蛛燃烧性。冰冻 helper 同样指定 `body`。 | [宿主](../../../raw/current/scripts/prefabs/spiderqueen.lua#L158-L161) [燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L287) [冰冻 helper](../../../raw/current/scripts/standardcomponents.lua#L361-L368) |
| `eater`、`drownable`、`inspectable`、`hauntable` | 肉类及怪物食物食谱并开启强健胃，挂入水与检查组件，作祟值设 `HAUNT_TINY`。 | [食谱](../../../raw/current/scripts/prefabs/spiderqueen.lua#L118) [挂载](../../../raw/current/scripts/prefabs/spiderqueen.lua#L195-L219) |
| `incrementalproducer`、`leader`、`lootdropper` | 女王读取随从数量，按附近玩家数计算生产预算，产物回调生成蜘蛛并加为随从。战利品组件同时负责实际生成产物以及死亡掉落。 | [[reference/components/incrementalproducer#按蜘蛛女王的计数brain-与动画帧分工|组件的女王接入]] [配置](../../../raw/current/scripts/prefabs/spiderqueen.lua#L201-L216) [产物](../../../raw/current/scripts/prefabs/spiderqueen.lua#L73-L112) |
| `deathloothandler` | 活体死亡结算时按需添加，若判定留尸，战利品清单在此暂存。 | [动态装配](../../../raw/current/scripts/entityscript.lua#L2173-L2180) [留尸分支](../../../raw/current/scripts/entityscript.lua#L2188-L2205) |
| `SGspiderqueen`、`spiderqueenbrain` | 活体装配二者。尸体由专用工厂装配同一个 SG，使用尸体初始状态和变异分支。 | [[reference/stategraphs/SGspiderqueen#关键流程|动作时序]]、[[reference/mechanisms/ai/spiderqueenbrain#关键流程|行为选择]] [活体接入](../../../raw/current/scripts/prefabs/spiderqueen.lua#L223-L224) [尸体接入](../../../raw/current/scripts/prefabs/corpses.lua#L768-L780) |
| `spider_queen`、`spider_queen_build` | 活体设置 bank、build 和循环待机动画。资源表声明 build 动画包、`spider_queen.zip` 和 `spider_queen_2.zip`。 | [资源声明](../../../raw/current/scripts/prefabs/spiderqueen.lua#L1-L8) [使用](../../../raw/current/scripts/prefabs/spiderqueen.lua#L143-L145) |

## 受击与随从

- 主动换靶回调间隔 3 秒，活着且未睡时在 10 距离内查可见实体。候选需带 `character`、`_combat`，排除 `spiderwhisperer`、`spiderdisguise`、`INLIMBO`，排除非玩家 `monster`，再由 `combat:CanTarget` 判断。被攻击且事件提供攻击者时，宿主另走 `SetTarget` 与 `ShareTarget`，最多向两名成功接受的活女王分享目标，分享半径以 30 为基础并过春季战斗倍率。伪装的主动扫描过滤只作用于换靶回调。[换靶与反击](../../../raw/current/scripts/prefabs/spiderqueen.lua#L36-L71) [组件接线](../../../raw/current/scripts/prefabs/spiderqueen.lua#L169-L173) [实体筛选](../../../raw/current/scripts/simutil.lua#L31-L42) [分享实现](../../../raw/current/scripts/components/combat.lua#L188-L218) [季节倍率](../../../raw/current/scripts/simutil.lua#L560-L564)
- 产物回调执行时读当前战斗目标。无目标时选普通蜘蛛，有目标才以目标的运气调整 45% 基础概率。特殊抽取成功后，再以 50% 选择蜘蛛战士，否则选护士蜘蛛。生成成功会放到母体背面，让蜘蛛进入 `taunt` 并加入女王随从，有目标时尝试把该目标交给蜘蛛。生产预算的扣减与产物是否生成是两个阶段，细节见 [[reference/components/incrementalproducer#关键接口|组件]]。[产物回调](../../../raw/current/scripts/prefabs/spiderqueen.lua#L77-L96) [运气公式](../../../raw/current/scripts/componentutil.lua#L2172-L2175) [随机判定](../../../raw/current/scripts/componentutil.lua#L2237-L2246) [基础概率](../../../raw/current/scripts/tuning.lua#L9421-L9422) [预算消费](../../../raw/current/scripts/components/incrementalproducer.lua#L39-L50)

## 死亡、留尸与月亮变异

1. 活体的基础死亡战利品表为 4 怪物肉、4 [[reference/prefabs/silk#获得路径|蜘蛛丝]]、1 蜘蛛卵、1 蜘蛛帽。生命组件判定留尸资格时，死亡瞬间仍在燃烧会在世界留尸与变异检查之前被拦下。通过尸体状态检查的实体可由前置的 `forcecorpse` 分支放行。普通死亡进入 `death` 调用 `DropDeathLoot`，未标记留尸便直接掉落，结算时仍着火可能转换物品。已标记留尸则先存清单，实际生成的 `spiderqueencorpse` 才接收它。控制台平台上的范围成就由活体的 `death` 监听提交。[基础表](../../../raw/current/scripts/prefabs/spiderqueen.lua#L22-L34) [死亡时判定](../../../raw/current/scripts/components/health.lua#L584-L592) [留尸门禁](../../../raw/current/scripts/componentutil.lua#L1546-L1561) [死亡状态](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L238-L253) [掉落分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200) [燃烧转换](../../../raw/current/scripts/components/lootdropper.lua#L415-L444) [尸体转交](../../../raw/current/scripts/componentutil.lua#L1563-L1579) [成就回调](../../../raw/current/scripts/prefabs/spiderqueen.lua#L114-L116) [调用边界](../../../raw/current/scripts/mainfunctions.lua#L362-L369)
2. 留尸资格可来自世界留尸管理器或变异检查。女王的裂隙前月亮变异独立受 `SPAWN_MUTATED_SPIDERQUEEN` 控制，常规检查需有对应状态并且允许变异，按区域倍率和有效击杀者运气做缓存抽取。通过检查并生成尸体时启动复苏计时。尸体生成后被点燃是另一条路径，点燃停止复苏计时，烧尽回调可结算尸体战利品。[变异门禁与抽取](../../../raw/current/scripts/componentutil.lua#L1483-L1522) [留尸与复苏接入](../../../raw/current/scripts/componentutil.lua#L1546-L1597) [女王配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L490-L509) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L3977-L3989) [计时](../../../raw/current/scripts/prefabs/corpses.lua#L359-L382) [尸体燃烧回调](../../../raw/current/scripts/prefabs/corpses.lua#L29-L43) [挂载](../../../raw/current/scripts/prefabs/corpses.lua#L750-L756)
3. 复苏计时结束会尝试启动变异，尸体须仍为 `persists`。此时实体休眠会直接生成 [[reference/prefabs/moonspiderden#注册与生成|破碎蜘蛛洞]]、设置到原位置并移除尸体，跳过巢的 `OnMutatePost` 和尸体的 `DropCorpseLoot`。此时实体处于唤醒状态则进入状态图。若状态持续到第 93 帧，就生成巢、调用巢的入场回调，再结算尸体掉落。动画期间的实体休眠与唤醒见 [[reference/stategraphs/SGspiderqueen#死亡与尸体状态|死亡与尸体状态]]。[计时事件](../../../raw/current/scripts/prefabs/corpses.lua#L359-L368) [复苏分流](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279) [直接替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448) [设置帧](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L336) [变异生成及落物](../../../raw/current/scripts/stategraphs/commonstates.lua#L2662-L2711) [尸体掉落](../../../raw/current/scripts/prefabs/corpses.lua#L489-L496)

## 常见陷阱与限制

- 修改 `SPAWN_SPIDERQUEEN` 影响普通巢破巢，修改 `SPAWN_MUTATED_SPIDERQUEEN` 影响尸体变异。密度阈值用于选择是否保留旧巢。活女王产生新的普通巢则由自身行为树另行择点。[破巢](../../../raw/current/scripts/prefabs/spiderden.lua#L263-L309) [尸体开关](../../../raw/current/scripts/prefabs/corpses_defs.lua#L505-L510) [活体择点](../../../raw/current/scripts/brains/spiderqueenbrain.lua#L18-L45)

## 验证记录

- 源码审阅于 2026-11-22，Steam build 26474873。核对活体与尸体注册、简中名称来源、普通巢门禁、战斗和产物接入、死亡以及尸体变异结算。
- 未穷举世界设置组合、巢区地形、特殊节日与借道读档等支路。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
