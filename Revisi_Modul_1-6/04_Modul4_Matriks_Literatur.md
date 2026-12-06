# TUGAS PERTEMUAN 4 – PENELUSURAN DATABASE ILMIAH & MATRIKS LITERATUR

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

- [A. Matriks Ekstraksi Literatur](#a-matriks-ekstraksi-literatur)

---

## A. Matriks Ekstraksi Literatur

> **Ringkasan Korpus Literatur:** Total **11 artikel primer**, dengan **8 artikel (72,7%) terbit pada rentang 2022–2026** (9 artikel atau 81,8% pada 2021–2026). Seluruh artikel diseleksi sesuai fokus penelitian yaitu *visual embedding*, *image retrieval*, dan rekomendasi strategi pada game.

| Penulis & Thn | Tujuan Penelitian | Metode / Algoritma | Dataset / Evaluasi | Kelemahan / Gap |
|---|---|---|---|---|
| Breve, 2023 | Klasifikasi judul game dari single screenshot | 10 CNN + 3 transformer, transfer learning | 170.881 screenshot dari 8.796 game; EfficientNetV2S terbaik, akurasi rata-rata 77,44% | Tugas klasifikasi judul game, bukan rekomendasi komposisi pasukan atau *visual retrieval* taktis dari screenshot base |
| Han & Kim, 2023 | Prediksi strategi gerak main force pada RTS | CNN + Vision Transformer + ensemble dari replay | 12.057 replay; 6 kelas; top-3 88,5%, top-1 56,9% | Input berbasis replay state, bukan screenshot base statis |
| Xenopoulos & Silva, 2022 | Menyediakan dataset esports granular untuk prediksi | Parsing game log dengan `awpy` | 8,6 juta aksi, 7,9 juta frame, 417 ribu trajectory dari 1.558 log | Bukan dataset pasangan screenshot base–komposisi pasukan; fokus Counter-Strike, bukan game strategi mobile |
| Lee et al., 2022 | Merekomendasikan pilihan karakter (draft) terpersonalisasi untuk meningkatkan peluang menang | Hierarchical Transformer Architecture (Player Network + Match Network) | 279.893 pertandingan League of Legends dari API Riot (juga diuji pada Dota 2); HR@1 0,5042, HR@10 0,8836 | Menggunakan data tabular riwayat sekuensial pick, bukan fitur visual/tangkapan layar base |
| Baek & Kim, 2022 | Memprediksi hasil pertandingan RTS dan mengekstrak situasi kunci (*turning points*) | 3D-ResNet (3D CNN) + Non-local Blocks + Grad-CAM | 1.725 replay StarCraft II (SC2LE); akurasi 0,880 pada replay penuh (unggul atas 2D-ResNet 0,617) | Input berbasis peta fitur hasil parsing replay log (SC2LE), bukan screenshot base statis |
| Alobaidi et al., 2021 | Sistem rekomendasi prediktif untuk langkah pada RTS | *Frequent* dan *discriminative subgraph mining* | Eksperimen *proof-of-concept* pada dua game RTS | Tidak memakai citra/screenshot; fokus prediksi langkah dari representasi graf |
| Oquab et al., 2024 (DINOv2) | Fitur visual serbaguna yang bekerja tanpa *fine-tuning* | Self-supervised ViT 1 miliar parameter pada dataset hasil kurasi otomatis, lalu distilasi ke model lebih kecil | Mengungguli OpenCLIP pada sebagian besar benchmark tingkat gambar dan piksel | Fitur visual umum, belum diuji pada kemiripan layout base game dan belum dikaitkan dengan rekomendasi komposisi pasukan |
| Song et al., 2023 | Meningkatkan Vision Transformer untuk *instance-level image retrieval* | Arsitektur hibrida CNN+ViT, dua cabang (global dan lokal), fitur multi-layer, penguatan interaksi lokal | Benchmark *instance-level retrieval* (landmark); mengungguli model berbasis representasi global sebelumnya | Domain landmark/objek umum, bukan screenshot base game; *retrieval* tidak dikaitkan dengan strategi atau hasil tindakan |
| Baker et al., 2022 (VPT) | Belajar bertindak dari video online tanpa label | *Inverse dynamics model* dari sedikit data berlabel untuk melabeli video, lalu *behavioral cloning* dan *fine-tuning* | Sekitar 70 ribu jam video Minecraft; agen mampu membuat alat berlian | Domain Minecraft dan membutuhkan label aksi per langkah, bukan screenshot base statis; relevan sebagai preseden pemanfaatan video online yang bersifat *noisy* |
| Huang et al., 2019 (Swire) | *Retrieval* antarmuka aplikasi mobile berbasis sketsa | Dua jaringan VGG-A (sketsa dan screenshot) menghasilkan *embedding*; *retrieval* lewat kemiripan *embedding* | Dataset Rico; 3,8 ribu sketsa layar; 1,7 ribu pasangan sketsa–screenshot; top-10 *retrieval accuracy* 61% | *Retrieval* kemiripan layout pada UI aplikasi, bukan base game strategi; hasil *retrieval* tidak dikaitkan dengan strategi atau keberhasilan tindakan |
| Ontañón et al., 2007 | *Case-based planning* dan eksekusi untuk game strategi *real-time* | Mengekstrak pengetahuan perilaku dari demonstrasi pakar sebagai kasus, dipakai ulang oleh *case-based behavior generator* (sistem Darmok) | Game Wargus (klon Warcraft II) | Input berupa state game simbolik pada Wargus, bukan citra; sudah lama sehingga belum memanfaatkan representasi *visual embedding* modern |
