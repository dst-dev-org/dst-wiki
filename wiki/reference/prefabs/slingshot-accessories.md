---
title: "弹药袋与弹弓改装部件族（slingshotammo_container、slingshotparts）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "沃尔特弹弓的两类配件：6 格弹药袋按 slingshotammo 标签收纳、开启受 walter_ammo_bag 技能标签限制；11 个皮筋／框／手柄部件由 slingshotpart_defs 定义表循环注册，按 band／frame／handle 三槽装进弹弓的隐藏改装容器，其中带非零科技的 2 条配方另生 _blueprint 变体。"
aliases: ["slingshotammo_container", "slingshot_band_pigskin", "slingshot_band_tentacle", "slingshot_band_mimic", "slingshot_frame_bone", "slingshot_frame_gems", "slingshot_frame_wagpunk_0", "slingshot_frame_wagpunk", "slingshot_handle_sticky", "slingshot_handle_jelly", "slingshot_handle_silk", "slingshot_handle_voidcloth", "弹药袋", "猪皮弹弓皮筋", "甩尾弹弓皮筋", "附身弹弓皮筋", "骨制弹弓框", "铥矿弹弓框", "废料弹弓框", "加量废料弹弓框", "粘性弹弓手柄", "蜂王浆弹弓手柄", "弹弓手柄缠带", "虚空弹弓手柄", "弹弓配件", "弹弓改装件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slingshotammo_container.lua", "prefabs/slingshotparts.lua", "prefabs/slingshotpart_defs.lua", "prefabs/slingshotmodscontainer.lua", "prefabs/slingshot.lua", "prefabs/chest_mimic.lua", "components/slingshotmods.lua", "components/containerinstallableitem.lua", "components/container.lua", "components/builder.lua", "containers.lua", "recipes.lua", "prefabs/blueprint.lua", "prefabs/skilltree_walter.lua", "languages/chinese_s.po", "components/inventory.lua", "prefabskins.lua", "skins_defs_data.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 弹药袋与弹弓改装部件族（slingshotammo_container、slingshotparts）

## 快速判断

- 职责与适用：本页是**弹弓的收纳件与改装件**，不含弹药伤害与命中效果（归 [[reference/prefabs/slingshot-ammo]]）。两类对象：①`slingshotammo_container`（弹药袋）——6 格、只收带 `slingshotammo` 标签的弹药，开启受技能标签限制；②`slingshotparts` 文件按定义表循环注册的 **11 个部件**（皮筋 3、框 4、手柄 4），装进弹弓隐藏改装容器的三槽后各自改射程／弹速、换弹弓注册名或挂状态。[弹药袋注册](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L101-L101)、[部件循环注册](../../../raw/current/scripts/prefabs/slingshotparts.lua#L99-L103)
- 优先使用：查"某个弹药能不能放袋子"看 `itemtestfn` 与 `slingshotammo` 标签；查"某个部件装上去改什么"看[注册与构造](#注册与构造)；工具配方和改装动作见 [[reference/prefabs/ranged-weapons#弹弓野外作业包|弹弓野外作业包]]，隐藏容器与安装协议见 [[reference/components/slingshotmods]] 与 [[reference/components/containerinstallableitem]]。
- 重要副作用：框类部件会 `ReplaceSlingshot`——**整只弹弓换注册名**（`slingshot` 与 `slingshot2`／`slingshot2ex`／`slingshotex`／`slingshot999ex` 之间），部件与弹药随之转移；装／卸回调由 `containerinstallableitem` 在入栏／掉落／换槽时触发，**不保证一一配对**。
- 修改边界：本页只写收纳（弹药袋）与部件自身的字段、安装效果、获取与门禁；发射链、伤害数值、命中效果、弹药 AOE 归 [[reference/prefabs/slingshot-ammo]]；`slingshotmodkit` 与改装 SG 归 ranged-weapons；`slingshot_bandaged` 是**弹弓本体皮肤**，不是部件。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `slingshotammo_container`（弹药袋） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → bank＝build `slingshotammo_container`、播 `closed` → `MakeInventoryPhysics` → `MakeInventoryFloatable("med", .05, .7, nil, nil, {anim="closed"})` → `SetPristine` → `portablestorage` → 主模拟：inspectable、lootdropper、container、inventoryitem、作祟 helper | 6 格（3×2）、`ui_slingshotammo_container_3x2`、`type="chest"`；`restrictedtag = "slingshotammocontaineruser"`；**无 burnable**（全文检索）。[装配](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L83-L93)、[布局](../../../raw/current/scripts/containers.lua#L2103-L2124) |
| `slingshot_band_pigskin`／`_tentacle`／`_mimic` | `MakePart` 逐个生成：`band` 槽额外声明 `*_front`／`*_back` 库存图，bank＝build `slingshot_bands`，打 `slingshot_band` 标签，漂浮 `("small", 0.14, {0.9,0.93,1})` | 三件安装效果只有两档：猪皮→`SLINGSHOT_MOD_BONUS_RANGE_1`／`SLINGSHOT_MOD_SPEED_MULT_1`；甩尾与附身共用 `_2` 档（附身直接引用甩尾回调）。[工厂段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L49-L56)、[猪皮](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L23-L31)、[甩尾](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L43-L48)、[附身](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L60-L61) |
| `slingshot_frame_bone`／`_gems`／`_wagpunk_0`／`_wagpunk` | 同上骨架，`frame` 槽用单张 `*_ol` 库存图，bank＝build `slingshot_frames`，打 `slingshot_frame`，漂浮缩放 `{1.1,1,1}`；`usedeferreduninstall = true`，`prefabs` 声明目标弹弓变体 | 安装即 `ReplaceSlingshot`：骨→`slingshot2`、铥矿→`slingshot2ex`、废料 0→`slingshotex`、废料→`slingshot999ex`；卸载时若槽内已无同类框则换回 `slingshot`。[工厂段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L53-L56)、[替换链](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L116-L147)、[骨框](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L161-L171) |
| `slingshot_handle_sticky`／`_jelly`／`_silk`／`_voidcloth` | 同上骨架，`handle` 槽，bank＝build `slingshot_handles`，打 `slingshot_handle`，漂浮缩放 `{0.9,1,1}` | 粘性与蜂王浆共用"装备时加 `nosteal`＋`stickygrip` 标签"的回调；丝质无附加回调；虚空手柄监听持有者头部装备，只有戴 `voidclothhat` 时把 `voidbonusenabled` 置真（弹药虚空加成由它驱动）。[工厂段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L57-L60)、[粘性](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L268-L294)、[蜂王浆](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L298-L300)、[虚空](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L371-L391) |
| `slingshot_frame_gems_blueprint`／`slingshot_handle_voidcloth_blueprint` | **不由本文件注册**：`prefabs/blueprint.lua` 遍历 `AllRecipes`，对满足 `CanBlueprintSpecificRecipe`（无 `nounlock`、无 `builder_tag`、且科技等级 > 0）的配方补一个 `<配方名>_blueprint` | 11 个部件里只有铥矿框（`TECH.ANCIENT_TWO`）与虚空手柄（`TECH.SHADOWFORGING_TWO`）够格；其余 `TECH.NONE` 配方不生成蓝图。[筛选条件](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[生成循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244) |

部件定义表的键就是注册名：`for k, v in pairs(SLINGSHOTPART_DEFS)` 逐条 `MakePart(k, v)` 后 `unpack` 返回（[循环](../../../raw/current/scripts/prefabs/slingshotparts.lua#L99-L103)、[定义表](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L1-L1)）；工厂的落点逐一对应：`slot` 先决定 `bankbuild`（皮筋／框／手柄三套 bank/build），随后同时写入 `slingshot_slot` 与 `swap_build`；`swap_symbol` → `swap_symbol`；`skill` → `REQUIRED_SKILL`；`anim` 只用于 `PlayAnimation`；`prefabs` 仅作 `Prefab()` 的第 4 个依赖表、不落实体字段；`usedeferreduninstall` 与两个回调交给 `containerinstallableitem`（[槽位分档](../../../raw/current/scripts/prefabs/slingshotparts.lua#L47-L61)、[工厂字段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L82-L91)、[依赖表](../../../raw/current/scripts/prefabs/slingshotparts.lua#L96-L96)、[挂组件](../../../raw/current/scripts/prefabs/slingshotparts.lua#L67-L68)）。

名称核验（`chinese_s.po` 逐键读取）：`SLINGSHOTAMMO_CONTAINER`＝"弹药袋"（[L352265](../../../raw/current/scripts/languages/chinese_s.po#L352265)）；皮筋 `_MIMIC`＝"附身弹弓皮筋"（[L352370](../../../raw/current/scripts/languages/chinese_s.po#L352370)）、`_PIGSKIN`＝"猪皮弹弓皮筋"（[L352375](../../../raw/current/scripts/languages/chinese_s.po#L352375)）、`_TENTACLE`＝"甩尾弹弓皮筋"（[L352380](../../../raw/current/scripts/languages/chinese_s.po#L352380)）；框 `_BONE`＝"骨制弹弓框"（[L352390](../../../raw/current/scripts/languages/chinese_s.po#L352390)）、`_GEMS`＝"铥矿弹弓框"（[L352395](../../../raw/current/scripts/languages/chinese_s.po#L352395)）、`_WAGPUNK`＝"加量废料弹弓框"（[L352400](../../../raw/current/scripts/languages/chinese_s.po#L352400)）、`_WAGPUNK_0`＝"废料弹弓框"（[L352405](../../../raw/current/scripts/languages/chinese_s.po#L352405)）；手柄 `_JELLY`＝"蜂王浆弹弓手柄"（[L352410](../../../raw/current/scripts/languages/chinese_s.po#L352410)）、`_SILK`＝"弹弓手柄缠带"（[L352415](../../../raw/current/scripts/languages/chinese_s.po#L352415)）、`_STICKY`＝"粘性弹弓手柄"（[L352420](../../../raw/current/scripts/languages/chinese_s.po#L352420)）、`_VOIDCLOTH`＝"虚空弹弓手柄"（[L352425](../../../raw/current/scripts/languages/chinese_s.po#L352425)）。两个 `_blueprint` 走配方名派生，`.po` 无独立 NAMES 键（显示名由"物品名＋蓝图"拼出）。

## 关键流程

### 弹药袋：收纳与两道门禁

1. **制作门禁**：配方＝`pigskin` 4＋`silk` 6＋`goldnugget` 2，`TECH.NONE`、`builder_skill = "walter_ammo_bag"`（[recipes.lua:250](../../../raw/current/scripts/recipes.lua#L250-L250)）。该技能挂在 `walter_ammo_lock` 之后（锁定条件＝`slingshotammo_crafting` 组已点 **2** 个技能），激活时给角色加 `slingshotammocontaineruser`、取消时移除（[技能定义](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L249-L261)）。`builder_skill` 由 `builder` 组件校验（[判定](../../../raw/current/scripts/components/builder.lua#L876-L877)）。
2. **开启门禁**：袋子 `restrictedtag = "slingshotammocontaineruser"`（[装配](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L83-L90)），与上面技能给的标签是同一个字符串——**没点亮技能的人连自己造出来的袋子也开不了**。
3. **收纳过滤**：`itemtestfn` 只认 `item:HasTag("slingshotammo")`（[布局](../../../raw/current/scripts/containers.lua#L2126-L2130)）。哪些物品带这个标签见 [[reference/prefabs/slingshot-ammo]]（含 `trinket_1` 这类由别的文件打标签的物品）。
4. **自动入袋**：`priorityfn` 与 `itemtestfn` 同函数（[复用](../../../raw/current/scripts/containers.lua#L2130-L2130)）；和本批其它随身容器一样，只有袋子处于打开状态才参与"专用容器"候选（[筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1494)）。
5. **开合与入库**：`OnOpen` 播 `open`、库存图切 `slingshotammo_container_open`、播世界音；`OnClose` 按是否被持有决定播 `close`→`closed` 还是只播 `closed`；收进库存时强制关袋（[开合](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L23-L45)）。

### 部件：从配方到装到弹弓上

1. **获取**：`recipes.lua` 里共 **10 条部件配方**——8 条 `TECH.NONE`＋2 条科技等级非零、带 `station_tag` 的配方（`station_tag` 只筛制作菜单，不是门禁，见 [[reference/prefabs/beargerfur-sack#注册与构造]] 的 `nounlock`／`station_tag` 说明），覆盖 10 个部件；剩下的附身皮筋没有配方。8 条 `TECH.NONE` 是：猪皮＝`pigskin` 1、甩尾＝`coontail` 1＋`tentaclespots` 1、骨框＝`boneshard` 2＋`rope` 1、废料框＝`wagpunk_bits` 2＋`transistor` 1＋`trinket_6` 1、加量废料框＝升级配方 `slingshot_frame_wagpunk_1`（`slingshot_frame_wagpunk_0` 1＋`chestupgrade_stacksize` 1，`product = "slingshot_frame_wagpunk"`）、粘性＝`glommerfuel` 1、蜂王浆＝`royal_jelly` 1、丝质＝`silk` 2；2 条带 `station_tag` 的配方是铥矿框（`thulecite` 2＋`nightmarefuel` 2＋`redgem` 1＋`bluegem` 1，`TECH.ANCIENT_TWO`、`station_tag = "ancient_station"`、`force_hint`）与虚空手柄（`voidcloth` 1，`TECH.SHADOWFORGING_TWO`、`station_tag = "shadow_forge"`、`force_hint`）。`builder_skill` 分别在 `walter_slingshot_modding`／`_bands`／`_frames`／`_handles`（[配方段](../../../raw/current/scripts/recipes.lua#L235-L242)、[站点原型注释](../../../raw/current/scripts/recipes.lua#L243-L245)、[拆解回收](../../../raw/current/scripts/recipes.lua#L1727)）。**附身皮筋的来源是宝箱拟态**：`chest_mimic.lua` 的 `MORPHABLE_ITEMS` 把 `slingshot_band_tentacle` 映射为 `slingshot_band_mimic`，拟态死亡时若背包里有甩尾皮筋，就移除它并把该件设为掉落（[映射](../../../raw/current/scripts/prefabs/chest_mimic.lua#L288-L292)、[死亡掉落](../../../raw/current/scripts/prefabs/chest_mimic.lua#L297-L308)）；`scripts/` 字面检索里，除注册与依赖声明外没有第二处生成 `slingshot_band_mimic` 的代码。
2. **改装入口**：弹弓本体挂 `slingshotmods`，首次开启时生成 `CLASSIFIED` 的隐藏容器 `slingshotmodscontainer`（`install_target = 弹弓`，`skipautoclose = true`）；动作由 `slingshotmodkit` 上的 `slingshotmodder` 转发（[生成](../../../raw/current/scripts/components/slingshotmods.lua#L91-L105)、[容器](../../../raw/current/scripts/prefabs/slingshotmodscontainer.lua#L46-L52)）。三槽布局是**专用槽位**：槽 1 皮筋、槽 2 框、槽 3 手柄，`usespecificslotsforitems = true`、`acceptsstacks = false`、`openlimit = 1`（[布局](../../../raw/current/scripts/containers.lua#L1544-L1577)、[按槽过滤](../../../raw/current/scripts/containers.lua#L1579-L1603)、[择槽执行](../../../raw/current/scripts/components/container.lua#L298-L305)）。另有一条**读档入口**：存档里带配件数据（`data.parts`）时，`slingshotmods:OnLoad` 先 `CreateContainer_Internal` 再 `SetPersistData`，所以隐藏容器可能在**首次打开之前**就已存在；配件随后按存档重建并重新走安装通知（[存读](../../../raw/current/scripts/components/slingshotmods.lua#L207-L221)，重建顺序见 [[reference/components/containerinstallableitem]]）。
3. **进槽校验**：`itemtestfn` 先按 `item.REQUIRED_SKILL` 校验**开启者**是否已激活对应技能（主模拟取 `GetOpeners()[1]`，客户端取本地玩家；读档／换框期间可能没有开启者而跳过），再用 `slot` 匹配 `slingshot_band`／`slingshot_frame`／`slingshot_handle` 标签（[实现](../../../raw/current/scripts/containers.lua#L1579-L1603)）。
4. **安装**：`containerinstallableitem` 监听 `onputininventory`，只认 `containerinst.prefab == "slingshotmodscontainer"`（[资格](../../../raw/current/scripts/prefabs/slingshotparts.lua#L22-L24)）→ `OnInstalled` 调部件的 `oninstalledfn`（[触发](../../../raw/current/scripts/components/containerinstallableitem.lua#L1-L13)、[派发](../../../raw/current/scripts/components/containerinstallableitem.lua#L109-L115)）。皮筋只改 `weapon:SetRange` 与 `projectilespeedmult`（[SetRange](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L15-L21)）；框走 `ReplaceSlingshot`，生成新注册并用 `TransferPartsTo` 搬部件、`TransferAmmo` 搬弹舱内容（[替换](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L106-L147)）；手柄挂标签或监听头部装备。
5. **卸载**：`ondropped` 与 `exitlimbo`（换槽／移动时）触发 `OnUninstalled`；`usedeferreduninstall = true` 的部件会**延后到新件装入后**再卸，共 7 件：四个框＋粘性、蜂王浆（由 `shallowcopy` 继承该字段）、虚空手柄，用来判断"是不是同一类部件"（[开关](../../../raw/current/scripts/components/containerinstallableitem.lua#L27-L35)、[延后](../../../raw/current/scripts/components/containerinstallableitem.lua#L97-L107)）。框卸载时若槽里已无同类框，会再 `ReplaceSlingshot` 换回 `slingshot`。
6. **蓝图变体**：只有铥矿框与虚空手柄的配方满足蓝图生成条件，因此 `slingshot_frame_gems_blueprint`／`slingshot_handle_voidcloth_blueprint` 存在；其余部件配方是 `TECH.NONE`，不生成蓝图（[筛选](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)）。蓝图本身的发放与学习规则归同批蓝图页（本批另建，回执中给出互链建议）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：container（弹药袋） | `WidgetSetup("slingshotammo_container")` 取 6 格与 `itemtestfn`；`restrictedtag` 门禁；`droponopen` 参与专用容器判定 | 仅主模拟；客户端读 replica | [[reference/components/container]]；[装配](../../../raw/current/scripts/prefabs/slingshotammo_container.lua#L83-L90) |
| 组件：container（改装容器） | 三专用槽、`acceptsstacks = false`、`openlimit = 1`、`type = "cooker"`；实体 `CLASSIFIED`、由 `slingshotmods` 生成并父挂弹弓 | 仅主模拟生成；客户端经 `Network:SetClassifiedTarget` 看到 | [[reference/components/container]]、[[reference/components/slingshotmods]]；[布局](../../../raw/current/scripts/containers.lua#L1544-L1577) |
| 组件：containerinstallableitem | 部件侧安装协议：`SetValidContainerFn`（只认改装容器）＋`SetInstalledFn`／`SetUninstalledFn`；监听 `onputininventory`／`ondropped`／`exitlimbo` | 主模拟；`usedeferreduninstall` 改卸载时机 | [[reference/components/containerinstallableitem]]；[监听](../../../raw/current/scripts/components/containerinstallableitem.lua#L47-L49) |
| 组件：inventoryitem | 部件与袋子均可拾取；部件未挂 `stackable`，每件占一格 | 主模拟 | [[reference/components/inventoryitem]]；[部件装配](../../../raw/current/scripts/prefabs/slingshotparts.lua#L86-L87) |
| 组件：clientpickupsoundsuppressor | 部件带此组件，配合 `ReplaceSlingshot` 屏蔽"新弹弓被拾取"的音效 | 双端公共段 | [挂载](../../../raw/current/scripts/prefabs/slingshotparts.lua#L70-L70)、[换弓抑制](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L128-L130) |
| API／数据：`REQUIRED_SKILL` | 部件工厂从定义表 `skill` 写入，进槽与用弓两处校验 | 主模拟进槽校验开启者；`CheckRequiredSkillsForPlayer` 校验用弓者 | [写入](../../../raw/current/scripts/prefabs/slingshotparts.lua#L72-L72)、[用弓校验](../../../raw/current/scripts/components/slingshotmods.lua#L71-L85) |
| API／数据：`swap_symbol`／`swap_build` | 定义表提供换装符号，工厂存到实体供弹弓外观逻辑读取 | 主模拟字段 | [字段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L82-L84)、[取用](../../../raw/current/scripts/components/slingshotmods.lua#L52-L69) |
| 关联 Prefab：`slingshot` 五变体 | 框类安装会 `SpawnPrefab` 对应变体并删除旧弓；变体本身无配方 | 主模拟；换弓后旧弓 `Remove` | [[reference/prefabs/ranged-weapons]]；[替换](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L116-L147) |
| 关联 Prefab：`slingshotparts_fx` | 弹弓侧换件表现，注册在 `prefabs/slingshot.lua`；**不属于本页两文件** | 主模拟生成 | [生成](../../../raw/current/scripts/prefabs/slingshot.lua#L195-L197)、[注册](../../../raw/current/scripts/prefabs/slingshot.lua#L917-L917) |
| 资源 | 三套动画包 `anim/slingshot_bands.zip`／`_frames`／`_handles`；部件库存图按槽位不同（皮筋前后两张、其余单张） | 静态声明；未验证包内容 | [资源表](../../../raw/current/scripts/prefabs/slingshotparts.lua#L3-L20)、[库存图拼接](../../../raw/current/scripts/prefabs/slingshotparts.lua#L28-L36) |

## 典型接入

### 给已有部件追加安装副作用

- 前提与选择：部件效果都走 `containerinstallableitem` 的两个回调字段，postinit 里**包一层**即可保留原效果。`slingshotpart_defs` 的返回表**可以**被 `GLOBAL.require("prefabs/slingshotpart_defs")` 取到（模块末尾 `return defs`），但工厂是在**构造时**把 `def.oninstalledfn`／`onuninstalledfn` 写进实例组件字段的——改表只影响之后构造的实例，改不了已经绑好回调的现存部件；要影响既有实例（含读档重建时的重装），包实例字段更直接（[返回表](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L395-L395)、[构造时绑定](../../../raw/current/scripts/prefabs/slingshotparts.lua#L89-L91)）。
- 生效与撤销：回调只在主模拟被调用（`OnInstalled`／`OnUninstalled` 由主模拟监听的事件触发），因此不需要区分端；读档重建的部件会重新构造，postinit 同样生效，但已在世界中的旧实例不会回溯；卸载模组后新构造的部件回到原回调。
- 原版依据：`OnInstalled` 先调 `oninstalledfn` 再推 `containerinstalleditem` 事件（[派发](../../../raw/current/scripts/components/containerinstallableitem.lua#L109-L115)）；蜂王浆手柄的原效果是"装备时加 `nosteal`／`stickygrip`"（[定义](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L268-L294)）。

```lua
-- modmain.lua：给蜂王浆手柄的安装/卸载追加副作用，保留原有回调
AddPrefabPostInit("slingshot_handle_jelly", function(inst)
    local cii = inst.components.containerinstallableitem
    if cii == nil then
        return
    end

    local original_installed = cii.oninstalledfn
    local original_uninstalled = cii.onuninstalledfn

    cii.oninstalledfn = function(part, slingshot)
        if original_installed ~= nil then
            original_installed(part, slingshot)
        end
        -- 只在服务端执行；换框时 TransferPartsTo 会对每件重发一次 OnInstalled
    end

    cii.onuninstalledfn = function(part, slingshot)
        if original_uninstalled ~= nil then
            original_uninstalled(part, slingshot)
        end
    end
end)
```

- 调整与验证：追加的效果必须**幂等**——换框会重发安装、送修／拆解会跳卸载（`ignoreuninstall`），按"调用次数"累计属性会飘。示例仅做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **误区：注册目录里这 14 条都是本页注册**。14 条＝11 个部件＋2 个 `_blueprint`（蓝图文件生成）＋1 个本体皮肤 `slingshot_bandaged`——后者是**弹弓本体皮肤**（`prefabskins.lua` 的 `slingshot` 列表、`skins_defs_data` 的 `AddRestrictedBuildFromLua`），不是可安装的皮筋（[皮肤清单](../../../raw/current/scripts/prefabskins.lua#L1776-L1782)、[构建登记](../../../raw/current/scripts/skins_defs_data.lua#L3352-L3364)）。
- **边界：部件不可叠加**。工厂没挂 `stackable`，改装容器又设 `acceptsstacks = false`、三槽专用——同一槽只能有一件，多出来的部件留在背包里。
- **边界：技能门禁有两层且对象不同**。进槽时校验的是**开改装容器的人**（无开启者如读档／换框时跳过），用弓时 `CheckRequiredSkillsForPlayer` 再校验**持有者**；"装进去了"不等于"一直能用"（[进槽校验](../../../raw/current/scripts/containers.lua#L1579-L1591)、[用弓校验](../../../raw/current/scripts/components/slingshotmods.lua#L71-L85)）。
- **边界：安装／卸载不保证一一配对**。`TransferPartsTo` 在换框时对新弓逐件重发 `OnInstalled`；`DropAllPartsWithoutUninstalling` 用 `ignoreuninstall` 跳卸载；`usedeferreduninstall` 还会把卸载推迟到新件装好之后（[迁移](../../../raw/current/scripts/components/slingshotmods.lua#L111-L136)、[跳过卸载](../../../raw/current/scripts/components/slingshotmods.lua#L190-L204)）。
- **边界：不是每个部件都有蓝图**。蓝图由 `blueprint.lua` 按"配方有科技等级、无 `nounlock`、无 `builder_tag`"生成，`TECH.NONE` 的部件配方都没有；想让自定义部件也有蓝图，得给它一条非零科技的配方（[条件](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)）。
- **边界：弹药袋不是"万能弹药箱"**。过滤只认 `slingshotammo` 标签；弹药袋本身不可燃、也没有皮肤登记（`prefabskins.lua` 全文件检索无该键），而且 `restrictedtag` 管的是"谁能开"，不管"能装什么"。

## 验证记录

- 源码审阅：2026-11-16，steam-buildid:26474873。实读 `prefabs/slingshotammo_container.lua`（101 行）、`prefabs/slingshotparts.lua`（103 行）、`prefabs/slingshotpart_defs.lua`（395 行）全文，按 `pairs` 循环枚举出 11 个部件注册名；核验 `containers.lua` 的弹药袋布局与改装容器三槽 `itemtestfn`、`containerinstallableitem` 的监听与回调派发、`slingshotmods` 的容器生成／迁移／技能校验、`recipes.lua` 的部件与弹袋配方、`chest_mimic.lua` 的 `MORPHABLE_ITEMS` 与死亡掉落段、`blueprint.lua` 的蓝图筛选与生成循环、`skilltree_walter` 的技能锁与标签、`chinese_s.po` 的 12 个名称键。
- 未覆盖：弹药本身的伤害／命中（归 `slingshot-ammo`）、`slingshotmodkit` 与改装 SG 的动作层（归 ranged-weapons）、`slingshotparts_fx` 表现、`tuning` 里 `SLINGSHOT_MOD_*` 的具体数值复算、蓝图的发放与学习（同批蓝图页）。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/slingshot-ammo]]（弹药族主章节：伤害、命中效果、发射链）
- [[reference/prefabs/ranged-weapons]]（弹弓本体与装备／改装动作侧）
- [[reference/components/containerinstallableitem]]、[[reference/components/slingshotmods]]、[[reference/components/container]]
- [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
