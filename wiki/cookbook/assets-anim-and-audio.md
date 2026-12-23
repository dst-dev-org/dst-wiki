---
title: 美术资源、动画覆盖与音频接入
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 给可拾取的展示锅接入原版动画、符号和音效，在丢下与收起时切换表现，再按需替换物品栏图集、地图标记及自制音频包。
aliases: [美术资源接入, Assets, 动画覆盖, OverrideSymbol, ClearOverrideSymbol, 自定义物品栏图标, 小地图图集, SoundEmitter, 自定义音效]
tags: [cookbook, modding, prefab, item, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - prefabs/global.lua
  - prefabs/world.lua
  - prefabs/minimap.lua
  - prefabs/flint.lua
  - prefabs/cookpot.lua
  - prefabs/preparedfoods.lua
  - prefabs/piggyback.lua
  - preparedfoods.lua
  - standardcomponents.lua
  - componentactions.lua
  - actions.lua
  - entityscript.lua
  - entityreplica.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - scheduler.lua
  - simutil.lua
  - util.lua
  - widgets/itemtile.lua
  - widgets/image.lua
  - widgets/mapwidget.lua
  - consolecommands.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 美术资源、动画覆盖与音频接入

## 适用条件

已有一个能加载的 DST 世界模组，想先确认播放动画、替换图案和停止声音的时机，再换自己的文件。示例新增一件展示道具，外观借用[烹饪锅](../../raw/current/scripts/languages/chinese_s.po#L344425-L344427)，可拾起、丢下，不能投料或收取料理。测试时用普通角色，留一个空物品格，在陆地操作。

| 想改的地方 | 先看什么 |
|---|---|
| 地上整件物品的动作和外观 | 动画 ZIP、`SetBank`、`SetBuild` 和动画名 |
| 只换锅里的图案 | 动画使用的目标符号、来源 build 里的图案符号、当前显示的层 |
| 手上物品格或地图 | 分开检查两个图集的登记和实际取用的图元名 |
| 工作声不停或完成声重复 | 检查发声实体、事件路径、命名声道、执行端和旧任务的撤销 |

## 最小 demo

### 文件与加载

保留已有 `modinfo.lua` 和 `modmain.lua`，新增 `scripts/prefabs/my_mod_pot.lua`。下列示例只引用游戏已有资源，无需把原版文件复制进模组。替换 `my_mod_` 前缀时同步改文件名、注册、名称大写键、声道和测试命令。没有可用模组时先看 [[cookbook/mod-starter#最小-demo|建立模组入口]]。

`modinfo.lua` 保留其他元信息，采用以下设置。让服务器和参与测试的客户端都装有该版本的脚本及所需资源。[服务端列出的要求](../../raw/current/scripts/mods.lua#L110-L124) · [客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

`modmain.lua` 顶层追加一次。把这两份动画放在模组的 `Assets` 数组里。保留原有条目，别把 `Assets` 或 `PrefabFiles` 声明成局部变量。若只想跟随单个定义加载，也可把两条动画资源移到 Prefab 文件，用局部数组交给 `Prefab` 的第三个参数。二选一。[模组入口](../../raw/current/scripts/mods.lua#L526-L545) · [环境与全局表](../../raw/current/scripts/mods.lua#L267-L292) · [Asset 注入](../../raw/current/scripts/modutil.lua#L830-L832) · [两个构造器](../../raw/current/scripts/prefabs.lua#L6-L29) · [模组字段的读取与加载](../../raw/current/scripts/mods.lua#L654-L680)。

```lua
PrefabFiles = PrefabFiles or {}
table.insert(PrefabFiles, "my_mod_pot")

Assets = Assets or {}
table.insert(Assets, Asset("ANIM", "anim/cook_pot.zip"))
table.insert(Assets, Asset("ANIM", "anim/cook_pot_food.zip"))

GLOBAL.STRINGS.NAMES.MY_MOD_POT = "展示锅"
```

### 展示锅的完整定义

以下是 `scripts/prefabs/my_mod_pot.lua` 全文。公共段建网络实体及表现所需的对象。主模拟负责监听收放、排定一次完成任务和调用音效。这个文件按 Prefab 文件加载，直接用游戏全局名。[文件执行](../../raw/current/scripts/mainfunctions.lua#L188-L201) · [执行工厂后设名](../../raw/current/scripts/mainfunctions.lua#L387-L392) · [名称键](../../raw/current/scripts/entityscript.lua#L840-L843)。

```lua
local LOOP = "dontstarve/common/cookingpot_rattle"
local FINISH = "dontstarve/common/cookingpot_finish"
local CHANNEL = "my_mod_pot_work"
local MAP_ICON = "cookpot.png"
local FOOD_BUILD = "cook_pot_food"
local FOOD_SYMBOL = "meatballs"

local function StopWork(inst)
    if inst.my_mod_task ~= nil then
        inst.my_mod_task:Cancel()
        inst.my_mod_task = nil
    end
    inst.SoundEmitter:KillSound(CHANNEL)
end

local function Reset(inst)
    StopWork(inst)
    inst.AnimState:ClearOverrideSymbol("swap_cooked")
    inst.AnimState:PlayAnimation("idle_empty")
end

local function Finish(inst)
    inst.my_mod_task = nil
    inst.SoundEmitter:KillSound(CHANNEL)
    inst.AnimState:PlayAnimation("idle_full")
    inst.AnimState:Show("swap_high")
    inst.AnimState:Hide("swap_mid")
    inst.AnimState:Hide("swap_low")
    inst.AnimState:OverrideSymbol("swap_cooked", FOOD_BUILD, FOOD_SYMBOL)
    inst.SoundEmitter:PlaySound(FINISH)
end

local function Start(inst)
    Reset(inst)
    inst.AnimState:PlayAnimation("cooking_loop", true)
    inst.SoundEmitter:PlaySound(LOOP, CHANNEL)
    inst.my_mod_task = inst:DoTaskInTime(3, Finish)
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddSoundEmitter()
    inst.entity:AddMiniMapEntity()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)

    inst.MiniMapEntity:SetIcon(MAP_ICON)
    inst.AnimState:SetRayTestOnBB(true)
    inst.AnimState:SetBank("cook_pot")
    inst.AnimState:SetBuild("cook_pot")
    inst.AnimState:PlayAnimation("idle_empty")

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inspectable")
    inst:AddComponent("inventoryitem")
    local item = inst.components.inventoryitem
    item:ChangeImageName("meatballs")
    item:SetOnDroppedFn(Start)
    item:SetOnPutInInventoryFn(Reset)
    inst:ListenForEvent("onremove", StopWork)
    return inst
end

return Prefab("my_mod_pot", fn)
```

### 按动作验证切换

1. 在有本地玩家的测试房主控制台，确认没有调试选中其他玩家，再执行 `c_give("my_mod_pot")`。`ConsoleCommandPlayer()` 优先选取 `c_sel()` 返回的带 `player` 标签的实体，其次才是 `ThePlayer`，最后回退到 `AllPlayers[1]`。若成功放进本地玩家的空格，应看到使用[肉丸](../../raw/current/scripts/languages/chinese_s.po#L348045-L348047)图标的「展示锅」。[接收者顺序](../../raw/current/scripts/consolecommands.lua#L2-L4) · [调试选择](../../raw/current/scripts/consolecommands.lua#L299-L300) · [命令](../../raw/current/scripts/consolecommands.lua#L486-L505) · [生成前提](../../raw/current/scripts/util.lua#L20-L28) · [空格接收](../../raw/current/scripts/components/inventory.lua#L1149-L1151) · [料理图元名来源](../../raw/current/scripts/preparedfoods.lua#L1099-L1102) · [料理资源](../../raw/current/scripts/prefabs/preparedfoods.lua#L7-L12) · [原版图集](../../raw/current/scripts/prefabs/global.lua#L479-L486)。
2. 丢到地面，观察工作动画和声音。普通丢弃经 `DropItem` 到 `OnDropped`，在启动丢弃物理后调用 `Start`，计时不等落地。约 3 个模拟秒后，若未被取消，`Finish` 请求停止工作声、切换到满锅肉丸外观并调用一次完成音效。这个时间来自示例，与食谱无关。[丢弃动作](../../raw/current/scripts/actions.lua#L1177-L1190) · [丢出](../../raw/current/scripts/components/inventory.lua#L733-L744) · [回调](../../raw/current/scripts/components/inventoryitem.lua#L378-L392) · [挂任务](../../raw/current/scripts/entityscript.lua#L1555-L1562) · [按帧调度](../../raw/current/scripts/scheduler.lua#L276-L299)。
3. 拾起再丢出，这次在完成前收回。入栏时 `OnPutInInventory` 先将物品移出场景，再调用 `HibernateLivingItem`。展示锅有 `SoundEmitter`，所以原版在此调用 `KillAllSounds()`，范围包括这个发声对象上的其他声音。随后才执行入栏回调 `Reset`，取消未完成的任务、再按 `CHANNEL` 停工作声、清符号并选回空锅动画。等过原定时间，已取消的任务不应再调用 `Finish`。若已完成，收回也会清掉覆盖。再次丢下按新一轮计时。[拾取候选](../../raw/current/scripts/componentactions.lua#L479-L488) · [执行条件](../../raw/current/scripts/actions.lua#L894-L910) · [交给物品栏](../../raw/current/scripts/actions.lua#L960) · [入栏顺序](../../raw/current/scripts/components/inventoryitem.lua#L348-L360) · [停声范围](../../raw/current/scripts/components/inventoryitem.lua#L332-L340) · [取消任务](../../raw/current/scripts/scheduler.lua#L56-L72)。
4. 对照地面和物品栏两种状态下的地图。原版场景移除与返回会对已有的 `MiniMapEntity` 调 `SetEnabled(false/true)`，还分别暂停、恢复动画。实际地图显示另受引擎和探索状态影响。[场景切换](../../raw/current/scripts/entityscript.lua#L348-L401) · [[reference/components/inventoryitem#生命周期|物品归属与场景时序]]。

## 按需求扩展

### 只换锅里的图案，还是换整套动画

先看 [原版烹饪锅资源](../../raw/current/scripts/prefabs/cookpot.lua#L7-L9) 和 [两个外观使用同一 bank](../../raw/current/scripts/prefabs/cookpot.lua#L243-L260)。`SetBank("cook_pot")` 选动作所属的 bank，`SetBuild("cook_pot")` 选基础外观，`PlayAnimation("cooking_loop", true)` 选循环动作。原版[另一个锅的定义](../../raw/current/scripts/prefabs/cookpot.lua#L360-L362)用同一 bank 配 `cookpot_archive` 这个 build。仅改文件路径不会替你改内部名字。

上例用 `OverrideSymbol(目标符号, 来源 build, 来源符号)` 局部替换。肉丸的 `potlevel` 是 `high`，原版选高层、隐藏中低层，再将产物符号放到 `swap_cooked`。这里固定使用这组层，不随食谱变化。清除时传**目标符号**，层的显隐另行控制。切回空锅时播放 `idle_empty`，下次显示满锅再明确选层。[肉丸数据](../../raw/current/scripts/preparedfoods.lua#L185-L197) · [锅内层与符号](../../raw/current/scripts/prefabs/cookpot.lua#L105-L125) · [满锅状态](../../raw/current/scripts/prefabs/cookpot.lua#L153-L157) · [按目标清除的原版用法](../../raw/current/scripts/prefabs/piggyback.lua#L13-L27)。

若已导出自己的图案 build，在 `modmain.lua` 的 `Assets` 初始化之后追加下行，并把 Prefab 文件的 `FOOD_BUILD` 和 `FOOD_SYMBOL` 改成包内实际名称。保留原锅动作和目标符号。若替换整锅，新的 bank 还需提供所用动作和相应符号，或同步改掉所有播放、显隐、覆盖和清除调用。

```lua
table.insert(Assets, Asset("ANIM", "anim/my_mod_food.zip"))
```

### 分开替换物品栏与地图图集

先在模组根目录准备两对已导出的文件。下表是约定的示例名字，XML 中的纹理引用和图元名须与实际导出一致。地图图元这里沿用 `.png` 后缀，纹理文件仍为 TEX。

| XML 路径 | 配套纹理 | XML 中使用的图元名 |
|---|---|---|
| `images/my_mod_inv.xml` | `images/my_mod_inv.tex` | `my_mod_pot.tex` |
| `images/my_mod_map.xml` | `images/my_mod_map.tex` | `my_mod_pot_map.png` |

把下段追加到 `modmain.lua` 的 `Assets` 初始化之后，服务端和显示端都执行。运行时入口先登记，别等实例生成再补登记。

```lua
local inv = "images/my_mod_inv.xml"
local map = "images/my_mod_map.xml"
table.insert(Assets, Asset("ATLAS", inv))
table.insert(Assets, Asset("IMAGE", "images/my_mod_inv.tex"))
table.insert(Assets, Asset("ATLAS", map))
table.insert(Assets, Asset("IMAGE", "images/my_mod_map.tex"))
RegisterInventoryItemAtlas(inv, "my_mod_pot.tex")
AddMinimapAtlas(map)
```

- **物品栏**。删掉 Prefab 里的 `item:ChangeImageName("meatballs")`。无其他覆盖时，副本回退到注册名加 `.tex`，由 `GetAtlas()` 按这串完整名字查图集。若保留旧调用，仍会查 `meatballs.tex`。登记参数带后缀，`ChangeImageName` 的参数不带。显式图集和本地覆写可能优先。普通物品格把两项交给图像控件。[登记包装](../../raw/current/scripts/modutil.lua#L954-L956) · [改名](../../raw/current/scripts/components/inventoryitem.lua#L470-L473) · [字段转交](../../raw/current/scripts/components/inventoryitem.lua#L1-L7) · [补后缀与优先级](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L169) · [普通格](../../raw/current/scripts/widgets/itemtile.lua#L64-L72) · [图像控件](../../raw/current/scripts/widgets/image.lua#L84-L91)。
- **地图**。把 Prefab 中的 `MAP_ICON` 改为 `"my_mod_pot_map.png"`，保留公共段的 `AddMiniMapEntity` 和 `SetIcon`。模组先将 XML 路径追加到列表，世界构造地图时，渲染器读取已启用模组的列表并安装图集。地图控件读渲染器纹理。[登记](../../raw/current/scripts/modutil.lua#L511-L515) · [取表](../../raw/current/scripts/mods.lua#L840-L858) · [世界创建地图](../../raw/current/scripts/prefabs/world.lua#L543-L544) · [安装图集](../../raw/current/scripts/prefabs/minimap.lua#L44-L51) · [界面取纹理](../../raw/current/scripts/widgets/mapwidget.lua#L79-L82)。

图标仍旧时，先在显示端核对图元名。物品栏查找会缓存默认结果，重复登记到不同图集不会覆盖先前值。换名或换资源后从新进程测试。[登记与缓存](../../raw/current/scripts/simutil.lua#L661-L704) · [[reference/api/assets/register-icon-atlases#物品栏如何选择图集|图集查找与默认回退]]。

### 换成自制完成声

先在测试世界确认能听到原版完成声。准备彼此匹配的事件包和声音文件，按项目实际导出名替换下面两条路径，在 `modmain.lua` 的 `Assets` 初始化之后追加。只有文件就绪才加这段。

```lua
table.insert(Assets, Asset("SOUNDPACKAGE", "sound/my_mod_pot.fev"))
table.insert(Assets, Asset("SOUND", "sound/my_mod_pot.fsb"))
```

然后在 `scripts/prefabs/my_mod_pot.lua` 里**替换**原有的 `FINISH` 定义，填入包内真实的一次性事件路径。此处没有提供音频文件，路径仅为占位。

```lua
local FINISH = "my_mod_pot/fx/ready"
```

- `PlaySound(FINISH)` 取事件路径。持续工作声用 `PlaySound(LOOP, CHANNEL)`，在同一发声对象上按 `KillSound(CHANNEL)` 停止。事件名、声道名和文件路径各有用途。若换工作声，让导出事件本身具有所需的循环行为。命名声道用于后续控制，动画的循环参数不控制声音。[原版开始](../../raw/current/scripts/prefabs/cookpot.lua#L77-L83) · [结束与一次性声音](../../raw/current/scripts/prefabs/cookpot.lua#L142-L149)。
- 原版有 `SOUNDPACKAGE` 指向 FEV、`SOUND` 指向 FSB 的用法，也有 FSB 声明为 `FILE` 的例子。这里只组合已见的两种声音声明，不从文件名推算包内事件。专服在这一步跳过两种声音类型的 Lua 路径解析，登记时仍向引擎交接资源表。专服加载成功不能证明客户端声音文件可用。[事件包与文件](../../raw/current/scripts/prefabs/global.lua#L3-L11) · [声音文件](../../raw/current/scripts/prefabs/world.lua#L4-L8) · [解析例外与登记](../../raw/current/scripts/mainfunctions.lua#L106-L142)。

## 边界与验证

- **分端**。原版锅在公共段创建动画、发声、地图和网络对象，再在主模拟接入烹饪回调。本例借用该划分，把触发改为物品收放。客户端不要另起同一套任务或再播一遍完成声。物品格通过副本取图，仍需显示端有相应资源。[原版分支](../../raw/current/scripts/prefabs/cookpot.lua#L267-L316) · [物品物理](../../raw/current/scripts/standardcomponents.lua#L379-L394) · [可拾取物品工厂](../../raw/current/scripts/prefabs/flint.lua#L15-L39) · [组件挂载](../../raw/current/scripts/entityscript.lua#L648-L656) · [副本登记](../../raw/current/scripts/entityreplica.lua#L17)。
- **撤销**。重复丢下先撤旧任务。实体移除时自监听 `onremove` 按声道停工作声并取消未完成任务，随后实体清理监听和待办。完成声按一次性事件处理。未保存展示进度，读档不要依赖重放。测试结束移除测试实体，撤掉相关条目与代码后重启。旧图集缓存和已建地图不能靠删一行声明原地刷新。[监听](../../raw/current/scripts/entityscript.lua#L1214-L1228) · [移除顺序](../../raw/current/scripts/entityscript.lua#L1738-L1754) · [资源卸载](../../raw/current/scripts/mods.lua#L700-L705) · [[reference/api/assets/assets-declaration#关键流程|资源加载与路径解析]]。
- **核验范围**。按 Steam build `26797476` 静态回核加载、收放、动画与音效调用、图集消费者及撤销路径。未运行游戏，未核对自备 ZIP、XML、TEX、FEV、FSB 内容或工具链。远端画面、声音传播和中途加入需实测。缺文件时先查 [路径解析与回填](../../raw/current/scripts/mainfunctions.lua#L145-L150) 和 [缓存及失败条件](../../raw/current/scripts/util.lua#L638-L644)。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
