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