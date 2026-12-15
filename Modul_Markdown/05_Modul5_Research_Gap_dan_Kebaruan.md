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
- [D. Daftar Pustaka (Format IEEE)](#d-daftar-pustaka-format-ieee)

---

## A. Kelemahan Utama dari Metode Mutakhir

Berdasarkan sintesis literatur pada Modul 4 (**11 artikel primer terverifikasi, 8 artikel atau 72,7% terbit 2022–2026**), kelemahan metode mutakhir mengerucut pada tiga hal utama:

1. **Input penelitian strategi game masih bergantung pada data non-visual:** Studi prediksi taktik maupun rekomendasi pada game strategi memakai *replay state*, *game log*, representasi graf, data tabular *pick*, atau *state* simbolik [1]–[6], bukan screenshot base statis sebelum aksi dimulai.
2. **Belum tersedia dataset pasangan base dan komposisi pasukan berhasil:** Belum ada dataset publik yang memasangkan screenshot base *Clash of Clans* dengan komposisi pasukan yang berhasil meraih 3 bintang.
3. **Metode *visual embedding* dan *retrieval* belum diuji pada rekomendasi strategi game:** Representasi fitur visual serbaguna dan *image retrieval* baru dievaluasi pada klasifikasi judul game [7], objek/landmark umum [8], [9], atau kemiripan layout antarmuka aplikasi [10], serta video aksi berlabel per langkah [11], sehingga belum dikaitkan dengan rekomendasi komposisi pasukan pada game strategi mobile.

---

## B. Jenis Research Gap

- **Data Gap** *(Utama)*
- **Contextual / Domain Gap** *(Pendukung)*

| Jenis Gap | Peran | Penjelasan Singkat |
|---|---|---|
| **Data Gap** | Utama | Belum ada dataset publik yang memasangkan screenshot base *Clash of Clans* dengan komposisi pasukan 3 bintang. API resmi Supercell hanya mencatat bintang dan persentase kehancuran, dataset Roboflow Universe (125 gambar) hanya melabeli objek bangunan, sedangkan dataset esports terdekat berbasis log *Counter-Strike* [3]. |
| **Contextual / Domain Gap** | Pendukung | *Visual embedding* dan *retrieval* terbukti efektif pada citra game umum, landmark, dan layout UI [7]–[10], sementara prediksi taktis game strategi baru diuji pada *replay* non-visual [1], [2]. Belum ada evaluasi terkontrol pada domain screenshot layout base *Clash of Clans* TH13. |

> **Catatan:** *Empirical Gap* tidak dijadikan gap utama karena angka akurasi pada studi terdekat berasal dari jenis input dan tugas yang berbeda (*replay* RTS atau *draft* MOBA), sehingga belum ada tolok ukur pembanding yang setara.

---

## C. Pernyataan Kebaruan (Novelty)

Sepengetahuan penulis, belum ada penelitian ilmiah yang memanfaatkan tangkapan layar (*screenshot*) base statis pada game strategi mobile (*Clash of Clans*) sebagai input tunggal untuk merekomendasikan komposisi pasukan 3 bintang melalui pendekatan *visual retrieval* 1 tahap berbasis model *pre-trained*. Pendekatan *retrieval* kemiripan visual telah terbukti efektif untuk pencocokan gambar umum [9] dan layout UI mobile [10], namun belum dikaitkan dengan pemilihan strategi serangan pada game.

Penelitian ini memberikan **dua kontribusi utama** pada ruang lingkup **Town Hall 13 (TH13)**:

1. **Kontribusi Dataset:** Dataset baru pasangan screenshot base *Clash of Clans* TH13 dan komposisi pasukan 3 bintang yang dikumpulkan dari video serangan publik dengan protokol pelabelan, pembersihan HUD (*cropping/masking* bar pasukan dan identitas pemain), serta pembagian data anti-*leakage* (*group split* per base dan per kreator).
2. **Kontribusi Evaluasi Empiris:** Evaluasi terkontrol sistem rekomendasi *visual retrieval* 1 tahap menggunakan *embedding pre-trained* (ResNet50, DINOv2 ViT-S, dan DINOv2 ViT-B)—mencakup perbandingan terhadap baseline kelas mayoritas (uji McNemar pada metode terbaik hasil validasi), analisis sensitivitas ukuran database referensi, serta *trade-off* akurasi dan *latency* inferensi.

---

## D. Daftar Pustaka (Format IEEE)

1. I. Han and K.-J. Kim, "Deep ensemble learning of tactics to control the main force in a real-time strategy game," *Multimedia Tools and Applications*, 2023, doi: 10.1007/s11042-023-15742-x.
2. I. Baek and S. B. Kim, "3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations," *PLoS ONE*, vol. 17, no. 3, e0264550, 2022, doi: 10.1371/journal.pone.0264550.
3. P. Xenopoulos and C. T. Silva, "ESTA: An Esports Trajectory and Action Dataset," *arXiv preprint arXiv:2209.09861*, 2022, doi: 10.48550/arXiv.2209.09861.
4. I. A. Alobaidi, J. L. Leopold, A. A. Allami, N. W. Eloe, and D. Tanksley, "Predictive analysis of real-time strategy games: A graph mining approach," *WIREs Data Mining and Knowledge Discovery*, 2021, doi: 10.1002/widm.1398.
5. H. Lee, D. Hwang, H. Kim, B. Lee, and J. Choo, "DraftRec: Personalized Draft Recommendation for Winning in Multi-Player Online Battle Arena Games," in *Proc. ACM Web Conf. (WWW '22)*, 2022, doi: 10.1145/3485447.3512278.
6. S. Ontañón, K. Mishra, N. Sugandh, and A. Ram, "Case-Based Planning and Execution for Real-Time Strategy Games," in *Proc. 7th Int. Conf. Case-Based Reasoning (ICCBR 2007)*, LNCS vol. 4626, Springer, pp. 164–178, 2007, doi: 10.1007/978-3-540-74585-3_13.
7. F. Breve, "From Pixels to Titles: Video Game Identification by Screenshots using Convolutional Neural Networks," *arXiv preprint arXiv:2311.15963*, 2023, doi: 10.48550/arXiv.2311.15963.
8. M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *Transactions on Machine Learning Research (TMLR)*, 2024, arXiv:2304.07193, doi: 10.48550/arXiv.2304.07193.
9. C. H. Song, J. Yoon, S. Choi, and Y. Avrithis, "Boosting Vision Transformers for Image Retrieval," in *Proc. IEEE/CVF Winter Conf. Applications of Computer Vision (WACV)*, 2023, doi: 10.1109/WACV56688.2023.00019.
10. F. Huang, J. F. Canny, and J. Nichols, "Swire: Sketch-Based User Interface Retrieval," in *Proc. CHI Conf. Human Factors in Computing Systems (CHI '19)*, 2019, doi: 10.1145/3290605.3300334.
11. B. Baker et al., "Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos," in *Advances in Neural Information Processing Systems (NeurIPS)*, 2022, arXiv:2206.11795, doi: 10.48550/arXiv.2206.11795.
