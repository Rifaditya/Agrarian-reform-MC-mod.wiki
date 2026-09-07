# 🦴 汎用骨粉施肥システム

**全能骨粉（Universal Bone Meal）**は骨粉の効能を拡張し、バニラでは骨粉が使えなかった植物にも施肥できるようにします。

---

## 📊 機能インフォボックス

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **トリガーアイテム** | 骨粉（`minecraft:bone_meal`） |
| **対象植物** | サトウキビ、サボテン、ネザーウォート、ツタ、スイレンの葉、小型の花 |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 施肥対象植物の拡張

バニラのMinecraftではサトウキビやサボテンに骨粉を使用できません。**Agrarian Reform**はこの制限を解除します：

* **サトウキビ・サボテン**：骨粉を使うことで成長段階が**+1〜+3段階**進み、最大3ブロックの高さまで素早く育ちます。
* **ネザーウォート**：骨粉により完全成熟（段階3）に向けて成長が進みます。
* **ツタ・小型植物**：ツタの下方への伸長や葉の増殖を促進します。

---

## ⚙️ GameRule 切り替え設定

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[グローバル成長倍率と個別調整|ja_jp-Global-Growth-Multiplier]] and [[作物レジストリと汎用作物|ja_jp-Plant-Registry-and-Crop-Types]]*.
