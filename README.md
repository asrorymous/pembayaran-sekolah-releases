# Pembayaran Sekolah

Aplikasi desktop offline untuk pembayaran sekolah & madrasah — siswa, tagihan, pembayaran, keringanan, pengeluaran, dan laporan.

---

## 📋 Fitur

- **Master Data** — Kelas, Siswa, Jenis Tagihan (tingkat & nominal per semester), Kategori Pengeluaran
- **Tagihan** — generate otomatis, keringanan (persen/nominal/gratis), batalkan, ringkasan semester
- **Pembayaran** — alokasi otomatis per semester, manual, kuitansi PDF, void
- **Pengeluaran** — catat, void, kategori
- **Laporan** — Rekap Pemasukan, Tunggakan, Rekap Pengeluaran, Arus Kas, Keringanan (PDF & Excel)
- **Kartu Tagihan per Siswa** — cetak
- **Import / Export Excel** — siswa (import), laporan (export)
- **Kop & TTD fleksibel** — baris identitas tambahan, tanda tangan kiri/kanan, toggle
- **Dashboard** — pemasukan, pengeluaran, saldo, tunggakan, siswa aktif
- **Backup & Restore Database**
- **Sistem Lisensi** — premium (Ed25519)
- **RBAC** — admin & staff

---

## 🖥️ Persyaratan

- **Windows 10/11** (64-bit) 
- **Linux** (AppImage) 

---

## 💾 Instalasi (Windows)

1. Unduh file `Pembayaran-Sekolah-Setup-<versi>.exe` dari halaman rilis.
2. Jalankan installer.
3. Pilih lokasi instalasi (opsional).
4. Ikuti petunjuk hingga selesai.
5. Jalankan aplikasi dari desktop atau menu Start.

**Login default:**
- Username: `admin`
- Password: `admin123`

**Segera ganti password** setelah login pertama.

---

## 🐧 Instalasi (Linux)

1. Unduh file `Pembayaran-Sekolah-<versi>.AppImage`.
2. Beri izin eksekusi:
   ```bash
   chmod +x Pembayaran-Sekolah-<versi>.AppImage

    Jalankan:
    bash

    ./Pembayaran-Sekolah-<versi>.AppImage

🔧 Pengaturan Awal

Setelah login, lakukan langkah berikut sebelum mulai mencatat transaksi:

    Pengaturan → Aplikasi — nama instansi, alamat, kontak, logo

    Pengaturan → Kop & TTD — baris identitas tambahan (NSM, NPSN, Akreditasi, dsb.), tanda tangan kiri & kanan

    Pengaturan → Pembayaran — tahun ajaran, semester, format kuitansi, footer

    Pengaturan → Kelas — buat kelas (X-A, XI-B, dst.)

    Pengaturan → Jenis Tagihan — buat jenis (Daftar Ulang, LKS, PAS, SPP, dll.) — tentukan tingkat & nominal

    Pengaturan → Kategori Pengeluaran — kategori (ATK, Konsumsi, dll.)

    Siswa — tambah manual atau import Excel (premium)

    Generate Tagihan — otomatis saat tambah siswa, atau tombol Generate Massal

🔐 Lisensi Premium

Beberapa fitur memerlukan lisensi:

    Laporan Lengkap (5 laporan)

    Export Excel laporan

    Import Excel siswa

    Void pembayaran

    Backup / Restore Database

    Manajemen Pengguna
