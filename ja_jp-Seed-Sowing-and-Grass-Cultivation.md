# 🌱 種蒔きと草ブロック育成メカニクス

**種まきと草地育成**は、農作物の種を消費して露出した土をみずみずしい草ブロックへと再生させる自然で牧歌的な機能を提供します。

---

## 📊 機能インフォボックス

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **トリガーアイテム** | `c:seeds`タグに合致するアイテム（小麦、スイカ、カボチャ、ビートルートの種など） |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **実行結果** | 種を1個消費し、土ブロックを草ブロック（`minecraft:grass_block`）に変換 |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 育成フローとゲーム内メカニクス

バニラのMinecraftでは、土ブロックに草を広げるには隣接する草ブロックが自然に広がるのを待つか、シルクタッチが必要です。

With **Agrarian Reform**:
1. メインハンドまたはオフハンドで作物の種を持ちます。
2. 通常の**土**ブロックを右クリックします。
3. 種が消費され、設置音とパーティクルと共に即座に**草ブロック**に変化します。

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ GameRule による管理

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[右クリック収穫と自動再植|ja_jp-Right-Click-Harvest-and-Replanting]] and [[汎用骨粉システム|ja_jp-Universal-Bone-Meal]]*.
