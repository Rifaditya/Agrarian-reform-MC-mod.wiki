# 🌱 播種與草方塊培植機制

**播種與草方塊培育** 為玩家提供了一種自然田園的方式，透過消耗農作物種子將裸露的泥土直接轉化為茂盛的草方塊。

---

## 📊 特性資訊框

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **觸發物品** | 任何符合 `c:seeds` 標籤的物品（小麥種子、西瓜種子、南瓜種子、甜菜種子等） |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **產生結果** | 消耗 1 顆種子，將泥土方塊轉換為草方塊 (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 工作流與遊戲機制

在原版 Minecraft 中，在裸露泥土上鋪展草方塊需要漫長等待鄰近草方塊蔓延，或必須依靠絲綢之觸工具。

With **Agrarian Reform**:
1. 主手或副手手持任意農作物種子。
2. 右鍵點擊普通的**泥土**方塊。
3. 消耗 1 顆種子，該泥土方塊立即變為**草方塊**，並伴隨細緻的草地音效與綠色粒子效果。

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ GameRule 規則管理

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[右鍵收穫與自動補種|zh_tw-Right-Click-Harvest-and-Replanting]] and [[通用骨粉機制|zh_tw-Universal-Bone-Meal]]*.
