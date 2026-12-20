# Solo Rank Tracker ML

Pencatat solo ranked Mobile Legends bergaya layar draft.

**Live:** https://kangkungmozzarella.github.io/ml-tracker/

## Fitur

- Tombol **Victory / Defeat** sekali tap, lengkap dengan hero, posisi, KDA, MVP, dan catatan singkat
- Rank dengan divisi dan bintang, termasuk Mythic grading 10 match
- Ceklis bintang bonus (Victory, sampai Legend) dan star protection (Defeat)
- Mode Solo/Duo/Trio/Party (default Solo) dengan win rate terpisah
- Prediksi jumlah match ke Mythic berdasarkan 20 match terakhir
- Tag alasan menang/kalah sekali tap, lengkap dengan statistiknya
- Arsip season: tutup season tanpa kehilangan data, buka recap season lama, bandingkan WR antar-season
- Statistik season: win rate, W-L, streak, dan hasil hari ini
- Peringatan saat kalah beruntun atau sesi main terlalu panjang
- Prioritas ban dan pick dengan potret hero, bisa diurutkan
- Statistik per hero dan riwayat match yang bisa diedit atau dihapus
- Tombol batalkan untuk match terakhir
- Animasi Victory/Defeat, termasuk banner saat naik divisi atau tier
- Grafik perjalanan rank sepanjang season
- Win rate per hero, klik untuk filter riwayat match
- Target sesi harian (bintang dan batas match)
- Statistik jam main terbaik
- Kartu share untuk Threads/IG Story
- Statistik KDA: ratio, rata-rata K/D/A per hero, match terbaik, dan peringatan saat KDA turun
- 5 hero terakhir bisa dipilih sekali tap, posisi terisi otomatis
- Bisa di-install ke home screen dan jalan offline (PWA)
- Season Recap: rangkuman season dalam slide ala Story, tiap slide bisa di-share

## Data

Semua data tersimpan di localStorage browser, tidak ada server. Pakai tombol **Backup/Restore** untuk memindahkan data ke device lain.

## Menjalankan lokal

Situs ini statis, tanpa build. Karena `heroes.json` dimuat lewat fetch, jalankan dengan server lokal:

```sh
python3 -m http.server 8000
```

Lalu buka http://localhost:8000.

## Kredit

- Ikon hero dari [Ceplin03/database-mlbb](https://github.com/Ceplin03/database-mlbb.Mobile-Legends-Bang-Bang).
- Ikon Dori dari [Mobile Legends Wiki (Fandom)](https://mobile-legends.fandom.com/wiki/Dori).
