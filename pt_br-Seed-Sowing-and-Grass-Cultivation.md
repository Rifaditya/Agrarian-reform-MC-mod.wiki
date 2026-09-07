# 🌱 Semeadura de sementes e cultivo de grama

**Semeadura & Cultivo de Grama** oferece uma forma natural e pastoral de recuperar terra batida em blocos de grama usando sementes agrícolas.

---

## 📊 Infobox de funcionalidade

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Item Acionador** | Qualquer semente com a tag `c:seeds` (sementes de trigo, melancia, abóbora, beterraba) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Resultado Obtido** | Consome 1 semente e transforma o bloco de terra em bloco de grama (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Fluxo e mecânica de jogo

No Minecraft vanilla, espalhar grama em terra exposta exige esperar a propagação lenta de blocos vizinhos ou usar Toque Suave.

With **Agrarian Reform**:
1. Segure qualquer semente agrícola na mão principal ou secundária.
2. Clique com o botão direito em um bloco de **terra** comum.
3. A semente é consumida e o bloco vira **bloco de grama** com sons e partículas verdes.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ Administração por GameRule

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Colheita com botão direito e replantio|pt_br-Right-Click-Harvest-and-Replanting]] and [[Farinha de osso universal|pt_br-Universal-Bone-Meal]]*.
