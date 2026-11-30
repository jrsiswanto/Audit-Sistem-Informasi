# 02d. Skrip Presentasi Bimbingan Dosen (Bahasa Lisan)
## Laporan Progres Audit Sistem Informasi — Poliklinik Pelayaran Surabaya (COBIT 2019)

> **Cara pakai dokumen ini:** Kamu tidak perlu menghafal kata per kata. Pahami alurnya, gunakan teks di dalam kotak kutipan sebagai panduan bicara, dan ikuti petunjuk di dalam kurung siku `[...]` untuk menunjukkan dokumen atau *sheet* Excel yang relevan ke dosen.

---

## 1. Pembukaan & Ringkasan Progres (Apa yang Sudah Dilakukan & Output-nya)

`[Tunjukkan struktur folder proyek / daftar output yang sudah dibuat]`

> "Selamat pagi/siang, Pak/Bu. Izin melaporkan progres kelompok kami untuk *final project* Audit Sistem Informasi berbasis COBIT 2019 dengan objek **Poliklinik Pelayaran Surabaya**.
>
> Untuk bagian saya di tahap awal hingga penentuan ruang lingkup audit, alhamdulillah sudah selesai semua, Pak/Bu. Ada **tiga tahapan utama** yang sudah kami selesaikan beserta *output*-nya:
>
> 1. **Pertama, penggalian data dan wawancara awal.** *Output*-nya berupa dokumen **Hasil Wawancara Awal (PDF)** dan rekap data auditee. Dari sini kami sudah memetakan profil Poliklinik yang berskala kecil dengan 23 tenaga kerja, tidak memiliki tim IT internal karena semua kendala ditangani Tim IT Poltekpel dan Pusdatin, serta mengoperasikan 5 sistem: Trustmedis, Transmedic, Payment, Aplikasi Antrean, dan SIM Poliklinik yang masih dalam tahap transisi.
> 2. **Kedua, pengisian COBIT 2019 Design Toolkit (DF1 sampai DF10) dan dokumentasi DF11.** *Output*-nya berupa file **Excel COBIT 2019 Design Toolkit** yang sudah terisi penuh berdasarkan fakta wawancara tanpa mengubah rumus bawaan ISACA.
> 3. **Ketiga, penetapan Ruang Lingkup Final (*Final Scope*) dan serah terima ke tim.** *Output*-nya berupa dokumen **Final Scope dan pemetaan Management Practices beserta RACI** yang saat ini sudah saya serahkan ke anggota kelompok saya, Dzaki, untuk langsung masuk ke tahap pembuatan kuesioner."

---

## 2. Alasan Pengisian Design Factors (Kenapa Memilih Input Tersebut)

`[Buka file Excel COBIT-2019-Design-Toolkit_Poliklinik_Pelayaran_Surabaya.xlsx, tunjukkan sekilas sheet DF1–DF10]`

> "Sebelum masuk ke hasil akhirnya, izin menjelaskan secara singkat dasar pengisian *Design Factors* kami, Pak/Bu. Seluruh angka kami isi murni berdasarkan jawaban narasumber di lapangan:
>
> * Di **DF1 (*Enterprise Strategy*)**, kami beri nilai tertinggi di *Client Service/Stability* (skor 5) karena fokus utama poliklinik adalah pelayanan pasien, diikuti *Cost Leadership* (skor 4) karena faktanya poliklinik sangat terkendala anggaran—misalnya pengajuan *upgrade* Trustmedis ditolak karena biaya.
> * Di **DF2 (*Enterprise Goals*)**, prioritas tertinggi ada pada kepatuhan regulasi eksternal, budaya layanan pasien, dan keberlangsungan operasional.
> * Di **DF3 (*Risk Profile*)** dan **DF4 (*I&T-Related Issues*)**, kami langsung memetakan 6 *pain points* hasil wawancara: Trustmedis yang beli putus tanpa *maintenance* dan belum terintegrasi RME Kemenkes, fitur Transmedic yang tidak bisa diubah karena kendali di Pusdatin, sinkronisasi pembayaran bank BTN yang kadang *error*, aplikasi antrean yang mati kalau Wi-Fi bermasalah atau kena *bug*, ketergantungan penuh ke IT Poltekpel, serta pelayanan manual saat sistem *error* yang membuat pasien tidak mendapat nomor rekam medis.
> * Lalu di tahap *refinement* (**DF5–DF10**):
>   * **DF5 (*Threat Landscape*)** kami isi 100% *Normal* karena belum pernah ada serangan siber atau kebocoran data.
>   * **DF6 (*Compliance*)** kami isi 80% *High* karena sebagai fasilitas kesehatan, mereka wajib patuh pada regulasi RME Kemenkes, UU PDP untuk data pasien, dan aturan Kemenhub.
>   * **DF7 (*Role of IT*)** paling tinggi di *Factory* (skor 5) karena operasional harian sangat bergantung pada aplikasi.
>   * **DF8 (*Sourcing Model*)** campuran seimbang antara *insourced* (IT Poltekpel), *outsourcing* (vendor/Pusdatin), dan *cloud*.
>   * **DF9 (*Implementation*)** 90% *Traditional*, dan **DF10 (*Tech Adoption*)** 80% *Slow Adopter* karena adopsi teknologi baru terhambat anggaran.
>   * Terakhir **DF11 (*Enterprise Size*)**, karena di Excel tidak ada *sheet*-nya, kami dokumentasikan secara deskriptif sebagai skala kecil (23 orang)."

---

## 3. Hasil Toolkit & Alasan Melakukan *Adjustment* di Tahap 4 (Poin Paling Penting)

`[Klik sheet "Step 3 Summary" di Excel terlebih dahulu, lalu pindah ke sheet "Canvas"]`

> "Nah, dari seluruh input DF1 sampai DF10 tersebut, hasil perhitungan murni *toolkit* di **Step 3 Summary** memunculkan 3 *objective* teratas yang melewati ambang batas skor $\ge 50$ dengan rekomendasi target **Capability Level 3**, yaitu:
> 1. **MEA03** (*Managed Compliance with External Requirements*) dengan skor 70,
> 2. **EDM03** (*Ensured Risk Optimization*) dengan skor 60, dan
> 3. **DSS05** (*Managed Security Services*) dengan skor 50.
>
> Namun, Pak/Bu, saat kami analisis di Tahap 4 (*Conclude the Governance System Design*) pada *sheet* **Canvas**, kami memutuskan untuk **tidak memanipulasi angka DF**, melainkan menggunakan fitur resmi **Adjustment** di COBIT 2019. Kami mengeluarkan **EDM03** (dengan *adjustment* $-40$ sehingga skornya menjadi 20) dan memasukkan **DSS04** (*Managed Continuity*) dengan *adjustment* $+40$ sehingga skornya naik dari 10 menjadi 50 dengan target **Level 3**.
>
> Ada **tiga alasan utama** kenapa kami melakukan *adjustment* ini, Pak/Bu:
> 1. **Pertama, terkait skala dan struktur organisasi.** Poliklinik ini hanya unit kecil berisi 23 staf dan tidak punya tim IT sendiri maupun struktur dewan direksi/eksekutif TI. Domain **EDM03** itu fokusnya di tata kelola tingkat direksi/eksekutif, sehingga kalau dipaksakan diaudit di tingkat poliklinik, bukti dokumennya (*evidence*) sangat tidak realistis untuk digali.
> 2. **Kedua, untuk menjawab *pain points* harian di lapangan.** Masalah yang paling dirasakan langsung oleh staf dan pasien setiap kali ada gangguan adalah kelancaran operasional harian—seperti antrean mati saat Wi-Fi putus, pembayaran BTN tidak sinkron, dan pasien terpaksa dilayani manual tanpa mendapat nomor rekam medis. Semua masalah keberlangsungan layanan ini secara langsung masuk ke dalam domain **DSS04 (*Managed Continuity*)**.
> 3. **Ketiga, menjaga keseimbangan ruang lingkup.** Dengan mengunci 3 *objective* final yaitu **MEA03, DSS05, dan DSS04** (semuanya target Level 3), jumlahnya tetap proporsional seperti paper rujukan utama kami (JUTIF 2022 yang juga mengaudit 3 *objective*), sekaligus mencakup tiga hal paling kritis di poliklinik: kepatuhan regulasi RME, keamanan data rekam medis pasien, dan keberlangsungan layanan saat sistem *error*."

---

## 4. Kesiapan Masuk Tahap Kuesioner (Status Saat Ini)

`[Tunjukkan file 02c_Final_Scope_dan_Handoff_Dzaki.md bagian daftar Management Practices dan RACI]`

> "Dengan terkuncinya ruang lingkup final (**MEA03, DSS05, dan DSS04** dengan Target Level 3), saat ini kelompok kami **sudah siap masuk ke tahap penyusunan instrumen kuesioner**, Pak/Bu.
>
> Saya sudah menyerahkan dokumen *handoff* ke Dzaki yang berisi:
> * Daftar seluruh **Management Practices** resmi dari COBIT 2019 yang akan diturunkan menjadi pertanyaan kuesioner (4 *practices* di MEA03, 7 *practices* di DSS05, dan 8 *practices* di DSS04) untuk mengukur *Process Activities* Level 1 hingga *Generic Practices* Level 3.
> * Pemetaan awal **auditee berdasarkan RACI**, yang rencananya menyasar Kepala Unit Poliklinik, Tim IT Poltekpel, petugas Admisi, dan petugas Farmasi.
> * Serta daftar prioritas **evidence** (seperti SOP rekam medis, dokumen pengajuan *upgrade* Trustmedis, observasi *login* dan hak akses, prosedur manual saat *error*, serta jadwal *backup* dari Tim IT Poltekpel)."

---

## 5. Penutup (Meminta Persetujuan Dosen)

> "Kurang lebih itu progres yang sudah kami selesaikan sampai hari ini, Pak/Bu. Mohon arahan dan masukannya, apakah penentuan *Final Scope* beserta *adjustment* dari EDM03 ke DSS04 ini sudah tepat dan boleh langsung kami lanjutkan ke tahap penyusunan kuesioner serta pengambilan *evidence* di lapangan? Terima kasih, Pak/Bu."

---

## BONUS: Contekan Cepat Antisipasi Pertanyaan Dosen (Q&A)

Jika dosen mengajukan pertanyaan kritis setelah kamu selesai presentasi, gunakan jawaban singkat ini:

1. **Dosen: *"Kenapa DSS05 (Security Services) masuk prioritas padahal di DF5 kalian isi belum pernah ada serangan siber?"***
   * **Jawaban:** *"Betul, Pak/Bu, secara riwayat memang belum pernah ada insiden siber. Namun, karena DF6 (Kepatuhan) sangat tinggi dan data yang dikelola adalah rekam medis pasien yang sifatnya rahasia (diatur UU PDP dan Permenkes RME), bobot bawaan COBIT tetap mendorong DSS05 ke skor 50. Selain itu, saat wawancara awal, detail teknis hak akses login, logging, dan keamanan jaringan masih belum diketahui narasumber, sehingga memang sangat penting untuk kami audit ke Tim IT Poltekpel."*

2. **Dosen: *"Memang boleh mengganti hasil Excel Design Toolkit dengan Adjustment?"***
   * **Jawaban:** *"Boleh, Pak/Bu. Di panduan resmi COBIT 2019 Design Guide Tahap 4 (Conclude the Governance System Design) dan di sheet Canvas Excel-nya sendiri memang disediakan kolom Adjustment dan Reason. Syaratnya, kita tidak boleh mengubah-ubah angka input DF untuk memanipulasi hasil, dan alasan penyesuaiannya harus objektif berdasarkan konteks organisasi serta ditulis jelas di laporan."*

3. **Dosen: *"Kenapa Target Capability Level-nya ditetapkan Level 3 semua? Tidak terlalu tinggi untuk klinik kecil?"***
   * **Jawaban:** *"Penetapan Level 3 ini mengikuti aturan ambang batas (threshold) resmi COBIT 2019 di sheet Canvas, di mana objective dengan skor $\ge 50$ direkomendasikan mencapai Target Level 3 (proses sudah terdefinisi dan diterapkan secara standar). Nantinya, saat kami ukur kondisi aktualnya (As-Is) dengan rumus NPLF, kemungkinan besar hasilnya masih di bawah Level 3, dan selisih itulah yang akan menjadi dasar Gap Analysis serta rekomendasi perbaikan yang realistis bagi poliklinik."*