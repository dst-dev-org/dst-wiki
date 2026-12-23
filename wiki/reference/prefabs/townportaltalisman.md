---
title: "沙之石（townportaltalisman）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "可堆叠的随身传送门物品。城镇传送门被引导激活时，登记在案且符合门禁的沙之石会与它配对，右键使用消耗一枚，把自己与随从传送到门口，每次扣 50 理智。可从蚁狮上贡谢礼、蚁狮死亡结算和克劳斯包裹获得，也是懒人传送塔等配方的材料。"
aliases: ["townportaltalisman", "沙之石", "Desert Stone", "城镇传送门护符", "随身传送门"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/townportaltalisman.lua", "components/townportalregistry.lua", "components/teleporter.lua", "components/channelable.lua", "prefabs/townportal.lua", "componentutil.lua", "components/klaussackloot.lua", "prefabs/klaus_sack.lua", "prefabs/antlion.lua", "prefabs/antliontrinket.lua", "prefabs/cotl_trinket.lua", "mainfunctions.lua", "components/inventory.lua", "recipes.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "tuning.lua", "languages/chinese_s.po", "stategraphs/SGantlion_angry.lua", "entityscript.lua", "components/health.lua", "prefabs/corpses.lua", "components/lootdropper.lua", "stategraph.lua", "stategraphs/SGantlion.lua", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 沙之石（townportaltalisman）

## 快速判断

- 职责与适用：`townportaltalisman`（官方简中名"沙之石"，[po](../../../raw/current/scripts/languages/chinese_s.po#L353305-L353307)）是**可堆叠的随身城镇传送门**：注册进世界的 `townportalregistry`，被任意激活的城镇传送门按门禁配对后，右键使用即把使用者（含随从）传送到该传送门，自身消耗一枚。做"随身一次性传送门／按门禁配对的便携传送物"时参照本页。
- 优先使用：改传送门配对与广播协议 → [[reference/components/townportalregistry]]（沙之石与懒人传送塔共用）；改传送执行／到达表现 → [[reference/components/teleporter]]。本页只覆盖沙之石自身的工厂、来源、使用与消耗链。
- 重要副作用：每次传送消耗一枚（`stackable:Get():Remove()`，[L105-L115](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L105-L115)）并对玩家扣 `SANITY_HUGE`（50，[tuning.lua](../../../raw/current/scripts/tuning.lua#L2048)）理智；配对期间物品换激活图标、播循环音、加 `donotautopick` 标签。
- 修改边界：只覆盖单注册 `Prefab("townportaltalisman", fn, assets)` 的构造与消费链（[L198](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L198)）；`townportalregistry` 组件内部、懒人传送塔（`townportal` 结构）的引导玩法、传送到达状态的完整演出归各自页面。未运行游戏。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `townportaltalisman` | `fn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank=build=`townportaltalisman`、播 `inactive` → pristine 标签 `townportaltalisman`＋`townportal`（[L156-L157](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L156-L157)）→ 主模拟：`MakeHauntableLaunch`、`inventoryitem`（`SetSinks(true)` 落海沉没）、`teleporter`（`onActivate`／`offset=0`／`saveenabled=false`）、`inspectable`（`getstatus` 返回 ACTIVE）、`stackable`（`STACK_SIZE_LARGEITEM`=10）→ 监听 `linktownportals`／`onputininventory` 并推 `ms_registertownportal` | 唯一注册、无 placer；`townportal` 标签在 pristine 段，`teleporter` 标签由组件 `targetTeleporter` setter 按链接状态动态增删（[teleporter.lua L1-L6](../../../raw/current/scripts/components/teleporter.lua#L1-L6)）。物品有激活态贴图 `townportaltalisman_active` 与 shake/rise/fall 动画序列（[OnLinkTownPortals](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L57-L101)）。 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`teleporter` | `Target(other)` 写配对目标；`onActivate = OnStartTeleporting`（扣理智＋消耗）；`offset = 0`（**作到达端时**的落点偏移，但原版激活端只能是 `townportal` 结构——沙之石的 0 实际不生效：到达落点由目的端 offset（`townportal`=2）加 `FindWalkableOffset` 决定，全败才落门口原位，[Teleport 取目的端 offset](../../../raw/current/scripts/components/teleporter.lua#L174-L184)）；`saveenabled = false`（配对目标不入存档） | 主模拟组件，无 Replica；客户端靠复制的 `townportal`／`teleporter` 标签出动作 | [[reference/components/teleporter]]；[组件挂载](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L172-L175)、[标签随链接状态增删](../../../raw/current/scripts/components/teleporter.lua#L1-L6) |
| 组件：`townportalregistry`（世界） | 构造即推 `ms_registertownportal` 注册（掉在陨坑里、躺在箱子里都算——配对时按 `GetGrandOwner` 定位；构造注册早于坐标与入栏恢复，彼时按实体自身位置判定，见[常见陷阱](#常见陷阱与限制)） | 地表与洞穴世界各装一份（[forest.lua L675](../../../raw/current/scripts/prefabs/forest.lua#L675)、[cave.lua L533](../../../raw/current/scripts/prefabs/cave.lua#L533)），各分片独立配对 | [[reference/components/townportalregistry]]；[注册推事件](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L188) |
| API／事件：`linktownportals` | 参数为激活传送门时 `Target` 并进入激活表现；参数 nil 时解除配对回落 `inactive` | 广播由注册表发起：任一传送门被引导激活（推 `townportalactivated`）且激活点通过许可检查时，向所有通过点对点检查的注册物广播 | [激活广播](../../../raw/current/scripts/components/townportalregistry.lua#L30-L42)；[结构侧激活源](../../../raw/current/scripts/prefabs/townportal.lua#L46-L50) |
| API／数据：配对门禁 | 首次激活：激活点不在"障碍升起的 WagPunk 竞技场／Vault／查理 Boss 竞技场"才允许成为激活端（`IsTeleportLinkingPermittedFromPoint`）；（重）注册与激活广播按两端**当时**位置过点对点门禁——不得被升起的 WagPunk 障碍分隔、需过虚拟房间（VRS）规则（`IsTeleportingPermittedFromPointToPoint`） | 屏障联动另算：世界监听屏障开关与玩家进出屏障事件（进出经 0 帧去抖），屏障升起时 `RecheckPortals` 按 grand owner 当前位置重验竞技场内外并拆链／补链，补链分支直接推事件、不过点对点门禁（[屏障分支与事件，townportalregistry.lua L99-L164](../../../raw/current/scripts/components/townportalregistry.lua#L99-L164)、[（重）注册门禁，L79-L95](../../../raw/current/scripts/components/townportalregistry.lua#L79-L95)） | [激活点门禁](../../../raw/current/scripts/componentutil.lua#L1453-L1461)、[点对点门禁（含 VRS 分支）](../../../raw/current/scripts/componentutil.lua#L1390-L1407) |
| API／动作：`ACTIONS.TELEPORT` | 背包内右键（物品带 `teleporter` 标签时入列，[componentactions.lua L3018-L3020](../../../raw/current/scripts/componentactions.lua#L3018-L3020)）→ SG 走 `dolongaction`（[SGwilson.lua L1304-L1306](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1304-L1306)）；掉在地上被右键（场景段同标签＋`townportal` 标签）走 `give`——两条路都要求动作状态匹配后进 `entertownportal`，26 帧时 `teleporter:Activate` | 没配对（无 `teleporter` 标签）时不出现该动作 | [动作 fn](../../../raw/current/scripts/actions.lua#L3071-L3083)、[26 帧激活](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16135-L16138) |
| 关联 Prefab：`townportal`（懒人传送塔） | 配对的另一端：被引导（channelable）激活成为激活端，也是传送的**到达端**——其 offset=2、相机 2.9 秒／到达 2.8 秒覆盖组件默认（[townportal.lua L218-L221](../../../raw/current/scripts/prefabs/townportal.lua#L218-L221)）；沙之石也可作它的合成材料 | 结构件；配方 橙月之眼＋沙之石＋石砖 3、`TECH.LOST`（蓝图学得） | [[reference/prefabs/townportal#同分片引导与到达|塔的引导与到达]]、[[reference/components/townportalregistry]]；[配方](../../../raw/current/scripts/recipes.lua#L586) |
| 资源：ANIM `townportaltalisman.zip`＋INV_IMAGE `townportaltalisman_active` | 激活态换图标 `ChangeImageName`（[L68-L69](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L68-L69)） | 未激活用基础图标 | [资产声明](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L1-L4) |

## 典型接入

### 便携传送门物品的完整使用链

- 前提与选择：需要"放在背包里、靠近世界设施后可用、用后消耗"的传送物品时，复刻本链：pristine 打类别标签 → 主模拟挂 `teleporter`（`onActivate` 里做消耗与代价）→ 推 `ms_registertownportal` 让世界注册表管理配对。
- 生效与撤销：配对是运行时状态——激活传送门存在且通过门禁时 `linktownportals` 建链，激活端取消／销毁（注册表监听 `townportaldeactivated` 与 `onremove`）即 `linktownportals`（nil）拆链；配对目标不写存档（`saveenabled=false`，[teleporter.lua L377-L381](../../../raw/current/scripts/components/teleporter.lua#L377-L381)）。**引导态不入存档**（`channelable` 组件全文无 OnSave/OnLoad，[components/channelable.lua](../../../raw/current/scripts/components/channelable.lua)），读档后没有激活端、需玩家重新引导；注册表的补链分支只服务"（重）注册那一刻激活端已在"的情形（[OnRegisterTownPortal L89-L95](../../../raw/current/scripts/components/townportalregistry.lua#L89-L95)）——跨分片携带的沙之石经反序列化重建实体、配对不随行：注册推事件在工厂内**同步**触发（[L188](../../../raw/current/scripts/prefabs/townportaltalisman.lua#L184-L195)、[PushEvent 同步回调](../../../raw/current/scripts/entityscript.lua#L1312-L1326)），此刻存档坐标尚未恢复（`SpawnSaveRecord` 先 `SpawnPrefab` 再设坐标，[mainfunctions.lua L464-L474](../../../raw/current/scripts/mainfunctions.lua#L464-L474)）、物品也未入栏（`Inventory:OnLoad` 的 `GiveItem` 在后，[inventory.lua L293-L302](../../../raw/current/scripts/components/inventory.lua#L293-L302)；入栏回调 `topocket` 只取消动画任务、不再推注册）——构造时按**彼时可取位置**（grand owner 未就位，即实体自身默认位置）尝试补链，最终落地点与背包归属不参与该次判定；后续激活广播与屏障事件才按当时位置重验。
- 原版依据：下列流程为改写展示节选（非逐字源码，行号为核验依据）。

```text
待机    构造 → ms_registertownportal 注册进 townportalregistry（地表/洞穴各一份）
        此时 teleporter 无 target，"teleporter" 标签不存在 → 无可用动作
建链    任一注册传送门开始引导 → townportalactivated
        注册表：激活点过 IsTeleportLinkingPermittedFromPoint 且尚无激活端 → 成为激活端
        遍历注册物（含背包内沙之石，按 grand owner 定位）→ 两端过点对点门禁
        → 推 linktownportals(激活端) → 沙之石 teleporter:Target、换激活图标、加 donotautopick
使用    玩家右键（背包内或地上的已配对沙之石）→ ACTIONS.TELEPORT → SG entertownportal
        26 帧 → teleporter:Activate → onActivate：扣 50 理智、stackable 消耗一枚
        → Teleport 按目的端 offset=2 搜落点（全败才落门口原位）
        → 目的端 ReceivePlayer（相机 2.9s／到达 2.8s，townportal 覆盖值）
拆链    激活端停止引导/被敲/被移除 → 注册表广播 linktownportals(nil) → 回落 inactive
```

- 调整与验证：消耗发生在 `onActivate` 回调里，复刻时把"是否消耗"改为条件判断即可实现不消耗的传送符；沙之石未改 travel 字段（组件默认 3/4 秒），但原版到达端 `townportal` 覆盖为相机 2.9／到达 2.8 秒（[townportal.lua L218-L221](../../../raw/current/scripts/prefabs/townportal.lua#L218-L221)；`ReceivePlayer` 读接收端值，[teleporter.lua L325-L346](../../../raw/current/scripts/components/teleporter.lua#L325-L346)）——调观感要改**目的端**字段。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **获取路径。** `recipes.lua` 与 `map/` 的精确注册名检索分别命中材料用途和零处摆放。
  - **蚁狮上贡。** 蚁狮要求 `rocktribute > 0`，有待发奖品或和平图已记录 `wantstofightdata` 时拒收。普通战斗请求入队后，由和平图消费时写该字段。请求仍在队列时，收取测试读取当时已写入的字段。`antliontrinket` 与 `cotl_trinket` 先匹配各自的蓝图组。暖石、热铃按 `currentTempRange` 分流，冷档 ≤1 或热档 ≥4 走战斗贡品分支。是否切入战斗还要看吞咽完成时蚁狮是否仍可存档且尚无 `combat`。未命中前述分流且 `goldvalue > 0` 的普通贡品登记沙之石作为谢礼。 [收取门禁](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119) · [事件入队](../../../raw/current/scripts/entityscript.lua#L1330-L1348) · [队列消费](../../../raw/current/scripts/stategraph.lua#L473-L485) · [记录战斗贡品](../../../raw/current/scripts/stategraphs/SGantlion.lua#L106-L112) · [分流](../../../raw/current/scripts/prefabs/antlion.lua#L121-L139) · [切图门禁](../../../raw/current/scripts/prefabs/antlion.lua#L284-L314) · [[reference/stategraphs/SGantlion#贡品动作与排队|吞咽后的开战请求]] · [沙滩玩具贡品值](../../../raw/current/scripts/prefabs/antliontrinket.lua#L34-L36) · [联动饰品贡品值](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L35-L37)
  - **蚁狮死亡。** 基础清单固定含 6 枚，另有两项基础概率各 50%。死亡状态走到第 42 帧且仍可存档时执行 `DropDeathLoot`。初判无留尸资格时调用落地流程，经过掉落组件的燃烧转换检查。初判有留尸资格时则生成并暂存清单。初判符合留尸资格时，休眠可能在第 42 帧前触发替换，跳过清单生成。留下的尸体只处理已有清单。详见 [[reference/prefabs/antlion#死亡清单与留尸|蚁狮死亡清单与留尸]]。 [基础清单](../../../raw/current/scripts/prefabs/antlion.lua#L43-L50) · [死亡提交](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L254-L262) · [落地或暂存](../../../raw/current/scripts/entityscript.lua#L2188-L2200) · [燃烧转换](../../../raw/current/scripts/components/lootdropper.lua#L415-L445) · [休眠早切](../../../raw/current/scripts/components/health.lua#L561-L564) · [开启休眠分支](../../../raw/current/scripts/components/health.lua#L601-L609) · [尸体处理](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)
  - **克劳斯包裹。** 真钥匙开包时，第 4 堆从含沙之石的 `giant_loot3` 抽 2 个不同项，连同该堆物品打包成礼物掉落。 [候选](../../../raw/current/scripts/components/klaussackloot.lua#L32) · [开包](../../../raw/current/scripts/prefabs/klaus_sack.lua#L66-L70)
- **它也是材料**：懒人传送塔（橙月之眼＋沙之石＋石砖 3）、刮地皮头盔（牛毛 5＋猪皮 3＋沙之石 1）、搬运海螺（盐晶 3＋沙之石＋外壳碎片 3）三张配方都消耗它（[recipes.lua](../../../raw/current/scripts/recipes.lua#L586-L587)、[L989](../../../raw/current/scripts/recipes.lua#L989)；材料名经 po 核验：[搬运海螺](../../../raw/current/scripts/languages/chinese_s.po#L346605-L346607)、[盐晶](../../../raw/current/scripts/languages/chinese_s.po#L351725-L351727)、[外壳碎片](../../../raw/current/scripts/languages/chinese_s.po#L352465-L352467)）；开出后是当传送符用还是当材料用需要权衡。
- **边界：沙之石本身不能当激活端。** 激活端只能是开始引导的传送门结构（推 `townportalactivated`）；沙之石只推注册、不推激活。没有激活传送门时背包里的沙之石永远是无动作的普通物品。
- **边界：配对按"当时位置＋门禁"判定；常规移动无逐帧刷新，但 WagPunk 屏障联动会响应持有者位置。** 点对点门禁只在激活瞬间与（重）注册补链时按当时位置执行（[OnRegisterTownPortal L89-L95](../../../raw/current/scripts/components/townportalregistry.lua#L89-L95)）；世界另监听屏障开关与玩家进出屏障事件（[L162-L164](../../../raw/current/scripts/components/townportalregistry.lua#L162-L164)，进出事件经 0 帧去抖、仅屏障升起时重验，[L140-L152](../../../raw/current/scripts/components/townportalregistry.lua#L140-L152)）：`RecheckPortals` 按 grand owner **当前位置**重验竞技场内外并拆链／补链（[L99-L135](../../../raw/current/scripts/components/townportalregistry.lua#L99-L135)），补链分支直接推 `linktownportals` 事件、不再过点对点门禁（[L117-L123](../../../raw/current/scripts/components/townportalregistry.lua#L117-L123)）——例：屏障升起时从外部带已链接的沙之石走进竞技场，进出事件触发重验、按玩家位置判在竞技场内即拆链（沙之石无 `channelable`，只收链事件）；屏障仍升起时走出竞技场则直接补链。竞技场外的常规移动不触发重验。引导态不入存档（见"典型接入"），读档后需玩家重新引导才有激活端；跨分片携带经反序列化重建实体、配对不随行（`saveenabled=false` 不写目标，[teleporter.lua L377-L381](../../../raw/current/scripts/components/teleporter.lua#L377-L381)）——注册推事件在工厂内**同步**触发、早于存档坐标恢复与入栏（见"典型接入"），构造时按彼时可取位置（实体自身默认位置）尝试补链，不是"记住原来的门"，也不以最终落地点或玩家位置保证该次判定；后续激活广播与屏障事件才按当时位置重验。
- **误区：teleporter 组件有 Replica。** 组件只在主模拟挂载、不在联网组件白名单；客户端能右键是因为 `teleporter` 标签本身随实体复制（标签网络化，非组件 Replica）。
- **边界：作祟只是弹飞。** `MakeHauntableLaunch` 不抽概率，直接抛飞，写入作祟值 `HAUNT_TINY`（[standardcomponents.lua L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)）；沙之石不会被作祟点燃。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本物品使用 MakeHauntableLaunch，直接抛飞、不点燃，未调用点燃组合。仅静态核对，未实机测试。
- 源码审阅（Steam buildid 26474873）覆盖沙之石构造、世界注册、配对、消耗和存读档，以及蚁狮谢礼、死亡清单与克劳斯包裹。按注册名检索 `recipes.lua` 和 `map/`，并沿上贡与掉落的动态生成入口核对获取路径。
- 名称核验：工具箱 `inspect_prefab_names.py` 定向查 `chinese_s.po`——`STRINGS.NAMES.TOWNPORTALTALISMAN`＝"沙之石"（msgid "Desert Stone"，锚点见快速判断）；`DESCRIBE.TOWNPORTALTALISMAN.ACTIVE`＝"更清醒的人会选择步行。"（[po L20960-L20962](../../../raw/current/scripts/languages/chinese_s.po#L20960-L20962)）；配方材料名 `HERMITCRAB_SHELL`＝"搬运海螺"、`SALTROCK`＝"盐晶"、`SLURTLE_SHELLPIECES`＝"外壳碎片"（锚点见"常见陷阱"）。任务书暂拟名"城镇传送门护符"与 .po 实显不符，已按实显改题。
- 未覆盖：`townportal` 结构的引导（channelable）玩法与 `entertownportal`／`exittownportal` 状态完整演出（归传送门与玩家 SG 页）；WagPunk 障碍与 VRS 规则的内部实现（本页只记门禁调用点与条件）；`SetSinks` 落海沉没的组件内部机制；未运行游戏。

## 相关链接

- [[reference/components/townportalregistry|townportalregistry 组件]]（配对广播协议权威页）、[[reference/components/teleporter|teleporter 组件]]、[[reference/components/remoteteleporter|远程传送]]（另一套传送链）
- [[reference/prefabs/monstermeat|怪物肉三态]]（蚁狮上贡链的另一端）
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
