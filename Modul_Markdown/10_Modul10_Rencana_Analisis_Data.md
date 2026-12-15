# TUGAS PERTEMUAN 10 – PENYUSUNAN RENCANA ANALISIS DATA (ANALYSIS PLAN)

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

- [A. Matriks Analysis Plan Lengkap](#a-matriks-analysis-plan-lengkap)
- [B. Kontrak Kerja Pra-Eksperimen (Anti-HARKing & Anti-p-Hacking)](#b-kontrak-kerja-pra-eksperimen-anti-harking--anti-p-hacking)
- [C. Rencana Pelaporan Tabel, Grafik, & Kriteria Interpretasi](#c-rencana-pelaporan-tabel-grafik--kriteria-interpretasi)

---

## A. Matriks Analysis Plan Lengkap

Tabel berikut merupakan kontrak analisis pra-eksperimen yang memetakan keselarasan **RQ1–RQ3 (Modul 3) → Variabel (Modul 6) → Blok Eksperimen & Hipotesis (Modul 7) → Data, Metode, dan Output Evaluasi**:

| Pertanyaan Riset | Data Diperlukan | Metode / Algoritma | Output / Metrik Evaluasi |
|---|---|---|---|
| **RQ 1**<br>(Komparasi Utama: *Visual Retrieval* vs Baseline Mayoritas) | 70% *training set* (database referensi) + 15% *validation set* (kalibrasi *k*, *voting*, dan pemilihan 1 model terbaik) + 15% *test set* terkunci; seluruh citra base TH13 telah melewati *HUD cropping/masking* (**C3, C4**). | Pembanding **Baseline kelas mayoritas** vs **1-stage *visual retrieval*** (*embedding* ternormalisasi L2 + *cosine similarity* + *k*-NN *voting*) memakai 3 *backbone pre-trained*: **ResNet50**, **DINOv2 ViT-S**, dan **DINOv2 ViT-B** (**X1**). Uji signifikansi inferensial memakai **uji McNemar ($\alpha = 0,05$)** antara 1 metode terbaik hasil validasi vs baseline pada *test set*; perbandingan antar-model lainnya dilaporkan secara deskriptif. | **Top-1 Accuracy**, **Top-3 Accuracy** (**Y1**), **Macro-F1** (**Y2**), selisih $\Delta$ poin persentase terhadap baseline (target praktis $\ge 10$ pp), nilai $p$ uji McNemar ($H_0$ vs $H_1$), dan *confusion matrix* pada *test set*. |
| **RQ 2**<br>(Sensitivitas Ukuran Database Referensi) | Subset acak terstratifikasi sebesar **25%, 50%, 75%, dan 100%** dari *training set* (diulang menggunakan **3 *random seed* tetap**) + 15% *test set* terkunci yang sama (**X2, C3, C5**). | *Visual retrieval* 1 tahap memakai **1 *backbone* terbaik hasil validasi RQ1** dengan nilai *k* dan aturan *voting* tetap terkunci dari *validation set* (**C4**). | Tabel dan **kurva garis sensitivitas** *Top-1 Accuracy*, *Top-3 Accuracy* (**Y1**), dan *Macro-F1* (**Y2**) pada 4 proporsi database, dilaporkan sebagai **rata-rata $\pm$ simpangan baku** dari 3 *random seed*. |
| **RQ 3**<br>(*Trade-off* Kompleksitas Model vs Efisiensi) | Seluruh citra 15% *test set* terkunci (pasca-*HUD cropping/masking*) yang dieksekusi pada spesifikasi perangkat keras/lunak seragam (**C5**). | Pengukuran *latency* inferensi ujung-ke-ujung per gambar (praproses + ekstraksi *embedding* + pencarian *retrieval*) pada *batch size* = 1 setelah tahap *warm-up* memakai `time.perf_counter()` (dengan sinkronisasi GPU bila memakai GPU) untuk **ResNet50**, **DINOv2 ViT-S**, dan **DINOv2 ViT-B** (**X1**). | **Median *latency* inferensi (ms/gambar)** (**Y3**), **visualisasi *boxplot*** sebaran *latency* tiap *backbone*, serta **grafik *trade-off*** perbandingan performa (*Top-1 Accuracy* & *Macro-F1*) terhadap *latency*. |

---

## B. Kontrak Kerja Pra-Eksperimen (Anti-*HARKing* & Anti-*p-Hacking*)

Untuk mencegah *HARKing* (*Hypothesizing After the Results are Known*) dan *p-hacking*, seluruh langkah analisis di bawah ini **dikunci sebelum *test set* dijalankan**:

1. **Penguncian Dataset & Praproses:** Berkas partisi **70/15/15** (*Stratified Group Split* per base dan kreator) serta skrip *HUD cropping/masking* dikunci pasca-audit Modul 9.
2. **Kalibrasi Eksklusif di *Validation Set*:** Nilai tetangga terdekat `k`, skema *voting* (*majority* vs *distance-weighted*), dan pemilihan **1 *backbone* terbaik** untuk uji utama RQ1 maupun eksperimen RQ2 ditetapkan dan dicatat sebelum menyentuh *test set*.
3. **Eksekusi Tunggal pada *Test Set* Terkunci:** Ketiga *backbone* dan *baseline* kelas mayoritas dievaluasi **satu kali** pada 15% *test set* terkunci memakai konfigurasi yang telah dikunci (`scikit-learn` untuk metrik klasifikasi, `statsmodels`/`scipy` untuk uji McNemar).
4. **Kepatuhan Pelaporan Hasil Nihil (*Null Results*):** Bila hasil uji McNemar pada RQ1 memperoleh $p \ge 0,05$ atau selisih $\Delta < 10$ poin persentase, kesimpulan **tidak ditolak ($H_0$ dipertahankan)** dan dilaporkan secara transparan beserta nilai $p$, selisih performa, dan jumlah sampel uji tanpa mengubah hipotesis maupun menukar model pasca-eksperimen.
5. **Determinisme & Pencatatan Lingkungan:** Seluruh pengulangan RQ2 menggunakan **3 *random seed* tetap** yang dicatat bersama versi pustaka (`requirements.txt`) dan spesifikasi perangkat keras/lunak (**C5**).

---

## C. Rencana Pelaporan Tabel, Grafik, & Kriteria Interpretasi

| Fokus RQ | Tabel / Visualisasi yang Dihasilkan | Kriteria Interpretasi yang Dikunci |
|---|---|---|
| **RQ 1** | **Tabel Komparasi Metode** (*Baseline*, ResNet50, DINOv2 ViT-S, ViT-B) + ***Confusion Matrix*** model terbaik. | Sistem dinyatakan unggul secara statistik jika uji McNemar antara 1 model terbaik hasil validasi vs *baseline* menghasilkan $p < 0,05$ dengan arah positif ($n_{01} > n_{10}$), dan unggul secara praktis jika selisih *Top-1 Accuracy* $\Delta \ge 10$ pp disertai kenaikan *Macro-F1* dan *Top-3 Accuracy*. |
| **RQ 2** | **Grafik Kurva Sensitivitas** (sumbu X: 25%, 50%, 75%, 100% database; sumbu Y: *Top-1*, *Top-3*, *Macro-F1* sebagai rata-rata $\pm$ SD). | Mengamati laju kenaikan atau penurunan akurasi saat ukuran database berkurang serta titik mulai melandai (*diminishing returns*) untuk menilai ketahanan sistem saat data referensi terbatas. |
| **RQ 3** | **Grafik *Scatter Trade-off*** (Performa vs Median *Latency* ms/gambar) + ***Boxplot* Sebaran *Latency***. | Mengidentifikasi *backbone* yang paling seimbang antara akurasi (*Top-1* / *Macro-F1*) dan kecepatan inferensi per gambar tanpa memilih ulang hipotesis RQ1. |
