# Skenario Demo Aplikasi Perpustakaan (UAS)

## Persiapan Sebelum Demo

1. Reset dan isi ulang database dengan data demo:
   ```bash
   php artisan migrate:fresh --seed
   ```
2. Jalankan **dua instance server** di dua terminal terpisah:
   - Terminal 1 (Server utama untuk browser):
     ```bash
     php artisan serve --port=8000
     ```
   - Terminal 2 (Server internal API untuk konsumsi `Http::get()`):
     ```bash
     php artisan serve --port=8011
     ```
3. Siapkan browser (`http://127.0.0.1:8000`) dan Postman (`http://127.0.0.1:8000/api`).

### Akun Demo
| Role | Email | Password |
|---|---|---|
| Admin | `admin@pens.ac.id` | `password` |
| Petugas 1 | `petugas1@pens.ac.id` | `password` |
| Petugas 2 | `petugas2@pens.ac.id` | `password` |

---

## Urutan Langkah Demo

1. **Login sebagai admin/petugas**
   - Buka `http://127.0.0.1:8000` (otomatis diarahkan ke `/login`).
   - Login menggunakan akun admin (`admin@pens.ac.id` / `password`).
   - Tunjukkan redirect ke halaman Dashboard serta nama dan role user tampil di navbar.

2. **Tampilkan dashboard statistik**
   - Tunjukkan tiga kartu statistik (**Total Buku**, **Total Anggota**, **Peminjaman Aktif**) di halaman `/`.
   - Jelaskan bahwa data statistik diambil dari endpoint `GET /api/stats` menggunakan `Http::get()` melalui `INTERNAL_API_URL` (`http://127.0.0.1:8011`).

3. **Tambah kategori baru**
   - Buka menu **Kategori** (`/categories`), klik **+ Tambah Kategori**.
   - Isi form dan simpan; pastikan data muncul di daftar kategori dengan flash message sukses.

4. **Tambah buku dengan kategori**
   - Buka menu **Buku** (`/books`), klik **+ Tambah Buku**.
   - Pilih kategori yang tersedia (termasuk kategori baru dari langkah 3), isi field buku, lalu simpan.
   - Tunjukkan nama kategori tampil pada kolom **Kategori** (bukan `category_id` mentah).

5. **Tambah anggota baru**
   - Buka menu **Anggota** (`/members`), klik **+ Tambah Anggota**.
   - Uji validasi unik (`nim`/`email`) bila diperlukan, lalu simpan data anggota baru.

6. **Buat transaksi peminjaman**
   - Buka menu **Peminjaman** (`/loans`), klik **+ Tambah Peminjaman**.
   - Pilih anggota baru, atur tanggal pinjam & kembali, centang minimal satu buku, lalu simpan.
   - Tunjukkan bahwa petugas pencatat (`user_id`) terisi otomatis dari akun yang sedang login.

7. **Lihat daftar peminjaman aktif**
   - Di halaman `/loans`, tunjukkan transaksi baru tampil dengan badge status `Dipinjam`, nama anggota, nama petugas, dan daftar buku (hasil eager loading).

8. **Proses pengembalian buku**
   - Klik tombol **Kembalikan** pada transaksi berstatus `Dipinjam` di halaman `/loans` (atau jalankan `PUT /api/loans/{id}/kembalikan` di Postman).
   - Tunjukkan status berubah menjadi `Dikembalikan` dengan badge hijau dan `tanggal_dikembalikan` terisi.

9. **Tampilkan halaman laporan**
   - Buka menu **Laporan** (`/loans/report`).
   - Tunjukkan seluruh transaksi (termasuk pembaruan status pengembalian) tampil lengkap beserta pagination, diambil dari `GET /api/loans`.

10. **Demo REST API di Postman**
    - Jalankan `GET http://127.0.0.1:8000/api/books` (header `Accept: application/json`) -> tunjukkan struktur `BookResource` (`data`, `links`, `meta`).
    - Jalankan `GET http://127.0.0.1:8000/api/stats` -> tunjukkan jumlah `total_buku`, `total_anggota`, dan `peminjaman_aktif` sesuai data terbaru.
