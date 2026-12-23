---
title: "风滚草（tumbleweed）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "地表风滚草生成器先释放存量，再分别计时补库存和放出，读档会重新尝试释放仍在库存中的个体。风滚草预抽三份产物，万圣夜拾取时可追加装饰，烧尽后生成灰烬。"
aliases: ["tumbleweed", "风滚草", "捡风滚草", "风滚草掉落", "风滚草刷新", "风滚草万圣夜装饰", "tumbleweedspawner", "风滚草生成器"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tumbleweed.lua", "prefabs/tumbleweedspawner.lua", "components/childspawner.lua", "components/pickable.lua", "componentutil.lua", "entityscript.lua", "map/rooms/forest/DLCrooms.lua", "tuning.lua", "languages/chinese_s.po", "map/forest_map.lua", "map/graphnode.lua", "gamelogic.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 风滚草（tumbleweed）

## 快速判断

- 风滚草是随风移动的世界采集物，构造时从一个权重池预抽三份产物。采集时在本体位置生成产物，万圣夜额外装饰在拾取当时单独判断。[抽池与次数](../../../raw/current/scripts/prefabs/tumbleweed.lua#L213-L245) [采集](../../../raw/current/scripts/prefabs/tumbleweed.lua#L108-L145)
- 采走、烧尽或因地面无效移除，本体都会发出 `detachchild`。生成器持有 `childspawner`，监听此事件处理子实体脱离。烧尽和无效地面走各自的收尾，普通抽池产物由采集回调结算。[生成器](../../../raw/current/scripts/prefabs/tumbleweedspawner.lua#L14-L24) [监听](../../../raw/current/scripts/components/childspawner.lua#L38-L43) [无效地面](../../../raw/current/scripts/prefabs/tumbleweed.lua#L87-L93) [烧尽](../../../raw/current/scripts/prefabs/tumbleweed.lua#L263-L287)

## 注册与构造

`tumbleweed` 的简中名为「风滚草」。公共端创建网络实体、角色碰撞和滚动动画，主模拟挂载 `locomotor`、`blowinwind`、`playerprox`、`inspectable`、`pickable`、可燃、蔓延与作祟组件。同厂 `tumbleweedbreakfx` 的视觉寿命见 [[reference/prefabs/shatter#生成点与宿主调用|碎裂特效]]，其归属随特效页。[注册](../../../raw/current/scripts/prefabs/tumbleweed.lua#L517-L518) [简中](../../../raw/current/scripts/languages/chinese_s.po#L353665-L353667) [公共端与移动接线](../../../raw/current/scripts/prefabs/tumbleweed.lua#L431-L473) [采集与燃烧接线](../../../raw/current/scripts/prefabs/tumbleweed.lua#L478-L512)

## 风滚草生成器

- **新世界布点。** 地表 `BGBadlands` 等房间把 `tumbleweedspawner` 列入分布权重，节点抽中后才写实体记录。地形设置 `tumbleweed` 映射到生成器，调整地图上的生成器密度，`never` 会过滤其布点。[房间样例](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L1-L20) [抽取消费](../../../raw/current/scripts/map/graphnode.lua#L449-L463) [设置映射](../../../raw/current/scripts/map/forest_map.lua#L190-L202) [倍率转换](../../../raw/current/scripts/map/forest_map.lua#L297-L304) [减量与清除](../../../raw/current/scripts/map/forest_map.lua#L914-L928)
- **实例构造。** 非联网的 `CLASSIFIED` 实体用 `childspawner` 管理 `tumbleweed`。新实例抽 4～7 个容量，初始补满库存，零延时尝试全部放出后开启常规放出。放出需要生成器仍有效、有库存且找到避开坑洞的可行走落点。失败保留库存，批量释放连续失败 3 次后退出。[工厂与注册](../../../raw/current/scripts/prefabs/tumbleweedspawner.lua#L1-L29) [容量范围](../../../raw/current/scripts/tuning.lua#L2296-L2300) [库存初始化](../../../raw/current/scripts/components/childspawner.lua#L315-L321) [位置与生成](../../../raw/current/scripts/components/childspawner.lua#L532-L576) [放出门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727) [扣库存](../../../raw/current/scripts/components/childspawner.lua#L615-L632) [批量退出](../../../raw/current/scripts/components/childspawner.lua#L758-L778)
- **持续补充。** 上限合计库存和已登记在外子实体。子实体脱离后，组件把它从外出登记移除并恢复计时检查。未满时按 1.5 天基础周期补 1 个进库存；有库存时按初始化抽出的半天～3 天基础周期放出，两个间隔都带 ±10% 随机浮动；任务按周期检查，开启 `spawnoffscreen` 允许生成器休眠时放出。[采走脱离](../../../raw/current/scripts/prefabs/tumbleweed.lua#L108-L111) [烧尽脱离](../../../raw/current/scripts/prefabs/tumbleweed.lua#L278-L283) [脱离监听](../../../raw/current/scripts/components/childspawner.lua#L38-L49) [注销](../../../raw/current/scripts/components/childspawner.lua#L739-L750) [容量合计](../../../raw/current/scripts/components/childspawner.lua#L169-L175) [间隔抽取](../../../raw/current/scripts/components/childspawner.lua#L113-L119) [浮动设置与计时](../../../raw/current/scripts/components/childspawner.lua#L153-L224) [定期检查](../../../raw/current/scripts/components/childspawner.lua#L230-L245) [离屏许可](../../../raw/current/scripts/components/childspawner.lua#L717-L727)
- **读档。** 组件读回容量、库存与计时进度，`LoadPostPass` 用已恢复的 GUID 重接在外子实体，缺失引用跳过。宿主每次构造仍排零延时释放，所以载入后会尝试放出恢复的库存，并由 `StartSpawning` 清零放出倒计时；已重接的在外实体不会从库存再复制。放出的基础周期在构造时重抽。[保存字段](../../../raw/current/scripts/components/childspawner.lua#L332-L377) [读回](../../../raw/current/scripts/components/childspawner.lua#L407-L455) [重接](../../../raw/current/scripts/components/childspawner.lua#L483-L503) [世界加载顺序](../../../raw/current/scripts/gamelogic.lua#L613-L629) [实体读数据](../../../raw/current/scripts/mainfunctions.lua#L485-L503) [清零](../../../raw/current/scripts/components/childspawner.lua#L262-L270)

## 来源与移动

- 野生风滚草的放出、补库存与读档见[风滚草生成器](#风滚草生成器)。
- 构造时如有世界风角便启动移动。之后监听 `windchange`，在唤醒状态且事件具角度与速度数据时更新 `blowinwind`。进入 `startlongaction` 时会停止移动并排一次 2～6 秒后的重启准备，重启动画结束后接回滚动。跳动任务会检查地面，无效时生成 `splash_sink` 并移除；此处使用地图视觉地面判断。[初次启动](../../../raw/current/scripts/prefabs/tumbleweed.lua#L460-L473) [风向事件](../../../raw/current/scripts/prefabs/tumbleweed.lua#L248-L261) [长动作](../../../raw/current/scripts/prefabs/tumbleweed.lua#L368-L392) [动作监听](../../../raw/current/scripts/prefabs/tumbleweed.lua#L484-L494) [复动与地面检查](../../../raw/current/scripts/prefabs/tumbleweed.lua#L87-L106) [视觉地面](../../../raw/current/scripts/entityscript.lua#L1847-L1849)

## 采集与掉落

- **三次预抽可重复。** `MakeLoot` 在主模拟构造时调用。草与树枝权重各 40，其他基础项包括种子、羽毛、宝石等。可进入池中的活体取决于相应世界开关，部分雕像草图或杂物还要求 `chessunlocks` 判为已解锁。每次用最终总权重抽取，选中项仍留在池里。[基础池](../../../raw/current/scripts/prefabs/tumbleweed.lua#L147-L184) [世界开关与解锁](../../../raw/current/scripts/prefabs/tumbleweed.lua#L185-L211) [权重算法](../../../raw/current/scripts/prefabs/tumbleweed.lua#L213-L245) [构造调用](../../../raw/current/scripts/prefabs/tumbleweed.lua#L494)
- **采集在地面结算。** `pickable` 把 `onpickup` 接为 `onpickedfn`，回调按位置生成产物与碎裂特效，随后本体由 `remove_when_picked` 移除。万圣夜开启时，先用采集者运气修正基础 10% 的装饰抽签，成功追加一件随机 [[reference/prefabs/halloween-ornaments|万圣夜装饰]]。可仇恨的活物在玩家触发时可能以采集者为目标，蜘蛛和青蛙另有角色或标签豁免。[组件时序](../../../raw/current/scripts/components/pickable.lua#L551-L579) [接线](../../../raw/current/scripts/prefabs/tumbleweed.lua#L484-L494) [生成与仇恨](../../../raw/current/scripts/prefabs/tumbleweed.lua#L108-L144) [运气判定](../../../raw/current/scripts/componentutil.lua#L2237-L2251) [装饰基础概率](../../../raw/current/scripts/tuning.lua#L2905)
- **作祟可复用掉落路径。** 回调以 `HAUNT_CHANCE_OCCASIONAL`（25%）掷中时执行 `onpickup(inst, nil)`，随后自行移除。无采集者时仍检查万圣夜，装饰抽签走基础概率，活物跳过针对采集者的仇恨分支。[作祟](../../../raw/current/scripts/prefabs/tumbleweed.lua#L423-L429) [概率](../../../raw/current/scripts/tuning.lua#L3060-L3063) [无玩家分支](../../../raw/current/scripts/prefabs/tumbleweed.lua#L108-L138) [空对象抽签](../../../raw/current/scripts/componentutil.lua#L2237-L2251)

## 烧尽与读档

烧尽立即禁采、停止物理和风吹移动并清掉先前的跳动与重启任务，1.2 秒后在原地生成灰烬及碎裂特效并移除。风滚草的存档回调记录正在燃烧或已烧尽的标志，带该标志读档时重走烧尽回调；普通掉落表会在构造时重新预抽。[烧尽与收尾](../../../raw/current/scripts/prefabs/tumbleweed.lua#L263-L322) [存读档](../../../raw/current/scripts/prefabs/tumbleweed.lua#L324-L332) [构造抽取](../../../raw/current/scripts/prefabs/tumbleweed.lua#L494)

## 验证记录

- Steam buildid 26474873 源码核验了同厂注册、生成器样例、移动、三次抽取、采集与活动、烧尽和存读档。
- Steam build 26797476 核对生成器注册、初次与读档释放、布点设置、定时补充及脱离。既有 Lua 证据字节一致，风滚草简中锚文字与行号一致。生成器以注册名定位，简中名称表无该注册键。
- 未穷举世界预设的布点、加权池总概率随设置变化的全部组合和联机动画表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
