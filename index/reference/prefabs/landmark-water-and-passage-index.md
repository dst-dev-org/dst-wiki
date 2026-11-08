---
title: "水域、船具与通道"
created: "2026-11-21"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 水域、船具与通道

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/grotto-pools|玻璃绿洲与小玻璃绿洲（grotto_pool_big、grotto_pool_small）]] | 大小池可取水。大池有装饰瀑布和四个可挖矿体，小池随机生成两种可挖瀑布之一。旧档补建月亮蘑菇林时另可直接放置一型。挖空的矿体与小瀑布在洞穴满月标记变化时掷恢复 | 玻璃绿洲、小玻璃绿洲、玻璃绿洲取水、玻璃绿洲挖矿、玻璃绿洲瀑布、可挖小瀑布、grotto_pool_big、grotto_pool_small、grotto_moonglass_1、grotto_moonglass_3、grotto_moonglass_4、grotto_waterfall_big、grotto_waterfall_small1、grotto_waterfall_small2 / active |
| [[reference/prefabs/adventure-portal|麦斯威尔之门（adventure_portal）]] | 保留测试房间、旧布局及冒险确认脚本；工厂创建后隐藏并排移除，旧确认引用当前 Lua 未定义的 StartAdventure | 麦斯威尔之门、冒险模式入口、AdventurePortalLayout、adventure_portal / active |
| [[reference/prefabs/hot-spring|温泉（hotspring）]] | 月岛温泉平时可取水。投沐浴球时，满月夜（`isfullmoon` 为真）直接玻璃化，其余时间开启泡澡。激活的泉遇满月夜也会玻璃化，可挖月光玻璃，挖空须等下一次月相变化才排补水 | 温泉、月岛温泉、温泉泡澡、温泉玻璃化、温泉补水、hotspring / active |
| [[reference/prefabs/pond-and-oasis|池塘与绿洲湖]] | 地表蛙塘与蚊塘积雪冻融，洞穴塘常态钓活鳗鱼、酸化采硝石。地表池塘生成池边植物，洞穴池塘生成水藻，附生布局由宿主保存。绿洲湖随沙暴充水，可取水、钓鱼或起皱的包裹 | 池塘、洞穴池塘、池边植物、marsh_plant、水藻、pond_algae、酸化池塘、硝石堆、绿洲湖、绿洲钓鱼、绿洲湿袋 / active |
| [[reference/prefabs/ocean-world-resources|海上资源地标：盐堆、海蚀柱与海骨]] | 盐堆跨档掉盐晶和石头，挖空可原位恢复。地表新图的海浪区与粗糙海域可抽取各自的定位标记，保留的标记按匹配地皮尝试生成海蚀柱簇。柱体挖尽掉四块石头，也可用插穗换成海芽。月岛海骨敲尽掉骨头碎片 | 盐堆、海蚀柱、海骨、盐堆再生、海蚀柱生成器、海蚀柱在哪生成、海蚀柱种海草、海骨怎么敲、saltstack、seastack、seastack_spawner_rough、seastack_spawner_swell、dead_sea_bones / active |
| [[reference/prefabs/ocean-tree-pillar#注册与构造|大树干（watertree_pillar）与催长型树干（oceantree_pillar）]] | 大树干有树冠范围。合格船撞且冷却到期可落小件和有库存的树果，并尝试补藤；拦雷另走小件掉落。催长型树干由高株疙瘩树完成四次树果酱冷却后替换而来，简中名「高出平均值的树干」，可砍伐；无树果库存，也不接收茧的补巢事件 | 大树干、大树干撞树、大树干掉果、大树干补藤、大树干避雷、watertree_pillar、催长型树干、oceantree_pillar / active |
| [[reference/prefabs/cave-passages|洞穴入口、楼梯与通用迁移门户]] | 堵口采尽后保留门户编号与绑定并换成开口。跨分片按目标分片、来源分片和接收号关联。自动化朋友传送门由控制台命令创建，可自动绑定；初始化分配本地编号时会一并写接收号。收端找不到对应门时走坐标或分片出生点。堵口挖通传递同主题开口皮肤，开口和楼梯各有注册 | 被堵住的洞穴、洞穴、被堵住的陷洞、楼梯、洞穴入口、洞穴出口、洞穴分片迁移、地表洞穴配对、自动化朋友传送门、通用迁移门户、c_migrationportal、cave_entrance、cave_entrance_open、cave_entrance_ruins、cave_exit、migration_portal / active |
| [[reference/prefabs/cave-retrofit-teleporters|洞穴旧档补建虫洞]] | 档案馆与喷气孔迁移先写地图标记，洞穴初始化再尝试配对免理智消耗的普通虫洞。自动选点失败可保留标记供人工指定，已保存的迁移不会自动重试 | 洞穴旧档补建虫洞、档案馆补建虫洞、喷气孔补建虫洞、洞穴迁移虫洞没有生成、retrofit_archiveteleporter、retrofit_fumaroleteleporter / active |
| [[reference/prefabs/wormholes|虫洞与生病的虫洞]] | 普通虫洞同分片互指并读档绑定；玩家跳入默认扣 15 理智，投物先落地再尝试传送，失败有回退。限次虫洞的旧布局按阻隔节点写互指记录，载入缺次数字段得 0，出口仍可启用；玩家用尽会禁用两端，抵达后的完成事件处理退场。普通虫洞六款皮肤更换本体与地图图标 | 虫洞、普通虫洞、虫洞配对、虫洞传送、虫洞理智、虫洞投物、虫洞无目标、生病的虫洞、限次虫洞、一次性虫洞、WormholeOneShot、wormhole、wormhole_limited_1 / active |
| [[reference/prefabs/ocean-whirlpools|海上漩涡与漂浮物]] | 巨型漩涡按洞穴分片状态开放，焦点请求玩家迁移和可迁移物品转移，船受损。洞穴漂浮物可翻找接收的物品。腿靴生成两端配对的小漩涡，转移整船，落点受阻时搜索附近水面 | 巨型漩涡、海洋漂浮物、漩涡传送门、漩涡去洞穴、小漩涡传船、漩涡出口受阻、oceanwhirlbigportal、oceanwhirlbigportalexit、oceanwhirlportal / active |
| [[reference/prefabs/tentacle-passages|硕大的泥坑（tentacle_pillar_hole）]] | 触手柱缩回生成泥坑并保留配对。普通两端成洞才开放跳入与投递，回升检查须到期且两端均无传送占用 | 硕大的泥坑、触手柱通道、洞穴触手传送、泥坑投掷物品、触手柱再出现、tentacle_pillar_hole / active |
| [[reference/prefabs/multiplayer-portal|绚丽之门与天体传送门]] | 固定出生模式的新角色登场。用具开工，交齐紫色月眼与月岩后升级。地表成品收月岩雕像重选角色。作祟复活另由世界设置开启 | 绚丽之门、绚丽之门施工态、天体传送门、绚丽之门怎么升级、天体传送门换角色、出生门复活、multiplayer_portal、multiplayer_portal_moonrock_constr、multiplayer_portal_moonrock / active |
| [[reference/prefabs/telelocator-focus|传送焦点（telebase）]] | 预览带三个本地装饰，配方查三点同平台，建成才生成宝石座。法杖优先选三紫宝石焦点并可碎宝石，覆盖坐标时仍可保留焦点结算。三碎片开放地图目的地，传送扣手持碎片。焦点与宝石座 4 对皮肤，建成时传给新座 | 传送焦点、传送焦点宝石、传送焦点消耗、传送焦点紫宝石、传送焦点宝珠碎片、telebase、telebase_placer / active |
| [[reference/prefabs/vault-layout-and-passage|宝库布局标记、边界碰撞与无效地砖]] | 洞穴载入时按完成记录装配大厅和内层静态布局。八标记参与虚室校验和路标定位，两套常驻网格承担角色边界碰撞。净化房标记参与同一虚室集内点传送的地砖连通判定 | vaultmarker_lobby_center、vaultmarker_lobby_to_archive、vaultmarker_lobby_to_vault、vaultmarker_vault_center、vaultmarker_vault_east、vaultmarker_vault_north、vaultmarker_vault_south、vaultmarker_vault_west、vaultcollision_lobby、vaultcollision_vault、vault_invalidtile、宝库布局标记、宝库边界碰撞、宝库无效地砖、宝库什么时候生成、宝库虚室复进、净化房传送寻路 / active |
| [[reference/prefabs/resurrectionstone|试金石（resurrectionstone）]] | 玩家鬼魂作祟未用且已激活的试金石。实际复活才记当前分片已用并掉材料。通常 20 秒充能，有实体阻挡时重试。试金石两款皮肤切换本体外观 | 试金石、试金石复活、试金石怎么用、试金石冷却、试金石能用几次、resurrectionstone / active |
| [[reference/prefabs/boat-waterpump-and-winch|消防泵与夹夹绞盘（waterpump、winch）]] | 消防泵在船上持续操作时排水弹，按实际落点灭火。绞盘下降途中按线长检查目标深度，到底可从水下载体取回原物；收爪后可取物或卸下。偷盗绞盘皮肤 | 消防泵、夹夹绞盘、绞盘、消防泵怎么灭火、绞盘怎么打捞、绞盘怎么卸货、waterpump、winch、waterpump_placer、winch_placer、underwater_salvageable、水下打捞载体 / active |
| [[reference/prefabs/monkey-island-landmarks|穴居猴桶与月亮码头地标]] | 洞穴穴居猴桶受击放猴，锤尽掉落；岛上猴子柱照明，损坏的机器可锤拆，非自然传送门有周期吐物及月熠事件。新世界码头支线读岛中心、方向和安全范围，旧档迁移直接放预制布局 | 穴居猴桶、猴子柱、非自然传送门、损坏的机器、月亮码头地标、猴岛传送门吐什么、向非自然传送门交月熠、猴岛废料怎么获得、monkeybarrel、monkeypillar、monkeyisland_portal、monkeyisland_portal_debris、monkeybarrel_ruinsrespawner_inst、monkeybarrel_spawner、monkeyisland_center、monkeyisland_direction、monkeyisland_dockgen_safeareacenter / active |

返回 [[index/reference/prefabs/landmark-index|地标与世界物件]]。
