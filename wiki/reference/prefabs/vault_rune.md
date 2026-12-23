---
title: "圣殿月符石（vault_rune）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "圣殿入口与六种房间的铭文石按布局设读本，佩戴带 ancient_reader 标签的装备可通过检视读铭文。"
aliases: ["vault_rune", "圣殿月符石", "圣殿铭文", "圣殿月符石怎么读", "宝库谜题提示", "宝库铭文面具"]
tags: [prefab, worldgen]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_runes.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "prefabs/cave.lua", "map/layouts.lua", "map/static_layouts/vault_lobby.lua", "components/virtualroomset.lua", "prefabs/hats.lua", "components/inspectable.lua", "components/stalkerinspectable.lua", "componentactions.lua", "actions.lua", "brains/stalkerbrain.lua", "prefabs/stalker.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿月符石（vault_rune）

## 快速判断

- 职责：圣殿的固定铭文石。布局用同一注册的 `id` 选铭文和动画，检视者的装备决定是否读出正文。谜题执行在房间里另行生成的试炼实体上。[铭文与工厂](../../../raw/current/scripts/prefabs/vault_runes.lua#L6-L18) · [谜题布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L204-L215)
- 查读法见[检视与读铭文](#检视与读铭文)，查落点和铭文用途见[房间布置与保存](#房间布置与保存)。档案馆的[[reference/prefabs/archive_props#远古月符石|远古月符石]]是另一个注册，使用独立的篇号分配和文字表。
- 远古织影者 NPC 也会检视月符石，使用随 `id` 变化的对话键。[NPC 名称回调](../../../raw/current/scripts/prefabs/vault_runes.lua#L20-L22) · [对话选择](../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509)

## 注册与构造

| 注册名 | 工厂与端分界 | 配置 |
|---|---|---|
| `vault_rune` | `fn` → `Prefab("vault_rune", fn, assets)`。公共构造有网络、半径 0.5 障碍物和小地图图标。`SetPristine` 后主模拟加 `inspectable`、`stalkerinspectable` 和存读档回调 | bank/build 为 `vault_runes`，图标为 `vault_rune.png`，构造默认 `lobby`、`idle2`。没有独立的建造、采收或战斗接入。[工厂](../../../raw/current/scripts/prefabs/vault_runes.lua#L34-L75) |

简中以 `STRINGS.NAMES.VAULT_RUNE` 的「圣殿月符石」为准。不同 `id` 切换的是检查文案和外观。[译名](../../../raw/current/scripts/languages/chinese_s.po#L354105-L354107) · [切换](../../../raw/current/scripts/prefabs/vault_runes.lua#L6-L18)

## 检视与读铭文

1. 三件古代面具「鞘翅面具」「远见者面具」「工匠面具」的共用工厂赋 `ancient_reader`。玩家检视的动作仍是 `LOOKAT`。通常由 `inspectable` 场景动作分支收集，动作文案先尝试 `CLOSEINSPECT`，再在目标有 `ancient_text` 且检视者的库存 Replica 检出正确装备时选择 `READ`（「阅读」）。[三面具工厂](../../../raw/current/scripts/prefabs/hats.lua#L2757-L2770) · [三注册分派](../../../raw/current/scripts/prefabs/hats.lua#L7193-L7197) · [候选](../../../raw/current/scripts/componentactions.lua#L463-L476) · [动作文案](../../../raw/current/scripts/actions.lua#L1215-L1224) · [简中动作](../../../raw/current/scripts/languages/chinese_s.po#L1250-L1252)
2. 一般检视在主模拟调用目标的 `inspectable:GetDescription(doer)`，有文案时由检视者的 `talker` 说出。组件先过可见性判定。月符石自己的 `descriptionfn` 用主模拟 `inventory:EquipHasTag("ancient_reader")`，满足时读 `STRINGS.VAULT_RUNE[string.upper(id)]`。未穿戴、键无文案、玩家幽灵或默剧角色按通用检视处理，威尔逊的普通文案为「我看不懂那个。」[动作执行](../../../raw/current/scripts/actions.lua#L1268-L1278) · [可见与回退](../../../raw/current/scripts/components/inspectable.lua#L53-L84) · [读取函数](../../../raw/current/scripts/prefabs/vault_runes.lua#L6-L9) · [默认文案](../../../raw/current/scripts/languages/chinese_s.po#L21865-L21867)
3. 远古织影者 NPC 的键为 `vault_rune_<id>`，由 `stalkerinspectable:GetName` 解析回调。Brain 只在满足目标、玩家与地区等条件时靠近，再用 `inspect.<键>` 请求对应的 NPC 台词。读过的 NPC 键按世界侧数据去重。玩家读铭文和 NPC 观察是独立入口。[覆名读取](../../../raw/current/scripts/components/stalkerinspectable.lua#L10-L17) · [候选和去重](../../../raw/current/scripts/brains/stalkerbrain.lua#L348-L418) · [行为](../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509) · [台词执行](../../../raw/current/scripts/prefabs/stalker.lua#L1698-L1702) · [七段索引](../../../raw/current/scripts/strings.lua#L7299-L7326)

## 房间布置与保存

洞穴置放 `Vault_Lobby` 静态布局的普通石使用构造默认值。内室由圣殿中心标记挂载房间定义，`virtualroomset` 首次布置调用 `CreateRoomEntities`，各房显式生成月符石后 `SetId`。[洞穴布局](../../../raw/current/scripts/prefabs/cave.lua#L495-L510) · [布局定义](../../../raw/current/scripts/map/layouts.lua#L1205-L1211) · [入口静态实体](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L166-L173) · [挂载定义](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) · [布置消费者](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1160)

| `id` | 具体入口与铭文用途 |
|---|---|
| `lobby` | 静态入口厅，提示殿堂危险。 |
| `puzzle1` | 深渊立柱试炼同房，提示路径仅能走一次和跳跃时机。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L208-L215) |
| `puzzle2` | 火炬试炼同房，提示全点火。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L287-L298) |
| `lore1`、`lore2`、`lore3` | 分别讲暗影、钥石和钥石禁出，与三场[[reference/prefabs/vault_statue|圣殿雕像]]同房。[第一房](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L459-L471) · [第二房](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L531-L553) · [第三房](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L615-L639) |
| `teleport1` | 传送房中央，提示厅室相连。[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L701-L707) |

`lore` 前缀使用 `idle1`，其他 ID 使用 `idle2`。存档只记非默认 `id`，加载经 `SetId` 同步逻辑和表现；各房文案使用对应的七个简中键。[动画与存读档](../../../raw/current/scripts/prefabs/vault_runes.lua#L12-L31) · [简中铭文](../../../raw/current/scripts/languages/chinese_s.po#L448790-L448822)

## 关联机制导航

| 类型／对象 | 接入与条件 | 入口 |
|---|---|---|
| `inspectable` | 主模拟提供 `descriptionfn`，玩家检视从动作执行读出 | [[reference/components/inspectable]] · [挂载](../../../raw/current/scripts/prefabs/vault_runes.lua#L60-L61) |
| `stalkerinspectable` | 主模拟以 ID 组成 NPC 检视键 | [[reference/components/stalkerinspectable]] · [挂载](../../../raw/current/scripts/prefabs/vault_runes.lua#L63-L64) |
| 远古面具 | 穿戴才供 `ancient_reader` 检查 | [[reference/prefabs/hats-event]] · [标签](../../../raw/current/scripts/prefabs/hats.lua#L2757-L2770) |
| 房间与谜题 | 内室布置、文字提示、实际试炼与传送各在自己的宿主上 | [[reference/components/virtualroomset]] · [布局入口](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L204-L215) · [[reference/prefabs/vault-teleporter]] |

## 验证记录

- 2026-11-21，Steam build `26474873`。同版核验单注册、简中、入口与内室布点、阅读和 NPC 检视分支、ID 存读。
- 未逐角色验证检视文案、房间轮换组合或引擎动画资源，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
