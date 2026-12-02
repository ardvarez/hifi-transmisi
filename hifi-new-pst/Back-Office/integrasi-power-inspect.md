# Spesifikasi Integrasi 2 Arah: Power Inspect ↔ New PST (Apache Kafka)

Dokumen ini mendefinisikan arsitektur integrasi **2 arah** berbasis **Data Streaming (Apache Kafka)** antara **New PST** (`db_newpst`) dan **Power Inspect** (`sigatra_dbprod`) termasuk sumber data AHI dari **New Srintami** (`newsrintami`).

---

## 1. Arsitektur Data Streaming

```mermaid
flowchart LR
    subgraph NPST["New PST (db_newpst)"]
        NPST_OWN["Data Owner:\n• Master Merk\n• Master Jenis Aset\n• Template Asset (Spesifikasi)\n• Master Unit\n• Asset Register\n• Mutasi Aset"]
        NPST_NEED["Need Data:\n• AHI & Riwayat AHI (PI & NS)\n• Pengujian Terakhir\n• Tindak Lanjut"]
    end

    subgraph KAFKA["Apache Kafka (Event Broker)"]
        K_OUT["6 Topics Outbound\n(npst.*)"]
        K_IN["3 Topics Inbound\n(pi.* / pi-ns.*)"]
        K_KEY["Correlation Keys:\n• id_functloc (Lokasi)\n• techidentno (Aset)"]
    end

    subgraph PI["Power Inspect & NS (sigatra_dbprod / newsrintami)"]
        PI_OWN["Data Owner:\n• Data Inspeksi Aset\n• AHI & Riwayat AHI\n• Tindak Lanjut"]
        PI_NEED["Need Data:\n• Data Master Aset\n• Data Master Unit\n• Data Asset Register"]
    end

    NPST_OWN -->|Produce| K_OUT -->|Consume| PI_NEED
    PI_OWN -->|Produce| K_IN -->|Consume| NPST_NEED
```

---

## 2. Matriks Data Ownership (Source of Truth)

Pemisahan **Data Owner** mencegah konflik tulis dan *infinite sync loop*. Setiap sistem hanya memproduksi event untuk data yang dimilikinya.

| Sistem | Data Owner (Producer → Kafka) | Need Data (Consumer ← Kafka) |
| :--- | :--- | :--- |
| **New PST** | 1. Data Master Merk<br>2. Data Master Jenis Aset<br>3. Data Master Template Asset (Spesifikasi)<br>4. Data Master Unit<br>5. Data Asset Register<br>6. Data Mutasi Aset | 1. AHI & Riwayat Perubahan AHI (PI & NS)<br>2. Pengujian Terakhir<br>3. Tindak Lanjut |
| **Power Inspect** *(+ NS)* | 1. Data Inspeksi Aset<br>2. AHI *(beserta riwayat perubahan)*<br>3. Tindak Lanjut | 1. Data Master Aset *(Merk, Jenis, Template)*<br>2. Data Master Unit<br>3. Data Asset Register *(termasuk Mutasi)* |

---

## 3. Kunci Korelasi Lintas Sistem (Tips Komunikasi)

Karena internal primary key (`id` / UUID) pada database **Power Inspect** dan **New PST** berpotensi berbeda, seluruh pertukaran pesan wajib menggunakan kunci korelasi bisnis berikut:

1. **`id_functloc`** — Kunci utama komunikasi **data lokasi / unit** (Unit Level 1–5, Gardu Induk, Koridor, Bay, Tower/Span).
2. **`techidentno`** — Kunci utama komunikasi **data aset** (identitas unik aset lintas New PST, Power Inspect, dan SAP EAM).

> **Catatan:** Consumer di kedua sisi wajib melakukan *lookup/upsert* berdasarkan `id_functloc` dan `techidentno`, bukan berdasarkan internal `id` tabel masing-masing.

---

## 4. Daftar Kafka Topics

### A. New PST → Power Inspect (Outbound)

| Topic Kafka | Domain Data | Message Key | Trigger Event |
| :--- | :--- | :--- | :--- |
| `npst.master.merk` | Data Master Merk | `kode_merk` | Create / Update Master Merk |
| `npst.master.jenis-aset` | Data Master Jenis Aset | `kode_jenis` | Create / Update Jenis Aset |
| `npst.master.template-spec` | Data Master Template Asset (Spesifikasi) | `kode_template` | Perubahan atribut / template spesifikasi |
| `npst.master.unit` | Data Master Unit (Level 1–5) | `id_functloc` | Create / Update Unit & Functloc |
| `npst.asset.register` | Data Asset Register | `techidentno` | Approval Register / Ubah Data Aset |
| `npst.asset.mutasi` | Data Mutasi Aset | `techidentno` | Approval Mutasi (perubahan `id_functloc`) |

### B. Power Inspect (+ NS) → New PST (Inbound)

| Topic Kafka | Domain Data | Message Key | Trigger Event |
| :--- | :--- | :--- | :--- |
| `pi.inspeksi.pengujian-terakhir` | Data Inspeksi Aset (Pengujian Terakhir) | `techidentno` | Inspeksi selesai Verifikasi 2 |
| `pi-ns.asset.ahi-history` | AHI & Riwayat Perubahan AHI (PI & NS) | `techidentno` | Perhitungan / perubahan skor AHI (`m_health_index`) |
| `pi.inspeksi.tindak-lanjut` | Tindak Lanjut Anomali / Temuan | `techidentno` | Pembuatan / update status tindak lanjut |

---

## 5. Contoh Kontrak Event Payload (JSON)

### 5.1 `npst.master.unit` (Key: `id_functloc`)
```json
{
  "event_id": "evt-unit-20261202-001",
  "event_type": "UNIT_UPSERT",
  "produced_at": "2026-12-02T09:42:00+07:00",
  "id_functloc": "TRS-2413-057.057-B0001",
  "payload": {
    "unit_level_1": "UIW NTB",
    "unit_level_2": "UPT MATARAM",
    "unit_level_3": "ULTG LOMBOK BARAT",
    "unit_level_4": "GI 150KV MATARAM",
    "unit_level_5": "BAY TRAFO #1 150/22 KV"
  }
}
```

### 5.2 `npst.asset.register` & `npst.asset.mutasi` (Key: `techidentno`)
```json
{
  "event_id": "evt-asset-20261202-018",
  "event_type": "ASSET_UPDATED",
  "produced_at": "2026-12-02T09:48:00+07:00",
  "techidentno": "11774101201200000001",
  "id_functloc": "TRS-2413-057.057-B0001",
  "payload": {
    "jenis_aset": "Power Transformer",
    "merk": "XD SAKTI INDONESIA",
    "tipe_aset": "SFZ-60000/150",
    "serial_id": "2018SK031",
    "status_operasi": "Operasi",
    "tahun_buat": 2019
  }
}
```

### 5.3 `pi-ns.asset.ahi-history` (Key: `techidentno`)
```json
{
  "event_id": "evt-ahi-20261202-091",
  "event_type": "AHI_UPDATED",
  "produced_at": "2026-12-02T09:48:00+07:00",
  "techidentno": "11774101201200000001",
  "id_functloc": "TRS-2413-057.057-B0001",
  "payload": {
    "sumber": "Power Inspect & New Srintami",
    "skema_ahi": "Skor AHI 2023",
    "bobot": 1,
    "keterangan": "Very Good",
    "anomali": false,
    "tanggal_perubahan_ahi": "2026-10-14T09:42:00+08:00",
    "tanggal_terakhir_update": "2026-12-02T09:48:00+08:00"
  }
}
```

### 5.4 `pi.inspeksi.pengujian-terakhir` & `pi.inspeksi.tindak-lanjut` (Key: `techidentno`)
```json
{
  "event_id": "evt-ins-20261202-044",
  "event_type": "INSPECTION_VERIFIED",
  "produced_at": "2026-12-02T09:47:00+07:00",
  "techidentno": "11774101201200000001",
  "id_functloc": "TRS-2413-057.057-B0001",
  "payload": {
    "id_inspeksi": "INS-PI-2026-08421",
    "jenis_pengujian": "DGA & Thermovisi",
    "tanggal_pengujian": "2026-12-01",
    "status_verifikasi": "Verified 2",
    "tindak_lanjut": {
      "id_tl": "TL-2026-0412",
      "status": "Selesai",
      "rekomendasi": "Purifikasi minyak trafo & re-test DGA"
    }
  }
}
```

---

## 6. Reliability, Urutan Konsumsi & Monitoring

1. **Urutan Dependensi:** Consumer Power Inspect memproses `npst.master.*` (khususnya `npst.master.unit` dengan `id_functloc`) terlebih dahulu sebelum `npst.asset.register` dan `npst.asset.mutasi`.
2. **Idempotency:** Setiap event membawa `event_id` + `produced_at` sehingga *replay* tidak menimbulkan duplikasi data.
3. **Retry & Dead Letter Queue (DLQ):**
   - Error sementara (timeout DB/network) → retry otomatis dengan *exponential backoff* (`1m`, `5m`, `15m`).
   - Error data (`id_functloc` belum terdaftar atau `techidentno` kosong) → diteruskan ke **DLQ** untuk resolusi dan *manual replay*.
4. **UI Monitoring:** Halaman HiFi monitoring Kafka tersedia di `integrasi-power-inspect.html`.
