# 🦴 Poudre d'os universelle

**Poudre d'os universelle** étend l'action de la poudre d'os à toutes les plantes qui n'étaient pas compatibles nativement.

---

## 📊 Infobox de la fonctionnalité

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Objet déclencheur** | Poudre d'os (`minecraft:bone_meal`) |
| **Plantes cibles** | Canne à sucre, cactus, verrues du Nether, lianes, nénuphars, fleurs |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 Fertilisation étendue des plantes

Dans Minecraft vanilla, la poudre d'os ne fonctionne pas sur la canne à sucre ou les verrues. **Agrarian Reform** lève ces blocages :

* **Canne à sucre & Cactus** : La poudre d'os fait progresser la plante de **+1 à +3 stades**, accélérant la pousse jusqu'à 3 blocs.
* **Verrue du Nether** : Appliquer de la poudre d'os accélère le mûrissement vers le stade maximal 3.
* **Lianes & Petites plantes** : Stimule la multiplication et la descente du feuillage.

---

## ⚙️ Commutateur GameRule

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[Multiplicateur global de croissance|fr_fr-Global-Growth-Multiplier]] and [[Registre des plantes et cultures universelles|fr_fr-Plant-Registry-and-Crop-Types]]*.
