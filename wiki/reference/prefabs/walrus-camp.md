---
title: "海象营地（walrus_camp）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "海象营地冬季呈雪屋，按日出、休眠或近营地交战检查补员。海象和小海象各有刷新计时，两只寒冰猎犬共用同一计时。非冬季须等成员离场或休眠才收回雪屋。"
aliases: ["walrus_camp", "海象营地", "海象雪屋", "海象营地刷新", "海象营地冰猎犬", "海象营地冬季"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/walrus_camp.lua", "prefabs/walrus.lua", "components/worldsettingstimer.lua", "map/customize.lua", "map/forest_map.lua", "map/rooms/forest/walrus.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 海象营地（walrus_camp）

## 快速判断

- 冬季营地呈雪屋并可补猎队，季节外的空址呈地面痕迹。轮到检查撤营时，只要仍有一个有效且醒着的已追踪成员，保留雪屋。[形态与碰撞](../../../raw/current/scripts/prefabs/walrus_camp.lua#L52-L84) [占用检查](../../../raw/current/scripts/prefabs/walrus_camp.lua#L86-L104)
- 日出和近营地交战可尝试补整队，休眠路径在非白天只补寒冰猎犬。死亡后按类型起刷新计时，计时结束只解除下次补员的冷却门禁。[补员](../../../raw/current/scripts/prefabs/walrus_camp.lua#L199-L267) [触发](../../../raw/current/scripts/prefabs/walrus_camp.lua#L272-L297) [计时](../../../raw/current/scripts/prefabs/walrus_camp.lua#L127-L135)

## 注册与占用

`walrus_camp` 的简中名为「海象营地」。地表世界生成的 `walrus` 设置映射到该注册，例如草原、草地、岩地的三种营地房间各声明一座。主模拟构造时按当时的冬季状态设置占用。有占用时恢复雪屋外观、物品／角色／巨物碰撞，初始亮灯看是否白天。空址关闭灯和碰撞遮罩，检视状态为 `EMPTY`。灯还会在补员、成员归家事件里更新，可以独立于占用状态变化。[注册](../../../raw/current/scripts/prefabs/walrus_camp.lua#L486) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354515-L354517) [世界生成](../../../raw/current/scripts/map/customize.lua#L315) [映射](../../../raw/current/scripts/map/forest_map.lua#L213) [房间示例](../../../raw/current/scripts/map/rooms/forest/walrus.lua#L5-L25) [另一个房间](../../../raw/current/scripts/map/rooms/forest/walrus.lua#L41-L46) [形态与灯](../../../raw/current/scripts/prefabs/walrus_camp.lua#L28-L84) [归家](../../../raw/current/scripts/prefabs/walrus_camp.lua#L203-L206) [构造](../../../raw/current/scripts/prefabs/walrus_camp.lua#L464-L481)

## 冬季补员

- **触发。** 只有处于占用且仍在冬季时通过补员门禁。日出、距营地 10 内的成员获得战斗目标时尝试完整队伍。营地休眠且世界未在布点时先刷新占用再查补员，冬季状态变更也只在营地休眠时走这组检查。后两条在非白天跳过海象和小海象的生成。营地醒来本身无补员逻辑。[距离](../../../raw/current/scripts/prefabs/walrus_camp.lua#L18-L19) [触发与门禁](../../../raw/current/scripts/prefabs/walrus_camp.lua#L264-L297) [监听](../../../raw/current/scripts/prefabs/walrus_camp.lua#L464-L481)
- **编制。** 检索当前成员，缺员且该类型可刷时补一只[[reference/prefabs/walrus#营地战斗和归家|海象]] `walrus`、一只小海象 `little_walrus`，以及补至两只寒冰猎犬 `icehound`。已有领队时小海象跟随领队，有小海象时寒冰猎犬跟随小海象。新成员的出场点各在离营地 2 的随机方向，生成时把营地设为家。海象牙的直接产出归成年海象，见 [[reference/prefabs/walrus-tusk#掉落来源|海象牙掉落]]。[出场点](../../../raw/current/scripts/prefabs/walrus_camp.lua#L21-L26) [设家](../../../raw/current/scripts/prefabs/walrus_camp.lua#L140-L162) [队伍](../../../raw/current/scripts/prefabs/walrus_camp.lua#L208-L262) [猎犬译名](../../../raw/current/scripts/languages/chinese_s.po#L346840-L346842) [海象战利品](../../../raw/current/scripts/prefabs/walrus.lua#L23-L34)
- **冷却。** 受跟踪成员死亡或直接删除时，重开所属注册的计时器后移出名册。两只寒冰猎犬共享一个 `icehound` 计时，后一个事件会重新起算。海象归家事件先解绑，所以随后删除不触发该死亡计时。刷新按 `walrus_setting` 开关及档位，默认 2.5 世界日，改为较少／较多／总是时分别为 5／1.5／0.5 个世界日。「从不」关掉补员。计时器配置没有补员回调，还需等上述触发。[成员事件](../../../raw/current/scripts/prefabs/walrus_camp.lua#L106-L155) [资格与归家](../../../raw/current/scripts/prefabs/walrus_camp.lua#L199-L206) [归家删除顺序](../../../raw/current/scripts/prefabs/walrus.lua#L62-L81) [计时器配置](../../../raw/current/scripts/prefabs/walrus_camp.lua#L454-L457) [刷新项](../../../raw/current/scripts/map/customize.lua#L521) [常量](../../../raw/current/scripts/tuning.lua#L562-L563) [档位](../../../raw/current/scripts/worldsettings_overrides.lua#L1298-L1321)

## 离场与读档

- **退季。** 离开冬季时，占用检查遇到仍有效且醒着的成员即提前返回。均已消失或休眠后清掉余下成员并切为空址。敌对信号弹走独立的搬移链，在合格条件下移动已有成员。详细门禁见 [[reference/prefabs/megaflare#引爆效果与消费者|敌对信号弹的消费者]]。[占用检查](../../../raw/current/scripts/prefabs/walrus_camp.lua#L86-L104) [休眠与换季](../../../raw/current/scripts/prefabs/walrus_camp.lua#L278-L297) [信号弹](../../../raw/current/scripts/prefabs/walrus_camp.lua#L346-L416)
- **读档。** 营地保存占用状态和成员 GUID，读档后以实体表找回成员并重新侦听。计时组件保存当前计时。旧档的 `regentimeremaining` 正数项也可启动对应时钟。[占用与队伍保存](../../../raw/current/scripts/prefabs/walrus_camp.lua#L299-L343) [计时存读](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L203)

## 验证记录

- 源码核验注册和译名、布点例、季节占用与外观、补员门禁、按类型刷新和存读。
- 未穷举地图布局、信号弹运气与搜索细节、碰撞手感。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
