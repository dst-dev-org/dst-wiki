---
title: 装备场景导航
created: 2026-10-11
updated: 2026-12-12
type: index
tags: [overview]
---

# 装备场景导航

按手部装备、身体护甲、头部装备、护符与服装、远程与法术武器的组装差异选择骨架。头盔可从头部装备扩展减伤，护符和服装先确认实际占用的槽位。自带容器的背包从上一级 [[index/cookbook/index|场景导航]] 进入。

已知类别或检索命中时直接读取目标页，无需先读本导航；已有模组沿用注册约定。只改数值／回调时直接查 [[reference/components/equippable|装备机制]] 及所需组件；多装备栏兼容按实际版本、配置和回调核验，不由类别名称推断。

| 入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[cookbook/equipment/hand|新增手部装备]] | 在已有模组注册手持物，接入持握外观、穿脱回调与装备加速，再按需扩展武器／工具／技能 | 手持物、法杖／武器／工具骨架；active／source-reviewed |
| [[cookbook/equipment/body-armor|新增身体护甲]] | BODY 槽、普通伤害吸收与受击耐久，穿脱显示可选，再按需扩展修复／位面防御 | 身体装备、无穿戴外观护甲；active／source-reviewed |
| [[cookbook/equipment/head|新增头部装备]] | HEAD 槽帽子、头发／头部显示恢复与精神基础贡献，穿戴图可选；头盔与护目镜按需扩展 | 帽子／头盔／护目镜骨架、无穿戴外观帽子；active／source-reviewed |
| [[cookbook/equipment/amulet-and-clothing|新增护符与服装]] | 默认共用 BODY，穿戴耗能、卸装停耗与耗尽移除，按需接入精神贡献、保温、防雨和已有颈槽 | 护符、服装、NECK 槽、穿戴消耗、多装备栏兼容；active／source-reviewed |
| [[cookbook/equipment/ranged-and-magic-weapons|新增远程武器与施法法杖]] | 用三把手持物分别接入追踪弹普攻、指向治疗和选地抛射群疗，区分攻击耐久、发射耗弹与施法冷却 | 远程武器骨架、投射物武器、指向施法、地面范围施法、法杖冷却；active／source-reviewed |

返回 [[index/cookbook/index|场景导航]]。
