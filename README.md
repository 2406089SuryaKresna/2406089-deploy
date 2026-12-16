# Nama Aplikasi Web Anda (Contoh: Sistem Manajemen Proyek & Portofolio)
Modul 11: Pengujian Black-Box Testing & Dokumentasi Sistem | Praktikum Pemrograman Web
Aplikasi web full-stack modern yang dikembangkan menggunakan **Next.js 16 (App Router)**,
**Tailwind CSS**, dan basis data **MySQL (Laragon)** sebagai luaran Praktikum Pemrograman Web
(IFRWP5151).
## 1. Fitur Utama Aplikasi
- Autentikasi Pengguna (Registrasi, Login dengan enkripsi bcrypt, dan Logout).
- Manajemen Sesi Aman berbasis HTTP-Only Cookie & Proteksi Rute (`proxy.ts`).
- Operasi CRUD Data Terintegrasi dengan MySQL Laragon melalui Prisma ORM.
- Antarmuka Responsif berbasis Tailwind CSS & Komponen Modern.
## 2. Teknologi yang Digunakan (Tech Stack)
- **Framework:** Next.js 16 (React 19, TypeScript)
- **Styling & UI:** Tailwind CSS, shadcn/ui, Lucide React
- **Database & ORM:** MySQL (Laragon), Prisma ORM
- **Deployment:** Vercel Cloud Platform
## 3. Panduan Instalasi Lokal
1. Clone repositori ini ke komputer lokal:
 `git clone https://github.com/USERNAME_ANDA/NAMA_REPO.git`
2. Masuk ke direktori proyek dan instal dependensi:
 `npm install`
3. Salin berkas `.env.example` menjadi `.env` dan sesuaikan koneksi MySQL Laragon:
 `DATABASE_URL="mysql://root:@127.0.0.1:3306/nama_database"`
4. Sinkronkan skema tabel ke MySQL Laragon (atau impor berkas `database.sql` via HeidiSQL):
 `npx prisma db push`
5. Jalankan server pengembangan:
 `npm run dev`
## 4. Batasan Sistem (System Limitations)
- Aplikasi dijalankan pada lingkungan server lokal Laragon (Port 3306) untuk modul yang
membutuhkan basis data relasional.
- Belum mendukung fitur pemulihan kata sandi (forgot password) melalui layanan SMTP email
eksternal.