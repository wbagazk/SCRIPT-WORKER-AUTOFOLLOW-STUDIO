# Cara Pakai — Skrip Lokal AutoFollow Studio v2.0.1

## 1. Pasang Node.js

- **Termux (Android):**
  ```bash
  pkg update && pkg install nodejs
  ```
- **Desktop (Windows/macOS/Linux):** pasang Node.js LTS (versi 18 atau
  lebih baru) dari https://nodejs.org, lalu buka terminal/PowerShell.

Cek versi: `node --version` (harus v18 ke atas).

## 2. Unduh skrip

Unduh file `autofollow-studio.js` dari halaman Script Worker web AutoFollow,
simpan di folder yang mudah diakses. Di Termux misalnya folder home:

```bash
cd ~
ls autofollow-studio.js
```

## 3. Siapkan cookies

Login di browser (desktop lebih mudah) ke masing-masing situs, lalu salin
cookies dengan ekstensi **Cookie-Editor** (Export → format JSON atau header
string, dua-duanya diterima skrip):

- **PR.Social** — dari pr.social (wajib ada cookie `token`).
- **Instagram** — dari instagram.com (wajib `sessionid`, `ds_user_id`,
  `csrftoken`).
- **X/Twitter** — dari x.com (wajib `auth_token`; `ct0` bila ada, kalau
  tidak ada akan diambil otomatis).

Cookies Instagram dan X **tidak harus dua-duanya terisi** — cukup salah
satu jaringan. Mode **Instagram saja** boleh tanpa cookies X, mode
**X/Twitter saja** boleh tanpa cookies Instagram, dan mode **Keduanya**
cukup satu jaringan terisi (jaringan yang cookies-nya kosong dilewati
dengan peringatan, tugasnya tidak diambil). Yang wajib selalu ada hanya
cookies PR.Social dan minimal satu jaringan.

Pastikan juga akun Instagram/X kamu sudah **tertaut sebagai akun utama** di
PR.Social. Jangan kirim cookies ke siapa pun, termasuk admin.

## 4. Jalankan dan isi cookies (sekali saja)

```bash
node autofollow-studio.js
```

Banner **AutoFollow Studio** dan menu akan muncul. Cara termudah mengisi
cookies: di halaman **Script Worker** web tekan **Salin Cookies
Tersimpan**, lalu di skrip pilih menu **5) Impor cookies dari link** dan
tempel tautannya — cookies tersimpan di profil web kamu terpasang
otomatis (tautan sekali pakai, berlaku 15 menit, jangan dibagikan;
tautan yang hanya memuat satu jaringan juga diterima).
Atau isi manual lewat menu **2, 3, 4** (tempel lalu Enter; JSON
Cookie-Editor multi-baris juga bisa). Untuk mengosongkan cookies yang
sudah tersimpan, buka menu ganti cookies jaringan itu lalu langsung
Enter.
Cookies tersimpan di `autofollow-studio.config.json` di samping skrip,
jadi langkah ini tidak perlu diulang tiap running — kecuali cookies
kedaluwarsa, ganti lagi lewat menu yang sama.

> File `autofollow-studio.config.json` berisi cookies kamu. **Jangan
> dibagikan** ke siapa pun.

Tidak ada menu Pengaturan. Jaringan (Instagram saja / X saja / keduanya)
dan **pengaturan Worker** (Kecepatan Jeda Otomasi, Batas Aksi / Siklus,
Istirahat Otomatis — sama seperti Worker web) ditanyakan singkat saat
**Jalankan bot** (kosong = pakai terakhir/bawaan). Server tidak bisa dipilih: server
**tertanam dari asal unduhan** — zip dari web utama menunjuk
autofollow.wbk.my.id, zip dari staging menunjuk
staging.autofollow.wbk.my.id — jadi API key di-generate di halaman
Script Worker web asal unduhan itu. Info user, saldo, statistik, dan
akun tertaut PR.Social bisa dilihat di menu **6**. Penarikan saldo
otomatis diatur di menu **7) Penarikan Otomatis (Auto-Withdraw)**.
Update versi lewat menu **8) Update Script Worker** di terminal:
menu ini update otomatis — folder hasil `git clone` repo resmi
di-update dengan `git pull`, hasil zip dari menu Tools menarik file
terbaru dari website AutoFollow dan mengganti file skrip ini sendiri
(file lama dicadangkan, config cookies tidak disentuh). Sesudah
update keluar (menu **10**), jalankan ulang skrip, lalu generate API
key baru. Update berikutnya cukup dari menu 8 ini, tanpa unduh zip
lagi, baik hasil clone maupun zip. Keluar ada di menu **10**. Menu 7:
pilih Nominal tetap atau Maksimal (seluruh saldo saat itu, minimal
$0.1), metode/jaringan, dan alamat tujuan
(boleh dikosongkan untuk memakai alamat tersimpan di PR.Social), lalu
aktifkan. Selama bot jalan saldo dicek tiap 15 menit; saldo mencapai
nominal -> satu penarikan diajukan, berikutnya menunggu yang berjalan
dibayar. Bila gagal, fitur dijeda sampai diaktifkan ulang dari menu 7.
Pastikan alamat sesuai jaringan yang dipilih — salah jaringan bisa
membuat dana hilang.

## 5. Generate API key, lalu Jalankan bot

Setiap kali akan menjalankan bot:

1. Buka **halaman Script Worker** di web AutoFollow, generate API key skrip
   (`afscript_...`). Key berlaku **15 menit** dan **sekali pakai**.
2. Di skrip pilih menu **1) Jalankan bot**.
3. Skrip menampilkan info user & saldo PR.Social, lalu meminta API key —
   tempel key yang baru di-generate.
4. Bot mulai mengerjakan tugas follow Instagram/X, menampilkan log
   `[INFO]` / `[PERINGATAN]` / `[SUKSES]` / `[ERROR]`, saldo diperbarui
   tiap tugas selesai.

API key **tidak disimpan** skrip. Kalau bot berhenti (selesai, Ctrl+C,
terminal ditutup), running berikutnya generate key baru lagi di web.

Selama bot jalan, status sesi skrip dicek berkala **tiap 5 menit** ke
server AutoFollow (token sesi hanya di memori proses, tidak disimpan ke
file). Cek dilakukan di sela antar tugas, jadi tugas yang sedang
berjalan tidak diganggu.

Alternatif tanpa menu (cookies harus sudah tersimpan):

```bash
node autofollow-studio.js --run --max 20
```

API key tetap diminta lewat prompt.

## 6. Berhenti

Tekan **Ctrl+C** sekali; bot berhenti rapi dan membatalkan tugas aktif yang
belum terkonfirmasi. **Ringkasan sesi** selalu ditampilkan di akhir (tugas
sukses, tugas gagal/dilewati, reward sesi, saldo terakhir, alasan berhenti,
dan error terakhir bila ada), dan layar **tidak dibersihkan** saat kembali
ke menu, jadi riwayat log tetap bisa dibaca/digulir ke atas.

Skrip juga **berhenti otomatis dan keluar sepenuhnya** (tidak kembali ke
menu) bila pada cek sesi tiap 5 menit server menolak sesi, misalnya karena
**status permanen dicabut admin**, **sesi kedaluwarsa**, atau **API key
baru diverifikasi di tempat lain sehingga sesi lama mati**. Pesan
`[ERROR]`-nya menyebut penyebab dari server. Untuk jalan lagi, generate
API key baru lalu jalankan ulang.

Bila cek sesi gagal karena gangguan jaringan/server sesaat, skrip
menampilkan `[PERINGATAN]`, tetap jalan, dan mencoba lagi 5 menit
kemudian. Baru setelah 3 kegagalan beruntun skrip berhenti dan keluar;
satu cek berhasil mereset hitungan.

## Masalah umum

- **"Cookies PR.Social kedaluwarsa"** — login ulang di pr.social, salin
  cookies terbaru, ganti lewat menu 2. API key kamu belum terpakai dalam
  kondisi ini.
- **"API key ditolak"** — key mungkin sudah lewat 15 menit atau sudah
  pernah dipakai. Generate key baru di web, jalankan lagi.
- **Skrip berhenti sendiri dan keluar setelah jalan lama** — kemungkinan
  sesi berakhir (status permanen dicabut admin, sesi kedaluwarsa, atau
  API key baru diverifikasi sehingga sesi lama mati) dan terdeteksi pada
  cek sesi tiap 5 menit. Baca pesan `[ERROR]` terakhir, lalu generate API
  key baru bila masih berhak jalan.
- **"Belum ada akun ... tertaut di PR.Social"** — tautkan akun Instagram/X
  di situs PR.Social dan jadikan akun utama.
- **Tugas butuh screenshot dilewati** — normal; terminal tidak bisa
  screenshot, skrip membatalkan tugas itu dan lanjut ke tugas berikutnya.
- **Instagram soft-block / action block** — akun dibatasi sementara.
  Istirahatkan akun beberapa jam; jangan dipaksa jalan.
- **Jangan jalan bersamaan** dengan Worker web / Ekstensi / Auto-Ambil
  untuk akun yang sama.

## Risiko

Follow otomatis berisiko kena action-block, pembatasan, sampai ban dari
Instagram/X. Pakai jeda wajar (preset Kecepatan Jeda Otomasi, bawaan Normal
10-15 detik antar tugas) dan
gunakan dengan bijak.

## Bila Instagram menjawab 302/429

- **302** = sesi ditolak dari perangkat/IP ini, bukan vonis cookies mati.
- **429** = dibatasi sementara; bot otomatis jeda lebih lama.
- Jangan jalankan skrip dan worker web bersamaan di akun yang sama.
- Bila terus berulang, ganti jaringan (WiFi/data) atau beri jeda beberapa jam.

## Tampilan log bot (v1.0.6)

Setiap tugas tampil sebagai blok berwarna cerah: `TASK 1 #<nomor>`,
`Username:`, `Reward:`, lalu `Log:` berisi baris `[INFO]`/`[SUKSES]`/
`[PERINGATAN]`/`[ERROR]` berurutan ke bawah, ditutup garis pemisah
sebelum tugas berikutnya. ERROR berwarna merah terang supaya terbaca
jelas; warna lain cerah. Di terminal tanpa warna formatnya sama,
hanya tanpa kode warna.

## Pengaturan sama seperti Worker web (v1.0.8)

Pengaturan skrip sama isi + istilahnya dengan pengaturan **Worker web
PR.Social**, ditanyakan singkat saat **Jalankan bot** (kosong/Enter =
pakai terakhir/bawaan, tersimpan di file konfigurasi):

- **Kecepatan Jeda Otomasi** — jeda acak antar tugas: Sangat Lambat
  (22-30 detik), Lambat (15-22 detik), **Normal (10-15 detik) -
  Rekomendasi (bawaan)**, Cepat (8-10 detik), Sangat Cepat (6-8 detik).
  Pilih dengan angka 1-5 atau nama preset.
- **Batas Aksi / Siklus** (bawaan **50**, rentang 1-100) — maksimal
  follow sukses **per platform** sebelum otomatis istirahat.
- **Istirahat Otomatis (menit)** (bawaan **60**, rentang 1-240) —
  durasi istirahat saat batas siklus penuh; sesudahnya bot **lanjut
  otomatis**. Batas dan istirahat ditanyakan terpisah, satu per satu.

Contoh tampilan saat Jalankan bot (satu pengaturan per baris ke bawah,
Enter = tetap memakai nilai sekarang):

```text
Pengaturan bot:
Jaringan:
  1) Instagram saja
  2) X/Twitter saja
  3) Instagram + X/Twitter
Sekarang: Instagram + X/Twitter
Pilih jaringan (1-3, Enter = tetap):

Kecepatan Jeda Otomasi:
  1) Sangat Lambat (22-30 detik)
  2) Lambat (15-22 detik)
  3) Normal (10-15 detik) - Rekomendasi
  4) Cepat (8-10 detik)
  5) Sangat Cepat (6-8 detik)
Sekarang: Normal (10-15 detik) - Rekomendasi
Pilih kecepatan (1-5, Enter = tetap):

Batas Aksi / Siklus:
  Sekarang: 50 follow sukses per platform
  Isi angka 1-100, Enter = tetap
Batas Aksi / Siklus:

Istirahat Otomatis:
  Sekarang: 60 menit
  Isi angka 1-240 menit, Enter = tetap
Istirahat Otomatis (menit):
```

Jadi bot **tidak** istirahat tiap 10 tugas (itu perilaku v1.0.7 yang
sudah diganti): istirahat terpicu setelah **batas aksi per siklus
tercapai** di satu platform. Selama platform itu istirahat, platform
lain yang belum mencapai batas tetap jalan; bila semua istirahat, bot
menampilkan hitung mundur sisa waktu lalu lanjut sendiri. Antrian
tugas kosong sesaat atau PR.Social sedang *paused* hanya ditunggu
singkat lalu dicek lagi, bukan istirahat panjang. Ctrl+C tetap
berhenti rapi kapan pun, termasuk selama istirahat.

Skrip berjalan seperti mode **Auto-Pilot** Worker web (tanpa Batas
Auto 1-per-1): refresh otomatis, kerjakan hingga batas follow per
platform, istirahat, lalu lanjut otomatis. **Cooldown juga terdeteksi
otomatis dari PR.Social**: bila PR.Social melaporkan batas per
jam/harian follow (sinyal *hourly* pada daftar tugas) atau menjeda
jaringan (*paused*), bot istirahat dengan hitung mundur selama waktu
yang diminta PR.Social — mana yang lebih dulu berlaku antara sinyal
PR.Social dan settingan Istirahat Otomatis — lalu lanjut otomatis.

## File log (v1.0.7)

Semua riwayat log juga ditulis ke `autofollow-studio.log` di samping
skrip (ditambah terus/append, tanpa cookies, token, atau API key). Kalau
bot berhenti tiba-tiba atau errornya sudah tergulir jauh, buka file itu
dan lihat baris-baris terakhir; bagian itulah yang dikirim bila melapor
ke admin. Jangan kirim `autofollow-studio.config.json` (berisi cookies).

## Catatan v1.0.27

Tampilan pengaturan saat Jalankan bot diubah jadi vertikal: jaringan,
kecepatan jeda, Batas Aksi / Siklus, dan Istirahat Otomatis ditanyakan
satu per satu ke bawah, tiap pilihan satu baris bernomor, nilai
sekarang jelas, Enter mempertahankan nilai lama. Logika, nilai
bawaan, dan rentang tidak berubah.

## Catatan v2.0.0

Update besar: Dashboard Lokal (web) di menu **9**: tampilan seperti web utama,
dibuka di browser dari alamat localhost yang dicetak terminal
(token acak per jalan wajib dipakai, hanya bisa dibuka dari
perangkat ini). Fiturnya sesuai script: mulai/stop follow,
pengaturan jaringan, kecepatan, Batas dan Istirahat (termasuk
mengikuti PR.Social), info saldo, log, Penarikan Otomatis, dan
cookies. Pengaturan dan Penarikan Otomatis di dashboard
langsung tersimpan otomatis setiap diubah, tanpa tombol simpan;
notifikasi sukses/gagal muncul di pojok kanan atas. API key tetap
diminta saat Jalankan bot dan tidak disimpan. Keluar sekarang
menu **10**.

Batas dan Istirahat juga bisa mengikuti PR.Social: pilih
**Ikuti PR.Social** saat Jalankan bot, istirahat mengikuti batas
per jam/harian PR.Social; atau tetap atur manual seperti biasa.

Penarikan Otomatis sekarang bisa **Nominal tetap** atau **Maksimal**:
mode Maksimal menarik seluruh saldo yang ada saat itu (minimal $0.1,
atau minimum metode PR.Social bila lebih tinggi), diatur di menu 7
atau Dashboard Lokal. Pilihan yang sama ada di web pada bagian
Penarikan Otomatis.

Menu 8 sekarang memeriksa versi file di disk: kalau file sudah
ter-update tapi tampilan masih versi lama, keluar (menu 10) lalu
jalankan ulang `node autofollow-studio.js`, generate API key baru.
Cookies dan config tidak perlu diisi ulang.

## Catatan v2.0.1

Pengaturan dan Penarikan Otomatis di Dashboard Lokal (menu **9**)
langsung tersimpan otomatis setiap diubah, tanpa tombol simpan;
notifikasi sukses/gagal muncul di pojok kanan atas. Sesudah update,
keluar (menu **10**), jalankan ulang skrip, lalu generate API key
baru. Cookies dan config tidak perlu diisi ulang.
