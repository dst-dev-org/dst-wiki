---
title: "深渊石柱试炼（石柱、杠杆与追随者）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "深渊石柱是可预约的跳台，玩家久留或合格平台跟随者离开后可触发坍塌。圣殿的柱阵杠杆会撤柱并重置同题或更换柱阵，参试者的移动驱动追随者。熄灯试炼复用柱身，将其设为窄桥。"
aliases: ["abysspillar", "abysspillar_trial", "abysspillar_minion", "深渊石柱", "杠杆", "追随者", "深渊石柱试炼", "圣殿柱阵", "柱阵杠杆怎么用", "追随者怎么移动", "圣殿雕像追随者"]
tags: [prefab, building, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/abysspillar_trial.lua", "prefabs/abysspillar_minion.lua", "prefabs/abysspillar.lua", "prefabs/vaultroom_defs.lua", "components/abysspillargroup.lua", "stategraphs/SGabysspillar_minion.lua", "entityscript.lua", "languages/chinese_s.po", "prefabs/lightsout_trial.lua", "components/locomotor.lua", "components/walkableplatform.lua", "stategraphs/SGwilson.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 深渊石柱试炼（石柱、杠杆与追随者）

## 快速判断

- 圣殿柱阵的杠杆用于搭柱和重置试炼。第一次上入口柱的玩家在符合柱阵条件时被记为参试者。追随者转向和跳柱由该玩家的移动驱动。[布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L204-L215)、[拉动](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L223-L271)、[参试登记和跳柱](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L532-L571)
- 拉杠杆会让上场追随者回到立柱，撤掉现有柱阵。开始尝试后可恢复同一排列，参试者抵达末排会清掉保留标记，下一次重置可以更换排列。[回收](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L231-L271)、[恢复和换阵](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L209-L220)、[末排判定](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L532-L542)

## 注册与构造

### 杠杆

`abysspillar_trial` 是圣殿 `puzzle1` 布置的联网开关。公共端有小地图标记和半径 0.5 的障碍，主模拟挂柱群、激活和实体追踪组件。拉动走 `PULL`，柱群呼叫独立的生成、坍塌与增删回调。[注册](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L637)、[布局生成](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L192-L210)、[动作及工厂](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L480-L529)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L341210-L341212)

### 追随者

`abysspillar_minion` 是有跳台能力的联网实体，初始物理关闭。每侧 3 个由布局放到 `vault_pillar` 上，随机选 1 个登记到杠杆，其余设为破损。当前动画为 `idle_off` 时显示「圣殿雕像」，其余动画回退到注册名对应的「追随者」。读档时若破损对象重新挂回原立柱，可保留破损外观并切到 `idle_off`，此时也显示「圣殿雕像」。叙事房的独立雕像见 [[reference/prefabs/vault_statue|圣殿雕像]]。[注册](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L180)、[布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L228-L267)、[初始物理与跳台组件](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L118-L162)、[破损外观](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L7-L11)、[读档回柱](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L88-L108)、[回柱调用](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L72-L81)、[恢复闲置动画](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L35-L52)、[显示名回调](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L110-L115)、[名称回退](../../../raw/current/scripts/entityscript.lua#L687-L691)、[追随者译名](../../../raw/current/scripts/languages/chinese_s.po#L341205-L341207)、[雕像译名](../../../raw/current/scripts/languages/chinese_s.po#L354110-L354112)

## 柱阵杠杆怎么用

### 深渊石柱

- `abysspillar` 是实体柱，简中译名表未见 `STRINGS.NAMES.ABYSSPILLAR`，深渊石柱为本文描述名。柱群的 `SpawnPillarAtXZ` 可传 `instant` 直接建柱。圣殿柱阵和熄灯试炼 `lightsout_trial` 的回调省略该参数时会尝试生成 [[reference/prefabs/abysspillar_fx|形成特效]]，若特效初始已休眠就删掉特效并直接生成柱身。熄灯试炼的原版刷新在已解时调用 `RespawnAllPillars`，逐一用柱群登记的空位坐标重建，未传 `instant`。特效完成时生成柱身并将组追踪转交给它。柱阵杠杆只为实际平台柱登记格位并监听占位和离位，熄灯试炼在实际柱入组时调用 `MakeNonCollapsible`。[柱身注册与特效注册](../../../raw/current/scripts/prefabs/abysspillar.lua#L843-L844) [两类生成路径](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L73-L102) [熄灯试炼生成和刷新](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L319-L357) [柱群生成与重建](../../../raw/current/scripts/components/abysspillargroup.lua#L75-L89) [特效转交](../../../raw/current/scripts/prefabs/abysspillar.lua#L749-L775) [柱阵接线](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L277-L289) [熄灯试炼接线](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L360-L371)
- 联网柱身挂 `walkableplatform`，半径 0.6、最大跳距 4，普通跳跃的目标检查限制玩家且拒绝骑乘，追随者由试炼直接预约和驱动跳跃。预约要求空且未满，满位同步为 `walkableplatform_full`，主模拟读组件，客户端读标签。独立的角色碰撞网格在两端唤醒时创建，物品碰撞网格由主模拟创建，随柱移除清理。[半径](../../../raw/current/scripts/prefabs/abysspillar.lua#L13) [跳距](../../../raw/current/scripts/tuning.lua#L4396) [平台与端分界](../../../raw/current/scripts/prefabs/abysspillar.lua#L594-L649) [预约](../../../raw/current/scripts/prefabs/abysspillar.lua#L386-L417) [满位同步](../../../raw/current/scripts/components/walkableplatform.lua#L118-L132) [跳跃门禁](../../../raw/current/scripts/components/locomotor.lua#L1346-L1362) [试炼驱动跳跃](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L554-L565) [网格](../../../raw/current/scripts/prefabs/abysspillar.lua#L101-L153) [创建](../../../raw/current/scripts/prefabs/abysspillar.lua#L434-L450) [清理](../../../raw/current/scripts/prefabs/abysspillar.lua#L551-L566)
- 落台者有 `locomotor`、开启 `triggerscreep` 且无 `flying` 标签时才触发摇晃。合格占位者从空台进入会置满，若它是玩家则发 `abysspillar_playeroccupied` 并为可坍塌柱排程。普通柱停留 4 秒开始警告，再过 2 秒坍塌。柱阵的中间排若四个正交邻位均无可用柱，两段分别缩为 0.8 秒和 1.2 秒，两个阶段各自检查孤立状态。柱处于占用态时，任何符合上述条件的平台跟随者离台均取消尚在的原任务，可坍塌柱排零延时坍塌，不可自行坍塌柱恢复为空。离台者是玩家时才发 `abysspillar_playervacated` 给杠杆。玩家进出时的摇晃事件由 `SGwilson` 的闲置状态消费。[计时](../../../raw/current/scripts/prefabs/abysspillar.lua#L205-L209) [警告、占位与离位](../../../raw/current/scripts/prefabs/abysspillar.lua#L317-L376) [孤立定义](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L410-L424) [摇晃消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4399-L4411)
- 坍塌向台上实体发 `onfallinvoid`，优先使用所属试炼的回落点，有 `drownable` 时才计算该位置。`SGwilson` 在允许落渊时进 `abyss_fall`，鹅人改走起飞。拥有落渊状态的 `drownable` 实体排除在下一步平台清毁之外。熄灯试炼的 `MakeNonCollapsible` 会沿墙对齐并启用静态可跳寻路，启用后撤掉 `player_only`。试炼仍可显式调用 `CollapsePillar` 撤柱。柱身存档保存是否离开空态及 `nocollapse`，读档时前者安排零延时坍塌，后者恢复不可自行坍塌及寻路设置。熄灯试炼自身读档会恢复柱群增删回调，按火炬开关重算是否已解，安排零延时刷新。刷新按当前解题状态补柱或撤柱。[坍塌与回落位置](../../../raw/current/scripts/prefabs/abysspillar.lua#L279-L310) [玩家接收](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2276-L2289) [不可坍塌与显式坍塌](../../../raw/current/scripts/prefabs/abysspillar.lua#L419-L430) [寻路接入](../../../raw/current/scripts/prefabs/abysspillar.lua#L487-L550) [熄灯试炼刷新](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L342-L357) [试炼读档](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L441-L472) [柱身读档](../../../raw/current/scripts/prefabs/abysspillar.lua#L569-L589)

### 撤柱与重建

1. 拉动时清掉参试者，向仍有原立柱的上场追随者发送停用事件，然后让柱群中的现存平台柱分批坍塌。若确有平台柱待坍塌，回调约 1 秒后重置。柱移除时由柱群登记可恢复的位置。[拉动与分批坍塌](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L223-L271)、[平台柱限定](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L105-L113)、[等待常量](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L14-L16)、[记录已移除柱位](../../../raw/current/scripts/components/abysspillargroup.lua#L17-L33)
2. 若保留同题标记及试炼坐标、方向仍有效，就从登记的空位重建。否则清空组并检查候选方向的不可通行地块，随机选三种柱阵布局之一。安排重建后用 2 秒恢复杠杆，找不到可用方向则 0.5 秒恢复。有效柱阵中第 0 排为入口，第 6 排为末排。[有效性](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L46-L54)、[三种布局](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L119-L165)、[恢复和换阵](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L175-L220)、[柱群重建](../../../raw/current/scripts/components/abysspillargroup.lua#L86-L108)

## 追随者怎么移动和复位

- 柱阵有效、没有待恢复柱位且目前无参试者时，首个触发第 0 排占用事件的玩家才登记。布局确定两位追随者的候选格，入口列可改变镜像方向。追随者仅在已登记、未激活且成功预约平台时离开原立柱，打开物理与状态图并移入阵中。玩家从场外开始跳入口时可先播唤醒前摇。[入场与预唤醒](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L532-L542)、[入场前摇](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L578-L587)、[站位与预约](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L350-L399)、[追随者激活](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L17-L33)
- 参试者在跳跃状态离开柱子且下一目标为阵中相邻柱时，空闲、仍在阵内的追随者同步这一步的转角，并沿自己的新朝向试跳一格。只有目标柱存在、与玩家目标不同且预约成功才跳。平台预约要求空态且未满，玩家从已占用且可坍塌的平台离开时会触发坍塌流程。[转角计算](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L312-L330)、[玩家与追随者的移动门禁](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L544-L571)、[预约门禁](../../../raw/current/scripts/prefabs/abysspillar.lua#L386-L410)、[玩家离柱事件](../../../raw/current/scripts/prefabs/abysspillar.lua#L337-L376)
- 停用状态完成后，仍有原立柱者回柱并关闭状态图与物理，无原立柱者移除。上场对象若由其他途径移除，杠杆在非地图填充期间可为仍能找到原立柱的对象生成替身。读档时有原立柱的追随者也回柱，独立的激活记录只在没有追踪到原立柱时使用。[停用状态图](../../../raw/current/scripts/stategraphs/SGabysspillar_minion.lua#L55-L114)、[回柱](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L35-L52)、[追踪立柱](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L61-L86)、[移除补位](../../../raw/current/scripts/prefabs/abysspillar_trial.lua#L606-L624)、[读档分支](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L88-L108)

## 验证记录

- 2026-11-21，Steam build 26474873。核验杠杆与追随者工厂及动态实显、圣殿布置、重置、跳柱门禁与停用清理。
- 2026-11-28，Steam build 26797476。核验实体柱生成、占位和坍塌、跨端碰撞、寻路、读档及两类试炼接线，复核原有译名。未枚举柱阵解法、联机同刻落台或熄灯试炼阶段结算，未运行游戏。房间间的传送设施见 [[reference/prefabs/vault-teleporter|圣殿路标]]。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
