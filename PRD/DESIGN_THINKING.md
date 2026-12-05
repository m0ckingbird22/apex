# Apex Ferro Indonesia
## Line Boring Management System
### Design Thinking Framework

> **Status:** Discovery & Validation Phase  
> **Fase:** Pre-Development — User Research & Problem Validation

---

## OVERVIEW

Dokumen ini adalah panduan sistematis untuk memvalidasi problem, solution, dan flow sistem sebelum masuk ke fase development. 

**Prinsip:** Jangan coding sebelum yakin bahwa kita build **the right thing**.

---

## FASE 1: EMPATHIZE

### Tujuan
Memahami **pain point** real dari user, bukan asumsi kita.

---

### A. HO (Jakarta)

#### Pertanyaan Wawancara

| No | Pertanyaan | Tujuan |
|----|------------|--------|
| 1  | Bagaimana cara mereka **sekarang** terima request dari customer? (Telp? WA? Email? By talk?) | Understand current communication channel |
| 2  | Bagaimana cara mereka **sekarang** buat quotation? (Excel? Manual hitung?) | Identify current workflow & tools |
| 3  | Berapa lama rata-rata waktu dari customer request → quotation jadi? | Measure current baseline untuk comparison nanti |
| 4  | Apa yang **paling menyusahkan** mereka sekarang? | Find biggest pain point |
| 5  | Berapa sering customer nego harga? | Determine apakah perlu quotation revision flow |
| 6  | Device apa yang mereka pakai kerja? (Desktop? Laptop? Tablet?) | Design untuk device yang mereka pakai |

#### Template Jawaban

```
User: [Nama] - [Posisi]
Tanggal Wawancara: [DD/MM/YYYY]

1. Request dari customer:
   Channel: 
   Frekuensi per minggu:
   Pain point:

2. Cara buat quotation sekarang:
   Tools:
   Waktu yang dibutuhkan:
   Kesulitan:

3. Yang paling menyusahkan:
   
4. Frekuensi nego:
   
5. Device:
   
Notes tambahan:
```

---

### B. Production (Site)

#### Pertanyaan Wawancara

| No | Pertanyaan | Tujuan |
|----|------------|--------|
| 1  | Bagaimana cara mereka **sekarang** terima job dari HO? (WA grup? Telp? Email?) | Understand current job assignment flow |
| 2  | Bagaimana cara mereka **sekarang** lapor pemakaian material? (Excel? Foto? WA?) | Identify reporting pain points |
| 3  | Koneksi internet di site bagaimana? (Stabil? Lemot? Pakai HP?) | Design untuk kondisi connectivity real |
| 4  | Apakah mereka biasa pakai komputer atau lebih sering HP? | Mobile-first atau desktop-first? |
| 5  | Jam kerja mereka shift berapa? (Pagi-sore? 24 jam?) | Determine notification timing & cutoff time |

#### Template Jawaban

```
User: [Nama] - [Site Location]
Tanggal Wawancara: [DD/MM/YYYY]

1. Terima job dari HO:
   Channel:
   Response time biasanya:
   Kesulitan:

2. Lapor material sekarang:
   Cara:
   Frekuensi:
   Pain point:

3. Koneksi internet:
   Provider:
   Kualitas (1-10):
   Downtime:

4. Device yang dipakai:
   Untuk kerja:
   Untuk laporan:

5. Jam kerja:
   Shift:
   Jam mulai/selesai:

Notes tambahan:
```

---

### Action Items — Fase Empathize

- [ ] **Wawancara 2-3 orang HO** — tanya workflow sehari-hari mereka
- [ ] **Wawancara 2-3 orang Production** — tanya pain point di lapangan
- [ ] **Observasi** proses sekarang kalau bisa (lihat mereka kerja)
- [ ] **Dokumentasi hasil** wawancara di template di atas
- [ ] **Identifikasi pattern** — pain point apa yang muncul berulang?

**Target Completion:** [Tanggal]

---

## FASE 2: DEFINE

### Tujuan
Tentukan masalah inti yang akan di-solve, dan metrik sukses yang jelas.

---

### Problem Statement

Dari dokumen `SYSTEM_OVERVIEW.md`, masalah yang sudah teridentifikasi:

| Problem | Impact | Priority |
|---------|--------|----------|
| Tidak ada tracking job yang jelas | HO tidak tahu progress real-time | 🔴 |
| Pemakaian material tidak terpantau | Material hilang / tidak tercatat | 🔴 |
| Tidak ada data historis | Estimasi selalu dari 0, tidak akurat | 🟡 |
| HO kesulitan kasih harga cepat | Customer wait time lama, bisa loss opportunity | 🟡 |

**Note:** Priority akan di-update setelah wawancara user selesai.

---

### Problem Prioritization

**Pertanyaan Kritis:**

1. Kalau cuma bisa solve **1 masalah** dulu, mana yang **paling impact** ke bisnis?
2. Apakah **material tracking** lebih urgent dari **quotation calculator**?
3. Atau sebaliknya?
4. Apa konsekuensi bisnis kalau masalah X tidak di-solve dalam 6 bulan ke depan?

#### Decision Matrix

| Problem | Business Impact (1-10) | User Pain Level (1-10) | Feasibility (1-10) | **Total Score** | **Rank** |
|---------|------------------------|------------------------|--------------------|--------------------|----------|
| Tidak ada tracking job | | | | | |
| Material tidak terpantau | | | | | |
| Tidak ada data historis | | | | | |
| Quotation lambat | | | | | |

**Kriteria:**
- **Business Impact:** Seberapa besar impact ke revenue/cost kalau solved?
- **User Pain Level:** Seberapa frustrating buat user sekarang?
- **Feasibility:** Seberapa mudah/susah implementasinya?

**Formula:** Total Score = (Business Impact × 0.4) + (User Pain × 0.4) + (Feasibility × 0.2)

---

### Success Metrics (KPI)

Bagaimana kita tahu sistem ini **berhasil**?

#### Baseline (Before System)

| Metric | Current State | Target After System |
|--------|---------------|---------------------|
| Waktu buat quotation | ___ hari | < 1 hari |
| Material loss rate | ___% | < 5% |
| Job tracking visibility | Manual (Telp/WA) | Real-time dashboard |
| Estimasi accuracy | ___% | > 80% |
| Customer response time | ___ jam | < 2 jam |
| Data historis availability | Tidak ada | 100% jobs tercatat |

**Action:** Isi kolom "Current State" setelah wawancara user.

---

### MVP Scope Definition

**Prinsip MVP:** Minimum feature untuk solve **1 masalah paling critical** dengan baik.

#### Must-Have (Release 1)

Fitur yang **harus ada** untuk sistem bisa jalan:

- [ ] User login (HO & Production)
- [ ] Job creation (HO)
- [ ] Job list & detail view
- [ ] _(Tambahkan setelah prioritization selesai)_

#### Should-Have (Release 2)

Fitur penting tapi bisa ditunda:

- [ ] _(To be determined after prioritization)_

#### Nice-to-Have (Future)

Fitur yang bagus ada tapi tidak urgent:

- [ ] Advanced reporting & analytics
- [ ] Mobile app (native)
- [ ] Integration dengan accounting system
- [ ] _(To be determined)_

---

### Action Items — Fase Define

- [ ] **Isi Decision Matrix** berdasarkan hasil wawancara
- [ ] **Rank problem** dari paling critical
- [ ] **Tentukan KPI baseline** (current state)
- [ ] **Define MVP scope** — 5-7 fitur inti yang masuk Release 1
- [ ] **Get stakeholder approval** untuk scope MVP

**Target Completion:** [Tanggal]

---

## FASE 3: IDEATE

### Tujuan
Challenge dan refine solusi yang sudah ada. Pastikan kita pakai **cara paling simpel**.

---

### Pertanyaan Kritis

#### A. Quotation Calculator

| Pertanyaan | Jawaban | Decision |
|------------|---------|----------|
| Apakah rumus pricing sudah pasti? Atau masih berubah-ubah? | | |
| Jika masih berubah, apakah sistem perlu **flexible pricing rule** (bisa edit rumus tanpa coding)? | | |
| Atau cukup hardcoded dulu, nanti update di versi 2? | | |

**Decision:**
```
[ Tulis keputusan final di sini setelah diskusi ]
```

---

#### B. Daily Material Update

| Pertanyaan | Jawaban | Decision |
|------------|---------|----------|
| Apakah production **wajib** input setiap hari? Atau bisa **bulk input** di akhir minggu? | | |
| Kalau wajib harian, apa **konsekuensinya** kalau tidak submit? | | |
| Apakah ada field "alasan keterlambatan submit"? | | |

**Decision:**
```
[ Tulis keputusan final di sini setelah diskusi ]
```

---

#### C. Approval Flow

| Pertanyaan | Jawaban | Decision |
|------------|---------|----------|
| Apakah HO perlu approve **setiap perubahan** (misalnya production mau tambah material di tengah jalan)? | | |
| Atau production punya **budget tolerance** (misal +10% boleh tanpa approve)? | | |
| Siapa saja yang berhak approve? (1 orang? Multi-level approval?) | | |

**Decision:**
```
[ Tulis keputusan final di sini setelah diskusi ]
```

---

#### D. Notification

| Pertanyaan | Jawaban | Decision |
|------------|---------|----------|
| Real-time notification perlu **seberapa urgent**? | | |
| Apakah cukup **in-app notification**? Atau perlu WhatsApp/email juga? | | |
| Jika pakai WhatsApp, apakah pakai **WhatsApp Business API** atau cukup template message? | | |
| Jam berapa cutoff time untuk notification? (misal: jangan kirim notif jam 10 malam) | | |

**Decision:**
```
[ Tulis keputusan final di sini setelah diskusi ]
```

---

#### E. Mobile vs Desktop

| Pertanyaan | Jawaban | Decision |
|------------|---------|----------|
| Production di site kemungkinan besar pakai **HP** atau **laptop**? | | |
| Apakah sistem perlu **mobile-first** untuk role Production? | | |
| Apakah perlu **offline mode** (kalau internet site putus)? | | |
| Apakah karyawan site mendapatkan **SOP baru** untuk flow sistem? | | |

**Decision:**
```
[ Tulis keputusan final di sini setelah diskusi ]
```

---

### Decision Matrix: Must-Have vs Nice-to-Have

| Feature | Business Value | User Impact | Complexity | Priority |
|---------|----------------|-------------|------------|----------|
| Job creation & tracking | | | | |
| Material tracking harian | | | | |
| Quotation calculator | | | | |
| Approval workflow | | | | |
| Real-time notification | | | | |
| Mobile optimization | | | | |
| Offline mode | | | | |
| WhatsApp integration | | | | |
| Dashboard analytics | | | | |

**Scoring:**
- Business Value: 1 (Low) - 5 (High)
- User Impact: 1 (Low) - 5 (High)
- Complexity: 1 (Simple) - 5 (Very Complex)
- Priority: HIGH / MEDIUM / LOW

---

### Action Items — Fase Ideate

- [ ] **Jawab semua pertanyaan kritis** di section A-E
- [ ] **Isi Decision Matrix** untuk prioritas fitur
- [ ] **Challenge assumption:** Untuk setiap fitur, tanya "apakah ini cara paling simpel?"
- [ ] **Alternative brainstorm:** Kalau X terlalu kompleks, apa alternatifnya?
- [ ] **Dokumentasi keputusan** di kolom Decision

**Target Completion:** [Tanggal]

---

## FASE 4: PROTOTYPE

### Tujuan
Buat **visual prototype** untuk validate flow sebelum coding. Ini bukan soal cantik, tapi soal **flow yang masuk akal**.

---

### Flow yang Perlu Di-Prototype

#### 1. HO Create Job

**Wireframe:**
```
┌─────────────────────────────────────┐
│  Create New Job                     │
├─────────────────────────────────────┤
│                                     │
│  Customer Name: [____________]      │
│  Equipment Type: [▼ Dropdown]       │
│  Serial Number: [____________]      │
│  Component: [▼ Dropdown]            │
│  Site Location: [▼ Dropdown]        │
│  Priority: [▼ Dropdown]             │
│  Customer Deadline: [📅 Date]       │
│  Attachment: [📎 Upload]            │
│                                     │
│  Material Allocation:               │
│  ┌─────────────────────────────┐   │
│  │ Kawat Las   | 3 roll  [+][-]│   │
│  │ Kuningan    | 12 btg [+][-]│   │
│  └─────────────────────────────┘   │
│                                     │
│  Notes: [___________________]       │
│                                     │
│  [Cancel]  [Save as Draft] [Submit]│
└─────────────────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah field-field ini cukup? Ada yang kurang?
- Apakah urutan field sudah logis?
- Apakah material allocation perlu di sini atau nanti saja?

---

#### 2. Production Terima Job

**Wireframe (Mobile View):**
```
┌─────────────────────────┐
│ 🔔 Notifications        │
│ ━━━━━━━━━━━━━━━━━━━━━━ │
│ [NEW] Job #001          │
│ Excavator - Balikpapan  │
│ Deadline: 15 Jan 2025   │
│ 🔴 HIGH Priority        │
│ [View Details]          │
│ ─────────────────────── │
│ Job #002                │
│ Dozer - Jakarta         │
│ Deadline: 20 Jan 2025   │
│ 🟢 LOW Priority         │
│ [View Details]          │
└─────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah info yang ditampilkan cukup?
- Apakah priority perlu warna/icon?
- Apakah sorting by deadline atau by priority?

---

#### 3. Production Input Estimasi

**Wireframe (Mobile View):**
```
┌─────────────────────────────┐
│ Job #001 - Estimation       │
├─────────────────────────────┤
│ Estimated Completion:       │
│ [📅 Select Date]            │
│                             │
│ Shift Plan:                 │
│ ○ 1 Shift  ● 2 Shift        │
│                             │
│ Man Power: [3] orang        │
│                             │
│ Material Needed:            │
│ ┌─────────────────────────┐ │
│ │ Kawat Las | 2.5 roll    │ │
│ │ Kuningan  | 10 btg      │ │
│ │ [+ Add Material]        │ │
│ └─────────────────────────┘ │
│                             │
│ Notes:                      │
│ [___________________]       │
│                             │
│ [Cancel] [Submit Estimation]│
└─────────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah input material cukup simple?
- Apakah perlu field tambahan (misal: estimated cost)?

---

#### 4. HO Review Estimasi

**Wireframe:**
```
┌──────────────────────────────────────┐
│ Job #001 - Review Estimation         │
├──────────────────────────────────────┤
│ 📋 Job Info                          │
│   Customer: PT ABC                   │
│   Equipment: Excavator 320D          │
│   Site: Balikpapan                   │
│                                      │
│ 📊 Production Estimation             │
│   Completion: 20 Jan 2025 (5 days)  │
│   Shift: 2 Shift                     │
│   Man Power: 3 orang                 │
│                                      │
│ 📦 Material Request                  │
│   Kawat Las: 2.5 roll (Allocated: 3)│
│   Kuningan: 10 btg (Allocated: 12)  │
│                                      │
│ 💬 Notes from Production:            │
│   "Butuh tambahan 1 orang untuk..."  │
│                                      │
│ ─────────────────────────────────────│
│ HO Review:                           │
│ [__________________________]         │
│                                      │
│ [❌ Reject] [✅ Approve]             │
└──────────────────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah info comparison (request vs allocated) perlu?
- Apakah perlu lihat history job serupa?

---

#### 5. Production Daily Update

**Wireframe (Mobile View - Simplified):**
```
┌───────────────────────────┐
│ Daily Material Update     │
│ Job #001                  │
├───────────────────────────┤
│ Date: [📅 Today]          │
│                           │
│ Material Used Today:      │
│                           │
│ Kawat Las                 │
│ Used: [0.5] roll          │
│ For: [____________]       │
│                           │
│ [+ Add More Material]     │
│                           │
│ 📸 Photo (optional)       │
│ [Upload]                  │
│                           │
│ Notes:                    │
│ [______________]          │
│                           │
│ [Cancel] [Submit Update]  │
└───────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah ini cukup simple untuk input harian?
- Apakah photo perlu mandatory atau optional?
- Apakah perlu "quick submit" untuk repeat material?

---

#### 6. Quotation Calculator

**Wireframe:**
```
┌──────────────────────────────────────┐
│ Quotation Calculator                 │
├──────────────────────────────────────┤
│ Customer: [_______________]          │
│ Site Location: [▼ Dropdown]          │
│                                      │
│ Hole Details:                        │
│ ┌─────────────────────────────────┐  │
│ │ Qty │ Bore Size │ Price/Hole    │  │
│ ├─────┼───────────┼───────────────┤  │
│ │ 5   │ 5 mm      │ Rp 750,000    │  │
│ │ 3   │ 8 mm      │ Rp 900,000    │  │
│ │ [+ Add Row]                     │  │
│ └─────────────────────────────────┘  │
│                                      │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│ Subtotal:         Rp 6,450,000       │
│ Mobilization:     Rp 2,000,000       │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ │
│ GRAND TOTAL:      Rp 8,450,000       │
│                                      │
│ [Save] [Create Job from This Quote]  │
└──────────────────────────────────────┘
```

**Pertanyaan untuk validate:**
- Apakah perhitungan real-time atau manual calculate?
- Apakah mobilization fee auto atau manual input?

---

### Tools untuk Prototype

Pilih salah satu (atau kombinasi):

| Tool | Pro | Con | Rekomendasi |
|------|-----|-----|-------------|
| **Figma** | Collaborative, bisa interactive prototype | Learning curve | ✅ Best untuk serious project |
| **Excalidraw** | Cepat, simple, free | Tidak interactive | ✅ Best untuk wireframe awal |
| **Pen & Paper** | Paling cepat | Tidak bisa share remote | ✅ Best untuk brainstorming |
| **PowerPoint** | Familiar, bisa animasi | Tidak professional | ⚠️ OK untuk internal only |

---

### Action Items — Fase Prototype

- [ ] **Pilih tool** untuk wireframe
- [ ] **Buat wireframe** untuk 6 flow di atas
- [ ] **Review internal** — apakah flow sudah masuk akal?
- [ ] **Prepare untuk user testing** (siapkan skenario)

**Target Completion:** [Tanggal]

---

## FASE 5: TEST

### Tujuan
Validate prototype dengan **user real** sebelum coding. Cari **red flags** di UX flow.

---

### User Testing Protocol

#### Persiapan

**Participant:**
- [ ] 2 orang HO
- [ ] 2 orang Production
- [ ] (Optional) 1 orang Supervisor/Manager

**Skenario Testing:**

1. **Skenario HO:**
   - "Customer tanya harga 10 lubang bore size 5mm di Balikpapan. Tolong buat quotation."
   - "Ada quotation yang disetujui customer. Tolong buat job dari quotation itu."
   - "Ada estimasi dari production yang perlu di-review. Tolong approve/reject."

2. **Skenario Production:**
   - "Ada job baru dari HO. Tolong input estimasi."
   - "Hari ini pakai 0.5 roll kawat las untuk job #001. Tolong update."
   - "Job #001 sudah selesai. Tolong submit completion report."

---

#### Cara Testing

**DO:**
✅ Biarkan user explore sendiri  
✅ Observasi di mana mereka stuck  
✅ Catat setiap pertanyaan mereka  
✅ Minta mereka **thinking aloud** (ngomong apa yang mereka pikirkan)  

**DON'T:**
❌ Jangan explain cara pakainya  
❌ Jangan defend design kita  
❌ Jangan interrupt mereka  
❌ Jangan bilang "harusnya kamu..."  

---

#### Checklist Observation

| Aspek | ✅ Good | ⚠️ Issue | 🚨 Red Flag |
|-------|---------|----------|-------------|
| User paham tanpa explain | | | |
| User tidak bertanya "tombol ini untuk apa?" | | | |
| User selesaikan task < 2 menit | | | |
| User tidak stuck di tengah flow | | | |
| User bilang "ini gampang ya" | | | |

---

#### Red Flags yang Perlu Dicari

🚨 **Critical Issues:**
- User tidak tahu harus klik apa
- User klik button yang salah berulang kali
- User bilang "saya bingung ini buat apa"
- User skip step penting karena tidak terlihat
- User bilang "ini ribet ya"

⚠️ **Medium Issues:**
- User perlu waktu > 5 detik untuk decide
- User ragu-ragu sebelum klik button
- User tanya "apa bedanya A dan B?"

✅ **Good Signs:**
- User selesaikan task tanpa bantuan
- User bilang "oh ini kayak [app familiar]"
- User suggest improvement yang reasonable

---

#### Template Feedback

```
User: [Nama] - [Role]
Tanggal: [DD/MM/YYYY]
Skenario: [Skenario yang ditest]

Flow yang ditest:
1. [Flow 1]
2. [Flow 2]

Observation:
- Stuck di step: 
- Pertanyaan yang diajukan:
- Kesalahan yang terjadi:
- Waktu completion:

Feedback langsung dari user:
"Quote feedback di sini"

Action items:
- [ ] Fix: 
- [ ] Improve:
- [ ] Consider:
```

---

### Action Items — Fase Test

- [ ] **Schedule user testing** dengan 4-5 orang
- [ ] **Prepare prototype** yang bisa di-interact (Figma/clickable)
- [ ] **Siapkan skenario** realistis
- [ ] **Lakukan testing** (1 user = 30 menit max)
- [ ] **Dokumentasi semua feedback**
- [ ] **Identify pattern** — issue apa yang muncul berulang?
- [ ] **Revisi prototype** berdasarkan feedback
- [ ] **Re-test** (kalau ada perubahan major)

**Target Completion:** [Tanggal]

---

## NEXT STEPS AFTER DESIGN THINKING

Setelah 5 fase di atas selesai, baru masuk ke:

1. **Tech Stack Decision**
   - Frontend: React? Vue? Next.js?
   - Backend: Node.js? Laravel? Django?
   - Database: PostgreSQL? MySQL? MongoDB?
   - Hosting: AWS? GCP? VPS?

2. **Database Design**
   - ERD (Entity Relationship Diagram)
   - Table structure
   - Relationships
   - Indexes

3. **API Design**
   - Endpoint list
   - Request/response structure
   - Authentication flow

4. **Development Sprint Planning**
   - Sprint 1: Core features
   - Sprint 2: Integration
   - Sprint 3: Testing & refinement

5. **Testing Strategy**
   - Unit testing
   - Integration testing
   - User acceptance testing (UAT)

---

## TIMELINE ESTIMASI

| Fase | Duration | Target Completion |
|------|----------|-------------------|
| Empathize (Wawancara) | 1 minggu | [Tanggal] |
| Define (Prioritization) | 3 hari | [Tanggal] |
| Ideate (Decision Making) | 3 hari | [Tanggal] |
| Prototype (Wireframe) | 1 minggu | [Tanggal] |
| Test (User Testing) | 1 minggu | [Tanggal] |
| **Total Design Thinking** | **~3-4 minggu** | [Tanggal] |

---

## STAKEHOLDER SIGN-OFF

Sebelum masuk development, pastikan semua stakeholder approve:

- [ ] **User (HO)** — "Ya, ini solve masalah kami"
- [ ] **User (Production)** — "Ya, ini bisa kami pakai di lapangan"
- [ ] **Business Owner** — "Ya, ini worth untuk di-invest"
- [ ] **Tech Lead** — "Ya, ini feasible untuk dibangun"

---

## APPENDIX: RESOURCES

### Templates
- [User Interview Template](link)
- [Wireframe Template](link)
- [User Testing Protocol](link)

### Tools
- **Figma:** https://figma.com
- **Excalidraw:** https://excalidraw.com
- **Miro:** https://miro.com (untuk brainstorming)
- **Notion:** https://notion.so (untuk dokumentasi)

### Reading
- Design Thinking by IDEO
- Don't Make Me Think by Steve Krug
- The Lean Startup by Eric Ries

---

**Last Updated:** [Tanggal]  
**Next Review:** [Tanggal]
