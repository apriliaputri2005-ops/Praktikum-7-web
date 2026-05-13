# Praktikum CodeIgniter 4 — CRUD Artikel

## Deskripsi
Project ini merupakan aplikasi web sederhana berbasis CodeIgniter 4 yang dibuat untuk memenuhi tugas praktikum pemrograman web. Aplikasi ini menerapkan konsep CRUD (Create, Read, Update, Delete) pada data artikel serta menggunakan sistem login dan logout untuk keamanan akses halaman.

Selain fitur CRUD, aplikasi juga dilengkapi dengan pencarian artikel, pagination, dan layout template sederhana agar tampilan lebih rapi dan terstruktur.

---

# Fitur Aplikasi

## 1. Login & Logout
Pengguna harus login terlebih dahulu sebelum dapat mengakses halaman artikel. Sistem session digunakan untuk menjaga keamanan halaman.

## 2. CRUD Artikel
Aplikasi dapat:
- Menambahkan artikel
- Menampilkan daftar artikel
- Mengedit artikel
- Menghapus artikel

## 3. Search Artikel
Fitur pencarian digunakan untuk mencari artikel berdasarkan judul.

## 4. Pagination
Pagination digunakan untuk membagi data artikel menjadi beberapa halaman agar tampilan lebih rapi dan tidak terlalu panjang.

## 5. Layout Template
Aplikasi menggunakan template:
- Header
- Sidebar
- Footer

Agar tampilan web lebih terstruktur dan mudah dikembangkan.

---

# Teknologi yang Digunakan

- PHP
- CodeIgniter 4
- MySQL
- HTML
- CSS

---

# Struktur Folder

```plaintext
app/
 ├── Controllers/
 ├── Models/
 └── Views/
      ├── artikel/
      ├── auth/
      └── template/

public/
 └── style.css
