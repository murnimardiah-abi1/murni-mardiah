# Matchava — Website E-Commerce

Website satu halaman (single-page) untuk brand minuman matcha **Matchava**, lengkap dengan katalog menu, keranjang belanja, alur checkout, pembayaran, hingga konfirmasi transaksi berhasil.

---

## 1. Dokumentasi Bisnis

### 1.1 Tentang Brand

| | |
|---|---|
| **Nama Brand** | Matchava |
| **Tagline** | "Slow down, and sip matcha." |
| **Jenis Usaha** | Minuman siap saji berbasis matcha (matcha latte) |
| **Target Pasar** | Pecinta matcha, anak muda urban, penggemar minuman kekinian yang sehat |
| **Diferensiasi** | Matcha grade upacara dari Jepang, diwhisk langsung saat dipesan, 8 varian rasa |

### 1.2 Daftar Produk & Harga

| No | Nama Produk | Deskripsi Singkat | Harga |
|----|-------------|--------------------|-------|
| 1 | Classic Matcha Latte | Rasa matcha murni, lembut dan creamy | Rp 25.000 |
| 2 | Strawberry Matcha Latte | Manis segar strawberry bertemu matcha | Rp 28.000 |
| 3 | Coconut Matcha Latte | Kelapa creamy berpadu pahit matcha | Rp 27.000 |
| 4 | Mango Matcha Latte | Mangga tropis manis dan menyegarkan | Rp 28.000 |
| 5 | Honey Matcha Latte | Manis alami madu pilihan | Rp 27.000 |
| 6 | Chocolate Matcha Latte | Perpaduan cokelat dan matcha yang kaya | Rp 29.000 |
| 7 | Vanilla Matcha Latte | Aroma vanilla lembut menenangkan | Rp 27.000 |
| 8 | Cream Cheese Matcha | Topping cream cheese asin manis khas | Rp 30.000 |

> Catatan: harga dapat diubah langsung di kode (lihat bagian [4.2 Mengubah Data Produk](#42-mengubah-data-produk)).

### 1.3 Biaya Pengiriman

- Ongkos kirim flat: **Rp 10.000** untuk semua pesanan, ditambahkan otomatis saat checkout.

### 1.4 Metode Pembayaran yang Didukung

| Metode | Keterangan |
|--------|-----------|
| QRIS | Pembayaran scan QR (simulasi) |
| Transfer Bank | Pembayaran manual via transfer (simulasi) |
| E-Wallet | OVO / GoPay / DANA (simulasi) |
| COD | Bayar di tempat saat barang diterima |

> **Catatan penting:** Sistem pembayaran pada website ini adalah **simulasi front-end**. Belum terhubung ke payment gateway sungguhan (seperti Midtrans, Xendit, atau bank). Lihat bagian [5. Status & Batasan](#5-status--batasan-saat-ini) untuk detail dan rencana pengembangan.

### 1.5 Informasi Kontak

| Kanal | Detail |
|-------|--------|
| Telepon / WhatsApp | 0896-0103-8762 |
| Email | murnimardiah82@gmail.com |
| Jam Operasional | Setiap hari, 09.00 – 21.00 |

### 1.6 Alur Pemesanan Pelanggan (Customer Journey)

```
1. Pelanggan membuka website → melihat Home (hero section)
2. Scroll / klik "Lihat Menu" → melihat 8 varian matcha latte
3. Klik tombol "+" pada produk → produk masuk ke Keranjang
4. Klik ikon Keranjang → melihat ringkasan pesanan, bisa ubah jumlah (qty)
5. Klik "Checkout" → isi form: Nama, No. HP, Email, Alamat
6. Klik "Lanjut ke Pembayaran" → pilih metode pembayaran
7. Klik "Bayar Sekarang" → muncul konfirmasi "Transaksi Berhasil"
   beserta Order ID, total bayar, dan metode yang dipilih
8. Keranjang otomatis kosong kembali, siap untuk pemesanan baru
```

### 1.7 Potensi Pengembangan Bisnis Selanjutnya

- Integrasi payment gateway resmi agar transaksi benar-benar diproses
- Sistem riwayat pesanan / member login
- Dashboard admin untuk kelola menu, harga, dan stok
- Integrasi notifikasi WhatsApp/email otomatis ke pelanggan & ke pemilik usaha saat ada pesanan masuk
- Sistem ongkir dinamis berdasarkan jarak/lokasi
- Program loyalitas (poin/reward) untuk pelanggan repeat order

---

## 2. Dokumentasi Teknis

### 2.1 Ringkasan Teknologi

| Komponen | Teknologi |
|----------|-----------|
| Struktur | HTML5 |
| Gaya tampilan | CSS3 murni (custom, tanpa framework eksternal) |
| Interaktivitas | JavaScript (Vanilla JS, tanpa library/framework) |
| Font | Google Fonts — *Fraunces* (display) & *Manrope* (body) |
| Dependensi eksternal | Hanya Google Fonts (via CDN) |
| Tipe aplikasi | Single Page Application (SPA) sederhana, satu file `index.html` |

Website ini **tidak memerlukan backend, database, atau proses build/compile**. Cukup dibuka langsung di browser.

### 2.2 Struktur File

**Versi dengan foto online (loremflickr) / foto base64 (self-contained):**
```
matchava.html      → seluruh website (HTML + CSS + JS dalam satu file)
```

**Versi dengan foto lokal (folder terpisah):**
```
matchava.html
images/
 ├─ classic.jpg
 ├─ strawberry.jpg
 ├─ coconut.jpg
 ├─ mango.jpg
 ├─ honey.jpg
 ├─ chocolate.jpg
 ├─ vanilla.jpg
 └─ creamcheese.jpg
README.md
```

### 2.3 Arsitektur Halaman (Section)

| Section (`id`) | Fungsi |
|------------------|--------|
| `header` (`.nav`) | Navigasi atas: logo, menu link, tombol keranjang |
| `#home` | Hero section: judul, deskripsi brand, CTA |
| `#menu` | Grid 8 kartu produk, masing-masing dengan foto, harga, dan tombol tambah |
| `#about` | Cerita brand (about us) |
| `#contact` | Kartu kontak: telepon, email, jam buka |
| `footer` | Copyright |
| `.drawer` (`#drawer`) | Panel keranjang belanja (slide dari kanan) |
| `.modal-overlay#checkoutModal` | Form data pengiriman |
| `.modal-overlay#paymentModal` | Pemilihan metode pembayaran |
| `.modal-overlay#successModal` | Konfirmasi transaksi berhasil |

### 2.4 Alur Data & Logika JavaScript

#### a. Sumber data produk
Data 8 produk disimpan dalam array `menuItems` di dalam `<script>`:
```js
const menuItems = [
  { id, name, desc, price, icon, img },
  ...
];
```
Array ini menjadi **single source of truth** — kartu menu, isi keranjang, dan ringkasan harga semuanya dibangun secara dinamis dari array ini menggunakan `Array.prototype.map()`.

#### b. State keranjang
```js
let cart = {};   // contoh: { 1: 2, 5: 1 } artinya id=1 qty 2, id=5 qty 1
```
- `addToCart(id)` → menambah qty produk ke object `cart`
- `changeQty(id, delta)` → menambah/mengurangi qty, otomatis hapus produk dari cart jika qty ≤ 0
- `getCartTotal()` → menjumlahkan `price × qty` seluruh item
- `getCartCount()` → menjumlahkan total qty (ditampilkan sebagai badge angka di tombol keranjang)
- `updateCartUI()` → re-render isi drawer keranjang setiap kali state berubah

> Catatan: state `cart` disimpan **hanya di memori browser (variabel JS)**, bukan di `localStorage`/`sessionStorage`/database. Artinya keranjang akan kosong kembali jika halaman di-refresh.

#### c. Alur modal (drawer → checkout → payment → success)
```
openCart()        → tampilkan drawer keranjang
openCheckout()     → tutup drawer, tampilkan modal "Data Pengiriman"
goToPayment()      → validasi form, tampilkan modal "Metode Pembayaran"
processPayment()   → validasi metode terpilih, generate Order ID,
                      tampilkan modal "Transaksi Berhasil", reset cart & form
closeAll()         → menutup seluruh drawer/modal yang sedang terbuka
```

#### d. Validasi yang sudah diterapkan
- Form checkout: Nama, No. HP, dan Alamat wajib diisi (pakai `alert()` sederhana jika kosong)
- Pembayaran: wajib memilih salah satu metode sebelum bisa klik "Bayar Sekarang"
- Tombol "Checkout" otomatis nonaktif (`disabled`) jika keranjang kosong

#### e. Generate Order ID
```js
const orderId = "MTV-" + Date.now().toString().slice(-8);
```
Order ID dibuat dari 8 digit terakhir timestamp saat transaksi diproses, contoh: `MTV-48213907`. Ini **bukan ID transaksi resmi** dari sistem pembayaran, melainkan ID dummy untuk keperluan demo/UI.

### 2.5 Penjelasan Styling (CSS)

- **Tema warna** memakai CSS variable (`:root`) agar konsisten dan mudah diubah:
  - `--matcha-deep` (#3f5d3a) — warna utama (hijau matcha tua)
  - `--matcha-mid` (#6b8c5f) — aksen sekunder
  - `--matcha-pale` (#cfe0b8) — latar elemen kecil (ikon, badge)
  - `--cream` (#f7f3e8) — latar belakang utama
  - `--clay` (#c97b4a) — warna aksen kontras (harga, badge keranjang)
  - `--ink` (#262017) — warna teks utama
  - `--paper` (#fffdf7) — warna latar kartu/komponen terang
- **Tipografi**: `Fraunces` (serif) untuk judul/heading agar terasa elegan & hangat, `Manrope` (sans-serif) untuk body text agar mudah dibaca.
- **Layout** menggunakan CSS Grid & Flexbox, responsif penuh dengan breakpoint di `880px` (lihat blok `@media`).
- **Drawer keranjang** dan **modal** menggunakan `position: fixed` + transisi CSS (`transition`) untuk animasi buka/tutup yang halus, tanpa library animasi eksternal.

### 2.6 Cara Menjalankan

1. Download/copy file `matchava.html` (dan folder `images/` jika menggunakan versi foto lokal).
2. Buka file tersebut langsung di browser (double click), **atau**
3. Gunakan Live Server di VS Code (Extension "Live Server") untuk preview dengan auto-reload saat development.

Tidak ada proses `npm install`, build, atau server backend yang diperlukan.

### 2.7 Cara Deploy (Hosting Online)

Karena ini murni file statis, bisa di-hosting gratis di berbagai platform tanpa konfigurasi backend, contoh:
- **Netlify** / **Vercel** — drag & drop folder project
- **GitHub Pages** — push ke repo GitHub, aktifkan Pages
- **Cloudflare Pages**

---

## 3. Panduan Kustomisasi

### 3.1 Mengubah Data Produk
Edit array `menuItems` di dalam tag `<script>`:
```js
{id:1, name:"Classic Matcha Latte", desc:"Rasa matcha murni...", price:25000, icon:"🍵", img:"images/classic.jpg"}
```
- `name` → nama produk yang tampil di kartu menu
- `desc` → deskripsi singkat
- `price` → harga dalam Rupiah (angka, tanpa titik/koma)
- `icon` → emoji kecil yang tampil sebagai badge di atas foto
- `img` → path/URL foto produk

### 3.2 Mengubah Ongkos Kirim
```js
const SHIPPING = 10000;
```
Ubah angka ini sesuai kebijakan ongkir terbaru.

### 3.3 Mengubah Kontak
Edit langsung pada bagian HTML `<section id="contact">`:
```html
<p>0896-0103-8762</p>
<p>murnimardiah82@gmail.com</p>
```

### 3.4 Menambah/Mengurangi Metode Pembayaran
Tambahkan/hapus blok `<label class="pay-option">` di dalam `#paymentModal`, lalu tambahkan key barunya di object `methodNames` pada fungsi `processPayment()`:
```js
const methodNames = {qris:"QRIS", transfer:"Transfer Bank", ewallet:"E-Wallet", cod:"Bayar di Tempat (COD)"};
```

### 3.5 Mengganti Warna Tema
Cukup ubah nilai hex pada bagian `:root` di awal `<style>`.

---

## 4. Status & Batasan Saat Ini

Website ini adalah **prototype/demo front-end** yang siap dipakai untuk presentasi, latihan, atau landing page sederhana. Beberapa hal yang perlu diketahui:

| Area | Status |
|------|--------|
| Tampilan & alur UX (browse → cart → checkout → bayar → sukses) | ✅ Sudah berfungsi penuh di sisi tampilan (front-end) |
| Penyimpanan pesanan ke database | ❌ Belum ada — pesanan tidak tersimpan permanen |
| Pembayaran ke payment gateway sungguhan | ❌ Belum terhubung — saat ini simulasi |
| Notifikasi otomatis ke pemilik toko (email/WA) saat ada order | ❌ Belum ada |
| Login/akun pelanggan | ❌ Belum ada |
| Manajemen stok produk | ❌ Belum ada |

### Rekomendasi Langkah Berikutnya (jika ingin go-live sungguhan)
1. Integrasikan dengan payment gateway (mis. Midtrans/Xendit) agar pembayaran QRIS/transfer/e-wallet benar-benar diproses.
2. Tambahkan backend sederhana (mis. Node.js/Express atau Google Apps Script) untuk menyimpan data pesanan ke database/spreadsheet.
3. Tambahkan notifikasi otomatis (email/WhatsApp API) ke nomor 0896-0103-8762 setiap ada pesanan baru.
4. Pertimbangkan menambahkan halaman admin untuk kelola menu & melihat daftar pesanan masuk.

---

## 5. Kontak Pengembang / Catatan Tambahan

Dokumen ini dibuat sebagai bagian dari proyek website **Matchava**. Untuk pertanyaan terkait bisnis, hubungi kontak resmi pada bagian [1.5 Informasi Kontak](#15-informasi-kontak). Untuk pertanyaan teknis lanjutan (custom fitur, integrasi backend, dsb.), silakan sesuaikan dokumen ini sesuai kebutuhan pengembangan selanjutnya.
