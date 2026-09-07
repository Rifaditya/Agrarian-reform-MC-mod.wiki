# 💻 Brigadier コマンドとサーバー管理

**Agrarian Reform** は Minecraft の Brigadier コマンドエンジンおよび `/gamerule` と自然に統合されています。

---

## 📊 コマンドインフォボックス

| Property | Value |
| :--- | :--- |
| **コマンドエンジン** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **権限レベル** | レベル 2（設定変更には OP / 管理者権限が必要） |
| **Tab 補完** | 全ての名前空間付きルールで動的補完に対応 |

---

## 🛠️ 使用例および管理設定

### 1. 土壌と保護の操作
```bash
# のんびりプレイ用に耕地の完全踏み荒らし無効化を有効にする
/gamerule agrarian_reform:total_trample_immunity true

# リアルな踏み荒らし判定を再有効化（軽歩装備が必要）
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. 灌漑と天候の調整
```bash
# 水源ブロックの灌漑範囲を 10 ブロックに拡大
/gamerule agrarian_reform:hydration_source_range 10

# 雨による成長加速を 1 刻あたり追加 2 段階に増加
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. 全体的な成長速度の調整
```bash
# 全ての作物の成長速度を 2 倍 (200%) に加速
/gamerule agrarian_reform:global_growth_multiplier 200

# ワールド全体の作物成長を停止 (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[ゲームルール (GameRules) リファレンス|ja_jp-GameRules]] and [[2層設定システム|ja_jp-Configuration]]*.
