# PANDUAN LENGKAP SISTEM MANAJEMEN INVENTARIS SADEWA

## DAFTAR ISI
1. [Pengenalan Sistem](#pengenalan-sistem)
2. [Fitur Utama](#fitur-utama)
3. [Persyaratan Sistem](#persyaratan-sistem)
4. [Instalasi dan Konfigurasi](#instalasi-dan-konfigurasi)
5. [Struktur Database](#struktur-database)
6. [Penggunaan Sistem](#penggunaan-sistem)
7. [Manajemen Pengguna](#manajemen-pengguna)
8. [Manajemen Inventaris](#manajemen-inventaris)
9. [Sistem Pelaporan](#sistem-pelaporan)
10. [Sistem QR Code](#sistem-qr-code)
11. [Laporan dan Cetak](#laporan-dan-cetak)
12. [Troubleshooting](#troubleshooting)

---

## PENGENALAN SISTEM

**SADEWA** adalah sistem manajemen inventaris berbasis web yang dibangun menggunakan framework Laravel. Sistem ini dirancang untuk membantu organisasi dalam mengelola inventaris barang, melacak lokasi barang, menangani pelaporan kerusakan, dan memantau proses perbaikan.

### Tujuan Sistem
- Mengelola data inventaris barang secara terpusat
- Memudahkan pelacakan lokasi barang menggunakan QR Code
- Menyediakan sistem pelaporan kerusakan yang terstruktur
- Memantau status perbaikan barang dari awal hingga selesai
- Menghasilkan laporan inventaris dan perbaikan

---

## FITUR UTAMA

### 1. **Manajemen Pengguna dengan Role-Based Access Control**
   - Sistem autentikasi dengan login/logout
   - Dua level akses: **Admin** dan **User**
   - Setiap pengguna memiliki role yang menentukan akses fitur

### 2. **Manajemen Data Master**
   - **Kategori Barang**: Mengelompokkan barang berdasarkan kategori
   - **Merk Barang**: Mengelola data merk/merk barang
   - **Lokasi Barang**: Menyimpan informasi lokasi penyimpanan barang

### 3. **Manajemen Inventaris Barang**
   - CRUD (Create, Read, Update, Delete) data barang
   - Upload gambar barang
   - Generate QR Code otomatis untuk setiap barang
   - Informasi lengkap: kode barang, nama, deskripsi, kategori, merk, lokasi

### 4. **Sistem Pelaporan Kerusakan**
   - User dapat membuat pelaporan kerusakan dengan scan QR Code
   - Admin dapat melihat dan mengelola pelaporan masuk
   - Status pelaporan: Menunggu → Sedang Diperbaiki → Selesai

### 5. **Sistem Feedback dan Analisis**
   - Admin dapat memberikan analisis perbaikan
   - User dapat memberikan feedback/balasan terhadap analisis

### 6. **Sistem QR Code**
   - Generate QR Code otomatis saat menambah barang baru
   - Scan QR Code untuk identifikasi cepat barang
   - QR Code berisi kode barang unik

### 7. **Laporan dan Cetak**
   - Laporan Inventaris (untuk Admin)
   - Laporan Perbaikan (untuk Admin)
   - Cetak laporan perbaikan per item (untuk User)

### 8. **Dashboard Informasi**
   - Statistik total inventaris
   - Statistik lokasi
   - Statistik pelaporan (menunggu, selesai)
   - Tabel pelaporan terbaru

---

## PERSYARATAN SISTEM

### Server Requirements
- **PHP**: >= 8.1
- **Composer**: Latest version
- **Database**: MySQL/MariaDB
- **Web Server**: Apache/Nginx
- **Extension PHP**:
  - OpenSSL PHP Extension
  - PDO PHP Extension
  - Mbstring PHP Extension
  - Tokenizer PHP Extension
  - XML PHP Extension
  - Ctype PHP Extension
  - JSON PHP Extension
  - BCMath PHP Extension
  - Fileinfo PHP Extension

### Dependencies
- Laravel Framework 10.x
- Laravel UI 4.x
- Endroid QR Code 6.x
- DomPDF 2.x
- Sweet Alert 7.x

---

## INSTALASI DAN KONFIGURASI

### 1. Clone atau Download Project
```bash
cd D:\Backup PROJEK\xampp\htdocs\SADEWA
```

### 2. Install Dependencies
```bash
composer install
npm install
```

### 3. Konfigurasi Environment
Salin file `.env.example` menjadi `.env`:
```bash
copy .env.example .env
```

Edit file `.env` dan sesuaikan konfigurasi:
```env
APP_NAME=SADEWA
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost/SADEWA/public

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=

FILESYSTEM_DISK=local
```

### 4. Generate Application Key
```bash
php artisan key:generate
```

### 5. Buat Database
Buat database baru di MySQL dengan nama sesuai yang ada di `.env`:
```sql
CREATE DATABASE nama_database CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 6. Jalankan Migration
```bash
php artisan migrate
```

### 7. Buat Storage Link (untuk file upload)
```bash
php artisan storage:link
```

### 8. Seed Database (Opsional)
Jika ada seeder untuk data awal:
```bash
php artisan db:seed
```

### 9. Compile Assets
```bash
npm run dev
# atau untuk production
npm run build
```

### 10. Jalankan Server Development
```bash
php artisan serve
```

Akses aplikasi di: `http://localhost:8000`

---

## STRUKTUR DATABASE

### Tabel: `roles`
Menyimpan data role pengguna.
- `id` (Primary Key)
- `role` (String) - Nama role: 'admin' atau 'user'
- `timestamps`

### Tabel: `users`
Menyimpan data pengguna sistem.
- `id` (Primary Key)
- `name` (String) - Nama pengguna
- `email` (String, Unique) - Email pengguna
- `email_verified_at` (Timestamp, Nullable)
- `password` (String) - Password ter-hash
- `role_id` (Foreign Key → roles.id)
- `remember_token`
- `timestamps`

### Tabel: `kategoris`
Menyimpan kategori barang.
- `id` (Primary Key)
- `kategori` (String, Unique) - Nama kategori
- `timestamps`

### Tabel: `merks`
Menyimpan merk/merk barang.
- `id` (Primary Key)
- `merk` (String, Unique) - Nama merk
- `timestamps`

### Tabel: `lokasis`
Menyimpan lokasi penyimpanan barang.
- `id` (Primary Key)
- `lokasi` (String, Unique) - Nama lokasi
- `timestamps`

### Tabel: `barangs`
Menyimpan data inventaris barang.
- `id` (Primary Key)
- `kd_barang` (String, Unique) - Kode barang (format: BRG-XXXXXX)
- `gambar` (String, Nullable) - Path gambar barang
- `nm_barang` (String) - Nama barang
- `deskripsi` (Text) - Deskripsi barang
- `tgl_penambahan` (Date, Nullable) - Tanggal penambahan
- `kategori_id` (Foreign Key → kategoris.id)
- `merk_id` (Foreign Key → merks.id)
- `lokasi_id` (Foreign Key → lokasis.id)
- `timestamps`

### Tabel: `pelaporans`
Menyimpan data pelaporan kerusakan.
- `id` (Primary Key)
- `judul` (String) - Judul pelaporan
- `deskripsi` (Text) - Deskripsi masalah
- `status` (Enum) - Status: 'menunggu', 'sedang diperbaiki', 'selesai'
- `barang_id` (Foreign Key → barangs.id)
- `timestamps`

### Tabel: `feedback`
Menyimpan analisis perbaikan dari admin.
- `id` (Primary Key)
- `analisis_perbaikan` (Text) - Analisis perbaikan
- `pelaporan_id` (Foreign Key → pelaporans.id, Unique)
- `timestamps`

### Tabel: `feedback_replies`
Menyimpan balasan feedback dari user.
- `id` (Primary Key)
- `feedback_replies` (Text) - Isi balasan
- `feedback_id` (Foreign Key → feedback.id)
- `timestamps`

### Relasi Database
```
users → roles (Many to One)
barangs → kategoris (Many to One)
barangs → merks (Many to One)
barangs → lokasis (Many to One)
barangs → pelaporans (One to Many)
pelaporans → feedback (One to One)
feedback → feedback_replies (One to One)
```

---

## PENGGUNAAN SISTEM

### A. Akses Sistem

1. **Login**
   - Buka browser dan akses URL aplikasi
   - Masuk ke halaman login
   - Masukkan email dan password
   - Klik tombol "Login"

2. **Logout**
   - Klik menu logout di sidebar/navbar
   - Atau akses route `/logout`

### B. Dashboard

Setelah login, pengguna akan diarahkan ke dashboard yang menampilkan:
- **Admin**: Statistik lengkap dan tabel pelaporan menunggu & sedang dikerjakan
- **User**: Statistik dan tabel status pelaporan mereka

---

## MANAJEMEN PENGGUNA

### Registrasi Pengguna Baru

1. Akses halaman registrasi
2. Isi form:
   - Nama
   - Email
   - Password
   - Konfirmasi Password
3. Sistem akan membuat akun dengan role default (biasanya 'user')
4. Untuk mengubah role, edit langsung di database atau buat seeder

### Role dan Akses

#### **ADMIN**
Memiliki akses penuh ke semua fitur:
- ✅ Dashboard
- ✅ Manajemen Barang (CRUD)
- ✅ Manajemen Kategori (CRUD)
- ✅ Manajemen Merk (CRUD)
- ✅ Manajemen Lokasi (CRUD)
- ✅ Melihat Pelaporan Masuk
- ✅ Mengubah Status Pelaporan
- ✅ Memberikan Analisis Perbaikan
- ✅ Laporan Inventaris
- ✅ Laporan Perbaikan
- ✅ Melihat Pelaporan Selesai

#### **USER**
Memiliki akses terbatas:
- ✅ Dashboard
- ✅ Melihat Daftar Barang
- ✅ Melihat Kategori, Merk, Lokasi
- ✅ Tambah Pelaporan Baru (dengan scan QR)
- ✅ Cek Status Pelaporan
- ✅ Memberikan Feedback/Balasan
- ✅ Melihat Pelaporan Selesai
- ✅ Cetak Laporan Perbaikan

---

## MANAJEMEN INVENTARIS

### 1. Manajemen Kategori

**Akses**: Admin & User (hanya lihat), Admin (CRUD)

**Menu**: `/kategori`

**Fitur**:
- **Tambah Kategori**: Klik tombol "Tambah Kategori", isi nama kategori, simpan
- **Edit Kategori**: Klik tombol edit, ubah nama, simpan
- **Hapus Kategori**: Klik tombol hapus (hanya jika tidak ada barang yang menggunakan kategori tersebut)

### 2. Manajemen Merk

**Akses**: Admin & User (hanya lihat), Admin (CRUD)

**Menu**: `/merk`

**Fitur**:
- **Tambah Merk**: Klik tombol "Tambah Merk", isi nama merk, simpan
- **Edit Merk**: Klik tombol edit, ubah nama, simpan
- **Hapus Merk**: Klik tombol hapus (hanya jika tidak ada barang yang menggunakan merk tersebut)

### 3. Manajemen Lokasi

**Akses**: Admin & User (hanya lihat), Admin (CRUD)

**Menu**: `/lokasi`

**Fitur**:
- **Tambah Lokasi**: Klik tombol "Tambah Lokasi", isi nama lokasi, simpan
- **Edit Lokasi**: Klik tombol edit, ubah nama, simpan
- **Hapus Lokasi**: Klik tombol hapus (hanya jika tidak ada barang yang menggunakan lokasi tersebut)

### 4. Manajemen Barang

**Akses**: Admin & User (lihat), Admin (CRUD)

**Menu**: `/barang`

#### A. Menambah Barang Baru

1. Klik tombol "Tambah Barang"
2. Isi form:
   - **Gambar**: Upload gambar barang (format: jpeg, jpg, png)
   - **Nama Barang**: Nama lengkap barang
   - **Deskripsi**: Deskripsi detail barang
   - **Tanggal Penambahan**: Tanggal barang ditambahkan (opsional)
   - **Kategori**: Pilih kategori dari dropdown
   - **Merk**: Pilih merk dari dropdown
   - **Lokasi**: Pilih lokasi dari dropdown
3. Klik "Simpan"
4. Sistem akan:
   - Generate kode barang otomatis (format: BRG-XXXXXX)
   - Generate QR Code otomatis
   - Menyimpan gambar ke storage
   - Menyimpan QR Code ke storage

#### B. Melihat Detail Barang

1. Klik tombol "Detail" pada barang yang diinginkan
2. Halaman detail menampilkan:
   - Informasi lengkap barang
   - Gambar barang
   - QR Code barang
   - Daftar pelaporan terkait barang tersebut

#### C. Edit Barang

1. Klik tombol "Edit" pada barang yang diinginkan
2. Ubah data yang diperlukan
3. Gambar dapat diganti (jika tidak diubah, gambar lama tetap digunakan)
4. Klik "Simpan"

#### D. Hapus Barang

1. Klik tombol "Hapus" pada barang yang diinginkan
2. Konfirmasi penghapusan
3. Sistem akan menghapus:
   - Data barang
   - Gambar barang
   - QR Code barang
   - Semua pelaporan terkait (cascade delete)

---

## SISTEM PELAPORAN

### 1. Tambah Pelaporan (User)

**Akses**: User

**Menu**: `/tambah-pelaporan`

**Langkah-langkah**:

1. **Scan QR Code Barang**
   - Gunakan fitur scan QR Code di halaman
   - Arahkan kamera ke QR Code barang
   - Sistem akan otomatis mengisi data barang

2. **Isi Form Pelaporan**
   - **Judul**: Judul pelaporan (contoh: "Monitor tidak menyala")
   - **Deskripsi**: Deskripsi detail masalah
   - Pastikan barang sudah terdeteksi dari scan QR

3. **Submit Pelaporan**
   - Klik tombol "Kirim Pelaporan"
   - Pelaporan akan tersimpan dengan status "menunggu"

### 2. Pelaporan Masuk (Admin)

**Akses**: Admin

**Menu**: `/pelaporan-masuk`

**Fitur**:
- Melihat semua pelaporan yang belum selesai
- Filter berdasarkan status

**Aksi yang dapat dilakukan**:

#### A. Lihat Detail Pelaporan
1. Klik tombol "Detail" pada pelaporan
2. Halaman detail menampilkan:
   - Informasi pelaporan
   - Data barang terkait
   - Status pelaporan
   - Form analisis perbaikan (jika belum ada)
   - Feedback dari user (jika ada)

#### B. Ubah Status ke "Sedang Diperbaiki"
1. Di halaman detail pelaporan
2. Klik tombol "Perbaiki"
3. Status akan berubah menjadi "sedang diperbaiki"

#### C. Selesaikan Pelaporan
1. Di halaman detail pelaporan
2. Isi form "Analisis Perbaikan" (wajib)
3. Klik tombol "Selesai"
4. Status akan berubah menjadi "selesai"
5. Analisis perbaikan akan tersimpan

### 3. Cek Pelaporan (User)

**Akses**: User

**Menu**: `/cek-pelaporan`

**Fitur**:
- Melihat semua pelaporan yang dibuat oleh user tersebut
- Melihat status setiap pelaporan

**Aksi yang dapat dilakukan**:

#### A. Lihat Detail Pelaporan
1. Klik tombol "Detail" pada pelaporan
2. Halaman detail menampilkan:
   - Informasi pelaporan
   - Data barang terkait
   - Status pelaporan
   - Analisis perbaikan dari admin (jika sudah selesai)
   - Form untuk memberikan feedback/balasan

#### B. Memberikan Feedback
1. Di halaman detail pelaporan yang sudah selesai
2. Isi form "Feedback/Balasan"
3. Klik tombol "Kirim Feedback"
4. Feedback akan tersimpan dan dapat dilihat admin

### 4. Pelaporan Selesai

**Akses**: Admin & User

**Menu**: `/pelaporan-selesai`

**Fitur**:
- Melihat semua pelaporan dengan status "selesai"
- Cetak laporan perbaikan (User)

**Cetak Laporan** (User):
1. Klik tombol "Cetak Laporan" pada pelaporan yang diinginkan
2. Sistem akan generate PDF laporan perbaikan
3. PDF berisi:
   - Informasi pelaporan
   - Data barang
   - Analisis perbaikan
   - Feedback (jika ada)

---

## SISTEM QR CODE

### Generate QR Code

QR Code otomatis di-generate saat:
- Menambah barang baru
- QR Code disimpan di: `storage/app/public/qrcode/BRG-XXXXXX.png`

### Format QR Code

QR Code berisi kode barang unik (format: `BRG-XXXXXX`)

### Scan QR Code

**Cara Scan**:
1. Buka halaman "Tambah Pelaporan"
2. Klik tombol "Scan QR Code"
3. Izinkan akses kamera
4. Arahkan kamera ke QR Code barang
5. Sistem akan otomatis mendeteksi dan mengisi data barang

**API Endpoint Scan**:
- Route: `POST /scan`
- Request: `{ "qr": "BRG-XXXXXX" }`
- Response: Data barang jika ditemukan

### Menampilkan QR Code

QR Code dapat dilihat di:
- Halaman detail barang
- Dapat di-download untuk dicetak dan ditempelkan pada barang fisik

---

## LAPORAN DAN CETAK

### 1. Laporan Inventaris (Admin)

**Akses**: Admin

**Menu**: `/laporan-inventaris`

**Fitur**:
- Melihat daftar semua barang inventaris
- Filter berdasarkan kategori, merk, atau lokasi
- Cetak laporan dalam format PDF

**Cetak Laporan**:
1. Klik tombol "Cetak Laporan"
2. Sistem akan generate PDF laporan inventaris
3. PDF berisi:
   - Daftar semua barang
   - Informasi lengkap setiap barang
   - Total jumlah barang

### 2. Laporan Perbaikan (Admin)

**Akses**: Admin

**Menu**: `/laporan-perbaikan`

**Fitur**:
- Melihat statistik perbaikan
- Filter berdasarkan periode waktu
- Cetak laporan dalam format PDF

**Cetak Laporan**:
1. Klik tombol "Cetak Laporan"
2. Sistem akan generate PDF laporan perbaikan
3. PDF berisi:
   - Statistik pelaporan
   - Daftar pelaporan
   - Analisis perbaikan

### 3. Cetak Laporan Perbaikan Per Item (User)

**Akses**: User

**Menu**: `/pelaporan-selesai`

**Fitur**:
- Cetak laporan perbaikan untuk pelaporan tertentu
- Format PDF

---

## TROUBLESHOOTING

### Masalah Umum dan Solusi

#### 1. Error "Storage link tidak ditemukan"
**Solusi**:
```bash
php artisan storage:link
```

#### 2. QR Code tidak muncul
**Solusi**:
- Pastikan storage link sudah dibuat
- Cek permission folder `storage/app/public/qrcode`
- Pastikan QR Code sudah di-generate saat menambah barang

#### 3. Gambar tidak muncul
**Solusi**:
- Pastikan storage link sudah dibuat
- Cek permission folder `storage/app/public/gambar`
- Pastikan file gambar terupload dengan benar

#### 4. Error saat scan QR Code
**Solusi**:
- Pastikan browser mendukung akses kamera
- Izinkan akses kamera di browser
- Pastikan QR Code valid dan dapat dibaca

#### 5. Error "Route not found"
**Solusi**:
```bash
php artisan route:clear
php artisan cache:clear
php artisan config:clear
```

#### 6. Error database connection
**Solusi**:
- Cek konfigurasi database di file `.env`
- Pastikan database sudah dibuat
- Pastikan kredensial database benar
- Jalankan migration: `php artisan migrate`

#### 7. Error saat generate PDF
**Solusi**:
- Pastikan package DomPDF sudah terinstall: `composer require barryvdh/laravel-dompdf`
- Cek permission folder storage
- Pastikan font tersedia untuk PDF

#### 8. Error saat upload gambar
**Solusi**:
- Cek ukuran file (max upload size di PHP)
- Pastikan format file sesuai (jpeg, jpg, png)
- Cek permission folder `storage/app/public/gambar`

### Maintenance Commands

```bash
# Clear semua cache
php artisan optimize:clear

# Clear cache config
php artisan config:clear

# Clear cache route
php artisan route:clear

# Clear cache view
php artisan view:clear

# Optimize aplikasi
php artisan optimize
```

---

## KEAMANAN

### Best Practices

1. **Password**
   - Gunakan password yang kuat
   - Jangan share password dengan orang lain
   - Ubah password secara berkala

2. **Environment File**
   - Jangan commit file `.env` ke repository
   - Pastikan `.env` memiliki permission yang tepat

3. **Database**
   - Gunakan kredensial database yang kuat
   - Backup database secara berkala
   - Jangan expose kredensial database

4. **File Upload**
   - Validasi tipe file yang diizinkan
   - Batasi ukuran file upload
   - Scan file untuk malware (jika memungkinkan)

5. **Session**
   - Logout setelah selesai menggunakan sistem
   - Jangan biarkan session aktif terlalu lama

---

## BACKUP DAN RESTORE

### Backup Database

```bash
# Backup database MySQL
mysqldump -u root -p nama_database > backup.sql
```

### Backup File Storage

```bash
# Backup folder storage
# Windows
xcopy storage\app\public backup\storage /E /I

# Linux/Mac
cp -r storage/app/public backup/storage
```

### Restore Database

```bash
# Restore database MySQL
mysql -u root -p nama_database < backup.sql
```

---

## KONTAK DAN DUKUNGAN

Untuk pertanyaan, bug report, atau saran perbaikan, silakan hubungi tim pengembang.

---

## CHANGELOG

### Version 1.0.0
- Initial release
- Fitur manajemen inventaris
- Sistem pelaporan kerusakan
- QR Code integration
- Laporan dan cetak PDF

---

## LISENSI

Sistem ini menggunakan lisensi MIT. Lihat file LICENSE untuk detail lebih lanjut.

---

**Dokumen ini dibuat untuk membantu pengguna memahami dan menggunakan sistem SADEWA dengan efektif.**
