# 🏆 Progresos y avance del jugador

**Agrarian Reform** sigue una filosofía de diseño limpia y no intrusiva. **No** registra ventanas emergentes ni archivos JSON de logros personalizados (`data/agrarian_reform/advancements/`), manteniendo la interfaz libre de distracciones.

---

## 🌾 Interacción con los progresos de agricultura vainilla

Dado que Agrarian Reform mejora la agricultura vanilla usando estados de bloques e interacciones estándar, todos los logros de la rama de **Agricultura** se completan de forma natural al cultivar:

| Logro vanilla | Condición de activación | Interacción con Agrarian Reform |
| :--- | :--- | :--- |
| **Sembrando semillas** | Plantar cualquier semilla en tierra de cultivo. | Funciona con normalidad al sembrar o cultivar césped en tierra (`seeds_grow_grass`). |
| Una dieta equilibrada | Comer todos los alimentos comestibles. | Las cosechas con clic derecho (`right_click_harvest`) califican de forma nativa. |
| Una dedicación seria | Gastar una azada por completo u obtener una de inframundita. | La resiliencia del suelo y el Paso suave evitan tener que volver a arar constantemente. |

---

## ⚙️ Verificación técnica con el código fuente

* **Data Pack Path**: `src/main/resources/data/agrarianreform/`
* **Archivos JSON de logros registrados**: `0` (Cero archivos personalizados)
* **Enfoque de diseño**: Instant Gratification & Vanilla Outsider Collections (Inmersión rural)

---

*See also: [[Reglas de juego (GameRules)|es_es-GameRules]] and [[Policultivo y biodiversidad|es_es-Polyculture-and-Biodiversity]]*.
