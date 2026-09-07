# 💻 Brigadier 指令與伺服器管理

**Agrarian Reform** 與 Minecraft 的 Brigadier 指令引擎及原生 `/gamerule` 系統無縫整合。

---

## 📊 指令特性資訊框

| Property | Value |
| :--- | :--- |
| **指令引擎** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **權限等級** | 2 級（修改設定需 OP / 管理員權限） |
| **Tab 補全** | 所有命名空間規則均支援動態 Tab 補全 |

---

## 🛠️ 使用與管理設定範例

### 1. 土壤與防護控制
```bash
# 開啟完全防踩踏保護，享受輕鬆遊戲
/gamerule agrarian_reform:total_trample_immunity true

# 重新啟用擬真踩踏機制（需軟步裝備）
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. 灌溉與天氣微調
```bash
# 將水源方塊灌溉半徑擴展至 10 格
/gamerule agrarian_reform:hydration_source_range 10

# 將雨露生長加速提升為每隨機刻額外增長 2 階段
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. 全域生長速度校準
```bash
# 將所有作物生長速度加速至雙倍 (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# 暫停全球所有作物生長 (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[遊戲規則 (GameRules) 參考|zh_tw-GameRules]] and [[雙層設定系統|zh_tw-Configuration]]*.
