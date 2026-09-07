# 🏆 Progrès et progression du joueur

**Agrarian Reform** adopte une conception propre et non intrusive. Il n'enregistre **aucun** fichier JSON de progrès (`data/agrarian_reform/advancements/`), préservant un affichage clair sans alertes superflues.

---

## 🌾 Interaction avec les progrès agricoles vanilla

Comme Agrarian Reform améliore l'agriculture via les états de blocs et balises vanilla, tous les progrès de l'arbre **Agriculture** se débloquent naturellement :

| Progrès vanilla | Condition de déclenchement | Interaction avec Agrarian Reform |
| :--- | :--- | :--- |
| **Graine d'agriculteur** | Planter une graine sur de la terre labourée. | Fonctionne normalement lors des semis ou de l'engazonnement (`seeds_grow_grass`). |
| Un régime équilibré | Consommer tous les aliments comestibles. | Les récoltes par clic droit (`right_click_harvest`) sont pleinement compatibles. |
| Dévouement sans faille | Épuiser complètement une houe ou obtenir une houe en netherite. | La résilience du sol et le Pas feutré évitent de devoir labourer à nouveau. |

---

## ⚙️ Vérification technique dans le code source

* **Data Pack Path**: `src/main/resources/data/agrarianreform/`
* **Fichiers JSON de progrès enregistrés** : `0` (Zéro fichier personnalisé)
* **Ligne de conception** : Instant Gratification & Vanilla Outsider Collections (Immersion pastorale)

---

*See also: [[Règles de jeu (GameRules)|fr_fr-GameRules]] and [[Polyculture et biodiversité|fr_fr-Polyculture-and-Biodiversity]]*.
