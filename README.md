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
```
# Lab 7: Web Programming - Modul 4: Framework Lanjutan (Modul Login)

Repository ini merupakan kelanjutan dari praktikum pemrograman web menggunakan **Framework CodeIgniter 4** pada folder `lab7_php_ci`. Modul ini berfokus pada pembuatan fitur autentikasi pengguna (Login) dan implementasi Filter guna membatasi hak akses pada halaman administrasi.

## 📌 Tujuan Praktikum
1. Mahasiswa mampu memahami konsep dasar Auth dan Filter.
2. Mahasiswa mampu memahami konsep dasar Login System.
3. Mahasiswa mampu membuat modul login menggunakan Framework CodeIgniter 4.

---

## 💻 Langkah-Langkah Praktikum

### 1. Membuat Tabel User Login
Untuk memulai membuat modul Login, yang perlu disiapkan adalah database server menggunakan MySQL untuk menyimpan kredensial user.

* Buat tabel baru bernama `user` menggunakan query SQL berikut pada database kamu:

```sql
CREATE TABLE user (
    id INT(11) AUTO_INCREMENT,
    username VARCHAR(200) NOT NULL,
    useremail VARCHAR(200),
    userpassword VARCHAR(200),
    PRIMARY KEY(id)
);

```

2. Membuat Model User
Selanjutnya adalah membuat Model untuk memproses data Login yang terhubung dengan tabel user.

Buat file baru pada direktori app/Models dengan nama UserModel.php:

```php
<?php
namespace App\Models;
use CodeIgniter\Model;

class UserModel extends Model
{
    protected $table = 'user';
    protected $primaryKey = 'id';
    protected $useAutoIncrement = true;
    protected $allowedFields = ['username', 'useremail', 'userpassword'];
}
```
3. Membuat Controller User
Buat Controller baru yang menangani method index() untuk menampilkan daftar user, method login() untuk proses autentikasi, serta method logout() untuk menghancurkan session.

Buat file User.php pada direktori app/Controllers:

```php
<?php
namespace App\Controllers;
use App\Models\UserModel;

class User extends BaseController
{
    public function index()
    {
        $title = 'Daftar User';
        $model = new UserModel();
        $users = $model->findAll();
        return view('user/index', compact('users', 'title'));
    }

    public function login()
    {
        helper(['form']);
        $email = $this->request->getPost('email');
        $password = $this->request->getPost('password');

        if (!$email) {
            return view('user/login');
        }

        $session = session();
        $model = new UserModel();
        $login = $model->where('useremail', $email)->first();

        if ($login) {
            $pass = $login['userpassword'];
            if (password_verify($password, $pass)) {
                $login_data = [
                    'user_id'    => $login['id'],
                    'user_name'  => $login['username'],
                    'user_email' => $login['useremail'],
                    'logged_in'  => TRUE,
                ];
                $session->set($login_data);
                return redirect()->to('admin/artikel');
            } else {
                $session->setFlashdata("flash_msg", "Password salah.");
                return redirect()->to('/user/login');
            }
        } else {
            $session->setFlashdata("flash_msg", "Email tidak terdaftar.");
            return redirect()->to('/user/login');
        }
    }

    public function logout()
    {
        session()->destroy();
        return redirect()->to('/user/login');
    }
}
```
4. Membuat View Login
Buat direktori baru dengan nama user pada direktori app/Views, kemudian buat file form antarmuka login.

Buat file bernama login.php:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
    <link rel="stylesheet" href="<?= base_url('/style.css');?>">
</head>
<body>
    <div id="login-wrapper">
        <h1>Sign In</h1>
        <?php if(session()->getFlashdata('flash_msg')):?>
            <div class="alert alert-danger"><?= session()->getFlashdata('flash_msg') ?></div>
        <?php endif;?>
        
        <form action="" method="post">
            <div class="mb-3">
                <label for="InputForEmail" class="form-label">Email address</label>
                <input type="email" name="email" class="form-control" id="InputForEmail" value="<?= set_value('email') ?>">
            </div>
            <div class="mb-3">
                <label for="InputForPassword" class="form-label">Password</label>
                <input type="password" name="password" class="form-control" id="InputForPassword">
            </div>
            <button type="submit" class="btn btn-primary">Login</button>
        </form>
    </div>
</body>
</html>

```
5. Membuat Database Seeder
Database seeder digunakan untuk membuat data dummy. Untuk keperluan ujicoba modul login, kita perlu memasukkan data user dan password ke dalam database.  

Buat file UserSeeder.php di lokasi direktori app/Database/Seeds/:

```php
<?php
namespace App\Database\Seeds;
use CodeIgniter\Database\Seeder;

class UserSeeder extends Seeder
{
    public function run()
    {
        $model = model('UserModel');
        $model->insert([
            'username' => 'admin',
            'useremail' => 'admin@email.com',
            'userpassword' => password_hash('admin123', PASSWORD_DEFAULT),
        ]);
    }
}
```
6. Menambahkan Auth Filter  
Selanjutnya membuat filter untuk halaman admin agar tidak dapat diakses sebelum melakukan proses login.  

Buat file baru dengan nama Auth.php pada direktori app/Filters:

```php

<?php namespace App\Filters;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Filters\FilterInterface;

class Auth implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        // jika user belum login
        if(!session()->get('logged_in')){
            // maka redirct ke halaman login
            return redirect()->to('/user/login');
        }
    }
    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Do something here
    }
}

```
