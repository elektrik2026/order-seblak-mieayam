# 🔥 Web App Pemesanan & Kasir (POS) Seblak & Mie Ayam (Versi 3)

Aplikasi web Full-Stack berbasis **GitHub Pages (HTML5 + Tailwind CSS + Vanilla JS)** yang terintegrasi penuh dengan **Google Apps Script**, **Google Sheets** (Database), dan **Google Drive** (Penyimpanan Foto Menu & QRIS).

---

## ✨ Perbaikan & Fitur Terbaru (Versi 3)

1. **Tombol Tambah Menu Otomatis Berubah Jadi Angka (Stepper `- 1 +`):**
   - Saat pelanggan menekan **"+ Tambah"** pada kartu menu, tombol tersebut langsung berubah menjadi penghitung **`- 1 +`** beserta badge **Dipilih: 1** sehingga pelanggan tahu persis jumlah yang sudah dipesan.
2. **Catatan Tambahan Per Menu yang Dipilih:**
   - Setiap menu yang ditambahkan ke keranjang otomatis memunculkan kolom **Catatan khusus untuk menu tersebut** (misal: *Seblak Komplit: level 3, tanpa ceker*; *Mie Ayam: tanpa daun bawang*).
3. **Notifikasi Kasir Real-Time & Lebih Cepat (2.5 Detik):**
   - Menggunakan *endpoint* ringan khusus pesanan (`getOrdersOnly`) yang mengecek pesanan baru setiap **2.5 detik** + *BroadcastChannel* instan sehingga suara notifikasi langsung berbunyi tanpa jeda lama.
4. **Perbaikan Akurasi Total Pendapatan & Jumlah Transaksi Dashboard:**
   - Standarisasi format tanggal `yyyy-MM-dd` di backend Google Apps Script maupun frontend agar seluruh pesanan yang masuk langsung terakumulasi secara akurat pada kartu **Total Pendapatan** dan **Jumlah Transaksi** (mendukung filter *Harian, Bulanan, Tahunan, dan Semua*).
5. **Tombol "Konfirmasi Sudah Bayar" di Kasir:**
   - Setiap kartu pesanan di menu Kasir kini dilengkapi tombol **"Konfirmasi Sudah Bayar"** dengan badge status **SUDAH BAYAR / BELUM BAYAR** yang juga muncul di pelacakan status pelanggan dan tercetak di struk.

---

## 🚀 Cara Update Deployment

1. **Google Apps Script (`Code.gs`):**
   - Salin seluruh isi **`Code.gs`** ke editor Apps Script Anda, simpan, lalu klik **Terapkan (Deploy) → Kelola deployment → Edit → Versi baru → Terapkan**.
2. **GitHub Pages (`index.html`):**
   - Masukkan URL Web App `/exec` Anda pada baris `const DEFAULT_GAS_WEBAPP_URL = "";` di file **`index.html`**, lalu unggah ulang ke repository GitHub Anda.