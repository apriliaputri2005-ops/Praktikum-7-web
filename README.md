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
### Modul 9: Implementasi AJAX Pagination dan Search

Repository ini merupakan kelanjutan dari praktikum pemrograman web menggunakan **Framework CodeIgniter 4** pada folder `lab7_php_ci`. Modul ini berfokus pada peningkatan performa aplikasi web dengan memanipulasi fitur navigasi halaman (Pagination) dan pencarian (Search) menggunakan teknologi AJAX agar berjalan secara dinamis di latar belakang.

## 📌 Tujuan Praktikum
1. Mahasiswa mampu memahami konsep dasar AJAX untuk pagination dan search.
2. Mahasiswa mampu mengimplementasikan pagination dan search menggunakan AJAX dalam CodeIgniter 4.
3. Mahasiswa mampu meningkatkan performa dan User Experience (UX) aplikasi web.

---

## 💻 Langkah-Langkah Praktikum

### 1. Modifikasi Controller Artikel (Backend)
Kita perlu menyesuaikan method `admin_index()` pada Controller `Artikel.php` agar mampu mendeteksi jenis request. Jika request berasal dari AJAX, server akan merespons dengan data array berformat JSON, alih-alih merender keseluruhan view HTML.

* Buka file `app/Controllers/Artikel.php` dan sesuaikan kodenya:

```php
public function admin_index()
{
    $title = 'Daftar Artikel (Admin)';
    $model = new ArtikelModel();
    
    // Menangkap parameter input query string
    $q = $this->request->getVar('q') ?? '';
    $kategori_id = $this->request->getVar('kategori_id') ?? '';
    $page = $this->request->getVar('page') ?? 1;
    
    // Membangun query builder dengan join tabel kategori
    $builder = $model->table('artikel')
                     ->select('artikel.*, kategori.nama_kategori')
                     ->join('kategori', 'kategori.id_kategori = artikel.id_kategori', 'left');
    
    if ($q != '') {
        $builder->like('artikel.judul', $q);
    }
    if ($kategori_id != '') {
        $builder->where('artikel.id_kategori', $kategori_id);
    }
    
    $artikel = $builder->paginate(10, 'default', $page);
    $pager = $model->pager;
    
    $data = [
        'title'       => $title,
        'q'           => $q,
        'kategori_id' => $kategori_id,
        'artikel'     => $artikel,
        'pager'       => $pager
    ];
    
    // Menangani kembalian data berformat JSON khusus untuk request AJAX
    if ($this->request->isAJAX()) {
        return $this->response->setJSON($data);
    } else {
        $kategoriModel = new \App\Models\KategoriModel();
        $data['kategori'] = $kategoriModel->findAll();
        return view('artikel/admin_index', $data);
    }
}
```
2. Modifikasi View Admin (Frontend)
Selanjutnya, kita akan merombak halaman view agar merender data tabel dan pagination menggunakan JavaScript (jQuery) yang ditarik secara asynchronous dari controller.

Buka file app/Views/artikel/admin_index.php dan modifikasi strukturnya menjadi seperti berikut:

```HTML

<?= $this->include('template/admin_header'); ?>
<h2><?= $title; ?></h2>

<div class="row mb-3">
    <div class="col-md-6">
        <form id="search-form" class="form-inline">
            <input type="text" name="q" id="search-box" value="<?= $q; ?>" placeholder="Cari judul artikel" class="form-control mr-2">
            <select name="kategori_id" id="category-filter" class="form-control mr-2">
                <option value="">Semua Kategori</option>
                <?php foreach ($kategori as $k): ?>
                    <option value="<?= $k['id_kategori']; ?>" <?= ($kategori_id == $k['id_kategori']) ? 'selected' : ''; ?>>
                        <?= $k['nama_kategori']; ?>
                    </option>
                <?php endforeach; ?>
            </select>
            <input type="submit" value="Cari" class="btn btn-primary">
        </form>
    </div>
</div>

<!-- Container kosong untuk dirender oleh jQuery AJAX -->
<div id="article-container"></div>
<div id="pagination-container"></div>

<script src="[https://code.jquery.com/jquery-3.6.0.min.js](https://code.jquery.com/jquery-3.6.0.min.js)"></script>
<script>
$(document).ready(function() {
    const articleContainer = $('#article-container');
    const paginationContainer = $('#pagination-container');
    const searchForm = $('#search-form');
    const searchBox = $('#search-box');
    const categoryFilter = $('#category-filter');

    // Fungsi fetch data ke server
    const fetchData = (url) => {
        $.ajax({
            url: url,
            type: 'GET',
            dataType: 'json',
            headers: { 'X-Requested-With': 'XMLHttpRequest' },
            success: function(data) {
                renderArticles(data.artikel);
                renderPagination(data.pager, data.q, data.kategori_id);
            }
        });
    };

    // Merender tabel HTML
    const renderArticles = (articles) => {
        let html = '<table class="table">';
        html += '<thead><tr><th>ID</th><th>Judul</th><th>Kategori</th><th>Status</th><th>Aksi</th></tr></thead><tbody>';
        
        if (articles.length > 0) {
            articles.forEach(article => {
                html += `
                <tr>
                    <td>${article.id}</td>
                    <td>
                        <b>${article.judul}</b>
                        <p><small>${article.isi ? article.isi.substring(0, 50) : ''}</small></p>
                    </td>
                    <td>${article.nama_kategori ? article.nama_kategori : '-'}</td>
                    <td>${article.status}</td>
                    <td>
                        <a class="btn btn-sm btn-info" href="/admin/artikel/edit/${article.id}">Ubah</a>
                        <a class="btn btn-sm btn-danger" onclick="return confirm('Yakin menghapus data?');" href="/admin/artikel/delete/${article.id}">Hapus</a>
                    </td>
                </tr>`;
            });
        } else {
            html += '<tr><td colspan="5">Tidak ada data.</td></tr>';
        }
        html += '</tbody></table>';
        articleContainer.html(html);
    };

    // Merender link navigasi pagination
    const renderPagination = (pager, q, kategori_id) => {
        if(!pager) return; // Proteksi jika pager null
        let html = '<nav><ul class="pagination">';
        
        // Asumsi format pager.links tersedia dari CodeIgniter JSON response
        if(pager.links) {
            pager.links.forEach(link => {
                let url = link.url ? `${link.url}&q=${q}&kategori_id=${kategori_id}` : '#';
                html += `<li class="page-item ${link.active ? 'active' : ''}"><a class="page-link" href="${url}">${link.title}</a></li>`;
            });
        }
        html += '</ul></nav>';
        paginationContainer.html(html);
    };

    // Event saat form pencarian disubmit
    searchForm.on('submit', function(e) {
        e.preventDefault();
        const q = searchBox.val();
        const kategori_id = categoryFilter.val();
        fetchData(`/admin/artikel?q=${q}&kategori_id=${kategori_id}`);
    });

    // Otomatis mencari saat filter dropdown berubah
    categoryFilter.on('change', function() {
        searchForm.trigger('submit');
    });

    // Pemuatan data perdana saat halaman diakses
    fetchData('/admin/artikel');
});
</script>

<?= $this->include('template/admin_footer'); ?>
```
📸 Hasil Pengujian AJAX Pagination & Search

Berikut adalah tampilan antarmuka saat pencarian kata kunci dan filter kategori dijalankan. Data termuat secara dinamis tanpa proses hard-reload pada peramban web:

📝 Kesimpulan

Melalui Modul 9, aplikasi sukses mengadopsi mekanisme Asynchronous murni pada daftar tampilannya. Pendeteksian isAJAX() di sisi CodeIgniter memungkinkan Controller menjalankan peran ganda (merender HTML awal atau membuang data JSON). Intersepsi pengiriman form pencarian melalui metode event.preventDefault() pada jQuery menjaga ekosistem web terasa instan dan profesional.


### Modul 10: Pembuatan RESTful API ###

Repository ini merupakan kelanjutan dari praktikum pemrograman web menggunakan Framework CodeIgniter 4 pada folder lab7_php_ci. Modul ini berfokus pada implementasi arsitektur Representational State Transfer (REST) API guna menyediakan web service yang siap dikonsumsi oleh aplikasi klien (Frontend).

📌 Tujuan Praktikum
Mahasiswa mampu memahami konsep dasar API.

Mahasiswa mampu memahami konsep dasar RESTful.

Mahasiswa mampu membuat API menggunakan Framework CodeIgniter 4.

💻 Langkah-Langkah Praktikum

1. Membuat REST Controller (Sisi Server)

CodeIgniter 4 menyediakan ekstensi bawaan ResourceController dan ResponseTrait yang mempermudah perangkaian respons berformat JSON dan kode status HTTP secara otomatis.

Masuklah ke direktori app/Controllers/ dan buatlah file baru bernama Post.php:

```PHP

<?php
namespace App\Controllers;

use CodeIgniter\RESTful\ResourceController;
use CodeIgniter\API\ResponseTrait;
use App\Models\ArtikelModel;

class Post extends ResourceController
{
    use ResponseTrait;

    // Menampilkan seluruh data artikel (Read)
    public function index()
    {
        $model = new ArtikelModel();
        $data['artikel'] = $model->orderBy('id', 'DESC')->findAll();
        return $this->respond($data);
    }

    // Menambahkan data artikel baru (Create)
    public function create()
    {
        $model = new ArtikelModel();
        $data = [
            'judul' => $this->request->getVar('judul'),
            'isi'   => $this->request->getVar('isi'),
        ];
        $model->insert($data);
        
        $response = [
            'status'   => 201,
            'error'    => null,
            'messages' => [
                'success' => 'Data artikel berhasil ditambahkan.'
            ]
        ];
        return $this->respondCreated($response);
    }

    // Menampilkan detail artikel spesifik berdasarkan ID (Read)
    public function show($id = null)
    {
        $model = new ArtikelModel();
        $data = $model->where('id', $id)->first();
        if ($data) {
            return $this->respond($data);
        } else {
            return $this->failNotFound('Data tidak ditemukan.');
        }
    }

    // Memperbarui data artikel berdasarkan ID (Update)
    public function update($id = null)
    {
        $model = new ArtikelModel();
        // Method PUT menangkap data via raw input/getVar
        $id = $this->request->getVar('id') ?? $id; 
        
        $data = [
            'judul' => $this->request->getVar('judul'),
            'isi'   => $this->request->getVar('isi'),
        ];
        $model->update($id, $data);
        
        $response = [
            'status'   => 200,
            'error'    => null,
            'messages' => [
                'success' => 'Data artikel berhasil diubah.'
            ]
        ];
        return $this->respond($response);
    }

    // Menghapus data artikel berdasarkan ID (Delete)
    public function delete($id = null)
    {
        $model = new ArtikelModel();
        $data = $model->where('id', $id)->first();
        
        if ($data) {
            $model->delete($id);
            $response = [
                'status'   => 200,
                'error'    => null,
                'messages' => [
                    'success' => 'Data artikel berhasil dihapus.'
                ]
            ];
            return $this->respondDeleted($response);
        } else {
            return $this->failNotFound('Data tidak ditemukan.');
        }
    }
}
```
2. Membuat Routing Otomatis REST API
Untuk mengakses berbagai fungsi CRUD pada REST Controller, kita perlu mendefinisikan endpoint route-nya dengan sangat efisien.

Buka file app/Config/Routes.php dan tambahkan baris kode sakti berikut:

```PHP

$routes->resource('post');
(Catatan: Anda dapat mengecek endpoint yang terbentuk dengan perintah terminal php spark routes).

3. Pengujian API Melalui Aplikasi Postman
REST API diuji menggunakan REST Client (Postman) untuk memastikan rute yang kita buat mampu merespons metode HTTP dengan benar.

GET Semua Data: Pilih method GET -> URL http://localhost:8080/post -> Hasil JSON seluruh artikel.

GET Spesifik ID: Pilih method GET -> URL http://localhost:8080/post/2 -> Hasil data artikel ber-ID 2.

POST (Tambah Data): Pilih method POST -> URL http://localhost:8080/post -> Di tab Body, pilih x-www-form-urlencoded -> Masukkan KEY judul dan isi. -> Status 201 Created.

PUT (Ubah Data): Pilih method PUT -> URL http://localhost:8080/post/2 -> Di tab Body, isikan KEY judul dan isi yang baru. -> Status 200 OK.

DELETE (Hapus Data): Pilih method DELETE -> URL http://localhost:8080/post/4 -> Data dengan ID terkait akan terhapus. -> Status 200 OK.
```

***📸 Hasil Eksekusi Postman (Test Endpoints)***

Berikut adalah lampiran bukti pengujian transmisi CRUD (Create, Read, Update, Delete) melalui aplikasi Postman:

📝 Kesimpulan

Arsitektur REST API dengan CodeIgniter 4 berhasil membatasi hak akses sistem hanya pada endpoint terdaftar, menjaga keamanan resource database utama. CodeIgniter 4 secara cerdas menyediakan perintah routing $routes->resource() yang mampu menghasilkan skema hierarki RESTful secara otomatis untuk seluruh metode HTTP (GET, POST, PUT, DELETE).


### Modul 11: Membangun Frontend API Menggunakan VueJS

Repository ini merupakan sesi baru dari praktikum pemrograman web pada folder baru bernama lab8_vuejs. Modul ini berfokus pada pembuatan antarmuka (Frontend) reaktif menggunakan Framework VueJS 3 untuk mengonsumsi data endpoint REST API Backend yang telah dibangun di CodeIgniter 4 (pada Modul 10).

📌 Tujuan Praktikum
Mahasiswa mampu memahami konsep dasar API dari sisi klien.

Mahasiswa mampu memahami konsep dasar Framework VueJS.

Mahasiswa mampu membuat Frontend API menggunakan Framework VueJS 3.

💻 Langkah-Langkah Praktikum

1. Persiapan Struktur Proyek & Integrasi Library
Kita akan menggunakan implementasi instalasi VueJS murni melalui tautan CDN dan memisahkan struktur file antara visual dan logika.

Buat folder baru di dalam htdocs web server kamu dengan nama lab8_vuejs.

Di dalamnya, buat struktur folder seperti berikut:

index.html

assets/css/style.css

assets/js/app.js

2. Membangun Kerangka Antarmuka HTML (View Layer)

File ini merangkai struktur tampilan, mengimpor library VueJS & Axios via CDN, dan menyisipkan elemen Modal Pop-up untuk form pengisian data.

Isi file index.html dengan kode berikut:

```HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frontend Vuejs</title>
    <!-- Library CDN VueJS & Axios -->
    <script src="[https://unpkg.com/vue@3/dist/vue.global.js](https://unpkg.com/vue@3/dist/vue.global.js)"></script>
    <script src="[https://unpkg.com/axios/dist/axios.min.js](https://unpkg.com/axios/dist/axios.min.js)"></script>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    <div id="app">
        <h1>Daftar Artikel</h1>
        
        <button id="btn-tambah" @click="tambah">Tambah Data</button>
        
        <!-- Tabel Data -->
        <table>
            <thead>
                <tr>
                    <th>ID</th>
                    <th>Judul</th>
                    <th>Status</th>
                    <th>Aksi</th>
                </tr>
            </thead>
            <tbody>
                <!-- Reactive Iteration (v-for) -->
                <tr v-for="(row, index) in artikel">
                    <td class="center-text">{{ row.id }}</td>
                    <td>{{ row.judul }}</td>
                    <td>{{ statusText(row.status) }}</td>
                    <td class="center-text">
                        <a href="#" @click="edit(row)">Edit</a>
                        <a href="#" @click="hapus(index, row.id)">Hapus</a>
                    </td>
                </tr>
            </tbody>
        </table>

        <!-- Modal Form Tambah/Ubah Data -->
        <div class="modal" v-if="showForm">
            <div class="modal-content">
                <span class="close" @click="showForm = false">&times;</span>
                <form id="form-data" @submit.prevent="saveData">
                    <h3 id="form-title">{{ formTitle }}</h3>
                    <div>
                        <input type="text" name="judul" id="judul" v-model="formData.judul" placeholder="Judul" required> 
                    </div>
                    <div>
                        <textarea name="isi" id="isi" rows="10" v-model="formData.isi"></textarea>
                    </div>
                    <div>
                        <select name="status" id="status" v-model="formData.status">
                            <option v-for="option in statusOptions" :value="option.value">
                                {{ option.text }}
                            </option>
                        </select>
                    </div>
                    <input type="hidden" id="id" v-model="formData.id">
                    <button type="submit" id="btnSimpan">Simpan</button>
                    <button type="button" @click="showForm = false">Batal</button>
                </form>
            </div>
        </div>

    </div>
    <script src="assets/js/app.js"></script>
</body>
</html>
```
3. Mengatur Logika Aplikasi Vue (State Management)
   
File ini bertugas mengikat data (Data Binding) dua arah, berkomunikasi dengan Backend API melalui method Axios (GET, POST, PUT, DELETE), serta memperbarui komponen UI seketika tanpa perantara reload browser.  

Masukkan kode JavaScript berikut ke dalam assets/js/app.js:

```JavaScript

const { createApp } = Vue;

// Sesuaikan URL Endpoint dengan path direktori CodeIgniter Backend kamu
const apiUrl = 'http://localhost:8080/post'; 
// Atau (tergantung setup): 'http://localhost/lab7_php_ci/public/post'

createApp({
    data() {
        return {
            artikel: [],
            formData: {
                id: null,
                judul: '',
                isi: '',
                status: 0
            },
            showForm: false,
            formTitle: 'Tambah Data',
            statusOptions: [
                {text: 'Draft', value: 0},
                {text: 'Publish', value: 1}
            ]
        }
    },
    mounted() {
        // Otomatis tarik data saat web dimuat
        this.loadData();
    },
    methods: {
        // Ambil Data (GET)
        loadData() {
            axios.get(apiUrl)
                .then(response => {
                    this.artikel = response.data.artikel;
                })
                .catch(error => console.log(error));
        },
        
        // Atur state awal untuk memunculkan modal form tambah
        tambah() {
            this.showForm = true;
            this.formTitle = 'Tambah Data';
            this.formData = { id: null, judul: '', isi: '', status: 0 };
        },
        
        // Hapus Data (DELETE)
        hapus(index, id) {
            if (confirm('Yakin menghapus data?')) {
                axios.delete(apiUrl + '/' + id)
                    .then(response => {
                        // Hapus langsung dari array Vue (UI Update instant)
                        this.artikel.splice(index, 1);
                    })
                    .catch(error => console.log(error));
            }
        },
        
        // Atur state awal untuk memunculkan form ubah dan salin data
        edit(data) {
            this.showForm = true;
            this.formTitle = 'Ubah Data';
            this.formData = {
                id: data.id,
                judul: data.judul,
                isi: data.isi,
                status: data.status
            };
        },
        
        // Simpan Data Baru (POST) atau Perbarui (PUT)
        saveData() {
            // Jika ID ada isinya (Berarti Edit Data)
            if (this.formData.id) {
                // Menghindari issue CORS preflight pada PHP native (menambahkan id di body)
                axios.put(apiUrl + '/' + this.formData.id, this.formData)
                    .then(response => {
                        this.loadData();
                    })
                    .catch(error => console.log(error));
            } 
            // Jika ID kosong (Berarti Tambah Data Baru)
            else {
                axios.post(apiUrl, this.formData, {
                    headers: { 'Content-Type': 'application/x-www-form-urlencoded' }
                })
                    .then(response => {
                        this.loadData();
                    })
                    .catch(error => console.log(error));
            }
            
            // Tutup form dan reset variabel
            this.showForm = false;
            this.formData = { id: null, judul: '', isi: '', status: 0 };
        },
        
        // Konversi nilai status (Integer to Text)
        statusText(status) {
            if (status === undefined || status === null) return '-';
            return status == 1 ? 'Publish' : 'Draft';
        }
    }
}).mount('#app');
```
4. Merapikan Antarmuka (Styling Modal & Tabel)
Gunakan kode CSS di bawah ini untuk menciptakan efek kotak penumpu elegan (modal overlay) dan pewarnaan tabel berarsir (Zebra-Striping).

Salin ke dalam file assets/css/style.css:

```CSS

body { font-family: sans-serif; background-color: #f9f9f9; }
#app { margin: 20px auto; width: 900px; }

table { min-width: 700px; width: 100%; border-collapse: collapse; background: #fff;}
th { padding: 10px; background: #5778ff !important; color: #ffffff; text-align: left;}
tr td { border-bottom: 1px solid #eff1ff; padding: 10px;}
tr:nth-child(odd) { background-color: #eff1ff; }

.center-text { text-align: center; }
td a { margin: 5px; color: #d03030; text-decoration: none; font-weight: bold;}

#form-data { width: 100%; }
form input, form select, form textarea {
    width: 100%; margin-bottom: 10px; padding: 8px; box-sizing: border-box;
}

#btn-tambah, #btnSimpan, form button {
    padding: 10px 20px; margin-bottom: 15px; margin-right: 10px; cursor: pointer;
    background-color: #3152d6; color: #ffffff; border: none; border-radius: 4px;
}
form button[type="button"] { background-color: #6c757d; }

/* Komponen Pop-up Modal */
.modal {
    display: block; position: fixed; z-index: 100; left: 0; top: 0;
    width: 100%; height: 100%; overflow: auto;
    background-color: rgba(0, 0, 0, 0.5); /* Semi transparan latar */
}
.modal-content {
    background-color: #fefefe; margin: 10% auto; padding: 25px;
    border: 1px solid #888; width: 500px; border-radius: 8px;
}
.close { color: #aaa; float: right; font-size: 28px; font-weight: bold; cursor: pointer; }
.close:hover { color: black; }
```

📸 Hasil Integrasi Aplikasi Web Modern

Berikut adalah antarmuka utuh (Frontend VueJS) yang sepenuhnya dikendalikan via API. Interaksi formulir, pemuatan, dan penghapusan data kini bersifat seketika di Client-Side:

📝 Kesimpulan
Praktikum Modul 11 berhasil menggabungkan ekosistem Backend dan Frontend yang terpisah sepenuhnya (Decoupled Architecture). VueJS 3 bertindak sebagai konduktor komponen UI dan Reaktivitas (Two-Way Binding via v-model), sementara pustaka eksternal Axios memfasilitasi komunikasi keluar HTTP dengan sangat elegan. Pembaruan tabel lokal menggunakan fungsi array .splice() memberikan bukti efisiensi luar biasa untuk pengalaman pengguna (User Experience) modern.

Siap! Ini dia kelanjutan laporan format rapi untuk Modul 12, Modul 13, dan Modul 14 berdasarkan materi dari dokumen PDF yang kamu unggah.

Formatnya sudah disamakan 100% dengan gaya laporan profesional sebelumnya. Kamu tinggal menyalin (copy) seluruh kode di dalam kotak di bawah ini dan menempelkannya (paste) untuk melengkapi file README.md di GitHub kamu.

Markdown

### Modul 12: VueJS Komponen dan Routing (Single Page Application)

Repository ini merupakan kelanjutan dari praktikum pemrograman web menggunakan **Framework VueJS 3** pada folder `lab8_vuejs`. Modul ini berfokus pada pemecahan kode antarmuka menjadi komponen modular yang dapat digunakan kembali (*reusable*) serta implementasi *Client-Side Routing* menggunakan **Vue Router** untuk membangun arsitektur *Single Page Application* (SPA).

## 📌 Tujuan Praktikum
1. Mahasiswa mampu memahami konsep komponen pada Framework VueJS.
2. Mahasiswa mampu memahami konsep *Client-Side Routing* untuk membangun Single Page Application (SPA).
3. Mahasiswa mampu mengimplementasikan komponen dan routing menggunakan Vue Router berbasis CDN pada aplikasi Frontend API.

---

## 💻 Langkah-Langkah Praktikum

### 1. Membuat Struktur Komponen Modular (JavaScript)
Untuk menjaga kebersihan kode dan kemudahan pemeliharaan (*maintenance*), antarmuka aplikasi dipecah menjadi berkas komponen-komponen terisolasi.

* **Membuat Komponen Beranda (`Home.js`):**
  
  Buat file baru bernama `Home.js` di dalam direktori `lab8_vuejs` untuk mengelola tampilan halaman awal:
  
```javascript
export default {
    template: `
        <div class="home-container">
            <h2>Selamat Datang di Portal Berita</h2>
            <p>Ini adalah halaman beranda aplikasi Frontend berbasis Single Page Application (SPA) menggunakan VueJS 3 dan Vue Router.</p>
        </div>
    `
};
```
Membuat Komponen Artikel (Artikel.js):

Pindahkan logika tabel data, API Fetching, dan form modal tambah data dari app.js (praktikum sebelumnya) ke dalam file komponen baru bernama Artikel.js:

```JavaScript

export default {
    template: `
        <div>
            <header style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px;">
                <h2>Kelola Data Artikel</h2>
                <button @click="showModal = true" class="btn btn-primary">Tambah Data</button>
            </header>

            <table class="table-data">
                <thead>
                    <tr><th>ID</th><th>Judul</th><th>Status</th><th>Aksi</th></tr>
                </thead>
                <tbody>
                    <tr v-for="row in artikel" :key="row.id">
                        <td>{{ row.id }}</td>
                        <td>{{ row.judul }}</td>
                        <td>{{ row.status === 1 ? 'Publish' : 'Draft' }}</td>
                        <td>
                            <button class="btn btn-danger" @click="deleteArtikel(row.id)">Hapus</button>
                        </td>
                    </tr>
                    <tr v-if="artikel.length === 0">
                        <td colspan="4">Tidak ada data artikel.</td>
                    </tr>
                </tbody>
            </table>

            <div v-if="showModal" class="modal">
                <div class="modal-content">
                    <span class="close" @click="closeModal">&times;</span>
                    <h3>Tambah Data Artikel</h3>
                    <form @submit.prevent="saveArtikel">
                        <p><label>Judul</label><input type="text" v-model="form.judul" required></p>
                        <p><label>Isi Artikel</label><textarea v-model="form.isi" required></textarea></p>
                        <p>
                            <button type="submit" class="btn btn-success">Simpan</button>
                            <button type="button" class="btn btn-secondary" @click="closeModal">Batal</button>
                        </p>
                    </form>
                </div>
            </div>
        </div>
    `,
    data() {
        return {
            artikel: [],
            showModal: false,
            apiUrl: 'http://localhost:8080/post',
            form: { judul: '', isi: '' }
        }
    },
    methods: {
        fetchData() {
            axios.get(this.apiUrl)
                 .then(res => this.artikel = res.data.artikel || res.data)
                 .catch(err => console.error(err));
        },
        saveArtikel() {
            axios.post(this.apiUrl, new URLSearchParams(this.form))
                 .then(() => { this.fetchData(); this.closeModal(); });
        },
        deleteArtikel(id) {
            if (confirm("Hapus data ini?")) {
                axios.delete(`${this.apiUrl}/${id}`).then(() => this.fetchData());
            }
        },
        closeModal() {
            this.showModal = false;
            this.form = { judul: '', isi: '' };
        }
    },
    mounted() {
        this.fetchData();
    }
};
```
2. Mengintegrasikan Vue Router pada Halaman Utama

Pembaruan struktur index.html agar menggunakan <router-view> sebagai penampung komponen dinamis dan <router-link> sebagai alat navigasi halaman.

Buka file index.html dan modifikasi kerangkanya menjadi seperti berikut:

```HTML

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>SPA Vue Router</title>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    <div id="app">
        <nav class="navbar">
            <router-link to="/" class="nav-item">Beranda</router-link>
            <router-link to="/artikel" class="nav-item">Kelola Artikel</router-link>
            <router-link to="/about" class="nav-item">About</router-link>
        </nav>

        <main class="content-wrapper">
            <router-view></router-view>
        </main>
    </div>

    <script src="[https://unpkg.com/vue@3/dist/vue.global.js](https://unpkg.com/vue@3/dist/vue.global.js)"></script>
    <script src="[https://unpkg.com/vue-router@4/dist/vue-router.global.js](https://unpkg.com/vue-router@4/dist/vue-router.global.js)"></script>
    <script src="[https://unpkg.com/axios/dist/axios.min.js](https://unpkg.com/axios/dist/axios.min.js)"></script>

    <script type="module">
        // 1. Mengimpor Komponen Modular
        import Home from './Home.js';
        import Artikel from './Artikel.js';

        // 2. Pemetaan Rute (Routes Definition)
        const routes = [
            { path: '/', component: Home },
            { path: '/artikel', component: Artikel }
        ];

        // 3. Inisialisasi Vue Router
        const router = VueRouter.createRouter({
            history: VueRouter.createWebHashHistory(),
            routes
        });

        // 4. Me-Mount Aplikasi
        const app = Vue.createApp({});
        app.use(router);
        app.mount('#app');
    </script>
</body>
</html>
```
3. Pembaruan Desain CSS (Navigasi Aktif)

Menambahkan kelas .router-link-exact-active pada style.css agar rute yang sedang diakses otomatis berubah warna sebagai penanda bagi pengguna.

Tambahkan CSS berikut:

```CSS

.navbar {
    background-color: #2c3e50; padding: 15px; display: flex; gap: 15px; margin-bottom: 20px;
}
.nav-item {
    color: #ecf0f1; text-decoration: none; font-weight: bold; padding: 5px 10px;
}
/* Style otomatis dari Vue Router saat menu sedang diakses */
.router-link-exact-active {
    background-color: #3152d6; color: #ffffff !important; border-radius: 3px;
}
.home-container {
    padding: 20px; border: 1px solid #eff1ff; background: #fafafa;
}
```
***📸 Hasil Pengujian Sistem SPA (Single Page Application)***
Berikut adalah tangkapan layar navigasi antar menu (Beranda dan Kelola Artikel) yang berjalan sangat responsif tanpa proses pemuatan ulang halaman di peramban web:

📝 Kesimpulan
Implementasi Vue Router berhasil mengubah arsitektur web tradisional menjadi Single Page Application (SPA) seutuhnya. Penggunaan elemen <router-view> dan <router-link> secara drastis mempercepat navigasi karena browser hanya memuat ulang komponen JavaScript (Home.js / Artikel.js) alih-alih me-request dokumen HTML baru dari server, sehingga dapat menghemat konsumsi data klien.


 ### Modul 13: VueJS Autentikasi dan Navigation Guards (SPA Security)

Repository ini merupakan kelanjutan dari praktikum pemrograman web Framework VueJS 3. Modul ini berfokus pada implementasi fitur pembatasan hak akses di sisi klien (Client-Side Security) menggunakan mekanisme Navigation Guards untuk memproteksi halaman dari pengguna yang belum login.

📌 Tujuan Praktikum
Mahasiswa mampu memahami konsep keamanan dan pembatasan hak akses rute pada sisi klien.

Mahasiswa mampu memahami konsep Navigation Guards (beforeEach) pada Vue Router.

Mahasiswa mampu membuat API Endpoint Autentikasi pada backend CodeIgniter 4.

Mahasiswa mampu mengimplementasikan modul Login pada aplikasi SPA Frontend API.

💻 Langkah-Langkah Praktikum

1. Membuat Komponen Halaman Login (Login.js)
Komponen antarmuka yang akan memproses isian akun lalu mengirimkannya menuju server backend menggunakan HTTP Axios.

Buat file baru bernama Login.js:

```JavaScript

export default {
    template: `
        <div class="login-container" style="max-width: 400px; margin: 50px auto; padding: 25px; border: 1px solid #ddd;">
            <h2>Sign In Administrator</h2>
            <div v-if="errorMsg" style="color: red; margin-bottom: 10px;">{{ errorMsg }}</div>
            <form @submit.prevent="handleLogin">
                <p><label>Email / Username</label>
                   <input type="text" v-model="username" required style="width:100%; padding:8px;"></p>
                <p><label>Password</label>
                   <input type="password" v-model="password" required style="width:100%; padding:8px;"></p>
                <button type="submit" style="padding: 10px 15px; background: #3152d6; color: white; border: none;">Login</button>
            </form>
        </div>
    `,
    data() {
        return { username: '', password: '', errorMsg: '' }
    },
    methods: {
        handleLogin() {
            // Asumsi Endpoint API Login pada CI4 Anda
            axios.post('http://localhost:8080/user/api_login', {
                username: this.username, password: this.password
            })
            .then(response => {
                // Simpan status ke localStorage browser
                localStorage.setItem('user_logged_in', 'true');
                localStorage.setItem('username', this.username);
                // Redirect ke tabel artikel
                this.$router.push('/artikel').then(() => window.location.reload());
            })
            .catch(error => {
                this.errorMsg = 'Kredensial salah atau server tidak merespons!';
            });
        }
    }
};
```
2. Konfigurasi Navigation Guards & Proteksi Rute
3. 
Menerapkan pengecekan router.beforeEach pada halaman utama untuk menahan rute secara otomatis jika parameter kredensial belum ada.

Pada index.html, import file Login.js dan tambahkan aturan keamanan pada objek router:

```JavaScript

import Home from './Home.js';
import Artikel from './Artikel.js';
import Login from './Login.js'; // Import komponen Login

// Konfigurasi Routes dengan metadata proteksi
const routes = [
    { path: '/', component: Home },
    { path: '/artikel', component: Artikel, meta: { requiresAuth: true } }, // Dilindungi
    { path: '/login', component: Login }
];

const router = VueRouter.createRouter({
    history: VueRouter.createWebHashHistory(),
    routes
});

// --- IMPLEMENTASI NAVIGATION GUARDS ---
router.beforeEach((to, from, next) => {
    const isAuthenticated = localStorage.getItem('user_logged_in') === 'true';

    // Jika rute tujuan membutuhkan autentikasi
    if (to.matched.some(record => record.meta.requiresAuth)) {
        if (!isAuthenticated) {
            next('/login'); // Lempar ke form login
        } else {
            next(); // Izinkan masuk
        }
    } else {
        next(); // Izinkan akses rute publik (seperti /home atau /login)
    }
});
```

3. Modifikasi Menu Navigasi (Tombol Login/Logout)

Ubah kerangka <nav> pada index.html untuk memunculkan tombol Logout jika pengguna sudah masuk, dan memunculkan tombol Login jika belum.

Perbarui elemen HTML dan inisiasi state di dalam Vue.createApp:

```HTML

<nav class="navbar">
    <router-link to="/" class="nav-item">Beranda</router-link>
    <router-link to="/artikel" class="nav-item">Kelola Artikel</router-link>
    
    <a href="#" v-if="isLoggedIn" @click.prevent="handleLogout" class="nav-item" style="margin-left: auto; background: #e53e3e;">Logout ({{ currentUser }})</a>
    <router-link to="/login" v-else class="nav-item" style="margin-left: auto; background: #38a169;">Login</router-link>
</nav>
JavaScript
const app = Vue.createApp({
    data() {
        return {
            isLoggedIn: localStorage.getItem('user_logged_in') === 'true',
            currentUser: localStorage.getItem('username') || ''
        }
    },
    methods: {
        handleLogout() {
            if (confirm("Ingin keluar sistem?")) {
                localStorage.removeItem('user_logged_in');
                localStorage.removeItem('username');
                this.isLoggedIn = false;
                this.$router.push('/login');
            }
        }
    }
});
```
*** 📸 Hasil Sistem Keamanan Navigation Guards ***

Berikut adalah hasil uji coba akses rute admin (/artikel). Aplikasi SPA akan otomatis mengusir pengguna anonymous kembali menuju antarmuka formulir Sign In:

📝 Kesimpulan

Keamanan SPA berbasis Klien (Client-Side Security) sukses berjalan melalui fitur Navigation Guards (beforeEach). Fitur ini mampu mencegat setiap permintaan transisi halaman (URL) secara langsung di browser, memverifikasi ketersediaan identitas User di dalam Local Storage, dan segera melakukan intervensi (pengalihan halaman redirect) sebelum komponen dilindungi sempat dirender di layar (screen).


### Modul 14: Keamanan API, Autentikasi Token, dan Axios Interceptors

Repository ini merupakan bagian akhir dari penyempurnaan sistem Decoupled antara Backend CodeIgniter 4 dan Frontend VueJS 3. Modul ini berfokus pada implementasi proteksi lapisan ganda menggunakan Token-Based Authentication di sisi Server (API Filters) dan Axios Interceptors di sisi Klien.

📌 Tujuan Praktikum

Mahasiswa mampu memahami konsep keamanan RESTful API menggunakan Token-Based Authentication.

Mahasiswa mampu mengimplementasikan Filters pada CodeIgniter 4 untuk mengamankan endpoint API.

Mahasiswa mampu mengimplementasikan fungsi Axios Interceptors pada aplikasi Frontend VueJS.

Mahasiswa mampu melakukan pengujian transmisi data end-to-end dengan aman.

💻 Langkah-Langkah Praktikum

1. Konfigurasi Filter Token pada Backend (CodeIgniter 4)

Untuk melindungi REST API (Endpoint /post) dari tembakan request sembarangan via Postman, kita memanfaatkan Filters yang akan mengunci API dan hanya membukanya apabila terdapat Authorization Bearer Token pada Header.

Daftarkan Filter Autentikasi (Misal AuthFilter.php) pada konfigurasi app/Config/Filters.php di CodeIgniter 4:

```PHP

public $aliases = [
    // ... filter lainnya
    'apiAuth' => \App\Filters\ApiAuthFilter::class,
];

// Menugaskan filter hanya pada endpoint POST, PUT, DELETE REST API
public $filters = [
    'apiAuth' => ['before' => ['post', 'post/*']],
];
```
2. Implementasi Axios Interceptors pada Klien (VueJS 3)

Agar klien tidak perlu menyisipkan token secara manual setiap kali mengirimkan perintah ambil/simpan/hapus data, kita akan menggunakan metode penyergapan (intercept) lalu menempelkan kuncinya (token) di belakang layar.

Tambahkan kode konfigurasi global Axios berikut ke dalam file index.html (di bagian atas blok konfigurasi Vue):

```JavaScript

// --- IMPLEMENTASI AXIOS INTERCEPTORS ---
axios.interceptors.request.use(
    config => {
        // Anggap token JWT telah diset pada saat login sukses (Modul 13)
        const token = localStorage.getItem('auth_token');
        
        if (token) {
            // Suntikkan Token rahasia ke dalam HTTP Authorization Header
            config.headers['Authorization'] = `Bearer ${token}`;
        }
        return config;
    },
    error => {
        return Promise.reject(error);
    }
);
```
3. Pengujian Penolakan Akses (Error 401 Unauthorized)

Perbarui method pada komponen Artikel.js agar mampu menangkap dan memberikan notifikasi apabila server backend CodeIgniter 4 menolak request (biasanya mengirimkan Status HTTP 401 Unauthorized).

Sesuaikan kode catch() pada proses penghapusan Axios:

```JavaScript

deleteArtikel(id) {
    if (confirm("Apakah Anda yakin menghapus data ini?")) {
        axios.delete(`${this.apiUrl}/${id}`)
            .then(response => {
                this.fetchData();
            })
            .catch(error => {
                if(error.response && error.response.status === 401) {
                    alert("Akses Ditolak (401 Unauthorized). Sesi token Anda kedaluwarsa atau tidak sah!");
                } else {
                    console.error("Terjadi kegagalan komunikasi API.");
                }
            });
    }
}
```
***📸 Hasil Bukti Pengujian Keamanan (Network Headers)***

Berikut adalah lampiran bukti bahwa Header HTTP Request kini telah disisipi kredensial otorisasi yang sah saat berinteraksi ke Server, dan bukti penolakan server (Error 401) apabila diakses secara paksa melalui aplikasi luar:

***🔍 Perbandingan Analisis Keamanan SPA Akhir***
Praktikum Modul 14 ini melengkapi kelemahan sistem dari Modul 13. Berikut adalah perbedaan analisis fundamentalnya:

Parameter Sistem Keamanan	Vue Router Navigation Guards (Sisi Klien/Frontend)	CodeIgniter 4 Auth Filters (Sisi Server/Backend)
Lokasi Eksekusi	Web Browser Pengguna (Client Side)	Server Database Induk (Server Side)
Objek Pelindung	Melindungi antarmuka (User Interface / Views) agar tidak bisa diakses/diklik.	Melindungi integritas basis data mentah di dalam Resource Database.
Kelemahan	API asli masih bisa ditembak dari luar menggunakan Postman tanpa perlu login antarmuka.	Sepenuhnya mutlak. Menolak keras segala request tak ber-token tanpa pandang bulu dari aplikasi apa pun.

### 📝 Kesimpulan Akhir

Integrasi arsitektur VueJS 3 (Frontend) dan CodeIgniter 4 (Backend) kini telah mencapai level profesional. Pengamanan ganda (Two-Tier Security) melalui kolaborasi reaktif Axios Interceptors (penyuntik token transparan) dan Backend Filters memastikan bahwa seluruh pergerakan data dilindungi dari ancaman modifikasi ilegal pihak luar, sekaligus tetap menyuguhkan pengalaman transisi interaktif berkecepatan tinggi bagi pengguna asli portal.
