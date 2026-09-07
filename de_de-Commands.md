# 💻 Brigadier-Befehle und Administration

**Agrarian Reform** fügt sich nahtlos in die Brigadier-Befehlsengine und das native `/gamerule`-System ein.

---

## 📊 Befehle Infobox

| Property | Value |
| :--- | :--- |
| **Befehls-Engine** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Berechtigungsstufe** | Stufe 2 (OP- / Adminrechte für Änderungen erforderlich) |
| **Tab-Vervollständigung** | Dynamische Tab-Vervollständigung für alle Mod-Regeln |

---

## 🛠️ Nutzungs- & Administrationsbeispiele

### 1. Boden- und Schutzsteuerungen
```bash
# Vollständige Trampelimmunität für entspanntes Spielen aktivieren
/gamerule agrarian_reform:total_trample_immunity true

# Realistische Trampelmechanik wieder aktivieren (Leiser Tritt nötig)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Bewässerungs- und Wetteranpassung
```bash
# Bewässerungsradius von Wasserquellen auf 10 Blöcke erweitern
/gamerule agrarian_reform:hydration_source_range 10

# Regen-Wachstumsschub auf 2 zusätzliche Stufen pro Tick erhöhen
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Globale Wachstumsgeschwindigkeits-Kalibrierung
```bash
# Gesamtes Pflanzenwachstum auf doppelte Geschwindigkeit (200%) setzen
/gamerule agrarian_reform:global_growth_multiplier 200

# Weltweites Pflanzenwachstum anhalten (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Spielregeln (GameRules)|de_de-GameRules]] and [[Zwei-Ebenen-Konfiguration|de_de-Configuration]]*.
