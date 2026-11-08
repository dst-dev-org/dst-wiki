---
title: "源码更新影响说明（26474873 → 26797476）"
dst_build: "steam-buildid:26797476"
updated: "2026-11-28"
---

# 源码更新影响说明（26474873 → 26797476）

本次逐文件静态核验 8 个 Lua 变更。整个 `scripts/` 的 Git diff 为 **20 改／0 增／0 删**，其中另外 12 个文件是本地化资源（11 个 `.po` 和 1 个 `.pot`）。本地化只定点核对新火坑名称，逐语种核验留待另轮。内容级 diff 和原始文件清单位于本机 `output/diff-26474873-to-26797476.patch`、`output/diff-26474873-to-26797476-name-status.txt`。

| 快照 | 实际路径 | 核对的 BUILD |
|---|---|---|
| 旧版 | `raw/archive/build-26474873/scripts` | [26474873](../../../raw/archive/build-26474873/BUILD.txt) |
| 新版 | `raw/current/scripts` | [26797476](../../../raw/current/BUILD.txt) |

## 本轮主题

- **月亮裂隙变异任务**。瓦格斯塔夫定位后若管理器引用已被清空，首次朝向与对话跳过。[component-1](detail-components.md#component-1)
- **WX-78 HUD 时序**。压缩对象池与芯片掉落会取消原位置动画，收起回调使用捕获的坐标。[ui-1](detail-ui.md#ui-1)、[ui-2](detail-ui.md#ui-2)、[ui-3](detail-ui.md#ui-3)
- **火坑皮肤与序号**。家用炉灶 `firepit_baker` 加入注册、文案、资源和受限 build 表，插在火坑皮肤列表首位。远端制作使用该表的数值索引。[prefab-1](detail-prefabs.md#prefab-1)、[script-1](detail-scripts.md#script-1)
- **图鉴登记与显示数据**。补齐四种万圣节饰品和洞穴喷气孔地皮的图鉴 KV 键，更新库存签名、少量皮肤文案及游戏显示子版本。[script-4](detail-scripts.md#script-4)、[script-6](detail-scripts.md#script-6)、[script-8](detail-scripts.md#script-8)、[script-9](detail-scripts.md#script-9)

## 适配检查清单

| 如果模组这样接入 | 判断与动作 |
|---|---|
| 覆写瓦格斯塔夫变异 NPC 的生成、定位或首次对话 | **建议调整**。定位后取引用并判空，包装结束也允许不存在 NPC。[component-1](detail-components.md#component-1) |
| 覆写 WX-78 HUD 芯片回收、压缩或关闭动画，或依赖原 `MoveTo` 完成回调 | **建议调整**。保留取消与关闭坐标捕获，把所需清理移到实际仍会执行的阶段。[ui-1](detail-ui.md#ui-1)、[ui-2](detail-ui.md#ui-2)、[ui-3](detail-ui.md#ui-3) |
| 火坑皮肤使用硬编码序号、跨版持久化旧序号或自行转发数字 RPC | **必须适配**。用皮肤键重算序号或迁移旧序号，两端使用同一映射。[script-1](detail-scripts.md#script-1) |
| 火坑皮肤有静态枚举、资产白名单、文案表或自建库存注册 | **建议调整**。纳入 `firepit_baker` 对应项目，保留现有拥有权门禁。[prefab-1](detail-prefabs.md#prefab-1)、[script-2](detail-scripts.md#script-2)、[script-3](detail-scripts.md#script-3)、[script-5](detail-scripts.md#script-5) |
| 使用旧护符英文文案、库存签名字面值或旧游戏显示版本做精确匹配 | **必须适配**。更新预期，适用时改按稳定键或目标登记内容判断。[script-4](detail-scripts.md#script-4)、[script-8](detail-scripts.md#script-8)、[script-9](detail-scripts.md#script-9) |
| 手工维护图鉴 KV 键白名单或分桶 | **建议调整**。纳入五个补登键，按现有哈希规则选桶。[script-6](detail-scripts.md#script-6) |

## 分类导航

| 明细 | 文件数 | 建议检索词 |
|---|---:|---|
| [组件](detail-components.md) | 1 | `lunarriftmutationsmanager`、`TriggerWagstaffAppearance`、`wagstaff_npc_mutations` |
| [地图与 UI](detail-ui.md) | 1 | `upgrademodulesdisplay`、`PopModuleAtIndex`、`DropChip`、`CancelMoveTo` |
| [预制物](detail-prefabs.md) | 1 | `skinprefabs`、`firepit_baker`、`firepit_init_fn` |
| [根脚本](detail-scripts.md) | 5 | `PREFAB_SKINS_IDS`、`GetSkinName`、`AddScrapbook0Key`、`ValidateWithSignature`、`CURRENTVERSION` |

## 资源、新增与删除

- 源码树无新增或删除文件。Lua 内新增一个皮肤注册、两个动态资源声明及相关皮肤文案和受限 build 登记。
- `languages/` 的 12 个文件登记为范围外的本地化变更。单独取证的简中新皮肤键见 [script-3](detail-scripts.md#script-3)。

## Wiki 复查与核验边界

**指定范围已收尾（2026-11-28）**。8 个 Lua 文件的 14 条结论已静态核验。9 张重点与联动页完成复查，7 张定点修订并更新至 `26797476`，2 张沿用旧版结论。初筛的 191 处 Lua 锚点已全部处理，其中 4 处归重点复查-01，187 处归锚点复查-02，歧义待查为 0。[Wiki 复查清单](wiki-review.md)

合并复验覆盖 116 张页面。结构和导航通过，严格源码链接检查覆盖 7,774 处引用，0 错误、0 警告。2,328 组来源哈希对比中 2,087 组一致，241 组是保留的整文件差异（锚点复查页 239 组、研究笔记页 2 组）。

本轮范围之外仍有 38 张仅命中来源声明或无行号链接的候选、12 个本地化文件的逐项审校，以及游戏内运行验证。运行验证涉及瓦格斯塔夫休眠换对象、快速卸载时的 HUD 动画、皮肤发放和图鉴存储。

## Wiki 沿用记录

### 重点复查-01（2026-11-28）

报告快照为 `raw/archive/build-26474873/scripts`（BUILD 26474873）与 `raw/current/scripts`（BUILD 26797476）。原页标记为 26335394 的组件页另以 `raw/archive/build-26335394/scripts` 核对已引用实现。逐页匹配正文、示例和已有条目的适用条件，重点反查 NPC 休眠、HUD 冷却、双端制作 RPC、图鉴条目与存储键。沿用既有结论时核对源文件字节或变动文件内该页实际使用的区间。

| 页面 | 本批处置 | 共享依据及余项 |
|---|---|---|
| [lunarriftmutationsmanager](../../reference/components/lunarriftmutationsmanager.md) | 更新生成后判空、奖励分支和完成事件／存读档引用，升到 26797476。 | [component-1](detail-components.md#component-1)。同次纠正旧文把座狼追踪写成猎犬，以及把延长遗体时间泛化到所有新击杀。 |
| [wx78_abilitycooldowns](../../reference/components/wx78_abilitycooldowns.md) | 定点更新两处 HUD 冷却读取证据，升到 26797476。 | [ui-3](detail-ui.md#ui-3)。监听逻辑和冷却表读取沿用；移除芯片的位置动画属于 HUD 变更。 |
| [firepit](../../reference/prefabs/firepit.md) | 更新家用炉灶的实际注册、简中名、火焰偏移与序号；补齐热火坑注册范围、火鸟名键及营地索引别名，升到 26797476。 | [prefab-1](detail-prefabs.md#prefab-1)、[script-1](detail-scripts.md#script-1)、[script-3](detail-scripts.md#script-3)。燃料、烤制和存读档证据沿用。 |
| [firepit_firebird_puff_fx](../../reference/prefabs/firepit_firebird_puff_fx.md) | 重定位皮肤定义，修正原先指错的简中键，补新皮肤的独立 FX 配置边界，升到 26797476。 | [prefab-1](detail-prefabs.md#prefab-1)。火鸟正燃料门禁、等级及代理清理沿用。 |
| [playercontroller](../../reference/components/playercontroller.md) | 在建造流程索引补两路 RPC 的索引表键与火坑序号迁移条件，升到 26797476。 | [script-1](detail-scripts.md#script-1)。动作按钮和鼠标主链沿用；现有示例继续使用原接入。 |
| [builder](../../reference/components/builder.md) | 所检用法沿用；保留页级 26335394。 | [script-1](detail-scripts.md#script-1)。菜单和地点入口接收反查得到的皮肤名，页内学习、材料和放置逻辑所引文件字节相同。 |
| [halloween-ornaments](../../reference/prefabs/halloween-ornaments.md) | 补 7–10 号存储键与引擎方法门禁，升到 26797476。 | [script-6](detail-scripts.md#script-6)。原注册、获取、容器逻辑和十个简中名沿用。 |
| [turfs](../../reference/prefabs/turfs.md) | 补 `turf_vent` 图鉴存储键，澄清工厂字段与界面条目依赖，升到 26797476。 | [script-6](detail-scripts.md#script-6)。铺设、配方及部署示例沿用。 |
| [scrapbook-notes](../../reference/prefabs/scrapbook-notes.md) | 所检用法沿用；保留页级 26474873 和原基线。 | [script-6](detail-scripts.md#script-6)。六个笔记键、已引用简中区间、Note 分支与展示数据均沿用；整份库存定义及简中资源仍有两项文件级哈希差异。 |

七张修订页刷新各自的来源基线。其余页面的锚点候选保留在[原清单](wiki-review.md#lua-源码锚点复查)。本批使用 Lua 和简中键静态证据，实机与图鉴账号同步留待运行核验。

本批验收通过 9 张页的结构／导航检查，严格源码链接检查覆盖 396 处，0 错误、0 警告。7 张修订页的 97 组来源哈希对比全部一致。9 张页合查时仅研究笔记页保留表中所列两项文件级差异。

### 锚点复查-02（2026-11-28）

本批按[初筛清单](wiki-review.md#lua-源码锚点复查)核对 107 张页的 187 处旧坐标。旧新源码分别为 `raw/archive/build-26474873/scripts`（BUILD 26474873）和 `raw/current/scripts`（BUILD 26797476）。逐条比较完整旧区间、区间两侧的唯一有效上下文及页面所引的注册、数据项或函数。

| 来源 | 修正数 | 实际行号位移 |
|---|---:|---|
| `prefabs/skinprefabs.lua` | 117 | +10 |
| `prefabskins.lua` | 56 | +1 |
| `skins_defs_data.lua` | 8 | 7 处 +1，1 处 +6 |
| `components/lunarriftmutationsmanager.lua` | 3 | +2 |
| `skin_strings.lua` | 2 | +1 |
| `skin_assets.lua` | 1 | +2 |
| **合计** | **187** | 107 张页，0 处歧义待查 |

- **处置**。187 处旧新引用区间内容相同，按实际位置修正。同步 38 个带原坐标的链接文字及同条证据的 2 个内联位置。羽毛笔和告示牌页的皮肤注册没有单列在该页来源基线中，本批按旧新两版 `minisign_cawnival` 与 `minisign_cawnival_drawn` 的实名确认其对应关系。模组接入结论、页面版本与来源基线沿用原记录。补丁工具给 `trap-teeth.md` 补了末尾换行，其他文本可按行号映射逐字节还原。
- **待查**。187 处范围内无未定位或有歧义的引用。迁移预览还遇到范围外的 `easing.lua` 编码限制，两份快照中的文件字节一致。
- **校验**。107 张页结构校验与导航校验通过。严格源码链接检查覆盖 7,378 处引用，0 错误、0 警告，迁移前 168 条警告已清除。2,205 组来源哈希仍为 1,966 组一致、239 组整文件差异，前后计数一致。本批核验的是指定引用区间，整文件差异保留在原队列。未运行游戏。
- **复验数据**。逐条坐标、页面改动前哈希与源码文件哈希存于本机 `output/diff-26474873-to-26797476-anchor-review.json`。
