# Implementation Plan: Website Toko Online Kuda Terbang

## Overview

Implementasi website single-page Kuda Terbang secara inkremental: dimulai dari struktur folder dan data, dilanjutkan dengan setiap section UI, interaktivitas JavaScript, lalu pengujian. Setiap task membangun di atas task sebelumnya dan langsung terintegrasi ke halaman utama.

Tech stack: HTML5, Tailwind CSS via CDN, Vanilla JavaScript (ES Modules), fast-check untuk property tests.

---

## Tasks

- [x] 1. Buat struktur folder proyek dan file entry point
  - Buat direktori `assets/css/`, `assets/js/`, `assets/images/`
  - Buat `index.html` dengan boilerplate HTML5: `<meta charset>`, `<meta name="viewport">`, link Tailwind CSS CDN, konfigurasi warna kustom di `<style>` atau Tailwind config inline, dan tag `<script type="module">` untuk `app.js`
  - Tambahkan konfigurasi warna kustom Tailwind: `navy: '#1E3A8A'` dan `orange: '#F97316'` di dalam blok `tailwind.config`
  - Buat `assets/css/custom.css` dengan override minimal (font, smooth scroll `scroll-behavior: smooth`, animasi transisi kustom)
  - Buat file kosong `assets/js/data.js`, `assets/js/components.js`, `assets/js/app.js`
  - _Requirements: 8.1, 8.3, 8.5_

- [x] 2. Isi data dummy realistis di `data.js`
  - [x] 2.1 Tulis array `PRODUCTS` dengan 8 objek produk minyak urut
    - Setiap objek mengikuti model: `{ id, name, shortDesc, fullDesc, benefits[], price, image, category }`
    - Contoh produk: "Minyak Urut Kuda Terbang Original", "Minyak Urut Panas Extra", "Minyak Urut Dingin Mint", "Minyak Urut Jahe Merah", dll.
    - Harga dalam format `"Rp 45.000"` hingga `"Rp 85.000"`
    - Path gambar: `"assets/images/produk-{id}.jpg"` sebagai placeholder
    - _Requirements: 4.1, 4.2_

  - [x] 2.2 Tulis array `FEATURES` dengan 4 objek keunggulan
    - Setiap objek: `{ id, icon, title, description }`
    - Gunakan inline SVG string untuk field `icon`
    - Contoh: "100% Bahan Alami", "Teruji Klinis", "Tanpa Efek Samping", "Pengiriman Cepat"
    - _Requirements: 3.1, 3.2_

  - [x] 2.3 Tulis array `TESTIMONIALS` dengan 6 objek testimoni
    - Setiap objek: `{ id, name, city, review, rating }`
    - Rating antara 4–5, nama dan kota pelanggan fiktif namun realistis (Indonesia)
    - _Requirements: 5.1, 5.2_

  - [x] 2.4 Tulis array `FAQ_ITEMS` dengan 7 objek FAQ
    - Setiap objek: `{ id, question, answer }`
    - Topik: cara pemesanan, bahan produk, cara pakai, efek samping, pengiriman, garansi, dll.
    - _Requirements: 6.1_

- [ ] 3. Implementasi fungsi render komponen di `components.js`
  - [-] 3.1 Implementasi fungsi `generateWhatsAppURL(phone, message)`
    - Terima parameter `phone` (string tanpa `+`) dan `message` (string)
    - Kembalikan URL `https://wa.me/${phone}?text=${encodeURIComponent(message)}`
    - Ekspor fungsi agar dapat diuji
    - _Requirements: 2.2, 4.5, 7.4_

  - [ ]* 3.2 Tulis property test untuk `generateWhatsAppURL`
    - **Property 1: WhatsApp URL selalu valid**
    - **Validates: Requirements 2.2, 4.5, 7.4**
    - Gunakan `fast-check` dengan arbitrary string untuk `phone` dan `message`
    - Verifikasi output selalu diawali `https://wa.me/` dan mengandung parameter `text`

  - [~] 3.3 Implementasi fungsi `renderFeatureCards(features)`
    - Terima array `FEATURES`, kembalikan string HTML
    - Setiap kartu menggunakan kelas Tailwind: rounded-xl, shadow, flex, gap, warna aksen oranye untuk ikon
    - Sertakan ikon SVG, `<h3>` judul, `<p>` deskripsi
    - _Requirements: 3.2_

  - [~] 3.4 Implementasi fungsi `renderProductCards(products)`
    - Terima array `PRODUCTS`, kembalikan string HTML
    - Setiap kartu: gambar dengan `onerror` fallback, nama, deskripsi singkat, harga dalam teks berwarna biru navy, tombol "Lihat Detail" dengan atribut `data-product-id`
    - Tombol "Lihat Detail" menggunakan warna aksen oranye dengan hover transition
    - _Requirements: 4.1, 4.2_

  - [ ]* 3.5 Tulis property test untuk `renderProductCards`
    - **Property 2: Render produk mencakup semua data**
    - **Validates: Requirements 4.1, 4.2**
    - Generate array produk acak dengan fast-check, verifikasi jumlah kartu = jumlah item array

  - [~] 3.6 Implementasi fungsi `renderModalContent(product)`
    - Terima objek produk tunggal, kembalikan string HTML isi modal
    - Tampilkan: nama, gambar, deskripsi lengkap, daftar manfaat `<ul>`, harga, tombol CTA "Pesan via WhatsApp" yang memanggil `generateWhatsAppURL`
    - _Requirements: 4.4, 4.5_

  - [ ]* 3.7 Tulis property test untuk `renderModalContent`
    - **Property 3: Modal menampilkan data produk yang benar**
    - **Validates: Requirements 4.3, 4.4**
    - Generate objek produk acak, verifikasi output HTML mengandung nama, harga, dan setidaknya satu manfaat

  - [ ]* 3.8 Tulis property test untuk pesan WhatsApp modal
    - **Property 4: Pesan WhatsApp modal menyertakan nama produk**
    - **Validates: Requirements 4.5**
    - Generate nama produk acak, verifikasi URL yang dihasilkan mengandung nama produk (ter-encode)

  - [~] 3.9 Implementasi fungsi `renderTestimonialCards(testimonials)`
    - Terima array `TESTIMONIALS`, kembalikan string HTML
    - Setiap kartu: nama, kota, teks ulasan dalam kutipan, bintang rating (render N bintang penuh dari rating integer)
    - Gunakan karakter `★` untuk bintang terisi dan `☆` untuk kosong
    - _Requirements: 5.1, 5.2_

  - [ ]* 3.10 Tulis property test untuk `renderTestimonialCards`
    - **Property 7: Render testimoni mencakup semua data**
    - **Validates: Requirements 5.1, 5.2**
    - Generate array testimoni acak, verifikasi jumlah kartu = jumlah item dan setiap kartu mengandung rating yang benar

  - [~] 3.11 Implementasi fungsi `renderFaqItems(faqItems)`
    - Terima array `FAQ_ITEMS`, kembalikan string HTML
    - Setiap item: `<div data-faq-index="{i}">` dengan pertanyaan dan konten jawaban tersembunyi (kelas `hidden`)
    - Tambahkan ikon panah `▼` yang akan dirotasi saat item aktif
    - _Requirements: 6.1_

- [~] 4. Checkpoint — Verifikasi fungsi render menghasilkan output HTML yang valid
  - Pastikan semua fungsi render dapat dipanggil tanpa error dan menghasilkan string HTML non-kosong.

- [ ] 5. Bangun struktur HTML semua section di `index.html`
  - [~] 5.1 Bangun markup Navbar
    - `<nav id="navbar">`: logo teks "Kuda Terbang" di kiri, tautan `<a href="#beranda">`, `<a href="#layanan">`, `<a href="#portofolio">`, `<a href="#kontak">`, tombol CTA "Pesan Sekarang" di kanan
    - Tombol hamburger `<button id="hamburger-btn">` dan `<div id="mobile-menu" class="hidden">` untuk tampilan mobile
    - Gunakan kelas Tailwind: `fixed`, `top-0`, `z-50`, `w-full`, transisi warna latar belakang
    - _Requirements: 1.1, 1.4_

  - [~] 5.2 Bangun markup Hero Section
    - `<section id="beranda">`: dua kolom pada md+ (teks kiri, gambar kanan), satu kolom pada mobile
    - `<h1>` headline bold berwarna biru navy, `<p>` sub-headline abu-abu, `<a>` tombol CTA besar berwarna oranye
    - `<img>` atau `<svg>` ilustrasi produk di sisi kanan
    - Gunakan kelas Tailwind: `min-h-screen`, `flex`, `items-center`, `grid`, `md:grid-cols-2`
    - _Requirements: 2.1, 2.3_

  - [~] 5.3 Bangun markup section Keunggulan
    - `<section id="layanan">`: judul section, `<div id="features-grid">` sebagai container
    - Grid responsif: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4`
    - _Requirements: 3.1, 3.3, 3.4_

  - [~] 5.4 Bangun markup section Katalog Produk
    - `<section id="portofolio">`: judul section, `<div id="products-grid">` sebagai container
    - Grid responsif: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`
    - _Requirements: 4.1, 4.7, 4.8_

  - [~] 5.5 Bangun markup Modal Detail Produk
    - `<div id="product-modal" class="hidden fixed inset-0 z-50 ...">`: overlay semi-transparan
    - `<div id="modal-content">`: kartu modal putih terpusat, tombol tutup `<button id="close-modal">`
    - `<div id="modal-body">`: container untuk HTML dari `renderModalContent()`
    - _Requirements: 4.3, 4.6_

  - [~] 5.6 Bangun markup section Testimoni
    - `<section>`: judul section, `<div id="testimonials-grid">` sebagai container
    - Grid responsif: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`
    - _Requirements: 5.1, 5.3_

  - [~] 5.7 Bangun markup section FAQ
    - `<section id="kontak">`: judul section, `<div id="faq-container">` sebagai container
    - Lebar maksimal `max-w-3xl` terpusat untuk keterbacaan
    - _Requirements: 6.1_

  - [~] 5.8 Bangun markup Footer
    - `<footer>`: latar belakang biru navy, teks putih
    - Kolom: nama bisnis + deskripsi singkat, info kontak (WhatsApp `<a>`, alamat), ikon media sosial (Instagram, Facebook, TikTok) sebagai `<a target="_blank">`
    - Baris bawah: teks hak cipta `© 2025 Kuda Terbang. Hak Cipta Dilindungi.`
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 6. Implementasi logika interaktivitas di `app.js`
  - [~] 6.1 Implementasi inisialisasi: render semua komponen ke DOM
    - Di dalam `DOMContentLoaded`, panggil semua fungsi render dan suntikkan ke `innerHTML` container masing-masing
    - Pasang WhatsApp URL pada semua tombol CTA statis (hero, footer)
    - _Requirements: 2.1, 3.1, 4.1, 5.1, 6.1_

  - [~] 6.2 Implementasi logika Navbar scroll
    - `window.addEventListener('scroll', handleScroll)`
    - Fungsi `handleScroll()`: jika `window.scrollY >= 50`, tambah kelas `shadow-md bg-white` ke navbar; jika tidak, hapus kelas tersebut
    - Ekspor `handleScroll` untuk pengujian
    - _Requirements: 1.3_

  - [ ]* 6.3 Tulis property test untuk logika scroll navbar
    - **Property 6: Scroll navbar mengikuti ambang batas**
    - **Validates: Requirements 1.3**
    - Simulasikan berbagai nilai `scrollY`, verifikasi kelas navbar berubah tepat di ambang 50px

  - [~] 6.4 Implementasi toggle menu hamburger mobile
    - `document.getElementById('hamburger-btn').addEventListener('click', toggleMobileMenu)`
    - Fungsi `toggleMobileMenu()`: toggle kelas `hidden` pada `#mobile-menu`
    - _Requirements: 1.4, 1.5_

  - [~] 6.5 Implementasi event delegation untuk modal produk
    - `document.getElementById('products-grid').addEventListener('click', handleProductClick)`
    - Fungsi `handleProductClick(e)`: cari elemen dengan `data-product-id`, ambil data produk dari `PRODUCTS`, panggil `renderModalContent()`, tampilkan modal dengan menghapus kelas `hidden`
    - `document.getElementById('close-modal').addEventListener('click', closeModal)`
    - `document.getElementById('product-modal').addEventListener('click', closeModal)` dengan `stopPropagation` di `#modal-content`
    - _Requirements: 4.3, 4.6_

  - [~] 6.6 Implementasi logika Accordion FAQ
    - `document.getElementById('faq-container').addEventListener('click', handleFaqClick)`
    - Fungsi `handleFaqClick(e)`: temukan `data-faq-index` dari target klik
    - Implementasi perilaku eksklusif: tutup semua item, buka hanya item yang diklik (kecuali jika item tersebut sudah aktif — toggle tutup)
    - Variabel `activeFaqIndex` (integer atau `null`) melacak item yang terbuka
    - Ekspor `handleFaqClick` dan `activeFaqIndex` untuk pengujian
    - _Requirements: 6.2, 6.3, 6.4_

  - [ ]* 6.7 Tulis property test untuk logika Accordion eksklusif
    - **Property 5: Accordion bersifat eksklusif**
    - **Validates: Requirements 6.2**
    - Generate urutan klik acak pada N item FAQ, verifikasi bahwa jumlah item terbuka selalu ≤ 1

- [~] 7. Checkpoint — Verifikasi semua section dan interaktivitas berfungsi dengan benar
  - Pastikan semua event listener terpasang, modal dapat dibuka dan ditutup, accordion bekerja dengan benar, dan navbar merespons scroll.

- [ ] 8. Tambahkan animasi, styling detail, dan responsivitas akhir
  - [~] 8.1 Tambahkan kelas animasi Tailwind pada semua elemen interaktif
    - Tambahkan `transition`, `duration-300`, `ease-in-out` pada tombol, kartu produk, dan item FAQ
    - Tambahkan `hover:scale-105` atau `hover:shadow-lg` pada Kartu_Produk dan Kartu_Keunggulan
    - _Requirements: 8.2_

  - [~] 8.2 Implementasi fallback gambar produk
    - Pada setiap `<img>` di Kartu_Produk dan Modal_Detail, tambahkan atribut `onerror`
    - Handler `onerror`: set `src` ke URL `https://placehold.co/400x300/e5e7eb/6b7280?text={nama_produk}` atau gunakan data URI placeholder abu-abu
    - _Requirements: 8.4_

  - [~] 8.3 Verifikasi konsistensi penggunaan warna dan tipografi
    - Pastikan semua elemen heading menggunakan biru navy (`text-blue-900` atau custom `navy`)
    - Pastikan semua Tombol_CTA dan elemen aksen menggunakan oranye (`text-orange-500` atau custom `orange`)
    - Pastikan teks body menggunakan abu-abu (`text-gray-600`, `text-gray-700`)
    - _Requirements: 8.3_

  - [~] 8.4 Tambahkan ilustrasi/gambar hero SVG
    - Buat atau embed SVG ilustrasi sederhana bertema kesehatan/herbal di `assets/images/hero-illustration.svg`
    - Gunakan warna yang selaras dengan palet (navy dan oranye)
    - _Requirements: 2.1_

- [~] 9. Final checkpoint — Validasi keseluruhan website
  - Pastikan semua property test lulus, tampilan mobile dan desktop konsisten, dan semua tautan WhatsApp dan media sosial berfungsi dengan format yang benar.

---

## Notes

- Task bertanda `*` adalah opsional dan dapat dilewati untuk MVP yang lebih cepat
- Setiap task merujuk persyaratan spesifik untuk keterlacakan
- Checkpoint memastikan validasi inkremental sebelum melanjutkan
- Property tests menggunakan `fast-check` dan harus dijalankan minimal 100 iterasi
- Unit tests memvalidasi contoh spesifik dan edge case
- Gunakan `Vitest` dengan JSDOM environment untuk menjalankan semua test (`vitest --run`)

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3.1"] },
    { "id": 3, "tasks": ["3.2", "3.3", "3.4"] },
    { "id": 4, "tasks": ["3.5", "3.6"] },
    { "id": 5, "tasks": ["3.7", "3.8", "3.9"] },
    { "id": 6, "tasks": ["3.10", "3.11"] },
    { "id": 7, "tasks": ["4"] },
    { "id": 8, "tasks": ["5.1", "5.2", "5.3", "5.4"] },
    { "id": 9, "tasks": ["5.5", "5.6", "5.7", "5.8"] },
    { "id": 10, "tasks": ["6.1"] },
    { "id": 11, "tasks": ["6.2", "6.4", "6.5"] },
    { "id": 12, "tasks": ["6.3", "6.6"] },
    { "id": 13, "tasks": ["6.7"] },
    { "id": 14, "tasks": ["7"] },
    { "id": 15, "tasks": ["8.1", "8.2", "8.3", "8.4"] },
    { "id": 16, "tasks": ["9"] }
  ]
}
```
