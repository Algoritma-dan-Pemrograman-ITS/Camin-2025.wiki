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



### Laravel with Vue
### Eloquent
### Advance in CRUD
```
php artisan make:model NAME -a
```
1. Migration
2. Model
3. Controller
4. Factory
5. Seeder
6. Request
7. Policy

## FINAL PROJECT

[Join Github Classroom](https://classroom.github.com/a/F2jMNYEq)