# Apex Ferro Indonesia
## Line Boring Management System
### Dokumen Rancangan Sistem — Fase Ideasi

> **Status:** Draft — Internal Use Only  
> **Dibuat:** Januari 2025  
> **Fase:** Pengkerucutan Ide & Pondasi Sistem

---

## 1. SYSTEM OVERVIEW

### Latar Belakang

Apex Ferro Indonesia bergerak di bidang jasa reparasi alat berat, salah satunya **Line Boring** — teknik reparasi lubang pin/bushing yang aus pada komponen alat berat seperti excavator, dozer, grader, dan loader.

Saat ini komunikasi antara HO (Jakarta) dan tim Production di site berjalan secara manual, menyebabkan:
- Tidak ada tracking job yang jelas
- Pemakaian material tidak terpantau
- Tidak ada data historis untuk referensi pengerjaan berikutnya
- HO kesulitan memberikan harga yang akurat dan cepat ke customer

Sistem ini dirancang untuk menyelesaikan seluruh masalah di atas.

---

### Ruang Lingkup Sistem

- **Platform:** Web-based
- **Pengguna:** Internal perusahaan (bukan customer)
- **Lokasi HO:** Jakarta (Apex Ferro Indonesia)
- **Lokasi Production:** Site (berbeda-beda, di luar Jakarta)
- **Jumlah Role:** 2 role utama — HO dan Production

---

### User Role

| Role | Lokasi | Fungsi Utama |
|------|--------|--------------|
| **HO** | Jakarta | Terima job dari customer, buat work order, approve estimasi production, monitor semua site |
| **Production** | Site | Terima job, input estimasi, update pemakaian material harian, lapor progress, selesaikan job |

---

### Alur Besar Sistem

```
Customer
   ↓
HO (Jakarta) → Buat Job → Kirim ke Production
                               ↓
                     Production Input Estimasi
                               ↓
                     HO Review & Approve/Reject
                               ↓
                     Production Mulai Kerja
                               ↓
                     Daily Update Material & Progress
                               ↓
                     Production Submit Completion
                               ↓
                     HO Review & Closing
                               ↓
                     Data tersimpan sebagai History
```

---

### Fitur Utama

| Fitur | Role | Deskripsi |
|-------|------|-----------|
| Job Management | HO & Production | Buat, terima, track, dan selesaikan job |
| Approval Flow | HO | Review dan approve estimasi dari production sebelum kerja dimulai |
| Daily Material Tracking | Production | Update pemakaian material setiap hari per job |
| Stock Management | HO & Production | Stock sisa material di site terpantau real-time |
| Quotation Calculator | HO | Hitung harga otomatis berdasarkan rumus Apex |
| Dashboard & Monitoring | HO | Pantau semua job di semua site dalam satu layar |
| History & Reporting | HO | Data historis job sebagai referensi dan laporan |

---

## 2. END-TO-END FLOW

### PHASE 1 — Job Creation (HO)

```
Customer menghubungi HO
        ↓
HO Login → Dashboard → Create New Job
        ↓
HO mengisi data job:
  - Customer Name
  - Equipment Type & Serial Number
  - Komponen yang di-boring
  - Site Location
  - Customer Deadline
  - Priority (Low / Medium / High / Urgent)
  - Attachment (foto, drawing, spesifikasi teknis)
  - Material & Consumable yang dialokasikan ke job ini
  - Notes / Instruksi khusus
        ↓
Submit → Status: OPEN
        ↓
Notifikasi otomatis ke Production (site terkait)
```

---

### PHASE 2 — Estimation (Production)

```
Production menerima notifikasi job baru
        ↓
Production Login → Job List → Pilih Job (Status: OPEN)
        ↓
Production mengisi estimasi:
  - Estimated Completion Date
  - Material yang dibutuhkan
  - Consumable yang dibutuhkan
  - Shift Plan (1 Shift / 2 Shift)
  - Man Power (jumlah orang)
  - Notes / Remarks
        ↓
Submit Estimasi → Status: WAITING APPROVAL
        ↓
Notifikasi otomatis ke HO
```

---

### PHASE 3 — Approval (HO)

```
HO menerima notifikasi estimasi dari Production
        ↓
HO Review detail estimasi
        ↓
Decision:
  ├── APPROVE
  │     ↓
  │   Status: IN PROGRESS
  │   Notifikasi ke Production: "Job disetujui, mulai kerja"
  │
  └── REJECT
        ↓
      Status: OPEN (kembali ke Production)
      Notifikasi ke Production + catatan alasan reject
      Production revisi estimasi → ulang dari Phase 2
```

---

### PHASE 4 — Execution & Daily Material Update (Production)

```
Production mulai kerja
        ↓
System mencatat material yang dialokasikan HO untuk job ini:
  Contoh:
  ┌──────────────────────────────────────────────┐
  │ Kawat Las            : 3 roll   │ Sisa: 3   │
  │ Mata Grinda Potong   : 3 box    │ Sisa: 3   │
  │ Mata Grinda Asah     : 3 box    │ Sisa: 3   │
  │ Kuningan             : 12 btg   │ Sisa: 12  │
  └──────────────────────────────────────────────┘
        ↓
SETIAP HARI — Production WAJIB input Daily Material Update:
  - Tanggal
  - Material/Consumable yang dipakai hari ini
  - Jumlah yang dipakai
  - Digunakan untuk apa
  - Notes
  - Foto (opsional)
        ↓
System otomatis update sisa stock:
  Contoh setelah hari ke-1:
  ┌──────────────────────────────────────────────────┐
  │ Kawat Las            │ Allocated: 3  │ Sisa: 2.5 │
  │ Mata Grinda Potong   │ Allocated: 3  │ Sisa: 2   │
  │ Mata Grinda Asah     │ Allocated: 3  │ Sisa: 3   │
  │ Kuningan             │ Allocated: 12 │ Sisa: 9   │
  └──────────────────────────────────────────────────┘
        ↓
HO dapat melihat pemakaian material real-time
        ↓
Jika material hampir habis → System kirim warning ke HO
  "Kuningan Job #001 Site Balikpapan tersisa 2 btg"
        ↓
Jika ada kendala di lapangan → Production report kendala
  Status: PENDING
  Notifikasi ke HO
        ↓
Kendala selesai → Status kembali: IN PROGRESS
```

---

### PHASE 5 — Job Completion (Production)

```
Pekerjaan selesai
        ↓
Production Submit Completion Report:
  - Actual Completion Date
  - Actual Material Used (terakumulasi otomatis dari daily update)
  - Actual Consumables Used (terakumulasi otomatis)
  - Actual Man Hours
  - Measurement Report (diameter, toleransi, hasil akhir)
  - Foto Before & After
  - Notes
        ↓
Status: COMPLETED
        ↓
Notifikasi ke HO
        ↓
Material sisa → Masuk STOCK SITE (tidak hilang dari system)
```

---

### PHASE 6 — Closing & Stock Update (HO)

```
HO menerima notifikasi job completed
        ↓
HO Review laporan hasil dari Production
        ↓
HO dapat:
  - Download / Export Report PDF
  - Archive Job
  - Lihat summary actual vs estimated (material, waktu, man hours)
        ↓
Job selesai → Data tersimpan sebagai History
        ↓
System update Stock Site:
  Material sisa dari job ini tercatat di stock site terkait
  Ketika ada job baru di site yang sama:
  → HO bisa cek stock existing sebelum beli material baru
  → HO bisa assign dari stock yang ada
```

---

### Status Flow Diagram

```
OPEN
  ↓ (Production submit estimasi)
WAITING APPROVAL
  ↓ (HO approve)              ↘ (HO reject → kembali ke OPEN)
IN PROGRESS
  ↓ (ada kendala)             ↘ (selesai)
PENDING                      COMPLETED
  ↓ (kendala selesai)
IN PROGRESS
```

---

## 3. FITUR REQUEST Apex — QUOTATION CALCULATOR

### Latar Belakang

HO sering menerima pertanyaan harga dari customer secara langsung. Saat ini perhitungan masih manual. Fitur ini memungkinkan HO menghitung harga secara otomatis berdasarkan rumus baku Apex Ferro.

### Konsep Dasar

```
Input:
  - Jumlah lubang
  - Bore size per lubang (mm)
  - Komponen / tipe pekerjaan
  - Lokasi site (opsional, jika harga berbeda per region)
        ↓
System hitung otomatis:
  - Harga per lubang
  - Total semua lubang
  - Biaya tambahan (mobilisasi, dll)
  - Grand Total
        ↓
Output:
  - Tampilkan breakdown harga di layar
  - Simpan sebagai Quotation
  - Export ke PDF
```

### Contoh Skenario

```
Customer request: 10 lubang, bore size 5mm, Site Balikpapan

Rumus (placeholder — menunggu rumus real dari Apex):
  Harga per lubang = Base Price + (Bore Size × Rate per mm)
                   = 500,000 + (5 × 50,000)
                   = Rp 750,000

  Subtotal 10 lubang = 750,000 × 10 = Rp 7,500,000
  Mobilization Fee   = Rp 2,000,000
  ─────────────────────────────────────────────────────
  GRAND TOTAL        = Rp 9,500,000
```

### Fitur Multiple Hole Size

Memungkinkan HO input beberapa group lubang dengan ukuran berbeda dalam satu quotation:

```
Row  │ Qty  │ Bore Size (mm) │ Price/Hole
─────┼──────┼────────────────┼───────────────
 1   │  5   │      5 mm      │  Rp 750,000
 2   │  3   │      8 mm      │  Rp 900,000
 3   │  2   │      3 mm      │  Rp 650,000
─────────────────────────────────────────────
                    SUBTOTAL : Rp 8,750,000
```

### Link Quotation ke Job

Setelah customer setuju dengan harga:
```
HO Save Quotation
        ↓
[Create Job from This Quotation]
        ↓
Data auto-fill ke form Job Creation
  (customer name, komponen, site, detail lubang, harga)
        ↓
Job terbuat dengan referensi ke Quotation
```

---

## 4. STOCK MANAGEMENT PER SITE

### Sumber Stock Site

Stock di setiap site terbentuk dari 2 sumber:
1. **Sisa material** dari job yang telah selesai di site tersebut
2. **Material dialokasikan HO** yang belum terpakai oleh job manapun

### Manfaat

- HO bisa cek stock di semua site sebelum order material baru
- Mengurangi pembelian berulang untuk material yang sudah ada
- History: material apa yang sering habis di site mana

---

## 5. DATABASE STRUCTURE (Simplified)

```
USERS               → Data user (HO & Production)
SITES               → Data site/lokasi production
JOBS                → Data job dari customer
ESTIMATIONS         → Estimasi yang diinput production
APPROVALS           → Catatan approve/reject dari HO
DAILY_MATERIAL_USAGE→ Update pemakaian material harian
SITE_STOCK          → Stock material per site
PROGRESS_UPDATES    → Update progress harian
COMPLETIONS         → Laporan penyelesaian job
QUOTATIONS          → Data penawaran harga ke customer
MATERIALS           → Master data material & consumable
PRICING_RULES       → Rumus harga per komponen/tipe pekerjaan
ADDITIONAL_COSTS    → Biaya tambahan (mobilisasi, dll)
```

---

## 6. BUSINESS INTELLIGENCE

Data yang akan tersedia setelah sistem berjalan:

| Insight | Kegunaan |
|---------|----------|
| Actual material per job | Referensi kebutuhan material job serupa berikutnya |
| Rata-rata durasi per tipe job | Estimasi lebih akurat ke customer |
| Efisiensi material per site | Identifikasi site mana yang lebih hemat |
| Stock real-time semua site | Tidak perlu telepon production untuk cek stock |
| Conversion rate quotation | Berapa % quotation yang jadi job |
| Cost vs Revenue per job | Analisa profitabilitas per job |

---

## 7. OUTSTANDING QUESTIONS

> Pertanyaan-pertanyaan ini perlu dijawab sebelum sistem mulai dibangun.

### A. Data Job dari HO ke Production
- Data apa saja yang **wajib** diisi HO saat membuat job?
- Data apa yang **opsional**?
- Apakah ada standar dokumen dari customer yang perlu dilampirkan?

### B. Rumus Pricing Quotation
- Bagaimana rumus perhitungan harga per lubang yang digunakan Apex?
- Apakah harga berbeda berdasarkan tipe komponen (bucket pin, arm pin, dll)?
- Apakah harga berbeda berdasarkan lokasi site / region?
- Apakah ada harga minimum per lubang?
- Biaya tambahan apa saja yang biasa ditagihkan ke customer (mobilisasi, standby, material)?
- Apakah material & consumable masuk ke dalam quotation atau ditagih terpisah?

### C. Approval Quotation
- Apakah HO bisa langsung kirim quotation ke customer tanpa approval internal?
- Atau perlu approval dari manager/direktur dulu sebelum dikirim?
- Jika customer nego harga, apakah sistem perlu support revisi quotation (Rev.1, Rev.2)?

### D. Daily Material Update
- Jam berapa batas waktu (deadline) submit daily update dari production?
- Apakah sistem perlu kirim reminder otomatis jika production belum submit di hari itu?
- Siapa yang berhak approve jika ada pemakaian material di luar yang dialokasikan?

### E. Master Data Material
- Siapa yang berhak tambah item material baru ke sistem?
  - HO saja?
  - Atau Production bisa request tambah item?

### F. User & Site Management
- Berapa banyak user HO yang akan menggunakan sistem?
- Apakah ada hierarki di HO (operator, supervisor, manager)?
- Siapa yang akan jadi admin sistem (kelola user, site, master data)?

### G. Data Teknis Line Boring
- Data teknis apa saja yang perlu diinput production dalam completion report?
  - Diameter awal (before boring)
  - Diameter akhir (after boring)
  - Toleransi
  - Lainnya?

### H. Notifikasi
- Notifikasi dikirim lewat apa? (Email, WhatsApp, in-app saja, atau kombinasi?)

### I. Field tambahan Estimasi Production
- Selain material, consumable, shift, man power — field tambahan apa yang perlu diisi production dalam estimasi? *(disebutkan masih ada tambahan)*

---

*Dokumen ini akan terus diperbarui seiring diskusi berlanjut.*
*Versi: 0.1 — Fase Ideasi*
