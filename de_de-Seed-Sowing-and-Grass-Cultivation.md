# 🌱 Saataussaat und Graskultivierung

**Saatgutaussaat & Graslandkultivierung** bietet eine natürliche Möglichkeit, kahle Erde mithilfe von Pflanzensamen in saftiges Gras zu verwandeln.

---

## 📊 Funktions-Infobox

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Auslöser-Gegenstand**| Jeder Gegenstand mit dem Tag `c:seeds` (Weizen-, Melonen-, Kürbis-, Rote-Bete-Samen) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Ergebnis** | Verbraucht 1 Samen und verwandelt den Erdblock in einen Grasblock (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Ablauf & Spielmechanik

In Vanilla-Minecraft erfordert das Begrünen kahler Erde langes Warten auf die Ausbreitung benachbarter Grasblöcke oder Behutsamkeit-Werkzeuge.

With **Agrarian Reform**:
1. Halte beliebige Pflanzensamen in der Haupt- oder Nebenhand.
2. Klicke mit der rechten Maustaste auf normale **Erde**.
3. Der Samen wird verbraucht und der Block verwandelt sich sofort mit Soundeffekten und Partikeln in einen **Grasblock**.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ GameRule-Administration

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Rechtsklick-Ernte & Nachpflanzung|de_de-Right-Click-Harvest-and-Replanting]] and [[Universelles Knochenmehl|de_de-Universal-Bone-Meal]]*.
