# 🦴 Tepung Tulang Universal

**Tepung Tulang Universal** memperluas fungsi pupuk ke semua tanaman yang sebelumnya tidak bisa diberi pupuk.

---

## 📊 Infobox Fitur

| Property | Value |
| :--- | :--- |
| **Handler Class** | `net.instantgratification.agrarianreform.AgrarianReformFabric` |
| **Item Pemicu** | Tepung tulang (`minecraft:bone_meal`) |
| **Tanaman Sasaran** | Tebu, kaktus, nether wart, sulur, daun teratai, bunga kecil |
| **GameRule Toggle** | `agrarian_reform:universal_bonemeal` (Default: `true`) |

---

## 🌿 Pemupukan Tanaman yang Diperluas

Di Minecraft vanilla, tepung tulang tidak bisa dipakai pada tebu atau kaktus. **Agrarian Reform** menghapus batasan ini:

* **Tebu & Kaktus**: Memakai tepung tulang mempercepat pertumbuhan **+1 hingga +3 tahap**, cepat mencapai batas 3 blok.
* **Nether Wart**: Mempercepat masa panen hingga matang sempurna (Tahap 3).
* **Sulur & Tanaman Kecil**: Mendorong sulur merambat ke bawah dan memperbanyak daun.

---

## ⚙️ Sakelar GameRule

```bash
/gamerule agrarian_reform:universal_bonemeal false
```

---

*See also: [[Pengali Pertumbuhan Global|id_id-Global-Growth-Multiplier]] and [[Registri Tanaman & Tanaman Universal|id_id-Plant-Registry-and-Crop-Types]]*.
