# Knowledge Base: RTM Power Inspect ↔ Maximo (Versi Bahasa Bayi)

> **Sumber Acuan:** `PLN_SSoT_SI_PD080_RTM_V300_Main_PI_ONLY.xlsx` (Sheet1)  
> **Stream:** P2M | **Aplikasi:** Power Inspect (PI) & New Srintami (NS) | **Tipe:** Surrounding Apps (Tidak langsung nyambung ke SAP) | **Target:** Wave 3

---

## 1. Cerita Singkatnya Gimana Sih? (Analogi Anak Kecil)

Bayangkan ada 4 teman yang kerja bareng buat ngecek dan merawat tiang/gardu listrik (Transmisi):

1. **Power Inspect / PI (Si Petugas Gardu Induk & Pemegang Acuan WO)** — Aplikasi buat petugas ngecek peralatan di **Gardu Induk** (Gedung & Switchyard), sekaligus **jadi acuan utama Work Order (WO)** & perencanaan inspeksi *(diubah: sebelumnya WO dari Maximo, sekarang acuannya di PI)*.
2. **New Srintami / NS (Si Petugas Tiang & Kabel)** — Kembaran PI, buat petugas ngecek **Tower & Span** (kabel antar tiang).
3. **Maximo (Si Buku Besar EAM / Gudang)** — Aplikasi besar korporat yang simpan data aset, catat barang gudang, terima laporan hasil kerja dari PI/NS, dan urus approval.
4. **NPST & ArcGIS (Si Pencatat Buku & Si Tukang Peta)** — **NPST** pegang buku daftar aset, **ArcGIS** pegang peta titik GPS lokasi aset.

**Masalahnya:** Dulu mereka jalan sendiri-sendiri, jadi datanya bisa dobel atau beda.  
**Tujuannya (RTM ini):** Supaya **Power Inspect & New Srintami** bisa **ngobrol (kirim & terima data)** sama **Maximo** (dan ArcGIS), biar cuma ada **1 data yang benar (SSoT / Single Source of Truth)**.

---

## 2. Alur Ngobrolnya (Siapa Kirim Apa ke Siapa)

```mermaid
flowchart LR
    ARC["ArcGIS (Tukang Peta)"] -->|"0753: Kirim titik GPS aset"| PI["Power Inspect & New Srintami (Acuan WO & HP Petugas)"]
    MAX["Maximo Transmisi (EAM / Gudang)"] -->|"1128: Sync Form & PTW (WO acuan di PI)"| PI
    MAX -->|"1130: Kirim Daftar Aset via NPST"| PI
    MAX -.->|"1168: Kirim Daftar Barang Gudang (TBD)"| PI
    MAX -.->|"1167: Kirim Update SES/GI/GR (TBD)"| PI

    PI -->|"0817 & 1166: Kirim Hasil Kerja (Acuan WO PI)"| MAX
    PI -.->|"1169: Kirim Pemakaian Orang/Alat Aktual (TBD)"| MAX
    PI -.->|"1132: Kirim Request Tambah Barang/Alat (TBD)"| MAX

    PI -->|"0922 & 0926: Kunci Lokasi GPS (Geofencing)"| PI
    PI -.->|"1133: Form Input Tambah Barang/Alat (TBD)"| PI
```
*(Garis putus-putus = masih **TBD / Belum jelas aturan bisnisnya**, status dev `NOT`)*

---

## 3. Rapor Angka (Total 13 RTM)

### A. Berdasarkan Tahap Pengerjaan
| Tahap Status | Jumlah | Persen | Artinya (Bahasa Bayi) |
| :--- | :---: | :---: | :--- |
| `01. Drop` | 1 | 7.7% | Dibuang, bukan urusan Transmisi |
| `03. Pre-Design (On Progress)` | 2 | 15.4% | Lagi digambar rencananya (API kirim hasil ke Maximo) |
| `04. Pre-Design (Done)` | 1 | 7.7% | Gambar rencana awal selesai (ambil GPS dari ArcGIS) |
| `06. Design (Done)` | 1 | 7.7% | Desain detail selesai (Geofencing) |
| `07. Development (On Progress)` | 1 | 7.7% | Lagi dicoding sekarang (Geofencing) |
| `15. Wave 3` | 7 | 53.8% | Digeser ke gelombang 3 karena nunggu Maximo |
| **Total RTM** | **13** | **100%** | *(Tahap 02, 05, 08–14 masih 0)* |

### B. Berdasarkan Bisa/Tidaknya Dikerjakan (`STATUS DEV`)
- **`POSIBLE` (7 RTM):** Bisa dikerjakan, solusi teknisnya sudah kebayang.
- **`NOT` (5 RTM):** Belum bisa dikerjakan, karena aturan bisnisnya belum ada (**TBD** internal BPO: RST, TKS, TSJ, OSL).
- **`TAKEOUT` (1 RTM):** Dikeluarkan dari daftar (bukan urusan Power Inspect).

---

## 4. Bedah Semua 13 RTM Pakai Bahasa Bayi

### Kelompok 1: Kunci Lokasi GPS / Geofencing (2 RTM — `POSIBLE`, Sudah Jalan!)
> **Intinya:** Petugas **tidak boleh ngisi form dari rumah atau warung kopi**. HP-nya harus benar-benar ada di lokasi alatnya baru form-nya kebuka.

1. **`RQ.P2M.0922`** — *Status: 07. Development (On Progress)* | *BPR: `P2M-PWO.034` / `P2M_PD.102`*
   - **Maunya apa:** Pasang pagar GPS (geofencing) biar form inspeksi cuma bisa diisi di lokasi aset.
   - **Kesepakatan (13 Nov):** BPO (PLN DIV RST) setuju!
     - **Power Inspect (PI):** dikunci di lokasi **Bay** dalam **Gardu Induk** (Gedung & Switchyard).
     - **New Srintami (NS):** dikunci di lokasi **Tower & Span**.
   - **Yang harus diubah di aplikasi:**
     - Tambah kolom `latitude` & `longitude` di tabel `m_bay`.
     - Ubah validasi GPS saat inspeksi di aplikasi Mobile.
   - **Catatan:** Tetap ikut pola data dari Maximo Transmisi.

2. **`RQ.P2M.0926`** — *Status: 06. Design (Done)* | *BPR: `P2M-PWO.034` (PD kosong di file V300)*
   - **Maunya apa:** **Kembaran persis** dengan `0922` (solusi, kesepakatan, perubahan aplikasi sama persis). Bedanya cuma di daftar Test Case pakai awalan `[UNIT]`.

---

### Kelompok 2: Lapor Hasil Kerja Vendor ke Maximo (2 RTM — `POSIBLE`, Geser Wave 3)
> **Intinya:** Kalau tukang/vendor luar selesai ngecek atau benerin alat pakai HP (PI/NS), hasilnya dikirim otomatis ke Bos (Maximo).

3. **`RQ.P2M.0817`** — *Status: 03. Pre-Design (On Progress)* | *Topic: Mengelola Perencanaan...* | *BPR: `P2M-PWO.011` / `P2M_PD.068`*
   - **Maunya apa:** Buat jalur kirim data (**API Outbound**) dari PI/NS ke Maximo buat ngirim hasil pekerjaan Work Order (WO) vendor eksternal.
   - **Data yang dikirim lewat API:**
     - `Formulir`, `Asset`, `Parameter`, `Uraian`, `Value`, `Satuan`, `Latitude`, `Longitude`.
   - **Catatan:** Terintegrasi Maximo Transmisi → dikonfirmasi geser ke **Wave 3** (26 Nov).

4. **`RQ.P2M.1166`** — *Status: 03. Pre-Design (On Progress)* | *Topic: Melaksanakan Inspeksi...* | *BPR: `P2M-PWO.011` / `P2M_PD.068`*
   - **Maunya apa:** **Kembaran persis** dengan `0817` (API & 8 field yang dikirim sama persis, sudah dikonfirmasi kembar sejak 12 Nov).

---

### Kelompok 3: Terima Template Form, PTW & Daftar Aset dari Maximo (2 RTM — `POSIBLE`, Geser Wave 3)
> **Intinya:** **Acuan Work Order (WO) diubah ke Power Inspect (PI)** (bukan lagi WO dari Maximo yang jadi acuan). Maximo tetap kirim template form/PTW dan daftar asetnya ke PI/NS, lalu PI/NS yang jadi acuan perencanaan & pelaksanaan WO sebelum hasilnya dikirim balik ke Maximo. **Dua RTM ini WRICEF-nya digabung** biar nggak kerja dua kali.

5. **`RQ.P2M.1128`** — *Status: 15. Wave 3* | *WRICEF digabung dengan `1130`*
   - **Perubahan Acuan WO:** Di Excel awal tertulis terima *form inspeksi, PTW, dan WO* dari Maximo, **diubah menjadi: WO acuannya di Power Inspect (PI)**.
   - **Yang tetap disiapkan di PI:** Penyesuaian 11 tabel master biar cocok sama format form dari Maximo:
     - `Master Satuan`, `Master Pilihan`, `Master Versi`, `Master Level`, `Master Periode`, `Master Skala Kondisi`, `Master Group Formulir`, `Master Sub System`, `Master Uraian`, `Master Parameter`, `Master Formulir`.
   - **Alur kerja:** Perencanaan & **WO mengacu di Power Inspect / New Srintami** → inspeksi dilakukan di PI/NS → hasilnya dikirim ke Maximo.

6. **`RQ.P2M.1130`** — *Status: 15. Wave 3* | *WRICEF digabung dengan `1128`*
   - **Maunya apa:** Jalur terima **Master Data Aset & Peralatan** dari Maximo.
   - **Solusi teknis:**
     - Buat service API integrasi antara **NPST ↔ Maximo**.
     - Buat mekanisme sinkronisasi antara **NPST ↔ Power Inspect**.
   - **Catatan WRICEF:** Master data aset disinkronkan lewat NPST ke PI (di catatan lama disebut ikut pengiriman WO Maximo, namun karena **acuan WO sekarang di PI**, sinkronisasi aset menyesuaikan acuan WO di PI).

---

### Kelompok 4: Urusan Gudang, Material, Tools & Laporan Aktual (5 RTM — `NOT` / Masih TBD, Geser Wave 3)
> **Intinya:** Semua urusan keluar-masuk barang gudang, ganti onderdil, dan minta tambahan alat di lapangan. **Semuanya belum bisa dicoding (`STATUS DEV: NOT`)** karena di dunia nyatanya proses bisnisnya belum ada/belum disepakati oleh tim BPO (RST, TKS, TSJ, OSL).

7. **`RQ.P2M.1168`** — *Inbound: Terima Daftar Barang/Tools dari Gudang Maximo*
   - **Maunya apa:** PI/NS dikasih tahu sama Maximo barang/alat apa saja yang sudah diambil dari gudang (pindah dari `Sloc Gudang` ke `Sloc Pekerjaan`).
   - **Yang masih bikin bingung (12 Nov):** Gimana kalau barang gantinya bukan dari Gudang UPT? Plus level gudang di SAP dan Maximo beda.

8. **`RQ.P2M.1169`** — *Outbound: Kirim Laporan Pemakaian Orang/Barang/Alat Aktual ke Maximo*
   - **Maunya apa:** Setelah kerja, PI/NS lapor balik ke Maximo: *"Tadi beneran kepakai orang siapa, jasa apa, barang apa, dan alat apa."*
   - **Rencana form di PI (khusus tindak lanjut "Penggantian"):**
     - Pilih Tipe: `Jasa` / `Worker` / `Material` / `Tools` (bisa pilih banyak / multi-choice)
     - `Kode Material` / `Petugas (Group Role)` / `Kode Jasa` / `Kode Tools`
     - `Nomor Service Request` (opsional)
   - **Keputusan Desain Master Penunjang (untuk `1169`, `1132`, `1133`):**
     - **Master Tipe Sumber Daya**: `id` (PK), `nama`, `kode_maximo` (kode Maximo/SAP), `keterangan`, `status`.
     - **Master Sumber Daya**: `id` (PK), `id_tipe` (FK → Master Tipe Sumber Daya), `nama`, `kode_sumber_daya` (kode Maximo/SAP; `UNIQUE(id_tipe, kode_sumber_daya)`), `id_satuan` (FK → Master Satuan, nullable), `keterangan`, `status`.

9. **`RQ.P2M.1167`** — *Inbound: Terima Update Status Barang & Jasa dari Maximo*
   - **Maunya apa:** Maximo ngabarin balik ke PI/NS kalau jasa sudah diterima (`SES`), barang sudah dipakai (`GI`), barang sisa/rusak dibalikin (`Transfer Posting`), atau barang bekas bongkaran sudah masuk gudang (`GR eks-bongkar`).
   - **Tambahan (12 Nov):** Fitur CBM di PI perlu disesuaikan supaya bisa inspeksi **aset bekas bongkaran (ex-bongkar)**.

10. **`RQ.P2M.1132`** — *Outbound: Minta Tambahan Barang/Alat ke Maximo*
    - **Maunya apa:** Kalau di lapangan ternyata kurang baut/kabel/alat, PI/NS bisa kirim permintaan tambahan ke Maximo buat di-review dan disetujui (approval).
    - **Isian form:** Sama persis dengan `1169` (Tipe Jasa/Worker/Material/Tools multi-choice + No SR opsional).

11. **`RQ.P2M.1133`** — *Enhancement UI: Layar Input Tambahan Barang/Alat di PI & NS*
    - **Maunya apa:** Bikin layar/tombol di aplikasi PI & NS supaya petugas bisa ngetik kebutuhan tambahan material/tools saat kerja (ini pasangannya `1132` yang bagian kirim datanya).
    - **Isian form:** Sama persis dengan `1169` & `1132`.

---

### Kelompok 5: Ambil Titik Peta dari ArcGIS (1 RTM — `POSIBLE`, Geser Wave 3)
> **Intinya:** Ambil koordinat peta aset biar petugas tahu urutan kerja dan rute jalan paling cepat.

12. **`RQ.P2M.0753`** — *Status: 04. Pre-Design (Done)* | *Dependensi: Arc-GIS & Maximo Transmisi* | *BPR: `P2M-PPI.005` / `P2M_PD.055`*
    - **Maunya apa:** Ambil data titik lokasi (`Latitude` & `Longitude`) dari **ArcGIS** untuk disimpan ke tabel `t_asset_register` di PI/NS.
    - **Yang harus dikerjakan:**
      - Tambah kolom `Latitude` & `Longitude` di `t_asset_register`.
      - Buat API `GET` ke ArcGIS + koordinasi akses data dengan tim ArcGIS.
    - **Catatan (25–26 Nov):** Sempat bingung apakah ambil dari ArcGIS atau lewat Maximo, akhirnya dikonfirmasi ikut integrasi Maximo Transmisi dan geser **Wave 3**.

---

### Kelompok 6: Yang Dibuang / Tidak Jadi (1 RTM — `TAKEOUT` / `DROP`)

13. **`RQ.P2M.0600`** — *Status: 01. Drop* | *BPR: `P2M-MDA.033` / `P2M_PD.033`*
    - **Kenapa dibuang:** Ini urusan aset **20 kV sampai kWh meter rumah warga** — itu wilayah **Distribusi** (AP2T, APKT, PLN Mobile), **bukan Transmisi** (Gardu Induk/Tower). Sepakat di-**DROP** dari Power Inspect sejak 13 Nov.

---

## 5. Catatan Penting ("Drama" & Fakta Lapangan)

1. **Perubahan Acuan WO (Maximo → Power Inspect):**
   - **WO yang sebelumnya mengacu dari Maximo diubah menjadi mengacu di Power Inspect (PI).**
   - Artinya perencanaan dan eksekusi WO berpusat di PI/NS, sementara Maximo berperan menerima hasil kerja/aktual dan menyuplai sinkronisasi master form/aset/gudang.
2. **Kenapa 7 RTM (`1168, 1169, 1167, 1128, 1130, 1132, 1133`) Geser ke Wave 3?**
   - Desain awal Maximo berubah karena **Maximo ternyata sudah punya fitur inspeksi sendiri**.
   - Jadi porsi kerja Power Inspect diperkecil (fokus ke yang memang dibutuhkan), isi *Solution Details* 7 RTM ini perlu disesuaikan, dan butuh **Berita Acara (BA) Kesepakatan** karena mengubah desain BPR awal.
3. **RTM Kembar & Gabungan (Jangan Kerja 2 Kali!):**
   - `0922` ≈ `0926` (Geofencing GPS — solusi sama).
   - `0817` ≈ `1166` (API Outbound hasil WO ke Maximo — solusi sama).
   - `1128` + `1130` (WRICEF digabung — sync form/PTW & data aset, acuan WO di PI).
   - `1132` + `1133` + `1169` (Satu paket urusan form input & kirim material/tools/resource aktual).
4. **Kolom yang Masih Kosong di Excel Sumber:**
   - `Test Scenario ID`, `Test Scenario Description`, `Required for Go Live Wave 1?`, dan `Workaround/Interim Solution` belum ada isinya sama sekali di semua baris.

---

## 6. Kamus Istilah Bahasa Bayi

| Istilah di Excel | Artinya Pakai Bahasa Bayi |
| :--- | :--- |
| **SSoT** | *Single Source of Truth* — Satu buku catatan utama yang paling benar biar data nggak beda-beda. |
| **Inbound** | Data **masuk** ke Power Inspect (dikirim dari Maximo / ArcGIS). |
| **Outbound** | Data **keluar** dari Power Inspect (dikirim ke Maximo). |
| **Geofencing** | Pagar gaib pakai GPS; form cuma bisa dibuka kalau petugas benar-benar ada di lokasi. |
| **WO (Work Order)** | Surat perintah tugas kerja; **acuannya diubah ke Power Inspect (PI)** (bukan dari Maximo lagi). |
| **PTW (Permit to Work)** | Surat izin kerja aman (wajib sebelum pegang peralatan listrik). |
| **Sloc** | *Storage Location* — Nama rak/lokasi penyimpanan barang (Gudang vs Lokasi Kerja). |
| **SES / GI / GR** | **SES**: Bukti jasa vendor sudah diterima; **GI**: Bukti barang keluar dipakai; **GR**: Bukti barang masuk gudang (termasuk barang bekas bongkaran). |
| **WRICEF** | Kode paket kerja pembuatan fitur/integrasi (di sini paket `007` dan `008` digabung). |
| **TBD** | *To Be Determined* — Belum diputuskan, masih harus rapat dulu. |
| **BPO** | Pemilik proses bisnis di PLN (divisi RST, TKS, TSJ, OSL) yang kasih persetujuan. |
