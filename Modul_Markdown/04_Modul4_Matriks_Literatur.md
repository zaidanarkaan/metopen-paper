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

- [A. Strategi Penelusuran Literatur & Manajemen Referensi](#a-strategi-penelusuran-literatur--manajemen-referensi)
- [B. Matriks Ekstraksi Literatur](#b-matriks-ekstraksi-literatur)
- [C. Sintesis Kritis Literatur](#c-sintesis-kritis-literatur)
- [D. Daftar Pustaka (Format IEEE)](#d-daftar-pustaka-format-ieee)

---

## A. Strategi Penelusuran Literatur & Manajemen Referensi

Penelusuran literatur dilakukan pada basis data ilmiah **IEEE Xplore, ACM Digital Library, ScienceDirect/Springer/Wiley, arXiv, dan Google Scholar** menggunakan *query* Boolean:

```text
("visual retrieval" OR "image embedding" OR "Vision Transformer") AND ("game strategy" OR "real-time strategy" OR "screenshot") NOT "3D rendering"
```

Kriteria inklusi mencakup artikel jurnal atau prosiding konferensi primer yang membahas representasi fitur visual (*embedding*), *image retrieval*, atau prediksi/rekomendasi strategi game, dengan prioritas publikasi 5 tahun terakhir (2022–2026). Artikel non-ilmiah, blog populer, dan studi murni desain grafis/rendering 3D dieksklusi. Seluruh metadata dan sitasi dikelola secara terstruktur menggunakan *Reference Manager* (**Zotero / Mendeley**) dengan gaya sitasi **IEEE**.

---

## B. Matriks Ekstraksi Literatur

> **Ringkasan Korpus Literatur:** Total **11 artikel primer terverifikasi**, dengan **8 artikel (72,7%) terbit pada rentang 2022–2026** (memenuhi syarat minimal $\ge 10$ artikel dan $\ge 70\%$ mutakhir).

| No | Penulis & Thn | Tujuan Penelitian | Metode / Algoritma | Dataset / Evaluasi | Kelemahan / Gap |
|---|---|---|---|---|---|
| 1 | Breve, 2023 [1] | Mengklasifikasikan judul video game dari satu tangkapan layar (*single screenshot*) | 10 model CNN + 3 Vision Transformer (*transfer learning*) | 170.881 screenshot dari 8.796 game; EfficientNetV2S terbaik (akurasi rata-rata 77,44%) | Fokus identifikasi judul game, bukan rekomendasi komposisi pasukan atau *visual retrieval* taktis dari layout base. |
| 2 | Han & Kim, 2023 [2] | Memprediksi arah taktik pergerakan *main force* pada game RTS | Ensemble CNN + Vision Transformer dari data *replay* | 12.057 replay StarCraft; 6 kelas; top-3 88,5%, top-1 56,9% | Input berupa representasi *state* hasil *parsing replay*, bukan screenshot base statis. |
| 3 | Xenopoulos & Silva, 2022 [3] | Menyediakan dataset esports granular untuk analitik dan prediksi | Parsing log pertandingan Counter-Strike dengan library `awpy` | 8,6 juta aksi, 7,9 juta frame, 417 ribu trajektori dari 1.558 log | Fokus pada FPS (*Counter-Strike*), bukan dataset pasangan screenshot base dan komposisi pasukan game strategi mobile. |
| 4 | Lee et al., 2022 [4] | Merekomendasikan pilihan karakter (*draft*) terpersonalisasi untuk memenangkan laga MOBA | Hierarchical Transformer (*Player Network* + *Match Network*) | 279.893 laga LoL (API Riot) & Dota 2; HR@1 0,5042, HR@10 0,8836 | Menggunakan data tabular riwayat *pick* sekuensial, bukan citra visual atau screenshot base. |
| 5 | Baek & Kim, 2022 [5] | Memprediksi hasil laga RTS dan mengekstrak situasi kunci (*turning points*) | 3D-ResNet + *Non-local Blocks* + Grad-CAM | 1.725 replay StarCraft II (SC2LE); akurasi 0,880 pada replay penuh (vs 2D-ResNet 0,617) | Input berbasis peta fitur terstruktur dari log *replay*, bukan screenshot base tunggal sebelum aksi. |
| 6 | Alobaidi et al., 2021 [6] | Menyusun sistem rekomendasi prediktif langkah pada game RTS | *Frequent* dan *discriminative subgraph mining* | Eksperimen *proof-of-concept* pada game RTS (Interloper & StarCraft) | Memakai representasi graf aksi, bukan citra tangkapan layar. |
| 7 | Oquab et al., 2024 (DINOv2) [7] | Menghasilkan fitur visual serbaguna tanpa pengawasan (*self-supervised*) tanpa *fine-tuning* | ViT *self-supervised* (1B parameter) didistilasi ke model ringan (ViT-S, ViT-B) | Mengungguli OpenCLIP pada berbagai benchmark citra dan piksel umum | Belum diuji untuk kemiripan layout base game strategi maupun rekomendasi komposisi pasukan. |
| 8 | Song et al., 2023 [8] | Meningkatkan performa Vision Transformer pada *instance-level image retrieval* | Hibrida CNN+ViT dua cabang (global `[CLS]` & lokal *patch*) | Benchmark *instance-level retrieval* (Revisited Oxford/Paris); melampaui ViT global standar | Diuji pada objek/landmark umum, belum dihubungkan dengan rekomendasi strategi kemenangan game. |
| 9 | Baker et al., 2022 (VPT) [9] | Melatih agen bertindak dari video online publik tanpa label | *Inverse dynamics model* untuk melabeli video + *behavioral cloning* | ~70 ribu jam video Minecraft; agen mampu membuat peralatan lanjutan | Domain Minecraft membutuhkan urutan label aksi per frame; relevan hanya sebagai preseden pemanfaatan video publik. |
| 10 | Huang et al., 2019 (Swire) [10] | *Retrieval* antarmuka aplikasi mobile berbasis sketsa kemiripan layout | Dua jaringan VGG-A menghasilkan *embedding* untuk *retrieval* sketsa–screenshot | Dataset Rico (3,8 ribu sketsa; 1,7 ribu pasangan); *retrieval* top-10 cukup efektif | Fokus pada kesamaan layout UI aplikasi, tidak dikaitkan dengan strategi atau hasil keberhasilan tindakan. |
| 11 | Ontañón et al., 2007 (Darmok) [11] | *Case-based planning* dan eksekusi perilaku pada game strategi *real-time* | Ekstraksi kasus perilaku pakar lalu dipakai ulang untuk memilih taktik | Game Wargus (klon Warcraft II) | Input masih berupa *state* simbolik game dan belum memanfaatkan *visual embedding* modern. |

---

## C. Sintesis Kritis Literatur

**1. Prediksi & Rekomendasi Strategi Game:** Penelitian rekomendasi dan prediksi taktik pada game strategi maupun MOBA umumnya mencapai kinerja tinggi, seperti Hierarchical Transformer untuk *draft* karakter [4], ensemble CNN+ViT untuk gerak *main force* [2], 3D-ResNet untuk prediksi hasil [5], hingga *subgraph mining* [6] dan *case-based planning* klasik [11]. Namun, seluruh studi tersebut bergantung pada data terstruktur yang diekstrak langsung dari API pertandingan, *game log* [3], atau *replay parser* (*SC2LE*/*awpy*), bukan tangkapan layar visual murni yang tersedia sebelum serangan dimulai.

**2. Representasi Visual & *Image Retrieval*:** Di ranah *Computer Vision*, model *pre-trained* modern seperti DINOv2 [7] terbukti menghasilkan *embedding* visual yang kuat tanpa perlu pelatihan ulang dari nol, sementara studi *retrieval* berbasis ViT [8] menunjukkan kemiripan fitur efektif mencocokkan objek spesifik secara cepat. Pada domain tangkapan layar aplikasi dan game, CNN berhasil membedakan ribuan judul game dari satu screenshot [1] dan sistem *Swire* [10] membuktikan bahwa *embedding* dapat melakukan *retrieval* berdasarkan kemiripan tata letak (*layout*) layar mobile.

**3. Pemanfaatan Video Publik & Kesenjangan Menuju CoC TH13:** Meskipun video online publik telah terbukti menjadi sumber data skala besar bagi pembelajaran perilaku game [9], penggabungan antara ekstraksi screenshot dari video serangan, *visual retrieval* kemiripan layout base, dan rekomendasi komposisi pasukan yang berhasil belum pernah diteliti pada game strategi mobile seperti *Clash of Clans*. Kesenjangan inilah yang dijawab penelitian ini melalui penyusunan dataset pasangan screenshot base TH13–komposisi pasukan 3 bintang dan evaluasi terkontrol *visual retrieval* 1 tahap.

---

## D. Daftar Pustaka (Format IEEE)

1. F. Breve, "From Pixels to Titles: Video Game Identification by Screenshots using Convolutional Neural Networks," *arXiv preprint arXiv:2311.15963*, 2023, doi: 10.48550/arXiv.2311.15963.
2. I. Han and K.-J. Kim, "Deep ensemble learning of tactics to control the main force in a real-time strategy game," *Multimedia Tools and Applications*, 2023, doi: 10.1007/s11042-023-15742-x.
3. P. Xenopoulos and C. T. Silva, "ESTA: An Esports Trajectory and Action Dataset," *arXiv preprint arXiv:2209.09861*, 2022, doi: 10.48550/arXiv.2209.09861.
4. H. Lee, D. Hwang, H. Kim, B. Lee, and J. Choo, "DraftRec: Personalized Draft Recommendation for Winning in Multi-Player Online Battle Arena Games," in *Proc. ACM Web Conf. (WWW '22)*, 2022, doi: 10.1145/3485447.3512278.
5. I. Baek and S. B. Kim, "3-Dimensional convolutional neural networks for predicting StarCraft II results and extracting key game situations," *PLoS ONE*, vol. 17, no. 3, e0264550, 2022, doi: 10.1371/journal.pone.0264550.
6. I. A. Alobaidi, J. L. Leopold, A. A. Allami, N. W. Eloe, and D. Tanksley, "Predictive analysis of real-time strategy games: A graph mining approach," *WIREs Data Mining and Knowledge Discovery*, 2021, doi: 10.1002/widm.1398.
7. M. Oquab et al., "DINOv2: Learning Robust Visual Features without Supervision," *Transactions on Machine Learning Research (TMLR)*, 2024, arXiv:2304.07193, doi: 10.48550/arXiv.2304.07193.
8. C. H. Song, J. Yoon, S. Choi, and Y. Avrithis, "Boosting Vision Transformers for Image Retrieval," in *Proc. IEEE/CVF Winter Conf. Applications of Computer Vision (WACV)*, 2023, doi: 10.1109/WACV56688.2023.00019.
9. B. Baker et al., "Video PreTraining (VPT): Learning to Act by Watching Unlabeled Online Videos," in *Advances in Neural Information Processing Systems (NeurIPS)*, 2022, arXiv:2206.11795, doi: 10.48550/arXiv.2206.11795.
10. F. Huang, J. F. Canny, and J. Nichols, "Swire: Sketch-Based User Interface Retrieval," in *Proc. CHI Conf. Human Factors in Computing Systems (CHI '19)*, 2019, doi: 10.1145/3290605.3300334.
11. S. Ontañón, K. Mishra, N. Sugandh, and A. Ram, "Case-Based Planning and Execution for Real-Time Strategy Games," in *Proc. 7th Int. Conf. Case-Based Reasoning (ICCBR 2007)*, LNCS vol. 4626, Springer, pp. 164–178, 2007, doi: 10.1007/978-3-540-74585-3_13.
