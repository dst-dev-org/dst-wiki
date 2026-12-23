---
title: 自定义可玩角色与专属开局配方
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 从选角大厅接入一名自定义角色，设置三围、战斗与消耗倍率、新出生物品、专属制作标签和检查台词。
aliases: [新增可玩角色, 角色选人立绘, 开局物品, 角色专属配方, 角色台词回退, custom-character]
tags: [cookbook, modding, prefab, recipe, ui, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - networking.lua
  - dlcsupport.lua
  - prefabs.lua
  - prefabs/player_common.lua
  - prefabs/player_common_extensions.lua
  - prefabs/wilson.lua
  - prefabs/log.lua
  - prefabs/boards.lua
  - prefabs/minimap.lua
  - components/skinner.lua
  - components/health.lua
  - components/hunger.lua
  - components/sanity.lua
  - components/combat.lua
  - components/builder.lua
  - components/builder_replica.lua
  - components/inspectable.lua
  - stategraphs/SGwilson.lua
  - tuning.lua
  - constants.lua
  - techtree.lua
  - recipe.lua
  - recipes_filter.lua
  - strings.lua
  - speech_wilson.lua
  - stringutil.lua
  - entityscript.lua
  - characterutil.lua
  - skinsutils.lua
  - screens/redux/lobbyscreen.lua
  - widgets/redux/characterselect.lua
  - widgets/redux/characterdetailswidget.lua
  - widgets/redux/characterbutton.lua
  - widgets/redux/loadoutselect.lua
  - widgets/redux/templates.lua
  - widgets/redux/craftingmenu_details.lua
  - widgets/redux/craftingmenu_widget.lua
  - widgets/playerbadge.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义可玩角色与专属开局配方

## 适用条件

已有 DST 世界模组，要让普通生存大厅多出一名“木匠”。新出生时他带两份木头，检查木头有专属台词，在角色分类里能把它们做成一份木板。原有木板配方保留。先在隔离世界测试，关闭自由制作，不加其他材料折扣。[木头](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) [木板](../../raw/current/scripts/languages/chinese_s.po#L342320-L342322)

本例需要自备玩家和幽灵的动画 build 以及界面图集。下列文件名、内部元素名、角色键与大写字符串键要成套替换。若只给现有角色增加配方，直接看 [[reference/api/recipes/add-character-recipe#关键接口|角色配方参数]]。

## 最小 demo

### 先备齐两端资源

角色键取 `my_mod_carpenter`，下表用 `C` 代指完整小写键。每个图集都准备同路径同名的 XML 和 TEX，并在 XML 中声明对应元素。动画包使用与原版玩家兼容的符号布局，文件名只约定加载路径，包内 build 名也要匹配。

| 模组根下的文件 | 实际读取点 |
|---|---|
| `anim/C.zip`、`anim/ghost_C_build.zip` | 普通形态用 `wilson` bank 和 `C` build。幽灵形态用 `ghost` bank，本例回退到 `ghost_C_build`。[玩家初始外观](../../raw/current/scripts/prefabs/player_common.lua#L2418-L2427) [幽灵切换](../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L704) [重绘回退](../../raw/current/scripts/components/skinner.lua#L470-L477) |
| `bigportraits/C.xml`、`images/names_C.xml` | 两张图集各取 `C.tex`。本例没有 `PREFAB_SKINS[C]`，立绘走普通分支。名称图先找本语言金色版，缺失再找此灰色版。[皮肤判断](../../raw/current/scripts/skinsutils.lua#L1493-L1494) [立绘](../../raw/current/scripts/characterutil.lua#L31-L35) [名称图](../../raw/current/scripts/characterutil.lua#L42-L45) [回退](../../raw/current/scripts/characterutil.lua#L53-L62) |
| `images/avatars/avatar_C.xml` | 静态头像查询用 `avatar_C.tex`。制作菜单的角色分类找不到专用的 `images/crafting_menu_avatars/avatar_C.xml` 时也回退到本图集。选角色格自身播放 `wilson` 的 `idle_loop_ui`，默认皮肤缺资料时按角色键取 build。仅换静态图改不了这个头像。[默认目录](../../raw/current/scripts/mods.lua#L19-L20) [头像查询](../../raw/current/scripts/characterutil.lua#L72-L89) [分类定义](../../raw/current/scripts/recipes_filter.lua#L35) [图集回退](../../raw/current/scripts/recipes_filter.lua#L8-L11) [元素](../../raw/current/scripts/recipes_filter.lua#L20-L21) [取图](../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L754-L757) [动画格](../../raw/current/scripts/widgets/redux/characterbutton.lua#L40-L67) [空资料](../../raw/current/scripts/skinsutils.lua#L620-L628) |
| `images/map_icons/C.xml` | 本例自定图集路径，元素为 `C.png`。工厂已设地图图标，模组补登记图集。[图标](../../raw/current/scripts/prefabs/player_common.lua#L2435) [登记](../../raw/current/scripts/modutil.lua#L512-L514) [加载](../../raw/current/scripts/prefabs/minimap.lua#L47-L49) |

### modinfo.lua

在已有声明中保留其余元信息，设置 [[reference/api/modinfo/fields#运行端与用户配置|两端加载]]。客户端加入时会临时启用服务器要求的模组。[启用条件](../../raw/current/scripts/networking.lua#L347-L355)

```lua
client_only_mod = false
all_clients_require_mod = true
```

### modmain.lua

顶层合并一次。两端都要有角色、配方、文案和资源，此处不读世界实例。使用环境提供的登记函数，游戏全局从 `GLOBAL` 取。[环境](../../raw/current/scripts/mods.lua#L263-L289) [运行入口](../../raw/current/scripts/mods.lua#L539-L544) [预制体和资源](../../raw/current/scripts/mods.lua#L654-L679) [资源构造](../../raw/current/scripts/prefabs.lua#L25-L28) [材料注入](../../raw/current/scripts/modutil.lua#L834)

```lua
local id = "my_mod_carpenter"
local tuning = GLOBAL.TUNING
local strings = GLOBAL.STRINGS

PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = id
Assets = Assets or {}
local function AddPortrait(path)
    Assets[#Assets + 1] = GLOBAL.Asset("ATLAS", path .. ".xml")
    Assets[#Assets + 1] = GLOBAL.Asset("IMAGE", path .. ".tex")
end
AddPortrait("bigportraits/" .. id)
AddPortrait("images/names_" .. id)
AddPortrait("images/avatars/avatar_" .. id)
AddPortrait("images/map_icons/" .. id)
AddMinimapAtlas("images/map_icons/" .. id .. ".xml")

tuning.MY_MOD_CARPENTER_HEALTH = 140
tuning.MY_MOD_CARPENTER_HUNGER = 160
tuning.MY_MOD_CARPENTER_SANITY = 180
tuning.GAMEMODE_STARTING_ITEMS.DEFAULT.MY_MOD_CARPENTER = { "log", "log" }

strings.NAMES.MY_MOD_CARPENTER = "木匠"
strings.CHARACTER_TITLES[id] = "木匠"
strings.CHARACTER_DESCRIPTIONS[id] = "能用两份木头制作木板。"
strings.CHARACTER_QUOTES[id] = "先看看木纹。"
strings.CHARACTER_SURVIVABILITY[id] = "一般"
strings.CHARACTERS.MY_MOD_CARPENTER = {
    DESCRIBE = { LOG = "顺着纹理就能劈开。" },
}
AddModCharacter(id, "NEUTRAL")

strings.NAMES.MY_MOD_SAW_BOARDS = "锯木板"
strings.RECIPE_DESC.MY_MOD_SAW_BOARDS = "用两份木头锯出木板。"
AddCharacterRecipe("my_mod_saw_boards", {
    Ingredient("log", 2),
}, GLOBAL.TECH.NONE, {
    builder_tag = "my_mod_sawyer",
    product = "boards",
    description = "my_mod_saw_boards",
})
```

- `AddModCharacter(name, gender, modes)` 追加选角名单、处理性别分组并记录预览模式。这里只传前两项。重复调用会重复追加。大厅过滤后的名单与服务端出生校验各看本端登记，单独返回一个玩家 Prefab 无法补齐二者。[包装](../../raw/current/scripts/modutil.lua#L655-L657) [写入](../../raw/current/scripts/modutil.lua#L73-L89) [可选名单](../../raw/current/scripts/dlcsupport.lua#L105-L107) [大厅过滤](../../raw/current/scripts/widgets/redux/characterselect.lua#L30-L35) [服务端](../../raw/current/scripts/networking.lua#L194-L229)
- 选角头像获焦时，详情的 `SetPortrait` 按小写键找称号、描述和生存能力，装扮页优先读皮肤引言，再取角色引言。三围展示查大写的角色加属性键，实体初始名称查大写键。[挂载](../../raw/current/scripts/screens/redux/lobbyscreen.lua#L180-L190) [获焦](../../raw/current/scripts/widgets/redux/characterselect.lua#L55-L62) [详情](../../raw/current/scripts/widgets/redux/characterdetailswidget.lua#L54-L78) [描述](../../raw/current/scripts/stringutil.lua#L424-L429) [引言](../../raw/current/scripts/widgets/redux/loadoutselect.lua#L581) [数值](../../raw/current/scripts/widgets/redux/templates.lua#L2123-L2129) [名称](../../raw/current/scripts/entityscript.lua#L843)
- `AddCharacterRecipe` 有 `builder_tag` 时进角色分类。配方名独立，产品与默认图标沿用 `boards` 和 `boards.tex`，名称和说明查新键。这里的 `TECH.NONE` 各科技维度为零。[分类](../../raw/current/scripts/modutil.lua#L758-L769) [材料](../../raw/current/scripts/recipe.lua#L5-L19) [配置](../../raw/current/scripts/recipe.lua#L229-L231) [产品与图标](../../raw/current/scripts/recipe.lua#L98-L106) [默认数量](../../raw/current/scripts/recipe.lua#L133) [名称](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L253) [说明](../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L362) [科技](../../raw/current/scripts/constants.lua#L1243) [补零](../../raw/current/scripts/techtree.lua#L73-L78)

### scripts/prefabs/my_mod_carpenter.lua

以原版玩家工厂返回 Prefab。第二项列依赖，第三项追加资源。第四项在 `SetPristine` 前两端运行，第五项在远端返回后由主模拟运行。第六项旧开局参数已弃用。[工厂](../../raw/current/scripts/prefabs/player_common.lua#L1968) [合并](../../raw/current/scripts/prefabs/player_common.lua#L2253-L2265) [共同回调](../../raw/current/scripts/prefabs/player_common.lua#L2538-L2539) [分端](../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615) [主模拟回调](../../raw/current/scripts/prefabs/player_common.lua#L2919-L2926) [返回](../../raw/current/scripts/prefabs/player_common.lua#L2972) [原版调用](../../raw/current/scripts/prefabs/wilson.lua#L170)

```lua
local MakePlayerCharacter = require("prefabs/player_common")
local assets = {
    Asset("ANIM", "anim/my_mod_carpenter.zip"),
    Asset("ANIM", "anim/ghost_my_mod_carpenter_build.zip"),
}
local prefabs = { "log", "boards" }

local function CommonInit(inst)
    inst:AddTag("my_mod_sawyer")
    inst.soundsname = "wilson"
end

local function MasterInit(inst)
    local c = inst.components
    c.health:SetMaxHealth(TUNING.MY_MOD_CARPENTER_HEALTH)
    c.hunger:SetMax(TUNING.MY_MOD_CARPENTER_HUNGER)
    c.sanity:SetMax(TUNING.MY_MOD_CARPENTER_SANITY)
    c.combat.damagemultiplier = 1.1
    c.hunger:SetRate(TUNING.WILSON_HUNGER_RATE * 1.15)
    c.sanity.night_drain_mult = 0.8
    inst.starting_inventory = TUNING.GAMEMODE_STARTING_ITEMS.DEFAULT.MY_MOD_CARPENTER
end

return MakePlayerCharacter("my_mod_carpenter", prefabs, assets, CommonInit, MasterInit)
```

三围上限设置还会写当前值，放在构造期，不要每次读档或复活再调一轮。语音沿用原版 `wilson` 音效路径。[默认组件](../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [生命](../../raw/current/scripts/components/health.lua#L504-L507) [饥饿](../../raw/current/scripts/components/hunger.lua#L48-L50) [精神](../../raw/current/scripts/components/sanity.lua#L312-L315) [语音选择](../../raw/current/scripts/stategraphs/SGwilson.lua#L192) 本例的玩家工厂已在添加 `health` 前置 `inst.isplayer = true`，会初始化非致死温度、饥饿相关字段。测试饥饿扣血时也核对阈值和开关。[玩家标志](../../raw/current/scripts/prefabs/player_common.lua#L2534) [构造](../../raw/current/scripts/components/health.lua#L98-L102) [伤害门槛](../../raw/current/scripts/components/health.lua#L614-L622)

| 改动 | 验证时隔离的变量 |
|---|---|
| 普通输出 ×1.1 | 徒步比较相同目标和攻击条件。`CalcDamage` 的基础项参与乘算，额外加值在其后相加，坐骑分支还可能换掉倍率来源。[战斗组件](../../raw/current/scripts/prefabs/player_common.lua#L2687) [倍率来源](../../raw/current/scripts/components/combat.lua#L877-L880) [坐骑](../../raw/current/scripts/components/combat.lua#L908) [结算](../../raw/current/scripts/components/combat.lua#L938-L946) |
| 基础饥饿消耗 ×1.15 | 速率单位为点／秒，按经过时间和其他消耗倍率扣减。暂停时跳过，饥饿归零后的掉血另算。[基准](../../raw/current/scripts/tuning.lua#L121) [速率](../../raw/current/scripts/components/hunger.lua#L53-L54) [扣减](../../raw/current/scripts/components/hunger.lua#L146-L157) |
| 精神光照项 ×0.8 | 在未免疫时，地表白天以外的分支按可见性或光强选档后乘倍率。对照时保持相同光强，别把装备和光环变化计入。[光照分支](../../raw/current/scripts/components/sanity.lua#L531-L540) [装备项](../../raw/current/scripts/components/sanity.lua#L512-L523) [光环项](../../raw/current/scripts/components/sanity.lua#L570-L571) |

## 按需求扩展

- **为木匠增加技能。** 先保留普通形态的默认 build，再按 [[cookbook/character-skins-and-skilltree#最小-demo|角色换肤与技能树]] 增加可撤销的节食倍率和围裙外观。

- **按模式发物品。** 大厅从模式表或 `DEFAULT` 中查大写角色键，按物品名去重，所以两份木头只见一个图标。切换模式时仿照原版按模式选取服务端数组，同步处理预览。主模拟新出生回调在有背包槽时按数组逐项生成并尝试给予，初次入场还可能另发季节物品。读档清除新出生入口和数组。见 [[reference/api/characters/add-mod-character#关键流程|出生流程]]。[预览](../../raw/current/scripts/widgets/redux/templates.lua#L2149-L2154) [取表](../../raw/current/scripts/characterutil.lua#L128-L134) [去重](../../raw/current/scripts/characterutil.lua#L156-L160) [按模式设置](../../raw/current/scripts/prefabs/wilson.lua#L146) [出生调用](../../raw/current/scripts/networking.lua#L261-L263) [额外物品](../../raw/current/scripts/prefabs/player_common.lua#L1480-L1490) [发放](../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L879) [读档](../../raw/current/scripts/prefabs/player_common.lua#L1265-L1269)
- **补台词。** 保持独立的角色表，避免改动共享的 `GENERIC.DESCRIBE`。普通活人检查无额外描述的物品时，`GetDescription` 先查角色表，再查通用表，最后有 `DESCRIBE_GENERIC`。木头命中专属句，木板回退到通用句。幽灵、默剧和代言等会改变查询。普通提示的 `GetString` 另走通用回退及缺词分支。见 [[reference/mechanisms/core/character-speech#从角色键找检查语|检查语键]]。[检查入口](../../raw/current/scripts/components/inspectable.lua#L77-L79) [角色和物品键](../../raw/current/scripts/stringutil.lua#L364-L376) [回退](../../raw/current/scripts/stringutil.lua#L391-L413) [通用表](../../raw/current/scripts/strings.lua#L16425) [木板句](../../raw/current/scripts/speech_wilson.lua#L2116) [普通提示](../../raw/current/scripts/stringutil.lua#L293-L297)
- **改材料或科技。** 双端共同标签供远端副本与主模拟检查。普通菜单下无标签者既不认识也不能学习这条配方，自由制作可能提前通过。需要额外科技门槛时见 [[cookbook/recipes-and-tech#新维度怎样生效|配方科技维度]]。[副本](../../raw/current/scripts/components/builder_replica.lua#L306-L309) [主模拟](../../raw/current/scripts/components/builder.lua#L847-L873) [学习](../../raw/current/scripts/components/builder.lua#L954-L962) [菜单](../../raw/current/scripts/components/builder.lua#L1045-L1054) [产物与扣料](../../raw/current/scripts/components/builder.lua#L723-L738)
- **玩家徽章显示通用图。** 普通玩家的非空角色键未被对方识别时，徽章取 `images/avatars.xml` 的 `avatar_mod.tex`。先核对对方的 `AddModCharacter` 是否把同名键写入 `MODCHARACTERLIST`。空键通常用 `avatar_unknown.tex`，专用服主机空位优先用 `avatar_server.tex`，已识别角色挂机时用 `avatar_afk.tex`。[图集](../../raw/current/scripts/widgets/playerbadge.lua#L5-L6) [识别](../../raw/current/scripts/widgets/playerbadge.lua#L62-L74) [静态条件](../../raw/current/scripts/widgets/playerbadge.lua#L166-L167) [取图顺序](../../raw/current/scripts/widgets/playerbadge.lua#L189-L198)
- **徽章动画空白或异常。** 已识别且未挂机的普通玩家走 `head_anim`。`GetPlayerBadgeData` 选 bank、动画和形态，`SetSkinsOnAnim` 使用对应形态的 build，没有皮肤映射表时按角色键取。排查动画资源，缺 build 不会让这个分支改读静态头像图集。[动画控件](../../raw/current/scripts/widgets/playerbadge.lua#L30-L34) [分支与外观](../../raw/current/scripts/widgets/playerbadge.lua#L85-L112) [木匠适用的默认分支](../../raw/current/scripts/skinsutils.lua#L2015-L2018)
- **地图图标缺失。** 单独核对 `AddMinimapAtlas` 登记路径与图集元素 `C.png`。见 [[cookbook/assets-anim-and-audio#分开替换物品栏与地图图集|地图图集接线]]。[登记](../../raw/current/scripts/modutil.lua#L512-L514) [加载](../../raw/current/scripts/prefabs/minimap.lua#L47-L49) [元素名](../../raw/current/scripts/prefabs/player_common.lua#L2435)

## 边界与验证

1. 新玩家打开大厅，核对立绘、动画头像、三围和开局图标。进入世界后对照背包数量，先检查木头，再制作并检查木板。换用没有对应标签的角色复测专属配方。重连原存档，核对没有因构造再发两份木头。[物品注册](../../raw/current/scripts/prefabs/log.lua#L48-L60) [产品注册](../../raw/current/scripts/prefabs/boards.lua#L37-L57)
2. 仅命中模组名单时，出生校验的主体皮肤字段保留 `nil`。传入空缺皮肤时 `SetSkinName` 可能打印缺少普通外观的警告，继续按形态回退。核对普通、幽灵和复活后的实际外观。撤销测试用新世界，移除登记、文件及资源后双方重启，勿让仍引用该角色的存档直接失去 Prefab。[校验](../../raw/current/scripts/networking.lua#L207-L225) [重绘](../../raw/current/scripts/networking.lua#L252-L259) [外观数据](../../raw/current/scripts/components/skinner.lua#L577-L595)

Steam build `26797476` 已核对登记、工厂回调、三围与倍率、出生发物、配方检查、台词和选角资源读取。未运行游戏，未验证自制资产编译与渲染、引擎侧出生衔接、活动模式或移除角色后的旧档迁移。

- 2026-12-20，Steam build 27519578：按本轮 Update 报告与预检稿合入（正文修订与引用文件迁移；ui-28、ui-29）；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
