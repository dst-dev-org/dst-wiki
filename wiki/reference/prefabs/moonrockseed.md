---
title: "天体宝球（moonrockseed）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/moonrockseed.lua 双注册的随身科技台与地图图标：CELESTIAL 1/3 档原型机（升级后解锁月岩高阶配方）、接近点亮与合成特效、全场地图追踪图标；从月岩壳（月陨石雨保护壳）采出，从天体英雄尸体采出即带升级档。"
aliases: ["moonrockseed", "天体宝球", "Celestial Orb", "月石种", "moonrockseed_icon"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonrockseed.lua", "prefabs/rocks.lua", "prefabs/alterguardian_phase3dead.lua", "components/worldmeteorshower.lua", "components/meteorshower.lua", "components/lootdropper.lua", "components/inventory.lua", "prefabs/shadowmeteor.lua", "prefabs/moon_altar.lua", "prefabs/hermitcrab.lua", "prefabs/moon_device.lua", "containers.lua", "widgets/uiclock.lua", "mainfunctions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 天体宝球（moonrockseed）

## 快速判断

- 职责与适用：`prefabs/moonrockseed.lua` 注册两件实体：可携带的原型机 item `moonrockseed`（官方简中"天体宝球"，[chinese_s.po L348465-L348467](../../../raw/current/scripts/languages/chinese_s.po#L348465-L348467)）与全图追踪用 `moonrockseed_icon`（[注册 L357-L358](../../../raw/current/scripts/prefabs/moonrockseed.lua#L357-L358)）。宝球在地面时是接近激活的科技台（`celestial_station`），升级后提供更高一档月岩科技。
- 优先使用：查"月岩科技在哪做／差一档"看"原型机与科技树"；查"宝球从哪来"看"获得路径"；接"拿到宝球"类世界进度看"世界进度标签"。
- 重要副作用：生成即置 `CELESTIAL_ORB_FOUND` 世界标签（[L276](../../../raw/current/scripts/prefabs/moonrockseed.lua#L276)）；作为建造材料被月亮虹吸器建造消耗（[recipes.lua L1543](../../../raw/current/scripts/recipes.lua#L1543)）。
- 修改边界：月岩壳（`rock_moon_shell`）、月亮陨石雨调度、月亮虹吸器本体只写到获得／消费所需；月石祭坛（`moon_altar`）是同树位的另一座 CELESTIAL 科技台，本页不展开。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moonrockseed` | `fn()`：Transform＋AnimState＋SoundEmitter＋Light＋Network → `MakeInventoryPhysics` → bank/build `moonrock_seed` 播 `idle` → 标签 `irreplaceable`／`nonpotatable`／`celestial_station` → `net_event moonrockseed._fx`、Light（falloff 1.15／intensity 0.7／色 (150,180,200)/255／半径 0／关）、非专服监听 `_fx` → SetPristine → 非 master 返回 → master 置世界标签并挂组件。 | item 兼科技台：`inventoryitem` `nobounce`＋`SetSinks(true)`；`prototyper` 接 onturnon/onturnoff/onactivate、树 `MOONORB_LOW`；另生成 `moonrockseed_icon` 子实体随宝球／容器主人；`DoUpgrade`/`OnSave`/`OnLoad` 维护 `_upgraded`。[工厂 L239-L321](../../../raw/current/scripts/prefabs/moonrockseed.lua#L239-L321)、[组件 L292-L305](../../../raw/current/scripts/prefabs/moonrockseed.lua#L292-L305)、[图标 L307-L308](../../../raw/current/scripts/prefabs/moonrockseed.lua#L307-L308) |
| `moonrockseed_icon` | `iconfn()`：Transform＋MiniMapEntity＋Network → 图标 `moonrockseed.png`、优先级 11、`SetCanUseCache(false)`、`SetDrawOverFogOfWar(true)` → 标签 `CLASSIFIED` → 非 master 返回 → master 零秒任务生成 `globalmapicon` 追踪自身、`persists = false`。 | 非持久地图代理；宝球 `OnRemoveEntity` 时移除。[iconfn L329-L355](../../../raw/current/scripts/prefabs/moonrockseed.lua#L329-L355)、[icon_init L323-L327](../../../raw/current/scripts/prefabs/moonrockseed.lua#L323-L327)、[清理 L214-L218](../../../raw/current/scripts/prefabs/moonrockseed.lua#L214-L218) |

## 灯光、接近与合成表现

- **接近开关**：prototyper 的 onturnon 播 `proximity_pre`→`proximity_loop`、非持有时开 idle 环境音 `celestial_orb/idle_LP`、灯光渐亮到目标 0.15（升级态同时 Enable 灯）；onturnoff 反向：地面播 `proximity_pst`→`idle` 并排 6/13/18 帧三次落地音，持有时直接播 `idle` 并瞬间灭灯（[onturnon L102-L113](../../../raw/current/scripts/prefabs/moonrockseed.lua#L102-L113)、[onturnoff L115-L129](../../../raw/current/scripts/prefabs/moonrockseed.lua#L115-L129)、[落点音 L96-L100](../../../raw/current/scripts/prefabs/moonrockseed.lua#L96-L100)）。灯光渐变是每帧 ±0.04/0.02 向目标靠拢的任务（[updatelight/fadelight L25-L53](../../../raw/current/scripts/prefabs/moonrockseed.lua#L25-L53)）。
- **升级半径**：灯半径按 `UPGRADED_LIGHT_RADIUS`（2.5）乘当前亮度比例；instant 分支直接置满（[L23](../../../raw/current/scripts/prefabs/moonrockseed.lua#L23)、[L28](../../../raw/current/scripts/prefabs/moonrockseed.lua#L28)、[L45](../../../raw/current/scripts/prefabs/moonrockseed.lua#L45)）。
- **合成特效**：onactivate 播 `active` 音、闪烁（AddColour 渐隐任务）并推 `moonrockseed._fx`；非专服监听该事件生成本地非联网 FX（bank `moonrock_seed` 播 `use`、FinalOffset 3、`Transform:SetFromProxy(inst.GUID)` 定位、animover 自删）（[onactivate L131-L135](../../../raw/current/scripts/prefabs/moonrockseed.lua#L131-L135)、[OnFX L182-L203](../../../raw/current/scripts/prefabs/moonrockseed.lua#L182-L203)）。
- **随身状态**：`tostore` 把图标父挂到容器"最高所有者"（`GetGrandOwner`），放口袋／掉出时切换追踪对象（[storeincontainer/tostore L137-L165](../../../raw/current/scripts/prefabs/moonrockseed.lua#L137-L165)、[topocket/toground L167-L180](../../../raw/current/scripts/prefabs/moonrockseed.lua#L167-L180)）；掉落回调再关灯（[ondropped L220-L222](../../../raw/current/scripts/prefabs/moonrockseed.lua#L220-L222)）。

## 原型机与科技树

- 初始树 `TUNING.PROTOTYPER_TREES.MOONORB_LOW`＝`CELESTIAL 1`，升级树 `MOONORB_UPGRADED`＝`CELESTIAL 3`（[tuning.lua L1298-L1304](../../../raw/current/scripts/tuning.lua#L1298-L1304)；接线 [L303](../../../raw/current/scripts/prefabs/moonrockseed.lua#L303)、[DoUpgrade L224-L227](../../../raw/current/scripts/prefabs/moonrockseed.lua#L224-L227)）。宝球同时在配方筛选器里登记为 CELESTIAL 类科技台（[recipes.lua L23](../../../raw/current/scripts/recipes.lua#L23)）。
- **CELESTIAL 1 可做**：月岩雕像（[L832](../../../raw/current/scripts/recipes.lua#L832)）、传送门用具（`multiplayer_portal_moonrock_constr_plans`，[L833](../../../raw/current/scripts/recipes.lua#L833)）、月亮蘑菇帽（[L834](../../../raw/current/scripts/recipes.lua#L834)）、沐浴球（[L835](../../../raw/current/scripts/recipes.lua#L835)）。
- **CELESTIAL 3 可做**（升级后）：月光玻璃斧（[L838](../../../raw/current/scripts/recipes.lua#L838)）、玻璃刀（[L839](../../../raw/current/scripts/recipes.lua#L839)）、辉煌铁匠铺套装（[L840](../../../raw/current/scripts/recipes.lua#L840)）、月光玻璃锯片（[L841](../../../raw/current/scripts/recipes.lua#L841)）、月球环形山／变异真菌地皮（[L842-L843](../../../raw/current/scripts/recipes.lua#L842-L843)）、月蛾／"月亮"雕塑草图（[L844-L845](../../../raw/current/scripts/recipes.lua#L844-L845)）；沃尔特"月亮弹" `slingshotammo_moonglass` 带 `station_tag="celestial_station"`（[L227](../../../raw/current/scripts/recipes.lua#L227)）。
- **升级来源**：采空天体英雄尸体（`alterguardian_phase3dead`，MINE）时 `SpawnPrefab("moonrockseed")` 后立即 `DoUpgrade()`（[alterguardian_phase3dead.lua L218-L220](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L218-L220)）；`_upgraded` 经 OnSave/OnLoad 持久（[L229-L237](../../../raw/current/scripts/prefabs/moonrockseed.lua#L229-L237)）。月石祭坛满建态是另一座 CELESTIAL 3 台（`MOON_ALTAR_FULL`，[tuning.lua L1306-L1308](../../../raw/current/scripts/tuning.lua#L1306-L1308)），二者树值相同、可互相替代。

## 获得路径

- **月岩壳采出（常规）**：月陨石雨落下的 `rock_moon_shell`（带 `meteor_protection` 标签的月亮岩壳，[rocks.lua L407-L423](../../../raw/current/scripts/prefabs/rocks.lua#L407-L423)）被采空时（MINE、`workfinished`）原地生成宝球并调用 `OnSpawned()` 播落地表现，壳本体 2 秒后风化（[OnRockMoonCapsuleWorkFinished L391-L405](../../../raw/current/scripts/prefabs/rocks.lua#L391-L405)）。矿石战利品在最后一击结算（`workleft <= 0` 时 `DropLoot`，[rocks.lua L168-L181](../../../raw/current/scripts/prefabs/rocks.lua#L168-L181)）：掉落表为岩石／燧石＋月岩 3 件必得＋月岩 1 件基础概率 0.3——该 0.3 是战利品表基础值，有幸运玩家时按通用幸运修正提升（[rocks.lua L121-L129](../../../raw/current/scripts/prefabs/rocks.lua#L121-L129)、[lootdropper.lua L173-L183](../../../raw/current/scripts/components/lootdropper.lua#L173-L183)、[L213-L223](../../../raw/current/scripts/components/lootdropper.lua#L213-L223)）。
- 壳的来源分两条路径，都要等符合条件的流星落地：
  - **开波掷率**：陨石雨开始时（`StartShower`）按世界组件的额外几率掷 `should_have_rock_moon_shell`，掷中后该波内第一颗落在有效地面的流星直接按壳尺寸落地（[meteorshower.lua L217-L220](../../../raw/current/scripts/components/meteorshower.lua#L217-L220)、落地转壳 [L171-L174](../../../raw/current/scripts/components/meteorshower.lua#L171-L174)、[shadowmeteor.lua L280-L286](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L280-L286)）。
  - **落地累计**：世界组件对每颗落地结算的 `rock_moon` 流星累加 `MOONROCKSHELL_CHANCE`（0.35），命中概率＝累计值＋额外几率；**累计值＋额外几率 ≥ 1**（组合值比较，[worldmeteorshower.lua L27-L29](../../../raw/current/scripts/components/worldmeteorshower.lua#L27-L29)——额外几率足够高时，如 0.35＋0.7，首颗 rock_moon 候选即必转，不必等累计满 1）或 `cycles >= 60`（HUD 第 61 天起，[uiclock.lua L153](../../../raw/current/scripts/widgets/uiclock.lua#L153)）后必出——仍须等一颗符合条件的 `rock_moon` 流星落地才结算；命中后累计值锁 1，本局不再出第二枚壳（[worldmeteorshower.lua L14-L39](../../../raw/current/scripts/components/worldmeteorshower.lua#L14-L39)、[tuning.lua L3166](../../../raw/current/scripts/tuning.lua#L3166)）。
  - 额外几率只在祭坛建成分支登记：二件式的 `moon_altar_astral`（基座＋ward，二段建成）与三件式 `moon_altar`／`moon_altar_cosmic`（基座＋seed＋idol，三段建成）各登记 +0.35，一段基座与三件式的中间二段态不登记（[moon_altar.lua L164-L219](../../../raw/current/scripts/prefabs/moon_altar.lua#L164-L219)）；珍珠好感度按等级比例（0–1）登记（[hermitcrab.lua L1403-L1409](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1403-L1409)）。
- **尸体采出（带升级档）**：见上文"升级来源"；尸体重建/重生分支同样在生成前置 `CELESTIAL_ORB_FOUND`（[alterguardian_phase3dead.lua L165](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L165)）。
- 除上述两点外，宝球无配方、无世界生成直接放置（检索范围：全 scripts `moonrockseed`；其余命中仅为 prefablist／图鉴／皮肤键等注册数据）。

## 主要消费与世界进度标签

- **建造材料**：月亮虹吸器二阶建造图 `moon_device_construction2` 消耗 `moonrockseed` 1（约束静电 1＋注能月亮碎片 20＋宝球 1，[recipes.lua L1543](../../../raw/current/scripts/recipes.lua#L1543)）；建造完成即置 `CELESTIAL_ORB_FOUND`（[moon_device.lua L444-L445](../../../raw/current/scripts/prefabs/moon_device.lua#L444-L445)）。
- **世界进度标签**：`CELESTIAL_ORB_FOUND` 由 `WORLDSTATETAGS.DeclareTag` 声明（[mainfunctions.lua L2407](../../../raw/current/scripts/mainfunctions.lua#L2407)），宝球生成、天体英雄一二三阶段与尸体生成、虹吸器建造都会置位（[moonrockseed.lua L276](../../../raw/current/scripts/prefabs/moonrockseed.lua#L276)、[alterguardian_phase1.lua L503](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L503)、[alterguardian_phase2.lua L362](../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L362)、[alterguardian_phase3.lua L405](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L405)、[alterguardian_phase3dead.lua L165](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L165)、[L253](../../../raw/current/scripts/prefabs/alterguardian_phase3dead.lua#L253)）；消费端是世界进度过滤 UI（[strings.lua L12854](../../../raw/current/scripts/strings.lua#L12854) 等）。

## 常见陷阱与限制

- **边界：两个标签都按消费端生效，不构成统一防删**：`nonpotatable` 在本 build 的可执行读取只有 `teleportato_base` 容器的入格测试（[containers.lua L1133-L1135](../../../raw/current/scripts/containers.lua#L1133-L1135)），烧毁方法 `BurnNonpotatableInContainer` 在本版无调用方（[inventory.lua L1968-L1978](../../../raw/current/scripts/components/inventory.lua#L1968-L1978)）——宝球通常不进锅是因为它不是烹饪原料（锅按原料规则接纳，不经该标签），不是"nonpotatable 拦锅"。`irreplaceable` 由各使用方分别检查（多数生物不偷不拾、打包容器拒绝、落水豁免等），不阻止建造图扣料——宝球被月亮虹吸器建造计划消耗（[recipes.lua L1543](../../../raw/current/scripts/recipes.lua#L1543)）就是现成反例（标签 [L254-L256](../../../raw/current/scripts/prefabs/moonrockseed.lua#L254-L256)）。
- **边界：接近点亮的是 prototyper 交互，不是'宝球被用时才亮'**：`onturnon/off` 由 prototyper 的玩家接近逻辑驱动，亮起与可否合成是同一状态；`onactivate` 才是"做出一件产品"的表现（[L299-L303](../../../raw/current/scripts/prefabs/moonrockseed.lua#L299-L303)）。
- **边界：升级态外观差在灯与配方，不在动画**：`DoUpgrade` 只改 prototyper 树与 `_upgraded`（影响 onturnon 是否开灯、半径放大），换图标/动画的升级表现不存在；判断宝球是否已升级只能从科技档与灯光行为推断，存档字段 `data._upgraded` 不暴露给标签（[L224-L237](../../../raw/current/scripts/prefabs/moonrockseed.lua#L224-L237)）。
- **边界：图标链是两级代理**：宝球自身无 MiniMapEntity；`moonrockseed_icon`（CLASSIFIED、不入档）持有 MiniMap 图标，再由 `globalmapicon` 追踪——直接对宝球 `AddComponent("mapicon")` 类想法与原版实现不同（[L307-L308](../../../raw/current/scripts/prefabs/moonrockseed.lua#L307-L308)、[L323-L355](../../../raw/current/scripts/prefabs/moonrockseed.lua#L323-L355)）。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/moonrockseed.lua` 全文（358 行：双注册、灯渐变、prototyper 接线、图标链、升级存读档）；rocks.lua 壳采出与掉落表（末次采掘结算）；worldmeteorshower／meteorshower／shadowmeteor 的开波掷率、落地累计与转壳链；moon_altar 建成分支与 hermitcrab 的几率修正登记；lootdropper 幸运修正；`irreplaceable`／`nonpotatable` 的消费端检索；phase3dead 尸体采出与 DoUpgrade；recipes 科技档清单与虹吸器建造材料；mainfunctions 标签声明与各置位点；uiclock 天数编号；po 名称键。未核验：陨石雨完整调度（间隔、等级表）、`globalmapicon` 组件内部、月石祭坛其余机制、虹吸器建造流程。
- 名称核验：`MOONROCKSEED`＝天体宝球（msgctxt 精确命中）；派发工作名"月石种"与实显不符，已进 aliases。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/moonrockidol|月岩雕像]]、[[reference/prefabs/mooneye|月眼]]、[[reference/prefabs/moonrockcrater|带孔月岩]]、[[reference/prefabs/moonrocknugget|月岩]]、[[index/reference/prefabs/moon-island-index|月岛主题索引]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
