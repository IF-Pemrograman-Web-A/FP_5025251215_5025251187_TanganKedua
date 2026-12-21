# FP_5025251215_5025251187_TanganKedua

| | |
|---|---|
| Kelompok | M Adhwa Athallah Tsani Anargya - 5025251215<br>Farrel Rizqi Pangestu - 5025251187 |
| Front end | React + Vite + Bootstrap 5 (folder `frontend`) |
| Back end | PHP + MySQL, REST API berformat JSON (folder `backend`) |

---

## Pengertian
**TanganKedua** adalah aplikasi web e-commerce thrift dengan konsep **one-of-one**, yaitu setiap barang unik hanya tersedia 1 buah. Aplikasi terdiri dari dua bagian:

- **Front end** berupa *single page application* (SPA) React yang dipakai pembeli dan admin.
- **Back end** berupa REST API PHP yang menyimpan data di MySQL dan mengelola autentikasi berbasis sesi.

Tersedia dua jenis akun: **buyer** (belanja, checkout, bayar) dan **admin** (mengelola produk, kategori, dan pesanan).

## Tujuan
- Memudahkan pengguna menemukan pakaian thrift berdasarkan nama, kategori, dan rentang harga.
- Menjaga akurasi stok **one-of-one** agar satu produk tidak bisa dibeli oleh dua pembeli.
- Memberi admin alat untuk mengelola produk, foto, kategori, dan memantau pesanan dalam satu tempat.
- Menyediakan alur belanja lengkap: katalog → keranjang → checkout → simulasi bayar → riwayat pesanan.

## Struktur Navigasi

```
TanganKedua
├── Navbar (selalu tampil)
│   ├── Logo -> Katalog (buyer/publik) atau Admin (admin)
│   ├── Belum login : Katalog | Keranjang | Pesanan Saya | Masuk / Daftar
│   ├── Buyer : Katalog | Keranjang (n) | Pesanan Saya | Buyer ({nama}) | Logout
│   └── Admin : Kelola Produk | Kategori | Pesanan Masuk | Admin ({nama}) | Logout
│
├── Katalog (/) -> cari, filter kategori, filter rentang harga
│   └── Tambah ke Keranjang
├── Login (/login) -> Login / Daftar Buyer
├── Keranjang (/cart) -> hapus item, checkout
├── Pesanan Saya (/orders) -> simulasi bayar
└── Admin (/admin?tab=...) -> hanya untuk akun admin
    ├── Tab Kelola Produk (products)
    ├── Tab Kategori (categories)
    └── Tab Pesanan Masuk (orders)
```

| Halaman | Route | File |
|---|---|---|
| Katalog | `/` | `src/pages/Catalog.jsx` |
| Masuk / Daftar | `/login` | `src/pages/Login.jsx` |
| Keranjang | `/cart` | `src/pages/Cart.jsx` |
| Pesanan Saya | `/orders` | `src/pages/Orders.jsx` |
| Admin | `/admin` | `src/pages/Admin.jsx`, `src/pages/admin/*` |

## Fitur

### Buyer
- **Katalog produk** lengkap dengan foto, nama, brand, grade (`A`/`B`/`C`), harga, kategori, dan status (`available`/`sold`).
- **Pencarian dan filter** berdasarkan nama, kategori, serta harga minimum dan maksimum.
- **Registrasi, login, logout**. Menambah ke keranjang dan checkout hanya bisa dilakukan Buyer.
- **Keranjang**: tambah produk, hapus item, dan total harga. Produk yang sama tidak bisa ditambahkan dua kali.
- **Checkout**: keranjang diubah menjadi pesanan berstatus `pending` dan keranjang dikosongkan.
- **Simulasi bayar**: pesanan berubah menjadi `paid` dan produk otomatis berstatus `sold`.
- **Riwayat pesanan**: melihat pesanan sendiri beserta status dan itemnya.
- **Sesi tetap terjaga** saat halaman di-refresh.

### Admin
- **Mengelola produk**: tambah, ubah, hapus, dan unggah foto produk.
- **Mengelola kategori**: tambah, ubah, hapus. Kategori yang masih dipakai produk tidak bisa dihapus.
- **Melihat pesanan masuk**: semua pesanan dari semua pembeli, filter status `pending`/`paid`, dan total pendapatan lunas.

### Aspek tambahan
- **Responsif**: tampilan menyesuaikan layar HP, tablet, dan desktop dengan Bootstrap 5.3 + CSS custom.
- **Interaktif tanpa reload**: loading state, toast notifikasi, konfirmasi hapus, dan pesan error/sukses.
- **Media support**: upload foto produk dengan validasi format (JPG/PNG/WEBP/GIF), ukuran maksimal 5 MB, dan nama file acak.
- **Konsep one-of-one**: status produk menjadi `sold` setelah dibayar dan produk tidak bisa dibeli lagi.

## Alur User

```mermaid
flowchart TD
    A[Katalog] --> B[Cari dan filter produk]
    B --> C{Tambah ke keranjang}
    C -- Belum login --> D[Login atau Daftar Buyer]
    D --> A
    C -- Sudah login --> E[Produk masuk keranjang]
    E --> F[Keranjang]
    F --> G{Checkout}
    G -- Ada produk sold --> H[Pesan error, hapus item sold]
    H --> F
    G -- Semua available --> I[Order dibuat status pending, keranjang kosong]
    I --> J[Pesanan Saya]
    J --> K[Simulasi Bayar]
    K --> L{Produk masih available?}
    L -- Tidak --> M[Pesan error sudah terjual]
    L -- Ya --> N[Order paid, produk sold]
```

**Langkah singkat (buyer):**
1. Buka katalog, cari atau filter produk, lalu klik `+ Tambah ke Keranjang` (login dulu jika belum).
2. Buka `Keranjang`, periksa item, lalu klik `Checkout Sekarang`.
3. Di halaman `Pesanan Saya`, klik `Simulasi Bayar` pada pesanan berstatus `pending`.
4. Pesanan menjadi `paid` dan produk berubah menjadi `sold`.

**Langkah singkat (admin):** login dengan akun admin, buka menu **Admin**, lalu kelola data pada tab Kelola Produk, Kategori, dan Pesanan Masuk.

## Rancangan Data

Database: **`thrift_its`**

### ERD

```mermaid
erDiagram
    users {
        int id PK
        varchar name
        varchar username UK
        varchar password "hash bcrypt"
        enum role "buyer atau admin"
        timestamp created_at
    }
    categories {
        int id PK
        varchar name UK
        text description
    }
    products {
        int id PK
        int category_id FK
        varchar name
        varchar brand
        enum grade "A, B, C"
        decimal price
        enum status "available atau sold"
        varchar image_url
        timestamp created_at
    }
    cart_items {
        int id PK
        int user_id FK
        int product_id FK
        int quantity "selalu 1"
        timestamp created_at
    }
    orders {
        int id PK
        int user_id FK
        decimal total_price
        enum status "pending atau paid"
        timestamp created_at
    }
    order_items {
        int id PK
        int order_id FK
        int product_id FK
        decimal price
        int quantity
    }

    users ||--o{ cart_items : memiliki
    users ||--o{ orders : membuat
    categories ||--o{ products : berisi
    products ||--o{ cart_items : ada_di
    products ||--o{ order_items : dipesan
    orders ||--|{ order_items : terdiri_dari
```

## Keamanan dan Kepemilikan Data

### Kepemilikan data
| Data | Pemilik | Siapa yang boleh mengakses |
|---|---|---|
| Akun (`users`) | Pemilik akun | Diri sendiri melalui `auth.php` |
| Produk dan kategori | Admin | Semua orang boleh melihat. Hanya admin yang boleh menambah, mengubah, dan menghapus |
| Keranjang (`cart_items`) | Buyer yang membuat | Hanya pemilik keranjang |
| Pesanan (`orders`, `order_items`) | Buyer yang membuat | Buyer melihat pesanannya sendiri; admin melihat semua pesanan |

### Mekanisme keamanan yang diterapkan
- **Password di-hash** dengan `password_hash()` (bcrypt) dan diverifikasi dengan `password_verify()`.
- **Autentikasi sesi PHP** dengan cookie `HttpOnly` dan `SameSite=Lax`, berlaku 7 hari, serta `session_regenerate_id(true)` saat login/register.
- **Kontrol akses berbasis peran** di sisi server (`requireAuth()`, `requireAdmin()`, `requireBuyer()`). Pembatasan di front end hanya untuk tampilan, sedangkan penegakannya ada di back end.
- **Isolasi data**: keranjang dan pesanan buyer difilter berdasarkan `user_id` sesi.
- **Prepared statement (PDO)** pada semua query untuk mencegah SQL injection.
- **Validasi input**: username, password, nama, kategori, brand, grade, harga, status, dan kepemilikan produk/kategori.
- **Transaksi dan penguncian baris** (`FOR UPDATE`) saat checkout dan pembayaran agar produk one-of-one tidak terjual dua kali.
- **Validasi upload foto**: hanya JPG, PNG, WEBP, GIF (dicek MIME asli), maksimal 5 MB, nama file diacak, dan hanya admin.
- **CORS dibatasi** berdasarkan `CORS_ORIGIN`.
- **Proteksi `.env`**: tidak di-commit (`.gitignore`) dan aksesnya diblokir `.htaccess`.
- **Proteksi relasi data**: produk yang sudah ada di `order_items` dan kategori yang masih dipakai produk tidak dapat dihapus.

## Teknologi

| Lapisan | Teknologi |
|---|---|
| Front end | React 18, Vite 8, Bootstrap 5.3, CSS custom, Fetch API |
| Back end | PHP 8+ (PDO), REST API JSON, sesi PHP |
| Database | MySQL/MariaDB (`thrift_its`) |
| Tools | XAMPP (Apache + MySQL), Node.js 20.19+ / 22+, npm, Git |

## Kriteria Proyek

### Kriteria wajib
- Implement CRUD
- Modular
- Responsive
- Media Support
- Framework-based
- Interactivity
- Deployability

### Kriteria tambahan
- Offline-capability: belum diimplementasikan
- Accessibility-friendly: dasar (label form, `aria-label`, `alt`, `role="dialog"`), belum diaudit Lighthouse
- Testability: belum ada automated test atau koleksi Postman; pengujian masih manual

## Akun Demo

Akun tersedia setelah mengimpor `database/seed.sql`.

| Role | Username | Password |
|---|---|---|
| Buyer | `buyer` | `buyer123` |
| Admin | `admin` | `admin123` |

Seed juga berisi 3 kategori awal dan 4 contoh produk thrift (3 `available`, 1 `sold`).

## Cara Menjalankan

1. **Database** — jalankan MySQL di XAMPP, lalu import `schema.sql` dan `seed.sql`:

   ```bash
   cd /Applications/XAMPP/xamppfiles/htdocs/fppweb
   /Applications/XAMPP/xamppfiles/bin/mysql -u root < database/schema.sql
   /Applications/XAMPP/xamppfiles/bin/mysql -u root < database/seed.sql
   ```

   Bisa juga lewat phpMyAdmin di `http://localhost/phpmyadmin`. `schema.sql` membuat database `thrift_its` dan mereset tabel jika diimpor ulang.

2. **Back end** — pastikan Apache XAMPP berjalan dan folder proyek berada di `/Applications/XAMPP/xamppfiles/htdocs/fppweb`. Backend tersedia di `http://localhost/fppweb/backend`. Konfigurasi default sudah cocok untuk XAMPP; jika perlu, salin `.env.example` ke `backend/.env`. Pastikan folder upload dapat ditulis:

   ```bash
   chmod -R 775 /Applications/XAMPP/xamppfiles/htdocs/fppweb/backend/uploads
   ```

3. **Front end** — jalankan Vite:

   ```bash
   cd /Applications/XAMPP/xamppfiles/htdocs/fppweb/frontend
   npm install
   npm run dev
   ```

   Buka `http://localhost:5173`. Default `API_BASE_URL` di `frontend/src/api.js` sudah mengarah ke `http://localhost/fppweb/backend`. Jika ingin mengubahnya, buat `frontend/.env`:

   ```env
   VITE_API_BASE_URL=http://localhost/fppweb/backend
   ```

## Endpoint API

Base URL lokal: `http://localhost/fppweb/backend`

**Format respons**

Respons sukses berupa JSON sesuai data endpoint, misalnya:

```json
{ "products": [], "meta": { "total": 4, "available": 3, "sold": 1, "filtered_count": 4 } }
```

Respons gagal:

```json
{ "error": true, "message": "Pesan kesalahan" }
```

Kode HTTP yang dipakai: `200`, `201`, `400` (input salah), `401` (belum login), `403` (bukan role yang sesuai), `404`, `500`.

**Akses:**
- `Publik` = tanpa login
- `Login` = harus login
- `Buyer` = hanya buyer
- `Admin` = hanya admin

### Autentikasi — `auth.php`

| Method | Endpoint | Akses | Body / Parameter | Keterangan |
|---|---|---|---|---|
| POST | `/auth.php?action=register` | Publik | `name`, `username`, `password` | Membuat akun Buyer baru (`201`) |
| POST | `/auth.php?action=login` | Publik | `username`, `password` | Membuat sesi, mengembalikan data user |
| POST | `/auth.php?action=logout` | Publik | - | Menghapus sesi |
| GET | `/auth.php` atau `/auth.php?action=me` | Login | - | Data pengguna yang sedang login. `401` bila belum login |

### Produk dan Kategori — `products.php`

| Method | Endpoint | Akses | Body / Parameter | Keterangan |
|---|---|---|---|---|
| GET | `/products.php` | Publik | `?search=` `&category_id=` `&min_price=` `&max_price=` | Daftar produk + `meta` (`total`, `available`, `sold`, `filtered_count`) |
| GET | `/products.php?id=` | Publik | `id` | Detail satu produk |
| POST | `/products.php` | Admin | `multipart/form-data`: `category_id`, `name`, `brand`, `grade`, `price`, `status`, `image` (opsional) | Tambah produk (`201`) |
| PUT | `/products.php?id=` | Admin | JSON atau `multipart/form-data` dengan `_method=PUT` | Ubah produk. Jika ganti gambar, file lama dihapus |
| DELETE | `/products.php?id=` | Admin | `id` | Hapus produk. Ditolak (`400`) jika sudah ada di `order_items` |
| GET | `/products.php?resource=categories` | Publik | `?id=` (opsional) | Daftar kategori + `product_count` dan `available_count` |
| POST | `/products.php?resource=categories` | Admin | `name`, `description` | Tambah kategori (`201`) |
| PUT | `/products.php?resource=categories&id=` | Admin | `name`, `description` | Ubah kategori |
| DELETE | `/products.php?resource=categories&id=` | Admin | `id` | Hapus kategori. Ditolak (`400`) jika masih dipakai produk |

**Upload foto produk:** format JPG/PNG/WEBP/GIF, maksimal 5 MB, disimpan di `backend/uploads/` dengan nama acak `thrift_<hex>.<ext>`.

### Keranjang — `cart.php`

| Method | Endpoint | Akses | Body / Parameter | Keterangan |
|---|---|---|---|---|
| GET | `/cart.php` | Buyer | - | Ringkasan keranjang: `items`, `item_count`, `total_price`, `available_total_price`, `has_sold_items` |
| POST | `/cart.php` | Buyer | `product_id` | Tambah produk `available` ke keranjang (`201`). Ditolak jika produk `sold` atau sudah ada di keranjang |
| DELETE | `/cart.php?id=` | Buyer | `id` (id item keranjang) | Hapus item dari keranjang |

### Pesanan — `orders.php`

| Method | Endpoint | Akses | Body / Parameter | Keterangan |
|---|---|---|---|---|
| GET | `/orders.php` | Login | `?status=` (`pending`/`paid`), `?id=` (opsional) | Buyer: pesanan sendiri. Admin: semua pesanan |
| POST | `/orders.php?action=checkout` | Buyer | `action: "checkout"` | Checkout keranjang menjadi order `pending` (`201`), keranjang dikosongkan |
| POST | `/orders.php?action=pay` | Buyer | `action: "pay"`, `order_id` | Simulasi bayar: order menjadi `paid`, produk menjadi `sold` |

## Struktur Folder

```
/Applications/XAMPP/xamppfiles/htdocs/fppweb/
├── backend/
│   ├── config/                bootstrap.php, helpers.php, cors.php, db.php, auth.php
│   ├── uploads/               foto produk hasil unggahan admin (.gitkeep)
│   ├── auth.php               register, login, logout, me
│   ├── products.php           produk + kategori (CRUD, filter, upload)
│   ├── cart.php               keranjang buyer
│   ├── orders.php             checkout, simulasi bayar, riwayat
│   └── .htaccess              blokir akses .env
├── database/
│   ├── schema.sql             struktur database thrift_its
│   └── seed.sql               akun demo, kategori, dan produk contoh
├── frontend/
│   ├── public/samples/        gambar contoh produk (.svg)
│   ├── src/
│   │   ├── pages/             Login, Catalog, Cart, Orders, Admin (+ admin/)
│   │   ├── components/        BrandLogo, Navbar, ProductCard
│   │   ├── api.js             semua pemanggilan API
│   │   ├── App.jsx            navbar dan routing berbasis state
│   │   ├── main.jsx           entry point
│   │   └── index.css          style custom
│   ├── index.html
│   ├── vite.config.js         port 5173
│   └── package.json
├── .env.example
├── .gitignore
├── .htaccess
└── README.md
```
## Link 
https://adhwa-todo.infinityfreeapp.com

## Video Demo
https://drive.google.com/file/d/1g2pRs0UfGn7Wy8ZaKcuPLZLeW-CCV_Gl/view?usp=sharingv

## Penggunaan AI
https://claude.ai/share/9feda0d3-506a-4e20-89a2-78b65b991bd9
