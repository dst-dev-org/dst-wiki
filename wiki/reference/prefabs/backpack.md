---
title: "背包（backpack）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "原版普通背包的身体槽装备、八格容器、穿脱开关、燃烧掉物与皮肤跟随特效接线入口。"
aliases: ["backpack", "背包", "普通背包", "Backpack", "背包格子", "背包放冰箱", "穿戴开包", "backpack_swap_fx", "backpack_advent", "圣诞大礼包", "backpack_babybeef", "backpack_basic_blue_catcoon", "backpack_basic_green_olive", "backpack_bat", "backpack_beefalo", "backpack_buckle_grey_pewter", "backpack_buckle_navy_phthalo", "backpack_buckle_red_rook", "backpack_camping_green_viridian", "backpack_camping_orange_carrot", "backpack_camping_red_koalefant", "backpack_carrat", "backpack_catcoon", "backpack_catcoonp", "backpack_chester", "backpack_crab", "backpack_crab_resurrected", "backpack_deerclops", "backpack_deerclops_resurrected", "backpack_dragonfly_fire", "backpack_glommer", "backpack_glommer_resurrected", "backpack_heart", "backpack_hound", "backpack_invisible", "backpack_koalefant", "backpack_labrat", "backpack_mandrake", "backpack_mandrake_resurrected", "backpack_minigolf", "backpack_mushy", "backpack_poop", "backpack_rabbit", "backpack_smallbird", "backpack_spider", "backpack_splumonkey"]
tags: [prefab, item, equipment, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/backpack.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "components/inventory.lua", "standardcomponents.lua", "entityscript.lua", "languages/chinese_s.po", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "skins_defs_data.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 背包（backpack）

## 快速判断

- 职责与适用：可拾取、装备在 BODY 槽的八格普通背包；穿上打开，脱下关闭。适合借鉴“装备物本身也是容器”的组装。[装备与容器](../../../raw/current/scripts/prefabs/backpack.lua#L268-L278)、[八格布局](../../../raw/current/scripts/containers.lua#L23-L41)
- 优先使用：改接收条件查 [[reference/components/container#让原版背包只接收具有食物类型标签的物品]]；改可收纳资格查 [[reference/components/inventoryitem#关键接口]]；新增独立物品不能只复制 WidgetSetup 调用。
- 重要副作用：点燃后禁止打开，熄灭恢复，燃尽先掉出全部内容再生成 ash 并移除背包。[火情回调](../../../raw/current/scripts/prefabs/backpack.lua#L201-L222)
- 修改边界：普通 backpack 不等于所有背包；本页不覆盖 icepack、piggyback、krampus_sack 或额外装备栏模组。公共外观／漂浮与主模拟装备／容器分开构造。[端分界](../../../raw/current/scripts/prefabs/backpack.lua#L236-L278)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `backpack` | `fn` → 公共外观、地图图标、floater → SetPristine → 主模拟容器／装备／燃烧 | `backpack` 标签、BODY 槽、WidgetSetup("backpack")；cangoincontainer=false。[公共构造](../../../raw/current/scripts/prefabs/backpack.lua#L236-L269)、[服务端组装](../../../raw/current/scripts/prefabs/backpack.lua#L271-L294) |
| `backpack_swap_fx` | `swapfxfn` → Follower／Network／highlightchild → SetPristine → 主模拟 colouradder／bloomer | 非持久化皮肤跟随 FX；bank `backpack1`、build `swap_backpack`、初始动画 `swap14`、FinalOffset 1；按皮肤条件生成，不是另一只背包。[FX 工厂与注册](../../../raw/current/scripts/prefabs/backpack.lua#L297-L329) |

名称键 `STRINGS.NAMES.BACKPACK` 对应“背包”／Backpack。[简中条目](../../../raw/current/scripts/languages/chinese_s.po#L341710-L341712)；未在本工厂覆盖默认名称映射。[默认取名](../../../raw/current/scripts/entityscript.lua#L840-L844)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| inspectable／inventoryitem | 检视、拾取；禁止放进其他 container | 主模拟；不会阻止放入人物主物品栏 | [[reference/components/inspectable#关键接口]]；[[reference/components/inventoryitem#关键接口]]；[配置](../../../raw/current/scripts/prefabs/backpack.lua#L266-L269) |
| equippable | BODY 槽，绑定 onequip／onunequip／onequiptomodel | 主模拟；穿戴者与模型展示路径不同 | [[reference/components/equippable#关键接口]]；[绑定](../../../raw/current/scripts/prefabs/backpack.lua#L271-L275) |
| container | WidgetSetup("backpack")，两列四行、pack 类型、侧边栏、openlimit=1 | 主模拟组件；布局定义须客户端也可取到 | [[reference/components/container#新容器的客户端布局]]；[布局](../../../raw/current/scripts/containers.lua#L23-L41) |
| container Replica／container_classified | WidgetSetup 联动 Replica；Replica 主模拟创建 classified，同步槽物品和开关信息 | 实际组件调用及 Replica 构造已核验，不从同名文件推定 | [联动](../../../raw/current/scripts/components/container.lua#L86-L97)、[网络桥](../../../raw/current/scripts/components/container_replica.lua#L3-L45) |
| burnable／propagator／hauntable | helper 添加，随后替换三种燃烧回调；作祟调用 LaunchAndDropFirstItem | 主模拟；回调抛飞背包，不掉出内容物 | [[reference/components/burnable#生命周期]]；[[reference/components/propagator#关键接口]]；[[reference/components/hauntable#按效果选工厂]]；[调用](../../../raw/current/scripts/prefabs/backpack.lua#L280-L286)、[burnable helper](../../../raw/current/scripts/standardcomponents.lua#L166-L175)、[propagator helper](../../../raw/current/scripts/standardcomponents.lua#L202-L214) |
| floater | helper 配小型漂浮、偏移和 swap_data | 公共端；漂浮表现不提供容器开关 | [[reference/components/floater#关键接口]]；[调用](../../../raw/current/scripts/prefabs/backpack.lua#L257-L258)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) |
| colouradder／bloomer／highlightchild | 跟随皮肤时给主体动态加 colouradder／bloomer，换皮肤时移除；FX 挂 highlightchild | 主体只在 AddSkinIdleFollowFx 路径动态添加；FX 两端有 highlightchild，主模拟另有色彩组件 | [[reference/components/colouradder#关键接口]]；[[reference/components/bloomer#关键接口]]；[[reference/components/highlightchild#帽子背包-fx-随持有者高亮]]；[动态添加](../../../raw/current/scripts/prefabs/backpack.lua#L16-L31)、[换皮清理](../../../raw/current/scripts/prefabs/backpack.lua#L116-L139)、[FX 挂载](../../../raw/current/scripts/prefabs/backpack.lua#L312-L323) |
| ash／backpack_swap_fx／资源 | 燃尽显式生成 ash；皮肤分支显式生成跟随 FX；声明 backpack、swap_backpack、ui_backpack_2x4 动画包 | 声明、生成和资源使用分别核验；未验证压缩包内容 | [资源／依赖声明](../../../raw/current/scripts/prefabs/backpack.lua#L1-L12)、[生成 FX](../../../raw/current/scripts/prefabs/backpack.lua#L16-L22)、[生成灰烬](../../../raw/current/scripts/prefabs/backpack.lua#L201-L209) |

本文件未安装 SG／Brain，也未给普通背包挂 preserver；保鲜能力需按 [[reference/components/preserver#关键接口]] 另行配置。

### 皮肤差异与跟随实体

37 个键都以 `CreatePrefabSkin` 登记为 `type="item"`、`base_prefab="backpack"`，与 `PREFAB_SKINS.backpack` 逐项吻合。穿戴时宿主用皮肤 build 覆盖 `swap_body`，再打开原有八格容器。糖果袋、猪皮包、保鲜背包及专用袋的差异见 [[reference/prefabs/candybag]]、[[reference/prefabs/piggyback]]、[[reference/prefabs/icepack]]、[[reference/prefabs/pouch-bags]]。[清单](../../../raw/current/scripts/prefabskins.lua#L163-L202)、[第一组注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1223-L1513)、[第二组注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1641-L1746)、[穿脱回调与布局](../../../raw/current/scripts/prefabs/backpack.lua#L154-L193)、[组件挂载](../../../raw/current/scripts/prefabs/backpack.lua#L271-L278)

| 皮肤／条件 | 实际消费 | 证据 |
|---|---|---|
| 共用初始化与清理 | `basic_init_fn` 设置动画 build 与库存图名，漂浮中重入漂浮动画。`backpack_init_fn` 在主模拟撤销旧钩子、安装新钩子并通知宿主。清皮时恢复原 build 和库存图并清理钩子。宿主清除旧 FX 后，只有 `usefollowsymbol` 成立且有皮肤 build 才生成跟随层，未装备时跟随包体，装备时跟随穿戴者。 | [基本回调](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[背包回调](../../../raw/current/scripts/prefabskin.lua#L144-L173)、[宿主切换](../../../raw/current/scripts/prefabs/backpack.lua#L116-L139) |
| 共用 build 的五个皮肤注册 | `backpack_catcoonp` 使用 `backpack_catcoon`。螃蟹、独眼巨鹿、格罗姆、曼德拉草四个 `_resurrected` 键使用各自去掉后缀的 build。五项各有单独皮肤键，库存图仍由共用回调按 `GetSkinName()` 取名。 | [浣猫至格罗姆](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1376-L1470)、[曼德拉草](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1661-L1670)、[图名](../../../raw/current/scripts/prefabskin.lua#L111-L120) |
| 可变光谱背包 `backpack_labrat` | 该注册直接传入专用钩子。穿戴者未绝缘时，雷击事件或 `stimuli="electric"` 的受击事件可开启黄色跟随层，已为蓝色则转绿。冻结可开启蓝色层，已为黄色则转绿。作祟可复原，颜色切换也会换库存图。卸装移除穿戴者监听，清皮同时移除包体监听。存读档经宿主皮肤钩子处理 `labrat_colour`。 | [专用注册与钩子](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1515-L1649)、[宿主存读](../../../raw/current/scripts/prefabs/backpack.lua#L224-L234)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L394705-L394707) |

`backpack_invisible`（拟真背包）和 `backpack_dragonfly_fire`（烈焰背包）也用共用回调。它们的 Lua 注册继续使用普通背包的装备、容器和燃烧流程。[拟真背包](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1493-L1502)、[烈焰背包](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1440-L1449)、[主体组装](../../../raw/current/scripts/prefabs/backpack.lua#L266-L294)

下表按 `PREFAB_SKINS.backpack` 的顺序列出各键的简中显示名。`AddRestrictedBuildFromLua` 的前两个参数依次是 build 与皮肤键，表中的 build 已和该映射逐项核对。稀有度列照录 `rarity`，括号内是注册附带的 `rarity_modifier`。实际获取途径待核验。[皮肤清单](../../../raw/current/scripts/prefabskins.lua#L163-L202)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L394570-L394752)、[受限 build 映射](../../../raw/current/scripts/skins_defs_data.lua#L113-L149)、[第一组注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1223-L1513)、[第二组注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1641-L1746)

| 注册名 | 简中显示名 | 动画 build | 稀有度 |
|---|---|---|---|
| `backpack_advent` | 圣诞大礼包 | 同注册名 | `Loyal` |
| `backpack_babybeef` | 迷你皮弗娄牛旅行包 | 同注册名 | `Elegant`（`Woven`） |
| `backpack_basic_blue_catcoon` | 背包 | 同注册名 | `Spiffy` |
| `backpack_basic_green_olive` | 背包 | 同注册名 | `Spiffy` |
| `backpack_bat` | 蝙蝠背包 | 同注册名 | `Elegant` |
| `backpack_beefalo` | 皮弗娄旅行包 | 同注册名 | `Elegant` |
| `backpack_buckle_grey_pewter` | 带扣背包 | 同注册名 | `Spiffy` |
| `backpack_buckle_navy_phthalo` | 带扣背包 | 同注册名 | `Spiffy` |
| `backpack_buckle_red_rook` | 带扣背包 | 同注册名 | `Spiffy` |
| `backpack_camping_green_viridian` | 帆布背包 | 同注册名 | `Spiffy` |
| `backpack_camping_orange_carrot` | 帆布背包 | 同注册名 | `Spiffy` |
| `backpack_camping_red_koalefant` | 帆布背包 | 同注册名 | `Spiffy` |
| `backpack_carrat` | 胡萝卜鼠背包 | 同注册名 | `Elegant`（`Woven`） |
| `backpack_catcoon` | 浣猫旅行包 | 同注册名 | `Elegant` |
| `backpack_catcoonp` | 浣猫旅行包 | `backpack_catcoon` | `Elegant`（`Woven`） |
| `backpack_chester` | 切斯特背包 | 同注册名 | `ProofOfPurchase` |
| `backpack_crab` | 螃蟹背包 | 同注册名 | `ProofOfPurchase` |
| `backpack_crab_resurrected` | 螃蟹背包 | `backpack_crab` | `Resurrected` |
| `backpack_deerclops` | 独眼巨鹿背包 | 同注册名 | `ProofOfPurchase` |
| `backpack_deerclops_resurrected` | 独眼巨鹿背包 | `backpack_deerclops` | `Resurrected` |
| `backpack_dragonfly_fire` | 烈焰背包 | 同注册名 | `Elegant` |
| `backpack_glommer` | 格罗姆背包 | 同注册名 | `ProofOfPurchase` |
| `backpack_glommer_resurrected` | 格罗姆背包 | `backpack_glommer` | `Resurrected` |
| `backpack_heart` | 丘比特旅行包 | 同注册名 | `Loyal` |
| `backpack_hound` | 猎犬背包 | 同注册名 | `Elegant`（`Woven`） |
| `backpack_invisible` | 拟真背包 | 同注册名 | `Classy`（`Woven`） |
| `backpack_koalefant` | 考拉象方便小包 | 同注册名 | `Elegant`（`Woven`） |
| `backpack_labrat` | 可变光谱背包 | 同注册名 | `Loyal` |
| `backpack_mandrake` | 曼德拉草背包 | 同注册名 | `ProofOfPurchase` |
| `backpack_mandrake_resurrected` | 曼德拉草背包 | `backpack_mandrake` | `Resurrected` |
| `backpack_minigolf` | 鸦年华推杆手包 | 同注册名 | `Distinguished`（`Woven`） |
| `backpack_mushy` | 破旧的背包 | 同注册名 | `Loyal` |
| `backpack_poop` | 便便袋 | 同注册名 | `Elegant` |
| `backpack_rabbit` | 兔子背包 | 同注册名 | `Elegant` |
| `backpack_smallbird` | 小鸟背包 | 同注册名 | `Elegant` |
| `backpack_spider` | 蜘蛛袋 | 同注册名 | `Elegant` |
| `backpack_splumonkey` | 穴居猴背包 | 同注册名 | `Elegant`（`Woven`） |

## 典型接入

### 穿脱背包如何打开和关闭容器

onequip 设置角色 swap_body 外观，随后 container:Open(owner)；onunequip 清除外观并 Close(owner)；onequiptomodel 只关闭容器，不复用穿戴开包。因此“添加 equippable＋container”并不会自动生成这组回调。[穿戴](../../../raw/current/scripts/prefabs/backpack.lua#L154-L173)、[脱下与模型](../../../raw/current/scripts/prefabs/backpack.lua#L175-L199)

人物主物品栏的溢出范围由 GetOverflowContainer 返回 BODY 槽物品的可打开容器。背包在地面、其他槽位或 canbeopened=false 时，不能据此假定仍是同一溢出容器。[实际选择](../../../raw/current/scripts/components/inventory.lua#L1459-L1467)

### 修改格子和接收条件时保留两端布局

八格来自 containers.params.backpack 的 slotpos；服务端 WidgetSetup 同时委派 Replica，客户端 Replica 构造也读取 containers 配置。若新增布局键，须保证双方都能取得相同定义；格子、皮肤外观与装备回调是不同修改面。[布局生成](../../../raw/current/scripts/containers.lua#L23-L41)、[组件委派](../../../raw/current/scripts/components/container.lua#L86-L97)、[客户端读取](../../../raw/current/scripts/components/container_replica.lua#L47-L54)

改变普通背包接收物品条件可复用现有 [[reference/components/container#让原版背包只接收具有食物类型标签的物品]]，不需要重新实现全套皮肤跟随逻辑。

### 火情和皮肤扩展的生命周期

onignite／onextinguish 分别置 canbeopened=false／true，onburnt 掉出内容并 Close，再生成灰烬与移除主体。包装这些回调时须保留原清理，不只处理背包外观。[火情路径](../../../raw/current/scripts/prefabs/backpack.lua#L201-L222)

换皮肤先移除旧 idlefx／swapfx 并重置动态组件，再按 usefollowsymbol、skin_build 和装备状态选择重建；卸装跟随 FX 可能先移出场景，睡眠后再删除。不能将“当前不可见”视作“已经没有 FX 实例”。[卸装清理](../../../raw/current/scripts/prefabs/backpack.lua#L85-L139)

## 常见陷阱与限制

- **误区：普通背包能直接塞进冰箱**：cangoincontainer=false 是物品侧限制，[[reference/prefabs/icebox#哪些物品能放进冰箱|冰箱自身过滤]]还会进一步限制。模组放宽收纳资格后，保鲜仍应按直接 owner 判断，见 [[reference/components/preserver#常见陷阱与限制]]。[普通背包限制](../../../raw/current/scripts/prefabs/backpack.lua#L268-L269)
- **误区：作祟一定掉出第一件内容物**：MakeHauntableLaunchAndDropFirstItem 只注册抛飞回调，不丢物品，也不改已有冷却。未另设冷却时，成功冷却默认 5 秒，见 [[reference/components/hauntable#按效果选工厂]]。[helper](../../../raw/current/scripts/standardcomponents.lua#L1337-L1340)、[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **误区：OnSave／OnLoad 只保存皮肤就丢容器内容**：本文件实体回调确实仅委派皮肤钩子，不能据此代替组件存档检查；容器机制入口见 [[reference/components/container#关键接口]]。[实体回调](../../../raw/current/scripts/prefabs/backpack.lua#L224-L234)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndDropFirstItem 只抛飞容器，不丢出内容物。未设值时成功冷却默认 5 秒。仅静态核对，未实机测试。
- 整页基线 26474873。Steam build 27075228 定向核对37 个皮肤键、受限 build 与译名，复查跟随层条件和本体名称。
- `dst_build` 记录整页核验基线 Steam buildid 26474873。皮肤章节按 26797476 定向核验。2026-11-29 核对 36 个皮肤键的注册、基底、清单与简中名称，复查共用回调、穿脱及 labrat 的事件、FX 和颜色存读。2026-12-01 补核逐项简中名、受限 build 映射、稀有度及其修饰。
- 源码审阅：2026-10-29，Steam buildid 26230496；完整读取 backpack.lua，核验 helper 添加组件、八格布局、container／Replica 配置、人物溢出选择、燃烧和皮肤动态关系、两个注册名与中文名称。
- 皮肤补核：同日读取 backpack_init_fn／clear 与 backpack_labrat 的 fns、定义和色彩辅助函数，补齐事件来源、撤销及存读导航。
- 本次为源码审阅。资源压缩包内容、假人展示、多人开关、存档恢复和其他装备栏模组待核验。

返回 [[index/reference/prefabs/storage-heavy-index|背包收纳与重物搬运]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。
