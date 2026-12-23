---
title: 模组配置、本地化与兼容开关
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 给木头名称加本地化后缀，分别读取世界开关与本机偏好，用独立翻译器加载 PO，并在名称已被接管时跳过。
aliases: [模组配置开关, 客户端本地偏好, 服务端配置同步, STRINGS 注入, LoadPOFile, 多语言切换, mod-config-and-localization]
tags: [cookbook, modding, global, data, ui, post-init, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mods.lua
  - modindex.lua
  - modutil.lua
  - networking.lua
  - mainfunctions.lua
  - class.lua
  - util.lua
  - translator.lua
  - languages/language.lua
  - languages/loc.lua
  - languages/chinese_s.po
  - strings.lua
  - entityscript.lua
  - prefabs/log.lua
  - screens/redux/modsscreen.lua
  - screens/redux/servercreationscreen.lua
  - screens/redux/modconfigurationscreen.lua
  - widgets/redux/modstab.lua
  - widgets/hoverer.lua
reliability: verified
validation: source-reviewed
status: active
---

# 模组配置、本地化与兼容开关

## 适用条件

想让房主统一决定是否启用材料标记，又允许玩家在自己这台机器上隐藏标记。下面用原版木头（`log`）演示。本机读到的两项都为真时，普通木头在简中环境显示为“木头 [材料]”，英文环境显示为“Log [Material]”。只改符合条件的实例显示名，配方、物品注册名和原版名称表保持原样。[木头注册](../../raw/current/scripts/prefabs/log.lua#L60) [英文名](../../raw/current/scripts/strings.lua#L1605) [简中名](../../raw/current/scripts/languages/chinese_s.po#L347555-L347557)

先分清三个问题。谁加载模组由模组标志决定；哪一页显示某个配置项由界面筛选；代码到底用哪份值由读取参数和当前配置表决定。这里把世界开关当作**显示策略**。涉及游戏结算时，主模拟还要独立检查自己的规则，不能依赖客户端隐藏了某个选项。

## 最小 demo

### 声明世界开关和本机偏好

在本地模组目录放以下三个文件，保存为 UTF-8。使用原版木头，无需新美术资源。统一替换 `my_mod_`、`MY_MOD_` 前缀及示例元信息，已发布的配置键尽量保持不变。已有模组合并配置数组和入口逻辑，避免覆盖原有赋值。起步参见 [[cookbook/mod-starter#最小-demo|建立模组目录]]。

模组根的 `modinfo.lua` 如下。元信息有自己的执行环境，`locale` 是本机语言码，`ChooseTranslationTable` 先查语言码再回退数组第一项。此处只翻译文案；相同选项在各语言中使用相同的 `name`、布尔 `data` 和 `default`。[元信息环境](../../raw/current/scripts/modindex.lua#L599-L617) [环境执行](../../raw/current/scripts/util.lua#L788-L790) [版本与字段检查](../../raw/current/scripts/modindex.lua#L627-L650) [API 版本](../../raw/current/scripts/mods.lua#L6)

```lua
local function text(en, zh, zht)
    return ChooseTranslationTable({ en, zh = zh, zhr = zh, zht = zht })
end

name = "my_mod_material"
description = text("Optional material label", "可选材料标记", "可選材料標記")
author = "my_mod_author"
version = "1.0.0"
api_version = 10
dst_compatible = true
dont_starve_compatible = false
reign_of_giants_compatible = false
client_only_mod = false
all_clients_require_mod = true

local function switches()
    return {
        { description = text("On", "开", "開"), data = true },
        { description = text("Off", "关", "關"), data = false },
    }
end

configuration_options = {
    {
        name = "my_mod_allow_label",
        label = text("Allow labels (world)", "允许标记（世界）", "允許標記（世界）"),
        options = switches(),
        default = true,
    },
    {
        name = "my_mod_show_label",
        label = text("Show here", "本机显示", "本機顯示"),
        options = switches(),
        default = true,
        client = true,
    },
}
```

在创建世界的服务器配置中设置第一项，在主菜单模组页选中该服务器模组，配置本机显示。前者传服务端配置模式，后者即使不能在这里启用服务器模组，仍可打开配置。对这个全服模组，`client = true` 使第二项只在客户端配置模式可见；第一项在两种模式都能出现。远端玩家在本机改第一项不会改房主的服务器配置。托管房主应在服务器配置中明确保存第一项，缺少服务器保存值时要留意下文的本机回退。[创建世界](../../raw/current/scripts/screens/redux/servercreationscreen.lua#L838-L843) [主菜单](../../raw/current/scripts/screens/redux/modsscreen.lua#L38-L43) [只读模组配置](../../raw/current/scripts/widgets/redux/modstab.lua#L1190-L1193) [传参](../../raw/current/scripts/widgets/redux/modstab.lua#L1468-L1474) [选项筛选](../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L19-L30)

### 准备简中词条

在模组根下新建 `languages/my_mod_material_zh.po`。保留头部的版本标记和空行，按下面的完整键写 `msgctxt`。文件只收简中，繁中用入口里的短文案，其他语言回退英文。

```text
msgid ""
msgstr ""
"POT Version: 2.0\n"
"Content-Type: text/plain; charset=UTF-8\n"

#. STRINGS.MY_MOD_MATERIAL.LABEL
msgctxt "STRINGS.MY_MOD_MATERIAL.LABEL"
msgid "[Material]"
msgstr "[材料]"
```

解析器发现 `POT Version: 2.0` 或它识别的 Poedit 标记后，才按新格式取 `msgctxt`；旧格式找 `#:`。本例的查找键是完整路径，`msgid` 只保留原文供翻译时对照。[格式判断](../../raw/current/scripts/translator.lua#L124-L130) [取键](../../raw/current/scripts/translator.lua#L79-L92) [单行译文](../../raw/current/scripts/translator.lua#L109-L118)

### 加载文案并接到显示名

模组根的 `modmain.lua` 如下。`GetModConfigData` 与 `AddPrefabPostInit` 用入口环境提供的版本；游戏全局通过 `GLOBAL` 访问。入口在世界生成以外的加载轮执行，先有资产搜索路径，后运行入口。[入口环境](../../raw/current/scripts/mods.lua#L263-L291) [辅助函数注入](../../raw/current/scripts/mods.lua#L317) [路径及加载阶段](../../raw/current/scripts/mods.lua#L526-L545) [执行环境](../../raw/current/scripts/mods.lua#L565-L571)

```lua
local function install()
    if GLOBAL.TheNet:IsDedicated() then
        return
    end
    local allowed = GetModConfigData("my_mod_allow_label")
    local visible = GetModConfigData("my_mod_show_label", true)
    if allowed ~= true or visible ~= true then
        return
    end

    local strings = GLOBAL.STRINGS
    if strings.MY_MOD_MATERIAL ~= nil then
        return
    end

    local code = GLOBAL.LOC.GetLocaleCode()
    local labels = { LABEL = "[Material]" }
    if code == "zht" then
        labels.LABEL = "[材料]"
    elseif code == "zh" or code == "zhr" then
        local path = "languages/my_mod_material_zh.po"
        local function readlabel()
            local reader = GLOBAL.Translator()
            reader:LoadPOFile(path, code)
            return reader:GetTranslatedString("STRINGS.MY_MOD_MATERIAL.LABEL", code)
        end
        local ok, value = GLOBAL.pcall(readlabel)
        if ok and type(value) == "string" and value ~= "" then
            labels.LABEL = value
        end
    end
    strings.MY_MOD_MATERIAL = labels

    local function display(inst)
        if strings.MY_MOD_MATERIAL == labels and inst.nameoverride == nil
            and inst.name == strings.NAMES.LOG and type(inst.name) == "string" then
            return inst.name .. " " .. labels.LABEL
        end
    end

    AddPrefabPostInit("log", function(inst)
        if inst.displaynamefn == nil and inst.nameoverride == nil
            and inst.name == strings.NAMES.LOG then
            inst.displaynamefn = display
        end
    end)
end

install()
```

**怎样看到结果。** 只有两个读取结果都为布尔 `true` 才安装，最终读到 `nil` 或类型不对就跳过。专服直接退出显示逻辑，托管主机兼有本地显示，不能把全部主模拟排除。木头工厂在远端也返回实例，游戏设名后派发按名回调。鼠标悬停时，若左键动作文本未被覆盖、目标有效且没有手持动作物等干扰，界面取目标 `GetDisplayName()`，再按条件补形容词或堆叠数。[专服判断](../../raw/current/scripts/mods.lua#L463-L473) [木头两端构造](../../raw/current/scripts/prefabs/log.lua#L6-L31) [登记](../../raw/current/scripts/modutil.lua#L592-L599) [缓存](../../raw/current/scripts/mainfunctions.lua#L139-L142) [设名与派发](../../raw/current/scripts/mainfunctions.lua#L387-L405) [默认名称](../../raw/current/scripts/entityscript.lua#L840-L844) [悬停取名](../../raw/current/scripts/widgets/hoverer.lua#L89-L97) [显示](../../raw/current/scripts/widgets/hoverer.lua#L122-L136)

**为什么不直接改 `STRINGS.NAMES.LOG`。** 这里只占一个独有子表和空闲的 `displaynamefn`。实例已有显示回调、名称覆盖或不同名称就跳过。之后若失去子表所有权或实例名称变化，示例回调返回空，基础名称逻辑仍可继续回退。回调里调用 `inst:GetDisplayName()` 会重新进入同一回调。这个入口也会影响同一进程内其他读取基础名称的代码，尤其是托管主机。[名称回退](../../raw/current/scripts/entityscript.lua#L687-L695) [显示名调用链](../../raw/current/scripts/entityscript.lua#L757-L766)

## 按需求扩展

### 排查明明关了却还在显示

先在入口核对读的是哪张表。入口包装器是 `GetModConfigData(key, get_local_config)`，已代传实际 `modname`。若在入口外直接调全局函数，签名为 `GetModConfigData(key, modname, get_local_config)`。更简单的是在入口取值，再把结果交给模块。[包装器](../../raw/current/scripts/modutil.lua#L329-L332) [全局实现](../../raw/current/scripts/modutil.lua#L34-L61)

| 所在位置 | 配置的实际去向 |
|---|---|
| 配置界面 | 顺序数组中每项要有名称、选项及非空默认值或已保存值。选中的是 `data`，应用时收集成 `saved`，按客户端模式选保存路径。非纯客户端模组的本地配置名加 `_CLIENT`。[选项数据](../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L156-L166) [改变选项](../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L106-L112) [收集](../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L211-L217) [应用](../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L241-L247) [保存](../../raw/current/scripts/modindex.lua#L864-L878) [命名](../../raw/current/scripts/modindex.lua#L86-L94) |
| 常规配置表 | 同名已保存项写入 `saved_server` 或 `saved_client`，也写 `saved`。默认读取优先前者，第二参传 `true` 时优先后者，然后各自回退到 `saved`、`default`。找不到同名条目时返回 `nil`；仅缺某一端的保存值仍会回退。两个用途分开设键，切勿用 `or true` 吞掉 `false`。[旧值合并](../../raw/current/scripts/modindex.lua#L761-L775) [读取顺序](../../raw/current/scripts/modutil.lua#L38-L61) |
| 托管主机与专服 | 非世界生成加载轮中，托管主机先加载服务器选项，把返回的数组直接存到临时字段，再加载本机选项。本例已声明非空配置数组，本机值会合并到同一张表。未临时启用时，主机默认按数组查找。若第一项的 `saved_server` 非 `nil`，它优先；若该字段为 `nil`、本机第一项成功合并为 `false` 且没有后续覆盖，`allowed` 就会读到 `saved` 中的 `false`，即使 `default` 为 `true` 也会跳过安装。[加载与原表返回](../../raw/current/scripts/modindex.lua#L812-L842) [存入临时字段](../../raw/current/scripts/modindex.lua#L981-L986) [共享字段](../../raw/current/scripts/modindex.lua#L761-L773) [读取优先级](../../raw/current/scripts/modutil.lua#L43-L55) 专服走服务器加载参数。覆盖配置按同名项改 `saved`，读取优先级仍按实际字段判断。[分端加载](../../raw/current/scripts/mods.lua#L463-L473) [选择表与形态](../../raw/current/scripts/modindex.lua#L779-L789) [应用覆盖](../../raw/current/scripts/mods.lua#L488) [覆盖字段](../../raw/current/scripts/modindex.lua#L460-L475) |
| 加入服务器的远端 | 服务器打包全员必装的已启用服务器模组时，会再请求加载服务器配置，按名称取 `saved` 或 `default`。此处不按 `client` 过滤，也不直接取 `saved_server`。加入流程临时启用必装模组，成功解析列表配置后存入临时表。临时启用且未请求本地配置时直接按键取值，缺键不再查条目的默认值。第二参 `true` 绕开这张映射。[打包](../../raw/current/scripts/mods.lua#L127-L150) [启用与解析](../../raw/current/scripts/networking.lua#L347-L363) [临时标志](../../raw/current/scripts/modindex.lua#L1023-L1029) [存表](../../raw/current/scripts/modindex.lua#L981-L989) [选择分支](../../raw/current/scripts/modindex.lua#L779-L789) [按键读取](../../raw/current/scripts/modutil.lua#L36-L44) |

若只要本地显示，把 `client_only_mod`、`all_clients_require_mod` 分别改为 `true`、`false`，删掉第一项及对应读取和判断，只保留本机偏好。若两项模组标志均为 `false`，不能指望加入者经上述必装分支启用代码。两项同时为真会触发互斥警告。[分类](../../raw/current/scripts/modindex.lua#L144-L161) [互斥检查](../../raw/current/scripts/modindex.lua#L684-L685) [必装标志](../../raw/current/scripts/mods.lua#L110-L124) 分组、数值配置见 [[reference/api/modinfo/configuration#配置项与分组标题|配置项与分组标题]]。

### 加另一门语言或排查整张词表被覆盖

- **探测语种。** 运行时用 `GLOBAL.LOC.GetLocaleCode()`，无对应语言对象时回退 `en`。简中 `zh` 和 `zhr` 在原版共用简中文件，繁中为 `zht`。Steam 客户端看本机配置，专服走默认服务器语言入口，不能拿服务器语言代替玩家语言。[当前语言选择](../../raw/current/scripts/languages/language.lua#L7-L25) [语言表](../../raw/current/scripts/languages/loc.lua#L15-L17) [代码回退](../../raw/current/scripts/languages/loc.lua#L82-L89)
- **隔离 PO。** 入口助手 `LoadPOFile(path, lang)` 直接调用共享的 `LanguageTranslator:LoadPOFile`。成功时整表赋给 `languages[lang]`，并更新 `defaultlang`。换个独有的语言码仍会改默认语言。本例用独立 `Translator()`，按键取出译文写入自己的 `STRINGS` 子表。增加语言时给相应语言码选择新文件，一种语言分多个文件时可逐文件新建读取器，显式汇总所需键。[助手](../../raw/current/scripts/modutil.lua#L836-L840) [独立实例](../../raw/current/scripts/translator.lua#L14-L19) [构造调用](../../raw/current/scripts/class.lua#L181-L194) [写入与默认语言](../../raw/current/scripts/translator.lua#L134-L137) [按键取译文](../../raw/current/scripts/translator.lua#L166-L179) [共享实例](../../raw/current/scripts/translator.lua#L228)
- **加载时机。** 主程序先初始化语言、载入字符串并翻译一次，加载模组后再翻译一次。递归翻译从 `STRINGS` 出发遍历已有叶子，匹配到非空译文才替换。即使使用独立读取器，也要避免与共享词表同键。本例在取名时才读 `labels.LABEL`。[启动](../../raw/current/scripts/main.lua#L193-L202) [再次翻译](../../raw/current/scripts/main.lua#L399-L402) [路径与替换](../../raw/current/scripts/translator.lua#L200-L224) 参见 [[reference/mechanisms/core/localization-fonts#从-po-到字符串叶子|从 PO 到字符串叶子]]。

## 边界与验证

- **测试组合。** 重载世界并让远端重连。先将双方开关都打开，对照简中、繁中和英文环境下单个干燥木头的悬停名称。再关闭一名远端玩家的本机显示，核对另一人不受影响。最后关世界开关，核对正确取得关闭值的各端都跳过安装。若结果分歧，检查各进程实际读值及类型，逐个分片核对。入口只读一次，不提供在线热更新。
- **托管回退。** 在托管测试世界中正常启用模组（`temp_enabled` 不为真），保持第二项开启，让房主本机第一项保存为 `false`。排除后续覆盖，分别核对服务器已保存第一项为 `true` 和服务器旧配置缺该项两种情况。前者应读到 `true`；后者在没有 `saved_server` 且本机值已合并时应读到 `false`。远端另查收到的临时映射，不能从房主的显示结果推断。
- **资源缺失。** PC 路径解析会搜索已登记的资产路径，找不到路径时可能先触发断言。示例在保护调用内加载和查询，文件缺失、读取出错或缺译文时保留英文后缀。可在测试副本移走 PO 后重启验证，原版名称应仍使用本机语言。[搜索与断言](../../raw/current/scripts/util.lua#L608-L643) [打开文件](../../raw/current/scripts/translator.lua#L67-L79)
- **停用与兼容。** 关闭其中一项并完整重载，或停用模组后重启。示例不注册常驻任务或事件。若自行增加热撤销，保留安装时的函数和子表引用，只在仍为同一对象时清理；后来的包装可能已捕获该回调，不能直接清掉对方的字段。参见 [[cookbook/postinit-and-mod-hooks#最小-demo|包装与撤销]]。

核验范围为 Steam buildid `26797476` 的配置界面、保存与分端取值、服务器配置打包和加入侧读取、PO 解析及木头显示名消费。未覆盖引擎传输、文件打包与多模组加载顺序的实测，未启动游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
