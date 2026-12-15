# PRD — Aplikasi Pembukuan BRILink
> Product Requirements Document (MVP)

## 1. Tujuan & Ringkasan Masalah
Agen BRILink sering mengalami kesulitan mencatat transaksi tunai dan non-tunai secara real-time, menyebabkan ketidaksesuaian saldo kas dengan laporan harian. MVP ini bertujuan menyediakan alat pencatatan manual yang cepat untuk memastikan akurasi buku kas harian. Nilai intinya adalah efisiensi input data dan transparansi posisi keuangan akhir hari.

## 2. Target Pengguna
*   **Pemilik Agen:** Membutuhkan visibilitas total atas arus kas masuk/keluar dan rekonsiliasi harian untuk audit internal.
*   **Kasir/Operator:** Membutuhkan antarmuka input yang sederhana dan validasi ketat untuk meminimalisir kesalahan manusia saat melayani nasabah.

## 3. Fitur Utama

### F1. Autentikasi Dasar
Pengguna dapat masuk ke aplikasi menggunakan kredensial lokal (email/password).
Selesai jika:
- Sistem menolak login dengan kredensial salah atau kosong.
- Sesi pengguna tetap aktif hingga logout manual atau timeout sesi standar.
- Halaman dashboard hanya dapat diakses oleh pengguna yang terautentikasi.

### F2. Input Transaksi Manual
Pengguna dapat mencatat transaksi baru dengan memilih jenis (Setoran/Tarik Tunai), nominal, dan keterangan singkat.
Selesai jika:
- Form input memvalidasi nominal sebagai angka positif > 0.
- Data tersimpan ke database dengan timestamp otomatis saat submit berhasil.
- Error handling menampilkan pesan jelas jika koneksi gagal atau data tidak valid.

### F3. Laporan Harian Otomatis
Pengguna dapat melihat ringkasan total setoran, total tarik tunai, dan saldo akhir berdasarkan tanggal berjalan.
Selesai jika:
- Dashboard menampilkan agregasi data transaksi hari ini secara real-time setelah input.
- Tampilan laporan terpisah antara kategori "Masuk" dan "Keluar".
- Data laporan konsisten dengan jumlah entri transaksi yang tercatat di database.

## 4. Batasan Scope (In-Scope MVP)
*   Single-tenant per agen (satu akun admin mengelola satu cabang).
*   Input transaksi manual tanpa integrasi API bank.
*   Laporan harian berbasis filter tanggal statis (hari ini).
*   Basis data PostgreSQL untuk penyimpanan transaksi dan user.
*   Deploy pada Vercel dengan Next.js App Router.

## 5. Apa yang Tidak Dibuat (Non-Goals)
*   Integrasi langsung dengan sistem core banking BRI atau BRILink Online.
*   Fitur ekspor laporan ke PDF/Excel atau cetak struk fisik.
*   Multi-cabang atau manajemen role kompleks (hanya Owner/Admin).
*   Analisis tren bulanan/tahunan atau grafik visualisasi data.
*   Pembayaran digital atau QRIS generation dalam aplikasi.

## 6. Model Data Konsep
*   **User:** id, email, password_hash, role (owner/cashier), created_at.
*   **Transaction:** id, user_id (FK), type (deposit/withdrawal), amount (decimal), description, transaction_date, created_at.