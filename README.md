# StayEase: Sistem Reservasi Hotel

Final Project Pemrograman Web 2026, soal no. 8 (Hotel Reservation). Isi repo: perencanaan (PRD, wireframe, desain UI, ERD) dan **aplikasi** di folder `app/`.

**Tim Radiant**

| NRP | Nama |
|---|---|
| 5025251026 | Jonathan Evan Roestamadji |
| 5025251034 | Ferdyan Dimas Satria |
| 5025251038 | Jovan Steve Antony |

StayEase adalah aplikasi reservasi untuk satu hotel fiktif (StayEase Hotel, Sidoarjo). Tamu memesan sejumlah kamar per tipe kamar pada rentang tanggal tertentu. Admin menentukan nomor kamar saat check-in, lalu mencatat check-out. Teknologi: HTML, CSS, Bootstrap 5, JavaScript, PHP Native, MySQL (XAMPP).

## Isi folder

| Folder/File | Isi |
|---|---|
| `app/` | Aplikasi StayEase (PHP Native + MySQL), lihat bagian **Menjalankan aplikasi** |
| `design/wireframe/` | Wireframe low-fidelity 8 halaman (HTML) |
| `design/mockup/` | Desain UI hi-fi 8 halaman (HTML + Bootstrap 5), dipakai sebagai titik awal aplikasi |
| `design/diagram/` | Diagram arsitektur dan ERD (HTML) |
| `screenshots/` | Screenshot wireframe, desain UI (desktop dan HP), arsitektur, dan ERD. Screenshot aplikasi ada di `screenshots/app/` |
| `GLOSSARY.md` | Istilah domain (Tamu, Tipe Kamar, Kamar, Reservasi, Ketersediaan, status) |

Buka file HTML di `design/` langsung di browser (butuh internet untuk Bootstrap dan Google Fonts).

## Menjalankan aplikasi (XAMPP)

1. Salin folder `app/` ke `C:\xampp\htdocs\` lalu ganti namanya menjadi `stayease`.
2. Jalankan **Apache** dan **MySQL** dari XAMPP Control Panel.
3. Buka http://localhost/phpmyadmin, pilih menu **Import**, lalu impor `stayease/db_stayease.sql`. Database `db_stayease` dan data contoh akan dibuat otomatis.
4. Buka http://localhost/stayease.

Koneksi database ada di `app/config/koneksi.php`. Nilai default-nya mengikuti XAMPP: `localhost`, user `root`, tanpa password.

Tanggal pada data contoh dihitung dari tanggal impor (`CURDATE()`). Karena itu dashboard selalu menampilkan kedatangan dan check-out "hari ini". Untuk mengembalikan data awal, impor ulang file `.sql`.

### Akun demo

| Peran | Email | Password |
|---|---|---|
| Admin | admin@example.com | admin123 |
| Tamu | andi.pratama@example.com | tamu1234 |

Tamu contoh lainnya (Budi, Dewi, Siti, Rizky, Putri) memakai password yang sama: `tamu1234`.

### Struktur aplikasi

```
app/
├── index.php            Beranda (pencarian + tipe kamar)
├── ketersediaan.php     Cek ketersediaan per tipe kamar
├── login.php, daftar.php, logout.php
├── config/koneksi.php   Koneksi MySQLi + session
├── includes/            header/footer, cek_login, fungsi bantu (ketersediaan, format, CSRF)
├── tamu/                reservasi (form), reservasi_saya, batal
├── admin/               dashboard, reservasi, checkin, checkout, tipe_kamar, kamar, tamu
├── assets/              css, js (validasi + interaksi), img
├── uploads/             foto tipe kamar
└── db_stayease.sql      skema 5 tabel + data contoh
```

### Keamanan yang diterapkan

- Password disimpan dengan `password_hash()` dan dicek dengan `password_verify()`.
- Semua query yang memakai input pengguna memakai prepared statement (MySQLi).
- Semua output di-escape dengan `htmlspecialchars()` untuk mencegah XSS.
- Setiap form POST memakai token CSRF.
- Halaman tamu dan admin dicek login dan perannya (`includes/cek_login.php`).
- Tamu hanya bisa membatalkan reservasinya sendiri.
- Reservasi dan check-in berjalan dalam transaksi dengan penguncian baris, supaya kamar terakhir tidak terpesan dua kali.
- Upload foto dicek isinya (JPG/PNG/WEBP, maks. 2 MB) dan disimpan dengan nama acak. Folder `uploads/`, `config/`, dan `includes/` dilindungi `.htaccess`.
- Validasi dilakukan dua kali: di browser (JavaScript/HTML5) dan di server (PHP).

## Sumber

- Soal: https://fajarbaskoro.blogspot.com/2026/12/final-project-pemrograman-web-2026.html
- Foto kamar dan hotel di mockup: [Unsplash](https://unsplash.com) (Unsplash License)
