---
title: "盛夏夜灯（carnivaldecor_lamp）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华装饰灯柱：一个结构＋一个套装＋一个放置预览共 3 个注册，6 种随机造型；右键点亮 60 秒、投 1 枚代币点亮 480 秒（＝1 个标准日 16 段），点亮期间仍可投币并覆盖式重排剩余时间（那道「非 inactive 就拒绝」的守卫只剩被注释掉的 return，空 if 不生效）；光是引擎 Light 接口（半径 2、强度 0.6），不是灯位、不耗燃料；开关态不存档，锤 1 下返还 1 个套装（套装堆叠 10）。"
aliases: ["carnivaldecor_lamp", "carnivaldecor_lamp_kit", "carnivaldecor_lamp_kit_placer", "盛夏夜灯", "盛夏夜灯套装", "鸦年华灯柱", "嘉年华灯", "夜灯"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnivaldecor_lamp.lua", "components/activatable.lua", "components/trader.lua", "prefabutil.lua", "components/lootdropper.lua", "entityscript.lua", "mainfunctions.lua", "recipes.lua", "tuning.lua", "constants.lua", "brains/catcoonbrain.lua", "brains/kitcoonbrain.lua", "actions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 盛夏夜灯（carnivaldecor_lamp）

## 快速判断

- 职责与适用：一个结构（+套装+放置预览）共 **3 个注册**的装饰灯柱，6 种造型随机（`NUM_SHAPES = 6`）；可右键点亮一段短时间，或投 1 枚 `carnival_gametoken` 点亮更久，到点自动熄灭；装饰值 48 进广场计分。适用需求：查"限时照明装饰怎么接定时器""点亮时长常量与日长换算""不是灯位的自带光源怎么配 Light"。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L167-L169)
- 优先使用：查套装侧统一口径（工厂参数位、部署、锤击返还、堆叠）看 [[reference/prefabs/carnival-decor#部署包共同口径]]；查两种开启方式的时长与门禁看[开启方式与时长](#开启方式与时长)；查光源参数与"不需要燃料"的边界看[光照与燃料边界](#光照与燃料边界)；代币流向看 [[reference/prefabs/carnival-tokens#货币流向]]。
- 重要副作用：点亮/熄灭只切 `Light:Enable` 与 `idle<n>_on/off` 动画，并同步 `activatable.inactive`（＝实体 `inactive` 标签）；**开关态不落存档**（只存 `shape`），读档后灯是灭的；`cattoyairborne` 标签使浣猫／猫可以把它当空中玩具，进而有概率免费点亮（见[猫的免费开启](#猫的免费开启)）。[光源与标签](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L102-L115)、[存读档](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L72-L81)
- 修改边界：售价（48 张奖票）与活动期门禁在上游（[[reference/prefabs/carnival-tokens#货币流向]]）；光色/强度的实际观感与对理智/温度的影响不在本页（只核到 `Light` 的四项参数，无其它光环组件）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivaldecor_lamp`（盛夏夜灯，结构） | `fn(data)`：Transform／AnimState／**Light**／SoundEmitter／Network → bank/build 同名播 `idle1_off` → `Light:SetFalloff(1)`／`SetIntensity(0.6)`／`SetRadius(2)`／`SetColour(180,195,150)/255` → `SetDeploySmartRadius(DEPLOYSPACING_RADIUS.LESS/2)` → `SetPhysicsRadiusOverride(0.5)` → `LightOff(inst)`（构造即熄灭）→ 打 `carnivaldecor`／`carnivallamp`／`structure`／`cattoyairborne` → SetPristine → 主模拟：`math.random(6)` 选造型 → inspectable／lootdropper／carnivaldecor(48)／workable(HAMMER 1 下)／trader／activatable(quickaction)／`MakeSmallBurnable(TUNING.SMALL_BURNTIME)`＋`MakeSmallPropagator`／OnSave-OnLoad／监听 `onbuilt` | **无碰撞体**：只调 `SetPhysicsRadiusOverride(0.5)` 登记 `physicsradiusoverride` 字段（供交互距离／取距读取），既不 `AddPhysics` 也不 `MakeObstaclePhysics`；造型在 pristine 之后选，客户端保持 `idle1_off`。[工厂](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L89-L161)、[半径覆盖](../../../raw/current/scripts/entityscript.lua#L1351-L1356) |
| `carnivaldecor_lamp_kit`（盛夏夜灯套装，物品） | `MakeDeployableKitItem("carnivaldecor_lamp_kit", "carnivaldecor_lamp", "carnivaldecor_lamp", "carnivaldecor_lamp", "kit_item", nil, {size="small", scale=1.1}, nil, {fuelvalue=TUNING.SMALL_FUEL}, { deployspacing = DEPLOYSPACING.LESS }, TUNING.STACK_SIZE_LARGEITEM)` | 类别 `item`；**堆叠 10**；带 `deployspacing = LESS`（与结构端 `LESS/2` 对齐），无包侧存读档。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L168) |
| `carnivaldecor_lamp_kit_placer` | `MakePlacer("carnivaldecor_lamp_kit_placer", "carnivaldecor_lamp", "carnivaldecor_lamp", "kit_item", …, placer_postinit_fn)` | 仅预览；`deployhelper_key = "carnival_plaza_decor"`。[注册](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L163-L169) |

名称经简中 `.po` 精确键核验：`CARNIVALDECOR_LAMP`＝盛夏夜灯、`CARNIVALDECOR_LAMP_KIT`＝盛夏夜灯套装；结构端无 `displaynamefn`／`nameoverride`，显示名即 prefab 大写键。六种造型不改变名称与数值，只换 `idle<n>_on/off` 与 `place<n>` 动画后缀。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342979-L342987)、[名字来源](../../../raw/current/scripts/entityscript.lua#L840-L843)

## 开启方式与时长

| 入口 | 门禁 | 时长常量与实际值 | 证据 |
|---|---|---|---|
| 右键激活（`activatable`＋`quickaction`） | **组件门禁**：`activatable.CanActivate` 要求 `inactive` 为真（实体带 `inactive` 标签）→ **只能对熄灭的灯右键** | `CARNIVALDECOR_LAMP_ACTIVATE_TIME = seg_time * 2` ＝ **60 秒＝2 个时间段** | [OnActivate](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L50-L54)、[常量](../../../raw/current/scripts/tuning.lua#L6010) |
| 投币（`trader`） | **组件门禁**：`AbleToAcceptTest` 里"非 inactive 就拒绝"的守卫**只剩空壳**：`if not inst:HasTag("inactive") then` 分支内唯一一行 `return false` 被注释掉、`if` 本身保留，等于该守卫不产生任何拒绝；函数只比较 `item.prefab == "carnival_gametoken"` → **点亮期间也照样收币**，其余物品回 `CARNIVALGAME_INVALID_ITEM` | `CARNIVALDECOR_LAMP_TOKEN_TIME = total_day_time` ＝ **480 秒＝1 个标准日**（`total_day_time`＝`seg_time*16`＝16 段：白昼 10＋黄昏 4＋夜晚 2 段的基准构型） | [收币](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L61-L70)、[常量](../../../raw/current/scripts/tuning.lua#L6011)、[日基准](../../../raw/current/scripts/tuning.lua#L19-L27) |
| 玩家动作守卫（右键那一路） | `ACTIONS.ACTIVATE.fn` 在调 `CanActivate` **之前**先排除 `burnable:IsBurning()`／`IsSmoldering()` 的目标——烧着或冒烟的灯柱右键无效；猫的 `CATPLAYAIR` 与投币的 `GIVE` 都不经过这一层 | 与时长无关 | [动作 fn](../../../raw/current/scripts/actions.lua#L3096-L3108) |

- **"1 币点亮一天"是对常量名的翻译，不是对季节日长的换算**：`total_day_time` 固定为 16×30＝480 秒，季节变化只改白昼/黄昏/夜晚的段数分配，不改变这个总量；写文档或做 UI 时按 480 秒理解，别按"当前季节一个白天"理解。
- 计时是**覆盖式重排**：`EnableLight(duration)` 先 `LightOn`，再 `Cancel()` 已有的 `turnofftask` 并重排一个 `DoTaskInTime(duration, LightOff)`；因此点亮中投币不是"叠加剩余时间"，而是"从投币这一刻再计满 480 秒"。[EnableLight](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L40-L48)
- 熄灭动作：`Light:Enable(false)` → 播 `idle<n>_off` → `activatable.inactive = true`（恢复标签）→ 清 `turnofftask`；点亮动作：`Light:Enable(true)` → 每次点亮都播一次 `summerevent/lamp/turn_on` → 循环 `idle<n>_on` → `inactive = false`。[LightOff](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L18-L28)、[LightOn](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L30-L38)
- 部署表现：`onbuilt` 播 `place<n>` 再压 `idle<n>_off` 并播 `summerevent/lamp/place<n>`，即**部署完成即熄灭态**。[onbuilt](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L83-L87)
- 与蛋骑的门禁刚好相反：蛋骑"运转中不收币"，本页"点亮中仍收币"（对比见 [[reference/prefabs/carnivaldecor-eggride#开启方式与时长]]）。
- **三路入口不在同一层，火状态检查发生的位置不同**：①玩家右键＝`ACTIONS.ACTIVATE.fn` 先排除 `burnable:IsBurning()`／`IsSmoldering()`，再到组件 `CanActivate`，烧着或冒烟的灯柱在这一层就被挡下；②猫＝两种 Brain 挑目标时都排除 `fire`，不会挑中已经燃烧的灯柱。若已派出的 `CATPLAYAIR` 仍能执行并进入可激活分支，要先通过 `CanActivate` 再通过 **25%** 概率判定，才会调用 `DoActivate`。动作层不复查 `fire`，所以目标在派出后才着火，并不自动让这个分支失败；外部直接调 `DoActivate` 不属于猫的选目标和概率判定链；③投币＝`trader.AbleToAcceptTest` 既不查火也不查冒烟，只看物品名（状态守卫已是空壳），烧着时仍会被接受并重置计时。[动作层](../../../raw/current/scripts/actions.lua#L3096-L3108)、[猫分支](../../../raw/current/scripts/actions.lua#L3924-L3926)、[概率](../../../raw/current/scripts/tuning.lua#L2997)、[brain 排除 fire 标签](../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L24)、[小猫同一张表](../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L197)、[燃烧加 fire 标签](../../../raw/current/scripts/components/burnable.lua#L12-L15)

## 光照与燃料边界

- 光是结构在构造段通过引擎接口 `inst.entity:AddLight()` 拿到的 `inst.Light`（**引擎侧 Light 接口，不是 Lua `light` 组件**），四项参数写死在构造段：falloff 1、intensity 0.6、radius 2、colour `(180/255, 195/255, 150/255)`；`LightOff` 在 pristine 之前就调用一次，所以未点亮的灯在任何端都不发光。[参数](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L94-L110)
- **不是灯位**：没有 `container`／`socket`，也没有 `fuel`／`lightbattery` 之类组件——熄灭只由定时器触发，与燃料、光照度、昼夜都无关；因此与 [[reference/prefabs/lightbulb]] 的灯位／电池消费链无关（该页讲的是灯位与灯电池消费者，本页不参与）。
- **没有活动期门禁**：构造期不读 `IsSpecialEventActive`，点亮后即使活动结束也会按原定时器烧完；上游约束只有"谁发放套装"。

### 猫的免费开启

`cattoyairborne` 让灯进入浣猫／猫的玩具搜索集合：`catcoonbrain` 的 `PLAY_TAGS` 命中后取 `ACTIONS.CATPLAYAIR`，并在动手时先摘掉该玩具标签、30 秒后恢复；该动作的**第四条分支**正好吃 `activatable`（判定顺序为 cattoy → poppable → combat → activatable）——目标 `CanActivate` 通过且 `math.random() < TUNING.CATCOON_ACTIVATE_CONNECT_CHANCE`（0.25）时直接 `DoActivate`，等价于免费点亮 **60 秒**（`CARNIVALDECOR_LAMP_ACTIVATE_TIME`）。[标签](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L115)、[brain 选目标与摘标签](../../../raw/current/scripts/brains/catcoonbrain.lua#L34-L60)、[动作分支](../../../raw/current/scripts/actions.lua#L3912-L3930)、[概率常量](../../../raw/current/scripts/tuning.lua#L2997)、[另一宿主共用同一动作](../../../raw/current/scripts/brains/kitcoonbrain.lua#L199-L231)

`kitcoonbrain` 也挑同一批 `PLAY_TAGS` 并派同一个 `CATPLAYAIR`，但选目标与节流是另一套实现：`catcoonbrain` 用 `CATCOON_TARGET_DIST` 搜索，并给**浣猫自身**加 `last_play_air_time` 的 15 秒冷却（#L34-L60；字段由 `actions.lua#L3927` 的 `act.doer.last_play_air_time = GetTime()` 写入，`catcoonbrain` 读的 `inst` 就是浣猫，与空中玩具无关）；`kitcoonbrain` 用固定半径 4＋巢穴拴绳 `DEN_LEASH_MAX_DIST`，冷却走 `KITCOON_PLAY_DELAY`、没有 15 秒守卫（#L199-L231）。

同一套标签对蛋骑同样成立（时长换成 30 秒），主章节放在本页，蛋骑页只引用。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`activatable` | `OnActivate = OnActivate`、`quickaction = true`；`inactive` 属性同步实体 `inactive` 标签 | 仅主模拟安装；客户端读标签决定右键可用性 | [[reference/components/activatable]]；[挂载](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L144-L146) |
| 组件：`trader` | `SetAbleToAcceptTest(AbleToAcceptTest)`＋`onaccept = OnAcceptItem`；只收 `carnival_gametoken` | 主模拟；点亮中不断收币 | [[reference/components/trader]]；[挂载](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L140-L142) |
| 组件：`carnivaldecor` | `value = 48`（本批四页里最高的一档），进广场计分器 | 主模拟 | [[reference/components/carnivaldecor]]；[赋值](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L131-L132) |
| 光源：`inst.Light`（引擎接口，非 Lua 组件） | 构造段 `inst.entity:AddLight()` 后设四项参数（见[光照与燃料边界](#光照与燃料边界)）；开关只切 `Light:Enable` | 两端（Light 联网）；`LightOff` 在 pristine 前执行，客户端也不亮 | [AddLight](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L94)、[参数](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L102-L110) |
| 组件：`workable`／`lootdropper` | HAMMER 1 下：`collapse_small`(wood) → `DropLoot()` → `Remove()`；返还来自 `DeconstructRecipe("carnivaldecor_lamp", {carnivaldecor_lamp_kit×1})`，按 0.5 档取整为 1 个；**被火烧尽时不返还**——`MakeSmallBurnable` 未传 `structure=true`，走 `DefaultBurntFn`：**地面**才掉 1 个 `ash`（海面不掉），随后实体消失 | 主模拟 | [[reference/prefabs/carnival-decor#部署包共同口径]]；[锤击](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L9-L16)、[返还配方](../../../raw/current/scripts/recipes.lua#L1594)、[烧毁分支](../../../raw/current/scripts/standardcomponents.lua#L18-L44) |
| 组件：`burnable`／`propagator` | `MakeSmallBurnable(inst, TUNING.SMALL_BURNTIME)`＋`MakeSmallPropagator` | 主模拟 | [可燃](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L148-L149) |
| API：`inst.shape`／`NUM_SHAPES` | 主模拟 `math.random(6)`；`OnSave` 只存 `shape`，`OnLoad` 仅在存档值不同时重播 `idle<n>_off`（**不动 Light**） | 造型只影响外观与音效编号 | [造型](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L7)、[选型](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L123-L126)、[存读档](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L72-L81) |
| API：`deployhelper_key = "carnival_plaza_decor"` | 放置预览侧 key，广场 deployhelper 过滤器放行后显示装饰辅助环 | 仅预览实体 | [prefab 侧](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L163-L165)、[广场侧](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L383) |
| 关联 Prefab：`carnival_gametoken` | trader 唯一接受的物品 | 主模拟 | [[reference/prefabs/carnival-tokens#注册与构造]] |
| 关联 Prefab：`collapse_small` | 锤击表现 | 主模拟 | [生成点](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L10-L12) |
| 资源：`anim/carnivaldecor_lamp.zip` | 结构与套装、预览共用同一 bank/build；套装播 `kit_item`，结构播 `idle<n>_on/off`／`place<n>` | 单一资源包 | [assets](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L2-L4) |

## 常见陷阱与限制

- **误区：夜灯是"灯位"，可以插灯泡/灌燃料**——它没有容器、插槽或燃料组件；亮多久只由 `turnofftask` 决定，与 [[reference/prefabs/lightbulb]] 的灯位/电池链无关。
- **误区："1 币点亮一天"＝当前季节一个白昼的长度**——常量是 `total_day_time`（固定 480 秒、16 段基准构型），季节只重排日/黄昏/夜晚占比，不改变总量。
- **边界：点亮中仍可投币，且是覆盖不是叠加**——`AbleToAcceptTest` 的状态守卫只剩空壳：`if not inst:HasTag("inactive") then` 到 `end`（第 62–64 行）之间唯一一行 `return false` 被注释掉，分支体为空、判定恒穿过，所以点亮中投币照样通过；投币把剩余时间重置为完整 480 秒。与蛋骑"运转中拒收"相反。[收币](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L61-L70)
- **边界：开关态不存档**——只存 `shape`；正在亮着的灯存档后读档回到熄灭态（`onload` 不改 `Light`，构造期已 `LightOff`），`turnofftask` 也随之消失。
- **边界：`carnivallamp` 标签没有消费端**——全仓 Lua 检索只命中本文件的 `AddTag` 与 `brains/carnival_crowkidbrain.lua` 里一行被注释的标签表；不要按名字推断有系统在读它（检索范围：`raw/current/scripts` 递归 `*.lua`，2026-11-18 快照）。[加标](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L113)、[唯一另一处](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L84)
- **边界：`data.master_postinit` 分支恒不生效**——`fn(data)` 的 `data` 由引擎以 `prefab.fn(TheSim)` 传入，其上没有 `master_postinit` 字段，所以本文件末尾的可选钩子形同虚设（同雕像页）。[引擎调用](../../../raw/current/scripts/mainfunctions.lua#L388)、[分支](../../../raw/current/scripts/prefabs/carnivaldecor_lamp.lua#L156-L158)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行读 `carnivaldecor_lamp.lua`（169 行）全文；`activatable` 影子标签与 `CanActivate/DoActivate`；`trader` 门禁逐行核对——`AbleToAcceptTest` 的 `if not inst:HasTag("inactive") then` 分支体内只有一行被注释的 `--return false`，`if`／`end` 保留而分支为空（`#L61-L70`），故该守卫不产生拒绝；`Light` 按 `inst.entity:AddLight()` 认定为**引擎接口**而非 Lua 组件（`#L94`）；`DefaultBurntFn` 的 `IsOceanAtPoint` 判定（`standardcomponents.lua#L31-L44`）确认 `ash` 只在陆地生成，且本页显式传 `TUNING.SMALL_BURNTIME`＝7.5 秒（`#L148-L149`）；包工厂 `prefabutil.lua` 第 76–176 行（堆叠参数与 `deployspacing` 接线）；`DeconstructRecipe` 单条与 `lootdropper` 返还结算；`CARNIVALDECOR_LAMP_*` 两条与 `seg_time`／`total_day_time`／`TOTAL_DAY_TIME` 基准；六段名称键；`cattoyairborne` 消费端读 `catcoonbrain` 选目标与 `ACTIONS.CATPLAYAIR` 四条分支、`kitcoonbrain` 的差异实现（固定半径 4＋巢穴拴绳＋`KITCOON_PLAY_DELAY`）、概率常量；门禁分三层另核 `ACTIONS.ACTIVATE.fn` 的燃烧／冒烟排除（`actions.lua#L3095-L3107`）与 `CATPLAYAIR.fn` 通过 `CanActivate` 和 25% 判定后调用 `DoActivate`（`#L3923-L3925`）；`SetPhysicsRadiusOverride` 只写字段的实现；`carnivallamp` 全仓标签反查（2 处命中，见上）。未覆盖：光的实际观感与对理智/温度的影响未测、`Light` 的联网同步细节未展开、`place<n>`／`idle<n>` 动画与音效时长未量测。**未核项**：结构没有 `AddPhysics`，只有 `SetPhysicsRadiusOverride`，引擎拾取是否回退到 AnimState 包围盒未验证；若不能点选，右键／投币链会失效——不据此改写结论。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/carnival-decor|微型树与光线捕捉器]]、[[reference/prefabs/carnivaldecor-eggride|迷你游乐设施]]、[[reference/prefabs/carnivaldecor-figure|鸦年华小雕像]]、[[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
