---
title: "毒菌蟾蜍的蘑菇帽与洞"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴的毒菌蟾蜍蘑菇帽长出后可砍出首领。帽子吸收中毒金丝雀爆毒会暂时变暗，若生成时仍为暗态则叫出悲惨的毒菌蟾蜍。"
aliases: ["toadstool_cap", "毒菌蟾蜍的蘑菇帽", "毒菌蟾蜍帽", "毒菌蟾蜍洞", "悲惨的毒菌蟾蜍帽", "毒菌蟾蜍怎么召唤", "蘑菇帽怎么变暗", "悲惨的毒菌蟾蜍怎么召唤"]
tags: [prefab, mechanism, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/toadstool_cap.lua", "components/toadstoolspawner.lua", "components/workable.lua", "components/timer.lua", "stategraphs/SGcanarypoisoned.lua", "map/static_layouts/toadstool_arena.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 毒菌蟾蜍的蘑菇帽与洞

## 快速判断

- 长好的蘑菇帽可砍出首领，砍尽后在生成时读取暗态。见[毒菌蟾蜍帽](#毒菌蟾蜍帽)与[吸毒与变暗](#吸毒与变暗)。出场后的血量阶段、孢子帽强化与掉落见[[reference/prefabs/toadstool|毒菌蟾蜍与悲惨的毒菌蟾蜍]]。
- 死亡后由世界计时选点，首领直接移除则可在原处很快回长。见[再生与重新叫出首领](#再生与重新叫出首领)。

## 毒菌蟾蜍帽

`toadstool_cap` 是洞穴竞技场的布景生成点。它的实显随状态改变。空洞为「洞」，普通帽为「毒菌蟾蜍」，暗帽为「悲惨的毒菌蟾蜍」。内部分空洞、埋地帽和长出帽三态。长出动画完成后才添加 3 点砍伐工作量，填充世界或休眠时可直接设成长好。砍尽关闭继续砍伐，若正在播受击动画就等它结束再生成首领。实际生成时按当时的暗标志选择首领，帽子退回洞并清暗态。[注册](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L377)、[竞技场布置](../../../raw/current/scripts/map/static_layouts/toadstool_arena.lua#L114-L121)、[普通名](../../../raw/current/scripts/languages/chinese_s.po#L353230-L353232)、[暗名](../../../raw/current/scripts/languages/chinese_s.po#L353235-L353237)、[洞名](../../../raw/current/scripts/languages/chinese_s.po#L353245-L353247)、[显示和状态](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L176-L232)、[砍伐动作](../../../raw/current/scripts/components/workable.lua#L27-L39)、[砍完及生成](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L122-L154)

## 吸毒与变暗

[[reference/prefabs/canary-poisoned#爆毒分支|中毒金丝雀的爆毒]]在对应动画第 52 帧推送 `poisonburst`，范围 3，目标需有 `absorbpoison`。帽子只在非空洞状态监听。吸收把帽染成暗态并更换地图标记，暗态基准为一个完整世界日（480 秒）。再吸收时，新计时取剩余和 480 秒的较大值。计时到期恢复普通帽，睡眠时只换状态，清醒时可叠加[[reference/prefabs/toadstool_cap_absorbfx|吸收或复原的附着演出]]。计时组件保存余时，读档中仍有暗计时且处于非空洞状态才还原暗态。[爆毒标签](../../../raw/current/scripts/stategraphs/SGcanarypoisoned.lua#L3)、[爆毒时点和范围](../../../raw/current/scripts/stategraphs/SGcanarypoisoned.lua#L256-L270)、[吸收标签](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L284-L285)、[变暗、复原与重复吸收](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L51-L95)、[离开洞和回到洞](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L163-L203)、[一天长度](../../../raw/current/scripts/tuning.lua#L19-L20)、[整日常量](../../../raw/current/scripts/tuning.lua#L63)、[帽读档](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L234-L255)、[计时存读](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 再生与重新叫出首领

- 首领**死亡**时，帽解除对该首领的移除监听并通知世界。所有登记点都没有帽或在册首领时，世界进入再生，默认 20 个世界日，世界设置可改时长或停用。到期仍没有已占用生成点时，从登记的生成点随机选一处长出帽。[死亡接线](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L104-L118)、[占用判定](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L257-L263)、[世界判定和随机选点](../../../raw/current/scripts/components/toadstoolspawner.lua#L31-L63)、[死亡后的世界表](../../../raw/current/scripts/components/toadstoolspawner.lua#L69-L87)、[默认设置](../../../raw/current/scripts/tuning.lua#L2449-L2451)、[可改档位](../../../raw/current/scripts/worldsettings_overrides.lua#L284-L307)、[接入设置](../../../raw/current/scripts/components/toadstoolspawner.lua#L123-L137)
- 被跟踪的首领在仍为空洞时**未走死亡回调便移除**，原处排 2 至不足 3 秒的局部回长。原为悲惨型时走暗帽回长，并即时重开一个整日的暗态。首领另外长出的[[reference/prefabs/mushroom-sprouts#生成与强化阶段|孢子帽]]是战斗里的强化物，有自己的生成与联动。[局部排程](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L104-L117)、[到期分支](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L163-L174)

## 验证记录

- 2026-11-21 源码审阅（Steam build 26474873）。核对注册、三个实显、砍伐召唤、爆毒与读档、死亡及移除的再生分支。
- 未展开首领战斗、洞穴其他地标或各设置的游戏内时长。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
