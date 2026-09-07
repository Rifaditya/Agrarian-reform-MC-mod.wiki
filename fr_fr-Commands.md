# 💻 Commandes Brigadier et administration

**Agrarian Reform** s'intègre au moteur de commandes Brigadier et aux règles de jeu `/gamerule`.

---

## 📊 Infobox des commandes

| Property | Value |
| :--- | :--- |
| **Moteur de commandes** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Niveau d'autorisation** | Niveau 2 (OP / Admin requis pour modifier) |
| **Complétion automatique (Tab)** | Complétion dynamique pour toutes les règles |

---

## 🛠️ Exemples d'utilisation et d'administration

### 1. Contrôles de protection du sol
```bash
# Activer l'immunité totale au piétinement pour jouer sereinement
/gamerule agrarian_reform:total_trample_immunity true

# Réactiver les mécaniques de piétinement (Pas feutré requis)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Réglages de l'irrigation et de la météo
```bash
# Augmenter le rayon d'irrigation des sources d'eau à 10 blocs
/gamerule agrarian_reform:hydration_source_range 10

# Augmenter l'accélération par la pluie à 2 stades supplémentaires par tick
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Calibrage de la vitesse globale de croissance
```bash
# Doubler la vitesse de croissance de toutes les plantes (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# Suspendre la croissance de toutes les cultures (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Règles de jeu (GameRules)|fr_fr-GameRules]] and [[Configuration à deux niveaux|fr_fr-Configuration]]*.
