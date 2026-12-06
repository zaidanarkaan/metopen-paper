# Ringkasan Alur Penelitian (Versi Revisi Sederhana — Opsi A)

Dokumen ini adalah **lembar pegangan cepat** untuk memahami alur penelitian dari awal sampai akhir sebelum presentasi atau penulisan Mini Proposal.

---

## 1. Ide Utama Penelitian (dalam 1 Kalimat)

> **"Masukkan 1 screenshot base Clash of Clans TH13 → ubah gambar jadi fitur angka (*embedding*) dengan model *pre-trained* → cari beberapa base paling mirip yang pernah diserang 3 bintang di database → rekomendasikan komposisi pasukan yang paling sering berhasil pada base-base mirip tersebut."**

---

## 2. Alur Kerja Sistem (4 Langkah)

```text
[1. Input]                  [2. Ekstraksi Fitur]          [3. Pencarian Mirip]           [4. Rekomendasi]
Screenshot Base TH13   -->  Model Pre-trained       -->   Cari k Base Paling Mirip   -->  Voting Pasukan -->
(sebelum pasukan turun)     (CNN atau DINOv2 ViT)         di Database 3-Bintang           Top-1 & Top-3
                            -> Vektor Fitur               (Cosine Similarity)             Komposisi Pasukan
```

---

## 3. Peta Keselarasan RQ → Variabel → Metrik → Cara Menjelaskan ke Dosen

| RQ | Pertanyaan Sederhana | Apa yang Diubah (Variabel Bebas) | Apa yang Diukur (Variabel Terikat) | Cara Menjelaskan ke Dosen (1 Kalimat) |
|---|---|---|---|---|
| **RQ1** (Komparasi) | Apakah sistem cari-base-mirip ini lebih akurat daripada menebak pasukan paling populer? | **X1:** Baseline kelas mayoritas vs CNN vs DINOv2 ViT-S vs ViT-B | **Y1:** Top-1 & Top-3 Accuracy<br>**Y2:** Macro-F1 | *"Untuk membuktikan sistem kita benar-benar membaca kemiripan layout base, bukan sekadar menebak pasukan meta yang paling sering muncul."* |
| **RQ2** (Sensitivitas Data) | Kalau isi database referensinya dikurangi (25%, 50%, 75%, 100%), apakah akurasinya turun jauh? | **X2:** Ukuran Database (25%, 50%, 75%, 100% dari data latih) | **Y1:** Top-1 & Top-3 Accuracy<br>**Y2:** Macro-F1 | *"Untuk tahu apakah sistem tetap bekerja baik bila koleksi data referensi masih terbatas atau bertambah banyak."* |
| **RQ3** (Trade-off Efisiensi) | Model yang lebih besar memang lebih akurat, tapi seberapa lambat waktu prosesnya? | **X1:** Model ringan vs lebih besar (ResNet50, DINOv2 ViT-S, ViT-B) | **Y1, Y2** (Performa)<br>**Y3:** *Latency* (ms per gambar) | *"Untuk melihat keseimbangan antara akurasi dan kecepatan proses tiap gambar agar layak dipakai sebagai alat bantu praktis."* |

---

## 4. Apa yang Disederhanakan dari Versi Sebelumnya?

Jika dosen bertanya mengapa rancangan direvisi dari versi sebelumnya, jawabannya sangat logis: **penelitian difokuskan agar lebih tajam, realistis, dan bebas ketergantungan anotasi berat.**

1. **Target dipangkas dari 2 menjadi 1:** Sebelumnya menargetkan *komposisi pasukan* + *arah serangan (sektor)*. Sekarang fokus ke **komposisi pasukan saja**, karena pelabelannya objektif (terlihat jelas di bar pasukan video) dan tidak subjektif seperti batas sektor serangan.
2. **Pipeline dipangkas dari 2 tahap menjadi 1 tahap:** Sebelumnya menggabungkan *object detection* (YOLOv7/RT-DETR untuk mendeteksi bangunan) + *retrieval*. Sekarang cukup **1 tahap *visual retrieval*** memakai model *pre-trained* (CNN/DINOv2), sehingga tidak membutuhkan dataset *bounding box* terpisah.
3. **Variabel bebas dipangkas dari 8 (`X1–X8`) menjadi 2 (`X1–X2`):** Tidak ada lagi kombinasi stratifikasi resolusi, *cropping*, kreator, ukuran detektor, dan ukuran *backbone* secara bersamaan.
4. **Aset kuat lama tetap dipertahankan:**
   - Bukti empiris **43.940 serangan** dari Supercell Developer API di Modul 2 tetap **100% utuh**.
   - Penetapan ruang lingkup **TH13** (30,4%, n=726) dengan cadangan **TH12** tetap utuh.
   - Literatur di Modul 4 masih **11 artikel primer (72,7% terbit 2022–2026)**, tetap memenuhi syarat minimal ≥10 artikel dan ≥70% mutakhir.
   - Kontrol anti-*leakage* (*group split* per base dan per kreator) tetap dipertahankan karena merupakan kekuatan metodologi utama penelitian ini.
