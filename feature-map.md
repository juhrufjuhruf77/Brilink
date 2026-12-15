# Flow Aplikasi: Aplikasi Pembukuan Brilink

## Diagram Alur Pengguna (Mermaid)

```mermaid
flowchart TD
  %% Nodes
  start(["Login Aplikasi"]):::terminal
  menu["Pilih Menu Transaksi"]
  input["Input Data Manual"]
  validasi{"Data Valid?"}:::decision
  simpan["Simpan Bukuan"]
  laporan["Lihat Laporan Harian"]
  end(["Selesai"]):::terminal

  %% Edges / Relations
  start --> menu
  menu --> input
  input --> validasi
  validasi -->|Tidak| input
  validasi -->|Ya| simpan
  simpan --> laporan
  laporan --> end

  %% Visual Styling
  classDef terminal fill:#2a706b,stroke:#1f5550,color:#ffffff,stroke-width:2px;
  classDef decision fill:#fdecea,stroke:#e0605c,color:#1f2421,stroke-width:2px;
```

## Langkah Alur
1. Login Aplikasi (Mulai)
2. Pilih Menu Transaksi (Langkah)
3. Input Data Manual (Langkah)
4. Data Valid? (Keputusan)
5. Simpan Bukuan (Langkah)
6. Lihat Laporan Harian (Langkah)
7. Selesai (Selesai)
