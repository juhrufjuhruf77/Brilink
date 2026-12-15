# Panduan Arsitektur & Aturan Teknis: Aplikasi Pembukuan Brilink

## Pilihan Teknologi (Tech Stack)
- **Fullstack Framework**: Next.js 15 (App Router)
- **Database**: PostgreSQL
- **Deploy**: Vercel
- **Pola Arsitektur**: fullstack

## Keputusan Spesifikasi & Pertanyaan Terjawab
- **Siapa saja yang pakai aplikasi ini?**: Pemilik & Kasir
- **Apa aksi utama di versi pertama?**: Catat transaksi harian (dipilih AI)
- **Bagaimana cara input data transaksi?**: Input manual

## Konvensi Rekayasa Perangkat Lunak
1. **Keterbacaan**: Utamakan kode yang jelas dan memiliki kepemilikan layer yang tegas.
2. **Keamanan Boundary**: Validasi semua input pengguna di API boundary (server-side).
3. **Konsistensi Gaya**: Ikuti pola penamaan file dan struktur folder yang sudah ada di codebase.
