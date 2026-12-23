---
title: "船体、航海设施与信号（暂行索引）"
created: "2026-11-18"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 船体、航海设施与信号（暂行索引）

10 页（两件桅杆升级合页介绍）：船体与收放状态、航海设施及升级物、灯与信号。注册级澄清：`boat` 系 22 注册＝7 船体（蟹王战海冰计为 `boat_ice` 变体）＋3 kit＋8 碰撞实体＋1 部署阻挡＋3 placer；`yotd_boats.lua` 实注册全为 `dragonboat_*` 族（文件名≠注册名）；`oceanfishableflotsam` 双形态双注册（water 形态为文件首注册）；`mast_broken` 随 mast 页正文承载，`mast.lua` 与 `mast_broken.lua` 构造 7 个实体注册（含破损桅）和 3 个放置预览；两枚信号弹的 placer 为死注册；`floatinglanternfire` 经包装工厂注册（字面检索漏），其与 `floatinglantern_shadow` 的主归属分别在 fire 与 lunarrift_terraformer_visual 两既有页（天灯页互链）。跨页共享主章节：船体承载见 [[reference/prefabs/boat#承载与上船接入|boat·承载与上船接入]]，桅杆挂载件接入见 [[reference/prefabs/mast#挂载件接入协议共享主章节|mast·挂载件接入协议]]。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/boat|船体本体、碰撞对象、船沿与货舱]] | 船套装部署、平台承载与上船。玩家碰撞随平台或本地移动预测维护，物品碰撞随船物理启停；冰船阻挡部署，六种船沿随船播放动画。古董船十六格货舱在套装部署时延时显现，随船沉没时卸货。含漏水与修补。木船与草筏套装皮肤及跳板同步 | 船、船体、木船、草筏、古董船、海盗单桅帆船、水獭掠夺者草筏、海冰、船套装、boat_ice_crabking、漏水、沉没、上船、挂载、船沿、船缘、船体碰撞、玩家阻挡、物品阻挡、冰船部署阻挡、boat_ancient_container、货舱、古董船货舱 / active |
| [[reference/prefabs/oceanice-damage|海冰损伤标记（oceanice_damage）]] | 地表海冰管理器按瓦片剩余血量更新三档裂纹，补满或瓦片销毁时移除，读档按血量重建。修理回调读取材料的固定修复值，普通冰块只有补鲜标签，无法通过常规右键候选 | oceanice_damage、海冰损伤标记、海冰瓦片血量、海冰损伤裂纹、海冰修理 / active |
| [[reference/prefabs/icefishing-hole|冰钓洞（icefishing_hole）]] | 大霜鲨竞技场铺冰后生成。洞口提供海钓用虚拟海面，管理器尝试挂鱼并累计收鱼；开战时移除冰洞，指定旧档可补建 | icefishing_hole、冰钓洞、大霜鲨钓鱼点、冰钓洞怎么钓鱼 / active |
| [[reference/prefabs/walkingplank|跳板、古董跳板与龙鳞跳板（walkingplank 族）]] | 四种跳板由船体生成并父挂，龙蝇船和竞速影船共用龙鳞跳板。查伸缩与走上候选、弃船占用校验及成功弃船后两秒交互锁。随船下水与读档恢复皮肤 | 跳板、古董跳板、龙鳞跳板、船踏板、跳板伸缩、走上跳板、弃船、walkingplank / active |
| [[reference/prefabs/boat-leak|漏洞（boat_leak）]] | 固定点与事件漏洞的生成、压住暂缓失血、补漏门禁与扣料；海带补丁按切态时状态计时，到期先恢复伤害结算状态；固定与动态漏洞分路读档 | boat_leak、漏洞、船体漏点、船漏水、踩住漏点、海带补丁回漏 / active |
| [[reference/prefabs/boatfragments|船碎片（boatfragment03、boatfragment04、boatfragment05）]] | 静态海面障碍，来自森林危险海域初始布置、旧档补填或海上漂浮物生成器；生成器产物约 3–4 个游戏日后沉没，未燃烧时锤拆得 1 块可拾取的木板 | 船碎片、船体碎片、锤拆船碎片、船碎片生成、boatfragment03、boatfragment04、boatfragment05 / active |
| [[reference/prefabs/yotd-boats|龙蝇船族（dragonboat_* 9 注册，yotd_boats.lua）]] | kit/pack 部署换实体、套装 1 秒撒四件套（mast_yotd／yotd_anchor／yotd_steeringwheel／yotd_oar）、AI 竞速影船不存档、与船体系共享工厂差异；kit/pack 为龙年供奉配方（DRAGONOFFERING_THREE）。持套装或包裹进入部署模式时各解析自己的预览名并走 CUSTOM 海面校验 | 龙蝇船、龙年船、狗年船、龙舟、dragonboat_body、龙蝇船套装、豪华龙蝇船套装、dragonboat_kit_placer、dragonboat_pack_placer / active |
| [[reference/prefabs/oceanfishableflotsam|海洋残骸（可垂钓漂浮物双形态）]] | 海面形态被海钓钩取与绞盘打捞（不可点击拾取）、冲滩形态拾取得 2 次加权掉落，作祟 25% 掉同样产出但本体保留，万圣夜 0.1 基础概率追加饰品；flotsamgenerator 生成（首发 0–150 秒、常规 30–180 秒）、生成器产物 3–4 天沉没计时而陆形换水形不计时；无鲜度；SetChanceLootTable 悬空表、真实掉落只走拾取／作祟的本地权重表 | 海洋残骸、漂浮物、浮渣、Ocean Debris、可垂钓漂浮物 / active |
| [[reference/prefabs/mast|桅杆、套装部署预览与桅杆指针]] | 三种套装部署对应桅杆；帆力／上限经 mast 组件登记到船，飞翼风帆反向起帆。含收放帆、锤拆返料、拆解杖与挂载件接入；完好和破损桅均带 rudder 装饰指针。普通桅与飞翼风帆套装皮肤 | 桅杆、桅杆套装、飞翼风帆、龙翼桅杆、帆、mast_item_placer、mast_malbatross_item_placer、mast_yotd_item_placer、rudder、桅杆指针 / active |
| [[reference/prefabs/mast-upgrades|桅杆升级件（甲板照明灯与避雷导线）]] | 两互斥挂载件七注册：灯 fuel 在桅杆可续燃（360 秒、可特熄）、避雷导线在拟落点 40 单位内参与扫描，原落点未被挡雷物接走、被选来改道且最终雷型为普通或月风暴闪电时可受击充能，充能维持到第三次昼夜更替（10–40 秒周期电花）、锤拆/烧毁按子件配方半价取整、拆解杖全量仅宿主有拆解条目（龙蝇灯返幸运金块 3）、无 yotd 避雷针。贝壳灯与巨蛇避雷导线皮肤 | 甲板照明灯、桅杆灯、龙蝇灯套装、龙蝇灯、避雷导线、桅杆避雷针 / active |
| [[reference/prefabs/boat-magnet-beacon|自动航行灯塔（boat_magnet_beacon）]] | 制作即物品，初配先丢到可见场景，由磁铁搜索距离严格小于 24 的最近合格未配对候选。配对后先跟灯塔当前所在船，再取携带者或灯塔自身；同船停拉、信标右键关灯均保留配对，磁铁端可手动解绑，GUID 成功重连会开灯。完好灯塔锤拆返石砖、电子元件、`trinket_6` 各 1，拆解杖按制作配方全量回收 | 自动航行灯塔、磁铁信标 / active |
| [[reference/prefabs/flotationcushion|个人漂浮装置（flotationcushion）]] | 落水时检索可检索库存（isopen＋物品槽/活动物品/当前 overflow，overflow 受 ignoreoverflow 与 BODY 容器可开启限制）命中后可转漂浮，延时入口还须复查命中（自动装备替换手部、离场丢弃）、漂浮期只能部署 boatbuilder 船件、equippable 运行时动态挂载（读档可过渡重建）。鸦年华漂浮垫 | 个人漂浮装置、漂浮垫、救生垫 / active |
| [[reference/prefabs/floatinglantern|天灯（floatinglantern）]] | 落地自动点火升空随风漂移的一次性 MAGIC 燃料灯；3 燃料分段↔4 目标高度档 {12,9,6,2}；正常自动放飞链自点火升空起耗料，落地待飞可被外部点燃提前耗料，燃烧中不能手动拾回，未燃待飞入包可取消放飞；耗尽泄气坠落、落地动画后 4 秒启动侵蚀风化；常规上升按高度禁拾或加 NOCLICK，读档续飞立即加 NOCLICK；不可补燃料；雨／月雹加速同受无 rainimmunity 门控，满料、满强度月雹且无雨、界内约 27 秒耗尽；影子／火光注册主归属在 lunarrift_terraformer_visual 与 fire 两既有页 | 天灯、Sky Lantern、放天灯、马年活动照明 / active |
| [[reference/prefabs/megaflare|敌对信号弹（megaflare）]] | 点燃引爆广播 megaflare_detonated——陆上独眼鹿与海象狩猎队各自掷点、独立排程（鹿延时重查取单目标、海象延时复核多项条件）、海上运气召海盗（仅第一个在船玩家）、启用的秃鹫刷新点与变异绕飞个体共享至多 5 个名额（可能为零）、变异秃鹫迁移 1 天；偏移点逐玩家条件播报（30 秒冷却跨两弹共享）；heatoutput=0 无火情；配方 3 信号弹＋格罗姆的黏液；引爆生成三处 15 秒地图标，原版配方和物品没有接入放置预览 | 敌对信号弹、Hostile Flare、大型信号弹、召怪信号弹、`megaflare_minimap`、`megaflare_placer` / active |
| [[reference/prefabs/miniflare|信号弹（miniflare）]] | TECH.NONE 一次性信号弹，引爆广播 miniflare_detonated——以信号弹原位置 sourcept 为圆心 25 距离内启用的秃鹫刷新点与变异绕飞个体共享至多 1 个名额（可能为零：刷新点生成门禁不过即停、变异监听先占名额延时后才俯冲）；逐玩家条件播报（30 秒冷却跨两弹共享）；播报/地标/HUD 用偏移点 pt，消费者判定用 sourcept；引爆生成一处 15 秒地图标，原版配方和物品没有接入放置预览 | 信号弹、Flare、小型信号弹、引秃鹫、`miniflare_minimap`、`miniflare_placer` / active |
| [[reference/prefabs/anchor|锚与巨爪船锚（anchor、yotd_anchor）]] | 普通及巨爪套装部署成设施；正常船上放锚在收尾状态登记阻力，起锚入状态就解除；锤拆时有当前平台才向其推中漏请求。生锈船锚皮肤 | 锚、锚套装、巨爪船锚、起锚、放锚、船体阻力 / active |
| [[reference/prefabs/boat-rotator|转向舵（boat_rotator）]] | 转向舵套装部署成设施，在带 boatring 的船上顺／逆转或停止；船体存旋转方向，末台注销后方向仍非零便继续转；烧毁卸组件时已入船环的登记仍留存 | 转向舵、转向舵套装、Rudder、船转向器、原地转船 / active |
| [[reference/prefabs/steeringwheel|方向舵与龙蝇船方向舵（steeringwheel、yotd_steeringwheel）]] | 两种套装部署成可占用设施；玩家传送前缓存当前平台，有船体且收到后续方向输入才经 boatphysics 设置目标舵向；点火使占用者退出。方向舵套装皮肤 | 方向舵、方向舵套装、龙蝇船方向舵、船舵、操舵、设定航向 / active |
| [[reference/prefabs/boat-bumpers|船用保险杠四族（boat_bumper_*）]] | 四型本体、套装和预览共 12 注册。船壳碰撞通过方向筛选、分速严格大于 0.8 且命中登记扇区才由保险杠承伤；此分支选中帝王蟹型且 `data.other == TheWorld` 时提前返回。附变体来源、修理和拆除 | 海带保险杠、贝壳保险杠、獠牙保险杠、帝王蟹保险杠、船用防撞条、船沿防撞 / active |
| [[reference/prefabs/boat-cannon|大炮（boat_cannon）]] | 套装部署和猴岛图纸。场景与活动物品分别筛选装填候选，空膛且弹药通过校验才消耗一发；炮体 `shoot` 第 7 帧调用 `Shoot`，成功发射且炮在平台上才后坐，锤拆另尝试退膛内弹药 | 大炮、大炮套装、船炮、船炮装弹、大炮瞄准、船炮后坐力 / active |
| [[reference/prefabs/boat-magnet|自动航行仪（boat_magnet）]] | 默认部署含部署者与地图门禁。初配先将灯塔丢到可见场景，磁铁取距离严格小于 24 的最近合格未配对灯塔；优先跟随灯塔当前所在船，再取携带者或灯塔自身。同船停拉保留配对；磁铁已装船且有异处有效目标时，船心距目标超过 48 才触发超距解绑 | 自动航行仪、自动航行仪套装、船用磁铁、自动牵引船、船跟随 / active |
| [[reference/prefabs/boatrace-common|龙舟竞赛设施（起点塔与比赛检查点）]] | 两套装经投掷落点复核建成，起点塔择取连通检查点并在倒数时筛船。船载指示器指向最近未到访点，全到访后回指起点，船回塔才排名。奖袋取决于激活时的世界奖额 | 起点塔、起点塔套装、比赛检查点、比赛检查点套装、检查点指示器、竞渡信标、赛道箭头、`boatrace_checkpoint_indicator`、龙舟竞赛、龙年赛道 / active |
| [[reference/prefabs/boatrace-seastacks|龙舟竞赛的黄金浮标、荆棘浮标与套装]] | 两种套装投掷后按实际落点复核海面和附近实体，各自生成对应浮标。黄金浮标打破后退回套装。荆棘浮标随生成套装的竞渡猴移除，有效瓦片上的部署失败仅留下退场特效 | 黄金浮标、荆棘浮标、黄金浮标套装、荆棘浮标套装、竞渡浮标、浮标套装投掷、竞渡海上障碍、`boatrace_seastack`、`boatrace_seastack_monkey`、`boatrace_seastack_throwable_deploykit`、`boatrace_seastack_monkey_throwable_deploykit` / active |
| [[reference/prefabs/boatrace-participants|龙舟竞赛参与者（查理的选手与小龙蝇观赛者）]] | 影船船长读取信标换航向，醒着走划船、补漏、灭火和浮标投掷，休眠时在所属船上优先尝试修漏。成功开赛按信标生成观赛者，观赛者对到点和船上漏水做表情，随信标移除触发飞离 | 查理的选手、小龙蝇观赛者、竞渡猴、龙舟影船船长、竞渡观众、`boatrace_primemate`、`boatrace_spectator_dragonling` / active |
| [[reference/prefabs/ocean-trawler|海洋拖网捕鱼器（ocean_trawler）]] | 套装部署为独立海面设施，放网锁箱并捕鱼，收网或锤毁释放仍存的溢出鱼；逃逸后可在收网状态修复。白骨拖网渔船的套装与设施分属两条皮肤注册 | 海洋拖网捕鱼器、海洋拖网捕鱼器套装、海洋拖网、放网收网、拖网逃鱼、白骨拖网渔船 / active |

返回 [[index/reference/prefabs/index|Prefab 索引]]。
