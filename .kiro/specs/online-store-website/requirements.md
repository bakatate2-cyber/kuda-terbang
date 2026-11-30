# Requirements Document

## Introduction

Website toko online **Kuda Terbang** adalah sebuah landing page satu halaman (_single-page_) yang menampilkan katalog produk minyak urut tradisional. Tujuan utama website ini adalah mempresentasikan produk secara profesional dan mengarahkan pengunjung untuk melakukan pemesanan melalui WhatsApp. Website dibangun dengan HTML5, Tailwind CSS (via CDN), dan Vanilla JavaScript, mengusung desain modern, minimalis, dan sepenuhnya responsif (_mobile-first_).

## Glossary

- **Website**: Aplikasi web satu halaman (single-page) yang diakses melalui browser.
- **Navbar**: Bilah navigasi di bagian atas halaman yang berisi logo dan tautan menu.
- **Hero_Section**: Bagian pembuka utama halaman berisi headline dan tombol CTA.
- **Katalog**: Bagian yang menampilkan daftar produk dalam format grid.
- **Kartu_Produk**: Elemen UI yang menampilkan informasi satu produk (gambar, judul, harga, tombol).
- **Tombol_CTA**: Tombol ajakan bertindak (_Call-to-Action_) yang mengarahkan pengguna ke WhatsApp.
- **Modal_Detail**: Jendela overlay yang menampilkan informasi lengkap satu produk.
- **Accordion**: Komponen tanya-jawab yang dapat dibuka dan ditutup.
- **Kartu_Keunggulan**: Elemen UI yang menampilkan satu nilai jual utama dengan ikon.
- **Kartu_Testimoni**: Elemen UI yang menampilkan ulasan dari satu pelanggan.
- **Footer**: Bagian bawah halaman berisi informasi kontak dan tautan media sosial.
- **Smooth_Scroll**: Efek animasi perpindahan halaman saat tautan navigasi diklik.
- **WhatsApp_URL**: URL berformat `https://wa.me/{nomor}?text={pesan}` untuk membuka WhatsApp.

---

## Requirements

### Persyaratan 1: Navigasi Halaman

**Kisah Pengguna:** Sebagai pengunjung, saya ingin melihat navigasi yang jelas di bagian atas halaman, sehingga saya dapat berpindah ke bagian yang saya inginkan dengan mudah.

#### Kriteria Penerimaan

1. THE Website SHALL menampilkan Navbar yang berisi logo "Kuda Terbang" di sisi kiri, tautan menu (Beranda, Layanan, Portofolio, Kontak), dan satu Tombol_CTA di sisi kanan.
2. WHEN pengguna mengklik tautan menu pada Navbar, THE Website SHALL melakukan Smooth_Scroll ke bagian halaman yang sesuai.
3. WHILE pengguna menggulir halaman melewati batas 50 piksel dari atas, THE Navbar SHALL menampilkan latar belakang putih dengan bayangan (_shadow_) untuk mempertahankan keterbacaan.
4. WHEN pengguna mengakses website pada lebar layar di bawah 768 piksel, THE Navbar SHALL menyembunyikan tautan menu dan menampilkan tombol hamburger sebagai gantinya.
5. WHEN pengguna mengklik tombol hamburger, THE Navbar SHALL menampilkan atau menyembunyikan menu navigasi vertikal di bawah Navbar.

---

### Persyaratan 2: Bagian Hero

**Kisah Pengguna:** Sebagai pengunjung, saya ingin melihat pesan utama yang menarik saat pertama kali membuka website, sehingga saya langsung memahami produk yang ditawarkan dan terdorong untuk mengambil tindakan.

#### Kriteria Penerimaan

1. THE Hero_Section SHALL menampilkan headline utama, sub-headline singkat, satu Tombol_CTA utama bertuliskan "Pesan Sekarang via WhatsApp", dan satu gambar ilustrasi produk di sisi kanan (pada desktop).
2. WHEN pengguna mengklik Tombol_CTA pada Hero_Section, THE Website SHALL membuka WhatsApp_URL pada tab baru dengan nomor dan pesan pemesanan yang telah ditentukan.
3. WHEN pengguna mengakses website pada lebar layar di bawah 768 piksel, THE Hero_Section SHALL menampilkan konten dalam susunan vertikal dengan gambar di bawah teks.

---

### Persyaratan 3: Bagian Keunggulan

**Kisah Pengguna:** Sebagai pengunjung, saya ingin mengetahui nilai jual utama produk Kuda Terbang, sehingga saya dapat membandingkan dan meyakini kualitasnya sebelum memesan.

#### Kriteria Penerimaan

1. THE Website SHALL menampilkan bagian Keunggulan yang berisi tepat 4 (empat) Kartu_Keunggulan.
2. THE Kartu_Keunggulan SHALL menampilkan ikon SVG, judul singkat, dan deskripsi satu kalimat yang menjelaskan nilai jual tersebut.
3. WHEN pengguna mengakses website pada lebar layar di bawah 768 piksel, THE Website SHALL menampilkan Kartu_Keunggulan dalam tata letak dua kolom.
4. WHEN pengguna mengakses website pada lebar layar di bawah 480 piksel, THE Website SHALL menampilkan Kartu_Keunggulan dalam tata letak satu kolom.

---

### Persyaratan 4: Katalog Produk

**Kisah Pengguna:** Sebagai pengunjung, saya ingin melihat daftar lengkap produk dengan harga, sehingga saya dapat memilih produk yang sesuai dengan kebutuhan saya.

#### Kriteria Penerimaan

1. THE Website SHALL menampilkan bagian Katalog yang berisi minimal 6 (enam) Kartu_Produk dalam tata letak grid responsif.
2. THE Kartu_Produk SHALL menampilkan gambar produk, nama produk, deskripsi singkat, harga, dan satu tombol bertuliskan "Lihat Detail".
3. WHEN pengguna mengklik tombol "Lihat Detail" pada sebuah Kartu_Produk, THE Website SHALL menampilkan Modal_Detail yang berisi informasi lengkap produk tersebut.
4. THE Modal_Detail SHALL menampilkan nama produk, gambar, deskripsi lengkap, manfaat, harga, dan satu Tombol_CTA bertuliskan "Pesan via WhatsApp".
5. WHEN pengguna mengklik Tombol_CTA pada Modal_Detail, THE Website SHALL membuka WhatsApp_URL pada tab baru dengan nama produk yang dipilih disertakan dalam pesan.
6. WHEN pengguna mengklik area di luar Modal_Detail atau tombol tutup, THE Website SHALL menutup Modal_Detail dan mengembalikan tampilan ke halaman utama.
7. WHEN pengguna mengakses website pada lebar layar di bawah 768 piksel, THE Website SHALL menampilkan Katalog dalam tata letak dua kolom.
8. WHEN pengguna mengakses website pada lebar layar di bawah 480 piksel, THE Website SHALL menampilkan Katalog dalam tata letak satu kolom.

---

### Persyaratan 5: Bagian Testimoni

**Kisah Pengguna:** Sebagai pengunjung, saya ingin membaca ulasan dari pelanggan sebelumnya, sehingga saya merasa lebih yakin untuk memesan produk.

#### Kriteria Penerimaan

1. THE Website SHALL menampilkan bagian Testimoni yang berisi minimal 4 (empat) Kartu_Testimoni.
2. THE Kartu_Testimoni SHALL menampilkan nama pelanggan, asal kota, teks ulasan, dan rating bintang (1–5).
3. WHEN pengguna mengakses website pada lebar layar di bawah 768 piksel, THE Website SHALL menampilkan Kartu_Testimoni dalam tata letak satu kolom berupa _slider_ atau susunan vertikal.

---

### Persyaratan 6: Bagian FAQ (Tanya Jawab)

**Kisah Pengguna:** Sebagai pengunjung, saya ingin mendapatkan jawaban atas pertanyaan umum tentang produk dan pemesanan, sehingga saya tidak perlu menghubungi penjual hanya untuk pertanyaan dasar.

#### Kriteria Penerimaan

1. THE Website SHALL menampilkan bagian FAQ yang berisi minimal 5 (lima) pasang pertanyaan dan jawaban menggunakan komponen Accordion.
2. WHEN pengguna mengklik sebuah pertanyaan pada Accordion, THE Website SHALL menampilkan jawaban terkait dan menyembunyikan jawaban lainnya (perilaku _exclusive_).
3. WHEN pengguna mengklik pertanyaan yang sedang aktif terbuka, THE Website SHALL menutup jawaban tersebut.
4. IF tidak ada item Accordion yang aktif, THEN THE Website SHALL menampilkan semua pertanyaan dalam keadaan tertutup sebagai kondisi awal.

---

### Persyaratan 7: Footer dan Informasi Kontak

**Kisah Pengguna:** Sebagai pengunjung, saya ingin menemukan informasi kontak dan tautan media sosial dengan mudah, sehingga saya dapat menghubungi atau mengikuti Kuda Terbang di platform lain.

#### Kriteria Penerimaan

1. THE Footer SHALL menampilkan nama bisnis "Kuda Terbang", deskripsi singkat, nomor WhatsApp, alamat usaha, dan tautan ke media sosial (Instagram, Facebook, TikTok).
2. WHEN pengguna mengklik tautan media sosial, THE Website SHALL membuka URL media sosial tersebut pada tab baru.
3. THE Footer SHALL menampilkan teks hak cipta dengan tahun yang sesuai.
4. WHEN pengguna mengklik nomor WhatsApp pada Footer, THE Website SHALL membuka WhatsApp_URL pada tab baru.

---

### Persyaratan 8: Responsivitas dan Kinerja Visual

**Kisah Pengguna:** Sebagai pengunjung yang mengakses dari perangkat mobile, saya ingin website terasa nyaman dan cepat, sehingga pengalaman berbelanja saya tetap menyenangkan tanpa hambatan.

#### Kriteria Penerimaan

1. THE Website SHALL menggunakan pendekatan _mobile-first_ pada semua komponen dengan breakpoint Tailwind CSS standar (`sm`, `md`, `lg`).
2. THE Website SHALL menerapkan animasi transisi halus pada semua interaksi hover dan perubahan status komponen menggunakan kelas Tailwind CSS `transition` dan `duration`.
3. THE Website SHALL menggunakan palet warna utama Biru Navy `#1E3A8A` dan aksen Oranye `#F97316` secara konsisten di seluruh halaman.
4. WHERE gambar produk belum tersedia, THE Website SHALL menampilkan placeholder gambar dengan latar belakang abu-abu dan teks deskriptif.
5. THE Website SHALL memuat seluruh aset (Tailwind CSS via CDN, ikon, font) tanpa memerlukan proses _build_ lokal.
