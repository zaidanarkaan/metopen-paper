# TUGAS PERTEMUAN 12 – INTEGRASI RESEARCH CANVAS 1 HALAMAN & PEER-REVIEW

**Diajukan untuk memenuhi tugas mata kuliah Metodologi Penelitian Praktikum**

**Oleh:**

| NIM       | Nama                       |
| --------- | -------------------------- |
| 241524017 | Muhammad Arrafi Reva R.A.  |
| 241524031 | Zaidan Arkan Azharuddya A. |

Program Studi Sarjana Terapan Teknik Informatika
Jurusan Teknik Komputer dan Informatika
Politeknik Negeri Bandung
2026

---

## Daftar Isi

- [A. Research Canvas 1 Halaman (22 Komponen JTK POLBAN)](#a-research-canvas-1-halaman-22-komponen-jtk-polban)
- [B. Log Peer-Review Research Canvas](#b-log-peer-review-research-canvas)

---

## A. Research Canvas 1 Halaman (22 Komponen JTK POLBAN)

Seluruh hasil **Modul 01 s.d. Modul 11** dirangkum ke dalam 22 komponen *Research Canvas* mengikuti **Lampiran A** panduan praktikum JTK POLBAN:

| No | Komponen                                              | Ringkasan Terintegrasi                                                                                                                                                                                                                                                                                                                                        |
| -: | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1 | **Topik & Bidang Riset**                        | *Computer Vision* — pencarian kemiripan citra (*1-stage visual retrieval*) berbasis *pre-trained embedding* untuk rekomendasi komposisi pasukan *Clash of Clans* Town Hall 13 (TH13).                                                                                                                                                                |
|  2 | **Masalah Penelitian**                          | Pemain kesulitan memilih komposisi pasukan yang sesuai dengan *layout* base lawan pada serangan TH setara; alat bantu saat ini hanya memberi saran *meta* umum tanpa pencocokan visual *layout* base, sementara dataset pasangan base–pasukan berhasil belum tersedia.                                                                                 |
|  3 | **Bukti Masalah Empiris**                       | Data Supercell Developer API (43.940 serangan; 1 Agt–30 Sep 2026): *3-star rate* TH setara hanya 39,0% ($n = 6.545$), terendah pada TH10–TH14 sebesar 30,5% ($n = 2.882$), dengan TH13 sebesar 30,4% (CI 95%: 27,2–33,9; $n = 726$; cadangan TH12 30,8%, $n = 601$). Dataset Roboflow hanya berisi 125 gambar deteksi objek tanpa label pasukan. |
|  4 | **Tujuan Penelitian**                           | Membangun dan mengevaluasi sistem rekomendasi komposisi pasukan 3 bintang dari screenshot base TH13 berbasis *visual retrieval* 1 tahap (*ResNet50*, *DINOv2 ViT-S*, *ViT-B*) terhadap *baseline* kelas mayoritas.                                                                                                                                  |
|  5 | **Pertanyaan Penelitian (RQ)**                  | **RQ1:** Peningkatan *Top-1*, *Top-3*, & *Macro-F1* dibanding *baseline* mayoritas; **RQ2:** Sensitivitas performa terhadap ukuran database (25%, 50%, 75%, 100%); **RQ3:** *Trade-off* kompleksitas *backbone* terhadap performa & *latency* inferensi.                                                                      |
|  6 | **Tinjauan Literatur Kunci**                    | 11 artikel primer terverifikasi (72,7% terbit 2022–2026): prediksi/rekomendasi game memakai *replay* atau tabel *draft* (Han & Kim 2023; Baek & Kim 2022; Lee et al. 2022), sementara *visual embedding* & *layout retrieval* efektif di citra umum/UI (Oquab et al. 2024; Song et al. 2023; Huang et al. 2019).                                     |
|  7 | **Teori / Model Komputasi**                     | Ekstraksi fitur *pre-trained* tanpa pelatihan ulang (*ResNet50*, *DINOv2 ViT-S*, *DINOv2 ViT-B*), normalisasi vektor L2, pencarian kemiripan berbasis *cosine similarity*, serta agregasi rekomendasi *k*-NN *voting*.                                                                                                                          |
|  8 | **Research Gap**                                | **Data Gap (Utama):** Belum ada dataset publik pasangan screenshot base CoC–komposisi pasukan 3 bintang. **Contextual / Domain Gap (Pendukung):** *Visual retrieval* belum diuji untuk rekomendasi strategi pada domain *layout* base TH13.                                                                                                  |
|  9 | **Kebaruan (*Novelty*)**                      | (1) Kontribusi dataset baru pasangan screenshot base TH13–komposisi pasukan 3 bintang dengan pembersihan HUD & *group split* anti-*leakage*; (2) Evaluasi empiris terkontrol *visual retrieval* 1 tahap langsung dari screenshot statis base.                                                                                                          |
| 10 | **Variabel / Fitur**                            | **Bebas:** `X1` (*Baseline*, ResNet50, DINOv2 ViT-S, ViT-B), `X2` (ukuran database 25%–100%). **Terikat:** `Y1` (*Top-1/Top-3 Accuracy*), `Y2` (*Macro-F1*), `Y3` (median *latency*). **Kontrol:** `C1–C5` (TH13, standar label, *group split*, *HUD masking*, *seed*).                                         |
| 11 | **Definisi Operasional**                        | `X1` skala nominal (4 metode); `X2` rasio % data latih; `Y1` & `Y2` rasio 0–1 dihitung via `scikit-learn`; `Y3` rasio ms/gambar (*batch size* = 1 pasca *warm-up*) diukur memakai `time.perf_counter()`.                                                                                                                                   |
| 12 | **Hipotesis / Proposisi**                       | **RQ1 ($H_0/H_1$):** 1 metode terbaik hasil validasi mengungguli *baseline* mayoritas secara signifikan pada **uji McNemar ($\alpha = 0,05$; target $\Delta \ge 10$ pp)**. **RQ2 & RQ3:** Proposisi kenaikan performa sebelum melandai dan *trade-off* akurasi–*latency*.                                                      |
| 13 | **Desain Penelitian**                           | **Benchmark Komparatif** (*computational comparative design*) terdiri atas 3 blok eksperimen selaras RQ1–RQ3 dengan skenario *Majority-Class Baseline* vs *1-Stage Pre-Trained Visual Retrieval*.                                                                                                                                                |
| 14 | **Populasi / Dataset**                          | Video serangan 3 bintang TH13 di YouTube (*purposive sampling* lintas kreator); target 150–300 pasangan unik pada $\ge 5$ kelas pasukan *meta* ($\ge 30$ sampel/kelas pasca-*pilot*); partisi **70% Latih / 15% Validasi / 15% Uji**.                                                                                                        |
| 15 | **Instrumen & Koleksi Data**                    | Protokol ekstraksi *frame* pra-serangan (resolusi $\ge 720p$), tabel metadata (`sample_id`, `base_group_id`, `creator_id`, `army_class`, `split`), serta kalibrasi *k* & *voting* eksklusif di *validation set* (opsi *5-Fold Group CV* di pool 85% non-uji).                                                                           |
| 16 | **Kontrol Kualitas Data**                       | *HUD cropping/masking* bar pasukan bawah & PII (**C4**); deduplikasi `pHash`; ***Stratified Group Split*** `base_group_id` & `creator_id` (`intersection == 0`); eksklusi sampel cacat; reliabilitas 2 pelabel $\ge 80\%$ ($\kappa \ge 0,75$).                                                                                    |
| 17 | **Analysis Plan**                               | Kontrak pra-eksperimen anti-*HARKing*: uji McNemar ($\alpha = 0,05$) untuk 1 model terbaik hasil validasi vs *baseline* (antar-model lain deskriptif), kurva rata-rata $\pm$ SD dari 3 *random seed* (RQ2), serta *boxplot* & *scatter trade-off* *latency* (RQ3).                                                                            |
| 18 | **Etika & Repositori**                          | GitHub `https://github.com/zaidanarkaan/metopen-paper`, `Python 3.12` + `requirements.txt`, 3 *random seed* (`42, 100, 2026`), penghapusan PII visual & kode kreator anonim, serta patuh *Supercell Fan Content Policy*.                                                                                                                          |
| 19 | **Target Hasil (*Expected*)**                 | Model *visual retrieval* terbaik hasil validasi melampaui *baseline* kelas mayoritas minimal $\ge 10$ poin persentase ($p < 0,05$ uji McNemar) disertai peningkatan *Macro-F1* dan *Top-3 Accuracy*, serta profil *trade-off latency* yang jelas antar *backbone*.                                                                            |
| 20 | **Temuan (*Results*)**                        | **[Tahap Pra-Eksperimen — Diisi Setelah Eksekusi]** Akan memuat tabel hasil *Top-1/Top-3 Accuracy* & *Macro-F1* + nilai $p$ McNemar (RQ1), kurva sensitivitas 25%–100% (RQ2), dan median *latency* ms/gambar tiap *backbone* (RQ3).                                                                                                         |
| 21 | **Diskusi & Keterbatasan**                      | **[Tahap Pra-Eksperimen]** Analisis perbandingan dengan studi prediksi strategi non-visual dan *layout retrieval*, dikaitkan dengan 4 batasan: *embedding* global tidak mendeteksi posisi spesifik bangunan, faktor non-visual (*hero/equipment/Clan Castle/skill*), bias video sukses, serta penyalinan layout base.                             |
| 22 | **Kesimpulan Esensial & Agenda Riset Lanjutan** | **[Tahap Pra-Eksperimen]** Merangkum jawaban RQ1–RQ3 berbasis data *test set* terkunci. Agenda lanjutan: *fine-tuning* ringan *embedding*, integrasi deteksi bangunan pertahanan inti, dan perluasan eksperimen ke level TH lainnya.                                                                                                             |

---

## B. Log Peer-Review Research Canvas

**Reviewer (NIM/Nama):**

1. `241524015 / Muhamad Dino Dermawan`
2. `241524028 / Roufiel Hadi`

**Pemilik Canvas (NIM/Nama):**

1. `241524017 / Muhammad Arrafi Reva R.A.`
2. `241524031 / Zaidan Arkan Azharuddya A.`

| Kriteria Evaluasi Logika                                  | Status (Ya/Tidak)    | Catatan Masukan *Reviewer*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Apakah masalah didukung bukti nyata?**            | `☑ Ya` `☐ Tdk` | Masalah didukung bukti empiris kuat dari 43.940 serangan Supercell Developer API (TH13 30,4%, $n = 726$; cadangan TH12 30,8%, $n = 601$), 2 studi terdahulu ber-DOI, serta keterbatasan dataset Roboflow (125 gambar deteksi objek tanpa label pasukan). **Saran perbaikan:** Lampirkan skrip atau ringkasan data agregat API (1 Agt–30 Sep 2026) pada repositori GitHub agar bukti mudah diverifikasi saat seminar.                                                                                                                                                |
| **Apakah RQ selaras dengan metode analisis?**       | `☑ Ya` `☐ Tdk` | RQ1–RQ3 dipetakan 1-ke-1 ke variabel X1–X2, Y1–Y3, Blok 1–3, uji McNemar ($\alpha = 0,05$; target $\Delta \ge 10$ pp) untuk 1 model terbaik hasil validasi vs *baseline*, kurva rata-rata $\pm$ SD dari 3 *random seed* (RQ2), serta median *latency* ms/gambar (RQ3). **Saran perbaikan:** Bila jumlah sampel mendekati batas bawah (150 sampel), 15% *test set* hanya memuat ~22–23 gambar; prioritaskan target atas (~300 sampel) atau sertakan catatan daya uji (*statistical power*) saat pelaporan RQ1.                                       |
| **Apakah *Novelty* dinyatakan secara eksplisit?** | `☑ Ya` `☐ Tdk` | Dua kontribusi kebaruan dinyatakan tegas dari *Data Gap* (utama) dan *Contextual / Domain Gap* (pendukung): dataset pasangan *screenshot* base TH13–komposisi pasukan 3 bintang dengan pembersihan HUD serta evaluasi terkontrol *visual retrieval* 1 tahap. **Saran perbaikan:** Tegaskan di Mini Proposal bahwa label video adalah satu strategi pemenang teramati (*single observed winning strategy*), bukan satu-satunya komposisi 3 bintang yang valid, serta lengkapi sitasi rujukan asli ResNet50.                                                    |
| **Apakah ada risiko *data leakage*?**             | `☐ Ya` `☑ Tdk` | Tidak ditemukan celah *data leakage* struktural pada rancangan karena sudah dimitigasi melalui *HUD cropping/masking* bar pasukan bawah & PII (**C4**), deduplikasi pHash, *Stratified Group Split* per `base_group_id` & `creator_id` (irisan = 0; **C3**), serta penguncian parameter di *validation set*. **Saran perbaikan:** Saat implementasi, lakukan audit visual acak pada hasil *crop* HUD untuk berbagai rasio layar/*overlay* YouTube dan tinjau manual pasangan base mirip beda *scenery* yang berpotensi lolos ambang pHash. |

**Tindak Lanjut Revisi Berdasarkan Hasil *Peer-Review*:**

1. Menyertakan ringkasan agregat dan dokumentasi pengambilan data Supercell Developer API (1 Agt–30 Sep 2026) pada repositori GitHub agar bukti empiris dapat diverifikasi saat evaluasi.
2. Memprioritaskan pengumpulan sampel mendekati target atas (~300 pasangan unik TH13) serta mencantumkan catatan analisis daya uji (*statistical power*) uji McNemar apabila ukuran *test set* terbatas.
3. Menambahkan penegasan batasan *single observed winning strategy* dan melengkapi sitasi pustaka asli arsitektur ResNet50 pada draf Mini Proposal (Modul 13).
4. Menjalankan inspeksi visual acak pasca-*HUD cropping/masking* pada beragam rasio layar/*overlay* YouTube serta verifikasi manual pasangan base mirip beda *scenery* guna melengkapi deduplikasi pHash sebelum penguncian partisi.
