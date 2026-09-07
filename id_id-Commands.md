# 💻 Perintah Brigadier & Administrasi

**Agrarian Reform** terintegrasi mulus dengan sistem perintah Brigadier dan `/gamerule` bawaan Minecraft.

---

## 📊 Infobox Perintah

| Property | Value |
| :--- | :--- |
| **Mesin Perintah** | Mojang Brigadier (`net.minecraft.commands`) |
| **Primary Admin Entry**| `/gamerule agrarian_reform:<rule>` |
| **Tingkat Izin** | Level 2 (Memerlukan hak akses OP / Admin untuk mengubah) |
| **Penyelesaian Tab** | Penyelesaian otomatis dinamis untuk semua aturan mod |

---

## 🛠️ Contoh Penggunaan & Administrasi

### 1. Pengendalian Tanah & Perlindungan
```bash
# Aktifkan kekebalan injakan tanah total untuk permainan santai
/gamerule agrarian_reform:total_trample_immunity true

# Aktifkan kembali mekanika injakan realistis (perlu Langkah Lembut)
/gamerule agrarian_reform:total_trample_immunity false
```

### 2. Penyesuaian Irigasi & Cuaca
```bash
# Perluas radius irigasi blok sumber air menjadi 10 blok
/gamerule agrarian_reform:hydration_source_range 10

# Tingkatkan percepatan pertumbuhan saat hujan sebanyak 2 tahap tambahan
/gamerule agrarian_reform:rain_growth_acceleration 2
```

### 3. Kalibrasi Kecepatan Pertumbuhan Global
```bash
# Percepat pertumbuhan semua tanaman menjadi 2x lipat (200%)
/gamerule agrarian_reform:global_growth_multiplier 200

# Hentikan sementara seluruh pertumbuhan tanaman di dunia (0%)
/gamerule agrarian_reform:global_growth_multiplier 0
```

---

*See also: [[Aturan Permainan (GameRules)|id_id-GameRules]] and [[Konfigurasi Dua Tingkat|id_id-Configuration]]*.
