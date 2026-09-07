# 🦴 通用骨粉催熟機制

**全能骨粉（Universal Bone Meal）** 拓展了骨粉在各類植物上的催熟能力，允許玩家施肥原本不支援骨粉的植物。

---

## 📊 特性資訊框

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **觸發物品** | 骨粉 (`minecraft:bone_meal`) |
| **目標植物** | 甘蔗、仙人掌、地獄疣、蔓藤、睡蓮、小型花卉等 |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 擴展植物受肥範圍

在原版 Minecraft 中，骨粉無法用於甘蔗、仙人掌或地獄疣。**Agrarian Reform** 解除了這些限制：

* **甘蔗與仙人掌**：在甘蔗或仙人掌上使用骨粉，使其成長進度直接推進 **+1 至 +3 階段**，加速生長至 3 格高度上限。
* **地獄疣**：對地獄疣施加骨粉可推進其成長階段直至完全成熟（階段 3）。
* **蔓藤與小型植物**：對蔓藤施加骨粉促使其向下延伸擴展或繁衍。

---

## ⚙️ GameRule 規則開關

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[全域生長倍率與獨立調諧|zh_tw-Global-Growth-Multiplier]] and [[作物註冊表與通用作物|zh_tw-Plant-Registry-and-Crop-Types]]*.
