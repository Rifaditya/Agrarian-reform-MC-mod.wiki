# 🌽 다모작 및 생물다양성 성장 보너스

바닐라 마인크래프트에서는 단일 재배에 대한 페널티가 없어 밀만 끝없이 심는 경우가 많습니다. **Agrarian Reform**은 **다품종 생물 다양성 시스템**을 도입하여 다채로운 농업 배치에 빠른 성장 혜택을 부여합니다.

---

## 📊 메커니즘 인포박스

| Parameter | Value |
| :--- | :--- |
| **Feature Class** | `net.instantgratification.agrarianreform.util.GrowthHelper` |
| **성장 속도 보너스** | $+0.10$ (기본 성장 확률 +10% 가산) |
| **인접 판정 방식** | 4방향 십자 인접 블록 검사 (동, 서, 남, 북) |
| **Target Tag** | `minecraft:crops` |
| **GameRule Toggle** | `agrarian_reform:growth_biodiversity_bonus` (Default: `true`) |

---

## 🧪 다모작 보너스 작동 원리

```
                           [ Wheat ]
                               │
            [ Carrot ] ─── [ Crop ] ─── [ Potato ]
                               │
                          [ Beetroot ]
```

4방향 인접 블록 중 **적어도 한 곳에 다른 종류의 작물**이 심겨져 있다면(예: 밀 옆에 당근이나 감자), 해당 작물의 기본 성장률 $S$가 **+0.10** 증가합니다:

$$S_{\text{effective}} = S_{\text{vanilla}} + 0.10$$

### 추천 다품종 농장 배치 예시
* **교대 줄심기**: 한 줄씩 번갈아 심으면(1열: 밀, 2열: 당근, 3열: 감자) 농장의 **작물 100%**가 +10% 생물 다양성 보너스를 받습니다.
* **체스판 격자형 배치**: 2x2 격자 형태로 섞어 심으면 미려한 농장 외관과 함께 최상의 성장 효율을 누릴 수 있습니다.

---

## ⚙️ 생물다양성 보너스 비활성화

```bash
/gamerule agrarian_reform:growth_biodiversity_bonus false
```

---

*See also: [[컨티넘 (오프라인 성장 지속)|ko_kr-The-Continuum-Offline-Persistence]] and [[작물 레지스트리 및 범용 작물|ko_kr-Plant-Registry-and-Crop-Types]]*.
