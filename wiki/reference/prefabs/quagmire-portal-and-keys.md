---
title: "暴食远古大门、门特效与三种钥匙"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "区别远古钥匙交祭坛、铁钥匙所对应的公园铁门协议和普通钥匙所对应的保险箱资源，追踪开锁结果、门特效和离场证据边界。"
aliases: ["quagmire_portal", "quagmire_portal_activefx", "quagmire_portal_bubblefx", "quagmire_portal_key", "quagmire_key", "quagmire_key_park", "暴食远古大门", "暴食远古钥匙", "铁钥匙", "钥匙", "暴食开门", "公园铁门开锁", "暴食离场", "公园锁型"]
tags: [prefab, item, event, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_portal.lua", "prefabs/quagmire_portal_key.lua", "prefabs/quagmire_key.lua", "prefabs/quagmire_safe.lua", "prefabs/quagmire.lua", "prefabs/fence.lua", "prefabs/quagmire_goatmum.lua", "prefabs/quagmire_traders.lua", "prefabs/quagmire_swampigelder.lua", "components/klaussacklock.lua", "components/focalpoint.lua", "standardcomponents.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "map/locations.lua", "map/static_layouts/events/quagmire_kitchen.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食远古大门、门特效与三种钥匙

## 快速判断

- 远古大门是暴食布局的起点实体之一。钥匙装有 `quagmire_portalkey` 组件且目标带 `quagmire_altar` 标签时，该组件提供 `GIVE` 候选。原版钥匙的组件挂载、插入后激活大门以及离场和胜局条件，须核验事件包的服务端逻辑。[布局地点](../../../raw/current/scripts/map/locations.lua#L60-L79) [钥匙候选](../../../raw/current/scripts/componentactions.lua#L1619-L1623) [钥匙主端接线](../../../raw/current/scripts/prefabs/quagmire_portal_key.lua#L19-L29) [大门主端接线](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L89-L97)
- 公园铁门走锁组件。可见源码给出其接受 `gate_key` 的条件、配对门切换和钥匙消费。普通钥匙工厂的动画参数为 `safe_key`，也是保险箱的显式依赖。两把钥匙的组件字段与保险箱锁逻辑还需事件包证据。[铁门厂参数](../../../raw/current/scripts/prefabs/fence.lua#L950-L951) [普通钥匙与铁钥匙](../../../raw/current/scripts/prefabs/quagmire_key.lua#L25-L40) [保险箱依赖](../../../raw/current/scripts/prefabs/quagmire_safe.lua#L7-L10)
- 远古大门另注册激活与水泡两种联网表现实体。玩家出场、滴水与水花归 [[reference/prefabs/quagmire_portal_player_fx#注册与构造|玩家出场 FX]]。[大门依赖与工厂返回](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L7-L14) [三个注册](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L155-L157)

## 注册与构造

| 注册名与简中名 | 工厂与两端差异 | 注册与名称 |
|---|---|---|
| `quagmire_portal` 远古大门 | 网络实体，播放地面 `idle`，带 `groundhole`、`blocker`，专服以外另建非联网地面阴影。主模拟调事件包回调。 | [构造](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L60-L97) [注册](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L155) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L350870-L350872) |
| `quagmire_portal_activefx` | 网络表现实体，初始播 `portal_pre`，主模拟再排 `portal_loop` 并设不存档。带 `scarytoprey`、`birdblocker`。 | [激活表现](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L100-L129) [注册](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L156) |
| `quagmire_portal_bubblefx` | 网络表现实体，创建时隐藏，主模拟设不存档。工厂内的 `idle` 调用是注释。 | [水泡表现](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L132-L152) [注册](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L157) |
| `quagmire_portal_key` 远古钥匙 | 独立网络工厂，物品物理、`idle`、`irreplaceable`。主模拟委派专属回调。 | [构造及注册](../../../raw/current/scripts/prefabs/quagmire_portal_key.lua#L6-L32) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L350875-L350877) |
| `quagmire_key` 钥匙、`quagmire_key_park` 铁钥匙 | 共用 `MakeKey`，均有物品物理、`irreplaceable` 和 `klaussackkey` 预置标签。播放的动画分别为 `safe_key`、`park_key`；主模拟将该动画参数传入共享事件包回调。 | [共用构造](../../../raw/current/scripts/prefabs/quagmire_key.lua#L6-L36) [两个注册](../../../raw/current/scripts/prefabs/quagmire_key.lua#L39-L40) [两组简中键](../../../raw/current/scripts/languages/chinese_s.po#L350730-L350737) |

三个加载文件列于 `prefablist.lua`。钥匙工厂用 `MakeInventoryPhysics` 设置物品碰撞；背包组件、锁类型等主端实际配置须看相应 `master_postinit`。两个门 FX 以工厂内的表现描述检索。[钥匙加载文件](../../../raw/current/scripts/prefablist.lua#L992) [大门与远古钥匙加载文件](../../../raw/current/scripts/prefablist.lua#L1005-L1006) [物品物理](../../../raw/current/scripts/standardcomponents.lua#L379-L392) [事件包路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 关联机制导航

### 三种钥匙的配方与目标

以下为 [[reference/prefabs/quagmire-world#世界逻辑与网络实体|暴食世界共用初始化]] 登记的配方和交易栏。实际交易对象在各工厂设置同一个栏位。材料名见 [[reference/prefabs/quagmire-coins-and-safe#货币的配方消费者|暴食货币]]。

| 产物 | 配方 | 交互证据 |
|---|---|---|
| 远古钥匙 | 羊妈妈栏，3 个饕餮的青睐（`quagmire_coin4`）。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L206-L207) [交易栏](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L46) | 钥匙装有 `quagmire_portalkey` 组件且目标带 `quagmire_altar` 标签时提供 `GIVE` 候选。实际挂载待事件包核验。[候选](../../../raw/current/scripts/componentactions.lua#L1619-L1623) [主端接线](../../../raw/current/scripts/prefabs/quagmire_portal_key.lua#L19-L29) |
| 铁钥匙 | 第一位鱼人栏，1 个蓝宝石徽章（`quagmire_coin2`）。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L225-L232) [交易栏](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L71-L76) | 公园铁门要求 `klaussackkey.keytype == "gate_key"`；铁钥匙的共享回调接收 `park_key`，该参数到组件锁型的赋值在事件包内。 |
| 钥匙 | 沼泽猪长老栏，3 份 `quagmire_salt`。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L250-L255) [交易栏](../../../raw/current/scripts/prefabs/quagmire_swampigelder.lua#L45) | [[reference/prefabs/quagmire-coins-and-safe#保险箱的布局与锁住显示|保险箱]] 声明依赖该注册名。锁回调、匹配与消费细节留待核验。 |

### 公园铁门的开锁条件

铁门与其动画实体的主页为 [[reference/prefabs/fences#门的开合与锁定|栅栏的门锁]]、[[reference/prefabs/fence_gate_anim#注册与构造|门动画子实体]]。厨房布局写有两扇铁门记录，其中一扇带 `data.swingright = true`。主端门的 `klaussacklock` 使用 `gate_key` 注册参数接上 `onusekey`。[布局](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2320-L2341) [装锁](../../../raw/current/scripts/prefabs/fence.lua#L735-L744) [注册参数](../../../raw/current/scripts/prefabs/fence.lua#L950-L951)

1. 有 `klaussackkey` 的物品候选检查目标的 `klaussacklock` 标签；骑乘中还受目标持有条件限制。执行端 `USEKLAUSSACKKEY` 需要目标的 `klaussacklock` 实例，调用其 `UseKey`。[动作候选](../../../raw/current/scripts/componentactions.lua#L1479-L1487) [执行入口](../../../raw/current/scripts/actions.lua#L3240-L3248)
2. 无效钥匙、钥匙缺组件、门已解锁都拒绝且不消费。锁型不符返回 `QUAGMIRE_WRONGKEY`，亦不消费。匹配后先同步置本门解锁。没有配对门时直接继续，有带 `_isunlocked` 的配对门（如原版铁门）时先同步解锁对门。随后播放钥匙音并调用 `ToggleDoor`，按当前开合状态切换。[校验及解锁](../../../raw/current/scripts/prefabs/fence.lua#L465-L483) [切换](../../../raw/current/scripts/prefabs/fence.lua#L437-L451)
3. `klaussacklock` 按回调第三个返回值决定是否消费一件，堆叠时先取出一件再移除。第一个返回值决定动作是否成功。原版铁门成功分支返回 `true, nil, true`。门将解锁与开合状态分别保存，载入已开状态时跳过开门过渡。协议见 [[reference/components/klaussacklock#关键接口|klaussacklock]]。[消费与动作返回](../../../raw/current/scripts/components/klaussacklock.lua#L18-L35) [铁门成功返回](../../../raw/current/scripts/prefabs/fence.lua#L482) [保存与恢复](../../../raw/current/scripts/prefabs/fence.lua#L498-L531)

配对查找按 `door` 标签、位置和朝向筛选。若混放的普通木门 `fence_gate` 命中配对条件，其原厂没有 `_isunlocked`。此时本门已写入解锁状态，回调访问对门的字段时会报错，执行在音效、`ToggleDoor` 及钥匙消费前中断。[搜索标签](../../../raw/current/scripts/prefabs/fence.lua#L17) [配对判定](../../../raw/current/scripts/prefabs/fence.lua#L111-L148) [字段装配](../../../raw/current/scripts/prefabs/fence.lua#L634-L642) [两种门的工厂参数](../../../raw/current/scripts/prefabs/fence.lua#L945-L950) [回调顺序](../../../raw/current/scripts/prefabs/fence.lua#L472-L482) [消费顺序](../../../raw/current/scripts/components/klaussacklock.lua#L18-L29)

### 远古钥匙与离场证据

- 动作收集遍历物品已登记的动作组件。`quagmire_portalkey` 的收集器以带 `quagmire_altar` 标签的实体为目标，原版远古钥匙是否挂载该组件须查主端事件包。已分派到远古钥匙交祭坛的 `GIVE` 分支时，文案用 `GIVE.SOCKET`（简中“插入”），主端 Wilson 状态图选 `quagmireportalkey`，客户端预测走 `dolongaction`。祭坛动作执行入口见 [[reference/prefabs/quagmire-altar-and-buried-park#献祭动作与同步|献祭动作与同步]]。[组件注册](../../../raw/current/scripts/entityscript.lua#L648-L665) [动作收集](../../../raw/current/scripts/componentactions.lua#L3245-L3254) [候选](../../../raw/current/scripts/componentactions.lua#L1619-L1623) [文案分支](../../../raw/current/scripts/actions.lua#L2238-L2241) [简中文案](../../../raw/current/scripts/languages/chinese_s.po#L1055-L1057) [主端状态名](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1269-L1278) [客户端预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L550-L559)
- 远古大门的 `camerafocusdirty` 用参数 30、30 和优先级 1 开启焦点，布尔值清零时停止。焦点组件也在源实体移除时撤销。地面阴影由工厂直接创建、挂在大门实体下、自身不存档。两种联网 FX 的主端工厂设为不存档；激活、水泡的调度和删除时机留待查实际持有者。门的世界位置来自厨房布局。[镜头与阴影](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L26-L58) [工厂挂载](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L78-L95) [焦点清理](../../../raw/current/scripts/components/focalpoint.lua#L23-L66) [门 FX 工厂](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L100-L152) [布局位置](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L119-L126)
- 远古大门、远古钥匙各自把主模拟专属行为交进 `quagmire_event_server`。从公开脚本能定位到插钥匙和状态分派，离场动作、钥匙何时消耗、开门与胜局的触发顺序须补事件包。通用结算消费见 [[reference/prefabs/quagmire-stages#对局结果与重置入口|对局结果与重置入口]]。[大门回调](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L89-L97) [钥匙回调](../../../raw/current/scripts/prefabs/quagmire_portal_key.lua#L21-L29) [事件模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖六个注册、四个玩家可见名称、三种交易配方、铁门动作门禁、配对与消费顺序、远古钥匙候选条件与分派和大门表现初始化。远古钥匙组件挂载、钥匙锁型赋值、大门激活离场与 FX 生命周期所需事件包未覆盖。
- 游戏未运行。三种钥匙的交易、铁门开锁、远古大门开启或离场均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
