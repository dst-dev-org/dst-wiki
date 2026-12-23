---
title: 猪人与猪人守卫
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查猪人与守卫的喂食招募、警戒、变身和掉落，以及月猪在月亮石台的生成、攻击与石化。
aliases: [pigman, pigguard, moonpig, 猪人, 猪人守卫, 疯猪, 科学怪猪, 怎样喂食招募猪人]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/pigman.lua, prefabs/pighouse.lua, prefabs/pigtorch.lua, components/spawner.lua, components/homeseeker.lua, components/trader.lua, components/eater.lua, components/werebeast.lua, components/lootdropper.lua, standardcomponents.lua, entityreplica.lua, tuning.lua, languages/chinese_s.po, prefabs/moonbase.lua, prefabs/gargoyles.lua, components/moonbeastspawner.lua, components/inventory.lua, components/combat.lua, brains/moonbeastbrain.lua, stategraphs/SGmoonpig.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 猪人与猪人守卫

## 快速判断

- 职责与适用：猪人（`pigman`）是可喂食招募的聚落居民，猪人守卫（`pigguard`）按防守对象警戒和巡逻。两者都可在原实体上变为疯猪，也会恢复各自的普通配置。月猪（`moonpig`）是独立注册的月兽。[交易与招募](../../../raw/current/scripts/prefabs/pigman.lua#L62-L126)、[守卫索敌](../../../raw/current/scripts/prefabs/pigman.lua#L383-L450)、[两厂的还原回调](../../../raw/current/scripts/prefabs/pigman.lua#L922-L968)、[三项注册](../../../raw/current/scripts/prefabs/pigman.lua#L1047-L1049)
- 优先使用：查聚落居民从 [[reference/prefabs/pighouse|猪屋]] 或 [[reference/prefabs/pigtorch|猪火炬]] 开始，普通猪、守卫和疯猪的行为与动作见 [[reference/mechanisms/ai/pigbrain|猪人家族行为树]] 与 [[reference/stategraphs/SGpig|猪人家族状态图]]。查 `moonpig` 从[月猪的月台遭遇](#月猪的月台遭遇)开始。
- 重要副作用：交易先移交物品，接收回调才判断清除对赠送者的敌意或建立随从。实际进食是后续动作，会根据食物类型单独触发便便或变身计数。[组件交易顺序](../../../raw/current/scripts/components/trader.lua#L129-L157)、[接收与进食回调](../../../raw/current/scripts/prefabs/pigman.lua#L80-L146)、[实际进食调用](../../../raw/current/scripts/components/eater.lua#L270-L278)
- 修改边界：招募、索敌、形态切换及掉落由主模拟决定。公共构造在 pristine 前设置实体、网络、动画和共享外观，普通猪额外设置客户端复制回调以显示科学怪猪的名称覆盖。[公共构造](../../../raw/current/scripts/prefabs/pigman.lua#L748-L805)、[主模拟装配及复制回调](../../../raw/current/scripts/prefabs/pigman.lua#L816-L943)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pigman` | `normal()` → `common(false)` → 主模拟配置 `SetNormalPig` 和零延时初始化 | 普通 Brain 为 `pigbrain`，使用 `SGpig`，随机外观 build。只有普通工厂调度本文件的 `OnInit` 代币／万圣夜事件路径。[普通工厂](../../../raw/current/scripts/prefabs/pigman.lua#L922-L950)、[设置](../../../raw/current/scripts/prefabs/pigman.lua#L338-L371) |
| `pigguard` | `guard()` → `common(false)` → 主模拟配置 `SetGuardPig` | 挂 `pigguardbrain`，仍用 `SGpig`。增加 `guard`，专用外观 build、索敌与保留目标函数，重置随从首领。自然睡眠测试返回假，专用醒来测试返回真。[守卫工厂](../../../raw/current/scripts/prefabs/pigman.lua#L952-L968)、[设置](../../../raw/current/scripts/prefabs/pigman.lua#L452-L494) |
| 猪人与守卫的疯猪形态 | `werebeast` 回调 `SetWerePig` 切换原实体 | 改为 `werepigbrain`、`SGwerepig`，清目标与首领、停用交易、关闭原对话，替换血量与掉落配置。还原回各自工厂设置。[回调接线](../../../raw/current/scripts/prefabs/pigman.lua#L849-L856)、[变身配置](../../../raw/current/scripts/prefabs/pigman.lua#L554-L588) |
| 普通猪的科学怪猪形态 | `OnInit` 满足万圣夜、未被暗影寄生托管且没有装备，再按概率调用 `MakeFrankenPig` | 改用 `frankenpigbrain`，沿用 `SGpig` 的专用分支，移除 `werebeast`，禁用交易并解除跟随。房屋接线优先调用提供 `EnableFrankenPigHouse` 的父实体，其次尝试 `homeseeker.home` 的同名方法。缺住处或住处无此方法时跳过；以后 `SetHome` 会再次走该检查。[概率门禁](../../../raw/current/scripts/prefabs/pigman.lua#L304-L322)、[变形](../../../raw/current/scripts/prefabs/pigman.lua#L607-L623)、[父对象与设家接线](../../../raw/current/scripts/prefabs/pigman.lua#L677-L686)、[房屋方法门禁](../../../raw/current/scripts/prefabs/pigman.lua#L601-L605)、[设家调用](../../../raw/current/scripts/components/homeseeker.lua#L26-L37)、[猪屋实现](../../../raw/current/scripts/prefabs/pighouse.lua#L324-L350)、[猪屋方法安装](../../../raw/current/scripts/prefabs/pighouse.lua#L507) |
| `moonpig` | `moon()` → `common(true)` → 主模拟装 `entitytracker`、`moonbeastbrain`、`SGmoonpig` | pristine 前挂 `werepig`、`moonbeast`、`hostile` 和疯猪外观。主模拟装配跳过 `werebeast` 和 `trader`，接 `moontransformed` 与 `moonpetrify`。[共有构造分支](../../../raw/current/scripts/prefabs/pigman.lua#L779-L805)、[变身组件门禁](../../../raw/current/scripts/prefabs/pigman.lua#L849-L857)、[交易组件门禁](../../../raw/current/scripts/prefabs/pigman.lua#L876-L882)、[工厂与注册](../../../raw/current/scripts/prefabs/pigman.lua#L1007-L1049) |

简中 `NAMES.PIGMAN` 为「猪人」，`NAMES.PIGGUARD` 为「猪人守卫」。公共构造通过 `named` 选个体名字，科学怪猪另覆盖名称键 `FRANKEN_PIG`（「科学怪猪」）。「月猪」是本文对 `moonpig` 的简称。它设名称覆盖为 `pigman`，`displaynamefn` 优先取 `inst.name`，有个体名时显示个体名，回调无返回值时才取 `NAMES.PIGMAN`。[普通译名](../../../raw/current/scripts/languages/chinese_s.po#L349720-L349722)、[守卫译名](../../../raw/current/scripts/languages/chinese_s.po#L349695-L349697)、[科学怪猪译名](../../../raw/current/scripts/languages/chinese_s.po#L345740-L345742)、[选名](../../../raw/current/scripts/prefabs/pigman.lua#L844-L846)、[科学怪猪覆盖](../../../raw/current/scripts/prefabs/pigman.lua#L637-L641)、[月猪覆盖](../../../raw/current/scripts/prefabs/pigman.lua#L779-L789)、[月猪名称回调](../../../raw/current/scripts/prefabs/pigman.lua#L698-L700)、[实显优先级](../../../raw/current/scripts/entityscript.lua#L687-L692)

## 关联机制导航

| 类型／对象 | 用途、适用形态与证据 |
|---|---|
| 组件：`eater`、`trader`、`inventory`、`follower` | 主模拟用杂食组及 HORRIBLE、RAW，设置强壮胃和进食回调。交易接收后由库存承接；跟随和忠诚度由接收回调条件控制。疯猪与科学怪猪保留库存但停用交易、清首领。见 [[reference/components/eater]]、[[reference/components/trader]]、[[reference/components/inventory]]、[[reference/components/follower]]。[食谱与组件](../../../raw/current/scripts/prefabs/pigman.lua#L745-L746)、[接线](../../../raw/current/scripts/prefabs/pigman.lua#L832-L882)、[变身](../../../raw/current/scripts/prefabs/pigman.lua#L583-L588)、[科学怪猪](../../../raw/current/scripts/prefabs/pigman.lua#L675-L679) |
| 组件：`health`、`combat`、`sleeper`、`sanityaura` | 生命、攻击间隔、目标和睡眠按形态配置。猪人和守卫的基础生命分别 250、600，基础伤害都为 33，攻击周期分别 3、1.5 秒。普通配置的动态光环随观察者变化，变为疯猪时为负光环，普通跟随时仅向自身首领提供正值。科学怪猪直接改用固定负光环。见 [[reference/components/combat]]、[[reference/components/sleeper]]、[[reference/components/sanityaura]]。[数值](../../../raw/current/scripts/tuning.lua#L439-L472)、[普通配置](../../../raw/current/scripts/prefabs/pigman.lua#L338-L364)、[守卫配置](../../../raw/current/scripts/prefabs/pigman.lua#L462-L482)、[动态光环](../../../raw/current/scripts/prefabs/pigman.lua#L56-L60)、[固定负光环](../../../raw/current/scripts/prefabs/pigman.lua#L659-L660) |
| 组件：`werebeast`、`hauntable`、`lootdropper` | 猪人与守卫工厂安装变身与作祟回调。科学怪猪移除变身组件，组件移除会取消自身两个任务。死亡使用当时形态的掉落配置。见 [[reference/components/werebeast]]、[[reference/components/hauntable]]、[[reference/components/lootdropper]]。[安装](../../../raw/current/scripts/prefabs/pigman.lua#L849-L868)、[事件回调](../../../raw/current/scripts/prefabs/pigman.lua#L736-L743)、[移除](../../../raw/current/scripts/prefabs/pigman.lua#L607-L622)、[取消任务](../../../raw/current/scripts/components/werebeast.lua#L73-L85) |
| 组件／物理：`locomotor`、`bloomer`、`burnable`、`propagator`、`freezable`、`embarker`、`drownable` | 先装移动组件再切 SG。火与冰由角色 helper 装配，猪人与守卫工厂开启跳船并加入登船和落水组件。见 [[reference/components/locomotor]]、[[reference/components/embarker]]、[[reference/components/drownable]]。[公共装配](../../../raw/current/scripts/prefabs/pigman.lua#L825-L844)、[冰冻装配](../../../raw/current/scripts/prefabs/pigman.lua#L891-L895)、[火焰 helper](../../../raw/current/scripts/standardcomponents.lua#L264-L274)、[冰冻 helper](../../../raw/current/scripts/standardcomponents.lua#L352-L358)、[登船装配](../../../raw/current/scripts/prefabs/pigman.lua#L934-L966) |
| 组件／同步：`named`、`inspectable`、`talker` 及原版 Replica | 普通与守卫在 pristine 前装 talker 以接聊天；主模拟再配置发声、个体名与检查状态。Replica 白名单命中本家族的 `combat`、`follower`、`health`、`inventory`、`named`。交易、变身与 AI 走主模拟组件。见 [[reference/components/named]]、[[reference/components/talker]]。[聊天](../../../raw/current/scripts/prefabs/pigman.lua#L792-L805)、[个体名](../../../raw/current/scripts/prefabs/pigman.lua#L844-L846)、[inspectable](../../../raw/current/scripts/prefabs/pigman.lua#L899-L908)、[Replica 白名单及安装门禁](../../../raw/current/scripts/entityreplica.lua#L5-L41) |
| 组件／设施：`knownlocations`、`homeseeker`、`spawner` | 猪屋配置 `pigman`，猪火炬配置 `pigguard`。住处接管时将出生实体记入子体，登记 home 位置及实体，按需装 `homeseeker`。回到房屋的收纳分支可移除 `homeseeker`。见 [[reference/components/spawner]]、[[reference/prefabs/pighouse]]、[[reference/prefabs/pigtorch]]。[猪屋配置](../../../raw/current/scripts/prefabs/pighouse.lua#L470-L484)、[火炬配置](../../../raw/current/scripts/prefabs/pigtorch.lua#L148-L151)、[归属](../../../raw/current/scripts/components/spawner.lua#L186-L209)、[收纳](../../../raw/current/scripts/components/spawner.lua#L295-L322) |
| 关联 Prefab／资源 | 吃蔬菜生成 `poop`。普通猪的初始化与离家回调管理库存中的 `pig_token`，用途见 [[reference/prefabs/pig-currency]]。基础动画 bank 为 `pigman`，牛年事件可挂覆盖 build。见 [[reference/prefabs/pigskin]]、[[reference/prefabs/monstermeat]] 的掉落物定义。[便便](../../../raw/current/scripts/prefabs/pigman.lua#L136-L146)、[代币初始化与重掷](../../../raw/current/scripts/prefabs/pigman.lua#L304-L335)、[离家监听](../../../raw/current/scripts/prefabs/pigman.lua#L816-L823)、[bank 和覆盖](../../../raw/current/scripts/prefabs/pigman.lua#L762-L774) |

## 喂食、招募与警戒

1. 交易组件先过滤禁用、空物品、拟态、死亡、睡着或忙等条件，再交给猪人的接收测试。帽子按头部装备槽判断。可吃的肉或 HORRIBLE 食物在没有首领或忠诚比例不高于阈值时可接收，阈值为 0.9；VEGGIE／RAW 还需满足进食间隔和库存中无同注册物品。[交易两级门禁](../../../raw/current/scripts/components/trader.lua#L104-L126)、[猪人接收测试](../../../raw/current/scripts/prefabs/pigman.lua#L62-L78)、[忠诚阈值](../../../raw/current/scripts/tuning.lua#L444-L457)
2. 肉与 HORRIBLE 食物通过实际入库检查后，赠送者若正被猪人锁定，先清目标，当前这次接收停在解除敌意分支。否则要求赠送者有 `leader` 组件，排除守卫及拥有 `monster`／`merm` 标签的赠送者；小游戏参与者跳过添加随从，仍会走该分支的忠诚时间更新调用。[交接顺序](../../../raw/current/scripts/components/trader.lua#L134-L153)、[招募及合堆分支](../../../raw/current/scripts/prefabs/pigman.lua#L80-L112)
3. 自主索敌与受击反击分开。普通猪扫描有光的怪物、wonkey、海盗及符合标签条件的 [[reference/prefabs/merm|鱼人]]，比赛选手跳过自主锁敌，旁观者会排除玩家。守卫先找近处国王，再选近处认领的家，最后用自己作防守中心。防守对象的 `happy` 值屏蔽入侵者及夜间借光分支，末尾仍可找周边怪物或鱼人。受击处理在原 Prefab 上另行清缓冲动作并分形态共享目标。[普通索敌](../../../raw/current/scripts/prefabs/pigman.lua#L236-L272)、[守卫索敌和保留](../../../raw/current/scripts/prefabs/pigman.lua#L383-L450)、[受击](../../../raw/current/scripts/prefabs/pigman.lua#L194-L230)

## 变身、存档与死亡配置

- 变身计数来自实际吃下的 `FOODTYPE.MEAT`，且其 `GetHealth(inst)` 为负，实体有 `werebeast` 且尚未变身。累计 4 次触发变身。满月有世界状态监听及离开 limbo 补检，作祟还有独立概率入口。两厂在恢复时分别还原普通或守卫设置。[进食计数](../../../raw/current/scripts/prefabs/pigman.lua#L136-L146)、[阈值接线](../../../raw/current/scripts/prefabs/pigman.lua#L849-L856)、[满月及 limbo](../../../raw/current/scripts/components/werebeast.lua#L1-L70)、[计数与还原](../../../raw/current/scripts/components/werebeast.lua#L95-L145)、[作祟](../../../raw/current/scripts/prefabs/pigman.lua#L736-L743)
- 科学怪猪存档记形态（排除暗影寄生托管）及初始化标记。读档时当期仍为万圣夜才重装怪猪形态，否则记为 `wasfranken`，实际恢复怪猪形态后在加载收尾掉落已装备物品。疯猪的剩余变身时间另由 `werebeast` 存取。[宿主存读档](../../../raw/current/scripts/prefabs/pigman.lua#L702-L734)、[变身组件存读档](../../../raw/current/scripts/components/werebeast.lua#L151-L164)
- 基础形态掉落表配置从 `meat`、`pigskin` 权重 3:1 抽一件。疯猪固定两块肉与一张猪皮；科学怪猪固定两块怪物肉与一张猪皮，万圣夜路径另加糖果及南瓜炸弹等条目。实际释放还经过状态图的死亡、尸体或寄生复起分支。[普通配置](../../../raw/current/scripts/prefabs/pigman.lua#L357-L362)、[守卫配置](../../../raw/current/scripts/prefabs/pigman.lua#L484-L487)、[疯猪掉落](../../../raw/current/scripts/prefabs/pigman.lua#L554-L575)、[怪猪掉落](../../../raw/current/scripts/prefabs/pigman.lua#L607-L609)、[事件条目](../../../raw/current/scripts/prefabs/pigman.lua#L665-L673)、[抽取](../../../raw/current/scripts/components/lootdropper.lua#L87-L112)、[生成](../../../raw/current/scripts/components/lootdropper.lua#L186-L210)、[[reference/stategraphs/SGpig#死亡与尸体|死亡与尸体]]

### 月猪的月台遭遇

- [[reference/prefabs/moonbase#月兽干扰与中止|月亮石台]]进入正式充能时启动月兽生成器，可转换附近符合扫描条件的疯猪，也可直接补刷月猪。忙碌的旧疯猪监听 `newstate`，退出 `busy` 后排零延时转换。停充时，旧体上的监听和已排任务仍可执行。转换入口只有旧体死亡这一道门禁，详见 [[reference/prefabs/hound#月亮石的月兽猎犬|月兽替换时序]]。[启动](../../../raw/current/scripts/prefabs/moonbase.lua#L436-L445)、[扫描及排程](../../../raw/current/scripts/components/moonbeastspawner.lua#L61-L96)、[停充](../../../raw/current/scripts/components/moonbeastspawner.lua#L210-L221)、[替换入口](../../../raw/current/scripts/components/moonbeastspawner.lua#L25-L40)、[直接补刷](../../../raw/current/scripts/components/moonbeastspawner.lua#L139-L177)
- 替换时，旧实体的 `werepig` 标签让生成器选用 `moonpig`。新月猪收到 `moontransformed` 后继承个体名、通过 `TransferInventory` 接收可转移的持久化物品，并进入 `howl`。[注册名选择](../../../raw/current/scripts/components/moonbeastspawner.lua#L25-L40)、[事件接收](../../../raw/current/scripts/prefabs/pigman.lua#L1001-L1005)、[库存迁移规则](../../../raw/current/scripts/components/inventory.lua#L120-L154)
- 月猪自主索敌与保留目标时，距追踪石台的门限分别为 15 和 30 个世界单位。缺少被追踪的石台时这两项距离检查放行。进入近战 `attack` 后在第 16 帧以当时的战斗目标调用 `DoAttack()`，命中仍由 [[reference/components/combat|combat]] 检查目标有效性、距离和角度。[目标条件](../../../raw/current/scripts/prefabs/pigman.lua#L512-L544)、[距离配置](../../../raw/current/scripts/tuning.lua#L1543-L1545)、[攻击帧](../../../raw/current/scripts/stategraphs/SGmoonpig.lua#L135-L146)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1097)、[取目标与落空分支](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- `moonbeastbrain` 在石台仍充能、可工作且距上次受击超过 6 秒时可选择敲台。`SGmoonpig` 在活着且不忙碌时接 `workmoonbase`，第 16 帧复查石台仍可工作后扣 1 点工作量，并在石台位置生成 `mining_fx`。[时间配置](../../../raw/current/scripts/brains/moonbeastbrain.lua#L7-L15)、[决策门禁](../../../raw/current/scripts/brains/moonbeastbrain.lua#L57-L74)、[行为树分支](../../../raw/current/scripts/brains/moonbeastbrain.lua#L105-L110)、[接事件](../../../raw/current/scripts/stategraphs/SGmoonpig.lua#L29-L33)、[执行帧](../../../raw/current/scripts/stategraphs/SGmoonpig.lua#L250-L275)
- 失去石台足够久时，Brain 会调用 `health:Kill()`。月猪进入 `death` 时调用 `DropLoot`，固定掉落表为两块肉与一张猪皮。石台仍存在而充能结束时，Brain 可派发 `moonpetrify`，生成器强制石化时也会给休眠中的月兽直接发此事件。石化要求月猪活着，且满足不忙碌或处于休眠其中一项。月猪先掉库存，再以原名、位置和朝向生成三种疯猪月岩石像之一。石像的复苏门禁见 [[reference/prefabs/gargoyle-statues#石化采掘与月兽活动|可疑的月岩]]，造型决定新月猪如何进入 `reanimate`，死亡造型还会立即击杀新月猪。[Brain 的两种清理入口](../../../raw/current/scripts/brains/moonbeastbrain.lua#L31-L55)、[执行节点](../../../raw/current/scripts/brains/moonbeastbrain.lua#L91-L97)、[掉落配置](../../../raw/current/scripts/prefabs/pigman.lua#L1030-L1035)、[死亡结算](../../../raw/current/scripts/stategraphs/SGmoonpig.lua#L38-L52)、[强制石化](../../../raw/current/scripts/components/moonbeastspawner.lua#L179-L191)、[造型与石化](../../../raw/current/scripts/prefabs/pigman.lua#L970-L999)、[复苏结算与造型参数](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L119)、[疯猪造型表](../../../raw/current/scripts/prefabs/gargoyles.lua#L306-L340)

## 验证记录

- 源码审阅：2026-11-29，Steam build 26797476，核验月猪工厂、名称显示路径、月台替换与生成、攻击与敲台执行、石化与复苏。猪人和守卫部分沿用 26474873 的审阅，双版既有 Lua 来源一致，简中实引键及行号已复核。
- 未覆盖：物品皮肤、完整月台仪式和离屏刷点细节、行为树其余分支与引擎内网络时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
