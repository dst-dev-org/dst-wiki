# 组件明细

Steam build `26474873` → `26797476`。证据链接中的「旧」与「新」各指向本报告使用的实际快照。核验状态指 Lua 静态核验。

| 编号 | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|
| <a id="component-1"></a>component-1 | `components/lunarriftmutationsmanager.lua`（+4/−2，行为变化）。`TriggerWagstaffAppearance(ent)` 生成 `wagstaff_npc_mutations`，通过原有 `IsWagstaffSpawned()` 检查并定位后，再检查 `self.wagstaff`，有引用时才面向遗体和发起首次对话。 | 主模拟的地表世界。新种变异击杀的登记在原有旺普胜利及已有 NPC 分流之后才进入生成路径。NPC 若在定位时休眠，奖励路径会调用 `OnRewardGiven()`，三种均已登记时重置表并清空 `self.wagstaff`。此时旧代码会访问 nil，新版跳过朝向及对话。新增检查只判引用是否存在。**建议调整**：覆写生成流程时保留定位后的检查，包装时也别把返回时的 `self.wagstaff` 当作必有。**所检用法兼容**：仍有引用时照旧调用 `ForceFacePoint` 和无 `existing` 参数的对话入口。已有 NPC 的 `TalkAboutMutatedCreature(true)`、击杀去重、`ms_lunarriftmutationsmanager_taskcompleted`（无 payload）和存读档字段沿用原分支。 | [旧](../../../raw/archive/build-26474873/scripts/components/lunarriftmutationsmanager.lua#L94-L111)、[新](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L94-L113)、[击杀分流](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L92)、[引用清空与前置判定](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L29-L39)、[对话与休眠](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L947-L987)、[主模拟接入](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1043-L1068)、[NPC 注册](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1764)、[奖励、存读档与事件](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L154) | 已核验 |

### component-1 的 Wiki 复查

[管理器页](../../reference/components/lunarriftmutationsmanager.md) 除更新生成守卫外，也校正两项原页表述。

- `health.destroytime` 设为 15 秒只发生在新种登记后进入生成分支时，旺普已击败与已有 NPC 的分支均跳过该赋值。[计时常量](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L14-L17)、[死亡登记分流](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L92)
- `hunter` 的该用法检查 `mutatedwarg` 和月亮门户状态，选到的是座狼追踪 `[warg]`。此消费者两版字节相同。[组合条件](../../../raw/current/scripts/components/hunter.lua#L46-L50)、[选追踪结果](../../../raw/current/scripts/components/hunter.lua#L382-L389)
