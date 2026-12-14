# TUGAS PERTEMUAN 7 – PERANCANGAN DESAIN PENELITIAN & FORMULASI HIPOTESIS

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

- [A. Desain Penelitian yang Dipilih & Skenario Eksperimen](#a-desain-penelitian-yang-dipilih--skenario-eksperimen)
- [B. Formulasi Hipotesis Statistik & Proposisi Eksperimental](#b-formulasi-hipotesis-statistik--proposisi-eksperimental)
- [C. Diagram Alur Desain Eksperimen](#c-diagram-alur-desain-eksperimen)
- [D. Pengendalian Validitas & Mitigasi Ancaman Bias](#d-pengendalian-validitas--mitigasi-ancaman-bias)
- [E. Daftar Pustaka (Format IEEE)](#e-daftar-pustaka-format-ieee)

---

## A. Desain Penelitian yang Dipilih & Skenario Eksperimen

### A.1 Pilihan Desain Penelitian

- `[ ]` Eksperimen Murni
- `[ ]` Quasi-Eksperimen
- `[x]` **Benchmark Komparatif**

**Justifikasi Pemilihan Desain:**  
Penelitian ini menerapkan **Benchmark Komparatif** (*computational comparative experimental design*) karena membandingkan performa beberapa metode komputasional secara terkontrol pada *test set* terkunci yang sama, bukan melakukan penugasan acak (*random assignment*) terhadap subjek manusia seperti pada eksperimen murni. Seluruh konfigurasi variabel bebas (**X1**: metode atau *backbone* ekstraksi fitur; **X2**: ukuran database referensi) dievaluasi secara berpasangan pada kumpulan screenshot base *Clash of Clans* **Town Hall 13 (TH13)** yang identik (jalur cadangan **TH12** bila sampel video tahap *pilot* tidak mencukupi), sementara seluruh variabel kontrol (**C1–C5** pada Modul 6) dijaga konstan agar selisih kinerja benar-benar mencerminkan pengaruh metode yang diuji.

### A.2 Rancangan Skenario Eksperimen (Baseline vs Usulan)

Selaras dengan Tujuan Utama, **RQ1–RQ3** (Modul 3), dan operasionalisasi variabel (Modul 6), desain eksperimen disusun ke dalam **Skenario Baseline** dan **3 Blok Skenario Usulan**:

1. **Skenario Baseline (Pembanding Standar — *Majority-Class Baseline*):**  
   Sistem menghitung distribusi frekuensi kelas komposisi pasukan 3 bintang pada *training set* (70%), lalu memprediksi kelas paling populer sebagai rekomendasi Top-1 dan 3 kelas paling populer sebagai rekomendasi Top-3 secara seragam untuk seluruh sampel *test set* tanpa membaca citra layout base. Baseline ini menjadi batas bawah objektif untuk membuktikan bahwa sistem *visual retrieval* benar-benar memanfaatkan informasi kemiripan layout base, bukan sekadar mengikuti popularitas *meta*.
2. **Skenario Usulan (*1-Stage Pre-Trained Visual Retrieval*):**  
   Setiap screenshot base TH13 (yang telah melalui *cropping/masking* area HUD secara seragam sebagai aturan kontrol tetap **C4**—bukan variasi variabel bebas—agar bebas bocoran ikon bar pasukan) diekstrak menjadi vektor fitur (*embedding*) ternormalisasi L2 menggunakan model *pre-trained* tanpa pelatihan ulang, dicocokkan terhadap indeks database referensi *training set* memakai *cosine similarity*, lalu ditentukan peringkat Top-1 dan Top-3 melalui *voting* pada `k` tetangga terdekat [1], [2], [3]. Nilai `k` dan skema *voting* dikunci pada *validation set* (15%) sebelum evaluasi *test set* (15%).

| Blok & RQ | Skenario yang Dibandingkan | Manipulasi Variabel Bebas | Variabel Terikat & Kontrol Utama |
|---|---|---|---|
| **Blok 1 (RQ1 — Komparasi Utama)** | **Baseline** (kelas mayoritas) vs **Usulan** (*visual retrieval* 1 tahap dengan 3 *backbone pre-trained*) | **X1:** (1) Baseline mayoritas; (2) CNN **ResNet50**; (3) **DINOv2 ViT-S** [1]; (4) **DINOv2 ViT-B** [1] pada 100% database referensi | **Y1** (Top-1 & Top-3 Accuracy), **Y2** (Macro-F1); *group split* 70/15/15 per base & kreator (**C3**), parameter `k` & *voting* terkunci dari *validation set* (**C4**) |
| **Blok 2 (RQ2 — Sensitivitas Data)** | Pengurangan proporsi koleksi base referensi pada *backbone* terbaik hasil validasi RQ1 | **X2:** 25%, 50%, 75%, dan 100% dari *training set* (diulang dengan **3 *random seed* tetap**) | **Y1** (Top-1 & Top-3 Accuracy), **Y2** (Macro-F1) pada *test set* terkunci yang sama; dilaporkan rata-rata $\pm$ simpangan baku (**C3, C5**) |
| **Blok 3 (RQ3 — *Trade-off* Efisiensi)** | Komparasi keseimbangan akurasi dan kecepatan inferensi antar 3 *backbone* usulan | **X1:** **ResNet50** vs **DINOv2 ViT-S** vs **DINOv2 ViT-B** | **Y1, Y2** (performa) vs **Y3** (median *latency* ms/gambar pada *batch size* = 1 setelah *warm-up* pada perangkat seragam, **C5**) |

---

## B. Formulasi Hipotesis Statistik & Proposisi Eksperimental

Pengujian dibedakan secara tegas antara **hipotesis statistik konfirmatori** (diuji secara inferensial pada RQ1) dan **proposisi eksperimental** (dievaluasi secara kuantitatif-deskriptif pada RQ2 dan RQ3) untuk menjaga integritas statistik dan mencegah *p-hacking*.

### B.1 Hipotesis Statistik Utama (RQ1 — Uji Inferensial Konfirmatori)

Unit pengujian independen adalah setiap sampel tangkapan layar base unik pada *test set* terkunci (15%). Untuk menghindari kesalahan perbandingan berganda (*multiple comparisons*) pada pengujian utama, **1 model *visual retrieval* terbaik** dipilih terlebih dahulu berdasarkan skor Macro-F1 (dan Top-1 Accuracy sebagai pemecah seri) pada *validation set*, lalu dikunci untuk dibandingkan secara berpasangan terhadap baseline kelas mayoritas pada *test set* menggunakan **uji McNemar ($\alpha = 0,05$)**.

- **$H_0$ (Hipotesis Nol):**  
  Tidak terdapat perbedaan ketepatan prediksi (Top-1 Accuracy) yang signifikan secara statistik antara metode *visual retrieval* usulan terbaik (terpilih pada *validation set*) dan baseline kelas mayoritas pada *test set* base *Clash of Clans* TH13 ($\alpha = 0,05$; proporsi pasangan prediksi diskordan seimbang, $p_{01} = p_{10}$).
- **$H_1$ (Hipotesis Alternatif):**  
  Metode *visual retrieval* usulan terbaik menghasilkan peningkatan ketepatan prediksi (Top-1 Accuracy) yang signifikan secara statistik dibandingkan baseline kelas mayoritas pada *test set* base *Clash of Clans* TH13 ($\alpha = 0,05$; $p_{01} > p_{10}$), memenuhi target signifikansi praktis **$\ge 10$ poin persentase** serta diikuti peningkatan **Top-3 Accuracy** dan **Macro-F1**.

**Aturan Uji, Ukuran Efek, & Keputusan Statistik:**
1. **Varian Uji McNemar:** Menggunakan **uji McNemar eksak (*exact binomial McNemar*)** apabila jumlah kasus diskordan ($n_{01} + n_{10}$) kurang dari 25, atau **uji McNemar dengan koreksi kontinuitas** apabila $n_{01} + n_{10} \ge 25$, pada taraf signifikansi dua sisi $\alpha = 0,05$.
2. **Kriteria Penolakan $H_0$ & Signifikansi Praktis:** $H_0$ ditolak secara statistik apabila $p < 0,05$ dengan arah selisih positif ($n_{01} > n_{10}$, yaitu metode usulan benar saat baseline salah lebih banyak daripada sebaliknya). Keberhasilan praktis menuntut selisih Top-1 Accuracy $\Delta \ge 10$ poin persentase (disertai interval kepercayaan 95% dan peningkatan Macro-F1 serta Top-3 Accuracy).
3. **Pengendalian Perbandingan Sekunder:** Perbandingan berpasangan tambahan di antara ketiga *backbone* (ResNet50 vs DINOv2 ViT-S vs DINOv2 ViT-B) maupun dua *backbone* non-juara terhadap baseline pada *test set* dicatat sebagai analisis sekunder dengan **koreksi Holm-Bonferroni** ($\alpha = 0,05$).
4. **Pelaporan Hasil Nihil (*Null*):** Apabila hasil uji gagal menolak $H_0$ ($p \ge 0,05$), temuan dilaporkan apa adanya bersama nilai $p$ eksak, selisih poin persentase, dan ukuran sampel uji tanpa mengubah hipotesis pasca-eksperimen (anti-*HARKing*).

### B.2 Proposisi Eksperimental Pendukung (RQ2 & RQ3)

- **Proposisi RQ2 (Sensitivitas Ukuran Database):**  
  Penambahan proporsi database referensi (**X2**: 25% $\rightarrow$ 50% $\rightarrow$ 75% $\rightarrow$ 100% dari data latih) diprediksi meningkatkan rata-rata Top-1 Accuracy, Top-3 Accuracy, dan Macro-F1 pada *test set* secara bertahap sebelum laju peningkatannya mulai melandai (*diminishing returns*). Stabilitas tren dievaluasi dari kurva rata-rata $\pm$ simpangan baku pada **3 *random seed* tetap**.
- **Proposisi RQ3 (*Trade-off* Kompleksitas vs Efisiensi):**  
  Peningkatan kapasitas *backbone* ekstraksi fitur (**ResNet50** $\rightarrow$ **DINOv2 ViT-S** $\rightarrow$ **DINOv2 ViT-B**) diprediksi meningkatkan performa rekomendasi (**Y1, Y2**), namun diikuti peningkatan **median *latency* inferensi per gambar** (**Y3**, ms/gambar pada *batch size* = 1). Evaluasi memetakan kurva *trade-off* untuk mengidentifikasi *backbone* paling seimbang secara praktis.

---

## C. Diagram Alur Desain Eksperimen

Diagram berikut memetakan alur proses eksperimen secara menyeluruh dari pengumpulan data hingga uji hipotesis dan pelaporan, dengan menonjolkan gerbang pengendalian anti-*leakage* (**C1–C5**):

```mermaid
flowchart TD
    S1["1. Pengumpulan Data Video Publik TH13\n(Serangan 3 Bintang; Cadangan TH12 | C1)"]
    S2["2. Ekstraksi Screenshot Base & Pelabelan\n(Frame Pra-Serangan & Kelas Pasukan Meta >= 5 | C2)"]
    S3["3. Praproses Anti-Leakage Visual & Deduplikasi\n(HUD Cropping/Masking Bar Pasukan & PII, Cek Duplikasi Base)"]
    S4["4. Group Split Anti-Leakage per Base & Kreator (C3)\n70% Latih (Referensi) | 15% Validasi | 15% Uji (Terkunci)"]
    S5["5. Kalibrasi pada Validation Set (15%) (C4)\nKunci Nilai k, Cosine Similarity, Voting, & Pilih Model Utama RQ1"]

    B1["Blok 1 (RQ1): Komparasi Metode (X1)\nBaseline Mayoritas vs ResNet50, DINOv2 ViT-S, DINOv2 ViT-B\n(100% Database Referensi)"]
    B2["Blok 2 (RQ2): Sensitivitas Ukuran DB (X2)\nSubsampling 25%, 50%, 75%, 100% pada Model Terbaik\n(3 Random Seed Tetap)"]
    B3["Blok 3 (RQ3): Benchmark Efisiensi (X1)\nMedian Latency Inferensi per Gambar\n(Batch Size = 1, Pasca Warm-Up | C5)"]

    T["6. Evaluasi Tunggal pada Test Set Terkunci (15%)"]
    E1["Uji Hipotesis RQ1:\nTop-1, Top-3, Macro-F1 + Uji McNemar (alpha = 0,05)\n(Target >= 10 pp; Holm-Bonferroni untuk Sekunder)"]
    E2["Analisis RQ2:\nKurva Sensitivitas\n(Rata-rata +/- SD, 3 Seed)"]
    E3["Analisis RQ3:\nGrafik Trade-off Performa\nvs Median Latency (ms/gambar)"]
    OUT["7. Pelaporan Hasil, Diskusi, & Paket Reproducibility\n(Kode, Daftar Partisi, Seed, requirements.txt)"]

    S1 --> S2 --> S3 --> S4 --> S5
    S5 --> B1
    S5 --> B2
    S5 --> B3
    B1 --> T
    B2 --> T
    B3 --> T
    T --> E1
    T --> E2
    T --> E3
    E1 --> OUT
    E2 --> OUT
    E3 --> OUT
```

**Ringkasan Alur Tahapan Eksperimen:**
1. **Pengumpulan & Pelabelan (Tahap 1–2):** Mengumpulkan video serangan 3 bintang TH13 dari platform publik, mengekstrak 1 screenshot base per serangan sebelum pasukan pertama diturunkan, serta melabeli kelas komposisi pasukan *meta* (minimal 5 kategori dengan kesepakatan antar pelabel minimal 80% pada sampel uji coba).
2. **Pembersihan Visual & Deduplikasi (Tahap 3):** Memotong/menutupi area HUD—terutama **bar pasukan di bagian bawah layar** serta nama pemain/klan—agar model hanya membaca layout base (mencegah *visual target leakage* sekaligus menjaga anonimisasi PII), lalu menyaring duplikasi visual layout base.
3. **Partisi Terkunci Anti-*Leakage* (Tahap 4):** Membagi dataset dengan rasio **70% Latih (Referensi) / 15% Validasi / 15% Uji** memakai **pembagian kelompok (*group split*)** per layout base dan per kreator video. *Test set* langsung dikunci hingga seluruh parameter final ditetapkan.
4. **Kalibrasi Validasi (Tahap 5):** Menetapkan praproses standar tiap *backbone*, nilai `k`, aturan *voting* *cosine similarity*, serta memilih 1 kandidat *backbone* terbaik untuk uji konfirmatori utama RQ1 hanya dengan menggunakan *training* dan *validation set*.
5. **Eksekusi 3 Blok Eksperimen & Evaluasi (Tahap 6–7):** Menjalankan Blok 1–3 pada *test set* terkunci dengan lingkungan perangkat dan *random seed* terekam, lalu menghitung metrik **Y1–Y3**, uji McNemar ($\alpha = 0,05$), kurva sensitivitas ukuran database, serta grafik *trade-off* performa terhadap *latency*.

---

## D. Pengendalian Validitas & Mitigasi Ancaman Bias

Sebagai jembatan langsung menuju perancangan protokol sampling (Modul 08) dan kendali mutu data (Modul 09), ancaman validitas utama beserta mitigasinya ditetapkan sejak tahap desain:

| Ancaman Validitas / Bias | Dampak jika Tidak Dikendalikan | Strategi Mitigasi pada Desain Eksperimen |
|---|---|---|
| **Kebocoran Target Visual (*Visual Target Leakage* — Bar Pasukan HUD)** | Model membaca ikon pasukan di bawah layar serangan alih-alih layout base, menghasilkan akurasi semu sangat tinggi. | Wajib melakukan *HUD cropping/masking* seragam (menghilangkan bar pasukan bawah & elemen UI pinggir) sebelum ekstraksi *embedding* (**C4**). |
| **Kebocoran Data Antar Partisi (*Data Leakage* Base/Kreator)** | Base salinan identik atau gaya *editing* kreator sama muncul di referensi dan data uji sehingga skor *retrieval* bias ke atas. | Pengecekan duplikasi visual layout base serta *group split* ketat berdasarkan kelompok base dan kreator (**C3**). |
| **Pengujian Berganda (*Multiple Testing* & *Data Snooping*)** | Menguji banyak nilai `k` dan model langsung pada *test set* memicu *overfitting* dan meningkatkan kesalahan Tipe I (*false positive*). | Seluruh pemilihan parameter (`k`, *voting*, model utama RQ1) dikunci pada *validation set*; *test set* dievaluasi satu kali; uji komparasi sekunder memakai koreksi Holm-Bonferroni. |
| **Faktor *Confounder* Non-Visual & Variasi Lingkungan** | Level *hero/equipment*, isi *Clan Castle*, variasi *scenery*, atau fluktuasi beban perangkat memengaruhi label 3 bintang dan *latency*. | Dicatat eksplisit sebagai keterbatasan domain & kriteria inklusi screenshot utuh; pengukuran *latency* dijalankan dengan *batch size* = 1 pasca *warm-up* pada perangkat yang sama (**C5**). |

---

## E. Daftar Pustaka (Format IEEE)

Referensi metodologis yang dirujuk secara langsung pada desain eksperimen Modul 7 (diambil konsisten dari korpus terverifikasi Modul 4):

1. M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *Transactions on Machine Learning Research (TMLR)*, 2024, arXiv:2304.07193, doi: 10.48550/arXiv.2304.07193.
2. C. H. Song, J. Yoon, S. Choi, and Y. Avrithis, "Boosting Vision Transformers for Image Retrieval," in *Proc. IEEE/CVF Winter Conf. Applications of Computer Vision (WACV)*, 2023, doi: 10.1109/WACV56688.2023.00019.
3. F. Huang, J. F. Canny, and J. Nichols, "Swire: Sketch-Based User Interface Retrieval," in *Proc. CHI Conf. Human Factors in Computing Systems (CHI '19)*, 2019, doi: 10.1145/3290605.3300334.
