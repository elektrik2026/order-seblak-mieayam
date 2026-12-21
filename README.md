# 🔥 Web App Pemesanan & Kasir (POS) Seblak & Mie Ayam (Versi 2)

Aplikasi web Full-Stack berbasis **GitHub Pages (HTML5 + Tailwind CSS + Vanilla JS)** yang terintegrasi penuh dengan **Google Apps Script**, **Google Sheets** (Database), dan **Google Drive** (Penyimpanan Foto Menu & QRIS).

---

## ✨ Pembaruan & Fitur Lengkap

1. **Halaman Pelanggan:**
   - **Input Nomor HP / WhatsApp Pelanggan** saat checkout agar kasir mudah menghubungi pelanggan.
   - **Dropdown Pilihan Nomor Meja / Tipe Pesanan** (*Meja 01 – Meja 10, Bungkus / Take Away, Delivery / Ojol*) yang bisa dikustomisasi dari menu Admin.
   - **Info Pembayaran Otomatis:** Saat pelanggan memilih *QRIS*, *Transfer Bank*, atau *E-Wallet*, otomatis muncul gambar kode **QRIS** (bisa diperbesar) atau kotak **Nomor Rekening / E-Wallet** lengkap dengan tombol **Salin**.
   - Pelacakan status pesanan (*Menunggu Konfirmasi* → *Sedang Dimasak* → *Selesai*).
2. **Halaman Kasir:**
   - Dashboard pendapatan dengan filter **Harian, Bulanan, dan Tahunan**.
   - **Notifikasi Suara Otomatis** (*"Pesanan masuk diterima"*) saat pesanan baru masuk.
   - Tampilan **No. HP Pelanggan** lengkap dengan tombol langsung **Chat WhatsApp** + **Cetak Struk Thermal**.
   - Kontrol stok menu (*Tersedia* / *Habis*).
3. **Halaman Admin:**
   - Input **Nomor Rekening Bank**, **Nomor E-Wallet**, dan **Upload Gambar QRIS** yang otomatis tersimpan ke Google Drive.
   - Pengaturan daftar **Pilihan Nomor Meja**, **Nama Usaha, Logo, Password Kasir/Admin, Teks Suara Notifikasi**, serta manajemen katalog menu **HD Auto-Fit 4:3**.

---

## 🚀 Cara Instalasi / Update

1. **Google Apps Script (`Code.gs`):**
   - Salin seluruh isi **`Code.gs`** ke editor Apps Script di Google Spreadsheet Anda, lalu klik **Terapkan (Deploy) → Kelola deployment → Edit → Versi baru → Terapkan**.
   - *Catatan:* Jika Anda sudah pernah menjalankan versi pertama sebelumnya, hapus sheet `Orders` dan `Settings` lama terlebih dahulu agar struktur kolom baru (`No_HP`, `bank_info`, `ewallet_info`, `qris_image`, `table_options`) dibuat otomatis.
2. **GitHub Pages (`index.html`):**
   - Tempelkan URL Web App `/exec` Anda pada baris `const DEFAULT_GAS_WEBAPP_URL = "";` di file **`index.html`**, lalu upload ke repository GitHub Anda.