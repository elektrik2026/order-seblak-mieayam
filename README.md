# 🔥 Web App Pemesanan & Kasir (POS) Seblak & Mie Ayam

Aplikasi web Full-Stack berbasis **GitHub Pages (HTML5 + Tailwind CSS + Vanilla JS)** yang terintegrasi penuh dengan **Google Apps Script**, **Google Sheets** (Database), dan **Google Drive** (Penyimpanan Foto Menu HD).

---

## ✨ Fitur Lengkap

1. **Halaman Pelanggan:**
   - Katalog menu interaktif dengan filter kategori (*Seblak, Mie Ayam, Minuman*) dan bingkai foto **4:3 HD Anti-Pecah**.
   - Input catatan tambahan (level pedas, request topping, pisah kuah, dll.) serta pilihan metode pembayaran.
   - Pelacakan status pesanan (*Menunggu Konfirmasi* → *Sedang Dimasak* → *Selesai*).
2. **Halaman Kasir:**
   - **Dashboard Pendapatan** yang dapat difilter **Harian, Bulanan, maupun Tahunan**.
   - **Notifikasi Suara Otomatis** (*Text-to-Speech* Bahasa Indonesia: *"Pesanan masuk diterima"*) saat ada pesanan baru masuk.
   - Kontrol ketersediaan stok menu (*Tersedia* / *Habis*) secara *real-time*.
   - **Cetak Struk Thermal** (58mm / 80mm) langsung dari browser.
3. **Halaman Admin:**
   - Kustomisasi **Nama Usaha, Tagline, Alamat, Nomor Telepon, Logo Usaha**, hingga **Teks Kalimat Suara Notifikasi Kasir**.
   - Pengaturan **Password Kasir** dan **Password Admin**.
   - Manajemen menu (Tambah / Edit / Hapus) dilengkapi **Smart Image Processor (1200×900px HD Center-Crop)** yang otomatis menyesuaikan ukuran bingkai tanpa pecah dan langsung tersimpan ke Google Drive.

---

## 🚀 Langkah 1: Setup Database & Backend (Google Apps Script)

1. Buat **Google Spreadsheet** baru di Google Drive Anda (beri nama misalnya: `Database Seblak & Mie Ayam`).
2. Di dalam Google Spreadsheet, klik menu **Ekstensi (Extensions) → Apps Script**.
3. Hapus seluruh kode bawaan di `Kode.gs` (`Code.gs`), lalu salin dan tempel seluruh isi file **`Code.gs`** dari paket ini.
4. Klik ikon **Simpan (Save)**.
5. Klik tombol **Terapkan (Deploy) → Deployment baru (New deployment)**:
   - Pilih jenis: **Aplikasi web (Web app)**.
   - **Jalankan sebagai (Execute as):** `Saya (Me)`.
   - **Yang memiliki akses (Who has access):** `Siapa saja (Anyone)`.
6. Klik **Terapkan (Deploy)**, berikan izin akses (*Authorize access*), lalu salin **URL Aplikasi Web** yang berakhiran `/exec`.

> **Catatan:** Sheet `Settings`, `Menu`, dan `Orders` beserta menu awal akan dibuat **secara otomatis** saat aplikasi pertama kali diakses!

---

## 🌐 Langkah 2: Deploy Frontend ke GitHub Pages

1. Buka file **`index.html`**, cari baris berikut di bagian `<script>`:
   ```javascript
   const DEFAULT_GAS_WEBAPP_URL = ""; // <-- TEMPEL URL WEB APP APPS SCRIPT ANDA DI SINI
   ```
   Tempelkan URL `/exec` dari Langkah 1 ke dalam tanda kutip tersebut agar setiap pelanggan yang membuka link GitHub langsung terhubung otomatis tanpa perlu konfigurasi manual.
2. Buat repository baru di **GitHub** (misalnya: `order-seblak-mieayam`).
3. Upload file **`index.html`** dan **`README.md`** ke repository tersebut.
4. Masuk ke menu **Settings → Pages** di repository GitHub Anda:
   - Pada bagian **Branch**, pilih `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu ±1 menit hingga muncul link website GitHub Pages Anda (contoh: `https://username.github.io/order-seblak-mieayam/`).

---

## 🔐 Akun Login Bawaan (Default)
- **Password Kasir:** `kasir123`
- **Password Admin:** `admin123`
*(Dapat langsung diubah melalui menu **Admin → Pengaturan Usaha & Sistem**).*