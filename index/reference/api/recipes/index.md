---
title: 制作配方 API 索引
created: 2026-12-03
updated: 2026-12-03
type: index
tags: [overview]
---

# 制作配方 API

| 页面入口 | 开发用途 | 别名 / 状态 |
|---|---|---|
| [[reference/api/recipes/add-recipe-2|AddRecipe2 注册制作配方]] | 用独立配方名为已有或自定义 Prefab 添加制作入口、追加制作栏分类，排查配方不显示或无法制作。 | AddRecipe2、注册配方、新增制作配方、给已有物品添加配方、制作栏配方分类、配方注册了但不显示、配方能看到但不能制作、配方名与产物名 / active |
| [[reference/api/recipes/add-character-recipe|AddCharacterRecipe 注册角色专属配方]] | 按标签或已激活技能限制制作。任一正向配置字段非 nil 时默认归冒险家物品，两项均缺省时归模组物品。 | AddCharacterRecipe、角色专属配方、冒险家物品、builder_tag、builder_skill、技能解锁制作配方 / active |
| [[reference/api/recipes/add-deconstruct-recipe|AddDeconstructRecipe 注册拆解返料]] | 按目标 Prefab 登记返料并覆盖同键记录，分别说明拆解魔杖和读取配方的锤拆如何结算。 | AddDeconstructRecipe、拆解配方、解构配方、拆解魔杖返料、绿杖返料、锤拆返料 / active |
| [[reference/api/recipes/add-recipe-filter|AddRecipeFilter 与 AddRecipeToFilter 组织制作栏分类]] | 在客户端制作栏构造前登记自定义分类，用精确键添加配方，并排查分类按钮或配方条目缺失。 | AddRecipeFilter、AddRecipeToFilter、添加制作栏分类、给原版配方添加分类、制作栏分类按钮不显示、制作栏分类里没有配方 / active |
| [[reference/api/recipes/add-recipe-post-init|AddRecipePostInit 配方 Hook]] | 修改已登记的具名配方。使用 AddRecipePostInitAny 按名筛选后续构造，具名 Hook 在本版不会派发给后续构造的普通字符串名配方。 | AddRecipePostInit、AddRecipePostInitAny、配方 Hook、修改已有配方、调整已有配方、修改其他模组配方、配方后置回调未触发 / active |

返回 [[index/reference/api/index|API]]。
