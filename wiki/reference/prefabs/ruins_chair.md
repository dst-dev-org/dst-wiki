---
title: "遗物家具（椅、碟、碗、盘、桌与花瓶）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴遗物家具受击降到半血以下时原地变破损，石砖修满可恢复仿制配方扫描。碟碗盘、桌椅和花瓶各有掉落规则，完整椅另有坐席与休憩恐惧接线。"
aliases: ["ruins_chair", "ruins_rubble_chair", "ruins_plate", "ruins_bowl", "ruins_chipbowl", "ruins_vase", "ruins_rubble_vase", "ruins_table", "ruins_rubble_table", "遗物", "破损遗物", "遗物家具", "遗物花瓶", "遗物桌", "遗物椅", "破损遗物椅", "遗物椅怎么修", "遗物椅能坐吗", "遗物椅石砖", "休憩恐惧怎么出现", "遗物椅扫描"]
tags: [prefab, building, loot, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/smashables.lua", "map/layouts.lua", "map/rooms/cave/ruins.lua", "map/tasks/ruins.lua", "map/static_layouts/spiral.lua", "map/object_layout.lua", "map/static_layouts/rooms/archive_hallway/one.lua", "map/static_layouts/rooms/room_residential/two.lua", "components/health.lua", "components/combat.lua", "components/repairable.lua", "components/lootdropper.lua", "components/sittable.lua", "components/ruinsshadelingspawner.lua", "components/recipescanner.lua", "prefabs/ruins_shadeling.lua", "prefabs/ruinsrelic.lua", "prefabs/cutstone.lua", "prefabs/cave.lua", "prefabs/winona_holoitems.lua", "prefabs/sacred_chest.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "recipes.lua", "entityscript.lua", "componentutil.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 遗物家具（椅、碟、碗、盘、桌与花瓶）

## 快速判断

- 职责与适用：洞穴原生遗物家具，一共 9 个注册。完整椅可坐，其他造型和掉落见[碟碗盘、桌与花瓶](#碟碗盘桌与花瓶)。全部按 `repairable_stone` 标签显示「遗物」或「破损遗物」。「遗物椅」等带造型的名称用于检索。[共用工厂返回](../../../raw/current/scripts/prefabs/smashables.lua#L321-L329) · [显示名](../../../raw/current/scripts/prefabs/smashables.lua#L191-L193) · [遗物译名](../../../raw/current/scripts/languages/chinese_s.po#L351380-L351382) · [破损译名](../../../raw/current/scripts/languages/chinese_s.po#L351660-L351662)
- 优先使用：查临界伤害、修复与返料看[打坏、修复与打碎](#打坏修复与打碎)，走[坐席、休憩恐惧与扫描](#坐席休憩恐惧与扫描)可查椅子的实际消费者。
- 重要副作用：打掉至低于半血会转破损并移除坐席；击杀会直接打散、掷掉落并移除本体。破损修回完整复用原实体与注册名，无需更换为另一注册。[破损](../../../raw/current/scripts/prefabs/smashables.lua#L133-L165) · [打散](../../../raw/current/scripts/prefabs/smashables.lua#L49-L55) · [修回](../../../raw/current/scripts/prefabs/smashables.lua#L112-L131)
- 修改边界：玩家制作的 [[reference/prefabs/ruinsrelic|仿制遗物]] 使用 `ruinsrelic_*` 系列，和原生遗物各有工厂、初始生命、破损与资料登记规则。[仿制注册入口](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L151-L159) · [仿制配方](../../../raw/current/scripts/recipes.lua#L737-L742)

## 注册与构造

| 注册 | 默认生命及组件 | 代码入口 |
|---|---|---|
| `ruins_chair` | 外观完整，构造后置 80% 最大生命，给 `sittable` 和完整椅扫描键。 | [包装](../../../raw/current/scripts/prefabs/smashables.lua#L313-L315) · [注册](../../../raw/current/scripts/prefabs/smashables.lua#L323) · [完整态](../../../raw/current/scripts/prefabs/smashables.lua#L89-L110) |
| `ruins_rubble_chair` | 共用 `ruins_chair` 动画，构造后 20% 最大生命，给石系修复并关闭扫描键，须修至满值恢复。 | [包装](../../../raw/current/scripts/prefabs/smashables.lua#L317-L319) · [注册](../../../raw/current/scripts/prefabs/smashables.lua#L328) · [破损态](../../../raw/current/scripts/prefabs/smashables.lua#L133-L156) |

两者都有 0.25 障碍半径、`smashable`／`stone`、免电与免光环伤害标签。主模拟挂 `combat` 和 `health` 接收伤害，最大生命按 90±20 随机，图鉴 90 为展示值。工厂末尾初始化外观状态及生命百分比。破损位在服务端写入网络布尔值，由更新回调同步取消或填回 `SCANNABLE_RECIPENAME`。[外观、标签与网络字段](../../../raw/current/scripts/prefabs/smashables.lua#L195-L245) · [战斗及生命](../../../raw/current/scripts/prefabs/smashables.lua#L250-L265) · [初始生命](../../../raw/current/scripts/prefabs/smashables.lua#L294-L307) · [随机公式](../../../raw/current/scripts/util.lua#L547-L549) · [网络更新](../../../raw/current/scripts/prefabs/smashables.lua#L39-L46)

### 碟碗盘、桌与花瓶

| 注册 | 初始状态与外观 | 智能部署半径 | 死亡掉落配置 |
|---|---|---|---|
| `ruins_plate`、`ruins_bowl`、`ruins_chipbowl` | 碟、碗、盘。初始 80% 生命，黏土类，无受击动画回调，状态改变时直接切换 `idle`／`broken`。 | 碟和盘 0.25，碗 1。 | 工厂跳过显式掉落配置。死亡返料以原生注册名查 `AllRecipes`，原版未登记这三个键，因此没有配方返料。完整态供扫描的仿制配方使用 `ruinsrelic_plate`、`ruinsrelic_bowl`、`ruinsrelic_chipbowl` 三个键。[返料查键](../../../raw/current/scripts/components/lootdropper.lua#L242-L250) · [仿制配方](../../../raw/current/scripts/recipes.lua#L737-L739) |
| `ruins_table`、`ruins_rubble_table` | 完整桌初始 80%，破桌 20%。共用 `ruins_table` bank／build，岩石材质，启用受击动画。 | 1.6 | 与椅子共用的 `smashables` 概率表和 1% 额外池。 |
| `ruins_vase`、`ruins_rubble_vase` | 完整花瓶初始 80%，破花瓶 20%。共用 `ruins_vase` bank／build，黏土类，启用受击动画。 | 1 | 构造时随机选一个小饰品，配为独立 10% 掉落条目。另有基础 5% 的单次加权池，含同一个小饰品、蜘蛛丝、铥矿、针线包各 0.1，洞穴蜘蛛、喷吐蜘蛛和穴居猴各 0.05。 |

以上注册都将碰撞半径设为 0.25。各自构造时设置智能部署半径，沿用完整／破损切换规则，受击变化在同一实例上。完整态按注册名尾部生成 `ruinsrelic_<造型>` 扫描键，破损态清空。各变体的图鉴代理指向 `ruins_chair`。[注册参数](../../../raw/current/scripts/prefabs/smashables.lua#L313-L329) · [初始生命](../../../raw/current/scripts/prefabs/smashables.lua#L294-L307) · [碰撞、材质、扫描与图鉴](../../../raw/current/scripts/prefabs/smashables.lua#L195-L245) · [受击](../../../raw/current/scripts/prefabs/smashables.lua#L49-L65) · [状态切换](../../../raw/current/scripts/prefabs/smashables.lua#L89-L166) · [掉落配置](../../../raw/current/scripts/prefabs/smashables.lua#L267-L292) · [掉落器结算](../../../raw/current/scripts/components/lootdropper.lua#L186-L250) · [仿制配方](../../../raw/current/scripts/recipes.lua#L737-L742)

花瓶选饰品的候选为 `trinket_1`、`trinket_3`、`trinket_9`、`trinket_12`、`trinket_6`。10% 条目与 5% 加权池分别掷点，若都选中饰品可以掉出两件同种饰品。构造和加载都会先经过工厂选择池，Prefab 自定义的存档字段只有破损位与最大生命。[选择与配置](../../../raw/current/scripts/prefabs/smashables.lua#L267-L281) · [两次概率](../../../raw/current/scripts/components/lootdropper.lua#L186-L210) · [存档字段](../../../raw/current/scripts/prefabs/smashables.lua#L168-L188)

洞穴的 `Spiral` 房间放一个同名布局。布局的 `relics` 区域有放回地抽 15 项，池含 9 种遗物、铥矿碎片与岩石，抽中的条目由布局工具展开到区域内的点。也有其他路径布桌和花瓶，例如档案走廊与遗迹住宅的布局直接写入实体类型，`Vacant` 和 `Labyrinth` 房间的散布表则列出破桌和破瓶。散布的 0.1 是权重。[洞穴任务](../../../raw/current/scripts/map/tasks/ruins.lua#L91-L103) · [房间](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L357-L369) · [区域标记](../../../raw/current/scripts/map/static_layouts/spiral.lua#L138-L151) · [候选池](../../../raw/current/scripts/map/layouts.lua#L827-L834) · [有放回抽取](../../../raw/current/scripts/util.lua#L312-L320) · [布局消费](../../../raw/current/scripts/map/object_layout.lua#L184-L219) · [档案走廊](../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/one.lua#L136-L203) · [遗迹住宅](../../../raw/current/scripts/map/static_layouts/rooms/room_residential/two.lua#L78-L115) · [空房](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L208-L234) · [迷宫](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L465-L486)

## 打坏、修复与打碎

1. `ATTACK` 读取 `smashable` 显示击碎文案，经战斗组件将伤害结算到生命值。完整椅在新生命比例严格低于 0.5 且较原值降低时原地转破损。破损态移除 `sittable`、`structure` 和 `limited_chair`，安装石系修复并取消这把椅已排的苏醒任务。受到致命伤则走死亡事件，执行掉落和移除。[攻击和文案](../../../raw/current/scripts/actions.lua#L1980-L2003) · [实际伤害](../../../raw/current/scripts/components/combat.lua#L675-L678) · [生命结算](../../../raw/current/scripts/components/health.lua#L614-L648) · [受击和死亡接线](../../../raw/current/scripts/prefabs/smashables.lua#L49-L65) · [原地切换](../../../raw/current/scripts/prefabs/smashables.lua#L133-L166)
2. 用 [[reference/prefabs/basic-refined-materials|石砖]] 走 `REPAIR`。目标有 `repairable`、材料有匹配的石系 `repairer` 并且生命可修时，石砖请求恢复 50 点生命，成功消耗一个。修到满时给修理者 5 理智（有理智组件才有），切回完整动画，恢复坐席、扫描键，移除修复组件。没满仍保留破损，可以继续用石砖。[动作](../../../raw/current/scripts/actions.lua#L984-L999) · [石砖组件](../../../raw/current/scripts/prefabs/cutstone.lua#L41-L43) · [回复量](../../../raw/current/scripts/tuning.lua#L2114) · [理智量](../../../raw/current/scripts/tuning.lua#L2043) · [材料判断与消耗](../../../raw/current/scripts/components/repairable.lua#L106-L115) · [修复结算](../../../raw/current/scripts/components/repairable.lua#L148-L182) · [状态回调](../../../raw/current/scripts/prefabs/smashables.lua#L89-L131)
3. 两种注册的死亡掉落配置相同。共享表分别掷岩石 80%、石砖 10%、烂电线 5%；另有基础 1% 的额外随机池，从齿轮、绿宝石、黄宝石、橙宝石、噩梦燃料等权选一个。掉落器分别结算两块，使用基础概率描述，死亡并不要求一定给一份材料。[共享表](../../../raw/current/scripts/prefabs/smashables.lua#L24-L29) · [额外池](../../../raw/current/scripts/prefabs/smashables.lua#L283-L290) · [掉落器](../../../raw/current/scripts/components/lootdropper.lua#L186-L226)

保存的椅子字段有破损位和实际最大生命。预加载先还原最大生命，再按保存的破损位重接状态，组件自身加载当前剩余生命。两种注册默认初态不同，已经修复的破损注册和打残的完整注册均可随档恢复各自当前状态。[椅子存读](../../../raw/current/scripts/prefabs/smashables.lua#L168-L188) · [生命组件](../../../raw/current/scripts/components/health.lua#L152-L178)

## 坐席、休憩恐惧与扫描

### 坐席

完整态新增 `sittable`，挂 `limited_chair` 与 `uncomfortable_chair`。空位且无火标签才出坐下动作候选，服务器在玩家 `start_sitting` 状态检查椅子仍有组件且空位，设置占座者后走受限朝向的坐下动画。椅子打坏时移除组件会推 `becomeunsittable`，跳上椅及坐稳流程有退场监听。[椅子接线](../../../raw/current/scripts/prefabs/smashables.lua#L100-L109) · [动作候选](../../../raw/current/scripts/componentactions.lua#L797-L800) · [动作门禁](../../../raw/current/scripts/actions.lua#L6017-L6027) · [进入状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L23698-L23735) · [跳上与退场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L23761-L23795) · [移除组件](../../../raw/current/scripts/components/sittable.lua#L60-L66)

### 休憩恐惧

洞穴世界挂 `ruinsshadelingspawner`。完整椅在有这组件时注册苏醒与休眠回调；苏醒时若没有已排任务，会排一个 0 延迟检查，休眠或变破损时取消并清理任务字段。检查时须世界未记录现有休憩恐惧、无冷却、椅上无人且椅坐标命中地图视觉节点 `"Nightmare"`。满足才在椅位置生成并占座。仅把椅修到满会接回苏醒回调，修复回调没有直接生成一只。[世界接入](../../../raw/current/scripts/prefabs/cave.lua#L567-L572) · [补挂与撤销](../../../raw/current/scripts/prefabs/smashables.lua#L72-L109) · [破损清除](../../../raw/current/scripts/prefabs/smashables.lua#L133-L155) · [生成条件与占座](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L39-L56)

休憩恐惧完成死亡掉落时发 `ruins_shadeling_looted`，世界由此计一游戏日冷却。普通消失只清实体引用。恐惧自身不持久化，当前引用与冷却是世界组件的运行期字段。组件的 `LongUpdate` 能推进现有冷却，组件没有存读档钩子。世界把移除和失去座位的监听挂在生成该恐惧的椅子上，恐惧移除时只清引用，因此仍在场的旧椅可以留着监听。若第二把椅子后来生成了新恐惧，移除旧椅或让旧椅变为不可坐，也可能把世界当前的这只新恐惧赶走。主动退场分支没有死亡掉落。[运行期冷却与清理](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L1-L37) · [监听与推进](../../../raw/current/scripts/components/ruinsshadelingspawner.lua#L39-L67) · [监听按实体记录](../../../raw/current/scripts/entityscript.lua#L1214-L1228) · [实体移除清理](../../../raw/current/scripts/entityscript.lua#L1747-L1754) · [不持久化](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L159-L163) · [死亡和退场](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L35-L69)

### 仿制配方的扫描入口

完整椅把 `SCANNABLE_RECIPENAME` 指到 `ruinsrelic_chair`，破损椅清掉该映射。[[reference/prefabs/monkey-holo|校准观察机]] 可走扫描组件解锁尚未习得且允许学习的仿制配方，成功发事件并移除扫描器；另可使用 [[reference/prefabs/blueprints|仿制遗物椅子蓝图]]。仿制配方要求一块石砖，使用自己的 `ruinsrelic_chair_placer` 预览。[扫描键](../../../raw/current/scripts/prefabs/smashables.lua#L39-L46) · [扫码消费者](../../../raw/current/scripts/components/recipescanner.lua#L17-L44) · [观察机结算](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L242-L254) · [蓝图入口之一](../../../raw/current/scripts/prefabs/sacred_chest.lua#L21) · [配方](../../../raw/current/scripts/recipes.lua#L741) · [仿制预览](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L158)

## 关联机制导航

| 入口 | 用途 |
|---|---|
| [[reference/prefabs/ruinsrelic|仿制遗物]] | 玩家所造的仿制椅及预览，使用另一组注册。 |
| [[reference/prefabs/basic-refined-materials|基础精炼材料]] | 石砖的合成与石系修复。 |
| [[reference/prefabs/collapse_big|建筑倒塌特效]] | 遗物椅死亡时生成岩石材质 `collapse_small`。 |
| [[reference/components/roseinspectable|残影互动]] | 共用工厂挂增加恐惧产出机会的残影回调和激活冷却。[调用](../../../raw/current/scripts/prefabs/smashables.lua#L304-L307) · [helper](../../../raw/current/scripts/componentutil.lua#L634-L646) |

## 验证记录

- 核验范围：Steam build `26797476`。复核新增七项注册、地牢布局样本、初态、扫描、死亡掉落与存档。两种椅的既有 Lua 来源和实用简中锚点与旧版一致。
- 未覆盖：所有洞穴房型放置、休憩恐惧全部远端行为、仿制皮肤及容器资源表现。
- 未运行游戏；多人抢座、地图边缘视觉节点和演出时间按静态源码理解。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
