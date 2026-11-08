# 需要复查的 Wiki 页面

以 `raw/archive/build-26474873/scripts` 与 `raw/current/scripts` 为基线。扫描 Wiki 下 2,174 个 Markdown 文件（跳过更新报告与日志），对本轮八个 Lua 路径精确匹配 frontmatter `sources` 及指向 `raw/current/scripts/` 的链接。重点页另从实际消费者和专名反查。

## 重点与联动页

这 9 张页面已完成定点复查，见 [重点复查-01](index.md#重点复查-012026-11-28)。初筛锚点清单与这组页面重合 3 张、4 处链接。另 107 张的 187 处链接已由[锚点复查-02](index.md#锚点复查-022026-11-28)逐条完成。下表保留复查前的核对范围。

| 页面 | 复查类型 | 要核对的内容 | 明细 |
|---|---|---|---|
| [lunarriftmutationsmanager.md](../../reference/components/lunarriftmutationsmanager.md) | 机制与锚点 | 核对主模拟新生成路径的判空分支及两处任务完成事件、存读档行号。已有 NPC 对话分支单独看。 | [component-1](detail-components.md#component-1) |
| [wx78_abilitycooldowns.md](../../reference/components/wx78_abilitycooldowns.md) | 引用迁移 | 两处 `OnUpdate` 旧锚点需定位到新版 `L665–L674`；冷却哈希遍历与 `wx78_abilitycooldowns_update` 的监听语义静态一致。 | [ui-3](detail-ui.md#ui-3) |
| [firepit.md](../../reference/prefabs/firepit.md) | 机制与锚点 | 检查家用炉灶名称、可检索别名、火坑皮肤注册范围及皮肤顺序。热火坑注册和相邻简中键均需复定位。 | [prefab-1](detail-prefabs.md#prefab-1)、[script-1](detail-scripts.md#script-1) |
| [firepit_firebird_puff_fx.md](../../reference/prefabs/firepit_firebird_puff_fx.md) | 引用迁移 | 把 `fx_prefab` 的引用指向后移的火鸟皮肤定义。原火鸟添柴 FX 与家用炉灶要保持按 build 区分。 | [prefab-1](detail-prefabs.md#prefab-1) |
| [playercontroller.md](../../reference/components/playercontroller.md) | 联动抽查 | 若扩写制作 RPC 或皮肤索引说明，按 `product` 与 `name` 两路核对，增加火坑数字索引的版本条件。 | [script-1](detail-scripts.md#script-1) |
| [builder.md](../../reference/components/builder.md) | 联动抽查 | 核对 `skin?` 的稳定名称入口及远端序号与原有 Builder 参数的边界。页面现有菜单／地点分工仍由同一代码支持。 | [script-1](detail-scripts.md#script-1) |
| [halloween-ornaments.md](../../reference/prefabs/halloween-ornaments.md) | 机制补证 | 核对 7–10 号饰品已有图鉴条目与本版补登库存 KV 键的区别，保留原生成与获取条件。 | [script-6](detail-scripts.md#script-6) |
| [turfs.md](../../reference/prefabs/turfs.md) | 机制补证 | 核对 `turf_vent` 的已有地皮／图鉴条目与新增存储键，单独处理该条，避免扩到其他地皮。 | [script-6](detail-scripts.md#script-6) |
| [scrapbook-notes.md](../../reference/prefabs/scrapbook-notes.md) | 联动抽查 | 复查自定义图鉴登记说明中 KV 键、展示数据和教学的边界。五个新增键均不是研究笔记键。 | [script-6](detail-scripts.md#script-6) |

## Lua 源码锚点复查

初次扫描发现 110 张页面的 191 处链接，在两版源码以相同行号取到的文本有差异。以下保留当时的旧坐标以供回查。同页不同来源分别列出，重复引用按出现次数计。4 处归入重点复查-01，另 187 处归入锚点复查-02，均已完结。

### components/lunarriftmutationsmanager.lua

| 页面 | 现有引用坐标 |
|---|---|
| [mutatedwarg.md](../../reference/prefabs/mutatedwarg.md) | `L121–L127` |
| [wagpunk_workstation.md](../../reference/prefabs/wagpunk_workstation.md) | `L121–L128`、`L141–L151` |

### prefabs/skinprefabs.lua

| 页面 | 现有引用坐标 |
|---|---|
| [axe.md](../../reference/prefabs/axe.md) | `L6080–L6105` |
| [explode_small.md](../../reference/prefabs/explode_small.md) | `L10464–L10507` |
| [farm-hoe.md](../../reference/prefabs/farm-hoe.md) | `L6058–L6078` |
| [firepit.md](../../reference/prefabs/firepit.md) | `L5443–L5561` |
| [firepit_firebird_puff_fx.md](../../reference/prefabs/firepit_firebird_puff_fx.md) | `L5477–L5487` |
| [firesuppressor.md](../../reference/prefabs/firesuppressor.md) | `L5671–L5701` |
| [fish_box.md](../../reference/prefabs/fish_box.md) | `L5703–L5721` |
| [furniture-chairs.md](../../reference/prefabs/furniture-chairs.md) | `L11930–L11954` |
| [furniture-tables.md](../../reference/prefabs/furniture-tables.md) | `L10668–L10732`、`L19239–L19303`、`L12029–L12126` |
| [hambat.md](../../reference/prefabs/hambat.md) | `L6295–L6325` |
| [hammer.md](../../reference/prefabs/hammer.md) | `L6327–L6384` |
| [heatrock.md](../../reference/prefabs/heatrock.md) | `L6567–L6596` |
| [hermitcrab_teashop.md](../../reference/prefabs/hermitcrab_teashop.md) | `L6675–L6683` |
| [hermithotspring.md](../../reference/prefabs/hermithotspring.md) | `L6685–L6705` |
| [hermithouse.md](../../reference/prefabs/hermithouse.md) | `L6707–L6748`、`L6852–L6862` |
| [icebox.md](../../reference/prefabs/icebox.md) | `L6955–L6966`、`L6968–L7017` |
| [icebox_coffin_bat_fx.md](../../reference/prefabs/icebox_coffin_bat_fx.md) | `L6955–L6966` |
| [icebox_crystal_fx.md](../../reference/prefabs/icebox_crystal_fx.md) | `L6968–L6978` |
| [icebox_kitchen_fx.md](../../reference/prefabs/icebox_kitchen_fx.md) | `L6980–L6991` |
| [icebox_porcelain_fx.md](../../reference/prefabs/icebox_porcelain_fx.md) | `L6993–L7004` |
| [icebox_victorian_frost_fx.md](../../reference/prefabs/icebox_victorian_frost_fx.md) | `L7006–L7017` |
| [icepack.md](../../reference/prefabs/icepack.md) | `L7019–L7028` |
| [krampus_sack.md](../../reference/prefabs/krampus_sack.md) | `L7206–L7249` |
| [lantern-posts.md](../../reference/prefabs/lantern-posts.md) | `L6630–L6637`、`L6630–L6637` |
| [lantern_crystal_fx_ground.md](../../reference/prefabs/lantern_crystal_fx_ground.md) | `L7319–L7329` |
| [lantern_flower_fx_held.md](../../reference/prefabs/lantern_flower_fx_held.md) | `L7343–L7353`、`L7331–L7341` |
| [lantern_gothic_fx_held.md](../../reference/prefabs/lantern_gothic_fx_held.md) | `L7356–L7366` |
| [lantern_insect_fx_held.md](../../reference/prefabs/lantern_insect_fx_held.md) | `L7369–L7379`、`L7375`、`L7375` |
| [lantern_tesla_fx_held.md](../../reference/prefabs/lantern_tesla_fx_held.md) | `L7424–L7435`、`L7430` |
| [lantern_winter_fx_held.md](../../reference/prefabs/lantern_winter_fx_held.md) | `L7449–L7459`、`L7449–L7459` |
| [lighter.md](../../reference/prefabs/lighter.md) | `L7462–L7538` |
| [lightning_rod.md](../../reference/prefabs/lightning_rod.md) | `L7540–L7592` |
| [lucy.md](../../reference/prefabs/lucy.md) | `L7594–L7603`、`L7605–L7614`、`L7616–L7625`、`L7627–L7636` |
| [magician_chest.md](../../reference/prefabs/magician_chest.md) | `L7683–L7701` |
| [meatrack.md](../../reference/prefabs/meatrack.md) | `L7954–L8038` |
| [mermhouse.md](../../reference/prefabs/mermhouse.md) | `L8050–L8081` |
| [mermwatchtower.md](../../reference/prefabs/mermwatchtower.md) | `L8083–L8105` |
| [mighty_gym.md](../../reference/prefabs/mighty_gym.md) | `L8105–L8114` |
| [moondial.md](../../reference/prefabs/moondial.md) | `L8435–L8444` |
| [multitool_axe_pickaxe.md](../../reference/prefabs/multitool_axe_pickaxe.md) | `L8506–L8515` |
| [mushroom_light.md](../../reference/prefabs/mushroom_light.md) | `L8592–L8643`、`L8539–L8590` |
| [nightlight.md](../../reference/prefabs/nightlight.md) | `L8645–L8654` |
| [nightstick.md](../../reference/prefabs/nightstick.md) | `L8656–L8665` |
| [nightsword.md](../../reference/prefabs/nightsword.md) | `L8667–L8678`、`L8680–L8691`、`L8693–L8704`、`L8706–L8717`、`L8719–L8730` |
| [nightsword_cotl_fx.md](../../reference/prefabs/nightsword_cotl_fx.md) | `L8667–L8678` |
| [nightsword_curve_fx.md](../../reference/prefabs/nightsword_curve_fx.md) | `L8680–L8691` |
| [nightsword_lightsbane_fx.md](../../reference/prefabs/nightsword_lightsbane_fx.md) | `L8693–L8704` |
| [nightsword_sharp_fx.md](../../reference/prefabs/nightsword_sharp_fx.md) | `L8706–L8717` |
| [nightsword_wizard_fx.md](../../reference/prefabs/nightsword_wizard_fx.md) | `L8719–L8730` |
| [opalstaff.md](../../reference/prefabs/opalstaff.md) | `L8446–L8504`、`L8469–L8480`、`L8446–L8504` |
| [phonograph-and-records.md](../../reference/prefabs/phonograph-and-records.md) | `L9993–L10031`、`L9993–L10031` |
| [pickaxe.md](../../reference/prefabs/pickaxe.md) | `L9140–L9214`、`L6102–L6122` |
| [piggyback.md](../../reference/prefabs/piggyback.md) | `L9216–L9247` |
| [pighouse.md](../../reference/prefabs/pighouse.md) | `L9249–L9291` |
| [portable-cookpot.md](../../reference/prefabs/portable-cookpot.md) | `L9417–L9436` |
| [queen-torch.md](../../reference/prefabs/queen-torch.md) | `L9830–L9835` |
| [rabbithouse.md](../../reference/prefabs/rabbithouse.md) | `L9840–L9872` |
| [rabbithouse_yule_glow_fx.md](../../reference/prefabs/rabbithouse_yule_glow_fx.md) | `L9862–L9872` |
| [rainometer.md](../../reference/prefabs/rainometer.md) | `L9939–L9958`、`L18731–L18750` |
| [razor.md](../../reference/prefabs/razor.md) | `L9960–L9991`、`L9960–L9991` |
| [researchlab.md](../../reference/prefabs/researchlab.md) | `L10087–L10095` |
| [resurrectionstatue.md](../../reference/prefabs/resurrectionstatue.md) | `L10510–L10530` |
| [reviver_cupid_beat_fx.md](../../reference/prefabs/reviver_cupid_beat_fx.md) | `L10654–L10666`、`L10554–L10564`、`L10554–L10652` |
| [ruins-bat.md](../../reference/prefabs/ruins-bat.md) | `L10734–L10742`、`L10744–L10753`、`L10755–L10764`、`L10766–L10775` |
| [ruins_cavein_obstacle_rubble_fx.md](../../reference/prefabs/ruins_cavein_obstacle_rubble_fx.md) | `L10087–L10098`、`L10087–L10098` |
| [saltbox.md](../../reference/prefabs/saltbox.md) | `L10860–L10900` |
| [sand_puff.md](../../reference/prefabs/sand_puff.md) | `L8842–L8852` |
| [sculptingtable.md](../../reference/prefabs/sculptingtable.md) | `L10924–L10955` |
| [seafaring_prototyper.md](../../reference/prefabs/seafaring_prototyper.md) | `L10957–L10966` |
| [sewing_mannequin.md](../../reference/prefabs/sewing_mannequin.md) | `L10990–L10999` |
| [signs.md](../../reference/prefabs/signs.md) | `L8159–L8170` |
| [sisturn.md](../../reference/prefabs/sisturn.md) | `L11111–L11141` |
| [spear.md](../../reference/prefabs/spear.md) | `L11415–L11533` |
| [tackle-containers.md](../../reference/prefabs/tackle-containers.md) | `L12196–L12218`、`L12229–L12249`、`L12196–L12218`、`L12229–L12249` |
| [tent.md](../../reference/prefabs/tent.md) | `L12338–L12421`、`L11076–L11109` |
| [tools-misc.md](../../reference/prefabs/tools-misc.md) | `L12423–L12441` |
| [townportal.md](../../reference/prefabs/townportal.md) | `L12865–L12874` |
| [trident.md](../../reference/prefabs/trident.md) | `L13328–L13336` |
| [trophyscale_fish.md](../../reference/prefabs/trophyscale_fish.md) | `L13338–L13358` |
| [umbrella.md](../../reference/prefabs/umbrella.md) | `L13362–L13400`、`L8985–L9003` |
| [w-radio.md](../../reference/prefabs/w-radio.md) | `L13425–L13433` |
| [wardrobe.md](../../reference/prefabs/wardrobe.md) | `L14681–L14752` |
| [whip.md](../../reference/prefabs/whip.md) | `L16961–L16971` |
| [yellowstaff.md](../../reference/prefabs/yellowstaff.md) | `L11783–L11840` |

### prefabskins.lua

| 页面 | 现有引用坐标 |
|---|---|
| [clothing.md](../../reference/prefabs/clothing.md) | `L2026–L2032` |
| [event-weapons.md](../../reference/prefabs/event-weapons.md) | `L1773–L1792` |
| [firesuppressor.md](../../reference/prefabs/firesuppressor.md) | `L855–L860` |
| [fishing-tools.md](../../reference/prefabs/fishing-tools.md) | `L866–L870`、`L1358–L1381` |
| [furniture-tables.md](../../reference/prefabs/furniture-tables.md) | `L1843–L1857`、`L2730–L2747` |
| [glasscutter.md](../../reference/prefabs/glasscutter.md) | `L901–L905` |
| [hats-event.md](../../reference/prefabs/hats-event.md) | `L1303–L1311`、`L1508–L1511`、`L1914–L1937`、`L2170–L2188` |
| [hermithouse-ornament.md](../../reference/prefabs/hermithouse-ornament.md) | `L1046–L1058`、`L1046–L1058` |
| [icepack.md](../../reference/prefabs/icepack.md) | `L1089–L1092` |
| [krampus_sack.md](../../reference/prefabs/krampus_sack.md) | `L1114–L1120` |
| [living-tools.md](../../reference/prefabs/living-tools.md) | `L1447–L1451`、`L933–L935`、`L2247–L2250`、`L1504–L1506` |
| [mermhouse.md](../../reference/prefabs/mermhouse.md) | `L1249–L1254` |
| [mermwatchtower.md](../../reference/prefabs/mermwatchtower.md) | `L1255–L1258` |
| [multitool_axe_pickaxe.md](../../reference/prefabs/multitool_axe_pickaxe.md) | `L1317–L1319` |
| [mushroom_light.md](../../reference/prefabs/mushroom_light.md) | `L1326–L1341` |
| [nightlight.md](../../reference/prefabs/nightlight.md) | `L1342–L1345` |
| [nightstick.md](../../reference/prefabs/nightstick.md) | `L1346–L1349` |
| [phonograph-and-records.md](../../reference/prefabs/phonograph-and-records.md) | `L1551–L1557`、`L1551–L1557` |
| [pighouse.md](../../reference/prefabs/pighouse.md) | `L1440–L1446` |
| [portable-blender.md](../../reference/prefabs/portable-blender.md) | `L1455–L1465` |
| [portable-cookpot.md](../../reference/prefabs/portable-cookpot.md) | `L1455–L1493`、`L1469–L1479` |
| [portable-spicer.md](../../reference/prefabs/portable-spicer.md) | `L1483–L1493` |
| [pouch-bags.md](../../reference/prefabs/pouch-bags.md) | `L1688–L1691`、`L1794–L1799` |
| [queen-torch.md](../../reference/prefabs/queen-torch.md) | `L1518–L1521` |
| [rabbithouse.md](../../reference/prefabs/rabbithouse.md) | `L1522–L1527` |
| [ranged-weapons.md](../../reference/prefabs/ranged-weapons.md) | `L1725–L1759` |
| [ruins-bat.md](../../reference/prefabs/ruins-bat.md) | `L1642–L1647` |
| [seafaring_prototyper.md](../../reference/prefabs/seafaring_prototyper.md) | `L1684–L1687` |
| [slingshot-accessories.md](../../reference/prefabs/slingshot-accessories.md) | `L1725–L1731` |
| [staffs-more.md](../../reference/prefabs/staffs-more.md) | `L1110–L1113`、`L1801–L1803` |
| [staffs.md](../../reference/prefabs/staffs.md) | `L842–L854`、`L963–L968`、`L1093–L1103`、`L1397–L1406`、`L1891–L1896`、`L1093–L1103` |
| [tackle-containers.md](../../reference/prefabs/tackle-containers.md) | `L1870–L1879` |
| [trap-teeth.md](../../reference/prefabs/trap-teeth.md) | `L1969–L1973` |
| [traps.md](../../reference/prefabs/traps.md) | `L1964–L1968` |
| [trophyscale_fish.md](../../reference/prefabs/trophyscale_fish.md) | `L2018–L2025` |
| [voidcloth_boomerang_fx.md](../../reference/prefabs/voidcloth_boomerang_fx.md) | `L2041–L2044` |
| [w-radio.md](../../reference/prefabs/w-radio.md) | `L3006` |
| [walkingplank.md](../../reference/prefabs/walkingplank.md) | `L2056–L2067` |

### skin_assets.lua

| 页面 | 现有引用坐标 |
|---|---|
| [ruins_cavein_obstacle_rubble_fx.md](../../reference/prefabs/ruins_cavein_obstacle_rubble_fx.md) | `L5114–L5115` |

### skin_strings.lua

| 页面 | 现有引用坐标 |
|---|---|
| [nightstick.md](../../reference/prefabs/nightstick.md) | `L2563` |
| [trident.md](../../reference/prefabs/trident.md) | `L3883` |

### skins_defs_data.lua

| 页面 | 现有引用坐标 |
|---|---|
| [coolant.md](../../reference/prefabs/coolant.md) | `L5667` |
| [fertilizer-materials.md](../../reference/prefabs/fertilizer-materials.md) | `L5275–L5291`、`L5275–L5291` |
| [role-tools.md](../../reference/prefabs/role-tools.md) | `L3226–L3229`、`L5833` |
| [slingshot-accessories.md](../../reference/prefabs/slingshot-accessories.md) | `L3290–L3302` |
| [treegrowthsolution.md](../../reference/prefabs/treegrowthsolution.md) | `L5290` |
| [waterplant-planter.md](../../reference/prefabs/waterplant-planter.md) | `L7051` |

### widgets/upgrademodulesdisplay.lua

| 页面 | 现有引用坐标 |
|---|---|
| [wx78_abilitycooldowns.md](../../reference/components/wx78_abilitycooldowns.md) | `L663–L672`、`L663` |

## 仅命中来源声明或无行号链接

这 38 张页面在上述两节之外。只有正文确实依赖本轮变化的键、调用或整个数据集时才需要语义复查。对整文件引用先定位具体证据，页面的 `dst_build` 依据实际复核结果处理。

| 页面 | 命中的 Lua 路径 |
|---|---|
| [playerlightningtarget.md](../../reference/components/playerlightningtarget.md) | `prefabs/skinprefabs.lua` |
| [amulets.md](../../reference/prefabs/amulets.md) | `prefabskins.lua` |
| [armor-boss.md](../../reference/prefabs/armor-boss.md) | `skins_defs_data.lua` |
| [armor-classic.md](../../reference/prefabs/armor-classic.md) | `prefabskins.lua` |
| [backpack.md](../../reference/prefabs/backpack.md) | `prefabs/skinprefabs.lua` |
| [bat_bosshat_fx.md](../../reference/prefabs/bat_bosshat_fx.md) | `prefabs/skinprefabs.lua` |
| [batbat.md](../../reference/prefabs/batbat.md) | `prefabs/skinprefabs.lua`、`skin_strings.lua` |
| [bearger.md](../../reference/prefabs/bearger.md) | `components/lunarriftmutationsmanager.lua` |
| [beargerfur-sack.md](../../reference/prefabs/beargerfur-sack.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [beemine.md](../../reference/prefabs/beemine.md) | `prefabskins.lua` |
| [bookstation.md](../../reference/prefabs/bookstation.md) | `prefabs/skinprefabs.lua` |
| [boomerang.md](../../reference/prefabs/boomerang.md) | `prefabs/skinprefabs.lua` |
| [cane.md](../../reference/prefabs/cane.md) | `prefabs/skinprefabs.lua` |
| [cane_ancient_fx.md](../../reference/prefabs/cane_ancient_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_candy_fx.md](../../reference/prefabs/cane_candy_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_chess_fx.md](../../reference/prefabs/cane_chess_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_harlequin_fx.md](../../reference/prefabs/cane_harlequin_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_rose_fx.md](../../reference/prefabs/cane_rose_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_sharp_fx.md](../../reference/prefabs/cane_sharp_fx.md) | `prefabs/skinprefabs.lua` |
| [cane_victorian_fx.md](../../reference/prefabs/cane_victorian_fx.md) | `prefabs/skinprefabs.lua` |
| [carnival_sparkle_bush.md](../../reference/prefabs/carnival_sparkle_bush.md) | `prefabs/skinprefabs.lua` |
| [character-gear-extra.md](../../reference/prefabs/character-gear-extra.md) | `skins_defs_data.lua` |
| [chesspiece-boss-sculptures.md](../../reference/prefabs/chesspiece-boss-sculptures.md) | `components/lunarriftmutationsmanager.lua` |
| [cookpot.md](../../reference/prefabs/cookpot.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [cooling-fans.md](../../reference/prefabs/cooling-fans.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [critterlab.md](../../reference/prefabs/critterlab.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [critters.md](../../reference/prefabs/critters.md) | `prefabs/skinprefabs.lua` |
| [deck-of-cards.md](../../reference/prefabs/deck-of-cards.md) | `prefabskins.lua` |
| [decor-art-objects.md](../../reference/prefabs/decor-art-objects.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua`、`skin_assets.lua`、`skin_strings.lua` |
| [decor-tableware.md](../../reference/prefabs/decor-tableware.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua`、`skin_assets.lua`、`skin_strings.lua` |
| [dragonflychest.md](../../reference/prefabs/dragonflychest.md) | `prefabs/skinprefabs.lua` |
| [dragonflyfurnace.md](../../reference/prefabs/dragonflyfurnace.md) | `prefabs/skinprefabs.lua` |
| [endtable.md](../../reference/prefabs/endtable.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [homesign.md](../../reference/prefabs/homesign.md) | `prefabs/skinprefabs.lua`、`prefabskins.lua` |
| [voidcloth_scythe.md](../../reference/prefabs/voidcloth_scythe.md) | `prefabs/skinprefabs.lua` |
| [waxed-plant-transplants.md](../../reference/prefabs/waxed-plant-transplants.md) | `prefabs/skinprefabs.lua` |
| [waxed-transplanted-plants.md](../../reference/prefabs/waxed-transplanted-plants.md) | `prefabs/skinprefabs.lua` |
| [wortox-nabbag.md](../../reference/prefabs/wortox-nabbag.md) | `prefabskins.lua` |

扫描比较的是本轮八个 Lua 文件的链接行段。重点页涵盖定向查到的内联位置说明。全量自由文本行号、其他版本的既有漂移与本地化文件的逐语种引用影响仍待核验。
