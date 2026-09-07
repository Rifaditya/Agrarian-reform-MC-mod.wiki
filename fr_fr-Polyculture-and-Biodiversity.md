# 🌽 Bonus de croissance de la polyculture et biodiversité

Dans Minecraft vanilla, les joueurs créent de gigantesques monocultures de blé sans conséquence. **Agrarian Reform** introduit la **biodiversité par polyculture**, récompensant la mixité végétale par une croissance accélérée.

---

## 📊 Infobox des mécaniques

| Parameter | Value |
| :--- | :--- |
| **Feature Class** | `net.instantgratification.agrarianreform.util.GrowthHelper` |
| **Bonus de vitesse** | $+0.10$ (+10% de probabilité de base en plus) |
| **Méthode de contrôle**| Vérification dans les 4 directions cardinales (Nord, Sud, Est, Ouest) |
| **Target Tag** | `minecraft:crops` |
| **GameRule Toggle** | `agrarian_reform:growth_biodiversity_bonus` (Default: `true`) |

---

## 🧪 Fonctionnement du bonus de polyculture

```
                           [ Wheat ]
                               │
            [ Carrot ] ─── [ Crop ] ─── [ Potato ]
                               │
                          [ Beetroot ]
```

Si **au moins un bloc voisin** accueille une **espèce cultivée distincte** (ex: blé adjacent à des carottes ou pommes de terre), la vitesse $S$ augmente de **+0.10** :

$$S_{\text{effective}} = S_{\text{vanilla}} + 0.10$$

### Agencements recommandés en polyculture
* **Lignes alternées** : Planter en rangées alternées (Rang 1: Blé, Rang 2: Carotte, Rang 3: Pomme de terre) assure que **100% des cultures** profitent du bonus de +10%.
* **Damier en patchwork** : Une disposition en grille 2x2 conjugue beauté esthétique et rendement maximal.

---

## ⚙️ Désactivation du bonus

```bash
/gamerule agrarian_reform:growth_biodiversity_bonus false
```

---

*See also: [[Le Continuum (Croissance hors-ligne)|fr_fr-The-Continuum-Offline-Persistence]] and [[Registre des plantes et cultures universelles|fr_fr-Plant-Registry-and-Crop-Types]]*.
