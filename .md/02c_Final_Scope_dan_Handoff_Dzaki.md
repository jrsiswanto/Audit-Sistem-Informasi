# 02c. Penetapan Ruang Lingkup Final (Tahap 4) & Dokumen Serah Terima

## Audit Sistem Informasi — Poliklinik Pelayaran Surabaya (COBIT 2019)

| Informasi | Keterangan |
|---|---|
| **Disusun oleh** | Jonatan Risa Siswanto (Poin 2 & 3) |
| **Diserahkan kepada** | Dzaki (Poin 5 & 6 — Kuesioner & Evidence), Fadhoil (Poin 7–10 — NPLF & Gap), Balqis (Poin 11–12 — Paper) |
| **Acuan File Excel** | `COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx` |
| **Status** | Final Scope Terkunci (Menunggu *input* 2 angka *Adjustment* di *sheet* `Canvas`) |

---

## BAGIAN 1: PANDUAN MENGISI KOLOM *ADJUSTMENT* DI EXCEL (`Canvas`)

Sesuai *COBIT 2019 Design Guide* Tahap 4 (*Conclude the Governance System Design*), kita **tidak mengubah** angka input pada `DF1`–`DF10`. Penyesuaian ruang lingkup dilakukan secara resmi di *sheet* **`Canvas`**.

Buka file `COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx`, masuk ke *sheet* **`Canvas`**, lalu masukkan hanya **2 penyesuaian** berikut:

| Kode Objective | Refined Scope (Step 3) | Isi di Kolom `Adjustment` | Concluded Scope (Otomatis) | Target Capability (Otomatis) | Isi di Kolom `Reason` (Alasan Penyesuaian) |
|---|---:|---:|---:|---|---|
| **EDM03** | 60 | -40 | 20 | Level 1 (Dikeluarkan dari prioritas) | Poliklinik berskala kecil (23 staf) tanpa struktur eksekutif TI khusus; keterbatasan bukti tata kelola tingkat direksi. |
| **DSS04** | 10 | +40 | 50 | **Level 3** (Masuk prioritas utama) | Menjawab *pain point* harian paling kritis: gangguan aplikasi antrean/payment dan pelayanan manual tanpa nomor RM saat sistem *error*. |

> **Catatan:** Jangan ubah baris **MEA03** (skor tetap 70 → Level 3) dan **DSS05** (skor tetap 50 → Level 3). Setelah mengetik dua angka tersebut, simpan (*Save*) file Excel dan ambil *screenshot* tabel/grafik **`Canvas`** untuk dimasukkan ke folder `Output/` sebagai lampiran laporan.

---

## BAGIAN 2: RUANG LINGKUP FINAL (*FINAL SCOPE*) & TARGET CAPABILITY (TO-BE)

Berikut adalah **3 Governance and Management Objectives (GMO)** resmi yang disepakati sebagai ruang lingkup audit Poliklinik Pelayaran Surabaya:

| No. | Kode & Nama Objective | Skor Step 3 | Adjustment | Skor Final (`Concluded`) | Target Capability Level (To-Be) | Fokus Utama Audit di Poliklinik |
|---:|---|---:|---:|---:|---:|---|
| 1 | **MEA03** — *Managed Compliance with External Requirements* | 70 | 0 | 70 | **Level 3** | Kepatuhan terhadap regulasi eksternal: integrasi RME Kemenkes (Trustmedis vs Transmedic), UU PDP, dan ketentuan Kemenhub. |
| 2 | **DSS05** — *Managed Security Services* | 50 | 0 | 50 | **Level 3** | Keamanan layanan harian, autentikasi & hak akses rekam medis pasien, keamanan jaringan/endpoint, serta pencatatan aktivitas (*logging*). |
| 3 | **DSS04** — *Managed Continuity* | 10 | +40 | 50 | **Level 3** | Keberlangsungan pelayanan saat sistem gangguan (antrean Wi-Fi/*bug*, sinkronisasi payment BTN, prosedur manual tanpa nomor RM, serta *backup/recovery*). |

---

## BAGIAN 3: JUSTIFIKASI AKADEMIK RESMI (SIAP SALIN KE PAPER)

*Bagian ini dapat langsung digunakan oleh **Balqis** pada Bab 3 (Hasil dan Pembahasan — Penentuan Ruang Lingkup Audit) untuk menjawab potensi pertanyaan dosen:*

> Berdasarkan hasil perhitungan *COBIT 2019 Design Toolkit* pada Tahap 3 (*Refined Scope*), terdapat tiga *objective* yang melampaui ambang batas prioritas (≥ 50) dengan rekomendasi *Target Capability Level* 3, yaitu **MEA03** (70), **EDM03** (60), dan **DSS05** (50). Namun, pada Tahap 4 (*Conclude the Governance System Design*), auditor melakukan penyesuaian (*adjustment*) ruang lingkup dengan mengecualikan **EDM03** (*Ensured Risk Optimization*) dan memasukkan **DSS04** (*Managed Continuity*) sebagai *objective* prioritas ketiga dengan target *Capability Level* 3.
>
> Penyesuaian ini didasarkan pada tiga pertimbangan objektif sesuai karakteristik organisasi:
> 1. **Skala dan Struktur Organisasi (DF11):** Poliklinik Pelayaran Surabaya merupakan unit pelayanan skala kecil (23 tenaga kerja) di bawah Politeknik Pelayaran Surabaya yang tidak memiliki struktur dewan eksekutif TI maupun tim IT internal. Oleh karena itu, aktivitas domain *Evaluate, Direct, and Monitor* (**EDM03**) yang berfokus pada tata kelola tingkat direksi/pimpinan puncak tidak realistis untuk diuji kecukupan buktinya di tingkat unit poliklinik.
> 2. **Kesesuaian dengan Permasalahan Operasional Harian (*Pain Points*):** Permasalahan paling nyata yang dirasakan langsung oleh staf dan pasien adalah terganggunya kelancaran layanan harian saat aplikasi mengalami kendala—meliputi gangguan jaringan Wi-Fi dan *bug* pada aplikasi antrean, ketidaksinkronan status pembayaran bank BTN, serta prosedur layanan manual yang mengakibatkan pasien tidak memperoleh nomor rekam medis. Permasalahan tersebut secara langsung berada di bawah cakupan **DSS04** (*Managed Continuity*).
> 3. **Keseimbangan dan Ketercapaian Audit:** Kombinasi **MEA03**, **DSS05**, dan **DSS04** menjaga jumlah ruang lingkup tetap proporsional (3 *objective*, selaras dengan struktur studi rujukan Sodik & Nugraheni, 2022) sekaligus mencakup tiga pilar kritis poliklinik: kepatuhan regulasi RME, perlindungan data pasien, dan keberlangsungan operasional pelayanan.

---

## BAGIAN 4: DOKUMEN SERAH TERIMA (*HANDOFF*) UNTUK DZAKI & FADHOIL

Dokumen ini menjadi dasar resmi bagi **Dzaki** untuk menyusun instrumen kuesioner (Poin 5) dan mengumpulkan *evidence* (Poin 6), serta bagi **Fadhoil** untuk menyiapkan *template* perhitungan NPLF (Poin 7).

### 4.1 Daftar *Management Practices* Resmi COBIT 2019 yang Harus Dibuatkan Kuesioner

Dzaki wajib mengambil daftar *Process Activities* resmi (Level 1) dan *Generic Practices* (Level 2 & Level 3) dari buku *COBIT 2019 Framework: Governance and Management Objectives* untuk setiap *Management Practice* di bawah ini:

#### A. MEA03 — *Managed Compliance with External Requirements* (4 Practices)
| Kode | Management Practice Resmi COBIT 2019 | Keterkaitan dengan Poliklinik |
|---|---|---|
| **MEA03.01** | *Identify external compliance requirements* | Identifikasi kewajiban RME Kemenkes (Permenkes 24/2022), UU PDP, dan aturan Kemenhub/Pusdatin. |
| **MEA03.02** | *Optimize response to external requirements* | Penyesuaian SOP internal dan pengajuan *upgrade* Trustmedis/komplain Transmedic agar patuh regulasi. |
| **MEA03.03** | *Confirm external compliance* | Pengecekan berkala apakah pengelolaan data pasien dan sistem sudah memenuhi aturan eksternal. |
| **MEA03.04** | *Obtain assurance of external compliance* | Laporan kepatuhan atau evaluasi/audit eksternal maupun internal Poltekpel terkait RME dan data. |

#### B. DSS05 — *Managed Security Services* (7 Practices)
| Kode | Management Practice Resmi COBIT 2019 | Keterkaitan dengan Poliklinik |
|---|---|---|
| **DSS05.01** | *Protect against malicious software* | Perlindungan komputer klinik dan server aplikasi dari virus/*malware*. |
| **DSS05.02** | *Manage network and connectivity security* | Keamanan jaringan Wi-Fi dan koneksi ke sistem perbankan/Pusdatin. |
| **DSS05.03** | *Manage endpoint security* | Keamanan perangkat komputer/laptop di meja admisi, poli, dan farmasi. |
| **DSS05.04** | *Manage user identity and logical access* | Mekanisme *login* akun pribadi vs *sharing* akun dan pembatasan hak akses rekam medis. |
| **DSS05.05** | *Manage physical access to I&T assets* | Pengamanan fisik ruang server, perangkat jaringan, dan komputer penyimpanan data pasien. |
| **DSS05.06** | *Manage sensitive documents and output devices* | Pengamanan dokumen rekam medis cetak, resep, kuitansi manual, dan *printer* poliklinik. |
| **DSS05.07** | *Manage vulnerabilities and monitor the infrastructure for security-related events* | Pencatatan aktivitas pengguna (*logging*) dan pemantauan celah/kejadian keamanan oleh Tim IT Poltekpel. |

#### C. DSS04 — *Managed Continuity* (8 Practices)
| Kode | Management Practice Resmi COBIT 2019 | Keterkaitan dengan Poliklinik |
|---|---|---|
| **DSS04.01** | *Define the business continuity policy, objectives and scope* | Kebijakan/SOP keberlangsungan layanan saat aplikasi pendaftaran, antrean, atau payment *error*. |
| **DSS04.02** | *Maintain business resilience* | Strategi ketahanan layanan (misal cadangan koneksi selain Wi-Fi, mekanisme nomor RM cadangan). |
| **DSS04.03** | *Develop and implement a business continuity response* | Prosedur *workaround* manual (kuitansi berstempel basah, nomor antrean manual, pelaporan ke IT). |
| **DSS04.04** | *Exercise, test and review the business continuity plan (BCP) and disaster response plan (DRP)* | Uji coba/simulasi prosedur darurat saat sistem mati atau jaringan terputus. |
| **DSS04.05** | *Review, maintain and improve the continuity plans* | Pembaruan prosedur manual secara berkala berdasarkan kejadian *error* sebelumnya. |
| **DSS04.06** | *Conduct continuity plan training* | Pelatihan/sosialisasi bagi staf admisi, perawat, dan farmasi mengenai prosedur saat sistem gangguan. |
| **DSS04.07** | *Manage backup arrangements* | Mekanisme pencadangan (*backup*) dan pemulihan (*recovery*) database pasien & transaksi. |
| **DSS04.08** | *Conduct post-resumption review* | Evaluasi dan rekonsiliasi data setelah sistem kembali normal (misal input ulang pasien tanpa nomor RM dan sinkronisasi kuitansi tunai). |

---

### 4.2 Pemetaan Awal RACI ke Auditee Poliklinik Pelayaran Surabaya

Gunakan pemetaan ini sebagai dasar penentuan narasumber kuesioner dan wawancara lanjutan (sesuaikan kembali dengan tabel RACI resmi tiap *practice*):

| Objective | Peran Utama (*Accountable* / *Responsible*) di Poliklinik | Fokus Informasi yang Digali |
|---|---|---|
| **MEA03** | **Kepala Unit Poliklinik** (A) & **Tim IT Poltekpel** (R) | Kebijakan kepatuhan RME, dokumen pengajuan *upgrade* Trustmedis, komunikasi ke Pusdatin, riwayat evaluasi/audit. |
| **DSS05** | **Tim IT Poltekpel** (A/R), **Kepala Unit Poliklinik** (C/A), **Admisi & Farmasi** (R) | Hak akses akun *login*, antivirus, keamanan Wi-Fi, *logging* aktivitas, pengamanan fisik komputer & berkas RM. |
| **DSS04** | **Kepala Unit Poliklinik** (A), **Tim IT Poltekpel** (R), **Admisi & Farmasi** (R) | SOP prosedur manual saat *error*, mekanisme *backup/recovery* data, rekonsiliasi nomor RM & pembayaran tunai, penanganan insiden. |

---

### 4.3 Daftar Prioritas Bukti (*Evidence*) yang Wajib Dicari Dzaki

Selain jawaban kuesioner, Dzaki wajib meminta/mengobservasi bukti berikut (jika tidak ada, catat statusnya **"Tidak Tersedia"** untuk dijadikan temuan audit oleh Fadhoil):

1. **Untuk MEA03:**
   - SOP pengelolaan rekam medis dan kerahasiaan data pasien.
   - Bukti surat/dokumen pengajuan *upgrade* Trustmedis atau komplain fitur Transmedic ke Pusdatin.
   - Dokumen daftar regulasi eksternal yang dipatuhi atau laporan hasil evaluasi kepatuhan (jika ada).
2. **Untuk DSS05:**
   - *Screenshot* / hasil observasi halaman *login* dan daftar hak akses pengguna pada Trustmedis, Transmedic, dan SIM Poliklinik (tanpa mengekspos data pribadi pasien).
   - Bukti keberadaan antivirus/proteksi pada komputer poliklinik dan konfigurasi keamanan Wi-Fi.
   - Bukti *log* aktivitas sistem (*audit trail*) atau keterangan tertulis dari Tim IT Poltekpel.
   - Foto/observasi penyimpanan berkas rekam medis fisik dan penempatan perangkat komputer.
3. **Untuk DSS04:**
   - SOP tertulis prosedur layanan manual saat sistem/Wi-Fi mati (jika ada).
   - Contoh formulir/kuitansi pembayaran tunai berstempel basah dan buku catatan antrean/pasien manual (kosong/disensor data pasien).
   - Bukti jadwal atau dokumentasi *backup* & *recovery* database dari Tim IT Poltekpel.
   - Catatan atau *log* pelaporan gangguan (misal rekap laporan ke Tim IT Poltekpel) dan bukti proses input ulang/rekonsiliasi data setelah sistem pulih.

---

## BAGIAN 5: CHECKLIST SERAH TERIMA (JONATAN → DZAKI & FADHOIL)

- [x] Data wawancara awal diperbarui dan dirapikan.
- [x] *COBIT 2019 Design Toolkit* (DF1–DF10) selesai diisi.
- [x] Penentuan *Final Scope* (**MEA03, DSS05, DSS04**) dan *Target Capability Level* (**Level 3**) disepakati.
- [x] **Jonatan:** Memasukkan angka `-40` (EDM03) dan `+40` (DSS04) beserta alasannya di *sheet* `Canvas` Excel, lalu menyimpan *screenshot* ke folder `Output/`.
- [ ] **Dzaki:** Mulai menyusun instrumen kuesioner (Poin 5) untuk **MEA03, DSS05, dan DSS04** (Target Level 3) berdasarkan *Management Practices* di Bagian 4.1.
- [ ] **Fadhoil:** Menyiapkan *template* tabel rekapitulasi NPLF dan *Gap Analysis* (Poin 7–9) untuk **MEA03, DSS05, dan DSS04** dengan Target To-Be **Level 3**.