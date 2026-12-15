# TUGAS PERTEMUAN 6 – IDENTIFIKASI VARIABEL, KONSTRUK, & DEFINISI OPERASIONAL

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

- [A. Glosarium Singkat](#a-glosarium-singkat)
- [B. Peta Konstruk, RQ, dan Variabel](#b-peta-konstruk-rq-dan-variabel)
- [C. Tabel Operasionalisasi Variabel](#c-tabel-operasionalisasi-variabel)
- [D. Rencana Perbandingan & Grafik Utama](#d-rencana-perbandingan--grafik-utama)
- [E. Keterbatasan Penelitian](#e-keterbatasan-penelitian)

---

## A. Glosarium Singkat

| Istilah | Arti Sederhana |
|---|---|
| *Visual embedding* & *retrieval* | Mengubah gambar base menjadi vektor angka memakai model *pre-trained*, lalu mencari beberapa base paling mirip di database referensi. |
| Top-1 / Top-3 Accuracy | Persentase sampel uji yang kelas pasukan benarnya muncul pada rekomendasi peringkat pertama / tiga teratas. |
| Macro-F1 | Rata-rata F1-score dari seluruh kelas komposisi pasukan dengan bobot setara antar kelas. |
| Uji McNemar ($\alpha = 0,05$) | Uji statistik non-parametrik untuk memastikan selisih ketepatan prediksi dua metode pada data uji yang sama bermakna secara statistik. |
| *Data leakage* | Kebocoran data akibat layout base atau sumber kreator yang sama muncul di database referensi dan data uji sekaligus, atau akibat elemen HUD (bar pasukan) ikut terbaca pada screenshot. |

---

## B. Peta Konstruk, RQ, dan Variabel

Seluruh konstruk dan variabel diturunkan langsung dari **RQ1–RQ3 pada Modul 3**:

| Konstruk | RQ Terkait | Pemetaan Variabel |
|---|---|---|
| **K1.** Efektivitas rekomendasi | RQ1 | `X1 -> Y1, Y2` |
| **K2.** Sensitivitas ukuran database | RQ2 | `X2 -> Y1, Y2` |
| **K3.** Efisiensi komputasi (*trade-off*) | RQ3 | `X1 -> Y1, Y2, Y3` |

---

## C. Tabel Operasionalisasi Variabel

> **Catatan:** Daftar kelas pasukan *meta* TH13 dikunci pada tahap pembangunan dataset (Modul 08), sedangkan nilai tetangga terdekat `k`, aturan *voting*, dan 1 model utama RQ1 dikunci pada *validation set* sebelum evaluasi *test set*.

### C.1 Variabel Bebas (*Independent Variables*)

| ID | Nama Variabel | Definisi Konseptual | Indikator / Metrik | Skala / Satuan | Alat Ukur / Script |
|---|---|---|---|---|---|
| **X1** | Metode / *Backbone* Ekstraksi Fitur | Pendekatan rekomendasi serta jenis dan ukuran model *pre-trained* yang mengekstrak vektor fitur screenshot base | 4 level: (1) Baseline kelas mayoritas pada data latih; (2) *Retrieval* CNN *pre-trained* (ResNet50); (3) *Retrieval* ViT ringan (DINOv2 ViT-S); (4) *Retrieval* ViT lebih besar (DINOv2 ViT-B) | Nominal (4 kategori) | Skrip konfigurasi eksperimen |
| **X2** | Ukuran Database Referensi | Proporsi sampel base referensi dari data latih yang diindeks pada proses pencarian kemiripan | 4 level proporsi: 25%, 50%, 75%, dan 100% dari total data latih pada metode terbaik hasil validasi RQ1 (diulang dengan 3 *random seed* tetap) | Rasio (%) | Skrip *subsampling* indeks referensi |

### C.2 Variabel Terikat (*Dependent Variables*)

| ID | Nama Variabel | Definisi Konseptual | Indikator / Metrik | Skala / Satuan | Alat Ukur / Script |
|---|---|---|---|---|---|
| **Y1** | Akurasi Komposisi Pasukan | Ketepatan sistem menempatkan komposisi pasukan yang benar pada peringkat rekomendasi teratas | Top-1 Accuracy dan Top-3 Accuracy pada *test set* | Rasio (0–1 atau %) | Skrip evaluasi (`sklearn.metrics.accuracy_score` / Top-k) |
| **Y2** | Macro-F1 Komposisi Pasukan | Keseimbangan ketepatan prediksi antar seluruh kelas komposisi pasukan | Skor Macro-F1 rata-rata seluruh kelas pada *test set* | Rasio (0–1) | `sklearn.metrics.f1_score(average="macro")` |
| **Y3** | *Latency* Inferensi | Waktu komputasi memproses 1 gambar screenshot hingga daftar rekomendasi keluar | Median waktu inferensi per gambar (*batch size* = 1) setelah tahap *warm-up* | Rasio (ms/gambar) | `time.perf_counter()` (dengan sinkronisasi GPU jika memakai GPU) |

### C.3 Variabel Kontrol (*Control Variables*)

| ID | Aspek Pengendalian | Aturan Kontrol | Cara Verifikasi / Alat |
|---|---|---|---|
| **C1** | Ruang Lingkup Data | Dibatasi pada **Town Hall 13** (TH12 dipakai hanya bila jalur cadangan aktif) dengan syarat serangan berhasil **3 bintang**. | Filter metadata & protokol pengumpulan |
| **C2** | Standar Pelabelan | 1 screenshot base per serangan sebelum pasukan pertama diturunkan; kelas *meta* minimal 5 kategori dengan kesepakatan antar pelabel minimal 80% pada sampel uji coba. | Panduan & log pelabelan |
| **C3** | Pembagian Data Anti-*Leakage* | Rasio partisi **70% Latih (Referensi) / 15% Validasi / 15% Uji** memakai ***group split*** per layout base dan per kreator video; *test set* dikunci dan tidak dipakai untuk *tuning*. | Skrip & berkas daftar partisi terkunci |
| **C4** | Praproses & Aturan *Retrieval* | Pemotongan/penutupan area HUD (*cropping/masking* bar pasukan bawah & identitas pemain) secara seragam sebagai kontrol tetap; praproses gambar sesuai standar resmi masing-masing *backbone*; metrik jarak (*cosine similarity*), nilai `k`, dan aturan *voting* ditentukan pada *validation set* lalu dikunci. | Konfigurasi validasi & skrip *retrieval* |
| **C5** | Reproducibility Lingkungan Uji | *Random seed* tetap (3 pengulangan pada RQ2), spesifikasi hardware/software dicatat lengkap, dan benchmark *latency* dijalankan pada kondisi perangkat yang seragam. | `requirements.txt` & log spesifikasi sistem |

---

## D. Rencana Perbandingan & Grafik Utama

Dihitung langsung dari variabel terikat (`Y1–Y3`) sesuai rancangan Modul 3:

| Fokus RQ | Perbandingan / Analisis yang Dihasilkan |
|---|---|
| **RQ1** | Tabel perbandingan Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 antara baseline kelas mayoritas vs 3 model *retrieval*; selisih dalam poin persentase (target $\ge 10$ poin) dan nilai $p$ dari **uji McNemar ($\alpha = 0,05$)** antara metode terbaik hasil validasi vs baseline (perbandingan antar-model lainnya dilaporkan secara deskriptif). |
| **RQ2** | Kurva garis sensitivitas Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 (rata-rata $\pm$ simpangan baku dari 3 *random seed*) terhadap ukuran database 25%, 50%, 75%, dan 100%. |
| **RQ3** | Grafik perbandingan *trade-off* antara performa (Top-1 Accuracy / Macro-F1) dan median *latency* (ms/gambar) untuk ResNet50, DINOv2 ViT-S, dan DINOv2 ViT-B. |

---

## E. Keterbatasan Penelitian

1. Pendekatan *embedding* global menangkap kemiripan visual layout base secara keseluruhan, namun tidak mendeteksi posisi spesifik tiap bangunan pertahanan secara eksplisit.
2. Faktor non-visual seperti level *hero*, *equipment*, isi *Clan Castle*, dan keterampilan penyerang tidak tampak pada screenshot base sehingga tidak dimodelkan.
3. Video serangan publik cenderung bias terhadap serangan sukses oleh pemain terampil.
4. Layout base populer sering disalin ulang oleh banyak pemain sehingga berisiko muncul di beberapa video berbeda; hal ini dimitigasi melalui pengecekan duplikasi visual dan *group split* per base serta per kreator (**C3**).
