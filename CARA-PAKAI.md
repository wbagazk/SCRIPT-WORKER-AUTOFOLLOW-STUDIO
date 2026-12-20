# Cara Pakai — Skrip Lokal AutoFollow Studio v1.0.26

## 1. Pasang Node.js

- **Termux (Android):**
  ```bash
  pkg update && pkg install nodejs
  ```
- **Desktop (Windows/macOS/Linux):** pasang Node.js LTS (versi 18 atau
  lebih baru) dari https://nodejs.org, lalu buka terminal/PowerShell.

Cek versi: `node --version` (harus v18 ke atas).

## 2. Unduh skrip

Clone repo ini, lalu masuk ke foldernya. Di Termux:

```bash
pkg install git
cd ~
git clone https://github.com/wbagazk/SCRIPT-WORKER-AUTOFOLLOW-STUDIO.git
cd SCRIPT-WORKER-AUTOFOLLOW-STUDIO
ls autofollow-studio.js
```

Untuk update ke versi terbaru, pakai menu **8) Update Script Worker** di terminal/Termux: menu 8 update otomatis (clone dengan `git pull`, zip dari menu Tools menarik file terbaru dari website AutoFollow), config cookies aman, sesudahnya generate API key baru. Atau jalankan `git pull` manual di folder itu.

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
cookies: di menu **Tools** web, kartu **Script Worker**, tekan **Salin Cookies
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
**Jalankan bot** (kosong = pakai terakhir/bawaan). Server tidak bisa dipilih: script
ini terhubung ke web utama AutoFollow Studio, jadi API key di-generate
di menu Tools web utama. Info user, saldo, statistik, dan
akun tertaut PR.Social bisa dilihat di menu **6**. Penarikan saldo
otomatis diatur di menu **7) Penarikan Otomatis (Auto-Withdraw)**.
Update versi lewat menu **8) Update Script Worker** di
terminal/Termux: menu 8 update otomatis — folder hasil `git clone`
di-update dengan `git pull`, hasil zip dari menu Tools menarik file
terbaru dari website AutoFollow dan mengganti file scriptnya sendiri
(file lama dicadangkan). Config cookies tidak disentuh; sesudah
update keluar (menu **9**), jalankan ulang script, lalu generate API
key baru. Update berikutnya cukup dari menu 8 ini, tanpa unduh zip
lagi, baik hasil clone maupun zip. Keluar ada di menu **9**:
atur nominal per penarikan (USD), metode/jaringan, dan alamat tujuan
(boleh dikosongkan untuk memakai alamat tersimpan di PR.Social), lalu
aktifkan. Selama bot jalan saldo dicek tiap 15 menit; saldo mencapai
nominal -> satu penarikan diajukan, berikutnya menunggu yang berjalan
dibayar. Bila gagal, fitur dijeda sampai diaktifkan ulang dari menu 7.
Pastikan alamat sesuai jaringan yang dipilih — salah jaringan bisa
membuat dana hilang.

## 5. Generate API key, lalu Jalankan bot

Setiap kali akan menjalankan bot:

1. Buka menu **Tools** di web AutoFollow, kartu **Script Worker**, generate API key skrip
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
  otomatis**. Ketik mis. `50 60` untuk batas 50 + istirahat 60 menit.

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

Sesudah itu tekan tombol **CTRL** di baris tambahan lalu **C** untuk
menghentikan bot. Bila `~/.termux/termux.properties` sudah punya
baris `extra-keys`, edit baris yang ada (tambahkan `'CTRL'`), jangan
menambah baris kedua, lalu jalankan `termux-reload-settings`.
