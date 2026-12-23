---
title: "沃拓克斯的灵魂投射物（wortox_soul_spawn）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位死亡、陷阱和排箫如何投放灵魂，核对优先追踪者、入包或落地、未认领治疗和魂矛判定。"
aliases: ["wortox_soul_spawn", "沃拓克斯灵魂投射物", "死亡掉魂", "灵魂追踪", "魂矛伤害", "灵魂无人认领"]
tags: [prefab, network-sync, server-client, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wortox_soul_spawn.lua", "prefabs/wortox_soul_common.lua", "prefabs/wortox.lua", "prefabs/wortox_soul.lua", "prefabs/panflute.lua", "components/projectile.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/health.lua", "components/lootdropper.lua", "components/explosive.lua", "components/trap.lua", "entityscript.lua", "standardcomponents.lua", "tuning.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃拓克斯的灵魂投射物（wortox_soul_spawn）

## 快速判断

- **职责与适用。** 这是出生后自行搜索接收者的联网投射物。死亡掉魂和陷阱放魂走 `SpawnSoulsAt`，排箫可直接召唤同一投射物。追踪、产物和治疗由主模拟处理。[共享入口](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L107-L138) [排箫召唤](../../../raw/current/scripts/prefabs/panflute.lua#L58-L90) [主模拟工厂](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L375-L392)
- **优先使用。** 要给某个接收者优先权，查 `_soulsource` 与搜寻条件。要查死亡或陷阱放魂时的着色，以及投射物拖尾，查 `_target`、`_hastail` 的写读端。[搜寻](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L196-L245) [着色及同步](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L297-L370)
- **重要副作用。** 命中可生成「灵魂」物品。主模拟等待认领超时会调用 `DoHeal`，已抛出后的 `Miss` 则移除投射物。[命中](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L70-L86) [未认领](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L248-L258) [Miss 注册](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L382-L389)
- **修改边界。** 「灵魂」物品的拾取、堆叠、治疗及消费见 [[reference/prefabs/wortox-soul|沃拓克斯的灵魂物品]]，召唤与命中特效分见 [[reference/prefabs/wortox_soul_spawn_fx|灵魂召唤特效]]、[[reference/prefabs/wortox_soul_in_fx|灵魂命中特效]]。本页从投射物创建追到移除及本地表现。[物品简中名](../../../raw/current/scripts/languages/chinese_s.po#L355355-L355357)

## 注册与构造

| 注册 | 公共构造 | 主模拟与非主模拟 |
|---|---|---|
| `wortox_soul_spawn` | `fn` 建 Transform、AnimState、SoundEmitter 和 Network，使用物品物理 helper 后收窄碰撞掩码，播放 `wortox_soul_ball` 的 `idle_pre`，声明 `weapon`、`projectile` 标签及两个 netvar | `SetPristine` 后，非主模拟注册 dirty 回调并返回。主模拟接 `idle_loop`，挂 `weapon`（伤害设为 0）和 `projectile`（附加命中距离 0.5），安装查找、超时和命中回调。主模拟设 `persists = false`。[工厂和注册](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L340-L397) [碰撞掩码](../../../raw/current/scripts/standardcomponents.lua#L818-L828) |

简中表未命中该注册的精确名称或皮肤键。本页用「沃拓克斯」的简中角色名，投射物为职责描述。[角色简中名](../../../raw/current/scripts/languages/chinese_s.po#L355325-L355327)

## 关联机制导航

| 对象 | 写端、读端与作用 |
|---|---|
| `_soulsource`、`projectile.owner` 与 `projectile.target` | 主模拟生成方选写 `_soulsource`，搜寻方用它作优先候选。首次及再次 `Throw` 都以投射物本身作为组件 `owner`，以接收者作为 `target` 和传入的 `attacker` 参数。这两个组件字段在主模拟用于投射物处理，工厂和生成点未设置父挂或定向网络接收者。[[reference/components/projectile]]。[优先候选](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L205-L245) [再次抛出](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L131-L140) [组件字段和事件](../../../raw/current/scripts/components/projectile.lua#L160-L187) |
| `_target` 与着色 | 主模拟 `Setup(target)` 播声并把表现对象写入 `net_entity`。死亡或掉落战利品传受害者，陷阱放魂传陷阱，排箫传 `nil`。远程客户端由 `targetdirty` 缓存首次读到的非 `nil` 引用，非专用主机直接调用同一处理。有效的 `_tinttarget` 在第 15 帧前按当前动画帧更新。对象无 `highlight` 组件时写红色高亮和乘色渐变，有该组件时只撤销乘色覆盖，两条分支均处理 `highlightchildren`。到第 15 帧复色，目标失效时停更，投射物提前移除时为仍有效的对象复色。[死亡投放](../../../raw/current/scripts/prefabs/wortox.lua#L75-L81) [陷阱投放](../../../raw/current/scripts/prefabs/wortox.lua#L92-L107) [共享 Setup 调用](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L107-L135) [排箫调用](../../../raw/current/scripts/prefabs/panflute.lua#L58-L65) [着色分支](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L263-L295) [更新与同步](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L297-L370) |
| `_hastail` 与本地尾迹 | `OnThrown` 在主模拟隐藏 `blob` 并置 `net_bool`。远程客户端由 `hastaildirty` 起本地更新，非专用主机直接调用同一处理。可见投射物生成未联网、无碰撞掩码的 `disappear` 尾迹，用 `animover` 自删并从尾迹表注销。[主机写端](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L89-L125) [远程读端](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L363-L372) [尾迹工厂和更新](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L19-L66) |

## 生成入口

| 生成源 | 主模拟条件与生成时点 |
|---|---|
| 死亡或掉落战利品 | 沃拓克斯监听世界的 `entity_death` 和 `entity_droploot`。`OnEntityDeath` 用 `data.afflicter` 标记受害者 `_soulsource`，并在无 lootdropper、`forcewortoxsouls`、爆炸或留尸分支直接尝试发魂。普通掉落由 `OnEntityDropLoot` 处理。有效且未被去重的受害者，等于监听者时直接进入生成，其余要求监听者存活、受害者有魂且死亡或走爆炸分支，并在抽取距离内。生成前在受害者设置 5 秒 `nosoultask` 去重。[监听](../../../raw/current/scripts/prefabs/wortox.lua#L134-L151) [生成判定](../../../raw/current/scripts/prefabs/wortox.lua#L50-L89) [死亡事件发出](../../../raw/current/scripts/components/health.lua#L590) [爆炸事件发出](../../../raw/current/scripts/components/explosive.lua#L151-L155) [掉落事件发出](../../../raw/current/scripts/components/lootdropper.lua#L467) |
| 陷阱放魂 | 困住的生物饿死或陷阱执行无 `doer` 的收取分支时，可发出 `starvedtrapsouls`。接收该事件的沃拓克斯要求陷阱有效、未在去重状态、魂数至少 1 且自己在抽取距离内。抽取基础距离为 20，`wortox_thief_1` 加 10。死亡掉魂与陷阱放魂都经 `SpawnSoulsAt` 分布落点，在来源存在时只给其中一枚复制。[饿死发出](../../../raw/current/scripts/components/trap.lua#L236-L238) [无 doer 分支](../../../raw/current/scripts/components/trap.lua#L382-L388) [角色回调](../../../raw/current/scripts/prefabs/wortox.lua#L92-L108) [共享投放](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L107-L138) [距离参数](../../../raw/current/scripts/tuning.lua#L4559-L4563) [技能参数](../../../raw/current/scripts/tuning.lua#L7468-L7472) |
| 排箫吹奏完成 | 已启用 `wortox_panflute_soulcaller` 的乐手完成吹奏后，52 帧开始安排 6 枚环形分布的召唤，每枚另有短延迟。每枚同时生成召唤特效，然后建投射物、写乐手为 `_soulsource`、调用 `Setup(nil)`。[[reference/prefabs/panflute|排箫]]。[完成回调及投放](../../../raw/current/scripts/prefabs/panflute.lua#L58-L90) [数量参数](../../../raw/current/scripts/tuning.lua#L7429) |

杀死背包生物和收取捕获物的角色回调走 `GiveSouls` 直接创建灵魂物品。排箫里 `wortox_soul_spawn_fx` 也有独立的 `SpawnPrefab` 调用。[直接给魂](../../../raw/current/scripts/prefabs/wortox.lua#L111-L131) [给魂实现](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L141-L146) [排箫生成两实体](../../../raw/current/scripts/prefabs/panflute.lua#L58-L65)

## 搜寻、接收与超时

1. **筛选接收者。** 出生 1 秒后每 0.5 秒扫描 `AllPlayers`。候选必须带 `soulstealer`、活着、无 `playerghost`、没有 `nomorph` 或 `silentmorph` 状态标签且实体可见。严格小于基础半径 8 的候选入选，`wortox_thief_1` 将该候选的半径提高到 12。符合条件的 `_soulsource` 优先，其余按距离平方排序取最近。[扫描任务](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L382-L389) [接收者判定](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L196-L228) [基础参数](../../../raw/current/scripts/tuning.lua#L4559-L4563) [范围加成](../../../raw/current/scripts/tuning.lua#L7468-L7472)
2. **抛出及改向。** 默认组件以速度 10 追踪接收者。接收者启用 `wortox_thief_4` 时先用负速度、取消追踪，0.5 秒后若该人仍有效，再以当前位置为起点、正速度和追踪模式再次抛出。每次 `OnThrown` 撤销原计时、重开 6 秒飞行时限，接收者启用 `wortox_thief_2` 时加 2 秒，并停止出生时的搜寻任务。[默认追踪](../../../raw/current/scripts/components/projectile.lua#L11-L24) [选定后抛出](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L227-L245) [飞行计时与改向](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L99-L140) [调值](../../../raw/current/scripts/tuning.lua#L7471-L7477)
3. **命中。** 命中回调在投射物位置生成并设置 `wortox_soul_in_fx`。接收者有 inventory 且 `isopen` 为真时调用 `GiveItem` 交付新建的灵魂，装满时结果由库存自身决定。否则在命中点生成灵魂物品并调用 `inventoryitem:OnDropped(true)`，参数 `true` 允许随机掉落方向。处理结束即移除投射物。[命中处理](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L70-L86) [库存余量分支](../../../raw/current/scripts/components/inventory.lua#L1184-L1216) [掉落参数](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392) [掉落物理](../../../raw/current/scripts/components/inventoryitem.lua#L405-L420)
4. **超时或未命中。** 出生后 10 秒未抛出时取消搜寻，播放 `idle_pst` 和生成音，执行 `DoHeal`，在 `animover` 移除。已进入飞行的超时会调用 `Miss`，组件其他失手分支也走同一移除回调。`Remove` 会取消投射物尚未执行的任务。[两种超时](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L99-L124) [未认领结算](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L248-L258) [Miss 与初始计时](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L382-L392) [组件 Miss](../../../raw/current/scripts/components/projectile.lua#L205-L214) [移除清理](../../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 魂矛的独立伤害

选定的接收者启用 `wortox_thief_3` 时，投射物开启每 0.1 秒扫描，使用接收者作为伤害归因。每次扫描在水平距离内比较双方物理半径之和再加 0.5，筛选有战斗、生命标签并排除 `INLIMBO`、`soul`、`noauradamage`、`companion`。`SoulDamageTest` 还排除伤害归因者、盟友、不可选目标、死亡、带鞍目标及关闭 PVP 时的玩家，并要求目标有魂。只有实际调用伤害时才设置投射物共用的命中间隔计数。[技能接线](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L227-L235) [扫描和间隔](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L143-L193) [目标条件](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L62-L98)

基础伤害为 `wilson_attack × 0.75`，有 `wortox_souljar_3` 时按 `min(owner.soulcount, 100) / 100` 从 1 倍线性提到 1.25 倍（无计数按 0）。命中如有 `explosiveresist`，先按抗性减伤并调用其爆炸伤害处理，再以 `soul` 刺激类型交给 `combat:GetAttacked`。0.35 秒调参除以 0.1 秒步长作为计数，每个扫描步减一，减至非正值才继续扫描。[调值](../../../raw/current/scripts/tuning.lua#L7464-L7477) [伤害参数与结算](../../../raw/current/scripts/prefabs/wortox_soul_spawn.lua#L145-L193)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）核对注册、简中键、生成和去重、同步字段、搜寻和改向、命中／失手／未认领分支及魂矛条件。
- 未覆盖完整技能树授权及角色公共状态图与预测、灵魂持有计数上游、动画资源播放和底层同步可见范围。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
