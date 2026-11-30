
# 01. Wawancara dan Data Auditee
## Studi Kasus Audit Sistem Informasi Berbasis COBIT 2019

---

## 1. Identitas Objek Audit

| Informasi | Keterangan |
|---|---|
| Nama objek | Poliklinik Pelayaran Surabaya |
| Institusi induk | Politeknik Pelayaran Surabaya (Poltekpel Surabaya) |
| Bidang | Pelayanan kesehatan |
| Kerangka audit | COBIT 2019 |
| Jenis layanan | Rawat jalan dan penunjang medis |
| Lokasi | Lingkungan Politeknik Pelayaran Surabaya |

## 2. Profil dan Struktur Organisasi

Poliklinik Pelayaran Surabaya merupakan unit pelayanan kesehatan di lingkungan Politeknik Pelayaran Surabaya. Layanan meliputi poli umum, poli gigi, dan penunjang medis.

Poliklinik dipimpin oleh seorang kepala unit yang juga merangkap sebagai dokter umum.

### 2.1 Jumlah dan Jabatan Tenaga Kerja

| No. | Jabatan | Jumlah |
|---|---|---:|
| 1 | Dokter umum (termasuk kepala unit) | 4 |
| 2 | Dokter gigi | 2 |
| 3 | Perawat D3 | 6 |
| 4 | Perawat S1 profesi | 3 |
| 5 | Perawat gigi D3 | 1 |
| 6 | Admisi | 2 |
| 7 | Ahli gizi (merangkap admisi) | 1 |
| 8 | Farmasi | 2 |
| 9 | Radiologi | 1 |
| 10 | Analis | 1 |
| | **Total** | **23** |

### 2.2 Visi

Menjadi unit pelayanan kesehatan yang unggul, profesional, dan berbasis teknologi informasi dalam mendukung kesehatan taruna, pegawai, dan civitas akademika Politeknik Pelayaran Surabaya.

**Catatan:** Rumusan visi ini disusun oleh peneliti berdasarkan visi misi Poltekpel Surabaya sebagai institusi induk dan hasil wawancara dengan pihak poliklinik.

### 2.3 Misi

1. Menyelenggarakan pelayanan kesehatan rawat jalan serta penunjang medis yang bermutu, aman, dan sesuai standar pelayanan.
2. Mendukung kesiapan dan kebugaran taruna sebagai calon perwira pelayaran niaga melalui pelayanan dan pemeriksaan kesehatan.
3. Menjaga kerahasiaan, keamanan, dan integritas data pasien serta rekam medis sesuai SOP dan ketentuan yang berlaku.
4. Memanfaatkan sistem informasi yang terintegrasi agar pelayanan lebih cepat, tertib, dan akuntabel.
5. Meningkatkan kompetensi tenaga kesehatan dan memperkuat koordinasi dengan tim IT Poltekpel serta pihak terkait untuk menjamin keberlangsungan layanan.

**Catatan:** Visi dan misi tersebut merupakan rumusan peneliti, bukan kutipan langsung dari dokumen resmi visi dan misi poliklinik.

### 2.4 Struktur Pengelolaan Teknologi Informasi

- Poliklinik tidak memiliki tim IT sendiri.
- Seluruh kendala aplikasi ditangani oleh tim IT Poltekpel.
- Khusus aplikasi Transmedic, pengendalian berada di tingkat pusat (Pusdatin).
- Tim IT Poltekpel menjadi pihak utama yang menangani permasalahan teknis aplikasi.

Calon narasumber untuk audit lanjutan:
- Kepala unit poliklinik.
- Tim IT Poltekpel.
- Petugas admisi.
- Petugas farmasi.

---

## 3. Inventaris Sistem Informasi

Poliklinik menggunakan lima sistem/aplikasi untuk mendukung kegiatan operasional dan pelayanan kesehatan.

### 3.1 Trustmedis

| Aspek | Keterangan |
|---|---|
| Nama aplikasi | Trustmedis |
| Fungsi | Pelayanan paket pemeriksaan, rawat jalan, dan penunjang medis |
| Pengelola | Vendor |
| Model pengadaan | Pembelian putus |
| Integrasi | Belum terintegrasi dengan RME Kemenkes |
| Status | Aktif, tetapi tanpa layanan pemeliharaan |

**Keterangan tambahan:**
- Aplikasi dibeli dengan sistem pembelian putus.
- Tidak terdapat layanan pemeliharaan dari vendor.
- Peningkatan versi membutuhkan biaya tambahan.
- Pernah diajukan permohonan upgrade, tetapi tidak disetujui.

### 3.2 Transmedic

| Aspek | Keterangan |
|---|---|
| Nama aplikasi | Transmedic |
| Fungsi | Pelayanan rawat jalan |
| Cakupan layanan | Poli umum dan poli gigi |
| Pengelola | Pusdatin |
| Pengguna | Seluruh UPT perhubungan |
| Integrasi | Terintegrasi dengan RME Kemenkes |
| Status | Aktif, tetapi fitur dinilai kurang lengkap |

**Keterangan tambahan:**
- Aplikasi berasal dari Pusdatin.
- Pengendalian aplikasi berada di tingkat pusat.
- Pihak poliklinik pernah mengajukan komplain mengenai fitur yang belum sesuai kebutuhan.
- Permintaan penyesuaian tidak dapat dipenuhi karena kendali berada di pusat dan terkendala anggaran.

### 3.3 Payment

| Aspek | Keterangan |
|---|---|
| Nama aplikasi | Payment |
| Fungsi | Pembuatan billing seluruh pembayaran di klinik |
| Metode pembayaran | Non-tunai |
| Kanal pembayaran | Mobile banking dan SMS banking |
| Integrasi | Terhubung dengan sistem perbankan, termasuk BTN |
| Status | Aktif |

**Keterangan tambahan:**
- Sistem digunakan untuk pembayaran pelayanan klinik.
- Pembayaran dapat dilakukan melalui mobile banking maupun SMS banking dari berbagai bank.
- Gangguan pada sistem bank BTN dapat menyebabkan status pembayaran tidak diperbarui secara otomatis.

### 3.4 Aplikasi Antrean

| Aspek | Keterangan |
|---|---|
| Nama aplikasi | Nama aplikasi belum diketahui |
| Fungsi | Pengambilan dan pemanggilan nomor antrean |
| Cakupan | Seluruh pelayanan klinik |
| Pengelola | Lingkungan Poltekpel |
| Ketergantungan | Jaringan WiFi |
| Status | Aktif |

**Keterangan tambahan:**
- Digunakan untuk pengambilan nomor antrean.
- Digunakan untuk pemanggilan nomor antrean pasien.
- Tidak dapat digunakan apabila jaringan WiFi terputus atau mengalami gangguan.
- Aplikasi dapat mengalami error otomatis ketika terjadi bug.

### 3.5 Sistem Informasi Manajemen Poliklinik

| Aspek | Keterangan |
|---|---|
| Nama aplikasi | Sistem Informasi Manajemen Poliklinik |
| Fungsi | Manajemen poliklinik |
| Pengembang | Tim IT Poltekpel |
| Pengguna saat ini | Farmasi |
| Status | Dalam transisi dan pengembangan |
| Peluncuran | Belum diluncurkan secara resmi |

**Keterangan tambahan:**
- Aplikasi sudah digunakan oleh bagian farmasi.
- Masih dalam tahap transisi dan pengembangan.
- Belum diluncurkan secara resmi.

### 3.6 Ketersediaan Laporan

Pihak poliklinik menyampaikan bahwa laporan dapat ditarik dan difilter berdasarkan data dari masing-masing aplikasi.

---

## 4. Identifikasi Permasalahan (Pain Points)

Berdasarkan hasil wawancara, terdapat enam permasalahan utama yang berkaitan dengan penggunaan sistem informasi di Poliklinik Pelayaran Surabaya.

### 4.1 Trustmedis Belum Terintegrasi dengan RME Kemenkes

**Permasalahan:**
- Trustmedis belum terintegrasi dengan RME Kemenkes.
- Aplikasi menggunakan sistem pembelian putus.
- Tidak tersedia layanan pemeliharaan dari vendor.
- Upgrade aplikasi membutuhkan biaya tambahan.

**Insiden atau bukti:**
- Pernah diajukan permohonan upgrade, tetapi tidak disetujui.

**Dugaan awal domain COBIT 2019:**
- APO10 – Managed Vendors (Manajemen Vendor).
- BAI03 – Managed Solutions Identification and Build (Manajemen Identifikasi dan Pembangunan Solusi).
- BAI09 – Managed Assets (Manajemen Aset).
- APO06 – Managed Budget and Costs (Manajemen Anggaran dan Biaya).

### 4.2 Fitur Transmedic Kurang Lengkap

**Permasalahan:**
- Fitur Transmedic dinilai belum memenuhi kebutuhan operasional poliklinik.
- Permintaan penyesuaian fitur tidak dapat dipenuhi.
- Pengendalian aplikasi berada di tingkat pusat (Pusdatin).
- Penyesuaian juga terkendala anggaran.

**Insiden atau bukti:**
- Pihak poliklinik pernah mengajukan komplain kepada pihak pusat, tetapi tidak dapat ditindaklanjuti.

**Dugaan awal domain COBIT 2019:**
- APO10 – Managed Vendors.
- BAI02 – Managed Requirements Definition (Manajemen Definisi Kebutuhan).
- APO06 – Managed Budget and Costs.

### 4.3 Gangguan Sinkronisasi Payment

**Permasalahan:**
- Sistem bank BTN mengalami gangguan.
- Pembayaran yang sudah dilakukan pasien tidak langsung memperbarui status pembayaran di sistem.
- Status pembayaran masih tercatat belum lunas.
- Masa berlaku pembayaran dapat kedaluwarsa meskipun pasien sudah membayar.

**Insiden atau bukti:**
- Status pembayaran tidak diperbarui padahal pasien sudah melakukan pembayaran.

**Dugaan awal domain COBIT 2019:**
- DSS02 – Managed Service Requests and Incidents (Manajemen Permintaan dan Insiden Layanan).
- DSS06 – Managed Business Process Controls (Manajemen Kontrol Proses Bisnis).
- APO10 – Managed Vendors.

### 4.4 Gangguan Aplikasi Antrean

**Permasalahan:**
- Aplikasi tidak dapat digunakan ketika jaringan WiFi terputus.
- Aplikasi mengalami gangguan ketika jaringan WiFi bermasalah.
- Aplikasi dapat mengalami error otomatis ketika terjadi bug.

**Insiden atau bukti:**
- Aplikasi tidak dapat digunakan saat jaringan WiFi mengalami gangguan atau ketika terjadi bug.

**Dugaan awal domain COBIT 2019:**
- DSS01 – Managed Operations (Manajemen Operasi).
- DSS03 – Managed Problems (Manajemen Masalah).
- BAI04 – Managed Availability and Capacity (Manajemen Ketersediaan dan Kapasitas).

### 4.5 Ketergantungan Penanganan Aplikasi pada Tim IT Poltekpel

**Permasalahan:**
- Poliklinik tidak mempunyai tim IT sendiri.
- Seluruh penanganan kendala aplikasi bergantung pada tim IT Poltekpel.

**Insiden atau bukti:**
- Seluruh kendala aplikasi ditangani oleh tim IT Poltekpel.

**Dugaan awal domain COBIT 2019:**
- APO07 – Managed Human Resources (Manajemen SDM).
- DSS02 – Managed Service Requests and Incidents.

### 4.6 Pelayanan Pasien Ketika Sistem Pendaftaran Mengalami Gangguan

**Permasalahan:**
- Ketika sistem pendaftaran mengalami error, pasien tetap dilayani tanpa didaftarkan melalui sistem.
- Pasien tidak memperoleh nomor rekam medis karena nomor RM diterbitkan melalui sistem.

**Insiden atau bukti:**
- Pasien tetap mendapatkan pelayanan meskipun tidak terdaftar di sistem dan tidak memperoleh nomor RM.

**Dugaan awal domain COBIT 2019:**
- DSS04 – Managed Continuity (Manajemen Keberlangsungan).
- APO14 – Managed Data (Manajemen Data).

**Catatan:** Seluruh pemetaan domain di atas merupakan dugaan awal berdasarkan dokumen hasil wawancara dan belum menjadi hasil penentuan domain prioritas final. Pemetaan perlu dikonfirmasi melalui COBIT 2019 Design Guide dan Design Toolkit.

---

## 5. Prosedur Pengganti Ketika Sistem Mengalami Gangguan

Berdasarkan wawancara, poliklinik tetap menjalankan pelayanan dengan prosedur manual ketika aplikasi mengalami gangguan.

| No. | Aplikasi | Prosedur Pengganti |
|---|---|---|
| 1 | Trustmedis dan Transmedic | Pasien tetap dilayani tanpa didaftarkan melalui sistem sehingga tidak memperoleh nomor RM. |
| 2 | Payment | Pembayaran diterima secara tunai, kemudian kuitansi dibuat secara manual dan dibubuhi stempel basah. |
| 3 | Aplikasi antrean | Menggunakan nomor antrean manual. |
| 4 | Seluruh aplikasi | Kendala aplikasi ditangani oleh tim IT Poltekpel. |

### 5.1 Ketergantungan Operasional

- Pelayanan pasien tetap dilakukan ketika aplikasi pendaftaran mengalami gangguan.
- Pencatatan pendaftaran tidak dapat dilakukan melalui sistem ketika aplikasi mengalami error.
- Pembayaran dapat dialihkan menjadi tunai.
- Nomor antrean dapat dilakukan secara manual.
- Penanganan gangguan teknis bergantung pada tim IT Poltekpel.

---

## 6. Kebijakan Keamanan dan Kerahasiaan Data

Berdasarkan keterangan pihak poliklinik:

1. Kerahasiaan data pasien sangat dijaga, khususnya pada bagian rekam medis.
2. Hanya pihak yang berkepentingan yang dapat mengakses data pasien.
3. Pengelolaan akses data dijalankan berdasarkan Standar Operasional Prosedur (SOP).

**Catatan:** Informasi mengenai mekanisme autentikasi, pembagian hak akses secara teknis, pencatatan aktivitas pengguna, pencadangan data, dan pengujian keamanan belum diperoleh dari wawancara awal.

---

## 7. Harapan dan Kondisi Ideal (Expected State)

Berdasarkan permasalahan yang disampaikan pihak poliklinik, terdapat lima harapan utama.

| No. | Permasalahan | Kondisi Ideal yang Diharapkan |
|---|---|---|
| 1 | Aplikasi belum terintegrasi dengan RME Kemenkes | Seluruh aplikasi pelayanan terintegrasi dengan RME Kemenkes. |
| 2 | Aplikasi tidak sesuai kebutuhan dan tidak memiliki pemeliharaan | Aplikasi yang digunakan sesuai kebutuhan klinik dan memiliki dukungan pemeliharaan. |
| 3 | Status pembayaran tidak selalu sinkron | Status pembayaran selalu sinkron dengan sistem bank. |
| 4 | Aplikasi antrean bergantung pada jaringan WiFi | Aplikasi antrean tetap dapat berfungsi ketika jaringan bermasalah. |
| 5 | Pasien tidak memperoleh nomor RM ketika sistem mengalami gangguan | Pasien tetap memperoleh nomor rekam medis meskipun sistem mengalami gangguan. |

---

## 8. Data yang Belum Diperoleh dan Perlu Dikonfirmasi

Beberapa informasi belum tersedia dalam wawancara awal dan perlu digali pada wawancara lanjutan.

| No. | Informasi yang Dibutuhkan | Keterangan |
|---|---|---|
| 1 | Frekuensi gangguan setiap aplikasi | Belum terdokumentasi. |
| 2 | Tingkat dampak gangguan terhadap operasional | Belum terdokumentasi. |
| 3 | Riwayat audit sistem informasi sebelumnya | Belum diperoleh. |
| 4 | Riwayat evaluasi tata kelola TI | Belum diperoleh. |
| 5 | Nama resmi aplikasi antrean | Belum diketahui. |
| 6 | Mekanisme pemeliharaan setiap aplikasi | Perlu dikonfirmasi lebih lanjut. |
| 7 | Mekanisme pencadangan dan pemulihan data | Belum diperoleh. |
| 8 | Mekanisme pengelolaan hak akses pengguna | Belum diperoleh secara teknis. |
| 9 | Detail prosedur penanganan insiden | Perlu dikonfirmasi kepada tim IT Poltekpel. |
| 10 | Pihak yang bertanggung jawab atas setiap aplikasi | Perlu dikonfirmasi lebih lanjut. |

---

## 9. Calon Narasumber dan Responden Audit

Berdasarkan struktur organisasi dan pengelolaan aplikasi, calon narasumber untuk tahap audit lanjutan adalah:

| No. | Calon Narasumber | Informasi yang Dibutuhkan |
|---|---|---|
| 1 | Kepala unit poliklinik | Kebijakan, pengelolaan pelayanan, kendala operasional, dan kebutuhan sistem. |
| 2 | Tim IT Poltekpel | Pengelolaan aplikasi, pemeliharaan, penanganan insiden, dan infrastruktur TI. |
| 3 | Petugas admisi | Penggunaan aplikasi pendaftaran, pelayanan pasien, dan kendala administrasi. |
| 4 | Petugas farmasi | Penggunaan aplikasi farmasi dan sistem informasi manajemen poliklinik. |

**Catatan:** Daftar tersebut merupakan calon narasumber berdasarkan wawancara awal, bukan daftar responden final.

---

## 10. Ringkasan Temuan Awal

| No. | Area | Temuan Utama |
|---|---|---|
| 1 | Integrasi sistem | Trustmedis belum terintegrasi dengan RME Kemenkes. |
| 2 | Kesesuaian aplikasi | Fitur Transmedic belum sepenuhnya memenuhi kebutuhan poliklinik. |
| 3 | Pengelolaan vendor | Trustmedis tidak memiliki layanan pemeliharaan. |
| 4 | Pembayaran | Gangguan BTN dapat menyebabkan status pembayaran tidak sinkron. |
| 5 | Ketersediaan sistem | Aplikasi antrean bergantung pada jaringan WiFi. |
| 6 | Pengelolaan TI | Penanganan kendala aplikasi bergantung pada tim IT Poltekpel. |
| 7 | Keberlangsungan layanan | Pelayanan tetap dilakukan secara manual ketika sistem mengalami gangguan. |
| 8 | Keamanan data | Akses rekam medis dibatasi kepada pihak yang berkepentingan sesuai SOP. |

### Kesimpulan Awal

Poliklinik Pelayaran Surabaya telah menggunakan beberapa sistem informasi untuk mendukung pelayanan kesehatan, administrasi, pembayaran, dan pengelolaan antrean. Namun, masih terdapat kendala terkait integrasi sistem, kesesuaian fitur, pemeliharaan aplikasi, sinkronisasi pembayaran, ketergantungan jaringan, serta keberlangsungan pelayanan ketika sistem mengalami gangguan.

Temuan tersebut menjadi dasar identifikasi permasalahan (pain points) untuk proses audit tata kelola dan manajemen TI menggunakan kerangka COBIT 2019.

---

## 11. Hubungan dengan Tahapan Pengerjaan Kelompok

Dokumen ini menjadi dasar pengerjaan tugas Jonatan.

| Poin | Tugas | Status Dokumen |
|---|---|---|
| 1 | Rekap dan transkrip hasil wawancara Poliklinik Pelayaran Surabaya | Terdokumentasi dalam file ini |
| 2 | Pengisian dan pemetaan Design Factors pada toolkit COBIT 2019 | Dilanjutkan pada `02_Design_Factors_dan_Prioritas_GMO.md` |
| 3 | Penentuan Governance and Management Objectives (GMO) atau domain prioritas | Dilanjutkan pada `02_Design_Factors_dan_Prioritas_GMO.md` |

---

## 12. Sumber Data

Dokumen ini disusun berdasarkan dua sumber utama:

1. **Hasil Wawancara Awal: Penggalian Masalah untuk Studi Kasus Audit Sistem Informasi Berbasis COBIT 2019.pdf**
2. **jawaban mitra.txt**

Dokumen pendukung:
- `Panduan Wawancara Awal - Studi Kasus Audit SI (COBIT 2019).pdf`

**Prinsip penggunaan data:**
- Informasi hasil wawancara diperlakukan sebagai data primer dari pihak mitra.
- Visi, misi, dan beberapa interpretasi konteks organisasi yang secara eksplisit disebut sebagai rumusan peneliti tidak boleh dianggap sebagai pernyataan langsung auditee.
- Dugaan domain COBIT 2019 belum dianggap sebagai hasil pemetaan final.
- Informasi yang belum diperoleh harus tetap ditandai sebagai belum diketahui atau perlu dikonfirmasi.
- Jangan mengasumsikan kondisi teknis yang tidak disebutkan dalam sumber wawancara.
