
# 04 — Capability Level dan Gap Analysis

## Penanggung Jawab

**Fadhoil**

### Ruang Lingkup Tugas

1. Perhitungan Capability Level As-Is.
2. Penentuan Target Capability Level To-Be.
3. Gap Analysis.
4. Penyusunan rekomendasi perbaikan berdasarkan hasil gap.

---

## 1. Tujuan Tahapan

Tahapan ini bertujuan untuk mengukur kemampuan aktual proses tata kelola dan manajemen TI pada objective yang telah ditentukan dalam ruang lingkup audit, membandingkannya dengan target, serta mengidentifikasi kesenjangan yang perlu diperbaiki.

Alur pengerjaan:

1. Menerima daftar objective dan target capability level dari hasil Design Factor.
2. Mengidentifikasi management practice dan process activities dari dokumen resmi COBIT 2019.
3. Menentukan auditee berdasarkan tabel RACI.
4. Mengumpulkan jawaban wawancara dan bukti pendukung.
5. Memberikan penilaian pada setiap aktivitas.
6. Menghitung rating NPLF dan capability level aktual.
7. Membandingkan hasil aktual dengan target.
8. Menyusun temuan dan rekomendasi perbaikan.

**Catatan:** Design Factor digunakan untuk membantu menentukan ruang lingkup dan target capability level. Pengukuran capability level aktual baru dilakukan setelah ruang lingkup dan target ditetapkan.

---

## 2. Capability Level As-Is

Capability Level As-Is merupakan tingkat kemampuan aktual suatu proses berdasarkan kondisi yang ditemukan selama audit.

Penilaian dilakukan berdasarkan:
- Wawancara dengan pihak yang bertanggung jawab.
- Pemeriksaan dokumen dan SOP.
- Observasi terhadap pelaksanaan proses.
- Pemeriksaan bukti pendukung aktivitas.

### 2.1 Sumber Penilaian

Gunakan dokumen resmi:

**COBIT 2019 Framework: Governance and Management Objectives**

Dokumen tersebut digunakan untuk memperoleh:
- Governance and Management Objective.
- Management Practice.
- Process Activities.
- Input dan Output.
- Tabel RACI.

Setiap aktivitas yang dinilai harus mengacu pada daftar process activities resmi sesuai objective yang diaudit, bukan pertanyaan bebas yang dibuat sendiri.

### 2.2 Skala Penilaian Aktivitas

| Skor | Status | Kriteria |
|---|---|---|
| 1 | Terpenuhi | Aktivitas dilakukan secara konsisten, sesuai deskripsi, dan memiliki bukti pendukung yang jelas. |
| 0,5 | Sebagian | Aktivitas dilakukan tetapi belum konsisten, belum lengkap, masih informal, atau bersifat reaktif. |
| 0 | Belum | Aktivitas tidak dilakukan atau tidak memiliki bukti pendukung. |

**Catatan metodologi:** Skor 0,5 merupakan perluasan praktis yang digunakan dalam penilaian. COBIT 2019 tidak mewajibkan skala tersebut. Penggunaan skor harus dijelaskan dalam metodologi penelitian.

### 2.3 Rumus Rating NPLF

Rating dihitung berdasarkan persentase aktivitas yang terpenuhi pada setiap level.

**Rumus:**

Rating (%) = (Jumlah skor aktivitas / Jumlah seluruh aktivitas pada level tersebut) × 100%

Contoh ilustrasi:

- Jumlah aktivitas: 10.
- Aktivitas terpenuhi: 7.
- Aktivitas sebagian: 2.
- Aktivitas belum terpenuhi: 1.

Perhitungan:

Rating = ((7 × 1) + (2 × 0,5) + (1 × 0)) / 10 × 100%

Rating = 80%

### 2.4 Kategori NPLF

| Kategori | Persentase |
|---|---:|
| N — Not Achieved | < 15% |
| P — Partially Achieved | 15–50% |
| L — Largely Achieved | 50–85% |
| F — Fully Achieved | > 85% |

Kategori tersebut digunakan untuk membaca hasil penilaian setiap process attribute.

Perhatikan batas persentase yang berdekatan dalam panduan. Gunakan ketentuan secara konsisten dan jelaskan apabila terdapat penyesuaian batas dalam metodologi.

### 2.5 Aturan Penentuan Capability Level

Penilaian dilakukan secara berjenjang.

| Hasil NPLF | Pengukuran Level Berikutnya | Level Saat Ini Resmi Tercapai |
|---|---|---|
| Fully (F) | Dilanjutkan | Ya |
| Largely (L) | Dapat dilanjutkan untuk melihat gap | Belum |
| Partially (P) | Dihentikan | Tidak |
| Not (N) | Dihentikan | Tidak |

Ketentuan:
- Level berikutnya dapat diklaim apabila level sebelumnya telah mencapai Fully Achieved.
- Jika hanya Largely Achieved, pengukuran level berikutnya dapat dilakukan untuk melihat detail kesenjangan, tetapi level sebelumnya belum resmi tercapai.
- Jika hasil Partially atau Not Achieved, pengukuran dihentikan.
- Pengukuran tidak perlu melampaui target capability level yang sudah ditetapkan.

---

## 3. Penentuan Auditee dan Responden

Penentuan pihak yang diwawancarai harus memperhatikan tabel RACI pada masing-masing objective.

| Istilah | Pengertian |
|---|---|
| Auditee | Pihak yang diperiksa dan menjadi sumber informasi serta bukti audit. |
| Responden | Orang yang memberikan jawaban melalui instrumen kuesioner. |
| Accountable (A) | Pihak yang bertanggung jawab akhir atas aktivitas. |
| Responsible (R) | Pihak yang melaksanakan aktivitas. |

Ketentuan:
1. Pilih auditee berdasarkan role Accountable dan Responsible pada tabel RACI.
2. Jangan menyebarkan kuesioner kepada seluruh pegawai tanpa mempertimbangkan relevansi peran.
3. Jawaban harus didukung bukti, bukan hanya pendapat responden.
4. Jika jawaban auditee berbeda, prioritaskan bukti yang dapat diverifikasi.
5. Jika beberapa pihak Responsible memberikan jawaban berbeda tanpa bukti yang dapat memastikan kondisi sebenarnya, gunakan penilaian konservatif dan jelaskan alasannya.

### Kandidat Narasumber Berdasarkan Wawancara Awal

Daftar berikut merupakan kandidat awal dan masih perlu disesuaikan dengan tabel RACI objective yang telah dipilih.

| Pihak | Informasi yang Dapat Digali |
|---|---|
| Kepala Unit Poliklinik | Kebijakan, pengawasan, dan tanggung jawab pengelolaan layanan. |
| Poltekpel IT | Pengelolaan aplikasi, pemeliharaan, gangguan sistem, dan dukungan teknis. |
| Petugas Administrasi | Penggunaan aplikasi pelayanan dan kendala pendaftaran. |
| Petugas Farmasi | Penggunaan SIM poliklinik dan pengelolaan data farmasi. |
| Petugas terkait pembayaran | Proses pembayaran dan penanganan transaksi yang tidak sinkron. |

---

## 4. Pengumpulan Evidence

Setiap aktivitas yang dinilai perlu memiliki bukti pendukung.

Sumber evidence:
- SOP dan kebijakan operasional.
- Dokumen pengelolaan aplikasi.
- Catatan pemeliharaan sistem.
- Log gangguan dan penanganan insiden.
- Dokumen pengelolaan hak akses.
- Laporan operasional.
- Hasil wawancara.
- Hasil observasi.

COBIT 2019 tidak memiliki assessor guide terpisah yang setara dengan COBIT 5 PAM. Untuk membantu menentukan bukti, gunakan daftar Output pada tabel Input/Output masing-masing management practice dalam dokumen Governance and Management Objectives.

Setiap Output dapat dijadikan calon bukti pendukung yang diminta kepada auditee.

### Template Penilaian Aktivitas

| No. | Management Practice | Process Activity | Auditee | Evidence | Skor | Status |
|---|---|---|---|---|---:|---|
| 1 | [Kode Practice] | [Aktivitas resmi COBIT] | [Jabatan] | [Bukti] | [0/0,5/1] | [N/P/L/F] |
| 2 | [Kode Practice] | [Aktivitas resmi COBIT] | [Jabatan] | [Bukti] | [0/0,5/1] | [N/P/L/F] |

---

## 5. Rekapitulasi Capability Level As-Is

Setelah seluruh aktivitas dinilai, lakukan rekapitulasi rating setiap process attribute pada masing-masing objective.

### Template Rekapitulasi

| Objective | Process Attribute | Jumlah Aktivitas | Total Skor | Rating (%) | NPLF |
|---|---|---:|---:|---:|---|
| [Objective] | PA 1.1 | [...] | [...] | [...] | [...] |
| [Objective] | PA 2.1 | [...] | [...] | [...] | [...] |
| [Objective] | PA 2.2 | [...] | [...] | [...] | [...] |
| [Objective] | PA 3.1 | [...] | [...] | [...] | [...] |
| [Objective] | PA 3.2 | [...] | [...] | [...] | [...] |

Penilaian dilanjutkan sesuai aturan berjenjang dan target capability level masing-masing objective.

### Rekapitulasi Akhir

| Objective | Capability Level As-Is | Keterangan |
|---|---:|---|
| [Objective 1] | [...] | [Penjelasan singkat] |
| [Objective 2] | [...] | [Penjelasan singkat] |
| [Objective 3] | [...] | [Penjelasan singkat] |

**Penting:** Jangan mengisi hasil akhir menggunakan angka dari contoh laporan PT Mitra Boga Nusantara. Seluruh angka harus berasal dari hasil wawancara, observasi, dan evidence Poliklinik Pelayaran Surabaya.

---

## 6. Target Capability Level To-Be

Target Capability Level To-Be merupakan tingkat kemampuan proses yang ingin dicapai organisasi berdasarkan hasil penentuan ruang lingkup audit.

Target ditentukan pada tahap penetapan ruang lingkup setelah perhitungan Design Factor.

Ketentuan:
1. Gunakan rekomendasi target dari Design Toolkit sebagai bahan pertimbangan.
2. Pertimbangkan tingkat kepentingan objective terhadap permasalahan organisasi.
3. Pertimbangkan kondisi sumber daya dan kemampuan organisasi.
4. Jika target disesuaikan dari hasil toolkit, berikan alasan yang dapat dipertanggungjawabkan.
5. Target tidak boleh ditentukan hanya berdasarkan keinginan auditor tanpa dasar.

### Template Target

| Objective | Rekomendasi Toolkit | Target To-Be | Alasan Penetapan |
|---|---:|---:|---|
| [Objective 1] | [...] | [...] | [...] |
| [Objective 2] | [...] | [...] | [...] |
| [Objective 3] | [...] | [...] | [...] |

---

## 7. Gap Analysis

Gap Analysis merupakan proses membandingkan Capability Level As-Is dengan Target Capability Level To-Be untuk mengetahui kesenjangan kemampuan proses TI.

### 7.1 Rumus Gap

Gap = Target Capability Level To-Be − Capability Level As-Is

Contoh ilustrasi:

- Capability Level As-Is = 1.
- Target Capability Level To-Be = 3.

Gap = 3 − 1 = 2

Artinya, terdapat kesenjangan sebesar dua tingkat capability level yang perlu ditingkatkan.

### 7.2 Template Gap Analysis

| Objective | As-Is | To-Be | Gap | Keterangan |
|---|---:|---:|---:|---|
| [Objective 1] | [...] | [...] | [...] | [...] |
| [Objective 2] | [...] | [...] | [...] | [...] |
| [Objective 3] | [...] | [...] | [...] | [...] |

Interpretasi:
- Gap 0: Target telah tercapai.
- Gap positif: Target belum tercapai dan masih terdapat kesenjangan.
- Gap negatif: Periksa kembali konsistensi penetapan target dan hasil pengukuran.

Gap 0 tidak berarti proses bebas masalah. Aktivitas yang belum terpenuhi tetap dapat menjadi catatan perbaikan meskipun target capability level sudah tercapai.

---

## 8. Temuan Audit

Temuan audit disusun berdasarkan hasil penilaian aktivitas, hasil wawancara, dan pemeriksaan evidence.

Temuan harus menjelaskan:
1. Kondisi aktual yang ditemukan.
2. Aktivitas atau management practice yang belum terpenuhi.
3. Bukti yang mendukung temuan.
4. Dampak atau risiko dari kondisi tersebut.
5. Hubungan temuan dengan permasalahan awal organisasi.

### Permasalahan Awal Poliklinik Pelayaran Surabaya

Berikut merupakan konteks awal dari wawancara yang dapat digunakan untuk menelusuri temuan. Permasalahan ini belum otomatis menjadi temuan akhir sebelum dilakukan pengujian terhadap objective dan aktivitas terkait.

| No. | Permasalahan Awal | Kondisi yang Ditemukan |
|---|---|---|
| 1 | Trustmedis tidak terintegrasi dengan RME Kemenkes | Pengembangan dan pemeliharaan membutuhkan biaya tambahan. |
| 2 | Transmedic memiliki keterbatasan fitur | Penyesuaian sistem bergantung pada pengelola pusat. |
| 3 | Payment billing tidak selalu memperbarui status pembayaran | Transaksi dapat terlihat belum lunas meskipun pasien telah membayar. |
| 4 | Aplikasi antrean mengalami gangguan | Gangguan Wi-Fi dan bug menyebabkan pelayanan harus dilakukan secara manual. |
| 5 | SIM poliklinik masih dalam tahap transisi | Sistem digunakan oleh farmasi tetapi belum diluncurkan secara penuh. |

---

## 9. Rekomendasi Perbaikan

Rekomendasi disusun berdasarkan gap dan temuan audit, bukan hanya berdasarkan permasalahan yang disampaikan saat wawancara awal.

Dasar rekomendasi dapat berasal dari:
- COBIT 2019 Governance and Management Objectives.
- Management practice dan process activity yang belum terpenuhi.
- Standar atau regulasi yang relevan.
- Paper atau penelitian terdahulu.
- Kondisi aktual dan keterbatasan organisasi.

Rekomendasi harus realistis, dapat dilaksanakan, dan sesuai dengan sumber daya organisasi.

### Template Rekomendasi

| Objective | Temuan | Rekomendasi | Dasar Rekomendasi | Prioritas |
|---|---|---|---|---|
| [Objective] | [Temuan berdasarkan evidence] | [Tindakan perbaikan] | [COBIT/standar/paper] | [Tinggi/Sedang/Rendah] |

### Prinsip Penyusunan Rekomendasi

1. Hubungkan rekomendasi dengan aktivitas yang belum terpenuhi.
2. Jelaskan tindakan yang perlu dilakukan.
3. Sesuaikan rekomendasi dengan kondisi Poliklinik Pelayaran Surabaya.
4. Tentukan pihak yang bertanggung jawab melaksanakan perbaikan jika memungkinkan.
5. Cantumkan dasar atau referensi rekomendasi.
6. Prioritaskan gap yang paling besar dan risiko yang paling berdampak.

---

## 10. Struktur Penulisan Hasil dalam Laporan

Hasil pekerjaan Fadhoil nantinya digunakan untuk mengisi bagian hasil dan pembahasan laporan.

Susunan yang dapat digunakan:

### 4.5 Hasil Penilaian Capability Level
- Metode penilaian.
- Hasil penilaian setiap objective.
- Rekapitulasi NPLF.
- Capability Level As-Is.
- Perbandingan dengan target.

### 4.6 Gap Analysis
- Perbandingan As-Is dan To-Be.
- Besaran gap setiap objective.
- Penjelasan kesenjangan dan dampaknya.

### 4.7 Temuan dan Rekomendasi
- Tabel temuan audit.
- Evidence pendukung.
- Rekomendasi perbaikan.
- Dasar rekomendasi.

### 4.8 Kesimpulan
- Ringkasan hasil capability level.
- Objective yang telah dan belum mencapai target.
- Permasalahan utama yang perlu diperbaiki.

---

## 11. Output yang Harus Diserahkan Fadhoil

| No. | Output | Keterangan |
|---|---|---|
| 1 | Rekap penilaian aktivitas | Penilaian setiap process activity berdasarkan evidence. |
| 2 | Perhitungan NPLF | Rating setiap process attribute. |
| 3 | Capability Level As-Is | Hasil kemampuan aktual setiap objective. |
| 4 | Rekap Target To-Be | Target setiap objective beserta alasannya. |
| 5 | Tabel Gap Analysis | Perbandingan As-Is dan To-Be. |
| 6 | Tabel Temuan Audit | Kondisi, evidence, dan dampak. |
| 7 | Tabel Rekomendasi | Usulan perbaikan beserta dasar dan prioritasnya. |
| 8 | Bahan penulisan laporan | Bagian hasil penilaian, gap, dan rekomendasi. |

---

## 12. Hal yang Harus Dikoordinasikan

Fadhoil membutuhkan hasil pekerjaan anggota lain sebelum perhitungan dapat diselesaikan.

| Anggota | Data yang Dibutuhkan |
|---|---|
| Jonatan | Hasil Design Factor, objective terpilih, dan target capability level yang telah disepakati. |
| Dzaki | Instrumen kuesioner, hasil wawancara lanjutan, data responden/auditee, dan evidence. |
| Fadhoil | Mengolah penilaian, menghitung NPLF, menentukan As-Is, membandingkan target, serta menyusun gap dan rekomendasi. |

**Catatan koordinasi:** Fadhoil tidak dapat menghitung capability level aktual hanya dari hasil Design Factor atau wawancara awal. Diperlukan data penilaian aktivitas dan bukti pendukung dari tahap pengumpulan data.

---

## Referensi Dokumen Internal

1. `Perhitungan Capability Level - Rumus NPLF dan Auditee vs Responden (COBIT 2019).pdf`
2. `Contoh Laporan Hasil Audit - Studi Kasus PT Mitra Boga Nusantara.pdf`
3. `Panduan COBIT 2019 - Studi Kasus.pdf`
4. `COBIT-2019-Design-Toolkit_tkt_eng_1218.xlsx`

## Referensi Utama

ISACA. (2018). *COBIT 2019 Framework: Governance and Management Objectives*. ISACA.

ISO/IEC. (2015). *ISO/IEC 33020: Information Technology — Process Assessment — Process Measurement Framework for Assessment of Process Capability*. International Organization for Standardization.
