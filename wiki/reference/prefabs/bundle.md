---
title: "打包纸与包裹（bundle）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "bundlewrap 与 giftwrap 经 bundle_container 临时容器打包。捆绑包装的皮肤传给捆绑物资，拆包按各物品的存档记录重建内容。同厂还有红包、种子包和隐士谢礼包裹。"
aliases: ["bundlewrap", "bundle", "giftwrap", "gift", "redpouch", "wetpouch", "yotc_seedpacket", "yotc_seedpacket_rare", "carnival_seedpacket", "hermit_bundle", "hermit_bundle_shells", "bundle_container", "construction_container", "construction_container_1x1", "construction_rebuild_container", "construction_repair_container", "redpouch_yot_catcoon", "redpouch_yotb", "redpouch_yotc", "redpouch_yotd", "redpouch_yoth", "redpouch_yoth_small", "redpouch_yotp", "redpouch_yotr", "捆绑包装", "捆绑物资", "礼物包装", "礼物", "红包", "起皱的包裹", "种子包", "高级种子包", "贝壳钟包", "一包谢意", "打包", "开包", "礼包", "包装纸皮肤", "鸦年华包装纸", "忧郁包装纸", "布包裹", "铁质收容舱", "神秘编织包裹", "bundle_cawnival", "bundle_gothic", "bundle_kitchen", "bundle_metal", "bundle_mystical", "bundle_vintage", "bundlewrap_cawnival", "bundlewrap_gothic", "bundlewrap_kitchen", "bundlewrap_metal", "bundlewrap_mystical", "bundlewrap_vintage"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bundle.lua", "components/bundler.lua", "components/bundlemaker.lua", "components/unwrappable.lua", "components/inventoryitemmoisture.lua", "components/inventoryitem_replica.lua", "components/constructionbuilder.lua", "actions.lua", "componentactions.lua", "containers.lua", "stategraphs/SGwilson.lua", "components/recipescanner.lua", "components/teacher.lua", "components/klaussackloot.lua", "prefabs/winona_holoitems.lua", "prefabs/inspectaclesbox.lua", "prefabs/giftsurprise.lua", "prefabs/beequeen.lua", "prefabs/blueprint.lua", "prefabs/player_common.lua", "screens/redux/scrapbookdata.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/container.lua", "components/container_replica.lua", "entityscript.lua", "components/playercontroller.lua", "standardcomponents.lua", "physics.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 打包纸与包裹（bundle）

## 快速判断

- 职责与适用：`bundle.lua` 是打包链主章节——两张包装纸（捆绑包装 `bundlewrap`、礼物包装 `giftwrap`）把最多 4 组物品包成成品包裹（捆绑物资／礼物），拆包按存档记录原样重建；同文件工厂还注册红包、种子包、隐士谢礼、湿布袋等预置战利品包裹与建造类临时容器。交互过程组件细节见 [[reference/components/bundler]]、[[reference/components/bundlemaker]]、[[reference/components/unwrappable]]。
- 优先使用：自定义包裹用本页工厂模式（包装纸挂 `bundlemaker`＋成品挂 `unwrappable`），原版人物自带 [[reference/components/bundler|bundler]] 可直接对接；查拆包与预览行为看[打包链](#打包链主章节)。
- 重要副作用：开始打包即消耗一张包装纸（从堆叠移除）；拆开捆绑物资返还蜡纸；点燃后不可拆，烧毁时先掉出内容物再落灰；黑暗中打包静默失败。[动作门禁](../../../raw/current/scripts/actions.lua#L4348-L4359)、[烧毁分支](../../../raw/current/scripts/prefabs/bundle.lua#L108-L118)
- 修改边界：过程组件均不在引擎同步白名单，交互逻辑在服务端，客户端动作靠 `unwrappable`／`canpeek` 等标签；`bundle_container` 等 5 个容器为临时实体不存档。蜡纸／蜂蜡的材料配方见 [[reference/prefabs/wrapping-supplies]]；开包烟见 [[reference/prefabs/bundle_unwrap]]。

## 注册与构造

`bundle.lua` 返回 24 个注册名，全部出自三个工厂：`MakeWrap`（L67 返回 `name.."wrap"`）、`MakeContainer`（L105）、`MakeBundle`（L397）。[注册清单](../../../raw/current/scripts/prefabs/bundle.lua#L672-L698)

| 注册名 | 中文名 | 工厂 | 分工与证据 |
|---|---|---|---|
| `bundlewrap`／`giftwrap` | 捆绑包装／礼物包装 | MakeWrap | 可堆叠（20）包装材料，挂 `bundlemaker`；giftwrap 走 cheapfuel 分支燃料降级。[工厂](../../../raw/current/scripts/prefabs/bundle.lua#L7-L67) |
| `bundle_container` | — | MakeContainer | 临时打包容器（2x2 四格），`bundle` 标签、`persists=false`。[工厂](../../../raw/current/scripts/prefabs/bundle.lua#L70-L105)、[格子](../../../raw/current/scripts/containers.lua#L450-L466) |
| `construction_container`／`construction_container_1x1`／`construction_repair_container`／`construction_rebuild_container` | — | MakeContainer | 同工厂的建造用临时容器（4x1／1x1），后两者带修复／重建标签；消费端协议：站点按自己的 `constructionprefab` 生成容器并验证能打开（不检查工厂来源，[constructionbuilder.lua L42-L76](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L76)），投料按槽位材料筛选、按钮走 `APPLYCONSTRUCTION`（[containers.lua L523-L541](../../../raw/current/scripts/containers.lua#L523-L541)、[按钮](../../../raw/current/scripts/containers.lua#L565-L571)）——自定义容器需可打开、投料筛选与按钮协议齐备；建造站侧归 [[reference/prefabs/wagboss-constructionsite]]。[注册](../../../raw/current/scripts/prefabs/bundle.lua#L673-L676) |
| `bundle`／`gift` | 捆绑物资／礼物 | MakeBundle | 玩家打包成品；`bundle` 大小三档、拆开返蜡纸、可预览；`gift` 三档加两随机变体、不可预览、支持惊喜抖动。[注册](../../../raw/current/scripts/prefabs/bundle.lua#L678-L682)、[setup 表](../../../raw/current/scripts/prefabs/bundle.lua#L400-L417) |
| `redpouch`＋`_yotp`／`_yotc`／`_yotb`／`_yot_catcoon`／`_yotr`／`_yotd`／`_yoth`／`_yoth_small` | 红包系列 | MakeBundle | 预置战利品红包：`redpouch` 拆开落 `lucky_goldnugget`（火鸡掉落），`_yoth_small` 出生即包一枚金币且构造时把实例 prefab 名改回 `redpouch_yoth`（仍是独立工厂返回项，[L508-L517](../../../raw/current/scripts/prefabs/bundle.lua#L508-L517)）；其余七名 setup 无 loot／lootfn（快照内为空包，包入流程属各年兽活动代码，本页未逐一展开）；`_yotd` 浮水不沉。[注册](../../../raw/current/scripts/prefabs/bundle.lua#L684-L692)、[火鸡](../../../raw/current/scripts/prefabs/perd.lua#L88-L88) |
| `yotc_seedpacket`／`_rare`／`carnival_seedpacket` | 种子包／高级种子包／种子包 | MakeBundle | `lootfn` 随机种子（胡萝卜鼠祭品／鸦年华奖票商店兑换）。[lootfn](../../../raw/current/scripts/prefabs/bundle.lua#L519-L583)、[配方](../../../raw/current/scripts/recipes.lua#L1175-L1198) |
| `hermit_bundle`／`hermit_bundle_shells` | 一包谢意／贝壳钟包 | MakeBundle | 隐士谢礼由寄居蟹生成后 `WrapItems` 包入谢礼；贝壳钟包 `lootfn` 按权重出 8 枚贝壳（隐士商店兑换）。[包入](../../../raw/current/scripts/prefabs/hermitcrab.lua#L812-L824)、[兑换](../../../raw/current/scripts/recipes.lua#L933) |
| `wetpouch` | 起皱的包裹 | MakeBundle | 绿洲湖钓鱼幸运掉落；`lootfn` 出饰品／蓝图（冬幕节可换成装饰球）；出生即湿（InheritMoisture 100）、落水沉。[钓鱼掉落](../../../raw/current/scripts/prefabs/oasislake.lua#L196-L196)、[setup](../../../raw/current/scripts/prefabs/bundle.lua#L611-L670) |

名称核验：捆绑包装 [po:342725-342727](../../../raw/current/scripts/languages/chinese_s.po#L342725-L342727)、捆绑物资 [po:342720-342722](../../../raw/current/scripts/languages/chinese_s.po#L342720-L342722)、礼物包装 [po:346015-346017](../../../raw/current/scripts/languages/chinese_s.po#L346015-L346017)、礼物 [po:346005-346007](../../../raw/current/scripts/languages/chinese_s.po#L346005-L346007)、红包 [po:351335-351337](../../../raw/current/scripts/languages/chinese_s.po#L351335-L351337)、起皱的包裹 [po:354810-354812](../../../raw/current/scripts/languages/chinese_s.po#L354810-L354812)、种子包 [po:355805-355807](../../../raw/current/scripts/languages/chinese_s.po#L355805-L355807)、高级种子包 [po:355810-355812](../../../raw/current/scripts/languages/chinese_s.po#L355810-L355812)、种子包（carnival）[po:343340-343342](../../../raw/current/scripts/languages/chinese_s.po#L343340-L343342)、一包谢意 [po:346659-346661](../../../raw/current/scripts/languages/chinese_s.po#L346659-L346661)、贝壳钟包 [po:346664-346666](../../../raw/current/scripts/languages/chinese_s.po#L346664-L346666)；红包系列多数复用 redpouch 的 `SetPrefabNameOverride`。[po 键](../../../raw/current/scripts/prefabs/bundle.lua#L419-L506)

## 打包链（主章节）

1. **开始打包**：对包装纸右键（`BUNDLE`，候选见 [componentactions L242-L245](../../../raw/current/scripts/componentactions.lua#L242-L245)）→ SG `bundle` 态第 9 帧执行动作 → `bundler:StartBundling` 生成 `bundle_container` 挂到玩家并打开，同时 `OnStartBundling` 从堆叠移除一张包装纸；动作层在黑暗中直接静默返回（不生成容器、不消耗）。[动作](../../../raw/current/scripts/actions.lua#L4348-L4359)、[StartBundling](../../../raw/current/scripts/components/bundler.lua#L20-L48)、[SG](../../../raw/current/scripts/stategraphs/SGwilson.lua#L19904-L19946)
2. **装入与完成**：容器四格（2x2），物品门槛排除 `irreplaceable`／`_container`／`bundle`／`nobundling` 标签，不可装打包中物品自身类；点 UI 按钮（`WRAPBUNDLE`）要求容器非空 → SG `bundle_pst` 延时后 `OnFinishBundling`：对每格物品取 `GetSaveRecord` 存入成品 `unwrappable.itemdata`，成品入玩家背包。[格子与门槛](../../../raw/current/scripts/containers.lua#L474-L490)、[完成](../../../raw/current/scripts/components/bundler.lua#L96-L141)
3. **大小档位**：`OnWrapped(num)` 的 `num` 是**格数**（整组堆叠算 1），`bundle`／`gift` 三档：1 格 `_small`、2–3 格 `_medium`、4 格 `_large`，并换对应库存图标与动画；单档红包为 `_onesize`。[OnWrapped](../../../raw/current/scripts/prefabs/bundle.lua#L240-L269)
4. **开包**：右键 `UNWRAP` 保持优先级 2，`invalid_hold_action=true` 使控制器在长按记录分支清空 `actionholdtime`，不把本次动作记入 `lastheldaction`。文案优先检查 `target`，缺失才看 `invobject`。带 `winter_stocking` 的显示“腾空”，普通包裹显示“打开”。[动作](../../../raw/current/scripts/actions.lua#L478)、[长按](../../../raw/current/scripts/components/playercontroller.lua#L4684-L4704)、[文案选择](../../../raw/current/scripts/actions.lua#L4375-L4390)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L2325-L2332)。`UNWRAP`（右键候选 [L928-L931](../../../raw/current/scripts/componentactions.lua#L928-L931)）→ `unwrappable:Unwrap(doer)`：落点三路——地面原位（包裹所在位置）；被持有且宿主是口袋空间容器（`pocketdimension_container`）时用打开者对该容器的代理位置（`GetOpenContainerProxyFor`，代理缺失回落打开者）；玩家手持时在打开者身前找可行走落点（找不到用玩家位置，[落点段](../../../raw/current/scripts/components/unwrappable.lua#L76-L111)）。逐条 `SpawnPrefab`＋`SetPersistData` 重建物品（跨会话记录带 origin session 供跨存档标记者；重建物品按各自存档记录保留打包时湿度，`Unwrap` 本身不继承包裹湿度，[重建段](../../../raw/current/scripts/components/unwrappable.lua#L113-L124)），逐物推 `unwrappeditem` 事件，最后 `OnUnwrapped` 收尾（生成 `*_unwrap` 开包烟、播打包声、移除包裹；**预置 loot 件**在这一步继承包裹湿度，[bundle.lua L277-L288](../../../raw/current/scripts/prefabs/bundle.lua#L277-L288)）。`bundle` 成品 loot 表 `{"waxpaper"}`：拆开必返还一张蜡纸。[Unwrap](../../../raw/current/scripts/components/unwrappable.lua#L76-L134)、[OnUnwrapped](../../../raw/current/scripts/prefabs/bundle.lua#L271-L303)
5. **预览**：`bundle` setup 带 `peekcontainer="bundle_container"`，pristine 加 `canpeek` 标签；`PEEKBUNDLE` 候选要求 `unwrappable`＋`canpeek` 且未燃烧（[L1734](../../../raw/current/scripts/componentactions.lua#L1734)），以只读临时容器展示内容（物品不落世界）；`gift` 明确不设预览。[PeekInContainer](../../../raw/current/scripts/components/unwrappable.lua#L137-L176)
6. **中断与存读档**：打包中离开 `bundling` 态（移动、受击等）触发 `StopBundling`——内容物与**重新生成的一张原包装纸**尝试返还（走玩家库存的放回／落地路径，满栏自动落地），常规离场（`OnDespawn`）也明确执行同一退款（[player_common.lua L1417](../../../raw/current/scripts/prefabs/player_common.lua#L1417-L1417)）。玩家存档分两态：容器为空时保存包装纸注册（`item`）、成品注册（`wrapped`）与成品皮肤字段，容器非空才另存临时容器记录 `bundling`（[OnSave L143-L156](../../../raw/current/scripts/components/bundler.lua#L143-L156)）；读档恢复字段并重建、重挂临时容器，但**不重开容器 UI、不回 SG `bundling` 态**——刚加载的玩家只要留有包装纸字段或有效临时容器，`CanStartBundling`（要求两者皆空）即失败，普通 `BUNDLE` 动作过不了这层门，`IsBundling`／`WRAPBUNDLE` 也都要求实际 SG 状态，打包交互不可接续；`StartBundling` 方法内先调 `StopBundling` 只是**直接调用**该方法时的行为，普通打包不会自动退款。[CanStartBundling](../../../raw/current/scripts/components/bundler.lua#L8-L12)、[BUNDLE 门禁](../../../raw/current/scripts/actions.lua#L4348-L4358)、[OnLoad](../../../raw/current/scripts/components/bundler.lua#L159-L189)、[IsBundling](../../../raw/current/scripts/components/bundler.lua#L14-L18)、[WRAPBUNDLE 门槛](../../../raw/current/scripts/actions.lua#L4362-L4372)。[StopBundling](../../../raw/current/scripts/components/bundler.lua#L60-L94)
7. **燃烧**：包裹可燃（`SMALL_BURNTIME`＝7.5 秒）；点燃即置 `canbeunwrapped=false`（不可拆），熄灭恢复；烧毁回调先 `Unwrap(nil, true)` 把内容物掉在原地，随后 burnt 分支只落 `ash` 并移除包裹（不出开包烟）。[onburnt／onignite](../../../raw/current/scripts/prefabs/bundle.lua#L108-L118)、[烧毁分支](../../../raw/current/scripts/prefabs/bundle.lua#L271-L274)
8. **材料关系**：`bundlewrap` 配方＝蜡纸 1＋绳 1（[recipes.lua L514](../../../raw/current/scripts/recipes.lua#L514-L514)），档位 `TECH.LOST`（三系全 10 级，普通科技树原型化不可达）。学习是三条并行路径——**指定配方蓝图**：`TECH.LOST` 无 `nounlock`／`builder_tag` 且 level>0，过 `CanBlueprintSpecificRecipe` 门槛按配方注册 `bundlewrap_blueprint`（[blueprint.lua L62-L74](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[注册循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)），经 `teacher:Teach` 解锁（[teacher.lua L10-L26](../../../raw/current/scripts/components/teacher.lua#L10-L26)）；确定入口是**蜂后掉落表概率 1** 的 `bundlewrap_blueprint`（[beequeen.lua L41](../../../raw/current/scripts/prefabs/beequeen.lua#L41-L41)、[挂表](../../../raw/current/scripts/prefabs/beequeen.lua#L412-L412)），Klaus 袋 `giant_loot2` 另有随机一项（[klaussackloot.lua L11-L22](../../../raw/current/scripts/components/klaussackloot.lua#L11-L22)、[抽取](../../../raw/current/scripts/components/klaussackloot.lua#L127-L136)）；**成品扫描**是并行可达——`bundle` 带 `SCANNABLE_RECIPENAME="bundlewrap"`，Winona 的校准观察机（`winona_recipescanner`，可由藏物箱 Cachebox 开出，[recipescanner 挂载](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L252-L255)、[藏物箱掉落](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L15-L15)）消费该字段解锁配方；`giftwrap` 配方＝莎纸 1＋花瓣 1、`TECH.WINTERS_FEAST`、一次 4 张。[setup](../../../raw/current/scripts/prefabs/bundle.lua#L400-L417)、[Scan](../../../raw/current/scripts/components/recipescanner.lua#L17-L45)、[TECH.LOST](../../../raw/current/scripts/constants.lua#L1324-L1324)
9. **礼物惊喜**：包入 `giftsurprise`（隐形道具）会在 `wrappeditem` 时给大份礼物挂 `MakeJiggle`（拆包延时＋抖动动画），`unwrappeditem` 时替换为预设生物并攻击打开者；冬季惊吓生成器会把猎犬等包入玩家礼物。[giftsurprise](../../../raw/current/scripts/prefabs/giftsurprise.lua#L11-L28)、[UnwrapDelay](../../../raw/current/scripts/prefabs/bundle.lua#L155-L189)

### 包装纸、成品与皮肤传递

六对键分别登记于 `PREFAB_SKINS.bundlewrap` 与 `PREFAB_SKINS.bundle`。包装纸条目的 `base_prefab` 是 `bundlewrap`，以对应成品皮肤名作为 `build_name_override`，成品条目的 `base_prefab` 是 `bundle`。每个成品皮肤的 `granted_items` 列对应包装纸皮肤。[两份清单](../../../raw/current/scripts/prefabskins.lua#L399-L416)、[成品定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2805-L2875)、[包装纸定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2877-L2947)

| 简中名 | 包装纸皮肤 | 成品皮肤 |
|---|---|---|
| 鸦年华包装纸 | `bundlewrap_cawnival` | `bundle_cawnival` |
| 忧郁包装纸 | `bundlewrap_gothic` | `bundle_gothic` |
| 布包裹 | `bundlewrap_kitchen` | `bundle_kitchen` |
| 铁质收容舱 | `bundlewrap_metal` | `bundle_metal` |
| 神秘编织包裹 | `bundlewrap_mystical` | `bundle_mystical` |
| 包装纸 | `bundlewrap_vintage` | `bundle_vintage` |

[两套简中名称键](../../../raw/current/scripts/languages/chinese_s.po#L398180-L398237)

- **成品与内容物。** `bundlewrap_init_fn` 经 `bundlemaker:SetSkinData` 写入成品皮肤名及皮肤 ID。开始打包时玩家 `bundler` 记下这些字段，完成时传给 `SpawnPrefab` 生成 `bundle`，成品库存图用皮肤名加 `_small`、`_medium` 或 `_large`。每格内容物则各自保存 `GetSaveRecord()`，拆包用各自的 `prefab`、`skinname`、`skin_id` 重建并恢复持久化数据。正常拆开捆绑物资时仍按宿主战利品表生成蜡纸。[皮肤初始化](../../../raw/current/scripts/prefabskin.lua#L2240-L2267)、[皮肤字段](../../../raw/current/scripts/components/bundlemaker.lua#L13-L16)、[记录](../../../raw/current/scripts/components/bundler.lua#L30-L40)、[生成与包入](../../../raw/current/scripts/components/bundler.lua#L109-L130)、[成品库存图](../../../raw/current/scripts/prefabs/bundle.lua#L229-L249)、[物品记录的皮肤字段](../../../raw/current/scripts/entityscript.lua#L308-L313)、[内容存取](../../../raw/current/scripts/components/unwrappable.lua#L43-L63)、[拆包](../../../raw/current/scripts/components/unwrappable.lua#L112-L125)、[蜡纸入口](../../../raw/current/scripts/prefabs/bundle.lua#L678)
- **取消与读档。** `StopBundling` 给重生成的包装纸传原 `itemskinname` 和记录中的 `wrappedskin_id`。打包中存档只保存包装纸注册名与成品注册／皮肤字段，未保存 `itemskinname`，因此读档后仅靠这份记录重生成包装纸时无法还原其皮肤名。[取消](../../../raw/current/scripts/components/bundler.lua#L80-L93)、[存读字段](../../../raw/current/scripts/components/bundler.lua#L143-L176)
- **铁质收容舱的声音。** 完成打包或正常拆包时，带 `SoundEmitter` 的操作者使用成品 `bundle_metal` 声明的 `wrap` 音效。包装纸 `bundlewrap_metal` 也声明 `open_ui`。原版打包打开的是独立的 `bundle_container`，其工厂未建 `AnimState`。通用容器开窗音效读取打开目标的动画 build，这条开窗路径不会读取包装纸上的 `open_ui`。[成品声音](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2841-L2851)、[包装纸声音](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2913-L2923)、[声音字段](../../../raw/current/scripts/prefabskin.lua#L20-L37)、[完成](../../../raw/current/scripts/prefabs/bundle.lua#L257-L259)、[拆包](../../../raw/current/scripts/prefabs/bundle.lua#L297-L302)、[打开临时容器](../../../raw/current/scripts/components/bundler.lua#L20-L30)、[临时容器工厂](../../../raw/current/scripts/prefabs/bundle.lua#L76-L102)、[主机界面](../../../raw/current/scripts/components/container.lua#L636-L648)、[远端界面](../../../raw/current/scripts/components/container_replica.lua#L499-L508)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`bundlemaker` | 包装纸挂接 `(bundlingprefab, bundledprefab)` 对与开工回调 | 仅 bundlewrap／giftwrap；服务端 | [[reference/components/bundlemaker]]；[配置](../../../raw/current/scripts/prefabs/bundle.lua#L52-L54) |
| 组件：`unwrappable` | 成品包裹存内容记录、开包、预览、烧毁互锁 | 全部 MakeBundle 注册；服务端逻辑，标签两端 | [[reference/components/unwrappable]]；[接线](../../../raw/current/scripts/prefabs/bundle.lua#L372-L376) |
| 组件：`container` | 临时容器开合、物品门槛、WRAPBUNDLE 按钮 | bundle_container 等 5 名；白名单内两端同步 | [[reference/components/bundler]]；[WidgetSetup](../../../raw/current/scripts/prefabs/bundle.lua#L97-L98) |
| 组件：`stackable`／`inventoryitem` | 包装纸 20 叠；包裹族 `SetSinks(true)`（落水沉；`_yotd` 与三种种子包例外：浮水＋SetSinks(false)） | 服务端配置 | [堆叠](../../../raw/current/scripts/prefabs/bundle.lua#L45-L46)、[例外 `_yotd`](../../../raw/current/scripts/prefabs/bundle.lua#L495-L497)、[种子包](../../../raw/current/scripts/prefabs/bundle.lua#L525-L527)（另见 [L545-L547](../../../raw/current/scripts/prefabs/bundle.lua#L545-L547)、[L566-L568](../../../raw/current/scripts/prefabs/bundle.lua#L566-L568)） |
| 组件：`fuel`／`burnable`／`propagator` | 包装纸燃料 MED（45s）或 TINY（7.5s，giftwrap）；全族可燃可引燃 | 服务端 | [MakeWrap 燃料](../../../raw/current/scripts/prefabs/bundle.lua#L56-L57)、[包裹燃烧](../../../raw/current/scripts/prefabs/bundle.lua#L378-L383) |
| 组件：`hauntable` | `MakeHauntableLaunchAndIgnite`：使用小冷却，作祟回调调用 `Launch` 尝试弹飞包裹，写入 `HAUNT_TINY` 并返回 `true`，不点燃。仅当包裹物理组件活跃且有作祟者时才施加速度，回调返回真不保证位移 | 服务端 | [helper 实现](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[弹飞条件](../../../raw/current/scripts/physics.lua#L64-L81) |
| SG：`bundle`／`bundling`／`bundle_pst` | 打包三态：动画、黑暗中断、完成结算 | 玩家端执行 | [[reference/components/bundler]]；[SG 定义](../../../raw/current/scripts/stategraphs/SGwilson.lua#L19904-L20051) |
| API／数据：`SCANNABLE_RECIPENAME` | 成品包裹上报可学习配方名 | bundle→bundlewrap、gift→giftwrap | [[reference/components/recipescanner]]；[消费段](../../../raw/current/scripts/components/recipescanner.lua#L22-L39) |
| 关联 Prefab：`waxpaper` | bundle 拆包返还物、bundlewrap 配方材料 | 见 [[reference/prefabs/wrapping-supplies]] | [loot](../../../raw/current/scripts/prefabs/bundle.lua#L678-L678) |
| 关联 Prefab：`giftsurprise` | 礼物惊喜与抖动触发 | 包入后才生效 | [[reference/prefabs/giftsurprise|礼物机关载体]]、[事件接线](../../../raw/current/scripts/prefabs/giftsurprise.lua#L11-L28) |
| 关联 Prefab：`bundle_unwrap` 族 | 拆包收尾烟（15 名由本文件拼名） | OnUnwrapped 落点生成 | [[reference/prefabs/bundle_unwrap]] |
| 资源：`anim/bundle.zip` 等 | 包装纸／成品包裹动画与库存图 | 独立 build，红包系列多数复用 redpouch 资源 | [工厂 assets](../../../raw/current/scripts/prefabs/bundle.lua#L8-L11) |

## 典型接入

### 注册自定义包装纸与成品包裹

- 前提与选择：模组通过 `PrefabFiles` 声明 prefab 文件，一个文件可返回多枚 `Prefab`（同 bundle.lua 的工厂模式）；成品可被原版 `bundler` 完整驱动，不需要改人物。世界动画资源与库存图是两套：实体动画用已加载的 `anim/bundle.zip` 系资源（bank/build 照原版 `bundle`），库存图按注册名回退 `mywrap.tex`／`mybundle.tex`（[inventoryitem_replica L154-L158](../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L156)）——不接库存图就缺图；原版包装纸靠注册名 `bundlewrap` 直接命中 `bundlewrap.tex`，成品工厂另用 `ChangeImageName` 配图（[bundle.lua L363-L369](../../../raw/current/scripts/prefabs/bundle.lua#L363-L369)、[原版图名](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L242-L243)），自定义件需 `ChangeImageName` 接原版图或声明自有图集及图。
- 生效与撤销：对包装纸右键走 `BUNDLE` 动作（候选只看组件存在），打包开始后中断会自动返还包装纸与内容物。

```lua
-- mod 的 scripts/prefabs/mybundle.lua；modmain.lua 里声明 PrefabFiles = { "mybundle" }
local function wrapfn()
    local inst = CreateEntity()
    inst.entity:AddTransform() inst.entity:AddAnimState() inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("bundle") inst.AnimState:SetBuild("bundle") -- 原版包装纸共用 name="bundle" 的 bank/build 与 anim/bundle.zip
    inst.AnimState:PlayAnimation("idle")
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then return inst end
    inst:AddComponent("stackable") inst.components.stackable.maxsize = 20
    inst:AddComponent("inventoryitem") inst:AddComponent("inspectable")
    inst.components.inventoryitem:ChangeImageName("bundlewrap") -- 库存图：按注册名只会回退 mywrap.tex，接原版 bundlewrap 图
    inst:AddComponent("bundlemaker")
    inst.components.bundlemaker:SetBundlingPrefabs("bundle_container", "mybundle")
    inst.components.bundlemaker:SetOnStartBundlingFn(function(inst) -- 开始打包：消耗一张
        inst.components.stackable:Get():Remove()
    end)
    return inst
end

local function bundlefn()
    local inst = CreateEntity()
    inst.entity:AddTransform() inst.entity:AddAnimState() inst.entity:AddNetwork()
    MakeInventoryPhysics(inst) -- 成品装库存物理（可入背包、落地有物理）
    inst.AnimState:SetBank("bundle") inst.AnimState:SetBuild("bundle")
    inst.AnimState:PlayAnimation("idle_large")
    inst:AddTag("bundle") -- 防嵌套：bundle_container 的 itemtestfn 拒收带此标签的物品
    inst:AddTag("unwrappable") -- 与原版一致：pristine 声明省一次运行时加标签
    inst.entity:SetPristine()
    if not TheWorld.ismastersim then return inst end
    inst:AddComponent("inventoryitem") inst:AddComponent("inspectable")
    inst.components.inventoryitem:ChangeImageName("bundle_large") -- 库存图：按注册名只会回退 mybundle.tex，接原版大档 bundle 图
    inst:AddComponent("unwrappable")
    inst.components.unwrappable:SetOnUnwrappedFn(function(inst) -- 开包收尾：清记录后必须自移外壳
        inst:Remove() -- 不接回调则外壳残留、可反复开包（原版回调另处理预置 loot 与开包烟）
    end)
    return inst
end

return Prefab("mywrap", wrapfn, { Asset("ANIM", "anim/bundle.zip") }),
    Prefab("mybundle", bundlefn, { Asset("ANIM", "anim/bundle.zip") })
```

- 调整与验证：成品大小动画档位靠 `unwrappable:SetOnWrappedFn` 仿照 `OnWrapped` 换后缀；`mybundle` 的开包落点由 `unwrappable:Unwrap` 提供，本例收尾回调只消耗外壳——预置 loot 掉落与"loot 继承包裹湿度"需仿原版 `OnUnwrapped` 另接（[bundle.lua L271-L303](../../../raw/current/scripts/prefabs/bundle.lua#L271-L303)）；内容物湿度随各物自己的 `inventoryitemmoisture` 存读档恢复（[L242-L259](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L242-L259)）。世界动画与库存图两套各自接线（见前提）——本例借原版 `bundlewrap`／`bundle_large` 图名，自有图集可在 `inventoryitem.atlasname` 声明后 `ChangeImageName` 配自有图。原版依据见[打包链](#打包链主章节)；容器格数由 `containers.lua` 表驱动。本示例按源码模式编写、未实际运行验证。

## 常见陷阱与限制

- **误区：黑暗中打包"失败但不消耗"**：`BUNDLE.fn` 在黑暗中静默返回 true，容器未生成、包装纸未消耗；`StopBundling` 的返还是另一条路径（中断时重新生成一张）。[静默分支](../../../raw/current/scripts/actions.lua#L4351-L4359)
- **误区：成品包裹可堆叠**：`MakeBundle` 不挂 `stackable`，堆叠只在包装纸（20）侧；多个包裹占多个背包格。[组件清单](../../../raw/current/scripts/prefabs/bundle.lua#L358-L376)
- **边界：档位按格数不按件数**：4 格上限内整叠（如 40 堆树籽）只算 1 格，出 `_small` 档。[OnWrapped](../../../raw/current/scripts/prefabs/bundle.lua#L240-L249)
- **边界：临时容器不存档**：`bundle_container` 等 5 名 `persists=false`，世界存档不含它们；打包**记录**随玩家 `bundler.OnSave` 走。[persists](../../../raw/current/scripts/prefabs/bundle.lua#L100-L100)
- **边界：烧毁不掉木炭**：`SetOnBurntFn(onburnt)` 覆盖默认烧毁替换，结果只有内容物＋灰烬。[onburnt](../../../raw/current/scripts/prefabs/bundle.lua#L108-L111)
- **边界：预览容器是只读快照**：PeekInContainer 生成的物品带 `persists=false` 且容器只读，关闭即整体移除；不能当真实容器搬运。[PeekInContainer](../../../raw/current/scripts/components/unwrappable.lua#L137-L176)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。拆包不记录为长按动作，袜子显示“腾空”，普通包裹显示“打开”。作祟回调调用 Launch 尝试弹飞，不点燃，返回 true 不保证位移。仅静态核对，未实机测试。
- `dst_build` 记录 Steam build `26474873` 的整页核验基线，覆盖三工厂的基础注册、打包状态与存读档、开包落点及湿度、预览、建造容器、三条学习入口、燃烧与惊喜链。Steam build `26797476` 定向核对六对皮肤、简中名、成品与内容物存取、取消和声音消费。
- 未覆盖建造容器消费端细节、红包系列各活动生成流程的完整展开、动画资源内容。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[reference/prefabs/wrapping-supplies]]、[[reference/prefabs/bundle_unwrap]]、[[index/reference/prefabs/index|Prefab 索引]]。
