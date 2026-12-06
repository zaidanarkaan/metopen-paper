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
- [D. Analisis Turunan](#d-analisis-turunan)
- [E. Keterbatasan](#e-keterbatasan)

> **(usulan)** = keputusan sementara yang dikonfirmasi lewat tahap *pilot* pengumpulan data.
> **(isi)** = diisi setelah lingkungan eksperimen final ditetapkan.

---

## A. Glosarium Singkat

| Istilah | Arti Sederhana |
|---|---|
| *Visual embedding* & *retrieval* | Mengubah gambar base menjadi daftar angka (vektor fitur) memakai model *pre-trained*, lalu mencari beberapa base paling mirip di database referensi |
| Top-1 / Top-3 accuracy | Persentase kasus yang jawaban benarnya muncul di rekomendasi pertama / tiga teratas |
| Macro-F1 | Nilai ketepatan yang dirata-rata adil antar semua kelas komposisi pasukan (termasuk kelas yang sampelnya lebih sedikit) |
| CI 95% (bootstrap) | Rentang nilai yang kemungkinan besar memuat hasil sebenarnya, dihitung dengan mengambil sampel ulang dari data uji |
| McNemar / *paired bootstrap* | Uji statistik untuk memastikan selisih performa dua metode pada data uji yang sama memang nyata, bukan kebetulan (α = 0,05) |
| Kebocoran data (*data leakage*) | Base yang sama atau sangat mirip muncul di database referensi dan data uji sekaligus, sehingga akurasi terlihat tinggi secara semu |

---

## B. Peta Konstruk, RQ, dan Variabel

Seluruh konstruk dan variabel diturunkan langsung dari **RQ1–RQ3 pada Modul 3 (revisi)**:

| Konstruk | RQ | Variabel Terkait |
|---|---|---|
| K1. Efektivitas rekomendasi | RQ1 | X1 → Y1, Y2 |
| K2. Sensitivitas ukuran database | RQ2 | X2 → Y1, Y2 |
| K3. Efisiensi komputasi (*trade-off*) | RQ3 | X1 → Y1, Y2, Y3 |

---

## C. Tabel Operasionalisasi Variabel

### C.1 Variabel Bebas (*Independent Variables*)

| ID | Nama Variabel | Definisi Konseptual | Indikator / Metrik | Skala | Alat Ukur |
|---|---|---|---|---|---|
| **X1** | Metode / *Backbone* Ekstraksi Fitur | Cara menghasilkan rekomendasi serta jenis dan ukuran model *pre-trained* yang mengubah screenshot base menjadi vektor fitur | 4 level:<br>(1) Baseline kelas mayoritas pada data latih;<br>(2) *Retrieval* CNN *pre-trained* (mis. ResNet50 / EfficientNetV2-S);<br>(3) *Retrieval* ViT ringan (DINOv2 ViT-S);<br>(4) *Retrieval* ViT lebih besar (DINOv2 ViT-B) | Nominal | Konfigurasi eksperimen |
| **X2** | Ukuran Database Referensi | Proporsi base referensi dari data latih yang tersedia untuk dicari pada proses *retrieval* | 25%, 50%, 75%, dan 100% dari data latih; dipilih acak dan diulang beberapa kali pada metode terbaik dari RQ1 **(usulan)** | Rasio; % | Penghitung entri indeks |

### C.2 Variabel Terikat (*Dependent Variables*)

| ID | Nama Variabel | Definisi Konseptual | Indikator / Metrik | Skala | Alat Ukur |
|---|---|---|---|---|---|
| **Y1** | Akurasi Komposisi Pasukan | Seberapa sering komposisi pasukan yang benar muncul di peringkat teratas rekomendasi | Top-1 dan Top-3 accuracy; CI 95% bootstrap per base | Rasio; 0–1 | Skrip evaluasi prediksi vs label data uji |
| **Y2** | Macro-F1 Komposisi Pasukan | Ketepatan rekomendasi yang adil antar semua kelas komposisi pasukan | Macro-F1 | Rasio; 0–1 | `sklearn.metrics.f1_score(average="macro")` |
| **Y3** | *Latency* Inferensi | Waktu memproses 1 screenshot base hingga rekomendasi keluar (ekstraksi *embedding* + pencarian *retrieval*) | *Latency* total dan per tahap (ekstraksi fitur dan pencarian), dalam ms per gambar; median dan *boxplot* antar pengulangan | Rasio; ms | `time.perf_counter` (dengan sinkronisasi GPU bila memakai GPU) |

### C.3 Variabel Kontrol (*Control Variables*)

| ID | Kelompok Kontrol | Isi Pengendalian | Alat Ukur |
|---|---|---|---|
| **C1** | Ruang lingkup | Penelitian dibatasi pada Town Hall 13 (TH12 hanya dipakai bila jalur cadangan aktif); kriteria serangan "berhasil" = 3 bintang. | Filter metadata, protokol pelabelan |
| **C2** | Definisi & pelabelan data | Satu screenshot base per serangan, diambil sebelum pasukan pertama dikerahkan; minimal 5 kelas komposisi pasukan meta TH13, kelas dengan sampel terlalu sedikit digabung **(usulan)**; kesepakatan dua pelabel pada sebagian sampel minimal 80% **(usulan)**. | Protokol pelabelan |
| **C3** | Pembagian data anti-*leakage* | Pembagian berbasis grup (*group split*) per base dan per kreator; rasio database referensi (latih) / validasi / uji = 70/15/15 **(usulan)**; tidak ada base yang sama atau sangat mirip di lebih dari satu partisi; data uji tidak dipakai menyetel parameter; satu berkas pembagian terkunci untuk semua metode. | File pembagian data terkunci |
| **C4** | Pengaturan praproses & *retrieval* | Praproses gambar seragam sesuai standar masing-masing *backbone*; jumlah tetangga (`k`), metrik kemiripan (*cosine similarity*), dan aturan *voting* dipilih pada data validasi lalu dikunci sebelum pengujian pada data uji. | Skrip & konfigurasi validasi |
| **C5** | Lingkungan uji & keterulangan | *Random seed* tetap; hasil pengulangan dilaporkan sebagai rata-rata ± simpangan baku; spesifikasi hardware dan software (CPU, GPU, RAM, versi Python, PyTorch) dicatat **(isi)**; pengukuran *latency* memakai *batch size* 1, pemanasan (*warm-up*) sebelum pengukuran, mode inferensi sama, dan jumlah pengulangan sama **(isi)**. | Config, log sistem, skrip *benchmark* |

---

## D. Analisis Turunan

Dihitung dari variabel terikat di atas, bukan variabel terpisah:

| Analisis | Dihitung dari | Cara |
|---|---|---|
| Selisih terhadap baseline | Y1, Y2 | Selisih dalam poin persentase terhadap baseline kelas mayoritas; target sementara ≥ 10 poin persentase; diuji signifikansinya pada α = 0,05 (uji McNemar atau *paired bootstrap*) |
| Kurva sensitivitas & *trade-off* | X2 terhadap Y1, Y2 (RQ2);<br>X1 terhadap Y1, Y2, Y3 (RQ3) | Grafik akurasi/Macro-F1 terhadap ukuran database (RQ2) dan grafik perbandingan akurasi vs *latency* antar *backbone* (RQ3) |

---

## E. Keterbatasan

1. Pendekatan *embedding* global menangkap kemiripan visual layout base secara keseluruhan, namun tidak mendeteksi posisi spasial tiap bangunan pertahanan secara eksplisit (dicatat sebagai pengembangan lanjutan / *future work*).
2. Faktor non-visual seperti level hero, *equipment/gear*, isi *Clan Castle*, dan keterampilan pemain tidak terlihat dari screenshot base sehingga tidak dapat dimodelkan.
3. Sumber video publik cenderung bias terhadap serangan yang berhasil 3 bintang oleh kreator terampil.
4. Layout base yang sama sering disalin oleh banyak pemain sehingga dapat muncul di lebih dari satu video; oleh karena itu pemeriksaan kemiripan antar base serta *group split* per base dan per kreator (**C3**) wajib diterapkan, dan kecukupan jumlah sampel per kelas (mis. minimal 30 sampel per kelas) diverifikasi pada tahap *pilot* **(usulan)**.
