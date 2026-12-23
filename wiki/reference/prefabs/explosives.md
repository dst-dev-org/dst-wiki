---
title: "火药与红鞭炮（gunpowder、firecrackers）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "两种可点燃的爆炸消耗品对照：火药走 explosive 组件打 200/件范围伤害并兼作高级配方食材；红鞭炮无 explosive 组件、按叠数开方算响数只惊吓不伤害，配方锁农历新年神龛。"
aliases: ["gunpowder", "firecrackers", "火药", "红鞭炮", "Gunpowder", "Red Firecrackers", "鞭炮", "爆炸物", "黑色火药"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gunpowder.lua", "prefabs/firecrackers.lua", "components/explosive.lua", "components/burnable.lua", "prefabs/explode_small.lua", "prefabs/pigking.lua", "stategraphs/SGhound.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 火药与红鞭炮（gunpowder、firecrackers）

## 快速判断

- 职责与适用：两个都带 `explosive` 标签、都靠 burnable 点燃的消耗品，但结算完全不同——**火药**用 [[reference/components/explosive|explosive 组件]] 打范围伤害（200/件×堆数），**红鞭炮**没有 explosive 组件，点燃后经引信延时连续爆响、只惊吓带 `canbestartled` 的目标，**零伤害**；想做"点燃后延时爆炸的物品"分别对应这两套模板。[火药爆炸配置](../../../raw/current/scripts/prefabs/gunpowder.lua#L70-L72)、[鞭炮无组件](../../../raw/current/scripts/prefabs/firecrackers.lua#L94-L118)
- 优先使用：伤害型爆炸抄火药（组件链与整堆倍率归组件页，`[[reference/prefabs/slurtleslime|蛞蝓龟黏液]]` 是 buildingdamage/点燃开关的变体参照）；无伤惊吓型抄红鞭炮的自计时 `DoPop` 链。
- 重要副作用：火药整堆一起爆（叠数放大伤害）、被鼹鼠拾取立即在鼹鼠物品栏里爆炸；红鞭炮点燃起禁拾取，`NOCLICK`＋`scarytoprey` 要到引信动画结束、响第一响时才打上，响数随叠数平方根增长。[鼹鼠](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)、[三阶段](../../../raw/current/scripts/prefabs/firecrackers.lua#L45-L78)
- 修改边界：公共端只有标签/动画/漂浮；burnable、explosive 等玩法组件在 `ismastersim` 后挂载；爆裂 FX（`explode_small`、`explode_firecrackers`）归 [[reference/prefabs/explode_small|explode_small 族]]，本页只写触发、结算与门禁。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `gunpowder`（火药，Gunpowder） | 单工厂 `fn`：公共端 bank/build `gunpowder`＋tags `molebait`/`explosive` → 主模拟 stackable(40)＋inspectable＋burnable/propagator（3–6 秒随机引信、`SetOnBurntFn(nil)`）＋explosive(200、OnExplodeFn 停嘶声＋生成 explode_small)＋inventoryitem（`SetSinks(true)`、入鼹鼠栏即爆）＋bait＋hauntable | 物品类别 `item`；无 fuel、无漂浮；堆叠入容器无特殊限制。[工厂](../../../raw/current/scripts/prefabs/gunpowder.lua#L32-L82)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L346240-L346242) |
| `firecrackers`（红鞭炮，Red Firecrackers） | 单工厂 `fn`：公共端 bank/build `firecrackers`＋tag `explosive`＋漂浮 → 主模拟 stackable(40)＋inventoryitem＋inspectable＋burnable（`SetBurnTime(nil)` 恢复默认燃时、自定义点燃/灭火回调）＋hauntable；**无 explosive 组件** | 物品类别 `item`；引信启动（`StartFuse`）才删 burnable/stackable 组件并 `persists=false`；点燃到引信启动间的灭火可取消并恢复拾取。[工厂](../../../raw/current/scripts/prefabs/firecrackers.lua#L80-L118)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L345530-L345532) |

## 关键机制

### 火药：explosive 组件伤害链

- 触发：burnable 3–6 秒随机引信燃尽 → `DoneBurning` 先发 `onburnt`、跑普通烧毁回调（火药已设 nil，避免先被默认处理删除）→ 实体仍有效时调 `explosive:OnBurnt()`。[入口](../../../raw/current/scripts/components/burnable.lua#L291-L305)、[置空原因](../../../raw/current/scripts/prefabs/gunpowder.lua#L64-L66)
- 结算：对每个玩家按距爆点距离收敛的强度做屏幕闪光＋摇屏（`k=clamp(距离²/400,0,1)`、强度 `0.75(1−k)²`，距源 20 及以上不触发；`skip_camera_flash` 可关；视觉影响与下方实际伤害半径无关）→ `onexplodefn`（停嘶声、生成 `explode_small`）→ 读堆数 → `explosivedamage 200×堆数`（`GUNPOWDER_DAMAGE`）与组件默认 `buildingdamage 10`、范围 3 → 逐目标工作量/点燃/伤害/仇恨 → 世界 `explosion` 事件 → Remove。完整顺序、目标筛选与 knockback 见 [[reference/components/explosive]]。[镜头门槛](../../../raw/current/scripts/components/explosive.lua#L30-L42)、[回调](../../../raw/current/scripts/prefabs/gunpowder.lua#L21-L24)、[伤害键](../../../raw/current/scripts/tuning.lua#L2364)
- 鼹鼠分支：tag `molebait` 让鼹鼠偷拾；`SetOnPutInInventoryFn` 里 `owner.prefab == "mole"` 直接调 `explosive:OnBurnt()`——**在鼹鼠物品栏内立即按当前堆数爆炸**。[分支](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)
- 消费端：配方 `slingshotammo_gunpowder`（轰轰弹，见 [[reference/prefabs/slingshot-ammo]]）与 `cannonball_rock_item`（[[reference/prefabs/cannonball|炮弹]]）都以火药为食材；scenario `chest_crafting` 初始物资含火药（场景玩法，非常规世界生成）。[弹药配方](../../../raw/current/scripts/recipes.lua#L224-L224)、[炮弹配方](../../../raw/current/scripts/recipes.lua#L630-L630)

### 红鞭炮：无组件的连响惊吓链

- 触发分三段：`OnIgniteFn` 禁拾取（`canbepickedup=false`）并排一个 0 延迟 `starttask`；下一 tick 的 `StartFuse` 删掉 burnable 组件（防复燃）、播 `burn` 动画＋嘶声，按叠数算**响数 = `floor(33.4×sqrt(叠数+3)−58.8+0.5)`**（1 件 8 响、40 叠 160 响）排动画时长后的引爆，同时删 stackable、`persists=false`；动画完成后 `StartExploding` 才打 `NOCLICK`＋`scarytoprey` 标签并响第一响。[三阶段](../../../raw/current/scripts/prefabs/firecrackers.lua#L45-L78)
- 每响（`DoPop` 链，间隔 0.3–0.6 秒随机）：生成 `explode_firecrackers` 表现 → 10 单位（`FIRECRACKERS_STARTLE_RANGE`）内带 `canbestartled` 标签实体收 `startle` 事件（标签只保证收到事件，是否惊吓由各 SG 决定）→ 本体随机角度弹跳（y 速度 8）、按进度隐藏火炮符号、嘶声渐弱 → 最后一响后 Remove。**无伤害、无爆炸世界事件、无码头伤害**。[每响](../../../raw/current/scripts/prefabs/firecrackers.lua#L12-L43)、[范围键](../../../raw/current/scripts/tuning.lua#L3661)
- 惊吓消费者：`PushEvent("startle")` 的唯一 SG 消费端是 SGhound 的 startle 处理与状态（SGhound.lua L67-78、L587-588）；warglet 复用 SGhound（warglet.lua L278）。SGhound 收到事件还要排除已惊吓、雕像、死亡和冰冻目标——带标签的冰冻猎犬不会进入惊吓状态。chest_mimic 虽带 `canbestartled` 标签，但 SGchest_mimic 无任何 startle 处理——爆响对它实际无效。提前灭火（OnExtinguishFn）只在点燃排下的 0 延迟任务尚未运行时有效——取消任务并恢复拾取；`StartFuse` 跑过后无法再灭。[标签持有者](../../../raw/current/scripts/prefabs/firecrackers.lua#L11-L11)、[startle 消费](../../../raw/current/scripts/stategraphs/SGhound.lua#L67-L78)、[warglet 复用](../../../raw/current/scripts/prefabs/warglet.lua#L278-L278)、[灭火](../../../raw/current/scripts/prefabs/firecrackers.lua#L72-L78)

### 对照与共享口径

| 维度 | `gunpowder` | `firecrackers` |
|---|---|---|
| 爆炸载体 | explosive 组件（伤害/工作量/点燃/事件全链） | 自计时 DoPop 链（仅 startle 事件） |
| 单件伤害 | 200（×堆数） | 0 |
| 建筑/工作量 | 组件默认 buildingdamage 10 | 无 |
| 引信 | burnable 3–6 秒，燃尽触发 | burn 动画时长后按响数连爆 |
| 叠数作用 | 伤害×堆数 | 响数按 sqrt(叠数+3) 增长 |
| `explosive` 标签 | 有组件，标签只是标记 | 无组件；标签无伤害语义（脚本内该标签字面消费仅月裂晶石挖掘判定） |
| 水中 | `SetSinks(true)` 沉底 | 漂浮 |

作祟（hauntable）：两者都是 `MakeHauntableLaunchAndIgnite`，**回调只弹飞、不点燃，返回 true**。[挂载](../../../raw/current/scripts/prefabs/gunpowder.lua#L80-L80)、[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)

## 获取途径

| 注册名 | 途径 | 证据 |
|---|---|---|
| `gunpowder` | 配方：腐坏蛋 1＋木炭 1＋硝石 1，`TECH.SCIENCE_TWO`，单件 | [配方](../../../raw/current/scripts/recipes.lua#L507-L507) |
| `firecrackers` | 配方：幸运金块 `lucky_goldnugget`×1 制成 3 件，`TECH.PERDOFFERING_ONE`、`nounlock=true`、`actionstr="PERDOFFERING"`。需要 `PERDOFFERING` 至少 1 级，供品与启用方式见 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|活动建造与供奉科技]]。 | [配方](../../../raw/current/scripts/recipes.lua#L1189) |
| `lucky_goldnugget`（鞭炮食材） | 猪王小游戏奖励：`SPECIAL_EVENTS.YOTP`（猪王之年）激活时发 `lucky_goldnugget`，否则发普通金块 | [奖励](../../../raw/current/scripts/prefabs/pigking.lua#L540-L540) |

## 常见陷阱与限制

- **误区：红鞭炮会炸伤东西**：它没有 explosive 组件，`explosive` 只是标签；DoPop 链只发 `startle`，不结算伤害、不点燃、不推爆炸事件。要伤害型参照火药或 [[reference/prefabs/slurtleslime|蛞蝓龟黏液]]。[无组件](../../../raw/current/scripts/prefabs/firecrackers.lua#L94-L118)
- **边界：火药整堆连锁是大伤害**：扔 10 个火药在地上点一把火＝2000 基础伤害进修正（还各发一次世界 `explosion`）；整堆倍率与目标筛选见组件页。[整堆](../../../raw/current/scripts/components/explosive.lua#L48-L49)
- **边界：鼹鼠偷火药＝原地爆炸**：molebait 食饵行为＋入栏即爆回调；想带火药出门防鼹鼠只能靠容器隔离（该回调只看直接宿主 prefab）。[分支](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)
- **边界：红鞭炮响数不是线性**：公式按 `sqrt(叠数+3)`，1 件就有 8 响；`StartFuse` 起 `persists=false`＋组件被删——读档救不回进行中的爆放，灭火只在点燃后 0 延迟任务未跑的窗口内可取消恢复。[三阶段](../../../raw/current/scripts/prefabs/firecrackers.lua#L45-L78)
- **边界：鞭炮门禁在科技台而非掉落**：配方 nounlock 永不解锁，只能在世界里找到对应神龛现做；活动食材链 `猪王小游戏(YOTP) → lucky_goldnugget → 神龛配方`。[配方标记](../../../raw/current/scripts/recipes.lua#L1189)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndIgnite 只抛飞、不点燃，抛飞回调的返回值由假改为真。仅静态核对，未实机测试。
- 源码审阅：2026-11-11／2026-11-15 复核，Steam buildid 26474873。逐行实读 gunpowder.lua、firecrackers.lua 全文；对照 [[reference/components/explosive]] 与 [[reference/prefabs/explode_small]] 既有核验复用组件链与 FX 结论；burnable `DoneBurning→explosive` 入口、PERDOFFERING 神龛树（tuning）与 perdshrine prototyper、猪王 YOTP 奖励、startle 消费端定向核验（SGhound 唯一，收事件后仍排除已惊吓/雕像/死亡/冰冻；chest_mimic 有标签无处理）；鞭炮点燃/引信/第一响三阶段、explosive 镜头距离门槛与 skip_camera_flash（2026-11-15 复核）；响数公式与 1/40 叠数值代入自查；.po 两名称键。未覆盖：鞭炮动画资源内容、狗类 startle 状态帧级细节、月裂晶石挖掘判定全文（仅在标签消费检索中定位）。
- 游戏运行：未运行。200/40/8 响等为源码值与公式推导。
- 结构检查：validate_page.py 通过（见交付回报）。

相关：[[reference/components/explosive]]、[[reference/prefabs/explode_small|explode_small 族]]、[[reference/prefabs/slurtleslime|蛞蝓龟黏液（同组件第三例）]]、[[reference/prefabs/cannonball|炮弹（火药消费端）]]、[[reference/prefabs/slingshot-ammo|弹弓弹药（火药消费端）]]。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]。
