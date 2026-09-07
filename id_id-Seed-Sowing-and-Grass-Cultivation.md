# 🌱 Penaburan Benih & Penanaman Rumput

**Penebaran Benih & Penanaman Rumput** memberikan cara alami untuk mengembalikan tanah gundul menjadi blok rumput hijau subur menggunakan benih tanaman.

---

## 📊 Infobox Fitur

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Item Pemicu** | Item apa pun dengan tag `c:seeds` (benih gandum, semangka, labu, bit merah) |
| **Target Block** | Dirt (`minecraft:dirt`) |
| **Hasil yang Didapat** | Menghabiskan 1 benih dan mengubah blok tanah menjadi blok rumput (`minecraft:grass_block`) |
| **GameRule Toggle** | `agrarian_reform:seeds_grow_grass` (Default: `true`) |

---

## 🌾 Alur Kerja & Mekanik Permainan

Di Minecraft vanilla, menghijaukan tanah gundul butuh menunggu rumput sekitar menyebar lambat atau memakai alat Silk Touch.

With **Agrarian Reform**:
1. Pegang benih tanaman di tangan utama atau tangan kedua.
2. Klik kanan pada blok **tanah** biasa.
3. Benih terpakai dan blok langsung berubah menjadi **blok rumput** disertai suara dan partikel hijau.

```
       [ Dirt Block ] + [ Wheat Seed ] ──(Right-Click)──> [ Grass Block ] (1 Seed Consumed)
```

---

## ⚙️ Administrasi GameRule

```bash
/gamerule agrarian_reform:seeds_grow_grass false
```

---

*See also: [[Panen Klik-Kanan & Tanam Ulang Otomatis|id_id-Right-Click-Harvest-and-Replanting]] and [[Tepung Tulang Universal|id_id-Universal-Bone-Meal]]*.
