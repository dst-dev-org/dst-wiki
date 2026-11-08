---
title: "增益、标记与表现"
created: "2026-11-29"
updated: 2026-12-12
type: index
tags: [overview]
---

# 增益、标记与表现

查食用与生物状态的施加、刷新和解除，以及隐士岛标记、地图代理、法术冷却与地面效果。照明与环境章节涵盖火焰和蝇群表现，发射与击中章节涵盖弹体、落点结算和命中表现。

## 食用增益、恢复与隐士岛标记

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/food-status-buffs|食物增益（foodbuffs）]] | 六项食用状态的接入、同键续期与撤销。辣、蒜、甜各走不同修正，鱼排免湿跳过常湿目标，蘑菇蛋糕按两个登记键申请抗困与免疫 | 食物增益、调味增益、免湿、抗困、蘑菇蛋糕防睡 / active |
| [[reference/prefabs/hermitcrab-map-markers|寄居蟹隐士的岛心、水芽球与钓位标记]] | 岛心供隐士寻点与齿轮场定向，水芽球点供有条件补种，钓位供择鱼瞄点与独立装饰评分。三类实体可迁居，套装在 forest 世界另建水芽球点和钓位预览 | 隐士岛标记、珍珠岛心、食人花生成点、水芽球生成点、隐士钓鱼点 / active |
| [[reference/prefabs/meats-special-registrations|长猪、暴食碎肉与生火腺减益（meats）]] | 长猪三态的默认关闭死亡入口与加工，暴食鸽子掉落及熟碎肉产品键，生火腺附加和刷新温度修正。活动服务端后置待核 | 长猪、熟长猪、长猪肉干、暴食肉碎、熟碎肉、火腺温度减益 / active |
| [[reference/prefabs/food-recovery-buffs|回血与回饥饿增益（healthregenbuff、hungerregenbuff）]] | 彩虹糖豆的周期回血可续期并重排下一跳。牛奶帽给装备者按吸收率和食物记忆回饥饿，卸下或装备到模型时由回调清理 | healthregenbuff、hungerregenbuff、彩虹糖豆周期回血、牛奶帽回饥饿 / active |

## 生物增益、保护与减益

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/merm-buffs|鱼人之王贡品增益]] | 沃特技能与鱼人王对应贡品决定给自己及鱼人随从加挂三种独立状态，分别影响攻击与三连击、闪避与负理智光环、分目标吸收 | 鱼人王贡品、鱼人三连击、鱼人守卫闪避、鱼人王护肩 / active |
| [[reference/prefabs/spider-status-buffs|蜘蛛安抚、召集与口哨状态]] | 装饰巢按每秒周期和出巢、调查、召集等事件扫描安抚。口哨唤醒及巢释放的蜘蛛可获召集状态，跳过特定回巢节点。已有蜘蛛随从另获口哨状态，暂时停止选敌并进入防御跟随 | 蜘蛛安抚、蜘蛛回巢、韦伯口哨、蜘蛛防御跟随、蜘蛛笑脸 / active |
| [[reference/prefabs/protective-status-buffs|派对回智、幽影夜视、出生保护与瘴气状态]] | 彩带云按在场对象回智，万金油玩家分支挂强制夜视，玩家生成器设出生保护，瘴气按来源组织扣血与移速 | 派对气球回智、夜影万金油、出生保护、瘴气伤害、瘴气减速 / active |
| [[reference/prefabs/combat-status-buffs|熔炉破甲与嗜血状态载体]] | 记录破甲与两种薇格弗德嗜血载体的联网动画、依赖与事件服委托。实际施加对象、效果数值及生命周期待事件端取证 | 熔炉破甲、熔炉嗜血、薇格弗德 / active |

## 地图标记、法术冷却与地面效果

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/map-reveal-markers|闪现焦点、藏宝与月风暴标记]] | 尖刺阵生成手柄闪现焦点，沉底藏宝标记随宝物管理，月风暴按节点生成并维护雾上代理 | `blinkfocus_marker`、`messagebottletreasure_marker`、`moonstormmarker_big`、`monstormmarker_debug`、手柄闪现焦点、瓶中信藏宝标记、月风暴地图标记 / active |
| [[reference/prefabs/spell-cooldown-carrier|法术冷却同步实体（spellbookcooldown）]] | 主模拟按玩家与法术键维护定向接收的条目。轮盘读本地倒数并按收到的比例校正，到期或主动停止时删除条目 | spellbookcooldown、法术轮盘冷却、技能冷却剩余比例、法术冷却网络同步 / active |
| [[reference/prefabs/spell-ground-effects|投石机藤蔓陷阱与书本地面蛛网]] | 巨型暗影／混合弹在合格落点铺藤。合格非同盟目标静止也减速，移动且该目标的共享冷却已清才尝试攻击。阅读在读者位置生成蛛网，向合格目标刷新临时地速 | trap_vines、book_web_ground、投石机暗影弹藤蔓、书本地面蛛网、地面法术减速 / active |

## 火焰、灯光与环境表现

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/torchfire-variants|火炬火焰与照明（torchfire 族）]] | 13 个注册共用工厂，每个实例各建独立光源。火炬与神龛按皮肤选名，兔灯用默认火焰，擂台按事件换表现 | torchfire、火炬火焰、火把光源、火炬皮肤特效、Tesla 火炬、枕头大战火焰、拐杖糖火炬火焰、torchfire_advent / active |
| [[reference/prefabs/lighterfire-variants|打火机火焰与照明（lighterfire 族）]] | 7 个注册按打火机皮肤切换粒子与跟随偏移，均有独立光源，装备者技能可更新光档 | lighterfire、打火机火焰、打火机光源、薇洛打火机皮肤特效、玫瑰打火机花瓣 / active |
| [[reference/prefabs/canopy-light-rays|林冠光束（lightrays_canopy）]] | 大树干按网格铺放，光束按相位更新及当时的满月状态调节动画。非专用端有本地玩家时按镜头距离淡出 | lightrays_canopy、林冠光束、树冠光柱、大树干光束、满月光束 / active |
| [[reference/prefabs/flies-ambience|苍蝇群环境特效（flies）]] | 肥料和头杆生成联网蝇群，主模拟按玩家近远切换动画，按近远与睡醒控制嗡鸣 | flies、苍蝇群、肥料苍蝇、头杆苍蝇、蝇群嗡鸣 / active |

## 发射、击中与范围表现

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/bishop-charge-projectile|发条主教落点电击、旧弹体与命中音效]] | 两种发条主教在锁定落点触发电击。施法者未设置、已失效或缺少 combat 时，由落点实体结算。旧弹体与命中音效仍注册 | bishop_charge、bishop_charge2_fx、bishop_charge_hit、主教电击伤害、发条主教旧弹体 / active |
| [[reference/prefabs/projectile-impact-carriers|熔炉爆炸表现、穴居猴投掷与加农炮塔迫击弹]] | 熔炉爆炸可核本地声光，活动端待核。猴弹命中向有理智组件的目标请求减 10，目标仍有效则抛出粪肥，落空或命中目标失效时按落点检查。迫击弹按落点溅射，遇船另请求半基础伤害，并在达到红宝石阈值时派发漏水事件 | explosivehit、monkeyprojectile、mortarball、穴居猴投粪、帝王蟹迫击弹、炮塔溅射与船漏 / active |
| [[reference/prefabs/slingshot-powerup-effects|弹弓连发提速亮效（徒步与骑乘）]] | 普通射击、特射及蓄力释放经过发射门禁且有 chainspeedfx 时，在发射调用前挂亮效。非专服端显示前后两层，骑乘版使用六面向 | slingshot_powerup_fx、slingshot_powerup_mounted_fx、弹弓连发提速亮效、弹弓蓄力释放亮效 / active |

寄居蟹茶、舒缓茶、必忘我再生、防滑池和信号弹的附属注册可从各自宿主页查到。

返回 [[index/reference/prefabs/fx-index|FX 主题总索引]]。
