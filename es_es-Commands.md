# 💻 Comandos Brigadier y administración

**Agrarian Reform** se integra de forma transparente con el motor de comandos Brigadier y el comando `/gamerule`.

---

## 📊 Infobox de comandos

| Property | Value |
| :--- | :--- |
| **Motor de comandos** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Nivel de permiso** | Nivel 2 (Requiere OP / Administrador para modificaciones) |
| **Autocompletado con Tab** | Autocompletado dinámico para todas las reglas con espacio de nombres |

---

## 🛠️ Ejemplos de uso y administración

### 1. Control de suelo y protección
```bash
# Habilitar inmunidad total al pisoteo para juego relajado
/gamerule agrarian_reform:total_trample_immunity true

# Restablecer mecánicas realistas de pisoteo (requiere Paso suave)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Ajustes de riego y clima
```bash
# Ampliar radio de irrigación de fuentes de agua a 10 bloques
/gamerule agrarian_reform:hydration_source_range 10

# Aumentar aceleración por lluvia a 2 fases adicionales por tick
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Calibración global de velocidad de cultivo
```bash
# Acelerar el crecimiento de todos los cultivos al doble (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# Pausar el crecimiento de todos los cultivos globalmente (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Reglas de juego (GameRules)|es_es-GameRules]] and [[Configuración de dos niveles|es_es-Configuration]]*.
