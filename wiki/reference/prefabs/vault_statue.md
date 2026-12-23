---
title: "圣殿雕像（vault_statue）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "圣殿三间叙事房的雕像由 ID 切外观和图标，由场景键选择检视词，王像另有远古织影者 NPC 在场分支。"
aliases: ["vault_statue", "圣殿雕像", "圣殿王像", "圣殿戍卫像", "圣殿门像", "织影者在场台词", "圣殿雕像小地图"]
tags: [prefab, worldgen]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_statues.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "prefabs/vault_key_trial.lua", "components/virtualroomset.lua", "components/inspectable.lua", "components/stalkerinspectable.lua", "components/stalkermanager.lua", "components/map.lua", "actions.lua", "brains/stalkerbrain.lua", "prefabs/stalker.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿雕像（vault_statue）

## 快速判断

- 职责：有障碍物碰撞的圣殿叙事雕像。`id` 决定显示动画和地图图标，`scene` 决定玩家检视和 NPC 对话。三间房共用同一注册。[双字段](../../../raw/current/scripts/prefabs/vault_statues.lua#L48-L77) · [注册](../../../raw/current/scripts/prefabs/vault_statues.lua#L120-L139)
- 查王像的特别文案见[场景检视与远古织影者](#场景检视与远古织影者)。读同一房的谜文须另检视[[reference/prefabs/vault_rune|圣殿月符石]]。雕像工厂接入的是两种检视组件，试炼守卫实体由其[独立设施链](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L210)唤醒，见[[reference/prefabs/vault-pillar-guard|远古戍卫塔]]。

## 注册与构造

| 注册名 | 工厂与初始化 | 主模拟入口 |
|---|---|---|
| `vault_statue` | `fn` → `Prefab("vault_statue", fn, assets)`。公共构造为联网固定障碍物，半径 0.66，bank/build `statue_vault`，默认 `idle_king` 和王像小地图标记 | `SetPristine` 后主模拟挂 `inspectable.getstatus` 与 `stalkerinspectable` 覆名。默认 `id="king"`、`scene="lore1"`，另装两套设置函数和存读档回调。[工厂及返回](../../../raw/current/scripts/prefabs/vault_statues.lua#L95-L139) |

简中名称是「圣殿雕像」。`id` 和 `scene` 均属同一实体的数据，游戏名称走 `VAULT_STATUE`，而角色的检视状态另选。[译名键](../../../raw/current/scripts/languages/chinese_s.po#L354110-L354112) · [状态回调](../../../raw/current/scripts/prefabs/vault_statues.lua#L60-L77)

## 房间布置与保存

圣殿中心标记的 `virtualroomset` 接收房间定义，首次布置走布局的 `CreateRoomEntities`。下表的三组雕像由对应布局实际生成。[房间定义接线](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) · [布置消费者](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1160)

| `scene` | 布置与 `id` | 图标与检视 |
|---|---|---|
| `lore1` | `king` 一座。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L467-L475) | 王像图标，通常 `LORE1`；NPC 远古织影者满足下节条件时改 `LORE1_STALKER`。 |
| `lore2` | 中央 `gate` 一座，周围六座按角度布点，`ancient1`～`ancient3`、`bug1`～`bug3` 各取一次并随机分位置。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L536-L554) | 仅中央门像有图标。此房所有雕像共用 `LORE2`，包括两类围像。 |
| `lore3` | 两排八座 `guard1`／`guard2`／`guard3`，从预置序列含一个随机项中无放回分配。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L624-L640) | 三外观共一款戍卫图标，共用 `LORE3`。 |

`SetId` 只在 ID 改变时播放 `idle_<id>`，并取映射图标或空串。`SetScene` 只写场景字段。存档分别省略默认的 `king` 与 `lore1`，载入分别恢复，两个字段可独立变化。围像的美术名由布局赋 ID，注释中出现的其他 ID 并不代表已查布局会生成它。[图标及赋值](../../../raw/current/scripts/prefabs/vault_statues.lua#L32-L58) · [存读档](../../../raw/current/scripts/prefabs/vault_statues.lua#L79-L93)

## 场景检视与远古织影者

- 玩家一般检视由 `LOOKAT` 调 `GetDescription`。在可见性判定通过时，雕像的 `inspectable.getstatus` 返回状态，由通用检视文本按 NPC 与场景分支选词。[动作执行](../../../raw/current/scripts/actions.lua#L1268-L1278) · [状态调用](../../../raw/current/scripts/components/inspectable.lua#L27-L37) · [检视处理](../../../raw/current/scripts/components/inspectable.lua#L53-L84)
- 王像的条件实质取 `scene=="lore1"`。世界 `stalkermanager` 当前登记对象须有 `npcstalker` 字段为真，并满足 **雕像与该 NPC 两个点都经 `IsPointInVaultRoom` 判真**，或 **雕像到该 NPC 的距离平方 ≤ `16*16`**。两点的地图谓词按 `VIRTUALROOMSETS.VAULT` 判断，分支未按观察玩家位置或单个房间 ID 比对。条件成立回 `LORE1_STALKER`，其他情况回当前场景的大写键。[状态门禁](../../../raw/current/scripts/prefabs/vault_statues.lua#L60-L73) · [地图谓词](../../../raw/current/scripts/components/map.lua#L1565-L1572) · [世界登记读取](../../../raw/current/scripts/components/stalkermanager.lua#L37-L44) · [当前实例](../../../raw/current/scripts/components/stalkermanager.lua#L59-L61) · [NPC 标识](../../../raw/current/scripts/prefabs/stalker.lua#L1498-L1508) · [威尔逊简中示例](../../../raw/current/scripts/languages/chinese_s.po#L21870-L21887)
- NPC 主动观察时从 `stalkerinspectable` 取 `vault_statue_<scene>`，Brain 合格后才靠近并请求专用台词，去重也按该键。同场八座戍卫像共用 NPC 对话键。区分这条主动对白和上一步的玩家检视状态。[覆名](../../../raw/current/scripts/prefabs/vault_statues.lua#L75-L77) · [名称消费者](../../../raw/current/scripts/components/stalkerinspectable.lua#L10-L17) · [候选和记录](../../../raw/current/scripts/brains/stalkerbrain.lua#L369-L418) · [靠近后说话](../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509) · [对应对白表](../../../raw/current/scripts/strings.lua#L7250-L7273)

## 关联机制导航

| 类型／对象 | 接入 | 入口 |
|---|---|---|
| `inspectable`／`stalkerinspectable` | 主模拟用场景状态和 NPC 名称键区分玩家与 NPC 读法 | [[reference/components/inspectable]] · [[reference/components/stalkerinspectable]] · [工厂接线](../../../raw/current/scripts/prefabs/vault_statues.lua#L120-L134) |
| `stalkermanager` | 供 `lore1` 特殊状态读取当前对象 | [[reference/components/stalkermanager]] · [条件](../../../raw/current/scripts/prefabs/vault_statues.lua#L60-L73) |
| 房间／月符石 | 同一房分别布置两种对象，铭文解读另有装备门槛 | [[reference/components/virtualroomset]] · [[reference/prefabs/vault_rune]] · [首房共存证据](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L459-L471) |

## 验证记录

- 2026-11-21，Steam build `26474873`。同版核验单注册、简中、三房的 ID 与场景分配、地图图标、玩家与 NPC 检视及存读。
- 未逐角色验证文本、完整房间移动和地图渲染，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
