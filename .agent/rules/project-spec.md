---
trigger: always_on
description: >-
  Spesifikasi proyek, struktur 14 modul, Research Canvas 22 komponen, aturan
  integritas akademik, dan rubrik penilaian Praktikum Metodologi Penelitian
  (25TI3102) JTK POLBAN berdasarkan panduan_praktek_metodologi_penelitian.pdf.
---

# Project Spec — Praktikum Metodologi Penelitian (25TI3102)

Dokumen spesifikasi wajib untuk seluruh pengerjaan, revisi, dan audit tugas praktikum berdasarkan [panduan_praktek_metodologi_penelitian.pdf](../../panduan_praktek_metodologi_penelitian.pdf).

## 1. Identitas Mata Kuliah, CPL/CPMK, & Luaran Utama

- **Mata Kuliah:** Metodologi Penelitian (`25TI3102`) — 3 SKS (2 SKS Teori, 1 SKS Praktik), Semester 5 (Ganjil), Tahun Akademik 2026/2027.
- **Institusi:** Program Studi Sarjana Terapan (D4) Teknik Informatika, Jurusan Teknik Komputer dan Informatika (JTK), Politeknik Negeri Bandung (POLBAN).
- **Pendekatan:** *Project-Based Learning* (PjBL) dan *Case Method*.
- **4 Luaran Wajib:**
  1. **Research Canvas 1 Halaman** yang merangkum 22 komponen penelitian secara terintegrasi.
  2. **Dokumen Matriks Literatur Ilmiah** (minimal 10 artikel primer bereputasi).
  3. **Tabel Operasionalisasi Variabel & Rencana Analisis Data (*Analysis Plan*)**.
  4. **Draf Mini Proposal Penelitian (5–10 halaman)** siap diseminarkan untuk persiapan Skripsi/Tugas Akhir.
- **Pemetaan CPL & CPMK:**
  - **CPL 1:** Teknik pembuktian lojik & matematis (*logic and mathematical proof*) terhadap problem komputasi, matematika diskrit/non-diskrit, statistika, manajemen kualitas, pengujian perangkat lunak, dan metodologi penelitian.
  - **TB 1 (CPMK 1):** Merumuskan masalah penelitian berbasis bukti (*problem statement & evidence*) secara spesifik dan terukur.
  - **TB 2 (CPMK 2):** Menyusun *Research Questions* (RQ) dan tujuan penelitian yang selaras dengan sintesis literatur dan *research gap*.
  - **TB 3 (CPMK 3):** Merancang desain penelitian, teknik *sampling*, instrumen, dan prosedur pengumpulan data sesuai paradigma ilmiah.
  - **TB 4 (CPMK 4):** Menyusun *analysis plan*, definisi operasional, dan pengendalian kualitas data (validitas, reliabilitas, etika, *reproducibility*).
  - **TB 5 (CPMK 5):** Menyusun Research Canvas lengkap, proposal mini (5–10 halaman), serta mempresentasikan dan mempertahankan rancangan penelitian.

---

## 2. Prinsip Akademik, Integritas, & Standar Kerja

- **Hukum Utama Metodologi:** *"Research Question menentukan Metode, bukan sebaliknya."*
- **Alur 5 Tahapan Riset:** `Masalah -> Pengetahuan -> Rancangan -> Pembuktian -> Komunikasi`.
- **Nol Toleransi Kecurangan Akademik:**
  1. **Anti-*Plagiarism* & Anti-Fabrikasi Referensi:** Dilarang mengarang, menebak, atau memalsukan sitasi, DOI, penulis, atau metrik dari ingatan. Setiap referensi wajib diverifikasi secara terprogram terhadap basis data ilmiah.
  2. **Anti-Manipulasi Data & Anti-*HARKing*:** Dilarang mengubah hipotesis setelah hasil diketahui (*HARKing*) atau melakukan *p-hacking*. Kunci *Analysis Plan* dan hipotesis sebelum eksekusi eksperimen.
  3. **Anti-*Data Leakage*:** Informasi dari *test set* tidak boleh merembes ke pembuatan model maupun praproses (`StandardScaler`/`MinMaxScaler`, imputer, *feature selector* wajib `.fit()` hanya pada *training set*; terapkan *Group Splitting* bila entitas/subjek/pengguna sama).
  4. **Standar *Reproducibility* & Etika:** Setiap eksperimen wajib terdokumentasi agar dapat diulang (repositori kode, dependensi lingkungan, *Random Seed*, protokol anonimisasi PII, lisensi dataset).
  5. **Standar Ilmiah Internasional:** Terapkan struktur **IMRaD**, pelaporan sistematis **PRISMA**, dan gaya sitasi konsisten (**IEEE / APA**) melalui *Reference Manager* (Zotero / Mendeley).

---

## 3. Struktur 22 Komponen Research Canvas (Bab 1.3 & Lampiran A)

| No | Komponen | Pertanyaan Kunci Pengarah | Modul |
|---:|---|---|---|
| 1 | Topik / Domain | Di bidang teknologi/komputasi apa penelitian ditempatkan? | Modul 01 |
| 2 | Masalah Penelitian | Masalah spesifik apa yang perlu dipecahkan? | Modul 02 |
| 3 | Bukti Masalah | Data empiris, laporan, atau temuan apa yang membuktikannya? | Modul 02 |
| 4 | Tujuan Penelitian | Apa yang ingin dicapai atau diukur secara objektif? | Modul 03 |
| 5 | Pertanyaan Penelitian (RQ) | Pertanyaan turunan apa yang harus dijawab oleh data? | Modul 03 |
| 6 | Literatur Terkait | Apa temuan, metode, dan baseline terdahulu? | Modul 04 |
| 7 | Teori / Kerangka Konsep | Model komputasi/teori apa yang melandasi solusi? | Modul 04/05 |
| 8 | Research Gap | Apa yang belum jelas, belum diuji, atau belum optimal? | Modul 05 |
| 9 | Novelty & Kontribusi | Apa kebaruan dan kontribusi teoretis/praktis/metodologis? | Modul 05 |
| 10 | Variabel / Konstruk | Apa unit/fitur yang dimanipulasi, diamati, atau diukur? | Modul 06 |
| 11 | Definisi Operasional | Bagaimana setiap variabel diukur secara kuantitatif? | Modul 06 |
| 12 | Hipotesis / Proposisi | Pola/hubungan apa yang diprediksi secara ilmiah? | Modul 07 |
| 13 | Desain Penelitian | Eksperimen, komparasi algoritma, survei, studi kasus? | Modul 07 |
| 14 | Populasi / Sampel Data | Dari mana data berasal dan bagaimana kriteria seleksinya? | Modul 08 |
| 15 | Instrumen / Pengumpulan | Alat ukur, protokol perekaman, dan skema partisi dataset? | Modul 08 |
| 16 | Kualitas Data & Kontrol | Validitas, reliabilitas, pencegahan *data leakage*? | Modul 09 |
| 17 | Rencana Analisis Data | Preprocessing, uji statistik, metrik evaluasi per RQ? | Modul 10 |
| 18 | Etika & Reproducibility | Privasi data, repositori kode, metadata, dan izin? | Modul 11 |
| 19 | Expected Results | Target kuantitatif luaran yang realistis? | Modul 12 |
| 20 | Results & Findings | Temuan aktual komputasional/evaluasi algoritma? | Modul 12 |
| 21 | Discussion | Makna temuan dalam konteks perbandingan literatur? | Modul 12/13 |
| 22 | Conclusion & Limitations | Kesimpulan esensial, batasan riset, dan agenda lanjutan? | Modul 13/14 |

*(Pada Lampiran A template 1 halaman, susun komponen 1–21 dalam grid 3 kolom x 7 baris dan komponen 22 sebagai baris penutup).*

---

## 4. Spesifikasi Kurikulum 3 Siklus (Modul 01–14, UTS, & UAS)

### Siklus 1: Perumusan Masalah, Kajian Literatur, dan Desain Riset (Minggu 1–8)
- **Modul 01 — Eksplorasi 22 Komponen & Alur Riset** *(Minggu 1 | 4.00%)*: Membedah keterkaitan 22 komponen & 5 tahapan riset; mengisi Lembar Kerja Bedah Komponen Awal (domain spesifik, 1 pertanyaan awal, alasan mengapa memerlukan riset ilmiah).
- **Modul 02 — Perumusan Problem Statement & Bukti Empiris** *(Minggu 2 | 6.00%)*: Masalah adalah kesenjangan *das Sollen* vs *das Sein* (bukan "ingin membuat aplikasi"). Bedakan **Fakta Empiris** vs **Asumsi Penulis**. Formula wajib: *"Pada [konteks sistem/pengguna], terjadi [kondisi aktual yang merugikan] dengan tingkat keparahan [metrik/data bukti]. Metode/solusi saat ini belum memadai karena [kelemahan mendasar]."* Susun 2–3 paragraf + tabel bukti (`Bentuk Bukti | Sumber & Tahun | Temuan / Data Kuantitatif`).
- **Modul 03 — Research Questions (RQ) & Tujuan Terukur** *(Minggu 3 | 6.00%)*: Rumuskan 1 Tujuan Utama dan 2–3 RQ (RQ1 Komparasi/Pengaruh, RQ2 Ketahanan/Efisiensi, RQ3 Validasi/Trade-off) memenuhi **FINER** (*Feasible, Interesting, Novel, Ethical, Relevant*) dengan kata kerja operasional (bukan Ya/Tidak). Isi Matriks Keselarasan (`Komponen | Rumusan Teks | Indikator Ketercapaian`).
- **Modul 04 — Penelusuran Database Ilmiah & Matriks Literatur** *(Minggu 4 | 7.00%)*: Lakukan **sintesis kritis** (bukan *annotated bibliography*). Wajib Reference Manager (**Zotero / Mendeley**), telusuri IEEE Xplore, ACM DL, ScienceDirect, Scopus, Google Scholar, SINTA dengan query Boolean (`AND`, `OR`, `NOT`, *wildcards*). Minimal **10 artikel jurnal/konferensi primer** (**≥ 70% terbit dalam 5 tahun terakhir**). Kolom matriks: `Penulis & Thn | Tujuan Penelitian | Metode / Algoritma | Dataset / Evaluasi | Kelemahan / Gap`.
- **Modul 05 — Analisis Research Gap & Kebaruan (Novelty)** *(Minggu 5 | 6.00%)*: Tetapkan taksonomi gap: *Methodological*, *Empirical / Performance*, *Contextual / Domain*, atau *Data Gap*, lalu rumuskan pernyataan kebaruan (*Novelty*).
- **Modul 06 — Variabel, Konstruk, & Definisi Operasional** *(Minggu 6 | 7.00%)*: Klasifikasikan **Variabel Bebas**, **Variabel Terikat**, dan **Variabel Kontrol** dalam tabel `Nama Variabel | Definisi Konseptual | Indikator / Metrik | Skala / Satuan | Alat Ukur / Script`.
- **Modul 07 — Desain Penelitian & Formulasi Hipotesis** *(Minggu 7 | 9.00%)*: Pilih desain (*Eksperimen Murni / Quasi-Eksperimen / Benchmark Komparatif*), rancang Skenario Baseline vs Skenario Usulan, rumuskan $H_0$ dan $H_1$ pada $\alpha = 0.05$, serta gambarkan Diagram Alur Desain Eksperimen.
- **Evaluasi Tengah Semester (UTS)** *(Minggu 8 | 20%)*: Kompilasi Modul 01–07 menjadi draf awal Research Canvas 1 halaman + Rumusan Masalah, Matriks ≥10 Literatur, Tabel Operasionalisasi, dan Desain Eksperimen.

### Siklus 2: Pengumpulan Data, Kualitas Data, Analisis, dan Etika (Minggu 9–12)
- **Modul 08 — Populasi, Protokol Sampling, & Partisi Dataset** *(Minggu 9 | 10.00%)*: Partisi ketat **Training (60–70%) | Validation (15–20%) | Test (15–20%, tidak disentuh selama training)**. Wajib **K-Fold Stratified Cross Validation** bila data terbatas atau *imbalanced*. Isi spesifikasi (`Sumber/Repositori, Total Jumlah Sampel, Kriteria Inklusi & Eksklusi, Rasio Pembagian Data, Penanganan Data Imbalance`).
- **Modul 09 — Penjaminan Kualitas Data, Validitas, & Mitigasi Leakage** *(Minggu 10 | 7.00%)*: Wajib penuhi 4 *checklist*: (1) Pencegahan Data Leakage (normalisasi/scaler di-fit HANYA pada training), (2) Group Splitting (subjek/pengguna/entitas sama tidak terpisah train–test), (3) Penanganan Missing Values (dokumentasi pembuangan/imputasi), (4) Uji Reliabilitas Instrumen (Cronbach's Alpha atau kalibrasi sensor/alat ukur).
- **Modul 10 — Penyusunan Rencana Analisis Data (*Analysis Plan*)** *(Minggu 11 | 10.00%)*: Kontrak kerja pra-eksperimen (mencegah *HARKing* & *p-hacking*) yang memetakan `RQ -> Data Diperlukan -> Metode / Algoritma -> Output / Metrik Evaluasi` secara konsisten untuk RQ1–RQ3 (metrik performa, uji komparasi statistik seperti T-Test/Wilcoxon/*p-value*/CI, serta efisiensi seperti Latency/Throughput/Boxplot).
- **Modul 11 — Etika Penelitian, Anonimisasi Data, & Reproducibility** *(Minggu 12 | 6.00%)*: Dokumentasikan URL repositori Git + `requirements.txt`/`environment.yml`, versi Python & *framework*, perekaman *Random Seed*, protokol anonimisasi PII, serta pernyataan kepatuhan etika dan lisensi dataset publik.

### Siklus 3: Sintesis Canvas, Mini Proposal, dan Presentasi (Minggu 13–16)
- **Modul 12 — Integrasi Research Canvas 1 Halaman & Peer-Review** *(Minggu 13 | 6.00%)*: Rangkum Modul 01–11 ke Template Research Canvas 22 Komponen, lakukan *peer-review* berpasangan (4 cek logika: bukti nyata, keselarasan RQ–metode analisis, novelty eksplisit, risiko *data leakage*), dan catat revisi pada log evaluasi.
- **Modul 13 — Draf Mini Proposal Penelitian (5–10 Halaman)** *(Minggu 14 | 6.00%)*: Sistematika wajib: **BAB I Pendahuluan** (Latar Belakang & Bukti, Rumusan Masalah, RQ, Tujuan, Batasan, Manfaat), **BAB II Tinjauan Pustaka & Kerangka Teori** (Sintesis 10+ paper primer, SOTA, *Research Gap*), **BAB III Metodologi Penelitian** (Desain Riset, Dataset, Operasionalisasi Variabel, Skenario Eksperimen, *Analysis Plan*), dan **Daftar Pustaka** (format IEEE/APA dari Reference Manager).
- **Modul 14 — Simulasi Presentasi & Defense Proposal** *(Minggu 15 | 6.00%)*: 10 menit presentasi + 10 menit Q&A; maksimal **8–10 slide** mencakup 7 komponen: (1) Judul & Identitas, (2) Problem & Bukti, (3) RQ & Tujuan, (4) SOTA & Gap, (5) Metodologi & Desain, (6) *Analysis Plan*, (7) *Expected Contribution*.
- **Evaluasi Akhir Semester (UAS)** *(Minggu 16 | 12%)*: Pengumpulan naskah final Mini Proposal (5–10 halaman) hasil revisi Modul 14, Research Canvas 1 halaman, tautan repositori kode/dataset, dan log evaluasi.

---

## 5. Rubrik Penilaian Holistik Praktikum — Lampiran B (Target Kategori A / 80–100)

| Kriteria | Bobot | Indikator Sangat Baik (Kategori A / Skor 80–100) |
|---|---:|---|
| **Masalah & Bukti Empiris** | 15% | Masalah spesifik, penting, terukur, dan didukung bukti empiris/data aktual yang relevan dan dapat diverifikasi. |
| **RQ & Tujuan Terukur** | 15% | Selaras sempurna dengan masalah, menggunakan kata kerja operasional, dan dapat dijawab oleh data komputasi. |
| **Sintesis Literatur & Gap** | 15% | Sintesis kritis (minimal 10 paper primer), bukan sekadar rangkuman; identifikasi *gap* dan *novelty* sangat jelas. |
| **Desain, Data, & Mitigasi Leakage** | 20% | Desain eksperimen sistematis, pembagian *train-val-test* ketat, bebas *data leakage*, operasionalisasi variabel terukur. |
| **Analysis Plan** | 15% | Pemetaan `RQ -> Data -> Analisis -> Output` sangat konsisten, metrik evaluasi tepat dan baku. |
| **Etika & Reproducibility** | 10% | Repositori kode lengkap, *random seed* ditentukan, penanganan privasi/anonimisasi data transparan. |
| **Komunikasi & Mini Proposal** | 10% | Penulisan proposal mini sistematis, taat tata tulis ilmiah, *Research Canvas* ringkas dan presentasi meyakinkan. |
| **Total Bobot** | **100%** | **Nilai Akhir Praktikum Metodologi Penelitian** |

---

## 6. Panduan Aktivasi Skill Lokal (`.agent/skills/`) per Tahapan Modul

Gunakan skill berstandar internasional yang tersedia di `.agent/skills/` (serta skill verifikasi literatur bawaan) sesuai modul yang dikerjakan:

- **Modul 01–05 (Perumusan Masalah, RQ, PRISMA/Sintesis Literatur, Gap & Novelty):** Aktifkan `deep-research`, `literature-review`, dan `scientific-critical-thinking`; verifikasi referensi dan DOI melalui `literature-search-openalex`, `literature-search-arxiv`, dan `citation-checker`.
- **Modul 06–11 (Variabel, Desain Eksperimen, Partisi Dataset, Mitigasi Leakage, Analysis Plan, Reproducibility):** Aktifkan `scientific-critical-thinking` (validitas, bias, *confounder*), `statistical-analysis` (pemilihan uji statistik, asumsi, *power analysis*, *effect size*, pelaporan APA), dan `scientific-schematics` (diagram alur eksperimen).
- **Modul 12–14 (Peer-Review, Mini Proposal 5–10 Halaman, & Slide Defense):** Aktifkan `academic-paper` (IMRaD, IEEE/APA, LaTeX/DOCX/PDF), `ml-paper-writing` (standar riset AI/ML, cek sitasi, template LaTeX), `academic-paper-reviewer` (simulasi *peer-review* 5 perspektif + *Devil's Advocate*), dan `scientific-slides` (slide *defense* 8–10 slide), lalu tutup dengan audit `citation-checker`.
