# 26797476 → 27075228 知识页定向复核

2026-12-12 按变化区间和使用条件复核 44 页。表内行号默认对应 27075228。保留早期版号的页面仅核对相关结论，不能将其他章节或旧实测记录视为本版已验证。完整统计见[核验结果与限制](index.md#核验结果与限制)。

## 命中差异块的 36 页

| 知识页 | 核验版本 | 结论与依据 |
|---|---|---|
| [cookbook/character-skins-and-skilltree](../../cookbook/character-skins-and-skilltree.md) | 26797476 → 27075228 | 背包首项改为 backpack_advent，核对物品回调、角色形态和技能标题。prefabskins.lua L161–166、prefabs/skinprefabs.lua L1199–1206、L18199–18206，strings.lua L17682–17693。 |
| [reference/components/brush](../../reference/components/brush.md) | 保留 26335394 | 刷子有皮肤 build 时穿脱向持有者发送皮肤名，刷毛与攻击消耗未改。prefabs/brush.lua L7–26、55–73。 |
| [reference/components/papereraser](../../reference/components/papereraser.md) | 保留 26474873 | 制图桌标签先于 pristine，主模拟挂擦纸组件。光晕不改变擦纸动作。prefabs/cartography_prototyper.lua L101–122、146–147，actions.lua L3931–3939。 |
| [reference/components/playercontroller](../../reference/components/playercontroller.md) | 26797476 → 27075228 | 火坑首项为 firepit_advent，旧序号加一。prefabskins.lua L842–857、L3057–3062，菜单按 product、放置按 name 编码，networkclientrpc.lua L947、984 对应解码。 |
| [reference/components/specialeventsetup](../../reference/components/specialeventsetup.md) | 保留 26335394 | 主项初始 none、额外表为空。上次有万圣夜且本次移除才关闭。constants.lua L858–859、L1114–1123，components/specialeventsetup.lua L303–322。 |
| [reference/mechanisms/core/configuration-versioning](../../reference/mechanisms/core/configuration-versioning.md) | 26797476 → 27075228 | 界面版本为 43.17_188，默认调试分组 188，新增两种胡须排除项。versioning.lua L76–80、versioning_prefabs.lua L6、versioning_skins.lua L4、debugcommands.lua L5316–5335。 |
| [reference/prefabs/armor-classic](../../reference/prefabs/armor-classic.md) | 保留 26474873 | 语义修订，木甲首位新增礼品包装木甲，只有第 2–5 款列配对鳞甲（skinprefabs.lua L1034–1100，prefabskin.lua L1379–1380）。源码链接替换或新增 10 处，终稿 145 处。 |
| [reference/prefabs/axe](../../reference/prefabs/axe.md) | 保留 26474873 | 语义修订，goldenaxe_advent（薄荷金斧头）居 goldenaxe 首位，沿用持握回调，未触发拟真皮肤分支（skinprefabs.lua L6204–6212，prefabskin.lua L914–923）。源码链接替换或新增 11 处，终稿 81 处。 |
| [reference/prefabs/backpack](../../reference/prefabs/backpack.md) | 保留 26474873 | 语义修订，圣诞大礼包居首，Loyal，同名 build，修正误引的背包本体名称（skinprefabs.lua L1199–1207，skins_defs_data.lua L111，chinese_s.po L339060–339062）。源码链接替换或新增 15 处，终稿 58 处。 |
| [reference/prefabs/boomerang](../../reference/prefabs/boomerang.md) | 保留 26474873 | 语义修订，槲寄镖居首，与旧三款共用外观初始化和本体飞行路径（skinprefabs.lua L2619–2627，boomerang.lua L12–45）。源码链接替换或新增 5 处，终稿 83 处。 |
| [reference/prefabs/campfires](../../reference/prefabs/campfires.md) | 保留 26474873 | 语义修订，新增拐杖糖营火，改写首项 fxdata 并 FixFX 重绑已挂接火焰，后续生成也读配置（prefabskin.lua L2414–2447，burnable.lua L496–558）。源码链接替换或新增 8 处，终稿 92 处。整段改写。 |
| [reference/prefabs/candybag](../../reference/prefabs/candybag.md) | 保留 26335394 | 新进程默认不降糖果袋科技，额外万圣夜仍可解锁。constants.lua L858、L1311，simutil.lua L624–659，核对布景及 CANDYBAG 译名。补入挂饰及杂件链接。 |
| [reference/prefabs/cartographydesk](../../reference/prefabs/cartographydesk.md) | 保留 26474873 | 礼尚往来制图桌的光晕仅在非预览且未烧焦时挂载，受击后回 idle，燃尽移除，皮肤清除未显式移除。prefabskin.lua L1086–1101，prefabs/cartographydesk_advent_glow_fx.lua L1–31，prefabs/cartography_prototyper.lua L24–37、45–50、124–138。补图鉴页擦除回链。 |
| [reference/prefabs/critters](../../reference/prefabs/critters.md) | 保留 26474873 | 仅锚点与核验说明，小木牌与盆栽插入库存表，25 对宠物与载体映射及回调均不变（skins_defs_data.lua L4730–4923，prefabskin.lua L2482–2484）。源码链接替换或新增 86 处，终稿 186 处。 |
| [reference/prefabs/decor-tableware](../../reference/prefabs/decor-tableware.md) | 保留 26474873 | 语义修订，邻接的留声机回调换基础 build，两件摆件的回调不变。校正十二个既有译名锚点（prefabskin.lua L300–317，chinese_s.po L395310–395367）。源码链接替换或新增 21 处，终稿 96 处。 |
| [reference/prefabs/endtable](../../reference/prefabs/endtable.md) | 保留 26474873 | 语义修订，endtable_advent 排首位，granted_items 列出 stagehand_advent，补齐古董茶几译名范围（skinprefabs.lua L4682–4762，chinese_s.po L396120–396152）。源码链接替换或新增 5 处，终稿 63 处。 |
| [reference/prefabs/event-dependencies](../../reference/prefabs/event-dependencies.md) | 26797476 → 27075228 | 新进程默认 special 后端集合为空，前端和全局固定表取 none，世界可另开额外活动。constants.lua L858–859、L893–895，gamelogic.lua L173–179、L365–373。复核活动译名及加载项。补入建炉与盛宴树送礼入口。 |
| [reference/prefabs/farm-crops-staple](../../reference/prefabs/farm-crops-staple.md) | 保留 26474873 | 作物表求值时初始无活动则生南瓜为 10 天，后续启用万圣夜不回改。prefabs/veggies.lua L56、gamelogic.lua L300–302、L364–373、L1041–1042。核对九个名称键。 |
| [reference/prefabs/farm-hoe](../../reference/prefabs/farm-hoe.md) | 保留 26474873 | 语义修订，golden_farmhoe_advent（薄荷金园艺锄）居 golden_farm_hoe 首位，沿用持握回调，未触发拟真皮肤分支（skinprefabs.lua L6172–6180，prefabskin.lua L900–909）。源码链接替换或新增 11 处，终稿 82 处。 |
| [reference/prefabs/firepit](../../reference/prefabs/firepit.md) | 26797476 → 27075228 | 语义修订，节庆壁炉居首，家用炉灶移至第二，附加 -30 叠加 25 后挂点 Y 为 -5（skinprefabs.lua L5537–5555，burnable.lua L522–528，firepit.lua L199）。源码链接替换或新增 14 处，终稿 78 处。整段改写。 |
| [reference/prefabs/halloween-ornaments](../../reference/prefabs/halloween-ornaments.md) | 26797476 → 27075228 | 语义修订，默认主活动改为 NONE，额外活动仍可开启万圣夜。活动外读档不恢复三种变体怪的专属掉落，落叶堆管理器可重新登记留存的堆，扫取不查活动。图鉴签名变化不改桶号（constants.lua L858–859、L1095–1097，pigman.lua L709–719，merm.lua L717–725，bunnyman.lua L325–340，lootdropper.lua L1–19、L173–211，leafpilemanager.lua L191–215，skins_defs_data.lua L5351–5353）。源码链接替换或新增 25 处，终稿 80 处。获取渠道导语整段改写。 |
| [reference/prefabs/hats-environment](../../reference/prefabs/hats-environment.md) | 保留 26474873 | 语义修订，猫帽、贝雷帽、冬帽各新增一项置首，冬青果贝雷帽未配穿戴声。灌木丛帽、草帽及护目镜仅列皮肤关联（skinprefabs.lua L2894–2929、L3061、L3925–3935、L12418–12464、L14219、L18939，prefabskin.lua L1424–1443）。源码链接替换或新增 77 处，终稿 261 处。 |
| [reference/prefabs/houndwarning_lvl1](../../reference/prefabs/houndwarning_lvl1.md) | 保留 26474873 | Steam 首次前端加载、同前端重读及切入后端见 gamelogic.lua L1214、L234–237、L200–205、L300–302。11 个工厂均在 prefablist.lua（L330、577、756、787、924、1125、1134、1183、1404、1487、1552）。预警枚举不变，29 个注册仍无独立简中名称键。 |
| [reference/prefabs/living-tools](../../reference/prefabs/living-tools.md) | 保留 26474873 | 六个基础对象共十四款皮肤，节庆刷子覆盖持握符号，薄荷金干草叉未命中隐形分支。prefabs/skinprefabs.lua L2661–2670、6268–6276，prefabs/brush.lua L7–26，prefabskin.lua L947–956。 |
| [reference/prefabs/phonograph-and-records](../../reference/prefabs/phonograph-and-records.md) | 保留 26474873 | 留声机 bank 不变，动画包与默认 build 改为 decor_phonograph。七款机身皮肤、五款唱片皮肤，冬季盛宴用 songToPlay_skin。prefabs/phonograph.lua L1–6、94–101、149–151，prefabs/skinprefabs.lua L3717–3791、10242–10290，prefabskin.lua L316–317、2984–3018。 |
| [reference/prefabs/pickaxe](../../reference/prefabs/pickaxe.md) | 保留 26474873 | 语义修订，goldenpickaxe_advent（薄荷金鹤嘴锄）居 goldenpickaxe 首位，沿用持握回调，未触发拟真皮肤分支（skinprefabs.lua L6236–6244，prefabskin.lua L958–967）。源码链接替换或新增 9 处，终稿 68 处。 |
| [reference/prefabs/pighouse](../../reference/prefabs/pighouse.md) | 保留 26474873 | 语义修订，新增巨型姜饼猪屋，窗与覆雪分开判存，译名覆盖至乡村小屋（skinprefabs.lua L9457–9509，prefabskin.lua L2105–2122）。源码链接替换或新增 6 处，终稿 59 处。 |
| [reference/prefabs/potted-plants](../../reference/prefabs/potted-plants.md) | 保留 26474873 | 语义修订，蕨类列表首增三款迷你树盆栽，各用独立 build，pottedfern_advent 的 granted_items 列出同系列的 2、3（skinprefabs.lua L9819–9848，prefabskin.lua L1900–1909）。源码链接替换或新增 9 处，终稿 43 处。 |
| [reference/prefabs/rabbithouse_yule_glow_fx](../../reference/prefabs/rabbithouse_yule_glow_fx.md) | 保留 26474873 | 光晕仅主模拟随机设帧，宿主清皮肤、燃尽均移除。纠正两处旧译名错链。prefabs/rabbithouse_yule_glow_fx.lua L16–31，prefabs/rabbithouse.lua L177–190、250–253，prefabskin.lua L1796–1803，languages/chinese_s.po L348515–348517、406775–406777。 |
| [reference/prefabs/shovel](../../reference/prefabs/shovel.md) | 保留 26474873 | 语义修订，goldenshovel_advent（薄荷金铲子）居 goldenshovel 首位，沿用持握回调，未触发拟真皮肤分支（skinprefabs.lua L6289–6297，prefabskin.lua L980–989）。源码链接替换或新增 9 处，终稿 70 处。 |
| [reference/prefabs/signs](../../reference/prefabs/signs.md) | 保留 26474873 | 语义修订，节庆小木牌三态共用 minisign_advent 与 sign_mini_advent（skinprefabs.lua L8335–8365，prefabskin.lua L2585–2629）。源码链接替换或新增 10 处，终稿 57 处。 |
| [reference/prefabs/stage-performers](../../reference/prefabs/stage-performers.md) | 保留 26474873 | 语义修订，舞台之手新增节日潘趣，取 endtable_advent 的 build，七组配对声明无法证明已发放（skinprefabs.lua L4682–4761、L11995–12004，skins_defs_data.lua L4974–4980）。源码链接替换或新增 9 处，终稿 74 处。 |
| [reference/prefabs/torch](../../reference/prefabs/torch.md) | 保留 26474873 | 十五款火炬皮肤，拐杖糖火炬在装备、抛出时按映射生成 torchfire_advent。prefabskins.lua L1979–1996，prefabs/skinprefabs.lua L12900–12910，prefabs/torch.lua L145–158、279–297。 |
| [reference/prefabs/turfs](../../reference/prefabs/turfs.md) | 26797476 → 27075228 | 语义修订，签名参数变化只涉及缺少 AddScrapbook0Key 的分支，turf_vent 仍登记在 15 号桶，40 个名称核对一致（skins_defs_data.lua L5351–5353、L6983，strings.lua L19109）。源码链接替换或新增 13 处，终稿 113 处。 |
| [reference/prefabs/winter-feast-oven](../../reference/prefabs/winter-feast-oven.md) | 26797476 → 27075228 | 默认无活动，额外冬季盛宴仍降低建炉科技。recipes.lua L1424、simutil.lua L624–659，核对 WINTERSFEASTOVEN 译名。 |
| [reference/prefabs/winter-feast-trees](../../reference/prefabs/winter-feast-trees.md) | 26797476 → 27075228 | 默认无活动，复核树盆科技、送礼排程与惊喜生成及两项译名。recipes.lua L1426、prefabs/winter_tree.lua L505、prefabs/forest.lua L684–686。 |

## 历史漂移的 4 页

| 知识页 | 核验版本 | 结论与依据 |
|---|---|---|
| [reference/prefabs/bearger](../../reference/prefabs/bearger.md) | 保留 26474873 | 两形态译名不变，地陷仍无独立译名。components/lunarriftmutationsmanager.lua L75–92、L104–111 按表去重，移位后仍持引用才调用转向及对话。补入雕塑配方与熊皮链接。 |
| [reference/prefabs/chesspiece-boss-sculptures](../../reference/prefabs/chesspiece-boss-sculptures.md) | 保留 26474873 | 核对 17 款名称、配方及草图模板。components/lunarriftmutationsmanager.lua L75–89、L104–111 的登记及移位检查不控制三种变异草图入表，见 prefabs/warg.lua L159、L779–780 等。晶体独眼巨鹿译名移至 L341205–341212，克劳斯移至 L341290–341297。 |
| [reference/prefabs/mutatedwarg](../../reference/prefabs/mutatedwarg.md) | 保留 26474873 | 核对附身座狼译名和加载项。components/lunarriftmutationsmanager.lua L75–89、L104–111、L123–130 的移位检查不改变旺普已败时的领奖分支与集齐三种后清表条件。补入变异雕塑草图掉落入口。 |
| [reference/prefabs/wagpunk_workstation](../../reference/prefabs/wagpunk_workstation.md) | 保留 26474873 | 核对站点与配方译名、科技及任务事件。components/lunarriftmutationsmanager.lua L123–130、L143–153 领奖与读档均可发事件，components/wagpunk_arena_manager.lua L843–848 只在首次置位时排队。 |

## 平移组中追加精审的 4 页

| 知识页 | 核验版本 | 结论与依据 |
|---|---|---|
| [reference/prefabs/icebox](../../reference/prefabs/icebox.md) | 26797476 → 27075228 | 糖霜冰箱走持续霜气槽，关闭、移除或清皮肤时 Kill，当前动画结束再播 pst，额外等两帧移除。prefabskin.lua L3730–3792，prefabs/icebox_advent_fx.lua L8–48，prefabs/skinprefabs.lua L7119–7129。 |
| [reference/prefabs/mapscroll](../../reference/prefabs/mapscroll.md) | 保留 26474873 | 制图科技和配方未变，制作只尝试记图，失败仍交付。prefabs/cartography_prototyper.lua L119–122，recipes.lua L817，prefabs/mapscroll.lua L8–10，components/maprecorder.lua L45–66。 |
| [reference/prefabs/scrapbook-page](../../reference/prefabs/scrapbook-page.md) | 保留 26474873 | 纠正擦纸目标为制图桌 cartographydesk，受 fire 与 burnt 限制，按页回收莎草纸。prefabs/cartography_prototyper.lua L117、146，actions.lua L3931–3939，components/erasablepaper.lua L12–17、31–53。特殊页表仍空。 |
| [reference/prefabs/torchfire-variants](../../reference/prefabs/torchfire-variants.md) | 26797476 → 27075228 | 十三个共用火焰注册。拐杖糖火炬使用三路粒子、纵偏移 −130，专服跳过粒子，照明沿用独立光源。prefabs/torchfire_advent.lua L34–82、151–201、248–252，prefabs/torchfire_common.lua L66–116。 |
