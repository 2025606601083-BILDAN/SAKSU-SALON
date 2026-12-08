# SAKSU Salon — Tugas Akhir Desain Web

Repositori ini berisi source code website booking salon **SAKSU** untuk tugas proyek akhir mata kuliah Desain Web (Studi Kasus 6: Platform Booking Barbershop / Salon).

## Anggota Kelompok 1
1. Bildan Ferly Nugraha
2. Muhammad Adnan Rizki Abdillah
3. Silmi Uzma
4. Indah Zahrotul Aini
5. Affan Cahya Sadio

## Desain — mengikuti referensi Next Premium Barbershop
Web ini mengikuti bahasa desain https://nextsalon.co.id/ (Next Premium Barbershop): latar gelap hangat, foto besar, teks pendek, satu aksen oranye. Palet diambil langsung dari situs referensi — oranye primer `#F73F03` (tombol, harga, tautan aktif), coklat gelap `#271F1F` (latar bagian gelap, judul), coklat pekat `#221212` (hero dan footer), krem hangat `#F7F4F0` (latar bagian terang), putih `#FFFFFF`, abu teks `#A1A1A1`. Isinya baris-baris sederhana (daftar layanan, daftar hairstylist, form booking), sudut tajam (radius 0), dan detail lokal yang spesifik (alamat, jam buka, nama hairstylist). Tanpa tema hiasan, tanpa gradien, tanpa animasi scroll.

## Teknologi
- HTML5 + **Bootstrap 5.3** (CDN) untuk grid, tabel, dan komponen form.
- CSS custom di `css/style.css` — warna sesuai palet di atas; radius sudut dimatikan di semua komponen Bootstrap lewat variabel `--bs-border-radius`.
- Font Jost (judul dan isi) dari Google Fonts, mengikuti situs referensi.
- JavaScript + `localStorage` untuk data dummy dan riwayat booking.

## Isi Halaman
- `index.html` : Beranda — headline, foto salon, jam buka hari ini (dihitung dari `js/data.js`), daftar layanan populer, tiga alasan, dan tombol booking.
- `layanan.html` : Daftar layanan lengkap dengan filter kategori dan kolom pencarian, lalu daftar hairstylist (foto, peran, spesialisasi, rating).
- `booking.html` : Booking 3 langkah (pilih layanan, pilih hairstylist dan jam, lalu isi data diri) dengan ringkasan di samping.
- `konfirmasi.html` : Bukti reservasi (kode booking, detail, cetak/simpan PDF, pembatalan) dan riwayat booking dari localStorage.
- `tentang.html` : Cerita salon, sekilas angka, tabel jam buka dan kontak, dan form kirim pesan.

## Cara Menjalankan
Buka file `index.html` langsung di browser (Chrome, Edge, atau Firefox), atau jalankan lewat ekstensi Live Server di VS Code. Semua data disimpan sementara di browser menggunakan `localStorage`.
