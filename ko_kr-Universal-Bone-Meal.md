# 🦴 범용 골분 시비 시스템

**범용 뼛가루 (Universal Bone Meal)**는 뼛가루 기능을 확장하여 바닐라에서 비료를 쓸 수 없던 식물에도 적용할 수 있게 합니다.

---

## 📊 기능 인포박스

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **발동 아이템** | 뼛가루 (`minecraft:bone_meal`) |
| **대상 식물** | 사탕수수, 선인장, 네더 와트, 덩굴, 연잎, 작은 꽃 |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 비료 적용 대상 식물 확대

바닐라 마인크래프트에서는 사탕수수나 선인장에 뼛가루를 쓸 수 없습니다. **Agrarian Reform**은 이러한 제약을 없앱니다:

* **사탕수수 & 선인장**: 뼛가루를 쓰면 성장 단계가 **+1 ~ +3단계** 진행되어 3블록 높이까지 빠르게 자랍니다.
* **네더 와트**: 뼛가루를 주면 완숙 단계(3단계)를 향해 성장이 촉진됩니다.
* **덩굴 및 소형 식물**: 아래로 뻗어 나가는 번식과 잎사귀 확장을 유도합니다.

---

## ⚙️ GameRule 토글 설정

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[글로벌 성장 배율 및 개별 조정|ko_kr-Global-Growth-Multiplier]] and [[작물 레지스트리 및 범용 작물|ko_kr-Plant-Registry-and-Crop-Types]]*.
