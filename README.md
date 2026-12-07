# Frozen Food App — Versi 2 (Teman)

Aplikasi web pencatatan produk frozen food dengan PHP Native, Bootstrap 5, dan MySQL/MariaDB (PDO).

## Fitur
- CRUD Produk (nama, harga, stok)
- CRUD Kategori
- CRUD Supplier
- Pengelompokan produk per kategori & supplier (dengan filter)

## Instalasi
1. Salin folder ke `htdocs` (misalnya `C:\xampp\htdocs\frozen-food-app`).
2. Import `database/schema.sql` lalu `database/seed.sql` ke database MySQL (database `db_frozen_food`).
3. Sesuaikan kredensial database pada file `config.php` (DB_HOST, DB_NAME, DB_USER, DB_PASS).
4. Buka `http://localhost/frozen-food-app/index.php` pada browser.

## Struktur
```
frozen-food-app-teman/
├── index.php
├── config.php
├── includes/
├── assets/css/custom.css
├── produk/
├── kategori/
└── supplier/
```
