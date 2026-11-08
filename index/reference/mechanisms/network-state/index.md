---
title: 网络状态同步与实体生命周期
created: 2026-12-05
updated: 2026-12-05
type: index
tags: [overview]
---

# 网络状态同步与实体生命周期

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/network-state/axe-durability|普通斧头的耐久怎样显示在持有者的物品栏]] | 查普通斧头的远端装备格首次如何读到当前耐久、砍击后如何刷新，以及韦斯第二次砍击仍显示 99% 的原因。 | 斧头砍了耐久没变、远端装备格显示旧耐久、percentuseddirty、DeserializeUsage / active |
| [[reference/mechanisms/network-state/axe-owner-transfer|普通斧头转手后怎样查询持有者和耐久]] | 查普通斧头从 A 主栏丢到地上再进 B 主栏时，怎样核对主模拟的 owner、独立客户端的旧槽和新槽、旧引用，以及新格耐久的首读与补读。 | 斧头丢下再拾起、物品换持有者、原持有者的旧引用、拾起后查看耐久 / active |
| [[reference/mechanisms/network-state/chest-listener-lifetime|普通箱子关箱后，哪些监听和引用会清掉]] | 查普通箱子关闭面板、远端槽位解绑与重新挂接，以及移除组件或箱体时各自的清理。 | 箱子关闭后旧监听、箱子面板关了但槽位读不到、DetachOpener、DetachClassified / active |
| [[reference/mechanisms/network-state/chest-slot-transfer-confirmation|普通箱子取出一格后，客户端怎样确认转移结果]] | 查远端玩家从已打开的普通箱子整格取物到空主栏时，怎样核对本地预览、主模拟写槽和同步后的读数，以及执行 RPC 时玩家仍不在源箱打开名单为何会跳过转移。 | 箱子物品转移确认、箱格转主栏、取出物品后主栏又变空、MoveItemFromAllOfSlot / active |
| [[reference/mechanisms/network-state/axe-durability-save-load|普通斧头退出读档后怎样恢复耐久]] | 查普通斧头随玩家主物品栏读档时，怎样从 `uses` 恢复剩余次数、缺字段时怎样沿用构造值，以及持有者的物品格怎样重新取得耐久。 | 斧头读档耐久、退出重进后物品耐久、剩余次数存档、finiteuses.uses / active |
| [[reference/mechanisms/network-state/saved-entity-reference-rebind|两个实体读档后怎样恢复关联]] | 查地面眼骨和切斯特进世界存档后如何凭旧 ID 重绑，以及目标缺项时如何跳过登记并按标签查找。 | 两个实体读档后失去关联、存档实体引用、眼骨读档失去切斯特、newents、LoadPostPass / active |
| [[reference/mechanisms/network-state/axe-durability-shard-migration|普通斧头随玩家从地表进洞穴后怎样接续耐久]] | 查普通斧头随玩家从地表进洞穴时，主栏记录怎样交出，洞穴端怎样用 `uses` 恢复剩余次数，以及持有者格面何时能重读。 | 进洞后斧头耐久、地表到洞穴随身物品、主物品栏跨分片、StartMigration / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
