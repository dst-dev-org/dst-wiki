---
title: "鱼类计重器与农产品秤"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两种建筑按物品已有重量替换单台展品数据，分别展示鱼的捕获者与作物信息，农产品秤另可触发个人植物图鉴合照。"
aliases: ["trophyscale_fish", "trophyscale_oversizedveggies", "trophyscale_fish_placer", "trophyscale_oversizedveggies_placer", "trophyscale_fish_handmade", "trophyscale_oversizedveggies_plant", "鱼类计重器", "农产品秤", "适航秤", "农家花秤", "奖杯秤", "摆鱼展示", "巨型作物称重", "巨型作物合照", "秤的展品怎么取回"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["prefabs/trophyscale_fish.lua", "prefabs/trophyscale_oversizedveggies.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabutil.lua", "components/trophyscale.lua", "components/weighable.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "constants.lua", "tuning.lua", "recipes.lua", "prefabs/oceanfish.lua", "components/oceanfishingrod.lua", "prefabs/pondfish.lua", "prefabs/wobster.lua", "prefabs/veggies.lua", "prefabs/farm_plants.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "components/plantregistryupdater.lua", "plantregistrydata.lua", "networkclientrpc.lua", "widgets/redux/farmplantpage.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/staff_common.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼类计重器与农产品秤

## 快速判断

- 职责与适用：鱼类计重器接收 `fish` 类称重物，农产品秤接收 `oversizedveggies` 类称重物，后者也容纳合格的普通生作物。重量在物品侧生成，秤比较的是物品此时的 `weighable.weight`。查库存里的鱼重而保留鱼，使用[[reference/prefabs/pocket-scale|弹簧秤]]。[类型](../../../raw/current/scripts/constants.lua#L2264-L2268) [读重量与比较](../../../raw/current/scripts/components/trophyscale.lua#L57-L66) [普通作物接线](../../../raw/current/scripts/prefabs/veggies.lua#L645-L651)
- 优先使用：查称重门禁、拒绝与展品去向见[比较与替换](#比较与替换)，查捕获者和植物图鉴合照见[两类展示和图鉴记录](#两类展示和图鉴记录)。
- 重要副作用：比较成功会移除本次提交的一件物品，把数据记在这台秤上。有正重量纪录时，较轻、等重或无重量的输入会被拒绝，物品仍在提交方。成功替换时，旧展品按保存的数据重建并落在秤旁。[写入、消耗与结果](../../../raw/current/scripts/components/trophyscale.lua#L57-L89) [鱼秤旧件](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L127-L143) [农产品秤旧件](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L128-L139)
- 修改边界：动作发现使用实体标签，主模拟执行时还检查秤是否忙、着火或烧焦，以及目标组件和输入类型。两种原版建筑保持取回动作关闭，可在替换、锤拆、拆解和烧尽时恢复展品实体。[动作执行](../../../raw/current/scripts/actions.lua#L4655-L4685) [取回门禁](../../../raw/current/scripts/actions.lua#L5162-L5178) [鱼秤开关](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L336-L340) [农产品秤开关](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L398-L405)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trophyscale_fish`（鱼类计重器） | `fn` 创建 Transform、AnimState、MiniMapEntity、SoundEmitter、Network，设 `structure` 与 `trophyscale_fish` 标签后进入 pristine 分界。主模拟挂 `trophyscale` 和展示回调。 | 科学 2，冰 4、木板 2、石砖 1，配方最小间隔 2.5。使用 `scale_o_matic` 动画构建。[注册](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L372-L373) [构造](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L290-L340) [配方](../../../raw/current/scripts/recipes.lua#L689-L690) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L353630-L353632) |
| `trophyscale_oversizedveggies`（农产品秤） | 另一 `fn` 共用上述端分界，标签和主模拟组件类型改为 `oversizedveggies` 对应值。 | 科学 2，木板 4、干草 4，配方最小间隔 2.8。使用 `trophyscale_oversizedveggies` 动画构建。[注册](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L437-L438) [构造](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L355-L405) [配方](../../../raw/current/scripts/recipes.lua#L689-L690) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L353635-L353637) |
| `trophyscale_fish_placer`、`trophyscale_oversizedveggies_placer` | 两个源码文件各自返回的 `MakePlacer`。 | 各用本体的空秤动画作放置预览。[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1) [鱼秤预览](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L372-L373) [农产品秤预览](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L437-L438) |
| `trophyscale_fish_handmade`（适航秤）、`trophyscale_oversizedveggies_plant`（农家花秤） | 另厂 `CreatePrefabSkin` 绑定各自本体，通过 `basic_init_fn` 设置皮肤构建。 | 沿本体称重逻辑。两种图纸另归[[reference/prefabs/blueprints|蓝图]]。[皮肤归属](../../../raw/current/scripts/prefabskins.lua#L2072-L2079) [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13787-L13807) [皮肤回调](../../../raw/current/scripts/prefabskin.lua#L3883-L3895) [设置皮肤](../../../raw/current/scripts/prefabskin.lua#L106-L121) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L411694-L411702) |

## 关联机制导航

| 类型／对象 | 本设施的接线与范围 | 入口及证据 |
|---|---|---|
| 组件：`trophyscale`、`inspectable` | 主模拟比较、存一件数据。两种宿主各接入 `ComparePostFn`、`OnSpawnItemFromDataFn` 和检视回调。 | 本页按 build 26474873 核验。[[reference/components/trophyscale|组件接口旧版]]的核验版本为 26335394。[鱼秤组件](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L333-L340) [农产品秤组件](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L398-L405) |
| 输入：`weighable` | 鱼类使用 `fish`。海鱼库存态、提供重量区间的池鱼库存物品和可称重龙虾都挂这一类型。作物侧挂 `oversizedveggies`，普通生作物中非 `SEEDLESS` 者挂组件而留空重量，巨型新鲜形态在工厂赋重。 | [[reference/components/weighable|重量数据]]、[[reference/prefabs/ocean-fish#数值与转换|海鱼库存态]]、[[reference/prefabs/giant-crops#打蜡换手与称重|巨型作物]]。[海鱼](../../../raw/current/scripts/prefabs/oceanfish.lua#L534-L537) [池鱼](../../../raw/current/scripts/prefabs/pondfish.lua#L152-L157) [龙虾初始化](../../../raw/current/scripts/prefabs/wobster.lua#L145-L151) [普通作物](../../../raw/current/scripts/prefabs/veggies.lua#L645-L651) [巨型作物](../../../raw/current/scripts/prefabs/veggies.lua#L904-L909) |
| 动作／玩家 SG | 对秤提交 `COMPARE_WEIGHABLE`，简中按钮为「给予」。服务端 `give` 第 13 帧执行缓冲动作，客户端进入同名预测状态。 | [简中动作](../../../raw/current/scripts/languages/chinese_s.po#L625-L627) [服务端映射](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1570-L1573) [服务端执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12383-L12396) [客户端预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L2690-L2712) |
| 组件：`lootdropper`、`workable`、`hauntable`、`burnable`、`propagator`、积雪／月雹 helper | 两种秤都挂这些设施辅助能力，主模拟结果由各自锤击、起火、熄灭、烧尽与存读档回调决定。 | [[reference/components/workable]]、[[reference/components/burnable]]。[鱼秤辅助挂载](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L342-L367) [农产品秤辅助挂载](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L407-L432) |
| 事件／FX | `onnewtrophy` 更新秤面；两秤锤毁生成木质倒塌，鱼秤受击和非焦态锤毁另有水花。农产品秤按雕刻数据生成南瓜换装代理。 | [[reference/prefabs/collapse_big]]、[[reference/prefabs/splash]]、[[reference/prefabs/wave_med]]、[[reference/prefabs/pumpkincarving_swap_fx]]。[鱼秤](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L182-L212) [农产品秤](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L213-L252) |

## 比较与替换

1. 拿物品对建筑使用时，候选检查建筑、焦态与类型标签。重物也可从人物 BODY 槽提交，右键候选要求正在负重，且未骑乘、是物品的总持有者。动作执行时以 `invobject` 为先，缺省才取有 `heavy` 标签的 BODY 装备。两种路径都重验秤组件的 `accepts_items`、火／焦标签、物品 `weighable` 组件和类型标签。[重物候选](../../../raw/current/scripts/componentactions.lua#L905-L925) [库存物候选](../../../raw/current/scripts/componentactions.lua#L2008-L2024) [实际执行](../../../raw/current/scripts/actions.lua#L4655-L4685)
2. 秤为空或旧记录的重量为空／≤0 时，可接受任何通过门禁的同类型物品。已有正重量时，新件必须提供严格更大的重量，因此可称的普通无重生作物可以轮换在空秤或其他无重展品之后，放到已有巨型正重展品的秤上会失败。相同重量也失败，失败返回按类型拼出的 `_TOO_SMALL` 原因，无物品消耗。[比较逻辑](../../../raw/current/scripts/components/trophyscale.lua#L57-L89)
3. 成功后先存新件注册名、构建、重量、重型标志和物品自身的归属，再补宿主专属字段。重型标志看该物品重量在自身范围内的比例是否至少为 0.8。移除提交件（成叠取一件）后发 `onnewtrophy`，监听器重建已有旧件。两种秤都在这次动画中关闭接受门禁，按当前动画长度加一帧重开，五帧后换数字。两种秤面都使用五列数字，农产品秤的无正重展品走独立轻型符号和小于号读数。[比例](../../../raw/current/scripts/components/weighable.lua#L10-L12) [重型阈值](../../../raw/current/scripts/tuning.lua#L337) [记录与事件先后](../../../raw/current/scripts/components/trophyscale.lua#L60-L86) [鱼秤数字](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L72-L85) [鱼秤动画与门禁](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L127-L169) [农产品秤读数](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L61-L80) [农产品秤动画与门禁](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L128-L202)

## 两类展示和图鉴记录

- **鱼类计重器**以提交时鱼的构建为展品动画，检视显示重量和原有捕获归属。`prefab_override_owner` 优先使用对应名称或未知归属文本，否则比较物品记录的 `owner_userid` 与检视者，分别选自己或他人的文案。秤从物品复制归属字段，例如海钓完成时钓竿链为鱼设置捕鱼者。台上纪录属于该实体，数据是一张 `item_data`，跨台排行也不在此存储链上。[捕获归属](../../../raw/current/scripts/components/oceanfishingrod.lua#L341-L349) [秤的赋值](../../../raw/current/scripts/components/trophyscale.lua#L63-L76) [台面与检视](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L134-L155) [检视分支](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L239-L259)
- **农产品秤**的正重量展品显示作物重量与采收日，轻型展品走固定轻型描述。巨型作物侧的 `harvested_on_day` 随工厂与预加载维护，秤侧记录这个字段以供检视。普通新鲜巨型作物能参与，打蜡和腐烂工厂未挂 `weighable`，即使仍可负重也不能通过称重动作。[作物字段](../../../raw/current/scripts/prefabs/veggies.lua#L270-L284) [创建日](../../../raw/current/scripts/prefabs/veggies.lua#L862-L875) [秤补录字段](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L205-L235) [检视分支](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L298-L314) [蜡制工厂](../../../raw/current/scripts/prefabs/veggies.lua#L928-L1006) [腐烂工厂](../../../raw/current/scripts/prefabs/veggies.lua#L1008-L1082)
- **个人植物图鉴合照**另有门禁。农产品秤收下正重展品、有提交者且 `from_plant` 为真时，向该提交者推 `takeoversizedpicture`。农田植株掉落会设置该标记，旧记录重建时也可能补成真。恢复的展品重新提交并满足同样门禁时也可触发事件。玩家监听将作物键和格式化重量交给[[reference/components/plantregistryupdater#关键接口|图鉴更新器]]。图鉴要求玩家有用户 ID 且角色在原版名单中，远端玩家先走定向客户端 RPC，由本地按作物键保留首张或更重的一张，实际更新还需保存开启。图鉴 UI 读取这份个人数据，空秤、换秤或拆秤均不会使其与秤内当前纪录同步。[植株标记](../../../raw/current/scripts/prefabs/farm_plants.lua#L686-L691) [掉落接线](../../../raw/current/scripts/prefabs/farm_plants.lua#L917) [重建默认值](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L82-L94) [记录标记](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L213-L220) [事件触发](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L152-L178) [玩家监听](../../../raw/current/scripts/prefabs/player_common.lua#L692-L695) [事件转交](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L943-L948) [RPC 发送](../../../raw/current/scripts/components/plantregistryupdater.lua#L50-L60) [RPC 接收](../../../raw/current/scripts/networkclientrpc.lua#L1485-L1490) [比较和保存](../../../raw/current/scripts/plantregistrydata.lua#L270-L327) [图鉴 UI](../../../raw/current/scripts/widgets/redux/farmplantpage.lua#L415-L429)

## 展品恢复与读档

- 展品是存下的数据，因此置秤期间的新鲜度采用入秤时记下的比例，退回实体才回填。两类秤都通过 `SpawnPrefab` 创建新实体，并回填重量和归属。农产品秤还回填 `from_plant` 和南瓜切割数据。旧记录的 `from_plant` 缺失或为真时都重建为真，只有显式 `false` 保持为假，巨型作物自身的旧档预加载也默认缺值为真。采收日仅用于农产品秤展示期间的检视，重建后只恢复前面列出的字段。旧鱼在秤的位置生成并尝试弹出，旧作物在距秤 1.5 单位的随机方向放下。[通用重建](../../../raw/current/scripts/components/trophyscale.lua#L96-L117) [鱼秤落点与新鲜度](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L58-L70) [鱼秤回填](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L87-L93) [鱼秤采样](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L172-L176) [农产品秤落点](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L34-L59) [作物回填](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L82-L94) [检视采收日](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L298-L314) [作物旧档](../../../raw/current/scripts/prefabs/veggies.lua#L274-L284)
- 两种秤初始四点锤击工作量。锤毁按配方返料并释放展品，绿杖拆解进入 `ondeconstructstructure` 再释放展品，烧尽取消称重任务／声音、恢复展品再清记录，随后进入标准焦架。焦架工作量归一，后续锤拆时展品记录已清。右键取回还需要 `trophycanbetaken`，两秤都主动关闭该动作。[鱼秤拆烧](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L178-L197) [鱼秤烧尽](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L230-L237) [作物秤拆解和锤毁](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L238-L253) [作物秤烧尽](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L289-L296) [拆解事件](../../../raw/current/scripts/prefabs/staff_common.lua#L716-L745) [标准焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70) [配方返料](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)
- `trophyscale` 先恢复 `item_data`，设施 `OnLoad` 再从它恢复秤面。鱼秤恢复构建和数字，农产品秤区分轻重动画，并按需要恢复南瓜雕刻代理。正常读档直接恢复待机展示，存档时正在烧或已焦都记 `burnt`，这样的档会执行烧尽回调。[组件存读档](../../../raw/current/scripts/components/trophyscale.lua#L152-L160) [恢复顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021) [鱼秤存读档](../../../raw/current/scripts/prefabs/trophyscale_fish.lua#L262-L287) [农产品秤存读档](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L317-L353)

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。核对两个主体、预览、皮肤、比较与取回动作、单台数据和个人图鉴分流、展品替换与存读档。
- 未覆盖：实机多人竞态、普通轻型作物客户端标签预测的实际表现、视觉与音效资源、物理落点、旧档迁移和引擎持久化。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
