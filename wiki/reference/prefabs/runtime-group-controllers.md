---
title: "环形编队与战斗队长（formationleader、teamleader）"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "查球状光虫环形编队与洞穴蝙蝠、企鸥战斗队的非联网队长如何生成、分配阵位或命令以及解散。"
aliases: [formationleader, teamleader, 环形编队队长, 团队首领, 战斗队长, 围绕玩家飞行, 生物围攻轮次, 队长实体解散]
tags: [prefab, ai, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/formationleader.lua, prefabs/teamleader.lua, prefabs/lightflier.lua, prefabs/bat.lua, prefabs/penguin.lua, components/formationleader.lua, components/formationfollower.lua, components/teamleader.lua, components/teamattacker.lua, entityscript.lua, mainfunctions.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 环形编队与战斗队长（formationleader、teamleader）

## 快速判断

- **职责与适用**：两种队长都是原版主模拟宿主创建的非联网 `Transform` 实体。`formationleader` 给球状光虫写环形阵位，团队首领 `teamleader` 给洞穴蝙蝠或企鸥的战斗队写阵位与攻击命令。[编队工厂](../../../raw/current/scripts/prefabs/formationleader.lua#L1-L18) [战斗队工厂](../../../raw/current/scripts/prefabs/teamleader.lua#L1-L13) [编队坐标](../../../raw/current/scripts/components/formationleader.lua#L199-L211) [战斗队更新](../../../raw/current/scripts/components/teamleader.lua#L331-L358)
- **优先使用**：调球状光虫绕行查下方编队创建与跟随，调敌方轮攻查战斗队的宿主配置与 [[reference/components/teamleader#一轮派遣如何推进|组件派令]]。
- **重要副作用**：队员退出会按各自组件链解除成员引用、撤监听和丢战斗目标。球状光虫队长另通过解散回调清空目标玩家的 `_lightflier_formation`。[编队退出](../../../raw/current/scripts/components/formationleader.lua#L177-L195) [玩家反向引用](../../../raw/current/scripts/prefabs/lightflier.lua#L192-L207) [战斗队退出](../../../raw/current/scripts/components/teamleader.lua#L177-L190)
- **修改边界**：目标与队员关系保存在 Lua 引用中。两种原版队长工厂都只装 `Transform`、类型标签与同名组件，移动、战斗和退出的消费者见下文。[编队工厂](../../../raw/current/scripts/prefabs/formationleader.lua#L1-L15) [战斗队工厂](../../../raw/current/scripts/prefabs/teamleader.lua#L1-L10)

## 注册与构造

| 注册名 | 工厂与接入 | 所有权与保存 |
|---|---|---|
| `formationleader` | `fn` 创建 `Transform`，加 `NOCLICK`、`NOBLOCK`、`formationleader` 和同名组件。球状光虫主模拟 `MakeFormation` 生成。 | 工厂设 `persists = false`。宿主将中心放在首成员位置，由 `SetUp` 设置目标和首成员，并把队长写入目标玩家私有字段。[注册与工厂](../../../raw/current/scripts/prefabs/formationleader.lua#L1-L18) [主模拟分界](../../../raw/current/scripts/prefabs/lightflier.lua#L452-L454) [宿主创建](../../../raw/current/scripts/prefabs/lightflier.lua#L198-L217) |
| `teamleader` | `fn` 创建 `Transform`，装同名组件并加 `teamleader`。蝙蝠和企鸥的主模拟建队各有配置。 | 工厂沿用实体默认 `persists = true`，威胁和队员是组件引用。队长可满足世界保存根实体的筛选，队列恢复边界见下文。[注册与工厂](../../../raw/current/scripts/prefabs/teamleader.lua#L1-L13) [默认值](../../../raw/current/scripts/entityscript.lua#L218-L239) [存档筛选](../../../raw/current/scripts/mainfunctions.lua#L1113-L1135) [蝙蝠创建](../../../raw/current/scripts/prefabs/bat.lua#L46-L49) [企鸥创建](../../../raw/current/scripts/prefabs/penguin.lua#L83-L98) |

`STRINGS.NAMES.TEAMLEADER` 的简中译名是“团队首领”，实体按注册名取默认名称。`formationleader` 采用职责描述。[实体默认名称](../../../raw/current/scripts/entityscript.lua#L840-L844) [团队首领译名](../../../raw/current/scripts/languages/chinese_s.po#L353070-L353072)

## 编队创建、跟随与退出

- **生成**：`lightflier` 的 `FindTarget` 在受击警戒期提前返回。先由 `formationfollower` 搜同型编队，找到未满队伍并调用尝试入队即返回。只有这一路未返回成功才找非鬼魂、物品栏有球状光虫且未登记队长的玩家。新队由 `MakeFormation` 接首成员、设置最大人数 `3`、半径 `4.1`、角速度参数 `.9`，并每秒核查宿主。[找队与建队](../../../raw/current/scripts/prefabs/lightflier.lua#L198-L239) [玩家条件](../../../raw/current/scripts/prefabs/lightflier.lua#L35-L44) [物品栏条件](../../../raw/current/scripts/prefabs/lightflier.lua#L71-L82) [参数](../../../raw/current/scripts/prefabs/lightflier.lua#L18-L26) [找队返回条件](../../../raw/current/scripts/components/formationfollower.lua#L59-L68)
- **写入与读取**：`LeaderOnUpdate` 用 `Transform:SetPosition` 在世界坐标中追踪目标玩家。`formationleader` 从自身位置写各成员的 `formationpos`，`formationfollower` 再把它交给球状光虫安装的 `FollowerOnUpdate`，由后者驱动朝向与移动。队长与目标、成员间使用组件字段与玩家字段。[中心追踪](../../../raw/current/scripts/prefabs/lightflier.lua#L46-L67) [成员登记](../../../raw/current/scripts/components/formationleader.lua#L155-L173) [坐标写入](../../../raw/current/scripts/components/formationleader.lua#L199-L211) [成员接线](../../../raw/current/scripts/prefabs/lightflier.lua#L511-L518) [读取](../../../raw/current/scripts/components/formationfollower.lua#L93-L99) [移动](../../../raw/current/scripts/prefabs/lightflier.lua#L126-L136)
- **移除**：中心距玩家超过 `16`、周期核查发现玩家无效或不再持有球状光虫、参队光虫触发受击或传送，以及组件发现空队或目标引用失效，均有通向 `DisbandFormation` 的路径。它先回调清理玩家字段，再逐一让成员退出并移除队长。[距离门禁](../../../raw/current/scripts/prefabs/lightflier.lua#L18-L26) [距离及持有核查](../../../raw/current/scripts/prefabs/lightflier.lua#L46-L81) [受击与传送](../../../raw/current/scripts/prefabs/lightflier.lua#L287-L309) [组件更新](../../../raw/current/scripts/components/formationleader.lua#L239-L253) [解散实现](../../../raw/current/scripts/components/formationleader.lua#L121-L136) [清理玩家字段](../../../raw/current/scripts/prefabs/lightflier.lua#L192-L195)

## 战斗队创建、命令与退出

- **生成**：蝙蝠由主模拟的重选、受击或新战斗目标入口尝试建队。未参队且未触发惊慌、电围栏避险或着火时，先搜索同型队，找队未成功才生成队长、`SetUp` 威胁与首成员并广播招募。普通和永冻企鸥各走自己的索敌过滤，也可由受击入口建队。企鸥在同一 `teamleader` 工厂产物上改最少队员数为 `0`，建队时一次抽取供各轮使用的派遣人数 `6–8`，把 `attackinterval` 设为 `2` 秒、`maxchasetime` 设为 `10` 秒。[蝙蝠主模拟分界](../../../raw/current/scripts/prefabs/bat.lua#L247-L251) [蝙蝠入口](../../../raw/current/scripts/prefabs/bat.lua#L39-L74) [受击和新目标](../../../raw/current/scripts/prefabs/bat.lua#L81-L109) [普通企鸥主模拟分界](../../../raw/current/scripts/prefabs/penguin.lua#L242-L245) [永冻型主模拟分界](../../../raw/current/scripts/prefabs/penguin.lua#L379-L382) [企鸥配置](../../../raw/current/scripts/prefabs/penguin.lua#L83-L98) [企鸥索敌和受击](../../../raw/current/scripts/prefabs/penguin.lua#L100-L173)
- **写入与读取**：`teamleader` 将成员存入 `team`，队员的 `teamattacker` 记录 `teamleader` 与 `inteam`。队长取队员位置的均值作为中心，在有威胁且人数达标时写阵位，条件满足后发 `WARN`，再延迟 0.5 秒将当时仍警戒的队员改为 `ATTACK`。成员消费阵位或将威胁交给 `combat:SuggestTarget`，具体攻击仍由该成员的战斗行为执行。[登记](../../../raw/current/scripts/components/teamleader.lua#L139-L160) [人数和中心](../../../raw/current/scripts/components/teamleader.lua#L194-L209) [阵位写入](../../../raw/current/scripts/components/teamleader.lua#L212-L224) [发令](../../../raw/current/scripts/components/teamleader.lua#L331-L358) [成员消费](../../../raw/current/scripts/components/teamattacker.lua#L90-L114)
- **移除**：威胁的 `death`／`onremove`、失去威胁、空队和追击超时均能触发 `DisbandTeam`。解散先逐一退出成员，后移除队长。[威胁监听](../../../raw/current/scripts/components/teamleader.lua#L280-L296) [追击和更新](../../../raw/current/scripts/components/teamleader.lua#L316-L358) [解散](../../../raw/current/scripts/components/teamleader.lua#L118-L124)

## 关联机制导航

| 对象 | 原版接入 | Wiki 与证据 |
|---|---|---|
| 组件 `formationleader`／`formationfollower` | 主模拟原版的圆周阵位、多队分层、容量与退出接口。成员仍负责移动。 | [[reference/components/formationleader#圆周位置与多圈分层]] · [[reference/components/formationfollower#关键接口]] · [宿主回调配置](../../../raw/current/scripts/prefabs/lightflier.lua#L511-L518) |
| 组件 `teamleader`／`teamattacker` | 主模拟队长管招募、威胁及轮攻，成员消费命令。 | [[reference/components/teamleader#一轮派遣如何推进]] · [[reference/components/teamattacker#典型接入]] · [成员派令消费](../../../raw/current/scripts/components/teamattacker.lua#L90-L114) |
| 生成宿主 `lightflier`／`bat`／`penguin`／`mutated_penguin` | 球状光虫设置编队、蝙蝠和企鸥设置战斗队。实际行为入口和物种差异见宿主页。 | [[reference/prefabs/mosquito-lightflier]] · [[reference/prefabs/bat]] · [[reference/prefabs/penguin]] |

## 常见陷阱与限制

- 找队的 `true` 表示找到未满队并调用招募，调用点会据此跳过建队。招募函数另验成员资格。解散时也应让组件先走成员退出，直接移除队长仅走实体通用清理。[编队找队](../../../raw/current/scripts/components/formationfollower.lua#L59-L68) [编队核验及解散](../../../raw/current/scripts/components/formationleader.lua#L110-L136) [战斗找队](../../../raw/current/scripts/components/teamattacker.lua#L37-L46) [战斗队资格及解散](../../../raw/current/scripts/components/teamleader.lua#L108-L124) [实体通用移除](../../../raw/current/scripts/entityscript.lua#L1738-L1759)
- `teamleader` 工厂可以沿用世界根实体保存，组件无队伍存读档回调。裸队长组件初始化为无威胁、空队，更新时会请求解散。续存队伍要另有恢复机制。[空队初值](../../../raw/current/scripts/components/teamleader.lua#L15-L36) [保存回调协议](../../../raw/current/scripts/entityscript.lua#L1936-L1962) [解散门禁](../../../raw/current/scripts/components/teamleader.lua#L331-L358)

## 验证记录

- 2026-11-29，`steam-buildid:26797476`。核验两个字面注册、宿主建队门禁与接线、Lua 引用和命令消费者、显式解散、世界保存筛选与队伍状态边界。`formationleader` 的简中 `STRINGS.NAMES`、`SKIN_NAMES` 精确键无命中。
- 未运行游戏。未实测多队并存、读档寿命、直接删除和回调重入。玩家通用跟随输入和控制不在本页核验范围内。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
