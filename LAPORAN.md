# Laporan Praktikum Modul 11
## Pengujian Black-Box Testing & Dokumentasi Sistem

| | |
|---|---|
| **Nama / NIM** | Surya Kresna / 2406089 |
| **Mata Kuliah** | Praktikum Pemrograman Web (IFRWP5151) |
| **Aplikasi** | MyPortfolio – Website Portofolio |
| **Repositori** | https://github.com/USERNAME_ANDA/NAMA_REPO |
| **Live Demo** | https://2406089-deploy.vercel.app |

---

# BAGIAN A – Laporan Hasil Pengujian Black-Box Testing

## A.1 Tujuan
Memastikan seluruh fitur situs berfungsi sesuai spesifikasi pada skenario normal (*positive testing*) dan skenario yang berpotensi salah (*negative testing*), tanpa memeriksa kode sumber.

## A.2 Lingkungan Uji
| Komponen | Keterangan |
|---|---|
| URL | https://2406089-deploy.vercel.app (production, Vercel) |
| Server lokal (opsional) | `npm run dev` di `http://localhost:3000` |
| OS / Browser | Windows XX / Chrome XX |

## A.3 Tabel Skenario Uji

| ID | Fitur Diuji | Jenis | Skenario & Data Uji | Hasil Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|---|---|
| TC-01 | Pemuatan Halaman Beranda | Positif | Buka URL utama di browser. | Halaman tampil penuh: navbar, hero, dan semua section. | Halaman termuat, hero dan section tampil. | PASS |
| TC-02 | Navigasi Navbar | Positif | Klik Home, About, Skills, Projects, Contact. | Halaman *scroll* ke section yang sesuai. | Sistem menampilkan section yang dituju. | PASS |
| TC-03 | Tombol Hero | Positif | Klik **Lihat Proyek Saya** dan **Hubungi Saya**. | Menuju #projects dan #contact. | Berhasil menuju section yang dituju. | PASS |
| TC-04 | Konten Section | Positif | Periksa Tentang Saya, Keahlian (8 skill), Proyek (3 kartu). | Seluruh konten tampil lengkap. | Semua section, 8 skill, dan 3 kartu proyek tampil. | PASS |
| TC-05 | Tautan Detail Proyek | Positif | Klik **Detail Proyek** pada tiap kartu. | Terbuka halaman/repositori proyek yang sesuai. | Ketiga tautan menuju repo yang sama (`Praktikum_Web_2026`). | **FAIL** |
| TC-06 | Tombol Kirim Email | Positif | Klik **Kirim Email**. | Gmail compose terbuka ke email milik penguji. | Alamat tujuan masih placeholder `emailkamu@gmail.com`. | **FAIL** |
| TC-07 | Tautan Sosial Media | Negatif | Klik ikon GitHub, Instagram, LinkedIn. | Mengarah ke profil pribadi. | Tautan hanya menuju beranda situs masing-masing. | **FAIL** |
| TC-08 | Judul & Metadata Tab | Negatif | Lihat judul tab browser. | Judul sesuai aplikasi. | Judul masih "Create Next App". | **FAIL** |
| TC-09 | Responsivitas Mobile | Positif | DevTools (F12) → mode perangkat (±375 px). | Tata letak menyesuaikan, tidak ada konten terpotong. | Tampilan penuh, tidak ada konten terpotong. | PASS |
| TC-10 | URL Valid | Positif | Buka `https://2406089-deploy.vercel.app/`. | Menampilkan website portofolio. | Website portofolio tampil. | PASS |

Detail lengkap dan riwayat uji ulang ada di [`../TESTING.md`](../TESTING.md). Screenshot bukti uji disimpan di `docs/screenshots/`.

## A.4 Rekapitulasi

| Total TC | PASS | FAIL | Persentase Keberhasilan |
|---|---|---|---|
| 10 | 6 | 4 | 60 % |

Rumus: `(jumlah PASS ÷ total TC) × 100%`. Angka di atas adalah hasil pengujian awal. Perbarui setelah uji ulang.

## A.5 Catatan Perbaikan Bug

| ID TC | Bug | Perbaikan | Uji Ulang |
|---|---|---|---|
| TC-05 | Tiga tautan Detail Proyek menuju repo yang sama. | Arahkan tiap kartu ke repositori/live demo proyeknya masing-masing. | ☐ |
| TC-06 | Email tujuan masih placeholder. | Ganti dengan email asli (`2406089@itg.ac.id`). | ☐ |
| TC-07 | Tautan sosial media menuju beranda situs. | Ganti dengan URL profil GitHub, Instagram, dan LinkedIn. | ☐ |
| TC-08 | Judul tab masih "Create Next App". | Ubah `metadata.title` dan `description` di `layout.tsx`. | ☐ |

## A.6 Kesimpulan
Dari 10 skenario uji, 6 lulus dan 4 gagal (keberhasilan awal 60%). Fungsi inti situs (pemuatan halaman, navigasi, tombol, konten, dan responsivitas) berjalan baik. Kegagalan terdapat pada konten dan tautan, dan akan diperbaiki lalu diuji ulang setelah *deploy* ke Vercel. Fitur autentikasi dan CRUD belum tersedia karena situs bersifat statis.

---

# BAGIAN B – Panduan Penggunaan (User Manual)

## B.1 Gambaran Umum
MyPortfolio adalah website portofolio satu halaman milik Surya Kresna. Pengunjung dapat mengenal pemiliknya, melihat keahlian dan proyek, serta menghubunginya lewat email atau media sosial. Akses di **https://2406089-deploy.vercel.app**. Tidak perlu mendaftar atau login.

## B.2 Membuka Beranda
1. Buka alamat situs di browser.
2. Bagian atas menampilkan sapaan "Halo, Saya Surya Kresna", dua tombol aksi, dan navbar.

![Beranda](./screenshots/01-beranda.png)

## B.3 Berpindah Antar Bagian
Klik menu **Home, About, Skills, Projects, Contact** pada navbar. Halaman akan bergulir ke bagian yang dipilih. Tombol **Lihat Proyek Saya** menuju daftar proyek, dan **Hubungi Saya** menuju bagian kontak.

![Navbar](./screenshots/02-navigasi.png)

## B.4 Tentang Saya dan Keahlian
- **About:** perkenalan singkat dan bidang yang ditekuni.
- **Skills:** daftar teknologi yang dikuasai (HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS, MySQL).

![Tentang dan Keahlian](./screenshots/03-about-skills.png)

## B.5 Melihat Proyek
Pada bagian **Projects** terdapat tiga kartu proyek. Klik **Detail Proyek** untuk membuka repositori proyek di GitHub.

![Proyek](./screenshots/04-projects.png)

## B.6 Menghubungi Pemilik
1. Buka bagian **Contact**.
2. Klik **Kirim Email**. Jendela Gmail terbuka dengan subjek "Halo dari Portfolio". Tulis pesan lalu kirim.
3. Alternatif: klik ikon GitHub, Instagram, atau LinkedIn.

![Kontak](./screenshots/05-contact.png)

## B.7 Penggunaan di Ponsel
Situs menyesuaikan tampilan layar kecil. Gunakan menu navbar atau gulir ke bawah untuk melihat seluruh bagian.

## B.8 Batasan Sistem
- Situs statis: tidak ada login, registrasi, formulir input, atau pengelolaan data (CRUD).
- Pesan hanya dapat dikirim lewat tombol *Kirim Email* (membuka Gmail), bukan formulir kontak di situs.