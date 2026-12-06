# TUGAS PERTEMUAN 3 – MATRIKS KESELARASAN MASALAH – RQ – TUJUAN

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

- [A. Matriks Keselarasan Masalah – RQ – Tujuan](#a-matriks-keselarasan-masalah--rq--tujuan)

---

## A. Matriks Keselarasan Masalah – RQ – Tujuan

Penelitian ini dibatasi pada Town Hall 13 (TH13). Berdasarkan data Supercell Developer API (1 Agustus–30 September 2026), peluang 3 bintang pada serangan antar-TH setara paling rendah pada kelompok TH10–TH14, yaitu 28,0–32,4% (gabungan 30,5%; CI 95%: 28,8–32,2; n = 2.882), sedangkan TH15 ke atas berkisar 39,8–61,1%. Perbedaan antar level di dalam kelompok TH10–TH14 tidak dapat dibedakan secara statistik karena interval kepercayaannya saling tumpang tindih, sehingga TH13 tidak diklaim sebagai level tersulit. TH13 dipilih dari kelompok tersebut karena memiliki jumlah serangan terbesar (n = 726; 3 bintang 30,4%; CI 95%: 27,2–33,9), sehingga estimasi masalahnya paling stabil, dan karena diperkirakan memiliki sumber video serangan yang cukup untuk pembangunan dataset. Perkiraan ketersediaan sumber ini akan dikonfirmasi melalui pilot pada tahap pengumpulan data; bila tidak terpenuhi, penelitian dialihkan ke TH12 (30,8%; n = 601) dengan rancangan yang sama. "Berhasil" didefinisikan sebagai serangan yang meraih 3 bintang.

| Komponen | Rumusan Teks | Indikator Ketercapaian |
|---|---|---|
| **Tujuan Utama** | Membangun dan mengevaluasi sistem rekomendasi komposisi pasukan (serangan 3 bintang) dari screenshot base Clash of Clans TH13 berbasis *visual retrieval* dengan *embedding* citra *pre-trained*, serta membandingkannya dengan baseline sederhana. | Sistem *visual retrieval* terbangun dan dievaluasi pada *test set* TH13 dibandingkan terhadap baseline kelas mayoritas. |
| **RQ 1** (Komparasi / Pengaruh) | Sejauh mana sistem *visual retrieval* menggunakan *embedding* CNN dan Vision Transformer (DINOv2) meningkatkan Top-1 accuracy, Top-3 accuracy, dan Macro-F1 rekomendasi komposisi pasukan pada TH13 dibandingkan baseline kelas mayoritas? | Top-1 dan Top-3 accuracy serta Macro-F1 pada *test set* dengan CI 95% (bootstrap per base). Peningkatan signifikan pada α = 0,05 (uji McNemar atau *paired bootstrap*). Target sementara: ≥ 10 poin persentase di atas baseline mayoritas. |
| **RQ 2** (Ketahanan / Sensitivitas Data) | Bagaimana pengaruh ukuran database referensi (25%, 50%, 75%, dan 100% dari data latih) terhadap performa rekomendasi komposisi pasukan pada skema pembagian data anti-*leakage* (*group split* per base dan per kreator)? | Kurva Top-1 accuracy, Top-3 accuracy, dan Macro-F1 terhadap 4 ukuran database (rata-rata ± simpangan baku dari beberapa pengulangan pengambilan sampel acak). |
| **RQ 3** (Validasi / Trade-off Efisiensi) | Bagaimana *trade-off* antara kompleksitas *backbone* ekstraksi fitur (model ringan vs besar, mis. ResNet50, DINOv2 ViT-S, dan DINOv2 ViT-B) terhadap performa rekomendasi dan *latency* inferensi? | Grafik perbandingan performa (Top-1/Macro-F1) vs *latency* inferensi per gambar (ms; median dan *boxplot* dari beberapa pengulangan). |
