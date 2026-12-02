# Dokumentasi REST API - Aplikasi Perpustakaan

Base URL: `http://127.0.0.1:8000/api`  
Header yang disarankan pada setiap request: `Accept: application/json` (dan `Content-Type: application/json` untuk request dengan body JSON).

---

## Ringkasan 11 Endpoint

| No | Method | URL | Body (jika ada) | Status Code (Sukses / Gagal) | Contoh Response |
|---|---|---|---|---|---|
| 1 | `GET` | `/api/books` (mendukung `?judul=` & `?category_id=`) | - | `200 OK` | `{"data": [{"id": 1, "judul": "Laskar Pelangi", ...}], "links": {...}, "meta": {...}}` |
| 2 | `GET` | `/api/books/{id}` | - | `200 OK` / `404 Not Found` | `{"data": {"id": 1, "judul": "Laskar Pelangi", "category": {"id": 1, "nama_kategori": "Novel"}, ...}}` |
| 3 | `POST` | `/api/books` | `{"judul": "...", "penulis": "...", "penerbit": "...", "tahun_terbit": 2024, "isbn": "...", "stok": 5, "category_id": 1}` | `201 Created` / `422 Unprocessable Entity` | `{"data": {"id": 2, "judul": "...", ...}}` |
| 4 | `PUT` | `/api/books/{id}` | `{"judul": "...", "penulis": "...", "penerbit": "...", "tahun_terbit": 2024, "isbn": "...", "stok": 3, "category_id": 1}` | `200 OK` / `404 Not Found` / `422 Unprocessable Entity` | `{"data": {"id": 1, "judul": "...", "stok": 3, ...}}` |
| 5 | `DELETE` | `/api/books/{id}` | - | `200 OK` / `404 Not Found` | `{"message": "Buku berhasil dihapus."}` |
| 6 | `GET` | `/api/members` | - | `200 OK` | `{"data": [{"id": 1, "nama": "...", "nim": "...", ...}], "links": {...}, "meta": {...}}` |
| 7 | `GET` | `/api/members/{id}` | - | `200 OK` / `404 Not Found` | `{"data": {"id": 1, "nama": "...", "nim": "...", ...}}` |
| 8 | `GET` | `/api/loans` | - | `200 OK` | `{"data": [{"id": 1, "member": {...}, "petugas": {...}, "books": [...], "status": "dipinjam"}], "links": {...}, "meta": {...}}` |
| 9 | `POST` | `/api/loans` | `{"member_id": 1, "user_id": 1, "tanggal_pinjam": "2026-10-01", "tanggal_kembali": "2026-10-08", "book_ids": [1, 2]}` | `201 Created` / `422 Unprocessable Entity` | `{"data": {"id": 1, "status": "dipinjam", "member": {...}, "petugas": {...}, "books": [...]}}` |
| 10 | `PUT` | `/api/loans/{id}/kembalikan` | - | `200 OK` / `404 Not Found` | `{"data": {"id": 1, "status": "dikembalikan", "tanggal_dikembalikan": "2026-10-05", ...}}` |
| 11 | `GET` | `/api/stats` | - | `200 OK` | `{"total_buku": 10, "total_anggota": 5, "peminjaman_aktif": 2}` |

---

## Detail Request & Response per Endpoint

### 1. `GET /api/books`
Mengambil daftar buku dengan pagination (10 item per halaman). Mendukung filter opsional `?judul=` dan `?category_id=`.

- **Sukses (`200 OK`)**:
```json
{
  "data": [
    {
      "id": 1,
      "judul": "Laskar Pelangi",
      "penulis": "Andrea Hirata",
      "penerbit": "Bentang Pustaka",
      "tahun_terbit": 2005,
      "isbn": "9789793062792",
      "stok": 5,
      "sampul": null,
      "category": {
        "id": 1,
        "nama_kategori": "Novel"
      },
      "created_at": "2026-10-04T17:30:00.000000Z",
      "updated_at": "2026-10-04T17:30:00.000000Z"
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/books?page=1",
    "last": "http://127.0.0.1:8000/api/books?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 10,
    "to": 1,
    "total": 1
  }
}
```

### 2. `GET /api/books/{id}`
Mengambil detail satu buku berdasarkan `id`.

- **Sukses (`200 OK`)**:
```json
{
  "data": {
    "id": 1,
    "judul": "Laskar Pelangi",
    "penulis": "Andrea Hirata",
    "penerbit": "Bentang Pustaka",
    "tahun_terbit": 2005,
    "isbn": "9789793062792",
    "stok": 5,
    "sampul": null,
    "category": {
      "id": 1,
      "nama_kategori": "Novel"
    },
    "created_at": "2026-10-04T17:30:00.000000Z",
    "updated_at": "2026-10-04T17:30:00.000000Z"
  }
}
```
- **Gagal (`404 Not Found`)**:
```json
{
  "message": "No query results for model [App\\Models\\Book] 999"
}
```

### 3. `POST /api/books`
Menambahkan buku baru.

- **Body JSON**:
```json
{
  "judul": "Clean Code",
  "penulis": "Robert C. Martin",
  "penerbit": "Prentice Hall",
  "tahun_terbit": 2008,
  "isbn": "9780132350884",
  "stok": 7,
  "category_id": 2
}
```
- **Sukses (`201 Created`)**:
```json
{
  "data": {
    "id": 2,
    "judul": "Clean Code",
    "penulis": "Robert C. Martin",
    "penerbit": "Prentice Hall",
    "tahun_terbit": 2008,
    "isbn": "9780132350884",
    "stok": 7,
    "sampul": null,
    "category": {
      "id": 2,
      "nama_kategori": "Teknologi"
    },
    "created_at": "2026-10-05T10:00:00.000000Z",
    "updated_at": "2026-10-05T10:00:00.000000Z"
  }
}
```
- **Gagal Validasi (`422 Unprocessable Entity`)**:
```json
{
  "message": "Judul buku wajib diisi. (and 5 more errors)",
  "errors": {
    "judul": ["Judul buku wajib diisi."],
    "penulis": ["Nama penulis wajib diisi."],
    "penerbit": ["Nama penerbit wajib diisi."],
    "tahun_terbit": ["Tahun terbit wajib diisi."],
    "stok": ["Stok wajib diisi."],
    "category_id": ["The category id field is required."]
  }
}
```

### 4. `PUT /api/books/{id}`
Memperbarui data buku berdasarkan `id`.

- **Body JSON**: sama seperti `POST /api/books`.
- **Sukses (`200 OK`)**: mengembalikan object `BookResource` yang telah diperbarui (`{"data": {...}}`).
- **Gagal**: `404 Not Found` jika buku tidak ada, atau `422 Unprocessable Entity` jika validasi gagal.

### 5. `DELETE /api/books/{id}`
Menghapus buku berdasarkan `id`.

- **Sukses (`200 OK`)**:
```json
{
  "message": "Buku berhasil dihapus."
}
```
- **Gagal**: `404 Not Found` jika `id` tidak ditemukan.

### 6. `GET /api/members`
Mengambil daftar anggota dengan pagination (10 item per halaman).

- **Sukses (`200 OK`)**:
```json
{
  "data": [
    {
      "id": 1,
      "nama": "Budi Santoso",
      "nim": "2123600001",
      "email": "budi@pens.ac.id",
      "nomor_telepon": "081234567890",
      "alamat": "Jl. Raya ITS, Surabaya",
      "status": "aktif",
      "created_at": "2026-10-04T17:30:00.000000Z",
      "updated_at": "2026-10-04T17:30:00.000000Z"
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/members?page=1",
    "last": "http://127.0.0.1:8000/api/members?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 10,
    "to": 1,
    "total": 1
  }
}
```

### 7. `GET /api/members/{id}`
Mengambil detail satu anggota berdasarkan `id`.

- **Sukses (`200 OK`)**: mengembalikan object `MemberResource` (`{"data": {...}}`).
- **Gagal**: `404 Not Found` jika `id` tidak ditemukan.

### 8. `GET /api/loans`
Mengambil daftar transaksi peminjaman beserta relasi anggota, petugas, dan daftar buku (pagination 10 item per halaman).

- **Sukses (`200 OK`)**:
```json
{
  "data": [
    {
      "id": 1,
      "member": {
        "id": 1,
        "nama": "Budi Santoso"
      },
      "petugas": {
        "id": 2,
        "name": "Petugas Satu"
      },
      "tanggal_pinjam": "2026-10-05",
      "tanggal_kembali": "2026-10-12",
      "tanggal_dikembalikan": null,
      "status": "dipinjam",
      "books": [
        {
          "id": 1,
          "judul": "Laskar Pelangi"
        }
      ]
    }
  ],
  "links": {
    "first": "http://127.0.0.1:8000/api/loans?page=1",
    "last": "http://127.0.0.1:8000/api/loans?page=1",
    "prev": null,
    "next": null
  },
  "meta": {
    "current_page": 1,
    "from": 1,
    "last_page": 1,
    "per_page": 10,
    "to": 1,
    "total": 1
  }
}
```

### 9. `POST /api/loans`
Membuat transaksi peminjaman baru beserta item buku yang dipinjam.

- **Body JSON**:
```json
{
  "member_id": 1,
  "user_id": 2,
  "tanggal_pinjam": "2026-10-05",
  "tanggal_kembali": "2026-10-12",
  "book_ids": [1, 2]
}
```
- **Sukses (`201 Created`)**: mengembalikan object `LoanResource` dengan `status: "dipinjam"`.
- **Gagal Validasi (`422 Unprocessable Entity`)**:
```json
{
  "message": "Anggota wajib dipilih. (and 4 more errors)",
  "errors": {
    "member_id": ["Anggota wajib dipilih."],
    "user_id": ["Petugas (user_id) wajib diisi."],
    "tanggal_pinjam": ["Tanggal pinjam wajib diisi."],
    "tanggal_kembali": ["Tanggal kembali wajib diisi."],
    "book_ids": ["Pilih minimal satu buku."]
  }
}
```

### 10. `PUT /api/loans/{id}/kembalikan`
Menandai transaksi peminjaman sebagai sudah dikembalikan (`status = "dikembalikan"` dan `tanggal_dikembalikan` diisi tanggal hari ini).

- **Sukses (`200 OK`)**:
```json
{
  "data": {
    "id": 1,
    "member": {
      "id": 1,
      "nama": "Budi Santoso"
    },
    "petugas": {
      "id": 2,
      "name": "Petugas Satu"
    },
    "tanggal_pinjam": "2026-10-05",
    "tanggal_kembali": "2026-10-12",
    "tanggal_dikembalikan": "2026-10-08",
    "status": "dikembalikan",
    "books": [
      {
        "id": 1,
        "judul": "Laskar Pelangi"
      }
    ]
  }
}
```
- **Gagal**: `404 Not Found` jika `id` transaksi tidak ditemukan.

### 11. `GET /api/stats`
Mengambil ringkasan statistik perpustakaan.

- **Sukses (`200 OK`)**:
```json
{
  "total_buku": 20,
  "total_anggota": 15,
  "peminjaman_aktif": 4
}
```
