---
title: "宝库、天体、隐士与解锁道具（暂行索引）"
created: "2026-11-17"
updated: "2026-11-21"
type: index
tags: [overview]
---

# 宝库、天体、隐士与解锁道具（暂行索引）

宝库库存态 3 页、天体与月岩 6 页、隐士与解锁道具 7 页，共 16 页。文件名与注册名不符的条目（戍卫塔零件、月眼、火花柜、洗衣衣物、唱歌贝壳、鹿角）按实际注册入 aliases、文件名只作检索入口；裸名 `mooneye`／`hermithouse_laundry`／`singingshell`／`vaultrelic`／`vault_pillar_guard_pieces` 均非注册名。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/vault-key|钥石（vault_key）]] | 圣殿钥匙试炼终局任务物：从圣匣采下、生成即点亮 VAULT_KEY_FOUND（标签为真时试炼重跑只开锻台分支，锻台显现且出口在册才开裂口）；终局仪式清位＋重跑试炼可按同一圣匣产品链重取（持有物丢失而标签仍真时不出钥匙）；小地图图标随持有状态切换（钥匙直接入袋才触发 onputininventory，容器转手靠本体对容器的额外监听）；经查理之手嵌进远古大门成基石防失稳 | 钥石、Keystone、宝库钥匙、圣殿钥匙、vault_key、VAULT_KEY_FOUND、irreplaceable、查理之手基石 / active |
| [[reference/prefabs/vault-relics|圣殿遗物与戍卫塔零件（vaultrelic_*、vault_pillar_guard_piece_1-3）]] | 遗物族三件 TECH.LOST 配方经知识饮水机发蓝图学会，可插花供光（+5 回脑按新花判定，非光源花零新鲜度插入且给花者带 sanity 时才可能、常规流程拿不到）、可摆家具；柱上「圣殿遗物」由世界装配按 40% 触发、rnd² 加权轮转直接生成附着（玩家手上无附柱动作）；零件族由钥匙试炼 4 守卫按位掉落，造戍卫塔套装（只能部署在圣殿虚室外）或进贡蚁狮（每次按缺口补至 6 天封顶，剩时流逝下降且过收礼门禁可再补回，回礼未领前拒收） | 圣殿遗物、破损圣殿遗物、仿制圣殿、vaultrelic_bowl、vaultrelic_vase、vaultrelic_planter、戍卫塔零件、戍卫塔核心、火花插槽、曲柄关节器、vault_pillar_guard_piece_1/2/3、宝库遗物、守卫柱碎片 / active |
| [[reference/prefabs/vault-teleporter|圣殿路标（vault_teleporter）]] | 圣殿虚室传送设施：换房门槛是登记票数≥房内登记玩家且所有已登记票同一路标（票在开始蓄力时登记、停止即撤，不逐人对号；作祟代理取 12 内可见的死亡或幽灵玩家），IN/OUT 单人蓄力直传（随从同行）；两路径共用玩家身上的 vault_teleport 事件（换房载荷带 onplayerpending、全部注销才 SetRoom；ready-only 载荷与精炼宝珠激活同形），断链路标收未精炼宝珠修复；repairedlinks 仅 session 内持续（读档后对侧供电与掉珠判定回落 defs 静态断链标记），IN 方向供电受房间序号与档案馆电源双重门禁 | 圣殿路标、宝库传送门、Sanctum Waymark、vault_teleporter、vault_teleport / active |
| [[reference/prefabs/alterguardianhatshard|启迪碎片（alterguardianhatshard）]] | 孢子光容器与发电机电芯：容器按 spore 标签收四种孢子，三种蘑菇孢子按色染色带库存后缀、spore_moon 白光无后缀，未被持有时才点亮（地面放入即亮、持有再丢出后蘑菇色复亮而月孢子不复亮），preserver 倍率 0、开盒倾倒；发电机器接入需薇诺娜技能、shard 档 fuel 关闭改充能条；三阶段必得、拆冠得 5 枚 | 启迪碎片、天体守卫帽碎片（旧称）、alterguardianhatshard、孢子容器、发电机电芯、宝箱升级材料 / active |
| [[reference/prefabs/moonrockcrater|带孔月岩（moonrockcrater）]] | 月岩 3 合成的月亮石修复器与月眼转换台：修复月岩墙 +80／月亮石 +4，交任意彩色宝石整件换成对应色月眼（本体移除不可倒空、同格回填先过容器检查）；opalpreciousgem 拒收，gemsocket 被动作文案与自动取物过滤消费、另入档案馆 gemsocket+archive_switch 双标签供电查询（带孔月岩只有前者不满足） | 带孔月岩、月岩坑（旧称）、moonrockcrater、月眼兑换、嵌宝石、月石修复、gemsocket / active |
| [[reference/prefabs/moonrockidol|月岩雕像（moonrockidol）]] | 紫宝石＋月岩在天体球旁合成的角色重塑钥匙：靠近天体传送门 8 距离感应换库存图，交给门触发角色重塑（主动栏和装备栏尝试丢弃，主格跳过诅咒物与锁槽物本体。入口处理当时随从的库存、容器和插槽，角色监听及旧玩家删除另处理随从与 petleash 宠物。快照由门保存、下次入场还原）；moontrader 收礼目标本 build 内唯一（洞穴门拒收 NOMOON） | 月岩雕像、月石像（旧称）、moonrockidol、moonportalkey、角色重塑、换角色、天体传送门钥匙 / active |
| [[reference/prefabs/moonrockseed|天体宝球（moonrockseed）]] | 随身月岩科技台（CELESTIAL 1/3），升级唯一来源是采空天体英雄尸体 DoUpgrade（_upgraded 随档保存）；壳获取分开波掷率（祭坛建成＋0.35／珍珠好感 0–1）与落地累计（每颗 rock_moon 累加 0.35，累计＋额外几率 ≥1 或 cycles≥60 即 HUD 第 61 天保底，均须等符合条件的流星落地，命中本局只出一次）两条路径，采空壳末次击掉矿石并原地生成宝球；生成即置 CELESTIAL_ORB_FOUND | 天体宝球、月石种（旧称）、moonrockseed、月岩科技、科技台、天体球、CELESTIAL_ORB_FOUND / active |
| [[reference/prefabs/mooneye|月眼六色族（purplemooneye 等）]] | 带孔月岩交宝石整件换得的建造材料：六色注册 purple/blue/red/orange/yellow/greenmooneye，制作消费 3 条（sentryward／moondial／townportal）；紫月眼另向月岩天体门建造基址供料 1（月岩 20 一起交，制作门建造图只耗木板绳子不扣月眼）；拆解返带孔月岩、法杖路径不返宝石；裸名 mooneye 非注册名 | 月眼、Moonlens、紫色月眼、蓝色月眼、红色月眼、橙色月眼、黄色月眼、绿色月眼、月眸、mooneye（非注册名） / active |
| [[reference/prefabs/security-pulse-cage|火花柜（security_pulse_cage）]] | 脉冲捕捉笼与柱卫激活：空柜监听 possess、脉冲 0.25 秒在 0.2 距离找实体附体转满柜，满柜定靶宝库激活器与休眠柱卫（候选资格与执行分开，激活器状态已变时不放电但仍回吐空柜并自删，成功后满柜实例已删不置占用态；室内柱卫拒绝）；满柜只能附体获得、拆解法杖拒绝（no_deconstruction） | 火花柜、安保脉冲笼（旧称）、security_pulse_cage、security_pulse_cage_full、脉冲笼、电脉冲捕捉、柱卫激活、满柜 / active |
| [[reference/prefabs/hermit-pearl|珍珠的珍珠（hermit_pearl）]] | 婆婆满好感随礼袋首次赠送的完好珍珠，入蟹王宝石槽按六色各 +3 计点。死亡态走到第 26 帧时，所有入槽完好珍珠换成一颗开裂珍珠。睡眠重置按槽记录原样返还。交回开裂珍珠后，隐士蟹在站内登记盐晶组合机的建造配方；生成即点亮 CRABBY_HERMIT_HAPPY（会话内粘滞＋写入服务器标签串，跨重启恢复属引擎侧）；冬日盛宴 pearl 挂饰判定为 pearl 计数>0 或 opal≥3＋婆婆已送礼 | 珍珠的珍珠、开裂珍珠、隐士珍珠、hermit_pearl、hermit_cracked_pearl、蟹王珍珠槽、CRABBY_HERMIT_HAPPY / active |
| [[reference/prefabs/hermitcrab-shell|搬运海螺（hermitcrab_shell）]] | 可吹 10 次的传送号角：传送到珍珠婆婆屋旁（搜不到空位落房体照常扣耗；无房或禁传只定失败旗，零耗与否看是否命中照料组件，播报另需玩家加 talker），玩家加湿的传入量为 15×(1−防水率)，实增受强制干燥和湿度上限约束；盐晶组合机二级档合成 | 搬运海螺、寄居蟹号角、hermitcrab_shell、回城号角、失败旗零耗播报条件 / active |
| [[reference/prefabs/hermitcrab-relocation-kit|隐士迁居套装（hermitcrab_relocation_kit）]] | 管理器存在且有已登记对象时整体搬珍珠家园（11 类登记实体），部署旋转只转占位偏移、实体朝向取蓝图原值；瓦格斯塔夫地图任务后婆婆商店解锁，仅 forest 世界可部署、搬家进行中互斥 | 隐士迁居套装、寄居蟹搬家、hermitcrab_relocation_kit、hermitcrab_relocation_kit_placer、珍珠搬家、迁居部署旋转 / active |
| [[reference/prefabs/hermithouse-laundry|隐士屋洗衣（hermithouse_laundry_socks/shorts）]] | 五级房真品填槽 1/4 可取，一二级无洗衣、三四级只有画成灯笼裤的假 FX，不计珍珠装饰分；hermithouse_laundry 本身非注册名 | 长筒袜、灯笼裤、hermithouse_laundry_socks、hermithouse_laundry_shorts、珍珠房洗衣、假洗衣灯笼裤、hermithouse_laundry（非注册名） / active |
| [[reference/prefabs/singingshell|唱歌贝壳（singingshell_octave3/4/5）]] | 低/中/高音贝壳钟：走近鸣响、右键调音、作祟移调，读档补鸣响且无 doer 照样照料 2 格内植物，掉落表低档为基础概率 | 唱歌贝壳、贝壳钟、singingshell_octave、低音贝壳钟、中音贝壳钟、高音贝壳钟、调音、读档鸣响照料 / active |
| [[reference/prefabs/chestupgrade-stacksize|弹性空间制造器（chestupgrade_stacksize）]] | UPGRADE 动作仅龙鳞宝箱与普通箱可消费。TECH.LOST 配方，拾荒疯猪单抽池与瓦格斯塔夫机械可出蓝图，共享掉落表照常掉废料。锤拆时逐槽卸货后的余货折算≥15 组、落点可通行且限额再卸后仍有余货才成堆。绿杖的宿主事件不检查落点，坍塌堆可重建原箱。兼作沃尔特加量弹弓框配料，解除每格堆叠上限不可逆 | 弹性空间制造器、chestupgrade_stacksize、宝箱扩容蓝图、wagpunk 蓝图池、无限堆叠、infinitestacksize / active |
| [[reference/prefabs/deer-antler|鹿角（deer_antler1/2/3＋klaussackkey）]] | 撞树瞬间速度平方≥60、两帧后重验可工作树才掉角（与脱角动画无关），假键对袋弹骨片被消耗且袋未登记克劳斯与真键才引怪，真键已登记克劳斯时被拒不扣 | 鹿角、deer_antler、deer_antler1/2/3、麋鹿茸、klaussackkey、赃物袋钥匙、撞树掉角速度条件 / active |


返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
