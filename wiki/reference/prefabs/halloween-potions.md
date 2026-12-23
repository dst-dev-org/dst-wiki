---
title: "节庆药剂（万圣节药水）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "三文件（两工厂＋一单件 Prefab）注册 17 名（9 件药水物品＋8 个伴随 buff 实体）：疯狂科学家实验室的六项实验中有五项加权产出本族药剂；全族可作营火族燃料（embers／sparks 另给火堆 240 秒燃料减速 debuff），六种调饮可食用挂持续恢复或惊吓免疫 debuff，月之药水对 halloweenmoonmutable 目标尝试触发变异。"
aliases: ["halloweenpotion_embers", "halloweenpotion_embers_buff", "halloweenpotion_sparks", "halloweenpotion_sparks_buff", "halloweenpotion_health_small", "halloweenpotion_health_small_buff", "halloweenpotion_health_large", "halloweenpotion_health_large_buff", "halloweenpotion_sanity_small", "halloweenpotion_sanity_small_buff", "halloweenpotion_sanity_large", "halloweenpotion_sanity_large_buff", "halloweenpotion_bravery_small", "halloweenpotion_bravery_small_buff", "halloweenpotion_bravery_large", "halloweenpotion_bravery_large_buff", "halloweenpotion_moon", "石灰硫化晶体", "硝化硫酸晶体", "月亮精华液", "瓶装乐观混合剂", "壶装乐观混合剂", "少许刚毅勇气", "杯装刚毅勇气", "减轻恐惧的药液", "终止恐惧的药液", "万圣节药水", "万圣夜药水", "节庆药剂", "月之药水", "勇气药水"]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/halloweenpotion_common.lua", "prefabs/halloweenpotion_embers.lua", "prefabs/halloweenpotion_buffs.lua", "prefabs/halloweenpotion_moon.lua", "prefabs/madscience_lab.lua", "prefabs/campfire.lua", "prefabs/player_common.lua", "prefabs/ghostly_elixirs.lua", "prefabs/wormwood.lua", "components/fuel.lua", "components/fueled.lua", "components/debuffable.lua", "components/debuff.lua", "components/halloweenmoonmutable.lua", "components/halloweenpotionmoon.lua", "components/spooked.lua", "components/wisecracker.lua", "components/eater.lua", "components/inspectable.lua", "entityscript.lua", "entityreplica.lua", "stringutil.lua", "util/sourcemodifierlist.lua", "actions.lua", "componentactions.lua", "recipes.lua", "constants.lua", "simutil.lua", "tuning.lua", "mods.lua", "mainfunctions.lua", "debugcommands.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 节庆药剂（万圣节药水）

## 快速判断

- 职责与适用：Hallowed Nights（万圣夜活动）药剂族。`halloweenpotion_embers.lua`／`halloweenpotion_buffs.lua`／`halloweenpotion_moon.lua` 三个文件（两个循环工厂＋一个单件 Prefab）共注册 17 名：9 件药水物品＋8 个伴随 buff 实体（6 个调饮 buff 为隐藏非网络实体，2 个焰舞 buff 为可见网络实体，随宿主挂载）。三类用法：全族可被火取作燃料（[燃料入口](#燃料入口全族)）、六种调饮可食用（[食用调饮](#食用调饮drink-族)）、月之药水可对可变目标施放（[月之药水使用](#月之药水使用moon)）。[注册循环](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L189-L208)、[注册循环](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L214-L232)、[月注册](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L83)
- 优先使用：查注册名／效果／简中名 → [注册与构造](#注册与构造)；查获取与实验配方 → [获取途径](#获取途径)；复刻投火烟 → [[reference/prefabs/halloween_firepuff_1]] 的典型接入；改月之药水使用行为 → [[reference/components/halloweenpotionmoon]]。
- 重要副作用：embers／sparks 投火在火堆上挂 240 秒 debuff，燃料消耗乘 0.8；drink 六种吃下挂同键 debuff（同键不叠加、只续时）；月之药水 `Use` 无条件消耗自身，与变异成败无关。
- 修改边界：投火烟 FX、组件接口与变异本体分属 [[reference/prefabs/halloween_firepuff_1]]、[[reference/components/halloweenpotionmoon]]、[[reference/components/halloweenmoonmutable]]，本页只写物品与接线；宿主 madsciencelab 页待建（本页留源码锚点）。

## 注册与构造

三个文件共享 `halloweenpotion_common` 的 SpawnPuffFx／AttachToTarget（[共享模块](../../../raw/current/scripts/prefabs/halloweenpotion_common.lua#L3-L31)、[返回](../../../raw/current/scripts/prefabs/halloweenpotion_common.lua#L34-L39)）：embers／buffs 两文件各带自己的 `AddPotion` 工厂、deps 经 JoinArrays 合并 6 名火焰绒依赖，moon 为单件 `Prefab`（deps 仅 `halloween_moonpuff`，火焰绒经共享模块的 SpawnPuffFx 间接消费）：

| 族 | 文件／工厂 | 物品注册名 | 伴随 buff 注册名 |
|---|---|---|---|
| 焰舞 | `halloweenpotion_embers.lua` `AddPotion(name, art)`：`halloweenpotion_<name>`＋`_buff` 成对注册 | `halloweenpotion_embers`、`halloweenpotion_sparks` | `halloweenpotion_embers_buff`、`halloweenpotion_sparks_buff`（网络实体，父挂火焰） |
| 调饮 | `halloweenpotion_buffs.lua` `AddPotion(name, size, dodelta_fn, nameoverride_postfix)`：`halloweenpotion_<name>_<size>`＋`_buff` | `halloweenpotion_health_small`／`_large`、`halloweenpotion_sanity_small`／`_large`、`halloweenpotion_bravery_small`／`_large` | 对应 6 个 `<名>_buff`（非网络隐藏实体）；debuff 键按族共享 `halloweenpotion_<name>_buff`（[键名](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L215-L218)） |
| 月 | `halloweenpotion_moon.lua` 单一 `Prefab` | `halloweenpotion_moon` | 无 |

物品与效果总表（调参定义：[焰舞](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L4-L21)、[调饮](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L4-L56)、[常量](../../../raw/current/scripts/tuning.lua#L1684-L1685)、[回血理智](../../../raw/current/scripts/tuning.lua#L2033-L2045)；时长换算 `seg_time=30`、`TOTAL_DAY_TIME=480`）：

| 注册名 | 简中实显名（.po） | 即时结算（食用·基础值） | 持续效果 | 燃料值 |
|---|---|---|---|---|
| `halloweenpotion_embers` | 石灰硫化晶体[名](../../../raw/current/scripts/languages/chinese_s.po#L346334-L346337) | 不可食用 | 投营火族：起焰烟＋火堆 240 秒焰舞 debuff（燃料消耗 ×0.8） | 45 |
| `halloweenpotion_sparks` | 硝化硫酸晶体[名](../../../raw/current/scripts/languages/chinese_s.po#L346364-L346367) | 不可食用 | 同 embers（buff 键不同，可与 embers 叠加） | 45 |
| `halloweenpotion_health_small` | 瓶装乐观混合剂[名](../../../raw/current/scripts/languages/chinese_s.po#L346344-L346347) | +8 生命 | `halloweenpotion_health_buff`：60 秒每 2 秒 +1 生命 | 15 |
| `halloweenpotion_health_large` | 壶装乐观混合剂[名](../../../raw/current/scripts/languages/chinese_s.po#L346339-L346342) | +20 生命 | 同键续时（见[续时规则](#常见陷阱与限制)） | 45 |
| `halloweenpotion_sanity_small` | 少许刚毅勇气[名](../../../raw/current/scripts/languages/chinese_s.po#L346359-L346362) | +5 理智 | `halloweenpotion_sanity_buff`：60 秒每 2 秒 +1 理智 | 15 |
| `halloweenpotion_sanity_large` | 杯装刚毅勇气[名](../../../raw/current/scripts/languages/chinese_s.po#L346354-L346357) | +15 理智 | 同键续时 | 45 |
| `halloweenpotion_bravery_small` | 减轻恐惧的药液[名](../../../raw/current/scripts/languages/chinese_s.po#L346329-L346332) | 0 | `halloweenpotion_bravery_buff` 240 秒：免疫惊吓 | 15 |
| `halloweenpotion_bravery_large` | 终止恐惧的药液[名](../../../raw/current/scripts/languages/chinese_s.po#L346324-L346327) | 0 | 同键续时（基准 360 秒） | 45 |
| `halloweenpotion_moon` | 月亮精华液[名](../../../raw/current/scripts/languages/chinese_s.po#L346349-L346352) | 不可食用 | 对 `halloweenmoonmutable` 目标使用：尝试触发变异；投火只放烟 | 45 |

三族构造差异（公共端均为 Transform／AnimState／Network＋`MakeInventoryPhysics`＋`MakeInventoryFloatable`，master 分界 `SetPristine`）：

| 维度 | embers／sparks | 调饮六种 | moon |
|---|---|---|---|
| bank／build／动画 | `halloween_potions`，anim＝`embers`／`sparks` | `halloween_potions`，anim＝`<name>_<size>` | `halloween_potion_moon`，随机播 `idle_1..4`（`animqueueover` 重播） |
| 标签 | 无额外 | `potion`／`pre-preparedfood`／`fooddrink` | 无额外 |
| edible | 无 | `FOODTYPE.GOODIES`＋即时值＋OnEatenFn | 无 |
| 检视语 nameoverride | `HALLOWEENPOTION_FIRE_FX`（"烈火结晶。"） | small→`halloweenpotion_drinks_weak`（"原以为会更大呢。"）、large→`_potent`（"强力药水。"）、bravery→`halloweenpotion_bravery`（"满满的勇气。"） | 无，走 prefab 名（"注入了变异的力量。"） |
| fuel 组件 | `MED_FUEL`＋ontaken | `tunings.FUEL`＋ontaken | `MED_FUEL`＋ontaken |
| 其他 | `scrapbook_specialinfo="HALLOWEENPOTIONFIRE"` | 调饮 FLOATER 逐瓶不同；无 perishable（不腐坏） | `scrapbook_specialinfo="HALLOWEENPOTIONMOON"`；组件 `halloweenpotionmoon` |

构造锚点：[embers](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L33-L72)、[调饮](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L75-L129)（[标签](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L89-L91)、[edible](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L117-L122)）、[moon](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L39-L81)（[组件](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L63-L64)）。nameoverride 只改检视语键（`DESCRIBE.<大写键>`，[查找](../../../raw/current/scripts/stringutil.lua#L375-L377)；注释明示"不是显示名"，[inspectable](../../../raw/current/scripts/components/inspectable.lua#L6-L6)）；9 个物品注册名在简中 `chinese_s.po` 全部有 `NAMES` 键（上文逐行），8 个 buff 注册名不可检视、无名称键。检视语键原文见 [po](../../../raw/current/scripts/languages/chinese_s.po#L13649-L13672)。

## 获取途径

- 药剂的唯一常规来源是 [[reference/prefabs/madscience_lab#六项实验的用料和产出|疯狂科学家实验室]]。建造需切石 ×2、电子元件 ×2 及 `TECH.HALLOWED_NIGHTS`。万圣夜活动将该档的科学门槛从 10 置 0，见 [[reference/prefabs/candybag|糖果袋的活动档]]。[造站配方](../../../raw/current/scripts/recipes.lua#L1416)、[科技档](../../../raw/current/scripts/constants.lua#L1311)、[活动应用](../../../raw/current/scripts/simutil.lua#L624-L633)
- 实验室提供 `MADSCIENCE=1`。恐惧、乐观、精神病、硫化和月亮五项实验产出本族药剂，树木园实验产出完全正常的树根。六项的用料、理智和产出映射见实验室页。[科技树](../../../raw/current/scripts/tuning.lua#L1379-L1381)、[配方](../../../raw/current/scripts/recipes.lua#L1420-L1425)、[结果](../../../raw/current/scripts/prefabs/madscience_lab.lua#L23-L53)
- 制作后分三段各 2 秒，完成时先加权选择实物，再抽数量。硫化实验两种晶体等权。小档 3／4／5 个和大档 1／2／3 个的权重均为 0.2／0.6／0.2，月亮精华液 2／3／4 瓶为 0.5／0.3／0.2。有可见活玩家时朝完成时最近的一位抛出。[阶段与权重](../../../raw/current/scripts/prefabs/madscience_lab.lua#L16-L75)、[产出](../../../raw/current/scripts/prefabs/madscience_lab.lua#L186-L205)、[活玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L85)
- 配方 product（`halloween_experiment_*`）是防日志的 dummy prefab，从不落地（与冬宴烤炉同模式）：[假 prefab](../../../raw/current/scripts/prefabs/madscience_lab.lua#L443-L446)。
- 生成入口检索：全域 `halloweenpotion` 字面命中 14 文件——定义 4＋消费 10；常规生成点仅实验楼产出，其余为动作链、scrapbook／prefablist／skins 登记、spooked 消费与调试命令 `d_potions`（生成 8 名药水＋livingtree_root，不含月之药水，[调试](../../../raw/current/scripts/debugcommands.lua#L819-L833)）。掉落表无命中。

## 药剂本体机制

### 燃料入口（全族）

投放走通用加燃料链：ADDFUEL 动作 → `fueled:TakeFuelItem`（先 `DoDelta` 燃料值，再 `fuel:Taken(火)`，随后移除物品）（[TakeFuelItem](../../../raw/current/scripts/components/fueled.lua#L197-L232)）→ `fuel.ontaken(inst, 火)`（[Taken](../../../raw/current/scripts/components/fuel.lua#L31-L36)）。三族物品的 ontaken 都先做外层门禁 `target:HasTag("campfire")`（[embers](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L26-L31)、[调饮](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L69-L73)、[moon](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L28-L32)）：带该标签的火源（campfire／firepit／coldfire／coldfirepit／portablefirepit／cotl_tabernacle／yotr_decor 七处，[campfire 标签示例](../../../raw/current/scripts/prefabs/campfire.lua#L144-L144)）才放烟／挂 buff；不带标签的 fueled 火源只吞燃料、无任何表现。烟的冷热选组、父挂与四类燃料入口对照在 [[reference/prefabs/halloween_firepuff_1|火焰绒页]]，`embers` 药水 ontaken 的随机三选一只是表现层抽样，不改变燃料与 buff 结算。

### 食用调饮（drink 族）

`fooddrink` 标签让 EAT 动作显示为 DRINK（[标签消费](../../../raw/current/scripts/actions.lua#L790-L794)）；`edible` GOODIES 的三维是配置基础值（无饥饿值），实际收益由 eater 在基础值上再乘吸收系数与重复食物记忆、可过 `custom_stats_mod_fn` 后才结算（公共规则见 [[reference/components/eater]]，[结算](../../../raw/current/scripts/components/eater.lua#L203-L255)）；本族因 `potion` 标签不被 foodmemory 记录（[eater 检查](../../../raw/current/scripts/components/eater.lua#L280-L281)），即时收益只可能再被吸收系数修正——沃姆木生命吸收 0（[吸收](../../../raw/current/scripts/prefabs/wormwood.lua#L798-L800)），其喝生命药水的基础 +8／+20 不成为实际即时回血。即时结算与 buff 恢复分属两条链：buff 周期恢复直接对 health／sanity `DoDelta`、不经 eater（[dodelta](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L131-L139)）；OnEatenFn 只负责接续挂 buff，调 `eater:AddDebuff(buff_id, buff_prefab, nil, nil, pre_buff_fn)`（[调用](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L61-L67)），链路在 `EntityScript:AddDebuff`：宿主缺 debuffable 时自动补挂；未跳过检查时要求 `DebuffsEnabled()` 且非死亡／幽灵；先跑 `pre_buff_fn` 再注册 debuff（[实现](../../../raw/current/scripts/entityscript.lua#L2148-L2162)）。`debuffable:AddDebuff` 同名键存在则 Extend、不存在才生成 buff 实体（[分支](../../../raw/current/scripts/components/debuffable.lua#L95-L107)）。

### 月之药水使用（moon）

候选：`componentactions` 的 `halloweenpotionmoon` USEITEM 分支只要求目标无 `DECOR` 标签（[分支](../../../raw/current/scripts/componentactions.lua#L1349-L1353)；动作定义 priority=-1，[actions](../../../raw/current/scripts/actions.lua#L524-L524)）。执行：动作层再拒绝无目标／燃烧／阴燃／冻结目标（不通过则动作失败、不进 Use、不消耗药水），通过后 `Use(doer, target)`：目标有 `halloweenmoonmutable` 即调 `Mutate()` 且 success=true（success 只表示已调用，返回 nil 也算）；普通替换按旧目标坐标放置产物、交原容器 `GiveItem`，无容器且 `push_attacked_on_new_inst` 开启才给替换实体推零伤害 `attacked`，树苗覆写返回原实例（[Mutate](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L82)、[组件 Use](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L29)）；月绒烟 `halloween_moonpuff` 落点＝原容器宿主→转换返回实体→目标→使用者；仅 `not success and doer ~= nil` 时给使用者推 `on_halloweenmoonpotion_failed`（wisecracker 说 ANNOUNCE_MOONPOTION_FAILED"可能没泡够时间……"，[监听](../../../raw/current/scripts/components/wisecracker.lua#L303-L305)、[串](../../../raw/current/scripts/languages/chinese_s.po#L6949-L6952)）并给目标推零伤害 `attacked`；最后无条件消耗一件药水（[动作](../../../raw/current/scripts/actions.lua#L4609-L4622)、[onusefn](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L13-L26)）。`halloweenpotionmoon` 不在 `REPLICATABLE_COMPONENTS` 白名单（[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)）：客户端没有该组件副本，动作候选靠 actioncomponents 网络数组同步、`Use` 与变异全在服务端执行。可变目标宿主与变异细节见 [[reference/components/halloweenmoonmutable]]（原版宿主如 spider→spider_moon、蔬菜、花、鸟等）。

## buff 世界效果

### 火堆焰舞 buff（embers／sparks）

投火时 `target:AddDebuff(buff_prefab, buff_prefab)` 给火堆挂对应 buff（键＝注册名）。buff 是网络实体：bank/build 随火焰 `blueflame` 标签切 `halloween_embers` 或 `_cold`，父挂火焰并播循环音效（[attached](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L127-L149)、[实体](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L151-L187)）。结算两件事：

- 燃料减速：`fueled.rate_modifiers:SetModifier(buff 名, 0.8)`（[挂 modifier](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L135-L137)；`TUNING.HALLOWEENPOTION_FIREFX_FUEL_MOD=.8`，[调参](../../../raw/current/scripts/tuning.lua#L2907-L2908)）；fueled 消耗按 `-dt*rate*modifiers` 结算（[消耗](../../../raw/current/scripts/components/fueled.lua#L325-L328)），即燃料消耗 ×0.8、同量燃料多烧约 1/4 时长。SourceModifierList 默认乘法合并（[合并](../../../raw/current/scripts/util/sourcemodifierlist.lua#L11-L19)）：embers＋sparks 两键并存 → ×0.64；同种重复投火同键 → Extend。
- 动画分档：按火堆燃料段（如 campfire 共 4 段，[设置](../../../raw/current/scripts/prefabs/campfire.lua#L180-L180)）映射 3 档动画与音效 intensity，监听 `onfueldsectionchanged` 更新（[分档](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L74-L106)）。

结束条件（任一）：timer `buffover` 到点（240 秒＝`TUNING.HALLOWEENPOTION_FIREFX_DURATION`＝`seg_time*8`；重复投火 Extend 重置计时，[timer](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L182-L184)、[Extend](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L122-L125)）；火熄（`onextinguish` → Stop）；燃料耗尽（`buff_OnLevelChanged` 算出档位 0 → Stop）。detached 时删音效、`RemoveModifier`、`ErodeAway`（[detached](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L108-L114)）。buff `keepondespawn=true` 只在宿主 despawn 清理时跳过摘除（`debuffable:RemoveOnDespawn` 的过滤，[实现](../../../raw/current/scripts/components/debuffable.lua#L39-L49)；全域唯一调用点在玩家 despawn，[调用](../../../raw/current/scripts/prefabs/player_common.lua#L1434-L1434)），火堆宿主不走该路径：火堆实体被移除时父挂 buff 随引擎父子级联一并移除。

### 恢复／勇气 debuff（drink 族）

buff 实体非网络、隐藏、`persists=false`：非主模拟误创建时以零延迟任务自移除（`DoTaskInTime(0, inst.Remove)`，不是 FRAMES 显式延迟），主模拟才继续安装效果组件（[实体](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L182-L209)）。attached 时父挂宿主、仅生命／理智起 `DoPeriodicTask(TICK_RATE=2)`（bravery 两档无 TICK_RATE，不起周期任务）并监听宿主 death → Stop（[attached](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L151-L160)）；tick 要求宿主活着且非玩家幽灵，否则 Stop（[tick](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L141-L149)）；timer `regenover` 到 DURATION → Stop（[timer](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L207-L209)）。持续时间：生命／理智 60 秒（`SEG_TIME*2`），勇气 240／360 秒（`TOTAL_DAY_TIME×.5／.75`）。勇气 buff 的 `pre_buff_fn` 在注册前检查 `not HasDebuff` 后说 ANNOUNCE_BRAVERY_POTION"那些树看上去没那么可怕了。"（[调用](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L61-L67)、[串](../../../raw/current/scripts/languages/chinese_s.po#L6004-L6007)）——只在首次获得时说。

- 消费者：`halloweenpotion_bravery_buff` 是 `spooked:IsSpookImmune` 的判定之一（[消费](../../../raw/current/scripts/components/spooked.lua#L47-L50)；玩家构造挂 spooked，[player_common](../../../raw/current/scripts/prefabs/player_common.lua#L2748)），全域 `HasDebuff("halloweenpotion_bravery_buff")` 仅此一处；生命／理智 buff 无额外消费者，数值即全部效果。

## 典型接入

### 复刻"即时＋持续＋同键续时"调饮

- 前提与边界：想要"吃下即时回一次、随后持续恢复、重复吃只续时"的物品，走 edible→`EntityScript:AddDebuff`→debuff 实体协议；键名（第一参）决定同键续时还是并存。buff 是独立 Prefab，必须走 mod 注册链：modmain 用 `PrefabFiles` 登记文件，文件末尾 `return Prefab(...)`——`mods.lua` 只收集 PrefabFiles 各文件 chunk 的返回值（[收集](../../../raw/current/scripts/mods.lua#L654-L671)），`mainfunctions.lua` 只对返回的 Prefab 对象调 `RegisterSinglePrefab`（[注册](../../../raw/current/scripts/mainfunctions.lua#L188-L203)）；裸构造不返回即不注册，物品运行时 `SpawnPrefab` 找不到该名。
- 生效与撤销：buff 实体由 `debuffable:AddDebuff` 在服务端结算——无同键才 `SpawnPrefab` 新实体，有同键走 `debuff:Extend`（[分支](../../../raw/current/scripts/components/debuffable.lua#L95-L108)）；`Extend` 在未安装 `onextendedfn` 时不做任何事（[Extend](../../../raw/current/scripts/components/debuff.lua#L53-L57)），同键续时必须自装 `SetExtendedFn`（原版饮品用它补足时长并重开周期任务，[原版 ExtendedFn](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L168-L177)、[安装点](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L204-L204)）。到期或宿主死亡时 `debuff:Stop()` → `debuffable:RemoveDebuff` → `OnDetach` → `SetDetachedFn(inst.Remove)` 摘除实体。

modmain.lua 登记（`PrefabFiles` 是 modmain 顶层全局赋值，写回 mod 记录供 `RegisterPrefabs` 读取；条目即 mod 的 `scripts/prefabs/` 下文件名，不带扩展名）：

```lua
PrefabFiles = { "my_regen_buff" }
```

`scripts/prefabs/my_regen_buff.lua` 完整文件（可直接接入；PrefabFiles 文件在全局环境执行，游戏全局直接可用，末行返回 Prefab 对象）：

```lua
-- 仿 halloweenpotion_buffs.lua 的 buff_fn 协议（L179-L212）
local DURATION = 60 -- 总时长（秒）
local TICK_RATE = 2 -- 周期（秒）

local function OnTick(inst, target)
    if target.components.health ~= nil and not target.components.health:IsDead()
        and not target:HasTag("playerghost") then
        target.components.health:DoDelta(1, nil, inst.prefab)
    else
        inst.components.debuff:Stop()
    end
end

local function OnAttached(inst, target)
    inst.entity:SetParent(target.entity)
    inst.Transform:SetPosition(0, 0, 0) -- 读档兜底
    inst.task = inst:DoPeriodicTask(TICK_RATE, OnTick, nil, target)
    inst:ListenForEvent("death", function() inst.components.debuff:Stop() end, target)
end

local function OnExtended(inst, target)
    -- 同键续期语义＝剩余不足则补足到满时长（不累计叠加），与原版一致
    if (inst.components.timer:GetTimeLeft("regenover") or 0) < DURATION then
        inst.components.timer:StopTimer("regenover")
        inst.components.timer:StartTimer("regenover", DURATION)
    end
    if inst.task ~= nil then -- 重复周期任务：先取消旧任务再重开
        inst.task:Cancel()
        inst.task = inst:DoPeriodicTask(TICK_RATE, OnTick, nil, target)
    end
end

return Prefab("my_regen_buff", function()
    local inst = CreateEntity()
    if not TheWorld.ismastersim then
        inst:DoTaskInTime(0, inst.Remove) -- 非主模拟误创建：零延迟任务自移除
        return inst
    end

    inst.entity:AddTransform()
    inst.entity:Hide() -- 非网络隐藏实体，不复制到客户端
    inst.persists = false
    inst:AddTag("CLASSIFIED")

    inst:AddComponent("debuff")
    inst.components.debuff:SetAttachedFn(OnAttached)
    inst.components.debuff:SetExtendedFn(OnExtended)
    inst.components.debuff:SetDetachedFn(inst.Remove)
    inst.components.debuff.keepondespawn = true

    inst:AddComponent("timer")
    inst.components.timer:StartTimer("regenover", DURATION)
    inst:ListenForEvent("timerdone", function(inst, data)
        if data.name == "regenover" then inst.components.debuff:Stop() end
    end)

    return inst
end)
```

物品文件同样要进 `PrefabFiles` 并 `return Prefab(...)`；其 master 分支只放对应组件接线（buff 实体名加进物品 deps 的原版先例见 [ghostly_elixirs](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L620-L627)）：

```lua
inst:AddComponent("edible")
inst.components.edible.foodtype = FOODTYPE.GOODIES
inst.components.edible.healthvalue = 8
inst.components.edible.hungervalue = 0 -- edible 缺省 10，须显式清零
inst.components.edible.sanityvalue = 0
inst.components.edible:SetOnEatenFn(function(inst, eater)
    eater:AddDebuff("my_regen_buff", "my_regen_buff", nil, nil, function()
        if eater.components.talker ~= nil and not eater:HasDebuff("my_regen_buff") then
            eater.components.talker:Say("首次喝下！") -- pre_buff_fn 在注册前执行，HasDebuff 即注册前状态
        end
    end)
end)
```

- 三路核对（对照上面代码逐条走通）：①首次食用：EAT → eater:Eat 结算基础三维 8／0／0 → OnEatenFn → `eater:AddDebuff` 无同键 → `SpawnPrefab("my_regen_buff")`（注册链已完成）→ `RegisterDebuff` → `AttachTo` → OnAttached 挂父并起周期任务，构造时已 `StartTimer("regenover", DURATION)` → 每 2 秒 +1 生命。②到期前重吃：同键走 `Extend` → OnExtended 补足时长、旧周期任务 Cancel 后重开（不装 `SetExtendedFn` 则此路无效，见上文 Extend 空过）。③到期移除：timerdone("regenover") → `debuff:Stop()` → `debuffable:RemoveDebuff` → `OnDetach` → `SetDetachedFn(inst.Remove)` 移除实体（宿主死亡同走 death 监听 → Stop）。
- 调整：改数值改 DURATION／TICK_RATE／DoDelta；要"累计延长"就把 OnExtended 改成在剩余时长上加值再重开计时。

## 常见陷阱与限制

- **误区：药水 buff 可叠加**：同族（生命／理智／勇气）小大瓶共享 debuff 键（[键名](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L215-L218)），`debuffable` 同名走 Extend 不生成第二个实例（[分支](../../../raw/current/scripts/components/debuffable.lua#L95-L107)）。续时/续 tick 都用**已在身的 buff 实体**的 tunings：小瓶在身时喝大瓶只得即时值，持续部分仍按小瓶实体延到 60 秒；勇气小瓶在身时喝大瓶，重置时长按小瓶的 240 秒而非 360 秒（[Extend](../../../raw/current/scripts/prefabs/halloweenpotion_buffs.lua#L168-L177)）。embers 与 sparks 键不同，才会两 debuff 并存、减速乘成 0.64。
- **误区：投火 buff／烟对任何火源生效**：ontaken 外层门禁 `HasTag("campfire")`，夜灯等无该标签的 fueled 火源只吞燃料（[门禁](../../../raw/current/scripts/prefabs/halloweenpotion_embers.lua#L26-L31)）；门禁内还有动作层／链路外层（月之药水燃烧／冻结目标拒绝，见 firepuff 页已核验反例）。
- **边界：月之药水的动作与组件是服务端事实**：`halloweenpotionmoon` 无客户端组件副本（不在 REPLICATABLE_COMPONENTS），不要在客户端读它；`Use` 无条件消耗，失败只多两次事件与失败台词。
- **边界：检视语与显示名是两条链**：`inspectable.nameoverride` 只换检视语键；显示名永远来自 `NAMES.<大写注册名>`。9 个物品名官方简中齐全；调饮检视语 weak＝小瓶、potent＝大瓶，生命／理智四瓶共享 weak／potent 两键（看不出是生命还是理智），勇气两瓶共享 `halloweenpotion_bravery` 一键（看不出小大瓶）。
- **边界：数量与变异都是抽样／可达性问题**：实验产出 1–5（small 系 3–5、large 系 1–3、月 2–4）是加权抽样；月之药水对无 `halloweenmoonmutable` 的目标使用会照常消耗（组件页已核验）。

## 验证记录

- 源码审阅：2026-11-11，Steam buildid 26474873。三族 17 个注册名逐个核对（注册循环、键名拼接、size 档）；三族物品构造全读并对照；获取链全读（配方、假 prefab、加权产出、活动门禁关键锚点）；fuel→ontaken→campfire 门禁→SpawnPuffFx／AddDebuff 链路逐层核对；drink 的 EntityScript:AddDebuff／debuffable:AddDebuff／Extend 语义与 pre_buff_fn 时序核对；月之药水动作候选／动作层拒绝／Use／Mutate 分工核对（组件细节复用组件页同版结论）；spooked／wisecracker／eater 消费者定点核对；简中 .po NAMES／DESCRIBE／ANNOUNCE 键逐项核对。未覆盖：火焰绒动画资源内容、各火源 fueled rate 的具体数值（减速比按 modifier 推导，未实机计时）、读档后 buff 恢复细节（keepondespawn 的完整 OnSave 路径）。
- 修订复核：2026-11-14 处理首轮 R01/R02/R10，2026-11-15 处理二轮 R13/R15（报告 prefab-inventory-review-b16-20261114）。R01：示例改为可直接接入的 mod 文件边界——`PrefabFiles` 登记＋`return Prefab(...)`，实际安装 `SetExtendedFn`（剩余不足补足到满、不累计叠加；周期任务 Cancel 后重开），三路走通加载与 Extend 链。R02：端归属更正为非主模拟误创建零延迟任务自移除、主模拟安装效果。R10：表头与进食节改"基础值"口径、一次链接 [[reference/components/eater]]，沃姆木生命吸收 0 与 buff tick 直连 `DoDelta` 两层入文。R13：示例显式 `hungervalue=0`／`sanityvalue=0`（edible 缺省 10／10／0，原版工厂同显式写 0），三路确认基础 8／0／0。R15：月药 success 只表示已调用 `Mutate`（返回 nil 也算），月绒烟落点与 `not success and doer ~= nil` 失败块入文，"原地变异"改"尝试触发变异"。同事实回扫各节无未决命中。示例 Lua 语法探针通过（二轮重跑）。
- 游戏运行：未运行。
- 结构检查：validate_page.py（见交付报告）；27519578 引用迁移沿用（ALL）。

## 相关链接

- [[reference/prefabs/halloween_firepuff_1]]：投火起焰烟（火焰绒／月绒）与四类燃料入口对照；本页 `SpawnPuffFx` 只接线、FX 细节在该页。
- [[reference/components/halloweenpotionmoon]]、[[reference/components/halloweenmoonmutable]]：月之药水组件接口与变异本体。
- [[reference/prefabs/candybag]]：HALLOWED_NIGHTS 活动档配方门禁的完整机制（同段配方）。
- [[reference/prefabs/madscience_lab#六项实验的用料和产出|疯狂科学家实验室]]收录六项实验的配方、产出和占位注册。
- 同批 B16 兄弟页：[[reference/prefabs/halloweencandy]]（万圣节糖果）、[[reference/prefabs/spices]]（调味料）。

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品]]、[[index/reference/prefabs/index|Prefab 索引]]。
