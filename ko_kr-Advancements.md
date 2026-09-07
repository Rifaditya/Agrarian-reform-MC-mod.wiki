# 🏆 발전 과제 및 게임플레이 진행

**Agrarian Reform**은 깔끔하고 비침해적인 설계 철학을 준수합니다. 커스텀 발전 과제 팝업이나 발전 과제 JSON 파일(`data/agrarian_reform/advancements/`)을 등록하지 않아 화면이 번잡해지지 않습니다.

---

## 🌾 바닐라 '농업' 발전 과제와의 자연스러운 연동

Agrarian Reform은 바닐라 표준 블록 상태 및 태그를 기반으로 농업을 확장하므로, 바닐라 **농사** 트리의 모든 발전 과제가 자연스럽게 달성됩니다:

| 바닐라 발전 과제 | 달성 조건 | Agrarian Reform 상호작용 |
| :--- | :--- | :--- |
| **씨앗이 자라는 곳** | 경작지에 작물 씨앗 심기. | 작물을 파종하거나 씨앗으로 흙에 잔디를 심을 때(`seeds_grow_grass`) 정상적으로 달성됩니다. |
| 균형 잡힌 식단 | 먹을 수 있는 모든 음식 섭취. | 우클릭 수확(`right_click_harvest`)으로 수확한 작물도 완벽하게 포함됩니다. |
| 진지한 헌신 | 괭이를 완전히 다 쓰거나 네더라이트 괭이 획득. | 토양 회복력과 부드러운 발걸음으로 경작지가 훼손되지 않아 불필요한 재작업이 줄어듭니다. |

---

## ⚙️ 소스 코드 기반 기술 검증

* **Data Pack Path**: `src/main/resources/data/agrarianreform/`
* **등록된 발전 과제 JSON 수**: `0` (커스텀 발전 과제 파일 없음)
* **디자인 지향점**: Instant Gratification & Vanilla Outsider Collections (목가적 몰입감)

---

*See also: [[게임 규칙 (GameRules) 레퍼런스|ko_kr-GameRules]] and [[다모작 및 생물다양성 보너스|ko_kr-Polyculture-and-Biodiversity]]*.
