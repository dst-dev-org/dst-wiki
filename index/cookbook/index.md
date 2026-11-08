---
title: cookbook 场景导航
created: 2026-10-11
updated: 2026-12-12
type: index
tags: [overview]
---

# cookbook 场景导航

从零开始可先看「模组起步与加载验证」。给已有模组加功能时，沿用它的文件和注册约定，按下表选择最接近目标操作的骨架。先核对适用条件，再接入最小 demo，验证通过后按需扩展。

例如，做一个能保鲜的背包，从「新增自定义容器与保鲜背包」开始。要找穿戴时生效的护符，进入「装备场景」。如果只改一个回调或参数，可直接查 [[index/reference/index|机制与接口参考]]。

## 起步、配置与调试

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/mod-starter|模组起步与加载验证]] | 建立 modinfo／modmain、全局读取代理并验证加载 | 新建模组、模组框架；active／source-reviewed |
| [[cookbook/mod-config-and-localization|模组配置、本地化与兼容开关]] | 本机读到世界开关和显示偏好都为真时，给未被接管的木头显示名加本地化后缀，区分托管回退与远端临时配置 | 模组配置开关、客户端本地偏好、服务端配置同步、STRINGS 注入、LoadPOFile；active／source-reviewed |
| [[cookbook/postinit-and-mod-hooks|安全接入 PostInit 与链式包装原版方法]] | 按类构造、组件挂载、Prefab 和玩家生成时机接入，主模拟逐玩家记录木头描述调用，保留方法返回值和后续包装，探测失败时跳过 | PostInit 挂载时机、AddClassPostInit、链式包装原版方法、防止重复挂载、Upvalue 查找失败；active／source-reviewed |
| [[cookbook/debugging-and-compatibility|模组调试、性能排查与多模组兼容]] | 在测试世界按分片追踪木头生成回调，分开采集堆栈与批量计时，用对照组定位配方、状态图、RPC、Hook 和装备槽冲突 | 控制台热测、dumptable、无头专服、洞穴日志、多模组冲突、性能排查；active／source-reviewed |

## 物品、装备与建造

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/new-item|新增可拾取物品]] | 在已有模组注册新物品，接入名称、原版外观／图标与检查／拾取，再按需扩展 | 新道具、物品 Prefab、可拾取物品骨架；active／source-reviewed |
| [[index/cookbook/equipment/index|装备场景]] | 按手部、身体护甲、头部、护符与服装、远程与法术武器选择骨架，结合实际槽位扩展能力 | 手持物、护甲、帽子、护符、服装、远程与法术；已交付页可直达 |
| [[cookbook/containers-and-backpacks|新增自定义容器与保鲜背包]] | 两端同名配置实现八格蔬果过滤，接入开闭回调、直接持有物保鲜与 BODY 背包穿脱 | 容器格子、背包过滤、背包开关、多装备栏兼容；active／source-reviewed |
| [[cookbook/portable-heat-and-composite|便携热源与照明复合道具]] | 有燃料时手持供热与点火、落地供热与烤制，按位置挂接网络光源，收起或耗尽时撤销效果 | 手持取暖、地面烤架、入箱熄灯、Light 网络同步；active／source-reviewed |
| [[cookbook/recipes-and-tech|制作配方、自定义筛选器与科技原型机]] | 两端登记独立科技维度和可建造原型机，在自定义分类中用默认排序按注册顺序排列配方，消耗木头与精神试制木板，学会后可离站制作 | 新增科技树、配方排序与解锁、消耗精神制作；active／source-reviewed |
| [[cookbook/structures-and-deployables|建造建筑与部署套件]] | 配方缓冲选址或单件套件部署同一种建筑，分别核对扣料与消费，处理锤拆返料、燃毁读档和重建 | 放置虚影、可部署物、拆除返料、烧毁重建；active／source-reviewed |

## 角色、动作与技能

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/custom-character|自定义可玩角色与专属开局配方]] | 两端登记木匠和选角资源，主模拟设置三围与倍率，新出生给两份木头，按专属标签制作木板并验证检查台词回退 | 新增可玩角色、角色选人立绘、开局物品、角色专属配方、角色台词回退；active／source-reviewed |
| [[cookbook/character-skins-and-skilltree|角色与物品换肤、技能树注册与恢复]] | 为木匠注册节食技能并重绘围裙，样品丢下时翻面，区分本机图标、官方皮肤校验、选角洗点与握手恢复 | 自定义角色技能树、角色换肤、物品皮肤回调、本地换图标、技能洗点与重生；active／source-reviewed |
| [[cookbook/custom-actions-and-sg|自定义右键动作与双端玩家状态图]] | 右键清点地上木头，远端预测入态发请求，主模拟重选并在执行帧复查玩家资格和目标，处理打断与超时 | 自定义右键动作、动作有提示不执行、双端状态图预测、动作被打断；active／source-reviewed |
| [[cookbook/spells-and-skill-wheel|法术书、技能轮盘与范围施法]] | 从物品栏选两档群疗，主模拟在读书执行帧复查归属、距离、余量与人物共享冷却，有合格目标才扣次 | 法术书轮盘、范围施法、取消瞄准、技能共享冷却、蓄力与突刺；active／source-reviewed |
| [[cookbook/buffs-and-debuffs|自定义 Buff 与 Debuff 的施加、续期与撤销]] | 进食触发独立的加速和减速，同键续期、死亡撤销，普通退场保存会话时只保留尚未到期的加速 | 限时移速倍率、重复施加续期、死亡清除效果、重连保留增益；active／source-reviewed |

## 种植、海钓与烹饪

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/plants-and-farming|自定义植物、多阶段生长与农场播种]] | 在土堆种下三阶段草株，成熟采草后重长，或让新种子种出原版作物，沿用其照料、养分与季节结算 | 自定义植物、多阶段作物、采后再生、农场种子、施肥与照料；active／source-reviewed |
| [[cookbook/ocean-and-fishing|海洋漂浮道具、船上交互与海钓扩展]] | 检查漂浮鱼饵时判断是否同船，装入海钓竿后将对泥鱼的引力乘二，核对扣饵时点、鱼群生成和出水落点 | 海洋道具、船上交互、自定义海钓鱼饵、海鱼生成权重、漂浮与落水；active／source-reviewed |
| [[cookbook/food-and-cooking|自定义食材、锅中料理与香料调味]] | 四份新食材在烹饪锅或便携烹饪锅煮成料理，分别接入四种原版香料，按烹饪与调味规则保留新鲜度 | 新增食材、自定义料理、便携锅食谱、香料站调味、料理保鲜；active／source-reviewed |

## 世界生成、生物与事件

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/worldgen-rooms-and-layouts|世界生成房间、静态布局与预设修改]] | 给默认地表主任务加一间草地房，在房间副本请求一组方形燧石布局，按需替换默认起点并检查地形与数量过滤 | 世界生成房间、静态布局注入、修改开局预设、任务集兼容、房间有日志却没有物品；active／source-reviewed |
| [[cookbook/creatures-and-bosses|自定义生物与两阶段 Boss]] | 主模拟选取玩家并追击，有目标且生命不高于一半时提高基础伤害，脱战还原伤害并保留生命，死亡结算犬牙 | 自定义生物、新增两阶段 Boss、行为树追击、仇恨与脱战重置、怪物死亡掉落；active／source-reviewed |
| [[cookbook/world-events-and-spawners|世界事件、周期刷怪与分片调度]] | 主分片地表非冬季白天每轮最多放一只青蛙，单巢最多两只、各巢合计最多三只在外，读档恢复归属与计时 | 世界事件调度、周期刷怪、分片刷怪上限、读档重复刷怪、世界状态监听；active／source-reviewed |

## 联机、存档与界面资源

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/network-sync-and-rpc|网络变量同步与模组 RPC 请求]] | 主模拟按玩家归属、距离与冷却校验路标开关和清除请求，远端监听网络变量刷新状态，可另测定向回执与跨分片通知 | 网络变量同步、dirty 事件、模组 RPC 服务端校验、客户端请求与定向回执、跨分片通知；active／source-reviewed |
| [[cookbook/save-load-and-persistence|存档读写、实体引用恢复与玩家跨分片迁移]] | 世界组件按旧 ID 找回本分片最后建造的箱子，玩家建造次数随恢复的会话接续，区分旧档缺项与换角 | 世界组件存档、GUID 引用恢复、OnLoadPostPass、玩家数据进洞、换角保留数据；active／source-reviewed |
| [[cookbook/custom-hud-and-widgets|自定义 HUD 与可拖拽的交互控件]] | 本地 Controls 挂载一次计数面板，按父节点缩放换算拖拽位移，松手或销毁时释放玩法输入焦点，按需改成独立弹窗 | 自定义 HUD、可交互 Widget、拖拽面板、HUD 缩放、按钮点击穿透；active／source-reviewed |
| [[cookbook/assets-anim-and-audio|美术资源、动画覆盖与音频接入]] | 展示锅丢下时播放工作动画和声音，完成后替换锅内图案，收起时重置，按需接入自制图集和音频包 | 美术资源接入、动画覆盖、自定义物品栏图标、小地图图集、自定义音效；active／source-reviewed |

返回 [[index/index|根导航]]。
