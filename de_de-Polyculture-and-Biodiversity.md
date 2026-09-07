# 🌽 Mischkultur- & Biodiversitäts-Wachstumsboni

In Vanilla-Minecraft bauen Spieler riesige Monokulturen aus Weizen an. **Agrarian Reform** belohnt durch **Mischkultur-Biodiversität** abwechslungsreiche Felder mit schnellerem Wachstum.

---

## 📊 Mechanik Infobox

| Parameter | Value |
| :--- | :--- |
| **Feature Class** | `net.instantgratification.agrarianreform.util.GrowthHelper` |
| **Wachstumsbonus** | $+0.10$ (+10% Bonus auf Basis-Wahrscheinlichkeit) |
| **Erkennungsmethode** | Prüfung der 4 Haupt-Himmelsrichtungen (Nord, Süd, Ost, West) |
| **Target Tag** | `minecraft:crops` |
| **GameRule Toggle** | `agrarian_reform:growth_biodiversity_bonus` (Default: `true`) |

---

## 🧪 Funktionsweise von Mischkulturboni

```
                           [ Wheat ]
                               │
            [ Carrot ] ─── [ Crop ] ─── [ Potato ]
                               │
                          [ Beetroot ]
```

Grenzt **mindestens ein Nachbarblock** an eine **andere Nutzpflanzenart** (z. B. Weizen neben Karotten), erhöht sich die Basiswachstumsrate $S$ um **+0.10**:

$$S_{\text{effective}} = S_{\text{vanilla}} + 0.10$$

### Ideale Mischkultur-Feldlayouts
* **Streifenanbau**: Abwechselnde Reihen (Reihe 1: Weizen, Reihe 2: Karotte, Reihe 3: Kartoffel) stellen sicher, dass **100% aller Pflanzen** den +10%-Bonus erhalten.
* **Schachbrettmuster**: Eine 2x2-Anordnung kombiniert schöne Optik mit maximalem Wachstumsertrag.

---

## ⚙️ Biodiversitätsbonus deaktivieren

```bash
/gamerule agrarian_reform:growth_biodiversity_bonus false
```

---

*See also: [[Das Kontinuum (Offline-Wachstum)|de_de-The-Continuum-Offline-Persistence]] and [[Pflanzenregister und universelle Feldfrüchte|de_de-Plant-Registry-and-Crop-Types]]*.
