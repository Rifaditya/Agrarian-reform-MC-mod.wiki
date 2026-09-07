# 💻 Brigadier 명령어 및 서버 관리

**Agrarian Reform**은 Minecraft의 Brigadier 명령어 엔진 및 `/gamerule` 시스템과 완벽히 연동됩니다.

---

## 📊 명령어 인포박스

| Property | Value |
| :--- | :--- |
| **명령어 엔진** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **권한 수준** | 레벨 2 (설정 변경 시 OP / 관리자 권한 필요) |
| **Tab 자동 완성** | 모든 네임스페이스 규칙에 대한 동적 자동 완성 지원 |

---

## 🛠️ 사용 및 관리 예시

### 1. 토양 및 보호 제어
```bash
# 편안한 플레이를 위해 완전한 경작지 짓밟기 면역 활성화
/gamerule agrarian_reform:total_trample_immunity true

# 사실적인 짓밟기 메커니즘 다시 활성화 (부드러운 발걸음 필요)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. 관개 및 날씨 튜닝
```bash
# 물 근원 블록의 관개 반경을 10블록으로 확장
/gamerule agrarian_reform:hydration_source_range 10

# 비올 때의 성장 촉진을 틱당 추가 2단계로 증가
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. 전역 성장 속도 보정
```bash
# 모든 작물 성장을 2배 속도(200%)로 가속
/gamerule agrarian_reform:global_growth_multiplier 200

# 전 세계의 모든 작물 성장 일시 중지 (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[게임 규칙 (GameRules) 레퍼런스|ko_kr-GameRules]] and [[2계층 설정 시스템|ko_kr-Configuration]]*.
