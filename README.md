# Modul Mahasiswa

Aplikasi CRUD data mahasiswa sederhana yang dibuat sebagai tugas praktikum Pemrograman Berbasis Web (PBW) menggunakan CodeIgniter 4.

## Tujuan Praktikum

Menerapkan konsep MVC pada CodeIgniter 4, menghubungkan aplikasi ke database MySQL, serta menggunakan validasi bawaan framework dan Flashdata.

## Teknologi

- PHP 8.2 atau versi yang didukung CodeIgniter 4
- CodeIgniter 4
- MySQL melalui XAMPP/phpMyAdmin
- Bootstrap 5.3
- Composer

## Struktur MVC

- **Model — `app/Models/MahasiswaModel.php`:** menentukan tabel, primary key, dan field yang dapat disimpan. Akses database dilakukan melalui model.
- **Controller — `app/Controllers/Mahasiswa.php`:** menangani request, operasi CRUD, validasi input, dan pesan Flashdata.
- **View — `app/Views/mahasiswa/`:** menampilkan tabel daftar mahasiswa dan formulir tambah/edit. View tidak menjalankan query atau logika database.
- **Routes — `app/Config/Routes.php`:** memetakan URL ke method controller.

## Fitur CRUD

- Menampilkan seluruh mahasiswa di halaman utama.
- Menambahkan data mahasiswa.
- Mengubah data mahasiswa, dengan NIM dan email tetap unik selain record yang sedang diedit.
- Menghapus data dengan konfirmasi.
- Pesan hasil operasi ditampilkan menggunakan Flashdata.

Field yang disimpan: NIM, nama, email, program studi, dan angkatan. Kolom `id` menjadi primary key auto increment.

## Validasi CI4

Controller memakai Validation Rules bawaan CodeIgniter 4: NIM wajib, maksimal 20 karakter dan unik; nama wajib, maksimal 100 karakter; email wajib, format email valid, maksimal 100 karakter dan unik; program studi wajib, maksimal 100 karakter; angkatan wajib berupa bilangan bulat antara 2000–2100. Kesalahan validasi ditampilkan pada formulir dan input sebelumnya dipertahankan.

## Instalasi dan Menjalankan Aplikasi

1. Pastikan PHP, Composer, ekstensi PHP `mysqli`, serta MySQL tersedia. Jalankan MySQL dari XAMPP.
2. Dari root project, instal dependency (sudah dilakukan untuk project ini):

   ```sh
   composer install
   ```

3. Buat database dan tabel dengan mengimpor `database/db_mahasiswa.sql` melalui tab **Import** di phpMyAdmin. Alternatif: jalankan file SQL tersebut menggunakan klien MySQL.
4. Sesuaikan pengaturan koneksi pada `.env`. Nilai awal menggunakan konfigurasi default XAMPP: host `127.0.0.1`, port `3306`, user `root`, tanpa password.
5. Jalankan server development:

   ```sh
   php spark serve
   ```

6. Buka `http://localhost:8080/`.

File `.env` tidak dilacak Git; ubah kredensialnya sesuai konfigurasi MySQL lokal Anda. Untuk Apache XAMPP, arahkan document root ke folder `public` CodeIgniter dan sesuaikan `app.baseURL` di `.env`.

## Database

File SQL ada di `database/db_mahasiswa.sql`. Skema membuat database `db_mahasiswa` dan tabel `mahasiswa` dengan `id` auto increment sebagai primary key serta unique key untuk NIM dan email. Batas unik juga divalidasi pada formulir melalui aturan CI4.

## Dokumentasi Screenshot

Simpan screenshot aplikasi yang benar-benar diambil saat aplikasi berjalan di folder [`screenshots/`](screenshots/). Folder ini disediakan untuk dokumentasi; belum ada screenshot karena aplikasi belum difoto dari tampilan browser.
