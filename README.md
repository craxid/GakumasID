# GakumasID

Paket terjemahan **Bahasa Indonesia** untuk game **Gakuen iDOLM@STER** (Gakumas).

Repo ini berisi data teks berbahasa Indonesia yang dipakai oleh plugin **Localify**, supaya teks di dalam game tampil dalam Bahasa Indonesia. Repo ini hanya berisi data terjemahan, isinya bukan game dan bukan plugin.

## Yang Dibutuhkan

1. Game Gakuen iDOLM@STER, di Android atau di PC lewat DMM Games.
2. Plugin Localify yang cocok dengan versi game kamu.
3. Data terjemahan dari repo ini. Datanya bisa ditarik otomatis oleh Localify, atau diunduh manual, dua-duanya dijelaskan di bawah.

## Tautan Unduhan

- Game Gakumas untuk Android, versi embedded yang sudah cocok dengan Localify. Unduh berkas Gaku_..._embedded.apk dan Localify.apk dari rilis yang sama: [gaku-patcher](https://github.com/Kajaqq/gaku-patcher/releases/latest)
- Game Gakumas untuk PC: [DMM Games](https://dmg-gakuen.idolmaster-official.jp)
- Situs resmi game: [gakuen.idolmaster-official.jp](https://gakuen.idolmaster-official.jp/)
- Localify untuk PC, cari berkas DMM_GakumasLocalify di halamannya: [rilis Localify](https://github.com/chinosk6/gakuen-imas-localify/releases/latest)

## Cara Pakai

### PC (DMM Games)

1. Pasang Localify mengikuti panduan resminya sampai game bisa jalan dengan Localify.
2. Buka game, lalu tekan **Ctrl + U** untuk membuka menu pengaturan Localify.
3. Di bagian **Resource Settings**, nyalakan **Check Resource Update From API**.
4. Isi kolom URL-nya dengan alamat ini:

   https://api.github.com/repos/craxid/GakumasID/releases/latest

5. Klik **Check** untuk mengunduh data terjemahan Bahasa Indonesia.
6. Di bagian **Debug Settings**, nyalakan **MasterDB Localization**.
7. Klik **Save Config**, lalu tutup dan buka lagi gamenya.

### Android

1. Pasang Localify dan game versi embedded dari rilis gaku-patcher terbaru. Localify dan gamenya harus dari rilis yang sama, versi lain tidak akan cocok.
2. Buka aplikasi Localify, lalu buka menu pengaturannya.
3. Di bagian **Resource Settings**, nyalakan **Check Resource Update From API** dan isi kolom URL dengan alamat yang sama seperti di atas.
4. Unduh data terjemahannya dari dalam aplikasi, lalu jalankan game lewat Localify.

## Unduh Manual

Kalau Localify kamu tidak bisa menarik data sendiri, data terjemahannya bisa diunduh langsung:

1. Buka halaman rilis terbaru: https://github.com/craxid/GakumasID/releases/latest
2. Unduh berkas ZIP dari rilis itu.
3. Ekstrak ZIP-nya. Di dalamnya ada folder `local-files` dan berkas `version.txt`.
4. Salin dua-duanya ke folder `gakumas-local` di tempat Localify kamu terpasang. Timpa berkas lama bila ditanya.

## Tekstur Bahasa Indonesia

Teksnya sudah Indonesia, tapi gambar tombol dan menunya masih Jepang? Itu karena tekstur diunduh terpisah. Cara pasangnya cuma 3 langkah:

1. Buka Localify, masuk ke pengaturan **Resource**.
2. Nyalakan **Use API Texture Assets**, lalu isi alamat ini:

   https://api.github.com/repos/craxid/GakumasID/releases/tags/tekstur-1.0.0

3. Buka game lewat Localify. Selesai, teksturnya terunduh sendiri.

Mau unduh manual? Ambil berkas `texture2d.zip` dari sini: https://github.com/craxid/GakumasID/releases/tag/tekstur-1.0.0

## Isi Paket

- `local-files/localization.json` isinya teks antarmuka dan menu game.
- `local-files/generic.json` isinya teks umum lainnya.
- `local-files/genericTrans` isinya teks umum tambahan, termasuk lirik lagu.
- `local-files/masterTrans` isinya data master game, seperti nama kartu, skill, dan item.
- `local-files/resource` isinya teks cerita dan dialog.

## Kredit

- Game Gakuen iDOLM@STER adalah milik Bandai Namco Entertainment. Terjemahan ini buatan penggemar dan sifatnya tidak resmi.
- Plugin Localify dibuat oleh chinosk6: https://github.com/chinosk6/gakuen-imas-localify
- Data terjemahan ini dibuat berdasarkan data Bahasa Inggris dari NatsumeLS: https://github.com/NatsumeLS/Gakumas-Translation-Data-EN
- Dokumentasi resmi Localify: https://gakumas.natsume.io
