# 🦴 通用骨粉催熟机制

**全能骨粉（Universal Bone Meal）** 拓展了骨粉在各类植物上的催熟能力，允许玩家施肥原本不支持骨粉的植物。

---

## 📊 特性信息框

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **触发物品** | 骨粉 (`minecraft:bone_meal`) |
| **目标植物** | 甘蔗、仙人掌、下界疣、藤蔓、睡莲、小型花卉等 |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 扩展植物受肥范围

在原版 Minecraft 中，骨粉无法用于甘蔗、仙人掌或下界疣。**Agrarian Reform** 打破了这些限制：

* **甘蔗与仙人掌**：在甘蔗或仙人掌上使用骨粉，使其成长进度直接推进 **+1 至 +3 阶段**，加速生长至 3 格高度上限。
* **下界疣**：对下界疣施加骨粉可推进其成长阶段直至完全成熟（阶段 3）。
* **藤蔓与小型植物**：对藤蔓施加骨粉促使其向下延伸扩散或繁殖。

---

## ⚙️ GameRule 规则开关

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[全局生长倍率与独立调谐|zh_cn-Global-Growth-Multiplier]] and [[作物注册表与通用作物|zh_cn-Plant-Registry-and-Crop-Types]]*.
