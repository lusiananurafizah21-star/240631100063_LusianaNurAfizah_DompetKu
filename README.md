
# 💳 DompetKu — Student Finance Manager

## Deskripsi Aplikasi

DompetKu merupakan aplikasi pencatatan pengeluaran
mahasiswa berbasis web yang dikembangkan menggunakan
CodeIgniter 3, PHP, MySQL, dan Bootstrap 5.

Aplikasi ini dirancang untuk membantu mahasiswa mencatat,
memantau, dan mengendalikan pengeluaran sehari-hari
secara praktis, terstruktur, dan efisien.

## Identitas Mahasiswa

- Nama : LUSIANA NUR AFIZAH
- NIM : 240631100063
- Kelas : 5B
- Program Studi : Pendidikan Informatika
- Universitas : Universitas Trunojoyo Madura
- Mata Kuliah : Pemrograman CMS
- Tahun Akademik : 2026/2027

## Tujuan Aplikasi

- Mempermudah pencatatan pengeluaran mahasiswa.
- Membantu pengguna memantau pengeluaran harian.
- Menyediakan informasi pengeluaran berdasarkan kategori.
- Menyimpan bukti transaksi secara digital.
- Mendorong kebiasaan mengelola keuangan dengan baik.

## Fitur Aplikasi

### 1. Landing Page

- Halaman pembuka aplikasi.
- Informasi mengenai DompetKu.
- Informasi fitur dan manfaat aplikasi.
- Panduan penggunaan aplikasi.
- Navigasi menuju halaman login.
- Tampilan modern dengan animasi.

### 2. Autentikasi Pengguna

- Login administrator.
- Validasi username dan password.
- Password tersimpan dalam bentuk hash.
- Pengelolaan session pengguna.
- Pembatasan akses dashboard tanpa login.
- Logout dengan modal konfirmasi.
- Kembali ke landing page setelah logout.

### 3. Dashboard Keuangan

- Total pengeluaran.
- Jumlah transaksi.
- Rata-rata pengeluaran.
- Diagram distribusi pengeluaran.
- Persentase pengeluaran setiap kategori.
- Riwayat transaksi.

### 4. Pengelolaan Data (CRUD)

- Create: menambahkan data pengeluaran.
- Read: menampilkan data pengeluaran.
- Update: mengubah data pengeluaran.
- Delete: menghapus data pengeluaran.

### 5. Pencarian dan Filter

- Pencarian berdasarkan kata kunci.
- Filter berdasarkan kategori.
- Reset pencarian dan filter.

### 6. Upload Foto Bukti Pengeluaran

- Upload foto struk atau nota transaksi.
- Mendukung format JPG, JPEG, dan PNG.
- Ukuran maksimal foto 2 MB.
- Preview foto sebelum disimpan.
- Menampilkan foto dalam tabel transaksi.
- Memperbesar foto melalui Bootstrap Modal.
- Mengganti foto saat mengedit transaksi.
- Menghapus file foto saat transaksi dihapus.

### 7. Validasi dan Notifikasi

- Validasi kolom wajib diisi.
- Validasi tanggal dan kategori.
- Validasi nominal pengeluaran.
- Preview format mata uang Rupiah.
- Notifikasi berhasil dan gagal.
- Konfirmasi sebelum menghapus data.

### 8. Responsive Design

Tampilan aplikasi menggunakan Bootstrap 5 sehingga
dapat menyesuaikan ukuran layar komputer, laptop,
tablet, dan smartphone.

## Teknologi yang Digunakan

- PHP
- CodeIgniter 3
- MySQL / MariaDB
- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- XAMPP
- phpMyAdmin
- Visual Studio Code

## Struktur Database

Nama database: `db_dompetku`

### Tabel pengeluaran

| Field | Tipe Data | Keterangan |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| tanggal | DATE | Tanggal pengeluaran |
| kategori | VARCHAR(40) | Kategori pengeluaran |
| keterangan | VARCHAR(150) | Deskripsi transaksi |
| nominal | INT UNSIGNED | Jumlah pengeluaran |
| foto | VARCHAR(255) | Nama file foto, opsional |

### Tabel users

| Field | Tipe Data | Keterangan |
|---|---|---|
| id | INT | Primary Key, Auto Increment |
| nama | VARCHAR(100) | Nama pengguna |
| username | VARCHAR(50) | Username unik |
| password | VARCHAR(255) | Password hash |

## Kategori Pengeluaran

1. Makanan
2. Transportasi
3. Kuliah
4. Kebutuhan pribadi
5. Lainnya

## Struktur Repository GitHub

    240631100063_LusianaNurAfizah_DompetKu/
    ├── Dokumentasi/
    ├── 240631100063_LusianaNurAfizah_DompetKu.zip
    ├── db_dompetku.sql
    └── README.md

Keterangan:

- Dokumentasi: berisi laporan dokumentasi aplikasi.
- File ZIP: berisi seluruh source code aplikasi DompetKu.
- db_dompetku.sql: berisi hasil ekspor database MySQL.
- README.md: berisi informasi aplikasi dan panduan instalasi.

## Struktur Folder Aplikasi

Struktur utama aplikasi setelah file ZIP diekstrak
dan folder aplikasi diberi nama dompetku:

    dompetku/
    ├── application/
    │   ├── config/
    │   ├── controllers/
    │   │   ├── Auth.php
    │   │   ├── Home.php
    │   │   └── Pengeluaran.php
    │   ├── models/
    │   │   ├── User_model.php
    │   │   └── Pengeluaran_model.php
    │   └── views/
    │       ├── auth/
    │       │   └── login.php
    │       ├── pengeluaran/
    │       │   ├── index.php
    │       │   └── form.php
    │       └── home.php
    ├── assets/
    │   └── bootstrap/
    ├── system/
    ├── uploads/
    │   └── .htaccess
    ├── db_dompetku.sql
    ├── index.php
    └── README.md

## Konsep MVC

### Model

Mengelola komunikasi antara aplikasi dan database,
termasuk proses CRUD dan autentikasi pengguna.

### View

Menampilkan antarmuka landing page, login, dashboard,
form transaksi, dan modal konfirmasi.

### Controller

Mengatur alur aplikasi, menerima input pengguna,
melakukan validasi, serta menghubungkan Model dan View.

## Cara Instalasi

1. Pastikan XAMPP sudah terinstal pada komputer.

2. Download file ZIP proyek dari repository GitHub:

       240631100063_LusianaNurAfizah_DompetKu.zip

3. Ekstrak file ZIP tersebut.

4. Cari folder hasil ekstraksi yang berisi folder
   application, assets, system, uploads, dan file index.php.

5. Ubah nama folder tersebut menjadi dompetku.

6. Salin folder dompetku ke dalam direktori htdocs
   sehingga alamat folder aplikasi menjadi:

       C:\xampp\htdocs\dompetku

7. Jalankan Apache dan MySQL melalui XAMPP.

8. Buka phpMyAdmin melalui browser:

       http://localhost/phpmyadmin/

9. Import file db_dompetku.sql yang tersedia
   pada repository GitHub.

10. Pastikan database db_dompetku berhasil dibuat
    dan memiliki tabel pengeluaran serta users.

## Konfigurasi Database

Buka file berikut:

    application/config/database.php

Sesuaikan konfigurasi database dengan pengaturan
XAMPP pada komputer lokal.

- Hostname : localhost
- Username : root
- Password : kosong
- Database : db_dompetku
- Database Driver : mysqli

Kemudian buka file:

    application/config/config.php

Pastikan konfigurasi base URL sebagai berikut:

    $config['base_url'] = 'http://localhost/dompetku/';

Pastikan folder uploads tersedia dan dapat ditulisi
oleh aplikasi untuk menyimpan foto bukti pengeluaran.

## Cara Menjalankan Aplikasi

1. Pastikan Apache dan MySQL dalam keadaan aktif.
2. Buka browser.
3. Akses alamat berikut:

       http://localhost/dompetku/

4. Halaman pembuka DompetKu akan ditampilkan.
5. Klik tombol Mulai Sekarang atau Masuk.
6. Login menggunakan akun administrator demonstrasi.
7. Dashboard keuangan dapat digunakan.

Informasi akun administrator demonstrasi diberikan
kepada dosen untuk keperluan pengujian aplikasi.

## Cara Penggunaan

1. Buka halaman utama DompetKu.
2. Klik tombol Mulai Sekarang atau Masuk.
3. Login menggunakan akun administrator.
4. Masuk ke dashboard keuangan.
5. Klik Tambah Transaksi.
6. Isi informasi pengeluaran.
7. Tambahkan foto bukti transaksi jika tersedia.
8. Klik Simpan Data.
9. Gunakan fitur Edit, Hapus, Cari, atau Filter.
10. Klik Logout untuk keluar dari aplikasi.

## Alur Sistem

    Landing Page
         ↓
       Login
         ↓
    Dashboard Keuangan
         ↓
    Pengelolaan Data Pengeluaran
         ↓
       Logout
         ↓
    Landing Page

## Dokumentasi Pengujian

Pengujian aplikasi mencakup:

- Pengujian landing page.
- Pengujian login dan logout.
- Pengujian tambah data.
- Pengujian tampil data.
- Pengujian edit data.
- Pengujian hapus data.
- Pengujian pencarian dan filter.
- Pengujian validasi form.
- Pengujian upload dan preview foto.
- Pengujian tampilan responsif.

Laporan dokumentasi beserta tangkapan layar aplikasi
tersedia pada folder Dokumentasi di repository GitHub.

## Penggunaan Artificial Intelligence (AI)

Dalam proses pengembangan aplikasi DompetKu,
ChatGPT digunakan sebagai alat bantu dalam penyusunan
kode program, pengembangan antarmuka, debugging,
dan penyusunan dokumentasi.

Kode program disesuaikan dengan kebutuhan proyek
dan diuji pada lingkungan pengembangan lokal.

## Catatan Penggunaan

Aplikasi ini dikembangkan sebagai proyek akademik
dan dijalankan pada lingkungan localhost.

Gunakan data dan foto transaksi dummy untuk demonstrasi.
Konfigurasi keamanan perlu ditingkatkan sebelum
aplikasi digunakan pada lingkungan produksi.

## Kesimpulan

DompetKu menyediakan sistem pencatatan pengeluaran
mahasiswa berbasis web dengan fitur CRUD, autentikasi,
analisis pengeluaran, pencarian, filter, dan upload
foto bukti transaksi.

Aplikasi ini diharapkan membantu mahasiswa mengelola
pengeluaran secara lebih teratur dan efisien.

---

© 2026 DompetKu — Student Finance Manager

Proyek UAS Pemrograman CMS
Universitas Trunojoyo Madura
