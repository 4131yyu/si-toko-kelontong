<div align="center">

# 🛒 Sistem Informasi Manajemen Toko Kelontong

### Kasir cepat, stok terpantau, laporan rapi. Semua dalam satu aplikasi.

![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3-EF4223?style=for-the-badge&logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-3.7.1-0769AD?style=for-the-badge&logo=jquery&logoColor=white)
![License](https://img.shields.io/badge/License-Academic-blue?style=for-the-badge)

</div>

---

## 📖 Tentang Proyek

Aplikasi **kasir dan manajemen toko kelontong berbasis web** yang dikembangkan dengan framework **CodeIgniter 3** dan arsitektur **MVC**. Sistem ini mengotomatisasi operasional toko, mulai dari **manajemen produk dan stok**, **transaksi penjualan**, hingga **laporan penjualan dalam format PDF**.

> 🎓 Proyek UAS Mata Kuliah Pemrograman Web
> Program Studi S1 Ilmu Komputer, Fakultas Teknik, Universitas Bumigora, 2026.

---

## 📑 Daftar Isi

- [Latar Belakang](#-latar-belakang)
- [Fitur Sistem](#-fitur-sistem)
- [Teknologi](#️-teknologi)
- [Struktur Proyek](#-struktur-proyek)
- [Kebutuhan Sistem](#-kebutuhan-sistem)
- [Instalasi](#-instalasi)
- [Akun Uji Coba](#-akun-uji-coba)
- [Alur Penggunaan](#-alur-penggunaan)
- [Skema Database](#️-skema-database)
- [Anggota Tim](#-anggota-tim)
- [Catatan Tambahan](#-catatan-tambahan)

---

## 💡 Latar Belakang

Toko kelontong adalah salah satu usaha paling umum di Indonesia, namun sebagian besar masih dikelola secara manual. Masalah yang sering muncul:

- 📦 Stok barang tidak terpantau
- 🧮 Kesalahan hitung saat transaksi
- 📉 Tidak ada laporan keuangan yang terstruktur

Sistem ini hadir sebagai solusi digitalisasi yang **ringan dan langsung bisa dipakai**, dengan dua peran pengguna:

| Peran | Tugas |
|---|---|
| 👑 **Admin / Pemilik Toko** | Mengelola seluruh data dan melihat laporan bisnis |
| 🧾 **Kasir** | Memproses transaksi penjualan dengan cepat dan akurat |

---

## ✨ Fitur Sistem

| ID | Fitur | Role |
|---|---|---|
| TK-01 | 🔐 Login multi-role (Admin dan Kasir) | Admin, Kasir |
| TK-02 | 📊 Dashboard statistik: transaksi hari ini, omzet, stok menipis, produk terlaris | Admin, Kasir |
| TK-03 | 🏷️ Manajemen Kategori Produk (CRUD) | Admin |
| TK-04 | 📦 Manajemen Produk & Stok Barang (CRUD) | Admin |
| TK-05 | 💰 Transaksi Penjualan: pilih produk, total & kembalian otomatis, stok ikut berkurang | Kasir |
| TK-06 | 🧾 Riwayat Transaksi & Detail Struk | Admin, Kasir |
| TK-07 | 📄 Laporan Penjualan: filter tanggal, cetak/unduh PDF | Admin |
| TK-08 | 👥 Manajemen User / Akun (CRUD, atur role) | Admin |
| TK-09 | 🚪 Logout dengan konfirmasi sesi | Admin, Kasir |

---

## 🛠️ Teknologi

| Layer | Teknologi |
|---|---|
| **Backend** | PHP 8.1+, CodeIgniter 3 (MVC) |
| **Frontend** | HTML, CSS, Bootstrap 5, Bootstrap Icons, JavaScript, jQuery 3.7.1 |
| **Database** | MySQL / MariaDB |
| **PDF** | TCPDF (via Composer) |
| **Server Lokal** | Apache + XAMPP |

---

## 🗂️ Struktur Proyek

```
si-toko-kelontong/
├── application/
│   ├── config/          # Konfigurasi CI3 (database, routes, dll)
│   ├── controllers/     # Auth, Dashboard, Kategori, Produk, Transaksi, Laporan, User
│   ├── models/          # Model untuk setiap tabel database
│   └── views/
│       ├── templates/   # header.php, sidebar.php, footer.php
│       ├── dashboard/
│       ├── kategori/
│       ├── produk/
│       ├── transaksi/
│       ├── laporan/
│       └── user/
├── assets/
│   ├── css/             # Bootstrap 5, Bootstrap Icons, style.css
│   └── js/              # Bootstrap bundle, jQuery, transaksi.js
├── database/
│   └── toko_kelontong.sql
├── system/              # Core CodeIgniter 3
├── vendor/              # TCPDF & dependency Composer
├── composer.json
├── composer.lock
├── index.php
└── .htaccess
```

---

## 📋 Kebutuhan Sistem

- ✅ PHP 7.4 atau lebih baru (direkomendasikan PHP 8.1+)
- ✅ MySQL / MariaDB
- ✅ Apache dengan `mod_rewrite` aktif
- ✅ Composer
- ✅ XAMPP (direkomendasikan untuk penggunaan lokal)

---

## 🚀 Instalasi

### 1️⃣ Clone Repositori

```bash
git clone https://github.com/4131yyu/si-toko-kelontong.git
```

Atau salin folder project ke direktori web server:

```
C:\xampp\htdocs\si-toko-kelontong\
```

### 2️⃣ Install Dependency Composer

```bash
cd si-toko-kelontong
composer install
```

### 3️⃣ Import Database

Buka **phpMyAdmin** atau gunakan MySQL CLI, buat database baru, lalu import file SQL:

| | |
|---|---|
| **Nama database** | `toko_kelontong` |
| **File SQL** | `database/toko_kelontong.sql` |

### 4️⃣ Konfigurasi Database

Edit `application/config/database.php`:

```php
'hostname' => 'localhost',
'username' => 'root',
'password' => '',
'database' => 'toko_kelontong',
'dbdriver' => 'mysqli',
```

### 5️⃣ Konfigurasi Base URL

Edit `application/config/config.php`:

```php
$config['base_url']          = 'http://localhost/si-toko-kelontong/';
$config['index_page']        = '';
$config['composer_autoload'] = FCPATH . 'vendor/autoload.php';
```

### 6️⃣ Konfigurasi `.htaccess`

Sesuaikan `RewriteBase` dengan nama folder project:

```apache
RewriteBase /si-toko-kelontong/
```

Jika project berada langsung di root domain:

```apache
RewriteBase /
```

### 7️⃣ Jalankan Aplikasi

Aktifkan **Apache** dan **MySQL** di XAMPP, lalu buka browser:

```
http://localhost/si-toko-kelontong/
```

---

## 🔑 Akun Uji Coba

| Role | Username | Password |
|---|---|---|
| 👑 Admin | `admin` | `admin123` |
| 🧾 Kasir | `kasir1` | `kasir123` |

---

## 🔄 Alur Penggunaan

### 👑 Admin (Pemilik Toko)

1. Login dengan akun admin.
2. Buka **Dashboard** untuk melihat ringkasan transaksi, omzet, stok menipis, dan produk terlaris.
3. Kelola data di menu **Kategori** dan **Produk** (tambah, edit, hapus).
4. Kelola akun kasir di menu **Manajemen User**.
5. Pantau transaksi di menu **Riwayat Transaksi**.
6. Buka **Laporan**, filter berdasarkan tanggal, lalu cetak ke PDF.

### 🧾 Kasir

1. Login dengan akun kasir.
2. Buka menu **Transaksi**.
3. Pilih produk dan masukkan jumlah yang dibeli.
4. Tambahkan produk lain jika diperlukan.
5. Masukkan nominal pembayaran. Sistem otomatis menghitung kembalian.
6. Klik **Proses Transaksi**.
7. Sistem menyimpan transaksi, mengurangi stok, dan menampilkan struk.

---

## 🗄️ Skema Database

Sistem menggunakan **5 tabel utama**:

| Tabel | Deskripsi |
|---|---|
| `users` | Data akun login (username, password, role) |
| `kategori` | Pengelompokan produk |
| `produk` | Data barang (nama, stok, harga beli, harga jual) |
| `transaksi` | Header transaksi (kode unik, total, bayar, kembalian) |
| `detail_transaksi` | Item per transaksi (produk, jumlah, harga saat transaksi) |

> 💡 **Catatan:** Kolom `harga_satuan` di `detail_transaksi` menyimpan harga **pada saat transaksi terjadi**, bukan mengambil dari tabel `produk` secara langsung. Dengan begitu, riwayat transaksi tetap akurat meskipun harga produk berubah di kemudian hari.

---

## 👨‍💻 Anggota Tim

| Nama | NIM | Peran |
|---|---|---|
| Ni Putu Febriana Pradipta Ningrat | 24010110092 | 🎨 Desain UI/UX |
| Muhammad Abiyyu Salam | 24010110085 | 🖥️ Front-End (Views & Template CI3) |
| M. Amru Ramadan | 24010110106 | ⚙️ Back-End (Controller, Model, Database) |
| Ni Wayan Earlene Sartika Putri | 24010110124 | 📝 Dokumentasi (SRS, README, User Manual) |

---

## 📝 Catatan Tambahan

### 📄 Export PDF

Laporan penjualan memakai library **TCPDF** yang di-install via Composer:

```bash
composer require tecnickcom/tcpdf
```

Jika root project sudah memiliki `composer.lock`, cukup jalankan:

```bash
composer install --no-dev
```

### 🌐 Asset Frontend

Semua asset (Bootstrap, jQuery, Bootstrap Icons) disimpan **secara lokal** di folder `assets/`, sehingga sistem dapat berjalan **tanpa koneksi internet**.

---

<div align="center">

Dibuat dengan ❤️ oleh tim Universitas Bumigora

⭐ Kalau project ini bermanfaat, jangan lupa kasih bintang!

</div>
