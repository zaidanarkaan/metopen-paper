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

- [A. Penetapan Ruang Lingkup (TH13)](#a-penetapan-ruang-lingkup-th13)
- [B. Matriks Keselarasan Masalah – RQ – Tujuan](#b-matriks-keselarasan-masalah--rq--tujuan)
- [C. Evaluasi Singkat Kriteria FINER](#c-evaluasi-singkat-kriteria-finer)

---

## A. Penetapan Ruang Lingkup (TH13)

Penelitian ini dibatasi pada **Town Hall 13 (TH13)**. Berdasarkan data Supercell Developer API (1 Agustus–30 September 2026), peluang 3 bintang pada serangan antar-TH setara paling rendah berada pada kelompok TH10–TH14, yaitu 28,0–32,4% (gabungan 30,5%; CI 95%: 28,8–32,2; $n = 2.882$), sedangkan TH15 ke atas berkisar 39,8–61,1%. Karena interval kepercayaan antar-level di dalam kelompok TH10–TH14 saling tumpang tindih, TH13 tidak diklaim sebagai level tersulit secara mutlak. TH13 dipilih karena memiliki jumlah sampel serangan terbesar pada kelompok tersebut ($n = 726$; 3 bintang 30,4%; CI 95%: 27,2–33,9) sehingga estimasi masalahnya paling stabil dan ketersediaan video serangannya diperkirakan mencukupi. Ketersediaan data video diverifikasi terlebih dahulu melalui tahap *pilot* pengumpulan data; apabila tidak mencukupi, penelitian dialihkan ke **TH12** (30,8%; $n = 601$) dengan rancangan yang sama. Kriteria serangan "berhasil" didefinisikan sebagai serangan yang memperoleh **3 bintang**.

---

## B. Matriks Keselarasan Masalah – RQ – Tujuan

| Komponen | Rumusan Teks | Indikator Ketercapaian |
|---|---|---|
| **Tujuan Utama** | Membangun dan mengevaluasi sistem rekomendasi komposisi pasukan (serangan 3 bintang) dari screenshot base Clash of Clans TH13 berbasis *visual retrieval* (*embedding* CNN dan DINOv2) dibandingkan baseline kelas mayoritas. | Sistem *visual retrieval* 1 tahap terbangun dan dievaluasi secara terkontrol pada *test set* TH13 terhadap baseline kelas mayoritas. |
| **RQ 1** (Komparasi / Pengaruh) | Sejauh mana sistem *visual retrieval* menggunakan *embedding* CNN (ResNet50) dan Vision Transformer (DINOv2 ViT-S, ViT-B) meningkatkan Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 rekomendasi komposisi pasukan pada TH13 dibandingkan baseline kelas mayoritas? | Skor Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 pada *test set*; peningkatan 1 metode terbaik hasil validasi terhadap baseline kelas mayoritas diuji dengan **uji McNemar ($\alpha = 0,05$)** dengan target peningkatan praktis $\ge 10$ poin persentase (perbandingan antar-model lainnya dilaporkan secara deskriptif). |
| **RQ 2** (Sensitivitas Ukuran Database) | Bagaimana pengaruh ukuran database referensi (25%, 50%, 75%, dan 100% dari data latih) pada metode terbaik hasil validasi RQ1 terhadap performa rekomendasi komposisi pasukan pada skema pembagian data anti-*leakage* (*group split* per base dan per kreator)? | Kurva perubahan Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 pada 4 proporsi database, dilaporkan sebagai rata-rata $\pm$ simpangan baku dari **3 pengulangan acak (*random seed* tetap)**. |
| **RQ 3** (Trade-off Efisiensi) | Bagaimana *trade-off* antara kompleksitas *backbone* ekstraksi fitur (ResNet50, DINOv2 ViT-S, dan DINOv2 ViT-B) terhadap performa rekomendasi dan *latency* inferensi per gambar? | Grafik perbandingan performa (Top-1 Accuracy & Macro-F1) vs **median *latency* inferensi (ms per gambar)** antar ketiga *backbone*. |

---

## C. Evaluasi Singkat Kriteria FINER

| Kriteria | Pemenuhan pada Rancangan RQ1–RQ3 |
|---|---|
| **F** *(Feasible)* | Cukup menggunakan model *pre-trained* (tanpa *training* ulang atau anotasi *bounding box*), sumber video publik, dan komputasi standar perkuliahan. |
| **I** *(Interesting)* | Menjawab masalah nyata pemain game strategi populer (*Clash of Clans*) dengan menghubungkan visi komputer dan rekomendasi taktis. |
| **N** *(Novel)* | Belum ada studi atau dataset terbuka yang memetakan screenshot base statis CoC TH13 langsung ke komposisi pasukan 3 bintang lewat *visual retrieval*. |
| **E** *(Ethical)* | Menggunakan data publik dari API resmi dan video terbuka dengan anonimisasi tag/identitas pemain serta tanpa pelanggaran privasi. |
| **R** *(Relevant)* | Selaras dengan bidang *Computer Vision* (D4 Teknik Informatika) dan menghasilkan prototipe serta dataset terstruktur yang berguna bagi riset lanjutan. |
