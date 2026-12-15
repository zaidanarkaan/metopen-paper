# Ringkasan Alur Penelitian (Versi Revisi Praktis)

Dokumen ini adalah **lembar pegangan cepat** untuk memahami alur penelitian dari awal sampai akhir sebelum presentasi, bimbingan dosen, atau penulisan Mini Proposal.

---

## 1. Ide Utama Penelitian (dalam 1 Kalimat)

> **"Masukkan 1 screenshot base Clash of Clans TH13 → ubah gambar menjadi vektor fitur (*embedding*) memakai model *pre-trained* → cari beberapa base paling mirip yang pernah diserang 3 bintang di database → rekomendasikan komposisi pasukan yang paling sering berhasil pada base-base mirip tersebut."**

---

## 2. Alur Kerja Sistem (4 Langkah)

```text
[1. Input]                  [2. Ekstraksi Fitur]          [3. Pencarian Mirip]           [4. Rekomendasi]
Screenshot Base TH13   -->  Model Pre-trained       -->   Cari k Base Paling Mirip   -->  Voting Pasukan -->
(sebelum pasukan turun,     (CNN atau DINOv2 ViT)         di Database 3-Bintang           Top-1 & Top-3
 HUD di-crop/mask)          -> Vektor Fitur               (Cosine Similarity)             Komposisi Pasukan
```

---

## 3. Peta Keselarasan RQ → Variabel → Evaluasi → Cara Menjelaskan ke Dosen

| RQ | Pertanyaan Sederhana | Variabel Bebas | Variabel Terikat & Uji/Evaluasi | Cara Menjelaskan ke Dosen (1 Kalimat) |
|---|---|---|---|---|
| **RQ1** (Komparasi) | Apakah sistem *visual retrieval* ini lebih akurat daripada menebak kelas pasukan paling populer? | **X1:** Baseline kelas mayoritas vs CNN (ResNet50) vs DINOv2 ViT-S vs DINOv2 ViT-B | **Y1:** Top-1 & Top-3 Accuracy<br>**Y2:** Macro-F1<br>**Uji:** Uji McNemar ($\alpha = 0,05$) model terbaik hasil validasi vs baseline (antar-model lainnya deskriptif) | *"Untuk membuktikan sistem benar-benar membaca kemiripan layout base, bukan sekadar menebak pasukan meta yang paling sering muncul."* |
| **RQ2** (Sensitivitas Data) | Jika ukuran database referensinya dikurangi (25%, 50%, 75%, 100%), apakah akurasinya turun drastis? | **X2:** Ukuran Database (25%, 50%, 75%, 100% dari data latih pada metode terbaik RQ1) | **Y1:** Top-1 & Top-3 Accuracy<br>**Y2:** Macro-F1<br>**Laporan:** Rata-rata $\pm$ SD dari 3 *random seed* tetap | *"Untuk mengetahui ketahanan sistem ketika koleksi data referensi masih terbatas maupun saat bertambah banyak."* |
| **RQ3** (Trade-off Efisiensi) | Model yang lebih besar memang lebih akurat, tetapi seberapa besar tambahan waktu prosesnya? | **X1:** *Backbone* ringan vs besar (ResNet50, DINOv2 ViT-S, DINOv2 ViT-B) | **Y1, Y2** (Performa)<br>**Y3:** Median *latency* (ms per gambar) | *"Untuk melihat keseimbangan antara akurasi dan kecepatan inferensi tiap gambar agar sistem layak dipakai secara praktis."* |

---

## 4. Ringkasan Penyederhanaan (Agar Realistis sebagai Tugas Kuliah)

Jika dosen bertanya mengapa rancangan disederhanakan dari versi awal, alasannya agar **fokus penelitian tajam, terukur, dan bebas dari beban anotasi maupun uji statistik yang berlebihan**:

1. **Target dipangkas dari 2 menjadi 1:** Fokus hanya pada **komposisi pasukan** (tidak lagi memprediksi arah/sektor serangan), karena label komposisi pasukan terlihat objektif pada bar pasukan di video serangan.
2. **Pipeline dipangkas dari 2 tahap menjadi 1 tahap:** Cukup **1 tahap *visual retrieval*** menggunakan model *pre-trained* (CNN/DINOv2), tanpa tahap *object detection* bangunan sehingga tidak perlu membuat dataset *bounding box* terpisah.
3. **Variabel bebas disederhanakan menjadi 2 (`X1–X2`) dan terikat menjadi 3 (`Y1–Y3`):** Tidak memvariasikan resolusi, skema *cropping*, dan arsitektur detektor sebagai variabel bebas (pemotongan/penutupan area HUD diterapkan seragam sebagai kontrol praproses tetap `C4` untuk mencegah kebocoran ikon bar pasukan).
4. **Uji statistik dibuat sederhana dan baku:** Menggunakan **uji McNemar ($\alpha = 0,05$)** untuk membandingkan prediksi metode terbaik hasil validasi vs baseline pada *test set* yang sama (RQ1; perbandingan antar-model lainnya dilaporkan secara deskriptif), **3 pengulangan acak (*seed* tetap)** untuk sensitivitas ukuran database (RQ2), dan **median *latency* (ms/gambar)** untuk efisiensi (RQ3).

---

## 5. Aset Utama yang Dipertahankan

- **Bukti Empiris Modul 2:** Data **43.940 serangan** dari Supercell Developer API (6.545 serangan TH setara; TH13 30,4%, $n = 726$) tetap utuh.
- **Ruang Lingkup Terfokus:** **Town Hall 13 (TH13)** dengan jalur cadangan **TH12** (30,8%; $n = 601$) bila sampel video pada tahap *pilot* tidak mencukupi.
- **Korpus Literatur Modul 4:** **11 artikel primer terverifikasi** (**8 artikel atau 72,7% terbit 2022–2026**), memenuhi syarat minimal $\ge 10$ artikel dan $\ge 70\%$ mutakhir.
- **Kontrol Anti-*Leakage*:** Skema *group split* per base dan per kreator video serta *HUD cropping/masking* seragam (menghilangkan bar pasukan bawah dan identitas pemain) tetap dipertahankan sebagai kekuatan utama validitas eksperimen.
- **Desain & Hipotesis Modul 7:** Desain **Benchmark Komparatif** (3 blok eksperimen = RQ1–RQ3), hipotesis $H_0$/$H_1$ (McNemar $\alpha = 0,05$, target $\Delta \ge 10$ pp), dan diagram alur 7 tahap.
- **Paket Siklus 2 & 3 (Modul 08–13):** Protokol *Stratified Group Split* 70/15/15 (Modul 08), 4 *checklist* kendali mutu & *HUD masking* (Modul 09), *Analysis Plan* pra-eksperimen anti-*HARKing* (Modul 10), repositori `https://github.com/zaidanarkaan/metopen-paper` + Python 3.12 + anonimisasi PII (Modul 11), *Research Canvas* 22 komponen + log *peer-review* (Modul 12), dan Draf Mini Proposal lengkap Bab I–III + Daftar Pustaka (Modul 13).
