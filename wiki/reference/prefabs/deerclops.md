---
title: "独眼巨鹿与晶体独眼巨鹿（deerclops、mutateddeerclops）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "普通独眼巨鹿由季节袭击生成，可条件留尸并经月亮裂隙附身生成晶体独眼巨鹿。两种形态共用状态图和行为树，冰刺、冰枪与冰圈各有结算入口，眼球与晶体战利品走不同掉落表。"
aliases: ["deerclops", "mutateddeerclops", "deerclopscorpse", "独眼巨鹿", "晶体独眼巨鹿", "巨鹿刷新", "巨鹿留尸", "巨鹿冰枪", "巨鹿掉落"]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deerclops.lua", "prefabs/forest.lua", "components/deerclopsspawner.lua", "prefabs/corpses_defs.lua", "prefabs/corpses.lua", "prefabs/corpse_gestalt.lua", "brains/corpse_gestalt_brain.lua", "stategraphs/SGlunarthrall_plant_gestalt.lua", "mainfunctions.lua", "componentutil.lua", "components/health.lua", "entityscript.lua", "entityreplica.lua", "components/lootdropper.lua", "stategraphs/commonstates.lua", "stategraphs/SGdeerclops.lua", "brains/deerclopsbrain.lua", "standardcomponents.lua", "prefabs/deerclops_icespike_fx.lua", "prefabs/deerclops_laser.lua", "prefabs/deerclops_mutated_fx.lua", "prefabs/deerclops_eyeball.lua", "prefabs/deerclopseyeball_sentryward.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 独眼巨鹿与晶体独眼巨鹿（deerclops、mutateddeerclops）

## 快速判断

- 职责与适用：独眼巨鹿是森林世界季节袭击的生物首领。晶体独眼巨鹿是普通巨鹿尸体的裂隙突变产物，装配平面伤害以及冰枪、冰圈和狂暴逻辑。两者共用 `SGdeerclops` 与 `deerclopsbrain`。[世界安装与出场](../../../raw/current/scripts/prefabs/forest.lua#L642-L660)、[尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L173-L190)、[晶体配置](../../../raw/current/scripts/prefabs/deerclops.lua#L665-L704)、[共用加载](../../../raw/current/scripts/prefabs/deerclops.lua#L419-L462)
- 优先使用：查 [季节袭击与裂隙突变](#季节袭击与裂隙突变) 确认生成路径，查 [[reference/stategraphs/SGdeerclops#攻击请求和命中|状态图的攻击请求和命中]] 区分追击门禁、出手和扣血。[生成入口](../../../raw/current/scripts/components/deerclopsspawner.lua#L165-L194)、[状态分流](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L287-L318)
- 重要副作用：普通掉表含独眼巨鹿眼球，眼球可另交存于冰眼结晶器。晶体形态改用腐烂物、纯粹辉煌、冰和草图的表，核化液（`coolant`）取决于当次战利品生成时的世界进度。条件留尸还会改变结算时间。[掉表](../../../raw/current/scripts/prefabs/deerclops.lua#L329-L354)、[核化液掉落](../../../raw/current/scripts/prefabs/deerclops.lua#L650-L654)、[核化液简中键](../../../raw/current/scripts/languages/chinese_s.po#L344430-L344432)、[两种结算](../../../raw/current/scripts/entityscript.lua#L2189-L2200)
- 修改边界：战斗、出场、掉落和效果接线由主模拟执行。晶体巨鹿的随眼火焰为非联网的本地实体，地面冰圈另有实体和主模拟更新，见 [关联机制导航](#关联机制导航)。[共用端分界](../../../raw/current/scripts/prefabs/deerclops.lua#L370-L408)、[本地表现](../../../raw/current/scripts/prefabs/deerclops.lua#L625-L662)、[冰圈更新](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L340-L355)

## 注册与构造

| 注册名与简中名 | 工厂与初始化分界 | 关键差异 |
|---|---|---|
| `deerclops`，独眼巨鹿 | `normalfn` 调 `commonfn`，公共端安装网络、巨型物理、四向与 `deerclops` bank，通常用 `deerclops_build`。冬季盛宴改 `deerclops_yule` 并在公共端装红灯。主模拟再补普通专属组件 | 生命 4000、普通基础伤害 150、攻击距离 8、周期 4 秒。装 `sleeper` 与 `freezable`，冬季盛宴再置 `yule`、`haslaserbeam`、装 `timer` 和灯光状态监听。[注册](../../../raw/current/scripts/prefabs/deerclops.lua#L709-L711)、[共同段](../../../raw/current/scripts/prefabs/deerclops.lua#L370-L408)、[专属段](../../../raw/current/scripts/prefabs/deerclops.lua#L484-L532)、[数值](../../../raw/current/scripts/tuning.lua#L1075-L1079)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L344825-L344827) |
| `mutateddeerclops`，晶体独眼巨鹿 | `mutatedfn` 复用 `commonfn`，以 `deerclops_mutated` 为 build，公共端附加 `lunar_aligned`、`gestaltmutant`、`noepicmusic` 和 `soulless`，独立的外观同步见下节 | 生命 6000、普通基础伤害 150、平面基础伤害 30、初始攻击距离 13、周期 3 秒。置 `hasiceaura`、`hasknockback`、`hasicelance`、`hasfrenzy`、`ignorebase` 和 `sg.mem.nocorpse`，装 `timer`、`planarentity`、`planardamage`。[注册](../../../raw/current/scripts/prefabs/deerclops.lua#L709-L711)、[公共专属段](../../../raw/current/scripts/prefabs/deerclops.lua#L625-L647)、[主模拟专属段](../../../raw/current/scripts/prefabs/deerclops.lua#L656-L704)、[数值](../../../raw/current/scripts/tuning.lua#L7952-L7962)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L348865-L348867) |

## 关联机制导航

### 组件与同步

| 对象 | 宿主的配置／用法 | 入口与证据 |
|---|---|---|
| `locomotor`、`knownlocations` | 两活体均先装移动组件再加载 SG，步速设为 3。位置记录保存 `targetbase`、`home`、`spawnpoint` 等 Brain 输入 | [[reference/components/locomotor#关键接口]]、[[reference/components/knownlocations#关键接口]]、[装配](../../../raw/current/scripts/prefabs/deerclops.lua#L419-L462)、[使用](../../../raw/current/scripts/brains/deerclopsbrain.lua#L50-L79) |
| `health`、`combat`、`explosiveresist` | 两活体均安装。`combat` 每秒重选一次，普通无武器伤害对适用玩家伤害倍率的目标乘 0.5。晶体形态额外挂 `planarentity`、`planardamage`。`combat`／`health` 走组件 Replica 注册 | [[reference/components/combat#伤害与事件顺序]]、[[reference/components/health]]、[[reference/components/explosiveresist]]、[[reference/components/planarentity]]、[[reference/components/planardamage]]、[共用组装](../../../raw/current/scripts/prefabs/deerclops.lua#L434-L445)、[晶体组装](../../../raw/current/scripts/prefabs/deerclops.lua#L677-L687)、[倍率](../../../raw/current/scripts/tuning.lua#L1075-L1079)、[Replica 表](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[装载](../../../raw/current/scripts/entityscript.lua#L650-L653) |
| `burnable`、`propagator` | `MakeLargeBurnableCharacter` 给两者设 10 秒燃烧、`canlight=false`、火焰符号 `swap_fire` 和不接受热量的传播组件。晶体形态替换火焰预制件和起火／熄火回调，置 `nocharring` | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[调用](../../../raw/current/scripts/prefabs/deerclops.lua#L427-L430)、[helper](../../../raw/current/scripts/standardcomponents.lua#L277-L288)、[晶体改写](../../../raw/current/scripts/prefabs/deerclops.lua#L689-L697) |
| `sleeper`、`freezable`、`timer` | 普通巨鹿的困倦抗性和巨大体型冻结 helper 的抗性均为 4。`ShouldSleep`／`ShouldWake` 分别固定返回假／真。普通冬季盛宴才挂 `timer` 作激光冷却；晶体挂 `timer` 作失衡计时 | [[reference/components/sleeper#关键接口]]、[[reference/components/freezable#关键接口]]、[[reference/components/timer#关键接口]]、[普通组件](../../../raw/current/scripts/prefabs/deerclops.lua#L513-L529)、[测试函数](../../../raw/current/scripts/prefabs/deerclops.lua#L152-L158)、[冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L370-L377)、[晶体计时器](../../../raw/current/scripts/prefabs/deerclops.lua#L675-L677)、[失衡计时](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1517-L1530) |
| `sanityaura`、`inspectable`、`drownable` | 两活体有目标用负 `SANITYAURA_HUGE`，无目标用负 `SANITYAURA_LARGE`；检视组件登记浏览，落水接公共沉没和冲上岸状态 | [[reference/components/inspectable]]、[[reference/components/drownable]]、[光环](../../../raw/current/scripts/prefabs/deerclops.lua#L99-L101)、[安装](../../../raw/current/scripts/prefabs/deerclops.lua#L427-L428)、[检视和溺水](../../../raw/current/scripts/prefabs/deerclops.lua#L449-L458)、[落水状态](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1893-L1895) |
| `lootdropper`、`deathloothandler` | 两活体装战利品组件。SG 死亡链写战利品级别时按需装 `deathloothandler`；通过它暂存尸体清单和级别 | [[reference/components/lootdropper#关键接口]]、[掉落组件](../../../raw/current/scripts/prefabs/deerclops.lua#L449)、[级别与留尸](../../../raw/current/scripts/entityscript.lua#L2173-L2206)、[死亡态](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L765-L776) |
| `temp8faced`、本地 `gestalt`、冬季盛宴红灯 | 晶体巨鹿在非专服端创建非联网的本地眼焰，父挂宿主并跟随 `swap_gestalt_flame`；`temp8faceddirty` 同步眼焰转向模式。非专服端另轮询本地玩家来请求战斗音乐。普通冬季盛宴光效由 `newstate` 和 SG 时间线调整 | [眼焰工厂及转向](../../../raw/current/scripts/prefabs/deerclops.lua#L536-L587)、[音乐和同步](../../../raw/current/scripts/prefabs/deerclops.lua#L612-L662)、[冬季盛宴红灯](../../../raw/current/scripts/prefabs/deerclops.lua#L278-L285)、[建灯与监听](../../../raw/current/scripts/prefabs/deerclops.lua#L484-L529) |

### 决策、命中与相关实体

| 对象 | 宿主接线 | 入口与证据 |
|---|---|---|
| `SGdeerclops`、`deerclopsbrain` | 两活体共用。Brain 选追击、拆基地、游荡或提交长冰请求；SG 按变体字段和当时状态选招，接动作、命中、失衡、成尸与突变演出 | [[reference/mechanisms/ai/deerclopsbrain#关键流程]]、[[reference/stategraphs/SGdeerclops#关键流程]]、[装配](../../../raw/current/scripts/prefabs/deerclops.lua#L419-L462) |
| `deerclops_icespike_fx` | 同一 `attack` 派发地面尖刺。FX 带主人引用并在动画后回池，SG 按各落点向 `combat` 发攻击；宿主删除时清理已入池对象 | [[reference/prefabs/deerclops_icespike_fx#关联机制导航]]、[SG 派发与判伤](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L41-L89)、[回池](../../../raw/current/scripts/prefabs/deerclops_icespike_fx.lua#L6-L17)、[移除清理](../../../raw/current/scripts/prefabs/deerclops.lua#L223-L239) |
| `deerclops_laser`、`deerclops_laserempty` | 冬季盛宴普通巨鹿的激光载体负责落点判伤。末尾两载体改由自身 `combat` 执行。焦痕、烟团和命中闪光是载体生成的表现 | [[reference/prefabs/deerclops_laserscorch#关联机制导航]]、[派发](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L177-L224)、[载体](../../../raw/current/scripts/prefabs/deerclops_laser.lua#L39-L125) |
| 晶体巨鹿冰枪落点、冰圈与燃烧表现 | `deerclops_icelance_ping_fx` 预警，`deerclops_impact_circle_fx` 落点冰圈，`deerclops_aura_circle_fx` 身边冰圈。两冰圈自身更新加冷、降温、灭火和加困倦；冰枪物理和位面伤害由 SG 出手。`deerclops_spikefire_fx` 由燃烧回调生成、跟随选定符号，熄火时淡出 | [[reference/prefabs/deerclops_icelance_ping_fx#关联机制导航]]、[冰枪](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1133-L1163)、[身边冰圈](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1239-L1250)、[冰圈规则](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L213-L248)、[冰火回调](../../../raw/current/scripts/prefabs/deerclops.lua#L307-L327) |
| 独眼巨鹿眼球与冰眼结晶器 | 眼球是普通巨鹿的共享表条目。眼球实体的 `deerclops_eyeball` 标签符合结晶器持物白名单，交存后由设施控制覆温、小冰川和近身冰圈 | [[reference/prefabs/boss-parts#获得|独眼巨鹿眼球]]、[[reference/prefabs/deerclops-sentryward#放入眼球和作用范围|冰眼结晶器]]、[普通掉表](../../../raw/current/scripts/prefabs/deerclops.lua#L329-L341)、[物品标签](../../../raw/current/scripts/prefabs/deerclops_eyeball.lua#L21)、[设施白名单](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L485-L488) |
| `lunarriftmutationsmanager`、`wagboss_tracker` | 晶体巨鹿死亡时若世界有前者，则登记击杀任务。后者的击败状态由掉落准备函数读取，满足才加入 `coolant` | [[reference/components/lunarriftmutationsmanager#关键接口]]、[[reference/components/wagboss_tracker#关键接口]]、[击杀回调](../../../raw/current/scripts/prefabs/deerclops.lua#L301-L305)、[战利品准备](../../../raw/current/scripts/prefabs/deerclops.lua#L650-L654)、[注册监听](../../../raw/current/scripts/prefabs/deerclops.lua#L689-L697) |

## 季节袭击与裂隙突变

- **森林袭击。** `forest` 主模拟安装 `deerclopsspawner`。常规调度要求有玩家、世界日序严格大于 `NO_BOSS_TIME`，并且在冬季或允许离季袭击。预警选视觉陆地、处于已知区域且无 `nohasslers` 的玩家；周边建筑数用于选人偏好，尝试轮数用尽仍可取建筑不足的合格玩家。`ReleaseHassler` 先查世界首个 `deerclops` 标签实体，两活体和 `deerclopscorpse` 均带该标签。未找到才选落点，优先恢复暂存记录，否则生成普通 `deerclops`。[安装](../../../raw/current/scripts/prefabs/forest.lua#L642-L660)、[资格和挑选](../../../raw/current/scripts/components/deerclopsspawner.lua#L54-L102)、[落点与释放](../../../raw/current/scripts/components/deerclopsspawner.lua#L152-L194)、[活体标签](../../../raw/current/scripts/prefabs/deerclops.lua#L386-L391)、[尸体标签](../../../raw/current/scripts/prefabs/corpses_defs.lua#L173-L190)
- **天灾信标与离场。** 信标通过视觉陆地、未有登记中的袭击者、附近玩家运气判定及 `AllowedToAttack({skipcycles=true})` 后，约 5–25 秒后重取 35 内玩家，经同一释放函数处理。日序门可略过，仍须满足冬季／离季设置。普通巨鹿想离开且实体休眠时，先清拆除计数再发 `storehassler` 后移除。进入非冬季时，如禁止离季攻击且实体已休眠，则发暂存事件后移除，该支保留计数。晶体形态因 `ignorebase` 不暂存，但仍走共用的休眠离场判定。[信标](../../../raw/current/scripts/components/deerclopsspawner.lua#L261-L277)、[袭击资格](../../../raw/current/scripts/components/deerclopsspawner.lua#L54-L60)、[保存恢复](../../../raw/current/scripts/components/deerclopsspawner.lua#L173-L180)、[离场](../../../raw/current/scripts/prefabs/deerclops.lua#L82-L97)、[两条移除链](../../../raw/current/scripts/prefabs/deerclops.lua#L160-L177)、[晶体标记](../../../raw/current/scripts/prefabs/deerclops.lua#L668-L675)
- **普通留尸。** 普通形态有 `corpse` 状态且未设 `nocorpse`。原版初判先检查燃烧，再查尸体保留管理器和月变。月亮裂隙突变要求开关打开、允许该状态，在存在 `riftspawner` 时月亮传送门活跃，位置不在海上也没有燃烧，并通过一次缓存的运气判定。`deerclopscorpse` 是 `corpses.lua` 按 `creature.."corpse"` 注册的独立遗体，取巨鹿配置并复用同一 SG，裂隙产物覆盖为 `mutateddeerclops`。[普通及晶体开关](../../../raw/current/scripts/prefabs/deerclops.lua#L518-L526)、[晶体排除](../../../raw/current/scripts/prefabs/deerclops.lua#L668-L677)、[留尸与突变门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1481)、[环境与概率](../../../raw/current/scripts/componentutil.lua#L1495-L1497)、[判定](../../../raw/current/scripts/componentutil.lua#L1525-L1561)、[尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L173-L190)、[拼名](../../../raw/current/scripts/prefabs/corpses.lua#L589)、[注册](../../../raw/current/scripts/prefabs/corpses.lua#L814)、[数据循环](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909)
- **附身。** 留尸替换时再检查突变资格，成功才走 `SetGestaltCorpse`，令尸体生成追踪它的 `corpse_gestalt`。虚影距目标在 1 单位内时转 `infest_corpse`，在该状态第 19 帧复查遗体实体有效后启动附身。附身启动时尸体须仍持久化。清醒路径进尸体的突变前摇和动画，生成晶体巨鹿后进 `corpse_lunarrift_mutate_pst` 再进 `taunt`；读档进入清醒附身时可跳过前摇。休眠路径可调 `ReplacePrefab` 原地换出晶体巨鹿，跳过上述演出。追踪到 Gestalt 后休眠还会安排延迟附身，唤醒会取消该任务。[再次判定](../../../raw/current/scripts/componentutil.lua#L1563-L1602)、[派 Gestalt](../../../raw/current/scripts/prefabs/corpses.lua#L302-L356)、[附身启动](../../../raw/current/scripts/prefabs/corpses.lua#L243-L267)、[尸体回调](../../../raw/current/scripts/prefabs/corpses.lua#L371-L377)、[目标追踪](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L47-L62)、[接近后入态](../../../raw/current/scripts/brains/corpse_gestalt_brain.lua#L24-L31)、[附身帧](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L148-L158)、[直接替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[演出与生成](../../../raw/current/scripts/stategraphs/commonstates.lua#L2753-L2821)、[巨鹿出场设置](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1967-L1973)

## 死亡、掉落与留尸边界

| 场景 | 结果 | 依据 |
|---|---|---|
| 普通独眼巨鹿的基础清单 | `meat` ×8、`deerclops_eyeball` ×1、`chesspiece_deerclops_sketch` ×1。正常进 `death` 时立刻调用 `DropDeathLoot`，按 `health.is_corpsing` 选择生成清单暂存或通过 `DropLoot` 掷表并落地 | [表和绑定](../../../raw/current/scripts/prefabs/deerclops.lua#L329-L341)、[绑定](../../../raw/current/scripts/prefabs/deerclops.lua#L505-L511)、[死亡起手](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L765-L776)、[分支](../../../raw/current/scripts/entityscript.lua#L2189-L2206) |
| 晶体独眼巨鹿的基础清单 | `spoiled_food` ×3 保底另 1 条 0.50，`purebrilliance` 与 `ice` 各 ×1 保底另各 1 条 0.75，`chesspiece_deerclops_mutated_sketch` ×1。`LootSetupFn_mutated` 在生成清单时可另加入核化液（`coolant`）×1。概率为幸运修正前的表值 | [表](../../../raw/current/scripts/prefabs/deerclops.lua#L343-L354)、[核化液掉落](../../../raw/current/scripts/prefabs/deerclops.lua#L650-L654)、[核化液简中键](../../../raw/current/scripts/languages/chinese_s.po#L344430-L344432)、[先设置再掷骰](../../../raw/current/scripts/components/lootdropper.lua#L173-L225)、[追加固定清单](../../../raw/current/scripts/components/lootdropper.lua#L236-L240) |
| 普通巨鹿留尸与突变 | 成功替换时把已暂存清单交给遗体。晶体路线的 `SetGestaltCorpse` 在标有 `epiccorpse` 的巨鹿遗体上当场结算并清空清单；通常无需等 Gestalt 真正附身。只因尸体保留资格留下、未进附身的遗体按其自身清理／烧毁等途径结算 | [尸体标签](../../../raw/current/scripts/prefabs/corpses_defs.lua#L173-L190)、[交接](../../../raw/current/scripts/componentutil.lua#L1563-L1602)、[当场结算](../../../raw/current/scripts/prefabs/corpses.lua#L371-L377)、[尸体提交](../../../raw/current/scripts/prefabs/corpses.lua#L489-L496)、[燃烧分支](../../../raw/current/scripts/prefabs/corpses.lua#L38-L52)、[侵蚀](../../../raw/current/scripts/prefabs/corpses.lua#L158-L174) |
| 冬季盛宴与燃烧改写 | 正常 `DropLoot` 按宿主名或尸体覆写名分配树饰。普通巨鹿 `yule` 的第 32 帧额外抛灯饰 `winter_ornament_light1`，与 `DropLoot` 的首领树饰分支分开。仍在燃烧时 `DropLoot` 可改写基础清单，普通燃烧下眼球可变成灰；晶体巨鹿死亡进态先掉落再处理熄火流程 | [树饰配置](../../../raw/current/scripts/tuning.lua#L3608-L3626)、[遗体覆写名](../../../raw/current/scripts/prefabs/corpses.lua#L744-L745)、[烧毁与节庆](../../../raw/current/scripts/components/lootdropper.lua#L414-L464)、[进态与灯饰](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L768-L792)、[晶体熄火帧](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L823-L837) |

## 常见陷阱与限制

- **已判能留尸与实际留尸分开。** `health` 初判通过而宿主在休眠时，可立刻切 `corpse` 并同步强制替换，跳过尚排队的 `death` 和它生成清单的入口。睡得稍晚则可能已暂存清单，但跳过后续的第 32 帧灯饰。`corpse` 重判失败会直接进入侵蚀分支，已暂存的清单没有由此分支补落地。冬季盛宴读档时满足加载条件且战利品级别低于 2 才补灯饰；详见 [[reference/stategraphs/SGdeerclops#死亡与成尸|死亡与成尸]]。[死亡与休眠](../../../raw/current/scripts/components/health.lua#L561-L610)、[排队与同步](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[替换重判](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585)、[读档补灯饰](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1895-L1915)
- **冰圈半径、冰枪可选距离和普攻点阵各读自己的参数。** 晶体形态 `combat` 初始攻击距离为 13，普通攻击尖刺的路径仍由普通巨鹿的距离常量 8 布点。冰枪前摇后的落点由前向投影和 6–14 的夹取求得，落点伤害以其为圆心在半径 5.5 内独立判定。冰眼结晶器则从持物状态开启另一套环境覆温和冰圈。[初始距离](../../../raw/current/scripts/prefabs/deerclops.lua#L679-L687)、[常量](../../../raw/current/scripts/tuning.lua#L1075-L1079)、[尖刺布点](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L97-L146)、[落点攻击](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L226-L249)、[落点定位](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1100-L1135)、[设施接线](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L153-L188)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核验两活体注册、简中名称、主模拟及本地装配、季节／信标释放、普通尸体工厂、附身与掉落分支、冰刺／激光／冰枪／冰圈职责及眼球收存关系。
- 未覆盖所有其他模组或控制台生成入口、食尸与干预 Gestalt 的完整通用机制、寻路的实际出场点、客户端晚加入表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
