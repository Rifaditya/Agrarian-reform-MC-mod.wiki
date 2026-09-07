# 🌽 Bonus Pertumbuhan Polikultur & Keanekaragaman Hayati

Di Minecraft vanilla, pemain kerap membuat ladang gandum monokultur luas tanpa konsekuensi. **Agrarian Reform** menghadirkan **keanekaragaman hayati polikultur**, yang memberikan imbalan berupa laju pertumbuhan lebih pesat pada pola tanam majemuk.

---

## 📊 Infobox Mekanik

| Parameter | Value |
| :--- | :--- |
| **Feature Class** | `net.instantgratification.agrarianreform.util.GrowthHelper` |
| **Bonus Kecepatan** | $+0.10$ (+10% bonus peluang dasar) |
| **Metode Pemeriksaan**| Pengecekan pada 4 arah mata angin (Utara, Selatan, Timur, Barat) |
| **Target Tag** | `minecraft:crops` |
| **GameRule Toggle** | `agrarian_reform:growth_biodiversity_bonus` (Default: `true`) |

---

## 🧪 Cara Kerja Bonus Polikultur

```
                           [ Wheat ]
                               │
            [ Carrot ] ─── [ Crop ] ─── [ Potato ]
                               │
                          [ Beetroot ]
```

Jika **setidaknya ada satu blok tetangga** ditanami **spesies tanaman yang berbeda** (misal gandum bersanding dengan wortel atau kentang), laju dasar $S$ bertambah sebesar **+0.10**:

$$S_{\text{effective}} = S_{\text{vanilla}} + 0.10$$

### Contoh Pola Ladang Polikultur Ideal
* **Larik Bergantian**: Menanam berbaris selang-seling (Baris 1: Gandum, Baris 2: Wortel, Baris 3: Kentang) memastikan **100% tanaman** mendapatkan bonus biodiversitas +10%.
* **Pola Papan Catur**: Penataan kotak 2x2 memadukan estetika visual indah dengan potensi pertumbuhan maksimal.

---

## ⚙️ Menonaktifkan Bonus Keanekaragaman Hayati

```bash
/gamerule agrarian_reform:growth_biodiversity_bonus false
```

---

*See also: [[The Continuum (Pertumbuhan Luar Jaringan)|id_id-The-Continuum-Offline-Persistence]] and [[Registri Tanaman & Tanaman Universal|id_id-Plant-Registry-and-Crop-Types]]*.
