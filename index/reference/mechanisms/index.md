---
title: 内部机制索引
created: 2026-10-24
updated: 2026-12-12
type: index
tags: [overview]
---

# 内部机制

跨组件内部流程、行为与数据消费链及版本迁移影响面；单组件自身接口见 [[index/reference/components/index|组件]]，模组接入约定见 [[index/reference/api/index|API]]。

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[index/reference/mechanisms/core/index|核心系统与工具]] | 查镜头与音画效果、地皮与预制物替换、运行时工具与存档、本地化与角色台词，以及调试和性能分析 | 核心系统、运行时工具、音画、本地化、调试 / index |
| [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]] | 查原版任务与房间的选用条件、静态布局的加载与放置，以及宝箱和世界物件的场景回调 | 世界生成机制、静态布局、场景脚本 / index |
| [[index/reference/mechanisms/ai/index|生物 AI 与行为树]] | 查生物的决策顺序、分支重评及动作交接 | Brain、行为优先级 / index |
| [[index/reference/mechanisms/player-actions/index|玩家动作执行与预测]] | 从输入候选查到客户端预演、主模拟执行和实际效果 | 玩家动作、动作预测 / index |
| [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]] | 查状态徽章、制作菜单、画面遮罩、通用控件、聊天与投票、图鉴和弹窗的宿主及交互流程 | 玩家 HUD、界面交互、游戏内弹窗 / index |
| [[index/reference/mechanisms/frontend/index|前端界面]] | 查主菜单、设置、模组管理、联机与开服、选人、装扮及玩家记录的界面入口 | 前端界面、服务器大厅、世界定制 / index |
| [[index/reference/mechanisms/boundaries/index|非玩法与源码边界]] | 查平台界面、试玩与反馈、账号物品、节日活动和小游戏的入口，以及构建脚本、乐谱与字节码的用途边界 | 非玩法、平台专属、商城、历史活动、离线工具、字节码 / index |
| [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期]] | 从原版实例查主模拟写入、远端首读和刷新、物品换手、容器监听与转移确认、存读档和关联恢复，以及地表到洞穴的玩家会话接续。 | 网络状态同步、远端持有者、物品栏耐久、物品换手、容器监听、耐久存读档、跨分片玩家会话 / index |
| [[reference/mechanisms/wilson-skilltree|威尔逊技能树]] | 按火炬、炼金术、胡须、亲和查节点门槛、物品与配方消费者，以及胡须袋生成、换档、清理与读档恢复条件 | skilltree_wilson、胡须贮藏术、wilson_beard_7、丢火炬 / active |
| [[reference/mechanisms/willow-skilltree|薇洛技能树]] | 按打火机、伯尼、亲和查可控燃烧来源、余烬掉落与施法门槛，以及大伯尼按领队刷新的技能效果 | skilltree_willow、可控燃烧、饥饿打火机、余烬照料者、以太余烬、燃烧伯尼、头脑发热、willow_burnignbernie / active |
| [[reference/mechanisms/wendy-skilltree|温蒂技能树]] | 按节点查骨灰罐、灵药、鬼魂复仇、小惊吓、墓碑、幽灵指令与亲和的门槛和消费者，以及伙伴补生和重连时的亲和接线 | 温蒂技能树、skilltree_wendy、受佑姐妹骨灰罐、鬼魂复仇、小惊吓任务、幽灵团队、暗影姐妹情、月亮姐妹情 / active |
| [[reference/mechanisms/walter-skilltree|沃尔特技能树]] | 四组节点的配方、射击、骑乘与伙伴消费者，以及沃比记点、接单、投递失败和召回 | skilltree_walter、沃尔特弹弓改装、沃比协作、沃比冲刺、沃比来这，沃比去那、沃比配送失败、walter_camp_wobycourier、DIRECTCOURIER_MAP / active |
| [[reference/mechanisms/wurt-skilltree|沃特技能树]] | 按两栖动物、鱼人国度与亲和查潮湿水盾、探路、鱼人王喂食和耗饥修正的清除条件、贡品、鱼人变体与阵营施法。 | skilltree_wurt、沃特技能树、沃特水盾、沃特探路、沃特鱼人王饥饿、沃特鱼人王贡品、沃特月亮亲和、沃特暗影亲和 / active |
| [[reference/mechanisms/winona-skilltree|薇诺娜技能树]] | 层架解锁、便携与遥控技能、设施等级和即时刷新、元素供电及两项二阶探索节点互斥 | skilltree_winona、便携移动、快速充电、精确瞄准、位面袭击、暗影袭击、启迪袭击、寻觅暗影、创始人宝物猎人 / active |
| [[reference/mechanisms/wx78-skilltree|WX-78 技能树]] | 按电路、底盘、无人机、亲和查节点及实际消费者，含撤槽弹出、有效满电且有空位时的死亡备份、作祟复活与地图换身门禁 | skilltree_wx78、WX-78 技能树、改装权、瓦特提升、差一错误、WX-78 冷备、WX-78 寄居械、WX-78 温备、WX-78 远程传输、WX-78 信号放大器、月能载体、暗影仆从 / active |
| [[reference/mechanisms/wolfgang-skilltree|沃尔夫冈技能树]] | 按节点查强壮形态工作暴击、健身房自动举重与体格超限、教练资格、投掷伤害、合格手持武器的位面加值和亲和互斥 | skilltree_wolfgang、杂务锻炼、健身房精通、沃尔夫冈教练、练腿日、哑铃开发者、重击手、突破极限、威力武器 / active |
| [[reference/mechanisms/wathgrithr-skilltree|薇格弗德技能树]] | 按战歌、骑乘、武器装备、战斗及亲和查成就门槛、配方与装备消费者，以及瞬时歌仍需灵感、奔雷矛突刺、统帅头盔修理和圆盾反击 | skilltree_wathgrithr、战斗之诵、战斗号子罐、返场表演、神秘韧性、奔雷矛突刺、战斗圆盾反击、统帅头盔修理 / active |
| [[reference/mechanisms/wormwood-skilltree|沃姆伍德技能树]] | 查种子识别、蘑菇农场和满花技能的实际消费者，以及月亮亲和、变异伙伴、缠藤和亮茄武器的门槛 | skilltree_wormwood、沃姆伍德技能树、种子侦探、农场工人、花朵力量、沃姆伍德光合作用、月亮耕耘者、月亮守卫 / active |
| [[reference/mechanisms/wortox-skilltree|沃拓克斯技能树]] | 查四组节点的实际消费者，含倾向与过载阈值、连跳窗口与地图费用、诱饵升级、排箫和亲和装备 | skilltree_wortox、沃拓克斯技能树、好孩子倾向、淘气包倾向、灵魂振奋、灵魂诱饵、即兴排箫手、贪欲泛滥、月亮骗徒、暗影收获者 / active |
| [[reference/mechanisms/woodie-skilltree|伍迪技能树]] | 查诅咒、人类与亲和分支的消费者，含重算时移动或处于最高活动档才加成的变形计时、互斥精通、腾飞失败扣值与读档补装 | skilltree_woodie、伍迪技能树、变形计时、拥抱诅咒、海狸人精通、鹿人精通、鹅人精通、尾击、腾飞、露西雕刻、暗影牧人、月亮叛徒 / active |
| [[reference/mechanisms/vault-virtualroom-migration]] | build 26148036 金库（vault）判定重构为通用虚拟房间体系的影响面：map 新查询入口、暗影手/指南针/守卫消费者接入、vault_teleport 泛化、存档 5.25 自动迁移与模组迁移判断 | 金库虚拟房间迁移、vaultroommanager 替换 / active |
| [[reference/mechanisms/rain-fx-gating]] | build 26148036 雨 FX（rain／caverain）粒子与溅落逐点无雨区门控：三处判定链、weather／caveweather 强度驱动与雨棚补偿滴 | 无雨区门控、雨滴FX门控 / active |
| [[reference/mechanisms/spike-launcher]] | 四族地面尖刺（化石×2／沙晶／冰刺）共用 SpikeLaunch 发射模式与 build 26148036 发射传送回退：TryTeleportToLaunchPos 语义、SetLanded 空中标记、与 lootdropper 回退对照 | 尖刺发射、发射传送回退 / active |
| [[reference/mechanisms/generic-fx-factory]] | fx.lua 通用注册表 504 特效的公共工厂协议：网络代理与本地表现分工、父挂与一次性定位、音效与暂停时钟、fn／fntime 回调及三类回收 | 通用FX工厂、fx.lua 通用工厂、MakeFx、fx_spawned / active |

返回 [[index/reference/index|机制与接口参考]]。
