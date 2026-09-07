# 🌱 씨앗 파종 및 잔디 블록 육성 메커니즘

**씨앗 파종 및 잔디밭 조성**은 농작물 씨앗을 소모하여 맨 흙을 싱그러운 잔디 블록으로 자연스럽게 복원하는 전원적 기능을 제공합니다.

---

## 📊 기능 인포박스

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **발동 아이템** | `c:seeds` 태그에 해당하는 모든 아이템 (밀 씨앗, 수박 씨앗, 호박 씨앗, 비트 씨앗 등) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **발동 결과** | 씨앗 1개를 소모하고 흙 블록을 잔디 블록(`minecraft:grass_block`)으로 변환 |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 작업 흐름 및 게임플레이 메커니즘

바닐라 마인크래프트에서는 맨 흙에 잔디를 퍼뜨리려면 인접 잔디가 천천히 번지기를 기다리거나 섬세한 손길 도구가 필요했습니다.

With **Agrarian Reform**:
1. 주손 또는 왼손에 농작물 씨앗을 듭니다.
2. 일반 **흙** 블록을 우클릭합니다.
3. 씨앗이 소모되며 잔디 음향 및 입자 효과와 함께 블록이 즉시 **잔디 블록**으로 바뀝니다.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ GameRule 관리

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[우클릭 수확 및 자동 재파종|ko_kr-Right-Click-Harvest-and-Replanting]] and [[범용 골분 시스템|ko_kr-Universal-Bone-Meal]]*.
