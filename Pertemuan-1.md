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
### Routing
### CRUD
### Blade templating