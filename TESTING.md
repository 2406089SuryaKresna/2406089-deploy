# Laporan Black-Box Testing

**Aplikasi:** MyPortfolio – Website Portofolio Surya Kresna
**URL Uji:** https://2406089-deploy.vercel.app/
**Penguji:** Surya Kresna / 2406089
**Tanggal Pengujian:** 16-12-2026
**Lingkungan Uji:** Production (Vercel), Browser Chrome versi XX, Windows XX

> Kolom **Hasil Aktual** yang bertanda ✅ sudah dicek dari isi halaman. Isi sisanya setelah Anda mencobanya langsung di browser, lalu pilih PASS atau FAIL.

## 1. Metode
Black-Box Testing menguji fungsi berdasarkan input dan output tanpa melihat kode sumber. Karena situs ini berupa portofolio statis (tanpa login, form, atau database), pengujian difokuskan pada **navigasi, tautan, konten, aksi tombol, dan responsivitas**. Skenario positif menguji perilaku normal. Skenario negatif menguji tautan atau kondisi yang berpotensi salah.

## 2. Tabel Hasil Pengujian

| ID | Fitur Diuji | Jenis | Skenario & Data Uji | Hasil Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|---|---|
| TC-01 | Pemuatan Halaman Beranda | Positif | Buka URL utama di browser. | Halaman tampil penuh: navbar, hero "Halo, Saya Surya Kresna", dan semua section. | ✅ Halaman termuat, hero dan section tampil. | PASS |
| TC-02 | Navigasi Navbar | Positif | Klik Home, About, Skills, Projects, Contact satu per satu. | Halaman *scroll* ke section yang sesuai (#home, #about, #skills, #projects, #contact). | simstem menampilkan tampilan yang sesuai dengan apa yang di tuju | **PASS** |
| TC-03 | Tombol Hero | Positif | Klik **Lihat Proyek Saya** lalu **Hubungi Saya**. | Menuju #projects dan #contact. | behasil menuju tampilan yang di tuju |**PASS**|
| TC-04 | Konten Section | Positif | Periksa section Tentang Saya, Keahlian (8 skill), Proyek (3 kartu). | Seluruh konten tampil lengkap dan tidak ada teks terpotong. | ✅ Semua section dan 8 skill tampil; 3 kartu proyek tampil. | PASS |
| TC-05 | Tautan Detail Proyek | Positif | Klik **Detail Proyek** pada tiap kartu. | Terbuka halaman detail/repositori proyek yang sesuai. | Ketiga tautan menuju repo yang sama (`Praktikum_Web_2026`), bukan repo tiap proyek. *(Putuskan: PASS atau FAIL, lalu perbaiki)* | **FAIL** |
| TC-06 | Tombol Kirim Email | Positif | Klik **Kirim Email**. | Gmail compose terbuka ke alamat email milik Anda dengan subjek "Halo dari Portfolio". | Terbuka, tetapi alamat tujuan masih placeholder `emailkamu@gmail.com`. | **FAIL** |
| TC-07 | Tautan Sosial Media | Negatif | Klik ikon GitHub, Instagram, LinkedIn. | Mengarah ke profil pribadi. | Tautan hanya menuju beranda situs masing-masing, bukan profil. | **FAIL** |
| TC-08 | Judul & Metadata Tab | Negatif | Lihat judul tab browser. | Judul sesuai aplikasi (mis. "MyPortfolio – Surya Kresna"). | Judul masih "Create Next App" (bawaan template). | **FAIL** |
| TC-09 | Responsivitas Mobile | Positif | Buka DevTools (F12) → mode perangkat (±375 px). | Tata letak menyesuaikan dan tidak ada konten terpotong; menu tetap dapat dipakai. | TAMPILAN FULL TIDAK ADA YANG TERPOTONG | **PASS**|
| TC-10 | URL Valid | Posistif | Buka `https://2406089-deploy.vercel.app/`. | Menampilkan web protofolio surya kresna | sistem menampilakn web dari portofolio | **PASS** |

## 3. Rekapitulasi

| Keterangan | Jumlah |
|---|---|
| Total Test Case | 10 |
| PASS | 6 |
| FAIL | 4 |
| **Persentase Keberhasilan** | **60 %** (`PASS ÷ Total × 100%`) |

## 4. Catatan Bug & Perbaikan

| ID | Bug yang Ditemukan | Perbaikan yang Perlu Dilakukan | Status Uji Ulang |
|---|---|---|---|
| TC-06 | Email tujuan masih placeholder `emailkamu@gmail.com`. | Ganti dengan email asli pada tautan tombol Kirim Email. | ☐ |
| TC-07 | Tautan sosial media mengarah ke beranda, bukan profil. | Ganti dengan URL profil GitHub, Instagram, dan LinkedIn Anda. | ☐ |
| TC-08 | Judul tab masih "Create Next App". | Ubah `metadata.title` dan `description` di `app/layout.tsx`. | ☐ |
| TC-05 | Tiga tautan Detail Proyek menuju repo yang sama. | Arahkan ke repositori atau halaman detail tiap proyek. | ☐ |

Setelah perbaikan di-*deploy* ulang, uji ulang tiap TC di atas dan ubah statusnya.

## 5. Kesimpulan
Pengujian Black-Box terhadap website MyPortfolio (https://2406089-deploy.vercel.app/) dilakukan pada 10 skenario uji yang mencakup navigasi, tombol aksi, konten, tautan, metadata, responsivitas, dan akses URL. Hasilnya, 6 test case lulus (PASS) dan 4 test case gagal (FAIL), sehingga tingkat keberhasilan pengujian awal sebesar 60%.

Fitur inti situs berjalan baik: halaman termuat, navigasi navbar dan tombol hero mengarah ke section yang benar, konten tampil lengkap, serta tampilan responsif di layar mobile tanpa konten terpotong. Kegagalan terdapat pada aspek konten dan tautan, bukan pada fungsi utama, yaitu tautan Detail Proyek yang menuju repositori yang sama (TC-05), alamat email tujuan yang masih berupa placeholder (TC-06), tautan sosial media yang belum mengarah ke profil pribadi (TC-07), dan judul tab yang masih bawaan template "Create Next App" (TC-08).

Keempat temuan tersebut telah dicatat pada bagian Catatan Bug beserta rencana perbaikannya dan akan diuji ulang setelah perbaikan di-deploy ke Vercel. Karena situs ini bersifat statis, fitur autentikasi dan CRUD berbasis database belum tersedia sehingga belum termasuk dalam cakupan pengujian.