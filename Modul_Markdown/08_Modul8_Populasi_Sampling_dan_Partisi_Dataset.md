# TUGAS PERTEMUAN 8 – POPULASI, PROTOKOL SAMPLING, & PARTISI DATASET

**Diajukan untuk memenuhi tugas mata kuliah Metodologi Penelitian Praktikum**

**Oleh:**

| NIM | Nama |
|---|---|
| 241524017 | Muhammad Arrafi Reva R.A. |
| 241524031 | Zaidan Arkan Azharuddya A. |

Program Studi Sarjana Terapan Teknik Informatika
Jurusan Teknik Komputer dan Informatika
Politeknik Negeri Bandung
2026

---

## Daftar Isi

- [A. Spesifikasi Dataset & Protokol Data](#a-spesifikasi-dataset--protokol-data)
- [B. Populasi, Teknik Sampling, & Protokol Pengumpulan](#b-populasi-teknik-sampling--protokol-pengumpulan)
- [C. Strategi Partisi Anti-Leakage & Opsi Cross-Validation](#c-strategi-partisi-anti-leakage--opsi-cross-validation)

---

## A. Spesifikasi Dataset & Protokol Data

Tabel berikut merangkum spesifikasi rancangan dataset dan protokol pengumpulan data sebelum tahap kurasi final dieksekusi (selaras dengan kontrol **C1–C4** pada Modul 6 dan Tahap 1–4 pada Modul 7):

| Atribut Dataset | Spesifikasi Penelitian Anda |
|---|---|
| **Sumber / Repositori Data** | Observasi dan kurasi mandiri dari video serangan publik *Clash of Clans* (YouTube) untuk pasangan screenshot base–komposisi pasukan 3 bintang **Town Hall 13 (TH13)**; penetapan ruang lingkup TH13 merujuk pada data empiris Supercell Developer API (43.940 serangan, 1 Agustus–30 September 2026). |
| **Total Jumlah Sampel** | Target pengumpulan terkurasi pasca-deduplikasi **minimal 150–300 pasangan screenshot base unik–komposisi pasukan 3 bintang** pada minimal 5 kelas komposisi pasukan *meta* TH13 (target $\ge 30$ sampel per kelas, dikonfirmasi melalui tahap *pilot*; jika kuota tidak terpenuhi, jalur dialihkan ke **TH12** dengan rancangan yang sama). |
| **Kriteria Inklusi & Eksklusi** | **Inklusi:** (1) Serangan setara TH13 yang terbukti meraih **3 bintang** pada layar hasil akhir; (2) *Frame* pra-serangan utuh tepat sebelum pasukan pertama diturunkan; (3) Bar pasukan di video terbaca jelas untuk pelabelan objektif; (4) Resolusi video minimal 720p.<br>**Eksklusi:** (1) Serangan 0–2 bintang atau beda level TH; (2) Screenshot kabur, terpotong, atau area base tertutup *overlay*/*webcam*; (3) Duplikat persis antar-video; (4) Kelas komposisi pasukan sangat langka yang tidak memenuhi kuota *pilot* (digabung atau dieksklusi sesuai protokol). |
| **Rasio Pembagian Data** | **Training (Database Referensi): 70% \| Validation: 15% \| Testing: 15%** menggunakan ***Stratified Group Split*** berdasarkan kelompok *layout* base (`base_group_id`) dan kreator video (`creator_id`), dengan berkas daftar partisi dikunci sebelum eksperimen (**C3**). |
| **Penanganan Data Imbalance** | (1) **Kuota kurasi seimbang** antar kelas *meta* saat pengumpulan data; (2) Evaluasi wajib memakai ***Macro-F1*** (**Y2**) agar seluruh kelas dinilai setara; (3) Opsi *distance-weighted voting* berbasis *cosine similarity* pada *k* tetangga terdekat yang dikalibrasi di *validation set* (tanpa *oversampling* sintetis seperti SMOTE karena pendekatan *visual retrieval* 1 tahap tidak melatih bobot model dan citra sintetis tidak merepresentasikan *layout* base nyata). |

---

## B. Populasi, Teknik Sampling, & Protokol Pengumpulan

1. **Populasi Target & Unit Sampel:**  
   Populasi penelitian adalah seluruh rekaman serangan 3 bintang antar-Town Hall 13 setara pada permainan *Clash of Clans* yang dipublikasikan secara terbuka. Setiap **unit sampel** terdiri atas tepat **1 tangkapan layar (*screenshot*) layout base pra-serangan** yang dipasangkan dengan **1 label kelas komposisi pasukan *meta*** pemenang serangan tersebut (**C2**); setelah label dicatat, elemen HUD (bar pasukan dan identitas pemain) dibersihkan seragam (**C4**).
2. **Teknik Sampling (*Purposive Sampling* Lintas Kreator):**  
   Pengambilan sampel dilakukan secara *purposive* mengikuti kriteria inklusi–eksklusi di atas dari beragam kreator dan kanal YouTube (tidak bertumpu pada 1 kreator saja) agar variasi tata letak base dan komposisi pasukan lebih representatif.
3. **Verifikasi Tahap *Pilot* & Jalur Cadangan TH12:**  
   Sebelum kurasi penuh, dilakukan tahap *pilot* untuk mengonfirmasi ketersediaan minimal 5 kelas pasukan *meta* TH13 beserta kecukupan sampelnya ($\ge 30$ sampel per kelas). Apabila ambang tersebut tidak tercapai, ruang lingkup penelitian dialihkan ke **TH12** (30,8% *3-star rate*; $n = 601$ pada data API Supercell) tanpa mengubah arsitektur maupun rancangan eksperimen.
4. **Skema Metadata Minimal per Sampel:**  
   Setiap sampel dicatat dalam tabel metadata terstruktur dengan kolom `sample_id`, `base_group_id`, `creator_id`, `th_level`, `army_class`, dan `split` (*train* / *val* / *test*) untuk mendukung audit anti-*leakage* serta *reproducibility*.

---

## C. Strategi Partisi Anti-Leakage & Opsi Cross-Validation

- **Penguncian Partisi Utama (70 / 15 / 15):**  
  Pembagian data dilakukan menggunakan ***Stratified Group Split*** agar proporsi tiap kelas *meta* tetap terjaga sekaligus menjamin dua syarat ketat (**C3**):
  1. Tidak ada *layout* base yang sama atau hasil salinan (`base_group_id` sama) muncul di lebih dari satu partisi.
  2. Tidak ada video dari kreator yang sama (`creator_id` sama) terpisah antara *training set* (database referensi) dan *test set*, guna mencegah model mencocokkan gaya penyuntingan atau warna antarmuka kreator.
  3. **Test Set (15%)** dikunci sejak awal dan **tidak pernah disentuh** selama pemilihan nilai `k`, aturan *voting*, maupun pemilihan 1 model utama RQ1.
- **Opsi *K-Fold Stratified Group Cross-Validation*:**  
  Apabila jumlah sampel final pasca-*pilot* berada pada batas bawah target (mendekati 150 sampel), dapat dijalankan ***5-Fold Stratified Group Cross-Validation*** **secara eksklusif di dalam 85% pool non-uji (*training* + *validation*)** untuk menstabilkan kalibrasi nilai `k` dan skema *voting* (**C4**). Setelah parameter optimal terkunci, seluruh 70% *training set* tetap dipakai sebagai database referensi saat mengevaluasi 15% *test set* terkunci secara tunggal (sejalan dengan Blok 1–3 pada Modul 7).
