# Simple POS — Aplikasi Studi Kasus Pemrograman Web Lanjut (SIB)

Aplikasi Point of Sale (POS)/kasir UMKM sederhana berbasis **Laravel 13**. Ini adalah
**demonstrasi dosen** untuk mata kuliah *Pemrograman Web Lanjut* (RTI254007, Prodi D4 Sistem
Informasi Bisnis) — dibangun bertahap mengikuti RPS di
`../RPS/`, dan menjadi rujukan arsitektur bagi proyek PBL
mahasiswa.

Seluruh dokumentasi proyek ada di file ini — tidak ada file dokumentasi terpisah.

## Stack

- **Laravel 13** (PHP `^8.3`, dijalankan dengan PHP 8.4 lewat Nix)
- **SQLite** — zero-setup, file-based
- **Vite + Tailwind CSS v4 + Alpine.js** — asset bundling lewat build step (bukan CDN lagi, lihat increment 11)
- **barryvdh/laravel-dompdf** — ekspor laporan & struk sebagai PDF (increment 12)
- **Laravel Sanctum** — token-based API authentication

## Menjalankan proyek

Environment PHP disediakan lewat Nix (lihat `shell.nix`, dibuat dengan `php-init 8.4`).

```bash
# masuk shell (php + composer tersedia)
nix-shell shell.nix

# atau via direnv (sekali izinkan)
direnv allow

composer install
npm install
npm run build              # atau `npm run dev` saat mengembangkan asset
cp .env.example .env      # jika belum ada .env
php artisan key:generate
php artisan storage:link  # sekali — supaya foto produk & logo toko yang diunggah bisa diakses publik
touch database/database.sqlite
php artisan migrate:fresh --seed
php artisan serve
```

Buka `http://127.0.0.1:8000`. Asset (CSS/JS/font) di-bundle lewat Vite — jalankan `npm run build`
sekali sebelum `php artisan serve` di produksi, atau `npm run dev` saat aktif mengembangkan
(hot reload).

## Akun demo (dari seeder)

| Peran | Email | Password |
|---|---|---|
| Admin | `admin@pos.test` | `password` |
| Kasir | `kasir@pos.test` | `password` |

## Menjalankan test

```bash
nix-shell shell.nix --run "php artisan test"
```

97 test (291 assertion): login/logout, rate-limit login, otorisasi berbasis peran (kasir diblokir dari halaman
admin), transaksi POS (dekremen stok & perhitungan total), alur token API (login → transaksi),
status aktif/nonaktif produk (toggle, tidak muncul di kasir, ditolak validasi transaksi),
pembayaran tunai (kembalian, uang kurang ditolak), diskon & pajak (dipotong dari subtotal,
pajak dihitung dari `tax_percent` toko, diskon dibatasi maksimal subtotal), manajemen pengguna
(CRUD, toggle status, pengaman admin terakhir, login/token akun nonaktif diblokir), pembatalan
transaksi (stok kembali, pembatalan ganda ditolak, dikecualikan dari laporan/dashboard), upload
foto produk (simpan/ganti/hapus file lama), scan SKU (`/pos/lookup`), pengaturan toko
(nama/branding terpakai di login & struk), koreksi stok (tambah/kurang tercatat, menolak stok
negatif atau delta 0, form edit produk tidak bisa mengubah stok meski dipaksakan), laporan
(filter bulan/tahun, rentang khusus tetap mengalahkan bulan/tahun jika keduanya dikirim,
permintaan kosong tetap default bulan-berjalan, rentang tanggal terbalik fallback ke default +
flash error, granularitas tren harian vs bulanan, rekap per-kategori/per-kasir, daftar transaksi
di layar dipaginasi sementara export CSV/PDF tetap memuat seluruh rentang, import CSV), dashboard
(total/jumlah hari-ini kasir-vs-admin, stok menipis,
grafik 7 hari), aksi massal (bulk aktif/nonaktifkan produk & pengguna dengan pengaman admin
terakhir, bulk-hapus kategori), manajemen kategori (create/rename/delete diblokir selagi masih
punya produk lalu berhasil setelah dikosongkan, filter produk per-kategori), pencarian
global (produk/transaksi/pengguna, hasil pengguna admin-only, kasir hanya melihat transaksinya
sendiri), dan daftar transaksi (filter bulan/tahun dengan rentang khusus tersembunyi secara
default, bare request tetap menampilkan semua transaksi tanpa periode default, filter status,
sorting kolom, pembatalan lewat aksi baris terlihat untuk admin dan tersembunyi untuk kasir, rute pembatalan
tetap berfungsi dipicu dari daftar).

## Data seed, pagination, dan performa

`database/seeders/DatabaseSeeder.php` sengaja mengisi data dalam **skala nyata**, bukan
sekadar beberapa baris — supaya paginasi (`paginate()`) benar-benar terlihat, dan supaya cara
mengisinya sendiri jadi contoh sadar-performa, bukan cuma "lebih banyak data".

**Volume yang di-seed** (`php artisan migrate:fresh --seed`, ±2.9 detik):

| Tabel | Jumlah baris | Halaman paginasi |
|---|---|---|
| `categories` | 8 | — |
| `products` | 39 — menu kedai/foodcourt kurasi tangan (bukan sintetis), 3 sengaja stok < 10, 2 dinonaktifkan (discontinued) | 4 halaman @ `paginate(10)` |
| `transactions` | 7.380 — tersebar 36 bulan terakhir (3 tahun), meningkat bertahap dari ~60/bulan (3 tahun lalu) ke ~350/bulan (bulan berjalan) supaya filter bulan/tahun di `/reports` selalu punya data nyata untuk ditampilkan | ±492 halaman @ `paginate(15)` |
| `transaction_details` | 18.450 (1–4 item per transaksi) | — |

**Kenapa bulk insert, bukan `Model::create()` per baris.** Dengan ribuan baris, memanggil
`Transaction::create()` satu per satu berarti ribuan query individual plus overhead event
Eloquent (observer, casting, dirty-tracking) per baris — lambat dan tidak representatif untuk
skala produksi. Seeder ini membangun array PHP dulu, lalu insert transaksi & detail lewat
`DB::table(...)->insert($chunk)` dalam batch **100 baris/statement** (dijaga di bawah batas
~999 parameter terikat SQLite per statement), dibungkus satu `DB::transaction()` untuk transaksi
+ detail agar commit sekali, bukan per baris. Produk berbeda ceritanya — daftar menu kedai
realistis hanya puluhan item (bukan ratusan), jadi cukup satu `insert()` tanpa perlu chunking.
Hasilnya: 39 produk + 7.380 transaksi + 18.450 baris detail selesai dalam ±2,9 detik.

**Kenapa perlu index eksplisit — bug performa nyata yang ditemukan.** Migrasi memakai
`foreignId()->constrained()` untuk semua foreign key. Di MySQL, kolom FK otomatis ter-index;
**di SQLite, tidak** — `constrained()` hanya menambah *constraint*, bukan index. Pada skala 12
baris hal ini tidak kelihatan; pada skala ribuan baris, query listing/laporan akan melakukan
full table scan. Migrasi di proyek ini menambahkan `$table->index(...)` eksplisit pada:
`products.category_id`, `transactions.user_id`, `transactions.created_at` (dipakai `ORDER BY`
di listing transaksi dan `whereBetween` di filter laporan), `transaction_details.transaction_id`,
`transaction_details.product_id`. Dikonfirmasi dengan `EXPLAIN QUERY PLAN`:

```
SEARCH transactions USING INDEX transactions_created_at_index (created_at>? AND created_at<?)
SEARCH transaction_details USING INDEX transaction_details_transaction_id_index (transaction_id=?)
```

tanpa index eksplisit, baris di atas akan berbunyi `SCAN transactions` (full table scan).

**Membuktikan paginasi bekerja** (bukan single-page no-op): `GET /products?page=2` dan
`GET /transactions?page=2` mengembalikan baris yang benar-benar berbeda dari halaman 1
(diurutkan nama: halaman 1 diawali "Ayam Bakar Madu", halaman 2 diawali "Es Teh Manis"; invoice
tanggal berbeda pada transactions) — sudah diverifikasi manual lewat `curl`.

## Increment ↔ minggu RPS

Setiap commit git dilabeli `increment N` dan berkorespondensi dengan minggu RPS di
`Pemrograman Web Lanjut - RPS.tex`. Ini adalah artefak yang didemonstrasikan
dosen tiap minggu di kelas. Tabel di bawah ini diindeks per-increment; untuk pandangan
per-minggu (memastikan setiap pertemuan 1–16 punya baris eksplisit, termasuk minggu PBL yang
memang tidak punya increment langsung), lihat bagian 7 di `../docs/RPS-PWL-alignment-matrix.md`.

| Increment | Minggu RPS | Topik | Yang dibangun |
|---|---|---|---|
| 1 | 1 | Arsitektur web, framework, environment | Setup proyek Laravel, repo Git, SQLite |
| 2 | 2 | HTTP, MVC, routing, controller | Route & controller produk/transaksi |
| 3 | 3 | Templating, komponen, asset bundling | Layout Blade + Tailwind CDN, halaman POS |
| 4–5 | 4–5 | Desain DB, migrasi, ORM, relasi | Skema (produk, kategori, transaksi), model Eloquent, index FK |
| 6 | 6 | Validasi & sanitasi | FormRequest produk & transaksi |
| 7 | 7 | Autentikasi, RBAC | Login, middleware `role:admin` |
| — | 8 (UTS) | Milestone studi kasus | Demo aplikasi hasil increment 1–7 |
| 9 | 9 | Pengolahan data, import/export | Laporan penjualan (CSV export), import produk (CSV) |
| 10 | 10 | Arsitektur & desain API | Sanctum token auth, API produk/transaksi untuk kasir mobile, plus `php artisan api:demo` — contoh klien yang mengonsumsi API tersebut (login, ambil produk, buat transaksi) |
| 11 | 3 | Asset bundling & build pipeline | Migrasi dari Tailwind CDN ke Vite + Tailwind v4 + Alpine.js sebagai dependency ter-bundle |
| 12 | 9, 14 | Ekspor dokumen & revamp UI/UX | Laporan PDF & struk PDF (DomPDF), rekap per-hari & produk terlaris, desain ulang tampilan (design system "till & ledger") |
| 13 | 4, 10 | Perbaikan domain model & API design | Status aktif/nonaktif produk menggantikan delete (FK riwayat transaksi), paginasi & pencarian server-side di kasir dengan keranjang persisten (sessionStorage), paginasi API produk, penanganan galat stok tanpa 500 |
| 14 | 6, 9 | Alur pembayaran kasir | Metode pembayaran (tunai/QRIS/kartu), uang diterima & kembalian dengan validasi server-side, ditampilkan di struk layar & PDF |
| 15 | 7 | Manajemen pengguna (RBAC) | CRUD pengguna admin-only, status aktif/nonaktif (bukan delete — FK cascade riwayat transaksi), pemblokiran login & pencabutan token/sesi instan saat dinonaktifkan |
| 16 | 2 | Perbaikan dashboard | Kartu ringkasan jadi tautan navigasi & filter (transaksi hari ini, stok menipis), perbaikan bug CSS grafik penjualan 7 hari yang selalu kosong |
| 17 | 3 | Pembayaran tunai saja | Sederhanakan alur bayar ke tunai (drop QRIS/kartu), pagination First/Prev/…/Next/Last, keranjang di atas pada layar mobile |
| 18 | 6 | Keamanan | Rate-limit login (5x/menit per email+IP), masa berlaku token Sanctum (7 hari), kebijakan kata sandi, `APP_DEBUG=false` |
| 19 | 4 | Pembatalan transaksi | Void/cancel transaksi (admin-only) — stok dikembalikan, transaksi tetap tampil di riwayat (ditandai) tapi dikecualikan dari total laporan & dashboard |
| 20 | 2 | Pencarian server-side | Pencarian nama/SKU di produk, nama kategori, invoice/kasir di transaksi — semua kombinasi dengan filter yang sudah ada |
| 21 | 3, 5 | UX kasir & branding toko | Foto produk di grid kasir (accessor `image_url`), scan/ketik SKU langsung ke keranjang (`GET /pos/lookup`), pengaturan nama/alamat/logo toko yang dipakai di login, sidebar, dan struk/laporan PDF |
| 22 | 2, 6 | Modal & audit stok | Semua dialog konfirmasi native (`confirm()`) diganti modal Tailwind/Alpine (`Alpine.store('modal')`), SKU tampil di grid & keranjang kasir, foto produk di `/products`, koreksi stok tercatat (tabel `stock_adjustments`: siapa/kapan/kenapa) — form edit produk tidak lagi bisa mengubah stok langsung |
| 23 | 6, 9, 2 | Diskon/pajak, laporan lanjut, UX manajemen data & navigasi | Diskon & pajak per transaksi (`tax_percent` di pengaturan toko, dihitung server-side, tampil di struk layar & PDF), laporan rentang tanggal terbalik jadi flash-error+fallback (bukan kosong senyap), rekap per-kategori & per-kasir di laporan & PDF, tombol Batal/kembali di semua form create/edit, sorting kolom tabel (produk/kategori/pengguna) via `?sort=&direction=`, aksi massal (bulk aktif/nonaktifkan produk & pengguna, bulk-hapus kategori) dengan pengaman admin terakhir untuk seluruh batch, sidebar dikelompokkan (Utama/Master Data/Admin), breadcrumb di form create/edit, pencarian global (`/search`) lintas produk/transaksi/pengguna |
| 24 | 2, 3 | Revamp UX: status toggle, kategori, pencarian | Status Aktif/Nonaktif jadi toggle-switch klik-langsung (bukan badge statis + tombol terpisah), aksi baris (Sesuaikan Stok/Ubah/Hapus) dikelompokkan jadi menu kebab responsif di layar sempit; manajemen kategori: edit nama lewat modal (bukan form selalu-aktif inline), "Jumlah Produk" jadi tautan ke `/products?category_id=`, pratinjau kategori yang akan dilewati sebelum bulk-hapus dikonfirmasi; pencarian global halaman-penuh dengan highlight kata kunci, jumlah hasil per kategori, dan pesan saat hasil dipotong |
| 25 | 4, 9 | Konteks foodcourt/kafe & pencarian halaman-penuh | Data seed diganti dari mini-market ke foodcourt/kafe: 8 kategori menu (Makanan Berat, Mie & Pasta, Snack & Gorengan, Minuman Dingin, Minuman Panas, Dessert, Roti & Sarapan, Menu Spesial), item menu bertema kafe dengan harga ala kafe, identitas toko jadi "Kedai Rasa"/"Admin Kafe"/"Kasir Kafe" — membuka jalan bagi PBL untuk menambah alur open/close order dan nama PIC pemesan; pencarian global disederhanakan kembali ke navigasi halaman-penuh (form GET biasa, tanpa dropdown/fetch langsung) setelah revamp typeahead increment 24 dianggap berlebihan untuk kasus ini |
| 26 | 4 | Menu kedai skala realistis | Katalog produk dipangkas dari 300 SKU (12 kurasi + 288 varian sintetis bergaya minimarket) jadi 39 item menu kedai/foodcourt yang seluruhnya dikurasi tangan — sebuah kedai nyata punya papan menu berisi puluhan item, bukan ratusan; 3 item sengaja stok menipis dan 2 item dinonaktifkan (discontinued) sebagai data demo untuk fitur terkait |
| 27 | 2, 9 | Revamp laporan: filter bulan/tahun & anti-data-tumpah | Filter cepat bulan/tahun jadi cara utama memfilter laporan (rentang khusus tetap tersedia sebagai opsi lanjutan, dan tetap menang bila keduanya dikirim bersamaan), label periode aktif selalu tampil, kartu KPI ketiga (rata-rata per transaksi), tren penjualan jadi grafik batang yang otomatis beralih granularitas harian↔bulanan tergantung panjang rentang (menghindari tabel 365 baris untuk tampilan setahun), dan yang paling mendesak: daftar transaksi mentah di layar akhirnya dipaginasi (`paginate(15)`, konsisten dengan tabel index lain di aplikasi ini) — sebelumnya menumpuk seluruh data rentang dalam satu tabel tanpa batas; export CSV/PDF tetap memuat seluruh rentang terlepas dari paginasi di layar |
| 28 | 4 | Data seed 3 tahun, meningkat bertahap | Transaksi seed diperluas dari 120 hari terakhir (2.500 baris) jadi 36 bulan terakhir/3 tahun (7.380 baris) dengan tren meningkat (~60/bulan tiga tahun lalu naik ke ~350/bulan bulan berjalan) — supaya filter bulan/tahun di `/reports` (increment 27) selalu punya data nyata untuk bulan/tahun manapun yang dipilih, bukan kosong di luar 4 bulan terakhir; pembagian tanggal per-bulan pakai `subMonthsNoOverflow` untuk menghindari bug overflow hari lintas-bulan yang sama dengan yang diperbaiki di increment 27 |
| 29 | 2, 4, 6 | Revamp riwayat transaksi | Filter tanggal tunggal diganti rentang Dari/Sampai (konsisten dengan `/reports`) plus filter status Selesai/Dibatalkan, sorting kolom (invoice/tanggal/total) — tabel index terakhir di aplikasi ini yang belum punya sorting; pembatalan transaksi kini bisa langsung dari aksi baris di daftar (kebab menu responsif), tidak wajib buka halaman detail dulu; breadcrumb ditambahkan ke halaman detail transaksi; suffix nomor invoice diperlebar dari 3 ke 6 digit acak dan kegagalan tingkat database (mis. tabrakan invoice yang sangat jarang pada checkout bersamaan) kini ditangani sebagai flash error yang ramah, bukan pesan SQL mentah yang bocor ke kasir |
| 30 | 2 | Filter bulan/tahun di riwayat transaksi | Rentang Dari/Sampai dari increment 29 diganti jadi filter bulan/tahun sebagai cara utama (pola sama dengan `/reports`), dengan "Rentang khusus" disembunyikan di belakang toggle yang **tertutup secara default** — bukan lagi tampilan default; tanpa filter apapun `/transactions` tetap menampilkan seluruh transaksi tanpa paksaan periode default, berbeda dari `/reports` yang selalu punya rentang bulan-berjalan |

Minggu 11–15 (PBL): tim mahasiswa membangun aplikasi pada domain bisnis pilihan sendiri,
menjadikan struktur proyek ini (skema → model → controller/route → view → validasi → auth →
laporan → API) sebagai referensi arsitektur.

## Struktur fitur

- **Kasir (POS)** — `/pos`: grid produk aktif berpaginasi server-side (`paginate(24)`) dengan
  foto produk (atau lingkaran inisial jika belum ada foto), pencarian nama (`?q=`), scan/ketik
  SKU langsung ke keranjang (`GET /pos/lookup`, tanpa reload halaman), keranjang reaktif
  (Alpine.js component `posCart`) yang disimpan ke `sessionStorage` supaya bertahan lintas
  halaman/pencarian, diskon per transaksi (input kasir, dibatasi maksimal subtotal) & pajak
  (persentase dari pengaturan toko, dihitung server-side setelah diskon), pembayaran tunai
  dengan uang diterima & kembalian live sebelum simpan transaksi (stok didekremen dalam DB
  transaction dengan row lock; galat stok/uang tidak mencukupi kembali sebagai flash error,
  bukan HTTP 500).
- **Admin** — `/products`, `/categories`: CRUD produk & kategori (middleware `role:admin`),
  dengan paginasi, pencarian nama/SKU/nama-kategori server-side, sorting kolom
  (`?sort=&direction=`, whitelist per tabel), aksi massal (checkbox + bulk aktif/nonaktifkan
  produk, bulk-hapus kategori yang melewati kategori dengan produk), dan foto produk (thumbnail
  di tabel, upload disimpan di `storage/app/public`). Produk tidak pernah dihapus (riwayat
  transaksi merujuk padanya via FK) — hanya diaktifkan/dinonaktifkan lewat `is_active`
  (`PATCH /products/{id}/status` atau massal lewat `PATCH /products/bulk-status`); produk
  nonaktif tersembunyi dari kasir & API tapi tetap muncul di laporan lama. Stok tidak bisa
  diubah langsung dari form edit — hanya lewat "Sesuaikan Stok" (`PATCH /products/{id}/stock`),
  yang mencatat jumlah, alasan, dan siapa yang mengubah ke tabel `stock_adjustments` (menolak
  koreksi yang membuat stok negatif atau delta 0).
- **Pengguna** — `/users` (admin-only): CRUD akun staf (nama, email, kata sandi, peran
  admin/kasir), sorting kolom, dan aksi massal (`PATCH /users/bulk-status`). Akun juga tidak
  pernah dihapus (`transactions.user_id` cascade delete akan menghapus riwayat penjualan) —
  hanya `is_active`. Menonaktifkan akun (satu per satu atau massal) langsung memblokir login
  berikutnya, mencabut sesi web yang sedang aktif (middleware `active`), dan mencabut token
  Sanctum yang sudah terbit. Ada pengaman: admin tidak bisa menonaktifkan akun sendiri, dan
  aksi massal yang akan menyisakan nol admin aktif ditolak seluruhnya (tidak diterapkan
  sebagian).
- **Transaksi** — `/transactions`: filter bulan/tahun (`?year=&month=`) sebagai cara utama,
  dengan "Rentang khusus" (Dari/Sampai) tersembunyi di belakang toggle yang **tertutup secara
  default** — bukan tampilan default, dan menang bila diisi bersamaan dengan bulan/tahun; tanpa
  filter apapun tetap menampilkan seluruh transaksi (tidak ada periode default dipaksakan,
  berbeda dari `/reports`). Ditambah status (Selesai/Dibatalkan), pencarian invoice/nama kasir,
  sorting kolom (`?sort=&direction=` — invoice/tanggal/total). Admin bisa membatalkan transaksi
  langsung dari daftar (aksi baris, tanpa
  masuk ke halaman detail) atau dari halaman detail — keduanya lewat rute yang sama
  (`PATCH /transactions/{id}/void`, alasan wajib diisi) — stok dikembalikan, transaksi tetap
  tampil (ditandai "Dibatalkan") tapi dikecualikan dari laporan & dashboard; pembatalan ganda
  ditolak (tidak mengembalikan stok dua kali). Nomor invoice pakai suffix acak 6 digit (bukan
  3) untuk memperkecil kemungkinan tabrakan pada checkout bersamaan; kegagalan tingkat database
  (termasuk tabrakan invoice yang sangat jarang) tetap muncul sebagai flash error yang ramah,
  bukan pesan SQL mentah.
- **Laporan** — `/reports`: filter cepat bulan/tahun (default: bulan berjalan sampai hari ini,
  bukan seluruh data) dengan "Rentang khusus" opsional untuk tanggal bebas (rentang terbalik
  jatuh ke default + flash error, bukan laporan kosong senyap); label periode aktif selalu
  tampil di atas. Total penjualan, jumlah transaksi, rata-rata per transaksi, tren penjualan
  (grafik batang harian untuk rentang ≤31 hari, otomatis jadi bulanan untuk rentang setahun agar
  tidak jadi ratusan baris), produk terlaris, rekap per-kategori, rekap per-kasir (semua
  mengecualikan transaksi yang dibatalkan). Daftar transaksi mentah di bagian bawah
  **dipaginasi** (`paginate(15)`) — tidak lagi menumpuk seluruh data satu halaman; export CSV &
  PDF (`/reports/export-pdf`) tetap memuat seluruh data pada rentang, terlepas dari paginasi di
  layar. `/reports/import`: import produk dari CSV.
- **Struk PDF** — `/transactions/{id}/pdf`: unduh struk transaksi individual sebagai PDF
  (format tanda terima 80mm), termasuk subtotal/diskon/pajak (bila ada), metode bayar & kembalian.
- **Pengaturan toko** — `/settings` (admin-only): nama/alamat/telepon/logo toko dan persentase
  pajak (`tax_percent`, diterapkan otomatis ke setiap transaksi kasir), dipakai di halaman
  login, sidebar, judul tab, dan struk/laporan PDF — tidak lagi hardcode, default seed
  "Kedai Rasa".
- **Navigasi** — sidebar dikelompokkan (Utama/Master Data/Admin), breadcrumb di halaman
  create/edit, dan pencarian global lintas produk (nama/SKU), transaksi (invoice, dibatasi
  transaksi milik sendiri untuk kasir), dan pengguna (admin-only). Kotak pencarian di header
  adalah form `GET /search?q=...` biasa (navigasi halaman-penuh, konsisten dengan filter
  produk/kategori/transaksi lain di aplikasi ini) dengan tombol bersihkan dan pintasan `/` untuk
  fokus; halaman hasil menampilkan jumlah per kategori, kata kunci di-highlight, dan pesan saat
  hasil dipotong (menampilkan 10 dari N).
- **API kasir mobile** — `POST /api/login` (token Sanctum, ditolak untuk akun nonaktif, dibatasi
  5x/menit), `GET /api/products` (produk aktif, berpaginasi `paginate(20)`),
  `POST /api/transactions` (header `Authorization: Bearer <token>`).

## Model data

```
categories 1──* products 1──* transaction_details *──1 transactions *──1 users
```

- `users.role`: `admin` | `kasir`
- `transactions.total`, `transaction_details.subtotal`: dihitung server-side, bukan dari input klien.
- Index eksplisit pada semua kolom foreign key + `transactions.created_at` (lihat bagian
  "Data seed, pagination, dan performa" di atas).

## Deployment

Repo ini dikembangkan & didemonstrasikan secara lokal (`nix-shell` + `php artisan serve`,
`APP_ENV=local`) — `.env` yang di-commit sengaja tetap `local` supaya `php artisan
migrate:fresh --seed` (dipakai berulang kali sepanjang pengembangan) tidak perlu flag
`--force`. `APP_URL` sudah diarahkan ke domain nyata (`https://simple-pos.dhanifudin.com`)
untuk keperluan generate URL, tapi **`.env` di server deployment sungguhan harus override**
beberapa nilai yang tidak aman dipakai langsung dari `.env` lokal ini:

- `APP_ENV=production`, `APP_DEBUG=false` (sudah `false` di `.env` ini juga — stack trace
  tidak boleh bocor ke publik terlepas dari `APP_ENV`).
- `SESSION_SECURE_COOKIE=true` — supaya cookie sesi hanya dikirim lewat HTTPS. Sengaja
  **tidak** diaktifkan di `.env` lokal karena `php artisan serve` di sini jalan lewat HTTP
  polos (`http://127.0.0.1:8000`); mengaktifkannya lokal akan membuat cookie sesi gagal
  terkirim dan login lokal rusak.
- Rate-limit login (`throttle:login`, lihat `AppServiceProvider::boot()`) dan masa berlaku
  token Sanctum (`SANCTUM_TOKEN_EXPIRATION_MINUTES`, default 7 hari) sudah aktif di semua
  environment — tidak perlu konfigurasi tambahan saat deploy.
