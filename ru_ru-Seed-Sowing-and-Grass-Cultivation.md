# 🌱 Посев семян и выращивание травы

**Посев семян и озеленение** предоставляет естественный способ превращения голой земли в сочные блоки дёрна с помощью сельскохозяйственных семян.

---

## 📊 Инфоблок функции

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Предмет активации** | Любой предмет из тега `c:seeds` (семена пшеницы, тыквы, арбуза, свеклы) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Результат** | Расходует 1 семя, превращает землю в блок дёрна (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Игровой процесс и механика

В ванильном Minecraft для озеленения земли нужно долго ждать разрастания соседней травы или использовать шёлковое касание.

With **Agrarian Reform**:
1. Возьмите любые семена культур в основную или вторую руку.
2. Кликните ПКМ по обычному блоку **земли**.
3. Семя расходуется, и блок мгновенно превращается в **дёрн** со звуком и частицами травы.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ Управление через GameRule

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Сбор урожая ПКМ и автопосадка|ru_ru-Right-Click-Harvest-and-Replanting]] and [[Универсальная костная мука|ru_ru-Universal-Bone-Meal]]*.
