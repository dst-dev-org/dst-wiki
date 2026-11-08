---
title: 设施、环境与仪表状态图
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 设施、环境与仪表状态图

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/stategraphs/SGbalatro_machine|小丑状态图]] | 查小丑招呼玩家的距离、冷却与奖励说话入口 | SGbalatro_machine、小丑招呼冷却 / active |
| [[reference/stategraphs/SGboatmeter|船只仪表状态图]] | 查 HUD 仪表开合、立即关闭和漏水箭头更新 | SGboatmeter、船只仪表开合、漏水箭头 / active |
| [[reference/stategraphs/SGcharlie_stage_post|舞台幕布与旁白状态图]] | 查舞台开合、旁白语气、说话打断与插曲收尾 | SGcharlie_stage_post、舞台旁白、幕布开合 / active |
| [[reference/stategraphs/SGfarmplow|耕地机状态图的挂载边界]] | 辨别未见挂载的钻孔图与耕地机实际使用的组件计时器 | SGfarmplow、耕地机钻孔计时 / active |
| [[reference/stategraphs/SGfissure|裂缝状态图的默认态与挂载边界]] | 查缺失的默认态，并定位梦魇裂缝实际使用的相位回调 | SGfissure、裂缝开关状态 / active |
| [[reference/stategraphs/SGwave_med|海面波浪的两份状态图]] | 辨别 wave_med 实挂的 SGwave 与未见挂载的 SGwave_med，查退浪时点 | SGwave_med、退浪超时 / active |

返回 [[index/reference/stategraphs/index|生物状态图]]。
