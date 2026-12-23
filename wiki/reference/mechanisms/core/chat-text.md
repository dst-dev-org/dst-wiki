---
title: 聊天文本过滤、词预测、补全与 Emoji
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分服务器名称隐藏与聊天本地过滤，追踪聊天输入框如何生成、接受和提交 Emoji 或斜杠候选。
aliases: [ProfanityFilter, ApplyLocalWordFilter, WordPredictor, TextCompleter, Emoji, 聊天自动补全, 服务器名称过滤]
tags: [mechanism, ui, data, network]
dst_build: "steam-buildid:27519578"
sources:
  - screens/playerhud.lua
  - screens/chatinputscreen.lua
  - widgets/textedit.lua
  - widgets/wordpredictionwidget.lua
  - util.lua
  - serverpreferences.lua
  - util/profanityfilter.lua
  - util/wordpredictor.lua
  - util/emoji.lua
  - mainfunctions.lua
  - main.lua
  - gamelogic.lua
  - wordfilter.lua
  - screens/redux/serverlistingscreen.lua
  - playerprofile.lua
  - networking.lua
  - constants.lua
  - chathistory.lua
  - components/talker.lua
  - emoji_items.lua
  - usercommands.lua
  - widgets/redux/chatsidebar.lua
  - util/textcompleter.lua
reliability: verified
validation: source-reviewed
status: active
---

# 聊天文本过滤、词预测、补全与 Emoji


## 快速判断

- 职责与适用：在玩家 HUD 打开聊天页后，先分清输入框候选、发送的内容和接收端显示的文本。下文按常规 `TextEdit` 路径说明按键，Steam Deck 使用另一实现。[widgets/textedit.lua:2-3](../../../../raw/current/scripts/widgets/textedit.lua#L2-L3) 斜杠与 Emoji 快捷入口分别预填 `/` 和 `:`。[screens/playerhud.lua:1569-1583](../../../../raw/current/scripts/screens/playerhud.lua#L1569-L1583) [screens/chatinputscreen.lua:162-173](../../../../raw/current/scripts/screens/chatinputscreen.lua#L162-L173)
- 优先使用：调聊天补全查 `TextEdit` 挂载的 `WordPredictionWidget` 及其 `WordPredictor`。调聊天显示查 `ApplyLocalWordFilter`，服务器列表的隐藏标志另查 `ServerPreferences`。[widgets/textedit.lua:638-654](../../../../raw/current/scripts/widgets/textedit.lua#L638-L654) [widgets/wordpredictionwidget.lua:28-32](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L28-L32) [util.lua:1726-1734](../../../../raw/current/scripts/util.lua#L1726-L1734) [serverpreferences.lua:80-86](../../../../raw/current/scripts/serverpreferences.lua#L80-L86)
- 重要副作用：向 `ProfanityFilter` 加新词典会原地解码 `loose_match`。预测器接纳词典也会在传入对象上补默认后缀和显示函数。[util/profanityfilter.lua:18-22](../../../../raw/current/scripts/util/profanityfilter.lua#L18-L22) [util/wordpredictor.lua:12-15](../../../../raw/current/scripts/util/wordpredictor.lua#L12-L15)
- 修改边界：候选图标仅参与显示，选词写回的是输入名加后缀。出现候选不能证明消息已经发出或被服务端接受。[util/emoji.lua:26-34](../../../../raw/current/scripts/util/emoji.lua#L26-L34) [util/wordpredictor.lua:103-123](../../../../raw/current/scripts/util/wordpredictor.lua#L103-L123) [screens/chatinputscreen.lua:182-193](../../../../raw/current/scripts/screens/chatinputscreen.lua#L182-L193)

## 关键流程

### 服务器名称为什么被隐藏

1. `Start` 引入 `gamelogic`，后者加载过滤类，再用同名全局变量保存实例，调用 `AddDictionary("default", …)` 注册默认数据。`wordfilter` 返回 `exact_match` 哈希键集合和 `loose_match` 编码字符串数组。[mainfunctions.lua:1440-1448](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) [gamelogic.lua:4](../../../../raw/current/scripts/gamelogic.lua#L4) [gamelogic.lua:1266](../../../../raw/current/scripts/gamelogic.lua#L1266) [gamelogic.lua:1277](../../../../raw/current/scripts/gamelogic.lua#L1277) [wordfilter.lua:2-4](../../../../raw/current/scripts/wordfilter.lua#L2-L4) [wordfilter.lua:213-214](../../../../raw/current/scripts/wordfilter.lua#L213-L214)
2. 字典名非 `nil`、非空串且未登记时，逐项调用 `TheSim:DecodeKleiData` 后存表。重名不会覆盖，`RemoveDictionary` 只删除该名映射。[util/profanityfilter.lua:18-27](../../../../raw/current/scripts/util/profanityfilter.lua#L18-L27)
3. `HasProfanity` 对空串或 `nil` 返回假。其余先小写、按空白拆词取 `smallhash`，逐词查精确集合，再对整段小写输入做普通子串匹配。任一命中即返回真，函数本身不返回替换文本。[util/profanityfilter.lua:31-50](../../../../raw/current/scripts/util/profanityfilter.lua#L31-L50) [util/profanityfilter.lua:55-68](../../../../raw/current/scripts/util/profanityfilter.lua#L55-L68) [util.lua:73-77](../../../../raw/current/scripts/util.lua#L73-L77)
4. 列表刷新单行时调用 `UpdateProfanityFilteredServer`。有服务器数据、名称过滤开关启用、该 ID 尚无临时记录且名称或描述命中时，记录值为 `not server.owner`。`IsNameAndDescriptionHidden` 还读持久化的 `hidename`，所以临时记录为假仍可能隐藏。[screens/redux/serverlistingscreen.lua:1159-1164](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1159-L1164) [playerprofile.lua:1071-1077](../../../../raw/current/scripts/playerprofile.lua#L1071-L1077) [serverpreferences.lua:119-131](../../../../raw/current/scripts/serverpreferences.lua#L119-L131) [serverpreferences.lua:80-86](../../../../raw/current/scripts/serverpreferences.lua#L80-L86)
5. 列表行还会对原名称调用本地过滤，最终按隐藏标志选择隐藏占位或过滤后的名字。详情区对名称和描述分别调用本地过滤，描述还受详情是否载入、内容是否为空影响。[screens/redux/serverlistingscreen.lua:1217-1219](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1217-L1219) [screens/redux/serverlistingscreen.lua:737-755](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L737-L755)

### 普通聊天何时调用本地过滤

- 收到 `Networking_Say` 回调时，非空值的消息若 `utf8len()` 超过 `MAX_CHAT_INPUT_LENGTH` 会提前返回。实体有 `talker` 且不是表情动作时会尝试头顶发言，`mime` 用空串。消息存在时，另把消息传给聊天历史。[networking.lua:53-66](../../../../raw/current/scripts/networking.lua#L53-L66) [constants.lua:2354](../../../../raw/current/scripts/constants.lua#L2354)
- `ChatHistory:OnSay` 在 `self.join_server` 为真时直接返回。主程序的 `JOIN_SERVER` 重置分支会设置这个标志。[main.lua:495-497](../../../../raw/current/scripts/main.lua#L495-L497) [chathistory.lua:16-17](../../../../raw/current/scripts/chathistory.lua#L16-L17) 普通消息可进入历史，低语还要求发送实体、HUD 存在，并有目标指示或在距离范围内。通过后，消息或表情动作均携带 `TEXT_FILTER_CTX_CHAT`。`AddToHistory` 生成消息时，发送方用户 ID 和上下文都非 `nil` 才对正文调用 `ApplyLocalWordFilter`。[chathistory.lua:61-74](../../../../raw/current/scripts/chathistory.lua#L61-L74) [chathistory.lua:136-139](../../../../raw/current/scripts/chathistory.lua#L136-L139) [chathistory.lua:94-98](../../../../raw/current/scripts/chathistory.lua#L94-L98) [chathistory.lua:111](../../../../raw/current/scripts/chathistory.lua#L111)
- 该包装函数只在上下文不是 `TEXT_FILTER_CTX_GAME`，且聊天过滤启用或 `TheSim:IsSteamChinaClient()` 为真时，才调用引擎同名方法。返回值为空串会保留空串，返回 `nil` 或 `false` 才回用原文。这里读的是聊天开关，传入服务器名称上下文也沿用这个判断。[util.lua:1726-1734](../../../../raw/current/scripts/util.lua#L1726-L1734) [playerprofile.lua:1088-1094](../../../../raw/current/scripts/playerprofile.lua#L1088-L1094)
- 头顶文字有自己的显示步骤。`talker` 有显示控件时把缺省或未知上下文转为游戏文本上下文，将过滤后的结果写入控件。`ontalkfn` 收到的是该步过滤前的 `display_message`。[components/talker.lua:202-215](../../../../raw/current/scripts/components/talker.lua#L202-L215)

## 关键接口

### 谁把词典接到输入框

`ChatInputScreen` 构造时执行 `DoInit`，将 `TextEdit` 加为子控件，激活时聚焦并进入编辑。它按 `Profile:GetChatAutocompleteMode()` 启用预测，再依次提交 Emoji 和表情动作词典。新输入框在 `disabled` 模式不建预测控件，没有该控件时后续加词典无效。配置未提供模式时默认 `enter_tab`。[screens/chatinputscreen.lua:18-29](../../../../raw/current/scripts/screens/chatinputscreen.lua#L18-L29) [screens/chatinputscreen.lua:234](../../../../raw/current/scripts/screens/chatinputscreen.lua#L234) [screens/chatinputscreen.lua:262-264](../../../../raw/current/scripts/screens/chatinputscreen.lua#L262-L264) [playerprofile.lua:1405-1410](../../../../raw/current/scripts/playerprofile.lua#L1405-L1410) [widgets/textedit.lua:638-654](../../../../raw/current/scripts/widgets/textedit.lua#L638-L654)

| 来源 | 构造与门槛 | 输入与显示 |
|---|---|---|
| Emoji | 导出函数按本地用户 ID 取词。在世界存在、ID 非 `nil` 且为主模拟时优先走 `CheckClientOwnership`，否则与本机 ID 相等才走 `CheckOwnership`。遍历 `EMOJI_ITEMS`，仅纳入检查通过的 `input_name`。[util/emoji.lua:5-23](../../../../raw/current/scripts/util/emoji.lua#L5-L23) [util/emoji.lua:26-38](../../../../raw/current/scripts/util/emoji.lua#L26-L38) | 分隔符和后缀都是冒号，显示函数拼接 `data.utf8_str`、空格和包围输入名的冒号。字段实例见 [emoji_items.lua:5-16](../../../../raw/current/scripts/emoji_items.lua#L5-L16)。 |
| 表情动作 | 遍历原版和模组的命令表，要求 `command.emote` 为真且无 `hasaccessfn` 或回调通过，收录 `command.name`。[usercommands.lua:682-698](../../../../raw/current/scripts/usercommands.lua#L682-L698) | 分隔符为斜杠，显示斜杠加命令名，未设的后缀由预测器补空串。[usercommands.lua:700-705](../../../../raw/current/scripts/usercommands.lua#L700-L705) [util/wordpredictor.lua:12-15](../../../../raw/current/scripts/util/wordpredictor.lua#L12-L15) |

### 如何找词和写回

1. 文本输入通过验证并交给引擎后，仍在编辑且有预测控件才在该处刷新。控件将当前字符串和编辑光标交给预测器。[widgets/textedit.lua:261-272](../../../../raw/current/scripts/widgets/textedit.lua#L261-L272) [widgets/wordpredictionwidget.lua:224-231](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L224-L231)
2. 搜索终点取从光标位置找到的首个双引号之前，否则是文本末尾。向前扫描分隔符，按词典加入顺序测试。默认要求分隔符后到终点的子串至少有 2 字节。两个默认单字符分隔符在开头或前一字符不是 ASCII 字母数字时可通过前置检查。[util/wordpredictor.lua:18-47](../../../../raw/current/scripts/util/wordpredictor.lua#L18-L47)
3. 对 `words` 做区分大小写的普通子串查找。无后缀且唯一候选完全等于输入时清掉该候选。找到有效候选组后，先按命中位置升序，再按词排序。[util/wordpredictor.lua:47-87](../../../../raw/current/scripts/util/wordpredictor.lua#L47-L87)
4. 模式包含 `enter` 时，有预测可在确认控件松开时采用。模式包含 `tab` 时，非粘贴的制表符输入可被候选控件消费。取消控制松开可收起候选。[widgets/textedit.lua:413-416](../../../../raw/current/scripts/widgets/textedit.lua#L413-L416) [widgets/textedit.lua:248-250](../../../../raw/current/scripts/widgets/textedit.lua#L248-L250) [widgets/wordpredictionwidget.lua:41-42](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L41-L42) [widgets/wordpredictionwidget.lua:176-207](../../../../raw/current/scripts/widgets/wordpredictionwidget.lua#L176-L207)
5. `Apply` 将候选下标限制在列表内，保留到分隔符为止的原文，再接词和后缀，计算新光标，处理余串并清空预测状态。`TextEdit` 在有返回文本时写入文本与光标并收起候选。[util/wordpredictor.lua:103-129](../../../../raw/current/scripts/util/wordpredictor.lua#L103-L129) [widgets/textedit.lua:658-669](../../../../raw/current/scripts/widgets/textedit.lua#L658-L669)

## 典型接入

### 能看到 Emoji，为什么编辑框还是冒号文本

以 `emoji_abigail` 为例，拥有该项且成功选中时，预测显示函数可在候选前加图形，实际写回的是 `:abigail:`。排查候选缺失先查构造词典时的所有权与输入名。若候选存在但图形缺失，再核对 [[reference/mechanisms/core/localization-fonts|字体加载和回退表]]。[emoji_items.lua:5-16](../../../../raw/current/scripts/emoji_items.lua#L5-L16) [util/emoji.lua:17-33](../../../../raw/current/scripts/util/emoji.lua#L17-L33) [util/wordpredictor.lua:107-110](../../../../raw/current/scripts/util/wordpredictor.lua#L107-L110) [util/wordpredictor.lua:132-137](../../../../raw/current/scripts/util/wordpredictor.lua#L132-L137)

提交输入另走 `OnTextEntered`。它取消旧任务，安排零延迟任务执行 `Run` 后关闭页面，页面转为非活动时会取消仍待执行的任务。`Run` 去除两端空白、忽略空输入，首字符为斜杠时把余串交给命令处理，普通聊天才按 `utf8len()` 不超过 150 的条件调用 `TheNet:Say`，并传低语标志。[screens/chatinputscreen.lua:247-252](../../../../raw/current/scripts/screens/chatinputscreen.lua#L247-L252) [screens/chatinputscreen.lua:182-193](../../../../raw/current/scripts/screens/chatinputscreen.lua#L182-L193) [screens/chatinputscreen.lua:40-46](../../../../raw/current/scripts/screens/chatinputscreen.lua#L40-L46) [screens/chatinputscreen.lua:162-173](../../../../raw/current/scripts/screens/chatinputscreen.lua#L162-L173) [constants.lua:2354](../../../../raw/current/scripts/constants.lua#L2354)

## 常见陷阱与限制

- **不同输入框的词典和提交动作不通用。** `ChatSidebar` 构造时经 `BuildSidebar`、`BuildChatWindow` 建立输入框。[widgets/redux/chatsidebar.lua:15-31](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L15-L31) [widgets/redux/chatsidebar.lua:117-120](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L117-L120) 它在 `MakeTextEntryBox` 中传入 Emoji 词典，提交回调对修剪后的非空且未超长文本调用 `TheNet:Say`，这里没有聊天页的斜杠分流。[widgets/redux/chatsidebar.lua:62-68](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L62-L68) [widgets/redux/chatsidebar.lua:77-90](../../../../raw/current/scripts/widgets/redux/chatsidebar.lua#L77-L90)
- **仅导入 `TextCompleter` 不会安装上述预测控件。** 全快照 Lua 按模块名、类名和 `SetSuggestionData`、`UpdateSuggestions`、`PerformCompletion` 检索，模块外仅见聊天页导入，未见构造接线。模块加载本身仍定义 `string.starts`。[screens/chatinputscreen.lua:2](../../../../raw/current/scripts/screens/chatinputscreen.lua#L2) [util/textcompleter.lua:314-315](../../../../raw/current/scripts/util/textcompleter.lua#L314-L315) [util/textcompleter.lua:420](../../../../raw/current/scripts/util/textcompleter.lua#L420)
- **两套补全器的参数不同。** `TextCompleter` 构造需要建议控件、编辑器、历史存储及 Lua 补全标志，登记 Tab 和上下键。`SetSuggestionData` 读取 `prefixes`、`words`、`delimiters` 并断言分隔符不命中其特殊字符表。更新时转小写、统一分隔符，在未闭合且匹配前缀等条件下找子串。Tab 松开时已有建议优先做替换及闭合处理，否则开启 Lua 补全才尝试对象或全局键的前缀匹配。[util/textcompleter.lua:13-30](../../../../raw/current/scripts/util/textcompleter.lua#L13-L30) [util/textcompleter.lua:74-91](../../../../raw/current/scripts/util/textcompleter.lua#L74-L91) [util/textcompleter.lua:210-250](../../../../raw/current/scripts/util/textcompleter.lua#L210-L250) [util/textcompleter.lua:257-265](../../../../raw/current/scripts/util/textcompleter.lua#L257-L265) [util/textcompleter.lua:111-126](../../../../raw/current/scripts/util/textcompleter.lua#L111-L126) [util/textcompleter.lua:172-204](../../../../raw/current/scripts/util/textcompleter.lua#L172-L204) [util/textcompleter.lua:391-417](../../../../raw/current/scripts/util/textcompleter.lua#L391-L417)

## 验证记录

- 2026-12-12，Steam buildid 26797476。核对名称隐藏、聊天显示过滤、词典构造、候选写回、提交分流及独立补全器的引用范围。
- 未核验引擎过滤词库、网络投递、Emoji 最终渲染、各平台输入法或所有历史消息导入路径。
- 未运行游戏。

头顶发言见 [[reference/components/talker|talker]]。原版角色取词见 [[reference/mechanisms/core/character-speech|角色台词表结构与加载边界]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
