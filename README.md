# LabRPL — Pearl Liquid Glass

[![Laravel](https://img.shields.io/badge/Laravel-project-red)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-project-777BB4)](https://www.php.net)
[![Status](https://img.shields.io/badge/Status-development-orange)](#known-project-limitations)

> A web-based laboratory equipment and borrowing management application.

**Language / Bahasa:** English | [Bahasa Indonesia](#bahasa-indonesia)

## Overview

LabRPL is a Laravel-based application for managing laboratory equipment and borrowing workflows. The available source code includes authentication, role-aware pages, equipment management, loan requests, loan approval/rejection, stock updates, and return records.

The interface uses Blade views. Database structure is represented by Laravel migrations.

## Implemented areas visible in the source

- User registration, login, and logout routes.
- Authenticated dashboard.
- Equipment listing and detail pages.
- Admin-only equipment creation, editing, deletion, and stock updates.
- Loan request creation and history.
- Admin approval or rejection of pending loan requests.
- Return-record workflow for administrators.
- Role-based route grouping for regular users and administrators.
- Database transactions and stock validation during loan processing.

The exact production readiness of each workflow has not been independently verified.

## Technology and project structure

The repository contains Laravel-style application code:

- PHP and Laravel conventions
- Blade templates
- Laravel routing, controllers, middleware, and migrations
- MySQL settings in the provided `.env.example`
- Vercel PHP runtime configuration in `vercel.json`

Relevant directories:

```text
.
├── app/
│   └── Http/Controllers/   # Authentication, dashboard, equipment, loan, return, and user controllers
├── database/
│   └── migrations/         # Roles, equipment, loans, loan items, and return records
├── resources/
│   └── views/              # Blade pages
├── routes/
│   └── web.php             # Web routes and role restrictions
├── .env.example            # Example local environment values
├── index.php
└── vercel.json             # Existing Vercel PHP runtime configuration
```

## Local setup status

**The repository currently appears incomplete as a standalone Laravel project.** The root listing does not include a `composer.json`, a Laravel `public/` directory, or the `api/index.php` entry point referenced by `vercel.json`. The root `index.php` also refers to `../public/index.php`.

Because of these missing or inconsistent entry points, the normal Laravel installation and deployment commands cannot be guaranteed to work from this repository as it currently stands.

Before attempting a local installation, restore or confirm the missing Laravel project files, including at minimum:

- A valid root `composer.json` with the required Laravel dependencies.
- The standard Laravel `public/index.php` entry point.
- The Vercel adapter entry point expected by the deployment configuration, or an updated `vercel.json` that matches the actual project layout.
- The remaining standard Laravel bootstrap/configuration files required by the application.

Once the project structure is complete, the usual Laravel workflow will be:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Configure the database values in `.env` before running migrations. These commands are a reference workflow, not a claim that the current repository can execute them without the missing files.

## Environment

The committed `.env.example` currently specifies:

- Application name: `LabRPL`
- Local environment: `local`
- Database connection: `mysql`
- Default local database name: `labrpl`
- MySQL host and port: `127.0.0.1:3306`

Use your own local credentials. Never commit a real `.env` file, application key, database password, or production secret.

## Deployment

A `vercel.json` file is present and configures the `vercel-php@0.7.3` runtime. However, its configured function path currently does not match the visible repository root contents. Treat deployment as **unverified** until the Laravel entry points and directory layout are reconciled.

Do not expose a production deployment with debug mode enabled or placeholder credentials.

## Security considerations

- Keep authenticated routes behind the appropriate middleware.
- Keep administrative actions restricted to the admin role.
- Validate loan dates, quantities, and equipment IDs on the server.
- Preserve database transactions and stock checks when changing loan logic.
- Use environment variables for secrets and production database credentials.
- Review authorization rules and seed data before production use.

---

# Bahasa Indonesia

## Ringkasan

LabRPL adalah aplikasi berbasis Laravel untuk mengelola inventaris alat laboratorium dan alur peminjaman. Kode yang tersedia mencakup autentikasi, halaman berdasarkan peran pengguna, pengelolaan alat, pengajuan peminjaman, persetujuan atau penolakan peminjaman, pembaruan stok, dan pencatatan pengembalian.

Antarmuka menggunakan Blade dan struktur database didefinisikan melalui migration Laravel.

## Bagian fitur yang terlihat pada source code

- Route registrasi, login, dan logout.
- Dashboard untuk pengguna yang sudah login.
- Daftar dan detail alat.
- Admin dapat menambah, mengubah, menghapus alat, serta memperbarui stok.
- Pengajuan dan riwayat peminjaman.
- Admin dapat menyetujui atau menolak pengajuan yang masih menunggu.
- Alur pencatatan pengembalian untuk admin.
- Pembatasan route berdasarkan role pengguna dan admin.
- Transaksi database dan validasi stok ketika peminjaman diproses.

Keberadaan kode tidak otomatis membuktikan seluruh alur sudah lolos pengujian atau siap produksi.

## Teknologi dan struktur proyek

Repository berisi kode dengan pola Laravel:

- PHP dan konvensi Laravel
- Blade template
- Routing, controller, middleware, dan migration Laravel
- Konfigurasi MySQL pada `.env.example`
- Konfigurasi runtime PHP Vercel pada `vercel.json`

Struktur direktori penting:

```text
.
├── app/
│   └── Http/Controllers/   # Controller autentikasi, dashboard, alat, peminjaman, pengembalian, dan pengguna
├── database/
│   └── migrations/         # Role, alat, peminjaman, item peminjaman, dan pengembalian
├── resources/
│   └── views/              # Halaman Blade
├── routes/
│   └── web.php             # Route web dan pembatasan role
├── .env.example            # Contoh konfigurasi environment lokal
├── index.php
└── vercel.json             # Konfigurasi runtime PHP Vercel yang tersedia
```

## Status instalasi lokal

**Repository saat ini tampak belum lengkap sebagai proyek Laravel mandiri.** Daftar file root tidak menunjukkan `composer.json`, direktori standar Laravel `public/`, maupun entry point `api/index.php` yang dirujuk oleh `vercel.json`. File root `index.php` juga mengarah ke `../public/index.php`.

Karena entry point dan beberapa file penting tersebut belum tersedia atau belum konsisten, proses instalasi dan deployment Laravel normal belum dapat dijamin berjalan.

Sebelum instalasi lokal, pulihkan atau pastikan file proyek Laravel berikut tersedia:

- `composer.json` root dengan dependency Laravel yang sesuai.
- Entry point standar Laravel `public/index.php`.
- Entry point adapter Vercel sesuai konfigurasi, atau perbarui `vercel.json` agar sesuai struktur proyek sebenarnya.
- File bootstrap dan konfigurasi standar Laravel lainnya yang dibutuhkan aplikasi.

Setelah struktur proyek lengkap, alur Laravel yang umum digunakan adalah:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

Atur koneksi database di `.env` sebelum menjalankan migration. Perintah di atas merupakan referensi, bukan jaminan bahwa repository saat ini dapat menjalankannya tanpa file yang belum tersedia.

## Environment

File `.env.example` yang tersedia saat ini memuat:

- Nama aplikasi: `LabRPL`
- Environment lokal: `local`
- Koneksi database: `mysql`
- Nama database lokal bawaan: `labrpl`
- Host dan port MySQL: `127.0.0.1:3306`

Gunakan kredensial lokal milik sendiri. Jangan commit file `.env`, application key, password database, atau secret produksi.

## Deployment

File `vercel.json` tersedia dan mengatur runtime `vercel-php@0.7.3`. Namun, path function yang dikonfigurasi belum cocok dengan isi root repository yang terlihat. Status deployment harus dianggap **belum terverifikasi** sampai entry point Laravel dan struktur direktori diperbaiki.

Jangan publikasikan aplikasi produksi dengan debug aktif atau kredensial contoh.

## Catatan keamanan

- Lindungi route yang membutuhkan autentikasi dengan middleware yang sesuai.
- Batasi tindakan administratif untuk role admin.
- Validasi tanggal, kuantitas, dan ID alat di server.
- Pertahankan transaksi database dan pemeriksaan stok saat mengubah alur peminjaman.
- Simpan secret melalui environment variable.
- Tinjau aturan otorisasi dan data seeder sebelum aplikasi digunakan secara nyata.
