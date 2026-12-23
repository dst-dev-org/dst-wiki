---
title: "弹药、航海补给与投放（暂行索引）"
created: "2026-11-11"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 弹药、航海补给与投放（暂行索引）

103 个注册（14 个源码入口实际返回）：弹弓弹药族与船炮弹药、爆破物、洞穴燃料、海盗布料、码头与海钓配件、绳桥与陷阱、随身传送符。弹体/FX 关联注册随各页正文承载（slingshotammo 的 17 个常规 `_proj` 弹体＋杂件弹体 trinket_1_proj、oceanfishingbobber 的 `_projectile`／`_floater` 形态）；rope_bridge_fx、trap_fumarole_burn_fx 与 oceanfishinghook_ripple 3 个归既有 FX 页（11 页主要归属 100＋3 个同文件既有 FX）。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/slingshot-ammo|弹弓弹药族（slingshotammo_* 17 物品＋17 常规弹体＋trinket_1_proj 杂件弹体）]] | 18 条定义表驱动：伤害/位面/命中效果对照，弹体提供武器基础值、仍进持有者战斗结算（4 种 damage=nil 仅基础常规伤害 0）；装填门禁两层（配方 REQUIRED_SKILL＋开舱者校验——无开舱者跳技能只验标签，10 种技能弹）；no_aggro＝目标 4 秒互殴窗；掷运 TryLuckRoll；虚空套装（手柄＋当前持有者戴 voidclothhat）仅对绝望小石与纯粹恐惧弹药达成武器值 ×1.1＋位面＋5（弹体需挂 SetVoidBonus、发射回调查验，其他弹种跳过） | 弹弓弹药、鹅卵石、黄金弹药、黏黏弹、冰冻弹药、轰轰弹、恶液弹、针刺弹、Walter 弹药 / active |
| [[reference/prefabs/cannonball|炮弹（cannonball_rock、cannonball_rock_item）]] | 船炮石弹：直击 200＋1 秒缓冲、溅射 120、船漏水 −100、码头 200，异船带 health 的存活墙拦弹（直击可被缓冲跳过）；空炮右键装弹消耗 1 发，原版无递物换弹路径（模组补 tradable 才有），粉猴空炮脚本装弹；TECH.LOST 蓝图链与猴女王赠送（持咒先解咒、附近蓝图屏蔽后回退随机） | 炮弹、石弹（旧称）、船炮弹药 / active |
| [[reference/prefabs/explosives|火药与红鞭炮（gunpowder、firecrackers）]] | 火药＝explosive 200/件×堆数、鼹鼠入栏即爆；红鞭炮＝无 explosive 组件零伤害，点燃禁拾取→引信删组件不存档→动画完打 NOCLICK 第一响，DoPop 公式连响惊吓（唯一 startle 消费端 SGhound，仍排除已惊吓/雕像/死亡/冰冻；mimic 箱有标签无处理）；神龛 prototyper 配方门禁 | 火药、红鞭炮、鞭炮、爆炸物 / active |
| [[reference/prefabs/slurtleslime|蛞蝓龟黏液（slurtleslime）]] | 洞穴燃料兼低破坏爆炸物：fuel(CAVE 45)／explosive 50 不点燃；蛞蝓龟吃 ELEMENTAL 每 6 饥饿值产 1＋周期自产；黏糊糊的药膏（酸膏）配方的安抚食材（两脑按 acidbuff 排除玩家） | 蛞蝓龟黏液、蜗牛黏液（旧称）、黏浆（旧称）、洞穴燃料 / active |
| [[reference/prefabs/blackflag|黑旗（blackflag）]] | 锤拆月亮码头海盗旗可得。可作燃料，也是海盗旗与波莉·罗杰的帽子两条专属蓝图配方的材料 | 黑旗、blackflag / active |
| [[reference/prefabs/dock-kits|码头套装、码头桩与损伤贴片（dock_damage）]] | 三关门禁铺设 MONKEY_DOCK，失连后预警 70–80 帧再拆；注册器为新图首次载入及旧档成功补岛的码头补登记，常规读档由世界组件恢复。含月亮码头女王的蓝图奖励、码头与绳桥的损伤贴片及木质修复。码头桩世界态与物品态共 30 个皮肤 | 码头套装、码头桩、dock_kit、dock_tile_registrator、猴后蓝图、dock_damage、码头损伤贴片 / active |
| [[reference/prefabs/oceanfishing-accessories|海钓浮标与假饵（oceanfishingbobber_* 31、oceanfishinglure_* 16）]] | 浮标给抛投数值与投射物、落水浮漂承载鱼引力（首次直接赋值 charm）；假饵按风格/时段/天气调制 charm（带 weather 字段非目标天气 0）；六类获取含隐士重鱼委托广告图 | 海钓浮标、浮漂、假饵、鱼饵、旋转亮片、匙型假饵、雨天鱼饵 / active |
| [[reference/prefabs/rope-bridge|洞穴探险者的桥梁套件（rope_bridge_kit）]] | 仅洞穴可用（requiredworldcomponent）：一次部署沿瓦片铺最多 6 格、按格扣料 keep_in_inventory、地震禁部署；桥面表现归 rope_bridge_fx 页 | 绳桥套件、绳桥、桥梁套件 / active |
| [[reference/prefabs/fumarole-trap|煤炭（trap_fumarole）]] | 可合成可部署的热石陷阱：温度档 {0,30,60} 严格大于判定、档≥2 激活灼烧/烤制、浇水降温回收；与喷气口环境实体无代码依赖 | 煤炭、喷气孔陷阱（旧称）、热石陷阱 / active |
| [[reference/prefabs/starfish-trap|海星与海星陷阱（trap_starfish、dug_trap_starfish）]] | 月球岛常驻 AOE 地雷：触发与伤害都要求 _combat＋monster/character/animal 之一，两端都要求可见且可被攻击（差异只在出生保护），玩家与敌怪都挨打；一拍 60 伤害输入、咬合约 60 秒自动复位、不可手动复位只能挖起、再部署即已咬合；wet＝恒湿标记 | 海星、海星陷阱、Anenemy、地雷 / active |
| [[reference/prefabs/townportaltalisman|沙之石（townportaltalisman）]] | 世界传送门激活后按门禁配对的随身传送符：用一次消耗一枚并扣 50 理智，到达落点/观感由目的端 townportal 决定；引导态不入存档、跨分片携带配对不随行 | 沙之石、城镇传送门护符（旧称）、Desert Stone、随身传送门 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
