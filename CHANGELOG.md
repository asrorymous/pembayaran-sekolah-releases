# Changelog

Semua perubahan penting aplikasi ini dicatat di file ini.

Format berdasarkan [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
dan versi mengikuti [Semantic Versioning](https://semver.org/).

## [1.0.2] - 2026-12-31

### Ditambahkan

- Preview sebelum generate tagihan massal
- Fitur preview generate massal dengan daftar siswa aktif, tagihan yang akan dibuat, dan tagihan yang dilewati.

### Diperbaiki

- Parameter `userId` pada identitas baris & kategori pengeluaran
- Selaraskan parameter `userId` untuk add/update identitas dan kategori pengeluaran
- fix bug yang terkait `userId`

### Diubah

- Refactor pengaturan: pisah validasi, pakai transaction, rapikan UI
- Perbaikan konsistensi data saat simpan pengaturan

## [1.0.1] - 2026-12-30

### Diperbaiki

- Label fitur di halaman Lisensi disesuaikan dengan fitur aplikasi sebenarnya:
  - "Transaksi & Barang Dasar" → "Transaksi & Data Dasar"
  - "Cetak Laporan PDF" → "Laporan Lengkap (PDF & Excel)"
  - "Backup Otomatis (Cloud)" → "Backup & Restore Database"
- Daftar fitur premium diperluas: Laporan Lengkap, Export Excel, Import Excel Siswa, Void Pembayaran, Backup & Restore, Manajemen Pengguna

### Diubah

- Normalisasi line ending ke LF untuk konsistensi lintas OS (Windows & Linux)
- Menambahkan `.gitattributes` dan konfigurasi `endOfLine: lf` di Prettier

## [1.0.0] - 2026-12-30

### Ditambahkan

- Rilis pertama aplikasi Pembayaran Sekolah
- Master Data: Kelas, Siswa, Jenis Tagihan, Kategori Pengeluaran
- Tagihan: generate otomatis, keringanan, batalkan, ringkasan semester
- Pembayaran: alokasi otomatis, manual, kuitansi PDF, void
- Pengeluaran: catat, void, kategori
- Laporan: Rekap Pemasukan, Tunggakan, Rekap Pengeluaran, Arus Kas, Keringanan (PDF & Excel)
- Import/Export Excel
- Kop & TTD fleksibel
- Dashboard
- Backup & Restore Database
- Sistem Lisensi Premium (Ed25519)
- RBAC (admin & staff)
- Auto-updater (Windows NSIS & Linux AppImage)
