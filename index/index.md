---
title: DST Wiki 导航
created: 2026-10-10
updated: 2026-12-12
type: index
tags: [overview]
---

# DST Wiki 导航

任务骨架从 cookbook 进入，机制与接口从 reference 进入；已知名称可直接查页或章节，跳过导航。页面适用版本与验证范围见各页记录。

## 按需求进入

| 需求 | 入口 |
|---|---|
| 模组起步、物品装备、角色技能、世界生成与事件、联机同步、界面与兼容排查 | [[index/cookbook/index|cookbook 场景]] |
| 查组件、原版 Prefab、API 与内部机制 | [[index/reference/index|机制与接口参考]] |
| 浏览原版直接接入量较高的组件 | [[index/reference/components/index#原版接入量-top-30|组件 Top 30]] |

## Top 30 高频入口

按模组起步、物品／装备、组件机制与 modinfo 配置等实际开发需求人工精选，维护日期 2026-10-17；暂无查询频率统计。最多 30 条，不要求填满，已知名称可直接查页。

- 新建模组、全局代理与加载验证 → [[cookbook/mod-starter]]
- 新增可拾取物品、注册与图标 → [[cookbook/new-item]]
- 新增手部装备、持握与加速 → [[cookbook/equipment/hand]]
- 新增身体护甲、减伤与耐久 → [[cookbook/equipment/body-armor]]
- 新增头部装备、帽子与头盔 → [[cookbook/equipment/head]]
- 可拾取物品、图标与持有者回调 → [[reference/components/inventoryitem]]
- 物品堆叠、拆分与合并 → [[reference/components/stackable]]
- 工具按次消耗与耗尽回调 → [[reference/components/finiteuses]]
- 砍树／攻击耐久消耗倍率 → [[reference/components/efficientuser]]
- 人物工作量倍率与砍树效率 → [[reference/components/workmultiplier]]
- 装备回调、加速与精神贡献 → [[reference/components/equippable]]
- 生命上限、回血与再生 → [[reference/components/health]]
- 攻击伤害与受击入口 → [[reference/components/combat]]
- 容器格子、过滤与转移 → [[reference/components/container]]
- 角色湿度、持续干燥与防雨 → [[reference/components/moisture]]
- 冰杖冻结、抗性与解冻 → [[reference/components/freezable]]
- 人物体温、物品恒温与自然换热 → [[reference/components/temperature]]
- 食物类型与三维收益 → [[reference/components/edible]]
- 状态效果／Buff 的施加与撤销 → [[reference/components/debuffable]]
- 精神值与持续贡献 → [[reference/components/sanity]]
- 额外掉落与掉落表 → [[reference/components/lootdropper]]
- modinfo 配置项与读取 → [[reference/api/modinfo/configuration]]
