---
title: 角色与皮弗娄牛装扮、服装预设和起始物品珍宝
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 从衣柜、大厅和牛收藏面板追到预设读写、试穿与筛选，区分起始物品皮肤、旧装扮面板和查看目标的头像弹窗。
aliases: [服装预设, 起始物品珍宝, 皮弗娄牛装扮, DressupPanel, SkinPresetsPopup, BeefaloSkinPresetsPopup, DefaultSkinSelectionPopup, 皮肤亲和筛选]
tags: [mechanism, ui, data]
dst_build: "steam-buildid:27519578"
sources:
  - screens/redux/playersummaryscreen.lua
  - screens/redux/wardrobescreen.lua
  - screens/redux/lobbyscreen.lua
  - widgets/redux/loadoutselect.lua
  - screens/redux/skinpresetspopup.lua
  - screens/redux/beefaloskinpresetspopup.lua
  - playerprofile.lua
  - skinsutils.lua
  - constants.lua
  - languages/chinese_s.po
  - screens/redux/defaultskinselection.lua
  - characterutil.lua
  - mainfunctions.lua
  - networking.lua
  - prefabs/player_common.lua
  - prefabs/player_common_extensions.lua
  - screens/redux/collectionscreen.lua
  - widgets/redux/beefaloexplorerpanel.lua
  - widgets/skinspuppet_beefalo.lua
  - beefalo_clothing.lua
  - components/skinner_beefalo.lua
  - screens/redux/groomerpopupgridloadout.lua
  - widgets/redux/loadoutselect_beefalo.lua
  - skin_affinity_info.lua
  - skin_set_info.lua
  - widgets/redux/clothingexplorerpanel.lua
  - widgets/redux/filterbar.lua
  - widgets/redux/itemexplorer.lua
  - skinsfiltersutils.lua
  - screens/tradescreen.lua
  - widgets/itemselector.lua
  - screens/lobbyscreen.lua
  - widgets/dressuppanel.lua
  - widgets/redux/dressuppanel.lua
  - screens/multiplayermainscreen.lua
  - widgets/skinsandequipmentpuppet.lua
  - screens/playerhud.lua
  - widgets/dressupavatarpopup.lua
  - widgets/playeravatarpopup.lua
  - components/playercontroller.lua
  - components/playeravatardata.lua
  - screens/redux/wardrobepopupgridloadout.lua
  - screens/wardrobepopup.lua
reliability: verified
validation: source-reviewed
status: active
---

# 角色与皮弗娄牛装扮、服装预设和起始物品珍宝

## 快速判断

- **职责与适用**　从 [[reference/mechanisms/frontend/morgue-and-player-summary|物品收藏]] 点角色，经 `WardrobeScreen` 进入衣柜。恢复会话失败后的 Redux 大厅，切到 `LoadoutPanel` 时挂 `LoadoutSelect`。两处都能压入角色「服装预设」。[screens/redux/playersummaryscreen.lua:18](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L18) [screens/redux/playersummaryscreen.lua:266](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L266-L268) [screens/redux/wardrobescreen.lua:8](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L8) [screens/redux/wardrobescreen.lua:14](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L14-L21) [screens/redux/wardrobescreen.lua:237](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L237-L239) [mainfunctions.lua:2079](../../../../raw/current/scripts/mainfunctions.lua#L2079-L2086) [screens/redux/lobbyscreen.lua:485](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L485-L498) [screens/redux/lobbyscreen.lua:660](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L660) [screens/redux/lobbyscreen.lua:8](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L8) [screens/redux/lobbyscreen.lua:229](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L229-L237) [widgets/redux/loadoutselect.lua:7](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L7-L8) [widgets/redux/loadoutselect.lua:416](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L416-L420) [languages/chinese_s.po:446170](../../../../raw/current/scripts/languages/chinese_s.po#L446170-L446172)
- **优先使用**　改试穿看 `preview_skins`，改当前搭配看 `selected_skins`，改某个存储槽看 `skin_presets[character][i]`。载入按钮把预设交回原界面，保存按钮才写该槽。[screens/redux/wardrobescreen.lua:318](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L318-L338) [screens/redux/skinpresetspopup.lua:180](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L180-L187) [playerprofile.lua:254](../../../../raw/current/scripts/playerprofile.lua#L254-L267)
- **重要副作用**　「起始物品珍宝」按物品记录最近皮肤，返回时也会处理变更。角色、牛的预设弹窗用 `_Cancel` 返回时都只请求弹栈。[languages/chinese_s.po:435835](../../../../raw/current/scripts/languages/chinese_s.po#L435835-L435837) [screens/redux/defaultskinselection.lua:23](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L23-L30) [screens/redux/defaultskinselection.lua:230](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L230-L237) [screens/redux/skinpresetspopup.lua:201](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L201-L203) [screens/redux/beefaloskinpresetspopup.lua:195](../../../../raw/current/scripts/screens/redux/beefaloskinpresetspopup.lua#L195-L197)
- **修改边界**　游戏中检查带 `dressable` 标签的目标走 HUD 头像弹窗。实际给目标换装的网格与提交见 [[reference/mechanisms/ui/wardrobe-loadouts|衣柜与目标换装的网格、预览和提交]]。[screens/playerhud.lua:721](../../../../raw/current/scripts/screens/playerhud.lua#L721-L729) [screens/redux/groomerpopupgridloadout.lua:64](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L64-L67)

## 关键接口

| 层次 | 读、写与校验 |
|---|---|
| `PlayerProfile:GetSkinPresetForCharacter(character, i)` | 两种预设窗构造时都按 `NUM_SKIN_PRESET_SLOTS` 读 25 个槽。取槽时按需建立表，返回浅拷贝或空表，读槽处的所有权校验被注释。写槽用 `SetSkinPresetForCharacter`，标脏、存浅拷贝并调 `Save`。[constants.lua:1910](../../../../raw/current/scripts/constants.lua#L1910) [screens/redux/skinpresetspopup.lua:7](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L7-L18) [screens/redux/beefaloskinpresetspopup.lua:7](../../../../raw/current/scripts/screens/redux/beefaloskinpresetspopup.lua#L7-L18) [playerprofile.lua:237](../../../../raw/current/scripts/playerprofile.lua#L237-L267) |
| `GetSkinsForCharacter` 和 `SetSkinsForCharacter` | 当前搭配用另一张 `character_skins` 表，读取可回迁旧字段，做本地校验后返回浅拷贝。设置时另行标脏、写入并调用保存。[playerprofile.lua:269](../../../../raw/current/scripts/playerprofile.lua#L269-L298) [playerprofile.lua:301](../../../../raw/current/scripts/playerprofile.lua#L301-L314) |
| `ValidateItemsLocal` 和 `ValidatePreviewItems` | 二者会直接删掉不符合条件的项。非 `base` 项要通过角色或牛服装有效性检查，默认占位项不算有效服装。本地选择额外查所有权，含 `base`。预览函数没有这一步，其形参 `filter` 在这份实现中未用于判断。[skinsutils.lua:1542](../../../../raw/current/scripts/skinsutils.lua#L1542-L1564) |
| `GetLastUsedSkinForItem(item)` 和 `SetLastUsedSkinForItem(item, skin)` | 共享 `most_recent_item_skins[item]`。设置函数修改表并调 `Save`，自身没有设 `dirty`。若调用时档案仍未标脏，`Save` 不进入 `SavePersistentString`。区分本次内存读回与下次启动仍保留。[playerprofile.lua:456](../../../../raw/current/scripts/playerprofile.lua#L456-L475) [playerprofile.lua:1606](../../../../raw/current/scripts/playerprofile.lua#L1606-L1613) |

## 关键流程

### 角色预设为何能试穿却没保存

1. 前端衣柜先装入搭配再构造各槽的 `ClothingExplorerPanel`。没有连接手柄时有预设按钮，控制分支中松开 `CONTROL_MENU_MISC_1` 也能打开。[screens/redux/wardrobescreen.lua:81](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L81-L116) [screens/redux/wardrobescreen.lua:448](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L448-L464)
2. 大厅面板的 `AllowSkins` 要求支持离线皮肤或网络处于在线模式。键鼠预设按钮还在未连接手柄、显示人偶且皮肤模式多于一种的分支内。松开 `CONTROL_SKIN_PRESETS` 的分支另查 `AllowSkins()` 和没有 `skilltree`，两条路径的条件不同。[widgets/redux/loadoutselect.lua:19](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L19-L32) [widgets/redux/loadoutselect.lua:200](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L200-L221) [widgets/redux/loadoutselect.lua:584](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L584-L600)
3. 预设窗默认聚焦滚动列表。行复用时先把当前索引写进 `item.i`，加载、保存按钮再用该索引。空槽也能显示默认图标，载入送给回调的是 `list_items[i]`。[screens/redux/skinpresetspopup.lua:95](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L95-L104) [screens/redux/skinpresetspopup.lua:114](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L114-L131) [screens/redux/skinpresetspopup.lua:173](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L173-L186)
4. 两个宿主都先补缺项，再分开复制和校验选择、预览，清除子面板旧选中状态后刷新。衣柜给缺失的 `base` 补角色默认键，大厅限制在 `DST_CHARACTERLIST` 中的角色。大厅刷新时按预览中剩余键找子屏，衣柜遍历子屏并清掉上次交互目标。[screens/redux/wardrobescreen.lua:241](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L241-L273) [screens/redux/wardrobescreen.lua:282](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L282-L293) [widgets/redux/loadoutselect.lua:428](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L428-L461) [widgets/redux/loadoutselect.lua:475](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L475-L486)
5. 点击未拥有的外观可以改预览，只有拥有且选中才把该键赋给当前选择。人偶显示试穿效果，菜单显示已选搭配。衣柜松开取消键进入 `_CloseScreen`，保存当前搭配再返回。想先还原可用 `CONTROL_MENU_START` 重读档案。[widgets/redux/loadoutselect.lua:488](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L488-L512) [screens/redux/wardrobescreen.lua:318](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L318-L338) [screens/redux/wardrobescreen.lua:448](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L448-L459) [screens/redux/wardrobescreen.lua:227](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L227-L235)
6. 大厅点下一步先取当前选择，角色未拥有时提示并返回。通过后随机角色另走抽取，非随机才调 `_SaveLoadout`，内部仍查 `AllowSkins`。等待全员模式另发大厅选择请求，普通分支调 `StartGame`。[screens/redux/lobbyscreen.lua:281](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L281-L295) [screens/redux/lobbyscreen.lua:304](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L304-L324) [widgets/redux/loadoutselect.lua:410](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L410-L414)

### 起始物品的候选、选择和实际发放

- **入口。** 大厅装扮控件检查潜在起始物品中是否有 `PREFAB_SKINS[item]` 且未设 `hide_item_skinner`。图标在上述键鼠按钮分支内，`CONTROL_MENU_MISC_4` 另查 `AllowSkins` 和该条件。游戏内角色衣柜构造同一控件时明确传 `true` 隐藏此入口。[widgets/redux/loadoutselect.lua:54](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L54) [widgets/redux/loadoutselect.lua:221](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L221-L225) [widgets/redux/loadoutselect.lua:295](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L295-L309) [widgets/redux/loadoutselect.lua:598](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L598-L601) [screens/redux/wardrobepopupgridloadout.lua:89](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L89-L90)
- **候选。** 弹窗和生成请求都用 `GetUniquePotentialCharacterStartingInventoryItems(character, true)`。模式表取不到时回退默认模式表，再按角色取物品，追加各季的额外和季节候选后去重。每个有皮肤表的物品建立旋转器数据。默认项之外的候选排除不可选项并检查所有权。[widgets/redux/loadoutselect.lua:422](../../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L422-L426) [screens/redux/defaultskinselection.lua:14](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L14) [characterutil.lua:128](../../../../raw/current/scripts/characterutil.lua#L128-L165) [screens/redux/defaultskinselection.lua:46](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L46-L62) [screens/redux/defaultskinselection.lua:164](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L164-L213)
- **返回。** 旋转器按物品键更新 `last_skin`，复用时从该值恢复选中项。`_Cancel` 比较原值，只为发生变化的行调用最近皮肤设置函数，然后弹屏。默认选项没有 `skin_item`，可借此清空记录。[screens/redux/defaultskinselection.lua:89](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L89-L97) [screens/redux/defaultskinselection.lua:115](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L115-L129) [screens/redux/defaultskinselection.lua:190](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L190-L195) [screens/redux/defaultskinselection.lua:230](../../../../raw/current/scripts/screens/redux/defaultskinselection.lua#L230-L237)
- **客户端。** 对恢复失败时传入 `OnUserPickedCharacter` 的大厅，`StartGame` 通过回调传角色与穿戴。淡出结束的 `doSpawn` 重新按最终角色取潜在物品，读档案组装 `starting_skins`，单独随 `SendSpawnRequestToServer` 提交。[screens/redux/lobbyscreen.lua:27](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L27-L36) [screens/redux/lobbyscreen.lua:436](../../../../raw/current/scripts/screens/redux/lobbyscreen.lua#L436-L441) [mainfunctions.lua:2041](../../../../raw/current/scripts/mainfunctions.lua#L2041-L2054) [mainfunctions.lua:2073](../../../../raw/current/scripts/mainfunctions.lua#L2073-L2077)
- **服务端。** `SpawnNewPlayerOnServerFromSim` 找到玩家且有 `OnNewSpawn` 时转交起始皮肤。通用玩家先发起始清单，首次生成才按当季和世界天数条件追加物品。`GivePlayerStartingItems` 在物品列表非空、有库存且槽数大于零时按物品名取皮肤传给 `SpawnPrefab`。零槽分支直接生成未传皮肤的物品，尝试装备可装备者并清理未留下的物品。[networking.lua:249](../../../../raw/current/scripts/networking.lua#L249-L264) [prefabs/player_common.lua:2941](../../../../raw/current/scripts/prefabs/player_common.lua#L2941) [prefabs/player_common.lua:1480](../../../../raw/current/scripts/prefabs/player_common.lua#L1480-L1491) [prefabs/player_common_extensions.lua:863](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L889)

### 皮弗娄牛预设怎样送到人偶

1. 从总览的皮肤菜单打开 `CollectionScreen`，其「皮弗娄牛」子面板以 `beefalo` 为角色键，把人偶挂到 `puppet_root`。允许皮肤时读取当前搭配，预览传入 `beefalo_build`，目标实例传 `nil`。[screens/redux/playersummaryscreen.lua:1](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L1) [screens/redux/playersummaryscreen.lua:474](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L474-L476) [screens/redux/collectionscreen.lua:6](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L6) [screens/redux/collectionscreen.lua:58](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L58-L62) [screens/redux/collectionscreen.lua:116](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L116) [languages/chinese_s.po:427880](../../../../raw/current/scripts/languages/chinese_s.po#L427880-L427882) [widgets/redux/beefaloexplorerpanel.lua:3](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L3-L5) [widgets/redux/beefaloexplorerpanel.lua:17](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L17-L31) [widgets/redux/beefaloexplorerpanel.lua:89](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L89-L110)
2. 牛预设窗的保存先浅拷贝并执行 `ValidateItemsLocal`，角色窗直接交出选择表。牛窗加载同样先调用回调再弹屏。收藏面板回调把传入表设为选择、刷新人偶，再尝试点击当前栏中匹配的项目，找不到时可能回退到默认项。[screens/redux/beefaloskinpresetspopup.lua:172](../../../../raw/current/scripts/screens/redux/beefaloskinpresetspopup.lua#L172-L180) [screens/redux/skinpresetspopup.lua:184](../../../../raw/current/scripts/screens/redux/skinpresetspopup.lua#L184-L186) [widgets/redux/beefaloexplorerpanel.lua:72](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L72-L76) [widgets/redux/beefaloexplorerpanel.lua:208](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L208-L215) [widgets/redux/beefaloexplorerpanel.lua:140](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L140-L157)
3. `ApplySkinSet` 自身只换表和预览。若点击进入 `OnClickedItem` 且未受 `ignorethisclick` 抑制，`_SelectSkin` 还会改当前槽并走 `SaveLoadout`。显示面板时刷新筛选先临时抑制点击，再尝试重选。[widgets/redux/beefaloexplorerpanel.lua:159](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L159-L181) [widgets/redux/beefaloexplorerpanel.lua:102](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L102-L105)
4. `BEEFALO_CLOTHING` 提供槽类型和替换符号，选择器按头、角、身体、脚、尾选类别。人偶 `SetSkins` 调 `SetBeefaloSkinsOnAnim`，未传关联 GUID 时清旧替换，恢复待隐藏符号，再按服饰表覆盖或隐藏。只有传入有效目标且其皮肤构建名非空，才另查目标的脸部符号。[constants.lua:506](../../../../raw/current/scripts/constants.lua#L506) [beefalo_clothing.lua:3](../../../../raw/current/scripts/beefalo_clothing.lua#L3-L12) [widgets/redux/beefaloexplorerpanel.lua:197](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L197-L205) [widgets/skinspuppet_beefalo.lua:8](../../../../raw/current/scripts/widgets/skinspuppet_beefalo.lua#L8-L18) [widgets/skinspuppet_beefalo.lua:68](../../../../raw/current/scripts/widgets/skinspuppet_beefalo.lua#L68-L88) [components/skinner_beefalo.lua:48](../../../../raw/current/scripts/components/skinner_beefalo.lua#L48-L85)
5. 游戏内梳妆界面把目标交给 `LoadoutSelect_beefalo`，回调走 `ApplySkinPresets`。在同一表上先做本地和预览校验，再复制预览并按 `YOTB_event_check` 筛选实际选择。非活动期该检查直接放行，活动期匹配到服装才读玩家套装解锁标志，未匹配也不会进入选择表。[screens/redux/groomerpopupgridloadout.lua:5](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L5) [screens/redux/groomerpopupgridloadout.lua:66](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L66) [widgets/redux/loadoutselect_beefalo.lua:22](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L22-L30) [widgets/redux/loadoutselect_beefalo.lua:187](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L187-L193) [widgets/redux/loadoutselect_beefalo.lua:220](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L220-L241) [widgets/redux/loadoutselect_beefalo.lua:387](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L387-L402)

## 典型接入

### 排查同一皮肤在衣柜、套装和交易中结果不同

| 需求 | 检查位置 |
|---|---|
| 衣柜的角色亲和筛选 | `skin_affinity_info` 按角色列物品键。`GetAffinityFilterForHero` 放行默认皮肤，其余查角色表。`ignore_hero` 会换成空过滤器。面板显示时恢复过滤条状态，启用的过滤函数需全部通过，选择器用物品键调用。[skin_affinity_info.lua:12](../../../../raw/current/scripts/skin_affinity_info.lua#L12-L19) [skinsutils.lua:33](../../../../raw/current/scripts/skinsutils.lua#L33) [skinsutils.lua:1360](../../../../raw/current/scripts/skinsutils.lua#L1360-L1369) [widgets/redux/clothingexplorerpanel.lua:29](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L29-L43) [widgets/redux/clothingexplorerpanel.lua:66](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L66-L69) [widgets/redux/filterbar.lua:46](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L46-L59) [widgets/redux/filterbar.lua:65](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L65-L76) [widgets/redux/filterbar.lua:317](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L317-L328) [widgets/redux/itemexplorer.lua:585](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L585-L595) |
| 拆解是否破坏套装 | `skin_set_info` 用奖励键映射到若干输入组合。`IsItemInCollection` 可匹配奖励或输入项。任一组合的输入都具备即满足奖励条件。`WillUnravelBreakEnsemble` 对原本满足的状态模拟少一件并重查。`ItemExplorer` 在受限角色分支之后检查此条件，成立时提示确认。[skin_set_info.lua:3](../../../../raw/current/scripts/skin_set_info.lua#L3-L10) [skinsutils.lua:1251](../../../../raw/current/scripts/skinsutils.lua#L1251-L1266) [skinsutils.lua:1276](../../../../raw/current/scripts/skinsutils.lua#L1276-L1304) [widgets/redux/itemexplorer.lua:463](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L463-L471) [widgets/redux/itemexplorer.lua:483](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L483-L494) |
| 交易选择器是否列出 | 总览能转到交易屏。交易屏载入 `skinsfiltersutils`，将配方筛选组传给 `ItemSelector:UpdateData`。`ApplyFilters` 逐项检查，组内条件同时满足、组间任一匹配，还要求可交易且 ID 非临时。执行到 `none` 时直接返回 `CopySkinsList`，跳过常规插入判断。选择器随后按 ID 剔除已选项。[screens/redux/playersummaryscreen.lua:12](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L12) [screens/redux/playersummaryscreen.lua:316](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L316) [screens/tradescreen.lua:24](../../../../raw/current/scripts/screens/tradescreen.lua#L24) [screens/tradescreen.lua:234](../../../../raw/current/scripts/screens/tradescreen.lua#L234) [screens/tradescreen.lua:1010](../../../../raw/current/scripts/screens/tradescreen.lua#L1010-L1018) [widgets/itemselector.lua:61](../../../../raw/current/scripts/widgets/itemselector.lua#L61-L74) [skinsfiltersutils.lua:68](../../../../raw/current/scripts/skinsfiltersutils.lua#L68-L97) [skinsfiltersutils.lua:99](../../../../raw/current/scripts/skinsfiltersutils.lua#L99-L123) [skinsutils.lua:1226](../../../../raw/current/scripts/skinsutils.lua#L1226-L1237) |

## 常见陷阱与限制

- **改了 `DressupPanel` 却没影响大厅。** 旧大厅及旧衣柜弹窗导入无 Redux 前缀的面板。切角色时若有 `dressup_frame` 就先更新旋转器再更新人偶。旧衣柜关闭还调 `OnClose` 记收藏时间戳。Redux 同名面板也有这些方法，但对本快照 Lua 搜索字面模块路径和 `DressupPanel` 构造点未见其直接挂载。[screens/lobbyscreen.lua:12](../../../../raw/current/scripts/screens/lobbyscreen.lua#L12) [screens/lobbyscreen.lua:181](../../../../raw/current/scripts/screens/lobbyscreen.lua#L181) [screens/wardrobepopup.lua:5](../../../../raw/current/scripts/screens/wardrobepopup.lua#L5) [screens/wardrobepopup.lua:44](../../../../raw/current/scripts/screens/wardrobepopup.lua#L44-L45) [screens/wardrobepopup.lua:135](../../../../raw/current/scripts/screens/wardrobepopup.lua#L135-L147) [widgets/dressuppanel.lua:939](../../../../raw/current/scripts/widgets/dressuppanel.lua#L939-L948) [widgets/dressuppanel.lua:1046](../../../../raw/current/scripts/widgets/dressuppanel.lua#L1046-L1049) [widgets/redux/dressuppanel.lua:872](../../../../raw/current/scripts/widgets/redux/dressuppanel.lua#L872-L881) [widgets/redux/dressuppanel.lua:979](../../../../raw/current/scripts/widgets/redux/dressuppanel.lua#L979-L982)
- **菜单背景人偶和装扮预览不同。** 旧多人菜单在 `fg.character_root` 下建 `SkinsAndEquipmentPuppet` 并启动动画，显示时刷新人偶，隐藏时取消各自的淡变任务并隐藏。其 `InitSkins` 从玩家数据读基础和服装，焦点变化控制姓名显隐。[screens/multiplayermainscreen.lua:37](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L37) [screens/multiplayermainscreen.lua:215](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L215-L220) [screens/multiplayermainscreen.lua:392](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L392-L399) [screens/multiplayermainscreen.lua:434](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L434-L456) [widgets/skinsandequipmentpuppet.lua:69](../../../../raw/current/scripts/widgets/skinsandequipmentpuppet.lua#L69-L91) [widgets/skinsandequipmentpuppet.lua:132](../../../../raw/current/scripts/widgets/skinsandequipmentpuppet.lua#L132-L157)
- **查看目标时头像弹窗自动关了。** `LOOKAT` 取得 `playeravatardata` 后带上目标。HUD 在打开分支检查 `dressable`，把 `DressupAvatarPopup` 挂在 `controls.right_root` 并启动更新。基类会检查控制、HUD 显隐和目标距离，子类在基类更新后再检查 `started`、目标与计时，重读数据或在无数据时关闭。[components/playercontroller.lua:2396](../../../../raw/current/scripts/components/playercontroller.lua#L2396-L2402) [screens/playerhud.lua:721](../../../../raw/current/scripts/screens/playerhud.lua#L721-L727) [widgets/playeravatarpopup.lua:56](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L56-L62) [widgets/playeravatarpopup.lua:271](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L271-L282) [widgets/playeravatarpopup.lua:302](../../../../raw/current/scripts/widgets/playeravatarpopup.lua#L302-L311) [widgets/dressupavatarpopup.lua:3](../../../../raw/current/scripts/widgets/dressupavatarpopup.lua#L3-L7) [widgets/dressupavatarpopup.lua:85](../../../../raw/current/scripts/widgets/dressupavatarpopup.lua#L85-L95) [widgets/dressupavatarpopup.lua:120](../../../../raw/current/scripts/widgets/dressupavatarpopup.lua#L120-L131) [components/playeravatardata.lua:103](../../../../raw/current/scripts/components/playeravatardata.lua#L103-L124)
- **关闭和销毁要分开查。** 头像弹窗 `Close` 停更新并滑出，结束回调请求 HUD 移除。`RemoveDressupWidget` 在引用仍存在时才 `Kill`。若通过 `TogglePlayerInfoPopup` 关已有弹窗，调用 `Close` 后立刻置空引用，不能假定延迟回调仍能拿到原控件。[widgets/dressupavatarpopup.lua:100](../../../../raw/current/scripts/widgets/dressupavatarpopup.lua#L100-L107) [screens/playerhud.lua:442](../../../../raw/current/scripts/screens/playerhud.lua#L442-L456)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的装扮宿主、预设读写、起始皮肤两端 Lua、筛选消费者和头像关闭路径。
- 未运行游戏，未验证引擎内部传输、账号权益、交易结果、实际档案写盘或动画资源。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
