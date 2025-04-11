# Git dan Version Control System (VCS)

## 1. Apa itu Version Control System (VCS)?

VCS adalah alat yang membantu kamu untuk mengelola perubahan pada kode atau proyek selama waktu pengerjaan. Dengan VCS, kamu bisa:

- **Mencatat Riwayat Perubahan:** Setiap perubahan tercatat siapa, kapan, dan kenapa perubahan itu dilakukan.
- **Kolaborasi:** Banyak orang bisa bekerja di proyek yang sama tanpa saling mengganggu.
- **Backup:** Mudah kembali ke versi sebelumnya kalau ada error atau perubahan yang nggak diinginkan.
- **Branching & Merging:** Bikin cabang-cabang (branch) untuk fitur baru dan gabungkan (merge) kalau udah siap.

![macam macam vsc](https://github.com/user-attachments/assets/9e35932b-bb92-4a3b-a14d-5034e4fe917c)

## 2. Apa itu Git?

Git adalah salah satu VCS yang paling populer dan didesain buat menangani proyek kecil sampai yang besar.

### Fitur Utama Git:
- **Distribusi:** Setiap komputer punya salinan repository, jadi nggak tergantung pada server pusat.
- **Kecepatan:** Operasi seperti branching dan merging jadi super cepat.
- **Integritas Data:** Git menggunakan metode kriptografi untuk menjaga keakuratan data dan sejarah kode.
- **Fleksibilitas:** Cocok untuk berbagai alur kerja, termasuk nonlinear development.

### Konsep-Konsep Dasar Git:
- **Repository:** Tempat untuk menyimpan proyek. Bisa di lokal komputer atau di server (contoh: GitHub).
- **Commit:** Setiap snapshot perubahan yang kamu simpan, dengan ID unik.
- **Branch:** Garis pengembangan tersendiri agar fitur baru bisa dikerjakan tanpa mengganggu branch utama.
- **Merge:** Menggabungkan perubahan dari branch yang berbeda.
- **Clone:** Mengambil salinan repository dari sumber remote ke komputer kamu.
- **Remote:** Repository yang di-host di internet.

![ilustrasi git](https://github.com/user-attachments/assets/41186182-7b34-4bf3-9a74-10c6f7f13e51)


## 3. Cara Kerja Git Dasar

Berikut langkah-langkah dasar penggunaan Git:

1. **Inisialisasi Repository:**
   ```bash
   git init
   ```
   Mulai repository baru di folder kamu.

2. **Clone Repository:**
   ```bash
   git clone https://github.com/username/repository.git
   ```
   Ambil salinan repository dari GitHub atau sumber lain.

3. **Buat Branch Baru:**
   ```bash
   git checkout -b nama-branch
   ```
   Buat cabang baru untuk mengerjakan fitur atau perbaikan.

4. **Stage Perubahan:**
   ```bash
   git add .
   ```
   Tandai file yang sudah diubah untuk siap di-commit.

5. **Commit Perubahan:**
   ```bash
   git commit -m "Pesan commit yang jelas"
   ```
   Simpan snapshot perubahan dengan pesan yang mendeskripsikan apa yang dikerjakan.

6. **Push Branch ke Remote:**
   ```bash
   git push origin nama-branch
   ```
   Kirim branch kamu ke server untuk kolaborasi.

7. **Merge Branch ke Main:**
![merge illustration](https://github.com/user-attachments/assets/b3871964-cdac-47c2-a3cc-05caa2ff27c1)
   ```bash
   git checkout main
   git merge nama-branch
   ```
   Gabungkan perubahan dari branch yang sudah dikerjakan ke branch main.



8. **Pull Perubahan dari Remote:**
   ```bash
   git pull
   ```
   Tarik update terbaru dari remote repository ke lokal kamu.

## 4. Kolaborasi dengan GitHub

GitHub adalah layanan hosting repository Git berbasis web yang memudahkan kolaborasi bareng tim. Beberapa fitur utama di GitHub:

- **Repository:** Tempat menyimpan dan berbagi kode (contoh: github, gitlab, dsb).
- **Forking:** Buat salinan repository orang lain di akun kamu untuk kontribusi.
- **Pull Request (PR):** Ajukan perubahan yang kamu kerjakan supaya owner atau tim bisa review dan merge ke branch main.
- **Issues:** Lacak bug, tugas, atau ide fitur baru.
- **GitHub Actions:** Otomasikan workflow seperti testing dan deployment.

### Workflow GitHub yang Umum:
1. **Fork Repository (Kalau Perlu):**
   - Ambil repository orang lain ke akun kamu.

2. **Clone Repository ke Komputer:**
   ```bash
   git clone https://github.com/username/repository.git
   ```

3. **Buat Branch Baru:**
   ```bash
   git checkout -b feature/nama-fitur
   ```

4. **Buat Perubahan & Commit:**
   - Ikuti langkah-langkah dasar Git di atas.

5. **Push Branch ke GitHub:**
   ```bash
   git push origin feature/nama-fitur
   ```

6. **Buat Pull Request:**
   - Pergi ke GitHub, buka repository, klik tombol "New Pull Request," dan pilih branch yang sudah kamu buat.
   - Jelaskan perubahan yang kamu buat dan minta review dari tim.

7. **Review dan Merge:**
   - Tim melakukan review, diskusi, dan kalau sudah oke, merge ke branch utama.
   - Hapus branch lokal jika sudah nggak dipakai lagi.

## 5. Best Practices (Praktik Terbaik) dalam Git dan GitHub

### Git:
- **Commit Sering dan dengan Pesan yang Jelas:** Simpan perubahan berkala dengan pesan singkat dan informatif.
- **Gunakan Branch Secara Efektif:** Bikin branch khusus untuk fitur baru atau perbaikan bug, jangan langsung di main.
- **Review Perubahan Sebelum Commit:** Cek lagi file yang diubah dengan `git diff` sebelum commit untuk menghindari kesalahan.

### GitHub:
- **Lakukan Code Reviews:** Setiap perubahan yang diajukan melalui pull request harus direview tim biar kode tetap konsisten dan berkualitas.
- **Dokumentasi yang Jelas:** Sertakan README, CONTRIBUTING, dan dokumentasi lainnya untuk memudahkan anggota tim yang lain.
- **Gunakan Issues untuk Pelacakan:** Catat dan diskusikan bug atau ide fitur baru dalam GitHub Issues.

# Pendahuluan Laravel (ini untuk refresh Laravel mereka)
### MVC

## 1. Pendahuluan Laravel

Laravel adalah salah satu framework PHP yang sangat populer karena sintaksnya yang elegan, dokumentasinya yang lengkap, serta ekosistem yang mendukung pengembangan aplikasi web modern dengan cepat dan efisien. Versi 12 membawa peningkatan pada performa, fitur baru, dan peningkatan keamanan yang terus mengikuti standar industri.

**Poin Penting:**

- **Konsep “Convention over Configuration”:** Laravel memudahkan pengembang dengan menyediakan struktur standar sehingga konfigurasi manual menjadi minimal.
- **Ecosystem:** Laravel memiliki ekosistem yang kaya, mulai dari **Laravel Sanctum** untuk autentikasi API, **Laravel Breeze** dan **Jetstream** untuk starter kit aplikasi, hingga **Laravel Horizon** untuk monitoring antrian pekerjaan.
- **Tooling:** Laravel dilengkapi dengan berbagai tool seperti Artisan CLI, Eloquent ORM, dan mekanisme migrasi untuk manajemen database.

---

## 2. Konsep Model-View-Controller (MVC)

Laravel menggunakan arsitektur MVC sebagai pola desain utama untuk memisahkan logika aplikasi, tampilan, dan pengelolaan data. Ini memudahkan perawatan kode serta kolaborasi antara developer front-end dan back-end.

### a. Model
- **Definisi:** Model bertanggung jawab untuk interaksi dengan basis data. Di Laravel, model biasanya menggunakan **Eloquent ORM**, yang menyediakan query builder dan relasi antar tabel.
- **Contoh:**
  ```php
  namespace App\Models;

  use Illuminate\Database\Eloquent\Model;

  class Post extends Model
  {
      // Laravel akan secara otomatis menangani nama tabel (posts) berdasarkan nama model (Post)
      protected $fillable = ['title', 'content'];
  }
  ```

### b. View
- **Definisi:** View adalah bagian antarmuka pengguna. Di Laravel, view biasanya dibuat dengan **Blade**, yang merupakan engine templating bawaan.
- **Contoh:**
  ```blade
  <!-- resources/views/posts/index.blade.php -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>Daftar Postingan</title>
  </head>
  <body>
      <h1>Daftar Postingan</h1>
      @foreach($posts as $post)
          <div>
              <h2>{{ $post->title }}</h2>
              <p>{{ $post->content }}</p>
          </div>
      @endforeach
  </body>
  </html>
  ```

### c. Controller
- **Definisi:** Controller menangani logika aplikasi dan mengatur aliran data antara model dan view.
- **Contoh:**
  ```php
  namespace App\Http\Controllers;

  use App\Models\Post;
  use Illuminate\Http\Request;

  class PostController extends Controller
  {
      public function index()
      {
          $posts = Post::all();
          return view('posts.index', compact('posts'));
      }
      
      // Tambahkan method lain untuk create, update, dan delete
  }
  ```

---

## 3. Routing di Laravel

Routing di Laravel memungkinkan Anda untuk mendefinisikan URL endpoint dan menentukannya pada controller tertentu atau callback function. Laravel mendukung berbagai jenis HTTP methods seperti GET, POST, PUT, dan DELETE.

### a. Basic Routing
- **Contoh:**
  ```php
  // routes/web.php
  use App\Http\Controllers\PostController;

  Route::get('/', function () {
      return view('welcome');
  });
  
  // Route untuk menampilkan daftar postingan
  Route::get('/posts', [PostController::class, 'index']);
  ```

### b. Route Parameter dan Named Routes
- **Route Parameter:**
  ```php
  Route::get('/posts/{id}', [PostController::class, 'show']);
  ```
- **Named Routes:** Memudahkan penggunaan route pada view atau redirect.
  ```php
  Route::get('/posts/{id}', [PostController::class, 'show'])->name('posts.show');
  ```

### c. Route Grouping dan Middleware
- **Grouping:** Untuk mengelompokkan route dengan prefix tertentu atau middleware yang sama.
  ```php
  Route::prefix('admin')->middleware('auth')->group(function () {
      Route::get('/posts', [PostController::class, 'adminIndex']);
      // Tambahkan route admin lainnya
  });
  ```

---

## 4. Operasi CRUD (Create, Read, Update, Delete)

Operasi CRUD merupakan dasar dalam pengelolaan data di aplikasi. Berikut adalah contoh implementasi CRUD sederhana untuk model `Post`.

### a. Create (Menambahkan Data)
- **Form View:**
  ```blade
  <!-- resources/views/posts/create.blade.php -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>Buat Postingan Baru</title>
  </head>
  <body>
      <h1>Buat Postingan Baru</h1>
      <form action="{{ route('posts.store') }}" method="POST">
          @csrf
          <label for="title">Judul:</label>
          <input type="text" name="title" id="title">
          <br>
          <label for="content">Isi:</label>
          <textarea name="content" id="content"></textarea>
          <br>
          <button type="submit">Simpan</button>
      </form>
  </body>
  </html>
  ```
- **Controller Method:**
  ```php
  public function create()
  {
      return view('posts.create');
  }

  public function store(Request $request)
  {
      $validated = $request->validate([
          'title' => 'required|max:255',
          'content' => 'required'
      ]);
      
      Post::create($validated);
      return redirect()->route('posts.index')->with('success', 'Postingan berhasil dibuat!');
  }
  ```

### b. Read (Menampilkan Data)
- **Index Method:**
  ```php
  public function index()
  {
      $posts = Post::all();
      return view('posts.index', compact('posts'));
  }
  ```
- Tampilan pada view sudah diberikan di bagian MVC di atas.

### c. Update (Memperbarui Data)
- **Form Edit View:**
  ```blade
  <!-- resources/views/posts/edit.blade.php -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>Edit Postingan</title>
  </head>
  <body>
      <h1>Edit Postingan</h1>
      <form action="{{ route('posts.update', $post->id) }}" method="POST">
          @csrf
          @method('PUT')
          <label for="title">Judul:</label>
          <input type="text" name="title" id="title" value="{{ $post->title }}">
          <br>
          <label for="content">Isi:</label>
          <textarea name="content" id="content">{{ $post->content }}</textarea>
          <br>
          <button type="submit">Update</button>
      </form>
  </body>
  </html>
  ```
- **Controller Method:**
  ```php
  public function edit(Post $post)
  {
      return view('posts.edit', compact('post'));
  }

  public function update(Request $request, Post $post)
  {
      $validated = $request->validate([
          'title' => 'required|max:255',
          'content' => 'required'
      ]);

      $post->update($validated);
      return redirect()->route('posts.index')->with('success', 'Postingan berhasil diperbarui!');
  }
  ```

### d. Delete (Menghapus Data)
- **Controller Method:**
  ```php
  public function destroy(Post $post)
  {
      $post->delete();
      return redirect()->route('posts.index')->with('success', 'Postingan berhasil dihapus!');
  }
  ```
- **Route untuk delete:**
  ```php
  Route::delete('/posts/{post}', [PostController::class, 'destroy'])->name('posts.destroy');
  ```
- **Form Delete (Bisa digunakan pada view detail atau index):**
  ```blade
  <form action="{{ route('posts.destroy', $post->id) }}" method="POST" onsubmit="return confirm('Yakin ingin menghapus postingan ini?');">
      @csrf
      @method('DELETE')
      <button type="submit">Hapus</button>
  </form>
  ```

---

## 5. Blade Templating

Blade adalah templating engine bawaan Laravel yang memberikan fitur-fitur seperti template inheritance, komponen, dan direktif sederhana untuk kontrol alur tampilan.

### a. Template Inheritance

Blade memungkinkan Anda membuat *layout* dasar yang kemudian dapat diperluas oleh view lain.

- **Layout Dasar:**
  ```blade
  <!-- resources/views/layouts/app.blade.php -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>@yield('title', 'Aplikasi Laravel')</title>
  </head>
  <body>
      <header>
          <h1>Aplikasi Laravel</h1>
      </header>
      <main>
          @yield('content')
      </main>
      <footer>
          <p>&copy; 2025 Aplikasi Laravel</p>
      </footer>
  </body>
  </html>
  ```
- **View yang Meng-extend Layout:**
  ```blade
  <!-- resources/views/posts/index.blade.php -->
  @extends('layouts.app')

  @section('title', 'Daftar Postingan')

  @section('content')
      <h2>Daftar Postingan</h2>
      @foreach($posts as $post)
          <div>
              <h3>{{ $post->title }}</h3>
              <p>{{ $post->content }}</p>
          </div>
      @endforeach
  @endsection
  ```

### b. Direktif Blade Lainnya

- **Pengkondisian dan Perulangan:**
  ```blade
  @if(count($posts) > 0)
      @foreach($posts as $post)
          <div>{{ $post->title }}</div>
      @endforeach
  @else
      <p>Tidak ada postingan</p>
  @endif
  ```

- **Include Partial Views:**
  ```blade
  <!-- Misal: resources/views/partials/flash.blade.php -->
  @if(session('success'))
      <div class="alert alert-success">
          {{ session('success') }}
      </div>
  @endif
  ```
  Kemudian di view utama:
  ```blade
  @include('partials.flash')
  ```

- **Komponen Blade:**  
  Untuk membuat bagian UI reusable, Anda dapat membuat komponen:
  ```php
  // Membuat komponen dengan perintah artisan
  // php artisan make:component Alert
  ```
  Komponen akan menghasilkan file view di `resources/views/components/alert.blade.php`, yang dapat diakses melalui:
  ```blade
  <x-alert type="success" :message="$message" />
  ```

---

## Kesimpulan
- **Pendahuluan Laravel:** Pengenalan framework dan ecosystemnya.
- **MVC:** Pemisahan logika aplikasi melalui model, view, dan controller.
- **Routing:** Pengaturan alur URL serta pendekatan RESTful.
- **CRUD:** Implementasi operasi dasar untuk pengelolaan data.
- **Blade Templating:** Penggunaan engine templating untuk membuat tampilan dinamis dan reusable.
### Routing
### CRUD
### Blade templating