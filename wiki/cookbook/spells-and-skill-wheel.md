---
title: 法术书、技能轮盘与范围施法
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 从物品栏的法术书轮盘选两档群疗，客户端预览落点，主模拟在读书执行帧复查归属、距离、余量、人物冷却和范围内的受伤玩家。
aliases: [法术书轮盘, 范围施法, 取消瞄准, 技能共享冷却, 蓄力与突刺, spells-and-skill-wheel]
tags: [cookbook, item, prefab, ui, actions, server-client, modding]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modindex.lua
  - mainfunctions.lua
  - entityscript.lua
  - stringutil.lua
  - consolecommands.lua
  - componentactions.lua
  - actions.lua
  - bufferedaction.lua
  - networkclientrpc.lua
  - screens/playerhud.lua
  - screens/redux/scrapbookdata.lua
  - widgets/controls.lua
  - widgets/wheel.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/finiteuses.lua
  - components/health.lua
  - components/playercontroller.lua
  - components/playeractionpicker.lua
  - components/spellbook.lua
  - components/spellbookcooldowns.lua
  - components/aoetargeting.lua
  - components/reticule.lua
  - components/aoespell.lua
  - components/aoecharging.lua
  - components/aoeweapon_lunge.lua
  - prefabs/player_common.lua
  - prefabs/waxwelljournal.lua
  - prefabs/book_fx.lua
  - prefabs/reticuleaoe.lua
  - prefabs/spellbookcooldown.lua
  - prefabs/spear_wathgrithr.lua
  - stategraphs/SGwilson.lua
  - stategraphs/SGwilson_client.lua
reliability: verified
validation: source-reviewed
status: active
---

# 法术书、技能轮盘与范围施法

## 适用条件

在已有世界模组中新增一本可拾取的书。普通玩家步行时从物品栏打开轮盘，选「轻愈」或「深愈」，再用鼠标指定可见陆地上的一点。书无需装备。只做手持法杖、指向单体或抛射后再结算，可直接看 [[cookbook/equipment/ranged-and-magic-weapons#最小-demo|三把杖的分工]]。

两档共用一份书页余量，同一玩家的两档技能共享 6 秒冷却。每本新书有 8 次用量，选点距施法者最多 8 个世界单位。主模拟以执行时的落点为圆心，给水平距离不超过 4 的合格受伤玩家尝试回血，施法者也可受益。至少有一个合格目标才按档扣次，每次施法只扣一笔。

| 轮盘序号 | 选项 | 每人尝试回复 | 每次施法消耗 |
|---|---|---:|---:|
| 1 | 轻愈 | 10 | 1 |
| 2 | 深愈 | 24 | 2 |

## 最小 demo

### 两端加载同一份书和轮盘

保留已有 `modinfo.lua` 的其他字段，确认 [[reference/api/modinfo/fields#运行端与用户配置|运行端设置]]。两端都要加载物品和相同顺序的选项。[互斥设置](../../raw/current/scripts/modindex.lua#L684)、[服务端模组信息](../../raw/current/scripts/mods.lua#L120)

```lua
client_only_mod = false
all_clients_require_mod = true
```

在 `modmain.lua` 追加工厂入口和字符串。替换 `my_mod_` 时同步文件名、注册名、字符串键、冷却键和测试命令。[环境](../../raw/current/scripts/mods.lua#L289)、[工厂加载](../../raw/current/scripts/mods.lua#L654)、[名称](../../raw/current/scripts/entityscript.lua#L843)、[检查描述](../../raw/current/scripts/stringutil.lua#L404)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_healing_book"
GLOBAL.STRINGS.NAMES.MY_MOD_HEALING_BOOK = "回春书"
GLOBAL.STRINGS.CHARACTERS.GENERIC.DESCRIBE.MY_MOD_HEALING_BOOK =
    "选一页，给圈里的伤员包扎。"
```

### scripts/prefabs/my_mod_healing_book.lua

书本外观、物品栏图标和两个轮盘图标均借用原版资源。更换时分别核对动画、物品栏图集和轮盘图集。工厂每次构造独立的条目表，避免 HUD 标记选中项时影响另一本书。[工厂入口](../../raw/current/scripts/mainfunctions.lua#L189)、[书本资源](../../raw/current/scripts/prefabs/waxwelljournal.lua#L3)、[物理与外观](../../raw/current/scripts/prefabs/waxwelljournal.lua#L627-L631)、[读书特效](../../raw/current/scripts/prefabs/book_fx.lua#L59-L60)、[轮盘纹理](../../raw/current/scripts/prefabs/waxwelljournal.lua#L262)、[物品数据](../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1758)、[图标后缀](../../raw/current/scripts/components/inventoryitem_replica.lua#L131)

```lua
local assets = {
    Asset("ANIM", "anim/book_maxwell.zip"),
    Asset("ATLAS", "images/spell_icons.xml"),
    Asset("IMAGE", "images/spell_icons.tex"),
}
local deps = { "reticuleaoe", "book_fx", "book_fx_mount", "spellbookcooldown" }
local KEY = "my_mod_healing_book"
local RANGE, RADIUS, COOLDOWN = 8, 4, 6
local modes = {
    { label = "轻愈", icon = "shadow_worker.tex", cost = 1, heal = 10 },
    { label = "深愈", icon = "shadow_protector.tex", cost = 2, heal = 24 },
}

local function Aim(book)
    local pc = ThePlayer and ThePlayer.components.playercontroller
    if pc then
        pc:StartAOETargetingUsing(book)
    end
end

local function MakeEntry(mode)
    return {
        label = mode.label,
        atlas = "images/spell_icons.xml",
        normal = mode.icon,
        widget_scale = 0.6,
        hit_radius = 50,
        onselect = function(book)
            book.components.spellbook:SetSpellName(mode.label)
        end,
        execute = Aim,
    }
end

local function Preview(book, reticule, pos)
    local cd = ThePlayer and ThePlayer.components.spellbookcooldowns
    return cd ~= nil and not cd:IsInCooldown(KEY)
        and ThePlayer:GetDistanceSqToPoint(pos) <= RANGE * RANGE
end

-- 以下两个函数只从主模拟的效果入口调用。
local function Alive(player)
    return player ~= nil and player:IsValid() and not player:IsInLimbo()
        and player:HasTag("player") and not player:HasTag("playerghost")
        and player.components.health ~= nil and not player.components.health:IsDead()
end

local function Cast(book, doer, pos)
    if not Alive(doer) or pos == nil or not book:IsValid() then
        return false
    end
    local mode = modes[book.components.spellbook:GetSelectedSpell()]
    local cd = doer.components.spellbookcooldowns
    local uses = book.components.finiteuses
    if not mode or not book.components.inventoryitem:IsHeldBy(doer)
        or not (doer:GetDistanceSqToPoint(pos) <= RANGE * RANGE)
        or not cd or cd:IsInCooldown(KEY)
        or not uses or uses:GetUses() < mode.cost then
        return false
    end

    local targets = {}
    for _, player in ipairs(AllPlayers) do
        if Alive(player) and player.components.health:IsHurt()
            and player:GetDistanceSqToPoint(pos) <= RADIUS * RADIUS then
            targets[#targets + 1] = player
        end
    end
    if #targets == 0 then
        return false
    end

    -- 先锁住同一玩家的下一次施法，再扣次。最后一次可能移除书。
    cd:RestartSpellCooldown(KEY, COOLDOWN)
    uses:Use(mode.cost)
    for _, player in ipairs(targets) do
        if Alive(player) and player.components.health:IsHurt() then
            player.components.health:DoDelta(mode.heal, false, KEY)
        end
    end
    return true
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("book_maxwell")
    inst.AnimState:SetBuild("book_maxwell")
    inst.AnimState:PlayAnimation("idle")
    inst:AddTag("book")

    inst:AddComponent("spellbook")
    local wheel = inst.components.spellbook
    wheel:SetRequiredTag("player")
    wheel:SetRadius(100)
    wheel:SetFocusRadius(102)
    wheel:SetItems({ MakeEntry(modes[1]), MakeEntry(modes[2]) })

    inst:AddComponent("aoetargeting")
    local aim = inst.components.aoetargeting
    aim:SetRange(RANGE)
    aim:SetAllowRiding(false)
    aim.reticule.reticuleprefab = "reticuleaoe"
    aim.reticule.mouseenabled = true
    aim.reticule.targetfn = function() return ThePlayer:GetPosition() end
    aim.reticule.validfn = Preview

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst.swap_build = "book_maxwell"
    inst:AddComponent("inspectable")
    inst:AddComponent("inventoryitem")
    inst.components.inventoryitem.imagename = "waxwelljournal"
    inst:AddComponent("finiteuses")
    inst.components.finiteuses:SetMaxUses(8)
    inst.components.finiteuses:SetUses(8)
    inst.components.finiteuses:SetOnFinished(inst.Remove)
    inst:AddComponent("aoespell")
    inst.components.aoespell:SetSpellFn(Cast)
    return inst
end

return Prefab("my_mod_healing_book", fn, assets, deps)
```

### 从轮盘到执行帧

1. 在测试世界用有对应玩家的服务端控制台执行 `c_give("my_mod_healing_book")`。让玩家先受一点伤，书放在本人主物品栏，鼠标不拿物品。使用书打开轮盘。[发放](../../raw/current/scripts/consolecommands.lua#L486)、[物品栏候选](../../raw/current/scripts/componentactions.lua#L2952)、[打开前检查](../../raw/current/scripts/actions.lua#L5925)
2. 选「轻愈」。HUD 包装后的点击回调先 `SelectSpell(i)`，触发 `onselect(书)` 更新动作名称，然后 `execute(书)` 开启瞄准。手柄按下时也可能先选一次，故 `onselect` 要能重复执行。轮盘按默认配置在执行选项后关闭，此时不扣次。[HUD 包装](../../raw/current/scripts/screens/playerhud.lua#L1263)、[序号](../../raw/current/scripts/components/spellbook.lua#L97)、[按钮执行](../../raw/current/scripts/widgets/wheel.lua#L108)、[关闭轮盘](../../raw/current/scripts/widgets/controls.lua#L316)、[瞄准](../../raw/current/scripts/components/playercontroller.lua#L1631)
3. 瞄准脚边，左键确认。远端把书和序号随点地请求发出，服务端查最终持有者、重选条目并重建候选。主机本地已做选择。若只想撤销选点，确认前按右键。[左键](../../raw/current/scripts/components/playercontroller.lua#L4788)、[发送](../../raw/current/scripts/components/playercontroller.lua#L4926)、[接收](../../raw/current/scripts/networkclientrpc.lua#L105)、[重选](../../raw/current/scripts/components/playercontroller.lua#L4973)、[取消](../../raw/current/scripts/components/playercontroller.lua#L5065)
4. 普通的非连读路径中，`book` 标签让双端选读书状态。预测端执行预览，主模拟从 `book` 转到 `book2`。本例未设 `spellbook` 的直接效果，带有 `aoetargeting`，走提前施法分支，在 **进入 book2 后第 19 帧**尝试执行缓冲动作。[预测端分派](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L603)、[预测](../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3947)、[服务端分派](../../raw/current/scripts/stategraphs/SGwilson.lua#L1322)、[转场](../../raw/current/scripts/stategraphs/SGwilson.lua#L10095)、[提前分支](../../raw/current/scripts/stategraphs/SGwilson.lua#L10195)、[执行](../../raw/current/scripts/stategraphs/SGwilson.lua#L10225)、[时间点](../../raw/current/scripts/stategraphs/SGwilson.lua#L10237)
5. 主模拟按 `CASTAOE` 走 `aoespell:CanCast`，通过且未触发拟态物拦截才调用 `CastSpell`，后者将书、施法者和落点传给 `Cast`。只有这里会结算。轻愈成功后书应余 7 次，冷却结束后再让受伤玩家站进圈内试深愈，成功后应余 5 次。[动作执行](../../raw/current/scripts/actions.lua#L4543)、[效果回调](../../raw/current/scripts/components/aoespell.lua#L11)

## 按需求扩展

- **加技能或改图标。** 对齐 `modes` 与 `SetItems` 的次序，参见 [[reference/components/spellbook#关键接口|轮盘选项]]。静态图标使用 `atlas` 和 `normal`，`widget_scale` 控制缩放，`hit_radius` 控制点击区域。要在轮盘上画冷却，改用原版支持的动画按钮和配套资源，`checkcooldown(玩家)` 取 `GetSpellCooldownPercent(KEY)`，无条目返回 `nil`。只给静态图标加这个回调不会显示遮罩。[按钮构造](../../raw/current/scripts/widgets/wheel.lua#L71-L106)、[遮罩更新](../../raw/current/scripts/widgets/wheel.lua#L219)、[剩余比例](../../raw/current/scripts/components/spellbookcooldowns.lua#L29)
- **改变选点与消耗。** [[reference/components/aoetargeting#关键接口|瞄准设置]] 和 [[reference/components/aoespell#关键接口|地点效果]] 分开改。若只调整每档消耗，改 `cost` 即可。手动扣次时勿再给同一动作设置 [[reference/components/finiteuses#原版不同消费模式|自动消耗]]，成功后仍有效的物品还会经过 `OnUsedAsItem`。[成功分支](../../raw/current/scripts/bufferedaction.lua#L29)、[按动作扣次](../../raw/current/scripts/components/finiteuses.lua#L101)
- **锁定起手时的技能。** `SelectSpell` 先写入书上的序号，再检查条目。示例按执行时的有效序号取整组消耗和效果，执行前改选可能改变档位。需要固定最初选择时，参考 [[cookbook/custom-actions-and-sg#从提示追到结算|双端动作]] 和 [[cookbook/network-sync-and-rpc#最小-demo|服务端请求校验]]，在服务端接受请求时把核准的技能绑定到本次动作，执行时再次检查资格，取消时丢弃该动作的数据。[选择顺序](../../raw/current/scripts/components/spellbook.lua#L97)、[后续忙碌检查](../../raw/current/scripts/components/playercontroller.lua#L4628)
- **改为按住蓄力。** 原版 `TryAOECharging` 先查全动作阻断（`IsBlockingAllActions()`，阻断即返回 false），再查手部装备并走弹弓蓄力状态。松手时保留蓄力计数，满足发射条件才转入后续状态，另有超时分支。发射帧检查装备和弹药，再由主模拟调用 `ReleaseChargedAttack(doer, chargeticks)`。退出蓄力状态时对仍有效的记录武器清理持有者。移植前先看 [[reference/components/aoecharging#松手与清理|蓄力退出]]，给物品栏的书多挂一个组件无法复用这套操作。[入口守卫](../../raw/current/scripts/components/playercontroller.lua#L1666-L1669)、[装备入口](../../raw/current/scripts/components/playercontroller.lua#L1670-L1674)、[松手](../../raw/current/scripts/components/aoecharging.lua#L174)、[转场和退出](../../raw/current/scripts/stategraphs/SGwilson.lua#L18859)、[发射检查](../../raw/current/scripts/stategraphs/SGwilson.lua#L18708)、[服务端回调](../../raw/current/scripts/components/aoecharging.lua#L226)
- **改为突刺。** 原版另有 [[reference/components/aoeweapon-lunge#新造突刺武器的装配参照|突刺接入]]。`CASTAOE` 的状态分派先看 `book` 再看 `aoeweapon_lunge`。奔雷矛的地点回调推送 `combat_lunge`，携带 `weapon` 和 `targetpos`，起手状态接事件转场，满足条件才调用 `DoLunge`。不要给这本书叠标签来切换状态。[回调绑定](../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L493)、[事件](../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L158)、[起手与转场](../../raw/current/scripts/stategraphs/SGwilson.lua#L17490)、[突刺入口](../../raw/current/scripts/components/aoeweapon_lunge.lua#L44)

## 边界与验证

**预览和授权。** 轮盘的 100／102 是按钮布局半径。原版圆形准星只提示落点，鼠标模式下准星跟随指针，未用鼠标时本例的目标函数取本人位置。`validfn` 参与着色，未检查书页余量和伤员。红色提示也可能发出请求。`SetRange` 参与动作距离，`CanCast` 会复查书的使用条件、最终归属、瞄准启用、骑乘与地图，效果回调再查直接持有、人物状态、水平距离、冷却和用量。远处选点要按**执行时**的距离判断，放在背包内的书即便能开轮盘，也过不了直接持有检查。[准星](../../raw/current/scripts/prefabs/reticuleaoe.lua#L295)、[着色](../../raw/current/scripts/components/reticule.lua#L172)、[候选](../../raw/current/scripts/componentactions.lua#L2037)、[动作距离](../../raw/current/scripts/components/playeractionpicker.lua#L168)、[资格](../../raw/current/scripts/components/aoespell.lua#L26-L67)、[直接持有](../../raw/current/scripts/components/inventoryitem.lua#L466)、[水平距离](../../raw/current/scripts/entityscript.lua#L1443)

**结算和打断。** 分别试空圈、剩 1 次选深愈、读书时被打断、执行前将书移出本人持有范围。在执行帧前打断，或在启动冷却前被拒绝，均不扣次、不开新冷却。合格目标取自本分片 `AllPlayers`，排除无效、处于 `IsInLimbo()` 状态、幽灵、死亡及满血玩家，不区分队伍。支付后再打断或遇到治疗重定向、无敌和上限限制，都不退款。回调显式返回成败，`oncastaoespell` 在回调返回失败时也可发给有效施法者，不能用事件次数统计回血人数。书用尽即移除，事件接收方使用物品前要检查有效性。[缓冲检查](../../raw/current/scripts/bufferedaction.lua#L39)、[受伤判定](../../raw/current/scripts/components/health.lua#L521)、[治疗限制](../../raw/current/scripts/components/health.lua#L614)、[返回与事件](../../raw/current/scripts/components/aoespell.lua#L11)、[耗尽](../../raw/current/scripts/components/finiteuses.lua#L64)

**清理和重载。** 确认非连发动作、取消选点或控制器检测到丢失归属时，停止瞄准并清理准星和监听。轮盘关闭不要顺手停止瞄准，否则选项刚启动的选点也会被取消。读书状态退出时原版负责清理仍由状态持有的特效和恢复覆盖符号。本例没有额外轮询任务。[归属丢失](../../raw/current/scripts/components/playercontroller.lua#L2771)、[停止](../../raw/current/scripts/components/aoetargeting.lua#L114)、[准星销毁](../../raw/current/scripts/components/reticule.lua#L72)、[起手中断](../../raw/current/scripts/stategraphs/SGwilson.lua#L10107)、[读书退出](../../raw/current/scripts/stategraphs/SGwilson.lua#L10362)

- 同一玩家换书、切换档位或丢书都不清除 [[reference/components/spellbookcooldowns#关键接口|人物冷却]]。换一名玩家持有时看新持有者自己的冷却。到期由主模拟移除条目，明确要重置才在主模拟用 `StopSpellCooldown(KEY)`。物品余量有存读档，人物冷却实体不持久化，勿依赖它跨重载防止重复施法。[人物组件](../../raw/current/scripts/prefabs/player_common.lua#L2524)、[创建与主动清除](../../raw/current/scripts/components/spellbookcooldowns.lua#L49)、[到期](../../raw/current/scripts/prefabs/spellbookcooldown.lua#L21)、[不持久化](../../raw/current/scripts/prefabs/spellbookcooldown.lua#L120)、[余量存读](../../raw/current/scripts/components/finiteuses.lua#L48)

核验范围为 Steam buildid 26797476 的物品注册、原版资源引用、轮盘到选点请求、读书状态、服务端结算和冷却清理。蓄力与突刺仅核对分派及相关回调。
未核验资源包内容、移动平台、特殊角色状态、其他模组覆盖与跨分片冷却接续。
未运行游戏。需在主机和远端实测选项、取消、打断、最后一次耗尽、多人共圈、换书及存档重载。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
