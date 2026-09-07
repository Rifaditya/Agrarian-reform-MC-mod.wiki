# 🦴 Polvo de hueso universal

**Polvo de hueso universal** amplía la funcionalidad del polvo de hueso a todas las plantas que no lo admitían de forma nativa.

---

## 📊 Infobox de la característica

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Objeto detonante** | Polvo de hueso (`minecraft:bone_meal`) |
| **Plantas objetivo** | Caña de azúcar, cactus, verruga del Nether, lianas, nenúfares, flores pequeñas |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 Fertilización extendida de plantas

En Minecraft vanilla, el polvo de hueso no funciona en cañas, cactus ni verrugas. **Agrarian Reform** elimina estas restricciones:

* **Caña de azúcar y cactus**: El polvo de hueso avanza de **+1 a +3 fases**, acelerando el tallo hasta los 3 bloques de altura.
* **Verruga del Nether**: Aplicar polvo de hueso avanza su crecimiento hacia la madurez (Fase 3).
* **Lianas y plantas pequeñas**: Fuerza el crecimiento hacia abajo o multiplicación de follaje.

---

## ⚙️ Interruptor de GameRule

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[Multiplicador global de crecimiento|es_es-Global-Growth-Multiplier]] and [[Registro de cultivos y soporte universal|es_es-Plant-Registry-and-Crop-Types]]*.
