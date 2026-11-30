# 02b. Panduan Memahami Hasil Design Toolkit COBIT 2019 & Penentuan Ruang Lingkup Final
## Audit Sistem Informasi — Poliklinik Pelayaran Surabaya

> **Untuk siapa dokumen ini?** Dokumen ini disusun khusus sebagai panduan belajar dari nol agar kamu dan anggota kelompok benar-benar memahami arti angka-angka di dalam file Excel `COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx`, tahu cara menjelaskannya ke dosen, dan tahu keputusan apa yang harus diambil selanjutnya.

---

## BAGIAN 1: GAMBARAN UMUM (KONSEP DASAR DARI NOL)

### 1.1 Sebenarnya, Apa Fungsi Excel *Design Toolkit* Ini?
Bayangkan *framework* **COBIT 2019** sebagai sebuah buku panduan medis yang punya **40 jenis pemeriksaan** (disebut *Governance and Management Objectives* atau **GMO**).

Kita tidak mungkin mengaudit seluruh 40 proses tersebut di Poliklinik Pelayaran Surabaya karena waktunya terbatas dan tidak semua proses relevan dengan kondisi klinik kecil (23 staf). Oleh karena itu, kita butuh alat "saringan" yang objektif—bukan asal tebak.

Alat saringan resmi itulah yang disebut **COBIT 2019 Design Toolkit**. Cara kerjanya sederhana:
1. Kita memasukkan **kondisi dan masalah nyata Poliklinik** ke dalam 10 faktor penentu (*Design Factors* / DF1 sampai DF10).
2. Excel akan menghitung otomatis menggunakan rumus bawaan ISACA.
3. Excel mengeluarkan **peringkat 40 proses**, dari yang paling mendesak (skor tinggi) sampai yang kurang mendesak (skor rendah/negatif).

### 1.2 Jangan Tertukar: *Design Factor* vs *Capability Level*
Ini adalah kesalahan yang paling sering ditanyakan dosen saat bimbingan atau sidang:

- **Design Factor (Tahap kita sekarang):** Tujuannya **memilih proses apa saja yang akan diaudit** dan menentukan **targetnya**. Nilai di sini *bukan* nilai rapor Poliklinik.
- **Capability Level (Tahap Dzaki & Fadhoil nanti):** Tujuannya **mengukur nilai rapor asli Poliklinik** (dari Level 0 sampai Level 5) pada proses yang sudah kita pilih tadi, menggunakan kuesioner dan bukti (*evidence*).

### 1.3 Arti Istilah Penting di Dalam File Excel
Agar tidak bingung saat membuka file Excel, pahami 5 istilah ini:

| Istilah di Excel | Arti dalam Bahasa Sederhana |
|---|---|
| **Step 2 Summary (Initial Scope)** | Hasil saringan **tahap awal** yang hanya menghitung 4 faktor utama (DF1–DF4: Strategi, Tujuan, Risiko, dan Masalah TI). |
| **Step 3 Summary (Refined Scope)** | Hasil saringan **tahap akhir** setelah disempurnakan dengan 6 faktor tambahan (DF5–DF10: Ancaman, Regulasi, Peran TI, Pengadaan, Metode Pengembangan, dan Adopsi Teknologi). **Ini acuan utama kita.** |
| **Relative Importance (Skor)** | Angka tingkat prioritas hasil hitungan Excel. Skor **positif** (misal 50, 60, 70) berarti proses ini jauh lebih penting dari standar rata-rata untuk Poliklinik. Skor **negatif** (misal -10, -25) *bukan* berarti prosesnya buruk, melainkan kurang prioritas untuk diaudit sekarang. |
| **Ambang Batas (Threshold)** | Aturan umum COBIT 2019: proses dengan skor ≥ 75 disarankan target **Level 4**, skor ≥ 50 disarankan target **Level 3**, skor ≥ 25 disarankan target **Level 2**, dan skor < 25 cukup **Level 1**. |
| **Target Capability Level (To-Be)** | Standar kematangan proses yang seharusnya dicapai oleh Poliklinik agar masalahnya teratasi. |

---

## BAGIAN 2: CARA MEMBACA FILE EXCEL HASIL ISIAN

Saat kamu membuka `COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx`:

- **Sheet yang berisi input kita:** `DF1`, `DF2`, `DF3`, `DF4`, `DF5`, `DF6`, `DF7`, `DF8`, `DF9`, `DF10`. Semua sel input di sini sudah diisi berdasarkan hasil wawancara terbaru Poliklinik.
- **Sheet yang JANGAN diubah:** `DF1map` sampai `DF10map`. Ini adalah rumus bobot resmi dari ISACA.
- **Sheet yang wajib kamu lihat dan *screenshot* untuk laporan:**
  - `Step2 Summary` (grafik ruang lingkup awal).
  - `Step 3 Summary` (grafik ruang lingkup akhir setelah *refinement*).
  - `Canvas` (ringkasan papan desain tata kelola).

### Ringkasan Singkat Mengapa Input DF1–DF11 Kita Seperti Itu

| Faktor | Inti Kondisi Poliklinik | Input Utama yang Dimasukkan |
|---|---|---|
| **DF1 (Strategi)** | Utamanya melayani pasien dengan stabil, tapi anggaran terbatas. | *Client Service/Stability* (5), *Cost Leadership* (4). |
| **DF2 (Tujuan)** | Kepatuhan regulasi kesehatan, pelayanan pasien, dan layanan tidak boleh berhenti. | EG03, EG05, EG06 (5); efisiensi & kepatuhan internal (4). |
| **DF3 (Risiko)** | Risiko tertinggi ada pada integrasi RME, pengelolaan data pasien, dan kepatuhan regulasi. Gangguan aplikasi jarang terjadi (2) dengan dampak sedang (3). Belum pernah ada serangan siber (1). | Arsitektur TI (4 × 4 = 16), Data (4 × 4 = 16), *Noncompliance* (5 × 3 = 15), Vendor/Biaya/SDM IT (4 × 3 = 12). |
| **DF4 (Masalah TI)** | Mencerminkan 6 *pain points* hasil wawancara. | Skor 3 (*Serious Issue*) pada insiden TI, vendor, regulasi/RME, keterbatasan SDM IT, model TI kompleks, biaya tinggi, dan integrasi data. |
| **DF5 (Ancaman)** | Belum pernah mengalami serangan siber, *malware*, atau kebocoran data. | *Normal* (100%), *High* (0%). |
| **DF6 (Kepatuhan)** | Wajib patuh pada aturan RME Kemenkes, UU PDP, dan regulasi Kemenhub. | *High* (80%), *Normal* (20%), *Low* (0%). |
| **DF7 (Peran TI)** | Operasional harian sangat bergantung pada sistem TI. | *Factory* (5), *Support* (3). |
| **DF8 (Pengadaan)** | Campuran seimbang antara server lokal Poltekpel, vendor/Pusdatin, dan *cloud*. | *Insourced* (35%), *Outsourcing* (35%), *Cloud* (30%). |
| **DF9 (Pengembangan)** | Tim IT Poltekpel membangun sistem secara terstruktur dan berurutan. | *Traditional* (90%), *Agile* (10%). |
| **DF10 (Adopsi)** | Lambat ganti teknologi karena keterbatasan anggaran. | *Slow Adopter* (80%), *Follower* (20%). |
| **DF11 (Ukuran)** | Unit kecil dengan 23 tenaga kerja (tidak ada *sheet* di Excel, ditulis deskriptif di laporan). | Skala Kecil (*Small Enterprise*). |

---

## BAGIAN 3: PENJELASAN KHUSUS HASIL TOOLKIT POLIKLINIK PELAYARAN SURABAYA

Setelah seluruh 10 faktor dimasukkan, Excel menyaring 40 proses COBIT 2019 dan menghasilkan **8 proses teratas yang bernilai positif** pada tahap akhir (*Step 3 Summary*):

| Peringkat | Kode & Nama Objective | Skor Awal (Step 2) | Skor Akhir (Step 3) | Rekomendasi Target Capability |
|---:|---|---:|---:|---|
| **1** | **MEA03** — Managed Compliance with External Requirements | 70 | **70** | **Level 3** |
| **2** | **EDM03** — Ensured Risk Optimization | 55 | **60** | **Level 3** |
| **3** | **DSS05** — Managed Security Services | 40 | **50** | **Level 3** |
| 4 | **EDM05** — Ensured Stakeholder Engagement | 30 | 20 | Level 1 |
| 5 | **APO13** — Managed Security | 50 | 20 | Level 1 |
| 6 | **EDM04** — Ensured Resource Optimization | 55 | 10 | Level 1 |
| 7 | **DSS04** — Managed Continuity | 30 | 10 | Level 1 |
| 8 | **MEA04** — Managed Assurance | -5 | 10 | Level 1 |

### 3.1 Bedah 3 "Pemenang Utama" (Skor ≥ 50)
Secara aturan resmi COBIT 2019, ada **3 proses utama** yang langsung menonjol dan direkomendasikan mencapai **Target Capability Level 3**:

1. **MEA03 — Managed Compliance with External Requirements (Skor 70)**
   - **Arti sederhananya:** Bagaimana Poliklinik memastikan semua sistem TI dan pengelolaan datanya mematuhi aturan hukum/regulasi dari luar.
   - **Kenapa keluar nomor 1?** Karena Poliklinik punya kewajiban kepatuhan tinggi (DF6 = 80% *High*), terutama terkait integrasi **RME Kemenkes** (Trustmedis yang belum terintegrasi), perlindungan data pribadi pasien (**UU PDP**), dan regulasi **Kemenhub/Pusdatin**.

2. **EDM03 — Ensured Risk Optimization (Skor 60)**
   - **Arti sederhananya:** Bagaimana pimpinan (Kepala Unit / Poltekpel) mengenali, mengelola, dan menekan risiko TI agar tidak merugikan pelayanan.
   - **Kenapa keluar nomor 2?** Karena Poliklinik menghadapi banyak risiko struktural (DF3 & DF4): ketergantungan penuh pada pihak ketiga (vendor Trustmedis tanpa *maintenance*, Pusdatin, bank BTN), keterbatasan anggaran *upgrade*, tidak punya tim IT sendiri, serta risiko data pasien saat sistem *error*.

3. **DSS05 — Managed Security Services (Skor 50)**
   - **Arti sederhananya:** Bagaimana layanan keamanan teknis dijalankan sehari-hari untuk melindungi sistem dan data informasi.
   - **Kenapa keluar nomor 3 (meski belum pernah kena serangan siber)?** Ini pertanyaan bagus kalau nanti ditanya dosen! Jawabannya: Meskipun DF5 (*Threat Landscape*) kita *Normal*, data yang dikelola Poliklinik adalah **rekam medis pasien yang sangat rahasia** dan diatur ketat oleh regulasi (DF6 *High*). Selain itu, detail teknis hak akses, *login*, *logging*, dan *backup* di Poliklinik belum terdokumentasi dengan jelas, sehingga layanan keamanannya tetap menjadi prioritas tinggi.

### 3.2 Kenapa Proses Lain Seperti DSS04 Turun Skornya?
Perhatikan **DSS04 (Managed Continuity / Keberlangsungan Layanan saat Gangguan)**.
- Pada tahap awal (*Step 2*), skornya cukup bagus (30) karena adanya masalah sistem *error* yang memaksa pelayanan manual tanpa nomor RM.
- Pada tahap akhir (*Step 3*), skornya turun menjadi 10 karena faktor kepatuhan regulasi (DF6) dan metode tradisional/adopsi lambat (DF9–DF10) mendorong bobot lebih besar ke area kepatuhan (MEA03) dan keamanan (DSS05), serta frekuensi gangguan di Poliklinik tergolong jarang.

---

## BAGIAN 4: LANGKAH SELANJUTNYA — APA YANG HARUS KAMU LAKUKAN?

Sekarang posisi kita berada di perbatasan antara **Checkpoint 3** dan **Checkpoint 4** (tahap akhir tugas Jonatan sebelum oper bola ke Dzaki). Berikut urutan yang harus kamu lakukan:

1. **Buka dan Cek File Excel di Komputer Kamu:**
   - Buka `COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx` menggunakan Microsoft Excel.
   - Klik *sheet* `Step2 Summary`, `Step 3 Summary`, dan `Canvas` untuk memastikan semua grafik batang otomatis muncul dengan rapi.
2. **Diskusi Singkat dengan Kelompok (Jonatan, Dzaki, Fadhoil, Balqis):**
   - Tunjukkan tabel 3 proses teratas di atas.
   - **Putuskan 2 hal penting:**
     1. **Final Scope:** Proses (GMO) mana saja yang resmi akan kita audit? (Pilih salah satu opsi di Bagian 5 di bawah).
     2. **Target Capability Level (To-Be):** Apakah target kita mengikuti rekomendasi Excel (**Level 3**) untuk proses utama tersebut?
3. **Kunci Keputusan dan Serahkan ke Dzaki:**
   - Setelah kelompok sepakat, kamu serahkan daftar **Final Scope** dan **Target To-Be** tersebut ke **Dzaki**.
   - Dzaki akan langsung membuat instrumen kuesioner khusus untuk proses-proses yang dipilih itu saja (bukan semua 40 proses).

---

## BAGIAN 5: PILIHAN KEPUTUSAN RUANG LINGKUP FINAL (OPSI UNTUK KELOMPOK)

Kamu dan kelompok punya **3 pilihan (opsi)** untuk menentukan ruang lingkup final audit. Pilih yang paling realistis dengan waktu dan tenaga tim:

### Opsi A: Fokus 3 Proses Utama Sesuai Toolkit (Paling Aman & Direkomendasikan)
- **Proses yang diaudit:** **MEA03**, **EDM03**, dan **DSS05**.
- **Target Capability Level:** **Level 3** untuk ketiganya.
- **Kelebihan:**
  - 100% objektif mengikuti hasil murni *COBIT 2019 Design Toolkit* (semua proses dengan skor ≥ 50).
  - Sangat mudah dipertanggungjawabkan ke dosen karena tidak ada unsur "pilih-pilih sendiri".
  - Beban kerja **Dzaki** (membuat kuesioner & cari bukti) dan **Fadhoil** (menghitung NPLF & *Gap Analysis*) sangat ideal dan tidak terlalu berat (3 proses adalah standar paling umum di paper audit COBIT 2019, sama seperti paper rujukan JUTIF 2022 yang juga mengambil 3 proses).
- **Kekurangan:**
  - Masalah operasional harian seperti aplikasi antrean *error* dan prosedur manual tanpa nomor RM tidak diaudit secara spesifik di domain operasional (DSS04), melainkan dibahas lewat sudut pandang risiko (EDM03) dan kepatuhan data (MEA03).

### Opsi B: Kombinasi 4 Proses (3 Utama + 1 Operasional)
- **Proses yang diaudit:** **MEA03**, **EDM03**, **DSS05**, ditambah **DSS04 (Managed Continuity)**.
- **Target Capability Level:** Level 3 untuk MEA03, EDM03, DSS05; serta Level 2 atau 3 untuk DSS04 (dengan catatan justifikasi khusus).
- **Kelebihan:**
  - Seluruh cerita masalah Poliklinik—mulai dari regulasi RME, risiko vendor/biaya, keamanan rekam medis, hingga pelayanan manual saat sistem *error*—tercakup secara langsung.
- **Kekurangan:**
  - Beban pembuatan kuesioner, wawancara lanjutan, pengumpulan bukti (*evidence*), dan perhitungan NPLF bertambah sekitar 30%.
  - Kamu dan Balqis harus menuliskan alasan akademik yang kuat di laporan mengenai mengapa **DSS04** (yang skor akhirnya hanya 10) tetap dimasukkan ke dalam ruang lingkup audit.

### Opsi C: Meninjau Ulang Skor Input DF Sebelum Mengunci Scope
- **Kapan opsi ini dipilih?** Hanya jika kelompok merasa: *"Lho, kok yang keluar malah kepatuhan dan keamanan? Bukannya kita mau fokus bahas masalah gangguan antrean, payment error, dan vendor Trustmedis?"*
- **Tindakan:** Mengecek ulang nilai di Excel—misalnya mengonfirmasi ke narasumber apakah kepatuhan regulasi benar-benar 80% *High* (DF6), atau apakah dampak/frekuensi gangguan operasional di DF3 sebenarnya lebih tinggi—lalu melihat apakah proses seperti **DSS02**, **DSS04**, atau **APO10** naik ke peringkat atas.
- **Peringatan:** Perubahan skor DF **wajib** berdasarkan fakta/konfirmasi narasumber, tidak boleh diubah asal-asalan hanya demi memunculkan proses tertentu.

---

## BAGIAN 6: CHECKLIST PENYELESAIAN TUGAS JONATAN (HANDOFF KE TIM)

Gunakan daftar ini untuk memastikan seluruh tugasmu (Poin 1–3) tuntas sebelum beralih membantu tahap berikutnya:

- [x] **Poin 1:** Rekap hasil wawancara awal diperbarui dengan data terbaru.
- [x] **Poin 2:** *COBIT 2019 Design Toolkit* (DF1–DF10) selesai diisi dan dihitung.
- [x] **Verifikasi Excel:** Membuka file Excel di laptop dan menyimpan *screenshot* grafik `Step2 Summary`, `Step 3 Summary`, dan `Canvas` ke folder `Output/`.
- [ ] **Poin 3 (Keputusan Kelompok):** Menyepakati **Opsi A, B, atau C** bersama Dzaki, Fadhoil, dan Balqis.
- [ ] **Serah Terima:** Memberikan daftar **Final Scope** + **Target To-Be** resmi kepada **Dzaki** (untuk pembuatan kuesioner Poin 5) dan **Fadhoil** (untuk persiapan template NPLF Poin 7).