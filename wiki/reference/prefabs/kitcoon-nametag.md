---
title: "小浣猫项圈（kitcoon_nametag）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "浣猫年（YOT_CATCOON）神龛供奉制作的命名道具：对小浣猫使用打开 20 字命名界面、写入 named 组件并消耗；不建立也不解除跟随；附 kitcoon 九个生物变体与 hider／hide FX 的注册归属和最小宿主行为。"
aliases: ["kitcoon_nametag", "小浣猫项圈", "项圈", "小浣猫命名"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/kitcoon_nametag.lua", "prefabs/kitcoon.lua", "prefabs/kitcoonden.lua", "components/named.lua", "components/writeable.lua", "components/useabletargeteditem.lua", "components/follower.lua", "components/leader.lua", "recipes.lua", "tuning.lua", "techtree.lua", "constants.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 小浣猫项圈（kitcoon_nametag）

本页覆盖物品注册 `kitcoon_nametag`，以及它作用的对象——`prefabs/kitcoon.lua` 的九个生物变体与两个附属注册的最小必要行为。小浣猫与玩家之间的跟随关系在 [[reference/prefabs/beef-bell#绑定总则]] 的 `leader`／`follower` 模型里；本页只写项圈自己的触发条件与例外。

## 快速判断

- 职责与适用：一次性命名道具；对小浣猫使用后打开命名界面，确认后把名字写进目标的 `named` 组件，并消耗项圈。它不生成、不召唤也不绑定小浣猫。[工厂](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L86-L127)
- 优先使用：查怎么获得看[获取](#获取)；查使用、取消与失败看[使用与解除](#使用与解除)；查名字怎么存看[命名之后](#命名之后)；查项圈的目标范围看[小浣猫族](#小浣猫族)，活动与跟随入口见 [[reference/prefabs/kitcoon|小浣猫与藏身道具]]。
- 重要副作用：确认命名会消耗项圈；取消或目标在写名字时消失则项圈保留。命名不会改变跟随对象，也不会把别人正在跟的小浣猫「改绑」给你。[写入即消耗](../../../raw/current/scripts/components/writeable.lua#L184-L205)
- 修改边界：不展开小浣猫的藏匿小游戏、窝（`kitcoonden`）生成与世界刷新；不展开命名 UI 的按钮布局细节，只列条目与上限。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `kitcoon_nametag` | `fn()`：Transform／AnimState／Network → `MakeInventoryPhysics` → bank／build `kitcoon_nametag`、播 `idle` → `MakeInventoryFloatable` → 设客户端目标校验 `UseableTargetedItem_ValidTarget = IsKitcoon`（注释明确 runs on client）→ `SetPristine` → 端分界；主模拟挂 `inspectable`、`writeable`、`inventoryitem`、`useabletargeteditem`。[L86-L127](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L86-L127) | 单注册；无 `leader`／`follower`／`container`；写名字用 `remove_after_write = true`。 |
| 命名界面布局 | `require("writeables").AddLayout("kitcoon_nametag", {...})` 在文件加载时执行：提示用 `STRINGS.KITCOON_NAMING.MENU_PROMPT`，bank／build 都是 `ui_board_5x3`，`maxcharacters = TUNING.KITCOON_NAMING_MAX_LENGTH`（20），取消／随机名／确认三键。[L11-L36](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L11-L36) | 随机名取 `STRINGS.KITCOON_NAMING.NAMES`；上限与距离见 [tuning](../../../raw/current/scripts/tuning.lua#L5284-L5285)。 |
| 注册尾 | `Prefab("kitcoon_nametag", fn, assets)` | 预载表为空；没有预生成对象。[L127-L127](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L127-L127) |

**名称核验**：`STRINGS.NAMES.KITCOON_NAMETAG` 为 **小浣猫项圈**（Kit Collar），键名与注册名同名，各命中一次。[po](../../../raw/current/scripts/languages/chinese_s.po#L347045-L347047)

## 获取

| 途径 | 条件与结算 | 证据 |
|---|---|---|
| 浣猫神龛供奉 | 配方 `lucky_goldnugget`×6，`TECH.CATCOONOFFERING_THREE`，`nounlock = true`，`actionstr = "PERDOFFERING"` | [配方](../../../raw/current/scripts/recipes.lua#L1151) |
| 浣猫神龛 | 交入供品后，原型台可提供项圈所需的供奉科技。 | [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|浣猫神龛的建造与供品]] |
| 其它来源 | 在全部 `scripts/**/*.lua` 检索 `kitcoon_nametag`，命中只有配方、预制体、前端／交易界面与清单，没有掉落表或生物产出点 | [配方](../../../raw/current/scripts/recipes.lua#L1151)、[前端引用](../../../raw/current/scripts/prefabs/frontend.lua#L255-L255) |

- `TECH.CATCOONOFFERING_THREE` 要求 `CATCOONOFFERING = 3`。[科技常量](../../../raw/current/scripts/constants.lua#L1278)
- 浣猫年活动 `year_of_the_catcoon` 对应的 `TECH.YOT_CATCOON` 用于神龛建造。上表的项圈配方使用供奉科技。[活动键](../../../raw/current/scripts/constants.lua#L852) [神龛配方](../../../raw/current/scripts/recipes.lua#L1465)

## 关键流程

项圈只有「使用→命名→消耗」一条主流程；跟随与命名无关。

### 使用与解除

1. **动作入口**：`useabletargeteditem` 的动作只对带 `kitcoon` tag 的目标出现；判定函数是客户端的 `IsKitcoon`，物品没有调用 `SetTargetPrefab`（所以不会有 `kitcoon_targeter` tag）。[目标校验](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L82-L84)、[组件动作](../../../raw/current/scripts/componentactions.lua#L1909-L1922)
2. **开始命名**：`OnUseOnKitcoon` 记下 `naming_target`、调 `writeable:BeginWriting(doer)`、停掉目标移动、置 `target.is_being_named = true`，并监听目标的 `onremove` 以便提前收尾。[L38-L60](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L38-L60)
3. **确认**：界面提交调用 `writeable:Write(doer, text)`；长度不超过布局的 20 字才继续，`onwritten` 回调把 `new_name` 写进 `named:SetName(new_name, writer.userid)`；随后 `EndWriting`，因为 `remove_after_write` 为真且 `text ~= nil`，项圈 `Remove()`。[写入](../../../raw/current/scripts/components/writeable.lua#L184-L205)、[回调](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L62-L66)
4. **取消／中断**：`EndWriting` 只清 `is_being_named`、移除 `onremove` 监听、清 `naming_target` 并 `StopUsingItem`；没有写入就不会走到 `remove_after_write`，项圈留在背包。[L68-L76](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L68-L76)、[EndWriting](../../../raw/current/scripts/components/writeable.lua#L207-L226)
5. **目标消失**：监听的是目标的 `onremove`，回调直接 `EndWriting` 并清目标；项圈保留。[L51-L57](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L51-L57)

| 失败／边界 | 实际行为 |
|---|---|
| 目标不是小浣猫 | 客户端动作不出现（`IsKitcoon` 检查 `kitcoon` tag）；服务端 `OnUseOnKitcoon` 不再验证 tag，直接调用会照样打开界面。 |
| 目标没有 `named` 组件 | `OnNamedByWriteable` 只在目标有效且 `components.named ~= nil` 时写名字；但界面提交后 `writeable` 仍会执行 `remove_after_write`，项圈照样消耗。 |
| 目标在写名字时被移除 | `onremove` 回调提前 `EndWriting`，项圈保留。 |
| 名字超长 | `Write` 不通过长度检查，不写、不结束、不消耗；界面仍停在输入状态。[长度检查](../../../raw/current/scripts/components/writeable.lua#L187-L188) |
| 重复使用 | 每只小浣猫只保留最后一次写入的名字；项圈每次使用都要消耗一只。 |

### 命名之后

- **只写名字，不动关系**：`named:SetName` 只设置 `name`、`name_author_netid` 并同步客户端 replica；没有 `follower:SetLeader`、没有 `leader:AddFollower`、没有 `companion` tag 变化。[named](../../../raw/current/scripts/components/named.lua#L22-L31)
- **跟随另有入口**：小浣猫在「找到」或「被抚摸」时由 `OnFound`／`OnPetted` 把自己加进玩家的 `leader`；换玩家抚摸会先 `AddFollower` 到新玩家，等于改绑，但和项圈无关。[OnFound](../../../raw/current/scripts/prefabs/kitcoon.lua#L69-L84)、[OnPetted](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L145)
- **存档**：名字由 `named:OnSave` 存 `name`／`nameformat`／`name_author_netid`，`OnLoad` 恢复并 `DoSetName`；项圈本身在确认后已移除，没有物品存档可留。[named 存读](../../../raw/current/scripts/components/named.lua#L37-L51)
- **作者标识**：`SetName(new_name, writer.userid)` 会把 writer 的 userid 换成平台 net id 存进 `name_author_netid`，不是玩家实体引用。[作者](../../../raw/current/scripts/components/named.lua#L33-L35)

## 小浣猫族

查变体和藏身玩法见[[reference/prefabs/kitcoon|小浣猫与藏身道具]]。`prefabs/kitcoon.lua` 用一个 `MakeKitcoon(name, is_unique)` 工厂展开九个生物注册，另有隐藏小游戏道具与 FX 两个注册；每个生物只有 build 与「是否唯一」不同，组件集合一致。[工厂](../../../raw/current/scripts/prefabs/kitcoon.lua#L206-L336)、[注册表](../../../raw/current/scripts/prefabs/kitcoon.lua#L442-L452)

| 注册名 | 说明 |
|---|---|
| `kitcoon_forest`／`kitcoon_savanna`／`kitcoon_deciduous`／`kitcoon_marsh`／`kitcoon_grass`／`kitcoon_rocky`／`kitcoon_desert`／`kitcoon_moon` | 8 个基础变体，`is_unique` 为假，工厂计数进 `NUM_BASIC_KITCOONS`；各自 build 为 `<name>_build`。 |
| `kitcoon_yot` | 唯一变体（`is_unique = true`），不参与基础计数；额外监听 `ms_collect_uniquekitcoons`。 |
| `kitcoon_hider_prop` | 藏匿小游戏的「藏身道具」实体，有 `spawnfader` 与周期音效；不是小浣猫。 |
| `kitcoon_hide_fx` | 延时藏入前的 `OnHide` 回调生成，按小浣猫当时的 build 覆写 `hair` 符号。[回调](../../../raw/current/scripts/prefabs/kitcoon.lua#L120-L127) |

- **标签与组件**：pristine tag `kitcoon`／`companion`／`notraptrigger`／`noauradamage`／`NOBLOCK`；主模拟 `inspectable`、`follower`（`keepleaderduringminigame=true`，`OnChangedLeader` 回调）、`entitytracker`、`kitcoon`、`named`、`timer`、`sleeper`、`locomotor`、`embarker`／`drownable`、`hideandseekhider`、`kitcoonbrain`／`SGkitcoon`。[L237-L302](../../../raw/current/scripts/prefabs/kitcoon.lua#L238-L301)
- **没有的组件**：没有 `health`／`combat`／`inventory`／`container`／`perishable`；项圈不能当容器用，小浣猫也不是可击杀的载具。[组件段](../../../raw/current/scripts/prefabs/kitcoon.lua#L238-L301)
- **跟随与回家**：从窝里被找到时先起 `teleport_home` 10 秒计时（不跟随）；在野外被找到或被抚摸则 `AddFollower` 跟随该玩家；失去 leader 时若附近有 `kitcoonden` 就重新加入窝。[找到](../../../raw/current/scripts/prefabs/kitcoon.lua#L69-L84)、[抚摸](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L145)、[换 leader](../../../raw/current/scripts/prefabs/kitcoon.lua#L147-L161)
- **名字与首次 nuzzle 奖励**：`named` 组件只负责显示与存读；`_first_nuzzle` 构造置真并随 `OnSave`／`OnLoad` 保存。服务端 `SGkitcoon` 的 `nuzzle` `onenter` 里，`target` 非 nil 且 `YOT_CATCOON` 活动期时：`_first_nuzzle` 为真才生成 4 个 `lucky_goldnugget` 装进 `redpouch_yot_catcoon` 弹给目标，并把该字段置 nil；否则只走表情动作。活动期外不清除，`OnFound` 的提示因此可重复。`OnFound` 与 `OnPetted` 都进 `nuzzle`，但提示语句只在 `OnFound` 分支。[SG nuzzle](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L85-L99)、[OnFound 提示](../../../raw/current/scripts/prefabs/kitcoon.lua#L81-L83)、[存读](../../../raw/current/scripts/prefabs/kitcoon.lua#L189-L195)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：writeable（项圈） | 打开命名界面，提交时回调；`remove_after_write` 决定消耗 | 主模拟 + 客户端 HUD；距离 `KITCOON_NAMING_DIST=8` | [[reference/components/writeable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L110-L116) |
| 组件：named（小浣猫） | 存名字与作者 net id；`SetName` 同步 replica | 主模拟；目标必须有该组件才写入 | [[reference/components/named#关键接口]]；[接线](../../../raw/current/scripts/prefabs/kitcoon.lua#L269-L269) |
| 组件：useabletargeteditem（项圈） | 提供 `USEITEMON`；没有 `SetTargetPrefab`，走自定义 `UseableTargetedItem_ValidTarget` | 客户端过滤；服务端不再校验 tag | [[reference/components/useabletargeteditem#关键接口]]；[接线](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L101-L122) |
| 组件：follower（小浣猫） | 玩家 `leader` 的 follower；`keepleaderduringminigame` 让藏匿小游戏不丢 leader | 主模拟；换 leader 时同步窝的成员表 | [[reference/components/follower#生命周期与实际跟随]]；[接线](../../../raw/current/scripts/prefabs/kitcoon.lua#L261-L265) |
| 组件：hideandseekhider（小浣猫） | 藏匿小游戏的行为宿主；`kitcoon_hider_prop` 是它的藏身道具 | 主模拟；`OnFound`／`OnHide` 回调 | [接线](../../../raw/current/scripts/prefabs/kitcoon.lua#L291-L295) |
| 关联 Prefab：`kitcoon_hider_prop`／`kitcoon_hide_fx` | 小游戏的藏身道具与延时藏入效果 | 主模拟生成，客户端表现 | [[reference/prefabs/kitcoon#藏身道具的接入与清理|藏入与清理]] · [注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L451-L452) |

## 典型接入

### 给自定义命名道具补服务端目标校验

- 前提与选择：原版项圈只在客户端 `UseableTargetedItem_ValidTarget` 里检查 `kitcoon` tag；服务端 `OnUseFn` 直接打开界面。自定义道具若沿用这套结构，应在服务端再校验一次，避免直接调用动作时把项圈消耗在非目标上。
- 生效与撤销：包住已有的 `onusefn` 字段，返回 `false` 时 `StartUsingItem` 不会置 `inuse_targeted`，界面不会打开；原回调存在时继续调用，不改变原版命名流程。
- 原版依据：见[使用与解除](#使用与解除)与[失败／边界](#使用与解除)；`StartUsingItem` 的返回值处理见 [useabletargeteditem](../../../raw/current/scripts/components/useabletargeteditem.lua#L113-L128)。

```lua
-- modmain.lua：自定义命名道具的服务端目标校验（仅服务端）
AddPrefabPostInit("my_nametag", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end

    local useable = inst.components.useabletargeteditem
    if useable == nil then
        return
    end

    local onuse = useable.onusefn
    useable:SetOnUseFn(function(item, target, doer)
        if target == nil or not target:HasTag("kitcoon") then
            return false
        end
        return onuse == nil or onuse(item, target, doer)
    end)
end)
```

- 调整与验证：若要让项圈也能作用于自定义猫科生物，把 `kitcoon` 换成你自己的 tag，并同步客户端 `UseableTargetedItem_ValidTarget`，否则界面不会出现动作。示例未运行游戏。

## 常见陷阱与限制

- **误区：项圈会把小浣猫绑定给你。** 项圈只写 `named`；跟随来自小浣猫自己的 `OnFound`／`OnPetted`，换人抚摸才会改绑。[跟随](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L145)
- **误区：项圈是消耗品，但取消也会没。** 只有 `Write` 收到非 nil 文本且 `remove_after_write` 为真才 `Remove`；取消、目标消失、超长输入都不消耗。[消耗](../../../raw/current/scripts/components/writeable.lua#L184-L205)
- **边界：服务端不校验 kitcoon。** 客户端过滤只影响动作是否出现；直接调用 `useabletargeteditem:StartUsingItem` 仍会打开界面，目标没有 `named` 时名字不会写入但项圈照样消耗。[入口](../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L38-L43)
- **边界：名字归属于「谁写的」。** `SetName` 记录 writer 的平台 net id；后续改名会覆盖为新的作者，不会保留历史。[named](../../../raw/current/scripts/components/named.lua#L22-L31)
- **边界：九个子类共用组件，只有 build／unique 不同。** 不要给某一个 `kitcoon_*` 假定额外的血量、战斗或容器；它们都没有这些组件。[注册表](../../../raw/current/scripts/prefabs/kitcoon.lua#L442-L452)

## 验证记录

- 源码审阅：2026-11-17，Steam buildid 26474873；通读 `kitcoon_nametag.lua` 全文、`kitcoon.lua` 的工厂与跟随段、`named`／`writeable`／`useabletargeteditem` 相关段、浣猫神龛与配方／科技树、`tuning` 的命名上限、`chinese_s.po` 名称键。
- 未覆盖：命名 UI 在多语言与超长输入下的实际观感、目标在写名字时被其他玩家带走／击杀的时序、藏匿小游戏与项圈的交互、`kitcoon_yot` 唯一变体的活动生成。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 通用绑定模型：[[reference/prefabs/beef-bell#绑定总则]]
- 命名与写入：[[reference/components/named]]、[[reference/components/writeable]]
- 使用动作：[[reference/components/useabletargeteditem]]
- 伙伴容器与另一条召唤链：[[reference/prefabs/chester-hutch]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
