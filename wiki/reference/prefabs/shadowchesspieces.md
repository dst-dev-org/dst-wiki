---
title: "暗影棋子（暗影主教、暗影骑士、暗影战车）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "对照三型暗影棋子的雕像、陶轮棋子与腐化生成入口，查异型死亡的晋阶门禁、各级属性和三级暗影心房掉落。"
aliases: [shadowchesspieces, shadow_bishop, shadow_knight, shadow_rook, 暗影棋子, 影子棋子, 暗影主教, 暗影骑士, 暗影战车, 暗影棋子召唤, 暗影棋子升级, 暗影棋子掉落]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowchesspieces.lua, prefabs/sculptures.lua, prefabs/chesspieces.lua, prefabs/sculptingtable.lua, prefabs/clockwork_common.lua, prefabs/bishop.lua, prefabs/knight.lua, prefabs/rook.lua, components/corruption.lua, components/health.lua, components/combat.lua, components/lootdropper.lua, components/epicscare.lua, components/dynamicmusic.lua, stategraphs/SGshadow_chesspieces.lua, stategraphs/SGshadow_bishop.lua, stategraphs/SGshadow_knight.lua, stategraphs/SGshadow_rook.lua, entityscript.lua, entityreplica.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影棋子（暗影主教、暗影骑士、暗影战车）

## 快速判断

- 三型均为从一级生成的敌对生物。主教有记录位置时传送，进入循环便以自身为中心持续判伤。骑士分长短挥击，战车尝试传送并执行单次范围攻击。三型的执行和收招时点见[[reference/stategraphs/SGshadow_bishop#三型攻击|状态图对照]]，冷却期的站位差异见[[reference/mechanisms/ai/shadow_bishopbrain|行为树对照]]。 [构造初值与装图](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L424-L434) · [主教传送与循环](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L78-L99) · [战车传送与攻击](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L52-L69)
- 查怎么召唤，先分修好的大理石棋体、陶轮成品、受腐化发条活体三条链。它们都能按原形选出对应暗影棋子，外部生成链随后令新棋子进入 `taunt`。 [棋体](../../../raw/current/scripts/prefabs/sculptures.lua#L182-L197) · [陶轮成品](../../../raw/current/scripts/prefabs/chesspieces.lua#L176-L194) · [发条替换](../../../raw/current/scripts/prefabs/clockwork_common.lua#L203-L224)
- 附近异型棋子到达死亡结算帧后广播通知，符合门禁的存活棋子登记晋阶来源，变身结算帧才应用等级并重新设满生命。三级死亡清单含暗影心房、暗夜剑和暗夜甲。 [结算与广播](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L301-L316) · [登记](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L149-L167) · [升阶帧](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L193-L200) · [掉落配置](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L47-L67)
- 世界实体的物理、动画和音乐标记在公共端建立。等级、战斗、掉落和状态图由主模拟管理。 [构造分界](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L341-L385) · [主模拟](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L387-L434)

## 注册与构造

| 注册名／简中名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `shadow_bishop`／暗影主教 | `bishopfn` → `commonfn("shadow_bishop", true)` → 主模拟设置一级数值与 `bishoplevelup` | 六向，基础碰撞半径 0.3。 [工厂](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L498-L521) · [注册](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L554) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352050-L352052) |
| `shadow_knight`／暗影骑士 | `knightfn` → `commonfn("shadow_knight")` → 主模拟设置一级数值与 `knightlevelup` | 常态四向，基础碰撞半径 0.25。 [工厂](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L469-L493) · [注册](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L553) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352070-L352072) |
| `shadow_rook`／暗影战车 | `rookfn` → `commonfn("shadow_rook")` → 主模拟设置一级数值与 `rooklevelup` | 四向，基础碰撞半径 1.6。 [工厂](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L439-L464) · [注册](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L552) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352080-L352082) |

共用 `MakeCharacterPhysics` 后重设至 `COLLISION.SANITY` 组，仅保留 `WORLD` 碰撞。常设标签包括 `monster`、`hostile`、`notraptrigger`、`shadowchesspiece`、`shadow_aligned`。按注册名设置 bank/build，设 `_music` 后 `SetPristine`，非主模拟只加 `musicdirty` 监听即返回。 [半径表](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L38-L43) · [物理、朝向与网络壳](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L341-L385)

### 场景生成

| 入口 | 实际生成条件与结果 |
|---|---|
| [[reference/prefabs/chess-sculpture-bodies|修好的大理石棋体]] | 满月或新月且实体醒着、已修好、工作余量高于覆盖阈值并无重生任务时开始摇晃。摇晃期间采掘（`ACTIONS.MINE`）触发 `Reanimate`，合格棋体收到 `shadowchessroar` 也可强制变形。进入变形流程后，两种形态都会解锁对应陶轮棋子并掉草图。新月或经咆哮强制时生成暗影型，并额外掉两件齿轮。满月且未强制时生成发条型。 [采掘动作](../../../raw/current/scripts/prefabs/sculptures.lua#L273-L279) · [摇晃与采掘](../../../raw/current/scripts/prefabs/sculptures.lua#L7-L12) · [月相门](../../../raw/current/scripts/prefabs/sculptures.lua#L44-L53) · [咆哮条件](../../../raw/current/scripts/prefabs/sculptures.lua#L138-L142) · [解锁与草图](../../../raw/current/scripts/prefabs/sculptures.lua#L164-L169) · [变形与额外齿轮](../../../raw/current/scripts/prefabs/sculptures.lua#L182-L192) |
| [[reference/prefabs/sculptingtable|陶轮]]做出的战车、骑士、主教棋子 | 大理石或石砖材质的三型成品可在地表满月或新月、实体醒着时挣扎，国王魔杖瞄准事件也可要求挣扎。成品用锤子敲一次（`ACTIONS.HAMMER`，工作量为 1）触发完成回调。变形结算排除月亮碎片材质，且须有挣扎任务 `_task` 或 `forcebreak`。新月或 `forcebreak == "shadow"` 走暗影注册。成功变形会向 12 单位内带 `chess_moonevent` 且已有 `_task` 的对象传递强制破碎标记，原有 `"shadow"` 标记保留。若 `shadowchessroar` 打到陶轮，台端仅放落合格成品并清台。放落的成品随后可独立接收咆哮，写入 `forcebreak = "shadow"` 并启动延迟自毁。台端与成品的咆哮监听在洞穴也可用。 [变形类型](../../../raw/current/scripts/prefabs/chesspieces.lua#L5-L10) · [半径与材质](../../../raw/current/scripts/prefabs/chesspieces.lua#L73-L82) · [锤击动作](../../../raw/current/scripts/prefabs/chesspieces.lua#L341-L344) · [挣扎与自毁](../../../raw/current/scripts/prefabs/chesspieces.lua#L111-L162) · [生成与连锁](../../../raw/current/scripts/prefabs/chesspieces.lua#L173-L206) · [成品咆哮](../../../raw/current/scripts/prefabs/chesspieces.lua#L225-L227) · [成品监听](../../../raw/current/scripts/prefabs/chesspieces.lua#L356-L367) · [陶轮放落](../../../raw/current/scripts/prefabs/sculptingtable.lua#L254-L264) · [清台](../../../raw/current/scripts/prefabs/sculptingtable.lua#L87-L102) · [陶轮监听](../../../raw/current/scripts/prefabs/sculptingtable.lua#L353-L360) · [瞄准事件](../../../raw/current/scripts/components/corruption.lua#L97-L115) |
| [[reference/prefabs/clockworks|发条活体]]受国王魔杖腐化 | `CorruptEnt` 的 `chess` 分支推 `ms_becomeshadowchess`。三种发条工厂的监听按 `rook`、`bishop` 标签选择对应暗影型，兜底为骑士。新实体继承位置和朝向，尝试接原目标，原目标为空才查最近活玩家，所取目标须在 20 单位内。随后直接移除原实体。作用于 `chess_moonevent` 对象时走更早的 `shadowchessroar` 分支。 [派发顺序](../../../raw/current/scripts/components/corruption.lua#L153-L164) · [替换](../../../raw/current/scripts/prefabs/clockwork_common.lua#L203-L224) · [骑士监听](../../../raw/current/scripts/prefabs/knight.lua#L157-L163) · [主教监听](../../../raw/current/scripts/prefabs/bishop.lua#L277-L286) · [战车监听](../../../raw/current/scripts/prefabs/rook.lua#L226-L235) |

## 关联机制导航

| 类型／对象 | 三型共用关系及生效条件 | 入口及证据 |
|---|---|---|
| `health`、`combat` | 主模拟启用 `nofadeout` 并挂待晋阶的生命重定向。周期选敌间隔参数为 3 秒，受击时尝试把攻击者设为目标并给至多一名合格同族分享。 | [[reference/components/health#关键接口]] · [[reference/components/combat#关键接口]] · [选敌与分享](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L78-L109) · [接线](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L391-L396) · [分享门禁](../../../raw/current/scripts/components/combat.lua#L188-L216) |
| `locomotor`、`drownable` | 主模拟在安装 SG 前添加移动组件，禁触蛛网 creep 并设置路径忽略 creep。 `drownable` 接到图中的落水流程。 | [[reference/components/locomotor#移动与动作边界]] · [[reference/components/drownable#关键流程]] · [移动](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L387-L389) · [落水挂载](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L410) · [[reference/stategraphs/SGshadow_bishop#共用状态与事件]] |
| `explosiveresist`、`sanityaura`、`epicscare` | 主模拟挂爆炸抗性、负 `SANITYAURA_LARGE` 理智光环及范围 10 的恐吓组件。带 `epic` 时，共用吼叫时点请求恐吓，事件持续参数为 5 秒。 | [[reference/components/explosiveresist#关键接口]] · [[reference/components/sanityaura#关键接口]] · [[reference/components/epicscare#关键接口]] · [挂载](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L398-L408) · [范围调值](../../../raw/current/scripts/tuning.lua#L1581) · [触发门](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L89-L95) · [实际筛选与事件](../../../raw/current/scripts/components/epicscare.lua#L18-L28) |
| `lootdropper` | 主模拟挂共享概率表与按等级重算的固定清单，死亡结算帧调用。 | [[reference/components/lootdropper#关键接口]] · [接线](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L400-L402) · [本页死亡掉落](#死亡掉落) |
| Replica／网络 | `combat`、`health` 走组件 Replica。`_music` 为独立 `net_bool`，二级起打开，死亡事件关掉。非专服侧每秒检查本地玩家是否在 30 单位内并发 `triggeredevent`，当地动态音乐消费 `shadowchess` 曲目。 | [Replica 名单](../../../raw/current/scripts/entityreplica.lua#L5-L15) · [客户端装载](../../../raw/current/scripts/entityreplica.lua#L74-L84) · [音乐逻辑](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L113-L144) · [联网分界](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L377-L384) · [升阶开乐](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L198-L214) · [死亡关闭](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L412-L414) · [曲目](../../../raw/current/scripts/components/dynamicmusic.lua#L101-L104) · [本地消费](../../../raw/current/scripts/components/dynamicmusic.lua#L673-L692) |
| SG／Brain | 主模拟以 `"SG"..name` 加载三图，按 `name` 查表安装三个 Brain。 | [[reference/stategraphs/SGshadow_bishop|暗影棋子状态图]] · [[reference/mechanisms/ai/shadow_bishopbrain|暗影棋子行为树]] · [加载表](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L31-L36) · [安装](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L433-L434) |
| 关联 Prefab／资源 | 各型声明本体动画与 `_upg_build.zip`。主教攻击状态生成[[reference/prefabs/shadow_bishop_fx|主教羽群]]，缩放与着色从本体复制。共享掉落依赖见下节。 | [资源声明](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L1-L28) · [羽群注册](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L555) · [实际生成](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L13-L17) |

### 晋阶与恢复

1. 死亡棋子到达[[reference/stategraphs/SGshadow_bishop#晋阶与死亡帧|本型死亡结算帧]]时，以它当时的位置为原点，向 25 单位内带 `shadowchesspiece` 标签的其他存活对象发 `levelup`，并传它自身为 `source`。击杀者无须是棋子。 [广播半径](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L74-L76) · [结算广播](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L301-L316)
2. 接收者须低于三级、来源是不同注册、来源等级严格大于已登记的来源数，且此前未登记过该注册。`levelupsource` 保存的是来源注册名并持续去重。接收方一级且名单为空时可接异型一级死亡。已有一条记录时，第二条必须来自另一个异型且至少二级，即使接收方还在等第一次变身。 [接收与待处理判断](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L149-L167)
3. `WantsToLevelUp()` 以 `level < #levelupsource + 1` 判断。待变身时，`Health:DoDelta` 若走到重定向检查且 `amount <= 0`、`ignore_absorb` 为 `nil` 或 `false`，就由该回调使 `DoDelta` 提前返回 `0`。直接调用 `Health:SetVal` 写值会绕过这条门。SG 在允许执行时进变身，在本型晋阶帧连续结清待处理等级，然后咆哮并尝试恐吓。通用 `LevelUp` 改缩放、碰撞半径、透明度、等级标签与最大生命，并由 `SetMaxHealth` 把当前生命重设为新上限。形态各自再改战斗参数及动画符号。 [回调挂载](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L391-L396) · [重定向与晋阶](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L162-L218) · [DoDelta 顺序](../../../raw/current/scripts/components/health.lua#L614-L630) · [直接写值](../../../raw/current/scripts/components/health.lua#L566-L581) · [重新设满](../../../raw/current/scripts/components/health.lua#L504-L507) · [SG 消费](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L181-L203)
4. `OnSave` 记录超过一级的等级及非空来源名单。`OnPreLoad` 先恢复名单，再调用 `LevelUp` 恢复已生效档位，随后引擎加载各组件的存档值，包括生命组件保存的当前生命。 [存读档](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L295-L313) · [加载先后](../../../raw/current/scripts/entityscript.lua#L1996-L2015) · [生命加载](../../../raw/current/scripts/components/health.lua#L164-L183)

| 棋型 | 一级／二级／三级基础属性 | 随等级写入的攻击参数 |
|---|---|---|
| 主教 | 生命 800／2500／7500，基础伤害 20／35／60，缩放 1／1.6／2.2，冷却 15／14／12 秒。 | 起手距离 4／6／8，范围伤害半径 `1.75 × 缩放`。 [配置](../../../raw/current/scripts/tuning.lua#L1608-L1620) · [升级写入](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L270-L275) |
| 骑士 | 生命 900／2700／8100，基础伤害 40／90／150，缩放 1／1.7／2.5，冷却 3／2.5／2 秒。 | 起手距离 `2.3 × 缩放`，命中距离字段 `4.5 × 缩放`。升级写入 `walkspeed = SPEED[level] / 缩放`，配置 `SPEED` 为 7／9／12。 [配置](../../../raw/current/scripts/tuning.lua#L1596-L1606) · [升级写入](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L244-L251) |
| 战车 | 生命 1000／4000／10000，基础伤害 45／100／165，缩放 1／1.2／1.6，冷却 6／5.5／5 秒。 | 起手距离 `8 × 缩放`，范围伤害半径 `3.35 × 缩放`。 [配置](../../../raw/current/scripts/tuning.lua#L1584-L1594) · [升级写入](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L221-L226) |

### 死亡掉落

死亡帧先广播晋阶。若死者仍 `persists`，先关持久化再用死亡帧位置调用 `DropLoot`。`GenerateLoot` 同时消费共享概率表和 `lootsetfn` 设置的固定清单。下表为默认正常掉表数，额外一件燃料使用基础权重 0.5，并经过掉落组件的幸运修正。 [死亡帧](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L301-L316) · [等级与共享表](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L47-L74) · [合并两表](../../../raw/current/scripts/components/lootdropper.lua#L186-L239) · [幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L183)

| 死亡等级 | 噩梦燃料基础结果 | 专属清单 |
|---|---|---|
| 一 | 1 件，另抽 1 件 | 无等级追加项 |
| 二 | 3–4 件，另抽 1 件 | 固定清单随机添 2–3 件噩梦燃料 |
| 三 | 4–5 件，另抽 1 件 | 在二级清单上加一件燃料、一件[[reference/prefabs/shadowhearts|暗影心房]]、一件暗夜甲（`armor_sanity`）、一把[[reference/prefabs/nightsword|暗夜剑]]。冬季盛宴时三级清单再添一件普通装饰。 [暗夜甲译名](../../../raw/current/scripts/languages/chinese_s.po#L341585-L341587) |

冬季盛宴还会执行 `DropLoot` 自带的普通怪物节日抽取分支，适用于三种原版实体的各级；它和三级清单的装饰分别结算。 [三级附加](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L55-L63) · [怪物标签](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L364) · [通用节日抽取](../../../raw/current/scripts/components/lootdropper.lua#L443-L462) · [节日调值与例外表](../../../raw/current/scripts/tuning.lua#L3608-L3659)

## 常见陷阱与限制

- 带挣扎任务的成品在满月可走发条型。成品自身收到 `shadowchessroar` 时写入强制暗影标记，`forcechessstruggle` 则改变挣扎检查。 [成品挣扎与取型](../../../raw/current/scripts/prefabs/chesspieces.lua#L145-L187) · [成品咆哮接收](../../../raw/current/scripts/prefabs/chesspieces.lua#L225-L227)
- 休眠后另起默认 30 秒移除任务，到期复查仍休眠且存活才直接 `Remove()`，唤醒取消。活动时的游荡计时见[[reference/mechanisms/ai/shadow_bishopbrain#游荡退场与休眠回收|行为树退场]]。 [睡醒回调](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L318-L336) · [时长](../../../raw/current/scripts/tuning.lua#L1582)

## 验证记录

- 源码审阅：2026-11-22，`steam-buildid:26474873`。核验三型注册、简中译名及端分界，追查场景生成、晋阶通知与结算、持久化、等级调值和实际掉表。2026-11-23 同版复核棋体变形的齿轮和草图结算。
- 未覆盖：自然棋体布景的生成率、材料模型、叠加模组修改后的属性与掉率。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
