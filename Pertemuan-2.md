## Laravel Lanjutan
Materi ini dirancang untuk memahami topik-topik lanjutan dalam pengembangan aplikasi web menggunakan Laravel 12. Outline ini mencakup integrasi dengan Livewire, React, dan Vue, penggunaan Eloquent, serta operasi CRUD tingkat lanjut menggunakan perintah artisan.

### Laravel with Livewire
Livewire memanfaatkan Blade untuk merender komponen secara langsung di server, menjadikannya alternatif sederhana dibandingkan framework JavaScript seperti Vue atau React.

Membuat komponent Livewire, contoh membuat Counter
```
php artisan make:livewire Counter
```
Hal tersebut akan menghasilkan 2 file:
CLASS: app/Livewire/Counter.php
VIEW:  resources/views/livewire/counter.blade.php

Class Counter `Counter.php`
```php
class Counter extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
    
    public function render()
    {
        return view('livewire.counter');
    }
}
```

View `counter.blade.php`
```php
<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>
```

**Kelebihan Laravel dengan Livewire (_Server-driven UI_)**
NO | KELEBIHAN | PENJELASAN
-- | -- | --
1️⃣ | Tanpa JavaScript Manual | Kamu bisa membuat UI dinamis langsung dengan Blade dan PHP, tanpa harus menulis JS. Sangat cocok untuk PHP developer.
2️⃣ | Integrasi Penuh dengan Laravel | Mendukung fitur Laravel seperti validation, routing, authorization, file uploads, dan Eloquent ORM secara langsung.
3️⃣ | Realtime Interaksi dengan Komponen | Perubahan data langsung muncul di UI berkat DOM diffing. Tak perlu AJAX manual.
4️⃣ | Cocok untuk CRUD dan Form yang Dinamis | Sangat efisien untuk mengelola form, tabel dinamis, modal, notifikasi, dll.
5️⃣ | Komponen Ringan dan Mudah Digunakan | Struktur class + view membuat kodenya bersih dan mudah dipelihara.
6️⃣ | Livewire + Alpine.js = Powerful | Kombinasi ini memungkinkan pembuatan frontend interaktif tanpa framework frontend besar.


### Laravel with React
React adalah library JavaScript populer untuk membangun antarmuka pengguna yang interaktif. Laravel 12 menyediakan starter kit resmi untuk React, yang menggunakan Inertia.js untuk menghubungkan backend Laravel dengan frontend React tanpa perlu API terpisah.
**Instalasi** 
```
npm install react react-dom
npm install --save-dev @vitejs/plugin-react
```
## Laravel Lanjutan
Materi ini dirancang untuk memahami topik-topik lanjutan dalam pengembangan aplikasi web menggunakan Laravel 12. Outline ini mencakup integrasi dengan Livewire, React, dan Vue, penggunaan Eloquent, serta operasi CRUD tingkat lanjut menggunakan perintah artisan.

### Laravel with Livewire
Livewire memanfaatkan Blade untuk merender komponen secara langsung di server, menjadikannya alternatif sederhana dibandingkan framework JavaScript seperti Vue atau React.

Membuat komponent Livewire, contoh membuat Counter
```
php artisan make:livewire Counter
```
Hal tersebut akan menghasilkan 2 file:
CLASS: app/Livewire/Counter.php
VIEW:  resources/views/livewire/counter.blade.php

Class Counter `Counter.php`
```php
class Counter extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
    
    public function render()
    {
        return view('livewire.counter');
    }
}
```

View `counter.blade.php`
```php
<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>
```

**Kelebihan Laravel dengan Livewire (_Server-driven UI_)**
NO | KELEBIHAN | PENJELASAN
-- | -- | --
1️⃣ | Tanpa JavaScript Manual | Kamu bisa membuat UI dinamis langsung dengan Blade dan PHP, tanpa harus menulis JS. Sangat cocok untuk PHP developer.
2️⃣ | Integrasi Penuh dengan Laravel | Mendukung fitur Laravel seperti validation, routing, authorization, file uploads, dan Eloquent ORM secara langsung.
3️⃣ | Realtime Interaksi dengan Komponen | Perubahan data langsung muncul di UI berkat DOM diffing. Tak perlu AJAX manual.
4️⃣ | Cocok untuk CRUD dan Form yang Dinamis | Sangat efisien untuk mengelola form, tabel dinamis, modal, notifikasi, dll.
5️⃣ | Komponen Ringan dan Mudah Digunakan | Struktur class + view membuat kodenya bersih dan mudah dipelihara.
6️⃣ | Livewire + Alpine.js = Powerful | Kombinasi ini memungkinkan pembuatan frontend interaktif tanpa framework frontend besar.


### Laravel with React
React adalah library JavaScript populer untuk membangun antarmuka pengguna yang interaktif. Laravel 12 menyediakan starter kit resmi untuk React, yang menggunakan Inertia.js untuk menghubungkan backend Laravel dengan frontend React tanpa perlu API terpisah.

**Integrasi dengan Inertia.js**
Laravel menggunakan Inertia.js sebagai penghubung antara backend Laravel dan frontend React. Dengan Inertia, kita bisa membuat aplikasi single-page (SPA) tanpa harus menulis API yang rumit. Inertia akan mengatur pengiriman data dari controller Laravel ke komponen React, sehingga alur kerjanya tetap seperti membuat aplikasi Laravel biasa, tapi dengan tampilan dinamis dari React.

**Instalasi** 
```
npm install react react-dom
npm install --save-dev @vitejs/plugin-react
```
Kemudian, update file vite.config.js agar mendukung plugin React:
```
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/js/app.jsx'],
            refresh: true,
        }),
        react(),
    ],
});
```
Contoh pemakaiannya sama seperti react pada umumnya:
```js
// resources/js/Pages/Example.jsx
export default function Example() {
    return <h1>Hello from React!</h1>;
}
```

Dan untuk menampilkannya, kamu bisa menggunakan route dan controller Laravel seperti biasa:
```
// routes/web.php
use Inertia\Inertia;

Route::get('/example', function () {
    return Inertia::render('Example');
});
```
**Kelebihan Laravel dengan React (_Client-driven UI_)**
NO | KELEBIHAN | PENJELASAN
-- | -- | --
1️⃣ | Frontend yang Kaya dan Interaktif | React sangat bagus untuk membangun aplikasi SPA atau UI berbasis komponen yang kompleks.
2️⃣ | State Management yang Kuat | Dengan useState, Context, atau Redux, kamu bisa mengatur data global secara terstruktur.
3️⃣ | Kompatibel dengan Ekosistem JavaScript Modern | Kamu bisa memanfaatkan pustaka JS seperti Chart.js, DnD, Formik, dll.
4️⃣ | Performant untuk Aplikasi Besar | React mengelola DOM secara efisien dengan Virtual DOM dan rendering pintar.
5️⃣ | Dukungan Vite di Laravel 12 | React langsung terintegrasi dengan Vite, membuat proses build cepat dan modern.
6️⃣ | Komunitas Besar dan Dokumentasi Lengkap | React sangat populer, sehingga banyak plugin, tutorial, dan komunitas besar.



### Laravel with Vue
Vue.js adalah framework JavaScript progresif yang dirancang untuk membangun antarmuka pengguna yang fleksibel dan responsif. Laravel 12 secara resmi mendukung Vue dan menyediakan starter kit yang memudahkan integrasi Vue ke dalam proyek Laravel.

**Integrasi dengan Inertia.js**
Sama seperti React, Laravel menggunakan Inertia.js untuk menjembatani frontend Vue dengan backend Laravel. Inertia memungkinkan kamu membangun aplikasi single-page (SPA) tanpa harus membuat REST API secara manual. Inertia akan mengelola komunikasi data antara controller Laravel dan komponen Vue.
**Instalasi**
Untuk menggunakan Vue di dalam Laravel, kamu perlu menginstal dependensi berikut:
```
npm install vue
npm install --save-dev @vitejs/plugin-vue
```
Lalu, update file vite.config.js agar mendukung plugin Vue:
```
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/js/app.js'],
            refresh: true,
        }),
        vue(),
    ],
});
```

**Contoh Penggunaan Vue di Laravel**
Kamu bisa langsung membuat komponen Vue seperti ini:
```
<!-- resources/js/Pages/Example.vue -->
<template>
    <h1>Hello from Vue!</h1>
</template>

<script setup>
</script>
```
Dan untuk menampilkannya di browser, cukup buat route seperti ini:
```
// routes/web.php
use Inertia\Inertia;

Route::get('/example', function () {
    return Inertia::render('Example');
});
```

**Kelebihan Laravel dengan Vue (_Client-driven UI dengan pendekatan progresif_)**
NO | KELEBIHAN | PENJELASAN
-- | -- | --
1️⃣ | Integrasi Penuh dengan Laravel | Vue secara historis digunakan sejak Laravel 5, jadi ekosistemnya sudah sangat matang.
2️⃣ | Sintaks Sederhana & Mudah Dipahami | Lebih mudah dipelajari dibanding React, khususnya bagi PHP developer pemula di frontend.
3️⃣ | Reactive & Declarative | Vue menyederhanakan pengikatan data dan DOM. Apa yang kamu lihat di template itulah yang terjadi.
4️⃣ | Modular dan Ringan | Komponen Vue bersifat encapsulated dan ringan. Cocok untuk kondisi SPA dan MPA.
5️⃣ | Vue SFC (Single File Component) | HTML, CSS, dan JS digabung dalam satu file .vue. Sangat rapi dan mudah dipelihara.
6️⃣ | Vue + Pinia/Vuex + VueRouter | Vue mendukung arsitektur scale-up dengan pustaka resmi seperti

### **Sesuaikan kebutuhan**
KEBUTUHAN APLIKASI | REKOMENDASI
-- | --
CRUD admin panel klasik | Laravel + Livewire
Aplikasi SPA interaktif (chat, dashboard) | Laravel + React
Aplikasi dinamis, modular, dan ringan | Laravel + Vue
Developer hanya familiar dengan PHP | Livewire
Tim frontend berpengalaman JS (React) | React
Butuh dukungan resmi Laravel & frontend nyaman | Vue


## Laravel Eloquent

1. Migration

Migration pada Laravel merupakan sebuah fitur yang dapat membantu kita mengelola database secara efisien dengan menggunakan kode. Migration membantu kita dalam membuat (create), mengubah (edit), dan menghapus (delete) struktur tabel dan kolom pada database milik kita dengan cepat dan mudah. Dengan menggunakan migration kita dapat membuat skema database secara langsung dengan mengeksekusi kode program, bukan melalui eksekusi query SQL. Dengan menggunakan migration, kita menggantikan query SQL dengan kode program PHP untuk membuat skema database kita.

### Struktur File Migration

Anda dapat langsung melihat salah satu file migration yang sudah dibuatkan oleh laravel ketika pertama kali kita menginstall pada path `database/migrations`. Misal kita buka pada file `0001_01_01_000000_create_users_table.php`

![contoh user migration](https://github.com/prnndk/hgts/blob/main/Modul2/source/user_migration.png)

Pada file tersebut dapat dilihat ada dua function yaitu `up()` dan `down()`. Fungsi `up()` berisi perubahan struktur yang diinginkan, pada contoh fungsi tersebut dapat berisi beberapa `Schema::create()` yang berarti pada satu fungsi dapat membuat sekaligus beberapa tabel. Sementara fungsi `down()` berisi pembatalan aksi terhadap perubahan struktur yang dilakukan oleh `up()`.

### Perintah Migration

Berikut merupakan perintah yang dapat dijalankan di terminal berkaitan dengan migration:

```bash
### Menjalankan migrasi
php artisan migrate
### Mengembalikan perubahan database ke versi sebelum diubah
php artisan migrate:rollback

#Mengembalikan semua migrasi dan kemudian menjalankan perintah migrasi.
php artisan migrate:refresh

### Mereset Database dan melakukan migrasi ulang
php artisan migrate:fresh
```

### Membuat Migration

Pada modul 1 kita telah belajar untuk menampilkan data secara statis melalui array data yang kita buat, sekarang kita akan membuat sebuah table pada database yang akan menampung data dari aplikasi yang kita buat.

Untuk itu pertama kita dapat membuat sebuah migration file yang akan membuat sebuah table. Perintah untuk membuat migration adalah

```bash
php artisan make:migration create_[nama]_table
```

setelah berhasil membuat buka folder `database/migrations` untuk membuka file yang barusan dibuat. Misal kita akan membuat tabel `mahasiswa`, maka pada fungsi `up()` dapat dituliskan.

```php
public function up()
{
    Schema::create('mahasiswa', function (Blueprint $table) {
        $table->id(); // bisa diganti misal mau jadi uuid $table->uuid('id')->primary();
        $table->string('email')->unique();
        $table->timestamps();
    });
}
```

> Untuk dapat mengetahui tipe data apa saja yang tersedia dapat dilihat di [sini](https://laravel.com/docs/12.x/migrations#available-column-types)

## FINAL PROJECT

[Join Github Classroom](https://classroom.github.com/a/F2jMNYEq)