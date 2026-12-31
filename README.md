# EzRent

EzRent adalah website rental kendaraan (motor dan mobil) berbasis PHP native dan MySQL. Pengguna bisa melihat daftar kendaraan, memesan, mengunggah KTP, dan membayar lewat Midtrans; admin mengelola kendaraan, pesanan, pengguna, kode diskon, dan laporan.

## Fitur

### Pengunjung
- Beranda dengan video hero dan pilihan kendaraan
- Daftar kendaraan per jenis (motor, mobil) dengan filter dan pencarian, serta halaman detail kendaraan
- Halaman Tentang, Kontak, dan Syarat & Ketentuan
- Registrasi, login, lupa password, dan reset password (link reset ditampilkan langsung di halaman, belum dikirim lewat email)

### Pengguna (setelah login)
- Dashboard pengguna
- Booking kendaraan dengan upload foto KTP dan nomor KTP
- Kode diskon saat booking
- Pembayaran lewat Midtrans (Snap) atau instruksi transfer bank, lalu invoice
- Riwayat dan detail pesanan, pembatalan pesanan
- Ulasan (review) setelah sewa
- Pesan ke admin dan halaman profil

### Admin (`pages/admin/`)
- Dashboard dengan statistik dan grafik (Chart.js)
- Kelola pesanan (termasuk melihat data identitas pelanggan)
- Tambah, ubah, dan hapus kendaraan beserta fotonya
- Kelola pengguna, pesan masuk, kode diskon, laporan, dan pengaturan
- Halaman uji pembayaran Midtrans sandbox (`test-payment.php`)

## Tech stack

- PHP native (PDO) dan MySQL/MariaDB
- HTML, CSS, JavaScript
- Bootstrap 5 (file lokal di `assets/`), Font Awesome, Chart.js
- Midtrans (Snap dan Core API, mode sandbox)

## Struktur folder

```
index.php            redirect ke pages/index.php
pages/               halaman publik, login/register, dan detail kendaraan
pages/user/          halaman pengguna (booking, pembayaran, invoice, review, profil)
pages/admin/         panel admin
php/api/             endpoint AJAX (token Midtrans, cek pembayaran, validasi diskon, kirim pesan)
php/config/          konfigurasi database dan Midtrans (*.example.php)
php/includes/        fungsi bersama, header/footer, MidtransAPI.php
php/webhooks/        notifikasi pembayaran dari Midtrans
php/uploads/ktp/     tempat file KTP yang diunggah pengguna
database/            file SQL (skema awal dan update)
assets/              CSS, JS, gambar kendaraan, foto tim, video
screenshots/         tangkapan layar aplikasi
```

## Cara menjalankan

Butuh PHP dan MySQL/MariaDB, misalnya lewat XAMPP atau Laragon.

### 1. Clone ke folder web server

```bash
git clone https://github.com/njhbil/ezrent.git
```

Taruh folder `ezrent` di `htdocs` (XAMPP) atau `www` (Laragon), lalu jalankan Apache dan MySQL.

### 2. Siapkan database

Import file SQL di folder `database/` berurutan (lewat phpMyAdmin atau command line):

```bash
mysql -u root -p < database/ezrent.sql                       # buat database ezrent + tabel awal
mysql -u root -p ezrent < database/setup_vehicles_v2.sql     # data 40 kendaraan (menghapus data kendaraan lama)
mysql -u root -p ezrent < database/add_ktp_support.sql       # kolom KTP di bookings
mysql -u root -p ezrent < database/setup_discount_system.sql # tabel dan contoh kode diskon
mysql -u root -p ezrent < database/midtrans_update.sql       # kolom untuk Midtrans
mysql -u root -p ezrent < database/fix_payment_integration.sql
```

Penjelasan fitur diskon ada di [`database/DISCOUNT_SETUP_README.md`](database/DISCOUNT_SETUP_README.md).

`database/ezrent.sql` juga membuat satu akun admin (`admin@ezrent.com`). Lihat komentar di file itu untuk password awalnya, dan segera ganti setelah login. Akun pengguna biasa dibuat lewat halaman registrasi.

Catatan: halaman review (`pages/user/review.php`) memakai tabel `reviews`, yang belum dibuat oleh file SQL mana pun di repo ini.

### 3. Konfigurasi

Salin file contoh konfigurasi, lalu isi dengan data lokal Anda:

```bash
cp php/config/database.example.php php/config/database.php
cp php/config/midtrans.example.php php/config/midtrans.php
```

- `database.php`: isi `$host`, `$db`, `$user`, `$pass` sesuai MySQL lokal (XAMPP biasanya `root` tanpa password).
- `midtrans.php`: isi server key dan client key sandbox dari dashboard Midtrans. Kode juga memanggil `getMidtransSnapUrl()` dan konstanta `MIDTRANS_ENV` (`sandbox` atau `production`), yang belum ada di file contoh, jadi tambahkan keduanya.

Jangan commit kedua file ini, karena berisi kredensial.

Pastikan folder `php/uploads/ktp/` dan `assets/images/vehicles/` bisa ditulis oleh web server.

### 4. Buka aplikasi

Buka http://localhost/ezrent di browser.

## Screenshots

### Beranda
![Beranda](screenshots/home.png)

### Pilihan kendaraan
![Pilihan kendaraan](screenshots/property_list.png)

### Daftar dan filter kendaraan
![Daftar kendaraan](screenshots/property_detail.png)

### Dashboard admin
![Dashboard admin](screenshots/admin_dashboard.png)

### Beranda pengguna
![Beranda pengguna](screenshots/user_dashboard.png)

## Tim

- Nabil Akbar
- Dimas Abdus Syukur
- Muhammad Fathur
- Muhammad Fahreza
