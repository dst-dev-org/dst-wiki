---
title: "纯粹虚影（alterguardian_phase1_lunarrift_gestalt）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "天体仇灵到达最低生命时崩解，短暂露出三级纯粹虚影。及时捕获使仇灵结算掉落并把捕获机换成三级装载态，超时则收回虚影并再生。"
aliases: ["alterguardian_phase1_lunarrift_gestalt", "纯粹虚影", "纯粹虚影怎么捕获", "天体仇灵纯粹虚影", "天体仇灵复活", "三级虚影"]
tags: [prefab, creature, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/alterguardian_phase1.lua", "stategraphs/SGalterguardian_phase1.lua", "components/gestaltcapturable.lua", "components/gestaltcage.lua", "components/health.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 纯粹虚影（alterguardian_phase1_lunarrift_gestalt）

## 快速判断

- [[reference/prefabs/alterguardian_phase1#天体仇灵的出场与捕获|天体仇灵]]崩解后，纯粹虚影先脱离宿主，再开启三级捕获。此时用 [[reference/prefabs/gestalt-cage#捕获使用与部署|幻灵捕获机]] 近身捕获可终结仇灵复活流程。窗口到期走重新组装和回血。[崩解释放](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L793-L837) [三级构造](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L737-L745) [捕获门禁](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37) [再生](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L897-L945)

## 注册、实显与宿主

`alterguardian_phase1_lunarrift_gestalt` 的实际基础名「纯粹虚影」来自自己的 `NAMES` 键。工厂与释放状态沿用常规 Prefab 命名路径。共享母厂的 `alterguardian_phase1_lunarrift` 则用自身的「天体仇灵」键。虚影的动画皮肤与图鉴配置只决定外观。纯粹虚影无湿名前缀，自身不存档；主模拟挂 `inspectable` 和初始关着的三级捕获组件。非专服端还构造三层本地跟随效果。[两个注册](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L752-L754) [两个译名](../../../raw/current/scripts/languages/chinese_s.po#L341270-L341277) [Prefab 命名获取](../../../raw/current/scripts/entityscript.lua#L687-L692) [注册名取键](../../../raw/current/scripts/entityscript.lua#L840-L849) [外观、本地层与组件](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L692-L745)

## 崩解、读档与捕获窗口

天体仇灵最低生命为 1。最低生命事件在有正数最低生命门槛且不处于已倒地状态时进入 `death_lunar`。此时立即创建虚影并父挂。第 38 帧分离、移到宿主所在位置并恢复可点，第 42 帧才标记可捕获。崩解动画结束后进入等待环。仇灵读档时若生命已在最低值且未标死，则直接进等待环，在原位重建一个已启用捕获的虚影。[最小生命](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L615-L627) [最低生命事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L145-L149) [生成与开窗](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L793-L837) [读档分支](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L600-L607) [等待环重建](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L853-L879)

等待环按第几次进入取 8、10、12、14、16 秒的基准，后续沿用末档，再按动画长度四舍五入成整轮。该计时从进入等待环起算，崩解第 42 帧已可开始捕获。等待次数只记在状态图内存。最低生命读档重建等待环时，从首档重新起完整计时。捕获组件开关同步控制 `gestaltcapturable` 标签。实际收取要求目标仍有效、到施用者的距离通过 1 单位检查且组件仍启用。[等待环计时](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L881-L886) [存读字段](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L596-L607) [时间表](../../../raw/current/scripts/tuning.lua#L8843) [捕获开关](../../../raw/current/scripts/components/gestaltcapturable.lua#L1-L4) [实际收取门禁](../../../raw/current/scripts/components/gestaltcage.lua#L10-L20)

## 捕获结算与超时再生

- **成功捕获。** 捕获组件先读等级，再调用虚影的捕获回调。虚影让宿主进 `captured`，提前退出崩解或等待状态会清理虚影。宿主此时掉落自己的战利品并进入淡出，捕获组件则移除空捕获机，生成 `gestalt_cage_filled3`。[捕获机结算](../../../raw/current/scripts/components/gestaltcage.lua#L19-L37) [目标回调](../../../raw/current/scripts/components/gestaltcapturable.lua#L98-L107) [宿主切换](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L647-L652) [崩解退出](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L840-L850) [等待退出](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L902-L918) [战利品与淡出](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L949-L963)
- **窗口超时。** 等待环先禁用捕获、隐藏交互并把虚影重新父挂，宿主与虚影同播重组。宿主将生命至少恢复到 25%，并挂上每 2 秒回 200 的生命再生。宿主收到 `attacked` 时撤下该再生来源，生命存档也只保留生命数值等健康字段。退出重组时移除虚影。宿主移除也会清理仍挂在当前状态记录中的虚影。[超时及重挂](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L897-L918) [重组](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L920-L946) [回血调值](../../../raw/current/scripts/tuning.lua#L8844-L8846) [受击撤回再生源](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L158-L162) [受击监听](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L478-L482) [生命存档字段](../../../raw/current/scripts/components/health.lua#L155-L162) [宿主移除处理](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L609-L613)

## 验证记录

- 已按 Steam build 26474873 静态核对本注册、基础名、仇灵崩解与读档重建、捕获窗口、装笼及超时清理。仇灵整场战斗、装填后的瓦格斯塔夫流程和网络演出未作运行核验。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
