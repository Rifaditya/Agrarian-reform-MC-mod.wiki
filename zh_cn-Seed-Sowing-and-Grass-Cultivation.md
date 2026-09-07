# 🌱 播种与草方块培植机制

**播种与草方块培育** 为玩家提供了一种自然田园的方式，通过消耗农作物种子将裸露的泥土直接转化为茂盛的草方块。

---

## 📊 特性信息框

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **触发物品** | 任何符合 `c:seeds` 标签的物品（小麦种子、西瓜种子、南瓜种子、甜菜种子等） |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **产生结果** | 消耗 1 颗种子，将泥土方块转换为草方块 (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 工作流与游戏机制

在原版 Minecraft 中，在裸露的泥土上铺展草方块需要漫长等待邻近草方块扩散，或必须借助精准采集工具。

With **Agrarian Reform**:
1. 主手或副手手持任意农作物种子。
2. 右键点击普通的**泥土**方块。
3. 消耗 1 颗种子，该泥土方块立即变为**草方块**，并伴有细腻的草地音效与绿色粒子效果。

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ GameRule 规则管理

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[右键收获与自动补种|zh_cn-Right-Click-Harvest-and-Replanting]] and [[通用骨粉机制|zh_cn-Universal-Bone-Meal]]*.
