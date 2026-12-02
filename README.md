# Aplikasi Perpustakaan (App Perpustakaan)

## Deskripsi
Aplikasi Perpustakaan adalah sistem manajemen perpustakaan berbasis web yang dibangun menggunakan Laravel 12/13 untuk memenuhi tugas mata kuliah Framework di Politeknik Elektronika Negeri Surabaya (PENS).

## Fitur Utama
- **Autentikasi & Middleware**: Login/logout berbasis session, role check (`admin` vs `petugas`), serta halaman profil dan ganti password.
- **Manajemen Master Data**: CRUD Buku (beserta relasi kategori & eager loading), Kategori (khusus admin), dan Anggota (lengkap dengan pencarian & riwayat peminjaman).
- **Transaksi Peminjaman**: CRUD Peminjaman multi-buku (`loans` & `loan_items`), tombol pengembalian buku (`kembalikan`), dan badge status berwarna.
- **REST API**: Endpoint JSON untuk `books`, `members`, `loans`, dan `stats` menggunakan API Resource (lihat [API.md](./API.md)).
- **Dashboard & Laporan via Konsumsi API**: Halaman Dashboard (`GET /api/stats`) dan Laporan Peminjaman (`GET /api/loans`) menggunakan Laravel HTTP Client (`Http::get()`).

## Cara Menjalankan Project Secara Lokal

1. **Clone repository ini**
   ```bash
   git clone https://github.com/Kristt15/app-perpustakaan.git
   cd app-perpustakaan
   ```

2. **Install dependency PHP & JavaScript**
   ```bash
   composer install
   npm install
   ```

3. **Salin file environment, atur `INTERNAL_API_URL`, dan generate application key**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Pastikan pada file `.env` terdapat konfigurasi berikut (agar panggilan HTTP internal tidak mengalami *deadlock* pada `php artisan serve`):
   ```env
   INTERNAL_API_URL=http://127.0.0.1:8011
   APP_FAKER_LOCALE=id_ID
   ```

4. **Jalankan migrasi dan seeder database**
   ```bash
   php artisan migrate:fresh --seed
   ```

5. **Jalankan dua development server secara bersamaan**
   Halaman **Dashboard** (`/`) dan **Laporan Peminjaman** (`/loans/report`) memanggil REST API internal melalui `Http::get()`, sehingga diperlukan dua instance `php artisan serve` di port berbeda:
   - Terminal 1 (Server utama untuk browser):
     ```bash
     php artisan serve --port=8000
     ```
   - Terminal 2 (Server khusus API internal):
     ```bash
     php artisan serve --port=8011
     ```

6. **Buka aplikasi di browser**
   Akses `http://127.0.0.1:8000` dan login menggunakan salah satu akun hasil seeding:
   - **Admin**: `admin@pens.ac.id` / `password`
   - **Petugas 1**: `petugas1@pens.ac.id` / `password`
   - **Petugas 2**: `petugas2@pens.ac.id` / `password`

## Dokumentasi Tambahan
- Dokumentasi REST API: [API.md](./API.md)
- Skenario Demo UAS: [DEMO.md](./DEMO.md)

## Konsep MVC

**Model** adalah bagian yang bertanggung jawab mengelola data, relasi antar tabel, dan logika bisnis aplikasi yang berhubungan dengan database. **View** adalah bagian tampilan (HTML/Blade template) yang menampilkan data kepada pengguna. **Controller** bertindak sebagai penghubung antara Model dan View, menerima request dari pengguna, memproses data atau validasi, lalu mengirimkan hasilnya ke View atau mengembalikan response JSON untuk API.
