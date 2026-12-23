---
title: "迷你游乐设施六件（carnivaldecor_eggride1–6）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华六台可部署迷你游乐设施（摩天轮、旋转秋千、摆锤、跳楼机、旋转蛋杯、过山车），同一工厂出 6 结构＋6 套装＋6 放置预览共 18 个注册：右键免费运转 30 秒、投 1 枚代币运转 5 天（2400 秒），运转中投币与右键都被拒（「覆盖式重排」分支因此不可达，不存在续时）；开关态只有主机端定时器、不存档，读档回关机态；锤掉返还本型号套装，拆解魔杖全额返还；套装堆叠 10（本批部署包共同口径）。"
aliases: ["carnivaldecor_eggride1", "carnivaldecor_eggride2", "carnivaldecor_eggride3", "carnivaldecor_eggride4", "carnivaldecor_eggride5", "carnivaldecor_eggride6", "carnivaldecor_eggride1_kit", "carnivaldecor_eggride2_kit", "carnivaldecor_eggride3_kit", "carnivaldecor_eggride4_kit", "carnivaldecor_eggride5_kit", "carnivaldecor_eggride6_kit", "carnivaldecor_eggride1_kit_placer", "carnivaldecor_eggride2_kit_placer", "carnivaldecor_eggride3_kit_placer", "carnivaldecor_eggride4_kit_placer", "carnivaldecor_eggride5_kit_placer", "carnivaldecor_eggride6_kit_placer", "carnivaldecor_eggride", "迷你摩天轮", "迷你旋转秋千", "迷你摆锤", "迷你跳楼机", "迷你旋转蛋杯", "迷你过山车", "嘉年华蛋骑", "蛋骑设施"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivaldecor_eggride.lua", "components/activatable.lua", "components/trader.lua", "components/inspectable.lua", "components/lootdropper.lua", "prefabutil.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "constants.lua", "brains/catcoonbrain.lua", "actions.lua", "languages/chinese_s.po", "components/deployable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 迷你游乐设施六件（carnivaldecor_eggride1–6）

## 快速判断

- 职责与适用：`defs` 表驱动的一族游乐设施，表内 6 条各出 3 个注册（结构／套装／放置预览）＝**18 个注册**。结构是可开关的纯装饰机械：右键（activatable，快动作）运转一段短时间，或投 1 枚 `carnival_gametoken` 运转一长段时间；无容器，但挂 `lootdropper`，销毁／取回只有**两条**返还路径：锤击返还本型号套装（0.5 档向上取整后 1 个）、拆解魔杖按配料全额返还 1 个；**烧毁不返还**——`MakeMediumBurnable(inst)` 未传第 4 参 `structure=true`，烧尽走 `DefaultBurntFn`：**地面**才掉 1 个 `ash`（海面判定为真则不生成），随后实体直接消失，不留烧焦壳（共同口径见 [[reference/prefabs/carnival-decor#部署包共同口径]]）；装饰值 36 进广场计分。适用需求：查"限时点亮的装饰机械怎么接定时器""代币投币门禁与时长""多造型变体是否各自独立"。[定义表](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L2-L41)、[循环注册](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L236-L241)、[lootdropper](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L181)
- 优先使用：查套装侧的统一行为（工厂参数位、部署、锤击返还、堆叠）看 [[reference/prefabs/carnival-decor#部署包共同口径]]；查代币作为活动货币的获得与其它两个收币设施看 [[reference/prefabs/carnival-tokens#关联机制导航]]；查开关时长看[开启方式与时长](#开启方式与时长)。
- 重要副作用：开启会在 `turn_on` 播完后循环 `loop` 动画、主循环音走 `"loop"` 通道；关机先 `turn_off` 再 `off`；**开关态不落存档**（本文件没有 `OnSave`／`OnLoad`），读档后一律回到关机态；`cattoyairborne` 标签让浣猫／猫能把它当空中玩具，进而有概率免费开启（主章节见 [[reference/prefabs/carnivaldecor-lamp#猫的免费开启]]，本页时长为 30 秒）。[开关链](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L53-L110)、[标签](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L162-L164)
- 修改边界：奖品摊位售价（36 张奖票）与活动期门禁在上游（[[reference/prefabs/carnival-tokens#货币流向]]）；本页只核设施本体与套装，不展开代币获取与小游戏侧。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivaldecor_eggride1`（迷你摩天轮，结构） | `make_cannon(prefabname, data)` → `Prefab(prefabname, fn, assets, prefabs)` → `common_fn(data)`：Transform／AnimState／SoundEmitter／Network → `SetDeploySmartRadius(DEPLOYSPACING_RADIUS.DEFAULT/2)` → `MakeObstaclePhysics(physics_radius)` → bank/build 同名播 `off` → 打 `carnivaldecor`／`structure`／`cattoyairborne` → SetPristine → 主模拟：`inst.def = data` → inspectable（`nameoverride = "carnivaldecor_eggride"`）／lootdropper／carnivaldecor(36)／trader／workable(HAMMER 1 下)／activatable(quickaction)／监听 `onbuilt` → `MakeMediumBurnable`＋`MakeMediumPropagator` | `physics_radius = 0.25`；源码注释把 1–3 标为 2021、4 为 2022、5–6 为 2026。[定义](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L5-L9)、[工厂](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L145-L210)、[Prefab 注册](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L212-L226) |
| `carnivaldecor_eggride2`（迷你旋转秋千）／`_3`（迷你摆锤） | 同工厂，只换 bank/build 与音效路径 | 三台参数完全同构（都 0.25 半径、无 `loop_oneoff`）。[定义](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L11-L21) |
| `carnivaldecor_eggride4`（迷你跳楼机） | 同工厂；音效改 `summerevent2022/eggride_eggdrop/*`，多一个 `loop_oneoff` 字段：每次进入 `loop` 时额外播一次 `sfx_lp` | 唯一带"每圈一次性音效"的早期变体。[定义](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L24-L28)、[播放点](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L53-L58) |
| `carnivaldecor_eggride5`（迷你旋转蛋杯） | 同工厂 | 与 1–3 同构，只是音效目录走 `/5/`。[定义](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L31-L35) |
| `carnivaldecor_eggride6`（迷你过山车） | 同工厂；`physics_radius = 0.5`（其余 5 台 0.25）；音效多 `loop_oneoff`＋`delay_turnoff_until_anim = true` | 唯一把"关机音＋恢复可激活"推迟到 `turn_off` 动画播完的变体。[定义](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L37-L41)、[延迟分支](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L60-L92) |
| `carnivaldecor_eggride1_kit`、`carnivaldecor_eggride2_kit`、`carnivaldecor_eggride3_kit`、`carnivaldecor_eggride4_kit`、`carnivaldecor_eggride5_kit`、`carnivaldecor_eggride6_kit`（套装，物品） | 循环里 `MakeDeployableKitItem(prefabname.."_kit", prefabname, data.bank, data.build, "kit_item", nil, {size="small", scale=1.1}, nil, {fuelvalue=TUNING.SMALL_FUEL}, {master_postinit = kit_master_postinit}, TUNING.STACK_SIZE_LARGEITEM)`；`kit_master_postinit` 只设 `inspectable.nameoverride = "carnivaldecor_eggride_kit"` | 六个套装名＝`defs` 的六个结构名各加 `_kit` 后缀（不是共用 `carnivaldecor_eggride_kit` 这一个名）；类别 `item`；**堆叠 10**（`TUNING.STACK_SIZE_LARGEITEM`）；`deployable_data` 只带 `master_postinit`，未设 deployspacing／包侧存读档。[拼名与注册](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L236-L241)、[套装侧 nameoverride](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L228-L230) |
| `carnivaldecor_eggride1_kit_placer` … `_6_kit_placer` | `MakePlacer(name.."_kit_placer", bank, build, "off", …, placer_postinit_fn)`（预览播 `off`，结构与预览同 bank/build） | 仅预览；`deployhelper_key = "carnival_plaza_decor"` 交给广场的装饰辅助环放行。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L232-L240) |

六种套装均由奖品摊位以 36 张奖票出售。部署模式由玩家端按套装名生成对应编号的本地预览，见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物]]。六种套装均走默认 `CanDeployAtPoint` 分支。主模拟部署通过后由通用回调生成同编号的结构。[配方](../../../raw/current/scripts/recipes.lua#L1211-L1216) [六个编号](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L2-L41) [套装与预览](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L228-L243) [默认部署模式](../../../raw/current/scripts/components/deployable.lua#L31-L45) [默认检查](../../../raw/current/scripts/components/deployable.lua#L104-L118) [生成设施](../../../raw/current/scripts/prefabutil.lua#L67-L74)

名称经简中 `.po` 精确键逐条核验（键按变体编号，不是共用 `CARNIVALDECOR_EGGRIDE`）：`CARNIVALDECOR_EGGRIDE1`＝迷你摩天轮、`2`＝迷你旋转秋千、`3`＝迷你摆锤、`4`＝迷你跳楼机、`5`＝迷你旋转蛋杯、`6`＝迷你过山车；六个套装键各自独立，`CARNIVALDECOR_EGGRIDE1_KIT`＝迷你摩天轮套装、`2_KIT`＝迷你旋转秋千套装、`3_KIT`＝迷你摆锤套装、`4_KIT`＝迷你跳楼机套装、`5_KIT`＝迷你旋转蛋杯套装、`6_KIT`＝迷你过山车套装。结构端没有 `displaynamefn`／`SetPrefabNameOverride`，显示名即 `STRINGS.NAMES[<prefab 大写>]`。[名称键 1–3](../../../raw/current/scripts/languages/chinese_s.po#L342889-L342917)、[名称键 4–6](../../../raw/current/scripts/languages/chinese_s.po#L342919-L342947)、[套装名](../../../raw/current/scripts/languages/chinese_s.po#L342894-L342907)

两处 `nameoverride` 都只影响**检视台词键**（`inspectable.lua` 注释明确它不是显示名）：结构统一用 `carnivaldecor_eggride`、套装统一用 `carnivaldecor_eggride_kit`，因此六台共用一套检视台词。[组件语义](../../../raw/current/scripts/components/inspectable.lua#L7)、[结构侧](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L178-L179)、[套装侧](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L228-L230)

## 开启方式与时长

| 入口 | 门禁 | 时长常量与实际值 | 证据 |
|---|---|---|---|
| 右键激活（`activatable`＋`quickaction`） | **组件门禁**：`activatable.CanActivate` 只在 `inactive` 为真（即实体带 `inactive` 标签）时通过 | `CARNIVALDECOR_EGGRIDE_ACTIVATE_TIME = seg_time` ＝ **30 秒** | [OnActivate](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L113-L116)、[常量](../../../raw/current/scripts/tuning.lua#L6013) |
| 投币（`trader`） | **组件门禁**：`AbleToAcceptTest`：**没有 `inactive` 标签就直接拒绝**；有标签时才比较 `item.prefab == "carnival_gametoken"`，否则回 `CARNIVALGAME_INVALID_ITEM` | `CARNIVALDECOR_EGGRIDE_TOKEN_TIME = total_day_time * 5` ＝ **2400 秒＝5 个标准日**（`total_day_time`＝`seg_time*16`＝480 秒） | [收币](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L118-L133)、[常量](../../../raw/current/scripts/tuning.lua#L6014)、[日基准](../../../raw/current/scripts/tuning.lua#L19-L20) |
| 玩家动作守卫（右键那一路） | `ACTIONS.ACTIVATE.fn` 在调 `CanActivate` **之前**先排除 `burnable:IsBurning()`／`IsSmoldering()` 的目标——烧着或冒烟的设施右键无效；猫的 `CATPLAYAIR` 与投币的 `GIVE` 都不经过这一层 | 与时长无关 | [动作 fn](../../../raw/current/scripts/actions.lua#L3096-L3108) |

- 门禁读的是**实体标签 `inactive`**，它是 `activatable.inactive` 属性的影子标签（属性赋值时 `AddOrRemoveTag`）；因此"运转中"＝标签被摘掉＝**投币与右键同时被拒**，与夜灯"点亮期间仍可投币续时"正好相反（见 [[reference/prefabs/carnivaldecor-lamp#开启方式与时长]]）。[影子标签](../../../raw/current/scripts/components/activatable.lua#L1-L3)、[构造即置 inactive](../../../raw/current/scripts/components/activatable.lua#L18-L33)
- **三路入口不在同一层，火状态检查发生的位置不同**：①玩家右键＝`ACTIONS.ACTIVATE.fn` 先排除 `burnable:IsBurning()`／`IsSmoldering()`，再到组件 `CanActivate`，烧着或冒烟的设施在这一层就被挡下；②猫＝两种 Brain 挑目标时都排除 `fire`，不会挑中已经燃烧的设施。若已派出的 `CATPLAYAIR` 仍能执行并进入可激活分支，要先通过 `CanActivate` 再通过 **25%** 概率判定，才会调用 `DoActivate`。动作层不复查 `fire`，所以目标在派出后才着火，并不自动让这个分支失败；外部直接调 `DoActivate` 不属于猫的选目标和概率判定链；③投币＝`trader.AbleToAcceptTest` 既不查火也不查冒烟，只看 `inactive` 与物品名，烧着时仍可能收币。[动作层](../../../raw/current/scripts/actions.lua#L3096-L3108)、[猫分支](../../../raw/current/scripts/actions.lua#L3924-L3926)、[概率](../../../raw/current/scripts/tuning.lua#L2997)、[brain 排除 fire 标签](../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L24)、[小猫同一张表](../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L197)、[燃烧加 fire 标签](../../../raw/current/scripts/components/burnable.lua#L12-L15)
- 计时**在代码上是覆盖式重排**：`TurnOnRide` 发现已有 `turnofftask` 时只 `Cancel()` 并重排、不重播 `turn_on`；只有在无任务（即关机态）时才播 `turn_on`、起主循环音、挂 `animover → OnLoop`。但**该分支在当前门禁下不可达**：运转中 `activatable.DoActivate` 已把 `inactive` 置 false（影子标签同步摘掉），右键被 `CanActivate` 挡、投币被 `AbleToAcceptTest` 的 `HasTag("inactive")` 挡，而 `turnofftask` 只在 `TurnOffRide` 末尾清空。所以正常玩法里无法在运转中再次触发，**不存在续时**。[TurnOnRide](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L95-L110)、[DoActivate 置 false](../../../raw/current/scripts/components/activatable.lua#L58-L66)、[投币门禁](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L125-L128)、[任务清空](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L92)
- 关机序列：`turn_off` → `off` 两个动画顺序播放；`turn_off` 时摘掉 `animover → OnLoop`，`sound_fx.turnon` 六台全为 `nil`（开启无独立音效，turn-on 音已烘进循环音）；恢复可激活的时机分两种——普通变体立即 `activatable.inactive = true`，`delay_turnoff_until_anim` 的变体 6 **按代码意图**是在 `turn_off` 播完的 `animover` 上才恢复（该窗口内既不能投币也不能右键）。变体 6 这条路径未实测：`OnStopLoop` 先判 `IsCurrentAnimation("turn_off")`，而 `off` 已排队，`animover` 触发时当前动画是否仍是 `turn_off` 取决于引擎的换帧时机；若为假则不恢复 `inactive`（见[常见陷阱与限制](#常见陷阱与限制)）。[TurnOffRide](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L71-L93)、[OnStopLoop](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L60-L69)
- 部署与关机态：结构 `onbuilt` 播 `place` 再压 `off`，因此**部署完成即关机态**（不是自动开启）。[OnBuilt](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L136-L142)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`activatable` | `OnActivate = OnActivate`、`quickaction = true`；开关时同步 `inactive` 属性（影子标签） | 仅主模拟安装；`inactive` 标签是 trader 门禁的依据 | [[reference/components/activatable]]；[挂载](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L196-L198)、[开关实现](../../../raw/current/scripts/components/activatable.lua#L44-L64) |
| 组件：`trader` | `SetAbleToAcceptTest(AbleToAcceptTest)`＋`onaccept = OnAcceptItem`；只收 `carnival_gametoken` | 主模拟；运转中拒绝 | [[reference/components/trader]]；[挂载](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L187-L189) |
| 组件：`carnivaldecor` | `value = 36`，进广场计分器 | 主模拟 | [[reference/components/carnivaldecor]]；[赋值](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L183-L184) |
| 组件：`workable`／`lootdropper` | 锤 1 下：`collapse_small`(wood) → `DropLoot()` → `Remove()`；返还物来自 6 条 `DeconstructRecipe("<结构>", {<同款套装>×1})` | 主模拟；每台对应自己的套装 | [[reference/prefabs/carnival-decor#部署包共同口径]]；[锤击](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L44-L51)、[返还配方](../../../raw/current/scripts/recipes.lua#L1588-L1593) |
| 组件：`burnable`／`propagator` | `MakeMediumBurnable`＋`MakeMediumPropagator`（不传时长） | 主模拟 | [可燃](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L202-L203) |
| API：`inst.def`／`sound_fx` | 构造时 `inst.def = data`（模块内表），运行期按 `def.sound_fx` 取音效键；`loop_oneoff` 只有 4／6 有 | 运行期引用，不入存档 | [赋值](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L176)、[播放](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L53-L58) |
| API：`cattoyairborne` 标签 | 被浣猫／猫的玩具搜索命中后走 `CATPLAYAIR`；该动作有分支可对 `activatable` 目标 `DoActivate`（概率 `CATCOON_ACTIVATE_CONNECT_CHANCE`＝0.25）→ 免费运转 30 秒 | 主模拟动作；主章节见 [[reference/prefabs/carnivaldecor-lamp#猫的免费开启]] | [brain 选目标](../../../raw/current/scripts/brains/catcoonbrain.lua#L34-L60)、[动作分支](../../../raw/current/scripts/actions.lua#L3912-L3930)、[概率](../../../raw/current/scripts/tuning.lua#L2997) |
| 关联 Prefab：`collapse_small` | 锤击表现 | 主模拟 | [生成点](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L45-L47) |
| 关联 Prefab：`carnival_gametoken` | trader 只接受这一个 prefab 名 | 主模拟 | [[reference/prefabs/carnival-tokens#注册与构造]] |
| 资源：`anim/carnivaldecor_eggride1.zip` … `eggride6.zip` | bank 与 build 同名；结构与套装、预览共用同一 bank/build（套装用 `kit_item` 动画） | 6 套资源各自独立 | [assets](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L212-L217)、[套装](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L239) |

## 常见陷阱与限制

- **误区：六台是同一 prefab 的造型或皮肤**——是 6 条独立注册（各自 bank/build、各自套装、各自 `DeconstructRecipe`），没有皮肤表参与；每台运行时独立计时。
- **边界：开关态不存档**——本文件没有 `OnSave`／`OnLoad`（对比夜灯只存 `shape`、雕像存 `shape` 并按季重算），存档时正在运转的设施读档后回到关机态、`turnofftask` 也随实体消失。
- **边界：`make_cannon` 是沿用来的函数名，不是"炮"**——它只是本族的工厂包装；`local prefabs = { data.fx }` 里 `defs` 并没有 `fx` 字段，因此依赖表实际为空，不声明任何 FX。[工厂包装](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L212-L226)
- **边界：变体 6 的关机窗口（按代码意图，未实测）**——`delay_turnoff_until_anim` 让 `inactive` 直到 `turn_off` 播完才恢复，这段动画时间内既不能投币也不能右键；其余 5 台在计时到点即恢复。该分支的 `OnStopLoop` 还要求触发时 `IsCurrentAnimation("turn_off")` 为真，而 `off` 已排队，真实时机未运行游戏验证；若判假则 `inactive` 不恢复。
- **误区：有名叫 `carnivaldecor_eggride_kit` 的套装 prefab**——没有。六个套装各自注册为 `carnivaldecor_eggride1_kit`…`carnivaldecor_eggride6_kit`（循环里 `prefabname.."_kit"`）；`carnivaldecor_eggride_kit` 只是 `inspectable.nameoverride` 用的**检视台词键**，`carnivaldecor_eggride` 同理是结构侧共用的检视键，两者都不是可放置 / 可生成的物品名。[拼名](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L236-L241)、[检视覆盖](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L178-L179)、[套装覆盖](../../../raw/current/scripts/prefabs/carnivaldecor_eggride.lua#L228-L230)
- **边界：投币与右键共用同一个定时器，但"续时"分支当前不可达**——`turnofftask` 只有一个，`TurnOnRide` 对已有任务的处理写成了覆盖式重排；然而运转中 `inactive` 为 false，右键与投币都被门禁挡下，`turnofftask` 还不会被清空，因此这段重排代码在正常玩法里执行不到。要支持续时，必须先放开 `inactive` 门禁（或另设入口），否则该分支是死代码。
- 造型／形态差异与其余共享门禁（`inactive` 标签、`cattoyairborne`）的主章节分别在 [[reference/prefabs/carnivaldecor-lamp#开启方式与时长]] 与本页[开启方式与时长](#开启方式与时长)。

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivaldecor_eggride.lua`（243 行）全文；`activatable` 组件的影子标签与 `CanActivate/DoActivate`、`trader` 门禁顺序；包工厂 `prefabutil.lua` 第 76–176 行（堆叠参数位与 `deployable_data.master_postinit` 接线）；6 条 `DeconstructRecipe` 与 `lootdropper` 返还结算；`MakeMediumBurnable` 未传时长（20 秒默认）、未传 `structure`（走 `DefaultBurntFn`，`IsOceanAtPoint` 为真时不生成 `ash`）；时长常量与 `seg_time`／`total_day_time` 基准；6 条名称键逐条核对；套装名按 `prefabname.."_kit"` 的循环拼名逐个枚举为 `carnivaldecor_eggride1_kit`…`carnivaldecor_eggride6_kit`，并核 `CARNIVALDECOR_EGGRIDE1_KIT`…`6_KIT` 六条 `.po` 键（`#L340159-L340212`）；猫／浣猫免费激活读 `catcoonbrain` 选目标与 `CATPLAYAIR` 动作分支；门禁分三层另核 `ACTIONS.ACTIVATE.fn`（先排除燃烧／冒烟目标，`#L3095-L3107`）与 `CATPLAYAIR.fn` 通过 `CanActivate` 和 25% 判定后调用 `DoActivate`（`#L3923-L3925`）。两个 brain 的差异也已比对：**共用同一动作与标签集，选目标与冷却实现不同**——`catcoonbrain` 用 `CATCOON_TARGET_DIST` 搜索，并给**浣猫自身**加 `last_play_air_time` 的 15 秒冷却（#L34-L60；该字段由 `actions.lua#L3926` 的 `act.doer.last_play_air_time = GetTime()` 写入，读的也是 `inst` 即浣猫），`kitcoonbrain` 用固定半径 4＋巢穴拴绳 `DEN_LEASH_MAX_DIST`、以 `KITCOON_PLAY_DELAY` 作冷却且无 15 秒守卫（#L199-L231）。未覆盖：六段循环音与动画的实际时长（`turn_on`／`loop`／`turn_off` 的播放长度未量测）、变体 6 的 `animover` 关机恢复时机（未实测）、设备在实际活动布局中的摆放与观赏效果。
- Steam buildid 26797476 定向核验六个编号的 placer 注册、套装货源、预览消费及默认部署分支。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnival-decor|微型树与光线捕捉器]]、[[reference/prefabs/carnivaldecor-figure|鸦年华小雕像]]、[[reference/prefabs/carnivaldecor-lamp|盛夏夜灯]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
