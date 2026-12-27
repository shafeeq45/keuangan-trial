# Keuangan Ku

Aplikasi pencatat pemasukan dan pengeluaran harian berbasis web yang ringan, responsif, dan menyimpan data langsung di browser (`localStorage`).

🔗 **Demo Live:** [https://shafeeq45.github.io/keuangan-trial/](https://shafeeq45.github.io/keuangan-trial/)

## Fitur Utama

- **Catat Transaksi**: Tambah pemasukan dan pengeluaran lengkap dengan kategori, tanggal, dan catatan opsional.
- **Validasi Input**: Nominal wajib berupa angka lebih dari `0`, serta jenis dan kategori wajib diisi.
- **Format Rupiah Otomatis**: Seluruh nominal ditampilkan dalam format Rupiah Indonesia (`Rp`) dengan pemisah ribuan.
- **Ringkasan Saldo Real-time**: Menampilkan **Total Saldo**, **Pemasukan**, dan **Pengeluaran** secara otomatis.
- **Filter Bulan & Kategori**: Saring riwayat transaksi berdasarkan bulan atau kategori tertentu; angka ringkasan ikut menyesuaikan hasil filter.
- **Hapus Transaksi**: Hapus transaksi tertentu dengan dialog konfirmasi agar tidak salah klik.
- **Ekspor CSV**: Unduh transaksi yang sedang tampil ke file `.csv` yang rapi dibuka di Microsoft Excel maupun Google Sheets.
- **Desain Responsif**: Nyaman digunakan di layar HP maupun laptop.

## Tech Stack

- **HTML5**
- **Tailwind CSS (CDN)**
- **Vanilla JavaScript**
- **`localStorage`** untuk penyimpanan data lokal di browser

## Cara Menjalankan Lokal

1. Clone repositori ini:
   ```bash
   git clone https://github.com/shafeeq45/keuangan-trial.git
   ```
2. Masuk ke folder proyek:
   ```bash
   cd keuangan-trial
   ```
3. Buka file `index.html` langsung di browser pilihan Anda (Chrome, Edge, Firefox, dll.). Tidak perlu instalasi atau build tool tambahan.
