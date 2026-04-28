# ☕ Garage Coffee — Sistem Manajemen Kafe

<p align="center">
  <strong>Garage Coffee</strong> adalah sistem manajemen kafe lengkap berbasis web yang dibangun dengan <a href="https://laravel.com">Laravel 11</a>. Mencakup POS (Point of Sale), Kitchen Display System (KDS), E-Menu digital, manajemen inventori, dan laporan penjualan.
</p>

---

## 📋 Fitur Utama

### 🖥️ Point of Sale (POS) — Kasir
- Antarmuka kasir yang intuitif dan responsif
- Pencarian produk berdasarkan kategori
- Dukungan varian produk (ukuran, topping, dll.)
- Pembayaran tunai dengan perhitungan kembalian otomatis
- Cetak struk digital

### 🍳 Kitchen Display System (KDS) — Barista
- Tampilan pesanan real-time untuk barista
- Update status pesanan (pending → processing → completed)
- Notifikasi pesanan baru

### 📱 E-Menu Digital (Web)
- Menu digital yang dapat diakses pelanggan via browser
- Detail produk dengan modal interaktif
- Pemesanan mandiri dengan pembayaran QRIS
- Cek status pesanan secara real-time

### 📊 Admin Dashboard
- **Dashboard**: Ringkasan penjualan, grafik pendapatan, pesanan terbaru
- **Produk**: CRUD produk dengan kategori, varian, dan resep bahan baku
- **Kategori**: Manajemen kategori produk
- **Bahan Baku**: Manajemen stok bahan baku & transaksi stok
- **Pesanan**: Riwayat semua pesanan (POS & QRIS)
- **Laporan**: Laporan penjualan harian/bulanan dengan ekspor PDF & Excel

### 🔐 Autentikasi & Otorisasi
- Login multi-role (Admin, Kasir, Barista)
- Manajemen hak akses berbasis role (Spatie Permission)
- Laravel Breeze untuk autentikasi

---

## 🛠️ Tech Stack

| Layer | Teknologi |
|-------|-----------|
| **Backend** | PHP 8.2+, Laravel 11 |
| **Frontend** | Blade Templates, Tailwind CSS, Alpine.js |
| **Build Tool** | Vite |
| **Database** | MySQL 8.0+ / MariaDB 10.6+ |
| **Auth** | Laravel Breeze, Spatie Laravel-Permission |
| **PDF Export** | Barryvdh DomPDF |
| **Excel Export** | Maatwebsite Excel |
| **Image Processing** | Intervention Image |

---

## 📦 Prasyarat

Pastikan perangkat Anda sudah terinstall:

- **PHP** ≥ 8.2 (dengan ekstensi: `openssl`, `pdo_mysql`, `mbstring`, `tokenizer`, `xml`, `ctype`, `json`, `bcmath`, `gd`)
- **Composer** ≥ 2.x
- **Node.js** ≥ 18 LTS & **npm**
- **MySQL** ≥ 8.0 atau **MariaDB** ≥ 10.6
- **Git**

---

## 🚀 Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/WildanFadillah1512/garage-coffe.git
cd garage-coffe
```

### 2. Install Dependensi PHP

```bash
composer install
```

### 3. Install Dependensi Frontend

```bash
npm install
```

### 4. Konfigurasi Environment

```bash
cp .env.example .env        # Linux/Mac
copy .env.example .env       # Windows
```

Edit file `.env` dan sesuaikan konfigurasi database:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=garage_coffee
DB_USERNAME=root
DB_PASSWORD=              # isi password MySQL jika ada
```

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Buat Database

Buat database `garage_coffee` di MySQL:

```sql
CREATE DATABASE garage_coffee;
```

### 7. Jalankan Migrasi & Seeder

```bash
php artisan migrate
php artisan db:seed
```

> Seeder akan membuat akun default, kategori, produk contoh, dan data demo.

### 8. Buat Symbolic Link untuk Storage

```bash
php artisan storage:link
```

---

## ▶️ Menjalankan Aplikasi

Buka **dua terminal** dan jalankan masing-masing perintah:

**Terminal 1 — Laravel Server:**
```bash
php artisan serve
```

**Terminal 2 — Vite Dev Server:**
```bash
npm run dev
```

Buka browser dan akses: **http://127.0.0.1:8000**

---

## 👤 Akun Default

Setelah menjalankan seeder, akun berikut tersedia:

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@garagecoffee.com` | `password` |
| Kasir | `kasir@garagecoffee.com` | `password` |
| Barista | `barista@garagecoffee.com` | `password` |

> ⚠️ **Penting**: Segera ubah password default setelah deploy ke production!

---

## 📁 Struktur Proyek

```
garage-coffe/
├── app/
│   ├── Http/Controllers/
│   │   ├── Admin/          # Dashboard, Produk, Kategori, Bahan Baku, Laporan
│   │   ├── Barista/        # Kitchen Display System (KDS)
│   │   ├── Cashier/        # Point of Sale (POS)
│   │   └── Web/            # E-Menu publik
│   ├── Models/             # Eloquent Models
│   └── Services/           # Business logic (OrderService)
├── database/
│   ├── migrations/         # Skema database
│   └── seeders/            # Data awal (role, produk, demo)
├── resources/
│   └── views/
│       ├── admin/          # Halaman admin
│       ├── barista/        # Halaman KDS
│       ├── cashier/        # Halaman POS
│       ├── public/         # E-Menu & QRIS
│       └── layouts/        # Layout templates
├── routes/
│   └── web.php             # Definisi routing
├── public/                 # Assets publik
└── .env.example            # Template environment
```

---

## 🏗️ Build untuk Production

```bash
npm run build
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
```

---

## 🐛 Troubleshooting

| Masalah | Solusi |
|---------|--------|
| `Class not found` | Jalankan `composer dump-autoload` |
| CSS/JS tidak muncul | Pastikan `npm run dev` berjalan, atau jalankan `npm run build` |
| 404 pada route | Jalankan `php artisan route:clear` |
| Database connection refused | Pastikan MySQL berjalan dan cek `.env` |
| Permission denied (storage) | Jalankan `php artisan storage:link` dan beri hak akses pada folder `storage/` dan `bootstrap/cache/` |

---

## 📄 Lisensi

Proyek ini menggunakan lisensi [MIT](https://opensource.org/licenses/MIT).

---

<p align="center">Dibuat dengan ❤️ untuk <strong>Garage Coffee</strong></p>
