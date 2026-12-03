# System Design Document (SDD)
## Modul Master Sumber Daya, Tindak Lanjut Inspeksi, dan Integrasi Maximo — Aplikasi Power Inspect

> **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`, `RQ.P2M.1168`, `RQ.P2M.1167`  
> **Acuan Work Order (WO):** Power Inspect (PI)  
> **Aplikasi Terintegrasi:** Power Inspect ↔ Maximo Transmisi

---

# 1. Pembuatan Master Tipe Sumber Daya

Pada menu ini, pengguna mengelola data master tipe sumber daya yang bersifat dinamis (seperti Jasa, Worker, Material, dan Tools) sebagai referensi pengelompokan kebutuhan pada proses Tindak Lanjut Inspeksi serta integrasi dengan aplikasi Maximo.

## Data Master Tipe Sumber Daya
Menu ini digunakan untuk proses penambahan data, perubahan data, dan pengaturan status aktif atau nonaktif pada Master Tipe Sumber Daya.

### Penambahan Master Tipe Sumber Daya
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`
- **User Story:**
  Sebagai Admin pada aplikasi Power Inspect, saya ingin menambahkan data Master Tipe Sumber Daya agar pengelompokan tipe sumber daya pada proses Tindak Lanjut bersifat dinamis dan sesuai dengan kode integrasi Maximo/SAP.
- **Actor:**
  Admin Aplikasi / Admin Master Data (Power Inspect)
- **Preconditions:**
  - Pengguna sudah terdaftar pada aplikasi Power Inspect.
  - Pengguna sudah masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Create* pada menu Master Tipe Sumber Daya.
- **Basic Flow:**
  1. Klik menu induk **Master Data**.
  2. Klik menu **Master Tipe Sumber Daya**.
  3. Sistem menampilkan halaman utama daftar Master Tipe Sumber Daya.
  4. Klik tombol **Tambah Data**, lalu sistem menampilkan formulir penambahan Master Tipe Sumber Daya.
  5. Masukkan **Nama Tipe Sumber Daya** (contoh: Jasa, Worker, Material, Tools).
  6. Masukkan **Kode (Maximo/SAP)** sesuai referensi integrasi Maximo.
  7. Masukkan **Keterangan** (bersifat opsional).
  8. Pilih **Status** (Aktif atau Nonaktif; nilai bawaan: Aktif).
  9. Klik tombol **Simpan** untuk menyimpan data.
- **Post Conditions:**
  - Data Master Tipe Sumber Daya tersimpan pada basis data Power Inspect.
  - Data Master Tipe Sumber Daya yang berstatus Aktif tampil pada daftar pilihan menu Master Item Sumber Daya dan formulir Tindak Lanjut Inspeksi.
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses *Create* pada menu Master Tipe Sumber Daya.
  - Kolom **Nama Tipe Sumber Daya**, **Kode (Maximo/SAP)**, dan **Status** wajib diisi.
  - Kolom **Kode (Maximo/SAP)** harus bersifat unik (tidak boleh ganda).
- **Acceptance Criteria:**
  - Pengguna dapat menambahkan data Master Tipe Sumber Daya baru.
  - Sistem menolak penyimpanan apabila Kode (Maximo/SAP) sudah terdaftar sebelumnya.
- **Mockup Screen:**
  Terlampir

### Perubahan Data Master Tipe Sumber Daya
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`
- **User Story:**
  Sebagai Admin pada aplikasi Power Inspect, saya ingin memperbarui data Master Tipe Sumber Daya yang sudah ada apabila terdapat penyesuaian nama, kode Maximo/SAP, keterangan, atau status keaktifannya.
- **Actor:**
  Admin Aplikasi / Admin Master Data (Power Inspect)
- **Preconditions:**
  - Pengguna sudah terdaftar pada aplikasi Power Inspect.
  - Pengguna sudah masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Update* pada menu Master Tipe Sumber Daya.
  - Sudah tersedia data Master Tipe Sumber Daya pada sistem.
- **Basic Flow:**
  1. Klik menu induk **Master Data**.
  2. Klik menu **Master Tipe Sumber Daya**.
  3. Sistem menampilkan halaman utama daftar Master Tipe Sumber Daya.
  4. Klik aksi **Edit** pada salah satu baris data Master Tipe Sumber Daya, lalu sistem menampilkan formulir ubah data.
  5. Perbarui **Nama Tipe Sumber Daya**, **Kode (Maximo/SAP)**, **Keterangan**, atau **Status** (Aktif atau Nonaktif).
  6. Klik tombol **Simpan** untuk menyimpan perubahan data.
- **Post Conditions:**
  - Data Master Tipe Sumber Daya diperbarui sesuai isian pengguna.
  - Apabila Status diubah menjadi Nonaktif, tipe tersebut tidak lagi muncul pada pilihan penambahan data baru, namun data historis transaksi tetap terjaga.
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses *Update* pada menu Master Tipe Sumber Daya.
  - Kolom **Nama Tipe Sumber Daya**, **Kode (Maximo/SAP)**, dan **Status** wajib diisi.
  - Kolom **Kode (Maximo/SAP)** harus tetap unik terhadap data lainnya.
- **Acceptance Criteria:**
  - Pengguna dapat memperbarui data Master Tipe Sumber Daya.
  - Perubahan status menjadi Nonaktif tidak menghapus atau merusak data Tindak Lanjut historis.
- **Mockup Screen:**
  Terlampir

---

# 2. Pembuatan Master Item Sumber Daya

Pada menu ini, pengguna mengelola data rincian item sumber daya (Kode Material, Kode Jasa, Kode Tools, serta Group Role/Worker) yang terhubung dengan Master Tipe Sumber Daya dan Master Satuan.

## Data Master Item Sumber Daya
Menu ini digunakan untuk proses penambahan dan penyesuaian data rincian item sumber daya.

### Penambahan Master Item Sumber Daya
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`
- **User Story:**
  Sebagai Admin pada aplikasi Power Inspect, saya ingin menambahkan data rincian Master Item Sumber Daya berdasarkan Tipe Sumber Daya agar petugas dapat memilih kode material, jasa, peralatan kerja (*tools*), atau pekerja (*worker*) secara terstandar pada proses Tindak Lanjut Inspeksi.
- **Actor:**
  Admin Aplikasi / Admin Master Data (Power Inspect)
- **Preconditions:**
  - Pengguna sudah terdaftar pada aplikasi Power Inspect.
  - Pengguna sudah masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Create* pada menu Master Item Sumber Daya.
  - Sudah tersedia data Master Tipe Sumber Daya yang berstatus Aktif.
  - Sudah tersedia data Master Satuan (bersifat opsional sesuai tipe).
- **Basic Flow:**
  1. Klik menu induk **Master Data**.
  2. Klik menu **Master Item Sumber Daya**.
  3. Sistem menampilkan halaman utama daftar Master Item Sumber Daya yang dilengkapi penyaringan berdasarkan Tipe Sumber Daya dan Status.
  4. Klik tombol **Tambah Data**, lalu sistem menampilkan formulir penambahan Master Item Sumber Daya.
  5. Pilih **Tipe Sumber Daya** (`ID_TIPE` dari Master Tipe Sumber Daya).
  6. Masukkan **Nama Sumber Daya**.
  7. Masukkan **Kode Sumber Daya** (`Kode_sumber_daya` sesuai kode Maximo/SAP).
  8. Pilih **Satuan** (`ID_SATUAN` dari Master Satuan — bersifat opsional atau boleh kosong, misalnya tidak wajib untuk tipe Worker).
  9. Masukkan **Keterangan** (bersifat opsional).
  10. Pilih **Status** (Aktif atau Nonaktif; nilai bawaan: Aktif).
  11. Klik tombol **Simpan** untuk menyimpan data.
- **Post Conditions:**
  - Data Master Item Sumber Daya tersimpan dan berelasi dengan Master Tipe Sumber Daya serta Master Satuan.
  - Item sumber daya yang berstatus Aktif tersedia untuk dipilih secara ganda (*multi-select*) pada formulir Tindak Lanjut Inspeksi sesuai Tipe Sumber Daya yang dipilih.
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses *Create* pada menu Master Item Sumber Daya.
  - Kolom `ID_TIPE`, **Nama Sumber Daya**, `Kode_sumber_daya`, dan **Status** wajib diisi.
  - Kolom `ID_SATUAN` bersifat opsional (*nullable*) dan merujuk pada Master Satuan.
  - Kombinasi (`ID_TIPE`, `Kode_sumber_daya`) harus bersifat unik (tidak boleh terdapat kode sumber daya ganda pada tipe yang sama).
- **Acceptance Criteria:**
  - Pengguna dapat menambahkan data Master Item Sumber Daya.
  - Sistem menolak penyimpanan apabila kombinasi Tipe Sumber Daya dan Kode Sumber Daya sudah terdaftar.
- **Mockup Screen:**
  Terlampir

### Perubahan Data Master Item Sumber Daya
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`
- **User Story:**
  Sebagai Admin pada aplikasi Power Inspect, saya ingin memperbarui data Master Item Sumber Daya apabila terdapat perubahan nama, kode Maximo/SAP, satuan, keterangan, atau status keaktifan item.
- **Actor:**
  Admin Aplikasi / Admin Master Data (Power Inspect)
- **Preconditions:**
  - Pengguna sudah terdaftar pada aplikasi Power Inspect.
  - Pengguna sudah masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Update* pada menu Master Item Sumber Daya.
  - Sudah tersedia data Master Item Sumber Daya pada sistem.
- **Basic Flow:**
  1. Klik menu induk **Master Data**.
  2. Klik menu **Master Item Sumber Daya**.
  3. Sistem menampilkan halaman utama daftar Master Item Sumber Daya.
  4. Klik aksi **Edit** pada salah satu baris data, lalu sistem menampilkan formulir ubah data.
  5. Perbarui **Tipe Sumber Daya**, **Nama Sumber Daya**, **Kode Sumber Daya**, **Satuan**, **Keterangan**, atau **Status**.
  6. Klik tombol **Simpan** untuk menyimpan perubahan data.
- **Post Conditions:**
  - Data Master Item Sumber Daya diperbarui sesuai isian pengguna.
  - Apabila Status diubah menjadi Nonaktif, item tidak lagi muncul pada daftar pilihan transaksi baru, namun data transaksi historis tetap tampil secara utuh.
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses *Update* pada menu Master Item Sumber Daya.
  - Kombinasi (`ID_TIPE`, `Kode_sumber_daya`) harus tetap unik terhadap data lainnya.
- **Acceptance Criteria:**
  - Pengguna dapat memperbarui data Master Item Sumber Daya.
  - Data transaksi Tindak Lanjut sebelumnya tetap menyimpan referensi item secara akurat.
- **Mockup Screen:**
  Terlampir

---

# 3. Inbound / Outbound Maximo (Apache Kafka Streaming)

Pada bagian ini dijelaskan proses integrasi pertukaran data antar-backend (*backend-to-backend*) antara aplikasi Power Inspect (sebagai pemegang acuan *Work Order* inspeksi dan tindak lanjut) dengan aplikasi Maximo Transmisi menggunakan **Apache Kafka** sebagai sarana komunikasi berbasis **streaming data (*event-driven streaming*)**.

### Arsitektur Komunikasi Kafka
- **Message Broker:** Apache Kafka Cluster sebagai *backbone* komunikasi asinkron *real-time* antara Power Inspect dan Maximo.
- **Message Key & Ordering:** Setiap *event* menggunakan `nomor_wo_pi` sebagai *partition key* untuk menjamin urutan pemrosesan per *Work Order*.
- **Idempotency & Reliability:** Setiap pesan menyertakan `event_id` (UUID) dan `timestamp` (ISO-8601) agar *consumer* bersifat *idempotent* (mencegah duplikasi saat *retry* atau *rebalance*), dilengkapi *Dead Letter Topic* (DLT) untuk penanganan pesan gagal.

## Integrasi Outbound (Power Inspect → Kafka → Maximo)
Proses *streaming* pengiriman data transaksi tindak lanjut dan kebutuhan sumber daya dari Power Inspect (Producer) melalui topik Kafka ke Maximo (Consumer).

### Outbound Sumber Daya Aktual Tindak Lanjut ke Maximo (`RQ.P2M.1169`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`
  - **Mekanisme:** Event Streaming via Apache Kafka (Producer: Power Inspect, Consumer: Maximo)
  - **Topik Kafka:** `pi.tindak-lanjut.sumber-daya.outbound` (status balikan via `maximo.tindak-lanjut.ack.inbound`)
- **User Story:**
  Sebagai pengguna pada aplikasi Power Inspect, saya ingin mengirimkan data pemakaian sumber daya aktual (Jasa + Vendor `m_vendor`, Worker, Material, dan Tools) dari hasil Tindak Lanjut Inspeksi ke Maximo secara *streaming* agar realisasi pekerjaan tercatat secara *near real-time* dan terintegrasi.
- **Actor:**
  Sistem / Kafka Producer Service Power Inspect (dipicu otomatis saat *submit* Tindak Lanjut atau saat *retry* manual)
- **Preconditions:**
  - Data Tindak Lanjut Inspeksi beserta rincian sumber daya sudah tersimpan pada Power Inspect dengan mengacu pada *Work Order* (WO) Power Inspect.
  - Data Master Tipe Sumber Daya, Master Item Sumber Daya, dan Master Vendor (`m_vendor` untuk tipe Jasa) sudah memiliki kode referensi yang valid.
  - Koneksi ke Apache Kafka Broker dan topik *outbound* tersedia serta aktif.
- **Basic Flow:**
  1. Proses integrasi dilakukan secara *event-driven streaming* melalui **Apache Kafka** dari Power Inspect ke Maximo.
  2. Pengiriman dipicu saat pengguna menekan tombol **Submit** pada Tindak Lanjut Inspeksi (atau melalui mekanisme *retry* apabila pengiriman sebelumnya gagal).
  3. Kafka Producer pada Power Inspect mempublikasikan *event* JSON ke topik `pi.tindak-lanjut.sumber-daya.outbound` dengan *partition key* `nomor_wo_pi`, berisi: `event_id`, Referensi WO Power Inspect, Klasifikasi Tindak Lanjut (`Inspeksi` / `Perbaikan` / `Pergantian`), Data Aset/Lokasi, serta Daftar Sumber Daya terpilih (`kode_maximo` tipe, `kode_sumber_daya`, `qty`, satuan, dan `id_vendor`/`kode_vendor` dari `m_vendor` khusus tipe Jasa).
  4. Kafka Consumer pada sisi Maximo membaca *stream* pesan secara *real-time*, memvalidasi dan menyimpan data sumber daya aktual, lalu mempublikasikan *event* status pemrosesan (*acknowledgement*) ke topik balikan.
  5. Power Inspect mengonsumsi *event* status tersebut, mencatat log *streaming*, dan memperbarui status sinkronisasi transaksi menjadi `SENT` atau `FAILED` (atau masuk ke *Dead Letter Topic* jika gagal berulang).
- **Post Conditions:**
  - *Event* sumber daya aktual tindak lanjut berhasil diproses dari *stream* Kafka dan tersimpan pada aplikasi Maximo.
  - Status sinkronisasi pada transaksi Tindak Lanjut Power Inspect diperbarui menjadi `SENT` (atau `FAILED` disertai pesan kesalahan apabila gagal).
- **Validation Rule:**
  - Muatan *event* (*payload*) wajib menyertakan `event_id`, referensi WO Power Inspect, dan minimal 1 item sumber daya dengan kode Maximo yang valid (wajib untuk Klasifikasi `Pergantian`).
  - Apabila broker Kafka tidak dapat dijangkau atau *consumer* Maximo mengembalikan kegagalan, status tercatat sebagai `FAILED` dan pesan dapat dipublikasikan ulang (*retry*) secara *idempotent* tanpa menimbulkan duplikasi data di Maximo.
- **Acceptance Criteria:**
  - *Event* sumber daya aktual berhasil dipublikasikan ke topik Kafka, dikonsumsi oleh Maximo, dan tersimpan dengan akurat.
  - Catatan *event* (`event_id`, *topic*, *partition*, *offset*, *payload*, dan status konsumsi) tersimpan pada Power Inspect untuk kebutuhan audit dan penelusuran kendala.
- **Mockup Screen:**
  Terlampir

### Outbound Permintaan Tambahan Material / Tools ke Maximo (`RQ.P2M.1132`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1132`
  - **Mekanisme:** Event Streaming via Apache Kafka (Producer: Power Inspect, Consumer: Maximo)
  - **Topik Kafka:** `pi.tindak-lanjut.tambahan.outbound`
- **User Story:**
  Sebagai pengguna pada aplikasi Power Inspect, saya ingin mengirimkan permintaan kebutuhan tambahan material atau peralatan kerja (*tools*) saat pelaksanaan pekerjaan ke Maximo melalui *streaming* Kafka untuk dilakukan peninjauan (*review*) dan persetujuan (*approval*).
- **Actor:**
  Sistem / Kafka Producer Service Power Inspect (dipicu otomatis saat pengiriman pengajuan tambahan Material/Tools)
- **Preconditions:**
  - Data kebutuhan tambahan material/tools pada Tindak Lanjut sudah tersimpan pada Power Inspect.
  - Koneksi ke Apache Kafka Broker dan topik *outbound* tersedia.
- **Basic Flow:**
  1. Proses integrasi dilakukan secara *backend-to-backend* melalui **Apache Kafka** dari Power Inspect ke Maximo.
  2. Pengiriman dipicu saat petugas mengirimkan pengajuan kebutuhan tambahan material/tools pada menu Tindak Lanjut.
  3. Kafka Producer pada Power Inspect mempublikasikan *event* JSON ke topik `pi.tindak-lanjut.tambahan.outbound` berisi: `event_id`, Referensi WO Power Inspect, Daftar tambahan Sumber Daya (`kode_maximo` tipe, `kode_sumber_daya`, `qty`, satuan, dan alasan kebutuhan).
  4. Maximo mengonsumsi *event* dari topik Kafka untuk masuk ke alur peninjauan dan persetujuan di sisi Maximo, lalu mempublikasikan nomor referensi beserta status penerimaan melalui topik balikan.
  5. Power Inspect memperbarui status sinkronisasi dan status pengajuan tambahan berdasarkan *stream* balikan tersebut.
- **Post Conditions:**
  - Permintaan tambahan material/tools masuk ke antrean peninjauan dan persetujuan di Maximo.
  - Status sinkronisasi dan nomor referensi tiket dari Maximo tersimpan pada Power Inspect.
- **Validation Rule:**
  - Minimal terdapat 1 item tambahan dengan jumlah (`qty`) lebih besar dari 0 dan kode Maximo yang valid.
  - Pengiriman ulang (*retry*) menggunakan `event_id` yang sama tidak boleh menghasilkan pengajuan ganda pada Maximo.
- **Acceptance Criteria:**
  - Permintaan tambahan material/tools berhasil diterima oleh Maximo melalui Kafka dan statusnya tercatat pada Power Inspect.
- **Mockup Screen:**
  Terlampir

## Integrasi Inbound (Maximo → Kafka → Power Inspect)
Proses *streaming* penerimaan pembaruan data material/tools gudang dan status aktual pekerjaan dari Maximo (Producer) melalui topik Kafka ke Power Inspect (Consumer).

### Inbound Data Material / Tools Gudang dari Maximo (`RQ.P2M.1168`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1168`
  - **Mekanisme:** Event Streaming via Apache Kafka (Producer: Maximo, Consumer: Power Inspect)
  - **Topik Kafka:** `maximo.material.transfer-posting.inbound`
- **User Story:**
  Sebagai pengguna pada aplikasi Power Inspect, saya ingin menerima *stream* data material atau peralatan kerja (*tools*) yang diambil dari gudang berdasarkan transaksi *transfer posting* dari *Sloc* Gudang ke *Sloc* Pekerjaan di Maximo agar petugas mengetahui daftar barang yang tersedia untuk pelaksanaan tindak lanjut secara *near real-time*.
- **Actor:**
  Sistem / Kafka Consumer Service Power Inspect
- **Preconditions:**
  - Sudah tersedia data referensi WO Power Inspect dan Master Item Sumber Daya.
  - Koneksi ke Apache Kafka Broker dan topik *inbound* tersedia.
- **Basic Flow:**
  1. Proses integrasi dilakukan secara *event-driven streaming* melalui **Apache Kafka** dari Maximo ke Power Inspect.
  2. Saat terjadi transaksi *transfer posting* dari *Sloc* Gudang ke *Sloc* Pekerjaan di Maximo, Kafka Producer Maximo mempublikasikan *event* ke topik `maximo.material.transfer-posting.inbound` berisi: `event_id`, Referensi WO, Kode Material/Tools, Jumlah (`Qty`), Satuan, Asal Gudang (*Sloc*), dan Tanggal Posting.
  3. Kafka Consumer Power Inspect membaca *event* secara berkelanjutan (*continuous stream*), lalu memvalidasi kesesuaian Kode Material/Tools dengan Master Item Sumber Daya serta referensi WO terkait.
  4. Power Inspect menyimpan data penerimaan material/tools, melakukan *commit offset* Kafka, dan menampilkannya pada rincian Tindak Lanjut Inspeksi.
- **Post Conditions:**
  - Data material/tools yang diambil dari gudang tersimpan dan tampil pada Power Inspect.
  - Log konsumsi *event* Kafka (*topic*, *partition*, *offset*, `event_id`) tercatat pada sistem.
- **Validation Rule:**
  - Referensi WO dan kode item harus valid sesuai pemetaan (*mapping*) Maximo; jika tidak valid, pesan diarahkan ke *Dead Letter Topic* (DLT) untuk penelusuran.
  - Penyesuaian tingkat gudang (*Sloc*) mengikuti kesepakatan BPO antara SAP dan Maximo *(catatan: rincian akhir proses bisnis mengikuti keputusan BPO/STI Wave 3)*.
- **Acceptance Criteria:**
  - Data material/tools dari transaksi *transfer posting* Maximo berhasil dikonsumsi dari Kafka dan dapat dilihat pada Power Inspect.
- **Mockup Screen:**
  Terlampir

### Inbound Pembaruan Data Aktual Pekerjaan (SES / GI / Transfer Posting / GR Eks-Bongkar) dari Maximo (`RQ.P2M.1167`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1167`
  - **Mekanisme:** Event Streaming via Apache Kafka (Producer: Maximo, Consumer: Power Inspect)
  - **Topik Kafka:** `maximo.wo.aktual-pekerjaan.inbound`
- **User Story:**
  Sebagai pengguna pada aplikasi Power Inspect, saya ingin menerima *stream* pembaruan status aktual pekerjaan dari Maximo (berdasarkan SES penerimaan jasa, GI pemakaian material, *transfer posting* barang berlebih/rusak, atau GR barang eks-bongkar) agar status tindak lanjut dan data inspeksi CBM aset eks-bongkar selalu sinkron secara *near real-time*.
- **Actor:**
  Sistem / Kafka Consumer Service Power Inspect
- **Preconditions:**
  - Data Tindak Lanjut / WO sudah terdaftar pada Power Inspect.
  - Koneksi ke Apache Kafka Broker dan topik *inbound* tersedia.
- **Basic Flow:**
  1. Proses integrasi dilakukan secara *event-driven streaming* melalui **Apache Kafka** dari Maximo ke Power Inspect.
  2. Saat terjadi transaksi SES, GI pemakaian, *transfer posting* barang berlebih/rusak, atau GR barang eks-bongkar pada Maximo, Kafka Producer Maximo mempublikasikan *event* pembaruan status beserta nomor dokumen dan rincian item ke topik `maximo.wo.aktual-pekerjaan.inbound`.
  3. Kafka Consumer Power Inspect mengonsumsi *event* tersebut, memvalidasi referensi WO terkait, dan memperbarui status aktual tindak lanjut.
  4. Apabila pembaruan berupa GR barang eks-bongkar, Power Inspect menandai aset eks-bongkar agar dapat diakomodasi pada proses inspeksi fitur CBM.
- **Post Conditions:**
  - Status aktual tindak lanjut pada Power Inspect diperbarui sesuai *stream* data Maximo.
  - Aset eks-bongkar siap ditindaklanjuti pada modul inspeksi CBM Power Inspect.
- **Validation Rule:**
  - Nomor dokumen Maximo (SES/GI/Transfer Posting/GR), `event_id`, dan referensi WO wajib terisi.
  - Pemrosesan pesan bersifat *idempotent* agar tidak terjadi pembaruan ganda saat *consumer rebalance* atau *replay*.
  - Proses bisnis akhir terkait inspeksi CBM aset eks-bongkar mengikuti kesepakatan BPO/STI Wave 3.
- **Acceptance Criteria:**
  - Pembaruan data aktual dari Maximo berhasil dikonsumsi dari Kafka, tersimpan, dan tampil pada riwayat Tindak Lanjut Power Inspect.
- **Mockup Screen:**
  Terlampir

---

# 4. Tindak Lanjut Inspeksi

Pada menu ini, pengguna menindaklanjuti hasil temuan atau anomali inspeksi pada Power Inspect (khususnya jenis tindak lanjut **Penggantian**) dengan mencatat kebutuhan maupun realisasi sumber daya (Jasa, Worker, Material, dan Tools) serta kebutuhan tambahan material/tools yang terintegrasi dengan Maximo berdasarkan acuan WO di Power Inspect.

## Pengelolaan Sumber Daya pada Tindak Lanjut Inspeksi
Menu ini digunakan untuk proses pencatatan, perubahan, pengajuan tambahan, serta pemantauan status sinkronisasi sumber daya pada Tindak Lanjut Inspeksi.

### Pencatatan Sumber Daya pada Tindak Lanjut Inspeksi (`RQ.P2M.1169`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1169`
- **User Story:**
  Sebagai Pelaksana atau Perencana Pemeliharaan pada aplikasi Power Inspect, saya ingin memasukkan daftar sumber daya (Jasa, Worker, Material, dan Tools) secara pilihan ganda (*multi-select*) beserta Nomor Service Request (opsional) saat menetapkan Tindak Lanjut Inspeksi (khususnya Penggantian) agar data kebutuhan dan realisasi pekerjaan dapat dikirimkan ke Maximo.
- **Actor:**
  Petugas Inspeksi / Asman HAR / Staf HAR (UPT)
- **Preconditions:**
  - Pengguna sudah terdaftar dan masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Create/Update* pada menu Tindak Lanjut Inspeksi.
  - Sudah tersedia data hasil inspeksi/temuan yang memerlukan Tindak Lanjut (mengacu pada WO Power Inspect).
  - Sudah tersedia data Master Tipe Sumber Daya dan Master Item Sumber Daya yang berstatus Aktif.
- **Basic Flow:**
  1. Klik menu induk **Inspeksi / Pemeliharaan**.
  2. Klik menu **Tindak Lanjut Inspeksi**.
  3. Sistem menampilkan halaman utama daftar Tindak Lanjut Inspeksi.
  4. Klik tombol **Lihat Detail** pada salah satu baris aset, lalu centang temuan yang akan ditindaklanjuti dan klik tombol **Tetapkan Tindak Lanjut**.
  5. Pilih **Jenis Tindak Lanjut** (khususnya **Penggantian**).
  6. Pada kolom **Tipe Sumber Daya**, pengguna memilih satu atau lebih tipe dari Master Tipe Sumber Daya melalui daftar centang ganda (*multi-select checklist dropdown*): Jasa, Worker, Material, atau Tools.
  7. Untuk setiap tipe yang dipilih, sistem menampilkan daftar centang ganda **Item Sumber Daya** yang tersaring otomatis sesuai `ID_TIPE` dari Master Item Sumber Daya (Kode Material, Group Role/Worker, Kode Jasa, atau Kode Tools).
  8. Pengguna memasukkan jumlah (`Qty`) untuk setiap item sumber daya yang dipilih, sedangkan satuan tampil otomatis mengikuti `ID_SATUAN` pada Master Item Sumber Daya.
  9. Pengguna memasukkan **Nomor Service Request** (bersifat opsional).
  10. Klik **Simpan Draft** untuk menyimpan sementara atau klik **Submit & Kirim ke Maximo** untuk menyimpan data dan memicu pengiriman *outbound* ke Maximo (`RQ.P2M.1169`).
- **Post Conditions:**
  - Data rincian sumber daya tersimpan pada transaksi Tindak Lanjut Inspeksi.
  - Apabila pengguna menekan tombol **Submit & Kirim ke Maximo**, sistem memicu integrasi *outbound* ke Maximo dan mencatat status sinkronisasi (`PENDING`, `SENT`, atau `FAILED`).
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses pada menu Tindak Lanjut Inspeksi sesuai kepemilikan unit.
  - Khusus jenis tindak lanjut **Penggantian**, minimal 1 Tipe Sumber Daya dan 1 Item Sumber Daya wajib dipilih.
  - Pilihan Tipe Sumber Daya dan Item Sumber Daya mendukung pemilihan lebih dari satu data (*multi-select*).
  - Kolom jumlah (`Qty`) harus bernilai lebih besar dari 0.
  - Kolom **Nomor Service Request** bersifat opsional.
- **Acceptance Criteria:**
  - Pengguna dapat memilih lebih dari satu Tipe Sumber Daya dan lebih dari satu Item Sumber Daya pada satu Tindak Lanjut.
  - Pilihan Item Sumber Daya tersaring otomatis berdasarkan Tipe Sumber Daya yang dipilih.
  - Data tersimpan dengan benar dan memicu pengiriman ke Maximo saat dikirim (*submit*).
- **Mockup Screen:**
  Terlampir

### Pencatatan Kebutuhan Tambahan Material / Tools saat Eksekusi (`RQ.P2M.1133`)
- **Attribute:**
  - **Priority:** High
  - **Referensi RTM:** `RQ.P2M.1133` (terhubung dengan *outbound* `RQ.P2M.1132`)
- **User Story:**
  Sebagai Pelaksana Pemeliharaan pada aplikasi Power Inspect, saya ingin menambahkan kebutuhan tambahan material atau peralatan kerja (*tools*) di tengah pelaksanaan pekerjaan tindak lanjut agar dapat diajukan persetujuannya ke Maximo.
- **Actor:**
  Petugas Inspeksi / Pelaksana Pemeliharaan / Staf HAR (UPT)
- **Preconditions:**
  - Pengguna sudah terdaftar dan masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Create/Update* pada menu Tindak Lanjut Inspeksi.
  - Terdapat data Tindak Lanjut Inspeksi yang berstatus **Sedang Tindak Lanjut**.
  - Sudah tersedia data Master Tipe Sumber Daya dan Master Item Sumber Daya yang berstatus Aktif.
- **Basic Flow:**
  1. Klik menu induk **Inspeksi / Pemeliharaan**.
  2. Klik menu **Tindak Lanjut Inspeksi**.
  3. Klik tombol **Lihat Detail** pada data aset yang memiliki Tindak Lanjut berjalan.
  4. Klik tombol **+ Tambah Material/Tools** pada baris Tindak Lanjut terkait, lalu sistem menampilkan formulir pengajuan tambahan.
  5. Pilih **Tipe Sumber Daya** (*multi-select*) dan **Item Sumber Daya** (*multi-select*) dari data Master.
  6. Masukkan jumlah tambahan (`Qty`) serta **Alasan Kebutuhan Tambahan**.
  7. Masukkan **Nomor Service Request** (bersifat opsional).
  8. Klik tombol **Submit Pengajuan ke Maximo** untuk menyimpan data dan mengirimkan permintaan persetujuan ke Maximo (`RQ.P2M.1132`).
- **Post Conditions:**
  - Data kebutuhan tambahan material/tools tersimpan dan ditandai sebagai item tambahan pada Tindak Lanjut terkait.
  - Permintaan persetujuan terkirim ke Maximo dan status pengajuan tampil pada rincian Tindak Lanjut.
- **Validation Rule:**
  - Seluruh pengguna yang memiliki hak akses sesuai kepemilikan unit.
  - Minimal 1 item tambahan dipilih dengan nilai `Qty` lebih besar dari 0.
  - Kolom **Alasan Kebutuhan Tambahan** wajib diisi.
- **Acceptance Criteria:**
  - Pengguna dapat memasukkan kebutuhan tambahan material/tools saat pelaksanaan tindak lanjut.
  - Sistem mengirimkan permintaan tambahan ke Maximo dan menampilkan status pengajuannya.
- **Mockup Screen:**
  Terlampir

### Perubahan Data Sumber Daya dan Kirim Ulang (Retry) Sinkronisasi Maximo
- **Attribute:**
  - **Priority:** Medium
  - **Referensi RTM:** `RQ.P2M.1169`, `RQ.P2M.1132`, `RQ.P2M.1133`
- **User Story:**
  Sebagai pengguna pada aplikasi Power Inspect, saya ingin memperbarui data sumber daya pada Tindak Lanjut yang masih berstatus *Draft* serta melakukan pengiriman ulang (*retry*) apabila pengiriman data ke Maximo mengalami kegagalan.
- **Actor:**
  Petugas Inspeksi / Asman HAR / Staf HAR (UPT)
- **Preconditions:**
  - Pengguna sudah terdaftar dan masuk (*login*) pada aplikasi Power Inspect.
  - Pengguna memiliki hak akses *Update* pada menu Tindak Lanjut Inspeksi.
  - Terdapat data Tindak Lanjut dengan status *Draft* atau status sinkronisasi Maximo `FAILED`.
- **Basic Flow:**
  1. Klik menu induk **Inspeksi / Pemeliharaan**.
  2. Klik menu **Tindak Lanjut Inspeksi**.
  3. Klik tombol **Lihat Detail** pada data Tindak Lanjut terkait.
  4. Apabila status masih *Draft*: pengguna dapat menambah, mengubah jumlah (`Qty`), atau menghapus pilihan Item Sumber Daya dan Nomor Service Request, lalu klik **Simpan Draft** atau **Submit & Kirim ke Maximo**.
  5. Apabila status sinkronisasi Maximo berstatus `FAILED`: sistem menampilkan status kesalahan dan tombol **Retry Maximo**.
  6. Klik tombol **Retry Maximo** untuk memicu pengiriman ulang *payload* ke Maximo.
- **Post Conditions:**
  - Data sumber daya pada status *Draft* berhasil diperbarui.
  - Pengiriman ulang ke Maximo berhasil memperbarui status sinkronisasi menjadi `SENT`.
- **Validation Rule:**
  - Perubahan item sumber daya hanya diperbolehkan saat status masih *Draft* (atau sebelum terkirim final ke Maximo).
  - Tombol **Retry Maximo** hanya aktif apabila status sinkronisasi bernilai `FAILED`.
- **Acceptance Criteria:**
  - Pengguna dapat mengubah data sumber daya sebelum pengiriman final.
  - Pengguna dapat memantau status sinkronisasi dan melakukan pengiriman ulang apabila terjadi kegagalan kirim ke Maximo.
- **Mockup Screen:**
  Terlampir
