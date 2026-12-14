# TUGAS PERTEMUAN 5 – ANALISIS RESEARCH GAP & FORMULASI KEBARUAN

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

- [A. Kelemahan Utama dari Metode Mutakhir](#a-kelemahan-utama-dari-metode-mutakhir)
- [B. Jenis Research Gap](#b-jenis-research-gap)
- [C. Pernyataan Kebaruan (Novelty)](#c-pernyataan-kebaruan-novelty)

---

## A. Kelemahan Utama dari Metode Mutakhir

Berdasarkan sintesis literatur pada Modul 4 (**11 artikel primer terverifikasi, 8 artikel atau 72,7% terbit 2022–2026**), kelemahan metode mutakhir mengerucut pada tiga hal utama:

1. **Input penelitian strategi game masih bergantung pada data non-visual:** Studi prediksi taktik maupun rekomendasi pada game strategi memakai *replay state*, *game log*, representasi graf, data tabular *pick*, atau *state* simbolik (Han & Kim, 2023; Baek & Kim, 2022; Xenopoulos & Silva, 2022; Alobaidi et al., 2021; Lee et al., 2022; Ontañón et al., 2007), bukan screenshot base statis sebelum aksi dimulai.
2. **Belum tersedia dataset pasangan base dan komposisi pasukan berhasil:** Belum ada dataset publik yang memasangkan screenshot base *Clash of Clans* dengan komposisi pasukan yang berhasil meraih 3 bintang.
3. **Metode *visual embedding* dan *retrieval* belum diuji pada rekomendasi strategi game:** Representasi fitur visual serbaguna dan *image retrieval* baru dievaluasi pada klasifikasi judul game (Breve, 2023), objek/landmark umum (Oquab et al., 2024; Song et al., 2023), atau kemiripan layout antarmuka aplikasi (Huang et al., 2019), serta video aksi berlabel per langkah (Baker et al., 2022), sehingga belum dikaitkan dengan rekomendasi komposisi pasukan pada game strategi mobile.

---

## B. Jenis Research Gap

- **Data Gap** *(Utama)*
- **Contextual / Domain Gap** *(Pendukung)*

| Jenis Gap | Peran | Penjelasan Singkat |
|---|---|---|
| **Data Gap** | Utama | Belum ada dataset publik yang memasangkan screenshot base *Clash of Clans* dengan komposisi pasukan 3 bintang. API resmi Supercell hanya mencatat bintang dan persentase kehancuran, dataset Roboflow Universe (125 gambar) hanya melabeli objek bangunan, sedangkan dataset esports terdekat berbasis log *Counter-Strike* (Xenopoulos & Silva, 2022). |
| **Contextual / Domain Gap** | Pendukung | *Visual embedding* dan *retrieval* terbukti efektif pada citra game umum, landmark, dan layout UI (Breve, 2023; Oquab et al., 2024; Song et al., 2023; Huang et al., 2019), sementara prediksi taktis game strategi baru diuji pada *replay* non-visual (Han & Kim, 2023; Baek & Kim, 2022). Belum ada evaluasi terkontrol pada domain screenshot layout base *Clash of Clans* TH13. |

> **Catatan:** *Empirical Gap* tidak dijadikan gap utama karena angka akurasi pada studi terdekat berasal dari jenis input dan tugas yang berbeda (*replay* RTS atau *draft* MOBA), sehingga belum ada tolok ukur pembanding yang setara.

---

## C. Pernyataan Kebaruan (Novelty)

Sepengetahuan penulis, belum ada penelitian ilmiah yang memanfaatkan tangkapan layar (*screenshot*) base statis pada game strategi mobile (*Clash of Clans*) sebagai input tunggal untuk merekomendasikan komposisi pasukan 3 bintang melalui pendekatan *visual retrieval* 1 tahap berbasis model *pre-trained*. Pendekatan *retrieval* kemiripan visual telah terbukti efektif untuk pencocokan gambar umum (Song et al., 2023) dan layout UI mobile (Huang et al., 2019), namun belum dikaitkan dengan pemilihan strategi serangan pada game.

Penelitian ini memberikan **dua kontribusi utama** pada ruang lingkup **Town Hall 13 (TH13)**:

1. **Kontribusi Dataset:** Dataset baru pasangan screenshot base *Clash of Clans* TH13 dan komposisi pasukan 3 bintang yang dikumpulkan dari video serangan publik dengan protokol pelabelan dan pembagian data anti-*leakage* (*group split* per base dan per kreator).
2. **Kontribusi Evaluasi Empiris:** Evaluasi terkontrol sistem rekomendasi *visual retrieval* 1 tahap menggunakan *embedding pre-trained* (CNN dan DINOv2 ViT)—mencakup perbandingan terhadap baseline kelas mayoritas (uji McNemar), analisis sensitivitas ukuran database referensi, serta *trade-off* akurasi dan *latency* inferensi.
