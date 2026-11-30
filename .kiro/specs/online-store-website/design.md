# Design Document

## Overview

Website Kuda Terbang adalah sebuah _single-page_ marketing website yang dibangun menggunakan HTML5, Tailwind CSS (via CDN), dan Vanilla JavaScript. Website ini berfungsi sebagai katalog produk digital dan saluran konversi utama menuju pemesanan via WhatsApp. Semua rendering dilakukan di sisi klien tanpa backend atau proses build.

Pendekatan arsitektur mengutamakan **simplisitas dan zero-dependency**: tidak ada framework JavaScript, tidak ada bundler, hanya satu file HTML utama dengan JavaScript modular yang diorganisasi dalam objek literal. Data produk, testimoni, dan FAQ disimpan sebagai array objek JavaScript di dalam file data terpisah.

---

## Architecture

```
kuda-terbang/
├── index.html              # Entry point utama, struktur HTML semua section
├── assets/
│   ├── css/
│   │   └── custom.css      # Override dan kelas khusus yang tidak tersedia di Tailwind CDN
│   ├── js/
│   │   ├── data.js         # Data dummy: produk, testimoni, FAQ, keunggulan
│   │   ├── components.js   # Fungsi render komponen (kartu produk, testimoni, FAQ, modal)
│   │   └── app.js          # Inisialisasi, event listeners, logika interaktivitas
│   └── images/
│       └── hero-illustration.svg  # Ilustrasi hero section
└── .kiro/
    └── specs/online-store-website/  # Dokumen spec ini
```

**Aliran Data:**
1. `data.js` dimuat dan mendefinisikan array data global (`PRODUCTS`, `TESTIMONIALS`, `FAQ_ITEMS`, `FEATURES`).
2. `components.js` membaca array tersebut dan mengekspor fungsi yang mengembalikan string HTML.
3. `app.js` memanggil fungsi render, menyuntikkan HTML ke DOM, lalu memasang semua event listener.

---

## Components and Interfaces

### 1. Navbar Component
- **File:** `index.html` (markup statis) + `app.js` (logika scroll dan toggle)
- **Elemen:** Logo teks, tautan navigasi `<a href="#section-id">`, tombol CTA, tombol hamburger `<button id="hamburger-btn">`, menu mobile `<div id="mobile-menu">`
- **State:** `isScrolled` (boolean) dikontrol oleh `window.addEventListener('scroll', ...)`, `isMobileMenuOpen` dikontrol oleh klik hamburger.

### 2. Hero Section Component
- **File:** `index.html` (markup statis)
- **Elemen:** `<h1>` headline, `<p>` sub-headline, `<a>` tombol CTA WhatsApp, `<img>` atau SVG ilustrasi
- **Fungsi Helper:** `generateWhatsAppURL(phone, message)` → mengembalikan string URL lengkap

### 3. Features (Keunggulan) Component
- **File:** `components.js` → `renderFeatureCards()`, `index.html` (container `<div id="features-grid">`)
- **Input:** Array `FEATURES` dari `data.js`
- **Output:** String HTML sejumlah `<div>` Kartu_Keunggulan

### 4. Product Catalog Component
- **File:** `components.js` → `renderProductCards()`, `index.html` (container `<div id="products-grid">`)
- **Input:** Array `PRODUCTS` dari `data.js`
- **Output:** String HTML sejumlah `<div>` Kartu_Produk dengan atribut `data-product-id`

### 5. Modal Detail Component
- **File:** `components.js` → `renderModalContent(product)`, `index.html` (wrapper `<div id="product-modal">`)
- **Input:** Objek produk tunggal dari `PRODUCTS`
- **Output:** String HTML isi modal
- **State:** Modal visible/hidden dikontrol oleh toggle kelas Tailwind `hidden`

### 6. Testimonials Component
- **File:** `components.js` → `renderTestimonialCards()`, `index.html` (container `<div id="testimonials-grid">`)
- **Input:** Array `TESTIMONIALS` dari `data.js`
- **Output:** String HTML sejumlah `<div>` Kartu_Testimoni dengan bintang rating

### 7. FAQ Accordion Component
- **File:** `components.js` → `renderFaqItems()`, `index.html` (container `<div id="faq-container">`)
- **Input:** Array `FAQ_ITEMS` dari `data.js`
- **Output:** String HTML sejumlah `<div>` accordion item dengan atribut `data-faq-index`
- **State:** Index item yang aktif disimpan dalam variabel `activeFaqIndex` (integer atau `null`)

### 8. Footer Component
- **File:** `index.html` (markup statis)
- **Elemen:** Nama bisnis, deskripsi, kontak WhatsApp `<a>`, alamat, ikon media sosial `<a>`

---

## Data Models

### Model Produk (`PRODUCTS`)
```javascript
{
  id: Number,              // Identifier unik, e.g., 1
  name: String,            // Nama produk, e.g., "Minyak Urut Kuda Terbang Original"
  shortDesc: String,       // Deskripsi singkat untuk kartu katalog (maks 80 karakter)
  fullDesc: String,        // Deskripsi lengkap untuk modal detail
  benefits: [String],      // Array manfaat, e.g., ["Meredakan nyeri otot", "..."]
  price: String,           // Harga format Rupiah, e.g., "Rp 45.000"
  image: String,           // Path/URL gambar, e.g., "assets/images/produk-1.jpg"
  category: String         // Kategori, e.g., "Original", "Panas", "Dingin"
}
```

### Model Keunggulan (`FEATURES`)
```javascript
{
  id: Number,
  icon: String,            // String SVG inline atau nama ikon
  title: String,           // Judul keunggulan, e.g., "100% Bahan Alami"
  description: String      // Deskripsi satu kalimat
}
```

### Model Testimoni (`TESTIMONIALS`)
```javascript
{
  id: Number,
  name: String,            // Nama pelanggan
  city: String,            // Kota asal, e.g., "Jakarta"
  review: String,          // Teks ulasan
  rating: Number           // Nilai 1–5
}
```

### Model FAQ (`FAQ_ITEMS`)
```javascript
{
  id: Number,
  question: String,        // Teks pertanyaan
  answer: String           // Teks jawaban lengkap
}
```

---

## Correctness Properties

*Sebuah property adalah karakteristik atau perilaku yang harus berlaku pada semua eksekusi valid dari sebuah sistem — pada dasarnya, sebuah pernyataan formal tentang apa yang seharusnya dilakukan sistem. Property berfungsi sebagai jembatan antara spesifikasi yang dapat dibaca manusia dan jaminan kebenaran yang dapat diverifikasi oleh mesin.*

### Property 1: WhatsApp URL selalu valid

*Untuk semua* nomor telepon valid dan teks pesan apapun, fungsi `generateWhatsAppURL(phone, message)` harus menghasilkan URL yang diawali dengan `https://wa.me/` dan mengandung nomor telepon serta parameter pesan yang ter-encode.

**Validates: Requirements 2.2, 4.5, 7.4**

### Property 2: Render produk mencakup semua data

*Untuk semua* array data produk dengan N item, fungsi `renderProductCards()` harus menghasilkan tepat N elemen Kartu_Produk di DOM, masing-masing mengandung nama produk, harga, dan tombol "Lihat Detail".

**Validates: Requirements 4.1, 4.2**

### Property 3: Modal menampilkan data produk yang benar

*Untuk semua* objek produk dalam array `PRODUCTS`, setelah `renderModalContent(product)` dipanggil, konten modal harus mengandung nama produk, harga, deskripsi lengkap, dan setidaknya satu manfaat dari array `benefits` produk tersebut.

**Validates: Requirements 4.3, 4.4**

### Property 4: Pesan WhatsApp modal menyertakan nama produk

*Untuk semua* produk dengan nama apapun, URL WhatsApp yang dihasilkan oleh tombol CTA modal harus mengandung nama produk tersebut (atau versi ter-encode-nya) di dalam parameter `text`.

**Validates: Requirements 4.5**

### Property 5: Accordion bersifat eksklusif (hanya satu item terbuka)

*Untuk semua* array FAQ dengan N item, setelah pengguna mengklik item manapun, jumlah item yang berada dalam status terbuka (visible) harus selalu ≤ 1 (tidak pernah lebih dari satu).

**Validates: Requirements 6.2**

### Property 6: Scroll navbar mengikuti ambang batas

*Untuk semua* nilai posisi scroll (0 hingga tinggi dokumen maksimal), Navbar harus menampilkan shadow jika dan hanya jika nilai scroll ≥ 50 piksel.

**Validates: Requirements 1.3**

### Property 7: Render testimoni mencakup semua data

*Untuk semua* array data testimoni dengan N item, fungsi `renderTestimonialCards()` harus menghasilkan tepat N elemen Kartu_Testimoni di DOM, masing-masing mengandung nama, kota, teks ulasan, dan representasi bintang rating sesuai nilai `rating` objek testimoni.

**Validates: Requirements 5.1, 5.2**

---

## Error Handling

| Skenario | Penanganan |
|---|---|
| Gambar produk tidak ditemukan (`404`) | Event `onerror` pada `<img>` mengganti `src` dengan URL placeholder abu-abu berisi teks nama produk |
| Array data kosong (produk/testimoni/FAQ) | Fungsi render menampilkan pesan fallback: "Data belum tersedia" di dalam container yang sesuai |
| WhatsApp tidak terpasang di desktop | URL `https://wa.me/` membuka WhatsApp Web secara otomatis di browser; tidak perlu penanganan khusus |
| Klik modal overlay | Event listener pada overlay `<div>` menutup modal; event propagation dari konten modal di-`stopPropagation()` |

---

## Testing Strategy

Karena website ini dibangun tanpa framework dan berjalan di browser, strategi pengujian menggunakan kombinasi:

### Unit Tests (Vanilla JS)
- Menggunakan library ringan seperti **[Vitest](https://vitest.dev/)** atau test runner browser sederhana
- Fokus pada fungsi-fungsi murni yang dapat diisolasi:
  - `generateWhatsAppURL(phone, message)` → validasi format URL
  - `renderProductCards(products)` → validasi output HTML
  - `renderModalContent(product)` → validasi kelengkapan konten modal
  - `renderTestimonialCards(testimonials)` → validasi render rating bintang
  - Logika toggle Accordion → validasi state management

### Property-Based Tests
- Menggunakan library **[fast-check](https://fast-check.io/)** untuk Vanilla JavaScript
- Setiap property harus dijalankan minimal **100 iterasi**
- Tag format: `Feature: online-store-website, Property {N}: {deskripsi property}`

#### Daftar Property Test:

| Property | Fungsi yang Diuji | Library |
|---|---|---|
| Property 1: WhatsApp URL valid | `generateWhatsAppURL` | fast-check |
| Property 2: Render produk mencakup semua data | `renderProductCards` | fast-check |
| Property 3: Modal menampilkan data produk yang benar | `renderModalContent` | fast-check |
| Property 4: Pesan modal menyertakan nama produk | `renderModalContent` + URL generation | fast-check |
| Property 5: Accordion eksklusif | `toggleAccordion` | fast-check |
| Property 6: Scroll navbar mengikuti ambang batas | `handleScroll` | fast-check |
| Property 7: Render testimoni mencakup semua data | `renderTestimonialCards` | fast-check |

### Integration / Example Tests
- Verifikasi keberadaan elemen DOM pada page load (navbar, hero, footer)
- Verifikasi perilaku responsif (simulasi lebar layar berbeda)
- Verifikasi bahwa klik di luar modal menutupnya

### Panduan Implementasi
- Ekspor semua fungsi dari `components.js` dan `app.js` agar dapat diuji secara terisolasi
- Gunakan JSDOM (tersedia via Vitest) untuk simulasi DOM dalam unit test
- Hindari global state; setiap fungsi harus menerima data sebagai parameter
