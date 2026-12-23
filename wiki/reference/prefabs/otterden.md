---
title: "水獭掠夺者窝点（otterden）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "草筏生成水獭掠夺者窝点。归巢和休眠可补充藏品，搜索前先尝试放出水獭。死亡先掉可掉的藏品，直接烧尽会移除仍留在窝里的藏品。两路均结算共享掉落，宿主草筏尚存时可生成拆毁态。"
aliases: ["otterden", "otterden_dead", "水獭掠夺者窝点", "拆毁的水獭掠夺者窝点", "水獭窝搜索", "水獭窝掉落", "水獭窝惊动水獭"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/otterden.lua", "prefabs/boat.lua", "components/childspawner.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/searchable.lua", "components/lootdropper.lua", "components/health.lua", "components/burnable.lua", "map/rooms/forest/terrain_ocean.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 水獭掠夺者窝点（otterden）

## 快速判断

- 窝点在水獭草筏上生成。回巢水獭能转交背包，窝在非冬季休眠时也可能攒藏品。翻找走普通采摘动作的搜索分支，先尝试放水獭应对，再从首个有物的槽取一件。[草筏初始化](../../../raw/current/scripts/prefabs/boat.lua#L1102-L1112) [归巢转存](../../../raw/current/scripts/prefabs/otterden.lua#L81-L95) [休眠攒物](../../../raw/current/scripts/prefabs/otterden.lua#L256-L279) [翻找](../../../raw/current/scripts/prefabs/otterden.lua#L145-L180)

## 水獭掠夺者窝点

`otterden` 的实显为「水獭掠夺者窝点」。海岸海域房间可放 `boat_otterden`，草筏初始化在自身位置生成窝，登记引用和已生成标志。主模拟给窝挂 350 生命和 4 个库存格，水獭掠夺者的普通巢池容量为 2。放出基准 90 秒、补员基准 6 个世界日，世界设置接管周期。[注册](../../../raw/current/scripts/prefabs/otterden.lua#L471) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349490-L349492) [水獭译名](../../../raw/current/scripts/languages/chinese_s.po#L349485-L349487) [海域](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L15-L25) [草筏生窝](../../../raw/current/scripts/prefabs/boat.lua#L1102-L1112) [巢池与组件](../../../raw/current/scripts/prefabs/otterden.lua#L343-L386) [默认调值](../../../raw/current/scripts/tuning.lua#L8266-L8270) [时间基准](../../../raw/current/scripts/tuning.lua#L19-L20)。水獭掠夺者本体见 [[reference/prefabs/otter|水獭掠夺者]]。

### 居住与翻找

- **放出与惊动。** 周期放出监听 `iscavenight`，一般生成另拒绝夜晚或冬季。翻找和窝点被击都设置临时强制标志来绕过这个时段条件，仍须通过巢内数量、清醒和宿主存活等门禁。点燃时给已经在外的水獭建议目标并尝试放出余下子体，划动草筏也会向外出子体建议划船者为目标。[强制标记](../../../raw/current/scripts/prefabs/otterden.lua#L45-L51) [平时与被击](../../../raw/current/scripts/prefabs/otterden.lua#L122-L137) [昼夜回调](../../../raw/current/scripts/prefabs/otterden.lua#L248-L254) [生成门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L633) [库存与宿主门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L737) [点燃](../../../raw/current/scripts/prefabs/otterden.lua#L183-L193) [摇动事件](../../../raw/current/scripts/prefabs/boat.lua#L1028-L1029) [外出者反应](../../../raw/current/scripts/prefabs/otterden.lua#L239-L246)
- **藏品来源。** 水獭回家时，窝未满会尝试接收水獭背包，满时水獭把物品放下。窝实体在非冬季休眠时计时，每次到期若有空位，从宿主表加权选一件入库。槽满则从表内品种的未满堆叠中择一加一件；无可追加的堆叠会停止续排。醒来撤休眠计时，睡着期间进入冬季也停。默认计时基准为 1200 秒，由秋长、整日秒数及库存格数算出。[归巢](../../../raw/current/scripts/prefabs/otterden.lua#L81-L95) [表与入库](../../../raw/current/scripts/prefabs/otterden.lua#L16-L27) [满座处理](../../../raw/current/scripts/prefabs/otterden.lua#L53-L78) [计时和冬季](../../../raw/current/scripts/prefabs/otterden.lua#L256-L279) [续排](../../../raw/current/scripts/prefabs/otterden.lua#L287-L306) [秋长](../../../raw/current/scripts/tuning.lua#L2238)
- **翻找结果。** 窝收到入物事件且有藏品时开放搜索。普通 `PICK` 候选读取 `searchable` 标签并过滤 `fire`／`intense`。动作提交时，`Search` 查 `canbesearched` 和 `caninteractwith`，不再查这两个标签。进入窝的回调后，先尝试放水獭，再取库存首项。堆叠品拆一件，有库存组件就尝试交给翻找者，没有才由窝放下。取空后撤搜索。[显示条件](../../../raw/current/scripts/prefabs/otterden.lua#L213-L237) [候选](../../../raw/current/scripts/componentactions.lua#L785-L789) [执行](../../../raw/current/scripts/actions.lua#L1934-L1954) [组件标签](../../../raw/current/scripts/components/searchable.lua#L1-L3) [执行门禁](../../../raw/current/scripts/components/searchable.lua#L44-L52) [搜索回调](../../../raw/current/scripts/prefabs/otterden.lua#L146-L180) [交付溢出](../../../raw/current/scripts/components/inventory.lua#L1166-L1188)

## 拆毁的水獭掠夺者窝点

死亡与烧尽接同一清理回调：撤碰撞、尝试放出子体、结算共享掉落、移除窝。普通未烧的掉表固定给两件海带叶，另对一件海带叶掷 0.75、对两份 [[reference/prefabs/boat-patches|海带补丁]] 分别掷 0.75／0.50、对两份 [[reference/prefabs/barnacle|藤壶]] 分别掷 0.50／0.25，均为基础概率。着火或烧焦时还经过通用燃烧掉落替换。真正死亡后巢的存活门禁会拦下普通和紧急放出。[清理回调](../../../raw/current/scripts/prefabs/otterden.lua#L196-L211) [接线](../../../raw/current/scripts/prefabs/otterden.lua#L381-L407) [共享掉表](../../../raw/current/scripts/prefabs/otterden.lua#L32-L41) [海带叶译名](../../../raw/current/scripts/languages/chinese_s.po#L346955-L346957) [掉落判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [烧毁换表](../../../raw/current/scripts/components/lootdropper.lua#L415-L444) [巢居存活门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L737)

藏品走另一条链。生命归零发 `death`，库存监听先执行 `DropEverything(true)`，只掉该接口允许掉下的库存。直接烧尽时，可燃组件发 `onburnt` 并调用窝的清理回调，未触发库存的死亡监听。此时仍以窝为父实体的库存随窝移除。[生命事件](../../../raw/current/scripts/components/health.lua#L584-L591) [库存死亡处理](../../../raw/current/scripts/components/inventory.lua#L4-L8) [注册监听](../../../raw/current/scripts/components/inventory.lua#L59-L60) [窝接线顺序](../../../raw/current/scripts/prefabs/otterden.lua#L377-L405) [监听追加](../../../raw/current/scripts/entityscript.lua#L1198-L1222) [调用顺序](../../../raw/current/scripts/entityscript.lua#L1312-L1326) [掉落限制](../../../raw/current/scripts/components/inventory.lua#L1885-L1897) [烧尽入口](../../../raw/current/scripts/components/burnable.lua#L291-L299) [入库父挂](../../../raw/current/scripts/components/inventoryitem.lua#L348-L354) [移除子实体](../../../raw/current/scripts/entityscript.lua#L1787-L1792)

只有当前平台仍有生命组件且未死，才原地生成实显为「拆毁的水獭掠夺者窝点」的 `otterden_dead`。拆毁态初始化通知草筏，草筏把它登记进船体漏水表现清单；读档后按追踪引用恢复登记。草筏存储窝已生成标记，初始化依该标记防止凭空重建活窝。[生成门禁](../../../raw/current/scripts/prefabs/otterden.lua#L204-L210) [拆毁态注册与通知](../../../raw/current/scripts/prefabs/otterden.lua#L424-L428) [注册](../../../raw/current/scripts/prefabs/otterden.lua#L472) [拆毁态译名](../../../raw/current/scripts/languages/chinese_s.po#L349495-L349497) [草筏登记和读档](../../../raw/current/scripts/prefabs/boat.lua#L1102-L1147)

## 验证记录

- Steam build 26474873 源码核对活窝与拆毁态、草筏接线、生成门禁、库存搜取与休眠周期、毁坏处理。
- 未核全部海域布点、子体寻路和草筏漏水表现细节。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
