---
title: "兔洞、鼹鼠丘与裸鼹蝠丘"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "兔洞白天放兔，春雨后切换塌陷模式，挖除可在夏季由世界再生。鼹鼠丘放出并接收鼹鼠，储存搬回的物品。裸鼹蝠丘用于打盹，挖除掉两件并惊动附近蝙蝠，住客也可自行清掉它。"
aliases: ["rabbithole", "兔洞", "兔洞塌陷", "兔洞再生", "molehill", "鼹鼠丘", "挖鼹鼠丘", "molebathill", "裸鼹蝠丘", "挖裸鼹蝠丘"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbithole.lua", "prefabs/molehill.lua", "prefabs/molebathill.lua", "prefabs/mole.lua", "prefabs/molebat.lua", "components/spawner.lua", "components/worldsettingstimer.lua", "components/regrowthmanager.lua", "components/worldstate.lua", "components/lootdropper.lua", "brains/molebrain.lua", "brains/molebatbrain.lua", "stategraphs/SGmolebat.lua", "map/rooms/forest/terrain_grass.lua", "map/forest_map.lua", "map/customize.lua", "actions.lua", "standardcomponents.lua", "worldsettingsutil.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔洞、鼹鼠丘与裸鼹蝠丘

## 快速判断

- 兔洞和鼹鼠丘使用单住客 `spawner`。已有住客是否在洞里、何时补新住客和何时放出是三个独立条件。兔洞看 `isday` 和春季，鼹鼠丘看 `iscaveday`。[占用与放出](../../../raw/current/scripts/components/spawner.lua#L222-L253) [兔洞门禁](../../../raw/current/scripts/prefabs/rabbithole.lua#L46-L65) [鼹鼠丘门禁](../../../raw/current/scripts/prefabs/molehill.lua#L49-L61)
- 裸鼹蝠丘的住客通过实体追踪使用它打盹。挖掉会从丘的表里抽两件，并惊动半径 5 内符合条件的蝙蝠。[追踪](../../../raw/current/scripts/prefabs/molebathill.lua#L59-L73) [挖掘](../../../raw/current/scripts/prefabs/molebathill.lua#L23-L46) [抽数](../../../raw/current/scripts/prefabs/molebathill.lua#L96-L105)

## 注册与布点

| 注册名 | 简中名 | 原版来源 |
|---|---|---|
| `rabbithole` | 兔洞 | 地表草地的 `smallmammal` 布点可生成。[注册](../../../raw/current/scripts/prefabs/rabbithole.lua#L301) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351215-L351217) [布点](../../../raw/current/scripts/map/rooms/forest/terrain_grass.lua#L16) |
| `molehill` | 鼹鼠丘 | 同一草地布点可生成。无家的鼹鼠也可通过 `MAKEMOLEHILL` 在自己当前点生成，并交由新丘接管。[注册](../../../raw/current/scripts/prefabs/molehill.lua#L144) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348310-L348312) [布点](../../../raw/current/scripts/map/rooms/forest/terrain_grass.lua#L16) [动作](../../../raw/current/scripts/actions.lua#L3741-L3748) [筑巢决策](../../../raw/current/scripts/brains/molebrain.lua#L90-L96) |
| `molebathill` | 裸鼹蝠丘 | 裸鼹蝠有打盹意愿且未忙、未跟踪巢时，先查 19 内的可用丘。有丘便跟踪，无丘可通过同一动作新建。[注册](../../../raw/current/scripts/prefabs/molebathill.lua#L121) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348300-L348302) [选巢](../../../raw/current/scripts/brains/molebatbrain.lua#L23-L50) [生成](../../../raw/current/scripts/actions.lua#L3741-L3756) |

`rabbits` 与 `moles` 是地表生成数量项，对应兔洞和鼹鼠丘。两个居民刷新项 `rabbits_setting`、`moles_setting` 则分别控制各自的住客计时。默认补新住客延时 1200 秒（白天基数 300 秒 × 4，野生动物倍率为 1）。设置为「从不」时禁用该外部计时器。若住客计时到期时洞正阻止外出，缺住客的洞仍可生成住客藏在洞内，外出改为依队列重试。[地表映射](../../../raw/current/scripts/map/forest_map.lua#L182-L183) [生成选项](../../../raw/current/scripts/map/customize.lua#L332-L333) [刷新选项](../../../raw/current/scripts/map/customize.lua#L567-L569) [默认时间](../../../raw/current/scripts/tuning.lua#L19-L35) [刷新常量](../../../raw/current/scripts/tuning.lua#L1817-L1825) [设置覆盖](../../../raw/current/scripts/worldsettings_overrides.lua#L1903-L1926) [兔洞覆盖](../../../raw/current/scripts/worldsettings_overrides.lua#L1959-L1982) [外部计时](../../../raw/current/scripts/worldsettingsutil.lua#L158-L178) [禁用检查](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L80) [暂停语义](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100) [补住客和队列](../../../raw/current/scripts/components/spawner.lua#L230-L253) [居民丢失](../../../raw/current/scripts/components/spawner.lua#L324-L332)

## 兔洞

- **白天与春雨。** 普通模式、非春季的白天，洞内有兔且没有待办计时才新排 60–180 秒放出；停止放出时设置队列重试 60–120 秒。转春后等首次下雨，若已下雨则直接排 3–20 秒切春季模式。切换时，有住客在洞内或尚无住客便显示塌陷，住客在外时等回洞才塌陷。出了春季后以 150–600 秒延时切回普通模式。已有春季模式会写入存档，载入时重新结合当前季节判断。[放出与占用](../../../raw/current/scripts/prefabs/rabbithole.lua#L31-L65) [切换](../../../raw/current/scripts/prefabs/rabbithole.lua#L67-L145) [初始化与存档](../../../raw/current/scripts/prefabs/rabbithole.lua#L147-L173) [延时常量](../../../raw/current/scripts/tuning.lua#L1824-L1825)
- **挖除与再生。** 一点 `DIG` 挖除。仅洞内有住客时额外生成一件活兔物品，然后移除洞。删除事件向世界登记再生。默认全局倍率为 1，需累计 5 个夏季世界日，其他季节计时不推进。全局再生设置可改夏季计时速度，设为「从不」时倍率为 0，计时停止推进。管理器尝试在原地附近、同地皮且无遮拦处生成，玩家太近则留待下次检查。[挖除](../../../raw/current/scripts/prefabs/rabbithole.lua#L24-L29) [工作量与登记](../../../raw/current/scripts/prefabs/rabbithole.lua#L270-L275) [登记事件](../../../raw/current/scripts/standardcomponents.lua#L1627-L1640) [累计与重试](../../../raw/current/scripts/components/regrowthmanager.lua#L225-L257) [兔洞再生档](../../../raw/current/scripts/components/regrowthmanager.lua#L160-L162) [时长](../../../raw/current/scripts/tuning.lua#L3184) [默认全局倍率](../../../raw/current/scripts/tuning.lua#L3229) [季节倍率](../../../raw/current/scripts/tuning.lua#L6050-L6051) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2435-L2455) [落点](../../../raw/current/scripts/components/regrowthmanager.lua#L59-L105)
- **进料与幸运。** 交易看实际塌陷位。未塌陷才能接受带玩家标签者交来的胡萝卜，还须兔王管理器允许计数。普通住客成功出洞后触发一次独立的幸运判定，只有附近玩家掷中、管理器许可并成功创建机缘兔子时，才移除刚出洞的兔子。动物和兔王详见 [[reference/prefabs/rabbit|兔子]]、[[reference/prefabs/rabbitking|兔王族]]。[交易](../../../raw/current/scripts/prefabs/rabbithole.lua#L190-L218) [出洞判定](../../../raw/current/scripts/prefabs/rabbithole.lua#L220-L232)

## 鼹鼠丘

- **出洞与入库。** `iscaveday` 为假且住客在洞内时允许放出，无待办计时才新排 5–20 秒。其他时段启用 5–15 秒重试队列，放出时也重新设置队列。丘可在首次初始化前取消正在排的住客并接管造丘鼹鼠。鼹鼠回丘时把自身携带物转入有 50 格的丘库存。[时段与接管](../../../raw/current/scripts/prefabs/molehill.lua#L34-L82) [相位](../../../raw/current/scripts/components/worldstate.lua#L63-L67) [库存与事件](../../../raw/current/scripts/prefabs/molehill.lua#L116-L126) [转存](../../../raw/current/scripts/prefabs/mole.lua#L44-L51)
- **挖开。** 一点 `DIG` 结算，掉丘库存并从石头 4、硝石 1.5、金块 0.5、燧石 1.5 的权重表抽一件。无论住客在内在外，已追踪的鼹鼠都会开始计需要找新家的时间。住客在内时先清放出队列、弹出并通过事件让其吐出自身库存，活着时进入眩晕。住客已在外时继续留在外面。详见 [[reference/prefabs/mole|鼹鼠]]。[挖开回调](../../../raw/current/scripts/prefabs/molehill.lua#L14-L32) [住客处理](../../../raw/current/scripts/prefabs/mole.lua#L54-L58) [掉落与工作量](../../../raw/current/scripts/prefabs/molehill.lua#L109-L131) [队列与放出](../../../raw/current/scripts/components/spawner.lua#L246-L253)

## 裸鼹蝠丘

- **打盹与清巢。** 新丘写入住客的 `burrow` 实体引用与 `home` 坐标。想打盹且有引用时，住客通过 `TRAVEL` 到丘执行 `Nap`。[[reference/prefabs/molebat#索敌打盹与战利品|裸鼹蝠]]结束打盹时，如果实体仍在模拟更新且没有清巢计时，就排 33 帧后设置清巢标志。清理状态第 12 帧向仍有效的巢发 `suckedup`。巢收到事件后退出存档、关闭点击和挖掘，吸入动画结束即删除。醒转回调遇到实体已进入模拟休眠，则直接删巢。[采用](../../../raw/current/scripts/prefabs/molebathill.lua#L48-L73) [打盹行为](../../../raw/current/scripts/brains/molebatbrain.lua#L52-L63) [动作派发](../../../raw/current/scripts/actions.lua#L3719-L3724) [醒转](../../../raw/current/scripts/prefabs/molebat.lua#L152-L171) [直接删除](../../../raw/current/scripts/prefabs/molebat.lua#L23-L28) [清巢标志](../../../raw/current/scripts/prefabs/molebat.lua#L179-L188) [清巢动作](../../../raw/current/scripts/brains/molebatbrain.lua#L12-L21) [吸入时点](../../../raw/current/scripts/stategraphs/SGmolebat.lua#L263-L286)
- **挖掘。** 一点 `DIG` 从物品池加权抽两次，两次均可抽到同一物品。池中树枝与采下的草各重 5，另有椭圆形种子、鸟粪、荧光果、月亮蘑菇、叶肉。随后查半径 5 内带 `_combat` 与 `bat`、未被排除且可见的对象，唤醒其睡眠组件，再对可设为目标的挖掘者设敌，然后删丘。[抽取池](../../../raw/current/scripts/prefabs/molebathill.lua#L12-L21) [挖掘效果](../../../raw/current/scripts/prefabs/molebathill.lua#L23-L46) [抽数](../../../raw/current/scripts/prefabs/molebathill.lua#L96-L105) [加权选择](../../../raw/current/scripts/components/lootdropper.lua#L99-L112) [重复抽取](../../../raw/current/scripts/components/lootdropper.lua#L193-L199)

## 验证记录

- 源码核验三注册与简中名、设置、占用和放出门禁、挖掘、兔洞夏季再生、裸鼹蝠回巢和清除。
- 未穷举所有布点、引擎动画时长和少数强制动作。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
