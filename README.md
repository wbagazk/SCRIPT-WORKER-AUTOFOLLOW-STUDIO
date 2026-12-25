# AutoFollow Studio — Script Worker

Script Worker adalah bot auto-follow **Instagram + X/Twitter** untuk tugas
PR.Social yang berjalan langsung dari perangkat kamu sendiri (Termux di
Android, atau terminal Windows/macOS/Linux). Bot mengambil tugas follow
dari PR.Social, mengerjakannya memakai cookies akun kamu, lalu
mengonfirmasikannya ke PR.Social. Saldo, statistik, dan akun tertaut
ditampilkan di dalam script.

Versi saat ini: **v2.0.1**

> Script ini hanya bisa dipakai akun AutoFollow Studio yang sudah aktif
> (donasi permanen atau paket aktif). Setiap kali bot dijalankan, kamu
> memasukkan API key baru dari menu **Tools** di web AutoFollow Studio.
> API key berlaku 15 menit dan sekali pakai.

## Syarat

- Akun AutoFollow Studio aktif, dan akun Instagram/X sudah tertaut sebagai
  akun utama di PR.Social.
- Node.js versi 18 atau lebih baru.
- Cookies PR.Social, plus cookies Instagram dan/atau X/Twitter. Cukup
  salah satu jaringan: mode Instagram saja boleh tanpa cookies X, mode
  X saja boleh tanpa cookies Instagram.

## Pemasangan di Termux (Android)

Buka Termux, lalu jalankan satu per satu:

```bash
pkg update && pkg upgrade
pkg install git nodejs
```

Clone repo ini dan masuk ke foldernya:

```bash
cd ~
git clone https://github.com/wbagazk/SCRIPT-WORKER-AUTOFOLLOW-STUDIO.git
cd SCRIPT-WORKER-AUTOFOLLOW-STUDIO
```

Cek Node.js sudah terpasang:

```bash
node --version
```

Hasilnya harus v18 atau lebih baru. Lalu jalankan script:

```bash
node autofollow-studio.js
```

Supaya bot tetap jalan saat layar mati, jalankan `termux-wake-lock`
sebelum menjalankan bot.

## Pemasangan di Windows / macOS / Linux

1. Pasang Node.js LTS (versi 18 ke atas) dari https://nodejs.org dan Git
   dari https://git-scm.com.
2. Buka terminal/PowerShell, lalu:

```bash
git clone https://github.com/wbagazk/SCRIPT-WORKER-AUTOFOLLOW-STUDIO.git
cd SCRIPT-WORKER-AUTOFOLLOW-STUDIO
node autofollow-studio.js
```

## Mengisi cookies (sekali saja)

Saat script jalan, banner **AutoFollow Studio** dan menu ini muncul:

```text
1) Jalankan bot
2) Ganti cookies PR.Social
3) Ganti cookies Instagram
4) Ganti cookies X/Twitter
5) Impor cookies dari link (Salin Cookies Tersimpan di web)
6) Lihat info user & saldo
7) Penarikan Otomatis (Auto-Withdraw)
8) Update Script Worker
9) Dashboard Lokal (web)
10) Keluar
```

Cara termudah mengisi cookies:

1. Buka web AutoFollow Studio, masuk menu **Tools**, kartu **Script
   Worker**, tekan **Salin Cookies Tersimpan** (pilih profil cookies-nya).
2. Di script pilih menu **5) Impor cookies dari link**, tempel tautannya,
   lalu Enter. Cookies dari profil web kamu terpasang otomatis. Tautan
   itu sekali pakai, berlaku 15 menit, dan isinya sama berharganya dengan
   cookies kamu, jadi jangan dibagikan ke siapa pun.

Cara manual: salin cookies dari browser memakai ekstensi Cookie-Editor
(Export format JSON atau header string, dua-duanya diterima), lalu isi
lewat menu 2, 3, dan 4. Cookies PR.Social wajib ada cookie `token`,
Instagram wajib `sessionid`, `ds_user_id`, `csrftoken`, X wajib
`auth_token`.

Cookies tersimpan di file `autofollow-studio.config.json` di folder yang
sama dengan script, jadi tidak perlu diisi ulang setiap bot jalan. File
itu berisi cookies kamu: **jangan dibagikan, jangan diunggah ke mana
pun**. Satu folder hanya untuk satu akun; akun lain pakai folder clone
terpisah supaya file config dan log-nya tidak saling menimpa.

Sudah terpasang? Update versi berikutnya **otomatis dari menu 8** di terminal — lihat bagian **Update otomatis (menu 8)** tepat di bawah ini, tidak perlu unduh zip lagi.

## Update otomatis (menu 8) — tanpa unduh zip lagi

Versi lama terkunci otomatis: bila ada versi baru, script lama tidak
bisa dipakai lagi walaupun kamu generate API key baru. Cara termudah:
buka script di terminal/Termux, pilih menu **8) Update Script
Worker**, lalu konfirmasi — menu 8 itu yang menjalankan update
otomatisnya. Folder hasil `git clone` repo ini di-update dengan
`git pull`, sedangkan hasil zip dari menu Tools menarik file terbaru
dari website AutoFollow dan mengganti file scriptnya sendiri (file
lama dicadangkan). Config cookies tidak disentuh di kedua jalur.
Sesudah update selesai, keluar (menu 10), jalankan ulang script, dan
generate API key baru. Update berikutnya cukup dari menu 8 di
terminal, tanpa unduh zip lagi, baik hasil clone maupun zip.

Update manual dari folder script juga bisa:

```bash
cd ~/SCRIPT-WORKER-AUTOFOLLOW-STUDIO
git pull
node autofollow-studio.js
```

Lalu generate API key baru di menu Tools dan jalankan bot seperti biasa.
Cookies dan pengaturan kamu tetap tersimpan, tidak perlu diisi ulang.

## Menjalankan bot

1. Buka web AutoFollow Studio, menu **Tools**, kartu **Script Worker**,
   generate API key. Key berlaku 15 menit dan sekali pakai.
2. Di script pilih menu **1) Jalankan bot**.
3. Pengaturan ditanyakan satu per satu ke bawah: jaringan (Instagram
   saja / X saja / keduanya), Kecepatan Jeda Otomasi, lalu Batas dan
   Istirahat: pilih **Ikuti PR.Social** (istirahat mengikuti batas per
   jam/harian PR.Social) atau **Atur manual** (Batas Aksi / Siklus
   bawaan 50, Istirahat Otomatis bawaan 60 menit).
   Tekan Enter saja untuk memakai pengaturan terakhir/bawaan.
4. Script menampilkan info user dan saldo PR.Social, lalu meminta API
   key. Tempel key yang baru kamu generate.
5. Bot mulai mengerjakan tugas follow. Setiap tugas tampil sebagai blok
   log berwarna dengan nomor tugas, username, reward, dan baris
   `[INFO]` / `[SUKSES]` / `[PERINGATAN]` / `[ERROR]`. Saldo diperbarui
   setiap tugas selesai.

API key tidak disimpan script. Kalau bot berhenti, menjalankan lagi
berarti generate API key baru di web. Selama bot jalan, sesi script
dicek berkala tiap 5 menit ke server AutoFollow Studio; bila akses akun
berakhir atau sesi digantikan API key baru di tempat lain, bot berhenti
otomatis.

Untuk berhenti, tekan **Ctrl+C** sekali. Bot berhenti rapi, membatalkan
tugas aktif yang belum terkonfirmasi, dan menampilkan ringkasan sesi.
Riwayat log lengkap juga tersimpan di `autofollow-studio.log` di folder
yang sama, tanpa cookies dan tanpa API key.

Menu lain:

- **6) Lihat info user & saldo** — info akun, saldo, statistik, dan akun
  tertaut PR.Social.
- **7) Penarikan Otomatis (Auto-Withdraw)** — pilih Nominal tetap (USD)
  atau Maksimal (seluruh saldo yang ada saat itu, minimal $0.1),
  metode/jaringan, dan alamat tujuan (boleh dikosongkan untuk
  memakai alamat tersimpan di PR.Social), lalu aktifkan. Selama bot
  jalan saldo dicek tiap 15 menit dan penarikan diajukan otomatis saat
  saldo mencapai nominal, atau seluruh saldo pada mode Maksimal.
  Pastikan alamat sesuai jaringan yang dipilih; salah jaringan bisa
  membuat dana hilang.
- **8) Update Script Worker** — cek versi terbaru dan update dari
  menu ini (lihat bagian Update otomatis di atas). Kalau menu 8 bilang
  repo sudah paling baru tapi tampilan masih versi lama, file kamu
  sebenarnya sudah ter-update: tekan 10) Keluar, jalankan ulang, lalu
  generate API key baru. Cookies dan config tidak perlu diisi ulang.
- **9) Dashboard Lokal (web)** — tampilan seperti web utama, dibuka di
  browser perangkat ini dari alamat localhost yang dicetak terminal
  (token acak per jalan wajib dipakai). Mulai/stop follow, pengaturan,
  saldo, log, Penarikan Otomatis, dan cookies dari halaman itu.
  Pengaturan dan Penarikan Otomatis di dashboard langsung tersimpan
  otomatis setiap diubah, tanpa tombol simpan; notifikasi sukses/gagal
  muncul di pojok kanan atas. Keluar ada di menu **10**.

## Aturan penting

- **Jangan jalankan script bersamaan** dengan Worker web, Extension,
  atau Auto-Ambil untuk akun yang sama. Tugasnya akan bentrok.
- Jangan bagikan cookies, file `autofollow-studio.config.json`, tautan
  impor cookies, atau API key ke siapa pun, termasuk yang mengaku admin.
- Tugas yang butuh screenshot akan dibatalkan dan dilewati otomatis,
  karena terminal tidak bisa screenshot. Itu normal.
- Bila Instagram menjawab 302, sesi ditolak dari perangkat/jaringan ini,
  bukan berarti cookies mati. Bila 429, akun sedang dibatasi sementara
  dan bot otomatis menunggu lebih lama. Beri jeda beberapa jam atau
  ganti jaringan (WiFi/data), dan jangan paksa jalan.
- Follow otomatis berisiko kena action-block, pembatasan, sampai ban
  dari Instagram/X. Pakai jeda wajar, bawaan Normal 10-15 detik, dan
  gunakan dengan bijak.

## Masalah umum

- **API key ditolak** — key sudah lewat 15 menit atau sudah pernah
  dipakai. Generate key baru di menu Tools, lalu jalankan lagi.
- **Versi lama tidak bisa dipakai** — update dulu lewat menu **8) Update Script Worker**
  seperti di atas, API key baru saja tidak cukup.
- **Cookies PR.Social kedaluwarsa** — login ulang di pr.social, salin
  cookies terbaru, ganti lewat menu 2 atau impor ulang lewat menu 5.
  API key kamu belum terpakai dalam kondisi ini.
- **Belum ada akun tertaut di PR.Social** — tautkan akun Instagram/X di
  situs PR.Social dan jadikan akun utama.
- **Bot berhenti sendiri setelah jalan lama** — sesi berakhir dan
  terdeteksi pada cek berkala. Baca pesan `[ERROR]` terakhir, lalu
  generate API key baru bila akses akunmu masih aktif.

Panduan lebih lengkap ada di [CARA-PAKAI.md](CARA-PAKAI.md).

## Lisensi

Copyright (c) 2026 Wirdiyan Bagas Kusumashadi (WBK). All rights
reserved. Script ini hanya boleh dipakai oleh pengguna AutoFollow Studio
yang berhak, untuk akunnya sendiri. Menyalin, mengubah, membagikan
ulang, atau menjualnya dilarang.
Lihat [LICENSE](LICENSE) untuk ketentuan lengkapnya.

## Tombol Ctrl+C di Termux (stop bot)

Bot dihentikan dengan **Ctrl+C**. Di Termux cara cepatnya: tahan
tombol **Volume Bawah** lalu tekan **C** di keyboard.

Supaya tombol **CTRL** muncul di baris tombol tambahan Termux,
jalankan sekali:

```bash
mkdir -p ~/.termux
echo "extra-keys = [['ESC','/','-','HOME','UP','END','PGUP'],['TAB','CTRL','ALT','LEFT','DOWN','RIGHT','PGDN']]" >> ~/.termux/termux.properties
termux-reload-settings
```

Sesudah itu baris tombol tambahan berisi tombol **CTRL**: tekan
**CTRL** lalu **C** untuk menghentikan bot. Bila file
`~/.termux/termux.properties` sudah punya baris `extra-keys`, edit
baris yang ada itu (tambahkan `'CTRL'` ke daftarnya) jangan menambah
baris `extra-keys` kedua, lalu jalankan `termux-reload-settings`.
