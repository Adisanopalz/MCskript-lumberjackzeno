# 🪓 Lumberjack Skript - Auto-Replant & RPG Leveling

Skript ini menyulap kegiatan menebang pohon di Minecraft menjadi pengalaman RPG yang seru dan memuaskan! Didesain khusus untuk memberikan nuansa yang *fun* dan *cozy* di Kazeno SMP. Pemain tidak hanya memotong kayu lebih cepat, tetapi juga bisa naik level, mendapatkan hadiah *gacha*, dan meraih gelar kehormatan.

**Versi:** 1.0 (Lumberjack Update)

## ✨ Fitur Utama

* 🌲 **Timber / Tree Capitator**: Hancurkan satu blok paling bawah, dan seluruh kayu di atasnya akan hancur otomatis (maksimal 50 blok). Fitur ini bisa dimatikan dengan perintah (toggle) atau di-*bypass* dengan cara jongkok (sneaking).
* 🌱 **Auto-Reboisasi (Auto-Replant)**: Menjaga alam server tetap asri! Bibit akan otomatis ditanam kembali di tanah (dirt/grass/podzol) sesuai dengan jenis pohon yang ditebang (Oak, Spruce, Birch, Jungle, Acacia, Dark Oak).
* 📈 **Sistem Leveling & Gelar**: Dapatkan EXP dari setiap blok kayu yang dihancurkan. Semakin tinggi level, pemain akan mendapatkan gelar mulai dari "Pemula", "Penebang Ahli", "Juragan Kayu", "Master Penebang", hingga "DEWA POHON".
* 🎁 **Lucky Drop (Gacha)**: Setiap kali menebang minimal 5 kayu, ada peluang dasar 5% untuk mendapatkan hadiah langka (Lucky Drop). Peluang ini akan terus meningkat seiring naiknya level pemain berkat sistem *Passive Skill*.
* 📊 **Statistik & UI Keren**: Dilengkapi dengan visual *Progress Bar* EXP di Action Bar saat menebang, efek petir serta suara saat naik level, dan menu statistik lengkap untuk mengecek data pemain.

## 💻 Perintah (Commands)

* `/lj` atau `/lumberjack` : Mengaktifkan atau mematikan (toggle) fitur tebang otomatis.
* `/lj stats` : Melihat statistik Lumberjack diri sendiri (Level, EXP, Gelar, Total Kayu).
* `/lj stats <nama_pemain>` : Melihat statistik Lumberjack milik pemain lain (berlaku untuk pemain offline maupun online).


🌟 Credits & Acknowledgements
Ide & Konsep Asli: [sanopalz](https://www.youtube.com/@Adisanopalz) |[ Profil NameMC](https://id.namemc.com/profile/Sanopalz.1)

Pengembangan Skript: Dibantu oleh Gemini.

Testing & Dukungan Komunitas: Terima kasih sebesar-besarnya kepada seluruh pemain setia Kazeno SMP yang ikut meramaikan, memberikan masukan, dan mengetes fitur ini secara langsung di in-game!

## ⚙️ Persyaratan (Requirements)

* **Plugin Skript:** Pastikan plugin Skript sudah terpasang di server kamu.
* **Server Core:** Paper / Spigot.

## 🚀 Cara Instalasi

1. Unduh file `lumberjack.sk`.
2. Masukkan file tersebut ke dalam folder plugin server kamu: `plugins/Skript/scripts/`.
3. Buka console server atau chat in-game (jika memiliki akses OP), lalu ketik perintah:
   `/sk reload lumberjack`

## 🛠️ Konfigurasi (Mudah Disesuaikan)

Kamu bisa menyesuaikan pengaturan Skript ini dengan sangat mudah. Buka file `lumberjack.sk` dengan text editor, lalu ubah nilainya di bagian `options`:

```skript
options:
    max_blok: 50                 # Maksimal kayu yang hancur ke atas
    jeda_hancur: 3 ticks         # Kecepatan hancur (makin kecil makin cepat)
    peluang_lucky_drop: 5        # Persentase peluang dasar dapat hadiah (5 = 5%)
    item_hadiah: emerald         # Item gacha yang didapat
    minimal_kayu_gacha: 5        # Minimal kayu ditebang untuk bisa dapat gacha
    xp_per_kayu: 2               # XP yang didapat per 1 blok kayu
    hadiah_level_up: diamond     # Hadiah saat naik level
    bonus_gacha_per_level: 0.5   # Tambahan % peluang gacha tiap naik 1 level
    fitur_reboisasi: true        # Ubah ke false jika tidak ingin otomatis menanam bibit
