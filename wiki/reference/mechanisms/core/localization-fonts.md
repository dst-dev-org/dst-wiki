---
title: 翻译、字体加载与加载画面提示
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 沿启动顺序定位 PO 覆盖、预译语言名、字体资源和回退表，排查加载提示未出现或权重未变化的原因。
aliases: [LanguageTranslator, TranslateStringTable, STRINGS.PRETRANSLATED, AddFontAssets, LoadFonts, AddLoadingTip, 加载提示权重]
tags: [mechanism, data, ui, modding]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - mainfunctions.lua
  - translator.lua
  - screens/redux/optionsscreen.lua
  - loadingtipsdata.lua
  - languages/language.lua
  - languages/loc.lua
  - strings.lua
  - createstringspo.lua
  - strings_pretranslated.lua
  - fonts.lua
  - prefabs/global.lua
  - fonthelper.lua
  - widgets/redux/loadingwidget.lua
  - screens/chatinputscreen.lua
  - mods.lua
  - modutil.lua
  - constants.lua
  - util.lua
reliability: verified
validation: source-reviewed
status: active
---

# 翻译、字体加载与加载画面提示


## 快速判断

- 职责与适用：在主程序启动路径中，查文字内容看语言选择与 `STRINGS` 的两次翻译，查缺字看字体别名与引擎回退设置。[main.lua:193-204](../../../../raw/current/scripts/main.lua#L193-L204) [main.lua:399-402](../../../../raw/current/scripts/main.lua#L399-L402) [mainfunctions.lua:1332-1342](../../../../raw/current/scripts/mainfunctions.lua#L1332-L1342)
- 优先使用：查不到译文先核对完整键路径和当前语言码。语言菜单的选项名称另查按语言 ID 组织的预译表。[translator.lua:200-224](../../../../raw/current/scripts/translator.lua#L200-L224) [screens/redux/optionsscreen.lua:1258-1259](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1258-L1259)
- 重要副作用：成功加载 PO 会替换对应语言的词典并改默认语言，应用翻译又会原地覆盖表中命中的叶子。此前缓存的字符串值不会随这一赋值重算。[translator.lua:136-137](../../../../raw/current/scripts/translator.lua#L136-L137) [translator.lua:214-215](../../../../raw/current/scripts/translator.lua#L214-L215)
- 修改边界：加载提示的候选键、类别权重在数据对象构造时生成，文本在抽取时再查。应在目标客户端构造该对象前登记新键。[main.lua:438-440](../../../../raw/current/scripts/main.lua#L438-L440) [loadingtipsdata.lua:3-8](../../../../raw/current/scripts/loadingtipsdata.lua#L3-L8) [loadingtipsdata.lua:199-225](../../../../raw/current/scripts/loadingtipsdata.lua#L199-L225)

## 关键流程

### 主程序怎样选择语言

1. 最小加载 `Profile`，取得 `LOC` 后进入 `languages/language`。专用服务器用 `TheNet:GetDefaultServerLanguage()` 按语言码查，非专用的 Rail 分支固定选 `CHINESE_S_RAIL`，其余 Console／Steam 分支读 `Profile:GetLanguageID()`。结果写进 `LOC.CurrentLocale`。[main.lua:193-197](../../../../raw/current/scripts/main.lua#L193-L197) [languages/language.lua:7-25](../../../../raw/current/scripts/languages/language.lua#L7-L25) [languages/loc.lua:33-48](../../../../raw/current/scripts/languages/loc.lua#L33-L48)
2. 语言 ID 可匹配 `id` 或 `alt_id`，无参数的 `GetLocale()` 直接读当前值。`zh` 和 `zhr` 都指向简中 PO，`zht` 指向繁中。`GetStringFile` 将对应文件名拼到平台路径上。[languages/loc.lua:15-17](../../../../raw/current/scripts/languages/loc.lua#L15-L17) [languages/loc.lua:21-28](../../../../raw/current/scripts/languages/loc.lua#L21-L28) [languages/loc.lua:68-79](../../../../raw/current/scripts/languages/loc.lua#L68-L79) [languages/loc.lua:103-110](../../../../raw/current/scripts/languages/loc.lua#L103-L110)
3. `USE_LONGEST_LOCS` 在这里为假，当前 locale 非空且 `GetStringFile` 拼出路径字符串时才调用 `LoadPOFile`。不会在这条默认分支遍历全部语言取最长文本。[languages/language.lua:1-5](../../../../raw/current/scripts/languages/language.lua#L1-L5) [languages/language.lua:27-40](../../../../raw/current/scripts/languages/language.lua#L27-L40)
4. 加载 `strings` 后先翻译一次，供后续启动脚本使用。`ModSafeStartup` 在 `ModManager:LoadMods()` 返回后再翻译一次，随后加载全局 Prefab 文件。是否经过模组索引回调取决于 `MODS_ENABLED`。[main.lua:197-205](../../../../raw/current/scripts/main.lua#L197-L205) [main.lua:389-409](../../../../raw/current/scripts/main.lua#L389-L409) [main.lua:523-530](../../../../raw/current/scripts/main.lua#L523-L530)

### 从 PO 到字符串叶子

| 环节 | 查什么 | 实际效果 |
|---|---|---|
| `Translator:LoadPOFile(fname, lang)` | 先调用 `resolvefilepath`。缓存未命中且搜索无结果时会在打开文件前触发断言。主机平台未强制搜索时直接用传入路径。取得路径后，只有 `io.open` 未返回句柄才打印文件未找到并提前返回。[translator.lua:11-12](../../../../raw/current/scripts/translator.lua#L11-L12) [translator.lua:67-72](../../../../raw/current/scripts/translator.lua#L67-L72) [util.lua:587-591](../../../../raw/current/scripts/util.lua#L587-L591) [util.lua:608-627](../../../../raw/current/scripts/util.lua#L608-L627) [util.lua:638-644](../../../../raw/current/scripts/util.lua#L638-L644) 解析器先按旧式 `#:` 引用取键，识别 `POT Version: 2.0` 或 `X-Generator: Poedit` 标记后按 `msgctxt` 取键。 | 读取 `msgstr`，处理续行与转义后写入局部表，最后整体赋给 `languages[lang]` 并更新 `defaultlang`。同码再次成功加载会替换上次词典。[translator.lua:79-91](../../../../raw/current/scripts/translator.lua#L79-L91) [translator.lua:94-118](../../../../raw/current/scripts/translator.lua#L94-L118) [translator.lua:124-137](../../../../raw/current/scripts/translator.lua#L124-L137) [translator.lua:153-159](../../../../raw/current/scripts/translator.lua#L153-L159) |
| `GetTranslatedString(strid, lang)` | 省略语言时取默认语言。 | 找不到词典或键时返回 `nil`，不会自动遍历其他语言。[translator.lua:166-179](../../../../raw/current/scripts/translator.lua#L166-L179) |
| `TranslateStringTable(tbl)` | 从固定前缀 `STRINGS` 开始，对传入表已有的键逐层拼接路径。 | 只用非空译文替换非表值，不凭 PO 新建缺失的路径。直接传子表会少掉父路径。[translator.lua:200-224](../../../../raw/current/scripts/translator.lua#L200-L224) |

例如加载提示 `STRINGS.UI.LOADING_SCREEN_SURVIVAL_TIPS.TIP_DIRT_PILE`，应按完整路径匹配译文。缺译会保留当前值。角色台词也在 `STRINGS` 下，其取词回退规则另见 [[reference/mechanisms/core/character-speech|角色台词表结构与加载边界]]。[strings.lua:9515](../../../../raw/current/scripts/strings.lua#L9515) [strings.lua:11500-11503](../../../../raw/current/scripts/strings.lua#L11500-L11503) [strings.lua:16423-16425](../../../../raw/current/scripts/strings.lua#L16423-L16425)

### 预译语言名何时进入菜单

主程序设 `POT_GENERATION = false`。`strings` 用严格等于 `false` 的判断加载 `strings_pretranslated`，生成 POT 的脚本则设为真。预译模块自带本地语言编号表，写入 `STRINGS.PRETRANSLATED`，主机平台还会改写西班牙语选项名。[main.lua:75](../../../../raw/current/scripts/main.lua#L75) [createstringspo.lua:24](../../../../raw/current/scripts/createstringspo.lua#L24) [strings.lua:19697-19698](../../../../raw/current/scripts/strings.lua#L19697-L19698) [strings_pretranslated.lua:4-8](../../../../raw/current/scripts/strings_pretranslated.lua#L4-L8) [strings_pretranslated.lua:27-36](../../../../raw/current/scripts/strings_pretranslated.lua#L27-L36) [strings_pretranslated.lua:47-48](../../../../raw/current/scripts/strings_pretranslated.lua#L47-L48) [strings_pretranslated.lua:120-121](../../../../raw/current/scripts/strings_pretranslated.lua#L120-L121)

选项界面以 `lang_id` 读 `LANGUAGES` 并设按钮文本，点击时先改 `self.working.lang_id` 和选中状态。菜单循环从 `LOC.GetLanguages` 取 ID 建按钮。排查缺项还要看平台标志，不能仅凭存在 PO 判定菜单可选。[screens/redux/optionsscreen.lua:1341-1344](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1341-L1344) [screens/redux/optionsscreen.lua:1258-1268](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1258-L1268) [languages/loc.lua:51-65](../../../../raw/current/scripts/languages/loc.lua#L51-L65)

### 字体从文件名到别名

1. `main` 在加载模组前引入 `fonts`。该模块定义字体别名，并在建 `FONTS` 表时读 `LanguageTranslator.defaultlang`。文件名加后缀的名单中只列 `jp`。这不是日语已开放的依据，当前 `localizations` 中日语行被注释，写的还是 `ja`。[main.lua:243](../../../../raw/current/scripts/main.lua#L243) [fonts.lua:2-22](../../../../raw/current/scripts/fonts.lua#L2-L22) [fonts.lua:35-46](../../../../raw/current/scripts/fonts.lua#L35-L46) [languages/loc.lua:15-18](../../../../raw/current/scripts/languages/loc.lua#L15-L18)
2. 注册资源时，`prefabs/global` 自行遍历 `FONTS` 把每个 `filename` 作为 `FONT` 资产插入，交给 `global`。`AddFontAssets(asset_table, font_table)` 有同类插入逻辑，只处理文件名。全快照 Lua 按 `fonthelper`、`AddFontAssets` 检索只命中定义，未找到这条启动链调用它的证据。[prefabs/global.lua:601-603](../../../../raw/current/scripts/prefabs/global.lua#L601-L603) [prefabs/global.lua:659](../../../../raw/current/scripts/prefabs/global.lua#L659) [fonthelper.lua:1-3](../../../../raw/current/scripts/fonthelper.lua#L1-L3)
3. `RUN_GLOBAL_INIT` 成立才在此调用 `GlobalInit`。加载全局与活动 Prefab 后进入 `LoadFonts`，先逐项把文件、别名、`disable_color` 交给 `TheSim:LoadFont`，再按条目设置 fallback 与 `adjustadvance`。资源声明和别名加载是两个步骤。[main.lua:454-455](../../../../raw/current/scripts/main.lua#L454-L455) [mainfunctions.lua:1478-1482](../../../../raw/current/scripts/mainfunctions.lua#L1478-L1482) [mainfunctions.lua:1332-1342](../../../../raw/current/scripts/mainfunctions.lua#L1332-L1342)
4. 普通与描边回退表都将控制器、Emoji 字体列在前面，后面分别列普通或描边后备字体。加载提示控件用 `CHATFONT_OUTLINE`，其记录选描边回退表。聊天输入框用的则是 `TALKINGFONT`。[fonts.lua:24-31](../../../../raw/current/scripts/fonts.lua#L24-L31) [fonts.lua:50-61](../../../../raw/current/scripts/fonts.lua#L50-L61) [fonts.lua:64-72](../../../../raw/current/scripts/fonts.lua#L64-L72) [fonts.lua:85-91](../../../../raw/current/scripts/fonts.lua#L85-L91) [widgets/redux/loadingwidget.lua:124](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L124) [screens/chatinputscreen.lua:234](../../../../raw/current/scripts/screens/chatinputscreen.lua#L234)

## 典型接入

### 增加一条生存提示

- 在显示该界面的客户端模组 `modmain.lua` 加载期，向 `AddLoadingTip` 提供 `GLOBAL.STRINGS.UI.LOADING_SCREEN_SURVIVAL_TIPS`、独有 ID 和文字。沿用已有类别图标时不需另设图标。模组环境提供 `GLOBAL` 并注入辅助函数，世界生成环境在安装此函数前已返回。[mods.lua:289](../../../../raw/current/scripts/mods.lua#L289) [mods.lua:317](../../../../raw/current/scripts/mods.lua#L317) [mods.lua:539-545](../../../../raw/current/scripts/mods.lua#L539-L545) [modutil.lua:436-437](../../../../raw/current/scripts/modutil.lua#L436-L437) [modutil.lua:975-987](../../../../raw/current/scripts/modutil.lua#L975-L987) [strings.lua:11500-11504](../../../../raw/current/scripts/strings.lua#L11500-L11504) [constants.lua:2828-2834](../../../../raw/current/scripts/constants.lua#L2828-L2834)
- `AddLoadingTip` 直接按 ID 写表，同名会覆盖。`RemoveLoadingTip` 清该键及同 ID 的控制映射，不还原原值。两个函数都不重算已构造对象的权重。[modutil.lua:975-996](../../../../raw/current/scripts/modutil.lua#L975-L996)
- `TheLoadingTips` 为空才构造并调用 `Load`。构造时控制类合并通用与对应平台集合，生存、背景故事及其他类别分别生成键权重。`PickLoadingTip` 在 `NONE` 下返回空，`LORE_ONLY` 排除控制和生存，`TIPS_ONLY` 排除故事与加载图说明。没有对应皮肤说明或普通类别为空时还要删相应候选。[main.lua:438-440](../../../../raw/current/scripts/main.lua#L438-L440) [loadingtipsdata.lua:73-105](../../../../raw/current/scripts/loadingtipsdata.lua#L73-L105) [loadingtipsdata.lua:169-199](../../../../raw/current/scripts/loadingtipsdata.lua#L169-L199)
- 按权重先抽类别再取提示键，加载图说明用加载图键。`PickLoadingTip` 确定键后，生存类和背景故事类分别直读 `STRINGS.UI.LOADING_SCREEN_SURVIVAL_TIPS` 和 `STRINGS.UI.LOADING_SCREEN_LORE_TIPS`，加载图说明直读 `STRINGS.SKIN_DESCRIPTIONS`。新增生存提示要抽中生存类及该提示的 ID 才会取用。控制和其他类走 `GenerateControlTipText`，无映射时原样返回，有映射时替换按键，非主机平台缺绑定会尝试控制器 ID 0 或退到绑键提示。[util.lua:733-743](../../../../raw/current/scripts/util.lua#L733-L743) [loadingtipsdata.lua:199-228](../../../../raw/current/scripts/loadingtipsdata.lua#L199-L228) [loadingtipsdata.lua:133-166](../../../../raw/current/scripts/loadingtipsdata.lua#L133-L166)
- `LoadingWidget:SetEnabled` 从未启用切到启用、文本和图标控件都存在且非特殊背景时，才在此尝试抽取。拿到数据后设置文字和图标，再登记展示。[widgets/redux/loadingwidget.lua:183-199](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L183-L199)

## 常见陷阱与限制

- **同一提示展示后权重未变。** 构造时展示记录为空，`1 / (已有次数 + 1)` 此时给普通候选的初始权重是 1。随后 `Load` 读出并清理记录，`RegisterShownLoadingTip` 递增次数并将 `shownloadingtips` 存到 `loadingtips`，这两条路径均未重建候选权重。[loadingtipsdata.lua:3-8](../../../../raw/current/scripts/loadingtipsdata.lua#L3-L8) [loadingtipsdata.lua:18-35](../../../../raw/current/scripts/loadingtipsdata.lua#L18-L35) [loadingtipsdata.lua:43-52](../../../../raw/current/scripts/loadingtipsdata.lua#L43-L52) [loadingtipsdata.lua:108-116](../../../../raw/current/scripts/loadingtipsdata.lua#L108-L116) [loadingtipsdata.lua:231-241](../../../../raw/current/scripts/loadingtipsdata.lua#L231-L241)
- **按游玩次数估算类别概率会算错。** `CalculateCategoryWeights` 算了 `ratio` 却没用于结果。结束权重存在时实际取 `起始值 + (结束值 - 起始值) / 100`，缺失则沿用起始值。原版 `OTHER` 两端都是 0，仅加文字不会给这类增加权重。[loadingtipsdata.lua:1](../../../../raw/current/scripts/loadingtipsdata.lua#L1) [loadingtipsdata.lua:57-70](../../../../raw/current/scripts/loadingtipsdata.lua#L57-L70) [constants.lua:2837-2852](../../../../raw/current/scripts/constants.lua#L2837-L2852)
- **切换语言后旧译文可能残留。** `LOC.SwapLanguage` 找到目标 locale 时才调用 `LoadPOFile`。若路径断言中断调用，后续翻译不会执行。若只是 `io.open` 未返回句柄，函数提前返回且默认语言未变，调用方仍会翻译当前表。这里没有先恢复原始英文表，也未在此重建 `FONTS`。专服的 `RefreshServerLocale` 另行改当前 locale，无匹配时打印不支持切回英语的提示。[translator.lua:70-72](../../../../raw/current/scripts/translator.lua#L70-L72) [translator.lua:134-137](../../../../raw/current/scripts/translator.lua#L134-L137) [languages/loc.lua:118-123](../../../../raw/current/scripts/languages/loc.lua#L118-L123) [languages/loc.lua:134-143](../../../../raw/current/scripts/languages/loc.lua#L134-L143) [translator.lua:214-215](../../../../raw/current/scripts/translator.lua#L214-L215)

## 验证记录

- 2026-12-12，Steam buildid 26797476。核对主程序选语、译文覆盖、菜单标签、字体资产与加载入口、提示登记、抽取和计数保存。
- 未验证引擎实际字形覆盖、字体包内容、所有平台语言切换或存储成功率。
- 未运行游戏。

聊天输入框如何生成和写回候选见 [[reference/mechanisms/core/chat-text|聊天文本过滤、词预测、补全与 Emoji]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
