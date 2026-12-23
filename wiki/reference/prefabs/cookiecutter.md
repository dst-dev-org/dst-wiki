---
title: "饼干切割机（cookiecutter）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查盐池生成器的放出、补员与归巢登记，以及饼干切割机分享木食目标、钻出中漏、受击逃离与外壳掉落。"
aliases: ["cookiecutter", "Cookie Cutter", "饼干切割机", "饼干切割者", "cookiecutter_spawner", "饼干切割机刷点", "饼干切割机钻船", "饼干切割机壳掉落"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cookiecutter.lua", "prefabs/cookiecutter_spawner.lua", "map/static_layouts/brinepool1.lua", "map/tasksets/forest.lua", "components/childspawner.lua", "components/worldsettingstimer.lua", "worldsettingsutil.lua", "components/cookiecutterdrill.lua", "components/eater.lua", "components/map.lua", "components/lootdropper.lua", "entityscript.lua", "prefabs/boat.lua", "stategraphs/SGcookiecutter.lua", "tuning.lua", "worldsettings_overrides.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 饼干切割机（cookiecutter）

## 快速判断

`cookiecutter` 实显「饼干切割机」。主模拟实装[[reference/stategraphs/SGcookiecutter|切割机状态图]]和[[reference/mechanisms/ai/cookiecutterbrain|切割机行为树]]，另装[[reference/components/cookiecutterdrill|钻孔进度组件]]，默认完成阈值 3 秒。生命 100、基础伤害 20，木材食性，海上寻路允许海洋并忽略陆路。 [注册](../../../raw/current/scripts/prefabs/cookiecutter.lua#L226) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L344400-L344402) · [构造与实际装配](../../../raw/current/scripts/prefabs/cookiecutter.lua#L174-L221) · [参数](../../../raw/current/scripts/tuning.lua#L4092-L4116)

## 盐池放出、读档与归巢

- 地表盐池布景放独立的非网络生成器 `cookiecutter_spawner`，主模拟挂 [[reference/components/childspawner|巢组件]]，子体为 `cookiecutter`。简中 `STRINGS.NAMES.COOKIECUTTER_SPAWNER` 无条目，「盐池生成器」是职责描述。默认名额 7，放出与补员的基础间隔分别为 5 和 90 秒，组件的周期取样有 ±10% 浮动。世界设置可调整名额、补员周期或停用外部计时，停用时工厂将初始巢内数置零。 [地图布景](../../../raw/current/scripts/map/tasksets/forest.lua#L61-L65) · [布点实例](../../../raw/current/scripts/map/static_layouts/brinepool1.lua#L174) · [工厂](../../../raw/current/scripts/prefabs/cookiecutter_spawner.lua#L34-L66) · [注册](../../../raw/current/scripts/prefabs/cookiecutter_spawner.lua#L72) · [基础值](../../../raw/current/scripts/tuning.lua#L4112-L4122) · [周期取样](../../../raw/current/scripts/components/childspawner.lua#L113-L119) · [浮动设置](../../../raw/current/scripts/components/childspawner.lua#L153-L163) · [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1322-L1345)
- 周期放出到点时仍要过巢内名额和清醒门，休眠时可先排队；生成器唤醒另排 0.1 秒的 `ReleaseAllChildren`，休眠只取消这项延时放出。该批量调用仍要过 `CanSpawn`，连续三次生成失败就退出。落点按 2 至 12 的半径参数采样，先查可游位置，失败还会尝试通用步行落点。活体初生零延时若脚下是视觉陆地则移除；名额与所有权在成功生成子体时就已更新。 [唤醒与休眠](../../../raw/current/scripts/prefabs/cookiecutter_spawner.lua#L12-L28) · [周期派发](../../../raw/current/scripts/worldsettingsutil.lua#L34-L59) · [排队处理](../../../raw/current/scripts/components/childspawner.lua#L579-L596) · [放出门与失败上限](../../../raw/current/scripts/components/childspawner.lua#L717-L778) · [落点](../../../raw/current/scripts/components/childspawner.lua#L532-L552) · [成功后登记](../../../raw/current/scripts/components/childspawner.lua#L615-L632) · [初生检查](../../../raw/current/scripts/prefabs/cookiecutter.lua#L106-L114) · [初生接线](../../../raw/current/scripts/prefabs/cookiecutter.lua#L207-L221)
- 巢组件保存巢内数与巢外 GUID，读档后置阶段只接回仍能解析的 GUID。生成器的 `OnPreLoad` 会为只存旧巢计时字段的存档补世界计时数据。子体读档后取消原初生任务并重查视觉地面，附近有可见船候选时尝试带迁位参数的 `resurface`。归巢要求子体仍在家实体的巢外登记，成功则移除子体并补回巢内名额。有巢组件但登记不符时，无移除后备。若家不存在或已没巢组件，本体直接移除。 [巢存档](../../../raw/current/scripts/components/childspawner.lua#L332-L345) · [巢内数恢复](../../../raw/current/scripts/components/childspawner.lua#L434-L442) · [接回 GUID](../../../raw/current/scripts/components/childspawner.lua#L457-L503) · [旧档迁移](../../../raw/current/scripts/prefabs/cookiecutter_spawner.lua#L30-L32) [迁移条件](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85) [外部计时读档](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L203) · [子体读档](../../../raw/current/scripts/prefabs/cookiecutter.lua#L106-L141) · [归巢调用](../../../raw/current/scripts/prefabs/cookiecutter.lua#L43-L50) · [回收顺序](../../../raw/current/scripts/components/childspawner.lua#L668-L684) · [登记门](../../../raw/current/scripts/components/childspawner.lua#L701-L715) · [迁位失败](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L142-L170)

## 木食、船与受击

- 实体醒来每 0.25 秒检查一次，休眠取消该任务；钻孔、跳跃、忙碌时保持原目标。有效的查找轮次要求没在逃、没吃过或上次进食距今至少 30 秒，先在 12 内找 `wood` 或 `edible_WOOD` 标签对象，排 `INLIMBO`、燃烧与闷烧标签。带 `wood` 却没有 `boat` 的对象即使也带 `edible_WOOD` 仍被排除。非船若只有木食标签仍可入选。只对带船标签的候选允许位置有平台；候选仍要落在海洋地皮，避开视觉陆地。找不到新目标时，旧目标只须有效、距离严格小于 18 且仍过三项排除标签。5 内没有木目标且过同一觅食门的同类可直接获得这个引用，分享循环没有逐个重查距离到木目标。 [筛选与分享](../../../raw/current/scripts/prefabs/cookiecutter.lua#L52-L100) · [休眠定时](../../../raw/current/scripts/prefabs/cookiecutter.lua#L116-L128) · [海洋门](../../../raw/current/scripts/components/map.lua#L105-L109) · [严格留距](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [饱食](../../../raw/current/scripts/components/eater.lua#L63-L69) · [区间与范围](../../../raw/current/scripts/tuning.lua#L4092-L4116) · [段长](../../../raw/current/scripts/tuning.lua#L19-L20)
- 本体收到受击时，只有当前不带 `drilling`、不带 `jumping` 才清木目标、举起 `scarytocookiecutters` 并排 6 秒后结束逃离标志。再受击符合条件会取消旧时钟、重新计时。图端另处理电击、水中停步与船上反击；实体标志和攻击演出各有自己的门。 [受击标志](../../../raw/current/scripts/prefabs/cookiecutter.lua#L28-L41) · [逃离时长](../../../raw/current/scripts/tuning.lua#L4092-L4098) · [图端](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L22-L49)

## 漏水与掉落

- 钻孔后摇第 3 帧写进食时间并请求结算。组件清进度，取**该帧脚下的平台**，有才派 `spawnnewboatleak` 请求中漏。原版工厂只覆写钻孔时长，`leak_damage` 留空。[[reference/prefabs/boat#漏水生成与修补接入|船体接收端]]决定结果。木船接动态中漏，草筏与水獭窝筏的专用监听会直接扣 30 船血。 [钻孔帧](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L628-L635) · [进度结算](../../../raw/current/scripts/components/cookiecutterdrill.lua#L35-L50) · [默认字段](../../../raw/current/scripts/components/cookiecutterdrill.lua#L4-L11) · [工厂覆写](../../../raw/current/scripts/prefabs/cookiecutter.lua#L204-L208) · [木船监听](../../../raw/current/scripts/prefabs/boat.lua#L779-L780) · [动态与草筏处理](../../../raw/current/scripts/prefabs/boat.lua#L188-L233) · [草筏接线](../../../raw/current/scripts/prefabs/boat.lua#L838) · [水獭窝筏接线](../../../raw/current/scripts/prefabs/boat.lua#L1212) · [中漏扣量](../../../raw/current/scripts/tuning.lua#L4205-L4208)
- 水中、船上两种死亡状态均在入态掉表，固定一份怪物肉，两条[[reference/prefabs/shell-materials|饼干切割机壳]]分别以 50% 和 25% 基础概率抽取，可因有效施害者运气变化。因此一次死亡可以掉零至两枚壳。 [战利品表](../../../raw/current/scripts/prefabs/cookiecutter.lua#L21-L26) · [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [逐项判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) · [两个死亡状态](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L211-L239)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。新选木食目标时带 wood 的候选还须有 boat，单带 edible_WOOD 的非船仍可过海面检查。仅静态核对，未实机测试。
- Steam build 26797476 静态核对盐池生成、放出门、存档回连与归巢，并对照旧版核对既有木目标、受击、成漏和掉表的来源及译名。未枚举所有盐池布景、船变体或海战交错情况，未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
