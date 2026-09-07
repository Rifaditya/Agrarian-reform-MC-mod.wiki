# 🌱 Semis de graines et culture d'herbe

**Semis de graines & culture d'herbe** offre une méthode naturelle et pastorale pour transformer la terre nue en blocs d'herbe à l'aide de graines agricoles.

---

## 📊 Infobox de la fonctionnalité

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Objet déclencheur** | Tout objet avec le tag `c:seeds` (graines de blé, pastèque, citrouille, betterave) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Résultat obtenu** | Consomme 1 graine et transforme le bloc de terre en bloc d'herbe (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Fonctionnement et mécanique de jeu

Dans Minecraft vanilla, verdir de la terre nue exige d'attendre la propagation lente des blocs d'herbe voisins ou d'avoir Toucher de soie.

With **Agrarian Reform**:
1. Tenez n'importe quelle graine agricole en main principale ou secondaire.
2. Faites un clic droit sur un bloc de **terre** standard.
3. La graine est consommée et le bloc se transforme aussitôt en **bloc d'herbe** avec des effets sonores et de particules d'herbe.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ Gestion par GameRule

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Récolte par clic droit et replantation|fr_fr-Right-Click-Harvest-and-Replanting]] and [[Poudre d'os universelle|fr_fr-Universal-Bone-Meal]]*.
