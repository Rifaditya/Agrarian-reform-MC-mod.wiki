# 🦴 Universelles Knochenmehl

**Universelles Knochenmehl** erweitert die Düngung auf alle Pflanzenarten, sodass auch bisher inkompatible Pflanzen gedüngt werden können.

---

## 📊 Funktions-Infobox

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Auslöser-Gegenstand**| Knochenmehl (`minecraft:bone_meal`) |
| **Zielpflanzen** | Zuckerrohr, Kakteen, Netherwarzen, Ranken, Seerosenblätter, kleine Blumen |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 Erweiterte Pflanzendüngung

In Vanilla-Minecraft wirkt Knochenmehl nicht auf Zuckerrohr, Kakteen oder Netherwarzen. **Agrarian Reform** hebt dies auf:

* **Zuckerrohr & Kakteen**: Knochenmehl treibt das Alter um **+1 bis +3 Stufen** voran und beschleunigt das Wachstum bis zur Maximalhöhe von 3 Blöcken.
* **Netherwarze**: Bringt Netherwarzen schrittweise zur Vollreife (Stufe 3).
* **Ranken & Kleinpflanzen**: Zwingt Ranken zur Abwärtsausbreitung oder Vermehrung.

---

## ⚙️ GameRule-Umschalter

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[Globaler Wachstums-Multiplikator|de_de-Global-Growth-Multiplier]] and [[Pflanzenregister und universelle Feldfrüchte|de_de-Plant-Registry-and-Crop-Types]]*.
