---
title: 烹饪 API 索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# 烹饪 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/cooking/add-ingredient-values|AddIngredientValues 注册烹饪食材]] | 在 `modmain.lua` 按烹饪食材键登记锅料，通常用 Prefab 名，有别名时用映射目标。三种烹饪锅在双端投料时查资格，主模拟开煮时汇总食材值。 | 让自定义食材下锅、自定义物品放进烹饪锅、给物品添加锅料数值、修改食材标签值、锅不收自定义食材、食材下锅但煮不出目标料理 / active |
| [[reference/api/cooking/add-cooker-recipe|AddCookerRecipe 注册锅料理配方]] | 在 `modmain.lua` 按锅具 Prefab 登记料理的判定与产物，主模拟开煮时按优先级和权重选方，收取时生成已注册成品。 | 新增烹饪锅配方、自定义锅料理、修改原版锅料理配方、让普通锅煮沃利专属料理、配方登记了但煮不出料理、模组料理不显示在烹饪指南 / active |

返回 [[index/reference/api/index|API]]。
