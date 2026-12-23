---
title: AddModCharacter 注册可选角色
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 按玩家 Prefab 键登记模组角色，客户端据名单显示选角项，区分普通生存出生校验与全员就绪模式的大厅提交。
aliases: [AddModCharacter, 注册模组角色, 角色加入选角界面, 自定义角色无法选择, MODCHARACTERLIST, MODCHARACTERMODES]
tags: [modding, ui, server-client]
dst_build: "steam-buildid:27519578"
sources: [characterutil.lua, components/skinner.lua, components/worldcharacterselectlobby.lua, constants.lua, dlcsupport.lua, entityscript.lua, gamelogic.lua, gamemodes.lua, languages/chinese_s.po, mainfunctions.lua, modindex.lua, mods.lua, modutil.lua, networking.lua, screens/consolescreen.lua, screens/playerstatusscreen.lua, screens/redux/lobbyscreen.lua, screens/redux/serverslotscreen.lua, screens/servercreationscreen.lua, skinsutils.lua, stringutil.lua, util.lua, widgets/eventannouncer.lua, widgets/playerbadge.lua, widgets/redux/characterbutton.lua, widgets/redux/characterselect.lua, widgets/redux/loadoutselect.lua, widgets/redux/serversaveslot.lua, widgets/redux/templates.lua, widgets/skinspuppet.lua, "widgets/redux/characterdetailswidget.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddModCharacter 注册可选角色

## 快速判断

- 在 `modmain.lua` 顶层直接调用 `AddModCharacter`，传入与已提供的玩家 Prefab 一致的注册键。联机时两端各自登记。客户端名单供大厅构建角色格，服务端名单供出生参数校验。熔炉、暴食另有出生前的大厅提交。[注入](../../../../raw/current/scripts/modutil.lua#L655-L658) [运行入口](../../../../raw/current/scripts/mods.lua#L539-L545) [角色格](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L30-L49) [出生校验](../../../../raw/current/scripts/networking.lua#L194-L229) [大厅提交](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L324) [模式配置](../../../../raw/current/scripts/gamemodes.lua#L95) [暴食配置](../../../../raw/current/scripts/gamemodes.lua#L128-L133)
- 每次调用都会追加名单条目。同名重复登记时，已有性别组保留，`modes` 表项仍按同名更新。一个角色在同一进程登记一次即可。[登记](../../../../raw/current/scripts/modutil.lua#L64-L90)
- 调用只写角色名单、性别组和预览模式。玩家 Prefab 及美术资源需由模组另外提供。原版角色的固有能力与技能树从 [[index/reference/prefabs/player-characters-index|玩家角色本体]] 查阅。[登记范围](../../../../raw/current/scripts/modutil.lua#L73-L90)

## 关键接口

| 参数或返回 | 约束与消费位置 |
|---|---|
| `AddModCharacter(name, gender, modes)` | `name` 为玩家 Prefab 的字符串键，原样存入 `MODCHARACTERLIST`，选角与出生都按这个键查询。使用与 Prefab 完全一致的键和大小写。公开包装无显式返回值。[包装](../../../../raw/current/scripts/modutil.lua#L655-L658) [登记](../../../../raw/current/scripts/modutil.lua#L73-L90) [出生名单](../../../../raw/current/scripts/networking.lua#L194-L204) |
| `gender` | 性别字符串分组，传 `FEMALE`、`MALE`、`ROBOT`、`NEUTRAL` 或 `PLURAL`。实现先检查该名是否已在任何组中，再将新值转大写。新名字省略时打印警告并归 `NEUTRAL`。其他字符串会建同名分组，`GetGenderStrings` 能读回组名。例如死亡公告按组名查文本，缺对应键时走 `DEFAULT`。[预置组](../../../../raw/current/scripts/constants.lua#L616-L648) [写入与警告](../../../../raw/current/scripts/modutil.lua#L64-L89) [查询](../../../../raw/current/scripts/stringutil.lua#L51-L58) [死亡公告](../../../../raw/current/scripts/widgets/eventannouncer.lua#L174-L190) |
| `modes` | 可省略。传以模式表为值的表时，装扮界面用默认的 `normal_skin` 加上这些模式重建预览列表。每项读取 `type`、`anim_bank`、`idle_anim`、`play_emotes`、`scale` 和 `offset`。用 `pairs` 遍历，勿依赖追加项的顺序。`type` 用于预览模型的外观查表及皮肤类型，动画库、待机动画和表情也由模型消费。`scale` 相对默认缩放，`offset` 作为两轴位置偏移。省略此参数会清掉该角色先前的模式表项。[登记](../../../../raw/current/scripts/modutil.lua#L89) [读取](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L81-L111) [换预览](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L311-L319) [模型消费](../../../../raw/current/scripts/widgets/skinspuppet.lua#L317-L348) [默认模式](../../../../raw/current/scripts/skinsutils.lua#L1968-L1971) |

## 关键流程

1. **加载模组。** 游戏常规加载先跑 `modworldgenmain.lua`，再在同一个模组环境执行 `modmain.lua`。实际生成世界时，API 注入器会在 `AddModCharacter` 之前返回，并跳过 `modmain.lua`。前端部分加载另走 `modservercreationmain.lua` 和 `modworldgenmain.lua`，不会执行这里的 `modmain.lua` 登记。调用应放在运行时入口，也可从该处用 [[reference/api/loading/modimport|modimport]] 导入。[世界生成挡板](../../../../raw/current/scripts/modutil.lua#L430-L438) [API 注入](../../../../raw/current/scripts/modutil.lua#L655-L658) [常规和实际生成入口](../../../../raw/current/scripts/mods.lua#L539-L545) [前端局部加载](../../../../raw/current/scripts/mods.lua#L374-L406)
2. **显示选项。** `GetActiveCharacterList()` 拼接原版和模组名单，`GetSelectableCharacterList()` 进一步移除无缝替换专用角色。Redux 大厅用后者，再减 `MODCHARACTEREXCEPTIONS_DST`。没有离线皮肤支持且处于离线模式时，受限角色还会被滤掉。资料图鉴的 `CharacterDetailsPanel` 改用仅遍历原版名单的 `GetFEVisibleCharacterList()`，因此在图鉴找不到普通模组角色是正常结果。[名单](../../../../raw/current/scripts/dlcsupport.lua#L101-L122) [大厅接线](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L180-L190) [格子过滤和图鉴分支](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L30-L49)
   - 角色资源也读取本端名单。PS4 在前端重置阶段把当时的 `GetActiveCharacterList()` 传给 `LoadPrefabs`。其他平台在 `PopulateWorld` 重取当前名单，加载新增角色并卸下名单中已移除的角色。晚于对应读取点的登记仅改表，要让加载消费新名单，需重新走对应加载流程。格子出现但模型缺失时，先核对登记时点与本端角色资源。[平台开关](../../../../raw/current/scripts/gamelogic.lua#L37) [前端预载](../../../../raw/current/scripts/gamelogic.lua#L1126-L1154) [运行时更新](../../../../raw/current/scripts/gamelogic.lua#L400-L429) [登记写入](../../../../raw/current/scripts/modutil.lua#L73-L90)
3. **确认并提交角色。** 点角色进入装扮页。显示装扮页时可提示未拥有，点「开始」或「选择」时以 `IsCharacterOwned` 校验，未拥有会弹出提示并中止提交。默认皮肤键 `<角色键>_none` 无皮肤资料时按未受限的默认皮肤处理。普通生存的 `random` 从可选、已拥有且未列入例外的角色中抽取。普通生存提交时，`StartGame` 调用 `OnUserPickedCharacter`，后者通过 `TheNet:SendSpawnRequestToServer` 发出生请求。[点击角色](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L172-L178) [装扮页入口](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L230-L247) [确认与随机](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L281-L324) [默认皮肤资料](../../../../raw/current/scripts/skinsutils.lua#L620-L629) [所有权与后缀](../../../../raw/current/scripts/skinsutils.lua#L1469-L1499) [开始回调](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L27-L36) [出生请求](../../../../raw/current/scripts/mainfunctions.lua#L2073-L2087)
   - 熔炉、暴食等 `lobbywaitforallplayers` 模式在「选择」时先发 `SendLobbyCharacterRequestToServer`，选随机时送 `"random"`。Lua 服务端收到大厅事件后检查是否仍可选角及客户端记录，合格便把请求中的角色、主体皮肤和服装参数交给 `TheNet:SetLobbyCharacter`。这段大厅提交的 Lua 分支没有出生名单校验。倒计时归零后，客户端仍调用 `StartGame` 发出生请求。引擎如何处理大厅选择和衔接出生校验待核，不能据普通生存的回退规则预测活动大厅的选择结果。就绪与倒计时见 [[reference/components/worldcharacterselectlobby#关键接口|大厅倒计时门禁]]。[大厅请求](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L313-L324) [事件入口](../../../../raw/current/scripts/networking.lua#L297-L299) [服务端大厅处理](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L187-L201) [事件订阅](../../../../raw/current/scripts/components/worldcharacterselectlobby.lua#L281-L286) [倒计时结束](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L515-L523)
4. **校验出生参数并安排落点。** `ValidateSpawnPrefabRequest` 分别查询扣除例外的原版名单和服务端 `MODCHARACTERLIST`。请求键属于 `SEAMLESSSWAP_CHARACTERLIST`（如 `wonkey`）且调用未允许无缝换体时，两类资格才同时清除。仅命中模组名单且未被该门禁剔除的键会保留，主体皮肤返回 `nil`，四槽服装各自校验。两类资格均未通过才回退到可用原版列表第一项，可用列表为空则取原版名单第一项。普通生存的可读证据到客户端出生请求、服务端函数定义和落地回调为止。本版游戏 Lua 中未找到 `ValidateSpawnPrefabRequest` 与 `SpawnNewPlayerOnServerFromSim` 的调用点。后者从 `Ents[player_guid]` 取已有实体并交 `playerspawner` 安排落点。[无缝换体名单](../../../../raw/current/scripts/constants.lua#L467-L471) [校验与回退](../../../../raw/current/scripts/networking.lua#L194-L246) [落地回调](../../../../raw/current/scripts/networking.lua#L249-L271)

## 典型接入

### 让已有玩家 Prefab 出现在大厅并确认实际出生

在已经提供可出生的玩家 Prefab、可用的角色动画和肖像资源的模组中，把下面这段加入模组根的 `modmain.lua` 顶层。将 `dstwiki_example_player` 替换成实际且唯一的玩家 Prefab 键。用于联机时按 [[reference/api/modinfo/fields#运行端与用户配置|modinfo 运行端字段]] 让双方加载同一个模组，使用 `client_only_mod = false` 与 `all_clients_require_mod = true`。[模组环境](../../../../raw/current/scripts/mods.lua#L263-L292) [字段互斥](../../../../raw/current/scripts/modindex.lua#L684-L685) [服务端版本检查](../../../../raw/current/scripts/mods.lua#L897-L905)

```lua
local character = "dstwiki_example_player"
local strings = GLOBAL.STRINGS

strings.NAMES[string.upper(character)] = "示例角色"
strings.CHARACTER_TITLES[character] = "示例称号"
strings.CHARACTER_DESCRIPTIONS[character] = "用于核验大厅登记的角色。"
strings.CHARACTER_QUOTES[character] = "准备好了。"

AddModCharacter(character, "NEUTRAL")
```

- **核对可见表现。** 运行时实体初始化名称读大写 `STRINGS.NAMES` 键。大厅传给选角网格的共享详情控件在 `SetPortrait` 时用原键查称号与描述，装扮页用原键查台词，其中普通生存描述走 `CHARACTER_DESCRIPTIONS`。大厅把大标题作为图片加载，优先读当前语言的 `images/names_gold<语言后缀>_<角色键>.xml`，找不到时回退 `images/names_<角色键>.xml`，两者缺失时隐藏该图片。普通无皮肤角色的肖像读取 `bigportraits/<角色键>.xml` 中的 `<角色键>.tex`，头像格使用角色动画外观。三围展示读对应的 `TUNING` 数值或显示未知，其值由角色数据决定。[实体名称](../../../../raw/current/scripts/entityscript.lua#L840-L844) [挂载](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L180-L190) [获焦](../../../../raw/current/scripts/widgets/redux/characterselect.lua#L55-L62) [大厅详情](../../../../raw/current/scripts/widgets/redux/characterdetailswidget.lua#L54-L78) [描述分支](../../../../raw/current/scripts/stringutil.lua#L416-L430) [肖像与名称图片](../../../../raw/current/scripts/characterutil.lua#L31-L64) [头像格](../../../../raw/current/scripts/widgets/redux/characterbutton.lua#L40-L67) [台词](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L565-L581) [三围展示](../../../../raw/current/scripts/widgets/redux/templates.lua#L2123-L2130)
- **核对其他玩家视角。** 在对方客户端的玩家状态页查看角色徽章。该页把网络列表的角色键交给 `PlayerBadge`，普通玩家的非空模组键若未在本端登记，徽章回退为 `avatar_mod.tex`。列表玩家名另读客户端记录的 `name`。看到通用徽章先查对方实际加载的模组版本和 `modmain.lua` 是否执行该键的登记，再查角色动画资源。`all_clients_require_mod` 参与客户端临时启用和服务端版本核对，版本匹配后仍须核实具体登记。服务端已出生、对方状态页能识别角色徽章和对方世界能渲染实体，是三个观察点。[状态页接线](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L622-L637) [玩家名](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L227-L229) [徽章识别和动画](../../../../raw/current/scripts/widgets/playerbadge.lua#L62-L113) [静态头像选择](../../../../raw/current/scripts/widgets/playerbadge.lua#L166-L168) [通用头像](../../../../raw/current/scripts/widgets/playerbadge.lua#L189-L198) [客户端启用](../../../../raw/current/scripts/networking.lua#L347-L355) [服务端版本核对](../../../../raw/current/scripts/mods.lua#L893-L912)
- **核对出生。** 用新玩家身份进入启用该模组的普通生存测试世界，使游戏打开选角大厅。选中对应条目，进入装扮页后点击开始。出生后在玩家客户端打开控制台。有远程执行权限的管理员客户端在游戏中默认显示 `Remote`（远程），单按并松开 `Ctrl` 切到 `Local`（本地）。普通非管理员玩家的 PC 客户端没有模式标签时，命令在本端执行。此时输入 `print(ThePlayer.prefab)`，预期输出所填的角色键。格子完全没有时先查客户端的 `modmain.lua` 是否加载及登记键是否正确。能选中但最后落地成原版角色时，先查服务端名单与所请求的角色键。撤回测试时移除此段并重新加载，另用新玩家身份验证，不借用已保存的选角结果。[新选角入口](../../../../raw/current/scripts/mainfunctions.lua#L2079-L2087) [确认与开始](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L281-L324) [服务端回退](../../../../raw/current/scripts/networking.lua#L194-L230) [控制台默认模式](../../../../raw/current/scripts/screens/consolescreen.lua#L26-L34) [标签与权限](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L86) [切换和执行](../../../../raw/current/scripts/screens/consolescreen.lua#L149-L175) [标签译名](../../../../raw/current/scripts/languages/chinese_s.po#L428215-L428222)

## 常见陷阱与限制

- `GetActiveCharacterList()` 会把重复登记保留下来。即便第二次调用打印性别重复警告，选角名单仍可能出现重复项。另一个边界是芜猴 `wonkey`，它属于无缝替换专用名单，普通选角会排除它，服务端也另设门禁。角色的游戏内换体见 [[reference/prefabs/wonkey#猴咒何时换体|芜猴的猴咒换体]]。[名单写入](../../../../raw/current/scripts/modutil.lua#L73-L89) [名单拼接及排除](../../../../raw/current/scripts/dlcsupport.lua#L101-L108) [拼接与过滤实现](../../../../raw/current/scripts/util.lua#L336-L356) [芜猴名单](../../../../raw/current/scripts/constants.lua#L467-L471) [服务端分支](../../../../raw/current/scripts/networking.lua#L194-L205)
- **出生后主体皮肤和预览不同。** `modes` 只供装扮页切换预览。在 `ValidateSpawnPrefabRequest` 中仅命中模组名单时，请求中的 `skin_base` 不会进入原版皮肤校验，主体字段保持 `nil`。出生回调以 `normal_skin` 重绘，缺少该模式的 build 时回退到角色 Prefab 键，排查主体外观先确认角色的默认 build。`body`、`hand`、`legs`、`feet` 仍各自检查拥有权和服装登记，回调再用 `SetClothing` 处理通过的服装。具体符号适配与重绘见 [[reference/components/skinner#关键流程|skinner 重绘流程]]。[预览切换](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L200-L205) [主体与服装校验](../../../../raw/current/scripts/networking.lua#L207-L246) [出生设置](../../../../raw/current/scripts/networking.lua#L249-L259) [普通模式回退](../../../../raw/current/scripts/components/skinner.lua#L459-L483) [主体数据](../../../../raw/current/scripts/components/skinner.lua#L577-L592) [服装设置](../../../../raw/current/scripts/components/skinner.lua#L646-L650)
- **旧档槽位显示通用头像。** 前端首次解析槽位头像时，若非原版的保存角色键已在本端 `MODCHARACTERLIST`，读取 `images/saveslot_portraits/<角色键>.xml` 内的 `<角色键>.tex`。本端未登记时，非空键走通用 `mod.tex`，空键走 `unknown.tex`。这是槽位界面的画像回退，原存档角色键是否能恢复成玩家实体须另查。[Redux 槽位头像缓存](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L199-L223) [纹理读取](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L66-L73) [旧版界面同类分支](../../../../raw/current/scripts/screens/servercreationscreen.lua#L784-L802)

## 验证记录

- 2026-12-03，Steam buildid 26797476。源码核对登记、资源加载时点、大厅及出生提交、Lua 校验与落地、皮肤和服装、客户端徽章与存档槽显示，以及控制台本地执行。
- 引擎侧大厅转出生的调用关系、玩家实体的创建和旧档恢复、实际资源加载与渲染、跨分片迁移仍待核验。
- 游戏运行未执行。接入示例的预期结果基于所列源码与文中前提。
- 2026-12-20，Steam build 27519578：按本轮 Update 报告与预检稿合入（正文修订与引用文件迁移；ui-28、ui-29）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/characters/index|角色 API]]。
