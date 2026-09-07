# 🌱 Siembra de semillas y cultivo de hierba

**Siembra de semillas y cultivo de hierba** ofrece un método natural y pastoral para transformar tierra desnuda en bloques de hierba usando semillas.

---

## 📊 Infobox de la característica

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Objeto detonante** | Cualquier semilla con etiqueta `c:seeds` (trigo, melón, calabaza, remolacha) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Resultado** | Consume 1 semilla y transforma el bloque de tierra en bloque de hierba (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Flujo de trabajo y mecánicas

En Minecraft vanilla, extender la hierba requiere esperar que se propague lentamente o usar herramientas con Toque de seda.

With **Agrarian Reform**:
1. Sujeta cualquier semilla agrícola en la mano principal o secundaria.
2. Haz clic derecho en un bloque de **tierra** normal.
3. La semilla se consume y el bloque se convierte en **bloque de hierba** con sonido y partículas verdes.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ Administración de GameRule

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Cosecha con clic derecho y resiembra|es_es-Right-Click-Harvest-and-Replanting]] and [[Polvo de hueso universal|es_es-Universal-Bone-Meal]]*.
